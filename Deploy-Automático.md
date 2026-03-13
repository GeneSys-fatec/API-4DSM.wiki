# 🚀 Deploy Automático

**Aplicação · DevOps · Infraestrutura de Deploy**

---

## 1. Arquitetura

A aplicação está hospedada em instâncias **AWS EC2**, escolhidas pelo controle total sobre a infraestrutura, integração nativa com GitHub Actions via OIDC e capacidade de escala real. O ambiente utiliza o sistema operacional **Ubuntu Linux** pela sua leveza, estabilidade e ampla compatibilidade com ferramentas de produção.

Toda a orquestração do CI/CD é feita via **GitHub Actions**, garantindo padronização, rastreabilidade e automação completa do pipeline — do push até o deploy em produção.

### 1.1 Carga Esperada e Escalabilidade

O sistema foi provisionado para suportar a carga atual com margem de segurança, utilizando instâncias **t3.small** em produção e **t3.micro** em staging.

Quando a aplicação crescer, é possível configurar **Auto Scaling Groups** sem alterar o workflow de deploy:

- **Scale out automático** — nova EC2 sobe quando CPU > 70% por 5 minutos
- **Scale in automático** — instâncias desnecessárias são desligadas em horários de baixo tráfego
- O **Application Load Balancer (ALB)** distribui o tráfego automaticamente para as novas instâncias
- O workflow do GitHub Actions **não precisa de nenhuma alteração** — ele aponta para o target group, não para uma instância

### 1.2 Custos

Os custos estimados da infraestrutura são:

| Recurso | Custo estimado |
|---|---|
| **EC2 t3.micro — staging** | Free Tier 12 meses / ~$8/mês após |
| **EC2 t3.small — produção** | ~$15/mês |
| **ALB — Application Load Balancer** | ~$16/mês + $0.008/LCU |
| **RDS t3.micro — Multi-AZ** | ~$25/mês (inclui failover automático e backups) |
| **CloudWatch Logs** | ~$0.50/GB ingerido — ~$2–5/mês para projetos médios |
| **Elastic IPs** | Grátis quando associados a instância ativa |
| **GitHub Actions** | Grátis para repositórios públicos; 2.000 min/mês em privados (Free) |

No total, o cliente terá um investimento aproximado de **$65–80/mês** para staging e produção completos.

> **💰 Contexto importante**
>
> Soluções como Hostinger (~$15/mês) parecem mais baratas, mas não incluem Load Balancer ($16), banco gerenciado Multi-AZ ($25), monitoramento ($5+) nem escala automática. Reproduzir na Hostinger o que a AWS entrega nativamente custaria mais, seria inferior em confiabilidade e ainda exigiria manutenção manual constante.

### 1.3 Política de Dados e Segurança

- Todas as **rotas privadas** são protegidas por autenticação.
- Dados sensíveis — como senhas e tokens — são **criptografados via AWS Secrets Manager** com rotação automática.
- A política de persistência prevê que **todos os registros armazenados em produção devem ser mantidos**, garantindo integridade histórica e rastreabilidade.
- Nenhuma credencial AWS (`AWS_ACCESS_KEY`) é armazenada no repositório — a autenticação é feita via **OIDC com IAM Roles temporárias**.
- Toda ação de deploy é registrada automaticamente no **CloudTrail** e no **CloudWatch**.

### 1.4 Ambientes da Máquina

A infraestrutura foi dividida em dois ambientes isolados: **Produção** e **Staging**, cada um possuindo instâncias EC2, banco de dados RDS e configurações de rede dedicadas dentro da mesma VPC.

#### 1.4.1 Produção

- Utilizado pelos usuários finais.
- O banco de dados **não pode ser apagado**.
- Inclui um **Application Load Balancer (ALB)** para garantir estabilidade, distribuir o tráfego e realizar deploys sem downtime.
- O deploy exige **aprovação manual** via GitHub Environments antes de ser executado.

#### 1.4.2 Staging

- Usado pela equipe de desenvolvimento para testes de funcionalidades e validações pelo PO.
- O ambiente é **resetado a cada nova release**, mantendo sempre um estado limpo para homologações.
- Deploy automático a cada push na branch `release`, sem aprovação manual.

### 1.5 Diagrama da Arquitetura

```
Desenvolvedor faz push para branch feature/x
│
▼
GitHub Actions detecta evento (on: push / pull_request)
│
├─── Job: build + testes automatizados
│
├─── Pull Request → Code Review (gate manual)
│
├─── Merge → release ──► Job: deploy-staging
│                │
│           OIDC Auth → AWS assume-role (sem credencial fixa)
│                │
│           SSM → EC2 Staging (subnet privada)
│           git pull + pm2 restart + health check
│           └── PO/cliente valida aqui
│
└─── Merge → main ────► Job: deploy-prod (aguarda aprovação)
                   │
              OIDC Auth
                   │
              ALB deregister instance
              SSM → EC2 Produção
              git pull + pm2 restart
              ALB register + health check
              CloudWatch log + SNS alert
                   │
              Usuários acessam via ALB → EC2 Prod
```

---

## 2. Deploy Automático

O processo de deploy é totalmente automatizado por meio de um workflow configurado no **GitHub Actions**, utilizando **autenticação OIDC com IAM Roles temporárias** para acesso seguro à AWS — sem nenhuma credencial fixa armazenada no repositório.

O workflow cuida tanto do deploy em **staging** quanto em **produção**, de acordo com a branch afetada.

### 2.1 Política de Deploy

- **Push na branch `release` → Deploy em Staging** (automático)
- **Push na branch `main` → Deploy em Produção** (requer aprovação manual via GitHub Environments)

### 2.2 Passo a Passo do Workflow

1. Configuração do arquivo **`.github/workflows/deploy.yml`** no repositório.
2. Criação do **Identity Provider OIDC** na AWS apontando para `token.actions.githubusercontent.com`.
3. Criação das **IAM Roles** com permissões mínimas para staging e produção (least privilege).
4. Definição dos **GitHub Secrets** no repositório (ARNs das roles, IDs das instâncias, ARN do target group).
5. Realização de push para as branches **`main`** ou **`release`**.
6. Autenticação com a **AWS via OIDC** — o runner assume uma IAM Role temporária, sem `AWS_ACCESS_KEY`.
7. Execução dos comandos na instância EC2 via **SSM Session Manager** (sem abrir porta 22).
8. Para produção: **ALB desregistra a instância** antes da atualização do código.
9. Atualização do código na instância com `git pull` e reinicialização via `pm2`.
10. Para produção: **ALB re-registra a instância** e aguarda o health check passar.
11. Execução do **smoke test** para confirmar que a aplicação está respondendo.
12. Toda execução fica registrada automaticamente no **CloudWatch** e no **CloudTrail**.

### 2.3 Workflow Completo

```yaml
# .github/workflows/deploy.yml
name: CI/CD Pipeline — aplicação

on:
  push:
    branches: [develop, release, main]
  pull_request:
    branches: [main, release]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage

  deploy-staging:
    needs: build-test
    if: github.ref == 'refs/heads/release'
    runs-on: ubuntu-latest
    environment: staging
    permissions:
      id-token: write  # OIDC — sem credencial fixa
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_STAGING }}
          aws-region: us-east-1
      - name: Deploy no EC2 Staging via SSM
        run: |
          aws ssm send-command \
            --instance-ids ${{ secrets.EC2_STAGING_ID }} \
            --document-name 'AWS-RunShellScript' \
            --parameters 'commands=["cd /app && git pull origin release && pm2 restart all"]'
      - name: Health Check
        run: curl -f https://staging.aplicacao.app/health

  deploy-prod:
    needs: build-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production  # requer aprovação manual no GitHub
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_PROD }}
          aws-region: us-east-1
      - name: Rolling deploy via ALB
        run: |
          aws elbv2 deregister-targets --target-group-arn ${{ secrets.TG_ARN }} \
            --targets Id=${{ secrets.EC2_PROD_ID }}
          aws ssm send-command \
            --instance-ids ${{ secrets.EC2_PROD_ID }} \
            --document-name 'AWS-RunShellScript' \
            --parameters 'commands=["cd /app && git pull origin main && pm2 restart all --update-env"]'
          aws elbv2 register-targets --target-group-arn ${{ secrets.TG_ARN }} \
            --targets Id=${{ secrets.EC2_PROD_ID }}
          aws elbv2 wait target-in-service --target-group-arn ${{ secrets.TG_ARN }} \
            --targets Id=${{ secrets.EC2_PROD_ID }}
      - name: Smoke test
        run: curl -f https://aplicacao.app/health
```

# Arquitetura e Deploy Automático
 
## 1. Arquitetura
 
A aplicação está hospedada em servidores **on-premise** (máquinas locais), escolhidos pelo controle total sobre o hardware, sem custo recorrente de cloud e acesso direto à rede interna. O ambiente utiliza o sistema operacional **Ubuntu Linux** pela sua leveza, estabilidade e ampla compatibilidade com ferramentas de produção.
Toda a infraestrutura é orquestrada via **GitHub Actions com self-hosted runner**, garantindo padronização, rastreabilidade e automação completa do pipeline.
 
### 1.1 Carga Esperada e Escalabilidade
 
O sistema foi projetado para suportar a carga combinada de três perfis de uso simultâneo:

- Usuários administradores acessando o painel de monitoramento e gerenciamento
- Usuários comuns acessando o site para visualização das informações e status do sistema
- Estações de monitoramento enviando dados continuamente para processamento e geração de alertas

O volume de alertas gerados é diretamente proporcional ao número de estações conectadas e às regras configuradas — em cenários críticos, múltiplos alertas podem ser disparados simultaneamente para todos os usuários cadastrados.
A capacidade máxima suportada pela infraestrutura atual não foi mensurada formalmente, pois os testes de carga e estresse estão previstos para uma etapa futura do projeto. A arquitetura foi dimensionada com margem de segurança para a demanda esperada no estágio atual, podendo escalar verticalmente ou horizontalmente conforme o número de estações, usuários e volume de alertas cresça ao longo do projeto.
### 1.2 Custos
 
Os custos estimados da infraestrutura são:
 
- **Servidor on-premise:** hardware próprio (custo único)
- **Self-hosted Runner:** grátis — instalado diretamente no servidor
- **GitHub Actions:** grátis para repositórios públicos; minutos ilimitados para self-hosted runners
- **Energia e conectividade:** variável conforme contrato
 
No total, o cliente terá um investimento concentrado no hardware inicial, sem mensalidade recorrente de cloud.
 
> On-premise elimina o custo mensal de cloud (~$65–80/mês em uma infraestrutura AWS equivalente), mas transfere para o time a responsabilidade pela manutenção física e disponibilidade do hardware.
 
### 1.3 Política de Dados e Segurança
 
- Todas as **rotas privadas** são protegidas por autenticação.
- Dados sensíveis — como senhas e tokens — são **armazenados como GitHub Secrets**, nunca no código.
- O self-hosted runner conecta ao GitHub **de dentro para fora** via HTTPS — nenhuma porta é aberta no firewall para receber conexões externas.
- O runner é executado sob um **usuário dedicado sem privilégios de root**, isolando o processo de deploy do restante do sistema.
- A política de persistência prevê que **todos os registros armazenados em produção devem ser mantidos**, garantindo integridade histórica e rastreabilidade.
 
### 1.4 Ambientes da Máquina
 
A máquina foi dividida em dois ambientes isolados: **Produção** e **Staging**, cada um possuindo rotas, banco de dados e configurações dedicadas.
 
#### 1.4.1 Produção
 
- Utilizado pelos usuários finais.
- O banco de dados **não pode ser apagado.**
- Inclui um **load balancer** para garantir estabilidade e distribuir o tráfego de forma eficiente.
- O deploy exige **aprovação manual** via GitHub Environments antes de ser executado.
 
#### 1.4.2 Staging
 
- Usado pela equipe de desenvolvimento para testes de funcionalidades e validações pelo PO.
- O ambiente é **resetado a cada nova release**, mantendo sempre um estado limpo para homologações.
 
### 1.5 Diagrama da Arquitetura

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/911c5500-b603-4924-989a-3035dff998f5" />

 
### 1.6 Teste de Carga e Teste de Estresse
 
Os testes de carga e estresse não foram realizados durante este ciclo de desenvolvimento. Eles estão previstos para uma etapa futura, quando a aplicação estiver em um estágio mais avançado de maturidade e com infraestrutura de produção estabilizada.
 
---
 
## 2. Deploy Automático
 
O processo de deploy é totalmente automatizado por meio de um workflow configurado no **GitHub Actions**, utilizando **self-hosted runners instalados nos próprios servidores on-premise**.
O workflow cuida tanto do deploy em **staging** quanto em **produção**, de acordo com a branch afetada.
 
### 2.1 Política de Deploy
 
- Push na branch `release` → **Deploy em Staging** (automático)
- Push na branch `main` → **Deploy em Produção** (requer aprovação manual via GitHub Environments)
 
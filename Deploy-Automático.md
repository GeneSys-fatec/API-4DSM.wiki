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
- O deploy exige **aprovação manual** via GitHub Environments antes de ser executado.
 
#### 1.4.2 Staging
 
- Usado pela equipe de desenvolvimento para testes de funcionalidades e validações pelo PO.
- O ambiente é **resetado a cada nova release**, mantendo sempre um estado limpo para homologações.
 
### 1.5 Diagrama da Arquitetura
 
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/911c5500-b603-4924-989a-3035dff998f5" />
 
### 1.6 Teste de Carga e Teste de Estresse
 
Os testes de carga e estresse não foram realizados durante este ciclo de desenvolvimento. Eles estão previstos para uma etapa futura, quando a aplicação estiver em um estágio mais avançado de maturidade e com infraestrutura de produção estabilizada.
 
### 1.7 Requisitos de Servidor por Componente
 
Os requisitos abaixo foram estimados com base no padrão de **1 insert por estação a cada 5 minutos**, **até 5 parâmetros por insert**, **50–200 usuários simultâneos** no dashboard e **1 ano de retenção de dados**.
 
#### 1.7.1 Capacidade por Faixa de Estações
 
A tabela abaixo indica, para cada faixa de estações, o volume de dados gerado no PostgreSQL ao fim de 1 ano e quais componentes podem ou não compartilhar a mesma máquina.
 
| Faixa de estações | Registros/ano (PG) | Tamanho estimado (PG) | Podem compartilhar máquina | Devem ter máquina própria |
|-------------------|--------------------|-----------------------|----------------------------|---------------------------|
| **Até 20**        | ~5 M               | ~2 GB                 | Tudo junto é viável        | —                         |
| **20–50**         | ~7–13 M            | ~3–5 GB               | Receptor + MongoDB / Processador + Backend + Frontend | PostgreSQL começa a se beneficiar de isolamento |
| **50–150**        | ~13–40 M           | ~5–15 GB              | Receptor + MongoDB / Backend + Frontend | Processador e PostgreSQL isolados |
| **150–300**       | ~40–78 M           | ~15–30 GB             | Receptor + MongoDB / Backend + Frontend | Processador e PostgreSQL obrigatoriamente isolados |
| **300–500**       | ~78–130 M          | ~30–50 GB             | Receptor + MongoDB         | Todos os demais em máquinas próprias |
| **500+**          | ~130 M+            | ~50 GB+               | —                          | Todos isolados; Receptor pode precisar escalar horizontalmente |
 
> **Regras gerais:** Receptor e MongoDB podem sempre compartilhar máquina — comunicação local sem latência de rede. PostgreSQL nunca deve compartilhar com o Processador acima de 150 estações — ambos são intensivos em I/O simultaneamente. Backend e Frontend podem compartilhar até ~300 estações sem impacto relevante.
 
#### 1.7.2 Mínimo Aceitável — 3 Máquinas
 
Componentes agrupados por responsabilidade em três servidores, equilibrando custo e isolamento.
 
**Máquina 1 — Receptor de Dados + MongoDB**
 
| Componente    | RAM      | Armazenamento | Sistema Operacional     |
|---------------|----------|---------------|-------------------------|
| Receptor MQTT | 2 GB     | 20 GB SSD     | Ubuntu Server 22.04 LTS |
| MongoDB       | 4 GB     | 50 GB SSD     | Ubuntu Server 22.04 LTS |
| **Total**     | **6 GB** | **70 GB SSD** | —                       |
 
**Máquina 2 — Processador de Dados + Back-end + Front-end**
 
| Componente           | RAM      | Armazenamento | Sistema Operacional     |
|----------------------|----------|---------------|-------------------------|
| Processador de Dados | 4 GB     | 20 GB SSD     | Ubuntu Server 22.04 LTS |
| Back-end API         | 2 GB     | 20 GB SSD     | Ubuntu Server 22.04 LTS |
| Front-end            | 2 GB     | 20 GB SSD     | Ubuntu Server 22.04 LTS |
| **Total**            | **8 GB** | **60 GB SSD** | —                       |
 
**Máquina 3 — PostgreSQL**
 
| Componente  | RAM      | Armazenamento  | Sistema Operacional     |
|-------------|----------|----------------|-------------------------|
| PostgreSQL  | 4 GB     | 100 GB SSD     | Ubuntu Server 22.04 LTS |
| **Total**   | **4 GB** | **100 GB SSD** | —                       |
 
#### 1.7.3 Recomendado — 1 Máquina por Componente
 
Cada componente em sua própria máquina, com isolamento total de falhas e recursos dedicados.
 
| Máquina | Componente           | RAM       | Armazenamento  | Sistema Operacional     |
|---------|----------------------|-----------|----------------|-------------------------|
| 1       | Receptor MQTT        | 4 GB      | 20 GB SSD      | Ubuntu Server 22.04 LTS |
| 2       | MongoDB              | 8 GB      | 50 GB SSD      | Ubuntu Server 22.04 LTS |
| 3       | Processador de Dados | 8 GB      | 20 GB SSD      | Ubuntu Server 22.04 LTS |
| 4       | PostgreSQL           | 8 GB      | 100 GB SSD     | Ubuntu Server 22.04 LTS |
| 5       | Back-end API         | 4 GB      | 20 GB SSD      | Ubuntu Server 22.04 LTS |
| 6       | Front-end            | 2 GB      | 20 GB SSD      | Ubuntu Server 22.04 LTS |
| —       | **Total**            | **34 GB** | **230 GB SSD** | —                       |
 
#### 1.7.4 Comparativo
 
| Critério              | Mínimo Aceitável (3 máquinas)                       | Recomendado (6 máquinas)                            |
|-----------------------|-----------------------------------------------------|-----------------------------------------------------|
| **RAM total**         | 18 GB                                               | 34 GB                                               |
| **Armazenamento**     | 230 GB SSD                                          | 230 GB SSD                                          |
| **Isolamento**        | Falha na Máquina 2 derruba processador e back-end   | Falha em qualquer máquina não afeta as demais       |
| **Concorrência**      | Processador e back-end competem por CPU e RAM       | Recursos dedicados por componente                   |
| **Custo de hardware** | Menor (3 servidores)                                | Maior (6 servidores)                                |
| **Manutenção**        | Mais acoplada — deploy afeta múltiplos serviços     | Mais simples — escopo isolado por máquina           |
 
#### Vantagens e Desvantagens por Requisito
 
| Requisito        | ✅ Com o requisito atendido                                      | ❌ Sem o requisito                                                  |
|------------------|------------------------------------------------------------------|---------------------------------------------------------------------|
| **RAM adequada** | Processos operam sem swapping; suportam picos de carga          | Swapping degrada todos os serviços; risco de OOM em picos de alerta |
| **SSD**          | Baixa latência de I/O para MongoDB, PostgreSQL e logs           | HDD causa gargalo severo em workloads mistos de leitura e escrita   |
| **100 GB+ (PG)** | Acomoda crescimento histórico de medições por anos              | Disco cheio corrompe transações em andamento (perda de dados)       |
| **Ubuntu LTS**   | Suporte oficial a pacotes do MongoDB, PostgreSQL e Node.js      | Incompatibilidade de drivers e ausência de patches de segurança     |
 
---
 
## 2. Deploy Automático
 
O processo de deploy é totalmente automatizado por meio de um workflow configurado no **GitHub Actions**, utilizando **self-hosted runners instalados nos próprios servidores on-premise**.
O workflow cuida tanto do deploy em **staging** quanto em **produção**, de acordo com a branch afetada.
 
### 2.1 Política de Deploy
 
- Push na branch `release` → **Deploy em Staging** (automático)
- Push na branch `main` → **Deploy em Produção** (requer aprovação manual via GitHub Environments)
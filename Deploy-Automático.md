# Arquitetura e Deploy Automático
 
## 1. Arquitetura
 
A aplicação está hospedada em servidores **on-premise** (máquinas locais), escolhidos pelo controle total sobre o hardware, sem custo recorrente de cloud e acesso direto à rede interna. Por tratar-se de um projeto de caráter estratégico, toda a infraestrutura opera sobre **VMs isoladas**, garantindo isolamento, integridade e estabilidade entre os componentes.
 
O sistema operacional adotado é o **Red Hat Enterprise Linux (RHEL)**, escolhido por seu suporte empresarial oficial, certificação para ambientes de missão crítica e compatibilidade com o stack utilizado (MongoDB, Node.js).
 
Toda a infraestrutura é orquestrada via **GitHub Actions com self-hosted runner**, garantindo padronização, rastreabilidade e automação completa do pipeline.
 
### 1.1 Banco de Dados Relacional
 
O banco de dados relacional é de responsabilidade do cliente — a equipe de desenvolvimento entrega apenas o **schema versionado** (DDL com tabelas, índices, constraints, foreign keys e migrations). Toda a gestão de hardware, licenciamento, backup, replicação, disponibilidade e tuning do banco é de responsabilidade do cliente.
 
O tipo do banco ainda não foi confirmado. A definição do banco é um **pré-requisito técnico** do projeto: queries específicas de PostgreSQL (`ON CONFLICT DO UPDATE`, `JSONB`, window functions com sintaxe PG), o ORM utilizado e os drivers de conexão do Backend dependem diretamente dessa informação. Qualquer alteração no schema fora do processo de migration controlado pela equipe pode causar quebra silenciosa em produção.
 
**Requisitos mínimos que o banco do cliente deve atender:**
 
- Usuário de aplicação com permissões `SELECT`, `INSERT`, `UPDATE`, `DELETE` e `CREATE` em schema dedicado
- Acesso de rede à instância do banco a partir da VM do Backend e do Processador
- Versão compatível com o ORM adotado (a definir após confirmação do banco)
- Extensões necessárias habilitadas previamente pelo DBA do cliente (a detalhar após confirmação do banco)
 
### 1.2 Carga Esperada e Escalabilidade
 
O sistema foi projetado para suportar a carga combinada de três perfis de uso simultâneo:
 
- Usuários administradores acessando o painel de monitoramento e gerenciamento
- Usuários comuns acessando o site para visualização das informações e status do sistema
- Estações de monitoramento enviando dados continuamente para processamento e geração de alertas
 
O volume de alertas gerados é diretamente proporcional ao número de estações conectadas e às regras configuradas — em cenários críticos, múltiplos alertas podem ser disparados simultaneamente para todos os usuários cadastrados.
A capacidade máxima suportada pela infraestrutura atual não foi mensurada formalmente, pois os testes de carga e estresse estão previstos para uma etapa futura do projeto. A arquitetura foi dimensionada com margem de segurança para a demanda esperada no estágio atual, podendo escalar verticalmente ou horizontalmente conforme o número de estações, usuários e volume de alertas cresça ao longo do projeto.
 
### 1.3 Disponibilidade Regional
 
O sistema deve manter disponibilidade uniforme independentemente da região de acesso — não é aceitável que o serviço esteja disponível em uma região e indisponível em outra simultaneamente. A estratégia de infraestrutura para garantir essa restrição ainda está sendo definida e será documentada em versão futura deste documento.
 
### 1.4 Custos
 
Os custos estimados da infraestrutura são:
 
- **Servidores on-premise:** hardware próprio (custo único)
- **Red Hat Enterprise Linux:** licenciamento por VM (custo recorrente anual) — Standard ~US$ 879/VM/ano, Premium ~US$ 1.429/VM/ano
- **Banco de dados relacional:** responsabilidade do cliente (hardware, licença e operação)
- **Self-hosted Runner:** grátis — instalado diretamente no servidor
- **GitHub Actions:** grátis para repositórios públicos; minutos ilimitados para self-hosted runners
- **Energia e conectividade:** variável conforme contrato
 
| Cenário | VMs sob nossa responsabilidade | Licença RHEL Standard/ano | Licença RHEL Premium/ano |
|---------|-------------------------------|--------------------------|--------------------------|
| Padrão adotado (5 VMs) | Receptor, MongoDB, Processador, Backend, Frontend | ~US$ 4.395 | ~US$ 7.145 |
| Referência (2 VMs) | Receptor + MongoDB / Processador + Backend + Frontend | ~US$ 1.758 | ~US$ 2.858 |
| Homologação (espelho) | +2 a +5 VMs | +US$ 1.758–4.395 | — (Developer Sub gratuita) |
 
> O ambiente de homologação pode utilizar a **Red Hat Developer Subscription**, oficialmente permitida para uso produtivo em até 16 sistemas, sem custo — eliminando o licenciamento duplicado para o ambiente de testes.
 
### 1.5 Política de Dados e Segurança
 
- Todas as **rotas privadas** são protegidas por autenticação.
- Dados sensíveis — como senhas e tokens — são **armazenados como GitHub Secrets**, nunca no código.
- O self-hosted runner conecta ao GitHub **de dentro para fora** via HTTPS — nenhuma porta é aberta no firewall para receber conexões externas.
- O runner é executado sob um **usuário dedicado sem privilégios de root**, isolando o processo de deploy do restante do sistema.
- A política de persistência prevê que **todos os registros armazenados em produção devem ser mantidos**, garantindo integridade histórica e rastreabilidade.
 
### 1.6 Ambientes
 
O projeto opera em dois ambientes isolados: **Produção** e **Homologação**, cada um com VMs, banco de dados e configurações dedicadas.
 
#### 1.6.1 Produção
 
- Utilizado pelos usuários finais.
- O banco de dados **não pode ser apagado.**
- O deploy exige **aprovação manual** via GitHub Environments antes de ser executado.
 
#### 1.6.2 Homologação
 
- Usado pela equipe de desenvolvimento para testes de funcionalidades e validações pelo PO.
- O ambiente é **resetado a cada nova release**, mantendo sempre um estado limpo para homologações.
 
### 1.7 Diagrama da Arquitetura
 
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/911c5500-b603-4924-989a-3035dff998f5" />
 
### 1.8 Teste de Carga e Teste de Estresse
 
Os testes de carga e estresse não foram realizados durante este ciclo de desenvolvimento. Eles estão previstos para uma etapa futura, quando a aplicação estiver em um estágio mais avançado de maturidade e com infraestrutura de produção estabilizada.
 
### 1.9 Requisitos de Servidor por Componente
 
Todas as VMs fornecidas pelo cliente seguem a especificação padrão abaixo, aplicada uniformemente a cada componente:
 
| Recurso | Especificação por VM |
|---------|---------------------|
| RAM | 4 GB |
| CPU | 1 vCPU (single core) |
| Armazenamento | A partir de 30 GB SSD |
| Sistema Operacional | RHEL 9 |
 
Os requisitos abaixo foram estimados com base no padrão de **1 insert por estação a cada 5 minutos**, **até 5 parâmetros por insert**, **50–200 usuários simultâneos** no dashboard e **1 ano de retenção de dados**. O banco de dados relacional não está incluído pois é de responsabilidade do cliente.
 
#### 1.9.1 Capacidade por Faixa de Estações
 
Com 4 GB de RAM e single core por VM, o limite prático de cada componente é mais restrito do que em hardware dedicado. A tabela abaixo indica até quantas estações cada configuração suporta e o que começa a saturar primeiro.
 
| Faixa de estações | Registros/ano (banco do cliente) | Tamanho estimado | Gargalo esperado | Ação recomendada |
|-------------------|----------------------------------|------------------|------------------|------------------|
| **Até 20**        | ~5 M                             | ~2 GB            | Nenhum           | Configuração padrão é suficiente |
| **20–50**         | ~7–13 M                          | ~3–5 GB          | MongoDB (working set começa a pressionar 4 GB) | Monitorar uso de RAM do MongoDB |
| **50–150**        | ~13–40 M                         | ~5–15 GB         | Processador (single core CPU-bound em lotes grandes) | Reduzir tamanho do lote de processamento |
| **150–300**       | ~40–78 M                         | ~15–30 GB        | Processador + Backend competindo por CPU se na mesma VM | Garantir VMs separadas para Processador e Backend |
| **300–500**       | ~78–130 M                        | ~30–50 GB        | MongoDB sem RAM suficiente para working set | Solicitar VM com mais RAM para MongoDB |
| **500+**          | ~130 M+                          | ~50 GB+          | Todas as VMs no limite | Requer renegociação de specs com o cliente |
 
> **Restrição crítica do single core:** o Processador de Dados é o componente mais afetado — ele é CPU-bound por natureza (transformação e validação de dados em lote). Com 1 vCPU, workers paralelos não são viáveis. O tamanho do lote de processamento deve ser calibrado para não bloquear o event loop do Backend se ambos estiverem na mesma VM.
 
#### 1.9.2 Padrão Adotado — 1 VM por Componente (5 VMs)
 
Configuração obrigatória para este projeto, garantindo isolamento total de falhas e conformidade com os requisitos estratégicos do cliente. Cada VM opera com os recursos padrão especificados na seção 1.9.
 
| VM  | Componente           | RAM   | CPU          | Armazenamento | Sistema Operacional | Restrições                                               |
|-----|----------------------|-------|--------------|---------------|---------------------|----------------------------------------------------------|
| 1   | Receptor MQTT        | 4 GB  | 1 vCPU       | 30 GB SSD     | RHEL 9              | Expõe apenas porta MQTT para as estações                 |
| 2   | MongoDB              | 4 GB  | 1 vCPU       | 50 GB SSD     | RHEL 9              | Acessível apenas pelas VMs do Receptor e do Processador  |
| 3   | Processador de Dados | 4 GB  | 1 vCPU       | 30 GB SSD     | RHEL 9              | Acessa MongoDB e banco do cliente; sem exposição externa |
| 4   | Back-end API         | 4 GB  | 1 vCPU       | 30 GB SSD     | RHEL 9              | Acessa banco do cliente; expõe API apenas para o Frontend|
| 5   | Front-end            | 4 GB  | 1 vCPU       | 30 GB SSD     | RHEL 9              | Única VM com acesso público                              |
| —   | **Total**            | **20 GB** | **5 vCPUs** | **170 GB SSD** | —                  | —                                                        |
 
> O MongoDB recebe 50 GB de armazenamento (acima do mínimo de 30 GB) por ser o componente com maior pressão de disco — acumula documentos temporários das estações antes do processamento. Todos os demais componentes operam com o mínimo de 30 GB.
 
#### 1.9.3 Referência — 2 VMs (restrição de hardware)
 
Configuração mínima aceitável em cenários com restrição severa de hardware. Não recomendada para este projeto dado seu caráter estratégico. Com single core por VM, a coabitação de múltiplos processos intensivos aumenta significativamente o risco de degradação.
 
**VM 1 — Receptor de Dados + MongoDB**
 
| Componente    | RAM (compartilhada) | CPU    | Armazenamento | Sistema Operacional |
|---------------|---------------------|--------|---------------|---------------------|
| Receptor MQTT | ~1 GB               | 1 vCPU | —             | RHEL 9              |
| MongoDB       | ~3 GB               | 1 vCPU | —             | RHEL 9              |
| **VM Total**  | **4 GB**            | **1 vCPU (compartilhado)** | **50 GB SSD** | — |
 
**VM 2 — Processador de Dados + Back-end + Front-end**
 
| Componente           | RAM (compartilhada) | CPU    | Armazenamento | Sistema Operacional |
|----------------------|---------------------|--------|---------------|---------------------|
| Processador de Dados | ~2 GB               | 1 vCPU | —             | RHEL 9              |
| Back-end API         | ~1 GB               | 1 vCPU | —             | RHEL 9              |
| Front-end            | ~1 GB               | 1 vCPU | —             | RHEL 9              |
| **VM Total**         | **4 GB**            | **1 vCPU (compartilhado)** | **30 GB SSD** | — |
 
> **Atenção:** com 3 processos em 1 vCPU e 4 GB de RAM, qualquer burst do Processador (lote grande de dados) vai impactar diretamente o tempo de resposta do Backend e do Frontend. Essa configuração só é viável para cargas muito baixas (até ~20 estações).
 
#### 1.9.4 Comparativo
 
| Critério              | Referência (2 VMs)                                        | Padrão adotado (5 VMs)                              |
|-----------------------|-----------------------------------------------------------|-----------------------------------------------------|
| **RAM total**         | 8 GB (4 GB por VM)                                        | 20 GB (4 GB por VM)                                 |
| **CPUs**              | 2 vCPUs                                                   | 5 vCPUs                                             |
| **Armazenamento**     | 80 GB SSD                                                 | 170 GB SSD                                          |
| **Isolamento**        | Falha na VM 2 derruba processador, backend e frontend     | Falha em qualquer VM não afeta as demais            |
| **Concorrência**      | 3 processos disputam 1 vCPU e 4 GB na VM 2               | 1 processo por vCPU — sem disputa de recursos       |
| **Limite de estações**| ~20 estações com estabilidade                             | ~150 estações com estabilidade                      |
| **Custo RHEL/ano**    | ~US$ 1.758 (Standard)                                     | ~US$ 4.395 (Standard)                               |
| **Manutenção**        | Mais acoplada — deploy afeta múltiplos serviços           | Mais simples — escopo isolado por VM                |
 
#### 1.9.5 Vantagens e Desvantagens por Requisito
 
| Requisito             | ✅ Com o requisito atendido                                           | ❌ Sem o requisito                                                        |
|-----------------------|-----------------------------------------------------------------------|---------------------------------------------------------------------------|
| **VM por componente** | Falha isolada; recursos dedicados; deploy sem impacto cruzado        | Burst de qualquer processo degrada todos os outros na mesma VM            |
| **4 GB RAM por VM**   | Suficiente para carga esperada até ~150 estações por componente      | Menos RAM forçaria swap, degradando todos os processos da VM              |
| **SSD**               | Baixa latência de I/O para MongoDB e logs                            | HDD causa gargalo severo nas escritas em rajada do Receptor               |
| **RHEL**              | Suporte empresarial oficial, certificação para missão crítica        | Sem suporte formal, risco de incompatibilidade em atualizações            |
| **Banco do cliente**  | Responsabilidade e custo de infraestrutura DB eliminados do escopo   | Risco de schema drift e degradação de performance fora do nosso controle  |
 
---
 
## 2. Deploy Automático
 
O processo de deploy é totalmente automatizado por meio de um workflow configurado no **GitHub Actions**, utilizando **self-hosted runners instalados nos próprios servidores on-premise**.
O workflow cuida tanto do deploy em **homologação** quanto em **produção**, de acordo com a branch afetada.
 
### 2.1 Política de Deploy
 
- Push na branch `release` → **Deploy em Homologação** (automático)
- Push na branch `main` → **Deploy em Produção** (requer aprovação manual via GitHub Environments)
🛡️ Garantia de Qualidade (QA)

🏁 Introdução — Objetivo da Área de QA

A área de Garantia de Qualidade (QA) tem como principal objetivo assegurar a excelência do produto, tanto no que diz respeito à qualidade técnica do código quanto à eficiência e consistência dos processos de desenvolvimento e operação. A QA atua na prevenção de defeitos, garantindo que problemas sejam identificados e corrigidos antes de impactar o usuário final, otimizando os fluxos de trabalho para um desenvolvimento contínuo, automatizado e ágil.


📋 SCRUM

Realização Média de Dailys

Meta: ≥ 3 por semana

Por que é medido: A daily é a principal cerimônia de sincronização do time. Medir sua frequência garante que a cadência ágil está sendo respeitada e que impedimentos estão sendo levantados com regularidade, evitando que problemas fiquem ocultos por dias.

Como é medido: Lido automaticamente do discord_voice_log.json gerado pelo bot Discord. O metricas.py calcula a frequência semanal por sprint e exibe no card Dailys/semana do Pilar 1. Semáforo: ≥ 3/sem 🟢 · ≥ 2/sem 🟡 · < 2/sem 🔴.


Duração Média das Dailys

Meta: ≤ 20 min

Por que é medido: Uma daily que ultrapassa 20 minutos sistematicamente deixa de cumprir seu papel de alinhamento rápido e passa a funcionar como reunião de resolução de problemas, consumindo tempo produtivo do time desnecessariamente.

Como é medido: Campo duration_minutes de cada sessão no discord_voice_log.json. A média é calculada por sprint pelo metricas.py e exibida no card Duração média das dailys. Semáforo: ≤ 20 min 🟢 · ≤ 30 min 🟡 · > 30 min 🔴.


Presença Individual nas Dailys

Meta: ≥ 80% de presença

Por que é medido: Permite identificar membros com baixa participação nas cerimônias, possibilitando ação preventiva antes que o desalinhamento afete a entrega da sprint.

Como é medido: Cruzamento automático do mapa DISCORD_TO_GITHUB com os participantes registrados em cada sessão do discord_voice_log.json. O resultado aparece como pill colorida no card de cada membro no Pilar 3. Semáforo: ≥ 80% 🟢 · ≥ 50% 🟡 · < 50% 🔴.


🔍 PADRÃO DE CÓDIGO

Taxa de Sucesso no Lint e Quality Gate (CI/CD)

Meta: Taxa de sucesso ≥ 80% · Job failure rate ≤ 10%

Por que é medido: Indica se os desenvolvedores estão verificando o padrão do código e resolvendo Code Smells localmente. Falhas altas no CI geram ruído e tempo de processamento desnecessário nas Actions. Uma taxa alta de falha nos workflows indica problemas de configuração de ambiente, falhas de autenticação com o servidor ou instabilidade nos runners.

Como é medido: Totalmente automatizado pelo metricas.py. A GitHub Actions API retorna todos os workflow runs do período para cada repositório. São calculados: success rate (runs bem-sucedidos ÷ total) e job failure rate (runs com falha ÷ total). Ambos são exibidos em cards dedicados no Pilar 2 e no stat CI ok% de cada card de serviço, com recálculo por sprint via details[]. Semáforo success rate: ≥ 80% 🟢 · ≥ 60% 🟡 · < 60% 🔴. Semáforo failure rate: ≤ 10% 🟢 · ≤ 25% 🟡 · > 25% 🔴.


Quality Gate & Cobertura — SonarCloud

Meta: QG OK em todos os repos · Cobertura ≈ 100% nas camadas críticas

Por que é medido: O SonarCloud atua como portão de qualidade automático, bloqueando merges na branch principal se o código novo contiver vulnerabilidades, bugs ou code smells críticos. O foco em fluxos core concentra o esforço de teste onde o risco tem maior impacto para o negócio.

Como é medido: Automatizado via SonarCloud API (requer SONAR_TOKEN no .env). O metricas.py consulta /api/qualitygates/project_status e /api/measures/component para cada repositório, coletando: status do Quality Gate (OK/ERROR), cobertura de testes, bugs, vulnerabilidades, code smells e duplicações. Os dados são exibidos como pills coloridas em cada card de serviço no dashboard. Se o token não estiver configurado, os cards mostram "sem dados" sem quebrar o script. Semáforo cobertura: ≥ 80% 🟢 · ≥ 50% 🟡 · < 50% 🔴.


Code Review — Taxa de Reprovação

Meta: ≤ 10%

Por que é medido: PRs que recebem Changes Requested com frequência indicam que o código está chegando ao review com problemas de arquitetura, lógica ou legibilidade, apontando possíveis déficits de alinhamento técnico na equipe.

Como é medido: Contabilização automática de PRs que receberam ao menos uma revisão com state = CHANGES_REQUESTED dividida pelo total de reviews no período. Calculado a partir do github.review_time.details[] e exibido no Pilar 4 do dashboard.


🧪 TESTES

Cobertura de Testes (Coverage) em Fluxos Principais

Meta: ≈ 100% nas camadas críticas (ex: Services)

Por que é medido: O foco em fluxos core concentra o esforço de teste onde o risco tem maior impacto para o negócio. Garantir a cobertura nas lógicas de negócio evita regressões.

Como é medido: Completamente automatizado. O Vitest ou pytest gera o relatório lcov.info nas execuções de CI, que é lido e consolidado de forma visual pelo dashboard do SonarCloud. A porcentagem exata de linhas testadas na Master é coletada pelo metricas.py via SonarCloud API e exibida como pill colorida em cada card de serviço.


Taxa de Sucesso do Pipeline de Testes

Meta: 100% de passagem para autorizar Merges

Por que é medido: Builds falhando indicam submissão de código quebrado. Acompanhar isso ajuda a educar o time a rodar testes locais antes de abrir o Pull Request.

Como é medido: Coberto pela coleta de pipeline stats do metricas.py (GitHub Actions API). O success rate exibido no dashboard engloba todos os workflows, incluindo os de testes. A aprovação da Action é requisito obrigatório (Status Check) no GitHub para habilitar o botão de Merge.


🚀 DEPLOY E INFRAESTRUTURA DE CI/CD

Deploy Frequency

Meta: Crescente sprint a sprint

Por que é medido: Quantas vezes o código chegou ao branch principal por semana. Quanto maior a frequência, mais iterações entregues e menor o risco por entrega. Uma das quatro métricas DORA de engenharia de software.

Como é medido: Automatizado pelo metricas.py. Contagem de commits de Merge na branch default de cada repositório via GitHub API. Exibido no card Deploy frequency do Pilar 2.


Lead Time for Change

Meta: ≤ 3 dias

Por que é medido: Tempo do primeiro commit até o merge no branch principal. Uma das quatro métricas DORA — indica a agilidade end-to-end do processo de desenvolvimento.

Como é medido: Automatizado pelo metricas.py. Diferença entre o timestamp do commit mais antigo do PR e o merged_at. Exibido no card Lead time for change do Pilar 2 com recálculo por sprint via details[]. Semáforo: ≤ 3d 🟢 · ≤ 7d 🟡 · > 7d 🔴.


Taxa de Falha nos Jobs (Job Failure Rate)

Meta: ≤ 10% (idealmente 0% nos deploys de produção)

Por que é medido: Mede a estabilidade, saúde e confiabilidade das esteiras de integração e entrega contínua. Uma taxa alta de falha nos workflows de Deploy (ex: deploy-release, deploy-production) indica problemas de configuração de ambiente, falhas de autenticação com o servidor ou instabilidade nos runners.

Como é medido: Totalmente automatizado pelo metricas.py via GitHub Actions API. Contagem de runs com conclusion = failure ÷ total de runs no período. Exibido no card Job failure rate do Pilar 2 e no stat CI ok% de cada card de serviço, com breakdown por repositório. Semáforo: ≤ 10% 🟢 · ≤ 25% 🟡 · > 25% 🔴.
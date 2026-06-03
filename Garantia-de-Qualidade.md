🛡️ Garantia de Qualidade (QA)
🏁 Introdução — Objetivo da Área de QA

A área de Garantia de Qualidade (QA) tem como principal objetivo assegurar a excelência do produto, tanto no que diz respeito à qualidade técnica do código quanto à eficiência e consistência dos processos de desenvolvimento e operação. A QA atua na prevenção de defeitos, garantindo que problemas sejam identificados e corrigidos antes de impactar o usuário final, otimizando os fluxos de trabalho para um desenvolvimento contínuo, automatizado e ágil.

1. SCRUM
Realização Média de Dailys

Meta: ≥ 3 por semana

Por que é medido: A daily é a principal cerimônia de sincronização do time. Medir sua frequência garante que a cadência ágil está sendo respeitada e que impedimentos estão sendo levantados com regularidade, evitando que problemas fiquem ocultos por dias.

Como é medido: Via bot integrado ao Discord. Ao final da sprint, calcula-se a média de realizações.

Duração Média das Dailys

Meta: ≤ 20 min

Por que é medido: Uma daily que ultrapassa 20 minutos sistematicamente deixa de cumprir seu papel de alinhamento rápido e passa a funcionar como reunião de resolução de problemas, consumindo tempo produtivo do time desnecessariamente.

Como é medido: A duração em minutos é cronometrada e registrada via bot no Discord após a realização, compondo a média da sprint.

Aderência ao Sprint Burndown

Meta: Abaixo da linha guia.

Por que é medido: Avalia o ritmo diário de entrega (velocidade) da equipe. Um burndown que só cai no último dia indica efeito "síndrome do estudante" (mini-cascata na sprint), o que gera gargalos no Code Review e aumenta o risco de falhas por pressa. O burndown saudável garante entregas contínuas e fracionadas.

Como é medido: Extraído diretamente do gráfico de Sprint Burndown gerado automaticamente pelo Jira com base na conclusão de tarefas dia após dia.

2. GIT
Taxa de Commits Padronizados

Meta: 100%

Por que é medido: Commits que seguem o padrão convencionado (ex: tipo[branch]: descrição) permitem rastrear o histórico com clareza e gerar changelogs automáticos. Sem padronização, o histórico do repositório perde valor como documentação.

Como é medido: 100% automatizado pelo Commitlint integrado via Husky. O desenvolvedor é tecnicamente bloqueado no terminal local e não consegue realizar o push se o commit estiver fora do padrão, garantindo a conformidade total da métrica.

3. PADRÃO DE CÓDIGO
Taxa de Sucesso no Lint e Quality Gate

Meta: Taxa de rejeição nos PRs ≤ 10%

Por que é medido: Indica se os desenvolvedores estão verificando o padrão do código (ESLint) e resolvendo Code Smells localmente. Falhas altas no CI geram ruído e tempo de processamento desnecessário nas Actions.

Como é medido: Analisado através das execuções do GitHub Actions e do SonarCloud. O SonarCloud atua como Quality Gate, bloqueando merges na branch principal se o código novo contiver vulnerabilidades, bugs ou code smells críticos.

Code Review — Taxa de Reprovação

Meta: ≤ 10%

Por que é medido: PRs que recebem Changes Requested com frequência indicam que o código está chegando ao review com problemas de arquitetura, lógica ou legibilidade, apontando possíveis déficits de alinhamento técnico na equipe.

Como é medido: Contabilização de PRs que receberam ao menos uma revisão com status de bloqueio (Changes Requested) dividida pelo total de PRs fechados no período.

4. TESTES
Cobertura de Testes (Coverage) em Fluxos Principais

Meta: ≈ 100% nas camadas críticas (ex: Services)

Por que é medido: O foco em fluxos core concentra o esforço de teste onde o risco tem maior impacto para o negócio. Garantir a cobertura nas lógicas de negócio evita regressões.

Como é medido: Completamente automatizado. O Vitest ou pytest gera o relatório lcov.info nas execuções de CI, que é lido e consolidado de forma visual pelo dashboard do SonarCloud, apresentando a porcentagem exata de linhas testadas na Master.

Taxa de Sucesso do Pipeline de Testes

Meta: 100% de passagem para autorizar Merges.

Por que é medido: Builds falhando indicam submissão de código quebrado. Acompanhar isso ajuda a educar o time a rodar testes locais antes de abrir o Pull Request.

Como é medido: Através dos gatilhos do GitHub Actions (ex: npm run test:unit) configurados no pipeline. A aprovação da Action é requisito obrigatório (Status Check) no GitHub para habilitar o botão de Merge.

5. DEPLOY E INFRAESTRUTURA DE CI/CD
Taxa de Falha nos Jobs (Job Failure Rate)

Meta: ≤ 10% (Idealmente 0% nos deploys de produção)

Por que é medido: Mede a estabilidade, saúde e confiabilidade das nossas esteiras de integração e entrega contínua. Uma taxa alta de falha nos workflows de Deploy (ex: deploy-release, deploy-production) indica problemas de configuração de ambiente, falhas de autenticação com o servidor ou instabilidade nos runners.

Como é medido: Monitorado diretamente pelo painel de Actions Performance Metrics do GitHub Insights, que calcula automaticamente o percentual de quebras de cada workflow.
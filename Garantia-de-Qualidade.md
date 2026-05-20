# 🛡️ Garantia de Qualidade (QA)

**🏁 Introdução — Objetivo da Área de QA**

A área de **Garantia de Qualidade (QA)** tem como principal objetivo assegurar a **excelência do produto**, tanto no que diz respeito à **qualidade técnica do código** quanto à eficiência e **consistência dos processos de desenvolvimento e operação**. A QA atua na prevenção de defeitos, garantindo que problemas sejam identificados e corrigidos antes de impactar o usuário final e otimizando os fluxos de trabalho para um desenvolvimento contínuo e ágil.

**1. SCRUM**

**Realização Média de Dailys**
Meta: ≥ 3 por semana

- **Por que é medido:** A daily é a principal cerimônia de sincronização do time. Medir sua frequência garante que a cadência ágil está sendo respeitada e que impedimentos estão sendo levantados com regularidade, evitando que problemas fiquem ocultos por dias.
- **Como é medido:** O Scrum Master registra após cada daily se ela foi realizada, diretamente na planilha de controle. Ao final da sprint, calcula-se a média de realizações com base nos registros.

---

**Duração Média das Dailys**
Meta: ≤ 20 min

- **Por que é medido:** Uma daily que ultrapassa 20 minutos sistematicamente deixa de cumprir seu papel de alinhamento rápido e passa a funcionar como reunião de resolução de problemas, consumindo tempo produtivo do time desnecessariamente.
- **Como é medido:** A duração em minutos é registrada pelo Scrum Master na planilha de controle após a realização. A média é calculada automaticamente na planilha ao longo da sprint.

---

**User Stories Entregues (Say/Do Ratio)**
Meta: ≥ 90%

- **Por que é medido:** Mede a previsibilidade e confiabilidade do time: o quanto é entregue daquilo que foi comprometido na Planning. Uma taxa baixa indica problemas de estimativa, escopo mal definido ou impedimentos não tratados a tempo.
- **Como é medido:** Na Planning, todas as User Stories comprometidas são registradas na planilha de controle. No Sprint Review, marca-se quais foram efetivamente entregues.

**2. GIT**

**Taxa de Commits Padronizados**
Meta: ≥ 95% (meta ideal: 100%)

- **Por que é medido:** Commits que seguem o padrão `tipo[branch]: descrição` permitem rastrear o histórico de mudanças com clareza, gerar changelogs automáticos e entender rapidamente o propósito de cada alteração. Sem padronização, o histórico do repositório perde valor como documentação do projeto.
- **Como é medido:** O Commitlint, integrado ao pipeline via Husky, valida automaticamente cada commit no momento do push.

**3. PADRÃO DE CÓDIGO**

**Taxa de Sucesso no Lint (Pipeline)**
Meta: Taxa de rejeição ≤ 10%

- **Por que é medido:** Indica se os desenvolvedores estão verificando o padrão do código localmente antes de abrir um PR. Uma taxa alta de falhas por lint no pipeline significa que o time está delegando ao CI uma validação que deveria acontecer antes, gerando ruído e retrabalho desnecessário no fluxo de entrega.
- **Como é medido:** A cada PR aberto, o GitHub Actions executa o ESLint automaticamente. Os builds que reprovam exclusivamente por falha de lint são contabilizados e a taxa é calculada por: *(PRs reprovados por lint ÷ total de PRs abertos) × 100*, consolidado por sprint na planilha.

---

**Code Review — Taxa de Reprovação**
Meta: ≤ 10%

- **Por que é medido:** PRs que recebem "Changes Requested" com frequência indicam que o código está chegando ao review com problemas de qualidade, arquitetura ou legibilidade. Uma taxa elevada aponta déficit técnico no time ou ausência de critérios claros de qualidade no desenvolvimento.
- **Como é medido:** Via GitHub API, são contabilizados os PRs que receberam ao menos uma revisão com status "Changes Requested" no período da sprint. A taxa é calculada por: *(PRs com "Changes Requested" ÷ total de PRs revisados) × 100*, consolidado ao final de cada sprint.

**4. TESTES**

**Cobertura de Testes em Fluxos Principais**
Meta: 100% nos fluxos core

- **Por que é medido:** Cobrir 100% do código indiscriminadamente é inviável e pouco efetivo. O foco nos fluxos principais — camadas de serviço e endpoints críticos (POST, PUT, DELETE) — concentra o esforço de teste onde o risco de defeito tem maior impacto para o usuário e para o negócio.
- **Como é medido:** O Vitest (Node.js) e o Pytest com pytest-cov (Python) geram relatórios de cobertura a cada execução do pipeline no GitHub Actions. Os relatórios são filtrados para a service layer e os endpoints vitais. A cobertura consolidada é enviada automaticamente para a planilha de acompanhamento ao final de cada build.

---

**Taxa de Sucesso do Pipeline de Testes**
Meta: = 100%

- **Por que é medido:** Builds que falham com frequência indicam que código instável está sendo submetido sem validação prévia adequada. Acompanhar essa taxa mede a maturidade do time na entrega: um time maduro raramente quebra o pipeline de primeira.
- **Como é medido:** O GitHub Actions registra o resultado de cada build disparado por push ou PR.
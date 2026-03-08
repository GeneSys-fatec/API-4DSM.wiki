## 📜 Documentação Geral de Processos
Este documento apresenta a estrutura dos processos utilizados no desenvolvimento do projeto, contemplando a metodologia de trabalho, o controle de versionamento e o fluxo de desenvolvimento adotado pela equipe.

![Fluxograma do Processo de Desenvolvimento](https://github.com/user-attachments/assets/26d977a8-6730-41db-ad19-6206cb5537a4)

## 📁 Estrutura de Processos 
O desenvolvimento do projeto é organizado em três pilares fundamentais:
1. **Metodologia Ágil (Scrum)**
2. **Controle de Versão (Semantic Versioning)**
3. **Fluxo de Desenvolvimento (Git Flow)**

<br>
 
## 🧩 1. Metodologia Ágil (Scrum)
A Metodologia Scrum estabelece conjuntos de regras e práticas de gestão para gerenciar projetos complexos, especialmente no desenvolvimento de software. 
É baseado em **pequenos ciclos de tempo** chamados **Sprint**, onde se trabalha para alcançar objetivos bem definidos. 

### 🔹 Papéis 

**Product Owner:**

- Responsável por maximizar o valor do produto.
- Define prioridades, gerencia o Product Backlog e é o principal contato com os stakeholders.

**Scrum Master**: 

- Atua como facilitador e coach da equipe.
- Remove impedimentos e garante que o time siga corretamente as práticas Scrum.

**Equipe de Desenvolvimento**: 

- Time auto-organizado e multifuncional.
- Entrega incrementos do produto a cada Sprint, com foco em qualidade e valor.

### 🔹 Eventos

| Evento               | Descrição |
|----------------------|------------|
| **Sprint** | Ciclo fixo de 3 semanas onde um incremento é criado. |
| **Sprint Planning** | Define o que será feito e como será feito na Sprint. |
| **Daily Scrum** | Reunião diária (15 min) para alinhar:<br>• O que fiz?<br>• O que farei?<br>• Existe algum impedimento? |
| **Sprint Review** | Apresentação do que foi desenvolvido + coleta de feedback. |
| **Sprint Retrospective** | Reflexão sobre o processo e definição de melhorias para a próxima Sprint. |

### 🔹 Artefatos 

| Artefato | Descrição |
|----------|------------|
| **Product Backlog** | Lista priorizada de tudo que precisa ser desenvolvido no produto. Gerenciado pelo Product Owner (PO). |
| **Sprint Backlog** | Itens do Product Backlog escolhidos para a Sprint + plano de execução. |
| **Incremento** | Resultado final da Sprint. Deve estar pronto para uso e atender à Definition of Done (DoD). |

📍Documentação Completa → <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Metodologia-Ágil'>Metodologia Ágil (Scrum)</a>

<br>

## 🏷️ 2. Controle de Versão

### Versionamento Semântico (`x.y.z`)
- `x` (Major): Mudanças que quebram compatibilidade
- `y` (Minor): Novas funcionalidades compatíveis
- `z` (Patch): Correções e ajustes menores

### Exemplos
- `1.2.5` → `1.2.6` (correção de bug)
- `1.2.6` → `1.3.0` (nova funcionalidade)
- `1.3.2` → `2.0.0` (mudança incompatível)

<br>

📍Documentação Completa → <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Controle-de-Versão'>Controle de Versão</a>

<br>

## 🌿 3. Estratégia de Branches

**Fluxo de Criação de Branch e Processo de Merge**
1. Cria a branch: `git checkout develop` → `git pull origin develop` → `git checkout -b GEN-001`;
2. Desenvolver a tarefa e **testar** localmente;
3. Criar Pull Request (PR) para a `develop`;
4. Alterar a tarefa para o status _Em revisão_;
5. Após a aprovação de code review e teste (homologação), concluir a PR da `develop`;
6. Criar PR da develop para a branch `release`;
7. Realizar testes finais na `release`;
8. Após a aprovação da release, realizar o merge da release para a `master`;
9. Alterar a tarefa para o status _Concluído_.

| Branch | Descrição |
|------------|------------|
| **GEN-001**  | Branch criada por tarefa (numeração de acordo com a task no Jira). |
| **develop**  | Branch de desenvolvimento. |
| **release**  | Criada a partir da `develop` → utilizada para testes finais, correções de bugs e ajustes antes do merge na `master`. |
| **master**  | Branch principal de produção. |

📍Documentação Completa → <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Fluxo-de-Desenvolvimento'>Fluxo de Desenvolvimento</a>

<br>

## 🔁 4. Fluxo de Tarefa
Este fluxo define como uma tarefa avança desde o início do desenvolvimento até a aprovação final, com etapas claras de execução, validação interna, code review, homologação e decisão final. Cada etapa tem um responsável, um status e critérios objetivos para aprovação ou reprovação.

**1. Desenvolvedor A**
- Pega a tarefa → muda status para `Em andamento`.
- Após feito e **testado**, cria **PR** para a **develop** com a **mesma branch (da tarefa)**.
- Ao concluir → muda status para `Em revisão`.

**2. Desenvolvedor B**
- Faz a revisão/validação (code review).
- Se reprovado → muda para “Reprovado” (avisa o desenvolvedor A).
- Se aprovado → faz merge na **develop** e testa para **verificar o funcionamento**.

**3. Desenvolvedor B/C/D**
- Cria PR da **develop** para a **release**.
- Realiza **testes finais (homologação)** na release.
- Se reprovado → muda para “Reprovado” (avisa o desenvolvedor A).
- Se aprovado → aprova o Pull Request com a mensagem _“Aprovado! 👍”_.

**4. Final - Desenvolvedor A**
- Após a aprovação da **release**, o Desenvolvedor A executa o **merge para a master** (”produção”), e muda o status da tarefa para `Concluído`.

### Fluxo de Priorização
```
Product Backlog → Sprint Planning → Sprint Backlog → Tasks → Desenvolvimento
```

<br>

## ✅ 5. DoR e DoD 
### Definition of Ready
Uma tarefa é considerada **pronta para ser iniciada** quando:
- [x]  História bem definida e escrita no formato: “Como [tipo de usuário], quero [funcionalidade], para [benefício esperado]”.
- [x]  Dados de teste definidos.
- [x]  Mockups ou fluxos UX disponíveis.
- [x]  Regras de negócio claras.
- [x]  Estimada pela equipe (Story Points definidos).
- [x]  Critérios de aceitação definidos.

### Definition of Done
Uma tarefa é considerada **pronta** quando:
- [x]  Código revisado e integrado.
- [x]  Testes unitários aprovados.
- [x]  Critérios de aceitação atendidos.
- [x]  Regras de negócio respeitadas.
- [x]  Documentação atualizada.
- [x]  Interface implementada conforme mockups.

<br>

## 🔍 6. Code Review

**Checklist de Revisão**

☑️ O código está claro e legível?

☑️ Há testes cobrindo as mudanças?

☑️ A documentação foi atualizada (se necessário)?

☑️ O código segue os padrões do projeto?

☑️ Há impacto em outras partes do sistema?

<br>

**💬 Tipos de Comentários** 

1. **Melhoria**
- **Objetivo**: Sugestão de melhoria não obrigatória de acordo com os padrões de código.
- **Exemplo**: “Melhoria: talvez usar const aqui, já que o valor não muda”.
- **Uso**: Pode ser ignorado se houver justificativa, mas geralmente melhora a qualidade.
- **Impede Aprovação**: Não!

2. **Correção/Erro**
- **Objetivo**: Apontar algo que precisa ser corrigido.
- **Exemplo**: “Erro: essa função não trata o caso de null, o que pode causar exceção”.
- **Uso**: Deve ser resolvido antes do merge.
- **Impede Aprovação**: Sim!

3. **Dúvida**
- **Objetivo**: Pedir esclarecimento.
- **Exemplo**: “Dúvida: por que usamos any aqui? Há um motivo específico?”.
- **Uso**: Ajuda a entender decisões de implementação.
- **Impede Aprovação**: Sim!

4. **Aprovado**
- **Objetivo**: Indicar que o código está pronto para ser mesclado.
- **Exemplo**: “Aprovado! 👍”.
- **Uso**: Sinal verde para o merge.

<br>

## 🚀 7. Deploy (CI/CD)

📍Documentação Completa → <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Deploy-Automático'>Deploy Automático</a>

<br>

## 📊 8. Métricas de Processo
### Métricas do Projeto

| Métrica | Meta | Descrição |
|--------|------|-----------|
| **Velocity** | Crescente | Pontos entregues por sprint. |
| **CFR (Change Failure Rate)** | ≤ 10% | Taxa de falhas em mudanças. |
| **MTTR** | ≤ 72h | Tempo médio de correção de falhas. |
| **Deploy Frequency** | ≥ 1/semana | Frequência de deploys do sistema. |
| **Code Review Time** | ≤ 24h | Tempo médio para revisão de Pull Requests. |

📍Documentação Completa → <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Garantia-de-Qualidade'>Garantia de Qualidade (QA)</a>

<br>

## ⚙️ 9. Ferramentas de Gestão
### Atlassian Jira
- Board Scrum com colunas (To Do, In Progress, Review, Done)
- Épicos para agrupamento de funcionalidades
- User Stories vinculadas a requisitos
- Tasks vinculadas a User Stories
- Dashboards de métricas

### GitHub
- Repositórios de código
- Pull Requests e code review
- GitHub Actions para CI/CD
- Issues para bugs e melhorias

### Documentação
- Wiki do GitHub para documentação técnica
- Swagger para documentação de API
- README para guias de início rápido

<br>

## 📚 10. Documentação Relacionada

- <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Metodologia-Ágil'>Metodologia Ágil (Scrum)</a>
- <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Controle-de-Versão'>Controle de Versão</a>
- <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Fluxo-de-Desenvolvimento'>Fluxo de Desenvolvimento</a>
- <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Deploy-Automático'>Deploy Automático</a>
- <a href='https://github.com/GeneSys-fatec/API-4DSM/wiki/Garantia-de-Qualidade'>Garantia de Qualidade (QA)</a>

---
Essa estrutura integrada contribui para maior organização, qualidade e eficiência ao longo de todo o ciclo de desenvolvimento do projeto.


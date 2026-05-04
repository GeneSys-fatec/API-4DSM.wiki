# Bem-vindo ao Projeto ClimaSense!

Esta é a documentação oficial do **Projeto ClimaSense**, uma solução completa de monitoramento meteorológico desenvolvida pela equipe GeneSys em parceria com a empresa Tecsus.

Aqui você encontrará todas as informações necessárias para entender o funcionamento do produto, seu contexto de negócio, além de diretrizes técnicas para desenvolvimento e processos relacionados a DevOps.

Esta Wiki foi organizada para facilitar o dia a dia da equipe, centralizando informações importantes e orientando novos membros no entendimento do ecossistema, regras e padrões utilizados.

---
 
### 🧭 Navegação Rápida

| Seção | Descrição |
|-------|-----------|
| 📦 [Documentação do Produto](#) | Visão geral do sistema, problema abordado, solução proposta, requisitos funcionais e não funcionais e guia de uso. |
| 🏗️ [Documentação da Arquitetura](#) | Estrutura técnica do sistema, componentes, fluxo de dados, modelagem, stack tecnológica e rotas. |
| 🔄 [Processo de Desenvolvimento](#) | Metodologia ágil (Scrum), organização das sprints e fluxo de desenvolvimento. |
| 📋 [Relatório de Entregas](#) | Evolução do projeto com entregas realizadas em cada sprint. |
| ⚙️ [DevOps & Qualidade](#) | Práticas de testes, integração contínua (CI), deploy automático e garantia de qualidade (QA). |
 
---
### O que você encontrará aqui:

**📦 Documentação do Produto**

Nesta seção você entenderá:

- O contexto do projeto, incluindo o problema de negócio e a solução proposta.
- As principais funcionalidades do sistema. 
- O backlog do produto e sua organização.
- Os requisitos funcionais e não funcionais que guiam o desenvolvimento.
- Guia de uso do sistema.

---

**🏗️ Documentação da Arquitetura**

Aqui você encontrará a visão técnica completa do sistema:

- A modelagem de dados e a descrição das principais tabelas.
- A arquitetura do sistema com seus componentes e responsabilidades.
- O fluxo de dados, desde a coleta nas estações até a visualização.
- O funcionamento do sistema na prática.
- A stack tecnológica utilizada em cada camada.
- Documentação das rotas da API.

---


**🔄 Documentação do Processo de Desenvolvimento**

Nesta seção estão definidos os padrões de trabalho da equipe:

- A metodologia ágil (Scrum) utilizada no projeto.
- Papéis, cerimônias e artefatos do processo.
- O fluxo de desenvolvimento com Git Flow.
- Padrões de: branches, commits, pull requests (PR).
- Processo completo desde a tarefa até o deploy.
- Boas práticas de versionamento, organização e segurança.

---

**📋 Relatório de Entregas**

Aqui você pode acompanhar a evolução do projeto:

- Objetivos definidos para cada sprint.
- Funcionalidades entregues.
- Resultados alcançados.
- Progresso incremental da solução.

---

**⚙️ Documentação de DevOps & Qualidade**

Esta seção descreve como garantimos qualidade e confiabilidade:

- Rastreabilidade de requisitos entre backlog e entregas.
- Estratégias de testes unitários.
- Processo de Integração Contínua (CI).
- Estratégia de deploy automático.
- Práticas de garantia de qualidade (QA).
- Organização dos ambientes (desenvolvimento, homologação e produção).

---

### 🏗️ Estrutura da Wiki

```text
Home
│
├─ Documentação do Produto
│   ├─ Sobre
│   │   ├─ Contexto do Projeto (problema de negócio e solução proposta)
│   │   ├─ Principais Funcionalidades
│   │   └─ Backlog do Produto
│   │
|   ├─ Requisitos
│   │   ├─ Requisitos Funcionais
│   │   └─ Requisitos Não Funcionais
|   |
│   └─ Guia de Uso
│
├─ Documentação da Arquitetura
│   ├─ Modelagem de Dados
│   │   ├─ Diagrama (DER)
│   │   ├─ Descrição das Tabelas
│   │   └─ Relacionamentos Resumidos 
│   │
│   ├─ Arquitetura do Sistema
│   │   ├─ Visão Geral
│   │   ├─ Componentes do Sistema
|   |   ├─ Fluxo de Dados
|   |   ├─ Funcionamento na Prática
│   │   └─ Stack Tecnológica 
|   |
│   └─ Documentação das Rotas
│
├─ Documentação do Processo de Desenvolvimento
│   ├─ Metodologia Ágil (Scrum)
│   │   ├─ Sobre a metodologia
│   │   ├─ Principais componentes do Scrum (papéis, artefatos, eventos)
|   |   ├─ Ferramentas de Gestão (Jira, GitHub)
│   │   └─ Fluxo de Trabalho - Passo a Passo
│   │
│   └─ Fluxo de Desenvolvimento
│       ├─ Estratégia de Branches 
│       ├─ Padrão de Nomenclatura de Branches
│       ├─ Padrão de Commits
│       ├─ Pull Request (PR)
│       ├─ Fluxo Completo de Desenvolvimento
│       └─ Boas Práticas
│
├─ Relatório de Entregas
│   ├─ Sprint 1
│   │   ├─ Objetivos
│   │   ├─ Funcionalidades Entregues
|   |   ├─ Resultados
│   │   └─ Métricas do Time
|   |
|   ├─ Sprint 2
│   │   ├─ Objetivos
│   │   ├─ Funcionalidades Entregues
|   |   ├─ Resultados
│   │   └─ Métricas do Time
│   │
│   └─ Sprint 3
│       ├─ Objetivos
│       ├─ Funcionalidades Entregues
|       ├─ Resultados
│       └─ Métricas do Time
│
└─ Documentação de DevOps & Qualidade
    ├─ Rastreabilidade de Requisitos
    ├─ Testes Unitários
    ├─ Deploy Automático
    ├─ Integração Contínua (CI)
    └─ Garantia de Qualidade (QA)

```

---

<p align="center">
  Desenvolvido pela <strong>GeneSys</strong> em parceria com a <strong>Tecsus</strong><br>
  Fatec São José dos Campos - 4º Semestre
</p>
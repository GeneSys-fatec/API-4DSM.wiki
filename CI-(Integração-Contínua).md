## 📌 O que é CI (Integração Contínua)?

A **Integração Contínua (Continuous Integration - CI)** é uma prática de desenvolvimento de software que garante a integração frequente, automatizada e segura de novas alterações aos repositórios.

O principal objetivo do CI é reduzir o tempo de feedback. Em vez de descobrir erros semanas após o desenvolvimento, o sistema valida o código em questão de minutos, permitindo identificar falhas quase imediatamente.

<br>

## ⚙️ Gatilhos de Execução (Triggers)

O pipeline de CI monitora o repositório e é acionado automaticamente por eventos, sem necessidade de execução manual.

Eventos que disparam o CI:
* Abertura de um Pull Request (PR).
* Envio de novos commits (pushs) para um PR já aberto.

Branches monitoradas:
* master (Versão estável/Produção)
* release (Versão de homologação/Testes)
* develop (Versão de Desenvolvimento)

<br>

## 🚦 Regras de Aprovação

Para garantir a estabilidade do sistema, um Pull Request só receberá a permissão de Merge (integração definitiva) se cumprir todos os seguintes critérios de qualidade:

* Pipeline de CI executado com sucesso (Zero falhas nas etapas).
* 100% de cobertura dos testes do fluxo principal.
* Revisão de Código (Code Review) aprovada por pelo menos dois membros da equipe.

<br>

## 🔄 Etapas do Pipeline

| Etapa | Nome técnico | Descrição |
| :--- | :--- | :--- |
| **1. Gatilho** | *Trigger* | O servidor detecta o evento (Pull Request) e provisiona um ambiente para a execução. |
| **2. Preparação** | *Checkout & Setup* | O ambiente virtual baixa o código do repositório e configura os runtimes e compiladores necessários para o projeto. |
| **3. Instalação** | *Install* | Baixa e instala todas as dependências e bibliotecas externas exigidas pelo ecossistema do projeto. |
| **4. Compilação** | *Build* | Compila a aplicação para garantir que o código está sintaticamente correto e livre de erros. |
| **5. Validação** | *Test* | Executa as suítes de testes automatizados (unitários e linters). Se qualquer validação falhar, o pipeline trava e notifica a equipe. |
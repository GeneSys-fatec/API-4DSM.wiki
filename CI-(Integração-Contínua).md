# 🔄 Integração Contínua (CI)
 
## 📌 O que é?
 
A **Integração Contínua (Continuous Integration - CI)** é uma prática de desenvolvimento de software que garante a integração frequente, automatizada e segura de novas alterações aos repositórios.
 
O principal objetivo do CI é reduzir o tempo de feedback. Em vez de descobrir erros semanas após o desenvolvimento, o sistema valida o código em questão de **minutos**, permitindo identificar falhas quase imediatamente.

<br>

## ⚙️ Gatilhos de Execução (Triggers)
 
O pipeline de CI monitora os repositórios e é acionado automaticamente por eventos, sem necessidade de execução manual.
 
**Eventos que disparam o CI:**
* Abertura de um Pull Request (PR)
* Envio de novos commits (pushs) para um PR já aberto

**Branches monitoradas:**
* `develop` — Versão de Desenvolvimento
* `master` — Versão de Produção
<br>

## 🚦 Regras de Aprovação (Branch Protection)
 
Para garantir a estabilidade do sistema, um Pull Request só receberá permissão de **Merge** se cumprir os critérios:
 
### ✅ Critérios para Merge:
 
| Critério | Descrição |
|----------|-----------|
| **1. Pipeline CI passa** | Lint + Build + Testes unitários |
| **2. Code Review aprovado** | Mínimo 2 desenvolvedores (diferentes do autor) |
<br>

## 🛠️ Etapas do Pipeline de CI
 
| # | Etapa | Nome técnico | Descrição |
|---|-------|--------------|-----------|
| **1** | Gatilho | *Trigger* | GitHub detecta PR aberto ou novo commit e provisiona ambiente |
| **2** | Preparação | *Checkout & Setup* | Baixa código e configura ferramentas |
| **3** | Instalação | *Install* | Instala dependências |
| **4** | Validação | *Lint* | Avalia qualidade do código |
| **5** | Compilação | *Build* | Compila código | 2-3min |
| **6** | Testes | *Test Unit* | Executa suíte de testes unitários |
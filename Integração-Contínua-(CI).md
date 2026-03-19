# 🔗 Integração Contínua (CI)

## 📌 O que é CI?

A **Integração Contínua (Continuous Integration - CI)** é uma prática que tem como objetivo garantir que todas as alterações realizadas pelos desenvolvedores sejam integradas de forma frequente, automatizada e segura ao repositório principal.

Sempre que um desenvolvedor realiza uma alteração, o sistema executa automaticamente uma série de validações para garantir que a nova mudança:

* Não quebre funcionalidades existentes
* Siga os padrões de qualidade definidos
* Esteja pronta para integração com o restante do sistema

Isso permite identificar erros rapidamente e reduzir riscos em produção.

<br>

## ⚙️ Quando o CI é Executado?

O pipeline de CI é acionado automaticamente quando:

* Um pull request (PR) é aberto
* Ou atualizado (novos commits)

Para as seguintes branches:

* `master`
* `release`

<br>

## 🚦 Regras de Aprovação

Um **pull request** só pode ser aprovado e mergeado se:

* O pipeline de CI for executado com sucesso
* 100% dos testes passarem
* Nenhuma falha crítica for detectada
* O código for revisado (code review)

<br>

## 🔄 Etapas do Pipeline

![CI Pipeline](https://github.com/user-attachments/assets/2b1bbe1d-11ef-4262-83a8-548508e8b055)

### 1. 🔔 **Gatilho (Trigger):** 
O pipeline inicia automaticamente ao abrir ou atualizar um PR.

### 2. 🏗️ **Build:** 
Responsável por preparar a aplicação (instalação de dependências, compilação do projeto).

### 3. 🧪 **Testes:** 
Executa testes (unitários e de integração) automatizados para garantir que mudanças não quebrem funcionalidades existentes.

<br>

## ⚙️ Por que usamos o GitHub Actions?

O GitHub Actions foi escolhido por:

* Integração nativa com o repositório
* Facilidade de configuração
* Execução automatizada baseada em eventos (ex: PR)
* Redução de dependência de ferramentas externas

<br>

## 🧾 Workflow de CI

```yaml
name: Continuous Integration

on:
  pull_request:
    branches: [ "release", "master" ] # O pipeline roda sempre que há PR para release ou master

jobs:
  validate:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code # Baixa o código do repositório para o runner
        uses: actions/checkout@v4

      - name: Setup Node.js # Define a versão do Node usada no projeto
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies # Instala dependências de forma limpa
        run: npm ci

      - name: Build # Compila o projeto
        run: npm run build

      - name: Test # Executa testes automatizados
        run: npm run test:unit
```
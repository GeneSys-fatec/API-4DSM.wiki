Este guia reúne todas as instruções necessárias para configurar, instalar e executar os componentes do sistema ClimaSense em ambiente local ou de produção.
 
> ⚠️ **Atenção:** Este guia é destinado à equipe técnica responsável pela implantação do sistema. Para uso do sistema após instalado, consulte o [Guia de Uso](https://github.com/GeneSys-fatec/API-4DSM/wiki/Guia-de-Uso).
 
<br>
 
## Sumário
 
- [1. Pré-requisitos](#1-pré-requisitos)
- [2. Backend](#2-backend)
- [3. Frontend](#3-frontend)
- [4. Receptor de Dados](#4-receptor-de-dados)
- [5. Processador de Dados](#5-processador-de-dados)
- [6. Integração Contínua (CI)](#6-integração-contínua-ci)
- [7. Deploy Automático](#7-deploy-automático)
- [8. Testes Unitários](#8-testes-unitários)

<br>
 
## 1. Pré-requisitos
 
Antes de iniciar qualquer componente, certifique-se de que os seguintes softwares estão instalados na máquina:
 
| Ferramenta | Descrição | Download |
|---|---|---|
| **Node.js** | Ambiente de execução JavaScript (v22+) | [nodejs.org](https://nodejs.org/pt-br/download) |
| **Python** | Necessário para o Receptor e o Processador (v3.10+) | [python.org](https://www.python.org/downloads) |
| **PostgreSQL** | Banco de dados relacional | [postgresql.org](https://www.postgresql.org/download/) |
| **MongoDB** | Banco de dados não relacional | [mongodb.com](https://www.mongodb.com/try/download/community) |
| **VSCode** *(opcional)* | Editor de código recomendado | [code.visualstudio.com](https://code.visualstudio.com/download) |
 
<br>
 
## 2. Backend
 
**2.1 Clonar o Repositório**
 
```bash
git clone https://github.com/GeneSys-fatec/API-4DSM-BACKEND.git
cd API-4DSM-BACKEND
```
 
**2.2 Atualizar a Branch**
 
```bash
git pull origin master
```
 
**2.3 Configurar Variáveis de Ambiente**
 
Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:
 
```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=[sua_senha_do_banco]
DB_DATABASE=[nome_do_banco]
JWT_TOKEN=[secret_key_com_32_caracteres]
```
 
> ⚠️ **Nunca versione o arquivo `.env` no repositório.** Ele contém credenciais sensíveis e já está listado no `.gitignore`.
 
**2.4 Instalar Dependências**
 
```bash
npm install
```
 
**2.5 Executar o Backend**
 
```bash
npm run dev
```
 
O servidor estará disponível em `http://localhost:3000` por padrão.
 
<br>
 
## 3. Frontend
 
**3.1 Clonar o Repositório**
 
```bash
git clone https://github.com/GeneSys-fatec/API-4DSM-FRONTEND.git
cd API-4DSM-FRONTEND
```
 
**3.2 Atualizar a Branch**
 
```bash
git pull origin master
```
 
**3.3 Instalar Dependências**
 
```bash
npm install
```
 
**3.4 Executar o Frontend**
 
```bash
npm run dev
```
 
**3.5 Acessar a Aplicação**
 
Após iniciar, o terminal exibirá um endereço local (ex: `http://localhost:5173`). Abra-o no navegador de sua preferência.
 
> ℹ️ O Frontend depende do Backend em execução para funcionar corretamente. Certifique-se de que o Backend está rodando antes de acessar a aplicação.
 
<br>
 
## 4. Receptor de Dados
 
O Receptor é responsável por receber os dados enviados pelas estações meteorológicas (ESP32 ou Simulador) via HTTP e persistir as leituras no MongoDB.
 
**4.1 Clonar o Repositório**
 
```bash
git clone https://github.com/GeneSys-fatec/API-4DSM-RECEPTOR-DADOS.git
cd API-4DSM-RECEPTOR-DADOS
```
 
**4.2 Criar Ambiente Virtual**
 
```bash
# Windows
python -m venv venv
venv\Scripts\activate
 
# Linux/Mac
python -m venv venv
source venv/bin/activate
```
 
**4.3 Instalar Dependências**
 
```bash
pip install -r requirements.txt
```
 
**4.4 Configurar Variáveis de Ambiente**
 
Crie o arquivo `.env` a partir do exemplo disponível no repositório:
 
```bash
# Windows
copy env.example .env
 
# Linux/Mac
cp env.example .env
```
 
Edite o arquivo `.env` com suas credenciais:
 
```env
# MongoDB
MONGO_URI=mongodb+srv://usuario:senha@cluster.mongodb.net/?appName=API-4DSM
MONGO_DATABASE=sensor_data
MONGO_COLLECTION=leituras
 
# API Receptor
PORT=5000
API_URL=http://localhost:5000/receptor
 
# Simulador (opcional)
TOTAL_VIRTUAL_SENSORS=5
MESSAGES_PER_BURST=3
DELAY_BETWEEN_BURSTS=10
DELAY_IN_BURST=0.5
```
 
**4.5 Executar o Sistema**
 
Execute o Receptor e o Simulador em terminais separados:
 
**Terminal 1 — Receptor:**
```bash
python src/app.py
```
 
**Terminal 2 — Simulador** *(opcional, para testes)*:
```bash
python src/simulator.py
```
 
**4.6 Executar Testes Unitários**
 
```bash
$env:PYTHONPATH = "src"; python -m pytest -v
```
 
**4.7 Endpoints Disponíveis**
 
| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/health` | Health check da aplicação |
| `POST` | `/receptor` | Recebe leituras das estações |
 
**Exemplo de health check:**
```bash
curl http://localhost:5000/health
```
 
<br>
 
## 5. Processador de Dados
 
O Processador busca leituras pendentes no MongoDB, normaliza e valida os dados e os persiste no PostgreSQL, removendo os documentos originais do MongoDB após o envio.
 
**5.1 Clonar o Repositório**
 
```bash
git clone https://github.com/GeneSys-fatec/API-4DSM-PROCESSADOR-DADOS.git
cd API-4DSM-PROCESSADOR-DADOS
```
 
**5.2 Criar Ambiente Virtual e Instalar Dependências**
 
```bash
python -m venv .venv
 
# Windows
.venv\Scripts\activate
 
# Linux/Mac
source .venv/bin/activate
 
pip install -r requirements.txt
```
 
**5.3 Executar o Processador**
 
```bash
python src/main.py
```
 
**5.4 Endpoints Disponíveis**
 
| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/health` | Health check da aplicação |
| `POST` | `/processar` | Processa leituras pendentes do MongoDB |
| `POST` | `/scheduler/iniciar` | Inicia o scheduler de processamento |
| `POST` | `/scheduler/parar` | Para o scheduler |
| `POST` | `/scheduler/reiniciar` | Reinicia o scheduler |
| `GET` | `/scheduler/status` | Exibe o estado atual do scheduler |
 
**Exemplo de processamento manual:**
```bash
curl -X POST http://localhost:3000/processar
```
 
**5.5 Fluxo de Processamento**
 
```
1. Busca leituras pendentes no MongoDB
2. Limpa e normaliza os dados recebidos
3. Remove duplicatas e valores inválidos
4. Persiste as medições no PostgreSQL
5. Exclui do MongoDB os documentos já processados
```
 
**5.6 Scheduler Automático**
 
O scheduler executa o processamento automaticamente a cada **2 minutos** por padrão.
 
Para ajustar o intervalo, altere a variável `SCHEDULER_INTERVAL_MS` no arquivo `config.py`.
 
<br>
 
## 6. Integração Contínua (CI)
 
O pipeline de CI é executado automaticamente via **GitHub Actions** sempre que um Pull Request é aberto ou atualizado para as branches `master` ou `release`.
 
### 6.1 Regras de Aprovação
 
Um Pull Request só pode ser mergeado se:
 
- O pipeline de CI for executado com sucesso
- 100% dos testes passarem
- Nenhuma falha crítica for detectada
- O código for revisado (code review aprovado)

### 6.2 Etapas do Pipeline
 
| Etapa | Descrição |
|---|---|
| **Trigger** | Acionado ao abrir ou atualizar um PR para `master` ou `release` |
| **Checkout** | Baixa o código do repositório para o runner |
| **Setup Node.js** | Configura a versão do Node.js (v22) |
| **Install** | Instala as dependências com `npm ci` |
| **Build** | Compila o projeto com `npm run build` |
| **Test** | Executa os testes unitários com `npm run test:unit` |
 
### 6.3 Workflow Completo
 
```yaml
name: Continuous Integration
 
on:
  pull_request:
    branches: [ "release", "master" ]
 
jobs:
  validate:
    runs-on: ubuntu-latest
 
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
 
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
 
      - name: Install dependencies
        run: npm ci
 
      - name: Build
        run: npm run build
 
      - name: Test
        run: npm run test:unit
```
 
> ℹ️ O pipeline utiliza **self-hosted runners** instalados nos servidores on-premise, garantindo que os testes rodem no mesmo ambiente de produção.
 
<br>
 
## 7. Deploy Automático
 
O processo de deploy é totalmente automatizado via **GitHub Actions**, utilizando **self-hosted runners** instalados nos próprios servidores on-premise. O workflow cobre tanto o ambiente de homologação quanto o de produção, de acordo com a branch afetada.
 
### 7.1 Política de Deploy
 
| Branch | Ambiente | Tipo |
|---|---|---|
| `release` | Homologação | Automático — executado imediatamente após o merge |
| `main` | Produção | Manual — requer aprovação via GitHub Environments |
 
> ⚠️ **O banco de dados de produção nunca pode ser apagado.** Todo deploy em produção exige aprovação manual antes de ser executado.
 
### 7.2 Ambientes
 
O projeto opera em dois ambientes completamente isolados, cada um com VMs, banco de dados e configurações dedicadas:
 
| Ambiente | Finalidade | Comportamento |
|---|---|---|
| **Produção** | Utilizado pelos usuários finais | Banco de dados protegido; deploy exige aprovação manual |
| **Homologação** | Testes e validações pelo PO | Resetado a cada nova release, mantendo estado limpo |
 
### 7.3 Política de Dados e Segurança**
 
- Todas as **rotas privadas** são protegidas por autenticação.
- Credenciais sensíveis (senhas, tokens) são armazenadas como **GitHub Secrets** — nunca no código.
- O self-hosted runner conecta ao GitHub **de dentro para fora** via HTTPS — nenhuma porta é aberta no firewall para conexões externas.
- O runner é executado sob um **usuário dedicado sem privilégios de root**, isolando o processo de deploy do restante do sistema.
- Todos os registros armazenados em produção devem ser mantidos, garantindo **integridade histórica e rastreabilidade**.
### 7.4 Janelas de Deploy
 
Para reduzir o risco de incidentes fora do horário comercial, a equipe adota a seguinte política:
 
- Deploys críticos e integrações são realizados preferencialmente **até quinta-feira**.
- A **sexta-feira** é reservada para monitoramento e eventuais reversões de PR.
> ℹ️ Essa política protege a equipe de ter que realizar correções emergenciais no fim de semana.
 
<br>
 
## 8. Testes Unitários
 
Os testes unitários são obrigatórios para toda funcionalidade desenvolvida. Nenhum código é integrado à branch principal sem comprovação técnica de funcionamento e sem garantia de que lógicas anteriores não foram quebradas.
 
### 8.1 Nomenclatura de Arquivos
 
O pipeline de CI identifica os arquivos de teste automaticamente pela nomenclatura. Arquivos fora do padrão **não serão reconhecidos** e causarão falha automática na validação.
 
| Ecossistema | Padrão obrigatório | Exemplo |
|---|---|---|
| **Node.js / TypeScript** | Sufixo `.test.ts` | `auth.service.test.ts` |
| **Python** | Prefixo `test_*.py` | `test_receptor.py` |
 
### 8.2 Executar Testes Localmente
 
**Node.js / TypeScript (Backend):**
```bash
npm run test:unit
```
 
**Python (Receptor de Dados):**
```bash
# Ative o ambiente virtual antes de rodar
$env:PYTHONPATH = "src"; python -m pytest -v
```
 
**Python (Processador de Dados):**
```bash
# Ative o ambiente virtual antes de rodar
python -m pytest -v
```
 
### 8.3 Portões de Qualidade (Quality Gates)
 
A validação do código ocorre em múltiplos momentos do pipeline:
 
| Momento | Gatilho | Comportamento |
|---|---|---|
| **Pull Request** | Abertura ou atualização de PR para `develop` | Pipeline executa automaticamente; merge bloqueado até sucesso total |
| **Timeout** | Testes presos em loop ou funções assíncronas travadas | Processo encerrado à força; PR reprovado automaticamente |
| **Nightly Build** | Pipeline noturna separada | Executa mutation testing (Stryker / Mutmut) para detectar asserções vazias ou comentadas |
 
> ⚠️ Testes que sobreviverem às mutações da Nightly Build geram **débitos técnicos imediatos** para a equipe.
 
### 8.4 Níveis de Correção
 
O custo de uma correção aumenta proporcionalmente ao nível em que o erro é encontrado. O processo é desenhado para forçar a resolução no nível mais isolado possível.
 
| Nível | Onde | Custo | Ação |
|---|---|---|---|
| **1 — Local** | Antes do commit | Zero | Desenvolvedor corrige antes de commitar |
| **2 — Pull Request** | Barrado pelo CI | Baixo | Erro fica isolado na branch do autor |
| **3 — Branch Principal** | Atinge a `develop` | Alto | Protocolo **Stop the Line**: equipe paralisa novas tarefas até estabilizar a branch |
| **4 — Produção** | Falha em ambiente real | Altíssimo | Abordagem **Test-First**: cria-se o teste que reproduz a falha, corrige-se o código, aplica o deploy |
 
### 8.5 Responsabilidades no Code Review
 
O revisor do PR atua como **auditor de qualidade**, verificando se os testes cobrem de fato os Critérios de Aceitação da tarefa — não apenas se o pipeline passou. PRs com testes superficiais ou sem cobertura adequada devem ser sinalizados como **"Correção/Erro"**, bloqueando o merge formalmente.
 
### 8.6 Definition of Done (DoD)
 
Uma tarefa só é considerada **concluída** quando:
 
- A lógica de negócio foi entregue.
- Os testes unitários correspondentes foram entregues junto.
- O pipeline de CI aprovado automaticamente.
- O code review humano foi concluído.

> ℹ️ Estimativas de esforço (Story Points) devem incluir o tempo de escrita dos testes. Nenhuma tarefa pode ser iniciada sem Critérios de Aceite detalhados o suficiente para permitir a criação de cenários de teste (DoR).
 
---
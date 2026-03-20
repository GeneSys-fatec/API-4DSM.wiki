# ☑️ Testes de Integração

# Testes Integrados
## 1. Objetivo e Definição
O objetivo deste nível de teste é validar a comunicação, a troca de dados e os contratos estabelecidos entre dois ou mais módulos internos da nossa arquitetura de microsserviços poliglota (TypeScript e Python). O foco é garantir que os componentes, que já foram testados isoladamente (via testes unitários), funcionem corretamente quando conectados, validando o fluxo da informação desde a captação até a exibição.

## 2. Escopo e Fronteiras de teste
### Dentro do escopo:
- Fluxos críticos de negócio que envolvem múltiplos módulos .(MVP)
- Comunicação assíncrona via protocolo MQTT (recepção de dados das estações).
- Fluxos de ETL (Extração, Transformação e Carga) entre o Receptor (Python), o Banco Não Relacional, o Processador (TS) e o Banco Relacional.
- Comunidação entre a camada de Controller e a camada de Service/Use Case
- Integração entre a aplicação e os Bancos de Dados, validando a persistência e recuperação real de dados.

### Fora do escopo de testes integrados:
- Testes de Interface do Usuário (UI)
- Validações de lógica isolada de uma única função (responsabilidade dos testes unitários).

## 3. Arquitetura e Ambiente de Execução
- **Ferramentas Base:** Os testes serão orquestrados por ferramentas nativas de cada ecossistema. Para os microsserviços **em TypeScript** (Backend e Processador), utilizaremos o **Vitest** em conjunto com o **Supertest** para requisições HTTP. Para o Receptor de Dados **em Python**, utilizaremos o **pytest** em conjunto com clientes MQTT (como paho-mqtt) para simular o disparo das estações.


- **Comunicação Real (Sem Mocks):** Diferente dos testes unitários, as conexões e acessos a dados não serão mockados. O objetivo central é validar o fluxo real entre os módulos e a persistência efetiva no banco de dados.


- **Isolamento via Docker:** Para não poluir bases de desenvolvimento ou produção, os testes consumirão instâncias efêmeras e descartáveis do banco de dados levantadas exclusivamente para o ciclo de testes, incluindo: PostgreSQL, MongoDB e um Broker MQTT (ex: Eclipse Mosquitto).


- **Esteira (CI/CD):** A execução automatizada ocorrerá no GitHub Actions (ou GitLab CI) utilizando runners Linux. A própria pipeline orquestrará a inicialização dos contêineres de banco de dados antes de disparar a suíte de integração.

## 4. Controle de Estado do Banco de Dados (Setup e Teardown)
   Como nossos testes de integração se comunicam com um banco de dados real em contêineres, é estritamente proibido que um teste dependa de dados inseridos por outro. Para evitar instabilidade (flaky tests), o controle de estado deve seguir duas regras:

- **Setup (Preparação Inicial):** Nenhum teste deve presumir que o banco já possui dados. Se um teste precisa buscar um registro histórico de temperatura, o próprio arquivo de teste deve inserir essa medição fictícia no banco de dados antes da asserção (usando os blocos `beforeAll` ou `beforeEach` do Vitest no TypeScript, ou `fixtures` do pytest no Python).


- **Teardown (Limpeza Obrigatória):** É mandatório limpar as tabelas/coleções utilizadas após a execução. Todo arquivo de teste de integração deve utilizar os ganchos do framework (como ``afterEach`` ou ``afterAll`` no TS, ou o comando `yield` em fixtures no Python)) para deletar os registros que criou, devolvendo o banco de dados ao seu estado vazio e isolado para o próximo teste da fila.

## 5. Critérios de Sucesso e Falha
### Critérios de Sucesso:

- **Garantia de Ingestão IoT:** Validar se os payloads JSON simulando as medições meteorológicas, disparados via MQTT, são corretamente recebidos pelo serviço em Python e persistidos imediatamente no banco não relacional (MongoDB).

- **Respeito aos Contratos de Dados:** A comunicação entre as camadas ocorre sem quebra de tipagem ou formatação, validando que as interfaces se integram perfeitamente.

- **Efeitos Colaterais no Banco de Dados:** O estado dos bancos (relacional e não relacional) após a operação reflete o comportamento esperado. As persistências são validadas conferindo se os registros foram criados, alterados ou removidos corretamente.

- **Fidelidade do Protocolo HTTP:** A API responde de forma semântica através das requisições simuladas pelo Supertest, retornando os Status Codes adequados para cenários de sucesso (200, 201) e cenários de erro de cliente (400, 401, 404).

### Critérios de Falha (Regressões):

- **Timeouts e Gargalos:** A aplicação falha em tratar o tempo limite de resposta ao se comunicar com instâncias de banco de dados, Broker MQTT ou serviços externos.

- **Exceções de Persistência Não Tratadas:** O código falha em capturar e tratar erros nativos do banco de dados (como violações de constraints), resultando em falhas de servidor (500).

- **Baixa Resiliência:** Queda total ou interrupção do processo da aplicação ao receber cargas (payloads) inesperadas, malformadas da ESP32, ou retornos inesperados de módulos integrados.

## 6. Fluxo de Desenvolvimento e Pull Requests
- **Localmente:** O desenvolvedor responsável pela feature deve escrever os testes de integração na pasta `/tests/integration` do seu respectivo microsserviço. É obrigatório testar o código localmente (com o ambiente Docker ativo contendo os bancos e o Broker) antes de criar o Pull Request (PR).


- **Regra de Commit e Revisão:** Modificações ou adições de testes devem utilizar o tipo de commit ``<test>``. Durante a etapa de "Em revisão/Validação interna", o Desenvolvedor Revisor (Code Review) deve garantir que o teste de integração foi incluído e faz sentido antes de aprovar e realizar o merge na develop. PRs sem testes adequados devem receber um comentário do tipo "Correção" ou "Dúvida".


- **Execução na Esteira (CI)**: Devido ao tempo de setup (subir contêineres de banco de dados e popular dados), a execução automatizada ocorrerá nos seguintes pontos críticos:

    - Nos PRs abertos apontando para a branch ``develop``.
    - Nos PRs criados da ``develop`` para a branch ``release``, servindo como critério de bloqueio ou aprovação para a etapa de homologação.


- **Critério de Bloqueio (Quality Gate):** Falhas na execução dos testes na esteira resultarão na reprovação automática do build, bloqueando o merge e exigindo a correção imediata na respectiva branch pelo desenvolvedor responsável.
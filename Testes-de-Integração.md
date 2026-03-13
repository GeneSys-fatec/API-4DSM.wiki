# ☑️ Testes de Integração

## 1. Objetivo e Definição
O objetivo deste nível de teste é validar a comunicação, a troca de dados e os contratos estabelecidos entre dois ou mais módulos internos da nossa aplicação em Node.js. O foco é garantir que os componentes, que já foram testados isoladamente (via testes unitários), funcionem corretamente quando conectados.
## 2. Escopo e Fronteiras de teste
### Dentro do escopo:
- Fluxos críticos de negócio que envolvem múltiplos módulos(MVP)

- Comunidação entre a camada de Controller e a camada de Service/Use Case
- Integração entre  a aplicação e Banco de Dados validando a persistencia e recuperação de dados

### Fora do escopo de testes integrados:
- Testes de Interface do Usuário (UI)
- Validações de lógica isolada de uma única função
## 3. Arquitetura e Ambiente de Execução
- **Ferramentas Base:** Os testes serão orquestrados pelo Vitest, atuando em conjunto com o Supertest para disparar e validar as requisições HTTP na API do sistema.


- **Comunicação Real (Sem Mocks):** Diferente dos testes unitários, as conexões e acessos a dados não serão mockados. O objetivo central é validar o fluxo real entre os módulos e a persistência efetiva no banco de dados.


- **Isolamento via Docker:** Para não poluir bases de desenvolvimento ou produção, os testes consumirão instâncias efêmeras e descartáveis do banco de dados (como contêineres Docker de PostgreSQL ou MongoDB) levantadas exclusivamente para o ciclo de testes.


- **Esteira (CI/CD):** A execução automatizada ocorrerá no GitHub Actions (ou GitLab CI) utilizando runners Linux. A própria pipeline orquestrará a inicialização dos contêineres de banco de dados antes de disparar a suíte de integração.

## 4. Controle de Estado do Banco de Dados (Setup e Teardown)
   Como nossos testes de integração se comunicam com um banco de dados real em contêineres, é estritamente proibido que um teste dependa de dados inseridos por outro. Para evitar instabilidade (flaky tests), o controle de estado deve seguir duas regras:

- **Setup (Preparação Inicial):** Nenhum teste deve presumir que o banco já possui dados. Se um teste precisa buscar um "Produto", o próprio arquivo de teste deve inserir esse "Produto" fictício no banco de dados antes da asserção (usando os blocos beforeAll ou beforeEach do Vitest).


- **Teardown (Limpeza Obrigatória):** É mandatório limpar as tabelas/coleções utilizadas após a execução. Todo arquivo de teste de integração deve utilizar os ganchos do framework (como ``afterEach`` ou ``afterAll``) para deletar os registros que criou, devolvendo o banco de dados ao seu estado vazio e isolado para o próximo teste da fila.

## 5. Critérios de Sucesso e Falha
### Critérios de Sucesso:

- **Respeito aos Contratos de Dados:** A comunicação entre as camadas (ex: Controllers, Services e Repositories) ocorre sem quebra de tipagem ou formatação, validando que as interfaces se integram perfeitamente.


- **Efeitos Colaterais no Banco de Dados:** O estado do banco de dados após a operação reflete o comportamento esperado. As persistências são validadas conferindo se os registros foram criados, alterados ou removidos corretamente, respeitando chaves estrangeiras.


- **Fidelidade do Protocolo HTTP:** A API responde de forma semântica através das requisições simuladas pelo supertest, retornando os Status Codes adequados para cenários de sucesso (200, 201) e cenários de erro de cliente (400, 401, 404).

### Critérios de Falha (Regressões):

- **Timeouts e Gargalos:** A aplicação falha em tratar o tempo limite de resposta ao se comunicar com instâncias de banco de dados ou serviços externos, resultando em requisições pendentes.


- **Exceções de Persistência Não Tratadas:** O código falha em capturar e tratar erros nativos do banco de dados (como violações de constraints de valores únicos ou null), resultando em falhas de servidor (500).


- **Baixa Resiliência:** Queda total ou interrupção do processo da aplicação ao receber cargas (payloads) inesperadas ou retornos malformados de módulos integrados.

## 6. Fluxo de Desenvolvimento e Pull Requests
- **Localmente:** O desenvolvedor responsável pela feature deve escrever os testes de integração na pasta ``/tests/integration``. Conforme o fluxo do projeto, é obrigatório testar o código localmente (com o ambiente Docker ativo) antes de criar o Pull Request (PR) para a branch ``develop``.


- **Regra de Commit e Revisão:** Modificações ou adições de testes devem utilizar o tipo de commit ``<test>``. Durante a etapa de "Em revisão/Validação interna", o Desenvolvedor Revisor (Code Review) deve garantir que o teste de integração foi incluído e faz sentido antes de aprovar e realizar o merge na develop. PRs sem testes adequados devem receber um comentário do tipo "Correção" ou "Dúvida".


- **Execução na Esteira (CI)**: Devido ao tempo de setup (subir contêineres de banco de dados e popular dados), a execução automatizada ocorrerá nos seguintes pontos críticos:

    - Nos PRs abertos apontando para a branch ``develop``.
    - Nos PRs criados da ``develop`` para a branch ``release``, servindo como critério de bloqueio ou aprovação para a etapa de homologação.


- **Critério de Bloqueio (Quality Gate):** Falhas na execução dos testes na esteira resultarão na reprovação automática do build, bloqueando o merge e exigindo a correção imediata na respectiva branch pelo desenvolvedor responsável.
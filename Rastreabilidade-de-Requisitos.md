# Guia de Desenvolvimento do Projeto
 
Este documento centraliza as diretrizes técnicas e de processo adotadas pela equipe ao longo do desenvolvimento do projeto. Abrange desde a definição e rastreamento de tarefas até os padrões de código, versionamento, fluxo de branches, integração contínua e revisão de código.
 
Seu objetivo é garantir que todos os membros da equipe trabalhem com consistência, qualidade e rastreabilidade — desde o momento em que uma tarefa é considerada pronta para iniciar até a sua entrega final.
 
<br>
 
## Requisitos Funcionais
 
| ID | Descrição |
|----|-----------|
| RF01 | **Modelo de Dados Dinâmico:** Capacidade de receber e registrar estações meteorológicas equipadas com diversos tipos de sensores. |
| RF02 | **CRUD para Estações, Parâmetros, Alertas e Usuários:** Funcionalidades completas de criação, leitura, atualização e exclusão. |
| RF03 | **Recepção de Dados:** Processamento e armazenamento dos dados enviados pelas estações meteorológicas. |
| RF04 | **Dashboards e Relatórios:** Visualização interativa dos parâmetros meteorológicos e geração de pelo menos 3 relatórios estatísticos distintos. |
| RF05 | **Geração de Alertas:** Criação automática de notificações baseadas em condições meteorológicas específicas. |
| RF06 | **Desenvolvimento de Datalogger:** Implementação de um datalogger para registrar dados em uma estação meteorológica. |
| RF07 | **Montagem de Estação Meteorológica:** Construção física de uma estação meteorológica com os componentes necessários. |
| RF08 | **Tutorial Educativo:** Desenvolvimento de um guia explicativo sobre o significado de cada parâmetro meteorológico medido. |
| RF09 | **Controle de Acesso:** Implementação de um sistema de controle de acesso com, no mínimo, dois níveis de usuário (administrador e público). |
 
## Requisitos Não Funcionais
 
| ID | Descrição |
|----|-----------|
| RNF01 | **Experiência do Usuário (UX):** Os dashboards devem possuir design que priorize usabilidade, clareza das informações e boa experiência visual para facilitar a análise dos dados meteorológicos. |
| RNF02 | **Documentação de APIs:** Documentação detalhada de todas as rotas da API, incluindo descrição dos endpoints, parâmetros e exemplos de requisição e resposta. |
| RNF03 | **Pipeline de Integração Contínua (CI):** Implementação de pipeline para automatizar testes, validações e verificação de qualidade do código durante o desenvolvimento. |
| RNF04 | **Deploy Automatizado:** Implementação de processo de deploy automatizado adaptado às necessidades de órgãos públicos, garantindo eficiência, escalabilidade e conformidade com padrões e infraestruturas governamentais. |
 
<br>
 
## Backlog do Produto
 
| ID | RF | Prioridade | User Story | Estimativa | Sprint | Critérios de Aceitação |
|----|----|------------|------------|------------|--------|------------------------|
| US1 | RF09 | Alta | Eu como administrador, desejo realizar login na área administrativa do sistema, para acessar e gerenciar as funcionalidades administrativas da plataforma, garantindo que apenas usuários autorizados possam realizar alterações no sistema. | 13 | 1 | O sistema deve possuir uma área administrativa restrita, acessível apenas por administradores autenticados; O administrador deve conseguir realizar login informando usuário e senha válidos (por e-mail); O sistema deve validar as credenciais antes de permitir o acesso; Caso as credenciais estejam incorretas, deve exibir mensagem de erro; O site público deve permanecer acessível sem autenticação. |
| US2 | RF01, RF02, RF07 | Alta | Eu como administrador, desejo cadastrar estações meteorológicas, para registrar os locais de coleta de dados climáticos. | 8 | 1 | O administrador deve conseguir cadastrar uma estação; O cadastro deve conter pelo menos nome e localização; O sistema deve permitir editar e remover estações; Todas as estações cadastradas devem ser listadas no sistema. |
| US3 | RF01, RF02 | Alta | Eu como administrador, desejo configurar parâmetros meteorológicos e seus limites, para definir quais variáveis ambientais serão monitoradas e identificar condições climáticas de risco. | 8 | 1 | O administrador deve conseguir definir limites para parâmetros; O limite deve possuir valor mínimo ou máximo; O sistema deve permitir editar ou remover limites configurados. |
| US4 | RF02, RF09 | Alta | Eu como administrador, desejo cadastrar novos administradores no sistema para permitir que outros usuários autorizados possam gerenciar a plataforma. | 8 | 1 | O administrador deve conseguir cadastrar um novo administrador; O cadastro deve conter pelo menos nome, e-mail e senha; O sistema deve validar se o e-mail já está cadastrado; Após o cadastro, o novo administrador deve conseguir acessar a área administrativa. |
| US5 | RF03, RF06 | Média | Eu como usuário do sistema, desejo visualizar as métricas das regiões cadastradas, para acompanhar e analisar as condições climáticas de cada local monitorado. | 8 | 2 | Todos os usuários devem conseguir visualizar as estações cadastradas; A listagem deve apresentar nome e localização; Deve existir opção de visualizar os sensores vinculados à estação; A lista deve possuir paginação ou busca por nome. |
| US6 | RF03, RF05 | Média | Eu como usuário do sistema, desejo visualizar alertas climáticos gerados automaticamente quando uma medição ultrapassar um limite configurado, para identificar possíveis situações de risco. | 5 | 2 | O sistema deve gerar um alerta automaticamente quando um limite for ultrapassado; Os usuários devem conseguir visualizar os alertas; Cada alerta deve conter parâmetro, valor medido e data/hora; O sistema deve manter um histórico de alertas. |
| US7 | RF04 | Média | Eu como usuário do sistema, desejo visualizar dashboards com dados organizados por parâmetro e apresentados em gráficos e cards, para analisar variações climáticas de forma clara e eficiente. | 8 | 2 | O sistema deve apresentar dashboards com gráficos das medições; O usuário deve visualizar dados organizados por parâmetro; O sistema deve permitir visualização por estação; Os dados devem poder ser exibidos em gráficos ou cards; O usuário deve conseguir filtrar por período. |
| US8 | RF08 | Baixa | Eu como usuário do sistema, desejo visualizar guias explicativos sobre os parâmetros meteorológicos, para entender o significado das medições apresentadas. | 5 | 3 | O sistema deve apresentar explicações sobre os parâmetros; Cada parâmetro deve possuir descrição e unidade de medida; O conteúdo deve ser acessível a todos os usuários. |
| US9 | RF04 | Baixa | Eu como administrador, desejo gerar relatórios com dados meteorológicos coletados pelo sistema, para analisar informações climáticas e apoiar tomadas de decisão. | 5 | 3 | O sistema deve permitir a geração de relatórios com os dados coletados; Os relatórios devem ser organizados por parâmetro meteorológico; O administrador deve conseguir filtrar por estação e período; O relatório deve ser estruturado e permitir visualização ou exportação. |
| US10 | RF02 | Baixa | Eu como administrador, desejo editar meu perfil administrativo para manter minhas informações atualizadas no sistema. | 5 | 3 | O administrador deve conseguir visualizar seus dados cadastrados; O sistema deve permitir alterar nome, e-mail ou senha; O sistema deve validar os dados antes de salvar; Após a atualização, os novos dados devem ser armazenados. |
 
<br>
 
## DoR e DoD
 
### DoR - Definition of Ready
 
Uma tarefa só pode ser iniciada quando atender a todos os critérios abaixo. Esses critérios garantem que o time não comece o desenvolvimento com informações incompletas ou ambíguas.
 
- História escrita no formato: *"Como [tipo de usuário], quero [funcionalidade], para [benefício]"*.
- Regras de negócio claras e documentadas.
- Mockups ou fluxos de UX disponíveis (quando aplicável).
- Dados de teste definidos.
- Estimada pela equipe (Story Points atribuídos).
- Critérios de aceitação definidos.

### DoD — Definition of Done
 
Uma tarefa só é considerada concluída quando atender a todos os critérios abaixo. Nenhuma entrega deve ser marcada como **Done** sem que estes pontos tenham sido verificados.
 
- Código revisado e integrado à branch `develop`.
- Testes unitários escritos e aprovados.
- Critérios de aceitação atendidos.
- Regras de negócio respeitadas.
- Interface implementada conforme mockups.
- Documentação atualizada.

<br>
 
## 1. Criação de Tasks e Épicos
 
**Objetivo:** Rastrear o trabalho no nível de execução, incluindo histórias e épicos.
 
**Responsáveis:** PO e Time de Desenvolvimento.
 
### Processo
 
1. Criar um pai/épico com código do rank do backlog.
   - Exemplo: `GEN-001–implementar-cadastro-de-estacoes`
2. Criar as tasks específicas, referenciando o épico.
   - Exemplo: `Task: Criar API de cadastro (Pai: GEN-001)`

### Boas Práticas
 
- Mensagens de commits claras e no imperativo (tudo minúsculo).
- Sempre relacionar tasks ao épico correspondente.
- Documentar dependências entre tasks.
- Commits devem ser frequentes e significativos.

<br>
 
## 2. Criação de Branch e Commit para Rastreabilidade
 
**Objetivo:** Garantir rastreabilidade entre requisitos, tarefas e código.
 
**Responsáveis:** Time de Desenvolvimento.
 
### 2.1 Criação da Branch
 
Padrão: `GEN-[ID]-descricao-curta`
 
```
GEN-002-implementacao-crud-estacoes
```
 
### 2.2 Commit
 
Mensagem deve conter chave da task + tag + descrição curta.
 
**Estrutura:**
```
GEN-[ID] tag: descrição
```
 
**Exemplo:**
```
GEN-002 feat: implementar CRUD de estações
```
 
### 2.3 Pull Request
 
O título da PR deve conter a chave da task.
 
**Estrutura:**
```
GEN-[ID] descrição da implementação
```
 
**Exemplo:**
```
GEN-002 implementação CRUD de estações
```
 
### Boas Práticas
 
- Descrever no corpo da PR o contexto, o que foi feito e como testar.
- Solicitar revisão de pelo menos 2 pessoas do time.

<br>
 
## 3. Processo de Integração na Branch `develop`
 
**Objetivo:** Garantir que todo código adicionado à branch `develop` seja revisado e validado, mantendo a qualidade e a estabilidade do projeto.
 
**Responsáveis:** Time de Desenvolvimento.
 
### Fluxo de Aprovação
 
Para que uma feature branch seja integrada à `develop`, ela deve passar por duas etapas obrigatórias:
 
1. **Revisão por Pares (Aprovação Manual)**
   - Após finalizar o desenvolvimento, o programador abre um Pull Request (PR).
   - Outros desenvolvedores da equipe devem revisar as alterações propostas. A aprovação manual é o primeiro requisito para avançar.
2. **Conclusão do Processo**
   - **Merge para develop:** O PR só pode ser integrado após aprovação.
   - **Correções necessárias:** Se houver reprovação em qualquer etapa, o PR é bloqueado. O desenvolvedor deve realizar os ajustes e submeter para nova rodada de aprovações.

### Fluxo Completo de Branch e Merge
 
```
git checkout develop
git pull origin develop
git checkout -b GEN-001-descricao
```
 
1. Criar a branch a partir de `develop`
2. Desenvolver a tarefa e testar localmente
3. Criar Pull Request (PR) para a `develop`
4. Alterar a tarefa para o status **Em revisão / Validação interna**
5. Após aprovação de code review e testes (homologação), concluir a PR na `develop`
6. Criar PR da `develop` para a branch `release`
7. Realizar testes finais na `release`
8. Após aprovação da `release`, realizar merge para a `master`
9. Alterar a tarefa para o status **Concluído / Done**

<br>
 
## 4. Padrão de Código e Commits
 
**Objetivo:** Estabelecer diretrizes claras para garantir consistência, legibilidade, manutenibilidade e qualidade no código produzido pela equipe.
 
### Nomenclatura
 
| Elemento | Padrão | Exemplo |
|----------|--------|---------|
| Variáveis | `camelCase` | `userName`, `productQuantity` |
| Funções | verbo + contexto | `calculateTotal`, `updateUserProfile` |
| Classes | `PascalCase` | `UserService`, `UserController` |
| Constantes | `UPPER_CASE` | `API_URL`, `DEFAULT_TIMEOUT` |
| Arquivos | `kebab-case` | `user-service.ts`, `user-repository.ts` |
| Banco de dados | `snake_case` | `user_id`, `user_name` |
 
### Organização do Código
 
- **Idioma padrão:** utilizar **inglês** em todo o código (variáveis, funções, classes, arquivos, tabelas, colunas).
- **Funções curtas:** idealmente com até 20 linhas; se maior, considere dividir.
- **Responsabilidade única:** cada função ou classe deve ter um propósito único e claro.
- **Modularização:** separar responsabilidades em arquivos e módulos distintos.

### Segurança e Boas Práticas
 
- Nunca deixar credenciais ou segredos no código.
- Evitar SQL Injection e outras vulnerabilidades conhecidas.
- Usar bibliotecas atualizadas e confiáveis.

### Versionamento e Commits
 
- Commits devem ser frequentes e significativos.
- Mensagens no imperativo, tudo minúsculo:
```
feat[GEN-001]: adiciona validação de email
fix[GEN-001]: corrige erro de arredondamento no total
```
 
<br>
 
## 5. Pull Request
 
### Checklist de Revisão
 
- [ ] O código está claro e legível?
- [ ] O código segue os padrões do projeto?
- [ ] Há impacto em outras partes do sistema?

### Tipos de Comentários em PR
 
| Tipo | Objetivo | Impede Aprovação? |
|------|----------|:-----------------:|
| **Sugestão** | Melhoria não obrigatória | Não |
| **Correção / Erro** | Algo que precisa ser corrigido antes do merge | Sim |
| **Dúvida** | Pedir esclarecimento sobre uma decisão | Sim |
| **Aprovado** | Indica que o código está pronto para merge | — |
 
### Exemplos de Comentários
 
> **Sugestão:** "Que tal extrair essa lógica para uma função separada? Facilita testes e reutilização."
 
> **Correção:** "Esse trecho não trata o caso de `null`, pode causar erro em produção."
 
> **Dúvida:** "Por que usamos `any` aqui? Há um motivo específico?"
 
> **Aprovado:** "Aprovado! ✅"
 
---
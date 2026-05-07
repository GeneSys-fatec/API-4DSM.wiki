Este documento centraliza as diretrizes técnicas e de processo adotadas pela equipe ao longo do desenvolvimento do projeto. Abrange desde a definição e rastreamento de tarefas até os padrões de código, versionamento, fluxo de branches, integração contínua e revisão de código.
 
Seu objetivo é garantir que todos os membros da equipe trabalhem com consistência, qualidade e rastreabilidade — desde o momento em que uma tarefa é considerada pronta para iniciar até a sua entrega final.
 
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
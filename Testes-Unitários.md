## 1. Objetivo e Diretrizes
Este documento estabelece as políticas obrigatórias para a inclusão de testes unitários no ciclo de vida de desenvolvimento de software da equipe. O propósito desta governança é transferir a validação de qualidade de um processo de confiança manual para um **Portão de Qualidade (Quality Gate) automatizado**. A implementação desta política altera os critérios de planejamento, desenvolvimento e aprovação, garantindo que nenhum código seja integrado à branch principal sem comprovação técnica de seu funcionamento e sem garantir que lógicas anteriores não foram quebradas (prevenção de regressão).

## 2. Impacto no Planejamento (Sprint Planning e DoR)
A adoção de testes unitários altera o fluxo de planejamento e estimativa de esforço da equipe:
* **Estimativa de Esforço (Story Points):** O tempo necessário para arquitetar e escrever os testes deve ser obrigatoriamente contabilizado na estimativa da tarefa durante a Sprint Planning.
* **Definition of Ready (DoR):** Nenhuma tarefa poderá ser iniciada (movida para *In Progress*) se os Critérios de Aceite e Regras de Negócio não estiverem detalhados de forma a permitir a criação de cenários de teste.
* **Desenvolvimento Orientado a Testes:** O teste nasce antes do código da funcionalidade. O desenvolvedor utiliza a DoR para escrever o teste, que falhará inicialmente, e em seguida desenvolve a lógica da aplicação única e exclusivamente para fazer aquele teste passar.

## 3. Contrato de Integração (Desenvolvimento e CI/CD)
Para que a automação orquestrada pela equipe de DevOps funcione sem intervenção manual, estabelece-se um contrato rígido de nomenclatura de arquivos.
* **Ecossistema Node.js/TypeScript:** Todos os arquivos de teste devem, obrigatoriamente, possuir o sufixo `.test.ts`.
* **Ecossistema Python:** Todos os arquivos de teste devem, obrigatoriamente, possuir o prefixo `test_*.py`.
* **Ação:** Arquivos fora deste padrão não serão reconhecidos pela esteira de Integração Contínua (CI), resultando na falha automática da validação da tarefa.

## 4. Orquestração e Portões de Qualidade (Branch Protection)
A validação do código é regida por regras de proteção de branch (Branch Protection Rules) no repositório, rodando em múltiplos momentos:

* **Gatilho de Validação (Pull Request):** A abertura de qualquer PR direcionado à branch develop aciona automaticamente a pipeline. O botão de integração (Merge) é bloqueado por padrão e só habilitado se a esteira retornar sucesso total.

* **Prevenção de Falsos Positivos (Timeouts):** Para evitar testes que "não passam nem dão erro" (como funções assíncronas presas em loop), a pipeline possui limites estritos de tempo. Processos travados são encerrados à força e reprovam o PR.

* **Auditoria de Qualidade (Mutation Testing):** Para garantir que os testes não possuam asserções vazias ou comentadas para enganar o sistema, uma pipeline noturna separada (Nightly Build) executa testes de mutação (ex: Stryker ou Mutmut). Testes que sobreviverem às mutações gerarão débitos técnicos imediatos para a equipe.

## 5. Auditoria e Revisão de Código (Code Review)
O processo de revisão humana atua como complemento à automação, focando na qualidade semântica da entrega.
* **Responsabilidade do Revisor:** O desenvolvedor responsável pelo Code Review assume o papel de auditor. É seu dever verificar se os testes inseridos no PR cobrem de fato os Critérios de Aceitação da tarefa ou se são testes superficiais.
* **Bloqueio Humano:** A identificação de tarefas sem testes ou com cobertura ineficaz deve ser sinalizada com o status de "Correção/Erro", atuando como um bloqueio formal que impede a aprovação do Pull Request.

## 6. Níveis de Correção, Incidentes e Janelas de Deploy
O momento da correção define o custo financeiro e de esforço para o projeto. O processo força a resolução no nível mais isolado possível:

* **Nível 1 (Local):** Correção feita pelo desenvolvedor antes do commit (Custo Zero).

* **Nível 2 (Pull Request):** Barrado pela pipeline de CI. O erro fica isolado na branch do autor (Custo Baixo).

* **Nível 3 (Branch Principal):** Erro que atinge a `develop`. Aciona-se o protocolo "Stop the Line": a equipe paralisa o desenvolvimento de novas tarefas até que a branch principal seja estabilizada (Custo Alto).

* **Nível 4 (Produção / Hotfix):** Falha em ambiente real. Exige correção com abordagem Test-First: cria-se o teste que reproduz a falha, corrige-se o código e aplica-se o deploy (Custo Altíssimo).

* **Janelas de Deploy (Proteção da Equipe):** Para mitigar o impacto de correções de Nível 4 fora do horário comercial (ex: ter que trabalhar no domingo), integrações críticas e deploys são realizados preferencialmente até quinta-feira. A sexta-feira é reservada para monitoramento e eventuais reversões de PR.

## 7. Definition of Done (DoD)
A conclusão de uma funcionalidade está estritamente condicionada à política de qualidade:
* Uma tarefa apenas alcança o status de `Concluído` (Done) mediante a entrega conjunta da lógica de negócio e seus respectivos testes unitários, com aprovação registrada de forma automatizada pela esteira de CI/CD e revisão humana concluída.

---
# ☑️ Testes Unitários

## 1. Objetivo e Diretrizes
Este documento estabelece as políticas obrigatórias para a inclusão de testes unitários no ciclo de vida de desenvolvimento de software da equipe. O propósito desta governança é transferir a validação de qualidade de um processo de confiança manual para um **Portão de Qualidade (Quality Gate) automatizado**. A implementação desta política altera os critérios de planejamento, desenvolvimento e aprovação, garantindo que nenhum código seja integrado à branch principal sem comprovação técnica de seu funcionamento e sem garantir que lógicas anteriores não foram quebradas (prevenção de regressão).

## 2. Impacto no Planejamento (Sprint Planning e DoR)
A adoção de testes unitários altera o fluxo de planejamento e estimativa de esforço da equipe:
* **Estimativa de Esforço (Story Points):** O tempo necessário para arquitetar e escrever os testes deve ser obrigatoriamente contabilizado na estimativa da tarefa durante a Sprint Planning.
* **Definition of Ready (DoR):** Nenhuma tarefa poderá ser iniciada (movida para *In Progress*) se os Critérios de Aceite e Regras de Negócio não estiverem detalhados de forma a permitir a criação de cenários de teste.

## 3. Contrato de Integração (Desenvolvimento e CI/CD)
Para que a automação orquestrada pela equipe de DevOps funcione sem intervenção manual, estabelece-se um contrato rígido de nomenclatura de arquivos.
* **Ecossistema Node.js/TypeScript:** Todos os arquivos de teste devem, obrigatoriamente, possuir o sufixo `.test.ts`.
* **Ecossistema Python:** Todos os arquivos de teste devem, obrigatoriamente, possuir o prefixo `test_*.py`.
* **Ação:** Arquivos fora deste padrão não serão reconhecidos pela esteira de Integração Contínua (CI), resultando na falha automática da validação da tarefa.

## 4. Orquestração e Portões de Qualidade (Branch Protection)
A validação do código deixa de ser discricionária e passa a ser regida por regras de proteção de branch (*Branch Protection Rules*) no repositório.
* **Gatilho de Validação:** A abertura de qualquer Pull Request (PR) direcionado à branch `develop` aciona automaticamente a pipeline de Integração Contínua.
* **Bloqueio de Merge:** O botão de integração (Merge) é bloqueado por padrão. Ele será habilitado exclusivamente se a esteira de CI compilar o código, executar a suíte de testes unitários em ambiente isolado e retornar sucesso total. Falhas exigem correção imediata pelo autor na branch de origem.

## 5. Auditoria e Revisão de Código (Code Review)
O processo de revisão humana atua como complemento à automação, focando na qualidade semântica da entrega.
* **Responsabilidade do Revisor:** O desenvolvedor responsável pelo Code Review assume o papel de auditor. É seu dever verificar se os testes inseridos no PR cobrem de fato os Critérios de Aceitação da tarefa ou se são testes superficiais.
* **Bloqueio Humano:** A identificação de tarefas sem testes ou com cobertura ineficaz deve ser sinalizada com o status de "Correção/Erro", atuando como um bloqueio formal que impede a aprovação do Pull Request.

## 6. Fluxo de Resolução de Bugs (Fixes)
A identificação de falhas no sistema em ambientes de homologação ou produção obedece a um novo fluxo de correção guiado por testes:
1. **Reprodução:** O desenvolvedor deve primeiramente escrever um teste unitário que simule e reproduza a falha reportada (o teste irá falhar).
2. **Correção:** O código da aplicação é ajustado até que o teste recém-criado seja aprovado (fique verde).
3. **Prevenção:** O teste é mantido na base de código para garantir que o mesmo erro não sofra regressão em Sprints futuras.

## 7. Definition of Done (DoD)
A conclusão de uma funcionalidade está estritamente condicionada à política de qualidade:
* Uma tarefa apenas alcança o status de `Concluído` (Done) mediante a entrega conjunta da lógica de negócio e seus respectivos testes unitários, com aprovação registrada de forma automatizada pela esteira de CI/CD e revisão humana concluída.
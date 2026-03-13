# ☑️ Testes Unitários
# Padrões de Testes Unitários

## 1. Objetivo e Definição
O teste unitário constitui a base da pirâmide de qualidade de software do projeto. O objetivo deste nível é garantir que a menor parte testável do código funcione corretamente de forma isolada de bancos de dados, redes, APIs externas e do sistema de arquivos. A execução deve ocorrer de forma rápida, permitindo um ciclo de feedback contínuo durante o desenvolvimento.

## 2. Escopo: O que é uma Unidade de Teste?
No contexto da arquitetura Node.js com TypeScript adotada, as seguintes estruturas são consideradas unidades testáveis:

* **Casos de Uso / Services:** A lógica de negócio pura da aplicação.
* **Controllers:** O tratamento de requisições e respostas.
* **Métodos de Classe e Funções Anônimas:** Algoritmos de cálculo, formatação de dados e validações customizadas.

## 3. Ferramentas e Padrões de Escrita

### Estrutura de Diretórios e Nomenclatura
* Todo arquivo de teste unitário deve obrigatoriamente utilizar o sufixo `.test.ts`.
* Os arquivos devem ser criados dentro do diretório `/tests/unit`.

### Framework e Mocks
* **Ferramenta Base:** O framework Vitest será utilizado como ferramenta principal de execução e asserção, garantindo alta performance e alinhamento nativo com o ecossistema de compilação do projeto.


* **Isolamento Total:** É mandatório utilizar a API nativa do Vitest (como ``vi.mock()``, ``vi.spyOn()``) para simular dependências fora da unidade testada, garantindo o isolamento determinístico da estrutura.


* **Validação:** A função `expect()` deve ser utilizada para testar as saídas esperadas da unidade perante as ações executadas.

### Estrutura do Teste e Exemplos Práticos

* **Clareza e Descrição:** Deve-se utilizar o bloco `it` ou `test` para exibir uma string explicativa clara sobre o comportamento específico que o teste visa garantir. A descrição deve focar no comportamento esperado e na condição testada.
    * **Padrão Incorreto:** `it('testa o desconto', () => { ... })`
    * **Padrão Correto:** `it('deve calcular o valor total com desconto aplicado corretamente', () => { ... })`

* **Padrão AAA (Arrange, Act, Assert):** Todo teste deve, preferencialmente, seguir o padrão estrutural de três etapas para manter a legibilidade e a organização. O bloco de código abaixo ilustra a aplicação prática deste padrão:

```typescript
import { describe, it, expect } from 'vitest';
import { calcularTotalComDesconto } from './calculadora-service';

describe('CalculadoraService', () => {
  it('deve calcular o valor total com desconto aplicado corretamente', () => {
    // 1. Arrange (Preparar o estado e as variáveis)
    const valorBase = 100;
    const porcentagemDesconto = 20;
    const resultadoEsperado = 80;

    // 2. Act (Agir / Executar a função testada)
    const resultado = calcularTotalComDesconto(valorBase, porcentagemDesconto);

    // 3. Assert (Verificar se a saída corresponde ao esperado)
    expect(resultado).toBe(resultadoEsperado);
  });
});
```
## 4. Integração Contínua (CI/CD) e Execução

A execução da suíte unitária integra o fluxo obrigatório de Integração Contínua (CI/CD).

* **Ambiente Local:** Antes de enviar a task para a branch correspondente no repositório remoto, os testes unitários devem ser executados localmente através do comando `npm run test:unit`.
* **Automatização na Esteira (CI):** Após o envio, os testes serão executados automaticamente pela esteira de CI/CD em todo commit e por Pull Request (PR) aberto. Isso abrange primariamente os PRs que apontam para a branch `develop`.
* **Critério de Validação:** Este processo serve para a validação técnica da equipe quanto ao que está sendo entregue e para manter os desenvolvedores cientes caso uma nova funcionalidade quebre parte da aplicação em ambiente remoto.

## 5. Responsabilidades da Equipe

Em conformidade com o Guia de Desenvolvimento do projeto, a qualidade do código possui responsáveis definidos no fluxo de trabalho:

### Responsabilidades do Desenvolvedor da Feature
* O desenvolvedor responsável deve sempre entregar, juntamente da task, pelo menos um teste unitário que valide a nova feature desenvolvida.
* Quando a inserção de uma nova feature quebra um teste que encontrava-se anteriormente funcional, é estritamente dever do desenvolvedor da feature atual resolver o erro antes de entregar a task para revisão.

### Responsabilidades do Revisor do Código (Code Review)
* Ao avaliar a aprovação de um PR, o desenvolvedor designado como revisor deve verificar de forma ativa se a task contempla um teste unitário de valor que abranja a regra de negócio.
* Se a submissão não contemplar testes adequados, o PR deverá receber um comentário do tipo "Correção", o qual atua como um bloqueio que impede a aprovação final e o merge para a branch `develop`.
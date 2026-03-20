# ☑️ Testes Unitários
# Padrões de Testes Unitários

## 1. Objetivo e Definição
O teste unitário constitui a base da pirâmide de qualidade de software do projeto. O objetivo deste nível é garantir que a menor parte testável do código funcione corretamente de forma isolada de bancos de dados, redes, APIs externas e do sistema de arquivos. A execução deve ocorrer de forma rápida, permitindo um ciclo de feedback contínuo durante o desenvolvimento.

## 2. Escopo: O que é uma Unidade de Teste?
No contexto da nossa arquitetura de microsserviços, englobamos tanto o ecossistema Node.js/TypeScript (Processador e Backend) quanto o ecossistema Python (Receptor de Dados), as seguintes estruturas são consideradas unidades testáveis:

* **Casos de Uso / Services:** A lógica de negócio pura da aplicação.
* **Controllers:** O tratamento de requisições e respostas.
* **Métodos de Classe e Funções Anônimas:** Algoritmos de cálculo, formatação de dados, conversões de payload (estruturação dos dados brutos vindos da ESP32) e validações customizadas.
* 
## 3. Ferramentas e Padrões de Escrita

Devido à natureza poliglota do sistema, adotamos ferramentas nativas e consolidadas para cada ecossistema, mantendo a mesma filosofia de qualidade.

### Estrutura de Diretórios e Nomenclatura
* Todos os arquivos de teste devem ser criados dentro do diretório `/tests/unit` na raiz de seus respectivos microsserviços.


* **Ecossistema TypeScript**: O arquivo deve obrigatoriamente utilizar o sufixo `.test.ts`.


* **Ecossistema Python**: O arquivo deve obrigatoriamente utilizar o prefixo `test_*.py`.

### Framework e Mocks
#### Para TypeScript:
* **Ferramenta Base:** O framework **Vitest** será utilizado como ferramenta principal de execução e asserção, garantindo alta performance e alinhamento nativo com o ecossistema de compilação do projeto.


* **Isolamento Total:** É mandatório utilizar a API nativa do Vitest (como ``vi.mock()``, ``vi.spyOn()``) para simular dependências fora da unidade testada.


* **Validação:** A função `expect()` deve ser utilizada para testar as saídas esperadas.

#### Para Python:
* **Ferramenta Base:** O framework **pytest** será utilizado como ferramenta principal de execução dos testes.


* **Isolamento Total:** As dependências externas (como o client MQTT ou a conexão com o MongoDB) devem ser estritamente isoladas utilizando a biblioteca nativa ``unittest.mock``


* **Validação:** A palavra-chave nativa assert do Python será utilizada para validar os resultados.

### Estrutura do Teste e Exemplos Práticos

* **Clareza e Descrição:** Deve-se utilizar uma string explicativa clara sobre o comportamento específico que o teste visa garantir. A descrição deve focar no comportamento esperado e na condição testada.
  * **Padrão Incorreto:** `testa o desconto` ou `test_desconto`

  * **Padrão Correto:** deve calcular o valor total com desconto aplicado corretamente ou ``test_deve_calcular_total_com_desconto``
  

* **Padrão AAA (Arrange, Act, Assert):** Todo teste deve, preferencialmente, seguir o padrão estrutural de três etapas para manter a legibilidade e a organização (Preparar, Organizar e Verificar). 

O bloco de código abaixo ilustra a aplicação prática deste padrão:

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

```Python
from calculadora_service import calcular_total_com_desconto

def test_deve_calcular_total_com_desconto_correto():
    # 1. Arrange (Preparar o estado e as variáveis)
    valor_base = 100
    porcentagem_desconto = 20
    resultado_esperado = 80

    # 2. Act (Agir / Executar a função testada)
    resultado = calcular_total_com_desconto(valor_base, porcentagem_desconto)

    # 3. Assert (Verificar se a saída corresponde ao esperado)
    assert resultado == resultado_esperado
```
## 4. Integração Contínua (CI/CD) e Execução

A execução da suíte unitária integra o fluxo obrigatório de Integração Contínua (CI/CD).

* **Ambiente Local:** Antes de enviar a task para a branch correspondente no repositório remoto, os testes unitários devem ser executados localmente. No ecossistema TypeScript através do comando `npm run test:unit`. No ecossitema Python, através do comando `pytest tests/unit`.


* **Automatização na Esteira (CI):** Após o envio, os testes serão executados automaticamente pela esteira de CI/CD em todo commit e por Pull Request (PR) aberto (cobrindo primariamente os PRs que apontam para a branch `develop`). A pipeline executará processos paralelos para Node.js e Python.

* **Critério de Validação:** Este processo serve para a validação técnica da equipe quanto ao que está sendo entregue e para manter os desenvolvedores cientes caso uma nova funcionalidade quebre parte da aplicação em ambiente remoto.

## 5. Responsabilidades da Equipe

Em conformidade com o Guia de Desenvolvimento do projeto, a qualidade do código possui responsáveis definidos no fluxo de trabalho:

### Responsabilidades do Desenvolvedor da Feature
* O desenvolvedor responsável deve sempre entregar, juntamente da task, pelo menos um teste unitário que valide a nova feature desenvolvida, respeitando as ferramentas do microsserviço em questão.


* Quando a inserção de uma nova feature quebra um teste que encontrava-se anteriormente funcional, é estritamente dever do desenvolvedor da task atual resolver o erro antes de entregá-la para revisão.

### Responsabilidades do Revisor do Código (Code Review)
* Ao avaliar a aprovação de um PR, o desenvolvedor designado como revisor deve verificar de forma ativa se a task contempla um teste unitário de valor que abranja a regra de negócio.


* Se a submissão não contemplar testes adequados, o PR deverá receber um comentário do tipo "Correção", o qual atua como um bloqueio que impede a aprovação final e o merge para a branch `develop`.
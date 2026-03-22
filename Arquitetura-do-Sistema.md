# Arquitetura do Sistema

Análise comparativa das arquiteturas para o sistema de coleta de dados de estações meteorológicas, incluindo a justificativa da decisão adotada.

<br>

## Arquitetura Recomendada
A arquitetura recomendada distribui os componentes em cinco máquinas distintas (quadrados em azul), promovendo maior separação de responsabilidades e melhor aproveitamento de recursos. <br>
Os dados são enviados pelas estações (ESP32) para um **Receptor de Dados**, que realiza a ingestão e armazena os dados brutos em um **banco NoSQL (MongoDB)**. <br>
O **Backend**, integrado ao **Processador de Dados**, realiza a validação, transformação e persistência das informações no **banco relacional (PostgreSQL)**. <br>
O **Frontend** consome a API do backend para exibir dashboards e relatórios ao usuário.
![Arquitetura do Projeto Recomendado jpg](https://github.com/user-attachments/assets/cd74d5b2-1562-4b9d-8d3f-1822d57ff083)

**Vantagens**

- **Escalabilidade alta**: cada componente pode ser escalado de forma independente.
- **Melhor desempenho distribuído**: redução de sobrecarga em uma única máquina.
- **Maior isolamento de falhas**: problemas em um serviço não afetam diretamente os demais.
- **Separação clara de responsabilidades**: cada serviço pode ser modificado ou substituído de forma independente, sem impactar os demais.

**Desvantagens**

- **Alto custo de infraestrutura**: necessidade de mais máquinas e recursos.
- **Maior complexidade operacional**: deploy, monitoramento e gerenciamento mais difíceis.
- **Comunicação mais complexa entre serviços**: mais pontos de falha e latência de rede.

<br>

## Arquitetura Mínimo Aceitável
A arquitetura mínima aceitável reduz a quantidade de máquinas ao consolidar serviços, mantendo apenas os componentes essenciais. <br>
O **Receptor de Dados** continua responsável pela ingestão e armazenamento no **MongoDB**. <br>
O **Backend** e o **Processador de Dados** são unificados, centralizando a lógica de negócio, processamento e exposição da API. O **Frontend** é hospedado na mesma máquina que o backend, reduzindo a necessidade de infraestrutura adicional.
![Arquitetura do Projeto Mínimo Aceitável jpg](https://github.com/user-attachments/assets/ea2c6d88-1848-46db-ae60-40fafbe73a78)

**Vantagens**

- **Baixo custo de infraestrutura**: menor quantidade de máquinas e recursos.
- **Menor complexidade**: mais simples de implementar, testar e manter.
- **Menor latência interna**: redução de comunicação entre serviços.
- **Deploy simplificado**: menos componentes para gerenciar.

**Desvantagens**

- **Escalabilidade limitada**: não é possível escalar componentes de forma independente.
- **Maior risco de sobrecarga**: backend acumula múltiplas responsabilidades.
- **Menor isolamento de falhas**: problemas podem impactar todo o sistema.


### Comparação Geral

| Critério        | Recomendada (5 máquinas)     | Mínimo Aceitável (3 máquinas)            |
|----------------|-----------------------------|------------------------------------------|
| Custo          | Alto                        | Baixo                                    |
| Escalabilidade | Alta                        | Limitada (suficiente ao escopo atual)    |
| Complexidade   | Alta                        | Média/Baixa                              |
| Desempenho     | Melhor distribuído          | Adequado ao volume esperado              |
| Manutenção     | Mais complexa               | Mais simples                             |

---

## Decisão Adotada
Para o desenvolvimento do sistema, foi adotada a Arquitetura Mínimo Aceitável (3 máquinas). Essa escolha foi embasada na avaliação dos requisitos funcionais e não funcionais do projeto, confirmando que todos eles são plenamente atendidos por essa configuração. Dentre as justificativas técnicas de escolha estão:

<br>

**1. Custo de Infraestrutura** <br>
A arquitetura recomendada (5 máquinas) exige maior quantidade de recursos computacionais, aumentando os custos operacionais. A arquitetura mínima:
- Reduz significativamente os custos com servidores e manutenção.
- Otimiza o aproveitamento das máquinas disponíveis.
- Evita gastos com infraestruturas que ficariam ociosas a maior parte do tempo, dado o padrão de envio de dados das estações.

<br>

**2. Volume de Dados e Escala** <br>
O volume de dados gerado pelas estações ESP32, no cenário atual, não justifica uma arquitetura altamente distribuída. A separação completa de serviços em máquinas independentes não traria ganhos proporcionais ao esforço adicional. A arquitetura mínima atende plenamente à demanda esperada e pode ser expandida de forma incremental caso o volume cresça no futuro.

<br>

**3. Complexidade do Sistema** <br>
A arquitetura com 5 máquinas aumenta a complexidade em todas as etapas do projeto: o desenvolvimento exige controle de comunicação entre serviços, o deploy envolve mais componentes para configurar e orquestrar, e o monitoramento precisa cobrir múltiplos servidores simultaneamente. A abordagem mínima reduz essa carga ao manter tudo mais concentrado, o que:
- Simplifica a implementação e os testes, pois há menos integrações para validar.
- Facilita o debugging e a identificação de problemas, já que um erro pode ser rastreado em um único processo, sem precisar cruzar logs de máquinas diferentes.
- Torna o sistema mais compreensível para toda a equipe, reduzindo a curva de aprendizado.
- Reduz o esforço de deploy, com menos componentes para configurar e manter.

<br>

**4. Desempenho** <br>
Ao unificar o Backend com o Processador de Dados em uma única máquina, elimina-se o custo extra de comunicação entre serviços. <br>
Dado o padrão de envio cadenciado a cada 5 minutos por estação, a máquina processa cada lote com tempo de sobra antes do próximo chegar, sem acúmulo progressivo de carga. Esse comportamento torna o desempenho da arquitetura mínima plenamente adequado ao cenário proposto.

<br>

**5. Manutenção e Evolução** <br>
Em uma arquitetura distribuída, identificar a origem de um problema exige correlacionar logs de múltiplos servidores, o que aumenta o tempo de resposta a incidentes.
A arquitetura mínima facilita a identificação de problemas e reduz a necessidade de monitoramento distribuído, já que ela tem menos superfície de falha e menos camadas para atravessar na hora de investigar. Além disso, permite uma evolução incremental: o sistema pode ser desacoplado futuramente, caso haja crescimento de escala ou necessidade de maior disponibilidade, sem que a base de código precise ser reescrita.

<br>

**6. Conclusão** <br>
A escolha da **Arquitetura Mínimo Aceitável** foi motivada por um equilíbrio entre custo, simplicidade e desempenho. Todos os requisitos funcionais e não funcionais do projeto são atendidos por essa configuração. Essa abordagem permite:
- Entregar um sistema funcional, eficiente e sustentável dentro dos recursos disponíveis.
- Evitar complexidade desnecessária sem comprometer a qualidade.
- Manter a possibilidade de evolução para uma arquitetura mais robusta, se e quando o escopo exigir.

A decisão não foi tomada por limitação técnica, mas por alinhamento estratégico com o contexto, o orçamento e os requisitos reais do projeto.

---

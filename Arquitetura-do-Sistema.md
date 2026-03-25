Análise comparativa das arquiteturas para o sistema de coleta de dados de estações meteorológicas, incluindo a justificativa da decisão adotada.

<br>

## 1. Visão Geral
A aplicação está hospedada em servidores on-premise (máquinas locais), escolhidos pelo controle total sobre o hardware, sem custo recorrente de cloud e acesso direto à rede interna. O ambiente utiliza o sistema operacional Ubuntu Server 22.04 LTS pela sua leveza, estabilidade e ampla compatibilidade com ferramentas de produção.

<br>

## 2. Arquiteturas Avaliadas

### 2.1 Arquitetura Recomendada (5 Servidores)
Os dados são enviados pelas estações (ESP32) para um **receptor de dados**, que realiza a ingestão e armazena os dados brutos em um **banco NoSQL (MongoDB)** → o **backend**, integrado ao **processador de dados**, realiza a validação, transformação e persistência das informações no **banco relacional (PostgreSQL)**  → o **frontend** consome a API do backend para exibir dashboards e relatórios ao usuário. 

![Arquitetura-Física-do-Projeto-(Recomendado)](https://github.com/user-attachments/assets/a139a4af-bf93-4b32-9612-462d4bd132c4)

Nessa configuração, cada componente possui um servidor dedicado com recursos exclusivos:

Servidor | Componente | RAM | Armazenamento | Sistema Operacional
-- | -- | -- | -- | --
1 | Receptor MQTT | 4 GB | 20 GB SSD | Ubuntu Server 22.04 LTS
2 | MongoDB | 8 GB | 50 GB SSD | Ubuntu Server 22.04 LTS
3 | Processador de Dados + Back-end | 12 GB | 40 GB SSD | Ubuntu Server 22.04 LTS
4 | PostgreSQL | 8 GB | 100 GB SSD | Ubuntu Server 22.04 LTS
5 | Front-end | 2 GB | 20 GB SSD | Ubuntu Server 22.04 LTS
— | Total | 34 GB | 230 GB SSD | —

**Vantagens**

- **Escalabilidade alta**: cada componente pode ser escalado de forma independente.
- **Melhor desempenho distribuído**: redução de sobrecarga em um único servidor.
- **Maior isolamento de falhas**: problemas em um serviço não afetam diretamente os demais.
- **Separação clara de responsabilidades**: cada serviço pode ser modificado ou substituído de forma independente, sem impactar os demais.

**Desvantagens**

- **Alto custo de infraestrutura**: necessidade de mais servidores e recursos (34 GB RAM, 5 servidores).
- **Maior complexidade operacional**: deploy, monitoramento e gerenciamento mais difíceis.
- **Comunicação mais complexa entre serviços**: mais pontos de falha e latência de rede.

<br>

### 2.2 Arquitetura Mínimo Aceitável (3 Servidores)
O **receptor de dados** (Servidor 1) é responsável pela ingestão via MQTT e encaminha os dados brutos ao **MongoDB** (Servidor 2) via HTTP → o **processador de dados** consome o MongoDB, valida e transforma os dados, persistindo-os no **PostgreSQL** → o **backend** expõe a API consumida pelo **frontend**, ambos hospedados no mesmo servidor junto ao processador e ao banco relacional (Servidor 3), consolidando toda a lógica de negócio e persistência em um único servidor.

![Arquitetura-Física-do-Projeto](https://github.com/user-attachments/assets/4c9fd757-d413-4781-993d-ae00178f1348)

Os componentes são agrupados em três servidores, equilibrando custo e isolamento:

**Servidor  1 — Receptor de Dados**
Componente | RAM | Armazenamento | Sistema Operacional
-- | -- | -- | --
Receptor MQTT | 2 GB | 20 GB SSD | Ubuntu Server 22.04 LTS
Total | 2 GB | 20 GB SSD | —

**Servidor  2 — Banco NoSQL**
Componente | RAM | Armazenamento | Sistema Operacional
-- | -- | -- | --
MongoDB | 4 GB | 50 GB SSD | Ubuntu Server 22.04 LTS
Total | 4 GB | 50 GB SSD | —

**Servidor  3 — Processador de Dados + Back-end + PostgreSQL + Front-end**
Componente | RAM | Armazenamento | Sistema Operacional
-- | -- | -- | --
Processador de Dados | 4 GB | 20 GB SSD | Ubuntu Server 22.04 LTS
Back-end API | 2 GB | 20 GB SSD | Ubuntu Server 22.04 LTS
PostgreSQL | 4 GB | 100 GB SSD | Ubuntu Server 22.04 LTS
Front-end | 2 GB | 20 GB SSD | Ubuntu Server 22.04 LTS
Total | 12 GB | 160 GB SSD | —

**Vantagens**

- **Baixo custo de infraestrutura**: apenas 3 servidores e 18 GB RAM total.
- **Menor complexidade**: mais simples de implementar, testar e manter.
- **Menor latência interna**: redução de comunicação entre serviços.
- **Deploy simplificado**: menos componentes para configurar e gerenciar.

**Desvantagens**

- **Escalabilidade limitada**: não é possível escalar componentes de forma independente.
- **Maior risco de sobrecarga**: processador, backend e PostgreSQL competem por CPU e RAM no Servidor 3.
- **Menor isolamento de falhas**: uma falha no Servidor 3 derruba simultaneamente o processador, o backend, o banco relacional e o frontend.

<br>

### 2.3 Comparação Geral

Critério | Mínimo Aceitável (3 servidores) | Recomendado (5 servidores)
-- | -- | --
RAM total | 18 GB | 34 GB
Armazenamento | 230 GB SSD | 230 GB SSD
Custo de hardware | Menor (3 servidores) | Maior (5 servidores)
Escalabilidade | Limitada (suficiente ao escopo atual) | Alta
Complexidade | Média/Baixa | Alta
Desempenho | Adequado ao volume esperado | Melhor distribuído
Isolamento | Falha no Servidor 3 derruba processador, back-end, BD e front-end | Falha em qualquer servidor não afeta os demais
Manutenção | Mais simples | Mais acoplada — deploy afeta múltiplos serviços

<br>

## 3. Carga Esperada e Escalabilidade por Faixa de Estações
Cada estação envia dados a cada 5 minutos, gerando até 5 registros por envio no PostgreSQL. Com base nisso, é possível estimar com antecedência quanto espaço em disco o banco vai ocupar e a partir de qual volume de estações a arquitetura atual começa a sentir pressão.

A tabela abaixo mostra essa estimativa para diferentes faixas de estações conectadas, considerando 1 ano de retenção de dados e entre 50 e 200 usuários simultâneos acessando o dashboard:

Faixa de estações | Registros/ano (PostgreSQL) | Tamanho estimado em disco | Situação da arquitetura atual
-- | -- | -- | --
Até 20 | ~5 milhões | ~2 GB | Confortável — bem abaixo do limite
20–50 | ~7–13 milhões | ~3–5 GB | Adequada — faixa do projeto atual
50–150 | ~13–40 milhões | ~5–15 GB | Aceitável — Servidor 3 começa a ser exigido
150–300 | ~40–78 milhões | ~15–30 GB | Atenção — PostgreSQL deve ser isolado
300–500 | ~78–130 milhões | ~30–50 GB | Crítico — migrar para arquitetura recomendada
500+ | ~130 milhões+ | ~50 GB+ | Requer replanejamento da infraestrutura

O número exato de estações ainda não foi definido, mas as estimativas do projeto indicam um volume inicial compatível com as faixas menores da tabela - cenário em que o Servidor 3 da arquitetura mínima (160 GB SSD, 12 GB RAM) suporta com folga, sem risco de sobrecarga ou esgotamento de disco.

A decisão de adotar a arquitetura mínima neste momento é a correta: o sistema está em fase de desenvolvimento e validação, o escopo de estações ainda não está definido, e investir em 5 servidores antes de haver demanda comprovada representaria um gasto prematuro de recursos públicos. Quando o volume de estações e os requisitos de disponibilidade estiverem definidos, a expansão poderá ser planejada.

<br>

## 4. Justificativa da Decisão Adotada
Para o desenvolvimento do sistema, foi adotada a **Arquitetura Mínimo Aceitável**. Essa escolha foi embasada na avaliação dos requisitos funcionais e não funcionais do projeto, confirmando que todos eles são plenamente atendidos por essa configuração. Dentre as justificativas técnicas de escolha estão:

<br>

**4.1 - Custo de Infraestrutura**

A arquitetura recomendada exige 34 GB de RAM distribuídos em 5 servidores, além de orquestração mais complexa. A arquitetura mínima opera com 18 GB de RAM em 3 servidores, reduzindo significativamente o custo com hardware e manutenção. Em infraestrutura cloud equivalente, a diferença representaria uma economia estimada de $65–80/mês - valor que, em ambiente on-premise, se traduz em menor quantidade de servidores físicos adquiridos e mantidos. 

Os servidores que ficariam ociosos em boa parte do tempo (especialmente em cargas menores que 50 estações) não justificam o investimento adicional no cenário atual.

<br>

**4.2 - Volume de Dados e Escala**

Com o padrão de envio a cada 5 minutos por estação, o volume projetado para até 50 estações é de 7–13 milhões de registros/ano no PostgreSQL, ocupando aproximadamente 3–5 GB em disco. Esse volume está dentro da capacidade do Servidor 3 (160 GB SSD, 12 GB RAM), sem necessidade de isolamento adicional de componentes.

A separação completa de serviços em servidores independentes não traria ganhos proporcionais ao esforço adicional nesse cenário. A arquitetura mínima atende à demanda esperada e pode ser expandida.

<br>

**4.3 - Complexidade do Sistema**

A arquitetura com 5 servidores aumenta a complexidade em todas as etapas do projeto: o desenvolvimento exige controle de comunicação entre serviços, o deploy envolve mais componentes para configurar e orquestrar, e o monitoramento precisa cobrir múltiplos servidores simultaneamente. A abordagem mínima reduz essa carga ao manter tudo mais concentrado, o que simplifica a implementação e os testes (menos integrações para validar), facilita o debugging (um erro pode ser rastreado em um único processo, sem cruzar logs de servidores diferentes) e reduz a curva de aprendizado para toda a equipe.

<br>

**4.4 - Desempenho** 

Ao unificar o Backend, o Processador de Dados e o PostgreSQL em um único servidor (12 GB RAM, 160 GB SSD), elimina-se o custo extra de comunicação entre serviços. 

Dado o padrão de envio a cada 5 minutos por estação, o servidor processa cada lote com tempo de sobra antes do próximo chegar, sem acúmulo progressivo de carga. Esse comportamento torna o desempenho da arquitetura mínima plenamente adequado ao cenário proposto.

<br>

**4.5 - Manutenção e Evolução** 

Em uma arquitetura distribuída, identificar a origem de um problema exige correlacionar logs de múltiplos servidores, o que aumenta o tempo de resposta a incidentes.
A arquitetura mínima facilita a identificação de problemas e reduz a necessidade de monitoramento distribuído, já que ela tem menos superfície de falha e menos camadas para atravessar na hora de investigar. Além disso, permite uma evolução incremental: o sistema pode ser desacoplado futuramente, caso haja crescimento de escala ou necessidade de maior disponibilidade, sem que a base de código precise ser reescrita.

<br>

**4.6 - Conclusão** 

A escolha da **Arquitetura Mínimo Aceitável** foi motivada por um equilíbrio entre custo, simplicidade e desempenho. Todos os requisitos funcionais e não funcionais do projeto são atendidos por essa configuração. Essa abordagem permite entregar um sistema funcional, eficiente e sustentável dentro dos recursos disponíveis, evitar complexidade desnecessária sem comprometer a qualidade, e manter a possibilidade de evolução para uma arquitetura mais robusta conforme o escopo exigir.

---

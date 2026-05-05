# Sistema de Coleta de Dados de Estações Meteorológicas

O ClimaSense é uma plataforma de monitoramento meteorológico de baixo custo voltada à coleta, processamento e disponibilização de dados ambientais provenientes de estações equipadas com sensores de temperatura, umidade, pressão atmosférica, pluviometria e direção/velocidade do vento. 

A solução integra dispositivos via protocolos IoT, transmitindo os dados coletados a um servidor responsável pela recepção, persistência e processamento das informações. Os dados são disponibilizados em uma aplicação web com dashboards interativos, relatórios analíticos e um sistema de alertas. O acesso à plataforma é gerenciado por meio de dois níveis de usuário — administrador, responsável pela configuração e gestão do sistema, e usuário público, com acesso restrito à visualização das informações. 

A solução oferece suporte à tomada de decisão de órgãos públicos no monitoramento climático em tempo real, na identificação de riscos ambientais e na gestão preventiva de desastres naturais.

<br>

### Objetivo do Produto
 
O sistema ClimaSense tem como objetivo principal:
 
- Monitorar condições meteorológicas em tempo real através de estações distribuídas.
- Prevenir acidentes relacionados ao clima através de alertas automatizados.
- Proteger populações em áreas de risco com informações precisas e tempestivas.
- Educar estudantes do ensino médio sobre meteorologia através de guias interativos.
- Apoiar a tomada de decisão de órgãos públicos no monitoramento climático e na gestão preventiva de desastres naturais.

<br>

### Público-Alvo
 
| Perfil | Descrição |
|--------|-----------|
| **Administradores** | Gestores do sistema responsáveis pela configuração, monitoramento e geração de relatórios |
| **Usuários Comuns** | Cidadãos que receberão alertas e acompanharão dados meteorológicos em tempo real |
| **Estudantes** | Público do ensino médio interessado em aprender sobre meteorologia e ciências ambientais |
| **Gestores Públicos** | Autoridades que utilizam os dados para planejamento e prestação de contas |

<br>

## Principais Funcionalidades do Produto
 
### 1. Monitoramento em Tempo Real
 
- Coleta automática e contínua de dados provenientes de múltiplas estações meteorológicas.
- Visualização de parâmetros ambientais: temperatura, umidade, pressão atmosférica, pluviometria, velocidade e direção do vento, e qualidade do solo.
- Dashboards interativos com gráficos de linha e em tabelas.
- Análises estatísticas automáticas por período: média, máxima e mínima.
- Filtros por período (últimas 24h, semana, mês ou intervalo personalizado), por estação e por parâmetro meteorológico.
- Interface **responsiva** e adaptada para desktop, tablet e dispositivos móveis.

### 2. Hardware — Estações Meteorológicas Físicas
 
- Dispositivos baseados em **ESP32**, coletando dados 24 horas por dia, 7 dias por semana
- Cada estação é equipada com sensores de:
  - **Temperatura** (termômetro digital)
  - **Umidade do ar** (higrômetro)
  - **Pressão atmosférica** (barômetro)
  - **Pluviometria** (pluviômetro)
  - **Velocidade e direção do vento** (anemômetro)
  - **Condições do solo** (sensor de solo)
- Transmissão automática via **WiFi** com instalação simplificada (menos de 10 minutos por estação).

### 3. Coleta e Armazenamento de Dados
 
- Sistema de ingestão via protocolo **HTTP**, garantindo comunicação leve e eficiente entre os dispositivos e o servidor.
- Armazenamento de dados brutos em **MongoDB** para manutenção do histórico completo de medições.
- Armazenamento de dados processados e tratados em **PostgreSQL** para consultas otimizadas e geração de relatórios.
- Suporte dinâmico a diferentes tipos de sensores, permitindo expansão da rede sem necessidade de alterações estruturais no sistema.
- Validação automática da qualidade dos dados recebidos.

### 4. Sistema de Alertas Automáticos
 
- Monitoramento contínuo de todos os dados recebidos, com **disparo automático de alertas** quando parâmetros climáticos ultrapassam limites configurados.
- Canal de notificação disponível:
  - Notificações visuais com destaque e indicação de urgência.
- Cada alerta contém: localização da estação, parâmetro crítico e horário de detecção.

### 5. Gestão de Estações Meteorológicas
 
- Cadastro, edição e exclusão de estações meteorológicas (CRUD completo).
- Personalização de **nome** e **localização geográfica** de cada estação.
- Configuração individual de **unidades de medida** por parâmetro e por estação (ex.: Celsius/Fahrenheit, mm/polegadas, km/h / m/s).
- Monitoramento de status em tempo real: ativa, inativa ou em alerta.

### 6. Visualização das Estações em Mapa
 
- Mapa interativo exibindo a localização geográfica de todas as estações cadastradas.
- Identificação visual do status de cada estação diretamente no mapa (ativa, inativa).
- Seleção de estações individuais no mapa para acesso rápido aos dados detalhados.
- Facilita a identificação de cobertura geográfica e pontos sem monitoramento.

### 7. Dashboards Interativos
 
- Visualização por estação: gráficos detalhados de evolução temporal com seleção de parâmetro e período.
- Exportação dos dados em **CSV** e **XLS** para uso em documentos oficiais.

### 8. Autenticação e Gestão de Usuários
 
- Sistema de login seguro com autenticação baseada em **JWT** e expiração automática de sessão.
- Dois níveis de acesso:
  - **Usuário Público:** acesso apenas à visualização de informações e dados públicos (sem necessidade de autenticação).
  - **Administrador:** gerencia estações, parâmetros, alertas, outros administradores e relatórios.

### 9. Guia Educativo sobre Parâmetros Meteorológicos
 
- Guias explicativos interativos para cada parâmetro monitorado pelo sistema.
- Conteúdo estruturado por seção: definição, método de medição, unidades utilizadas, impactos na natureza e na sociedade, e riscos em condições extremas.
- Linguagem acessível e alinhada ao currículo do ensino médio.
- Conexão direta com os dados reais exibidos nas dashboards, tornando o aprendizado contextualizado.
- Público-alvo: estudantes de 14 a 18 anos.

<br>

## Backlog do Produto

| ID  | Prioridade | User Story | Sprint | Story Points |
|-----|------------|------------|--------|--------------|
| US1 | Alta | Eu como administrador, desejo realizar login na área administrativa do sistema, para acessar e gerenciar as funcionalidades administrativas da plataforma, garantindo que apenas usuários autorizados possam realizar alterações no sistema. | 1 | 13 |
| US2 | Alta | Eu como administrador, desejo cadastrar estações meteorológicas, para registrar os locais de coleta de dados climáticos. | 1 | 8 |
| US3 | Alta | Eu como administrador, desejo configurar parâmetros meteorológicos e seus limites, para definir quais variáveis ambientais serão monitoradas e identificar condições climáticas de risco. | 1 | 8 |
| US4 | Alta | Eu como administrador, desejo cadastrar novos administradores no sistema para permitir que outros usuários autorizados possam gerenciar a plataforma. | 1 | 8 |
| US5| Média | Eu como usuário do sistema, desejo visualizar as métricas das regiões cadastradas, para acompanhar e analisar as condições climáticas de cada local monitorado. | 2 | 8 |
| US6 | Média | Eu como usuário do sistema, desejo visualizar alertas climáticos gerados automaticamente quando uma medição ultrapassar um limite configurado, para identificar possíveis situações de risco ou desastres naturais. | 2 | 5 |
| US7 | Média | Eu como usuário do sistema, desejo visualizar dashboards com dados organizados por parâmetro e apresentados em gráficos e cards, para analisar variações de temperatura, umidade e outros indicadores climáticos de forma clara e eficiente. | 2 | 8 |
| US8 | Baixa | Eu como usuário do sistema, desejo visualizar guias explicativos sobre os parâmetros meteorológicos, para entender o significado das medições apresentadas. | 3 | 5 |
| US9 | Baixa | Eu como administrador, desejo gerar relatórios com dados meteorológicos coletados pelo sistema, para analisar informações climáticas e apoiar tomadas de decisão em situações de risco. | 3 | 5 |
| US10 | Baixa | Eu como administrador, desejo editar meu perfil administrativo para manter minhas informações atualizadas no sistema. | 3 | 5 |

📍**Documentação Completa** →
[Backlog do Produto](https://github.com/GeneSys-fatec/API-4DSM/blob/master/docs/Backlog-do-Produto.pdf)

---
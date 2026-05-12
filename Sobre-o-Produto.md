# Sistema de Coleta de Dados de Estações Meteorológicas

O ClimaSense é uma plataforma de monitoramento meteorológico de baixo custo voltada à coleta, processamento e disponibilização de dados ambientais provenientes de estações equipadas com sensores de temperatura, umidade, pressão atmosférica, pluviometria e direção/velocidade do vento. 

A solução integra dispositivos via protocolos IoT, transmitindo os dados coletados a um servidor responsável pela recepção, persistência e processamento das informações. Os dados são disponibilizados em uma aplicação web com dashboards interativos, relatórios analíticos e um sistema de alertas. O acesso à plataforma é gerenciado por meio de dois níveis de usuário — administrador, responsável pela configuração e gestão do sistema, e usuário público, com acesso restrito à visualização das informações. 

A solução oferece suporte à tomada de decisão de **Órgãos Públicos** no monitoramento climático em tempo real, na identificação de riscos ambientais e na gestão preventiva de desastres naturais.

<br>

### Objetivo do Produto
 
O sistema ClimaSense tem como objetivo principal:
 
- Monitorar condições meteorológicas em tempo real através de estações distribuídas.
- Prevenir acidentes relacionados ao clima através de alertas automatizados.
- Proteger populações em áreas de risco com informações precisas e tempestivas.
- Apoiar a tomada de decisão de órgãos públicos no monitoramento climático e na gestão preventiva de desastres naturais.
- Disponibilizar um guia educativo sobre parâmetros meteorológicos como recurso complementar de conscientização e capacitação.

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
- Visualização de parâmetros ambientais: temperatura, umidade, pressão atmosférica, pluviometria, velocidade e direção do vento.
- Dashboards interativos com gráficos de linha e em tabelas.
- Análises estatísticas automáticas por período: média, máxima e mínima.
- Filtros por período (últimas 24h, semana, mês ou intervalo personalizado), por estação e por parâmetro meteorológico.
- Interface **responsiva** e adaptada para desktop, tablet e dispositivos móveis.

### 2. Hardware — Estações Meteorológicas Físicas
 
- Dispositivos baseados em **ESP32**, coletando dados 24 horas por dia, 7 dias por semana.
- Cada estação é equipada com sensores de:
  - **Temperatura** (termômetro digital).
  - **Umidade do ar** (higrômetro).
  - **Pressão atmosférica** (barômetro).
  - **Pluviometria** (pluviômetro).
  - **Velocidade e direção do vento** (anemômetro).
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
 
- Visualização por estação: tabelas e gráficos detalhados de evolução temporal com seleção de parâmetro e período.

### 8. Autenticação e Gestão de Usuários
 
- Sistema de login seguro com autenticação baseada em **JWT** e expiração automática de sessão.
- Dois níveis de acesso:
  - **Usuário Público:** acesso apenas à visualização de informações e dados públicos (sem necessidade de autenticação).
  - **Administrador:** gerencia estações, parâmetros, alertas, outros administradores e relatórios.

### 9. Guia Educativo sobre Parâmetros Meteorológicos
 
- Guias explicativos para cada parâmetro monitorado pelo sistema.
- Conteúdo estruturado por seção: definição, método de medição, unidades utilizadas, impactos na natureza e na sociedade, e riscos em condições extremas.
- Linguagem acessível e alinhada ao currículo do ensino médio.
- Conexão direta com os dados reais exibidos nas dashboards, tornando o aprendizado contextualizado.
- Público-alvo: estudantes de 14 a 18 anos.

### 10. Relatórios Analíticos

- Geração de pelo menos três relatórios distintos para análise dos dados coletados.
- Relatório de histórico de medições por estação, parâmetro e período.
- Relatório de ocorrência e frequência de alertas disparados.
- Relatório comparativo entre estações meteorológicas.
- Exportação dos relatórios em CSV e XLS para uso em documentos oficiais.

---
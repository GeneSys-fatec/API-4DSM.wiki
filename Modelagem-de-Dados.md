Documentação do esquema do banco de dados relacional (PostgreSQL) utilizado pelo Projeto ClimaSense. Ele armazena os dados processados e estruturados, como informações das estações, parâmetros, medições, alertas e relatórios gerados.
 
<br>

## 1. Diagrama (DER)
 
<img width="2527" height="1391" alt="Modelagem de Dados - API" src="https://github.com/user-attachments/assets/5947590e-1bab-4865-b3f2-6996e712ea01" />

---

<br>

## 2. Descrição das Tabelas
 
### `groupings` (Agrupamentos)
Permite organizar estações em grupos lógicos (ex: por região, município ou órgão responsável).
 
Campo | Tipo | Descrição
-- | -- | --
id | int | Identificador único do agrupamento (Chave Primária)
name | varchar(100) | Nome do agrupamento
description | text | Descrição detalhada do agrupamento
 
**Relacionamentos:**
`groupings.id` é referenciada por `stations.id_grouping` — Um agrupamento pode conter múltiplas estações.
 
---
 
### `stations` (Estações)
Armazena as informações de identificação, localização e status de cada estação meteorológica física.
 
Campo | Tipo | Descrição
-- | -- | --
id | int | Identificador único da estação (Chave Primária)
name | varchar(100) | Nome da estação
address | varchar(255) | Endereço físico ou descrição da localização
latitude | decimal(10,8) | Coordenada de latitude da estação
longitude | decimal(11,8) | Coordenada de longitude da estação
id_datalogger | varchar(50) | Identificador do datalogger associado à estação
id_grouping | int | Chave estrangeira que referencia `groupings.id`
id_usuario | int | Chave estrangeira que referencia `users.id`
status | boolean | Indica se a estação está ativa (`true`) ou inativa (`false`)
created_at | timestamptz | Data de criação do registro
 
**Relacionamentos:**
- `stations.id` é referenciada por `parameters.id_station` — Uma estação pode ter múltiplos parâmetros.
- `stations.id` é referenciada por `reports.id_station` — Uma estação pode ter múltiplos relatórios.
---
 
### `parameter_types` (Tipos de Parâmetro)
Tabela de referência que define os tipos de grandezas que podem ser medidas pelas estações (ex: Temperatura, Umidade, Pressão Atmosférica).
 
Campo | Tipo | Descrição
-- | -- | --
id | int | Identificador único do tipo de parâmetro (Chave Primária)
json_key | varchar(50) | Chave usada no payload JSON enviado pela estação
name | varchar(100) | Nome do tipo de parâmetro (ex: "Temperatura")
unit | varchar(20) | Unidade de medida padrão (ex: "°C", "%", "mm")
factor_value | decimal(10,4) | Fator de conversão aplicado ao valor bruto
offset_value | decimal(10,4) | Offset de calibração aplicado ao valor
description | text | Descrição do parâmetro
min_expected | decimal(10,4) | Valor mínimo esperado para o parâmetro
max_expected | decimal(10,4) | Valor máximo esperado para o parâmetro
 
**Relacionamentos:**
`parameter_types.id` é referenciada por `parameters.id_parameter_type` — Um tipo de parâmetro pode estar associado a múltiplos parâmetros.
 
---
 
### `parameters` (Parâmetros)
Representa um sensor específico instalado em uma estação. É o elo entre a estação física e o tipo de grandeza que ela mede.
 
Campo | Tipo | Descrição
-- | -- | --
id | int | Identificador único do parâmetro (Chave Primária)
id_station | int | Chave estrangeira que referencia `stations.id`
id_parameter_type | int | Chave estrangeira que referencia `parameter_types.id`
sensor_model | varchar(100) | Modelo do sensor físico instalado
active | boolean | Indica se o parâmetro está ativo
 
**Relacionamentos:**
- `parameters.id` é referenciada por `measurements.id_parameter` — Um parâmetro pode ter múltiplas medições.
- `parameters.id` é referenciada por `alert_rules.id_parameter` — Um parâmetro pode ter múltiplas regras de alerta.
---
 
### `measurements` (Medições)
Tabela central do sistema. Armazena cada leitura recebida de um parâmetro, tanto o valor bruto quanto o valor já convertido.
 
Campo | Tipo | Descrição
-- | -- | --
id | bigint | Identificador único da medição (Chave Primária)
id_parameter | int | Chave estrangeira que referencia `parameters.id`
raw_value | decimal(12,4) | Valor bruto recebido da estação, sem conversão
value | decimal(12,4) | Valor processado, após aplicação de fator e offset
collected_at | timestamptz | Data e hora em que a medição foi coletada na estação
received_at | timestamptz | Data e hora em que a medição foi recebida pelo sistema
 
**Relacionamentos:**
`measurements.id` é referenciada por `alert_logs.id_measurement` — Uma medição pode gerar um ou mais registros de alerta.
 
---
 
### `alert_rules` (Regras de Alerta)
Define as condições que disparam um alerta para um determinado parâmetro (ex: "Temperatura > 35°C").
 
Campo | Tipo | Descrição
-- | -- | --
id | int | Identificador único da regra (Chave Primária)
id_parameter | int | Chave estrangeira que referencia `parameters.id`
name | varchar(100) | Nome descritivo da regra
operador | smallint | Operador de comparação (ex: `>`, `<`, `=`, `!=`)
p1 | decimal(10,4) | Valor primário de referência para a comparação
p2 | decimal(10,4) | Valor secundário (usado em condições de intervalo)
message | text | Mensagem exibida quando o alerta é disparado
severity | severity_enum | Nível de severidade: `low`, `medium` ou `high`
active | boolean | Indica se a regra está ativa
created_at | timestamptz | Data de criação da regra
 
**Relacionamentos:**
`alert_rules.id` é referenciada por `alert_logs.id_alert_rule` — Uma regra pode gerar múltiplos registros de alerta ao longo do tempo.
 
---
 
### `alert_logs` (Registros de Alerta)
Registra cada evento em que uma medição violou uma regra de alerta. É o histórico de ocorrências do sistema.
 
Campo | Tipo | Descrição
-- | -- | --
id | bigint | Identificador único do registro (Chave Primária)
id_alert_rule | int | Chave estrangeira que referencia `alert_rules.id`
id_measurement | bigint | Chave estrangeira que referencia `measurements.id`
titulo | varchar(255) | Título do alerta gerado
texto | text | Descrição detalhada do evento
triggered_value | decimal(12,4) | Valor da medição que disparou o alerta
triggered_at | timestamptz | Data e hora em que o alerta foi disparado
resolved_at | timestamptz | Data e hora em que o alerta foi resolvido (nullable)
status | alert_status_enum | Status atual do alerta: `active`, `resolved` ou similar
 
---
 
### `reports` (Relatórios)
Armazena os relatórios gerados a partir dos dados de uma estação, permitindo consultas históricas e exportações.
 
Campo | Tipo | Descrição
-- | -- | --
id | int | Identificador único do relatório (Chave Primária)
name | varchar(150) | Nome do relatório
type | report_type_enum | Tipo do relatório (ex: diário, mensal, por parâmetro)
id_station | int | Chave estrangeira que referencia `stations.id`
generated_by | int | Chave estrangeira que referencia `users.id`
generated_at | timestamptz | Data e hora de geração do relatório
params | jsonb | Parâmetros utilizados na geração (filtros, período, etc.)
file_path | varchar(255) | Caminho do arquivo gerado (exportação)
 
---
 
### `users` (Usuários)
Armazena as contas de usuários com acesso à plataforma web.
 
Campo | Tipo | Descrição
-- | -- | --
id | int | Identificador único do usuário (Chave Primária)
name | varchar(100) | Nome completo do usuário
email | varchar(150) | E-mail utilizado para login
password_hash | varchar(255) | Senha armazenada como hash
status | boolean | Indica se o usuário está ativo (`true`) ou inativo (`false`)
created_at | timestamptz | Data de criação da conta
 
**Relacionamentos:**
- `users.id` é referenciada por `stations.id_usuario` — Um usuário pode ser responsável por múltiplas estações.
- `users.id` é referenciada por `reports.generated_by` — Um usuário pode gerar múltiplos relatórios.
---
 
<br>

## 3. Relacionamentos Resumidos
 
Tabela origem | Tabela destino | Tipo | Descrição
-- | -- | -- | --
groupings | stations | 1:N | Um agrupamento contém várias estações
users | stations | 1:N | Um usuário é responsável por várias estações
stations | parameters | 1:N | Uma estação possui vários parâmetros
parameter_types | parameters | 1:N | Um tipo de parâmetro é usado em vários parâmetros
parameters | measurements | 1:N | Um parâmetro gera várias medições
parameters | alert_rules | 1:N | Um parâmetro pode ter várias regras de alerta
alert_rules | alert_logs | 1:N | Uma regra pode gerar vários registros de alerta
measurements | alert_logs | 1:N | Uma medição pode disparar vários alertas
stations | reports | 1:N | Uma estação pode ter vários relatórios
users | reports | 1:N | Um usuário pode gerar vários relatórios
 
---
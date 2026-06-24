Este documento centraliza as diretrizes técnicas e operacionais adotadas para a gerência de banco de dados do projeto. Abrange a modelagem de dados, a gerência de schema (migrations e seeds) e a estrutura do pipeline de processamento (ETL).

Seu objetivo é garantir a consistência, integridade e rastreabilidade dos dados coletados pelas estações meteorológicas, descrevendo as decisões de persistência poliglota desde a recepção dos dados brutos até a disponibilização para consumo no dashboard.

---

## Sumário

1. [Por que dois bancos de dados?](#1-por-que-dois-bancos-de-dados)
2. [MongoDB — onde os dados chegam](#2-mongodb--onde-os-dados-chegam)
3. [PostgreSQL — onde os dados ficam](#3-postgresql--onde-os-dados-ficam)
4. [Modelo de dados](#4-modelo-de-dados)
5. [Pipeline ETL](#5-pipeline-etl)
6. [Migrations — schema no Git](#6-migrations--schema-no-git)
7. [Seeds — dados iniciais](#7-seeds--dados-iniciais)
8. [Segurança](#8-segurança)
9. [Referências](#9-referências)

---

## 1. Por que dois bancos de dados?

O problema central do projeto é que cada tipo de sensor ESP32 envia um JSON com estruturas e campos variados:

```json
{ "uid": "PLUVIOMETRO-01", "chuva_mm": 2, "umidade": 85, "temperatura": 23.42 }
{ "uid": "QUALIDADE_AR-01", "co2": 412, "pm25": 18.5 }
{ "uid": "SOLO-01", "ph": 6.8, "umidade_solo": 65 }
```

Se tentássemos receber tudo diretamente no PostgreSQL, precisaríamos de uma tabela com dezenas de colunas (a maioria nula para cada sensor). Além disso, a adição de novos sensores exigiria alterações estruturais frequentes em produção.

A solução adotada foi utilizar dois bancos com papéis distintos (conceito de **Persistência Poliglota**):

* **MongoDB**: Recebe os dados brutos e semiestruturados exatamente como enviados pelos sensores.
* **PostgreSQL**: Armazena as informações estruturadas e tratadas após o processamento pelo pipeline ETL.

```mermaid
flowchart LR
    ESP32[ESP32] --> Receptor[Receptor Flask]
    Receptor --> MongoDB[(MongoDB)]
    MongoDB --> ETL[Processador ETL]
    ETL --> PostgreSQL[(PostgreSQL)]
    PostgreSQL --> Backend[Backend Node.js]
    Backend --> Dashboard[Dashboard]
```

O MongoDB funciona como uma fila resiliente de entrada, enquanto o PostgreSQL serve como o repositório de dados estruturado e definitivo do sistema.

---

## 2. MongoDB — onde os dados chegam

### Por que MongoDB?

Foram avaliadas e descartadas as seguintes alternativas:
* **Redis**: Armazenamento em memória que oferece risco de perda de dados caso o serviço sofra uma interrupção inesperada.
* **Cassandra**: Escalabilidade projetada para volumes muito acima da demanda atual do projeto.
* **DynamoDB**: Dependência direta de provedor de nuvem (AWS), dificultando a execução do ambiente de desenvolvimento local.

O MongoDB oferece a flexibilidade necessária para o esquema dinâmico do JSON, mantém persistência em disco e facilita o ambiente local com Docker.

### Configuração de ambiente

| Parâmetro | Valor |
| :--- | :--- |
| **Banco de Dados** | `sensor_data` |
| **Coleção** | `leituras` |
| **Variável de Conexão** | `MONGO_URI` |

### Exemplo de documento bruto

```json
{
  "_id": "648f1a2b...",
  "uid": "PLUVIOMETRO-01",
  "unixtime": 1782298282,
  "chuva_mm": 2,
  "umidade": 85,
  "temperatura": 23.42,
  "_processada": false
}
```

O atributo `_processada` atua como controle para o pipeline ETL, sinalizando quais leituras ainda não foram integradas ao banco relacional.

### Comandos de suporte

```bash
# Verificação de status de conexão
mongosh --eval "db.adminCommand('ping')"

# Contagem de registros pendentes de processamento
mongosh sensor_data --eval "db.leituras.countDocuments({ _processada: { \$ne: true } })"

# Consulta à última leitura recebida
mongosh sensor_data --eval "db.leituras.find().sort({ unixtime: -1 }).limit(1).pretty()"
```

---

## 3. PostgreSQL — onde os dados ficam

### Por que PostgreSQL?

* **MySQL**: Apresenta otimização menos eficiente para consultas de séries temporais com relacionamentos complexos.
* **SQLite**: Possui limitações de escrita concorrente, gerando bloqueios operacionais com múltiplos processos ativos.
* **Soluções proprietárias**: Exigem custos de licenciamento que inviabilizariam o escopo do projeto.

### Recursos estruturais utilizados

| Recurso | Utilização prática |
| :--- | :--- |
| `TIMESTAMPTZ` | Preserva informações com fuso horário correto para análise de séries temporais. |
| `BIGSERIAL` | Garante integridade física e capacidade de expansão para a tabela de medições. |
| `NUMERIC(12,4)` | Evita problemas de arredondamento de ponto flutuante nos dados científicos. |
| `ENUM` | Restringe estados válidos de alertas (por exemplo, `active` ou `resolved`). |
| `ON CONFLICT` | Permite operações de escrita idempotentes no pipeline de dados. |

### Configuração de conexão (TypeORM)

```typescript
export const AppDataSource = new DataSource({
    type: "postgres",
    host: process.env.DB_HOST!,
    port: Number(process.env.DB_PORT!),
    username: process.env.DB_USERNAME!,
    password: process.env.DB_PASSWORD!,
    database: process.env.DB_DATABASE!,
    synchronize: true,
    dropSchema: false,
    entities: ["src/entities/*.ts"],
    migrations: ["src/migrations/*.ts"],
});
```

---

## 4. Modelo de dados

O banco de dados relacional é estruturado de forma normalizada, composto por 7 tabelas integradas. A estrutura física de chaves primárias (PK) e estrangeiras (FK) organiza-se da seguinte forma:

### Estrutura das Tabelas

| Tabela | Coluna | Tipo | Atributo | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| **stations** | `id`<br>`name`<br>`idDatalogger`<br>`isActive` | SERIAL<br>VARCHAR<br>VARCHAR<br>BOOLEAN | PK<br>-<br>-<br>- | Identificador único da estação<br>Nome descritivo da estação<br>Identificação física do datalogger<br>Status de atividade da estação |
| **parameterTypes** | `id`<br>`json_key`<br>`unit`<br>`factor`<br>`offset` | SERIAL<br>VARCHAR<br>VARCHAR<br>NUMERIC<br>NUMERIC | PK<br>-<br>-<br>-<br>- | Identificador do tipo de parâmetro<br>Chave correspondente no JSON bruto<br>Unidade de medida (ex: °C, %)<br>Fator de calibração numérica<br>Desvio de calibração numérica |
| **parameters** | `id`<br>`idStation`<br>`idTypeParam` | SERIAL<br>INTEGER<br>INTEGER | PK<br>FK (stations)<br>FK (parameterTypes) | Identificador do vínculo associativo<br>Vínculo com a estação física<br>Vínculo com o tipo de parâmetro |
| **parameterLimits** | `id`<br>`idTypeParam`<br>`minExpected`<br>`maxExpected` | SERIAL<br>INTEGER<br>NUMERIC<br>NUMERIC | PK<br>FK (parameterTypes)<br>-<br>- | Identificador único do limite<br>Vínculo com o tipo de parâmetro (1:1)<br>Valor mínimo aceitável do sensor<br>Valor máximo aceitável do sensor |
| **measurements** | `id`<br>`id_parameter`<br>`raw_value`<br>`value`<br>`collected_at` | BIGSERIAL<br>INTEGER<br>NUMERIC<br>NUMERIC<br>TIMESTAMPTZ | PK<br>FK (parameters)<br>-<br>-<br>- | Identificador único da medição<br>Vínculo com o parâmetro configurado<br>Valor bruto enviado pelo sensor<br>Valor tratado pós-calibração<br>Carimbo de data/hora da coleta |
| **alert_logs** | `id`<br>`id_parameter`<br>`id_measurement`<br>`triggered_value`<br>`status` | BIGSERIAL<br>INTEGER<br>BIGINT<br>NUMERIC<br>VARCHAR | PK<br>FK (parameters)<br>FK (measurements)<br>-<br>- | Identificador único do alerta<br>Vínculo com o parâmetro em alerta<br>Vínculo com a medição que gerou o alerta<br>Valor numérico capturado no alerta<br>Status ('active' ou 'resolved') |
| **administrator** | `id`<br>`email`<br>`password`<br>`status` | SERIAL<br>VARCHAR<br>VARCHAR<br>BOOLEAN | PK<br>UK<br>-<br>- | Identificador único do usuário<br>E-mail do administrador (único)<br>Hash bcrypt da senha de acesso<br>Status ativo/inativo |

### Fluxo de Relacionamentos

* **Associação N:N** (Muitos-para-Muitos) entre `stations` e `parameterTypes` resolvida pela tabela associativa `parameters`.
* **Associação 1:1** (Um-para-Um) entre `parameterTypes` e `parameterLimits` para configuração de regras de aceitação física.
* **Associação 1:N** (Um-para-Muitos) entre `parameters` e `measurements` para o histórico de coletas.
* **Associação 1:N** (Um-para-Muitos) entre `measurements` e `alert_logs` para registro de ocorrências de desvio de limites.

### Relacionamento intermediário de parâmetros

A tabela `parameters` resolve a associação de muitos-para-muitos entre as estações e seus respectivos tipos de sensores. Com isso, evitam-se redundâncias textuais na tabela `measurements`.

Para consultar o valor medido e sua unidade associada:

```sql
SELECT m.value, pt.unit, s.name AS estacao
FROM measurements m
JOIN parameters p ON m.id_parameter = p.id
JOIN "parameterTypes" pt ON p."idTypeParam" = pt.id
JOIN stations s ON p."idStation" = s.id
WHERE m.id = 1;
```

Essa modelagem atende às três primeiras formas normais de normalização de dados (1FN, 2FN e 3FN).

---

## 5. Pipeline ETL

O fluxo de processamento e transformação é construído em FastAPI e Pandas, agendado de forma contínua com execução periódica a cada 2 minutos.

```markdown
1. EXTRAÇÃO (MongoDB)
   Recupera os registros que apresentam o marcador de processamento inativo.
   
2. TRANSFORMAÇÃO (Pandas)
   Aplica filtros de validação conforme as regras de limites físicos de cada tipo de sensor.

3. CARGA (PostgreSQL)
   Grava as medições tratadas usando lógica idempotente.

4. PURGA (MongoDB)
   Remove com segurança os documentos processados da base de entrada.
```

### Regras de validação física

```python
SENSOR_RULES = {
    "pluviometro": {
        "chuva_mm": (0, 1000), 
        "umidade": (0, 100), 
        "temperatura": (-50, 60)
    },
    "qualidade_ar": {
        "co2": (200, 5000), 
        "pm25": (0, 500), 
        "qualidade_index": (1, 5)
    },
    "solo": {
        "umidade_solo": (0, 100), 
        "ph": (3, 10), 
        "temp_solo": (-20, 60)
    }
}
```

A limpeza no MongoDB ocorre estritamente após a confirmação de commit no PostgreSQL, evitando perda de informações em caso de falhas na execução do processo intermediário.

---

## 6. Migrations — schema no Git

As alterações de banco são gerenciadas via migrations do TypeORM localizadas no diretório `backend/src/migrations/`.

| Ordem | Migration | Dependência de Execução |
| :--- | :--- | :--- |
| 1 | `CreateStationsTable` | Sem dependências prévias |
| 2 | `CreateParameterTypesTable` | Sem dependências prévias |
| 3 | `CreateParametersTable` | Depende de *Stations* e *ParameterTypes* |
| 4 | `CreateParameterLimitsTable` | Depende de *ParameterTypes* |
| 5 | `CreateMeasurementsTable` | Depende de *Parameters* |
| 6 | `CreateAlertLogsTable` | Depende de *Measurements* e *Parameters* |

### Comandos de gerência

```bash
# Execução das migrações pendentes
npm run db:cli -- migration:run -d src/data-source.ts

# Reversão do último estado aplicado
npm run db:cli -- migration:revert -d src/data-source.ts

# Verificação de conformidade do schema físico
npm run db:cli -- schema:log -d src/data-source.ts
```

---

## 7. Seeds — dados iniciais

O startup do backend executa populadores automáticos de dados estruturais. Todos os seeds utilizam estratégias de validação de duplicidade para garantir a reexecução segura.

| Seed | Escopo de Inserção |
| :--- | :--- |
| `seedParameterTypes()` | Configuração inicial dos 9 tipos de parâmetros monitorados. |
| `seedStations()` | Registro inicial de estações físicas e associações. |
| `seedAdministrator()` | Criação de perfil administrativo com credenciais criptografadas. |

---

## 8. Segurança

* **Gerenciamento de Segredos**: Dados sensíveis e variáveis de ambiente são mantidos sob escopo dinâmico fora de controle de versão (`.env`).
* **Mínimo Privilégio**: As conexões de aplicação utilizam credenciais com permissões estritamente restritas a manipulações de registros (DML), sem permissões administrativas sobre a infraestrutura.
* **Isolamento Físico**: Dispositivos IoT interagem apenas com a API Flask do receptor, impedindo conexões diretas aos nós de persistência de dados.
* **Segurança de Acesso**: Senhas de credenciais utilizam codificação hash com algoritmo bcrypt.

---

## 9. Referências

* Gene Kim et al. — *The DevOps Handbook* (2016)
* Jez Humble, David Farley — *Continuous Delivery* (2010)
* Martin Fowler — *Polyglot Persistence* (2011) e *Evolutionary Database Design* (2016)
* Scott Ambler, Pramod Sadalage — *Refactoring Databases* (2006)
* Ralph Kimball — *The Data Warehouse ETL Toolkit* (2004)
* Martin Kleppmann — *Designing Data-Intensive Applications* (2017)
* Edgar F. Codd — *A Relational Model of Data* (1970)
* Google SRE Team — *Site Reliability Engineering* (2016)

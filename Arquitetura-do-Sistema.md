Documentação da arquitetura do sistema ClimaSense, descrevendo seus componentes, o fluxo de dados e o funcionamento na prática.
 
> ℹ️ Para informações sobre como configurar e executar cada componente, consulte o [Guia de Configuração](https://github.com/GeneSys-fatec/API-4DSM/wiki/Guia-de-Configuração).
 
<br>
 
## Sumário
 
- [1. Visão Geral](#1-visão-geral)
- [2. Componentes do Sistema](#2-componentes-do-sistema)
- [3. Fluxo de Dados](#3-fluxo-de-dados)
- [4. Infraestrutura e Ambientes](#4-infraestrutura-e-ambientes)
- [5. Stack Tecnológica](#5-stack-tecnológica)
- [6. Custos de Infraestrutura](#6-custos-de-infraestrutura)

<br>
 
## 1. Visão Geral
 
A aplicação está hospedada em servidores **on-premise** (máquinas locais), escolhidos pelo controle total sobre o hardware, sem custo recorrente de cloud e acesso direto à rede interna. Por tratar-se de um projeto de caráter estratégico, toda a infraestrutura opera sobre **VMs isoladas**, garantindo isolamento, integridade e estabilidade entre os componentes.
 
O sistema operacional adotado é o **Red Hat Enterprise Linux (RHEL 9)**, escolhido por seu suporte empresarial oficial, certificação para ambientes de missão crítica e compatibilidade com o stack utilizado.
 
O sistema é composto por seis componentes que atuam em sequência, desde a coleta física dos dados até a exibição ao usuário final. A comunicação entre eles utiliza **HTTP** para ingestão de dados das estações e **TCP/IP** para comunicação entre os serviços internos.
 
Toda a infraestrutura é orquestrada via **GitHub Actions com self-hosted runner**, garantindo padronização, rastreabilidade e automação completa do pipeline de deploy.

![Arquitetura Lógica - API](https://github.com/user-attachments/assets/b4e9168b-ac20-4340-89d0-05cabac0e292)
 
<br>
 
## 2. Componentes do Sistema
 
### Estação Meteorológica (ESP32)
 
Ponto de origem dos dados. O microcontrolador ESP32 coleta leituras dos sensores físicos instalados na estação e as envia via **HTTP** ao Receptor de Dados a cada 1 minuto.
 
Sensores suportados: temperatura, umidade, pressão atmosférica, pluviometria, velocidade e direção do vento.
 
**Tecnologias:** ESP32 · Sensores meteorológicos · WiFi · HTTP
 
---
 
### Receptor de Dados
 
Porta de entrada do sistema. Recebe o pacote de dados brutos enviado pela estação e o persiste no MongoDB sem realizar nenhuma transformação. Sua única responsabilidade é garantir que **nenhum dado seja perdido na ingestão** — mesmo que o processamento esteja lento ou indisponível.
 
**Tecnologias:** Python · HTTP · TCP/IP
 
---
 
### Banco Não Relacional (MongoDB)
 
Armazena os dados brutos recebidos pelo Receptor. Atua como **buffer entre a ingestão e o processamento**, recebendo um único insert por estação a cada envio com as leituras de todos os sensores. Sua estrutura flexível acomoda diferentes configurações de estações sem necessidade de alterações no schema.
 
**Tecnologias:** MongoDB · TCP/IP
 
---
 
### Processador de Dados
 
Responsável pela etapa de transformação. Em intervalos regulares, busca os dados brutos no MongoDB, **valida, normaliza e estrutura** as medições em formato relacional e as persiste no PostgreSQL. Registros inválidos são sinalizados e não avançam para o banco relacional.
 
**Tecnologias:** Python · TCP/IP
 
---
 
### Banco Relacional (PostgreSQL)
 
Banco principal do sistema. Armazena os dados já estruturados e normalizados, prontos para consulta. É a fonte de dados para dashboards, relatórios e alertas.
 
**Requisitos mínimos que o banco do cliente deve atender:**
- Usuário de aplicação com permissões `SELECT`, `INSERT`, `UPDATE`, `DELETE` e `CREATE` em schema dedicado.
- Acesso de rede à instância do banco a partir das VMs do Backend e do Processador.
- Versão compatível com o ORM adotado.
- Extensões necessárias habilitadas previamente pelo DBA do cliente.
**Tecnologias:** PostgreSQL · TCP/IP
 
---
 
### Back-end (API)
 
API em TypeScript responsável por fornecer os dados ao front-end e gerenciar as regras de negócio do sistema: cadastro e gerenciamento de estações, parâmetros climáticos, alertas e usuários. Todas as rotas privadas são protegidas por autenticação **JWT**.
 
**Tecnologias:** Node.js · TypeScript · HTTP
 
---
 
### Front-end
 
Interface web que consome a API do back-end. Exibe dashboards interativos, relatórios analíticos, alertas automáticos e o mapa geográfico das estações ao usuário final.
 
**Tecnologias:** React · TypeScript · HTTP

---
 
<br>
 
## 3. Fluxo de Dados
 
O diagrama abaixo ilustra como os dados percorrem o sistema, da estação física até o usuário final:

![Arquitetura Física - API](https://github.com/user-attachments/assets/e059fc75-130e-4ff1-9b94-f3a76f12691e)
 
```
[Estação ESP32]
      |
      | HTTP
      ↓
[Receptor de Dados]
      |
      | TCP/IP (insert imediato)
      ↓
[MongoDB] ←— dados brutos
      |
      | TCP/IP (leitura periódica)
      ↓
[Processador de Dados]
      |
      | TCP/IP (dados normalizados)
      ↓
[PostgreSQL] ←— dados estruturados
      |
      | TCP/IP
      ↓
[Back-end API]
      |
      | HTTP
      ↓
[Front-end] ←— usuário final
```
 
### Como funciona na prática!
 
**1. Coleta**

A estação meteorológica (ESP32) lê os sensores e empacota as medições. A cada 1 minuto, envia um único payload HTTP ao Receptor de Dados com as leituras de todos os sensores daquele ciclo.
 
**2. Ingestão**

O Receptor de Dados recebe o payload e o persiste diretamente no MongoDB, sem nenhum processamento. Essa separação garante que a ingestão seja rápida e resiliente — mesmo que o processamento esteja lento ou indisponível, os dados brutos não são perdidos.
 
**3. Processamento**

O Processador de Dados executa periodicamente, buscando os registros brutos ainda não processados no MongoDB. Para cada registro, valida os valores, aplica as conversões necessárias, estrutura as medições no modelo relacional e as persiste no PostgreSQL. Registros inválidos são sinalizados e não avançam para o banco relacional.
 
**4. Disponibilização**

O Back-end expõe uma API REST que consulta o PostgreSQL para responder às requisições do Front-end: dados históricos, estatísticas, alertas e informações das estações cadastradas.
 
**5. Visualização**

O Front-end consome a API e exibe as informações ao usuário por meio de dashboards interativos, gráficos históricos, mapa de estações e painel de alertas.
 
<br>
 
## 4. Infraestrutura e Ambientes
 
### 4.1 Configuração de VMs
 
O projeto adota **1 VM por componente (5 VMs)**, garantindo isolamento total de falhas e conformidade com os requisitos estratégicos do cliente.
 
| VM  | Componente           | RAM   | CPU          | Armazenamento | Sistema Operacional | Restrições                                               |
|-----|----------------------|-------|--------------|---------------|---------------------|----------------------------------------------------------|
| 1   | Receptor HTTP        | 2 GB  | 1 vCPU       | 10 GB SSD     | RHEL 9              | Expõe apenas porta HTTP para as estações                 |
| 2   | MongoDB              | 4 GB  | 1 vCPU       | 50 GB SSD     | RHEL 9              | Acessível apenas pelas VMs do Receptor e do Processador  |
| 3   | Processador de Dados | 2 GB  | 1 vCPU       | 20 GB SSD     | RHEL 9              | Acessa MongoDB e banco do cliente; sem exposição externa |
| 4   | Back-end API         | 4 GB  | 1 vCPU       | 30 GB SSD     | RHEL 9              | Acessa banco do cliente; expõe API apenas para o Frontend|
| 5   | Front-end            | 4 GB  | 1 vCPU       | 10 GB SSD     | RHEL 9              | Única VM com acesso público                              |
| —   | **Total**            | **16 GB** | **5 vCPUs** | **120 GB SSD** | —                  | —                                                        |
 
> ℹ️ O MongoDB recebe 50 GB de armazenamento por ser o componente com maior pressão de disco — acumula documentos temporários das estações antes do processamento.
 
### 4.2 Ambientes
 
O projeto opera em dois ambientes completamente isolados, cada um com VMs, banco de dados e configurações dedicadas:
 
| Ambiente | Finalidade | Comportamento |
|---|---|---|
| **Produção** | Utilizado pelos usuários finais | Banco protegido; deploy exige aprovação manual via GitHub Environments |
| **Homologação** | Testes e validações pelo PO | Resetado a cada nova release, mantendo estado limpo |
 
> ℹ️ O ambiente de homologação utiliza a **Red Hat Developer Subscription**, permitida oficialmente para uso produtivo em até 16 sistemas sem custo — eliminando o licenciamento duplicado para testes.
 
### 4.3 Política de Segurança
 
- Todas as **rotas privadas** são protegidas por autenticação JWT.
- Credenciais sensíveis (senhas, tokens) são armazenadas como **GitHub Secrets** — nunca no código.
- O self-hosted runner conecta ao GitHub **de dentro para fora** via HTTPS — nenhuma porta é aberta no firewall para conexões externas.
- O runner é executado sob um **usuário dedicado sem privilégios de root**, isolando o processo de deploy.
- Todos os registros armazenados em produção devem ser mantidos, garantindo **integridade histórica e rastreabilidade**.

### 4.4 Escalabilidade
 
A arquitetura foi dimensionada com margem de segurança para a demanda esperada, podendo escalar verticalmente ou horizontalmente conforme o número de estações e usuários cresça. A tabela abaixo indica os limites práticos por faixa de estações:
 
| Faixa de estações | Gargalo esperado | Ação recomendada |
|---|---|---|
| **Até 20** | Nenhum | Configuração padrão é suficiente |
| **20–50** | MongoDB (RAM) | Monitorar uso de RAM do MongoDB |
| **50–150** | Processador (CPU) | Reduzir tamanho do lote de processamento |
| **150–300** | Processador + Backend | Garantir VMs separadas para cada componente |
| **300–500** | MongoDB (working set) | Solicitar VM com mais RAM para o MongoDB |
| **500+** | Todas as VMs | Requer renegociação de especificações com o cliente |
 
<br>
 
## 5. Stack Tecnológica
 
| Camada | Tecnologia |
|---|---|
| **Hardware** | ESP32 + Sensores Meteorológicos |
| **Comunicação (Estação → Sistema)** | HTTP |
| **Receptor de Dados** | Python |
| **Banco de Dados Brutos** | MongoDB |
| **Processador de Dados** | Python |
| **Banco de Dados Tratados** | PostgreSQL |
| **Back-end** | Node.js + TypeScript |
| **Front-end** | React + TypeScript |
| **Autenticação** | JWT |
| **Sistema Operacional** | Red Hat Enterprise Linux (RHEL 9) |
| **Infraestrutura** | On-premise |
| **Pipeline CI/CD** | GitHub Actions + Self-hosted Runner |

<br>

## 6. Custos de Infraestrutura
 
> ℹ️ Os valores abaixo são referências para planejamento orçamentário. O licenciamento do Red Hat Enterprise Linux é cobrado em dólar americano (US$) diretamente pela Red Hat ou por revendedor autorizado. A conversão para reais varia conforme a cotação vigente no momento da contratação.
 
### 6.1 Composição dos Custos
 
| Item | Tipo | Responsabilidade |
|---|---|---|
| **Servidores on-premise** | Custo único (hardware próprio) | Cliente |
| **Red Hat Enterprise Linux (RHEL 9)** | Recorrente anual — por VM | Equipe GeneSys |
| **Banco de dados relacional (PostgreSQL)** | Hardware, licença e operação | Cliente |
| **Self-hosted Runner** | Gratuito — instalado no servidor | Equipe GeneSys |
| **GitHub Actions** | Gratuito para repositórios públicos + minutos ilimitados para self-hosted | Equipe GeneSys |
| **Energia e conectividade** | Variável conforme contrato | Cliente |
 
### 6.2 Estimativa por Cenário

O custo de licenciamento RHEL varia conforme o número de VMs sob responsabilidade da equipe e o nível de suporte contratado. Os valores abaixo são os preços oficiais da loja Red Hat (redhat.com, 2025/2026).

### Preços oficiais por VM/ano

| Tier | Preço/VM/ano |
|---|---|
| Self-Support | US$ 383,90 |
| Standard | US$ 878,90 |
| Premium | US$ 1.428,90 |

> **Self-Support:** sem suporte ao cliente Red Hat. Não recomendado para produção. Apenas deploy em sistemas físicos.
> **Standard:** suporte em horário comercial (9h–18h), canais web e telefone, casos ilimitados.
> **Premium:** suporte 24x7 para severidades 1 e 2. Recomendado para ambientes de missão crítica (ex: Defesa Civil).

---

### Comparativo por cenário

| Cenário | VMs | Self-Support/ano | Standard/ano | Premium/ano |
|---|---|---|---|---|
| **Padrão adotado (5 VMs)** | Receptor, MongoDB, Processador, Backend, Frontend | US$ 1.919,50 | US$ 4.394,50 | US$ 7.144,50 |
| **Homologação (espelho 5 VMs)** | +5 VMs adicionais | US$ 0 *(Developer Sub)* | US$ 0 *(Developer Sub)* | US$ 0 *(Developer Sub)* |
| **Total padrão + homologação** | **10 VMs** | **US$ 1.919,50** | **US$ 4.394,50** | **US$ 7.144,50** |

---

### Observações

- Os valores do cenário padrão (5 VMs) batem exatamente com os preços oficiais da loja Red Hat: ~US$ 4.395 Standard / ~US$ 7.145 Premium.
- **Ambiente de homologação** pode utilizar a **Red Hat Developer Subscription**, oficialmente permitida para uso produtivo em até 16 sistemas sem custo — eliminando o licenciamento duplicado para o ambiente de testes.
- Para ambientes de missão crítica como Defesa Civil, a licença **Premium** é recomendada pelo suporte 24x7.
- A licença **Standard** cobre suporte em horário comercial e é adequada para equipes com operação diurna.
### 6.3 Recomendação
 
Para um órgão público de Defesa Civil, onde o sistema opera em cenários críticos de gestão de riscos e desastres naturais, recomenda-se a **licença RHEL Premium** no ambiente de produção, garantindo suporte 24/7 e cobertura fora do horário comercial.
 
---
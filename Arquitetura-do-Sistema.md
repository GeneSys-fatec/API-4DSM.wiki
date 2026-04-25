Documentação da arquitetura do sistema ClimaSense, descrevendo seus componentes, o fluxo de dados e o funcionamento na prática.
 
<br>

## 1. Visão Geral
 
A aplicação está hospedada em servidores on-premise (máquinas locais), escolhidos pelo controle total sobre o hardware e acesso direto à rede interna. O ambiente utiliza o sistema operacional **Ubuntu Server 22.04 LTS** pela sua leveza, estabilidade e ampla compatibilidade com ferramentas de produção.
 
O sistema é composto por seis componentes que atuam em sequência, desde a coleta física dos dados até a exibição ao usuário final. A comunicação entre eles utiliza **HTTP** para ingestão de dados das estações e **TCP/IP** para comunicação entre os serviços internos.
 
<img width="1856" height="841" alt="Arquitetura Lógica - API" src="https://github.com/user-attachments/assets/b4e9168b-ac20-4340-89d0-05cabac0e292" />
 
<br>

## 2. Componentes do Sistema
 
### Estação Meteorológica (ESP32)
Ponto de origem dos dados. O microcontrolador ESP32 coleta leituras dos sensores físicos instalados na estação (temperatura, umidade, pressão, pluviometria, entre outros) e as envia via **HTTP** ao Receptor de Dados.
 
**Tecnologias:** ESP32 · Sensores meteorológicos · WiFi · HTTP
 
---
 
### Receptor de Dados
Porta de entrada do sistema. Recebe o pacote de dados brutos enviado pela estação e o persiste no MongoDB, sem realizar nenhuma transformação. Sua única responsabilidade é garantir que **nenhum dado seja perdido na ingestão**.
 
**Tecnologias:** Python · HTTP · TCP/IP
 
---
 
### Banco Não Relacional (MongoDB)
Armazena os dados brutos recebidos pelo Receptor. Atua como **buffer entre a ingestão e o processamento**, recebendo um único insert por estação a cada envio — com informações de todos os sensores. Sua estrutura flexível permite armazenar leituras sem esquema rígido, acomodando diferentes configurações de estações.
 
**Tecnologias:** MongoDB · TCP/IP
 
---
 
### Processador de Dados
Responsável pela etapa de transformação. 
Em intervalos regulares, busca os dados brutos no MongoDB, **valida, normaliza e estrutura** as medições em formato relacional e as persiste no PostgreSQL. É aqui que ocorre a limpeza e a preparação dos dados para consumo.
 
**Tecnologias:** Node.js · TCP/IP
 
---
 
### Banco Relacional (PostgreSQL)
Banco principal do sistema. 
Armazena os dados já estruturados e normalizados, prontos para consulta. É a fonte para dashboards, relatórios e alertas.
 
**Tecnologias:** PostgreSQL · TCP/IP
 
---
 
### Back-end (API)
API em TypeScript responsável por fornecer os dados ao front-end e gerenciar as regras de negócio do sistema: cadastro e gerenciamento de estações, parâmetros climáticos, alertas e usuários.
 
**Tecnologias:** Node.js · TypeScript · HTTP
 
---
 
### Front-end
Interface web que consome a API do back-end. 
Exibe dashboards interativos, relatórios analíticos, alertas automáticos e o mapa geográfico das estações ao usuário final.
 
**Tecnologias:** React · TypeScript · HTTP
 
---
 
<br>

## 3. Fluxo de Dados
 
O diagrama abaixo ilustra como os dados percorrem o sistema, da estação física até o usuário final:
 
<img width="1908" height="818" alt="Arquitetura Física - API" src="https://github.com/user-attachments/assets/6e1b1b8c-373b-4f68-8f79-904ec7a572c4" />
 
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
 
<br>

### Como funciona na prática
 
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

## 4. Stack Tecnológica
 
Camada | Tecnologia
-- | --
Hardware | ESP32 + Sensores Meteorológicos
Comunicação (Estação → Sistema) | HTTP
Receptor de Dados | Python
Banco de Dados Brutos | MongoDB
Processador de Dados | Node.js
Banco de Dados Tratados | PostgreSQL
Back-end | Node.js + TypeScript
Front-end | React + TypeScript
Sistema Operacional | Ubuntu Server 22.04 LTS
Infraestrutura | On-premise

---

<p align="center">
  Desenvolvido pela <strong>GeneSys</strong> em parceria com a <strong>Tecsus</strong><br>
  Fatec São José dos Campos - 4º Semestre
</p>
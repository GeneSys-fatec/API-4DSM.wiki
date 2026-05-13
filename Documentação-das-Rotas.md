O sistema ClimaSense utiliza **Swagger (OpenAPI)** como documentação oficial e interativa de todas as rotas da API. Através dele é possível visualizar os endpoints disponíveis, os parâmetros esperados, exemplos de requisição e resposta, e os códigos de retorno de cada rota — sem necessidade de configuração adicional.
 
🔗 **Acesse a documentação interativa em:** `http://[IP-DO-SERVIDOR]/docs`.

> ⚠️ O endereço será atualizado após a implantação em ambiente de produção.
 
<br>
 
## Sumário
 
- [1. Rotas Públicas](#1-rotas-públicas)
- [2. Autenticação](#2-autenticação)
- [3. Estações](#3-estações)
- [4. Parâmetros](#4-parâmetros)
- [5. Tipos de Parâmetro](#5-tipos-de-parâmetro)
- [6. Limites de Parâmetro](#6-limites-de-parâmetro)
- [7. Alertas](#7-alertas)
- [8. Weather (Dados Meteorológicos)](#8-weather-dados-meteorológicos)
- [9. Administradores](#9-administradores)

<br>
 
## 1. Rotas Públicas
 
Rotas acessíveis sem autenticação. Permitem que usuários não autenticados consultem dados meteorológicos e informações das estações para visualização no portal público.
 
![Rotas Públicas](https://github.com/user-attachments/assets/b5776af7-72d7-4878-a5f4-e9f17d45f2b2)
 
---
 
## 2. Autenticação
 
Rotas responsáveis pelo controle de acesso ao sistema. Gerenciam o login de administradores e a emissão de tokens **JWT** utilizados para proteger as rotas privadas.
 
![Rotas de Autenticação](https://github.com/user-attachments/assets/1dab5df1-375c-4ee6-8fba-ae6d9caa0dad)
 
---
 
## 3. Estações
 
Rotas para gerenciamento completo das estações meteorológicas (CRUD). Permitem cadastrar, consultar, editar e remover estações, além de gerenciar sua localização geográfica e status.
 
![Rotas Estações](https://github.com/user-attachments/assets/64c3056f-c7bd-4b98-b127-4eff3b24304e)
 
---
 
## 4. Parâmetros
 
Rotas para gerenciamento dos parâmetros associados a cada estação — ou seja, os sensores instalados e as grandezas que eles medem (temperatura, umidade, pressão, entre outros).
 
![Rotas Parâmetros](https://github.com/user-attachments/assets/605dde10-4a18-46df-8162-83455addff58)
 
---
 
## 5. Tipos de Parâmetro
 
Rotas para gerenciamento da tabela de referência de tipos de grandezas meteorológicas. Define os tipos disponíveis no sistema (ex: Temperatura, Umidade, Pressão Atmosférica) com suas unidades e fatores de conversão.
 
![Rotas Tipo de Parâmetro](https://github.com/user-attachments/assets/65449f11-be95-409b-bb42-6cf573c69a26)
 
---
 
## 6. Limites de Parâmetro
 
Rotas para configuração dos limites aceitáveis de cada parâmetro. Esses limites são utilizados pelo sistema para validar as medições recebidas e disparar alertas quando os valores ultrapassam os thresholds configurados.
 
![Rotas Limites de Parâmetro](https://github.com/user-attachments/assets/b69b2e51-e96b-4b4a-8821-f80ad079a567)
 
---
 
## 7. Alertas
 
Rotas para gerenciamento das regras de alerta e consulta do histórico de ocorrências. Permitem configurar condições de disparo, definir níveis de severidade (`low`, `medium`, `high`) e acompanhar os alertas ativos e resolvidos.
 
![Rotas Alerta](https://github.com/user-attachments/assets/5db273b1-ef78-4f86-a0a1-38359981526f)
 
---
 
## 8. Weather (Dados Meteorológicos)
 
Rotas para consulta dos dados meteorológicos processados. Fornecem as medições estruturadas ao front-end para exibição nos dashboards, gráficos históricos e relatórios analíticos.
 
![Rotas Weather](https://github.com/user-attachments/assets/03d71533-2389-47fd-a397-81ee5a9682ad)
 
---
 
## 9. Administradores
 
Rotas para gerenciamento das contas de administrador do sistema. Permitem cadastrar, editar e remover administradores, sendo acessíveis apenas por usuários já autenticados com perfil de administrador.
 
![Rotas Administradores](https://github.com/user-attachments/assets/30557f7e-8280-4889-87f0-84b2713be6bf)
 
---
 
> ℹ️ Para detalhes completos de cada rota — parâmetros, corpo da requisição, exemplos e códigos de resposta — consulte a documentação interativa do Swagger no endereço indicado no início desta página.

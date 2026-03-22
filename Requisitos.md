# 📑 Requisitos do Sistema 

### 🔸 Requisitos Funcionais
| Requisito | Descrição |
|-----------|-----------|
| **RF01** | **Modelo de Dados Dinâmico**: O sistema deve ser capaz de registrar estações meteorológicas com conjuntos variáveis de sensores. |
| **RF02** | **Gerenciamento de Entidades**: O sistema deve oferecer operações completas de criação, leitura, atualização e exclusão (CRUD) para estações, parâmetros meteorológicos, alertas e usuários. |
| **RF03** | **Recepção de Dados**: O sistema deve receber os dados enviados pelas estações ESP32 a cada 5 minutos, validá-los e armazená-los, registrando ao menos o identificador da estação, o parâmetro medido, o valor e data/hora da coleta. |
| **RF04** | **Dashboards e Relatórios**: O sistema deve exibir dashboards interativos com os parâmetros meteorológicos em tempo real e gerar ao menos 3 relatórios estatísticos distintos. |
| **RF05** | **Geração de Alertas**: O sistema deve gerar alertas automaticamente quando um parâmetro meteorológico ultrapassar limites configuráveis. |
| **RF06** | **Desenvolvimento de Datalogger**: O sistema embarcado (ESP32) deve implementar um datalogger capaz de coletar, registrar localmente e transmitir os dados dos sensores para o receptor de dados. |
| **RF07** | **Estação Meteorológica Física**: Deve ser construída ao menos uma estação meteorológica física funcional, com os sensores necessários integrados ao ESP32 e operacional para envio de dados ao sistema. |
| **RF08** | **Tutorial Educativo**: O sistema deve disponibilizar um guia explicativo sobre o significado de cada parâmetro meteorológico monitorado, acessível a usuários sem conhecimento técnico prévio. |
| **RF09** | **Controle de Acesso**: Implementação de um sistema de controle de acesso com, no mínimo, dois níveis de usuário - administrador (com acesso total às configurações) e público (com acesso restrito à visualização dos dashboards). | 
 
### 🔸 Requisitos Não Funcionais
| Requisito | Descrição |
|-----------|-----------|
| **RNF01** | **Experiência do Usuário (UX)**: Os dashboards devem possuir design que priorize usabilidade, clareza das informações e boa experiência visual para facilitar a análise dos dados meteorológicos. |
| **RNF02** | **Documentação de APIs**: Todas as rotas da API devem ser documentadas com descrição do endpoint, método HTTP, parâmetros aceitos, formato do corpo da requisição e exemplos de resposta, preferencialmente em formato OpenAPI/Swagger. |
| **RNF03** | **Pipeline de Integração Contínua (CI)**: O repositório deve conter um pipeline de CI que execute automaticamente testes e verificações de qualidade de código a cada push ou pull request, impedindo a integração de código que não passe nas validações definidas. |
| **RNF04** | **Deploy Automatizado**: Implementação de processo de deploy automatizado adaptado às necessidades de órgãos públicos, garantindo eficiência, escalabilidade e conformidade com padrões e infraestruturas governamentais. |
 
<br>
# Sistema de Coleta de Dados de Estações Meteorológicas

O ClimaSense é uma plataforma de monitoramento meteorológico de baixo custo voltada à coleta, processamento e disponibilização de dados ambientais provenientes de estações equipadas com sensores de temperatura, umidade, pressão atmosférica, pluviometria e direção/velocidade do vento. 

A solução integra dispositivos via protocolos IoT, transmitindo os dados coletados a um servidor responsável pela recepção, persistência e processamento das informações. Os dados são disponibilizados em uma aplicação web com dashboards interativos, relatórios analíticos e um sistema de alertas. O acesso à plataforma é gerenciado por meio de dois níveis de usuário — administrador, responsável pela configuração e gestão do sistema, e usuário público, com acesso restrito à visualização das informações. 

A solução oferece suporte à tomada de decisão de órgãos públicos no monitoramento climático em tempo real, na identificação de riscos ambientais e na gestão preventiva de desastres naturais.

<br>

### Principais Funcionalidades:

- **Datalogger** e **estação meteorológica física** para registro e envio de dados ambientais.
- **Coleta automatizada de dados meteorológicos** enviados por sensores instalados em estações meteorológicas.
- **Armazenamento e processamento dos dados ambientais** em um sistema centralizado.
- **Cadastro e gerenciamento** de estações meteorológicas, parâmetros climáticos, alertas e usuários (CRUD).
- **Dashboards interativos** para visualização de dados meteorológicos em gráficos e indicadores.
- Geração de **relatórios analíticos** com estatísticas sobre os dados coletados.
- Sistema de **alertas automáticos** quando parâmetros climáticos ultrapassarem limites definidos.
- **Visualização das estações meteorológicas em mapa**, facilitando a identificação geográfica dos pontos de coleta.
- **Guia educativo** sobre parâmetros meteorológicos, explicando o significado das medições apresentadas.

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

📍**Documentação Completa do Backlog do Produto** →
[Backlog do Produto](https://github.com/user-attachments/files/26166943/Backlog.do.Produto.pdf)

---

<p align="center">
  Desenvolvido pela <strong>GeneSys</strong> em parceria com a <strong>Tecsus</strong><br>
  Fatec São José dos Campos - 4º Semestre
</p>
# 1. Monitoramento

O projeto possui um sistema de monitoramento utilizando **Prometheus**, **Grafana** e **Node Exporter**, com o objetivo de acompanhar continuamente a saúde e o desempenho da infraestrutura responsável por atender o órgão de defesa civil ambiental.

As métricas monitoradas incluem utilização de CPU, memória, swap e espaço em disco de cada uma das cinco máquinas virtuais que compõem a arquitetura da solução, além da disponibilidade dos serviços que compõem a aplicação.

O monitoramento permite identificar gargalos de desempenho, indisponibilidades e consumo excessivo de recursos, possibilitando ações preventivas antes que os serviços sejam impactados.

## 1.1 Visão Geral

O **Prometheus** é uma ferramenta de monitoramento e alertas open-source responsável por coletar e armazenar métricas em tempo real.

Ele realiza consultas periódicas nos serviços monitorados, armazenando informações sobre utilização de recursos e disponibilidade dos componentes da infraestrutura.

Com base nas regras configuradas, o Prometheus pode acionar alertas sempre que uma métrica ultrapassar os limites estabelecidos.

## 1.2 Componentes Utilizados

| Componente | Função |
|------------|---------|
| Prometheus | Coleta e armazena as métricas da infraestrutura |
| Node Exporter | Exporta métricas do sistema operacional, como CPU, memória, disco e rede |
| Grafana | Gera dashboards e painéis para visualização das métricas armazenadas pelo Prometheus e gerencia o disparo visual dos alertas configurados |

---

# 2. Instalação e Configuração do Prometheus

## 2.1 Atualização dos Pacotes

```bash
sudo dnf update -y
```

## 2.2 Criação do Usuário Prometheus

```bash
sudo useradd --no-create-home --shell /bin/false prometheus
```

## 2.3 Criação dos Diretórios

```bash
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
sudo chown prometheus:prometheus /var/lib/prometheus
```

## 2.4 Download e Extração

```bash
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.46.0/prometheus-2.46.0.linux-amd64.tar.gz
tar -xvf prometheus-2.46.0.linux-amd64.tar.gz
cd prometheus-2.46.0.linux-amd64
```

## 2.5 Instalação dos Binários

```bash
sudo mv console* /etc/prometheus
sudo mv prometheus.yml /etc/prometheus
sudo chown -R prometheus:prometheus /etc/prometheus
sudo mv prometheus /usr/local/bin/
```

## 2.6 Configuração do Serviço

Criar o arquivo:

```bash
sudo nano /etc/systemd/system/prometheus.service
```

Conteúdo:

```ini
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```

## 2.7 Inicialização do Serviço

```bash
sudo systemctl start prometheus
sudo systemctl enable prometheus
sudo systemctl status prometheus
```

## 2.8 Acesso à Interface

```text
http://<ip_da_maquina>:9090
```

---

# 3. Instalação do Node Exporter

## 3.1 Download e Instalação

```bash
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
sudo tar xvfz node_exporter-*.*-amd64.tar.gz
sudo mv node_exporter-*.*-amd64/node_exporter /usr/local/bin/
```

## 3.2 Criação do Usuário

```bash
sudo useradd -rs /bin/false node_exporter
```

## 3.3 Configuração do Serviço

Criar o arquivo:

```bash
sudo nano /etc/systemd/system/node_exporter.service
```

Conteúdo:

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

## 3.4 Inicialização do Serviço

```bash
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
sudo systemctl status node_exporter
```

## 3.5 Integração com o Prometheus

Editar:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Adicionar:

```yaml
scrape_interval: 5s

static_configs:
  - targets: ['<ip_da_maquina>:9100']
```

## 3.6 Reinicialização do Prometheus

```bash
sudo systemctl restart prometheus
```

---

# 4. Instalação e Configuração do Grafana

## 4.1 Adição do Repositório

Criar o arquivo de repositório do Grafana:

```bash
sudo nano /etc/yum.repos.d/grafana.repo
```

Conteúdo do arquivo:

```ini
[grafana]
name=grafana
baseurl=https://packages.grafana.com/oss/rpm
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://packages.grafana.com/gpg.key
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
```

## 4.2 Instalação do Grafana

```bash
sudo dnf install grafana -y
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
sudo systemctl status grafana-server
```

## 4.3 Acesso à Interface

```text
http://<ip_da_maquina>:3000
```

Credenciais padrão:

```text
Usuário: admin
Senha: admin
```

## 4.4 Configuração da Fonte de Dados

1. Acessar o Grafana.
2. Selecionar **Add Data Source**.
3. Escolher **Prometheus**.
4. Informar:

```text
http://<ip_da_maquina>:9090
```

5. Clicar em **Save & Test**.

## 4.5 Importação do Dashboard

1. Clicar no ícone **+** do menu lateral.
2. Selecionar **Import**.
3. Utilizar o Dashboard ID:

```text
1860
```

4. Selecionar o Prometheus como fonte de dados.
5. Clicar em **Import**.

Após a importação, os dashboards estarão disponíveis para acompanhamento das métricas da infraestrutura.

---

# 5. Regras de Alerta e Métricas Monitoradas
Para garantir uma resposta escalonada e permitir que a equipe entre em ação caso ocorra algum incidente, foram definidos dois níveis de severidade: estado de atenção e estado crítico. Isso permite que a equipe tome medidas preventivas antes que os serviços caiam completamente ou comecem a apresentar travamentos e falhas que comprometam o funcionamento do sistema.

## 5.1 Regras de Alerta

| Componente            | Métrica Monitorada     | Condição de Atenção        | Condição Crítica | Tempo de Persistência |
|----------------------|------------------------|----------------------------|------------------|------------------------|
| VM1 - Receptor HTTP   | Utilização de CPU      | > 70% e ≤ 85%              | > 85%            | 5 minutos              |
| VM1 - Receptor HTTP   | Tráfego de Rede        | > 2.5 Mbps                 | > 3.2 Mbps       | 5 minutos              |
| VM2 - MongoDB         | Memória RAM Livre      | < 30% e ≥ 15%              | < 15%            | 5 minutos              |
| VM2 - MongoDB         | Espaço em Disco        | > 80% e ≤ 90%              | > 90%            | 5 minutos              |
| VM3 - Processador     | Utilização de CPU      | > 75% e ≤ 90%              | > 90%            | 5 minutos              |
| VM4 - Backend API     | Utilização de CPU      | > 70% e ≤ 85%              | > 85%            | 5 minutos              |
| VM5 - Frontend        | Utilização de CPU      | > 70% e ≤ 85%              | > 85%            | 5 minutos              |
| VM5 - Frontend        | Tráfego de Rede        | > 6.0 Mbps                | > 8.0 Mbps       | 5 minutos              |
| Todas as VMs | Status da Máquina | N/A | Offline (`up = 0`) | Imediato |

## 5.2 Plano de Resposta aos Alertas

### CPU (Receptor HTTP, Processador, Backend API e Frontend)

| Item | Descrição |
|--------|--------|
| Função | Garantir capacidade de processamento dos serviços da aplicação |
| Possíveis causas | Aumento de requisições das estações (Receptor HTTP), crescimento do volume de dados processados (Processador), aumento de consultas e regras de negócio executadas (Backend API) ou crescimento do número de acessos simultâneos (Frontend) |
| Impacto | Lentidão, aumento de latência, filas acumuladas ou indisponibilidade parcial dos serviços |
| Atenção | Investigar a causa do aumento de CPU. Verificar se houve crescimento da carga esperada do sistema ou se o consumo foi provocado por comportamento anormal, como processamento excessivo, consultas ineficientes, loops ou falhas na aplicação. Confirmar se o aumento é temporário ou recorrente e avaliar se a capacidade atual da VM continuará suficiente para suportar a demanda prevista. Caso necessário, planejar a ampliação dos recursos computacionais da VM antes que o serviço atinja estado crítico. |
| Crítico | Uso de CPU acima do limite configurado para o serviço de forma contínua por 5 minutos; ação: aumentar a capacidade computacional da VM. |

### Memória RAM (Receptor HTTP, Processador, Backend API e MongoDB)

| Item | Descrição |
|--------|--------|
| Função | Garantir a execução dos serviços e o armazenamento temporário de dados em memória durante o processamento das requisições |
| Possíveis causas | Aumento de concorrência de requisições, crescimento do volume de dados processados, maior utilização de cache e acúmulo de processos simultâneos |
| Impacto | Lentidão geral dos serviços, aumento de latência, falhas de processamento ou indisponibilidade parcial das VMs |
| Atenção | Investigar o aumento do consumo de memória em cada VM, verificando se está relacionado ao crescimento esperado da carga ou a comportamentos anormais como vazamento de memória ou acúmulo de processos |
| Crítico | Uso de memória RAM acima do limite configurado para o alerta de forma contínua por 5 minutos; ação: aumentar a capacidade da VM afetada | 

### Espaço em Disco (MongoDB)

| Item | Descrição |
|--------|--------|
| Função | Armazenar o histórico das medições meteorológicas |
| Possíveis causas | Crescimento contínuo do volume de dados armazenados |
| Impacto | Impossibilidade de armazenar novas medições |
| Atenção | Investigar a causa do crescimento do armazenamento. Verificar se o aumento está dentro do esperado para a quantidade de estações monitoradas e para a política de retenção de dados adotada. Identificar quais coleções estão consumindo mais espaço e estimar o tempo restante até atingir a capacidade máxima. Caso necessário, planejar a expansão do armazenamento antes que o serviço atinja estado crítico. |
| Crítico | Uso de disco acima do limite configurado para o alerta de forma contínua por 5 minutos; ação: expandir o armazenamento da VM. |

### Tráfego de Rede (Receptor HTTP e Frontend)

| Item | Descrição |
|------|------------|
| Função | Garantir a comunicação entre os componentes do sistema e os usuários |
| Possíveis causas | Aumento de estações enviando dados, crescimento de usuários acessando o sistema ou maior volume de dados trafegados |
| Impacto | Aumento de latência, lentidão nas respostas, perda de pacotes ou indisponibilidade do serviço |
| Atenção | Verificar se o aumento de tráfego é esperado (uso normal do sistema) ou anômalo. Monitorar latência e estabilidade das conexões para identificar se o consumo se mantém ou continua crescendo. |
| Crítico | Rede próxima da saturação, com risco de falhas na comunicação. Ação: aumentar capacidade de rede da infraestrutura (largura de banda ou instância mais robusta) ou otimizar a comunicação entre frontend, backend e sensores para reduzir o volume de requisições. |
### Observação

Em cenários de crescimento da carga, os componentes devem ser monitorados na seguinte ordem de prioridade:

- **Receptor HTTP** — ponto de entrada dos dados das estações; qualquer gargalo ou indisponibilidade afeta toda a cadeia de processamento.
- **Processador** — responsável pela transformação dos dados recebidos; falhas ou saturação impactam diretamente a atualização das informações.
- **MongoDB** — responsável pela persistência dos dados brutos e pelo suporte ao processamento.
- **Backend API** — responsável por disponibilizar os dados processados para consumo pelos usuários e sistemas.
- **Frontend** — responsável pela visualização das informações pelos usuários.

### Todas as VMs - Status da Máquina

| Item | Descrição |
|--------|--------|
| Função | Garantir a disponibilidade dos serviços da infraestrutura |
| Possíveis causas | Falha de hardware, sistema operacional ou indisponibilidade da VM |
| Impacto | Indisponibilidade total do serviço afetado |
| Crítico | Restaurar imediatamente a VM ou o serviço afetado |
| Escalabilidade | Alta disponibilidade (redundância e tolerância a falhas) |

---

## 5.3 Regras de Alerta dos Serviços da Aplicação

| Alerta | Condição de Disparo | Tempo de Persistência |
|---------|---------|---------|
| Fila de Processamento Travada | A fila de dados do Processador deixa de consumir mensagens ou apresenta acúmulo contínuo sem redução ao longo do tempo | 5 minutos |
| API com falhas críticas (Backend) | A API passa a retornar erros de forma recorrente, comprometendo o atendimento das requisições | 1 minuto |

Esses alertas complementam o monitoramento da infraestrutura, permitindo identificar falhas tanto em nível de máquina quanto em nível de aplicação. Enquanto os alertas de CPU, memória, disco, rede e disponibilidade avaliam a saúde das máquinas virtuais, os alertas desta seção verificam o funcionamento dos componentes da solução e o comportamento dos serviços executados sobre essas máquinas.

## 5.3 Metodologia de Validação dos Alertas (Testes com Locust)

Os limites de atenção e crítico definidos neste relatório foram validados por meio de testes de carga utilizando a ferramenta **Locust**, com o objetivo de simular o comportamento real de usuários e estações enviando requisições simultâneas para o sistema.

Durante os testes, a carga foi aumentada progressivamente em número de usuários simultâneos, permitindo observar o impacto direto no consumo de CPU, memória e tráfego de rede em cada uma das VMs. As métricas foram coletadas em tempo real através do **Prometheus**, com visualização e análise no **Grafana**, garantindo a correlação entre aumento de carga e degradação de desempenho.

O ponto de definição dos níveis de alerta foi identificado quando cada métrica começou a apresentar sinais de saturação, como aumento consistente de utilização de recursos, elevação de latência.

---

### Resultados dos Testes de Carga (Locust)

| VM | Cenário de Carga | Métrica Observada | Resultado |
|----|------------------|------------------|------------|
| VM1 - Receptor HTTP | 150 usuários (~83 req/s) | CPU ~50% | Baseline de operação |
| VM1 - Receptor HTTP | 247 usuários (~137 req/s) | CPU > 70% | Início do estado de atenção |
| VM1 - Receptor HTTP | 300 usuários (~166 req/s) | CPU > 85% | Estado crítico |
| VM1 - Receptor HTTP | Pico de tráfego | Rede > 2.5 Mbps | Atenção de rede atingida |
| VM1 - Receptor HTTP | Pico de tráfego | Rede > 3.2 Mbps | Estado crítico de rede |

| VM | Cenário de Carga | Métrica Observada | Resultado |
|----|------------------|------------------|------------|
| VM2 - MongoDB | 150 usuários (~250 ops/s) | RAM ~50% livre | Baseline de operação |
| VM2 - MongoDB | 247 usuários (~412 ops/s) | RAM < 30% livre | Estado de atenção |
| VM2 - MongoDB | 300 usuários (~500 ops/s) | RAM < 15% livre | Estado crítico |

| VM | Cenário de Carga | Métrica Observada | Resultado |
|----|------------------|------------------|------------|
| VM3 - Processador | 150 usuários | CPU ~50% | Baseline de operação |
| VM3 - Processador | 263 usuários (~291 dados/s) | CPU > 75% | Estado de atenção |
| VM3 - Processador | 315 usuários (~349 dados/s) | CPU > 90% | Estado crítico |

| VM | Cenário de Carga | Métrica Observada | Resultado |
|----|------------------|------------------|------------|
| VM4 - Backend API | 150 usuários (~150 req/s) | CPU ~50% | Baseline de operação |
| VM4 - Backend API | 247 usuários (~247 req/s) | CPU > 70% | Estado de atenção |
| VM4 - Backend API | 300 usuários (~300 req/s) | CPU > 85% | Estado crítico |

| VM | Cenário de Carga | Métrica Observada | Resultado |
|----|------------------|------------------|------------|
| VM5 - Frontend | 150 usuários (~200 req/s) | CPU ~50% | Baseline de operação |
| VM5 - Frontend | 247 usuários (~329 req/s) | CPU > 70% | Estado de atenção |
| VM5 - Frontend | 300 usuários (~400 req/s) | CPU > 85% | Estado crítico |
| VM5 - Frontend | Pico de tráfego | Rede > 6.0 Mbps | Atenção de rede atingida |
| VM5 - Frontend | Pico de tráfego | Rede > 8.0 Mbps | Estado crítico de rede |


  <img src="https://github.com/user-attachments/assets/59cf49f4-a0d2-4e66-917e-2f73d40ba6db" width="800"/>


  <img src="https://github.com/user-attachments/assets/970ee913-5d96-407e-8489-c947a3cc217d" width="800"/>



Os resultados demonstram que os limites definidos para CPU, memória e tráfego de rede correspondem aos pontos de degradação observados nos testes de carga, validando os alertas configurados no sistema de monitoramento.

---

# 6. Conclusão

A estratégia de monitoramento adotada permite acompanhar continuamente os recursos computacionais das cinco máquinas virtuais do projeto, possibilitando a identificação antecipada de gargalos relacionados a processamento, memória e armazenamento.

Dessa forma, a equipe consegue agir de forma proativa, reduzindo riscos de indisponibilidade e garantindo maior confiabilidade para a solução.
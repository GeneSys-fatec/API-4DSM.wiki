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

| Componente         | Métrica Monitorada | Condição de Atenção | Condição Crítica | Tempo de Persistência |
|-------------------|-------------------|------------------------------|----------------------------|----------------------|
| VM1 - Receptor HTTP | Utilização de CPU | > 70% e ≤ 85% | > 85% | 5 minutos |
| VM2 - MongoDB | Memória RAM Livre | < 30% e ≥ 15% | < 15% | 5 minutos |
| VM2 - MongoDB | Espaço em Disco | > 80% e ≤ 90% | > 90% | 5 minutos |
| VM3 - Processador | Utilização de CPU | > 75% e ≤ 90% | > 90% | 5 minutos |
| VM4 - Backend API | Utilização de CPU | > 70% e ≤ 85% | > 85% | 5 minutos |
| VM5 - Frontend | Utilização de CPU | > 70% e ≤ 85% | > 85% | 5 minutos |
| Todas as VMs | Status da Máquina | N/A | Offline (`up = 0`) | 1 minuto |


## 5.2 Regras de Alerta dos Serviços da Aplicação

| Alerta | Condição de Disparo | Tempo de Persistência |
|---------|---------|---------|
| Serviço HTTP fora do ar (Receptor) | O serviço deixa de responder às requisições recebidas | 1 minuto |
| MongoDB indisponível | Não é possível acessar o banco de dados | 1 minuto |
| Fila de Processamento Travada | Novos dados deixam de ser processados | 5 minutos |
| API com falhas críticas (Backend) | A API passa a retornar erros de forma recorrente | 1 minuto |
| Site indisponível (Frontend) | O site não pode ser acessado pelos usuários | 1 minuto |

Esses alertas complementam o monitoramento da infraestrutura, permitindo identificar falhas diretamente nos serviços que compõem a aplicação. Enquanto os alertas de CPU, memória, swap, disco e disponibilidade avaliam a saúde das máquinas virtuais, os alertas desta seção verificam a disponibilidade e o funcionamento correto dos componentes da solução.

---

# 6. Conclusão

A estratégia de monitoramento adotada permite acompanhar continuamente os recursos computacionais das cinco máquinas virtuais do projeto, possibilitando a identificação antecipada de gargalos relacionados a processamento, memória e armazenamento.

Dessa forma, a equipe consegue agir de forma proativa, reduzindo riscos de indisponibilidade e garantindo maior confiabilidade para a solução.
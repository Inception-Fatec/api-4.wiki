# 📡 Monitoramento de Infraestrutura — Estação Meteorológica IoT (Tecsus)

**Grupo Inception | FATEC São José dos Campos — Desenvolvimento de Software Multiplataforma (4º Semestre)**

---

## 📌 1. Visão Geral

O processo de monitoramento de infraestrutura tem como objetivo garantir a **disponibilidade, performance e confiabilidade** do sistema ao longo de todo o ciclo de desenvolvimento e operação.

A estratégia adota uma abordagem de **observabilidade contínua e proativa**, utilizando ferramentas consolidadas no mercado de DevOps:

| Ferramenta | Função |
|---|---|
| **Prometheus** | Coleta e armazenamento de métricas de infraestrutura e da aplicação em tempo real |
| **Grafana** | Visualização de dashboards interativos com alertas visuais (vermelho = crítico) e automatizados |
| **Node Exporter / cAdvisor** | Exportadores de métricas do sistema operacional e containers Docker |
| **AWS CloudWatch** | Monitoramento de infraestrutura em nuvem com alarmes proativos baseados nos resultados dos testes de stress |
| **GitHub Actions** | Automação do pipeline de CI/CD com validação de builds e deploys |

Essa stack garante visibilidade completa sobre o comportamento do sistema em produção, permitindo identificar gargalos, prever falhas e agir proativamente antes que impactem os usuários finais.

---

## 🎯 2. Objetivos do Monitoramento

- Garantir a disponibilidade contínua da aplicação e dos serviços de coleta de dados meteorológicos
- Identificar gargalos de performance em tempo real (CPU, memória, rede e banco de dados)
- Monitorar o volume de dados recebidos pelas estações meteorológicas e o throughput da API
- Alertar a equipe automaticamente em caso de falhas, indisponibilidade ou degradação de serviço
- Prover histórico de métricas para análise de tendências e planejamento de capacidade
- **Detectar problemas antes que o cliente os perceba** — a diferença entre descobrir um incidente pelo cliente e descobrir antes dele é um dashboard com alarmes bem configurados
- Garantir, de forma contínua e mensurável, que a infraestrutura comporta a carga projetada para os próximos 10 anos, sinalizando com antecedência quando upgrades forem necessários

---

## 📊 3. Garantia de Capacidade e Plano de Escalonamento

### 3.1 Capacidade Projetada (Requisito de Negócio)

Todo o monitoramento foi dimensionado a partir das seguintes premissas, alinhadas com o cliente Tecsus:

| Parâmetro | Valor |
|---|---|
| Usuários iniciais (Ano 1) | 1.000 cadastrados — 100 simultâneos (10%) |
| Crescimento anual | 10% ao ano |
| Estações no Ano 1 | ~1.928 (razão 1,928 estações/usuário) |
| Estações no Ano 10 | ~5.000 |
| Intervalo de medição | 5 minutos por estação |
| Retenção de dados | Indefinida (dados não podem ser apagados) |
| Horizonte de planejamento | 10 anos |

Esses números são a **referência usada para calibrar todos os thresholds de alerta** do CloudWatch e do Grafana — ou seja, os limites não são arbitrários; derivam diretamente da capacidade que a aplicação precisa suportar.

### 3.2 Validação via Teste de Stress (K6)

Antes de definir qualquer threshold de alerta, a equipe executou um teste de stress real com K6 (**79.159 requisições em 58 minutos**, banco populado com **9,1 milhões de medições**):

| Fase do Teste | VUs | Representa |
|---|---|---|
| Carga Ano 1 | 100 | 1.000 usuários, 10% simultâneos — carga base |
| Pico / Stress | 200 | Dobro da carga atual — teste de limite |
| Carga Ano 5 | 162 | 1.611 usuários × 10% — projeção 5 anos |
| Carga Ano 10 | 259 | 2.594 usuários × 10% — projeção 10 anos |

**Resultado:** taxa de erro lógica permaneceu em **0,00%** em todos os cenários. Porém, a partir de ~150 VUs (equivalente ao Ano 3), a latência (P95) ultrapassou o limite de SLA de 2–3 segundos, chegando a picos de até 13,2 segundos no endpoint `/api/stations`.

- ✅ A aplicação **funciona corretamente até o Ano 10** em termos de erros (0% de falha)
- ⚠️ A partir do **Ano 3 (~150 VUs)**, a experiência do usuário degrada (respostas lentas) caso a infraestrutura atual (t3.small) não seja atualizada

### 3.3 Dashboards Grafana (Ambiente Local)

Os dashboards abaixo foram configurados com Node Exporter + Prometheus, rodando localmente via Docker Compose.

#### Gráfico 1 — Uso de CPU da Máquina

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Converte o tempo de CPU ocioso (idle) em percentual de uso real. Durante o teste de stress (K6), a CPU do frontend (t3.small) chegou a **43,8%** sob carga equivalente ao Ano 10 (259 VUs). O valor observado localmente (~13%) demonstra operação normal, com margem significativa antes de atingir o threshold de **50%** que dispararia o alarme do CloudWatch.

#### Gráfico 2 — Armazenamento em Disco Livre

```promql
(node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
```

Monitora o percentual de disco disponível. O ambiente local apresenta ~10% livre (219 GB total, 90% em uso) — **abaixo do threshold de 20%** definido nos alertas. Em produção, esse cenário acionaria o alarme `FreeStorageSpace (RDS) < 20%` do CloudWatch e o alerta "Disco crítico" no Grafana (destaque visual em vermelho).

> 💡 Esse é exatamente o tipo de situação que o monitoramento foi desenhado para capturar antes que afete a aplicação — o crescimento da tabela `measurements` no PostgreSQL (~193 GB no Ano 1, chegando a ~3,2 TB no Ano 10) segue a mesma lógica.

### 3.4 Sinais de Alerta e Significado (baseado no teste K6)

| Sinal Monitorado | Threshold | O que significa |
|---|---|---|
| CPU do frontend > 50% por 5 min | CloudWatch | Saturação iminente. No teste, 43,8% já correspondia à carga do Ano 10 (259 VUs) com latência acima do SLA |
| CPUCreditBalance < 50 | CloudWatch | Instância T3 prestes a throttlar CPU para 10–20% silenciosamente. No teste, caiu de 576 para 285 em 58 min |
| FreeStorageSpace (RDS) < 20% | CloudWatch | Tabela `measurements` se aproximando do limite (~3,2 TB em 10 anos) |
| P95 da API > 2–3s | Grafana / K6 mensal | Latência real se aproximando do limite de SLA (saturação a partir de ~150 VUs) |
| DatabaseConnections > 80/100 | CloudWatch | Pool de conexões do banco próximo do limite — necessidade de scale up |

### 3.5 Plano de Escalonamento — Resposta aos Alertas

Cada alerta está diretamente associado a uma ação de upgrade na AWS. Todos os upgrades são executados **sem downtime**.

| Ano (estimado) | Gatilho (Monitoramento) | Ação na AWS | De → Para |
|---|---|---|---|
| Ano 3–4 | CPU do RDS > 50% ou Storage > 800 GB | Upgrade do PostgreSQL | `db.t3.large` → `db.t3.xlarge` (+US$ 120/mês) |
| Ano 4 | P95 do frontend > 2s em carga normal / CPU > 50% sustentada | Adicionar 3ª instância de frontend | 2× `t3.medium` → 3× `t3.medium` (+US$ 37/mês) |
| Ano 5 | MongoDB > 200 GB ou latência de escrita > 200 ms | Upgrade do MongoDB | 3× `t3.medium` → 3× `t3.large` (+US$ 110/mês) |
| Ano 6–7 | Custo EMQX Serverless > US$ 234/mês | Migrar para EMQX Dedicated Flex | Serverless → Dedicated Flex (US$ 234/mês fixo) |
| Ano 8–9 | Storage PostgreSQL > 2 TB | Migrar para Aurora PostgreSQL | RDS `t3.xlarge` → Aurora Serverless v2 |
| Ano 10 | 5.000 estações ativas simultâneas | Load Balancer + Read Replicas | RDS Multi-AZ → + 2 Read Replicas |

---

## 🏗️ 4. Arquitetura da Stack de Monitoramento

### 4.1 Coleta de Métricas — Prometheus

O Prometheus realiza scraping periódico nos seguintes exportadores:

| Exportador | O que monitora | Porta padrão |
|---|---|---|
| Node Exporter | CPU, memória RAM, disco, rede do servidor | 9100 |
| cAdvisor | Uso de recursos por container Docker | 8080 |
| Prometheus (self) | Métricas internas do próprio Prometheus | 9090 |
| App custom metrics | Requisições da API, erros, latência (via `/metrics`) | — |

### 4.2 Visualização — Grafana

O Grafana foi escolhido por sua capacidade de destacar alertas críticos visualmente em tempo real. Estados de alerta são exibidos em **vermelho** no dashboard, permitindo identificação imediata sem depender de notificação externa.

**Dashboards disponíveis:**
- **Dashboard de Infraestrutura:** CPU, RAM, Disco e Rede do servidor de produção

**Como acessar:** após subir a stack via Docker Compose, acesse `http://localhost:3000` (usuário: `admin`, senha: definida na variável `GF_SECURITY_ADMIN_PASSWORD`).

**Queries PromQL implementadas e validadas:**

```promql
# Uso de CPU (%)
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Espaço disponível em disco (%)
(node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
```

### 4.3 Monitoramento de Nuvem — AWS CloudWatch

Thresholds calibrados com base nos resultados reais do teste K6 (79.159 requisições, 58 min):

| Métrica CloudWatch | Threshold | Justificativa |
|---|---|---|
| CPUUtilization | > 50% por 5 min | Frontend t3.small atingiu 43,8% no teste — 50% é margem de segurança |
| FreeStorageSpace (RDS) | < 20% | Tabela `measurements` acumula ~3,2 TB em 10 anos — alarme crítico |
| DatabaseConnections | > 80/100 | Scale up do pool de conexões necessário |
| CPUCreditBalance | < 50 | Instâncias T3 com crédito baixo throttlam CPU para 10–20% silenciosamente |
| StatusCheckFailed | Qualquer falha | Alarme crítico imediato — instância inacessível |

> ⚠️ **Sobre CPUCreditBalance:** quando os créditos se esgotam em instâncias T3, a CPU throttla silenciosamente para 10–20% **sem gerar erro visível na aplicação**. No teste de stress, o CPUCreditBalance do frontend caiu de 576 para 285 em 58 minutos — em produção contínua, esgotaria em aproximadamente 2 horas.

### 4.4 Sistema de Alertas

Alertas configurados no Grafana com notificações para o canal da equipe (e-mail).

| Alerta | Condição de Disparo | Severidade |
|---|---|---|
| Serviço indisponível | Container parado por mais de 1 minuto | 🔴 Crítico |
| CPU elevada | Uso de CPU > 50% por mais de 5 minutos | 🟠 Alto |
| Memória elevada | Uso de RAM > 50% por mais de 5 minutos | 🟠 Alto |
| Disco crítico | Espaço em disco < 20% disponível | 🟠 Alto |
| Latência da API | Tempo de resposta médio > 2 segundos | 🟡 Médio |
| Sem dados das estações | Nenhuma leitura recebida por > 30 minutos | 🟡 Médio |
| Falha no build CI/CD | Pipeline do GitHub Actions com status de falha | 🟠 Alto |

**Como configurar e ajustar alertas no Grafana:**
1. Acesse o painel desejado e clique em **Edit**
2. Vá até a aba **Alert**
3. Defina a condição (ex: `WHEN avg() OF query(A, 5m, now) IS ABOVE 50`)
4. Configure o canal de notificação em **Alerting → Notification channels**
5. Salve o painel — o alerta fica ativo imediatamente

---

## ⚙️ 5. Configuração da Stack

### 5.1 `docker-compose.monitoring.yml`

```yaml
version: '3.8'
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - '9090:9090'

  grafana:
    image: grafana/grafana:latest
    ports:
      - '3000:3000'
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - '9100:9100'

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - '8080:8080'
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

volumes:
  grafana_data:
```

### 5.2 `prometheus.yml`

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'backend-api'
    static_configs:
      - targets: ['backend:8000']  # ajustar porta conforme o projeto
```

**Para subir a stack:**
```bash
docker compose -f docker-compose.monitoring.yml up -d
```

---

## 🚨 6. Procedimento de Resposta a Incidentes

### Fluxo geral

1. **Alerta dispara** no Grafana (visual em vermelho) ou CloudWatch (e-mail/SNS)
2. **Membro on-call** verifica o dashboard para contexto do alerta
3. **Diagnóstico:** identificar se é pico pontual ou degradação sustentada
4. **Ação imediata:** seguir a tabela de resposta abaixo
5. **Registro:** documentar causa, ação tomada e tempo de resolução (MTTR)

### Tabela de resposta por tipo de incidente

| Incidente | Ação Imediata | Ação de Médio Prazo |
|---|---|---|
| Container parado | `docker compose restart <serviço>` | Investigar logs (`docker logs`) |
| CPU > 50% sustentada | Verificar CPUCreditBalance no CloudWatch | Avaliar upgrade de instância (seção 3.5) |
| Disco < 20% | Limpar logs antigos; verificar tabela `measurements` | Acionar storage auto-scaling do RDS |
| Latência P95 > 2s | Verificar VUs ativos e conexões abertas | Adicionar instância de frontend (Ano 4) |
| Falha no CI/CD | Verificar logs do GitHub Actions | Corrigir build antes de novo merge |
| Sem dados das estações | Verificar broker MQTT e subscriber | Reiniciar serviço `tecsus-mqtt-subscriber` |

**SLA de disponibilidade:** downtime zero via infraestrutura Multi-AZ (RDS) e ReplicaSet (MongoDB), com failover automático em menos de **30 segundos**.

**Canal de alertas:** e-mail (a confirmar integração com Telegram pela equipe).

---

## 📈 7. Resultados dos Testes de Stress

### 7.1 Resumo dos Testes HTTP (K6 v0.57.0)

79.159 requisições em 58 minutos | Banco: 9,1 milhões de medições | Taxa de erro: **0,00%**

| Endpoint | P95 medido | Limite SLA | Status |
|---|---|---|---|
| POST /api/login | 12.707 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |
| GET /api/dashboard/stats | 11.275 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |
| GET /api/dashboard/parameters | 10.713 ms | 3.000 ms | ⚠️ Saturado acima de 150 VUs |
| GET /api/stations | 13.239 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |
| POST /api/metrics (IoT) | 9.876 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |

> A infra recomendada para produção (2× t3.medium + ALB) suporta até ~400 VUs.

### 7.2 Métricas CloudWatch Durante os Testes

| Instância | CPU pico | CPUCreditBalance | Observação |
|---|---|---|---|
| tecsus-frontend (t3.small) | 43,8% | 285 (↓ de 576) | ⚠️ Gargalo identificado |
| tecsus-mqtt-subscriber (t3.micro) | 42,0% | Estável | ✅ |
| tecsus-db-postgres (t3.micro) | ~18% | Estável | ✅ Banco não é o gargalo |
| tecsus-db-mongo (t3.micro) | ~3,4% | Estável | ✅ |
| tecsus-data-processor (t3.micro) | ~0,3% | Estável | ✅ |

### 7.3 Teste de Pipeline MQTT — 100 Estações Simultâneas

| Métrica | Valor | Status |
|---|---|---|
| Mensagens publicadas | 500 (100 estações × 5 ciclos) | ✅ |
| Taxa de sucesso | 100% | ✅ |
| Latência média broker | 0,2 ms | ✅ |
| Latência máxima | 1,0 ms | ✅ |
| CPUCreditBalance durante teste | 576 (sem consumo) | ✅ |

> O pipeline IoT é robusto e **não representa gargalo**. O gargalo identificado é exclusivamente o frontend sob carga de usuários simultâneos.

---

## 🔧 8. Frequência de Coleta e Retenção

| Parâmetro | Configuração |
|---|---|
| Intervalo de scraping (Prometheus) | A cada 15 segundos |
| Retenção de métricas (Prometheus) | 15 dias (configurável) |
| Frequência de avaliação de alertas | A cada 1 minuto |
| Atualização dos dashboards (Grafana) | Automática a cada 30 segundos |
| Análise de tendências | Semanal, via dashboards históricos |
| Granularidade CloudWatch | 5 minutos (padrão) / 1 minuto (detalhado) |

---

## 📋 9. Indicadores de Monitoramento (KPIs)

- **Uptime da aplicação:** percentual de disponibilidade mensal
- **Tempo médio de resposta da API:** P50, P90 e P99
- **Taxa de erros HTTP 4xx e 5xx** por hora
- **Uso médio e pico de CPU e memória** por serviço
- **CPUCreditBalance** das instâncias T3 — monitorado continuamente para evitar throttling silencioso
- **Volume de dados meteorológicos** processados por hora e por estação
- **Tamanho acumulado da tabela `measurements`** — query mensal:
  ```sql
  SELECT pg_size_pretty(pg_total_relation_size('measurements'));
  ```
- **MTTR** (tempo médio de resolução de incidentes)
- **Número de alertas disparados por semana** e percentual resolvidos em menos de 1 hora

---

## 🛠️ 10. Ferramentas Utilizadas

| Ferramenta | Função | Versão |
|---|---|---|
| Prometheus | Coleta e armazenamento de métricas (time-series) | v2.x |
| Grafana | Visualização de dashboards e gestão de alertas visuais | v10.x |
| Node Exporter | Exportador de métricas do sistema operacional (host) | v1.x |
| cAdvisor | Exportador de métricas de containers Docker | v0.49+ |
| AWS CloudWatch | Monitoramento de infraestrutura AWS com alarmes proativos | — |
| Docker Compose | Orquestração dos serviços de monitoramento | v2.x |
| GitHub Actions | Automação de CI/CD e notificação de status de build | — |
| K6 | Execução de testes de stress e validação de thresholds | v0.57.0 |

---



_Documento elaborado pelo Grupo Inception_ 
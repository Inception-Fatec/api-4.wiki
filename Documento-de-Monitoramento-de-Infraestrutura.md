# 📡 Monitoramento de Infraestrutura — Estação Meteorológica IoT (Tecsus)

**Grupo Inception | FATEC São José dos Campos — Desenvolvimento de Software Multiplataforma (4º Semestre)**

---

## 📌 1. Visão Geral

O processo de monitoramento de infraestrutura tem como objetivo garantir a **disponibilidade, performance e confiabilidade** do sistema em produção. A estratégia combina duas camadas complementares, instaladas e validadas contra a infraestrutura AWS real do projeto:

| Ferramenta | Função |
|---|---|
| **Node Exporter** | Instalado diretamente nas 5 instâncias EC2, coleta CPU, memória, disco e rede de cada servidor via IPs privados da VPC |
| **prom-client** | Instrumentação direta no código Next.js — expõe métricas nativas do processo Node.js (CPU, memória, heap, event loop) via `/api/monitoring` |
| **Prometheus** | Roda no bastion (10.0.4.175), coleta métricas de todas as instâncias EC2 e da aplicação em tempo real |
| **Grafana** | Visualização de dashboards interativos com alertas visuais (vermelho = crítico), também no bastion |
| **AWS CloudWatch** | Monitoramento gerenciado da infraestrutura AWS com alarmes operacionais |
| **GitHub Actions** | Automação do pipeline de CI/CD com validação de builds e deploys |

>  Essa combinação garante visibilidade em dois níveis: o **servidor como um todo** (Node Exporter) e o **processo da aplicação em si** (prom-client) — o que permite distinguir, por exemplo, se um alto uso de CPU é causado pela aplicação ou por outro processo no host.

---

## 🎯 2. Objetivos do Monitoramento

- Garantir a disponibilidade contínua da aplicação e dos serviços de coleta de dados meteorológicos
- Identificar gargalos de performance em tempo real em cada componente da infraestrutura
- Monitorar o processo da aplicação Next.js diretamente (CPU, memória, event loop) via prom-client
- Alertar a equipe automaticamente antes que problemas impactem os usuários finais
- **Detectar problemas antes que o cliente os perceba** — a diferença entre descobrir um incidente pelo cliente e descobrir antes dele é um dashboard com alarmes bem configurados
- Validar continuamente que a infraestrutura comporta a carga projetada para os próximos 10 anos

---

## 📊 3. Garantia de Capacidade e Plano de Escalonamento

### 3.1 Capacidade Projetada (Requisito de Negócio)

Todo o monitoramento foi calibrado a partir das seguintes premissas, alinhadas com o cliente Tecsus:

| Parâmetro | Ano 1 | Ano 10 |
|---|---|---|
| Usuários cadastrados | 1.000 | 2.358 |
| Usuários simultâneos (10%) | 100 | 236 |
| Estações meteorológicas | ~1.928 | 5.000 |
| Leituras por dia | ~11,1 milhões | ~28,8 milhões |
| Volume acumulado (banco) | ~193 GB | ~3,2 TB |
| Intervalo de medição | 5 min/estação | 5 min/estação |

Esses números são a **referência usada para calibrar todos os thresholds de alerta** — os limites não são arbitrários; derivam diretamente da capacidade que a aplicação precisa suportar.

### 3.2 Teste de Stress (K6) — Referência de Carga Projetada


**79.159 requisições em 58 minutos** | Banco: 9,1 milhões de medições | Taxa de erro: **0,00%**

| Fase | VUs | Representa |
|---|---|---|
| Carga Ano 1 | 100 | 1.000 usuários, 10% simultâneos — carga base |
| Pico / Stress | 200 | Dobro da carga atual — teste de limite |
| Carga Ano 5 | 162 | 1.611 usuários × 10% — projeção 5 anos |
| Carga Ano 10 | 259 | 2.594 usuários × 10% — projeção 10 anos |

**Resultado:** a partir de ~150 VUs (Ano 3), a latência (P95) ultrapassou 10s no frontend. CPU do frontend: **53,8%**. CPU do banco: **~18%** — confirma que o banco não é o gargalo.

### 3.3 Dashboards Grafana — Monitoramento Real da Infraestrutura AWS

Os quatro dashboards abaixo foram configurados e validados com a aplicação rodando na infraestrutura AWS real, com os 5 Node Exporters ativos e o prom-client coletando métricas de `skyemperor.space`.

**Acesso:** `http://44.221.251.210:3002` (usuário: `admin`)

#### Gráfico 1 — CPU por Instância EC2 (%)

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Mostra o uso percentual de CPU das 5 instâncias EC2 identificadas pelos IPs privados reais da VPC. Em operação normal (~20%), há margem confortável antes do threshold de alerta (50%). No teste de stress, o frontend chegou a 53,8% sob carga do Ano 10 (259 VUs).

#### Gráfico 2 — Memória Disponível por Instância EC2 (%)

```promql
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

Percentual de RAM disponível em cada instância. As t3.micro têm 1GB de RAM — pouca folga. Se um serviço começar a consumir memória excessiva, esse gráfico sinaliza antes do OOM killer encerrar o processo.

#### Gráfico 3 — CPU da Aplicação Next.js em Produção (%)

```promql
rate(inception_api_process_cpu_seconds_total{job="backend-api"}[1m]) * 100
```

Mede especificamente o processo Node.js em `skyemperor.space` — não a instância como um todo. Em operação normal: 0,6–1,1%. Permite identificar se CPU alta na instância é causada pela aplicação ou por outro processo.

#### Gráfico 4 — Memória Residente da Aplicação em Produção (MB)

```promql
inception_api_process_resident_memory_bytes{job="backend-api"} / 1024 / 1024
```

Memória física (RSS) usada pelo processo Node.js. Valor atual: ~102–104 MB (saudável para Next.js com SSR). Crescimento contínuo sem estabilização por mais de 30 minutos seria o primeiro sinal de vazamento de memória.

### 3.4 Sinais de Alerta e Significado

| Sinal Monitorado | Threshold | O que significa |
|---|---|---|
| CPU das instâncias EC2 > 50% por 5 min | Grafana / CloudWatch | Saturação iminente. No teste, 53,8% no frontend já correspondia à carga do Ano 10 com latência fora do SLA |
| Memória disponível < 25% | Grafana / CloudWatch | Instâncias t3.micro com 1GB de RAM têm margem pequena — < 250MB livres indica risco real |
| CPU da aplicação > 50% | Grafana (prom-client) | Processo Node.js consumindo quase toda a CPU — sobrecarga de requisições |
| Memória RSS crescendo sem parar | Grafana (prom-client) | Possível vazamento de memória |
| Node Exporter DOWN | Prometheus | Instância possivelmente inacessível — alarme crítico |
| backend-api DOWN | Prometheus | Endpoint `/api/monitoring` não responde — aplicação pode estar fora do ar |

### 3.5 Plano de Escalonamento — Resposta aos Alertas

| Quando | Gatilho (Monitoramento) | Ação |
|---|---|---|
| Imediato | CPU > 50% ou memória < 25% sustentados | Verificar logs; se for carga, adicionar instância de frontend |
| Ano 3–4 | CPU do postgres > 50% ou storage > 800 GB | Upgrade do tipo de instância do PostgreSQL |
| Ano 4 | P95 do frontend > 2s em carga normal | Adicionar segunda instância de frontend com Load Balancer |
| Ano 5 | MongoDB > 200 GB ou latência de escrita > 200 ms | Upgrade das instâncias MongoDB |
| Ano 8–9 | Storage PostgreSQL > 2 TB | Migrar para Aurora PostgreSQL |
| Ano 10 | 5.000 estações ativas simultâneas | Adicionar Read Replicas para separar tráfego de leitura/escrita |

---

## 🏗️ 4. Arquitetura da Stack de Monitoramento

### 4.1 Instâncias Monitoradas

| Instância | IP Privado | Tipo | Função | Node Exporter |
|---|---|---|---|---|
| tecsus-frontend | 10.0.4.235 | t3.small | Next.js + prom-client | ✅ UP |
| tecsus-postgres | 10.0.134.18 | t3.micro | PostgreSQL | ✅ UP |
| tecsus-mongo | 10.0.129.70 | t3.micro | MongoDB (staging MQTT) | ✅ UP |
| tecsus-subscriber | 10.0.138.182 | t3.micro | MQTT Subscriber | ✅ UP |
| tecsus-processor | 10.0.129.76 | t3.micro | Data Processor | ✅ UP |

O Prometheus e o Grafana rodam no **bastion** (10.0.4.175) via Docker Compose, dentro da VPC, com acesso direto aos IPs privados via Security Groups (porta 9100 liberada para `10.0.0.0/16`).

### 4.2 `docker-compose.yml` (bastion — `~/monitoring/`)

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3002:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    depends_on:
      - prometheus
```

**Para subir:**
```bash
cd ~/monitoring
sudo docker-compose up -d
```

### 4.3 `prometheus.yml` (bastion — `~/monitoring/prometheus/`)

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "node-exporters-aws"
    static_configs:
      - targets:
          - "10.0.134.18:9100"   # tecsus-postgres
          - "10.0.129.70:9100"   # tecsus-mongo
          - "10.0.138.182:9100"  # tecsus-subscriber
          - "10.0.129.76:9100"   # tecsus-processor
          - "10.0.4.235:9100"    # tecsus-frontend

  - job_name: "backend-api"
    metrics_path: "/api/monitoring"
    static_configs:
      - targets: ["skyemperor.space"]
```

### 4.4 Instalação do Node Exporter nas instâncias privadas

Executado via SSH a partir do bastion, usando loop para todas as instâncias:

```bash
# Copiar a chave para o bastion primeiro
scp -i ~/Downloads/labsuser.pem ~/Downloads/labsuser.pem ubuntu@44.221.251.210:~/labsuser.pem

# No bastion — instalar Node Exporter em todas as instâncias privadas
for ip in 10.0.4.235 10.0.134.18 10.0.129.70 10.0.138.182 10.0.129.76; do
  echo "Instalando em $ip..."
  ssh -i ~/labsuser.pem ubuntu@$ip "
    wget -q https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz &&
    tar xzf node_exporter-1.8.2.linux-amd64.tar.gz &&
    nohup ./node_exporter-1.8.2.linux-amd64/node_exporter > /tmp/node_exporter.log 2>&1 &
    echo 'OK'
  "
done
```

> ⚠️ O Node Exporter iniciado com `nohup` não persiste após reboot da instância. Para produção, configurar como serviço systemd.

### 4.5 Endpoint de métricas da aplicação (`/api/monitoring`)

```typescript
import { register, collectDefaultMetrics } from "prom-client";
import { NextResponse } from "next/server";

collectDefaultMetrics({ prefix: "inception_api_" });

export async function GET() {
  try {
    const metrics = await register.metrics();
    return new NextResponse(metrics, {
      headers: { "Content-Type": register.contentType },
    });
  } catch {
    return new NextResponse("Erro ao coletar métricas", { status: 500 });
  }
}
```

**Verificar se está funcionando:**
```bash
curl https://skyemperor.space/api/monitoring | head -10
```

### 4.6 Sistema de Alertas

| Alerta | Condição | Severidade |
|---|---|---|
| Instância inacessível | Node Exporter DOWN no Prometheus | 🔴 Crítico |
| Aplicação fora do ar | backend-api DOWN no Prometheus | 🔴 Crítico |
| CPU elevada (instância) | CPU EC2 > 50% por mais de 5 min | 🟠 Alto |
| Memória crítica | Memória disponível < 25% | 🟠 Alto |
| CPU da aplicação elevada | CPU do processo > 50% | 🟠 Alto |
| Sem dados das estações | Nenhuma leitura MQTT por > 30 min | 🟡 Médio |
| Falha no CI/CD | Pipeline GitHub Actions com falha | 🟠 Alto |

---

## 🚨 5. Procedimento de Resposta a Incidentes

### Fluxo geral

1. **Alerta dispara** no Grafana (visual em vermelho) ou CloudWatch
2. **Membro on-call** verifica o dashboard para contexto do alerta
3. **Diagnóstico:** identificar se é pico pontual ou degradação sustentada
4. **Ação imediata:** seguir a tabela abaixo
5. **Registro:** documentar causa, ação tomada e tempo de resolução (MTTR)

### Tabela de resposta por tipo de incidente

| Incidente | Ação Imediata | Ação de Médio Prazo |
|---|---|---|
| Node Exporter DOWN | SSH no bastion e verificar conectividade com a instância | Reiniciar Node Exporter na instância afetada |
| backend-api DOWN | Verificar se aplicação está respondendo em `skyemperor.space` | Investigar logs do processo Next.js |
| CPU > 50% sustentada | Verificar qual instância e qual processo | Avaliar upgrade de instância (seção 3.5) |
| Memória < 25% disponível | Identificar processo consumindo memória | Se for a aplicação, verificar vazamento (gráfico 4) |
| RSS da aplicação crescendo | Verificar gráfico 4 por mais de 30 min | Reiniciar o processo Next.js; investigar causa |
| Sem dados das estações | Verificar broker MQTT e subscriber | Reiniciar `tecsus-subscriber` |
| Falha no CI/CD | Verificar logs do GitHub Actions | Corrigir build antes de novo merge |

---

## 📈 6. Resultados dos Testes de Stress

### 6.1 Resumo dos Testes HTTP (K6 v0.57.0)


| Endpoint | P95 medido | Limite SLA | Status |
|---|---|---|---|
| POST /api/login | 12.707 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |
| GET /api/dashboard/stats | 11.275 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |
| GET /api/dashboard/parameters | 10.713 ms | 3.000 ms | ⚠️ Saturado acima de 150 VUs |
| GET /api/stations | 13.239 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |
| POST /api/metrics (IoT) | 9.876 ms | 2.000 ms | ⚠️ Saturado acima de 150 VUs |

### 6.2 Métricas CloudWatch — Teste de Stress

| Instância | CPU pico | Observação |
|---|---|---|
| tecsus-frontend (t3.small) | 53,8% | ⚠️ Gargalo — CPU elevada sob carga do Ano 10 |
| tecsus-mqtt-subscriber (t3.micro) | 42,0% | ✅ Estável |
| tecsus-db-postgres (t3.micro) | ~18% | ✅ Banco não é o gargalo |
| tecsus-db-mongo (t3.micro) | ~3,4% | ✅ Estável |
| tecsus-data-processor (t3.micro) | ~0,3% | ✅ Estável |

### 6.3 Teste de Pipeline MQTT — 100 Estações Simultâneas

| Métrica | Valor | Status |
|---|---|---|
| Mensagens publicadas | 500 (100 estações × 5 ciclos) | ✅ |
| Taxa de sucesso | 100% | ✅ |
| Latência média broker | 0,2 ms | ✅ |
| Latência máxima | 1,0 ms | ✅ |

> O pipeline IoT é robusto e **não representa gargalo**. O gargalo identificado é exclusivamente o frontend sob carga de usuários simultâneos.

---

## 🔧 7. Frequência de Coleta e Retenção

| Parâmetro | Configuração |
|---|---|
| Intervalo de scraping (Prometheus) | A cada 15 segundos |
| Retenção de métricas (Prometheus) | 15 dias (configurável) |
| Atualização dos dashboards (Grafana) | Automática a cada 5 segundos |
| Granularidade CloudWatch | 5 minutos (padrão) |

---

## 📋 8. Indicadores de Monitoramento (KPIs)

- **Status UP/DOWN de cada instância EC2** — via Prometheus targets
- **CPU e memória por instância** — via Node Exporter
- **CPU do processo Node.js** — via prom-client (`inception_api_process_cpu_seconds_total`)
- **Memória RSS da aplicação** — indicador de vazamento de memória
- **Event loop lag** — indicador de responsividade da aplicação
- **GC (Garbage Collection)** — frequência e duração por tipo (minor/major/incremental)
- **Taxa de erros HTTP 4xx e 5xx** por hora
- **Tamanho acumulado da tabela `measurements`:**
  ```sql
  SELECT pg_size_pretty(pg_total_relation_size('measurements'));
  ```
- **MTTR** — tempo médio de resolução de incidentes

---

## 🛠️ 9. Ferramentas Utilizadas

| Ferramenta | Função | Versão |
|---|---|---|
| Prometheus | Coleta e armazenamento de métricas (time-series) | v2.x |
| Grafana | Visualização de dashboards e alertas visuais | v10.x |
| Node Exporter | Métricas de SO das instâncias EC2 (CPU, RAM, disco, rede) | v1.8.2 |
| prom-client | Instrumentação do processo Node.js da aplicação | v15.x |
| AWS CloudWatch | Monitoramento gerenciado da infraestrutura AWS | — |
| Docker Compose | Orquestração da stack no bastion | v2.x |
| GitHub Actions | Automação de CI/CD | — |
| K6 | Teste de stress (referência de carga projetada) | v0.57.0 |

---

_Documento elaborado pelo Grupo Inception_
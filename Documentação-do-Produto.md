# ☁️ Sky Emperor - Sistema de Coleta de Dados de Estações Meteorológicas
 
## 📌 1. Visão Geral do Produto
 
O **Sky Emperor** é um sistema completo de coleta, tratamento e exibição de dados meteorológicos provenientes de estações físicas equipadas com sensores de vento, chuva, temperatura, umidade, pressão atmosférica, entre outros. Desenvolvido em parceria com a **Tecsus — Tecnologia em Utilities**, o projeto tem como objetivo fornecer monitoramento ambiental em tempo real voltado ao **agronegócio de precisão**, permitindo análises históricas por meio de dashboards, criação de alertas customizados e suporte a decisões críticas de manejo como irrigação, aplicação de defensivos e colheita.
 
> **Stack principal:** Next.js 15 · NextAuth v5 · Supabase (PostgreSQL) · TypeScript
> **Comunicação IoT:** MQTT via EMQX
 
---
 
## 🏗️ 2. Arquitetura do Sistema
 
O sistema adota o padrão **Edge-to-Cloud** com pipeline de dados segregada em quatro camadas funcionais. A separação em instâncias AWS independentes garante que uma falha de processamento não afete a ingestão de dados brutos, eliminando risco de perda de telemetria.
 
**Fluxo macro:**
 
```
![Arquitetura do Sistema](https://drive.google.com/file/d/155KprmuFkn6LtoPFLTNg8au404vPihDj/view?usp=sharing)
```
 
O Frontend (Instância C) consome dados históricos via HTTP REST e recebe atualizações em tempo real via WebSocket assim que a Instância B finaliza o processamento de cada novo lote.
 
### Camadas Detalhadas
 
| Camada | Componente | Responsabilidade | Tecnologia |
|--------|------------|-----------------|------------|
| **Edge** | Datalogger ESP32 | Coleta de sensores; serialização do payload; transmissão via MQTT | C/C++ (Arduino); MQTT |
| **Broker** | EMQX | Recepção assíncrona de mensagens MQTT; forward para Instância A | EMQX (MQTT v3.1.1/v5) |
| **Ingestão** | Instância A — AWS | Subscriber MQTT primário; persistência imediata no MongoDB (Data Lake) | Node.js; MongoDB |
| **ETL** | Instância B — AWS | Leitura do MongoDB; calibração (`y = mx + b`); persistência no PostgreSQL; motor de alertas | Node.js; Supabase |
| **App** | Instância C — AWS | Next.js 15 (API Routes + Frontend); autenticação NextAuth v5; interface com o cliente | Next.js 15; TypeScript; Supabase |
 
---
 
## ✅ 3. Requisitos
 
### Requisitos Funcionais
 
Os Requisitos Funcionais descrevem **o que** o sistema deve fazer.
 
#### RF-01: Gerenciamento do Sistema (CRUD)
- **RF-01.1:** CRUD de **estações meteorológicas** com parâmetros dinâmicos e agrupamentos — campos: `name`, `id_datalogger`, `lat/lng`, `status`.
- **RF-01.2:** CRUD de **parameter_types** com `factor`/`offset` de calibração. Operação exclusiva do perfil ADMIN.
- **RF-01.3:** CRUD de **regras de alerta** com operadores (`>`, `<`, `>=`, `<=`, `=`) e níveis de severidade (`CRITICAL`, `MODERATE`, `MINOR`).
- **RF-01.4:** CRUD de **contas de usuário** com três roles hierárquicos: ADMIN, OPERATOR e USER.
#### RF-02: Coleta e Processamento de Dados
- **RF-02.1:** API de **recepção** de pacotes MQTT enviados pelas estações via EMQX Broker.
- **RF-02.2:** Pipeline ETL de **calibração** com função linear `y = (bruto × factor_value) + offset_value` antes da persistência relacional.
- **RF-02.3:** **Armazenamento** em dois bancos: MongoDB (Data Lake — dados brutos, zero perda) e PostgreSQL/Supabase (dados tratados).
- **RF-02.4:** **Datalogger** implementado em hardware ESP32 para coletar, serializar e transmitir dados dos sensores via MQTT.
#### RF-03: Visualização e Análise
- **RF-03.1:** Portal com **dashboards interativos**: StatCards, StationsTable, ParametersGrid (mini-gráficos), RecentAlertsList e filtros por grupo.
- **RF-03.2:** Filtros de dados por estação e período de tempo.
- **RF-03.3:** Geração de **relatórios** consolidados: histórico, comparativo e anomalias.
- **RF-03.4:** Aplicação de **estatísticas básicas** (média, mediana, desvio padrão) nas análises.
#### RF-04: Alertas e Notificações
- **RF-04.1:** **Motor de alertas** automático: ao final de cada ETL, compara os valores medidos com os limiares definidos em `alerts` e grava `alert_logs` (Snapshot Pattern).
- **RF-04.2:** **NotificationsDropdown** no header da aplicação para exibir alertas não vistos (`seen=false`) ao usuário corrente.
#### RF-05: Hardware
- **RF-05.1:** Estação meteorológica física funcional com ESP32 e sensores para os parâmetros listados abaixo.
### Parâmetros Monitorados
 
| Grandeza Física | Parâmetro | Unidade | Sensor Típico |
|----------------|-----------|---------|---------------|
| Termometria | Temperatura | °C | DHT22 / BME280 |
| Higrometria | Umidade relativa | % RH | DHT22 / BME280 |
| Barometria | Pressão atmosférica | hPa | BMP280 / BME280 |
| Anemometria | Velocidade do vento | km/h | Anemômetro / pulso digital |
| Anemometria | Direção do vento | ° | Biruta / encoder ADC |
| Pluviometria | Índice pluviométrico | mm | Pluviômetro basculante |
 
### Requisitos Não Funcionais
 
| ID | Categoria | Descrição | Status |
|----|-----------|-----------|--------|
| **RNF-01** | UX / Usabilidade | Dashboards responsivos e intuitivos; componentes construídos, validação com usuários pendente |
| **RNF-02** | Documentação de API | Todas as rotas documentadas com método, parâmetros e exemplos; Swagger não implementado |
| **RNF-03** | Integração Contínua | `ci.yml` (ESLint + Prettier) + `unitTest.yml` (Jest via pnpm); disparo automático em push/PR para `main` e `dev` |
| **RNF-04** | Deploy Automatizado | Deploy automático na AWS pós-merge em `main`; pipeline a configurar |
 
---
 
## 👤 4. Como o Usuário Utiliza o Sistema
 
### ADMIN (Administrador)
Acesso irrestrito. Pode realizar CRUD completo em todas as entidades, incluindo hard-delete de estações, gerenciar `parameter_types` e criar/remover usuários de qualquer role.
 
### OPERATOR (Operador)
Acesso operacional. Cria e edita estações (sem hard-delete), gerencia alertas e cria usuários OPERATOR e USER. Não acessa a gestão de ADMINs.
 
### USER (Visualizador)
Acesso somente-leitura. Visualiza estações, dashboards, alertas e seus próprios logs de notificação. Não pode criar, editar ou excluir nenhum dado.
 
O acesso é feito pelo portal web com autenticação JWT via NextAuth v5.
 
---
 
## 🧠 5. Contexto de Negócio
 
O projeto atende a **Tecsus** que comercializa previsões climáticas ultra-localizadas. Os dados coletados subsidiam decisões críticas de manejo. A arquitetura é dimensionada para:
 
- Crescimento escalável da infraestrutura de sensores sem refatoração de schema
- Alta disponibilidade e resiliência na pipeline de coleta e transmissão
- Manutenibilidade contínua com evoluções incrementais por sprint
---
 
## 🗄️ 6. Modelo de Dados (Resumo)
 
O banco PostgreSQL (Supabase) é composto por **11 tabelas**. O design central é o **Dynamic Data Model**: `parameter_types` atua como catálogo de tipos de sensor, enquanto `parameters` cria instâncias desse tipo em uma estação específica, permitindo conjuntos heterogêneos de sensores sem alteração de schema.

![Modelo de Dados](https://github.com/Inception-Fatec/docs/blob/b2c5dccaf480ec84db842cabe6e92cd1176f017a/images/banco-de-dados.jpeg)
 
**Ordem de criação (respeitar FKs):**
 
| Ordem | Tabela | Dependência |
|-------|--------|-------------|
| 1 | `users` | — |
| 2 | `stations` | — |
| 3 | `groupings` | — |
| 4 | `station_groupings` | → `stations`, `groupings` |
| 5 | `parameter_types` | — |
| 6 | `parameters` | → `stations`, `parameter_types` |
| 7 | `measurements` | → `parameters` |
| 8 | `alerts` | — |
| 9 | `alert_parameters` | → `parameters`, `alerts` |
| 10 | `alert_logs` | → `stations`, `parameters` |
| 11 | `user_alerts` | → `users`, `alert_logs` |
  
---
 
## 🔐 7. Controle de Acesso (RBAC)
 
O sistema implementa **Role-Based Access Control** com três perfis. O `role` é armazenado em `users.role` e propagado como claim no JWT. O middleware `proxy.ts` mapeia cada role para rotas permitidas.
 
| Role | Rota Base | Escopo |
|------|-----------|--------|
| `ADMIN` | `/admin` | Acesso irrestrito, hard-delete, gerencia `parameter_types` e ADMINs |
| `OPERATOR` | `/operacoes` | CRUD operacional sem hard-delete e sem acesso à gestão de ADMINs |
| `USER` | `/dashboard` | Somente leitura |
 
**Regras de integridade:** soft-delete vs hard-delete; bloqueio por `status=false` mesmo com JWT válido; `first_access` força troca de senha no primeiro login.
 
---
 
## 🌐 8. API REST — Convenções
 
- **Framework:** Next.js 15 App Router — cada recurso em `app/api/<recurso>/route.ts`
- **Autenticação:** JWT via NextAuth v5 no cookie de sessão
- **Banco:** Supabase Client com `NEXT_PUBLIC_SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY`
- **Paginação:** `?page=N&limit=N` nos endpoints de listagem
- **Formato de data:** ISO 8601 (UTC)
- **Resposta de erro padrão:** `{ "error": string, "details"?: object }`
### Principais Endpoints
 
| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| POST | `/api/auth/[...nextauth]` | Público | Login com email/senha; retorna JWT |
| GET | `/api/stations` | Todos | Lista estações; `?id=X` retorna detalhes com parâmetros |
| POST | `/api/stations` | ADMIN, OPERATOR | Cria estação com parâmetros e grupos |
| DELETE | `/api/stations/[id]` | ADMIN | Hard-delete em transação |
| GET | `/api/parameters` | Todos | Lista `parameter_types` |
| POST | `/api/parameters` | ADMIN | Cria tipo com `factor`/`offset` |
| GET | `/api/alerts` | Todos | Lista regras de alerta |
| POST | `/api/alerts` | ADMIN, OPERATOR | Cria regra com operador e limiar |
| GET | `/api/alert-logs` | ADMIN, OPERATOR (todos) / USER (próprios) | Lista logs de alertas disparados |
| PATCH | `/api/alert-logs/[id]` | Autenticado | Marca notificação como vista (`seen=true`) |
 
---
 
## 💻 9. Ambiente de Desenvolvimento
 
### Pré-requisitos
 
| Ferramenta | Versão mínima |
|------------|--------------|
| Node.js | 18.x LTS |
| pnpm | 8.x |
| Git | 2.x |
| Conta Supabase | — |
  
### Estrutura Principal de Diretórios
 
```
app/
  api/<recurso>/route.ts    # API Routes por recurso
  dashboard/                # Páginas do dashboard
components/
  dashboard/                # StatCards, StationsTable, ParametersGrid, RecentAlertsList
  header/NotificationsDropdown.tsx
context/DashboardContext.tsx
services/dashboard.ts
types/                      # station.ts · parameter.ts · alert.ts · measurement.ts
auth.ts                     # NextAuth v5: Credentials provider
proxy.ts                    # Middleware: JWT + RBAC
__tests__/api/              # Testes Jest
.github/workflows/
  ci.yml                    # ESLint + Prettier
  unitTest.yml              # pnpm test (Jest)
```
 
---
 
## 🔄 10. Pipeline CI/CD
 
| Pipeline | Arquivo | Trigger | Jobs |
|----------|---------|---------|------|
| Qualidade de Código | `ci.yml` | push/PR → `main`, `dev` | ESLint · Prettier |
| Testes Unitários | `unitTest.yml` | push/PR → `main`, `dev` | pnpm test (Jest) |
| Deploy Produção | *(a configurar)* | merge → `main` | Deploy AWS Instância C |
 
> PR bloqueado se `ci.yml` ou `unitTest.yml` falhar. Deploy automático apenas após CI verde + aprovação de revisão.
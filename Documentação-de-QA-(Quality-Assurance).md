<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 QA (Quality Assurance) — Processo e Indicadores de Qualidade</h1>
<h2>📌 1. Visão Geral</h2>
<p>O processo de <strong>Quality Assurance (QA)</strong> do projeto de Monitoramento Meteorológico, desenvolvido para a <strong>Tecsus</strong>, tem como objetivo garantir a qualidade do software ao longo de todo o ciclo de desenvolvimento. O QA atua em conjunto com as práticas de DevOps adotadas pela equipe, verificando continuamente a estabilidade do código, a confiabilidade do pipeline CI/CD e o correto funcionamento das funcionalidades do sistema.</p>
<p>O QA não mede apenas o produto final — ele monitora o <strong>processo</strong> como um todo: desde o preenchimento das tasks no backlog pelo PO até a revisão final na Sprint Review, garantindo rastreabilidade das métricas em cada etapa.</p>
<hr>
<h2>🎯 2. Objetivos do QA</h2>
<ul>
<li>Garantir que as funcionalidades atendam aos requisitos definidos no backlog;</li>
<li>Identificar defeitos o mais cedo possível durante o desenvolvimento;</li>
<li>Assegurar a qualidade do código por meio de testes automatizados e revisões;</li>
<li>Reduzir falhas em produção através da validação contínua do sistema;</li>
<li>Promover melhoria contínua da qualidade do produto e do processo.</li>
</ul>
<hr>
<h2>⚙️ 3. Processo de Garantia de Qualidade</h2>
<p>A garantia de qualidade é realizada durante todas as etapas do desenvolvimento. O processo inclui revisão de código, execução de testes automatizados, validação dos critérios de aceitação das funcionalidades e monitoramento do sistema após o deploy.</p>
<h3>3.1 Fluxo de Qualidade por Sprint</h3>
<p>O QA atua em cada etapa do ciclo de sprint, do backlog à Sprint Review:</p>

Etapa | O que acontece | QA monitora
-- | -- | --
Backlog + PO | Requisitos, user stories, DoR | Tasks com descrição e critérios de aceitação
Sprint Planning | DoR, estimativas, critérios definidos | % de tasks prontas para desenvolvimento
Desenvolvimento em dupla | Branch padrão, commits convencionais | Nomenclatura de branches e commits
Pull Request aberto | CI/CD dispara, peer review iniciado | Taxa de aprovação e tempo médio de revisão
Pipeline CI/CD | ESLint, Prettier, Jest executados | Taxa de sucesso e tempo de execução
Peer Review + Team Code Review | Revisão por par e revisão coletiva antes do merge | Cobertura de testes (Jest)
Merge dev → main + Deploy AWS | Deploy automático após CI verde | Pipeline de produção estável
Sprint Review | Validação das entregas pelo time completo | Relatório consolidado de todas as métricas

---
 
## 📊 4. Indicadores de Qualidade
 
### 4.1 Métricas das Tasks (Jira)
 
Estas métricas garantem que as tasks entrem bem definidas na sprint, reduzindo retrabalho e ambiguidade durante o desenvolvimento.
 
**Percentual de tasks com descrição preenchida**
- **Por que medir:** Mede o rigor do detalhamento das tasks antes da Sprint Planning. Tasks sem descrição aumentam a chance de interpretações erradas e retrabalho.
- **Resultado esperado:** Meta: ≥ 80% das tasks com descrição preenchida. Coleta automatizada via API do Jira (`/rest/api/3/search/jql`).
**Percentual de tasks com critérios de aceitação definidos**
- **Por que medir:** Critérios de aceitação claros são fundamentais para que o desenvolvedor e o QA saibam quando uma tarefa está concluída. A ausência deles é uma das principais causas de bugs pós-deploy.
- **Resultado esperado:** Meta: ≥ 80% das tasks com critérios de aceitação definidos antes do início da sprint.
### 4.2 Métricas de Desenvolvimento
 
Estas métricas garantem que o padrão de nomenclatura de branches e commits seja seguido por toda a equipe, facilitando rastreabilidade e correlação entre código e requisitos do Jira.
 
**Percentual de branches criadas com nomenclatura correta**
- **Por que medir:** O padrão adotado pelo time é `SCRUM-id-nome-da-task` (ex: `SCRUM-71-implementar-rota-grupos`). Branches fora do padrão dificultam a rastreabilidade entre o código e a task correspondente no Jira.
- **Resultado esperado:** Meta: ≥ 90% das branches criadas no padrão correto.
**Percentual de commits seguindo o padrão**
- **Por que medir:** O padrão adotado segue duas convenções aceitas: `tipo: #SCRUM-id descrição da alteração` (ex: `feat: #SCRUM-71 implementar rota de grupos`) ou `Scrum id descrição` (ex: `Scrum 75 migrar infraestrutura para a aws`). Commits fora do padrão dificultam o entendimento do histórico, a geração de changelogs automáticos e a correlação com tasks do Jira.
- **Resultado esperado:** Meta: ≥ 90% dos commits no padrão correto.
> Tipos válidos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.
 
### 4.3 Métricas de Pull Request
 
**Taxa de aprovação de Pull Requests**
- **Por que medir:** Indica a qualidade do código antes da integração. PRs aprovados sem necessidade de alterações demonstram maior aderência aos padrões definidos.
- **Resultado esperado:** Meta: ≥ 80% dos PRs merged aprovados sem `CHANGES_REQUESTED`.
**Tempo médio de revisão de Pull Requests**
- **Por que medir:** Avalia a eficiência do processo de code review, evitando gargalos no desenvolvimento.
- **Resultado esperado:** Meta: revisão concluída em até 24 horas após abertura do PR (medido entre abertura e merge), garantindo fluxo contínuo de desenvolvimento.
### 4.4 Métricas de Pipeline CI/CD
 
**Taxa de sucesso da pipeline CI/CD**
- **Por que medir:** Verifica a estabilidade do processo de integração e deploy. Falhas frequentes indicam problemas no código ou nos testes.
- **Resultado esperado:** Meta: ≥ 90% de taxa de sucesso, garantindo que o código está estável e pronto para deploy. Coletado via GitHub Actions API (`front-end` e `back-end`).
**Tempo médio de execução da pipeline**
- **Por que medir:** Avalia a eficiência da automação. Pipelines muito lentas impactam diretamente a produtividade da equipe.
- **Resultado esperado:** Meta: execução em até 1 minuto, permitindo feedback ágil para os desenvolvedores.
### 4.5 Cobertura de Testes Automatizados
 
**Cobertura de testes automatizados (frontend e backend)**
- **Por que medir:** Garante que as funcionalidades críticas estão sendo testadas automaticamente, reduzindo riscos de falhas após alterações no código.
- **Resultado esperado:** Meta: cobertura mínima de 70% (statements), assegurando boa confiabilidade do sistema. Coletado via Jest (frontend) e Pytest (backend). O script também identifica rotas (`route.ts`) sem nenhum teste associado, comparando o filesystem do projeto com o relatório do Jest.
---
 
## 🤖 5. Bot de QA — Discord
 
Para facilitar o acesso às métricas sem necessidade de rodar o script manualmente, foi desenvolvido um bot integrado ao servidor Discord da equipe. O bot importa diretamente as funções de coleta e geração de relatório do `qa_metrics.py`, expõe os comandos tanto no formato de prefixo (`!`) quanto como slash commands nativos do Discord (`/`), e mantém um tracker automático que monitora o Jira em busca de mudanças — tornando as métricas acessíveis a qualquer membro da equipe em tempo real, sem depender de execução manual.
 
### 5.1 Comandos de métricas
 
Disponíveis tanto com prefixo (`!`) quanto como slash command (`/`). Todos aceitam o número da sprint como argumento opcional (ex: `!qa 2` ou `/qa sprint:2`); sem argumento, consultam a sprint atual.
 
| Comando | Descrição |
|---|---|
| `!qa` / `!relatorio` (`/qa`, `/relatorio`) | Gera o relatório completo da sprint com todas as métricas |
| `!cobertura` (`/cobertura`) | Exibe apenas a cobertura de testes (Jest), incluindo rotas sem nenhum teste |
| `!pipeline` (`/pipeline`) | Exibe apenas as métricas de pipeline CI/CD e Pull Requests |
| `!branches` (`/branches`) | Exibe apenas as métricas de branches e commits no padrão |
| `!documentos` (`/documentos`) | Lista os links de todas as documentações do projeto (QA, BD, CI, Testes, Deploy, Monitoramento, Processo de Desenvolvimento, Manual Técnico), repositórios e board Jira |
| `!ajuda` / `!` (`/ajuda`) | Exibe a lista completa de comandos disponíveis |
 
### 5.2 Comandos do Jira
 
Além das métricas, o bot também expõe consultas diretas ao estado das tasks da sprint no Jira:
 
| Comando | Descrição |
|---|---|
| `!jira` (`/jira`) | Status atual de todas as tasks da sprint, agrupadas por coluna |
| `!sem-dono` (`/sem-dono`) | Lista as tasks abertas sem responsável atribuído |
| `!em-review` (`/em-review`) | Lista as tasks em revisão há mais tempo que o limite configurado (padrão: 24h) |
 
### 5.3 Tracker automático do Jira
 
Além de responder a comandos, o bot verifica o Jira automaticamente a cada poucos minutos e posta alertas no canal sem precisar de nenhuma interação da equipe:
 
- **Tasks atualizadas** — sempre que uma task muda de status (ex: "Em andamento" → "Em review"), o bot posta um card no canal com o responsável, a prioridade e a mudança de status;
- **Tasks em review há mais de 24h** — o bot identifica tasks paradas na etapa de revisão acima do tempo limite e alerta o time, evitando gargalos no fluxo de PR/CR;
- **Tasks sem responsável** — uma vez por dia o bot avisa quais tasks abertas da sprint ainda não têm ninguém atribuído, para que o PO ou o time corrija antes que isso afete o andamento da sprint.
> Os nomes dos responsáveis exibidos pelo bot são abreviados automaticamente (ex: "Lucas Martins dos Santos Carmo" → "Lucas C.") para evitar que listas longas de tasks ultrapassem o limite de caracteres dos embeds do Discord.
 
### 5.4 Envio do relatório por email e Discord
 
Além do bot, o próprio `qa_metrics.py` pode disparar o relatório de fim de sprint diretamente, sem depender do Discord estar online:
 
- `python qa_metrics.py --email` — envia o relatório por email (com formatação HTML colorida) para a lista de destinatários configurada;
- `python qa_metrics.py --discord` — posta o mesmo relatório via webhook no canal configurado.
Essa opção permite agendar o envio automático ao final de cada sprint via **GitHub Actions**, sem depender de nenhuma execução manual ou do bot estar online. O workflow `qa_report.yml` dispara automaticamente na data de fim de cada sprint (via `cron`) ou manualmente (via `workflow_dispatch`).
 
> **Segurança:** todas as credenciais (Jira, GitHub, email, Discord) são lidas de variáveis de ambiente (`.env` local ou *Secrets* do repositório no CI) — nenhum token ou senha fica exposto no código-fonte.
 
---
 
## 🛠️ 6. Ferramentas Utilizadas
 
| Ferramenta | Finalidade |
|---|---|
| **GitHub** | Versionamento de código e gerenciamento de Pull Requests |
| **GitHub Actions** | Execução da pipeline de integração contínua e do relatório QA agendado |
| **Jest** | Testes automatizados do frontend |
| **Pytest** | Testes automatizados do backend |
| **ESLint e Prettier** | Padronização e qualidade do código |
| **Jira** | Gestão de tasks, sprints e critérios de aceitação |
| **AWS CloudWatch** | Monitoramento de logs do backend |
| **AWS** | Deploy e monitoramento do frontend |
| **Discord** | Monitoramento das métricas de QA em tempo real |
 
---

<hr>
<h2>✅ 7. Checklist de Qualidade</h2>
<p>Antes de dar uma task como concluída, verificar:</p>
<ul>
<li>[ ] Critérios de aceitação da task foram definidos pelo PO antes da sprint;</li>
<li>[ ] A task possui descrição preenchida no Jira;</li>
<li>[ ] A branch foi criada seguindo o padrão <code>SCRUM-id-nome-da-task</code>;</li>
<li>[ ] Todos os commits seguem o padrão <code>tipo: #SCRUM-id descrição</code>;</li>
<li>[ ] Testes automatizados foram executados com sucesso;</li>
<li>[ ] O código passou por revisão de pares (Peer Review);</li>
<li>[ ] O PR teve ao menos 1 review aprovado antes do merge;</li>
<li>[ ] O pipeline CI/CD executou sem falhas;</li>
<li>[ ] A funcionalidade foi validada no ambiente de deploy.</li>
</ul>
<hr>
<h2>📈 8. Relatórios por Sprint</h2>
<h3>Sprint 1 — 05/04/2026</h3>
<pre><code>============================================================
  📊 CHECKLIST QA — SPRINT 1
  Gerado em: 05/04/2026 07:23
============================================================

🔵 JIRA — Métricas de tasks
  Total de tasks na sprint: 6
  ❌ Tasks com descrição: 16.7% (5 sem descrição | meta: ≥ 80%)
  ❌ Tasks com critérios de aceitação: 0.0% (6 sem critérios | meta: ≥ 80%)

🌿 GITHUB — Branches e Commits
  ✅ Branches no padrão: 100.0% (meta: ≥ 90%)
  ❌ Commits no padrão Conventional: 82.1% (meta: ≥ 90%)

🟣 GITHUB — Pipeline &amp; Pull Requests
  ❌ Taxa de sucesso da pipeline: 30.0% (meta: ≥ 90%)
  ✅ Tempo médio da pipeline: 0.9 min (meta: ≤ 1 min)
  ✅ Taxa de aprovação de PR: 100.0% (meta: ≥ 80%)
  ✅ Tempo médio de revisão de PR: 11.0h (meta: ≤ 24h)

============================================================
  Legenda: ✅ Meta atingida  ❌ Meta não atingida  ⚠️ Verificar manualmente
============================================================
</code></pre>
<h3>Sprint 2 — 02/05/2026</h3>
<pre><code>============================================================
  📊 CHECKLIST QA — SPRINT 2
  Gerado em: 02/05/2026 19:20
============================================================

🔵 JIRA — Métricas de tasks
  Total de tasks na sprint: 5
  ❌ Tasks com descrição: 20.0% (4 sem descrição | meta: ≥ 80%)
  ❌ Tasks com critérios de aceitação: 0.0% (5 sem critérios | meta: ≥ 80%)

🌿 GITHUB — Branches e Commits
  ❌ Branches no padrão: 76.9% (meta: ≥ 90%)
  ❌ Commits no padrão Conventional: 76.9% (meta: ≥ 90%)

🟣 GITHUB — Pipeline &amp; Pull Requests
  ✅ Taxa de sucesso da pipeline: 84.0% (meta: ≥ 80%)
  ❌ Tempo médio da pipeline: 2.6 min (meta: ≤ 2 min)
  ✅ Taxa de aprovação de PR: 100.0% (meta: ≥ 80%)
  ✅ Tempo médio de revisão de PR: 8.5h (meta: ≤ 24h)

🟢 JEST — Cobertura de Testes
  ❌ Cobertura geral (Statements): 63.66% (meta: ≥ 70%)
     Branch: 53.78% | Funções: 57.69% | Linhas: 64.34%

  ⚠️ Arquivos abaixo da meta (70%):
     ❌ api/stations/route.ts: 31.29% statements
     ❌ login/page.tsx: 54.54% statements

  ❌ Rotas com cobertura: 35.3% (6/17 routes cobertos)
  🔍 Rotas sem cobertura (nenhum teste importa esses arquivos):
     ⬜ app/api/alert-logs/route.ts
     ⬜ app/api/alerts/route.ts
     ⬜ app/api/auth/[...nextauth]/route.ts
     ⬜ app/api/dashboard/parameters/route.ts
     ⬜ app/api/dashboard/stats/route.ts
     ⬜ app/api/events/route.ts
     ⬜ app/api/forgot-password/route.ts
     ⬜ app/api/groupings/route.ts
     ⬜ app/api/login/route.ts
     ⬜ app/api/metrics/route.ts
     ⬜ app/api/monitoring/route.ts
     ⬜ app/api/parameters/route.ts
     ⬜ app/api/register/route.ts
     ⬜ app/api/reset-password/route.ts
     ⬜ app/api/stations/[id]/latest/route.ts
     ⬜ app/api/stations/route.ts
     ⬜ app/api/users/[id]/route.ts
     ⬜ app/api/users/first-access/route.ts
     ⬜ app/api/users/route.ts

============================================================
  Legenda: ✅ Meta atingida  ❌ Meta não atingida  ⚠️ Verificar manualmente
============================================================
</code></pre>
<h3>Sprint 3 — 31/05/2026</h3>
<pre><code>============================================================
  📊 CHECKLIST QA — SPRINT 3
  Gerado em: 31/05/2026 20:27
============================================================

🔵 JIRA — Métricas de tasks
  Total de tasks na sprint: 12
  ❌ Tasks com descrição: 75.0% (3 sem descrição | meta: ≥ 80%)
  ❌ Tasks com critérios de aceitação: 16.7% (10 sem critérios | meta: ≥ 80%)

🌿 GITHUB — Branches e Commits
  ❌ Branches no padrão: 75.0% (meta: ≥ 90%)
  ❌ Commits no padrão Conventional: 83.3% (meta: ≥ 90%)

🟣 GITHUB — Pipeline &amp; Pull Requests
  ❌ Taxa de sucesso da pipeline: 78.9% (meta: ≥ 90%)
  ✅ Tempo médio da pipeline: 0.7 min (meta: ≤ 1 min)
  ✅ Taxa de aprovação de PR: 100.0% (meta: ≥ 80%)
  ✅ Tempo médio de revisão de PR: 10.2h (meta: ≤ 12h)

🟢 JEST — Cobertura de Testes
  ✅ Cobertura geral (Statements): 88.25% (meta: ≥ 70%)
     Branch: 86.74% | Funções: 76.92% | Linhas: 89.13%

  ⚠️ Arquivos abaixo da meta (70%):
     ❌ login/page.tsx: 54.54% statements

  ❌ Rotas com cobertura: 36.8% (7/19 routes cobertos)
  🔍 Rotas sem cobertura (nenhum teste importa esses arquivos):
     ⬜ app/api/alert-logs/route.ts
     ⬜ app/api/alerts/route.ts
     ⬜ app/api/auth/[...nextauth]/route.ts
     ⬜ app/api/dashboard/parameters/route.ts
     ⬜ app/api/dashboard/stats/route.ts
     ⬜ app/api/events/route.ts
     ⬜ app/api/forgot-password/route.ts
     ⬜ app/api/groupings/route.ts
     ⬜ app/api/login/route.ts
     ⬜ app/api/metrics/route.ts
     ⬜ app/api/monitoring/route.ts
     ⬜ app/api/parameters/route.ts
     ⬜ app/api/register/route.ts
     ⬜ app/api/reset-password/route.ts
     ⬜ app/api/stations/[id]/latest/route.ts
     ⬜ app/api/stations/route.ts
     ⬜ app/api/users/[id]/route.ts
     ⬜ app/api/users/first-access/route.ts
     ⬜ app/api/users/route.ts

============================================================
  Legenda: ✅ Meta atingida  ❌ Meta não atingida  ⚠️ Verificar manualmente
============================================================
</code></pre>
<h3>SPRINT 4 — 21/06/2026</h3>
<pre><code>============================================================
  RELATÓRIO QA — SPRINT 4
  Gerado em: 22/06/2026 01:16
============================================================

JIRA — Métricas do PO
  Total de tasks na sprint: 18
  ✅ Tasks com descrição: 100.0% (0 sem descrição | meta: ≥ 80%)
  ✅ Tasks com critérios de aceitação: 100.0% (0 sem critérios | meta: ≥ 80%)

GITHUB — Branches e Commits
  ✅ Branches no padrão: 100.0% (meta: ≥ 90%)
  ❌ Commits no padrão: 88.9% (meta: ≥ 90%)

GITHUB — Pipeline & Pull Requests
  ✅ Taxa sucesso pipeline: 90.0% (meta: ≥ 90%)
  ✅ Tempo médio pipeline: 0.5 min (meta: ≤ 1 min)
  ✅ Taxa aprovação de PR: 100.0% (meta: ≥ 80%)
  ✅ Tempo médio revisão PR: 4.5h (meta: ≤ 24h)

JEST — Cobertura de Testes
  ✅ Cobertura geral (Statements): 94.16% (meta: ≥ 70%)
     Branch: 87.62% | Funções: 92.5% | Linhas: 96.12%
  ✅ Todos os arquivos acima da meta individual.
  ✅ Rotas com cobertura: 73.7% (14/19 routes cobertos)
  🔍 Rotas sem nenhum teste:
     ⬜ app/api/auth/[...nextauth]/route.ts
     ⬜ app/api/groupings/route.ts
     ⬜ app/api/monitoring/route.ts
     ⬜ app/api/stations/[id]/latest/route.ts
     ⬜ app/api/users/first-access/route.ts

============================================================
  Legenda: ✅ Meta atingida  ❌ Meta não atingida  ⚠️  Verificar manualmente
============================================================
</code></pre></body></html><!--EndFragment-->
</body>
</html>
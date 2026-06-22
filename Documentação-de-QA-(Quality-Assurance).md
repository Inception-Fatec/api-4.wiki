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
</code></pre></body></html><!--EndFragment-->
</body>
</html>
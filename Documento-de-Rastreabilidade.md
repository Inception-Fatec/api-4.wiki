<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🗺️ Rastreabilidade de Requisitos — Inception / Tecsus</h1>
<blockquote>
<p><strong>📁 Projeto:</strong> Estação Meteorológica IoT — Inception / Tecsus
<strong>🔗 Repositório:</strong> github.com/Inception-Fatec/api-4
<strong>🏷️ Versão:</strong> v2.0 — Sprint 3 (Junho 2026)
<strong>✍️ Responsável pelo documento:</strong> Lucas
<strong>✅ Revisado por:</strong> Equipe Inception — Team Code Review</p>
</blockquote>
<hr>
<h2>📑 Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#1-ferramentas-de-rastreabilidade">🛠️ Ferramentas de Rastreabilidade</a></li>
<li><a href="https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#2-como-os-requisitos-s%C3%A3o-rastreados">🔍 Como os Requisitos São Rastreados</a></li>
<li><a href="https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#3-mapeamento-requisitos--features--testes">🔗 Mapeamento: Requisitos × Features × Testes</a></li>
<li><a href="https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#4-matriz-de-rastreabilidade">📊 Matriz de Rastreabilidade</a></li>
<li><a href="https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#5-crit%C3%A9rios-de-rastreabilidade">✔️ Critérios de Rastreabilidade</a></li>
<li><a href="https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#6-processo-de-atualiza%C3%A7%C3%A3o-da-matriz">🔄 Processo de Atualização da Matriz</a></li>
<li><a href="https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#7-respons%C3%A1veis-pela-manuten%C3%A7%C3%A3o">👥 Responsáveis pela Manutenção</a></li>
</ol>
<hr>
<h2>🛠️ 1. Ferramentas de Rastreabilidade</h2>
<p>As ferramentas abaixo participam diretamente da cadeia de rastreabilidade — do requisito ao código testado.</p>

Ferramenta | Papel na Rastreabilidade
-- | --
📋 Jira | Registro de User Stories e tasks com IDs únicos (ex: scrum-12). Ponto de origem de cada requisito.
🐙 GitHub | Histórico de branches, commits e Pull Requests vinculados ao ID da task. Fonte de verdade auditável.
🧪 Jest | Testes unitários do front-end (Next.js/TypeScript). Cobertura mínima: 70%. Bloqueia merge se não atingida.
🐍 Pytest | Testes unitários do back-end (Python). Cobertura mínima: 70%. Mesma regra de bloqueio.
🔎 ESLint + Prettier | Qualidade e padronização de código. Executados automaticamente a cada PR — falha bloqueia merge.
⚙️ GitHub Actions | Orquestra a execução automática de todos os testes e lint. Garante que nenhum código não-testado chegue à main.


<hr>
<blockquote>
<p>🚀 <strong>Equipe Inception — FATEC São José dos Campos | API 4º Semestre | Parceiro: Tecsus | 2026</strong></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 🗺️ Rastreabilidade de Requisitos — Inception / Tecsus

> **📁 Projeto:** Estação Meteorológica IoT — Inception / Tecsus
> **🔗 Repositório:** github.com/Inception-Fatec/api-4
> **🏷️ Versão:** v2.0 — Sprint 3 (Junho 2026)
> **✍️ Responsável pelo documento:** Lucas
> **✅ Revisado por:** Equipe Inception — Team Code Review

---

## 📑 Índice

1. [[🛠️ Ferramentas de Rastreabilidade](https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#1-ferramentas-de-rastreabilidade)](#1-ferramentas-de-rastreabilidade)
2. [[🔍 Como os Requisitos São Rastreados](https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#2-como-os-requisitos-s%C3%A3o-rastreados)](#2-como-os-requisitos-são-rastreados)
3. [[🔗 Mapeamento: Requisitos × Features × Testes](https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#3-mapeamento-requisitos--features--testes)](#3-mapeamento-requisitos--features--testes)
4. [[📊 Matriz de Rastreabilidade](https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#4-matriz-de-rastreabilidade)](#4-matriz-de-rastreabilidade)
5. [[✔️ Critérios de Rastreabilidade](https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#5-crit%C3%A9rios-de-rastreabilidade)](#5-critérios-de-rastreabilidade)
6. [[🔄 Processo de Atualização da Matriz](https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#6-processo-de-atualiza%C3%A7%C3%A3o-da-matriz)](#6-processo-de-atualização-da-matriz)
7. [[👥 Responsáveis pela Manutenção](https://claude.ai/chat/1be7558e-5400-437a-a36d-1fccbe12f613#7-respons%C3%A1veis-pela-manuten%C3%A7%C3%A3o)](#7-responsáveis-pela-manutenção)

---

## 🛠️ 1. Ferramentas de Rastreabilidade

As ferramentas abaixo participam diretamente da cadeia de rastreabilidade — do requisito ao código testado.

| Ferramenta | Papel na Rastreabilidade |
|---|---|
| 📋 **Jira** | Registro de User Stories e tasks com IDs únicos (ex: `scrum-12`). Ponto de origem de cada requisito. |
| 🐙 **GitHub** | Histórico de branches, commits e Pull Requests vinculados ao ID da task. Fonte de verdade auditável. |
| 🧪 **Jest** | Testes unitários do front-end (Next.js/TypeScript). Cobertura mínima: **70%**. Bloqueia merge se não atingida. |
| 🐍 **Pytest** | Testes unitários do back-end (Python). Cobertura mínima: **70%**. Mesma regra de bloqueio. |
| 🔎 **ESLint + Prettier** | Qualidade e padronização de código. Executados automaticamente a cada PR — falha bloqueia merge. |
| ⚙️ **GitHub Actions** | Orquestra a execução automática de todos os testes e lint. Garante que nenhum código não-testado chegue à `main`. |

---

## 🔍 2. Como os Requisitos São Rastreados

A cadeia de rastreabilidade conecta cada necessidade de negócio a um artefato verificável, sem gaps.

```
🎙️ Entrevista Tecsus
      ↓
📄 RF/RNF com ID permanente (README)
      ↓
📋 User Story no Jira (critérios de aceite)
      ↓
🎯 Task no Jira (scrum-[ID], dupla responsável, estimativa)
      ↓
🌿 Branch: scrum-[ID]-nome-da-task
      ↓
💬 Commits: tipo: #scrum-[ID] descrição
      ↓
🔀 Pull Request (referência ao Jira + descrição)
      ↓
👀 Peer Review + Team Code Review
      ↓
⚙️ Pipeline CI: ESLint → Prettier → Jest → Pytest (≥70% cobertura)
      ↓
✅ Definition of Done checada no PR
      ↓
🚀 Merge para dev → main
```

### 🚦 Definition of Ready (DoR) — portão de entrada

Nenhuma task entra em desenvolvimento sem satisfazer os cinco critérios abaixo:

- 📝 User Story clara com quem, o quê e por quê (valor de negócio)
- ✔️ Critérios de aceite listados explicitamente
- 🔑 ID da task gerado no Jira (garante nomenclatura de branch e commit)
- 🔗 Dependências mapeadas (outras tasks ou libs externas)
- ⏱️ Estimativa definida pela dupla responsável

### 🧵 Padrões que garantem o elo de rastreabilidade

**🌿 Branch:** `scrum-[ID]-nome-da-task`
**💬 Commit:** `tipo: #scrum-[ID] descrição objetiva`

**Exemplos:**
```
feat: #scrum-12 implementar endpoint de login
fix: #scrum-34 corrigir validação de token expirado
test: #scrum-56 adicionar cobertura para motor de alertas
```

O ID presente na branch e no commit é o fio que conecta o código ao requisito de origem sem precisar de documentação manual intermediária.

---

## 🔗 3. Mapeamento: Requisitos × Features × Testes

Esta tabela mostra como cada Requisito Funcional se traduz em feature implementada e quais ferramentas de teste a cobrem.

| RF | User Story (resumo) | Sprint / Task Jira | Branch | Ferramenta de Teste |
|---|---|---|---|---|
| RF09 | Login seguro com credenciais válidas | S1 / scrum-01–05 | `scrum-01-autenticacao-login` | Jest + Pytest |
| RF02 | CRUD de usuários, operadores e admins | S1 / scrum-06–12 | `scrum-06-crud-usuarios` | Jest + Pytest |
| RF01/07 | Cadastro e remoção de estações | S1 / scrum-13–18 | `scrum-13-cadastro-estacao` | Pytest |
| RF03 | Visualização de estações cadastradas | S1 / scrum-19–21 | `scrum-19-listagem-estacoes` | Pytest |
| RF05 | Cadastro de regras de alertas | S1 / scrum-22–25 | `scrum-22-alertas-regras` | Pytest |
| RF01 | Ingestão MQTT → MongoDB → PostgreSQL | S2 / scrum-26–34 | `scrum-26-pipeline-dados` | Pytest |
| RF04 | Dashboard interativo com gráficos | S2 / scrum-35–40 | `scrum-35-dashboard-graficos` | Jest |
| RF04 | Filtro por estação e período de tempo | S2 / scrum-41–43 | `scrum-41-filtros-dashboard` | Jest |
| RF05 | Alertas visuais em tempo real | S3 / scrum-44–47 | `scrum-44-alertas-visuais` | Pytest |
| RF06 | Relatórios consolidados | S3 / scrum-48–52 | `scrum-48-relatorios` | Pytest |
| RF08 | Tutorial educativo de parâmetros | S3 / scrum-53–55 | `scrum-53-tutorial-educativo` | Jest |

---

## 📊 4. Matriz de Rastreabilidade

Referência cruzada completa entre cada requisito e os artefatos que comprovam sua especificação, implementação, teste e entrega.

| RF | Descrição | Sprint | User Story | Task(s) Jira | Branch | Teste | Status |
|---|---|---|---|---|---|---|---|
| RF01 | Modelo de dados dinâmico | S1/S2 | US-03, US-07 | scrum-13–18, 26–34 | `scrum-13-*` | Pytest | ✅ Entregue |
| RF02 | CRUD Estações/Usuários/Alertas | S1 | US-02, US-05 | scrum-06–12, 19–21 | `scrum-06-*` | Jest + Pytest | ✅ Entregue |
| RF03 | Recepção e visualização de dados | S1 | US-04 | scrum-19–21 | `scrum-19-*` | Pytest | ✅ Entregue |
| RF04 | Dashboards interativos e filtros | S2 | US-08, US-09 | scrum-35–43 | `scrum-35-*` | Jest | ✅ Entregue |
| RF05 | Geração de alertas e notificações | S1/S3 | US-06, US-10 | scrum-22–25, 44–47 | `scrum-22-*` | Pytest | ✅ Entregue |
| RF06 | Relatórios consolidados | S3 | US-11 | scrum-48–52 | `scrum-48-*` | Pytest | ✅ Entregue |
| RF07 | Montagem e cadastro da estação física | S1 | US-03 | scrum-13–18 | `scrum-13-*` | Manual + Pytest | ✅ Entregue |
| RF08 | Tutorial educativo | S3 | US-12 | scrum-53–55 | `scrum-53-*` | Jest | ✅ Entregue |
| RF09 | Autenticação segura (RBAC + JWT) | S1 | US-01 | scrum-01–05 | `scrum-01-*` | Jest + Pytest | ✅ Entregue |
| RNF-UX | Usabilidade e design de dashboards | S1–S3 | US-08 | scrum-35, 41 | `scrum-35-*` | Jest | ✅ Entregue |
| RNF-CI | Pipeline de integração contínua | S1–S3 | Transversal | Todas as tasks | Todas | ESLint + Prettier | ✅ Entregue |
| RNF-API | Documentação de APIs | S1–S3 | Transversal | Tasks back-end | `docs/*` | N/A | ✅ Entregue |
| RNF-CD | Deploy automatizado | S1–S3 | Transversal | Merge para main | `main` | Pipeline | ✅ Entregue |

---

## ✔️ 5. Critérios de Rastreabilidade

Um requisito é considerado **rastreável** quando todos os critérios abaixo são satisfeitos simultaneamente:

| Critério | Descrição |
|---|---|
| 📌 **Origem documentada** | Requisito originado de entrevista com a Tecsus e registrado no README com ID permanente. |
| 📋 **User Story formal** | Existe uma US no Jira com critérios de aceite explícitos vinculada ao RF. |
| 🌿 **Branch nomeada com ID** | Desenvolvimento ocorre em branch com prefixo `scrum-[ID]`, rastreável ao Jira. |
| 💬 **Commits semânticos** | Todos os commits da branch seguem Conventional Commits com `#ID-task`. |
| 🔀 **PR com referência** | O Pull Request referencia a task no Jira e inclui descrição das mudanças. |
| 🧪 **Testes com cobertura ≥ 70%** | Existe ao menos um teste automatizado (Jest ou Pytest) cobrindo o caminho principal, com cobertura mínima de 70%. |
| ✅ **DoD checada no PR** | Todos os critérios da Definition of Done foram verificados antes do merge. |
| 👀 **Revisão documentada** | Peer Review e Team Code Review registrados como aprovações no PR do GitHub. |

---

## 🔄 6. Processo de Atualização da Matriz

A Matriz de Rastreabilidade é um artefato vivo. Qualquer mudança em requisitos ou escopo exige atualização imediata.

### ⚡ Gatilhos de atualização

| Situação | Ação obrigatória |
|---|---|
| ➕ **Novo requisito** | Criar RF/RNF com novo ID no README. Criar US e tasks no Jira. Adicionar nova linha na matriz com Status = `Em Andamento`. |
| ✏️ **Requisito alterado** | Atualizar descrição na linha correspondente. Revisar casos de uso e testes vinculados. Registrar data de alteração. |
| ❌ **Requisito cancelado** | Manter a linha na matriz com Status = `Cancelado` e data. Nunca excluir — o histórico é parte da auditoria. |
| 🚀 **Feature implementada** | Atualizar Status de `Em Andamento` para `Entregue`. Preencher Branch, Task(s) Jira e Ferramenta de Teste. |
| 🔧 **Mudança de ferramenta de teste** | Atualizar coluna Ferramenta de Teste e registrar justificativa no PR ou nesta Wiki. |

### 🪜 Fluxo de atualização

1. 🔎 **Identificação** — qualquer membro percebe a necessidade de mudança
2. 📝 **Proposta** — o responsável documenta com justificativa e impacto
3. 🤝 **Aprovação coletiva** — time valida na próxima Daily ou reunião
4. ✏️ **Atualização** — README + Jira + esta página da Wiki
5. 💬 **Commit e PR** — `docs: #ID-task atualizar matriz de rastreabilidade`
6. ✅ **Revisão e merge** — passa pelo fluxo normal de Peer Review + Team Code Review

---

## 👥 7. Responsáveis pela Manutenção

| Responsabilidade | Responsável | Descrição |
|---|---|---|
| 🗺️ Manutenção da Wiki e da Matriz | Lucas (DSM — Rastreabilidade) | Atualizar a cada sprint ou mudança de requisito. |
| 📋 Registro de requisitos no Jira e README | PO + Time completo | Criar e priorizar User Stories. Garantir IDs permanentes e critérios de aceite claros. |
| ⚙️ Manutenção da pipeline de CI/CD | Equipe DevOps | Garantir execução correta da pipeline. Definir e comunicar alterações nos limiares de cobertura. |
| 🧪 Escrita e atualização de testes | Equipe de Desenvolvimento | Criar testes para cada nova feature. Atualizar quando comportamentos mudam. |
| 👀 Revisão deste documento | Ao menos 1 membro da equipe | Revisar via PR antes de cada versão publicada. Registrar aprovação no histórico do PR no GitHub. |

---

> 🚀 **Equipe Inception — FATEC São José dos Campos | API 4º Semestre | Parceiro: Tecsus | 2026**
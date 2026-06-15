<html><body>
<!--StartFragment--><html><head></head><body><h1>🔄 CI (Integração Contínua) — Processo e Fluxo de Desenvolvimento</h1>
<h2>📌 1. Visão Geral</h2>
<p>O processo de <strong>Integração Contínua (CI)</strong> referente ao projeto de Monitoramento Meteorológico, desenvolvido para a <strong>Tecsus</strong>, tem como objetivo a entrega contínua voltada a produtores rurais. A estratégia integra práticas de DevOps, conectando automação de deploy e testes em um fluxo unificado.</p>
<hr>
<h2>🎯 2. Objetivos do CI</h2>
<ul>
<li>Verificar como o fluxo da equipe — em aspecto geral e de desenvolvimento — está sendo seguido corretamente;</li>
<li>Garantir que o código passe na padronização (usando <strong>ESLint</strong> e <strong>Prettier</strong>);</li>
<li>Criar o caminho para os testes (com <strong>Jest</strong>);</li>
<li>Padronizar as builds (com <strong>GitHub Actions</strong>).</li>
</ul>
<hr>
<h2>⚙️ 3. Processo do CI</h2>
<p>A definição do processo considerou os seguintes critérios:</p>
<ul>
<li>Como o fluxo do grupo está sendo realizado;</li>
<li>Atuação da equipe de desenvolvimento;</li>
<li>Escolha da ferramenta de automação;</li>
<li>Definição dos triggers (o que os ativa e o que eles disparam);</li>
<li>Configuração do ambiente de execução;</li>
<li>Etapas da pipeline;</li>
<li>Gestão de segredos;</li>
<li>Integração com o fluxo de desenvolvimento;</li>
<li>Verificação de que o CI realmente cobre todas as etapas pautadas de forma não superficial.</li>
</ul>
<hr>
<h2>🛠️ 4. Ferramentas Utilizadas</h2>
<h3>Controle de Versão e Automação</h3>
<p><strong>GitHub</strong> foi adotado para versionamento pelos seguintes motivos:</p>
<ul>
<li>Configuração simples;</li>
<li>Sem necessidade de self-hosted para mais de 5 pessoas (o grupo tem 8);</li>
<li>Ecossistema nativo atendente às necessidades, incluindo <strong>GitHub Actions</strong> para CI/CD;</li>
<li>Integrações com <strong>Jira</strong> e <strong>VS Code</strong>, utilizados por todos os integrantes;</li>
<li>Maior familiaridade da equipe com GitHub em relação ao GitLab.</li>
</ul>
<h3>Stack Técnica</h3>

Ferramenta | Finalidade
-- | --
GitHub Actions | Automação de pipelines CI/CD
AWS (Amazon Web Services) | Infraestrutura em nuvem; criação de instâncias e containers
Next.js & React | Framework e biblioteca para a interface web (rotas nativas, NextAuth)
Jest | Testes em arquivos JavaScript e TypeScript
ESLint | Verificação de padrões no código JS/TS
Prettier | Formatação de código e CSS para consistência entre devs


<blockquote>
<p><strong>Bloqueio de merge:</strong> se a pipeline padrão de CI e/ou qualquer teste unitário ou de integração falhar, o merge será bloqueado automaticamente.</p>
</blockquote>
<p>A pipeline está definida em um arquivo <code>.yml</code> localizado em <code>.github/workflows/</code>, lido automaticamente pelo GitHub Actions.</p>
<h3>Monitoramento</h3>
<p>Os progressos detalhados de cada execução podem ser acompanhados nos <strong>status de execução do GitHub Actions</strong>. A equipe também recebe <strong>notificações automáticas por e-mail corporativo</strong> a cada mudança de estado (sucesso ou falha), enviadas pelo próprio GitHub.</p>
<hr>
<h2>📦 9. Entrega do Software</h2>
<p>A entrega do SaaS possui previsão de duração de <strong>10 anos</strong>, com expectativa de migração para nova solução ao final de <strong>8 anos de operação</strong>. Esse planejamento visa garantir a entrega da plataforma ao cliente de forma ordenada e sem impacto à continuidade operacional dos usuários.</p></body></html><!--EndFragment-->
</body>
</html>
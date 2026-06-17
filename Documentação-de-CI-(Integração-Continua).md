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
<h2>🚀 5. Pipelines de CI do Repositório api-4</h2>

O repositório [**Inception-Fatec/api-4**](https://github.com/Inception-Fatec/api-4) funciona como um repositório guarda-chuva, agregando os submódulos `back-end`, `front-end`, além de outros componentes do ecossistema do projeto (processador de dados, subscriber/publisher MQTT e firmware do datalogger). Atualmente, ele possui **dois workflows** configurados em `.github/workflows/`:

<h3>5.1 Workflow "Main CI" (`ci.yml`)</h3>

Este é o pipeline principal de CI do projeto. Ele é disparado automaticamente nos seguintes eventos:

- **Push** para as branches `main` e `dev`;
- **Pull request** aberto ou atualizado com destino às branches `main` e `dev`.

O workflow é dividido em **cinco jobs independentes**, cada um rodando em paralelo sobre `ubuntu-24.04` e atuando em um diretório específico do monorepo:

#### 🌐 Job `front-end`
Responsável por validar o código da interface web (Next.js/React). Etapas:
1. Checkout do repositório com submódulos;
2. Instalação do `pnpm` (versão 11.3.0) e do Node.js 24.x, com cache de dependências;
3. Instalação das dependências;
4. Execução do **ESLint**;
5. Verificação de formatação com **Prettier** 

#### 📊 Job `data-processor`
Valida o serviço `tecsus-data-processor`, responsável pelo processamento dos dados meteorológicos recebidos. Etapas:
1. Checkout com submódulos;
2. Setup do `pnpm` e Node.js 24.x com cache;
3. Instalação das dependências;
4. **Build** do projeto;
5. **Lint** do código

#### 📡 Job `mqtt-subscriber`
Valida o serviço `tecsus-mqtt-subscriber`, que recebe os dados enviados pelas estações via protocolo MQTT. Etapas:
1. Checkout com submódulos;
2. Setup do Node.js 20 com cache via `npm`;
3. Instalação das dependências;
4. **Build**;
5. **Lint**

#### 🔌 Job `mqtt-publisher`
Job diferenciado, pois trata do firmware embarcado (datalogger) que roda em um microcontrolador ESP32. Etapas:
1. Checkout do repositório com submódulos;
2. Instalação do **Arduino CLI**;
3. Instalação do core **ESP32**;
4. Instalação das bibliotecas necessárias: `PubSubClient`, `ArduinoJson`, `DHT sensor library` e `Adafruit Unified Sensor`;
5. Cópia do arquivo de configuração de exemplo (`config.example.h` → `config.h`);
6. **Compilação do sketch**

#### 🖥️ Job `back-end`
Valida a API principal do sistema. Etapas:
1. Checkout com submódulos;
2. Instalação do `pnpm` (versão 10) e Node.js 24.x com cache;
3. Instalação das dependências;
4. Execução do **ESLint**;
5. Formatação automática do código com **Prettier**

<h2>📦 6. Entrega do Software</h2>
<p>A entrega do SaaS possui previsão de duração de <strong>10 anos</strong>, com expectativa de migração para nova solução ao final de <strong>8 anos de operação</strong>. Esse planejamento visa garantir a entrega da plataforma ao cliente de forma ordenada e sem impacto à continuidade operacional dos usuários.</p></body></html><!--EndFragment-->
</body>
</html>
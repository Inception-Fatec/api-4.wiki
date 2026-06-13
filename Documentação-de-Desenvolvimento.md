# ☁️ Sky Emperor - Sistema de Coleta de Dados de Estações Meteorológicas

# Processo de Desenvolvimento

## 1. Objetivo

Estabelecer padrões técnicos e normativos para o desenvolvimento seguro, promovendo a adoção de boas práticas de segurança da informação em todas as camadas de construção de software. Isso inclui a automação de testes de segurança, revisões de código rigorosas e a gestão de vulnerabilidades, visando proteger a integridade dos dados e a continuidade operacional dos sistemas e aplicações.

---

## 2. Escopo

As diretrizes aqui estabelecidas regem todas as atividades de engenharia e manutenção de software, englobando as etapas de design, codificação, revisão de código, testes de segurança, esteiras de automação (CI/CD), deploy e operação. Isso inclui, mas não se limita a:

- Ecossistemas de APIs e Web Services
- Aplicações Web e interfaces de usuário
- Serviços de integração e fluxos de dados entre sistemas

---

## 3. Responsabilidades

O Departamento de Engenharia de Software é o principal custodiante da segurança nas soluções tecnológicas, competindo-lhe assegurar a aplicação rigorosa dos princípios de **Security by Design**. Essa responsabilidade é transversal, garantindo a conformidade técnica tanto na camada de código-fonte quanto no provisionamento e configuração da infraestrutura, visando uma postura de segurança holística e resiliente.

### Infraestrutura

- Realizar revisões de segurança e técnicas para identificar e corrigir vulnerabilidades.
- Garantir que todos os componentes da infraestrutura estejam atualizados com patches e correções de segurança.

### Desenvolvedores

- Aplicar práticas de desenvolvimento seguro em todas as entregas, conforme os padrões definidos pelo grupo.
- Revisar e testar o próprio código, identificando erros e falhas de segurança antes de ser enviado o Pull Request.
- Participar das avaliações de código solicitadas, contribuir com feedbacks sobre desempenho e segurança.
- Reportar imediatamente falhas ou suspeitas de vulnerabilidades ou comportamentos anômalos durante o desenvolvimento, testes e revisões.
- Não inserir credenciais ou dados sensíveis diretamente no código ou repositórios.

---

## 4. Ciclos de Desenvolvimento

### Gestão e Entrega

O ciclo operacional de desenvolvimento fundamenta-se na metodologia **Scrum**, iniciando-se pela etapa de **Elicitação de Requisitos** e alinhamento estratégico entre o Product Owner (PO) e os stakeholders. Este processo culmina na estruturação e priorização do **Product Backlog**.

Subsequentemente, realiza-se a **Sprint Planning**, onde o time de engenharia define os critérios de **DoR (Definition of Ready)** e **DoD (Definition of Done)**, realiza o desdobramento de tarefas e estabelece o cronograma de entregas. A execução é pautada por ciclos de **Sprints**, com alinhamentos diários (**Daily Stand-ups**) para monitoramento de progresso e finalizada com a **Sprint Review** para validação das entregas.

---

### 4.1 Extração de Requisitos em Grupo

A equipe realiza sessões de brainstorming para discutir a visão do projeto e estruturar questionários direcionados aos stakeholders. O objetivo é compreender os objetivos estratégicos e mapear as dores críticas do cliente. Com base nos requisitos fornecidos, estabelecemos o **Backlog inicial**, consolidando os primeiros requisitos para o desenvolvimento.

---

### 4.2 Definição de Tasks

Com o backlog consolidado, a equipe realiza o refinamento técnico para decompor os itens em **User Stories** e tarefas menores/tasks. Esse processo visa reduzir ambiguidades e garantir clareza no desenvolvimento. Durante a sessão, definimos os **responsáveis** por cada atividade e realizamos a **estimativa de esforço/prazo**, assegurando a previsibilidade da entrega.

---

### 4.3 Desenvolvimento

#### Estratégia de Branches

Para manter o fluxo de trabalho organizado, toda nova tarefa é desenvolvida em uma branch isolada, criada a partir da `dev`. O padrão adotado (`id-task-nome-da-task`) permite que qualquer membro da equipe corrija instantaneamente uma alteração no código ao seu requisito original. Essa visibilidade é fundamental para manutenções rápidas e para um histórico de commits mais semânticos.

#### Processo de Desenvolvimento em Dupla

Nosso fluxo de trabalho baseia-se no desenvolvimento em dupla, onde cada integrante revisa as contribuições do parceiro em busca de melhorias e correções preventivas. Para garantir a estabilidade do projeto, integramos um fluxo de **Integração Contínua (CI)** que testa o código automaticamente a cada submissão. O merge final é condicionado ao sucesso dos testes e ao feedback positivo da revisão manual, garantindo um código limpo e funcional.

#### Padrão de Commit

Para garantir um histórico de versões organizado e legível, adotamos uma convenção de mensagens baseada em **Conventional Commits**. Cada commit deve conter obrigatoriamente o tipo da alteração, o ID da task precedido por `#` e uma descrição clara.

**Padrão:** `tipo: #id-task descrição da alteração`

**Exemplo:** `feat: #123 implementar rota de autenticação`

#### Revisão

Implementamos um processo de revisão em dois níveis para assegurar a integridade do código:

1. **Peer Review (Revisão por Pares):** Iniciada assim que um Pull Request (PR) é aberto no GitHub. O desenvolvedor solicita a revisão técnica ao seu par, focando na lógica da tarefa e detecção precoce de bugs.

2. **Team Code Review (Revisão Coletiva):** Antes do merge final na branch `main`, o time se reúne para uma inspeção minuciosa e holística. O objetivo é realizar um refinamento técnico detalhado, identificar débitos técnicos e discutir melhorias arquitetônicas para as próximas sprints, promovendo a propriedade coletiva do código.

#### Deploy

Optamos pela **Amazon Web Services (AWS)** como nosso provedor de nuvem oficial. A escolha fundamenta-se na alta escalabilidade e na vasta gama de recursos que permitem a evolução do projeto conforme a demanda. Além disso, a AWS oferece uma infraestrutura de segurança robusta, garantindo a integridade dos dados e o isolamento do ambiente. O deploy é totalmente automatizado via pipelines de CI/CD, assegurando entregas rápidas, consistentes e de baixo risco.

#### Ambientes de Produção e Desenvolvimento

O sistema é estruturado em dois ambientes principais: **Desenvolvimento (Development)** e **Produção (Production)**, garantindo isolamento, estabilidade e segurança durante o ciclo de vida da aplicação.

**Ambiente de Desenvolvimento (Development)**

O ambiente de desenvolvimento é destinado à implementação, testes e validação inicial de novas funcionalidades.

- A branch `dev` representa a versão mais atual do ambiente de desenvolvimento.
- Cada nova funcionalidade ou correção é desenvolvida em uma branch derivada da `dev`, seguindo o padrão definido (`id-task-nome-da-task`).
- Após a conclusão da task, o código é submetido via Pull Request (PR) para a branch `dev`, passando por:
  - Integração Contínua (CI)
  - Testes automatizados
  - Code Review

Este ambiente permite rápida iteração e validação contínua, sem impactar a estabilidade do sistema em produção.

**Ambiente de Produção (Production)**

O ambiente de produção representa a versão estável e disponível para os usuários finais.

- A branch `main` é a única responsável por refletir o estado do ambiente de produção.
- Apenas código previamente validado e aprovado no ambiente de desenvolvimento é promovido para a `main`.
- O merge para a `main` é condicionado a:
  - Aprovação em revisões de código
  - Sucesso em todos os testes automatizados
  - Validação funcional das entregas

Após o merge na branch `main`, o pipeline de CI/CD realiza automaticamente o deploy na infraestrutura da AWS.

#### Fluxo de Promoção de Código

O fluxo de promoção entre ambientes segue o seguinte padrão:

1. Criação de branch a partir da `dev`
2. Desenvolvimento da funcionalidade
3. Abertura de Pull Request para `dev`
4. Validação (CI + Code Review)
5. Merge na `dev`
6. Após validação completa, merge da `dev` para `main`
7. Deploy automático em produção via CI/CD

Esse modelo garante rastreabilidade, controle de qualidade e redução de riscos em cada entrega.

---

## 5. Modelagem e Desenvolvimento do Banco de Dados

A definição e estruturação do banco de dados foram realizadas seguindo princípios de modelagem relacional e boas práticas de integridade e consistência de dados. O processo adotado baseou-se na aplicação das formas normais, com o objetivo de eliminar redundâncias, evitar anomalias e garantir maior eficiência nas operações.

### Processo de Modelagem

A modelagem do banco de dados foi conduzida em três etapas principais:

**1. Modelo Conceitual**

Nesta etapa, foram identificadas as entidades, atributos e relacionamentos do domínio da aplicação, com base nos requisitos levantados. O objetivo foi representar, de forma abstrata, as regras de negócio e a estrutura dos dados, sem considerar aspectos de implementação.

**2. Modelo Lógico**

A partir do modelo conceitual, foi realizada a transformação para o modelo lógico, adaptado ao paradigma relacional. Nessa fase, foram definidas:

- Tabelas
- Chaves primárias e estrangeiras
- Relacionamentos (1:1, 1:N, N:N)
- Restrições de integridade

**3. Modelo Físico**

Por fim, o modelo lógico foi convertido em scripts de implementação no banco de dados, considerando o SGBD utilizado (MySQL). Foram definidos:

- Tipos de dados apropriados
- Índices para otimização de consultas
- Constraints (PK, FK, NOT NULL, UNIQUE)
- Procedures, functions e triggers, quando necessário

### Processo de Normalização

Para garantir a qualidade estrutural do banco de dados, aplicou-se o processo de normalização até a **Terceira Forma Normal (3FN)**, seguindo as etapas:

**Primeira Forma Normal (1FN):**
- Eliminação de grupos repetitivos
- Garantia de atomicidade dos atributos (cada campo contém apenas um valor)

**Segunda Forma Normal (2FN):**
- Remoção de dependências parciais
- Todos os atributos não-chave dependem integralmente da chave primária

**Terceira Forma Normal (3FN):**
- Eliminação de dependências transitivas
- Atributos não-chave dependem apenas da chave primária

Esse processo resultou em um modelo de dados mais consistente, reduzindo redundâncias e prevenindo problemas como inconsistência e anomalias de inserção, atualização e exclusão.

---

## 6. Testes

### 6.1 Visão Geral

**Teste Unitário**

Testes unitários visam validar a menor unidade de código (funções, componentes ou classes) de forma isolada, garantindo que as lógicas internas e regras de negócio estejam funcionando corretamente sem dependências externas.

**Teste de Integração**

Testes de integração verificam como diferentes módulos do sistema se comportam em conjunto, validando a comunicação e interação entre eles.

### 6.2 Processo de Testes

**Teste Unitário**

- **Automação:** Os testes são integrados ao CI/CD, rodando automaticamente a cada push e pull request para as branches `dev` e `main`.
- **Isolamento:** A unidade testada é isolada de dependências externas utilizando mocks.
- **Verificação:** Os resultados são comparados com os esperados. Em caso de falha, o pull request é bloqueado até a correção.

**Teste de Integração**

- **Automação:** Executado na pipeline CI/CD após a validação bem-sucedida dos testes unitários.
- **Validação de fluxo:** Executa processos completos em ambiente controlado que simula produção, verificando interfaces e integridade dos dados.
- **Bloqueio:** Falhas impedem o deploy em produção, garantindo que nenhuma funcionalidade prejudique outra já existente.

### 6.3 Ferramentas Utilizadas

A definição das ferramentas de testes e qualidade de código foi realizada de forma colaborativa pela equipe, considerando critérios como desempenho, compatibilidade com o stack e facilidade de manutenção.

Adotamos o **Jest** como principal framework de testes, devido à sua integração com TypeScript, suporte a mocks e execução rápida, e o **Pytest** para o back-end, pela sua simplicidade e flexibilidade. Para padronização do código, utilizamos **ESLint** e **Prettier**, com configurações definidas em conjunto. A automação de CI/CD é realizada com **GitHub Actions**, escolhido pela integração nativa com o repositório e facilidade de uso.

| Ferramenta | Finalidade | Contexto de uso |
|---|---|---|
| Jest | Testes automatizados Front-end | Unitários e integração com suporte a mocks e TypeScript |
| Pytest | Testes automatizados Back-end | Unitários e integração no servidor |
| GitHub Actions | Execução da pipeline CI/CD | Disparo automático a cada push/pull request |
| ESLint & Prettier | Padronização e qualidade de código | Lint e formatação automática no Front-end |

---

## 7. Stack de Gestão e Comunicação

O time opera com um conjunto enxuto de ferramentas escolhidas para maximizar visibilidade, rastreabilidade e agilidade de comunicação e processo.

### Jira — Gestão de Tasks e Backlog

Toda a gestão do backlog, das sprints e do progresso individual de tasks é centralizada no Jira, projeto Tecsus. Cada item do backlog é um PBI (Product Backlog Item) que se desdobra em User Stories e tasks técnicas com os seguintes atributos obrigatórios:

- ID único e rastreável — referenciado obrigatoriamente em branches e commits
- Descrição no formato User Story: como [perfil], quero [ação] para [objetivo]
- Critérios de aceitação mensuráveis e verificáveis
- Story points estimados via Planning Poker
- Sprint de origem e status atual (To Do / In Progress / In Review / Done)

### Estimativa por Fibonacci

A estimativa de esforço de cada task é realizada coletivamente, utilizando a escala Fibonacci como medida de complexidade relativa.

| 1 | 2 | 3 | 5 | 8 | 13 | 21 |
|---|---|---|---|---|---|---|
| Trivial | Simples | Fácil | Moderada | Complexa | Alta | Muito alta |

**Dinâmica de estimativa:**

- PO e Master apresentam as User Stories e seus critérios de aceitação
- É feita a leitura de todas as User Stories
- O time em conjunto avalia cada uma delas e define o nível de esforço

### Comunicação — Discord e WhatsApp

| Canal | Uso | Boas práticas |
|---|---|---|
| Discord | Dailies remotas, reuniões de sprint review, discussões técnicas estruturadas, revisões de código em voz | Canais separados por contexto (geral, dev, alertas). Mensagens técnicas com contexto suficiente para não gerar dúvida. |
| WhatsApp | Comunicação rápida e informal, avisos de impedimento urgente, alinhamentos fora do horário de trabalho | Impedimentos críticos comunicados em até 1h após identificados. Não substituir discussões técnicas que pertencem ao Discord ou Jira. |

### Documentação — GitHub Wiki

Toda a documentação técnica do projeto — arquitetura, modelo de dados, guias de configuração, decisões de design e processos de desenvolvimento — é mantida no GitHub Wiki do repositório `Inception-Fatec/api-4`. A wiki é tratada como parte do produto: atualizações de comportamento ou arquitetura que não chegam à documentação não são consideradas concluídas pelo DoD.

- Decisões arquiteturais documentadas com contexto e alternativas consideradas
- Guias de setup do ambiente atualizados a cada mudança de dependências
- Changelog de sprint mantido com as entregas de cada ciclo
- Documentação de API sincronizada com as rotas implementadas

---

## 8. Estrutura de Reuniões

O time opera com duas cerimônias regulares: a **Daily**, de alinhamento diário e curto, e a **Sprint Review**, de avaliação e planejamento ao final de cada ciclo. Ambas têm formato, duração e responsabilidades definidos para garantir objetividade e respeito ao tempo do time.

### Daily Stand-up

| Atributo | Definição |
|---|---|
| Duração máxima | 20 minutos — encerrada no tempo independente da pauta restante |
| Frequência | Diária, em todos os dias úteis da sprint |
| Local | Sala de aula (presencial) ou canal de voz no Discord (remoto) — a definição é flexível conforme a disponibilidade do time no dia |
| Organizador | Scrum Master — responsável por iniciar, mediar e encerrar a reunião dentro do tempo |
| Formato | Cada membro responde sequencialmente às três perguntas padrão, sem abrir debates — discussões pontuais são agendadas para depois da daily |

**Os três pontos obrigatórios de cada membro:**

| # | Ponto | Objetivo |
|---|---|---|
| 1 | O que eu fiz ontem | Mantém o time informado sobre o progresso real das tasks em andamento |
| 2 | O que eu vou fazer hoje | Sinaliza o foco do dia e permite que o time identifique dependências ou sobreposições |
| 3 | Há algum impedimento | Expõe bloqueios para que o Scrum Master atue imediatamente na remoção — ninguém fica travado em silêncio |

### Sprint Review

| Atributo | Definição |
|---|---|
| Duração | Distribuída ao longo da semana de encerramento da sprint — sem reunião única |
| Organizadores | Scrum Master e Product Owner em conjunto |
| Participação | Obrigatória para todos os membros do time — a Sprint Review é o principal momento de alinhamento coletivo do ciclo |
| Formato | Discussão aberta e estruturada — sem apresentações formais; o foco é na análise crítica do que foi entregue e no que vem a seguir |

**Pauta estruturada da Sprint Review:**

| Bloco | Descrição |
|---|---|
| Feedback do time | Cada membro compartilha sua percepção sobre a sprint: o que funcionou, o que foi difícil e o que poderia ter sido diferente. O objetivo é honestidade — não relatório. |
| Pontos de melhoria | O time mapeia coletivamente os gargalos técnicos, de processo e de comunicação identificados no ciclo. Cada ponto levantado gera uma ação concreta para a sprint seguinte. |
| Projeção de tasks | Com base na velocidade real da sprint encerrada, o time projeta a capacidade para o próximo ciclo e distribui as tasks do backlog priorizado. |
| Ajuste de entregas | Tasks não concluídas são reavaliadas: repriorização, redistribuição ou decomposição em itens menores. Nenhuma task é simplesmente descartada sem decisão coletiva. |
| Levantamento de novos requisitos | Espaço formal para que qualquer membro proponha novos requisitos identificados durante a sprint. Propostas são registradas no backlog e priorizadas pelo PO na sprint seguinte. |

---

## 9. Compromissos de Permanência

A participação na Inception implica a aceitação e o cumprimento integral das regras a seguir. Elas foram construídas coletivamente pelo time e representam os padrões mínimos de profissionalismo e colaboração esperados de cada membro.

### Sistema de Strikes

O descumprimento de qualquer regra abaixo gera um **strike formal**, registrado e comunicado ao membro envolvido. O acúmulo de **três strikes** resulta no desligamento do membro do time, independente do motivo ou da combinação de regras infringidas.

| # | Regra | Descrição e expectativa |
|---|---|---|
| 01 | Revisão e aprovação de Pull Requests | Todo Pull Request aberto por um membro do time deve ser revisado dentro do prazo definido na sprint. A aprovação de um PR é um ato de responsabilidade — quem aprova assume co-autoria sobre o que entra em produção. Revisões superficiais ou automáticas não são aceitas. |
| 02 | Presença nas reuniões do time | A participação nas Dailies e na Sprint Review é obrigatória. Ausências devem ser comunicadas ao Scrum Master ou PO. Ausências sem justificativa comprometem o alinhamento do time e geram strike. |
| 03 | Entrega contínua | Tasks assumidas na Sprint Planning são compromissos com o time, não metas pessoais. Evoluções devem ser visíveis no repositório de forma contínua — ausência de atualização por mais de 48h em uma task ativa requer justificativa. |
| 04 | Comunicação de dificuldades sem demora | Qualquer bloqueio técnico, de entendimento ou de disponibilidade deve ser comunicado ao time imediatamente — na Daily ou, se urgente, pelo canal de mensagens no WhatsApp. Permanecer travado em uma task sem sinalizar gera atraso coletivo. Pedir ajuda é profissionalismo, não fraqueza. |
| 05 | Atenção aos critérios de aceitação das tasks | Toda task é executada com base nos critérios de aceitação definidos no Jira e no escopo acordado na Sprint Planning. Entregas que não contemplam os critérios definidos não são consideradas concluídas pelo DoD e retornam para o membro responsável. Desvios de escopo devem ser discutidos com o time antes de serem implementados. |

### Aplicação do Sistema de Strikes

| Ocorrência | Status | Consequência |
|---|---|---|
| 1º Strike | Advertência formal | O Scrum Master comunica o strike ao membro de forma privada e registra a ocorrência. O time não é notificado publicamente. O membro tem ciência e assume o compromisso de correção. |
| 2º Strike | Advertência final | Strike comunicado ao membro e registrado formalmente. O Scrum Master e o PO avaliam se há necessidade de redistribuição de responsabilidades ou suporte adicional ao membro. Considerado ponto crítico de atenção. |
| 3º Strike | Desligamento | O membro é desligado do time, independente do contexto ou da combinação de regras infringidas. A decisão é comunicada pelo Scrum Master em conjunto com o PO. Não há margem para negociação após o terceiro strike. |
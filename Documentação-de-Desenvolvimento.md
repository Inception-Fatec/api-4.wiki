# ☁️ Sky Emperor - Sistema de Coleta de Dados de Estações Meteorológicas

# 1 - Criação das Tasks

A criação de tasks segue um processo coletivo, iniciado a partir das cerimônias do Scrum.

## 1.1 - Elicitação de Requisitos
O time realiza sessões de brainstorming para entender os objetivos estratégicos do projeto
e as necessidades dos stakeholders. Todos participam ativamente na formulação de perguntas
e na análise das respostas.

## 1.2 - Sprint Planning
Momento de definir o que será feito na sprint. O time discute o backlog, define critérios
de Definition of Ready (DoR) e Definition of Done (DoD), e estima esforços coletivamente.

## 1.3 - Daily Meetings
Breves alinhamentos diários onde cada pessoa compartilha: o que fez, o que vai fazer e se
há algum impedimento.

## 1.4 - Sprint Review
Ao final da sprint, o time valida as entregas juntos.
---

# 2 - Criação de Branches

| Branch       | Descrição                                                                                                                                |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **main**     | Contém a versão **estável** do produto, pronta para deploy em produção. Somente merges aprovados e testados são realizados nesta branch. |
| **dev**      | Branch de **desenvolvimento ativo**. É a base para criação de novas features e correções. Pode conter código instável.                   |
                  |
| **feature/** | Branches criadas a partir da `dev` para desenvolvimento de novas funcionalidades ou correções específicas.                               |

---

## 2.1 - Responsabilidade do Desenvolvedor

Durante o desenvolvimento, o responsável pela branch deve:

* Garantir que o código esteja funcional e testado localmente antes do push.
* Resolver conflitos e falhas de build ou testes.
* Realizar commits seguindo o padrão definido.
* Abrir um Pull Request para revisão antes do merge.

---

## 2.2 - Criação de Feature Branches

A criação de uma **feature branch** ocorre sempre a partir da branch `dev`.
O nome da branch deve seguir o padrão:

```
id-task-nome-da-task
```

### Exemplo:

```
scrum-45-ajuste-layout-dashboard
```

Essa convenção garante rastreabilidade direta entre o código e o item correspondente no board de tarefas.

---

## 2.3 - Branches de Correção (Fix)

Para correções, o padrão utilizado é semelhante, alterando o prefixo para `fix`:

```
fix-id-task-nome-da-task
```

### Exemplo:

```
fix-scrum-12-corrigir-validacao-login
```

Essas branches também são criadas a partir da `dev`, e após os testes, seguem o fluxo normal de merge (dev → main).

---

## 2.4 - Fluxo de Integração Entre Branches

O fluxo padrão de integração entre as branches segue esta ordem:

```
(feature → dev) → main
```

### Explicação do fluxo:

1. **Feature → Dev**:
   Ao concluir o desenvolvimento de uma feature ou correção, o desenvolvedor abre um Pull Request para a `dev`.
   Após revisão e aprovação, o código é integrado.

2. **Dev → Main**:
   Após a validação final, o código é promovido para a `main`, tornando-se a versão oficial de produção.

---

# 3 - Criação de Commits

Os padrões de commits a seguir devem ser aplicados durante o desenvolvimento ou correção de partes do sistema, **sempre fazendo referência à task ou demanda** do projeto.

O commit deve indicar claramente **o tipo de alteração**, **as tasks relacionadas** e **a descrição da entrega**, seguindo o formato abaixo.

---

## 3.1 - Padrão de Commits

```
<tipo>: #<id-task> <descrição da alteração> 
```

**Exemplo:**

```
feat: #scrum-56 Implementação dos repositórios usados nas operações com as tabelas de variações climáticas
```

---

## 3.2 - Tipos de Commit

| Tipo         | Quando utilizar                                                                                                       | Exemplo                                                                                                             |
| ------------ | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **feat**     | Quando há adição de um novo recurso ou funcionalidade no código                                                       | `feat: #scrum-56 Implementação dos repositórios usados nas operações com as tabelas de variações climáticas` |
| **fix**      | Quando há correção de um bug no código                                                                                | `fix: #scrum-56 Correção do componente de seleção de município`                                                         |
| **docs**     | Quando há atualização na documentação do projeto                                                                      | `docs: #scrum-45 Inclusão de diagrama de modelo de BD para a aplicação`                                                 |
| **style**    | Quando há mudanças de formatação que não afetam a lógica do código (indentção, espaçamento, nomes de variáveis, etc.) | `style: #scrum-56 Ajuste de nomes de variáveis para o padrão camelCase`                                      |
| **refactor** | Quando o código é refatorado sem alterar a funcionalidade                                                             | `refactor: #scrum-56 Reorganização das classes de serviço para melhorar a legibilidade`                                 |
| **test**     | Quando há adição ou modificação de testes automatizados                                                               | `test: #scrum-56 Adição de testes unitários para o módulo de autenticação`                                           |
| **chore**    | Quando há mudanças menores, rotineiras ou de configuração, que não impactam diretamente o código de produção          | `chore: #scrum-50 Atualização das dependências do projeto`                                                              |

---

# 4 - Criação de Pull Request

O Pull Request (PR) é uma etapa essencial do fluxo de desenvolvimento colaborativo, permitindo que o código desenvolvido em uma branch seja revisado e integrado ao repositório principal.
Este processo garante **qualidade**, **padronização** e **controle de alterações** dentro do projeto.

---

## 4.1 - Padrão de Título do Pull Request

O título do Pull Request deve seguir o formato:

```
<tipo>: #<id_task> <Descrição>
```

**Exemplo:**

```
feat: #123 implementar rota de autenticação
```

> O campo `<tipo>` deve corresponder ao tipo do commit (*feat*, *fix*, *docs*, *refactor*, *test*, *chore*, etc.).
> O `<id_task>` faz referência à task no gerenciador de demandas.
> A `<descrição>` deve ser breve, clara e indicar a entrega principal realizada.

---

## 4.2 - Revisão do Pull Request

** Peer Review (Revisão por Pares)**  
Iniciada assim que o PR é aberto. O desenvolvedor solicita a revisão técnica ao seu
parceiro de dupla, com foco na lógica da implementação e detecção precoce de bugs.
O feedback é dado diretamente no PR, de forma construtiva e específica.

# 5 - Processo de Finalização de Task

O processo de finalização de uma task garante que todas as etapas de desenvolvimento, revisão e validação sejam executadas de forma organizada e padronizada.

Seguir este fluxo assegura qualidade no código, rastreabilidade no Jira e integração fluida entre desenvolvedores e a equipe de qualidade (Q/A).

1. ****Finalização do Desenvolvimento:****

   Assim que o desenvolvedor concluir o desenvolvimento da task, ele deve realizar os commits finais seguindo o padrão definido e criar o ****Pull Request (PR)**** conforme as instruções do tópico 4.

2. ****Abertura do Pull Request:****

   O PR deve estar devidamente preenchido com o ****título****, ****descrição detalhada**** e ****checklist**** completo, garantindo que o código esteja atualizado com a branch `main` e que todos os testes tenham sido executados localmente.

3. ****Atualização no Jira:****

   Após abrir o PR, o desenvolvedor deve ****acessar o Jira**** e ****mover a task para o status de “Análise”****, indicando que a entrega está pronta para revisão.

4. **Revisão pela Dupla (Peer Review):**  
   O parceiro de dupla revisa o PR. Inconsistências são apontadas diretamente no PR para
   correção antes de seguir para o time.

5. ****Aprovação e Finalização:****

   Caso tudo esteja conforme o esperado, a ****Dupla aprovará o PR no repositório**** e ****alterará o status da task para “Finalizado” no Jira****.

   Se houver inconsistências, a task retornará para o desenvolvedor com observações de correção.

---

# 6- backlog

##  Backlog do Produto & Planejamento de Sprints

Abaixo estão as User Stories priorizadas e estimadas pelo time, divididas por Sprints para facilitar o acompanhamento das entregas.

| RF | Rank | Prioridade | User Story | Estimativa | Sprint |
| :---: | :---: | :---: | --- | :---: | :---: |
| **09** | 1 |  Alta | Como operador, quero efetuar login no sistema de forma segura para acessar as funcionalidades administrativas restritas. | 8 | **1** |
| **02** | 2 |  Alta | Como administrador, quero cadastrar novos administradores e operadores para descentralizar e auxiliar na gestão do sistema. | 5 | **1** |
| **01, 07** | 3 |  Alta | Como administrador, quero cadastrar ou remover estações meteorológicas para viabilizar a identificação e o registro dos dispositivos que enviarão dados ambientais. | 8 | **1** |
| **03** | 4 |  Alta | Como usuário, quero visualizar as estações meteorológicas cadastradas para acompanhar o status e a localização dos dispositivos de coleta ativos. | 3 | **1** |
| **02** | 5 |  Alta | Como operador, quero editar informações de estações meteorológicas para manter os dados cadastrais sempre atualizados e precisos. | 3 | **1** |
| **05** | 6 |  Média | Como operador, quero cadastrar regras de alertas meteorológicos para que o sistema monitore continuamente condições climáticas críticas estabelecidas. | 5 | **1** |
| **01** | 7 |  Média | Como usuário, quero receber dados enviados automaticamente pelas estações para armazenar as medições ambientais de forma persistente e escalável no banco de dados. | 13 | **2** |
| **04** | 8 |  Média | Como operador e usuário, quero visualizar dashboards interativos com gráficos para analisar e interpretar de forma clara as variações climáticas registradas pelas estações. | 8 | **2** |
| **04** | 9 |  Média | Como usuário, quero filtrar os dados meteorológicos por estação e período de tempo para focar minha análise em medições, eventos ou regiões específicas. | 5 | **2** |
| **05** | 10 |  Média | Como usuário, quero receber alertas visuais no sistema para ser notificado imediatamente quando ocorrerem condições meteorológicas extremas ou anormais. | 5 | **3** |
| **06** | 11 |  Média | Como operador, quero gerar relatórios meteorológicos consolidados para obter insights profundos e embasar tomadas de decisão sobre os dados coletados. | 13 | **3** |
| **08** | 12 |  Baixa | Como usuário público ou estudante, quero acessar guias e tutoriais educativos para compreender com facilidade o significado e o contexto de cada parâmetro meteorológico exibido no sistema. | 3 | **3** |
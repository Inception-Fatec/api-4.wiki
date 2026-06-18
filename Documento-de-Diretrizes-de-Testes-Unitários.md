# 📋 Diretrizes de Testes Unitários
 
> Documento de referência para a equipe de desenvolvimento
> Mantido e versionado pela equipe DevOps. Alterações devem ser aprovadas antes de entrar em vigor.

## 📌 1. Visão geral
 
Este documento define os padrões, ferramentas e critérios que a equipe de desenvolvimento deve seguir ao escrever e executar testes unitários no projeto. Foi elaborado pela equipe DevOps com o propósito de garantir consistência, rastreabilidade e qualidade ao longo do ciclo de entrega.
 
Testes unitários são de responsabilidade da equipe de desenvolvimento. O DevOps garante a infraestrutura de execução automática e define os critérios de aceitação. Contribuições que não estejam em conformidade com este documento serão **bloqueadas pelo pipeline** antes de atingir as branches protegidas.
 
---
 
## 👥 2. Escopo e Responsabilidades
 
| Atividade | Responsável |
|---|---|
| Definir padrões e ferramentas de teste | 🔧 DevOps |
| Configurar e manter o pipeline CI/CD | 🔧 DevOps |
| Definir critérios mínimos de cobertura | 🔧 DevOps |
| Escrever os testes unitários | 💻 Desenvolvimento |
| Manter os testes atualizados a cada alteração | 💻 Desenvolvimento |
| Corrigir falhas apontadas pelo pipeline | 💻 Desenvolvimento |
| Revisar testes antes de abrir Pull Request | 💻 Desenvolvimento |
 
---
 
## 🛠️ 3. Ferramentas Definidas pelo DevOps
 
As ferramentas abaixo foram selecionadas e homologadas pelo DevOps. **Não é permitido** o uso de outras bibliotecas de teste sem aprovação prévia.
 
| Camada | Ferramenta | Propósito |
|---|---|---|
| 🌐 Front-end (Next.js / TypeScript) | Jest | Testes unitários e mocks |
| 🐍 Back-end (Python) | Pytest | Testes unitários e fixtures |
| 🔀 Versionamento | GitHub | Controle de versões e branches |
| ⚙️ Pipeline CI/CD | GitHub Actions | Execução automática dos testes |
| ✨ Qualidade de código | ESLint + Prettier | Padronização e lint |
 
---
 
## 📖 4. Justificativa Técnica das Ferramentas
 
### 🃏 Jest — Testes Unitários Front-end
 
O Next.js é construído sobre o ecossistema React, e o Jest foi desenvolvido pelo Facebook especificamente para esse ambiente, vindo pré-configurado em projetos Next.js e eliminando trabalho de setup inicial. Com TypeScript, o Jest opera via `ts-jest` sem precisar compilar o projeto inteiro antes de rodar os testes, reduzindo o tempo de feedback durante o desenvolvimento. Seu suporte nativo a mocks é especialmente relevante para o front-end: é possível mockar rotas, módulos do servidor e chamadas de API sem dependência de um back-end em execução, mantendo os testes unitários verdadeiramente isolados.
 
### 🐍 Pytest — Testes Unitários Back-end
 
O Pytest é o padrão de mercado para projetos Python. Diferentemente do `unittest` (biblioteca padrão), não exige que os testes sejam escritos dentro de classes, reduzindo o boilerplate e tornando o código de teste mais legível. A justificativa técnica mais forte para sua escolha é o sistema de **fixtures**: permite configurar e reutilizar dados e dependências de teste de forma declarativa, fundamental para isolar o código de banco de dados e serviços externos, alinhado diretamente ao padrão de isolamento exigido neste documento.
 
### 🔀 GitHub + GitHub Actions — Versionamento e Pipeline CI/CD
 
O repositório do projeto já está no GitHub, tornando o GitHub Actions a escolha natural para CI/CD: a integração é nativa e não exige conexão com ferramentas externas como Jenkins ou CircleCI, que demandariam configuração de credenciais, webhooks e manutenção de infraestrutura separada. O modelo de configuração via arquivo YAML dentro do próprio repositório é uma vantagem técnica relevante: o pipeline vive junto com o código, é versionado da mesma forma, e qualquer alteração nele passa pelo mesmo processo de revisão via Pull Request que o código da aplicação, garantindo rastreabilidade total.
 
### ✨ ESLint + Prettier — Qualidade e Padronização de Código
 
As duas ferramentas têm funções distintas e complementares, o que justifica o uso conjunto. O ESLint analisa o código estaticamente buscando erros lógicos e más práticas específicas de TypeScript — com o plugin `@typescript-eslint`, captura erros de tipagem que nem sempre o compilador do TypeScript reporta durante o desenvolvimento, adicionando uma camada extra de validação antes dos testes executarem. O Prettier não analisa lógica: sua função é exclusivamente formatar o código de forma consistente entre todos os membros da equipe. Usar apenas um deles deixaria uma lacuna: o ESLint não garante formatação uniforme, e o Prettier não detecta problemas de código.
 
---
 
## ✅ 5. Padrões Obrigatórios de Escrita de Testes
 
Os itens a seguir são **exigências não negociáveis**. O pipeline rejeitará código que não os atenda. ⛔
 
### 🏷️ 5.1 Nomenclatura
 
O nome de cada teste deve deixar claro o que está sendo testado, qual a condição de entrada e qual o resultado esperado.
 
| Camada | Padrão de nome |
|---|---|
| Jest (Front-end) | `deve [resultado esperado] quando [condição]` |
| Pytest (Back-end) | `test_[funcao]_[condicao]_[resultado_esperado]` |
 
### 🔺 5.2 Estrutura AAA (Arrange, Act, Assert)
 
Todo teste deve seguir obrigatoriamente a estrutura AAA, garantindo legibilidade e facilidade de manutenção:
 
- 🔧 **Arrange** — configurar os dados de entrada, mocks e estado inicial.
- ▶️ **Act** — executar a função ou método sendo testado.
- ☑️ **Assert** — verificar se o resultado obtido corresponde ao resultado esperado.

### 🧪 5.3 Isolamento de Dependências
 
Testes unitários não devem fazer chamadas reais a banco de dados, APIs externas ou serviços de terceiros. Toda dependência externa deve ser substituída por mocks ou stubs utilizando os recursos nativos das ferramentas definidas:
 
- No Jest: `jest.fn()`, `jest.mock()` e `jest.spyOn()`.
- No Pytest: `unittest.mock.patch` ou a fixture `monkeypatch`.

### 📊 5.4 Cobertura Mínima Exigida
 
O pipeline bloqueará o merge caso a cobertura de testes esteja abaixo dos limiares definidos pela equipe DevOps:
 
| Camada | Cobertura Mínima |
|---|---|
| Front-end (Jest) | 70% |
| Back-end (Pytest) | 70% |
 
Esses valores são revisados semestralmente pelo DevOps e comunicados com antecedência.
 
#### 💡 5.4.1 Justificativa Técnica da Cobertura de 70%
 
O limiar de 70% não é arbitrário. Reflete uma análise de custo-benefício consolidada pela indústria de engenharia de software, baseada na relação entre esforço de escrita de testes e redução efetiva de risco.
 
**📉 O retorno diminui após 70%**
Os primeiros 70% de cobertura capturam a grande maioria dos bugs críticos, pois correspondem aos caminhos principais da lógica da aplicação. Os 20% restantes geralmente cobrem casos extremos, tratamento de erros raros e código defensivo. Escrever testes unitários para esses casos exige esforço desproporcionalmente alto em relação ao risco que representam, tornando o investimento de tempo tecnicamente injustificável nessa camada de testes.
 
**🛡️ Os 30% restantes não ficam desprotegidos**
O código fora da cobertura unitária tende a ser: tratamento de exceções que só ocorrem em falhas de infraestrutura, código de inicialização executado uma única vez, e condições de erro que dependem de estados muito específicos do sistema. Esses casos são validados por outras camadas do pipeline: testes de integração, revisão de código no Pull Request e validação em ambiente de homologação.
 
**⚠️ 100% de cobertura é tecnicamente enganoso**
Cobertura mede se uma linha foi executada durante os testes, não se o comportamento foi corretamente validado. É possível atingir 100% de cobertura com testes que não contêm nenhum assert útil. Perseguir 100% frequentemente leva a testes artificiais escritos apenas para "cobrir a linha", gerando falsa segurança, aumentando a carga de manutenção e reduzindo a qualidade geral da suíte de testes.
 
| Limiar | Problema Técnico |
|---|---|
| 🔴 Abaixo de 70% | Lógicas centrais de negócio podem ficar sem cobertura. Difícil justificar que 30% do código não tem validação automatizada. |
| 🟢 70% (adotado) | Ponto onde o custo marginal de escrever mais testes supera o benefício marginal, considerando as demais camadas de validação do pipeline. |
| 🟡 90% ou mais | Justificável apenas em sistemas críticos (financeiro, médico, segurança). Para este projeto, gera overhead de manutenção sem redução proporcional de risco. |
 
### 1️⃣ 5.5 Um Assert por Contexto
 
Cada bloco de teste deve verificar um único comportamento. Testes que validam múltiplos comportamentos distintos em um mesmo bloco dificultam a identificação de falhas e serão sinalizados em revisão de código.
 
---
 
## 🔄 6. Ciclo de Vida dos Testes — Quando e Como Criar
 
O teste é parte integrante da entrega, não uma etapa posterior a ela. O critério de pronto de qualquer task inclui, obrigatoriamente, o teste correspondente. Quando o Pull Request é aberto, código e teste já devem chegar juntos.
 
### ✨ Cenário 1 — Feature Nova
 
1. O desenvolvedor escreve o teste cobrindo o comportamento esperado da nova funcionalidade.
2. Código e teste devem chegar no mesmo Pull Request, não em entregas separadas.
3. O teste deve validar tanto o caminho principal (comportamento esperado) quanto os casos de erro previsíveis.

### ♻️ Cenário 2 — Modificação de Feature Existente
 
1. O teste existente deve ser atualizado para refletir o novo comportamento implementado.
2. Se um comportamento anterior foi removido, o teste correspondente também deve ser removido.
3. Não é permitido manter testes que validam comportamento que não existe mais no código.

### 🐛 Cenário 3 — Correção de Bug
 
1. Antes de corrigir o bug, o desenvolvedor deve criar um teste que o reproduza e que falhe.
2. A correção é então implementada até que o teste passe.
3. Esse teste permanece na suíte definitivamente, garantindo que o mesmo bug não retorne em alterações futuras.

### 👥 Cenário 4 — Múltiplos Desenvolvedores no Mesmo Arquivo
 
1. Cada desenvolvedor é responsável apenas pelos testes referentes ao que alterou em sua própria task.
2. Não é permitido alterar ou remover testes escritos por outro desenvolvedor sem justificativa documentada.
3. Conflitos entre testes são resolvidos no Pull Request da mesma forma que conflitos de código.

### 📌 Resumo por Cenário
 
| Cenário | Ação obrigatória |
|---|---|
| ✨ Feature nova | Criar teste cobrindo o comportamento esperado |
| ♻️ Modificação de feature | Atualizar o teste existente para refletir o novo comportamento |
| 🗑️ Remoção de comportamento | Remover o teste correspondente ao comportamento removido |
| 🐛 Correção de bug | Criar teste que reproduza o bug antes de corrigi-lo |
| 👥 Dois devs no mesmo arquivo | Cada dev atualiza apenas os testes da sua task |
 
---
 
## 🗂️ 7. Organização dos Arquivos de Teste
 
A localização dos arquivos de teste deve seguir as convenções abaixo para que o pipeline os localize corretamente:
 
| Camada | Localização esperada | Extensão |
|---|---|---|
| 🌐 Front-end | Dentro da pasta `__tests__` | `.test.ts` |
| 🐍 Back-end | Diretório `tests/` na raiz do projeto | `test_*.py` |
 
> ⚠️ Arquivos fora dessas convenções **não serão coletados automaticamente** pelo pipeline e os testes não serão executados.
 
---
 
## ⚙️ 8. Fluxo de Integração com o Pipeline CI/CD
 
O pipeline é gerenciado pelo DevOps via GitHub Actions e é acionado automaticamente.
 
| Evento | Ação do Pipeline |
|---|---|
| 📤 Push para qualquer branch | Executa testes unitários do escopo alterado |
| 🔀 Pull Request para `dev` ou `main` | Executa suíte completa de testes + verifica cobertura |
| 📉 Cobertura abaixo do mínimo | PR bloqueado automaticamente |
| ❌ Falha em qualquer teste | PR bloqueado — merge não é permitido |
| ✅ Todos os testes passam + cobertura OK | PR liberado para revisão humana |
 
Em caso de bloqueio, o desenvolvedor receberá o log detalhado de falhas diretamente na interface do GitHub. Não é necessário contato com o DevOps para interpretar os logs — eles são autoexplicativos. Dúvidas sobre a configuração do pipeline devem ser direcionadas ao DevOps.
 
---
 
## 🐛 9. Processo de Correção após Falha
 
Quando o pipeline identificar falha, o fluxo esperado é:
 
1. 📄 Ler o log de falha disponível na aba **Actions** do GitHub.
2. 🔍 Identificar o teste que falhou e a causa raiz apontada.
3. 🔧 Corrigir o código da aplicação ou o próprio teste, conforme o caso.
4. 📤 Realizar novo push — o pipeline será executado novamente automaticamente.
5. 🔁 Repetir o ciclo até que todos os testes passem.
> 🚫 Não é permitido desabilitar testes para contornar falhas. Caso um teste esteja desatualizado por mudança legítima de comportamento, ele deve ser **atualizado**, não removido.
 
---
 
## 📞 10. Contato com a Equipe DevOps
 
Acione o DevOps **exclusivamente** para os seguintes casos:
 
- ❓ Dúvidas sobre a configuração do Jest ou Pytest no projeto.
- 🚨 Erros de pipeline que não estejam relacionados ao código da aplicação.
- 📊 Solicitação de revisão dos limiares de cobertura.
- ➕ Necessidade de adicionar nova ferramenta ou biblioteca de teste.
Para os demais casos — especialmente falhas nos próprios testes ou baixa cobertura — a responsabilidade de correção é da **equipe de desenvolvimento**.
 
---
 
*📌 Este documento é mantido e versionado pela equipe DevOps. Alterações devem ser aprovadas antes de entrar em vigor.*
 
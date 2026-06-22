# 🗄️ Banco de Dados — Governança e Operação

## 📌 1. Visão Geral

O processo de DevOps de banco de dados tem como objetivo garantir a integridade, a disponibilidade e a rastreabilidade dos dados durante a evolução do sistema de monitoramento meteorológico.

A solução utiliza o MongoDB como camada de ingestão dos payloads brutos enviados pelas estações e o PostgreSQL como banco relacional responsável pelos dados processados, usuários, estações, parâmetros, medições e alertas. Um serviço de processamento em Node.js realiza a validação e a transferência entre essas estruturas.

A governança foi estruturada sobre quatro pilares:

- **Integridade:** uso de PKs, FKs, constraints e regras de unicidade no PostgreSQL;
- **Rastreabilidade:** versionamento do código no Git e auditoria das alterações SQL;
- **Segurança operacional:** backup, transação e validação para mudanças no schema;
- **Serviços gerenciados:** adoção planejada dos recursos nativos da AWS para backup, auditoria e monitoramento.

O banco foi construído e é atualizado diretamente no PostgreSQL. O Aurora PostgreSQL foi selecionado como evolução da arquitetura na AWS, disponibilizando recursos gerenciados de recuperação, auditoria, disponibilidade e monitoramento.

---

## 🏗️ 2. Arquitetura de Dados

| Componente | Tecnologia | Responsabilidade |
|---|---|---|
| Banco de ingestão | MongoDB 7 | Receber e desacoplar o payload bruto e variável das estações |
| Processamento | Serviço Node.js | Validar a estação, converter os valores e persistir os dados processados |
| Banco relacional atual | PostgreSQL | Armazenar usuários, estações, parâmetros, medições e alertas |
| Evolução na AWS | Aurora PostgreSQL | Oferecer compatibilidade com PostgreSQL e recursos gerenciados da AWS |
| Acesso aos dados | API Node.js | Consultar o PostgreSQL e entregar os dados ao front-end |

### 2.1 Fluxo de dados

1. O datalogger envia um payload contendo `uid`, `uxt` e os campos dos sensores instalados.
2. O MongoDB recebe o documento e atua como camada de ingestão e desacoplamento.
3. O serviço de processamento usa `uid` para localizar `stations.id_datalogger`.
4. Cada campo do sensor é associado a `parameter_types.json_name`.
5. O valor convertido é gravado em `measurements` no PostgreSQL.
6. Após a persistência relacional, o ciclo de processamento do documento bruto é concluído.
7. A API consulta o PostgreSQL; o front-end não acessa os bancos diretamente.

### 2.2 Diagrama de infraestrutura

<img width="506" height="512" alt="modelo" src="https://github.com/user-attachments/assets/24ce3c39-0c7d-4a52-b135-d35ca6e0f8a9" />

---

## 🧩 3. Modelo Relacional do PostgreSQL

O DDL da aplicação cria **11 tabelas**, organizadas nos domínios de usuários, estações, parâmetros, medições e alertas.

### 3.1 Descrição das tabelas

| Tabela | Responsabilidade | Regras principais |
|---|---|---|
| `users` | Contas, perfis e status dos usuários | PK em `id`; e-mail único; controle de primeiro acesso |
| `stations` | Identificação, localização e estado das estações | Nome e `id_datalogger` únicos |
| `groupings` | Agrupamentos lógicos de estações | Nome único |
| `station_groupings` | Associação N:N entre estações e agrupamentos | Par `id_grouping` + `id_station` único |
| `parameter_types` | Tipos, unidades e conversões dos sensores | `json_name` único; combinação de nome e símbolo única |
| `parameters` | Sensores disponíveis em cada estação | Par estação + tipo de parâmetro único |
| `measurements` | Histórico dos valores processados | Par parâmetro + data/hora único |
| `alerts` | Regras, operadores, limites e severidade | `CHECK` para severidade e operador |
| `alert_parameters` | Associação entre regras de alerta e parâmetros | FKs para `alerts` e `parameters` |
| `alert_logs` | Histórico dos alertas disparados | FKs para estação e parâmetro |
| `user_alerts` | Estado de leitura dos alertas por usuário | PK composta por usuário + log de alerta |

### 3.2 Integridade dos dados

O modelo utiliza:

- chaves primárias em todas as entidades;
- chaves estrangeiras para preservar os relacionamentos;
- `NOT NULL` nos campos obrigatórios;
- constraints `UNIQUE` para impedir duplicidades;
- constraints `CHECK` para restringir operadores e severidades;
- `UNIQUE (id_parameter, date_time)` em `measurements`, garantindo idempotência para uma leitura do mesmo parâmetro no mesmo instante.

### 3.3 Relacionamentos resumidos

| Origem | Destino | Tipo | Descrição |
|---|---|---|---|
| `users` | `user_alerts` | 1:N | Um usuário pode receber vários alertas |
| `stations` | `parameters` | 1:N | Uma estação possui vários parâmetros |
| `stations` | `station_groupings` | 1:N | Uma estação pode participar de vários agrupamentos |
| `groupings` | `station_groupings` | 1:N | Um agrupamento contém várias estações |
| `parameter_types` | `parameters` | 1:N | Um tipo pode ser utilizado por vários sensores |
| `parameters` | `measurements` | 1:N | Um parâmetro gera várias medições |
| `parameters` | `alert_parameters` | 1:N | Um parâmetro pode possuir várias regras associadas |
| `alerts` | `alert_parameters` | 1:N | Uma regra pode ser associada a vários parâmetros |
| `stations` | `alert_logs` | 1:N | Uma estação pode gerar vários registros de alerta |
| `parameters` | `alert_logs` | 1:N | Um parâmetro pode gerar vários registros de alerta |
| `alert_logs` | `user_alerts` | 1:N | Um alerta pode ser distribuído para vários usuários |

### 3.4 Diagrama entidade-relacionamento

<img width="1099" height="845" alt="Modelo do banco de dados" src="https://github.com/user-attachments/assets/f965ecd5-abd6-4bd0-839d-69cacb4e730c" />

O diagrama representa as cardinalidades implementadas pelas FKs do DDL. PKs, constraints e campos permanecem detalhados nas seções 3.1 e 3.2.

---

## 🔢 4. Compatibilidade entre Backend e Banco

Backend e banco são camadas técnicas diferentes, mas mantêm uma relação de compatibilidade:

| Camada | Referência técnica |
|---|---|
| Backend e serviços | Commits, branches, Pull Requests e histórico do GitHub |
| Engine atual do banco | PostgreSQL |
| Evolução AWS | Aurora PostgreSQL compatível com a estrutura relacional existente |
| Estrutura relacional | DDL aplicado diretamente no PostgreSQL |
| Infraestrutura AWS planejada | Auditoria administrativa disponível pelo AWS CloudTrail |

### 4.1 Atualizações sem impacto no banco

Uma atualização do backend não altera o banco quando continua utilizando as mesmas tabelas, colunas, tipos e relacionamentos. Refatorações, novas validações, logs e rotas baseadas na estrutura existente podem ser publicadas sem mudança de schema.

### 4.2 Atualizações com impacto estrutural

O PostgreSQL precisa ser atualizado quando uma entrega exige:

- criação ou remoção de tabela ou coluna;
- alteração de tipo de dado;
- criação ou alteração de FK, constraint ou índice;
- mudança em function ou trigger do PostgreSQL.

---

## 🚀 5. Atualização do Banco e Recursos AWS

As alterações estruturais são aplicadas diretamente no PostgreSQL. Com a evolução para Aurora PostgreSQL, a AWS disponibiliza recursos adicionais de recuperação, auditoria e observabilidade.

### 5.1 Fluxo operacional disponível com Aurora

| Etapa | Recurso |
|---|---|
| 1. Preservar o estado | Snapshot manual disponível no Aurora antes da alteração estrutural |
| 2. Garantir a recuperação | Backup contínuo e Point-in-Time Recovery disponíveis no Aurora |
| 3. Aplicar a alteração | Execução do SQL diretamente no PostgreSQL pela rede privada |
| 4. Acompanhar | Métricas e logs disponíveis no Amazon CloudWatch |
| 5. Auditar | Suporte disponível ao `pgAudit` e à exportação para o CloudWatch Logs |
| 6. Rastrear a infraestrutura | Histórico administrativo disponível no AWS CloudTrail |
| 7. Validar | Consultas ao catálogo do PostgreSQL e teste da funcionalidade dependente |

### 5.2 Segurança durante a execução

Sempre que os comandos forem compatíveis com transação, a alteração utiliza `BEGIN`, consultas de validação e `COMMIT`. Se a validação falhar, a transação utiliza `ROLLBACK`.

No cenário Aurora, alterações destrutivas podem utilizar snapshot anterior e recuperação gerenciada. Mudanças extensas podem ser acompanhadas pelas métricas do banco no CloudWatch.

---

## 🔍 6. Rastreabilidade das Alterações

A rastreabilidade do ambiente atual utiliza Git, Pull Requests e os logs do PostgreSQL. A evolução para Aurora acrescenta recursos nativos da AWS:

| Escopo | Registro |
|---|---|
| Código | Commit seguindo Conventional Commits |
| Revisão | Pull Request e aprovação por pares |
| Banco atual | Logs nativos do PostgreSQL |
| Auditoria no Aurora | Extensão `pgAudit` suportada pelo serviço |
| Centralização na AWS | Exportação disponível para o Amazon CloudWatch Logs |
| Infraestrutura AWS | Histórico administrativo disponível pelo AWS CloudTrail |
| Recuperação no Aurora | Backups, snapshots e pontos de restauração gerenciados |

O fluxo de branches permanece centralizado em `dev` e `main`. Alterações de aplicação são verificadas pela CI, enquanto os recursos de auditoria e observabilidade da AWS podem ampliar a rastreabilidade do banco e da infraestrutura após a evolução para Aurora.

---

## 🕵️ 7. Recursos de Auditoria Disponíveis na AWS

O Aurora PostgreSQL oferece suporte a recursos do PostgreSQL e da plataforma AWS para acompanhar alterações diretas:

| Camada | Recurso | Responsabilidade |
|---|---|---|
| Conta AWS | AWS CloudTrail | Disponibilizar o histórico das ações administrativas realizadas pelo console, CLI, SDK e APIs AWS |
| Banco | PostgreSQL/`pgAudit` | Permitir o registro de usuários, objetos e comandos auditados no Aurora PostgreSQL |
| Centralização | CloudWatch Logs | Receber, pesquisar e reter os logs publicados pelo banco |

O CloudTrail cobre ações na conta e nos recursos AWS. No cenário Aurora, os comandos SQL enviados por conexões ao PostgreSQL podem ser registrados pelos logs do banco e pelo `pgAudit`.

Quando utilizados, esses logs identificam usuário, horário, banco e objeto afetado por uma alteração auditada.

---

## 🧮 8. Inventário dos Bancos

### 8.1 PostgreSQL

O modelo relacional possui 11 tabelas de aplicação. A quantidade pode ser verificada diretamente pelo catálogo do PostgreSQL:

```sql
SELECT COUNT(*) AS total_tabelas
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE';
```

Para listar todas as tabelas:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;
```

### 8.2 MongoDB

A ingestão utiliza a coleção `datalogger_readings`. O inventário pode ser consultado pelo shell do MongoDB:

```javascript
db.getCollectionNames().sort()
```

---

## 💾 9. Recursos de Backup e Recuperação Disponíveis

O Aurora PostgreSQL fornece nativamente backup automático contínuo, restauração point-in-time e snapshots manuais. Esses recursos ficam disponíveis com a evolução da arquitetura para o serviço gerenciado.

| Recurso disponível | Aplicação na arquitetura futura |
|---|---|
| Backup automático contínuo | Recuperar o banco para um ponto dentro do período de retenção |
| Point-in-Time Recovery | Criar um cluster em um instante recuperável anterior ao incidente |
| Snapshot manual | Preservar um ponto de restauração antes de uma mudança estrutural |
| AWS Backup | Centralizar políticas e retenção dos backups AWS |

A AWS permite configurar a retenção automática do Aurora entre 1 e 35 dias. Snapshots manuais permanecem disponíveis até sua remoção explícita.

No MongoDB, o payload bruto permanece disponível durante a ingestão e o processamento. O PostgreSQL mantém o histórico relacional tratado utilizado pela API e pelas análises.

---

## 🔐 10. Segurança dos Dados

A estratégia de segurança utiliza controles da aplicação e prevê controles adicionais na arquitetura AWS:

- API como único ponto de acesso do front-end ao PostgreSQL;
- credenciais de banco armazenadas em variáveis protegidas do ambiente;
- usuário dedicado do MongoDB, limitado à database da aplicação;
- senhas dos usuários armazenadas com hash bcrypt;
- controle de perfis `ADMIN`, `OPERATOR` e `USER` na API;
- separação entre credenciais da aplicação e credenciais administrativas;
- TLS no tráfego MQTT e nas conexões HTTPS;
- bancos e serviços internos disponíveis em sub-redes privadas na arquitetura AWS.

Esse desenho impede o acesso direto do navegador aos bancos e reduz as permissões concedidas a cada componente.

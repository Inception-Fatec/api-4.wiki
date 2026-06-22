# Infraestrutura

## 1. Introdução
Este documento contém a estrutura física do projeto e as tomadas de decisão que levaram ao resultado final.

## 2. Modelo
<img width="506" height="512" alt="modelo" src="https://github.com/user-attachments/assets/24ce3c39-0c7d-4a52-b135-d35ca6e0f8a9" />


---

## 3. Pilares
Com o documento de requisitos enviado pela Tecsus e de conversas entre nosso PO e a Tecsus, conseguimos definir algumas obrigatoriedades e as métricas de uso do sistema, com isso definimos o que serão nossos pilares da infraestrutura.

* **AWS:** Foi solicitado pelo cliente que o deploy fosse feito na AWS especificamente no servidor de SP (sa-east-1).
* **Durabilidade dos Dados:** Os dados não podem ser apagados ou perdidos, uma parte valiosa do produto é a parte de relatórios onde o usuário pode comparar dados históricos.
* **Segurança dos dados:** Os dados coletados representam informações estratégicas da operação agrícola do cliente, exigindo mecanismos de proteção contra acesso não autorizado, vazamento e alteração indevida.
* **Alta Disponibilidade:** O sistema deve funcionar 24/7 e estar sempre disponível para o usuário acessar informações e receber alertas.
* **Local de implementação:** A solução deve operar em ambientes rurais sujeitos a limitações de conectividade, alta latência e interrupções temporárias de rede.
* **Dashboard:** deve ser implementado utilizando React.JS no frontend e Node.JS no backend.

---

## 4. Projeção de Crescimento
Junto a Tecsus foi definido uma previsão de uso e crescimento ano a ano. O sistema teria em seu primeiro ano 1000 usuários, com o pico de 100 usuários por hora (10%), isso com um crescimento de 10% ao ano e o sistema deve suportar até 5000 estações enviando dados. 24/7, segue abaixo a tabela de projeção.

| Ano | Usuários | Pico de acesso | Estações |
| --- | --- | --- | --- |
| 1 | 1.000 | 100 | 2.120 |
| 2 | 1.100 | 110 | 2.332 |
| 3 | 1.210 | 121 | 2.565 |
| 4 | 1.331 | 133 | 2.822 |
| 5 | 1.464 | 146 | 3.103 |
| 6 | 1.610 | 161 | 3.414 |
| 7 | 1.771 | 177 | 3.756 |
| 8 | 1.949 | 195 | 4.131 |
| 9 | 2.144 | 214 | 4.544 |
| 10 | 2.358 | 236 | 5.000 |

### 4.1 Volume de Telemetria Projetado

| Métrica | Valor |
| --- | --- |
| Estações máximas | 5.000 |
| Frequência de envio | 5 minutos |
| Leituras por hora | 60.000 |
| Leituras por dia | 1.440.000 |
| Leituras por ano | 525.600.000 |
| Leituras em 10 anos | 5.256.000.000 |

**Justificativa**
A projeção de volume de telemetria foi utilizada como base para todas as decisões arquitetônicas da plataforma. Embora o número de usuários simultâneos seja relativamente baixo, o volume acumulado de medições ao longo dos 10 anos de operação exige uma arquitetura preparada para escalabilidade, alta disponibilidade e retenção de longo prazo dos dados.

---

## 5. Decisões Arquiteturais

### 5.1 IoTs
Os IoTs devem coletar as medições a cada 5 minutos e garantir o envio para a próxima etapa: O pilar que guiou essa decisão foi o Local de implementação, com isso nossa solução de garantir que funcione em lugares com pouca infra estrutura de forma eficiente, optamos por ter acesso a internet, por ser uma conexão barata e de fácil acesso.

| Critério | ESP32 | ESP8266 | Arduino Uno | Raspberry Pi |
| --- | --- | --- | --- | --- |
| Preço unidade | R$ 30–60 | R$ 20–40 | R$ 45–90 | R$ 250–600+ |
| Wi-Fi nativo | Sim | Sim | Não | Sim |
| Armazenamento local | 4-16 MB | 1 MB | 1 MB | MicroSD |
| RAM | 520 KB | 128 KB | 2 KB | 1-16GB |
| CPU | Dual-Core 240 MHz | Single-Core 80 MHz | 16 MHz | Quad-Core 1.5 GHz |
| Consumo Ativo | 130 mA a 240 (Deep sleep 10~150 μA) | 70-250 mA | 45-55 mA | 1-6W |

**ESP32** foi nossa escolha final, por se destacar em alguns critérios. Já possui wi-fi nativo, tem um armazenamento local que nos permite guardar os dados em caso de instabilidade de conexão e tem um baixo consumo energético, principalmente em deep sleep, que se encaixa com o nosso cenário.

### 5.2 Protocolo MQTT
O protocolo de envio fica responsável por como vamos enviar os dados da estação para a próxima etapa. Foi guiada por dois pilares: Durabilidade dos Dados e Local de Implementação. Com isso foi definido como prioridade Consumo de banda, consumo energético, garantia de entrega e funcionamento com instabilidade de conexão.

| Critério | MQTT | HTTP REST | WebSocket |
| --- | --- | --- | --- |
| Modelo de comunicação | Publish/Subscribe | Request/Response | Conexão persistente |
| Transporte | TCP | TCP | TCP |
| Consumo de banda | Muito baixo | Alto | Médio |
| Consumo de energia | Muito baixo | Alto | Médio |
| Funciona bem com internet instável | Desenhado para esse cenário | Não | Não |
| Garantia de entrega | QoS 0/1/2 | Implementação própria | Implementação própria |
| Reenvio automático | Sim | Não | Não |

O MQTT foi o escolhido por se encaixar perfeitamente nesse cenário, consumo de banda e energia muito baixo, Possui overhead significativamente menor que HTTP, tem o protocolo de garantia de entrega QoS e tem reenvio automático. Optamos por adicionar o protocolo TLS ao MQTT para criptografar os dados enviados, dando mais segurança ao fluxo de dados.

### 5.3 Broker
Com a escolha do MQTT precisamos definir um broker para receber os dados enviados pelas estações.

| Critério | EMQX Cloud | AWS IoT Core | HiveMQ | Mosquitto |
| --- | --- | --- | --- | --- |
| MQTT nativo | Sim | Sim | Sim | Sim |
| Escalabilidade | Muito alta | Muito alta | Muito alta | Média |
| Gerenciado | Sim | Sim | Sim | Sim |
| Lock-in | Não | Sim | Não | Não |
| Portabilidade | Alta | Baixa | Alta | Alta |
| TLS | Sim | Sim | Sim | Sim |
| QoS 0/1/2 | Sim | Sim | Sim | Sim |
| Multi Cloud | Sim | Sim | Sim | Sim |

O principal fator de decisão foi a redução do lock-in tecnológico. EMQX e o AWS IoT Core empatam em quase tudo, mas pensando em um sistema que tem que poder ser adaptado para outra função a portabilidade pesou bastante na tomada de decisão. Para deixar claro sobre a exigência de usar a AWS o EMQX Cloud tem a option de usar o servidor da AWS.

### 5.4 Camada de Computação

| Critério | ECS Fargate | EC2 | EKS (Kubernetes) | Lambda |
| --- | --- | --- | --- | --- |
| Gerenciamento de servidores | Não | Sim | Parcial | Não |
| Deploy via container | Sim | Sim | Sim | Não nativo |
| Auto Scaling | Sim | Sim | Sim | Sim |
| Carga contínua (24/7) | Excelente | Excelente | Excelente | Ruim |
| Aplicações MQTT persistentes | Excelente | Excelente | Excelente | Ruim |

O ECS Fargate foi escolhido para executar os componentes Subscriber, Processor e MongoDB. A decisão foi guiada pelos pilares de Alta Disponibilidade, Escalabilidade e Simplicidade Operacional. Embora EC2 também ofereça Auto Scaling, sua utilização exigiria gerenciamento de sistema operacional, aplicação de patches de segurança, monitoramento da saúde das instâncias e planejamento de capacidade. O EKS (Kubernetes) oferece grande flexibilidade e escalabilidade, porém adiciona uma complexidade operacional que não se justifica para o tamanho atual da solução. Já o AWS Lambda não se mostrou adequado para aplicações com execução contínua e conexões persistentes, como o Subscriber MQTT. O ECS Fargate permite escalar horizontalmente através da criação automática de novas tasks conforme o volume de dados aumenta, sem necessidade de gerenciamento de servidores pela equipe.

### 5.5 Subscriber
O Subscriber é responsável por consumir as mensagens publicadas pelas estações no broker MQTT. Suas principais responsabilidades são:
* Receber os dados enviados pelas estações;
* Validar a estrutura básica do payload;
* Registrar logs de recebimento;
* Encaminhar os dados para a camada de staging.

O Subscriber foi desenvolvido como um serviço stateless executado em ECS Fargate, permitindo escalabilidade horizontal através da criação automática de novas tasks quando necessário. Essa abordagem garante que o aumento do volume de mensagens não gere indisponibilidade ou perda de dados.

### 5.6 Banco Não Relacional

| Critério | MongoDB | DynamoDB | Redis | Cassandra |
| --- | --- | --- | --- | --- |
| Armazena JSON nativamente | Sim | Sim | Não | Parcial |
| Flexibilidade de schema | Muito alta | Alta | Baixa | Média |
| Facilidade para payload bruto MQTT | Excelente | Boa | Regular | Boa |
| Escalabilidade | Alta | Muito alta | Alta | Muito alta |
| Persistência | Sim | Sim | Opcional | Sim |
| Adequado para staging temporário | Excelente | Bom | Regular | Bom |

**Decisão: MongoDB**
O MongoDB foi escolhido para armazenar temporariamente os dados brutos recebidos via MQTT. As medições chegam em formato JSON e ainda não passaram por validação ou normalização. Nesse estágio, podem existir campos adicionais, sensores não cadastrados ou estruturas que ainda não correspondem ao modelo relacional definitivo. O MongoDB oferece flexibilidade de esquema e armazenamento nativo de documentos JSON, permitindo armazenar os dados exatamente como foram recebidos. Após a etapa de processamento, validação e normalização, os dados são persistidos no banco relacional e removidos do MongoDB. Dessa forma, o MongoDB atua apenas como uma camada temporária de staging e desacoplamento entre ingestão e processamento. A alternativa mais forte seria o DynamoDB, porém a equipe optou por reduzir o lock-in tecnológico e manter maior portabilidade da solução.

### 5.7 Data Processor
O Data Processor é responsável por transformar os dados brutos recebidos das estações em informações estruturadas e prontas para armazenamento definitivo. Suas responsabilidades incluem:
* Validação de estações cadastradas;
* Validação dos sensores recebidos;
* Tratamento de inconsistências;
* Normalização dos dados;
* Conversão para o modelo relacional;
* Persistência no Aurora PostgreSQL;
* Remoção dos dados temporários armazenados no MongoDB.

Essa separação entre ingestão e processamento reduz o acoplamento entre os componentes e aumenta a capacidade de escalabilidade da plataforma.

### 5.8 Banco Relacional

| Critério | Aurora PostgreSQL ✅ | RDS PostgreSQL | MySQL |
| --- | --- | --- | --- |
| Compatibilidade SQL | Sim | Sim | Sim |
| Multi-AZ | Sim | Sim | Sim |
| Failover Automático | Muito rápido | Bom | Bom |
| Read Replicas | Sim | Sim | Sim |
| Escalabilidade de armazenamento | Automática | Limitada | Limitada |
| Backups automáticos | Sim | Sim | Sim |
| Point-in-Time Recovery | Sim | Sim | Sim |
| Complexidade de migração | Baixa | Muito baixa | Média |
| Adequado para relatórios e dashboards | Excelente | Excelente | Bom |

**Decisão: Aurora PostgreSQL**
O Aurora PostgreSQL foi escolhido como banco principal da plataforma. O sistema possui relacionamentos claros entre usuários, propriedades rurais, estações, sensores e medições. Além disso, existe a necessidade de armazenar dados históricos por longos períodos, gerar relatórios, realizar consultas complexas e garantir consistência das informações. O Aurora PostgreSQL combina todos os benefícios do PostgreSQL com recursos avançados de alta disponibilidade, escalabilidade e recuperação de desastres oferecidos pela AWS.

Entre os principais benefícios estão:
* Multi-AZ nativo;
* Failover automático;
* Backups automáticos;
* Point-in-Time Recovery;
* Escalabilidade automática de armazenamento;
* Compatibilidade total com PostgreSQL.

Considerando a projeção de até 5.000 estações enviando dados continuamente durante 10 anos, a robustez e durabilidade oferecidas pelo Aurora foram fatores determinantes para a escolha.

### 5.9 Dashboard

| Critério | CloudFront + WAF ✅ | ALB direto | S3/Frontend direto | CDN externa |
| --- | --- | --- | --- | --- |
| CDN/cache | Sim | Não | Parcial | Sim |
| HTTPS/TLS | Sim | Sim | Sim | Sim |
| Proteção DDoS | Sim, com AWS Shield padrão | Parcial | Parcial | Depende |
| WAF integrado | Sim | Sim | Não direto | Depende |
| Redução de latência | Alta | Baixa | Média | Alta |
| Proteção contra bots/regras | Sim | Limitado | Não | Depende |
| Integração AWS | Excelente | Excelente | Boa | Média |
| Ideal para Next.js/dashboard | Excelente | Regular | Bom | Bom |

**Decisão: CloudFront + WAF**
O Dashboard será disponibilizado através do Amazon CloudFront protegido pelo AWS WAF. Essa decisão foi guiada principalmente pelos pilares de Segurança, Alta Disponibilidade e Performance. O CloudFront atua como uma CDN global, reduzindo a latência de acesso dos usuários e diminuindo a carga sobre os serviços de origem. Além disso, a integração nativa com HTTPS/TLS garante a transmissão segura dos dados. O AWS WAF adiciona uma camada adicional de proteção contra ameaças comuns da internet, incluindo tentativas de exploração de vulnerabilidades, tráfego malicioso automatizado e ataques de negação de serviço. A combinação CloudFront + WAF permite que o dashboard seja distribuído de forma segura, escalável e resiliente, atendendo aos requisitos de disponibilidade definidos para o projeto.

---

## 6. Segurança de Rede
Todos os componentes críticos da aplicação foram posicionados em sub-redes privadas dentro de uma VPC da AWS.

Os seguintes componentes não possuem acesso direto à internet:
* Aurora PostgreSQL
* MongoDB
* Subscriber
* Data Processor

O acesso externo é permitido apenas para os componentes que precisam receber ou servir tráfego público:
* EMQX Cloud
* CloudFront
* WAF

Essa abordagem reduz significativamente a superfície de ataque da aplicação, impedindo que bancos de dados e serviços internos sejam acessados diretamente pela internet. Além disso, o tráfego entre os serviços ocorre através da rede privada da AWS, aumentando a segurança e reduzindo a exposição a ameaças externas.

---

## 7. Observabilidade e Monitoramento
Para monitoramento operacional da solução será utilizado o Amazon CloudWatch. O CloudWatch será responsável por coletar métricas, logs e eventos dos componentes da infraestrutura. Serão monitorados indicadores como:
* Uso de CPU;
* Consumo de memória;
* Quantidade de Tasks do ECS;
* Tempo de resposta da aplicação;
* Utilização do banco de dados;
* Erros de aplicação;
* Falhas de conexão MQTT;
* Taxa de mensagens processadas.

Os dados coletados serão utilizados tanto para acompanhamento operacional quanto para acionamento de alertas automáticos.

### 7.1 Alarmes Operacionais
Além da coleta de métricas, foram definidos alarmes para identificação antecipada de gargalos e degradação de desempenho. Os principais alarmes configurados são:
* CPU acima de 70%;
* Memória acima de 75%;
* Crescimento contínuo do backlog de processamento;
* Alta latência da API;
* Número elevado de conexões ao banco de dados;
* Falhas de conexão MQTT;
* Erros de aplicação.

Esses alarmes permitem atuação preventiva antes que o usuário perceba degradação do serviço.

---

## 8. Auto Scaling
O crescimento da plataforma será acompanhado através de políticas de Auto Scaling. Com base nas métricas coletadas pelo CloudWatch, a AWS poderá aumentar ou reduzir automaticamente a quantidade de recursos computacionais disponíveis.

Exemplos:
* Criação de novas Tasks do Subscriber;
* Criação de novas Tasks do Processor;
* Ajuste de capacidade dos serviços ECS;
* Escalabilidade do Aurora conforme necessidade.

Essa estratégia permite que a infraestrutura acompanhe o crescimento previsto para os próximos 10 anos sem necessidade de intervenção manual constante.

---

## 9. Resumo da Arquitetura
Pilares atendidos: Alta Disponibilidade e Crescimento Sustentável.

| Pilar | Solução |
| --- | --- |
| AWS | Todos os serviços hospedados em sa-east-1 |
| Durabilidade dos Dados | Aurora PostgreSQL + Backups + S3 |
| Segurança | TLS + WAF + VPC Privada |
| Alta Disponibilidade | Aurora Multi-AZ + ECS Fargate + CloudFront |
| Escalabilidade | ECS Auto Scaling + Aurora + EMQX |
| Conectividade Rural | ESP32 + MQTT + QoS |

---

## 10. Políticas de Auto Scaling

| Componente | Métrica monitorada | Escala quando | Ação |
| --- | --- | --- | --- |
| ECS Fargate — Subscriber | CPU | acima de 70% por 5 min | adiciona tasks |
| ECS Fargate — Subscriber | Memória | acima de 75% por 5 min | adiciona tasks |
| ECS Fargate — Processor | CPU | acima de 70% por 5 min | adiciona tasks |
| ECS Fargate — Processor | Fila / backlog | mensagens acumulando continuamente | adiciona tasks |
| MongoDB | CPU / memória / storage | acima de 70–80% | alerta para ajuste |
| Aurora PostgreSQL | CPU / conexões / IOPS | acima de 70–80% | alerta e ajuste de capacidade |
| API Backend | CPU / latência | CPU acima de 70% ou latência alta | adiciona tasks |

---

## 11. Custo Estimado

### 11.1 1º ano
<img width="512" height="172" alt="1" src="https://github.com/user-attachments/assets/90c693b0-ebdd-4e67-8f57-5d4db80b916c" />


### 11.2 10º ano
<img width="512" height="97" alt="2" src="https://github.com/user-attachments/assets/a0ef6a8a-b3c3-4e68-bc1e-2d8d8c17a63e" />


---

## 12. Conclusão
A arquitetura proposta foi construída para atender aos requisitos funcionais e não funcionais definidos pela Tecsus. A solução combina dispositivos IoT de baixo consumo energético, comunicação otimizada para ambientes com conectividade limitada, processamento escalável e armazenamento de longo prazo. A utilização de AWS, ECS Fargate, Aurora PostgreSQL, CloudFront e EMQX permite que a plataforma suporte o crescimento projetado para os próximos 10 anos, mantendo altos níveis de disponibilidade, segurança e durabilidade dos dados. Com capacidade para suportar até 5.000 estações IoT e mais de 5 bilhões de medições ao longo de sua vida útil, a arquitetura foi projetada para crescer de forma sustentável, reduzindo riscos operacionais e garantindo a continuidade do negócio.
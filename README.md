# AgendaFácil — Proposta de Arquitetura em Nuvem (AWS)

> **Projeto AV2 – Cloud Solution Challenge**  
> **Disciplina:** Arquitetura de Software e Computação em Nuvem  
> **Tema Escolhido:** Sistema de Agendamentos  
> **Data de Apresentação:** 07/12/2026

## Visão Geral

O **AgendaFácil** é uma proposta de arquitetura em nuvem baseada nos serviços da **Amazon Web Services (AWS)** para uma plataforma web de agendamentos voltada a clínicas, salões de beleza, barbearias e prestadores de serviços.

O foco deste projeto é o **planejamento, a modelagem arquitetural e a justificativa técnica** de uma infraestrutura escalável, segura e de alta disponibilidade — sem implantação ativa na AWS — capaz de suportar milhares de acessos simultâneos com elasticidade sob demanda.

---

## Problema e Solução Proposta

### O Gargalo Manual
Pequenos negócios que controlam agendas por WhatsApp, telefone ou planilhas enfrentam falhas operacionais críticas:
* **Conflitos de horário:** agendamentos duplicados (*double-booking*) geram atritos com clientes.
* **Cadeiras vazias (*no-show*):** falta de confirmação automatizada causa perda direta de receita.
* **Perda de histórico:** dados dispersos dificultam a fidelização e a gestão multi-profissional.
* **Lentidão nos horários de pico:** demora no atendimento afasta novos clientes e sobrecarrega a equipe.

### A Plataforma AgendaFácil
* **Portal do Cliente:** consulta de catálogo de serviços e preços, escolha direta do profissional desejado e bloqueio instantâneo de horário em tempo real.
* **Painel do Estabelecimento:** visão unificada de turnos, controle de disponibilidade por equipe e histórico centralizado de clientes.

---

## Diagrama de Arquitetura AWS

![Diagrama de Arquitetura AWS - AgendaFácil](docs/arquitetura-aws.png)

### Fluxo de Comunicação (Ponta a Ponta)

1. **Acesso e DNS:** O **Amazon Route 53** (serviço global) resolve o domínio oficial e o tráfego HTTPS do cliente entra na VPC através do **Internet Gateway** até o **Application Load Balancer**.
2. **Balanceamento:** O **Application Load Balancer (ALB)**, posicionado nas sub-redes públicas, distribui as requisições HTTP/HTTPS entre as instâncias da aplicação nas **Availability Zones A e B** com *health checks* automáticos.
3. **Processamento:** As instâncias **Amazon EC2** (gerenciadas por **Auto Scaling Group** em sub-redes privadas) processam as regras de negócio e autenticam o acesso a recursos AWS via **IAM Roles** temporárias.
4. **Persistência:** As reservas são gravadas com integridade transacional no **Amazon RDS PostgreSQL (Multi-AZ)** em sub-redes privadas de banco; imagens e arquivos estáticos são salvos no **Amazon S3** via **VPC Gateway Endpoint**.
5. **Telemetria:** O **Amazon CloudWatch** coleta logs e métricas de EC2 e RDS em tempo real para auditoria e disparo de alarmes.
6. **Resposta Rápida:** Ao detectar anomalias ou falhas críticas, os alarmes do CloudWatch acionam o **Amazon SNS**, notificando imediatamente os administradores via e-mail ou SMS.

---

## Serviços AWS e Justificativas Técnicas

A arquitetura contempla os **6 serviços mínimos obrigatórios** (Computação, Armazenamento, Banco de Dados, Rede, Segurança e Monitoramento) somados a **3 serviços complementares** para DNS, balanceamento e alertas:

| Serviço AWS | Categoria | Escopo | Obrigatório | Função e Justificativa Técnica |
| :--- | :--- | :--- | :---: | :--- |
| **Amazon VPC** | Rede | Regional | Sim | Segrega a rede em 3 camadas (sub-redes públicas, privadas de aplicação e privadas de banco), isolando aplicação e banco de dados da internet pública via *Security Groups*, *NACLs*, *NAT Gateway* e *VPC Gateway Endpoint*. |
| **Amazon EC2 + Auto Scaling** | Computação | Regional (VPC) | Sim | Garante controle total do ambiente de execução e elasticidade horizontal automática para absorver picos de agendamento (como sextas e sábados) sem superdimensionamento permanente. |
| **Amazon S3** | Armazenamento | Regional | Sim | Armazena fotos de serviços, perfis e arquivos estáticos com durabilidade de 99,999999999% (11 noves), desafogando os servidores EC2 e acessado de forma privada via *VPC Gateway Endpoint*. |
| **Amazon RDS PostgreSQL (Multi-AZ)** | Banco de Dados | Regional (VPC) | Sim | Escolhido sobre o DynamoDB por oferecer transações **ACID** e integridade relacional essenciais para impedir agendamentos duplicados (*double-booking*), com replicação síncrona e *failover* automático entre AZ A e AZ B. |
| **AWS IAM** | Segurança | Global | Sim | Controla permissões por meio de **IAM Roles** temporárias associadas às instâncias EC2, eliminando credenciais fixas (*hardcoded*) no código e aplicando o princípio do menor privilégio. |
| **Amazon CloudWatch** | Monitoramento | Regional | Sim | Centraliza métricas de infraestrutura (CPU, memória, latência, conexões) e logs de aplicação/banco em tempo real, permitindo auditoria contínua e automação de alarmes. |
| **Amazon Route 53** | Rede / DNS | Global | Adicional | Serviço de DNS gerenciado com alta disponibilidade (SLA de 100%) para roteamento confiável do domínio até o Application Load Balancer. |
| **Application Load Balancer (ALB)** | Rede / Balanceamento | Regional (VPC) | Adicional | Distribui o tráfego de camada 7 (HTTP/HTTPS) entre múltiplas AZs, realiza *health checks* e elimina pontos únicos de falha na entrada da aplicação. |
| **Amazon SNS** | Mensageria / Alertas | Regional | Adicional | Integra-se aos alarmes do CloudWatch para disparar notificações imediatas (e-mail/SMS) à equipe técnica em caso de incidentes ou degradação de desempenho. |

---

## Pilares de Resiliência e Segurança

* **Alta Disponibilidade (2 AZs):** Servidores EC2 e banco RDS replicados em duas Zonas de Disponibilidade distintas (*AZ A* e *AZ B*), garantindo continuidade operacional mesmo diante da falha de um data center físico.
* **Isolamento em 3 Camadas (VPC):** Apenas o ALB e o NAT Gateway residem em sub-redes públicas; a aplicação e o banco de dados permanecem inacessíveis diretamente pela internet.
* **Privilégio Mínimo (Zero Chaves Fixas):** Credenciais temporárias via *IAM Roles* protegem o acesso ao S3 e aos logs, reduzindo a superfície de ataque.

---

## Comparativo Técnico: Data Center Local vs. Nuvem AWS

| Critério | Data Center Local (On-Premises) | Nuvem AWS (Arquitetura AgendaFácil) |
| :--- | :--- | :--- |
| **Custos** | **CapEx elevado:** compra inicial de servidores, nobreak, climatização, links redundantes e espaço físico. | **OpEx sob demanda:** pagamento apenas pelos recursos efetivamente consumidos, sem investimento inicial pesado. |
| **Escalabilidade** | Compra, entrega e instalação física lentas; risco de capacidade ociosa fora dos picos. | Elasticidade automática horizontal via **EC2 Auto Scaling** conforme a variação de demanda. |
| **Disponibilidade e DR** | Redundância física, backups externos e recuperação de desastres (*Disaster Recovery*) complexos e onerosos. | **Multi-AZ nativo**, backups automatizados no RDS e facilidade de recuperação de desastres. |
| **Segurança** | Responsabilidade integral da equipe sobre segurança física, energia, rede e software. | **Modelo de Responsabilidade Compartilhada:** AWS protege a infraestrutura física e a equipe configura VPC, IAM e dados. |
| **Manutenção** | Equipe dedicada para troca de hardware, patches de infraestrutura e monitoramento físico. | Infraestrutura física, hipervisor e serviços gerenciados (RDS, S3, ALB) mantidos pela AWS. |
| **Armazenamento** | Limitado à capacidade física dos discos e storages adquiridos. | Expansão contínua e praticamente ilimitada no **Amazon S3** e escalável no **Amazon RDS**. |

### Análise Crítica
Para pequenos e médios estabelecimentos atendidos pelo AgendaFácil, manter um data center local com redundância equivalente (duas localidades físicas, geradores, balanceadores em alta disponibilidade e equipe 24/7) seria financeiramente inviável. A adoção da AWS transforma custos fixos de capital (**CapEx**) em despesas operacionais variáveis (**OpEx**), entregando resiliência corporativa desde o primeiro dia.

---

## Estrutura do Repositório

```text
agendafacil-aws-architecture/
├── docs/
│   ├── arquitetura-aws.png                 # Diagrama de arquitetura AWS (horizontal)
│   ├── arquitetura-aws.drawio              # Arquivo fonte editável do diagrama
│   └── AgendaFacil_Arquitetura_AWS.pptx    # Apresentação final do projeto
└── README.md                               # Documentação técnica do projeto
```

---

## Gestão do Projeto e Equipe

* **Quadro no Trello:** [Acessar Trello — Projeto AV2 AgendaFácil](https://trello.com/b/SEU-ID-AQUI/agendafacil-aws)

| Integrante | Papel / Responsabilidade Principal |
| :--- | :--- |
| **João Miguel Francisco de Souza** | Arquitetura AWS, revisão técnica do diagrama e documentação |
| **[Integrante 2]** | Definição do problema, escopo e solução proposta |
| **[Integrante 3]** | Modelagem de rede (VPC, Route 53, ALB, Sub-redes) |
| **[Integrante 4]** | Computação, armazenamento e banco de dados (EC2, S3, RDS) |
| **[Integrante 5]** | Segurança, monitoramento e comparativo técnico (IAM, CloudWatch, SNS) |
| **[Integrante 6]** | Gestão no Trello, apresentação `.pptx` e consolidação final |

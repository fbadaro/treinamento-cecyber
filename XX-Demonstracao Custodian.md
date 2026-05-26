# Cloud Custodian e Guardrails: Demonstração Prática
O que são guardrails e como o Cloud Custodian pode ser usado para garantir a conformidade e segurança em ambientes de nuvem.

## 2. Ferramenta Cloud Custodian

### Definição

Ferramenta de código aberto para gerenciamento de recursos em nuvem, com foco em:

- Aplicação de políticas de segurança e conformidade em tempo real.
- Gerenciamento de custos (desligamento de recursos fora do expediente).
- Coleta e eliminação de recursos não utilizados.

### Evolução

Integração com Terraform para garantir a conformidade antes do provisionamento (shift left security).

**Objetivo:** governança automatizada da infraestrutura.

## 3. Guardrails: Conceito e Aplicação

### O que são

Barreiras de proteção automatizadas que garantem o cumprimento de boas práticas e padrões de conformidade.

Atuam sem bloquear o trabalho dos desenvolvedores.

### Tipos

- **Event-based:** executados em tempo real com base em eventos (ex: criação de instância).
- **Time-based:** executados periodicamente para analisar o estado de recursos já existentes.

## 4. Arquitetura de Implantação

### Componentes AWS usados

- **CodePipeline:** orquestra o processo de distribuição dos guardrails.
- **CodeCommit:** armazena o código das políticas.
- **CodeBuild:** realiza o AssumeRole nas contas e distribui as Lambdas.
- **Lambdas:** executam os guardrails.

### Adjacências necessárias

- **EventBridge:** captura eventos como `RunInstances`.
- **IAM Roles:** permitem que a Lambda execute ações (ex: análise e remediação).

## 5. Exemplo Prático: EC2 com Imagem Não Homologada

### Item 2 da Baseline

- **Requisito:** somente Golden Images (homologadas e produtizadas) devem ser usadas em instâncias EC2.
- **Risco:** configurações inconsistentes, vulnerabilidades e aumento da superfície de ataque.
- **Tipo de controle:** detectivo, com ação automatizada.
- **Ferramenta de enforcement:** política EC2 Immediate Golden Images via Cloud Custodian.

### Demonstração

- Provisionamento de EC2 com AMI não produtizada.
- **Resultado:** instância foi automaticamente encerrada (shutdown -> terminated).

### Log de evento no CloudTrail

- `RunInstances`: evento de provisionamento.
- `TerminateInstances`: gerado pela Lambda para remediar.

Consulta à Lambda: identificação da função `custodian-*` e análise do padrão de evento.

## 6. Baseline de Segurança

### Definição

Conjunto de configurações mínimas (políticas e controles) que garantem segurança básica em ambientes de TI.

### Finalidade

- Reduzir vulnerabilidades.
- Assegurar conformidade com regulações.
- Criar base sólida para outras medidas de segurança.

### Componentes

- **Frameworks:** CIS Benchmark, NIST, ISO 27001, etc.
- **Diretrizes específicas por provedor:**
	- AWS Well-Architected (pilar de segurança).
	- Microsoft Azure Security Benchmark.
	- Google Cloud Security Foundations Blueprint.

## 7. Conclusão

- Guardrails são implementações práticas de políticas de segurança derivadas das baselines.
- Ferramentas como o Cloud Custodian permitem automação e conformidade contínua.
- Em caso de dúvida sobre o provisionamento seguro de um recurso, consultar a baseline da instituição é essencial.
# Qualis - Gerenciamento de Vulnerabilidades e Compliance Check

Explicar o processo de gerenciamento de vulnerabilidades e verificação de conformidade (compliance) no ambiente do banco, com foco no uso das ferramentas Qualys VMDR e RSA Archer (GRC).

## 2. Ferramentas Utilizadas

### Qualys VMDR
Utilizado para:

- Detecção e gerenciamento de vulnerabilidades (CVEs e QIDs).
- Realização de compliance check (verificação de configurações seguras).

### RSA Archer (GRC)

- Plataforma usada para correlação dos dados de vulnerabilidades com ativos e responsáveis.
- Controla acessos segregados por sigla/unidade.
- Consolida informações e permite ações estratégicas baseadas em políticas do banco.

## 3. Funcionamento do Qualys VMDR

### Acesso e Integração

- A maioria dos times não tem acesso direto ao Qualys.
- Os dados são correlacionados e visualizados via Archer, com associação a ativos e responsáveis.

### CVEs x QIDs

- **CVEs (Common Vulnerabilities and Exposures):** identificadores únicos para vulnerabilidades.
- **QIDs (Qualys ID):** agrupam múltiplos CVEs relacionados por:
	- Componente afetado.
	- Similaridade de características (ex: atualizações do Windows).

**Benefício:** gestão e remediação consolidadas.

**Exemplo prático:** um QID do Windows Server pode reunir 35 CVEs relacionados.

## 4. Importância dos QIDs sem CVE

Dados da Flashpoint indicam:

- 339 mil vulnerabilidades no VunDB.
- 101 mil (cerca de 30%) não possuem CVE.

**Risco:** ignorar essas vulnerabilidades pode comprometer a segurança.

O Qualys detecta e gera alertas mesmo sem CVE associado.

## 5. CWE x CVE

- **CWE (Common Weakness Enumeration):** falha estrutural no software (ex: buffer overflow).
- **CWE -> CVE:** uma falha nao corrigida durante o desenvolvimento (CWE) pode se tornar uma vulnerabilidade publicada (CVE) apos o lancamento.

## 6. Compliance Check e Configuração Segura

- Também realizado via Qualys VMDR.
- Avalia se os sistemas seguem boas práticas de segurança.
- Baseado em SIS Benchmarks e Baselines internos definidos pela GASE.

### Exemplos

#### No celular

- Atualização de segurança: CVE.
- Configuração segura: bloqueio por digital/Face ID.

#### No servidor

- Exemplo de configuração segura: desativar login root via SSH, bloquear USB.

## 7. Fluxo de Dados e Correlação

**Dados de vulnerabilidades e compliance -> Qualys -> Archer**

No Archer:

- Correlaciona com o CMDB para identificar o responsável por cada asset.
- Permite ações conforme diretrizes e políticas do banco.

## 8. Arquitetura do Qualys e Instalação de Agentes

- Qualys funciona com agentes instalados nos servidores e estações de trabalho.

Se a máquina não aparecer no Archer:

- O usuário deve solicitar instalação do agente Qualys.

Importante para scan pontual e para garantir visibilidade das vulnerabilidades.

## Conclusões Importantes

- A gestão de vulnerabilidades vai além do CVE.
- Compliance Check assegura conformidade com configurações seguras.
- O uso do Archer permite delegação de responsabilidades e rastreabilidade.
- A instalação e manutenção dos agentes Qualys é essencial para cobertura total.
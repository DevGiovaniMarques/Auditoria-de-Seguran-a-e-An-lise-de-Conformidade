# Auditoria Interna de Segurança - Botium Toys

## Sobre o Projeto

Este projeto simula uma auditoria interna de segurança da informação realizada para a empresa fictícia Botium Toys.

A auditoria foi conduzida com base nos princípios do NIST Cybersecurity Framework (NIST CSF), com o objetivo de identificar riscos, vulnerabilidades, falhas de conformidade e oportunidades de melhoria na postura de segurança da organização.

## Objetivos

* Identificar os ativos críticos da empresa;
* Avaliar os riscos existentes;
* Analisar os controles de segurança implementados;
* Verificar requisitos de conformidade;
* Elaborar recomendações para mitigação dos riscos identificados.

## Frameworks e Normas Utilizadas

* NIST Cybersecurity Framework (NIST CSF)
* PCI DSS
* GDPR

## Competências Demonstradas

* Gestão de Ativos
* Avaliação de Riscos
* Auditoria de Segurança
* Governança de TI
* Compliance
* Análise de Vulnerabilidades
* Elaboração de Relatórios Técnicos

# Avaliação de Riscos

## Descrição do Risco

Atualmente, existe uma gestão inadequada dos ativos. Além disso, a Botium Toys não possui todos os controles apropriados implementados e pode não estar totalmente em conformidade com as regulamentações e padrões dos Estados Unidos e internacionais.

---

## Melhores Práticas de Controle

A primeira das cinco funções do **Framework de Cibersegurança do NIST (NIST CSF)** é **Identificar (Identify)**.

A Botium Toys precisará dedicar recursos para identificar seus ativos de forma que possam ser gerenciados adequadamente.

### Ações Necessárias

- Classificar os ativos existentes;
- Determinar o impacto da perda desses ativos, incluindo sistemas;
- Avaliar os efeitos da perda desses ativos na continuidade dos negócios.

---

## Pontuação de Risco

| Critério | Valor |
|-----------|---------|
| Pontuação de Risco | 8/10 |
| Nível de Risco | Alto |

A pontuação foi considerada relativamente alta devido à ausência de controles adequados e à falta de aderência às melhores práticas de conformidade.

---

## Comentários Adicionais

O impacto potencial da perda de um ativo é considerado **médio**, pois o departamento de TI não possui um inventário preciso dos ativos que poderiam ser afetados.

O risco de perda de ativos ou aplicação de multas regulatórias é considerado **alto**, devido à ausência de controles essenciais e ao não cumprimento integral dos requisitos de conformidade voltados à proteção de dados críticos.

---

# Problemas Identificados

## 1. Controle de Acesso Excessivo

Todos os funcionários da Botium Toys possuem acesso aos dados armazenados internamente, incluindo:

- Dados de cartões de pagamento;
- Informações Pessoais Identificáveis (PII);
- Informações Pessoais Sensíveis (SPII).

**Risco:** Alto

---

## 2. Ausência de Criptografia

Não existe criptografia para proteger as informações de cartão de crédito dos clientes durante:

- Armazenamento;
- Processamento;
- Transmissão;
- Aceitação de pagamentos.

**Risco:** Alto

---

## 3. Falta de Princípio do Menor Privilégio

Não foram implementados controles baseados em:

- Menor Privilégio (*Least Privilege*);
- Segregação de Funções (*Separation of Duties*).

**Risco:** Alto

---

## 4. Controles Existentes de Integridade e Disponibilidade

O departamento de TI implementou controles para:

- Garantir a disponibilidade dos sistemas;
- Assegurar a integridade dos dados.

**Status:** Implementado

---

## 5. Firewall Configurado

A empresa possui um firewall configurado com regras de segurança apropriadas para controle de tráfego.

**Status:** Implementado

---

## 6. Antivírus Monitorado

Um software antivírus está instalado e é monitorado regularmente pelo departamento de TI.

**Status:** Implementado

---

## 7. Ausência de Sistema de Detecção de Intrusão (IDS)

A organização não possui um IDS para monitoramento e identificação de atividades suspeitas.

**Risco:** Médio

---

## 8. Ausência de Backup e Recuperação de Desastres

A empresa não possui:

- Backups dos dados críticos;
- Plano de Recuperação de Desastres (DRP).

**Risco:** Alto

---

## 9. Conformidade com GDPR

Existe um processo estabelecido para notificar clientes da União Europeia em até 72 horas após uma violação de dados.

**Status:** Implementado

---

## 10. Políticas de Privacidade

A empresa possui políticas, procedimentos e processos de privacidade documentados e aplicados aos funcionários.

**Status:** Implementado

---

## 11. Política de Senhas Fraca

Embora exista uma política de senhas, ela não atende aos padrões modernos de segurança.

### Requisitos atuais

- Pelo menos 8 caracteres;
- Combinação de letras;
- Pelo menos um número;
- Caracteres especiais.

Além disso, não existe um sistema centralizado para gerenciamento de senhas.

**Risco:** Médio

---

## 12. Gestão de Sistemas Legados

Os sistemas legados são monitorados e mantidos, porém:

- Não existe cronograma formal de manutenção;
- Os procedimentos de intervenção não estão claramente definidos.

**Risco:** Médio

---

# Controles Físicos Existentes

As instalações da Botium Toys incluem:

- Escritórios principais;
- Loja física;
- Depósito de produtos.

### Controles implementados

- ✅ Fechaduras adequadas;
- ✅ Sistema de vigilância por circuito fechado (CCTV);
- ✅ Sistema de detecção e prevenção de incêndio.

---

# Resumo Executivo

A análise identificou diversas deficiências relacionadas à gestão de ativos, controle de acesso, proteção de dados sensíveis e continuidade dos negócios.

Os riscos mais críticos estão relacionados a:

1. Ausência de criptografia para dados de pagamento;
2. Falta de controle de acesso baseado em menor privilégio;
3. Inexistência de backups;
4. Ausência de plano de recuperação de desastres;
5. Falta de um sistema de detecção de intrusão (IDS).

A organização apresenta uma postura de risco elevada (**8/10**) e necessita implementar controles adicionais para melhorar sua segurança e aderência aos requisitos de conformidade.

Baseados nas informações acima, agora eu fiz uma  auditoria de segurança preenchendo a lista de verificação de controles e conformidade.

# Lista de Verificação de Controles e Conformidade

Para preencher a lista de verificação de avaliação de controles, consulte as informações fornecidas no relatório de escopo, metas e avaliação de riscos. Para mais detalhes sobre cada controle, incluindo tipo e finalidade, consulte o documento de categorias de controle.

Em seguida, selecione "Sim" ou "Não" para responder à pergunta: **A Botium Toys possui atualmente este controle implementado?**

## Lista de verificação de avaliação de controles

|Sim|Não| Controle |
|---|---|----------|
|   | X | Menor Privilégio |
|   | X | Planos de recuperação de desastres |
| X |   | Políticas de senha |
|   | X | Separação de funções |
| X |   | Firewall |
|   | X | Sistema de detecção de intrusão (IDS) |
|   | X | Backups |
| X |   | Software antivírus |
| X |   | Monitoramento manual, manutenção e intervenção para sistemas legados |
|   | X | Criptografia |
|   | X | Sistema de gerenciamento de senhas |
| X |   | Fechaduras (escritórios, loja, armazém) |
| X |   | Vigilância por circuito fechado de televisão (CFTV) |
| X |   | Detecção/prevenção de incêndio (alarme, sistema de sprinklers, etc.) |

---

Para preencher a lista de verificação de conformidade, consulte as informações fornecidas no relatório de escopo, metas e avaliação de riscos. Para mais detalhes sobre cada regulamentação de conformidade, revise o material sobre controles, frameworks e conformidade.

Em seguida, selecione "Sim" ou "Não" para responder à pergunta: **A Botium Toys atualmente adere a esta boa prática de conformidade?**

# Lista de Verificação de Conformidade

## Padrão de Segurança de Dados da Indústria de Cartões de Pagamento (PCI DSS)

|Sim|Não| Boa Prática |
|---|---|------------|
|   | X | Somente usuários autorizados têm acesso às informações de cartão de crédito dos clientes. |
|   | X | As informações de cartão de crédito são armazenadas, aceitas, processadas e transmitidas internamente, em um ambiente seguro. |
|   | X | Implementar procedimentos de criptografia de dados para melhor proteger os pontos de contato e dados de transações com cartão de crédito. |
| X |   | Adotar políticas seguras de gerenciamento de senhas. |

---

## Regulamento Geral de Proteção de Dados (LGPD/GDPR)

|Sim|Não| Boa Prática |
|---|---|------------|
| X |   | Os dados dos clientes da U.E. são mantidos privados/seguros. |
| X |   | Há um plano para notificar os clientes da U.E. dentro de 72 horas caso seus dados sejam comprometidos/haja uma violação. |
|   | X | Garantir que os dados sejam devidamente classificados e inventariados. |
| X |   | Aplicar políticas, procedimentos e processos de privacidade para documentar e manter os dados adequadamente. |

---

## Controles de Sistema e Organizações (SOC Tipo 1 e SOC Tipo 2)

|Sim|Não| Boa Prática |
|---|---|------------|
| X |   | As políticas de acesso de usuários estão estabelecidas. |
|   | X | Dados sensíveis (PII/SPII) são confidenciais/privados. |
| X |   | A integridade dos dados garante que sejam consistentes, completos, precisos e validados. |
| X |   | Os dados estão disponíveis para os indivíduos autorizados a acessá-los. |

---

# Recomendações (Opcional)

Esta seção pode ser utilizada para fornecer um resumo de recomendações ao gerente de TI sobre quais controles e/ou boas práticas de conformidade a Botium Toys precisa implementar, com base no risco apresentado caso não sejam implementados em tempo hábil.

## 1. Implementação de Solução de Gerenciamento de Identidade e Acessos (IAM)

Recomenda-se a adoção de uma plataforma de **IAM (Identity and Access Management)** para aplicação do princípio de menor privilégio, garantindo que cada usuário possua acesso estritamente restrito aos recursos necessários ao desempenho de suas funções.

A solução deverá contemplar:

- Controle de acesso baseado em função (RBAC);
- Autenticação multifator (MFA);
- Sistema centralizado de gerenciamento de credenciais;
- Aplicação automática de políticas de senhas fortes;

Conforme recomendado pelas diretrizes do **NIST SP 800-63B**.

---

## 2. Estabelecimento de Política de Backup e Plano de Continuidade de Negócios

É necessária a implementação de uma estratégia de backup estruturada seguindo o modelo **3-2-1**, incluindo testes periódicos de restauração para validação da integridade dos dados.

Além disso, recomenda-se formalizar:

- Plano de Recuperação de Desastres (DRP);
- Plano de Continuidade de Negócios (BCP);

Definindo adequadamente:

- RTO (Recovery Time Objective);
- RPO (Recovery Point Objective);

Com base na criticidade dos sistemas.

---

## 3. Implantação de Infraestrutura de Monitoramento e Detecção de Ameaças (IDS/SIEM)

Recomenda-se a implantação de um **Sistema de Detecção de Intrusão (IDS)** baseado em rede (NIDS) para:

- Inspeção contínua do tráfego;
- Identificação de comportamentos anômalos;
- Geração de alertas em tempo real.

Adicionalmente, a implementação de uma solução **SIEM (Security Information and Event Management)** permitirá:

- Correlação centralizada de logs;
- Monitoramento de eventos de segurança;
- Detecção proativa de ameaças;
- Apoio a investigações forenses;
- Atendimento a requisitos de auditoria.

---

## 4. Adoção de Criptografia de Dados e Adequação ao PCI DSS

Considerando a exposição dos dados de cartões de pagamento, recomenda-se a implementação imediata de criptografia:

### Dados em trânsito

- TLS 1.2 ou superior

### Dados em repouso

- AES-256

Em conformidade com os requisitos do **PCI DSS (Payment Card Industry Data Security Standard)**.

Também é recomendada a implementação de:

- Ambiente segregado para processamento de dados de cartão (CDE - Cardholder Data Environment);
- Controle rigoroso de acesso;
- Tokenização de dados sensíveis;
- Registro de auditoria (Audit Trail) de todas as operações envolvendo dados de pagamento.

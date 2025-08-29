# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 29/08/2025  
**Empresa:** Farmácia Modelo LTDA  
**Responsável:** Vanessa Tavares

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Farmácia Modelo LTDA**, realizado por **Vanessa Tavares**.  
O objetivo do projeto foi elencar **3 serviços AWS**, com a finalidade de realizar **redução de custos imediatos em operações de farmácia**, otimizando o uso de recursos tecnológicos no setor.

---

## Descrição do Projeto

O projeto foi dividido em 3 etapas, cada uma com objetivos específicos focados em melhorar a infraestrutura digital de farmácias. A seguir, serão descritas as etapas do projeto:

### Etapa 1  
- **Ferramenta:** Amazon EC2  
- **Foco:** Substituição de servidores físicos por instâncias escaláveis na nuvem  
- **Caso de uso:**  
  As farmácias utilizavam servidores locais para seus sistemas de gestão. Com a migração para instâncias EC2, foi possível reduzir gastos com hardware, energia e manutenção, além de garantir maior disponibilidade e escalabilidade dos sistemas.

---

### Etapa 2  
- **Ferramenta:** Amazon S3 
- **Foco:** Armazenamento seguro e econômico de dados sensíveis  
- **Caso de uso:**  
  Arquivos como receitas digitalizadas, históricos de clientes e relatórios fiscais foram migrados para buckets S3, com políticas de lifecycle para arquivamento automático em classes de custo reduzido, como S3 Glacier. Isso gerou economia e aumentou a segurança da informação.

---

### Etapa 3  
- **Ferramenta:** AWS Lambda  
- **Foco:** Automatização de processos rotineiros sem necessidade de servidores  
- **Caso de uso:**  
  Funções Lambda foram implementadas para automatizar processos como envio de lembretes de medicação por e-mail/SMS, geração de relatórios de estoque semanal e atualizações de preços automatizadas. Isso eliminou a necessidade de scripts manuais e reduziu a carga operacional da equipe.

---

## Conclusão

A implementação de ferramentas na empresa **Farmácia Modelo LTDA** tem como esperado **a redução de custos imediatos, aumento da eficiência operacional e melhoria na produtividade**, especialmente no contexto das operações de farmácia.  
Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

---

## Anexos

### Guia de migração para EC2 em ambientes farmacêuticos  
Passo a passo resumido:  
1. Escolha da instância adequada (exemplo: t3.medium) conforme demanda.  
2. Configuração da VPC e grupos de segurança para proteger o ambiente.  
3. Implementação de backups automáticos via snapshots.  
4. Testes de migração e monitoramento inicial para otimização de custos.

---

### Políticas de segurança e armazenamento com S3  
- Ativação da criptografia AES-256 para proteção dos dados.  
- Definição de políticas de acesso restritas via AWS IAM para usuários e serviços.  
- Implementação de lifecycle policies para migração automática de dados antigos para S3 Glacier.  
- Adequação às normas da LGPD para garantir conformidade legal.

---

### Scripts e fluxos de automação com AWS Lambda  
- Desenvolvimento de funções para envio automático de lembretes de medicação por e-mail/SMS.  
- Automatização da geração de relatórios semanais de estoque com armazenamento em S3.  
- Atualizações automáticas de preços baseadas em regras pré-definidas, eliminando processos manuais.  
- Configuração de triggers (eventos) que disparam as funções Lambda de forma eficiente.

---

### Comparativo de custos antes e depois da implementação  
| Item                     | Antes (R$) | Depois (R$) | Redução (%) |
|--------------------------|------------|-------------|-------------|
| Servidores físicos       | 5.000,00   | -           | 100%        |
| Instâncias EC2           | -          | 1.200,00    | -           |
| Armazenamento local      | 800,00     | -           | 100%        |
| Armazenamento S3/Glacier | -          | 300,00      | -           |
| Operações manuais        | 2.000,00   | 500,00      | 75%         |
| **Total mensal**          | **7.800,00**| **2.000,00**| **74,36%**  |

---

**Assinatura do Responsável pelo Projeto:**  
Vanessa Tavares

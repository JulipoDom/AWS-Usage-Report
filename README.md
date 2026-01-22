# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 21/01/2006
**Empresa:** Abstergo Industries  
**Responsável:** Julio Domingos das Neves Neto

---

## Introdução

Este relatório apresenta o processo de implementação de serviços em nuvem na empresa **Abstergo Industries**, realizado por **Julio Domingos das Neves Neto**.  
O objetivo principal do projeto foi selecionar e implementar **três serviços da Amazon Web Services (AWS)** com foco na **redução imediata de custos operacionais**, mantendo a disponibilidade, a segurança e a eficiência dos sistemas da empresa.

A adoção de serviços gerenciados e boas práticas em nuvem permite otimizar recursos, reduzir desperdícios e pagar apenas pelo uso real da infraestrutura.

---

## Descrição do Projeto

O projeto de implementação foi dividido em **três etapas**, cada uma focada em um serviço AWS estratégico para a diminuição de custos.

---

### Etapa 1: Amazon EC2 Auto Scaling

- **Foco da ferramenta:**  
  Escalabilidade automática e otimização do uso de recursos computacionais.

- **Descrição do caso de uso:**  
  A empresa utilizava instâncias EC2 dimensionadas para picos de uso, o que gerava custos elevados mesmo em períodos de baixa demanda.  
  Com o **Amazon EC2 Auto Scaling**, foi configurado um grupo de instâncias que aumenta ou diminui automaticamente a quantidade de servidores conforme a demanda da aplicação.

- **Benefício para redução de custos:**  
  - Eliminação de instâncias ociosas  
  - Pagamento apenas pelos recursos utilizados  
  - Melhor aproveitamento da infraestrutura

---

### Etapa 2: Amazon S3 (Simple Storage Service)

- **Foco da ferramenta:**  
  Armazenamento de objetos com baixo custo e alta durabilidade.

- **Descrição do caso de uso:**  
  Arquivos estáticos, backups e logs que antes eram armazenados em servidores EC2 foram migrados para o **Amazon S3**.  
  Também foram configuradas políticas de ciclo de vida para mover dados antigos para classes de armazenamento mais baratas, como o **S3 Glacier**.

- **Benefício para redução de custos:**  
  - Redução do uso de armazenamento em EC2  
  - Custo menor por gigabyte armazenado  
  - Alta durabilidade sem necessidade de manutenção

---

### Etapa 3: Amazon RDS (Relational Database Service)

- **Foco da ferramenta:**  
  Gerenciamento de banco de dados relacional com redução de custos operacionais.

- **Descrição do caso de uso:**  
  Antes da implementação, os bancos de dados eram executados em instâncias EC2 com administração manual, exigindo alto esforço operacional.  
  Com a adoção do **Amazon RDS**, a empresa passou a utilizar um serviço totalmente gerenciado, com **backups automáticos**, **monitoramento**, **patches de segurança** e **dimensionamento adequado**.

- **Benefício para redução de custos:**  
  - Redução do esforço de administração  
  - Melhor dimensionamento de recursos  
  - Menor custo operacional e maior confiabilidade

---

## Conclusão

A implementação dos serviços **Amazon EC2 Auto Scaling**, **Amazon S3** e **Amazon RDS** na empresa **Abstergo Industries** tem como resultado esperado a **redução imediata de custos operacionais**, aliada ao aumento da eficiência e da confiabilidade da infraestrutura.

Recomenda-se a continuidade do uso dos serviços implementados e a avaliação de novas soluções AWS que possam otimizar ainda mais os processos da empresa.

---
**Assinatura do Responsável pelo Projeto:**  

Julio Domingos das Neves Neto.

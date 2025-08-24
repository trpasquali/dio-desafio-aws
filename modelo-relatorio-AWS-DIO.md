# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 15/08/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Tiago Roberto Pasquali  

---

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Tiago Roberto Pasquali**.  
O objetivo do projeto foi elencar **3 serviços AWS** que contribuíssem para a **diminuição de custos imediatos**, além de otimizar o uso de infraestrutura em nuvem, garantindo maior escalabilidade, segurança e eficiência.  

---

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos:  

### Etapa 1
- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)  
- **Foco da ferramenta:** Armazenamento escalável e de baixo custo  
- **Descrição de caso de uso:**  
  A empresa possuía alto custo de manutenção em servidores locais para armazenamento de dados históricos. Com o Amazon S3, foi possível migrar esses dados para a nuvem, pagando apenas pelo espaço realmente utilizado, além de ativar camadas de armazenamento (S3 Standard e S3 Glacier) para reduzir custos com arquivos acessados esporadicamente.  

---

### Etapa 2
- **Nome da ferramenta:** AWS Lambda  
- **Foco da ferramenta:** Computação serverless (execução de código sem provisionamento de servidores)  
- **Descrição de caso de uso:**  
  Alguns processos internos da empresa eram executados em servidores dedicados que ficavam ociosos durante grande parte do tempo. Com o AWS Lambda, esses processos passaram a ser executados **sob demanda**, eliminando custos com servidores sempre ligados. Essa automação reduziu o gasto de energia, manutenção e instâncias em nuvem que antes rodavam 24/7 sem necessidade.  

---

### Etapa 3
- **Nome da ferramenta:** Amazon RDS (Relational Database Service) com instâncias sob demanda  
- **Foco da ferramenta:** Banco de dados gerenciado, seguro e escalável  
- **Descrição de caso de uso:**  
  A empresa utilizava servidores locais para manter bancos de dados relacionais, o que exigia equipe para suporte, backup e monitoramento constante. Com o Amazon RDS, o banco de dados passou a ser gerenciado automaticamente, com escalabilidade horizontal e backups diários. Além disso, o uso de instâncias sob demanda permitiu reduzir custos em horários de baixa utilização, evitando pagamento por recursos não consumidos.  

---

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado a **redução de custos operacionais imediatos**, maior **eficiência no uso de recursos computacionais** e **aumento da produtividade** das equipes, que passaram a focar em atividades estratégicas em vez de tarefas repetitivas de manutenção.  

Recomenda-se a continuidade da utilização dos serviços implementados, bem como a busca por novas tecnologias AWS (como **CloudWatch** e **AWS Cost Explorer**) que possam melhorar ainda mais o gerenciamento de custos e a eficiência dos processos corporativos.  

---

## Anexos
- Guia de boas práticas de armazenamento AWS S3  
- Manual de implementação AWS Lambda  
- Planilha comparativa de custos locais x nuvem (pré e pós-migração)  
- Documentação oficial da AWS RDS  

---

**Assinatura do Responsável pelo Projeto:**  
**Tiago Roberto Pasquali**  

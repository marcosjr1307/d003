# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 22/01/2006
Empresa: Abstergo Industries 
Responsável: Marcos A. Mesquita Jr.

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Marcos Antonio Mesquita Junior; O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Amazon EC2 (Elastic Compute Cloud) com EC2 Autoscaling
- Fornecimento da quantidade de capacidade computacional necessária para processamento dos dados da indústria. 
- Em um contexto de uma empresa farmacêutica acontecem muitos picos de dados com modelgaem moleculares, analise de ensaios clínicos e outros processos internos, logo ao invés de ter um gasto muito maior montando uma infraestrutura de servidores própria que não é o viés profissional de uma indústria farmacêutica, compensa financeiramente alugar servidores. Esses servidores são instâncias da Amazon EC2, assim todos os dados serão salvos no modelo cloud. Para isso, a ferramenta Autoscaling analisa o tráfego de dados e quando ele acabar ela desliga o servidor, assim a empresa não paga por aquilo que ela não está usando.

Etapa 2: 
- Amazon S3(Simple Storage Service) com Intelligent-Tiering
- Armazenamento dos dados cruciais da empresa farmacêutica
- Dentro da empresa é crucial o armazenamento de enormes volumes de dados por anos, para compliance e regulação com órgãos oficias ANVISA/FDA, dessa maneira um serviço de armazenamento grande e seguro é fundamental. O Amazon S3 serve para armazenar esse grande volume de dados não estruturados, como imagens de microscopia, PDFs de relatórios clínicos, dados brutos e backups. O serviço de Intelligent-Tiering atua como um gerenciador, já que a muita das vezes a empresa não sabe qual dado é acessado com frequência, movendo os dados automaticamente entre camada de preço baseada no uso real, sem necessidade de uma intervenção humana.

Etapa 3: 
- Amazon RDS (Relational Database Service)
- Banco de dados relacional robusto para rastreabilidade de medicamentos e gestão de estoque
- O Amazon RDS é um serviço de banco de dados gerenciado (Serveless), ou seja, a própria AWS cuida das tarefas difíceis como backup, atualizações e segurança. No contexto da indústria farmacêutica, esses dados de medicamentos e estoque que precisam ser guardados para que seja feita a gestão deles pode ser feita através do serviço RDS, o que é muito mais vantajoso do que manter "on-primese" (localmente) todo esse montante de informação, afinal exigiria licenças caras e horas de profissionais especialistas nas tecnologias.



## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado reduzir o custo operacional com insfraestrutura, profissionais e também gastos desencessários com servidores, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.
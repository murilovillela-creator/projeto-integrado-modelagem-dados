# Relatório Técnico Documentado do Projeto Integrado
## 1. Identificação do Projeto
**Título do Projeto:** Modelagem de Dados e Inteligência de Negócios Aplicadas ao Processo Produtivo da Multiway Infra
**Período de Desenvolvimento:** 4º trimestre letivo de 2026
**Nome do Aluno:** Murilo Luís Villela Jeronimo
**RA:** 26000866
## 2. Introdução
A Multiway Infra atua na fabricação de peças metálicas por meio de um fluxo produtivo que envolve recebimento de pedidos, elaboração de projetos técnicos, programação CNC e execução de operações de produção. Nesse contexto, a dispersão das informações entre diferentes etapas dificulta a rastreabilidade das peças, o acompanhamento das ordens de produção e a geração de indicadores confiáveis para a gestão.
O projeto foi escolhido pela necessidade de centralizar e estruturar esses dados em um banco relacional, estabelecendo uma visão integrada do processo, desde o pedido do cliente até a fabricação final da peça. A solução proposta combina modelagem de dados, implementação em MySQL e preparação dos dados para análises no Power BI, apoiando o controle operacional e a tomada de decisão.
Assim, o trabalho apresenta a construção dos modelos conceitual, lógico e físico, a definição das principais entidades e regras de relacionamento e a proposição de indicadores de produção, desempenho comercial e eficiência operacional.
## 3. Objetivos
### 3.1 Objetivo Geral
Desenvolver uma solução de modelagem de dados capaz de organizar, integrar e disponibilizar informações do processo produtivo da Multiway Infra, garantindo rastreabilidade e fornecendo uma base confiável para análises gerenciais e dashboards de Business Intelligence.
### 3.2 Objetivos Específicos
- Levantar os requisitos de informação do fluxo produtivo da empresa;
- Identificar as entidades, os atributos e os relacionamentos necessários ao banco de dados;
- Elaborar os modelos conceitual, lógico e físico da solução;
- Implementar o esquema relacional em MySQL, com chaves primárias, chaves estrangeiras, restrições e índices;
- Inserir dados de teste para validar a integridade e o relacionamento entre as tabelas;
- Organizar uma base que permita rastrear pedidos, peças, projetos, programas CNC, ordens e operações de produção;
- Definir indicadores de desempenho para futura apresentação em dashboards no Power BI;
- Contribuir para a identificação de gargalos, perdas e oportunidades de melhoria no processo produtivo.
## 4. Fundamentação Teórica
### 4.1 Modelagem de Dados
A modelagem de dados representa, de forma estruturada, os elementos relevantes de um domínio de negócio e as relações existentes entre eles. O modelo conceitual descreve as entidades e os relacionamentos em nível de negócio; o modelo lógico transforma essa visão em tabelas, atributos e cardinalidades; e o modelo físico define a implementação no sistema gerenciador de banco de dados, incluindo tipos de dados, restrições, índices e comandos SQL.
### 4.2 Banco de Dados Relacional e Integridade
No modelo relacional, as informações são organizadas em tabelas conectadas por chaves. A chave primária identifica cada registro de forma exclusiva, enquanto a chave estrangeira estabelece a ligação entre tabelas. A integridade referencial impede vínculos inválidos e ajuda a manter a consistência dos dados. A normalização reduz redundâncias e anomalias de inserção, atualização e exclusão, tornando o banco mais organizado e confiável.
### 4.3 MySQL e Linguagem SQL
O MySQL foi utilizado como sistema gerenciador do banco de dados. A linguagem SQL permite criar a estrutura das tabelas, definir restrições, inserir dados e executar consultas. No projeto, os scripts contemplam a criação das entidades, seus relacionamentos e dados de teste, possibilitando verificar se o fluxo modelado atende às regras do processo produtivo.
### 4.4 Business Intelligence e Power BI
Business Intelligence reúne métodos e ferramentas que transformam dados operacionais em informações úteis para análise. O Power BI foi considerado como ferramenta de visualização dos indicadores, com potencial para apresentar produção por ordem, taxa de refugo, utilização de máquinas, desempenho operacional e volume de pedidos por cliente. A qualidade dessas análises depende de uma estrutura de dados consistente e de regras claras de cálculo.
## 5. Metodologia
O projeto foi desenvolvido individualmente, com abordagem aplicada e descritiva. O trabalho partiu da análise do processo produtivo da Multiway Infra e foi organizado nas seguintes etapas:
- Levantamento do problema e dos requisitos de informação do processo produtivo;
- Identificação das entidades e das regras de negócio;
- Construção do modelo conceitual e definição das cardinalidades;
- Conversão do modelo conceitual em modelo lógico relacional;
- Implementação do modelo físico em MySQL por meio de scripts SQL;
- Inserção de registros de teste e validação dos vínculos entre as tabelas;
- Definição dos indicadores e das possibilidades de análise no Power BI;
- Documentação dos resultados, benefícios, limitações e melhorias futuras.
As principais ferramentas consideradas no desenvolvimento foram o MySQL, para a implementação e consulta do banco de dados, e o Microsoft Power BI, para a futura criação dos painéis gerenciais. A validação foi baseada na coerência dos relacionamentos, na integridade referencial e na capacidade do modelo de representar o fluxo completo do pedido à produção.
## 6. Desenvolvimento
### 6.1 Planejamento e Levantamento de Requisitos
O planejamento inicial concentrou-se na identificação das informações necessárias para acompanhar o ciclo produtivo. Foram consideradas as áreas comercial, engenharia, programação CNC e produção. As regras levantadas indicam que um cliente pode realizar vários pedidos; cada pedido pode ter vários itens; cada item se relaciona a uma peça e gera uma ordem de produção; e cada ordem pode conter diversas operações executadas por operadores em máquinas.
### 6.2 Estrutura do Modelo de Dados
A solução foi estruturada com as seguintes entidades principais: Cliente, Pedido, Item_Pedido, Peça, Projeto, Projetista, Programa_CNC, Programador, Ordem_Produção, Operação_Produção, Máquina e Operador. Essa separação permite registrar responsabilidades, reduzir duplicidade de informações e preservar o histórico das etapas produtivas.
### 6.3 Relacionamentos Principais
- Cliente 1:N Pedido;
- Pedido 1:N Item_Pedido;
- Peça 1:N Item_Pedido;
- Peça 1:1 Projeto, conforme a regra adotada no escopo do projeto;
- Projetista 1:N Projeto;
- Projeto 1:N Programa_CNC;
- Programador 1:N Programa_CNC;
- Item_Pedido 1:1 Ordem_Produção, conforme a regra adotada no escopo do projeto;
- Ordem_Produção 1:N Operação_Produção;
- Máquina 1:N Operação_Produção;
- Operador 1:N Operação_Produção.
### 6.4 Implementação do Modelo Físico
O modelo físico foi implementado em MySQL com comandos de criação de tabelas, definição de chaves primárias e estrangeiras, restrições de integridade e índices. Também foram previstos dados para testes. Essa implementação fornece a base para consultas que relacionam clientes, pedidos, projetos e execução das operações de produção.
### 6.5 Indicadores Propostos
- Com base na estrutura criada, foram definidos indicadores para apoiar o acompanhamento gerencial. Nesta etapa, os indicadores compõem o escopo analítico proposto e podem ser implementados em dashboards após a conexão e o tratamento da base no Power BI.
- Produção: quantidade produzida por ordem, quantidade refugada, taxa de refugo, produção por operador e produção por máquina;
- Comercial: total de pedidos por cliente, quantidade de peças por cliente e clientes com maior volume de pedidos;
- Operacional: ordens concluídas, ordens em produção, tempo médio de execução, utilização das máquinas e eficiência operacional.
### 6.6 Testes e Validação
A validação prevista utiliza dados de teste para conferir a criação dos registros e os vínculos entre as tabelas. Os testes devem verificar, por exemplo, se um item de pedido está associado a um pedido e a uma peça existentes, se uma ordem de produção está vinculada ao item correto e se as operações registram máquina e operador válidos. Também devem ser executadas consultas de conferência para identificar registros órfãos, duplicidades indevidas e incompatibilidades de status.
## 7. Resultados Obtidos
O principal resultado foi a organização das informações do processo produtivo em uma estrutura relacional integrada. O modelo permite representar o caminho completo entre o cadastro do cliente, o pedido, a peça, o projeto técnico, a programação CNC, a ordem de produção e as operações executadas.
A implementação física em MySQL cria condições para armazenar os dados com maior consistência e rastreabilidade. A estrutura também permite consultas que apoiam o acompanhamento das ordens, a análise de produção por máquina ou operador e a identificação de perdas por refugo.
Como benefício esperado, a futura integração com o Power BI poderá substituir análises manuais e dispersas por painéis atualizados a partir de uma fonte estruturada. Entretanto, a qualidade dos indicadores dependerá da padronização dos cadastros, do preenchimento correto dos registros e da definição formal das regras de cálculo de cada KPI.
## 8. Dificuldades e Aprendizados
Um dos principais desafios foi traduzir um processo industrial em entidades e relacionamentos sem gerar duplicidade ou perda de informação. A definição das cardinalidades exigiu atenção, pois regras como a quantidade de projetos por peça, programas CNC por projeto e ordens por item podem variar conforme a prática real da empresa e devem ser confirmadas antes de uma implantação definitiva.
Outro desafio foi conciliar a estrutura transacional do banco com as necessidades analíticas do Power BI. O banco operacional deve preservar integridade e granularidade, enquanto os dashboards exigem medidas claras e dados preparados para análise. O desenvolvimento reforçou a importância de documentar regras de negócio, manter padrões de cadastro, validar chaves estrangeiras e testar os resultados das consultas antes de apresentar indicadores.
Como aprendizado, ficou evidente que uma boa solução de Business Intelligence começa na qualidade da modelagem e da coleta dos dados. A criação do banco não se limita às tabelas: envolve compreender o processo, definir responsabilidades e garantir que os registros representem corretamente a operação.
## 9. Considerações Finais
O projeto demonstrou a aplicação prática dos conceitos de modelagem de dados, banco de dados relacional e Business Intelligence em um cenário industrial. A solução proposta atende ao objetivo de centralizar as informações e estabelecer rastreabilidade desde o pedido do cliente até a execução das operações produtivas.
A estrutura desenvolvida pode apoiar o controle operacional e a geração de indicadores, desde que seja complementada por regras claras de atualização, validação dos cadastros e governança dos dados. Como melhorias futuras, recomenda-se confirmar as cardinalidades com os usuários do processo, definir dicionário de dados, criar perfis de acesso, registrar auditoria de alterações, automatizar cargas para o Power BI e desenvolver os dashboards com validação conjunta das áreas comercial, engenharia e produção.
O projeto também se relaciona ao ODS 9 - Indústria, Inovação e Infraestrutura, ao incentivar a digitalização da gestão industrial, e ao ODS 12 - Consumo e Produção Responsáveis, ao permitir maior acompanhamento de refugos, perdas e utilização de recursos.

O roadmap do Salic-ML é dividido em etapas que agrupam um conjunto de algoritmos, modelos e indicadores, as quais ocorrerão em paralelo ao processo de refinamento, que identificará se os indicadores e modelos fazem sentido do ponto de vista de negócio, e ao processo de homologação, que validará o sistema para em seguida colocá-lo em produção.


# Entregáveis
* Plano de integração
* Plano de entrega contínua
* Releases por etapas


# Etapas

## Etapa 1
Esta etapa visa (1) construir indicadores (features) que mensurem a complexidade financeira dos projetos culturais, e (2) estabelecer o processo de como estes indicadores são estudados, implementados e fornecidos para os técnicos do MinC.

### Indicadores de complexidade financeira
O indicador global de complexidade de um projeto cultural é uma medida multidimensional que analisa um projeto de forma relativa aos outros projetos no mesmo segmento cultural, com o propósito de avaliar o grau de "normalidade" daquele projeto frente aos projetos passados. Nesta primeira etapa, cada dimensão desta medida será composta de indicadores contemplando os aspectos de análise financeira do projeto:

* Indicadores de complexidade financeira
    * Medidas referentes à planilha orçamentária do projeto

Após a definição e extração dos indicadores, serão observados aspectos de refinamento, otimização do tempo de processamento e de calibração da classificação de complexidade. A classificação de complexidade será realizada por meio de algoritmos de detecção de anomalias (outlier detection).



## Etapa 2

Esta etapa visa (1) implementar o modelo arquitetural definitivo do sistema, (2) construir os demais indicadores (features) que mensurem a complexidade dos projetos culturais, e (3) identificar através destes indicadores os projetos que são similares entre si. A Etapa 2 também realizará um ciclo de refinamento dos módulos desenvolvidos na Etapa 1 e a extensão da análise de complexidade por produto cultural, no lugar de segmento cultural, nas dimensões em que for adequada tal alteração.

### Arquitetura
A etapa implementará o modelo arquitetural final para extração dos indicadores, treinamento dos algoritmos de ML sobre os indicadores, realização de inferência dos algoritmos e exibição dos resultados em interface gráfica. Esta arquitetura deverá permitir a incorporação futura dos demais indicadores e algoritmos, à medida que as etapas seguintes são executadas.

### Demais indicadores de complexidade
O indicador global de complexidade de um projeto cultural é uma medida multidimensional que agora, nesta etapa, passará a incluir novos indicadores contemplando os seguintes aspectos, para suporte ao técnico na fase de análise de resultados:

* Indicadores de complexidade por proponente
    * Histórico de problemas/diligências do proponente do projeto
* Indicadores de complexidade de serviços
    * Prestação de serviços tem variáveis diferentes de produtos culturais e indicadores deverão contemplar isso.
* Indicadores de complexidade dos fornecedores
    * Histórico de problemas/diligência dos fornecedores do projeto
* Indicador de complexidade temporal:
    * Medidas que quantifiquem a variação nas informações do projeto ao longo do tempo (itens da planilha, preços, comprovantes)

A classificação de complexidade continuará a ser realizada por meio de algoritmos de detecção de anomalias (outlier detection).

### Similaridade entre projetos
O indicador global de complexidade servirá como uma "assinatura" dos projetos culturais, de maneira que possam ser comparados entre si e, consequentemente, que projetos similares sejam descobertos. Nesta fase, pretende-se que o sistema ofereça ao técnico, antes de que ele analise os resultados de um determinado projeto, uma lista de projetos similares que já tenham sido analisados previamente.

Esta funcionalidade pretende oferecer uma "Jurisprudência" de análises ao técnico, elucidando diligências realizadas nos projetos similares já concluídos e permitindo uma futura categorização dos projetos concluídos entre "bem-sucedidos" e "insatisfatórios", com base no feedback do técnico.

## Etapa 3

Esta etapa visa (1) identificar comprovantes de pagamentos suspeitos, (2) construir uma medida de qualidade dos projetos culturais e (3) identificar mecanismos para auto-aprovação dos resultados de um projeto cultural.

### Comprovantes suspeitos
O sistema oferecerá um módulo para apresentação de comprovantes financeiros suspeitos, com base em
* amostragem estatística, 
* além do cruzamento das informações relativas a fornecedores problemáticos.

### Qualidade de projeto e auto-aprovação
* Com base na medida de complexidade multidimensional de um projeto e na classificação de projetos entre bem-sucedidos e insatisfatórios, pretende-se construir um indicador de qualidade do projeto cultural.
* Dada esta medida de qualidade, o sistema poderá indicar ao técnico uma sugestão de aprovação de resultados do projeto.


## Etapa 4

Terminada a entrega das funcionalidades do sistema com foco na etapa de análise de resultados, esta etapa visa utilizar as informações levantadas de projetos passados e a sua associação com a complexidade e qualidade para propor (1) sugestões de preenchimento dos dados do projeto ao proponente e (2) sugestões de segmento cultural em que o projeto cultural deve se enquadrar.

### Recomendação ao proponente
* Sugestão de inclusão de Itens e de preço médio para o item
* Comprovantes
### Categorização
* Sugestão de segmento cultural para o projeto


## Etapa 5
Esta etapa busca finalmente replicar os mecanismos de sugestão da etapa 4 à etapa de admissibilidade.
### Recomendação ao proponente
* Sugestão de inclusão de Itens e de preço médio para o item
* Comprovantes
### Categorização
* Sugestão de segmento cultural para o projeto

# Ciclo de Releases do SALIC ML

Propõe-se o seguinte conjunto de releases de **homologação** do sistema, contemplando as seguintes funcionalidades em cada uma:

## Release 1
* Contendo as funcionalidades descritas na Etapa 1
* Data da release: 10/9/2018

## Release 2
* Acréscimo das funcionalidades descritas na Etapa 2
* Data da release: 22/10/2018

## Release 3
* Acréscimo das funcionalidades descritas na Etapa 3
* Data da release: 10/12/2018

## Release 4
* Acréscimo das funcionalidades descritas na Etapa 4
* Data da release: 11/2/2019

## Release 5
* Acréscimo das funcionalidades descritas na Etapa 5
* Data da release: 15/4/2019




# Refinamento
1. Workshop + discussão
1. Rodar X Tempos
1. Voltamos - feedback - qualidade - backlog



# Homologação
1. Canal de comunicação
1. Ambiente
1. Plano de homologação
1. Plano de [Integração] SALIC
O roadmap do Salic-ML é dividido em etapas que agrupam um conjunto de algoritmos, modelos e indicadores, as quais ocorrerão em paralelo ao processo de refinamento, que identificará se os indicadores e modelos fazem sentido do ponto de vista de negócio, e ao processo de homologação, que validará o sistema para em seguida colocá-lo em produção.


# Entregáveis
* Plano de integração
* Plano de entrega contínua
* Etapa 1


# Etapas

## Etapa 1
Esta etapa visa (1) construir indicadores (features) que mensurem a complexidade dos projetos culturais, (2) identificar através destes indicadores os projetos que são similares entre si, (3) identificar comprovantes de pagamentos suspeitos e (4) estabelecer o processo de como estes indicadores são estudados, implementados e fornecidos para os técnicos do MinC.

### Indicadores de complexidade
O indicador global de complexidade de um projeto cultural é uma medida multidimensional que analisa um projeto de forma relativa aos outros projetos no mesmo segmento cultural, com o propósito de avaliar o grau de "normalidade" daquele projeto frente aos projetos passados. Cada dimensão desta medida será composta de indicadores contemplando os seguintes aspectos:

* Indicadores de complexidade financeira
    * Medidas referentes à planilha orçamentária do projeto
* Indicadores de complexidade por proponente
    * Histórico de problemas/diligências do proponente do projeto
* Indicadores de complexidade de serviços
    * Prestação de serviços tem variáveis diferentes de produtos culturais e indicadores deverão contemplar isso.
* Indicadores de complexidade dos fornecedores
    * Histórico de problemas/diligência dos fornecedores do projeto
* Indicador de complexidade temporal:
    * Medidas que quantifiquem a variação nas informações do projeto ao longo do tempo (itens da planilha, preços, comprovantes)

Após a definição e extração dos indicadores, serão observados aspectos de refinamento, otimização do tempo de processamento e de calibração da classificação de complexidade. A classificação de complexidade será realizada por meio de algoritmos de detecção de anomalias (outlier detection).


### Similaridade entre projetos
Os indicadores de complexidade de um projeto cultural servirão como uma "assinatura" do projeto, de maneira que possam ser comparados entre si e, consequentemente, projetos similares sejam descobertos. Nesta fase, pretende-se que o sistema ofereça ao técnico, antes de que ele analise os resultados de um determinado projeto, uma lista de projetos similares que já tenham sido analisados previamente.

Esta funcionalidade pretende oferecer uma "Jurisprudência" de análises ao técnico, elucidando diligências realizadas nos projetos similares já concluídos e permitindo uma futura categorização dos projetos concluídos entre "bem-sucedidos" e "insatisfatórios", com base no feedback do técnico.

### Comprovantes suspeitos
O sistema oferecerá um módulo para apresentação de comprovantes financeiros suspeitos, com base em
* amostragem estatística, 
* além do cruzamento das informações relativas a fornecedores problemáticos.

### Arquitetura
A primeira etapa implementará um modelo arquitetural completo para extração dos indicadores, treinamento dos algoritmos de ML sobre os indicadores, realização de inferência dos algoritmos e exibição dos resultados em interface gráfica. Esta arquitetura deverá permitir a incorporação futura de novos indicadores e algoritmos, à medida que as etapas seguintes são executadas.

## Etapa 2
Terminada a entrega das funcionalidades da Etapa 1, a Etapa 2 realizará um ciclo de refinamento dos módulos desenvolvidos e a extensão da análise de complexidade por produto cultural, no lugar de segmento cultural, nas dimensões em que for adequada tal alteração.

## Etapa 3
* Qualidade de projeto
    * Olhar para a complexidade e extrapolar a qualidade
    * Auto-aprovação de resultados


## Etapa 4
* Recomendação ao proponente
    * Itens, preço
    * Comprovantes
* Categorização


## Etapa 5
* Etapa de admissibilidade
* Recomendação ao proponente
    * Itens, preço
    * Comprovantes
* Categorização


# Refinamento
1. Workshop + discussão
1. Rodar X Tempos
1. Voltamos - feedback - qualidade - backlog



# Homologação
1. Canal de comunicação
1. Ambiente
1. Plano de homologação
1. Plano de [Integração] SALIC
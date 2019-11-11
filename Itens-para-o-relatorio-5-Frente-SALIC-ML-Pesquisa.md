O salic-ml é um projeto aberto que utiliza inteligência artificial para otimizar e automatizar o ciclo de vida de projetos culturais viabilizados pela Lei Rouanet e acompanhados pelo sistema Salic. O Projeto é dividido nas frentes de pesquisa, API e dataviz, responsáveis respectivamente pelo estudo dos dados do Salic e geração de métricas e indicadores (frente pesquisa), pela disponibilização das métricas e indicadores gerados pelo time de pesquisa através de uma API (frente API), e pela integração dos dados fornecidos por uma API à plataforma Salic (frente dataviz).

Abaixo são apresentadas as ações planejadas e realizadas por todas as três frentes do projeto entre os meses de outubro e dezembro de 2018.

# Ações planejadas

De acordo com o cronograma do Termo de Execução Descentralizada (TED), o projeto deve entregar o plano de entrega contínua e o relatório de monitoramento/melhoria das métricas dos projetos culturais. O projeto portanto...

# Ações Realizadas

## Entrega da 1a versão de produção da Ferramenta de Análise da Complexidade Financeira de um Projeto

A entrega da primeira versão se deu em torno de três pontos principais:

**1) Índice de complexidade financeira de um  projeto cultural - Ranking por projetos**

Nesta feature cada projeto é dado um número em porcentagem, de 0% a 100%, onde 100% quer dizer um projeto muito complexo (difícil) de ser analisado por um técnico, e um projeto 0% complexo quer dizer um projeto menos complexo de se analisar em relação a outros projetos de mesma área e segmento.

**2) Métricas/indicadores de complexidade financeira**

Haviam 8 indicadores implementados nesta entrega, além do índice de complexidade financeira. São eles: Número de itens orçamentários, Itens orçamentários fora do comum, Número de comprovantes de pagamento, Itens com preço acima da média, Valor total comprovado por projeto, Valor total captado por projeto e Projetos do Mesmo Proponente.

Em cada uma destas features os projetos eram categorizados como: dentro da normalidade, fora da normalidade e bastante fora da normalidade. Cada uma destas categorias apresentava uma representação distinta na interface gráfica (front-end).

**3) Recomendações de análise de itens orçamentários baseados em métricas/indicadores**

Esta recomendação de análise de itens estava evidente na feature de "Itens orçamentários fora do comum". Nesta feature eram apresentados itens incomuns que um projeto possuía, assim como itens comuns (em relação ao segmento do projeto) que o projeto não possuía. Ou seja, era apresentados os itens "estranhos" (fora do normal) do projeto, e também itens "normais" mas que o projeto não tinha.

## Reunião para homologação da Ferramenta de Análise da Complexidade Financeira de um Projeto

## Estudo e desenvolvimento de Ferramenta de Análise de Similaridade entre Projetos 

Iniciou-se o desenvolvimento de uma ferramenta que busca, dado um projeto cultural apto a ser analisado financeiramente, retornar um conjunto de projetos (já analisados) que sejam similares a este. O propósito é fornecer de forma fácil ao técnico as experiências passadas de análise em projetos parecidos. Para isto, desenhou-se um roadmap de construção da ferramenta, a qual inicia na definição do "estereótipo" de um projeto: um vetor contendo dados característicos como segmento, produto cultural principal, resumo do projeto, título, itens culturais, etc. Construído o vetor de características / estereótipo de um projeto, pode-se buscar os projetos mais similares entre si. Finalizou-se com a construção de protótipos, em notebook Python, que testam diferentes vetores de features dos projetos e calculam a similaridade entre eles, usando medidas de similaridade coerentes com os dados levantados. Estes protótipos darão base à ferramenta definitiva na API.


# Anexos

https://github.com/lappis-unb/salic-ml/wiki/Um-algoritmo-de-detec%C3%A7%C3%A3o-de-similaridade-de-projetos---Roadmap
https://github.com/lappis-unb/salic-ml/blob/master/notebooks/doing/projects_similarity_feature_engineering.ipynb
https://github.com/lappis-unb/salic-ml/blob/master/notebooks/report/textual_features.ipynb
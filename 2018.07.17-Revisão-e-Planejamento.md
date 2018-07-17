## O que foi feito?

- Mapeamento do ciclo de vida de projetos culturais
- Estudo das principais entidades do banco de dados do Salic
- Extração de estatísticas referentes a projetos culturais
- \[[link](https://github.com/lappis-unb/salic-ml/issues/26)\] Levantamento e validação de propostas de melhorias para o Salic
- \[[link](https://github.com/lappis-unb/salic-ml/issues/13)\] Adoção de uma estrutura de organização para o repositório:
	* Definição de uma estrutura de pastas e arquivos
	* Utilização do LFS para versionar arquivos de dados extraídos do Salic
- Implementação da primeira versão de algoritmos estatísticos/ML para:
	* \[[link](https://github.com/lappis-unb/salic-ml/issues/15)\]\[[link](https://github.com/lappis-unb/salic-ml/issues/35)\] Categorização e detecção de similaridade de projetos
	* \[[link](https://github.com/lappis-unb/salic-ml/issues/2)\] Detecção de anomalias de preços

## O que foi prometido?

\[[link](https://docs.google.com/presentation/d/1ozgRWOBKcxpWzjdXfZXBhb3NBseGxtK7co114T3kgzQ/edit#slide=id.g3c3693d4fb_0_0)\] Após a aprensentação das propostas de melhorias para o Salic junto ao MinC, foram prometidas as seguintes entregas:
- Sistema de informações de projetos na análise de resultados:
	* Indicadores de qualidade do projeto
	* Relação de projetos mais similares
	* Relação de comprovantes mais críticos e suspeitos
- Sistema de recomendações de projetos durante admissão/execução:
	* Sugestões de modificação da planilha orçamentária
	* Sugestões de acompanhamento do projeto

## Quais foram as dificuldades encontradas?

- Manter grandes quantidades de dados
- Validar hipóteses e soluções

## Metas e entregas

A segunda fase do Salic-ML teve início no dia 16 de julho de 2018. O trabalho dos próximos 12 meses da frente foi dividido em 7 entregas, a primeira e a última terão duração de um mês e as cinco intermediárias terão duração de dois meses. O grupo tem como meta para as primeiras 4 entregas a implementação de:

- Indicadores de qualidade do projeto
	* Complexidade financeira
	* Complexidade temporal
	* Complexidade de serviço
	* Complexidade de fornecedores
- Relação de similaridade entre projetos
- Relação de comprovantes mais suspeitos
- A API para fornecimento dos indicadores
- Telas do Salic com indicadores recebidos da API (para validar dados e API)

Para a primeira entrega, as metas selecionadas foram divididas em tarefas gerais, tarefas do grupo de ML, tarefas de arquitetura e API e tarefas de Front End. Abaixo são discutidas as metas para a primeira entrega.

#### Tarefas gerais

- Pesquisa, discução e documentação (sempre) de qual a melhor estratégia para organizar o desenvolvimento do Salic-ML: devemos colocar o estudo de ML e notebooks em um repositório e o backend de produção em outro ou tudo deve ficar em um único repositório?

#### Grupo de ML
Análise de complexidade financeira: quão típico financeiramente é um projeto com relação aos anteriores?
- \[[link](https://github.com/lappis-unb/salic-ml/issues/44)\] Separar dados relacionados à área financeira de um projeto em um dataset
- \[[link](https://github.com/lappis-unb/salic-ml/issues/45)\] Aplicar algoritmos de detecção de anomalias ao dataset de finanças e inspecionar os outliers
- \[[link](https://github.com/lappis-unb/salic-ml/issues/46)\] Aplicar algoritmos de clusterização ao dataset de finanças e inspecionar os clusters
- \[[link](https://github.com/lappis-unb/salic-ml/issues/47)\] Definir a regra de tradução das características de um projeto para uma medida de complexidade financeira
- \[[link](https://github.com/lappis-unb/salic-ml/issues/14)\] Adotar forma de disponibilizar para a comunidade os dados utilizados no ML

#### API
- Pesquisar e documentar um roteiro de utilização do Hypothesis Driven Development (HDD) com Continuous Deployment (CD)
- Desenhar a proposta de arquitetura
- Implementar versão inicial da API

#### Front End
- Propor aplicação prática no Salic dos indicadores recebidos a partir da API do Salic-ML

## Filosofia de trabalho

- Documentação é um critério de aceitação para todas as tarefas
- Alinhamento da equipe é fundamental para o sucesso do projeto

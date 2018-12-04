# Introdução

Implementar sistemas com modelos de aprendizado de máquina é sempre um desafio, o trabalho com os dados é o coração da aplicação e deve ter cuidados especiais. Cada situação tem suas peculiaridades e, no Salic-ML, não foi diferente. Com o escopo definido ao redor do mundo da lei Rouanet, a aplicação tinha como objetivo agilizar processos pelos quais um projeto cultural deveria passar caso se candidatasse ao incentivo fiscal.

O uso de aprendizado de máquina e técnicas estatísticas nos dados disponibilizados pelo Ministério da Cultura permitia calcular métricas que serviam como indicadores de possíveis anormalidades de um projeto, aumentando a rapidez na busca de eventuais problemas.

# Ciência de dados

Assim como grande parte das equipes envolvidas na área, Jupyter Notebooks foram utilizados para o trabalho de ciência de dados. O versionamento era feito por meio do Git e toda a organização das tarefas era feita por issues. Todos os dados eram coletados diretamente do banco de dados fornecido pelo MinC. Os cientistas geravam arquivos "csv" e os consumiam nos notebooks.

# Arquitetura

Em um determinado momento, decidiu-se que era a hora de transformarmos todos os resultados obtidos até então em um produto consumível pelos técnicos. Por conta do tempo e do escopo definido, a arquitetura inicial envolvia apenas uma aplicação, com fundação no *framework web Python Django*. A chamamos de [**salic-ml-web**](https://github.com/lappis-unb/salic-ml-web). Os algoritmos *core* e todo o trabalho de análise de dados era feito em um pacote *Python* que chamamos de [**salic-ml**](https://pypi.org/project/salic-ml/0.0.6/). Dada a divisão inicial da equipe em duas frentes, "Equipe ml" e "Equipe ml produto", os trabalhos tinham o seguinte fluxo:

1. "Equipe ml" implementava, no *salic-ml*, o código do algoritmo necessário para calcular uma determinada métrica.
2. "Equipe ml produto" preocupava-se em:
    1. Atualizar, no *salic-ml-web*, a versão utilizada do *salic-ml* para permitir o uso da interface recém implementada.
    3. Mostrar os resultados da métrica em um *front-end* acessível pelos técnicos do MinC.

Dado o cascateamento do processo, técnicas de DevOps foram utilizadas para otimizar o tempo de desenvolvimento de ambos os projetos. Integração e *deploy* contínuos permitiam encontrar problemas mais cedo e, consequentemente, corrigí-los o quanto antes. Para encapsularmos o ambiente de operação e as dependências da aplicação, utilizamos o Docker, facilitando as diversas atualizações do *salic-ml*. Dada a facilidade de se versionar e as diversas configurações de ambiente, utilizamos, também, o Docker Compose.

Nesta primeira etapa dos trabalhos, a estratégia mais rápida para disponibilizarmos os dados para os algoritmos de análise era salvá-los em *csv's* e colocarmos em uma pasta específica onde o *salic-ml* pudesse consumí-los. Os cientistas de dados já possuíam os csv's, gerados a partir de *queries* no banco de dados, utilizados para a validação dos algoritmos nos notebooks e, portanto, decidiu-se que exigiria menos esforço e menos tempo. Como os pacotes *Python* são salvos em uma pasta específica do sistema, mapeou-se um volume Docker de uma pasta do projeto para o caminho específico do pacote dentro do contâiner. Neste momento, iniciou-se, de forma silenciosa, um dos nossos maiores problemas: como manter, versionar e consumir diversos csv's representando várias tabelas do banco?
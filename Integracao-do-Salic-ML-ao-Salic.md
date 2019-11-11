O Salic-ML é uma API que apresenta os indicadores de qualidade dos projetos do Salic obtendo os dados dos projetos do Salic através do Salic-API, esses dados são processados por algoritmos de aprendizado de máquina e o resultado do processamento é armazenado para gerar os indicadores de cada projeto, então quando o Salic fizer uma requisição informando o projeto ao Salic-ML, é retornado para o Salic os indicadores do projeto.

A figura a baixo apresenta o fluxo de dados entorno do Salic-ML, onde já se leva em consideração que outras aplicações podem usar o Salic-ML, como por exemplo, a aplicação de visualização de dados do Salic.

![salic-ml](https://user-images.githubusercontent.com/3257415/43797439-c26e4728-9a5d-11e8-8ae1-680c2081b330.png)

![salic-ml](https://user-images.githubusercontent.com/3257415/43797863-291aca7c-9a5f-11e8-907d-a6ed7301f4a2.png)
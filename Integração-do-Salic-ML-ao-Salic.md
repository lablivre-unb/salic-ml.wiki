O Salic-ML é uma API que apresenta os indicadores de qualidade dos projetos do Salic. O Salic-ML obtém os dados dos projetos do Salic através do Salic-API, esses dados são processados por algoritmos de aprendizado de máquina e o resultado do processamento é armazenado para gerar os indicadores de cada projeto, então quando o Salic fizer uma requisição informando o projeto ao Salic-ML, é retornado para o Salic os indicadores do projeto.

A figura a baixo apresenta o fluxo de dados entorno do Salic-ML, onde já se leva em consideração que outras aplicações podem usar o Salic-ML, como por exemplo, a aplicação de visualização de dados do Salic.

![salic-ml](https://user-images.githubusercontent.com/3257415/43781598-a4148230-9a33-11e8-90bf-43a4d42f85a0.png)


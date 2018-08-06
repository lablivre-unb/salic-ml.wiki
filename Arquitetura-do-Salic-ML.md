A arquitetura do Salic-ML será composta por microsserviços, sendo eles um serviço responsável por fazer a conexão com os banco de dados, um serviço para cada machine learning e um serviço para a API que irá fornecer os dados gerados pelo machine learning.

### Serviços

#### Conexão com o banco de dados
Esse serviço é responsável por centralizar toda a conexão com os banco de dados, por exemplo o banco de dados do Salic e o banco de dados do machine learning, afim de que todos os serviços que utilizam esses dados para o machine learning possam solicitar e receber os dados do banco sem precisar acessar o banco diretamente.

#### Machine learning
Cada indicador é gerado por um microsserviço, cada um desses microsserviços solicita os seus dados de treinamento para o serviço de conexão com o banco de dados, em seguida é realizado o treinamento e esse serviço fica aguardando uma requisição solicitando um indicador.

#### API
A API é responsável por receber uma requisição solicitando um indicador, então a API identifica qual microsserviço de machine learning possui o indicador solicitado e envia a requisição para esse microsserviço, o microsserviço retorna para a API o indicador e a API retorna o indicador para quem o solicitou.

#### Ilustração dos Serviços
![salic-ml](https://user-images.githubusercontent.com/3257415/43721483-485c22e2-9969-11e8-8f59-a6c0e3f16bf0.jpg)

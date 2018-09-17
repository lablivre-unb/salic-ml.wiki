# Arquitetura SALIC-ML Produto

## Histórico e Estudos
Dada a arquitetura monolítica produzida na primeira etapa de desenvolvimento, temos o seguinte diagrama:

![Arquitetura Monolítica](https://github.com/lappis-unb/salic-ml/blob/master/reports/figures/arq_monolitica.jpg?raw=true)

O produto final, apesar de ser construído por três times diferentes (ml, backend e frontend), possui como saída apenas um serviço, chamado na imagem de "Product Stack". Os diferentes componentes são:

- **Django Templates**: Front end feito de forma acoplada ao backend. Apresenta os indicadores ao usuário final.
- **Django ML Indicator Provider (salic-ml)**: Pacote Python, [disponível no pypi](https://pypi.org/project/salic-ml/0.0.6/). Consome os dados brutos de CSVs gerados por meio de queries no SALIC-DB e calcula indicadores e métricas de um dado projeto.
- **Django Backend**: Back end Django padrão, responsável por consumir o **ML Indicator Provider**, formatar os dados e enviá-los ao front end para ser mostrado ao usuário.

Com esta modelagem, existem alguns problemas causados tanto por ela quanto por problemas na implementação. Dado o ritmo de desenvolvimento e a falta de entrosamento e planejamento da equipe recém formada, ocorreram as seguintes situações que levaram a decisões que prejudicam a manutenibilidade do código:

- Dados do ML Indicator Provider são consumidos diretamente por eles nos CSVs
  - Algumas métricas retornam uma lista de elementos que era mapeada apenas pelos IDs/PRONACs
    - Para mostrar esta lista no front, o backend deveria realizar queries no SALIC-DB para buscar as informações faltantes.
    - Os dados necessários são facilmente acessáveis pelo ML Indicator Provider
      - Os dados faltantes são fornecidos pelo salic-ml
  - Os CSVs devem ser colocados na pasta do pacote instalado via Pip
    - Configuração do ambiente não é trivial e automatizada
    - Os dados utilizados para treinamento/pré processamento não são automaticamente atualizados
  - A constante leitura dos CSVs realizada pelas dependências adiciona lentidão ao processo de desenvolvimento do backend.
- Os resultados entregues pelo salic-ml não apresentam formatos específicos
  - A coleta e formatação dos resultados, feitas pelo backend, é extremamente *hardcoded*

**Resultado**: Tempo de desenvolvimento do backend é afetado pela dependência do salic-ml, reduzindo a produtividade da equipe de backend + frontend. A equipe de ML não consegue realizar deploy contínuo das suas implementações já que a formatação dos dados é diretamente dependente do trabalho da equipe de backend + frontend.


***

Com os principais problemas mapeados, iniciou-se o plano de refatoração para permitir a constante melhora do produto. 

O primeiro passo foi desacoplar o backend do frontend. Tal transição incluiu mudanças que resolviam em parte o problema de performance na index. Além disso, como o objetivo final é alimentar o SALIC com os indicadores calculados, não faria sentido manter um frontend externo acoplado ao serviço de backend.

Nesta mudança arquitetural, mitigou-se alguns problemas de implementação que afetavam a performance, mas ainda existem pontos a serem corrigidos. A arquitetura resultante pode ser observada na imagem abaixo:

![Frontend desacoplado](https://github.com/lappis-unb/salic-ml/blob/master/reports/figures/arq_front_separado.jpg?raw=true)


***

Com o frontend desacoplado, pode-se repensar na arquitetura do backend. Como o resultado final é ter um serviço alimentando o SALIC, um ecossistema de microserviços começa a surgir naturalmente.

Ao se desenhar uma arquitetura de microserviços, pode-se pensar em diversos aspectos para limitar até onde cada agente atua dentro da sua rede de serviços.

***

### Decomposição em Microserviços
#### [Decomposição por Funcionalidade (by business capability)](https://microservices.io/patterns/decomposition/decompose-by-business-capability.html)
Define-se que um serviço é responsável por uma única função. Exemplos:
- Serviço de recomendação de filmes
- Serviço de streaming de vídeo
- Serviço de pagamento

#### [Decomposição por Subdomínio (by subdomain)](https://microservices.io/patterns/decomposition/decompose-by-subdomain.html)
Define-se que um serviço é responsável pelas funções contidas em um determinado subdomínio. Exemplos:
- Serviço de Gerenciamento de Filmes (recomendações, streaming, etc)
- Serviço de Gerenciamento de Usuários (contas, assinaturas, etc)

***

No contexto do SALIC-ML, **pode ser interessante o uso da decomposição por subdomínio**, já que as próprias equipes já apresentam esta separação. O espelhamento da organização das equipes na arquitetura de software, e vice versa, pode ser observada em empresas reais, como o Spotify, que [modificou a sua metodologia de desenvolvimento](https://medium.com/productmanagement101/spotify-squad-framework-part-i-8f74bcfcd761) para atender a recém implementada abordagem da arquitetura de microserviços.

Portanto, torna-se sugestiva a modificação do backend para que existam, agora, três serviços:
- Frontend (salic-ml-front)
- Backend (salic-ml-web)
- ML Indicator Provider (salic-ml)

Tal modelagem permite, se devidamente implementada, o deploy contínuo de features feitas no módulo de indicadores.

***

### Gerenciamento dos Dados
#### [Um banco de dados por serviço](https://microservices.io/patterns/data/database-per-service.html)
Cada serviço possui um banco de dados. Oferece a liberdade da escolha da modelagem do banco e do seu paradigma de acordo com a necessidade. Dificulta cruzamento de dados dispostos em bancos diferentes.
#### [Banco de dados compartilhado](https://microservices.io/patterns/data/shared-database.html)
Um banco de dados é compartilhado entre um ou mais serviços. Reduz a liberdade em relação à escolha da modelagem e do paradigma. Facilita o cruzamento de dados, pois estão todos no mesmo banco.

***

No contexto do SALIC-ML, **pode existir uma mesclagem entre as duas abordagens**. Existem bancos individuais para cada serviço mas, ao mesmo tempo, os dados do SALIC-DB podem ser acessados por qualquer serviço do ecossistema, sendo compartilhado.

Com isso, elimina-se problemas de gerenciamento de dados entre o salic-ml-web e o salic-ml, já que ambos podem ler os dados brutos diretamente da fonte principal. Não existirão problemas de inconsistência, já que haverá apenas operações de leitura no banco compartilhado e não haverá transações distribuídas obrigatórias nos bancos individuais. Os bancos de dados individuais podem ser utilizados para cache de pré processamento, o que melhora a performance do sistema e permite a implementação de features como "ordenar os projetos pela complexidade financeira".

***

### Comunicação entre serviços
#### [Invocação de Procedimentos Remotos (Remote Procedure Invocation)](https://microservices.io/patterns/communication-style/rpi.html)
Forma mais simples de se implementar comunicação entre serviços. Exige com que um serviço tenha de lidar com a disponibilidade dos outros serviços de forma individual. Exemplos:
- REST
- gRPC
- Apache Thrift
#### [Mensageiros (Messaging)](https://microservices.io/patterns/communication-style/messaging.html)
Apresenta a necessidade de se utilizar um serviço de comunicação (message broker) mas resolve problemas mencionados na abordagem anterior. Exemplos de comunicadores:
- RabbitMQ
- Apache Kafka
#### [Protocolos de Domínio Específico (Domain-specific Protocol)](https://microservices.io/patterns/communication-style/domain-specific.html)
Utilizado em casos específicos, onde se enxerga a necessidade de se implementar um protocolo para uma determinada atividade. Exemplos:
- SMTP (envio de emails)
- RMTP (streaming de mídias)

***

No contexto do SALIC-ML, **pode ser interessante o uso de algum comunicador**, como o RabbitMQ, para a implementação de features como "pré calcular os indicadores dos projetos". Além disso, aumenta a escalabilidade da solução, já que é possível multiplicar o número de instâncias dos serviços de forma automatizada. A facilidade intrínseca dos brokers também é uma vantagem na implementação.

***

### External API (Acesso externo aos dados produzidos)
#### [API Gateway](https://microservices.io/patterns/apigateway.html)
Apresenta um serviço chamado API Gateway que consome todos os demais e expõe os resultados de forma agrupada de forma generalizada para os clientes.
#### [Backends for frontends](https://microservices.io/patterns/apigateway.html)
Apresenta vários serviços que expõem os resultados para os clientes. Cada um destes serviços é feito especialmente para um tipo de cliente.

***

No contexto do SALIC-ML, temos planejado utilizar apenas um serviço para alimentar possíveis clientes externos. Portanto, **a abordagem ideal atual seria o uso de um API Gateway**. Talvez, por conta das adaptações feitas neste gateway para estar alinhado com o frontend de homologação, seja necessário criar outro serviço para atender às especificidades do SALIC-API. Dito isto, percebe-se que **a abordagem de API Gateway pode ser facilmente substituída pela Backends for frontends**

## Propostas de arquitetura
Este espaço está reservado para a documentação das propostas de arquitetura do produto SALIC-ML:

***

### 16/09/2018 - Versão 1 (Homologação)
![Versão 1 (Homologação)](https://github.com/lappis-unb/salic-ml/blob/master/reports/figures/arq_ml-as-service.jpg?raw=true)

Serviços:
- **Frontend**: Permite a visualização dos indicadores num browser
- **API Gateway**: Expõe os resultados dos indicadores para serviços externos
  - **API Gateway DB**: Armazena dados de homologação + cache dos indicadores
- **RabbitMQ**: Gerencia a comunicação entre os serviços
- **ML Indicator Provider**: Calcula os indicadores dos projetos
  - **SALIC-ML-DB**: Armazena dados de pré processamento (médias, desvios padrão, variâncias, etc)
- **SALIC-DB**: Armazenamento dos dados brutos do MinC

***

### 16/09/2018 - Versão 1 com processamento como serviço (Homologação)
![Versão 1 (Homologação)](https://github.com/lappis-unb/salic-ml/blob/master/reports/figures/arq_ml-as-service+pu.jpg?raw=true)

Serviços:
- **Frontend**: Permite a visualização dos indicadores num browser
- **API Gateway**: Expõe os resultados dos indicadores para serviços externos
  - **API Gateway DB**: Armazena dados de homologação + cache dos indicadores
- **RabbitMQ**: Gerencia a comunicação entre os serviços
- **ML Indicator Provider**: Calcula os indicadores dos projetos
  - **SALIC-ML-DB**: Armazena dados de pré processamento (médias, desvios padrão, variâncias, etc)
- **Processing Unit**: Realiza o pré processamento dos dados e alimenta o SALIC-ML-DB
- **SALIC-DB**: Armazenamento dos dados brutos do MinC

***

### 16/09/2018 - Versão 1 com processamento como serviço + Integração com SALIC-API (Homologação)
![Versão 1 (Homologação)](https://github.com/lappis-unb/salic-ml/blob/master/reports/figures/arq_ml-as-service+pu+salicapi.jpg?raw=true)

Serviços:
- **Frontend**: Permite a visualização dos indicadores num browser
- **API Gateway**: Expõe os resultados dos indicadores para serviços externos
  - **API Gateway DB**: Armazena dados de homologação + cache dos indicadores
- **RabbitMQ**: Gerencia a comunicação entre os serviços
- **ML Indicator Provider**: Calcula os indicadores dos projetos
  - **SALIC-ML-DB**: Armazena dados de pré processamento (médias, desvios padrão, variâncias, etc)
- **Processing Unit**: Realiza o pré processamento dos dados e alimenta o SALIC-ML-DB
- **SALIC-API**: Realiza o fornecimento dos dados brutos do MinC

***

### 16/09/2018 - Versão 1 com processamento como serviço + Integração com SALIC (Produto Final)
![Versão 1 (Homologação)](https://github.com/lappis-unb/salic-ml/blob/master/reports/figures/arq_ml-as-service+pu+salic.jpg?raw=true)

Serviços:
- **API Gateway**: Expõe os resultados dos indicadores para serviços externos
  - **API Gateway DB**: Armazena dados de homologação + cache dos indicadores
- **RabbitMQ**: Gerencia a comunicação entre os serviços
- **ML Indicator Provider**: Calcula os indicadores dos projetos
  - **SALIC-ML-DB**: Armazena dados de pré processamento (médias, desvios padrão, variâncias, etc)
- **Processing Unit**: Realiza o pré processamento dos dados e alimenta o SALIC-ML-DB
- **SALIC-API**: Realiza o fornecimento dos dados brutos do MinC e recebe os resultados do SALIC-ML

***

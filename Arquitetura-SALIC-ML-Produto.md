# Arquitetura SALIC-ML Produto

## Histórico e Estudos
Dada a arquitetura monolítica produzida na primeira etapa de desenvolvimento, temos o seguinte diagrama:

![Arquitetura Monolítica]()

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

![Frontend desacoplado]()


***

Com o frontend desacoplado, pode-se repensar na arquitetura do backend. Como o resultado final é ter um serviço alimentando o SALIC, um ecossistema de microserviços começa a surgir naturalmente.

Ao se desenhar uma arquitetura de microserviços, pode-se pensar em diversos aspectos para limitar até onde cada agente atua dentro da sua rede de serviços.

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

No contexto do SALIC-ML, **pode ser interessante o uso da decomposição por subdomínio**, já que as próprias equipes já apresentam esta separação. O espelhamento da organização das equipes na arquitetura de software, e vice versa, pode ser observada em empresas reais, como o Spotify, que [modificou a sua metodologia de desenvolvimento](https://medium.com/productmanagement101/spotify-squad-framework-part-i-8f74bcfcd761) para atender a recém implementada abordagem da arquitetura de microserviços.

Portanto, torna-se sugestiva a modificação do backend para que existam, agora, três serviços:
- Frontend (salic-ml-front)
- Backend (salic-ml-web)
- ML Indicator Provider (salic-ml)

Tal modelagem permite, se devidamente implementada, o deploy contínuo de features feitas no módulo de indicadores.

## Propostas de arquitetura


SALIC - Pesquisa


Ações programadas
- Iniciar desenvolvimento do sistema SALIC ML
- Planejar próximas etapas de entregas de funcionalidades
- Realizar homologação de versão inicial do sistema

Ações realizadas
- Levantamento e construção dos indicadores financeiros de um projeto cultural
  - Foram desenvolvidos dez indicadores associados aos custos de um projeto cultural, valores de captação, itens listados na planilha orçamentária, fornecedores dos itens e características do proponente. Estes indicadores servem como uma "assinatura" das características financeiras do projeto, de forma que ela possa ser usada de entrada para os algoritmos que verificarão se, do ponto de vista estatístico, o projeto é anômalo em relação às "assinaturas" de projetos mais comuns no passado.

- Desenvolvimento de algoritmo de detecção de anomalias nos indicadores financeiros
  - Implementou-se o primeiro protótipo de algoritmo que analisa, do ponto de vista estatístico, se cada indicador financeiro encontra-se dentro de um padrão de normalidade, isto é, ocorre com frequência em projetos passados. O algoritmo permite avaliar o grau de anomalia daquele indicador para um dado projeto cultural.

- Desenvolvimento de medida global de complexidade financeira do projeto, com base nos indicadores
  - Implementou-se também o primeiro protótipo que calcula um índice de complexidade financeira do projeto, com base nos níveis de anomalia apresentados pelos respectivos indicadores financeiros do projeto. Essa medida de complexidade pressupõe que, se um projeto possui muitos indicadores que fogem do costumeiro dentro do histórico de projetos passados, isto levará a um maior esforço por parte do técnico para avaliá-lo, pois afinal o servidor não poderá se apoiar em características similares vistas em trabalhos anteriores.

- Planejamento estratégico do SALIC ML
  - No dia 28/9/2018 realizou-se o planejamento estratégico da frente SALIC ML junto à SEFIC, em que...
- Documento de roadmap do SALIC ML e etapas de entregas
  - O roadmap do SALIC ML (vide anexos), documento que planeja etapas de entregas e os módulos planejados, foi redigido e validado junto à equipe SEFIC de forma a garantir um ciclo contínuo de entregas de releases do sistema para entrada em produção.
- Entrega para homologação da versão do SALIC ML na parte de análise de complexidade financeira do projeto
  - Uma versão do sistema foi entregue para homologação junto à equipe SEFIC, contemplando os indicadores financeiros, o algoritmo de detecção de anomalias e o cálculo da métrica global de complexidade. O sistema permite o feedback dos técnicos quanto à utilidade e facilidade de uso da ferramenta até então desenvolvida.
- Modelo arquitetural do SALIC ML
  - O time realizou um trabalho de pesquisa e discussão para se definir um modelo arquitetural do sistema SALIC ML, para que seja viável a implementação contínua dos diversos módulos que irão compor o sistema. Este modelo baseia-se...


Anexos (ou Documentos produzidos?)
- https://github.com/lappis-unb/salic-ml/wiki/Desenvolvimento-Arquitetura-ML
- https://github.com/lappis-unb/salic-ml/wiki/Roadmap-do-Salic-ML
- https://github.com/lappis-unb/salic-ml/wiki/Brainstorming-de-features-para-estimar-Complexidade-Financeira
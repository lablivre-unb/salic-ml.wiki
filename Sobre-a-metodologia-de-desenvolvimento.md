Documento de discussão sobre os pontos analisados a respeito da metodologia de desenvolvimento da equipe.

Local da documentação
---
* Elencar opções
* Apresentar formatos utilizados em outros projetos
* Sugerir e justificar local adequado para cada tipo de documentação

Analisando os repositórios de pesquisa/produto utilizando ML citados acima, verificou-se quatro principais locais para a documentação:
0. Wiki do repositório: documentação interna ou mais técnica, por exemplo, Termo de Abertura do Projeto (TAP), processo de homologação, estudos em geral, guia de contribuição na documentação e guias para o desenvolvedor (contribuição, code style, testes, documenting new features, ...).
* GitPage ou site do projeto: dar uma visão geral do produto, demonstrações, detalhes sobre datasets e sobre o time de desenvolvimento.
* Pasta `docs` do repositório: armazenar arquivos do gitpage
* Documentação externa: em projetos muito grandes, documentação de interface, finalidade e uso de cada funcionalidade e do projeto como um todo.

Seguindo os padrões observados nos repositórios acima, é sugerido adotar para o salic-ml:
0. README: intro, overview, installation, usage, contributing, license
* GitPage: intro, overview, demo, details about datasets, team
* Wiki: histórico de reuniões, estudos e documentação técnica


Entregas, milestones e ciclos de releases
---
* Consultar demais frentes do lappis e criar sugestões de entregas
* Sugerir e justificar tamanho das sprints e das milestones

Sugestões:
0. Sprints com duração de uma semana com início toda segunda. A diminuição da duração de 2 para 1 semana tem por objetivo o aumento da produtividade: com metas mais curtas,
as tarefas são menores e mais claras e objetivas.
- Milestones usadas para entregas maiores, mas com redução de bimestral para mensal. As metas também seriam mais claras e objetivas.
- Uma nova release do módulo a cada milestone. O maintainer atual deve passar tudo o que julgar necessário da `develop` para a `master` e criar a nova release do módulo com o seu respectivo changelog.
- Roadmap geral do projeto com estimativas a médio (3 meses) e longo prazo (1 ano).


Reuniões
---
* Quantas, quais, objetivo e duração

Sugestões:
0. Planejamento: uma por sprint (1h15m); levantamento e divisão de tarefas da sprint seguinte
- Retrospectiva: uma por sprint (15m); espaço para discussões sobre o que cada integrante achou bom e ruim da sprint passada
- Revisão: uma por sprint (30m); espaço para avaliar o que foi feito e o que não foi possível fazer durante a sprint passada
- Sem stand-ups: com sprints semanais a necessidade de acompanhamento é reduzida, quando os membros encontram alguma dificuldade, eles procuram o scrum-master corrente


Papéis: scrum master, P.O., maintainer...
---
* Consultar demais frentes e criar sugestões de papéis
* Sugerir responsabilidades, rotatividade e restrições de cada papel

Sugestões:
0. Scrum master: o facilitador da sprint
* P.O.
* Maintainer
* Time
* Comunicação com os stakeholders

Política de branches
---
* GitWorkflow
* Papéis de revisor, maintainer, feature dev
* Definir exceções para correção de bugs
https://nvie.com/posts/a-successful-git-branching-model/

Git branching model: https://devguide.python.org/pullrequest/


Horários e espaço físico da equipe
---
* Atualizar planilha de horários
* Reservar sala para reuniões


Ambiente de desenvolvimento
---
* Alinhar ambiente de desenvolvimento (usar docker)
* Atualizar Dockerfile para executar o Jupyter Notebook como daemon e fornecer interface de desenvolvimento em um mesmo container
* Criar um `docker-compose.yml` para facilitar a configuração do ambiente


Integração contínua com pytest + flake8
---
* Adicionar CI ao github que execute o pytest + flake8
* Recusar PRs que não passarem em todos os testes do CI


Templates de notebooks e pesquisas
---
* Apresentar modelos utilizados em outros projetos (facebookresearch, serenatadeamor, empurrandojuntos e etc)
* Sugerir e justificar um modelo preferido


Idioma
---
* Codificação: inglês?
* Escrita dos notebooks: português e inglês
* Commits, branches, PRs: inglês?
* Issues e comentários: português?
* Documentação: português?

Sugestão: tudo em inglês. Argumentos: internacionalização.


Repositórios analisados
---

https://github.com/google/sensei  
README: intro, build, test, usage

https://github.com/tensorflow/magenta  
README: intro, getting started, installation, usage, devel-env  
GitPage: https://magenta.tensorflow.org/

https://github.com/PAIR-code/facets  
README: intro, overview, example, usage, installation, known issues  
GitPage: https://pair-code.github.io/facets/

https://github.com/poloclub/ganlab  
README: overview, demo, installation, usage, credits  
GitPage: https://poloclub.github.io/ganlab/

https://github.com/facebookresearch/DensePose  
README: demo, installation, getting started, use cases, license, citing  
GitPage: https://densepose.org/ -> about, datasets, models, team, cite

https://github.com/pandas-dev/pandas  
README: badges, intro, main features, where to get, dependencies, installation, license, link to documentation, help, discussion/devel, contributing  
GitPage: http://pandas.pydata.org/ -> home, about, download, docs, community, talks, donate  
Wiki: for doc authors, for devels, for maintainers  
Official documentation: http://pandas.pydata.org/pandas-docs/stable/

https://github.com/empjuntos/polisMath  
README: intro, setup/dev-setup, configuration, license

https://github.com/lappis-unb/rouana/  
README: ambiente, testes  
wiki: estudos, homologação, TAP

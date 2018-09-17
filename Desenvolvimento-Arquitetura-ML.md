### Discussão sobre arquitetura 03/08/2018

Neste dia foi discutido entre o time uma ideia sobre uma possível arquitetura do ML que
atendia alguns critérios como:

- Separar os processos de extração de features dos processos de inferências
- Separar o processo de obtenção dos dados para que atenda diferentes tipos de fontes de dados, como APIs, banco de dados além de arquivos em discos (`.csv`, `.json`)

![discussao](images/discussao_arquitetura.jpg)
*Anotações da discussão (03/08/2018) em time sobre aquitetura do ML*

### Proposta v0 de arquitetura para o ML

Considerando alguns insights da discussão anterior, o time propos uma arquitetura inicial (`v0`) que resolvesse problemas já conhecidos pelo time de desenvolvimento, como por exemplo o forte acoplamento do processo de extração de features do processo de treinamento e inferência, assim como desacoplar o processo de montar links para o SALIC de itens orçamentários, por exemplo, já que todas estas funções estavam sendo feitas dentro de um só módulo do `salic-ml`.
Além de resolver problemas já conhecidos essa arquitetura é proposta para que seja fácil introduzir novos componentes arquiteturais mais robustos mas sem gerar grandes overheads.

![arquitetura_v0](images/arquitetura_v0.png)
*Diagrama de uma proposta de arquitetura(v0) para o ML*

**Componentes**

| Componente | Objetivo |
| ------------- |:-------------:|
| DataSource | Realizar conexões (APIs, databases, arquivos em disco) com a fonte dos dados brutos e preparar estes dados para processamento |
| FeatureExtractor | A partir dos dados oriundos do `DataSource`, preparar as features que serão utilizadas para os algoritmos de treinamento e inferência de Machine Learning. |
| Trainers | Módulo que contém algoritmos de treinamento |
| Inferencers | Especialista em realizar inferências utilizando modelos já treinados, oriundos do componente `Trainers` |
| Middleware | Único meio de conexão do back-end com os módulos do `ML`. Este modulo é um intermediário entre o back-end e o módulo que de fato implementa os algoritmos de ML. Ele é responsável por preparar as features de input para os `Trainers` e `Inferencers` e devolver os outputs deste processamento para o `Back-end`. |
| Back-end | Abstração do back-end, contempla apenas a parte que do back-end é útil (enxergável) ao `Middleware`. Por exemplo, aqui entra um servidor Django mas não entra o front-end pois como o front-end é implementado é indiferente ao processo do `Middleware` |

### O estado da arte da indústria x Salic

As arquiteturas [Lambda](http://lambda-architecture.net/) e [Kappa](http://milinda.pathirage.org/kappa-architecture.com/) estão hoje populares no mercado como soluções arquiteturais para projetos envolvendo Big Data. Existe também movimentos de propor melhorias para estas arquiteturas `[3]` e não há consenso sobre uma melhor arquitetura para softwares envlvendo Big Data.

Existem dois motivos para o caso do `Salic-ml` em particular, atualmente, não ser um bom candidado te projeto para se utilizar as arquiteturas `Lambda` ou `Kappa`.

1. O volume de novos dados da Análise Financeira é baixo. Atualmente as informações sobre todos os itens comprovados (excluindo imagens e `.pdfs`) é `117 MB`. É conhecido que o banco de dados do Salic passou a ser utilizado por padrão na análise financeira a partir de `2014`, portanto há uma média menor que `39 MB` de dados novos por ano.

2. Não temos total controle sobre a origem dos dados. Os dados brutos estão armazenados no banco de dados do Salic. Implementar uma arquitetura `Lambda` ou `Kappa`, por exemplo, colocaria um novo banco de dados e necessariamente precisariamos manter uma cópia em tempo real do banco do Salic e talvez descartasse a ideia de uma arquitetura `Lambda`, que prioriza a eficiência no tempo de execução de queries aos dados em tempo real.

### Conclusão

O caso do `Salic-ML` não se encaixa nas arquiteturas que estão no estado da arte das soluções de Big Data do mercado. Sendo um projeto com baixo volume de novos dados, a proposta de arquitetura foi feita para resolver problemas já mapeados pelo time e dispensa arquiteturas que resolvem problemas bem mais complexos.

### Links de referência

- [1] http://lambda-architecture.net/
- [2] http://milinda.pathirage.org/kappa-architecture.com/
- [3] https://www.oreilly.com/ideas/questioning-the-lambda-architecture

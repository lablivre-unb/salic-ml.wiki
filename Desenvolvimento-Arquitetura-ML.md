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

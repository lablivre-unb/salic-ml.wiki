# Introdução

(colocar um paragrafo) Este documento tem como objetivo definir o formato padrão da comunicação entre a API integração e frontend do salic ml. Para a comunicação entre as aplicações está sendo utilizado a linguagem de descrição: Json. Neste documento, será especificado como deverá ser o formato json necessário para que determinadas informações contidas na API sejam renderizadas no frontend corretamente.

(colocar um paragrafo) O frontend, compreende cinco principais classes: Projetos, Indicadores, Métricas e Usuários e Feedback. (Fazer um diagrama que representa a relação entre Projetos, indicadores e métricas)

# Classes
## Projetos
A principal classe da aplicação é: Projetos. Na qual, como observado na imagem acima as classes de indicadores e métricas são dependentes da mesma.

Atributos necessários:
```json
{
   "pronac": "string -> Pronac do projeto",
   "name": "string -> Nome do projeto",
   "analist": "string -> Nome do analista responsável por analisar o projeto",
   "indicators": ["Lista de objetos de indicadores -> Contém todos os indicadores da complexidade do projeto"]
}
```

## Indicador

Atributos necessários:
```json
{
    "name": "string -> Nome da complexidade com espaços separados por '_' e sem acentos especias. Ex: complexidade_financeira",
    "value": "string -> Valor do indicador ",
    "metrics": ["Lista de objetos das métricas -> Contém todas as métricas do indicador"]
}
```


## Métrica
Nas métricas os atributos são variáveis. Porém há uma quantidade de 

Atributos necessários:
```json
{
    "name": "string -> Nome da complexidade com espaços separados por '_' e sem acentos especias. Ex: complexidade_financeira",
    "value": "string -> Valor do indicador ",
    "metrics": ["Lista de objetos das métricas -> Contém todas as métricas do indicador"]
}
```
## Sumário

1. [Introdução](#1---introdução)
1. [Classes](#2---classes)
    1. [Projetos](#21---projetos)
    1. [Indicador](#22---indicador)
    1. [Métricas](#23---métricas)
         1. [Itens orçamentários fora do comum](#231---itens-orçamentários-fora-do-comum)
         1. [Projetos do mesmo proponente](#232---projetos-do-mesmo-proponente)
         1. [Novos fornecedores](#233---novos-fornecedores)
         1. [Preços acima da média](#234---preços-acima-da-média)

# 1 - Introdução

Este documento tem como objetivo definir o formato padrão da comunicação entre a API integração e frontend do Salic ML. Para a comunicação entre as aplicações está sendo utilizado a linguagem de descrição: Json. Neste documento, será especificado como deverá ser o formato do json necessário para que determinadas informações contidas na API sejam renderizadas,  corretamente, no frontend da aplicação.

<p>O frontend, compreende cinco principais classes: Projetos, Indicadores, Métricas e Usuários e Feedback. (Fazer um diagrama que representa a relação entre Projetos, indicadores e métricas)</p>

# 2 - Classes
## 2.1 - Projetos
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

## 2.2 - Indicador

Atributos necessários:
```json
{
    "indicator_id": "string -> Identificador da complexidade. Ex: 1234",
    "value": "string -> Valor do indicador ",
    "metrics": {"Objeto de objetos das métricas -> Contém todas as métricas do referente indicador."}
}
```

## 2.3 - Métrica
Nas métricas os atributos de cada métrica são variáveis. Porém, há um conjunto de atributos que todas as métrica compartilham. São estes:   

Atributos necessários:
```json
"nome_correspondente_da_metrica_em_ingles": {
    "metric_id": "String => Identificador da métrica é atributo necessário para fazer o rastreamento de que determinado feedback corresponde a qual métrica",
    "value": "string -> Valor da métrica tanto double quanto int",
    "value_is_valid": "boolean -> Indica se valor da métrica é válido. Caso seja inválido a mesma estará indisponível no frontend.", 
    "is_outlier": "boolean -> Indica se valor da métrica representa um outlier ou não.",
    "minimum_expected": "double || int => Valor mínimo considerado como não outlier.",
    "maximum_expected": "double || int => Valor máximo considerado como não outlier.",
}
```

Para evitar repetição de informação, os atributos acima serão substituídos por:
```json
{
    "template": "template"
}
```

Desta forma, o atributo acima é equivalente ao conjunto de atributos que todas as métricas devem possuir. As métricas:

* **Itens Orçamentários** - _budget_items_
* **Comprovantes de Pagamento** - _proof_payment_
* **Valor Comprovado** - _proven_value_
* **Valor Captado** - _captured_value_
* **Valor Aprovado** - _approved_value_

Possuem somente as informações mostradas no template base e cada métrica está acompanhada do nome do objeto que deve substituir a informação: _"nome_correspondente_da_metrica_em_ingles"_. A seguir é especificado as métricas que possuem atributos a mais do que os apresentados no template base.

### 2.3.1 - Itens orçamentários fora do comum
```json
"budget_items_unusual": {
    "template": "template",
    "common_items_not_in_project": "Lista de objetos => Contém itens comuns a projetos de determinado segmento mas que o projeto em questão não possui.",
    "uncommon_items": "Lista de objetos => Contém os itens incomuns a projetos de determinado segmento que o projeto em questão possui."
}
```

Cada objeto de ambas as listas devem obedecer o seguinte formato json: 
```json
{
    "name": "String => Nome do item",
    "link": "String => Link do item direcionando para o item no Salic"
}
```
Desta forma um exemplo completo da métrica Itens orçamentários fora do comum é: 
```json
"budget_items_unusual": {
    "template": "template",
    "common_items_not_in_project": [
         {
             "name": "Nome do item",
              "link": "Link do item"
         },
         {
             "name": "Nome do item",
              "link": "Link do item"
         },
    ],
    "uncommon_items": [
         {
             "name": "Nome do item",
              "link": "Link do item"
         },
         {
             "name": "Nome do item",
              "link": "Link do item"
         },
    ],
}
```

### 2.3.2 - Projetos do mesmo proponente
```json
"projects_same_proponent": {
    "template": "template",
    "proponent_projects": "Lista de objetos => Contém uma lista dos projetos do correspondente proponente."
}
```

Os objetos da listas devem obedecer o seguinte formato json: 
```json
"proponent_projects": {
    "pronac": "string => Pronac do projeto",
    "name": "string => Nome do projeto",
    "link": "string => Link do projeto direcionando para a página do projeto no Salic"
}
```

Desta forma um exemplo completo da métrica Projetos do mesmo proponente é: 
```json
"projects_same_proponent": {
    "template": "template",
    "proponent_projects": [
         {
             "pronac": "Pronac do projeto",
             "name": "Nome do projeto",
             "link": "Link do projeto"
         },
         {
             "pronac": "Pronac do projeto",
             "name": "Nome do projeto",
             "link": "Link do projeto"
         },
    ]
}
```

### 2.3.3 - Novos fornecedores
```json
"new_providers": {
    "template": "template",
    "providers": "Lista de objetos => Contém uma lista dos novos fornecedores."
}
```

Os objetos da lista de _providers_ deve obedecer o seguinte formato json:
```json
"providers": {
    "name": "string => Nome do projeto",
    "items": "Lista de objetos => Contém os items do novo proponente"
}
```

Os objetos da lista de items deve obedecer o seguinte formato json:
```json
"items": {
    "name": "String => Nome do item",
    "link": "String => Link do item direcionando para o item no Salic"
}
```

Desta forma um exemplo completo da métrica de novos fornecedores é:
```json
"new_providers": {
    "template": "template",
    "providers": [
         {
             "name": "string => Nome do projeto",
             "items": [
                 {
                     "name": "Nome do item",
                     "link": "Link do item direcionando para o item no Salic"
                 },
                 {
                     "name": "Nome do item",
                     "link": "Link do item direcionando para o item no Salic"
                 },
              ],
         },
    ]
}
```

### 2.3.4 - Preços acima da média
```json
"above_average_prices": {
    "template": "template",
    "items": "Lista de objetos => Contém uma lista dos items com preço acima da média."
}
```

Os objetos da lista de _items_ deve obedecer o seguinte formato json:
```json
"items": {
    "id": "string => Identificador do item",
    "name": "string => Nome do item",
    "has_receipt": "boolean => Informa se há comprovantes ou não",
    "link": "Link do item direcionando para o item no Salic"
}
```

Desta forma um exemplo completo da métrica preços acima da média é:
```json
"above_average_prices": {
    "template": "template",
    "items": [
         {
             "id": "Identificador do item",
             "name": "Nome do item",
             "has_receipt": "Informa se há comprovantes ou não",
             "link": "Link do item direcionando para o item no Salic"
         },
         {
             "id": "Identificador do item",
             "name": "Nome do item",
             "has_receipt": "Informa se há comprovantes ou não",
             "link": "Link do item direcionando para o item no Salic"
         },
    ]
}
```

## Sumário

1. [Introdução](#1---introdução)
1. [Endpoints](#2---endpoints)
1. [Classes](#2---classes)
    1. [Projetos](#21---projetos)
    1. [Indicador](#22---indicador)
    1. [Métrica](#23---métrica)
         1. [Itens orçamentários fora do comum](#231---itens-orçamentários-fora-do-comum)
         1. [Projetos do mesmo proponente](#232---projetos-do-mesmo-proponente)
         1. [Novos fornecedores](#233---novos-fornecedores)
         1. [Preços acima da média](#234---preços-acima-da-média)

# 1 - Introdução

Este documento tem como objetivo detalhar os endpoints e as informações contidas na API do Salic ML. O resultado das requisições feitas na API são respondidas no formato definido pela linguagem de descrição: Json.


# 2 - Endpoints
## Lista de projetos (https://salicml.lappis.rocks/projetos/)
Nesta rota contém uma lista de todos os projetos paginados e ordenados decrescentemente através da complexidade do projeto. Abaixo é detalhado o que cada dado contido no json representa.

### Resultado da API
```json
{
    "total": "Valor inteiro indicando o total de projetos QUE SÃO DE DETERMINADA FASE",
    "per_page": "Valor inteiro de projetos exibidos por página",
    "current_page": "Valor inteiro indicando a atual página",
    "last_page": "Valor inteiro indicando o número da última página",
    "next_page_url": "Rota para a próxima página",
    "prev_page_url": "Rota para a página anterior",
    "begin_page": "Valor inteiro indicando a primeira página",
    "end_page": "Valor inteiro indicando a última página",
    "data": [
        {
            "pronac": "String indicando o valor do PRONAC de um projeto",
            "complexidade": "Valor flutuante indicando a nota de complexidade de análise do proejeto",
            "nome": "String indicando o nome do projeto",
            "responsavel": "String indicando o nome do analista responsável pelo projeto"
        }
    ]
}
```

Como observado acima o resultado é um objeto json com 9 atributos. O __data__ é uma lista de objetos. Na qual, cada objeto representa as informações de um projeto.

### Funcionalidades da API
Neste endpoint é fornecido funcionalidades que possibilitam maior customização e liberdade na forma da exibição das informações requisitadas pelo cliente.

```json
{
    // Ir para uma página específica
    "https://salicml.lappis.rocks/projetos?page=3"
    // Setar quantos projetos devem aparecer na página
    "https://salicml.lappis.rocks/projetos?per_page=2"
    // Retornar um único projeto na lista de projetos
    "https://salicml.lappis.rocks/projetos?filter=000001"
}
```
## Projetos (https://salicml.lappis.rocks/projetos/:PRONAC)



# 2 - Classes
## 2.1 - Projetos
A principal classe da aplicação é: Projetos. Na qual, as classes de indicadores e métricas são dependentes da mesma.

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
Os atributos de cada métrica são variáveis. Porém, há um conjunto de atributos que todas as métrica compartilham. São estes:   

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


## Sumário

1. [Introdução](#1---introdução)
1. [Endpoints](#2---endpoints)
    1. [Lista de projetos](#21---lista-de-projetos)
    1. [Indicador](#22---indicador)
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
## 2.1 - Lista de projetos
Na rota de projetos, (https://salicml.lappis.rocks/projetos/), contém uma lista de todos os projetos paginados e ordenados decrescentemente através da complexidade do projeto. Abaixo é detalhado o que cada dado contido no json representa.

### Resultado da API
```json
{
    total: Valor inteiro indicando o total de projetos QUE SÃO DE DETERMINADA FASE,
    per_page: Valor inteiro de projetos exibidos por página,
    current_page: Valor inteiro indicando a atual página,
    last_page: Valor inteiro indicando o número da última página,
    next_page_url: Rota para a próxima página,
    prev_page_url: Rota para a página anterior,
    begin_page: Valor inteiro indicando a primeira página,
    end_page: Valor inteiro indicando a última página,
    data: [
        {
            pronac: String indicando o valor do PRONAC de um projeto,
            complexidade: Valor flutuante indicando a nota de complexidade de análise do proejeto,
            nome: String indicando o nome do projeto,
            responsavel: String indicando o nome do analista responsável pelo projeto
        }
    ]
}
```

Como observado acima o resultado é um objeto json com 9 atributos. O __data__ é uma lista de objetos. Na qual, cada objeto representa as informações de um projeto.

### Funcionalidades da API
Neste endpoint é fornecido funcionalidades que possibilitam maior customização e liberdade na forma da exibição das informações requisitadas pelo cliente. DIZER MELHOR QUAIS SÃO AS FORMAS QUE UMA PESSOA PODE PERSONALIZAR 

```json
{
    // Ir para uma página específica
    https://salicml.lappis.rocks/projetos?page=3
    // Setar quantos projetos devem aparecer na página
    https://salicml.lappis.rocks/projetos?per_page=2
    // Retornar um único projeto na lista de projetos
    https://salicml.lappis.rocks/projetos?filter=000001
}
```

## 2.1 - Métricas do projeto
Neste endpoint contém as métricas de um determinado projeto. Desta forma, essas informações estão na rota: https://salicml.lappis.rocks/projetos/PRONAC. Para entender a estrutura do Json é importante entender como as classes do contexto se relacionam. Basicamente, existem 3 classes principais: Projeto, Indicador e Métrica. Um determinado projeto possui vários indicadores e um indicador possui várias métricas.

### 2.1.1 - Projeto:
```json
{
   "pronac": "String indicando o PRONAC do projeto",
   "nome": "String indicando o nome do projeto",
   "indicadores": "Lista de objetos de indicadores, contém todos os indicadores da complexidade do projeto."
}
```

## 2.1.2 - Indicador

```json
{
    "nome": "String indicando o nome da complexidade.",
    "valor": "String indicando o valor do indicador",
    "metricas": "Objeto de objetos das métricas, contém todas as métricas do referente indicador."
}
```

## 2.3 - Métrica
Os atributos de cada métrica são variáveis. Porém, há um conjunto de atributos que todas as métrica compartilham. São estes:   

```json
"nome_da_métrica": {
    "metric_id": "String indicando o identificador da métrica",
    "valor": "String indicando o valor da métrica tanto com com valores flutuantes ou inteiros.",
    "valor_valido": "Valor boleano indicando se a métrica é válida. Caso seja inválido é por conta que este dado não está disponível no banco de dados.", 
    "outlier": "Valor boleano indicando se valor da métrica representa um outlier ou não.",
    "minimo_esperado": "Valor flutuante ou inteiro mínimo considerado como não outlier.",
    "maximo_esperado": "Valor flutuante ou inteiro máximo considerado como não outlier.",
}
```

Para evitar repetição de informação, durante os textos a seguir os atributos acima serão substituídos por:
```json
{
    "template": "template"
}
```

Desta forma, o atributo acima é equivalente ao conjunto de atributos que todas as métricas devem possuir. As métricas:

* **Itens Orçamentários**
* **Comprovantes de Pagamento**
* **Valor Comprovado**
* **Valor Captado**
* **Valor Aprovado**

A seguir é especificado as métricas que possuem atributos a mais do que os apresentados no template base.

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


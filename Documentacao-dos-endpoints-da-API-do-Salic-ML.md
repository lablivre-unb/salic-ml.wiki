## Sumário

1. [Introdução](#1---introdução)
1. [Endpoints](#2---endpoints)
    1. [Lista de projetos](#21---lista-de-projetos)
    1. [Métricas do projeto](#22---metricas-do-projeto)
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
Na rota de projetos, (https://salicml.lappis.rocks/projetos/), contém uma lista de todos os projetos paginados e ordenados em ordem decrescente através da complexidade do projeto. Abaixo é detalhado o que cada dado contido no json representa.

### 2.1.1 - Resultado da API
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
            "links": {
                "self": "End point com os atributos do projeto",
                "details": "Endpoint com as informações de indicadores e métricas do projeto"
            },
            "pronac": "String indicando o valor do PRONAC de um projeto",
            "complexidade": "Valor flutuante indicando a nota de complexidade de análise do projeto",
            "nome": "String indicando o nome do projeto",
            "responsavel": "String indicando o nome do analista responsável pelo projeto"
        }
    ]
}
```

Como observado acima o resultado é um objeto json com 9 atributos. O __data__ é uma lista de objetos. Na qual, cada objeto representa as informações de um projeto.

### 2.1.2 - Funcionalidades da API
Neste endpoint é fornecido funcionalidades que possibilitam maior customização e liberdade na forma da exibição das informações requisitadas pelo cliente. A seguir contém as formas de customização da requisição da API. 

```json
{
    "// Ir para uma página específica, informando a página desejada"
    "https://salicml.lappis.rocks/projetos?page=3"
    "// Setar quantos projetos devem aparecer na página, informando o valor de elementos por página"
    "https://salicml.lappis.rocks/v1/projects/?offset=16"
    "// Retornar um único projeto na lista de projetos, informando o PRONAC do projeto"
    "https://salicml.lappis.rocks/projetos?filter=000001"
}
```

## 2.2 - Métricas do projeto
Neste endpoint contém as métricas de um determinado projeto. Desta forma, essas informações estão na rota: https://salicml.lappis.rocks/projetos/PRONAC/details. Para entender a estrutura do Json é importante entender como as classes do contexto se relacionam. Basicamente, existem 3 classes principais: Projeto, Indicador e Métrica. Um determinado projeto possui vários indicadores e um indicador possui várias métricas.

### 2.2.1 - Projeto:
```json
{
   "pronac": "String indicando o PRONAC do projeto",
   "nome": "String indicando o nome do projeto",
   "indicadores": "Lista de objetos de indicadores, contém todos os indicadores da complexidade do projeto."
}
```

### 2.2.2 - Indicador
```json
{
    "nome": "String indicando o nome da complexidade.",
    "valor": "String indicando o valor do indicador",
    "metricas": "Objeto de objetos das métricas, contém todas as métricas do referente indicador."
}
```

Atualmente, há somente a o indicador de complexidade financeira. Desta forma, observa se na API que há somente um objeto na lista de indicadores.

## 2.2.3 - Métrica
Os atributos de cada métrica são variáveis. Porém, há um conjunto de atributos que todas as métrica compartilham. São estes:   

```json
"nome_da_métrica": {
    "valor": "String indicando o valor da métrica tanto com com valores flutuantes ou inteiros.",
    "valor_valido": "Valor boleano indicando se a métrica é válida. Caso seja inválido é por conta que este dado não está disponível no banco de dados.", 
    "is_outlier": "Valor boleano indicando se valor da métrica representa um outlier ou não.",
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
Os valores que não seguem esse modelo, são guardados dentro de um dicionário "data": {}.

### 2.2.4 - Itens orçamentários fora do comum
```json
"itens_orcamentarios_inesperados": {
    "template": "template",
    "data": {
           "items_comuns_que_o_projeto_nao_possui": "Lista de objetos contendo itens comuns a projetos de determinado segmento mas que o projeto em questão não possui.",
            "items_incomuns": "Lista de objetos contendo os itens incomuns aos projetos de determinado segmento que o projeto em questão possui."
     }
}
```

Cada item na lista de objetos contém as seguintes informações: 
```json
{
    "nome": "String indicando o nome do item",
    "link": "String indicando o link do item direcionando para o item no Salic"
}
```

### 2.2.5 - Projetos do mesmo proponente
```json
"template": "template",
"data":{
        "projetos_do_mesmo_proponente": {
        "cnpj_cpf": "String indicando o CPF ou o CNPJ",
        "projetos_submetidos": "Lista de objetos contendo uma lista dos projetos submetidos do correspondente proponente.",
        "projetos_analisados": "Lista de objetos contendo uma lista dos projetos analisados do correspondente proponente."
}
```

Tanto os projetos submetidos quanto os analisados contém as seguintes informações: 
```json
"projetos_submetidos": [{
    "pronac": "String do PRONAC do projeto",
    "nome": "String do nome do projeto",
    "link": "String do link do projeto direcionando para a página do projeto no Salic"
}]
```

### 2.2.6 - Novos fornecedores
```json
"novos_fornecedores": {
    "template": "template",
    "data":{
           "lista_de_novos_fornecedores": "Lista de objetos contendo uma os novos fornecedores."
     }
}
```

Os objetos da _lista_de_novos_fornecedores_ possuem as seguintes informações:
```json
"lista_de_novos_fornecedores": {
    "nome": "String indicando o nome do projeto",
    "items": "Lista de objetos contendo os items do novo proponente"
}

"items": {
    "nome": "String do nome do item",
    "link": "String do link do item direcionando para o item no Salic"
}
```

### 2.2.6 - Preços acima da média
```json
"precos_acima_da_media": {
    "template": "template",
    "data": {
          "items": "Lista de objetos contendo os items com preço acima da média."
    }
}
```

Os objetos da lista de _items_:
```json
"items": {
    "id": "String do identificador do item",
    "nome": "String do nome do item",
    "has_receipt": "boolean => Informa se há comprovantes ou não",
    "link": "Link do item direcionando para o item no Salic"
}
```
### 2.2.6 - Comprovantes acima de 50%

```json
"comprovantes_acima_de_50": {
    "template": "template",
     "data": {
        "lista_de_comprovantes": "Lista de comprovantes dos itens orçamentários que ultrapassarm o limite de 50% do preço",
      }
}
```
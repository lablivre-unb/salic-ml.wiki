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
Nas métricas os atributos são variáveis. Porém, há atributos que toda métrica deve ter são estes:   

Atributos necessários:
```json
{
    "name": "string -> Nome da métrica com os espaços preenchidos por '_' e sem acentuações especiais",
    "name_title": "string -> Nome da métrica com acentos e espaços",
    "value": "string -> Valor da métrica formatada. Ex: R$ 10.00 || 55%",
    "value_is_valid": "boolean -> Indica se valor da métrica é válido. Caso seja inválido a mesma estará indisponível no frontend.", 
    "helper_text": "string -> Texto que explica o objetivo da métrica",
    "outlier_check": "string => Metric-good || Metric-bad",
    "type": "string => items-list || providers-list || bar || proponents-list",
    "reason": "string => Texto justificando o dado explicando por que foi categorizado como outlier ou não. Caso não se aplique a métrica deve se retornar uma string vazia: ''. "
}
```
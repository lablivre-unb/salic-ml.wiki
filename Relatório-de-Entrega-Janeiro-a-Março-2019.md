# Objetivos
O primeiro trimestre de 2019 foi marcado pela transição de Ministério da Cultura para Secretaria Especial, o que afetou o planejamento das atividades. Durante esse período de pouca interação com a Secretaria Especial, continuamos evoluindo o ML na direção acordada no final de 2018. 


# Atividades planejadas

1. Modificações no relatório de complexidade da análise de resultado
1. Exploração de relações de CPF e CNPJ
1. Melhoria de performance da geração de métricas

# Atividades realizadas

### Modificações no relatório de complexidade da análise de resultado

Na última reunião de trabalho de 2018, identificamos a necessidade de mudar as métricas que compõem o relatório de complexidade da análise de resultado. As seguintes métricas foram retiradas: *Itens orçamentários inesperados*,  
*Preços acima da média* e *Valor aprovado*. Retirá-las do relatório não significa eliminar o trabalho realizado. Essas métricas foram reservadas para possível uso no futuro, por exemplo na fase de admissibilidade. Já as métricas de  *Valor captado* e *Valor comprovado* foram combinadas para identificar o saldo que ainda falta ser comprovado. 

A métrica de *Comprovantes por código de operação* foi separada em três. Uma métrica para cada tipo de operação: saque, cheque ou transferência. Os técnicos da SEFIC foram enfáticos no impacto dessas métricas para a complexidade da análise, contudo não identificamos em nossos estudos uma ocorrência alta de casos onde uma operação estava relacionada a dois comprovantes ou mais. O que indica a necessidade de uma análise mais profunda para confirmar a baixa ocorrência dessa situação ou identificar a discrepância entre o esperado e o encontrado.

A equipe Lappis também recalibrou os pesos de cada métrica de acordo com as indicações da SEFIC. Isso garante que o escore geral de complexidade seja mais preciso e condizente com a realidade.

Ao final do período a que se refere este relatório, ainda restava a estabilização do relatório em um ambiente de testes interno para que, em seguida, fosse discutida a criação de um ambiente de testes nas dependências da Secretaria Especial.

[Relatório de de complexidade da análise de resultado ao final do período](https://user-images.githubusercontent.com/13748586/56232181-879a4880-6056-11e9-88fc-de656cdae8d3.png)
![Relatório de de complexidade da análise de resultado ao final do período](https://user-images.githubusercontent.com/13748586/56232181-879a4880-6056-11e9-88fc-de656cdae8d3.png)


### Exploração de relações de CPF e CNPJ

- Pra quê serve (1 frase)
- Exploração inicial e capacitação da equipe
- Identificação de “ciclos" de CPFs e CNPJs
- Identificação de quebras de regras básicas: incentivador + proponente, proponente + fornecedor
- Explorações visuais
- Visita do Jackson
- Dificuldades por causa do BD incompleto
- (Mostrar exemplos de notebooks)
- Quê mais????????????????????????????

### Melhoria de performance da geração de métricas

- Motivação: demora no cálculo, complexidade da arquitetura
- Estudos para identificação de gargalos
- Refatoração da arquitetura
- Ganho de performance e precisão
- Benefícios inesperados???
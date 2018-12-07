### Introdução

Dado que analistas técnicos irão avaliar aspectos financeiros (fase de Análise Financeira) de um projeto já executado, tem-se a seguinte pergunta: quão difícil será para estes técnicos analisarem um determindo projeto em relação à outros projetos similares àquele?

A noção de dificuldade aqui está ligado com a noção de tempo de trabalho que uma pessoa iria levar para analisar o projeto, mas também está ligado com quão difícil será este tempo de trabalho. Ou seja, quanto mais complexo o projeto, mais tempo de trabalho será necessário. E quanto mais difícil este tempo de trabalho é, mais complexo o projeto.

O Salic-ML investigou o problema de estimar complexidade de um dado projeto e também implementou uma solução (sistema) para calcular esta complexidade. Este texto irá apresentar quais foram os dados e as features (características) utilizadas neste cálculo, assim como o cálculo e o algoritmo em si.

### Modelando o problema

Para implementar o sistema de análise de complexidade de projetos culturais o primeiro passo é estar bem definido por complexidade. Entendemos por complexidade a noção de quantidade tempo de trabalho um técnico precisaria para analisar o projeto e quão difícil é analisar este projeto. Após esta definição, a equipe do Salic-ML realizou um brainstorming para levantar possíveis features que influenciam diretamente ou indiretamente na complexidade financeira.

O brainstorming de features levantou 15 features, das quais 5 foram descartadas por não necessariamente influeciarem na complexidade financeira. As 10 features restante então foram consideradas relevantes para estimar a complexidade

| Itens orçamentários | 1 |
| Itens orçamentários inesperados | 0 |
| Comprovantes de pagamento | 0 |
| Preços acima da média | 0 |
| Valor a comprovar (antigo valor captado - antigo valor comprovado) | 5 |
| Valor captado | 0 |
| Projetos do mesmo proponente | 2 |
| Novos fornecedores | 1 | 
| Valor aprovado | 0 |
| Comprovantes por código de operação (TED, saque, cheque) | 5/5/1 | 
| Comprovantes com preço acima de 50% do valor aprovado | 2 |



**Anexos:**

- https://github.com/lappis-unb/salic-ml/issues/270#issuecomment-440663887
### Introdução

Dado que analistas técnicos irão avaliar aspectos financeiros (fase de Análise Financeira) de um projeto já executado, tem-se a seguinte pergunta: quão difícil será para estes técnicos analisarem um determindo projeto em relação à outros projetos similares àquele?

A noção de dificuldade aqui está ligado com a noção de tempo de trabalho que uma pessoa iria levar para analisar o projeto, mas também está ligado com quão difícil será este tempo de trabalho. Ou seja, quanto mais complexo o projeto, mais tempo de trabalho será necessário. E quanto mais difícil este tempo de trabalho é, mais complexo o projeto.

O Salic-ML investigou o problema de estimar complexidade de um dado projeto e também implementou uma solução (sistema) para calcular esta complexidade. Este texto irá apresentar quais foram os dados e as features (características) utilizadas neste cálculo, assim como o cálculo e o algoritmo em si.

### O sistema de calcular complexidade financeira de projetos culturais

**Definição de complexidade financeira**

Para implementar o sistema de análise de complexidade de projetos culturais o primeiro passo é estar bem definido o conceito de "complexidade". Entendemos por complexidade a noção de quantidade tempo de trabalho um técnico precisaria para analisar o projeto e quão difícil é analisar este projeto. Após esta definição, a equipe do Salic-ML realizou um brainstorming para levantar possíveis features que influenciam diretamente ou indiretamente na complexidade financeira.

**Levantamento de features**

O brainstorming de features levantou 15 features, das quais 5 foram descartadas por não necessariamente influenciarem na complexidade financeira. As 10 features restantes então foram consideradas relevantes para estimar a complexidade e estão listadas na *Tabela 1*. Cada feature abaixo define uma caracterísica **por projeto** que estamos interessado em estimar a complexidade.

| Feature | Significado | Relação com complexidade |
| ------------- | ------------- | ------------- |
| Itens orçamentários | Número de itens orçamentários | Quanto mais, mais complexo |
| Itens orçamentários inesperados | Número de itens incomuns presentes no projeto e número itens comuns fora do projeto |  Quanto mais, mais complexo |
| Comprovantes de pagamento | Número de comprovantes fiscais | Quanto mais, mais complexo |
| Preços acima da média | Número de itens orçamentários com preço aprovado maior do que o "normal" | Quanto mais, mais complexo |
| Valor captado | Valor total captado do proeto | Quanto mais, mais complexo |
| Projetos do mesmo proponente | Número de projetos do mesmo proponente | Quanto mais, menos complexo |
| Novos fornecedores | Número de fornecedores que nunca forneceram itens para projetos | Quanto mais, mais complexo |
| Total do valor comprovado do projeto | Total de valor comprovado do projeto | Quanto mais, mais complexo |
| Valor aprovado | Total do valor aprovado do projeto | Quanto mais, mais complexo |
| Mudanças na planilha orçamentária | Número de mudanças de preços de itens, inclusão ou remoçao de itens | Quanto mais, mais complexo |
*Tabela 1: features resultantes do brainstorming de levantamento de features (18/07/2018)*

| Feature |
| ------------- |
| Itens orçamentários |
| Itens orçamentários inesperados |
| Comprovantes de pagamento |
| Preços acima da média |
| Valor captado |
| Projetos do mesmo proponente |
| Novos fornecedores |
| Valor aprovado |
| Comprovantes por código de operação (TED, saque, cheque) |
| Comprovantes com preço acima de 50% do valor aprovado |
*Tabela 2: features novas após modificações das features da Tabela 1 (21/11/2018)*

**Anexos:**

- https://github.com/lappis-unb/salic-ml/wiki/Brainstorming-de-features-para-estimar-Complexidade-Financeira
- https://github.com/lappis-unb/salic-ml/issues/270#issuecomment-440663887

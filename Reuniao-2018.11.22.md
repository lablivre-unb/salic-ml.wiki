A reunião do dia 22 de novembro de 2018, se passou no Ministério da Cultura, na Esplanada dos Ministérios, de 9h30 à 12h30. Contou com os seguintes participantes do Lappis: Eduardo Nunes, Rodrigo Maia e Victor Moura. Bem como os servidores do MinC: Carlos (equipe de análise de objeto), Janete Silva e Rômulo Barbosa.

## Pauta
- Validar a similaridade entre projetos
- Levantar um conjunto de projetos relevantes para usarmos como baselines na similaridade
- Levantar outras dimensões de complexidade de fornecedor
- Validar a ponderação do Índice de complexidade financeira
- Links para itens orçamentários, comprovantes, ??????
- Onde encontrar no BD: Cód. do tipo de operação bancária e CPFs dos sócios dos fornecedores
- Validar SQLs

## Similaridade entre projetos

Explicamos a nossa abordagem inicial para calcular a similaridade com base nos dados financeiros mas é muito difícil validar um conceito tão abstrato assim. As reações naturais dos servidores da SEFIC foram de citar área e segmento, ou de voltar às novas métricas que estabelecemos recentemente (preços > 50%, comprovantes por operação,etc). O Rômulo sugeriu análise dos campos textuais como alternativa, mas com pouca convicção da utilidade dos resultados.

Identificamos que embora seja difícil definir similaridade entre projetos, talvez seja possível determinar a similaridade da forma de analisar tanto objeto quanto a parte financeira. Lembrando que a análise de objeto tem caráter eliminatório, ou seja, um projeto que falha no cumprimento do objeto é automaticamente reprovado sem precisar de análise financeira.

Sobretudo quando um projeto capta menos do que foi aprovado.  Não basta que o proponente execute o que está previsto na planilha orçamentária, é preciso considerar se o que o proponente executou de fato 1) é proporcional ao valor captado e 2) cumpriu o objeto de democratização da cultura. Por exemplo, se um projeto de livro captou apenas 20% do aprovado e o proponente não imprimiu nenhuma cópia e apenas pagou o projeto gráfico do livro (equilavente à 20%) o projeto é reprovado. Em outro cenário, o projeto se propunha a fazer 10 pequenos shows musicais e o proponente captou apenas 20% do aprovado. Pode ser que realizar 1 grande show musical ou 2 pequenos shows cumpra o objetivo de democratização, dependendo de análise fina por parte dos técnicos. O ponto mais importante é que o projeto precisa levar cultura à população. Em um último cenário, o projeto é composto por um produto principal e vários produtos secundários. Se o proponente captou apenas uma parte do aprovado e gastou todo o dinheiro com produtos secundários, o projeto é reprovado.

Ainda na análise de objeto existem dimensões objetivas (em BD) que podemos analisar:
- Abrangência
- Plano de distribuição, democratização de acesso e acessibilidade
- Produto cultural
- Porcentagem captada do aprovado
- Orçamento aprovado 
 
O plano de distribuição talvez seja a dimensão mais importante. Um projeto precisa respeitar a distribuição gratuita: ingressos gratuitos ou exemplares gratuitos à população. Isso deve ocorrer de forma proporcional. Voltando ao  exemplo acima, se o proponente fez apenas 2 pequenos shows musicais ao invés dos 10 shows previstos, ele deve distribuir a mesma porcentagem de ingressos gratuitos à população que estava previsto anteriormente. Note, a quantidade de ingressos gratuitos é diferente, mas a proporção é a mesma. Se o proponente distribuir uma quantidade **menor** de ingressos gratuitos, deverá justificar o motivo.

A Janete vai enviar um "manual de análise de objeto" para nos auxiliar no processo de identificar similaridades na forma de analisar os objetos de projetos diferentes. É importante ressaltar que mesmo dois projetos aparentemente parecidos tem um processo de análise muito diferente. Exemplos: show musical instrumental e show musical com cantores são coisas **radicalmente** diferentes sob a ótica da SEFIC. Outro exemplo, um projeto que foi clonado de um projeto realizado no ano anterior, como um festival musical, tende a ser diferente porque as bandas, a estrutura ou o local podem mudar de um ano para o outro. Proponentes tendem a tentar fazer eventos maiores de um ano para o outro.

## Projetos baseline de similaridade

A Janete vai nos enviar uma lista. Também podemos olhar projetos da produtora Ventura. Segundo o pessoal da SEFIC, essa empresa é extramente criteriosa, faz projetos grandes e bem estruturados.

## Complexidade do fornecedor

Precisamos avaliar a concentração de pagamentos ao mesmo fornecedor (porcentagem do projeto pago para uma única pessoa/empresa).

Também devemos ampliar o cruzamento das informações de fornecedores para verificar se eles atuam em outras etapas do processo de incentivo para o mesmo projeto. Por exemplo: incentivador, membro da CNIC, beneficiário de produto cultural (recebe ingressos gratuitos). A ocorrência disso é um problema gravíssimo. Contudo existem exceções: a CEB pode incentivar um projeto e mesmo assim ser fornecedora, já que só ela provê energia elétrica no DF. Ou, uma companhia aérea pode incentivar o projeto e o proponente pode comprar passagens aéreas com a empresa se provar que eram as opções mais baratas.

## Ponderação Índice Complexidade

**Lista de métricas revisada** (métrica -> peso):
- Itens orçamentários -> 1
- **Modificado:** Valor a comprovar (diferença entre valor captado e valor comprovado) -> 5
- Projetos do mesmo proponente -> 2
- Novos fornecedores	1
- **Modificado:** Comprovantes por TED -> 5
- **Modificado:** Comprovantes por saque -> 5
- **Modificado:** Comprovantes por cheque -> 1
- Comprovantes com extrapolação (preço) acima de 50% do valor aprovado -> 2
- **Novo:** Etapas de custo vinculado com extrapolação (preço) acima do permitido -> 4

**Métricas irrelevantes para a análise financeira**:
- Itens orçamentários inesperados (fundamental para a admissibilidade)
- Comprovantes de pagamento
- Preços acima da média (importante para a admissibilidade)
- Valor aprovado (útil para a admissibilidade?????)

Em **Valor a comprovar** é preciso mostrar os itens orçamentários que não foram comprovados. 

Em **Projetos por proponente** precisamos fazer alguns ajustes na tabela:
- Combinar as colunas *Etapa* e *Situação* em uma nova coluna *Situação* que mostre apenas o código da situação (E24, K00) e que indique o rótulo da etapa mais o rótulo da situação no tooltip da célula.
- Combinar as colunas de data em uma única coluna *Período de execução* que mostre apenas das datas de início e fim, sem horários.

Em **Comprovantes com extrapolação acima de 50% do valor aprovado** a porcentagem em si é irrelevante desde de que haja extrapolação, ou seja, extrapolar em 51% ou em 7000% não afeta a complexidade. Nessa métrica não devem ser considerados comprovantes de etapas de custos vinculados (ver abaixo). 

Em **Etapas de custo vinculado com extrapolação (preço) acima do permitido** devemos indicar se cada uma das etapas de custo vinculado: custos de administração, custos de divulgação e remuneração para captação de recursos ultrapassou a porcentagem permitida, respectivamente: 15%, 30% e 15%. Aqui devemos avaliar apenas o valor total da etapa ao invés de olhar comprovante por comprovante. Por exemplo, vamos ignorar um comprovante de impressão de cartaz (custo de divulgação) que ultrapasse 50% do valor aprovado. O que importa é que o total de custos de divulgação não ultrapasse 30% do valor aprovado para o projeto. **(Dúvida: valor aprovado ou valor captado?)**

A métrica de **comprovantes por operação** foi quebrada em 3 para facilitar a compreensão e porque tem pesos diferentes. Vários comprovantes para um mesmo cheque não aumenta a complexidade de análise por conta das automações do SALIC. Saques e TED são proporcionalmente bem mais difíceis de analisar. O número de comprovantes em uma mesma operação é irrelevante para a complexidade, já a quantidade de de operações com 2+ comprovantes aumenta a complexidade.


**Precisamos discutir sistemas.cultura.gov.br/salic_passivo em equipe.**

## Links do SALIC

**Link dos itens orçamentários:** não existe link direto para um item específico, apenas para a planilha orçamentária. Se a planilha sofreu readequações, use `salic.gov.br/projeto/#/{PRONAC}/planilha-readequada`, caso contrário `salic.gov.br/projeto/#/{PRONAC}/planilha-homologada`.

**Links dos comprovantes de pagamento:** não existe link para um detalhamento com todas as informações do comprovante de pagamento, apenas para o PDF do comprovante: `salic.gov.br/upload/abrir?id={ID_OBJETO}` (onde ID_OBJETO é uma consulta à parte) e um link para todas as relações de pagamento do projeto: `salic.gov.br/projeto/#/{PRONAC}/relacao-de-pagamento`.

## Onde encontrar no BD:
Não tivemos tempo de discutir isso.

## Validar SQLs
Não tivemos tempo de discutir isso mas o Rômulo vai revisar a documentação produzida pelo Marlon e nos enviará feedback por e-mail. Devemos fazer um ponto de controle na semana que vem para confirmar a captura desse feedback.


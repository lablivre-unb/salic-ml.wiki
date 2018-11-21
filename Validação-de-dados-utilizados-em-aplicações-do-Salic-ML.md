# Contexto

O Salic-ML faz uso de dados do SALIC para diversas aplicações de Data Science. A fonte destes dados é o banco de dados do Salic, que contém uma vasta quantidade de informações (tabelas, procedures enfim). Para garantir a qualidade e a acurácia dos resultados é necessário validar se os dados utilizados são adequados e se suas fontes de informação são corretas. Este documento propõe documentar o processo de validação destes dados.

## Planilha Aprovada

Entendemos por Planilha Aprovada o conjunto de itens de um projeto que estão atualmente aprovados, ou seja, a "última planilha aprovada", ou a "planilha aprovada ativa". 

**Atributos de interesse:** `PRONAC, idPronac, Produto de cada item, Etapa, Nome de cada item, VlSolicitado de cada item, VlSugerido de cada item, Aprovado de cada item, Mecanismo, NomeProjeto,
	   projetos.DtProtocolo, DtInicioExecucao, DtFimExecucao, SolicitadoReal`

**Métricas relacionadas**: Itens orçamentários, Itens orçamentários inesperados, Preços acima da média, Valor aprovado

**SQL utilizado:** [link para o .sql](https://github.com/lappis-unb/salic-ml/blob/master/data/scripts/planilha_aprovacao.sql)

**Dúvidas de colunas específicas:**

| Informação | Dúvida |
|---	|---	|
| SAC.dbo.vwPlanilhaAprovada.FonteRecurso | O quê quer dizer esta coluna para uma planilha aprovada? |
| SAC.dbo.vwPlanilhaAprovada.Mecanismo| O quê quer dizer esta coluna para uma planilha aprovada? |
| SAC.dbo.Projetos.DtProtocolo | Podemos utilizar esta coluna como a "Data do Projeto"? |
| SAC.dbo.tbPlanilhaAprovacao.idMunicipioDespesa | Essa informação indica que é necessário que o proponente compre o item neste município? |

## Planilha Captação

Utilizamos esta planilha para obter informações de captações de cada projeto.

**Atributos de interesse:** `NumeroRecibo, CgcCpfMecena, TipoApoio, MedidaProvisoria, DtChegadaRecibo, DtRecibo, CaptacaoReal, CaptacaoUfir`

**Métricas relacionadas**: Valor captado

**SQL utilizado:** [link para o .sql](https://github.com/lappis-unb/salic-ml/blob/master/data/scripts/planilha_captacao.sql)

**Dúvidas de colunas específicas:**

| Informação | Dúvida |
|---	|---	|
| SAC.dbo.Captacao.TipoApoio | O quê quer dizer esta coluna? |
| SAC.dbo.Captacao.MedidaProvisoria | O quê quer dizer esta coluna? |

## Planilha Comprovação

Utilizamos esta planilha para obter informações de comprovações por ítem orçamentário aprovado.

**Atributos de interesse:** `Data do Projeto, idPlanilhaAprovacao, Valor comprovado por item, CNPJ do fornedor por comprovante de cada item, Nome do fornecedor do comprovante de cada item, UF do comprovante do item, Municio do comprovante do item, CNPJ do proponente`

**Métricas relacionadas:** Comprovantes de pagamento, Valor comprovado, Novos fornecedores, Comprovantes por código de operação, Comprovantes com preço acima de 50% do valor aprovado

**SQL utilizado:** [link para o .sql](https://github.com/lappis-unb/salic-ml/blob/master/data/scripts/planilha_comprovacao.sql)

**Dúvidas de colunas específicas:**

| Informação | Dúvida |
|---	|---	|
| BDCorporativo.scSAC.tbComprovantePagamentoxPlanilhaAprovacao | Esta coluna fornece o valor comprovado por item orçamentário aprovado? |
| SAC.dbo.Projetos.CgcCpf | Esta coluna parece assumir que todos os proponentes enviam um projeto por meio de um CNPJ, isso é verdade? |
| SAC.dbo.Projetos.DtProtocolo| Utilizamos esta informação para filtrar apenas projetos a partir do ano de 2013. Esta é a maneira correta de fazer este filtro? |

## Planilha Orçamentária

Utilizamos esta planilha para obter informações de itens solicitados Vs. itens comprovados

**Atributos de interesse:** `Valor solicitado por item, Valor aprovado por item`

**Métricas relacionadas**: Itens orçamentários, Itens orçamentários inesperados, Preços acima da média, Valor aprovado

**SQL utilizado:** [link para o .sql](https://github.com/lappis-unb/salic-ml/blob/master/data/scripts/planilha_orcamentaria.sql)

**Dúvidas de colunas específicas:**

| Informação | Dúvida |
|---	|---	|
| `(z.Quantidade * z.Ocorrencia * z.ValorUnitario) as VlTotalSolicitado` onde z = SAC.dbo.tbPlanilhaProposta | Esta conta calcula o valor total solicitado do item? |
| `ROUND((k.QtItem * k.nrOcorrencia * k.VlUnitario), 2) as VlTotalAprovado, ` onde k = SAC.dbo.tbPlanilhaAprovacao | Esta conta calcula o valor total aprovado do item? |

## Planilha Aprovada versus Planilha Comprovada

Utilizamos esta planilha para comparar o valor aprovado de cada item versus o valor comprovado de item.

**Atributos de interesse:** `Valor aprovado para cada idPlanilhaAprovação, Valor comprovado para cada idPlanilhaAprovação,`

**Métricas relacionadas**: Comprovantes com preço acima de 50% do valor aprovado

**SQL utilizado:** [link para o .sql](https://github.com/lappis-unb/salic-ml/blob/master/data/scripts/planilha_aprovacao_comprovacao.sql)

**Dúvidas de colunas específicas:**

| Informação | Dúvida |
|---	|---	|
| BDCorporativo.scSAC.tbComprovantePagamentoxPlanilhaAprovacao.vlComprovado  | Esta coluna guarda o valor total comprovado por idPlanilhaAprovação do item ? |
| `ROUND((a.QtItem * a.nrOcorrencia * a.VlUnitario), 2)` | Esta coluna guarda o valor total aprovado por idPlanilhaAprovação do item ? |

<h3><u>Segundo o `sql` utilizado para esta planilha, existem apenas 139 itens cujo valor comprovado foi maior em 50% do que o valor comprovado (por idPlanilhaAprovação). Este resultado faz sentido?</h3></u>

### Planilha de Código de Operação por Comprovante

O objetivo aqui é saber onde conseguir os seguintes dados:

Para item orçamentário:
- Saber qual comprovante está associado a este item
- Para cada comprovante: qual o código de operação utilizado?
- Para cada comprovante: qual o identificador (id) da operação utilizada. Exemplo: não é suficiente saber que um comprovante foi oriundo de um cheque, queremos saber também qual dos (identificador único) cheques foi utilizado.

### Similaridade dos projetos

O objetivo aqui é: a partir de um projeto cultural, achar os projetos mais parecidos com ele.

Por "parecido" entendemos quão dois projetos se parecem em termos de sua estrutura e os produtos culturais que o projeto produz. Não estamos interessados em preços, comprovantes, financeiros, e sim em:

- Itens orçamentários do projeto
- Produtos do projeto
- Segmento do projeto
- Área do projeto

Considerando estes quatro atributos (features), nós buscamos encontrar os projetos com o maior número de intersecões  nestes atributos. Damos também pesos diferentes aos atributos: assumimos por exemplo que é mais importante dois projetos terem um produto em comum do que um item em específico em comum. Estes pesos são subjetivos e calibráveis. 
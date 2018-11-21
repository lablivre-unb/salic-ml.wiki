# Contexto

O Salic-ML faz uso de dados do SALIC para diversas aplicações de Data Science. A fonte destes dados é o banco de dados do Salic, que contém uma vasta quantidade de informações (tabelas, procedures enfim). Para garantir a qualidade e a acurácia dos resultados é necessário validar se os dados utilizados são adequados e se suas fontes de informação são corretas. Este documento propõe documentar o processo de validação destes dados.

## Planilha Aprovada

Entendemos por Planilha Aprovada o conjunto de itens de um projeto que estão atualmente aprovados, ou seja, a "última planilha aprovada", ou a "planilha aprovada ativa". 

**Atributos de interesse:** `PRONAC, idPronac, Produto de cada item, Etapa, Nome de cada item, VlSolicitado de cada item, VlSugerido de cada item, Aprovado de cada item, Mecanismo, NomeProjeto,
	   projetos.DtProtocolo, DtInicioExecucao, DtFimExecucao, SolicitadoReal`

**SQL utilizado:** [link para o .sql](https://github.com/lappis-unb/salic-ml/blob/master/data/scripts/planilha_aprovacao.sql)

**Dúvidas de colunas específicas:**

| Informação | Dúvida |
|---	|---	|
| SAC.dbo.vwPlanilhaAprovada.FonteRecurso | O quê quer dizer esta coluna para uma planilha aprovada? |
| SAC.dbo.vwPlanilhaAprovada.Mecanismo| O quê quer dizer esta coluna para uma planilha aprovada? |
| SAC.dbo.Projetos.DtProtocolo| Podemos utilizar esta coluna como a "Data do Projeto"? |

## Planilha Captação

Utilizamos esta planilha para obter informações de captações de cada projeto.

**Atributos de interesse:** `NumeroRecibo, CgcCpfMecena, TipoApoio, MedidaProvisoria, DtChegadaRecibo, DtRecibo, CaptacaoReal, CaptacaoUfir`

**SQL utilizado:** [link para o .sql](https://github.com/lappis-unb/salic-ml/blob/master/data/scripts/planilha_captacao.sql)

**Dúvidas de colunas específicas:**

| Informação | Dúvida |
|---	|---	|
| SAC.dbo.Captacao.TipoApoio | O quê quer dizer esta coluna? |
| SAC.dbo.Captacao.MedidaProvisoria | O quê quer dizer esta coluna? |
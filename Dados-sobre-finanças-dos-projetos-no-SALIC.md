| Atributo | Significado | Domínio | Tabela |
| ------------- |:-------------:| -----:| -----:|
| Valor Captado | Valor recebido de cada patrocionador (ex.: Banco do Brasil) | money | SAC.dbo.Captacao |
| Item | Nome de um item (ex.: livro) | string | SAC.dbo.tbPlanilhaItens |
| Valor Solicitado | Valor solicitado de cada item | money | SAC.dbo.tbPlanilhaProposta |
| Valor Aprovado | Valor aprovado de cada item | money | SAC.dbo.tbPlanilhaAprovacao |
| Fornecedor | Nome da empresa, serviço ou pessoa que forneceu algo | string | SAC.dbo.vwPagamentoDeFornecedorDoProjetoPorItemDetalhado |
| CNPJ do fornecedor | - | string (14)| SAC.dbo.vwPagamentoDeFornecedorDoProjetoPorItemDetalhado |
| Comprovante por item | - | Tabela | SAC.dbo.(vwPagamentoDeFornecedorDoProjetoPorItemDetalhado), BDCORPORATIVO.scSAC.tbComprovantePagamentoxPlanilhaAprovacao) |
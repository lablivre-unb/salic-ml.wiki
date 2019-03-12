Os dados utilizados na aplicação ficam na pasta /data/ (na raíz) e estão organizados da seguinte forma:
*  external/
*  interim/
*  processed/
*  raw/
*  scripts/

Os scripts são arquivos .sql que são rodados para popular tanto as models(usando a subpasta scripts/models/) no banco de dados da aplicação da api, quanto para gerar os arquivos pickle que são armazenados na pasta raw/. Esses arquivos .sql são consultas realizadas no banco do MinC. Abaixo seguem informações dos locais de origem das informações consultadas


| Atributo | Significado | Domínio | Tabela |
| ------------- |:-------------:| -----:| -----:|
| Valor Captado | Valor recebido de cada patrocionador (ex.: Banco do Brasil) | money | SAC.dbo.Captacao |
| Item | Nome de um item (ex.: livro) | string | SAC.dbo.tbPlanilhaItens |
| Valor Solicitado | Valor solicitado de cada item | money | SAC.dbo.tbPlanilhaProposta |
| Valor Aprovado | Valor aprovado de cada item | money | SAC.dbo.tbPlanilhaAprovacao |
| Fornecedor | Nome da empresa, serviço ou pessoa que forneceu algo | string | SAC.dbo.vwPagamentoDeFornecedorDoProjetoPorItemDetalhado |
| CNPJ do fornecedor | - | string (14)| SAC.dbo.vwPagamentoDeFornecedorDoProjetoPorItemDetalhado |
| Comprovante por item | - | Tabela | SAC.dbo.(vwPagamentoDeFornecedorDoProjetoPorItemDetalhado), BDCORPORATIVO.scSAC.tbComprovantePagamentoxPlanilhaAprovacao) |
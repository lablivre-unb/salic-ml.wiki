A reunião de quarta-feira, dia 04 de abril de 2018, se passou no Ministério da Cultura, no prédio Parque Cidade, de 10 às 12h. A reunião contou com os seguintes participantes: Felipe Duerno, Marlon Mendes, Marcos Ronaldo, Luciano Prestes, Ricardo Poppi, Rodrigo Maia, Felipe Camargo, Rômulo Barbosa, Nitai Bezerra, Eron, Christian e Decko.

## Objetivo

Entender o processo atual de admissão e prestação de contas do Salic.


## Retrospectiva

Na reunião da semana passada, dia 28/03/18, foi definido que o foco do projeto salic-ml seria modificado para melhoria do processo de prestação de contas, utilizando técnicas de aprendizado de máquina.


## Admissibilidade

Voltando ao processo de admissibilidade, o Salic já utiliza um sistema automatizado para validação de preço dos itens cadastrados em uma proposta: `PROCEDURE dbo.spCalcularMedianaItemOrcamentario`.

É preciso validar o modelo atual de validação automatizada e propor melhorias.

Uma possível melhoria seria a implementação de um sistema de classificação de itens da planilha orçamentária para analisar se uma determinada classe de itens (ex. custos administrativos, custos de divulgação, próprio proponente e etc) excede a porcentagem máxima permitida por lei.

rouanet.cultura.gov.br > transparência > indicadores > projetos > itens > por produto


## Prestação de Contas

A prestação de contas é dividida em duas grandes fases: 1. comprovação de objeto/física (do projeto em si, verificar se a execução do projeto é consistente com a documentação fornecida, verificar se foi especificado um projeto A e executado um projeto B) e; 2. comprovação financeira (se o capital gasto corresponde aos valores aprovados, item a item).

Tal fase é hoje o maior gargalo do proccesso administrativo de um projeto cultural.


## Banco de Dados Salic

* db.planilhaProposta: pré-projeto
* db.planilhaProjeto: proposta aceita
* db.planilhaAprovacao: é utilizada durante todo o decorrer do projeto até a prestação de contas; contém as modais

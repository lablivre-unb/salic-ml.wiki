# Disponibilização centralizada de dados
        1 - O usuário envia uma query SQL para o servidor via POST e recebe um pandas DataFrame com o resultado da query
        2 - O usuário envia uma query SQL para o servidor via POST e recebe um csv com o resultado da query
        3 - O serviço se conecta diretamente ao banco de dados em produção
        4 - Autenticação
        - Estudo sobre tecnologias (django, flask, python puro)
        - Implementação
                - Conexão com o SALIC DB
                - Aceitar queries via endpoint
                - Disponibilizar dados por download de csv
                - Integração contínua/Deploy contínuo no LAPPIS
                - Integração contínua/Deploy contínuo externos

# Validação de hipóteses
        - Estudo sobre tecnologias (spark, acoplamento)
        - Estudo sobre metodologias (HDD)                
        - Implementação
                - API de indicadores
                        - Indicadores sem ML
                        - Indicadores com ML

# Servir os indicadores
        - Estudo sobre tecnologias (django, flask, python puro)
        - Implementação
                - Endpoints
                - Comunicação com o ml

# Em um mês
- Deixar em homologação no Minc e aqui a complexidade financeira
- Como homologar e capturar feedback com os tecnicos
- Check de certo ou errado com os valores das métricas (Valida de que a métrica funciona)
- Como validar que a métrica é util?
- Investigar integração com o Google Forms (ou se tem alguma ferramenta que possa ser integrada)
- Não precisa de estar no Salic

- Entregar uma interface que recebe um projeto como entrada e tem como saída os mal cheiros da complexidade financeira

- Homologação com a SEFIC dia 13
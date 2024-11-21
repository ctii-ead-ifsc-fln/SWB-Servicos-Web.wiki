[estoque-api-distribuicao-back-e-front-final](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-distribuicao-back-e-front-final)
Esta pasta contem o script de banco de dados, arquivos jar para executar os projetos back-end e front-end pelo prompt de comando.

## Script do banco de dados
[db_estoque.sql](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/blob/main/estoque-api-distribuicao-back-e-front-final/db_estoque.sql) - O projeto foi desenvolvido com MySQL 8, portanto, esse script deve ser executado no MySQL para criar o schema de banco e as respectivas tabelas. Para executar o projeto é necessário que o servidor de banco de dados esteja executando também.

## Back-end
[estoque-api-0.0.1.jar](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/blob/main/estoque-api-distribuicao-back-e-front-final/estoque-api-0.0.1.jar) - Para executar o arquivo jar pelo prompt de comando é necessário ter o [Java instalado](http://) e as variáveis de ambiente para Java configuradas [Como configurar variáveis de ambiente para Java?](http://). <br>
Tendo o Java instalado e as variáveis de ambiente configuradas, agora você pode executar os projetos. <br><br>

Você pode executar o projeto **back-end** de duas maneiras: <br>
**1) Iniciando o servidor back-end com as configurações padrão:** <br>
No prompt de comando, no local onde está o arquivo **jar**, digite o seguinte comando: <br><br>
`java -jar estoque-api-0.0.1.jar` <br><br>
Na configuração padrão: <br><br>
_**Banco de dados**_: <br>
**O nome do banco (schema)**: db_estoque <br>
**Usuário:** root <br>
**Password:** admin <br><br>
_**Porta do servidor**_: <br>
**server.port**=8081 <br>

Com essas configuração o servidor é executado com domínio localhost:8081 <br><br>

**2) Passando argumentos para inicializar o servidor** <br>
No local onde se encontra o arquivo **jar** digite a seguinte instrução: <br><br>
`java -jar estoque-api-0.0.1.jar --spring.datasource.username=root --spring.datasource.password=admin --server.port=9091` <br><br>

No comando acima o servidor é iniciado na porta 9091 (_**server.port=9091**_) e são informadas as propriedades _**username=root**_ e _**password=admin**_ para acessar o banco de dados, onde, você deve informar o usuário e senha de acesso do seu servidor de banco de dados. Iniciar com suas próprias configurações é útil para iniciar o **back-end** de forma mais dinâmica.<br><br>

## Front-end



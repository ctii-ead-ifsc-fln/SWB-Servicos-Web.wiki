[Voltar para home](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/wiki) <br><br>

**[estoque-api-distribuicao-back-e-front-final](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-distribuicao-back-e-front-final)**
Esta pasta contem o script de banco de dados, arquivos jar para executar os projetos back-end e front-end pelo prompt de comando.

## Script do banco de dados
[db_estoque.sql](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/blob/main/estoque-api-distribuicao-back-e-front-final/db_estoque.sql) - O projeto foi desenvolvido com MySQL 8, portanto, esse script deve ser executado no MySQL para criar o schema de banco e as respectivas tabelas. **Para executar o projeto é necessário que o servidor de banco de dados esteja executando também**.

## Back-end
[estoque-api-0.0.1.jar](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/blob/main/estoque-api-distribuicao-back-e-front-final/estoque-api-0.0.1.jar) - Para executar o arquivo jar pelo prompt de comando é necessário ter o [Java instalado](https://www.oracle.com/br/java/technologies/downloads/) e as variáveis de ambiente para Java configuradas. ([Como configurar variáveis de ambiente para Java?](https://youtu.be/QvPqGpe2pJs?si=w2Wl78ujrnqWADBW)). <br>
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

No comando acima o servidor é iniciado na porta 9091 (_**server.port=9091**_) e são informadas as propriedades _**username=root**_ e _**password=admin**_ para acessar o banco de dados, onde, você deve informar o usuário e senha de acesso do seu servidor de banco de dados. **Atenção**, caso você não use senha para acessar o servidor de banco de dados, o parâmetro deverá ser informado mesmo assim, porém, sem valor: _**password=**_ <br>
Iniciar com suas próprias configurações é útil para iniciar o **back-end** de forma mais dinâmica.<br><br>

## Front-end
[estoque-api-fron-end-app-0.0.1.jar](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/blob/main/estoque-api-distribuicao-back-e-front-final/estoque-api-fron-end-app-0.0.1.jar)
A aplicação **front-end** é um CRUD para cadastro de **Fornecedores**. Com o **back-end** executando, tudo o que precisamos é iniciar o server da aplicação **front-end**. Para isso, no prompt de comando, no local do arquivo **jar**, execute o seguinte comando: <br><br>

**1) Para iniciar com a configuração padrão na porta 8080:** <br><br>
`java -jar estoque-api-fron-end-app-0.0.1.jar` <br><br>

**2) Para iniciar o servidor do **front-end** em outra porta:** <br><br>
`java -jar estoque-api-fron-end-app-0.0.1.jar --server.port=9090` <br><br>

No comando acima o server do **front-end** vai iniciar na porta **9090**.

Com o server do **front-end** em execução, agora você pode iniciar as requisições para **CRUD de Fornecedores** a partir do seu navegador favorito. <br>
**Formas de iniciar a aplicação no navegador:**
**1) se você iniciou o server do **back-end** usando a porta padrão **8081**, basta requisitar na barra de endereço do seu navegador a seguinte URL: <br>
`localhost:9090` onde, 9090 é número da porta usada para iniciar o servidor do **front-end**, ou <br>
`localhost:8080` caso tenha iniciado o server na porta padrão. <br>

**2) Se você iniciou o server do **back-end** em outra porta que **não tenha sido a 8081**, será necessário indicar o domínio em um parâmetro na URL da requisição: <br>
`http://localhost:9090/?API_BASE_URL=http://localhost:9091` <br><br>
Onde **API_BASE_URL** é uma variável para indicar o domínio do servidor. <br><br>


## Usando Swagger para conhecer os endpoints da API
Você pode usar **Swagger** para conhecer a documentação e os endpoints da API. Para isso no seu navegador, com o servidor **back-end** em execução, informe a seguinte URL: <br>

`http://localhost:8081/swagger-ui/index.html` <br>
Caso tenha iniciado o servidor em outra porta, substitua **8081** pelo número da porta escolhida para executar o server.<br>









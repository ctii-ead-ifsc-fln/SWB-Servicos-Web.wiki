# Bem-vindos ao wiki da disciplina de Servicos Web (SWB)!

Aqui você encontra uma breve descrição de cada Projeto desenvolvido durante os estudos.

## Exemplos para consumir a API ViaCEP
[buscacep-web-01](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/buscacep-web-01) - exemplo para consumir a API ViaCEP - é um exemplo mais simples com html e js.<br>
[buscacep-web-02](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/buscacep-web-02) - exemplo para consumir a API ViaCEP - é um exemplo mais simples com html e js, com uma leve melhorada com CSS.<br>
[buscacep-web-03](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/buscacep-web-03) - exemplo para consumir a API ViaCEP - é um exemplo mais simples com html e js, com aplicação de bootstrap.<br><br>

## Criando as primeiras Web APIs
[estoque-api](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api) - primeira API REST com GetMapping.<br>
[estoque-api-01](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-01) - Neste projeto é mostrado como obter uma coleção de dados. São implementadas a classe de domínio (model) e controller.<br>

## Começando com acesso a banco de dados
[estoque-api-02](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-02) - Neste projeto é adicionada a dependência para conexão ao banco de dados MySQL no arquivo pom.xml, e também são definidas as propriedades para criar/conectar a uma base de dados (schema) do MySQL.<br> **Observação:** Nesta etapa do projeto, opcionalmente, da para introduzir **LOMBOK**. Isso requer a instalação de uma extensão no STS (IntelliJ já tem). No link a seguir há um tutorial para configurar lombok no STS: [ia-tec-development](https://ia-tec-development.medium.com/lombok-como-instalar-na-spring-tool-suite-4-ide-48defb1d0eb9)<br>
[estoque-api-03-flyway-1](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-03-flyway-1) - Nesta etapa é incluída as dependências para uso de Flyway. Também são criados alguns scripts para criação e atualização da base de dados usando Flyway. Os scripts estão disponíveis na **db/migration**  em **resources**.<br>

## Simulando Persistência de dados - um exemplo CRUD com dados em memória <br>
[Projeto Web API - CRUD em memória](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/wiki/Estrutura-de-um-projeto-para-REST-API-%E2%80%90-CRUD-em-mem%C3%B3ria)<br>

## Persistência de dados em banco de dados<br>
### Script de criação do banco de dados para quem não for utilizar Flyway
[estoque-api-script-banco-de-dados](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-script-banco-de-dados) <br>

### Projetos para CRUD de Categoria
[estoque-api-04-mor-categoria](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-04-mor-categoria) - Projeto com as declarações para mapeamento objeto-relacional da entidade Categoria. O projeto contempla uma pesquisa JPQL de todos os registros da tabela Categoria da base de dados a partir do Controller.<br>
[estoque-api-05-repository-categoria](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-05-repository-categoria) - Neste projeto foi implementado CategoriaRepository, o padrão repository do SDJPA para a entidade Categoria. Também foi declarada a propriedade **spring.jpa.show-sql=true** para visualizar as instruções SQL no console da IDE durante a execução do projeto. Na classe **CategoriaController** foi declarado um objeto **CategoriaRepository** para usar as implementações de _repository_.<br>
[estoque-api-06-repository-pesquisa-id](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-06-repository-pesquisa-id#:~:text=05%2Drepository%2Dcategoria-,estoque%2Dapi%2D06%2Drepository%2Dpesquisa%2Did,-.mvn/wrapper) - Neste projeto é abordado o uso de Query Methods do SDJPA. É realizada uma pesquisa de categoria por id por meio do método **findById**. <br>
[estoque-api-07-repository-pesquisa-descricao](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-07-repository-pesquisa-descricao#:~:text=repository%2Dpesquisa%2Did-,estoque%2Dapi%2D07%2Drepository%2Dpesquisa%2Ddescricao,-.mvn/wrapper) - Nesse projeto uma demonstração da implementação de métodos personalizados na classe **CategoriaRepository** para pesquisa usando **Query Methods** (**findByDescricao**).<br>
[estoque-api-08-repository-insert](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-08-repository-insert) - Esta etapa do projeto contempla a implementação de um método para salvar objeto Categoria no banco de dados por meio de _repository_. É utilizado **@PostMapping** para mapeamento de requisição HTTP POST.<br>
[estoque-api-09-repository-update-put](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-09-repository-update-put) - Implementação do método **atualizar** na classe **CategoriaController** e mapeamento da requisição HTTP PUT por meio de **@PutMapping**.<br>
[estoque-api-10-repository-delete](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-10-repository-delete) - Implementação do método **remover** na classe **CategoriaController** e mapeamento HTTP DELETE por meio de **DeleteMapping**. A remoção de um registro se dá por meio do id da categoria.<br>

### Projetos para CRUD de Produto
[estoque-api-11-migration-produto](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-11-migration-produto) - Neste projeto foi criado um script para criar a tabela [Produto](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/blob/main/estoque-api-11-migration-produto/src/main/resources/db/migration/V004__create_table_produto.sql) com **flyway**. _Destaque_: O flyway tem mostrado uma falha ao executar o script, portanto, foi necessário inserir o método **_cleanMigrationStrategy()_** na classe [EstoqueApiApplication.java](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/blob/main/estoque-api-11-migration-produto/src/main/java/br/edu/ifsc/fln/vendas/EstoqueApiApplication.java) [Fonte da solução](https://stackoverflow.com/questions/37462550/flyway-repair-with-spring-boot). <br>
[estoque-api-12-mor-produto](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-12-mor-produto) - Neste projeto foi criada a classe Produto com as anotações para o MOR. <br>
[estoque-api-13-repository-produto](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-13-repository-produto) - Implementação da Interface **ProdutoRepository** e do controller **ProdutoController** declarados como componentes Spring (_**@Repository**_ e _**@RestController**_) com o método listar declarado como endpoint para listar todos os produtos.<br>
[estoque-api-14-repository-produto-pesquisa-id](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-14-repository-produto-pesquisa-id) - Implementação do método para pesquisar produto por id (**findById**) para requisição HTTP GET. <br>
[estoque-api-15-repository-produto-insert](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-15-repository-produto-insert) - Implementação de um método para salvar objeto Produto associado a uma Categoria no banco de dados por meio de _repository_. É utilizado **@PostMapping** para mapeamento de requisição HTTP POST.<br>
[estoque-api-16-repository-produto-insert2](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-16-repository-produto-insert2) - O projeto anterior foi melhorado para fazer uma busca imediata da categoria associada ao produto, de modo a preencher os dados da categoria associada ao produto, evitando que os valores dos atributos desta entidade, exceto id, permaneçam nulos no retorno. <br>
[estoque-api-17-repository-produto-update](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-17-repository-produto-update) - Implementação do _**endpoint**_ para atualização de dados do Produto.<br>
[estoque-api-18-repository-produto-delete](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-18-repository-produto-delete) - _**endpoint**_ para remoção de produtos.<br>

### Projetos para CRUD de Fornecedor
[estoque-api-19-migration-fornecedor](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-19-migration-fornecedor) - Implementação do script sql _**V005__create_table_fornecedor_alter_produto.sql**_ para Flyway migration.<br>
[estoque-api-20-mor-fornecedor](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-20-mor-fornecedor) - Mapeamento Objeto-Relacional bidirecional _**@ManyToOne**_ e _**@OneToMany**_. <br>
[estoque-api-21-repository-fornecedor](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-21-repository-fornecedor) - Implementação das classes **FornecedorRepository** e **FornecedorController**. <br>
[estoque-api-22-repository-fornecedor-pesquisa-id](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-22-repository-fornecedor-pesquisa-id) - Neste projeto a implementação do _**endpoint**_ para pesquisar fornecedor por id.<br>
[estoque-api-23-repository-fornecedor-crud](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-23-repository-fornecedor-crud) - Neste projeto você vai encontrar, na classe **FornecedorController**, a implementação dos _**endpoints**_ para inserção, atualização e exclusão de fornecedor.<br>

### Projetos para controle e movimentação do Estoque
[estoque-api-24-migration-estoque](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-24-migration-estoque) - Flyway migration para a criação da tabela Estoque.<br>
[estoque-api-25-mor-estoque-produto](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-25-mor-estoque-produto) - Implementação da classe **Estoque**, **enum ESituacao** e ajustes na classe **Produto**, todas do pacote **domain**, com as anotações de mapeamento objeto-relacional do SDJPA. <br>
[estoque-api-26-estoque-movimentacao](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-26-estoque-movimentacao) - endpoints na classe **ProdutoController** para movimentação de estoque. Métodos _**reporEstqoue**_ e _**retirarEstoque**_.<br>

### Otimização do projeto
[estoque-api-27-lombok](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-27-lombok) - Aplicação do projeto _**Lombok**_ para criação de códigos _**boilerplate**_.<br>
[estoque-api-28-request-mapping](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-28-request-mapping) - Uso da anotação _**@RequestMapping**_ para otimizar as declarações de mapeamentos dos _**endpoints**_ da API (**GetMapping, PutMapping, PostMapping, DeleteMapping,...**). <br>
[estoque-api-29-jakarta-bean-validation](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-29-jakarta-bean-validation) - Aplicação do Jakarta Bean Validation nas classes de domínio _**(@NotBlank, @NotNull, @Size, @Email, etc.)**_ e uso de _**@Valid**_ nas classes controllers. <br>
[estoque-api-30-exceptions](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-30-exceptions) - Criação do pacote _**exceptions**_ e da classe _**NegocioEstoqueException**_ para o tratamento de exceções personalizadas. Neste caso, o tratamento para evitar que o mesmo email seja utilizado por **fornecedores** diferentes. O tratamento foi realizado nos métodos **inserir** e **atualizar** da classe **FornecedorController**.<br>
[estoque-api-31-domain-service](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-31-domain-service) - Neste projeto são criadas as classes de serviço de domínio _**(Domain Service)**_: **CadastroProdutoService**, **CadastroCategoriaService**, **CadastroFornecedorService** e **MovimentacaoDeEstoqueService**. Para o uso dessas classes as classes _**controllers**_ foram atualizadas também.<br>
[estoque-api-32-dto-representation-model](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-32-dto-representation-model) - Este projeto traz um exemplo de classes de modelo de representação de recursos, implementadas por meio do padrão DTO (_**Data Transfer Object**_). Para demonstração, a classe **ProdutoDTO** e a modificação do método _**pesquisar**_ da classe **ProdutoController** fazem uso de DTO.<br>
[estoque-api-33-dto-model-mapper](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-33-dto-model-mapper) - Este projeto faz uso da biblioteca [ModelMapper](https://modelmapper.org/getting-started/) para evitar código _boilerplate_ quando da necessidade de mapear dados da classe de modelo de domínio (Produto) para modelo de representação de recurso (ProdutoDTO). As implementações foram realizadas na classe **ModelMaperConf** e ajustes foram realizados na classe **ProdutoDTO** e no método **pesquisar** da classe **ProdutoController** para fazer uso de **ModelMapper**, além é claro, da adição da dependência no **pom.xml**.<br>
(estoque-api-34-documentacao-swagger)[https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/estoque-api-34-documentacao-swagger] - Aplicação de [Swagger](https://swagger.io/) para documentação e testes dos _**endpoints**_ da API. Para fins de demonstração, apenas a classe **ProdutoController** foi anotada com declarações **Swagger**. No entanto, mesmo aquelas não anotadas tem a documentação gerada automaticamente, porém, com um nível de detalhamento menor. O uso de **Swagger** no projeto requer a adição de uma dependência no arquivo _**pom.xml**_.<br>






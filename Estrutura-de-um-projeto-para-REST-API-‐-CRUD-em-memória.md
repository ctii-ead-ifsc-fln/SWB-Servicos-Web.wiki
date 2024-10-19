# API REST com CRUD em memória <br>
Este projeto visa apresentar a estrutura do projeto para uma aplicação REST atender requisições CRUD de uma entidade. Para fins de demonstração o projeto apenas contempla as operações em uma List na memória e não envolve ainda acesso a banco de dados.<br>

**Nome do projeto:** **** <br>

**Pacotes do projeto:** <br>
* **controller** - controller da API REST (classe ProdutoController) - atende ao **controller** no padrão MVC.
* **domain** - classes de domínio (classe Produto) - entidade de negócio, faz parte  do **model** no padrão MVC.
* **service** - classes de serviço para atender requisições do controller (ProdutoService) - é onde estão contidos os métodos para CRUD na Lista. Também faz parte do **model** no padrão MVC para a API.<br>

A seguir a classe **ProdutoCrudMemoriaApiApplication** com método _**main**_ responsável por iniciar a aplicação. <br>
```java
package br.edu.ifsc.fln;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProdutoCrudMemoriaApiApplication {

	public static void main(String[] args) {
		SpringApplication.run(ProdutoCrudMemoriaApiApplication.class, args);
	}

}
```

A classe de domínio **Produto** com uso do framework **Lombok**.
[Acesse as aqui as instruções para configurar o Lombok no STS.](https://ia-tec-development.medium.com/lombok-como-instalar-na-spring-tool-suite-4-ide-48defb1d0eb9)
```java
package br.edu.ifsc.fln.domain;

import java.math.BigDecimal;

import lombok.Getter;
import lombok.Setter;


//instruções para instação lombok - https://ia-tec-development.medium.com/lombok-como-instalar-na-spring-tool-suite-4-ide-48defb1d0eb9
@Getter
@Setter
public class Produto {
	private int id;
	private String nome;
	private String descricao;
	private BigDecimal valor;
	private int quantidade;
}

```

# API REST com CRUD em memória <br><b><b><b>[voltar para home](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/wiki)<br>
Este projeto visa apresentar a estrutura do projeto para uma aplicação REST atender requisições CRUD de uma entidade. Para fins de demonstração o projeto apenas contempla as operações em uma List na memória e não envolve ainda acesso a banco de dados.<br>
O projeto foi desenvolvido na IDE STS com Maven e usa as seguintes dependências: **Spring Web**, **DevTools** e **Lombok**.

**Nome do projeto:** [produto-crud-memoria-api](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/tree/main/produto-crud-memoria-api) <br>

**Pacotes do projeto:** <br>
* **controller** - controller da API REST (classe ProdutoController) - atende ao **controller** no padrão MVC.
* **domain** - classes de domínio (classe Produto) - entidade de negócio, faz parte  do **model** no padrão MVC.
* **service** - classes de serviço para atender requisições do controller (ProdutoService) - é onde estão contidos os métodos para CRUD na Lista. Também faz parte do **model** no padrão MVC para a API.<br>

A seguir a classe **ProdutoCrudMemoriaApiApplication.java** com método _**main**_ responsável por iniciar a aplicação. <br>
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

A classe de domínio **Produto.java** com uso do framework **Lombok**.<br>
[Acesse as aqui as instruções para configurar o Lombok no STS.](https://ia-tec-development.medium.com/lombok-como-instalar-na-spring-tool-suite-4-ide-48defb1d0eb9)<br>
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

Abaixo a classe de serviço **ProdutoService.java**.
```java
package br.edu.ifsc.fln.service;

import java.util.ArrayList;
import java.util.List;

import org.springframework.stereotype.Service;

import br.edu.ifsc.fln.domain.Produto;

@Service
public class ProdutoService {
	List<Produto> produtos = new ArrayList<>();
	
	public Produto create(Produto produto) {
		produtos.add(produto);
		return produtos.get(produtos.size()-1);
	}
	
	public List<Produto> getAll() {
		return produtos;
	}
	
	public Produto get(int id) {
		for (Produto p: produtos) {
			if (p.getId() == id) {
				return p;
			}
		}
		return null;
	}
	
	public void delete(int id) {
		for (Produto p: produtos) {
			if (p.getId() == id) {
				produtos.remove(p);
				return;
			}
		}
	}
	
	public Produto update(Produto produto) {
		for (int i = 0; i < produtos.size(); i++) {
			if (produtos.get(i).getId() == produto.getId()) {
				produtos.set(i, produto);
				return produtos.get(i);
			}
		}
		return null;
	}
}
```

A seguir a classe de controller **ProdutoController.java**.
```java
package br.edu.ifsc.fln.controller;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import br.edu.ifsc.fln.domain.Produto;
import br.edu.ifsc.fln.service.ProdutoService;

@RestController
@RequestMapping("/produto")
public class ProdutoController {
	@Autowired
	private ProdutoService produtoService;
	
	@PostMapping("/novo")
	public Produto create(@RequestBody Produto produto) {
		return produtoService.create(produto);
	}
	
	@GetMapping("/todos")
	public List<Produto> getAll() {
		return produtoService.getAll();
	}
	
	@GetMapping("/get/id/{id}")
	public Produto get(@PathVariable int id) {
		return produtoService.get(id);
	}
	
	@DeleteMapping("/remove/id/{id}")
	public void delete(@PathVariable int id) {
		produtoService.delete(id);
	}
	
	@PutMapping("/atualiza") 
	public Produto update(@RequestBody Produto produto) {
		return produtoService.update(produto);
	}
	
}

``` 
Por fim o arquivo **pom.xml**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>3.3.4</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>br.edu.ifsc.fln</groupId>
	<artifactId>produto-crud-memoria-api</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>produto-crud-memoria-api</name>
	<description>Exemplo simples de CRUD em List na memória</description>
	<url/>
	<licenses>
		<license/>
	</licenses>
	<developers>
		<developer/>
	</developers>
	<scm>
		<connection/>
		<developerConnection/>
		<tag/>
		<url/>
	</scm>
	<properties>
		<java.version>17</java.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
				<configuration>
					<excludes>
						<exclude>
							<groupId>org.projectlombok</groupId>
							<artifactId>lombok</artifactId>
						</exclude>
					</excludes>
				</configuration>
			</plugin>
		</plugins>
	</build>

</project>

```

Projeto pronto? É hora de executar e experimentar os endpoints com Postman. <br>
Não conhece o Postman, lhe convido para acessar o [Curso Testando APIs do Zero de Vinícius Pessoni](https://youtu.be/8KsDpCpUPqI?si=HZfBZAteeDso260N)<br>

1. Criando novos produtos <br>
[criando-novo-produto-com-post](https://drive.google.com/file/d/17m-CgVR5q8SnuIdgn8iTAt0ZIX_W3u4I/view?usp=sharing)<br>

2. Pesquisando a lista de produtos <br>
[pesquisando-todos-produtos-com-get](https://drive.google.com/file/d/1-uh2zWofZZQ_X3zgV8Pi7BZWoq5fuuqq/view?usp=sharing)<br>

3. Pesquisando um produto por id<br>
[pesquisando-produto-por-id-com-get](https://drive.google.com/file/d/1aHzVkbAx6jvOZqCuvMWhoLYKuFhzEYg1/view?usp=sharing)<br>

4. Atualizando os dados de um produto<br>
[atualizando-produto-com-put](https://drive.google.com/file/d/1Iz6X1tCFjwU_3YPM_HosRSPQ3bS15ZWk/view?usp=sharing)<br>

5. Removendo um produto por id<br>
[removendo-produto-com-delete](https://drive.google.com/file/d/1O4_ZZYVOq_HtJpYYM0qBYEMufYrLuezh/view?usp=sharing)<br>


[voltar para home](https://github.com/ctii-ead-ifsc-fln/SWB-Servicos-Web/wiki)<br>



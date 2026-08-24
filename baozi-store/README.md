# Baozi Store API

API REST simples desenvolvida em **Java + Spring Boot** para a atividade prática da disciplina
Desenvolvimento Web Back-End (UNINTER). Controla clientes, produtos e pedidos de uma loja fictícia
de pãozinho chinês.

## Tecnologias
- Java 17
- Spring Boot 3.3.2
- Spring Data JPA
- Banco H2 (em memória, relacional) — pronto para trocar por MySQL/MariaDB
- Maven

## Como rodar

```bash
mvn spring-boot:run
```

A API sobe em `http://localhost:8080`.
Console do H2 (opcional, para ver as tabelas): `http://localhost:8080/h2-console`
(JDBC URL: `jdbc:h2:mem:baozistore`, usuário `sa`, senha em branco)

Para usar MySQL/MariaDB no lugar do H2, edite `src/main/resources/application.properties`
conforme os comentários no próprio arquivo e adicione a dependência do driver MySQL no `pom.xml`.

## Estrutura do projeto

```
src/main/java/com/baozistore/baozistore/
 ├── model/        -> Cliente, Produto, Pedido (entidades JPA)
 ├── repository/   -> ClienteRepository, ProdutoRepository, PedidoRepository
 └── controller/   -> ClienteController, ProdutoController, PedidoController
```

## Endpoints

### Cliente (`/clientes`)
| Método | URL             | Descrição          |
|--------|-----------------|---------------------|
| POST   | /clientes       | Criar cliente       |
| GET    | /clientes       | Listar todos        |
| GET    | /clientes/{id}  | Buscar por ID       |
| PUT    | /clientes/{id}  | Atualizar (opcional)|
| DELETE | /clientes/{id}  | Apagar              |

Exemplo de corpo (POST):
```json
{
  "nome": "Nome + RU",
  "clienteDesde": "2026-01-15"
}
```

### Produto (`/produtos`)
| Método | URL             | Descrição          |
|--------|-----------------|---------------------|
| POST   | /produtos       | Criar produto       |
| GET    | /produtos       | Listar todos        |
| GET    | /produtos/{id}  | Buscar por ID       |
| PUT    | /produtos/{id}  | Atualizar (opcional)|
| DELETE | /produtos/{id}  | Apagar              |

Exemplo de corpo (POST):
```json
{
  "nome": "Pão Chinês",
  "preco": 8.50,
  "estoque": true
}
```

### Pedido (`/pedidos`)
| Método | URL             | Descrição          |
|--------|-----------------|---------------------|
| POST   | /pedidos        | Criar pedido        |
| GET    | /pedidos        | Listar todos        |
| GET    | /pedidos/{id}   | Buscar por ID       |
| PUT    | /pedidos/{id}   | Atualizar (opcional)|
| DELETE | /pedidos/{id}   | Apagar              |

Exemplo de corpo (POST) — use os IDs retornados ao criar o cliente e o produto:
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 5
}
```

## Roteiro sugerido para os testes no Postman (prints obrigatórios no PDF)

1. **POST /clientes** — criar o cliente com nome = "Seu Nome + RU"
2. **POST /produtos** — criar o produto "Pão Chinês"
3. **POST /pedidos** — criar o pedido usando os IDs do cliente e produto criados
4. **GET /clientes**, **GET /produtos**, **GET /pedidos** — listagem geral
5. **GET /clientes/{id}**, **GET /produtos/{id}**, **GET /pedidos/{id}** — consulta por ID
6. **DELETE /clientes/{id}** (ou de outra entidade) — apagar

Capture a tela de cada requisição (corpo enviado + resposta) no Postman e cole no PDF final.

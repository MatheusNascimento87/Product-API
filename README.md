# 🛒 Product API

API RESTful desenvolvida com **Java 17** e **Spring Boot 3** para gerenciamento de produtos.  
O projeto segue boas práticas de desenvolvimento e adota o **Modelo de Maturidade de Richardson (RMM)** para estruturação dos endpoints.  

---

## 🚀 Tecnologias utilizadas
- **Java 17**
- **Spring Boot 3**
- **Spring Data JPA**
- **Spring HATEOAS**
- **PostgreSQL**
- **Jakarta Validation**

---

## 📂 Estrutura de pastas

src/main/java/com/example/productAPI<br>
  ├── controllers # Controladores REST (ex: ProductController)<br>
  ├── dtos # Objetos de transferência de dados (DTOs)<br>
  ├── models # Modelos / Entidades JPA<br>
  └── repositories # Interfaces de repositórios<br>


---

## ⚙️ Endpoints

### 🔹 Listar todos os produtos
### **GET /products**<br>
**Resposta (200 OK):**
```json
[
  {
    "idProduct": "uuid",
    "name": "Notebook",
    "value": 3500.00,
    "_links": {
      "self": { "href": "http://localhost:8080/products/{id}" }
    }
  }
]
```
### 🔹 Obter um produto por ID
### GET /products/{id}
```Json
{
  "idProduct": "uuid",
  "name": "Notebook",
  "value": 3500.00,
  "_links": {
    "Products List": { "href": "http://localhost:8080/products" }
  }
}
```
### 🔹 Obter um produto por ID
### GET /products/{id}
```Json
{
  "idProduct": "uuid",
  "name": "Notebook",
  "value": 3500.00,
  "_links": {
    "Products List": { "href": "http://localhost:8080/products" }
  }
}
```
### 🔹 Criar um novo produto
### POST /products
### Body (JSON):
```Json
{
  "name": "Mouse Gamer",
  "value": 150.00
}
```
### Resposta (201 CREATED):
```Json
{
  "idProduct": "uuid",
  "name": "Mouse Gamer",
  "value": 150.00
}
```
### 🔹 Atualizar um produto existente
### PUT /products/{id}
### Body (JSON):
```Json
{
  "name": "Mouse Gamer RGB",
  "value": 180.00
}
```
### 🔹 Deletar um produto
### DELETE /products/{id}
### Resposta (200 OK):
```Json
"Product has been deleted"
```
## 🛠️ Como executar o projeto
1. Clone este repositório:
```bash
git clone https://github.com/MatheusNascimento87/product-api.git
```
2. Acesse a pasta do projeto:
```bash
cd product-api
```
3. Configure o PostgreSQL no arquivo application.properties ou application.yml:
```bash
spring.datasource.url=jdbc:postgresql://localhost:5432/productdb
spring.datasource.username=seu-usuario
spring.datasource.password=sua-senha
spring.jpa.hibernate.ddl-auto=update
```
4. Execute a aplicação:
```bash
./mvnw spring-boot:run
```
5. A API estará disponível em:
```bash
http://localhost:8080/products
```
## 📌 Próximos passos

Adicionar testes unitários com JUnit 5 e Mockito

Documentar a API com Swagger / OpenAPI

Implementar autenticação com Spring Security

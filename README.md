# Auth Usuários
![GitHub repo size](https://img.shields.io/github/repo-size/samuelmsilva2v/auth-usuarios?style=for-the-badge)
![GitHub language count](https://img.shields.io/github/languages/count/samuelmsilva2v/auth-usuarios?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/samuelmsilva2v/auth-usuarios?style=for-the-badge)
![GitHub stars](https://img.shields.io/github/stars/samuelmsilva2v/auth-usuarios?style=for-the-badge)

[🇺🇸 Read in English](#auth-users)

🖥️ API RESTful desenvolvida em Spring Boot para criação e autenticação de usuários via e-mail e senha, com token JWT e um evento publicado no RabbitMQ a cada novo cadastro.

> Projeto de portfólio / estudo pessoal. Por ser um projeto de estudo, as credenciais ficam direto no `application.properties` — isso não é o padrão indicado para produção (o ideal ali é usar variáveis de ambiente).

### Tecnologias utilizadas
- Java 21
- Spring Boot 3
- Spring Data JPA / Hibernate
- PostgreSQL
- JWT (autenticação)
- RabbitMQ (evento de usuário cadastrado)
- Swagger / OpenAPI (documentação)
- Maven

## Endpoints
| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/api/usuarios/criar` | Cadastra um novo usuário e publica um evento na fila do RabbitMQ |
| POST | `/api/usuarios/autenticar` | Autentica o usuário e retorna um token JWT (expira em 15 minutos) |

Exemplo de corpo da requisição (`/criar`):
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "SenhaForte123"
}
```

## Configuração e Execução

### 1. Clone o repositório:
```bash
git clone https://github.com/samuelmsilva2v/auth-usuarios.git
cd auth-usuarios
```

### 2. Configure o banco e a fila:
Ajuste `src/main/resources/application.properties` com as credenciais do seu PostgreSQL e de uma instância RabbitMQ (local ou um serviço como o CloudAMQP).

### 3. Instale as dependências:
```bash
mvn clean install
```

### 4. Execute o projeto:
```bash
mvn spring-boot:run
```

### 5. Acesse a aplicação:
- Documentação da API: http://localhost:8081/swagger-ui/index.html

---

# Auth Users
[🇧🇷 Leia em Português](#auth-usuários)

🖥️ RESTful API developed in Spring Boot for user creation and authentication via email and password, with JWT tokens and an event published to RabbitMQ on every new sign-up.

> Personal portfolio / study project. Since this is a study project, credentials live directly in `application.properties` — that's not the recommended pattern for production (environment variables would be the way to go there).

### Technologies used
- Java 21
- Spring Boot 3
- Spring Data JPA / Hibernate
- PostgreSQL
- JWT (authentication)
- RabbitMQ (user-created event)
- Swagger / OpenAPI (documentation)
- Maven

## Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/usuarios/criar` | Creates a new user and publishes an event to the RabbitMQ queue |
| POST | `/api/usuarios/autenticar` | Authenticates the user and returns a JWT token (expires in 15 minutes) |

Example request body (`/criar`):
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "SenhaForte123"
}
```

## Configuration and Execution

### 1. Clone the repository:
```bash
git clone https://github.com/samuelmsilva2v/auth-usuarios.git
cd auth-usuarios
```

### 2. Set up the database and the queue:
Update `src/main/resources/application.properties` with your PostgreSQL credentials and a RabbitMQ instance (local or a service like CloudAMQP).

### 3. Install the dependencies:
```bash
mvn clean install
```

### 4. Run the project:
```bash
mvn spring-boot:run
```

### 5. Access the application:
- API Documentation: http://localhost:8081/swagger-ui/index.html

# Auth Usuários
![GitHub repo size](https://img.shields.io/github/repo-size/samuelmsilva2v/auth-usuarios?style=for-the-badge)
![GitHub language count](https://img.shields.io/github/languages/count/samuelmsilva2v/auth-usuarios?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/samuelmsilva2v/auth-usuarios?style=for-the-badge)
![GitHub stars](https://img.shields.io/github/stars/samuelmsilva2v/auth-usuarios?style=for-the-badge)

[🇺🇸 Read in English](#auth-users)

🖥️ API RESTful desenvolvida em Spring Boot para criação e autenticação de usuários via e-mail e senha, com token JWT e um evento publicado no RabbitMQ a cada novo cadastro.

> Projeto de portfólio / estudo pessoal.

O evento de cadastro vai para a fila `usuarios`. Nenhum projeto deste portfólio consome essa fila hoje: o [notificacoes-api](https://github.com/samuelmsilva2v/notificacoes-api) consome outra, `pessoas`.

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
| POST | `/api/usuarios/criar` | Cadastra um novo usuário e publica um evento na fila `usuarios` do RabbitMQ |
| POST | `/api/usuarios/autenticar` | Autentica o usuário e retorna um token JWT (expira em 15 minutos) |

Exemplo de corpo da requisição (`/criar`):
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "SenhaForte@123"
}
```

## Configuração e Execução

### 1. Clone o repositório:
```bash
git clone https://github.com/samuelmsilva2v/auth-usuarios.git
cd auth-usuarios
```

### 2. Configure o banco e a fila:
Crie um banco PostgreSQL chamado `bd_usuarios` e tenha uma instância do RabbitMQ (local ou um serviço como o CloudAMQP). Informe as suas próprias credenciais por variáveis de ambiente, que têm prioridade sobre o `application.properties`:

| Variável | Valor |
|----------|-------|
| `SPRING_DATASOURCE_USERNAME` | `<seu-usuario>` |
| `SPRING_DATASOURCE_PASSWORD` | `<sua-senha>` |
| `SPRING_RABBITMQ_HOST` | `<seu-host>` |
| `SPRING_RABBITMQ_USERNAME` | `<seu-usuario>` |
| `SPRING_RABBITMQ_PASSWORD` | `<sua-senha>` |
| `SPRING_RABBITMQ_VIRTUAL_HOST` | `<seu-virtual-host>` (`/` no RabbitMQ local) |

Se preferir preencher `src/main/resources/application.properties`, não faça commit das credenciais: esse arquivo é versionado.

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

> Personal portfolio / study project.

The sign-up event goes to the `usuarios` queue. No project in this portfolio consumes that queue today: [notificacoes-api](https://github.com/samuelmsilva2v/notificacoes-api) consumes a different one, `pessoas`.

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
| POST | `/api/usuarios/criar` | Creates a new user and publishes an event to the `usuarios` queue in RabbitMQ |
| POST | `/api/usuarios/autenticar` | Authenticates the user and returns a JWT token (expires in 15 minutes) |

Example request body (`/criar`):
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "SenhaForte@123"
}
```

## Configuration and Execution

### 1. Clone the repository:
```bash
git clone https://github.com/samuelmsilva2v/auth-usuarios.git
cd auth-usuarios
```

### 2. Set up the database and the queue:
Create a PostgreSQL database named `bd_usuarios` and have a RabbitMQ instance available (local or a service like CloudAMQP). Provide your own credentials through environment variables, which take precedence over `application.properties`:

| Variable | Value |
|----------|-------|
| `SPRING_DATASOURCE_USERNAME` | `<your-username>` |
| `SPRING_DATASOURCE_PASSWORD` | `<your-password>` |
| `SPRING_RABBITMQ_HOST` | `<your-host>` |
| `SPRING_RABBITMQ_USERNAME` | `<your-username>` |
| `SPRING_RABBITMQ_PASSWORD` | `<your-password>` |
| `SPRING_RABBITMQ_VIRTUAL_HOST` | `<your-virtual-host>` (`/` for a local RabbitMQ) |

If you prefer to fill in `src/main/resources/application.properties`, do not commit the credentials: that file is versioned.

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

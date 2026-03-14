# API de Autenticação — Cadastro e Login

API REST desenvolvida em **Java + Spring Boot** para cadastro e autenticação de usuários, utilizando **PostgreSQL**, **Spring Security** e criptografia de senha com **BCrypt**.

Este projeto foi criado com fins de estudo para compreender como funciona a autenticação em aplicações backend modernas e como estruturar uma API segura utilizando o ecossistema do Spring.

---

# Tecnologias Utilizadas

* Java 21
* Spring Boot
* Spring Web
* Spring Data JPA (Hibernate)
* Spring Security
* PostgreSQL
* Maven
* BCrypt (criptografia de senha)

---

# Estrutura do Projeto

```
src/main/java/com/auth/api_auth_sozinho
│
├── config        → Configurações do Spring e segurança
├── controller    → Endpoints da API
├── dtos          → Objetos de transferência de dados (JSON)
├── model         → Entidades JPA (tabelas do banco)
├── repository    → Comunicação com o banco de dados
└── service       → Regras de negócio da aplicação
```

---

# Configuração do Ambiente

A aplicação utiliza **variáveis de ambiente** para configuração do banco de dados e outras propriedades da API.

Existe um arquivo de exemplo chamado:

```
.env.example
```

Crie um `.env` baseado nele:

```
cp .env.example .env
```

Exemplo de configuração:

```
DB_URL=jdbc:postgresql://localhost:5432/api_auth
DB_USER=postgres
DB_PASSWORD=senha

PORT=8080
CORS_ORIGINS=http://localhost:5173
```

Descrição das variáveis:

| Variável     | Descrição                              |
| ------------ | -------------------------------------- |
| DB_URL       | URL de conexão com o banco PostgreSQL  |
| DB_USER      | Usuário do banco                       |
| DB_PASSWORD  | Senha do banco                         |
| PORT         | Porta onde a API será executada        |
| CORS_ORIGINS | Origem permitida para requisições CORS |

---

# CORS

A API possui **CORS configurável**, permitindo que aplicações frontend consumam os endpoints.

A origem permitida pode ser configurada através da variável:

```
CORS_ORIGINS
```

Exemplo:

```
CORS_ORIGINS=http://localhost:5173
```

Isso permite que um frontend rodando nessa origem acesse a API.

---

# Como Executar o Projeto

### 1️⃣ Clonar o repositório

```
git clone https://github.com/seu-usuario/api-auth.git
```

### 2️⃣ Entrar na pasta do projeto

```
cd api-auth
```

### 3️⃣ Configurar variáveis de ambiente

Crie um `.env` baseado no arquivo de exemplo.

### 4️⃣ Carregar variáveis de ambiente

Windows
```
set DB_URL=jdbc:postgresql://localhost:5432/api_auth
set DB_USER=postgres
set DB_PASSWORD=root
```

Linux / Mac
```
export DB_URL=jdbc:postgresql://localhost:5432/api_auth
export DB_USER=postgres
export DB_PASSWORD=root
```


### 5️⃣️ Executar a aplicação

Windows
```
mvnw spring-boot:run
```

Linux
```
./mvnw spring-boot:run
```

A API estará disponível em:

```
http://localhost:8080
ou caso você tenha mudado a porta no arquivo .env, substitua no 8080 pelo número da por configurada
```

---

# Endpoints da API

## Cadastro de Usuário

```
POST /auth/register
```

Body (JSON)

```
{
  "username": "Marcelo",
  "email": "marcelo@email.com",
  "password": "123123"
}
```

Respostas possíveis:

* **201 Created** → Usuário criado com sucesso
* **400 Bad Request** → Dados inválidos
* **409 Conflict** → Email ou username já cadastrado

---

## Login

```
POST /auth/login
```

Body (JSON)

```
{
  "email": "marcelo@email.com",
  "password": "123123"
}
```

Resposta:

```
{
  "token": "uuid-gerado"
}
```

---

## Perfil

```
GET /users/me
```

HEADERS:

Token Bearer necessário, obitido na rota:
POST /auth/login

Resposta:

```
{
  "id": uuid,
  "username": "Marcelo",
  "email": "marcelo@email.com",
}

```

---

# Segurança

* Senhas armazenadas utilizando **BCrypt**
* **Spring Security** protege as rotas da aplicação
* Rotas públicas:

```
/auth/**
```

Outras rotas podem ser protegidas utilizando autenticação.

---

# Conceitos Praticados

* Arquitetura em camadas (Controller, Service, Repository)
* Autenticação de usuários
* Criptografia de senha
* Validação de dados
* Integração com PostgreSQL
* Configuração de segurança com Spring Security
* Configuração de CORS para integração com frontends

---

# Melhorias Futuras

* Implementar autenticação com **JWT**
* Criar rotas protegidas por token
* Sistema de permissões (**ADMIN / USER**)
* Tratamento global de exceções
* Testes automatizados
* Dockerização da aplicação

---

# Autor

**Marcelo Masaharu**
São Vicente - SP

LinkedIn
https://www.linkedin.com/in/marcelo-masaharu-42720a37a

GitHub
https://github.com/Masaharu07
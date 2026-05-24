# 🎬 CineFinder — Backend API

> API REST desenvolvida com **Spring Boot** para o projeto **CineFinder**, uma plataforma de organização e compartilhamento de filmes inspirada no Letterboxd. Permite que usuários criem listas personalizadas (playlists) de filmes, escrevam reviews e gerenciem seus títulos favoritos.

---

## 🎯 Sobre o Projeto

O **CineFinder** é uma plataforma onde cinéfilos podem descobrir, organizar e compartilhar filmes. Este repositório contém o **backend da aplicação**, desenvolvido como parte do **Challenge Oracle — 2TDS — Sprints 3 e 4**, na disciplina de **Java Advanced** da FIAP.

A API fornece suporte completo para:

- Autenticação segura com JWT e dois níveis de acesso (usuário comum e administrador)
- CRUD de listas de filmes (playlists personalizadas)
- Sistema de reviews com avaliações por nota
- Controle de versões do banco de dados com Flyway
- Documentação interativa via Swagger/OpenAPI

**Frontend do projeto:** [movie-sprint1-complete](https://github.com/matheusmariotto1206/movie-sprint1-complete)

---

## 🛠 Tecnologias

| Tecnologia | Versão | Uso |
|---|---|---|
| Java | 17 | Linguagem principal |
| Spring Boot | 3.x | Framework principal |
| Spring Web | — | Camada REST |
| Spring Data JPA | — | Persistência de dados |
| Spring Security | — | Autenticação e autorização |
| Flyway | — | Controle de versões do banco |
| Oracle Database | — | Banco de dados em produção |
| H2 Database | — | Banco em memória para testes |
| JWT (JSON Web Token) | — | Autenticação stateless |
| OpenAPI / Swagger | — | Documentação da API |
| Gradle | — | Gerenciamento de build |
| Docker | — | Containerização |

---

## ✅ Funcionalidades

### 👤 Autenticação
- Registro de novo usuário
- Login com retorno de token JWT
- Dois perfis de usuário: `USER` e `ADMIN`

### 🎥 Filmes
- Listar filmes com paginação
- Buscar filme por ID
- Listar reviews associadas a um filme

### ⭐ Reviews
- Criar review com nota e comentário
- Listar reviews com paginação
- Buscar review por ID
- Atualizar review existente

### 📋 Listas de Filmes (Playlists)
- Criar lista personalizada
- Listar todas as listas com paginação
- Buscar lista por ID
- Atualizar nome da lista
- Deletar lista
- Adicionar filme a uma lista
- Remover filme de uma lista

### 🔒 Admin
- Listar todos os usuários cadastrados (acesso exclusivo de administradores)

---

## 🔗 URLs da API

| Ambiente | URL Base |
|---|---|
| **Produção (Render)** | `https://cinefinder-java-advanced.onrender.com` |
| **Local** | `http://localhost:8080` |

> ⚠️ O Render pode levar **até 1 minuto** para responder na primeira requisição, pois o serviço gratuito entra em modo sleep quando inativo.

**Swagger em produção:**
```
https://cinefinder-java-advanced.onrender.com/swagger-ui/index.html
```

---

## 🏗 Arquitetura

O projeto segue uma arquitetura em camadas, respeitando os princípios **SOLID** e boas práticas de **Clean Code**:

```
src/
└── main/
    ├── java/
    │   └── com/cinefinder/
    │       ├── config/         # Configurações (Security, Swagger, etc.)
    │       ├── controller/     # Camada de controle (endpoints REST)
    │       ├── dto/            # Objetos de transferência de dados
    │       ├── entity/         # Entidades JPA
    │       ├── repository/     # Interfaces de acesso ao banco
    │       ├── service/        # Regras de negócio
    │       └── security/       # Filtros e configuração JWT
    └── resources/
        ├── application.properties
        └── db/migration/       # Scripts Flyway (V1__, V2__...)
```

---

## 📦 Pré-requisitos

Antes de rodar o projeto, você precisa ter instalado:

- [Java 17+](https://adoptium.net/)
- [Gradle](https://gradle.org/) (ou usar o wrapper `./gradlew` incluído)
- [Docker](https://www.docker.com/) *(opcional, para rodar via container)*
- Banco de dados Oracle *(ou H2 para desenvolvimento local)*

---

## 🚀 Como Rodar Localmente

### 1. Clone o repositório

```bash
git clone https://github.com/challengezinho/cinefinder-java-advanced.git
cd cinefinder-java-advanced
```

### 2. Configure as variáveis de ambiente

Crie um arquivo `application-local.properties` ou configure as variáveis conforme a seção [Variáveis de Ambiente](#️-variáveis-de-ambiente).

Para desenvolvimento local com **H2** (sem precisar de Oracle), utilize o perfil `dev`:

```bash
export SPRING_PROFILES_ACTIVE=dev
```

### 3. Execute a aplicação

```bash
# Linux / macOS
./gradlew bootRun

# Windows
gradlew.bat bootRun
```

A aplicação estará disponível em: `http://localhost:8080`

---

## 🐳 Como Rodar com Docker

### Build e execução em um comando

```bash
# Build da imagem
docker build -t cinefinder-api .

# Rodar o container
docker run -p 8080:8080 \
  -e DB_URL=jdbc:oracle:thin:@<host>:<porta>/<service> \
  -e DB_USERNAME=seu_usuario \
  -e DB_PASSWORD=sua_senha \
  -e JWT_SECRET=seu_segredo_jwt \
  cinefinder-api
```

### Verificar se está rodando

```bash
curl https://cinefinder-java-advanced.onrender.com/swagger-ui/index.html
# ou localmente:
curl http://localhost:8080/swagger-ui/index.html
```

---

## ⚙️ Variáveis de Ambiente

| Variável | Descrição | Exemplo |
|---|---|---|
| `DB_URL` | URL de conexão com o banco | `jdbc:oracle:thin:@localhost:1521/XEPDB1` |
| `DB_USERNAME` | Usuário do banco de dados | `cinefinder_user` |
| `DB_PASSWORD` | Senha do banco de dados | `senha123` |
| `JWT_SECRET` | Chave secreta para assinar tokens JWT | `minha-chave-super-secreta` |
| `JWT_EXPIRATION` | Tempo de expiração do token (ms) | `86400000` *(24h)* |

> ⚠️ **Nunca versione dados sensíveis.** Use variáveis de ambiente ou um arquivo `.env` que esteja listado no `.gitignore`.

---

## 📡 Endpoints da API

### 🔐 Autenticação — `/auth`

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/auth/register` | Registrar novo usuário | ❌ |
| `POST` | `/auth/login` | Login e geração de token JWT | ❌ |

### 🎥 Filmes — `/api/movies`

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `GET` | `/api/movies?page=0&size=10` | Listar filmes (paginado) | ✅ |
| `GET` | `/api/movies/{id}` | Buscar filme por ID | ✅ |
| `GET` | `/api/movies/{id}/reviews` | Listar reviews de um filme | ✅ |

### ⭐ Reviews — `/api/reviews`

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/api/reviews` | Criar nova review | ✅ |
| `GET` | `/api/reviews?page=0&size=10` | Listar reviews (paginado) | ✅ |
| `GET` | `/api/reviews/{id}` | Buscar review por ID | ✅ |
| `PUT` | `/api/reviews/{id}` | Atualizar review | ✅ USER dono |

### 📋 Listas — `/api/lists`

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `POST` | `/api/lists` | Criar nova lista | ✅ |
| `GET` | `/api/lists?page=0&size=10` | Listar todas as listas | ✅ |
| `GET` | `/api/lists/{id}` | Buscar lista por ID | ✅ |
| `PATCH` | `/api/lists/{id}` | Atualizar nome da lista | ✅ USER dono |
| `DELETE` | `/api/lists/{id}` | Deletar lista | ✅ USER dono |
| `POST` | `/api/lists/{id}/movies/{movieId}` | Adicionar filme à lista | ✅ |
| `DELETE` | `/api/lists/{id}/movies/{movieId}` | Remover filme da lista | ✅ |

### 🛡 Admin — `/admin`

| Método | Endpoint | Descrição | Auth |
|---|---|---|---|
| `GET` | `/admin` | Listar todos os usuários | ✅ ADMIN only |

> ✅ = Requer token JWT no header `Authorization: Bearer <token>`

---

## 🔐 Autenticação e Permissões

A API utiliza **Spring Security** com autenticação via **JWT (JSON Web Token)**.

### Perfis de Usuário

| Role | Permissões |
|---|---|
| `USER` | Acesso a filmes, reviews e listas próprias |
| `ADMIN` | Todos os acessos de USER + gerenciamento de usuários |

### Como autenticar

1. Faça login em `POST /auth/login`
2. Copie o token retornado
3. Inclua no header de todas as requisições protegidas:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## 🗃 Migrações de Banco (Flyway)

O projeto utiliza **Flyway** para gerenciar versões do esquema do banco de dados. As migrações estão em:

```
src/main/resources/db/migration/
```

Os scripts seguem o padrão de nomenclatura Flyway:

```
V1__create_users_table.sql
V2__create_movies_table.sql
V3__create_reviews_table.sql
V4__create_lists_table.sql
...
```

As migrações são aplicadas **automaticamente** ao iniciar a aplicação.

---

## 📚 Documentação Swagger

### 🌐 Produção (Render)

```
https://cinefinder-java-advanced.onrender.com/swagger-ui/index.html
```

### 💻 Local

Com a aplicação rodando localmente, acesse:

```
http://localhost:8080/swagger-ui/index.html
```

ou

```
http://localhost:8080/swagger-ui.html
```

A documentação OpenAPI em formato JSON está disponível em:

```
https://cinefinder-java-advanced.onrender.com/v3/api-docs
# ou localmente:
http://localhost:8080/v3/api-docs
```

---

## 📝 Exemplos de Requisição (JSON)

### Registro de Usuário

```json
POST /auth/register
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "senha123",
  "age": 25
}
```

### Login

```json
POST /auth/login
{
  "email": "joao@email.com",
  "password": "senha123"
}
```

**Resposta:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Criar Lista de Filmes

```json
POST /api/lists
Authorization: Bearer <token>

{
  "name": "Meus Favoritos",
  "userId": 1
}
```

### Adicionar Review

```json
POST /api/reviews
Authorization: Bearer <token>

{
  "userId": 1,
  "movieId": 5,
  "rating": 9.0,
  "comments": "Uma obra-prima do cinema moderno!"
}
```

### Atualizar Review

```json
PUT /api/reviews/1
Authorization: Bearer <token>

{
  "rating": 9.5,
  "comments": "Ainda melhor na segunda vez!"
}
```

### Paginação

Todos os endpoints de listagem suportam paginação:

```
GET /api/movies?page=0&size=10&sort=title,asc
```

---

## 👥 Integrantes do Grupo

| Nome | RM |
|---|---|
| *João Vinicius Alves* | RM-559369 |
| *Matheus Marioto* | RM-560276 |
| *Felipe Anselmo* | RM-560661 |

---
🎥 Vídeo de Demonstração

▶️ [Assistir no YouTube](https://www.youtube.com/watch?v=Fgp4Nu9vgz4)

**Turma:** 2TDS — FIAP  
**Challenge:** Oracle — Rock New Ventures  
**Sprint:** 3 e 4

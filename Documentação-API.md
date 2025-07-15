# 🔗 Documentação da API - Internal Messenger

Documentação completa da API REST do sistema de mensageria interna.

## 📋 Visão Geral

**Base URL**: `http://localhost:3000/api/v1`

**Autenticação**: JWT Bearer Token

**Content-Type**: `application/json`

## 🔐 Autenticação

Todas as requisições autenticadas devem incluir o token JWT no header:

```
Authorization: Bearer <jwt_token>
```

### Estrutura do Token JWT

O token contém as seguintes informações:
- `user_id`: ID do usuário
- `email`: Email do usuário
- `role`: Papel do usuário (admin/employee)
- `token_version`: Versão do token para invalidação
- `exp`: Data de expiração (1 hora)

---

## 📝 Registro

### POST `/register`

Registra um novo usuário no sistema.

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "user": {
    "name": "Vinicius",
    "email": "viniciuslisboa1001@gmail.com",
    "password": "123456",
    "password_confirmation": "123456",
    "role": "admin"
  }
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "viniciuslisboa1001@gmail.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

**Campos obrigatórios:**
- `name`: Nome do usuário (2-50 caracteres)
- `email`: Email único
- `password`: Senha (mínimo 6 caracteres)
- `password_confirmation`: Confirmação da senha
- `role`: Papel do usuário (`admin` ou `employee`)

---

## 🔑 Autenticação

### POST `/login`

Faz login com email e senha.

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "teste@gmail.com",
  "password": "123456"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "teste@gmail.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

**Response (401) - Credenciais inválidas:**
```json
{
  "success": false,
  "error": "Invalid credentials"
}
```

**Response (401) - Conta inativa:**
```json
{
  "success": false,
  "error": "Account is inactive"
}
```

### POST `/logout`

Faz logout e invalida todos os tokens do usuário.

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "Successfully logged out. All tokens have been invalidated."
}
```

### POST `/refresh_token`

Atualiza o token JWT atual.

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "Token refreshed successfully. All previous tokens are now invalid.",
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "teste@gmail.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

---

## 👤 Perfil do Usuário

### GET `/profile`

Obtém o perfil do usuário autenticado.

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "teste@gmail.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

### PUT `/profile`

Atualiza o perfil do usuário autenticado.

**Headers:**
```
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "user": {
    "name": "Vinicius Atualizado",
    "email": "novo@email.com",
    "password": "nova_senha",
    "password_confirmation": "nova_senha"
  }
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Profile updated successfully",
  "user": {
    "id": 1,
    "name": "Vinicius Atualizado",
    "email": "novo@email.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

---

## 👥 Gerenciamento de Usuários

### GET `/users`

Lista todos os usuários com filtros e paginação.

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Query Parameters:**
- `q`: Busca global (nome, email)
- `name`: Filtrar por nome
- `email`: Filtrar por email
- `role`: Filtrar por papel (`admin` ou `employee`)
- `active`: Filtrar por status (`true` ou `false`)
- `sort_by`: Campo para ordenação (`name`, `email`, `role`, `created_at`)
- `order`: Direção da ordenação (`asc` ou `desc`)
- `page`: Número da página (padrão: 1)
- `per_page`: Itens por página (padrão: 10)

**Exemplo de Request:**
```
GET /api/v1/users?sort_by=created_at&order=desc&page=1&per_page=10
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": 1,
        "name": "Vinicius",
        "email": "vinicius@example.com",
        "role": "admin",
        "active": true,
        "created_at": "2024-01-01T00:00:00.000Z",
        "updated_at": "2024-01-01T00:00:00.000Z"
      }
    ],
    "pagination": {
      "total_count": 1,
      "page": 1,
      "per_page": 10,
      "total_pages": 1
    }
  }
}
```

### GET `/users/:id`

Obtém um usuário específico.

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "vinicius@example.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

**Response (404):**
```json
{
  "success": false,
  "error": "User not found"
}
```

### POST `/users`

Cria um novo usuário (apenas admin).

**Headers:**
```
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "user": {
    "name": "Teste",
    "email": "teste@gmail.com",
    "password": "123456",
    "password_confirmation": "123456",
    "role": "admin"
  }
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "User created successfully",
  "user": {
    "id": 2,
    "name": "Teste",
    "email": "teste@gmail.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

### PUT `/users/:id`

Atualiza um usuário.

**Headers:**
```
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "user": {
    "name": "Teste Update",
    "role": "employee"
  }
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "User updated successfully",
  "user": {
    "id": 2,
    "name": "Teste Update",
    "email": "teste@gmail.com",
    "role": "employee",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

### DELETE `/users/:id`

Remove um usuário (apenas admin).

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "User deleted successfully"
}
```

---

## ⚙️ Ações Especiais

### PATCH `/users/:id/activate`

Ativa um usuário (apenas admin).

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "User activated successfully",
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "vinicius@example.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

### PATCH `/users/:id/deactivate`

Desativa um usuário e invalida todos os tokens (apenas admin).

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "User deactivated successfully. All user tokens have been invalidated.",
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "vinicius@example.com",
    "role": "admin",
    "active": false,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

### PATCH `/users/:id/invalidate_tokens`

Invalida todos os tokens de um usuário (apenas admin).

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "All tokens for this user have been invalidated. User will need to login again.",
  "user": {
    "id": 1,
    "name": "Vinicius",
    "email": "vinicius@example.com",
    "role": "admin",
    "active": true,
    "created_at": "2024-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  }
}
```

---

## 🔒 Controle de Acesso

### Papéis de Usuário

- **admin**: Acesso total a todos os endpoints
- **employee**: Acesso limitado, pode apenas:
  - Visualizar/editar seu próprio perfil
  - Listar usuários (sem filtros administrativos)

### Permissões por Endpoint

| Endpoint | Admin | Employee |
|----------|-------|----------|
| `/register` | ✅ | ✅ |
| `/login` | ✅ | ✅ |
| `/logout` | ✅ | ✅ |
| `/refresh_token` | ✅ | ✅ |
| `/profile` | ✅ | ✅ |
| `/users` (GET) | ✅ | ✅ |
| `/users` (POST) | ✅ | ❌ |
| `/users/:id` (GET) | ✅ | Apenas próprio |
| `/users/:id` (PUT) | ✅ | Apenas próprio |
| `/users/:id` (DELETE) | ✅ | ❌ |
| `/users/:id/activate` | ✅ | ❌ |
| `/users/:id/deactivate` | ✅ | ❌ |
| `/users/:id/invalidate_tokens` | ✅ | ❌ |

---

## 📊 Códigos de Status HTTP

| Código | Descrição |
|--------|-----------|
| 200 | Sucesso |
| 201 | Criado com sucesso |
| 400 | Requisição inválida |
| 401 | Não autorizado |
| 403 | Acesso negado |
| 404 | Recurso não encontrado |
| 422 | Erro de validação |
| 500 | Erro interno do servidor |

---

## 🔍 Exemplos de Uso

### Busca e Filtros

```bash
# Buscar usuários por nome
GET /api/v1/users?name=João

# Filtrar por papel
GET /api/v1/users?role=employee

# Busca global
GET /api/v1/users?q=teste

# Ordenar por data de criação (mais recentes primeiro)
GET /api/v1/users?sort_by=created_at&order=desc

# Paginação
GET /api/v1/users?page=2&per_page=5
```

## 📝 Notas Importantes

1. **Tokens JWT**: Expiram em 1 hora e podem ser renovados
2. **Invalidação de Tokens**: Quando um usuário é desativado, todos os tokens são invalidados
3. **Busca**: Suporta busca global e filtros específicos
4. **Paginação**: Implementada para listagem de usuários
5. **Validações**: Todos os campos são validados antes de serem salvos
6. **Segurança**: Senhas são criptografadas usando bcrypt

---

**🔗 Para mais informações sobre instalação, consulte o [Guia de Instalação](https://github.com/ViniciusLisboa07/internal-messenger/wiki/Instalando-ambiente-de-desenvolvimento)**
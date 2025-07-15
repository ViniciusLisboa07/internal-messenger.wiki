### 🚀 Instalação do Ambiente de Desenvolvimento

Guia rápido para configurar o ambiente de desenvolvimento do Internal Messenger.

### 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Docker](https://docs.docker.com/get-docker/) (versão 20.10+)
- [Docker Compose](https://docs.docker.com/compose/install/) (versão 2.0+)
- [Git](https://git-scm.com/downloads)

### 🔧 Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/ViniciusLisboa07/internal-messenger.git
cd internal-messenger
```

### 2. Construa as imagens Docker

```bash
make build
```

Este comando irá:
- Construir a imagem Docker da aplicação Rails
- Baixar a imagem do PostgreSQL
- Configurar o ambiente de desenvolvimento

### 3. Inicie os serviços

```bash
make run
```

Este comando irá:
- Iniciar o container do PostgreSQL
- Iniciar o container da aplicação Rails
- Configurar a conexão entre os containers

### 4. Configure o banco de dados

Em um novo terminal, execute:

```bash
### Criar o banco de dados
docker-compose run web rails db:create

### Executar as migrações
docker-compose run web rails db:migrate

```

### ✅ Verificação

Após a instalação, você pode verificar se tudo está funcionando:

1. **Acesse a API**: http://localhost:3000/
2. **Execute os testes**: `make test`

### 🛠️ Comandos Úteis

### Desenvolvimento

```bash
### Iniciar os serviços
make run

### Parar os serviços
docker-compose down

### Acessar o console Rails
make bash
### Dentro do container: rails console

### Executar testes
make test

### Executar testes específicos
make test spec/models/
make test spec/controllers/
```
---

**🎉 Se tudo correu bem, o ambiente de desenvolvimento está pronto!** 
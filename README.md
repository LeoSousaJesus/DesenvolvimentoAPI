# DesenvolvimentoAPI

API desenvolvida para gerenciar projetos e usuários, com autenticação baseada em JWT.

## Tecnologias Utilizadas

- .NET 6
- ASP.NET Core Web API
- Entity Framework Core 6
- SQL Server
- Swagger/OpenAPI
- Autenticação JWT (JSON Web Token)

## Começando

Siga estas instruções para configurar e executar o projeto em seu ambiente local.

### Pré-requisitos

- [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- SQL Server (ou SQL Server Express)

### Instalação

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/DesenvolvimentoAPI.git
   cd DesenvolvimentoAPI
   ```

2. **Configure o banco de dados:**
   - Abra o arquivo `cria-db.sql`.
   - Execute o script em sua instância do SQL Server para criar o banco de dados `ExoApi` e as tabelas `Projetos` e `Usuarios`.

3. **Configure a string de conexão:**
   - Abra o arquivo `appsettings.json`.
   - Modifique a string de conexão `DefaultConnection` para apontar para sua instância do SQL Server.

4. **Instale as dependências:**
   ```bash
   dotnet restore
   ```

5. **Execute a aplicação:**
   ```bash
   dotnet run
   ```

A API estará disponível em `http://localhost:5000` (ou outra porta, dependendo da sua configuração). A documentação do Swagger pode ser acessada em `http://localhost:5000/swagger`.

## Endpoints da API

A API possui dois controllers principais:

### `ProjetosController`

- **`GET /api/projetos`**: Retorna uma lista de todos os projetos.
- **`GET /api/projetos/{id}`**: Retorna um projeto específico pelo seu ID.
- **`POST /api/projetos`**: Adiciona um novo projeto.
- **`PUT /api/projetos/{id}`**: Atualiza um projeto existente.
- **`DELETE /api/projetos/{id}`**: Deleta um projeto.

### `UsuariosController`

- **`GET /api/usuarios`**: Retorna uma lista de todos os usuários.
- **`GET /api/usuarios/{id}`**: Retorna um usuário específico pelo seu ID.
- **`POST /api/usuarios`**: Adiciona um novo usuário.
- **`PUT /api/usuarios/{id}`**: Atualiza um usuário existente.
- **`DELETE /api/usuarios/{id}`**: Deleta um usuário.
- **`POST /api/login`**: Autentica um usuário e retorna um token JWT.

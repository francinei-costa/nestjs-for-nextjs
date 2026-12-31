# Nest for Next

API REST para um blog desenvolvida com NestJS, TypeScript, TypeORM e
PostgreSQL. O projeto oferece autenticação JWT, gerenciamento de usuários,
publicação de posts e upload de imagens.

> Este repositório contém apenas o backend da aplicação. A interface Next.js
> deve ser configurada separadamente.

## Recursos

- Cadastro, consulta, atualização e exclusão do perfil autenticado.
- Login com e-mail e senha e emissão de token JWT.
- Criação e gerenciamento de posts pelo usuário autor.
- Consulta pública somente dos posts publicados.
- Upload de imagens PNG, JPEG, WebP e GIF com limite de 900 KB.
- Validação global dos dados recebidos pelas rotas.
- CORS configurável por lista de origens permitidas.
- Helmet para cabeçalhos HTTP de segurança.
- Limite global de requisições.
- Resposta padronizada para exceções HTTP e erros internos.

## Tecnologias

- [NestJS](https://nestjs.com/) 11
- TypeScript
- PostgreSQL
- TypeORM
- Passport JWT
- bcryptjs
- Multer
- class-validator
- Jest

## Estrutura

```text
src/
├── auth/        # Login, JWT e guardas de autenticação
├── user/        # Usuários e operações do perfil
├── post/        # Entidade, serviços e rotas de posts
├── upload/      # Upload e exposição pública de imagens
└── common/      # Filtros, hashing, pipes e utilitários
```

## Requisitos

- Node.js 20 ou superior
- npm
- PostgreSQL

## Configuração

Instale as dependências:

```bash
npm ci
```

Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

Configure pelo menos estas variáveis no `.env`:

```env
DATABASE_URL='postgresql://usuario:senha@localhost:5432/nestdb'
JWT_SECRET='substitua-por-uma-chave-longa-e-aleatoria'
JWT_EXPIRATION='1d'
APP_PORT=3001
CORS_WHITELIST='http://localhost:3000 https://seu-dominio.com'
NODE_ENV='development'
```

Em produção, mantenha `JWT_SECRET` fora do código-fonte e use uma origem real
na whitelist do CORS.

> A configuração atual do banco de dados em `src/app.module.ts` utiliza
> PostgreSQL com `DATABASE_URL`. As opções `DB_TYPE`, `DB_HOST`, `DB_PORT`,
> `DB_USERNAME`, `DB_PASSWORD` e `DB_DATABASE` do `.env.example` estão
> documentadas, mas não são usadas pela configuração atual.

## Execução

```bash
# Desenvolvimento
npm run start:dev

# Desenvolvimento com debug
npm run start:debug

# Compilar
npm run build

# Executar a compilação
npm run start:prod
```

Por padrão, a API fica disponível em `http://localhost:3001`.

## Banco de dados

O TypeORM usa `synchronize: true` na configuração atual. Essa opção cria e altera
estruturas automaticamente e não deve ser usada em produção.

Antes de publicar a aplicação:

1. Configure `synchronize` como `false`.
2. Crie migrations para controlar alterações no banco.
3. Execute as migrations separadamente do processo da aplicação.

Os scripts de migration existentes dependem de `src/config/typeorm.config.ts`,
que ainda não está presente neste repositório.

## Autenticação

Autentique pela rota `POST /auth/login`:

```http
POST /auth/login
Content-Type: application/json

{
  "email": "usuario@example.com",
  "password": "123456"
}
```

Resposta:

```json
{
  "accessToken": "<jwt>"
}
```

Nas rotas protegidas, envie o token no cabeçalho:

```http
Authorization: Bearer <jwt>
```

## Endpoints

### Usuários

| Método | Rota | Autenticação | Descrição |
|---|---|---|---|
| `POST` | `/user` | Pública | Cria um usuário |
| `GET` | `/user/me` | JWT | Consulta o usuário autenticado |
| `PATCH` | `/user/me` | JWT | Atualiza nome e/ou e-mail |
| `PATCH` | `/user/me/password` | JWT | Atualiza a senha |
| `DELETE` | `/user/me` | JWT | Remove o usuário autenticado |

### Autenticação

| Método | Rota | Autenticação | Descrição |
|---|---|---|---|
| `POST` | `/auth/login` | Pública | Valida as credenciais e retorna o JWT |

### Posts

| Método | Rota | Autenticação | Descrição |
|---|---|---|---|
| `GET` | `/post` | Pública | Lista os posts publicados |
| `GET` | `/post/:slug` | Pública | Consulta um post publicado pelo slug |
| `POST` | `/post/me` | JWT | Cria um post para o usuário autenticado |
| `GET` | `/post/me` | JWT | Lista os posts do usuário autenticado |
| `GET` | `/post/me/:id` | JWT | Consulta um post próprio por UUID |
| `PATCH` | `/post/me/:id` | JWT | Atualiza um post próprio |
| `DELETE` | `/post/me/:id` | JWT | Remove um post próprio |

Ao criar um post, o campo `published` começa como `false`. Use `PATCH` para
publicar ou despublicar o post.

Exemplo de criação:

```http
POST /post/me
Content-Type: application/json
Authorization: Bearer <jwt>

{
  "title": "Título do post",
  "excerpt": "Resumo curto do post",
  "content": "Conteúdo completo do post",
  "coverImageUrl": "https://example.com/capa.jpg"
}
```

### Upload de imagens

| Método | Rota | Autenticação | Descrição |
|---|---|---|---|
| `POST` | `/upload` | JWT | Envia uma imagem |
| `GET` | `/uploads/:data/:arquivo` | Pública | Consulta uma imagem enviada |

Envie o arquivo no campo `file`:

```http
POST /upload
Authorization: Bearer <jwt>
Content-Type: multipart/form-data
```

O arquivo deve ser PNG, JPEG, WebP ou GIF e pode ter no máximo 900 KB.

Resposta:

```json
{
  "url": "/uploads/2026-12-15/arquivo.jpg"
}
```

## CORS

As origens são separadas por espaços na variável `CORS_WHITELIST`:

```env
CORS_WHITELIST='http://localhost:3000 https://app.example.com'
```

Requisições sem origem de navegador, como chamadas feitas pelo servidor ou por
clientes HTTP, são permitidas.

## Limite de requisições

O limitador global permite até 10 requisições por cada intervalo de 10 segundos.
Após ultrapassar esse limite, o cliente fica bloqueado por 5 segundos.

## Testes

```bash
# Testes unitários
npm test

# Testes unitários em modo watch
npm run test:watch

# Cobertura
npm run test:cov

# Testes e2e
npm run test:e2e
```

Os testes unitários ficam em arquivos `*.spec.ts` dentro de `src`.
Os testes e2e ficam em `test`.

## Qualidade de código

```bash
npm run format
npm run lint
```

O lint aplica correções automaticamente.

## Exemplos de requisições

Os exemplos prontos para a extensão REST Client do VS Code estão em
[rest-client/request.http](./rest-client/request.http).

## Licença

Este projeto está configurado como privado e não possui licença pública.

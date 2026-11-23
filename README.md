# Cineroleta — Backend 🎬

**API REST do Cineroleta**, aplicação full-stack de descoberta de filmes que combina busca na [TMDB](https://www.themoviedb.org/), uma roleta interativa e uma coleção pessoal de favoritos.

Desenvolvida com **Node.js, Express e MongoDB**, a API gerencia contas, autenticação JWT e persistência dos filmes salvos. O frontend em React consome esses serviços por meio de rotas protegidas.

**[Acessar o Cineroleta](https://cineroleta-xi.vercel.app)** · **[Repositório do frontend](https://github.com/recastig/cineroleta-frontend)** · **[Health check da API](https://cineroleta-api.onrender.com/api/health)**

> **Status:** projeto full-stack concluído e aprovado. Backend hospedado no Render e banco de dados no MongoDB Atlas.

## Visão geral da arquitetura

```text
Frontend (React + Vite / Vercel)
  ├── TMDB API → busca e descoberta de filmes
  └── API REST Cineroleta (Node.js + Express / Render)
       └── MongoDB Atlas → usuários e favoritos
```

A aplicação mantém **frontend e backend em repositórios independentes**, com versionamento e implantação separados. O acesso do navegador à API é controlado por CORS.

## Funcionalidades

- **Usuários:** cadastro com validação, senhas armazenadas em hash com bcryptjs e login com JWT.
- **Sessões:** consulta ao perfil autenticado via token e proteção de rotas privadas.
- **Favoritos:** salvar, listar e excluir filmes associados ao usuário autenticado.
- **Integridade dos dados:** impedir que o mesmo usuário salve duas vezes um filme com o mesmo ID da TMDB.
- **Autorização:** permitir a exclusão apenas dos favoritos pertencentes ao usuário.
- **Validação e erros:** validar entradas e centralizar respostas de erro HTTP.
- **Segurança:** Helmet, limitação de requisições, CORS configurado e segredos mantidos em variáveis de ambiente.
- **Observabilidade:** logs de requisições e respostas com erro usando Morgan.

## Tecnologias

| Tecnologia | Aplicação |
| --- | --- |
| Node.js e Express | Servidor e endpoints REST |
| MongoDB Atlas e Mongoose | Persistência e modelagem dos dados |
| JWT e bcryptjs | Autenticação e proteção das senhas |
| express-validator | Validação dos dados recebidos |
| Helmet e express-rate-limit | Cabeçalhos de segurança e limitação de requisições |
| cors | Permissão de acesso a partir das origens autorizadas |
| Morgan | Registro de requisições e erros |
| dotenv | Configuração por variáveis de ambiente |
| Nodemon | Desenvolvimento local |
| ESLint (Airbnb Base) | Padronização e análise estática |

## API publicada

**URL-base:** `https://cineroleta-api.onrender.com/api`

**Health check:** [`GET /api/health`](https://cineroleta-api.onrender.com/api/health)

Resposta esperada:

```json
{
  "status": "ok",
  "message": "API Cineroleta funcionando!"
}
```

> A rota `/` não faz parte da API e pode responder `404`. Use `/api/health` para verificar se o serviço está disponível. Em serviços que entram em inatividade, a primeira requisição pode demorar mais.

## Endpoints

Todas as rotas utilizam o prefixo `/api`.

### Autenticação e usuários

| Método | Endpoint | Descrição | Acesso |
| --- | --- | --- | --- |
| `POST` | `/api/signup` | Criar conta | Público |
| `POST` | `/api/signin` | Autenticar e receber JWT | Público |
| `GET` | `/api/users/me` | Consultar usuário da sessão | JWT |

### Filmes favoritos

| Método | Endpoint | Descrição | Acesso |
| --- | --- | --- | --- |
| `GET` | `/api/movies` | Listar favoritos do usuário | JWT |
| `POST` | `/api/movies` | Salvar filme nos favoritos | JWT |
| `DELETE` | `/api/movies/:movieId` | Remover favorito pelo `_id` do MongoDB | JWT |

As rotas privadas exigem:

```http
Authorization: Bearer TOKEN_JWT
```

### Exemplos de requisição

**Cadastrar usuário — `POST /api/signup`**

```json
{
  "name": "Usuário Exemplo",
  "email": "usuario@example.com",
  "password": "SenhaExemplo123!"
}
```

Exemplo de resposta de sucesso (`201 Created`):

```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "Usuário Exemplo",
  "email": "usuario@example.com"
}
```

A senha não é devolvida pela API.

**Autenticar usuário — `POST /api/signin`**

```json
{
  "email": "usuario@example.com",
  "password": "SenhaExemplo123!"
}
```

Resposta de sucesso (`200 OK`):

```json
{
  "token": "TOKEN_JWT"
}
```

**Consultar perfil — `GET /api/users/me`**

Com o cabeçalho `Authorization: Bearer TOKEN_JWT`, a API retorna os dados públicos do usuário autenticado.

**Adicionar favorito — `POST /api/movies`**

```json
{
  "tmdbId": 550,
  "title": "Clube da Luta",
  "overview": "Sinopse do filme.",
  "posterPath": "",
  "releaseDate": "1999-10-15",
  "voteAverage": 8.4
}
```

A API vincula o campo `owner` ao usuário autenticado. Usuários diferentes podem salvar o mesmo título, mas cada conta só pode salvá-lo uma vez.

**Listar favoritos — `GET /api/movies`**

Retorna a lista de filmes salvos pela conta autenticada, do mais recente para o mais antigo.

**Excluir favorito — `DELETE /api/movies/:movieId`**

O parâmetro `movieId` é o **`_id` do documento no MongoDB**, não o ID da TMDB. A exclusão só é permitida ao proprietário do registro.

Exemplo de resposta:

```json
{
  "message": "Filme removido dos favoritos."
}
```

## Respostas HTTP

| Status | Significado |
| --- | --- |
| `200` | Operação concluída |
| `201` | Recurso criado |
| `400` | Dados ou identificador inválidos |
| `401` | Credenciais ou autenticação ausentes/inválidas |
| `403` | Operação não autorizada |
| `404` | Recurso não encontrado |
| `409` | Conflito, como favorito duplicado |
| `429` | Limite de requisições excedido |
| `500` | Erro interno do servidor |

Os erros passam por um middleware centralizado para manter respostas consistentes e evitar a exposição de detalhes internos.

## Executar localmente

### Pré-requisitos

- Node.js e npm instalados.
- Instância MongoDB acessível (local ou hospedada).
- Variáveis de ambiente configuradas para a conexão e assinatura dos tokens.

### Instalação

```bash
git clone https://github.com/recastig/cineroleta-backend.git
cd cineroleta-backend
npm ci
```

Crie um arquivo `.env` na raiz:

```dotenv
PORT=3000
MONGODB_URI=sua_string_de_conexao_mongodb
JWT_SECRET=sua_chave_secreta_jwt
```

Para gerar uma chave JWT aleatória:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

> Não publique o `.env` nem compartilhe a URI de conexão ou o `JWT_SECRET`. O projeto prevê valores de desenvolvimento para algumas configurações, mas **é necessário ter um MongoDB acessível** para executar as rotas que usam o banco.

### Comandos

| Comando | Ação |
| --- | --- |
| `npm run dev` | Inicia o servidor com Nodemon |
| `npm start` | Inicia o servidor normalmente |
| `npm run lint` | Executa o ESLint |

O servidor local utiliza `http://localhost:3000` quando `PORT=3000`. Verifique a API em [`http://localhost:3000/api/health`](http://localhost:3000/api/health).

Para executar o frontend localmente, consulte o [README do frontend](https://github.com/recastig/cineroleta-frontend#readme) e configure a URL-base como `http://localhost:3000/api` no ambiente Vite.

## Organização do código

```text
backend/
├── config/
│   ├── index.js
│   └── constants.js
├── controllers/
│   ├── users.js
│   └── movies.js
├── middlewares/
│   ├── auth.js
│   ├── errorHandler.js
│   ├── rateLimiter.js
│   ├── requestLogger.js
│   └── validateRequest.js
├── models/
│   ├── user.js
│   └── movie.js
├── routes/
│   ├── index.js
│   ├── users.js
│   └── movies.js
├── utils/
│   └── errors/
│       ├── ApiError.js
│       ├── BadRequestError.js
│       ├── UnauthorizedError.js
│       ├── ForbiddenError.js
│       ├── NotFoundError.js
│       ├── ConflictError.js
│       └── index.js
├── .editorconfig
├── .env.example
├── .eslintrc.json
├── .gitignore
├── app.js
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

- `controllers/` concentra as operações de usuários e favoritos.
- `models/` define os documentos MongoDB por meio do Mongoose.
- `routes/` organiza os endpoints e suas validações.
- `middlewares/` agrupa autenticação, segurança, logs e tratamento de erros.
- `config/` centraliza variáveis e constantes da aplicação.
- `utils/errors/` contém as classes de erro HTTP utilizadas pela API.

## Segurança e confiabilidade

A aplicação implementa:

- Hash de senhas com bcryptjs e autenticação JWT.
- Validação de dados recebidos e autorização nas rotas privadas.
- Verificação de propriedade antes de remover favoritos.
- Índice de unicidade por usuário e ID TMDB para evitar registros duplicados.
- Cabeçalhos HTTP com Helmet e limitação de requisições por IP.
- CORS restrito às origens configuradas do frontend.
- Tratamento centralizado de erros e arquivos sensíveis fora do controle de versão.

Essas medidas compõem a implementação atual, sem equivaler a uma auditoria formal de segurança.

## Logs

O servidor usa Morgan para registrar atividades em:

- `request.log` — requisições HTTP.
- `error.log` — requisições que resultaram em erros HTTP.

Os arquivos de log são ignorados pelo Git.

## Deploy

O backend é hospedado no **Render**, com o banco no **MongoDB Atlas**.

| Configuração | Valor |
| --- | --- |
| Branch de produção | `main` |
| Instalação | `npm ci` |
| Inicialização | `npm start` |
| Variáveis necessárias | `MONGODB_URI`, `JWT_SECRET` e configuração do ambiente |
| API pública | `https://cineroleta-api.onrender.com/api` |

A configuração de CORS permite a comunicação com o domínio de produção e as origens de desenvolvimento/Preview explicitamente autorizadas. Novos domínios de Preview podem precisar ser adicionados à lista de origens permitidas.

## Decisões técnicas e aprendizados

- **Separação de responsabilidades:** frontend e backend independentes, integrados via API REST.
- **Autenticação entre serviços:** uso de JWT em requisições autenticadas da interface React para o Express.
- **Modelagem dos favoritos:** associação dos documentos ao usuário e diferenciação entre `_id` do MongoDB e `tmdbId` da TMDB.
- **Tratamento consistente de erros:** validações, classes de erros HTTP e middleware centralizado.
- **Deploy full-stack:** configuração de variáveis de ambiente, conexão ao Atlas e comunicação entre domínios com CORS.

## Projeto e créditos

O Cineroleta foi desenvolvido como projeto de formação em Desenvolvimento Web da **TripleTen** e integra o portfólio de desenvolvimento web e design de interfaces.

- **[Aplicação web](https://cineroleta-xi.vercel.app)**
- **[Frontend no GitHub](https://github.com/recastig/cineroleta-frontend)**
- **[TMDB](https://www.themoviedb.org/)** — fonte dos dados cinematográficos utilizados pelo frontend.

> Este produto utiliza a API do TMDB, mas não é endossado nem certificado pelo TMDB.

## Licença

Projeto desenvolvido para fins educacionais e de portfólio. Este README não estabelece, por si só, uma licença de reutilização; consulte um eventual arquivo `LICENSE` no repositório.

# 🌵 SertãoNews — Portal de Notícias do Interior (MERN)

Aplicação web completa de um portal de notícias, construída com a stack **MERN** (MongoDB, Express, React e Node.js) e empacotada com **Docker**.

Usuários se cadastram, fazem login e podem **publicar, editar e excluir notícias**, além de **curtir** e **comentar** as notícias de outros usuários. Visitantes podem ler e pesquisar notícias sem login.

> Trabalho final da disciplina de Desenvolvimento Web — AP2.

## 👥 Integrantes

| Nome | Foco principal |
| ---- | -------------- |
| Caio Adson | Back-end |
| Mateus Peixoto | Front-end |

---

## ✨ Funcionalidades

- **Autenticação**: cadastro e login com senha protegida por hash (bcrypt) e sessão via token JWT.
- **CRUD de notícias**: criar, listar (com paginação), visualizar, editar e excluir. Só o autor pode alterar a própria notícia.
- **Busca** de notícias por título.
- **Curtidas** (curtir/descurtir) e **comentários**. O autor do comentário e o autor da notícia podem apagar um comentário.
- **Perfil**: página do usuário logado com suas notícias, edição de dados (nome, username, e-mail, avatar, capa e senha) e exclusão da conta.
- **Perfil público** de outros autores.
- Interface responsiva (desktop e celular).

## 🧱 Tecnologias

| Camada | Tecnologias |
| ------ | ----------- |
| Banco de dados | MongoDB 7 |
| ODM | Mongoose 8 (schemas, validações, relacionamentos com `ref`/`populate`) |
| Back-end | Node.js, Express 4, jsonwebtoken, bcrypt, zod, helmet, cors, express-rate-limit, dotenv |
| Front-end | React 18, Vite 5, React Router 6, axios, react-hook-form + zod, styled-components |
| Infra | Docker, Docker Compose, nginx (serve o front e faz proxy para a API) |

## 🗂️ Estrutura do repositório

```
.
├── backend/
│   ├── src/
│   │   ├── config/         # variáveis de ambiente e conexão com o MongoDB
│   │   ├── controllers/    # recebem a requisição e devolvem a resposta HTTP
│   │   ├── middlewares/    # auth (JWT), validação, sanitização e tratamento de erros
│   │   ├── models/         # schemas do Mongoose (User, Post)
│   │   ├── repositories/   # acesso ao banco (consultas do Mongoose)
│   │   ├── routes/         # Express Router (auth, users, posts)
│   │   ├── services/       # regras de negócio
│   │   ├── validators/     # schemas zod de validação de entrada
│   │   ├── utils/          # AppError, asyncHandler, serializers...
│   │   ├── scripts/seed.js # dados de exemplo (opcional)
│   │   ├── app.js          # configuração do Express
│   │   └── server.js       # ponto de entrada
│   ├── .env.example        # variáveis para rodar SEM Docker
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/     # Navbar, Button, Input, NewsCard, ProtectedRoute, Feedback, Panel
│   │   ├── context/        # AuthContext (estado de autenticação)
│   │   ├── pages/          # Home, Search, NewsDetail, Authentication, Profile, EditProfile, ManageNews
│   │   ├── schemas/        # validações dos formulários (zod)
│   │   ├── services/       # chamadas à API (axios)
│   │   └── App.jsx         # rotas
│   ├── .env.example
│   ├── nginx.conf
│   └── Dockerfile
├── docker-compose.yml
├── .env.example            # variáveis para rodar COM Docker
└── README.md
```

O back-end segue a arquitetura em camadas **routes → controllers → services → repositories → models**, separando HTTP, regra de negócio e acesso ao banco.

---

## 🚀 Como executar

Há duas formas. As duas partem de um clone limpo e **não dependem de nenhum dado da dupla**: o banco começa vazio e basta se cadastrar pela tela.

| | Opção A — Docker | Opção B — sem Docker |
| --- | --- | --- |
| Precisa ter instalado | Docker Desktop | Node.js 20+ e MongoDB (local ou Atlas) |
| Comandos | 2 | 2 terminais (API e front) |
| Endereço da aplicação | http://localhost:8080 | http://localhost:5173 |

Em qualquer uma, comece clonando o repositório:

```bash
git clone https://github.com/CaioAdson/Projeto-Stack-Mern-Setao-News.git
cd Projeto-Stack-Mern-Setao-News
```

### Opção A — Docker (recomendada)

Sobe o MongoDB, a API e o front-end, cada um em um contêiner.

1. Crie o arquivo `.env` na raiz a partir do exemplo:

```bash
cp .env.example .env
```

   Os valores do exemplo já funcionam para testar. Para uso real, troque `MONGO_PASSWORD` (só letras e números) e `JWT_SECRET` (gere um com `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`).

2. Suba os contêineres:

```bash
docker compose up -d --build
```

   Em `docker compose ps`, os três serviços devem aparecer como `healthy` (leva uns 30 segundos).

3. (Opcional) Carregue um usuário e notícias de exemplo:

```bash
docker compose exec backend npm run seed
```

   Login de demonstração: `demo@sertaonews.dev` / `demo123`

4. Acesse:
   - Aplicação: **http://localhost:8080**
   - API: **http://localhost:3001/api/health** (deve responder `{"status":"ok","database":true}`)

Para parar: `docker compose down` (os dados continuam no volume `mongo-data`). Para apagar também os dados: `docker compose down -v`.

#### Comandos úteis

| Para... | Comando |
| ------- | ------- |
| Ver o estado dos contêineres | `docker compose ps` |
| Acompanhar os logs da API | `docker compose logs -f backend` |
| Recriar as imagens depois de alterar o código | `docker compose up -d --build` |
| Abrir o shell do MongoDB | `docker compose exec mongo mongosh -u <MONGO_USER> -p <MONGO_PASSWORD> --authenticationDatabase admin sertaonews` |
| Parar e apagar os dados do banco | `docker compose down -v` |

Os três serviços têm *healthcheck*: o Mongo responde a `ping`, a API a `GET /api/health` e o nginx a `GET /healthz`. A API só sobe depois que o Mongo está saudável, e o front só depois da API.

```
Navegador ──► frontend (nginx :8080) ──/api──► backend (Express :3001) ──► mongo (:27017)
```

O nginx serve o build do React e repassa as rotas `/api` para a API, então o navegador fala com uma única origem. O MongoDB fica acessível só dentro da rede do Docker (e em `127.0.0.1`), protegido por usuário e senha.

### Opção B — Sem Docker (npm)

Pré-requisitos:
- **Node.js 20 ou superior** (`node -v`).
- **MongoDB** rodando, de uma destas formas:
  - [MongoDB Community Server](https://www.mongodb.com/try/download/community) instalado na máquina (escuta em `localhost:27017`, sem senha). É o padrão do `.env.example`, nada a alterar.
  - Ou um cluster gratuito no [MongoDB Atlas](https://www.mongodb.com/atlas): copie a string de conexão para `DATABASE_URL` no `backend/.env` (exemplo comentado no arquivo).

1. **API** (terminal 1):

```bash
cd backend
cp .env.example .env
npm install
npm run dev
```

   Deve aparecer `MongoDB conectado` e `API rodando em http://localhost:3001/api`. Confira em http://localhost:3001/api/health.

   (Opcional) Em outro terminal, dentro de `backend`, carregue os dados de exemplo: `npm run seed`.

2. **Front-end** (terminal 2):

```bash
cd frontend
npm install
npm run dev
```

   Acesse **http://localhost:5173**. O Vite repassa as chamadas `/api` para a API na porta 3001, então não é preciso configurar nada no front (o `frontend/.env.example` é opcional).

> No Windows, use os comandos no **PowerShell** ou no **Git Bash** (`cp` funciona nos dois). No Prompt de Comando (cmd), troque `cp` por `copy`.

---

## ✅ Roteiro de teste

Sugestão para verificar todas as funcionalidades a partir de um banco vazio (Opção A: http://localhost:8080 · Opção B: http://localhost:5173):

1. **Proteção de rota**: sem login, acesse `/news/new`. A aplicação redireciona para a tela de login.
2. **Cadastro**: na coluna "Cadastrar", crie um usuário. Você é levado ao seu perfil já logado.
3. **Criar (C)**: em "Nova notícia", publique uma notícia com título, link de imagem (`https://…`) e texto.
4. **Listar e ler (R)**: a notícia aparece na home (com paginação) e abre na página de detalhe.
5. **Editar (U)**: no perfil ou no detalhe, use "Editar" e salve.
6. **Interações**: curta, descurta e comente a notícia; pesquise pelo título na barra superior.
7. **Excluir (D)**: no perfil, use o ícone da lixeira na notícia.
8. **Login e logout**: saia pelo ícone ao lado do nome e entre de novo com o e-mail e a senha.
9. **Autorização**: cadastre um segundo usuário e confirme que ele não consegue editar nem excluir a notícia do primeiro (a API responde 403).
10. **XSS**: publique um texto com `<img src=x onerror=alert(1)>`; ele aparece como texto, sem executar.
11. **Validação**: tente cadastrar com e-mail inválido ou senha curta; os erros aparecem nos campos.

---

## 🩺 Problemas comuns

| Sintoma | Causa e solução |
| ------- | --------------- |
| Docker: a API fica `unhealthy` e `docker compose logs backend` mostra `Authentication failed` | Já existe um volume do Mongo criado antes com outra senha (a senha só é definida na primeira subida). Rode `docker compose down -v` e `docker compose up -d --build`. |
| Sem Docker: `Authentication failed` | O `DATABASE_URL` do `backend/.env` tem usuário/senha, mas o MongoDB local não usa autenticação. Use `mongodb://localhost:27017/sertaonews`. |
| Sem Docker: `connect ECONNREFUSED 127.0.0.1:27017` | O MongoDB não está rodando. Inicie o serviço do MongoDB (ou use o Atlas). |
| `Variável de ambiente obrigatória ausente` | Falta criar o `.env` a partir do `.env.example` (raiz para Docker, `backend/` para npm). |
| Porta ocupada (8080, 3001, 5173 ou 27017) | No Docker, defina outras no `.env` (`FRONTEND_PORT`, `API_PORT`, `MONGO_PORT`). Sem Docker, mude `PORT` no `backend/.env`. |
| Build do Docker falha com `TLS handshake timeout` | O Docker Hub está inacessível na rede. Baixe as imagens base pelo espelho do Google e rode o build de novo: `docker pull mirror.gcr.io/library/node:22-slim && docker tag mirror.gcr.io/library/node:22-slim node:22-slim`, e o mesmo para `nginx:1.27-alpine` e `mongo:7`. |

---

## 📡 Endpoints da API

Base: `/api`. Rotas marcadas com 🔒 exigem o header `Authorization: Bearer <token>`.

### Autenticação

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| POST | `/auth/register` | Cadastra usuário. Body: `name`, `email`, `password` (opcionais: `username`, `avatar`, `background`). Retorna `{ token, user }` |
| POST | `/auth/login` | Login. Body: `email`, `password`. Retorna `{ token, user }` |

### Usuários

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| GET 🔒 | `/users/me` | Dados do usuário logado |
| PATCH 🔒 | `/users/me` | Atualiza nome, username, e-mail, senha, avatar ou capa |
| DELETE 🔒 | `/users/me` | Exclui a conta (e suas notícias, curtidas e comentários) |
| GET | `/users/:id` | Perfil público (sem e-mail) |
| GET | `/users/:id/posts` | Notícias de um usuário |

### Notícias (entidade principal)

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| GET | `/posts?limit=6&offset=0` | Lista paginada (mais recentes primeiro) |
| GET | `/posts/latest` | Notícia mais recente (destaque da home) |
| GET | `/posts/search?title=texto` | Busca por título |
| GET | `/posts/:id` | Detalhe com autor, curtidas e comentários |
| GET 🔒 | `/posts/me` | Notícias do usuário logado |
| POST 🔒 | `/posts` | Cria. Body: `title`, `banner` (URL http/https), `text` |
| PATCH 🔒 | `/posts/:id` | Atualiza (somente o autor) |
| DELETE 🔒 | `/posts/:id` | Exclui (somente o autor) |
| PATCH 🔒 | `/posts/:id/like` | Curtir / descurtir |
| POST 🔒 | `/posts/:id/comments` | Comenta. Body: `message` |
| DELETE 🔒 | `/posts/:id/comments/:commentId` | Apaga comentário (autor do comentário ou da notícia) |
| GET | `/health` | Status da API e do banco |

Respostas de erro seguem o formato `{ "message": "...", "errors": [{ "field", "message" }] }` com o status HTTP adequado (400, 401, 403, 404, 409, 429, 500).

### Modelo de dados

- **User**: `name`, `username` (único), `email` (único), `password` (hash bcrypt, nunca retornado), `avatar`, `background`, `createdAt`.
- **Post**: `user` (ref → User), `title`, `banner`, `text`, `likes` ([ref → User]), `comments` ([{ `user` (ref → User), `message`, `createdAt` }]), `createdAt`, `updatedAt`.

Relacionamentos: **usuário → notícias** (1:N), **usuário → curtidas** e **usuário → comentários**.

---

## 🔐 Segurança

| Requisito | Como foi feito |
| --------- | -------------- |
| Hash de senha | `bcrypt` (10 rounds) em hook `pre("save")` do Mongoose. O campo tem `select: false` e nunca volta nas respostas. |
| JWT | Token assinado com `JWT_SECRET` (via `.env`), expira em 1 dia. O middleware `auth` valida o token e confirma que o usuário ainda existe. |
| Autorização | Só o autor pode editar/excluir sua notícia (403 caso contrário). |
| CORS | Apenas as origens de `CORS_ORIGIN` são aceitas, com métodos e headers restritos. |
| Validação de entrada | Schemas **zod** em todos os endpoints (tipos, tamanhos, formato de e-mail, URLs, ObjectId). Campos não previstos são descartados (evita *mass assignment*, ex.: enviar `user` ou `likes` ao criar notícia). Validações também nos schemas do Mongoose. |
| NoSQL injection | Middleware que remove chaves iniciadas com `$` ou com `.`; zod exige strings onde se espera texto; `strictQuery` no Mongoose. Ex.: `{"email": {"$gt": ""}}` no login retorna 400. |
| Regex injection / ReDoS | O termo da busca é escapado antes de ir para o `$regex`. |
| XSS | O React escapa todo conteúdo renderizado (não usamos `dangerouslySetInnerHTML`). URLs de imagem só aceitam `http(s)://` (bloqueia `javascript:`). O nginx envia **Content-Security-Policy** que só permite scripts do próprio site. |
| Força bruta | `express-rate-limit` nas rotas de login/cadastro. |
| Cabeçalhos HTTP | `helmet` na API e cabeçalhos de segurança no nginx; `x-powered-by` desativado. |
| Segredos | `.env` no `.gitignore`; só os `.env.example` vão para o repositório. No Docker, MongoDB com usuário e senha. |
| Erros | Middleware central devolve mensagens padronizadas sem stack trace. |

> Observação: o token é guardado no `localStorage`, abordagem comum em SPAs. Como mitigação de XSS, contamos com o escape do React e a CSP. Uma evolução possível seria usar cookie `httpOnly`.

---

## 🧪 Testando a API com Postman / Thunder Client

1. Crie um usuário: `POST http://localhost:3001/api/auth/register` com body JSON `{"name": "Seu Nome", "email": "voce@exemplo.com", "password": "123456"}` (ou, se rodou o seed, faça login com `demo@sertaonews.dev` / `demo123` em `POST /api/auth/login`).
2. Copie o `token` da resposta.
3. Nas rotas 🔒, adicione o header `Authorization: Bearer <token>`.

## 🤝 Fluxo de trabalho da dupla (Git)

- `main` sempre estável; cada funcionalidade em uma branch (`feat/backend-posts`, `feat/frontend`, `chore/docker-backend`...).
- Integração por **Pull Request**, com revisão do outro integrante.
- Commits pequenos e descritivos, no padrão *Conventional Commits* (`feat:`, `fix:`, `docs:`, `chore:`).

## 📚 Referência

Projeto inspirado no projeto BreakingNews, do curso da Codethi ([api-breakingnews](https://github.com/codethi/api-breakingnews) e [spa-breakingnews-new](https://github.com/codethi/spa-breakingnews-new)). Esta versão reorganiza o código em monorepo, adiciona validação, tratamento de erros, regras de autorização, comentários/curtidas no front, edição de perfil, MongoDB local via Docker e várias correções de segurança.

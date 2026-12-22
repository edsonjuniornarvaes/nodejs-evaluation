# NLW Heat — Node.js (`nodejs-evaluation`)

API do NLW Heat (Rocketseat, DoWhile 2021): login com GitHub (OAuth + JWT),
mural de mensagens com as 3 últimas, envio de mensagem autenticado e
broadcast em tempo real via Socket.io (evento `new_message`).
É o backend dos projetos irmãos `reactjs-evaluation` (web) e
`reactnative-evaluation` (mobile).

## Stack

- Node.js + TypeScript 5.9 + Express 5 + cors
- Prisma 7 (client gerado em `src/generated/prisma`, ignorado no git) com
  driver adapter `@prisma/adapter-better-sqlite3` + SQLite
- Socket.io 4, jsonwebtoken 9, axios 1 (GitHub API), dotenv
- tsx (dev)

## Como rodar

Pré-requisitos: Node.js atual (validado com Node 24) e um app OAuth do
GitHub (callback para a sua URL).

```bash
npm install
# .env (não versionado):
# GITHUB_CLIENT_ID=...
# GITHUB_CLIENT_SECRET=...
# JWT_SECRET=...
# DATABASE_URL=file:./prisma/dev.db   (opcional; esse é o padrão)
npx prisma db push     # cria as tabelas no SQLite (ver Status sobre migrations)
npm run dev            # porta 4000
```

Rotas: `GET /github` (redirect OAuth), `GET /signin/callback`,
`POST /authenticate`, `POST /messages` (autenticado),
`GET /messages/last3`, `GET /profile` (autenticado).

## Scripts

| Script | O que faz |
| --- | --- |
| `npm run dev` | Servidor em desenvolvimento (tsx watch, porta 4000) |
| `npm run build` | `prisma generate && tsc` (saída em `dist/`) |
| `npm start` | `node dist/server.js` |
| `npm run typecheck` | `tsc --noEmit` (requer client gerado) |
| `npm run prisma:generate` / `prisma:migrate` | Prisma CLI |

## Estrutura

```
prisma/
  schema.prisma          # User e Message (tabelas users/messages)
  migrations/            # histórico de 2021 (ver Status)
  dev.db                 # SQLite versionado da época (não usar em produção)
prisma.config.ts         # config do Prisma 7
src/
  app.ts                 # Express + HTTP + Socket.io + rotas OAuth
  server.ts              # listen na porta 4000
  routes.ts
  controllers/ services/ # AuthenticateUser, CreateMessage, GetLast3, Profile
  middleware/ensureAuthenticated.ts
  prisma/index.ts        # PrismaClient com adapter better-sqlite3
  @types/express/        # request.user_id
public/                  # página estática de teste do OAuth
```

## Status

Projeto de estudo, atualizado em 2026-12-21: Prisma 3 → 7 (config nova,
driver adapter SQLite, client gerado), Express 4 → 5, jsonwebtoken 8 → 9,
TypeScript 4.4 → 5.9, `ts-node-dev` → tsx, stubs `@types/axios` e
`@types/socket.io` removidos. Validado com `npm run build`,
`prisma db push` em SQLite temporário e smoke test do servidor
(`GET /messages/last3` → `[]`).
Atenção pré-existente: há migrations duplicadas de 2021
(`create_user`/`create_messages` duas vezes), então `prisma migrate deploy`
num banco novo falha — use `prisma db push` ou limpe o histórico de
migrations. Sem testes automatizados.
Lockfile: `package-lock.json` (npm); `yarn.lock` legado removido.

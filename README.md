# Projeto Cecília — 15 Anos

Convite digital com RSVP por **convite / família**.

## Dados oficiais do evento

| Item | Valor |
|---|---|
| Data | **20 de março de 2027** (20/03/2027) |
| Horário | **22h00** |
| Local | **Villa Jardim** |
| Referência do local | https://www.instagram.com/villajardimdiv?srtk=czJlMmlwM2p0NTRq |

> Estes dados são os definitivos. Informações antigas (Rotary Clube, 19/09/2026, outros horários) devem ser desconsideradas.

## Estrutura do projeto

- `index.html`, `splash.css`, `splash.js` — splash screen (repassa o `?token=` para o convite).
- `convite.html`, `convite.css`, `convite.js` — convite e seção de RSVP por família.
- `admin.html`, `admin.css`, `admin.js` — painel administrativo protegido por senha.
- `Imagens/`, `video/` — mídias do convite.
- `backend/` — API RSVP em Node.js + Express 5 + PostgreSQL (Neon).

## Backend

A documentação completa está em [`backend/README.md`](backend/README.md).

Resumo:

```bash
cd backend
npm install
npm run dev      # desenvolvimento
npm test         # testes isolados, sem acessar o Neon
npm start        # produção
```

Banco de dados (sempre com confirmação explícita):

```bash
npm run migrate -- --confirm   # aplica as migrações pendentes
npm run seed -- --confirm      # cadastra os 39 convites e gera os links
```

- `migrate` usa `DIRECT_URL` (conexão direta) e cai para `DATABASE_URL` se ela não existir.
- `seed` só insere se `public.convites` e `public.convidados` estiverem vazias, respeitando o teto de 100 pessoas.
- Os links gerados ficam em `backend/saida-links-convidados.csv`, que contém tokens e **é ignorado pelo Git**.

Rotas:

- `GET /api/health`
- `GET /api/convite/:token`
- `POST /api/convite/:token/rsvp`
- `PATCH /api/convite/:token/membros/:membroId`
- `GET /api/admin/convites` (Bearer `ADMIN_PASSWORD`)
- `POST /api/admin/convites` (Bearer `ADMIN_PASSWORD`)
- `POST /api/admin/convites/:id/membros` (Bearer `ADMIN_PASSWORD`)

## Convite e RSVP

- Cada convite/família recebe um link exclusivo: `convite.html?token=...` (ou `/?token=...`).
- O token é lido do `window.location.search` (`?token=` ou `?t=`) e usado na API REST.
- O responsável confirma ou recusa a família; cada familiar pode ser confirmado ou removido individualmente.
- A inclusão de acompanhantes extras é exclusiva do painel administrativo.
- A URL da API fica em `API_BASE_URL` no topo de `convite.js` (`http://localhost:3000` em desenvolvimento).

## Painel administrativo

Acesse `admin.html`, informe a senha configurada em `ADMIN_PASSWORD` e acompanhe:

- placar real de pessoas (confirmadas, pendentes, não irão e vagas livres de 100);
- busca por convite ou familiar e filtros por status;
- contagem de confirmados por família, lista de membros e badge `EXTRA`;
- cópia do link de cada convite para WhatsApp;
- exportação de todas as pessoas em CSV;
- criação de novos convites individuais ou familiares;
- inclusão de membros/acompanhantes extras em convites existentes.

A senha fica apenas em `sessionStorage`; a API valida o cabeçalho `Authorization: Bearer <senha>`.

## Situação atual

- ✅ Backend refatorado para 39 convites / 91 pessoas (9 vagas livres no teto de 100).
- ✅ Migração `002_convites_familia.sql` criada e idempotente.
- ✅ API com consulta por família, RSVP do responsável, familiares individuais e inclusão de extras apenas pelo admin.
- ✅ Painel administrativo com autenticação, resumo, busca, filtros, links, exportação CSV e inclusão de membros.
- ✅ Frontend integrado, com identidade visual dourada/azul-marinho.
- ✅ 45 testes automatizados (100% de aprovação, sem acessar o banco real).
- ⏳ Deploy no Render/Netlify pendente: configurar `API_BASE_URL`, `DATABASE_URL`/`DIRECT_URL`, `FRONTEND_URL` e `ADMIN_PASSWORD`.

# MedNet

Marketplace de farmácias que eu construí para juntar, num projeto só, as peças de uma aplicação web completa: frontend em React, API REST, banco de dados, login com papéis diferentes e regra de negócio que não é só CRUD de cadastro.

A ideia: o cliente procura remédio no catálogo de várias farmácias, envia a receita quando o produto exige, o farmacêutico valida, o pedido anda pelos status até sair para entrega e um entregador pode assumir a entrega. Cada papel enxerga só o que faz sentido para ele.

## O que tem dentro

- Catálogo com busca, preço, estoque e validade por farmácia
- Upload de receita médica com validação do farmacêutico (pendente, aprovada ou rejeitada)
- Pedidos com fluxo de status: pendente, aprovado, preparando, saiu para entrega, entregue, além do status de pagamento
- Entregadores assumindo pedidos e atualizando a entrega
- Cadastro e login com JWT e papéis de cliente, farmacêutico, admin e entregador

## Stack

Backend em Node com Express e TypeScript, Prisma com SQLite e senhas com bcrypt. As rotas ficam em `/api/auth`, `/api/products`, `/api/prescriptions`, `/api/orders` e `/api/pharmacies`.

Frontend em React 18 com TypeScript e Vite, ícones do Lucide e deploy configurado no Netlify (`netlify.toml` na raiz).

## Rodando local

Backend primeiro:

```bash
cd backend
npm install
cp .env.example .env
npx prisma migrate dev
npm run db:seed
npm run dev
```

A API sobe em `http://localhost:5000` e tem um health check em `/health`. O seed é opcional, mas sem ele o catálogo abre vazio e o projeto parece quebrado, então recomendo rodar.

Depois o frontend:

```bash
cd frontend
npm install
npm run dev
```

Abre em `http://localhost:3000`. Em desenvolvimento o Vite redireciona `/api` para o backend local. Em produção, aponte `VITE_API_BASE` para a URL pública da API.

Build de produção:

```bash
cd backend && npm run build && npm start
cd frontend && npm run build
```

## Variáveis de ambiente

No `backend/.env`: `PORT` (padrão 5000), `NODE_ENV` e `JWT_SECRET`, que assina os tokens de login. No `frontend/.env`: `VITE_API_BASE`. Os arquivos `.env.example` mostram o formato. Valor real de segredo nunca vai para o repositório.

## Organização

```
backend/
  prisma/schema.prisma   User, Pharmacy, Product, Prescription, Order
  prisma/seed.ts         dados de exemplo
  src/index.ts           servidor e registro das rotas
  src/middleware/        autenticação JWT
  src/routes/            auth, products, prescriptions, orders, pharmacies
frontend/src/App.tsx     aplicação React
netlify.toml             deploy do frontend
```

## Estado do projeto

Funciona de ponta a ponta no ambiente local e o build do frontend passa. Sendo sincero sobre o que ainda falta: testes automatizados das rotas, quebrar o `App.tsx` em componentes menores (ele cresceu mais do que devia) e trocar o SQLite por PostgreSQL se um dia isso for para produção de verdade. Também quero colocar CI no GitHub Actions para o build rodar a cada push.

Foi o projeto em que mais aprendi sobre como as peças se encaixam: modelar os dados antes de sair escrevendo rota economizou muita dor de cabeça depois.

---

Eduardo Rodrigues Marques. Portfólio: [eduardormarques.github.io](https://eduardormarques.github.io/) · LinkedIn: [eduardo-rodrigues-921935234](https://www.linkedin.com/in/eduardo-rodrigues-921935234) · eduardowork022381@gmail.com

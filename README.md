# MedNet — Marketplace de Farmácias

> Projeto de estudo de [Eduardo Rodrigues Marques](https://github.com/eduardormarques), em transição do suporte técnico para o desenvolvimento de software. É o meu projeto mais completo: frontend e backend em TypeScript, com autenticação, banco de dados e regras de negócio de farmácia.

## O que faz
Plataforma que conecta **clientes, farmácias, farmacêuticos e entregadores**:
- **Catálogo de produtos** de várias farmácias, com busca, preço, estoque e validade;
- **Receitas médicas**: upload pelo cliente e validação pelo farmacêutico (pendente/aprovada/rejeitada);
- **Pedidos**: checkout, status do pedido (pendente → aprovado → preparando → saiu para entrega → entregue) e status de pagamento;
- **Entregadores**: podem assumir pedidos e atualizar a entrega;
- **Autenticação** com cadastro, login e papéis de usuário (cliente, farmacêutico, admin, entregador).

## Tecnologias
**Backend** (`backend/`)
- Node.js + Express + TypeScript
- Prisma ORM com SQLite
- Autenticação JWT + senhas com bcrypt
- Rotas REST: `/api/auth`, `/api/products`, `/api/prescriptions`, `/api/orders`, `/api/pharmacies`

**Frontend** (`frontend/`)
- React 18 + TypeScript + Vite
- Ícones Lucide
- Configuração de deploy no Netlify (`netlify.toml` na raiz)

## Como rodar

### Backend
```bash
cd backend
npm install
cp .env.example .env        # ajuste as variáveis (veja abaixo)
npx prisma migrate dev      # cria o banco SQLite local
npm run db:seed             # popula com dados de exemplo (opcional)
npm run dev                 # API em http://localhost:5000 (health check em /health)
```

### Frontend
```bash
cd frontend
npm install
npm run dev                 # http://localhost:3000
```
Em desenvolvimento, o Vite redireciona `/api` para o backend local (porta 5000). Em produção, defina `VITE_API_BASE` com a URL pública da API (veja `frontend/.env.example`).

### Build de produção
```bash
cd backend && npm run build && npm start
cd frontend && npm run build
```

## Variáveis de ambiente
Backend (`backend/.env`, nunca commite valores reais):
| Variável | Para que serve |
|---|---|
| `PORT` | Porta da API (padrão 5000) |
| `NODE_ENV` | Ambiente (`development`/`production`) |
| `JWT_SECRET` | Segredo usado para assinar os tokens de login |

Frontend (`frontend/.env`): `VITE_API_BASE` com a URL pública da API em produção.

## Estrutura de pastas
```
MedNet/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma   # modelos: User, Pharmacy, Product, Prescription, Order
│   │   └── seed.ts         # dados de exemplo
│   └── src/
│       ├── index.ts        # servidor Express e registro das rotas
│       ├── db.ts           # cliente Prisma
│       ├── middleware/     # autenticação JWT
│       └── routes/         # auth, products, prescriptions, orders, pharmacies
├── frontend/
│   └── src/
│       ├── App.tsx         # aplicação React
│       ├── main.tsx
│       └── index.css
├── netlify.toml            # deploy do frontend
└── README.md
```

## O que aprendi
APIs REST com Express e TypeScript, modelagem de dados relacionais com Prisma, autenticação com JWT e papéis de usuário, integração frontend/backend e organização de um projeto full stack.

## Status e próximos passos
Projeto de estudo em evolução. Próximos passos: testes automatizados das rotas, separar o `App.tsx` em componentes, migrar o banco para PostgreSQL em produção e CI no GitHub Actions.

## Autor
**Eduardo Rodrigues Marques** — Brasília, DF ·
[GitHub](https://github.com/eduardormarques) ·
[LinkedIn](https://www.linkedin.com/in/eduardo-rodrigues-921935234) ·
eduardowork022381@gmail.com

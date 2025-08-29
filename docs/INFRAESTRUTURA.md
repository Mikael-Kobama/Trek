# 🛠️ Infraestrutura do Projeto QRGuard

## 🌍 Visão Geral
O sistema será composto por:
- **Aplicativo Mobile (React Native/Expo)** → Geração e leitura de QR Codes.
- **Backend (Node.js/TS/Express)** → API para registro e sincronização.
- **Banco de Dados (Supabase/PostgreSQL)** → Persistência de dados.
- **Frontend Web (Next.js/Vercel)** → Painel de histórico e gerenciamento.

## 🔄 Fluxo de Funcionamento
1. Usuário cria conta no app (Supabase Auth).
2. Aparelho secundário gera QR Code → contém ID + hash + timestamp.
3. Aparelho principal lê QR → envia requisição para API.
4. API valida dados e armazena em banco (Supabase).
5. Banco registra evento → `user_id`, `device_id`, `responsável`, `hora`, `localização`.
6. Usuário acessa histórico pelo app ou site.
7. Sistema envia alertas push se limite de tempo/distância for excedido.

## 📦 Estrutura de Arquivos do Repositório
```
projeto_qrcode/
│── backend/                # API Node.js/TypeScript
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   └── utils/
│   └── package.json
│
│── frontend/               # Web (Next.js)
│   ├── pages/
│   ├── components/
│   ├── public/
│   └── package.json
│
│── mobile/                 # App React Native (Expo)
│   ├── src/
│   │   ├── screens/
│   │   ├── components/
│   │   └── services/
│   └── app.json
│
│── docs/                   # Documentação
│   ├── README.md
│   ├── PROPOSTA_PROJETO.md
│   └── INFRAESTRUTURA.md
│
└── .gitignore
```

## 📊 Banco de Dados (Supabase/Postgres)
### Tabelas principais:
- **users** → id, email, senha, plano, criado_em
- **devices** → id, user_id, tipo, mac/ip, registrado_em
- **sessions** → id, device_id, responsável, hora, localização
- **alerts** → id, user_id, tipo, limite, ativo

## 💰 Custos (MVP)
- **Render Free Tier** → API backend grátis (750h/mês).
- **Supabase Free Tier** → 500MB storage, 50MB db, 50k requisições/mês.
- **Vercel Free Tier** → deploy frontend grátis.
- **Expo Free** → testes mobile, push notifications grátis.

## 🔮 Próximos Passos
- Criar MVP funcional em ambiente gratuito.
- Validar com 50-100 usuários.
- Estruturar planos pagos para escalabilidade.

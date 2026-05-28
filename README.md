# 💈 BarberPro — Sistema Completo para Barbearias

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-Fullstack-black?style=for-the-badge&logo=next.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Google-Auth-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Stripe-Payments-635BFF?style=for-the-badge&logo=stripe&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-Deploy-black?style=for-the-badge&logo=vercel" />
</p>

<p align="center">
Sistema completo para barbearias inspirado no modelo do iFood, com agendamento online, pagamentos, autenticação Google e painel administrativo.
</p>

---

# ✨ Visão Geral

O **BarberPro** é uma plataforma moderna para gestão de barbearias, permitindo que clientes encontrem barbeiros, realizem agendamentos online, efetuem pagamentos e acompanhem seus atendimentos em tempo real.

O sistema funciona no modelo semelhante ao iFood:

* 💈 Barbearias cadastram seus serviços
* 👤 Clientes realizam pedidos/agendamentos
* 📅 Sistema organiza horários automaticamente
* 💳 Pagamentos online integrados
* 📍 Localização e busca inteligente

---

# 🚀 Funcionalidades

# 👤 Área do Cliente

* 🔐 Login com Google
* 📅 Agendamento online
* 💳 Pagamento integrado
* ⭐ Avaliação de barbeiros
* 📍 Busca de barbearias próximas
* ❤️ Favoritos
* 📜 Histórico de atendimentos
* 🔔 Notificações em tempo real
* 📱 Interface responsiva estilo app

---

# 💈 Área da Barbearia

* 📊 Dashboard administrativo
* 👨‍🔧 Cadastro de barbeiros
* ✂ Cadastro de serviços
* 🕒 Controle de agenda
* 💰 Gestão financeira
* 📈 Relatórios completos
* 🎟 Cupons e promoções
* 📦 Controle de pedidos/agendamentos
* 📲 Gestão via celular

---

# 🛠 Painel Administrativo

* 👥 Gestão de usuários
* 🏪 Aprovação de barbearias
* 📊 Métricas do sistema
* 💳 Controle financeiro
* 🚫 Bloqueio e moderação
* 📈 Analytics em tempo real

---

# 🧰 Tecnologias Utilizadas

| Tecnologia                                                                                                                   | Função                    |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" width="18"/> **Next.js**            | Frontend + Backend        |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="18"/> **React**                | Interface do usuário      |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18"/> **TypeScript** | Tipagem estática          |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="18"/> **PostgreSQL** | Banco de dados            |
| ☁ **Supabase / Neon**                                                                                                        | Banco PostgreSQL na nuvem |
| 🔐 **Google OAuth**                                                                                                          | Autenticação              |
| 💳 **Stripe**                                                                                                                | Pagamentos online         |
| 🎨 **TailwindCSS**                                                                                                           | Estilização               |
| 🔥 **Prisma ORM**                                                                                                            | Manipulação do banco      |
| ⚡ **Socket.IO / Pusher**                                                                                                     | Tempo real                |
| ▲ **Vercel**                                                                                                                 | Deploy                    |

---

# 🏗 Arquitetura do Sistema

```mermaid id="d2vb0n"
flowchart TD
    A[👤 Cliente] --> B[🌐 Frontend Next.js]
    B --> C[⚙ API Backend]
    C --> D[(🐘 PostgreSQL Cloud)]
    C --> E[🔐 Google Auth]
    C --> F[💳 Stripe]
    C --> G[📡 Tempo Real]
```

---

# 📱 Funcionalidades Mobile

* 📲 PWA instalável
* 🔔 Push Notifications
* ⚡ Performance otimizada
* 📍 Geolocalização
* 📅 Agenda dinâmica

---

# 🔐 Sistema de Autenticação

## Login disponíveis

* ✅ Google OAuth
* ✅ Email e senha
* ✅ Recuperação de senha
* ✅ JWT Authentication

---

# 💳 Sistema de Pagamentos

Integrações suportadas:

* 💳 Cartão de crédito
* 📲 PIX
* 💵 Carteira digital

---

# 📊 Dashboard Financeiro

* 💰 Faturamento diário
* 📈 Relatórios mensais
* 📉 Controle de cancelamentos
* 🧾 Histórico financeiro
* 📊 Gráficos em tempo real

---

# 📂 Estrutura do Projeto

```bash id="j2r5wd"
.
├── app/
├── components/
├── prisma/
├── public/
├── services/
├── hooks/
├── lib/
├── types/
├── middleware.ts
├── package.json
└── README.md
```

---

# 🚀 Instalação

## 1️⃣ Clone o projeto

```bash id="rj7mx3"
git clone https://github.com/seu-usuario/barberpro.git
```

---

## 2️⃣ Acesse a pasta

```bash id="5zv4qb"
cd barberpro
```

---

## 3️⃣ Instale as dependências

```bash id="khm7y1"
npm install
```

---

# ⚙ Configuração do Ambiente

Crie o arquivo:

```bash id="v3b9uk"
.env
```

## Variáveis de ambiente

```env id="r6gn5k"
DATABASE_URL=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
NEXTAUTH_SECRET=
NEXTAUTH_URL=
STRIPE_SECRET_KEY=
```

---

# 🐘 Banco PostgreSQL

O sistema utiliza PostgreSQL em nuvem via:

* Supabase
* Neon
* Railway
* Render

---

# ▶️ Executando o Projeto

```bash id="n0q6tv"
npm run dev
```

---

# 🌐 Acesse

```bash id="utk4db"
http://localhost:3000
```

---

# 📈 Recursos Avançados

* 🧠 IA para recomendação de horários
* 📍 Busca inteligente por localização
* 🔥 Sistema de fidelidade
* 🎟 Cashback
* 📦 Marketplace de produtos
* 📅 Integração com Google Calendar
* 📲 Aplicativo mobile futuro

---

# 🔒 Segurança

* 🔐 JWT Authentication
* 🛡 Proteção CSRF
* 🔑 OAuth2
* 🚫 Rate Limit
* 🔒 Hash de senhas
* 📜 Logs de auditoria

---

# ☁ Deploy

Deploy recomendado:

| Serviço     | Função           |
| ----------- | ---------------- |
| ▲ Vercel    | Frontend         |
| 🐘 Supabase | Banco            |
| ⚡ Railway   | Backend opcional |

---

# 📄 Licença

Este projeto está sob licença MIT.

---

# 🤝 Contribuição

Contribuições são bem-vindas!

1. Fork o projeto
2. Crie uma branch
3. Faça commit das alterações
4. Abra um Pull Request

---

<p align="center">
💈 Desenvolvido com ❤️ para revolucionar barbearias
</p>

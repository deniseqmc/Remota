# REMOTA - Rede Social de Vagas Remotas 🚀

Uma plataforma moderna e inteligente para conectar profissionais brasileiros com oportunidades de trabalho remoto.

## 🎯 Características Principais

- **Autenticação Segura**: Login e cadastro com JWT
- **Perfil Profissional**: Bio, habilidades, experiências e currículo
- **Feed de Vagas**: Vagas remotas com filtros avançados
- **Comunidades**: Estilo Orkut com posts, comentários e curtidas
- **IA Adaptativa**: Otimização automática de currículo com ATS
- **Dashboard Inteligente**: Score de compatibilidade e vagas salvas

## 🎨 Design System

**Paleta de Cores:**
- Roxo Principal: `#5B4DFF`
- Roxo Secundário: `#7C3AED`
- Fundo Claro: `#F8FAFC`
- Verde CTA: `#22C55E`

**Tipografia:**
- Títulos: Poppins
- Textos: Inter

## 📦 Tech Stack

### Frontend
- React 18 + TypeScript
- Tailwind CSS
- Zustand (State Management)
- Axios (HTTP Client)
- React Router v6

### Backend
- Node.js + Express
- MongoDB + Mongoose
- JWT (JSON Web Tokens)
- OpenAI API (IA)
- Multer (File Upload)
- CORS

### Deploy
- Frontend: Vercel
- Backend: Railway / Render
- Database: MongoDB Atlas

## 🚀 Quick Start

### Pré-requisitos
- Node.js 18+
- npm ou yarn
- MongoDB (local ou Atlas)
- OpenAI API Key

### Instalação

```bash
# Clone o repositório
git clone https://github.com/deniseqmc/remota.git
cd remota

# Backend
cd backend
npm install
cp .env.example .env
npm run dev

# Frontend (novo terminal)
cd frontend
npm install
cp .env.example .env
npm start
```

## 📁 Estrutura do Projeto

```
remota/
├── frontend/                 # React + TypeScript
│   ├── src/
│   │   ├── components/       # Componentes reutilizáveis
│   │   ├── pages/            # Páginas da aplicação
│   │   ├── services/         # API calls
│   │   ├── store/            # Zustand state
│   │   ├── hooks/            # Custom hooks
│   │   └── styles/           # Tailwind config
│   └── package.json
├── backend/                  # Node.js + Express
│   ├── src/
│   │   ├── models/           # MongoDB schemas
│   │   ├── routes/           # API routes
│   │   ├── controllers/       # Business logic
│   │   ├── middleware/        # Auth, validation
│   │   ├── services/          # Business services
│   │   └── utils/             # Helpers
│   └── package.json
├── .github/
│   └── workflows/            # CI/CD
└── README.md
```

## 🔑 Variáveis de Ambiente

### Backend (.env)
```
PORT=5000
MONGODB_URI=mongodb+srv://...
JWT_SECRET=seu_secret_aqui
OPENAI_API_KEY=sk-...
NODE_ENV=development
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000
REACT_APP_VERSION=1.0.0
```

## 📚 API Endpoints

### Autenticação
- `POST /auth/register` - Cadastro
- `POST /auth/login` - Login
- `POST /auth/refresh` - Refresh token

### Usuários
- `GET /users/:id` - Perfil
- `PUT /users/:id` - Atualizar perfil
- `GET /users/:id/resume` - Download currículo

### Vagas
- `GET /jobs` - Listar vagas
- `POST /jobs` - Criar vaga
- `GET /jobs/:id` - Detalhes
- `POST /jobs/:id/apply` - Candidatar-se

### Comunidades
- `GET /communities` - Listar comunidades
- `POST /communities/:id/posts` - Criar post
- `POST /posts/:id/comments` - Comentar
- `POST /posts/:id/like` - Curtir

### IA
- `POST /ai/adapt-resume` - Adaptar currículo

## 🤝 Contributing

Contribuições são bem-vindas! Por favor:

1. Faça um Fork
2. Crie uma branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja [LICENSE](LICENSE) para mais detalhes.

## 👨‍💼 Autor

**Denise QMC**
- GitHub: [@deniseqmc](https://github.com/deniseqmc)

## 📞 Suporte

Para dúvidas ou sugestões, abra uma [Issue](https://github.com/deniseqmc/remota/issues).

---

**REMOTA** - Conectando profissionais remotos 🌍💼

# GDS GAMES - Plataforma de Jogos Online

## 🎮 Sobre o Projeto

O **GDS GAMES** é uma plataforma completa para hospedagem e compartilhamento de jogos online, desenvolvida com tecnologias modernas e design responsivo. A plataforma permite que usuários criem contas, façam upload de jogos, interajam através de chat em tempo real e descubram novos jogos criados pela comunidade.

## 🌐 Acesso à Plataforma

**URL de Produção:** https://9yhyi3c8eyz5.manus.space

## ✨ Funcionalidades Principais

### 🔐 Sistema de Verificação de Usuário
- **Registro de novos usuários** com validação de dados
- **Login/Logout** com autenticação JWT
- **Perfis de usuário** personalizáveis
- **Níveis de permissão** (usuário, moderador, admin)

### 🔍 Barra de Procura Avançada
- **Busca por nome** do jogo em tempo real
- **Filtros por categoria** (ação, aventura, puzzle, etc.)
- **Busca avançada** com múltiplos critérios
- **Resultados paginados** para melhor performance

### 🎯 Sistema de Jogos
- **Upload de jogos** (HTML5, Unity WebGL, arquivos ZIP)
- **Visualização em grid/lista** responsiva
- **Página individual** para cada jogo com detalhes
- **Sistema de avaliações** (1-5 estrelas)
- **Comentários** e discussões por jogo
- **Categorização** por gêneros
- **Contador de visualizações** e estatísticas

### 💬 Chat de Bate-papo em Tempo Real
- **Chat global** para toda a comunidade
- **Salas temáticas** (jogos, ajuda, discussões)
- **WebSocket** para mensagens instantâneas
- **Histórico de mensagens** persistente
- **Moderação** de conteúdo
- **Usuários online** em tempo real

## 🛠️ Tecnologias Utilizadas

### Backend
- **Flask** - Framework web Python
- **SQLAlchemy** - ORM para banco de dados
- **Flask-JWT-Extended** - Autenticação JWT
- **Flask-SocketIO** - WebSocket para chat em tempo real
- **Flask-CORS** - Suporte a CORS
- **SQLite** - Banco de dados (desenvolvimento)
- **Werkzeug** - Utilitários web e segurança

### Frontend
- **React 18** - Biblioteca JavaScript
- **React Router** - Roteamento SPA
- **Tailwind CSS** - Framework CSS utilitário
- **shadcn/ui** - Componentes UI modernos
- **Lucide Icons** - Ícones SVG
- **Socket.IO Client** - Cliente WebSocket
- **Axios** - Cliente HTTP
- **React Hot Toast** - Notificações

### Ferramentas de Desenvolvimento
- **Vite** - Build tool e dev server
- **ESLint** - Linting JavaScript
- **pnpm** - Gerenciador de pacotes

## 🎨 Design e UX

### Tema Visual
- **Tema escuro moderno** com estética gaming
- **Paleta de cores:** Azul neon (#00D4FF), Roxo (#8B5CF6), Preto (#0F0F0F)
- **Animações suaves** e micro-interações
- **Layout responsivo** para mobile e desktop
- **Ícones e elementos visuais** relacionados a games

### Experiência do Usuário
- **Navegação intuitiva** com header fixo
- **Feedback visual** para todas as ações
- **Loading states** e skeleton screens
- **Notificações toast** para feedback
- **Formulários validados** com mensagens de erro claras

## 📁 Estrutura do Projeto

```
gds-games/
├── backend/                    # Servidor Flask
│   ├── src/
│   │   ├── main.py            # Ponto de entrada
│   │   ├── models/            # Modelos do banco de dados
│   │   │   └── user.py        # User, Game, ChatMessage, etc.
│   │   ├── routes/            # Rotas da API
│   │   │   ├── user.py        # Autenticação e usuários
│   │   │   ├── games.py       # Gerenciamento de jogos
│   │   │   └── chat.py        # Sistema de chat
│   │   ├── static/            # Frontend construído
│   │   └── database/          # Banco SQLite
│   ├── venv/                  # Ambiente virtual Python
│   └── requirements.txt       # Dependências Python
└── frontend/                  # Aplicação React
    ├── src/
    │   ├── components/        # Componentes reutilizáveis
    │   │   ├── ui/           # Componentes shadcn/ui
    │   │   └── Header.jsx    # Header principal
    │   ├── pages/            # Páginas da aplicação
    │   │   ├── Home.jsx      # Página inicial
    │   │   ├── Login.jsx     # Login
    │   │   ├── Register.jsx  # Registro
    │   │   ├── Games.jsx     # Listagem de jogos
    │   │   ├── GameDetail.jsx # Detalhes do jogo
    │   │   ├── Chat.jsx      # Chat em tempo real
    │   │   └── Upload.jsx    # Upload de jogos
    │   ├── context/          # Contextos React
    │   │   └── AuthContext.jsx # Gerenciamento de autenticação
    │   └── App.jsx           # Componente principal
    ├── public/               # Arquivos públicos
    └── package.json          # Dependências Node.js
```

## 🚀 APIs Disponíveis

### Autenticação
- `POST /api/register` - Criar nova conta
- `POST /api/login` - Fazer login
- `GET /api/profile` - Obter perfil do usuário
- `PUT /api/profile` - Atualizar perfil

### Jogos
- `GET /api/games` - Listar jogos (com paginação e filtros)
- `GET /api/games/{id}` - Obter detalhes de um jogo
- `POST /api/games` - Upload de novo jogo
- `POST /api/games/{id}/rate` - Avaliar jogo
- `POST /api/games/{id}/comments` - Adicionar comentário
- `GET /api/categories` - Listar categorias disponíveis

### Chat
- `GET /api/chat/messages` - Obter mensagens (por sala)
- `POST /api/chat/messages` - Enviar mensagem
- `DELETE /api/chat/messages/{id}` - Deletar mensagem
- `GET /api/chat/rooms` - Listar salas de chat
- `GET /api/chat/online-users` - Usuários online

### WebSocket Events
- `connect` - Conectar ao chat
- `join_room` - Entrar em sala
- `leave_room` - Sair de sala
- `send_message` - Enviar mensagem
- `new_message` - Receber mensagem

## 🔧 Configuração Local

### Pré-requisitos
- Python 3.11+
- Node.js 20+
- pnpm

### Backend
```bash
cd gds-games-backend
python -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
python src/main.py
```

### Frontend
```bash
cd gds-games-frontend
pnpm install
pnpm run dev
```

## 🎯 Funcionalidades Testadas

✅ **Sistema de autenticação** - Registro, login, logout
✅ **Navegação** - Todas as páginas e rotas funcionais
✅ **Design responsivo** - Layout adaptável para diferentes telas
✅ **Barra de busca** - Filtros e pesquisa funcionais
✅ **Upload de jogos** - Interface completa para adicionar jogos
✅ **Chat em tempo real** - WebSocket funcionando
✅ **Sistema de avaliações** - Estrelas e comentários
✅ **Performance** - Carregamento otimizado
✅ **Notificações** - Feedback visual para ações

## 🚀 Deploy e Produção

A aplicação está deployada e acessível em:
**https://9yhyi3c8eyz5.manus.space**

### Características do Deploy
- **Servidor Flask** configurado para produção
- **Frontend React** otimizado e minificado
- **CORS** configurado para acesso externo
- **WebSocket** funcionando em produção
- **Banco de dados** SQLite persistente
- **Upload de arquivos** configurado

## 📝 Próximos Passos (Melhorias Futuras)

- **Banco de dados PostgreSQL** para produção
- **Sistema de moderação** avançado
- **Notificações push** para chat
- **Sistema de amizades** entre usuários
- **Torneios e competições** de jogos
- **API de estatísticas** detalhadas
- **Sistema de badges** e conquistas
- **Integração com redes sociais**

## 👥 Suporte

Para dúvidas ou suporte, acesse a plataforma e utilize o chat da comunidade ou entre em contato através dos canais oficiais.

---

**GDS GAMES** - Desenvolvido com ❤️ para a comunidade de gamers!


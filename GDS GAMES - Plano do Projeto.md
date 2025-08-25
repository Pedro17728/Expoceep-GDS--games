# GDS GAMES - Plano do Projeto

## Visão Geral
Site para hospedagem de jogos com funcionalidades completas de gerenciamento de usuários e interação social.

## Funcionalidades Principais

### 1. Sistema de Verificação de Usuário
- Registro de novos usuários
- Login/Logout
- Autenticação JWT
- Perfis de usuário
- Níveis de permissão (usuário comum, moderador, admin)

### 2. Barra de Procura
- Busca por nome do jogo
- Filtros por categoria/gênero
- Busca avançada por tags
- Resultados em tempo real

### 3. Sistema de Jogos
- Upload de jogos (HTML5, Unity WebGL)
- Visualização de jogos em grid/lista
- Página individual para cada jogo
- Sistema de avaliações e comentários
- Categorização por gêneros

### 4. Chat de Bate-papo
- Chat global em tempo real
- Salas de chat por jogo
- Mensagens privadas
- Moderação de chat
- Histórico de mensagens

## Arquitetura Técnica

### Backend (Flask)
- API RESTful
- Autenticação JWT
- WebSocket para chat em tempo real
- Banco de dados SQLite (desenvolvimento)
- Upload e armazenamento de arquivos

### Frontend (React)
- Interface responsiva e moderna
- Componentes reutilizáveis
- Estado global com Context API
- WebSocket client para chat
- Design system consistente

### Estrutura de Pastas
```
gds-games/
├── backend/
│   ├── app.py
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── static/
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── context/
    │   └── utils/
    └── public/
```

## Design e UX
- Tema escuro moderno (gaming aesthetic)
- Cores: Azul neon (#00D4FF), Roxo (#8B5CF6), Preto (#0F0F0F)
- Animações suaves e micro-interações
- Layout responsivo para mobile e desktop
- Ícones e elementos visuais relacionados a games

## Próximos Passos
1. Configurar estrutura do projeto
2. Desenvolver backend com Flask
3. Criar frontend com React
4. Implementar funcionalidades principais
5. Testes e refinamentos
6. Deploy final


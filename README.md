# Spiral Sounds

Uma aplicação web full-stack para uma loja online de discos de vinil clássicos, construída com Node.js e Express.

## Visão Geral

Spiral Sounds é uma plataforma de e-commerce moderna dedicada à venda de discos de vinil clássicos. Oferece aos usuários uma interface intuitiva para navegar pela música por gênero, gerenciar seu carrinho de compras e concluir compras com autenticação segura.

## Funcionalidades

- **Autenticação de Usuário**: Registro e login de usuários com hash seguro de senhas (bcryptjs)
- **Catálogo de Produtos**: Navegue por discos de vinil organizados por gêneros musicais
- **Carrinho de Compras**: Adicionar/remover itens, visualizar conteúdo do carrinho e gerenciar quantidades
- **Sessões de Usuário**: Gerenciamento seguro de sessão com express-session
- **UI Responsiva**: Frontend estático em HTML/CSS com JavaScript para interações dinâmicas

## Stack Tecnológico

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Banco de Dados**: SQLite3
- **Gerenciamento de Sessão**: express-session
- **Segurança**: bcryptjs, validator.js

### Frontend
- HTML5
- CSS3
- JavaScript

## Estrutura do Projeto

```
express-2/
├── server.js                 # Ponto de entrada principal da aplicação
├── package.json             # Dependências do projeto e metadados
├── logTable.js              # Utilitários de logging
│
├── controllers/             # Camada de lógica de negócio
│   ├── authController.js    # Lógica de autenticação de usuário
│   ├── cartController.js    # Operações do carrinho de compras
│   ├── meController.js      # Informações de perfil/sessão do usuário
│   └── productsController.js # Lógica de recuperação de produtos
│
├── routes/                  # Definições de endpoints da API
│   ├── auth.js             # Endpoints de autenticação
│   ├── cart.js             # Endpoints de gerenciamento do carrinho
│   ├── me.js               # Endpoints de informações do usuário
│   └── products.js         # Endpoints de listagem de produtos
│
├── db/                      # Configuração do banco de dados
│   └── db.js               # Configuração do banco SQLite
│
├── middleware/              # Middleware customizado
│
└── public/                  # Arquivos do frontend
    ├── index.html          # Página inicial
    ├── login.html          # Página de login
    ├── signup.html         # Página de registro
    ├── cart.html           # Página do carrinho de compras
    ├── css/
    │   └── index.css       # Folha de estilos
    ├── images/             # Imagens dos produtos
    └── js/                 # JavaScript no lado do cliente
        ├── index.js
        ├── login.js
        ├── logout.js
        ├── signup.js
        ├── authUI.js
        ├── cart.js
        ├── cartService.js
        ├── menu.js
        ├── productService.js
        └── productUI.js
```

## Instalação

1. **Clone ou navegue até o diretório do projeto**
   ```bash
   cd express-2
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Configure variáveis de ambiente (opcional)**
   ```bash
   set SPIRAL_SESSION_SECRET=sua-chave-secreta
   ```
   Se não configurado, o padrão é 'jellyfish-baskingshark'

## Executando a Aplicação

Inicie o servidor:
```bash
npm start
```

A aplicação estará disponível em `http://localhost:8000`

## Endpoints da API

### Autenticação (`/api/auth`)
- `POST /register` - Registrar um novo usuário
- `POST /login` - Login do usuário
- `GET /logout` - Logout do usuário

### Produtos (`/api/products`)
- `GET /genres` - Obter todos os gêneros musicais disponíveis
- `GET /` - Obter todos os produtos/discos de vinil

### Carrinho de Compras (`/api/cart`)
- `POST /add` - Adicionar item ao carrinho
- `GET /` - Obter todos os itens do carrinho
- `GET /cart-count` - Obter número de itens no carrinho
- `DELETE /:itemId` - Remover item específico do carrinho
- `DELETE /all` - Limpar carrinho inteiro

### Informações do Usuário (`/api/auth/me`)
- Endpoints de informações de perfil e sessão do usuário

## Recursos de Segurança

- Hash de senha com bcryptjs
- Autenticação baseada em sessão com cookies httpOnly
- Validação de entrada usando validator.js
- Proteção CORS com política de cookie same-site

## Dependências

- `express`: Framework web
- `express-session`: Middleware de sessão
- `bcryptjs`: Hash de senha
- `sqlite3` & `sqlite`: Banco de dados
- `validator`: Validação de entrada

## Licença

ISC

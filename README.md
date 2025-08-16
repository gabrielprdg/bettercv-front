# BetterCV Frontend

Uma aplicação moderna e responsiva para construção de currículos, construída com React, TypeScript, Vite e Tailwind CSS.

## Funcionalidades

- 🎨 **UI/UX Moderna** - Design bonito e responsivo com Tailwind CSS
- ⚡ **Desenvolvimento Rápido** - Construído com Vite para desenvolvimento ultrarrápido
- 🔒 **Segurança de Tipos** - Suporte completo ao TypeScript para melhor experiência de desenvolvimento
- 📱 **Design Responsivo** - Funciona perfeitamente em desktop, tablet e mobile
- 🎯 **Otimizado para ATS** - Currículos projetados para passar pelos Sistemas de Rastreamento de Candidatos
- 🔧 **Personalização Fácil** - Modelos e estilos personalizáveis

## Stack Tecnológica

- **Framework Frontend**: React 18
- **Linguagem**: TypeScript
- **Ferramenta de Build**: Vite
- **Estilização**: Tailwind CSS
- **Roteamento**: React Router DOM
- **Linting**: ESLint com suporte ao TypeScript

## Começando

### Pré-requisitos

- Node.js (versão 16 ou superior)
- npm ou yarn como gerenciador de pacotes

### Instalação

1. Clone o repositório:
```bash
git clone <repository-url>
cd bettercv-front
```

2. Instale as dependências:
```bash
npm install
```

3. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

4. Abra seu navegador e navegue para `http://localhost:5173`

### Scripts Disponíveis

- `npm run dev` - Iniciar servidor de desenvolvimento
- `npm run build` - Build para produção
- `npm run preview` - Visualizar build de produção
- `npm run lint` - Executar ESLint

## Estrutura do Projeto

```
bettercv-front/
├── public/                 # Assets estáticos
├── src/
│   ├── pages/             # Componentes de página
│   │   ├── LandingPage.tsx
│   │   ├── LoginPage.tsx
│   │   └── RegisterPage.tsx
│   ├── components/        # Componentes reutilizáveis
│   ├── App.tsx           # Componente principal do app
│   ├── main.tsx          # Ponto de entrada do app
│   └── index.css         # Estilos globais
├── index.html            # Template HTML
├── package.json          # Dependências e scripts
├── tsconfig.json         # Configuração TypeScript
├── vite.config.ts        # Configuração Vite
├── tailwind.config.js    # Configuração Tailwind CSS
└── postcss.config.js     # Configuração PostCSS
```

## Páginas

### Página Inicial (`/`)
- Seção hero com texto persuasivo
- Destaque de funcionalidades
- Seções de call-to-action
- Rodapé profissional

### Página de Login (`/login`)
- Autenticação com email e senha
- Funcionalidade "lembrar de mim"
- Opções de login social (Google, Twitter)
- Link "esqueceu a senha"
- Link para registro

### Página de Registro (`/register`)
- Formulário completo de registro com validação
- Confirmação de senha
- Concordância com termos de serviço
- Opções de registro social
- Link para login

## Estilização

O projeto usa Tailwind CSS com componentes customizados definidos em `src/index.css`:

- `.btn-primary` - Estilização de botão primário
- `.btn-secondary` - Estilização de botão secundário
- `.input-field` - Estilização de campo de formulário

Cores customizadas são definidas em `tailwind.config.js` com uma paleta de cores primária.

## Desenvolvimento

### Adicionando Novas Páginas

1. Crie um novo componente em `src/pages/`
2. Adicione a rota em `src/App.tsx`
3. Importe e use React Router para navegação

### Adicionando Novos Componentes

1. Crie componentes reutilizáveis em `src/components/`
2. Use interfaces TypeScript para props
3. Siga os padrões de estilização existentes

### Validação de Formulários

O formulário de registro inclui validação abrangente:
- Validação de campos obrigatórios
- Validação de formato de email
- Requisitos de força da senha
- Confirmação de senha
- Limpeza de erros em tempo real

## Deploy

### Build para Produção

```bash
npm run build
```

Isso cria uma pasta `dist` com arquivos otimizados para produção.

### Visualizar Build de Produção

```bash
npm run preview
```

## Contribuindo

1. Faça um fork do repositório
2. Crie uma branch para sua feature
3. Faça suas alterações
4. Adicione testes se aplicável
5. Envie um pull request

## Licença

Este projeto está licenciado sob a Licença MIT.

## Suporte

Para suporte e dúvidas, por favor abra uma issue no repositório.

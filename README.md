# App Zeladoria Urbana

Aplicativo móvel para gestão de ocorrências urbanas, permitindo que cidadãos reportem problemas na cidade de forma simples e eficiente.

## 🛠️ Tecnologias

- **Frontend**: React Native com Expo
- **Backend**: Node.js com Express
- **Plataforma**: Android SDK
- **Desenvolvimento**: TypeScript, ESLint, Prettier

## 🚀 Configuração do Ambiente

Este projeto está configurado para funcionar com GitHub Codespaces usando Dev Containers.

### Pré-requisitos

- GitHub Codespaces ativado no repositório
- Docker (para desenvolvimento local)

### Como usar o Codespace

1. Acesse o repositório no GitHub
2. Clique em "Code" → "Codespaces" → "Create codespace on main"
3. O ambiente será configurado automaticamente com todas as dependências

### Estrutura do projeto

```
.devcontainer/
├── devcontainer.json    # Configuração do contêiner de desenvolvimento
└── post-create.sh       # Script de configuração inicial
```

## 📋 Funcionalidades (Product Backlog)

### ÉPICO 1: Gestão de Ocorrências
- ✅ Criar reportes com título, descrição, foto e localização
- ✅ Visualizar lista de ocorrências
- ✅ Ver detalhes completos de ocorrências
- ✅ Acompanhar status das ocorrências

### ÉPICO 2: Usuários e Autenticação
- ✅ Conta com e-mail e senha
- ✅ Login/logout
- ✅ Associação de reportes ao perfil

### ÉPICO 3: Engajamento e Notificações
- ✅ Sistema de apoio a reportes
- ✅ Comentários em ocorrências
- ✅ Notificações push

## 🔧 Comandos úteis

```bash
# Iniciar desenvolvimento React Native
expo start

# Instalar dependências
npm install

# Executar em Android
expo run:android
```

## 📱 Desenvolvimento

O ambiente está configurado com:
- Node.js 20
- Android SDK
- Java 17
- Expo CLI
- React Native CLI
- VSCode com extensões otimizadas

# Instruções para Enviar o Projeto para o GitHub

Como o Git não está instalado no sistema, siga estas instruções para enviar o projeto para o repositório:

## Repositório de Destino
https://github.com/lemosnuuk/container-recomenda.git

## Arquivos que devem ser enviados:

### 1. `.devcontainer/devcontainer.json`
- Configuração do contêiner de desenvolvimento
- Sem comentários, apenas código limpo

### 2. `.devcontainer/post-create.sh`
- Script de configuração automática
- Sem comentários, apenas comandos essenciais

### 3. `README.md`
- Documentação do projeto App Zeladoria Urbana

### 4. `.gitignore`
- Arquivos a serem ignorados pelo Git

## Como fazer o upload:

### Opção 1: Via Interface Web do GitHub (Mais fácil)
1. Acesse: https://github.com/lemosnuuk/container-recomenda
2. Clique em "Add file" > "Upload files"
3. Arraste os arquivos ou selecione:
   - `.devcontainer/devcontainer.json`
   - `.devcontainer/post-create.sh`
   - `README.md`
   - `.gitignore`
4. Adicione uma mensagem de commit: "Initial commit: App Zeladoria Urbana devcontainer setup"
5. Clique em "Commit changes"

### Opção 2: Instalar Git e usar comandos
1. Baixe e instale o Git: https://git-scm.com/download/win
2. Abra o Git Bash ou PowerShell
3. Execute os comandos:

```bash
git clone https://github.com/lemosnuuk/container-recomenda.git
cd container-recomenda
# Copie os arquivos do projeto atual para esta pasta
git add .
git commit -m "Initial commit: App Zeladoria Urbana devcontainer setup"
git push origin main
```

## Estrutura Final no Repositório:
```
container-recomenda/
├── .devcontainer/
│   ├── devcontainer.json
│   └── post-create.sh
├── README.md
├── .gitignore
└── INSTRUÇÕES_GIT.md (este arquivo)
```

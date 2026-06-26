# Capítulo 14

## Deploy automático em VPS com GitHub Actions e Docker

---

### Objetivo do capítulo

Integrar tudo que foi aprendido: criar um fluxo de CI/CD completo em que o GitHub Actions faz o deploy automático da aplicação em uma VPS usando Docker.

---

### 14.1 O fluxo completo

Este é o capítulo mais avançado da apostila. O fluxo é:

```
git push
    ↓
GitHub Actions
    ↓
SSH na VPS
    ↓
git pull
    ↓
docker compose up -d --build
    ↓
sistema atualizado
```

A cada push no repositório, a VPS recebe as alterações e a aplicação é reconstruída e atualizada automaticamente.

---

### 14.2 Conceito de CI/CD

**CI** (Continuous Integration — Integração Contínua):

- Desenvolvedores enviam código para o repositório várias vezes ao dia
- Cada envio é verificado automaticamente (testes, build)

**CD** (Continuous Deployment — Implantação Contínua):

- Após a verificação, o código é publicado automaticamente em produção

Neste capítulo, estamos implementando um fluxo de CD (Deploy Contínuo) para a VPS.

---

### 14.3 Pré-requisitos

Antes de criar o workflow, você precisa:

1. Uma VPS com Docker e Docker Compose instalados
2. O repositório do projeto com `Dockerfile` e `docker-compose.yml`
3. Uma chave SSH para o GitHub Actions acessar a VPS

---

### 14.4 Criando a chave SSH para deploy

#### Passo 1 — Gerar a chave SSH (no seu computador)

```bash
ssh-keygen -t ed25519 -C "github-actions-deploy" -f deploy-key
```

Isso gera dois arquivos:

- `deploy-key` — chave privada (vai para o GitHub Secrets)
- `deploy-key.pub` — chave pública (vai para a VPS)

#### Passo 2 — Adicionar a chave pública na VPS

```bash
ssh usuario@ip-da-vps
mkdir -p ~/.ssh
echo "chave-publica-aqui" >> ~/.ssh/authorized_keys
```

#### Passo 3 — Adicionar a chave privada no GitHub

1. No repositório, vá em **Settings → Secrets and variables → Actions**
2. Crie um secret chamado `SSH_PRIVATE_KEY` com o conteúdo do arquivo `deploy-key`

#### Passo 4 — Criar secret com o host da VPS

Crie também:

| Secret | Valor |
|--------|-------|
| `SSH_HOST` | IP da VPS |
| `SSH_USER` | Nome do usuário SSH na VPS |

---

### 14.5 Criando o workflow

Arquivo `.github/workflows/deploy-vps.yml`:

```yaml
name: Deploy na VPS com Docker

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Conectar na VPS e atualizar
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /home/${{ secrets.SSH_USER }}/churros-da-vila
            git pull origin main
            docker compose up -d --build
```

---

### 14.6 Explicando o workflow

```yaml
uses: appleboy/ssh-action@v1.0.3
```
Essa action permite executar comandos SSH em um servidor remoto.

```yaml
with:
  host: ${{ secrets.SSH_HOST }}
  username: ${{ secrets.SSH_USER }}
  key: ${{ secrets.SSH_PRIVATE_KEY }}
```
Credenciais de acesso à VPS, lidas das secrets do GitHub.

```yaml
script: |
  cd /home/ubuntu/churros-da-vila
  git pull origin main
  docker compose up -d --build
```
Comandos executados na VPS:

1. Entra na pasta do projeto
2. Baixa as alterações do Git
3. Reconstrói e reinicia os containers

---

### 14.7 Exemplo prático: Churros da Vila com CI/CD

A equipe configurou tudo e agora o fluxo é:

**Desenvolvimento:**

```bash
# Alguém da equipe altera o cardápio
git add cardapio.html
git commit -m "Atualiza preços do cardápio"
git push origin main
```

**Automação (GitHub Actions):**

1. Detecta o push na `main`
2. Conecta na VPS via SSH
3. Executa `git pull` para baixar as alterações
4. Executa `docker compose up -d --build` para atualizar

**Resultado:**

Em poucos minutos, o site em `https://churrosdavila.com.br` já está atualizado.

---

### 14.8 Acompanhando o deploy

1. Vá na aba **Actions** do repositório no GitHub
2. Veja o workflow sendo executado
3. Clique para ver os logs detalhados

Se algo der errado, os logs do GitHub Actions mostram onde foi o problema.

---

### 14.9 Segurança

| Cuidado | Por que é importante |
|---------|---------------------|
| Usar chave SSH dedicada para deploy | Se vazar, você revoga apenas essa chave |
| Nunca colocar a chave privada no repositório | Ela deve ficar apenas no GitHub Secrets |
| Restringir o usuário SSH na VPS | Criar um usuário só para deploy, sem sudo |
| Usar branch `main` como única fonte de deploy | Evita que branches de teste vão para produção |

---

### 14.10 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| CI/CD completo e automatizado | Configuração inicial complexa |
| Deploy em segundos/minutos | Dependência de chave SSH |
| Qualquer pessoa da equipe publica com `git push` | Risco de quebrar produção com código não testado |
| Rastreabilidade (tudo fica registrado no GitHub) | Manutenção do workflow |
| Padrão usado no mercado | Consumo de minutos do GitHub Actions |

---

### 14.11 Resumo do capítulo

- O fluxo completo: `git push` → GitHub Actions → SSH → `git pull` → `docker compose up -d --build`
- CI/CD significa Integração e Implantação Contínuas
- O GitHub Actions se conecta à VPS via SSH usando uma chave privada armazenada em Secrets
- Toda a equipe pode publicar com um simples `git push`
- É o modo mais avançado e profissional da apostila

---

### 14.12 Exercícios propostos

1. **Crie** uma chave SSH no seu computador e explique a diferença entre a chave pública e a privada.

2. **Simule** um fluxo de deploy: faça uma alteração em um projeto, commit e push, e acompanhe o workflow na aba Actions.

3. **Responda:** por que é importante ter um usuário SSH dedicado apenas para deploy?

4. **Desafio:** implemente todo o fluxo — VPS com Docker, Docker Compose, Nginx, domínio e GitHub Actions — para o projeto Churros da Vila (ou um projeto seu).

---

> ✅ **Capítulo concluído.** Fim da Parte II. Na Parte III, vamos explorar elementos complementares da publicação: banco de dados, domínio, DNS e presença pública.


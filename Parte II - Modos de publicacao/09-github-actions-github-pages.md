# Capítulo 9

## Publicação com GitHub Actions e GitHub Pages

---

### Objetivo do capítulo

Aprender a usar GitHub Actions para automatizar o deploy de um site no GitHub Pages, criando um fluxo de CI/CD básico.

---

### 9.1 O que é GitHub Actions?

GitHub Actions é um sistema de automação integrado ao GitHub. Ele permite executar tarefas automaticamente quando eventos ocorrem no repositório — como um `git push`.

**Conceitos principais:**

| Termo | Significado |
|-------|-------------|
| **Workflow** | Arquivo YAML que define o fluxo de automação |
| **Job** | Conjunto de passos executados em um mesmo ambiente |
| **Step** | Cada comando ou ação dentro de um job |
| **Runner** | Máquina que executa o workflow (GitHub fornece) |
| **Deploy** | Ação de publicar o site |

---

### 9.2 Como funciona

```
git push para main
    ↓
GitHub detecta o push
    ↓
GitHub Actions executa o workflow
    ↓
Faz o build (se necessário)
    ↓
Publica no GitHub Pages
```

---

### 9.3 Estrutura do workflow

Os workflows ficam na pasta `.github/workflows/` do repositório.

**Caminho:**

```
churros-da-vila/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
│   ├── index.html
│   └── ...
└── ...
```

---

### 9.4 Criando o workflow

#### Passo 1 — Criar a pasta de workflows

No repositório, crie a pasta `.github/workflows/`.

#### Passo 2 — Criar o arquivo `deploy.yml`

```yaml
name: Deploy para GitHub Pages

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

      - name: Configurar GitHub Pages
        uses: actions/configure-pages@v4

      - name: Upload dos arquivos
        uses: actions/upload-pages-artifact@v3
        with:
          path: "./public"

      - name: Deploy no GitHub Pages
        uses: actions/deploy-pages@v4
```

#### Passo 3 — Configurar permissões

No repositório, vá em **Settings → Actions → General** e marque:

- **Workflow permissions:** Read and write permissions
- **Allow GitHub Actions to create and approve pull requests**

#### Passo 4 — Fazer push

```bash
git add .
git commit -m "Adiciona workflow de deploy"
git push
```

---

### 9.5 Explicando o workflow

```yaml
name: Deploy para GitHub Pages
```
Nome do workflow — aparece na aba **Actions** do GitHub.

```yaml
on:
  push:
    branches:
      - main
```
Evento que dispara o workflow: quando houver push na branch `main`.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
```
Define um job chamado `deploy` que roda em um ambiente Ubuntu.

```yaml
steps:
  - name: Checkout do código
    uses: actions/checkout@v4
```
Primeiro passo: baixa o código do repositório para o runner.

```yaml
  - name: Configurar GitHub Pages
    uses: actions/configure-pages@v4
```
Segundo passo: prepara as configurações do GitHub Pages.

```yaml
  - name: Upload dos arquivos
    uses: actions/upload-pages-artifact@v3
    with:
      path: "./public"
```
Terceiro passo: empacota a pasta `public/` para publicação.

```yaml
  - name: Deploy no GitHub Pages
    uses: actions/deploy-pages@v4
```
Quarto passo: publica os arquivos no GitHub Pages.

---

### 9.6 Acompanhando a execução

1. Após o push, vá na aba **Actions** do repositório
2. Você verá o workflow sendo executado
3. Clique no workflow para ver os logs de cada passo
4. Se tudo der certo, o site será atualizado automaticamente

---

### 9.7 Exemplo prático: Churros da Vila com Actions

A equipe quer que toda vez que fizer push na `main`, o site seja atualizado automaticamente no GitHub Pages.

**Estrutura final do repositório:**

```
churros-da-vila/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
│   ├── index.html
│   ├── cardapio.html
│   ├── css/
│   ├── js/
│   └── img/
└── README.md
```

**Fluxo:**

1. Alguém da equipe altera o `cardapio.html`
2. Faz commit e push para `main`
3. GitHub Actions detecta o push
4. Executa o workflow
5. Site atualizado em minutos

---

### 9.8 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Automatiza o deploy | Requer conhecimento de YAML |
| Gratuito (até 2000 min/mês) | Só funciona com GitHub Pages |
| Integrado com o repositório | Complexidade maior que plataformas prontas |
| Possibilidade de adicionar testes | Erros no YAML quebram o deploy |
| Ideal para aprender CI/CD | Apenas sites estáticos |

---

### 9.9 Resumo do capítulo

- GitHub Actions automatiza tarefas no repositório
- Workflows são arquivos YAML na pasta `.github/workflows/`
- Podem ser usados para publicar no GitHub Pages automaticamente
- O deploy acontece a cada push na branch `main`
- É o primeiro contato com o conceito de CI/CD

---

### 9.10 Exercícios propostos

1. **Crie** a pasta `.github/workflows/` em um repositório e adicione um workflow de deploy para GitHub Pages.

2. **Explique** cada seção do arquivo YAML apresentado neste capítulo.

3. **Responda:** qual a diferença entre este capítulo e o capítulo 6 (GitHub Pages sem Actions)?

4. **Desafio:** modifique o workflow para executar apenas quando houver push na branch `main` **e** o arquivo `public/cardapio.html` for alterado.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos como fazer deploy automático via FTP/SFTP com GitHub Actions.


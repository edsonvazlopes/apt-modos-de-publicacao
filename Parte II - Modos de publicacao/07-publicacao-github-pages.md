# Capítulo 7

## Publicação com GitHub Pages

---

### Objetivo do capítulo

Aprender a publicar sites estáticos diretamente pelo GitHub, sem custo e sem necessidade de hospedagem externa.

---

### 7.1 O que é GitHub Pages?

GitHub Pages é um serviço gratuito do GitHub que publica sites estáticos diretamente de um repositório. O site fica disponível em um endereço como `https://usuario.github.io/repositorio/`.

**É gratuito** e não precisa de hospedagem, domínio próprio ou painel de controle.

---

### 7.2 Quando usar GitHub Pages

Indicado para:

- Sites HTML, CSS e JS puros (estáticos)
- Documentação de projetos
- Portfólio pessoal
- Site institucional simples
- Projetos acadêmicos

**Limitação importante:**

> ⚠️ **GitHub Pages não executa servidor.** O conteúdo é estático — não roda Node.js, Express, PHP, Python ou qualquer back-end. Para sistemas com servidor, é necessário outro modo de publicação.

---

### 7.3 Pré-requisitos

1. Uma conta no GitHub (crie em `https://github.com`)
2. Git instalado no computador
3. Um repositório com os arquivos do projeto
4. O projeto pronto e testado localmente

---

### 7.4 Passo a passo

#### Passo 1 — Criar um repositório no GitHub

Acesse `https://github.com/new` e crie um repositório com o nome do projeto.

#### Passo 2 — Enviar o projeto para o repositório

No terminal, dentro da pasta do projeto:

```bash
git init
git add .
git commit -m "Primeira versão do site"
git branch -M main
git remote add origin https://github.com/usuario/churros-da-vila.git
git push -u origin main
```

#### Passo 3 — Ativar o GitHub Pages

1. No repositório, vá em **Settings** (Configurações)
2. Role até a seção **Pages**
3. Em **Branch**, selecione `main`
4. Em **Folder**, selecione `/` (raiz) ou `/docs`
5. Clique em **Save**

#### Passo 4 — Aguardar a publicação

Após alguns segundos/minutos, o site estará disponível em:

```
https://usuario.github.io/churros-da-vila/
```

---

### 7.5 Publicando de uma pasta específica

Se seu projeto tiver os arquivos publicáveis em uma subpasta (ex: `public/` ou `docs/`), você pode configurar o GitHub Pages para usar essa pasta:

```
Settings → Pages → Branch: main → Folder: /docs
```

Ou crie uma branch `gh-pages` separada para os arquivos publicados.

---

### 7.6 Usando domínio personalizado

Você pode configurar um domínio próprio no GitHub Pages:

1. No repositório, vá em **Settings → Pages**
2. Em **Custom domain**, digite seu domínio (ex: `www.churrosdavila.com.br`)
3. No seu provedor de domínio, crie um registro CNAME apontando para `usuario.github.io`

---

### 7.7 Exemplo prático: Churros da Vila no GitHub Pages

A equipe quer publicar o site do Churros da Vila usando GitHub Pages.

**Estrutura do repositório:**

```
churros-da-vila/
├── index.html
├── cardapio.html
├── sobre.html
├── contato.html
├── privacidade.html
├── termos.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── favicon.ico
├── css/
├── js/
└── img/
```

Após ativar o GitHub Pages, o site estará em:

```
https://equipe-churros.github.io/churros-da-vila/
```

---

### 7.8 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Gratuito | Apenas sites estáticos |
| Fácil de configurar | Sem suporte a back-end |
| Integrado com Git | URL com subdomínio do GitHub |
| Aceita domínio personalizado | Limite de 1 GB de armazenamento |
| Ótimo para aprendizado | Sem banco de dados |

---

### 7.9 Resumo do capítulo

- GitHub Pages publica sites estáticos gratuitamente
- O site é servido diretamente do repositório
- Basta ativar nas configurações do repositório
- Não executa servidor — apenas HTML, CSS e JS
- Aceita domínio personalizado

---

### 7.10 Exercícios propostos

1. **Crie** um repositório no GitHub com um site HTML simples e ative o GitHub Pages. Compartilhe o link.

2. **Explique** por que o GitHub Pages não é adequado para um sistema com back-end.

3. **Pesquise** como configurar um domínio personalizado no GitHub Pages.

4. **Desafio:** publique o projeto Churros da Vila (ou um projeto seu) no GitHub Pages e verifique se todas as páginas funcionam.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos plataformas com deploy automático.


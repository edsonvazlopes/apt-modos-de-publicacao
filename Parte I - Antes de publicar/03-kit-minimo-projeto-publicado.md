# Capítulo 3

## Kit mínimo de um projeto publicado

---

### Objetivo do capítulo

Conhecer os elementos básicos que todo projeto publicado deve ter para ser mais completo, encontrável e confiável.

---

### 3.1 Por que um kit mínimo?

Quando um projeto vai para o ar, ele passa a ser acessado por usuários reais, navegadores, mecanismos de busca e, eventualmente, por responsáveis legais.

Um projeto publicado profissionalmente precisa conter alguns elementos básicos que:

- **Orientam o usuário** — páginas de erro, sobre, contato
- **Ajudam buscadores** — metadados, sitemap, robots.txt
- **Protegem o projeto** — política de privacidade, termos de uso
- **Transmitem credibilidade** — favicon, informações de autoria

> 📘 **Nota didática:** Este capítulo não ensina SEO avançado nem legislação digital. Ele apenas apresenta os elementos básicos que costumam acompanhar um site publicado profissionalmente.

---

### 3.2 Página inicial (index.html)

É a porta de entrada do site. Deve conter:

- Nome ou logotipo do projeto
- Uma breve descrição do que é o site
- Navegação para as demais páginas
- Informações de contato (mínimas)

**Exemplo (Churros da Vila):**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Churros da Vila | Churros artesanais</title>
  <meta name="description" content="Site oficial do Churros da Vila, com cardápio, informações e pedidos.">
  <link rel="icon" href="favicon.ico" type="image/x-icon">
  <link rel="stylesheet" href="css/estilo.css">
</head>
<body>
  <header>
    <img src="img/logo.png" alt="Churros da Vila">
    <nav>
      <a href="index.html">Início</a>
      <a href="cardapio.html">Cardápio</a>
      <a href="sobre.html">Sobre</a>
      <a href="contato.html">Contato</a>
    </nav>
  </header>

  <main>
    <h1>Bem-vindo ao Churros da Vila</h1>
    <p>Os melhores churros artesanais da região!</p>
  </main>

  <footer>
    <p>&copy; 2026 Churros da Vila. Todos os direitos reservados.</p>
  </footer>
</body>
</html>
```

---

### 3.3 Página sobre (sobre.html)

Apresenta o projeto e sua equipe. Deve conter:

- Quem somos
- Missão / propósito
- Breve histórico

**Exemplo:**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Churros da Vila | Sobre</title>
  <meta name="description" content="Conheça a história do Churros da Vila.">
</head>
<body>
  <header>
    <nav>
      <a href="index.html">Início</a>
      <a href="cardapio.html">Cardápio</a>
      <a href="sobre.html">Sobre</a>
      <a href="contato.html">Contato</a>
    </nav>
  </header>
  <main>
    <h1>Sobre o Churros da Vila</h1>
    <p>O Churros da Vila nasceu em 2024, fruto do trabalho de uma equipe de estudantes do curso técnico em TI. O projeto começou como um trabalho da UC4 e cresceu para se tornar um site real de pedidos.</p>
  </main>
</body>
</html>
```

---

### 3.4 Página de contato (contato.html)

Permite que usuários entrem em contato. Pode conter:

- Formulário de contato (nome, e-mail, mensagem)
- Endereço físico (se houver)
- Redes sociais

**Exemplo de formulário:**

```html
<h2>Entre em contato</h2>
<form action="/enviar-contato" method="POST">
  <label for="nome">Nome:</label>
  <input type="text" id="nome" name="nome" required>

  <label for="email">E-mail:</label>
  <input type="email" id="email" name="email" required>

  <label for="mensagem">Mensagem:</label>
  <textarea id="mensagem" name="mensagem" required></textarea>

  <button type="submit">Enviar</button>
</form>
```

---

### 3.5 Página 404 (404.html)

Quando um usuário tenta acessar uma página que não existe, o servidor deve exibir uma página 404 amigável.

**Exemplo:**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Página não encontrada — Churros da Vila</title>
</head>
<body>
  <main style="text-align: center; padding: 60px 20px;">
    <h1>404</h1>
    <p>Ops! Página não encontrada.</p>
    <p>O endereço que você digitou não existe ou foi removido.</p>
    <a href="index.html">Voltar para o início</a>
  </main>
</body>
</html>
```

> 💡 **Dica:** Uma boa página 404 ajuda o usuário a não desistir do site. Coloque links para páginas importantes.

---

### 3.6 robots.txt

Arquivo que orienta os robôs de busca (Google, Bing, etc.) sobre quais páginas podem ou não ser indexadas.

**Exemplo:**

```
User-agent: *
Allow: /

Sitemap: https://churrosdavila.com.br/sitemap.xml
```

> 💡 Use `Disallow: /caminho` para bloquear páginas que não devem aparecer nos buscadores (como páginas de admin).

---

### 3.7 sitemap.xml

Lista todas as páginas do site para ajudar os buscadores a encontrá-las.

**Exemplo:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://churrosdavila.com.br/</loc>
  </url>
  <url>
    <loc>https://churrosdavila.com.br/cardapio.html</loc>
  </url>
  <url>
    <loc>https://churrosdavila.com.br/sobre.html</loc>
  </url>
  <url>
    <loc>https://churrosdavila.com.br/contato.html</loc>
  </url>
</urlset>
```

---

### 3.8 Metadados básicos

Metadados são informações que não aparecem diretamente na página, mas são lidos por navegadores e buscadores.

**Exemplo no `<head>`:**

```html
<title>Churros da Vila | Cardápio e pedidos</title>
<meta name="description" content="Site oficial do Churros da Vila, com cardápio, informações e pedidos de churros.">
<meta name="author" content="Equipe Churros da Vila">
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

| Metadado | Função |
|----------|--------|
| `title` | Título que aparece na aba do navegador e nos resultados de busca |
| `description` | Descrição que aparece nos resultados de busca |
| `author` | Indica o autor/responsável pelo site |
| `charset` | Define a codificação de caracteres (UTF-8) |
| `viewport` | Garante que o site funcione bem em dispositivos móveis |

---

### 3.9 Favicon

É o pequeno ícone que aparece na aba do navegador, ao lado do título.

**Como adicionar:**

1. Crie uma imagem quadrada (geralmente 32×32 ou 16×16 pixels)
2. Salve como `favicon.ico` na raiz da pasta pública
3. Referencie no `<head>`:

```html
<link rel="icon" href="favicon.ico" type="image/x-icon">
```

> 💡 Existem geradores gratuitos de favicon online (como favicon.io).

---

### 3.10 Política de privacidade

Documento que informa aos usuários como os dados pessoais são coletados, armazenados e utilizados.

**Conteúdos mínimos:**

- Quais dados são coletados (nome, e-mail, etc.)
- Como os dados são utilizados
- Com quem os dados são compartilhados
- Como o usuário pode solicitar a exclusão dos dados
- Informações de contato do responsável

**Exemplo simplificado:**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Política de Privacidade — Churros da Vila</title>
</head>
<body>
  <main>
    <h1>Política de Privacidade</h1>
    <p>O Churros da Vila coleta apenas os dados fornecidos voluntariamente pelo usuário através do formulário de contato (nome e e-mail).</p>
    <p>Estes dados são utilizados exclusivamente para responder às solicitações do usuário e não são compartilhados com terceiros.</p>
    <p>Para solicitar a exclusão dos seus dados, entre em contato pelo e-mail: contato@churrosdavila.com.br</p>
    <p><em>Última atualização: junho de 2026.</em></p>
  </main>
</body>
</html>
```

---

### 3.11 Termos ou regras de uso

Documento que estabelece as regras para uso do site.

**Conteúdos mínimos:**

- Objetivo do site
- Direitos e deveres do usuário
- Direitos e deveres do mantenedor
- Limitação de responsabilidade
- Condições gerais

**Exemplo simplificado:**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Termos de Uso — Churros da Vila</title>
</head>
<body>
  <main>
    <h1>Termos de Uso</h1>
    <p>Ao utilizar este site, o usuário declara estar de acordo com os termos abaixo.</p>
    <h2>Uso do conteúdo</h2>
    <p>Todo o conteúdo deste site é protegido por direitos autorais. É permitida a reprodução para fins educacionais, desde que citada a fonte.</p>
    <h2>Responsabilidades</h2>
    <p>O Churros da Vila não se responsabiliza por danos decorrentes do uso inadequado das informações disponibilizadas no site.</p>
    <p><em>Última atualização: junho de 2026.</em></p>
  </main>
</body>
</html>
```

---

### 3.12 Informações de autoria ou responsabilidade

Todo site publicado deve conter informações claras sobre quem é o responsável.

**No rodapé do site:**

```html
<footer>
  <p>&copy; 2026 Churros da Vila. Desenvolvido por equipe de estudantes do Curso Técnico em TI.</p>
  <p><a href="privacidade.html">Política de Privacidade</a> | <a href="termos.html">Termos de Uso</a></p>
</footer>
```

---

### 3.13 Exemplo completo: estrutura final do Churros da Vila

Aplicando tudo que vimos no capítulo, a pasta `public` do Churros da Vila deve conter:

```
public/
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
│   └── estilo.css
├── js/
│   └── script.js
└── img/
    ├── logo.png
    └── banner.jpg
```

---

### 3.14 Resumo do capítulo

- Um projeto publicado precisa ir além do funcional — ele deve ser completo, encontrável e confiável
- Páginas obrigatórias: inicial, sobre, contato, 404, privacidade e termos
- `robots.txt` orienta buscadores
- `sitemap.xml` lista as páginas do site
- Metadados básicos melhoram a apresentação nos buscadores
- Favicon dá identidade visual na aba do navegador
- Política de privacidade e termos de uso transmitem seriedade e estão alinhados com boas práticas (e eventualmente com a lei)
- Informações de autoria ou responsabilidade devem estar visíveis

---

### 3.15 Exercícios propostos

1. **Crie** a página 404 para um projeto seu. Personalize com uma mensagem amigável e links úteis.

2. **Gere** um `sitemap.xml` para um site com 5 páginas.

3. **Escreva** uma política de privacidade simplificada para um projeto fictício.

4. **Pesquise** o que é a LGPD (Lei Geral de Proteção de Dados) e relacione com os elementos apresentados neste capítulo.

5. **Desafio:** implemente todas as páginas do kit mínimo para o projeto Churros da Vila. Crie uma página HTML para cada uma.

---

> ✅ **Capítulo concluído.** Fim da Parte I. Na Parte II, vamos conhecer os modos de publicação, começando pelo mais simples: publicação manual por upload.

# Capítulo 17

## Presença pública, SEO básico e páginas obrigatórias

---

### Objetivo do capítulo

Mostrar que um sistema publicado não deve ser apenas funcional — ele precisa ser compreensível para usuários, navegadores, buscadores e responsáveis pelo projeto.

---

### 17.1 Por que presença pública importa?

Um sistema publicado na internet será acessado por pessoas reais. Elas precisam entender:

- **O que é este site?**
- **Como navegar?**
- **O que fazer se algo der errado?**
- **Quem é o responsável?**

Além disso, mecanismos de busca (Google, Bing) precisam encontrar e entender o conteúdo. É aí que entra o **SEO básico**.

> 📘 **Nota didática:** SEO, privacidade e termos de uso são assuntos que precisam de estudo próprio. Nesta apostila, eles aparecem apenas como elementos básicos que devem ser lembrados quando um projeto vai para o ar.

---

### 17.2 SEO básico

**SEO** (Search Engine Optimization — Otimização para Mecanismos de Busca) é o conjunto de práticas que ajudam um site a aparecer nos resultados de busca.

#### Title

O título da página aparece na aba do navegador e nos resultados de busca. Deve ser descritivo.

```html
<title>Churros da Vila | Cardápio e pedidos online</title>
```

#### Meta description

A descrição aparece abaixo do título nos resultados de busca.

```html
<meta name="description" content="Site oficial do Churros da Vila, com cardápio, informações e pedidos de churros artesanais.">
```

#### Cabeçalhos (headings)

Use `h1`, `h2`, `h3` de forma hierárquica. O `h1` deve conter o tema principal da página.

```html
<h1>Cardápio do Churros da Vila</h1>
  <h2>Churros Doces</h2>
    <h3>Churros de Doce de Leite</h3>
    <h3>Churros de Chocolate</h3>
  <h2>Churros Salgados</h2>
```

#### Links com texto descritivo

Em vez de "clique aqui", use o próprio destino como texto do link.

```html
<!-- ❌ Evite -->
<a href="cardapio.html">Clique aqui</a> para ver o cardápio.

<!-- ✅ Prefira -->
<a href="cardapio.html">Veja nosso cardápio completo</a>.
```

#### Imagens com atributo alt

O `alt` descreve a imagem para acessibilidade e para mecanismos de busca.

```html
<img src="img/churros-doce-leite.jpg" alt="Churros recheado com doce de leite">
```

---

### 17.3 Favicon

O favicon é o pequeno ícone que aparece na aba do navegador. Ele dá identidade visual ao site.

```html
<link rel="icon" href="favicon.ico" type="image/x-icon">
```

> 💡 Use geradores gratuitos como favicon.io para criar um favicon a partir de uma imagem ou texto.

---

### 17.4 robots.txt

O `robots.txt` instrui os robôs de busca sobre quais páginas podem ou não ser indexadas.

**Exemplo básico:**

```
User-agent: *
Allow: /

Sitemap: https://churrosdavila.com.br/sitemap.xml
```

**Bloqueando páginas internas:**

```
User-agent: *
Disallow: /admin/
Disallow: /dashboard/
Disallow: /api/
```

---

### 17.5 sitemap.xml

O `sitemap.xml` lista todas as páginas do site para ajudar os buscadores a encontrá-las.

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

### 17.6 Página 404

Quando um usuário tenta acessar uma página que não existe, uma página 404 amigável ajuda a não perder o visitante.

**Elementos de uma boa página 404:**

- Mensagem clara explicando o erro
- Link para a página inicial
- Links para páginas importantes
- Tom amigável, não técnico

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
    <p>Ops! Parece que este churros derreteu.</p>
    <p>A página que você procurou não existe ou foi removida.</p>
    <nav>
      <a href="index.html">Voltar para o início</a>
      <a href="cardapio.html">Ver o cardápio</a>
      <a href="contato.html">Fale conosco</a>
    </nav>
  </main>
</body>
</html>
```

---

### 17.7 Página sobre

A página "Sobre" apresenta o projeto e seus responsáveis.

**O que colocar:**

- Quem somos / objetivo do projeto
- Breve histórico
- Tecnologias utilizadas
- Informações de contato

**Exemplo:**

```html
<main>
  <h1>Sobre o Churros da Vila</h1>
  <p>O Churros da Vila nasceu em 2024 como um projeto de estudantes do curso técnico em TI.</p>
  <p>O objetivo era criar um site funcional para uma loja real, aplicando conceitos de desenvolvimento web, banco de dados e publicação.</p>
  <h2>Tecnologias utilizadas</h2>
  <ul>
    <li>HTML5, CSS3, JavaScript</li>
    <li>Node.js com Express</li>
    <li>PostgreSQL</li>
    <li>Docker</li>
  </ul>
  <p><strong>Equipe:</strong> Alunos do 2º ano do Curso Técnico em TI — Senac 2026</p>
</main>
```

---

### 17.8 Página de contato

Permite que usuários entrem em contato com a equipe.

**Pode conter:**

- Formulário de contato (nome, e-mail, mensagem)
- Endereço e telefone (se houver)
- Redes sociais
- Mapa (se houver endereço físico)

---

### 17.9 Política de privacidade

Documento que informa como os dados dos usuários são tratados.

**Conteúdos mínimos:**

- Quais dados são coletados
- Como são utilizados
- Com quem são compartilhados
- Como o usuário pode solicitar exclusão
- Canal de contato do responsável

---

### 17.10 Termos de uso

Documento que estabelece as regras para uso do site.

**Conteúdos mínimos:**

- Objetivo do site
- Direitos e deveres do usuário
- Direitos e deveres do mantenedor
- Limitação de responsabilidade

---

### 17.11 Acessibilidade básica

Acessibilidade web significa tornar o site utilizável por **todas as pessoas**, incluindo aquelas com deficiências.

**Práticas básicas de acessibilidade:**

| Prática | Como fazer |
|---------|-----------|
| **Texto alternativo em imagens** | Use o atributo `alt` |
| **Contraste adequado** | Texto escuro sobre fundo claro (e vice-versa) |
| **Navegação por teclado** | Todos os elementos devem ser acessíveis com Tab |
| **Rótulos em formulários** | Use `label` associado a cada campo |
| **Títulos hierárquicos** | `h1` → `h2` → `h3` de forma estruturada |
| **Idioma definido** | `<html lang="pt-BR">` |

---

### 17.12 Exemplo prático: página inicial completa do Churros da Vila

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Churros da Vila | Churros artesanais</title>
  <meta name="description" content="Site oficial do Churros da Vila, com cardápio, informações e pedidos de churros artesanais.">
  <link rel="icon" href="favicon.ico" type="image/x-icon">
  <link rel="stylesheet" href="css/estilo.css">
</head>
<body>
  <header>
    <img src="img/logo.png" alt="Logotipo Churros da Vila">
    <nav>
      <a href="index.html">Início</a>
      <a href="cardapio.html">Cardápio</a>
      <a href="sobre.html">Sobre</a>
      <a href="contato.html">Contato</a>
    </nav>
  </header>

  <main>
    <h1>Bem-vindo ao Churros da Vila</h1>
    <p>Os melhores churros artesanais da região! Faça seu pedido e receba em casa.</p>
    <a href="cardapio.html" class="botao">Ver cardápio</a>
  </main>

  <footer>
    <p>&copy; 2026 Churros da Vila. Todos os direitos reservados.</p>
    <p>
      <a href="privacidade.html">Política de Privacidade</a> |
      <a href="termos.html">Termos de Uso</a>
    </p>
  </footer>
</body>
</html>
```

---

### 17.13 Vantagens de investir em presença pública

| Elemento | Benefício |
|----------|-----------|
| SEO básico | Mais visitantes vindos de buscadores |
| Página 404 | Menos usuários perdidos |
| Página sobre | Credibilidade e transparência |
| Política de privacidade | Conformidade legal e confiança |
| Acessibilidade | Inclusão e alcance maior |
| Favicon | Identidade visual na aba do navegador |

---

### 17.14 Resumo do capítulo

- SEO básico ajuda o site a ser encontrado em mecanismos de busca
- Title, meta description, cabeçalhos e alt de imagens são o mínimo de SEO
- `robots.txt` e `sitemap.xml` orientam os buscadores
- Página 404 amigável evita que o usuário desista do site
- Páginas sobre, contato, privacidade e termos são esperadas em sites profissionais
- Acessibilidade básica torna o site utilizável por mais pessoas

---

### 17.15 Exercícios propostos

1. **Audite** um site conhecido: veja o title, meta description, se tem favicon, se tem página 404.

2. **Crie** um `sitemap.xml` para o projeto Churros da Vila com 5 páginas.

3. **Escreva** uma política de privacidade simplificada para um projeto seu.

4. **Teste** a acessibilidade de um site usando a extensão Lighthouse do Chrome.

5. **Desafio:** implemente todas as páginas e elementos de presença pública para um projeto seu e publique em uma das plataformas da Parte II.

---

> ✅ **Capítulo concluído.** Fim da Parte III. Na Parte IV, vamos explorar o que vem depois que o sistema está no ar: atualizações, manutenção, backup e testes.


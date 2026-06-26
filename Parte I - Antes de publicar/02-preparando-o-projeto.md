# Capítulo 2

## Preparando o projeto para publicação

---

### Objetivo do capítulo

Aprender a organizar um projeto web antes de publicá-lo, garantindo que ele esteja pronto para ir ao ar.

---

### 2.1 Por que preparar o projeto?

Antes de escolher **onde** publicar, é preciso garantir que o projeto esteja **pronto** para ser publicado.

Um projeto desorganizado pode causar:

- Links quebrados
- Recursos que não carregam (imagens, CSS, JS)
- Exposição de senhas e chaves de API
- Arquivos desnecessários ocupando espaço
- Dificuldade para outros desenvolvedores entenderem o projeto

Preparar o projeto é um passo rápido que evita dores de cabeça depois.

---

### 2.2 Estrutura de pastas

Uma estrutura organizada facilita a publicação e a manutenção.

**Exemplo de estrutura recomendada:**

```
churros-da-vila/
├── public/
│   ├── index.html
│   ├── cardapio.html
│   ├── css/
│   │   └── estilo.css
│   ├── js/
│   │   └── script.js
│   └── img/
│       ├── logo.png
│       └── banner.jpg
├── server.js
├── package.json
└── README.md
```

**Regras básicas:**

- Separe arquivos por tipo (css, js, img)
- Mantenha arquivos públicos em uma pasta `public` ou `dist`
- Deixe o arquivo principal (`index.html` ou `server.js`) na raiz do projeto
- Evite pastas com nomes genéricos como `arquivos`, `teste`, `final`

---

### 2.3 Arquivos publicáveis vs. não publicáveis

Nem tudo que está na sua pasta de desenvolvimento precisa ir para o ar.

| Publicáveis | Não publicáveis |
|-------------|-----------------|
| HTML, CSS, JS | node_modules |
| Imagens otimizadas | Arquivos de rascunho |
| Fontes | Arquivos de design (.psd, .fig) |
| README.md | Arquivos de configuração local |
| sitemap.xml | .env (contém senhas) |
| robots.txt | Arquivos temporários |
| favicon | Pastas de versão (v1, v2, final-final) |

> ⚠️ **Atenção:** `node_modules` **nunca** deve ser enviado para produção. Ele contém centenas ou milhares de arquivos desnecessários e pode conter vulnerabilidades. Use `npm install` no servidor ou durante o build.

---

### 2.4 Build

Muitos projetos modernos precisam de uma etapa de **build** (construção) antes de serem publicados.

O build transforma o código de desenvolvimento em código otimizado para produção.

**Exemplos:**

| Tecnologia | Comando de build | Resultado |
|-----------|------------------|-----------|
| React (Vite) | `npm run build` | Gera pasta `dist/` |
| Next.js | `npm run build` | Gera pasta `.next/` |
| Vue (Vite) | `npm run build` | Gera pasta `dist/` |
| Estático simples | Nenhum | O próprio HTML já é o resultado |

> 💡 **Importante:** A pasta gerada pelo build (geralmente `dist/` ou `build/`) é o que deve ser publicado.

---

### 2.5 README

O `README.md` é a porta de entrada do seu projeto. Ele deve conter:

- Nome do projeto
- Descrição (para que serve?)
- Tecnologias utilizadas
- Como executar localmente
- Link para a versão publicada (se já estiver no ar)
- Autoria

**Exemplo:**

```markdown
# Churros da Vila

Site institucional da Churros da Vila, com cardápio e pedidos online.

## Tecnologias

- HTML5, CSS3, JavaScript
- Node.js com Express
- SQLite

## Como executar

```bash
npm install
npm start
```

Acesse em http://localhost:3000

## Publicação

Disponível em: https://churrosdavila.com.br

## Autoria

Equipe de desenvolvimento — Curso Técnico em TI
```
```

---

### 2.6 Variáveis de ambiente

Informações sensíveis **nunca** devem ficar no código-fonte.

**O que NÃO fazer:**

```javascript
// ❌ ERRADO — senha exposta no código
const conexao = mysql.createConnection({
  host: "localhost",
  user: "admin",
  password: "minha-senha-secreta-123"
});
```

**O que fazer:**

```javascript
// ✅ CORRETO — usando variável de ambiente
const conexao = mysql.createConnection({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD
});
```

As variáveis de ambiente são definidas em um arquivo `.env` (que **não** vai para o repositório) ou configuradas diretamente no servidor/plataforma de hospedagem.

**Exemplo de `.env`:**

```
DB_HOST=localhost
DB_USER=admin
DB_PASSWORD=minha-senha-secreta-123
```

**Exemplo de `.gitignore`:**

```
node_modules/
.env
dist/
```

---

### 2.7 Remoção de arquivos desnecessários

Antes de publicar, revise a pasta do projeto e remova:

- Arquivos de rascunho (`rascunho.txt`, `teste.html`)
- Múltiplas versões do mesmo arquivo (`index-final.html`, `index-final-2.html`)
- Pastas de bibliotecas que podem ser instaladas via npm
- Arquivos de configuração do editor (.vscode/, .idea/)
- Imagens não utilizadas
- Comentários de código grandes e desnecessários

---

### 2.8 Teste local

Antes de publicar, faça um teste local completo:

1. Abra o projeto no navegador
2. Verifique se todas as páginas carregam
3. Teste todos os links e botões
4. Verifique o console do navegador (F12) — não devem aparecer erros
5. Teste em mais de um navegador (Chrome, Edge, Firefox)
6. Teste em mobile (use o modo responsivo do navegador)
7. Verifique se imagens e fontes carregam
8. Teste formulários e ações do usuário

---

### 2.9 Exemplo prático: preparando o Churros da Vila

Vamos supor que a equipe do Churros da Vila desenvolveu o site e agora precisa prepará-lo para publicação.

**Passo 1 — Organizar a estrutura**

```
churros-da-vila/
├── public/
│   ├── index.html
│   ├── cardapio.html
│   ├── css/estilo.css
│   ├── js/script.js
│   └── img/
├── server.js
├── package.json
├── .env
├── .gitignore
└── README.md
```

**Passo 2 — Verificar o `.gitignore`**

```
node_modules/
.env
```

**Passo 3 — Testar localmente**

```bash
npm install
npm start
# Acessar http://localhost:3000
```

**Passo 4 — Verificar console**

Nenhum erro no console do navegador.

**Passo 5 — Projeto pronto para publicação**

---

### 2.10 Resumo do capítulo

- Um projeto bem organizado é mais fácil de publicar e manter
- Separe arquivos publicáveis de não publicáveis
- Utilize build quando necessário
- Escreva um README claro
- Nunca coloque senhas e chaves no código — use variáveis de ambiente
- Remova arquivos desnecessários antes de publicar
- Teste localmente antes de ir para produção

---

### 2.11 Exercícios propostos

1. **Organize** a estrutura de pastas de um projeto seu seguindo o modelo apresentado.

2. **Crie** um arquivo `.gitignore` para um projeto Node.js que utiliza React.

3. **Explique** por que `node_modules` não deve ser enviado para produção.

4. **Pesquise** sobre variáveis de ambiente em outra linguagem (Python, PHP, etc.) e compare com o exemplo em JavaScript.

5. **Pratique:** pegue um projeto antigo seu, remova arquivos desnecessários, organize as pastas e crie um README.

---

> ✅ **Capítulo concluído.** No próximo capítulo, vamos conhecer o kit mínimo que todo projeto publicado deve ter.

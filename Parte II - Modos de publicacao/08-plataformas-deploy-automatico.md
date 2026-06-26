# Capítulo 8

## Publicação em plataformas com deploy automático

---

### Objetivo do capítulo

Conhecer plataformas modernas que se conectam ao GitHub e publicam automaticamente a cada novo push, sem necessidade de configurar servidor ou fazer upload manual.

---

### 8.1 O que são plataformas com deploy automático?

São serviços que se conectam ao seu repositório GitHub e, **automaticamente**, detectam mudanças, executam o build (se necessário) e publicam o site ou aplicação.

**Fluxo básico:**

```
git push
    ↓
plataforma detecta mudança
    ↓
executa build (se houver)
    ↓
publica automaticamente
    ↓
site atualizado
```

---

### 8.2 Principais plataformas

| Plataforma | Tipos de projeto | Gratuito? |
|-----------|-----------------|-----------|
| **Cloudflare Pages** | Estático, front-end (React, Vue, etc.) | Sim |
| **Netlify** | Estático, front-end, funções serverless | Sim |
| **Vercel** | Front-end, Next.js, funções serverless | Sim |
| **Render** | Estático, back-end, APIs | Sim (com limites) |
| **Railway** | Back-end, APIs, bancos de dados | Sim (com limites) |
| **Fly.io** | Back-end, containers | Sim (com limites) |

---

### 8.3 O que elas têm em comum

Todas essas plataformas compartilham algumas características:

- **Conexão com GitHub** — vinculam-se ao repositório
- **Deploy automático** — publicam a cada `git push`
- **Build integrado** — executam `npm run build` se necessário
- **URL temporária** — geram um link para testar antes de publicar
- **Domínio personalizado** — permitem usar seu próprio domínio
- **HTTPS automático** — fornecem certificado SSL grátis

---

### 8.4 Passo a passo (Cloudflare Pages)

#### Passo 1 — Fazer login no Cloudflare

Acesse `https://dash.cloudflare.com` e crie uma conta gratuita.

#### Passo 2 — Conectar ao GitHub

Vá em **Workers & Pages → Pages → Connect to Git**. Autorize o acesso ao seu repositório.

#### Passo 3 — Selecionar o repositório

Escolha o repositório do seu projeto (ex: `churros-da-vila`).

#### Passo 4 — Configurar o build (se necessário)

| Campo | Exemplo |
|-------|---------|
| **Framework** | None (estático) ou Vite/React |
| **Build command** | `npm run build` |
| **Build output** | `dist/` ou `public/` |

Para site estático sem build, deixe em branco.

#### Passo 5 — Publicar

Clique em **Save and Deploy**. Em poucos minutos, o site estará no ar.

---

### 8.5 Exemplo prático: Churros da Vila na Netlify

A equipe quer publicar o Churros da Vila na Netlify.

**No Netlify:**

1. Criar conta em `https://netlify.com`
2. Clicar em **Add new site → Import an existing project**
3. Conectar com GitHub e selecionar `churros-da-vila`
4. Manter configurações padrão (site estático, sem build)
5. Clicar em **Deploy**

**Resultado:** O site fica disponível em `https://churros-da-vila.netlify.app`

**Atualização futura:** Quando a equipe fizer `git push` com alterações, a Netlify detecta e publica automaticamente.

---

### 8.6 Quando cada plataforma é mais adequada

| Cenário | Plataforma recomendada |
|---------|----------------------|
| Site estático simples | Qualquer uma (Cloudflare, Netlify, Vercel) |
| Site com React/Vue | Vercel ou Netlify |
| Site com Next.js | Vercel (é feita pela equipe do Next.js) |
| Sistema com back-end Node.js | Render ou Railway |
| API ou microserviço | Render, Railway ou Fly.io |

---

### 8.7 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Deploy automático no git push | Dependência de serviço externo |
| Não precisa gerenciar servidor | Limites no plano gratuito |
| HTTPS automático | Pode ser mais lento que VPS |
| Ideal para aprendizado e MVPs | Menos controle sobre o ambiente |
| Várias opções gratuitas | Dados fora do seu servidor |

---

### 8.8 Resumo do capítulo

- Plataformas como Cloudflare Pages, Netlify, Vercel, Render e Railway fazem deploy automático
- Basta conectar o repositório GitHub e o deploy acontece a cada push
- A maioria oferece plano gratuito com HTTPS automático
- São ideais para MVPs, projetos acadêmicos e sites pequenos/médios
- Cada plataforma tem pontos fortes para tipos diferentes de projeto

---

### 8.9 Exercícios propostos

1. **Crie** contas gratuitas em duas plataformas diferentes (ex: Cloudflare Pages e Netlify).

2. **Publique** um site estático em uma dessas plataformas. Anote o passo a passo.

3. **Compare** duas plataformas (ex: Netlify vs. Vercel). Quais diferenças você encontrou?

4. **Responda:** em que situação uma plataforma com deploy automático é melhor que GitHub Pages?

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos como criar automação própria com GitHub Actions.


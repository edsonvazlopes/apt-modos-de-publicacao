# Capítulo 4

## Mapa do mercado em 2026: onde publicar sites, apps e sistemas web

---

### Objetivo do capítulo

Apresentar uma visão geral das principais categorias de serviços usados para publicar sites, apps e sistemas web em 2026, ajudando o estudante a entender o cenário antes de escolher um caminho.

---

### 4.1 Por que conhecer o mercado de hospedagem e publicação?

Cada projeto tem necessidades diferentes. Um site estático simples (como a primeira versão do Churros da Vila, apenas HTML e CSS) pode ser publicado de graça em plataformas como GitHub Pages. Já um sistema com back-end e banco de dados (como a versão com pedidos do Churros da Vila) exige um servidor mais robusto.

Conhecer o mercado ajuda a:

- Escolher a opção mais adequada para cada projeto
- Evitar gastar dinheiro com serviços que poderiam ser gratuitos
- Evitar escolher um serviço gratuito que não atende às necessidades
- Planejar a evolução do projeto conforme ele cresce

Este capítulo funciona como um **mapa**: ele mostra o terreno, as categorias de serviços e os nomes mais conhecidos em 2026. Os capítulos seguintes aprofundam cada modo de publicação.

---

### 4.2 Cuidado: gratuito não significa ilimitado

Muitos serviços oferecem planos gratuitos. Mas "gratuito" pode significar coisas diferentes:

| Situação | Explicação |
|----------|------------|
| Gratuito permanente com limites | O serviço tem um nível gratuito que nunca expira, mas com recursos limitados |
| Crédito temporário | O serviço oferece crédito para usar por um período (ex: 30 dias, 90 dias, 12 meses) |
| Plano hobby | Plano gratuito para projetos pessoais, sem garantia de disponibilidade |
| Uso gratuito até certo limite | Funciona de graça enquanto o projeto estiver dentro de limites de uso |
| Serviço que pausa por inatividade | O serviço "dorme" se ninguém acessar por um tempo; ao receber requisição, ele acorda (pode demorar alguns segundos) |
| Serviço que exige cartão para verificação | Pede dados de cartão mesmo no plano gratuito apenas para confirmar identidade |
| Serviço que pode cobrar se ultrapassar limites | Se o projeto crescer além do plano gratuito, a cobrança pode começar automaticamente |
| Serviço que muda regras com o tempo | O que é gratuito hoje pode deixar de ser no futuro |

> ⚠️ **Importante:** Sempre leia os termos do serviço antes de usar. Nunca compartilhe dados de cartão sem entender as regras. O professor não deve obrigar alunos a usar cartão pessoal.

---

### 4.3 Hospedagem compartilhada

**O que é:** Serviço tradicional onde vários sites dividem o mesmo servidor. Cada site tem uma pasta dentro do servidor, com recursos limitados.

**Serviços populares em 2026:**

- [Hostinger](https://www.hostinger.com.br)
- [HostGator](https://www.hostgator.com.br)
- [Locaweb](https://www.locaweb.com.br)
- [GoDaddy](https://www.godaddy.com/pt-br)
- [KingHost](https://www.kinghost.com.br)
- [Umbler](https://www.umbler.com/br)

**Melhor para:**
- Sites simples (HTML, CSS, JS)
- WordPress
- Páginas institucionais
- Portfólios
- Hospedagem com painel de controle (cPanel, DirectAdmin)
- Publicação via FTP/SFTP

**Limitações:**
- Geralmente é paga (pode ter preço promocional inicial; renovação pode ser mais cara)
- Pode não servir bem para aplicações Node.js/Express
- Geralmente não oferece controle total do servidor
- Pode não aceitar Docker
- Recursos compartilhados: se outro site no mesmo servidor consumir muito, o seu pode ficar lento

---

### 4.4 Publicação de sites estáticos

**O que é:** Serviço que publica arquivos estáticos (HTML, CSS, JS) sem processamento no servidor.

**Serviços populares em 2026:**

- [GitHub Pages](https://pages.github.com)
- [Cloudflare Pages](https://pages.cloudflare.com)
- [Netlify](https://www.netlify.com)

**Melhor para:**
- Sites HTML, CSS e JS puros
- Documentação de projetos
- Portfólios pessoais
- Landing pages
- Sites sem back-end

**Limitações:**
- Não executa servidor (Express, PHP, Python)
- GitHub Pages: apenas sites estáticos, sem build automático sem Actions
- Planos gratuitos têm limites de largura de banda e armazenamento

---

### 4.5 Plataformas de front-end com deploy automático

**O que é:** Serviços que se conectam ao repositório Git e publicam automaticamente após cada push. Aceitam frameworks modernos como React, Vue e Next.js.

**Serviços populares em 2026:**

- [Vercel](https://vercel.com)
- [Cloudflare Pages](https://pages.cloudflare.com)
- [Netlify](https://www.netlify.com)

**Fluxo típico:**

```
git push
  ↓
plataforma detecta alteração
  ↓
executa build (ex: npm run build)
  ↓
publica automaticamente
```

**Termos importantes:**
- **Build command:** comando que gera os arquivos finais (ex: `npm run build`)
- **Output folder:** pasta onde o build gera os arquivos (ex: `dist`, `build`)
- **Deploy:** ato de publicar a versão mais recente
- **Preview:** versão temporária para testar antes de publicar
- **Domínio temporário:** URL gerada pela plataforma (ex: `projeto.vercel.app`)

**Exemplo de configuração:**

```
Build command: npm run build
Output folder: dist
```

**Limitações:**
- Plano gratuito pode ter limites de build por mês
- Domínio personalizado pode exigir plano pago em alguns casos
- Funcionalidades serverless podem ter limite de execução

---

### 4.6 Plataformas para back-end simples e APIs

**O que é:** Serviços que hospedam aplicações com servidor (back-end), como APIs em Node.js, Python ou outras linguagens.

**Serviços populares em 2026:**

- [Render](https://render.com)
- [Railway](https://railway.app)
- [Fly.io](https://fly.io)
- [Koyeb](https://www.koyeb.com)
- [Heroku](https://www.heroku.com)

**Melhor para:**
- Aplicações Express
- APIs simples
- Protótipos e MVPs
- Back-end pequeno sem configurar VPS manualmente

**Limitações:**
- Plano gratuito pode ter limite de tempo de execução
- A aplicação pode "dormir" por inatividade (precisa de alguns segundos para "acordar")
- Pode exigir cartão de crédito para verificação
- Pode funcionar com créditos temporários
- Pode haver cobrança se ultrapassar os limites do plano

---

### 4.7 Banco de dados como serviço

**O que é:** Serviço que gerencia o banco de dados para você, sem precisar instalar ou configurar manualmente.

**Serviços populares em 2026:**

- [Supabase](https://supabase.com)
- [Neon](https://neon.tech)
- [Firebase](https://firebase.google.com)
- [MongoDB Atlas](https://www.mongodb.com/atlas)
- [Turso](https://turso.tech)
- [PlanetScale](https://planetscale.com)
- [Railway Database](https://railway.app)
- [Render Postgres](https://render.com)

**Quando o Churros da Vila precisa:**
Quando o Churros da Vila passa a salvar pedidos, precisa de banco de dados. Em vez de instalar PostgreSQL manualmente, a equipe pode usar um banco como serviço.

**Conceitos importantes:**
- **Banco gerenciado:** o provedor cuida da manutenção, backup e atualizações
- **String de conexão:** endereço que a aplicação usa para se conectar ao banco
- **Variável de ambiente:** lugar seguro para guardar a string de conexão
- **Backup:** cópia dos dados para recuperação em caso de problemas

**Limitações:**
- Plano gratuito geralmente tem limite de armazenamento
- Pode pausar por inatividade em planos gratuitos
- Pode perder dados se o plano gratuito for excedido
- Alguns serviços exigem cartão de crédito

---

### 4.8 VPS e servidores virtuais

**O que é:** VPS (Virtual Private Server) é uma máquina virtual na nuvem. Você tem acesso root e controle total sobre o sistema.

**Serviços populares em 2026:**

- [Oracle Cloud Infrastructure](https://www.oracle.com/cloud/) — possui modalidade Always Free
- [AWS EC2](https://aws.amazon.com/ec2/) — pode ter free tier com limites
- [Google Cloud Compute Engine](https://cloud.google.com/compute) — pode ter créditos
- [Azure Virtual Machines](https://azure.microsoft.com/products/virtual-machines/) — pode ter free tier
- [DigitalOcean](https://www.digitalocean.com) — popular, geralmente pago
- [Linode (Akamai)](https://www.linode.com)
- [Hetzner](https://www.hetzner.com)
- [Vultr](https://www.vultr.com)

**Melhor para:**
- Projetos que exigem controle total do servidor
- Sistemas com back-end e banco de dados
- Aprendizado de Linux, SSH, Nginx e Docker
- Publicação de aplicações reais

**Limitações:**
- Exige conhecimento de Linux e administração de servidores
- Responsabilidade pela segurança, atualizações e backup
- Serviços pagos (alguns têm free tier com limites)
- Pode exigir cartão de crédito para verificação
- Recursos gratuitos podem variar por região e data

> 📘 **Nota didática:** A Oracle Cloud será usada como referência nos capítulos de VPS por sua modalidade Always Free, útil para aulas. Consulte o site oficial para verificar a disponibilidade atual.

---

### 4.9 Containers e publicação com Docker

**O que é:** Docker empacota a aplicação e suas dependências em um container, garantindo que ela funcione da mesma forma em qualquer ambiente.

**Docker normalmente aparece junto com:**
- VPS (para rodar containers)
- Serviços em nuvem
- Deploy automatizado (GitHub Actions)
- Ambientes mais próximos de produção

**Conceitos relacionados:**
- **Dockerfile:** receita para construir a imagem
- **docker-compose.yml:** define múltiplos containers
- **Imagem:** modelo para criar containers
- **Container:** ambiente isolado onde a aplicação roda
- **Porta:** mapeamento entre a máquina e o container
- **Volume:** local para dados persistentes
- **Logs:** registro de eventos do container

**Limitações:**
- Exige aprendizado de Docker e seus comandos
- Imagens ocupam espaço em disco
- Debug em containers pode ser mais complexo

---

### 4.10 Quadro comparativo dos serviços

| Categoria | Serviços populares | Melhor para | Gratuito? | Cuidados |
|-----------|-------------------|-------------|-----------|----------|
| Hospedagem compartilhada | Hostinger, HostGator, Locaweb, GoDaddy, KingHost, Umbler | Sites simples, WordPress, portfólios | Geralmente pago | Renovação pode ser mais cara que promoção inicial |
| Site estático | GitHub Pages, Cloudflare Pages, Netlify | HTML/CSS/JS, documentação, landing pages | Sim, com limites | Apenas estático; sem back-end |
| Front-end moderno | Vercel, Cloudflare Pages, Netlify | React, Vue, Next.js, deploy automático | Sim, com limites | Limites de build e largura de banda |
| Back-end simples | Render, Railway, Fly.io, Koyeb, Heroku | Express, APIs, protótipos, MVPs | Sim, com limites | App pode "dormir"; pode exigir cartão |
| Banco como serviço | Supabase, Neon, Firebase, MongoDB Atlas, Turso, PlanetScale, Railway DB, Render Postgres | Banco gerenciado sem instalação manual | Sim, com limites | Limite de armazenamento; pode pausar por inatividade |
| VPS | Oracle Cloud, AWS EC2, Google Cloud, Azure, DigitalOcean, Linode, Hetzner, Vultr | Controle total, back-end, Docker | Alguns têm free tier | Exige conhecimento Linux; responsabilidade total |
| Docker em VPS | Mesmas VPSs + Docker instalado | Aplicações conteinerizadas, CI/CD | Depende da VPS | Exige Docker; imagens ocupam espaço |

---

### 4.11 Como escolher a melhor opção para o projeto?

Use este guia de decisão rápida:

```
Se o projeto é só HTML/CSS/JS:
  → use GitHub Pages, Cloudflare Pages ou Netlify

Se é front-end moderno (React, Vue, Next.js):
  → use Vercel, Cloudflare Pages ou Netlify

Se é um servidor Express simples:
  → use Render, Railway, Fly.io, Koyeb ou uma VPS

Se precisa aprender a administrar um servidor:
  → use uma VPS

Se precisa aprender Docker:
  → use uma VPS com Docker

Se precisa de banco PostgreSQL sem instalar manualmente:
  → use Supabase ou Neon

Se precisa de custo zero para aula:
  → priorize GitHub Pages, Cloudflare Pages, Netlify,
    Vercel (Hobby), Supabase (Free), Neon (Free)
    e Oracle Cloud (Always Free)
```

> ⚠️ **Importante:** As condições de cada plano podem mudar. Consulte o site oficial do serviço antes de usar.

---

### 4.12 Resumo do capítulo

- Existem várias categorias de serviços para publicar aplicações web
- "Gratuito" pode ter significados diferentes — sempre leia os termos
- Hospedagem compartilhada é tradicional, mas limitada
- Sites estáticos podem ser publicados de graça em GitHub Pages, Cloudflare Pages e Netlify
- Plataformas como Vercel, Netlify e Render oferecem deploy automático
- Bancos como serviço (Supabase, Neon) facilitam o uso de banco sem instalação
- VPS dá controle total, mas exige mais conhecimento
- Docker empacota a aplicação para rodar em qualquer ambiente
- A escolha depende do tipo de projeto, do orçamento e do objetivo de aprendizado

---

### 4.13 Exercícios propostos

1. **Pesquise** o plano gratuito de duas plataformas citadas neste capítulo e anote os limites de cada uma.

2. **Classifique** o projeto Churros da Vila em cada uma de suas versões: (a) site estático, (b) com Express, (c) com banco de dados. Qual serviço seria mais adequado para cada versão?

3. **Responda:** por que "gratuito" nem sempre significa que o serviço pode ser usado sem preocupações?

4. **Compare** hospedagem compartilhada e VPS. Quais as principais diferenças de controle, custo e responsabilidade?

5. **Desafio:** crie uma tabela com 3 serviços que você poderia usar para publicar um projeto hipotético seu, justificando a escolha de cada um.

---

> ✅ **Capítulo concluído.** Na Parte II, vamos explorar cada modo de publicação em detalhes, começando pelo mais simples: publicação manual por upload.

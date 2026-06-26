# APOSTILA INTRODUTÓRIA — MODOS DE PUBLICAÇÃO

**Material didático para estudantes de primeira fase do curso técnico em TI**
**Professor Edson Vaz Lopes — 2026**

---

> ⚠️ **Este documento registra a estrutura e o status atual da apostila.**

---

## Status geral

| Item | Status |
|------|--------|
| Partes previstas | 5 |
| Capítulos previstos | 22 |
| Capítulos desenvolvidos | 22 ✅ |
| Última atualização | 26/06/2026 |

---

## Estrutura de arquivos (como foi organizada)

```
apostila-Modos_de_publicacao/
│
├── estrutura_apostila_publicacao.md           ← este documento
│
├── Parte I - Antes de publicar/
│   ├── 00-capa-e-elementos-preliminares.md
│   ├── 01-o-que-e-publicar.md
│   ├── 02-preparando-o-projeto.md
│   ├── 03-kit-minimo-projeto-publicado.md
│   └── 04-mapa-do-mercado-2026.md              ← NOVO
│
├── Parte II - Modos de publicacao/
│   ├── 05-publicacao-manual-upload.md
│   ├── 06-publicacao-ftp-sftp.md
│   ├── 07-publicacao-github-pages.md
│   ├── 08-plataformas-deploy-automatico.md
│   ├── 09-github-actions-github-pages.md
│   ├── 10-github-actions-ftp-sftp.md
│   ├── 11-publicacao-vps-sem-docker.md
│   ├── 12-publicacao-vps-com-docker.md
│   ├── 13-vps-docker-compose-nginx-dominio.md
│   └── 14-deploy-automatico-vps-github-actions-docker.md
│
├── Parte III - Elementos complementares/
│   ├── 15-banco-de-dados-em-producao.md
│   ├── 16-dominio-dns-https.md
│   └── 17-presenca-publica-seo-paginas-obrigatorias.md
│
├── Parte IV - Depois que o sistema esta no ar/
│   ├── 18-atualizacao-versao-rollback.md
│   ├── 19-pos-producao-manutencao-continuidade.md
│   ├── 20-backup-restauracao.md
│   └── 21-testes-pos-publicacao.md
│
└── Parte V - Entrega e evidencias/
    └── 22-relatorio-tecnico-publicacao.md
```





---

## PARTE I — Antes de publicar (5 arquivos)

### `00-capa-e-elementos-preliminares.md`
- Capa, licença, sumário completo (5 partes, 22 capítulos)
- Checklist de ações antes de publicar

### `01-o-que-e-publicar.md`
- Capítulo 1: ambiente local vs produção, conceitos, escada de dificuldade

### `02-preparando-o-projeto.md`
- Capítulo 2: estrutura de pastas, build, README, variáveis de ambiente

### `03-kit-minimo-projeto-publicado.md`
- Capítulo 3: páginas obrigatórias, robots.txt, sitemap, metadados, favicon

### `04-mapa-do-mercado-2026.md` ← **NOVO**
- Capítulo 4: mapa do mercado em 2026
- Categorias de serviços (hospedagem compartilhada, site estático, front-end, back-end, banco, VPS, Docker)
- Serviços reais do mercado com links oficiais
- Quadro comparativo e guia de decisão rápida
- Alertas sobre planos gratuitos e custos

---

## PARTE II — Modos de publicação (10 arquivos)

### `05-publicacao-manual-upload.md`
- Capítulo 5: upload pelo painel, cPanel, File Manager, serviços de hospedagem

### `06-publicacao-ftp-sftp.md`
- Capítulo 6: FTP/SFTP, FileZilla, WinSCP, opções de mercado

### `07-publicacao-github-pages.md`
- Capítulo 7: GitHub Pages, domínio personalizado, limitação estática

### `08-plataformas-deploy-automatico.md`
- Capítulo 8: Cloudflare Pages, Netlify, Vercel, deploy automático

### `09-github-actions-github-pages.md`
- Capítulo 9: GitHub Actions + Pages, workflow YAML, mercado

### `10-github-actions-ftp-sftp.md`
- Capítulo 10: Actions via FTP/SFTP, secrets, segurança

### `11-publicacao-vps-sem-docker.md`
- Capítulo 11: VPS, Oracle Cloud (Always Free), SSH, Node.js, PM2, Nginx
- Passo a passo conceitual Oracle Cloud incluso

### `12-publicacao-vps-com-docker.md`
- Capítulo 12: Docker, analogias, Dockerfile, comandos

### `13-vps-docker-compose-nginx-dominio.md`
- Capítulo 13: Docker Compose, Nginx, Let's Encrypt, DNS

### `14-deploy-automatico-vps-github-actions-docker.md`
- Capítulo 14: CI/CD completo, GitHub Actions + VPS + Docker
- Passo a passo: Dockerfile, build, run
- `.dockerignore`
- Exercícios

### `12-vps-docker-compose-nginx-dominio.md`
- docker-compose.yml com app + nginx
- Configuração de Nginx como proxy reverso
- HTTPS com Let's Encrypt / Certbot
- Registros DNS (A, CNAME)
- Arquitetura: usuário → domínio → Nginx → container → app
- Exercícios

### `13-deploy-automatico-vps-github-actions-docker.md`
- Fluxo CI/CD completo
- Chave SSH para deploy
- Workflow com `appleboy/ssh-action`
- Conceito de CI/CD
- Segurança e boas práticas
- Exercícios

---

## PARTE III — Elementos complementares (3 arquivos)

### `15-banco-de-dados-em-producao.md`
- Capítulo 15: SQLite, PostgreSQL, MySQL, banco local/nuvem/container
- Opções de mercado: Supabase, Neon, Firebase, MongoDB Atlas e outros
- Backup, conexão com variáveis de ambiente, Docker volume

### `16-dominio-dns-https.md`
- Capítulo 16: estrutura de domínio, registros DNS (A, CNAME, MX)
- Registradores (Registro.br, Cloudflare DNS, GoDaddy)
- HTTPS, Let's Encrypt, fluxo completo da requisição

### `17-presenca-publica-seo-paginas-obrigatorias.md`
- Capítulo 17: SEO básico, robots.txt, sitemap.xml, acessibilidade
- Ferramentas: Google Search Console, PageSpeed Insights, Lighthouse

---

## PARTE IV — Depois que o sistema está no ar (4 arquivos)

### `18-atualizacao-versao-rollback.md`
- Capítulo 18: versionamento semântico, changelog, rollback, staging

### `19-pos-producao-manutencao-continuidade.md`
- Capítulo 19: disponibilidade, segurança, custos, rotina de manutenção

### `20-backup-restauracao.md`
- Capítulo 20: regra 3-2-1, backup de banco, cron, teste de restauração

### `21-testes-pos-publicacao.md`
- Capítulo 21: checklist de testes, Lighthouse, PageSpeed, API test

---

## PARTE V — Entrega e evidências (1 arquivo)

### `22-relatorio-tecnico-publicacao.md`
- Capítulo 22: modelo padronizado de relatório técnico de publicação
- Regra 3-2-1 (3 cópias, 2 mídias, 1 fora do local)
- Automação com cron e GitHub Actions
- **Teste de restauração** — backup não testado não é garantia
- Exemplo de script de backup
- Exercícios

### `20-testes-pos-publicacao.md`
- Checklist completo: página, links, imagens, CSS, JS, formulário, API, mobile, desktop, console, performance
- Ferramentas: Lighthouse, PageSpeed Insights, SSL Labs
- Teste de API com curl
- Teste de página 404 e HTTPS
- Testes contínuos após cada deploy
- Exercícios

---

## PARTE V — Entrega e evidências (1 arquivo)

### `22-relatorio-tecnico-publicacao.md`
- Capítulo 22: modelo padronizado de relatório técnico de publicação
- Seções: identificação, tipo de publicação, justificativa, tecnologias, passo a passo, evidências, testes, versão, backup, conclusão
- Modelo preenchido com dados do Churros da Vila

---

## Convenções adotadas na apostila

- **Projeto-exemplo:** Churros da Vila (site de churros artesanais)
- **Estrutura:** cada capítulo tem objetivo, conceitos, passo a passo, exemplo prático, tabela de vantagens/desvantagens, resumo e exercícios
- **Progressão:** do mais simples (upload manual) ao mais avançado (CI/CD completo com VPS + Docker + GitHub Actions)
- **Público-alvo:** estudantes de primeira fase do curso técnico em TI
- **Inovação 2026:** mapa geral do mercado, seções de opções populares com links oficiais, alertas de custo, Oracle Cloud como referência didática para VPS gratuita

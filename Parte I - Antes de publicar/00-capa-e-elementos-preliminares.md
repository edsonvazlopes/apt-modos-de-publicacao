# APOSTILA INTRODUTÓRIA

---

# MODOS DE PUBLICAÇÃO

## Sites, Apps e Sistemas Web

### Conceitos, principais formas de publicação, deploy automático, GitHub Actions e VPS

---

**Material didático para estudantes de primeira fase do curso técnico em TI**

Esta apostila apresenta, de forma simples e objetiva, os principais modos de publicação de sites, aplicações e sistemas web, organizados por ordem de dificuldade.

O material aborda desde publicações manuais até fluxos mais avançados com automação, servidores VPS, Docker e GitHub Actions.

---

**Professor Edson Vaz Lopes**

**2026**

---

## Licença e uso

Este material é de uso didático e pode ser reproduzido para fins educacionais, desde que mantida a atribuição ao autor.

---

## Sumário

### PARTE I — ANTES DE PUBLICAR

- **Capítulo 1** — O que é publicar uma aplicação web?
- **Capítulo 2** — Preparando o projeto para publicação
- **Capítulo 3** — Kit mínimo de um projeto publicado
- **Capítulo 4** — Mapa do mercado em 2026: onde publicar sites, apps e sistemas web

### PARTE II — MODOS DE PUBLICAÇÃO

- **Capítulo 5** — Publicação manual por upload
- **Capítulo 6** — Publicação por FTP/SFTP
- **Capítulo 7** — Publicação com GitHub Pages
- **Capítulo 8** — Publicação em plataformas com deploy automático
- **Capítulo 9** — Publicação com GitHub Actions e GitHub Pages
- **Capítulo 10** — Deploy automático por GitHub Actions via FTP/SFTP
- **Capítulo 11** — Publicação em VPS sem Docker
- **Capítulo 12** — Publicação em VPS com Docker
- **Capítulo 13** — VPS com Docker Compose, Nginx e domínio
- **Capítulo 14** — Deploy automático em VPS com GitHub Actions e Docker

### PARTE III — ELEMENTOS COMPLEMENTARES DA PUBLICAÇÃO

- **Capítulo 15** — Banco de dados em produção
- **Capítulo 16** — Domínio, DNS e HTTPS
- **Capítulo 17** — Presença pública, SEO básico e páginas obrigatórias

### PARTE IV — DEPOIS QUE O SISTEMA ESTÁ NO AR

- **Capítulo 18** — Atualização, versão e rollback
- **Capítulo 19** — Pós-produção, manutenção e continuidade
- **Capítulo 20** — Backup e restauração
- **Capítulo 21** — Testes pós-publicação

### PARTE V — ENTREGA E EVIDÊNCIAS

- **Capítulo 22** — Relatório técnico de publicação

---

## Antes de começar: ações antes de publicar

Antes de mergulhar nos capítulos, tenha em mente que publicar uma aplicação web envolve mais do que apenas enviar arquivos para um servidor. É um processo que exige planejamento, organização e atenção a detalhes.

A seguir, uma lista de ações recomendadas **antes de publicar** qualquer projeto:

### Checklist de pré-publicação

- [ ] **Definir o tipo de projeto** — é um site estático, um app front-end ou um sistema com back-end?
- [ ] **Organizar a estrutura de pastas** — arquivos separados por tipo (css, js, img, pages)
- [ ] **Testar localmente** — o projeto funciona sem erros no navegador e no console?
- [ ] **Remover arquivos desnecessários** — pastas de rascunho, arquivos temporários, node_modules
- [ ] **Configurar variáveis de ambiente** — senhas, chaves de API, URLs de banco não devem ficar no código
- [ ] **Verificar links e imagens** — todos os recursos carregam corretamente?
- [ ] **Escrever um README** — documentar o propósito, as tecnologias e como executar o projeto
- [ ] **Escolher o modo de publicação** — manual, GitHub Pages, VPS, plataforma com deploy automático?
- [ ] **Providenciar domínio e hospedagem** — se for o caso
- [ ] **Preparar páginas obrigatórias** — 404, política de privacidade, termos de uso
- [ ] **Fazer backup do projeto** — antes de qualquer publicação

> 💡 **Dica:** Este checklist será retomado ao longo da apostila. Cada capítulo abordará um ou mais itens com mais profundidade.

---

*Seguimos para o **Capítulo 1** — O que é publicar uma aplicação web?*

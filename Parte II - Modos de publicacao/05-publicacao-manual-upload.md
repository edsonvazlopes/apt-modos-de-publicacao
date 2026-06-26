# Capítulo 5

## Publicação manual por upload

---

### Objetivo do capítulo

Aprender o modo mais simples de publicar um site: fazer upload manual dos arquivos pelo painel de controle da hospedagem.

---

### 5.1 O que é publicação manual?

Publicação manual é o processo de enviar os arquivos do site diretamente pelo painel de controle da hospedagem. É o modo mais simples e não requer ferramentas adicionais.

**Fluxo básico:**

```
computador local
    ↓ (upload pelo painel)
painel da hospedagem (cPanel, DirectAdmin, etc.)
    ↓
site no ar
```

---

### 5.2 Quando usar este método

Indicado para:

- Sites HTML, CSS e JS puros (estáticos)
- Landing pages
- Portfólios
- Projetos sem back-end
- Primeiro contato com publicação

**Não indicado para:**

- Sistemas com back-end (Express, PHP com banco)
- Projetos que exigem deploy frequente
- Aplicações que precisam de automação

---

### 5.3 Pré-requisitos

1. Uma hospedagem contratada (compartilhada ou similar)
2. Acesso ao painel de controle (cPanel, DirectAdmin, etc.)
3. O projeto pronto e testado localmente (Capítulo 2)
4. Kit mínimo implementado (Capítulo 3)

---

### 5.9 Passo a passo

#### Passo 1 — Fazer login no painel da hospedagem

Acesse o endereço fornecido pela hospedagem (ex: `https://meudominio.com.br/cpanel`) e faça login com usuário e senha.

#### Passo 2 — Localizar o gerenciador de arquivos

No painel, procure por **File Manager** (Gerenciador de Arquivos). Geralmente está na seção **Files** ou **Arquivos**.

#### Passo 3 — Navegar até a pasta pública

Entre na pasta `public_html` ou `www`. Essa é a pasta que o servidor usa para servir os arquivos do site.

#### Passo 4 — Fazer upload dos arquivos

Clique em **Upload** e selecione todos os arquivos da pasta `public` do seu projeto.

> ⚠️ **Importante:** Faça upload dos arquivos **individuais**, não de uma pasta compactada (a menos que o painel permita extrair ZIP).

#### Passo 5 — Verificar o resultado

Digite o domínio no navegador e confira se o site abriu corretamente.

---

### 5.9 Exemplo prático: Churros da Vila

A equipe do Churros da Vila contratou uma hospedagem e agora vai publicar o site manualmente.

**O que deve ser enviado para `public_html`:**

```
public_html/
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

Após o upload, o site estará disponível em `https://churrosdavila.com.br`.

---

### 5.9 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Simples e rápido | Manual — qualquer alteração exige novo upload |
| Não requer ferramentas externas | Não escala para projetos maiores |
| Qualquer pessoa consegue fazer | Erro humano (esquecer de enviar um arquivo) |
| Bom para aprendizado | Sem automação |

---

### 5.9 Resumo do capítulo

- Publicação manual é enviar arquivos pelo painel da hospedagem
- Funciona bem para sites estáticos simples
- O passo a passo envolve: login → file manager → public_html → upload
- É um bom ponto de partida para aprender, mas tem limitações

---

### 5.9 Exercícios propostos

1. **Pesquise** o preço de uma hospedagem compartilhada que ofereça cPanel.

2. **Simule** o upload manual: crie uma pasta `public_html` local, copie os arquivos de um projeto seu e liste quais arquivos iriam para o ar.

3. **Responda:** por que a pasta `node_modules` não deve ser enviada para `public_html`?

4. **Desafio:** se você tiver acesso a uma hospedagem, faça o upload manual de um site HTML simples e compartilhe o link.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos como publicar usando FTP/SFTP.



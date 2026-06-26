# Capítulo 6

## Publicação por FTP/SFTP

---

### Objetivo do capítulo

Aprender a publicar e atualizar arquivos de um site utilizando FTP ou SFTP, um modo prático para transferir arquivos entre o computador local e o servidor.

---

### 6.1 O que é FTP/SFTP?

**FTP** (File Transfer Protocol) é um protocolo usado para transferir arquivos entre computadores em uma rede.

**SFTP** (SSH File Transfer Protocol) é a versão segura do FTP, que utiliza criptografia SSH para proteger os dados durante a transferência.

> ⚠️ **Hoje em dia, prefira sempre SFTP.** O FTP tradicional não é criptografado e pode expor senhas e dados.

---

### 6.2 Quando usar FTP/SFTP

Indicado para:

- Sites estáticos (HTML, CSS, JS)
- Atualizações rápidas de arquivos individuais
- Projetos que não têm deploy automático
- Acesso a servidores que não oferecem painel gráfico

---

### 6.3 Conceitos importantes

| Termo | Significado |
|-------|-------------|
| **Host** | Endereço do servidor (ex: `ftp.churrosdavila.com.br`) |
| **Usuário** | Nome de usuário da hospedagem |
| **Senha** | Senha de acesso |
| **Porta** | Porta de conexão (FTP: 21, SFTP: 22) |
| **Pasta pública** | Diretório onde os arquivos do site devem ser colocados (geralmente `public_html` ou `www`) |

---

### 6.4 Ferramentas para FTP/SFTP

Existem várias ferramentas gratuitas:

| Ferramenta | Sistema | Tipo |
|-----------|---------|------|
| **FileZilla** | Windows, Linux, Mac | Cliente FTP/SFTP |
| **WinSCP** | Windows | Cliente FTP/SFTP |
| **Cyberduck** | Windows, Mac | Cliente FTP/SFTP |
| **VS Code (extensão SFTP)** | Multiplataforma | Extensão para editor |

---

### 6.5 Passo a passo com FileZilla

#### Passo 1 — Instalar o FileZilla

Baixe em `https://filezilla-project.org` e instale.

#### Passo 2 — Configurar a conexão

Preencha os campos:

- **Host:** `ftp.churrosdavila.com.br`
- **Usuário:** seu usuário da hospedagem
- **Senha:** sua senha
- **Porta:** 22 (SFTP) ou 21 (FTP)

#### Passo 3 — Conectar

Clique em **Quickconnect** (Conexão rápida).

#### Passo 4 — Navegar até a pasta pública

No lado direito (servidor remoto), navegue até `public_html` ou `www`.

#### Passo 5 — Enviar os arquivos

No lado esquerdo (computador local), selecione os arquivos do projeto. Arraste para o lado direito.

> 💡 **Dica:** Você também pode arrastar arquivos **individuais** para atualizar apenas o que mudou.

---

### 6.6 Exemplo prático: atualizando o cardápio

A equipe do Churros da Vila alterou o `cardapio.html` e precisa publicar a atualização.

**Passo 1** — Conectar via SFTP
**Passo 2** — Localizar `public_html/cardapio.html` no servidor
**Passo 3** — Arrastar o novo `cardapio.html` do computador local para o servidor
**Passo 4** — Confirmar a substituição

**Pronto!** O site já está atualizado.

---

### 6.7 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Mais prático que upload manual pelo painel | Exige ferramenta externa |
| Permite arrastar arquivos individuais | Risco de enviar arquivo errado |
| SFTP é seguro (criptografado) | FTP tradicional é inseguro |
| Rápido para atualizações pequenas | Sem automação |

---

### 6.8 Resumo do capítulo

- FTP/SFTP transfere arquivos entre computador local e servidor
- SFTP é a versão segura e deve ser preferida
- FileZilla e WinSCP são ferramentas gratuitas e populares
- Conecta-se com host, usuário, senha e porta
- Permite atualizar arquivos individuais sem reenviar tudo

---

### 6.9 Exercícios propostos

1. **Pesquise** como configurar uma conexão SFTP no FileZilla. Anote os campos necessários.

2. **Compare** FTP e SFTP. Quais as diferenças de segurança?

3. **Pratique:** crie um arquivo HTML simples, conecte em um servidor de teste (ou local) via SFTP e faça o upload.

4. **Responda:** em quais situações o FTP/SFTP é melhor que o upload manual pelo painel?

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos como publicar com GitHub Pages.


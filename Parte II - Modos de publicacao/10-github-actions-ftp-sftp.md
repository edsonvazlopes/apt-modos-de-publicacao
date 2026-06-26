# Capítulo 10

## Deploy automático por GitHub Actions via FTP/SFTP

---

### Objetivo do capítulo

Aprender a usar GitHub Actions para enviar arquivos automaticamente para uma hospedagem tradicional via FTP ou SFTP, combinando automação com hospedagem convencional.

---

### 10.1 O conceito

Nem toda hospedagem tradicional oferece integração com GitHub. Mas podemos usar o GitHub Actions para enviar os arquivos automaticamente via FTP ou SFTP sempre que houver um push no repositório.

**Fluxo:**

```
git push
    ↓
GitHub Actions
    ↓
envio por FTP/SFTP
    ↓
site atualizado na hospedagem
```

---

### 10.2 Conceitos importantes

#### Secrets

**Secrets** (segredos) são variáveis criptografadas que o GitHub Actions utiliza sem expor os valores nos logs.

Servem para armazenar:

- Senhas de FTP/SFTP
- Chaves de API
- Tokens de acesso
- Qualquer informação sensível

> ⚠️ **Nunca coloque senhas diretamente no arquivo YAML do workflow.** Use sempre **secrets** do GitHub.

#### Credenciais

Para o GitHub Actions enviar arquivos via FTP/SFTP, ele precisa de:

- Host do servidor
- Usuário
- Senha (armazenada em secret)
- Porta (21 para FTP, 22 para SFTP)

---

### 10.3 Criando o workflow

#### Passo 1 — Criar as secrets no GitHub

1. No repositório, vá em **Settings → Secrets and variables → Actions**
2. Clique em **New repository secret**
3. Crie as seguintes secrets:

| Secret | Descrição |
|--------|-----------|
| `FTP_HOST` | Endereço do servidor (ex: `ftp.churrosdavila.com.br`) |
| `FTP_USERNAME` | Nome de usuário da hospedagem |
| `FTP_PASSWORD` | Senha da hospedagem |
| `FTP_PORT` | Porta (21 para FTP, 22 para SFTP) |

#### Passo 2 — Criar o workflow

Arquivo `.github/workflows/deploy-ftp.yml`:

```yaml
name: Deploy via FTP

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Enviar arquivos via FTP
        uses: SamKirkland/FTP-Deploy-Action@v4.3.5
        with:
          server: ${{ secrets.FTP_HOST }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          port: ${{ secrets.FTP_PORT }}
          local-dir: ./public/
          server-dir: /public_html/
```

> 💡 A ação `SamKirkland/FTP-Deploy-Action` é uma das mais utilizadas. Existem outras disponíveis no Marketplace do GitHub.

---

### 10.4 Explicando o workflow

```yaml
with:
  server: ${{ secrets.FTP_HOST }}
```
O `${{ secrets.NOME }}` lê o valor da secret criada no repositório.

```yaml
local-dir: ./public/
```
Pasta local (no repositório) que será enviada.

```yaml
server-dir: /public_html/
```
Pasta de destino no servidor de hospedagem.

---

### 10.5 Exemplo prático: Churros da Vila via SFTP

A equipe tem uma hospedagem tradicional e quer automatizar o deploy.

**Secrets criadas no repositório:**

| Secret | Valor |
|--------|-------|
| `FTP_HOST` | `ftp.churrosdavila.com.br` |
| `FTP_USERNAME` | `churros` |
| `FTP_PASSWORD` | `********` |
| `FTP_PORT` | `22` |

**Workflow criado em `.github/workflows/deploy-sftp.yml`:**

```yaml
name: Deploy via SFTP

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: SFTP Deploy
        uses: SamKirkland/FTP-Deploy-Action@v4.3.5
        with:
          server: ${{ secrets.FTP_HOST }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          port: ${{ secrets.FTP_PORT }}
          local-dir: ./public/
          server-dir: /public_html/
          protocol: ftps
```

**Resultado:** Agora, a cada `git push`, o GitHub Actions envia automaticamente os arquivos para a hospedagem.

---

### 10.6 Riscos e cuidados

| Risco | Como evitar |
|-------|------------|
| Senha exposta no repositório | Use sempre **secrets** |
| Senha exposta nos logs | GitHub Actions oculta secrets nos logs |
| Envio para pasta errada | Verifique o `server-dir` |
| Arquivo incompleto | Configure timeout adequado |
| Ação maliciosa no Marketplace | Prefira ações conhecidas e com muitos usos |

---

### 10.7 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Automatiza envio para hospedagem tradicional | Depende de ação de terceiros |
| Funciona com qualquer hospedagem que aceite FTP/SFTP | Configuração mais complexa |
| Senhas protegidas por secrets | Risco se a action tiver vulnerabilidade |
| Ideal para hospedagens sem integração com GitHub | Logs de erro podem ser genéricos |

---

### 10.8 Resumo do capítulo

- GitHub Actions pode enviar arquivos para qualquer hospedagem via FTP/SFTP
- Senhas e credenciais devem ser armazenadas em **secrets**
- A ação `SamKirkland/FTP-Deploy-Action` é uma das mais populares
- O deploy acontece automaticamente a cada push
- É uma solução intermediária entre deploy manual e CI/CD completo

---

### 10.9 Exercícios propostos

1. **Crie** as secrets em um repositório teste (use valores fictícios) e explique para que serve cada uma.

2. **Pesquise** outra action do GitHub Marketplace para deploy via FTP e compare com a apresentada.

3. **Responda:** por que é mais seguro usar secrets do que colocar a senha diretamente no YAML?

4. **Desafio:** se a hospedagem não aceitar SFTP, apenas FTP, o que precisa ser alterado no workflow?

---

> ✅ **Capítulo concluído.** No próximo capítulo, subimos um nível: publicação em VPS sem Docker.


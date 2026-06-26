# Capítulo 16

## Domínio, DNS e HTTPS

---

### Objetivo do capítulo

Entender como funcionam os domínios, o sistema DNS e a configuração de HTTPS com certificado SSL.

---

### 16.1 O que é um domínio?

Domínio é o endereço que as pessoas digitam no navegador para acessar seu site. Exemplos:

- `churrosdavila.com.br`
- `google.com`
- `github.com`

**Estrutura de um domínio:**

```
churrosdavila.com.br
    ↑          ↑   ↑
subdomínio  domínio TLD
(opcional)   principal (.br, .com, .org)
```

| Parte | Exemplo | Significado |
|-------|---------|-------------|
| **TLD** (Top-Level Domain) | `.com.br`, `.com`, `.org` | Categoria ou país |
| **Domínio principal** | `churrosdavila` | Nome escolhido |
| **Subdomínio** | `www` | Divisão opcional |

---

### 16.2 O que é DNS?

**DNS** (Domain Name System) é o sistema que traduz nomes de domínio (como `churrosdavila.com.br`) em endereços IP (como `203.0.113.10`).

**Analogia:** O DNS é como uma agenda de contatos. Você não decora números de telefone — você salva pelo nome. O DNS faz a mesma coisa: você digita o nome e ele encontra o número (IP).

**Fluxo básico:**

```
Usuário digita:
churrosdavila.com.br
        ↓
DNS consulta e descobre o IP
        ↓
Navegador acessa o IP
        ↓
Site carrega
```

---

### 16.3 Tipos de registro DNS

Quando você configura um domínio, precisa criar registros DNS que indicam para onde ele deve apontar.

| Tipo | O que faz | Exemplo |
|------|-----------|---------|
| **A** | Aponta o domínio para um endereço IPv4 | `@ → 203.0.113.10` |
| **AAAA** | Aponta o domínio para um endereço IPv6 | `@ → 2001:db8::1` |
| **CNAME** | Aponta o domínio para outro domínio | `www → churrosdavila.com.br` |
| **MX** | Define o servidor de e-mail | `@ → mail.churrosdavila.com.br` |
| **TXT** | Armazena texto (verificações, SPF) | `@ → v=spf1 include:_spf.google.com` |

**Exemplo prático para o Churros da Vila:**

| Tipo | Nome | Valor |
|------|------|-------|
| A | `@` | `203.0.113.10` |
| CNAME | `www` | `churrosdavila.com.br` |

Com essas configurações:

- `churrosdavila.com.br` → IP da VPS
- `www.churrosdavila.com.br` → `churrosdavila.com.br` → IP da VPS

---

### 16.4 Onde comprar/compor um domínio

Os principais registradores no Brasil:

| Registrador | Exemplos |
|-------------|----------|
| Registro.br | Domínios `.com.br` (mais baratos) |
| GoDaddy | Domínios internacionais |
| Hostinger | Domínio + hospedagem |
| Cloudflare | Revenda de domínios |
| Namecheap | Domínios internacionais |

> 💡 **Dica:** Para projetos acadêmicos, o subdomínio gratuito das plataformas (ex: `churros-da-vila.netlify.app`) já é suficiente. Domínio próprio é recomendado para projetos profissionais.

---

### 16.5 O que é HTTPS?

**HTTPS** (Hypertext Transfer Protocol Secure) é a versão segura do HTTP. A comunicação entre o navegador e o servidor é **criptografada**.

```
HTTP  → dados em texto puro (inseguro)
HTTPS → dados criptografados (seguro)
```

**Por que HTTPS é importante?**

- Protege dados do usuário (senhas, formulários, dados pessoais)
- Navegadores modernos marcam sites sem HTTPS como "Não seguro"
- Melhora o ranking em mecanismos de busca (Google prioriza HTTPS)
- É obrigatório para muitos recursos web modernos

---

### 16.6 O que é um certificado SSL?

O **certificado SSL** (Secure Sockets Layer) é o arquivo digital que permite a comunicação criptografada via HTTPS.

**Quem emite:** Autoridades Certificadoras (CA).

**Onde conseguir gratuitamente:**

| Serviço | Como funciona |
|---------|--------------|
| **Let's Encrypt** | Gratuito, válido por 90 dias, renovação automática |
| **Cloudflare** | Certificado gratuito com proxy ativado |
| **Plataformas (Netlify, Vercel)** | HTTPS automático, sem configuração |

---

### 16.7 Configurando HTTPS com Let's Encrypt

#### Passo 1 — Instalar Certbot na VPS

```bash
sudo apt install -y certbot python3-certbot-nginx
```

#### Passo 2 — Obter o certificado

```bash
sudo certbot --nginx -d churrosdavila.com.br -d www.churrosdavila.com.br
```

#### Passo 3 — Verificar a renovação automática

```bash
sudo certbot renew --dry-run
```

O Certbot cria automaticamente um timer no sistema para renovar o certificado antes de expirar.

---

### 16.8 Verificação de segurança

Você pode verificar se o HTTPS está funcionando corretamente:

1. Acesse o site com `https://` na frente
2. Observe o cadeado na barra de endereços
3. Clique no cadeado para ver detalhes do certificado
4. Use ferramentas como **SSL Labs** (`https://www.ssllabs.com/ssltest/`) para teste completo

---

### 16.9 Exemplo prático: configurando domínio para o Churros da Vila

A equipe comprou o domínio `churrosdavila.com.br` no Registro.br e quer apontar para a VPS.

**Passo 1 — Configurar os registros DNS**

No painel do Registro.br (ou do provedor DNS):

| Tipo | Nome | Valor |
|------|------|-------|
| A | `@` | `203.0.113.10` |
| CNAME | `www` | `churrosdavila.com.br` |

**Passo 2 — Aguardar a propagação**

A propagação DNS pode levar de alguns minutos a algumas horas.

**Passo 3 — Configurar HTTPS na VPS**

```bash
sudo certbot --nginx -d churrosdavila.com.br -d www.churrosdavila.com.br
```

**Passo 4 — Verificar**

Acessar `https://churrosdavila.com.br` — o cadeado deve aparecer.

---

### 16.10 Fluxo completo da requisição

```
Usuário digita: https://churrosdavila.com.br
               ↓
        DNS consulta → encontra IP 203.0.113.10
               ↓
        Navegador conecta na porta 443 (HTTPS)
               ↓
        Certificado SSL é validado
               ↓
        Conexão criptografada estabelecida
               ↓
        Servidor processa e retorna o site
               ↓
        Página carregada com segurança
```

---

### 16.11 Vantagens e desvantagens de ter domínio próprio

| Vantagens | Desvantagens |
|-----------|-------------|
| Profissionalismo e credibilidade | Custo anual (geralmente baixo) |
| Marca própria no endereço | Configuração DNS pode ser confusa |
| Melhor para SEO | Propagação pode levar horas |
| Liberdade para trocar de hospedagem | Precisa renovar periodicamente |
| E-mails personalizados | Gerenciamento adicional |

---

### 16.12 Resumo do capítulo

- Domínio é o endereço do site na internet
- DNS traduz domínio em IP
- Registros A (IP) e CNAME (apontamento) são os mais comuns
- HTTPS criptografa a comunicação entre navegador e servidor
- Let's Encrypt oferece certificados SSL gratuitos
- Ter domínio próprio transmite profissionalismo

---

### 16.13 Exercícios propostos

1. **Pesquise** o preço de um domínio `.com.br` no Registro.br.

2. **Consulte** o DNS de um site conhecido usando o comando `nslookup` ou `dig` no terminal.

3. **Explique** a diferença entre um registro A e um registro CNAME.

4. **Responda:** por que sites sem HTTPS são marcados como "Não seguro" pelos navegadores?

5. **Desafio:** simule o fluxo completo da requisição desenhando um diagrama com as etapas desde a digitação do domínio até o carregamento da página.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos presença pública, SEO básico e páginas obrigatórias.


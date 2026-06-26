# Capítulo 13

## VPS com Docker Compose, Nginx e domínio

---

### Objetivo do capítulo

Montar uma arquitetura mais próxima do mercado, combinando Docker Compose, Nginx como proxy reverso e um domínio próprio com HTTPS.

---

### 13.1 A arquitetura completa

```
usuário
    ↓
domínio (churrosdavila.com.br)
    ↓
Nginx (porta 80 / 443)
    ↓
container da aplicação (porta 3000)
    ↓
Express
```

---

### 13.2 O que é Docker Compose?

Docker Compose é uma ferramenta que permite definir e gerenciar **múltiplos containers** com um único arquivo YAML.

Em vez de executar vários `docker run`, você define tudo no `docker-compose.yml` e sobe tudo com um comando.

---

### 13.3 docker-compose.yml

**Exemplo para Churros da Vila com Nginx + Node.js:**

```yaml
services:
  app:
    build: .
    container_name: churros-app
    restart: always
    ports:
      - "3000:3000"
    env_file:
      - .env

  nginx:
    image: nginx:alpine
    container_name: churros-nginx
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - app
```

---

### 13.4 Configuração do Nginx

**nginx.conf:**

```nginx
server {
    listen 80;
    server_name churrosdavila.com.br www.churrosdavila.com.br;

    location / {
        proxy_pass http://app:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

> 💡 Note que o proxy aponta para `http://app:3000` (o nome do serviço no docker-compose.yml), não para `localhost`.

---

### 13.5 Configurando HTTPS com Let's Encrypt

#### Passo 1 — Instalar Certbot na VPS

```bash
sudo apt install -y certbot python3-certbot-nginx
```

#### Passo 2 — Obter o certificado

```bash
sudo certbot --nginx -d churrosdavila.com.br -d www.churrosdavila.com.br
```

#### Passo 3 — Atualizar o nginx.conf

```nginx
server {
    listen 80;
    server_name churrosdavila.com.br www.churrosdavila.com.br;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name churrosdavila.com.br www.churrosdavila.com.br;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    location / {
        proxy_pass http://app:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

> ⚠️ Na prática, com Let's Encrypt, os certificados são gerados fora do container e mapeados via volume no docker-compose.yml.

---

### 13.6 Domínio e DNS

Para que o domínio funcione, é necessário configurar os registros DNS no provedor de domínio:

| Tipo | Nome | Valor |
|------|------|-------|
| A | `@` | IP da VPS |
| CNAME | `www` | `churrosdavila.com.br` |

**Fluxo completo:**

1. Usuário digita `churrosdavila.com.br` no navegador
2. DNS resolve para o IP da VPS
3. Requisição chega no Nginx (porta 443)
4. Nginx faz proxy reverso para o container da aplicação (porta 3000)
5. Express processa e retorna a resposta
6. Nginx entrega ao usuário com HTTPS

---

### 13.7 Comandos do Docker Compose

```bash
docker compose up -d          # Iniciar todos os serviços
docker compose down           # Parar e remover tudo
docker compose ps             # Status dos serviços
docker compose logs           # Ver logs de todos
docker compose logs app       # Ver logs apenas do app
docker compose restart app    # Reiniciar apenas o app
docker compose build          # Reconstruir imagens
docker compose up -d --build  # Reconstruir e iniciar
```

---

### 13.8 Exemplo prático: Churros da Vila completo

**Estrutura do projeto na VPS:**

```
/churros-da-vila/
├── docker-compose.yml
├── Dockerfile
├── nginx.conf
├── ssl/
│   ├── fullchain.pem
│   └── privkey.pem
├── .env
├── server.js
├── package.json
└── public/
```

**Comandos para colocar tudo no ar:**

```bash
# Na VPS
cd /churros-da-vila
docker compose up -d --build
```

**Resultado:** O sistema está rodando em `https://churrosdavila.com.br`.

---

### 13.9 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Arquitetura profissional e escalável | Configuração complexa |
| Nginx como proxy reverso e HTTPS | Precisa gerenciar certificados SSL |
| Docker Compose simplifica múltiplos containers | Consumo maior de recursos |
| Fácil de atualizar (docker compose up -d --build) | Conhecimento de Linux e redes necessário |
| Próximo do que se usa no mercado | Renovação do certificado SSL |

---

### 13.10 Resumo do capítulo

- Docker Compose gerencia múltiplos containers com um único arquivo YAML
- Nginx atua como proxy reverso e gerencia HTTPS
- HTTPS é configurado com Let's Encrypt (Certbot)
- Domínio aponta para a VPS via registros DNS (A e CNAME)
- A arquitetura final: usuário → domínio → Nginx → container → aplicação

---

### 13.11 Exercícios propostos

1. **Crie** um `docker-compose.yml` para dois serviços: um app Node.js e um banco PostgreSQL.

2. **Explique** a diferença entre os registros DNS tipo A e CNAME.

3. **Responda:** por que o Nginx é necessário se a aplicação já está rodando em um container?

4. **Pesquise** como renovar automaticamente o certificado Let's Encrypt com Certbot.

---

> ✅ **Capítulo concluído.** No próximo capítulo, vamos fechar a Parte II com o deploy automático completo em VPS com GitHub Actions e Docker.


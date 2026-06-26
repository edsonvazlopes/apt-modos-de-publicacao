# Capítulo 15

## Banco de dados em produção

---

### Objetivo do capítulo

Entender as principais formas de usar banco de dados em produção e os cuidados necessários para manter os dados seguros e disponíveis.

---

### 15.1 Por que banco de dados é importante na publicação?

Nem todo projeto precisa de banco de dados. Um site institucional estático, por exemplo, não precisa. Mas quando o sistema começa a **salvar informações** — pedidos, usuários, cadastros — o banco de dados se torna parte essencial da publicação.

**Exemplo com Churros da Vila:**

O site começou como HTML estático. Depois ganhou um servidor Express. Agora a equipe quer que os clientes façam pedidos online. Para isso, o sistema precisa de um banco de dados.

```
Versão 1 — site estático (sem banco)
Versão 2 — site com Express (sem banco)
Versão 3 — site com pedidos (precisa de banco)
```

---

### 15.2 Tipos de banco de dados

Para projetos web, os bancos mais comuns são:

| Banco | Tipo | Indicado para |
|-------|------|---------------|
| **SQLite** | Relacional, baseado em arquivo | Projetos pequenos, aprendizado, protótipos |
| **PostgreSQL** | Relacional, servidor dedicado | Sistemas profissionais, muitos dados |
| **MySQL / MariaDB** | Relacional, servidor dedicado | Sistemas web em geral, hospedagens compartilhadas |

---

### 15.3 Onde o banco de dados pode ficar?

#### Banco local (mesmo servidor da aplicação)

O banco roda na mesma máquina que a aplicação.

```
Aplicação → Banco (localhost)
```

Vantagens:
- Baixa latência (mesma máquina)
- Configuração simples
- Sem custo adicional

Desvantagens:
- Se o servidor cair, tudo cai
- Consome recursos da mesma máquina
- Escalabilidade limitada

#### Banco em nuvem (serviço separado)

O banco roda em um serviço especializado (ex: Render PostgreSQL, Railway MySQL, Neon, Supabase).

```
Aplicação → Banco (serviço externo)
```

Vantagens:
- Escalabilidade independente
- Backup gerenciado pelo provedor
- Maior disponibilidade

Desvantagens:
- Custo adicional
- Latência de rede
- Configuração mais complexa

#### Banco em container Docker

O banco roda em um container junto com a aplicação, gerenciado pelo Docker Compose.

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: churros
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

Vantagens:
- Ambiente reproduzível
- Fácil de subir e descer
- Integrado ao fluxo de deploy

Desvantagens:
- Dados dentro do container precisam de volume persistente
- Gerenciamento de backup manual

---

### 15.4 Configuração da conexão

A aplicação nunca deve conter os dados de conexão fixos no código. Use variáveis de ambiente.

**Exemplo (.env):**

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=churros
DB_USER=admin
DB_PASSWORD=senha-segura
```

**Exemplo (server.js):**

```javascript
const { Pool } = require('pg');

const pool = new Pool({
  host: process.env.DB_HOST,
  port: process.env.DB_PORT,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
});
```

---

### 15.5 Volume Docker e persistência de dados

Quando um banco roda em container, os dados ficam dentro dele. Se o container for removido, os dados se perdem.

Para evitar isso, usa-se **volumes** do Docker. O volume é um local no disco da máquina hospedeira que o container enxerga como se fosse uma pasta interna.

```yaml
volumes:
  - pgdata:/var/lib/postgresql/data
```

Mesmo que o container seja recriado, os dados continuam no volume.

---

### 15.6 Backup do banco de dados

> ⚠️ **Backup que nunca foi testado é apenas uma esperança, não uma garantia.**

#### Backup manual com PostgreSQL

```bash
pg_dump -U admin -d churros > backup-churros-2026-06-26.sql
```

#### Backup manual com SQLite

```bash
cp churros.db backup-churros-2026-06-26.db
```

#### Backup automatizado

Pode ser feito com:

- Scripts cron no Linux
- GitHub Actions (agendado)
- Serviço gerenciado pelo provedor de banco em nuvem

---

### 15.7 Exemplo prático: Churros da Vila com banco

A equipe quer que os clientes façam pedidos. O banco escolhido foi **PostgreSQL** em container Docker.

**docker-compose.yml:**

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
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    container_name: churros-db
    restart: always
    environment:
      POSTGRES_DB: churros
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d churros"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

**.env:**

```
DB_HOST=db
DB_PORT=5432
DB_NAME=churros
DB_USER=admin
DB_PASSWORD=senha-segura-aqui
```

> 💡 Note que `DB_HOST=db` — o nome do serviço definido no `docker-compose.yml`. O Docker Compose cria uma rede interna onde os containers se enxergam pelo nome do serviço.

---

### 15.8 Cuidados com banco em produção

| Cuidado | Por que é importante |
|---------|---------------------|
| **Senha forte** | Banco exposto é alvo de ataques |
| **Porta fechada** | Não expor a porta do banco para internet |
| **Backup regular** | Se o banco corromper, os dados são perdidos |
| **Testar restauração** | Backup só é útil se puder ser restaurado |
| **Atualizações** | Manter o banco atualizado por segurança |
| **Recursos** | Banco consome memória e disco — monitore |

---

### 15.9 Resumo do capítulo

- Nem todo projeto precisa de banco, mas sistemas que salvam dados sim
- SQLite, PostgreSQL e MySQL são as opções mais comuns
- O banco pode ficar no mesmo servidor, em nuvem ou em container
- Dados de conexão nunca devem ficar no código — use variáveis de ambiente
- Containers com banco precisam de volume para persistir dados
- Backup regular é essencial — e precisa ser testado

---

### 15.10 Exercícios propostos

1. **Pesquise** as diferenças entre SQLite e PostgreSQL. Em quais situações cada um é mais adequado?

2. **Configure** um banco PostgreSQL em container Docker com volume persistente.

3. **Crie** um script de backup simples para um banco SQLite e agende sua execução semanal.

4. **Responda:** por que a porta do banco não deve ficar exposta para a internet?

5. **Desafio:** adicione um banco de dados ao projeto Churros da Vila, crie uma tabela de pedidos e implemente uma rota para salvar um pedido.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos domínio, DNS e HTTPS.


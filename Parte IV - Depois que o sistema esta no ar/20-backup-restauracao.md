# Capítulo 20

## Backup e restauração

---

### Objetivo do capítulo

Aprender a importância do backup, os tipos de dados que devem ser salvos e como testar a restauração.

---

### 20.1 Por que backup é importante?

Dados digitais podem ser perdidos por vários motivos:

- Falha no disco do servidor
- Erro humano (excluir arquivo sem querer)
- Ataque (ransomware, invasão)
- Erro em atualização que corrompe dados
- Incêndio, enchente ou roubo no data center

**Backup é a cópia dos dados em um local separado.** Se o original for perdido, a cópia pode ser restaurada.

> ⚠️ **Mensagem principal:** Backup que nunca foi testado é apenas uma esperança, não uma garantia.

---

### 20.2 O que deve ter backup?

| Tipo de dado | Exemplo |
|-------------|---------|
| **Arquivos do site** | HTML, CSS, JS, imagens |
| **Banco de dados** | Pedidos, usuários, cadastros |
| **Configurações** | `.env`, `nginx.conf`, `docker-compose.yml` |
| **Variáveis de ambiente** | Senhas, chaves de API, tokens |

---

### 20.3 Backup de arquivos

Os arquivos do site geralmente estão em um repositório Git. Nesse caso, o próprio Git já é uma forma de backup.

**Mas atenção:** Se o repositório for a única cópia e ele for perdido (conta deletada, repositório removido), os arquivos se perdem.

**Recomendação:**

- Manter o código no GitHub (ou similar)
- Ter um clone local em outro computador
- Para ambientes maiores, ferramentas como `rsync` ou `scp`

---

### 20.4 Backup de banco de dados

#### Backup com PostgreSQL (pg_dump)

```bash
pg_dump -U admin -d churros > backup-churros-$(date +%Y-%m-%d).sql
```

#### Backup com SQLite

```bash
cp churros.db backup-churros-$(date +%Y-%m-%d).db
```

#### Backup com MySQL/MariaDB (mysqldump)

```bash
mysqldump -u admin -p churros > backup-churros-2026-06-26.sql
```

> 💡 O `$(date +%Y-%m-%d)` insere a data no nome do arquivo automaticamente.

---

### 20.5 Backup de configurações

Arquivos de configuração são pequenos, mas essenciais. Perdê-los significa ter que configurar tudo de novo.

**O que salvar:**

```
.env
nginx.conf
docker-compose.yml
Dockerfile
```

**Método:** manter no repositório Git (com `.env` de exemplo, sem senhas reais) e uma cópia segura do `.env` real.

---

### 20.6 Onde armazenar os backups

| Local | Vantagem | Desvantagem |
|-------|----------|-------------|
| **No próprio servidor** | Acesso rápido | Se o servidor queimar, perde tudo |
| **Download local** | Controle total | Precisa lembrar de baixar |
| **Nuvem (Google Drive, Dropbox)** | Acessível de qualquer lugar | Depende de internet |
| **Serviço especializado** | Backup automatizado | Custo adicional |
| **Outro servidor / VPS** | Redundância | Custo e configuração |

> 💡 **Regra 3-2-1:** Tenha pelo menos **3** cópias dos dados, em **2** tipos de mídia diferentes, com **1** cópia fora do local principal.

---

### 20.7 Automatizando backups

#### Com cron no Linux

```bash
# Editar o crontab
crontab -e

# Adicionar: backup do banco todo dia às 3h
0 3 * * * pg_dump -U admin -d churros > /backups/churros-$(date +\%Y-\%m-\%d).sql

# Adicionar: remover backups com mais de 30 dias
0 4 * * * find /backups -name "*.sql" -mtime +30 -delete
```

#### Com GitHub Actions (backup agendado)

```yaml
name: Backup do banco

on:
  schedule:
    - cron: "0 3 * * *" # Todo dia às 3h

jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - name: Conectar na VPS e fazer backup
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            pg_dump -U admin -d churros > /backups/churros-$(date +%Y-%m-%d).sql
            find /backups -name "*.sql" -mtime +30 -delete
```

---

### 20.8 Teste de restauração

Ter o backup não é suficiente. É preciso **testar a restauração** para garantir que o backup funciona.

#### Testando restore do PostgreSQL

```bash
# Criar um banco de teste
createdb churros_teste

# Restaurar o backup
psql -U admin -d churros_teste < backup-churros-2026-06-26.sql

# Verificar se os dados estão lá
psql -U admin -d churros_teste -c "SELECT COUNT(*) FROM pedidos;"

# Remover banco de teste
dropdb churros_teste
```

#### Testando restore do SQLite

```bash
# Copiar o backup para um local de teste
cp backup-churros-2026-06-26.db teste.db

# Verificar o conteúdo
sqlite3 teste.db "SELECT COUNT(*) FROM pedidos;"

# Remover arquivo de teste
rm teste.db
```

---

### 20.9 Exemplo prático: plano de backup do Churros da Vila

A equipe definiu o seguinte plano:

**O que salvar:**

| Dado | Frequência | Destino |
|------|-----------|---------|
| Código do site | A cada push | GitHub |
| Banco PostgreSQL | Diário | Pasta `/backups` na VPS |
| `.env` e configurações | A cada alteração | Cópia local + cofre de senhas |
| Backup do banco completo | Semanal | Download local |

**Script de backup (`backup.sh`):**

```bash
#!/bin/bash
DATA=$(date +%Y-%m-%d)
PASTA="/backups"

# Backup do banco
pg_dump -U admin -d churros > $PASTA/churros-$DATA.sql

# Comprimir
gzip $PASTA/churros-$DATA.sql

# Remover backups com mais de 30 dias
find $PASTA -name "*.gz" -mtime +30 -delete

echo "Backup concluído em $DATA"
```

---

### 20.10 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Segurança contra perda de dados | Ocupa espaço em disco |
| Possibilidade de recuperação | Precisa de organização |
| Tranquilidade para a equipe | Backup mal feito dá falsa segurança |
| Profissionalismo | Teste de restauração exige tempo |

---

### 20.11 Resumo do capítulo

- Backup é cópia dos dados em local separado
- Arquivos, banco de dados, configurações e variáveis de ambiente devem ter backup
- Use a regra 3-2-1: 3 cópias, 2 mídias, 1 fora do local
- Automatize backups com cron ou GitHub Actions
- **Teste a restauração** — backup não testado não é garantia

---

### 20.12 Exercícios propostos

1. **Crie** um script de backup para um banco SQLite que salve o arquivo com a data no nome.

2. **Teste** a restauração de um backup: crie um banco de teste, insira alguns dados, faça o backup, apague os dados e restaure.

3. **Pesquise** sobre serviços de backup automatizado em nuvem (como rsync.net, Backblaze, AWS S3).

4. **Responda:** por que manter o backup apenas no próprio servidor é arriscado?

5. **Desafio:** implemente um backup automatizado com GitHub Actions que conecta na VPS, faz o dump do banco e envia para um serviço de armazenamento externo.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos os testes pós-publicação.


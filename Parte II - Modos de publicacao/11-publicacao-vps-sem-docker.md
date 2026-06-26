# Capítulo 11

## Publicação em VPS sem Docker

---

### Objetivo do capítulo

Aprender a publicar uma aplicação web em uma VPS (Virtual Private Server) instalando e configurando os serviços manualmente, sem usar containers.

---

### 11.1 O que é uma VPS?

**VPS** (Virtual Private Server) é um servidor virtualizado dentro de um servidor físico maior. Você tem acesso root (administrador total) e pode instalar qualquer programa.

**Diferença para hospedagem compartilhada:**

| Hospedagem compartilhada | VPS |
|--------------------------|-----|
| Você compartilha o servidor com outros sites | O servidor é só seu (virtualmente) |
| Configurações limitadas | Acesso root total |
| Não instala programas | Instala o que quiser |
| Mais barata | Mais cara |
| Gerenciamento mínimo | Você gerencia tudo |

---

### 11.2 Conceitos importantes para este capítulo

| Termo | Significado |
|-------|-------------|
| **SSH** | Protocolo seguro para acessar o terminal do servidor |
| **Linux** | Sistema operacional mais comum em VPS (Ubuntu, Debian) |
| **Node.js** | Ambiente de execução JavaScript no servidor |
| **Express** | Framework web para Node.js |
| **PM2** | Gerenciador de processos para Node.js |
| **Nginx** | Servidor web e proxy reverso |

---

### 11.3 Opções populares de mercado em 2026

**Serviços de VPS mais conhecidos em 2026:**

- [Oracle Cloud Infrastructure](https://www.oracle.com/cloud/) — possui modalidade Always Free
- [AWS EC2](https://aws.amazon.com/ec2/) — pode ter free tier com limites
- [Google Cloud Compute Engine](https://cloud.google.com/compute) — pode ter créditos
- [Azure Virtual Machines](https://azure.microsoft.com/products/virtual-machines/) — pode ter free tier
- [DigitalOcean](https://www.digitalocean.com) — popular, geralmente pago
- [Linode (Akamai)](https://www.linode.com)
- [Hetzner](https://www.hetzner.com)
- [Vultr](https://www.vultr.com)

**Oracle Cloud como foco didático:**
A Oracle Cloud será usada como referência nesta apostila por sua modalidade Always Free, que permite criar uma VPS sem custo, dentro de limites. Isso é útil para aulas, pois evita exigir contratação de VPS paga.

⚠️ **Cuidados com Oracle Cloud:**
- Pode exigir cartão de crédito para verificação
- O professor deve evitar obrigar aluno a usar cartão pessoal
- Recursos gratuitos podem variar por região e data
- Recursos fora do free tier podem gerar cobrança
- Acompanhe o painel de custos regularmente

---

### 11.4 Passo a passo detalhado: criando uma VPS gratuita na Oracle Cloud

Este guia mostra como criar e configurar uma VPS gratuita na Oracle Cloud para publicar o Churros da Vila. A Oracle possui uma modalidade chamada **Always Free** que oferece recursos limitados sem custo, enquanto você respeitar os limites.

> ⚠️ **Antes de começar:** A criação de conta pode exigir cartão de crédito para verificação. O professor não deve obrigar alunos a usar cartão pessoal. Se não for possível, use uma conta demonstrativa do professor ou um laboratório controlado. Consulte o site oficial da [Oracle Cloud](https://www.oracle.com/cloud/) para verificar as condições atuais.

---

#### Passo 1 — Criar uma conta na Oracle Cloud

1. Acesse [https://signup.cloud.oracle.com](https://signup.cloud.oracle.com)
2. Preencha os dados solicitados:
   - **País/região:** escolha sua localização
   - **Nome e e-mail:** use um e-mail válido
   - **Senha:** crie uma senha forte
3. A Oracle pode solicitar **verificação por cartão de crédito**. Isso serve apenas para confirmar identidade — em recursos Always Free, dentro dos limites, não há cobrança.
4. Após a verificação, a conta é criada. Você receberá um e-mail de confirmação.

> 💡 **Dica:** Mantenha os dados de acesso em local seguro. Você precisará deles para entrar no console.

---

#### Passo 2 — Acessar o console da Oracle

1. Acesse [https://cloud.oracle.com](https://cloud.oracle.com)
2. Faça login com o e-mail e senha cadastrados
3. Você verá o **painel principal** (Dashboard). Nele é possível ver:
   - Recursos em uso
   - Limites do Always Free
   - Região atual
   - Menu de navegação no canto superior esquerdo (ícone de três linhas)

> 💡 **Dica sobre região:** A Oracle tem data centers em várias regiões do mundo (EUA, Brasil, Europa, etc.). Escolha a mais próxima de você para menor latência. Nem todas as regiões oferecem todos os recursos Always Free — consulte a documentação oficial.

---

#### Passo 3 — Criar uma chave SSH (no seu computador)

A chave SSH permite acessar a VPS de forma segura sem precisar de senha.

**No Windows (PowerShell):**

```powershell
ssh-keygen -t ed25564 -C "oracle-vps-churros" -f "$env:USERPROFILE\.ssh\oracle-churros"
```

**No Linux/Mac:**

```bash
ssh-keygen -t ed25519 -C "oracle-vps-churros" -f ~/.ssh/oracle-churros
```

Isso gera **dois arquivos**:
- `oracle-churros` — **chave privada** (nunca compartilhe!)
- `oracle-churros.pub` — **chave pública** (vai para a Oracle Cloud)

> ⚠️ **Importante:** Guarde a chave privada em local seguro. Sem ela, você não conseguirá acessar a VPS. Se perdê-la, precisará criar outra instância.

---

#### Passo 4 — Criar uma VCN (Virtual Cloud Network)

A VCN é a rede virtual onde sua VPS vai ficar.

1. No menu do console, vá em **Networking → Virtual Cloud Networks**
2. Clique em **Create VCN**
3. Preencha:
   - **Name:** `vcn-churros-da-vila`
   - **Compartment:** selecione o compartment raiz (geralmente o nome da sua conta)
   - **IPv4 CIDR Blocks:** `10.0.0.0/16` (padrão)
4. Mantenha as outras opções padrão
5. Clique em **Create VCN**

---

#### Passo 5 — Configurar as regras de segurança (Security Lists)

As regras de segurança liberam as portas para acesso externo.

1. Dentro da VCN criada, clique em **Security Lists** no menu à esquerda
2. Clique no link da **Default Security List**
3. Clique em **Add Ingress Rules** (regras de entrada)
4. Adicione as seguintes regras:

| Regra | Source CIDR | Destination Port | Description |
|-------|------------|-----------------|-------------|
| 1 | `0.0.0.0/0` | **22** | SSH |
| 2 | `0.0.0.0/0` | **80** | HTTP |
| 3 | `0.0.0.0/0` | **443** | HTTPS |
| 4 | `0.0.0.0/0` | **3000** | Express (apenas teste) |

Para cada regra:
- **Source Type:** CIDR
- **Source CIDR:** `0.0.0.0/0` (qualquer origem)
- **IP Protocol:** TCP
- **Destination Port Range:** conforme a tabela acima
- **Description:** descreva a finalidade

> ⚠️ **Aviso:** A porta 3000 deve ser liberada apenas para testes iniciais. Em produção, ela não fica pública — o Nginx faz o proxy reverso.

5. Clique em **Add Ingress Rules** após cada regra

---

#### Passo 6 — Criar uma instância Compute (a VPS em si)

1. No menu, vá em **Compute → Instances**
2. Clique em **Create Instance**
3. Preencha os dados:

   **Name:** `vps-churros-da-vila`

   **Image (Imagem):** escolha `Canonical Ubuntu 22.04` (ou superior). Ubuntu é recomendado por ter mais material de apoio.

   **Shape (Tipo de máquina):**
   - Clique em **Change shape**
   - Marque a aba **Specialty and legacy**
   - Selecione **VM.Standard.E2.1.Micro** (elegível Always Free, 1 OCPU, 1 GB RAM)
   - Confirme

   **Networking:**
   - Selecione a VCN criada anteriormente (`vcn-churros-da-vila`)
   - Subnet: escolha a subnet pública (geralmente `Public Subnet`)

   **SSH Keys:**
   - Selecione **Paste public keys**
   - Abra o arquivo `oracle-churros.pub` no bloco de notas e copie o conteúdo
   - Cole no campo indicado

   **Boot volume:**
   - Mantenha o padrão (geralmente 50 GB com Always Free)

4. Clique em **Create Instance**

---

#### Passo 7 — Aguardar a criação e obter o IP público

1. Após criar, a instância entra em estado **Provisioning**
2. Aguarde até o status mudar para **Running** (cerca de 1 a 3 minutos)
3. Anote o **IP público** (Public IP Address) exibido na página da instância

---

#### Passo 8 — Acessar a VPS via SSH

**No Windows (PowerShell):**

```powershell
ssh -i "$env:USERPROFILE\.ssh\oracle-churros" ubuntu@IP_DA_VPS
```

**No Linux/Mac:**

```bash
ssh -i ~/.ssh/oracle-churros ubuntu@IP_DA_VPS
```

> 🔑 **Qual usuário usar?**
> - Ubuntu: `ubuntu`
> - Oracle Linux: `opc`
>
> Substitua `IP_DA_VPS` pelo IP público anotado no passo anterior.

Se aparecer uma mensagem sobre "authenticity of host", digite `yes` e pressione Enter.

---

#### Passo 9 — Atualizar o sistema

Dentro da VPS (já conectado via SSH), execute:

```bash
sudo apt update
sudo apt upgrade -y
```

Isso pode levar alguns minutos. Mantenha a VPS sempre atualizada por segurança.

---

#### Passo 10 — Instalar os programas necessários

```bash
# Git (para clonar o repositório)
sudo apt install git -y

# Nginx (servidor web / proxy reverso)
sudo apt install nginx -y

# Node.js 20.x
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verificar instalação
node --version
npm --version
```

---

#### Passo 11 — Clonar o projeto Churros da Vila

```bash
cd /var/www
sudo git clone URL_DO_REPOSITORIO churros-da-vila
sudo chown -R ubuntu:ubuntu churros-da-vila
cd churros-da-vila
npm install
```

> Substitua `URL_DO_REPOSITORIO` pela URL do repositório real do projeto.

---

#### Passo 12 — Configurar variáveis de ambiente

Crie o arquivo `.env` com as configurações:

```bash
nano .env
```

Exemplo de conteúdo:

```
PORT=3000
DB_HOST=localhost
DB_USER=admin
DB_PASSWORD=senha-segura-aqui
```

Salve com `Ctrl+O`, Enter, e saia com `Ctrl+X`.

---

#### Passo 13 — Testar a aplicação

```bash
node server.js
```

Acesse no navegador: `http://IP_DA_VPS:3000`

Se funcionar, pare com `Ctrl+C` e siga para o próximo passo.

---

#### Passo 14 — Configurar o PM2 (para manter a aplicação rodando)

O PM2 mantém a aplicação rodando 24/7 e reinicia automaticamente se ela cair.

```bash
sudo npm install -g pm2
pm2 start server.js --name churros-da-vila
pm2 save
pm2 startup
```

O comando `pm2 startup` vai sugerir um comando para executar. Copie e execute o comando sugerido.

---

#### Passo 15 — Configurar o Nginx como proxy reverso

O Nginx recebe requisições na porta 80 e encaminha para o Express na porta 3000.

Crie o arquivo de configuração:

```bash
sudo nano /etc/nginx/sites-available/churros-da-vila
```

Conteúdo:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Ative o site e reinicie o Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/churros-da-vila /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
```

Agora acesse: `http://IP_DA_VPS` (sem porta) — o Churros da Vila deve aparecer.

---

#### Passo 16 — Configurar HTTPS (opcional, mas recomendado)

Se você tiver um domínio apontado para o IP da VPS:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d churrosdavila.com.br
```

Siga as instruções na tela. O certificado é válido por 90 dias e a renovação é automática.

---

#### Passo 17 — Instalar Docker (opcional, para a versão conteinerizada)

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
# Saia e entre novamente (ou execute: newgrp docker)
```

Com Docker instalado, você pode testar publicar o Churros da Vila em container:

```bash
cd /var/www/churros-da-vila
docker build -t churros-da-vila .
docker run -d --name churros-da-vila -p 3000:3000 churros-da-vila
```

---

#### Passo 18 — Monitorar e gerenciar a VPS

**Comandos essenciais:**

```bash
# Ver processos rodando
pm2 list

# Ver logs da aplicação
pm2 logs churros-da-vila

# Ver espaço em disco
df -h

# Ver uso de memória
free -h

# Ver containers Docker rodando
docker ps

# Ver logs do Nginx
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

**Manutenção preventiva:**

```bash
# Atualizar pacotes regularmente
sudo apt update && sudo apt upgrade -y

# Verificar se o PM2 está rodando
pm2 list

# Verificar se o Nginx está ativo
sudo systemctl status nginx
```

---

#### Passo 19 — Evitar cobranças indesejadas

| Cuidado | Por quê |
|---------|---------|
| Não crie recursos fora do Always Free | Recursos pagos geram cobrança |
| Monitore o painel de custos | Acesse Cost Management no console |
| Não use shapes que não são Always Free | Verifique na documentação os shapes elegíveis |
| Exclua instâncias que não usa | Instância parada não gera custo de compute, mas o boot volume pode |
| Acompanhe o e-mail cadastrado | A Oracle envia alertas de uso por e-mail |

---

#### Passo 20 — Registrar evidências (para entrega acadêmica)

Se este trabalho for para o curso, registre prints de:

1. **Instância criada** — tela do console mostrando a VM em estado Running
2. **IP público** — na página da instância
3. **Regra de segurança** — tela mostrando as portas 22, 80 e 443 liberadas
4. **Acesso SSH** — terminal conectado na VPS
5. **Servidor atualizado** — terminal com `sudo apt update` executado
6. **PM2 rodando** — `pm2 list` mostrando a aplicação ativa
7. **Nginx funcionando** — `sudo systemctl status nginx`
8. **Site no ar** — navegador acessando `http://IP_DA_VPS`
9. **Container Docker (se aplicável)** — `docker ps` mostrando o container

---

#### Resumo da seção

- A Oracle Cloud oferece uma VPS gratuita dentro dos limites do Always Free
- O processo envolve: criar conta → configurar rede → gerar chave SSH → criar instância → acessar via SSH → instalar programas → clonar projeto → configurar PM2 e Nginx
- Mantenha a VPS atualizada e monitore os custos
- Registre evidências para entrega acadêmica
- Os limites e a disponibilidade do Always Free podem variar — consulte sempre o site oficial

---

### 11.5 Passo a passo

#### Passo 1 — Contratar uma VPS

Escolha um provedor (DigitalOcean, Linode, Hostinger, Contabo) e crie um servidor com Ubuntu (recomendado para iniciantes).

#### Passo 2 — Acessar a VPS via SSH

```bash
ssh usuario@ip-da-vps
```

#### Passo 3 — Atualizar o sistema

```bash
sudo apt update
sudo apt upgrade -y
```

#### Passo 4 — Instalar Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

Verifique a instalação:

```bash
node --version
npm --version
```

#### Passo 5 — Enviar o projeto para a VPS

Opção 1 — Git (recomendado):

```bash
git clone https://github.com/usuario/churros-da-vila.git
cd churros-da-vila
npm install
```

Opção 2 — SFTP (use FileZilla ou similar para enviar os arquivos).

#### Passo 6 — Configurar variáveis de ambiente

Crie o arquivo `.env` na VPS:

```bash
nano .env
```

Conteúdo:

```
DB_HOST=localhost
DB_USER=admin
DB_PASSWORD=senha-segura-aqui
PORT=3000
```

#### Passo 7 — Instalar e configurar o PM2

```bash
sudo npm install -g pm2
pm2 start server.js --name churros-da-vila
pm2 save
pm2 startup
```

O `pm2 startup` configura o PM2 para iniciar automaticamente quando o servidor reiniciar.

#### Passo 8 — Instalar e configurar o Nginx

```bash
sudo apt install -y nginx
```

Crie um arquivo de configuração:

```bash
sudo nano /etc/nginx/sites-available/churros-da-vila
```

Conteúdo:

```nginx
server {
    listen 80;
    server_name churrosdavila.com.br www.churrosdavila.com.br;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Ative o site:

```bash
sudo ln -s /etc/nginx/sites-available/churros-da-vila /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

### 11.6 O que é proxy reverso?

O Nginx está funcionando como **proxy reverso**. Isso significa que:

1. O usuário acessa o Nginx na porta 80
2. O Nginx repassa a requisição para o Express na porta 3000
3. O Express processa e devolve a resposta
4. O Nginx entrega a resposta ao usuário

```
usuário → Nginx (porta 80) → Express (porta 3000)
```

---

### 11.7 Exemplo prático: Churros da Vila na VPS

A equipe agora tem uma VPS e quer publicar o sistema com Express.

**server.js do Churros da Vila:**

```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.static('public'));

app.get('/api/status', (req, res) => {
  res.json({ sistema: "Churros da Vila", status: "online" });
});

app.listen(PORT, () => {
  console.log(`Servidor rodando na porta ${PORT}`);
});
```

**Comandos executados na VPS:**

```bash
# Acessar servidor
ssh usuario@203.0.113.10

# Instalar Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Clonar o projeto
git clone https://github.com/equipe/churros-da-vila.git
cd churros-da-vila
npm install

# Configurar .env
nano .env

# Iniciar com PM2
sudo npm install -g pm2
pm2 start server.js --name churros-da-vila
pm2 save
pm2 startup

# Configurar Nginx
sudo apt install -y nginx
sudo nano /etc/nginx/sites-available/churros-da-vila
sudo ln -s /etc/nginx/sites-available/churros-da-vila /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

### 11.8 Comandos úteis do PM2

```bash
pm2 list                  # Listar processos
pm2 logs churros-da-vila  # Ver logs
pm2 restart churros-da-vila # Reiniciar
pm2 stop churros-da-vila  # Parar
pm2 delete churros-da-vila # Remover
pm2 monit                 # Monitorar em tempo real
```

---

### 11.9 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Controle total do servidor | Configuração manual e demorada |
| Pode instalar qualquer software | Exige conhecimento de Linux |
| Ideal para sistemas com back-end | Responsável por segurança e atualizações |
| Escalável | Mais caro que hospedagem compartilhada |
| Aprendizado prático de infraestrutura | Manutenção contínua |

---

### 11.10 Resumo do capítulo

- VPS é um servidor virtual com acesso root
- Publicar em VPS envolve: SSH, instalar Node.js, clonar projeto, configurar PM2 e Nginx
- PM2 mantém a aplicação rodando 24/7 e reinicia se cair
- Nginx funciona como proxy reverso, repassando requisições para o Express
- É o modo de publicação que dá mais controle, mas exige mais conhecimento

---

### 11.11 Exercícios propostos

1. **Pesquise** provedores de VPS e compare preços de um servidor com 2 GB de RAM.

2. **Explique** a função do PM2. O que acontece com a aplicação se ele não estiver instalado?

3. **Responda:** por que o Nginx é necessário se o Express já consegue servir o site sozinho?

4. **Desafio:** simule localmente a configuração de proxy reverso usando um projeto Node.js e teste o funcionamento.

---

> ✅ **Capítulo concluído.** No próximo capítulo, vamos simplificar o deploy usando Docker.



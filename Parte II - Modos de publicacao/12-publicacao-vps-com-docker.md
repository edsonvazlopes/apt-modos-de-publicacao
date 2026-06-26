# Capítulo 12

## Publicação em VPS com Docker

---

### Objetivo do capítulo

Aprender a usar Docker para empacotar a aplicação e publicá-la em uma VPS de forma isolada e reproduzível.

---

### 12.1 O que é Docker?

Docker é uma tecnologia usada para empacotar uma aplicação junto com aquilo que ela precisa para funcionar. Isso ajuda a reduzir problemas comuns na publicação de sistemas, como a situação em que o projeto funciona no computador do aluno, mas apresenta erro quando vai para o servidor.

Para compreender melhor essa ideia, podemos usar duas analogias: o container de carga e o ar-condicionado de um carro.

---

#### Analogia 1: o container de carga

A analogia mais comum para entender Docker é a do container de carga usado em navios, caminhões e portos.

Antes dos containers, cada tipo de carga precisava ser transportado de uma forma diferente. Algumas cargas iam em caixas, outras em sacos, outras em barris. Isso dificultava o transporte, porque cada mercadoria exigia um cuidado diferente.

Com os containers, o transporte ficou mais padronizado. O navio, o caminhão e o porto não precisam conhecer todos os detalhes da carga que está dentro. Eles precisam apenas saber transportar aquele container dentro de um padrão.

Com Docker acontece algo parecido.

A aplicação é colocada dentro de um container junto com suas dependências, configurações e arquivos necessários. Assim, ela pode ser executada de forma mais previsível em diferentes ambientes, como o computador do desenvolvedor, uma VPS ou um servidor em nuvem.

A equivalência pode ser entendida assim:

```
Container de carga       → container Docker
Carga dentro             → aplicação
Embalagem padronizada    → imagem Docker
Navio/caminhão/porto     → computador, servidor, VPS ou nuvem
Regras de transporte     → Docker Engine
```

Em outras palavras, Docker ajuda a "embalar" a aplicação em um formato mais padronizado, facilitando sua execução em outros ambientes.

---

#### Analogia 2: o ar-condicionado de um carro

Outra analogia útil é comparar um container Docker ao sistema de ar-condicionado de um carro.

O ar-condicionado tem seus próprios componentes: compressor, mangueiras, gás, evaporador, comandos e peças específicas. Ele tem um funcionamento próprio e não se mistura com o motor, com o freio ou com a direção.

Porém, ele não funciona totalmente sozinho. O ar-condicionado depende do carro. Ele usa energia, ocupa espaço físico e recebe parte do movimento gerado pelo motor por meio de uma correia.

Um container Docker funciona de maneira parecida.

Ele possui um ambiente próprio para a aplicação, com seus arquivos, dependências, bibliotecas e configurações. Porém, ele continua dependendo da máquina onde está rodando, seja um computador local, um servidor ou uma VPS.

A equivalência pode ser entendida assim:

```
Carro                    → máquina hospedeira / servidor / VPS
Motor                    → recursos principais da máquina
Correia                  → ligação entre container e sistema hospedeiro
Ar-condicionado          → container Docker
Peças do ar-condicionado → dependências da aplicação
Painel de controle       → comandos Docker / Docker Compose
```

Essa analogia ajuda a entender um ponto importante: o container é isolado, mas não é totalmente independente. Ele usa recursos da máquina hospedeira, como processador, memória, disco e rede.

---

#### Cuidado com as analogias

As analogias ajudam a entender a ideia geral, mas não devem ser levadas ao pé da letra.

Um container Docker não é uma máquina virtual completa. Ele não cria um computador inteiro separado. Ele cria um ambiente isolado para executar uma aplicação, compartilhando recursos da máquina onde está rodando.

Por isso, Docker é muito usado em publicação de sistemas web. Ele permite que a aplicação seja levada para produção com mais organização, previsibilidade e controle.

De forma simples:

```
Sem Docker:
a aplicação depende muito do que está instalado diretamente no servidor.

Com Docker:
a aplicação leva junto um ambiente mais controlado para funcionar.
```

Por isso, Docker ajuda a resolver um problema muito comum no desenvolvimento de sistemas:

> "No meu computador funciona, mas no servidor não."

---

### 12.2 Container vs. Máquina Virtual

| Container | Máquina Virtual |
|-----------|----------------|
| Compartilha o kernel do hospedeiro | Tem seu próprio kernel |
| Leve (megabytes) | Pesada (gigabytes) |
| Inicia em segundos | Inicia em minutos |
| Menos isolamento | Isolamento completo |
| Eficiente em recursos | Consome mais recursos |

---

### 12.3 Conceitos importantes

| Termo | Significado |
|-------|-------------|
| **Imagem** | Modelo/template para criar containers |
| **Container** | Instância em execução de uma imagem |
| **Dockerfile** | Receita para construir uma imagem |
| **docker compose** | Ferramenta para gerenciar múltiplos containers |
| **Porta** | Mapeamento entre porta do host e do container |

---

### 12.4 Criando um Dockerfile

O `Dockerfile` é o arquivo que define como a imagem será construída.

**Exemplo para o Churros da Vila (Node.js):**

```dockerfile
# Usa a imagem oficial do Node.js
FROM node:20-alpine

# Define o diretório de trabalho dentro do container
WORKDIR /app

# Copia os arquivos de dependências
COPY package*.json ./

# Instala as dependências
RUN npm install --production

# Copia o restante do código
COPY . .

# Expõe a porta que a aplicação usa
EXPOSE 3000

# Comando para iniciar a aplicação
CMD ["node", "server.js"]
```

---

### 12.5 Passo a passo: Docker em VPS

#### Passo 1 — Instalar Docker na VPS

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

Saia e entre novamente (ou execute `newgrp docker`).

#### Passo 2 — Criar o Dockerfile no projeto

Adicione o `Dockerfile` na raiz do projeto (conteúdo acima).

#### Passo 3 — Construir a imagem

```bash
docker build -t churros-da-vila .
```

#### Passo 4 — Executar o container

```bash
docker run -d \
  --name churros-da-vila \
  -p 3000:3000 \
  --restart always \
  churros-da-vila
```

| Parâmetro | Significado |
|-----------|-------------|
| `-d` | Modo detached (roda em segundo plano) |
| `--name` | Nome do container |
| `-p 3000:3000` | Mapeia porta 3000 do host para porta 3000 do container |
| `--restart always` | Reinicia automaticamente se parar |

---

### 12.6 Comandos úteis do Docker

```bash
docker ps                    # Listar containers em execução
docker ps -a                 # Listar todos os containers
docker images                # Listar imagens
docker logs churros-da-vila  # Ver logs do container
docker stop churros-da-vila  # Parar container
docker start churros-da-vila # Iniciar container
docker restart churros-da-vila # Reiniciar container
docker rm churros-da-vila    # Remover container
docker rmi churros-da-vila   # Remover imagem
```

---

### 12.7 Exemplo prático: Churros da Vila em container

A equipe agora tem o Dockerfile pronto e quer publicar na VPS.

**Estrutura do projeto:**

```
churros-da-vila/
├── Dockerfile
├── .dockerignore
├── server.js
├── package.json
├── public/
│   ├── index.html
│   ├── cardapio.html
│   └── ...
└── node_modules/ (ignorado)
```

**.dockerignore (evita enviar arquivos desnecessários):**

```
node_modules
.git
.env
*.md
```

**Na VPS:**

```bash
# Instalar Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Clonar o projeto
git clone https://github.com/equipe/churros-da-vila.git
cd churros-da-vila

# Construir imagem
docker build -t churros-da-vila .

# Rodar container
docker run -d \
  --name churros-da-vila \
  -p 3000:3000 \
  --restart always \
  churros-da-vila
```

A aplicação estará rodando em `http://ip-da-vps:3000`.

---

### 12.8 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Ambiente isolado e reproduzível | Curva de aprendizado |
| "Funciona na minha máquina" acaba | Precisa aprender Dockerfile |
| Fácil de atualizar (nova imagem) | Imagens ocupam espaço |
| Portabilidade entre servidores | Complexidade adicional |
| Ideal para microserviços | Debug mais difícil |

---

### 12.9 Resumo do capítulo

- Docker empacota aplicação e dependências em containers
- Container é mais leve que máquina virtual
- Dockerfile é a receita para construir a imagem
- Comandos principais: `docker build`, `docker run`, `docker ps`
- `--restart always` garante que o container reinicie se cair

---

### 12.10 Exercícios propostos

1. **Crie** um Dockerfile para um site estático usando Nginx como servidor web. Pesquise a imagem `nginx:alpine`.

2. **Explique** a diferença entre imagem e container.

3. **Responda:** o que acontece com os dados da aplicação se o container for removido com `docker rm`?

4. **Desafio:** publique um projeto Node.js simples em container e acesse pelo navegador.

---

> ✅ **Capítulo concluído.** No próximo capítulo, vamos evoluir a configuração com Docker Compose, Nginx e domínio.


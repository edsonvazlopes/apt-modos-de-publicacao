# Capítulo 1

## O que é publicar uma aplicação web?

---

### Objetivo do capítulo

Entender o que significa publicar uma aplicação web e conhecer os conceitos fundamentais que envolvem esse processo.

---

### 1.1 Ambiente local vs. ambiente de produção

Quando você desenvolve uma aplicação no seu computador, ela roda em **ambiente local**. Você acessa via `http://localhost` e apenas você (ou quem estiver na sua rede) consegue visualizá-la.

Quando você **publica** a aplicação, ela passa a rodar em **ambiente de produção**. Ela fica disponível na internet, acessível por qualquer pessoa através de uma **URL pública**.

| Ambiente local | Ambiente de produção |
|----------------|----------------------|
| Apenas no seu computador | Disponível na internet |
| Acessado via `localhost` | Acessado via domínio ou IP |
| Ideal para desenvolvimento | Ideal para usuários reais |
| Sem preocupação com segurança externa | Exige cuidados com segurança |
| Pode ser desligado a qualquer momento | Deve ficar online 24/7 |

---

### 1.2 Conceitos fundamentais

Antes de publicar, é importante conhecer alguns termos que aparecerão ao longo de toda a apostila:

#### localhost

É o nome padrão que aponta para o próprio computador. Quando você inicia um servidor local, ele geralmente roda em `http://localhost:3000` (ou outra porta). É usado exclusivamente para desenvolvimento e testes.

#### Servidor

É um computador (ou programa) que hospeda arquivos e os disponibiliza para acesso remoto. Pode ser:

- Um **servidor local** (seu próprio computador durante o desenvolvimento)
- Um **servidor remoto** (máquina contratada em um data center)
- Um **servidor compartilhado** (vários sites no mesmo servidor — comum em hospedagens baratas)
- Uma **VPS** (Virtual Private Server — servidor dedicado virtual com mais controle)

#### Hospedagem

É o serviço que cede espaço em um servidor para armazenar e publicar sua aplicação. Exemplos:

- Hospedagem compartilhada (mais barata, menos controle)
- VPS (mais cara, mais controle)
- Plataformas especializadas como Netlify, Vercel, Render, Cloudflare Pages

#### Domínio

É o endereço que as pessoas digitam no navegador para acessar sua aplicação. Exemplos:

- `churrosdavila.com.br`
- `meusite.com`
- `projeto.netlify.app`

O domínio aponta para o servidor onde sua aplicação está hospedada.

#### URL pública

É o endereço completo que leva o usuário até sua aplicação. Exemplo:

```
https://churrosdavila.com.br/cardapio.html
```

#### Site estático

É um site composto apenas por arquivos HTML, CSS e JS. Não há servidor processando requisições. O conteúdo é fixo (estático) até que alguém edite os arquivos manualmente.

Exemplo: uma landing page de portfólio.

#### App front-end

É uma aplicação que roda no navegador, geralmente construída com frameworks como React, Vue ou Angular. A lógica principal está no lado do cliente. Pode consumir dados de APIs externas.

Exemplo: um catálogo de produtos que busca os dados de uma API.

#### Sistema web com back-end

É uma aplicação que possui um servidor processando requisições. O servidor pode acessar banco de dados, autenticar usuários, processar formulários, etc.

Exemplo: um sistema de pedidos com login, carrinho e banco de dados.

---

### 1.3 A escada de dificuldade da publicação

Nem toda publicação é igual. Alguns modos são extremamente simples; outros exigem conhecimento técnico mais avançado.

Esta apostila segue uma progressão natural, do mais simples ao mais complexo:

| Nível | Modo de publicação | Conhecimento necessário |
|-------|-------------------|------------------------|
| 1 | Publicação manual (upload no painel) | Básico |
| 2 | FTP/SFTP | Básico |
| 3 | GitHub Pages | Básico |
| 4 | Plataformas com deploy automático | Intermediário |
| 5 | GitHub Actions + GitHub Pages | Intermediário |
| 6 | GitHub Actions + FTP/SFTP | Intermediário |
| 7 | VPS sem Docker | Avançado |
| 8 | VPS com Docker | Avançado |
| 9 | VPS + Docker + Nginx + domínio | Avançado |
| 10 | VPS + Docker + GitHub Actions (CI/CD completo) | Avançado |

---

### 1.4 Resumo do capítulo

- **Publicar** é tornar uma aplicação acessível na internet
- Existe diferença entre ambiente local (desenvolvimento) e ambiente de produção
- Conceitos como servidor, hospedagem, domínio e URL pública são a base da publicação
- Sites estáticos, apps front-end e sistemas com back-end têm necessidades diferentes
- Existe uma escada de dificuldade — comece pelo simples e avance conforme a necessidade

---

### 1.5 Exercícios propostos

1. **Explique com suas palavras** a diferença entre ambiente local e ambiente de produção.

2. **Pesquise** o preço de uma hospedagem compartilhada e de uma VPS. Anote as diferenças.

3. **Identifique** qual tipo de projeto você está desenvolvendo: site estático, app front-end ou sistema com back-end? Justifique.

4. **Crie uma tabela** comparando os modos de publicação da escada de dificuldade, indicando qual você acha mais adequado para cada tipo de projeto.

---

> ✅ **Capítulo concluído.** No próximo capítulo, vamos preparar o projeto antes de publicar.

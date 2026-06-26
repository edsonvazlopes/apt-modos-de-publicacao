# Capítulo 22

## Relatório técnico de publicação

---

### Objetivo do capítulo

Apresentar um modelo padronizado de relatório técnico para documentar e entregar o trabalho de publicação de um sistema web.

---

### 22.1 Por que um relatório técnico?

O relatório técnico de publicação é o documento final que registra:

- O que foi publicado
- Como foi publicado
- Onde está publicado
- Quem publicou
- Quais tecnologias foram usadas
- Quais testes foram feitos
- Onde está o backup

Esse relatório serve como **entregável** para o professor (em contexto acadêmico) ou como **documentação técnica** para a equipe (em contexto profissional).

---

### 22.2 Estrutura do relatório

O relatório deve conter as seguintes seções:

```
1. Identificação do projeto
2. Tipo de publicação escolhido
3. Justificativa da hospedagem
4. Tecnologias utilizadas
5. Passo a passo da publicação
6. Evidências
7. Testes realizados
8. Versão publicada
9. Backup
10. Conclusão
```

---

### 22.3 Modelo de relatório

Abaixo, um modelo completo que pode ser adaptado para qualquer projeto.

---

# RELATÓRIO TÉCNICO DE PUBLICAÇÃO

---

## 1. Identificação do projeto

| Campo | Dados |
|-------|-------|
| **Nome do projeto** | Churros da Vila |
| **Descrição** | Site institucional com cardápio e sistema de pedidos online |
| **Equipe** | Alunos do 2º ano do Curso Técnico em TI — Senac |
| **Orientador** | Prof. Edson Vaz Lopes |
| **Data de publicação** | 26/06/2026 |
| **URL de produção** | `https://churrosdavila.com.br` |

---

## 2. Tipo de publicação escolhido

| Item | Resposta |
|------|----------|
| **Modo de publicação** | VPS com Docker Compose, Nginx e GitHub Actions |
| **Tipo de projeto** | Sistema web com back-end (Node.js + Express) |
| **Banco de dados** | PostgreSQL em container Docker |

---

## 3. Justificativa da hospedagem

| Critério | Justificativa |
|----------|--------------|
| **Por que VPS?** | O projeto possui back-end e banco de dados, o que inviabiliza hospedagens estáticas (GitHub Pages, Netlify grátis). |
| **Por que Docker?** | Garante que o ambiente de produção seja idêntico ao de desenvolvimento, evitando o problema "funciona na minha máquina". |
| **Por que GitHub Actions?** | Automatiza o deploy, permitindo que qualquer membro da equipe publique com um simples `git push`. |
| **Provedor escolhido** | [Nome do provedor] — plano de [especificações] |

---

## 4. Tecnologias utilizadas

| Tecnologia | Versão | Finalidade |
|-----------|--------|------------|
| Node.js | 20.x | Runtime do servidor |
| Express | 4.x | Framework web |
| PostgreSQL | 16 | Banco de dados |
| Docker | 24.x | Containerização |
| Docker Compose | 2.x | Orquestração de containers |
| Nginx | 1.24 | Proxy reverso e HTTPS |
| Let's Encrypt | — | Certificado SSL |
| GitHub Actions | — | CI/CD |

---

## 5. Passo a passo da publicação

### 5.1 Preparação do projeto

1. Organização da estrutura de pastas (`public/`, `css/`, `js/`, `img/`)
2. Criação do `Dockerfile` para a aplicação Node.js
3. Criação do `docker-compose.yml` com serviços `app` e `db`
4. Configuração do `nginx.conf` para proxy reverso
5. Criação do arquivo `.env` com variáveis de ambiente
6. Criação do workflow `.github/workflows/deploy.yml`

### 5.2 Configuração da VPS

1. Contratação da VPS no provedor [nome]
2. Instalação do Docker e Docker Compose
3. Clonagem do repositório na VPS
4. Configuração de DNS (registro A apontando para o IP da VPS)
5. Obtenção do certificado SSL com Let's Encrypt

### 5.3 Deploy

1. Configuração das secrets no GitHub (`SSH_HOST`, `SSH_USER`, `SSH_PRIVATE_KEY`)
2. Push para a branch `main`
3. Execução do workflow no GitHub Actions
4. Verificação do site em `https://churrosdavila.com.br`

---

## 6. Evidências

### 6.1 Site publicado

> Incluir print da página inicial acessada pelo navegador, mostrando a URL no topo.

### 6.2 Deploy no GitHub Actions

> Incluir print da aba Actions do GitHub mostrando o workflow executado com sucesso.

### 6.3 HTTPS ativo

> Incluir print mostrando o cadeado verde na barra de endereços.

### 6.4 API funcionando

> Incluir print da resposta da API (ex: `/api/status`) no navegador ou Postman.

---

## 7. Testes realizados

| Teste | Resultado |
|-------|-----------|
| Página inicial carrega | ✅ OK |
| Links internos funcionam | ✅ OK |
| Imagens carregam | ✅ OK |
| Layout responsivo (mobile) | ✅ OK |
| Formulário de contato | ✅ OK |
| API /api/status | ✅ OK (JSON retornado) |
| Página 404 personalizada | ✅ OK |
| HTTPS com cadeado | ✅ OK |
| Console sem erros | ✅ OK |
| Performance (Lighthouse) | ✅ 85+ em todas as categorias |

---

## 8. Versão publicada

| Item | Detalhe |
|------|---------|
| **Versão atual** | v1.0.0 |
| **Tag no repositório** | `v1.0.0` |
| **Último commit** | `a1b2c3d4 — "Adiciona sistema de pedidos"` |
| **Changelog** | `CHANGELOG.md` no repositório |

---

## 9. Backup

| Item | Detalhe |
|------|---------|
| **Código-fonte** | GitHub (repositório privado da equipe) |
| **Banco de dados** | Backup diário automatizado via cron na VPS |
| **Configurações** | `.env` salvo em cofre de senhas; `.env.example` no repositório |
| **Retenção** | 30 dias |
| **Teste de restauração** | Realizado em 26/06/2026 — ✅ OK |

---

## 10. Conclusão

O projeto Churros da Vila foi publicado com sucesso utilizando o fluxo de CI/CD completo: **git push** → **GitHub Actions** → **VPS com Docker**. O sistema está acessível em `https://churrosdavila.com.br`, com HTTPS ativo, banco de dados PostgreSQL, backup automatizado e página 404 personalizada.

A escolha da VPS com Docker se mostrou adequada para as necessidades do projeto, que exige back-end e banco de dados. O uso de GitHub Actions automatizou o deploy, reduzindo o risco de erro humano e agilizando as atualizações.

**Próximos passos sugeridos:**

- Implementar autenticação de usuários
- Adicionar gateway de pagamento
- Migrar para um provedor de banco gerenciado (ex: Neon, Supabase)
- Melhorar cobertura de testes automatizados

---

**Responsável pela publicação:** [Nome do aluno]

**Data:** 26/06/2026

---

### 22.4 Dicas para o relatório

| Dica | Explicação |
|------|-----------|
| **Seja objetivo** | Vá direto ao ponto — o relatório deve ser claro e completo, mas sem rodeios |
| **Inclua prints** | Evidências visuais (screenshots) dão credibilidade ao relatório |
| **Use dados reais** | Coloque URLs, versões, datas e comandos reais |
| **Adapte ao seu projeto** | O modelo é um guia — ajuste as seções conforme necessário |
| **Mantenha o relatório vivo** | Atualize o relatório a cada nova versão publicada |

---

### 22.5 Vantagens de ter um relatório padronizado

| Para o aluno | Para o professor |
|-------------|-----------------|
| Documenta o trabalho realizado | Facilita a correção |
| Serve como portfólio | Padroniza a entrega |
| Organiza o pensamento | Permite comparar projetos |
| Profissionalismo | Avaliação mais justa |
| Consulta futura | Identifica aprendizado |

---

### 22.6 Resumo do capítulo

- O relatório técnico documenta todo o processo de publicação
- Deve conter: identificação, tipo de publicação, justificativa, tecnologias, passo a passo, evidências, testes, versão, backup e conclusão
- Inclua prints como evidências visuais
- O modelo pode ser adaptado para qualquer projeto
- O relatório serve tanto para entrega acadêmica quanto para documentação profissional

---

### 22.7 Exercícios propostos

1. **Preencha** o modelo de relatório deste capítulo com os dados de um projeto seu já publicado.

2. **Inclua** prints de evidência no relatório: site publicado, HTTPS ativo, deploy no GitHub Actions.

3. **Crie** uma seção de "Próximos passos" no relatório, listando melhorias futuras para o projeto.

4. **Responda:** por que o relatório técnico é importante mesmo em projetos que não são acadêmicos?

5. **Desafio:** publique um projeto seguindo todo o fluxo da apostila (da preparação ao relatório) e entregue o relatório completo como documento final.

---

> ✅ **Fim da apostila.** Todas as 5 partes e 21 capítulos foram concluídos.


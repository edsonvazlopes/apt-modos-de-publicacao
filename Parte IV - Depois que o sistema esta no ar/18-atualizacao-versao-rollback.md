# Capítulo 18

## Atualização, versão e rollback

---

### Objetivo do capítulo

Entender que publicar uma vez não encerra o trabalho — é preciso saber versionar, atualizar com segurança e ter um plano para voltar atrás se algo der errado.

---

### 18.1 Publicar é só o começo

Muitos alunos pensam que publicar o sistema é o fim do projeto. Na prática, é o início de uma nova fase.

Depois que o sistema está no ar:

- Novas funcionalidades serão adicionadas
- Erros serão encontrados e corrigidos
- O conteúdo precisará ser atualizado
- O ambiente de produção precisará de manutenção

Cada alteração em produção envolve **risco**. Uma atualização mal feita pode derrubar o sistema ou introduzir erros.

> 💡 **Mensagem principal:** Todo deploy tem risco. Antes de atualizar produção, é preciso saber o que mudou e como voltar caso algo dê errado.

---

### 18.2 Versionamento

Versionar significa identificar cada versão do sistema com um número único, permitindo rastrear o que mudou ao longo do tempo.

**Exemplo de versões do Churros da Vila:**

```
v1.0.0 — site institucional
v1.1.0 — cardápio atualizado com novos itens
v1.2.0 — formulário de contato implementado
v2.0.0 — sistema de pedidos online lançado
v2.0.1 — correção de erro no cálculo do frete
v2.1.0 — página de login para clientes
```

#### Versionamento semântico (SemVer)

Um formato amplamente usado:

```
vMAJOR.MINOR.PATCH
```

| Parte | Quando incrementar | Exemplo |
|-------|-------------------|---------|
| **MAJOR** | Mudanças que quebram compatibilidade | `v1.0.0` → `v2.0.0` |
| **MINOR** | Novas funcionalidades compatíveis | `v1.0.0` → `v1.1.0` |
| **PATCH** | Correções de bugs | `v1.0.0` → `v1.0.1` |

---

### 18.3 Changelog

O **changelog** é um arquivo que registra todas as mudanças de cada versão do sistema.

**Exemplo (`CHANGELOG.md`):**

```markdown
# Changelog

## [2.0.0] — 2026-06-15
### Adicionado
- Sistema de pedidos online
- Login de clientes
- Integração com banco PostgreSQL

## [1.2.0] — 2026-05-20
### Adicionado
- Formulário de contato funcional
- Página de privacidade e termos

## [1.1.0] — 2026-05-01
### Alterado
- Cardápio atualizado com novos sabores
- Preços revisados

## [1.0.0] — 2026-04-15
### Adicionado
- Primeira versão do site
- Páginas: inicial, cardápio, sobre
- Layout responsivo
```

---

### 18.4 Ambiente de teste (staging)

Antes de publicar uma alteração em produção, o ideal é testá-la em um **ambiente de teste** (também chamado de **staging**).

| Ambiente | Finalidade | Quem acessa |
|----------|-----------|-------------|
| **Desenvolvimento** | Codificar e testar localmente | Desenvolvedores |
| **Teste / Staging** | Testar em ambiente similar à produção | Equipe interna |
| **Produção** | Usuários finais | Público |

**Prática recomendada:**

```
Desenvolvimento → Teste (staging) → Produção
```

Na prática de projetos acadêmicos, o ambiente de staging pode ser uma branch separada no repositório ou um deploy em uma URL temporária.

---

### 18.5 Estratégias de atualização

#### Substituição direta

A versão antiga é substituída pela nova.

```
v1.0 → para o serviço → sobe v2.0
```

**Risco:** Se a nova versão falhar, o sistema fica fora do ar até o rollback.

#### Blue-Green Deployment

Duas versões (azul e verde) ficam disponíveis. Uma atende produção; a outra recebe a nova versão. Quando testada, o tráfego é redirecionado.

```
Antes:  Azul (v1.0 ativa)   |   Verde (vazia)
Durante: Azul (v1.0 ativa)  |   Verde (v2.0 sendo testada)
Depois: Azul (vazia)        |   Verde (v2.0 ativa)
```

**Vantagem:** Rollback é instantâneo — basta redirecionar o tráfego de volta.

> 📘 Para projetos acadêmicos, a substituição direta é suficiente. Blue-green é um conceito profissional para referência futura.

---

### 18.6 Rollback

**Rollback** é o processo de voltar para uma versão anterior do sistema quando a nova versão apresenta problemas.

#### Rollback com Git

```bash
# Ver histórico de commits
git log --oneline

# Voltar para um commit específico (local)
git revert HEAD

# Forçar volta do remoto (cuidado!)
git reset --hard v1.0.0
git push --force
```

#### Rollback com Docker

```bash
# Voltar para a versão anterior da imagem
docker compose down
docker compose up -d
```

Se a imagem anterior ainda estiver no cache:

```bash
# Ou especificar uma tag anterior
docker compose up -d --build  # se o Dockerfile não mudou
```

#### Rollback com GitHub Actions

No GitHub Actions, workflows anteriores podem ser reexecutados:

1. Vá em **Actions** no repositório
2. Encontre o último workflow que funcionou
3. Clique em **Re-run all jobs**

---

### 18.7 Exemplo prático: o erro no cardápio

A equipe do Churros da Vila atualizou o cardápio, mas acidentalmente quebrou o layout da página.

**Situação:**

1. Versão `v1.1.0` está no ar e funcionando
2. Equipe lança `v1.2.0` com novos sabores
3. Usuários relatam que a página do cardápio está desconfigurada
4. Equipe decide fazer rollback

**Solução com Git:**

```bash
# Ver o que foi alterado
git log --oneline

# Voltar para a versão anterior
git revert HEAD --no-edit
git push origin main

# Ou, se preferir usar tags
git checkout v1.1.0
git push origin main --force  # ⚠️ com cuidado
```

**Solução com Docker:**

```bash
# Reconstruir com a versão anterior do código
git checkout v1.1.0
docker compose up -d --build
```

---

### 18.8 Janela de manutenção

Para atualizações que exigem parada do sistema, é importante comunicar os usuários com antecedência.

**Exemplo de aviso:**

```
🛠️ Manutenção programada

O Churros da Vila estará em manutenção no dia 30/06/2026,
das 02h às 04h. Durante este período, o sistema pode ficar
indisponível.

Pedimos desculpas pelo transtorno.
```

---

### 18.9 Vantagens e desvantagens

| Prática | Vantagem | Desvantagem |
|---------|----------|-------------|
| Versionar | Rastreabilidade total | Exige disciplina |
| Changelog | Transparência com a equipe | Precisa ser mantido atualizado |
| Ambiente de staging | Testes seguros antes de produção | Custo e tempo adicionais |
| Rollback planejado | Recuperação rápida de falhas | Pode perder dados recentes |
| Janela de manutenção | Comunicação clara com usuários | Indisponibilidade temporária |

---

### 18.10 Resumo do capítulo

- Publicar não é o fim — é o começo da fase de operação
- Versionamento semântico (MAJOR.MINOR.PATCH) organiza as versões
- Changelog documenta o que mudou em cada versão
- Ambiente de teste (staging) reduz riscos antes de produção
- Rollback é o plano de volta para versões anteriores
- Janelas de manutenção comunicam indisponibilidade aos usuários

---

### 18.11 Exercícios propostos

1. **Crie** um arquivo `CHANGELOG.md` para um projeto seu com pelo menos 3 versões hipotéticas.

2. **Explique** a diferença entre MAJOR, MINOR e PATCH no versionamento semântico.

3. **Simule** um rollback: faça um commit com erro em um repositório de teste e desfaça a alteração com `git revert`.

4. **Responda:** por que é importante testar em um ambiente de staging antes de publicar em produção?

5. **Desafio:** crie um fluxo de CI/CD com GitHub Actions que publique automaticamente em um ambiente de staging e, após aprovação manual, publique em produção.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos pós-produção, manutenção e continuidade.


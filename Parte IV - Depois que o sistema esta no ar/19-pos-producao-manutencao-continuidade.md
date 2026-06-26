# Capítulo 19

## Pós-produção, manutenção e continuidade

---

### Objetivo do capítulo

Explicar que depois da publicação começa a fase de operação, e que manter um sistema no ar exige cuidados contínuos.

---

### 19.1 Publicar é o começo da operação

Quando o sistema vai para o ar, inicia-se a fase de **operação**. É como ligar uma loja física: o trabalho não acaba na inauguração. A loja precisa ser abastecida, limpa, atendida e cuidada todos os dias.

Com sistemas web é a mesma coisa. A publicação é apenas o marco inicial. Depois dela, vêm as perguntas:

- O site continua funcionando?
- Os pedidos estão sendo salvos?
- Existe backup dos pedidos?
- O domínio vence quando?
- O certificado HTTPS está ativo?
- Quem atualiza o sistema?
- Como voltar se uma atualização quebrar?

> 📘 **Nota didática:** Pós-produção é um tema amplo. Esta apostila apenas apresenta o caminho. Em um estudo mais avançado, entram monitoramento, observabilidade, logs, segurança, escalabilidade, banco de dados, backup automatizado e plano de recuperação.

---

### 19.2 Áreas de atenção na pós-produção

A operação de um sistema web pode ser dividida em áreas:

| Área | O que envolve |
|------|--------------|
| **Disponibilidade** | O sistema está online e acessível? |
| **Segurança** | O sistema está protegido contra ameaças? |
| **Dados** | Os dados estão sendo salvos e com backup? |
| **Atualizações** | O sistema e suas dependências estão atualizados? |
| **Custos** | As contas de hospedagem, domínio e serviços estão em dia? |
| **Responsabilidade** | Quem é o responsável técnico pelo sistema? |

---

### 19.3 Disponibilidade

Um sistema publicado deve ficar online **24 horas por dia, 7 dias por semana** (24/7).

**O que pode derrubar um sistema:**

- Queda de energia no data center
- Erro em atualização
- Esgotamento de recursos (disco cheio, memória)
- Ataques (DDoS, tentativas de invasão)
- Certificado SSL expirado
- Domínio não renovado

**Como mitigar:**

- Usar serviços com boa reputação de uptime
- Monitorar o sistema (capítulo 20)
- Ter um plano de resposta para incidentes
- Manter backups para recuperação rápida

---

### 19.4 Segurança

Manter um sistema seguro é um trabalho contínuo.

**Práticas mínimas de segurança:**

| Prática | Descrição |
|---------|-----------|
| **Atualizações** | Manter sistema, bibliotecas e Docker images atualizados |
| **Senhas fortes** | Usar senhas diferentes para cada serviço |
| **Portas fechadas** | Expor apenas as portas necessárias (80, 443) |
| **HTTPS** | Manter certificado SSL ativo |
| **Secrets** | Nunca expor senhas, tokens ou chaves |
| **Backup** | Ter cópia dos dados em local seguro |

---

### 19.5 Custos recorrentes

Manter um sistema no ar tem custos que precisam ser lembrados:

| Item | Frequência | Exemplo de custo |
|------|-----------|------------------|
| Domínio | Anual | ~R$ 40 (`.com.br`) |
| Hospedagem / VPS | Mensal | ~R$ 20 a R$ 100 |
| Certificado SSL | Gratuito (Let's Encrypt) | R$ 0 |
| Banco de dados em nuvem | Mensal | ~R$ 0 a R$ 50 |
| Serviços extras (API, CDN) | Mensal | Variável |

> 💡 **Para projetos acadêmicos,** plataformas gratuitas (GitHub Pages, Netlify, Cloudflare Pages) eliminam a maioria dos custos.

---

### 19.6 Renovação de domínio

Se o domínio não for renovado, o site simplesmente para de funcionar. O domínio pode ser comprado por outra pessoa.

**Dicas:**

- Renovar com antecedência (muitos registradores permitem renovar por anos)
- Ativar renovação automática
- Manter um lembrete no calendário
- Manter os dados de contato do registrante atualizados

---

### 19.7 Renovação de certificado SSL

Certificados do Let's Encrypt expiram a cada **90 dias**. A renovação é automática se o Certbot estiver configurado.

**Verificar renovação automática:**

```bash
sudo certbot renew --dry-run
```

Se a renovação automática não estiver funcionando, o site pode ficar inacessível ou marcar "Não seguro" da noite para o dia.

---

### 19.8 Responsável técnico

Todo sistema publicado deveria ter um **responsável técnico** — a pessoa ou equipe que responde por ele.

**Funções do responsável técnico:**

- Manter o sistema funcionando
- Aplicar atualizações de segurança
- Gerenciar backups
- Responder a incidentes
- Renovar domínio e certificado
- Planejar evolução do sistema

> ⚠️ Em projetos acadêmicos, o professor e a equipe do projeto dividem essa responsabilidade. É importante definir claramente quem faz o quê.

---

### 19.9 Limites de uso

Toda plataforma de hospedagem tem limites. É importante conhecê-los para não ser surpreendido.

| Recurso | Limite comum em planos gratuitos |
|---------|---------------------------------|
| Armazenamento | 1 GB (GitHub Pages) a 500 MB (Netlify) |
| Transferência mensal | 100 GB (Netlify) |
| Minutos de build | 300 min/mês (Netlify) |
| Requisições | 100 mil/dia (Cloudflare) |
| Banco de dados | 500 MB (Render) |

Quando o limite é ultrapassado, a plataforma pode cobrar ou simplesmente bloquear o site.

---

### 19.10 Exemplo prático: rotina de manutenção do Churros da Vila

A equipe definiu uma rotina de manutenção para o sistema:

**Semanal:**

- Verificar se o site está online
- Testar o formulário de contato
- Verificar se novos pedidos estão sendo salvos

**Mensal:**

- Revisar logs do servidor
- Verificar espaço em disco
- Testar backup de restauração

**Trimestral:**

- Atualizar sistema e dependências
- Renovar certificado SSL (se não automático)
- Revisar custos

**Anual:**

- Renovar domínio
- Revisar política de privacidade e termos
- Planejar novas versões

---

### 19.11 Vantagens e desvantagens de manter um sistema

| Vantagens | Desvantagens |
|-----------|-------------|
| Sistema disponível para usuários | Custos recorrentes |
| Aprendizado contínuo | Responsabilidade contínua |
| Portfólio real | Tempo de manutenção |
| Possibilidade de evolução | Risco de segurança |
| Experiência profissional | Necessidade de monitoramento |

---

### 19.12 Resumo do capítulo

- Publicar é o começo da operação, não o fim
- Disponibilidade, segurança, dados, custos e responsabilidade são áreas de atenção
- Domínio e certificado SSL precisam ser renovados periodicamente
- Todo sistema deve ter um responsável técnico definido
- Plataformas gratuitas têm limites de uso — é preciso conhecê-los
- Uma rotina de manutenção (semanal, mensal, trimestral) ajuda a prevenir problemas

---

### 19.13 Exercícios propostos

1. **Crie** uma rotina de manutenção para um projeto seu, definindo tarefas semanais, mensais e trimestrais.

2. **Pesquise** os limites do plano gratuito de duas plataformas de hospedagem e compare.

3. **Responda:** por que é importante definir um responsável técnico para o sistema?

4. **Simule** um cenário: o certificado SSL do site expirou e os usuários estão vendo "Não seguro". Qual deve ser o plano de ação?

5. **Desafio:** crie um documento de "Plano de operação" para o Churros da Vila, listando responsáveis, custos, cronograma de manutenção e procedimentos de emergência.

---

> ✅ **Capítulo concluído.** No próximo capítulo, veremos backup e restauração.


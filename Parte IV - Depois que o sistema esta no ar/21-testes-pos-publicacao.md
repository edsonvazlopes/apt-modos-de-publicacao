# Capítulo 21

## Testes pós-publicação

---

### Objetivo do capítulo

Aprender a verificar se o sistema está funcionando corretamente depois de publicado, testando cada parte da aplicação.

---

### 21.1 Por que testar depois da publicação?

Um sistema que funciona no ambiente local pode apresentar problemas no ambiente de produção:

- URLs diferentes
- Caminhos de arquivos quebrados
- Variáveis de ambiente não configuradas
- Banco de dados não acessível
- Permissões de arquivo incorretas
- Recursos que não carregam

Por isso, depois de publicar, é essencial fazer uma bateria de testes.

---

### 21.2 Checklist de testes pós-publicação

#### Testar página inicial

- [ ] A página carrega sem erros?
- [ ] O título aparece corretamente na aba?
- [ ] O favicon aparece?
- [ ] O layout está correto?

#### Testar links

- [ ] Todos os links internos funcionam?
- [ ] Links externos abrem em nova aba (quando apropriado)?
- [ ] O menu de navegação está completo?

#### Testar imagens

- [ ] Todas as imagens carregam?
- [ ] Os atributos `alt` estão presentes?
- [ ] As imagens estão no tamanho correto?

#### Testar CSS

- [ ] O layout está responsivo (mobile e desktop)?
- [ ] As cores e fontes estão corretas?
- [ ] Animações e transições funcionam?

#### Testar JavaScript

- [ ] Não há erros no console (F12)?
- [ ] Funcionalidades JS funcionam (menu, modais, sliders)?
- [ ] Eventos de clique e formulários disparam corretamente?

#### Testar formulário

- [ ] O formulário aparece corretamente?
- [ ] Campos obrigatórios são validados?
- [ ] O envio funciona e retorna feedback?
- [ ] Os dados chegam ao banco (se aplicável)?

#### Testar API (se houver)

- [ ] As rotas da API respondem?
- [ ] O status code está correto (200, 404, 500)?
- [ ] O retorno está no formato esperado (JSON)?

#### Testar mobile

- [ ] O site funciona no celular?
- [ ] Botões são grandes o suficiente para toque?
- [ ] O menu responsivo funciona?

#### Testar desktop

- [ ] O site funciona em diferentes resoluções?
- [ ] Funciona em mais de um navegador (Chrome, Edge, Firefox)?

#### Testar console

- [ ] Nenhum erro de JavaScript no console
- [ ] Nenhum erro de recurso não carregado (404)
- [ ] Nenhum aviso de mixed content (HTTP em site HTTPS)

#### Testar performance

- [ ] O site carrega em menos de 3 segundos?
- [ ] Imagens estão otimizadas?
- [ ] CSS e JS estão minimizados (se aplicável)?

---

### 21.3 Ferramentas de teste

| Ferramenta | O que testa | Como usar |
|-----------|-------------|-----------|
| **Console do navegador (F12)** | Erros de JS, requisições, rede | Abrir F12 → Console / Network |
| **Lighthouse (Chrome)** | Performance, acessibilidade, SEO | F12 → Lighthouse → Gerar relatório |
| **PageSpeed Insights** | Performance mobile e desktop | `https://pagespeed.web.dev/` |
| **SSL Labs** | Qualidade do HTTPS | `https://www.ssllabs.com/ssltest/` |
| **Pingdom** | Uptime e performance | `https://www.pingdom.com/` |
| **Postman / Insomnia** | Teste de APIs | Enviar requisições para a API |

---

### 21.4 Exemplo de teste de API

Se o Churros da Vila tem uma rota de status:

**Requisição:**

```
GET https://churrosdavila.com.br/api/status
```

**Resposta esperada:**

```json
{
  "sistema": "Churros da Vila",
  "status": "online"
}
```

**Teste manual no navegador:**

Digite `https://churrosdavila.com.br/api/status` na barra de endereços e veja se o JSON aparece.

**Teste com `curl` no terminal:**

```bash
curl https://churrosdavila.com.br/api/status
```

---

### 21.5 Teste de página 404

Acesse uma URL que não existe no site:

```
https://churrosdavila.com.br/pagina-que-nao-existe
```

**O que verificar:**

- A página 404 personalizada apareceu?
- A página 404 do servidor padrão apareceu? (indica que não configurou)
- Há links para voltar ao site?

---

### 21.6 Teste de HTTPS

1. Acesse o site com `https://`
2. Verifique o cadeado na barra de endereços
3. Clique no cadeado e veja os detalhes do certificado
4. Teste sem o `www` e com o `www`
5. Teste se `http://` redireciona para `https://`

---

### 21.7 Exemplo prático: checklist do Churros da Vila

A equipe publicou o sistema e agora executa o checklist:

```
✅ Página inicial carrega sem erros
✅ Cardápio exibe todos os itens
✅ Links do menu funcionam
✅ Imagens carregam (logo, banner)
✅ Layout responsivo no celular
✅ Formulário de contato envia
✅ API /api/status retorna JSON
✅ Página 404 personalizada aparece
✅ HTTPS com cadeado verde
✅ Console sem erros
✅ Site carrega em ~2 segundos
```

---

### 21.8 Testes contínuos

Testar apenas uma vez não é suficiente. O sistema pode quebrar depois de:

- Uma atualização
- Uma alteração no servidor
- Expiração do certificado SSL
- Esgotamento de recursos (disco cheio)
- Mudança em APIs externas que o sistema consome

> 💡 **Recomendação:** Inclua os testes principais em um checklist e execute-o após cada deploy.

---

### 21.9 Vantagens e desvantagens

| Vantagens | Desvantagens |
|-----------|-------------|
| Detecta problemas antes dos usuários | Exige tempo para executar |
| Garante qualidade da publicação | Checklist manual pode ser esquecido |
| Aumenta confiança no sistema | Testes automatizados exigem configuração |
| Profissionalismo | Tests em dispositivos reais (vários celulares) é trabalhoso |

---

### 21.10 Resumo do capítulo

- Testar depois da publicação é essencial — ambiente local ≠ produção
- Use um checklist: página inicial, links, imagens, CSS, JS, formulário, API, mobile, desktop, console, performance
- Ferramentas como Lighthouse, PageSpeed Insights e SSL Labs ajudam
- Teste a página 404 personalizada e o HTTPS
- Teste sempre após cada deploy

---

### 21.11 Exercícios propostos

1. **Execute** o checklist completo de testes pós-publicação em um site seu ou em um site conhecido.

2. **Use o Lighthouse** para gerar um relatório de performance, acessibilidade e SEO de um site. Anote as notas e as sugestões de melhoria.

3. **Teste** a API de um serviço público com `curl` ou Postman e documente a requisição e a resposta.

4. **Responda:** por que é importante testar em mais de um navegador?

5. **Desafio:** crie um script simples em Node.js ou Python que faça um teste automatizado básico (verificar se o site responde com status 200, se o HTTPS está ativo etc.).

---

> ✅ **Capítulo concluído.** Fim da Parte IV. Na Parte V (última), vamos aprender a elaborar o relatório técnico de publicação.


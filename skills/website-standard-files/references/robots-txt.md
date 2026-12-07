# `/robots.txt` — Robots Exclusion Protocol (RFC 9309)

> Diz a crawlers quais caminhos da origem podem ser rastreados. É uma solicitação, não um controle de acesso.

- **Caminho:** `/robots.txt` na raiz de cada origem (esquema + host + porta). Crawlers não procuram robots.txt em subdiretórios.
- **Definido por:** IETF — RFC 9309 (setembro de 2022). Antes disso era convenção desde 1994.
- **Status (out/2026):** Padrão. Extensões de IA em discussão: `Content-Usage` (IETF AIPREF, draft que declara atualizar o RFC 9309), `Content-Signal` (Cloudflare), `License` (RSL).
- **Quem consome:** todos os buscadores (Googlebot, Bingbot etc.), crawlers de IA, ferramentas de SEO, arquivadores.

## Formato

- Texto UTF-8, linhas `campo: valor`, comentários com `#`. Servir como `text/plain`.
- O arquivo é dividido em **grupos**. Cada grupo começa com uma ou mais linhas `User-agent:` seguidas de regras `Allow:` e `Disallow:`.
- Outros registros (por exemplo `Sitemap:`) não pertencem a grupos e podem ser interpretados por crawlers que os entendam.

```text
# Regras gerais
User-agent: *
Disallow: /admin/
Disallow: /*?sessionid=
Allow: /admin/ajuda/

# Grupo específico: este bot NÃO herda as regras de "*"
User-agent: GPTBot
Disallow: /

Sitemap: https://example.com/sitemap.xml
```

## Regras do RFC 9309

**Seleção de grupo**
- O nome do user-agent é comparado sem diferenciar maiúsculas/minúsculas, usando o "product token" do crawler.
- Se vários grupos citam o mesmo user-agent, as regras são **combinadas** num só grupo.
- Se existe um grupo para o bot, ele usa **só esse grupo** e ignora o de `*`. Erro clássico: criar um grupo para `Googlebot` com uma regra e esperar que as regras de `*` continuem valendo para ele.
- Se nenhum grupo corresponde, vale o grupo `*`. Se não há `*`, não há restrições.

**Correspondência de caminhos**
- A comparação de caminho **diferencia maiúsculas/minúsculas**.
- Curingas: `*` = qualquer sequência de caracteres; `$` = fim da URL.
- Vence a regra com **maior correspondência** (a mais longa/específica). Em empate entre `Allow` e `Disallow` equivalentes, **deve-se usar `Allow`**.
- `/robots.txt` é sempre implicitamente permitido.

**Busca do arquivo e códigos HTTP**
- **2xx:** usa o conteúdo.
- **3xx:** o crawler deve seguir pelo menos cinco redirecionamentos consecutivos.
- **4xx (indisponível):** o crawler **pode acessar tudo**. O Google trata todo 4xx assim, exceto o 429.
- **5xx ou erro de rede (inalcançável):** o crawler **deve assumir bloqueio total**. Se a situação persistir por um período longo (o RFC cita 30 dias como exemplo), pode passar a tratar como indisponível.

**Cache e tamanho**
- O conteúdo pode ser mantido em cache, mas **não deve** ser usado por mais de 24 horas, salvo se o arquivo estiver inalcançável.
- Crawlers devem processar **pelo menos 500 KiB**. O Google ignora o que passar de 500 KiB.

**Segurança**
- Listar um caminho no robots.txt o torna público. Não use robots.txt para "esconder" áreas sensíveis; o próprio RFC recomenda autenticação.

## O que NÃO faz parte do padrão

- `Crawl-delay`: extensão antiga. O Bing respeita; o Google ignora.
- `Noindex:` dentro do robots.txt: o Google deixou de suportar em 2019. Para não indexar, use a meta tag `<meta name="robots" content="noindex">` ou o cabeçalho `X-Robots-Tag: noindex` — e **não** bloqueie a página no robots.txt, senão o crawler não vê o noindex.
- `Host:` (antigo Yandex) e `Request-rate:`: não padronizados.

## User-agents de IA mais relevantes (out/2026)

Os nomes abaixo são documentados pelos próprios operadores; confirme na documentação de cada um, pois mudam com frequência.

| Token | Operador | Uso |
|---|---|---|
| `GPTBot` | OpenAI | Coleta para treino |
| `OAI-SearchBot` | OpenAI | Índice de busca do ChatGPT |
| `ChatGPT-User` | OpenAI | Acessos iniciados por usuário |
| `ClaudeBot` | Anthropic | Coleta para treino |
| `Claude-SearchBot` | Anthropic | Índice de busca |
| `Claude-User` | Anthropic | Acessos iniciados por usuário |
| `Google-Extended` | Google | Token de controle (não é um crawler): uso em Gemini e treino. Não afeta Google Search nem AI Overviews |
| `Applebot-Extended` | Apple | Token de controle para treino da Apple |
| `PerplexityBot` | Perplexity | Índice |
| `CCBot` | Common Crawl | Base pública usada por muitos treinamentos |
| `Meta-ExternalAgent` | Meta | Coleta para IA |

Estratégia comum: permitir os bots de busca e de ações do usuário, e decidir separadamente sobre os de treino. Para expressar *uso* (não só acesso), combine com `Content-Signal` ou `Content-Usage` (ver `content-signals.md` e `aipref-content-usage.md`).

## Extensões que vivem dentro do robots.txt

- `Sitemap: <URL absoluta>` — ver `sitemap-xml.md`.
- `Content-Usage: train-ai=n` — ver `aipref-content-usage.md`.
- `Content-Signal: search=yes, ai-train=no` — ver `content-signals.md`.
- `License: https://example.com/license.xml` — ver `rsl.md`.

Crawlers ignoram linhas que não reconhecem, então essas extensões convivem sem quebrar o arquivo.

## Erros comuns

- Robots.txt retornando 5xx (por WAF, rate limit ou servidor caído): equivale a bloquear o site inteiro.
- `Disallow: /` esquecido de um ambiente de homologação ao subir para produção.
- Bloquear CSS/JS necessários para renderização.
- Achar que `Disallow` remove páginas do índice (não remove; impede o rastreamento).
- Usar maiúsculas diferentes no caminho (`/Admin/` não bloqueia `/admin/`).

## Como validar

```bash
curl -sI https://example.com/robots.txt            # 200 e text/plain
curl -s  https://example.com/robots.txt | head -50
```

- Relatório de robots.txt no Google Search Console.
- Biblioteca de referência do Google (C++, código aberto): https://github.com/google/robotstxt

## Referências

- RFC 9309 — https://www.rfc-editor.org/rfc/rfc9309
- Interpretação do Google — https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt
- Bing Webmaster Guidelines — https://www.bing.com/webmasters/help/webmasters-guidelines-30fba23a

Última verificação: outubro de 2026.

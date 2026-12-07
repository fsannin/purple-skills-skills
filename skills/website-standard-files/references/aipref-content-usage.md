# IETF AIPREF — `Content-Usage` (robots.txt e cabeçalho HTTP)

> Vocabulário e mecanismo de anexação para expressar como o conteúdo pode ser **usado** por sistemas de IA (treino, uso em IA, busca), separando isso do simples direito de rastrear.

- **Definido por:** IETF, AI Preferences Working Group (AIPREF). Dois documentos:
  - `draft-ietf-aipref-vocab` — o vocabulário (revisão 08, 14/09/2026).
  - `draft-ietf-aipref-attach` — como anexar ao conteúdo (revisão 05, 19/08/2026), Standards Track, autores Illyes (Google) e Thomson (Mozilla). Declara **atualizar o RFC 9309**: se aprovado, modifica oficialmente o robots.txt.
- **Status (out/2026):** Draft de grupo de trabalho. O próprio draft de vocabulário avisa que o conteúdo ainda **não reflete consenso**. É o caminho com mais chance de virar padrão oficial.
- **Quem consome:** ainda sem compromisso público amplo de operadores de IA; acompanhar.

## Vocabulário (revisão 08)

| Categoria | Cobre |
|---|---|
| `train-ai` | Treinar modelos de IA |
| `ai-use` | Uso do conteúdo por sistemas de IA (ex.: geração de respostas) |
| `search` | Indexação e apresentação em busca |

Valores: `y` (permite) ou `n` (não permite). A ausência não comunica preferência. O grupo decidiu definir categorias por **finalidade**, não por técnica de coleta, e separar o acesso (robots.txt, controle de acesso) do uso posterior.

**Atenção:** os rótulos mudaram entre revisões, e implementações existentes usam outros (por exemplo `train-genai`, `ai-summarize`, ou os rótulos `ai-train`/`ai-input` da Cloudflare). Verifique a revisão vigente antes de publicar.

## Anexação 1: regra no robots.txt

```text
User-Agent: *
Allow: /
Content-Usage: train-ai=n
Content-Usage: /blog/ train-ai=y
```

- A regra `Content-Usage` entra num grupo do robots.txt, opcionalmente precedida de um padrão de caminho.
- A preferência expressa no robots.txt indica que o servidor é a fonte da preferência.

## Anexação 2: cabeçalho HTTP

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Usage: train-ai=n
```

O cabeçalho é um Structured Field Dictionary (RFC 9651), o que permite preferências por recurso individual.

## Limites

- Preferência não é controle de acesso; o grupo deixa explícito que não há aplicação técnica obrigatória.
- Não há autenticação de origem embutida no robots.txt.

## Como acompanhar

- Página do grupo e documentos: https://datatracker.ietf.org/wg/aipref/
- Repositório dos drafts: https://github.com/ietf-wg-aipref/drafts

## Referências

- draft-ietf-aipref-attach — https://datatracker.ietf.org/doc/draft-ietf-aipref-attach/
- draft-ietf-aipref-vocab — https://datatracker.ietf.org/doc/draft-ietf-aipref-vocab/
- Relatório do workshop IAB AI-CONTROL — https://datatracker.ietf.org/doc/draft-iab-ai-control-report/
- Relacionados: `content-signals.md`, `rsl.md`, `robots-txt.md`

Última verificação: outubro de 2026.

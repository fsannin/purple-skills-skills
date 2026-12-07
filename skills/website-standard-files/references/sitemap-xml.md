# `/sitemap.xml` — Protocolo Sitemaps

> Lista as URLs que o site quer ver rastreadas e indexadas. É uma dica, não uma garantia.

- **Caminho:** convencionalmente `/sitemap.xml`, mas pode ter qualquer nome; o que importa é declará-lo.
- **Definido por:** sitemaps.org — protocolo aberto criado pelo Google em 2005 e adotado em conjunto por Google, Yahoo e Microsoft em 2006. Não há RFC.
- **Status (out/2026):** De fato. Suportado por Google, Bing, Yandex e outros.
- **Quem consome:** buscadores; cada vez mais crawlers de IA e ferramentas de RAG para descobrir páginas.

## Formato

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-09-28</lastmod>
  </url>
  <url>
    <loc>https://example.com/produtos?cor=azul&amp;tam=m</loc>
    <lastmod>2026-09-20T14:30:00-03:00</lastmod>
  </url>
</urlset>
```

- `<loc>` é obrigatório; `<lastmod>`, `<changefreq>` e `<priority>` são opcionais.
- Datas no formato W3C Datetime (ISO 8601): `2026-09-28` ou `2026-09-28T14:30:00-03:00`.
- O arquivo deve ser UTF-8, e caracteres especiais devem ser escapados (`&` vira `&amp;`).

## Limites e regras

- No máximo **50.000 URLs** ou **50 MB descompactado** por arquivo — o que vier primeiro.
- Pode ser compactado em `.xml.gz`, mas o limite de 50 MB vale para o tamanho **descompactado**.
- Acima do limite, divida em vários sitemaps e crie um **índice**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://example.com/sitemap-produtos-1.xml</loc>
    <lastmod>2026-09-28</lastmod>
  </sitemap>
</sitemapindex>
```

- Um índice lista até 50.000 sitemaps. Entradas do índice aceitam só `<loc>` e `<lastmod>`.
- URLs devem ser **absolutas** e do mesmo host do sitemap. Um sitemap em `/catalogo/sitemap.xml` só pode listar URLs abaixo de `/catalogo/`, a menos que seja declarado no robots.txt do host.
- Também existe sitemap em texto puro: uma URL por linha, mesmas regras de UTF-8 e limites.

## O que o Google realmente usa

- **Ignora** `<priority>` e `<changefreq>`.
- **Usa** `<lastmod>` apenas quando é consistente e verificável (bate com a última modificação real). Atualizar lastmod a cada build sem mudança de conteúdo faz o Google desconfiar do campo.
- A ordem das URLs não importa.
- O endpoint de "ping" de sitemap do Google foi aposentado em 2023.

## Como declarar

1. Linha `Sitemap: https://example.com/sitemap.xml` no robots.txt (aceita vários).
2. Envio no Google Search Console e no Bing Webmaster Tools.
3. API do Search Console, para automação.

## Extensões comuns

Namespaces adicionais do Google para imagens (`image:`), vídeos (`video:`), notícias (`news:`) e alternativas de idioma (`xhtml:link rel="alternate" hreflang`). Declare o namespace no `<urlset>`.

## Erros comuns

- Listar URLs não canônicas, redirecionadas, com parâmetros de sessão ou bloqueadas no robots.txt.
- URLs relativas em `<loc>`.
- `&` sem escape (quebra o XML).
- Sitemap gerado por crawl do próprio site, que acaba incluindo páginas órfãs ou redirecionadas. Prefira gerar a partir da fonte de conteúdo.

## Como validar

```bash
curl -s https://example.com/sitemap.xml | xmllint --noout -    # XML bem formado
curl -s https://example.com/sitemap.xml | grep -c "<loc>"      # contagem de URLs
```

- Relatório "Sitemaps" no Google Search Console mostra erros de leitura e quantas URLs foram lidas.

## Referências

- Protocolo — https://www.sitemaps.org/protocol.html
- Google, criar e enviar sitemap — https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
- Esquemas XSD — http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd

Última verificação: outubro de 2026.

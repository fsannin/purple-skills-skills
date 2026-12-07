# Arquivo de chave do IndexNow (`/{chave}.txt`)

> Prova de posse que permite ao site *avisar* buscadores sobre URLs criadas, alteradas ou removidas, em vez de esperar o rastreamento.

- **Caminho:** `https://example.com/{chave}.txt` na raiz (ou outro caminho do mesmo host, informado em `keyLocation`).
- **Definido por:** protocolo aberto IndexNow (indexnow.org), lançado por Microsoft Bing e Yandex em 2021; Seznam, Naver e Yep aderiram depois. Licença Creative Commons.
- **Status (out/2026):** Proposta aberta com adoção relevante. **O Google não participa.**
- **Quem consome:** Bing (e, indiretamente, Copilot, DuckDuckGo e partes da busca do ChatGPT que usam o índice do Bing), Yandex, Naver, Seznam, Yep. Uma submissão em `api.indexnow.org` é repassada a todos.

## Regras do arquivo de chave

- A chave tem entre 8 e 128 caracteres: letras `a-z`, `A-Z`, dígitos e hífen.
- O nome do arquivo é a chave + `.txt`, e o **conteúdo é exatamente a chave**, sem espaços ou quebras extras.
- Servir como `text/plain`, com resposta **200 direta**, sem redirecionamento.
- Uma chave por host; cada domínio e subdomínio precisa da sua.
- Se o arquivo ficar fora da raiz, só autoriza URLs abaixo do caminho onde está.

## Envio de URLs

Requisição simples:

```text
GET https://api.indexnow.org/indexnow?url=https://example.com/pagina&key=SUA_CHAVE
```

Em lote (até 10.000 URLs por requisição):

```http
POST https://api.indexnow.org/indexnow
Content-Type: application/json; charset=utf-8

{
  "host": "example.com",
  "key": "SUA_CHAVE",
  "keyLocation": "https://example.com/SUA_CHAVE.txt",
  "urlList": [
    "https://example.com/pagina-1",
    "https://example.com/pagina-2"
  ]
}
```

Respostas: `200` ou `202` aceito; `400` formato inválido; `403` chave não confere com o arquivo; `422` URLs não pertencem ao host ou keyLocation inválido; `429` excesso de requisições.

## Boas práticas

- Envie apenas quando houver mudança real (publicação, atualização, remoção). Abuso pode fazer os envios serem despriorizados.
- Mantenha o sitemap: IndexNow complementa, não substitui, e o Google continua dependendo do sitemap.
- Muitos CMSs e CDNs já integram (plugins de WordPress, Cloudflare Crawler Hints).

## Erros comuns

- Arquivo de chave atrás de redirecionamento ou autenticação.
- Conteúdo do arquivo com quebra de linha ou espaço extra.
- Esperar efeito no Google.

## Como validar

```bash
curl -s https://example.com/SUA_CHAVE.txt     # deve imprimir exatamente a chave
```

- Bing Webmaster Tools mostra os envios em "URL Submission".

## Referências

- Documentação oficial — https://www.indexnow.org/documentation
- Bing — https://www.bing.com/indexnow
- Yandex — https://yandex.com/support/webmaster/indexnow/key.html

Última verificação: outubro de 2026.

# `/.well-known/webfinger` (RFC 7033)

> Resolve um identificador como `acct:usuario@example.com` em um documento JSON com links sobre essa pessoa ou entidade.

- **Definido por:** IETF — RFC 7033 (setembro de 2013).
- **Status (out/2026):** Padrão.
- **Quem consome:** todo o fediverso ActivityPub (Mastodon, Pleroma, Misskey, GoToSocial, PeerTube, Lemmy) como primeiro passo para identificar um usuário; também alguns fluxos OpenID.

## Regras

- Aceitar `GET` com o parâmetro obrigatório `resource` (URI absoluta, ex.: `acct:ana@example.com`).
- Parâmetro opcional `rel` (pode repetir) para filtrar os links retornados.
- Responder com `Content-Type: application/jrd+json` (JSON Resource Descriptor).
- **HTTPS obrigatório.** Se redirecionar, o destino também deve ser HTTPS.
- Responder no host do lado direito do `acct:` (para `ana@example.com`, em `example.com`).
- `404` para recurso desconhecido; `400` para `resource` ausente ou malformado.
- O RFC recomenda CORS aberto: `Access-Control-Allow-Origin: *`.

## Formato JRD

```http
GET /.well-known/webfinger?resource=acct:ana@example.com HTTP/1.1
Host: example.com
Accept: application/jrd+json
```

```json
{
  "subject": "acct:ana@example.com",
  "aliases": ["https://social.example.com/@ana"],
  "links": [
    {
      "rel": "self",
      "type": "application/activity+json",
      "href": "https://social.example.com/users/ana"
    },
    {
      "rel": "http://webfinger.net/rel/profile-page",
      "type": "text/html",
      "href": "https://social.example.com/@ana"
    }
  ]
}
```

Campos: `subject` (o recurso), `aliases` (outros identificadores), `properties` (pares URI→valor) e `links` (cada um com `rel` obrigatório e `type`, `href`, `titles`, `properties` opcionais).

## Domínio próprio apontando para uma instância

Para usar `@voce@seudominio.com` com conta em outra instância, redirecione o WebFinger do seu domínio para o da instância (ou sirva um JRD estático que aponte para ela). Muitas instâncias também exigem configuração de domínio do lado delas.

## Erros comuns

- Responder `application/json` ou `text/plain`.
- Ignorar o parâmetro `resource` e devolver sempre o mesmo documento.
- Bloquear CORS, quebrando clientes web.

## Como validar

```bash
curl -s "https://example.com/.well-known/webfinger?resource=acct:ana@example.com" | jq .
```

Teste final: seguir a conta a partir de uma instância Mastodon que você não controla.

## Relacionados

- `/.well-known/host-meta` (RFC 6415): mecanismo anterior, ainda consultado por alguns softwares.
- `/.well-known/nodeinfo`: metadados do servidor do fediverso (software, versão, uso).

## Referências

- RFC 7033 — https://www.rfc-editor.org/rfc/rfc7033
- webfinger.net — https://webfinger.net
- Mastodon, WebFinger — https://docs.joinmastodon.org/spec/webfinger/

Última verificação: outubro de 2026.

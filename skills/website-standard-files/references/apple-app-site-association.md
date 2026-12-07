# `/.well-known/apple-app-site-association` (AASA)

> Liga o domínio a apps da Apple: Universal Links, compartilhamento de senhas/passkeys (webcredentials) e App Clips.

- **Definido por:** Apple — Associated Domains. Especificação proprietária.
- **Status (out/2026):** obrigatório para Universal Links e webcredentials em iOS, iPadOS, macOS, watchOS e visionOS.
- **Quem consome:** sistemas da Apple, por meio da CDN da Apple (`app-site-association.cdn-apple.com`), que busca o arquivo do seu servidor e o entrega aos aparelhos.

## Regras

- Caminho: `https://{host}/.well-known/apple-app-site-association`, **sem extensão `.json`**.
- Servir com `Content-Type: application/json`, via HTTPS com certificado válido, **sem redirecionamentos**.
- Cada host listado no entitlement do app (`applinks:example.com`, `applinks:www.example.com`) precisa servir o seu arquivo.
- O arquivo não precisa ser assinado (desde iOS 9).
- Mantenha o arquivo pequeno (a Apple documenta limite de 128 KB).
- Como a leitura passa pela CDN da Apple, o servidor precisa ser acessível publicamente por ela; mudanças podem levar algum tempo para propagar. Para testes, o modo desenvolvedor (`applinks:example.com?mode=developer`) busca direto do servidor.

## Formato

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["ABCDE12345.com.example.app"],
        "components": [
          { "/": "/conta/*", "exclude": true },
          { "/": "/produtos/*", "comment": "Abre páginas de produto no app" },
          { "/": "/promo", "?": { "cupom": "?*" } }
        ]
      }
    ]
  },
  "webcredentials": {
    "apps": ["ABCDE12345.com.example.app"]
  },
  "appclips": {
    "apps": ["ABCDE12345.com.example.app.Clip"]
  }
}
```

- `appIDs`: `{Team ID}.{bundle identifier}`.
- `components` (iOS 13+) substituiu o antigo array `paths`; aceita `/` (caminho), `?` (query), `#` (fragmento), `exclude` e `comment`. A ordem importa: a primeira regra que casar vence.

## Erros comuns

- Servir com extensão `.json` ou como `application/octet-stream`.
- Redirecionar (inclusive `http` → `https` ou apex → `www`).
- WAF/proteção anti-bot bloqueando a CDN da Apple.
- Team ID errado ou bundle ID de outro ambiente.

## Como validar

```bash
curl -sI https://example.com/.well-known/apple-app-site-association   # 200, application/json, sem 3xx
curl -s  https://app-site-association.cdn-apple.com/a/v1/example.com  # o que a CDN da Apple está vendo
```

## Referências

- Apple, Supporting associated domains — https://developer.apple.com/documentation/xcode/supporting-associated-domains
- Apple, Universal Links — https://developer.apple.com/documentation/xcode/allowing-apps-and-websites-to-link-to-your-content
- Contraparte Android — ver `assetlinks-json.md`

Última verificação: outubro de 2026.

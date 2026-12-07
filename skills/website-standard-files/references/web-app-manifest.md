# Web App Manifest (`manifest.webmanifest`)

> Arquivo JSON com metadados que tornam o site instalável como aplicativo (PWA): nome, ícones, cores, URL inicial e modo de exibição.

- **Caminho:** livre (comum: `/manifest.webmanifest` ou `/site.webmanifest`), declarado no HTML com `<link rel="manifest" href="/manifest.webmanifest">`.
- **Definido por:** W3C, Web Applications Working Group — "Web Application Manifest".
- **Status (out/2026):** especificação em evolução, implementada por todos os navegadores principais.
- **Quem consome:** navegadores (instalação, tela inicial, splash screen), lojas que aceitam PWA, Lighthouse.
- **Media type:** `application/manifest+json`.

## Membros principais

| Membro | Função |
|---|---|
| `name` / `short_name` | Nome completo e nome curto (tela inicial) |
| `id` | Identidade estável do app (recomendado; evita "dois apps" ao mudar start_url) |
| `start_url` | URL aberta ao iniciar o app |
| `scope` | Conjunto de URLs considerado "dentro do app" |
| `display` | `fullscreen`, `standalone`, `minimal-ui` ou `browser` |
| `display_override` | Lista de modos preferidos, incluindo `window-controls-overlay` e `tabbed` |
| `icons` | Lista de ícones com `src`, `sizes`, `type` e `purpose` (`any`, `maskable`, `monochrome`) |
| `theme_color` / `background_color` | Cor da barra/título e do splash |
| `description`, `categories`, `screenshots` | Usados em diálogos de instalação mais ricos |
| `shortcuts` | Atalhos no ícone do app |
| `share_target`, `file_handlers`, `protocol_handlers` | Integração com o sistema (especificações complementares) |

A especificação não oferece API para "instalar"; o manifesto funciona como sinal de instalabilidade, e cada navegador decide.

## Critérios práticos de instalação (Chrome)

Mudam com o tempo; confira a documentação atual. Em linhas gerais: HTTPS; manifesto com `name` ou `short_name`; ícones de 192 px e 512 px; `start_url`; `display` em `fullscreen`, `standalone`, `minimal-ui` ou `window-controls-overlay`; `prefer_related_applications` ausente ou `false`. O Chrome deixou de exigir service worker com fetch handler para instalabilidade.

## Exemplo

```json
{
  "id": "/",
  "name": "Loja Exemplo",
  "short_name": "Exemplo",
  "description": "Compras rápidas da Loja Exemplo",
  "start_url": "/?origem=pwa",
  "scope": "/",
  "display": "standalone",
  "theme_color": "#0b5fff",
  "background_color": "#ffffff",
  "lang": "pt-BR",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

## Erros comuns

- Ícone `maskable` sem área de segurança (o sistema corta as bordas).
- Usar o mesmo arquivo como `any` e `maskable` quando o desenho não serve aos dois.
- Mudar `start_url` sem definir `id`, criando instalações duplicadas.
- Manifesto em outra origem sem CORS ou sem `crossorigin` no `<link>` quando precisa de credenciais.

## Como validar

- DevTools do Chrome → Application → Manifest (mostra erros e avisos de instalabilidade).
- Lighthouse.

## Referências

- Especificação — https://www.w3.org/TR/appmanifest/
- MDN — https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest
- Critérios de instalação (web.dev) — https://web.dev/articles/install-criteria

Última verificação: outubro de 2026.

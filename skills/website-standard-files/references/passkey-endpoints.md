# `/.well-known/passkey-endpoints`

> Documento JSON que informa onde o usuário cria e gerencia passkeys no site.

- **Caminho:** `https://{RP ID}/.well-known/passkey-endpoints`, onde RP ID é o identificador de Relying Party usado no WebAuthn (normalmente o domínio registrável).
- **Definido por:** W3C, Web Application Security Working Group — "A Well-Known URL for Relying Party Passkey Endpoints".
- **Status (out/2026):** Working Draft (publicado em agosto de 2025).
- **Quem consome:** clientes WebAuthn e gerenciadores de credenciais, para oferecer "transformar esta senha em passkey" ou levar o usuário à página de gestão. O ASP.NET Core Identity da Microsoft já gera esse documento nativamente.

## Regras

- Relying Parties que queiram anunciar suporte a passkeys **devem** hospedar um JSON nesse caminho, via HTTPS.
- `Content-Type: application/json`.

## Campos

| Campo | Significado |
|---|---|
| `enroll` | URL da página onde o usuário cria uma nova passkey |
| `manage` | URL da página onde o usuário gerencia passkeys existentes |

Ambos são opcionais individualmente; publique os que existirem. Membros desconhecidos devem ser ignorados.

## Exemplo

```json
{
  "enroll": "https://example.com/conta/passkeys/criar",
  "manage": "https://example.com/conta/passkeys"
}
```

## Erros comuns

- Publicar no subdomínio errado (deve ser no RP ID, não necessariamente no host do app).
- Apontar `enroll` para uma página que exige navegação adicional; o ideal é cair direto no fluxo de criação (após login, se necessário).

## Como validar

```bash
curl -s https://example.com/.well-known/passkey-endpoints | jq .
```

## Referências

- Especificação — https://www.w3.org/TR/passkey-endpoints/
- Editor's draft — https://w3c.github.io/webappsec-passkey-endpoints/
- WebAuthn — https://www.w3.org/TR/webauthn-3/

Última verificação: outubro de 2026.

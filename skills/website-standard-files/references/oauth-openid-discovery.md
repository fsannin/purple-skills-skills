# Descoberta OAuth / OpenID Connect

Cobre três arquivos que trabalham juntos:

| Caminho | Quem publica | Padrão |
|---|---|---|
| `/.well-known/openid-configuration` | Provedor OpenID Connect (servidor de autorização) | OpenID Connect Discovery 1.0 (OpenID Foundation) |
| `/.well-known/oauth-authorization-server` | Servidor de autorização OAuth 2.0 | IETF RFC 8414 (2018) |
| `/.well-known/oauth-protected-resource` | Recurso protegido (API, servidor MCP) | IETF RFC 9728 (2025) |

- **Status (out/2026):** Padrão (todos).
- **Quem consome:** bibliotecas OAuth/OIDC, SDKs de login, gateways de API e — desde a especificação MCP de 2025-06-18 — clientes MCP.

## Para que serve

Permitem configuração zero: a partir de um único URL (o *issuer* ou o recurso), o cliente descobre endpoints de autorização, token, chaves públicas (JWKS), escopos e métodos suportados.

- `oauth-protected-resource` responde "quais servidores de autorização emitem tokens aceitos por esta API?".
- `oauth-authorization-server` e `openid-configuration` respondem "onde ficam os endpoints deste servidor de autorização e o que ele suporta?".

## Construção do caminho

- **OIDC:** `{issuer}/.well-known/openid-configuration` (o sufixo é **anexado** ao issuer, mesmo que tenha caminho). Ex.: `https://login.example.com/tenant-a/.well-known/openid-configuration`.
- **RFC 8414:** o well-known é **inserido** entre o host e o caminho do issuer. Ex.: `https://login.example.com/.well-known/oauth-authorization-server/tenant-a`.
- **RFC 9728:** mesma regra de inserção. Para um recurso em `https://mcp.example.com/mcp`: `https://mcp.example.com/.well-known/oauth-protected-resource/mcp`.

## Campos principais

**OpenID Connect Discovery (`openid-configuration`)** — obrigatórios: `issuer`, `authorization_endpoint`, `token_endpoint` (salvo se só usar fluxo implícito), `jwks_uri`, `response_types_supported`, `subject_types_supported`, `id_token_signing_alg_values_supported`. Recomendados: `userinfo_endpoint`, `registration_endpoint`, `scopes_supported`, `claims_supported`.

**RFC 8414 (`oauth-authorization-server`)** — obrigatórios: `issuer`, `authorization_endpoint` (salvo se nenhum grant o usar), `token_endpoint` (salvo se só implícito), `response_types_supported`. Comuns: `jwks_uri`, `registration_endpoint`, `scopes_supported`, `grant_types_supported`, `code_challenge_methods_supported` (anuncie `S256` para PKCE).

**RFC 9728 (`oauth-protected-resource`)** — obrigatório: `resource` (o identificador do recurso, igual à URL usada pelo cliente). Comuns: `authorization_servers` (lista de issuers aceitos), `jwks_uri`, `scopes_supported`, `bearer_methods_supported`, `resource_documentation`.

## Regras de segurança

- O valor `issuer` no documento obtido deve ser **exatamente igual** ao issuer usado para montar a URL. Divergência = rejeitar.
- O valor `resource` no RFC 9728 deve corresponder ao recurso consultado.
- Servir como `application/json` via HTTPS. Clientes executados em navegador precisam de CORS.
- Só publique `oauth-protected-resource` se você realmente tem um recurso protegido por token. API pública sem autenticação não tem o que anunciar.

## O fluxo exigido pelo MCP

Pela especificação de autorização do MCP: servidores MCP **devem** implementar o RFC 9728 e clientes **devem** usá-lo; servidores de autorização devem oferecer ao menos um entre RFC 8414 e OIDC Discovery, e clientes devem suportar ambos. Também exige PKCE (S256) e resource indicators (RFC 8707).

1. Cliente chama o servidor MCP sem token e recebe `401` com:
   `WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource/mcp"`
2. Sem esse cabeçalho, o cliente tenta o well-known com o caminho inserido e depois o da raiz.
3. Lê `authorization_servers`, escolhe um issuer e busca primeiro o metadado RFC 8414, depois o OIDC.
4. Executa authorization code + PKCE com o parâmetro `resource`.

## Exemplo — recurso protegido

```json
{
  "resource": "https://mcp.example.com/mcp",
  "authorization_servers": ["https://login.example.com"],
  "scopes_supported": ["tools:read", "tools:write"],
  "bearer_methods_supported": ["header"],
  "resource_documentation": "https://example.com/docs/mcp"
}
```

## Erros comuns

- Confundir o documento do recurso (RFC 9728) com o do servidor de autorização.
- Issuer com barra final diferente da usada na configuração (`https://login.example.com` ≠ `https://login.example.com/`).
- Montar o caminho RFC 8414 "anexando" em vez de "inserindo".

## Como validar

```bash
curl -s https://login.example.com/.well-known/openid-configuration | jq '.issuer, .jwks_uri'
curl -s https://login.example.com/.well-known/oauth-authorization-server | jq .
curl -s https://mcp.example.com/.well-known/oauth-protected-resource | jq .
curl -sI https://mcp.example.com/mcp | grep -i www-authenticate
```

## Referências

- OpenID Connect Discovery 1.0 — https://openid.net/specs/openid-connect-discovery-1_0.html
- RFC 8414 — https://www.rfc-editor.org/rfc/rfc8414
- RFC 9728 — https://www.rfc-editor.org/rfc/rfc9728
- RFC 8707 (resource indicators) — https://www.rfc-editor.org/rfc/rfc8707
- MCP, autorização — https://modelcontextprotocol.io/specification/latest/basic/authorization

Última verificação: outubro de 2026.

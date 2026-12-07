# MCP Server Card

> Documento JSON que descreveria um servidor MCP (nome, versão, endpoint, transporte, autenticação) **antes** de o cliente se conectar, permitindo descoberta automática.

- **Definido por:** projeto Model Context Protocol (MCP). Proposta atual **SEP-2127** (sucessora da SEP-1649), conduzida por um Server Card Working Group criado em março de 2026.
- **Status (out/2026):** **Draft. O caminho e o formato ainda não estão definidos.** Adoção abaixo de 0,01% dos sites.

## Por que não tratar como padrão

As fontes divergem e mudaram ao longo de 2026:

| Proposta / fonte | Caminho |
|---|---|
| SEP-1649 (original) | `/.well-known/mcp.json` |
| Drafts e guias de terceiros | `/.well-known/mcp/server-card.json` ou `/.well-known/mcp-server-card` |
| SEP-2127 (texto do PR) | `/.well-known/mcp/server-cards.json` |
| Draft de meados de 2026 | `<endpoint MCP>/server-card`, com um catálogo no nível do site e rejeitando `/.well-known/` para o cartão |
| Extensão experimental (catálogo) | `/.well-known/mcp/catalog.json` listando cartões com media type `application/mcp-server+json` |

A SEP-2127 está marcada como Draft (criada em 21/01/2026); alegações de que teria sido "ratificada em novembro de 2025" não se sustentam.

## Diretrizes enquanto não estabiliza

- Não prometa ao usuário que um caminho específico será lido por clientes MCP.
- Se quiser publicar, sirva o mesmo conteúdo em mais de um caminho (há implementações que fazem isso) e mantenha-o derivado do `server.json` do registro MCP, que é a base pretendida pelo grupo.
- A parte que **já é padrão** no MCP é a autenticação: servidores MCP remotos com OAuth devem publicar `oauth-protected-resource` (ver `oauth-openid-discovery.md`).
- Para "cartão de agente" estável hoje, o equivalente maduro é o Agent Card do A2A (ver `a2a-agent-card.md`); algumas organizações usam o Agent Card para anunciar um endpoint MCP.
- Remova `/.well-known/ai-plugin.json` (era dos plugins do ChatGPT, descontinuado).

## Exemplo ilustrativo (formato não final)

```json
{
  "name": "com.example/loja-mcp",
  "description": "Servidor MCP da API da Loja Exemplo",
  "version": "2.1.0",
  "remotes": [
    { "type": "streamable-http", "url": "https://example.com/mcp" }
  ]
}
```

## Como acompanhar

- Grupo de trabalho — https://modelcontextprotocol.io/community/working-groups/server-card
- SEP-2127 — https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2127
- Extensão experimental — https://github.com/modelcontextprotocol/experimental-ext-server-card

Última verificação: outubro de 2026. Reverifique sempre antes de implementar.

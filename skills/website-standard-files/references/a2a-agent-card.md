# `/.well-known/agent-card.json` — Agent Card do protocolo A2A

> Documento JSON que funciona como "cartão de visita" de um agente: quem é, o que sabe fazer (skills), onde conversar com ele e como se autenticar.

- **Definido por:** protocolo Agent2Agent (A2A), criado pelo Google e doado à Linux Foundation. Versão **1.0.0**.
- **Status (out/2026):** padrão do protocolo. Adoção pequena e crescente; muitos cartões publicados descrevem servidores MCP em vez de agentes A2A puros.
- **Caminho:** `https://{domínio}/.well-known/agent-card.json` (segue o RFC 8615).
- **Caminho legado:** `/.well-known/agent.json` (antes da versão 0.3). Clientes 1.0 não procuram mais ali; quem ainda está no caminho antigo deve publicar também no novo.

## Campos (A2A 1.0)

Obrigatórios segundo a especificação:

| Campo | Conteúdo |
|---|---|
| `name` | Nome legível do agente |
| `description` | O que o agente faz |
| `version` | Versão do agente (SemVer) |
| `supportedInterfaces` | Lista de interfaces de transporte, cada uma com URL, binding de protocolo e versão do protocolo |
| `capabilities` | Recursos opcionais suportados (streaming, notificações push, cartão estendido) |
| `skills` | Lista de habilidades, cada uma com id, nome, descrição e tags |

Frequentes/opcionais: `provider` (organização), `iconUrl`, `documentationUrl`, `defaultInputModes`, `defaultOutputModes` (media types), `securitySchemes` e `securityRequirements` (como autenticar), `signatures` (assinaturas JWS, RFC 7515, calculadas sobre o próprio cartão).

**Mudança na 1.0:** `protocolVersion` e `url` saíram da raiz e foram para dentro de cada interface; `supportedInterfaces` substituiu os antigos `url`, `preferredTransport` e `additionalInterfaces`.

## Exemplo (confira os nomes exatos no schema oficial; `securitySchemes` omitido por brevidade)

```json
{
  "name": "Agente de Pedidos",
  "description": "Consulta e altera pedidos da Loja Exemplo.",
  "version": "1.2.0",
  "provider": { "organization": "Loja Exemplo", "url": "https://example.com" },
  "supportedInterfaces": [
    {
      "url": "https://agent.example.com/a2a",
      "protocolBinding": "JSONRPC",
      "protocolVersion": "1.0"
    }
  ],
  "capabilities": { "streaming": true, "pushNotifications": false },
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/plain", "application/json"],
  "skills": [
    {
      "id": "status-pedido",
      "name": "Status do pedido",
      "description": "Informa o status e o rastreio de um pedido.",
      "tags": ["pedidos", "rastreio"]
    }
  ]
}
```

## Regras e boas práticas

- Servir como `application/json` via HTTPS (TLS é exigido).
- O cartão público deve conter só o que pode ser público; detalhes adicionais vão no **Extended Agent Card**, obtido após autenticação (declarar em `capabilities`).
- Clientes negociam versão com o cabeçalho `A2A-Version`.
- Descreva skills de forma precisa e com escopo claro; elas são o que outros agentes usam para decidir delegar.
- Se o endpoint exigir autenticação, combine com `oauth-protected-resource` (ver `oauth-openid-discovery.md`).

## Erros comuns

- Publicar só no caminho legado `agent.json`.
- Usar nomes de campos da 0.x (`url` na raiz, `preferredTransport`) num cartão declarado como 1.0.
- Declarar skills ou endpoints que não existem.

## Como validar

```bash
curl -s https://example.com/.well-known/agent-card.json | jq '.name, .version, .supportedInterfaces'
```

## Referências

- Especificação — https://a2a-protocol.org/latest/specification/
- Descoberta de agentes — https://a2a-protocol.org/latest/topics/agent-discovery/
- Schema JSON — https://a2a-protocol.org/latest/spec/a2a.json

Última verificação: outubro de 2026.

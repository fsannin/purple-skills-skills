# Arquivos legados e obsoletos

> Arquivos de tecnologias descontinuadas. Em auditorias, recomende remover; deixá-los pode confundir ferramentas modernas ou revelar informações desnecessárias.

| Arquivo | Origem | Situação | Ação |
|---|---|---|---|
| `/.well-known/ai-plugin.json` | Plugins do ChatGPT (OpenAI, 2023) | Sistema de plugins descontinuado em 2024 | Remover. Para descoberta de agentes, ver `a2a-agent-card.md` e `mcp-server-card.md` |
| `/crossdomain.xml` | Adobe Flash (e Adobe Reader) | Flash encerrado em 2020 | Remover. Uma política permissiva (`<allow-access-from domain="*"/>`) era risco de segurança |
| `/clientaccesspolicy.xml` | Microsoft Silverlight | Silverlight encerrado em 2021 | Remover |
| `/browserconfig.xml` | Blocos "live tiles" do Windows / IE11 / Edge legado (meta `msapplication-config`) | Sem uso em navegadores atuais | Remover, junto com metas `msapplication-*` |
| `/w3c/p3p.xml` e cabeçalho `P3P` | W3C Platform for Privacy Preferences | W3C declarou obsoleto em 2018 | Remover |
| `/.well-known/dnt-policy.txt` e `/.well-known/dnt` | Do Not Track (EFF / W3C Tracking Protection) | DNT abandonado; navegadores removeram ou desencorajam | Remover; o sucessor é o GPC (ver `gpc-json.md`) |
| `Noindex:` no robots.txt | Extensão não oficial | Google deixou de suportar em 2019 | Usar meta robots ou `X-Robots-Tag` |
| `ai.txt` da Spawning | Iniciativa privada (2023) | Sem adoção relevante | Ver `ai-txt.md` |

## Observações

- `humans.txt` não é obsoleto, apenas informal (ver `humans-txt.md`).
- `host-meta` (RFC 6415) ainda é consultado por alguns softwares do fediverso; não remova se o servidor ActivityPub o gerar.
- Antes de remover qualquer arquivo, verifique logs de acesso: se algum sistema interno ainda o lê, migre primeiro.

Última verificação: outubro de 2026.

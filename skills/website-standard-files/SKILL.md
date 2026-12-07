---
name: website-standard-files
description: Referência dos arquivos-padrão que sites publicam para robôs, navegadores, apps, anúncios e agentes de IA — robots.txt, sitemap.xml, llms.txt, security.txt, ads.txt, app-ads.txt, sellers.json, manifest.webmanifest, favicons, chave IndexNow e a pasta /.well-known/ (change-password, passkey-endpoints, openid-configuration, oauth-protected-resource, web-identity, acme-challenge, mta-sts.txt, assetlinks.json, apple-app-site-association, webfinger, gpc.json, agent-card.json, MCP server card, ai.txt),
metadata:
  title: Arquivos de padronização de sites
  tags: webdesign
---

# Arquivos-padrão de sites

Esses arquivos são lidos por software, não por pessoas. Cada um tem um dono (IETF, W3C, consórcio da indústria, empresa ou comunidade) e regras próprias. Um detalhe errado — código HTTP, Content-Type, redirecionamento, extensão do arquivo, caminho — costuma fazer o arquivo ser ignorado em silêncio, sem nenhum erro visível. Por isso vale ler a referência antes de escrever ou opinar.

## Como usar esta skill

1. Localize o arquivo na tabela de índice abaixo. A coluna "Referência" diz qual `.md` em `references/` contém o padrão completo: regras obrigatórias, campos, limites, exemplos, erros comuns, comandos de validação e links oficiais.
2. Leia **apenas** as referências necessárias para a tarefa. Não carregue todas de uma vez.
3. Para auditar ou montar um site inteiro, use a seção "Kit por tipo de site" para decidir quais referências abrir.
4. Diferencie sempre o grau de oficialidade ao responder ao usuário. "Padrão" (RFC, especificação W3C adotada) não é o mesmo que "proposta" de uma empresa ou comunidade, mesmo que ambos sejam um `.txt` na raiz.
5. A camada de IA muda rápido. Os status foram verificados em **outubro de 2026**. Se houver busca na web disponível, confirme o status atual antes de afirmar que algo de IA é "padrão" ou "suportado por X".

Legenda de status: **Padrão** = RFC ou especificação publicada e amplamente implementada; **Draft** = em processo de padronização; **De fato** = sem órgão formal, mas universal; **Proposta** = iniciativa de empresa ou comunidade com adoção parcial; **Obsoleto** = pode remover.

## Índice

### Base

| Arquivo / caminho | Para que serve | Definido por — status | Referência |
|---|---|---|---|
| `/.well-known/` (prefixo) | Pasta reservada para arquivos de descoberta; todo nome novo precisa ser registrado no IANA | IETF RFC 8615 — Padrão | `references/well-known-rfc8615.md` |

### Rastreamento e indexação

| Arquivo / caminho | Para que serve | Definido por — status | Referência |
|---|---|---|---|
| `/robots.txt` | Diz a crawlers quais caminhos podem rastrear; também carrega `Sitemap:` e as extensões de IA | IETF RFC 9309 — Padrão | `references/robots-txt.md` |
| `/sitemap.xml` | Lista as URLs canônicas que o site quer indexadas | sitemaps.org — De fato | `references/sitemap-xml.md` |
| `/{chave}.txt` | Prova de posse para avisar Bing, Yandex, Naver etc. sobre URLs alteradas (IndexNow) | IndexNow — Proposta aberta, sem Google | `references/indexnow.md` |

### Segurança, contas e identidade

| Arquivo / caminho | Para que serve | Definido por — status | Referência |
|---|---|---|---|
| `/.well-known/security.txt` | Contato para pesquisadores reportarem vulnerabilidades | IETF RFC 9116 — Padrão | `references/security-txt.md` |
| `/.well-known/change-password` | Redireciona gerenciadores de senha à página de troca de senha | W3C — Draft amplamente implementado | `references/change-password.md` |
| `/.well-known/passkey-endpoints` | Aponta onde criar e gerenciar passkeys | W3C — Draft | `references/passkey-endpoints.md` |
| `/.well-known/openid-configuration`, `oauth-authorization-server`, `oauth-protected-resource` | Descoberta automática de login OIDC/OAuth e de APIs protegidas (exigido pelo MCP) | OpenID Foundation; IETF RFC 8414 e RFC 9728 — Padrão | `references/oauth-openid-discovery.md` |
| `/.well-known/web-identity` | Identifica provedores de login federado no FedCM (login sem cookies de terceiros) | W3C FedCM — Draft, ativo em navegadores Chromium | `references/fedcm-web-identity.md` |
| `/.well-known/acme-challenge/{token}` | Validação de domínio para emissão de certificados TLS (Let's Encrypt) | IETF RFC 8555 — Padrão | `references/acme-challenge.md` |
| `https://mta-sts.{domínio}/.well-known/mta-sts.txt` | Obriga servidores de e-mail a usar TLS ao entregar mensagens ao domínio | IETF RFC 8461 — Padrão | `references/mta-sts.md` |

### Apps, ícones e redes sociais

| Arquivo / caminho | Para que serve | Definido por — status | Referência |
|---|---|---|---|
| `manifest.webmanifest` (via `<link rel="manifest">`) | Torna o site instalável como app (PWA): nome, ícones, cores, modo de exibição | W3C — especificação em evolução, universal | `references/web-app-manifest.md` |
| `/favicon.ico`, `favicon.svg`, `apple-touch-icon.png` | Ícones de aba, favoritos, tela inicial e resultados de busca | Convenções de navegadores e Google — De fato | `references/favicons.md` |
| `/.well-known/assetlinks.json` | Liga o domínio a apps Android (App Links, compartilhamento de credenciais) | Google — Proprietário, obrigatório para apps | `references/assetlinks-json.md` |
| `/.well-known/apple-app-site-association` | Liga o domínio a apps iOS (Universal Links, webcredentials, App Clips) | Apple — Proprietário, obrigatório para apps | `references/apple-app-site-association.md` |
| `/.well-known/webfinger` | Descoberta de contas `acct:usuario@dominio`; base do Mastodon/ActivityPub | IETF RFC 7033 — Padrão | `references/webfinger.md` |

### Publicidade e privacidade

| Arquivo / caminho | Para que serve | Definido por — status | Referência |
|---|---|---|---|
| `/ads.txt`, `/app-ads.txt` | Declara quem está autorizado a vender o inventário de anúncios (antifraude) | IAB Tech Lab — Padrão da indústria (v1.1) | `references/ads-txt.md` |
| `/sellers.json` (no domínio da plataforma de venda) | SSPs/exchanges declaram as contas que representam | IAB Tech Lab — Padrão da indústria | `references/sellers-json.md` |
| `/.well-known/gpc.json` | Declara se o site respeita o sinal Global Privacy Control (opt-out de venda de dados) | W3C Privacy WG — Draft, com força legal em estados dos EUA | `references/gpc-json.md` |

### Inteligência artificial

| Arquivo / caminho | Para que serve | Definido por — status | Referência |
|---|---|---|---|
| `Content-Usage:` no robots.txt e cabeçalho HTTP | Preferências de uso por IA (treino, uso em IA, busca) | IETF AIPREF — Draft (candidato a padrão oficial) | `references/aipref-content-usage.md` |
| `Content-Signal:` no robots.txt | Sinais `search` / `ai-input` / `ai-train` (+ `use` experimental) | Cloudflare — Proposta aberta com uso massivo | `references/content-signals.md` |
| `License:` no robots.txt + documento XML RSL | Termos de licenciamento e cobrança legíveis por máquina | RSL Collective — v1.0 independente | `references/rsl.md` |
| `/llms.txt`, `/llms-full.txt` | Mapa em Markdown do conteúdo mais útil para LLMs e agentes | Comunidade (llmstxt.org) — Proposta | `references/llms-txt.md` |
| `ai.txt` | Arquivo único de políticas de IA, licenciamento e atribuição | IETF — Draft individual (sem grupo) | `references/ai-txt.md` |
| `/.well-known/agent-card.json` | "Cartão de visita" de um agente A2A: capacidades, skills, endpoint, autenticação | Linux Foundation (A2A 1.0) — Padrão do protocolo | `references/a2a-agent-card.md` |
| MCP Server Card (caminho ainda indefinido) | Descreve um servidor MCP antes da conexão | Projeto MCP — Draft (SEP-2127), não implantar como definitivo | `references/mcp-server-card.md` |

### Informais e obsoletos

| Arquivo / caminho | Para que serve | Definido por — status | Referência |
|---|---|---|---|
| `/humans.txt` | Créditos da equipe, para pessoas | humanstxt.org — Informal | `references/humans-txt.md` |
| `ai-plugin.json`, `crossdomain.xml`, `clientaccesspolicy.xml`, `browserconfig.xml`, P3P, `dnt-policy.txt` | Tecnologias descontinuadas | Vários — Obsoleto | `references/legados-obsoletos.md` |

## Regras transversais

Estas armadilhas aparecem em quase todos os arquivos; a referência de cada um diz qual se aplica.

- **HTTPS e certificado válido.** Praticamente todo consumidor moderno exige. A exceção notável é o desafio HTTP-01 do ACME, que começa na porta 80.
- **Redirecionamento: cada padrão tem sua regra.** Alguns proíbem (assetlinks.json, apple-app-site-association, mta-sts.txt, web-identity), um exige (change-password), outros toleram com limites (robots.txt, ads.txt, ACME). Nunca presuma.
- **Content-Type correto.** Erros típicos: servir JSON como `text/plain`, o AASA sem extensão como `application/octet-stream`, o security.txt como `text/html`.
- **Pastas com ponto bloqueadas.** Muitas configurações de nginx/Apache negam qualquer caminho começando com ponto (`location ~ /\. { deny all; }`), o que derruba toda a `/.well-known/`. Abra uma exceção explícita.
- **Soft 404.** Servidores que respondem 200 para caminhos inexistentes enganam a detecção de change-password, gpc.json, llms.txt e outros. Garanta 404 real para o que não existe.
- **Um arquivo por host.** `www.exemplo.com` e `exemplo.com` (e cada subdomínio) são origens diferentes; a maioria dos padrões não herda do domínio pai.
- **Não bloqueie os próprios robôs que precisam ler o arquivo.** Regras de WAF, proteção anti-bot ou robots.txt podem impedir a leitura de assetlinks.json, AASA, ads.txt ou do próprio robots.txt (um 5xx no robots.txt equivale a "bloqueio total").
- **Preferência não é controle de acesso.** robots.txt, Content-Usage, Content-Signal, llms.txt e RSL dependem da boa-fé de quem lê. Para impedir acesso de fato, use autenticação, WAF ou bloqueio por IP/assinatura de bot.

## Kit por tipo de site

Use isto para decidir quais referências carregar numa auditoria ou implantação.

- **Qualquer site público:** robots-txt, sitemap-xml, security-txt, favicons. Recomendado: web-app-manifest.
- **Site com contas de usuário:** + change-password; + passkey-endpoints se oferecer passkeys.
- **Site com app Android/iOS:** + assetlinks-json, apple-app-site-association.
- **Site monetizado com anúncios programáticos:** + ads-txt (app-ads.txt se houver app). Plataformas de venda: sellers-json.
- **Site que coleta dados de usuários nos EUA:** + gpc-json.
- **Publisher preocupado com IA:** decisões de user-agent em robots-txt + content-signals e/ou aipref-content-usage; + rsl se quiser licenciar ou cobrar.
- **Documentação técnica, SaaS, ferramentas para desenvolvedores:** + llms-txt.
- **API ou servidor MCP com OAuth:** + oauth-openid-discovery (protected resource + servidor de autorização).
- **Provedor de identidade ("Entrar com..."):** + oauth-openid-discovery, fedcm-web-identity.
- **Domínio que recebe e-mail:** + mta-sts.
- **Certificados automáticos:** acme-challenge (para diagnosticar falhas de emissão).
- **Presença no fediverso com domínio próprio:** + webfinger.
- **Expõe um agente A2A:** + a2a-agent-card. Servidor MCP público: ler mcp-server-card, mas tratar como experimental.

## Auditoria rápida

Para um panorama inicial, rode o laço abaixo e depois abra a referência de cada arquivo que vier com status, tipo ou redirecionamento inesperado.

```bash
SITE=https://example.com
for p in robots.txt sitemap.xml favicon.ico llms.txt llms-full.txt ads.txt app-ads.txt humans.txt \
  .well-known/security.txt .well-known/change-password .well-known/passkey-endpoints \
  .well-known/gpc.json .well-known/assetlinks.json .well-known/apple-app-site-association \
  .well-known/openid-configuration .well-known/oauth-authorization-server \
  .well-known/oauth-protected-resource .well-known/webfinger .well-known/agent-card.json \
  .well-known/agent.json .well-known/ai-plugin.json; do
  printf '%-48s ' "/$p"
  curl -s -o /dev/null -w '%{http_code}  %{content_type}  %{redirect_url}\n' "$SITE/$p"
done
# Teste de soft 404: deve responder 404
curl -s -o /dev/null -w '%{http_code}\n' "$SITE/.well-known/caminho-que-nao-existe-$(date +%s)"
# MTA-STS fica em subdomínio próprio
curl -s "https://mta-sts.${SITE#https://}/.well-known/mta-sts.txt"
```

## Outros well-known não detalhados aqui

O registro oficial completo está em https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml. Alguns que podem aparecer: `nodeinfo` (metadados de servidores do fediverso), `host-meta` (RFC 6415, antecessor do WebFinger), `tdmrep.json` (TDM Reservation Protocol, W3C Community Group, reserva de mineração de texto e dados na UE), `traffic-advice` (controle de tráfego do proxy de pré-carregamento privado do Chrome), `did.json` (identificadores descentralizados did:web), `nostr.json` (verificação NIP-05 do Nostr), `atproto-did` (verificação de handle do Bluesky) e `apple-developer-merchantid-domain-association` (Apple Pay na web). Se o usuário pedir um desses, pesquise a especificação atual antes de responder.

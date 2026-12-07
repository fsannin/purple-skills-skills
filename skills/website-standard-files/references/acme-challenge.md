# `/.well-known/acme-challenge/{token}` — ACME HTTP-01

> Arquivo temporário usado por autoridades certificadoras (como a Let's Encrypt) para comprovar que você controla o domínio antes de emitir um certificado TLS.

- **Definido por:** IETF — RFC 8555 (ACME, 2019). O desafio TLS-ALPN-01 está no RFC 8737.
- **Status (out/2026):** Padrão.
- **Quem consome:** Let's Encrypt, ZeroSSL, Google Trust Services e outras CAs com ACME; clientes como Certbot, acme.sh, Caddy, Traefik, cert-manager.

## Como funciona

1. A CA entrega um token ao cliente ACME.
2. O cliente publica `http://{domínio}/.well-known/acme-challenge/{token}`.
3. O corpo da resposta é a *key authorization*: `{token}.{thumbprint base64url da chave da conta}` (RFC 7638).
4. A CA busca o arquivo, possivelmente várias vezes e de vários pontos da internet (validação multi-perspectiva), e emite o certificado.

O arquivo é efêmero: o cliente cria e apaga. Você normalmente só precisa garantir que o caminho esteja acessível.

## Regras (Let's Encrypt)

- A validação HTTP-01 **começa sempre na porta 80**.
- Redirecionamentos são seguidos até **10 níveis**, apenas para `http:` ou `https:` e apenas para as portas **80 ou 443**. Redirecionar HTTP→HTTPS é permitido.
- HTTP-01 **não** emite certificados curinga (`*.example.com`); para isso use DNS-01 (registro TXT em `_acme-challenge.{domínio}`).

## Erros comuns

- Porta 80 fechada no firewall ou no balanceador.
- Autenticação, geobloqueio ou WAF interceptando `/.well-known/acme-challenge/` — a validação vem de vários países.
- Registro AAAA (IPv6) apontando para um servidor que não responde: a CA tende a tentar IPv6.
- Redirecionamento para porta diferente de 80/443.
- CDN armazenando em cache uma resposta 404 antiga do caminho.
- Configuração que bloqueia pastas com ponto (ver `well-known-rfc8615.md`).

## Como diagnosticar

```bash
mkdir -p /var/www/html/.well-known/acme-challenge
echo teste > /var/www/html/.well-known/acme-challenge/ping
curl -i http://example.com/.well-known/acme-challenge/ping     # deve devolver "teste"
curl -6 -i http://example.com/.well-known/acme-challenge/ping  # teste via IPv6
```

Ferramenta de diagnóstico: https://letsdebug.net

## Referências

- RFC 8555 — https://www.rfc-editor.org/rfc/rfc8555
- RFC 8737 (TLS-ALPN-01) — https://www.rfc-editor.org/rfc/rfc8737
- Let's Encrypt, tipos de desafio — https://letsencrypt.org/docs/challenge-types/

Última verificação: outubro de 2026.

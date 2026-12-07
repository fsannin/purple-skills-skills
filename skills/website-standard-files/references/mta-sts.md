# MTA-STS — `https://mta-sts.{domínio}/.well-known/mta-sts.txt` (RFC 8461)

> Declara que servidores de e-mail que entregam mensagens ao seu domínio devem usar TLS válido, impedindo ataques de downgrade.

- **Definido por:** IETF — RFC 8461 (setembro de 2018). Relatórios: TLS-RPT, RFC 8460.
- **Status (out/2026):** Padrão. O Gmail aplica MTA-STS no envio desde 2019; Microsoft 365 e outros também.
- **Quem consome:** servidores SMTP remetentes.

## Duas peças obrigatórias

**1. Registro DNS TXT** em `_mta-sts.{domínio}`:

```text
_mta-sts.example.com.  IN TXT  "v=STSv1; id=20261001T120000Z;"
```

- Deve existir **exatamente um** registro começando com `v=STSv1`; se houver mais de um válido, o remetente considera que não há política.
- O `id` (até 32 caracteres alfanuméricos) deve **mudar sempre** que a política mudar; é o que faz os remetentes buscarem a nova versão.
- Pode ser um CNAME (útil para delegar a um provedor).

**2. Arquivo de política** em `https://mta-sts.{domínio}/.well-known/mta-sts.txt` (note o subdomínio dedicado `mta-sts`):

```text
version: STSv1
mode: enforce
mx: mail.example.com
mx: *.mx.provedor.net
max_age: 1209600
```

## Regras do arquivo

- `version: STSv1` é obrigatório e vem primeiro.
- `mode`: `enforce` (recusa entregar sem TLS válido), `testing` (entrega mesmo assim e só reporta) ou `none` (desativa).
- `mx`: um por linha; cada padrão deve corresponder aos MX reais. O curinga `*` vale só para o rótulo mais à esquerda (`*.example.net` casa `a.example.net`, não `a.b.example.net`).
- `max_age`: segundos de cache da política, de 0 até 31.557.600 (um ano). Valores de semanas são comuns.
- Servir via HTTPS com certificado válido para `mta-sts.{domínio}`, `Content-Type: text/plain`.
- Os remetentes **não seguem redirecionamentos** ao buscar a política e não usam cache HTTP.

## Implantação segura

1. Configure TLS-RPT para receber relatórios: `_smtp._tls.example.com TXT "v=TLSRPTv1; rua=mailto:tls-reports@example.com"`.
2. Publique em `mode: testing` e acompanhe os relatórios.
3. Passe para `enforce` quando não houver falhas.
4. Ao trocar de provedor de e-mail, inclua os novos MX na política **antes** de mudar o DNS; em `enforce`, um MX fora da lista faz remetentes recusarem entregar.

Para desativar: publique `mode: none`, troque o `id`, espere o `max_age` antigo expirar e só então remova os registros.

## Erros comuns

- TXT publicado sem o arquivo (ou vice-versa).
- Esquecer de atualizar o `id` após mudar a política.
- Certificado do subdomínio `mta-sts` ausente ou expirado.
- `STSV1`, `mode: strict` ou outras grafias inválidas.
- Ficar eternamente em `testing`.

## Como validar

```bash
dig +short TXT _mta-sts.example.com
curl -s https://mta-sts.example.com/.well-known/mta-sts.txt
dig +short MX example.com     # compare com as linhas mx:
```

## Referências

- RFC 8461 — https://www.rfc-editor.org/rfc/rfc8461
- RFC 8460 (TLS-RPT) — https://www.rfc-editor.org/rfc/rfc8460

Última verificação: outubro de 2026.

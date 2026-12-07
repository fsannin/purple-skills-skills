# `/.well-known/security.txt` (RFC 9116)

> Diz a pesquisadores de segurança como reportar vulnerabilidades do site.

- **Caminho canônico:** `https://example.com/.well-known/security.txt`. A raiz (`/security.txt`) é localização legada; se usada, deve redirecionar para a well-known.
- **Definido por:** IETF — RFC 9116 (abril de 2022). Site do projeto: securitytxt.org.
- **Status (out/2026):** Padrão. Recomendado por agências como a CISA (EUA) e pelo governo do Reino Unido.
- **Quem consome:** pesquisadores, plataformas de bug bounty, scanners de segurança, ferramentas de divulgação coordenada.

## Regras de entrega

- **HTTPS obrigatório**, com certificado válido.
- `Content-Type: text/plain` (com `charset=utf-8`).
- Um arquivo por origem; subdomínios publicam o seu (ou apontam via `Canonical`).

## Campos

| Campo | Obrigatório | Regras |
|---|---|---|
| `Contact` | **Sim**, ao menos um | URI: `mailto:`, `tel:` ou `https://`. Pode repetir; a ordem indica preferência |
| `Expires` | **Sim**, exatamente um | Data ISO 8601 / RFC 3339. Não pode estar no passado. Recomenda-se menos de um ano no futuro |
| `Encryption` | Não | URI da chave pública (ex.: chave OpenPGP). Recomendado quando o Contact é e-mail |
| `Acknowledgments` | Não | URI da página de agradecimentos (hall of fame) |
| `Canonical` | Não | URI(s) onde este arquivo oficialmente reside; protege contra cópias |
| `Policy` | Não | URI da política de divulgação de vulnerabilidades |
| `Hiring` | Não | URI de vagas de segurança |
| `Preferred-Languages` | Não, no máximo um | Lista separada por vírgula de tags de idioma (ex.: `pt, en`) |
| `CSAF` | Não | URI do provider-metadata.json do CSAF (campo registrado depois do RFC, pelo padrão OASIS CSAF 2.0) |

- Linhas iniciadas com `#` são comentários.
- Campos desconhecidos devem ser ignorados pelos leitores.

## Exemplo

```text
Contact: mailto:security@example.com
Contact: https://example.com/seguranca/reportar
Expires: 2027-09-30T23:59:59.000Z
Encryption: https://example.com/.well-known/pgp-key.txt
Preferred-Languages: pt, en
Canonical: https://example.com/.well-known/security.txt
Policy: https://example.com/seguranca/politica
Acknowledgments: https://example.com/seguranca/agradecimentos
```

## Assinatura (opcional, recomendada)

O arquivo pode ser assinado com assinatura OpenPGP em texto claro. Nesse caso deve começar com `-----BEGIN PGP SIGNED MESSAGE-----` e não pode haver conteúdo depois da assinatura.

## Erros comuns

- Esquecer `Expires` (o arquivo fica inválido) ou deixá-lo vencer.
- `Contact` apontando para caixa que ninguém monitora — pior do que não ter o arquivo.
- Servir em `/security.txt` em vez de `/.well-known/security.txt`.
- Servir como `text/html` (páginas de erro customizadas que respondem 200).

## Como validar

```bash
curl -sI https://example.com/.well-known/security.txt    # 200 + text/plain
curl -s  https://example.com/.well-known/security.txt
```

- Validador online: https://securitytxt.org
- Biblioteca de validação em Python: `pip install sectxt` (DigitalTrustCenter)

## Referências

- RFC 9116 — https://www.rfc-editor.org/rfc/rfc9116
- securitytxt.org — https://securitytxt.org
- Registro de campos no IANA — https://www.iana.org/assignments/security-txt-fields/

Última verificação: outubro de 2026.

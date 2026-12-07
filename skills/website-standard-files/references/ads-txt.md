# `/ads.txt` e `/app-ads.txt` — Authorized Digital Sellers

> Lista pública das empresas autorizadas a vender o inventário de anúncios do site (ou do app), para combater fraude e falsificação de domínio na mídia programática.

- **Caminhos:** `https://example.com/ads.txt` (raiz do domínio). Para apps: `/app-ads.txt` no site do desenvolvedor informado na loja de apps.
- **Definido por:** IAB Tech Lab. ads.txt lançado em 2017; versão 1.1 em 2022. app-ads.txt segue a mesma especificação.
- **Status (out/2026):** Padrão da indústria. O AdMob passou a exigir app-ads.txt para apps novos em janeiro de 2025; compradores (DSPs) filtram inventário sem ads.txt válido.
- **Quem consome:** DSPs, SSPs, exchanges, ferramentas de verificação.
- **Arquivo complementar:** `sellers.json` das plataformas de venda (ver `sellers-json.md`).

## Formato das linhas de registro

```
<domínio do sistema de anúncios>, <ID da conta do publisher>, <DIRECT|RESELLER>[, <ID da autoridade certificadora>]
```

1. **Domínio do sistema** (obrigatório): domínio canônico da plataforma (ex.: `google.com`).
2. **ID da conta** (obrigatório): o identificador do publisher naquela plataforma; deve bater com o `seller_id` no sellers.json dela.
3. **Tipo de relação** (obrigatório): `DIRECT` se o dono do site controla a conta diretamente; `RESELLER` se um terceiro está autorizado a revender. Escreva em maiúsculas.
4. **ID da autoridade certificadora** (opcional): TAG-ID da plataforma (ex.: `f08c47fec0942fa0` para o Google).

Comentários começam com `#`.

## Variáveis (`nome=valor`)

| Variável | Versão | Função |
|---|---|---|
| `CONTACT` | 1.0 | Contato de quem mantém o arquivo |
| `SUBDOMAIN` | 1.0 | Indica subdomínios que têm ads.txt próprio e devem ser rastreados |
| `INVENTORYPARTNERDOMAIN` | 1.0.3 | Parceiro de inventário (comum em CTV) |
| `OWNERDOMAIN` | 1.1 | Domínio da empresa dona da propriedade; deve bater com o sellers.json (ex.: no ads.txt do espn.com, o ownerdomain é disney.com) |
| `MANAGERDOMAIN` | 1.1 | Parceiro principal de monetização, quando houver |

## Exemplo

```text
# ads.txt de example.com
contact=adops@example.com
ownerdomain=example.com
managerdomain=parceiro-vendas.com
google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0
rubiconproject.com, 12345, RESELLER, 0bfd66d529a55807
subdomain=noticias.example.com
```

## Regras de entrega

- Na raiz do domínio, via HTTP e/ou HTTPS, `Content-Type: text/plain`.
- Redirecionamentos são seguidos enquanto permanecerem no domínio raiz original; é permitido **um único** redirecionamento para fora dele (para delegar a hospedagem a um terceiro).
- Crawlers costumam reler o arquivo periodicamente (ordem de dias); mudanças não são instantâneas.

## Erros comuns

- Marcar como `DIRECT` uma conta que é de revendedor.
- Faltar um dos três campos obrigatórios ou usar `direct` em minúsculas.
- `OWNERDOMAIN` ausente ou divergente do `domain` no sellers.json.
- Arquivo bloqueado por WAF ou servido como HTML por erro de rota.
- Linhas antigas de parceiros desligados (abrem espaço para revenda não autorizada).

## Como validar

```bash
curl -sI https://example.com/ads.txt       # 200 + text/plain
curl -s  https://example.com/ads.txt | grep -viE '^\s*(#|$)'
```

- Validadores públicos de ads.txt e os painéis das próprias plataformas (AdSense e AdMob mostram status).

## Referências

- IAB Tech Lab, ads.txt — https://iabtechlab.com/ads-txt/
- Guia de implementação ads.txt 1.1 — https://iabtechlab.com/wp-content/uploads/2022/04/Ads.txt-1.1-Implementation-Guide.pdf
- Por que OWNERDOMAIN/MANAGERDOMAIN — https://iabtechlab.com/why-ownerdomain-managerdomain-fields-are-important-additions-to-ads-txt/

Última verificação: outubro de 2026.

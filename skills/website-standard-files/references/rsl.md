# RSL — Really Simple Licensing

> Padrão XML para publicar termos de uso, licenciamento e cobrança do conteúdo de forma legível por máquina, inclusive para treino de IA e pagamento por rastreamento.

- **Definido por:** RSL Collective / rslstandard.org. Versão **1.0** finalizada em dezembro de 2025, com namespace permanente `https://rslstandard.org/rsl`.
- **Status (out/2026):** padrão independente (fora de IETF/W3C), com apoio de mais de 1.500 publishers, incluindo Reddit, Yahoo, Medium e O'Reilly. Documentado por AWS (WAF/CloudFront) e Fastly.
- **Media type:** `application/rsl+xml`.

## Mecanismos de descoberta

1. **robots.txt:** `License: <URL absoluta>`
2. **Cabeçalho HTTP:** `Link: <https://example.com/license.xml>; rel="license"; type="application/rsl+xml"`
3. **HTML:** `<link rel="license" type="application/rsl+xml" href="https://example.com/license.xml">`
4. **RSS/Atom:** módulo RSL por item do feed.
5. Embutido em mídia (metadados XMP) para arquivos.

## Regras da diretiva `License:` no robots.txt

- O valor é uma URL **absoluta** (com protocolo e host), pode estar em outro host e não precisa ser codificada.
- Por padrão a diretiva é global; segundo a especificação 1.0, uma `License` dentro do grupo de um user-agent tem precedência sobre a global para aquele bot.
- Crawlers compatíveis devem obter e cumprir os termos **antes** de acessar ou processar o conteúdo.

```text
License: https://example.com/license.xml

User-agent: *
Allow: /
```

## Estrutura do documento

- Raiz `<rsl xmlns="https://rslstandard.org/rsl">`.
- `<content url="...">`: a que conteúdo os termos se aplicam (caminhos aceitam `*` e `$`, como no RFC 9309).
- `<license>` com `<permits>` e `<prohibits>` por tipo: `usage` (ex.: `search`, `ai-use`, `train-ai`), `user` (tipo de usuário) e `geo` (região).
- `<standard>`: referência a uma licença padrão (Creative Commons ou a licença coletiva do RSL Collective).
- `<payment>`: termos de pagamento (por exemplo, por rastreamento ou por uso), quando houver. Pagamento exige servidor de licenças.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rsl xmlns="https://rslstandard.org/rsl">
  <content url="/">
    <license>
      <permits type="usage">search</permits>
      <prohibits type="usage">train-ai</prohibits>
    </license>
  </content>
</rsl>
```

Licença simples de atribuição:

```xml
<rsl xmlns="https://rslstandard.org/rsl">
  <content url="/">
    <license>
      <standard>https://creativecommons.org/licenses/by/4.0/</standard>
    </license>
  </content>
</rsl>
```

## Erros comuns

- Namespace digitado errado (`http://`, barra final, outro caminho): parsers tratam como XML desconhecido.
- Diretiva `License:` apontando para documento inválido ou fora do ar — pior do que não declarar.
- Liberar `GPTBot` no robots.txt enquanto o WAF devolve 403 ao mesmo bot (sinais contraditórios).

## Como validar

```bash
curl -s https://example.com/robots.txt | grep -i '^license:'
curl -s https://example.com/license.xml | xmllint --noout -
```

## Referências

- Especificação RSL 1.0 — https://rslstandard.org/rsl
- Guia robots.txt — https://rslstandard.org/guide/robots-txt
- AWS WAF, termos de licença para agentes — https://docs.aws.amazon.com/waf/latest/developerguide/waf-ai-traffic-monetization-license-terms.html
- Fastly — https://www.fastly.com/blog/control-and-monetize-your-content-with-the-rsl-standard

Última verificação: outubro de 2026.

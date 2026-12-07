# `/sellers.json`

> Arquivo publicado por **plataformas de venda** de anúncios (SSPs, exchanges, redes) listando as contas que representam, para que compradores identifiquem quem está vendendo.

- **Caminho:** `https://{domínio do sistema de anúncios}/sellers.json` — o mesmo domínio que aparece na primeira coluna do ads.txt.
- **Definido por:** IAB Tech Lab (2019), junto com o objeto SupplyChain (`schain`) do OpenRTB.
- **Status (out/2026):** Padrão da indústria.
- **Quem publica:** plataformas de venda. Um site comum **não** publica sellers.json; ele precisa apenas garantir que os dados batem com o seu ads.txt.

## Campos

Nível superior: `version` (obrigatório, `"1.0"`), `sellers` (obrigatório), `contact_email`, `contact_address`, `identifiers`, `ext`.

Cada item de `sellers`:

| Campo | Regra |
|---|---|
| `seller_id` | Obrigatório. Mesmo ID usado no ads.txt do publisher |
| `seller_type` | Obrigatório: `PUBLISHER`, `INTERMEDIARY` ou `BOTH` |
| `is_confidential` | `0` ou `1`; se `1`, nome e domínio podem ser omitidos |
| `name` | Nome legal da empresa (obrigatório se não confidencial) |
| `domain` | Domínio da empresa (deve coincidir com o `OWNERDOMAIN` do ads.txt) |
| `is_passthrough` | Indica intermediário que só repassa |
| `comment`, `ext` | Opcionais |

## Exemplo

```json
{
  "version": "1.0",
  "contact_email": "suporte@ssp-exemplo.com",
  "sellers": [
    {
      "seller_id": "12345",
      "seller_type": "PUBLISHER",
      "name": "Exemplo Mídia Ltda.",
      "domain": "example.com"
    },
    {
      "seller_id": "98765",
      "seller_type": "INTERMEDIARY",
      "name": "Rede Parceira S.A.",
      "domain": "parceiro-vendas.com"
    }
  ]
}
```

## Verificação cruzada

Compradores conferem: linha do ads.txt `ssp-exemplo.com, 12345, DIRECT` → item `seller_id: "12345"` no sellers.json da ssp-exemplo.com → `seller_type` compatível com DIRECT (`PUBLISHER` ou `BOTH`) → `domain` igual ao `OWNERDOMAIN` do ads.txt. Divergências reduzem a confiança e o valor do inventário.

## Referências

- IAB Tech Lab, sellers.json — https://iabtechlab.com/sellers-json/
- SupplyChain object — https://iabtechlab.com/standards/supply-chain-object/
- Ver também `ads-txt.md`

Última verificação: outubro de 2026.

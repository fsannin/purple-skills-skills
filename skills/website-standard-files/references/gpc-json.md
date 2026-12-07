# `/.well-known/gpc.json` — Global Privacy Control

> Declara se o site respeita o sinal Global Privacy Control, que o navegador envia quando o usuário não quer que seus dados sejam vendidos ou compartilhados.

- **Definido por:** criado em 2020 por pesquisadores (Sebastian Zimmeck, Ashkan Soltani) com EFF, Automattic, DuckDuckGo e outros. Hoje é item de trabalho do **W3C Privacy Working Group**, que publicou o primeiro Working Draft.
- **Status (out/2026):** Draft no W3C, mas com **força legal** em estados dos EUA: a Procuradoria-Geral da Califórnia trata o GPC como sinal válido de opt-out sob CCPA/CPRA e já aplicou multas por descumprimento; outros estados (como Colorado) também o reconhecem.
- **Quem envia o sinal:** Brave, DuckDuckGo e Firefox (configurável), além de extensões.

## As três partes do GPC

1. **Cabeçalho HTTP** enviado pelo navegador: `Sec-GPC: 1` (só existe quando o usuário ativou).
2. **API JavaScript:** `navigator.globalPrivacyControl` (`true` se ativo).
3. **Recurso de suporte** do servidor: `/.well-known/gpc.json` (este arquivo).

## Regras do arquivo

- Opcional: sites podem respeitar o GPC sem publicá-lo. Por padrão, o suporte de um site é "desconhecido".
- JSON servido como `application/json`.
- Membros relevantes (os demais devem ser ignorados):

| Membro | Significado |
|---|---|
| `gpc` | `true` = o servidor pretende atender pedidos GPC; `false` = não |
| `lastUpdate` | Data (AAAA-MM-DD) que reflete a versão da especificação que você seguiu |

## Exemplo

```json
{
  "gpc": true,
  "lastUpdate": "2026-10-01"
}
```

## Como tratar o sinal no servidor

```js
// Express
app.use((req, res, next) => {
  req.gpc = req.get("Sec-GPC") === "1";
  next();
});
```

Ao detectar o sinal, aplique o opt-out (desligar compartilhamento/venda, ajustar a plataforma de consentimento) e, idealmente, mostre ao usuário que o sinal foi reconhecido. Mencione o suporte ao GPC na política de privacidade.

## Erros comuns

- Publicar `"gpc": true` sem de fato alterar o comportamento (cria risco legal).
- Tratar GPC como o antigo Do Not Track, que era ignorável; o GPC tem base legal em várias jurisdições.

## Como validar

```bash
curl -s https://example.com/.well-known/gpc.json
curl -s -H "Sec-GPC: 1" https://example.com/ -o /dev/null -w '%{http_code}\n'
```

## Referências

- Especificação (W3C) — https://w3c.github.io/gpc/
- Site oficial — https://globalprivacycontrol.org
- Guia legal e de implementação — https://w3c.github.io/gpc/explainer.html
- Procuradoria-Geral da Califórnia — https://oag.ca.gov/privacy/ccpa/gpc

Última verificação: outubro de 2026.

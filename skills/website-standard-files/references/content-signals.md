# Content Signals Policy — `Content-Signal:` no robots.txt

> Linha no robots.txt (acompanhada de um bloco de comentários com o texto da política) que declara preferências separadas para busca, uso como entrada de IA e treino de IA.

- **Definido por:** Cloudflare (setembro de 2025), texto em licença CC0, gerador em contentsignals.org.
- **Status (out/2026):** Proposta aberta, sem órgão de padronização, mas com uso massivo: domínios com o robots.txt gerenciado da Cloudflare (mais de 3,8 milhões) recebem por padrão `search=yes, ai-train=no`.
- **Quem consome:** depende da boa-fé de cada operador; nem todas as empresas de IA se comprometeram a respeitar.

## Os sinais

| Sinal | Significado |
|---|---|
| `search` | Construir índice de busca e mostrar resultados (links e trechos). **Não** inclui resumos gerados por IA |
| `ai-input` | Usar o conteúdo como entrada em tempo real para modelos de IA (RAG, grounding, respostas de busca generativa) |
| `ai-train` | Treinar ou ajustar (fine-tune) modelos de IA |

Valores: `yes` (pode coletar para esse uso) ou `no` (não pode). **Ausência de um sinal não comunica nada** — nem permissão, nem proibição.

## Extensão experimental `use`

A Cloudflare está testando um quarto campo que descreve o que o crawler pode **guardar e reutilizar** depois de acessar o conteúdo, com níveis como `immediate`, `reference` e `full`. Clientes do robots.txt gerenciado já recebem `use=reference`. Trate como experimental.

## Exemplo

```text
# [Cole aqui o bloco de comentários oficial gerado em contentsignals.org:
#  ele define search, ai-input e ai-train e declara a reserva de direitos
#  do art. 4º da Diretiva (UE) 2019/790]

User-Agent: *
Content-Signal: search=yes, ai-train=no
Allow: /
```

- A linha fica dentro de um grupo `User-Agent`; pode haver sinais diferentes por bot.
- Copie o bloco de comentários oficial; ele dá o significado jurídico dos termos.
- A Cloudflare não define `ai-input` por padrão para os clientes gerenciados; a escolha fica com o dono do site.

## Combinação com outros mecanismos

- O `Allow`/`Disallow` continua decidindo o **acesso**; o `Content-Signal` expressa o **uso**.
- Pode coexistir com `Content-Usage` (AIPREF) e `License` (RSL). Os rótulos não são idênticos aos do AIPREF (`ai-train` vs `train-ai`); se publicar ambos, mantenha-os coerentes.
- Para impor de fato, combine com regras de WAF contra bots que desrespeitam.

## Riscos de decisão

Negar `ai-input` pode tirar o site de respostas de buscadores com IA, que também geram tráfego. O padrão conservador comum é `search=yes, ai-train=no` e decidir `ai-input` com dados.

## Referências

- Gerador e texto da política — https://contentsignals.org
- Anúncio da Cloudflare — https://blog.cloudflare.com/content-signals-policy/
- Documentação do robots.txt gerenciado — https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/
- Relacionados: `aipref-content-usage.md`, `robots-txt.md`

Última verificação: outubro de 2026.

# `ai.txt`

> Nome usado por mais de uma proposta para um arquivo único de políticas de IA. Nenhuma é padrão.

## Versão atual: Internet-Draft no IETF

- **Documento:** `draft-car-ai-txt-wellknown` — "AI.TXT: A Declaration File for AI Usage Preferences, Licensing, and Policy" (junho de 2026).
- **Status (out/2026):** Internet-Draft **individual**, status pretendido Informativo. Não foi adotado por nenhum grupo de trabalho; não tem consenso do IETF.
- **Proposta:** ser uma terceira forma de transportar as preferências do AIPREF (além de robots.txt e cabeçalho HTTP), num arquivo único e tipado, somando declarações de licenciamento, atribuição e políticas por agente. Formato em blocos chave-valor inspirado no robots.txt.
- **Relação com o AIPREF:** o draft diz que complementa, não substitui, e que deve adotar os nomes do vocabulário AIPREF quando estabilizarem.

## Versão anterior: Spawning (2023)

A empresa Spawning popularizou um `ai.txt` na raiz para declarar quais tipos de mídia podiam ser usados em treino. É iniciativa privada, sem relação com o draft do IETF.

## Recomendação

Não use `ai.txt` como mecanismo principal. Para preferências de IA, prefira `Content-Usage` (ver `aipref-content-usage.md`) e/ou `Content-Signal` (ver `content-signals.md`); para licenciamento, RSL (ver `rsl.md`). Se o usuário insistir em publicar ai.txt, deixe claro que é experimental e que poucos ou nenhum crawler o leem.

## Referências

- Draft — https://datatracker.ietf.org/doc/draft-car-ai-txt-wellknown/

Última verificação: outubro de 2026.

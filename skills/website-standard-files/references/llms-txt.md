# `/llms.txt` e `/llms-full.txt`

> Arquivo Markdown na raiz que oferece a LLMs e agentes um mapa curado do conteúdo mais útil do site; o `llms-full.txt` traz o conteúdo completo concatenado.

- **Definido por:** proposta de Jeremy Howard (Answer.AI), publicada em 3 de setembro de 2024, com especificação em llmstxt.org.
- **Status (out/2026):** **Proposta comunitária.** Não tem reconhecimento de W3C, IETF ou schema.org. (Circulou em blogs a notícia de um working draft do W3C em junho de 2026, mas não foi confirmada em fonte oficial — trate como não verificada.)
- **Quem consome de fato:** agentes de IDE (Cursor, Continue, Cline, Aider) e servidores MCP de documentação (Mintlify, GitBook). Os grandes buscadores de IA não leem de forma relevante: o Google declarou em junho de 2026 que o arquivo não tem efeito em rankings nem AI Overviews.

## Formato (llmstxt.org)

Em ordem:

1. **H1** com o nome do site ou projeto — **único elemento obrigatório**.
2. **Blockquote** com resumo curto do essencial.
3. Parágrafos ou listas opcionais (qualquer Markdown, exceto títulos).
4. Zero ou mais seções **H2**, cada uma com lista de links Markdown: `- [nome](url): observação opcional`.
5. Uma seção H2 chamada exatamente **`Optional`** tem significado especial: são links que a IA pode pular se o contexto for curto.

Codificação UTF-8, Markdown compatível com CommonMark, servido como `text/plain` ou `text/markdown`.

## Exemplo

```markdown
# Loja Exemplo

> Plataforma de e-commerce para pequenos varejistas brasileiros. API REST, SDKs em Python e JavaScript.

A documentação está organizada por guias de início, referência da API e integrações.

## Começando
- [Guia rápido](https://example.com/docs/inicio.md): criar conta e primeira venda
- [Autenticação](https://example.com/docs/auth.md): chaves de API e OAuth

## Referência da API
- [Pedidos](https://example.com/docs/api/pedidos.md)
- [Produtos](https://example.com/docs/api/produtos.md)

## Optional
- [Histórico de versões](https://example.com/docs/changelog.md)
```

## Convenções associadas

- **`/llms-full.txt`:** todo o conteúdo listado, concatenado num único Markdown, sem navegação. Útil para ingestão de uma só vez; pode ficar muito grande.
- **Versões `.md` das páginas:** a proposta sugere que páginas úteis ofereçam uma versão Markdown limpa na mesma URL com `.md` acrescentado (`/docs/inicio` → `/docs/inicio.md`).

## Adoção e evidências (2026)

- Cerca de 10% dos domínios em amostra de 300 mil (SE Ranking); 8,7% do top 1.000 da Tranco em junho de 2026.
- Parte do crescimento é automática: a Shopify passou a publicar llms.txt em todas as lojas entre abril e maio de 2026.
- Uso real baixo: estudo da Ahrefs com 137 mil sites encontrou 97% dos arquivos sem nenhum acesso em maio de 2026.
- O Lighthouse do Chrome ganhou uma auditoria de llms.txt em maio de 2026, numa categoria de navegação agêntica.

**Conclusão prática:** vale a pena para documentação técnica e produtos para desenvolvedores. Para SEO ou citação em buscadores de IA, não há evidência de efeito. É barato publicar; não prometa resultados.

## Erros comuns

- Usar o llms.txt para controlar acesso (não controla nada; use robots.txt).
- Links quebrados ou para páginas pesadas em HTML quando existe versão `.md`.
- Arquivo enorme; mantenha o llms.txt curto e mova o resto para `Optional` ou para o `llms-full.txt`.

## Como validar

```bash
curl -sI https://example.com/llms.txt
curl -s  https://example.com/llms.txt | head -30
```

## Referências

- Especificação — https://llmstxt.org
- Proposta original — https://www.answer.ai/posts/2024-09-03-llmstxt.html
- Exemplo real: documentação da Anthropic — https://docs.claude.com/llms.txt

Última verificação: outubro de 2026.

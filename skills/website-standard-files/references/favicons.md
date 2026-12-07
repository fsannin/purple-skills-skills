# Favicons e ícones do site

> Ícones exibidos em abas, favoritos, histórico, tela inicial de celulares e resultados de busca.

- **Definido por:** não há um padrão único. É um conjunto de convenções: `<link rel="icon">` no HTML (WHATWG), o hábito dos navegadores de pedir `/favicon.ico`, o `apple-touch-icon` da Apple, os ícones do Web App Manifest e as diretrizes do Google Search.
- **Status (out/2026):** De fato.

## Conjunto recomendado

| Arquivo | Uso |
|---|---|
| `/favicon.ico` | ICO com 16, 32 e 48 px. Continua necessário na raiz porque navegadores e crawlers pedem esse caminho mesmo com `<link>` explícito |
| `/favicon.svg` | Padrão moderno, escala em qualquer tamanho e aceita modo escuro via CSS interno |
| `/apple-touch-icon.png` | PNG 180×180, opaco. O iOS usa na tela inicial e **não** aceita SVG para isso |
| `/icon-192.png`, `/icon-512.png` | Declarados no manifesto (Android, instalação de PWA) |
| `/icon-maskable-512.png` | Versão com margem de segurança para ícones adaptativos do Android |

```html
<link rel="icon" href="/favicon.ico" sizes="32x32">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/manifest.webmanifest">
```

## Regras do Google Search para favicon

- Um favicon por nome de host, declarado com `<link rel="icon">` (ou `apple-touch-icon`) na página inicial.
- Quadrado (proporção 1:1), com no mínimo 8×8 px; recomenda-se maior que 48×48 px.
- URL estável e rastreável: o favicon e a página inicial não podem estar bloqueados no robots.txt.
- Qualquer formato de imagem válido; o conteúdo não pode ser impróprio (o Google substitui por ícone genérico).

## Erros comuns

- `/favicon.ico` respondendo 404 (gera ruído em logs e ícone genérico em alguns contextos).
- `apple-touch-icon` com transparência (o iOS preenche com preto).
- Desenhar pensando em 512 px; o ícone precisa ser legível em 16 px.
- Ícone `maskable` sem margem: o logotipo é cortado.

## Como validar

```bash
curl -sI https://example.com/favicon.ico          # 200 e image/x-icon ou image/vnd.microsoft.icon
curl -sI https://example.com/apple-touch-icon.png
```

## Referências

- Google, favicon na busca — https://developers.google.com/search/docs/appearance/favicon-in-search
- HTML Living Standard, `rel=icon` — https://html.spec.whatwg.org/multipage/links.html#rel-icon
- Ícones do manifesto — ver `web-app-manifest.md`

Última verificação: outubro de 2026.

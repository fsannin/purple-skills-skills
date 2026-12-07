# Prefixo `/.well-known/` (RFC 8615)

> Caminho reservado na raiz de cada origem para arquivos de descoberta e metadados lidos por software.

- **Definido por:** IETF — RFC 8615 (maio de 2019), que tornou obsoleto o RFC 5785. Há uma revisão em andamento (draft-nottingham-rfc8615bis, fevereiro de 2026) que, se aprovada, substituirá o RFC 8615.
- **Status (out/2026):** Padrão.
- **Registro oficial:** IANA "Well-Known URIs" — https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml

## Para que serve

Antes do RFC, cada padrão inventava um arquivo na raiz (`/robots.txt`, `/favicon.ico`, `/crossdomain.xml`...), o que gerava colisões com conteúdo real dos sites. O RFC 8615 reserva o prefixo `/.well-known/` para esses usos, de modo que novos padrões não "invadam" o espaço de URLs do site.

## Regras

- Um well-known URI é aquele cujo caminho **começa** com `/.well-known/`. `/foo/.well-known/x` **não** é well-known.
- Vale para os esquemas `http`, `https`, `ws` e `wss`; outros esquemas só se suas especificações declararem suporte.
- Aplicações que criam um novo nome **devem** registrá-lo no IANA. O registro informa: sufixo do URI, controlador de mudanças (para RFCs do IETF, "IETF"), documento de especificação, status (permanente ou provisório) e informações relacionadas.
- Servidores não são obrigados a servir nenhum well-known. A ausência (404) é um estado válido.
- O RFC desencoraja usar well-known quando um link no próprio conteúdo resolveria (por exemplo, `<link rel>` ou cabeçalho `Link`).

## Segurança e operação

- Em hospedagem compartilhada, quem consegue escrever em `/.well-known/` controla os metadados da origem inteira (prova de posse de domínio, contatos de segurança, associação com apps). Restrinja permissão de escrita.
- Muitos servidores bloqueiam caminhos que começam com ponto. Exemplo de exceção no nginx:

```nginx
location ^~ /.well-known/ {
    allow all;
    # sem autenticação, sem listagem de diretório
    autoindex off;
}
location ~ /\.(?!well-known/) {
    deny all;
}
```

- Desligue a listagem de diretório (`autoindex off` / `Options -Indexes`).
- Alguns well-knowns são lidos por JavaScript em navegadores de outras origens (WebFinger, por exemplo) e precisam de CORS (`Access-Control-Allow-Origin: *`). Verifique a referência específica.

## Como validar

```bash
curl -sI https://example.com/.well-known/security.txt       # deve ser 200 (se publicado)
curl -sI https://example.com/.well-known/nao-existe-123     # deve ser 404, nunca 200 nem 403 genérico
```

## Referências

- RFC 8615 — https://www.rfc-editor.org/rfc/rfc8615
- Registro IANA — https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml
- Revisão em andamento — https://datatracker.ietf.org/doc/draft-nottingham-rfc8615bis/
- MDN, Well-known URIs — https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Well-known_URIs

Última verificação: outubro de 2026.

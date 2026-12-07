# `/.well-known/change-password`

> URL fixa que redireciona para a página real de troca de senha, para que gerenciadores de senha levem o usuário direto até ela.

- **Definido por:** W3C, Web Application Security Working Group — "A Well-Known URL for Changing Passwords".
- **Status (out/2026):** Working Draft, porém implementado há anos.
- **Quem consome:** Safari (desde a versão 12) e iCloud Keychain, Chrome (desde a 86), Edge, Firefox, 1Password, Bitwarden e outros gerenciadores, especialmente quando detectam senha fraca ou vazada.

## Regras

- O servidor **deve redirecionar** com status `302`, `303` ou `307` e cabeçalho `Location` apontando para a página de troca de senha.
- O servidor **não deve** hospedar a página de troca diretamente nesse endereço (é um ponteiro, conforme o RFC 8615).
- Os clientes consideram o recurso suportado quando a resposta é 2xx ou 3xx. Um `404` sinaliza "não suportado".
- A página de destino deve funcionar para usuário não autenticado: leve-o ao login e, depois, de volta à troca de senha.
- Aponte para o fluxo de **troca** de senha, não para o de "esqueci minha senha".

## Exemplo

```http
GET /.well-known/change-password HTTP/1.1
Host: example.com

HTTP/1.1 302 Found
Location: https://example.com/conta/seguranca/senha
```

nginx:

```nginx
location = /.well-known/change-password {
    return 302 https://example.com/conta/seguranca/senha;
}
```

## Especificação companheira: confiabilidade do 404

Como muitos servidores respondem 200 para qualquer caminho (soft 404), o mesmo grupo definiu um teste: o cliente pede `/.well-known/resource-that-should-not-exist-whose-status-code-should-not-be-200` e, se receber 200, desconfia das respostas daquele site. Garanta que caminhos inexistentes retornem 404.

## Erros comuns

- Esquecer o ponto em `/.well-known/`.
- Responder 200 com a página em vez de redirecionar.
- Site com soft 404 global, o que faz o gerenciador concluir erroneamente que o recurso existe.

## Como validar

```bash
curl -sI https://example.com/.well-known/change-password   # 302/303/307 + Location
curl -s -o /dev/null -w '%{http_code}\n' \
  https://example.com/.well-known/resource-that-should-not-exist-whose-status-code-should-not-be-200   # deve ser 404
```

Teste prático: provoque um alerta de senha fraca num gerenciador e confirme que o botão "Alterar senha" abre a página certa.

## Referências

- Especificação — https://www.w3.org/TR/change-password-url/
- Editor's draft — https://w3c.github.io/webappsec-change-password-url/
- Repositório — https://github.com/w3c/webappsec-change-password-url

Última verificação: outubro de 2026.

# `/.well-known/web-identity` — FedCM

> Identifica um provedor de identidade (IdP) para o Federated Credential Management, o login federado mediado pelo navegador que dispensa cookies de terceiros.

- **Caminho:** no **domínio registrável** (eTLD+1) do IdP. Se os endpoints ficam em `https://accounts.idp.example/`, o arquivo vai em `https://idp.example/.well-known/web-identity`.
- **Definido por:** W3C, Federated Identity Working Group — especificação FedCM.
- **Status (out/2026):** em padronização; implementado em navegadores Chromium. Facebook Login e Google Identity Services suportam.
- **Quem precisa:** apenas **provedores de identidade** ("Entrar com X"). Sites comuns que só usam um botão de login não publicam este arquivo.

## Regras do arquivo well-known

- Buscado por `GET` **sem credenciais** (sem cookies) e **sem seguir redirecionamentos**.
- Deve conter `provider_urls`: lista com a(s) URL(s) do arquivo de configuração do IdP. Hoje navegadores costumam aceitar uma única entrada nessa lista.
- Existe uma variante mais nova em discussão em que o well-known declara diretamente `accounts_endpoint` e `login_url`, permitindo várias configurações; confira a especificação atual antes de usar.
- `Content-Type: application/json`.

```json
{
  "provider_urls": ["https://accounts.idp.example/config.json"]
}
```

## Arquivo de configuração (apontado por `provider_urls`)

| Campo | Obrigatório | Função |
|---|---|---|
| `accounts_endpoint` | Sim | Lista as contas logadas do usuário (requisição com cookies) |
| `id_assertion_endpoint` | Sim | Emite o token/asserção para o site (RP) |
| `login_url` | Sim | Página de login do IdP |
| `client_metadata_endpoint` | Não | Links de termos e privacidade do RP |
| `disconnect_endpoint` | Não | Desconectar a conta do RP |
| `branding` | Não | Cores e ícone exibidos pelo navegador |

```json
{
  "accounts_endpoint": "/fedcm/accounts",
  "id_assertion_endpoint": "/fedcm/assertion",
  "login_url": "/login",
  "client_metadata_endpoint": "/fedcm/client_metadata",
  "branding": { "background_color": "#1a73e8", "color": "#ffffff" }
}
```

## Outras regras do fluxo

- As requisições do navegador aos endpoints levam o cabeçalho `Sec-Fetch-Dest: webidentity`; o IdP deve verificá-lo.
- A Login Status API informa ao navegador se o usuário está logado no IdP: cabeçalho `Set-Login: logged-in` / `logged-out` ou `navigator.login.setStatus()`.
- Em iframes de outra origem, o RP precisa da permissão `allow="identity-credentials-get"`.

## Erros comuns

- Publicar o well-known no subdomínio dos endpoints em vez do domínio registrável.
- Redirecionar o well-known (o navegador não segue).
- Esquecer de validar `Sec-Fetch-Dest` nos endpoints.

## Como validar

```bash
curl -s https://idp.example/.well-known/web-identity | jq .
curl -s https://accounts.idp.example/config.json | jq .
```

DevTools do Chrome → Application → Federated Credential Management.

## Referências

- Especificação — https://w3c-fedid.github.io/FedCM/
- MDN, integração de IdP — https://developer.mozilla.org/en-US/docs/Web/API/FedCM_API/IDP_integration
- Guia do Chrome — https://developers.google.com/privacy-sandbox/cookies/fedcm

Última verificação: outubro de 2026.

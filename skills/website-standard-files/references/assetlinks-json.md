# `/.well-known/assetlinks.json` — Digital Asset Links (Android)

> Declara quais apps Android podem agir em nome do domínio: abrir links diretamente no app (App Links) e compartilhar credenciais com o site.

- **Definido por:** Google — Digital Asset Links. Especificação proprietária.
- **Status (out/2026):** obrigatório para quem quer Android App Links verificados ou compartilhamento de credenciais/passkeys entre site e app.
- **Quem consome:** Android (verificação de App Links, desde o Android 6 e reforçada no 12+), Google Password Manager / Credential Manager.

## Regras

- Caminho **exato**: `https://{host}/.well-known/assetlinks.json`. A extensão `.json` é obrigatória (ao contrário do arquivo da Apple).
- `Content-Type: application/json`, via HTTPS, **sem redirecionamentos**.
- Público: sem autenticação, sem regras anti-bot que bloqueiem o verificador do Google.
- **Cada host** declarado no intent filter do app precisa servir o arquivo (`example.com` e `www.example.com` são distintos).
- `sha256_cert_fingerprints` deve incluir o certificado de **todas** as variantes de release, inclusive a chave do Play App Signing (não só a chave de upload). Formato: hexadecimal maiúsculo separado por dois-pontos.

## Formato

Uma lista JSON; cada item declara uma relação entre o site e um app.

```json
[
  {
    "relation": [
      "delegate_permission/common.handle_all_urls",
      "delegate_permission/common.get_login_creds"
    ],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": [
        "14:6D:E9:83:C5:73:06:50:D8:EE:B9:95:2F:34:FC:64:16:A0:83:42:E6:1D:BE:A8:8A:04:96:B2:3F:CF:44:E5"
      ]
    }
  }
]
```

- `common.handle_all_urls`: App Links (abrir URLs do site no app).
- `common.get_login_creds`: compartilhar credenciais salvas entre site e app.
- Vários apps (incluindo beta/staging) = vários itens na lista.

## Onde obter o fingerprint

- Play Console → Configuração → Integridade do app → Assinatura de apps (mostra a chave de assinatura do Google).
- `keytool -list -v -keystore minha-chave.jks` para chaves locais.

## Erros comuns

- Listar só a chave de upload; o app distribuído pela Play é assinado com outra chave.
- Pipeline de deploy que reescreve chaves JSON (camelCase) ou serve como `text/plain`.
- Redirecionar `example.com` → `www.example.com` sem publicar o arquivo nos dois hosts.

## Como validar

```bash
curl -s https://example.com/.well-known/assetlinks.json | jq .
# No dispositivo:
adb shell pm get-app-links com.example.app
```

- API de teste do Google: `https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://example.com&relation=delegate_permission/common.handle_all_urls`

## Referências

- Android, verificar App Links — https://developer.android.com/training/app-links/verify-android-applinks
- Digital Asset Links — https://developers.google.com/digital-asset-links
- Contraparte iOS — ver `apple-app-site-association.md`

Última verificação: outubro de 2026.

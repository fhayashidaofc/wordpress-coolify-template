# WordPress Coolify Template

Template de deploy WordPress para Coolify usando `Docker Compose`, com:

- bootstrap automatico (wp-cli)
- permissao de plugins/uploads resolvida
- suporte a banco externo
- suporte a Redis externo
- upload maximo de 250MB

## Como usar no Coolify

1. Crie um repositorio no GitHub com os arquivos desta pasta.
2. No Coolify, crie a aplicacao apontando para esse repositorio.
3. Em `Build Pack`, selecione `Docker Compose`.
4. Em `Environment Variables`, adicione as chaves do `.env.example`.
5. Faça deploy.

## Variaveis obrigatorias

- `DB_HOST`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `WP_URL`
- `WP_ADMIN_USER`
- `WP_ADMIN_PASSWORD`
- `WP_ADMIN_EMAIL`

## Banco ja existente

Se o WordPress ja estiver provisionado no banco, mantenha:

- `WP_SKIP_INSTALL=true`

Assim ele nao tenta reinstalar o site.

## Redis externo (exemplo)

```env
REDIS_ENABLED=true
REDIS_HOST=147.93.129.126
REDIS_PORT=6380
REDIS_SCHEME=tls
REDIS_USERNAME=default
REDIS_PASSWORD=your-password
```

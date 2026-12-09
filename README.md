# Biblioteca de Sites

Site estático publicado como Cloudflare Worker com static assets.

## Estrutura

- `public/` — arquivos do site (HTML, CSS, imagens). A página inicial é `public/index.html`.
- `wrangler.jsonc` — configuração do Worker na Cloudflare.

## Publicar

A Cloudflare publica automaticamente a cada commit no branch `main`.
Para publicar manualmente: `npx wrangler deploy`.

_Última atualização: 9 de dezembro de 2026._

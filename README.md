# orquestraio-docs

Documentação do Orquestraio, publicada pelo GitHub Pages em `docs.orquestraio.com` a partir da pasta `docs/`.
É HTML e CSS estáticos, sem etapa de build.

A landing page fica em outro repositório: `orquestraio-frontend` (`orquestraio.com`). Os dois partem do mesmo sistema visual, mas cada um tem a sua cópia dos tokens: ao mudar um token em um, confira o outro.

## Estrutura

| Caminho | O que é |
|---|---|
| `docs/index.html` | Página inicial da documentação |
| `docs/*.html` | Uma página por assunto (primeiros passos, autenticação, webhooks e assim por diante) |
| `docs/tokens.css` | Tokens de design (cores, espaços, tipografia), derivados da landing |
| `docs/style.css` | Estilos compartilhados por todas as páginas |
| `docs/shared.js` | Busca (Ctrl+K), navegação anterior/próxima, âncoras nos títulos, sumário e menu lateral no celular |
| `docs/felt.svg`, `docs/cotton.svg`, `docs/favicon.svg` | Texturas de fundo e ícone |
| `docs/CNAME` | Domínio do GitHub Pages |

## Rodar localmente

```sh
cd docs
python -m http.server 8000
```

Abra `http://localhost:8000`.

## Ao criar ou editar uma página

- Use `style.css` e `shared.js` como as outras páginas, e as cores de `tokens.css` em vez de valores soltos.
- Em uma página nova, inclua-a em `CMD_ITEMS` (busca) e `PAGE_ORDER` (anterior/próxima) no começo de `shared.js`.
- Em exemplos de código, use `SUA_API_KEY` no lugar de qualquer chave.
- Confira se os links entre páginas e as âncoras (`#...`) existem.

# G2 Nuvem — AWS na prática (HTML + CSS + JavaScript puro)

Conversão do projeto React/TypeScript `git-push-companion` para HTML5, CSS3 e JavaScript puro.
Sem build, sem dependências e sem `npm`.

## Como rodar
Abra `index.html` direto no navegador **ou** sirva a pasta com qualquer servidor estático:

    python3 -m http.server 8000   # depois acesse http://localhost:8000

Os scripts são clássicos (não `type="module"`), então funciona também via `file://`.
Pode ser publicado como está (GitHub Pages, Netlify, S3…): `.nojekyll` já está incluído.

## Rotas
| Original (React Router)   | Aqui                    |
|---------------------------|-------------------------|
| `/`                       | `index.html` (`#categorias`, `#arm`, `#bd`, `#an`) |
| `/praticando`             | `praticando.html`       |
| `/praticando/$levelId`    | `level.html?id=N`       |
| `/conclusao`              | `conclusao.html`        |
| `public/<servico>.html`   | `<servico>.html` |
| `public/index.html`       | `servicos.html`         |

## 404
`404.html` é servido automaticamente por GitHub Pages, Netlify, Vercel e S3 para URLs inexistentes
(usa `<base href="/">`; se publicar em subpasta, ajuste esse `href`). Com `python3 -m http.server` o 404 é
o do próprio Python. `level.html?id=<inválido>` mostra a mesma tela 404 sem depender do servidor.

## ⚠ Assets originais ainda pendentes
Os binários originais (ícones AWS, logo, imagens de arquitetura e fontes) **não estavam no ZIP**
e não puderam ser baixados. O que está no projeto são **alternativas vetoriais locais** — não os
arquivos oficiais. Lista completa, com caminhos, formatos e onde colocar cada arquivo:
**[`ASSETS_PENDENTES.md`](ASSETS_PENDENTES.md)**. Resumo:

- `*.svg` (12) e `aws-logo-local.svg`: alternativas vetoriais (sem siglas/texto).
- `architecture-white.png` e `architecture-navy.png`: ainda substitutos genéricos.
- ``: vazia. Sora e Plus Jakarta Sans não carregam até você adicionar os arquivos
  (instruções no topo de `fonts.css`).

## Ícones
Os ícones da interface são Lucide (geometria do pacote oficial, inline em `js/components.js`).
Nas páginas de serviço, os antigos emojis viraram SVGs Lucide inline (`svg.ic`).

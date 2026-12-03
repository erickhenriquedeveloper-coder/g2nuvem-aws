# Assets originais ainda pendentes

**Situação:** o ZIP recebido nesta etapa contém apenas a versão HTML/CSS/JS já convertida. Ele **não** inclui o
projeto React original nem nenhum arquivo `*.asset.json` (e a rede do ambiente de trabalho está bloqueada para
CDNs, Google Fonts e GitHub raw). Por isso **nenhum asset original pôde ser recuperado ou baixado** e as URLs dos
`.asset.json` não estão disponíveis para listar aqui. Nada abaixo foi apresentado como recuperado.

Como resolver: envie os `.asset.json` (ou os binários originais) e basta copiá-los para os caminhos indicados,
mantendo os nomes. Nenhuma outra alteração de código/CSS é necessária, exceto nas fontes (ver seção 4).

Legenda das colunas: **Usado hoje** = alternativa vetorial local que está no projeto · **URL** = indisponível
(sem `.asset.json` no ZIP) · **Motivo** = ver cabeçalho.

## 1. Ícones de serviço AWS (SVG) — pasta ``
Alternativa atual: quadrado arredondado 64×64 com a cor da categoria AWS e um glifo Lucide branco
(Boxes, Archive, FolderOpen, HardDrive, Cable, ArrowLeftRight, Database, DatabaseZap, Zap, Network, Search,
ChartColumn). **Não são os ícones oficiais.** Sem siglas e sem emojis. Formato esperado: SVG, `viewBox` 64×64
(proporção 1:1 mantida; os ícones são exibidos em tamanhos definidos por CSS, sem alterar layout).

| Nome esperado | Caminho original | Usado hoje | Onde colocar |
|---|---|---|---|
| amazon-s3.svg | desconhecido (ponteiro `.asset.json`) | `amazon-s3.svg` | `amazon-s3.svg` |
| amazon-glacier.svg | idem | `amazon-glacier.svg` | `amazon-glacier.svg` |
| amazon-efs.svg | idem | `amazon-efs.svg` | `amazon-efs.svg` |
| amazon-ebs.svg | idem | `amazon-ebs.svg` | `amazon-ebs.svg` |
| aws-storage-gateway.svg | idem | `aws-storage-gateway.svg` | `aws-storage-gateway.svg` |
| aws-transfer-family.svg | idem | `aws-transfer-family.svg` | `aws-transfer-family.svg` |
| amazon-rds.svg | idem | `amazon-rds.svg` | `amazon-rds.svg` |
| amazon-aurora.svg | idem | `amazon-aurora.svg` | `amazon-aurora.svg` |
| amazon-dynamodb.svg | idem | `amazon-dynamodb.svg` | `amazon-dynamodb.svg` |
| amazon-emr.svg | idem | `amazon-emr.svg` | `amazon-emr.svg` |
| amazon-athena.svg | idem | `amazon-athena.svg` | `amazon-athena.svg` |
| amazon-redshift.svg | idem | `amazon-redshift.svg` | `amazon-redshift.svg` |

## 2. Logo — `aws-logo-local.svg`
- Alternativa atual: glifo vetorial do logotipo AWS (Font Awesome Brands, CC BY 4.0), em cinza-azulado `#232F3E`
  com o sorriso em `#FF9900`. `viewBox` 640 × 384,4 (proporção 5:3, a mesma do substituto anterior de 80×48).
  Não é o arquivo original.
- Formato esperado: SVG. Colocar em `aws-logo-local.svg`. URL: indisponível.

## 3. Imagens de arquitetura — ``
Ainda são **substitutos genéricos** (rede de nós, PNG 1200×800, ~12 KB), sem relação visual com as originais.
Usadas só em `conclusao.html` (`js/views/completion.js`).

| Nome esperado | Usado hoje | Formato / dimensões | Onde colocar |
|---|---|---|---|
| architecture-white.png | `architecture-white.png` | PNG, 1200×800 (dimensão do substituto; a original não é conhecida) | `architecture-white.png` |
| architecture-navy.png | `architecture-navy.png` | PNG, 1200×800 (idem) | `architecture-navy.png` |

Texto alternativo atual (do original): "Bancos de dados e nuvens conectados por pacotes de informação" e
"Rede abstrata de dados na nuvem" — revise-o quando trocar as imagens.

## 4. Fontes — `` (pasta vazia)
Nenhum `.ttf`, `.woff` ou `.woff2` de Sora ou Plus Jakarta Sans existe no ZIP nem no sistema; não foi possível baixar.
Hoje o navegador usa a fonte se estiver instalada no computador do visitante e, senão, o fallback
(`ui-sans-serif, system-ui`). Portanto **títulos e textos não usam a tipografia original**.

| Família | Nome de arquivo esperado | Formato | Intervalo declarado em `fonts.css` |
|---|---|---|---|
| Sora (títulos) | `sora-local.ttf` | TTF variável (ou woff2) | 100–800 |
| Plus Jakarta Sans (texto) | `jakarta-local.ttf` | TTF variável (ou woff2) | 200–800 |

O CSS do projeto usa pesos entre 500 e 800 (inclusive 650 e 750).

**Para ativar:** copie os arquivos para `` e, em `css/fonts.css`, troque cada linha
`src: local(...)` pela linha `src: url(...)` que está comentada logo abaixo. (Mantive `local()` para o console
não registrar 404 de arquivos que ainda não existem.) Depois confira se há negrito sintetizado: os pesos
650 e 750 usados em alguns títulos exigem fonte variável.

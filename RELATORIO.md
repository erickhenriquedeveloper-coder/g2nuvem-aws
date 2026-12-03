# Relatório da conversão — estágio 2 (revisão e correção)

> **Limite importante desta etapa:** o ZIP recebido tem só a versão HTML/CSS/JS. **Não veio o projeto React original
> nem os `.asset.json`**, e a rede do ambiente bloqueia CDNs e fontes. Por isso não foi possível (a) baixar os assets
> originais nem (b) comparar lado a lado com o React. Onde o prompt pedia comparar com o original (pontuação, 404,
> fidelidade visual), segui o que o estágio 1 registrou, feito com o original em mãos, e digo isso em cada item.

## 1. Problemas encontrados
1. Assets originais (ícones AWS, logo, imagens de arquitetura, fontes) não recuperáveis; ícones eram quadrados com siglas e o logo era texto.
2. ~30 ícones Lucide escritos de memória: 3 estavam diferentes do pacote (`puzzle`, `file-image`, `zap`).
3. Emojis usados como imagem/ícone/diagrama: 205 no texto das 12 páginas de serviço, 6 em pseudo-elementos CSS (EBS, EFS, Glacier) e 94 gerados por JS em `assets/topic-cards/topic-cards.js`.
4. `ebs.html`, `efs.html`, `glacier.html`: mapa dos balões (`tg`) com chaves de um template antigo → `TypeError` ao rolar a seção.
5. Regras CSS das páginas (`.journey svg`, `.service-visual svg`) capturariam qualquer SVG novo (ícones enormes ou escondidos) — detectado ao trocar os emojis.
6. `dynamodb.html` com 9 px de rolagem horizontal em 320 px (já existia).
7. `css/fonts.css` apontava para arquivos inexistentes (geraria 404).
8. Sem `404.html` para hosts estáticos.

## 2. Problemas corrigidos
1. Ícones AWS: quadrados com a cor da categoria + glifo Lucide (sem siglas/emoji); logo: glifo vetorial do logotipo (não texto). **São alternativas, não os originais** — ver `ASSETS_PENDENTES.md`.
2. 29 ícones Lucide regenerados a partir do pacote Lucide (`react-icons/lu` 5.7.0, ISC), com os mesmos atributos do lucide-react.
3. Todos os emojis trocados por SVG Lucide inline (`svg.ic`, 1em, `currentColor`, `aria-hidden`), preservando textos, espaçamento e tamanho (o ícone herda o `font-size` do emoji). Sobraram 0 emojis. As setas tipográficas `← → ↓` e os números ①–⑤ são texto e foram mantidos.
4. EBS/EFS/Glacier: `tg` agora usa as mesmas chaves do template (`cart`, `img0`, `banner`, `btn`) já usado nas outras 9 páginas, que são os elementos que existem no mock. Os 4 balões abrem/fecham e a seta é desenhada nas 12 páginas.
5. Isolamento dos ícones das regras genéricas de SVG.
6. DynamoDB: título com `font-size:50px` abaixo de 380 px → 0 px de overflow.
7. `fonts.css` usa `local()` (sem 404) e traz o `url()` pronto, comentado, para ativar.
8. Criado `404.html` (usa `<base href="/">`; ver README).

## 3. Assets recuperados
**Nenhum.** (Sem `.asset.json` e sem rede.) O que foi feito foi trocar substitutos ruins por alternativas vetoriais melhores.

## 4. Assets ainda ausentes
Ver `ASSETS_PENDENTES.md`: 12 ícones de serviço, logo, 2 imagens de arquitetura (continuam genéricas), 2 fontes (Sora e Plus Jakarta Sans — a tipografia **não** é a original).

## 5. Decisões baseadas no original (sem poder rever o código original nesta etapa)
- **Pontuação ("Placar geral: 100" ao abrir a etapa 1):** mantida. No estágio 1 isto foi confirmado como comportamento do `practice.ts` original: `initialLevelProgress` já grava `scoreEarned = maxScore` e `getTotalScore` soma as etapas visitadas. Verificado agora: a pontuação cai com dica (−25) e erro (−50), persiste após recarregar, fica 0 se as 3 tentativas falham e o total da conclusão confere com a soma dos `maxScore` de `data.js` das etapas concluídas (a etapa 1, falhada e corrigida, vale 0). Se preferir que o placar só some etapas concluídas, é uma mudança de uma linha em `getTotalScore` (`js/practice.js`) — não fiz porque seria uma alteração de regra, não correção de conversão.
- **404 em inglês:** mantido ("Page not found" / "Go home"), pois o estágio 1 registrou que o original está em inglês. Traduzir é trocar 3 textos em `notFoundView` (`js/components.js`).

## 6. Rotas testadas (Chromium, servidor HTTP local)
`index.html` (+ `#categorias`, `#arm`, `#bd`, `#an`) · `praticando.html` · `level.html?id=1…15` · `level.html?id=2` bloqueada · `?id=99`, `?id=abc` e sem id (404 na rota) · `conclusao.html` · `servicos.html` · as 12 páginas `*.html` · URL inexistente (`404.html`, status 404, CSS carregado em caminho aninhado, link para o início).

## 7. Funcionalidades testadas (169 verificações automatizadas, 0 falhas)
Desbloqueio sequencial · 15 desafios resolvidos (clique e teclado) · erro −50, dica −25, 3 tentativas, 0 pontos ao falhar · serviço errado bloqueado · modo correção (erro sem confirmar fluxo, depois conclusão) · arrastar e soltar · Limpar · persistência em `localStorage` após recarregar (progresso, tentativas, correção, conclusão) · limpeza do progresso · `localStorage` corrompido · conclusão com total correto, nome e cópia do resultado (clipboard) · botões voltar/avançar do navegador · diálogo de reinício (abre, **Esc** cancela sem apagar, foco volta ao botão, confirmar limpa) · menu da home (abre ao rolar; hash direto) · nas 12 páginas de serviço, em desktop (1280) e mobile (375): 4 balões abrem em sequência com seta e fecham ao voltar ao topo; cards de tópico por clique, Enter e Espaço; 0 emojis; ícones inline presentes.
Larguras 320, 375, 768, 1024, 1280 e 1440 px × 18 páginas (108 combinações): sem erro de console, sem requisição falha/4xx, sem imagem quebrada, **sem rolagem horizontal**.

## 8. Erros de console
Nenhum erro conhecido. O único registro do navegador nos testes é o próprio “404 Not Found” de uma URL inexistente aberta de propósito (comportamento esperado do status HTTP da página). EBS, EFS e Glacier: sem erros.

## 9. O que NÃO foi possível verificar
- Fidelidade visual contra o React (original ausente): conferi no navegador (capturas de tela) que layout, cores, cards, jornada e balões estão íntegros, mas não há comparação pixel a pixel.
- Ícones Lucide: a versão do pacote usado (5.7.0) pode ser mais nova que o lucide-react do projeto original; geometria de ícones muito antigos pode ter mudado minimamente.
- Safari/Firefox (não pedido); usei só APIs de navegadores modernos (`<dialog>`, `inert`, `offset-path`).

---

# Estágio 1 (resumo, mantido)


## 1. Arquivos criados
- **Páginas:** `index.html`, `praticando.html`, `level.html`, `conclusao.html`, `servicos.html`
- **CSS (9):** `fonts`, `variables`, `reset`, `base`, `components`, `home`, `practice`, `completion`, `responsive`
- **JS (13):** `utils`, `data`, `services`, `practice`, `storage`, `state`, `components`, `router`, `app`, `views/{home,journey,challenge,completion}`
- **Mantidos do original:** 12 páginas em ``, `assets/topic-cards/` (CSS+JS), `favicon.svg/.ico`, `robots.txt`
- **Gerados por script a partir do original:** `js/data.js` (do TS), `css/{variables,base,home,practice,completion}.css` (do `styles.css`)

## 2. Rotas migradas
`/` → `index.html` · `/praticando` → `praticando.html` · `/praticando/$levelId` → `level.html?id=N` · `/conclusao` → `conclusao.html`.
Rota dinâmica inválida (`?id=99`) mostra a tela 404; etapa bloqueada mostra a tela de bloqueio.

## 3. Componentes convertidos
| Original | Versão pura |
|---|---|
| `usePracticeProgress` + `practice-storage` | `state.js` (store) + `storage.js` |
| `lib/practice.ts` | `practice.js` (funções puras, mesma lógica) |
| `PracticeHeader`, `concept-icons`, lucide-react | `components.js` (30 ícones SVG inline) |
| `AlertDialog` (Radix) | `<dialog>` nativo (`confirmDialog`) — foco, Esc e restauração de foco |
| `Button` (shadcn/cva) | classes `.pr-btn`, `.pr-svc`, `.btn-*` |
| NotFound / ErrorComponent do root | `notFoundView` / `errorView` |
| Rotas `.tsx` | `views/*.js` |

## 4. Funcionalidades preservadas (testadas em Chromium)
Níveis e desbloqueio sequencial · pontuação (−50 erro, −25 dica, 0 se falhar) · 3 tentativas · bloqueio de serviço já errado · dica · modo correção com checkbox · arrastar e soltar · revisão · reinício com confirmação · progresso persistente (mesmas chaves de `localStorage`, migração v1→v2 incluída) · tela de conclusão, nome, copiar resultado · hash `#categorias/#arm/#bd/#an` · localStorage corrompido/ausente · 320 a 1440 px sem rolagem horizontal.
API pedida: `loadProgress`, `saveProgress`, `clearProgress`, `markLevelAsCompleted`, `getCompletedLevels` (em `G2.storage`).

## 5. Assets (estado no estágio 1)
Reaproveitados: `favicon`, `robots.txt`, `topic-cards.*`, 12 páginas de serviço (URLs `/__l5e/...` reescritas para caminhos locais), todo o CSS visual.
**Não recuperáveis do ZIP:** ícones AWS, logo, imagens de arquitetura e fontes (só ponteiros). Veja o aviso no `README.md`.

## 6. Pontos a revisar
1. **Binários ausentes** (acima): ícones/logo/PNGs são substitutos; fontes Sora e Plus Jakarta Sans estão faltando, então a tipografia ainda não é a original.
2. **Ícones Lucide** reescritos de memória (sem acesso ao pacote); confira visualmente.
3. **Emojis nas 12 páginas de serviço** (~15–20 por página): já existiam no original e foram mantidos intactos. Dá para trocar por SVG em um 2º estágio.
4. **Erro pré-existente** em `ebs.html`, `efs.html`, `glacier.html`: os balões usam `data-t="banner|btn|cart|img0"` (resto do template da loja) mas o script espera outras chaves, gerando `TypeError` ao percorrer os balões. Não alterei (fidelidade).
5. **Comportamento original mantido:** ao abrir uma etapa, ela já soma a pontuação máxima ao "placar" (ex.: "100 pontos" com 0 etapas concluídas).
6. **404 em inglês**: texto igual ao do original (`Page not found`).
7. Toasts, tooltips, tabs, accordions, dropdowns e sidebar existiam apenas como boilerplate shadcn **não usado** pelas rotas, então não foram recriados.
8. Código de telemetria da Lovable (`lovable-error-reporting`, `error-capture`) e testes Vitest foram descartados por serem infraestrutura, não funcionalidade.
9. Teste visual feito só em Chromium; vale conferir em Safari/Firefox (`<dialog>`, `inert`).

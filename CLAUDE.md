# Contexto do projeto: lucasemanuel.com.br

Portfólio pessoal de **Lucas Emanuel**, Dev Back-end e Analista de Sistemas. Este arquivo guarda
decisões, padrões e preferências de sessões anteriores com IA, para a próxima sessão não recomeçar
do zero. Converse com o Lucas em **português (pt-BR)**.

Planos e ideias ficam em [ROADMAP.md](ROADMAP.md). Consulte-o antes de sugerir melhorias e atualize o
status dos itens no mesmo commit em que forem concluídos.

## Stack e hospedagem

- **Site estático:** HTML, CSS e JavaScript puros, sem framework e sem dependências no que é publicado. O único passo de build
  é o `scripts/build.mjs` (só Node, sem pacotes), que copia `site/` para `dist/` e versiona o CSS e o JS.
  O site antigo era Next.js na Vercel e foi abandonado por decisão do Lucas: **não usar Next.js nem Vercel**.
- **Hospedagem:** Cloudflare Pages, projeto `lucasemanuel` (desde 25/10/2026; antes era o GitHub Pages, hoje despublicado).
  Build: `node scripts/build.mjs`; saída: `dist`; branch de produção: `main`. Cada merge na `main` publica em cerca de 1 minuto,
  e cada branch ou PR ganha um preview em `<branch>.lucasemanuel.pages.dev`, com o link comentado no PR. A `develop`
  aparece em `dev.lucasemanuel.com.br`.
- **Back-end (Pages Functions, desde 23/11/2026, item 52):** a pasta `functions/` da raiz vira rotas do próprio domínio, no
  mesmo deploy do Pages (o Cloudflare gera o `_routes.json` só para elas; o resto continua estático). Hoje só existe
  `functions/api/perguntar.js` (`POST /api/perguntar`), que repassa perguntas do terminal para a **API do Google Gemini**
  (plano gratuito do Google AI Studio). A chave fica só no Cloudflare, como segredo `GEMINI_API_KEY` (produção e preview);
  `GEMINI_MODEL` é opcional (padrão `gemini-3.5-flash-lite`, no topo do arquivo). **A chave nunca entra em `site/` nem no
  Git.** O contexto da IA é o texto das páginas `/`, `/curriculo/`, `/setup/` e `/servicos/`, lido pelo `env.ASSETS`: a IA
  só sabe o que está publicado (regra "Nunca inventar conteúdo pessoal"), e os contatos protegidos, que ficam no `script.js`,
  não chegam a ela. Os `_headers` não valem para as Functions: os cabeçalhos da resposta ficam no próprio arquivo.
- **Repositório:** https://github.com/LucasE616/lucasemanuel.com.br. O usuário do GitHub se escreve
  `LucasE616` (antes era `lucase616`, que ainda redireciona).
- **Fluxo de trabalho (desde 27/10/2026):** `develop` é a branch padrão e vai para `dev.lucasemanuel.com.br`; `main` é a
  produção. As duas são protegidas por um ruleset (sem push direto, sem force push, sem exclusão; só PR, com merge ou squash).
  Trabalho: branch a partir da `develop` → PR para a `develop` com **squash**. Release: PR `develop` → `main` com **merge
  commit** (nunca squash). Hotfix: branch a partir da `main` → PR para a `main` → PR de volta `main` → `develop` com merge
  commit. Toda mudança, inclusive no `CLAUDE.md` e no `ROADMAP.md`, segue esse fluxo (`CONTRIBUTING.md`). **Nunca faça
  push direto nem merge:** abra o PR e deixe o Lucas revisar e mergear. Plano completo em `PLANO-DE-MELHORIAS.md`.
- **Domínio:** `lucasemanuel.com.br`, registrado no Registro.br, com DNS no Cloudflare (nameservers `newt` e `raquel`
  `.ns.cloudflare.com`, desde 25/10/2026):
  - `lucasemanuel.com.br` e `www`: CNAME → `lucasemanuel.pages.dev` (domínios personalizados do Pages, produção)
  - `dev`: CNAME → `develop.lucasemanuel.pages.dev` (alias da branch `develop`; o Pages cria o registro apontando para a
    produção, e ele foi editado à mão para o alias)
  - TXT `v=spf1 -all` no domínio e TXT `v=DMARC1; p=reject;` em `_dmarc` (24/10/2026, item 49): o domínio não envia e-mail,
    e isso impede e-mail falso em nome dele. **Se um dia houver e-mail no domínio, troque pelos registros do provedor**, senão
    os próprios e-mails serão rejeitados.
- **HTTPS:** certificado emitido pelo Cloudflare para o domínio e o `www`. O redirecionamento do `www` para o domínio sem `www`
  ainda falta (plano de melhorias, Fase 2).
- **Publicação:** só a pasta `site/` vai para o ar (via `dist/`). `CLAUDE.md`, `ROADMAP.md` e os outros arquivos da raiz
  ficam no repositório, mas não no domínio.
- **Cache:** o Cloudflare Pages manda `Cache-Control: max-age=0, must-revalidate`, ou seja, o navegador confere a versão a cada
  visita. Mesmo assim, o build versiona o CSS e o JS (ver "Versão dos arquivos").

## Estrutura

Tudo o que é publicado fica em `site/`; os caminhos abaixo são relativos a ela. Na raiz ficam `scripts/build.mjs`, `functions/`
(Pages Functions, ver Stack), os `.md`, `LICENSE` e `.github/`.

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Home: apresentação (hero), README com skills e contatos, modal e paleta |
| `setup/index.html` | Página `/setup`: equipamentos e ferramentas |
| `curriculo/index.html` | Página `/curriculo` (item 24): experiência e formação em linha do tempo (`<ol class="timeline">`), cursos, habilidades, idiomas e livros técnicos, no design do `/setup`. O PDF é a própria página impressa (`@media print` em `style.css`, botão `data-print`) |
| `servicos/index.html` | Página `/servicos` (item 37): desenvolvimento, formatação de PC (4 planos em cartões `.plans`), configuração, impressoras e scanners, e contato para contratar, fora do menu (link no rodapé), com o aviso `.paper-note` no topo (fora os planos, valores a combinar), no design do `/setup` com o amarelo do site |
| `style.css` | Estilos compartilhados por todas as páginas (incluindo terminal e jogos) |
| `404.html` | Página de erro (o Cloudflare Pages a serve em qualquer endereço inexistente): caminhos absolutos (`/style.css`), pois é servida em qualquer endereço |
| `terminal/` | Página `/terminal` (item 23): `index.html` e `terminal.js`, com lista fechada de comandos (sem `eval`) e conteúdo lido de `/`, `/setup/` e `/curriculo/`. Tem painel de personalização (engrenagem na barra). O comando `ask <pergunta>` (apelidos `perguntar` e `gemini`, item 52) chama o `/api/perguntar` e mostra a resposta com `textContent`, com um aviso de privacidade na primeira pergunta da sessão |
| `jogos/` | Página `/jogos` (item 30): jogo da velha, damas e carrinho, cada um numa `<section class="game" id="...">`, mostrados **um por vez em abas** pelo hash (`#velha`, padrão, `#damas` ou `#carrinho`; links com `data-game-tab`). Jogo novo = nova seção + nova aba, com o tabuleiro/canvas marcado com a classe `game-stage` (ver layout abaixo). `velha-ia.js` tem regras, IA e placar, e é usado também pelo terminal (`play velha`); `jogos.js` tem as abas e a interface da velha; `damas-ia.js` tem regras, IA e placar das damas (página, terminal e `damas-worker.js`, o Web Worker da IA); `damas.js` é a interface das damas; `carrinho.js` é o jogo de carrinho em canvas |
| `cli` | Cartão de visita com cores ANSI: `curl lucasemanuel.com.br/cli` |
| `sitemap.xml` | Mapa do site para os buscadores (item 49). Página nova entra nele; ao mudar uma página, atualize o `lastmod` dela |
| `robots.txt` | Libera tudo aos buscadores e aponta para o `sitemap.xml` (item 49) |
| `theme.js` | Aplica o tema salvo antes da primeira pintura. Carregado no `<head>` de todas as páginas, sem `defer`. Era inline até 27/10/2026 e saiu por causa do CSP |
| `404.js` | Mostra na 404 o endereço que não foi encontrado (`textContent`) |
| `_headers` | Cabeçalhos HTTP do Cloudflare Pages: CSP, HSTS, anti-clickjacking, `Permissions-Policy` e `noindex` no dev e nos previews. Ver Segurança |
| `script.js` | Paleta de comandos, atalhos, modais, botões de copiar e navegação entre páginas |
| `favicon.svg` | Ícone "le" |
| `manifest.webmanifest` | Manifesto do PWA (item 51): nome, cores (`#08070b`), ícones e atalhos (Terminal, Jogos, Currículo, Setup). Ligado em todas as páginas por `<link rel="manifest">` |
| `sw.js` | Service worker do PWA (item 51), na raiz para controlar o site todo. Ver "PWA", em Padrões de código |
| `icons/` | Ícones do PWA: `icon-192.png` e `icon-512.png` (o `favicon.svg`, com cantos arredondados), `icon-maskable-512.png` e `apple-touch-icon.png` (180px), estes dois feitos do `icon-maskable.svg` (fundo cheio, sem cantos, para o Android e o iOS recortarem). Ao mudar o favicon, gere de novo: `rsvg-convert -w 512 -h 512 favicon.svg -o icons/icon-512.png` (ou o Chrome headless) |
| `offline/index.html` | Página "Sem conexão" (item 51), que o `sw.js` mostra offline no lugar de uma página nunca visitada. Caminhos absolutos, como a 404, e fora do `sitemap.xml` |
| `fonts/` | JetBrains Mono (latin e latin-ext) e Chomsky em woff2, com as licenças OFL. Ver Fontes, em Visual |
| `og-image.png` | Imagem de prévia dos links (item 49), 1200×630, uma só para o site todo: "le" em Verdana negrito `#f2f2f2` com cursor amarelo `#ffbb00` no fundo `#08070b`, sem foto (decisão do Lucas). Gerada com o Chrome headless (`--screenshot --window-size=1200,630`) a partir de um HTML fora do repositório. PNG porque as redes não aceitam SVG |
| `ROADMAP.md` | Melhorias planejadas e correções (52 itens) |

## Visual

- Referências escolhidas pelo Lucas: **waldir.dev** (fundo escuro, nome grande, paleta Ctrl+K, redes no
  rodapé) e o antigo **lucasmontano.com** (site em estilo README do GitHub).
- **Dois temas** (item 27), escolhidos no seletor do cabeçalho ou na paleta: Claro, Escuro ou Sistema (padrão).
  - **Escuro:** variáveis no `:root` de `style.css`: `--bg #08070b`, `--surface`, `--surface-2`, `--border`,
    `--text #f2f2f2`, `--muted #8f9ba8` e `--accent #ffbb00` (amarelo, pedido do Lucas em 27/09/2026; antes era o
    verde `#50fa7b`). **A página do terminal mantém o verde** (`body[data-page="terminal"]` na seção do terminal em
    `style.css`), assim como o efeito `matrix` e o cartão `/cli` (verde ANSI, decisão do Lucas). O `/setup` usa o próprio ferrugem `#e8805f`.
  - **Claro:** `:root[data-theme="light"]`, com creme `#faf7f0`, texto `#2a2622` e ferrugem `#a63a1e`
    (as cores da primeira versão do setup).
  - Nunca use cor fixa em componentes: use as variáveis (`--backdrop` e `--shadow` existem para fundos
    translúcidos e sombras), senão o elemento quebra num dos temas.
- **README da home no tema claro = primeira página do New York Times** (pedido do Lucas): título na fonte
  Chomsky (imitação livre, OFL, da letra gótica do cabeçalho do NYT, em `fonts/`), linha de data com a
  data do dia entre fios, texto em Times e seções em colunas com fios. Os estilos ficam em
  `:root[data-theme="light"] .readme...`; no escuro o README continua no estilo GitHub.
- **Fontes** (variáveis no `:root`):
  - `--sans` / `--display`: **Verdana** (fonte de sistema), para o texto e os títulos de página (nome, "Setup").
  - `--serif`: **Times New Roman** (fonte de sistema), para os títulos dos tópicos: `h2`/`h3` do README,
    títulos dos modais e categorias do setup. Em negrito e um pouco maior que o texto.
  - `--mono`: **JetBrains Mono**, a única fonte baixada além da Chomsky, para rótulos, tags e código.
  - **As duas ficam no próprio site**, na pasta `fonts/` (`jetbrains-mono-latin.woff2`, `jetbrains-mono-latin-ext.woff2`,
    `chomsky.woff2` e as licenças OFL), com `@font-face` no topo do `style.css`. **Não voltar para o Google Fonts nem para o
    jsDelivr** (item 49): o navegador do makemefindable bloqueia outros domínios, e cada fonte que não carregava contava como
    erro de JavaScript. O site não carrega nada de outro domínio.
- Tamanhos com `clamp()`: `--title-size` controla o nome e o título do setup: 40px no celular, 72px em
  1920px e menos de 40px só abaixo de ~385px (33px em 320px), para o nome em Verdana caber numa linha.
- Na home, os blocos de conteúdo imitam arquivos: cabeçalho com nome de arquivo (`README.md`,
  `skills.md`, `contato.md`). **Esse visual de README é só da home** (pedido do Lucas em 27/09/2026): não
  repetir o bloco de arquivo em outras páginas. Páginas de conteúdo novas seguem o design do `/setup`.
- **A página `/setup` usa a estrutura do akitaonrails.com** (item 26 do roadmap): marcadores ◆, tags
  `#tag`, sumário lateral, alternância Lista/Grade e bloco em destaque. **O fundo é o mesmo escuro do
  resto do site**, por pedido do Lucas (o fundo creme do akitaonrails.com foi descartado). Só o destaque
  muda: `--accent: #e8805f` em `body[data-page="setup"]`, um ferrugem clareado para ter ~7:1 de contraste
  no fundo escuro (o `#a63a1e` original teria ~3:1). As fontes continuam Verdana e Times New Roman.
- **Design do `/setup` em outras páginas:** `<body class="paper-page">` aplica o cabeçalho com borda, o menu em
  letras normais à direita, a busca "Buscar… Ctrl K" (`.cmd-search`, copiar o bloco `.header-actions` do setup) e o
  rodapé com borda. O conteúdo usa `.paper-intro`, `.paper-layout`, `.paper-content`, `.paper-section` e `.toc`.
  Ações da página ficam no canto superior direito do conteúdo, em `.view-toggle` (Lista/Grade no setup,
  "Baixar PDF" no currículo). O ferrugem é só do setup; o `/curriculo` usa o amarelo do site.

## Padrões de código

- **Hero:** ocupa exatamente `100svh - var(--header-h)`. O README **nunca** pode aparecer na primeira
  tela, em nenhum tamanho de tela.
- **Digitação no hero:** ao passar o mouse (ou tocar) no cargo ou nas linguagens (`.role` e `.stack`), as duas linhas são
  apagadas e redigitadas, com cursor amarelo (`.typing`; aceso com `.typing-busy`, piscando parado). O `script.js` troca o
  conteúdo por um `<span class="sr-only">` com o texto completo e uma cópia `aria-hidden` que anima, e trava a altura das
  linhas para nada abaixo se mover. O HTML continua com o texto puro, porque o terminal o lê com `DOMParser`. O nome
  não tem efeito (o Lucas escolheu só essas duas linhas). Desligado com `prefers-reduced-motion`.
- **Modais de tópico:** o conteúdo vem do README por `data-topic="nome"` e é clonado para o modal, sem
  duplicar HTML. Os tópicos são registrados no objeto `topics` de `script.js`.
- **Toda página nova precisa de:** o `theme.js` no `<head>`, antes do `style.css` e sem `defer` (`<script src="../theme.js?v=dev">`,
  com o caminho certo para a pasta), o bloco `.header-actions` com o seletor de tema e a paleta, e o `script.js`. Também as tags `og:` e
  `twitter:` (copiar o bloco de uma página existente: `og:image` e `twitter:image` apontam para `/og-image.png`, e
  `twitter:title`/`twitter:description` repetem as `og:` da página) e uma entrada no `sitemap.xml`. Os CSS/JS entram com `?v=dev`
  (o build troca pela versão). Logo depois do favicon, `<link rel="manifest">` e `<link rel="apple-touch-icon">` (PWA, item 51),
  e, se a página tiver JS ou CSS novo, o arquivo entra na lista `VERSIONED` do `sw.js`; página nova entra também em `PAGES`
  no `sw.js`, para abrir offline. O `<style>` `.mmf` do makemefindable não existe mais (removido em 25/10/2026, PR #3).
  Chaves no `localStorage`: `theme`, `setup-view`, `term-prefs`, `velha-placar` (compartilhada entre
  `/jogos` e o terminal), `damas-placar` (idem), `carrinho-recorde` (página) e `carrinho-terminal-recorde` (versão em texto do
  `play carrinho`, função `carGame` em `terminal.js`). Toda leitura e escrita fica em `try/catch`.
- **Layout dos jogos no computador** (a partir de 1024px): cada `.game` vira um grid de 2 colunas; o
  elemento `.game-stage` (tabuleiro ou canvas) fica à esquerda, ocupando todas as linhas, e o resto da seção
  vai para a direita, na ordem do HTML. O tamanho vem de `--stage` (em `.games`), calculado pela altura da
  tela (entre 360px e 680px). No celular a ordem continua a do HTML, um embaixo do outro. As casas usam
  `container-type: inline-size` e `cqi` para o texto crescer com o tabuleiro. O canvas do carrinho ajusta a
  resolução ao tamanho na tela (`ResizeObserver`). `.game` tem `scroll-margin-top: 100vh` de propósito: sem
  isso, abrir `/jogos/#damas` rolava a página até a seção e escondia o título e as abas.
- **Canvas e tema:** o carrinho lê as cores das variáveis CSS (`--surface-2`, `--accent`...) e redesenha quando
  `data-theme` muda. Só os outros carros e a barreira têm cores fixas, que funcionam nos dois temas.
- **Personalização do terminal:** `term-prefs` guarda `{layout, bg, fg, font}`. O layout vai em
  `data-layout` no `.term` (`classic`, padrão; `full`; `minimal`, sem barra nem borda, mas com a engrenagem
  visível para voltar). Cores e fonte viram as variáveis `--term-bg`, `--term-fg` e `--term-font` no `.term`,
  com as cores do tema como plano B; as fontes ficam no objeto `FONTS` de `terminal.js`. As bolinhas da
  barra são as únicas cores fixas de propósito (`#ff5f56`, `#ffbd2e`, `#27c93f`).
- **Animações do terminal:** use o `sleep()` de `terminal.js`. Ele respeita `prefers-reduced-motion`, o
  Ctrl+C (`aborted`) e a flag `fast`, que acelera só a animação em andamento quando se aperta uma tecla e é
  zerada a cada comando. Até 26/09/2026 ela ficava ligada depois do boot e todas as animações saíam sem pausa.
- **Jogos no terminal:** jogos por turno viram um `mode` (como `python` e `vim`: `play velha`); jogos em tempo
  real rodam dentro do comando, com a entrada travada (`busy`), e resolvem a promise ao terminar
  (`play carrinho`). O teclado do jogo é um `keydown` no `document`, removido no fim da partida.
- **Botão flutuante do terminal:** `<a class="term-fab">` no canto inferior direito, em `index.html` e
  `setup/index.html`, `jogos/index.html`, `curriculo/index.html` e `servicos/index.html` (não na página do terminal). Página nova deve recebê-lo também.
- **Várias páginas:** `<body data-page="setup" data-root="../">`. Fora da home, Skills e Contato levam
  para `/#topico`, e a home abre o modal pelo hash e limpa a URL.
- **Atalhos de teclado:** I (Início, fecha o modal e vai ao topo), S (Skills), C (Contato), U (Setup), E (Currículo), V (Serviços), T ou crase (Terminal) e J (Jogos). A página `/jogos` fica fora do menu,
  para ele continuar cabendo numa linha. O link "Currículo" (classe `nav-wide`) só aparece a partir de 480px: com 5 links
  o menu não cabe entre 320 e 470px. **Serviços não fica no menu** (decisão de 25/10/2026, plano de melhorias): abre pelo
  rodapé (`index.html`, `setup/`, `curriculo/` e `servicos/`), pela paleta e pelo atalho V. A classe `nav-wider` foi removida. Link novo no menu = testar as larguras antes.
  São ignorados enquanto se digita e com a paleta aberta. Cada comando fica no array `commands` de
  `script.js`, que também alimenta a paleta.
- **Copiar:** `navigator.clipboard` só existe em HTTPS, então há um plano B com `execCommand`. Os
  botões usam `data-copy` com delegação de eventos, para funcionarem também dentro dos modais.
- **Contatos protegidos** (itens 36 e 49): o telefone e o e-mail do Yahoo **não podem aparecer em texto puro** em
  nenhum arquivo publicado (HTML, JS, `cli`, comentários). Eles e o Gmail ficam em base64 no objeto `Contacts` de
  `script.js` (`window.Contacts`), e **nenhum e-mail aparece na página aberta** (pedido do Lucas em 24/10/2026, pelo alerta
  "Plaintext email" do makemefindable, que roda o JavaScript). O HTML só marca o lugar com botões "mostrar":
  `data-contact="gmail"`, `"yahoo"` ou `"phone"`, trocados pelo link e pelo "copiar" no clique. O link "email" do rodapé é
  `<a href="(raiz)#contato" data-mailto="gmail">`, que abre o e-mail sem mostrá-lo, e o cabeçalho do PDF do currículo
  recebe o Gmail no `beforeprint` (`data-print-contact`). O terminal usa o mesmo objeto, porque o `DOMParser` não roda
  scripts: `revealEmails(home)` no `loadData` e o comando `telefone`. O Gmail continua em texto puro só no `cli` (curl
  não tem clique) e no JSON-LD do `/curriculo` (para o Google), por decisão do Lucas: ele já é público nos commits.
- **Setup:** cada categoria é uma `<section class="paper-section" id="...">` com `<h2>` e
  `<ul class="items">`. Cada item é `<li><span class="item-name">Nome</span><span class="item-tag">#rotulo</span></li>`,
  com a tag em minúsculas, sem acento e com hífen (`#apoio-de-pulso`). O notebook fica num
  `<details class="featured">` com `<dl class="specs">`. Ao criar uma categoria, adicione também o link
  no sumário (`<aside class="toc">`). O modo Grade é a classe `is-grid` nas `.items`, controlada pelo `script.js`.
- **Transição entre páginas:** `@view-transition { navigation: auto; }` em `style.css` (View Transitions entre documentos).
  Logo, links do menu (`nav-1` a `nav-6`, pela posição), `.header-actions` (um bloco só, preso à direita, porque tema e
  paleta trocam de ordem entre os cabeçalhos) e o `.term-fab` têm `view-transition-name` e deslizam entre o cabeçalho da
  home e o das páginas `.paper-page`, em **0,5 s** com `cubic-bezier(0.65, 0, 0.35, 1)` (o Lucas achou 0,35 s rápido
  demais, parecendo quebra de layout). **Nomes repetidos numa página cancelam a transição inteira**: não dar
  essas classes a um segundo elemento visível. Desligada com `prefers-reduced-motion`.
  **O Firefox (o navegador do Lucas; testado na 157) não tem a transição entre documentos**: para ele há um plano B em
  `script.js` (fim do arquivo, só quando `window.CSSViewTransitionRule` não existe). No `pagehide`, guarda no
  `sessionStorage` (chave `nav-header`) a posição do logo, dos links e dos botões; na página nova, cada peça desliza do
  lugar antigo (FLIP com `element.animate`, mesma duração e curva), animando só `transform`, `opacity` e `color` para
  nada mudar o layout no meio. Os links saem da cor antiga e de uma escala única (a menor razão entre a largura antiga e
  a nova), para o texto mudar de tamanho por igual sem encostar no vizinho; o conteúdo da página surge aos poucos. Só roda até 3 s depois de sair de outra página.
  Para testar: o painel oculto e o `--dump-dom` do headless não disparam a transição. No Chrome, usar o headless pelo CDP
  (Node 22 tem `WebSocket`); no Firefox, `firefox --headless --remote-debugging-port` com WebDriver BiDi, abrindo uma aba
  nova (`browsingContext.create`) e com `MSYS_NO_PATHCONV=1` no Git Bash, que transforma `/` em caminho do Windows.
- **`matchMedia` sempre como `window.matchMedia?.(...)`** (item 49): robôs de análise que rodam a página no jsdom (como o
  makemefindable) não têm `matchMedia`, e a chamada direta virava erro de JavaScript na nota do site. Pelo mesmo motivo,
  código que usa canvas confere se o `getContext` devolveu algo. Para testar: jsdom com `runScripts: "dangerously"` e
  `resources: "usable"`, lendo os erros pelo `VirtualConsole` (os avisos "Not implemented" são do próprio jsdom).
- **PWA (item 51, 16/11/2026):** o `script.js` registra o `/sw.js`. No install, ele guarda as 6 páginas, a `/offline/`, os
  CSS/JS com `?v=`, as fontes e os ícones (listas `PAGES`, `VERSIONED` e `FILES`). Páginas: **rede primeiro** (online sempre
  vem a versão nova; offline, a cópia guardada ou a `/offline/`). CSS/JS com `?v=`: cache primeiro. Outros arquivos do site:
  devolve o guardado e atualiza por trás. Não mexe em outros domínios (API do GitHub), em pedidos `cache: "no-store"` (o
  `ping` do terminal) nem em URLs com outra query. O `build.mjs` troca as linhas `const VERSION = "dev";` (o `?v=` dos CSS/JS)
  e `const BUILD = "dev";` (hash de todos os arquivos) no `dist/sw.js`, então qualquer deploy instala um service worker novo,
  que apaga o cache antigo (`le-<build>`). **Com `"dev"` (servidor local sobre `site/`) o service worker não guarda nada**,
  para não servir CSS velho; para testar o offline, use o build (`-d dist`) e desligue o servidor. O comando "Instalar o site
  como app" só entra na paleta quando o navegador dispara o `beforeinstallprompt` (Chrome, Edge, Android); no Firefox e no
  Safari a instalação fica no menu do navegador. O CSP já tinha `worker-src 'self'` e `manifest-src 'self'`.
- **Acessibilidade:** foco preso dentro do modal com Tab e devolvido ao elemento de origem ao fechar;
  `aria-current="page"` no menu; `prefers-reduced-motion` desliga as animações.

## Preferências do Lucas

- **Nunca inventar conteúdo pessoal:** frases de apresentação, experiências, itens ou comentários. Na
  apresentação ele pediu só nome, cargo e stack, sem frases. Quando faltar informação, pergunte.
- **Corrigir nomes de produtos e títulos**, e sempre avisar o que foi corrigido. Exemplos: Logitech,
  Faber-Castell EcoLápis, Pentel EnerGel, John Wick, Baby Driver, Zack Snyder, The Glenlivet, Sestini e
  10.000 mAh. Se não tiver certeza de um nome, pergunte antes de publicar. Foi assim com o "Trpad", que
  era o TinyRetroPad.
- **Visual de README só na home:** telas novas não repetem o bloco de arquivo (`nome.md` com borda). Seguem o
  design do `/setup` (ver Visual).
- Não publicar funcionalidade vazia (como um modal só com "Em breve"). Fazer o commit local e esperar o
  conteúdo.
- Os commits vão direto para a `main` e são enviados logo, o que publica o site. Quando um PR foi
  pedido, não havia branch separada, e o Lucas preferiu manter assim. Se ele pedir PR, crie a branch
  antes de commitar.
- Dados privados de planilhas (como anotações de empréstimo na coluna OBS) não vão para o site.

## Fluxo de trabalho (Windows)

- **Shell:** PowerShell 5.1. Mensagens de commit com aspas quebram no `-m`; escreva a mensagem num
  arquivo e use `git commit -F arquivo`.
- **Caminhos longos:** se a pasta tiver caminho longo, rode `git config core.longpaths true`.
- **Servidor local:** `py -m http.server 5500 -d site` na raiz do projeto (ou `node scripts/build.mjs` e `-d dist`, para testar o build) (neste PC o comando `python` não existe; use o `py`). A config de preview fica em
  `.claude/launch.json`, que está no `.gitignore`.
- **Versão dos arquivos (automática desde 25/10/2026):** no código-fonte, os HTMLs pedem os CSS/JS com `?v=dev`. O
  `scripts/build.mjs` troca o `dev` por um hash do conteúdo de **todos** os CSS e JS, igual em todas as páginas. **Não é mais
  preciso aumentar o `?v=` à mão.** Arquivo CSS/JS novo num HTML: use `?v=dev`. A versão é única porque os jogos repassam o `?v=`
  de um arquivo para outro (`damas-ia.js` → `damas-worker.js`). Histórico: no GitHub Pages (`max-age=600`), esquecer de trocar a
  versão quebrou o botão de tema em 26/09/2026.
- **Testar a IA (item 52) localmente:** o `py -m http.server` não roda as Functions (o `ask` avisa isso). Crie um `.dev.vars`
  na raiz com `GEMINI_API_KEY=...` (está no `.gitignore`), rode `node scripts/build.mjs` e `npx wrangler pages dev dist`
  (abre em http://localhost:8788). Nada entra no repositório: o `npx` baixa o wrangler só na hora.
- **Cache no teste local:** o navegador reaproveita `style.css` e `script.js` antigos. Antes de testar, force
  com `fetch(url, {cache: 'reload'})` ou troque o `href` com `?v=`. Isso já causou vários falsos alarmes.
- **Painel de navegador oculto:** quando o painel está escondido, o Chromium congela a renderização, e
  rolagem e screenshots falham. Verifique pelo DOM (medidas e contagens) antes de concluir que há bug.
  Transições CSS também congelam: ao medir cores depois de trocar o tema, desligue as transições
  (`*{transition:none!important}`) ou a medição mostra a cor antiga. `IntersectionObserver` e
  `requestAnimationFrame` também param, então prefira lógica baseada em eventos de rolagem.
- **Testar sem navegador:** o Lucas não usa a extensão Claude in Chrome. Os testes de 26/09/2026 foram
  feitos com **jsdom** instalado na pasta temporária da sessão (fora do repositório, que não tem dependências),
  contra o `py -m http.server 5500`: canvas trocado por um objeto vazio, `requestAnimationFrame`/`setTimeout`
  controlados à mão e "pilotos automáticos" para os jogos. Isso testa lógica e DOM, não o visual; avise o
  Lucas do que não foi visto num navegador de verdade.
- **Testar os dois temas:** troque `document.documentElement.dataset.theme` entre `light` e `dark` e rode o
  checklist em cada um.
- **Conferir o deploy:** depois do push, consulte o site com `curl.exe -s "https://lucasemanuel.com.br/...?t=aleatorio"`
  até o conteúdo novo aparecer.
- O `gh` CLI não está instalado. O Git usa o Git Credential Manager.

## Checklist de testes visuais

Testar em **1920×1080**, **1366×768**, **375×812** e **320×640**:

- sem rolagem lateral (`document.documentElement.scrollWidth === innerWidth`);
- README abaixo da primeira tela na home;
- os links do menu numa linha só: 5 a partir de 480px, 4 abaixo disso (abaixo de 360px o menu é compactado);
- modais cabendo na tela, com rolagem interna quando necessário.

## Pendências abertas

- Cadeira do setup: modelo ainda não informado.
- "Wh" no suporte de headset: confirmar se é a marca.
- Serviços: o "google" da lista de apps do Plano 2 (ficou de fora até o Lucas confirmar se é o Chrome, já listado, ou outro app).
- Currículo: data, carga horária e link de verificação dos cursos (e o emissor do "HTML & CSS"); atividades de cada
  experiência; confirmar o nome "Atlassian Workspace"; editora do livro *Competente o Suficiente* (Fabio Akita), ainda sem editora.
- **Segurança (`site/_headers`, desde 27/10/2026):** o CSP só permite recursos do próprio site (mais `connect-src` para
  `api.github.com`, usado pelo terminal). **Proibido:** `<script>` inline, `<style>` inline, atributo `style=""` no HTML ou via
  `setAttribute`, `on*=""` e recursos de terceiros sem atualizar o CSP. Mudar `.style.x` pelo JavaScript é permitido.
  Recurso novo de fora = nova origem no `_headers`, no mesmo PR, testada no preview (console sem `Refused to`). HSTS começa com
  `max-age=86400`; aumentar para 1 ano depois de semanas sem problema (decisão do item 49). O `/api/perguntar` é do próprio
  domínio, então já está coberto pelo `connect-src 'self'`.
- **IA do terminal (item 52):** falta o Lucas criar a chave no Google AI Studio e cadastrá-la como segredo `GEMINI_API_KEY`
  no Cloudflare Pages (produção e preview). Sugerido: restringir a chave à "Generative Language API" no Google Cloud e criar
  uma regra de rate limiting no Cloudflare (WAF) para `/api/perguntar`. A função já limita 8 perguntas por minuto por IP em
  cada instância, aceita até 500 caracteres e recusa outras origens.
- **Lembrete ao implementar o Cloudflare (item 40):** o HSTS foi ligado em 27/10/2026 (curto); falta o Lucas decidir
  o analytics (GA4 ou sem cookies). Os prós e contras estão em "HSTS" e "GA tags", no checklist do item 49.

## Histórico resumido

1. Site estático criado com hero, README (skills e contatos), paleta Ctrl+K e deploy no GitHub Pages.
2. DNS migrado da Vercel para o Registro.br; HTTPS emitido e forçado.
3. Atalhos I/S/C; hero ajustado para esconder o README; plano B para copiar fora do HTTPS.
4. Skills e Contato passaram a abrir em modal em vez de rolar a página.
5. Página `/setup` com Notebook, Periféricos, Mesa, Áudio, Mobile, Papelaria e Ferramentas; atalho U.
6. Curiosidades & indicações: 45 livros (abas "Meus livros" e "PDF" da planilha `D:\Control Spreadsheets\Livros LCS.xlsx`),
   9 séries, 14 filmes e 9 produtos, num modal com barra de atalhos de seção.
7. Tipografia maior em monitores; ROADMAP.md com 21 itens, incluindo a área administrativa (item 21).
8. Item 22 (fonte Verdana) no roadmap; CLAUDE.md criado.
9. **Curiosidades & indicações removido do site** a pedido do Lucas. Não recriar sem ele pedir. Se pedir
   de volta, o conteúdo e o código completos estão no commit `71df592` (`git show 71df592`).
10. Roadmap ampliado até o item 30 (terminal, currículo, visual do akitaonrails.com no setup, temas, idiomas,
    XML/JSON e jogos). Fonte trocada para Verdana, com títulos dos tópicos em Times New Roman (item 22).
11. Página `/setup` refeita com a identidade visual do akitaonrails.com (item 26), mantendo as fontes.
    Logo depois, o Lucas pediu o fundo escuro do resto do site no lugar do creme.
12. Tema claro/escuro/sistema no site todo (item 27), com o creme e o ferrugem no claro e o README da
    home em estilo de primeira página do New York Times no tema claro.
13. Versão nos arquivos (`?v=`) depois que o cache misturou versões e quebrou o botão de tema (item 17).
14. Terminal: botão flutuante no canto inferior direito, painel com 3 layouts, cores de fundo e letras e
    fonte, e bolinhas vermelha/amarela/verde na barra (commit `cbfe725`).
15. Jogo da velha (item 30): página `/jogos` com 3 níveis (minimax no Impossível), escolha de X/O e de quem
    começa, placar salvo, e o comando `play velha` no terminal (commit `298cf0b`). Em seguida, correção das
    animações do terminal, que tinham ficado sem pausa (`742ff52`).
16. Jogo de carrinho infinito na página `/jogos`, com recorde salvo (`35fb955`). O Lucas avisou que o link do
    carrinho mostrava o jogo da velha (o carrinho ficava abaixo, na mesma página), e a página ganhou abas,
    um jogo por vez (`b400f09`). Depois, versão em texto do carrinho no terminal, `play carrinho` (`f99a828`).
17. Damas 6×6 (item 30) com regras brasileiras completas, IA minimax com alfa-beta num Web Worker, 3 níveis,
    placar e `play damas` no terminal. Os jogos ficaram maiores no computador: jogo à esquerda, do tamanho da
    altura da tela, e opções à direita. Testes feitos com o **Chrome headless** (`chrome.exe --headless=new
    --screenshot` e `--dump-dom`), com páginas de teste que carregam o site em `<iframe>` do tamanho exato
    da tela (a `--window-size` do headless não bate com o viewport) e jogam partidas clicando nas casas. Use
    um `--user-data-dir` novo a cada rodada, senão o cache serve HTML antigo.
18. Currículo (item 24): página `/curriculo` com os dados do currículo e da planilha de livros enviados pelo Lucas,
    atalho E, link no menu a partir de 480px, PDF pela impressão, JSON-LD e comando `curriculo` no terminal.
    Testado no painel de navegador do app (Claude Browser): telas em 1366 e 375px, tema claro, menu nas 6 páginas
    em 320/375/1366/1920px (medidas em `<iframe>`) e o PDF simulado copiando as regras de `@media print` para a tela.
19. Serviços (item 37): página `/servicos` com desenvolvimento, formatação de PC em 4 planos (R$ 25 a R$ 100, cada
    cartão com a lista completa do que inclui), configuração de PC, celulares, eletrônicos e eletrodomésticos, impressoras e scanners, e contato (WhatsApp
    com clique e e-mail). Atalho V, comandos na paleta e link no menu a partir de 820px. Menu medido com o Chrome headless
    em `<iframe>` de 320 a 1920px nas 7 páginas.
20. Currículo: DoctorSaaS (Analista de Suporte e Sucesso do Cliente, Lages-SC, desde Out 2026) no topo da experiência; e-paper
    e FizPay encerradas em Out 2026 (atuais primeiro, depois as encerradas). No JSON-LD, `worksFor` ficou só com DoctorSaaS e Plant Evolution. Grafia oficial: DoctorSaaS (como no site da empresa).
21. Plano de melhorias (25/10/2026): fluxo por PR com a `main` protegida, licença MIT, Serviços fora do menu,
    `.mmf` removido, DNS no Cloudflare, hospedagem no Cloudflare Pages, pasta `site/` e build com versão automática.
22. PWA (item 51, 16/11/2026): manifesto, ícones, service worker com página offline e comando de instalação na paleta.
    Testado com o Chrome headless (puppeteer) sobre o `dist/` com o CSP do `_headers`: instalável, sem erros no console,
    todas as páginas e o Web Worker das damas abrindo com o servidor desligado, e atualização do cache a cada build.
23. IA no terminal (item 52, 23/11/2026): Pages Function `functions/api/perguntar.js` com a API gratuita do Google Gemini e o
    comando `ask`. Testado com o Node (função com o Gemini simulado e o `dist/` real como contexto), jsdom (comando no
    terminal) e `wrangler pages functions build`. Falta testar com a chave de verdade no preview.

# CLAUDE.md — Murdyx (pasta e repo `Murdyx`; antes Murdoku/`SudoMurder`)

Repositório **público**: nada de dados pessoais, chaves, servidores ou caminhos com nome de utilizador. Notas privadas só em `CLAUDE.local.md` (ignorado).

## Objetivo
Companion web **não oficial** do livro «Murdoku — 80 Crimes para Resolver»: grelha de dedução interativa para os casos, regras e resoluções.
https://murdyx.4online.pt · só Web, sem login, sem base de dados. Descrição e formato dos dados: `README.md`.

## Stack e ficheiros
Site estático (HTML, CSS, JavaScript em módulos ES), sem build. Fonte Inter pelo Google Fonts.
- `index.html`, `vercel.json` (`cleanUrls`, sem barra final).
- `assets/app.js`: rotas por `#/` (`casos`, `regras`, `treino`, `caso/<id>`), grelha e persistência.
- `assets/data.js`: `CASES`, `TUTORIAL_CASE`, `BONUS_CASES`; `rules.js`: regras; `walkthroughs.js`: resoluções por id de caso.
- `assets/boards.js`: tabuleiros por caso (divisões, objetos, janelas, solução) e objetos não ocupáveis (`NONOCC`); formato no topo do ficheiro.
- `assets/pages/`: imagens das páginas dos casos; `assets/styles.css`; `assets/icons/`.
- `brand/icones/`: kit de ícones gerado em `~/Code/4online/brand/icones-apps` (não editar à mão).
- `tools/`: scripts Node locais (não fazem parte do site).

## Comandos
```sh
npx serve .                 # dev (ou qualquer servidor estático)
node tools/smoke.mjs        # teste: rotas principais e um clique na grelha, com jsdom; sai com 1 se falhar
node tools/rpdf.mjs <pdf> page <n> [escala]
node tools/rpdf.mjs <pdf> crop <n> <sx> <sy> <sw> <sh> <saida.png> [escala] [largura] [LxC]
```
Não há lint nem build. `npm test` não serve (é o texto por omissão).
`package.json` e `package-lock.json` estão no `.gitignore`: servem só as ferramentas locais (num clone novo: `npm i jsdom mupdf @napi-rs/canvas`).
Correr as ferramentas na raiz do repo. `rpdf.mjs … page` grava em `tools/pages/x.png` (ignorado; a pasta tem de existir).

Deploy de produção na Vercel (só a pedido do Pedro ou pelo botão do Deployx; o push não publica, regra de 06/12/2026): serve a pasta tal como está; confirmar em https://murdyx.4online.pt.

## Regras e armadilhas
- O conteúdo dos puzzles pertence aos autores e à editora. Acrescentar mais material do livro ou de terceiros é decisão do Pedro.
- O progresso vive em `localStorage` (`md.grid.<id>`, `md.guess.<id>`, `md.solved.<id>`): mudar chaves ou ids apaga o progresso dos jogadores.
- Visual: vidro neutro sobre fundo preto com manchas, **vermelho como cor do jogo e só tema escuro**. É o estado atual, com a confirmação do Pedro
  pendente em `~/Code/PROGRESSO-GERAL.md` («Perguntas para o Pedro»): não mudar sem resposta.
- Caso novo ou corrigido: confirmar `data.js`, `boards.js` e `walkthroughs.js` com o mesmo id e correr o teste.
- A raiz é publicada. `.vercelignore` exclui `CLAUDE*.md`, `AGENTS.md`, `README.md` e `tools/`; ficheiro de trabalho novo acrescenta-se lá.

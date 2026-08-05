# startbootstrap-sb-admin-2

Fork estático do template Bootstrap admin **SB Admin 2** (Start Bootstrap / Blackrock Digital,
MIT). Não é uma aplicação da Apoia.se com lógica de negócio: sem backend, sem persistência, sem
pipeline de deploy próprio — é um esqueleto de UI (LESS + jQuery + gulpfile) mantido no GitHub da
org, presumivelmente como ponto de partida/histórico de dashboard, sem uso ativo confirmado.

## Comandos

```bash
npm install && bower install    # bower_components/ não é versionado
npm run gulp    # ou: node_modules/.bin/gulp — task default: minify-css + minify-js + copy
node_modules/.bin/gulp dev      # browserSync + watch de less/js/pages, servidor local
npm start        # http-server na raiz
```

Não há suíte de testes, lint ou CI configurado além dos quality gates deste rollout.

## Arquitetura

- `js/sb-admin-2.js` — único script custom: inicializa `metisMenu` no sidebar, recalcula altura
  mínima do `#page-wrapper` em load/resize (breakpoint 768px) e marca o item de menu ativo pela
  URL atual.
- `less/sb-admin-2.less` (+ `variables.less`, `mixins.less`) — tema sobre o Bootstrap 3.3.7,
  compilado para `dist/css/` pelo `gulpfile.js`.
- `gulpfile.js` — pipeline de build: LESS→CSS, minificação CSS/JS com banner de licença
  (dados de `package.json`), e task `copy` que espelha `bower_components/` (não versionado) para
  `vendor/` conforme `bower.json`.
- `pages/*.html` (13 páginas) + `index.html` (redirect) — showcase estático dos componentes
  Bootstrap/plugins; `data/flot-data.js` e `data/morris-data.js` alimentam só as páginas de
  gráficos com dados fictícios.
- `vendor/` e `dist/` — bibliotecas de terceiros vendoradas (Bootstrap, jQuery, DataTables, Flot,
  Font Awesome, metisMenu, Morris.js, Raphael) e o build output compilado. Conteúdo genuíno do
  repositório, mas **não código do projeto** — por isso excluído do grafo estrutural
  (`graphify-out/`) e representado no knowledge graph (`.understand-anything/`) como dois nós
  agregados em vez de expandido arquivo a arquivo.

## Contexto de domínio

Sem contexto de domínio Apoia.se mapeado — nenhuma referência a Fazedor/Apoiador/Repasse ou a
outros repos da frota encontrada no código. Ver `apoiase-context-layer` → `engineering/repos_map.md`
para confirmar se este repo tem uso ativo ou é candidato a arquivamento.

## Convenções

- Commits: inglês, mensagens curtas do histórico original do template.
- Branches: durante o rollout NA-598, `big-picture/NA-598-*`.
- Build só via `gulpfile.js` — não editar `dist/` ou `vendor/` manualmente (são gerados).

## Production Readiness

Checklists por escopo em `docs/prc/`. Achado principal: repo sem qualquer gate de segurança/CI
antes deste rollout; sem runtime AWS identificado (é ativo estático, não há deploy mapeado).

## Knowledge graph

- `graphify-out/graph.html` (interativo) · `graphify-out/GRAPH_REPORT.md` (17 communities,
  a maioria triviais — uma comunidade por página de showcase)
- `.understand-anything/knowledge-graph.json` (17 nós, 5 layers, tour de 5 passos) — descreve o
  projeto incluindo `vendor/`/`dist/` como nós agregados (ver Arquitetura acima)


<!-- codegraph:start -->
## CodeGraph

Este repositório tem índice CodeGraph versionado em `.codegraph/codegraph.db`.
Use-o ANTES de `grep`/`find` ou de abrir arquivos quando precisar entender ou
localizar código:

- **MCP** (quando disponível): `codegraph_explore` responde a maior parte das
  perguntas sobre código numa chamada só — devolve o fonte verbatim dos símbolos
  relevantes e os call paths entre eles, incluindo os saltos de dispatch dinâmico
  que o `grep` não acompanha. Cite um arquivo ou símbolo na query para ler o
  fonte atual numerado por linha.
- **Shell** (sempre funciona): `codegraph explore "<símbolos ou pergunta>"`.

O índice acompanha o repositório, então um clone novo já consulta o grafo sem
precisar rodar nada antes. Ele reflete o commit em que foi gerado: depois de
mudar código, `codegraph sync .` atualiza o índice local e `codegraph index .`
reconstrói do zero. Regerar o `.db` versionado é opcional — vale a pena junto de
mudanças estruturais, não é pré-requisito para trabalhar aqui.
<!-- codegraph:end -->

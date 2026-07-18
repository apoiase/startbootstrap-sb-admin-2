# Production Readiness Checklist (PRC)

Checklists de prontidão por escopo deste repo. Cada subpasta cobre um
escopo com um `PRC.md`: o que precisa ser verdade pra este repo ser
considerado production-ready naquele escopo, com o **status atual honesto**.

Adaptado do modelo "Production Readiness Checklist — Nova APOIA.se" (tiers
Copper/Silver/Gold). Este repo é um fork de template estático sem deploy
mapeado — os tiers colapsam numa única coluna, e boa parte dos escopos
(AWS, observabilidade) tende a ficar vazia por não haver runtime.

## Convenções

- Um escopo por pasta: `docs/prc/<escopo>/PRC.md`
- IDs de item: `<PREFIXO><n>` (ex.: `GH1`, `AWS3`) — estáveis,
  referenciáveis em PRs e no Jira
- Status: `[x]` feito · `[ ]` gap · todo item desmarcado deve referenciar
  uma task Jira quando houver trabalho planejado
- Exceções aceitas vivem na seção "Exceções aceitas" de cada escopo, com
  justificativa e data — item desmarcado sem exceção registrada é gap aberto
- Validadores: DEV (time dev) · SRE (infra) · SEC (segurança)

## Escopos

| Escopo | Cobre |
|---|---|
| [`github/`](github/PRC.md) | Config do repo, Actions, fluxo de PR, quality gates |
| [`aws/`](aws/PRC.md) | Runtime AWS (nenhum identificado) |
| [`observability/`](observability/PRC.md) | Logs, erros, alertas, métricas |
| [`security/`](security/PRC.md) | Scanning, higiene de secrets, acesso |

## Nota de escopo (NA-598)

Repo mapeado do zero (sem mapeamento anterior no Bitbucket) — é um fork de template estático,
candidato a revisão de arquivamento. Ver `apoiase-context-layer` para confirmar uso ativo.

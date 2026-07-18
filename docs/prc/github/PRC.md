# PRC — GitHub (repo, Actions, fluxo de PR)

Status em 2026-07-18. Validador: SRE.

## Checklist

- [x] **GH1** — Quality gates de PR via Actions (`.github/workflows/quality-gates.yml`, criado
  neste rollout — o repo **não tinha nenhum workflow**): gitleaks + Semgrep (`p/javascript` +
  `p/security-audit`) + Trivy fs. **Todos consultivos** (`continue-on-error: true`)
- [x] **GH2** — Pipes/imagens de terceiros pinados em versão exata nos gates novos
  (`zricethezav/gitleaks:v8.30.1`, `semgrep/semgrep:1.169.0`, `aquasec/trivy:0.72.0`)
- [ ] **GH3** — Sem template de PR (`.github/pull_request_template.md`) — considerar se o repo
  continuar recebendo PRs
- [ ] **GH4** — Sem step de review agentic no PR — requer secret de API do provedor de LLM
  configurado no ambiente GitHub; pendente decisão/infra
- [ ] **GH5** — Branch protection na `master`: não verificável só pelo código, checar via API/UI
- [ ] **GH6** — Renovate/Dependabot: recomendação aberta, não configurado
- [ ] **GH7** — Decidir arquivamento: repo é fork de template estático sem lógica de negócio nem
  runtime identificado — avaliar se deve continuar recebendo manutenção ou ser marcado
  `archived` no GitHub (fora do escopo deste rollout, registrar para follow-up)

## Exceções aceitas

| Item | Justificativa | Data |
|---|---|---|
| — | — | — |

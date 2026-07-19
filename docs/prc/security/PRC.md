# PRC — Security (scanning, higiene de secrets, acesso)

Status em 2026-07-18. Validadores: SEC + SRE.

## Checklist

- [x] **SEC1** — Secret scanning no PR (`gitleaks:v8.30.1`, `.github/workflows/
  quality-gates.yml`, criado neste rollout)
- [x] **SEC2** — SAST no PR (Semgrep `1.169.0`, `--config p/javascript --config p/security-audit`)
- [x] **SEC3** — SCA no PR (Trivy fs `0.72.0`, `HIGH,CRITICAL`, consultivo)
- [x] **SEC4** — Revisão manual do código (README, package.json, bower.json, HTML, JS, LESS): sem
  segredo/credencial hardcoded encontrado. `pages/login.html` é formulário estático sem submit
  real, sem chave/senha embutida
- [ ] **SEC5** — DevDependencies (`gulp` 3.x, `browser-sync`, `gulp-uglify` etc.) e dependências
  Bower vendoradas (Bootstrap 3.3.7, jQuery, datatables 1.10.4, morrisjs 0.5.1) estão **muito
  desatualizadas** (jQuery/Bootstrap 3 sem patch de segurança há anos) — Trivy fs não escaneia
  bower/vendor copiado estaticamente; considerar Retire.js ou revisão manual se o repo continuar
  ativo
- [ ] **SEC6** — Renovate/Dependabot: recomendação aberta, não configurado

## Exceções aceitas

| Item | Justificativa | Data |
|---|---|---|
| — | — | — |

# DevSecOps Field Guide: free samples

Free, working samples from **DevSecOps Field Guide: From First Pipeline to Production-Ready Security** (Edition 2.0) by ENNLIGHT Academy.

| File | What it is |
|---|---|
| `.github/workflows/secret-scan.yml` | A least-privilege, SHA-pinned GitHub Actions workflow that fails on leaked secrets (Gitleaks) |
| `.gitleaks.toml` | Gitleaks config: all default rules, with test fixtures allow-listed |
| `.github/dependabot.yml` | Weekly updates for GitHub Actions and the sample app's Python requirements |
| `checklists/pr-security-checklist.md` | A pull request security review checklist |
| `self-assessment-lite.csv` | A 9-question DevSecOps maturity quick-check (one question per domain); score each 0–2 |
| `sample-app/` | A minimal Python service used to test the pipeline |

Tool versions were current in December 2026. Check for newer releases before use.

## The full guide

The guide has 17 modules, 12 hands-on labs (Labs 3–12 tested automatically), a full 27-question self-assessment with a 30/60/90-day rollout, 65 interview Q&As, and a 20-file templates pack (reference pipeline, Kubernetes and Terraform baselines, incident runbooks and forms):
https://ennlighteacademy.gumroad.com/l/sjfni

## Licence

The samples in this repository are released under the MIT Licence (see `LICENSE`). The guide itself and its full templates pack are not included and are not covered by this licence.

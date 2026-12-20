## Summary

<!-- Describe what this PR changes and why. Reference the related issue if applicable (e.g., Closes #12). -->

## Module

- [ ] `packages/contracts` (requires schema regeneration + `make verify`)
- [ ] `packages/clinical-engine`
- [ ] `packages/crdt-sync`
- [ ] `services/phc-hub`
- [ ] `services/ml-pipeline`
- [ ] `apps/field-pwa`
- [ ] `apps/watch-companion`
- [ ] `apps/android-app`
- [ ] `apps/presentation`
- [ ] Docs / CI / Root config

## Checklist

- [ ] PR title follows Conventional Commits (`feat(scope): summary`)
- [ ] `make lint` (`ruff check .`) passes with zero errors
- [ ] `make test` (`pytest -v`) passes locally
- [ ] `make verify` passes locally (if contracts or core packages were touched)
- [ ] Zero PyTorch / CUDA / TensorFlow bloat introduced
- [ ] Clinical safety floor respected (SLM/ML never overrides deterministic danger-sign triage)
- [ ] Tested offline / Airplane Mode behavior (where applicable)

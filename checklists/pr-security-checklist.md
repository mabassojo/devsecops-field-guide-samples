## Pull request security review checklist

Use it for changes that touch authentication, data access, infrastructure, pipelines or dependencies.

- [ ] Authorisation is checked on the server for every new endpoint or action
- [ ] Inputs are validated, and queries are parameterised
- [ ] No secrets, tokens or personal data in code, logs or error messages
- [ ] New dependencies are needed, maintained, and pass SCA
- [ ] Workflow changes keep least-privilege `permissions:` and SHA-pinned actions
- [ ] No untrusted `${{ }}` values inside `run:` scripts
- [ ] Infrastructure changes pass IaC scanning, and the plan was reviewed
- [ ] Containers still run as non-root with pinned base images
- [ ] Security-relevant events are logged
- [ ] Automated checks (SAST, SCA, secrets, IaC) passed, or exceptions are approved

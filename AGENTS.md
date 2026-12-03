# AGENTS.md

Guidance for AI coding assistants working in this repository.

## GitHub Workflows

- **No `${{ }}` inside `run:`:** Actions pastes the value into the script before bash parses it, so an input, branch, tag or output with `$(...)` runs as a command (Cure53 WAL-02-008). Pass every value through `env:` and quote it (`"$LABELS"`); prefer built-ins like `$GITHUB_SHA`.
- **Terraform variables:** write tfvars as JSON with `jq` (`*.auto.tfvars.json`), never by echoing HCL: a quote or newline in an input would add variables. Not `TF_VAR_*`: remote TFC runs ignore runner env vars.

**Good:**
```yaml
- env:
    LABELS: ${{ inputs.labels }}
  run: jq -n '{labels: env.LABELS}' > runner.auto.tfvars.json
```

**Bad:**
```yaml
- run: echo 'labels="${{ inputs.labels }}"' >> .auto.tfvars
```

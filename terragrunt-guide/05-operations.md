# Part 5: Operations and Best Practices

---

## 5.1 run-all Command

```bash
# Plan all modules in dependency order
cd live/production/us-east-1
terragrunt run-all plan

# Apply all modules
terragrunt run-all apply

# Destroy all modules (reverse dependency order)
terragrunt run-all destroy

# Output from all modules
terragrunt run-all output

# Validate all
terragrunt run-all validate

# Limit parallelism
terragrunt run-all apply --terragrunt-parallelism 3

# Exclude specific modules
terragrunt run-all plan --terragrunt-exclude-dir monitoring/

# Include only specific modules
terragrunt run-all plan --terragrunt-include-dir vpc/ --terragrunt-include-dir database/

# Non-interactive (CI/CD)
terragrunt run-all apply --terragrunt-non-interactive
```

---

## 5.2 Debugging

```bash
# Debug logging
TERRAGRUNT_LOG_LEVEL=debug terragrunt plan

# Show Terragrunt's generated files
terragrunt plan --terragrunt-log-level debug 2>&1 | grep "Generated file"

# Show the working directory (where Terraform runs)
terragrunt terragrunt-info

# Render the final configuration
terragrunt render-json

# Debug dependency graph
terragrunt graph-dependencies

# Show effective inputs
terragrunt output-module-groups
```

---

## 5.3 Caching and Performance

```bash
# Terragrunt caches downloaded modules in .terragrunt-cache/
# Clear cache
find . -type d -name ".terragrunt-cache" -exec rm -rf {} +

# Use --terragrunt-source to override module source (local development)
terragrunt plan --terragrunt-source /path/to/local/modules/vpc

# Global override for all modules
export TERRAGRUNT_SOURCE="/path/to/local/modules//."
```

### Provider Cache

```hcl
# Root terragrunt.hcl — share provider cache across all modules
terraform {
  extra_arguments "plugin_cache" {
    commands = get_terraform_commands_that_need_vars()
    env_vars = {
      TF_PLUGIN_CACHE_DIR = "${get_env("HOME")}/.terraform.d/plugin-cache"
    }
  }
}
```

---

## 5.4 CI/CD Integration

```yaml
# .github/workflows/terragrunt.yml
name: Terragrunt
on:
  pull_request:
    paths: ['live/**']
  push:
    branches: [main]

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      modules: ${{ steps.changes.outputs.modules }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - id: changes
        run: |
          changed=$(git diff --name-only origin/main... | grep 'live/' | xargs -I{} dirname {} | sort -u)
          echo "modules=$changed" >> $GITHUB_OUTPUT

  plan:
    needs: detect-changes
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: |
          brew install terragrunt
          cd live/production/us-east-1
          terragrunt run-all plan --terragrunt-non-interactive

  apply:
    needs: plan
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: |
          brew install terragrunt
          cd live/production/us-east-1
          terragrunt run-all apply --terragrunt-non-interactive
```

---

## 5.5 Best Practices

| Practice | Why |
|----------|-----|
| One `terragrunt.hcl` per component | Clear ownership, isolated blast radius |
| Use `_envcommon/` for shared configs | DRY across environments |
| Use `dependency` blocks, not `data "terraform_remote_state"` | Terragrunt manages ordering; remote_state is fragile |
| Pin module versions in production | Reproducibility |
| Use `mock_outputs` on dependencies | Allow `terragrunt plan` before dependencies are applied |
| Set `skip = true` for environment-specific modules | Not every environment needs monitoring/WAF/etc. |
| Use `prevent_destroy` on stateful resources | Protect databases, S3 buckets |
| Use SOPS for secrets, never plaintext | Security |
| Separate modules repo from live repo | Modules are versioned, reusable; live is environment-specific |
| Run `terragrunt run-all plan` in CI on every PR | Catch issues early |

---

## 5.6 Migration from Vanilla Terraform

1. Create `live/` directory structure matching your environments.
2. Create root `terragrunt.hcl` with `remote_state` and `generate` blocks.
3. For each Terraform root module, create a `terragrunt.hcl` that points to the module source and passes `inputs`.
4. Remove `backend.tf` and `provider.tf` from modules (Terragrunt generates them).
5. Run `terragrunt init` in each directory — state migrates automatically.
6. Test with `terragrunt plan` — should show no changes.

---

*This completes the Terragrunt Knowledge Base.*

*Return to [Index](00-index.md)*

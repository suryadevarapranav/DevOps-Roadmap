# Part 10: Operations and Troubleshooting

---

## 10.1 Debugging

```bash
# Enable debug logging
TF_LOG=DEBUG terraform plan
TF_LOG=TRACE terraform apply       # Most verbose

# Log to file
TF_LOG=DEBUG TF_LOG_PATH=./terraform.log terraform plan

# Provider-specific logging
TF_LOG_PROVIDER=DEBUG terraform plan
```

---

## 10.2 State Surgery

```bash
# Remove resource from state (stop managing it, don't destroy it)
terraform state rm aws_instance.legacy

# Move resource in state
terraform state mv aws_instance.old module.compute.aws_instance.new

# Import existing resource
terraform import aws_instance.web i-0abc123def456

# Force unlock stuck state
terraform force-unlock <LOCK_ID>

# Refresh state from real-world (detect drift)
terraform refresh                  # Deprecated
terraform apply -refresh-only      # Preferred (shows drift, asks confirmation)
```

---

## 10.3 Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `Error acquiring state lock` | Another run in progress or crashed process | Wait, or `terraform force-unlock <ID>` |
| `Provider produced inconsistent result` | Provider bug or API eventually-consistent | Re-run plan/apply; report to provider |
| `Cycle detected in dependency graph` | Circular references | Break cycle with `depends_on` or restructure |
| `Error: Resource already exists` | Resource created outside Terraform | `terraform import` the resource |
| `ForceNew` on unexpected attribute | Provider considers change as replacement | Check provider docs; use `lifecycle { create_before_destroy = true }` |
| `Error: Invalid count argument` | count depends on unknown value | Use `for_each` with known keys, or `-target` to apply dependency first |
| `Backend configuration changed` | Backend config modified | `terraform init -reconfigure` or `-migrate-state` |
| `Provider version constraints` | Lock file conflicts | `terraform init -upgrade` |

---

## 10.4 Performance

```bash
# Targeted apply (only specific resources)
terraform apply -target=module.vpc -target=aws_instance.web

# Parallelism
terraform apply -parallelism=20    # Default is 10

# Plan with refresh disabled (faster, but may miss drift)
terraform plan -refresh=false

# Plan output for CI (saved plan, no refresh prompt)
terraform plan -out=plan.tfplan -input=false
terraform apply plan.tfplan
```

---

## 10.5 Upgrade Strategy

```bash
# 1. Read changelog for target version
# 2. Update terraform version constraint
terraform {
  required_version = ">= 1.9.0"
}

# 3. Run init with new binary
terraform init -upgrade

# 4. Run plan and review — look for unexpected changes
terraform plan

# 5. Address any deprecation warnings

# 6. Apply
terraform apply
```

### State Version Upgrades

State format changes are handled automatically. Terraform upgrades state on first write with the new version. **Always backup state before upgrading.**

---

## 10.6 CLI Reference

```bash
# Core workflow
terraform init          # Initialize working directory
terraform plan          # Preview changes
terraform apply         # Apply changes
terraform destroy       # Destroy all managed resources

# State
terraform state list    # List resources in state
terraform state show    # Show resource details
terraform state mv      # Move resource in state
terraform state rm      # Remove from state
terraform state pull    # Download remote state
terraform state push    # Upload local state to remote

# Inspection
terraform output        # Show output values
terraform show          # Show plan file or current state
terraform graph         # Generate dependency graph (DOT format)
terraform providers     # Show required providers

# Validation
terraform fmt           # Format files
terraform validate      # Validate configuration
terraform test          # Run tests

# Import
terraform import        # Import existing resource
terraform plan -generate-config-out=gen.tf  # Generate config for imports

# Workspace
terraform workspace list/new/select/delete/show

# Other
terraform console       # Interactive expression evaluator
terraform force-unlock  # Release stuck lock
terraform taint         # Mark for recreation (deprecated → use -replace)
```

---

*This completes the Terraform Knowledge Base.*

*Return to [Index](00-index.md)*

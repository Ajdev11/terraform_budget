# Terraform Budget Project

## Steps used
1. Configure AWS credentials: `aws configure` (set access key, secret, region, output).
2. Initialize Terraform: `terraform init`.
3. Format code: `terraform fmt`.
4. Validate configuration: `terraform validate`.
5. Review changes: `terraform plan`.
6. Apply changes: `terraform apply`.

## Notes
- Keep `terraform.tfstate` out of git; use remote state for sharing.
- Providers are downloaded on `terraform init`; no need to commit them.
- Ensure `C:\Terraform` (or your install path) is in PATH for the `terraform` command.***

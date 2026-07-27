# Terraform AWS Starter Kit

Production-grade Terraform foundations in 10 minutes instead of a lost day:
remote state done right, environment isolation, a multi-AZ VPC module,
automatic tagging, and pre-commit guardrails that stop bad code before it ships.

This is the layout I wish every project I'd inherited had.

Full write-up: [Five Terraform state mistakes I keep seeing] (https://dev.to/sureshbabunarayanan/five-terraform-state-mistakes-i-keep-seeing-after-13-years-and-the-fixes-4kc6)

## What's inside

```
terraform-aws-starter-kit/
├── bootstrap/            # one-time: creates the S3 state bucket (versioned, encrypted, locked down)
├── modules/
│   └── vpc/              # multi-AZ VPC: public+private subnets, IGW, optional NAT
├── envs/
│   ├── dev/              # its own state file, its own tfvars — cheap by default (no NAT)
│   └── prod/             # separate state, 3 AZs, NAT enabled
├── .pre-commit-config.yaml   # fmt + validate + tflint on every commit
├── .tflint.hcl
└── docs/DECISIONS.md     # why each choice was made
```

## Quickstart

1. **Bootstrap the state bucket (once per AWS account):**
   ```bash
   cd bootstrap
   terraform init
   terraform apply -var="state_bucket_name=yourco-tfstate-123456789"
   ```

2. **Point the environments at it:** edit `envs/dev/backend.tf` and
   `envs/prod/backend.tf`, replace `CHANGE-ME-your-state-bucket` with the
   bucket name from step 1.

3. **Deploy dev:**
   ```bash
   cd envs/dev
   terraform init
   terraform plan
   terraform apply
   ```

4. **Turn on the guardrails:**
   ```bash
   pip install pre-commit
   pre-commit install
   ```
   From now on `terraform fmt`, `validate` and `tflint` run on every commit.

## Design decisions (short version — full reasoning in docs/DECISIONS.md)

- **One state file per environment.** Dev experiments can never corrupt prod.
- **S3-native locking (`use_lockfile`).** No DynamoDB table to manage (needs TF ≥ 1.11).
- **State bucket is versioned + `prevent_destroy`.** Recoverable, and hard to delete by accident.
- **Tags via `default_tags`.** Applied at the provider level, so untagged resources are impossible.
- **NAT is a flag, off in dev.** The single biggest accidental-cost item, made deliberate.

## License

Purchased-use license: use freely in your own and your company's internal
projects. Please don't resell or redistribute the kit itself.

## Support

Questions or something not working on your setup? Email me via the store page -
I answer within 48 hours.

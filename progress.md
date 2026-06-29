# Progress Log

## 2026-06-29 — Full AWS teardown (decommission)

**Goal:** Decommission any part of the `waf-as-code` project that incurs AWS cost.
Decision: tear down **everything**, including the Terraform state bucket. Target
monthly cost: $0.

### Cost assessment (before teardown)
| Resource | Recurring cost |
|---|---|
| WAFv2 Web ACL (`waf-as-code-web-acl`) | ~$5/mo base + ~$1/mo per rule/managed group — **the real cost** |
| API Gateway REST API (`waf-as-code-demo`) | Per-request only — ~$0 idle |
| CloudWatch log group `aws-waf-logs-demo` | Negligible storage |
| GitHub OIDC provider + IAM role | Free |
| S3 state bucket `waf-as-code-tfstate-20260611030653684900000001` | Pennies/mo |

### Actions taken
1. `terraform plan -destroy` on the root config — reviewed 14 resources before
   proceeding (per CLAUDE.md hard rule: never destroy without showing the plan).
2. `terraform destroy -auto-approve` on root config → **14 resources destroyed**:
   - `aws_wafv2_web_acl.demo` + `_association.prod_stage` + `_logging_configuration.demo`
   - `aws_api_gateway_*` (rest_api, stage, deployment, method, integration,
     method_response, integration_response — 7 resources)
   - `aws_cloudwatch_log_group.waf` (`aws-waf-logs-demo`)
   - `aws_iam_openid_connect_provider.github`, `aws_iam_role.github_actions`,
     `aws_iam_role_policy_attachment.github_actions_admin`
3. `terraform destroy -auto-approve` on `bootstrap/` → **3 resources destroyed**:
   - `aws_s3_bucket.tfstate` + `_versioning` + `_public_access_block`

**Total: 17 resources destroyed.**

### Verification (post-teardown)
- WAF Web ACLs (REGIONAL): `[]`
- API Gateway REST APIs: `[]`
- waf log groups: only `aws-waf-logs-jhuk-tech-cloudfront` remains
- State bucket: gone
- IAM role `waf-as-code-github-actions`: `NoSuchEntity`

### Notes
- **Left untouched:** `aws-waf-logs-jhuk-tech-cloudfront` — belongs to a different
  project (jhuk-tech CloudFront), not this repo.
- **Terraform code is unchanged** — only live AWS infrastructure was removed.
  No git commits were made.
- AWS account: `877995959706`, region `us-east-1`.

### To redeploy later
1. `cd bootstrap && terraform apply` to recreate the state bucket.
2. Update `backend.tf` with the new bucket name.
3. From repo root: `terraform init` then `terraform apply`.

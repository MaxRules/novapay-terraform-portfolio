# NovaPay — AI-Agent-Driven Terraform Import & Remediation on AWS

**Role:** Cloud & DevOps Engineer · **Type:** hands-on engagement based on a real fintech scenario

A payments platform deployed in my own AWS account, in an engagement based on a real fintech scenario. Its legacy
payouts server, firewall and a disk existed only in the console. I brought them under Terraform without rebuilding or
restarting anything, then fixed the security risks through reviewed code, directing a team of AI agents (Claude Code).

![Solution architecture](architecture.png)

## The problem
The engineering lead's rule: "If it isn't in code, it doesn't exist." An earlier audit had found three resources
created by hand (an EC2 payouts server that pays merchants every evening, its security group and a 30 GB EBS disk),
SSH (22) and an old admin page (8081) open to the internet, and customer receipts readable by anyone with a link. The
serverless core already lived in a CloudFormation stack owned by another team.

## What I did (directing AI agents)
- Turned the lead's note into a spec file and team rules the agents follow (`CLAUDE.md`): every change is a Terraform
  plan approved by a human; import, never recreate; state in a versioned S3 bucket; no region hardcoded in code.
- Set up Terraform with a remote S3 backend, configured at `terraform init` time, nothing account-specific in the code.
- Caught the trap: the first plan wanted to create 3 resources that already existed (a second payouts server).
- Had a `terraform-engineer` agent write import blocks and fix the code (never the server) until the plan only
  imported, applied that saved plan, and reached "No changes"; a `cloud-engineer` agent confirmed the same server, never
  replaced.
- Remediated through code: closed ports 22 and 8081 (in place, no restart) and imported and turned on the S3
  public-access block of the receipts bucket without taking the bucket away from its CloudFormation owner.
- Saved the procedure as a reusable Claude Code skill (`/tf-change`), proved it on a second change, and delivered the
  fix, the skill and that change as one pull request that I reviewed and merged.

## Results
| Result | Evidence |
|---|---|
| 3 hand-built resources imported: 0 added, 0 destroyed, server never restarted | `Plan: 3 to import, 0 to add` · same instance id |
| Code and cloud in sync | `No changes. Your infrastructure matches the configuration.` |
| SSH and admin port closed, receipts blocked from public reading | `0 to add, 2 to change, 0 to destroy` · receipt link `AccessDenied` |
| Security status from red to green, platform still taking payments | status page · a new test payment |
| A repeatable change procedure | `/tf-change` skill + a second change following it |

## Evidence
| What it shows | Screenshot |
|---|---|
| The trap: a plan to create resources that already exist | ![trap](01-plan-3-to-add.png) |
| The import blocks | ![imports](02-imports.png) |
| "No changes" | ![no changes](03-no-changes.png) |
| The remediation plan and my approval | ![fix plan](04-fix-plan.png) |
| Receipts refused, security green | ![result](05-result.png) |
| The skill and the pull request | ![pr](06-skill-and-pr.png) |

## The code
`infra/` (the legacy resources with their import blocks, the receipts public-access block, the backend with no region) and
`.claude/skills/tf-change/SKILL.md`. Resource ids are replaced with placeholders.

## What I learned
- **Terraform Plan:** Always review the execution plan before applying changes to understand what will be created, modified, or destroyed and prevent unintended infrastructure changes.
- **Infrastructure Import:** Import existing running infrastructure into Terraform state carefully, then align the configuration with the actual resources to avoid unexpected changes or downtime.
- **AI Agent Direction:** AI agents produce more reliable results when guided by clear rules, structured specifications, defined skills, and explicit execution boundaries.

## Stack
Terraform · AWS (EC2, EBS, VPC security groups, S3, CloudFormation) · Claude Code · AI agents · Git/GitHub

---
Maxwell Amanor · www.linkedin.com/in/iammaxwellamanor

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).

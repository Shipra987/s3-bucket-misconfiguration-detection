# S3 Bucket Misconfiguration Detection

A hands-on cloud security lab: create a secure and a deliberately misconfigured Amazon S3 bucket (dummy data only), prove the exposure with anonymous access, detect it with **Scout Suite**, rate the findings, fix the issue and verify the fix with a re-scan.

> **Lab only.** Everything was done in my own AWS account with fake data. The test buckets and the access key were deleted after the project. Never test accounts you do not own or are not authorised to test.

## Why this matters
Publicly exposed S3 buckets have leaked data from many organisations. The cause is usually a wrong setting, not a sophisticated attack. Attackers do not browse your buckets: they guess or find bucket names from outside and send anonymous requests, so any public bucket can eventually be found. Finding and fixing them has immediate, measurable impact.

## Objectives
- Set up a least-privilege, read-only IAM identity and the AWS CLI for auditing
- Detect public exposure and analyse bucket policies, ACLs and Block Public Access
- Prove exposure with an anonymous download
- Scan with Scout Suite, interpret findings and rate severity and data-exposure risk
- Remediate, verify and document before/after evidence

## Tools
| Tool | Version / notes |
|---|---|
| Amazon S3, IAM | Region ap-southeast-2 (Sydney) |
| AWS CLI | v2, Windows, named profile `scout` |
| Python | 3.13.13, inside a virtual environment |
| Scout Suite | 5.14.0 (open source, NCC Group) |

## Workflow
1. Create a read-only IAM user (`SecurityAudit` + `ViewOnlyAccess`, no console access) and save its key as an AWS CLI profile
2. Baseline scan before any buckets exist
3. Create a **secure** bucket: Block Public Access on, ACLs disabled, versioning on, SSE-S3 encryption
4. Create a **misconfigured** bucket: Block Public Access off and a public-read bucket policy ([policy](policies/public-read-lab-policy.json))
5. Open the file URL in a private browser window to prove anonymous access
6. Re-scan with Scout Suite and analyse the findings
7. Remediate: delete the policy and turn Block Public Access back on, confirm `AccessDenied`, re-scan
8. Clean up: delete both buckets and the access key, remove the local profile

## Key commands
```bash
aws configure --profile scout                     # save the read-only key as a named profile
aws sts get-caller-identity --profile scout       # check which identity the CLI is using

python -m venv venv                               # private Python environment
venv\Scripts\activate                             # activate it (Windows)
pip install scoutsuite                            # install Scout Suite
scout aws --profile scout                         # run the scan, writes an HTML report
```

## Results
| Scan | S3 resources | Findings / Checks | S3 status |
|---|---|---|---|
| Baseline (no buckets) | 0 | 0 / 0 | Grey |
| With misconfigured bucket | 2 | 8 / 31 | Red (danger) |
| After remediation | 2 | 7 / 26 | Yellow (warning) |

*Findings = items flagged; Checks = total checks run.*

| Finding | Severity |
|---|---|
| Public read through bucket policy (`Principal: "*"`, `s3:GetObject`) | High |
| Block Public Access disabled | High |
| Server access logging disabled | Medium |
| Versioning disabled | Medium |
| Clear-text HTTP not denied (applied to both buckets) | Low to Medium |
| MFA Delete disabled | Low |

### Evidence
| Exposed | Fixed |
|---|---|
| ![Anonymous access succeeded](screenshots/14_anonymous_access_succeeded.png) | ![AccessDenied after fix](screenshots/19_accessdenied_after_fix.png) |

![Scout Suite S3 findings](screenshots/16_s3_findings_list.png)
![Finding detail](screenshots/17_finding_public_policy.png)

More screenshots are in the [screenshots](screenshots/) folder.

## What I learned
- The four layers of S3 access: Block Public Access, bucket policy, ACLs, IAM, with SCPs above them. An explicit deny wins
- `Principal: "*"` is dangerous in an Allow statement but protective in a Deny statement
- Encryption at rest is not access control: the public bucket was encrypted and still readable by anyone
- A locked-down bucket is not the same as a hardened one (the secure bucket still had logging and HTTP warnings)
- Severity depends on what data is inside, so data classification matters
- Service control policies can block a scanner even when its IAM permissions allow the action

## Limitations
- Small lab: dummy data, two buckets, one region
- Account-level guardrails blocked Scout Suite from AWS Config and Redshift in some regions, so those were not assessed
- Recommended hardening ([HTTPS-only policy](policies/deny-insecure-transport.json), versioning, logging) was not all applied

## Future work
Enforce HTTPS-only access, enable versioning and logging, turn on account-wide Block Public Access, scan all regions on a schedule, and add IAM Access Analyzer, AWS Config, Security Hub and Amazon Macie. Compare with Prowler and extend to Azure and Google Cloud storage.

## Documentation
- [Project report](report/S3_Bucket_Misconfiguration_Detection_Report.docx)
- [Presentation](report/S3_Bucket_Misconfiguration_Detection.pptx)

## Author
Shipra Suvarna - Labmentix Cybersecurity Training Program

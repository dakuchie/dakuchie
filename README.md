### Hi, I'm David Akuchie

Cloud security engineer working on workload identity, Zero Trust and threat detection across AWS, Azure and Google Cloud.

#### Featured

**[FedScan](https://github.com/dakuchie/fedscan)**: a static analyzer that finds CI/CD-to-cloud OIDC trust misconfigurations in Terraform, OpenTofu and CloudFormation. It flags federation policies that let tokens from the wrong repository, branch or pull request obtain cloud credentials, and it outputs SARIF for GitHub code scanning or acts as a CI gate.

```bash
fedscan scan path/to/repo --format sarif --fail-on high
```

#### Research

*Trusting the Pipeline: Measuring OIDC Workload Identity Federation Misconfigurations Across AWS, Azure and Google Cloud.* Submitted to *Computers & Security*. The measurement pipeline and pseudonymised dataset are in the [FedScan repository](https://github.com/dakuchie/fedscan#reproducing-the-study).

#### Focus areas

- Workload identity federation and CI/CD supply chain security
- Cloud IAM review and infrastructure-as-code scanning
- Zero Trust architecture
- Threat detection

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dakuchie/dakuchie/output/github-snake-dark.svg" />
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dakuchie/dakuchie/output/github-snake.svg" />
<img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/dakuchie/dakuchie/output/github-snake.svg" />
</picture>

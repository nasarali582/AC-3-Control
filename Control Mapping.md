# Control Mapping Spreadsheet

## AC-3: Access Enforcement

| Field | Details |
|---|---|
| Control ID | AC-3 |
| Control Name | Access Enforcement |
| Tool(s) Used | Vault, GitLab |
| How Tool Supports Control | Vault controls secret access. GitLab controls who can push code. |
| Pipeline Stage | Build, Deploy, Source Code Management |
| Gaps or Notes | Manual offboarding may be needed when staff leave. |

## Tool Breakdown

| Tool | What It Does | Pipeline Stage |
|---|---|---|
| Vault | Stores secrets and passwords. Only gives them to authorized people. | Build and Deploy |
| GitLab | Controls who can read and change code in repositories. | Source Code Management |

## Gap Analysis

| Gap | Risk | Recommendation |
|---|---|---|
| Manual offboarding | Former staff may retain access | Regular access reviews |
| No automated audit | Hard to detect unauthorized access | Schedule periodic audits |

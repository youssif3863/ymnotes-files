# Agent instructions

## GitHub Actions

Follow the owner's [GitHub Actions cost-efficiency policy](https://github.com/youssif3863/ymnotes-workbench/blob/main/policies/github-actions-cost-efficiency.md) when planning commits, pushes, pull requests, or CI changes. Batch related work and preserve essential tests, security checks and deployment safety. Obtain owner approval before changing required checks, critical deployments, infrastructure or spending. Apply the policy when creating a repository and include this reference in its agent instructions.

For CI, prefer standard Linux, cache reusable dependencies, and run only the checks affected by a change. Keep shared or uncertain inputs under full testing. Preserve required results and avoid duplicate push/PR checks. Cancel only obsolete read-only CI. Critical deployments and database migrations must run to completion. Compare run counts, durations and rounded job minutes before and after changes.

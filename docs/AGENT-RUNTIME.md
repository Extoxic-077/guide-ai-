# Agent runtime integration

This repository supplies skills, policies, templates, and deterministic validation. It does not include model credentials, a browser/search provider, Search Console credentials, a CMS connector, or an always-on scheduler. Configure those in the chosen agent runtime.

## Minimum capabilities
- Web search and page retrieval with source URLs and publication dates.
- Access to official game patch pages and selected community sources.
- File read/write access to this repository.
- Image search/browser access to inspect source pages and licensing terms.
- Ability to run Python validation scripts.
- Optional Search Console and first-party analytics exports.
- Human approval channel for fact promotion, skill changes, asset clearance, and publishing.

## Recommended permissions
| Capability | Default permission |
|---|---|
| Read skills, templates, game knowledge | Allow |
| Search public sources and inspect pages | Allow |
| Draft guides and research packets | Allow |
| Add candidate facts to staging | Allow |
| Promote facts to trusted memory | Require review |
| Mark third-party images rights-cleared | Require review/evidence |
| Modify skills, policy, or rubric | Pull request + review |
| Publish/update/delete live articles | Explicit human approval |
| Access private messages or personal player data | Deny unless explicitly authorized and necessary |

## Using the skills
Set skills/raidzonemarket-guide-writer/SKILL.md as the top-level orchestrator. It reads and invokes research, image-research, and improver skills as subroutines. Invocation syntax depends on the agent platform; skill content is platform-neutral.

## Persistent state
Git is the audit log. Keep knowledge changes small and reviewable. Do not place temporary guesses into memory/verified-facts. Keep raw research packets with drafts, but do not promote model outputs to trusted memory before review.

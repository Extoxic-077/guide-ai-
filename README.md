# RaidZoneMarket Guide AI

A research-first, self-improving gaming-guide system for RaidZoneMarket. Level 2 autonomy means the system can research, draft, evaluate, maintain structured knowledge, and propose improvements automatically; human approval remains required for publishing, changing trusted facts, licensing decisions, and modifying the AI's own instructions.

## Core features
- Four reusable skills: guide writing, gaming research, image research, and controlled self-improvement.
- Separate knowledge spaces for ARC Raiders, Palworld, Delta Force, Windrose, and WARDOGS.
- Persistent memory conventions for verified facts, corrections, source reliability, editorial preferences, and performance feedback.
- Evidence ledger, source register, image rights manifest, weighted quality rubric, and golden-guide regression cases.
- Deterministic validation scripts and GitHub Actions workflow.

## Workflow
1. Read `docs/WORKFLOW.md`, `docs/SAFETY-AND-TRUST.md`, and `docs/MEMORY-POLICY.md`.
2. Use `skills/raidzonemarket-guide-writer/SKILL.md` as the orchestrator.
3. Research claims before drafting; record evidence and version context.
4. Find image candidates, but do not reuse assets unless rights are cleared.
5. Run:
   ```bash
   python scripts/validate_knowledge.py
   python scripts/evaluate_guide.py path/to/guide.md --claims path/to/claims.json --assets path/to/assets.json --metadata path/to/metadata.json
   ```
6. Save only reviewed facts/corrections. Skill and rubric changes must be proposed, evaluated against the golden set, and reviewed.

## Autonomy boundaries
The AI may autonomously research and draft. It must not invent gameplay facts, reuse unlicensed images, promote unverified claims to trusted memory, silently modify its own instructions, or publish live guides without human approval.

## Current knowledge
Per-game folders start with empty templates. No current gameplay facts are prefilled. Verify game version and facts for every guide.

## License
MIT. Third-party game assets, trademarks, screenshots, and source content remain subject to their owners' terms and licenses.

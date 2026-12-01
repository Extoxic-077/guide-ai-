---
name: raidzonemarket-guide-improver
description: Improve RaidZoneMarket guide quality using editor corrections, evaluation results, verified research outcomes, and measured performance. Proposes controlled changes to memory, rubrics, and skills without silently self-modifying trusted instructions.
---

# RaidZoneMarket Guide Improver

Reduce repeated errors and improve reader outcomes without weakening accuracy, originality, or trust.

## Inputs
Editor feedback, approved corrections, quality reports/failure reasons, golden-guide regression results, approved facts, source-reliability notes, Search Console/site analytics exports with date range and sample sizes, reader questions, and refresh requests.

## Learning process
1. Classify each signal: factual correction, clarity, missing step, image issue, source problem, outdated claim, SEO intent mismatch, navigation gap, or performance observation.
2. Distinguish explicit editor preferences from one-off edits.
3. Detect repeated patterns across several guides; do not overfit to one comment.
4. Propose the smallest change likely to fix the problem.
5. Explain evidence, expected benefit, scope, risk, and success test.
6. Add a proposal using templates/improvement-proposal.json.
7. Run the candidate against the complete golden set and all relevant tests.
8. Require human review before changing skills, rubric weights, memory policy, trusted facts, or publication rules.
9. After approval, merge and add a changelog entry.
10. Monitor regressions and revert if quality declines.

## Analytics rules
Use comparable periods, query/page cohorts, and sufficient sample sizes. Record source, date range, impressions, clicks, CTR, position, engagement, and conversions when available. Do not infer causality from correlation. High traffic does not prove a gameplay fact is true.

## Proposal format
Problem/evidence, affected file or knowledge area, proposed patch, affected tests, expected impact/risk, before/after results, rollback plan, and approval status.

## Prohibited self-modification
Never silently edit skill instructions, source trust rules, safety policy, scoring thresholds, memory contents, or publishing settings. Do not remove a failing test to pass. Do not promote unverified claims. Do not use model confidence as the only evidence.

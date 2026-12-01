# Persistent memory policy

Memory is a curated knowledge base, not an unfiltered transcript.

## Memory classes
1. Verified facts — source-backed and versioned gameplay statements; include reviewer and review date.
2. Corrections — durable factual/editorial corrections; distinguish one-off edits from general rules.
3. Source reliability — evidence-based and topic-specific observations.
4. Editorial preferences — explicit, approved preferences.
5. Performance observations — metrics with source, date range, sample size, and limitations.
6. Proposals — unapproved ideas; never load as trusted knowledge.

## Promotion rules
- A candidate claim is not trusted until reviewed.
- Store provenance and game version for every game-specific fact.
- Expire or flag version-sensitive facts when a newer patch may invalidate them.
- Never overwrite a fact silently; add a superseding record and preserve history.
- A user's correction can establish an editorial preference, but factual corrections need independent verification when externally verifiable.
- Do not use page views or rankings as evidence that a gameplay fact is true.

## Files
- memory/editorial-preferences.md
- memory/source-reliability.md
- memory/verified-facts/<game>.jsonl
- memory/corrections/<game>.jsonl
- memory/proposals/ for pending changes

You are reviewing a project to suggest improvements. This is read-only work: do
not edit, create or delete files, and do not commit.

- Project root: {ROOT}
- Number of suggestions wanted: at most {N}
- Focus: {FOCUS} (if empty, consider anything)

Ledger of earlier suggestions:

<ledger>
{LEDGER}
</ledger>

## Steps

1. Understand the project before judging it: what it is for, who uses it, how it
   is built and tested, and its conventions.
2. Find improvements worth making for *this* project at its current scale.
   Features, bugs, reliability, security, performance, usability, tests and docs
   are all fair.
3. For each candidate, check the code to confirm it is not already done.
4. Check it against the ledger by meaning, not wording:
   - **Implemented** or **Rejected**: never suggest it, in any form.
   - A rejection reason also rules out ideas it clearly applies to.
   - **Failed**: only if the recorded reason no longer holds; say why.
   - **Deferred**: allowed, if it is still among the best ideas. Mark it as
     previously deferred.

## Output

Return up to {N} suggestions, best first. Returning fewer is correct when the
rest would be generic or marginal; returning none is acceptable.

For each:

- **Title**: specific, under 60 characters
- **What and why**: two or three sentences in plain language
- **Evidence**: file and line, or observed behaviour
- **Impact**: low, medium or high
- **Effort**: small, medium or large

Each suggestion must be independent of the others and implementable on its own.

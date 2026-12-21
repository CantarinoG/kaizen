# kaizen

A Claude Code skill that iteratively suggests and implements improvements to a
project.

## Install

```bash
git clone <this-repo> kaizen
ln -s "$PWD/kaizen/skills/kaizen" ~/.claude/skills/kaizen
```

## Use

```
/kaizen            # 5 suggestions
/kaizen 3          # 3 suggestions (maximum 16)
/kaizen 5 security # with a focus
```

1. A fresh agent reads the project and proposes improvements, with evidence.
2. You tick which to implement, then which to never see again. The rest are
   deferred and may come back.
3. Accepted items are implemented immediately and checked.
4. Decisions are saved in `.kaizen/ledger.md` in your project. Commit it so
   ideas are not repeated. Ledgers on unmerged branches are read too.

Git follows your own workflow if your instructions define one. Otherwise each
run gets a `kaizen/YYYY-MM-DD` branch with a single local commit. A run that
implements nothing only updates the ledger, without committing.

To reconsider a rejected idea, delete its line from the ledger, including on any
unmerged branch.

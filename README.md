# Cut to the Line (CTL)

**A working practice for systems engineering: how it's built, proved and looked after.**

> Mark It Out draws the line. This practice cuts to it.

Every build answers four questions in writing before work starts: what will we do, how, why that way, and why with those tools. Then it proves the answers.

## The method

1. **Spec**: write testable requirements and split the work into phases.
2. **Test plan**: write the tests before the build.
3. **Build**: one phase at a time, smallest working version first.
4. **Join**: connect each part as it's built.
5. **Prove**: test it, try to break it, and watch an intended user try it.
6. **Lock**: version, archive and update the changelog, then run it from a fresh install.

The proof needed depends on the consequence class carried over from Mark It Out, from C0 cosmetic to C3 safety-critical.

## Start here

- Read the [induction card](CTL-CARD.md) for a one-page overview.
- Read [Cut to the Line](CUT_TO_THE_LINE.md) for the full practice: principles, requirements, stages, tools, sign-off and aftercare.
- Use the [engineering plan template](templates/engineering-plan.md) for each build.
- See the [changelog](CHANGELOG.md) for what changed and what's still open.

## Part of Mark, Cut, Show

| Practice | Covers |
| --- | --- |
| [Mark It Out](https://github.com/Thegiblets/mark-it-out) | What kind of project it is, and whether to build it |
| **Cut to the Line** | How it's built, proved and looked after |
| [Show Your Working](https://github.com/Thegiblets/show-your-work) | How AI was used along the way |

The overview is in [mark-cut-show](https://github.com/Thegiblets/mark-cut-show).

## Status and limits

Cut to the Line is a **draft working practice** (v0.2), not a formal standard. There are no worked examples or inspection reports yet. It doesn't claim a system can't fail: it shows what was tested, what wasn't and who accepted the result.

## Licence

The practice, card and templates are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use and adapt them freely, with credit. See [LICENSE](LICENSE).

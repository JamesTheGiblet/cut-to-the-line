# CTL: Cut to the Line · induction card

**A working practice for systems engineering.**
*Mark It Out draws the line. This practice cuts to it.*

> **Say what, how, why that way and why those tools. Then prove it.**

### Before work starts, answer in writing
1. **What** will we do? Numbered requirements, each with a reason and a test.
2. **How** will we do it? Phases, smallest working version first.
3. **Why** that way? At least one rejected option, and why it lost.
4. **Why** those tools? What each one meets, and how to swap it out.

### Six stages: each ends with something to show
1. **Spec:** a second AI has tried to break it.
2. **Test plan:** every requirement has a test.
3. **Build:** one phase, and it runs.
4. **Join:** connect it; the old tests still pass.
5. **Prove:** test it, attack it, watch a user try it. Record failures too.
6. **Lock:** version, archive, changelog. It runs from a fresh install.

Repeat 3 to 6 per phase. Don't start a phase while the last one is failing.

### Proof by class: each includes the one before
- **C0 cosmetic:** it runs.
- **C1 material:** every requirement tested.
- **C2 significant:** faults injected, security tested, fresh install.
- **C3 safety-critical:** safety case, bench use only until redesigned to C2 or lower.

### Eight principles
E1 untestable isn't a requirement · E2 get it moving first · E3 join as you go · E4 every choice has a loser · E5 lean dependencies · E6 fail loud · E7 never overwrite · E8 prove it somewhere clean

### Before it goes into use
**Watch** · **Back up** · **Maintain** · **Retire**. A C0 project can skip this.

Full practice: [CUT_TO_THE_LINE.md](CUT_TO_THE_LINE.md) · Plan form: [templates/engineering-plan.md](templates/engineering-plan.md)

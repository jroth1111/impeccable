# Tail synthesis: binding the rendition

Status: hypothesis, implemented on branch `claude/sweet-heisenberg-g4mjsj`, not validated. Prepared with AI assistance.

## Summary

**Recommendation.** Keep impeccable's spine (engine roll, world catalog, decision page, direction contract, comp-led gates, fresh finish reviewer, detector) and add one layer: mechanisms that bind how the chosen world is *rendered*, because that is where the median comes back. The organizing principle is **divergence is dealt; execution is bound.** Impeccable already deals divergent directions well. What it lets through is the model filling every undecided axis (page skeleton, voice, chrome, motion, how far the world reaches down the page) with its own stock rendition. The branch makes the agent name that stock rendition per axis and write down what replaces it (LEDGER), plan the page as the world's own sequence rather than the software skeleton (STORY as spine), gate the first viewport of code-led builds with a fresh reviewer, and have the reviewer check for the stock rendition and for a world that stops after the hero.

**Main advantage.** It targets the case where impeccable is weakest today: code-led Persuade and Experience builds in Claude Code with no image key, where no comp holds the ambition and the hero gate never runs.

**Main trade-off.** About 1,100 more tokens on every new-work build, one extra subagent round on code-led new surfaces, and the risk that a required "departure" column produces strangeness for its own sake rather than distinction.

**What would change it.** A blind pairwise A/B (section 5) where the branch fails to beat baseline on distinctiveness, or loses on craft. A result where the first-viewport gate alone carries the gain would cut the LEDGER; the reverse would cut the gate. Evidence that cross-run convergence (the same user's projects looking alike) matters more than within-run defaults would move the next investment to a local recency ledger, which this pass defers.

## 1. Final design

Provenance tags name the source repository. `[impeccable]` is the baseline; `[new]` is this synthesis.

### What stays as it is

| Component | Tag | Why it stays |
|---|---|---|
| Engine roll, top two candidates never assigned, catalog challengers from the roll API | [impeccable] | The only mechanism in the set that removes the choice from the model's prior with a real random draw over a reviewed, derived catalog. Every library-dealing alternative encodes a median (section 2). |
| Seven world-derived candidates excluding the category default and its predictable opposite | [impeccable] | Stronger than every "set aside your first idea" variant found. |
| Decision page, comp-led state machine (comp-spec, font-match, plates, hero gate at 72%) | [impeccable] | The most rigorous fidelity loop in the set. |
| Direction contract in the surface brief | [impeccable], extended below | Already the binding artifact; the extension adds blocks rather than a new artifact. |
| Fresh, unforked finish reviewer with recapture / rebuild / fix / ship | [impeccable], extended below | Matches the fresh-critic mechanism eight other authors reached independently. |
| 62-rule detector and edit hook | [impeccable] | Floor, not ceiling; nothing in the set beats it. |
| Modes (Persuade, Operate, Read, Experience) deciding ambition and build path | [impeccable] | Resolves the restraint versus spectacle conflict (section 3). |

### What the branch adds

All additions are skill text. A fork cannot ship engine changes without its own engine releases, so nothing here touches `crates/`.

1. **The stock rendition, named** [adapted from Hallmark's default-page list + design-atlas and ConardLi per-style "stock version" lists + Anthropic frontend-design's chrome tells]. `new-work.md` section 4, rule `skill-stock-rendition`. One paragraph listing the page a model builds whatever world it was handed: split hero under a badge, logo row, three equal cards or numbered steps, hairline label rows, testimonial card, closing form band, dark footer under a huge wordmark, one fade on every section, pale ground and one careful accent; the warm, wry, modest voice ending on a deadpan turn; middle-dot meta strings and trailing arrows. Any of these is allowed when asked for; arrived at by default, each marks where the rendition prior beat the direction.

2. **LEDGER block in the direction contract** [adapted from design-atlas's six-axis check with its "3 or more matches, revise" threshold + taste-skill's "every ban needs a positive move" + genjutsu's "name what stands in the emptied place" + scroll-craft's signature-move test]. `new-work.md` section 5, rule `skill-ledger-departs-on-record`. The contract goes from six blocks to seven. One line per axis (spine, type, ground and palette, signature and motion, imagery, voice): the stock rendition for this world, an arrow, what this build puts in its place, drawn from the world. A refusal alone does not count. Three or more lines that keep the stock unasked send the agent back before code. A signature that someone who has seen other builds could take for a kit effect (recoloured spotlight, marquee, third instance of a device already on the page) is not a signature. Operate and Read surfaces keep a short ledger (type, ground and palette, density, signature move) so the category shell stays standard.

3. **STORY as the page's spine** [adapted from Hallmark's anatomy by visitor job and its "two hits = template" rule]. `new-work.md` section 5, rule `skill-story-is-the-spine`. On Persuade and Experience, STORY lists the sections in order, each with its job and the form the world gives it, where the quiet passage and the single peak sit, and the close. The order follows what this visitor must see and do; two or more parts of the stock spine make it the template under new paint.

4. **Code-led first-viewport gate** [A+B: impeccable's comp-led hero gate logic + Hallmark's cold hero review]. `new-work.md` section 6, rule `skill-code-led-first-viewport-gate`. On a code-led build of a new or replacement world or a whole new surface: build navigation and first viewport only, capture with `impeccable first-viewport ... --capture .impeccable/review/first-viewport`, spawn the finish reviewer fresh and unforked with `scope: first-viewport`, act on its disposition, then build the rest along STORY. Unattended runs get one correction round here, outside the finish round's budget.

5. **Reviewer: first-viewport scope, Seen before, Carried, LEDGER audit** [adapted from Hallmark's reviewer questions; LEDGER audit is new]. `skill/agents/impeccable-finish-reviewer.md`. A scoped mode that skips persistence and below-fold expectations. Check 3 now always answers **Seen before** (template, stock rendition, a catalog world's own picture, a familiar site) and **Carried** (the first section the world stops reaching); either is a material fix. Check 4 holds each LEDGER departure against the captures; three or more broken departures is a material fix ahead of craft. Contracts that predate LEDGER are not penalized.

6. **Licence for named category defaults** [adapted from genjutsu's `Allowed patterns:`]. `craft-floor.md` Refuse intro and reviewer check 6. A Refuse-list default (not a ban) is licensed when the direction contract names the device and the world's reason for it. A mood word ("editorial", "bold", "premium") licenses nothing. This keeps the floor from vetoing a committed world.

7. **Voice: write in this product's voice, not the model's** [adapted from taste-skill 2.5's copy layer and nine-trades test]. `new-work.md` section 6, rule `skill-voice-not-the-models`. Picture each line on nine businesses in other trades; if it fits any, push it toward this one using the brief's and product's own words. The taste-skill linter is deferred.

8. **Motion choreography and the peak budget** [adapted from Emil Kowalski's casting and stagger values + scroll-craft's peak budgeting + Jakub Krehel's `from`-keyframe rule]. `new-work.md` section 6, rule `skill-motion-choreography`. Headline and action visible at load; hidden start state only in the `from` keyframe. Cast one lead, its support, decoration that only fades, the rest still; one entrance per container; non-uniform stagger as ranges (Persuade and Experience near 500 to 600ms in 100 to 150ms steps; Operate 30 to 80ms steps, under 300ms whole). The peak gets the most scroll room, a quieter passage before it, and the asset budget; the close holds. Reduced motion collapses to end states.

9. **The world reaches every section** [new, from the Carried question]. One line added to the existing Pace bullet.

### Supporting changes

- `impeccable-finish-reviewer.md` and `impeccable-documenter.md` packet lists now name LEDGER.
- `tests/skill-reference.test.mjs`: the seven-block assertion and a new test pinning each rule tag, the gate's capture path, scope token, fresh-and-unforked spawn, and round budget, plus the reviewer and craft-floor clauses.
- `scripts/token-budget.json`: four caps raised by the measured amount (see section 4). The doc string there says a cap is a reviewed decision with the reason in the PR. The reason: these are the binding mechanisms for code-led tail work, and every addition was already compressed once before raising.

## 2. Selection decisions

Depth: **deep** (scripts, tests, or a working procedure), **partial** (rules with a procedure), **surface** (a mention or list). Evidence: **demonstrated** (a measured comparison exists), **inferred** (the mechanism follows from how the system works), **proposed** (the author's claim only). Contribution is what the mechanism would add to impeccable, not its value on its own.

| Mechanism | Source | Depth | Evidence | Contribution | Cost | Decision | Reason |
|---|---|---|---|---|---|---|---|
| Real roll over a derived catalog, top two never assigned | impeccable | deep | inferred | Divergent directions | API dependency | Keep | Spine; nothing in the set beats it |
| Direction contract | impeccable | deep | inferred | Binds the direction to the build | About 150 words | Keep, extend | Natural home for LEDGER |
| Comp-led gates (comp-spec, plates, hero gate 72%) | impeccable | deep | inferred | Fidelity to an approved picture | Image key needed | Keep | Most rigorous loop found |
| Fresh finish reviewer | impeccable | deep | inferred | Independent critic | One subagent | Keep, extend | Reached independently by eight authors |
| Detector and edit hook | impeccable | deep | demonstrated as defect counter | Floor | Hook latency | Keep | Floor, not ceiling |
| Model's own default composition, two-hit rule | Hallmark | partial | proposed | Names the skeleton median the roll leaves untouched | About 700 bytes | Adapt | Became the stock rendition paragraph and STORY's two-part rule |
| Per-style "stock version" lists | design-atlas, ConardLi motion-showreel | partial | proposed | Stops a chosen style from rendering as its own cliché | Per-world authoring | Adapt | Folded into LEDGER's left side, written per world by the agent |
| Six-axis anti-default check, 3 or more matches revise | design-atlas | partial | proposed | Written post-plan gate | Contract length | Adapt | Became LEDGER with the same threshold |
| Every ban needs a positive move / name what fills the emptied place | taste-skill, genjutsu | partial | proposed (genjutsu reports it on empty pages) | Stops the next default filling the gap | Nil | Adapt | LEDGER's right side must name a replacement |
| Anatomy by visitor job | Hallmark | partial | proposed | Spine from the visitor, not the software page | STORY length | Adapt | STORY as spine on Persuade and Experience |
| Hero first plus cold hero review | Hallmark | partial | proposed | Gate where code-led has none | One subagent round | Adapt (A+B with impeccable's hero gate) | First-viewport gate |
| Reviewer "seen before" and "carried" questions | Hallmark | partial | proposed | Catches template sections and a world that stops | Reviewer length | Adapt | Check 3 |
| `Allowed patterns:` licence and over-correction control eval | genjutsu | partial (eval deep) | inferred (author's own control eval, not reproduced) | Lets a committed world use a refused default | Nil | Adapt licence; eval goes to validation | Craft floor and check 6 |
| Template chrome tells (middle dots, `WORD - fragment`, trailing arrow, near-black) | Anthropic frontend-design via taste-skill family | surface | proposed | Names tells absent from impeccable | Nil | Adapt | Stock rendition paragraph; near-black left to detector work |
| Copy voice layer, nine-trades test | taste-skill 2.5 | deep (linter) | proposed | Voice is where a distinctive visual reads templated | Linter would be engine work | Adapt test; defer linter | Voice bullet |
| Choreography casting, stagger values | Emil Kowalski | partial | proposed (code examples, author anecdote) | Motion as one cast moment | Nil | Adapt as ranges | Emil and Jakub disagree on exact values |
| Peak budgeting | scroll-craft | deep (harness measures the page) | inferred | Gives "one authored moment" a budget | Nil | Adapt | Motion bullet |
| Signature-move acceptance test | scroll-craft | partial | proposed | Acceptance test for "signature interaction" | Nil | Adapt | LEDGER |
| Content visible by default, `from` keyframe | Jakub Krehel | partial | proposed | Avoids blank first paint | Nil | Adapt | Motion bullet |
| Cross-run recency ledger (dim recent fonts, grounds, forms) | taste-skill, tastemaker, Omer, Hallmark draw log, design-for-ai, octopus, kernel | partial to deep | proposed, but reached independently by seven authors | Stops one user's projects converging | User-level state in `~/.impeccable/`, engine work, privacy rules | Defer | Needs engine release; strongest next candidate |
| Structural draw against a build log, mirror test | Hallmark | deep | proposed | Skeleton divergence | Engine work | Defer draw; drop mirror test | Mirror test redundant with LEDGER and Seen before |
| Frequency gate, component defaults, removal hazards | Emil Kowalski, Jakub Krehel | partial | proposed | Operate motion polish | animate, operate, polish edits | Defer | This pass targets the Persuade tail |
| Scroll cue contract, pin span, parallax limits | scroll-craft | deep | inferred | Scroll mechanics | animate.md edits | Defer | Mechanics, not direction |
| Motion slop thresholds as detector rules | kylezantos design-motion-principles | surface | proposed | Mechanical motion floor | Engine plus hook cost measurement | Defer | Engine release |
| Type specimen in a miniature of the real layout | genjutsu | partial | proposed | Tests a face in context | One render per face | Defer | Worth testing after A/B |
| Palette sampled from client photos by histogram | genjutsu | partial | proposed | Evidence-based colour | Script | Defer | Needs tooling |
| OKLCH contrast-solved palette and pairing matrix | tastemaker | deep | proposed | Stops improvised state colours | Script | Defer | Adopt the solver on world hues later; reject mood ranges |
| Effect technique library and technique-to-skill contract | MengTo | deep | proposed | Execution craft for signature moves | Licence review of sources | Defer | Large; licences unclear |
| Keep best, not last; one finding per round | uizze anti-ui-slop | partial | proposed | Stops late fixes making work worse | Reviewer loop change | Defer | After A/B shows round behaviour |
| Cross-family judge, verdicts not scores, both orders, ties | vargHQ, arena | partial | demonstrated (vargHQ measured position bias, polish bias, 2.28-point family gap) | Trustworthy judging | Second provider key | Validation only; runtime deferred | Users may not hold a second key |
| Two blind judges, take the lower score | MengTo | partial | proposed (author reports up to 1.5 points of judge variance) | Less judge noise | Doubles judging | Validation only | |
| Blocking Stop hook with waivers and anti-gaming checks | taste-skill | deep | demonstrated as floor-raiser (0 versus 8 to 13 inspector failures) with no quality gain (7.7 versus 7.8 no-skill) | Defect removal | Hook complexity | Defer | Raises the floor, not the tail |
| Waivers with guard evidence, three waivers flag a house style | Hallmark | partial | proposed | Tracks recurring overrides | State | Defer | Licence covers the in-run case |
| Licensed photo search, brand icons (Openverse, Iconify) | Hallmark, taste-skill, tastemaker | deep | proposed | Real imagery without an image key | Network, licence handling | Defer | Strong for code-led; needs tooling |
| Offline seeded dealer with ledger and banned combinations | ryanthedev design-for-ai | deep | demonstrated weakly (pre-registered A/B, N=3) | Real deal when the roll API is unreachable | Script | Defer as fallback | Only matters if the API closes |
| Composition dealing (`IMPECCABLE_COMPOSITIONS=1`) | impeccable | deep | unknown | Skeleton divergence from the catalog | Nil | Defer to an A/B arm | Already exists behind a flag |
| Variance checked across many outputs | design-for-ai | partial | proposed | Measures convergence | Eval work | Validation only | Fingerprint repeat ratio in section 5 |
| Constellation scoring of tells | mrlfarano ai-slop-detector | partial | proposed | Fewer false positives on deliberate work | Engine | Defer | Engine release |
| Measured real-site references | a1-gallery, Mobbin, pro-motion, Omer | partial | proposed | Grounded Operate and Read work | Browser, retrieval | Defer | Conflicts with Persuade ("build near the median") |
| Award-mechanism table with timings | pro-motion | partial | proposed | Sources for signature interactions | Curation | Defer | |
| Similarity dial for reference-inspired work | MengTo | partial | proposed | Controls closeness to a user's reference | Nil | Defer | Different axis from bolder and quieter |
| Motion preview with easing plotted | genjutsu | partial | proposed | Motion choice on the decision page | Page work | Defer | |
| Library dealing of palettes, type, moments, themes | taste-skill, Hallmark default theme, tastemaker mood hues, ConardLi recipes, MengTo and ConardLi style menus | deep | demonstrated against (taste-skill v2 tied no-skill on judged quality; Hallmark's roadmap admits convergence on its catalog) | Replaces derivation with draws from a fixed pool | | Drop | A shared pool becomes the next median |
| Style, palette, font retrieval | ui-ux-pro-max | deep | demonstrated against (`#2563EB` in 17 palettes; Inter the top font) | Retrieval of the median | | Drop | Encodes impeccable's refuse list as data |
| Fixed page grammar, numeric dials, simulated RNG, business-kind gating | taste-skill, taste-skill-classics, design-taste, gpt-taste | partial | proposed | House layout, self-reported numbers | | Drop | Dials name no design choice; gating bans bold moves from non-tech worlds |
| Hosted canvas, branch tree, fidelity lock, cross-model directions | superdesign | deep (hosted) | proposed | Draft history | Paid service | Drop | Fidelity lock cannot produce a new direction |
| Shared motion tokens, reduced-motion kill, blanket `will-change`, hidden-by-default content | transitions.dev (and its stale fork) | deep | proposed | House style | | Drop | Conflicts with audit.md and animate.md |
| GSAP by default | gsap-skills | deep (API reference) | n/a | API knowledge | Dependency | Drop | No design judgment; impeccable avoids new dependencies |
| "No animation feels broken" gap analysis | kylezantos | partial | proposed | More motion | | Drop | Conflicts with "do not animate a static area" |
| Gradient headings, mandatory tagline reveal, one fixed face | ELAYA AI-DESIGN-SKILLS | partial | proposed | A house style | | Drop | Gradient text is on the refuse list |
| Numeric copy budgets (80 words a screen, 7-word headline) | Hallmark | partial | proposed | Persuade brevity | | Drop | Damages Read and Operate |
| Set aside the first two ideas | genjutsu | partial | proposed | Divergence | | Drop | Redundant with the roll's top-two exclusion |
| Exemplar full-intensity templates | design-taste | partial | proposed | Reference pages | | Drop | Anchors output on the exemplar |
| Image-first comps for every surface | uizze | partial | proposed | Comps everywhere | | Drop | Impeccable's blind ratings put comps of working screens below code-led |
| Grafting losing directions | arena | partial | proposed | Mixes ideas | | Drop | One committed contract wins |
| Required grain, bloom, vignette | pro-motion | partial | proposed | House finish | | Drop | Conflicts with the craft floor |
| Brand-reconstruction style files as a catalog | design-atlas Refero exports | deep | n/a | Token depth | Licence | Drop | Cloning a brand is not entering a world |
| Generic UX and critique checklists | Owl-Listener (5 repos) | surface to partial | proposed | Coverage already in audit and critique | | Drop | Nothing beyond impeccable's commands |
| Aggregated copies | sickn33, hashgraph index, VoltAgent, pro-dev-skillset, bestSkills | n/a | n/a | Copies of the originals above | | Drop as sources | Originals analysed directly |
| Personal notes vault | flow-vault | n/a | n/a | n/a | | Not ingested | Private notes, not a design skill |
| Tells loaded after the thesis, not before | genjutsu | partial | proposed | Less anchoring on negative space | | No change; ablation candidate | Impeccable already loads craft-floor after direction; SKILL.md laws load earlier |

### Unbacked claims

- **Hallmark** reports no skill-off arm, so its distinctiveness claims are unmeasured.
- **taste-skill**'s premium-output claims are contradicted by its own blind test: 7.7 against 7.8 for no skill on judged quality. The measured gain is defect removal.
- **genjutsu**'s "level with frontend-design" is its own small, self-judged comparison (7.50/7.67 against 7.33/7.17, no plugin 5.83/5.67) at about 4.2 times the cost.
- **design-for-ai**'s A/B is pre-registered but N=3.
- **MengTo**'s judge-variance figure (up to 1.5 points) is the author's account.
- **Every motion value** (Emil Kowalski, Jakub Krehel, transitions.dev, scroll-craft) is the author's taste with code examples. None measures feel.
- **impeccable**'s own claim that visualizing before building "is proven to produce the most compositional and ambitious work" has no public evidence in this repo. Its blind ratings of comps against code-led builds are cited in CLAUDE.md, not published.
- **This synthesis** is a hypothesis. No claim in it has been measured.

## 3. Conflicts

| Conflict | Sides | Resolution |
|---|---|---|
| Deal from a library, or derive from the world | taste-skill, Hallmark, tastemaker, ui-ux-pro-max against impeccable, genjutsu, design-for-ai | Derive. A shared library becomes the next median; taste-skill's own test tied no-skill. |
| Load the tells before or after direction | genjutsu (after) against SKILL.md shared laws (before) | No change. craft-floor already loads after direction; an ablation is listed in validation. |
| Gates against commitment | Floor rules veto devices a committed world needs | Licence: a contract that names the device and the world's reason licenses a category default. Bans stay bans. |
| Restraint against spectacle | Emil Kowalski (restraint) against scroll-craft and Persuade work | Partition by mode. Operate and Read get the short ledger and fast motion ranges; Persuade and Experience get the peak budget. |
| Gate cost against speed | A first-viewport review adds a subagent round | Only on code-led new or replacement worlds and whole new surfaces; one correction round when unattended. |
| Exact motion values | Emil 0.97 press scale, Jakub 0.96; different stagger habits | Ranges, not single values. |
| Copy budgets against Read and Operate | Hallmark's word caps | Dropped. Voice is bound by the nine-trades test instead. |
| Unattended round budget | A new gate could eat the finish round | The first-viewport round sits outside the finish round's budget. |
| Byte budget against new mechanisms | `scripts/token-budget.json` caps | Additions compressed once, then caps raised by the measured amount with the reason recorded (section 4). |

## 4. Comparison with baseline

Baseline is impeccable as it stands on the fork's `main` (1b869a1e). It is the existing solution and the strongest single approach found; no repository in the set publishes evidence of beating it, and the closest measured competitor (genjutsu) reports parity with Anthropic's frontend-design at about four times the cost.

| Run path | Baseline | Branch | Expected effect |
|---|---|---|---|
| Comp-led Persuade or Experience (Codex, or Claude Code with an image key) | Roll, decision page, comps, hero gate, finish review | Same, plus LEDGER, STORY as spine, Seen before and Carried in review | Small. Comps already hold the first viewport; the gain is below the fold and in voice. |
| Code-led Persuade or Experience (Claude Code, no image key) | Roll, contract, build, one finish review | Plus LEDGER, spine, first-viewport gate before the rest is built, reviewer audits LEDGER, Seen before, Carried | The target. This is where the stock rendition gets through today. |
| Operate and Read | Code-led, contract, finish review | Short ledger (type, ground and palette, density, signature) | Neutral or slightly positive; the shell stays standard. |
| Redesigns within an established world, polish, audit | Unchanged | Unchanged | None. |

Cost:

| Item | Baseline | Branch | Delta |
|---|---|---|---|
| `reference/new-work.md` | 35,836 bytes | 40,136 bytes | +4,300 |
| `agents/impeccable-finish-reviewer.md` | 16,666 bytes | 18,256 bytes | +1,590 |
| `reference/craft-floor.md` | 6,470 bytes | 6,619 bytes | +149 |
| `build` use (SKILL + new-work + craft-floor), loaded before first edit | about 49,480 bytes | 53,926 bytes | +4,449 bytes, roughly 1,100 tokens |
| `build-new-world` use | about 70,020 bytes | 74,469 bytes | same |
| Subagent rounds, code-led new surface | 1 (finish) | 2 (first viewport, finish), 3 with a first-viewport rebuild | +1 to +2 |
| Contract | six blocks, about 150 words | seven blocks, about 250 words | +100 words of agent output |

Caps raised in `scripts/token-budget.json`: `reference/new-work.md` 35,900 to 40,250; `agents/impeccable-finish-reviewer.md` 17,000 to 18,500; use `build` 50,500 to 54,250; use `build-new-world` 71,000 to 74,750.

Where it could be worse than baseline:

- **Over-correction.** A required departure column can produce novelty without a reason. The LEDGER requires the replacement to come from the world, and the licence lets the stock stay where the world asks for it, but only the A/B will show whether models comply.
- **Checkbox theatre.** An agent may write a plausible ledger and build the stock rendition anyway. The reviewer's LEDGER audit exists for this, but it shares a model family with the builder.
- **Longer runs** on code-led new surfaces.
- **Upstream merge conflicts** in `new-work.md` and the reviewer, both actively edited upstream.

Verification done: `bun run build` passes (prose gates, token budget, plugin manifest). `bun run test` passes with 0 failures across all suites; engine-dependent cases (oracle, framework fixtures, some live cases) skipped because no engine binary was present in this environment. `bun run test:skill-behavior` (LLM-backed, billed) was not run; it is owed because this change touches Setup-adjacent reference text.

## 5. Validation and next step

**Hypothesis.** On code-led Persuade and Experience builds, the branch produces work blind judges pick as more distinctive than baseline, without losing on craft, and without changing Operate quality.

**Design.**

- **Briefs:** 6 Persuade and Experience (2 warm, bookish, or family; 2 tech or developer tool; 1 local non-software service; 1 portfolio) and 2 Operate controls.
- **Arms:** baseline (`main`) against branch. Code-led in Claude Code with no image key. Two runs per brief per arm: 32 runs.
- **Run hygiene:** same model, same harness version, fresh project per run, the same roll seed per brief across arms where the engine allows it (so arms differ in rendition, not in dealt world).
- **Judging (from vargHQ's measured biases):** pairwise, labels and paths stripped, both orders shown, ties allowed, verdicts not scores. Judges from two model families, plus the user on a subset of at least 8 pairs as the human anchor. Literal questions: which is more distinctive for this brief; which is better made; does either read as a page you have seen before.
- **Cross-run convergence:** a grid view of all runs per arm, plus a fingerprint repeat ratio (display and body faces, ground bucket, hero layout class) across briefs within an arm.
- **Mechanical:** detector counts per page, first-viewport gate pass rate and rounds, tokens and wall time per run.

**Success.** Branch wins at least 60% of distinctiveness pairs on Persuade and Experience; loses no more than 45% of craft pairs; Operate controls not worse; cost no more than 30% above baseline.

**If it fails.** Ablate: LEDGER only, gate only. If neither helps, revert to baseline and move to the cross-run recency ledger. If the gain shows only on human judgment and not on model judges (or the reverse), report both and do not claim either.

**Integration risks to watch in the runs.** The agent skipping or abbreviating LEDGER; the gate skipped on unattended runs; the reviewer confusing `scope: first-viewport` with a full review; byte budget creep from later upstream changes; merge conflicts when pulling upstream.

**First action.** Run the A/B above before merging this branch into the fork's `main`. Until then, treat the branch as an experiment arm, not a release.

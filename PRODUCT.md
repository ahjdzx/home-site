# PRODUCT.md

## What it is

`ahjdzx.men` — a personal site for an independent developer who builds **local-first desktop tools**.
It is not a resume and not a freelance storefront. It is the place someone lands after seeing a
GitHub profile, a Product Hunt launch, a Reddit post, or a README link, and the job is to make
them trust the work within ten seconds.

## Who reads it

Three audiences, in priority order:

1. **A developer who found Rind or RepoFind and wants to know who made it.** They will click through
   to the repos. They judge on evidence, not adjectives.
2. **Someone considering hiring or contracting.** They scan for: what this person actually ships,
   what stack, whether the code is theirs.
3. **A peer in the local-first / Rust / desktop-app space.** They care about the design decisions
   behind the tools, not the marketing.

## What they must be able to answer

- What has this person shipped that I can download or read today?
- What is the through-line? (Answer: tools that explain themselves, don't phone home, and can be undone.)
- How do I reach them?

## Product truth (do not invent beyond this)

Projects, all verifiable:

- **Rind** — macOS uninstaller/cleaner. Rust + GPUI. GPL-3.0. ~20 stars. Explains why each leftover
  file belongs to an app, grades confidence, everything to Trash, one-click undo. Live at rind.ahjdzx.men.
- **RepoFind** — desktop semantic search over local git repos. TypeScript. Local embedding model,
  no server, no upload.
- **楚河汉界** — 3D Chinese chess, self-playing with auto-director. JavaScript + Three.js. Strict
  layering: pure rules engine → AI → performance → render. Live at chuhe-hanjie.ahjdzx.men.
- **围起来 / 沙场点兵** — 9×9 Go and Junqi (Lu Zhan Qi), same layering. Junqi runs hidden-info:
  neither AI sees the opponent's piece types.
- Earlier work: Go modules (trie, gRPC pool), k8s/ELK setups, LLM inference plumbing.

Contact: `hi@ahjdzx.men`, GitHub `ahjdzx`, Rind issues.

## Constraints

- **Chinese-language page.** The audience includes Chinese-speaking developers and the owner writes
  in Chinese. English is the language of the code and READMEs, not of this page.
- **No personal name on the page.** Deliberate. The handle `ahjdzx` is the brand.
- **Static, single file, no build step.** It ships from a folder to Vercel.
- **No analytics, no tracking, no external fonts or scripts.** Every asset is either local or a
  system font. This is not a stylistic preference; it is the same principle the products follow.
- Must work at 360px wide and at 1440px.

## Surface mode

**Experience** — the visitor is here to look at the work itself. The artifacts lead; the interface
recedes. Not Persuade (no CTA funnel), not Read (not an article), not Operate (not a tool).

## What it must not become

- A template portfolio with an icon-heading-text card grid as the page structure.
- A landing page with a hero metric, a stats row, and a gradient-text headline.
- Anything that claims more than the four repos above can prove.

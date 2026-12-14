# PLAN: skill `/workflow:write`

> Live plan for the `write` skill (plugin `workflow`, marketplace `hebstr`). English and French only, with a bilingual FR↔EN mode. Versioning is the marketplace's, under `## Versioning` of `PLAN.md`; what is specific here is that no version tag lives in the `SKILL.md` frontmatter.

The decisions not to relitigate (authorities, the rejected Académie française, `fr_FR`, the preserved-anglicism list, corporate verbs, structural calques, dashes, covered languages, inclusive writing, and the refusal to promote the full FR reference into `~/.claude/CLAUDE.md`) are held by the memory `feedback_french_prose.md`, recalled by its description in every session.

## Open items

- [ ] Test the bilingual FR↔EN mode on a second marketing register (a release note rather than a product landing page, or a product README) to confirm the slogans-and-titles note and the allowlist outside the MDN/landing register
- [ ] Confirm or refute tics #27 ("capacité à" + infinitive), #28 ("acteur" as a portmanteau) and #29 ("le caractère X de Y") against two more long-form FR business-tech corpora. Corpora so far: ANSSI and Frenchweb (Session 4). These three sit in **extended** (#15, #16, #17 of "Tics IA secondaires"), not in core.
- [ ] Distil the "no empty symmetric pair or triplet" rule into `~/.claude/CLAUDE.md` if a third pure-FR corpus confirms it. So far: ANSSI confirms, Frenchweb confirms, Scaleway does not (its FR was truncated). Not tested on EN.
- [ ] Extend the FR↔EN technical allowlist if later bilingual tests drift: `cycle de vie` (added in Session 4), `worker`, `event-driven` (FR idiom: « piloté par les évènements »), `polyfill`

## Technical referents

- Canonical source: `workflow/write/` in this repository, git-tracked, published through the `hebstr` marketplace
- Install: `claude plugin install workflow@hebstr`
- `workflow/write/SKILL.md`: FR/EN routing, bilingual FR↔EN mode, release-note mode. Explicit invocation only, enforced through the `description` alone, which is the `workflow:*` convention.
- `workflow/write/references/write-fr-core.md`: FR core reference, always loaded in FR mode
- `workflow/write/references/write-fr-extended.md`: extended FR reference, loaded on demand
- `workflow/write/references/write-en.md`: EN reference, single file
- `~/.claude/CLAUDE.md` section `## Prose hygiene`: the ten or so essentials that stay always-on

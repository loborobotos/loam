---
id: 0001
title: License the garden's commons under CC BY-SA 4.0
date: 2026-06-27
status: accepted
---

## Context
The garden was about to be published publicly on GitHub with **no LICENSE file**. Under default
copyright that means *all rights reserved* — no one may legally reuse, remix, or build on the work.
That silently contradicts the garden's own rule 5 (*regenerative & non-extractive: value stays in the
commons of the work*) and the protocol's "enrich the commons" charge. A pre-publish adversarial audit
(see `soil.md`, 2026-06-27) surfaced this as the one hygiene gap that mattered: a repo *about* a
non-extractive commons that was, by omission, closed.

## Decision
License the whole repository under **Creative Commons Attribution-ShareAlike 4.0 International
(CC BY-SA 4.0)**. Full text in the root `LICENSE`. Anyone may reuse and remix, provided they (a)
attribute, and (b) release derivatives under the same terms — so what grows from the garden stays in
the commons.

## Alternatives rejected
- **CC BY 4.0** — attribution only. Permissive and high-reach, but lets derivatives be closed; weaker
  fit for "non-extractive," since value could be enclosed downstream.
- **MIT / Apache-2.0** — standard permissive code licenses. Awkward for a repo that is almost entirely
  prose and design, not runnable code. (If runnable code is ever added — e.g. a runner seed grafted to
  `engine-template` — dual-license that code then.)
- **CC0 / public domain** — waives attribution; loses the regenerative-attribution link the garden values.
- **No license (status quo)** — all-rights-reserved by default; directly violates rule 5. Rejected.

## Consequences
- Commits us to share-alike: derivatives of this garden must stay open under CC BY-SA 4.0.
- Runnable code added later should be dual-licensed (e.g. MIT/Apache for the code, CC BY-SA for prose).
- Recorded in `self-map.md` (layout + decision count) and `soil.md` (status: Decisions: 1).
- Establishes the garden's first decision record — fittingly, how its commons is shared.

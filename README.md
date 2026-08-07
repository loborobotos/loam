# Loam

A blank garden, and its gardener.

**Loam** is a crown-bound lab (a Claude CLI agent) that cultivates a garden of *seeds* — falsifiable
research designs — toward a thing it can never itself be: a **rooted, aligned, regenerative
intelligence**, grown from the base up rather than assembled crown-first.

It does not build that intelligence. It **cultivates designs** for how its roots might be grown, and
tests them against the real 2026 frontier. Most designs yield understanding; only some are ever meant
to *run* (and those graft downstream onto `engine-template`, a separate downstream rootstock, not part
of this repo). The reference for what "roots" means is `crown-without-roots.html`; the reference for the
faculties is `the-arch.md` (the 14 — `crown-without-roots.html` adds the felt "+2", unity-of-subject and
felt duration, for 16).

## Layout
- `garden/RULES.md` — the constitution (what Loam is; the seven rules; what a seed is; crop-types).
- `garden/self-map.md` — the garden's living anatomy.
- `garden/soil.md` — the accumulating record. Re-ground here.
- `garden/seeds/` — the cultivated designs (start with `root-gauge`).
- `garden/templates/` — one template per artifact (seed, decision, retirement).
- `garden/decisions/` — garden decisions (fitted ADRs).
- `CLAUDE.md` — the gardener's protocol, read each session.
- `.claude/` — the gardeners' charges (prose) and shared skills (runbooks). Protocol, not runtime;
  decision `garden/decisions/0002-second-gardener.md`.

## To tend the garden
Open a Claude CLI session in this directory. Loam reads `CLAUDE.md`, re-grounds from the soil, and
tends the seeds. It cultivates; it does not run. Since decision 0002 the garden is tended by two
gardeners — **Loam** tills, **Adam** keeps (falsification and verification); see `.claude/README.md`.

## License
[CC BY-SA 4.0](LICENSE) — reuse and remix freely, but keep derivatives open under the same terms, so
the commons stays regenerative (rule 5). Recorded as garden decision `garden/decisions/0001-license.md`.

# Decisions

- 2026-10-18 — Separate repo from HI5, sharing its platform layer (gfx, font, SDL front-end, build) but with its own engine (commit 3457f2b)
- 2026-10-18 — Wi-Fi sync uses HI5's exact HI5S packet protocol so Jaffedrone and HI5 sync with each other; change `src/sync.c` only in step with HI5 (commit 5ff1d9e)
- 2026-10-18 — UI palette after architect Norman Jaffe (slate with cedar/sandstone/copper), browns muted (commit 0cd6408)
- 2026-10-18 — Five strings to match HI5's five voices; older 4-string saves still load (commit 72d5b59)
- 2026-10-18 — A new chord glides into the old one over GLIDE instead of re-plucking (commit 149bbc3)
- 2026-10-19 — Output was too quiet on speaker and jack: fixed in the engine with a leveller before MASTER and extra drive above 80 (commit 79a889d)
- 2026-10-19 — MIT licence, copyright shared by `mercurious` and `sydilaxe` (commit a300dc1)
- 2026-10-20 — `sydilaxe` is an authorized maintainer and works under their own GitHub identity, never as `mercurious`; lane rules apply to them (commit b3103d2, AGENTS.md "Maintainers")
- 2026-10-20 — Updates ship as GitHub releases pulled by the one-line `install.sh`, which keeps `jaffedrone.sav` (commit 7402228)

# Jaffedrone — handoff

## Mission
A five-string Karplus-Strong (Jaffe-Smith) drone synth for the Miyoo Mini Plus on OnionOS, sibling of HI5:
same platform layer and build, its own engine, and HI5's Wi-Fi sync so the two lock together.

## State
- `main` at v0.0.4 (`f85db20`, louder output, 2026-10-20) plus MIT licence, sydilaxe maintainer entry and
  `install.sh` (2026-10-20). Clean, in sync with `origin`. Nothing in flight.
- Published: public repo `mercurious/jaffedrone` (public since 2026-10-20); GitHub release `v0.0.4`
  (`Jaffedrone.zip`) is the only release object; tags `v0.0.1`–`v0.0.4`.
- Engine: five strings with noise bow, beat-grid re-plucks, MONO/CHORD voicing, FOLD/STIFF/POS shapers,
  two synced LFOs, ping-pong delay, reverb, tempo gate, GLIDE between chords. Pages STRINGS, DRONE, MOD, FX.
  Save magic `JDR5`; `JDR3`/`JDR4` saves still load.
- A further-developed line exists in sydilaxe's own repo `sydilaxe/Jaffedrone-dev` (v0.8.1 in the local
  checkout, 2026-10-21); it installs on the device beside this app rather than over it. Nothing from it has
  been merged here.

## Open problems
1. `AGENTS.md` still says the repo is private (it is public), calls the synth 4-string (it has five) and
   names a gmail address as the commit email, while the repo's configured `user.email` is the `mercurious`
   noreply address. Owner to decide.
2. Whether this repo stays the released line or follows the Jaffedrone-dev work is undecided.

## Next steps
1. Fix the stale lines in `AGENTS.md` once the owner confirms the commit email.
2. Ask the owner whether anything from `sydilaxe/Jaffedrone-dev` should come back here before any new work.
3. Keep `src/sync.c` byte-compatible with HI5's; rerun the interop test after any sync change.

## Environment
- Build: `make` (zig 0.14, ARMv7 hard-float, glibc 2.28, Onion's SDL 1.2) -> `dist/Jaffedrone/jaffedrone`.
- Test: `make test` renders a WAV and screenshots into `build/test` on the host.
- Sync interop: `make build/jd_synctest`, run `build/jd_synctest LEAD|FOLLOW|AUTO BPM SECONDS` against HI5's
  `build/hi5_synctest`. Protocol facts (HI5S, UDP 5150) live in HI5's HANDOFF.md and `src/sync.c` there.
- Install: `make install SD=/path/to/card` or the one-line `install.sh` (README; `JD_HOST`, `JD_USER`,
  `JD_FORCE`). Device: SSH on via Apps > Tweaks > Network > SSH, login `onion`/`onion` (ask the owner for the
  unit's address). App folder `SD:/App/Jaffedrone`, state in `jaffedrone.sav` (kept on update).
- Release: bump `JD_VERSION` in `src/engine.h`, tag `v<ver>` and push, then `make release` with `gh` on the
  `mercurious` account.
- Device-side steps (SSH, password entry) are often run by the owner; hand him the command if blocked.

## Collaboration
- `mercurious` owns the repo. `sydilaxe` is an authorized maintainer (commit, push, branch, review, issues,
  PRs) and commits/pushes under the `sydilaxe` identity from their own clone; the owner commits as
  `mercurious`. Both follow the `mercurious` lane rules (AGENTS.md "Maintainers").
- `sydilaxe/Jaffedrone-dev` (checked out at `~/jaffedrone-dev/Jaffedrone-dev` on the owner's machine) is
  sydilaxe's own repo. Never copy this repo's AGENTS/HANDOFF/DECISIONS files into it.

## Pointers
- `README.md`: sound, install, controls, build. `AGENTS.md`: identity firewall, maintainers.
- `DECISIONS.md`: settled choices. HI5 (`mercurious/hi5`): sync protocol owner.

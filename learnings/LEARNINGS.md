# Audiolab farm learnings

## Bulk retro curation, 2026-12-17

- **Metro target app follows the task's target package, not the prior dispatch domain** (`bd167361`, `6937512d`, `942d189f`): `scripts/select-target-app.mjs` (called by `audiolab_app_root` in `scripts/env.sh`) picks `apps/playground` vs `apps/sherpa-voice` from changed workspace paths and task handoff metadata rather than letting a `sherpa`-domain dispatch pin Metro to `apps/sherpa-voice` during `audio-studio` or playground proofs. `scripts/runtime.sh` also stops any running Metro on `$METRO_PORT` owned by a different app before starting the target app's Metro.

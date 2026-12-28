# Audiolab recipe quality

- Discover supported actions and existing recipes from the reviewed checkout with `yarn recipe list --json`, `yarn recipe describe <id> --json`, and `yarn recipe actions <term> --json`; do not invent actions or assertions.
- Use the Recipe v1 `$schema`, `description`, `workflow.entry` and `workflow.nodes` envelope used by the source recipes. Give executable nodes an `intent` describing the user-visible result.
- Run native proof through the gateway project-hook recipe run so it selects the assigned device and ports. Pass assigned Metro, watcher and CDP ports explicitly to local helpers.
- Structured assertion paths start with `$`, for example `$.pathname`. Assert the user-visible result of each action, not merely command success.
- Establish and assert deterministic start state. Restore any persisted state the recipe changes during teardown.
- Retain the recipe, summary, trace and artifact manifest under this task's artifacts directory. Evidence must come from this run and reviewed checkout; preserve failed runs and never cite them as passing proof.
- Visual proof shows the intended target after a bounded wait and includes the recipe HUD when supported. Record unsupported or opaque targets explicitly. Before/after evidence uses separate captures for each claim.

## Clean Start and Error Loop

A recipe run exists to surface errors so they get fixed. A passing run with a red banner on screen is not a pass.

Before every recorded run:

1. Relaunch the app so it is a new process. LogBox keeps errors from the previous run until the app restarts.
2. Open the start screen and check that it shows no LogBox banner, red screen or error toast. If a fresh launch shows one, that is a finding: analyze it before running.
3. Start native logs and any recording before the first step.

After every run, passed or failed:

1. Collect the errors: failed steps, JS `console.error` and LogBox entries, native errors, and anything red on screen.
2. Open every screenshot and look through each recording. Check that it shows what its caption says and has no error on it.
3. Find the cause of each error and sort it:
   - **Caused by this change:** fix it.
   - **Recipe or test fault:** fix the recipe.
   - **Planned by a failure test:** list its exact message in the recipe. Dismiss the banner only after checking that message.
   - **There before this change:** show it on the base branch and report it. Do not fix it silently.
4. After a fix, start again from a clean launch, in a new artifacts folder such as `recipe-runs/final-2`. The runner rejects a folder that already holds an attempt, and the failed one stays as evidence. Repeat until no unexplained error is left.

Never hide errors with `LogBox.ignoreLogs`, by disabling LogBox, or by cropping or retaking a screenshot. List every error and its cause in the report.

When reviewing someone else's change, do not fix it. Only errors the change causes are findings. Planned errors, recipe faults and errors already on the base branch go in the validation notes.

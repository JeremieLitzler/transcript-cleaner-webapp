# Transcript Cleaner WebApp

[Vibe](https://thewh1teagle.github.io/vibe/) transcribes audio and video, but its output is not neat: one utterance per line, sentences broken mid-clause, no paragraphs. This is a small static webapp that cleans that output into something readable, in two stages.

**The distinction that matters, and the one the original brief got wrong:**

- **Level 1 — reflow.** Normalises whitespace, drops blank lines, joins mid-sentence breaks, and forms paragraphs. Universal: it works on **any transcript in any language**.
- **Level 2 — advanced rules.** Eleven rules encoding the conventions of one corpus, the [COGE sermon transcripts](https://github.com/JeremieLitzler/coge-transcriptions). Shipped as a named **preset**, so a second one can be added without a rewrite. The COGE preset is English-only; a _Universal_ preset carries the three rules that are correct in any language.

Paste a transcript or drop a `.txt`, run level 1, optionally run level 2 with the rules you want, then copy or download the result. No backend, no API key, no transcript leaving the browser.

## Status

**Phase 1 done.** The pipeline is ported to TypeScript, faithfully — bug-for-bug, no fixes (issue #2). All three golden pairs reproduce the Python's output byte-for-byte. Phase 2 applies the agreed rule changes and regenerates the goldens (issue #3); the UI beyond a scaffold is still to come.

The scope is settled across five grilling rounds and the work is tracked in [issues](https://github.com/JeremieLitzler/transcript-cleaner-webapp/issues).

## Running it

A pnpm workspace: `packages/rules` is the pipeline, with no dependencies and no UI, and `packages/web` is the Vue app that imports it. The dependency never runs the other way.

```bash
pnpm install
```

**Run the app**

| Command            | What it does                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| `pnpm start`       | The app in dev mode, with hot reload, on <http://localhost:5173>. Alias of `pnpm run dev`.       |
| `pnpm run dev`     | The same thing, named the way Vite names it.                                                     |
| `pnpm run preview` | Builds for production and serves the result on <http://localhost:4173>. What Netlify will serve. |
| `pnpm run build`   | Builds every package that has a build. Output in `packages/web/dist/`.                           |

In dev the app imports `packages/rules` **from source**, so a change to a rule reloads the page without a build step.

**Run the tests**

| Command               | What it does                                                  |
| --------------------- | ------------------------------------------------------------- |
| `pnpm test`           | The whole suite, once.                                        |
| `pnpm run test:watch` | The same suite, re-running on save.                           |
| `pnpm run typecheck`  | Both packages, `tsc` for the rules and `vue-tsc` for the app. |
| `pnpm run check`      | Typecheck then test — what to run before pushing.             |

`pnpm test` runs two projects: the `rules` suite, whose fixtures it reads straight out of `packages/rules/tests/`, and the `web` suite in `packages/web/tests/`. The hand-written examples are parsed from markdown at run time, so a case is added by writing it in the markdown and nowhere else.

**Working inside a package.** Each package owns its own `vitest.config.ts` and carries the same four commands, so `cd packages/rules && pnpm test` runs exactly the tests that live there, and the same holds in `packages/web`. The root runner aggregates each package's config rather than holding a glob of its own, which is why they agree by construction rather than by being kept in step — and why a package without a config contributes nothing at all.

## Branches, CI and releases

One long-lived branch: **`develop`** — the default branch and what deploys. Every pull request — feature, fix, Dependabot — targets it. A release is cut by pushing a `release/<date>` branch off `develop`, not by a pull request (issues #54, #60; the old `develop` > `main` release PR and the `main` branch itself are gone).

```mermaid
flowchart LR
  PR["feature / fix PR"] -->|rebase-merge| dev["develop"]
  dev -->|every push| prev["preview: release.sh --dry-run"]
  dev -.->|"branch off, push"| rel["release/DATE"]
  rel -->|push| pub["publish: release.sh --yes"]
  pub --> out["tag vX.Y.Z + GitHub release"]
  pub --> site["deploy-site: Netlify build hook"]
```

Every pull request into `develop` runs [`pr-build.yml`](.github/workflows/pr-build.yml): `pnpm install --frozen-lockfile`, `pnpm audit signatures`, `pnpm run check`, `pnpm run build`. It runs `check` rather than `test` because `pnpm run build` only typechecks `packages/web` — `packages/rules` has no build step, so its `tsc --noEmit` would otherwise never run in CI. Running `pnpm run check` locally before pushing therefore reproduces the whole gate.

Releases come from conventional commits, read by `release.sh`, downloaded at a pinned SHA of [semantic-release-script](https://github.com/JeremieLitzler/semantic-release-script). Every push to `develop` runs [`release.yml`](.github/workflows/release.yml) in preview — a dry run that writes the version and notes a release would produce to the run summary. Pushing a `release/<date>` branch runs it for real: it tags that commit and publishes the GitHub release. Because the branch carries `develop`'s commits unchanged, the tag lands on a commit `develop` already has, so `git describe` on `develop` always sees the latest release. Commit subjects matter: `feat:` bumps the minor, `fix:` the patch, a `!` or a `BREAKING CHANGE:` footer the major, and anything else rides along without moving the number.

Deploy previews come from Netlify's Git integration, one per pull request. Production is built only by the Netlify build hook, which the `deploy-site` job of `release.yml` calls (its other jobs are `preview`, `guard`, `check`, `build` and `publish`) after a release is cut; [`netlify.toml`](netlify.toml) holds the build contract and skips any production build the hook did not start.

Dependabot opens weekly pull requests against `develop` for both the pnpm workspace and the action pins in `.github/workflows/`.

## Where things are

|                                                                                              |                                                                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| [`CONTEXT.md`](CONTEXT.md)                                                                   | Glossary and every settled decision, each pointing at the question that settled it. **Start here.**                              |
| [`docs/port-divergences.md`](docs/port-divergences.md)                                       | Every place the original Python and its written spec disagree, with a measured example and a disposition.                        |
| [`packages/rules/tests/golden-transcripts/`](packages/rules/tests/golden-transcripts/)       | Real before/after pairs, verified byte-identical to the Python. The regression net, also asserted against the Python batch tool. |
| [`packages/rules/tests/hand-written-examples/`](packages/rules/tests/hand-written-examples/) | One case per rule and per divergence, in isolation. Parsed directly by the test suite.                                           |
| [`packages/rules/src/`](packages/rules/src/)                                                 | The ported pipeline. Every quirk kept on purpose names the `docs/port-divergences.md` entry it reproduces.                       |
| [`packages/web/`](packages/web/)                                                             | The Vue app. Q16 variant C: the three Q13b stages, and a chip opening the rules drawer. File drop and download are yet to come.  |
| [`packages/web/tests/`](packages/web/tests/)                                                 | The component suite. `harness.test.ts` is the smoke test that proves the Vitest harness itself runs.                             |
| [`docs/grillings/`](docs/grillings/)                                                         | How the scope was decided, one file per round. Historical record — paths quoted inside are as they were at the time.             |
| [`docs/prototypes/`](docs/prototypes/)                                                       | Throwaway UI prototypes. Open the `.html` in a browser; no build step.                                                           |
| [`original-scripts/`](original-scripts/)                                                     | The Python being ported. Frozen as provenance.                                                                                   |
| [`.github/workflows/`](.github/workflows/)                                                   | Both pipelines: `pr-build.yml` checks every pull request, `release.yml` previews and publishes releases.                         |

## Licence

MIT — see [LICENSE](LICENSE).

# Contributing

Contributions are welcome, and the easiest way to help is a display report: a Visionect display not yet in the [compatible displays](README.md#compatible-displays) table, or a firmware version that works or doesn't. Bug reports and small fixes are welcome too. For larger changes, please open an [issue](https://github.com/kijart/inkcast/issues) first to agree on the approach.

Security problems are not reported in issues: see [SECURITY.md](SECURITY.md).

## Running inkcast locally

Requires [uv](https://docs.astral.sh/uv/). The Python version is pinned in `.python-version`, and the dependencies, development ones included, are locked in `uv.lock`.

```sh
uv sync                                # create .venv with the locked dependencies
uv run playwright install chromium     # the browser the renderer and its tests use
uv run pytest                          # run the tests
cp config.example.toml config.toml
uv run inkcast config.toml -v          # start inkcast with debug logs
```

The status page is then on http://localhost:8000, and displays connect on port `11113`. To try the container image, run `docker compose up --build`: [`compose.yaml`](compose.yaml) builds it from the repository.

CI runs the tests on every push to `master` and every pull request, and builds the image and runs it read-only, without capabilities and as a non-root user to check that it serves and renders. The tests use a fake display over TCP and a real headless Chromium, and never reach the network.

### Trying it with a display

Point the display at the machine running inkcast, as described in [Preparing the display](README.md#preparing-the-display-once), and watch the debug log: it shows the display's UUID when it connects, what it reports and every image sent. The status page shows the image the display should be showing, so a change to rendering can be checked there before the display wakes up.

## Display reports

A report for a display model or firmware version not yet in the [compatible displays](README.md#compatible-displays) table is welcome, whether it works or not. Open a [display report](https://github.com/kijart/inkcast/issues/new?template=display_report.yml) with:

- the model, and the firmware version shown on the status page;
- the panel size and driver from the `connected (...)` log line;
- what works: the image showing, sleep, the status on the status page, touch.

## Commits and pull requests

1. Fork the repository and create a branch from `master` (e.g. `fix/rotate-portrait`).
2. Keep each pull request to one change, and run `uv run pytest` before opening it.
3. Open the pull request against `master`, describing what changes and how it was checked.

Commit messages and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/): a single line of at most 72 characters, in English, in the imperative and without a final period (`fix(status): show the battery of a sleeping display`). Release Please reads them to decide the next version and write the changelog:

| Type | Use | Release |
| --- | --- | --- |
| `feat` | New feature (e.g. `feat(status): add a /health endpoint`) | minor (`x.Y.0`) |
| `fix` | Bug fix (e.g. `fix(render): wait for web fonts before the screenshot`) | patch (`x.y.Z`) |
| `perf` | Performance improvement | patch |
| `revert` | Reverts an earlier commit | patch |
| `docs`, `style`, `refactor`, `test`, `build`, `ci`, `chore` | Changes that users don't see | none on their own |

A breaking change adds `!` after the type (`feat!: …`). While the version is below 1.0 it makes a minor release; from 1.0 on, a major one (`X.0.0`).

## License

Contributions are licensed under the project's [MIT License](LICENSE).

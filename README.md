# dsh-plugin-index

Generated [Discover format-1](https://github.com/deepseek-ai/deepseek-harness)
plugin index for the GitHub topic [`dsh-plugins`](https://github.com/topics/dsh-plugins).

This repository owns index **generation and validation** for the DeepSeek
Harness plugin catalog:

- [`scripts/gen-plugin-index.py`](scripts/gen-plugin-index.py) scans the
  topic, follows workspace and monorepo package declarations, and emits only
  repositories whose default branch contains a genuine DSH bundle.
- [`scripts/check-plugin-index.py`](scripts/check-plugin-index.py) validates
  the result against Discover format 1.
- [`plugins.index.json`](plugins.index.json) is the validated snapshot
  published on `main` and refreshed by
  [`.github/workflows/update-index.yml`](.github/workflows/update-index.yml).

## npm name provenance

Every entry's npm name comes from the accepted package's own `package.json`
`name` field. It is **not** derived from the GitHub repository slug, owner, or
package directory. A monorepo member entered under `packages/foo` may
therefore be published as `@scope/foo`, and a repository whose name differs
from its package name still appears under the manifest's npm name. Duplicate
npm names are filtered deterministically after inspecting all candidates.

## Classification labels

Each repository's GitHub topics become Discover labels, so plugins can be
filtered by the labels the repository owner assigned on GitHub. The root
`metadata.labels` table declares every label in use and each plugin's
`metadata.labels` lists its own topics (sorted, deduplicated, with the scan
topic `dsh-plugins` omitted because every scanned repository carries it).

## Usage

```console
$ ./scripts/gen-plugin-index.py --output plugins.index.json \
    --previous plugins.index.json --jobs 24
$ ./scripts/check-plugin-index.py plugins.index.json
```

Set `GITHUB_TOKEN` (or `GH_TOKEN`) to scan with an authenticated GitHub API
limit. The workflow uses a GitHub App token when the repository has
`APP_ID` configured as a variable and `APP_PRIVATE_KEY` as a secret, and falls
back to the default `GITHUB_TOKEN` otherwise.

## Downstream consumer

[`WangYiBen0/deepseek-harnix`](https://github.com/WangYiBen0/deepseek-harnix)
vendors the published `plugins.index.json` as a pinned snapshot and freezes
each Git commit, manifest and dependency tree in its own plugin lock. Its
update workflow fetches the latest snapshot from this repository's `main`
branch; no generation or format-validation logic lives there.

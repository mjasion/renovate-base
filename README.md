# renovate-base

Shared [Renovate](https://docs.renovatebot.com/) presets for the mjasion repositories.

| Preset | File | Use for |
| --- | --- | --- |
| `local>mjasion/renovate-base` | `default.json` | every repository (Go, Docker, Kubernetes, GitHub Actions) |
| `local>mjasion/renovate-base:node` | `node.json` | npm / pnpm projects; already includes `default.json` |

```json5
{
  $schema: 'https://docs.renovatebot.com/renovate-schema.json',
  extends: ['local>mjasion/renovate-base:node'],
  // only rules specific to this repository
}
```

## Schedule

- **Normal updates:** once a week, on Saturday (Europe/Warsaw).
- **Open PRs:** `updateNotScheduled: false` means Renovate rebases them, adds newer versions and automerges them only on that day. To update one sooner, tick the rebase checkbox in the PR.
- **Security updates:** at any time, with no release-age wait. In `node.json`, Renovate adds the fixed version to `minimumReleaseAgeExclude` in `pnpm-workspace.yaml`, because pnpm rejects releases younger than 24h by default. This works only if that file sets `minimumReleaseAge` explicitly (e.g. `1440`). Fresh transitive packages are not exempted: such a PR needs a manual exclude or a 24h wait.
- **Different day:** set `schedule` at the top level of the repository's config.

## Groups

| PR | Contents | Preset |
| --- | --- | --- |
| `github-actions` | all actions | `default.json` |
| `go` | all Go modules, the `golang` image, `setup-go` version | `default.json` |
| `docker` | images in Dockerfiles and compose files, without majors | `default.json` |
| `python` | all Python packages | `default.json` |
| `node` | all npm packages, Node.js and pnpm | `node.json` |

- **Majors** of a group go to a second PR (`major-node`, `major-go`, ...). Docker majors get one PR per image.
- **Automerge** needs every update in the PR to allow it: a PR with only patches is automerged, one with a minor waits for review.
- **Kubernetes manifests, Helm and Argo CD** are not grouped by ecosystem: patches share one PR, digests share another, minors and majors are separate.
- **Security PRs** are never grouped.
- A repository can still move packages to their own PR with a `groupName` rule.

## Good to know

- Presets are read from `main` on GitHub, so a push here changes every repository on its next Renovate run.
- The later `packageRules` entry wins: `default.json`, then `node.json`, then the repository's own rules.
- A `packageRules` entry here also beats a top-level option in a repository. Keep options that repositories override, such as `minimumReleaseAge`, at the top level.
- `minimumReleaseAge` is only in `node.json`: Renovate holds back updates without a release timestamp, which would block some Docker images.
- `vulnerabilityAlerts` settings override `packageRules` for security PRs, but only for the keys they set. `default.json` sets no `automerge` there, so security patches are automerged by the patch rule and security minors and majors wait for review. `node.json` automerges all security PRs.

## Validate

```sh
npx --yes --package renovate -- renovate-config-validator --strict --no-global default.json node.json
```

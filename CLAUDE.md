# CLAUDE.md

Shared Renovate presets for the mjasion repositories. There is no build; the product is two JSON files. See `README.md` for usage, merge order and the validation command.

- `default.json`: rules for every repository. Must be plain JSON (no comments or trailing commas); explain rules in `description`.
- `node.json`: extends `default.json` and adds the release-age gate, security automerge and the npm group.

## Rules

- A push to `main` affects every consumer immediately. Run the validator first.
- Put a rule here when two or more repositories need it; otherwise keep it in the repository's own config.
- Do not put `isVulnerabilityAlert` in `packageRules`: it is not a matcher, it marks every matched update as a security alert. Use `vulnerabilityAlerts`.
- Do not set `automerge: true` in the `vulnerabilityAlerts` of `default.json`: it would also automerge security minors and majors, and a merge in the balena repositories deploys to devices.
- Keep `schedule` out of `packageRules`: a group takes the schedule of its first update, so mixed schedules make the day unpredictable.
- Do not group Kubernetes, Helm or Argo CD updates by ecosystem: they have no lockfile to conflict, and minors and majors of cluster services are reviewed one by one.

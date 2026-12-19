# Rulesets

The rulesets in force in the organization, one JSON file per ruleset, as
GitHub returns them. They are recorded here so that a change is reviewed in
a pull request instead of made unseen in the web interface.

The files are a record, read from GitHub on 2026-12-19. Nothing applies them
automatically: changing a file here does not change the ruleset, and changing
the ruleset on GitHub does not change the file.

## `_org/` — organization rulesets

These apply to every repository in the organization. Neither has any bypass
actors, so they bind organization owners too.

| File | Ruleset | Applies to | What it does |
|---|---|---|---|
| [`_org/creation.json`](_org/creation.json) | Creation | every repository | Restricts creating, deleting and transferring repositories. |
| [`_org/dco.json`](_org/dco.json) | DCO | the default branch of every repository | Changes arrive by pull request, the `DCO` status check must pass, and force pushes are blocked. No approving review is required. |

## Repository rulesets

A ruleset defined on one repository is in a directory named after that
repository. It applies in addition to the organization rulesets above. A
repository with none of its own has no directory; `governance` was the only
one that had any.

| File | Ruleset | Applies to | What it does |
|---|---|---|---|
| [`governance/clowarden.json`](governance/clowarden.json) | CLOWarden | the default branch of `governance` | The `CLOWarden` status check must pass, and the branch cannot be deleted or force pushed. No bypass actors. |

## Keeping this current

The files hold the fields GitHub accepts when a ruleset is written, in the
order it returns them, so a file can be compared with, or sent back to, the
REST API (`/orgs/Agent-Authority-Conformance/rulesets`, or
`/repos/Agent-Authority-Conformance/<repository>/rulesets` for a repository's
own). Organization rulesets need an organization owner's credential, and a
repository's need an admin of that repository. Rulesets are
matched to files by `name`, so keep that field stable.

Update this page when a ruleset is added, removed or changed.

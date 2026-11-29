# `master` takes changes only from a pull request's signed commits, fast-forwarded

Date: 2026-11-29

- A GitHub ruleset on `master` (Settings → Rules → Rulesets), modeled on checkmeup's, blocks
  deleting the branch and force-pushing to it, and requires linear history, signed commits and a
  pull request with 0 approvals. Nobody can bypass it. Nothing pushes straight to `master` that
  isn't a pull request's head.
- Every commit on `master` carries its author's own signature, so no GitHub merge button lands a
  change: rebase and merge recreates the commits with new hashes and no author signature, and a
  squash commit is GitHub's. A branch is rebased locally onto `master`, its commits signed by its
  author; once its pull request's checks pass, `git push origin <branch>:master` fast-forwards
  `master` to it, and GitHub marks the pull request merged.
- CodeQL runs from GitHub's settings, not from a workflow file (the repo has no `.github/`), and
  blocks a pull request on security alerts of high or worse, or on errors.
- The required status check is "Codacy Static Code Analysis", not Cloudflare's "Workers Builds":
  Workers Builds had run only on pushes to `master`, never on the earlier Dependabot pull requests,
  so requiring it could block every pull request.

## Considered options

- Squash-only merges (until 2026-11-29): the squash commit is signed by GitHub, not the author,
  and a branch's commits land on `master` as one.
- GitHub's rebase and merge: with signed commits required, GitHub refused it on 2026-11-18, since
  the commits it recreates aren't the author's.
- Requiring "Workers Builds": not shown to run on every pull request.

## Consequences

- A pull request opened from the web, such as Dependabot's, can't land as it is: check its branch
  out, rebase and sign it locally, push it, and fast-forward `master` once its checks pass.
- The ruleset's "allowed merge methods" no longer matter, since no pull request merges by button.
- If Codacy is disconnected, every pull request waits on its check: remove the check from the
  ruleset.

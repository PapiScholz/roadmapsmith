# Contributing

Thanks for your interest in contributing to RoadmapSmith.

Contributions are welcome. Please read through the guidelines below before opening a PR.

## Before You Start

- Read [README.md](./README.md) and [AGENTS.md](./AGENTS.md).
- Keep changes focused and scoped to a single purpose.
- Avoid unrelated refactors in the same PR.

## Local Development

The product is two skills: `skills/roadmap-init/SKILL.md` and `skills/roadmap-update/SKILL.md`.
Edit them there; `plugins/roadmapsmith/skills/` is a mirror kept in sync by a script.

```bash
npm run sync-skills          # copy skills/ to the plugins/ mirror
npm run check-skills         # fails if the mirror or the manifest versions drifted
node .github/scripts/version-guard.mjs --base HEAD
claude plugin validate .
npm pack --dry-run           # what the npm package ships
```

The pre-1.3 Node CLI is archived in the
[`v1.4.0` tag](https://github.com/PapiScholz/roadmapsmith/tree/v1.4.0/legacy).

## Branches and Commits

- Create a feature branch from `main`.
- Use clear commit messages describing intent and scope.
- Keep commits logically grouped and reviewable.

## Pull Requests

Include the following in your PR description:

- What changed and why.
- Any behavior or CLI output changes.
- Test coverage for new behavior.
- Known limitations or follow-up tasks.

PRs should pass tests before review.

## Testing Guidance

- Add or update tests for behavior changes.
- Preserve deterministic roadmap behavior.
- Keep test discovery scoped to `test/*.test.js` and avoid executing files in `test/fixtures`.

## Security

If you discover a vulnerability, follow [SECURITY.md](./SECURITY.md) and avoid public disclosure until maintainers confirm remediation.

## Code of Conduct

By participating, you agree to follow [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

<!-- levee-git-home:start -->
## Git home (Levee)
- Home: https://git.levee.io/levee-labs/levee-github-defaults (Forgejo). From a VM use http://levee-git:3000/levee-labs/levee-github-defaults.git
- Remote name `origin` must point there.
- Never push to github.com/levee-labs/.github: frozen after the switch, a read-only mirror.
- Push as the levee-agent-bot credential already configured for the host on levee-vm; never print, copy or commit tokens.
- PRs and review happen on https://git.levee.io.
- CI is Forgejo Actions: commit statuses, gate `levee-ci/gate`.
- Verify: `python3 <agent-operations>/scripts/levee_git_check.py check --root .`
<!-- levee-git-home:end -->

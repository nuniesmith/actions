# AGENTS.md — actions

A monorepo of reusable GitHub Actions composite actions and workflow templates shared across all `nuniesmith/*` projects: the `host-update` composite behind every host's daily updates, the Rust CI helpers, the crates.io publish lane (reusable publish workflow + version-bump action + release template), and server setup.

## Shared context

Read the shared agent context first: `soul.md` and `memory.md` (especially §1 and §9) in the [agents repo](https://github.com/nuniesmith/agents).

## Rules

- **Everything here is load-bearing for other repos.** A change to a composite action changes CI on freddy, sullivan, princess, the crates and more at once. Test against one consumer first, and say in the commit which consumers you verified.
- The version tags are contracts: `v1` and `v1.0.0` both point at the same verified commit for the crates lane. Moving a major tag is a release decision — Jordan's, not yours.
- This repo is public, so its Actions minutes are free. The private consumer repos (2,000 min/month on GitHub Free) are the budget to protect: don't make shared workflows chattier or slower without a reason.
- The `host-update` composite holds back major upgrades of no-rollback services; the `allow_major` dispatch input is the only way through. Keep that gate.
- No secrets in workflow files — consumers pass their own via `secrets:`.

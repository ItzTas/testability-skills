# testability

A Claude Code plugin that makes Claude work out how it will check its own work before it builds something only you could check.

Without it, Claude often finds out too late that a change can't be tested without you. Maybe the command only asks questions interactively, the feature only kicks in at 23:00, or the flow needs a real account or your live install. At that point it hands the check back to you. With the plugin, the first step of the plan is building a way to verify, like a flag for each prompt, an isolated test build, an offset clock, a test account or a dry-run mode.

## What it adds

- A `SessionStart` hook that gives Claude the rule at the start of every session.
- The `testability` skill, which Claude loads when it designs or plans a change. It lists the usual ways to make something verifiable. It also covers checks that really need you (hardware, a real TTY, a password): Claude scripts everything around them and asks you once, at the end.

## Install

```
/plugin marketplace add ItzTas/testability-skills
/plugin install testability@testability
```

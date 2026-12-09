---
name: testability
description: Use when designing, planning or implementing something whose result you couldn't check on your own, such as interactive prompts, real accounts or servers, behavior tied to the time of day, hardware, sudo, or the user's live install. Plan and build the means to verify it yourself before asking the user to.
---

# Testability

If the only way to know a change works is for the user to try it, the work isn't finished. Make
verification something you can run, and put that in the design and the plan, not after the code.

## When designing or planning

For each behavior, ask: how will I check this without the user? When the answer is "I can't",
the first task of the plan is to create the way. Usual ways:

- **Interactive input:** a flag for every prompt (`--password-stdin`, `--yes`, `--defaults`), so
  a script can drive it. Keep the prompts for humans.
- **The user's real install or data:** a test build or an isolated instance with its own state
  directory, socket and config, that can't touch the real one.
- **Time:** an injectable or offset clock, so "at 23:00" and "after 24 hours" run in seconds.
- **Accounts and servers:** a dedicated test account with its secret in an agreed place (keyring,
  a 600 file), or a throwaway local server the tests start themselves.
- **Destructive or physical actions** (power off, delete, send): a dry-run mode or a fake backend
  that records what would have happened.
- **UI:** a headless mode, screenshots, or a state dump you can read.

Write the verification as a script or test that someone else can rerun, not a one-off command.

## When it really needs the user

Some checks need hardware, a real TTY, a password you don't have, or a logout. Prepare everything
around them: a script that does the rest and prints what to look for. Ask once, at the end, for
all of them together, and say what each one proves.

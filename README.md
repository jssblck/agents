# agents

Jess's agent skills, one directory per skill, in the
[Agent Skills](https://agentskills.io/specification) format.

Project skills live under `skills/`. Machine skills live under `machine/`.

Use [project-bootstrap](skills/project-bootstrap/SKILL.md) when requesting
repository setup or the full project template. Ordinary coding uses the existing
toolchain and does not add review gates or release infrastructure.

```sh
./install -g   # install the machine pack and craft skills at user level
./install      # sync project skills into the current repo; keep the project's own
```

`-g` installs `machine/` plus `code-craft`, `database-craft`, and `testing-craft`
globally, replacing older copies of those skills and leaving other user-level
skills alone. Install all of `skills/` per project with `./install`.

Without `-g`, installs the project pack into the current directory (`.agents/skills/`, linked from `.claude/skills/`, recorded in `skills-lock.json`). Copies of skills this repo has deleted are removed when git does not track them. Project-owned skills and installs from other sources stay.

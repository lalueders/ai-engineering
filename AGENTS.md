# Repository Guidance

- This repository is for reusable agents, skills, commands, and workflows for AI-assisted software engineering; keep additions reusable rather than application-specific.
- The repository currently has no manifests, source tree, CI, or build/test/lint tooling. Do not invent project commands; derive and document them when executable configuration is added.

## Synchronizing the Global OpenCode Configuration

This repository contains a version-controlled copy of the global OpenCode `AGENTS.md` file as `GLOBAL_AGENTS.md`.
The purpose of this file is to keep the global OpenCode instructions synchronized across multiple development machines. OpenCode does not use this file directly.

### Export the current global configuration

After updating your global configuration, copy it into the repository:

```
cp ~/.config/opencode/AGENTS.md ./GLOBAL_AGENTS.md
````

Commit the updated file as part of your changes.

### Import the configuration on another machine

After cloning or pulling the repository, update your local OpenCode configuration:

```
cp ./GLOBAL_AGENTS.md ~/.config/opencode/AGENTS.md
```

### Notes

`GLOBAL_AGENTS.md` is the version-controlled source used to synchronize personal OpenCode instructions.
`~/.config/opencode/AGENTS.md` is the active file used by OpenCode.
Project-specific instructions remain in the repository's `AGENTS.md` file and should only contain rules that apply to this project.
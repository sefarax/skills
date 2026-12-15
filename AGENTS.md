# Agent Instructions

## Repository purpose

- This repository is a plugin marketplace for the owner's custom skills, agents, and principles.
- When a change adds, moves, or renames a published plugin, update its marketplace entry and verify that it points to the correct plugin directory.

## Working in this repository

- Do not commit changes. Finish with a short suggested commit message.
- Before spawning a subagent, notify the operator with the iteration number (and total when known), role, model version, reasoning effort, and assigned problem. Use this format:

  Spawning subagent: iteration `{current iteration[/total]}` role `{role}` model `{model version and reasoning effort}` instructed to {assigned problem}

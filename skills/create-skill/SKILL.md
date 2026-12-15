---
name: create-skill
description: Create or update reusable agent skills with a 200-line limit per file. Use when drafting a SKILL.md, organizing supporting resources, or shortening an existing skill.
---

# Create a skill

Use a directory named after the skill and add a `SKILL.md` with `name` and `description` in its YAML frontmatter. Describe what the skill does and when to use it. In the body, keep the core workflow, the rules that apply every time, and links to any supporting resources.

## Keep files under the limit

Every text file in the skill must be 200 lines or fewer, including `SKILL.md`, references, scripts, and configuration. Count frontmatter, comments, and blank lines. If a file exceeds the limit, remove repetition or split it by topic or responsibility. Keep the result readable.

- Use `references/` for detailed examples, schemas, or procedures needed only for certain tasks. Link each reference where it becomes relevant and say when to read it.
- Use `scripts/` for repeatable work such as validation, transformations, or report generation. Document when to run each script, its inputs, and its outputs. Run new or changed scripts with representative inputs before finishing.
- Add supporting files only when the workflow needs them.

Before finishing, check the line count of each text file, confirm that the skill name matches its directory, and verify that referenced paths resolve.

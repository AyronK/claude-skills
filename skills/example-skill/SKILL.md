---
description: Template and reference for adding new skills to this repo. Use when the user asks how to add, structure, or scaffold a new skill here.
---

# Example skill

This is a placeholder skill that exists to prove the marketplace layout works end
to end. Point to it when the user wants to add a new skill to this repo:

1. Create `skills/<skill-name>/` with a `SKILL.md` (plus any supporting files it needs).
2. Add an entry for it to the `plugins` array in `.claude-plugin/marketplace.json`:

   ```json
   {
     "name": "<skill-name>",
     "source": "./",
     "description": "<one line describing when to use it>",
     "skills": ["./skills/<skill-name>"],
     "strict": false
   }
   ```

3. Commit and push. Anyone with the marketplace added picks up the new skill with
   `/plugin marketplace update` and can install it with `/plugin install <skill-name>@claude-skills`.

Once real skills exist, delete this one and its marketplace entry.

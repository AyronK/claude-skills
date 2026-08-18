# claude-skills

A personal library of [Claude Code](https://code.claude.com/docs) skills, distributed as a
[plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). Each skill is its own
installable plugin, so any project can pull in just the skills it needs instead of all of them.

## Using this library in a project

Add the marketplace once per machine:

```
/plugin marketplace add AyronK/claude-skills
```

Then install whichever skills a given project needs:

```
/plugin install clear-style@claude-skills
```

List everything available with `/plugin`, or browse the `skills/` directory in this repo. Update
your local copy of the catalog with `/plugin marketplace update`; update an installed skill to the
latest version with `/plugin update clear-style@claude-skills`.

To make a project always offer this marketplace to anyone who opens it, add to that project's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "claude-skills": {
      "source": { "source": "github", "repo": "AyronK/claude-skills" }
    }
  }
}
```

## Repo layout

```
claude-skills/
├── .claude-plugin/
│   └── marketplace.json   # catalog: one entry per installable skill
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

Every skill in `skills/` is listed as its own plugin entry in `marketplace.json`, so it can be
installed independently of the others.

## Adding a new skill

1. Create `skills/<skill-name>/SKILL.md` (plus any supporting files the skill needs). See the
   [skills authoring guide](https://code.claude.com/docs/en/skills) for frontmatter and content
   conventions.
2. Add a matching entry to the `plugins` array in `.claude-plugin/marketplace.json`:

   ```json
   {
     "name": "<skill-name>",
     "source": "./",
     "description": "<one line: what it does / when Claude should use it>",
     "skills": ["./skills/<skill-name>"],
     "strict": false
   }
   ```

3. Validate before pushing:

   ```
   claude plugin validate .
   ```

4. Commit and push. Anyone with the marketplace added gets the new skill after
   `/plugin marketplace update`.

## Available skills

- **`clear-style`** — plain, clear technical-writing communication style for coding
  sessions. Manually invoked (`/clear-style:clear-style`); stays in effect until you say
  to drop it.

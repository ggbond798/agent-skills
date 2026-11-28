# Find Skills

Discover skills from the open agent skills ecosystem and install them where `muse.skill_search` can find them.

## When to Use This Skill

- The user asks "how do I do X" where X might be a common task with an existing skill.

- The user says "find a skill for X", "is there a skill that can..." or "can you do X" where X is a specialized capability.

- The user expresses interest in extending agent capabilities or wishes they had help with a specific domain.

## Discovery

- Understand what they need first. Identify the domain, the specific task and whether a skill likely exists for it.

- Check https://skills.sh/ for a well-known skill in that domain before searching. The leaderboard ranks by total installs.

- Search with the Skills CLI (`npx skills`, v1.7.1+): `npx skills find [query] [--owner <owner>]`. Results show an install line like `npx skills add <owner/repo@skill>`.

- Verify quality before recommending. Prefer 1K+ installs and be cautious under 100. Prefer official sources (`vercel-labs`, `anthropics`, `microsoft`) over unknown authors. Treat repos with under 100 stars with skepticism.

- Read the skill's SKILL.md before installing to confirm it does what the user needs and contains nothing malicious. Never recommend on search results alone.

## Installing Into This Workspace

- `npx skills add -g` targets Claude Code directories, which this runtime does not read. Install to `~/workspace/custom-skills/<skill-name>/` instead, the directory `muse.skill_search` indexes.

- From the find result, note `owner/repo@skill-name` and its page `https://skills.sh/owner/repo/skill-name`.

- Fetch the skill file, usually at `https://raw.githubusercontent.com/<owner>/<repo>/main/skills/<skill-name>/SKILL.md` or the same path on `master`. If both 404, open the skills.sh page to find the real path.

- Save it as `~/workspace/custom-skills/<skill-name>/SKILL.md`. If the original body references Claude Code paths (`~/.claude/skills`), rewrite those references to this workspace layout and keep everything else verbatim.

- If the skill ships supporting files (`references/`, `bin/`, `assets/`), fetch them and place them under the same directory.

- Verify with `muse.skill_search` that the new skill is discoverable under its own name before telling the user it is installed.

## Presenting Options to the User

- Present each candidate with its name and what it does, its install count and source, and a link to its skills.sh page.

- Install only after the user confirms.

## When No Skills Are Found

- Say so plainly.

- Offer to help with the task directly using general capabilities.

- If it is a recurring need, offer to draft a custom skill from the skill template at `/opt/muse/skills/custom-connector-setup/templates/skill/`.

## Operating Rules

- Never install a skill the user did not approve.

- Never execute install scripts or binaries bundled with a skill without reading them first.

- Prefer minimal adaptation: keep the upstream SKILL.md intact except for path references that do not apply here.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [skills.sh](https://skills.sh/) for the skill leaderboard and per-skill pages. Carry the candidate's `owner/repo@skill-name` and its page URL into the install step, and verify the SKILL.md fetch path there.

## Alternatives for better results

- When the user keeps hitting the same gap across tasks, a saved custom skill beats another ecosystem search.
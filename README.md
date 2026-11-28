# Agent Skills

A personal collection of [Agent Skills](https://agentskills.io) (SKILL.md format) that I use and maintain with my AI agent. Each skill is a self-contained playbook: when to use it, how to do the work, and how to verify the result.

个人维护的 Agent Skills 合集：每个技能是一个独立的工作手册（SKILL.md 格式），写清触发场景、执行方法和验收标准，供 AI Agent 直接加载使用。

## Skills

| Skill | What it does |
| --- | --- |
| [work-mode-playbooks](work-mode-playbooks/) | Ten working modes for an agent: execute-to-done, fact/inference/unknown answers, red-team review, draft scoring, decision-grade research, product thinking, automation audits, goal breakdown, pre-mortem, four-lens plan review. |
| [loon-config-review](loon-config-review/) | Audit and clean Loon proxy configs: duplicate rule sets, orphan groups, certificate and secret handling. |
| [sub-store-script-fix](sub-store-script-fix/) | Debug and fix Sub-Store script operators (GeoIP renaming etc.) with verified call shapes and visible failures. |
| [local-find-skills](local-find-skills/) | Discover and install agent skills from the open skills ecosystem (skills.sh). |
| [x-post-reader](x-post-reader/) | Read a specific X (Twitter) post, including long-form Articles, via the public FxTwitter API — no account or API key needed. |

## Usage

Copy any skill folder into your agent's skills directory (for example `~/.agents/skills/` or your workspace custom-skills folder) and it will be picked up by name/description matching.

## License

MIT — see [LICENSE](LICENSE).

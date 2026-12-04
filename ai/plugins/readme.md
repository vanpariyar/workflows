# Labnol Blogging Skills

Three installable agent skills distilled from Amit Agarwal's [*How to Write a Successful Blog*](https://www.labnol.org/internet/blogging/writing-successful-blog/1896) (Digital Inspiration), packaged for Antigravity (`agy`), Claude Code, and any [Agent Skills](https://agentskills.io)-compatible tool.

## Included Skills

| Skill | When to use |
| --- | --- |
| [`blog-writing-craft`](./skills/blog-writing-craft/SKILL.md) | Drafting or reviewing posts, rewriting headlines/excerpts, checking voice, visuals, and editorial credibility |
| [`blog-seo-readability`](./skills/blog-seo-readability/SKILL.md) | Auditing WordPress setup, HTML source order, headings/anchors, internal/outbound links, typography, and speed |
| [`blog-growth-maintenance`](./skills/blog-growth-maintenance/SKILL.md) | Planning manual newsletters, About page updates, archive pruning, analytics diagnosis, monetization, and outreach |

## Installation

### Antigravity (`agy`)

```bash
agy plugin install ./.agents/plugins/labnol-blogging
```

If this folder is inside a project's `.agents/plugins/`, Antigravity discovers it automatically in that workspace.

### Claude Code

Copy the skills globally (or per-project into `.claude/skills/`):

```bash
cp -R ./.agents/plugins/labnol-blogging/skills/* ~/.claude/skills/
```

Or load the plugin directory directly in Claude Code:

```bash
claude --plugin-dir ./.agents/plugins/labnol-blogging
```

### Other Agents (`npx skills`, Cursor, Codex, OpenCode)

```bash
npx skills add ./.agents/plugins/labnol-blogging -g
```

Or copy `skills/*` into `~/.agents/skills/` (or your project's `.agents/skills/`).

## Usage Examples

Once installed, the agent activates the matching skill automatically when you ask things like:

- *"Review this blog draft and rewrite the headline to avoid clickbait."* -> `blog-writing-craft`
- *"Audit our WordPress post template for HTML source order, anchored headings, and internal linking."* -> `blog-seo-readability`
- *"Check our old blog posts for pruning and help structure a manual weekly newsletter."* -> `blog-growth-maintenance`

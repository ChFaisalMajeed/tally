# Fieldform

**One portable agent skill for designing and building interfaces.**

Fieldform helps a coding agent decide what a person needs to do, choose a visual direction, implement the interaction and review the result. It keeps project decisions in `DESIGN.md` so another agent can pick up the work.

[Skill](skills/fieldform/SKILL.md) · [Project template](skills/fieldform/DESIGN.md) · [Worked example](examples/dispatch/DESIGN.md) · [MIT license](LICENSE)

## Install

From a project with Node and npx available, run the following command and select your agent in the installer.

```sh
npx skills add ChFaisalMajeed/fieldform --skill fieldform
```

For a user-wide install with Codex and Claude Code, use

```sh
npx skills add ChFaisalMajeed/fieldform --skill fieldform -g -a codex claude-code
```

### Manual installation

Download the [main branch archive](https://github.com/ChFaisalMajeed/fieldform/archive/refs/heads/main.zip) or clone the repository.

```sh
git clone https://github.com/ChFaisalMajeed/fieldform.git
```

Copy the entire `skills/fieldform` folder into one of these locations. Keep the references beside SKILL.md. On Windows, `~` means your user profile.

| Scope | Destination |
| --- | --- |
| Codex or compatible shared discovery | `~/.agents/skills/fieldform/` |
| Claude Code | `~/.claude/skills/fieldform/` |
| Project | `.agents/skills/fieldform/` or `.claude/skills/fieldform/` |

Start a fresh session. Try `$fieldform` in Codex or `/fieldform` in Claude Code. For agents without skill discovery, include the folder in the workspace and ask the agent to read `skills/fieldform/SKILL.md` and follow its relative links. The skill itself is Markdown. It requires no runtime, API key or other skill. Actual editing and preview capabilities depend on the host.

## Try it

> Use Fieldform to build a dashboard for a dispatcher who needs to rescue late deliveries. Show the next action, handle missing ETAs and capture design decisions in DESIGN.md.

> Review our signup flow with Fieldform. Keep this read-only. Rank the three most consequential problems and explain how to reproduce each.

> Use Fieldform to make this cafe page specific to the venue. Preserve the menu and hours. Make directions easy to find on a phone.

## How the files work

The entry point selects focused guides for [art direction](skills/fieldform/references/direction.md), [product UI](skills/fieldform/references/product.md), [motion](skills/fieldform/references/motion.md) and [review](skills/fieldform/references/review.md). The project template travels with the skill. Adapt it in the project, keeping any existing decisions intact.

For manual updates, pull the repository and replace only the installed skill folder after preserving local edits. To uninstall a manual copy, remove that folder. Your project DESIGN.md remains yours.

## Contributing

Include a short example request, the decision that failed and how the change improves it. Keep examples fictional or cleared for publication. Check relative links and keep the manual installation self-contained.

## Origin and license

Fieldform is an independent synthesis of common design practices and the author's workflow. The design areas were informed by experience with [Emil Kowalski's skills](https://github.com/emilkowalski/skills), [Taste](https://github.com/Leonxlnx/taste-skill), [Impeccable](https://github.com/pbakaus/impeccable), [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) and [Unslop by Damir Sokolovsky](https://github.com/heydamir/unslop). These projects are independent and retain their own licenses. Fieldform distributes its own instructions and examples under MIT.

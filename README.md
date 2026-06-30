# ux-design

A Claude Code skill that makes AI-generated UI look less AI-generated.

## Before / after

https://github.com/user-attachments/assets/ca5782f7-c935-48dc-804d-13fa6da73db0

Same brief, two passes — one with the skill, one without. Drag the slider in the demo to see the difference.

## Why I built this

Out of the box, Claude Code prototypes work — but they look AI-generated. Inter at 16px. Tailwind blue buttons. Three-card feature grids. Centered gradient hero. You know the look.

It's not one thing — it's the stack of defaults all landing together. So I wrote a single markdown skill that:

- bans the most common AI defaults
- forces a few decisions up front (aesthetic direction, type and color tokens, one distinctive move per screen)
- runs a self-critique step before declaring the work done

When triggered, the visual quality of the output is meaningfully better: more considered, less generic, more "human-designed."

## What it does

The skill walks Claude through a workflow whenever it's about to design UI:

1. **Pick an aesthetic direction and commit.** Editorial, Swiss/minimal, modern-warm, or technical/mono-flavored. No averaging.
2. **Define tokens before components.** Type scale, spacing, color — written as variables first. No inline hex codes after this point.
3. **Earn one distinctive non-template move per screen.** A pull quote, oversized section markers, an asymmetric layout, a custom underline — something that wouldn't fall out of a template.
4. **Audit against an anti-defaults list.** No Tailwind blue, no centered gradient hero, no three-card feature grid, no Lucide-icon sprinkle, no 16px body on marketing pages.
5. **Self-critique before showing the result.** Body ≥ 18px? Single focal point per screen? One accent color, used sparingly? Distinctive move strong enough that removing it would leave a generic page?

The output includes a top-of-file comment stating which direction was chosen and what the distinctive move is — so you can audit the decisions.

## Install

Two locations, depending on scope.

### Per project (recommended for trying it out)

```bash
mkdir -p .claude/skills/ux-design
curl -o .claude/skills/ux-design/SKILL.md \
  https://raw.githubusercontent.com/Nima-Edelkhani/claude-ux-design-skill/main/SKILL.md
```

Or clone and copy:

```bash
git clone https://github.com/Nima-Edelkhani/claude-ux-design-skill.git
mkdir -p .claude/skills/ux-design
cp claude-ux-design-skill/SKILL.md .claude/skills/ux-design/SKILL.md
```

### Globally (every project, every session)

```bash
mkdir -p ~/.claude/skills/ux-design
cp claude-ux-design-skill/SKILL.md ~/.claude/skills/ux-design/SKILL.md
```

## Use

Claude Code auto-discovers skills in `.claude/skills/`. The frontmatter `description:` in `SKILL.md` is what triggers auto-loading — anything that sounds like UI work (landing page, app screen, dashboard, restyling, frontend mockup, Tailwind or shadcn work) will pull this skill in automatically.

You can also invoke it explicitly:

```
/ux-design
```

Then give Claude your design brief as usual. The skill takes it from there.

## Tuning

The skill is opinionated, but the dials are yours. Open `SKILL.md` and edit:

- The four aesthetic directions (add your own, remove ones you don't like)
- The accent color palette (the default bans Tailwind blue and suggests terracotta, deep green, navy, etc.)
- The type scale and spacing defaults
- The anti-defaults blacklist
- The self-critique checklist

If you find a default that consistently slips past the skill, add it to the anti-defaults list and the self-critique will start catching it.

## License

MIT

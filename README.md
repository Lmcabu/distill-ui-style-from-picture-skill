# visual-style-distiller

A Claude Code skill that distills the transferable visual language of reference screenshots or images into an original frontend design system and implementation.

## What it does

Give it one or more reference images (screenshots, mockups, photographs, existing UIs). It:

1. Extracts transferable visual principles — mood, composition, color, typography, shape, depth, motion
2. Separates design language from protected brand expression
3. Defines a reusable design token system
4. Implements an original interface in your existing stack
5. Validates responsiveness, accessibility, and visual coherence

The reference is treated as a design teacher, not a blueprint.

## Installation

```bash
claude mcp install visual-style-distiller
```

Or manually:

```bash
mkdir -p ~/.claude/skills/visual-style-distiller
cp SKILL.md ~/.claude/skills/visual-style-distiller/
```

## Usage

The skill activates automatically when Claude Code detects relevant trigger phrases. You can also invoke it explicitly:

```
/visual-style-distiller
```

### Trigger phrases

- "Use this screenshot as the visual reference for my frontend."
- "Distill the design style of this app."
- "Make my page feel like this image, but do not copy it."
- "Extract a reusable design system from these screenshots."
- "Redesign this React page using the visual language of this reference."
- "Audit my current UI against this visual direction."
- "Reference this style."
- "蒸馏这张图的前端设计风格。"
- "参考这个 UI，但是不要一比一复制。"
- "把这几张截图提炼成一套可复用的设计系统。"

### Modes

| Mode | When to use |
|------|-------------|
| **Distill** | You want a style spec or design system, no code changes |
| **Implement** | You want pages or components built from a visual reference |
| **Audit** | You have an existing UI and want it to feel closer to a reference |

## What it will not do

- Pixel-perfect cloning of third-party interfaces
- Reproducing logos, brand assets, proprietary illustrations, or photographs
- Copying source code or CSS from referenced products
- Exact recreation of a recognisable interface's distinctive composition

## License

MIT

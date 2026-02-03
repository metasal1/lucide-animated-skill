# Lucide-Animated Skill

Claude Code skill for working with [lucide-animated](https://lucide-animated.com) - a free, open-source collection of 350+ animated React icons.

## Overview

This skill provides comprehensive guidance for integrating and customizing lucide-animated icons in React and Next.js projects. It covers installation, usage patterns, customization, accessibility, and performance optimization.

## What is lucide-animated?

lucide-animated is a collection of beautifully animated React icons built with:
- **Motion** (formerly Framer Motion) for smooth animations
- **Lucide** icons as the base design system
- **TypeScript** for full type safety
- **MIT License** for personal and commercial use

## Features

- 350+ animated icons across multiple categories
- Copy-paste ready React components via shadcn CLI
- Fully customizable SVG properties
- Dark/light theme support
- TypeScript support
- Accessible and performance-optimized

## Installation

```bash
pnpm dlx shadcn add @lucide-animated/{icon-name}
```

Icons use kebab-case naming (e.g., `arrow-right`, `check-circle`).

## Quick Example

```tsx
import { ArrowRight } from "@/components/ui/arrow-right"

export default function Example() {
  return <ArrowRight className="w-8 h-8 text-blue-500" />
}
```

## What This Skill Covers

- Installing and importing icons
- Customizing size, color, and styling
- Controlling animations with Motion props
- Implementing accessible icon components
- Performance optimization strategies
- Troubleshooting common issues
- Framework alternatives (Svelte, Vue, Angular, Flutter)

## Using This Skill

This skill is designed for use with Claude Code. It provides:
- Best practices for icon implementation
- Code examples and patterns
- Accessibility guidelines
- Performance optimization tips
- Troubleshooting guidance

## Resources

- **Website**: https://lucide-animated.com
- **GitHub**: https://github.com/pqoqubbw/icons
- **Creator**: [@pqoqubbw](https://x.com/pqoqubbw)
- **License**: MIT

## Framework Ports

- **Svelte**: [movingicons.dev](https://movingicons.dev)
- **Vue**: [imfenghuang.github.io/icons](https://imfenghuang.github.io/icons)
- **Angular**: [ajitzero/animated-icons](https://github.com/ajitzero/animated-icons)
- **Flutter**: flutter_lucide_animated package

## Contributing

Contributions to improve this skill documentation are welcome. The main lucide-animated project also accepts contributions - see their [CONTRIBUTING.md](https://github.com/pqoqubbw/icons/blob/main/CONTRIBUTING.md).

## License

This skill documentation is provided as-is for use with Claude Code. The lucide-animated library itself is MIT licensed.

# Colin's Project Documentation

Beautiful documentation site showcasing all of Colin's projects in AI, agents, infrastructure, and developer tools.

Built with [Mintlify](https://mintlify.com) — the modern documentation platform.

## What's Inside

- **Latest Projects** — Newest work in AI tooling and agent infrastructure
- **AI & Agents** — Comprehensive guides for OpenClaw, OpenClaude, and more
- **Developer Tools** — Documentation for deployment, cloud infrastructure, and integrations
- **Community Projects** — Details on community platforms and events
- **Project Archive** — Earlier projects and learning resources

## Quick Start

### Local Development

```bash
npm install -g mintlify
mintlify dev
```

Visit `http://localhost:3000` to see your documentation.

### Editing Content

All documentation is in Markdown/MDX format:
- `introduction.mdx` — Home page
- `about.mdx` — About Colin
- `projects/` — All project documentation organized by category

### Navigation Structure

```
projects/
├── latest/          # Most recent projects
├── ai/              # AI & Agent frameworks
├── tools/           # Developer tools
├── infrastructure/  # Cloud & deployment
├── community/       # Community projects
├── web/             # Web & creative apps
└── archive.mdx      # Earlier projects
```

## Customization

### Colors

Edit `mint.json` to customize colors:

```json
"colors": {
  "primary": "#0D9373",
  "light": "#07C983",
  "dark": "#0D9373"
}
```

### Logo

Add your logo to a `logo/` folder:
- `logo/dark.svg` — Dark mode logo
- `logo/light.svg` — Light mode logo

### Navigation

Modify the `navigation` array in `mint.json` to reorganize projects or add sections.

## Deployment

### Deploy to Mintlify Cloud

1. Create an account at [mintlify.com](https://mintlify.com)
2. Connect your GitHub repository
3. Mintlify automatically deploys on each push to `main`

### Deploy to Vercel

```bash
npm install -g vercel
vercel
```

### Deploy to Netlify

```bash
netlify deploy --prod
```

## Project Information

This documentation showcases projects including:

- **OpenClaw** — Personal AI assistant framework
- **OpenClaude** — Claude Code for any LLM
- **Dockingstation** — AI development container
- **OpenEngineer** — Agent harness framework
- **Minions** — Agentic engineering reference
- **Nebius Skill** — Cloud infrastructure integration
- And many more...

## Contributing

To add or update project documentation:

1. Create/edit `.mdx` files in the `projects/` directory
2. Update `mint.json` navigation if adding new sections
3. Push to GitHub
4. Mintlify automatically rebuilds and deploys

## Resources

- [Mintlify Documentation](https://mintlify.com/docs)
- [MDX Guide](https://mintlify.com/docs/components/basics/markdown)
- [Mintlify Components](https://mintlify.com/docs/components/overview)

## Contact

- **GitHub**: [@opencolin](https://github.com/opencolin)
- **Twitter**: [@dablclaw](https://x.com/dablclaw)
- **Email**: [collin@dabl.club](mailto:collin@dabl.club)

---

Built with ❤️ using [Mintlify](https://mintlify.com)

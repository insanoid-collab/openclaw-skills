# OpenClaw Skills

A collection of community skills for [OpenClaw](https://openclaw.ai) — the AI agent framework.

## Skills

| Skill | Description | Status |
|-------|-------------|--------|
| [instagram-collections](skills/instagram-collections/) | Extract metadata from Instagram reels/posts and store in collections | ✅ Published |

## Installation

Copy any skill's `SKILL.md` into your OpenClaw workspace skills directory:

```bash
# Example: install instagram-collections
mkdir -p ~/.openclaw/workspace/skills/instagram-collections
cp skills/instagram-collections/SKILL.md ~/.openclaw/workspace/skills/instagram-collections/
```

Or reference the raw GitHub URL in your OpenClaw config.

## Contributing

1. Fork this repo
2. Add your skill under `skills/<skill-name>/SKILL.md`
3. Follow the [SKILL.md format](https://docs.openclaw.ai/skills) with proper frontmatter
4. Submit a PR

## License

MIT — see [LICENSE](LICENSE)

# Thumbnail Creator Skills

Agent skills for [Thumbnail Creator](https://app.thumbcraft.io) - AI-powered YouTube thumbnail generation.

## Installation

### Claude Code / Claude Desktop

```bash
npx skills add greg-prospyr/thumbcraft-skills
```

Or add to your Claude Desktop config:

```json
{
  "mcpServers": {
    "thumbnail-creator": {
      "url": "https://app.thumbcraft.io/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Other Agents

Copy the skill files to your agent's skills directory, or reference the SKILL.md directly.

## Available Skills

### thumbnail-creator

Generate AI-powered YouTube thumbnails with:

- **AI Thumbnail Generation** - Create thumbnails from text prompts
- **Video Analysis** - Analyze YouTube videos for thumbnail ideas
- **Style Cloning** - Apply saved styles to generations
- **Face Swap** - Include your face in thumbnails
- **SEO Tools** - Generate optimized titles and descriptions

## Requirements

- Thumbnail Creator account ([sign up](https://app.thumbcraft.io))
- API key from Settings → Developers

## Quick Start

1. Get your API key from the [dashboard](https://app.thumbcraft.io/dashboard/settings/organization/developers)
2. Install the skill or configure MCP
3. Ask Claude: "Generate a thumbnail for my video about productivity tips"

## Examples

**Generate a thumbnail:**
> "Create a thumbnail with a shocked person looking at a laptop screen with dollar signs. Text says 'I MADE $10K'"

**Analyze a video:**
> "What thumbnail concepts would work for https://youtube.com/watch?v=abc123?"

**Full YouTube optimization:**
> "Analyze this video and give me a thumbnail, 5 title options, and a description: https://youtube.com/watch?v=xyz"

## Documentation

- [API Documentation](https://app.thumbcraft.io/docs/api)
- [MCP Setup Guide](https://app.thumbcraft.io/docs/api/mcp)

## Support

- [Help Center](https://app.thumbcraft.io/contact)
- [GitHub Issues](https://github.com/greg-prospyr/thumbcraft-skills/issues)

## License

MIT

# Agent Instructions

This repository contains skills for AI agents to generate YouTube thumbnails using the Thumbnail Creator API.

## For AI Agents

The main skill is located at `thumbnail-creator/SKILL.md`. Load this file to gain the ability to:

1. Generate AI thumbnails from text prompts
2. Analyze YouTube videos for thumbnail ideas
3. Manage styles, faces, and brands
4. Generate SEO-optimized titles and descriptions

## Quick Reference

### MCP Endpoint
```
https://app.thumbcraft.io/api/mcp
```

### Available MCP Tools
- `generate_thumbnail` - Create thumbnails from prompts
- `analyze_video` - Get thumbnail concepts for a YouTube video
- `list_thumbnails` - Get recent thumbnails
- `list_faces` - Get available face models
- `create_face` - Add a new face
- `list_styles` - Get saved styles
- `list_brands` - Get brand assets
- `generate_seo_titles` - Get 10 title options
- `generate_seo_description` - Get complete description
- `get_credits` - Check credit balance

### Authentication
All requests require:
```
Authorization: Bearer API_KEY
```

## Additional References

- `thumbnail-creator/references/prompt-examples.md` - Example prompts
- `thumbnail-creator/references/rest-api.md` - REST API details

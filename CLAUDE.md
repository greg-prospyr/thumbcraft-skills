# Claude Instructions

When users ask about YouTube thumbnails, thumbnail generation, or video optimization, use the thumbnail-creator skill.

## Skill Location

The main skill file is at `thumbnail-creator/SKILL.md`.

## When to Use

Use this skill when users:
- Want to create or generate YouTube thumbnails
- Need thumbnail ideas for a video
- Ask about thumbnail styles or design
- Want to optimize their YouTube SEO (titles, descriptions)
- Mention "thumbnail", "YouTube thumbnail", or "video thumbnail"

## Key Capabilities

1. **Generate Thumbnails** - Create AI thumbnails from text descriptions
2. **Analyze Videos** - Get 5 thumbnail concepts from a YouTube URL
3. **Apply Styles** - Use saved styles for consistent branding
4. **Include Faces** - Put user's face in generated thumbnails
5. **SEO Content** - Generate optimized titles and descriptions

## Workflow Example

When user provides a YouTube URL:
1. Offer to analyze it for thumbnail ideas
2. Present the concepts
3. Generate the chosen thumbnail
4. Optionally generate SEO titles/description

## Best Practices

- Ask users for their API key if not configured
- Suggest specific, detailed prompts for better results
- Recommend checking credits before generating
- Offer to apply styles for brand consistency

# Coding Session Writer

A Claude Code plugin that turns your coding sessions into shareable content. Analyze what you built and generate LinkedIn posts or blog drafts — matched to your writing style.

## Install

```
/install-plugin https://github.com/erikbrodch/coding-session-writer
```

## Commands

### `/linkedin`

Generates a LinkedIn post draft from your current coding session.

- Asks for writing samples to match your tone
- Pulls key details from the session (what you built, results, insights)
- Asks 2-3 clarifying questions
- Writes a publish-ready draft optimized for LinkedIn engagement
- Saves to `linkedin_post_draft.md`

### `/blog`

Generates a blog post draft from your current coding session.

- Asks for writing samples to match your style
- Extracts the full story arc (problem, build, results)
- Asks 3-5 clarifying questions
- Writes a complete draft with headers, code snippets, and structure
- Saves to `blog_post_draft.md`

## Example Workflow

1. Finish a coding session in Claude Code
2. Run `/linkedin` or `/blog`
3. Answer a few quick questions about tone and focus
4. Get a draft saved to your project directory
5. Edit and publish

## License

MIT

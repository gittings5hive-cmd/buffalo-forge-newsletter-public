# Buffalo Forge Newsletter

Tooling and published assets for the **Buffalo Forge & Foundry** newsletter. An issue is researched, written as structured JSON, rendered to a hosted web page and an email, and saved as a Gmail draft for review. Nothing is sent automatically.

The project follows the WAT framework (Workflows, Agents, Tools): the workflow is written as a markdown SOP, an AI agent follows it, and deterministic Python scripts do the actual work. See `CLAUDE.md` for the full description.

## Layout

| Path | Purpose |
|------|---------|
| `workflows/write_newsletter.md` | Step-by-step SOP for producing one issue |
| `tools/generate_chart.py` | Makes a bar or line chart PNG for an issue |
| `tools/render_newsletter.py` | Renders an issue's `content.json` to web and email HTML |
| `tools/publish_newsletter_assets.py` | Commits and pushes an issue's photos and charts so the rendered pages can link to them |
| `tools/templates/` | Jinja2 templates for the web and email versions |
| `tools/brand.json` | Brand colors, voice and asset hosting settings |
| `newsletter-assets/` | Published photos and charts, one folder per issue |
| `branding/` | Logos and branding reference images |
| `linkedin-stills/` | Still images for LinkedIn posts |

## Setup

```
pip install -r requirements.txt
```

Create a `.env` file for credentials and settings such as `NEWSLETTER_DRAFT_TO`. It is git-ignored and must never be committed.

## Making an issue

Follow `workflows/write_newsletter.md`. In short:

1. Research the topic and write `content.json` for the issue.
2. Generate charts with `tools/generate_chart.py`.
3. Publish the issue's images and charts with `tools/publish_newsletter_assets.py`.
4. Render the web and email versions with `tools/render_newsletter.py`.
5. Host the web page and create the Gmail draft for review.

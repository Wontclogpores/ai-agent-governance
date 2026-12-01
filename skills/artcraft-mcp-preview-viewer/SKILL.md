---
name: artcraft-mcp-preview-viewer
description: Visually inspect ArtCraft MCP canvas previews and screenshots by downloading temporary /preview/ image URLs into the workspace and viewing them with view_file. Use whenever working with ArtCraft Live GUI Bridge MCP apps or whenever an ArtCraft MCP tool returns a /preview/ image URL in its text response.
---

# ArtCraft MCP Preview Viewer

Inspect ArtCraft MCP visual outputs reliably across any AI chat client with a sandbox, even when the MCP client strips binary image content blocks and only forwards text.

## When to Use

- The user asks to view, inspect, edit, or verify work in PhotoCraft, VectorCraft, FigCraft, LightCraft, FilmCraft, EffectCraft, CADCraft, SolidCraft, or MaterialCraft via ArtCraft MCP.
- An ArtCraft MCP tool (`doc_render_preview`, `artcraft_screenshot`, `ui_screenshot`, or `artcraft_view_image`) returns a text block containing a temporary `https://<gateway>/preview/<id>.<ext>` URL.
- You need visual confirmation of canvas layout, subject/object positions, colors, or edit results before or after running ArtCraft commands.

## Steps

1. Call the appropriate ArtCraft MCP visual tool:
   - Prefer `doc_render_preview` or `artcraft_view_image` to inspect the document canvas cleanly without other desktop windows blocking it.
   - Use `artcraft_screenshot` or `ui_screenshot` when you need to inspect the live application window and panels.

2. Extract the temporary preview URL from the returned text block (format: `https://<gateway>/preview/<24-hex-id>.<png|jpg|webp>`). Note that links expire after 15 minutes.

3. Download the image into the current workspace directory via bash using `curl` with the required `User-Agent` header, and keep the exact image extension (`.png`, `.jpg`, or `.webp`):

```bash
curl -sSL \
  -A "Mozilla/5.0 (compatible; Google-Agent; +https://developers.google.com/crawling/docs/crawlers-fetchers/google-agent)" \
  "<PREVIEW_URL>" \
  -o "<WORKSPACE_DIR>/artcraft_preview.<ext>"
file "<WORKSPACE_DIR>/artcraft_preview.<ext>"
```

4. Confirm `file` reports a valid image (PNG, JPEG, or WebP) rather than HTML or JSON.

5. Call `view_file` with the absolute path `<WORKSPACE_DIR>/artcraft_preview.<ext>` (without `StartLine` or `EndLine`) to visually inspect the image before planning or verifying edits.

## Gotchas

- Never use a text browser tool to open `/preview/...` URLs; it cannot render raw binary image files for visual inspection.
- Never omit the `.png`, `.jpg`, or `.webp` extension (or save as `.bin`), because `view_file` relies on the file extension to decode binary images.
- Always include the exact `User-Agent` header when calling `curl` from the sandbox so the request succeeds cleanly.
- If `artcraft_screenshot` shows another window covering the app, switch to `doc_render_preview` or ask the user to bring the window to the front.
- Do not claim you cannot see the image until you have downloaded the `/preview/...` URL with the proper extension and attempted `view_file` on the verified image file.

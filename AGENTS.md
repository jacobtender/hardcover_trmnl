# Hardcover TRMNL development

For TRMNL markup, layouts, and settings, use the [TRMNL skill](.agents/skills/trmnl/SKILL.md) and its bundled references. This repository targets framework 3.0.3. The skill is vendored from [usetrmnl/trmnl-agent-skills](https://github.com/usetrmnl/trmnl-agent-skills/tree/d5c09eb0ecdb1e63016d39f085a27d43396db3fa/skills/trmnl) under the included MIT license. Keep project-specific guidance here.

## Polling and data

- Follow the [README](README.md) for local setup. Keep credentials in the ignored `.trmnlp.yml`. Never print tokens or commit live account data. The `hardcoverAPIKey` field holds the raw token. The polling header supplies the Bearer prefix.
- Edit `queries/query.graphql` for the dashboard query. Run `bin/update_query` from the root and review `git diff -- queries/query.graphql src/settings.yml`. The other files in `queries/` are outside the generation path.
- Preserve the fallback from `IDX_0.data` to `data` and the corresponding error handling. Hardcover returns the user in `me[0]`. Check aliases such as `image: cached_image` against their Liquid consumers when changing fields.
- Keep custom field names and options consistent across `src/settings.yml`, the layouts, `.trmnlp.yml.example`, and the README.

## Rendering and verification

- Reuse components in `src/shared.liquid`. Its `image` snippet rounds both dimensions for the Hardcover resize CDN. Keep width and height integers after aspect ratio calculations and check square avatars and rectangular covers.
- Run `bin/dev` and inspect full (800×480), half horizontal (800×240), half vertical (400×480), and quadrant (400×240) at http://localhost:4567. Check long titles, missing covers, empty lists, and API errors where possible. Report any states you could not verify.
- Local preview needs no live TRMNL writes. Only publish when requested and confirm the target plugin ID first.

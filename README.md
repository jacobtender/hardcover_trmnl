# Hardcover for TRMNL

Display your [Hardcover](https://hardcover.app) profile, reading stats, goals, and book covers on a TRMNL. Choose recently read books, current reads, or a shuffle of your want-to-read list.

## Preview locally

Start Docker or install [TRMNLP](https://github.com/usetrmnl/trmnlp) with `gem install trmnl_preview` on Ruby 4.0+. The included `bin/dev` uses `trmnlp` when available and falls back to Docker.

1. Clone the project and create your local configuration.

   ```sh
   git clone https://github.com/jacobtender/hardcover_trmnl.git
   cd hardcover_trmnl
   cp -n .trmnlp.yml.example .trmnlp.yml
   ```

2. Create a **read-only** key in [Hardcover API settings](https://hardcover.app/account/api). In `.trmnlp.yml`, paste the key between the quotes on the existing `hardcoverAPIKey` line under `custom_fields`. This file is ignored by Git. Keep the example file free of credentials.

3. Run `bin/dev` and open [localhost:4567](http://localhost:4567). The preview watches `src/` and `.trmnlp.yml` for changes. Stop it with Ctrl+C.

**Getting HTTP 400 with `invalid_request`?** Older local configs used `bearerToken`. Rename it to `hardcoverAPIKey` and check that the value is present. The polling header adds `Bearer` automatically.

## Try different layouts

In landscape mode, TRMNL X shows up to ten books in full screen (two rows of five), nine in half vertical (three rows of three), seven in half horizontal (one row), and six in quadrant (two rows of three). Shorter lists use fewer rows and distribute books evenly.

Some [MCP previews omit device information](https://github.com/usetrmnl/trmnl-mcp/issues/1). When the model or width is missing, the plugin uses TRMNL's screen classes to choose the shelf layout. To check this fallback, preview the same shelf with at least ten books on landscape X and portrait X. Full screen should show ten covers in landscape and five in portrait.

Change these values under `custom_fields` in `.trmnlp.yml`. For example, set `halfHorizontalContent` to `featured_area` to see your selected books or goals in the horizontal view.

| Setting | Where it appears | Values |
| --- | --- | --- |
| `showFollowCounts` | Full, half vertical, and half horizontal profile views | `true` (default) shows Following and Followers. `false` hides both and expands the bio from four to seven lines. |
| `featuredArea` | Full and optionally half horizontal | `goals`, `recently_read`, `currently_reading`, `shuffle_want_to_read` |
| `halfHorizontalContent` | Half horizontal | `profile_information`, `featured_area` |
| `quadrantContent` | Quadrant and lower half of half vertical | `stats`, `currently_reading`, `recently_read`, `shuffle_want_to_read` |

## Development

- Edit the four layouts in `src/` and reusable Liquid components in [shared.liquid](src/shared.liquid). Check all four previews after changing shared components.
- To change the data, edit [queries/query.graphql](queries/query.graphql) and run `bin/update_query` from the project root with Python 3. Review and commit both the query and the generated `polling_body` in [src/settings.yml](src/settings.yml).
- For Codex, this repo includes [project guidance](AGENTS.md) and the [official TRMNL skill](.agents/skills/trmnl/SKILL.md) with offline Liquid and framework v3 references. No separate skill install or MCP connection is needed for local development.

For device deployment, see the [TRMNLP workflow](https://github.com/usetrmnl/trmnlp#readme). Check the plugin ID in `src/settings.yml` before using `trmnlp push`. Local preview settings stay on your machine, so enter your Hardcover key separately in the target plugin.

### Optional TRMNL MCP setup

Local preview works without MCP. To inspect live markup, polling logs, or screenshots, connect an MCP client that supports remote HTTP servers to a single Hardcover plugin.

1. Open the plugin’s settings in the TRMNL dashboard and select **Generate MCP Key**. This key is separate from your Hardcover token and TRMNL account API key.
2. Add a remote HTTP server in your client. Use `https://trmnl.com/mcp?api_key=YOUR_PLUGIN_MCP_KEY` as the server URL, replacing the placeholder with the generated key. Keep the full URL private and out of Git.
3. Verify the connection by listing the available markup sizes. You should see the four layouts and shared markup.

The connection can also change live markup and settings. Confirm the target plugin ID before publishing. See [TRMNL’s MCP setup guide](https://help.trmnl.com/en/articles/17432548-mcp-server) for client-specific instructions.

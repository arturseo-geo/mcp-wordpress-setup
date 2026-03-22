# WordPress MCP Server Setup for Claude Code

Configure the [mcp-wordpress](https://www.npmjs.com/package/mcp-wordpress) MCP server with [Claude Code](https://docs.anthropic.com/en/docs/claude-code), giving Claude full access to manage your WordPress site through the REST API — posts, pages, media, SEO, caching, and more.

This guide documents the correct configuration, including a **critical workaround** for a bug in `mcp-wordpress` v3.1.13 where the published bin entry point fails to start.

## Prerequisites

- **Node.js >= 20.8.1** — The MCP server requires a modern Node runtime. Verify with `node --version`.
- **Claude Code CLI** — Installed and authenticated ([docs](https://docs.anthropic.com/en/docs/claude-code)).
- **WordPress site** with the REST API enabled (enabled by default on WordPress 4.7+).
- **Application Password** for a WordPress user with appropriate permissions.

## Setup

### 1. Install mcp-wordpress

```bash
npm install -g mcp-wordpress
```

### 2. Create a WordPress Application Password

1. Log in to your WordPress admin panel.
2. Go to **Users > Profile** (or the profile of the user you want Claude to act as).
3. Scroll to **Application Passwords**.
4. Enter a name (e.g., `claude-code`) and click **Add New Application Password**.
5. Copy the generated password immediately — it is shown only once.

### 3. Configure Claude Code

Add the following to your `~/.mcp.json` file (create it if it does not exist):

```json
{
  "mcpServers": {
    "wordpress": {
      "command": "/path/to/node20+/bin/node",
      "args": ["/path/to/node_modules/mcp-wordpress/dist/index.js"],
      "env": {
        "WORDPRESS_SITE_URL": "https://your-site.com",
        "WORDPRESS_USERNAME": "your-username",
        "WORDPRESS_APP_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

Replace the placeholders:

| Placeholder | Value |
|---|---|
| `/path/to/node20+/bin/node` | Absolute path to your Node.js 20.8.1+ binary (run `which node` to find it) |
| `/path/to/node_modules/mcp-wordpress/dist/index.js` | Absolute path to the installed package's `dist/index.js` (see step 4) |
| `https://your-site.com` | Your WordPress site URL |
| `your-username` | WordPress username |
| `xxxx xxxx xxxx xxxx xxxx xxxx` | The Application Password from step 2 |

To find the correct paths:

```bash
# Node binary (must be >= 20.8.1)
which node

# mcp-wordpress dist/index.js (global install)
echo "$(npm root -g)/mcp-wordpress/dist/index.js"
```

### 4. Critical: The bin Entry Point Bug

> **Bug in mcp-wordpress v3.1.13**: The published binary (`bin/mcp-wordpress.js`) contains an `isMainModule` check that fails when Node invokes the file through the bin symlink. As a result, calling `mcp-wordpress` directly (or pointing the MCP command to the bin script) will silently do nothing — `main()` never executes.

**The fix**: Point your MCP config directly to `dist/index.js` instead of relying on the `mcp-wordpress` binary. This is already reflected in the config above. Do **not** use:

```json
// BROKEN - do not use
{
  "command": "mcp-wordpress"
}
```

```json
// ALSO BROKEN - do not use
{
  "command": "npx",
  "args": ["mcp-wordpress"]
}
```

The only reliable method is to invoke Node explicitly with the `dist/index.js` path as shown in step 3.

### 5. Restart Claude Code

After saving `~/.mcp.json`, restart Claude Code for the changes to take effect:

```bash
claude
```

You should see the WordPress MCP tools become available. You can verify by asking Claude to list your recent posts.

## Available Tools

Once connected, Claude Code gains access to these WordPress management capabilities:

| Category | Capabilities |
|---|---|
| **Posts** | Create, read, update, delete posts; list posts with filters; get revisions |
| **Pages** | Create, read, update, delete pages; list pages; get revisions |
| **Media** | Upload, read, update, delete media files; list media library |
| **Categories** | Create, read, update, delete categories; list categories |
| **Tags** | Create, read, update, delete tags; list tags |
| **Comments** | Create, read, update, delete comments; approve/spam comments |
| **Users** | Create, read, update, delete users; manage application passwords |
| **SEO** | Analyze content, generate metadata, keyword research, schema markup, site audit, SERP tracking, internal link suggestions, bulk metadata updates |
| **Caching** | Clear cache, warm cache, view cache stats and info |
| **Performance** | Performance stats, benchmarks, optimization, alerts, history, export |
| **Site** | Search site content, get/update site settings, check WordPress version |

## Troubleshooting

### Node.js version too old

```
Error: mcp-wordpress requires Node.js >= 20.8.1
```

Upgrade Node.js. If you use nvm:

```bash
nvm install 20
nvm use 20
```

Then update the `command` path in `~/.mcp.json` to point to the new Node binary.

### MCP server starts but does nothing (bin entry point bug)

If Claude Code shows the WordPress MCP as connected but no tools appear, or the server exits silently, you are likely hitting the `isMainModule` bug. Ensure your config uses the `dist/index.js` path as described in [step 4](#4-critical-the-bin-entry-point-bug).

### Authentication failures

- Verify your site URL includes the protocol (`https://`).
- Confirm the username matches exactly (case-sensitive).
- Application Passwords contain spaces — include them as-is.
- Ensure the WordPress REST API is not blocked by a security plugin.
- Test manually: `curl -u "username:app-password" https://your-site.com/wp-json/wp/v2/posts?per_page=1`

### Permission errors

The WordPress user must have sufficient capabilities for the operations you want Claude to perform. An **Administrator** role covers all operations. For restricted access, use an **Editor** role (posts, pages, media, comments) or create a custom role.

## Example Config

See [mcp.json.example](mcp.json.example) for a ready-to-edit configuration template.

## Related Repos

- [claude-code-skills](https://github.com/arturseo-geo/claude-code-skills) — 12 production-tested Claude Code skills (includes a WordPress skill for content management)
- [ebook-publishing-skill](https://github.com/arturseo-geo/ebook-publishing-skill) — Standalone ebook publishing skill for Claude Code

## Acknowledgments

This setup guide documents the configuration and workaround for:
- [`mcp-wordpress`](https://www.npmjs.com/package/mcp-wordpress) by its maintainers — the MCP server package that provides WordPress REST API integration
- [Model Context Protocol](https://modelcontextprotocol.io/) by Anthropic — the open protocol enabling tool use in AI assistants
- [WordPress REST API](https://developer.wordpress.org/rest-api/) — the API that powers the integration

The `isMainModule` bug workaround was discovered and documented during production setup on 2026-03-22.

## Author

Built and maintained by **[Artur Ferreira](https://github.com/arturseo-geo)** @ **[The GEO Lab](https://thegeolab.net)**

[thegeolab.net](https://thegeolab.net) · [@TheGEO_Lab](https://x.com/TheGEO_Lab) · [LinkedIn](https://linkedin.com/in/arturgeo) · [Reddit](https://www.reddit.com/user/Alternative_Teach_74/)

## License

MIT — see [LICENSE](LICENSE).

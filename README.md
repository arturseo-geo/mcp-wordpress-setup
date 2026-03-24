# WordPress MCP Server Setup for Claude Code

> Built by **[Artur Ferreira](https://github.com/arturseo-geo)** @ **The GEO Lab** · [𝕏 @TheGEO\_Lab](https://x.com/TheGEO_Lab) · [LinkedIn](https://linkedin.com/in/arturgeo) · [Reddit](https://www.reddit.com/user/Alternative_Teach_74/)

![Licence](https://img.shields.io/badge/licence-MIT-green)
![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-blueviolet)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/arturseo-geo/mcp-wordpress-setup/blob/main/CONTRIBUTING.md)

Step-by-step guide to configure the [mcp-wordpress](https://www.npmjs.com/package/mcp-wordpress) MCP server with [Claude Code](https://docs.anthropic.com/en/docs/claude-code), giving Claude full access to manage your WordPress site through the REST API — posts, pages, media, SEO, caching, and more.

Includes a **critical workaround** for a bug in `mcp-wordpress` v3.1.13 where the published bin entry point fails to start.

## Who This Is For

- **Claude Code users** who want to manage WordPress from their CLI
- **WordPress developers** setting up MCP for the first time
- **Anyone who tried mcp-wordpress** and got a silent failure (the bin bug)

## What This Covers

- ✅ **Prerequisites** — Node.js version requirements, Claude Code installation
- ✅ **Application Password creation** — step-by-step WordPress admin walkthrough
- ✅ **`.mcp.json` configuration** — verified working config with correct paths
- ✅ **Critical bin bug workaround** — why `mcp-wordpress` binary fails silently in v3.1.13 and how to point to `dist/index.js` instead
- ✅ **Path discovery** — commands to find your Node.js binary and mcp-wordpress install location
- ✅ **Verification** — how to confirm the MCP server is running
- ✅ **Production-tested** — patterns used in production at **[thegeolab.net](https://thegeolab.net)**

## Quick Start

```bash
# 1. Install mcp-wordpress
npm install -g mcp-wordpress

# 2. Create Application Password in WordPress admin
#    Users > Profile > Application Passwords

# 3. Add to ~/.mcp.json (IMPORTANT: use dist/index.js, not the bin script)
```

```json
{
  "mcpServers": {
    "wordpress": {
      "command": "/path/to/node",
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

```bash
# 4. Find your paths
which node                                          # Node binary
echo "$(npm root -g)/mcp-wordpress/dist/index.js"  # mcp-wordpress entry point
```

## The Bin Bug (v3.1.13)

The published binary (`bin/mcp-wordpress.js`) contains an `isMainModule` check that fails when Node invokes the file through the bin symlink. As a result, calling `mcp-wordpress` directly will silently do nothing — `main()` never executes.

**Fix:** Point your MCP config to `dist/index.js` instead of the binary. This is reflected in the config above.

## Related Repos

- [wordpress-skill](https://github.com/arturseo-geo/wordpress-skill) — Comprehensive WordPress skill for Claude Code
- [claude-code-skills](https://github.com/arturseo-geo/claude-code-skills) — Full collection of 12 skills

---

Built and maintained by **[Artur Ferreira](https://github.com/arturseo-geo)** · **[thegeolab.net](https://thegeolab.net)** · [MIT License](LICENSE)

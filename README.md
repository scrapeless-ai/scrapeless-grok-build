<p align="center">
  <a href="https://app.scrapeless.com/passport/register?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cursor&amp;utm_content=repository-readme"><img src="assets/banner.png" alt="Grok Build and Scrapeless" width="100%" /></a>
</p>

# Use Scrapeless in Grok Build

> **Cursor is now Grok Build.**

Read a live page in Grok Build Agent and inspect its source. The repository includes a project MCP configuration and a Python script for checking the same server from a terminal.

**[$5 free credits · No credit card required → Sign up](https://app.scrapeless.com/passport/register?utm_source=github&utm_medium=referral&utm_campaign=scrapeless-cursor&utm_content=repository-readme)**

<p align="center">
  <a href="https://app.scrapeless.com/passport/register?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cursor&amp;utm_content=repository-readme"><img src="assets/start-free.png" alt="Get started with Scrapeless" width="161" height="28" /></a>
  <a href="https://www.scrapeless.com/en/blog?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cursor&amp;utm_content=repository-readme"><img src="assets/blog.png" alt="Read the Scrapeless blog" width="168" height="28" /></a>
  <a href="https://x.com/Scrapelessteam?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cursor&amp;utm_content=repository-readme"><img src="assets/x.png" alt="Scrapeless on X" width="140" height="28" /></a>
  <a href="https://www.linkedin.com/company/scrapeless/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=scrapeless-cursor&amp;utm_content=repository-readme"><img src="assets/linkedin.png" alt="Scrapeless on LinkedIn" width="190" height="28" /></a>
</p>

[Desktop](#desktop) · [Success criteria](#success-criteria) · [Terminal](#terminal) · [Troubleshooting](#troubleshooting)

| Run from | Setup | First result |
| --- | --- | --- |
| Grok Build desktop | Open this repository and enable the project MCP server | Source text and a link in Agent chat |
| Terminal | Load the same API key and run the Python verifier | Tool list and a validated page excerpt |

## Desktop

Install [Grok Build desktop](https://grok.com/product/build) and [the latest Node.js LTS release](https://nodejs.org/en/download) with npm. Open a terminal in the project and run `npx --version` to check that npx is available. Get an API key from the [Scrapeless dashboard](https://app.scrapeless.com/).

Clone this repository or extract its ZIP, then open the folder containing `verify_mcp.py` in Grok Build to use the included [project configuration](.cursor/mcp.json). To configure a different project, open that project and send this setup prompt:

> Add a local stdio MCP server named scrapeless to .cursor/mcp.json. Start it with npx -y scrapeless-mcp-server@latest and set envFile to ${workspaceFolder}/.env. Preserve existing servers, add .env to .gitignore, and leave SCRAPELESS_API_KEY empty in .env.example. I will enter my key only in the project-root .env file.

1. If the Agent asks to create a protected configuration file, check that the path is this project’s `.cursor/mcp.json` and select **Run**. Copy `.env.example` to `.env` and enter your key after `SCRAPELESS_API_KEY=` in that copy. Leave the template value empty. If you already have a `.env`, add or update just the key.
2. Open **Customize → MCPs → scrapeless**. Under **Source**, enable the switch for this project. Wait for **Connected**, check that `scrape_markdown` is enabled under **Tools**, then click **Done**.
3. Open an Agent chat in the same project and send this prompt:

> Use the Scrapeless scrape_markdown tool on https://example.com. From its returned Markdown, quote the usage notice verbatim and give the destination of the Learn more link.

If the request times out, reload the project MCP server, wait for **Connected**, then try once more. Expand the tool response and check the returned text and link.

### Success criteria

| Check | What to look for |
| --- | --- |
| Connection | Under **Source**, the project server shows **Connected**. Under **Tools**, `scrape_markdown` is enabled. |
| Tool execution | Expand the `scrapeless/scrape_markdown` call. The request contains `{"url":"https://example.com"}`. |
| Page content | The returned notice begins “This domain is for use in documentation examples without needing permission.” The **Learn more** link points to [IANA’s example domains page](https://iana.org/help/example-domains). |

The Agent quoted the second sentence as well: “This is not a service; avoid relying on it for testing and monitoring purposes.”

## Terminal

With the latest version of Python installed, run these commands from the repository root in sh, bash, or zsh:

```sh
( set -a; . ./.env; python3 verify_mcp.py )
( set -a; . ./.env; python3 verify_mcp.py --call )
```

The first command refreshes `results/tools.json`. A successful `--call` prints a Markdown excerpt and a `Verified` line with the IANA link. If the tool returns an error, you can check the same page with a one-page Crawl job using your Scrapeless key:

```sh
( set -a; . ./.env; python3 verify_mcp.py --crawl )
```

Look for `Crawl verified: https://example.com`, the usage notice and the IANA link. This checks the Crawl route independently of desktop Agent quota and uses Crawl credits.

## Available tools

| Product | Example tools | Result to inspect |
| --- | --- | --- |
| Scraping API | `google_search` | Result titles and URLs |
| Web Unlocker | `scrape_markdown`, `scrape_html` | Source text or HTML for the requested URL |
| Crawl | `crawl_start`, `crawl_result` | Job ID, status, and page content |
| AI Scraper | `ai_scraper` | The selected engine’s answer and any sources it returns |

## Troubleshooting

- **No tool in chat.** Check the project switch under **Customize → MCPs → scrapeless** and open a chat in the same workspace.
- **Authentication error.** Check `SCRAPELESS_API_KEY` in the project-root `.env`, then select **Reload** in the server details.
- **Network timeout.** Inspect the tool response and retry the same URL. Verify the returned notice and link before using the result.

## Resources

[Integration guide](https://docs.scrapeless.com/en/integrations/cursor/) · [Client configuration](https://docs.scrapeless.com/en/docs/developer-tools/scrapeless-mcp/cursor/) · [Tool catalog](https://docs.scrapeless.com/en/docs/developer-tools/scrapeless-mcp/tools-by-product/)

Related projects: [Codex](https://github.com/scrapeless-ai/codex-scrapeless) · [Claude](https://github.com/scrapeless-ai/claude-scrapeless) · [LangChain](https://github.com/scrapeless-ai/langchain-scrapeless)

## License

[MIT](LICENSE)

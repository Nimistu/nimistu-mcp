# nimistu MCP: public data on Estonian companies for AI assistants

Connect Claude, Cursor, ChatGPT or another application that supports MCP to public data on
Estonian companies. Ask about a company, a person, a trademark or an activity in plain
language. Free, no API key, read-only.

The server belongs to [nimistu.ee](https://nimistu.ee), run by the Estonian non-profit
Nimistu MTÜ. It is not the state Business Register. For an official record, use the
[e-Business Register](https://ariregister.rik.ee/eng).

- **Address (Streamable HTTP):** `https://nimistu.ee/api/mcp`
- **Languages:** Estonian and English
- **Status:** beta, the tools may still change
- **Directory listing:** [Smithery](https://smithery.ai/servers/nimistu/nimistu)

## Setup

### Claude Code

```bash
claude mcp add --transport http nimistu https://nimistu.ee/api/mcp
```

### Claude

Add a custom connector in the settings and paste the address above.
[Guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### Cursor

Add to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "nimistu": {
      "url": "https://nimistu.ee/api/mcp"
    }
  }
}
```

### Applications that only run local servers

Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) as a bridge:

```json
{
  "mcpServers": {
    "nimistu": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://nimistu.ee/api/mcp"]
    }
  }
}
```

## Try it

> Find Nimistu MTÜ, registry code 80673204. On what date was the association registered?
> Add a link where I can check the date.

More examples:

- Who is on this company's board according to the latest data? Add the date of the data.
- Compare these two companies' revenue for 2024. If a report is missing, leave that cell empty.
- Find the five largest employers and explain which period the headcount covers.
- Find trademarks containing a word, and who owns them.

If you know the registry code, include it. Open the link in the answer to check it.

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Search companies, people and trademarks |
| `fetch` | Full content of a record, by id from `search` |
| `get_company` | A company's data by registry code: status, address, activity, taxes, tax debt, board, shareholders, subsidiaries, trademarks |
| `get_person` | A person and their links to companies |
| `annual_reports` | Figures from a company's annual reports |
| `lookup_emtak` | Search EMTAK activity codes |
| `companies_by_emtak` | Companies by activity |
| `search_trademarks` | Search EU and Estonian trademarks |
| `whats_new_today` | Daily summary and new registrations |
| `rankings` | Rankings such as largest taxpayers, employers and procurement winners |

## What it does not cover

Worth knowing before you rely on a negative answer:

- **Pending proceedings and register history.** A company's data shows its current state. An
  answer will not mention an ongoing proceeding or earlier register entries.
- **Beneficial owners.** Public access to Estonia's beneficial owner register ended on
  10 July 2026, so this server does not return them.
- **Court decisions and public authorities' documents.** These have their own servers at
  [lahend.ee](https://lahend.ee/mcp) and [dokumendiregister.ee](https://dokumendiregister.ee/mcp).
- **Real-time data.** Most sources are updated nightly. `get_company` returns `dataAsOf`, so you
  can see how old an answer is.

## Where your query goes

Your chat is processed by the service you chose. When it uses this server, it sends a query to
nimistu.ee. Leave out confidential notes and personal data that the search does not need.

## Data and terms

- Data sources and when each was last updated: <https://nimistu.ee/en/sources>
- Licence and attribution: <https://nimistu.ee/en/license>
- Guide: <https://nimistu.ee/en/mcp>
- Summary for AI agents: <https://nimistu.ee/llms.txt>
- Report a mistake: <https://nimistu.ee/en/contact>

## Licence

The examples and documentation in this repository are under the [MIT License](LICENSE). The
nimistu.ee service and the underlying register data have their own terms, linked above.

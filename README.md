# dcmap.us for AI assistants

A plugin that lets Claude answer questions about US data centers with facts from [dcmap.us](https://dcmap.us/), a public map of US data center facilities and projects. Every answer comes with the date of the data and a page you can check.

## What you can ask

- "What is Project Cannoli in Michigan and where does it stand?"
- "What are the largest data centers planned in Pennsylvania?"
- "What has changed for data centers in Georgia since November 1, 2026?"
- "Which Indiana counties have an active moratorium on data centers?"
- "Compare Texas, Virginia and Arizona by projects under construction."

## Install

Claude Code:

```bash
claude plugin marketplace add anotb/dcmap-plugins
claude plugin install dcmap@dcmap
```

Or inside a session: `/plugin install dcmap --marketplace anotb/dcmap-plugins`

The server also works without the plugin. Add `https://dcmap.us/mcp` as a custom connector in Claude, or as a Streamable HTTP server in any MCP client:

```bash
claude mcp add --transport http dcmap https://dcmap.us/mcp
```

## What is in it

- A connection to the dcmap.us server at `https://dcmap.us/mcp`. It is read-only and needs no account or key.
- One skill, `research-us-data-centers`, that explains which tool fits which question and how to use power figures correctly.

There are no scripts, hooks or bundled data.

## What it sends

When the assistant uses a tool, the tool's inputs go to dcmap.us. These are things like a project name, a state, a date or a search phrase. Your conversation is not sent. To limit heavy use, dcmap.us keeps a scrambled code made from the network address of the request. It stores that code with the number of project records shown that day, not which ones, and deletes both when the day ends. Requests that come through Anthropic's servers, as they do on the web and on phones, are counted together. Search phrases are processed by Cloudflare, which hosts the site. See the [privacy page](https://dcmap.us/privacy/).

## Limits

- Lists stop at ten projects. Totals always cover everything that matched.
- It does not provide coordinates, street addresses or record exports.
- Power is published or announced scale, not metered use. Many projects publish no figure.
- It covers the United States and is updated about once a month.

## Troubleshooting

- **The tools do not appear.** Start a new session after installing. In Claude Code, `/mcp` should list `dcmap`.
- **"Too many calls".** Wait a minute and ask again.
- **"Today's limit of project records".** It resets at 00:00 UTC. Totals, policy actions and research pages still work. For a larger set of records, write to mail@anot.dev.
- **A project is missing.** Try its other name, or the company with the city or county. No record does not prove that a project does not exist. Corrections are welcome through the contact below.

## Support

https://dcmap.us/support/. Report a security problem to mail@anot.dev.

## License

The files in this repository are licensed under MIT. That license does not cover the data. Reuse of dcmap.us data follows the [citation and usage page](https://dcmap.us/cite/).

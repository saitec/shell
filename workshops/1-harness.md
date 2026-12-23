# Workshop 1: Pack the harness

**You leave with one plugin and one MCP, installed and working.**

A harness is everything an agent needs to do good work for one brand. It has four parts, built in this order because each one uses the part before.

![Setting up the warehouse and skills](../media/setup.gif)

## 1. Warehouse: what the brand knows

The brand's memory. Put these in first:

- logo, colours, letters and the site's CSS
- product photos, and a few pictures the brand loves
- how the brand talks, with real examples
- rules, with the reason for each one
- things it never wants to see

**Done when** an agent can answer "what would this brand never do?" and the room agrees.

## 2. Skills: how to do a job

One skill is one job, written down well enough to repeat. "Make a product picture." "Write an ad."

Pick three to five jobs the team already does often.

**Done when** each skill has been tried once on a real product.

## 3. Workflows: jobs in order

A workflow joins skills together, with a check in the middle. For example: make the picture, check it against the rules, send it for review.

**Done when** each workflow says where a person has to say yes.

## 4. Routines: jobs on a day

A routine is a workflow that starts by itself. "Every Monday, plan the week." "Every Friday, say what worked."

Start with one or two. A routine nobody reads should be removed.

**Done when** each routine has a day, a person who reads it, and a way to stop it.

## Install it

The plugin holds the skills. The MCP server is how an agent reaches the warehouse and the tools.

| You use | Do this |
| --- | --- |
| Claude Code | `/plugin install sloosh --marketplace Shop-OS/sloosh-plugin`, then `/mcp`, and sign in to sloosh |
| Claude app | Customize, then Connectors, then add `https://mcp.sloosh.ai/mcp` |
| Codex | `codex plugin marketplace add Shop-OS/sloosh-plugin`, then `codex plugin add sloosh@sloosh`, then `codex mcp login sloosh` |
| Cursor | Add `"sloosh": { "url": "https://mcp.sloosh.ai/mcp" }` to `mcpServers` in `~/.cursor/mcp.json` |
| Anything else | Add the MCP server `https://mcp.sloosh.ai/mcp` the way your app adds one |

The person signs in for themselves, in their own browser. Nobody shares a password or a key in the room.

**In 0.1:** the plugin and server are the general Sloosh ones. Packing a brand's own skills, workflows and routines into its own plugin is [next](../ROADMAP.md).

## Fill this in

```
Brand:
Who keeps the warehouse up to date:
Our five most important rules, and why:
Skills we start with:
Workflows, and who says yes:
Routines, the day, and who reads them:
Installed for (names):
```

Next: [Workshop 2](2-problem.md)

# Poker Equity Calculator & Preflop GTO Charts - BeyondGTO

A connector (remote MCP server) that gives ChatGPT, Claude and other AI assistants real poker numbers instead of guesses: exact hand against hand equity on any board, preflop equity, and solver GTO preflop charts for no-limit hold'em.

- **Server URL:** `https://beyondgto.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** none
- **Access:** read-only
- **Docs:** https://beyondgto.com/connector
- **MCP Registry:** `com.beyondgto/poker-charts`

## Add it

**Claude (web and desktop):** Settings, then Connectors, browse the directory and search for BeyondGTO. Or choose Add custom connector and paste `https://beyondgto.com/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http beyondgto https://beyondgto.com/mcp
```

**ChatGPT:** turn on developer mode under Settings, Apps and Connectors, create a connector, paste the URL and choose no authentication.

**Cursor, VS Code and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "beyondgto": { "url": "https://beyondgto.com/mcp" }
  }
}
```

## What you can ask

- I have the ace and king of hearts against two queens on a queen, seven, deuce flop with two hearts. What is my equity?
- What is the equity of ace-king suited against pocket queens preflop?
- What does the cutoff shove with 12 big blinds in a tournament?
- Show the button opening range at 25 big blinds, then at 100.
- How does the big blind defend against a button open in 6-max cash?
- How much tighter is a 15 big blind shove from under the gun at a final table than in chip EV?

## Tools

| Tool | What it returns |
|---|---|
| `calculate_equity` | Exact equity of one hand against another on a flop, turn or river, by dealing every remaining card |
| `get_preflop_equity` | Preflop all-in equity of a starting hand against another hand, or against 1 to 5 random hands |
| `get_push_fold_chart` | Push/fold (shove or fold) chart for a short stack in an 8-handed tournament: chip EV from 5 to 20 big blinds, ICM at a final table and near the bubble from 10 to 20 |
| `get_opening_range` | Opening range (raise first in) by seat: tournaments from 10 to 100 big blinds, 6-max cash at 100, 3-handed Spin and Go from 2 to 25 |
| `get_defense_range` | Call, 3-bet or fold range against an open in 6-max cash at 100 big blinds |
| `get_hand_strategy` | How one of the 169 starting hands plays first-in across seats and stack depths |
| `list_preflop_charts` | The charts, stack depths and seats that exist |

Every tool only reads data. Each result names the page on beyondgto.com where its numbers are published.

## Example

Request:

```json
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": { "name": "calculate_equity", "arguments": { "hero": "AhKh", "villain": "QsQd", "board": "Qh 7h 2c" } }
}
```

Result text:

```
Equity on the flop Qh 7h 2c: AhKh has 25.6%, QsQd has 74.4%.
AhKh wins 25.6%, QsQd wins 74.4%, they tie 0.0%.
Exact: every one of the 990 possible turn and river combinations was dealt.
```

Try it from a terminal:

```bash
curl -s https://beyondgto.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_push_fold_chart","arguments":{"stack_bb":12,"position":"CO"}}}'
```

## Scope

- Equity is hand against hand. For ranges and more players, use the [equity calculator](https://beyondgto.com/tools/equity-calculator) on the site.
- The charts are preflop study data from our solver database. The connector does not solve spots on request.
- It is a study reference, not a tool for use during a live hand.

## Privacy

No account, and nothing about you or your conversation is received beyond the lookup itself, such as a stack size and a seat. Calls are counted by tool, country and a daily anonymous hash. No IP address is stored. [Privacy policy](https://beyondgto.com/privacy) · [Terms](https://beyondgto.com/terms)

## Support

support@beyondgto.com · [Discord](https://discord.gg/vD69pP6eUY)

This repository holds the connector's documentation and registry manifest (`server.json`). The server itself runs at beyondgto.com.

Take your game further with GTO and beyond.

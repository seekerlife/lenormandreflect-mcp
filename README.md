# Lenormand Reflect MCP Server

Official remote Model Context Protocol (MCP) server for [Lenormand Reflect](https://lenormandreflect.com/en) — a dedicated **36-card Petit Lenormand (Baralho Cigano)** reading and reflection site (not a 78-card general tarot app).

- **Website (English)**: https://lenormandreflect.com/en
- **Website (Deutsch)**: https://lenormandreflect.com
- **Website (Português - Brasil)**: https://lenormandreflect.com/pt
- **Remote MCP Endpoint (Streamable HTTP)**: `https://lenormandreflect.com/mcp`
- **MCP Registry ID**: `com.lenormandreflect/lenormand-mcp`
- **Auth**: None required (free, read-only public Lenormand tools)

> **Disclaimer**: Lenormand Reflect is for reflection and entertainment. Readings do not establish facts, another person's feelings, or future events, and do not replace professional advice.

---

## Why Lenormand Reflect

Most online card-reading sites treat every draw as an isolated one-off result. Lenormand Reflect is built around **matter-based multi-day reading threads**:

- **Track one matter across multiple days**: Keep all readings about the same question or situation together, log **what actually happened** in real life, and draw again or follow up with earlier context.
- **Dedicated 36-card Lenormand system**: Clear card meanings and **ordered two-card combinations** (where Card A sets the subject and Card B modifies it — so A → B reads differently from B → A).
- **Online illustrated deck or your own physical cards**: Draw from the 36 original illustrated cards or enter cards pulled from your physical deck.
- **Native multilingual support**: Built natively for German (*Lenormand*), Brazilian Portuguese (*Baralho Cigano*), English, and more.

---

## Available Tools

All tools are read-only and powered directly by Lenormand Reflect's structured 36-card and ordered-combination library.

| Tool | Description |
| --- | --- |
| `list_lenormand_cards` | List all 36 Petit Lenormand cards with numbers, localized names (`en`, `de`, `pt`), traditional tone, and keywords. |
| `get_lenormand_card` | Look up the full meaning, modifier role, keywords, and reflection prompt for any card by number (1–36) or name. |
| `lookup_lenormand_combination` | Look up an **ordered two-card Lenormand combination** (Card A → Card B) with optional reverse-order comparison (Card B → Card A). |
| `draw_lenormand_spread` | Draw a spread (`daily`, `yes_no`, `three_card`, `five_card_cross`, `nine_card`, `love`) or enter cards from your own physical deck, returning positional roles and adjacent ordered combinations. |
| `structure_matter_reflection` | Organize a **multi-day matter reflection thread**: combine earlier cards, what actually happened in real life, and new cards into a structured comparison and follow-up log. |

---

## Quick Setup

### Cursor / Windsurf / Generic MCP JSON Config

```json
{
  "mcpServers": {
    "lenormand-reflect": {
      "type": "http",
      "url": "https://lenormandreflect.com/mcp"
    }
  }
}
```

### VS Code (`mcp.json`)

```json
{
  "servers": {
    "lenormand-reflect": {
      "type": "http",
      "url": "https://lenormandreflect.com/mcp"
    }
  }
}
```

### Quick Test via `curl`

```bash
curl -X POST https://lenormandreflect.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Links

- English: https://lenormandreflect.com/en
- Deutsch: https://lenormandreflect.com
- Português (Brasil): https://lenormandreflect.com/pt
- Card Meanings: https://lenormandreflect.com/en/cards
- Card Combinations: https://lenormandreflect.com/en/tools/combinations
- Contact: support@lenormandreflect.com

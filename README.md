# iQuota Hotels — MCP server

Remote MCP server for booking independent hotels, apartments and villas
that are contracted directly with their owners. No commission for the
property; the traveller pays at the property.

- Server name in the MCP Registry: `io.iquota/hotels`
- Endpoint (Streamable HTTP, no sign-in): `https://iquota.io/mcp`
- Endpoint with OAuth 2.1: `https://iquota.io/connect/mcp`
- More information: https://iquota.io/ai

This repository only documents the hosted server; the server itself is
operated by iQuota and its source code is not published here.

## Tools

| Tool | What it does |
|---|---|
| `search_hotels` | Search by destination, dates and guests; live availability and prices |
| `get_hotel` | Property details, the property's own photos, policies |
| `check_rate` | Re-quote a rate before booking (final price, cancellation, payment terms) |
| `book_hotel` | Book after the traveller has explicitly confirmed |
| `get_booking` | Look up a booking |
| `cancel_booking` | Cancel a booking under the property's cancellation policy |

## Claude plugin

This repository is also a Claude plugin (`iquota-hotels`): it bundles the
hosted MCP server above (`.mcp.json`) and the `iquota-hotels` skill, which
tells Claude how to search, re-check the price and book only after the
traveller confirms. It runs no code on your machine and needs no account or
API key. The only service it talks to is `https://iquota.io/mcp`.

For testing, search the destination `demo`: bookings there are test bookings.

## Configuration

Add it as a remote MCP server in your client, for example in VS Code
(`.vscode/mcp.json`):

```json
{
  "servers": {
    "iquota-hotels": { "type": "http", "url": "https://iquota.io/mcp" }
  }
}
```

In Claude or ChatGPT, add a custom connector with the URL `https://iquota.io/mcp`.

## Usage

Ask your assistant, for example: "Find a house for 4 in Atlanterra
from 10 to 14 June 2027". Typical flow: `search_hotels` → `get_hotel`
→ `check_rate` → `book_hotel`. Before booking, the assistant must show
the property, dates, total price, cancellation policy and payment terms
and get the traveller's confirmation. Never ask the traveller for card
details: payment is collected by the property.

## Testing

Search with destination `demo` to get a demonstration property. The whole
flow, including `book_hotel` and `cancel_booking`, runs there as test
bookings: no real stay and no emails are sent. Please do not make test
bookings on real properties.

## Agent skill

`skills/iquota-hotels/SKILL.md` is an Agent Skill that teaches an
assistant how to search and book with this server.

## Contact

hello@iquota.io · https://iquota.io

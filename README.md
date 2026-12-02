# iQuota Hotels — MCP server

**Book independent hotels direct, at official rates. Pay at the property.**

Search live availability and official prices of independent hotels, apartments and villas, check the final price and cancellation policy, and book direct with the property. No account, no card details: the guest pays at the hotel.

## Try it

Ask your AI assistant, once iQuota Hotels is connected:

- *"Find a place to stay in Zahara de los Atunes for 4 nights in June for 2 adults and a child."*
- *"Where can I stay near Tarifa for the total solar eclipse of 2 August 2027?"*
- *"Show me the cancellation policy and final price before I book."*
- Reviewers and developers: *"Search the destination demo for next weekend and make a test booking."*

## See it in action

A real search in Claude (Zahara de los Atunes, June 2027). Nothing was booked.

| Live rates and the property's own photos | Minimum stay? It offers the right dates | Final price re-checked, pay at the property |
|---|---|---|
| ![Search results in Claude](assets/demo/01-search.jpg) | ![Minimum stay offer](assets/demo/02-minimum-stay.jpg) | ![Final price and cancellation policy](assets/demo/03-final-price.jpg) |

30-second walkthrough: [assets/demo/iquota-demo-en.mp4](assets/demo/iquota-demo-en.mp4)

## Connect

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
| `book_hotel` | Book after the traveller has explicitly confirmed; returns the traveller's secure link to view or cancel |
| `get_booking` | Returns the link to the iQuota page where the traveller views their booking (no booking details) |
| `cancel_booking` | Returns the link to the iQuota page where the traveller cancels it themselves (fee shown first) |

## Claude plugin

This repository is also a Claude plugin (`iquota-hotels`): it bundles the
hosted MCP server above (`.mcp.json`) and the `iquota-hotels` skill, which
tells Claude how to search, re-check the price and book only after the
traveller confirms. It runs no code on your machine and needs no account or
API key. The only service it talks to is `https://iquota.io/mcp`.

For testing, search the destination `demo`: bookings there are test bookings.

## Agent plugin (GitHub Copilot, VS Code, Kiro)

The repository root is also an [Agent Plugins 1.0.0](https://agent-plugins.org) plugin: `plugin.json` and `mcp.json`
(the hosted server at `https://iquota.io/mcp`, Streamable HTTP) plus the `iquota-hotels` skill in `skills/`.
In Kiro: Powers panel → Add Custom Power → Import power from GitHub, with this repository's URL.

## Gemini CLI extension

`gemini-extension.json` connects Gemini CLI to the hosted server (`httpUrl`), with `GEMINI.md` as context:

```
gemini extensions install https://github.com/iquota/iquota-mcp
```

A 400×400 logo is in `assets/logo-400.png`.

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

Search with destination `demo` to get a demonstration property.
`book_hotel` makes test bookings there: no real stay and no emails are
sent. Open the returned `manage_url` to view or cancel the test booking.
Please do not make test bookings on real properties.

## Viewing and cancelling bookings

The public server needs no sign-in, so its tools never take a traveller's
email to look a booking up and never return booking details. `book_hotel`
returns `manage_url`, the traveller's own secure link; `get_booking` and
`cancel_booking` return the link to https://iquota.io/reserva, where the
traveller identifies themselves and views or cancels the booking.

## Agent skill

`skills/iquota-hotels/SKILL.md` is an Agent Skill that teaches an
assistant how to search and book with this server.

## Contact

hello@iquota.io · https://iquota.io

## Privacy and support

- Privacy policy: https://iquota.io/privacy
- Terms: https://iquota.io/terms
- Support: https://iquota.io/support or hello@iquota.io

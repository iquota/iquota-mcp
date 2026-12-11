# iQuota Hotels

Claude plugin for finding and booking independent hotels, apartments and
villas that contract directly with their owners. No commission for the
property; the traveller pays at the property.

The plugin bundles the hosted iQuota MCP server and the `iquota-hotels`
skill. It runs no code on your machine and needs no account or API key.
The website, documentation, support and privacy policy are listed in the
plugin's metadata.

## Tools

| Tool | What it does |
|---|---|
| `search_hotels` | Search by destination, dates and guests; live availability and prices |
| `get_hotel` | Property details, the property's own photos, policies |
| `check_rate` | Re-quote a rate before booking (final price, cancellation, payment terms) |
| `book_hotel` | Book after the traveller has explicitly confirmed; returns the traveller's secure link to view or cancel |
| `get_booking` | Returns the link to the page where the traveller views their booking (no booking details) |
| `cancel_booking` | Returns the link to the page where the traveller cancels it themselves (fee shown first) |

## Usage

Ask Claude, for example: "Find a house for 4 in Atlanterra from 10 to 14
June 2027". Typical flow: `search_hotels`, then `get_hotel`, then
`check_rate`, then `book_hotel`. Before booking, Claude shows the property,
dates, total price, cancellation policy and payment terms and waits for the
traveller's confirmation. The traveller is never asked for card details:
payment is collected by the property.

## Testing

Search the destination `demo` to get a demonstration property. Bookings
there are test bookings: no real stay and no emails. Please do not make
test bookings on real properties.

## Viewing and cancelling bookings

The tools never take a traveller's email to look a booking up and never
return booking details. `book_hotel` returns `manage_url`, the traveller's
own secure link; `get_booking` and `cancel_booking` return the link to the
iQuota page where the traveller identifies themselves and views or cancels
the booking.

## License

MIT. See `LICENSE`.

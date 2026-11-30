---
name: iquota-hotels
description: Search live availability and book independent hotels, apartments and villas directly with the property through the iQuota MCP server (https://iquota.io/mcp). Use when a traveller asks to find or book a place to stay and wants official direct rates with payment at the property.
---

# iQuota Hotels

iQuota publishes independent hotels, apartments and villas that contract directly with their owners. Prices and availability are live. The traveller pays the property; iQuota never takes card details.

## Connect

Remote MCP server (Streamable HTTP), no account or API key needed:

    https://iquota.io/mcp

Docs: https://iquota.io/ai

## Tools

- `search_hotels` — live availability and prices by destination, dates and guests. Each option has a `rate_key` valid for 30 minutes.
- `get_hotel` — full details of one property: description, photos, amenities, rooms, check-in times, payment terms.
- `check_rate` — re-check price and availability of a `rate_key` right before booking.
- `book_hotel` — confirm the booking. Returns the booking reference and `manage_url`, the traveller's own secure link to view or cancel it.
- `get_booking` — returns the link to the iQuota page where the traveller views their booking. It returns no booking details.
- `cancel_booking` — returns the link to the iQuota page where the traveller cancels their booking themselves; the page shows the cancellation fee first. It does not cancel anything.

## Typical flow

1. `search_hotels` with destination, check-in, check-out and guests.
2. `get_hotel` if the traveller wants more detail.
3. `check_rate` on the chosen option.
4. Show the traveller the property, dates, room, board, total price, cancellation policy and payment terms. Book only after they explicitly confirm.
5. `book_hotel` with the guest's name, email and phone.
6. Give the traveller the `manage_url` from the result: that is where they view or cancel the booking.

## Good to know

- Prices are totals for the stay. Local tourist taxes, if any, are paid at the property.
- Payment is collected by the property, as stated in `payment_terms`. No card details are needed.
- Use the property's own photos returned by the tools.
- Every result includes a `booking_url`: the property's official page with the same dates.
- Viewing or cancelling a booking happens on iquota.io, not in the conversation. Never ask the traveller for their email in order to look a booking up.

## Testing

Search with destination `demo` to get a demonstration property. `book_hotel` makes test bookings there: no real stay and no emails. Open the returned `manage_url` to view or cancel the test booking. Do not make test bookings on real properties.

## Contact

hello@iquota.io · iQuota is a product of MVPT LABS IIDEAS SL.

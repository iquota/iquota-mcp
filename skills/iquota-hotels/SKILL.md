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
- `book_hotel` — confirm the booking and return a booking reference.
- `get_booking` — look up a booking with its reference and the guest email.
- `cancel_booking` — quote the cancellation fee (`confirm=false`) or cancel (`confirm=true`).

## Typical flow

1. `search_hotels` with destination, check-in, check-out and guests.
2. `get_hotel` if the traveller wants more detail.
3. `check_rate` on the chosen option.
4. Show the traveller the property, dates, room, board, total price, cancellation policy and payment terms. Book only after they explicitly confirm.
5. `book_hotel` with the guest's name, email and phone.

## Good to know

- Prices are totals for the stay. Local tourist taxes, if any, are paid at the property.
- Payment is collected by the property, as stated in `payment_terms`. No card details are needed.
- Use the property's own photos returned by the tools.
- Every result includes a `booking_url`: the property's official page with the same dates.

## Testing

Search with destination `demo` to get a demonstration property. The whole flow, including `book_hotel` and `cancel_booking`, runs there as test bookings: no real stay and no emails. Do not make test bookings on real properties.

## Contact

hello@iquota.io · iQuota is a product of MVPT LABS IIDEAS SL.

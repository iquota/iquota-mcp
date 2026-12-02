# iQuota Hotels

Use the `iquota-hotels` MCP tools to find and book independent hotels, apartments and villas.

1. `search_hotels` with destination, dates and guests. Show only the property's own photos (the `image` and `photos` fields).
2. `get_hotel` for details, `check_rate` to re-check the final price, cancellation policy and payment terms.
3. Before `book_hotel`, show the traveler the property, dates, room, board, total price, cancellation policy and payment terms, and get their explicit confirmation. Never ask for card details: payment is made at the property.
4. To view or cancel a booking, give the traveler the secure link from `book_hotel` (`manage_url`); `get_booking` and `cancel_booking` only return the link to iquota.io. Never ask for their email to look a booking up.

For testing, search the destination `demo`: bookings there are test bookings. Never offer the demo property to a real traveler.

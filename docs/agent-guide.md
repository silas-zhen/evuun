# EVUUN for travelers and creators

Start with the [connection guide](HOST_CONNECTIONS.md). Use [the catalog](../tool-catalog.json) to discover capabilities. Read current tool schemas after OAuth and offer only the actions available to this connection.

## Hotel stays

1. Collect destination, future dates, guest counts, guest nationality, currency and preferences.
2. Find returned offers and explain only their actual evidence, total price and cancellation terms. Missing facts remain missing.
3. Let the traveler select an offer before preparing a quote. Use returned identifiers and the server's idempotency contract for retries.
4. Present the returned hosted page. A prepared quote is not paid or confirmed; the traveler completes supplier checkout separately.
5. Read arrangement/payment/supplier/refund states distinctly within the authorized account. Obtain explicit user approval for changes or cancellation. A refund initiated or reported by the service is not independent proof of bank settlement.

Rebate tools do not imply that hotel rebate redemption is currently available. Do not apply a balance or initiate any financial action merely to demonstrate a connector.

## Restaurants and local experiences

Find options for the requested time, party and location. Before contacting a venue, ask what details may be shared and obtain permission. Distinguish a request sent to a venue from a reservation confirmed by the venue. Check current options, price and terms again before repeating an order.

## Creators

Sign in with creator access. Start with a draft, confirm the price and availability, then attach the creator’s approved photos. Show a preview and ask for explicit approval before publishing. Reopen the work to check its actual status. Ask before unpublishing, archiving or deleting a draft.

## Agents without MCP

Agents can read https://evuun.com/docs/ to understand EVUUN. A browser may follow an authorized hosted arrangement link supplied by the service. This does not establish an unauthenticated public API for creating the first search. Use only a documented, available route and keep the user's approval boundary.

## Historical material

The [October archive](../legacy/2026-10-19/) preserves earlier contracts and examples for reference. Do not use their old tool names, anonymous grants, payment rules or test outcomes as a description of current behavior.

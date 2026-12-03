# EVUUN developer integration

Register your host in the [developer console](https://evuun.com/developers/console), accept the developer terms and send your developer key in the `X-EVUUN-Dev-Key` header from your backend. Keep the key out of client bundles, prompts and logs. Travelers still authorize their EVUUN connection through OAuth. Adding the public MCP URL on its own does not enroll a user as a developer partner.

## How attributed transactions are allocated

The percentages below apply to the distributable net pool after supplier costs and applicable fees. A developer's share depends on the type of transaction.

| Eligible role | Standard hotel or flight | Curator product or local service |
| --- | --- | --- |
| Referring developer with accepted terms | 50% | 25% |
| Curator who supplies the work | — | 50% |
| Signed-in buyer who has claimed the account | Member pricing | 10% buyer rebate |
| Eligible Pathfinder who introduced the venue | 5% | 5% |

For overlapping roles controlled by the same party, only the highest eligible role share applies. If the platform floor of 5% of the buyer's gross payment applies, the developer, buyer rebate and Pathfinder amounts are adjusted proportionally. The curator allocation is protected. The settlement statement records the adjustment.

Developer settlement runs monthly once the payable balance reaches US$50. A smaller balance carries forward. For eligibility, attribution, refunds and settlement details, see the [developer guide](https://evuun.com/developers) and [EVUUN Developer Terms](https://evuun.com/developers/terms).

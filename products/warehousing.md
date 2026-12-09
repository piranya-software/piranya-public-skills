# Piranya Warehousing

Use this read-only connector to inspect stock, recorded deliveries and stock counts for a department's warehouse in Piranya.

## Connect in Claude

1. Add a custom connector with `https://mcp.piranya.io/mcp/warehousing`, or select Piranya Warehousing from the directory if listed.
2. Sign in through Piranya with installation-wide administrator access. The installation must support warehouse reads and the department must have an effective warehouse.
3. Ask Claude to list your authorized installations and select the intended one. Provide the Piranya department ID for the warehouse you want to inspect. Seeing an installation listed does not grant warehouse access.

## What you can inspect

- **Stock:** Look up a SKU or inspect stock below a threshold. Quantities are in the item's base unit; available stock and reservations are distinct.
- **Deliveries:** List inbound or outbound deliveries by latest expected arrival using a local date range of up to 31 days (start inclusive, end exclusive). Use a known delivery ID to inspect its recorded lines.
- **Stock counts:** List open or finished count sessions and inspect recorded lines for a known count ID. A finished count is not proof that its quantities were applied to stock.

Ask for the next page if more results are available. An empty page with a continuation does not mean the search is complete. Unknown balances are not zero. The connector does not reserve stock, move inventory, change delivery status, or apply stock counts. It does not evaluate whether an order can be fulfilled at a future date.

[Support](https://support.piranya.dk/) · [Privacy](../legal/privacy.md) · [Terms](../legal/terms-of-service.md)

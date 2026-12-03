# Piranya Order Fulfillment

Use this read-only connector to find orders stored in Piranya and inspect their recorded line items, quantities and fulfillment details. It does not place, edit, cancel or fulfill orders.

## Connect in Claude

1. Add a custom connector with `https://mcp.piranya.io/mcp/order-fulfillment` as the remote MCP URL, or select Piranya Order Fulfillment from the directory if listed.
2. Sign in through Piranya and authorize access. Order reads require installation-wide administrator access; department-only or account-only access is not sufficient.
3. Ask Claude to list your authorized installations and select the intended installation. You do not need a separate Piranya Core connection. Seeing an installation listed does not grant access to its orders.

## Find and inspect orders

- To list orders, provide the exact Piranya client account ID, the stored date to filter on (for example, placement date), and an interval of up to 14 days. Include the time zone so the boundaries are clear. The connector does not search by customer name or include descendant accounts automatically.
- To inspect an individual order, provide its exact Piranya order ID. Ask for the recorded details or line items you need. Lists and line items are paged; ask for the next page if more results are available.
- Request only information you are authorized to share with your AI provider. Dietary-profile configuration is excluded by default and requires an explicit request. Never paste credentials into a conversation.

**Example prompts**

- “On the selected installation, list orders placed for the client account ID I provide during the specified date range in Europe/Copenhagen. Tell me if there are more results.”
- “Look up the Piranya order ID I provide and summarize the stored line items, quantities and recorded fulfillment details.”

Results reflect what is stored in Piranya at the time of the read. They do not establish current status in an external system or prove what was stored at an earlier time. The connector does not refresh, synchronize or reconcile external orders.

[Support](https://support.piranya.dk/) · [Privacy](../legal/privacy.md) · [Terms](../legal/terms-of-service.md)

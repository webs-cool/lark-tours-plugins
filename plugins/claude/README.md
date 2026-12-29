# Lark.Tours

Plan a trip with destination guides, daily itineraries and flexible dates. Compare travel weeks, then open a provider link to confirm the final price and availability. No Lark.Tours account or API key is required.

## Try it in Claude

- “Find the Lisbon city guide, explain airport transport and suggest a two-day itinerary.”
- “Compare seven nights in Barcelona for two adults, flying from Lisbon three months from now. Flag prices that need confirmation.”
- “Find hotel reviews and activities in Paris. Show which details I need to enter with each provider.”

## Installation in Claude Code

```text
/plugin marketplace add webs-cool/lark-tours-plugins
/plugin install lark-tours@lark-tours
```

Open `/mcp` to check the connection. The plugin includes a trip-planning skill and one remote MCP server at https://lark.tours/travel-api/v1/mcp.

## What gets shared

The skill uses only the declared Lark.Tours connector. Travel criteria such as cities, dates, party size and preferences are sent to Lark.Tours. The service can use planning and travel providers to answer queries. Do not include names, account credentials, payment information or passport numbers. The plugin has no access to your private Travel Passport. See [Privacy](https://lark.tours/legal?tab=privacy) for handling of technical and referral records.

Booking, changes and payment happen with external providers. Lark.Tours may earn a commission on partner links. Check dates, availability, cancellation terms and taxes at the provider before paying.

[Documentation](https://lark.tours/agents) · [Terms](https://lark.tours/legal?tab=terms) · [Support](https://lark.tours/contact)

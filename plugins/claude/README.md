# Lark.Tours

Plan trips with 12 public tools. Compare travel dates, look up destinations and find links for flights, hotels, activities, transfers and rental cars. No sign-in or API key is required.

## Gemini CLI

```sh
gemini extensions install https://github.com/webs-cool/lark-tours-plugins
gemini mcp list
```

## Claude Code

```text
/plugin marketplace add webs-cool/lark-tours-plugins
/plugin install lark-tours@lark-tours
```

## Antigravity

Install the plugin from [the Antigravity plugin directory](https://github.com/webs-cool/lark-tours-plugins/tree/main/plugins/antigravity). Check the package with `agy plugin validate ./plugins/antigravity --strict`.

## Other MCP clients

Choose Streamable HTTP and enter `https://lark.tours/travel-api/v1/mcp`. Use the [connection guide and examples](https://lark.tours/agents) to verify setup. This repository distributes the connectors independently of listings in platform directories.

## Try it

> Compare seven nights in Barcelona for two adults, flying from Lisbon three months from now. Show me the available weeks and flag prices that need confirmation.

> Find the Lisbon guide, explain airport transport and suggest a two-day itinerary.

Only send travel criteria. Never include credentials, full names, passport or payment information. Live estimates depend on coverage. Verify final dates, price, taxes, availability and cancellation terms with the provider. Booking and payment take place there. Lark.Tours may earn a commission on partner links. The tools cannot access private accounts, take payment, book or cancel a reservation.

[Privacy](https://lark.tours/legal?tab=privacy) · [Terms](https://lark.tours/legal?tab=terms) · [Support](https://lark.tours/contact)

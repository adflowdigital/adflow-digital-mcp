# Adflow Digital MCP server

Free marketing calculators from [Adflow Digital](https://adflowdigital.com) that you can use inside Claude, ChatGPT, Cursor, VS Code and any other AI assistant that supports the Model Context Protocol (MCP). Ask in plain words and get the answer with a link to the full breakdown on adflowdigital.com.

**Server address:** `https://adflowdigital.com/mcp`

No sign-in or API key is needed. The server is read only: it works out results from the figures it is given, stores nothing and changes nothing anywhere.

## What it can do

| Tool | What you get |
| --- | --- |
| `calculate_ecommerce_roas` | Break-even ROAS and ACoS, real ROAS once tax and shipping are taken out, profit per order and the orders needed each month. [Open it on the site](https://adflowdigital.com/tools/ecommerce-roas-calculator/). |
| `calculate_unit_economics` | For one product on one channel: the most you can pay for it, the least you can sell it for, the most you can spend on marketing per sale or the profit per unit, with tax, fees, shipping, storage and import costs. [Open it on the site](https://adflowdigital.com/tools/unit-economics-calculator/). |
| `calculate_lead_generation_roi` | Break-even cost per lead, ad cost per customer, net margin and the customers, leads and ad spend needed each month, with tax and starting figures for 15 industries. [Open it on the site](https://adflowdigital.com/tools/lead-generation-roi-calculator/). |
| `calculate_marketing_metrics` | MER, new-customer MER, break-even MER and marginal MER, revenue the ad platforms over-claim, CAC, payback and the cost of each lead source and funnel stage, for online stores or lead generation. [Open it on the site](https://adflowdigital.com/tools/marketing-metrics-calculator/). |

Settings cover India, the US, the UK and Europe country by country, the GCC, Canada, Australia and any other country. Every input is optional. Anything you leave out takes an example value for your region. Every answer includes a link that opens the calculator on adflowdigital.com with the same figures.

## How to connect it

### Claude

Open the connectors directory in Claude, search for **Adflow Digital** and click **Connect**. You can also add a custom connector and paste the server address.

### ChatGPT

Add it as a custom MCP server in Plugins with the server address, where your ChatGPT plan allows custom MCP servers.

### Claude Code

```bash
claude mcp add --transport http adflow-digital https://adflowdigital.com/mcp
```

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your project):

```json
{
  "mcpServers": {
    "adflow-digital": {
      "url": "https://adflowdigital.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "adflow-digital": {
      "type": "http",
      "url": "https://adflowdigital.com/mcp"
    }
  }
}
```

### Other MCP clients

Add a remote MCP server using streamable HTTP with the server address `https://adflowdigital.com/mcp`. No authentication is needed.

## Things to ask

- My store sells at an average of 4,000 rupees including 18% GST, the product costs 1,000 and Meta shows a ROAS of 3. Am I making money? What ROAS do I need?
- A product costs 400 and I want 100 profit on every unit sold on my own website. What is the least I can sell it for?
- We are a SaaS company charging 75 dollars a month, customers stay about 18 months and we pay 20 dollars to win one. What is our break-even cost per customer?
- Last month we made 60,000 dollars in revenue on 15,000 dollars of ad spend, with no other marketing costs or refunds and a 40% margin. What is our MER and does it clear break-even?
- Pull last month's spend and revenue from my ad accounts, then check our MER and CAC with Adflow Digital.

It works well alongside the connectors for your ad platforms and store: your assistant pulls the real figures from them, then checks the profit with these calculators.

## Privacy and support

The server receives only the figures sent to it and returns the results. It does not ask for sign-in, store your figures or share them.

- Documentation: [adflowdigital.com/tools/mcp](https://adflowdigital.com/tools/mcp/)
- Privacy policy: [adflowdigital.com/privacy-policy](https://adflowdigital.com/privacy-policy/)
- Terms of use: [adflowdigital.com/terms-of-use](https://adflowdigital.com/terms-of-use/)
- Questions or problems: [contact@adflowdigital.com](mailto:contact@adflowdigital.com)

Results are estimates for guidance only and are not financial, tax or legal advice.

---

Made by [Adflow Digital](https://adflowdigital.com), a performance marketing and lead generation agency in New Delhi working with brands around the globe since 2008.

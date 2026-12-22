<p align="center">
  <img src="logo.svg" width="120" alt="farenheit logo"/>
</p>

# farenheit

**See what the same subscription costs in other countries.** A [Claude Code](https://claude.com/claude-code) skill that
compares prices across 12 countries, converts them to US dollars and sorts them. It can also compare US zip codes.

```
/farenheit spotify

  farenheit ── Spotify Premium (Individual)
  ─────────────────────────────────────────
  🇦🇷 Argentina   ARS$369      ~$0.41   -97%  ✓
  🇹🇷 Turkey      ₺39.99       $1.27    -91%
  🇮🇳 India       ₹119         $1.43    -90%
  🇧🇷 Brazil      R$10.90      $2.01    -86%
  🇺🇸 US          $13.99       $13.99   (baseline)
  🇬🇧 UK          £11.99       $15.05   +8%
```

*Sample output from April 2026, to show the format. Prices and exchange rates have moved since; run it for current ones.*

## Install

```bash
git clone https://github.com/jefflitt1/farenheit.git ~/.claude/skills/farenheit
```

Start a new Claude Code session and try a lookup that needs no other setup:

```
/farenheit --cached notion
```

## What you need

| To do this | You need |
|---|---|
| Read stored prices with `--cached` | Nothing else. 13 products have them, all from January 2026 |
| Check current prices, or a product not in the catalog | A web-scraping MCP server such as [Firecrawl](https://firecrawl.dev), with your own `FIRECRAWL_API_KEY`. Lookups use your Firecrawl credits |
| Compare US zip codes for GoodRx | The same scraping server |
| Compare US zip codes for Amazon, Instacart, DoorDash, insurance or home services | A Playwright-based browser MCP server |

**Products with stored prices:** YouTube Premium, Crunchyroll, Notion, Grammarly Premium, Monday.com Basic, Cursor Pro, Figma Professional, Loom Starter, Mailchimp Essentials, Autodesk AutoCAD LT, Vercel Pro, DigitalOcean Basic Droplet, Netlify Pro.

[`.mcp.json`](.mcp.json) has a starter Firecrawl configuration.

## Usage

```bash
/farenheit spotify                          # one product, current prices
/farenheit cursor                           # not in the catalog: finds the pricing page first
/farenheit adobe creative cloud --markets IN,TR,BR
/farenheit --category gaming                # a whole category
/farenheit --portfolio spotify,notion,grammarly
/farenheit goodrx lisinopril                # US zip codes, chosen for you
/farenheit --cached grammarly               # stored prices only, no scraping
/farenheit --add https://linear.app/pricing # draft a catalog entry
```

**Countries:** United States, India, Brazil, Mexico, Turkey, Argentina, Poland, Thailand, Philippines, Nigeria, United
Kingdom, Germany.

## What's in the catalog

38 products. The catalog only makes lookups faster; anything else is looked up live.

| Category | Products | Examples |
|---|---|---|
| `streaming` | 6 | Spotify, Netflix, Disney+, YouTube Premium |
| `saas` | 12 | Notion, Canva, Grammarly, 1Password, Figma |
| `software` | 4 | Adobe Creative Cloud, Microsoft 365, JetBrains |
| `gaming` | 4 | Xbox Game Pass, PlayStation Plus, Nintendo, Steam |
| `hardware` | 2 | MacBook Air, iPhone |
| `cloud` | 4 | Vercel, Cloudflare, DigitalOcean, Netlify. Mostly the same price everywhere, so a useful check |
| `domestic` | 6 | GoodRx, Amazon, Instacart, DoorDash, The Zebra, Thumbtack |

## How it works

1. **Find the price.** Some companies have a page per country (`spotify.com/tr/`), which is read directly. Others decide
   by your location, so the request goes through Firecrawl's country routing.
2. **Convert it.** Exchange rates come from [Frankfurter](https://frankfurter.dev), which is free and needs no key. It does
   not carry the Argentine peso, so Argentina's dollar figure is an estimate.
3. **Compare it** with the US price, cheapest first.

The instructions Claude follows are all in [`SKILL.md`](SKILL.md).

## Before you act on a price

- **Check the price yourself.** Pages change, and a scrape can pick up the wrong plan or a promotion.
- **A lower price may not be open to you.** Many services require a payment method or address from that country.
- **Read the service's terms.** Many restrict buying from a country you don't live in, and some accounts have been moved
  back to the home price or suspended. The output includes payment notes with a rough risk level; they are not legal advice.

## Contributing

Missing product, wrong price or broken link? Open an issue, or run `/farenheit --add <pricing page>`, paste the result into
[`catalog.json`](catalog.json), test it and send a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. Built by [Jeff Littell](https://github.com/jefflitt1).

If farenheit is useful, a ⭐ helps other people find it.

<p align="center">
  <a href="https://www.nioraintel.com"><img src="banner.png" alt="NIORA" width="100%"></a>
</p>

# NIORA

Crypto news and on-chain intelligence.

- **News and emerging stories** cover all of crypto: chain registries, exchange notices, governance votes and newsrooms, read around the clock.
- **Wallet and token reports** cover Robinhood Chain (chain ID 4663) only.

[Website](https://www.nioraintel.com) · [Hub](https://www.nioraintel.com/hub) · [Tracker](https://www.nioraintel.com/tracker) · [Docs](https://www.nioraintel.com/docs) · [Telegram bot](https://t.me/NIORATerminalBot) · [X](https://x.com/NIORAIntel)

## Where it stands

*December 30, 2026*

| | Status |
|---|---|
| **Hub**: news, emerging stories, heatmap | Live |
| **Tracker**: wallet and token reports on Robinhood Chain | Live |
| **Telegram bot**: wallet and market cap alerts, token checks | Live |
| **Public API**: read-only, no key | Live |
| **$NIORA token** | Not launched. No contract address exists yet |
| **Mobile app, staking, mining** | Planned. No date set |
| **Outside audit** | None |

**Any token or address using the NIORA name today is not ours.** The contract will be published on [nioraintel.com](https://www.nioraintel.com) at launch.

## What NIORA does

**Finds stories at the source.** New chains, exchange listings, protocol launches and governance votes usually appear in a registry or a notice before they become news. NIORA reads 40 sources, every 5 minutes or so, and scores what it finds from 1 to 99 on how early and how well confirmed it is.

**Reads a token before you do.** Send a Robinhood Chain token to the bot or the Tracker: who holds it, who bought in the same block at launch, who funded those wallets, and what the deployer did next.

**Watches wallets.** Buys, sells, swaps, transfers, bridges, staking and funding, sent to Telegram.

## How the token risk score works

The score is a sum of findings, up to 100. No hidden weights. Higher is riskier.

| Finding | Points |
|---|---:|
| Two or more same-block buy clusters at launch | +35 |
| One same-block buy cluster at launch | +20 |
| 3 or more early buyers funded by the same wallet | +25 |
| 2 early buyers share a funder | +10 |
| Top 10 wallets hold more than 50%, pools excluded | +20 |
| Top 10 wallets hold more than 30%, pools excluded | +10 |
| Deployer sold everything, or holds more than 10% | +15 |
| Deployer holds more than 3% | +8 |
| Deployer has sold while still holding | +10 |
| Deployer sent tokens to 3 or more wallets | +10 |
| 4 or more fresh wallets in the top 10 | +15 |
| 2 or 3 fresh wallets in the top 10 | +8 |
| 60% or more of the first buyers checked are fresh wallets | +10 |
| Fewer than 50 holders | +5 |

Where one finding has two levels, only the higher one counts: a deployer holding 12% adds 15, not 15 and 8. Different findings add up.

Below 30 is **low**, 30 to 59 is **medium**, 60 and above is **high**. When the holders cannot be read and nothing else stands out, the report says there is not enough data instead of showing a low score.

The story score has its own table: [how scoring works](https://www.nioraintel.com/docs/scoring).

## Check it yourself

The API is public and needs no key.

```bash
# Is NIORA running, and how many sources are up?
curl https://www.nioraintel.com/api/v1/status

# Stories the mainstream press has not covered yet
curl "https://www.nioraintel.com/api/v1/hub/early?limit=5"

# Report on any Robinhood Chain wallet or token
curl "https://www.nioraintel.com/api/v1/tracker/scan?address=0x..."
```

Schema: [`openapi.json`](https://www.nioraintel.com/openapi.json) · Short guide for agents: [`llms.txt`](https://www.nioraintel.com/llms.txt) · [API docs](https://www.nioraintel.com/docs/agent-access)

Ready-made examples: [niora-api](https://github.com/nioraintel/niora-api)

## Limits

- A risk score is not proof. Honest launches can show early clusters, and some coordinated launches avoid them.
- News stories are written automatically from published reports. They can contain mistakes. Each one names its source.
- A source can go offline. The [Hub](https://www.nioraintel.com/hub) shows which ones are up.
- Address reports are for Robinhood Chain only. An address from another chain will not give a useful report.
- Nothing NIORA publishes is financial advice.

## Safety

NIORA never DMs you first, and never asks for a recovery phrase, a private key or a wallet connection. Anyone who does is not NIORA.

## The code

NIORA's main code is private for now. The [API examples](https://github.com/nioraintel/niora-api) are public. What it does can be checked on the live site, in the bot or through the API.

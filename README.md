# papertrade-sdk

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-0a8f5b?style=flat-square)](LICENSE)
[![HyperEVM](https://img.shields.io/badge/HyperEVM-chain_999-0a8f5b?style=flat-square)](https://papertrade.xyz)
[![MCP](https://img.shields.io/badge/MCP-streamable--http-0a8f5b?style=flat-square)](https://papertrade-sdk.pages.dev/docs/mcp)
[![Unofficial](https://img.shields.io/badge/community-unofficial-lightgrey?style=flat-square)](#the-papertrade-toolkit)

[Live playground](https://papertrade-sdk.pages.dev) · [Docs](https://papertrade-sdk.pages.dev/docs/) · [MCP](https://papertrade-sdk.pages.dev/mcp) · [llms.txt](https://papertrade-sdk.pages.dev/llms.txt) · [Issues](https://github.com/nirholas/papertrade-sdk/issues) · [Discussions](https://github.com/nirholas/papertrade-sdk/discussions) · [Papertrade](https://papertrade.xyz) · [Toolkit](#the-papertrade-toolkit)

papertrade-sdk is an unofficial TypeScript SDK and read-only MCP server for [Papertrade](https://papertrade.xyz), the fully on-chain 1000x synthetic perps exchange on Hyperliquid's HyperEVM. It covers the public API, the live account stream, EIP-712 intent signing for trading, deposits, withdrawals and PAPER staking, plus settlement math checked against mainnet. Positions use real USDC margin: this is not paper trading.

> **Unofficial.** This is an independent community project, not affiliated with or endorsed by the Papertrade team. Trading at high leverage can lose your whole margin in seconds. Nothing here is financial advice.

```bash
npm install github:nirholas/papertrade-sdk viem
```

The package is not published to npm, so this installs it from GitHub and builds `dist/` on install (the `prepare` script runs `tsup`). Imports still use the name `papertrade-sdk`. The `engines` field is Node `^22.20.0 || >=24.5.0`. The code also runs in browsers, Bun, Deno and Cloudflare Workers, as ESM and CommonJS. `viem` is a peer dependency.

## MCP server and AI connectors

A hosted, read-only MCP server runs at `https://papertrade-sdk.pages.dev/mcp` (Streamable HTTP, stateless, no login). Seven tools let an assistant read markets, quote a position exactly (bust price and net PnL after impact and fees), inspect a wallet, check protocol health, compute PAPER mint, and build **unsigned** EIP-712 payloads. No tool signs, sends or places anything.

```bash
claude mcp add --transport http papertrade-sdk https://papertrade-sdk.pages.dev/mcp   # Claude Code
codex mcp add papertrade-sdk --url https://papertrade-sdk.pages.dev/mcp               # Codex CLI
gemini mcp add --transport http papertrade-sdk https://papertrade-sdk.pages.dev/mcp   # Gemini CLI
```

Cursor, VS Code, Windsurf, Zed, Cline, Goose, Continue, Claude Desktop, claude.ai, ChatGPT and the Claude and OpenAI APIs are covered in [Connect your AI](https://papertrade-sdk.pages.dev/docs/connect). Agent files: [llms.txt](https://papertrade-sdk.pages.dev/llms.txt), [llms-full.txt](https://papertrade-sdk.pages.dev/llms-full.txt), [OpenAPI 3.1](https://papertrade-sdk.pages.dev/openapi.json), [server card](https://papertrade-sdk.pages.dev/.well-known/mcp/server-card.json), [A2A agent card](https://papertrade-sdk.pages.dev/.well-known/agent-card.json). `server.json` is prepared for the MCP registry as `io.github.nirholas/papertrade-sdk`. The docs live in [`docs/`](docs) and build with `npm run build:site`.

## What is verified

The test suite runs against recorded mainnet data, and `npm run test:live` re-checks it against production:

- **Signatures.** A real batched Close from mainnet tx `0xde30ba04...f1d9` recovers the trader's registered session key, and the SDK reproduces the relayer's intent ids.
- **Staking domain.** The PaperStaking EIP-712 domain hashes to the contract's on-chain `DOMAIN_SEPARATOR()`.
- **Liquidation prices.** `liquidationPriceRaw` matches the bust price of 205 of 205 live positions exactly.
- **Closes.** `estimateClose` reproduces 15 of 15 leaderboard winning settlements, a losing close's PAPER mint basis, and a mainnet liquidation.
- **Staking rewards.** `pendingStakingRewardRaw` equals `PaperStaking.pendingReward` to the wei.
- **Rejection path.** The relayer rejects an intent signed by an unregistered key with `unauthorized_intent`.

The full protocol reference is in [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Quick start: read the market

```ts
import { PapertradeClient, paperMintRate, wadToNumber } from 'papertrade-sdk';

const client = new PapertradeClient();
const trading = await client.tradingState();
for (const m of trading.instruments) console.log(m.symbol, `max ${m.maxLeverage}x`, m.openable ? 'open' : 'closed');

const { points } = await client.priceHistory({ instrumentId: 0, lookbackMs: 15 * 60_000 });
console.log('BTC', points.at(-1)?.price);

const s = await client.protocolSummary();
console.log('PAPER per $1 of loss:', paperMintRate({ trackedLpUsd: wadToNumber(s.paper.trackedLp), tailProgressUsd: wadToNumber(s.paper.tailProgress) }));
```

## Watch a wallet live

```ts
import { streamWallet, wadToNumber } from 'papertrade-sdk';

const stop = streamWallet({
  wallet: '0x...',
  onState(state, kind) {
    console.log(kind, wadToNumber(state.balance), state.positions.length, 'open');
  },
  onStatus: (status) => console.log(status),
});
```

The stream applies revision-checked patches, reconnects with backoff, and re-snapshots if it falls out of sync.

## Trade

Trades are signed by a session key, which the wallet authorizes once. A session key can open and close positions but can never withdraw. Every action has a `prepare*` form that signs without sending, so you can show the user exactly what will happen first.

```ts
import { PapertradeTrader, createSessionKey, fetchWalletState } from 'papertrade-sdk';
import { privateKeyToAccount } from 'viem/accounts';

const wallet = privateKeyToAccount(process.env.PAPERTRADE_WALLET_KEY as `0x${string}`);
const trader = new PapertradeTrader({ user: wallet.address, wallet });

await trader.registerSession(createSessionKey());          // one wallet signature

const intent = await trader.prepareOpen({ market: 'BTC', side: 'long', marginUsd: 10, leverage: 1000 });
console.log(intent.summary);                                // show it, ask for confirmation
const { receipt } = await trader.submit(intent);            // then send
console.log('accepted', receipt.intentId);

// Positions appear on the live stream once the batch lands; close them by id.
const state = await fetchWalletState(wallet.address);
await trader.closePositions(state.positions.map((p) => p.positionId));
```

In a browser, pass a viem `WalletClient` (anything with `address` and `signTypedData`) as `wallet`, and `localStorage` as `nonceStorage`.

Other actions:

- `withdraw({ amountUsdc, route: 'hypercore' | 'hyperevm' })`. It checks the available balance, the 10 USDC minimum and the one-time activation fee.
- `stake(paper)`, `unstake(paper)` and `claim()`. Reward distribution is run by the relayer, not by users.
- `cancel(intentId)`.

## Estimate outcomes before trading

```ts
import { PapertradeClient, estimateClose, liquidationPriceRaw, priceFromRaw, priceToRaw, usdToWad } from 'papertrade-sdk';

const btc = (await new PapertradeClient().tradingState()).instruments[0];
const entry = priceToRaw(83000, btc.priceScale);
const est = estimateClose({
  instrument: btc,
  isLong: true,
  entryPriceRaw: entry,
  exitPriceRaw: priceToRaw(83400, btc.priceScale),
  marginRaw: usdToWad(100),
  leverage: 500,
});
console.log(est.netPnlUsd, est.keptFraction);   // net after impact and fee, share of the raw gain kept
const bust = liquidationPriceRaw({ entryPriceRaw: entry, leverage: 500, isLong: true, bustBufferRaw: btc.bustBufferRaw });
console.log(priceFromRaw(bust, btc.priceScale)); // exact protocol bust price
```

## Deposits

```ts
import { PapertradeClient, buildHyperEvmDeposit } from 'papertrade-sdk';

// walletClient: a viem WalletClient for the same account on the `hyperEvm` chain exported by this SDK.
// 25 USDC from HyperEVM. Includes an approve call only if the allowance is short.
const { proxy, calls } = await buildHyperEvmDeposit({ user: wallet.address, amount: 25_000_000n });
for (const call of calls) {
  console.log(call.description);                 // show each call before the wallet signs it
  await walletClient.sendTransaction({ to: call.to, data: call.data, value: call.value });
}
await new PapertradeClient().checkDepositAddress(wallet.address); // ask the relayer to sweep `proxy` now
```

`buildHyperCoreDeposit()` builds the HyperCore `spotSend` route instead.

## Charts

`planPriceTiles`, `mergePriceTiles` and `toOhlc` turn Papertrade's tiled price history into candles. `fetchCandles` reads Hyperliquid's own candles for the same asset. Both feed straight into TradingView Lightweight Charts.

## Browser apps and CORS

`exchange.papertrade.xyz` sends no CORS headers. In a browser on your own origin, run a same-origin proxy and point the SDK at it:

```ts
new PapertradeClient({ baseUrl: '/api/papertrade' });
```

A complete Cloudflare Pages Function proxy is in [site/functions/api/papertrade/[[path]].ts](site/functions/api/papertrade/[[path]].ts).

## API surface

| Module | Exports |
|---|---|
| Client | `PapertradeClient`: every read endpoint, `submitIntent`, `cancelIntent`, `retryOnward`, `checkDepositAddress` |
| Trading | `PapertradeTrader`, `PreparedIntent`, `validateOpen`, `withdrawalActivationFee`, `MIN_WITHDRAWAL_USDC` |
| Signing | `signIntent`, `inspectSignedIntent`, `hashIntent`, `computeIntentId`, `exchangeDomain`, `paperStakingDomain`, `cancellationDomain`, `PAPERTRADE_TYPES` |
| Session | `createSessionKey`, `restoreSessionKey`, `isSessionKeyActive` |
| Live | `streamWallet`, `fetchWalletState`, `decodeWalletSnapshot`, `applyWalletPatch`, `SseParser` |
| Math | `estimateClose`, `liquidationPriceRaw`, `unrealizedPnlUsd`, `distanceToLiquidation`, `openInterestUsd`, `notionalToQuantityRaw`, `paperMintRate`, `estimatePaperMinted`, `pendingStakingRewardRaw` |
| Prices | `planPriceTiles`, `mergePriceTiles`, `toOhlc`, `fetchCandles`, `fetchDayContext` |
| Funding | `computeDepositAddress`, `buildHyperEvmDeposit`, `buildHyperCoreDeposit`, `usdcBalance`, HyperCore action builders |
| On chain | `paperBalance`, `paperTotalSupply`, `pendingReward`, `stakingState`, `hyperEvm` (viem chain) |
| Constants | `MAINNET`, `INTENT_TTL_SECONDS`, `SESSION_KEY_TTL_SECONDS`, `MAX_CLOSE_BATCH`, unit helpers |

## Examples

```bash
npx tsx examples/market.ts                          # live market overview
npx tsx examples/watch-wallet.ts 0xWALLET           # stream positions with bust distance
npx tsx examples/estimate.ts BTC long 100 500       # what a close would pay
PAPERTRADE_WALLET_KEY=0x... npx tsx examples/trade.ts BTC long 10 1000            # dry run
PAPERTRADE_WALLET_KEY=0x... npx tsx examples/trade.ts BTC long 10 1000 --submit   # asks "yes" first
```

## Development

```bash
npm install
npm test            # recorded mainnet fixtures
npm run test:live   # against production API and HyperEVM RPC
npm run build
npm run dev:site    # landing page and API proxy on http://localhost:8788
npm run deploy:site # publish site/ to Cloudflare Pages (project "papertrade-sdk")
```

The site in `site/` is a Cloudflare Pages project. It bundles `site/app.ts` (the SDK running in the browser) into `site/public/`, and `site/functions/api/papertrade/[[path]].ts` proxies the allowlisted Papertrade endpoints. Set `PAPERTRADE_API_URL` in `site/wrangler.toml` to point the proxy at a different upstream.

## The Papertrade toolkit

Docs: [official Papertrade docs](https://docs.papertrade.xyz), [protocol reference](docs/PROTOCOL.md), and for AI agents [AGENTS.md](AGENTS.md) and [llms.txt](llms.txt).

Ten open-source building blocks for [Papertrade](https://papertrade.xyz), the fully on-chain 1000x perps exchange on Hyperliquid HyperEVM. Use them together or on their own.

| Project | What it does |
|---|---|
| [papertrade-ai](https://github.com/nirholas/papertrade-ai) | MCP server and CLI: trade Papertrade from Claude, ChatGPT, Cursor and any MCP client |
| **papertrade-sdk** (this repo) | Typed API client, live account stream, EIP-712 signing and verified settlement math. |
| [papertrade-terminal](https://github.com/nirholas/papertrade-terminal) | Non-custodial web trading terminal with charts, order ticket, funding and swaps. |
| [papertrade-analytics](https://github.com/nirholas/papertrade-analytics) | DefiLlama-style dashboard and JSON API: TVL, volume, OI, PAPER economics. |
| [papertrade-explorer](https://github.com/nirholas/papertrade-explorer) | Linkable wallet pages, decoded transactions and a live leaderboard. |
| [papertrade-liquidations](https://github.com/nirholas/papertrade-liquidations) | Liquidation map and closest-to-bust feed, recomputed with the verified formula. |
| [papertrade-yield](https://github.com/nirholas/papertrade-yield) | PAPER staking dashboard with realized USDC yield and wallet-signed actions. |
| [papertrade-alerts](https://github.com/nirholas/papertrade-alerts) | Know before the liquidation: Telegram, Discord and webhook alerts. |
| [papertrade-copytrade](https://github.com/nirholas/papertrade-copytrade) | Guard-railed copy-trading CLI. Dry run by default. |
| [papertrade-x402](https://github.com/nirholas/papertrade-x402) | Pay-per-call intelligence API for AI agents, paid in USDC on Solana or Base. |

## FAQ

### Is papertrade-sdk official?

No. It is an independent community project, not affiliated with or endorsed by the Papertrade team. Vulnerabilities in the Papertrade protocol itself go to the Papertrade team, not here (see [SECURITY.md](SECURITY.md)).

### Is this paper trading or a simulator?

No. Papertrade is a live on-chain exchange on HyperEVM (chain 999) and the SDK signs intents for real USDC margin. `PAPER` is the protocol's own token, which is minted on realized losses and can be staked. The read-only MCP server and the estimators (`estimateClose`, `liquidationPriceRaw`, `paperMintRate`) never move funds.

### How do I install it? Is it on npm?

It is not on npm. Run `npm install github:nirholas/papertrade-sdk viem`, which builds `dist/` on install, then `import { PapertradeClient } from 'papertrade-sdk'`. To work on the SDK itself, clone the repo and run `npm install` and `npm test`.

### Can an AI assistant trade through the MCP server?

No. The hosted server at `https://papertrade-sdk.pages.dev/mcp` has seven read-only tools. It quotes positions, reads markets and wallets, and returns unsigned EIP-712 payloads, but it holds no keys and never submits anything. To place a trade, an agent uses the SDK's `PapertradeTrader` with a session key, after the user confirms the exact `summary`.

### Can a session key withdraw my funds?

No. A session key, registered once by the wallet, can sign opens, closes and cancels. Only the wallet itself can withdraw, stake, unstake or claim.

### Why do I get CORS errors in the browser?

`exchange.papertrade.xyz` sends no CORS headers. Run a same-origin proxy and pass it as `baseUrl`; a Cloudflare Pages Function that does this is in [site/functions/api/papertrade/[[path]].ts](site/functions/api/papertrade/[[path]].ts).

### Why is the EIP-712 domain name the string `String`?

That is the name the deployed exchange contract uses, and a mainnet signature only verifies under it. `test/typed-data.test.ts` proves it, so do not change it.

### How accurate is the settlement math?

The tests replay recorded mainnet data: liquidation prices match 205 of 205 live positions, `estimateClose` reproduces 15 of 15 leaderboard wins plus a loss and a liquidation, and staking rewards match `PaperStaking.pendingReward` to the wei. `npm run test:live` re-checks it against production.

## Contributing and support

- Found a bug or want a feature? [Open an issue](https://github.com/nirholas/papertrade-sdk/issues/new/choose).
- Questions and show-and-tell: [Discussions](https://github.com/nirholas/papertrade-sdk/discussions).
- Pull requests are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Security reports go through [SECURITY.md](SECURITY.md).
- If this saved you time, a star helps other Papertrade traders and builders find it.

Built by [three.ws](https://three.ws).

## License

Apache-2.0

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->

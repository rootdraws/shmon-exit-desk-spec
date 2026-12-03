# 2. Operations:

Alpha Structures is the vault system behind monad.structures.gg.[^repo]

## Strategy

Each vault runs one loop:[^arch]
* It supplies shMON to a lender and borrows a stablecoin against it.
* It buys more shMON with the loan, and repeats until the loan reaches 43% of the collateral.
* It holds a Hyperliquid short sized so the vault's exposure stays at its resting delta, 1 or 0.

The vault earns shMON's staking yield on the levered collateral, plus the funding paid to the short, less the borrow cost.

| Setting | Value |
|---|---|
| Target loan-to-value (LTV) | 43%, two points under the 45% growth cap[^target] |
| Worst 24-hour fall used | 34.48%, Binance MONUSDT futures |
| Hedge margin | 28.57% of the short (3.5x) |
| Resting delta | 1 on Delta One, 0 on Delta Neutral, fixed on chain with no setter |
| Deposit cap | 84 million shMON per vault, about $1.2 million at $0.0145 a shMON (2026-12-03). A Safe file waiting on the signers cuts it to 1,736,000 shMON, about $25,000 ([below](#changes-waiting-on-the-signers)). |
| Performance fee | 10% of every rise over the last published price; a fall charges nothing |

Every hedge order is a CoreWriter call from a Safe to Hyperliquid, through its Roles module.[^hedge]

## Bot:

![shMON bot rules, from the two production configs, the bot's code and the chain, 2026-11-19](figures/bot-rules-v4.svg)

The bot takes one step every 30 seconds. Each row is one rule, read from the two production configs, the bot's code and the chain.

The figure gives each loan line for both lenders. Euler liquidates at 80% and Neverland at 70%, so each Euler line is the Neverland line × 80/70. The table's numbers are Neverland's.

| Rule | Number | Fires | Source |
|---|---|---|---|
| Liquidation | each lender's own line | The bot splits the loan so both lenders sit the same share of the way to their own line. A line read under 50% counts as 50% and alerts. | `lenders.ts`, `observe.ts` |
| First build | 42% | Builds the whole book in one go before the first short. | `planner/growth.ts` |
| Re-lever | below 33%, or idle shMON over $1 | Borrows back to 43%. | `planner/growth.ts` |
| Margin loan cap | 55% | Borrows for hedge margin up to here, then sells shMON. Growth borrows only to 45%. | `planner/growth.ts`, `actions/system.ts` |
| The short's money | over 55% | Trims the short to its target, brings spare margin and profit home, and repays. | `planner/panic.ts` |
| Taker sales | from 65% down to 55% | Leftover WMON sells first. Then the bot borrows WMON against shMON and sells it on the Uniswap v4 0.05% pool or Uniswap v3, whichever pays more, in one transaction. Then the instant redemption, then Curve. Each shMON swap costs at most 1.5%, and each WMON sale fills at most 2% under the oracle. The short is never half-closed. | `planner/panic.ts` |
| Controlled unwind | 60%, sells to 59%, stops at 52.5% | Repays, supplies idle shMON, then sells. Each step trims the short by up to a quarter, so the vault keeps its delta. | `planner.ts`, `planner/unwind.ts` |
| Breaker | pause at 66.5%, unpause 30 min at 52.5% | The monitor pauses the vault. Taker sales keep running, and deposits still come in as collateral with no borrowing. shMON owed to leavers stays in the vault. | monitor `checkStrategy.ts` |
| Short size | (C + idle + desk shMON − d·E) / price | Opens or trims when off by 1% of equity and $10 or more. An open rests as a maker order one tick over mid and moves with mid each tick. A trim sells at market. | `policy/base.ts`, `planner/hedge.ts`, `actions/venue.ts` |
| Margin | 28.57% + 0.05%, × 1.05; top up under 80% | Tops up from idle cash, a loan to 55%, or a shMON sale. | `planner/growth.ts` |
| Rebound reopen | +4% half, +8% or 48 h all | Reopens the short after a pay-down. | `planner/unwind.ts` |
| Cost gate | loop ≥ $10, drag ≤ 0.35%, payback ≤ 10 d | Skips an uneconomic loop, except the first build. | `policy/costGate.ts` |
| Lender balance | risk spread 0.5 pt | Moves shMON toward the lender further from its liquidation. | `lenders.ts` |
| Paying leavers | oldest batch first | Idle shMON pays first. Otherwise the bot repays and trims the short, then frees shMON in the order set out in [03-exit-desk.md](03-exit-desk.md#the-order-a-leavers-shmon-leaves-in). Today it pays the whole batch at once; paying in pieces waits on the signers ([below](#paying-a-leaver-in-pieces)). | `planner.ts`, `planner/unwind.ts`, `planner/exitDesk.ts` |
| Curve first | over $10, average cost ≤ 0.15% | Sells leavers' shMON for WMON on Curve before the desk route. | `planner/exitDesk.ts` |
| Desk chunk | min(owed, 4 h × 25% taker buys, room × 92%) | Parks, borrows and sells in the digester. | `planner/exitDesk.ts` |
| Leftover | $10 to $1,000 | Swaps at market after Curve declines. | `planner/exitDesk.ts` |
| Share price limit | 3% an hour | The contract refuses a bigger move in the share price. It measures Delta One in shMON and Delta Neutral in dollars, so a MON crash barely moves either; a fork post of the 34.48% worst day passed in one step on Delta Neutral (2026-11-20). A bigger real move posts in 3% steps, and deposits and payouts wait until it catches up. | `StrategyControllerSettings.sol`, navOracle `tick.ts` |
| Modes | block 60 s, price 90 min, venue health | Stale data blocks growth, new shorts and payouts. Each mode runs only its own steps ([below](#what-each-bot-mode-runs)). | `state/modeMachine.ts`, `staleness.ts` |
| Hedge drift warning | 3% of target, $10 or more | The monitor warns. The bot itself moves at 1%. | monitor `checkStrategy.ts` |
| Idle | 5 min tick | An empty vault's cadence. | `idle.ts` |

### What each bot mode runs

The bot's mode is the state it reads the vault in, such as normal, paying leavers, paused or short of fresh data. Every
step the bot can take belongs to one of four flows:[^modes]
* **Always:** risk and upkeep, such as bringing the short's money home, market sales and the controlled unwind.
* **Deposit:** a paused vault's supply of new shMON to the lender, and the deposit batch.
* **Withdrawal:** paying leavers, the exit desk and bringing spare hedge margin home.
* **Growth:** new borrowing, buying shMON, margin top-ups and the stable desk's rate moves.

A mode runs only its own flows. A vault that is paying leavers runs no growth step.

A vault too small to hedge has its own mode. Its equity is under the line where it could fund Hyperliquid's minimum
margin deposit and minimum short. In that mode it holds no short, borrows nothing and runs no growth step. It stays
there until a deposit lifts it over the line. Both rules run on the test server since 2026-12-02.

## Neverland & Euler:

Both vaults borrow USDC or USDT0 from two lenders:[^lenders]
* **Neverland**, an Aave v3 fork on Monad: shMON borrows at 65% and liquidates at 70%.
* **The team's Euler cluster**: shMON borrows at 79% and liquidates at 80%.

The bot borrows only the room left before each lender's rate kink.[^kink] A **stable desk** moves USDC debt to USDT0 when
Neverland's USDC is past its kink. The cluster is in [06-euler-cluster-and-neverland.md](06-euler-cluster-and-neverland.md).

## NAV Oracle:

The NAV oracle calculates share price onchain.[^nav]
* It accounts for collateral, debt, vault controller balances, exit desks, and the Hyperliquid account.
* It posts every 30 minutes, or on a 1% move, on both vaults. An empty vault posts every 2 hours.

## Withdrawals

A redemption request joins a batch that settles about 5 minutes later, plus the time the bot needs to unwind.[^batch]
* A batch pays at the lower of the share price when asked and when paid.
* Shares can redeem one hour after the holder's last deposit.
* The payout is 0.3% under the share price, and that 0.3% stays with the holders who remain. Both vaults read 30 bps on chain.
* The leaver is paid in shMON, the vault's own asset. The stablecoin the bot frees only repays the vault's loan.

Each withdrawal records the step it has reached: the loan is being repaid, the leftover USDC is home, or that USDC has
bought shMON. The bot enters each step on a chain read, and the next step follows from the record, never from a balance
at the lender. A paid batch clears the record.[^steps]

Money coming home from Hyperliquid records each stop on the way: the perpetuals account, the spot account, the hedge
Safe and the bridge. The NAV oracle counts the money at every stop, so the share price never loses sight of it. Both
records run on the test server since 2026-12-02.

## Paying a leaver in pieces

Today the bot pays a withdrawal batch all at once, after it has freed all the shMON owed. A new design pays the leaver in
pieces of $5,000 as his shMON is freed. The last piece is whatever is left.[^pieces]

The team ruled on 2026-12-02 that the bot pays first and cuts the short after. Each piece goes in this order:
1. The bot frees a piece of shMON within the loan's room under the 60% line, and pays it.
2. On its next cycle, it cuts the short by the same amount.
3. It brings the freed margin home from Hyperliquid and repays the loan.

With no room under the 60% line, the bot cuts the short first. It brings the cash home and repays, then frees and pays
the piece. When margin is tight, it cuts the short one piece at a time. It never tops up margin during a payout. The
hedge is never off by more than one piece.

Each piece on the delta neutral vault pays the shares' dollar value, turned into shMON at Chainlink's shMON price at
that moment. Chainlink's price comes from two feeds on Monad, the shMON/MON rate
(`0x54a1020d118b9bef3f3a4ec8e24aeec9dfdbe4c3`) and MON/USD (`0xBcD78f76005B7515837af6b50c7C52BCf73822fb`). Each piece
on the delta one vault pays the posted share price, because that vault is long shMON. If either feed is more than 36
hours old, pieces wait. The whole-batch payout still works then.

Measured costs and times:
* A $5,000 piece costs about 2.5 bps, or 0.025%, of the exit. Hyperliquid charges $1 for each withdrawal, and Curve
  sales cost 2.4 bps up to $1,000.
* A trip home from Hyperliquid takes 46 to 83 seconds. The bot's steps run about 34 seconds apart.
* The payout simulator paid 42 of 42 exits, from $6,000 to $300,000. The hedge was never off by more than one piece.

Status on 2026-12-03:
* The new contracts were deployed on 2026-12-03: WithdrawalHandler 1.13.0 at
  `0xB414208c9dd50371D9f8FE80f0d822eF7644Ce9b` and StrategyController 1.18.0 at
  `0x87796327f1D7e299572a4BB44E2ffb0e941be6FC`.
* The live vaults still run WithdrawalHandler 1.11.0 and StrategyController 1.16.0.
* The Safe file `pay-in-parts-upgrade.json` upgrades both vaults and sets the two feeds, in six calls through the
  timelock ([below](#changes-waiting-on-the-signers)).
* The bot's switch `runtime.piecePayout` stays off until the upgrade lands.
* Until then, the live delta neutral bot cuts a leaver's share of the short as soon as he asks. That rule has run since
  2026-12-01 at 08:16 CST, and it comes out with the upgrade.

## The two production vaults

Both run on Monad (chain 143) with the same eight adapters.[^configs] Both hold deposits on 2026-12-03: Delta One holds 2,941 shMON and Delta Neutral 5,329 shMON.

| Contract | shmon-neverland-usdc-hl (delta one) | shmon-neverland-usdc-hl-d0 (delta neutral) |
|---|---|---|
| Deployed | 2026-10-08, git 9040364 | 2026-10-31, git 17e8b65 |
| Vault (ERC-4626 shares) | [0xeEe3dAb9fc5d3833aE219F87A1Fbb68F3d4431D3](https://monadscan.com/address/0xeEe3dAb9fc5d3833aE219F87A1Fbb68F3d4431D3) | [0x187bEF1d746350B22e0Ab1FAfA2A96a6F4aF272C](https://monadscan.com/address/0x187bEF1d746350B22e0Ab1FAfA2A96a6F4aF272C) |
| StrategyController | 0xc27A2eA394c1499FA6261bd12f38D813C2DecB51 | 0x13B7aF96a7f1F7E0A4E228CcC0e437389492F5Ae |
| StrategyControllerSettings | 0xdE30DFdC5107D52c1Dec101db4afDC6a7372adEC | 0xC62D354c3B8fbBEEA9Bee2D35Da38e015770F85a |
| WithdrawalHandler | 0xFb78583f6D8A9F6c2cCae6111e2817AC9824162a | 0x4B821aFd90eF4F5a35Dec5e4AeeA7C00c7d90Af2 |
| Exit desk (`shmonad-exit` proxy) | [0x02Df7fb3b4535361EE10C391e3bDDAEe9001c770](https://monadscan.com/address/0x02Df7fb3b4535361EE10C391e3bDDAEe9001c770) | [0xF460C4C68704Da32Ba3cefC2feEcaA3C3f3d6CdE](https://monadscan.com/address/0xF460C4C68704Da32Ba3cefC2feEcaA3C3f3d6CdE) |
| Vault, controller and handler versions | Vault 1.12.0 and StrategyController 1.16.0 (upgraded 2026-11-20), WithdrawalHandler 1.11.0, read on chain 2026-12-03 | same |
| Exit desk implementation | 0x74eCd223208D812098487D4090d964005370BDc7 (v1.10.0, upgraded 2026-11-19, read on chain) | same |
| Neverland adapter | 0x56251dbe…61C5 | 0xF79E5fA8…DC7D |
| Euler adapter | 0xa4a912E0…384d | 0x071b7277…5ABB |
| Stable desk | 0xc19aa853…599a | 0x2dCDEB8B…28f1 |
| Executor key | 0xC95F60fd…71D3 | 0xF3206EfC…3669 |

Full addresses for the abbreviated rows are in the manifests.

## Roles and permissions

![shMON vault permissions, read on chain 2026-11-18 on Monad, HyperEVM and the Hyperliquid API; owners read again 2026-11-25](figures/vault-permissions.svg)

AlphaGrowth's Safes, 3 of 8, govern everything since 2026-11-25. Each admin Safe change waits 1 day in a timelock, and the
server's keys can move money only inside the strategies and the hedges.

The timelock is a Zodiac Delay module, a contract that holds each queued call for a set time before it can run. Once a
call's day has passed, anyone can run it with `executeNextTx`. Queued calls run strictly one after another. Nothing was
queued on Monad on 2026-12-03.[^relaunch]

| Key or Safe | Address | Where | What it can do |
|---|---|---|---|
| Timelock (Zodiac Delay) | `0x9276695295c90b10f2EDA9c08188e43aB7b05Baf` | Monad and HyperEVM, same address | Sole owner of the admin Safe on both chains. A change queued by the AlphaGrowth Safe runs only after 1 day; queued changes never lapse. |
| AlphaGrowth Safe, HyperEVM | `0xbc0f1A815242dF0EdcdFf5e08bb5825f6850b31f` | HyperEVM, 3 of 8 | The Monad AlphaGrowth Safe's 8 signers. Queues admin Safe changes on HyperEVM through the timelock. |
| Admin Safe | `0xC94dd8e928D681bd85BeB94a8729709d189cCF9D` | Monad and HyperEVM, owned by the timelock | Upgrade every contract, change settings and the 10% performance fee, halt, emergency withdraw, open or retire pools, own both hedge Safes. |
| Freeze module | `0x6c3A2bE9c75b5ed1b8144EB970Bcd35A52F93D4d` | on the admin Safe | Lets the guardian key halt a vault at once, without the timelock. |
| Executor, Delta One | `0xC95F60fdE77ECEBf9DED1228A939ac8eDB2671D3` | server env | Supply, borrow, repay, swap, bridge, pay leavers, run the exit and stable desks, move hedge margin and trade through the Roles module. |
| Executor, Delta Neutral | `0xF3206EfC847386E66043459832eDb74998C63669` | server env | Same, for its own vault. |
| Oracle, Delta One | `0x77d550f9C11AAFC69Cb7651d7B2E405BE43Eb0B9` | server env | Publishes the share price, within the deviation budget. |
| Oracle, Delta Neutral | `0x2ECF679c2DF38a758F365f1EEc7CD090567FD5e7` | server env | Same, for its own vault. |
| Guardian | `0x868736358fA307d70b359BcaB2e92e6A7ED0734C` | server env | Pause and unpause both vaults, halt through the freeze module, top up gas. |
| Digester keeper | `0xEE51d642304f8F0b272Fc79cf851CE76ee24c3A7` | server env | Owns digester router v2 `0xE1fe1Ea6677Ea56eEFD381045AAcf86D541C3776` (fills orders, gains go to the vault; runs the shMON arbitrage, gains go to the desk); keeper of the two exit bid pools. |
| dev deployer | `0x501107fe590c8F9b81c00b81867fD19e0d9c0253` | deploy key | Deployed the Euler cluster. Lent the 929.88 WMON float. |
| AlphaGrowth Euler Safe | `0x4f894Bfc9481110278C356adE1473eBe2127Fd3C` | Monad, 3 of 8 | Governs the Euler cluster since 2026-11-24, its four vaults and its router: prices, caps, loan lines, at once. Receives 10% of the cluster's interest. Queues admin Safe changes on Monad through the timelock. |
| Hedge Safe, Delta One | `0x704f20644035b5fA822cC920a25C99F97BF7C6ed` | HyperEVM / HyperCore, 1 of 1 | The vault's Hyperliquid account. Owner: the admin Safe. Roles module `0x0253…0Cba` lets the executor move margin and trade. |
| Hedge Safe, Delta Neutral | `0x213a4C29c42Bb956c34064750b689baB313561C3` | HyperEVM / HyperCore, 1 of 1 | Same. Roles module `0x0Aa4…9028`. |
| API wallets | `0x1dE4…8435`, `0xeb12…142C` | off the server, approved on Hyperliquid to Jan 2027 | Trading only, on the hedge accounts. Not on the server; the bot signs through the Roles module instead. |
| ushMON v4 operators | the two exit desks, on vault `0xa753E24B0986567EDAd75f784664Ec11336f8C5e` | contracts | The only addresses that can get ushMON shares or start an unstake; each desk's unstakes and WMON stay on its own ledger. |

## Changes waiting on the signers

The AlphaGrowth signers sign these Safe files, in this order, before the vaults relaunch. Each change needs 3 of the 8
signers. A call that cannot run yet holds up every call queued after it. None was signed on 2026-12-03.[^relaunch]
1. `deposit-cap-25k.json` cuts each vault's deposit cap from 84,000,000 shMON to 1,736,000 shMON, about $25,000. Both
   calls go through the timelock.
2. `pay-in-parts-upgrade.json` upgrades both vaults to pay leavers in pieces ([above](#paying-a-leaver-in-pieces)). Its
   six calls go through the timelock.
3. `ushmon5-1-approve-and-move.json` moves both exit desks onto ushMON v5 ([04-ushmon.md](04-ushmon.md#ushmon-v5-waiting-on-the-signers)).
4. `ushmon5-2-retire-old.json` stops the WMON vault lending against the old ushMON, after both desks have moved.
5. `hyperevm-1-add-signers.json` adds the 2 missing signers to the AlphaGrowth Safe's copy on HyperEVM, at
   `0x4f894Bfc9481110278C356adE1473eBe2127Fd3C`. It has 6 of the 8 today.
6. `hyperevm-2-move-timelock.json` gives control of the HyperEVM timelock to that Safe, and removes the old Safe
   `0xbc0f1A815242dF0EdcdFf5e08bb5825f6850b31f`. It goes through the timelock.

One day after file 2 is queued, anyone runs its six calls. Then `runtime.piecePayout` is turned on in both production
configs. Production ships after a live withdrawal test on the test server.

## Where it runs

One server, `3.211.84.65`, runs 12 containers for monad.structures.gg (`docker ps`, 2026-11-20):
* one bot per vault, the NAV oracle and the monitor
* the digester keeper, the funding feed and the research refresh
* the API, the website, Caddy, the RPC meter and MongoDB

Caddy also serves `admin.structures.gg`, the live revenue page, behind a password ([12-revenue-flows.md](12-revenue-flows.md)).
Production is built on the server from `/opt/alphastructures/src`, never from a developer machine.

Monad reads go through Alchemy, with dRPC as the backup. HyperEVM reads work the same way since 2026-12-01. Alchemy is
over its monthly limit, so reads run on dRPC today.

## Warnings

Each warning on the site is a live check of the vault's state, with no timers. The site's vault list no longer shows a
box of open warnings. The AlphaGrowth Telegram bot `ag_curation_bot`, run by the curation-watch service, reads both
sites' public overview every 60 seconds. It messages the operator when a warning opens and again when it clears. These
changes run on the test server since 2026-12-02. Text-message alerts are not built.[^alerts]

## The Chainlink CRE copy of the bot

Chainlink CRE is Chainlink's service that runs a program on Chainlink's own nodes. A CRE copy of the bot runs the bot's
own code, with the NAV oracle and the monitor in the same run. It fits Chainlink's limit of 15 web requests a run: a
payout run makes 13 and a normal run makes 10. The team ruled on 2026-11-27 that it becomes the vaults' main operator
once Chainlink turns it on.[^cre]

It runs nowhere today. Its Safe files, `cre-monad-rights.json` and `cre-hyperevm-rights.json`, give it the rights the
bots hold now. They wait until Chainlink turns CRE on for the account.

[^repo]: [alphagrowth/alphastructures](https://github.com/alphagrowth/alphastructures) at HEAD `16793c0` plus the working tree of 2026-12-03; the system's own guide is `AGENTS.md`, the design docs are under `docs/`.
[^arch]: `docs/Alpha_Structures_Architecture.md:5,314-324`; no fixed loop count (`Architecture.md:324`).
[^target]: `services/rebalancingBot/src/policy/worstFallPolicy.ts`: the lowest of liquidation × (1 − worst fall), 95% of liquidation, and 2 points under 45%; the last binds. Lines from the `risk` and `runtime.worstFall` blocks of both production configs.
[^hedge]: `docs/Alpha_Structures_Threat_Model.md:166`; delta is `getRestingDeltaBps()` in `StrategyControllerSettings` 1.16, which has no setter for it.
[^lenders]: `CLAUDE.md:32`, `Architecture.md:10-11,29`. Lines read on chain 2026-11-18: Neverland `getConfiguration(shMON)` 6500/7000; Euler USDC and USDT0 vaults `LTVFull(shMON vault)` 7900/8000.
[^kink]: `services/rebalancingBot/src/lenders.ts:128-166`.
[^nav]: `docs/Alpha_Structures_System_Overview.md:127-138`; idle cadence in `CLAUDE.md`; `runtime.nav` in both production configs: `publishDeviationBps` 100, `heartbeatMs` 1800000, `idleHeartbeatMs` 7200000.
[^batch]: `System_Overview.md:77,140`; `redeemBatchDurationSec` 300 in both configs; exit fee in `contracts/core/WithdrawalHandler.sol:34-35,283`, setter 523-527, set by the admin Safe in `custody/release-mm-143.ts:41,137`; `getExitFeeBps()` 30 on both handlers at block 123,387,135.
[^configs]: `deploy/configs/production/shmon-neverland-usdc-hl.json` and `-d0.json`: `neverland-market`, `euler-market`, `shmonad-stake`, `across-bridge`, `uniswap-swap`, `curve-swap`, `stable-desk`, `shmonad-exit`. Manifests in `deploy/deployments/production/` also carry a `kyberswap` proxy. `totalAssets()` read on both vaults 2026-12-03.
[^modes]: `packages/shared/src/modes.ts`: `MODE_FLOWS` and `SystemMode.TooSmallToHedge`; the hedge line in `services/rebalancingBot/src/policy/worstFallPolicy.ts` (`hedgeLineUsd`).
[^steps]: `packages/shared/src/state/withdrawalFlow.ts` (steps `repaying`, `usdcHome`, `shmonBought`); the stops from Hyperliquid in `packages/shared/src/state/marginTransit.ts` (`perp`, `spot`, `safe`, `bridge`).
[^pieces]: `custody/safe-payloads/relaunch.md` item 2 and `pay-in-parts-upgrade.json`; the bot's switch in `services/rebalancingBot/src/deps.ts:55`; the cut of a leaver's share of the short in `services/rebalancingBot/src/planner/hedge.ts` (`owedHedgeTargetBase`); the simulator in `services/rebalancingBot/test/planner/payoutRules.sim.ts`; the test list in `docs/Test_Coverage.md`.
[^relaunch]: `custody/safe-payloads/relaunch.md`; the timelock is the Zodiac Delay `0x9276695295c90b10f2EDA9c08188e43aB7b05Baf`, queued by the AlphaGrowth Safe `0x4f894Bfc9481110278C356adE1473eBe2127Fd3C`.
[^alerts]: `docs/Test_Coverage.md` (the Telegram watcher, `curation-watch`).
[^cre]: `services/creBackup/README.md`; `custody/safe-payloads/cre-monad-rights.json` and `cre-hyperevm-rights.json`.

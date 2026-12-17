# 9. Current state and what is next

Read on chain and on the server on 2026-12-03 at about 00:30 CST, block 127,507,635.

## Read again 2026-12-17

Read on chain at block 131,623,346, 09:51 CST, for the structures.alphagrowth.io docs. What differs from the table below:

- **No lending against ushMON.** The WMON vault's loan line is 0% against ushMON v4 `0xa753…8C5e` and 0% against v5
  `0x0625…Db08` (`LTVBorrow` and `LTVLiquidation` both 0). So the desks' EulerSwap pools cannot borrow to pay a seller,
  and the site's Monad swap card shows "The exit desks can't buy right now". The pools still answer `getAssets` and
  `getReserves` at the same addresses.
- **The Delta One desk's loan is repaid.** The WMON vault holds 945.9 WMON of cash and 0 WMON lent. The desks still hold
  their ushMON v4 shares, 610.9 (Delta One) and 49.3 (Delta Neutral); v5 is empty.
- **The vaults grew.** Delta One holds 8,766.8 shMON over 7,247.7 shares, 1.2096 shMON a share; Delta Neutral holds 976.6
  shMON over 620.0 shares, 1.5752 shMON a share. Both read `getEntryStatus` Open.
- **Nothing in the signers' list has landed.** Vault 1.12.0, controller 1.16.0, settings 1.16.0, handler 1.11.0, desk
  1.10.0 and stable desk 1.3.0 are unchanged; the deposit cap is still 84,000,000 shMON; the performance fee reads 10% to
  the admin Safe. The timelock reads `queueNonce` 14 and `txNonce` 0: 14 calls queued, none run.
- **The site sells shMON through a router.** `0x7D846A937E4b0846456Cc7A0Fd3DceF2DddBac98`, the usUSDrf repo's
  `ExitRouter` on Monad since 2026-12-14, sends a sale to whichever desk pool pays most.
- **Prices.** Chainlink reads MON at $0.00749 and the shMON/MON rate at 1.6671; shMonad's own rate is 1.6674 and its
  instant exit fee reads 0.8485%.

## Live today

| Part | State |
|---|---|
| Strategy vaults | Two vaults run in production. The USDT0 pair folded into the USDC pair on 2026-11-13, and each vault's stable desk carries USDC or USDT0 debt, whichever is cheaper. Delta One holds 2,941 shMON, about $43. Delta Neutral holds 5,329 shMON, about $77. Each still takes up to 84,000,000 shMON, about $1.2M. They run Vault 1.12.0, controller 1.16.0, settings 1.16.0 and withdrawal handler 1.11.0. Addresses are in [10-references.md](10-references.md). |
| Leavers | No leavers are waiting. |
| Prices | Chainlink reads shMON at about $0.0145 and MON at about $0.0089. |
| Exit desks | Both run 1.10.0. Each borrows only from the cluster's WMON vault, against its ushMON. |
| ushMON | One vault for both desks, `0xa753E24B0986567EDAd75f784664Ec11336f8C5e`. Only the desks hold shares: 610.9 for Delta One's desk and 49.3 for Delta Neutral's. |
| EulerSwap pools | Delta One `0x56aE…28A8` and Delta Neutral `0x1924…e8a8`. Each buys shMON at shMonad's rate less 0.30% and refuses WMON. |
| Euler cluster | Four vaults. Since 2026-11-24 the AlphaGrowth Euler Safe `0x4f894Bfc9481110278C356adE1473eBe2127Fd3C` governs them and their price router; 3 of its 8 signers must sign each change. The dev deployer key is the WMON vault's only lender, with about 933.8 WMON. The Delta One desk has borrowed 933.7 WMON of it against 610.9 ushMON. So about 0.08 WMON is left, and no one can borrow WMON today. The USDC and USDT0 vaults have no lenders. |
| Server | `3.211.84.65` runs 14 containers for `monad.structures.gg`. Two of them are request counters, `monad-rpc` and `hyperevm-rpc`: each sends a chain read to Alchemy first and to dRPC as the backup. Alchemy is over its monthly limit, so reads run on dRPC today. The two bots run image `owedcut-20261201`. |

## Shipped from 2026-11-18 to 2026-11-20

- **ushMON v4.** The WMON behind a share moves with it, so a liquidator can redeem what it seizes.
- **The emergency sale.** At a 65% loan the bot sells WMON within 2% of the oracle, borrowing and selling in one
  transaction.
- **The deposit cap.** 84M shMON on each vault.
- **New loan lines.** The short's profit repays the loan over 55%, the unwind starts at 60% and stops at 52.5%, and
  margin may be borrowed up to 55%. Euler's lines match, scaled to its 80% liquidation line.
- **Deposits during a pause.** A paused vault still takes deposits and adds them to the lender as collateral. Borrowing
  stays blocked.
- **Maker orders on Hyperliquid.** The bot grows the short with a resting order one tick above mid.
- **The 58% band sale is gone.** It sold shMON ahead of the 60% unwind.

## Shipped from 2026-11-21 to 2026-12-03

- **A backup for chain reads.** Since 2026-11-23 Monad reads go to Alchemy first and dRPC second. HyperEVM reads do the
  same since 2026-12-01.
- **The timelock.** A timelock is a contract that holds each change for a set time before anyone can run it. Since
  2026-11-25 the Monad admin Safe `0xC94dd8e928D681bd85BeB94a8729709d189cCF9D` acts only through the Zodiac Delay
  timelock `0x9276695295c90b10f2EDA9c08188e43aB7b05Baf`. The AlphaGrowth Safe queues each change, and it lands one day
  later. Anyone can then run it. The guardian's freeze still acts at once.
- **The exit fixes of 2026-11-30 and 2026-12-01.** One holder left the Delta Neutral vault in two halves, and both exits
  hit bugs. The fixes shipped on 2026-12-01. Since 08:16 CST that day, the Delta Neutral bot cuts a leaver's share of
  the short when he asks to leave. This step comes out when the pay-in-pieces upgrade below lands.
- **On the test server since 2026-12-02.** Each withdrawal records its step: loan repaying, USDC home, shMON bought.
  Money coming home from Hyperliquid records each stop: the short's account, spot, the hedge Safe and the bridge. The
  price service counts every stop. Each bot mode runs only its own flow, and a vault too small to hedge has its own
  mode. Each warning is a live check with no timers. The open-warnings box is gone from the site's vault list.
- **Warnings to Telegram.** The AlphaGrowth Telegram bot `@ag_curation_bot`, run by the curation-watch service, reads
  both sites' public overview every 60 seconds. It messages Root when a warning opens and when it clears. SMS is not
  built.
- **The test pass of 2026-12-02.** `docs/Test_Coverage.md` in alphastructures lists every test.

## Waiting on the signers

Every file below needs 3 of the 8 AlphaGrowth signers. A call sent through the timelock lands one day after it is
queued. The timelock runs queued calls strictly in order, so a call that cannot run yet holds up every call behind it.
Nothing was queued on 2026-12-03. The files are listed in `custody/safe-payloads/relaunch.md`. They are signed in this
order.

1. **A $25,000 deposit cap.** `deposit-cap-25k.json` cuts each vault's cap from 84,000,000 to 1,736,000 shMON, about
   $25,000.
2. **Paying a leaver in pieces.** `pay-in-parts-upgrade.json` makes six timelock calls. For each vault, the withdrawal
   handler moves to 1.13.0 and the controller to 1.18.0. Then the handler is pointed at Chainlink's shMON/MON rate feed
   and its MON/USD feed. Both implementations were deployed on 2026-12-03.
3. **ushMON v5.** `ushmon5-1-approve-and-move.json` moves both exit desks onto ushMON v5, deployed 2026-11-27, and opens
   each desk's EulerSwap pool. Each desk moves only once it owes no WMON.
4. **Retiring the old ushMON.** `ushmon5-2-retire-old.json` stops the WMON vault lending against the old ushMON. It is
   signed after both desks have moved.
5. **HyperEVM signers.** `hyperevm-1-add-signers.json` adds the 2 missing signers to the AlphaGrowth Safe
   `0x4f894Bfc9481110278C356adE1473eBe2127Fd3C` on HyperEVM. Today it has 6 of the 8.
6. **The HyperEVM timelock.** `hyperevm-2-move-timelock.json` gives the HyperEVM timelock to that Safe. It removes the
   old Safe `0xbc0f1A815242dF0EdcdFf5e08bb5825f6850b31f`. It is signed after file 5.

**How paying in pieces works.** A leaver is paid in shMON, never in stablecoin. The stablecoin only repays the vault's
loan. Each piece is $5,000, and the last piece is whatever is left. On Delta Neutral a piece pays the shares' dollar
value, turned into shMON at Chainlink's shMON price at that moment. So the leaver keeps his dollars while he waits. On
Delta One a piece pays the posted share price. If either feed is more than 36 hours old, pieces wait. The whole-batch
payout still works then.

Root ruled on 2026-12-02 that the bot pays first and cuts the short after:

- The bot frees one piece of shMON from the lender, within the loan's room under the 60% line, and pays it.
- The next cycle it cuts the short by that piece. It brings the freed margin home from Hyperliquid and repays the loan.
- With no room under the line, it cuts the short first. It brings the cash home and repays, then frees and pays.
- When margin is tight, it cuts the short one piece at a time. It never tops up margin during a payout.
- The hedge is never off by more than one piece.

Measured on the test server and in the simulator:

- Paid in $5,000 pieces, a whole exit costs about 0.025% in fees. Hyperliquid charges $1 per trip home, and Curve sales cost 0.024% up to
  $1,000.
- A trip home from Hyperliquid takes 46 to 83 seconds. Bot steps run about 34 seconds apart.
- The payout simulator paid all 42 exits from $6,000 to $300,000. The hedge was never off by more than one piece.

**After the signing.** One day after file 2 is queued, anyone runs its six calls in order. Then the bot's switch for
pieces, `runtime.piecePayout`, is turned on for both vaults and shipped. Root ruled on 2026-12-02 that production ships
after a live withdrawal test on the test server.

**The Chainlink CRE copy of the bot.** Chainlink CRE is Chainlink's service that runs code on its own nodes. The CRE copy
runs the bot's own code, and it acts only when the bot has been silent for about 75 seconds. It fits Chainlink's limit
of 15 web requests a run: a payout run uses 13 and a normal run 10. It runs nowhere until Chainlink turns CRE on for the
account. Its rights files, `cre-monad-rights.json` and `cre-hyperevm-rights.json`, wait until then.

## Open decisions

**How much capital to beat shMonad's instant exit.** On price the desks match it: they pay the rate less 0.30%, and the
instant exit cost about 0.30% up to $25,000 when measured on 2026-12-02. On capacity, the instant exit can usually pay
about 3M MON at once, and its pool holds up to 6.5M. To match it, at $0.0089 per MON:

| To match | WMON from lenders | shMON cushion, both desks | Total |
|---|---|---|---|
| What it can usually pay at once, 3M MON | 3.3M WMON, about $29k | 216k MON, about $1.9k | about $31k |
| Its full pool target, 6.5M MON | 7.2M WMON, about $64k | 470k MON, about $4.2k | about $68k |

- The WMON is sized 10% over the payout, so borrowing stays at 30% a year instead of 50%.
- Our capacity comes back each day as the unstakes finish. The instant exit's pool refills at about 1,300 MON an hour.
- Still open: who lends the WMON, and whether the cushion comes from the vaults' own shMON or new MON.

## Known risks

- **No WMON to lend today.** While the WMON vault is fully borrowed, the desk cannot borrow to fill a sale. The exit
  desk's paused-sale fork test passed 4 of its 8 cases on 2026-12-02 for this reason.
- **shMonad freezes.** If shMonad stops unstaking, parked shMON cannot become WMON, and the WMON loan runs until it
  reopens.
- **The cushion.** A pool sale borrows 99.7% of its value against collateral lent at 93%. About 7.2% of a day's buys
  must already be parked, or the pool stops buying.
- **Shared ushMON.** Shares are priced over one pot, so a desk holding shMON earns a little of the yield the other
  desk's unstaking MON forgoes, about 0.03% a day on the unstaking part.
- **Liquidators wait a day.** If shMonad's rate drops about 2%, for example from slashing, a desk's loan passes 95% of
  its ushMON and anyone can liquidate it. The liquidator's ushMON pays out only when the unstake finishes, a day later.
  At a 5% drop, lenders start to lose money: 0.9% of the loan in the fork test. See [11-ltv-study.md](11-ltv-study.md).
- **One read provider today.** The bots and the oracle read through dRPC alone while Alchemy is over its monthly limit.

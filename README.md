# OKX Spot Fees Explained: What Are the Maker and Taker Rates? How Do VIP Tiers Work? How Can You Pay Less Per Trade? (With a 20% Fee Rebate Walkthrough)

If you've been trading crypto for any length of time, you already know that fees are the silent killer of returns. A single trade feels cheap — a few dollars here, a few cents there. But run a couple trades a day for a year and the bill quietly climbs into five figures. That's why understanding **OKX spot fees** before you start trading matters more than most people think.

This guide breaks down everything: the base maker and taker rates, how the VIP tier ladder works, what you actually pay at different trading volumes, and — most importantly — practical ways to cut your costs on every single trade. We'll also walk through a 20% fee rebate method that stacks on top of whatever tier you land in.

## OKX Spot Fees: The Baseline Numbers

Let's start with what most traders actually see when they create an account. For a regular user — someone who hasn't yet qualified for VIP status — OKX charges the following on spot trades:

| Order Type | Fee Rate |

|---|---|

| Maker (limit order that sits on the book) | 0.08% |

| Taker (market order or immediate fill) | 0.10% |

That 0.08% maker rate is worth pausing on. Many major exchanges still charge 0.10% as their standard maker fee, so OKX undercuts the industry baseline right out of the gate. The taker rate of 0.10% sits at the industry average — not the cheapest, not the most expensive.

Here's how the math works in practice. Say you're trading BTC/USDT and the current price of Bitcoin is $100,000. You place a market buy order for 0.1 BTC ($10,000 worth). Because your order fills immediately against the existing order book, you're the taker. The fee is 0.10% × 0.1 BTC = 0.0001 BTC, which is roughly $10. You receive 0.0999 BTC after the fee is deducted.

Now imagine you place a limit buy order at $99,500 that sits in the book until someone sells into it. You're now the maker. The fee drops to 0.08% × 0.1 BTC = 0.00008 BTC, or about $8. You save $2 on a single $10,000 trade. Multiply that across hundreds of trades and the difference becomes real money.

The fee calculation formula for spot is straightforward:

$$\text{Trading Fee} = \text{Fee Rate} \times \text{Amount of crypto bought or sold when order is filled}$$

For spot markets, OKX charges fees in the base currency. If you trade BTC/USDT, fees are charged in BTC. If you trade USDT/BTC, fees are charged in USDT.

## Maker vs Taker: The Split That Defines Your Cost

The maker-taker distinction isn't just OKX being clever — it's how nearly every major exchange structures pricing, and understanding it is the single most effective way to reduce what you pay.

**A maker order** is any limit order that enters the order book and waits to be filled. You're "making" liquidity by adding a resting order that other traders can match against. Exchanges reward this behavior with lower fees because deep order books mean tighter spreads and better prices for everyone.

**A taker order** is any order that fills immediately against existing orders on the book. Market orders are always taker orders. Limit orders can also be taker orders if they match instantly with a resting order — for example, if the lowest ask is $100,000 and you place a limit buy at $100,000, it fills immediately and you pay the taker fee.

The key insight: fees depend on **how your order executes**, not what order type you selected. A limit order that sits on the book and gets filled later is a maker trade. A limit order that matches immediately is a taker trade. This is why many cost-conscious traders default to limit orders placed slightly away from the current market price — it maximizes the chance of being classified as a maker.

On OKX, the gap between maker and taker fees is 0.02 percentage points at the regular tier. That might sound small, but it represents a 20% reduction in fees every time you fill as a maker instead of a taker. For active traders, this is the lowest-hanging fruit for cost reduction.

## The Full Fee Tier Schedule: From Regular User to VIP 9

OKX doesn't just charge everyone the same flat rate. The platform uses a tiered system where your fee level is determined by two factors: your 30-day trading volume and your total asset balance on the platform. The system recalculates your tier daily at 00:00 UTC+8 and updates fee levels between 04:00 and 06:00 UTC+8.

You qualify for VIP status if you meet **either** of these conditions:

- Maintain account assets of $100,000 USD or more

- Reach a total trading volume of $1,000,000 USD or more in the past 30 days

Once you're in the VIP system, there are nine tiers, each with progressively lower fees. The highest tiers even offer **negative maker fees** — meaning OKX pays you to provide liquidity.

Here's the complete tier breakdown based on OKX's official fee schedule:

| Tier | Assets (USD) | OR 30-Day Volume (USD) | Spot Maker Fee | Spot Taker Fee | 24h Withdrawal Limit |

|---|---|---|---|---|---|

| **Regular** | < $100,001 | < $100,001 | 0.08% | 0.10% | $24,000,000 |

| **VIP 1** | $100,001 – $200,000 | $100,001 – $250,000 | 0.075% | 0.095% | $24,000,000 |

| **VIP 2** | $200,001 – $2,000,000 | $250,001 – $500,000 | 0.0675% | 0.0800% | $32,000,000 |

| **VIP 3** | $2,000,001 – $5,000,000 | $500,001 – $1,000,000 | 0.0600% | 0.0700% | $40,000,000 |

| **VIP 4** | $5,000,001 – $20,000,000 | $1,000,001 – $2,500,000 | 0.0500% | 0.0450% | $48,000,000 |

| **VIP 5** | $20,000,001 – $50,000,000 | $2,500,001 – $5,000,000 | 0.0400% | 0.0400% | $60,000,000 |

| **VIP 6** | $50,000,001 – $100,000,000 | $5,000,001 – $50,000,000 | 0.0200% | 0.0300% | $72,000,000 |

| **VIP 7** | $100,000,001 – $250,000,000 | $50,000,001 – $75,000,000 | 0.0000% | 0.0200% | $80,000,000 |

| **VIP 8** | $250,000,001 – $500,000,000 | $75,000,001 – $125,000,000 | -0.0050% | 0.0175% | $80,000,000 |

| **VIP 9** | $500,000,001+ | $125,000,001+ | -0.0075% | 0.0175% | $80,000,000 |

A few things worth highlighting:

**The highest tier pays you to trade.** At VIP 8 and VIP 9, the maker fee goes negative. That means when you place a limit order that adds liquidity to the book, OKX actually rebates you a small percentage of the trade value. The taker fee at these levels drops to 0.0175% — a fraction of what regular users pay.

**Volume and assets are evaluated separately, and you get the best of both.** If your 30-day spot trading volume qualifies you for VIP 3 but your asset balance qualifies you for VIP 5, you automatically receive VIP 5 benefits across all markets. This "best of both worlds" rule means you don't need to optimize both metrics simultaneously — hitting either one is enough.

**Tiers are dynamic, not permanent.** Your tier is recalculated every single day based on your trailing 30-day activity. If your trading volume drops, you can slide back down to a lower tier with higher fees. There's no "once a VIP, always a VIP" — you need to maintain the activity level to keep your status.

> 👉 [Start trading on OKX and begin climbing fee tiers](https://okx.com/join/CASH20)

## How to Actually Lower Your OKX Spot Fees

Knowing the fee structure is one thing. Actually reducing what you pay is another. There are four practical levers you can pull, and they all stack on top of each other.

**Lever 1: Trade as a maker whenever possible.**

This is the simplest and most immediate cost reduction. Every time you place a limit order that rests on the book instead of hitting the market immediately, you pay the maker rate instead of the taker rate. On spot, that's the difference between 0.08% and 0.10% — a 20% fee reduction with zero volume requirements and zero account changes. If your trading strategy can tolerate waiting for fills instead of needing instant execution, this alone saves meaningful money over time.

**Lever 2: Build volume to climb VIP tiers.**

The VIP system rewards consistent trading activity. If you're already doing significant volume, you may be closer to a tier upgrade than you realize. Check your current 30-day volume in your account under Assets > My Trading Fees. If you're near a threshold, it can be worth consolidating your trading on OKX rather than spreading it across multiple exchanges — concentrating volume on one platform gets you to higher tiers faster.

**Lever 3: Maintain asset balances on the platform.**

Since VIP qualification works on an "either/or" basis between volume and assets, keeping a substantial balance on OKX can qualify you for VIP status even if your trading volume is moderate. Assets in your spot, margin, futures, funding, and finance accounts all count toward the snapshot taken at 16:00 UTC daily. Note that assets borrowed for leverage or loans are excluded from the calculation.

**Lever 4: Use a referral code for ongoing fee rebates.**

This is the lever that works from your very first trade, regardless of volume or account size. By signing up with the invitation code **CASH20**, you receive a 20% commission rebate on your trading fees — meaning 20% of every fee you pay comes back to you. This stacks on top of whatever VIP tier you're in. We'll walk through exactly how this works in the next section.

## The CASH20 Rebate: 20% Back on Every Trade

Here's where things get interesting for anyone who hasn't signed up yet. OKX has a referral program where affiliates earn commission from the trading fees of users they invite. The CASH20 invitation code is structured so that **you, the new user, receive 20% of that commission back** as an ongoing rebate on your own trading fees.

This isn't a one-time bonus or a mystery box with a random small amount inside. It's a permanent, ongoing rebate that applies to every trade you make for as long as the referral relationship is active.

**How the math works:**

Let's say you trade $100,000 in spot volume in a month using mostly taker orders. At the regular taker rate of 0.10%, your base fee is $100. With the 20% rebate from CASH20, $20 comes back to you. Every month. Automatically.

If you're trading as a maker at 0.08%, the fee on $100,000 volume is $80, and you get $16 back.

Now scale this up. A trader doing $1 million in monthly spot volume at taker rates pays about $1,000 in fees. The CASH20 rebate returns $200 of that. Over a year, that's $2,400 returned — money that simply doesn't exist if you sign up without a referral code.

The rebate applies across spot, futures, options, and margin trading. It stacks with VIP tier discounts. If you climb to VIP 3 and your taker fee drops to 0.0700%, the 20% rebate applies to that already-reduced fee. The two benefits compound rather than compete.

> 👉 [Sign up with code CASH20 and claim your 20% fee rebate](https://okx.com/join/CASH20)

**How to use the CASH20 code:**

1. Click the referral link to go to OKX's registration page — the code CASH20 is pre-filled automatically

2. Create your account with email or phone number

3. Confirm that CASH20 appears in the referral code field during registration

4. Complete identity verification (KYC) — this requires a government-issued ID and takes about 5–10 minutes

5. Deposit funds via crypto transfer or fiat methods

6. Start trading — your 20% rebate activates automatically

There's one critical rule: **the referral code must be entered during registration**. There is no way to add it retroactively to an existing account. If you already have an OKX account that was created without a referral code, you cannot go back and apply CASH20 to it. This is why it matters to use the code from the very beginning.

Beyond the ongoing rebate, new users who sign up with a referral code also unlock OKX's welcome reward track. The advertised headline is up to $10,000 USDT in trading rewards, though reaching the full amount requires institutional-level trading volume. Most casual users will unlock the lower tiers — a mystery box after KYC (typically a few USDT to $50), deposit rewards at certain thresholds, and trading milestone bonuses. These rewards appear in your Rewards Center and need to be claimed actively; they don't auto-deposit.

## OKX Spot Fees vs the Competition

Numbers in isolation don't tell you much. Let's put OKX's spot fees side by side with other major exchanges to see where it actually stands.

| Exchange | Spot Maker Fee | Spot Taker Fee | Notes |

|---|---|---|---|

| **OKX** | 0.08% | 0.10% | Regular user rate; drops with VIP tiers |

| **Binance** | 0.10% | 0.10% | Standard rate; 25% discount if paying with BNB |

| **Bybit** | 0.10% | 0.10% | Base rate; VIP tiers available |

| **Kraken** | 0.16% | 0.26% | Standard rate; Pro tier goes lower |

| **Coinbase** | 0.60% | 1.20% | Simple Trade rates; Advanced Trade is cheaper |

| **MEXC** | 0.00% | 0.05% | Zero maker fees for most pairs |

| **HTX (Huobi)** | 0.20% | 0.20% | Standard rate |

A few takeaways from this comparison:

**OKX has the lowest maker fee among the top-tier global exchanges.** At 0.08%, it undercuts Binance and Bybit's 0.10% standard maker rate. For traders who predominantly use limit orders, this is a genuine cost advantage.

**MEXC is the outlier.** With zero maker fees and 0.05% taker fees, MEXC is cheaper on paper. However, MEXC doesn't match OKX's liquidity depth, derivatives market sophistication, or Web3 ecosystem. For traders who need deep order books on major pairs like BTC/USDT and ETH/USDT, OKX's liquidity advantage can offset the slightly higher fees through better fill prices and lower slippage.

**Coinbase is dramatically more expensive.** If you're coming from Coinbase's Simple Trade interface, moving to OKX is roughly a 6–12x fee reduction. Even Coinbase's Advanced Trade rates (0.60% taker) are six times OKX's regular taker fee.

**With the CASH20 rebate applied, OKX's effective rates drop further.** The 0.08% maker rate becomes an effective 0.064%, and the 0.10% taker rate becomes 0.08%. At that point, OKX is competitive with nearly every major exchange for regular users — and once you hit VIP tiers, the gap widens further in OKX's favor.

> 👉 [Compare for yourself — open an OKX account with the CASH20 rebate](https://okx.com/join/CASH20)

## Beyond Spot: Other Fees You Should Know About

Spot trading fees are the headline number, but they're not the only costs involved in using an exchange. Here's a quick rundown of the other fees that affect your total cost of using OKX.

**Deposit fees: Zero.** OKX does not charge internal deposit fees for crypto or fiat funding. Any costs come from the blockchain network or third-party payment providers, not from OKX itself. This makes it free to move funds onto the platform.

**Withdrawal fees: Variable by asset and network.** Each cryptocurrency has a fixed withdrawal fee that depends on the network you choose. For example, Bitcoin withdrawals cost approximately 0.0004–0.0005 BTC, and USDT withdrawals on the TRC20 network are among the cheapest options. These fees can increase during periods of high network congestion. OKX displays the current withdrawal fee for each asset in the withdrawal panel, so you can check before sending.

**Funding fees (perpetual swaps only):** If you trade perpetual futures, you'll encounter funding rates — periodic payments between longs and shorts that keep the contract price aligned with spot. Funding is not a fee paid to OKX; it's a transfer between traders. It occurs every 8 hours, and the rate fluctuates based on market conditions. If you hold positions overnight, funding costs can exceed your trading fees — so this is worth monitoring if you trade derivatives.

**Convert fees: Built into the spread.** OKX's instant convert feature lets you swap one crypto for another without going through the order book. There's no explicit fee, but the cost is embedded in the spread between the buy and sell price. For small, quick conversions this is convenient, but for larger amounts, using the spot market directly is usually cheaper.

**No hidden account fees.** OKX does not charge inactivity fees, account maintenance fees, or monthly platform charges. Internal transfers between your spot, futures, and funding wallets are also free. This keeps the non-trading cost of holding an account at zero.

## Step-by-Step: Start Trading on OKX With Lower Fees

If you've read this far, you probably want to actually get started. Here's the condensed version of how to set up your account and begin trading with the lowest possible fees from day one.

**Step 1: Register with the CASH20 referral code.**

Go to OKX through the referral link. The invitation code CASH20 will be pre-filled in the registration form. Enter your email or phone number and set a secure password. Confirm that the referral code field shows CASH20 before submitting — if it's blank for any reason, type it in manually.

**Step 2: Complete identity verification.**

OKX requires Advanced KYC to unlock trading and rewards. Upload a government-issued photo ID (passport, driver's license, or national ID) and complete a liveness check. The process typically takes 5–10 minutes and is usually approved quickly.

**Step 3: Deposit funds.**

Fund your account via on-chain crypto transfer or fiat methods like bank transfer. The minimum meaningful deposit to start unlocking welcome bonuses is generally around $50 or equivalent. P2P transactions don't count toward deposit tasks for the bonus program.

**Step 4: Place your first trades.**

Start with limit orders to take advantage of the lower maker fee (0.08% vs 0.10% taker). Pick a high-liquidity pair like BTC/USDT or ETH/USDT for your first trades — the order book depth means tighter spreads and more predictable fills. Every trade you make contributes to your 30-day volume, which determines your fee tier.

**Step 5: Check your Rewards Center.**

After your first trades, navigate to the Rewards Center in the OKX app or web dashboard. This is where your mystery box, deposit bonuses, and trading milestone rewards appear. Claim them actively — unclaimed rewards can expire.

**Step 6: Monitor your fee tier.**

Go to Assets > My Trading Fees to see your current tier and how close you are to the next upgrade. The system updates daily, so check back periodically to track your progress up the VIP ladder.

**Step 7: Enjoy the ongoing 20% rebate.**

Every time you trade, 20% of your fee comes back through the CASH20 referral relationship. This happens automatically — there's nothing to claim or activate after the initial sign-up. The rebate persists as long as the referral relationship remains active.

> 👉 [Get started now — register with CASH20 and claim your rebate](https://okx.com/join/CASH20)

## Common Questions About OKX Spot Fees

**What are OKX spot fees for regular users?**

Regular users pay 0.08% maker and 0.10% taker on spot trades. These are the base rates before any VIP tier discounts or referral rebates are applied.

**How do I check my current fee rate?**

Log in to your account on the OKX website and go to Assets > My Trading Fees. On the mobile app, navigate to Menu > Account Settings > Profile > Trading Fee Tier. You can also see the fee rate for any specific trading pair directly on the trading page in the Order Placement Panel.

**Do OKX fees differ between the app and the website?**

No. The same spot, futures, and withdrawal fees apply uniformly across the desktop platform and the mobile app. Tier discounts and referral rebates also work identically across devices.

**Can I reduce fees without reaching VIP status?**

Yes. Two methods work from your first trade: use limit orders to fill as a maker (0.08% instead of 0.10%), and sign up with a referral code like CASH20 to receive a 20% rebate on every fee you pay. Neither requires any minimum volume.

**Does holding OKB tokens reduce trading fees?**

No. Unlike Binance's BNB discount, OKB cannot be used to offset trading fees on OKX, and holding OKB does not affect your fee tier. VIP status is determined solely by trading volume and asset balance.

**What happens to my tier if my trading volume drops?**

Your tier is recalculated daily based on your trailing 30-day activity. If your volume decreases, you can drop to a lower tier with higher fees. VIP status is not permanent — it requires ongoing activity to maintain.

**Is the CASH20 rebate temporary?**

No. The 20% commission rebate is an ongoing benefit tied to the referral relationship. It persists as long as the relationship remains active and is not a limited-time promotion.

**Can I apply CASH20 to an existing OKX account?**

No. The referral code can only be entered during new account registration. Existing accounts cannot retroactively apply a referral code or claim the associated benefits.

**Are OKX spot fees competitive compared to other exchanges?**

Yes. OKX's 0.08% maker fee is lower than Binance and Bybit's standard 0.10% rate. With the CASH20 rebate applied, the effective rates drop to 0.064% maker and 0.08% taker, making OKX competitive with nearly every major exchange for regular users. VIP tiers push fees even lower, with the highest tiers offering negative maker fees.

**Does OKX charge deposit fees?**

No. OKX does not charge internal deposit fees for crypto or fiat funding. Any costs come from the blockchain network or third-party payment providers.

---

*Cryptocurrency trading involves substantial risk of loss. Trading fees, reward structures, and promotional offers are subject to OKX's terms and conditions and may change. Always verify current rates directly on the OKX platform before making financial decisions.*

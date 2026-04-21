# OKX Sub Account Explained: How to Set Up, Manage, and Actually Benefit from It

If you've been trading on OKX for a while and you're still running everything through one account — different strategies, bots, manual trades, all piled into a single pool — this article is going to feel like a breath of fresh air.

The **OKX sub account** feature is one of those things that sounds minor until you actually start using it. Then you wonder how you lived without it.

---

## What Is an OKX Sub Account, Really?

Let's cut through the jargon first.

An OKX sub account is a secondary account that lives under your main OKX account. Think of it like having multiple wallets inside one app — except each wallet can also trade independently, with its own balance, its own API keys, and its own activity history.

Your main account stays the master. Sub accounts operate under it, but they can have completely separate fund allocations, strategy setups, and trading behaviors.

The key thing that makes this useful: **sub accounts inherit your main account's VIP fee tier**. So if you've worked your way up to better trading fees, every sub account you create gets those same rates. You're not starting from scratch each time.

---

## Why Would You Even Want This?

Here's the honest answer: if you're only doing casual spot trades once in a while, you probably don't need sub accounts.

But if any of these sound like you, sub accounts are worth setting up today:

- **You run multiple trading bots** and want each one isolated so a bad run doesn't eat into your manual trading funds
- **You test different strategies** and want clean performance tracking without cross-contamination
- **You're a professional trader** managing assets for others through OKX's managed trading feature
- **You want tighter risk control** — when withdrawals are disabled on sub accounts (only your main account can withdraw), it adds a meaningful layer of protection against API-based attacks

Even for someone running two simple strategies — say, a DCA bot on BTC and manual altcoin trades — having separate sub accounts means you can actually see how each strategy is performing without mental gymnastics.

👉 [Create your OKX account and start using sub accounts](https://okx.com/join/CASH20)

---

## Two Types of OKX Sub Accounts

OKX offers two distinct sub account types. They serve different purposes, and it's worth knowing which one applies to your situation.

### 1. Standard Sub Account

This is the most common type. You create it, fund it (transfers from main account only), and use it however you like — spot trading, spot leverage, futures contracts, whatever your main account can do.

Key rules:
- **Deposits are allowed** directly into the sub account
- **Withdrawals are not allowed** from sub accounts — all funds must be moved back to the main account first before withdrawal
- The main account can switch into the sub account view and operate it directly
- API keys can be generated per sub account, perfect for bots

This security setup (no direct withdrawals from sub accounts) is actually a smart design. Even if a sub account's API key gets compromised, the attacker can't drain your funds to an external address.

### 2. Managed Trading Sub Account

This one is a bit different. A managed trading sub account allows you to entrust your sub account to a **professional trading team** on OKX.

How it works:
- You (the investor) authorize a specific trading team to manage the sub account
- The trading team can only trade — they cannot withdraw funds
- You get the **lower fee tier** between your own rate and the trading team's rate during the management period
- OKX charges no additional platform fee for this service

This is essentially a copy-trading / fund management structure built directly into OKX's infrastructure. If you've been looking at third-party copy trading platforms and wondering about the fees and safety risks, the native OKX managed sub account might be worth a closer look.

---

## How to Create an OKX Sub Account (Step by Step)

Creating a sub account takes about two minutes once you know where to click.

**On desktop:**

1. Click your profile avatar in the top right corner
2. Select **"Sub-accounts"** from the dropdown
3. Click **"Create sub-account"**
4. Choose your sub account type: Standard or Managed Trading
5. Enter the login ID, password, and account label
6. Hit confirm — done

**On mobile:**

1. Tap the profile icon
2. Go to **Account** > **Sub-accounts**
3. Follow the same creation flow

After creation, your new sub account's fee tier kicks in at **10:00 AM UTC** the following day (after 24:00 UTC+8 on creation day). During the first few hours, it may show a default rate — don't panic, it corrects itself within 24 hours.

To switch between accounts, toggle on the **"Switchable"** option on the sub account page, then use Profile > Switch Account.

---

## OKX Sub Account Limits by VIP Tier

Here's where it gets interesting. The number of sub accounts you can create depends on your **VIP tier**, which is determined by your 30-day trading volume and daily asset balance across all accounts (main + sub accounts combined).

| VIP Tier | 30-Day Volume (USD) | Daily Asset Balance | Max Sub Accounts | Order Rate Limit |
|---|---|---|---|---|
| Regular | Under threshold | Under threshold | 5 | Standard |
| VIP 1 | ≥ $1M | — | 20 | Standard |
| VIP 2 | ≥ $5M | — | 20 | Standard |
| VIP 3 | ≥ $20M | — | 20 | Standard |
| VIP 4 | ≥ $100M | — | 30 | Standard |
| VIP 5+ | ≥ $500M | — | 30 | Enhanced (with high fill ratio) |

> Note: VIP tiers can also be reached through daily asset balance thresholds independently of trading volume. OKX updated VIP requirements in November 2025 (requirements were lowered) and again in April 2026.

**The short version**: Regular users get up to 5 sub accounts. VIP 1-3 users get up to 20. VIP 4 and above get up to 30.

For most individual traders and small teams, 5 sub accounts is more than enough. For prop trading firms or multi-strategy operations, the VIP tiers unlock the room you need.

👉 [Register with code CASH20 and start building your OKX setup](https://okx.com/join/CASH20)

---

## Fee Structure: How Sub Accounts Inherit Your Main Account's Tier

This is one of the most practically important parts of the sub account system, and it's worth understanding clearly.

**OKX calculates your fee tier based on:**
- Your **30-day trading volume** (summed across all accounts — main + all sub accounts)
- Your **daily average asset balance** (also summed across all accounts)

The fee tier determined for your main account is then **applied to all sub accounts**. This means:

- If your main account is VIP 2, every sub account you create trades at VIP 2 rates
- If you're a regular user trading at standard rates, all your sub accounts also trade at standard rates
- Your combined volume across all accounts helps you reach higher tiers faster

For **managed trading sub accounts**, the fee is slightly different: you get whichever is lower — your own fee tier, or the trading team's fee tier. This can actually result in better rates than you'd get on your own, depending on the team you partner with.

---

## Managing Sub Accounts: Transfers, APIs, and Daily Operations

Once you've got sub accounts running, here's how day-to-day management works.

### Fund Transfers

Internal transfers between your main account and sub accounts are free and instant. You can move funds through:
- **Profile > Assets > Transfer**
- Select "Between accounts" and choose source/destination

You can also transfer between sub accounts directly (sub account A to sub account B), which is useful when rebalancing across strategies.

Remember: **no external withdrawals from sub accounts**. All crypto must come back to the main account first.

### API Keys Per Sub Account

Each sub account can have its own set of API keys. This is huge for bot traders. Instead of running all your bots under one API key (where one bad actor compromises everything), you isolate each bot to its own sub account with its own key.

If you need to revoke a bot's access, you kill that sub account's API key — the other bots keep running unaffected.

### Order Rate Limits

Standard sub accounts have a limit of **1,000 order requests per 2 seconds**. For VIP 5+ users with a high trade fill ratio, enhanced rate limits are available — useful for high-frequency strategies.

---

## Real Use Cases: Who Benefits Most from OKX Sub Accounts

Let's talk practical scenarios, not theory.

**Scenario 1: The Bot Trader**
You're running three different bots — a grid bot on ETH/USDT, a DCA bot on BTC, and an experimental momentum strategy. Putting all three in one account means you can't tell which strategy is profitable. Sub accounts solve this instantly.

**Scenario 2: The Risk-Conscious Trader**
You want to keep most of your crypto holdings in your main account while only exposing a portion to active trading. Create a sub account, fund it with your "trading budget," and let it run. Even if the sub account API gets compromised, your main holdings are untouchable from the outside.

**Scenario 3: The Team Operation**
You're managing trades for others, or you have a team where different members handle different asset classes. Separate sub accounts mean separate accountability, clean audit trails, and no mixing of funds.

**Scenario 4: Strategy Testing**
Before committing real capital to a new strategy, you want a clean environment to test it. Create a sub account, fund it with a small test amount, run the strategy, and measure results — completely isolated from your main performance metrics.

---

## Getting Started with OKX: The Referral Code Advantage

If you're new to OKX and this article has you interested in setting up sub accounts, there's a straightforward way to reduce your trading costs from day one.

When registering with invitation code **CASH20**, you get a **20% rebate on trading fees**, applied daily to your funding account as USDT. This isn't a one-time discount — it's an ongoing cashback on every trade you make.

For someone actively trading across multiple sub accounts, this adds up fast. Sub accounts inherit your main account's fee tier, so the rebate effectively applies to all your trading activity across your entire account structure.

New users also get access to welcome bonuses including up to $10,000 USDT in sign-up rewards (subject to deposit and trading requirements within 14 days of registration).

👉 [Join OKX with 20% fee rebate — code CASH20 applied automatically](https://okx.com/join/CASH20)

---

## OKX Sub Account vs Separate OKX Accounts: Which Is Better?

Some traders wonder: why not just create multiple separate OKX accounts instead of using sub accounts?

Here's the practical answer:

| Feature | Sub Accounts | Separate OKX Accounts |
|---|---|---|
| Shared fee tier | ✅ Yes — all share main account's tier | ❌ No — each builds its own tier |
| Combined volume for VIP calculation | ✅ Yes — all volume counts together | ❌ No — volume is split |
| Fund transfer speed | ✅ Instant, free internal transfers | ❌ Requires on-chain withdrawals/deposits |
| Account switching | ✅ One-click switching | ❌ Full login/logout required |
| Security (no withdrawal from sub) | ✅ Built-in protection | ❌ No such protection |
| Compliance risk | ✅ Fully within OKX TOS | ⚠️ Multiple accounts may violate TOS |

The conclusion is pretty clear: sub accounts are almost always better than maintaining separate OKX accounts. The volume aggregation benefit alone — where all your trading volume across every sub account counts toward a single VIP tier — can save significant fees over time.

---

## FAQ: OKX Sub Accounts

**Can I deposit directly to a sub account?**
Yes. Sub accounts have their own deposit addresses. You can send crypto directly to a sub account without going through the main account first.

**Can I withdraw directly from a sub account?**
No. All withdrawals must go through the main account. This is intentional — it's a security feature.

**How long does it take for a new sub account to get my main account's fee tier?**
The fee tier syncs at 10:00 AM UTC on the day after creation. There may be a brief period at standard rates during the first hours.

**Do sub accounts have their own KYC requirements?**
No. Sub accounts are linked to your main account's KYC verification. You don't need to complete separate KYC for each sub account.

**Can I use OKX sub accounts with third-party bots?**
Yes. Sub accounts support API key generation, which is compatible with most third-party trading bots and platforms like Cryptohopper, WunderTrading, and others.

**What happens to sub accounts if I close my main account?**
Sub accounts are permanently linked to the main account. If the main account is closed, all associated sub accounts are also deactivated. Transfer funds out before closing.

**Is there a fee to create sub accounts?**
No. Creating and using standard sub accounts is free. Managed trading sub accounts also carry no additional OKX platform fee.

---

## Final Thoughts

The OKX sub account system is one of those features that's genuinely useful for anyone serious about trading — not just institutional players or prop firms. The ability to separate strategies, protect funds structurally, run bots in isolation, and accumulate volume across all accounts toward better fee tiers is a meaningful operational advantage.

If you're already on OKX, it takes two minutes to set up your first sub account. If you're not on OKX yet, now is a reasonable time to register — especially if you enter the referral code before account creation to lock in the 20% lifetime fee rebate.

👉 [Get started on OKX with invitation code CASH20](https://okx.com/join/CASH20)

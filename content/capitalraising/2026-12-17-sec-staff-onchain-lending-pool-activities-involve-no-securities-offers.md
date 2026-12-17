---
title: 'SEC Staff: Onchain Lending Pool Activities Involve No Securities Offers'
description: Corp Fin's Dec. 16 statement says covered crypto lending pools need no
  Securities Act registration or exemption. The limits matter more than the headline.
date: '2026-12-17'
slug: sec-staff-onchain-lending-pool-activities-involve-no-securities-offers
tags:
- SEC
- crypto
- onchain lending
- Howey
- Corporation Finance
pillar: Practical fundraising playbooks, pitch decks, investor outreach, term sheets,
  due diligence
sources:
- title: 'SEC Division of Corporation Finance: Statement on Onchain Lending Pools
    (Dec. 16, 2026)'
  url: https://www.sec.gov/newsroom/speeches-statements/corpfin-statement-onchain-lending-pools-121626
social: SEC staff say Covered Lending Pool Activities "do not involve the offer and
  sale of securities." The Dec. 16 statement is narrow and not binding. Read the limits
  before relying on it.
---

## What the staff said

On Dec. 16, 2026, the SEC's Division of Corporation Finance published a [Statement on Onchain Lending Pools](https://www.sec.gov/newsroom/speeches-statements/corpfin-statement-onchain-lending-pools-121626). Its core conclusion is that what it calls Covered Lending Pool Activities "do not involve the offer and sale of securities" under Securities Act Section 2(a)(1) or Exchange Act Section 3(a)(10). As a result, participants "do not need to register transactions" with the Commission, or "fall within one of the Securities Act's exemptions from registration."

For anyone who raises or deploys capital, that is a notable sentence. Most fundraising advice starts from the premise that selling an interest in a pool of money needs either a registration statement or an exemption. The staff is saying that, for this narrow structure, neither is needed.

The statement is a staff view only. It says it "represents the views of the staff," is not a Commission rule, regulation or guidance, "has no legal force or effect," and "creates no new or additional obligations."

## What a "Lending Pool" is, in the staff's description

The statement covers permissionless smart-contract pools that lend non-security crypto assets. Each pool typically holds one asset type, and pools are isolated from one another. "Permissionless" means anyone can participate without approval or identity checks.

The mechanics, as described:

- Suppliers deposit assets and receive a pro rata share of the whole pool, either as transferable "Pool Tokens" or as a position-ledger entry that is typically non-transferable.
- Borrowers must repay, post over-collateralized collateral in a different asset, and pay interest in the borrowed asset.
- Interest rates are variable and track utilization. Pools have a target utilization of about 80%, above which rates rise sharply.
- When collateral reaches a liquidation loan-to-value level, liquidation is automatic, and third-party liquidators buy the collateral at a discount.
- If liquidation proceeds fall short, losses fall only on suppliers.
- Withdrawals are usually immediate but can be delayed during liquidity shortages.

For a treasury manager or a founder holding digital assets, this is a description of a lending market with no counterparty to negotiate with and no term sheet. For a securities lawyer, the interesting feature is who bears risk: the statement stresses there is no promisor, no fixed principal and no coupon, and no supplier has a senior claim.

## Why the staff says it is not a security

The analysis runs in two steps.

**Enumerated categories.** The staff says a supplier's pro rata share is a beneficial ownership interest, not a note, debt instrument, option, security future, security-based swap or receipt. Because suppliers bear the pool's losses and nobody owes them a fixed amount, the debt-like labels do not fit.

**The Howey test.** That leaves the question of whether the arrangement is an investment contract: an investment of money in a common enterprise with an expectation of profits from the efforts of others. The staff's conclusions turn on whether anyone supplies "essential managerial efforts."

- In pools built on Non-Privileged Smart Contracts, which are immutable and which no one can change or direct, the statement says "there is no possibility of discretion" in execution. No one provides essential managerial efforts after deployment, so no investment contract is created.
- In pools with Privileged Smart Contracts, which have access controls permitting post-deployment changes, the same conclusion holds if the controls cannot materially affect returns.
- Having the power to materially affect returns is not, by itself, decisive. Courts apply Howey to the facts.

## Where the line sits on control

The practical content of the statement is its list of what counts. Actions that materially affect returns include changing interest-rate parameters, adding or removing eligible assets, changing loan-to-value ratios, changing the share of interest retained, and moving assets to another pool. Actions that likely do not include maintaining or upgrading contracts, fixing bugs, selecting oracles and providing the user interface.

Control can also be arranged. The Pool Provider decides which type of contract to use and who holds privileges, and can delegate them to "Administrators." Owners may renounce control by sending it to a burn address, which the statement describes as permanent. Pools may impose a time lock, typically one to seven days, between announcing and implementing a change. The statement says it does not address how time locks affect the analysis.

That means a team designing a pool has choices that map directly onto the staff's reasoning. A pool whose operators can reset rates or swap collateral types sits in a different position from one that cannot. Administrative, ministerial and technical tasks, along with network effects and oracles, are not essential managerial efforts, according to the statement.

## The limits

Founders and fund managers should read the exclusions as carefully as the conclusion.

- The statement does not cover pools that lend digital securities (tokenized securities) or pools that accept securities or investment-contract assets as collateral.
- It offers no views under the Investment Company Act or the Advisers Act. Those questions go to the Division of Investment Management.
- It applies only to covered pools and to facts matching the description. The staff says its view is not dispositive.
- It does not address marketing or promotion.
- A smart contract is not itself an "issuer" or a "person," the statement says in a footnote, but those who operate or control it could be issuers depending on the facts.
- The statement does not discuss Regulation D or any other specific exemption by name.

The staff also distinguishes crypto yield programs such as BlockFi and TradeStation, where counterparties promise fixed returns. Suppliers to a Lending Pool have no fixed claim on a counterparty. A product that promises a return to depositors would be a different fact pattern from the one described.

## What to watch

Three things will determine how much this statement changes practice.

First, whether outside counsel treat it as comfort for real deployments. A staff statement binds no one, including the Commission, and courts and private plaintiffs are not bound by it either.

Second, how the Division of Investment Management addresses the questions the statement hands off. If a pool or its operators fall under fund or adviser rules, the Securities Act answer does not settle the matter.

Third, how marketing is handled. Because the statement is silent on promotion, a pool that is structurally outside the securities laws can still be described in ways that raise disclosure issues. Founders raising money for a protocol, or telling investors about yield from one, should keep that in mind.

For capital raisers more broadly, the lesson is about structure. The staff's reasoning ties the securities question to what the people behind a product can do after launch, and what the participants are promised. Both are things a team can document and, in this context, design. Questions on the statement can be sent to the Division's Office of Chief Counsel through the web form noted on the page.

This post is information and commentary, not investment or legal advice.

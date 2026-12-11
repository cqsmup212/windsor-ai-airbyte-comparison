# Windsor.ai vs Airbyte: which fits a marketing team, what the $19 plan actually caps, and what "free" self-hosting costs you (full plan comparison)

If you want ad platform data in Looker Studio, Sheets or Power BI and you don't run a warehouse, Windsor.ai is the cheaper route: **$19/month billed annually, $23 month to month**, for 3 data sources and 75 accounts. If you have a data engineer and a warehouse already, Airbyte covers far more ground: **Airbyte Core is free to self-host**, and **Cloud Standard starts at $20/month with 5 credits included**, which Airbyte's pricing page puts at roughly 1 GB of syncing.

Two details move your bill more than those headline prices. Windsor's 75-account ceiling is identical on Basic and Standard, so the jump from $19 to $99 buys data sources, not client accounts. And Airbyte's free tier is a self-hosted install that somebody has to keep running.

> **Quick pick**
> - No warehouse, dashboards in Looker Studio or Sheets, one to three ad platforms: **Windsor.ai Basic at $19/month billed annually**.
> - Warehouse already running, connectors beyond ad platforms, someone who can maintain a pipeline: **Airbyte Core (free)** or **Cloud Standard at $20/month**.
>
> 👉 [See Windsor.ai's current plans, source limits and account caps](https://windsor.ai/pricing/?fpr=li-353182)

## Every Windsor.ai plan, with both billing prices

Windsor prices each tier two ways: a lower rate if you pay for a year up front, a higher one if you pay monthly. The gap is about 17% at every level, so the annual column is the one to budget from unless you specifically want the exit option.

| Plan | Data sources / accounts | Price (annual billing \| monthly billing) | Best for | Get it |
| --- | --- | --- | --- | --- |
| Free | 1 source / 1 account | $0 | Testing a single platform with one account | [ Start on the free plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Basic | 3 sources / 75 accounts, 5 destination tasks, daily sync | $19/mo \| $23/mo | A small team reporting on two or three ad platforms | [ Check the Basic tier](https://windsor.ai/pricing/?fpr=li-353182) |
| Standard | 7 sources / 75 accounts, unlimited destination tasks, daily or hourly sync | $99/mo \| $118/mo | Teams adding platforms, not client accounts | [ Compare Standard with Basic](https://windsor.ai/pricing/?fpr=li-353182) |
| Plus | 10 sources / 200 accounts | $249/mo \| $299/mo | Agencies past 75 client accounts | [ See the Plus plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Professional | 14 sources / 500 accounts, syncs down to every 15 minutes | $499/mo \| $598/mo | Agencies with large account counts and tight reporting windows | [ View Professional pricing](https://windsor.ai/pricing/?fpr=li-353182) |
| Enterprise | Up to 200 sources / up to 50,000 accounts, SSO, custom connector development | Custom quote | Organisations needing SSO, invoicing and white-labeling | [ Request Enterprise details](https://windsor.ai/pricing/?fpr=li-353182) |

Two things sit outside the table. Every plan includes all connectors and all destinations, so there are no premium connectors to unlock later, and all plans come with unlimited users. The 30-day trial runs with 10 data sources and 15 accounts; when it ends, the forever-free plan drops to 1 source, 1 account and 5 destination tasks per day.

## Three things the Windsor.ai plan table doesn't say out loud

### 1. The account cap counts every account across every source

75 accounts is not 75 per platform. It's a single pool. One Google Ads manager account holding 20 client accounts consumes 20 of them, and the same logic applies to every other source you connect. If you are an agency with 30 clients across Google Ads and Meta, Basic's 75-account ceiling is gone before you have added a third platform. Google Business Profile is the one exception worth knowing: 10 locations count as a single account.

### 2. Upgrading from Basic to Standard buys sources, not headroom

Basic and Standard both stop at 75 accounts. For $80 more per month on annual billing you get four additional data sources, unlimited destination tasks instead of five per day, and hourly syncs instead of daily. If your problem is "I need a fourth ad platform", Standard solves it. If your problem is "I have 76 client accounts", Standard does nothing, and the next step is Plus at $249/month. Adding one platform on Basic is a fivefold price increase; adding the 76th account is a $150/month increase over Standard.

The destination task limit on Basic is easy to miss as well. Five tasks per day, and every backfill counts as one. A single re-sync of a broken connection eats into the same budget.

### 3. Windsor loads data, it doesn't store or model it

Windsor is an extract-and-load tool. There is no bundled warehouse, no SQL workbench, no Python runtime and no dbt-style modelling layer, and no reverse ETL to push audiences or scores back into HubSpot or the ad platforms. If you already have BigQuery, Snowflake, Redshift or Databricks, that's fine. If you don't, a third-party review of Windsor alternatives puts an entry-level warehouse contract at $300 to $2,000+ per month, which changes the maths on a $19 subscription considerably.

👉 [Check which Windsor.ai tier matches your source and account count](https://windsor.ai/pricing/?fpr=li-353182)

## Windsor.ai vs Airbyte, side by side

|  | Windsor.ai | Airbyte |
| --- | --- | --- |
| **How you pay** | Plan fee with caps on sources and accounts; no row metering | Cloud metered in credits; Core is free to self-host |
| **Entry price** | $19/mo annual, $23/mo monthly, 3 sources and 75 accounts | Standard $20/mo with 5 credits (~1 GB); Core $0 licence fee |
| **Connectors** | 375+ on Windsor's own site (April 2026); a May 2026 third-party review counted 325+ | 700+, same catalogue on Cloud and Core |
| **Setup** | Managed, no-code, nothing to install | Self-hosted via Kubernetes or Docker, or managed Cloud |
| **Sync frequency** | Daily on Basic, hourly on Standard, down to 15 minutes on Professional | Hourly on Standard, 15 minutes on Plus, 5 minutes on Pro; self-hosted syncs below 5 minutes |
| **Path to BI** | Direct to Looker Studio, Sheets, Power BI, Tableau, no warehouse needed | Lands in BigQuery, Snowflake, Redshift or Databricks first, then BI |
| **Modelling and reverse ETL** | Neither built in | Neither built in; modelling happens in your warehouse |
| **Trial** | 30 days, then a forever-free plan with 1 source | Free trial with 400 credits included |

Neither tool models your data for you. The difference is where the data lands. Windsor writes into the destination you point it at, including a spreadsheet, and stops. Airbyte writes into a warehouse you operate, which is where dbt or SQL work would normally live. Windsor's connector library leans heavily toward ad platforms and marketing SaaS; teams that also need ERP, finance, ticketing or database sources usually end up running a second tool alongside it, which is exactly the gap Airbyte's 700+ catalogue covers.

One caution on Airbyte's pricing history: the tiers have been restructured more than once during 2026, and an earlier "Scale" plan has been removed. Check the current page before you put a number in a budget. Also worth knowing if "open source" is part of the appeal: Airbyte Core ships under the Elastic License 2.0, which is source-available rather than OSI-approved open source.

## What year one actually costs on each route

**Windsor Basic, annual:** $228 for the year. Monthly billing: $276. Paying monthly costs $48 more across twelve months and buys you the ability to walk away.

**Windsor Standard, annual:** $1,188. Monthly: $1,416. Remember that the account ceiling stays at 75 either way.

**Airbyte Cloud Standard:** $240/year at the base rate, which covers 5 credits a month. Overage runs $5 per credit, and metering differs by source type: 6 credits per million rows for APIs and custom sources, 4 credits per GB for databases and files. Past roughly 40 credits a month, the Plus package at $189/month becomes the cheaper buy, so a handful of ad accounts syncing hourly can push you from $20 to $189 quickly.

**Airbyte Core:** no licence fee. Your cost is compute, storage, networking and the engineering hours to install and upgrade it. There's no published rate for that, and anyone quoting you a fixed figure is guessing.

## Who should not pick Windsor.ai

- **You need connectors outside marketing.** ERP, finance, ticketing, e-commerce and database sources are thin on the ground. Airbyte's catalogue handles them; Windsor would need a second tool beside it.
- **You need a transformation layer or a place to store data.** Windsor is extract-and-load only. If you want one platform that ingests, stores, models and serves, this isn't it.
- **You need reverse ETL.** Pushing scored audiences back into the ad platforms or CRM requires a separate tool on top of Windsor.
- **You need syncs faster than 15 minutes.** That's the floor, and it sits on Professional at $499/month.
- **You need hundreds of client accounts on a small budget.** The 76th account forces Plus, and the pricing ladder from there is steep.

Windsor's own comparison pages, which rank well for this query, spend much of their space on Airbyte's support quality and interface complexity. Treat those as vendor claims rather than findings. In the other direction, a May 2026 competitor review cites Trustpilot and Reddit threads describing surprise auto-renewals at higher tiers, slow refunds and difficulty downgrading mid-contract; that's second-hand user feedback rather than a verified pattern, but it's a reason to read the renewal terms before you commit to an annual plan.

## Questions people actually ask before choosing

**Is Windsor.ai really $19 a month?**
Only on annual billing. Month to month it's $23. The same 17% gap applies up the ladder: Standard is $99 annual against $118 monthly, Plus $249 against $299, Professional $499 against $598.

**Is the free plan enough to evaluate it?**
The 30-day trial is: 10 data sources, 15 accounts, unlimited BI syncs, 5 destination tasks per day. After day 30 the forever-free plan shrinks to 1 user, 1 source, 1 account and a 30-day history limit, which is enough to keep one dashboard alive and not much else.

**Is Airbyte Core actually free?**
No licence fee, yes. You supply the infrastructure and the person who maintains it. For a team with an existing Kubernetes setup and a data engineer, that's close to free at the margin. For a three-person marketing team, it's a project.

**Does upgrading from Basic to Standard make sense?**
Only if you need a fourth data source, hourly syncs, or more than five destination tasks a day. If you're hitting the account cap, Standard won't help; you need Plus.

**Can Windsor replace a warehouse?**
No. It writes to BigQuery, Snowflake, Redshift, Databricks, Microsoft Fabric or Azure SQL, and to BI tools and spreadsheets directly. The storage and modelling layer is yours to supply either way.

## The decision rule

Three data sources or fewer, under 75 accounts, reporting in Looker Studio, Sheets or Power BI: Windsor.ai Basic on annual billing at $19/month is the cheapest credible option, and the 30-day trial lets you confirm the connectors work before you pay.

More platforms than that but still under 75 accounts, or you need hourly refreshes: Standard at $99. More than 75 accounts: Plus at $249, and check whether a warehouse-based route is cheaper at that spend level. If you need database and ERP connectors, a modelling layer, reverse ETL or sub-15-minute syncs, Airbyte is the better fit and Windsor isn't the right purchase at any tier.

Before you order, confirm two things. Count your accounts across every source, not per platform, including each client account sitting under a manager account. Then check whether you need hourly or 15-minute syncs, because that requirement alone can move you two tiers up. Windsor's pricing page also doesn't spell out a refund policy, so if you're paying annually, get the renewal and cancellation terms in writing first.

👉 [Compare Windsor.ai's plans and pick the tier that fits your account count](https://windsor.ai/pricing/?fpr=li-353182)

<!-- Generated from tools.json by scripts/tools_catalog.py. Edit tools.json, then run the script. -->
<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/betteroff-mark-white.svg"><img src="../assets/betteroff-mark-graphite.svg" alt="" width="40" height="40"></picture>

# BetterOff tools

[All clients](../README.md#install-the-connector) · [Connector reference](connector.md)

Connector package 0.7.1 describes hosted server 0.17.18 at `https://api.betteroff.finance/mcp` and defines 72 tools: 53 read tools and 19 write tools. A client sees only the tools its granted scopes allow.

- **Read** tools return data and change nothing.
- **Write** tools save proposals you approve in BetterOff, add or update hand-entered accounts, edit a business's books after the user's clear yes, respond to findings, start or ask your BetterOff agents, track a public wallet, or send feedback. None moves money, pays bills, or places trades. Corrections and household file proposals change nothing until you approve them in BetterOff; the other write tools take effect when called.
- BetterOff is a paid subscription with 14 days free (BetterOff Household for a household, BetterOff Solo for a business; no free plan; see https://betteroff.finance/pricing). Without a subscription or comp the household is read-only, and tools that need a subscription return `CORE_REQUIRED`, over MCP or REST.

The same catalog is available as [tools.json](../tools.json). With an API token, call any tool at `POST https://api.betteroff.finance/v1/tools/{name}`; see the [developer documentation](https://betteroff.finance/developers) and the [tool OpenAPI document](https://api.betteroff.finance/openapi/tools.json).

| Tool | Access | Scopes | Description |
| --- | --- | --- | --- |
| `betteroff_get_overview` | Read | `accounts:read`, `networth:read` | Household valuation, data coverage, identity, and connection health. |
| `betteroff_get_setup_status` | Read | `accounts:read` | Remaining setup steps, billing status, and reconnect links. |
| `betteroff_list_households` | Read | `accounts:read` | The households and businesses this connection can read, with their ids and permissions. |
| `betteroff_list_accounts` | Read | `accounts:read` | Accounts with balances and balance observation dates. |
| `betteroff_get_net_worth_history` | Read | `networth:read` | Stored net-worth valuations over a period. |
| `betteroff_explain_net_worth_change` | Read | `networth:read` | Reconciles the change between two stored valuations. |
| `betteroff_search_transactions` | Read | `transactions:read` | Finds transactions and totals a filtered set, including merchant history. |
| `betteroff_analyze_spending` | Read | `transactions:read` | Spending by category or merchant, with an optional period comparison. |
| `betteroff_detect_spending_patterns` | Read | `transactions:read` | Spending habits, trends, and unusual transactions. |
| `betteroff_get_account_flows` | Read | `accounts:read`, `transactions:read` | Gross deposits and withdrawals for specific accounts. |
| `betteroff_get_cash_flow` | Read | `cashflow:read` | Household income, expenses, and savings rate. |
| `betteroff_preview_cash_plan` | Read | `cashflow:read` | Read-only cash-plan scenario from amounts the user confirmed. Moves no money. |
| `betteroff_list_recurring` | Read | `cashflow:read` | Observed recurring bills, subscriptions, and income. |
| `betteroff_forecast_balances` | Read | `accounts:read`, `cashflow:read` | Day-by-day checking and savings balances over the next two to five weeks, with every dated bill and deposit. |
| `betteroff_get_portfolio` | Read | `investments:read` | Investment positions, allocation, and concentration. |
| `betteroff_get_defi_positions` | Read | `investments:read` | DeFi lending, staking, and liquidity positions with assets and liabilities. |
| `betteroff_list_debts` | Read | `debts:read` | Debt balances, terms, and missing terms. |
| `betteroff_simulate_debt_payoff` | Read | `debts:read` | Arithmetic payoff scenarios; refuses when terms are missing. |
| `betteroff_estimate_quarterly_tax` | Read | `taxes:read` | US federal safe-harbor estimated tax from figures the user states. |
| `betteroff_tax_return` | Read | `taxes:read` | The household's full federal, state and local return for a year from its own figures. |
| `betteroff_tax_plan` | Read | `taxes:read` | Every tax move for the year, ranked by what it may save. |
| `betteroff_tax_scenario` | Read | `taxes:read` | What one change, such as a contribution, a gift or a Roth conversion, may do to this year's tax. |
| `betteroff_tax_trace` | Read | `taxes:read` | Why one line of the return is what it is, and which figures drive it. |
| `betteroff_tax_interview` | Read | `investments:read`, `transactions:read` | The guided tax return interview: draft refund or balance due and the next open questions. |
| `betteroff_get_tax_provisions` | Read | `taxes:read` | US federal tax provisions for a year: limits, phase-outs, deadlines and state treatment. |
| `betteroff_get_tax_graph` | Read | `taxes:read` | How the tax rules connect: what feeds each line and where each rule comes from. |
| `betteroff_get_business_taxes` | Read | `taxes:read` | The business's federal tax picture from its books: set-asides, estimated payments, 1099s and year-end items. |
| `betteroff_get_bills_owed` | Read | `accounts:read`, `cashflow:read`, `clients:read` | Open supplier bills, what checking covers this week, and the late clients whose payment would cover the rest. |
| `betteroff_get_business_profit` | Read | `cashflow:read` | The business's profit and loss for a period, by category and month. |
| `betteroff_get_client_profit` | Read | `clients:read` | Profit and margin by client. |
| `betteroff_get_money_owed` | Read | `clients:read` | What each client owes, which invoices are past due, and what falls due in 30 and 60 days. |
| `betteroff_get_cash_outlook` | Read | `accounts:read`, `cashflow:read`, `clients:read` | Whether the business's cash covers the bills and client payments due over the next 30 to 60 days. |
| `betteroff_get_giving_and_fees` | Read | `transactions:read` | Yearly charitable giving, personal gifts, bank fees, and investment fees. |
| `betteroff_get_tax_summary` | Read | `investments:read`, `transactions:read` | A tax year's realized gains and losses, Form 8949 totals and crypto income. |
| `betteroff_list_tax_lots` | Read | `investments:read` | Open tax lots in taxable accounts by holding term. |
| `betteroff_list_harvest_candidates` | Read | `investments:read` | Taxable lots worth less than their cost basis, with wash-sale exposure. |
| `betteroff_get_tax_optimization` | Read | `investments:read`, `transactions:read` | This year's remaining tax moves, ranked by due date, with contribution room. |
| `betteroff_get_tax_breaks` | Read | `investments:read`, `transactions:read` | Every federal and state tax break checked against the account's data, ranked by dollars. |
| `betteroff_get_cost_basis` | Read | `investments:read` | Cost basis, unrealized gain and short- and long-term split per taxable holding. |
| `betteroff_preview_sale_tax` | Read | `investments:read` | Estimated tax effect of selling part of a taxable holding. |
| `betteroff_get_checklist` | Read | `checklist:read` | Financial checklist progress, such as insurance, estate documents, and emergency fund. |
| `betteroff_list_deadlines` | Read | `checklist:read` | Recorded household deadlines and federal tax dates. |
| `betteroff_get_budgets` | Read | `transactions:read`, `accounts:read` | Category budgets against this month's spending, and savings goal progress. |
| `betteroff_check_purchase` | Read | `accounts:read`, `cashflow:read`, `debts:read`, `transactions:read` | Facts with sources for whether a purchase fits. Never a yes or no. |
| `betteroff_search_activity` | Read | `activity:read` | Recorded financial record changes and correction proposals. |
| `betteroff_list_findings` | Read | `accounts:read`, `cashflow:read`, `debts:read`, `investments:read`, `networth:read`, `transactions:read` | Recorded financial findings and their status. |
| `betteroff_propose_category_change` | Write | `transactions:read`, `corrections:prepare` | Saves a pending category correction for approval in BetterOff. |
| `betteroff_propose_recurring_kind` | Write | `cashflow:read`, `corrections:prepare` | Saves a pending bill-or-subscription classification for approval in BetterOff. |
| `betteroff_propose_debt_details` | Write | `debts:read`, `corrections:prepare` | Saves user-stated debt terms for approval in BetterOff. |
| `betteroff_propose_budget` | Write | `transactions:read`, `corrections:prepare` | Saves a user-stated category budget for approval in BetterOff. |
| `betteroff_get_checkout_link` | Read | `billing:checkout` | Sign-in-protected Stripe Checkout link to subscribe or buy more AI. Cannot charge anyone. |
| `betteroff_submit_feedback` | Write | `feedback:submit` | Sends a user-approved diagnostic report to BetterOff support. |
| `betteroff_track_wallet` | Write | `wallets:track` | Adds a public wallet address the user provides. |
| `betteroff_add_manual_account` | Write | `accounts:manual` | Adds an account and balance the user describes, without a bank connection. |
| `betteroff_update_manual_balance` | Write | `accounts:manual` | Sets a new balance on a hand-entered account. |
| `betteroff_get_chief_list` | Read | `accounts:read`, `networth:read`, `transactions:read`, `cashflow:read`, `investments:read`, `debts:read` | Chief's weekly list of what to do first, ranked from every agent's findings. |
| `betteroff_list_agents` | Read | `accounts:read`, `networth:read`, `transactions:read`, `cashflow:read`, `investments:read`, `debts:read` | The household's agents: what each does, its schedule, whether the plan includes it, and its last run. |
| `betteroff_run_agent` | Write | `accounts:read`, `networth:read`, `transactions:read`, `cashflow:read`, `investments:read`, `debts:read`, `agents:act` | Starts an agent now and returns its run id. One run per agent per ten minutes; without a subscription it returns a link to subscribe. |
| `betteroff_get_agent_run` | Read | `accounts:read`, `networth:read`, `transactions:read`, `cashflow:read`, `investments:read`, `debts:read` | One agent run's status, summary, and the findings it filed. |
| `betteroff_respond_to_finding` | Write | `accounts:read`, `agents:act`, `cashflow:read`, `debts:read`, `investments:read`, `networth:read`, `transactions:read` | Dismisses, snoozes or marks done one of the household's findings. |
| `betteroff_get_household_file` | Read | `household:read` | The household file every agent works from, with who wrote each fact. |
| `betteroff_propose_household_fact` | Write | `household:propose` | Saves a lasting fact the user states as a proposal the household confirms in BetterOff. |
| `betteroff_record_decision` | Write | `household:propose` | Saves a money decision the user made as a proposal the household confirms in BetterOff. |
| `betteroff_request_check` | Write | `accounts:read`, `agents:act`, `cashflow:read`, `debts:read`, `investments:read`, `networth:read`, `transactions:read` | Asks one of the household's agents to check a question against its data. |
| `betteroff_get_request` | Read | `accounts:read`, `cashflow:read`, `debts:read`, `investments:read`, `networth:read`, `transactions:read` | Status and answer of a question given to an agent. |
| `betteroff_list_crew_receipts` | Read | `transactions:read` | Receipts the business's crew sent, owed, approved or recently settled. |
| `betteroff_recategorize_transaction` | Write | `books:write` | Files one business transaction under another category, after the user's clear yes. |
| `betteroff_mark_business_or_personal` | Write | `books:write` | Marks a charge on a business account as business or personal, after the user's clear yes. |
| `betteroff_add_charge_note` | Write | `books:write` | Adds the user's note on what a business charge was for, after the user's clear yes. |
| `betteroff_log_trip` | Write | `books:write` | Logs a business drive toward the mileage deduction, after the user's clear yes. |
| `betteroff_decide_crew_receipt` | Write | `books:write` | Approves a crew receipt or records it as paid back. Sends no payment. |
| `betteroff_assign_charge_to_job` | Write | `books:write` | Assigns a charge to one of the business's jobs, after the user's clear yes. |

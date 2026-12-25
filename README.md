# Meta Ads Audit & Optimizer

Six skills that look at your Facebook and Instagram ads from different sides. Your AI assistant reviews the account, compares budgets, sorts your ads by idea, writes new ad texts, finds the step where people leave before they buy, and plans A/B tests. You see the dates behind the numbers. Where the data is too thin for a verdict, the answer says so.

"Optimizer" means suggestions with reasons. Nothing runs in the background, and the plugin does not edit your account on its own.

The plugin is independent of Meta. Meta, Facebook and Instagram do not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Give the assistant your numbers:
   - **From files:** open Ads Manager, export the tables Campaigns, Ad sets and Ads for one period and add them to the chat. You need no connector for this.
   - **Live:** add an MCP connector that reads Meta Ads in the settings of your AI app.
3. Ask a question from the list below. If you are not sure where to begin, ask for the full review. It looks at tracking first, because all other numbers depend on it.

Two skills work without your account: the text writer and the A/B test plan. They need only some facts or your product page.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Go through my Facebook ad account and list the mistakes."
- "How should I split my Meta budget between these ad sets?"
- "What should my next Instagram ads look like?"
- "Write three new texts for this ad. Here is the product page."
- "People click on my ad but nobody orders. Where do they leave?"
- "Is 3,000 enough to test two landing pages?"

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `meta-ads-full-review` | "Run a Meta ads audit" | Problems in order, starting with tracking, and the spend each one touches |
| `meta-ads-budget-plan` | "Can I increase this budget?" | A call for each line: raise, lower or hold, with the present and the proposed amount |
| `meta-ads-creative-ideas` | "Analyze my ad creatives" | A comparison of ideas and formats, and 3 to 5 suggestions for new ads |
| `meta-ads-text-writer` | "I need fresh headlines" | New texts beside the present ones, each claim with its source |
| `meta-ads-drop-off-finder` | "Clicks but no orders" | The step with the largest loss and possible causes to check |
| `meta-ads-ab-test-plan` | "Set up a split test" | One page with dates, budget and a rule for the decision |

## What data each skill uses

| Data | Skills |
|---|---|
| Spend and results of campaigns, ad sets and ads | `meta-ads-full-review`, `meta-ads-budget-plan`, `meta-ads-creative-ideas` |
| Steps from the click to the purchase: page views, carts, checkouts | `meta-ads-drop-off-finder` |
| Images and texts of your ads | `meta-ads-creative-ideas`, `meta-ads-text-writer` |
| The product page | `meta-ads-text-writer`, `meta-ads-drop-off-finder`, `meta-ads-creative-ideas` |
| How many orders or leads your shop had, without names | `meta-ads-full-review`, `meta-ads-drop-off-finder` |
| Usual cost per result and the budget for the test | `meta-ads-ab-test-plan` |

## Stay in control

The plugin is made of text instructions. You will find no script, no hook and no connector in it. The connector you add decides what the assistant can see or edit.

Reading and planning is all that four of the skills do. The other two can save something if your connector allows it: `meta-ads-budget-plan` a new budget, `meta-ads-text-writer` a new ad that stays paused. You first see the present and the new version, and nothing is saved until you say yes. Items are saved one after another, and each is read back. Please note that this is an instruction and not a technical lock. A connector with read access only is the safer choice if you never want changes.

What the plugin does not do:

- It does not prove that an ad caused a sale.
- It has no say in how Meta reviews or delivers ads.
- It does not produce images or videos.
- It cannot look into the code of your website or fix tracking there.

The limits used in the skills are rules of thumb. They do not come from Meta.

## If something does not work

- **No data arrives:** see if the connector is still signed in and has access to the right ad account. An export works too.
- **"Not enough data" appears often:** wait some time or choose a longer period.
- **Sales in Meta and in your shop do not match:** both count in their own way. The full review compares them.
- **A budget or an ad cannot be saved:** some connectors only read. Take the values from the table and enter them in Ads Manager.

## Privacy and support

The plugin does not collect or keep data. Please take customer names and contact details out of files before you add them to the chat. Details are in [PRIVACY.md](PRIVACY.md). For questions or problems, use the Issues tab of this repository.

## License

MIT. See the LICENSE file.

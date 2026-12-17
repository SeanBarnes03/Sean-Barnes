---
course: BUS 624 — Accounting for Managers (UH Shidler DLEMBA, Fall 2026)
compiled: 2026-12-16
sources: my study guides in Google Drive, "2026 Fall Team / Accounting" (listed at the bottom)
---

# Accounting: what I learned

This is the accounting I know, in the form I learned it. The first half is financial
accounting: reading statements, ratio analysis, and the balance sheet and income statement
effects of transactions. The second half is managerial accounting: costs, budgets and
decisions. When work in this repository touches a company's financials, a cost decision or a
budget, use these formulas and this vocabulary, and show the formula next to the number.

## Habits that apply to every problem

- **Find the base first.** The word after "as a percentage of" or "to" is the denominator.
  Put the part on top and the base on the bottom.
- **Average balance-sheet amounts** when they are paired with an income-statement amount:
  (beginning + ending) ÷ 2. If an average is already given, don't average it again. Never
  average COGS or revenue.
- **Inventory and payables ratios use COGS. Receivables and margin ratios use revenue.**
- **% change** = (current − prior) ÷ prior. Current ÷ prior is a ratio, not a change.
- **Check units** ($000 vs. $M, square feet in thousands) and the rounding note. By default,
  round normally to one decimal.
- **Sanity checks:**
  - A = L + E on every row and every statement.
  - In a common-size statement the parts add to 100%.
  - Gross receivables are bigger than net receivables.
- **Noncash items** (impairments, write-downs, depreciation) have zero cash effect.

## Statements and the financial statement effects template

**Balance sheet or income statement?** The balance sheet is a snapshot on one day; the income
statement covers the whole year.
- Ask: could you count it on Dec 31? If so, it's on the balance sheet. Does it reset to zero
  each year? Then it's on the income statement.
- **Traps:**
  - Accumulated depreciation is on the balance sheet; depreciation expense is on the income
    statement.
  - **Retained earnings** is equity (balance sheet).
  - **Unearned revenue** is a liability.
- **Backing out missing totals:** total assets = liabilities + equity, and total expenses =
  sales − net income.

**The template.** Each transaction gets one row with these columns: Cash | Noncash assets |
Liabilities | Contributed capital | Earned capital ‖ Revenue | Expense | Net income.

**Two rules hold on every row:**
1. Assets = liabilities + equity.
2. Any revenue or expense hits earned capital (retained earnings) by the same net amount.

**Method for each transaction:**
1. Did cash move? Look for "for cash" or "paid". "On account" means it didn't.
2. What's the other side?
3. Is it revenue or expense this period?
4. Do the signs balance?

| Cue | Entry |
|---|---|
| Owner invests / issues stock | +Cash or PPE / +Contributed capital. Not revenue. |
| Services performed for cash / on account | +Cash or +A/R / +Earned capital / +Revenue |
| Collected a receivable | +Cash / −A/R. **Not revenue** (already counted). |
| Paid this month's wages or rent | −Cash / −Earned capital / +Expense |
| Bought supplies, none used / prepaid ads for next month | −Cash / +Supplies or Prepaid (an asset) |
| Paid accounts payable | −Cash / −A/P. **Not an expense.** |
| Cash received in advance | +Cash / +Unearned revenue (a liability) |
| Dividends | −Cash / −Retained earnings. **Never an expense.** |

**Timing words:**
- "This month", "performed" → income statement now.
- "Next month", "in advance", "none used" → balance sheet only.
- "Partial payment on", "toward the balance" → settling an old item; no income effect.

**Building the statements:**
- **Income statement** = revenue and expense columns only.
- **Retained earnings** = opening RE + NI − dividends.
- Total liabilities + equity must equal total assets.

## Common-size statements and ratio analysis

- A common-size income statement divides each line by sales.
- A common-size balance sheet divides each line by total assets.

**What the ratios say about the business model:**
- **Premium, brand or patents** (ANF, Pfizer): high gross margin, low COGS %, high operating
  expenses.
- **Value, discount or generic** (TJX, Dr. Reddy's): low gross margin, high COGS %.
- **"More profitable per sales dollar"** means a higher **net** margin, not gross. TJX beats
  ANF despite its lower gross margin.
- **Asset mix:** pharma is heavy in long-term assets; retailers are heavy in current assets
  (inventory).
- **Debt:** more liabilities % means more debt and more risk. A lower equity % means a riskier
  capital structure.
- **Buybacks shrink equity**, which inflates ROE and liabilities ÷ equity (Target, Harley,
  Home Depot).

| Measure | Formula |
|---|---|
| Gross margin | (Sales − COGS) ÷ Sales |
| Net (profit) margin | NI ÷ Sales |
| Asset turnover | Sales ÷ Avg total assets |
| ROA | NI ÷ Avg total assets |
| Adjusted ROA (removes financing) | [NI + Interest × (1 − t)] ÷ Avg total assets |
| ROE | NI attributable to company ÷ Avg company equity |
| DuPont | ROE = ROA × financial leverage (Avg assets ÷ Avg equity) |
| Liabilities to equity | Total liabilities ÷ Equity |
| Cash-flow % | Cash-flow line ÷ Sales. The biggest investing outflow % means the most expansion. |

**Solvency, coverage and liquidity** (class slide, "Key Financial Ratios for MBA Students"). No
single ratio tells the whole story: combine them, and compare with industry benchmarks and the
trend over time.

| Category | Ratio | Formula | What it measures |
|---|---|---|---|
| Capital structure (solvency): how much debt is owed and when it matures | Liabilities to equity | Total liabilities ÷ total equity | How much the company relies on creditor financing |
| | Debt to equity | Total debt ÷ total equity | Separates debt obligations from operating creditors |
| Coverage: how big and how steady cash flows are against debt payments | Times interest earned | EBIT ÷ gross interest expense | Operating income available to pay interest; assumes principal will be refinanced |
| | Cash from operations to total debt | CFO ÷ total debt | Ability to generate cash to cover debt payments as they come due |
| Liquidity: cash available, cash generated, and cash that can be raised on short notice | Current ratio | Current assets ÷ current liabilities | Cash available on short notice for liabilities due within a year |
| | Quick ratio | (Cash + marketable securities + A/R) ÷ current liabilities | Only the most liquid assets; leaves out inventory and prepaids |

- Watch for debt that is about to mature. When it moves into current liabilities, the current
  ratio drops even though nothing else changed (NeoGenomics in 2024).
- TIE is negative whenever EBIT is a loss. Report the number, but say what it means: interest
  isn't covered by earnings.

**Operating focus (RNOA).** ROE splits into an operating return and a nonoperating return.
In this course, **cash and investments are nonoperating**.
- **NOPAT** = operating income − [tax expense + net nonoperating expense × statutory t].
  Check it: NI + net nonoperating expense × (1 − t).
- **NOA** = operating assets − operating liabilities. **NNO** = debt − cash − investments.
  NNO can be negative, meaning a net lender. **NOA = NNO + equity**, always.
- **RNOA** = NOPAT ÷ avg NOA = **NOPM** (NOPAT ÷ revenue) × **NOAT** (revenue ÷ avg NOA).
- **Nonoperating return** = ROE − RNOA = FLEV × spread.
- Costco's model is a thin margin (NOPM 1.5%) times huge turnover (NOAT 12.3).
- R&D is an operating expense, below gross profit.
- A segment margin is segment GP ÷ segment revenue, not the segment's share of sales.

**The operating cycle.**
- **DSO** = 365 ÷ (revenue ÷ avg A/R).
- **DIO** = 365 ÷ (COGS ÷ avg inventory).
- **DPO** = 365 ÷ (COGS ÷ avg A/P).
- **CCC** = DSO + DIO − DPO, in days of cash tied up; lower is better. A long DPO means
  suppliers finance you (SLB pays in about 130 days).
- To explain a change in the CCC, find the component that moved most.

## Revenue, receivables and operating assets

**Revenue recognition.** Recognize revenue when the **performance obligation** is fulfilled:
goods at a point in time (possession), services over the period. Never at the order, never at
the cash. A bundle (a Kindle device plus service) is two obligations.

**Deferred revenue** is cash received before the work is done. It's a "good" liability: the
cash is in hand and it signals future revenue. A shrinking balance is the worry.
- Cash from customers = revenue − ΔA/R + Δdeferred revenue.

**Receivables quality.**
- **Gross A/R** = net + allowance.
- **Allowance roll-forward:** beginning + provision (bad-debt expense) − deductions
  (write-offs) = ending. Use the **ending** allowance.
- Provision ÷ write-offs should average about 1. **Persistently below 1 suggests
  under-reserving, which inflates profit.**
- A rising allowance % or bad-debt % means collection trouble.
- **DSO measures speed; the allowance measures risk.** Government customers are safe but slow.

**Non-GAAP and mark-to-market.**
- Adjusted income backs out one-time and market-driven items.
- Mark-to-market gains and losses are unrealized, recorded as they occur, and tend to reverse.
- A negative currency impact means the dollar strengthened.

**Inventory.**
- **Turnover** = COGS ÷ avg inventory. **DIO** = 365 ÷ turnover.
- **DIO and gross margin are positively correlated:** slow inventory goes with high margins
  (auto parts), fast inventory with thin margins (Costco).
- The lowest gross margin means the lowest prices.
- **Sales per square foot** = (revenue in $M ÷ sq ft in thousands) × 1,000. It measures how
  busy a store is.
- **Inventory write-off:** inventory goes down and COGS goes up, so pretax income falls by the
  write-off. Judge whether it's significant against COGS.

**PP&E and intangibles.**
- **Straight-line depreciation** = (cost − salvage) ÷ life. **NBV** = cost − accumulated
  depreciation.
- **Gain or loss on sale** = price − NBV. Salvage value is only used for depreciation.
- **Goodwill** = purchase price − fair value of net assets.
  - It is not amortized, only impaired.
  - **An impairment can't be reversed** under U.S. GAAP.
  - An impairment has zero cash effect.
- **Acquired intangibles** are amortized from the month of acquisition. For a partial year,
  multiply by months ÷ 12.
- **Restructuring.**
  - Severance and fees are cash; asset write-downs are noncash.
  - The unpaid part is a **liability** (restructuring payable).
  - **Over-accruing shifts profit into next year** (a "cookie jar" reserve).

## Liabilities

**Warranties.**
- Expense = **units sold** × % × cost per repair. Selling price is a distractor.
- Actual repairs only reduce the liability.

**Contingencies.**

| Likelihood | Treatment |
|---|---|
| Probable **and** estimable (warranties with a history, signed notes) | Record |
| Reasonably possible | Disclose in a note |
| Remote ("never resulted in an award") | Neither |

**Missed accrual** (e.g. wages earned but unpaid): expense and liabilities are understated,
and income and equity are overstated.

**Bond retirement.**
- Cash paid = face × price % (101 means 1.01).
- Compared with book value (face − unamortized discount): paying more than book value is a
  loss.
- It's **not a real economic loss**; the value changed gradually as rates moved.
- **Price and rates move opposite ways.** A premium (above par) means market rates fell; a
  discount means rates rose.

**Debt analysis.**
- **Total debt** = interest-bearing items only: short-term debt, current portion of LTD,
  lease liabilities and long-term debt. Never add the current-liabilities subtotal, A/P or
  accruals.
- **Liquidity:**
  - current ratio = current assets ÷ current liabilities;
  - quick ratio = (cash + A/R) ÷ current liabilities.
- **Solvency:** liabilities ÷ equity and debt ÷ equity.
  - With large treasury stock or negative equity, add treasury stock back to equity before
    computing these ratios.
- **Coverage:**
  - times interest earned = EBIT ÷ interest;
  - CFO ÷ total debt.
- **Average effective rate** = interest expense ÷ average total debt.
- Look at the **maturity schedule** (the share due after five years) to judge refinancing
  pressure.
- **Commercial paper** = short-term debt − current portion of LTD.

## Equity

**Transactions with owners never touch the income statement.**
- **Issuing stock:** cash = shares × price, common stock = shares × par, and APIC is the rest.
- **Treasury stock:** bought at cost. Reissue it at cost, with the difference going to APIC.
- **Retiring shares:** reverse par and the original APIC. Any amount paid above the original
  price comes out of retained earnings.
- **Dividends:**
  - On the declaration date, record +dividends payable and −retained earnings.
  - The record date needs **no entry**.
  - On the payment date, record −cash and −payable.
- **Stock split:** no entry. Use the new share count afterwards.
- **Preferred dividends** = rate × preferred par.
- **Stock-based compensation is an expense.**
  - Awards: shares × price.
  - Options: fair value ÷ vesting years. An exercise brings in cash but no new expense.
  - An ESPP discount above 5% is an expense.
  - Net income = (pretax before stock comp − stock comp) × (1 − t).
- **Were new shares issued?** Only the common stock column answers that, not APIC.
- **Market ratios:**
  - Payout = DPS ÷ EPS. Above 100% means part of the dividend came from past earnings.
  - Yield = DPS ÷ price.
  - Market cap = shares × price.
  - Market-to-book = market cap ÷ book equity.
- **Comprehensive income** = NI + OCI. OCI covers FX translation, cash-flow hedges, pension
  gains and losses, and AFS debt. Recompute ROA and ROE with it to see the swings.

## Intercorporate investments

| Influence | Ownership | Method |
|---|---|---|
| Little | Under 20% | Fair value. AFS **debt** changes go to AOCI; stock changes go to net income. |
| Significant | 20–50% | **Equity method:** investment = cost + %·NI − %·dividends, and income = %·NI. **Dividends aren't income.** Fair value is ignored. |
| Control | Over 50% | **Consolidate** 100%. NCI = outside % × subsidiary equity. The parent's share = parent NI + %·subsidiary NI. |

- **AFS AOCI** = fair value − cost.
- A **positive reclassification** adjustment means a realized **loss**.
- A realized gain or loss is measured from **original cost**.
- The equity method and consolidation give the same ROE, but RNOA is higher under the equity
  method because there are fewer assets.

## Pensions and income taxes

**Pensions.**
- **Plan assets:** beginning + actual return + contributions − benefits paid = ending.
- **Funded status** = plan assets − PBO. A negative number means underfunded.
- **Average return** = actual return ÷ average of beginning and ending fair value.
- The **expected** return goes into expense and the **actual** return into the asset balance.
  The gap goes to OCI.
- **Contributions** are the company's cash outflow. **Benefits** are paid by the plan, so they
  reduce assets and the PBO equally.
- A settlement charge is noncash.

**Income taxes.**
- **Tax expense** = current (from the tax return) + deferred.
- **Deferred tax expense** = ΔDTL − ΔDTA.
  - A DTA increase lowers expense; a DTL increase raises it.
  - A **bigger valuation allowance shrinks the DTA, which raises expense.**
- A deferred amount in parentheses is a benefit.
- For "U.S." tax, use the federal and state lines only.

## Cash flow

- **OCF ÷ average current liabilities** measures liquidity. Above 1, operating cash alone
  covers current bills.
- **OCF ÷ CAPEX** measures solvency. Below 1, the company must borrow or issue stock to invest.
- **Free cash flow** = OCF − CAPEX, in dollars.
  - Negative FCF in one year is **not** a bankruptcy warning; it may be growth investment.
  - Watch the trend instead.
- **Accrual vs. cash:** net cash = NI − uncollected revenue + unpaid expenses. Collecting a
  receivable is cash, not revenue.
- **Classifying cash flows:**
  - **Operating:** NI, noncash add-backs (depreciation, stock comp) and working-capital changes.
  - **Investing:** buying or selling long-lived assets and investments.
  - **Financing:** debt, stock, dividends, buybacks, lease principal.

## Managerial accounting: cost behavior (HW#15)

- **Cost estimating equation:** Y = a + bX. Here a is the fixed cost, b is the variable cost
  per unit, and X is the activity.
- **Graph shapes:**
  - Total variable cost is a line rising from zero, and variable cost per unit is flat.
  - Total fixed cost is flat, and average fixed cost per unit is a falling curve.
  - A mixed cost is a line that starts above zero.
  - A flat fee plus a per-unit charge above an allowance is flat, then rising. It is not the
    mixed-cost line.
  - An overtime premium is zero, then rising. A capped cost rises, then goes flat.
  - A step cost looks like stairs.
  - "Valid only within the relevant range" means the dots curve away from the line at both
    ends.
- **Variable or fixed** and **direct or indirect** are two separate questions. A cost can be
  variable and indirect, or fixed and direct (Blaze Pizza).
- **Indifference volume** = (Fixed_new − Fixed_old) ÷ (VC_old − VC_new). Convert every rate
  to a per-unit amount first. Worked examples: Photo Station 31,250 units; Mid-Town 500,000
  copies.

## Cost-volume-profit (HW#16)

| Measure | Formula |
| --- | --- |
| Contribution margin (CM) per unit | Price − variable cost per unit |
| CM ratio | CM ÷ sales |
| Break-even units | Fixed costs ÷ CM per unit (round up) |
| Break-even sales $ | Fixed costs ÷ CM ratio |
| Sales for a target profit | (Fixed costs + target profit) ÷ CM ratio, or ÷ CM per unit for units |
| Margin of safety | Actual (or budgeted) sales − break-even sales; as a %, ÷ actual sales |
| Operating leverage (OL) | CM ÷ pretax net income |
| % change in profit | % change in sales × OL |

- **High-low method:**
  1. Pick the highest and lowest *activity* levels, not the highest and lowest costs.
  2. Variable rate = Δcost ÷ Δactivity.
  3. Fixed cost = total cost at the high point − rate × high activity.

  Microsoft example: $0.49 variable and $21,221 fixed.
- **Sales mix:**
  - Weighted CM per unit uses the unit mix. Weighted CM ratio uses the sales-dollar mix.
  - Break-even comes out as total units, which are then split by the mix.
  - Judge a shift in the mix by CM per unit, not by price (the used-books example).
- **Traps:**
  - Ignore taxes for break-even.
  - Round units up.
  - Not-for-profit versions solve for the client volume or the funding needed, with the same
    algebra.
  - Separate unit-level contribution from project-level contribution.
- **Worked numbers:** Hendrix 787,500; Cliff 1,040,000; Florida Berry OL 1.48.

## Relevant costs for decisions (HW#17)

A cost is relevant only if it is **in the future and differs between the alternatives**.

- **Irrelevant:** sunk costs and fixed costs that don't change.
- **Relevant:** avoidable fixed costs and opportunity costs.
- Never decide with full cost per unit.

| Decision | Rule | Worked example |
| --- | --- | --- |
| Special order | Price − variable cost × units; at capacity, subtract the CM lost on displaced sales | Autoliv +3.6M below capacity, −5.5M at capacity; Nature's Garden −480; Full Belly +4,750 |
| Make or buy | Compare the purchase price with the variable cost plus avoidable fixed cost, and add rent from freed space | Mountain Air −12,500, then +11,500 with $24k rent |
| Sell or process further | Incremental revenue − incremental cost; joint costs before the split-off point are sunk | Rose Hill +1,750 |
| Limited resource | Rank products by CM per unit of the scarce resource, not by CM per unit | Maria Pajet $48 / $35 / $32 per hour, total $6,920 |
| Keep or drop | Lost CM vs. avoidable fixed costs | — |

Always list the nonquantitative factors as well: quality, supplier reliability, customer
relationships and employees.

## Product costing (HW#18)

- **Flow:** raw materials → work in process → finished goods → cost of goods sold (COGS).
- **Overhead:**
  - Predetermined overhead rate = estimated overhead ÷ estimated activity.
  - Applied overhead = rate × *actual* activity.
  - Actual > applied means overhead is **underapplied** (Telecom 4,800).
- **Cost of goods manufactured (COGM):** DM used + DL + applied overhead + beginning WIP −
  ending WIP. COGS = beginning FG + COGM − ending FG. Bridgeview: COGM 90,900, COGS 87,900.
- **Process costing:**
  1. Equivalent units = units completed + ending WIP × % complete. Compute them separately for
     materials and for conversion.
  2. Cost per equivalent unit = cost ÷ equivalent units.
  3. Assign costs to the units transferred out and to ending WIP.

  Port Townsend: 6.70 + 18.00 = 24.70 per unit; transferred 469,300; ending WIP 20,200.
- **Absorption vs. variable costing:**
  - Absorption net income − variable-costing net income = (units produced − units sold) ×
    fixed overhead per unit (Glenview 25,500).
  - Building inventory raises absorption income.
- Use **multiple cost pools** when the costs, or how products use them, are not alike.

## Activity-based costing (HW#19)

- Activity rate = cost pool ÷ total driver quantity. Assigned cost = driver quantity used ×
  rate.
- **Cost hierarchy:**
  - unit-level (machine hours)
  - batch-level (setups)
  - product-level (design)
  - customer-level
  - facility-level (not traced; often left unassigned)
- A single plantwide rate **overcosts high-volume, simple products** and **undercosts
  low-volume, complex ones**. ABC fixes that.

## Service department cost allocation (HW#20)

- **Allocation:** service cost pool × (department's share of the base ÷ total base of the
  departments *receiving* the cost).
- **Choice of base:**
  - employees for HR, administration and the cafeteria
  - square feet for security and building depreciation
  - visits for the nurse
  - machine hours for maintenance
- **Direct method:** ignores services that service departments provide to each other.
- **Step method:**
  - Allocate first the department that serves other service departments the most.
  - A department that is closed gets nothing allocated back to it.
- **Check:** total allocated = total service department costs.
- **Seattle:**
  - Four pools give P1 36,000, P2 26,450, P3 18,050.
  - Rates: $8.05 per DLH and $26.8333 per MH.
- **Brahtz:** changing the base changes which department gets 60%. The choice of base drives
  the answer.

## Pricing, target and Kaizen costing (HW#21)

1. **Required revenue** = variable costs + fixed costs + desired profit. The desired profit
   is often target return % × assets invested.
2. **Markup %:**
   - On variable cost: (fixed + profit) ÷ variable costs.
   - On total cost: profit ÷ total costs.
3. **Price** = cost base × (1 + markup %).

- **Units for a target profit** = (fixed + target profit) ÷ (price − VC per unit).
- Total revenue is the same whichever base you use. Only the markup % changes.
- **Macquarium:**
  - Required revenue $5.1M.
  - Markup 1,175% on variable cost, or 70% on total cost.
  - Price $127.50 an hour.
  - Revenue is split by hours.
- When one price is X% above another, write it as 1.X × P and solve one equation (Spindrift:
  $2.80 and $3.36).
- When costs change, use next year's costs (Colgate: $130 price; 9,125 units at $105). Enter
  a loss with a minus sign.
- **Cost-based pricing:**
  - Pros: it's easy, and it works for new products with no market data.
  - Cons: the cost data may be wrong, and it ignores demand.
- **Target costing vs. Kaizen costing:**

  | | Target costing | Kaizen costing |
  | --- | --- | --- |
  | When | Design stage | Production stage |
  | Starting point | Market price − required profit = allowable cost | Current actual cost |
  | Method | Design the product to hit the cost | Small, continuous cost cuts |

- Targets that are too aggressive demotivate people and lead to corner-cutting on quality.

## Budgeting (HW#22)

The core pattern is **what you need + what you want left over − what you already have**.

| Budget | Formula |
| --- | --- |
| Production (units) | Sales + desired ending FG − beginning FG |
| Materials purchases (units) | Production needs + desired ending RM − beginning RM |
| Merchandise purchases ($) | COGS + desired ending inventory − beginning inventory |
| Cash receipts | Cash sales + collections of this month's, last month's and older credit sales |
| Cash budget | Beginning cash + receipts − disbursements = balance before financing; borrow up to the minimum; repay from the excess |
| Contribution income statement | Sales − variable costs = CM − fixed costs = net income |
| Activity-based budget | Driver quantity × rate, for each activity |

**Rules that trip people up:**

- **Inventory:**
  - Beginning inventory this month = last month's desired ending inventory.
  - In a Total column, ending inventory is the last month's ending, and beginning inventory
    is the first month's beginning.
- **Non-cash items stay out of the cash budget:**
  - Depreciation is a real expense, but it is never a cash payment.
  - Bad debts are an expense, but they are never a cash payment.
  - A note payable used to buy equipment is not cash.
  - These are common distractors.
- **Timing:**
  - Anything paid "the following month" (purchases, rent, dividends) shows up a month later.
    Check the opening balance sheet for what is paid in month 1.
  - Interest accrues monthly (annual rate ÷ 12) even if it is paid only when the loan is
    repaid.
  - Prepaid insurance is expensed evenly, with no cash paid.
- **Financing:**
  - Round borrowing up to the required multiple.
  - **Feasibility is judged month by month.** Any month that ends in a cash deficit makes the
    budget not feasible, even if the period ends positive (Wauconda).
- **Expense budgets vs. the cash budget:** manufacturing and selling-and-administrative
  expense budgets include depreciation. The cash budget uses only the cash portion.
- **Pendleton trap:** COGS grows with volume and with unit cost, but not with selling price.
  Fixed operating expenses grow only with price changes.
- **Graded forms:**
  - Follow the form's rows exactly. A skipped "Total variable costs" row shifts every number.
  - If a dropdown label names two items ("Principal and interest payment"), they go on one
    row.
  - Enter plain numbers, with no commas.
- **Worked results:**
  - Office Depot: borrows 1,400 and 500, repays 1,926.
  - Cubs: net income 230,000, ending cash 170,100.
  - Peyton: borrows 30,000, net income 3,650, total assets 123,500.
  - Electric Monkey: production 18,400 units, ending cash 1,184,565.
  - Rest Inn: 2,340 packages.
  - Campton: ending cash 113,400.

## Standard costs and variances (HW#23)

Actual above standard is **unfavorable (U)**. Actual below standard is **favorable (F)**.

| Variance | Formula |
| --- | --- |
| Materials price | (AP − SP) × actual quantity |
| Materials quantity | (AQ − standard quantity allowed) × SP |
| Labor rate | (AR − SR) × actual hours |
| Labor efficiency | (AH − standard hours allowed) × SR |
| Variable overhead spending | Actual VOH − (actual hours × standard rate) |
| Variable overhead efficiency | (AH − standard hours allowed) × standard VOH rate |
| Fixed overhead budget | Actual fixed OH − budgeted fixed OH |

- **Standard quantity or hours allowed** = *actual output* × standard per unit.
- If only a total cost is given, find the actual price first: total ÷ quantity.
- **Flexible budget:** actual units × standard variable cost, plus budgeted fixed costs. Fixed
  costs are never flexed.
- **Splitting the total variance:**
  - Activity variance = static − flexible. This is volume.
  - Flexible-budget variance = actual − flexible. This is cost control.
  - Together they make the total (static) variance.
  - In one example, $336,000 of a $337,000 "favorable" result was just lower volume. Cost
    control was only $1,000 favorable.
- **Common pairings:**
  - Cheaper material (price F) often brings more waste (quantity U).
  - Less-skilled or lower-paid workers (rate F) often take longer (efficiency U).
- Overhead variances use whatever base overhead is applied on. In Nestlé Purina that is
  machine hours.
- **Worked results:**
  - Tarptent: 2,425 F, 750 U, 925 F, 1,000 U.
  - General Mills: labor 13,440 U, of which 12,160 U is efficiency.
  - Case Products: 7,750 U against the flexible budget.

## Sources

All from Google Drive, "2026 Fall Team / Accounting":

- ACCT Study Guide HW#2.docx, ACCT_Study_Guide_HW3.docx, ACCT_study guide HW #4 .docx,
  ACCT_Study guide HW5.docx, ACCT_Study_Guide_HW6.docx, ACCT HW#7.docx,
  ACCT_study guide HW#8.docx, ACCT study guide HW#9.docx, ACCT study guide HW#10.docx,
  ACCT_Study_Guide_HW#11.docx, ACCT study guide HW#15.docx,
  ACCT study guide HW#16.docx, ACCT study guide HW#16, 17, 18.docx, ACCT study guide HW#19.docx,
  ACCT study guide HW#20.docx, ACCT study guide HW#21.docx, ACCT study guide HW#22.docx,
  ACCT study guide HW#23.docx

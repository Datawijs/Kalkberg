# Step 7: Semantic model and DAX measures

## What

Step 5 and step 6 loaded the tables. This step turns them into a model: the relationships between facts and dimensions, the formats every value is shown in, and the DAX measures that answer the questions in [context.md](../context.md).

| Part | Status |
| --- | --- |
| [Relationships](#1-relationships) | Done |
| [Display locale: English labels, Belgian formats](#2-display-locale-english-labels-belgian-formats) | Done |
| [Measures](#3-measures): 150 measures, a time intelligence calculation group and the [measure catalogue](#4-the-measure-catalogue) | Done |

## How

### 1. Relationships

All relationships follow the same rules:

- **Many-to-one**, from a fact (`*`) to a dimension (`1`).
- **Single direction**: the dimension filters the fact, never the other way around.
- **Facts only connect to dimensions**, never to another fact. Dimensions don't connect to each other either, with one exception (`Email` → `Campaign`).
- Where a fact can join to the same dimension in more than one way, one relationship is active and the others are **inactive**. A measure switches one on with `USERELATIONSHIP` when it needs that view.

#### Active relationships

Each cell names the fact column that points to the dimension. The dimension's key is shown in the header.

| Table | `Date[date]` | `Customer[person_key]` | `Channel[channel_key]` | `Campaign[campaign_key]` | `Product[variant_id]` | `Country[country_code]` |
| --- | --- | --- | --- | --- | --- | --- |
| `Orders` | `order_date` | `person_key` | `order_channel_key` | `order_campaign_key` | | `shipping_country_code` |
| `OrderLines` | `order_date` | `person_key` | `order_channel_key` | `order_campaign_key` | `variant_id` | `shipping_country_code` |
| `Returns` | `order_date` | `person_key` | | | `variant_id` | `shipping_country_code` |
| `OrderTouchpoints` | `order_date` | `person_key` | `channel_key` | `campaign_key` | | `country_code` |
| `CustomerMonthlyRFM` | `month_start` | `person_key` | | | | |
| `MarketingSpend` | `spend_date` | | `channel_key` | `campaign_key` | | |
| `AdPerformance` | `report_date` | | `channel_key` | `campaign_key` | | |
| `WebTraffic` | `traffic_date` | | `channel_key` | `campaign_key` | | `country_code` |
| `EmailSends` | `sent_date` | `person_key` | | | | |
| `Budget` | `month_start` | | `channel_key` | | | |
| `Targets` | `month_start` | | | | | |

Three more active relationships aren't in this table:

| From | To |
| --- | --- |
| `EmailSends[job_id]` | `Email[job_id]` |
| `EmailSends[subscriber_id]` | `Subscriber[subscriber_id]` |
| `Email[campaign_key]` | `Campaign[campaign_key]` |

That makes 40 active relationships.

```mermaid
flowchart LR
    Date([Date])
    Customer([Customer])
    Channel([Channel])
    Campaign([Campaign])
    Product([Product])
    Country([Country])
    Email([Email])
    Subscriber([Subscriber])

    Date --> Orders & OrderLines & Returns & OrderTouchpoints & CustomerMonthlyRFM & MarketingSpend & AdPerformance & WebTraffic & EmailSends & Budget & Targets
    Customer --> Orders & OrderLines & Returns & OrderTouchpoints & CustomerMonthlyRFM & EmailSends
    Channel --> Orders & OrderLines & OrderTouchpoints & MarketingSpend & AdPerformance & WebTraffic & Budget
    Campaign --> Orders & OrderLines & OrderTouchpoints & MarketingSpend & AdPerformance & WebTraffic & Email
    Product --> OrderLines & Returns
    Country --> Orders & OrderLines & Returns & OrderTouchpoints & WebTraffic
    Email --> EmailSends
    Subscriber --> EmailSends
```

The arrows show the direction the filter flows: from the dimension to the fact.

#### Inactive relationships

| From | To | Used for |
| --- | --- | --- |
| `Orders[code_channel_key]` | `Channel[channel_key]` | Influencers: orders by discount code, compared with tracked links (PM7) |
| `Orders[last_click_channel_key]` | `Channel[channel_key]` | The same comparison, the click-based view (PM7) |
| `OrderTouchpoints[touchpoint_date]` | `Date[date]` | Touchpoints in the month of the session instead of the order (PM4) |
| `Returns[requested_date]` | `Date[date]` | Returns per month in which they were requested |
| `Returns[received_date]` | `Date[date]` | Refunds per month (F4): the refund follows the receipt of the parcel |
| `Subscriber[joined_date]` | `Date[date]` | List growth (E1) |
| `Subscriber[unsubscribed_date]` | `Date[date]` | Unsubscribes per month (E1) |
| `Customer[acquisition_channel_key]` | `Channel[channel_key]` | Lifetime value per acquisition channel (M6) |

#### Links that are left out on purpose

| Link | Why not |
| --- | --- |
| `Orders` → `OrderLines`, `Orders` → `OrderTouchpoints`, `OrderLines` → `Returns` | Facts don't filter each other ([see below](#why-no-relationships-between-facts)). The facts carry the order columns they need instead. |
| `Campaign` → `Channel` | Channel would filter `MarketingSpend` both directly and through `Campaign`. `Campaign[channel_key]` stays available as a column. |
| `Customer` → `Country`, `Subscriber` → `Customer` | Same: a second path from `Country` to `Orders`, or from `Customer` to `EmailSends`. |
| `Customer[first_order_date]`, `Product[launched_date]`, `Campaign[first_date]`, `Email[delivered_date]` → `Date` | Date would filter the facts both directly and through the dimension. Cohorts use `Customer[cohort_month]`, and new customers are counted in `Orders` with `is_new_customer_order`. |

#### Columns added to gold for this

Without relationships between facts, two facts need columns they used to get from `Orders` ([step 4](04-gold.md#the-tables)):

| Table | Added | Needed for |
| --- | --- | --- |
| `fct_order_lines` | `order_channel_key`, `order_campaign_key` | Margin per category *and* channel (F2) |
| `fct_order_touchpoints` | `order_date`, `order_net_revenue`, `order_gross_margin` | Attributed revenue per attribution model (PM3), shown in the month of the order |

`fct_orders` is built from the order lines and the touchpoints, so these two facts can't read from it directly: that would be a loop. Their logic moved to two intermediate models (`int_order_lines`, `int_order_touchpoints`) in the schema `gold_intermediate`. `fct_orders` is built from those, and the two gold facts are the intermediate model plus the columns of their order. A new test, `assert_attributed_revenue_adds_up_to_revenue`, checks that the revenue attributed to the touchpoints adds up to the revenue of the orders in every month and every model.

`fct_email_sends` also got six columns for E8: `sent_hour`, `sent_weekday`, `first_opened_hour`, `first_opened_weekday`, `first_clicked_hour` and `first_clicked_weekday`. Hour is 0–23 and weekday is the ISO weekday (1 = Monday), all in Belgian time. The timestamps were already there, but a report can't group by the hour of a date-time column without a calculated column. Gold is where we derive columns, so they were added there ([Email\Time of day](#emailtime-of-day)).

### 2. Display locale: English labels, Belgian formats

The report shows English labels with Belgian dates and numbers: `31/03/2026` and `1.234,56` ([conventions](README.md#conventions-in-these-documents)). Three settings are involved, and only one of them controls the display:

| Setting | Where | Value | What it does |
| --- | --- | --- | --- |
| Locale for import | **File > Options and settings > Options > Current file > Regional settings** | Dutch (Belgium) | How Power Query *reads* text as dates and numbers ([step 5](05-powerbi-connection.md#3-file-settings-once-for-this-file)). |
| Model language | `culture` in [`model.tmdl`](../powerbi/kalkberg.SemanticModel/definition/model.tmdl) | `en-US` | How text is sorted and compared. It doesn't affect how values are shown, and it can't be changed once the model exists. |
| **Default format string locale for dates and numbers** | **File > Options and settings > Options > Current file > Regional settings** | **Dutch (Belgium)** | How dates and numbers are *shown* in visuals, whatever the viewer's browser or Windows settings are. Stored in the report as `settings.locale` in [`report.json`](../powerbi/kalkberg.Report/definition/report.json), so it applies in Power BI Desktop and in the service. |

The format string locale offers no *English (Belgium)*. English (United Kingdom) has the right dates but writes numbers as `1,234.56`, so the report uses **Dutch (Belgium)**: exactly the Belgian dates and numbers. That locale writes month and weekday names in Dutch (`maart`, `ma`), so the labels stay English because of how the model is built:

- **Date columns** use `Short Date` (`31/03/2026`), and date-time columns use `General Date` (`31/03/2026 14:05:00`). Both follow the locale and contain no names. Formats that write out names, such as `Long Date` or `mmmm yyyy`, are not used.
- **Month and weekday labels** come from the text columns of `Date` (`month_name`, `month_short`, `year_month`, `weekday_name`). dbt writes them in English, so they don't depend on the locale. `weekday_name` is sorted by `weekday_number`, so the weekdays run from Monday to Sunday instead of alphabetically.
- **Measures** use format strings such as `#,0` and `#,0.00` ([section 3](#format-strings)). In a format string the `,` and `.` are placeholders: Dutch (Belgium) shows them as `1.234,56`.

> [!NOTE]
> Without the format string locale, Power BI Desktop takes the formatting from the Windows region settings, and the service takes it from the viewer's browser language. The same report would then show `03/31/2026` to one person and `31/03/2026` to another.

### 3. Measures

The measures answer the questions in [context.md](../context.md). They only add up, count, divide and compare periods: every business rule (what revenue is, who is a new customer, which channel gets an order) was already decided in gold ([step 4](04-gold.md#why-decide-business-rules-in-gold-not-in-dax)).

Five new tables hold them and their helpers, written straight into the model's TMDL files:

| Table | File | What it is |
| --- | --- | --- |
| `_Measures` | [`_Measures.tmdl`](../powerbi/kalkberg.SemanticModel/definition/tables/_Measures.tmdl) | All 150 measures. The table has one hidden column and no data, so Power BI shows it as a measure table at the top of the field list. |
| `TimeIntelligence` | [`TimeIntelligence.tmdl`](../powerbi/kalkberg.SemanticModel/definition/tables/TimeIntelligence.tmdl) | A calculation group that turns any measure into last year's value, the change or the year to date ([below](#time-intelligence-the-timeintelligence-calculation-group)). |
| `MonthsSinceFirstOrder` | [`MonthsSinceFirstOrder.tmdl`](../powerbi/kalkberg.SemanticModel/definition/tables/MonthsSinceFirstOrder.tmdl) | The numbers 0 to 35, the columns of the cohort retention triangle (C2). Not related to any table. |
| `EmailHourOfWeek` | [`EmailHourOfWeek.tmdl`](../powerbi/kalkberg.SemanticModel/definition/tables/EmailHourOfWeek.tmdl) | The 168 hours of a week (`hour_label` 00:00–23:00 × `weekday_name` Monday–Sunday), the axes of the email time-of-day heatmap (E8). Not related to any table. |
| `BasketProduct` | [`BasketProduct.tmdl`](../powerbi/kalkberg.SemanticModel/definition/tables/BasketProduct.tmdl) | A second copy of the products, one row per product: the *other* product of the basket analysis (C4). Not related to any table. |

In [`model.tmdl`](../powerbi/kalkberg.SemanticModel/definition/model.tmdl), **discourage implicit measures** is switched on (`discourageImplicitMeasures`). A numeric column dragged into a visual is no longer summed automatically. Every number in the report comes from a measure, and calculation groups require it.

#### Display folders

The measures are grouped by business area, in the order a report reader thinks about them:

| Folder | Measures | Based on | Questions |
| --- | --- | --- | --- |
| Sales | 12 | `Orders` | M1, C8 |
| Customers | 11 | `Orders` | M1, M5, C1, C9 |
| Customers\Lifetime | 10 | `Customer` | M6, C1, PM9, E7 |
| Customers\Cohorts | 3 | `Customer`, `Orders` | C2 |
| Customers\RFM | 2 | `CustomerMonthlyRFM` | C3 |
| Marketing | 8 | `MarketingSpend`, `Orders` | M3, M4, M8, PM7, PM8 |
| Marketing\Budget and targets | 9 | `Budget`, `Targets` | M2, F1 |
| Advertising | 11 | `AdPerformance` | PM1, PM2, PM5, PM6 |
| Attribution | 12 | `OrderTouchpoints`, `Orders` | PM3, PM7 |
| Attribution\Journeys | 5 | `Orders`, `OrderTouchpoints` | PM4, D2 |
| Web traffic | 9 | `WebTraffic` | PM10, D1 |
| Email | 18 | `EmailSends` | E2, E3, E5, E6, E9 |
| Email\Subscribers | 5 | `Subscriber` | E1 |
| Email\Time of day | 7 | `EmailSends`, `EmailHourOfWeek` | E8 |
| Products and returns | 12 | `OrderLines`, `Returns` | C4–C7 |
| Products and returns\Basket | 4 | `OrderLines`, `BasketProduct` | C4 |
| Finance | 11 | `Orders`, `OrderLines`, `Returns` | F2–F5 |
| Helpers | 1 (hidden) | `Date` | |

#### The rules every measure follows

| Rule | Example | Why |
| --- | --- | --- |
| **Cancelled orders are filtered out in every order and line measure** | `KEEPFILTERS ( Orders[is_cancelled] = FALSE )` | Gold keeps cancelled orders, with their amounts, so they can be counted ([step 4](04-gold.md#revenue-and-margin)). 5.468 orders worth €563.701 would otherwise be revenue. `OrderTouchpoints`, `CustomerMonthlyRFM`, `EmailSends` and `Customer` already leave them out in gold. |
| **Filters inside `CALCULATE` use `KEEPFILTERS`** | `CALCULATE ( [Orders], KEEPFILTERS ( Orders[is_guest_order] = TRUE ) )` | Without it, the measure would replace a filter the report sets on the same column. A slicer on `is_cancelled = TRUE` would then still show the orders that were not cancelled. With `KEEPFILTERS`, both filters apply. |
| **Every division uses `DIVIDE`** | `DIVIDE ( [Order value], [Orders] )` | It returns blank instead of an error when the denominator is zero or blank, so a channel without cost shows no ROAS instead of infinity. |
| **Ratios are built from other measures** | `ROAS = DIVIDE ( [Net revenue], [Marketing cost] )` | A definition lives in one measure. When the definition of net revenue changes, ROAS follows. |
| **Column references name their table, measure references don't** | `SUM ( Orders[net_revenue] )`, `[Net revenue]` | Anyone reading the code can tell at once whether something is a column or a measure. |
| **Variables for anything used twice or worth a name** | `VAR LastDataDate = [Last data date]` | The value is computed once and the code reads as steps. |
| **Every measure has a description** | `/// The headline revenue: ...` | The description is shown as a tooltip in the field list, so a report builder doesn't need this document to pick the right measure. |
| **Every measure has a format string** | `€ #,0;-€ #,0;€ #,0` | The same number always looks the same, in every visual ([below](#format-strings)). |
| **Only additive numbers are summed** | No measure on `AdPerformance[reach]` or `WebTraffic[users]` | Reach and users count unique people per day. The same person on two days would be counted twice, so a sum over a month is wrong. |
| **Inactive relationships are switched on inside the measure** | `USERELATIONSHIP ( Returns[received_date], 'Date'[date] )` | The report builder picks *Refunds by refund date* instead of having to know which relationship to activate. |

#### Format strings

| Kind | Format string | Shown as |
| --- | --- | --- |
| Count | `#,0` | 1.234 |
| Amount | `€ #,0;-€ #,0;€ #,0` | € 1.234 |
| Amount per unit (AOV, CAC, CPC, CLV) | `€ #,0.00;-€ #,0.00;€ #,0.00` | € 107,09 |
| Share | `0.0%;-0.0%;0.0%` (or `0.00%` for small rates such as CTR) | 46,0% |
| Difference in % | `+0.0%;-0.0%;0.0%` | +64,1% |
| Ratio (ROAS) and averages | `#,0.00` | 8,44 |
| Days | `#,0.0` | 90,2 |

#### The data period

The data runs from 01/11/2023 to 31/10/2026 (`Date[is_in_data_period]`). Measures that compare with a plan, take a snapshot or look ahead respect that period, so the months after 31/10/2026 don't look like months without sales:

- **Budget and targets** cover whole years. Their achievement measures only use the months within the data period.
- **Snapshots** (subscribers, RFM segments) stop at the last day with data and are blank for later periods.
- **Comparisons with last year** only count when last year has data for every day ([below](#time-intelligence-the-timeintelligence-calculation-group)).

The hidden helper `[Last data date]` returns the last day of the data period, so no date is hard-coded:

```dax
Last data date =
CALCULATE (
    MAX ( 'Date'[date] ),
    REMOVEFILTERS ( 'Date' ),
    'Date'[is_in_data_period] = TRUE
)
```

#### Time intelligence: the TimeIntelligence calculation group

Instead of a *PY*, *YoY* and *YTD* version of every measure (150 × 6 measures), one calculation group applies those calculations to any measure. Put `TimeIntelligence[calculation]` on the columns of a matrix, or filter a card on one item.

| Item | What it returns |
| --- | --- |
| Current | The measure as it is. |
| PY | The same dates one year earlier. |
| YoY | Current − PY. |
| YoY % | (Current − PY) / PY, formatted as `+0.0%`. |
| YTD | From 1 January to the last day of the period. |
| PY YTD | The YTD of the same dates one year earlier. |
| YTD YoY % | (YTD − PY YTD) / PY YTD. |

The data starts on 01/11/2023 and ends on 31/10/2026, so a plain `SAMEPERIODLASTYEAR` would compare 2024 with two months of 2023, and 2026 (ten months) with the whole of 2025. The PY item prevents both:

```dax
PY =
VAR CurrentDates =
    CALCULATETABLE ( VALUES ( 'Date'[date] ), 'Date'[is_in_data_period] = TRUE )
VAR PreviousDates =
    CALCULATETABLE ( DATEADD ( 'Date'[date], -1, YEAR ), CurrentDates )
VAR PreviousDays = COUNTROWS ( PreviousDates )
VAR PreviousDaysWithData =
    CALCULATE ( COUNTROWS ( 'Date' ), PreviousDates, 'Date'[is_in_data_period] = TRUE )
RETURN
    IF (
        PreviousDays > 0 && PreviousDaysWithData = PreviousDays,
        CALCULATE ( SELECTEDMEASURE (), PreviousDates )
    )
```

1. `CurrentDates` keeps the selected days that have data. For 2026 that is 01/01 to 31/10.
2. `PreviousDates` shifts them back one year: 01/01/2025 to 31/10/2025.
3. The value is only returned when *every* one of those previous days has data. For 2024 the previous year is 2023, which has data for 61 of 365 days, so PY is blank and so are YoY and YoY %.

| Selection | Current | PY | Why |
| --- | --- | --- | --- |
| 2024 | 2024 | blank | 2023 only has November and December |
| November 2024 | November 2024 | November 2023 | November 2023 is complete |
| 2026 | 01/01–31/10/2026 | 01/01–31/10/2025 | Like for like: both ten months |
| November 2026 | blank | blank | After the end of the data |

YoY and YoY % refer to the PY item (`CALCULATE ( SELECTEDMEASURE (), TimeIntelligence[calculation] = "PY" )`), so the rule is written once. Measures that don't depend on dates, such as lifetime value, return the same value for every item.

### 4. The measure catalogue

Every measure, per display folder: what it shows, and how it is calculated. The same text, shorter, is the measure's description in the model. *Not cancelled* means the measure filters `is_cancelled = FALSE` ([the rules](#the-rules-every-measure-follows)). Measures whose logic needs more than one line are shown in DAX below their table.

#### Sales

| Measure | What it shows | How it works |
| --- | --- | --- |
| Orders | Orders that were not cancelled | `COUNTROWS ( Orders )`, not cancelled |
| Order value | What customers paid at checkout: incl. VAT and shipping, before refunds | `SUM ( Orders[order_total] )`, not cancelled |
| Refunds | Money refunded, in the month of the original order | `SUM ( Orders[refund_amount] )`, not cancelled. See *Refunds by refund date* for the month the money went out. |
| Net revenue | **The headline revenue**: order value minus refunds, incl. VAT, shipping and gift card sales | `SUM ( Orders[net_revenue] )`, not cancelled. Attribution, email revenue and ROAS use the same amount. |
| Gift card sales | Gift cards sold: part of the order value, but not revenue until used (F6) | `SUM ( Orders[gift_card_amount] )`, not cancelled |
| Net revenue excl. gift cards | The revenue finance recognises in the period | `[Net revenue] - [Gift card sales]` |
| Average order value | Average paid per order at checkout (M1, C8) | `DIVIDE ( [Order value], [Orders] )`. Before refunds, because AOV describes the basket at checkout. |
| Items per order | Average number of items per order | `SUM ( Orders[items] )` (not cancelled) / `[Orders]` |
| Cancelled orders | Orders that were cancelled | `COUNTROWS ( Orders )` with `is_cancelled = TRUE` |
| Cancellation rate | Share of all placed orders that was cancelled | `[Cancelled orders] / ( [Orders] + [Cancelled orders] )` |
| Orders with shipping fee | Orders below the free-shipping threshold (C8) | `[Orders]` with `shipping_fee > 0` |
| Orders with shipping fee % | Their share of all orders (C8) | `DIVIDE ( [Orders with shipping fee], [Orders] )` |

#### Customers

These measures count people *in the orders of the period*, so they follow the date, channel and country of the order.

| Measure | What it shows | How it works |
| --- | --- | --- |
| New customers | People whose first order falls in the period (M1, M4) | `COUNTROWS ( Orders )` with `is_new_customer_order = TRUE`. Gold sets that flag on a person's first order that was not cancelled. |
| Buying customers | Different people with an order in the period | `DISTINCTCOUNT ( Orders[person_key] )`, not cancelled |
| Returning customers | Different people with a repeat order in the period | `DISTINCTCOUNT ( Orders[person_key] )` with `customer_order_number > 1`. Someone whose first and second order fall in the same month is both new and returning. |
| Net revenue new customers | Net revenue of first orders (M5) | `[Net revenue]` with `is_new_customer_order = TRUE` |
| Net revenue returning customers | Net revenue of repeat orders (M5) | `[Net revenue]` with `customer_order_number > 1` |
| Net revenue new customers % | Share of net revenue from first orders (M5) | `DIVIDE ( [Net revenue new customers], [Net revenue] )` |
| Guest orders | Orders without a shop account (C9) | `[Orders]` with `is_guest_order = TRUE` |
| Guest orders % | Their share of all orders (C9) | `DIVIDE ( [Guest orders], [Orders] )` |
| Guest orders by returning customers % | Guest orders from people who had ordered before: guests who are not really new (C9) | `[Guest orders]` with `customer_order_number > 1`, divided by `[Guest orders]`. This works because gold links guest orders to the person by email (decision 0004). |
| Average days between orders | Average days between a repeat order and the previous order | `AVERAGE ( Orders[days_since_previous_order] )`, not cancelled. Gold leaves the column empty for first orders, so they don't count. |
| Average days to second order | Average days from the first to the second order (C1) | The same average, only for `customer_order_number = 2`. Dated by the second order. |

#### Customers\Lifetime

These measures read the `Customer` dimension: one row per person, with lifetime numbers from gold. They are not affected by dates (use `Customer[cohort_month]` for the month of the first order). **A filter on `Channel` means the acquisition channel**: the measures switch on the inactive relationship `Customer[acquisition_channel_key]` → `Channel`. Without it, every channel would show the same value, because `Channel` doesn't filter `Customer` otherwise.

```dax
Customers =
CALCULATE (
    COUNTROWS ( Customer ),
    KEEPFILTERS ( Customer[is_customer] = TRUE ),
    USERELATIONSHIP ( Customer[acquisition_channel_key], Channel[channel_key] )
)
```

| Measure | What it shows | How it works |
| --- | --- | --- |
| Customers | People with at least one order that was not cancelled | The DAX above: `Customer` rows with `is_customer = TRUE` |
| Repeat customers | Customers with two or more orders over their lifetime (C1) | `[Customers]` with `lifetime_orders >= 2` |
| Repeat customer rate | Their share of all customers (C1) | `DIVIDE ( [Repeat customers], [Customers] )`. Older cohorts had more time to come back, so compare channels with the 12-month rate. |
| 12-month repeat rate | Share of customers who ordered again within 365 days of their first order (PM9) | Only customers with `is_clv_12m_complete = TRUE`: those with `orders_first_12m >= 2` divided by all of them. Every customer gets the same 12 months, so cohorts and channels can be compared. |
| Average orders per customer | Lifetime orders per customer (E7) | `AVERAGE ( Customer[lifetime_orders] )` for customers. Split by `Customer[is_subscriber]` to see whether subscribers buy more often. |
| CLV 12 months | Average net revenue per customer in the 365 days from the first order (M6) | `AVERAGE ( Customer[clv_12m_net_revenue] )`, only `is_clv_12m_complete = TRUE` |
| CLV 24 months | The same over 730 days (M6) | `AVERAGE ( Customer[clv_24m_net_revenue] )`, only `is_clv_24m_complete = TRUE` |
| CLV 12 months gross margin | Average gross margin per customer in the first 365 days (M6, PM8) | `AVERAGE ( Customer[clv_12m_gross_margin] )`, only complete customers |
| CLV 24 months gross margin | The same over 730 days | `AVERAGE ( Customer[clv_24m_gross_margin] )`, only complete customers |
| Customers who subscribe % | Share of customers who are also an email subscriber (E7) | `[Customers]` with `is_subscriber = TRUE`, divided by `[Customers]` |

Lifetime value only counts customers whose window is complete: someone who first ordered in September 2026 has had one month, not twelve. Averaging them in would pull the value down more for every recent month, and channels that grew recently would look worse.

#### Customers\Cohorts

The retention triangle (C2) puts `Customer[cohort_month]` on the rows and `MonthsSinceFirstOrder[months_since_first_order]` on the columns. Month 0 is the month of the first order, so its retention is always 100%.

| Measure | What it shows | How it works |
| --- | --- | --- |
| Cohort customers | Customers in the cohorts that have reached month *n* | `[Customers]` summed over the cohorts whose month *n* ended on or before the last data date |
| Retained customers | Customers of a cohort who ordered in the *n*-th month after their first order | See the DAX below |
| Retention rate | Retained customers / cohort customers | `DIVIDE ( [Retained customers], [Cohort customers] )` |

```dax
Retained customers =
VAR MonthsSince = SELECTEDVALUE ( MonthsSinceFirstOrder[months_since_first_order] )
VAR LastDataDate = [Last data date]
VAR Cohorts =
    FILTER (
        VALUES ( Customer[cohort_month] ),
        NOT ISBLANK ( Customer[cohort_month] )
            && EOMONTH ( Customer[cohort_month], MonthsSince ) <= LastDataDate
    )
RETURN
    IF (
        NOT ISBLANK ( MonthsSince ),
        SUMX (
            Cohorts,
            VAR MonthStart = EDATE ( Customer[cohort_month], MonthsSince )
            RETURN
                CALCULATE (
                    DISTINCTCOUNT ( Orders[person_key] ),
                    KEEPFILTERS ( Orders[is_cancelled] = FALSE ),
                    DATESBETWEEN ( 'Date'[date], MonthStart, EOMONTH ( MonthStart, 0 ) ),
                    USERELATIONSHIP ( Customer[acquisition_channel_key], Channel[channel_key] ),
                    CROSSFILTER ( Orders[order_channel_key], Channel[channel_key], NONE )
                )
        )
    )
```

1. For every cohort in the context, the measure finds the month *n* months after the cohort month.
2. It counts the customers of that cohort with an order in that month. `DATESBETWEEN` replaces the report's date filter: the triangle has its own time axis.
3. Cohorts whose month *n* isn't over yet are left out, both here and in *Cohort customers*. The October 2026 cohort has month 0 and nothing else.
4. A `Channel` filter means the acquisition channel, as in the lifetime measures. `CROSSFILTER ... NONE` switches the order's own channel off. Otherwise `Channel` would reach `Orders` both directly and through `Customer`, and a customer acquired by paid search who came back through email would disappear from both channels.

#### Customers\RFM

| Measure | What it shows | How it works |
| --- | --- | --- |
| RFM customers | Customers per RFM segment at the end of the last month of the period (C3) | A snapshot, see below |
| RFM customers moved segment | Customers whose segment differs from the month before (C3) | `[RFM customers]` with `segment <> previous_segment` and `previous_segment` not blank. Put `previous_segment` on the rows and `segment` on the columns to see the movements. |

```dax
RFM customers =
VAR LastDataDate = [Last data date]
VAR EndDate = MIN ( MAX ( 'Date'[date] ), LastDataDate )
VAR SnapshotMonth = DATE ( YEAR ( EndDate ), MONTH ( EndDate ), 1 )
RETURN
    IF (
        MIN ( 'Date'[date] ) <= LastDataDate,
        CALCULATE ( COUNTROWS ( CustomerMonthlyRFM ), 'Date'[date] = SnapshotMonth )
    )
```

`CustomerMonthlyRFM` has a row per customer *per month*, so adding up the months of a year would count every customer twelve times. The measure is **semi-additive**: it takes the last month of the selection (for 2025, December 2025) and counts the customers in that one snapshot. Filtering `'Date'[date]` removes the other filters on `Date`, because `Date` is marked as the date table.

#### Marketing

| Measure | What it shows | How it works |
| --- | --- | --- |
| Marketing cost | All marketing cost: platform cost, influencer fees, affiliate commission estimate and the email and SEO budget estimate (M3, F1) | `SUM ( MarketingSpend[cost] )` |
| Estimated marketing cost | The part that is an estimate (F7) | `[Marketing cost]` with `is_estimated = TRUE` |
| Estimated marketing cost % | Its share of the marketing cost (F7) | `DIVIDE ( [Estimated marketing cost], [Marketing cost] )` |
| ROAS | Net revenue per euro of marketing cost. In total it is the blended return (M3); per channel or campaign it uses the order's channel and campaign | `DIVIDE ( [Net revenue], [Marketing cost] )`. Blank for channels without cost (direct, organic social, referral, unattributed). |
| CAC | Customer acquisition cost (M4) | `DIVIDE ( [Marketing cost], [New customers] )`. A first order's channel is the customer's acquisition channel, so per channel this is the cost of the channel / the customers it acquired. |
| Cost per order | Marketing cost per order (PM1) | `DIVIDE ( [Marketing cost], [Orders] )` |
| Marketing cost % of net revenue | Marketing cost as a share of net revenue, the inverse of ROAS | `DIVIDE ( [Marketing cost], [Net revenue] )` |
| Gross margin after marketing cost | What a channel earns once its own cost is paid (PM7, PM8) | `[Gross margin] - [Marketing cost]`. For affiliates: the margin already includes their discount codes, and the cost is the commission. |

#### Marketing\Budget and targets

| Measure | What it shows | How it works |
| --- | --- | --- |
| Budget | The marketing budget, with the revised Q4 2025 Meta budget (F1) | `SUM ( Budget[budget] )`. Covers the whole budget year. |
| Original budget | The budget as first approved (F1) | `SUM ( Budget[original_budget] )` |
| Budget to date | The budget of the months within the data period | `[Budget]` with `Date[is_in_data_period] = TRUE`. For 2026 that is January to October. |
| Budget variance | Actual minus budget: positive is overspend (F1) | `[Marketing cost] - [Budget to date]` |
| Budget used % | Actual as a share of budget (F1) | `DIVIDE ( [Marketing cost], [Budget to date] )` |
| Revenue target | The monthly revenue target (M2) | `SUM ( Targets[revenue_target] )` |
| Revenue target achieved % | Order value as a share of the target of the months within the data period (M2) | `DIVIDE ( [Order value], [Revenue target] )`, the target limited to the data period. Why order value: [see below](#why-the-revenue-target-is-compared-with-order-value). |
| New customers target | The monthly new-customer target (M2) | `SUM ( Targets[new_customers_target] )` |
| New customers target achieved % | New customers as a share of the target (M2) | `DIVIDE ( [New customers], [New customers target] )`, the target limited to the data period |

Budget and targets are stored on the first day of the month. Show them per month, quarter or year, not per day.

#### Advertising

Numbers as Google Ads and Meta report them, from `AdPerformance` (one row per day, campaign and ad set).

| Measure | What it shows | How it works |
| --- | --- | --- |
| Ad cost | Cost reported by the platforms (PM1) | `SUM ( AdPerformance[cost] )`. Equal to the marketing cost of paid search and paid social (tested in gold), but also available per ad set. |
| Ad impressions | Impressions | `SUM ( AdPerformance[impressions] )` |
| Ad clicks | Clicks | `SUM ( AdPerformance[clicks] )` |
| CTR | Click-through rate | `DIVIDE ( [Ad clicks], [Ad impressions] )` |
| CPC | Cost per click (PM1) | `DIVIDE ( [Ad cost], [Ad clicks] )` |
| CPM | Cost per 1.000 impressions | `DIVIDE ( [Ad cost], [Ad impressions] ) * 1000` |
| Platform conversions | Conversions as the platforms count them, with their own attribution (PM2) | `SUM ( AdPerformance[platform_conversions] )`. Meta has days without conversions (`is_conversions_missing`). |
| Platform conversion value | Conversion value as the platforms report it (PM2) | `SUM ( AdPerformance[platform_conversion_value] )` |
| Platform ROAS | The return the platforms claim | `DIVIDE ( [Platform conversion value], [Ad cost] )`. Compare with ROAS, which uses the shop's own orders. |
| Cost per platform conversion | Ad cost per platform conversion | `DIVIDE ( [Ad cost], [Platform conversions] )` |
| Platform conversions vs orders % | How many more conversions the platforms claim than the shop has orders in the same channels (PM2, D1) | See the DAX below |

```dax
Platform conversions vs orders % =
VAR PlatformConversions = [Platform conversions]
VAR ShopOrders =
    CALCULATE (
        [Orders],
        KEEPFILTERS ( TREATAS ( VALUES ( AdPerformance[channel_key] ), Channel[channel_key] ) )
    )
RETURN
    IF (
        NOT ISBLANK ( PlatformConversions ),
        DIVIDE ( PlatformConversions - ShopOrders, ShopOrders )
    )
```

`TREATAS` limits the shop's orders to the channels that have ad data in the current selection: paid search and paid social. Without it, the total row would compare the platforms with *all* orders, including email and direct, and show −61% instead of +60%.

#### Attribution

`OrderTouchpoints` has one row per order and session in its journey, with a weight per model. The weights of an order add up to 1 in every model, so every model adds up to the same total revenue ([step 4](04-gold.md#journeys-and-attribution)). A `Channel` filter means the channel of the touchpoint.

| Measure | What it shows | How it works |
| --- | --- | --- |
| Attributed revenue first click | Net revenue, 100% to the first touchpoint (PM3) | `SUMX ( OrderTouchpoints, [weight_first_click] * [order_net_revenue] )` |
| Attributed revenue last click | Net revenue, 100% to the last touchpoint (PM3) | The same with `weight_last_click` |
| Attributed revenue linear | Net revenue, equal shares per touchpoint (PM3) | The same with `weight_linear` |
| Attributed revenue position based | Net revenue, 40% first, 40% last, 20% for the ones in between (PM3) | The same with `weight_position_based` |
| Attributed orders first click | Orders under the first-click model (PM3) | `SUM ( OrderTouchpoints[weight_first_click] )`: an order shared by two touchpoints counts half for each |
| Attributed orders last click | Orders under the last-click model | `SUM` of `weight_last_click` |
| Attributed orders linear | Orders under the linear model | `SUM` of `weight_linear` |
| Attributed orders position based | Orders under the position-based model | `SUM` of `weight_position_based` |
| Orders by discount code | Orders per channel by discount code only (PM7) | `[Orders]` with `USERELATIONSHIP ( Orders[code_channel_key], Channel[channel_key] )`. Only influencer and affiliate have a value. |
| Orders by last click | Orders per channel by the last non-direct GA4 click only (PM7) | `[Orders]` with `USERELATIONSHIP ( Orders[last_click_channel_key], Channel[channel_key] )` |
| Net revenue by discount code | Net revenue per channel by discount code (PM7) | `[Net revenue]` through `code_channel_key` |
| Net revenue by last click | Net revenue per channel by the last click (PM7) | `[Net revenue]` through `last_click_channel_key` |

Put *Orders*, *Orders by discount code* and *Orders by last click* next to each other per channel to compare tracked links with discount codes (PM7). *Orders* uses the order's channel, which takes the code first.

#### Attribution\Journeys

| Measure | What it shows | How it works |
| --- | --- | --- |
| Orders tracked in GA4 % | Share of orders that GA4 recorded as a purchase (D2) | `[Orders]` with `is_tracked_in_ga4 = TRUE`, divided by `[Orders]` |
| Orders with a journey % | Share of orders with at least one GA4 session before them (D2) | `[Orders]` with `sessions_in_journey > 0`, divided by `[Orders]` |
| Average sessions per journey | Sessions before an order, for orders with a journey (PM4) | `AVERAGE ( Orders[sessions_in_journey] )` for orders with sessions. Split first and repeat orders with `is_new_customer_order`. |
| Average channels per journey | Different channels before an order (PM4) | `AVERAGE ( Orders[channels_in_journey] )` for orders with sessions |
| Average journey days | Days from the first session of a journey to the order (PM4) | `AVERAGE ( OrderTouchpoints[days_before_order] )` for the first touchpoint (`touchpoint_number = 1`) of type `session`. Per channel: the journeys that started with that channel. |

#### Web traffic

GA4 only sees visitors who accept analytics cookies (GA-06). Use these measures for rates and shares; the shop's measures for orders and revenue.

| Measure | What it shows | How it works |
| --- | --- | --- |
| Sessions | Website sessions | `SUM ( WebTraffic[sessions] )` |
| New users | New users per day as GA4 reports them | `SUM ( WebTraffic[new_users] )`. A user is new only once, so this adds up; total users don't, and have no measure. |
| Engaged sessions | Sessions GA4 counts as engaged | `SUM ( WebTraffic[engaged_sessions] )` |
| Engagement rate | Share of sessions that were engaged | `DIVIDE ( [Engaged sessions], [Sessions] )` |
| Add-to-cart rate | Add-to-cart events per session | `SUM ( WebTraffic[add_to_carts] ) / [Sessions]`. GA4 counts events, so a session with two add-to-carts counts twice. |
| GA4 purchases | Purchases recorded by GA4, duplicates counted once (GA-05) | `SUM ( WebTraffic[purchases] )` |
| GA4 purchase value | Purchase value recorded by GA4 | `SUM ( WebTraffic[purchase_value] )` |
| Conversion rate | Purchases per session, for the five shipping countries (PM10) | `DIVIDE ( [GA4 purchases], [Sessions] )` with `is_shipping_country = TRUE`: visitors from the US or the UK can't order (GA-04) |
| GA4 purchases vs orders % | How many fewer purchases GA4 records than the shop has orders (D1) | `DIVIDE ( [GA4 purchases] - [Orders], [Orders] )`. Around −17%: the orders without cookie consent. |

#### Email

From `EmailSends`, one row per email sent, dated by the send.

| Measure | What it shows | How it works |
| --- | --- | --- |
| Sends | Emails sent | `COUNTROWS ( EmailSends )` |
| Delivered sends | Sends that didn't bounce | `COUNTROWS` with `is_delivered = TRUE` |
| Delivery rate | Delivered / sent (E2) | `DIVIDE ( [Delivered sends], [Sends] )` |
| Bounced sends | Sends that bounced (E1) | `COUNTROWS` with `is_bounced = TRUE` |
| Bounce rate | Bounced / sent | `DIVIDE ( [Bounced sends], [Sends] )` |
| Opened sends | Sends opened at least once | `COUNTROWS` with `is_opened = TRUE` |
| Open rate | Opened / delivered (E2) | `DIVIDE ( [Opened sends], [Delivered sends] )`. Inflated by automatic opens (E6). |
| Open rate excl. iCloud | The open rate without iCloud addresses (E6) | `[Open rate]` with `is_icloud_address = FALSE`. Apple opens these mails automatically (MC-06). |
| Opens from iCloud % | Share of the opens that went to an iCloud address (E6) | `[Opened sends]` with `is_icloud_address = TRUE`, divided by `[Opened sends]` |
| Clicked sends | Sends with at least one click | `COUNTROWS` with `is_clicked = TRUE` |
| Click rate | Clicked / delivered (E2). More reliable than the open rate | `DIVIDE ( [Clicked sends], [Delivered sends] )` |
| Click-to-open rate | Clicked / opened | `DIVIDE ( [Clicked sends], [Opened sends] )` |
| Unsubscribed sends | Sends the subscriber unsubscribed from | `COUNTROWS` with `is_unsubscribed = TRUE` |
| Unsubscribe rate | Unsubscribed / delivered (E2) | `DIVIDE ( [Unsubscribed sends], [Delivered sends] )` |
| Email orders | Orders that belong to an email: a click in the send at most 72 hours before the order (E3) | `SUM ( EmailSends[attributed_orders] )` |
| Email new customers | First orders that belong to an email (E3) | `SUM ( EmailSends[attributed_new_customer_orders] )` |
| Email revenue | Net revenue of those orders (E3) | `SUM ( EmailSends[attributed_net_revenue] )` |
| Email revenue per send | Email revenue per email sent (E3, E5) | `DIVIDE ( [Email revenue], [Sends] )` |

Email revenue is dated by the send, not by the order: an order on 2 April after a newsletter of 31 March counts for March. Every order belongs to at most one send, so email revenue never adds up to more than net revenue. Slice by `Email[journey_name]`, `Email[send_type]` or `Email[email_language]` for E3 and E9.

#### Email\Time of day

When people open and click (E8), and which send time works best. `EmailSends` has three times: when the email was sent, when it was first opened and when it was first clicked. `EmailHourOfWeek` is one hour-and-weekday axis for all three. It is not related to `EmailSends`. Each measure applies it to one of the times with `TREATAS`:

```dax
Clicked sends by click time =
CALCULATE (
    [Clicked sends],
    TREATAS (
        SUMMARIZE ( EmailHourOfWeek, EmailHourOfWeek[hour], EmailHourOfWeek[weekday_number] ),
        EmailSends[first_clicked_hour],
        EmailSends[first_clicked_weekday]
    )
)
```

| Measure | What it shows | How it works |
| --- | --- | --- |
| Sends by send time | Sends by the hour and weekday they were sent | `[Sends]` through `sent_hour`, `sent_weekday` |
| Open rate by send time | The open rate of the emails sent at that time | `[Open rate]` through the send time. Inflated by iCloud addresses (E6), like the open rate. |
| Click rate by send time | The click rate of the emails sent at that time: which send time works best | `[Click rate]` through the send time |
| Opened sends by open time | Opened sends by the hour and weekday of the first open | `[Opened sends]` through `first_opened_hour`, `first_opened_weekday` |
| Opened sends by open time % | Their share of all opened sends | Divided by the same measure with `REMOVEFILTERS ( EmailHourOfWeek )` |
| Clicked sends by click time | Clicked sends by the hour and weekday of the first click: when people act on an email | `[Clicked sends]` through `first_clicked_hour`, `first_clicked_weekday` |
| Clicked sends by click time % | Their share of all clicked sends | Divided by the same measure with `REMOVEFILTERS ( EmailHourOfWeek )` |

Put `EmailHourOfWeek[hour_label]` on the rows and `weekday_name` on the columns of a matrix for a heatmap. Two things make the result easy to misread:

- **Opens follow the send.** Newsletters and campaigns go out between 07:00 and 11:00 or at 18:00, mostly at 10:00. 69,1% of the opens of non-iCloud addresses come within an hour of the send. A peak at 10:00 says when we send, not when people prefer to read. iCloud opens are worse: 63,6% come within 10 minutes of the send, because Apple opens them automatically. Use the click measures, or filter `EmailSends[is_icloud_address] = FALSE`.
- **Compare like with like.** Every email sent outside those hours is a journey email (welcome, abandoned cart, …). A customer action triggers those, so they get more clicks: 9,7% against 3,9% for newsletters and campaigns. The click rate at 15:00 (9,0%) is higher than at 10:00 (3,9%) because of the email type, not the hour. Filter on `Email[send_type]` before you compare send times.

#### Email\Subscribers

The list size and its changes, from `Subscriber` (E1). Each measure counts **people** (`DISTINCTCOUNT ( Subscriber[person_key] )`), not subscriber records, because one person can have two records (MC-03).

| Measure | What it shows | How it works |
| --- | --- | --- |
| Subscribers | People on the list at the end of the last day of the period | A snapshot, see below |
| New subscribers | People who joined in the period | `USERELATIONSHIP ( Subscriber[joined_date], 'Date'[date] )` |
| Unsubscribes | People who unsubscribed in the period | `USERELATIONSHIP ( Subscriber[unsubscribed_date], 'Date'[date] )` |
| Undeliverable subscribers | People whose address became undeliverable in the period | `TREATAS ( VALUES ( 'Date'[date] ), Subscriber[undeliverable_date] )`: there is no relationship on that date |
| Net subscriber growth | New minus lost | `[New subscribers] - [Unsubscribes] - [Undeliverable subscribers]` |

```dax
Subscribers =
VAR LastDataDate = [Last data date]
VAR EndDate = MIN ( MAX ( 'Date'[date] ), LastDataDate )
RETURN
    IF (
        MIN ( 'Date'[date] ) <= LastDataDate,
        CALCULATE (
            DISTINCTCOUNT ( Subscriber[person_key] ),
            KEEPFILTERS (
                FILTER (
                    ALL ( Subscriber[joined_date], Subscriber[unsubscribed_date], Subscriber[undeliverable_date] ),
                    Subscriber[joined_date] <= EndDate
                        && ( ISBLANK ( Subscriber[unsubscribed_date] ) || Subscriber[unsubscribed_date] > EndDate )
                        && ( ISBLANK ( Subscriber[undeliverable_date] ) || Subscriber[undeliverable_date] > EndDate )
                )
            )
        )
    )
```

A subscriber is on the list on a day when they joined on or before it, and did not unsubscribe or become undeliverable on or before it ([`dim_subscriber`](../dbt/models/gold/dim_subscriber.sql)). The measure checks that for the last day of the selection, so a year shows the list at 31 December. The flow measures each also filter their date column on `NOT ISBLANK`: without a date filter, the blank dates of people who never unsubscribed would otherwise match the blank row of `Date`.

Net subscriber growth counts people, so it is a little lower than the change in *Subscribers* when someone has two records.

#### Products and returns

From `OrderLines` (one row per order line) and `Returns` (one row per return request). `Product` filters both, so these measures answer questions per product, brand, category and size.

| Measure | What it shows | How it works |
| --- | --- | --- |
| Items sold | Items on order lines that were not cancelled | `SUM ( OrderLines[quantity] )`, not cancelled |
| Product sales | Line revenue after line discounts, incl. VAT, before refunds, without shipping (C4) | `SUM ( OrderLines[net_amount] )`, not cancelled |
| Product sales before discounts | Quantity × the price at the time of sale, without gift cards | `SUM ( OrderLines[gross_amount] )`, not cancelled, `is_gift_card = FALSE`. The base of the price effect. |
| Product discount rate | Line discounts / product sales before discounts (C7) | `SUM ( OrderLines[discount_amount] )` with the same filters, divided by *Product sales before discounts* |
| Product margin | Margin per line: revenue excl. VAT − refunds excl. VAT − purchase cost of the items not restocked (C6, F2) | `SUM ( OrderLines[gross_margin] )`, not cancelled. No shipping, no gift cards; lines without a known cost have no margin. |
| Product margin % | Product margin / line revenue excl. VAT after refunds (C6) | The denominator only counts lines with a known cost (`unit_cost` not blank, no gift cards), the same lines that have a margin |
| Returned items | Items refunded after a return, by order date | `SUM ( OrderLines[returned_quantity] )`, not cancelled |
| Return rate | Returned items / items sold (C5) | `DIVIDE ( [Returned items], [Items sold] )` |
| Return requests | Return requests, refunded or not, by order date (C5) | `COUNTROWS ( Returns )`. Split by `Returns[reason]` and `Returns[status]`. |
| Return requests by request date | The same, by the date of the request | `USERELATIONSHIP ( Returns[requested_date], 'Date'[date] )` |
| Multi-size orders | Orders with the same product in more than one size or colour (C5) | `DISTINCTCOUNT ( OrderLines[order_id] )` with `is_multi_variant_order = TRUE`, not cancelled |
| Multi-size orders with a return % | Share of those orders in which one of the sizes was returned: ordered two, sent one back (C5) | `[Multi-size orders]` with `returned_quantity > 0`, divided by `[Multi-size orders]`. The filter is on the line, so the return must be one of the sizes. |

#### Products and returns\Basket

Which products are bought together (C4). A basket analysis compares two products, but one table can hold only one filter on `Product`. `BasketProduct` is a second copy of the products, not related to anything. Put the product you're looking at on `Product`, and the products it's bought with on `BasketProduct`.

| Measure | What it shows | How it works |
| --- | --- | --- |
| Orders with the product | Orders with at least one of the products on `Product` | `DISTINCTCOUNT ( OrderLines[order_id] )`, not cancelled |
| Orders with both products | Orders that also contain a product on `BasketProduct` | See the DAX below |
| Basket attach rate | Of the orders with the product, the share that also had the other product | `DIVIDE ( [Orders with both products], [Orders with the product] )` |
| Basket lift | How much more often the other product is in these orders than in any order | Attach rate ÷ (orders with the other product ÷ all orders), both without the `Product` filter. 1 means chance; above 1, the two really go together. |

```dax
Orders with both products =
VAR OrdersWithProduct =
    CALCULATETABLE (
        VALUES ( OrderLines[order_id] ),
        KEEPFILTERS ( OrderLines[is_cancelled] = FALSE )
    )
VAR OtherProducts =
    EXCEPT ( VALUES ( BasketProduct[product_id] ), VALUES ( Product[product_id] ) )
VAR OrdersWithOther =
    CALCULATETABLE (
        VALUES ( OrderLines[order_id] ),
        KEEPFILTERS ( OrderLines[is_cancelled] = FALSE ),
        REMOVEFILTERS ( Product ),
        TREATAS ( OtherProducts, OrderLines[product_id] )
    )
RETURN
    COUNTROWS ( INTERSECT ( OrdersWithProduct, OrdersWithOther ) )
```

`EXCEPT` removes the products on `Product` from the other products, so a product is never counted as bought with itself. In a product × product matrix, the diagonal stays empty. Date, customer, channel and country filters apply to both sides through `OrderLines`.

Sort on lift, not on orders together. The most frequent pairs are mostly the best-selling products, which land in many orders anyway. Finger tape and chalk appear together in 1.354 orders, but with a lift of 1,01 that's chance. A chalk bucket and chalk appear together less often (1.161 orders) but with a lift of 1,42. Leave out pairs with few orders: a lift calculated on 5 orders means nothing.

#### Finance

| Measure | What it shows | How it works |
| --- | --- | --- |
| Net revenue excl. VAT | Merchandise and shipping fee excl. VAT, minus refunds excl. VAT; no gift cards (F2) | `SUM ( merchandise_excl_vat ) + SUM ( shipping_fee_excl_vat ) - SUM ( refund_amount_excl_vat )` on `Orders`, not cancelled |
| Gross margin | Margin **before shipping costs**: product margin plus the shipping fee charged, excl. VAT, after discounts and refunds (F2) | `SUM ( Orders[gross_margin_before_shipping_cost] )`, not cancelled. What the carrier costs is not in any source ([step 4](04-gold.md#3-decisions-on-the-open-questions)). |
| Gross margin % | Gross margin / net revenue excl. VAT (F2) | Both only for orders with `has_unknown_cost = FALSE` ([why](#why-margin--leaves-out-orders-without-a-known-cost)) |
| Gross sales | Order subtotal before discounts, incl. VAT, without shipping | `SUM ( Orders[gross_amount] )`, not cancelled |
| Discounts | All discounts given, incl. VAT (F3) | `SUM ( Orders[discount_amount] )`, not cancelled. Split by `Orders[discount_type]`. |
| Discount rate | Discounts / gross sales (F3) | `DIVIDE ( [Discounts], [Gross sales] )` |
| Orders with discount | Orders with a code or an automatic promotion (F3) | `[Orders]` with `discount_type` not blank |
| Refunds by refund date | Money refunded, in the month the parcel was received and refunded (F4) | `SUM ( Returns[refund_amount] )` with `USERELATIONSHIP ( Returns[received_date], 'Date'[date] )` |
| Average days to refund | Days from the order to the refund, for refunded returns (F4) | `AVERAGE ( Returns[days_order_to_refund] )` with `status = "refunded"` |
| Price effect | The part of the sales growth versus a year earlier that comes from higher prices (F5) | See below |
| Volume and mix effect | The rest of the growth: more items, other products (F5) | Growth in *Product sales before discounts* − *Price effect* |

```dax
Price effect =
VAR CurrentDates =
    CALCULATETABLE ( VALUES ( 'Date'[date] ), 'Date'[is_in_data_period] = TRUE )
VAR PreviousDates =
    CALCULATETABLE ( DATEADD ( 'Date'[date], -1, YEAR ), CurrentDates )
VAR PreviousDays = COUNTROWS ( PreviousDates )
VAR PreviousDaysWithData =
    CALCULATE ( COUNTROWS ( 'Date' ), PreviousDates, 'Date'[is_in_data_period] = TRUE )
VAR Effect =
    SUMX (
        VALUES ( Product[variant_id] ),
        VAR Quantity = [Items sold]
        VAR PreviousQuantity = CALCULATE ( [Items sold], PreviousDates )
        VAR Price = DIVIDE ( [Product sales before discounts], Quantity )
        VAR PreviousPrice =
            DIVIDE ( CALCULATE ( [Product sales before discounts], PreviousDates ), PreviousQuantity )
        RETURN
            IF ( Quantity > 0 && PreviousQuantity > 0, Quantity * ( Price - PreviousPrice ) )
    )
RETURN
    IF ( PreviousDays > 0 && PreviousDaysWithData = PreviousDays, Effect )
```

This is a price-volume analysis per variant. For every variant sold in both periods, the price effect is *items sold now × (average price now − average price a year earlier)*. It uses the price before discounts, so a summer sale counts as discount, not as a lower price. Everything else, more items and a different mix of products including new and discontinued ones, is the volume and mix effect, so the two add up to the growth exactly. The year earlier follows the same rule as the PY item: it must have data for every day, so 2024 has no price effect and 2026 is compared with January to October 2025.

#### Questions without a measure of their own

Every question in [context.md](../context.md) is covered. These are answered by slicing the measures above, or by text in the report rather than a number:

| Question | How it is answered |
| --- | --- |
| PM5, PM6, C7, C8, E4: before and after a change | Slice the measures above by `Date` around the date of the change, or by `Date[promotion_name]`. |
| M7: Black Friday 2025 against 2024 | Slice by `Date[promotion_name]` and compare *Black Friday 2024* (26/11–02/12/2024) with *Black Friday 2025* (25/11–01/12/2025): *Net revenue*, *Discounts*, *Discount rate*, *Return rate* and *Gross margin*. Both periods are seven days, but they don't fall on the same dates, so the *PY* item of `TimeIntelligence` would compare the wrong days. Put the two periods side by side instead. |
| C10: where customers live, per channel | Slice *Customers* and *New customers* by `Country` and `Customer[first_order_city]`. Slice by `Channel` for the channel. |
| D3: the platform migration of 02/09/2024 | Silver fixed the time zone and order numbers ([step 2](02-profiling.md)). Slice any measure by `Orders[platform]` to show the trend before and after the migration. |
| D4: from email click to visit to order | *Email orders* and *Email revenue* link a click to an order through the person, within 72 hours, without GA4 ([step 4](04-gold.md#email-revenue)). The visit in between is in `OrderTouchpoints` with channel *Email*, but only for people who accept cookies. Linking one specific click to one specific session isn't possible: Marketing Cloud and GA4 share no ID. |
| D5: how to tag campaigns from now on | A guideline, not a number. It goes in the report as text, based on the channel mapping ([step 3](03-silver.md)). |
| D6: numbers that need a warning label | The labels are text in the report. The numbers behind them are measures: *Open rate excl. iCloud* and *Opens from iCloud %* (E6), *Orders tracked in GA4 %* (D2), *Platform conversions vs orders %* (PM2), *Estimated marketing cost %* (F7). |

## Why

### Why no relationships between facts

The gold diagram in [step 4](04-gold.md#the-tables) links `fct_orders` to its lines and touchpoints, because that's how the tables relate in SQL. In Power BI, the same link creates a second filter path. `Date` would reach `OrderLines` both directly and through `Orders`, and Power BI only allows one active path between two tables. The choice is between connecting `OrderLines` only through `Orders`, or connecting it straight to the dimensions.

We connect every fact straight to the dimensions:

- Every fact works on its own: a measure on `OrderLines` only depends on `OrderLines` and the dimensions.
- Filters behave the same in every fact. A filter on `Channel` reaches `OrderLines` through `order_channel_key`, the same rule `Orders` uses.
- The columns that a fact needs from its order are added in gold, where they are built once and tested, rather than looked up row by row in DAX.

### Why the touchpoints are dated by the order

Attribution answers the question *which channels brought in the revenue of this month?* The revenue belongs to the month of the order, so the active date is `order_date`. A session on 30 March that leads to an order on 2 April counts for April. `touchpoint_date` stays available through the inactive relationship for questions about the sessions themselves.

### Why a separate schema for the intermediate models

Power BI and anyone else who reads gold should only see the star schema. `int_order_lines` and `int_order_touchpoints` are building blocks, so they live in `gold_intermediate`, next to `gold`, and are not loaded into the model.

### Why set the display locale in the report

The person who views the report decides how it looks unless the report decides for them. Kalkberg's audience is Belgian and Dutch. Their browsers might be set to Dutch, English (US) or French, but they should all see the numbers the same way. The format string locale makes that the report's decision.

### Why one measure table

Measures can live on any table. Putting them on the fact they read (`Orders`, `EmailSends`, ...) would spread them over eleven tables, and many measures read more than one fact: ROAS combines `Orders` and `MarketingSpend`, CAC combines `MarketingSpend` and `Orders`. One table with display folders per business area gives a report builder one place to look, organised by question instead of by source table. The facts keep their columns for slicing and grouping.

### Why a calculation group for time intelligence

Six comparisons for each of 150 measures would make 900 measures that differ only in their date logic. The calculation group writes that logic once. It also writes the *data period* rule once: a separate *Net revenue PY* measure that forgot the check would quietly compare 2026 with a full year. The cost is that a report builder has to know the group exists; its table description in the field list explains it.

### Why KEEPFILTERS

`CALCULATE ( [Orders], Orders[is_guest_order] = TRUE )` *replaces* any filter on `is_guest_order`. In a visual split by `is_guest_order`, the row for account orders would then show the guest orders too. `KEEPFILTERS` *adds* the condition to what the report already filters, so the row for account orders correctly shows nothing. It is the safer default for every filter that a measure adds.

### Why the cancelled-order filter is in the measure, not in Power Query

Removing cancelled orders when loading `Orders` would make the cancellation rate impossible, and gold keeps them on purpose. Each measure says what it counts, and *Cancelled orders* counts the rest.

### Why lifetime measures use the acquisition channel

Lifetime value per channel (M6) and repeat behaviour per channel (PM9) are about *where a customer came from*. That's the channel of their first order, stored on `Customer` as `acquisition_channel_key`. The relationship is inactive because an active one would give `Channel` two paths to `Orders` ([links left out](#links-that-are-left-out-on-purpose)). Switching it on inside the measure uses it only where it is meant: in the same matrix, *Net revenue* per channel uses the order's channel and *CLV 12 months* uses the acquisition channel, and each is what you'd expect.

### Why snapshots take the last day

The number of subscribers or customers in a segment is a *level*, not a *flow*. Adding the levels of twelve months gives a number that means nothing. Taking the level at the end of the period is the usual rule for balances and stock, and it makes a year, a quarter and a month comparable: each shows the situation on its last day.

### Why the revenue target is compared with order value

The *Targets* sheet says *Revenue target (EUR)* without saying which revenue. Compared per year, the targets match order value, the shop's own total before refunds: 99,6% (November–December 2023), 102,0% (2024), 98,0% (2025) and 98,8% (2026 to date). Against net revenue, every year would score 6 to 9 points lower, which is about the refund rate. A target set before the year can't know the refunds, so order value is the likely meaning. This is an assumption to confirm with management, and changing it is one word in *Revenue target achieved %*.

### Why margin % leaves out orders without a known cost

Six products have no purchase cost in the shop, so their lines have revenue but no margin. Dividing the margin by *all* revenue counts €391.000 of revenue without its cost: the margin would drop from 53,1% to 52,4% overall, and much more for the categories of those products. *Gross margin %* and *Product margin %* therefore divide by the revenue of the same orders or lines that have a margin. The amounts themselves (*Gross margin*, *Net revenue excl. VAT*) are not filtered, so they still add up to the totals.

## Checking the measures

The measures were checked against the gold layer in PostgreSQL. Open the model, go to **DAX query view**, and run:

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'Date'[year],
    "Orders", [Orders],
    "Net revenue", [Net revenue],
    "AOV", [Average order value],
    "New customers", [New customers],
    "Gross margin %", [Gross margin %],
    "Email revenue", [Email revenue],
    "Subscribers", [Subscribers]
)
ORDER BY 'Date'[year]
```

| Measure | 2025 | All data | Check in SQL |
| --- | --- | --- | --- |
| Orders | 153.875 | 395.324 | `count(*)` of `fct_orders` where not cancelled |
| Order value | 16.477.933,81 | 42.541.027,17 | `sum(order_total)`, not cancelled |
| Net revenue | 15.332.605,08 | 39.586.677,54 | `sum(net_revenue)`, not cancelled |
| New customers | 39.194 | 112.662 | `count(*)` where `is_new_customer_order`, and the rows of `dim_customer` where `is_customer` |
| Average order value | 107,09 | 107,61 | Order value / orders |
| Gross margin % | 53,2% | 53,1% | `gross_margin_before_shipping_cost` / revenue excl. VAT, orders without unknown cost |
| Attributed revenue (any model) | 15.332.605 | 39.586.678 | Equal to net revenue in every model (test `assert_attributed_revenue_adds_up_to_revenue`) |
| Email revenue | 1.831.545,15 | 4.497.352,85 | `sum(attributed_net_revenue)` of `fct_email_sends` |
| Subscribers | 61.486 (31/12/2025) | 84.119 (31/10/2026) | People in `dim_subscriber` joined on or before the day, not unsubscribed or undeliverable by then |
| RFM customers | 84.009 (December 2025) | 112.662 (October 2026) | Rows of `fct_customer_rfm_monthly` for that month |
| Retention rate, January 2024 cohort, month 1 | 16,4% (511 of 3.125) | | Customers of the cohort with an order in February 2024 |
| Revenue target achieved % | 98,0% | 99,2% | Order value / sum of the target sheet within the data period |
| Price effect + volume and mix effect | 6.195.343,61 | | The growth in product sales before discounts from 2024 to 2025 |
| Click rate by send time, 10:00 | | 3,93% (3.242.771 sends) | Clicked / delivered sends of `fct_email_sends` where `sent_hour = 10` |
| Clicked sends by click time %, Thursday | | 43,5% | Clicked sends with `first_clicked_weekday = 4`, divided by all clicked sends |
| Orders with both products: *Pinchwick Boulder Bucket Plus* on `Product`, *Granitex Fine Grain Chalk Plus* on `BasketProduct` | | 1.161 (attach rate 14,2%, lift 1,42) | Orders, not cancelled, with both `product_id`s in `fct_order_lines` |

The last three rows (E8 and C4) were added later. Their values come from SQL and still have to be confirmed in Power BI after a refresh.

The time intelligence items were checked on the same measures: *PY* of 2025 returns the 2024 values, *PY* of 2024 is blank, *PY* of 2026 returns January to October 2025 (net revenue 11.657.867,20), and *PY* of November 2024 returns November 2023.

> SCREENSHOT PLACEHOLDER: DAX query view with the query above and its result per year.

## Next step

Step 8: the report.

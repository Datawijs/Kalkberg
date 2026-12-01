# Step 8: The report

## What

Step 7 built the model and its 150 measures. This step builds the report on top of it: 13 pages and 2 drill-through pages that answer every question in [context.md](../context.md). The pages are grouped by who asks the questions.

| Part | Status |
| --- | --- |
| [The design](#1-the-design): theme, page template and visual rules | Done |
| [The pages](#2-the-pages) | In progress |

## How

### 1. The design

#### Idea

*Kalkberg* means limestone mountain, and the shop sells to people who climb on chalk-white rock and coloured holds. The report borrows both:

- **Limestone** for everything that is structure: a pale grey-green page, white visuals, slate-grey text. These stay in the background.
- **One petrol blue** for the data itself. Most visuals have a single colour, and it is always this one.
- **Hold colours** only where categories must be told apart: the channels. They are bright, like the holds on a climbing wall, and they mean the same channel on every page.

#### The theme file

The colours, fonts and default visual settings are in [`powerbi/theme/kalkberg-theme.json`](../powerbi/theme/kalkberg-theme.json). Import it once: **View > Themes > Browse for themes**, and pick the file. Power BI copies it into the report, so every new visual starts in the right style.

#### Colours

| Role | Colour | Used for |
| --- | --- | --- |
| Page | `#EEF0EC` limestone | The page background, around the visuals |
| Visual | `#FFFFFF` chalk | The background of every visual |
| Text | `#1E2A2F` slate | Titles, numbers, table text |
| Secondary text | `#5D6B70` | Axis labels, legends, subtitles, question lines |
| Lines | `#E1E5E1` | Gridlines and table row lines |
| **Data** | **`#1F5F7A` petrol** | Every single-series visual, and *Current* |
| Comparison | `#A9B4B0` limestone grey | *PY*, targets, budgets: whatever the data is compared with |
| Good | `#2E7D4F` | Better than last year or target |
| Bad | `#B83A3A` | Worse than last year or target |
| Warning | `#B7791F` amber | Warning labels (D6): numbers that can't be fully trusted |

The theme's first two data colours are petrol and grey. A line chart with `TimeIntelligence[calculation]` on the legend, filtered to *Current* and *PY*, shows this year in petrol and last year in grey without any extra setting.

#### Channel colours

When `Channel[channel_name]` is in a **legend** (stacked columns, lines per channel), set these colours under **Format > Columns** (or **Lines**). Power BI doesn't remember a colour per value across visuals, so set them in every visual with channels in the legend. When the channel is on the **axis** of a bar chart, use the single petrol colour instead: the bar label already says which channel it is.

| Channel | Colour | Group |
| --- | --- | --- |
| Paid search (Google Ads) | `#4F7FB8` | Paid |
| Paid social (Meta) | `#6B5CA5` | Paid |
| Influencers | `#C04B6E` | Paid |
| Affiliates | `#D9822B` | Paid |
| Email | `#2E8A8A` | Owned |
| Organic search | `#3E8E5E` | Organic |
| Organic social | `#8DB04B` | Organic |
| Referral | `#B79A2C` | Organic |
| Direct | `#5D6B70` | Direct |
| Not tracked | `#C5CCC8` | Unknown |

Paid channels are the cool and warm saturated colours, organic channels are greens and ochre, and Direct and Not tracked are greys: what can't be attributed should look less important than what can.

#### Fonts

Power BI only offers fonts that every viewer has, so the report uses the Segoe UI family. DIN is in Power BI's font list, but it isn't installed on every machine: where it's missing, Power BI falls back to a serif font, so the report doesn't use it.

| Text | Font | Size |
| --- | --- | --- |
| Page title | Segoe UI Semibold | 20 |
| Question line under the title | Segoe UI, secondary text colour | 11 |
| Visual title | Segoe UI Semibold | 12 |
| KPI value | Segoe UI Semibold | 22 (28 for a single big number) |
| Axis labels, legends, data labels | Segoe UI | 9 |
| Table text | Segoe UI | 10 |

#### The page template

Every page is 1280 × 720 (16:9) and is built on an 8-pixel grid with a 16-pixel margin and 16 pixels between visuals.

```text
 0 ┌──────────────────────────────────────────────────────────────┐
   │ Page title                                  Data until 31/10 │  header
   │ Question line (M1, M2, M5)                                   │
64 ├──────────────────────────────────────────────────────────────┤
   │ [ Period ▾ ]  [ Channel group ▾ ]  [ Country ▾ ]   [ Reset ] │  slicer bar
112├──────────────────────────────────────────────────────────────┤
128│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
   │ │ KPI      │ │ KPI      │ │ KPI      │ │ KPI      │          │  KPI row (optional)
   │ └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
256│ ┌────────────────────────────┐ ┌───────────────────────────┐ │
   │ │ Main visual                │ │ Second visual             │ │  content
   │ │                            │ │                           │ │
   │ └────────────────────────────┘ └───────────────────────────┘ │
704└──────────────────────────────────────────────────────────────┘
```

| Zone | Position | Contents |
| --- | --- | --- |
| Header | y 0–64 | Page title (x 16, y 12), question line under it, a card with *Last data date* on the right (as "Data until 31/10/2026"). No background: it sits on the limestone page. |
| Slicer bar | y 64–112 | A **Period** slicer on `Date[date]` (style *Between*, slider off, filtered to `Date[is_in_data_period]` = TRUE), dropdown slicers on `Channel[channel_group]` and `Country[country_name]`, and a **Reset filters** button (a bookmark). Synced across pages: **View > Sync slicers**. |
| Content | y 128–704, x 16–1264 | The visuals. Widths: 4 columns of 300, 2 columns of 616, or 3 columns of 405. |

Build the Overview page first, then **duplicate** it to start every other page, so the header and slicer bar are identical everywhere.

#### Rules for visuals

1. **The title asks or answers the question.** "Are we on track against target?" or "Paid channels bring fewer repeat customers", never "Net revenue by month". Put the question code in the subtitle (M2).
2. **5 to 7 visuals per page.** If a page needs more, move the detail to a tooltip page or a drill-through page.
3. **One colour unless colour means something.** A bar chart by channel is all petrol. Colour is for a legend, for good and bad, or for a warning.
4. **Compare in grey.** Last year, targets and budgets are limestone grey, so the current number stands out.
5. **No decoration.** No borders, no shadows, no 3D, no pie charts with more than 3 slices. The white visual on the limestone page is all the separation needed.
6. **Axes start at zero** for bars and columns. Line charts may zoom in.
7. **Dates and numbers follow the Belgian format** set in step 7: `31/03/2026` and `1.234,56`. Totals in euros have no decimals (`€ 15.332.605`), and averages per order or customer have two (`€ 107,09`). The measures' format strings already do this, so don't change the format in a visual.
8. **KPI cards show the change.** Under each KPI value: *YoY %* in green when better and red when worse. For costs (CAC, marketing cost) lower is better, so invert the colours.
9. **Warning labels (D6)** are a small amber `!` icon next to the title of a visual whose numbers can't be fully trusted (open rates, platform conversions, GA4 numbers, estimated marketing cost). The icon's tooltip says why in one sentence, with the number behind it.
10. **Comparisons with last year** go through `TimeIntelligence[calculation]`, filtered **per visual**, never per page.

### 2. The pages

Thirteen pages, ordered from the overview down to the detail. Each one answers a group of questions from [context.md](../context.md).

| # | Page | For | Questions | Status |
| --- | --- | --- | --- | --- |
| 1 | [Overview](#page-1-overview) | CEO/CMO | M1, M2, M5 | Planned |
| 2 | [Marketing return](#page-2-marketing-return) | CEO/CMO | M3, M4, M8 | Planned |
| 3 | [Customer value](#page-3-customer-value) | E-commerce, CEO | M6, PM9, C1, C2 | Planned |
| 4 | [Customer base](#page-4-customer-base) | E-commerce | C3, C9, C10 | Planned |
| 5 | [Paid media](#page-5-paid-media) | Performance | PM1, PM2, PM5, PM6, PM10 | Planned |
| 6 | [Attribution and journeys](#page-6-attribution-and-journeys) | Performance | PM3, PM4 | Planned |
| 7 | [Influencers and affiliates](#page-7-influencers-and-affiliates) | Performance | PM7, PM8 | Planned |
| 8 | [Email performance](#page-8-email-performance) | CRM | E2, E3, E4, E5, E9 | Planned |
| 9 | [Email list and timing](#page-9-email-list-and-timing) | CRM | E1, E6, E7, E8 | Planned |
| 10 | [Products and returns](#page-10-products-and-returns) | E-commerce | C4, C5, C6 | Planned |
| 11 | [Promotions](#page-11-promotions) | E-commerce, CEO | M7, C7, C8 | Planned |
| 12 | [Finance](#page-12-finance) | CFO | F1–F6 | Planned |
| 13 | [Data trust](#page-13-data-trust) | Everyone | D1–D6, F7 | Planned |
| – | [Drill-through: Campaign and Product](#drill-through-pages) | | | Planned |

#### Page 1: Overview

| Visual | Fields |
| --- | --- |
| KPI cards (4) | *Net revenue*, *Orders*, *Average order value*, *New customers*. Under each value, a small card with the same measure and a visual filter `TimeIntelligence[calculation]` = *YoY %*, coloured green above zero and red below (conditional formatting on the value). |
| Revenue against target (line and clustered column) | Axis `Date[year_month]`. Columns *Order value* (petrol), line *Revenue target* (grey). |
| Target achieved (2 cards) | *Revenue target achieved %*, *New customers target achieved %* |
| New and returning (100% stacked column) | Axis `Date[year_month]`. *Net revenue new customers*, *Net revenue returning customers* |

#### Page 2: Marketing return

| Visual | Fields |
| --- | --- |
| Spend and return (line and column) | Axis `Date[year_month]`. Columns *Marketing cost*, line *ROAS* |
| CAC per channel (bar) | Axis `Channel[channel_name]`. *CAC* |
| Where does money work? (scatter) | Details `Channel[channel_name]`. X *Marketing cost*, Y *ROAS*, size *Gross margin after marketing cost*. The basis for M8. |
| Channel table | `Channel[channel_name]`: *Marketing cost*, *New customers*, *CAC*, *CLV 12 months gross margin*, *Gross margin after marketing cost* |
| The € 10.000 answer (text box) | The conclusion for M8, written by hand: the data can't give the answer by itself. |

#### Page 3: Customer value

| Visual | Fields |
| --- | --- |
| Cards | *Customers*, *Repeat customer rate*, *Average days to second order* |
| CLV per channel (clustered bar) | Axis `Channel[channel_name]` (the acquisition channel for these measures). *CLV 12 months*, *CLV 24 months* |
| Do paid channels bring bargain hunters? (bar) | Axis `Channel[channel_name]`. *12-month repeat rate* (PM9) |
| Cohort retention (matrix) | Rows `Customer[cohort_month]`, columns `MonthsSinceFirstOrder[months_since_first_order]`, values *Retention rate* with a background colour scale (C2) |

#### Page 4: Customer base

| Visual | Fields |
| --- | --- |
| RFM segments over time (stacked column) | Axis `Date[year_month]`, legend `CustomerMonthlyRFM[segment]`. *RFM customers* |
| Segment movements (matrix) | Rows `CustomerMonthlyRFM[previous_segment]`, columns `segment`. *RFM customers moved segment* |
| Guests (2 cards) | *Guest orders %*, *Guest orders by returning customers %* (C9) |
| Where customers live (map and table) | Map by `Country[country_name]`. Table by `Customer[first_order_city]`: *Customers*, *New customers* (C10) |

For the RFM legend, use a petrol scale from dark (Champions) to light (Lost), not the channel colours.

#### Page 5: Paid media

| Visual | Fields |
| --- | --- |
| Platform table | `AdPerformance[platform]` → `Campaign[campaign_name]`: *Ad cost*, *Ad clicks*, *CPC*, *Platform conversions*, *Cost per order*, *Platform ROAS* |
| Platforms vs the shop (clustered column) | Axis `Date[year_month]`. *Platform conversions* (grey), *Orders* (petrol). Card *Platform conversions vs orders %*. Warning label. |
| Performance Max (line) | Google only, legend `Campaign[campaign_type]`. *ROAS*, *Cost per platform conversion*. Constant line at February 2025 (PM5). |
| New Meta agency (line) | Meta only. *ROAS*, *Cost per platform conversion*. Constant line at February 2025 (PM6). |
| Conversion by device and country (matrix) | Rows `WebTraffic[device_category]`, columns `Country[country_name]`. *Conversion rate* (PM10) |

#### Page 6: Attribution and journeys

| Visual | Fields |
| --- | --- |
| Four models side by side (clustered bar) | Axis `Channel[channel_name]`. *Attributed revenue first click*, *last click*, *linear*, *position based*. Four shades of petrol, from dark to light. |
| Journeys (table) | Rows `Orders[is_new_customer_order]`. *Average sessions per journey*, *Average channels per journey*, *Average journey days* (PM4) |

#### Page 7: Influencers and affiliates

| Visual | Fields |
| --- | --- |
| Influencer table | `Orders[influencer_creator]`, filtered on the influencer channel: *Orders by last click*, *Orders by discount code*, *Net revenue by discount code*, *New customers*, *Marketing cost*, *Gross margin after marketing cost* |
| Affiliate table | The same measures for the affiliate channel. The margin already includes their discount codes; the cost is the 8% commission (PM8). |
| Does the fee pay off? (bar) | Axis influencer. *Gross margin after marketing cost*, green above zero and red below |

#### Page 8: Email performance

| Visual | Fields |
| --- | --- |
| Email table (matrix) | `Email[send_type]` → `Email[email_name]`: *Sends*, *Delivery rate*, *Open rate excl. iCloud*, *Click rate*, *Unsubscribe rate*, *Email revenue*, *Email revenue per send* |
| Revenue per journey (bar) | Axis `Email[journey_name]`. *Email revenue* (E3) |
| Engaged-only newsletters (line) | Newsletters only, axis `Date[year_month]`. *Sends*, *Click rate*, *Email revenue per send*. Constant line at 01/03/2025 (E5) |
| Journeys before and after (line) | Legend `Email[journey_name]`. *Email revenue* by month (E4) |
| Language (matrix) | Rows `Email[email_language]`. *Click rate*, *Email revenue per send* (E9) |

#### Page 9: Email list and timing

| Visual | Fields |
| --- | --- |
| List growth (line and column) | Line *Subscribers*. Columns *New subscribers*, *Unsubscribes*, *Undeliverable subscribers* (E1) |
| Can we trust open rates? (line) | *Open rate* (grey) and *Open rate excl. iCloud* (petrol). Card *Opens from iCloud %*. Warning label (E6). |
| Subscribers as customers (cards and bar) | *Customers who subscribe %*. *Average orders per customer* by `Customer[is_subscriber]` (E7) |
| When do people click? (matrix heatmap) | Rows `EmailHourOfWeek[hour_label]`, columns `weekday_name`, values *Clicked sends by click time %* with a colour scale from limestone to petrol. Slicer on `Email[send_type]` (E8). |

#### Page 10: Products and returns

| Visual | Fields |
| --- | --- |
| Sales vs margin (scatter) | Details `Product[product_name]`. X *Product sales*, Y *Product margin %*. Products at the bottom right sell well but earn little (C6). |
| Return rate (bar with drill-down) | `Product[category_name]` → `brand_name` → `product_name` → `size_label`. *Return rate* (C5) |
| Why climbing shoes come back (bar) | Axis `Returns[reason]`, filtered on climbing shoes. *Return requests* |
| Two sizes, one back (card) | *Multi-size orders with a return %* |
| Bought together (slicer and table) | Single-select slicer on `Product[product_name]`. Table by `BasketProduct[product_name]`: *Orders with both products*, *Basket attach rate*, *Basket lift*, sorted on lift, filtered to at least 50 orders with both (C4) |

#### Page 11: Promotions

| Visual | Fields |
| --- | --- |
| Promotions table | Rows `Date[promotion_name]`: *Net revenue*, *Items sold*, *Product discount rate*, *Product margin %*, *Return rate* (C7) |
| Black Friday 2024 vs 2025 (table or clustered bar) | The same measures, filtered to `promotion_type` = Black Friday. Don't use *PY*: the two periods fall on different dates (M7). |
| Free shipping threshold (line) | Axis `Date[year_month]`. *Average order value*, *Orders with shipping fee %*. Constant line at 15/01/2025 (C8) |

#### Page 12: Finance

| Visual | Fields |
| --- | --- |
| Budget vs actual (matrix) | Rows `Channel[channel_name]`, columns `Date[year_month]`. *Marketing cost*, *Budget to date*, *Budget variance*, *Budget used %*. Add *Original budget* next to *Budget* for the revised Q4 2025 Meta budget (F1). |
| Margin (matrix) | Rows `Product[category_name]` or `Channel[channel_name]`. *Net revenue excl. VAT*, *Gross margin*, *Gross margin %* (F2) |
| Discounts per type (bar) | Axis `Orders[discount_type]`. *Discounts*, *Discount rate* (F3) |
| Refunds (line and card) | *Refunds by refund date* by month. Card *Average days to refund* (F4) |
| Price vs volume (waterfall) | *Price effect* and *Volume and mix effect*, 2024 → 2025 (F5) |
| Gift cards (column) | *Gift card sales* by month (F6) |

#### Page 13: Data trust

| Visual | Fields |
| --- | --- |
| Do the sources agree? (line) | By month: *Orders*, *GA4 purchases*, *Platform conversions* (D1) |
| Coverage (cards) | *Orders tracked in GA4 %*, *Orders with a journey %* (D2), *Estimated marketing cost %* (F7), *Opens from iCloud %* |
| The platform migration (line) | *Orders* by month, legend `Orders[platform]`. Constant line at 02/09/2024 (D3) |
| Text boxes | How an email click links to an order (D4), how to tag campaigns from now on (D5), the list of warning labels and why (D6) |

#### Drill-through pages

| Page | Drill-through field | Contents |
| --- | --- | --- |
| Campaign | `Campaign[campaign_name]` | *Ad cost*, *Ad clicks*, *Orders*, *ROAS* by month; the campaign's channel and dates |
| Product | `Product[product_name]` | *Product sales*, *Product margin %*, *Return rate* by `size_label`, and the products bought with it (*Basket lift*) |

Right-click a campaign or product in any visual and choose **Drill through** to open them.

## Why

### Why pages per audience

[context.md](../context.md) lists the questions per department. Pages that follow those groups let each reader go straight to their own questions. Pages per data source (a GA4 page, a Marketing Cloud page) would make every reader combine several pages to answer one question.

### Why one data colour

Colour draws the eye. When every series has its own colour, nothing stands out and the reader has to look up the legend. With one colour for the data and grey for the comparison, the eye goes to the number that matters. Extra colour is kept for the places where it carries meaning: channels, good and bad, warnings.

### Why fixed channel colours

Channels appear on almost every page. If Email is teal on one page and orange on the next, readers compare the wrong lines. A fixed colour per channel, the same everywhere, lets a reader recognise a channel without reading the legend.

### Why the theme is a file in the repository

The theme holds design decisions just like the measures hold business rules. As a JSON file in git, it can be reviewed, reused for a second report, and changed in one place.

## Next step

Build the pages, starting with the Overview, and fill in the status column above.

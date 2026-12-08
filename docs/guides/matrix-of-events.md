# Matrix of events: how to use it

The **Matrix of events** shows, on one page, **what moved this month and where**.
Each row is a product or a product group, each column is a centre, and each cell
says in words how much it rose or fell since the month before. Use it to explain the
month's figures and to find prices that need a second look.

!!! info "Where it is"
    **Indices → Matrix of events** (Uganda only, for users with access to Indices).
    If you do not see it in the top menu, click the **+** at the end of the menu.

## The short version

1. Open **Indices → Matrix of events**.
2. Choose what **each row** is: a micro-class, or a single item.
3. Set the **Reference month**.
4. Click **Apply filters**.
5. Read the table. The biggest movements are at the top.
6. Click **Download Excel** to keep or share it.

## Step by step

### Step 1 · Choose what each row is

| Choose | To answer | The figures are |
|---|---|---|
| **Micro-class (basket index)** | Which product groups moved, and in which centres? | The computed index of each centre |
| **Survey item (price)** | Which exact product caused it? | The average price of the product in each centre |

Start with **micro-class**. Switch to **item** when you want the detail behind a row.

### Step 2 · Set the month

Pick any day in the month you want. The month is always compared with **the month just
before it**.

!!! warning "Always check the month first"
    The page does not open on your latest computed month. If you see *No rows matched*,
    the month is usually the reason.

### Step 3 · Narrow it down (optional)

![The filters](img/matrix/matrix-filters.png)

Leave everything empty to see the whole country. Otherwise:

| Filter | What it does | Example |
|---|---|---|
| **Row search** | Finds rows by part of a name or code | `tomato`, or `01.1.7` |
| **Min \|MoM\| %** | Hides rows where no centre moved by at least this much, up or down | `5` |
| **Row limit** | How many rows to show, biggest movements first | `20` for a top 20 |
| **Division, Group, Class, Sub-class, Micro-class** | Shows one part of the classification. One is enough | Division: Transport |
| **Single item** | One product (only when each row is an item) | |
| **Consumption segments** | Tick the centres you want as columns | Arua and Gulu |

If a product is not in the **Single item** list, type its name in **Row search** instead.
The list only holds the first 1,200 items.

### Step 4 · Apply and read

Click **Apply filters**.

![Result by micro-class](img/matrix/matrix-result.png)

| You see | It means |
|---|---|
| **Red** | Rose by 0.05% or more |
| **Blue** | Fell by 0.05% or more |
| **Grey** | Relatively stable: the change is smaller than 0.05% |
| **No colour**, "no prior month" | Nothing to compare with. "Index 0.0" means that centre has no index for this row |
| **—** | No figure for that centre this month |

### Step 5 · Find the product behind a movement

In the example above, *Tomatoes, fresh or chilled* is at the top. To see why:

1. Change **Each row is a…** to **Survey item (price)**.
2. Type `tomato` in **Row search**.
3. Click **Apply filters**.

![The products behind it](img/matrix/matrix-items.png)

Now each tomato product has its own row, with its average price in each centre.

## Exporting

Set the filters, then click **Download Excel**. The file has one sheet, **Matrix**, with the
same rows, words and colours as the screen, and a colour key at the bottom.

![The Excel file](img/matrix/matrix-excel.png)

- The file follows **the filters on the page at that moment**. If you change a filter, the next
  download changes too, even if you did not click **Apply filters**.
- It includes only as many rows as the **Row limit**. Raise the limit to get everything.

### What to export each month

| For | Each row is | Set | Gives |
|---|---|---|---|
| The monthly report | Micro-class | Row limit `20` | The 20 biggest movements, by centre |
| Checking prices before release | Item | Min \|MoM\| `20` | Products with unusually large changes |
| A centre's own review | Item | Tick that centre only | Everything that moved in that centre |
| A question on one topic | Micro-class | Division, e.g. Transport | All movements in that division |
| The full record | Micro-class | Row limit `1000` | Every micro-class, every centre |

### Which export do I need?

The matrix is one of several exports. Choose by what you want to show:

| I want | Use | Where |
|---|---|---|
| What moved, and where, in words | Matrix of events → **Download Excel** | Indices → Matrix of events |
| Headline index and inflation, ready to share | **PDF report** or **Excel** | Dashboard → Dashboard, top of the page |
| Price sheets, price relatives and all indices | **Export Excel Workbook** | Indices → Export Excel Workbook |
| The prices as collected | The same workbook, with **Include Raw Data Sheet** ticked | Indices → Export Excel Workbook |

## If something looks wrong

| Problem | What to do |
|---|---|
| *No rows matched* | Check the month. Then clear the other filters |
| The month is there by item, but not by micro-class | Its indices are not computed yet. See **Indices → Computations → Missing Prices** |
| The month is not there by item | Its prices have not been promoted from validation yet |
| A change of hundreds of percent | Usually a wrong price, quantity or unit. Check the product in **Outlets → Price Data** |
| The item's change differs from the index | Normal. The item view is a simple average of prices; the index uses price relatives and weights |

The matrix only reads data. Nothing you do on this page changes a price or an index.

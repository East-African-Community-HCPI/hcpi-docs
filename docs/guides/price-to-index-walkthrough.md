# From price collection to the CPI

This guide takes **one month of prices** from the market to the published CPI. Each step
says who does it, where to click, and what to do when something is wrong.

```mermaid
flowchart LR
    A["<b>1. Collect</b><br/>create, assign,<br/>price, check"] --> B["<b>2. Validate</b><br/>outliers, inliers,<br/>missing prices"]
    B --> C["<b>3. Compute</b><br/>missing prices,<br/>run all updates"]
    C --> D["<b>4. See the CPI</b><br/>dashboard,<br/>reports"]
```

| Part | Steps | Who | Where |
|---|---|---|---|
| **1. Collect** | 1 to 6 | Supervisor and collector | Data Collection |
| **2. Validate** | 7 to 12 | Senior statistician | Data Collection → Data Validations |
| **3. Compute** | 13 and 14 | Senior statistician | Indices → Computations |
| **4. See the CPI** | 15 and 16 | Anyone with access to the dashboard | Dashboard |

!!! note "About the example"
    The pictures come from a demonstration copy of the Uganda system, for the Fort Portal
    centre. Names of people and outlets were replaced, and the July 2026 prices and figures
    are **made up**. We follow one price, rice in *Market 1*, all the way to the CPI.

!!! tip "A menu is missing?"
    Click the **+** at the end of the top menu. If it is not there either, your account does
    not have that access.

---

## Part 1 · Collect the prices

A **questionnaire** is one outlet's list of items for one month. The bar at its top right
shows where it is: **Draft → Price Survey → Standardization → Validation**.

### Step 1 · Create the questionnaires

**Supervisor** · *Data Collection → Bulk Questionnaires*

1. Choose the **Consumption Segment** (the centre).
2. Choose a **Collection Date** in the month.
3. Click **Create Questionnaires**.

![Creating the questionnaires](img/price-to-cpi/create.png)

Each outlet in the centre gets one questionnaire, with all its active items. Do this once per
centre and month.

### Step 2 · Assign them

**Supervisor** · *Data Collection → Assign Questionnaires*

1. Click in **Questionnaires**, then **Search More...**
2. Search for the centre and month, tick the questionnaires, and click **Select**. The box at
   the top ticks the whole page; click **Select all** to take every page.
3. Choose the **Data Collector** and the **Data Supervisor**.
4. Click **Assign Questionnaires**.

![Choosing the questionnaires to assign](img/price-to-cpi/assign.png)

### Step 3 · Approve them

**Supervisor** · *Data Collection → Data Collection*

1. In the panel on the left, open the year and click the month (here **July 2026**), then tick
   **Draft** under *Status*.
2. Tick the questionnaires. The box at the top ticks the whole page; click **Select all** to
   take every page.
3. Click **Approve selected**.

![Approving many questionnaires](img/price-to-cpi/approve.png)

The collector can now work on them, on the phone or on the web.

### Step 4 · Enter the prices

**Collector** · mobile app, or *Data Collection → Data Collection → open the questionnaire*

For each item, enter:

- the **quantity** and **unit** that were priced;
- the **price**;
- a **collection code** if there is no price, or something to explain. The most used are
  **T** (temporarily missing), **P** (permanently missing), **RC** (rise confirmed) and
  **DC** (drop confirmed).

On the web, click the item, then **Add Observation**.

![Entering the price of rice](img/price-to-cpi/enter-price.png)

Here, 2 kg of rice cost 11,600. The standard quantity is 1 kg, so the system works out
**5,800 per kg**.

**The system checks each price as it is entered.** It never blocks a price.

| Check | Compares the price with | Shows |
|---|---|---|
| **Range Check** | The last price, plus or minus 30% | In range, Above range or Below range |
| **Change vs history** | This month's change against the smallest and largest monthly change of the item over the past 24 months (extreme), 12 months (outlier) and 6 months (mild) | *Extreme*, *Outlier* or *Mild*, a tick under *Unusual vs history* for the first two, and the reason under *Why unusual* |

![The checks on a questionnaire](img/price-to-cpi/entry-checks.png)

If a flagged price is wrong, correct it. If it is right, keep it and add a code or a remark.
Click a line to see both checks with their reasons, and its **History** tab: the lowest and
highest price and monthly change over 6, 12 and 24 months, month by month.

![The History tab of a price](img/price-to-cpi/line-history.png)
When everything is entered, click **Submit for checking**.

### Step 5 · Check the prices

**Supervisor** · *Data Collection → Data Collection → filter* **Waiting to be checked**

Open the questionnaire and click **Check prices**. Problems are at the top. Prices outside the
range, and items with neither a price nor a code, are already ticked to be sent back.

![Check prices](img/price-to-cpi/check-prices.png)

In this example:

| Item | What the supervisor sees | Decision |
|---|---|---|
| Beef | 1,900 against 18,000 last time | Typing mistake: **send back** |
| Dried kapenta | 210,000 against 20,285 | Wrong quantity: **send back** |
| Local ghee | 36,000 against 26,000, with the code *Rise confirmed* | Real rise: **untick** |
| Goat meat | No price, with the code *Temporarily Missing* | Nothing to do |
| Millet flour | No price and no code | Not collected: **send back** |

**If some prices are wrong:** choose the reason, add a message if useful, and click
**Send ticked prices back**. For a single price, you can also open its line and click
**Send this price back**. The collector sees what to check again, corrects it, and submits
again.

![What the collector sees](img/price-to-cpi/sent-back.png)

**If everything is right:** untick what is still ticked, and click
**All good: send to validation**.

![All good](img/price-to-cpi/all-good.png)

### Step 6 · Send the rest to validation

**Supervisor** · *Data Collection → Data Collection → filter* **Waiting to be checked**

To send many checked questionnaires together, tick them and click **Send selected to
validation**.

!!! warning "Check them first"
    This button sends the prices **as they are**, including those outside the range.

Sent one too early? Open it and click **Take back from validation**. This works until
validation starts (step 7).

---

## Part 2 · Validate the prices

All the questionnaires of a centre and month arrive in **one validation**, for example
*Fortportal/July/2026*. Open it from *Data Collection → Data Validations*, which opens on last
month (choose another month in the panel on the left). The blue box always
says what to do next.

Wait until all the centre's questionnaires have arrived before you start. If one arrives after
the checks have run, the validation says so: click **Re-check flags** (and **Re-impute** if
prices are missing) before you finalize.

### Step 7 · Run the checks

**Senior statistician** · open the validation and click **Run checks**

![A new validation](img/price-to-cpi/validation-draft.png)

Every price is compared with the month before and gets a flag. The column **Why** gives the
reason.

| Flag | Meaning |
|---|---|
| **OK** | A normal change. Our rice went from 5,500 to 5,800 (+5.5%), so it is OK |
| **Outlier** | The change is outside this month's limits for the centre, or is 20% or more |
| **Extreme change** | One of the largest rises or falls of the month, or more than 5 times higher or lower than last month or than the item's usual price |
| **Inlier** | Exactly the same price for 12 months in a row (found in step 9) |
| **No price** | Missing or rejected. It is filled in step 10 |
| **Imputed** | Filled in by the system (step 10) |

The column **Change vs history** shows the same check as when the price was entered (step 4).
It is for information: the decisions follow the **Flag** column.

### Step 8 · Review the outliers

**Senior statistician** · click **Review flagged prices**

![Prices to review](img/price-to-cpi/review.png)

Click the magnifier to see the price history, then decide:

| The price is | Do this | Result |
|---|---|---|
| **Right** | Click the green **✓** | It is used as collected |
| **Wrong**, and you do not know the right one | Click the red **✗** and choose a reason | It is treated as missing and filled in step 10 |
| **Wrong**, and you know the right one | Click the magnifier, type the price, and close | A note of the change is kept. Click **Re-check flags** afterwards |

![Details of a price](img/price-to-cpi/details.png)

Here, rice in *Market 2* was entered as 55,000 instead of 5,500. It is rejected as a typing
error.

For many prices at once, tick them and click **Accept selected** or **Reject selected**.

When nothing is left to review, click **Next: review inliers**.

### Step 9 · Review the inliers

**Senior statistician** · click **Review flagged prices** again

An inlier has not changed for 12 months. Was it really collected, or copied from last month?
Accept or reject it as in step 8. An accepted inlier is not flagged again for 6 months.

![Inliers](img/price-to-cpi/inliers.png)

### Step 10 · Fill in the missing prices

**Senior statistician** · click **Impute missing prices**

The system first shows how many prices are missing, and why. Click **Proceed with
Imputation**.

![Before imputing](img/price-to-cpi/impute-preview.png)

It looks for prices to use in this order, and stops at the first that works: the same item in
other outlets, then items in the same elementary aggregate, micro class, sub class, class,
group and division, then other centres whose checks have been run. The item's own last price
is moved by the price change found there. With nothing to compare with, the last price is
repeated.

### Step 11 · Check the filled prices

**Senior statistician** · do this **before** you click Finalize

1. Click **Imputed** at the top. Compare **Price** with **Previous Price** on each line.

    ![Imputed prices](img/price-to-cpi/imputed.png)

    !!! tip "If an imputed price does not make sense"
        It follows the price changes of similar items, so a wrong price that was accepted can
        affect it. Click the magnifier to see which prices were used, and type a better one if
        needed.

2. Click **No price** at the top (it may be under **More**).
    - Rejected after imputing: click **Re-impute**.
    - Never had a price: type one if you have it. Otherwise the item is left out of the index
      until it gets one.

    ![Lines without a price](img/price-to-cpi/no-price.png)

    !!! warning "Do not leave an item empty if it had a price last month"
        If an item had a price last month and has none this month, **the whole month is not
        computed**, for any centre.

3. Items marked **To replace** are permanently missing. The imputed price is only temporary:
   [replace the product](../changes/replacements-upload-map-offline.md).

### Step 12 · Finalize and promote

**Senior statistician**

1. Click **Finalize**. The validation is closed. It refuses to close while an **Extreme
   change** has not been accepted or rejected (step 8), or while questionnaires that arrived
   late have not been re-checked.
2. Click **Promote to Observations**, then **Promote**.

![Promote](img/price-to-cpi/promote.png)

Promoting copies the prices into the price history that the index uses. Until you do this, the
index does not see them. If the month already has prices, they are listed as **Conflicts**:
**Use Validated** replaces the price, **Keep Existing** leaves it. The default is
**Use Validated**, except when the month's index is already computed: then it is
**Keep Existing**, so published figures do not change by accident.

**Repeat steps 7 to 12 for every centre.**

---

## Part 3 · Compute the index

### Step 13 · Check that nothing is missing

**Senior statistician** · *Indices → Computations → Missing Prices*

Choose the month and click **Check**. The list shows each missing price, its centre, and why it
is missing.

![Missing prices](img/price-to-cpi/missing.png)

Go on when it says **No missing prices**. If some are missing:

1. Open the centre's validation. If it is already **Done**, click **Reset to Draft**. Your
   decisions are kept.
2. Click **Run checks**, then **No price**, and type the missing prices.
3. Go through the steps again to **Promote**, and choose **Use Validated** for the prices you
   typed.

### Step 14 · Run the updates

**Senior statistician** · *Indices → Computations → ▶️ Run all updates (in order)*

![The Computations menu](img/price-to-cpi/computations.png)

Click **Start all updates**, then **Ok**. One background job runs the four updates below in
order, then the domestic indices where your country has them. The page follows it by itself;
you can also close the browser: it keeps going, and you get a message when it ends.

![Run all updates, running](img/price-to-cpi/running.png)

When it says **Completed**, the month is computed. The first two steps take the longest. If a
step fails, the run stops and says why; fix the cause and click **Resume from the failed step**.

![Run all updates, completed](img/price-to-cpi/run-all-done.png)

| Order | Update | What it computes |
|---|---|---|
| 1 | **Update EA Indices** | Each elementary aggregate in each centre, from the prices |
| 2 | **Update Basket COICOP Indices** | Micro class up to division, in each centre |
| 3 | **Update Basket Indices** | The CPI of each centre |
| 4 | **Update National Indices** | The national CPI |

The national update also refreshes the special indices (such as core, food and energy) and the
classification indices. You do not need to run those separately.

You can also run the updates one by one from the same menu: open each **in this order**, click
**Start Update**, and wait for **Completed** before you start the next one. If your country
uses domestic indices, also run **Update Domestic Indices**. Every run, of any kind, is listed
in *Indices → Computations → Computation History*.

---|---|---|
| 1 | **Update EA Indices** | Each elementary aggregate in each centre, from the prices |
| 2 | **Update Basket COICOP Indices** | Micro class up to division, in each centre |
| 3 | **Update Basket Indices** | The CPI of each centre |
| 4 | **Update National Indices** | The national CPI |

![The Computations menu](img/price-to-cpi/computations.png)

One by one, wait for **Completed** before you start the next one. The first two take the
longest: several minutes each. Every run, of any kind, is listed in
*Indices → Computations → Computation History*.

![An update running](img/price-to-cpi/running.png)

The national update also refreshes the special indices (such as core, food and energy) and the
classification indices, which can take a few more minutes. You do not need to run those
separately. If your country uses domestic indices and you run the updates one by one, also run
**Update Domestic Indices**.

---

## Part 4 · See the CPI

### Step 15 · Open the dashboard

*Dashboard → Dashboard*

Click **Filters** to choose the area, the month, and annual or monthly inflation.

![The CPI on the dashboard](img/price-to-cpi/dashboard.png)

- The **cards** show the national CPI, core, food and energy. Click a percentage for the detail.
- Below them are the **trend** since the start of the series, the **divisions** and the **centres**.
- **Filters → Area** shows the CPI of one centre.

Every index, at every level, is also listed in the **Indices** menus.

!!! question "The new month is not there?"
    The dashboard shows complete months only. Go back to step 13. To follow a month still in
    progress, open *Dashboard → Operations*.

### Step 16 · Explain and share it

| To get | Go to |
|---|---|
| The CPI publication in Word, to edit and release | Dashboard → Download → **Word report** |
| The index and inflation tables | Dashboard → Download → **Excel tables** or **PDF** |
| What moved, and in which centre (Uganda) | [Matrix of events](matrix-of-events.md) |
| All prices and indices in one workbook | Indices → Export Excel Workbook |

---

## The rice price, from start to finish

| Level | June 2026 | July 2026 | Change |
|---|---:|---:|---:|
| Rice in *Market 1*, 1 kg | 5,500 | 5,800 | +5.5% |
| *Other rice* (elementary aggregate), Fort Portal | 141.03 | 142.17 | +0.8% |
| Food and non-alcoholic beverages, Fort Portal | 145.17 | 146.03 | +0.6% |
| CPI of Fort Portal | 142.91 | 143.51 | +0.4% |
| **National CPI** | **141.64** | **141.97** | **+0.2%** |

*Other rice* rose less than the rice in *Market 1* because it also includes *Market 3*, where
rice fell to 5,300, and the imputed price of *Market 2* (5,544). Above that, each level is a
weighted average, so one price counts for less and less.

For the formulas, see [How the calculations work](../concepts/how-calculations-work.md).

---

## Which button, when

| Status | Button | Who |
|---|---|---|
| Questionnaire in **Draft** | Approve | Supervisor |
| Questionnaire in **Price Survey** | Submit for checking | Collector |
| Questionnaire in **Standardization** | Check prices, then *Send ticked prices back* or *All good: send to validation* | Supervisor |
| Validation in **Draft** | Run checks | Senior statistician |
| Validation in **Validation** | Review flagged prices, then *Next: review inliers* | Senior statistician |
| Validation in **Inlier Validation** | Review flagged prices, then *Impute missing prices* | Senior statistician |
| Validation in **Imputation** | Check *Imputed* and *No price*, then *Finalize* | Senior statistician |
| Validation in **Done** | Promote to Observations | Senior statistician |
| All centres promoted | Missing Prices, then Run all updates | Senior statistician |

## A wrong price found later

| Where you are | What to do |
|---|---|
| The questionnaire is in validation, and validation has not started | Open the questionnaire, click **Take back from validation**, then **Check prices** |
| The validation is in progress | Correct or reject the price there (step 8) |
| The prices are already promoted | Click **Reset to Draft** on the validation, correct the price, go through the steps again and **Promote**, choosing **Use Validated** on that price. Then run the updates again |

## Differences between countries

- **Kenya** has one more status, **Review**, after Price Survey. The collector clicks **Submit
  for Review**. In *Check prices*, **All good** moves the questionnaire to Standardization. Then
  click **Check prices** again, and **All good: send to validation**.
- **Bulk Questionnaires** and **Assign Questionnaires** also ask for a zone in Kenya, a district
  in Tanzania, and a collection centre in Zanzibar.
- **Items priced twice a month** have their own questionnaire, with one price per visit. The two
  prices are averaged.
- **Items priced every week** have weekly questionnaires. Click **Create weekly questionnaires**
  on the monthly one. After checking a week, the supervisor adds it to the month. The month can
  go to validation only when all its weeks are added or cancelled.

# Changelog

What changed in the HCPI system, newest first, and where to see it. Click a
**picture** line to open the screenshot.

The changes are the same for Uganda, Kenya, Tanzania and Zanzibar unless stated. A
change appears in a country **once its server has been updated**
([how to update](next-steps/updating-deployments.md)). Some menus only show for
supervisors or senior statisticians; on small screens, click the **+** in the top menu to
see the rest.

!!! note "About the screenshots"
    They come from a demonstration copy of the Uganda system. Names of people and outlets
    were replaced, and the July 2026 figures are **made up** to show a month in progress.

---

## December 2026

### Run all updates, and a page for each price (10 December)

- **Run all updates.** One click runs the month's index updates in order, as one background
  job: EA, basket COICOP, basket, national (with the special and classification indices), then
  domestic where a country has them. It waits while another computation runs, stops at the
  first step that fails and says why, and can resume from that step. You get a message when it
  ends. *Indices → Computations → Run all updates (in order)*
- **One Computation History** lists every computation, of every kind.
  *Indices → Computations → Computation History*
- **A page for each price.** Click a line of a questionnaire to see both entry checks with their
  reasons, the last price, and a **History** tab: the lowest and highest price and monthly
  change over 6, 12 and 24 months. **Send this price back** sends just that price to the
  collector. *Data Collection → a questionnaire → a line*
- **Fewer chat messages.** OdooBot no longer sends its tutorial; it tells you when your job ends.

### Choosing the month on Questionnaires and Data Validations (10 December)

- **A panel on the left picks the month, the centre and the status**, with the number of
  questionnaires or validations in each. Months sit under their year, so the list stays short.
  *Data Collection → Data Collection* opens on **this month**; *Data Collection → Data
  Validations* opens on **last month**, the one being validated. Click **All** to see every month.
- **Earlier months, still open.** A filter for questionnaires of past months that never reached
  validation. Tick the empty ones and click **Cancel and archive empty**; those with prices are
  left as they are.
- **Data Validations list.** One line per centre and month, with the number of prices, prices to
  review, extreme changes, prices missing and imputed, and whether it is promoted.
- **Change vs history, as in the EAC template.** This month's change is compared with the smallest
  and largest monthly change of the item in the past 24 months (outside: *extreme*), 12 months
  (*outlier*) and 6 months (*mild*). It replaces the check on the lowest and highest price, and its
  10% margin. It shows on the questionnaire as the price is entered, and on each validation line
  after **Run checks**, with filters. In validation it is information: the decisions still follow the
  *Flag* column.

### Server command: service, status, start, stop (10 December)

- **`sudo hcpi service` makes HCPI a systemd service**, for servers where it was started
  by hand. The update command needs one. It stops the HCPI that runs by hand (after asking),
  starts the service and checks that the login page answers.
  [How](next-steps/updating-deployments.md#the-first-update-on-a-server)
- **`sudo hcpi status`, `start`, `stop`, `restart` and `logs`.** `status` shows whether HCPI
  runs and answers, its version, and whether the database was updated to the code on the
  server. [Commands](next-steps/updating-deployments.md#starting-stopping-and-checking-hcpi)

### Safer validation and promotion (10 December)

- **Published months keep their prices.** When a validation is promoted for a month whose
  index is already computed, prices already in the index are kept by default. Choose
  *Use Validated* on a row only to correct that price on purpose.
  *Data Collection → Data Validation → Promote to Observations*
- **Late questionnaires are checked too.** A questionnaire sent after a validation's checks ran
  is marked: click **Re-check flags** (and **Re-impute** if prices are missing) before
  **Finalize**. A finalized validation refuses new questionnaires: a statistician uses
  **Reset to Draft** first.
- **Finalized prices are locked.** Prices of a Done validation can no longer be changed, and
  only statisticians type prices in a validation.
- **Collectors change only their own prices,** and only while the questionnaire is in Price
  Survey or Standardization.
- **Archived prices leave the index.** An archived price no longer counts in the
  elementary aggregate index, and correcting or archiving a price updates the next month's
  short-term relative.
- **A price rejected after promotion is taken out** when the validation is promoted again.

### Sending prices to validation (8 December)

- **Only supervisors send prices to validation.** The *Send to validation* button is gone from
  the questionnaire. Supervisors use **Check prices**, then **All good: send to validation**, or
  send several together from the list. Collectors cannot do it from the mobile app either.
  *Data Collection → Data Collection → a questionnaire*
- **Check prices works for supervisors without an email address.**
- **Clearer message for lines without a price.** It now says when a missing price stops the
  whole month from being computed, and when the item is only left out.
  *Data Collection → Data Validation → step 4*
- **Imputation uses other centres only after their checks have been run,** so a mistyped price
  there is not used.

### Imputation, units and price upload (8 December)

- **Imputed prices follow the item's own last price.** It moves with the price change of the
  closest similar items that were collected: the same item in other outlets, then its
  elementary aggregate, and so on up. The line says which prices were used.
  *Data Collection → Data Validation → Impute missing prices*
- **Units convert.** Millilitres to litres, dozens, gross and weighed liquids are converted. A
  price whose unit cannot be converted is not used, and the line says why.
  *Data Collection → a questionnaire line*
- **Large changes are always reviewed.** A price that moved 20% or more is flagged, even in a
  month with many large changes.
- **Price upload.** The second visit has its own quantity and unit. Download a new template:
  it carries an Outlet Item ID, so products that share a code are never mixed up.
  *Data Collection → Upload Collected Prices*
- **Updating a server is one command:** `scripts/hcpi update`, in the HCPI code
  ([how to use it](next-steps/updating-deployments.md#the-short-way-one-command)).

### Reports, weekly questionnaires and assignments (8 December)

- **Word report.** The monthly CPI publication, laid out like the Uganda release, with text,
  tables and charts filled in. Edit it in Word before releasing.
  *Dashboard → Dashboard → Download → Word report*
- **Excel and PDF show the published tables.** Index, annual % change and monthly % change
  over 13 months, and annual averages. An annual average is the average of the 12 monthly
  indices of a calendar or financial year; its % change compares it with the year before.
  *Dashboard → Dashboard → Download*
- **Less above the dashboards.** Area, month and type of inflation are under **Filters**.
  *Dashboard → Dashboard, Operations*
- **Core, food and energy stay up to date.** They are recomputed with the national indices.
  Items without an index are left out instead of counting as 0, which changes past levels.
  *Index → Computations → National Indices*
- **Weekly questionnaires.** Mark an item "Every week", then create the weekly questionnaires
  from the monthly one. Accepted weeks are averaged into the monthly price, and the month can
  go to validation only when its weeks are in.
  *Data Collection → a monthly questionnaire → Create weekly questionnaires*
- **Only officers are assigned to centres.** Data collectors keep working on the
  questionnaires given to them.
  *Data Collection → Centre Assignments*
- **User pictures.** The coloured initials show again for users who had a grey picture.

### Dashboards

- **New headline cards.** National CPI, Core, Food and Energy, each with its index and
  inflation. Click the rate for more detail. A country that has not computed its special
  indices yet sees a division in place of the missing card.
  *Dashboard → Dashboard*
- **Annual or monthly inflation.** Choose which one to show. Indices have two decimals,
  inflation has one.
  *Dashboard → Dashboard → Inflation drop-down*
- **Excel and PDF reports.** Download the dashboard figures, ready to share.
  *Dashboard → Dashboard → Excel / PDF report*
- **Final and provisional figures are separate.** The main dashboard shows final figures
  only. Provisional estimates are on Operations.
  *Dashboard → Operations → Provisional CPI by division*

??? example "Picture: headline cards, with the National CPI detail open"
    ![Headline cards](img/changes-dec-2026/dashboard-cards.png)

??? example "Picture: the PDF report"
    ![PDF report](img/changes-dec-2026/report-pdf.png)

??? example "Picture: the Excel report"
    ![Excel report](img/changes-dec-2026/report-excel.png)

??? example "Picture: Operations, with a month still being collected"
    ![Operations dashboard](img/changes-dec-2026/operations.png)

### Centres and officers

- **Officers are assigned to centres.** They can change their own centres and read all the
  others. Anyone with no centre works on the whole country.
  *Data Collection → Centre Assignments* (senior statisticians)
- **My centres.** An officer's centres are shown at the top of every page, and lists open on
  them first.
  *Location pin in the top bar; "My centres" filter in the search box*

??? example "Picture: Centre Assignments"
    ![Centre assignments](img/changes-dec-2026/centre-assignments.png)

??? example "Picture: what an officer sees"
    ![My centres](img/changes-dec-2026/my-centres.png)

    Opening a questionnaire from another centre:

    ![Read only](img/changes-dec-2026/read-only.png)

### Collecting prices

- **Centrally set prices are entered once.** A senior statistician enters and approves a price
  that is the same everywhere, such as a fee or tariff. It fills in that month's
  questionnaires for the linked outlet items and is locked for everyone else.
  *Data Collection → Cross-cutting Prices*
- **Check against two years of history.** Prices below the lowest or above the highest price of
  the past 24 months are flagged, with the reason. (Until 10 December there was a 10% margin.)
  *Questionnaire → Unusual vs history*

??? example "Picture: an approved central price"
    ![Central price](img/changes-dec-2026/central-price.png)

!!! tip "Before approving a central price"
    The senior statistician's user account needs an **email address**. Without one, the approval
    stops with a message about the sender's email.

### Computing the index

- **A month is computed only when all its prices are in.** The system lists what is missing, in
  which centre, and why. Months computed too early are taken out of the final figures until
  they are complete.
  *Indices → Computations → Missing Prices*
- **Computations wait their turn.** A computation started while another is running joins a queue
  and starts by itself.
  *Indices → Computations*

??? example "Picture: Missing Prices"
    ![Missing prices](img/changes-dec-2026/missing-prices.png)

??? example "Picture: a computation in the queue"
    ![Queue](img/changes-dec-2026/queue.png)

### Items

- **Duplicate items are refused.** Two items in the same elementary aggregate cannot have the same
  name or code. Price imports stop and name both items, instead of picking one.
  *Items → Items, and price imports*

??? example "Picture: the message"
    ![Duplicate item](img/changes-dec-2026/duplicate-item.png)

---

## November 2026

### Collecting prices

- **Range check while typing.** A price more than 30% away from the last one is flagged, not
  blocked. *Questionnaire → Range Check, Out of Range*
- **Check prices.** Supervisors review a questionnaire on one screen and send prices back with a
  reason. *Questionnaire → Check prices*
- **Items priced twice a month.** They get their own questionnaire, and the two prices are
  averaged. *Items → Items → Collection tab*
- **Fixed basket.** An item's description, quantity and unit are locked once it has been priced.
  *Items → Items*
- **Upload prices from a spreadsheet.** *Data Collection → Upload Collected Prices*

??? example "Picture: range check on a questionnaire"
    ![Range check](img/changes-dec-2026/range-check.png)

??? example "Picture: Check prices"
    ![Check prices](img/changes-dec-2026/check-prices.png)

??? example "Picture: Fixed basket and the Collection tab"
    ![Item collection tab](img/changes-dec-2026/item-collection.png)

??? example "Picture: Upload Collected Prices"
    ![Upload](img/changes-dec-2026/upload-prices.png)

### Validating prices

- **Clear steps and reasons.** Every flagged price says why. Accept it, or reject it with a note.
  *Data Collection → Data Validations*
- **Reports** of outliers and inliers, imputed prices and rejected prices.
  *Data Collection → Price Review Reports*
- **Replacements** of products and outlets, without a jump in the index.
  *Outlets → Replacements*

??? example "Picture: validation steps"
    ![Validation](img/changes-dec-2026/validation-steps.png)

??? example "Picture: reviewing flagged prices"
    ![Review flagged prices](img/changes-dec-2026/validation-review.png)

??? example "Picture: replacing a product"
    ![Replacement](img/changes-dec-2026/replacement.png)

### Weights and classification

- **Weights Check.** Shows whether weights add up to 1000 at every level.
  *Indices → Weights Check*
- **Special Index Sets.** Group special indices, such as Core and Non-core, and find anything counted
  twice. *Indices → Special Indices → Special Index Sets*
- **EA Code**, and *With Weights* / *Without Weights* filters at every level. *COICOP menus*

??? example "Picture: Weights Check"
    ![Weights check](img/changes-dec-2026/weights-check.png)

??? example "Picture: a set with elementary aggregates counted twice"
    ![Special index set](img/changes-dec-2026/special-set.png)

### Dashboards and exports

- **One centre or the whole country**, and a **map of centres**. *Both dashboards → Area*
- **Colour key**, chart zoom and full screen. *Both dashboards*
- **Matrix of events** in colour (Uganda only). *Indices → Matrix of events*.
  See [how to use it](guides/matrix-of-events.md).
- **Better Excel workbook.** Price sheets that look like the old centre workbooks, imputed prices in
  yellow, a Read Me sheet, and an optional raw data sheet. *Indices → Export Excel Workbook*

??? example "Picture: map of centres"
    ![Map](img/changes-dec-2026/dashboard-map.png)

??? example "Picture: Excel workbook options"
    ![Export workbook](img/changes-dec-2026/export-workbook.png)

### Speed

- **Faster dashboards.** In tests, Operations went from 15.8 to 1.7 seconds (Tanzania) and the main
  dashboard from 2.1 to 0.34 seconds (Kenya).
- **Smaller database.** Unused log messages are no longer stored, and old ones can be removed.
  *Indices → Computations → Clean up logs* (administrators)

### Mobile app (waiting for a new app release)

- **Work offline after one download** of all assigned questionnaires.
- **Clearer price form**, with mistakes and unusual prices shown while typing.

**More detail:** [collection checks, dashboard colours and centres](changes/collection-checks-dashboard-centres.md) ·
[replacements, upload, map and offline mobile](changes/replacements-upload-map-offline.md) ·
[speed](changes/performance-nov-2026.md)

---

## June 2026

- **Correct index numbers.** Incomplete months no longer fall towards zero.
- **Validated prices reach the index**, through *Promote to Observations*.
- **Validation can be finished**, and imputation is faster.
- **Imports handle duplicates** instead of failing.
- **Computations no longer get stuck.**
- **Clearer dashboards**, with a month selector.

**More detail:** [June 2026 overview](changes/overview-june-2026.md)

# FinHealth · Personal Finance & Health Dashboard

A minimalist, **fully offline** personal finance (and optional health) dashboard for desktop, **iPhone and Android**.
Track your portfolio, monthly expenses, installments and debts, and watch your net worth over time. Optionally keep your health check results and workout sets in the same app.

- The whole app lives in `fintrack.html` (HTML, CSS and JavaScript, no libraries, no internet needed, charts included)
- Your data stays **in your own browser** (`localStorage`). Nothing is uploaded anywhere.
- Light / dark theme, responsive on phone and desktop, installable to the phone Home Screen

## Files

| File | Purpose |
| --- | --- |
| `fintrack.html` | The app. On a computer, this is the only file you need. |
| `manifest.webmanifest`, `sw.js`, `icons/` | Make it installable on phones and work offline when it is hosted at a web link |

## Features

| Area | What you can do |
| --- | --- |
| **Pages** | Three pages: **Home**, **Finance** and **Health** (when turned on). On a phone they sit in a slim floating tab bar at the bottom; on a computer they're links in the top bar. **Finance** has a **Wealth · Budget** switch at the top: **Wealth** is what you own (net worth, portfolio goal, assets and the FIRE plan), **Budget** is money in and out this month, plus your debts. It opens on the side you used last. The back button moves between pages, and each page has its own link (e.g. `fintrack.html#finance`) you can bookmark; old `#portfolio` and `#budget` links still open the right side |
| **Home** | A greeting with your name (set it in the **⋮ menu → Your name**) and a short update such as *“Net worth is up RM 1,343 since Sep 🎉”*. Then six cards: **Net worth** (portfolio − debt, with the change vs last month), **Portfolio** (with progress toward your goal) and **Debt** (split into loans and installments still owed, with how much you paid off since last month, your **DSR** (debt service ratio = monthly loan + installment payments ÷ net monthly income; green under 40%, amber 40–60%, red above 60%), an estimated **debt-free date** (balance ÷ repayment, interest not included) and a reminder if loan balances weren't updated), **FIRE** (how close you are to your FIRE number and your estimated FIRE age; see *FIRE*), your **goals for the year** (see *Goals*) and **Notes**: reference numbers you want at hand, such as your income tax no. or EPF no., each with a **Copy** button (don't store passwords or PINs; notes are saved in your backups). The update line also shows your **savings rate**, e.g. *“You saved 21% of your income this month”* (income − spent, ÷ income). **Open ›** on a card jumps to its section in Finance. **Reorder the cards:** press and hold a card until it lifts, then drag it into place. The order is saved. **Hide amounts:** tap the eye at the top to show *RM ••••* instead of every amount (and your note values) in the app (handy in public); tap it again to show them |
| **Trends** | Tap **Show trend** on the Net worth card (available once you have 3 months logged) to open a clean "focus" chart: net worth as a bold line with a soft fade, Portfolio and Debt faintly behind in blue-grey. Hover a month to see its numbers, tap it to open that month, and use the chips to show or hide lines |
| **Breakdowns** | Tap **Show allocation** on the Portfolio card or **Spending breakdown** on the Debt card to open a minimal blue-grey stacked bar with the top 5 items plus *Others*. Charts open inside their card (full width on desktop), you can open several at once, and FinHealth remembers which are open |
| **Wealth** | At the top: **Assets · Debt · Net worth**. Set a target for your total portfolio and track progress. Add, edit and delete assets (cash, savings, FD, stocks, ETFs, crypto, EPF, gold, property…). **Capital and gains:** for investments (e.g. moomoo, Webull, crypto), optionally enter the **capital put in** (the total you've invested so far; update it when you top up). The asset then shows its gain or loss, e.g. *+RM 3,500 · +17.5%*, and an **Investments** summary shows your total capital, value now and gain (also on the Home Portfolio card). Each asset shows when you last saved it, e.g. *updated 2 weeks ago*, in amber once it's over a month old, so you can see which values need refreshing |
| **Budget** | Monthly income, what's carried over from last month, what you spent, your **leftover** and your **savings rate**. Add monthly expenses by category (create a new category straight from the form, or tap the tag button next to **+ Add** to rename or delete them). The expense list is grouped by type (**Daily** first when it's on, then **Commitments**, **Installments** and **Loans**; with 2 or more, Installments and Loans also show the **total outstanding** when opened), with collapsible groups (FinHealth remembers which are collapsed) and a **search** box that matches the description, category or day (daily entries too) and shows the matching total. Tap the **ⓘ** next to *Expenses* to see how Spent, Leftover, Carried over and your savings rate are worked out, with this month's numbers. |
| **Installments** | Tap **+ Add** under Expenses and switch the type to **Installment** and enter it once (monthly amount, number of months, first payment month). Every month it appears in your expenses as e.g. *Installment 4/12* automatically, the amount still owed counts as debt, and it stops after the last payment |
| **Loans** | A group in **Budget → Expenses**: add one with **+ Add → Loan** (name, type, balance owed, monthly repayment). Each loan shows its monthly repayment, with the balance left and an estimated paid-off date underneath. Repayments count as spending automatically. When you add a new month by copying the previous one, each loan's balance is reduced by its monthly repayment automatically (interest isn't included, so adjust it from your statement if needed) |
| **Daily** | *Optional:* turn on **Track daily expenses** in the **⋮ menu** to get a slim **Daily spending** quick-add bar at the top of **Finance → Budget** (with the month total, today and a daily average). Log small everyday spending (coffee, lunch, parking): type, amount, Enter. Entries go to today by default; use the date picker to log something you missed on an earlier day (you can also change the date when editing). Entries appear in the expense list as a collapsible **Daily** group, by day with daily totals: the latest 2 days, then **Show all days**. The expense search finds them too (e.g. *grab*) and shows how much the matching items cost that month |
| **Sorting** | Tap the small ⇅ button (next to a search box, or next to **Add** on Debts and Assets) to sort: **Biggest first**, **A–Z** or **Custom** (daily spending: newest or biggest first). For Custom, press and hold an item and drag it where you want it; dragging switches the list to Custom automatically. Your custom order is saved and carried into the next month when you copy it |
| **Next month** | When installments make their final payment, Home and the Budget summary tell you how much less you'll pay next month |
| **New months** | Open FinHealth in a new month and it's created for you by copying the last one (any missed months are filled in too). A message lets you **Undo** it |
| **Backups** | When your last backup is 7 days old, Home shows a small **Backup due** reminder: tap **Export** to save it, or **Later** to hide it until you next open FinHealth. **⋮ → Export backup** works any time. The file is always named `finhealth-backup.json`, so saving it to the same folder (e.g. iCloud Drive) replaces the old one |
| **Health** | *Optional:* turn on **Track health** in the **⋮ menu** to get a Health page with two tabs, **Wellness** and **Workout**. **Wellness** starts with **Nutrition** (below) and ends with your **Body info** (check-up results): tap the heading to show or hide a simple list, like Notes, with each item's latest value and ⚠ if it is out of range (FinHealth remembers whether it is open). **+ Add** adds an item. **Body info:** add the items you track (e.g. *LDL cholesterol*, unit *mmol/L*, with the target range from your lab report), then tap an item and **+ Add value** to log a result with its date. Each item shows its latest value and whether it is ✓ in range or ⚠ above / below target; its trend line and full history appear when you tap it (edit or delete any value). No medical ranges are pre-filled: this is a personal log, not medical advice. For blood pressure, add two items (systolic and diastolic). **Workout:** create sets (e.g. *Set A*, *Set B*) and list the exercises under each with sets × reps and, optionally, the most weight you can lift. **Nutrition** (top of Wellness): calorie and macro targets that adapt to you (the method from a popular nutrition spreadsheet). Set up once with your weight, body fat % (or estimate it from height, waist and neck with the US Navy method), goal (lose fat, maintain, build muscle) and training experience. Then **Log** your weight each morning and add calories per meal; they add up to the day's total. FinHealth shows today's **calorie target** with protein, fat and carbs, and a suggested weekly pace (e.g. a cut of 0.3–0.7% of your weight a week, slower when you're leaner; it never goes below 1,500 kcal for men or 1,200 for women). Your **burn (TDEE)** is one number: it starts as an *estimate* from a lean-mass formula. Once you have 4 weeks of weigh-ins, FinHealth measures your real burn the same way as the spreadsheet (each week: calories eaten a day + weight lost × 7,716 kcal ÷ days you logged calories, averaged over all weeks); when it differs by 50 kcal or more, tap **Update** to use it (and **Revert** to go back). The weigh-in button shows an amber **Not weighed today** until you log today's weight, then **✓ 74.6 kg today**. A **weight trend** chart shows weigh-ins, weekly averages and your goal pace; the **Weeks** list shows each week's average weight, change, calories and measured burn: the latest 4 weeks, with **Show all** for the rest (tap a week, then a day, to edit it). Weigh-ins are shared with a **Weight** item in Body info. Tap the **ⓘ** next to the Wellness title for **How it works**: the maths with your own numbers, plus tips. Not medical advice |
| **FIRE** | A **FIRE plan** at the bottom of **Finance → Wealth** (tap **Set up FIRE** on Home first and enter your age and target retirement age). It works out your **FIRE number** (yearly spending ÷ withdrawal rate, e.g. 4% → 25×), your progress, and your estimated **FIRE age**. A **Lean · FIRE · Fat** switch shows the same plan for 70% or 150% of your spending. A projection chart shows your invested money growing towards the line; tap an age to see what you'd have then. **EPF isn't counted** by default (it's locked until 55); tick **Count EPF** in **Edit** to include it, and the plan then marks age 55 and shows how much you'd need **outside EPF** to bridge the years until it unlocks. Tap the **ⓘ** next to *FIRE plan* for **How FIRE works**: the maths, including the withdrawal rate, with your own numbers. It also shows the monthly investing needed to retire at your target age and what-ifs (invest RM 500 more, spend RM 300 less). Spending and investing default to your averages over the last 6 months (spending counts all your costs, including loan and installment repayments); return (6%), inflation (3%) and withdrawal rate (4%) are editable, and everything is in today's ringgit. Property is left out unless you count it. Estimates, not financial advice |
| **Goals** | The last card on **Home**: a list for each year (the year of the month you're viewing) with two kinds of goal: **Year goals** (things to do, e.g. *run a half marathon*) and **Spend goals** (things to buy, with an estimated cost, e.g. *Japan trip*). Tick them off as you go; the card shows the first 3, tap **Show all** for the rest |

> **Spent** = expenses + daily spending + installment payments + debt repayments. **Leftover** = income + carried over − spent. Each month's leftover is carried into the next month automatically, so it works as a running **buffer**. Tap **Edit** next to *Carried over* to adjust it, e.g. after moving some of it into investments. The buffer is a budgeting view only and doesn't change your portfolio or net worth.

## How to use

1. **Computer:** double-click `fintrack.html` to open it in Chrome, Edge, Firefox or Safari. **Phone:** see the next section.
2. Click **Start this month**, or **Try with demo data** to explore first.
3. Each new month is created for you when you open FinHealth (a copy of the last one); just update the numbers. Installments move forward on their own. To add a month by hand, use **⋮ → Add a month**.
4. Use the page tabs (bottom bar on a phone, top bar on a computer) to add and edit your assets (Finance → Wealth), expenses, daily spending, installments and loans (Finance → Budget), health and goals.
5. Use ← / → (or the arrows in the header) to move between months.

## Use it on iPhone or Android

> **Why it shows a blank page on a phone:** when you open the HTML file from Files, WhatsApp, Telegram or email,
> the phone shows it in a *preview* that doesn't run JavaScript, so the app can't start.
> Phones need to open it from a **web link** (`https://…`).

### 1. Put it online once (free)

Upload the **whole folder** (`fintrack.html`, `manifest.webmanifest`, `sw.js`, `icons/`). Pick one option:

- **GitHub Pages:** create a GitHub repository, click *Add file → Upload files* and drag in everything from this folder.
  Then go to *Settings → Pages → Deploy from a branch → main → / (root)*.
  After about a minute your link is `https://<your-username>.github.io/<repo-name>/` (it opens `fintrack.html` automatically).
- **Netlify Drop:** go to <https://app.netlify.com/drop>, drag the whole folder in and you get a link immediately.
  Create a free account to keep the link permanently.

Hosting it publicly is safe: the files contain **no data**. Each person's numbers are stored only on their own device.

### 2. Install it on your phone

- **iPhone / iPad (Safari):** open the link → tap **Share** → **Add to Home Screen** → **Add**.
- **Android (Chrome):** open the link → tap **⋮** → **Add to Home screen** (or **Install app**).

FinHealth then opens full screen from its own icon and **works offline**, charts included. When you're online it picks up new versions automatically.

**Tips:**
- Always open it the same way (the Home Screen icon). On iPhone, the Home Screen app keeps its data separately from the same link opened in Safari.
- To move your data between your computer and phone, use **Export backup** on one device and **Import backup** on the other.

### Quick test over home Wi‑Fi (optional)

On your computer, run `npx http-server -p 8080` inside this folder. Then on your phone (on the same Wi‑Fi), open
`http://<your-computer-IP>:8080/fintrack.html`. Use this only for testing: offline mode needs an `https://` link.

## Back up & move your data

Data is saved automatically in the browser you're using. It is **per browser and per device**, and clearing browser data erases it.

- **⋮ menu → Export backup (JSON)** downloads a `finhealth-backup.json` file.
- **⋮ menu → Import backup** restores that file on any device or browser. It replaces the current data.

Export regularly, for example once a month after updating your numbers.

## Sharing

- **Best: share your hosted link** (see *Use it on iPhone or Android*). It works on every phone and computer, and everyone gets their own private, empty dashboard.
- For computer users, you can also send `fintrack.html` directly (chat, email, USB). They just double-click it.

## Settings

From the **⋮** menu you can change the currency (MYR by default; SGD, USD, EUR, GBP and more are available), load demo data, delete the current month, or reset everything.

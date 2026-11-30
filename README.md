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
| **Pages** | Each feature has its own page: **Home**, **Portfolio**, **Monthly**, **Daily** and **Health** (each when turned on), and **Goals**. On a phone they sit in a slim floating tab bar at the bottom; on a computer they're links in the top bar. The back button moves between pages, and each page has its own link (e.g. `fintrack.html#monthly`) you can bookmark |
| **Home** | A greeting with your name (set it in the **⋮ menu → Your name**) and a short update such as *“Net worth is up RM 1,343 since Sep 🎉”*. Then three cards: **Net worth** (portfolio − debt, with the change vs last month), **Portfolio** (with progress toward your goal) and **Debt** (split into loans and installments still owed, with how much you paid off since last month, an estimated **debt-free date** (balance ÷ repayment, interest not included) and a reminder if loan balances weren't updated). **Open ›** on a card jumps to its page. **Reorder the cards:** press and hold a card until it lifts, then drag it into place. The order is saved. **Hide amounts:** tap the eye on a card to show •••••• instead of its numbers (handy in public) |
| **Trends** | Tap **Show trend** on the Net worth card (available once you have 3 months logged) to open a clean "focus" chart: net worth as a bold line with a soft fade, Portfolio and Debt faintly behind in blue-grey. Hover a month to see its numbers, tap it to open that month, and use the chips to show or hide lines |
| **Breakdowns** | Tap **Show allocation** on the Portfolio card or **Spending breakdown** on the Debt card to open a minimal blue-grey stacked bar with the top 5 items plus *Others*. Charts open inside their card (full width on desktop), you can open several at once, and FinHealth remembers which are open |
| **Portfolio** | Set a target for your total portfolio and track progress. Add, edit and delete assets (cash, savings, FD, stocks, ETFs, crypto, EPF, gold, property…) |
| **Monthly** | Monthly income, what's carried over from last month, what you spent and your **leftover**. Add monthly expenses by category (create a new category straight from the form, or use **Categories** to rename or delete them). The expense list is grouped by type (**Commitments**, **Installments**, **Daily**), with collapsible groups (FinHealth remembers which are collapsed) and a **search** box that matches the description or category and shows the matching total |
| **Installments** | In **Add expense**, switch the type to **Installment** and enter it once (monthly amount, number of months, first payment month). Every month it appears in your expenses as e.g. *Installment 4/12* automatically, the amount still owed counts as debt, and it stops after the last payment |
| **Debts** | Loans and card balances with monthly repayments. Repayments count as spending automatically. When you add a new month by copying the previous one, each loan's balance is reduced by its monthly repayment automatically (interest isn't included, so adjust it from your statement if needed) |
| **Daily** | *Optional:* turn on **Track daily expenses** in the **⋮ menu** to get a Daily page. Log small everyday spending (coffee, lunch, parking) with a quick-add bar: type, amount, Enter. Entries go to today by default; use the date picker to log something you missed on an earlier day (you can also change the date when editing). Entries are grouped by day with daily totals, and show the month total, today and a daily average. The month's daily total appears in **Monthly** as one **Miscellaneous** row, so your main list stays clean. A search box filters the list (e.g. *grab*) and shows how much the matching items cost that month |
| **Sorting** | Tap the small ⇅ button (next to the search box on Monthly and Daily, next to **Add** on Debts and Assets) to sort: Biggest / Smallest first, A–Z, By category (or type), Recently added, or **Custom**. For Custom, press and hold an item and drag it where you want it; dragging switches the list to Custom automatically. Your custom order is saved and carried into the next month when you copy it |
| **Next month** | When installments make their final payment, Home and the Monthly summary tell you how much less you'll pay next month |
| **New months** | Open FinHealth in a new month and it's created for you by copying the last one (any missed months are filled in too). A message lets you **Undo** it |
| **Backups** | Every 7 days FinHealth exports your backup automatically when you open it (on iPhone, Safari may ask you to confirm the download). **⋮ → Export backup** does the same any time. The file is always named `finhealth-backup.json`, so saving it to the same folder (e.g. iCloud Drive) replaces the old one |
| **Health** | *Optional:* turn on **Track health** in the **⋮ menu** to get a Health page with two tabs. **Checks:** create your own categories (e.g. Heart, Blood, Body) with an icon, add the items you track (e.g. *LDL cholesterol*, unit *mmol/L*, with the target range from your lab report), then tap **+ Reading** to log a check-up date and fill in only what you measured. Each item shows its latest value and whether it is ✓ in range or ⚠ above / below target; tap it for a small trend line and the full history (edit or delete any reading). No medical ranges are pre-filled: this is a personal log, not medical advice. For blood pressure, add two items (systolic and diastolic). **Workout:** create sets (e.g. *Set A*, *Set B*) and list the exercises under each with sets × reps and, optionally, the most weight you can lift |
| **Goals** | A list for each year with two kinds of goal: **Year goals** (things to do, e.g. *run a half marathon*) and **Spend goals** (things to buy, with an estimated cost, e.g. *Japan trip*). Tick them off as you go |

> **Spent** = expenses + daily spending + installment payments + debt repayments. **Leftover** = income + carried over − spent. Each month's leftover is carried into the next month automatically, so it works as a running **buffer**. Tap **Edit** next to *Carried over* to adjust it, e.g. after moving some of it into investments. The buffer is a budgeting view only and doesn't change your portfolio or net worth.

## How to use

1. **Computer:** double-click `fintrack.html` to open it in Chrome, Edge, Firefox or Safari. **Phone:** see the next section.
2. Click **Start this month**, or **Try with demo data** to explore first.
3. Each month, click **+ Month**. Keep “Copy all entries from the previous month” ticked, then update the numbers. Installments move forward on their own.
4. Use the page tabs (bottom bar on a phone, top bar on a computer) to add and edit your portfolio, monthly expenses, daily spending, health and goals.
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

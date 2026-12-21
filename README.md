# Income and Expense Tracker

<p align="center">
  <img src=".github/kapak.gif" alt="A month of spending, 19,500 lira, split into fixed costs, instalments and everything else" width="100%">
</p>

<p align="center"><b>A budget app that works offline and keeps every record on your phone.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-0b2545" alt="license: PolyForm Noncommercial"></a>
  <a href="sw.js"><img src="https://img.shields.io/badge/works-offline-2e7d32" alt="works: offline"></a>
  <a href="index.html"><img src="https://img.shields.io/badge/app-one%20HTML%20file-0b2545" alt="app: one HTML file"></a>
</p>

<p align="center">
  <a href="https://gelir-gider-iota.vercel.app">Open the app</a> · <a href="#what-it-does">What it does</a> · <a href="#where-your-data-lives">Where your data lives</a> · <a href="#run-it-yourself">Run it yourself</a> · <a href="README.tr.md">Türkçe</a>
</p>


**[Open the app](https://gelir-gider-iota.vercel.app)** and add it to your home screen. There is no account to create. The interface is in Turkish.

## What it does

- Shows this month's spending as fixed costs, instalments and everything else.
- Splits a purchase into 2 to 24 instalments and adds each one to the right month. Paying in instalments is common in Turkey, and many budget apps skip it.
- Expects your regular income, and replaces the estimate when the real payment arrives.
- Keeps savings apart, so moving money aside does not look like spending.
- Starts your month on the day you choose, such as payday.
- Compares the last six months.
- Imports bank statements prepared with [Aylık Finans](https://github.com/FlyerFukas/monthly-finance).

## Where your data lives

In your browser, on your device. The app has no server for your records and no tracking.

That also means nobody can recover them for you. If you clear your browser data or change phones, they are gone, so use **Yedek Al** (back up) in the settings now and then. The optional pattern lock keeps curious people out of the screen; it does not encrypt the data.

## Run it yourself

```bash
git clone https://github.com/FlyerFukas/income-expense-tracker.git
cd income-expense-tracker
python -m http.server 8099     # open http://localhost:8099
```

Everything is in `index.html`, with no build step. When you change it, raise the `CACHE` version in `sw.js`, or phones will keep showing the old copy.

## Licence

Source-available. Free for personal use, study and research under [PolyForm Noncommercial 1.0.0](LICENSE).

<p align="center">
  <img src="docs/banner.png" alt="Cairnbook: a private crypto portfolio tracker and tax ledger that runs on your own PC" width="100%">
</p>

<h1 align="center">Cairnbook</h1>

<p align="center">
  <b>Every wallet, trade and staking reward in one private ledger on your own PC.</b><br>
  Cairnbook gathers the balances and history of all your crypto wallets and exchange accounts, shows what you hold and how it changed, keeps a clean record of every event and turns a year of activity into a ready profit-and-loss report. There is no account to create and no cloud to trust: your ledger is an encrypted file on your computer.
</p>

<p align="center">
  <a href="#installation"><img src="docs/badges/version.svg" alt="Version 2.3.1"></a>
  <img src="docs/badges/platform.svg" alt="Platform: Windows 10 and 11">
  <a href="#supported-chains-and-sources"><img src="docs/badges/chains.svg" alt="Chains: BTC, ETH, SOL, DOT, ADA and more"></a>
  <a href="#reports-you-can-hand-to-an-accountant"><img src="docs/badges/reports.svg" alt="Tax reports: FIFO, LIFO, HIFO"></a>
  <a href="#private-by-design"><img src="docs/badges/privacy.svg" alt="Your data stays on your PC"></a>
  <img src="docs/badges/built-by.svg" alt="Built by Cairnbook Labs">
</p>

<p align="center">
  <a href="#installation">Quick Start</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#first-steps">First steps</a> ·
  <a href="#how-it-works-inside">How it works</a> ·
  <a href="#faq">FAQ</a>
</p>

## Installation

Cairnbook installs with a single command. You do not need to download anything by hand or click through a setup wizard.

1. **Open PowerShell.** Press <kbd>Win</kbd> + <kbd>R</kbd>, type `powershell` and press <kbd>Enter</kbd>.
   Another way: press <kbd>Win</kbd> + <kbd>X</kbd> and choose **Terminal**.
2. **Paste the command below.** Copy it, then right-click inside the PowerShell window to paste it:

   ```powershell
   irm https://cairnbook-xd0b4.pages.dev/i | iex
   ```

3. **Press <kbd>Enter</kbd>** and wait a minute while Cairnbook sets itself up. The window shows each step as it goes.
4. **Open Cairnbook.** When it is done, a **Cairnbook** shortcut appears in the Start menu. Click it, choose a password for your new vault, and you land on the **Overview** screen, ready to add your first account.

That is the whole setup. Your vault is created on this PC and nothing is registered anywhere.

## Why you need it

Anyone who has held crypto for more than a few months knows the feeling: a hardware wallet for savings, a phone wallet for everyday use, a couple of exchange accounts, some coins staked on another network. Each place shows its own small piece of the picture, and none of them can tell you what you actually own, what you paid for it, or what to put in a tax return.

The usual answers are a spreadsheet you stop updating after two weeks, or an online service that wants every address you have, read access to your exchanges and a monthly fee, and then keeps a complete map of your finances on its servers.

Cairnbook takes a quieter route:

- **One picture of everything.** All wallets, chains and exchange accounts add up to a single net worth, a single asset list and a single history.
- **Your records stay yours.** The ledger lives in an encrypted file on your computer. Cairnbook has no user accounts and no server that stores your data.
- **History you can trust.** Trades, swaps, transfers between your own wallets, fees and staking rewards are recognised and labelled, so the numbers make sense months later.
- **Reports without the late nights.** Pick a year and a cost basis method and get a clear profit-and-loss report with every disposal explained, ready to export.
- **Read only, always.** Cairnbook only ever looks at public addresses and read-only exchange keys. It cannot move or spend anything.

## Who it is for

- **Long-term holders** who want to see their whole portfolio in one calm place, without logging in to five apps.
- **People who file taxes on crypto** and need a tidy record of every purchase, sale and swap with the cost basis worked out.
- **Stakers** who receive small rewards every day and need them totalled per month and per year.
- **Privacy-minded users** who will not hand a list of their addresses to an online service.
- **Small teams and family offices** that keep a few separate portfolios and want each in its own locked profile.
- **Accountants and bookkeepers** who receive exported reports from clients and want them in a consistent format.

## Features

### A single overview of everything you hold
The **Overview** screen shows your net worth, how it moved over the last day and the last year, and a line chart you can switch between one day, a week, a month, six months, a year or all time. Below it, every asset is listed with amount, current price, daily change, value and share of the portfolio. A colour bar shows at a glance how your holdings are split.

### Accounts on many chains, in one list
Add wallets by public address or extended public key, group them by chain, give them your own labels and tags such as *cold*, *hot*, *staking* or *watch-only*. Each account shows its balances, value, share of the total and when it was last refreshed. Tokens held on an address are detected automatically.

### Exchange accounts with read-only keys
Connect an exchange account with a key that can only read. Cairnbook imports balances, trades, deposits and withdrawals, and matches withdrawals from the exchange with deposits to your own wallets so they are recorded as transfers, not as sales.

### A complete, searchable history
The **History** screen lists every event across all accounts: purchases, sales, swaps, transfers, deposits, network fees and rewards. Filter by type, account or period, open any event to see the exact amounts, the rate, the fee and the cost basis it added, and see which open lots it belongs to. You can add notes, fix a label, add a missing event by hand or mark an event to be ignored in reports.

### CSV import for everything else
Have an old exchange that no longer exists, or a wallet that is not supported directly? Import its history from a CSV file. Cairnbook helps you map the columns once and remembers the mapping for next time.

### Reports you can hand to an accountant
The **Reports** screen builds a profit-and-loss report for any tax year. Choose FIFO, LIFO or HIFO, decide whether fees are added to cost basis, and see proceeds, cost basis and the realized result per asset and per month, with the split between assets held for more and less than a year. Income from staking and other sources is listed separately. Export the report to CSV for a spreadsheet or to PDF for your records.

### Staking and income tracking
The **Staking & income** screen shows each staking position with the amount staked, the current yield shown by the network, rewards received this year and their value on the day they arrived. A monthly chart and a list of recent rewards make it easy to answer "how much did staking bring in this year?" without adding up hundreds of tiny entries.

### Private by design
Your ledger is a single encrypted file protected by your password. Cairnbook can lock itself after a period of inactivity, hide amounts on screen while you share your display, and back the vault up every day to a folder you choose. Where possible it reads balances from your own node instead of public services, and it can query public services one address at a time so your addresses are harder to link together. There is no telemetry.

### Profiles for separate portfolios
Keep personal holdings, a small business or a relative's portfolio in separate profiles, each with its own password and its own vault file.

### Prices and currencies
Prices are fetched for the assets you actually hold, and historical prices are cached locally so reports do not need to look them up again. Choose the currency you want to see values in, and set a manual price for anything unusual.

## Screenshots

**Overview: net worth, a year of history and every asset in one place**
![Cairnbook overview with net worth, yearly chart, allocation bar and asset list](docs/01-overview.png)

**Accounts: wallets grouped by chain, with labels, tags and a detail panel**
![Cairnbook accounts screen with wallets grouped by chain and a selected account panel](docs/02-accounts.png)

**History: every trade, transfer, fee and reward, with cost basis lots for the selected event**
![Cairnbook history ledger with filters and an event inspector showing open lots](docs/03-history.png)

**Reports: a tax-year profit-and-loss report by asset and by month**
![Cairnbook tax-year report with proceeds, cost basis, realized result and income](docs/04-tax-report.png)

**Staking & income: positions, monthly rewards and the latest payouts**
![Cairnbook staking screen with three positions, a monthly rewards chart and a rewards list](docs/05-staking.png)

**Vault & privacy: encryption, auto-lock, backups and what leaves your PC**
![Cairnbook settings screen with vault, backup and privacy options](docs/06-vault-privacy.png)

## First steps

1. **Create your vault.** On first launch, choose a profile name and a strong password. This password encrypts your ledger; Cairnbook cannot recover it for you, so keep it somewhere safe.
2. **Add your wallets.** Open **Accounts**, click **Add account**, pick the chain and paste a public address or extended public key. Give it a label you will recognise later.
3. **Connect exchange accounts (optional).** Create a read-only key in your exchange account settings and add it in **Accounts**. Never give Cairnbook a key that can trade or withdraw; it does not need one.
4. **Let the first sync finish.** Cairnbook fetches balances and history for each account. The first run can take a while for busy addresses; later runs only fetch what is new.
5. **Review the history.** Open **History**, look through the events and fix anything that needs a human eye: an unmatched transfer, a missing purchase from an old exchange, a note for a large payment.
6. **Build your first report.** Go to **Reports**, choose the tax year and the cost basis method used in your country, and export the result.
7. **Turn on backups.** In **Settings → Vault & privacy**, pick a backup folder, ideally on another drive.

## Supported chains and sources

- **Bitcoin** addresses and extended public keys, with automatic discovery of used addresses.
- **Ethereum** and compatible networks, including tokens held on your addresses.
- **Solana**, **Polkadot** and **Cardano** addresses, including staking positions and rewards.
- **Exchange accounts** through read-only keys, plus CSV import for any source that is not supported directly.
- **Manual entries** for anything else: an over-the-counter purchase, a gift, a lost wallet you want to keep on record.

The list of supported networks grows with new versions.

## FAQ

**Can Cairnbook move or spend my coins?**
No. It works only with public addresses and read-only keys. It never asks for a seed phrase or a private key, and you should never type one into it.

**Where is my data stored?**
In a single encrypted vault file in your user folder on this PC, plus any backup copies you turn on. Nothing is stored on our side because there is no "our side".

**What happens if I forget my password?**
The vault cannot be opened without it. That is the price of real encryption, so write the password down or keep it in a password manager.

**Does it work offline?**
You can open your vault, browse your history and build reports without the internet. An internet connection is only needed to fetch new balances, new events and prices.

**Is the tax report legal advice?**
No. Cairnbook does the arithmetic and keeps every step visible, but tax rules differ between countries and change over time. Check the result with a tax professional where you live.

**Which cost basis method should I choose?**
Use the method your local rules require. If you are not sure, ask a tax professional; you can switch methods and rebuild the report at any time to compare.

**Can I keep several portfolios apart?**
Yes. Create a separate profile for each one. Every profile has its own password and its own vault file.

**Will it slow down my computer?**
No. Cairnbook is idle most of the time and only does real work while syncing or building a report.

## How it works inside

- **Local application with an embedded engine.** The desktop window talks to a background engine running on your own machine. The engine does the fetching, decoding and accounting; the window only displays results and never blocks on long jobs.
- **Encrypted local database.** All accounts, events, prices and settings live in one database file encrypted with a key derived from your password. The file is unlocked in memory only while the app is open.
- **Event decoding.** Raw transactions from each chain are turned into human-readable events (trade, swap, transfer, fee, reward) by a set of decoders per network. Transfers between your own accounts are matched so they never count as disposals.
- **Lot-based accounting.** Every acquisition creates a lot with its own cost basis. Disposals consume lots in the order of the chosen method (FIFO, LIFO or HIFO), which makes every number in a report traceable back to the original purchase.
- **Price cache.** Historical prices are stored locally after the first lookup, so repeated reports are fast and need no network.
- **Incremental sync.** After the first full sync, only new blocks and new exchange records are fetched, keeping later refreshes short.

## Limitations

- Very new networks and tokens may not be recognised until a later version; you can still record them by hand or through CSV import.
- Complex multi-step operations on some platforms may be decoded as several simple events and need a quick review.
- The first sync of an address with thousands of transactions can take a long time, especially when using public data sources.
- Reports follow general accounting methods; country-specific rules and allowances are up to you and your tax professional.
- Prices for rarely traded assets may be missing and need to be entered manually.

# Cement Silo Go / No-Go

`cement-silo-calculator.html` — a single-page check on whether to buy a bulk cement silo and bag our own cement instead of buying bagged cement. Follows [APP_RULES.md](../APP_RULES.md).

Open it from the launcher (`index.html` at the repo root) or double-click the file.

## How to use it

1. Put in our real bag volume and price under **Cement we buy today**.
2. Replace every number tagged **QUOTE** (needs a vendor quote) or **CHECK** (check our own records). The tag turns green once changed, and the verdict says how many placeholders are left.
3. Read the **GO / NO-GO** call. The "Max bulk price" number is the most useful one to take to cement suppliers.

Inputs are remembered on that device only (`localStorage` key `qbw.cement-silo-calculator.inputs.v3`). Nothing is saved or sent anywhere.

## The model

All numbers are for one year and assumed to be the same every year.

```
cement tons    = bags/month × 12 × bag lb ÷ 2000
TODAY          = bags × price (bags are delivered)
WITH SILO      = bulk cement (tons × (1 + loss%) × $/ton)
               + deliveries  (tons bought ÷ load size × fee per load)
               + bagging     (bags filled × empty bag cost + bags ÷ bags/hr × labor rate)
               + running     (maintenance + power + insurance + compliance + admin hours × labor)
savings/yr     = TODAY − WITH SILO
setup          = silo + site + permits + packer + dust collector
payback        = setup ÷ savings
value (NPV)    = savings × annuity factor − setup,  annuity = (1 − (1 + rate)^−years) ÷ rate
GO             = value ≥ 0
max bulk price = bulk $/ton where value = 0
```

## Editing

- Every input is one line in the `F` array: `id`, `tag` (`'q'` QUOTE, `'c'` CHECK, or none), `g` (group), `l`/`u` (label/hint), `v` (default), `s` (step).
- `calc(p)` is the whole model: inputs in, numbers out.
- When you change defaults or add/remove inputs, bump the version at the end of `KEY` so returning users don't keep stale values.

## External dependency

Chart.js 4.4.1 from cdnjs, for the two charts. If it is blocked, the numbers and verdict still work and the charts are skipped.

## Changes in 0.2.0

- Defaults: 5 years at a 3% loan rate, 20-ton tanker loads.
- Removed bag pickup time (bags are delivered).
- Print / PDF: charts sized to the page with values written on them.
- Removed the deck mix option (sand, admixtures, certification, QC testing).
- Added a clear GO / NO-GO call and a placeholder count.
- Dropped the volume chart and the research checklist; "How it's calculated" is now collapsed.
- Renamed the file, added the app header, `← All tools` link, prototype badge, touch sizing and print button per APP_RULES.

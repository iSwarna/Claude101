---
name: electricity-bill-split
description: Use when recording last month's electricity units for the ground floor and first floor tenants, splitting the common water pump bill in half, and sharing any extra main-bill amount by units %. Saves each month to electricity/ledger.md.
---

# Electricity Bill Split (Ground floor, First floor, Water pump)

Records one month's electricity bill and works out what each tenant pays.

## 1. Ask for the inputs (don't guess any of them)

| Input | Example |
|---|---|
| Billing month | Nov 2026 |
| Main bill amount (₹) | 3,200 |
| Main meter units for the month | 400 |
| Ground floor sub-meter: previous and current reading | 1,200 → 1,350 |
| First floor sub-meter: previous and current reading | 2,000 → 2,180 |
| Water pump bill amount (₹) | 600 |
| Bill period end date (from the bill) | 1 Dec 2026 |
| Meter reading date (when sub-meters were read) | 1 Dec 2026 (if 3 Dec → % mode) |

- If `electricity/ledger.md` exists, read last month's **current** readings and suggest them as this month's **previous** readings. Ask the user to confirm them.
- If a current reading is lower than the previous one, stop and ask (the meter may have been replaced or a reading mistyped).

## 2. Pick the mode: compare the bill date with the reading date

- **Same date → Rate mode.** Follow step 2A.
- **Different dates (e.g. bill up to the 1st, readings on the 3rd) → % mode.** Follow step 2B. The sub-meter units include days the bill doesn't cover, so units × rate won't add up to the bill. Both tenants have the same extra days, so splitting by their units % stays fair.

Tell the user which mode you're using and why.

## 2A. Rate mode (calculate)

```
G_units = ground current − ground previous
F_units = first current − first previous
rate    = main bill ÷ main meter units          (₹/unit, keep 2 decimals)

G_share = G_units × rate
F_share = F_units × rate
pump_half = pump bill ÷ 2

expected = G_share + F_share + pump bill
actual   = main bill + pump bill
excess   = actual − expected                   (equals main bill − G_share − F_share)
```

### When there is an excess (excess > 0)
Split it by each tenant's share of the units used:

```
G_pct = G_units ÷ (G_units + F_units) × 100
F_pct = F_units ÷ (G_units + F_units) × 100
G_excess = excess × G_pct ÷ 100
F_excess = excess × F_pct ÷ 100
```

Save `G_pct`, `F_pct` and `excess` in the ledger so they can be compared next month.

### When excess ≤ 0
- `excess = 0`: nothing extra. Write "–" in the % columns.
- `excess < 0` (the sub-meters add up to more than the main meter): **don't split it**. Show the numbers to the user and ask how to handle it.

## 2B. % mode (bill date ≠ reading date)

```
G_units = ground current − ground previous
F_units = first current − first previous
G_pct = G_units ÷ (G_units + F_units) × 100
F_pct = F_units ÷ (G_units + F_units) × 100
pump_half = pump bill ÷ 2

Ground floor pays = main bill × G_pct ÷ 100 + pump_half
First floor pays  = main bill × F_pct ÷ 100 + pump_half
```

There's no rate or excess in this mode: the whole main bill is shared by %. In the ledger, write "–" for Rate and Excess, and `% mode (bill to <date>, read <date>)` in Notes. Then skip to step 3's check and rounding.

Example (same inputs, read on 3 Dec): G_pct = 45.45, F_pct = 54.55 → Ground pays 3,200 × 45.45% + 300 = 1,755, First pays 3,200 × 54.55% + 300 = 2,045.

## 3. Final amounts (Rate mode)

```
Ground floor pays = G_share + pump_half + G_excess
First floor pays  = F_share + pump_half + F_excess
```

Check: Ground pays + First pays = main bill + pump bill (allow ±₹1 for rounding). Round each payable to the nearest rupee and give any rounding difference to the larger payer.

## 4. Record in `electricity/ledger.md`

Create the file with this header if it doesn't exist. Add one row per month and never overwrite an earlier row. If the month already has a row, ask before replacing it.

```markdown
# Electricity Ledger

| Month | Bill to | Read on | Main bill ₹ | Main units | Rate ₹/unit | G prev→curr | G units | F prev→curr | F units | Pump bill ₹ | Excess ₹ | G % | F % | Ground pays ₹ | First pays ₹ | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

Example row (using the inputs above):

`| Nov 2026 | 1 Dec | 1 Dec | 3200 | 400 | 8.00 | 1200→1350 | 150 | 2000→2180 | 180 | 600 | 560 | 45.45 | 54.55 | 1755 | 2045 | Excess split by units % |`

(Worked out: G_share = 1,200, F_share = 1,440, pump_half = 300, excess = 3,200 − 2,640 = 560, G_excess = 254.55, F_excess = 305.45.)

## 5. Report to the user

Give a short summary: units, rate, each tenant's breakdown (units share + pump half + excess share = total), and the excess % noted for next month. If last month's ledger row had an excess, show both months' excess and % side by side.

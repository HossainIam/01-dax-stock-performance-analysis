## Why Adjusted Prices? (Dividend Adjustment)

### Theory
When a company pays a dividend, the cash leaves the company, so the share price
drops by roughly the dividend amount on the **ex-dividend date**. Shareholders lose
nothing: the price falls, but they receive the dividend in cash.

Raw prices show this drop as a loss. To measure the **total return** (price change
plus dividends), all prices **before** the ex-dividend date are scaled down by an
adjustment factor. Prices from the ex-dividend date onwards stay unchanged.

### Math
For a dividend $D$ and the closing price $P_{t-1}$ on the day before the ex-dividend date:

$$
\text{Factor} = 1 - \frac{D}{P_{t-1}}
$$

$$
P^{\text{adj}}_{s} = P_{s} \times \text{Factor} \quad \text{for all days } s < t
$$

With several dividends, the factors multiply going back in time.

### Example: Allianz (ALV.DE), May 2026
- Dividend: €17.10 per share, ex-dividend date 8 May 2026
- Close on 7 May 2026: €388.70

$$
\text{Factor} = 1 - \frac{17.10}{388.70} = 0.956
\qquad
388.70 \times 0.956 = 371.60
$$

| Date | Raw close (€) | Adjusted close (€) |
|---|---|---|
| 7 May 2026 | 388.70 | 371.60 |
| 8 May 2026 | 369.10 | 369.10 |

| Return on 8 May | Raw | Adjusted |
|---|---|---|
| Daily return | −5.0% | −0.7% |

The raw series shows a false −5% loss. The adjusted series shows the real
move, because shareholders received €17.10 in cash.

### In this project
Prices are downloaded with `yfinance` using `auto_adjust=True`, so all returns
are total returns (before taxes and fees). The DAX (`^GDAXI`) is a performance
index that already includes reinvested dividends, so the comparison is like-for-like.


### Dividend Timeline: Which Date Matters?

A dividend has several dates. Only the **ex-dividend date** moves the share price.

| Date (Allianz 2026) | Name | Meaning |
|---|---|---|
| Feb 2026 | Declaration date | Company announces the dividend; the price does not drop |
| 7 May 2026 | Last cum-dividend day | Owners at the close receive the dividend |
| **8 May 2026** | **Ex-dividend date** | Share trades without the dividend; the price opens about €17.10 lower |
| 12 May 2026 | Payment date | Cash is paid to shareholders; no price effect |

The adjustment factor therefore uses the **close of the last cum-dividend day**
(7 May), because that is the last price that still includes the dividend.

### Price Drop on the Ex-Date
On the ex-dividend date, the price falls by **about** the dividend amount, never exactly,
because normal market movement continues that day:

$$
\Delta P_{\text{ex-date}} \approx -D + \text{market move}
$$

Allianz, 8 May 2026:

| Component | Amount (€) |
|---|---|
| Expected drop (dividend) | −17.10 |
| Actual drop (388.70 → 369.10) | −19.60 |
| Market move that day | −2.50 (−0.7%) |

The −0.7% is the "true" daily return shown by the adjusted series. In practice the
drop can differ from the dividend, partly because of dividend taxes, but
"price falls by about the dividend" is the standard rule.

# Stock split
## Stock Splits

### Theory
A **stock split** increases the number of shares and lowers the price per share
in the same proportion. The company's value and each shareholder's total
investment do not change. It is like exchanging a €100 note for two €50 notes.

Companies split mainly to keep the share price affordable and easy to trade.
A **reverse split** does the opposite: fewer shares, higher price.

Raw prices show a split as a fake crash (e.g. −50% in a 2-for-1 split).
Adjusted prices correct this so returns stay accurate.

### Math
For a split ratio $r$ (e.g. $r = 2$ for a 2-for-1 split) on day $t$:

$$
P^{\text{adj}}_{s} = \frac{P_{s}}{r} \quad \text{for all days } s < t
$$

Example: 2-for-1 split, price before split €200:

| | Shares held | Price (€) | Value (€) |
|---|---|---|---|
| Before split | 1 | 200 | 200 |
| After split | 2 | 100 | 200 |

Adjusted price before the split: 200 / 2 = €100, so there is no fake −50% return.
## Why is it "about" and not exact?
- The exchange sets the new reference price = old close ÷ ratio (exactly half for 2-for-1).
- After the market opens, the price moves normally with news and demand.
- So the real opening price can be a bit higher or lower than exactly half.

## Do I lose money?
No. Example with a 2-for-1 split:

| | Shares | Price | My value |
|---|---|---|---|
| Before | 1 | €200 | €200 |
| After | 2 | €100 | €200 |

The broker (e.g. Scalable) puts the extra shares in my account automatically.

## Why does this matter for analysis?
- **Raw prices** show a fake crash on the split date (−50% for 2-for-1).
- **Adjusted prices** divide all older prices by the ratio, so the fake drop disappears.
- That's why I use `auto_adjust=True` in yfinance.
## What happens to the market price?
On the split date, the share starts trading at about:

    new price ≈ old price ÷ split ratio

| Split | Price starts at about | Example: old close €200 |
|---|---|---|
| 2-for-1 | half (÷ 2) | ~€100 |
| 3-for-1 | one third (÷ 3) | ~€66.67 |
| 3-for-2 | two thirds (÷ 1.5) | ~€133.33 |
| 1-for-10 (reverse) | ten times (× 10) | ~€2,000 |

Important: "half" only applies to a 2-for-1 split. Always divide by the ratio.

### Limitation / Future Work
Siemens plans to spin off part of Siemens Healthineers (1 Healthineers share
for every 2 Siemens shares), effective 30 April 2027. A spin-off works like a
dividend paid in shares, so the Siemens price will drop and must be adjusted
the same way. This falls outside the current data window.
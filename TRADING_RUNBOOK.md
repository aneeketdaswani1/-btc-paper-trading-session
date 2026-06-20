# TradingView Paper Trading Runbook
> Read this file at the start of every new session. Everything needed to resume trading is here.

---

## 1. Setup — Is TradingView MCP Running?

```bash
# Check if TradingView Desktop is open with CDP on port 9222
# Run this first in any new session:
tv_health_check
```

If it fails:
- Open TradingView Desktop app manually
- The MCP server auto-connects via CDP at localhost:9222
- MCP server lives at: `/Users/aniketdaswani/tradingview-mcp-jackson/`

---

## 2. Chart Layout

The chart must be in **split-pane layout** with exactly these symbols:
- **Pane 0 (left/top)**: OKX:BTCUSDT — 1M timeframe
- **Pane 1 (right/bottom)**: OANDA:XAUUSD — 1M timeframe

Additional assets (ETH, SOL) are scanned by switching pane 0 temporarily.

**Indicators on chart (must be visible):**
| Indicator | Pane | Purpose |
|-----------|------|---------|
| `BTC/Gold Dual v3: Trend + Breakout + Sweep` | Both | Primary signal: SIG_LONG/SHORT, ADX, REGIME, SuperTrend, EMA50/200 |
| `VWAP` | Pane 0 | Intraday bias: price above = bull, below = bear |
| `Active Cross ATR [Universal]` | Pane 1 (Gold) | Exact TP/SL levels for Gold trades |
| `Relative Strength Index` | Both | Momentum gate (50-75 long, 25-50 short) |
| `Moving Average Exponential` ×2 | Both | EMA50 + EMA200 trend filter |

> Note: MACD, Bollinger Bands, Stochastic cannot be added via MCP API — not supported by chart_manage_indicator. VWAP works.

**Indicator outputs to read via `data_get_study_values`:**
- `SIG_LONG` / `SIG_SHORT` — entry signals (1 = active)
- `SIG_TREND_L` / `SIG_TREND_S` — trend confirmation
- `SIG_BREAK_L` / `SIG_BREAK_S` — breakout signals
- `ADX` — strength filter (only enter if ADX > 20)
- `REGIME_TREND` / `REGIME_RANGE` — market regime
- `SuperTrend` — dynamic SL reference + direction
- `EMA50`, `EMA200` — trend direction
- `VWAP` — intraday mean reversion reference
- `LongSL`, `LongTP`, `ShortSL`, `ShortTP` — from Active Cross ATR (Gold)

---

## 3. The Trading Strategy

### Assets Traded
| Asset | Symbol | Size | Strategy | Timeframe |
|-------|--------|------|----------|-----------|
| Bitcoin | OKX:BTCUSDT | 0.007 BTC | Dual v3 Indicator | 5M |
| Gold | OANDA:XAUUSD | 0.5 oz | PDH/PDL Sweep | 1M |

---

### STRATEGY A — BTC: Dual v3 Indicator Scalper

**Entry (LONG):**
```
1. ADX > 25                    ← HARD FILTER — no exceptions
2. REGIME_TREND = 1            ← must be trending, not ranging
3. SIG_LONG = 1                ← primary indicator signal
4. SuperTrend = BULL           ← price above SuperTrend line
5. Price above EMA50           ← trend confirmed
```

**Entry (SHORT):**
```
1. ADX > 25                    ← HARD FILTER
2. REGIME_TREND = 1
3. SIG_SHORT = 1
4. SuperTrend = BEAR
5. Price below EMA50
```

**Exit:**
- SL: SuperTrend level (set broker-side at entry)
- TP: 2x risk from entry (set broker-side at entry)
- Force exit: SuperTrend flip OR REGIME flips back to RANGE

---

### STRATEGY B — Gold: PDH/PDL Stop Sweep Reversal

**The Idea:** Big money sweeps retail stops above PDH / below PDL to fill their own orders, then reverses hard. We trade that reversal on 1M chart.

**SELL Setup (PDH Sweep):**
```
1. Price breaks ABOVE PDH on 1M (any candle's HIGH > PDH)
2. Wait — do NOT enter yet
3. Watch for first RED candle to close after the break
4. Entry: next candle's LOW goes below red candle's LOW → SELL at market
5. SL: above red candle's HIGH + $0.50 buffer
6. TP1: nearest swing low — book 50%, move SL to entry (breakeven)
7. TP2: next swing low — let remaining 50% run
```

**BUY Setup (PDL Sweep):**
```
1. Price breaks BELOW PDL on 1M (any candle's LOW < PDL)
2. Wait — do NOT enter yet
3. Watch for first GREEN candle to close after the break
4. Entry: next candle's HIGH goes above green candle's HIGH → BUY at market
5. SL: below green candle's LOW - $0.50 buffer
6. TP1: nearest swing high — book 50%, move SL to entry (breakeven)
7. TP2: next swing high — let remaining 50% run
```

**State machine (tracked in paper_state.json → gold_state):**
- `watching` → monitoring for PDH/PDL break
- `sweep_detected` → break confirmed, watching for reversal candle (timeout: 8 bars)
- `await_entry` → reversal candle closed, watching for entry trigger
- `in_position` → trade active, monitoring SL/TP

**Skip the trade if:**
- No reversal candle forms within 8 bars (~8 min) of the sweep → reset to `watching`
- High-impact news event (NFP, CPI, FOMC) on the calendar

**Gold PDH/PDL source:** Read from `BTC/Gold Dual v3` indicator output: `PDH` and `PDL` fields.

**Gold size:** 0.5oz (~$33 margin at 50x leverage — fits $49.67 balance)

---

### Risk Per Trade
- Max 1 open position at a time (BTC OR Gold, not both)
- BTC: ~$0.50 risk per trade on $49.67 balance
- Gold: SL defined by reversal candle range (typically $5-15/oz on 1M)

---

## 4. Community Sentiment (TradingView Public Ideas)

Fetch at session start + refresh every ~30 minutes. Use `WebFetch`:

```
WebFetch("https://www.tradingview.com/ideas/bitcoin/", "Extract top 8 trade ideas: direction, entry, target, stop, reasoning")
WebFetch("https://www.tradingview.com/ideas/ethereum/", "Extract top 5 trade ideas: direction, entry, target, stop, reasoning")
```

**Scoring:**
- Count bullish vs bearish ideas
- Score = bullish_count / total
- ≥ 0.7 → STRONGLY BULLISH — prefer longs
- 0.4–0.7 → NEUTRAL — trade both directions
- ≤ 0.3 → STRONGLY BEARISH — prefer shorts

**Session snapshot (2026-06-17):**
- BTC: 4/8 bullish = NEUTRAL-BEARISH | Key support: $64,918 | Bear targets: $63,600–$63,800
- ETH: 3/5 bullish = NEUTRAL-BULLISH | Key support: $1,750 | Bull target above $1,790

---

## 5. How to Place a Trade on TradingView Paper Trading

### Step 1 — Open Order Form
```javascript
// Switch to correct asset on pane 0 first
pane_set_symbol(0, "OKX:ETHUSDT")  // for ETH, SOL etc
// Gold: pane 0 must show XAUUSD
pane_set_symbol(0, "OANDA:XAUUSD")

// Click Buy or Sell button
ui_click(by="data-name", value="buy-order-button")   // LONG
ui_click(by="data-name", value="sell-order-button")  // SHORT
```

### Step 2 — Set Units (React native setter — required)
```javascript
const el = document.querySelector('input[data-property-id="qty"]') 
  || Array.from(document.querySelectorAll('input')).find(i => i.closest('[data-name="order-panel"]') && i.value.match(/^\d/));
Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value')
  .set.call(el, '0.009');
el.dispatchEvent(new Event('input', {bubbles:true}));
```

### Step 3 — Enable TP/SL
```javascript
// Checkboxes: first = TP toggle, second = SL toggle
const checkboxes = document.querySelectorAll('input[type="checkbox"]');
checkboxes[0].click();  // enable TP
checkboxes[1].click();  // enable SL

// Set values via native setter
const tpInput = document.querySelectorAll('input[class*="input"]')[1];
Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value')
  .set.call(tpInput, '65900');
tpInput.dispatchEvent(new Event('input', {bubbles:true}));
```

### Step 4 — Submit
```javascript
document.querySelector('button[data-name="submit-order"]').click()
```

### Critical Notes
- **Units field needs React native setter** — `el.value = x` silently fails
- **SL must be BELOW entry for LONG** — TV rejects if above
- **Gold minimum size is 0.5oz** — 1oz needs ~$86 margin, over $50 balance
- **After closing position manually, cancel TP/SL orders** — orphan orders stay open
- **SL does not persist on OKX paper trading** — edit dialog SL checkbox resets. Monitor manually.
- **For Gold**: switch pane 0 to XAUUSD BEFORE signal fires if ADX > 35 (signals move in 1-2 bars)

---

## 6. Starting the Loop

In any new Claude Code session, run:
```
/loop Paper trade BTC/USDT AND XAUUSD on TradingView using the BTC/Gold Dual v3 indicator signals. Each cycle: 1) check BTC pane (index 0) then Gold pane (index 1), 2) read price and indicator values for each, 3) check open position SL/TP first, 4) check for entry signals on both, 5) update paper_state.json at /Users/aniketdaswani/tradingview-mcp-jackson/paper_state.json, 6) print a clean dual status line. Only enter if ADX > 20. State file tracks balance, position, and trade history.
```

**At session start also run:**
```
WebFetch BTC + ETH ideas from TradingView → score sentiment → store in paper_state.json community_sentiment field
```

The loop runs every 60 seconds (self-paced via ScheduleWakeup).

---

## 7. State File

Always check `/Users/aniketdaswani/tradingview-mcp-jackson/paper_state.json` at session start.

```json
{
  "balance_usdt": 50.32,
  "position": null,
  "trades": [...],
  "session_pnl": 0.13,
  "cycle": 8,
  "community_sentiment": { "BTC": "NEUTRAL-BEARISH", "ETH": "NEUTRAL-BULLISH" },
  "rules_locked": { "adx_min": 20, "full_autonomy": true }
}
```

---

## 8. Key Lessons Learned (do not repeat these mistakes)

| # | Mistake | Fix |
|---|---------|-----|
| 1 | Entered BTC long when ADX=16 | **ADX must be > 20 before any entry — hard filter** |
| 2 | Entered BTC long when ADX=17 | Same — ADX rule is non-negotiable |
| 3 | TP/SL toggle click opened dropdown | Use `input[type="checkbox"]` not text click |
| 4 | Units field ignored JS assignment | Use React native setter for ALL input fields |
| 5 | SL set above entry on long | TV rejects — SL must be below entry for LONG |
| 6 | Gold order form unavailable in split layout | Switch pane 0 to XAUUSD via pane_set_symbol(0, ...) |
| 7 | Orphan TP/SL orders after manual close | Always cancel TP/SL orders after any manual close |
| 8 | Gold signal missed — price moved $11 | Pre-position Gold on pane 0 when Gold ADX > 35 |
| 9 | Duplicate order on retry | Check orders table before retrying — first order may have filled |
| 10 | ETH ADX 21.6 setup faded next cycle | ADX can drop fast — only enter when signal AND ADX both confirmed same bar |

---

## 9. MCP Tools Quick Reference

```
pane_focus(index)                    → switch active pane (0=BTC, 1=Gold)
pane_set_symbol(index, symbol)       → set symbol on specific pane
chart_set_symbol("OKX:ETHUSDT")      → change symbol on current pane
quote_get()                          → current price
data_get_study_values()              → all indicator values (SIG_LONG, ADX, VWAP, etc.)
chart_manage_indicator(add, "VWAP")  → add VWAP to chart (works; MACD/BB do not)
data_get_pine_labels(study_filter)   → TP/SL levels drawn on chart
ui_evaluate(expression)              → run JavaScript in TV browser context
ui_click(by, value)                  → click UI elements
capture_screenshot(filename)         → save screenshot to screenshots/
WebFetch(url, prompt)                → fetch TradingView public ideas
```

---

## 10. Multi-Asset Scan Order (each loop cycle)

```
1. pane_focus(0) → read BTC signals + VWAP
2. chart_set_symbol("OKX:ETHUSDT") → read ETH signals
3. chart_set_symbol("OKX:SOLUSDT") → read SOL signals
4. pane_set_symbol(0, "OKX:BTCUSDT") → restore BTC on pane 0
5. pane_focus(1) → verify OANDA:XAUUSD → read Gold signals
6. Rank by: ADX strength → signal count → community sentiment → VWAP alignment
7. Trade highest-ranked asset IF:
   - ADX > 20 AND primary SIG fires
   - Price on correct side of VWAP
   - Community sentiment not opposing
   - No open position already
```

---

## 11. Community Ideas — What to Watch

**BTC Key Levels (as of 2026-06-17):**
- Support: $64,918 → $63,800 → $63,600
- Resistance: $65,300 → $67,000 → $69,500
- Below $64,918: majority of ideas flip bearish
- Above $65,300: majority of ideas flip bullish

**ETH Key Levels (as of 2026-06-17):**
- Support: $1,750 (must hold for bulls)
- Breakout: $1,790 → confirms bullish move to $1,850–$1,980
- Bear scenario: below $1,750 → $1,520 target

---

*Last updated: 2026-06-17 | Balance: $50.32 | Session P&L: +$0.13 | Cycle: 8*
*New in this session: VWAP added to chart, TradingView community ideas scanning added, entry rules tightened with VWAP filter*

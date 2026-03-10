# Avg Green vs Red Candle Move Indicator

A simple TradingView indicator that measures **buyer vs seller strength** using candle body movement.

Instead of relying on complex indicators, this approach compares the **average price movement of bullish candles and bearish candles** over a configurable lookback period.

The goal is to observe which side of the market is applying more pressure.

---

## Indicator Preview

![Indicator Preview](image.png)

---

## Idea

Markets often reveal strength through **candle body size**.

- Large bullish candles suggest **strong buying pressure**
- Large bearish candles suggest **strong selling pressure**

This indicator measures:

Average bullish candle move  
vs  
Average bearish candle move  

over the last **N candles**.

---

## How It Works

For a given lookback period:

1. Calculate the absolute move of each candle body.
2. Separate candles into:
   - Green candles (close ≥ open)
   - Red candles (close < open)
3. Compute:
   - Average bullish candle move
   - Average bearish candle move
4. Plot both values as two lines.

---

## Indicator Output

The indicator plots two lines:

**Green Line**  
Average movement of bullish candles.

**Red Line**  
Average movement of bearish candles.

When the **green line rises above the red line**, bullish candles are stronger on average.

When the **red line rises above the green line**, bearish candles dominate.

---

## Usage

This indicator is most useful as a **momentum filter or confirmation tool**.

Examples:

- Confirm trend direction
- Validate breakout strength
- Filter trades from other strategies
- Detect shifts in buyer/seller dominance

It is not intended to be used as a standalone trading system.

---

## Parameters

`Lookback Period (N)`

Number of candles used to compute the averages.

Typical values:

- 20
- 50
- 100

---

## Implementation

Written in **TradingView Pine Script v5**.

The indicator computes averages dynamically and updates on every bar.

---

## Motivation

Many indicators focus on price averages or oscillators.

This indicator focuses on something simpler:

**How much price actually moves when buyers or sellers are in control.**

By comparing the average movement of bullish and bearish candles, it becomes possible to observe **momentum imbalance in the market**.

---

## License

MIT License
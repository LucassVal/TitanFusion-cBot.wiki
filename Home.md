# Welcome to TitanFusion Library 📚

**The official documentation for the TitanFusion cBot (v2.5).**

> **Quick Navigation:**
> 1. [Installation & Setup](#-installation--setup)
> 2. [Strategy Logic](#-strategy-logic)
> 3. [Parameter Reference](#-parameter-reference)
> 4. [Optimization Guide](#-optimization-guide)
> 5. [Community & Contribution](#-community--contribution)

---

## ⚠️ Important Disclaimer

**TitanFusion is an enthusiast-led project.**
The code provided here is for educational purposes. It includes robust risk management features, but trading financial markets carries a high level of risk.
* **ALWAYS** test on a DEMO account first.
* Past performance does not guarantee future results.
* You are responsible for your own capital.

---

## 🛠 Installation & Setup

### Prerequisites
* **Platform:** cTrader Desktop (Windows)
* **Asset:** Optimized for **XAUUSD (Gold)**.
* **Timeframe:** **H1 (1 Hour)** is mandatory for the logic to work correctly.

### Step-by-Step
1.  **Download:** Get the `.cs` file from the [Code](../../) tab.
2.  **Install:**
    * Open cTrader > **Automate** tab.
    * Click **New cBot** > Delete sample code > Paste TitanFusion code.
    * Click **Build** (Ctrl+B).
3.  **Run:** Add an instance to the XAUUSD H1 Chart and press Play.

### 🕒 The "Timezone Lock" Feature
You do **NOT** need to configure trading hours.
* TitanFusion v2.5 is hardcoded to run on **UTC Time**.
* It automatically detects the **London & New York Overlap** (08:00 to 18:00 UTC).
* It ignores your broker's specific server time offset (UTC+2/UTC+3), ensuring you always trade during high liquidity.

---

## 🧠 Strategy Logic

TitanFusion runs three distinct strategies simultaneously, protected by a global "Chaos Guard".

### 1. Scalper Module (Mean Reversion)
* **Concept:** Prices rarely move in a straight line. This module bets on short-term reversals.
* **Trigger:** RSI (14) crosses back from Overbought (70) or Oversold (30) levels.
* **Safety:** It waits for the candle to **CLOSE** (`OnBar`) before entering. This prevents "falling knives".

### 2. Breakout Module (Volatility)
* **Concept:** When volatility dies (Bollinger Squeeze), an explosion follows.
* **Trigger:** Price closes outside the Bollinger Bands with a strong candle body.
* **Filters:**
    * **Band Width:** Checks if the bands were tight before the explosion.
    * **Body Ratio:** Rejects Dojis or large wicks.

### 3. Pullback Module (Trend Following)
* **Concept:** "Buy the dip" in a verified trend.
* **Trigger:**
    1. Identifies Trend using Fast/Slow EMAs.
    2. Waits for RSI to dip (correction).
    3. Enters in the direction of the trend.

### 🛡️ The Chaos Guard (Circuit Breaker)
Before processing any strategy, the bot checks the **ATR (Average True Range)**.
* If `Current Volatility > Max Volatility Limit` (e.g., 50 pips on Gold), the bot **PAUSES** all trading.
* This protects the account during News Spikes, Flash Crashes, or War Headlines.

---

## 📖 Parameter Reference

### 1. Money Management
| Parameter | Description |
| :--- | :--- |
| **Use Auto-Compound** | If `True`, increases lot size as your account grows. |
| **Risk % Per Trade** | % of balance to risk per trade (Recommended: 1% - 3%). |
| **Enable Profit Shield** | Locks daily profit if a target is reached. |

### 2. Smart Exits
| Parameter | Description |
| :--- | :--- |
| **Trailing SAR** | Moves Stop Loss following the Parabolic SAR indicator. |
| **Partial TP** | Closes 50% of the position when profit hits `1.0x ATR`. |

### 3. Filters & Visual
| Parameter | Description |
| :--- | :--- |
| **Min Volatility** | Minimum ATR required to trade (avoids dead markets). |
| **Max Spread** | Maximum allowed spread cost in pips. |
| **Show Text Info** | Displays status on the chart. Disable for optimization speed. |

### 4. Chaos Guard
| Parameter | Description |
| :--- | :--- |
| **Max Volatility** | The "Panic" threshold. Pauses bot if ATR is too high. |
| **Flat Market Pips** | Pauses Trend strategies if Moving Averages are overlapping. |

---

## 🧪 Optimization Guide

### The "Fitness" Function
We included a custom `GetFitness` method in the code. When optimizing in cTrader, select **"Fitness"** as your criteria (instead of Net Profit).
* It penalizes high **Drawdown** heavily.
* It rewards a high **Sharpe Ratio** (stability).

### Recommended Ranges (Gold H1)
Try these ranges to tune the bot:
* **RSI Period:** 12 to 16 (Step 2)
* **BB Deviation:** 1.8 to 2.2 (Step 0.1)
* **Max Band Width:** 40 to 60 (Step 10)

---

## 🤝 Community & Contribution

This project lives on GitHub. We encourage you to:
1.  **Fork** the repository.
2.  **Experiment** with new filters.
3.  **Share** your `.cbotset` files or Pull Requests.

Let's build the best open-source Gold bot together.

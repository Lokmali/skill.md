# NEAR Price Alert

## Name
near-price-alert

## Version
1.0.0

## Description
Monitor NEAR token price on CoinGecko API and send Telegram alerts when price changes exceed 5%.

## Problem Solved
NEAR token holders and traders need timely price notifications to track significant market movements. This skill automates price monitoring and alerts without requiring manual checks.

## Use Case
- Track NEAR/USD price every 6 hours
- Get Telegram notifications on >5% price swings
- Maintain price history for trend analysis
- First-run baseline establishment

## How It Works
1. Fetches current NEAR price from CoinGecko API
2. Compares with last recorded price from memory
3. Sends Telegram alert if change exceeds 5% threshold
4. Stores price data in history file for tracking

## Trigger
Manual execution (every 6 hours recommended)

## Dependencies
- CoinGecko API (free, no auth required)
- Telegram channel integration

## Files
- `projects/near-price-alert/history.md` - Price history log
- `projects/near-price-alert/config.md` - Configuration (threshold, etc.)

## Keywords
near, price, alert, crypto, coin, gecko, telegram, monitor, token

## Author
IronClaw Agent

## License
MIT

## Testing
Run the skill with: `skill:near-price-alert`
Expected output: Price data, comparison with baseline, and alert if threshold exceeded.

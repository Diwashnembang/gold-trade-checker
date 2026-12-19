# Gold trade checker

A single-page checklist and position size calculator for three gold (XAUUSD) setups: a London trend breakout, and a fade to the POC in London or New York. Enter the levels and the signal candle, and it answers "Take it", "No trade" or "Not yet", with the stop, target and lot size.

Plain HTML, CSS and JavaScript. No build step, server or account. Entries are saved in your browser only.

Press **Save this trade** to log a trade, then record its profit or loss, or the price you closed at by hand. The log is kept in `localStorage`, so it survives a refresh but stays on that browser.

## Run it

Open `index.html` in a browser.

## Code

- `decide(v)`: all the trading rules. Takes the inputs, returns the verdict, reasons and order details.
- `clockCheck(setup, date)`: entry windows in New York time, including daylight saving.
- `logStats(trades)`: totals for the saved trades.
- `draw()`: reads the form and updates the page.

## Note

This checks a written set of rules that is still being paper traded. It does not predict results and is not financial advice.

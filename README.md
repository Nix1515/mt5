# Northstar browser-only trading simulator

The app is implemented in `index.html`. It requests one-minute candles directly
from Twelve Data for the selected XAU/USD or BTC/USD instrument. Other symbols
keep their simulated prices. Virtual orders, history, and account figures are
stored locally in the current browser; no brokerage orders are sent.

## Use

1. Edit the `TWELVE_DATA_API_KEY` constant in the inline script in `index.html`.
2. Set its value to your Twelve Data key.
3. Publish `index.html` to a static HTTPS host.

The app starts requesting data for the selected live symbol automatically and
waits 8 seconds between successful updates; after a failed request it backs off
up to 60 seconds before retrying. The chart uses one-minute candles, shows up to
500 candles (the first request loads history; later requests fetch only the
latest 10 candles), and supports horizontal drag/swipe and horizontal wheel
scrolling. Visitors do not enter a key and the interface does not show feed/API
setup text.
Local simulated quotes refresh four times per second to keep the interface
responsive without redrawing the whole screen on every animation frame.

The bot manages only the selected live symbol. It opens or reverses a 0.01-lot
virtual position when the fetched price changes direction; it cannot react
faster than the provider's feed updates. Its account defaults are USD $1,000
starting balance, 1:500 leverage, 100 oz per XAU lot, and 1 BTC per BTC lot.
These are simulation assumptions, not verified broker specifications.

## Limitations

- Browser-direct requests expose the API key in the published JavaScript and
  network requests. Anyone can inspect it; do not treat it as secret on a
  public site. Rotate it if it is abused. Protecting the key requires a backend
  proxy, which this browser-only build intentionally does not use.
- The provider must allow browser CORS requests from the deployed site. If it
  does not, a backend proxy is required; a static page cannot bypass CORS.
- Each browser profile has its own local orders and account. Clearing site data
  removes them, and they are not synchronized across devices or visitors.
- The bot runs only while the page is open. Faster polling does not turn the
  provider's one-minute candles into tick-by-tick data; provider latency, plan
  limits, and browser connectivity affect update speed. A faster polling
  cadence may consume API quota more quickly.

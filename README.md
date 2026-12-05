<p align="center">
  <img src="https://raw.githubusercontent.com/tapedelta/kline-orderbook-chart/main/assets/media/tick-stream.png" alt="Tick Stream heatmap of BTCUSDT futures with trade bubbles, volume and CVD, rendered by kline-orderbook-chart" width="100%" />
</p>

<h1 align="center">kline-orderbook-chart</h1>

<p align="center">
  Candlestick chart library for trading products, with an orderbook depth heatmap, footprint chart, volume profiles and order-flow indicators on one canvas.
</p>

<p align="center">
  <a href="https://tapedelta.com/docs/charting-library/getting-started"><strong>Documentation</strong></a> ·
  <a href="https://tapedelta.com/docs/charting-library/api-reference">API reference</a> ·
  <a href="https://tapedelta.com/examples">Live demos</a> ·
  <a href="https://tapedelta.com/chart-library/pricing">Pricing</a> ·
  <a href="./CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/kline-orderbook-chart"><img alt="npm version" src="https://img.shields.io/npm/v/kline-orderbook-chart?color=0a7cff&label=npm" /></a>
  <img alt="dependencies" src="https://img.shields.io/badge/dependencies-0-brightgreen" />
  <img alt="license" src="https://img.shields.io/badge/license-commercial-orange" />
</p>

---

## Install

```bash
npm install kline-orderbook-chart
```

With **Vite**, exclude the package from dependency pre-bundling so the dev server serves its engine file:

```javascript
// vite.config.js
export default { optimizeDeps: { exclude: ['kline-orderbook-chart'] } }
```

Other bundlers and SSR frameworks: see [Getting Started → Bundlers](https://tapedelta.com/docs/charting-library/getting-started#bundlers).

## Quick start

```html
<div style="width: 100%; height: 600px">
  <canvas id="chart" style="width: 100%; height: 100%; display: block"></canvas>
</div>
```

```javascript
import { createChartBridge } from 'kline-orderbook-chart'

async function main() {
  const canvas = document.getElementById('chart')
  const chart = await createChartBridge(canvas, { licenseKey: 'YOUR_LICENSE_KEY' })

  const res = await fetch('https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=1000')
  const rows = await res.json()

  chart.setCandleInterval(300)            // seconds per candle
  chart.setPrecision(1)
  chart.setKlines(
    rows.map(r => r[0] / 1000),           // Unix seconds
    rows.map(r => +r[1]), rows.map(r => +r[2]),
    rows.map(r => +r[3]), rows.map(r => +r[4]),
    rows.map(r => +r[5]),
  )
  chart.enableVolume()
  chart.start()

  new ResizeObserver(() => chart.resize()).observe(canvas.parentElement)
}

main()
```

Live updates use `chart.updateLastKline(t, o, h, l, c, v)` for the forming bar and `chart.appendKline(...)` for a new bar. Call `chart.destroy()` when the component unmounts.

## License keys

| Key | Result |
|---|---|
| None | Free tier: candles, volume and basic drawing tools, with a small brand mark. No expiry. |
| Trial key | Every feature for 30 days, with a "Trial" badge. Get one at [tapedelta.com/chart-library/checkout?plan=trial](https://tapedelta.com/chart-library/checkout?plan=trial). |
| Paid key | Your plan's features, no watermark, on the domains (web) or app platform (desktop, mobile) in the key. |

Keys are verified on the device; no network request is made. `createChartBridge` never rejects because of a license problem: an invalid key shows a notice on the canvas, an expired paid key keeps working for 7 days and then runs the free tier, and a string that is not a key (such as `'trial'`) runs the free tier. Details: [Licensing](https://tapedelta.com/docs/charting-library/licensing).

## Features

| Area | Included |
|---|---|
| Chart types | Candles, hollow candles, bars, footprint, Renko, TPO profile chart |
| Order flow | Orderbook depth heatmap, footprint with stacked imbalances, liquidation heatmap, large trades, aggregated liquidations |
| Oscillators | RSI |
| Volume and profile | Volume, VRVP, TPO / Market Profile, CVD, VPIN |
| Structure | EMA Structure, Gaussian VWAP Cloud, Smart Ranges |
| Derivatives | Open Interest, Funding Rate |
| Drawing | Basic tools on every plan; Fibonacci, positions, anchored VWAP, fixed-range profile, auto Elliott and chart patterns on Professional and above |
| Custom indicators | JavaScript plugin API (Professional, Enterprise) |
| Side panels | Orderbook · Depth Profile, DOM Ladder, Tick Stream, Time & Sales tape (Enterprise) |

The library renders data you supply; it does not include market data, application UI (toolbars, settings dialogs, symbol search) or alert delivery. MACD, Stochastic and Bollinger Bands are not built in; they can be written with the custom indicator API.

## Screenshots

Rendered by the library from live public Binance futures data:

<p align="center">
  <img src="https://raw.githubusercontent.com/tapedelta/kline-orderbook-chart/main/assets/media/liquidation-heatmap.png" alt="Liquidation heatmap behind 15-minute candles with the nearest-levels table and an open interest pane" width="100%" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/tapedelta/kline-orderbook-chart/main/assets/media/footprint.png" alt="One-minute footprint chart with bid and ask volume per price, stacked imbalances and a volume profile" width="100%" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/tapedelta/kline-orderbook-chart/main/assets/media/orderbook-dom.png" alt="Orderbook depth profile next to a DOM ladder with traded volume and delta per price" width="100%" />
</p>

Tick Stream, Orderbook and DOM Ladder are Enterprise engines; the liquidation heatmap and footprint are in Professional and Enterprise.

## Orderbook heatmap

The depth matrix is row-major `[rows × cols]`: price rows from `yStart` upward, time columns from `xStart`.

```javascript
const matrix = new Float32Array(rows * cols)
// matrix[r * cols + c] = resting size at price yStart + r * yStep, time xStart + c * xStep
chart.setHeatmap(matrix, rows, cols, xStart, xStep, yStart, yStep)

// each new snapshot: one value per price row
chart.appendHeatmapColumn(column, snapshotTs, yStart, yStep)
```

## Footprint

```javascript
chart.setFootprintTickSize(10)
chart.footprintEnsureLen(candleCount)
// 5 numbers per trade: [barIndex, price, qty, isBuyerMaker (0|1), tsSec]
chart.footprintAddTradeBatch(new Float64Array(flatTrades))
chart.setChartType(1)        // 0 candles, 1 footprint, 2 Renko, 3 TPO
```

## Drawings

```javascript
chart.startDrawing('fib')                          // user places it
const json = chart.exportDrawingsJson()            // save
chart.importDrawingsJson(json)                     // restore
chart.onDrawingComplete(() => save(chart.exportDrawingsJson()))
```

## React

```jsx
import { useEffect, useRef } from 'react'
import { createChartBridge } from 'kline-orderbook-chart'

export function Chart({ licenseKey, candles }) {
  const canvasRef = useRef(null)
  const chartRef = useRef(null)

  useEffect(() => {
    let cancelled = false
    createChartBridge(canvasRef.current, { licenseKey }).then((chart) => {
      if (cancelled) { chart.destroy(); return }
      chartRef.current = chart
      chart.start()
    })
    return () => { cancelled = true; chartRef.current?.destroy(); chartRef.current = null }
  }, [licenseKey])

  useEffect(() => {
    const chart = chartRef.current
    if (chart && candles) chart.setKlines(candles.t, candles.o, candles.h, candles.l, candles.c, candles.v)
  }, [candles])

  return <canvas ref={canvasRef} style={{ width: '100%', height: '100%', display: 'block' }} />
}
```

Vue, Svelte and resize handling: [framework integration](https://tapedelta.com/docs/charting-library/react-integration).

## TypeScript

The package ships `index.d.ts`. The methods declared there are the supported API, and the [API reference](https://tapedelta.com/docs/charting-library/api-reference) is generated from it. Other members visible on the runtime objects are internal.

## Performance

Measured with the built-in benchmark suite on an Apple M-series Mac in Chrome, 10,000 candles:

| Measurement | Result |
|---|---|
| Engine start | 6 ms |
| First render, 50,000 candles | 9.1 ms |
| Render frame with volume and two indicators | 0.10 ms |
| Pan / zoom / crosshair frame | 0.11 ms |
| Live candle update | 1.4 ms |
| Heatmap column update | 0.17 ms |

## Browser support

Chrome and Edge 90+, Firefox 90+, Safari 15.4+, iOS Safari 15+, Android Chrome 90+.

## Native desktop

The same engine is available as a precompiled Rust library for native desktop apps (GPUI, wgpu, skia), under the same commercial license. See [Native & Desktop](https://tapedelta.com/docs/charting-library/native-gpui).

## Versioning and support

- The package follows [Semantic Versioning](https://semver.org/). Breaking changes to the declared API happen only in major versions and are listed in the [changelog](./CHANGELOG.md).
- Support: <support@tapedelta.com>.

## License

Commercial software. Use requires a license from Tape Delta, except for the free tier described above. See [LICENSE](./LICENSE).

© 2025–2026 Tape Delta. All rights reserved.

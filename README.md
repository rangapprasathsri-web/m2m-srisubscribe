# m2m-srisubscribe — Browser MQTT Subscriber

Lightweight single-page web utility for subscribing to an MQTT topic over secure WebSockets (`wss://broker.hivemq.com:8884/mqtt`) and displaying incoming messages live with timestamps and a pulse animation.

Pairs with [`m2m-sripublish`](https://github.com/rangapprasathsri-web/m2m-sripublish) for browser-based machine-to-machine (M2M) messaging demos.

---

## Tech Stack

- **Frontend:** Single-file HTML5, CSS3, Vanilla JavaScript
- **MQTT Client:** `mqtt.js` loaded from unpkg (`https://unpkg.com/mqtt/dist/mqtt.min.js`)

---

## Repository Layout

```text
m2m-srisubscribe/
└── index.html   # Topic input, WSS broker connection toggle, live payload viewer with timestamp
```

---

## How to Run

Open `index.html` in a browser (or serve it via `python3 -m http.server 8000`):

1. Enter the MQTT topic to listen on (e.g., `testtopic/1` to match `m2m-sripublish`).
2. Click **Connect & Subscribe**.
3. Incoming payloads published to that topic appear in real time with their receive timestamp.

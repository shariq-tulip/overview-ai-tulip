# Overview AI cameras + Tulip

A Tulip app asks an Overview AI camera (tested on the OV20i) to inspect a part and gets the verdict back in under a second:
`pass`, `fail`, `review` or `no_part`, with the failing region named. Every result can be logged to a Tulip
Table and published to a Unified Namespace over MQTT.

| File | What it is |
|---|---|
| `ov20i-tulip-flow.json` | Node-RED flow for the camera |
| `Overview AI Quick Inspect.tar.gz` | Starter Tulip app: live feed, Inspect button, result, logging |
| `extras/` | Optional: HTTP connector, widget source, table columns |

## Set up (about 15 minutes)

**On the camera**
1. Train the recipe. Set its trigger to **Manual**.
2. Turn **HTTPS** on and keep HTTP on. The Tulip Player PCs must trust the camera's certificate
   (see *HTTPS* below).
3. With the recipe active: Recipe Editor → IO Block → Configure IO → ☰ → **Import** `ov20i-tulip-flow.json` → **Deploy**.
   The flow is saved with that recipe.

**In Tulip**
1. Apps → **Import** `Overview AI Quick Inspect.tar.gz`.
2. In the app, set the default of **Camera URL** to `https://<camera-ip>` and **Live Feed URL** to
   `https://<camera-ip>/live-feed`.
3. Run it on a Player on the camera's network and press **Inspect**.

Check the camera on its own: `curl -X POST -H 'Content-Type: application/json' -d '{}' http://<camera-ip>/node-red/api/inspect`

## Add vision to any Tulip app

The starter app is the pattern to copy:
- Your own Tulip button (or a step opening, a barcode scan, a pedal) stores `randomstring()` in a text variable.
- The **Overview AI Direct Inspect** widget watches that variable, calls the camera straight from the Player,
  and writes the result into an object variable.
- A trigger on the widget's `inspected` event does the rest: show the result, log it, move on when it passes.
  The `error` event carries a message if the camera can't be reached.

Result fields: `result`, `flagged_rois`, `min_confidence`, `roi_details`, `rois`, `image_url`, `inspection_id`,
`inspection_time`, `recipe_id`, `camera_id`, `cycle_ms`.

## Camera flow

Three groups, joined by link nodes so each can be exported or deleted on its own:
- **1. Tulip over HTTP:** `POST /node-red/api/inspect`, `POST /node-red/api/change-recipe` (body `{"id": <recipe>}`)
- **2. Tulip over MQTT / UNS (optional):** `<TOPIC_BASE>/cmd/inspect` in, `<TOPIC_BASE>/result` out
- **Camera core:** capture, grading, live video between captures, recipe change

Settings are the tab's environment variables (double-click the **Tulip** tab). The main ones:

| Setting | Default | Meaning |
|---|---|---|
| `FAIL_CONFIDENCE` | 0.85 | A non-pass class at or above this fails the ROI |
| `PASS_CONFIDENCE` | 0.5 | A pass class at or above this passes; anything else is `review` |
| `PASS_CLASS_REGEX` | `^(pass\|good\|ok)` | Which class names count as pass |
| `RESULT_HOLD_MS` | 2500 | How long the result image stays on the live feed |
| `TOPIC_BASE`, MQTT broker | | Only for the MQTT group |

## HTTPS

Tulip pages are HTTPS, so the Player blocks anything the camera serves over plain HTTP. HTTPS is needed for the
live feed and the Inspect widget. Upload a certificate for the camera's IP on its HTTPS settings page, then trust
the certificate (or the CA that signed it) on each Player PC:
- Mac: `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain <ca>.crt`
- Windows (admin): `certutil -addstore Root <ca>.crt`, then fully quit and reopen the Player.

## Sites with a Tulip on-prem connector host

`extras/connector-ov20i.json` defines an HTTP connector with `Inspect` and `Switch Recipe` that calls
`http://<camera-ip>/node-red/api/...` through the connector host. Same result fields, no HTTPS needed for the
inspect itself, about 0.2 s slower.

## If something's off

| Symptom | Fix |
|---|---|
| Inspect times out | Recipe trigger must be **Manual** (or Node-RED Trigger), and the flow deployed while that recipe was active |
| Live feed or Inspect blank / blocked in Tulip | HTTPS off, or the Player doesn't trust the certificate |
| Feed frozen on the last image | Recipe is in Node-RED Trigger mode; use Manual for live video |
| Connector says success but nothing happens | The path must start with `/node-red/api/` |
| Too many `review` results | Train more images, or lower `PASS_CONFIDENCE` |

# 10-minute demo — run of show

**Goal:** show one continuous story across both actors in 10 minutes. Everything not on the
happy path is explained orally (see "Say, don't show" at the end).

**Screen:** `/stage` (student phone on the left, operator console on the right), browser full
screen, on a display at least 1366 px wide. One presenter drives and talks the whole way, so
there are no hand-overs. Keep one hand on the mouse and narrate while things load (the bank
takes 2–4 s, the dock about 1 s).

| Time | Use cases | What the audience sees |
|---|---|---|
| 0:00–0:40 | — | Intro: what the system is, the two actors, live on Render |
| 0:40–2:20 | UC-01, 02, 03 | Find a Hub → reserve EB-0217 → pay → ticket |
| 2:20–3:30 | UC-12 | Operator blocks EB-0217 → phone switches to EB-0221 live |
| 3:30–5:20 | UC-07, 08 | Scan → unlock → ride → return at a dock → fare paid |
| 5:20–6:20 | UC-06 (+04, 05 orally) | Student reports an issue → it appears on the console |
| 6:20–8:00 | UC-09, 10, 11 | Network monitor → H02 overloaded → multi-Hub order → charging schedule |
| 8:00–9:30 | UC-13, 14 | What-if on H02 → recommendations → apply → new orders appear |
| 9:30–10:00 | — | Wrap-up: 94 tests, deployment, one lesson learned |

---

## Before the demo (5 minutes early)

1. **Primary: run it locally** on the presenter laptop: `npm run dev`, open
   `http://localhost:5173/stage`. No cold start, and nobody else can change the data.
   **Backup:** `https://smart-emobility-hub.onrender.com/stage`. Open it 2 minutes early
   (the free tier takes up to a minute to wake). Ask classmates not to open the live URL during
   your slot, since everyone shares one demo state.
2. Open **Demo tools → Reset demo** (tap twice). The clock reads **14:36**, Mon 02/11/2026.
3. Check that no amber "Demo simulator changed" banner is showing. If it is, press
   **Back to normal**.
4. Close the Demo tools drawer. Zoom the browser so both halves are readable from the back of
   the room (90–110 %).
5. Have `mvp/screenshots/` open in another window, in case the network or laptop fails.

---

## 0:00–0:40 · Intro

> "Smart E-Mobility Hub coordinates shared e-bikes, parking and charging across the VNU-HCM
> campus. On the left is the student app, on the right the operator console. They share one
> server, so anything one side does shows up on the other within a second. The demo clock
> starts at 14:36 so the timers are predictable."

## 0:40–2:20 · Find, reserve and pay (UC-01, 02, 03)

1. Phone, **Hubs** tab: point at **H06 — Disconnected**.
   > "If a Hub stops reporting, we show it as stale and block bookings there instead of showing
   > wrong numbers."
2. Tap **H01 KTX Khu A**. Show the vehicle list: battery, status, price per hour.
3. **Reserve** on **EB-0217** → the summary shows the 5,000 VND fee and the 15-minute pickup
   window → **Confirm & Pay**.
4. Wait about 2–4 s for the bank → the ticket shows **VR-…  Confirmed**, pick up before **14:51**.
   > "Payment goes through the bank gateway asynchronously. Declined and timeout cases are
   > handled too. I'll mention those at the end."

## 2:20–3:30 · Operator blocks the vehicle → live push (UC-12)

1. Console → **Incidents → New incident**: resource **EB-0217**, category *Vehicle failure*,
   description "brake check" → **Create incident**.
2. **Start handling** → **Block resource** (note: "brakes").
3. The panel lists the affected reservation: **moved to EB-0221**.
4. **Point at the phone:** the **"Vehicle replaced"** banner has appeared; the ticket now says
   **EB-0221** with the same deadline.
   > "No refresh. The server pushed this to the student the moment the operator blocked the bike."

## 3:30–5:20 · Pick up, ride, return (UC-07, 08)

1. Phone, on the ticket: **I'm at the Hub — scan to pick up** → **Scan EB-0221**.
2. Inspection screen → **Unlock & Start Trip** → the dock opens about 1 s later and the trip
   timer starts.
3. **Demo tools → Clock → +15 min**, then close the drawer. The fare so far goes up.
4. **End Trip.** First tap **I've docked it — End Trip** without docking → **"Not docked yet"**.
   > "The trip only ends when the dock confirms the latch, so nobody pays for a bike they didn't
   > really return."
5. Tap a vacant dock, e.g. **D-01** → the trip closes, the fare is charged → the receipt shows
   **Paid**, with the ride time and the unlock fee.

## 5:20–6:20 · Report an issue (UC-06; UC-04, 05 orally)

1. Phone, **Report** tab: category *vehicle failure*, resource a vehicle at H01, description
   "flat tyre" → **Send report** → **IR-…** linked to an incident.
2. **Point at the console:** the **Incidents** count in the sidebar goes up; open it and show the
   linked report with the student's description.
   > "Parking reservations and charging sessions use the same reserve-and-pay pattern we just
   > saw: choose a time window, the system holds a space or a charging slot, then the bank
   > confirms."

## 6:20–8:00 · Monitor, redistribute, smart charging (UC-09, 10, 11)

1. Console → **Network monitor**: the KPI row, the H06 *Disconnected* banner, and the H02/H04
   low-battery banners.
2. Click **H02** (Overloaded, ~97 %). The panel shows the **Redistribution plan**: one leg per
   nearby Hub, nearest first, each filled only up to 70 %.
   > "An overloaded Hub sends its excess to several nearby Hubs, not just one."
3. **Create order** on the first leg → **Confirm** → **RO-… Assigned**. The vehicles show
   *In Redistribution*.
4. **Smart charging**, Hub H01 → **Generate Schedule**. Show the priority queue and the load
   chart staying under the peak limit → **Apply Schedule**.
   > "Each session counts its charger's full rating, either 7 or 22 kW. The Hub limit is 76 % of
   > its installed power, so the scheduler never plans a slot over the line."

## 8:00–9:30 · What-if and apply (UC-13, 14)

1. Network monitor → **H02** panel → **Run What-if Simulation**. Point at the violet banner:
   **"SIMULATION — results do not change live data."**
2. Scenario **A · Demand surge**, Hubs H02, H03, H05, **+60 %** → **Run simulation**.
3. Show before → after: demand met, average wait, Hubs short, and the recommendations.
4. Tick the recommendations → **Apply N selected…** → the review rechecks each one against the
   live state → **Confirm and apply** → each one shows **Applied** with its RO-…
5. Open **Redistribution orders**: the new orders are listed with source **simulation**.
   > "The simulation runs on a copy. Only Apply touches live data, and it rechecks first, because
   > the world may have changed since the simulation."

## 9:30–10:00 · Wrap-up

> "The MVP is TypeScript with Express and WebSocket on the back end and React on the front end.
> It holds data in memory, with no database, as the brief allows. We have 94 automated tests
> named after our test-case IDs, and it's deployed on Render. One lesson learned: our state
> machines from Sub2 carried straight into code, but things like the charging power formula
> were left open in the design, and we had to pin them down while building."

---

## Say, don't show (one line each, if asked)

| Topic | One-liner |
|---|---|
| Payment declined / timeout (UC-02 E2, UC-08 E2) | The reservation hold is released; an unpaid fare blocks new bookings until **Pay now** succeeds; a late bank answer is refunded. |
| Unlock failure (UC-07 E3) | An incident opens on the dock automatically, and the reservation moves to another vehicle. |
| Breakdown during a trip (UC-12 8c) | The operator confirms it; the student's trip closes, the fare is waived, and the student is told why. |
| Hub full on return | The app lists nearby Hubs with free docks; the trip keeps running until the student docks. |
| Parking / charging (UC-04, 05) | Same pattern: time window → hold → pay → confirmed; a charging-point fault moves the session within 15 min or refunds it. |
| What-if B, C, D | B: return wave (overflow → multi-Hub moves and redirecting returns); C: charging points fail (re-plan, apply keeps them free); D: charging demand surge. |
| Redistribution transfer | Demo tools → Transfers → Departed / Arrived moves the order to Completed and updates both Hubs. |
| Shared demo state | One in-memory state; Reset demo puts everything back to 14:36 and the seed data. |

## If something goes wrong

| Problem | Fix |
|---|---|
| Live URL loading forever | Switch to the local `npm run dev` tab (or the other way round). |
| Payment stays "Processing" | Demo tools → Bank: check it is at **Success**; press **Back to normal**. |
| Phone didn't update after the block | Wait 1–2 s; if still stale, tap the Hubs tab and back. Then say it out loud and continue. |
| Lost track of the state | **Reset demo** and skip to the next section; each section can also be shown from a fresh reset. |
| Running over time | Cut **Smart charging** (step 4 of the UC-09–11 part) first, then the order creation; keep the what-if. |

## Solo presenter tips

- Say the use-case ID as each section starts ("this is UC-07, Pick Up Vehicle") so the graders
  can map what they see to the report.
- Mention once, in the intro or wrap-up, that the use cases were specified by the whole group
  (report Table 0.1) and the MVP implements them.
- Open the Demo tools drawer only twice: for **+15 min** in the ride, and if something needs
  **Back to normal**. Close it straight after.
- Silence while a screen loads feels long. Have a sentence ready for the bank wait (2–4 s) and
  the unlock (about 1 s).

## Rehearse once

Do one full timed run the day before, using the same laptop, browser and screen size. Write down
where it went over time, and cut from the "Running over time" order above.

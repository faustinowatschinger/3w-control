# 3W Control

Industrial IoT platform to monitor and remotely operate cold-storage rooms for fruit. It reads each plant's PLCs, centralizes telemetry in real time, fires alerts, and lets technicians adjust setpoints from a desktop, mobile and web app.

Built for **3W S.R.L.**, an industrial refrigeration and controlled-atmosphere company in the Alto Valle region of Río Negro and Neuquén (Argentina), which installs and maintains the cold rooms of fruit-packing plants in the area. It is in production and connected to 6 client plants.

> This repository is a showcase: the code belongs to the project and is not published. What's here is the problem, the architecture and the technical decisions.

## The problem

A controlled-atmosphere fruit room holds months of harvest. If the temperature drifts out of range, the glycol stops circulating or a compressor stops, the damage can be large and silent.

Before this system:

- Each plant had its own PLCs and HMI panels, but the data stayed locked inside the plant.
- A failure was found when someone saw it on the panel or when the technician arrived at the plant.
- Changing a setpoint meant driving there or calling someone who was in the machine room.
- Each plant had a different integrator, different PLC programs and a different way in (Modbus TCP, Modbus over a serial bus, or only SCADA exports), so there was no common view.

## What I built

An end-to-end system, from the PLC to the technician's screen:

- **On-site gateways.** One Raspberry Pi per plant runs one or more Node.js gateway processes that talk Modbus to the PLCs (TCP, or Modbus ASCII over an RS-485 serial bus) or pick up the SCADA's CSV exports over FTP, normalize the data and publish it to the backend over WebSocket.
- **Central real-time backend.** Receives snapshots from every plant, stores current state and per-minute history, evaluates alerts and pushes the data to connected apps.
- **Cross-platform app.** Desktop (Windows and macOS), iOS, Android and web, from a single codebase. Navigates plant → room or equipment, shows live values and history charts, and writes setpoints to the PLC.
- **Alert engine.** Thresholds from the PLC and defined in software, the PLC's own alarm bits, trend analysis that warns before a variable crosses its limit, and notifications by push and email.
- **Safe writes to the PLC.** Every setpoint change travels app → backend → gateway → PLC. The gateway validates it against the plant's register map (type, range and scale), writes are enabled plant by plant and equipment by equipment, the value is read back to confirm it, and every change is audited with the user who made it.
- **Operations features.** Fruit-loading treatments per room, service work orders with photos and PDF export, and a change log of every setpoint change, whether it was made from the app or the plant's own panel.
- **AI layer, in validation.** An assistant that answers questions about a plant using read-only tools over the data and a knowledge base built from the PLC programs, evaluated against its own test set. It is off by default and not yet available to plant users.

## Architecture

```mermaid
flowchart TB
    subgraph planta["Plant (one Raspberry Pi per plant)"]
        plc["PLCs for rooms, machine room,<br/>compressors and controlled atmosphere"]
        scada["SCADA / HMI<br/>CSV export over FTP"]
        pub["Gateway processes<br/>Node.js publisher"]
        plc -- "Modbus TCP or serial" --> pub
        scada -- "FTP / CSV" --> pub
    end

    subgraph central["Central server"]
        be["live-backend<br/>Node · Express · Socket.IO"]
        db[("PostgreSQL + TimescaleDB<br/>current state · per-minute history<br/>audit · configuration")]
        alert["Alert engine<br/>thresholds · trend · PLC alarms"]
        ai["AI assistant<br/>Claude · read-only tools"]
        be <--> db
        be --> alert
        be <--> ai
    end

    subgraph usuarios["Users"]
        app["3W Control app<br/>React Native · Electron · Expo"]
        notif["Push and email"]
    end

    pub -- "WebSocket: snapshots" --> be
    be -- "WebSocket: setpoint writes" --> pub
    pub -- "validated write" --> plc
    be <-->|"WebSocket + REST, JWT and RBAC"| app
    alert --> notif
```

Read path: PLC → gateway → backend → database and app. Write path: app → backend → gateway → PLC → read-back confirmation in the app. Everything travels in the same snapshot format (values, setpoints, read quality, stale-data flag), whether it comes from live Modbus or a SCADA CSV export.

## Stack

| Layer | Technology |
|---|---|
| Gateways | Node.js, `modbus-serial` (Modbus TCP and Modbus ASCII serial), `basic-ftp`, `socket.io-client`, PM2, Tailscale |
| Backend | Node.js, Express, Socket.IO, JWT, bcrypt, helmet, rate limiting, pino |
| Data | PostgreSQL + TimescaleDB (compressed hypertables for per-minute telemetry), append-only tables for audit and configuration |
| App | React Native + React Native Web, Expo, Electron with auto-update, custom SVG charts, jsPDF and expo-print |
| Notifications | Expo Push (APNs / FCM) and email |
| AI | Anthropic API (Claude) for the assistant, OpenAI for alert analysis, SQL read-only tools, custom evaluation set |
| Ops | systemd, daily database backups with a tested restore, an independent health monitor for the gateways |

## The hard parts

- **Every plant is wired differently.** Delta PLCs over Modbus TCP, 12 PLCs sharing one RS-485 cable with Modbus ASCII, serial stations behind Modbus gateways, and plants where only SCADA CSV exports are available. Everything converges into one snapshot format. Each snapshot carries its source, live data takes precedence over SCADA imports, and historical batches are insert-only, so history isn't duplicated.
- **Register maps are generated, not hand-written.** Most plants' register maps are generated by reading the original PLC and HMI project files, with validators and a negative self-test that fail if a variable doesn't match. A new plant can be added without transcribing hundreds of addresses.
- **Writing to the PLC with no surprises.** Some PLCs only accept a new setpoint after a confirmation pulse on a separate bit; without it the value is dropped. The gateway sends that pulse, reads the value back to confirm it, and every change goes into a log that database triggers keep from being edited or deleted.
- **Alerts that don't overwhelm.** Debouncing, hysteresis, graded severity, suppression after defrost and when a room is intentionally off, and per-plant gating, so every alert that arrives is one worth acting on.
- **Migration on a live system.** The backend moved from MongoDB to PostgreSQL + TimescaleDB while in production, using dual writes, a resumable backfill and parity checks.
- **Multi-plant isolation.** Role- and plant-based access control, enforced both in the REST API and on WebSocket channels: each user sees only what they're allowed to.
- **Tested.** Around 130 backend test files, plus a separate evaluation set for the AI assistant.

## What changed for operations

- Failures are seen when they happen, not when someone gets to the plant.
- Many fixes are done remotely, without driving out.
- The technician has the same data on their phone as the machine-room panel, with its history.
- Every setpoint change is logged with who made it and when.
- Adding a new plant became a documented procedure, not a custom build.

## My role

I designed, built and run the whole system: surveying each plant, the gateways, the backend, the database, the app, the alert engine, the AI layer, deployment and support. I did it alone, working alongside 3W's technical team, who know refrigeration and validate every change against the real plant.

Faustino Watschinger · [FW Labs](https://fwlabsllc.com)

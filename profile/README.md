<div align="center">

<img src="assets/banner.png" alt="OpsLab Systems" width="100%">

<a href="https://opslabsystems.cloud"><img alt="Website" src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/badge-website.svg"></a> <a href="https://opsgitb.opslabsystems.cloud/s/ops-fivem/introduction"><img alt="Docs" src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/badge-docs.svg"></a> <a href="https://opslabsystems.cloud/store/"><img alt="Store" src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/badge-store.svg"></a> <a href="https://host.opslabsystems.cloud"><img alt="Hosting" src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/badge-hosting.svg"></a> <a href="https://status.opslabsystems.cloud"><img alt="Status" src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/badge-status.svg"></a>

</div>

<br>

We build realistic **FiveM roleplay systems** for serious communities: smart roads and traffic, utilities you can actually run (gas, water, power), police tech, retail with working tills, and the **Ops Hub**, a live web control room for your server.

Every resource is documented end to end (install, configuration, requirements, full API reference) on **[OPS GitB](https://opsgitb.opslabsystems.cloud/s/ops-fivem/introduction)**.

<table>
<tr>
<td align="center" width="25%"><h3>28</h3><sub>FiveM resources</sub></td>
<td align="center" width="25%"><h3>14 live · 13 beta</h3><sub>running on our own server</sub></td>
<td align="center" width="25%"><h3>ESX · QBox</h3><sub>framework bridges, ox_lib + oxmysql</sub></td>
<td align="center" width="25%"><h3>Ops Hub</h3><sub>live map, CAD, SCADA and control web app</sub></td>
</tr>
</table>

## What we make

### 🚧 Roads & Traffic

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 🕳️ **OPS Road Condition**<br><sub><code>ops-roadworks-road</code></sub> | Traffic and weather slowly wear your roads into cracks and potholes, and a road works crew job repairs them step by step. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-roadworks-road) |
| 🚧 **OPS Smart Crash Cushion**<br><sub><code>ops-crashcushion</code></sub> | A telescoping crash cushion that really slows cars down, senses every impact, alerts the emergency services and can be reset remotely. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-crashcushion) |
| 🧂 **OPS Road Gritting**<br><sub><code>ops-gritting</code></sub> | Snow makes the roads icy and slippery, and a winter service crew grits them with a fully kitted salt spreader truck from the Sandy Shores depot. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-gritting) |
| 🧂 **OPS Gritting assets**<br><sub><code>ops-gritting-assets</code></sub> | Streamed gritter models and grit/ice textures used by OPS Gritting. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-gritting) |
| 🚦 **OPS Smart Traffic Lights**<br><sub><code>ops_trafficlp</code></sub> | Every traffic light on the map becomes controllable, with green waves for emergency vehicles, push-to-cross buttons, live congestion and a control panel and API. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-trafficlp) |
| 🔶 **OPS Cone Traffic**<br><sub><code>ops_cone_traffic</code></sub> | NPC traffic slows down at cones and barriers, drives through the open lane beside them, and turns round and finds another way when the road is fully closed. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-cone-traffic) |
| 🟡 **OPS Road Works Beacon**<br><sub><code>ops_rwbeacon</code></sub> | An original cone-top road works warning lamp model, used by OPS Towers for its road beacons. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-rwbeacon) |

### 🚓 Emergency & Policing

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 📷 **OPS ANPR**<br><sub><code>ops-anpr</code></sub> | Number plate recognition for police: fixed and in-car cameras, speed and average-speed cameras, a hotlist, and traffic fines players can pay. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-anpr) |
| 🛞 **OPS Smart Spikes**<br><sub><code>ops-smartspikes</code></sub> | Remote-controlled spike strips for police: portable strips and permanent in-road tyre killers, deployed from a tablet or the Ops Hub. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-smartspikes) |
| 🚧 **OPS Government Tape**<br><sub><code>ops_stfftape</code></sub> | Barrier tape for police, EMS and staff: string tape between walls, vehicles and poles to close off an area, with solid barriers so nobody walks through. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-stfftape) |

### 🏭 Utilities

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 🔥 **OPS Gas**<br><sub><code>ops-gas</code></sub> | A natural gas network you build in game, with a live pressure simulation, a control room, real leak dangers and a gas engineer job. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-gas) |
| 💧 **OPS Water**<br><sub><code>ops-water</code></sub> | A clean water and sewer network you build in game, with a live simulation, a control room, bursts, floods, boil water notices and a water engineer job. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-water) |

### 🏗️ Sites & Infrastructure

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 🚧 **OPS Sites**<br><sub><code>ops-sites</code></sub> | Secured areas, fence segments, gates and shipping containers with business allocation, shared live with the Ops Hub Sites page, a 3D site display and in-world live screens. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-sites) |
| 📡 **OPS Towers**<br><sub><code>opslabs-towers</code></sub> | The OPS network toolkit: cell towers and Wi-Fi for phone coverage, real cabling and telecom kit, power grid, security fencing and gates, road works kit and LED message signs, all built in game. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opslabs-towers) |
| 📦 **OPS Props**<br><sub><code>opslabs-props</code></sub> | The streamed 3D models used by OPS Towers, OPS POS and other OPS resources: network gear, poles, cabinets, road works kit, lighting, power, CCTV, containers, gates and more. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opslabs-props) |
| 🧱 **OPS Fence Map**<br><sub><code>opslabs-fencemap</code></sub> | Bakes the fencing placed with OPS Towers into real map files so fences never despawn and collide like the rest of the map. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opslabs-fencemap) |

### 🛒 Retail & Business

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 🛒 **OPS Supermarket**<br><sub><code>ops-supermarket</code></sub> | Turn any building into a working supermarket with shelves, stock, baskets, self-checkouts, OPS POS tills, promotions and live electronic shelf labels. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-supermarket) |
| 💳 **OPS POS Systems**<br><sub><code>opslabs-pos</code></sub> | Store tills built from OPS kit: card and cash payments, stock, staff shifts, receipts, loyalty, reports and multi-lane support for supermarkets. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opslabs-pos) |

### 🗺️ World & Map

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 🗺️ **OPS Map Editor**<br><sub><code>ops-mapeditor</code></sub> | An in-game 3D map editor: fly around with a free camera, place and move props, lights and effects, edit together in real time, then put your map live for everyone. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-mapeditor) |
| 🧹 **Full Map Revamp**<br><sub><code>full_map_revamp</code></sub> | Clears GTA's power poles, overhead wires, bins, benches and gas stations from the whole map so you can build your own networks and sites on a clean city. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/full-map-revamp) |
| 🚐 **OPSVW Cargo Van**<br><sub><code>opsvwcargo</code></sub> | A custom high-roof panel van in OPS Networking livery, with two cab doors and rear barn doors. Currently disabled while a possible crash is checked. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-paused.svg" alt="Paused"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opsvwcargo) |

### 🛰️ Ops Hub

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 🛰️ **OPS Game Ops Bridge**<br><sub><code>ops_gameops</code></sub> | Connects your FiveM server to an Ops Hub on the same machine: live map, CAD and dispatch, radio, phone lines and remote control of other OPS resources. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-gameops) |
| 🔌 **Ops Hub Bridge**<br><sub><code>opshub_bridge</code></sub> | A zero-config download that connects your FiveM server to its own Ops Hub over the internet: live map, CAD and dispatch, radio, phone and every Ops Hub page through a safe database relay. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opshub-bridge) |

### 🧰 Server Tools

| Resource | What it does | Status | Links |
| :-- | :-- | :-: | :-- |
| 📘 **OPS Guide**<br><sub><code>ops-guide</code></sub> | An in-game guide book (/guide) with step-by-step guides for every OPS system, which other resources can add their own guides to. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-guide) |
| 🛡️ **OPS Admin Hub**<br><sub><code>ops_adminhub</code></sub> | One admin list for every script: scans all your resources for admin permissions and grants them to the people on your list. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-adminhub) |
| ⌨️ **OPS Keybinds**<br><sub><code>ops_keybinds</code></sub> | Blank-by-default keybinds: every script's key starts unbound and players choose their own keys in one /keybind menu. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-beta.svg" alt="Beta"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-keybinds) |
| 🚫 **OPS No Parked Cars**<br><sub><code>ops-noparked</code></sub> | Removes the game's random parked cars from streets and car parks, while leaving player, garage and script vehicles alone. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/ops-noparked) |
| 🔑 **OPS Licence (OPSHUB)**<br><sub><code>opslabs-license</code></sub> | Activates your server with OPSHUB, checks its signed licence and starts only the OPS resources your licence covers. | <img src="https://raw.githubusercontent.com/opslabsystems/.github/main/profile/assets/st-live.svg" alt="Live"> | [Docs](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opslabs-license) |

## How it fits together

```mermaid
flowchart LR
  subgraph FiveM["Your FiveM server"]
    R["OPS resources<br/>roads · utilities · police · retail"] --> B["ops_gameops<br/>bridge"]
    L["opslabs-license"] -.-> R
  end
  B <--> H["Ops Hub<br/>web control room"]
  H --> U["Staff and dispatchers<br/>in the browser"]
  D["OPS GitB docs"] -.-> R
```

## Get started

1. **Browse the docs**: [Introduction](https://opsgitb.opslabsystems.cloud/s/ops-fivem/introduction), [Install order](https://opsgitb.opslabsystems.cloud/s/ops-fivem/install-order), [Repositories](https://opsgitb.opslabsystems.cloud/s/ops-fivem/repositories) and the [Ops Hub REST API](https://opsgitb.opslabsystems.cloud/s/ops-fivem/opshub-api).
2. **Get access** from the [OpsLab store](https://opslabsystems.cloud/store/), or ask us for a licence.
3. **Need hosting?** [OpsLab Host](https://host.opslabsystems.cloud) runs game servers, websites and VMs.

<div align="center">
<br>
<sub>© OpsLab Systems · <a href="https://opslabsystems.cloud">opslabsystems.cloud</a></sub>
</div>

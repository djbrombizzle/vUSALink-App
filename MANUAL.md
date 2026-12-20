# vUSAlink EDST Manual

The complete guide to the vUSAlink EDST system: the web EDST at **[vatflow.io/vusalink/edst](https://vatflow.io/vusalink/edst/)**,
how it delivers CPDLC to VATSIM pilots, and the two Windows companions that connect it to CRC (**vUSALink App** and
**vUSALink-Lite**).

> This manual describes the system as of **v0.3.4 of vUSALink App (November 2026)**. The web EDST updates
> continuously. If something on screen differs from this manual, the page is newer.

## Contents

1. [The system at a glance](#1-the-system-at-a-glance)
2. [How CPDLC works](#2-how-cpdlc-works)
3. [For pilots: connecting to KUSA](#3-for-pilots-connecting-to-kusa)
4. [For controllers: getting started](#4-for-controllers-getting-started)
5. [The screen](#5-the-screen)
6. [The Aircraft List (ACL) row](#6-the-aircraft-list-acl-row)
7. [Menus: sending clearances](#7-menus-sending-clearances)
8. [The MCA: typing ERAM commands](#8-the-mca-typing-eram-commands)
9. [Working CPDLC traffic](#9-working-cpdlc-traffic)
10. [Other windows](#10-other-windows)
11. [Working from CRC: vUSALink App and vUSALink-Lite](#11-working-from-crc-vusalink-app-and-vusalink-lite)
12. [Practice: TEST MODE and VIEW ARTCC](#12-practice-test-mode-and-view-artcc)
13. [Troubleshooting and messages](#13-troubleshooting-and-messages)
14. [Reference](#14-reference)

---

## 1. The system at a glance

| Part | What it is | Where it runs |
|---|---|---|
| **Web EDST** | The controller's screen: an ERAM-style EDST with an Aircraft List, menus, an MCA and CPDLC logs. All EDST logic lives here. | Any browser, at vatflow.io/vusalink/edst/ |
| **KUSA hub** | The CPDLC server. It holds the single Hoppie station **KUSA**, works out which aircraft belong to which controller, and relays messages both ways. | Cloud server |
| **vatflow sign-in** | "Sign in with VATSIM". Proves who you are (your CID) to the hub. | vatflow.io |
| **Hoppie ACARS** | The network pilots' aircraft already use for CPDLC on VATSIM. | hoppie.nl |
| **vUSALink App** | Windows app: the web EDST in its own window, next to CRC, with CRC commands mirrored into it and EDST clearances typed back into CRC. | Your PC |
| **vUSALink-Lite** | Tray program for controllers who keep the EDST in a CRC browser tab. Mirrors CRC commands into that tab. | Your PC |

```mermaid
flowchart LR
    P["Pilot aircraft / ACARS client<br/>(own Hoppie logon)"] <-- "CPDLC to station KUSA" --> H["Hoppie ACARS network"]
    H <-- "poll / send" --> K["KUSA hub"]
    V["VATSIM data feed<br/>+ voice transceivers"] --> K
    N["vNAS controller feed"] --> K
    E["Web EDST<br/>(browser, App or CRC tab)"] <-- "traffic, messages, uplinks" --> K
    E -- "Sign in with VATSIM" --> S["vatflow sign-in"]
    C["CRC"] <-- "commands, CIDs, echo" --> A["vUSALink App / Lite"]
    A <--> E
```

**Why a hub?** Hoppie only lets one program use a station callsign at a time, and browsers can't talk to Hoppie
directly. So one hub is "KUSA" for all of the US and shares the traffic out to every controller. **Controllers never
need a Hoppie logon code.**

---

## 2. How CPDLC works

### 2.1 Coverage and who owns an aircraft

- **US airspace** is every US ARTCC (the `KZxx` centers, plus Anchorage, Honolulu and San Juan). Oakland and New York
  Oceanic are not covered.
- **Airborne aircraft** (50 kt or more) belong to the ARTCC whose boundary contains them. Within 20 nm of a border,
  the neighbouring ARTCC sees them too, dimmed.
- **Aircraft on the ground** (under 50 kt) go to the ground list of the ARTCC they are in.
- **Your frequency wins over geography.** An aircraft tuned to your voice frequency is on your list wherever it is.
- **No re-logon between centers.** When an aircraft crosses into another ARTCC, the hub simply hands the CPDLC
  connection to that ARTCC. The pilot stays logged on to KUSA.

### 2.2 Logon

1. The pilot sends a CPDLC logon to **KUSA**.
2. The hub accepts it automatically (`LOGON ACCEPTED`). Exceptions:
   - The aircraft is more than 50 nm outside US airspace: refused with `OUTSIDE OF KUSA COVERAGE`.
   - A controller forced the aircraft off earlier: the request waits for a controller to accept it (see 9.2).
3. Then the pilot is told whether anyone is providing service:
   - A verified **center** covers their ARTCC, or they're tuned to a verified controller's frequency:
     `ATC COMMS ESTABLISHED. CPDLC SERVICES AVAILABLE.`
   - Otherwise: `CPDLC NOT IN USE UNTIL FURTHER NOTIFICATION`. When a center later comes online and verifies,
     connected aircraft automatically get the ESTABLISHED message.
   - Only a verified `_CTR` "staffs" an ARTCC. FSS, approach and tower positions don't.
4. If the last center leaves, or the aircraft flies into an unstaffed ARTCC: `ATC COMMS TERMINATED.`

### 2.3 Uplinks (controller → pilot)

- The EDST sends the clearance to the hub, which gives it a message number and sends it to the aircraft as KUSA.
- Clearances need a reply (**WILCO** / **UNABLE**). The EDST underlines what's waiting for that reply, and alarms
  if no reply comes within **2 minutes**.
- Up to 5 elements can be combined into one uplink (the uplink queue, 7.10).

### 2.4 Downlinks (pilot → controller)

- **WILCO, UNABLE, ROGER, STANDBY, AFFIRM, NEGATIVE** are matched to the uplink they answer and go to the
  controller who sent it, even if the aircraft has since moved on.
- **Requests** (climb, direct, deviation, voice contact, …) go to the controller who owns the aircraft. If nobody
  answers within 3 to 5 minutes, the hub replies `UNABLE. REVERT TO VOICE.` so the pilot isn't left waiting.
- If no controller covers the aircraft, requests are answered `UNABLE. CPDLC NOT IN USE UNTIL FURTHER NOTIFICATION`.
- Departure clearance requests are the exception: see 2.5.

### 2.5 Departure clearances (DCL)

A pilot on the ground can request a clearance (`REQUEST … CLEARANCE / CLR / DCL / PDC / PREDEP`). It reaches a
verified **DEL, GND or TWR** controller when the aircraft is within 5 nm of that controller's field, even with no
center online. Approach positions don't receive clearance requests. Controllers answer with the CLEARANCE panel
(7.7).

### 2.6 Leaving CPDLC

- **Pilot logs off:** the connection ends.
- **Aircraft leaves US coverage** (more than 50 nm out, on two checks in a row): it gets END SERVICE (or
  `OUTSIDE OF KUSA COVERAGE` if it never had service) and is disconnected. It must log on again to return.
- **Pilot disconnects from VATSIM:** the connection is dropped quietly.
- **Controller actions:** END SERVICE (soft, the pilot can log on again at once) or force logoff (the pilot must
  ask again and a controller must accept). See 9.2.

---

## 3. For pilots: connecting to KUSA

1. Set up your aircraft or ACARS client for **Hoppie CPDLC** with your own Hoppie logon code, as for any VATSIM CPDLC
   station.
2. Send a **CPDLC logon to `KUSA`**.
3. You'll get `LOGON ACCEPTED`, then either `ATC COMMS ESTABLISHED` (a controller is providing service) or
   `CPDLC NOT IN USE UNTIL FURTHER NOTIFICATION` (stay logged on: you'll get ESTABLISHED when a center comes online).
4. Answer every clearance with **WILCO** or **UNABLE**. Use STANDBY if you need time.
5. You don't need to log on again when you cross from one US center to another.
6. On the ground, you can request your departure clearance by CPDLC when a delivery, ground or tower controller at
   your field is online.
7. Log off when you leave US airspace, or the system will end service for you once you're 50 nm outside it.

Voice remains primary. If ATC instructs you by voice, follow voice.

---

## 4. For controllers: getting started

### 4.1 What you need

- A VATSIM account and a **live CPDLC position** on VATSIM:
  - **Full access:** `_CTR` and `_FSS`.
  - **Ground only:** `_DEL`, `_GND`, `_TWR`, `_APP`, `_DEP`. The ACL is locked to ground aircraft.
  - Other callsigns (ATIS, observers, …) can watch but not send CPDLC.
- A modern browser, or vUSALink App (section 11).

### 4.2 Sign in and verify

1. Open **https://vatflow.io/vusalink/edst/** and click **SIGN IN** (top right of the Aircraft List bar). Sign in
   with VATSIM. The chip then shows your CID and name.
2. Connect to VATSIM on your position. The hub finds your position, ARTCC and voice frequency from the live VATSIM
   data. You can't pick an ARTCC yourself. It can take up to about 30 seconds after you connect.
3. **Verify your position** (once per device; it lasts 30 days). Until you do, a bar under the toolbar shows what to
   do. The hub uses one of two methods:
   - **vNAS:** be logged in to vNAS (CRC) on the same CID, active on that position (not as an observer).
   - **Code:** put the code shown (for example `VUSA-AB12K`) anywhere in your VATSIM controller info / ATIS, wait about
     30 seconds, then you can remove it.
4. The mode badge turns **CONTROLLING**. You can now send CPDLC.

You can only be signed in from **one place at a time** per CID. A second browser is refused while the first is active.

### 4.3 The mode badge

| Badge | Meaning |
|---|---|
| **CONTROLLING** | Signed in, on a CPDLC position, verified. Everything works. |
| **vNAS VERIFY** | Signed in, but your position isn't verified yet (4.2 step 3). |
| **SIGN IN TO CONTROL** | Not signed in. You can watch an ARTCC (12.2) or practise (12.1). |
| **VIEW ONLY** | Watching only. |
| **TEST MODE** | Synthetic practice traffic. Nothing is sent. |

---

## 5. The screen

### 5.1 Top buttons

| Button | What it does |
|---|---|
| **↓ / MORE** | Shows a second row: **WIND** (winds aloft), **ALTIM SET** (altimeters), **MCA** (jumps to the MCA). |
| **ACL nn** | The Aircraft List and how many aircraft are on it. Click to close the Departure List. |
| **DEP** | Departure List (10.1). The number is the count of proposed departures. |
| **GPD** | Graphic Plan Display: your traffic as ERAM data blocks on a map, trial plans and conflicts (10.2). |
| **PLANS** | Plans Display: flight plan readouts, trial plans and amendments (10.9). |
| **WX REPORT** | METARs (10.5). |
| **SIG** | SIGMETs and Center Weather Advisories. Yellow, flashing, with `SIG[n]` while any is unread; `SIG✓` when you've read them all (10.3). |
| **NOT** | NOTAMs and TFRs. Yellow with the count, `NOT (n)`, while there are new ones you haven't acknowledged; flashes until you open it (10.4). |
| **GI** | General Information messages between centers. Shows `GI (n)` when unread (10.6). |
| **UA** | Update Area: NTML entries for your facility. Flashes yellow with `UA (n)` while there are ones you have to provide and haven't acknowledged (10.12). |
| **CPDLC ADV** | Confirm/advisory messages for the selected aircraft (7.8). |
| **CPDLC HIST / MSGOUT / ALL** | Message logs: the selected aircraft's history, its uplinks only, or all datalink traffic. |
| **Clock** | UTC time. |
| **LINK** | Appears once vUSALink-Lite has connected. Teal = connected (11.3). |
| **MSG WAIT** | Lit while a pilot message is unread. Click to open it. |
| **LIST** | Opens the small CPDLC list window (10.8). |
| **CRC** | Switches to the compact CRC layout (5.4). |
| **⧉** | Copies the CRC-layout link, for adding the EDST as a CRC browser tab. |

**SAT COMM** is lit while the CPDLC (KUSA hub) connection is up. **ACL** shows how many aircraft are on the list;
clicking it closes the Departure List. **NON-ADSB** turns the GPD's non-ADS-B indicator (a coral A) on and off.
**KEEP ALL** keeps every listed aircraft on the list (K, section 6); click it again to stop. **OUTAGE** and **STATUS**
open the Outage window (10.10).

### 5.2 Aircraft List toolbar

| Control | What it does |
|---|---|
| **Plan Options...** | Posts the selected aircraft's flight plan in the Plans Display and opens its Plan Options menu (10.9). |
| **Hold...** | Hold instructions for the selected aircraft, by CPDLC or recorded only (7.9). |
| **Show** | After clicking an R/Y/A conflict box: shows that conflict on the GPD. |
| **Show ALL** | Shows the selected aircraft's route with all its alerts on the GPD; again: removes them. After clicking a conflict box, **right-click** it for every alert of that type on the list. |
| **Sort...** | The list filter (below; highlighted when not on the default) and the sort order. |
| **Tools...** | **Airspace Status:** activate or close the SAAs in your ARTCC (10.2). **Airport Stream Filter Status:** turn off conflict alerts between aircraft arriving at, or departing, the same airport (10.7). **Restrictions:** LOA and SOP crossings (10.11). **Options:** turn the yellow wrong-altitude mark, the `[PREF ROUTE]` flag, the **N** on new aircraft and the coral non-RVSM box on or off. |
| **Posting Mode** | **Automatic** (default): new aircraft go straight into the sort order. **Manual:** they wait at the bottom, under a double line, oldest first, until you click their **N**. The title bar says which; `UU P` switches it too. |
| **Template...** | Amendment Template for the selected aircraft; nothing selected: Flight Plan Template (10.9). |
| **Clean Up** | Deletes your manual strips whose callsign isn't on VATSIM, and kept (**K**) aircraft that have left the traffic (gray). |
| **ADD/FIND** | Type a callsign, CRC CID, beacon code or part of a callsign and press Enter: selects that row. A live aircraft that isn't listed is added and kept (**K**), whatever the filter (click the K to stop). A proposed flight opens the Departure List. An unknown callsign opens the add form. |

The teal title bar shows the sort order and which aircraft are listed. It turns **yellow** and says **OLD** when the traffic has
not updated for 90 seconds: positions, altitudes and alerts are then out of date. The GPD and the Departure List do the same.

It also lists the neighbouring centers: **dim** when nobody is controlling there, bright when a sector is staffed. Point at one to see who.

**Sort filters:**

| Filter | Shows |
|---|---|
| **SHOW FREQ A/C** (default) | Aircraft tuned to your voice frequency. |
| **SHOW CPDLC ONLY** | Aircraft tuned to your frequency **and** logged on to KUSA. |
| **SHOW ALL A/C** | Everything in your ARTCC (plus the 20 nm border buffer). |
| **SHOW GROUND A/C** | Aircraft on the ground and logged on to KUSA, departing the airport(s) in the **DEP APT** box (blank = any in your ARTCC; `ATL` = KATL; several separated by commas). Ground positions are locked to this filter. |

**Sort by** (click the one in use again for no sorting; remembered):

| Order | Top of the list |
|---|---|
| **ACID** | Callsign, A to Z. |
| **BOUNDARY TIME** | First to cross your center's boundary. Aircraft landing inside, or on the ground, are last. |
| **CONFLICT STATUS** | Red, then airspace alerts, then no conflict; soonest first in each. |
| **CONFLICT TIME** | Soonest conflict of any kind. |
| **DESTINATION** | Destination, A to Z. |
| **SECTOR** | Yours, then by the sector that owns the track (needs CRC data from vUSALink App or Lite). |
| **MY AIRCRAFT FIRST** | Combines with any order: other sectors' and border aircraft go to the bottom. |

Manual strips always show (except in CRC layout). Aircraft you've handed off drop off once they leave your frequency.

### 5.3 Status row

- **VATSIM** status: e.g. `hub KZJX · 42 a/c · 3 CPDLC · ZJX_23 133.300`.
- **CPDLC** status: the hub connection, and short messages such as `verify position to send`.
- **+ ADD A/C / DEL A/C:** add a manual strip (callsign, type, altitude, route; Enter saves, Esc cancels), or delete
  the selected aircraft from the list (or right-click its row). A manual strip is gone; a live aircraft is only taken off
  the list, and not while it has an unacknowledged red alert or an open CPDLC message. `2 Deleted` in the title bar counts them:
  click it to bring them all back, or use ADD/FIND for one. One comes back by itself for a new red alert, a CPDLC message, or
  when it tunes to your frequency again after leaving it.
- **REFRESH:** refresh traffic now (it refreshes every 15 seconds anyway).
- **MAP:** the CPDLC Map (all KUSA traffic and staffed ARTCCs) in a new tab.
- **TEST MODE:** offline practice traffic, when you aren't controlling (12.1).
- **SOUND:** alert volume. 50% is normal, 0% mutes.
- **POSITION bar:** your position and frequency, and what the list is showing.

### 5.4 CRC layout (`?crc=1`)

A compact layout for a CRC browser tab or a small window: one short button bar, the list, the status row and the
MCA. In this layout the list shows **only aircraft logged on to CPDLC and tuned to your frequency**, and stays empty
until your frequency is known. Open it with the **CRC** button, or add `?crc=1` to the address. The **⧉** button
copies that link.

---

## 6. The Aircraft List (ACL) row

From left to right:

| Column | What you see | Click |
|---|---|---|
| **VCI** (green headset) | **Solid:** on your frequency and on CPDLC. **Faint:** on your frequency, not on CPDLC. **Flashing:** asking to log back on after you forced it off. Blank: not on your frequency. | Solid: **force logoff** (asks first). Flashing: **accept logon**. |
| **N / K** (beside the headset) | **N** = new on the list, not looked at yet. Aircraft already there when you open the list or change the filter aren't marked. **K** = kept: it stays on the list whatever the filter, also after it leaves your frequency. If it leaves the traffic (disconnects, or flies out of your area), its row stays gray with the callsign struck out until **Clean Up**. | Any click on the row clears the N. Right-click the first column: keep it, or stop. Click the K: stop. Also **Keep** in Plan Options. **Middle-click** the first column: mark the aircraft as on your frequency by hand (again: off). It's your own reminder: CPDLC and the list filter don't use it. |
| **R / Y / A** | Conflict probe: **R** red, another aircraft within 5 nm and less than 1,000 ft; **Y** yellow, not used; **A** orange, within 3 nm of a special activity airspace you've activated. The number is how many. Bright = on the altitude the aircraft is cleared to (assigned or interim); dark = only if it continues past its interim altitude. Letters in all three boxes mean the aircraft isn't probed: **S** probe stopped, **H** holding, **X** no position. | Left: select (for Show / Show ALL). Middle: **Show All** for that aircraft on the GPD. Right: acknowledge **All Conflicts** or one at a time (click again to undo), stop or resume the probe, clear the hold mark. An acknowledged box is **white**, here, on the GPD and in the Plans Display; it's in color again for a new conflict. |
| **Flight ID** | A small box (white = on CPDLC), the CRC **CID** (only with vUSALink App or Lite), the **callsign** (white when on CPDLC), a yellow **T** (text only) or **R** (receives voice, sends text) from the flight plan remarks, and **(sector)** when another sector owns the track in CRC. Then the message triangle: **▼** pilot message waiting (flashes red until read), **▶** handoff awaiting WILCO, **▲** other uplink awaiting WILCO (red after 2 minutes). **▶\|(11)** = an ERAM handoff typed in CRC (11.1). | The callsign opens the **HANDOFF** menu. A triangle opens the **MESSAGES** window. |
| **PA** (point out) | `P21` = you pointed the aircraft out to sector 21 with `QP` (8.1). | Right-click: acknowledged (dim); again: remove it. |
| **Hot box** (small box by the callsign) | `*` when the aircraft has a note. | Left: opens or closes a line under the aircraft for up to 70 characters (`NORDO`, `REQUEST 350`); empty it to delete the note. **Middle:** moves the aircraft to the **Special Posting Area**, at the top of the list above a tan line, whatever the sort order (again: back). **Right:** highlights the row. All are saved in your browser. |
| **Type** | Aircraft type and equipment suffix. A **coral** `/A` (or `/-` when there is no suffix) means the flight can't fly its route (see Route). | Right-click the coral suffix: acknowledge. |
| **Alt.** | The **assigned** altitude in white, else the filed one, then the present altitude, dim, when it's different: `380 219`. With an interim altitude: `340T390 310` = interim 340, assigned 390, now at 310. `110P350` = cleared to climb or descend **via the procedure** to 110 (7.1). Block: `230B350`. Only a dim altitude: nothing is filed or assigned. **Yellow:** wrong altitude for the direction in which the flight leaves your center (not checked for VFR, blocks, courses close to north or south, or destinations near the boundary). **Coral box:** no RVSM in its flight plan, at FL290-410. **Green underline:** awaiting WILCO. **Red underline:** no reply after 2 minutes. | Opens the **ALT** menu. A red underline: acknowledge it. Right-click a yellow or boxed altitude: accept it (again: show it). |
| **Code** | Current squawk. If the flight plan's assigned code differs, it follows in **amber underline**. | The amber code: uplinks `SQUAWK nnnn` straight away. Elsewhere: the **CODE** menu. |
| **Hdg / Spd** | The **assigned** heading or speed in white when there is one (`H270`, `280`, `M.79`), underlined while it awaits WILCO; the live heading and **ground speed** are dim. A direct or new route ends an assigned heading (`L20` or `-20` = a relative turn or speed, 7.4); RESUME NORMAL SPEED ends an assigned speed; UNABLE removes either. | Heading: **HDG** menu. Speed: **SPD** menu. Right-click an assigned value: delete it (EDST only). |
| **H** | Shows only while an aircraft has a hold. **Yellow** from 5 minutes before the EFC, with a chime. A brown **H** left of the CID = it hasn't reached the holding fix yet; in the alert boxes = it's holding and isn't probed. | Click: the hold data or the route. Middle-click, or click the hold data: **HOLD** menu. Right-click: cancel the hold in the EDST. |
| **Route** | The route in ERAM form: `KRDU..ROA..EKN..IHD.NEST03.KPIT` (`..` between fixes, `.` next to an airway or procedure, airports by their ICAO id). After a direct-to it starts at the present position: `KRIC./.GVE.V38..KCLE`. Left of it, the **remarks indicator**: yellow `*` in a yellow box = flight plan remarks you haven't looked at, white `*` = seen. **Flight ineligible for route:** the route has Q or Y airways (need RNAV) or T airways (need GNSS) the equipment suffix can't fly. The suffix shows coral in front of the route and in the Type column, and a cyan box surrounds the route. **`[PREF ROUTE]`** in cyan, with a box around the route: a departure from your center whose filed route isn't an FAA preferred route that applies to it (altitude, aircraft class, equipment, hours). Point at it to see the preferred route. Not shown once you've amended the route here; your facility's own LOA and SOP routes aren't considered. **`[XXX]`** after an element = it isn't in the navigation data, so the route can't be followed past it (only checked between airports the data covers). A part you changed here is **cyan**. A cyan **`T`** in front = a VATFLOW reroute is waiting (7.6). Underlined while a route, direct, crossing, hold or clearance awaits WILCO. | Opens the **ROUTE** menu. Middle-click: flight plan readout. The `*`: shows the remarks (ICAO `STS/` reason for special handling, then `RMK/`) in place of the route; click again for the route. Right-click the coral suffix: acknowledge (it turns white and the box goes); a route the flight can fly clears it. Right-click `[PREF ROUTE]`: accept the filed route (dim; again: flag it). The cyan `T`: the **TFM Reroute Menu**; right-click rejects the reroute. |

- Click elsewhere on a row to select it (teal); click again to deselect. Many menus and the MCA act on the selected
  row.
- **Dimmed rows** are border-buffer aircraft from a neighbouring ARTCC that aren't on your frequency or working you.
- Click a column heading (Flight ID, Type, Alt., Code, Hdg/Spd, Route) to sort by it.
- The EDST uses the ERAM console font (ERAMv110). Characters it doesn't have fall back to the old EDST font.
- Remarks come from the VATSIM flight plan. `/V/`, `/T/`, `/R/`, `TCAS` and `SIMBRIEF` are left out, so most plans show no indicator. TFM protected segments (white chevrons) aren't shown: VATSIM has no data for them.

---

## 7. Menus: sending clearances

Every menu can be dragged by its title and closes with X or a click outside it. Windows (DEP, GPD, PLANS, SIG, NOT, GI,
WX REPORT, ALTIM SET, WIND, CPDLC logs) stay open until you close them and remember where you put them. Click one, or
its button at the top, to bring it forward; the button closes it when nothing covers it. The GPD, Departure List and Plans
Display have a **box** beside the X that fills the screen (again: back), and they remember the size you drag them to. **M** on
SIG, NOT, GI, WX REPORT and ALTIM SET sets the **LINES**, **FONT** and **BRIGHT**ness of that window. `UU R` resets all of it.
Common buttons:

- **UPLINK:** sends it by CPDLC now.
- **SCRATCHPAD / SPC:** adds it to the uplink queue, to send several elements as one message (7.10).
- **AMEND:** records it in the EDST **without** a CPDLC uplink, for aircraft not on CPDLC. In vUSALink App it is also
  typed into CRC as the ERAM command (11.2). With nothing selected, AMEND removes the last queued element.
- **Reasons:** PD (at pilot's discretion), TFC, IMM (immediately), RES (restricted airspace), EXP (expedite), WX.
  They're added to the end of the message.

### 7.1 ALT menu

- Pick a level (FL450 down to 060), or type one in the box (`350`, `FL350` or `35000`).
- **UPLINK** sends `CLIMB TO AND MAINTAIN FL350` / `DESCEND TO AND MAINTAIN` / `MAINTAIN`. Below FL180 it's in feet
  (`CLIMB AND MAINTAIN 8,000ft`).
- **PD**, **TFC** and the ▼ reasons: as above.
- **LOCAL TALT:** adds the destination altimeter (on automatically below FL180).
- **BLOCK / TO:** a block altitude (`MAINTAIN BLOCK FL240 TO FL260`). Block altitudes are sent by CPDLC only: they
  can't be typed in the MCA, and aren't typed into CRC.
- **TEMP:** marks it as a temporary (interim) altitude. The CPDLC message is the same; CRC gets `QQ` instead of `QZ`.
- **PROC:** a procedure altitude. Sends `DESCEND VIA THE PENCL3 ARRIVAL, EXCEPT MAINTAIN 11,000ft` (or `CLIMB VIA THE ...
  DEPARTURE`), with the SID or STAR from the route. It's kept as an interim, the row shows `110P350`, and CRC gets `QQ P110`.
- **TRIAL PLAN:** checks the picked altitude for conflicts first: opens a trial plan on the Plans Display (10.9) and sends nothing.
  With **TEMP** it's tried as an interim.
- **DELETE INTERIM** (only with an interim altitude): clears it in the EDST and in CRC (`QQ` and the callsign). Nothing goes
  to the pilot.
  The assigned altitude stays; a new assigned altitude ends the interim.
- **X RES:** crossing restriction (7.3).
- If you typed `QZ 350 <callsign>` in the MCA or CRC (without `/U`), the menu opens with 350 already selected, ready
  to UPLINK.

### 7.2 CODE menu

Type a 4-digit code (0 to 7). It's pre-filled with the flight plan's assigned code when that differs. **UPLINK** sends
`SQUAWK nnnn`.

### 7.3 Crossing restriction (X RES)

Pick a **fix**, then an **altitude**, **speed** and/or **time** (AT, AT OR BEFORE, AT OR AFTER), and optionally
**AND MAINTAIN**. Examples: `CROSS LUNNI AT AND MAINTAIN FL240`, `CROSS LUNNI AT 280KT`,
`CROSS LUNNI AT OR BEFORE 1530`.

### 7.4 HDG menu

Choose **LT** (turn left), **RH** (turn right), **NP** (fly heading, default) or **PH** (fly present heading), and a
heading. **UPLINK** sends `TURN LEFT HEADING 270`, `FLY HEADING 270` or `FLY PRESENT HEADING`.

**L10 to L30 / R10 to R30:** a turn by that many degrees: `TURN LEFT 20 DEGREES`. The row shows `L20`. CRC has no command for it,
so nothing is typed there.

### 7.5 SPD menu

- Opens in **Mach** at FL280 and above, knots below (the KT/MACH button switches).
- **+ / − / NP:** or greater, or less, exact.
- **UPLINK** sends `MAINTAIN 280KT`, `MAINTAIN 280KT OR GREATER`, `MAINTAIN MACH .79`, …
- **RNS:** `RESUME NORMAL SPEED`.
- **±10, ±20, ±30:** by that many knots: `REDUCE SPEED 20 KNOTS`. The row shows `-20`. Nothing is typed into CRC: it has no command
  for it.
- **TRIAL PLAN:** checks the picked speed for conflicts first (10.9); nothing is sent. The trial shows the true airspeed.
- The row shows `280+` for "or greater" and `280-` for "or less".

### 7.6 ROUTE menu

Click a route in the ACL. The menu follows ERAM's Route Menu (TI 6110.101 3.2.1.2).

- **Top:** callsign and type/equipment, then three mode buttons. The selected one is shaded, and the EDST remembers it.
  - **Trial Plan:** the change becomes a trial plan on the Plans Display (10.9). Nothing is sent.
  - **Amend:** amends the flight plan with no CPDLC. vUSALink App types it into CRC: `QU fix` for a direct,
    `AM <cs> RTE <route>` for a route. The result is posted on the Plans Display (`.AM`).
  - **Amend + Uplink:** the same amendment, plus the CPDLC clearance (`PROCEED DIRECT TO …` or
    `CLEARED TO KDST VIA …`). The amendment is only made once the uplink goes out. This mode shows the CPDLC options:
    DIRECT / WHEN ABLE / AT FIX / AT ALT (a conditional AT FIX or AT ALT direct is uplinked but not amended: CRC has
    no command for it), PD and the reasons (TFC, IMM, RES, EXP, WX), **WX DEV** (sends at once) and **CLEARANCE** (7.7).
    Opening the menu from a pilot's direct or route request starts in this mode.
- **Keyboard input:** the current route (from present position once airborne). Typing goes in front of it: type the
  new part ending at a fix of the current route (`KATL..BOBBY..WALET`) and the route carries on from there. Any other
  edit is taken as the whole new route. **Enter** (or clicking the selected mode again) sends it. You can start typing
  anywhere in the menu.
- **Include PAR / Append * / Append ⊕:** shown as in ERAM (the two Appends can't both be on) but they don't do anything yet.
- **Direct-to-Fix:** the ATC intended route (not editable). Airways the equipment can't fly (Q/Y without RNAV,
  T without GPS) are underlined in coral. Below it are the fixes ahead, 10 to a column, ending with the destination.
  Click one: a direct in the selected mode.
- **Apply ATC Preferred Route:** FAA preferred routes (the national Preferred Routes database) to the destination that
  start at the departure airport (aircraft on the ground) or at a fix still ahead. **ELIGIBLE** lists those that fit
  the flight's altitude, aircraft class (jet, turboprop, piston), equipment (RNAV) and hours. They are marked `→`.
  **ALL** adds the others; hover one to see why it isn't eligible. Click a route: it replaces the route from its first
  fix, in the selected mode.
- **Bottom:** **Flight Data** (posts the flight plan on the Plans Display), **Previous Route** (shows the route
  before the last change, with **Apply Previous Route**; greyed when the route hasn't changed), **TFM Reroute Menu** (below;
  greyed when there is none), **Exit**.

**TFM reroutes.** When VATFLOW has an active reroute advisory with a route for the flight's airports, a cyan **`T`** shows in front
of its route on the Aircraft List and Departure List. The menu names the advisory, until when it runs, and the new route
with the changed part in cyan. **Trial Plan** probes it, **Amend** puts it in the flight plan, **Edit...** opens it for changes, and
**Reject** removes the `T` for that flight. Nothing is sent to the pilot: use the ROUTE menu to uplink it. The `T` is a best match on the
advisory's text: read the advisory when it matters.

### 7.7 Departure clearance (CLEARANCE panel)

For aircraft on the ground (it warns if the aircraft is moving faster than 50 kt).

- Fields: **DEST**, **CDR** (pick a coded departure route; "ON FILE" marks the one matching the filed route),
  **ROUTE**, **CLIMB** (default `CLB VIA SID`), **EXPECT** (`EXP 350 10 MIN AFT DP`), **DEP FRQ**, **SQUAWK**.
- Options: **THEN AS FILED**, **+LOAD NEW RTE+** (on by default).
- **PILOT SEES** previews the message. The limit is **220 characters**; if it's too long, turn off +LOAD NEW RTE+ or
  shorten the route.
- **UPLINK CLEARANCE** sends it as one message, for example:
  `CLEARED TO THE KMCO ARPT … CLB VIA SID · EXP 350 10 MIN AFT DP · DPFRQ 125.25 · SQUAWK 4521 · +LOAD NEW RTE TO KMCO+`.

### 7.8 CPDLC ADV

For the selected aircraft: **CONFIRM ALT**, **CONFIRM SPD**, **CONFIRM ROUTE**, **REPORT BACK ON ROUTE**,
**ALTIMETER** (the destination altimeter), and **free text** (up to 220 characters). These start the 2-minute reply
timer like a clearance.

### 7.9 Hold (Hold... button)

- **LOCATION:** present position or a fix on the route. **DIRECTION:** 8-point picker. **TURNS:** left or right
  (default right). **LEG:** 1 minute, 5 to 25 nm, or type another length and pick **NM** or **MIN** (`1.5 MIN`). **EFC:** defaults to the
  time at the fix + 30 minutes (present position: now + 30 minutes), blank if the time at the fix isn't known.
  The direction and inbound course default to the side the aircraft arrives from. If that isn't known they stay
  blank, and **HOLD** needs you to set one.
- **HOLD** sends `HOLD AT LUNNI MAINTAIN FL240 INBOUND TRACK 090 RIGHT TURNS LEG TIME 1 MIN EXPECT FURTHER CLEARANCE AT 1530`.
  **AS PUBLISHED**, **CANCEL HOLD** and **UPLINK EFC ONLY** are also there.
- **RECORD ONLY** keeps the hold (or its cancellation) in the EDST and sends nothing, for a hold given by voice. It also
  works for aircraft that aren't on CPDLC.
- The EDST keeps the hold and shows it in the **H** column (5.3). The menu opens with the hold the aircraft already has.
  It's probed for conflicts until it reaches the holding fix.
- The hold ends when you cancel it, when a direct-to or a new route leaves out the fix, or on UNABLE (the previous hold,
  if any, comes back).
- CRC has no hold command, so holds aren't typed into CRC.

### 7.10 Uplink queue

SCRATCHPAD adds elements (up to **5** per aircraft) to the queue at the bottom. **UPLINK** sends them as one message;
**clear** empties it. The queue isn't kept if you reload the page.

### 7.11 HANDOFF menu (click the callsign)

- **CONTACT** a facility: the list shows online centers (yours first, then neighbours) and approach/departure, with
  frequency and distance. Sends `CONTACT JACKSONVILLE CENTER 133.300`. Tick **RADAR SERVICES TERMINATED** to add it.
- **MONITOR** (centers): `MONITOR JACKSONVILLE CENTER 133.300`.
- **UNICOM 122.800:** `MONITOR UNICOM 122.800`, then END SERVICE automatically after the WILCO.
- **END SERVICE:** ends CPDLC with this aircraft (it can log on again).
- After a CONTACT to **approach/departure**, END SERVICE is also sent automatically after the WILCO.

---

## 8. The MCA: typing ERAM commands

The **MCA** box sits at the bottom left (drag it anywhere; it remembers where). **Just start typing**: with no other box
selected and no menu open, letters and numbers go to the MCA. Press **Enter** to send.
**Esc** clears, **Ctrl+R** recalls the last command. If you leave out the callsign, the **selected row** is used.
Instead of the callsign you can type the CRC **CID** or the aircraft's discrete beacon code (`QZ 350 413 /U`). One that
isn't found, or fits more than one aircraft, is rejected.

### 8.1 Commands

| Command | Sends |
|---|---|
| `QZ 350 AAL123 /U` | Altitude: `CLIMB TO AND MAINTAIN FL350` (or descend / maintain). `350`, `FL350` and `35000` all work. Block altitudes (`240B260`) aren't accepted: use the ALT menu. |
| `QZ 350 AAL123` (no /U) | **Nothing.** Records the altitude in the EDST only, and the ALT menu opens with it selected. |
| `QQ 350 AAL123 /U` | Temporary altitude (same CPDLC message as QZ). |
| `QU LUNNI AAL123 /U` | `PROCEED DIRECT TO LUNNI` |
| `QS 090 AAL123 /U` | `FLY HEADING 090`. Also `LT 090`, `RT 090`, `PH` (present heading). |
| `QS /280 AAL123 /U` | `MAINTAIN 280KT` (80 to 400). |
| `QS /M.80 AAL123 /U` | `MAINTAIN M.80`. `/M80` works too. |
| `UC LUNNI A240 AAL123` | Crossing restriction `CROSS LUNNI AT AND MAINTAIN FL240`. `S250` = speed, `M.78` = Mach. Several aircraft: `AAL123/DAL45`. No /U needed. |
| `11 AAL123` | ERAM handoff to sector 11: puts **▶\|(11)** on the row; click it to send CONTACT with that sector's frequency. |

**Display commands** change only your screen. Typed in the EDST only: they aren't passed on from CRC. `<FLID>` is a
callsign, CID or beacon code.

| Command | Does |
|---|---|
| `UU <FLID>` | Finds the aircraft on the Aircraft List or Departure List, scrolls to it and selects it. Live but not listed: adds it, kept. |
| `UU A <FLID>` | Opens the GPD and shows that aircraft's route and alerts; again: removes them. |
| `UU` | Back to the Aircraft List: closes the Departure List, Plans Display and GPD. |
| `UU D` · `UU G` · `UU W` | Opens the Departure List, GPD or winds, or brings it forward. |
| `UU O` · `UU OT` · `UU OC` · `UU OA` · `UU OD` · `UU OS` | Sorts by boundary time, conflict time, conflict status, callsign, destination or sector. An S after the O (`UU OSC`) also puts your aircraft first. |
| `UU X` | Closes all menus. **Esc** does too. |
| `UU C` | Clean Up. |
| `UU P` | Posting Mode: Manual or Automatic (5.2). |
| `UU R` | Puts the windows and the MCA back in their default places. |
| `QF <FLID>` | Shows the flight plan in the MCA. |

**CRC commands** typed in the EDST MCA. vUSALink App types them into CRC (also with ECHO off); without it they don't
reach CRC. No CPDLC is sent.

| Command | Does |
|---|---|
| `AM <FLID> ALT 350` | Amends the assigned altitude. |
| `AM <FLID> RTE SSOXS.BUZRD.SEY` | Amends the route, as in CRC: a first or last element that is already on the route joins there; otherwise it replaces that end. Ending with another airport changes the destination (you're asked first). |
| `AM <FLID> TYP B738/L` · `BCN 1301` · `SPD 450` · `RMK ++NEW PILOT++` | Amends one field. `RMK` alone clears the remarks. CRC's field numbers (3, 4, 5, 8, 10, 11) work too. |
| `QP 11 <FLID>` | Point out to sector 11 (vNAS ERAM sectors only). The row's PA column shows `P11`. |
| `QP A <FLID>` · `QP <FLID>` | Acknowledges a point out; changes the data block back to limited afterwards. |
| `WR KATL CLT` · `AR KATL CLT` | Opens WX REPORT or ALTIM SET and adds the stations. A station already listed is taken off. |
| `WR R KATL` · `AR R KATL` | Shows that METAR or altimeter in the MCA only. |

**Add a reason** anywhere after the command: `/PD`, `/IMM`, `/EXP`, `/TFC`, `/RES`, `/WX`. Example:
`QZ 350 AAL123 /U /EXP /TFC` → `CLIMB TO AND MAINTAIN FL350, EXPEDITE, DUE TO TRAFFIC`.

### 8.2 Responses

`ACCEPT` (green) means it was sent. `REJECT` (red) with a reason means nothing was sent:

| Reason | Meaning |
|---|---|
| `NO FLID` | No callsign typed and no row selected. |
| `FLID NOT FOUND` | The CID or beacon code typed isn't known, or fits more than one aircraft. Type the callsign. |
| `REQUIRE /U` | QQ, QU and QS need `/U`. |
| `ILL ALT` / `ILL HDG` / `ILL SPD` / `NO FIX` / `ILL FIX` / `FORMAT` | The value or format isn't valid. |
| `ILL FIELD` / `NO VALUE` / `ILL TYPE` / `ILL CODE` / `ILL ROUTE` | The field or value of an `AM` isn't valid. |
| `NOT SENT` | A point out needs vUSALink App. |
| `ILL CMD` | Not a command the EDST knows. |
| `NOT AVAILABLE` | An ERAM command the EDST doesn't have (`UU H`, `QP J`, `QP T`). |
| `NOT AUTH` | You're not signed in and verified (4.2). |
| `NO TRACK` | That callsign isn't on the list or on VATSIM. |
| `NO CPDLC` | The aircraft isn't logged on to KUSA. |
| `SEND FAIL` / other | The hub refused it; the reason is shown. |

---

## 9. Working CPDLC traffic

### 9.1 Replies and timers

- After an uplink, the column (Alt., Code, Hdg/Spd or Route) is **underlined green** and **▲** (or **▶** for a
  handoff) shows next to the callsign.
- **WILCO / ROGER:** the underline clears and a rising chime plays.
- **UNABLE / NEGATIVE:** the underline clears and the assigned value is removed.
- **STANDBY:** logged; the timer keeps running.
- **No reply in 2 minutes:** the underline and triangle turn **red** and an alarm sounds. Click the red underline to
  acknowledge.
- Each WILCO is matched to the uplink it answers.

### 9.2 Logons

- Logons are **accepted automatically**. A chime plays when a newly logged-on aircraft appears on your list.
- **Force logoff:** click the solid VCI and confirm. The pilot gets END SERVICE and LOGOFF, and can't log back on until
  they ask and a controller accepts.
- **Accept a re-logon:** the VCI flashes and a three-tone alert plays. Click the VCI.
- **END SERVICE** (HANDOFF menu): a soft end. The pilot can log on again straight away.

### 9.3 Pilot requests

- A request makes **▼** flash on the row, lights **MSG WAIT** and plays a chime that **repeats every minute** until you
  open it.
- Click ▼ or MSG WAIT to open **MESSAGES**: the request (REQUEST DIRECT, CLIMB, DESCENT, BLOCK, WEATHER DEVIATION,
  VOICE CONTACT, …) and the history.
  - **UNABLE** or **STANDBY**: quick replies.
  - **OPEN MENU**: opens the ROUTE menu for direct/route/deviation requests, or the ALT menu.
  - **Free text** reply.
- Unanswered requests get `UNABLE. REVERT TO VOICE.` from the hub after 3 to 5 minutes.
- Messages from aircraft not on your frequency are logged without an alert.

### 9.4 Handoffs

1. Send **CONTACT** or **MONITOR** from the HANDOFF menu, or click **▶\|(sector)** after an ERAM handoff.
2. **▶** shows until the pilot WILCOs: "handoff acknowledged, awaiting frequency change".
3. The aircraft drops off your frequency-based list once it changes frequency. Its CPDLC connection stays with KUSA, so
   the next controller simply sees it on their frequency.
4. UNABLE to a handoff cancels it.

There is no CPDLC "next data authority" transfer: within the US, the hub moves the connection by itself.

### 9.5 Working a position with someone else

If two controllers work the same ARTCC, each sees the other's uplinks (marked **co-ctrl** in the log), and a WILCO
clears the pending marks for both.

### 9.6 Sounds

| Sound | When |
|---|---|
| Two beeps | New logon, or pilot message (repeats every minute while unread). |
| Rising two-tone | WILCO received. |
| Five quick beeps | No reply after 2 minutes. |
| Three tones | An aircraft asks to log back on. |

Sounds start after your first click on the page. The LIST window is always silent.

---

## 10. Other windows

### 10.1 DEP: Departure List

Departures from airports in your ARTCC, refreshed every 30 seconds: every aircraft connected at its departure airport
until it's airborne, and proposed flights from 30 minutes ago to 2 hours ahead. A dim time is a filed time outside that
window. **P** = `A` connected on VATSIM, `N` proposed only. Sort by P-time, destination, departure or callsign;
ADD/FIND filters (callsign, airport, CID or code). Click **Alt.** or **Route** to amend it (sent like any Plans Display
amendment, 10.9); click elsewhere to select the row. The CID is CRC's (`---` until it's learned from a QF), and the code is the assigned one (blank if none).

- **√:** click the box to check off a departure you've handled; click again to clear it. It turns **yellow** when the pilot
  files another route, altitude or destination after that: click to check it again.
- **N** in the box: new since the last update. Clicking the box clears it; the next click checks the flight off.
- **K:** right-click the box to keep a departure on the list (gray) after it has left or is no longer proposed. Click the
  K to stop.
- **Posting Mode:** as on the Aircraft List (5.2), set separately.
- **Plan Options...** (select a departure first): Altitude, Speed, Route, Trial Departure, Keep, and **Plans** (its plan in the
  Plans Display). **F P Msg...** opens the Amendment Template for the selected departure, or a blank Flight Plan Template.
- **EDCT:** the departure time from a VATFLOW ground delay program. `GS` = the destination is under a ground stop that
  includes your center. `CNCL` = the flight had an EDCT that is gone. The column shows only while a flight has one.
- **Alt.:** yellow = wrong altitude for the direction in which it will leave your center; coral box = no RVSM at FL290-410.
  Right-click to accept.
- **Route:** the yellow `*` (remarks not looked at) and `[PREF ROUTE]` work as on the Aircraft List (section 6).
  So do `[XXX]` and the cyan `T` (reroute, 7.6).
- **Hot box** after the callsign: note line, Special Posting Area (middle-click) and highlight (right-click), as on the Aircraft List.

### 10.2 GPD: Graphic Plan Display

The ERAM Graphic Plan Display (FAA TI 6110.101, chapter 5): your traffic as data blocks on a black map, with routes,
trial plans and conflicts. It is not radar. Open it with **GPD**; it stays open while you work the Aircraft List (it is
a window, not a pop-up). Drag the title bar to move it and the bottom-right corner to resize it. Closing it (Exit or
X) forgets the range and center, so it opens on your saved map (**Tools > Save GPD Map**) or the whole ARTCC.

**Data block** (up to five lines, with a leader line to the diamond position symbol and a direction-of-flight vector):

| Line | Shows |
|---|---|
| 0 | Alert counts in red, yellow and orange. White once every problem of that type is acknowledged; brown `X` / `S` / `H` / `F` when the flight isn't probed (no position, probe stopped, hold, frozen). Blank when there are none. |
| 1 | Callsign (reverse video when selected). |
| 2 | Altitude: `350C` in conformance with the assigned altitude, `350↑219` / `240↓310` climbing or descending to it, `290T242` with an interim altitude, `350219` / `230370` climbing or descending to a block, `230B350` inside the block, the filed altitude when nothing is assigned. `110P327` = via the procedure to 110 (7.1). |
| 3 | Destination (US airports without the K) and ground speed. |
| 4 | The flight plan altitude while climbing to an interim, or the block (`290B370`) while climbing or descending into it. |

The whole block is red or yellow when the aircraft has an unacknowledged red or yellow alert. **Suppress** shows only
the position symbol and altitude for aircraft that have no route on display (**Restore** brings the blocks back).
With **NON-ADSB** (top toolbar) on, a coral **A** sits on the far side of the symbol from the leader for aircraft whose
VATSIM flight plan equipment has no ADS-B.

**Clicking the data block**

| Field | Left-click | Middle-click | Right-click |
|---|---|---|---|
| Callsign | Select the aircraft (selects its ACL row too) | **Show All** on/off | |
| Line 0 alert count | Select it (for **Show**) | **Show** it | Conflict Acknowledge menu |
| Altitude | Altitude Menu (trial plan or amend, like the Plans Display) | | |
| Destination | Route Menu (direct-to fix, edited route) | Posts the plan in the Plans Display | **Graphic Menu** |
| Ground speed | Speed Menu | | |
| Trial plan ID (second leader) | Select the trial (for Send AM / Send INT) | | Remove it from the GPD |

Trial plans made here open in the Plans Display too (10.9), and Plans Display trial plans are drawn here.

**Menu bar, first row**

| Button | What it does |
|---|---|
| **Plan Options...** | The selected aircraft's (or trial plan's) Plan Options: Altitude, Speed, Route, Previous Route, Stop/Resume Probe, Trial Departure, Resubmit, **Plans** (its plan in the Plans Display) and **Delete** (removes it from the GPD; not while it has red or yellow alerts). |
| **Hold...** | Hold Data Menu for the selected aircraft. |
| **Show** | Shows the selected alert: the two routes with the conflict segment. Again: removes it. |
| **Show All** | Shows the selected aircraft's route with all its alerts. Again: removes it. |
| **Graphic...** | Graphic Menu (below). |
| **Clean Up** | Removes route lines, trial plan routes and alert displays from the GPD. |
| **Send AM / Send INT** | Sends the selected trial plan as an amendment or an interim altitude, as in the Plans Display. |
| **Template...** | Amendment Template for the selected aircraft, or the Flight Plan Template. |
| **Exit** | Closes the GPD. |

**Menu bar, second row**

| Button | What it does |
|---|---|
| **Recenter** | Then click the map where the new center goes (Esc cancels). You can also drag the map. |
| **Range nnn** | The width of the map in nm. Click for 10 to 1000 or type a value; the mouse wheel over the button or the map changes it too. |
| **Suppress / Restore** | Limited or full data blocks (above). |
| **Map Options...** | **Map Features** (below) and the **AC Display Menu**: Aircraft List filter (on: only ACL aircraft; off: all traffic in the ARTCC), automatic data block offsetting, altitude filter limits, route preview time (0, 2, 5, 10 or 20 minutes of route ahead of every aircraft). |
| **Tools...** | **Airspace Status** (the SAAs in your ARTCC with floor and ceiling; alerting ones first in orange, then active ones marked `ACT`. SAAs are closed until you click one to activate it, and click again to close it. Right-click one to center the map on it), **Save GPD Map**, and Saved Map once saved. **Airport Stream Filter Status** (10.7) and **Options** (5.2). **Restrictions** (10.11). |
| **Saved Map** | Back to the saved range and center. |
| **Future Time** | 0 to 20 minutes ahead: drag the slider, click the bar to step a minute, middle-click to jump. Aircraft move along their routes at their ground speed; the title says `Future Time +n` and the window gets a wide white border. Alerts don't change. |

Under the buttons, the **range scale** shows five marks (for example 0 to 25 nm).

**Map Features:** sector boundaries (off, high, low), adjacent centers, approach control boundaries (dashed grey, the
outer line of each US approach control), Special Activity Airspace (orange while alerting) and labels, airports (box), NAVAIDs
(circle), waypoints (+), their labels, airways, and the range scale. Your own center is always drawn in bold white, and so is the sector you work (**My sector**).
To keep the map readable, waypoints show at range 200 and below, airports and airways at 400 and below, NAVAIDs at 500
and below. Settings are kept in your browser. Approach control boundaries are adapted from the
[SimAware TRACON Project](https://github.com/vatsimnetwork/simaware-tracon-project) (VATSIM), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); they are VATSIM's, not the FAA's charts.

**Routes** are drawn only when asked for: Show, Show All, the selected aircraft, route preview and trial plans
(dashed, with a second leader labelled `DAL123.T1`). Arrows along a route show the direction of flight; the conflict
part is drawn thick in red, yellow or orange.

**Graphic Menu** (5.2.2): a route trial plan drawn on the map. Select an airborne aircraft and click **Graphic...**
(or right-click its destination). Click points on the map (a dashed line follows them; **Undo point** takes the last
one back), then click the fix where the flight rejoins its route. The trial plan's route is the points as ERAM
latitude/longitude fixes (`3506/08204`), the rejoin fix and the rest of the route; it is probed, shown here and in the
Plans Display, and **Send AM** sends it as `AM DAL123 RTE 3506/08204..3511/08150..LVL..AML`. Include PAR, Append * and
Append ⊕ are grey (no adapted routes on VATSIM).

### 10.3 SIG: SIGMETs

SIGMETs within 125 nm of your ARTCC, and the **Center Weather Advisories** (CWA) of the center weather units there, refreshed
every 90 seconds. New ones are tagged NEW: click each to acknowledge.
A CWA that is updated replaces the one before it.
▶ shows the full text. If no weather source answers, it says **SIGMET FEEDS DOWN** and keeps the last list: that doesn't
mean there are no SIGMETs.

Right-click a SIGMET to **suppress** it: it leaves the list and the count. `1 SUPPRESSED · VIEW` at the top shows how many are
hidden; click it to see them, and right-click one to restore it. A SIGMET that is issued again comes back as a new one.

### 10.4 NOT: NOTAMs

Your center's notices, refreshed every 90 seconds, from sources anyone can read:

- **TFRs** from the FAA, with the exact times (`UNTIL DEC 22 2200Z`), altitudes and area. One with no end says
  **NO END DATE**. TFRs the FAA ties to no center are under **NATIONAL TFRS** at the bottom: click to list them.
- **Airports in your center:** closure NOTAMs, and delays, ground stops and deicing from the FAA's airport status page.
  Delays are the **real world's**, not VATSIM's, and are marked so.
- **VATSIM ATIS** (teal): the NOTAMS part of an online ATIS. In the center list only when it mentions something closed or out
  of service; for an airport you add, always.

**This is not every NOTAM.** Runway, taxiway and navaid NOTAMs need a provider the hub doesn't have. **FAA SEARCH** opens
the FAA's own NOTAM Search in a new tab and copies the airport (the one typed, else the selected aircraft's destination, else
the last one added), so you can paste it there.

Type an airport and press **GET** to add it (up to 10; they are remembered), or **DEST** for the selected aircraft's
destination. Opening the window adds that destination by itself, one at a time. Type a NOTAM number to find it. The `*` opens
the full text; **M** has the filter, sort and suppress settings.

**New ones** are underlined and counted on the NOT button until you acknowledge them: click the entry, open its `*`, or
press **ACK ALL**. Delays and ATIS notices never alert. **OLD** and the time of the last update mean the data stopped
arriving: the last list stays up.

`2 SUPPRESSED · VIEW` shows how many are hidden; click it to see them. Suppressed items stay hidden for 24 hours, also
after a reload.

### 10.5 WX REPORT, ALTIM SET, WIND

- **WX REPORT:** METARs for up to 10 airports, with flight category. The selected aircraft's destination is added
  automatically.
- **ALTIM SET** (MORE): altimeters for up to 10 airports.
- Both keep the airports you type and refresh every 5 minutes while open. **OLD** = the last update failed. New airports go on
  top. Typing one that is listed takes it off. One that can't be an airport stays in the box in red.
- **WIND** (MORE): a map of the winds over your center at one altitude; **−** and **+** change it. Each arrow points where the wind
  blows, with direction and speed. **TABLE** lists every altitude at the station nearest your traffic, **MAP** goes back. The bar shows
  the time the forecast is for; yellow **OLD** = not updated for 90 minutes. It refreshes every 30 minutes.

### 10.6 GI: General Information

Free-text notes (up to 500 characters) shared with your ARTCC and the neighbouring centers. Needs sign-in to read and a
verified position to send (SEND or Ctrl+Enter). If a message can't be sent, the window says why and keeps your text.

**TO:** leave it empty for all the neighbours, or name centers (`ZDC ZTL`): only they and you get the message, which then shows
`TO ZDC ZTL`. **FORWARD** on a message copies it to the box, so you can send it on.

Click a message for READ and DELETE (on your screen only); click it again to mark it read. Times are Zulu, with the date when
it isn't today. When you sign in, messages from the last 2 hours that you haven't read count as unread. The hub keeps
messages in memory only: after it restarts, older ones are gone.

### 10.7 Conflict probe

Runs after every list update. It looks **20 minutes** ahead along each aircraft's route and alerts only when two aircraft
will be **within 5 nm and less than 1,000 ft apart**. How it flies each aircraft:

- **Altitude:** from the present altitude to the assigned one, at the aircraft's own climb or descent rate once it has been seen
  for about half a minute (2,000 ft/min until then).
- **No altitude assigned in the EDST:** an aircraft that is descending keeps descending, one that is level stays level, and all of
  them start down for their destination at about 3 nm for each 1,000 ft. Enter the altitudes you assign: the probe then uses those.
- **Off its route** by more than 8 nm and not heading back to it (vectors): it's flown on its present track for 5 minutes. Its
  current plan then says **Off its route: probed on its present track**.
- **Approach control:** two aircraft below 11,000 ft within 35 nm of the same airport, arriving or departing there, don't alert.

Winds, turns and speed changes aren't predicted, so the further ahead a conflict is, the less certain. It also checks special activity airspace, but only the SAAs
you've activated in Tools > Airspace Status; they're closed otherwise. It's visual only (no sounds).

**Airport stream filter** (Tools > Airport Stream Filter Status): with an airport's arrivals or departures **ON**, two
aircraft arriving there (or departing there) don't alert unless they're within 5 nm of each other now. Remembered until
you turn it off; the title bar then shows `Stream Filter On`.

### 10.8 LIST window

A small, read-only window listing the aircraft **on your frequency and on CPDLC** (callsign and level). Made to sit
on top of CRC. It can't send anything and never makes sounds.

### 10.9 PLANS: Plans Display

The ERAM Plans Display (FAA TI 6110.101, chapter 6): flight plan readouts, **trial plans** probed for conflicts
before you commit to them, and **amendments**. Open it with **PLANS**; it also opens by itself when a plan is posted.
Drag the title bar to move it and the bottom-right corner to resize it. It closes when the last plan is removed.

**Posting a plan**

| Do this | Posts |
|---|---|
| Middle-click a **route** in the Aircraft List | The aircraft's **current plan** |
| Select an ACL row, then **Plan Options...** (ACL toolbar) | Its current plan, with Plan Options open |
| Middle-click a **route** in the Departure List | The **proposed plan** |
| Route menu → **PREVIOUS ROUTE**, or Plan Options → **Previous Route...** | The **previous route** (`.PR`) |
| Plan Options → **Altitude... / Speed... / Route...** in Trial Plan mode | A **trial plan** (`.T1`, `.T2` ...) |
| **Send AM**, **Send INT**, Amend mode, or the Amendment Template | An **amendment plan** (`.AM`) |

Entries are listed current plans first, then proposed, previous route, trial and amendment plans.
Plans of an aircraft that has been gone for 5 minutes go away by themselves.

**What an entry shows**

- **Plan ID:** red with an aircraft conflict, orange with an airspace problem only. CID and callsign, plus the owning sector in parentheses when another sector owns the track. The
  CID is CRC's (learned from QF), or `---` until it's known. The ID turns red or yellow when the
  plan has a red or yellow problem.
  Under it, the callsign as spoken (`CITRUS`) when the remarks give one (`CS/`).
- **Readout:** `TYPE BEACON SPEED FIX TIME ALT`, then the route. Airborne: FIX is the present position
  (`3455/8243`), TIME is `E` (now), ALT is the assigned altitude, and the route starts at the present position
  (`KATL./.3455/8243..LVL..AML..KIAD`, with the ETA when the route has coordinates). On the ground or proposed: FIX is
  the departure airport and TIME is the proposed time (`P1530`). Remarks follow in grey. The data comes from the
  VATSIM flight plan.
- **Trial and AM plans:** what changes, for example `AM 413 ALT 290 FIX 3834/8040 TIM E1305`, plus `RTE ...` for a
  route trial, the new part in **cyan**. A trial plan's box counts down from **5:00**; it is removed when it reaches zero, also from the GPD and with
  this window closed. A proposed plan becomes a current plan once the aircraft is airborne.
- **Problems:** under a current or trial plan, one line per conflict: the other aircraft (or airspace), minutes to
  the conflict and its Zulu time, for example `N22T  5 min 1535Z (25)`. Red, yellow or orange as in the ACL;
  **NEW** for the first minute. Current plans use the ACL's conflict probe; a trial plan is probed with its own
  altitude, speed or route against traffic within 350 nm, every 15 seconds, also while this window is closed.
- **Coral `A`** left of the CID: not ADS-B equipped (no B1/B2/U1/U2/V1/V2 in the ICAO equipment).
- Brown lines: **Stop Probe**, "Aircraft not probed" reasons, and **Off its route** (10.7).

**Mouse**

| On | Left-click | Middle-click | Right-click |
|---|---|---|---|
| Plan ID | Select (menu bar buttons light up) | **Show All** on the GPD (again: removes it); a trial plan's route goes back on the GPD. Proposed plan: trial departure now | Delete the entry |
| Problem | Select it (for **Show**) | **Show** it on the GPD | Acknowledge (turns white); again to undo |

**Menu bar** (grey = not available for the selection)

| Button | What it does |
|---|---|
| **Plan Options...** | Altitude, Speed, Route, Previous Route, Stop/Resume Probe, Trial Departure, Resubmit, Delete (below). |
| **Show** | Shows the selected problem on the GPD: only the two aircraft in it. Again: removes it. |
| **Show All** | Shows the selected flight (its row selected) on the GPD. A trial plan also shows where it conflicts, and the other aircraft's routes. |
| **Send AM** | Sends the selected trial plan as an amendment: the trial is replaced by an `.AM` entry. Grey for a Mach speed alone: CRC has no command for it. |
| **Send INT** | Like Send AM, with the altitude sent as an **interim** (`QQ`). The trial's route and speed go along. |
| **Tools...** | The restrictions ahead of the selected plan's flight (10.11). |
| **Template...** | Nothing selected: Flight Plan Template. A plan selected: Amendment Template (below). |
| **ICAO** | Adds the ICAO flight plan data (FPL fields 7 to 18) under the selected current or proposed plan. |
| **Clean Up** | Removes all trial, current, proposed, previous route and accepted amendment plans. |

A trial plan's route is probed from the navigation data. The entry says so when it can't be: **Aircraft not probed**
(no data for the route), **Route not fully probed** (a fix isn't known), **Trial departure not probed**.

**Plan Options menu**

- **Altitude...** List 600 to 010 or type a value and press Enter. **Trial Plan** (default) makes a trial plan;
  **Amend** amends straight away. **INT** makes it an interim altitude.
- **Speed...** Knots (TAS), `+20` / `-20` from the current value, or Mach `.78` / `+.02`. Trial Plan or Amend.
- **Route...** Edit the route and press Enter (Shift+Enter for a new line), click a **direct-to fix**, or click an eligible FAA
  preferred route (**APR**).
  Trial Plan or Amend. A route that ends at a different airport asks first (**AM Change Destination Menu**).
- **Previous Route...** Shows the route before the last change and posts it as a `.PR` entry; **Apply Previous
  Route** amends back to it. Greyed until the route has changed while the EDST was open: a pilot refile, a route
  amendment from here or the ACL Route Menu (Amend or Amend + Uplink), or a CRC amendment that reached VATSIM.
- **Trial Plan:** a trial of the plan as it is now, to see its conflicts with the countdown box. Grey on the ground.
- **Stop Probe... / Resume Probe:** stop conflict alerts at the present position or at a fix ahead (the stop starts
  when the aircraft passes the fix). It shows brown in the ACL and here, like the ACL's ack menu.
- **Trial Restrictions...** Always grey: the probe flies cleared altitudes, not restrictions.
- **Trial Departure...** Proposed plans: a trial plan at a new departure time. **+ / -** move a minute; **P Time**
  uses the filed time (grey once it has passed); type HHMM (more than 30 minutes ago means tomorrow); **Create TP**.
- **Resubmit:** re-probes a trial plan under a new number. **Delete:** removes the entry.

A trial plan made from another trial plan keeps that trial's other changes, so you can trial an altitude and then
add a route to it.

**Templates**

- **Amendment Template:** AID, TYP, BCN, SPD, ALT, RTE and RMK, filled in from the flight plan. Change fields and
  press Send (or Enter). Only the fields you changed are sent, and the template stays open for the next change. Type,
  beacon, speed and remarks you sent show in the readout right away.
- **Flight Plan Template:** fill in AID and RTE (and TYP, BCN, SPD, ALT, RMK); Send adds an EDST flight strip to the Aircraft List.
  CRC has no command that creates an IFR flight plan, so nothing is typed into CRC.

**What an amendment does**

The EDST takes the change itself (assigned altitude, previous route), and in **vUSALink App** the app types it into
CRC, one command per field (CRC's `AM` takes one field at a time):

| Change | Typed into CRC |
|---|---|
| Altitude | `QZ 290 AAL123` (INT / Send INT: `QQ 290 AAL123`; Delete Interim Alt.: `QQ AAL123`) |
| Direct-to fix | `QU LVL AAL123` |
| Route | `AM AAL123 RTE KATL.PENCL3.PENCL..SOT` |
| Speed (knots) | `AM AAL123 SPD 450` (filed speed; Mach isn't typed) |
| Type | `AM AAL123 TYP B738/L` |
| Beacon | `AM AAL123 BCN 1301` |
| Remarks | `AM AAL123 RMK ++NEW PILOT++` (blank clears them) |

The `.AM` entry lists each line and shows **SENT TO CRC** once the app has typed them all; it goes away by itself 30
seconds later. That means typed, not accepted: check CRC for its ACCEPT or REJECT. **NOT SENT TO CRC** (or a "not
typed" line) gives the reason: the EDST shows the change but CRC doesn't have it, so type it in CRC. It stays until you delete it: outside vUSALink App nothing is typed into CRC (an altitude is still
set in the EDST), and the app types only letters, digits, spaces and `. / + -`, so remarks with other characters
aren't typed. A track another sector owns asks first (**Eligibility Menu: Override and Send / Don't Send and Exit**).
Amendments don't send CPDLC; use the ACL menus or the MCA to uplink.

**Amended routes stay in the EDST.** A direct or reroute (from here, the GPD, the ACL route menu, or `QU … /U`)
changes CRC's flight plan, but the VATSIM data the EDST draws from usually doesn't change (a `QU` never does). So the
EDST keeps the new route itself, like an assigned altitude: the ACL route, the GPD route line and the plans here all
show it. When the VATSIM flight plan changes (a pilot refile, or vNAS passing the amendment on), VATSIM's route takes
over again. A kept route is dropped after 6 hours.

Not in this Plans Display: restrictions in the probe, AAR/PAR in routes, the Equipment
and More templates, non-basis plans.

### 10.10 OUTAGE and STATUS

Both buttons open the same window.

- **Top:** services that are **DOWN** (two failures in a row) or back **UP**, newest first, with the time. Click an
  underlined line to acknowledge it: DOWN lines stay until the service is back, UP lines go away.
- **LAST GOOD UPDATE:** every service and when it last answered.

The OUTAGE button turns **red** for a new outage of TRAFFIC, CPDLC or the CONFLICT PROBE, **yellow** for another
unacknowledged change, and gray once you've acknowledged everything that is down. Also watched: FLIGHT PLANS (the
VATSIM data feed), SIGMETS, NOTAMS, WX REPORTS, WINDS, VATFLOW TMU (EDCTs and ground stops) and the vUSALink App or Lite
LINK. Sign-in problems aren't outages: see the status row. Nothing is watched in TEST MODE.

### 10.11 Restrictions

**Tools... > Restrictions...** on the Aircraft List or GPD, or **Tools...** on the Plans Display. Shows the LOA and SOP
crossing restrictions VATFLOW has on file. It has ZJX and ZDC (sector SOPs and LOAs), and for their neighbors only the
agreements with those two. **Every center** also gets the restrictions its staff entered in the vNAS Airspace Manager, read once an
hour. A center with nothing there says it has none.

- **FLIGHT:** what is still ahead of the selected aircraft, in the order it meets them, from its route, type, altitude and
  position. `?` = the filed route only partly matches, or the rule has a condition the EDST can't check: read the notes. Restrictions without a number to fill in are last.
- **ALL:** the whole list. **SECTOR** shows one sector; **FIND** takes an airport, fix or facility.
- **Yellow** = you have to meet it. **White** = the other facility does, before the aircraft gets to you.
- In FLIGHT, click a line: **X RES** (7.3) opens with the fix, altitude and speed picked where the text gives a single value.
  A boundary or a fix that isn't on the route is left for you to pick. Nothing is sent until you press UPLINK.
- Some rules apply only while a facility is offline; those are left out while it is staffed.

Check the LOA itself when it matters: the tables are only as current as VATFLOW's copy.

### 10.12 UA: Update Area (NTML)

In ERAM this window shows messages the system sends you without being asked. Here it shows the **NTML** entries (MIT,
call for release, reroutes) that vATCSCC posts in its Discord, read by the VATFLOW hub's bot, when they name your facility: your
center, or the approach control you're working.

- **PROVIDING:** you have to do it. The button flashes `UA (n)` and chimes once. Click an entry to acknowledge it, or **ACK ALL**.
  Entries already in force when you sign in count too, until you have acknowledged them once in this browser.
- **REQUESTING:** what your facility asked for. Listed only; it never flashes.
- A changed entry (25 MIT to 15 MIT, or new times) flashes again and shows what it `WAS`.
- **YOUR SECTOR:** the entry's fix is inside your sector's outline. The NTML names centers, not sectors, so every sector of the providing
  center gets the alert. Outlines have no altitudes: a fix can be in the sector above or below yours.
- **n ON YOUR LIST:** how many aircraft on your Aircraft List it covers, going by destination and route.

A new entry can take about a minute and a half to show. Ended or deleted entries leave the list without an alert. Lines in a format the bot
doesn't know aren't shown, so check the NTML itself when in doubt. MSG WAIT is for pilot messages only.

---

## 11. Working from CRC: vUSALink App and vUSALink-Lite

Both are free Windows programs from this repository's **[Releases](../../releases)**. Use **one** of them:

| | vUSALink App | vUSALink-Lite |
|---|---|---|
| EDST shown in | Its own window | A CRC browser tab (or any browser) |
| CRC → EDST (commands, CIDs) | Yes | Yes |
| EDST → CRC (CRC ECHO, AMEND) | Yes | Not yet |
| Updates | One click (UPDATE button) | One click (tray menu) |

Full details: [README](README.md).

### 11.1 CRC → EDST: mirroring

With **CRC MIRROR** on, commands you type in CRC with `/U` go to the EDST as CPDLC uplinks, and CRC still gets the
normal command (without the `/U`):

| Typed in CRC | Result |
|---|---|
| `QZ 350 AAL123` | CRC amends the altitude; the EDST records it and the ALT menu opens with 350 selected. Nothing sent. |
| `QZ 350 AAL123 /U` | CRC amends; the EDST uplinks `CLIMB TO AND MAINTAIN FL350`. |
| `QQ` / `QU` / `QS … /U` | CRC gets the command; the EDST uplinks it. |
| `UC LUNNI A240 AAL123` | The EDST uplinks the crossing; the line is cleared from CRC (CRC has no UC). |
| `11 AAL123` | CRC hands off; the EDST row gets **▶\|(11)** to send CONTACT by CPDLC. |

You can use the **CID** instead of the callsign (`QZ 350 413 /U`), once the app has learned it (below).

**CIDs:** when you QF an aircraft, or middle-click its data block, the app reads CRC's readout and learns the CID.
The EDST then shows the CID to the left of the callsign, and `(sector)` when another sector owns the track.

### 11.2 EDST → CRC: CRC ECHO and AMEND (vUSALink App)

- **CRC ECHO** (top bar toggle): every clearance you uplink from the EDST is also typed into CRC, so CRC's flight data
  matches:

  | EDST | Typed into CRC |
  |---|---|
  | Altitude | `QZ 350 AAL123` (TEMP → `QQ`; block altitudes aren't typed) |
  | CODE | `QB 4521 AAL123` |
  | Heading | `QS 270 AAL123` |
  | Speed (knots) | `QS /280 AAL123` |
  | Direct / when able | `QU LUNNI AAL123` |
  | New route | `AM AAL123 RTE KJFK.LINND3..CHUBY…` |

- **AMEND** (any menu): the same CRC command **without** a CPDLC uplink, for aircraft not on CPDLC. Works with ECHO off.
- **Plans Display amendments** (Send AM, Send INT, Amend mode, Amendment Template) are typed the same way, also with
  ECHO off; they add `AM ... SPD / TYP / BCN / RMK` (table in 10.9).
- The app briefly brings CRC's ERAM window to the front to type (about 0.2 s), then gives focus back. It types into
  the ERAM window you used last. It won't type over a command you're half-way through in CRC.
- Not echoed (CRC has no typed form): Mach, present heading, +/− speeds, crossing restrictions, holds, clearances.

### 11.3 vUSALink-Lite and the CRC tab

1. Run **vUSALinkLite.exe** (it lives in the tray; you can set it to start with Windows).
2. In CRC, add a browser tab with the EDST CRC link (the **⧉** button copies it).
3. The **LINK** chip in the EDST turns teal: CRC commands now reach that tab.

---

## 12. Practice: TEST MODE and VIEW ARTCC

### 12.1 TEST MODE (offline practice)

Click **TEST MODE** when you aren't controlling: signed out, or signed in without a verified position on the network.
It's off while you control a position. You get ten synthetic aircraft:

- **On the ground at KATL:** DAL1234, AAL892, SWA455, JBU701, for the clearance panel and CDRs.
- **Airborne, and moving:** every 4 seconds they fly along their heading, and climb or descend to the altitude you
  assign at 2,000 ft/min, so the data blocks, GPD and conflict probe change as you work.
  - **DAL2201 and AAL1850** fly head-on at FL350 and become a red conflict after about 2 minutes. Assign one of them
    another altitude to clear it.
  - **AAL1850** has STS/MEDEVAC remarks (the yellow `*`).
  - **N812CP** is an `/A` on a Q route: flight ineligible for route (coral suffix, cyan box).
  - **AAL892**, **SWA455** and **JBU701** on the ground show `[PREF ROUTE]`.
  - **FDX1290** shows as owned by sector 20; **SKW4402** isn't on CPDLC (voice only).
- **CIDs** next to the callsigns, as if vUSALink App had learned them from QF readouts.
- **UA:** an NTML entry to provide, which changes after 40 seconds (10.12).
- **Pilot requests:** after 25 seconds, and then every 90 seconds, one aircraft sends a CPDLC request (climb, direct,
  descent, weather deviation).

Every menu, the MCA, the Plans Display, the GPD and the clearance panel work. **Nothing is sent**: no CPDLC, nothing to
the hub, nothing typed into CRC. Simulated pilots reply WILCO after a few seconds, sometimes STANDBY first, and
occasionally UNABLE to a departure clearance. Click TEST MODE again to go back to live traffic. Signed in, it doesn't
stay on after a reload.

### 12.2 VIEW ARTCC (signed out)

Type an ARTCC in **VIEW ARTCC** (for example `KZJX`) and press Enter to watch its traffic, which aircraft are on KUSA,
and its CPDLC traffic in CPDLC ALL. Nothing can be sent.

---

## 13. Troubleshooting and messages

| You see | Do this |
|---|---|
| A yellow title bar with **OLD** | The traffic stopped updating. Close open menus (they pause it), then look at **OUTAGE** (10.10). |
| `CID … is not currently controlling a CPDLC position on VATSIM … try again in ~30s` | Connect to VATSIM on a CPDLC position (4.1). The hub checks every 30 seconds. |
| `vNAS VERIFY` badge / `verify position to send` | Verify your position (4.2 step 3): vNAS login on the same CID, or the `VUSA-…` code in your controller info. |
| `Add VUSA-XXXX to your VATSIM controller info …` | Put that code in your controller info / ATIS and wait about 30 seconds. |
| vNAS messages (`not found in vNAS`, `session is not active`, `observer sessions cannot send CPDLC`, `ARTCC/callsign does not match`) | Your vNAS login must be active, not an observer, on the same position as your VATSIM connection. |
| `CID … is already signed in from another session` | Close the EDST in your other browser or window, or wait a minute. |
| `NOT AUTH` / `sign in required` | Sign in (4.2). |
| `NO CPDLC` | The aircraft isn't logged on to KUSA. Ask the pilot to log on, or use voice (and AMEND). |
| `hub unreachable` / `proxy offline` | The hub can't be reached. Check your internet; it retries by itself. |
| The list is empty | Check the **Sort** filter. In the default FREQ filter the list stays empty until your voice frequency is known. |
| An aircraft you expect isn't on the list | Try **SHOW ALL A/C**, or check it's tuned to your frequency. |
| `relay failed` | Hoppie refused the message. Try again. |
| vUSALink App: `NOT SENT TO CRC (…)` | CRC wasn't typed into, for the reason shown. An uplink still went out; an amendment is only in the EDST. Type it in CRC yourself. |
| vUSALink App / Lite: CRC commands aren't mirrored | If CRC runs **as administrator**, start it normally (Windows hides its keys otherwise). |

---

## 14. Reference

### 14.1 Timings

| What | How often / how long |
|---|---|
| Traffic refresh | 15 s (LIST window 4 s) |
| CPDLC message check | every 2.5 to 4 s |
| Reply timeout (red, alarm) | 2 min |
| Unanswered pilot request → `REVERT TO VOICE` | 3 to 5 min |
| Unread message chime repeat | 1 min |
| ERAM handoff marker (▶\|) expires | 15 min |
| Position verification lasts | 30 days per device |
| Sign-in renews | every 6 h |
| DEP list, ground list | 30 s |
| SIGMETs, NOTAMs | 90 s |

### 14.2 Limits

- Altitudes, headings, speeds, holds, notes, K marks and Departure List marks are kept in your browser, and dropped 2 hours after the flight leaves the
  traffic. They aren't shared with other controllers.

| What | Limit |
|---|---|
| Uplink queue | 5 elements per aircraft |
| Departure clearance | 220 characters |
| Free text (ADV) | 220 characters |
| GI message | 500 characters |
| Coverage | US ARTCCs + 50 nm |
| Ground / airborne split | 50 kt |
| Border buffer (neighbour sees you dimmed) | 20 nm |

### 14.3 Saved in your browser

Manual strips, assigned altitudes, headings and speeds, holds, notes, highlights, deleted aircraft, Special Posting Area, kept aircraft, Departure List check marks, window places and sizes, settings (filter, volume, VIEW ARTCC, …), the MCA position, your 30-day verification
and your sign-in. **Not** saved across a reload: the CPDLC logs, the uplink queue, reply
timers, handoff markers and learned CRC CIDs (the app keeps its own copy of CIDs).

### 14.4 Links

- Web EDST: https://vatflow.io/vusalink/edst/
- CRC layout: https://vatflow.io/vusalink/edst/?crc=1
- CPDLC Map: https://vatflow.io/cpdlc-map.html
- vUSALink App and Lite: [Releases](../../releases) · [README](README.md)
- CRC ERAM commands: https://docs.virtualnas.net/crc/eram

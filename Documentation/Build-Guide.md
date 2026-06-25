# Step-by-Step Build Guide

This document reconstructs how the **MTP Infeed Tank Demo** project was built, commit by commit. Each step gives a compact description of *what was added or changed* and *why*, so the workflow can be repeated for a new MTP-compliant module.

> Read top-down: every step assumes the previous ones are in place. Commit hashes refer to entries in `git log` at the time of writing.

## Prerequisites

- TwinCAT 3 XAE (with PLC and Controller Toolbox)
- TwinCAT MTP Engineering
- TwinCAT HMI Engineering
- NuGet access (for HMI packages)
- Optional: a target runtime to activate the configuration on; the project also runs fully against the included Simulation PLC

## Tooling overview

| Layer        | Tool                          | Output produced                                    |
|--------------|-------------------------------|----------------------------------------------------|
| MTP project  | TwinCAT MTP Engineering       | `Tankmodule.plcproj`, `GVL_MTP`, `MTP.TcPOU`, alarms |
| PLC          | TwinCAT XAE                   | `Tankmodule` runtime + `Simulation` runtime         |
| HMI          | TwinCAT HMI Engineering       | `TwinCAT HMI Project` (faceplates, pages, themes)  |

---

## Step 1 – Fresh project restart (V1.1.0)

**Commit:** `3e534f9` *Fresh Project restart V1.1.0*

Start from a clean solution. The legacy `DemoProject_MTP.sln` and the old `TwinCAT HMI Project` are removed, and an empty `SampleMTP.sln` is created under `Source/Solution/SampleMTP/`. This is the baseline every subsequent step builds on.

**Why:** previous version carried HMI artefacts and project layout that were no longer compatible with the regeneration workflow; restarting guarantees a deterministic state.

---

## Step 2 – Add the MTP module skeleton

**Commit:** `e6b949b` *add MTP Module*

Create the MTP project and add a first Module/PEA (Process Equipment Assembly).

Files added:

- `SampleMTP/SampleMTP.mtpproj` – MTP project descriptor
- `SampleMTP/Tankmodule.mtpmod` – module manifest (identity, OPC-UA endpoint, language)
- Empty skeletons for `DataObjects`, `HMI`, `ProcessValues`, `Services`, `TextLists`

**Why:** the `.mtpmod` is the single source of truth from which the PLC scaffolding and the OPC-UA service interface are generated. It must exist before any MTP content can be imported.

---

## Step 3 – Import the MTP file

**Commit:** `87c944b` *Added and imported MTP File*

Import the binary MTP archive `Source/InfeedTank_V1.1.2.mtp` into the `Tankmodule` module. This populates `DataObjects.tcobj`, `HMI.tcpic`, and `Services.tcserv` with the equipment definitions (pumps, valves, heater, mixer, flow controller, level sensor).

**Why:** the `.mtp` file is a portable definition of the InfeedTank PEA, exported from MTP authoring tools. Importing it brings in the standardised equipment metadata without retyping it by hand.

---

## Step 4 – Generate the PLC project and activate

**Commit:** `f1241be` *Generate PLC project + Activate the project*

Generate the TwinCAT PLC project from the MTP module. This creates the full `Tankmodule.plcproj` with:

- `MAIN.TcPOU` – top-level entry point
- `MTP.TcPOU` – auto-generated orchestration (`DataObjects()` → `ProcessValuesIn()` → `Services()` → `ProcessValuesOut()` → `Alarms()` → `ResetStateSrcChannel()`)
- `FB_MTP_Filling`, `FB_MTP_HeatingAndMixing`, `FB_MTP_Outfeed` – service shells
- `FB_MTP_Procedure_*` – procedure-state stubs (`Starting` / `Execute` / `Completing` / `Paused`)
- `GVL_MTP.TcGVL` – global instance list (~1 000 lines)
- `E_MTP_P_Filling`, `E_MTP_P_HeatingAndMixing`, `E_MTP_P_Outfeed` – procedure enumerations
- `PlcTask.TcTTO` – cyclic task definition

Activate the configuration so the PLC runtime loads the generated project.

**Why:** every service FB and equipment object is now wired according to the `.mtp` definition. Manual implementation can start in the protected `{region Manual}` blocks without breaking regeneration.

---

## Step 5 – Generate the HMI

**Commit:** `957dac3` *Generate HMI*

Generate the `TwinCAT HMI Project` next to the PLC. This adds 130+ files (~82 k LOC) covering:

- Equipment faceplates (pump, valve, heater, mixer, flow controller, tank)
- Pages: `Events`, `Settings`, `LoginPage`, `Tankmodule/Infeed`
- `Base` and `Base-Dark` themes (icons, CSS, message states)
- Localizations (EN/DE), keyboard layouts, manifest, server config

**Why:** the MTP authoring step also produces an HMI scaffold so equipment faceplates match the equipment objects 1:1. Generating it now keeps the HMI in sync with the freshly generated PLC.

---

## Step 6 – Update HMI NuGet packages

**Commit:** `de8934a` *Update nuget packages for HMI*

Run NuGet package updates on the `TwinCAT HMI Project`.

**Why:** the generator pins minimum versions; updating brings the controls, server extensions, and themes to the latest patched releases before any HMI customization.

---

## Step 7 – Update motor faceplates with interlocks

**Commit:** `ba9d85a` *Update Motor Faceplates with interlocks and delete them from content*

Replace the inline motor faceplates on `Pages/Tankmodule/Infeed.content` with reusable faceplate components that expose interlock state, and clean the inline duplicates out of the page content. Server-side configuration (`TcHmiSqliteHistorize`, `TcHmiSrv`) and `engineering.html` are updated accordingly.

**Why:** faceplates with interlock indication are reused on every page that controls a motor; promoting them out of the page content makes the interlock signalling consistent and the page markup much shorter.

---

## Step 8 – Add IO simulation and IO mapping

**Commit:** `8320d72` *Added IO simulation and IO mapping for dataobjects*

Add a second PLC project, `Simulation.plcproj`, alongside `Tankmodule.plcproj`. The Simulation runtime models:

- `SimulatePump` – 3 s RPM ramp-up with sine-wave variation
- `SimulateValve` – 5 s open/close delay with `OpenFbk` / `CloseFbk`
- `SimulateLevel` – fill +0.001 %/cycle, drain –0.0025 %/cycle, clamped 0–100 %

Map `PumpIO` and `ValveIO` structures between Tankmodule and Simulation through TwinCAT IO mapping (`_Config/Simulation/*.xti`, `_Config/Tankmodule/*.xti`).

**Why:** without real hardware the InfeedTank cannot produce realistic feedback. The Simulation PLC provides hardware-in-the-loop behaviour so procedure and alarm logic can be validated end-to-end against the same I/O shape that physical equipment would use.

---

## Step 9 – Implement outfeed procedure logic

**Commit:** `c54e8b0` *add logic for outfeed*

Fill in `FB_MTP_Procedure_Outfeed.TcPOU` so the Outfeed procedure drains the tank with a level-based hysteresis:

- `TankLevel > StartLevel_Emptying` → open `OutfeedValve`, start `OutfeedPump` at 50 %
- `TankLevel < StopLevel_Outfeed` → close valve, stop pump

**Why:** Outfeed is the simplest of the three procedures (no actuation timing, no PID) and serves as the reference implementation for the procedure pattern (`Starting` / `Execute` / `Completing` / `Paused`).

---

## Step 10 – Implement heating-and-mixing procedure logic

**Commit:** `96a9feb` *add logic for heating*

Fill in `FB_MTP_Procedure_HeatingAndMixing.TcPOU`. In `Execute` the heater runs continuously while the mixer cycles between `Forward` (for `MixingTime`) and `Stop` (for `IdleTime`) using an internal `state` variable.

**Why:** intermittent mixing keeps the heated medium homogeneous without continuous mechanical load. The procedure must keep cycling as long as the service stays in `Execute`, which is why a state counter is used instead of a one-shot timer.

---

## Step 11 – Implement filling procedure logic

**Commit:** `a2d5d42` *add logic for filling procedure correctly*

Fill in `FB_MTP_Procedure_Filling.TcPOU` so it:

- opens `InfeedConnectionValve` in `Starting` and chains the HeatingAndMixing service to `Start`
- drives `InfeedPump.Forward` from the PID flow controller (`InfeedFlowCTRL.MV`) in `Execute`, completing when `TankLevel >= Fill_level_Filling`
- in `Completing` sequences the chained service through `Complete` → `Reset`, closes the valves, and stops the pump

Both `Tankmodule.plcproj` and `Simulation.plcproj` get the matching parameter updates (~258 lines each).

**Why:** Filling is the most coordinated of the three procedures because it owns the chained call to `Procedure_HeatingAndMixing`, the PID setpoint handover, and the sequenced shutdown. Implementing it last lets you rely on Heating and Outfeed being already correct.

---

## Step 12 – Test the project and logic

**Commit:** `771df00` *test project and logic*

Final cleanup pass on `FB_MTP_Procedure_Filling.TcPOU` (–20 / +12 lines): remove dead branches, tighten state transitions found while running the full Filling → HeatingAndMixing → Outfeed cycle in simulation.

**Why:** end-to-end testing in the Simulation runtime is the first opportunity to observe interaction between all three procedures; small corrections are expected once the chain is exercised.

---

## Step 13 – Update the HMI layout

**Commit:** `3dcd7d8` *updat hmi layout*

Rework the `Pages/Tankmodule/Infeed.content` page after the procedures were validated in simulation: reposition faceplates, adjust sizing and grouping, and align the equipment overview with the actual process flow exercised in Step 12.

**Why:** the initial generated layout (Step 5) and the interlock-aware faceplates (Step 7) were laid out before the procedures were running end-to-end. Once the Filling → HeatingAndMixing → Outfeed cycle is exercised against the Simulation PLC, the operator-facing arrangement can be tuned to match the real interaction order — placing the most-used controls together and giving status indications the visual weight they deserve.

---

## After Step 13

At this point the project runs end-to-end against the Simulation PLC:

1. Activate both `Tankmodule` and `Simulation` configurations.
2. Connect the HMI at `https://localhost/SampleMTP/` (or the configured TwinCAT HMI endpoint).
3. Connect an MTP orchestrator to `opc.tcp://127.0.0.1:4840` to drive the services from outside, or trigger them manually through the HMI faceplates.
4. Service state transitions, alarms (VAH/VWH/VWL/VAL), interlocks, and the PID-controlled fill flow should all be observable without physical hardware.

For the per-service details (state actions, parameters), see [`Procedures.md`](./Procedures.md).

# Functional description of the MTP procedures

This document describes the three MTP procedures of the InfeedTank program. Each procedure derives from `FB_MTP_Procedure` and implements the service states `Starting`, `Execute`, `Completing`, and `Paused`.

| Service           | Procedure                            | Purpose                                                 |
|-------------------|--------------------------------------|---------------------------------------------------------|
| Filling           | `FB_MTP_Procedure_Filling`           | Fill the tank to a configured level                     |
| HeatingAndMixing  | `FB_MTP_Procedure_HeatingAndMixing`  | Heat and intermittently mix the tank contents           |
| Outfeed           | `FB_MTP_Procedure_Outfeed`           | Drain the tank based on level thresholds (hysteresis)   |

---

## 1. Procedure_Filling

**Purpose:** fill the infeed tank to the configured level (`Fill_level_Filling`) while automatically starting the HeatingAndMixing service.

| State       | Action                                                                                                                                                                                                                                          |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Starting    | Disable the apply mechanism of the synced `ProcedureParameters` and `ConfigurationParameters`. Open `InfeedConnectionValve`. Switch the HeatingAndMixing service to Automatic/Internal, select `Procedure_HeatingAndMixing`, and command `Start`. |
| Execute     | Set the PID controller flow setpoint to `Flow_setpoint_Filling`, open `InfeedConnectionValve` and `InfeedValve`, drive `InfeedPump.Forward` with the regulated flow `InfeedFlowCTRL.MV`. Step completes when `TankLevel >= Fill_level_Filling`.   |
| Completing  | Sequence the HeatingAndMixing service through `Execute` → `Complete` → `Reset`. Close `InfeedValve`, stop `InfeedPump`, close `InfeedConnectionValve`. Done when all actuators report stopped and HeatingAndMixing is back in `idle`.            |
| Paused      | Enable the apply mechanism for the synced `ProcedureParameters` so setpoints can be adjusted while paused.                                                                                                                                       |

**Parameters:** `Flow_setpoint_Filling`, `Fill_level_Filling`.

---

## 2. Procedure_HeatingAndMixing

**Purpose:** heat the tank contents and cyclically mix them according to a configurable mixing/idle time.

| State       | Action                                                                                                                                                                                                                              |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Starting    | Enable the apply mechanism for the synced `ProcedureParameters` (`MixingTime`, `IdleTime`) and `ConfigurationParameters`. Reset internal `state` to 0. Switch `RequiredEquipment` to Automatic/Internal.                            |
| Execute     | `Heater.Forward` continuously. The state machine alternates: <br>• `state = 0`: `Mixer.Forward` for `MixingTime_HeatingAndMixing` <br>• `state = 1`: `Mixer.Stop` for `IdleTime_HeatingAndMixing` <br>Cycle continues while the service stays in `Execute`. |
| Completing  | `Heater.Stop` and `Mixer.Stop`. Completes immediately.                                                                                                                                                                              |
| Paused      | Apply mechanism of the synced `ProcedureParameters` stays enabled.                                                                                                                                                                  |

**Parameters:** `MixingTime_HeatingAndMixing` (s), `IdleTime_HeatingAndMixing` (s).

---

## 3. Procedure_Outfeed

**Purpose:** drain the tank with a hysteresis-based control on tank level.

| State       | Action                                                                                                                                                                                       |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Starting    | Disable the apply mechanism of the synced `ProcedureParameters` and `ConfigurationParameters`. Switch `RequiredEquipment` to Automatic/Internal.                                              |
| Execute     | Hysteresis on `TankLevel`: <br>• `TankLevel > StartLevel_Emptying` → `OutfeedValve.Open`, `OutfeedPump.Forward(50%)` <br>• `TankLevel < StopLevel_Outfeed` → `OutfeedValve.Close`, `OutfeedPump.Stop` |
| Completing  | No specific shutdown action (returns TRUE).                                                                                                                                                  |
| Paused      | Enable the apply mechanism of the synced `ProcedureParameters` so thresholds can be adjusted while paused.                                                                                    |

**Parameters:** `StartLevel_Emptying`, `StopLevel_Outfeed`.

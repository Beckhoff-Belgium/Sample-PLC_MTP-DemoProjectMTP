# Functionele beschrijving van de MTP-procedures

Dit document beschrijft de drie MTP-procedures van het InfeedTank-programma. Elke procedure erft van `FB_MTP_Procedure` en implementeert de service-states `Starting`, `Execute`, `Completing` en `Paused`.

| Service           | Procedure                          | Doel                                                   |
|-------------------|------------------------------------|--------------------------------------------------------|
| Filling           | `FB_MTP_Procedure_Filling`         | Tank vullen tot een ingesteld niveau                   |
| HeatingAndMixing  | `FB_MTP_Procedure_HeatingAndMixing`| Verwarmen en intermitterend mengen                     |
| Outfeed           | `FB_MTP_Procedure_Outfeed`         | Tank aftappen op basis van niveaudrempels (hysterese)  |

---

## 1. Procedure_Filling

**Doel:** de infeed-tank vullen tot het ingestelde niveau (`Fill_level_Filling`) en daarbij de HeatingAndMixing-service automatisch opstarten.

| State       | Actie                                                                                                                                                                                                                                          |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Starting    | Apply-mechanisme van synced ProcedureParameters en ConfigurationParameters uit. `InfeedConnectionValve` open. HeatingAndMixing-service naar Automatic/Internal, procedure gezet op `Procedure_HeatingAndMixing` en gecommandeerd naar `Start`. |
| Execute     | Flow-setpoint van de PID-regelaar zetten op `Flow_setpoint_Filling`, `InfeedConnectionValve` en `InfeedValve` open, `InfeedPump.Forward` met de geregelde flow `InfeedFlowCTRL.MV`. Stap voltooid wanneer `TankLevel >= Fill_level_Filling`.   |
| Completing  | HeatingAndMixing-service van `Execute` -> `Complete` -> `Reset`. `InfeedValve` sluiten, `InfeedPump` stoppen, `InfeedConnectionValve` sluiten. Voltooid wanneer alle actuatoren bevestigd gestopt zijn en HeatingAndMixing in `idle` staat.    |
| Paused      | Apply-mechanisme van synced ProcedureParameters inschakelen zodat setpoints tijdens pauze bijgesteld kunnen worden.                                                                                                                            |

**Parameters:** `Flow_setpoint_Filling`, `Fill_level_Filling`.

---

## 2. Procedure_HeatingAndMixing

**Doel:** de tankinhoud opwarmen en cyclisch mengen volgens een instelbare meng-/rusttijd.

| State       | Actie                                                                                                                                                                                                                              |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Starting    | Apply-mechanisme voor synced ProcedureParameters (`MixingTime`, `IdleTime`) en ConfigurationParameters inschakelen. Interne `state` resetten naar 0. RequiredEquipment naar Automatic/Internal.                                    |
| Execute     | `Heater.Forward` continu. State machine wisselt cyclisch: <br>• `state = 0`: `Mixer.Forward` gedurende `MixingTime_HeatingAndMixing` <br>• `state = 1`: `Mixer.Stop` gedurende `IdleTime_HeatingAndMixing` <br>Cyclus blijft draaien zolang de service in `Execute` staat. |
| Completing  | `Heater.Stop` en `Mixer.Stop`. Voltooit onmiddellijk.                                                                                                                                                                              |
| Paused      | Apply-mechanisme van synced ProcedureParameters blijft ingeschakeld.                                                                                                                                                               |

**Parameters:** `MixingTime_HeatingAndMixing` (s), `IdleTime_HeatingAndMixing` (s).

---

## 3. Procedure_Outfeed

**Doel:** de tank aftappen met een hysterese-regeling op het tankniveau.

| State       | Actie                                                                                                                                                                                       |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Starting    | Apply-mechanisme van synced ProcedureParameters en ConfigurationParameters uit. RequiredEquipment naar Automatic/Internal.                                                                  |
| Execute     | Hysterese op `TankLevel`: <br>• `TankLevel > StartLevel_Emptying` -> `OutfeedValve.Open`, `OutfeedPump.Forward(50%)` <br>• `TankLevel < StopLevel_Outfeed` -> `OutfeedValve.Close`, `OutfeedPump.Stop` |
| Completing  | Geen specifieke afsluitactie (returnt TRUE).                                                                                                                                                |
| Paused      | Apply-mechanisme van synced ProcedureParameters inschakelen zodat drempels tijdens pauze aangepast kunnen worden.                                                                           |

**Parameters:** `StartLevel_Emptying`, `StopLevel_Outfeed`.

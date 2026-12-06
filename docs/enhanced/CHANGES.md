# GTA V Enhanced port: changelist

Yes, both were modified. Players only need the patched **RAGECOOP-V client** installed (plus LemonUI 2.2). GrandCoopV is only installed on the server, but the host's server must run the patched GrandCoopV, because the server sends that client script to every player.

Source: https://github.com/oathkunt/RAGECOOP-V/tree/enhanced-port and https://github.com/oathkunt/GrandCoopV/tree/enhanced-port-1.0.8 (on upstream 1.0.8).

## RAGECOOP-V (3 commits on upstream main fcd7e18)
- `RageCoop.Client/Util/Memory.cs`: detect `GTA5_Enhanced.exe`. The Legacy weapon-wheel byte pattern doesn't exist on Enhanced and used to throw on connect; on Enhanced (or if the pattern is missing) use SHVDN's `Game.UseMpSelectionWheels` instead, in a NoInlining helper guarded by `MissingMethodException` so Legacy SHVDN never breaks. Ped velocity uses `Entity.Velocity` on Enhanced (the 0x320 offset is Legacy-only). `NativeMemory.FindPattern/ReadFloat` renamed to `MemScanner.FindPatternNaive` / `MemDataMarshal.ReadFloat` (exist in both SHVDN builds).
- `RageCoop.Client/Util/Util.cs`: steering-angle offset falls back to `SHVDN.NativeMemory.Vehicle.SteeringAngleOffset` when the Legacy pattern fails.
- `RageCoop.Client.Installer`: accepts `GTA5_Enhanced.exe`.
- `libs/ScriptHookVDotNet.dll` + `ScriptHookVDotNet3.dll`: replaced with ScriptHookVDotNet Enhanced v1.1.0.6 (`.asi` renamed to `.dll`, API 3.9.0).

## GrandCoopV (3 commits; apply on upstream 1.0.8 2d6b502 cleanly)
- `CutsceneAndDialogueSync.cs`: dialogue_handler global scan tries the Legacy range 18000-26500 first, then 8000-60000 (same fingerprint).
- 16 `Ped.Create` / `Vehicle.Create` / `Blip.Create` calls changed to `World.CreatePed` / `World.CreateVehicle` / `World.CreateBlip` (SHVDNE lacks the static Create methods; World.* exists in both). Files: PartnerMissionDirector, PersonalGarageController, PersonalVehicleFactory, PlayTogetherEnemyCloner, WingmanVehicleRuntime.
- README + `tools/setup-client.ps1`: Enhanced install notes.

## Install gotchas found in testing
- Enhanced needs ScriptHookV's `xinput1_4.dll` loader as well as `dinput8.dll`, or nothing loads (no logs, F9 does nothing).
- GrandCoopV's menus need LemonUI 2.x in `scripts\`; RAGECOOP-V ships 1.10, which crashes F7. Don't rerun the official RageCoop installer after.

## Apply locally
Diffs (append `.patch` for a `git am` file):
- GrandCoopV: https://github.com/oathkunt/GrandCoopV/compare/2d6b502...enhanced-port-1.0.8
- RAGECOOP-V: https://github.com/oathkunt/RAGECOOP-V/compare/fcd7e18...enhanced-port

Or merge `enhanced-port-1.0.8` directly; it sits on upstream main.

## Tested
Solo in-game on Enhanced 1.0.1158.16 with the 1.0.6 build: F9, connect to local server, GrandCoopV loads, F7/F6 open. 1.0.8: builds against SHVDNE with 0 errors and `scripts/check.sh` passes (394 tests). Not yet tested with two players (missions, cutscenes, dialogue, sync).

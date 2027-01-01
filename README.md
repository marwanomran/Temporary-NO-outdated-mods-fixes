# Temporary NO outdated mods fixes

Temporary archive of the outdated-mod fixing/patching work for **Nuclear Option 0.35.4** (Unity 6000.3.28f1, BepInEx 5), covering the work window 2026-12-25 .. 2026-12-28.

## Contents

`OutdatedMods-FixingPack-2027-01-01.zip` (36.7 MB) — the fix artifacts only:

- `repair-plugins/` — 13 BepInEx/Harmony repair & diagnostic plugins (source + built DLL): AryxMc260Alias, ArmamentDisplayRepair, BundleAudioRepair, CanopyGlassRepair, CockpitWarningGuard, EngineSoundRepair, EncyclopediaIndexRepair, LoadoutSchemaRepair, LogFloodGuard, NullFieldGuard, PhysicalHUDExtrasRepair, StructuralJointRepair, AircraftJointDiagnostic
- `patchers/` — WeaponModPatcher, OneLifeDroneFixPatcher, OneLifeDroneFixTests
- `patched-dlls/` — KnockPush and ErogeWeaponPack 0.1.8 patched DLLs, OneLife drone-fix variants, v0.1.7 reference DLL
- `weapon-mod-fixes/` — BlueDragonsPack 0.20.4 and ChicaneExpandedArsenal 0.1.1 (original + patched DLLs, pre/post decompiles)
- `scripts/` — repair/scan/registry-comparison/release-audit scripts
- `audits/` — release audit, enabled/disabled inventories, NOMNOM registry comparison, MeridianWorks Harmony audit ledger, agent audits, hook/member inventories, log audits
- `backups/` — pre-rename ThrottleControlPreview DLL history (v0.3.0–v0.4.6) + pre-rename config

The zip contains its own `README.md` and `MANIFEST.sha256` (SHA-256 of every file, verified after extraction).

Archive SHA-256: `8acfa06faca1f558857c7c4620dabf2e190c0fae6b9e7f3e0c1ebc2082983214`
<!-- new profile (not in Banana Native), provisional -->
# XCOM 2 Collection (`0100D0B00FB74001`)
<!-- games table row: build=1.0.3 (provisional; plays on Android with Turnip and the system driver) | sdk=9.3.1 | engine=Unreal Engine 3 (Firaxis), Wwise, Bink 2 | comment=PEANUTS: Peanuts-only profile, provisional -->

Update `v131072` (display version 1.0.3), Nintendo SDK 9.3.1, Firaxis's Unreal Engine 3 (package version 846, licensee 108) on NVN, with Wwise for the sound and Bink 2 movies. The collection's application `0100D0B00FB74000` has three programs: program 0 is a launcher, program 1 (`0100D0B00FB74001`) is XCOM 2, which this profile runs, and the update adds program 2 (War of the Chosen, not covered here). Make the `.nup` with `nximport_cli nup --program 1` from the base game and the update ([NEW-GAME.md](../../peanuts-docs/development/NEW-GAME.md#1-the-nup)). Modules `main` and `sdk`.

## Status

**Provisional.** Plays from the title through the tutorial and the first missions, with saves and loads, on Turnip and on the system driver.

- **Turnip T31v2 (2026-12-19, from a fresh pipeline cache):** 12 minutes from the title through a mission, with saves and loads, no crash. At the 30 cap: 29.8 fps median, frame time p50 33.55 ms, p95 33.7 ms, game at 0.98 of real time; footprint up to 2.94 GB, GPU memory up to 1.28 GB, thermal status 0, SoC peak 82 C.
- **System driver (2026-12-19):** title, a save loaded and a mission, no crash, no missing shader; uncapped (the build ran had no working cap, see Frame rate) 41 to 54 fps in the mission with the GPU busy 13 to 17 ms a frame.
- **Turnip T30 (2026-12-19):** the same, uncapped 44 to 59 fps in the mission with the GPU busy 8 to 10 ms a frame.
- Every run: 8 `[RED]` lines at a mission's load, one shader reading two textures the replay has no view of (see Open); no `not in the shader library` line.

## Tested on

- AYN Thor: QCS8550 (Adreno 740), 12 GB, Android 13.
- Turnip: PurpleVK 27.0.0-devel (`git-4679de8e41`, driver ID 18) and PurpleVK 26.3.0-devel (`git-62ac221a33`), through `DM_VK_DRIVER`.
- System driver: Qualcomm Adreno Vulkan driver, Vulkan 1.3.128 (build `69e13475cb`).

## Builds

| Version | Display | `main` build ID | `sdk` build ID |
|---|---|---|---|
| `v0` | 1.0.1 | `de9034b53c858982fea6de9e04fdaef1` | `ad3fdfbd62a5f4b082d385ffe420d440` |
| `v131072` | 1.0.3 | `d76a84b068f61c7000c38799759c5f36` | `ad3fdfbd62a5f4b082d385ffe420d440` |

The base game alone (`v0`) runs only its tutorial, which it does not let the player skip or save in; `v131072` is the version tested past it. `package` is `v131072`; `shader_versions` lists both, because the update's game asks for 60 of `v0`'s shaders at its start (see Shaders).

## Frame rate

Display pacing (`fps_limit_present 1`), default cap 30 (`fps_limit 30`). With display pacing the game clock moves one cap step a frame, so a cap the phone holds keeps the game at real time and a cap it misses slows the game. Measured on Turnip T31v2, docked and handheld, in the menus and a mission (game speed from the sound's pace against real time):

| Cap | fps (median) | GPU busy p50 | Game speed |
|---|---|---|---|
| 20 | 19.9 | 22.0 ms | 0.99 |
| 30 | 29.8 | 19 to 21 ms | 0.98 |
| 40 | 30.3 | 18.1 ms | 0.65 |
| 45 | 37 to 41.5 | 16 to 18 ms | 0.79 to 0.96 |
| 60 | 37 to 43 | 16 to 18 ms | 0.63 to 0.74 |

Game owned keeps the game's own pacing: 31 to 39 fps docked and about 57 fps handheld in a mission. Menus and the base reach 60; cutscenes stay at 30. `thermal_cap 1`: uncapped, the CPU ran at 80 to 83 C. A profile `fps_modes` row (native engine modes) is not usable: this `main` has neither a frame step nor an engine limit the host writes, and with it the host logs `present cap 30 fps not applied`.

## Shaders

- Every shader is in `UniShaderBuffer-NX64.upk`, as two arrays (the control sections, then the code areas in the same order): [Unreal Engine 3 paired shader arrays](../../peanuts-docs/reference/shaders.md#unreal-engine-3-paired-shader-arrays-xcom-2s-unishaderbuffer). `GlobalShaderCache-NX64.bin` and `RefShaderCache-NX64.upk` hold shader type names and maps but no shader code.
- The packages' chunks are Oodle Kraken in 0x200000-byte blocks, decoded on a PC by the ooz worker (x86-64 Linux, WSL2). The package's first block (its tables, 282 bytes) is Oodle type 2, which ooz refuses; it lies outside the shader arrays, which are read in full.
- The update recompiled every shader: no key of `v0` is in `v131072` (control words at +0x778, +0x790, +0x794 and +0x7d0 differ). Yet `v131072`'s game asks for 60 of `v0`'s keys right after its start; with only the update's shaders they were missing. The union split of both versions has 65,981 shaders (32,947 of `v0`, 33,034 of `v131072`), and with it no run logged a missing shader.
- The Android library: 89,432 modules for the 65,981 shaders, every one valid for `spirv-val --target-env vulkan1.3`, 291 MB.

## Memory

`mem_reserve 0x140000000` and `mem_alias 0x118000000` are the survey's guess (on a PC the heap check does not run); `sys_resource 0x1000000` is the NPDM's 16 MB of system resource, `address_space 39` its. The runs' footprint peaked at 2.94 GB, with no low-memory kill.

## Open

- One crash, once, in the hangar before the first mission's launch: `SIGSEGV` reading `0xffffffff` at `main+0xd09a0c` (`lr` `main+0xceb2b8`) on the rendering thread, 141 s into the run. It did not come back in four later runs through the same screen.
- 8 `[RED]` lines at each mission's load: shader `e27dd7ace42ec759`'s bindings 2 and 3 read two texture IDs with no view of shape 0x1, so they read as unbound. Nothing wrong was seen on screen.
- The memory rows are the survey's guess.
- War of the Chosen (program 2): not in this `.nup` and no profile.
- The DLC (the update's add-on content) was not tested.

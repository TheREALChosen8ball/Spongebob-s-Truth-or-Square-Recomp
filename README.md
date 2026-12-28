# SpongeBob's Truth or Square — Recompiled for Windows (x64)

A native Windows x64 recompilation of **SpongeBob's Truth or Square** for the
**USA Xbox 360 release**. This is a native Windows application, not an emulator
and not an emulator frontend: the Xbox 360 code is recompiled to native x64
code and runs directly on your PC through the ReXGlue recompilation runtime.

**Current development status:** Early access. The game reaches startup movies,
the main menu and gameplay, but a full playthrough has not been verified. See
[Known Issues and Limitations](#known-issues-and-limitations) and
[DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for what has and has not been
tested.

This project does **not** include the original game. You must supply your own
legally obtained Xbox 360 USA ISO (see [Legal Notice](#legal-notice)).

## Features

The following functionality is implemented and verified on the tested build:

* **Native Windows execution** — x64 native application built with Clang/LLD
  and the ReXGlue SDK.
* **Keyboard controls** — full Xbox 360 gamepad mapping on the keyboard
  (see [Controls](#controls)).
* **Physical controller support** — gamepads can share player one with the
  keyboard (`hid.shared_pads`).
* **1440p output configuration** — the Xbox 360 game renders internally at
  720p and is scaled 2× for sharp 1440p output by default; the scale can be
  reduced to 1× for 720p output.
* **V-Sync support** — enabled by default, presentation limited to the display
  refresh rate.
* **Uncapped frame-limit configuration** — frame limit defaults to 0 (uncapped)
  and can be changed in the settings overlay.
* **Graphics settings** — anisotropic filtering, MSAA, shader store and other
  ReXGlue graphics cvars adjustable via the in-game settings overlay.
* **Audio support** — game audio through the ReXGlue/SDL3 audio backend.
* **Original in-game Bink cutscene playback** — the game's original Bink
  playback path is used for startup movies and cutscenes.
* **Shader caching** — compiled shaders are cached so later boots load in
  milliseconds (`gpu.xenos.store_shaders`).
* **Performance monitoring** — optional frame/time/memory logging to CSV via
  the `SPONGE_PERF_CSV` environment variable and
  `tools/dev/analyze_performance.py` (see
  [Graphics and Performance](#graphics-and-performance)).

Unfinished or unverified functionality is not advertised here as complete.

## System Requirements

Two configurations are listed below. The minimums below are **provisional
estimates** based on the project's implementation; a tested minimum hardware
configuration has not yet been established. The tested configuration documented
in the project is Windows 11 with an RTX 5060 at 1440p.

### Minimum Requirements (provisional)

* **Operating system:** Windows 10 or Windows 11, 64-bit.
* **CPU:** A modern 64-bit processor with 4 or more cores.
* **RAM:** 8 GB.
* **GPU:** A DirectX 12-compatible graphics adapter (dedicated recommended).
* **DirectX 12:** Required by the renderer.
* **Storage:** Several GB of free space for the project, extracted game files,
  the ReXGlue SDK and build outputs (Microsoft Build Tools can use several GB
  more).
* **Display:** 1280×720 or greater.
* **Internet:** Required for the initial setup (downloads the ReXGlue SDK and,
  if needed, a portable Python runtime and Microsoft Build Tools).

### Recommended Requirements (for 1440p)

* **Operating system:** Windows 11, 64-bit.
* **CPU:** 6-core or better.
* **RAM:** 16 GB.
* **GPU:** DirectX 12-compatible discrete GPU with at least 6 GB dedicated VRAM.
* **Storage:** 20 GB or more on an SSD.
* **Display:** 2560×1440.

Integrated GPUs and low-memory devices receive a lower default render scale,
which you can override in the settings overlay.

## Installation Instructions

1. **Download and extract.** Download the release ZIP
   (`SpongeBobs-Truth-Or-Square-Windows-x64.zip`) and extract it to a writable
   folder. Use a short path such as `C:\tos\` — very long paths can exceed
   CMake object-path limits during the build.
2. **Place your ISO.** Put your legally obtained Xbox 360 USA ISO anywhere you
   like, or drop it into the package's `iso\` folder. You can also drag the ISO
   onto `setup.cmd`, or enter its path when setup prompts you.
3. **Run setup.** Double-click `setup.cmd`. It launches `setup.ps1`, which:
   * checks for a Python runtime (installing a portable Python 3.13 fallback
     into `.setup\` if none is usable),
   * checks for the Visual Studio C++ toolchain (Clang, LLD, CMake), offering
     to download and install Microsoft Build Tools system-wide — this requires
     administrator approval and can use several GB,
   * downloads the ReXGlue SDK (pinned fallback v0.16.1, or the latest stable
     release from GitHub) into `tools\`,
   * validates your ISO (`DEFAULT.XEX` title ID `54510850`, media ID
     `675568DB`, version `1`),
   * extracts the game files to `game_data\` without modifying your ISO,
   * runs `tools/xex_info.py` to confirm the extracted executable is supported,
   * runs `SpongeBobTruthOrSquare\build_local.cmd` to generate code from the
     DEFAULT.XEX and compile the Release executable, and
   * creates a launch shortcut,
     `SpongeBob's Truth or Square RECOMPILED.lnk`.
4. **Dependencies.** Setup installs everything it can automatically. You only
   need to approve the Microsoft Build Tools installation when asked. No
   manual dependency installation is required.
5. **ISO validation.** Setup checks the extracted `DEFAULT.XEX` title, media
   and version IDs against the supported USA revision. Unsupported revisions
   are rejected with a clear message.
6. **Extraction.** Game files are extracted to `game_data\` and left there; the
   source ISO is never modified. Re-running setup with the same ISO reuses
   `game_data\`. If you switch ISOs, move `game_data\` aside first.
7. **Code generation.** ReXGlue reads the extracted DEFAULT.XEX and generates
   the C++ glue code under `SpongeBobTruthOrSquare\generated\` during the build.
8. **Compilation.** Setup compiles the Release build. The finished executable is
   `SpongeBobTruthOrSquare\out\build\win-msvc\Release\SpongeBobTruthOrSquare.exe`.
9. **Launch.** Double-click the created shortcut, or run
   `SpongeBobTruthOrSquare\launch_game.cmd`. The game window opens and the game
   runs natively.
10. **Common setup failures.**
    * *Setup cannot find an ISO:* place the ISO in `iso\`, drag it onto
      `setup.cmd`, or enter the path when prompted.
    * *Unsupported ISO revision:* this build supports only the USA Xbox 360
      release (title `54510850`, media `675568DB`, version `1`).
    * *Missing build dependencies:* setup offers to install Python and
      Microsoft Build Tools; accept and allow administrator elevation. If setup
      reports a missing tool after installation, check the Visual Studio
      Installer log and restart Windows if requested (exit code 3010 means a
      restart is required).
    * *Compilation errors:* make sure you extracted to a short path and that
      the ReXGlue SDK downloaded successfully (check your internet connection).
    * *Missing DLLs / will not launch:* ensure the build finished and the
      executable exists at the path above; try relaunching — an intermittent
      startup crash can occur (see Known Issues).

## Controls

Keyboard (default player-one keybinds):

| Action | Key |
| --- | --- |
| Move | WASD |
| Right stick | Arrow keys or mouse |
| A | Space |
| B | Backspace |
| X | J |
| Y | I |
| Left trigger | Q |
| Right trigger | E |
| Start | Return |
| Back | Tab |
| D-pad | Shift + arrow keys |
| Left stick press | F |
| Right stick press | K |
| Left shoulder | 1 |
| Right shoulder | 3 |

Physical controllers can share player one with the keyboard.

Settings overlay: press **F4** to open the ReXGlue settings overlay. Edit
`hid.keybind_*` cvars there and use **Save to config** to rebind keys. Other
shortcuts:

* **F3** — toggle performance statistics overlay.
* **F11** — toggle fullscreen.

## Graphics and Performance

* **Default rendering configuration:** V-Sync on, frame limit 0 (uncapped),
  anisotropic filtering level 5, shader storage and asynchronous shader
  compilation enabled.
* **720p guest rendering, 1440p output:** The game's native video mode is
  720p (1280×720) and renders at 2× scale for 1440p output by default. On
  adapters reporting less than 3 GiB of dedicated video memory the scale
  defaults to 1× (720p output). The initial window fits your desktop, up to
  2560×1440.
* **V-Sync behavior:** Presentation is limited to the display refresh rate, so
  there is no tearing and no frame drops from limiting. Set `gpu.vsync=false`
  in the settings overlay to allow uncapped presentation.
* **Frame-limit configuration:** `gpu.frame_limit` defaults to `0` (uncapped);
  set a positive value to cap the engine frame rate. Game simulation can still
  follow the original timing.
* **Resolution scaling:** `gpu.resolution_scale_x` and
  `gpu.resolution_scale_y` default to `2`; set both to `1` for 720p output at
  the cost of sharpness.
* **Shader caching:** Compiled shaders are cached (`gpu.xenos.store_shaders`).
  The first boot compiles pipelines (taking a few seconds); later boots load
  from cache in milliseconds.
* **Asynchronous shader compilation:** Enabled by default to reduce
  first-use blocking; newly compiled effects may briefly be omitted. Set
  `gpu.xenos.async_shader_compilation=false` in the overlay for synchronous
  compilation.

Settings you save in the overlay override title defaults. See the
[ReXGlue settings reference](https://docs.rexglue.com/reference/cvars/) for the
full cvar list.

Optional performance logging: set the environment variable
`SPONGE_PERF_CSV` to a file path before launching, and the game writes
five-second samples of FPS, frame time and process memory. Summarize them with
`python tools/dev/analyze_performance.py <file.csv>`. These are coarse
averages and cannot identify individual frame stutters.

## Troubleshooting

* **Setup cannot locate an ISO:** put it in `iso\`, drag it onto `setup.cmd`,
  or type the path at the prompt.
* **Unsupported ISO revision:** only the USA Xbox 360 release is supported
  (title `54510850`, media `675568DB`, version `1`).
* **Missing build dependencies:** setup installs portable Python and offers
  Microsoft Build Tools; accept the administrator prompt. A restart may be
  required after Build Tools installation.
* **Compilation errors:** verify the ReXGlue SDK downloaded into `tools\`
  (check internet), extract to a short path, and review the console output.
  Re-run `SpongeBobTruthOrSquare\build_local.cmd` to rebuild.
* **Missing DLLs:** confirm the executable exists at
  `SpongeBobTruthOrSquare\out\build\win-msvc\Release\SpongeBobTruthOrSquare.exe`
  and that setup finished successfully.
* **Game fails to launch:** confirm `game_data\` contains `DEFAULT.XEX` and
  `game_data_root.txt` points at it; launch via `launch_game.cmd` to see
  errors.
* **Intermittent startup crash:** an `ACCESS_VIOLATION` at guest address
  `0x1C0` occurs roughly once in ~10 launches. Workaround: relaunch the game.
* **Shader compilation delays:** first boot takes a few seconds while
  pipelines compile; subsequent boots use the cache.
* **Insufficient GPU memory:** lower `gpu.resolution_scale_x/y` to `1` in the
  settings overlay, or run at 720p output.

## Known Issues and Limitations

* A full playthrough, all level transitions, all cutscenes, saves and reloads,
  and long-session stability have **not** been verified.
* Save and reload behavior requires further verification.
* Intermittent startup crash (`ACCESS_VIOLATION` at guest address `0x1C0`)
  observed once in ~10 launches; workaround is to relaunch.
* First boot takes a few seconds due to initial shader pipeline compilation.
* Hardware compatibility is limited to DirectX 12-capable adapters; integrated
  GPUs and low-memory devices get a lower default render scale (overridable).
* Five-second FPS averages cannot measure individual frame stutters.
* The automated Microsoft Build Tools installation path has not been
  independently verified on a clean Windows machine; network access, installer
  availability and administrator approval may affect it.

## Legal Notice

This project does **not** distribute the original game, its assets, or the
original Xbox 360 executable. You must provide your own legally obtained Xbox
360 USA ISO. No copyrighted game assets or executables are included in this
release. Third-party dependencies retain their respective licenses — see
[DEPENDENCIES.md](DEPENDENCIES.md) and `licenses/`.

## Use of AI

OpenAI Codex was used to help with the development of this static recompilation. Claude Code was used to clean up the project.

## Credits and Dependencies

* **[ReXGlue](https://github.com/rexglue/rexglue-sdk)** — code generation and
  native runtime (BSD 3-Clause; bundled third-party notices apply to the SDK).
* **[SDL3](https://github.com/libsdl-org/SDL)** — runtime window, input and
  audio through ReXGlue (zlib license, see `licenses/SDL3/LICENSE.txt`).
* **[Python](https://www.python.org/)** — setup and diagnostics, portable
  3.13.17 fallback (PSF license).
* **Microsoft Visual Studio / Clang** — Windows build tools (vendor terms and
  LLVM licenses).
* Optional standalone BIK diagnostics use **[PyAV](https://github.com/PyAV-Org/PyAV)**
  and **[pygame](https://www.pygame.org/)** (installed separately, not bundled).

Run `python tools/package_source.py` to rebuild the source archive. Each
recipient runs setup with their own ISO.

Enjoy Bikini Bottom in 1440p! 🧽🍍
In loving memory of Stephen Hillenburg (1961–2018). Thank you for creating a show that brought joy to millions.

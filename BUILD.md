# WARLORD 0.36.0 · Build the desktop client

Use the source ZIP. The platform downloads already include the compiled app. Read README.md, THIRD_PARTY.md and SECURITY.md before testing.

The 0.36.0 Windows preview reuses the unmodified desktop launcher and runtime from 0.35.0. Its outer title still identifies that launcher. The start page shows the current app version. A fresh native build of these sources will also show 0.36.0 in the window title.

## Native build

Use Rust 1.94 or a compatible newer stable release, Cargo and the [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/) for the target operating system. This project uses no Node build step. The Rust desktop shell starts a local worker and loads the original HTML interface from its random loopback URL. The shell checks the host, port and path and exposes no webview commands.

From the source root run

    cargo build --locked --release --manifest-path desktop/Cargo.toml

The target directory normally defaults to desktop/target. Copy the executable from release into a new staging folder and name it WARLORD.exe on Windows or WARLORD on Linux. Place all root `*.py`, `*.js`, `*.css`, `*.json`, `*.html`, `*.svg`, `*.png` and `*.webp` files in a sibling `app/` folder. Copy the full `sc/`, `solo/`, `mining/`, `audio/` and `authorized/` directories there with their original folder names. Also include the notices, license, documentation and tests in app/. Do not include local configuration, cache files, personal data or session material.

## Worker and platform dependencies

- Windows x64 needs Microsoft Edge WebView2 Runtime. For the GNU target place its x64 WebView2Loader.dll from the Cargo build beside WARLORD.exe. Use the Python 3.12.10 embedded x64 distribution under app/runtime. Add a line containing two dots to python312._pth for access to app/. Put grpcio 1.71.0 and protobuf 5.29.6 under app/runtime. Keep all redistributable notices with the binaries.
- Linux x64 needs GTK 3, WebKitGTK 4.1 and Python with OpenSSL. Place start.sh under app/ as an internal helper. It uses standard CPython 3.13 or 3.14 with matching wheels in app/wheels when available. The exact filenames and digest checks are in start.sh. A virtual environment under app/.venv with dependencies from requirements.txt also works without the offline wheels. Start the native executable as a regular desktop user.
- The 0.36.0 release targets x86_64-pc-windows-gnu using MinGW-w64 POSIX. Run `x86_64-w64-mingw32-strip --strip-all WARLORD.exe` on the staged copy before calculating file hashes. Keep the executable resources and all runtime modules. Include voice_codec.py for local PCM decoding. No external audio decoder is needed.
- The source archive includes development commands for a browser session. They are separate from normal desktop startup. Do not have a second development worker running on the fleet port.

See TESTING.md for repeatable checks. No system firewall or routing changes are made by the application.

### Offline ship catalog

Copy the authorized directory intact for private testing. The historical filename approved-ships.json is a filename allowlist, not a rights clearance. Check sources.json for origins and hashes. The UI labels related models using references.json. A personal picture takes precedence until removed. Clear rights before publishing a build with third-party images.

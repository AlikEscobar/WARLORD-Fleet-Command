# WARLORD 0.36.0 desktop test

Use an isolated temporary user profile for tests. Install requirements.txt in a virtual environment and run these checks from the source directory in separate processes.

    python -B -m unittest discover -s test
    python -B -m unittest discover -s solo -t .
    python -B test_adventures.py
    cargo test --release --locked --manifest-path desktop/Cargo.toml
    node test/audio_events.cjs
    node solo/test_expeditions_ui.cjs
    node test/test_globe.cjs
    node test/test_login.cjs

The last Python check starts a local gRPC stub with generated game messages. It verifies that a single stream feeds both modes and that local solo data stays out of fleet responses. It checks the asset routes and widget, access limits, local storage and stop creation. The WebView navigation allowlist is covered by the Rust test.

The local fleet test exercises five clients on one machine. Desktop UI checks ran in Linux browser engines. The Windows executable was cross-compiled. Windows WebView2, playback on Windows, overlay placement, Windows credential storage, the live game and internet peer connectivity require field testing.

## Windows acceptance

1. Use a fresh folder. Open WARLORD.exe. Select German and open Solo. Verify the demo and change views from the map to saved places, ores, components, log and guide.
2. Create and reorder destinations. Add a MOLE mining estimate, close the window and restart. Check the note in the itinerary and edit the locally saved cargo.
3. Turn off the network and check local estimates and maps. Try Hybrid and Polar in Solo, Mining and Fleet. Restart and verify the preference.
4. Connect to game telemetry locally. Test a new /showlocation sample and verify the HUD at low altitude. Reacquire after a jump. Return to the start screen. Confirm that the solo HUD disappears.
5. On two trusted PCs select training, create a fleet, join by private invitation, verify the ID and approve it. Send and acknowledge an order. Leave and return to Solo. Repeat in live mode.
6. On the first PC add seven escorts. Check the roster on the second PC. Assign a ship photo locally and check that the other device retains the bundled image or its own photo. Check the Idris-M offline and a marked reference model.
7. Start the optional training simulation. Confirm the local warning number on the member card and in the HUD. Stop the simulation, wait eight seconds and check expiry. With an active game confirm only the local readings update. Check that the medic action reports the status to the crew. Verify that only a confirmed KIA report triggers the KIA line.
8. Test all three AURA sliders, switch off one alert category, then try the numbered sample. Confirm the active Personnel tab has white labels and counters.
9. Move a point in the guide, save, reopen, export a correction, reset and import. Verify the updated destination in the trip planner. Test automatic visit recognition only near an unambiguous known site.
10. To test the import on an isolated machine, open 0.36 with a 0.32 test profile and no 0.33 profile. Verify existing notes and saved cargo, then restart to ensure no duplicate import.
11. In a new profile, check that Victoria is selected. Try the radio call and both flight announcements in each voice. Select Lena, switch the interface language, then restart. Verify that Lena remains selected. Mute Navigation and check that crew alerts remain audible.
12. In Solo, create five personal tasks and select a guide destination. Verify the guide row in the logbook and HUD. Try a canceled jump, a different target and an expired location. Confirm that only valid updates progress the route. Type `/showlocation` in chat at the correct body near the surface. Check bearing, distance and the return of all five personal tasks. Verify that the arrival announcement only plays once.
13. Check Team Command and Member in both themes at 1366 × 768 and Full HD. Test a command, acknowledgment and directional report with two players. Scroll a long crew roster and check that controls remain reachable.
14. Verify the start page reads v0.36.0. The supplied Windows launcher retains 0.35.0 in its window title. Open Solo with a fresh profile and confirm the default view is 3D. Drag the globe across the longitude seam, scroll to zoom in on a known location, then select the globe icon to restore the full view. Check the same point in 2D and 3D, including its position after a saved correction. Try a target on the far side of the globe. Check that the visible part of the route ends at the horizon. Select a different world and return to check texture loading.

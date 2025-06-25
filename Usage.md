1.  **Obtain a Metal Detector**: Players need a `metaldetector` item in their inventory.
2.  **Activate Prospecting**: Use the `metaldetector` item (e.g., via QBCore's inventory system).
3.  **Enter a Prospecting Zone**: Prospecting will only activate when the player is within a defined `Config.prospecting_areas` zone.
4.  **Detect Signals**: While prospecting, a visual circle and audio cues will indicate proximity to a target. The speed of the signal indicates closeness.
      * **NONE**: No signal.
      * **SLOW**: Far from target.
      * **MEDIUM**: Closer to target.
      * **FAST**: Very close to target.
      * **ULTRA**: Ready to dig.
5.  **Dig for Items**: When the scanner is in `SCANNER_STATE_ULTRA` (very close, effective distance \< 3.0), press `CONTROL_FRONTEND_RRIGHT` (Controller: Right D-pad, Keyboard: `E` by default) to dig.
6.  **Stop Prospecting**: Prospecting automatically stops if you leave a prospecting zone.
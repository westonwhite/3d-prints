# Weston's 3D Prints

Visual collection of Weston's 3D prints. Live at https://westonwhite.github.io/3d-prints/

Tap a print on your phone to get it printing, or just tell Muse or Grok "print the ___" and it gets sent to the printer.

Each card shows the real model in 3D: drag to spin, pinch to zoom, two fingers to move it. Real shadows come from the viewer lighting.

## Adding a print (automatic)

The catalog is data-driven from `items.json`. To add a print:

1. Drop the model file (`.stl` or `.3mf`) into `files/`.
2. Add one entry to `items.json` (copy an existing one): `id`, `name`, `section` (`ready` / `comanche`), `desc`, `size`, `status`, `statusText`, `model`, `format` (`stl` or `3mf`), `color`, `poster` (a render PNG in `img/`, used until the 3D view loads), `file`, `fileLabel`, `source`, `settings`, `note`.
3. Push. The card and its 3D view appear automatically.

Grok Bot rule (sent via relay Dec 8, 2026): whenever it makes or downloads a new print, it saves the sliced file (.3mf/.gcode) and the STL into Documents\3D Prints on the Always On PC and pings Muse on the relay with the file names, so it lands here.

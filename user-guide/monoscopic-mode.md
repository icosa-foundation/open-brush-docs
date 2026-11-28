# Monoscopic Mode

Use monoscopic mode to paint and edit Open Brush sketches on a desktop with a mouse and keyboard. It turns off XR so you can work without a headset. Your mouse moves the brush across a drawing plane in the 3D scene. Move or tilt the plane between strokes to build up a spatial sketch. Strokes you’ve already drawn stay where you put them.

To explore sketches without editing them, use [View-only Mode](view-only-mode.md).

<figure><img src="../.gitbook/assets/image-077.png" alt="Open Brush’s desktop view with painting panels in the scene"><figcaption></figcaption></figure>

## Activating Monoscopic Mode

1. Close Open Brush.
2. Open your [Open Brush config file](the-open-brush-config-file.md). On Windows, it is usually at `Documents\Open Brush\Open Brush.cfg`.
3. Add `"EnableMonoscopicMode": true` inside the existing `"Flags"` section. Keep the other settings in the file. If you are starting with an empty file, use the example below.
4. Reopen Open Brush. If you see a sketch browser with navigation controls and no painting tools, check that the setting is in the `"Flags"` section and that `ForceViewOnly` is off.

```json
{
  "Flags": {
    "EnableMonoscopicMode": true
  }
}
```

You can also launch Open Brush with `--EnableMonoscopicMode`. To return to your usual startup mode, remove the launch argument if you used it, remove the setting or set it to `false`, and restart Open Brush.

## Controlling Monoscopic Mode

### Paint and use panels

Open Brush captures the mouse and shows its own cursor. To paint, look toward an open area and drag with the **left mouse button**. To find the brush and color panels, hold **Alt** and move the mouse to look left or right. Try looking down or behind you if you can’t see the panel you need.

Bring a panel near the center of the screen, then release **Alt**. When the panel takes focus, the cursor stays within its edges so you can move over a control and left-click it. Hold **Alt** and look away from the panel to return to drawing.

| To do this | Use this control |
| --- | --- |
| Look around | Hold **Alt** and move the mouse. Either Alt key works. |
| Change brush or eraser size | Hold **Tab** and move the mouse **left or right**. Do this between strokes, away from panels. |
| Switch tools | **Scroll horizontally** away from panels. This cycles through the drawing tool, pickers, and eraser. If your mouse only scrolls vertically, enable the arrow-key shortcuts below. |
| Undo or redo | Press **Z** to undo or **X** to redo. |
| Toggle Straight Edge | Press **Caps Lock** before starting a stroke. |
| Exit a tool that supports keyboard cancel | Press **Esc**. |
| Save a sketch | Find the **Save** control on the **Admin** panel. [Saving a sketch](saving-and-sharing-your-open-brush-sketches.md#saving-a-sketch) |
| Open a saved sketch | Select **Sketchbook** on the **Admin** panel, then choose a sketch. |

### Move the drawing plane

| To do this | Use this control |
| --- | --- |
| Slide the plane sideways or vertically | **Middle-drag** away from panels. |
| Slide the plane forward or back | **Right-drag** up or down away from panels. In the starting view, this moves the plane toward or away from you while keeping its angle. |
| Tilt the plane around a point | Put the brush cursor at that point. Hold **Left Ctrl**, move the mouse, then release **Ctrl** to draw on the tilted plane. The plane can turn slightly within its own surface as it automatically aligns on release. |
| Roll the plane | Hold **Left Ctrl** until rotation starts, then **right-drag** left or right. |
| Carry the plane as you turn | Look away from panels. Hold **Left Shift**, then hold **Alt** and move the mouse. Release **Left Shift** to leave the plane in place. If a panel already has focus when you start, the gesture moves that panel. |
| Reset the plane and scene placement | Press **Enter** between strokes, or double-click the **middle mouse button** away from panels. Your strokes are preserved. |

### Draw a corner in 3D

1. Draw the front outline of a simple box.
2. Place the brush cursor on one corner. Hold **Left Ctrl** and move the mouse until the drawing plane angles away from the front. Release **Ctrl**.
3. Draw a short edge starting at the same corner. Hold **Alt** and look from one side to see where the two sets of strokes meet.
4. Repeat at another corner. Use **Alt** whenever you want to inspect your work and **Left Ctrl** when you want to change the plane for your next stroke.

To draw parallel outlines at different depths, start with the plane facing you. Draw the first outline, then **right-drag** vertically to move the plane forward or back before drawing the next one. Use **Alt** to look from the side and see the gap.

## Other Keyboard Shortcuts

Add `"AdvancedKeyboardShortcuts": true` to the same `"Flags"` section in your config file and restart Open Brush.

| Shortcut | Action |
| --- | --- |
| **Left / Right Arrow** | Cycle through the desktop drawing tools. |
| **S** | Save as a new sketch. |
| **E** | Export using your configured export settings. |
| **F2** | Cycle symmetry modes, including Off. |
| **H** | Toggle View-only mode. Press it again to return to editing. |
| **C** | Cycle camera styles while the Camera tool is active. |

You can also control Open Brush through the [HTTP API](open-brush-api/) or [plugins](using-plugins/). To try the [built-in browser remote](http://localhost:40074/examplescripts/remotecontrol.html), open it while Open Brush is running.

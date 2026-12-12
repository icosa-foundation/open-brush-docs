# Painting with Open Brush

## **Paint with Open Brush**

1. On your painting controller, use your index finger to pull the trigger.
2. Hold the trigger down and move the controller to paint.

Note: You can switch which hand is your painting controller and which is your palette controller by tapping the bottoms of the two controllers together. This is great to use if a right and left handed person are sharing controllers.

### **Alternative Input Devices**

For enhanced precision and pressure-sensitive painting, you can use the [Logitech MX Ink](logitech-mx-ink.md) stylus, which provides a pen-like experience with natural pressure control.

### Paint with hand tracking

On supported Android OpenXR headsets, including Meta Quest and XREAL Aura, enable hand tracking in the headset’s settings. Put the controllers down and bring your hands into tracking range. The palette hand holds the panels and the painting hand aims the brush or pointer.

1. Point the painting hand into empty space, pinch thumb and index finger together, move your hand, then release to finish the stroke.
2. To choose a brush or press a button, aim the pointer at the control **before** pinching. Open Brush chooses the action when the pinch begins. Release and start a new pinch if you meant to paint instead.
3. To move a grabbable object or panel, bring your hand to it, pinch and move, then release. Pick up your controllers when you want physical triggers and grips again.

### **Using the palette**

![](<../.gitbook/assets/image-049.png>)

1. On your palette controller, use your thumb to swipe left or right across the thumbpad (HTC Vive) or thumbstick (Oculus Rift and Windows Mixed Reality).
2. This will allow you to rotate between the three faces of the palette.
3. Using your painting controller, angle your controller towards the palette in order to select items on the palette.
4. Focus the pointer and press trigger to make selections.
5. You can also use the grips on your painting controller to grab panels spawned into the world, and place them onto your palette.

### **Change the width of your brush strokes**

To change the width of your brush strokes:

1. On your painting controller, slide your thumb left or right along the thumbpad (HTC Vive) or toggle the thumbstick left or right (Oculus Rift and Windows Mixed Reality).
2. Sliding or toggling left will make the brush stroke finer. Sliding or toggling right will make the brush stroke larger.

### Join Straightedge endpoints

1. Open **Extras > Snap Settings** and enable **Toggle straight edge snapping**, then select **Straightedge** on the Tools panel.
2. Draw a line and release the trigger. Bring the brush tip close to either end of that line and press the trigger to start the next one there.
3. To close a shape, move the free end close to another eligible endpoint before releasing. The guide snaps to the nearest endpoint in range and gives haptic feedback when the snap engages.

If the guide will not snap, check that the endpoint belongs to a recent Straightedge line on the active, visible layer. This control is separate from grid and angle snapping.

### Straightedge shape gesture

The Straightedge can create lines, circles and spheres. With the Straightedge active, hold the trigger and move the brush controller in a sufficiently large closed loop. When Open Brush recognizes the gesture, it discards the gesture stroke and changes the Straightedge shape in this order: **Line → Circle → Sphere → Line**.

Repeat the loop gesture until the shape you want is active, then continue drawing. Sphere generation works on standalone/mobile builds as well as desktop VR.

### **Undo & Redo shortcuts**

If you would like to undo or redo brush strokes you have just made, you can use Undo and Redo in the Tools Panel (in Beginner Mode) or these shortcuts (in Beginner or Advanced Mode):

* To undo an action:
  * HTC Vive: On the palette controller, click the left side of the thumbpad.
  * Oculus Rift: On the palette controller, click the X button (right handed) or A button (left handed).
  * Windows Mixed Reality: On the palette controller, click the left side of the thumbpad.
* To redo an action:
  * HTC Vive: On the palette controller, click the right side of the thumbpad.
  * Oculus Rift: On the palette controller, click the Y button (right handed) or B button (left handed).
  * Windows Mixed Reality: On the palette controller, click the right side of the thumbpad.

To quickly undo or redo, press and hold the controller button specified above.

### **Rotate & Resize your sketch**

To scale, rotate, or move your sketch, you can hold down both of the grip buttons on the sides of your controllers to grab the sketch. Then, move your hands to shrink, enlarge, or spin the sketch.

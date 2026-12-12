# Labs Panel

<figure><img src="../../../.gitbook/assets/image-013.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
[More info on Labs features](../../check-out-labs-or-experimental-features.md)
{% endhint %}

The Labs panel also contains [Gaussian Splat Pose Capture](../../exporting-videos/gaussian-capture.md), which creates image and camera-pose datasets for Gaussian splat training workflows.

## Reshape existing strokes

Select **Reshape**, then choose a mode from its tray. Try it on a curved stroke with a small kink. Place the tool over the kink, hold the trigger and release after each adjustment so you can undo that pass on its own.

| Mode | How to use it |
| --- | --- |
| Grab | Press over the section you want to move. Move or twist your controller while holding the trigger, then release to leave the stroke in its new shape. |
| Smooth | Hold the tool over a sharp bend to soften it. Work in short passes to keep some of the original curve. |
| Flatten (Planarize) | Orient the tool’s plane where you want the stroke to lie. Hold the trigger to draw nearby parts of the stroke towards the plane. |
| Attract / Repel | Place the centre of the tool where you want nearby strokes to gather. Use the brush controller’s context button to reverse the effect and push them apart. |

## Tint part of a stroke

Select **Tint** on the Labs panel and pick a colour. Set **Tint Amount** low, hold the trigger lightly and brush over part of an existing stroke. Increase the amount or squeeze harder for a stronger tint. Try a short pass across several differently coloured strokes to see how the same tint blends with each base colour.

To reveal the original colour again, press the brush-controller thumbstick to switch to **Clear** and brush over the tinted section. Press again to go back to applying colour.

## Edit a voxel model

1. Open **Voxel Tool**. To start from an empty grid, choose **New voxel** in the tray and press the trigger where you want to place the first cell. To edit a [MagicaVoxel model](../../importing-images-videos-3d-models.md#vox-models), grab or select the imported model first. Check the tool’s target description before drawing. The first edit embeds a copy in the sketch and leaves your source VOX file intact.
2. Use the context button to cycle through **Add**, **Erase** and **Paint**. Add places cells, Erase removes them and Paint changes the colour of occupied cells. Open **Edit voxel palette** to choose the colour you want to work with.
3. Use **Select voxel region** to drag a box between two corners of the grid. Double-tap empty space in region selection mode to clear it. **Align Voxel Model to Grid** lines up the model for grid-based work.
4. Save the sketch to keep your edits. To build a matching part on the other side, use the [mirror controls](../../multimirror.md) while editing.

# Multi Mirror

{% embed url="https://youtu.be/5GP54p6xlyk" %}

### What does it do?

Use the Mirror button on the Tools panel for anything from a single reflection to a repeating crystal lattice. The mirror widget sets the centre and orientation of the pattern. You can draw new strokes or duplicate a selection around it.

### How do I use it?

1. Select **Mirror** on the Tools panel. Start with **Simple** and draw on one side of the mirror to see the reflection on the other.
2. Grab the mirror widget and move or rotate it to place the reflection plane. If the widget is out of reach, use **Summon Mirror** in the mirror settings.
3. Press and hold **Mirror** to open its settings. Choose a symmetry mode, then draw a short test stroke away from the centre to see the spacing and orientation of the copies.

#### Point symmetry

Point symmetry creates copies arranged around the center of the mirror widget. Each icon selects one of the 14 different types of symmetry. This is the symmetry of molecules and polyhedra. It can create shapes such as stars, explosions, vases, octopi or plants and flowers.

For the first 7 point symmetry types, the slider controls how many copies are arranged around the center axis. (The other 7 types are based on tetrahedra, cubes and icosohedron and have a fixed number of copies)

#### Wallpaper symmetry

![](../.gitbook/assets/image-006.png)

Wallpaper symmetry repeats your strokes in various types grid pattern - reflecting or rotating in specific ways. You can create wallpaper, floor tiles crystal lattices or any other repeating patterns.

For all symmetry types you have control over the number of copies in x and y directions. For some you can also change the scale of the grid in both the x and y directions and skew the grid cells themselves in either direction.

#### Helical symmetry

To make a spiral, set the total number of pointers, rotation per copy and advance per copy. Rotation turns each copy about the axis. Advance moves each successive copy along it. Draw a small stroke off the axis and adjust the advance to open or tighten the coil.

#### Line groups

Use a line group for a repeating border, column or frieze. Choose the family, then set the number of steps and the advance along the local Z axis. A translation repeats the motif along the line. A screw also rotates it. Axial rotation order and twist per step change how copies turn around the line.

#### Space groups

Use a space group to repeat a motif through a volume. Choose a crystal system and preset, or select a space-group number from 1 to 230. Cell size sets the spacing. Cells X, Y and Z control how far the pattern extends in each direction. Start with one cell per axis and add cells after you like the motif.

#### Penrose tiling

Use this mode for a pattern of thick and thin tiles. Choose which tiles receive strokes and use subdivision depth to change the detail of the tiling.

#### Colour variation

![](../.gitbook/assets/image-087.png)

This screen allows you to vary the colour of each stroke based on waveforms of your choosing. Colors can cycle based on hue, saturation or brightness and the amount, frequency and type of the variance can be precisely controlled.

### Linked symmetry

1. Open the mirror settings and enable **Linked mirror** before drawing. Draw a test stroke, then edit one member of the group. Supported edits propagate to its symmetry partners. Duplicated images, videos and models can also belong to linked groups.
2. Use **New Mirror** to start another arrangement. It starts offset from the current mirror with its settings. Move it into place, choose a pattern and draw. Use **Previous mirror** and **Next Mirror** to return to an earlier linked mirror and adjust its pattern.
3. To edit existing copies independently, recall their mirror and choose **Unlink All**. This detaches the current content of that mirror in one undoable step. The mirror can still link new strokes. Turn off linked mode if you want subsequent copies to be independent too.

{% embed url="https://youtu.be/SpQb5F82QFI" %}

### Creating Patterns From Existing Brush Strokes

You can also create symmetrical copies from existing strokes. Select the strokes you want to use and duplicate them in the same way you do without the mirror: press the secondary button on the controller you paint with.

### Creating Symmetrical Patterns from Imported Objects

As well as duplicating brush strokes, if you have [imported some media](importing-images-videos-3d-models.md) such as images, video or 3D objects, you can select those and create copies that follow the current symmetry settings.

Be aware that there are currently no limits in place. If you create copies of complex objects or even if you create lots and lots of copies of simple objects, then Open Brush can become unresponsive or even crash.

### Known Issues

1. It's very easy to create so many strokes or duplicates of 3D models that Open Brush becomes unresponsive or even crashes. We plan to add limits and warnings once we figure out how best to calculate them.
2. A few symmetry modes move the main pointer so your main stroke is rotated somewhere else. It takes a bit of getting used to but it doesn't actually prevent you painting in these modes.

### Can I see more?

{% embed url="https://www.youtube.com/watch?v=khsI-7rl2yg" %}
Some early experiments with spinning mirrors
{% endembed %}

{% embed url="https://youtu.be/VxVjkV_CkFs" %}
Another early test of the feature
{% endembed %}

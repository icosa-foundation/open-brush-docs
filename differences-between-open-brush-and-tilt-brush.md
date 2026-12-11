# Differences between Open Brush and Tilt Brush

## Features Added to Open Brush

Features marked *upcoming* are listed in the [v2.33 release notes](release-history/v2.33.md). See also the [beta version](alternate-and-experimental-builds/open-brush-beta-docs.md) and [experimental and alternate builds](alternate-and-experimental-builds/).

### Scripting & Extensibility

* [Plugin Scripting](user-guide/using-plugins/) - Create custom tools and modify painting behavior with Lua scripts
* [Scripting API](user-guide/open-brush-api/) - WebSocket and HTTP API support
* [Camera Paths from Plugins](user-guide/using-plugins/writing-plugins/camera-paths.md) - Create, edit, sample and render camera paths with Lua
* [Live Brush Previews for Tool Plugins](release-history/v2.33.md#live-brush-previews-for-tool-plugins) *(upcoming)* - Preview the stroke with its actual brush while holding the trigger, then release to draw it
* [Symmetry Plugins](release-history/v2.33.md#new-symmetry-plugins) *(upcoming)* - Draw Candy Cane, Holiday Tree, Plait and Snowflake patterns with Lua plugins

### Import & Export

* [VOX File Import](release-history/v2.13.md#vox-file-import) - Import Magicavoxel .vox format files
* [Open Blocks Model Import](release-history/v2.13.md#import-open-blocks-models) - Import models from the sibling app Open Blocks
* [GLTF and GLB Model Import](user-guide/importing-images-videos-3d-models.md#gltf-and-glb-models) - Import scene hierarchies, materials, lights and animations using UnityGLTF, with a legacy importer as a fallback
* [Icosa Gallery Model Import](user-guide/importing-images-videos-3d-models.md#add-a-model-from-icosa-gallery) - Browse and add community models from inside Open Brush
* [SVG Import](user-guide/importing-images-videos-3d-models.md) - Import SVG files as images or 3D meshes
* [Point Cloud Import](user-guide/importing-images-videos-3d-models.md#point-clouds)
* [Gaussian Splat Import](release-history/v2.33.md#gaussian-splat-import) *(upcoming)* - Place trained `.spz`, `.sog` and Gaussian splat `.ply` models alongside your strokes
* [360 Panorama Backgrounds](release-history/v2.4-prismatic.md#360-panorama-background-import) - Import jpeg, png, and HDR panoramas (including stereoscopic)
* [EXR Images and Cardboard Camera Panoramas](release-history/v2.33.md#exr-images-and-stereo-panoramas) *(upcoming)* - Import EXR references and backgrounds, or load a stereo `.vr.jpg` panorama with its recorded audio
* [WebM Video Import](user-guide/importing-images-videos-3d-models.md#webm-video)
* [LATK export](https://lightningartist.org)
* [Folder Navigation UI](user-guide/folder-navigation.md) - Better organization of imported media
* [Splitting 3D Models](release-history/v2.13.md#splitting-3d-models) - Break apart imported models into separate components
* [Gaussian Capture](user-guide/exporting-videos/gaussian-capture.md) - Place a capture volume around your artwork to export images, depth and camera poses for training a Gaussian splat in another application
* [Gaussian Capture Along Camera Paths](release-history/v2.33.md#expanded-gaussian-capture) *(upcoming)* - Use an editable camera path to choose viewpoints for splat training

### Painting & Drawing Tools

* [Lazy Input](user-guide/lazy-input.md)
* [Jitter](user-guide/repaint-tool.md#jitter)
* [Repaint Tool](user-guide/repaint-tool.md) - Change brush type, color, or size of existing strokes
* [Repaint Selection](user-guide/repaint-tool.md#repaint-selection) - Apply repaint tools to all selected strokes
* [Tint Tool](release-history/v2.33.md#tint-tool) *(upcoming)* - Blend color into part of a stroke or brush over it in Clear mode to restore its original color
* [Reshape Tool](release-history/v2.33.md#reshape-tool) *(upcoming)* - Grab and twist strokes, smooth a crease, flatten a section, or attract and repel nearby strokes
* [Voxel Editing](release-history/v2.33.md#voxel-editing) *(upcoming)* - Build a model from blocks or edit an imported `.vox` model. Add, erase and paint voxels by hand or with Lua
* [Multi-Mirror](user-guide/multimirror.md) - Dozens of symmetry types with color variance control
* [Expanded Mirror Modes](release-history/v2.33.md#multi-mirror-gets-promoted) *(upcoming)* - Use one Mirror control for simple reflections, helical patterns, repeating friezes and three-dimensional space groups
* [Linked Symmetry](release-history/v2.33.md#linked-symmetry) *(upcoming)* - Keep mirrored strokes linked so edits carry through to their copies. Images, videos and models can also be linked
* [Bimanual Input](user-guide/bimanual-input-and-revolver.md#bimanual-input)
* [The Revolver](user-guide/bimanual-input-and-revolver.md#revolver)
* [Passthrough Hull Brush](user-guide/platform-and-device-support.md#passthrough-hull-brush) - Paint with passthrough effects
* [Experimental Brushes](user-guide/experimental-mode.md)
* [Membrane Brushes](release-history/v2.33.md#membrane-brush) *(upcoming)* - Stretch a filled surface across a stroke’s boundary with these experimental brushes
* [Darken Brush](release-history/v2.33.md#darken-brush) *(upcoming)* - Paint shadows over existing strokes with this experimental brush
* [Logitech MX Ink Integration](user-guide/logitech-mx-ink.md) - Support for Logitech MX Ink stylus

### Guides & Snapping

* [Grid and Angle Snapping](user-guide/grid-and-angle-snapping.md)
* [Straightedge Endpoint Snapping](release-history/v2.33.md#straight-edge-endpoint-snapping) *(upcoming)* - Snap a new line to the end of an existing stroke
* [Enhanced Snap Settings](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/extras-panel/snap-settings-panel.md#enhanced-snap-settings) - Snap axis toggles, snap to guides, snap selected objects
* [Guide Settings & Snapping to Guides](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/extras-panel/snap-settings-panel.md#snap-to-guides)
* [Plane Guide](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/extras-panel/guides-panel.md#plane-guide)
* [View Axis Unlocking](user-guide/world-axis-unlock.md)

### Selection & Transformation

* [Transform Panel](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/extras-panel/transform-panel.md) - Axis locks, alignment tools, and precise positioning
* [Selection/Erase Filter](user-guide/selection-erase-filter.md)
* [Full Selection Tools on Quest/Standalone VR](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/tools-panel/selection-options.md#selection-tools-on-queststandalone-vr) - "Select All" and "Invert Selection" now available
* [Erase Media Widgets](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/tools-panel/selection-options.md#erase-media-widgets) - Use the erase tool on images, videos, and 3D models
* [Snip/Join Strokes](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/tools-panel/README.md)
* [Crop Tool Plugin](release-history/v2.33.md#crop-existing-strokes) *(upcoming)* - Trim existing strokes by keeping the part inside or outside a sphere, box, capsule or plane

### Organization & File Management

* [Layers](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/extras-panel/layers-panel.md)
* [Saved Stroke Gallery](user-guide/importing-images-videos-3d-models.md) - Save and reuse selections of brush strokes
* [Merging Sketches](user-guide/merging-sketches.md)
* [Hiding Brushes with Brush Tags](user-guide/brushes/hiding-brushes-with-brush-tags.md)
* [Move selection to current layer](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/tools-panel/selection-options.md#move-selection-to-layer)
* [Windows Explorer Sketch Thumbnails](user-guide/saving-and-sharing-your-open-brush-sketches.md#organizing-your-sketches) - Browse `.tilt` files by their saved thumbnails. The Windows Steam release includes the thumbnail extension installer

### Video & Camera

* [Advanced Camera Tool](user-guide/exporting-videos/camera-tool-gifs-snapshots-video.md)
* [Camera Paths on All Headsets](user-guide/exporting-videos/camera-paths-tool.md) - Create and edit camera paths on standalone devices
* [Camera Paths by Flying or Drawing](user-guide/exporting-videos/camera-paths-tool.md#create-a-path) - Perform or draw a route and convert it to an editable path
* [360° and Depth Snapshots](user-guide/exporting-videos/camera-tool-gifs-snapshots-video.md#360-snapshot) - Capture ODS panoramas and technical depth files
* [8K ODS Panorama Rendering](user-guide/exporting-videos/360-ods-video-workflow.md#choose-the-output-resolution) - Render offline panoramas up to 8,000 pixels wide
* [Stereo Video Rendering](release-history/v2.33.md#better-video-rendering) *(upcoming)* - Render 8K × 8K stereo panoramas offline, preserve effects such as bloom in recordings, and encode video in H.264 or H.265
* [Camera Path Rendering on All Devices](release-history/v2.13.md#camera-path-rendering-on-all-devices) - Render video frames on standalone headsets
* [Render Video on Any Computer](release-history/v2.4-prismatic.md#render-video-on-any-computer) - Use ffmpeg on Mac and PC to render videos
* [Webcam Viewer](release-history/v2.4-prismatic.md#webcam-viewer) - View webcam feed while working (PC VR only)

### Sharing & Publishing

* [Publish to Viverse](release-history/v2.13.md#publish-worlds-to-viverse) - Share sketches directly to Viverse 3D worlds
* [Icosa Gallery Integration](user-guide/saving-and-sharing-your-open-brush-sketches.md#icosa-gallery-integration) - Browse and load community sketches or publish your own work
* [Portals Between Sketches](user-guide/portals.md) - Link one sketch to another Icosa Gallery sketch

### User Interface

* [XR Keyboard](user-guide/xr-keyboard.md) - Built-in virtual keyboard for naming sketches and layers
* [Multiple Language Support](release-history/v2.4-prismatic.md#multiple-language-support) - French, Spanish, German, Chinese, Japanese, Korean
* [Switching hands](user-guide/switching-hands.md)
* [Reset to "First Time"](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/the-admin-panel/settings.md#reset-to-first-time)

### Platform & Device Support

* [Support for More Headsets](user-guide/platform-and-device-support.md#supported-headsets) - Pico, Zapbox, and other OpenXR devices
* [Hand Tracking](release-history/v2.33.md#hand-tracking) *(upcoming)* - Pinch to paint, press buttons or grab objects on supported Android OpenXR headsets, including Meta Quest and XReal Aura
* [Bloom on Standalone Headsets](release-history/v2.33.md#unity-6-and-rendering-improvements) *(upcoming)* - Show the glow around bright strokes and adjust it in `Open Brush.cfg`
* [Quest 1 Support](release-history/v2.4-prismatic.md#quest-1-support-is-back) - Full selection tool support restored
* [Audio Reactive Mode for Quest](release-history/v2.4-prismatic.md#audio-reactive-mode-for-quest) - Brushes animate to imported audio
* [View-only Mode](user-guide/view-only-mode.md) - Explore sketches in VR or on a flat screen without exposing painting and editing tools
* [Dedicated Viewers and Handheld AR](release-history/v2.33.md#more-ways-to-view-sketches) *(upcoming)* - Explore sketches on Android, iOS, macOS and Windows. On supported mobile devices, walk around the artwork with the camera feed as its background
* [Monoscopic Painting Mode](user-guide/monoscopic-mode.md#monoscopic-mode) - Access painting tools on a non-VR display
* [Passthrough Mode with Room Scale](release-history/v2.4-prismatic.md#passthrough-room-scale) - Stable scene orientation relative to real space
* [Steam Frame Support](user-guide/platform-and-device-support.md#steam-frame) - Native controller input, models and Steam overlay links

### Multiplayer & Collaboration

* [Multiplayer Support](user-guide/multiplayer.md) - Up to 12 people can paint together in the same room
* [Passthrough Multiplayer](user-guide/multiplayer.md#passthrough-rooms) - Paint together over each participant's real surroundings
* [Manual Colocation](user-guide/manual-colocation.md) - Align several headsets sharing the same physical room

### Other Features & Improvements

* [LIV Support](https://www.liv.tv)
* [Oculus MRC fixes](user-guide/platform-and-device-support.md#oculus-mrc-fixes)
* [Fly Tool](user-guide/using-the-open-brush-tools-quick-tools-and-menu-panels/tools-panel/#fly-tool)
* [JSON exports include sketch metadata](user-guide/exporting-open-brush-sketches-to-other-apps/configuring-export.md#json-exports-include-sketch-metadata)
* [Precise slider control using thumb stick](user-guide/platform-and-device-support.md#precise-slider-control)

Bear in mind this gives a misleading impression of the amount of work that has been put in. There's been a ton of effort on things that don't result in user-visible features but will help ease future development. Special props to [@mikeage](https://github.com/mikeage) for the amazing automated build system.

# The Open Brush config file

The Open Brush config file can be used to tweak various options for advanced users. A blank Open Brush.cfg file will be created in the Open Brush folder on application startup if one does not exist.

Example PC path: **C:\Users\\**_\<username>_**\Documents\Open Brush\Open Brush.cfg**.

On an Oculus Quest, you can find this file in **/sdcard/Open Brush**. You can use either adb or the SideQuest file viewer to access this file. You could also sideload a text editor if you want to edit the file directly.

{% hint style="info" %}
The file must be valid json. If it's not working check to see if you've missed any commas or brackets. Using a [JSON Validator](https://jsonformatter.org/) can help if you're stuck.
{% endhint %}

Example of an empty _Open Brush.cfg:_

```
{
   "User":{
      
   },
   "Brushes":{
   
   },
   "Video":{
      
   },
   "Flags":{
      
   },
   "Export":{
      
   },
   "Sharing":{}
}
```

Sample contents of a _Open Brush.cfg_ with various fields filled in:

```
{
   "User":{
      "Author":"Tiltasaurus"
   },
   "Brushes": {
      "IncludeTags": ["classroom"]
   },
   "Video":{
      "Resolution":1280,
      "OfflineResolution":1920,
      "FPS":30,
      "OfflineFPS":60,
      "ContainerType":"mp4",
      "CameraSmoothing":0.98,
      "Encoder":"h.264",
      "SaveCameraPath":true,
      "FOV":80
   },
   "Flags":{
      "PostEffectsOnCapture":true,
      "ShowWatermark":true,
      "ShowHeadset":true,
      "ShowControllers":true,
      "SnapshotWidth":1920,
      "SnapshotHeight":1080,
      "FOV":80,
      "DisableAudio":false,
      "UnlockScale":false,
      "LargeMeshSupport":false,
      "AdvancedKeyboardShortcuts":false,
      "SkipIntro":true,
      "EnableMonoscopicMode":false,
      "DisableXrMode":false,
      "ForceViewOnly":false
   },
   "Export":{
      "ExportBinaryFbx":true,
      "ExportFbxVersion":"FBX201400",
      "ExportStrokeTimestamp":true
   },
   "Sharing":{
      "IcosaApiRoot":"https://api.icosa.gallery/v1",
      "IcosaHomePage":"https://icosa.gallery"
   }
}
```

### Valid Config file Settings

#### "User" Section

* **Author:** The name you use here will be stored in files uploaded to Icosa, Sketchfab etc.

#### "Brushes" Section

* **AddTagsToBrushes**: See [Brush Tags](brushes/hiding-brushes-with-brush-tags.md)
* **RemoveTagsFromBrushes**: See [Brush Tags](brushes/hiding-brushes-with-brush-tags.md)
* **IncludeTags**: See [Brush Tags](brushes/hiding-brushes-with-brush-tags.md)
* **ExcludeTags**: See [Brush Tags](brushes/hiding-brushes-with-brush-tags.md)

#### "Video" Section

* **Encoder**: (h.264) This setting specifies the video codec used for encoding exported videos. Currently, the only supported codec is h.264.
* **OfflineResolution**: Controls offline rendering resolution. ODS panorama widths from 640 to 8000 pixels are supported. See [Video settings](exporting-videos/video-settings-open-brush.cfg.md#offline-panorama-resolution).

#### "Flags" Section

1. **PostEffectsOnCapture:** (true | false) This setting determines whether post-processing effects will be applied to captured images or videos. When set to true, effects will be applied; when set to false, they will not.
2. **ShowWatermark**: (true | false) This setting controls the visibility of the Open Brush watermark on exported images and videos. When set to true, the watermark will be visible; when set to false, it will be hidden.
3. **ShowHeadset**: (true | false) This setting determines whether the user's VR headset will be visible in the final exported images or videos. When set to true, the headset will be shown; when set to false, it will not.
4. **UnlockScale**: (true | false) This setting allows users to scale their artwork beyond the default limits. When set to true, users can scale their artwork to larger sizes; when set to false, scaling will be limited to the default range.
5. **SnapshotWidth**: (1 - some reasonably large number) This setting controls the width (in pixels) of exported images. Users can specify a value between 1 and a reasonably large number to set the desired image width.
6. **SnapshotHeight**: (1 - some reasonably large number) This setting controls the height (in pixels) of exported images. Users can specify a value between 1 and a reasonably large number to set the desired image height.
7. **FOV**: (1 - 179) This setting determines the field of view (FOV) for the camera used during image or video capture. Users can specify a value between 1 and 179 degrees to set the desired FOV.
8. **DisableAudio**: (true | false) This setting allows users to disable audio playback within Open Brush. When set to true, audio playback will be disabled; when set to false, audio playback will function as normal.
9. **AdvancedKeyboardShortcuts**: (true | false) Enables some extra keyboard shortcuts that were previously available in [Experimental Mode](experimental-mode.md)
10. **SkipIntro**: (true | false) Skips the intro scene that appears when Open Brush finishes loading
11. **EnableMonoscopicMode**: (true | false) Enables the non-VR painting and debugging interface. See [Monoscopic Mode](monoscopic-mode.md).
12. **DisableXrMode**: (true | false) Starts Open Brush without XR. See [View-only Mode](view-only-mode.md#view-only-mode-non-xr-and-monoscopic-mode) and [Monoscopic Mode](monoscopic-mode.md).
13. **ForceViewOnly**: (true | false) Hides painting and editing tools and enables the restricted viewer interface. It works with or without XR. See [View-only Mode](view-only-mode.md).
14. **LargeMeshSupport**: (true | false) Allows Open Brush's internal and exported meshes to use 32-bit indices instead of the default smaller batches. This can avoid splitting very large meshes at the cost of higher memory use and reduced compatibility with software that only supports 16-bit mesh indices. It defaults to false.

#### "Import" Section

See [Importing Images, Videos and 3D Models](importing-images-videos-3d-models.md)

#### "Sharing" Section

1. **IcosaApiRoot:** The root URL of the Icosa-compatible API. The default is `https://api.icosa.gallery/v1`.
2. **IcosaHomePage:** The matching gallery website used for links opened by Open Brush. The default is `https://icosa.gallery`.

Most users should leave these settings out of the config file and use the defaults. Set both values only when connecting Open Brush to another compatible Icosa Gallery instance.

#### "Export" Section

See [Configuring Export](exporting-open-brush-sketches-to-other-apps/configuring-export.md#choosing-between-the-new-and-old-gltf-formats)

1. **ExportBinaryFbx**: (true | false) This setting controls whether exported FBX files will be in binary format. When set to true, binary FBX files will be exported; when set to false, ASCII FBX files will be exported.
2. **ExportFbxVersion**: (FBX201600 | FBX201400 | FBX201300 | FBX2012 | FBX201100) This setting specifies the version of the FBX file format to be used when exporting 3D models. Users can choose from FBX201600, FBX201400, FBX201300, FBX2012, or FBX201100. If not specified in the config file, the default version is FBX201400. If users experience issues importing the FBX file into older software, they may need to select an older version.
3. **ExportStrokeTimestamp:** (true | false) This will put timing information into texcoord2 for all GLB exports. Timestamps are a vec3: x,y = the earliest/latest timestamp in the stroke which contains that vertex. z = the timestamp for that vertex. This setting defaults to true but can be disabled to reduce file size.

### Adjust bloom

In v2.33 Open Brush uses Unity 6 and the Universal Render Pipeline. Bloom also works on standalone headsets. To adjust the glow around bright strokes, add a `PostProcessingFx` section to your config and restart Open Brush. If the file already has this section, edit its values in place.

```json
{
  "PostProcessingFx": {
    "BloomAmount": 0.5,
    "BloomThreshold": 1.05
  }
}
```

`BloomAmount` scales the effect from `0` (off) to `1` (full strength for the current quality level). `BloomThreshold` controls which pixels contribute. Raise it to restrict the glow to brighter highlights. Try changing one value at a time while comparing the same bright stroke against a dark backdrop.

On Quest 3 and 3S the sketch complexity warning appears at three million vertices in v2.33. For ways to reduce the cost of a sketch, see [Memory limits and brush costs](brushes/memory-limits-and-brush-costs.md).

### Setting config values from the command line

Any of the above settings in the Open Brush.cfg file can also be specified on the command line (not applicable to Quest users). The format is --Section.Setting \<value>. For example:

```
--Flags.ShowWatermark true

--Video.CameraSmoothing 0.99

--User.Author "Captain Open Brush"
```

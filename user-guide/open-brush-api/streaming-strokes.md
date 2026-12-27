# Sending and receiving strokes

A single HTTP POST can draw a complete stroke. To receive strokes as someone paints in Open Brush, register a callback instead. Neither direction needs a persistent connection.

{% hint style="info" %}
JSON and binary streaming require a build with [Open Brush PR #1262](https://github.com/icosa-foundation/open-brush/pull/1262). With Open Brush running, open [the format query](http://127.0.0.1:40074/api/v1?query.strokes.format). A response of `OBS1` means the build supports both formats. If the query is unknown, use the legacy commands.
{% endhint %}

## Draw a stroke in Open Brush

With Open Brush running on this computer, run this command in a terminal to draw a red Ink stroke on the active canvas.

```sh
curl -i http://127.0.0.1:40074/api/v1/strokes \
  -H 'Content-Type: application/json' \
  -d '{"brush":"Ink","color":[1,0,0],"size":0.5,"points":[[0,0,0],[1,0,0],[2,1,0]]}'
```

You can send this request without registering. HTTP 202 means Open Brush queued the stroke. The app resolves the brush on the main thread, so check the brush name if nothing appears. Use a brush GUID to avoid differences in display names between apps.

To send the same stroke to Blender, enable the [connector](https://github.com/icosa-foundation/openbrush-blender-connector) and [importer](https://github.com/icosa-foundation/blender-tilt-importer), start the listener and change the URL to `http://127.0.0.1:8080/`. Blender responds with HTTP 200 when it queues the stroke.

## Receive strokes from Open Brush

1. Download the [standalone Python receiver](https://github.com/icosa-foundation/openbrush-blender-connector/blob/main/examples/receive_strokes.py). Run `python3 receive_strokes.py` in its directory. It listens on port 8081 on this computer and uses only the Python standard library.
2. In a second terminal, register the receiver with Open Brush.

```sh
curl 'http://127.0.0.1:40074/api/v1?listenfor.strokes.json=http://127.0.0.1:8081/'
```

3. Finish a brush stroke. The first terminal should print its brush GUID and point count. Press Ctrl+C to stop the receiver.

The example binds to localhost. For a headset or another computer, the receiver must listen on a network interface reachable from Open Brush. Use the Open Brush device's address for the registration request and the receiver's LAN address for the callback. Review the [remote access settings](README.md) before enabling `Flags.EnableApiRemoteCalls`.

### Choose a format

Register once with a GET request to `/api/v1`. The following examples show the query part. Registering the same callback URL again replaces its previous format.

| Query | What arrives at the callback |
| --- | --- |
| `?listenfor.strokes.json=http://127.0.0.1:8081/` | One JSON object per POST |
| `?listenfor.strokes.binary=http://127.0.0.1:8081/,true` | One or more OBS1 records per POST, with gzip enabled |
| `?listenfor.strokes=http://127.0.0.1:8081/` | Separate legacy text commands over GET or form POST |

The example receiver handles JSON only. For JSON or binary, append `,true` to request gzip on bodies of at least 4096 bytes. Decompress only when the request includes `Content-Encoding: gzip`. Return a successful HTTP response promptly. Open Brush sends one request at a time to each JSON or binary listener. It can batch queued binary strokes during playback. Delivery is best effort, with a 16 MiB pending queue per listener and no automatic retries.

## JSON fields

Use `Content-Type: application/json`. Each object describes one stroke in Open Brush's left-handed, Y-up canvas coordinates. Ten units equal one metre.

| Field | Value |
| --- | --- |
| `brush` | Brush name or GUID |
| `color` | One sRGB color for the stroke, as [r,g,b] or [r,g,b,a] with components from 0 to 1. Alpha defaults to 1 |
| `size` | Positive pointer width in Open Brush units |
| `points` | At least two control points |
| `scale` | Optional positive multiplier, default 1. Width in canvas space is size × scale before pressure |
| `seed` | Optional signed 32-bit integer, default 0. Preserves randomized details such as particle rotation |
| `sequence` | Optional diagnostic counter. Receivers do not reorder or deduplicate strokes |

Use any of these point layouts.

```text
[x, y, z]
[x, y, z, pressure]
[x, y, z, qx, qy, qz, qw]
[x, y, z, qx, qy, qz, qw, pressure]
[x, y, z, qx, qy, qz, qw, pressure, time_ms]
```

The quaternion gives the pointer orientation and defaults to [0,0,0,1]. Pressure defaults to 1. Time is an unsigned 32-bit integer in milliseconds since the start of the sketch. Omitted times start at zero and advance by 16 ms per point.

## OBS1 binary layout

Use `Content-Type: application/vnd.openbrush.strokes`. Read a 56-byte header followed by the specified number of 36-byte points. Repeat until the end of the body. All numbers are little-endian with no padding.

| Byte offset | Header field |
| --- | --- |
| 0 | Four ASCII bytes `OBS1` |
| 4 | Sequence, uint32. Use 0 if unused |
| 8 | Brush GUID, 16 bytes in .NET `Guid.ToByteArray()` order, equivalent to Python `UUID.bytes_le` |
| 24 | Six float32 values in order R, G, B, A, size, scale |
| 48 | Seed, int32 |
| 52 | Point count, uint32 |

Each point contains eight float32 values in the order x, y, z, qx, qy, qz, qw, pressure, followed by a uint32 sketch timestamp. Python's `struct` formats are `<4sI16s6fiI` and `<8fI`. The receivers accept up to 16 MiB per decoded body and 4096 records per binary batch.

## Legacy commands

The existing `listenfor.strokes` callback gets `brush.type`, `brush.size.set`, `brush.size.absolute`, `color.set.rgb` and `draw.stroke` in that order on updated builds. Prefer the absolute width when available. It includes canvas scale. Older builds can omit it, so clear any previous width when `brush.size.set` arrives.

Legacy `draw.stroke` uses Euler angles in degrees. The new POST formats use quaternions. Preserve size and scale separately when possible because particle spacing can depend on scale even when the width is identical.

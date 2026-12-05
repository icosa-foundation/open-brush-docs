# Feature: Brush Editing

#### Status: Buggy (especially the Quest version) but powerful and worth trying

## Download

Build from **11 November 2026**. Downloads expire after 90 days. Check the [build history](https://github.com/icosa-foundation/open-brush/actions/workflows/build.yml?query=branch%3Afeatures%2Fbrush-editing) for newer builds; see [download help](README.md#expired-downloads) if a link has expired.

* [Meta Quest](https://nightly.link/icosa-foundation/open-brush/actions/runs/42995201291/Android%20Meta%20Quest.zip)
* [Windows PC VR (OpenXR)](https://nightly.link/icosa-foundation/open-brush/actions/runs/42995201291/Windows%20OpenXR.zip) (Rift, Quest via Link, Vive, Index, Pimax and other OpenXR headsets)
* [Pico and other Android OpenXR headsets](https://nightly.link/icosa-foundation/open-brush/actions/runs/42995201291/Android%20OpenXR.zip)
* [Other Builds](https://nightly.link/icosa-foundation/open-brush/actions/runs/42995201291)
* [Code](https://github.com/icosa-foundation/open-brush/tree/features/brush-editing)

### What does it do?

It's an attempt to provide a runtime UI for Tim Aidley's "User Brushes" feature:

See:

* [https://docs.google.com/document/d/1tEGN6OjAI7DSIeqWwfdPOAH_APv-33cOEwz_gDdVVe8/edit](https://docs.google.com/document/d/1tEGN6OjAI7DSIeqWwfdPOAH_APv-33cOEwz_gDdVVe8/edit)
* [https://github.com/TimAidley/open-brush/blob/features/simple-brushes/Docs/UserBrushes.md](https://github.com/TimAidley/open-brush/blob/features/simple-brushes/Docs/UserBrushes.md)

Currently it:

1. Allows you to create a new user brush by duplicating an built-in brush
2. It exposes shader parameters as sliders and shows a preview stroke changing in realtime as you adjust the sliders

### What's it good for?

Making your own crazy brushes!

### How do I install it?

Download a build for your headset from the link above and unzip it. You can run the Windows exe directly. To install the Quest apk use SideQuest: [https://uploadvr.com/sideloading-quest-how-to/](https://uploadvr.com/sideloading-quest-how-to/)

### How do I use it?

There's a new button on the Experimental Features panel that opens the Brush Editing panel. Select a brush and then click the button to create an editable duplicate. (at the moment you have to scroll to the end of the Brushes panel to select the new brush but this should happen automatically)

### Known Issues

Lots. It's an early proof of concept

## How do I get help

Come over to the [Open Brush Discord](https://discord.openbrush.app) and chat to me ( @andybak#5425 ). I'm on UK time (currently UTC+1) but I check in fairly regularly.

### Can I see it in action?

I made a quick video showing an early stage example:

{% embed url="https://www.youtube.com/watch?v=BWCpKSLiWKE" %}

{% embed url="https://www.youtube.com/watch?time_continue=7&v=G3LN3OEPqKQ&feature=emb_logo" %}


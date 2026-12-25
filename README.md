# Lantern Bay

Two passengers watch a paper whale rise over the rooftops. Turn around and the arches of a viaduct come into view.

![An amber whale lantern floats above a fishing boat and passes the moon over a hill town.](preview.gif)

[Download the offline viewer](https://github.com/Haihe2026/iris-360-lantern-bay/archive/refs/heads/main.zip) · [Watch the 8-second film](demo.mp4) · [简体中文](README.zh-CN.md)

### Take a look behind you

1. Unzip the folder and open **index.html** in a recent browser. Everything runs locally, without a build, account or API key.
2. Press **Play** to follow the whale. Pause, then drag or focus the picture and use the arrow keys. Press **Level view** to bring the horizon to the middle.
3. Press **Turn 180°** at departure. Look along the lights on the viaduct. The center arch crosses the join between the far edges of the flat map. Pan through it to check whether the railing lines up.
4. Facing the whale, turn left for the windmills or right for the peaks and the square sails. Play keeps your chosen angle relative to the camera move. **Departure** resets the shot. **Flight** jumps to the ending.

The [film](demo.mp4) records a single camera path at 1280 × 720 and 24 fps. It is silent. The [full panorama](example.png) is the opening sphere, flattened to a 4096 × 2048 PNG. The GIF above is a smaller preview.

### Try your own panorama

Open **Open your own panorama** and choose a full 2:1 equirectangular PNG, JPEG or WebP you have rights to use. Try **example.png** first. The viewer fits it to a 4096 × 2048 working canvas and plays a pan across the still. Choose **Departure** or **Flight** to return to the animated bay. No file is uploaded.

**Save view** makes a 1280 × 720 perspective PNG. **Save 360°** saves the entire 2:1 map of the current frame as a PNG, independent of where you are looking. Open the map in a viewer that supports equirectangular images and select that projection manually if needed. Close other tabs on memory-constrained devices. Playback uses a smaller viewport than export.

### Make a comparison

Save [Departure](before.png) and [Flight](after.png). In [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=lantern_bay&utm_campaign=before-after-studio&utm_content=before-after-studio), pick the two files, select **Side by side** and fit the full frames. Export a comparison PNG. Use the roof of the bell tower to judge how far the whale climbed. The web tool arranges stills. The offline viewer draws the animation and handles spherical projection.

[Write a new panorama brief](prompts.md) · [Explore more original motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

### How the picture works

The code draws the harbor in longitude and latitude, then redraws the lanterns, boat, sails of the windmills and glints for each frame. Every screen pixel casts a ray through a virtual camera. Longitude wraps around the map, latitude runs from the sky to the water, and four neighboring pixels determine the color. The camera rotates about a fixed point. A single panorama contains no extra views from behind objects.

### Model context and license

[iris-360 Dev model card](https://huggingface.co/speridlabs/iris-360) · [Sperid Labs license](https://huggingface.co/speridlabs/iris-360/blob/main/LICENSE.md)

The publication of iris-360 Dev inspired this exercise in framing an entire sphere. Sperid Labs describes a model for creating 360° panoramas from text or photographs and provides its weights under a separate noncommercial license. We drew this scene in JavaScript. No inference was run, and no model code, weights or third-party artwork are bundled. The [MIT license](LICENSE) covers this repository's original code, illustrations, film and text.

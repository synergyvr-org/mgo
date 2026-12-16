+++
title = 'Community Shaders (CSX)'
weight = 30
hidden = true
+++

Mad God's Overhaul uses {{< nexus 166950 >}}Community Shaders Expanded (CSX){{< /nexus >}} for the advanced graphical features behind its dramatic visuals. CSX is Troned's version of Community Shaders. You may remember it as the Unofficial Fork or the Particle Lights Fork. This is the same project under a different name, but a whole lot has changed, including the entire user interface.

Shaders used to require a (_very_) long compile before you could play, but MGO now includes a ready-made shader cache, so that wait is gone. You can tune your settings at any time from the in-game CSX settings overlay, though certain changes may prompt CSX to recompile shaders the next time you launch.

Press <kbd>END</kbd> on the keyboard (physical or virtual) while Skyrim VR is running to open the CSX settings panel.

{{< caption name="csx-settings" type="webp" no-retina="true" >}}
Press <kbd>END</kbd> on your keyboard to open the CSX settings overlay.
{{< /caption >}}

You can make a variety of adjustments from this settings overlay, but the _Performance_, _Balanced_, and _Quality_ presets in MGO represent a reasonable combination of options for most players. Feel free to read documentation, Nexus posts, Discord posts, etc. and tweak to your heart's content. Fair warning though: with everything cranked up, CSX can make even the mightiest machine howl in pain (figuratively speaking).

## Navigating the overlay

Most pages open on an **Overview** tab with numbered cards. Click a card (or the matching tab above it) to get to its settings.

Above the divider in the sidebar, you'll find settings that aren't tied to any specific shader.

**Settings** covers the overlay itself. You can change which features load at startup, where the menu floats in your headset, how your controllers work with it, keyboard shortcuts, themes, and fonts.

{{< aside type="btw" title="How to point" >}}
Under {{< btn-inline >}}Settings → VR Controls{{< /btn-inline >}}, you can choose between pointing at options with your controllers (**Wand pointing**, if you're an intellectual) or moving the cursor with your thumbstick (**Thumbstick cursor**, if you're a monster).

Regardless, the trigger is a left click, the grip is a right click, and the thumbsticks scroll.
{{< /aside >}}

**Visuals** adjusts lighting, atmosphere, and more. ([More on that below](#visuals).)

**Performance** has the aforementioned presets, live CPU and GPU timings, and tools for measuring what each feature costs, should you wish to start toggling things by hand.

**Dev Tools** is what it sounds like, and you should probably leave it alone.

**Screenshot** captures stills from the headset view or the desktop mirror. CSX offers quite a few options for exactly what gets captured, and you can set your own hotkey. (It's <kbd>PrintScreen</kbd> by default.)

---

**Features** groups every individual shader feature by category (Display, Utility, Characters, Foliage, Lighting, etc.). Display also holds the **Upscaling** and **VR** options.

### Shortcuts

These are the default keys. You can rebind most of them under {{< btn-inline >}}Settings → Bindings{{< /btn-inline >}}.

* <kbd>END</kbd> opens and closes the overlay.
* <kbd>Numpad *</kbd> switches CSX's shaders off and on, which makes for a quick before-and-after comparison.
* <kbd>F10</kbd> toggles the performance overlay.
* <kbd>PrintScreen</kbd> takes a screenshot. (You can change the key on the **Screenshot** page.)
* <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>END</kbd> resets the menu, should it wander off somewhere unhelpful.

There are no controller shortcuts out of the box, but you can record your own. Under {{< btn-inline >}}Settings → VR Controls{{< /btn-inline >}}, expand **Combo Settings**, pick an action (opening or closing the menu, showing or hiding the performance overlay, or, if available, toggling neural rendering), and click **Record Selected Combo**.

{{< aside type="alert" title="Upscale in one place, not both" >}}
Both CSX and [OpenComposite Unleashed (OCU)](/performance/open-composite) can handle upscaling, and you don't want them both doing it at once. Enable it in CSX, and leave it off in OCU.
{{< /aside >}}

## But wait! There's more!

CSX keeps growing. Three of its newer features are especially noteworthy.

### Render scale

Render scale puts Skyrim's dynamic rendering engine to work, doing the GPU's heavy work at a reduced resolution before submitting the final image to your HMD at full resolution. It's hot-switchable in game, so you can change it without restarting. You'll find it with the rest of the upscaler options, under {{< btn-inline >}}Display → Upscaling → Mode{{< /btn-inline >}}.

### Visuals

Are dungeons so dark that you can't see your own hands? Or are taverns blown out to pure white? **Visuals** (you may remember an earlier version labeled Adaptive Brightness) balances lighting, atmosphere, and bloom by weather, location, and time of day.

{{< caption name="csx-visuals" type="webp" no-retina="true" >}}
The Visuals section lets you make some dramatic changes quickly and easily.
{{< /caption >}}

Its tabs range from general to specific:

* **Global** settings apply all over: lighting, color, bloom, water, and depth of field.
* **Profiles** refines that look for times of day and types of location.
* **Weather** adjusts the outdoors by weather category, or by individual weather condition.
* **Locations** makes precise changes for individual places. (Not just dungeons, but _this_ dungeon.)
* **Presets** lets you select, import, or export a complete set of Visuals settings.

### Performance Tuning

No more trial and error! Performance Tuning measures the real, in-game impact of every performance-relevant CSX option from a single panel. It compares what's currently enabled against the same feature switched off and shows you the difference in frame rate and in CPU and GPU frame times, so you can see exactly what, say, SSGI (or anything else) is costing you. Once you've figured out what feels right, save it to your CSX user settings.

{{< caption name="csx-performance" type="webp" no-retina="true" >}}
Performance Tuning shares the Performance section with presets, profiling, and the overlay settings.
{{< /caption >}}

{{< aside type="btw" title="Neural Rendering" >}}
You'll also find **Neural Rendering** (the tech shown off in DLSS 5) under Display, probably flagged with a "Missing DLL" warning. It needs an extra NVIDIA component that MGO doesn't install.
{{< /aside >}}

Remember to save your settings! (Thankfully, there's now a _far_ more prominent button for it.)

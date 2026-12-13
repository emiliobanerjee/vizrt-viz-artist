<h1 align="center">Vizrt Viz Artist - Real-Time 3D Broadcast Graphics Design on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>Vizrt Viz Artist - broadcast graphics, real-time 3D, scene design, template building, playout rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vizrt Viz Artist on Windows, reference page banner" width="100%"></p>

<h2 align="center">Run the Setup</h2>

<p align="center">
  <a href="https://emiliobanerjee.github.io/vizrt-viz-artist/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Vizrt Viz Artist

Vizrt Viz Artist is the Windows scene design and real-time rendering application at the center of the Vizrt graphics pipeline. Designers build 3D scenes, templates, and transitions here, then hand them to Viz Engine and Viz Trio for live playout.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2) |
| CPU | Quad-core Intel i5 or Ryzen 5 | 8-core Intel i7 / i9 or Ryzen 7 |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11 GPU, 4 GB VRAM | Workstation GPU, 8 GB VRAM or more |
| Storage | 20 GB free SSD space | 100 GB SSD for scene and media assets |
| Viz Engine | Viz Engine 5 running on localhost or network | Licensed Viz Engine 5 with matching renderer |

## Recipes

### Recipe 1: Build a lower third from primitives

Create a simple name strap scene you can later convert into a template.

1. In the Scene Tree, right-click Container and add a new Group named "LowerThird".
2. Add a Rectangle primitive, scale it to 1920x200, and position it at Y = -300.
3. Add a Text object, set the font to your station typeface, and type placeholder text.
4. Parent the Text under the Group and save the scene as a .viz file.

**Gotcha:** Text objects use their own font mapping, so a typeface missing from the Viz Artist fonts folder falls back silently.

### Recipe 2: Import an Illustrator logo and convert it

Bring vector artwork into a scene as editable geometry.
​
1. Go to File > Import and select the .ai file exported from Illustrator.
2. In the import dialog, enable path conversion and set the tesselation tolerance.
3. Once imported, open the resulting object and check the geometry in the built-in editor.
4. Reduce bezier subdivision if the shape has excess polygons.

**Gotcha:** Very dense Illustrator paths explode polygon count, so simplify artwork before import rather than after.

### Recipe 3: Keyframe a scene with the animation editor

Animate an object in and out using the built-in keyframe system.

1. Select the Group, open the Animation Editor, and place the playhead at frame 0.
2. Click the key icon on the transformation you want to animate, then set the start value.
3. Move the playhead to frame 25, change the value, and confirm the new key.
4. Open the key interpolation menu and set ease-in for the first key.

**Gotcha:** Keyframes attach to the selected object, so animating the wrong hierarchy level will not move the child objects.

### Recipe 4: Expose a text field as a control

Turn a hardcoded text object into a template field a journalist can override.

1. Select the Text object and open the Control Editor.
2. Add a new Text control, name it "Headline", and link it to the Text field property.
3. Set the control's default value and mark it as exposed.
4. Save the scene and open it in Viz Trio to verify the field appears.

**Gotcha:** Control names with spaces or special characters can break the bindings in playout, so use plain identifiers.

### Recipe 5: Publish a scene to a Viz Engine

Send a finished scene to a render engine for live verification.

1. Confirm the target Viz Engine is running and reachable under the Engine properties.
2. Open the scene and choose Publish from the scene menu.
3. Enter the engine hostname and select the scene directory.
4. Load the scene on the engine and check the Render Output preview.

**Gotcha:** The scene folder on the engine must match the configured path, or publish reports success while the scene cannot be found.

### Recipe 6: Profile performance with the render stats overlay

Find out why a scene drops frames before it goes on air.

1. Enable the render statistics overlay from the View menu.
2. Play the scene in the render preview and watch the frame time and draw call counters.
3. Remove or instance duplicate geometry and recheck the counters.
4. Reduce texture resolution on the largest maps and compare again.

**Gotcha:** Scene performance on a design workstation differs from the playout machine, so always validate on the target hardware.

## FAQ

### How do scene files move between Viz Artist installations?

Scenes are stored as .viz files inside a scene directory. Copy the whole directory, including referenced media, and keep the folder structure identical on the target machine.

### Can I reuse one scene across multiple Viz Engines?

Yes. Publish the same scene to each engine and verify the engine-side scene path matches. Template fields stay the same across engines.

### What happens to a control when the linked object is deleted?

The control remains in the Control Editor but becomes orphaned. It still appears in templates until you delete it manually.

### Does Viz Artist need a running Viz Engine to preview a scene?

A local engine is recommended for accurate rendering. Some editing works offline, but light, texture, and font behavior only matches live output when an engine is attached.

## Notes

Viz Artist, Viz Engine, and Viz Trio are trademarks of Vizrt Group. This page describes workflows for the Windows version of the software. Features and dialog names may differ between major releases.

<!-- m:f66fdfb85f -->

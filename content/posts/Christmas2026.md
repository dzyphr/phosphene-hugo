+++
title = '❄️🎄🎁 Merry Christmas! 🎄🎁❄️'
date = 2026-12-24T01:00:52-06:00
draft = false
type="post"
tags = ["Vulkan", "2D", "Graphics", "Holiday", "Christmas", "Demo", "Visuals"]
+++

{{< phosphene-presents title="Christmas Demo 2026" >}}

# Interactive 2D Vulkan-Powered Visuals

## Made from scratch in C++

{{< clip src="/media/festive_web.mp4" poster="/media/festive_poster.jpg" full="/media/festive_cut.mp4"  caption="Christmas colors + snowfall 2D renderer demo, mouse position controls the wind and pushes the snow to one side or the other. This is a screen recording, an interactive signed binary version is available for you to try.">}}

[Try it](#try-it-out)


Over the past few months we have been crafting an ideal 2D renderer using Vulkan and C++ to power it.

It is written from scratch, meaning there's no "engine" underneath this, just a bunch of C++ code and some shaders.

There is a lot more organizing, formatting, and features that need to be done, and plans are to release a GPL3.0 licensed FOSS version of it once the codebase is more polished.

For now here are some demo visuals: Christmas colored boxes + snow, just the snow, and random/trippy colored boxes.

These demonstrate the major features that have been built so far.


### Why DIY?

Building this renderer from scratch means we get 100% control and responsibility over the performance, which is very important for the "end-state vision" of this project.

It also means we understand the entire rendering pipeline clearly and can maintain it easily.

Every time the decision is made to hand off work to other projects, that generally comes with handing off understanding about how the code is functioning which makes optimizations and new features difficult to design.

### Vulkan is "Setup-Intensive"

In order to get a simple triangle on the screen you have to write hundreds to thousands of lines of C++ code.

That's why we chose to spend most of the development time organizing each step of the rendering process into orderly files and functions.

From there, creating actual animations like these demos becomes a lot simpler. The animations don't need to directly interact with Vulkan whatsoever. 

Instead they talk to the rendering loop, and the Vulkan underneath is tuned to our exact specifications because of the extensive interface it exposes.

### Snowflakes code example
---

```cpp
inline void updateSnowFlakes(
        std::vector<SnowFlake>& snowFlakes,
        float dt, float wind,
        float worldW, float worldH
) {
    for (SnowFlake& f : snowFlakes) {
        f.y += f.fallSpeed * dt;
        f.x += wind * (f.fallSpeed / 200.0f) * dt;
        f.y = std::fmod(f.y, worldH);
        f.x = std::fmod(f.x, worldW);
        if (f.x < 0.0f) f.x += worldW;
    }
}
```
`updateSnowFlakes` takes a vector of every snowflake that will be rendered, the renderer's `delta time`, a `wind` value, and the width and height of the rendered world as arguments.

Then it iterates through each snowflake and updates their "physics" values with each frame. `main.cpp` passes in a wind strength value determined by the mouse's horizontal position through the `wind` parameter which makes the snowflakes' wind path change direction according to where the mouse is on the screen.

---

### Quad Batching

Every single square is drawn with a single call into a single buffer. This limits the overhead on the CPU and allows the GPU to freely do its rendering task without interruption from above.

A stress test showed the ability to render 100,000 squares at ~600fps with no tuning or over overclocking on our reference model `RX 6800 XT` GPU.

### Panning and culling
We implemented `culling` to prevent the CPU from building anything offscreen that won't be visible to the camera.

This prevents CPU overhead from slowing down rendering, and allows us to render many more squares per scene with high performance.

We added `WASD` panning and `IO` zoom controls for smooth navigation. You can also use the mouse and scroll wheel but it's less smooth. The culling functions regardless of which navigation method you choose.

### Try it out

**REQUIREMENTS**
- 64-bit Linux with glibc 2.38 or newer
- (Ubuntu 24.04+, Linux Mint 22+, Fedora 39+, Devuan 6+, Debian 13+, Arch)
- GPU with Vulkan 1.3 drivers
- On older systems it fails to start with "GLIBC_2.38 not found".



First download the `.tar.gz` file: [phosphene-christmas-2026-linux-x86_64.tar.gz](https://phosphene.xyz/releases/phosphene-christmas-2026/phosphene-christmas-2026-linux-x86_64.tar.gz)

Then download the [SHA256SUMS](https://phosphene.xyz/releases/phosphene-christmas-2026/SHA256SUMS) and [SHA256SUMS.asc](https://phosphene.xyz/releases/phosphene-christmas-2026/SHA256SUMS.asc)

If you haven't already, download the watercraft / phosphene.xyz gpg signing key: [watercraft-public.asc](https://phosphene.xyz/gpg-keys/watercraft-public.asc)

Also import it if you haven't yet.
```sh
gpg --import watercraft-public.asc
```

**Verify** the SHASUMS and signature:
```sh
sha256sum -c SHA256SUMS && gpg --verify SHA256SUMS.asc
```
You should see `OK` and `Good signature`.

GPG Fingerprint: `34B3 6BB5 8C63 B830 960F  B1A7 E872 80B3 8622 767C`


If so open it like this:
```sh
tar xzf phosphene-christmas-2026-linux-x86_64.tar.gz #un-tar
cd phosphene-christmas-2026 # go to the demo directory
```
Then run the demo:
```sh
./phosphene-christmas-demo-2026
```
SCENE SWITCHING

|Keybind|       Scene|
|---|---|
| 1| Trippy colored boxes demo|
| 2|       Snow fall and mouse directed wind demo|
|3| Christmas colored boxes + snow fall combined demo|

CONTROLS / NAVIGATION
|Keybind|       Control / Movement|
|---|---|
|W|                       Pan / Move Upwards|
|A|                       Pan / Move Left|
|S|                       Pan / Move Downwards|
|D|                       Pan / Move Right|
|I|                       Zoom In|
|O|                       Zoom Out|
|left-click + drag|       Pan / Move with mouse|
|scroll up|               Zoom In|
|scroll down|             Zoom Out|
|Mouse horizontal position|                Controls wind direction in snow scenes|
|C|                       Toggle camera clamp to world|
|F11|                     Fullscreen|
|ESC|                     Exit|



### Upcoming Milestones

- New Year's Fireworks + some more demos
- textures and more shader tools
- visual generation scripting language
- 2D game engine and 2D visual engine split planned
    - the project will split the core rendering features into purpose built tools
    - one tool for making games and another one for generating visuals, with the same backend
- minimal, effective, optional, "engine-level" GUI and UX improvements for non-developers
- FOSS source code release
    - the codebase should be polished before release in case others want to lean on it
    - GPL3.0 license planned
    - continued signed binary releases for tools and future demos



+++
title = 'Happy New Years 2027!'
date = 2026-12-31T19:39:01-06:00
draft = true
type = "post"
tags = ["Vulkan", "2D", "Graphics", "Holiday", "NewYear's", "Demo", "Visuals", "C++"]
fireworksBackground = true
+++


{{< phosphene-presents title="New Year's 2027 Vulkan Demo" >}}

# Interactive 2D Visuals

## Made from scratch in C++

{{< clip src="/media/fireworks_web.mp4" poster="/media/fireworks_poster.jpg" full="/media/fireworks_cut.mp4"  caption="New Year's 2027 Fireworks 2D renderer demo, move around with WASD, zoom in and out with I and O, shoot 2027 shaped fireworks with N, shoot other fireworks with right click. This is a screen recording, an interactive signed binary version is available for you to try.">}}

[Try it](#try-it-out)

### Fireworks code example
```cpp
inline void updateFireworks(Fireworks& fw, float dt, float minX, float maxX, float minY, float maxY) {
    ...
    for ( size_t i = 0; i < fw.sparks.size(); ) {
        Spark& s = fw.sparks[i];
        if (s.splits > 0 && s.life < 0.5f * s.maxLife) {        
            float bx = s.x, by = s.y, bvx = s.vx, bvy = s.vy; 
            RGB c = s.color; 
            int next = s.splits - 1;
            s = fw.sparks.back(); fw.sparks.pop_back();
            miniBurst(fw, bx, by, bvx, bvy, c, next);
            continue;
        }
        if (!s.rocket) {
            float drag = std::exp(-s.drag * dt);
            s.vx *= drag;
            s.vy *= drag;
        }
        s.vy += GRAVITY * s.gravityScale * dt;
        s.x += s.vx * dt;
        s.y += s.vy * dt;
        s.life -= dt;
        if (s.rocket && s.vy >= 0.0f) {
            float bx = s.x, by = s.y;
            s = fw.sparks.back();
            fw.sparks.pop_back();
            burst(fw, bx, by);
            continue;
        }
        if (s.life <= 0.0f) {
            s = fw.sparks.back();
            fw.sparks.pop_back();
            continue;
        }
        ++i;
    }
}
```

- **Removing sparks without shifting:**

    - When a spark dies, the last spark in the array replaces it and the array shrinks by one.
    - Draw order doesn't matter for sparks, so each removal costs the same whether there are ten sparks or ten thousand.

- **Copy before spawning:**

    - The rocket burst and the fractal split both copy what they need from the spark before creating new ones.
    - Adding sparks can move the vector in memory, so reading `s` afterward could read freed memory. Copying first avoids that.

- **Drag with `exp(-drag * dt)`:**

    - At any frame rate, sparks slow down by the same amount per second.
    - Rockets skip drag, so they reach their peak cleanly.

- **Fractal bursts from a counter:** each spark carries `splits`.

    - Halfway through its life, a spark bursts into smaller sparks with one fewer split.
    - The smaller sparks inherit part of their parent's velocity.
    - Each generation falls along the previous generation's arc instead of starting from a standstill.



### Try it out

**REQUIREMENTS**
- 64-bit Linux with glibc 2.38 or newer
- (Ubuntu 24.04+, Linux Mint 22+, Fedora 39+, Devuan 6+, Debian 13+, Arch)
- GPU with Vulkan 1.3 drivers
- On older systems it fails to start with "GLIBC_2.38 not found".



First download the `.tar.gz` file: [phosphene-newyears-2027-linux-x86_64.tar.gz](https://phosphene.xyz/releases/phosphene-newyears-2027/phosphene-newyears-2027-linux-x86_64.tar.gz)

Then download the [SHA256SUMS](https://phosphene.xyz/releases/phosphene-newyears-2027/SHA256SUMS) and [SHA256SUMS.asc](https://phosphene.xyz/releases/phosphene-newyears-2027/SHA256SUMS.asc)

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
tar xzf phosphene-newyears-2027-linux-x86_64.tar.gz #un-tar
cd phosphene-newyears-2027 # go to the demo directory
```
Then run the demo:
```sh
./phosphene-newyears-2027-demo
```
SCENE SWITCHING

|Keybind|       Scene|
|---|---|
| 1| Trippy colored boxes demo|
| 2|       Snow fall and mouse directed wind demo|
|3| Christmas colored boxes + snow fall combined demo|
|4| New Years 2027 Fireworks demo|

CONTROLS / NAVIGATION
|Keybind|       Control / Movement|
|---|---|
|W|                       Pan / Move Upwards|
|A|                       Pan / Move Left|
|S|                       Pan / Move Downwards|
|D|                       Pan / Move Right|
|I|                       Zoom In|
|O|                       Zoom Out|
| N|                       2027 New Year's Fireworks only: shoots a "2027" shaped text firework|
|right-click + hold|        2027 New Year's Fireworks only: shoots fireworks automatically at fixed rate|
|right-click|             2027 New Year's Fireworks only: shoots fireworks every click|
|left-click + drag|       Pan / Move with mouse|
|scroll up|               Zoom In|
|scroll down|             Zoom Out|
|Mouse horizontal position|                Controls wind direction in snow scenes|
|C|                       Toggle camera clamp to world|
|F11|                     Fullscreen|
|ESC|                     Exit|



### Upcoming Milestones

- some more demos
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



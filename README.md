# Wind the Owl

There is an old English tale: walk round and round an owl, and she will follow you with her eyes until she winds up her own neck. Our owl is made of wood, and she enjoys it.

Play it in the browser: https://zochyyy-sketch.github.io/wind-the-owl/

Drag, tap or use the arrow keys to walk around her. One lap and her neck clicks. Two laps and she lights the lamp. Three laps and she hangs the moon. If you do nothing, it plays by itself in about one minute.

It also has a headset mode (WebXR). The village stands in front of you at real size, and you walk around the owl on your own feet. So far this mode was tested only in an emulator, not in a real headset.

**How it works.** A 3D generator gives you a statue: one solid lump, no bones. While the page loads, it measures the mesh slice by slice, takes the narrowest place between two thicker ones, cuts it finely and winds it like a spring. Press "Watch it find her neck" to run the search yourself, on the owl, the goose, a giraffe and a platypus. The platypus has no such neck and is refused. The search is ordinary arithmetic, not AI.

By Ladislav Palocsányi, Slovakia. Code, design and sounds were made with Claude Code, an AI by Anthropic. The owl, the goose, the giraffe, the platypus and the moon were created with [Meshy](https://www.meshy.ai), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and changed by us: converted, fewer triangles, the owl, the goose and the moon coloured, the necks of the owl, the goose and the giraffe wound by our code. The page runs on three.js (MIT). Full licences and credits: [licenses/index.txt](https://zochyyy-sketch.github.io/wind-the-owl/licenses/index.txt).

This repository holds the built page, ready to run from any web server.

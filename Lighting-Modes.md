#### Lighting Styles
The Standard NextGenSprites shaders come in 3 lighting styles: **Multi**, **Single** and **Unlit**.

|        |   Ambient   | Directional |  Point/Spot |
|:------:|:-----------:|:-----------:|:-----------:|
|  Multi | ✔Per-Vertex | ✔Per-Vertex | ✔Per-Vertex |
| Single | ✔Per-Vertex | ✔Per-Vertex |      ✘      |
|  Unlit |      ✘      |      ✘      |      ✘      |

#### Multi
![](https://github.com/rubit0/NextGenSprites/raw/master/wiki-assets/img/ngs_litstyle_multi.png)

Multi Lit Sprites are lit by Ambient, Directional Lights and Point/Spot Lights.\\
Point and Spot Lights are rendered per-pixel which can be costly on low-end device - try to restrict yourself on less than two Point Lights.\\
Furthermore, on mobile devices you should consider that even though upper-middle and high-end class mobile chipsets may handle your Point Lights quite comfortably, a high workload on the CPU and GPU will drain the battery life faster which leads in a poor user experience(and a potentially bad Marketplate rating).

#### Single 
![](https://github.com/rubit0/NextGenSprites/raw/master/wiki-assets/img/ngs_litstyle_single.png)

Single Lit Sprites receive lighting from Ambient and Directional Lights and are rendered much faster than Multi Lit Sprites.

#### Unlit 
![](https://github.com/rubit0/NextGenSprites/raw/master/wiki-assets/img/ngs_litstyle_unlit.png)

Unlit Sprites do not care about lighting and therefore only have the [and [[shaders:feature:dissolve|Dissolve]([shaders:feature:reflection|Reflection]])] feature.
# 乱世群雄 — Warlords of the Late Han

A Three Kingdoms grand-strategy game that runs entirely in one HTML page. No build step, no server, no dependencies.

**[▶ Play it](https://ivephoton.github.io/three-kingdoms-warlords/)**

![The campaign map](art/map-terrain.webp)

## What it is

You take one of the warlords of the late Han and try to unite all 40 cities. Every month each of your officers can carry out one order — develop the city, raise troops, seek out hidden talent, or march on a neighbour. The other warlords are doing the same to each other, and to you.

## Scenarios

| | | |
|---|---|---|
| **群雄割据** Warlords Rise | 194 AD | 16 warlords, a shattered empire. Cao Cao holds two cities, Lü Bu is loose in Jinyang, and Zhuge Liang is still a young man nobody has heard of. |
| **赤壁之战** Red Cliffs | 208 AD | Cao Cao holds 20 cities and 48,000 troops at Jiangling. Liu Bei has one city. Sun Quan must choose between surrender and war. |

## How it plays

- **Officers** — 105 of them, rated 統 leadership / 武 might / 智 intellect / 政 politics. Famous figures start unaffiliated and must be found by searching the right city.
- **Economy** — each city keeps its own gold and grain. Commerce pays monthly, the harvest comes in each July, and armies that outrun their grain desert.
- **Battle** — up to three officers per side, twelve rounds, six tactics: 突击 charge, 齐射 volley, 火计 fire attack, 坚守 hold, 单挑 duel, 撤退 retreat. Fire attacks turn on the intellect gap between commanders; duels on the gap between champions.
- **River war** — the seven Yangtze cities punish armies with no fleet: lower training, and far more dangerous enemy fire attacks. This is how Cao Cao's fleet burned at Red Cliffs.
- **Terrain** — the battle backdrop follows the ground you are fighting over, and roads are routed with A* across a cost map derived from the terrain, so they follow valleys instead of cutting over ridges.

Chinese, English and bilingual interfaces, switchable at any time from the header.

## The artwork

Every image was generated locally with [ComfyUI](https://github.com/comfyanonymous/ComfyUI) using **Qwen-Image 2512** plus the 4-step Lightning LoRA, on a single RTX 4080.

| | count | notes |
|---|---|---|
| Officer portraits | 105 | prompted from each figure's description in the novel — Guan Yu's beard and ruddy face, Xiahou Dun's eyepatch, Zhou Tai's scars, Gan Ning's belt bells, Pang Tong's plainness |
| City vignettes | 40 | one per city, each matched to its real setting — Wuwei's desert garrison, Xiangyang's broad moat, Wu's canals, Jianning's southern stockade |
| Battle backdrops | 7 | plain, mountain, river, siege, winter steppe, mountain pass, night camp |
| Title art + map | 3 | key art, photoreal relief terrain, ocean |

Total, after conversion to WebP: about 4 MB.

## Running it

Clone and open `index.html`. That is the whole thing.

```
git clone https://github.com/ivephoton/three-kingdoms-warlords
cd three-kingdoms-warlords
open index.html          # or: python3 -m http.server 8000
```

Progress autosaves to `localStorage` at the start of each month.

## Credits

Game design and code written with [Claude](https://claude.ai). Artwork generated with Qwen-Image 2512 in ComfyUI. The historical and literary detail comes from the *Records of the Three Kingdoms* and *Romance of the Three Kingdoms*; all artwork here is original.

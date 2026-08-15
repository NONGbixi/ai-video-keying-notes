# 03 flood-fill 连通性抠图（精华篇）

> 来源：2026-08-14 成长树透明化探索（`key_frames_v3.py`）
> 用途：解决"**前景和背景颜色重叠**"的抠图难题——前两篇都做不了。

## 这段代码解决什么问题

成长树要透明化时发现：树干是米白色、背景也是浅白色，**颜色距离只有 10~70**。
用颜色距离（01 篇）会把树干浅色部分误抠掉；用 excess（02 篇）又因为"树本身是绿的"没法用绿幕判据。

核心洞察：**颜色只能做"种子"，最终归属由空间连通性决定**。

- 背景 flood：从画面四角灌入，只淹没"颜色接近背景"的像素 → 得到背景连通区；
- 树体种子扩展：颜色"明显像树"的深色像素作种子，在非背景区里连通扩展 → 得到完整树体；
- 树干里的浅色像素**被树体包围、不与背景连通** → 天然保留。

```
背景从四角灌入（只经过低距离像素）
   ┌──────────────────────┐
   │  ██████████ 背景淹没区 │
   │  ██  ████  ██         │
   │  ██  树冠  ██  ← 树体挡住洪水
   │  ██  ████  ██         │
   │    ████████           │
   │    ██(浅色树干)██     │ ← 被包围，不被淹没 → 保留
   └──────────────────────┘
```

## 代码 + 逐行注释

```python
import numpy as np
from PIL import Image, ImageFilter

W, H = 720, 1280
FILL_THRESH = 30    # 背景 flood 可淹没的距离上限
SEED_THRESH = 50    # 树体种子：颜色距离 > 50 视为树体核心
TOL, BLEND = 28, 14 # 软 alpha（同 key_adaptive）


def flood(mask_ok, seed):
    """迭代膨胀 flood fill：从 seed 出发，4 邻域扩展，只经过 mask_ok 的像素。"""
    fill = seed.copy()
    while True:
        nxt = fill.copy()
        nxt[1:] |= fill[:-1]        # 向下扩张
        nxt[:-1] |= fill[1:]        # 向上扩张
        nxt[:, 1:] |= fill[:, :-1]  # 向右扩张
        nxt[:, :-1] |= fill[:, 1:]  # 向左扩张
        nxt &= mask_ok              # 只能淹没可淹没像素
        if not np.any(nxt != fill): # 不再变化 → 收敛
            return fill
        fill = nxt


def small(img):  # 2× 降采样：提速（~0.03s/帧 vs 全分辨率慢 4 倍）
    return np.asarray(
        Image.fromarray(img.astype(np.uint8)).resize((W // 2, H // 2), Image.NEAREST),
        dtype=bool,
    )


def big(m):      # 放大回全分辨率
    return np.asarray(
        Image.fromarray((m.astype(np.uint8)) * 255).resize((W, H), Image.NEAREST),
        dtype=bool,
    )


def key_tree(fr):
    """flood-fill 连通性抠图，返回 RGBA ndarray (H, W, 4)。"""
    # ① 背景色估计：四周 8px 中位数（同 01 篇）
    edges = np.concatenate([
        fr[:8].reshape(-1, 3), fr[-8:].reshape(-1, 3),
        fr[:, :8].reshape(-1, 3), fr[:, -8:].reshape(-1, 3),
    ])
    bg = np.median(edges, axis=0)

    # ② 距离图（颜色只作"种子"，不直接决定归属）
    d = np.sqrt(((fr - bg) ** 2).sum(axis=2))

    # ③ flood 背景：四角种子，只淹没 距离≤FILL_THRESH 且连通的区域
    ok = small(d <= FILL_THRESH)
    seed = np.zeros_like(ok)
    seed[0, 0] = seed[0, -1] = seed[-1, 0] = seed[-1, -1] = True  # 四角
    bg1 = big(flood(ok, seed))                     # True=背景

    # ④ 树体种子连通扩展：非背景区内，从 d>SEED 的深色像素长出树体
    seed_tree = small((d > SEED_THRESH) & (~bg1))
    tree = big(flood(small(~bg1), seed_tree))      # True=树体

    # ⑤ 软 alpha：树体内部洞恢复不透明 + 边缘用距离图软过渡
    alpha1 = np.clip((d - TOL) / BLEND * 255, 0, 255).astype(np.uint8)
    ero = np.asarray(
        Image.fromarray(tree.astype(np.uint8) * 255).filter(ImageFilter.MinFilter(7))
    ) > 128                                        # 树体内部（腐蚀 3px）
    alpha = alpha1.copy()
    alpha[ero & (alpha < 200)] = 200               # 内部洞（浅色树干）恢复不透明
    alpha[~tree] = 0                               # 背景区全透明
    return np.dstack([fr.astype(np.uint8), alpha])
```

## 关键思路（值得记的）

1. **颜色作种子、连通性定归属**——这是本文档最值得记住的一句话。颜色有歧义时，用"空间上是否与背景连成一片"来裁决。
2. **手写 flood-fill 而非 PIL 自带**：`ImageDraw.floodfill` 在复杂大图上**递归溢出崩溃**；numpy 迭代膨胀（每轮 4 邻域 OR + 与 mask 取交）稳定且快。
3. **降采样提速**：flood 在 2× 降采样图上做（快 4 倍）再放大回全分辨率，边界误差 ≤2px 可接受。降采样——粗算——放大，是图像算法的通用加速套路。
4. **参数要分层**：`FILL_THRESH` 管"背景能淹没多深"，`SEED_THRESH` 管"什么样的点算树体"。两者必须分开调，先抽帧看背景距离分布再定。
5. **腐蚀恢复内部洞**：树干内部浅色区域被树体包围，用 MinFilter(7)（等价腐蚀 3px）判"内部"，再强制拉高 alpha 到 200。

## 适用前提（重要）

- 主体与背景**空间分离**：树不能贴到画面边缘，否则洪水会从接触点灌入树体。
  → 真贴边了先做"接触点断连"，或用 ROI 掩膜约束 flood 范围。
- 实测效果（720×1280）：背景残留 0px、树冠/树干完整、软边缘过渡自然，~0.03s/帧。

## 我可以怎么改/扩展

- **多连通域**：如果有多个不连通的主体，为每个主体单独做一次种子扩展；
- **加速**：flood 用 `scipy.ndimage.binary_propagation` 更简洁，效果等价；
- **动态阈值**：`FILL_THRESH` 可以按每帧背景距离分布的 p99 自动计算，免手动调参。

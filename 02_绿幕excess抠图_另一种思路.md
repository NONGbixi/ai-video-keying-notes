# 02 绿幕 excess 抠图（另一种思路）

> 来源脚本：`8.10/脚本/make_bird_gif.py`（GIF 兜底版）
> 用途：和第 01 篇 `key_adaptive` 做同样的事——把绿幕转透明——但**判据完全不同**。

## 这段代码解决什么问题

第 01 篇用「与背景色的欧氏距离」判断前景/背景。这篇用**绿色溢出量**：
`excess = g - max(r, b)`，即绿通道超出红/蓝最大值多少。

- 绿幕像素：g 明显大 → excess 大 → alpha 小（透明）
- 小鸟主体（翠蓝橙等暖色）：g 不大 → excess 小或为负 → 不透明

对"绿幕"场景，这个判据比颜色距离更**针对性强**——它直接找"绿得可疑"的像素。

## 代码 + 逐行注释

```python
import numpy as np

GREEN_EXCESS = 28  # 绿溢出阈值：超过视为绿幕（实测背景 excess≈41）
EDGE_BLEND = 10    # 过渡带宽（软边缘）


def key_out_rgb(rgb: np.ndarray) -> np.ndarray:
    """绿幕抠图：返回 RGBA ndarray (H,W,4)。"""
    r = rgb[..., 0].astype(np.int16)  # int16 防溢出
    g = rgb[..., 1].astype(np.int16)
    b = rgb[..., 2].astype(np.int16)

    excess = g - np.maximum(r, b)     # 绿色溢出量（负值=不绿）

    # alpha：excess 越大越透明；在 [GREEN_EXCESS, GREEN_EXCESS+EDGE_BLEND]
    # 区间内线性过渡，实现软边缘
    alpha = np.clip(
        (GREEN_EXCESS + EDGE_BLEND - excess) / EDGE_BLEND * 255, 0, 255
    ).astype(np.uint8)

    # spill suppression：把残留的绿色溢出从 g 通道减掉（去绿边）
    spill = np.clip(excess, 0, None).astype(np.uint8)
    out = rgb.copy()
    out[..., 1] = np.clip(out[..., 1].astype(np.int16) - spill, 0, 255).astype(np.uint8)

    return np.dstack([out, alpha])
```

## 关键思路（值得记的）

1. **同一问题，两种判据**：颜色距离（01 篇）是"离背景色多远"；excess（本篇）是"有多绿"。两者都能抠绿幕，但 excess 对**背景亮度不均匀**更鲁棒——只要"够绿"就透明，不依赖具体背景色值。
2. **alpha 方向相反**：01 篇是"距离大 → alpha 大（不透明）"；本篇是"excess 大 → alpha 小（透明）"。写公式前先想清楚方向，是抠图最容易翻车的点。
3. **soft 过渡公式本质**：`(阈值上界 - 特征值) / 带宽 * 255` 就是一个从 0 到 255 的线性映射 + clip，可以套用到任何"按某个特征值做蒙版"的场景。

## 和 01 篇怎么选

| 维度 | 颜色距离（01） | 绿幕 excess（02） |
|---|---|---|
| 依赖 | 知道背景大致颜色 | 只要求背景是绿色 |
| 背景不均匀 | 易翻车 | 更鲁棒 |
| 主体含绿色 | spill 会误伤 | spill 会误伤（一样的坑） |
| 适用 | 任何纯色背景 | 明确的绿幕/蓝幕 |

> 两者的共同软肋：**主体本身就带背景同色**（例如"树是绿的 + 绿幕也是绿的"），这是第 03 篇 flood-fill 要解决的问题。

## 我可以怎么改/扩展

- **蓝幕/白幕**：把 `excess` 改成 `b - max(r,g)` 或 `(r+g+b)/3 - 最小通道` 即可通用化；
- **spill 更彻底**：除了减 g，还可以把 `r/b` 向主色方向偏移（高级去溢色），代价是代码复杂些。

# 06 APNG 轻量化压缩：3x 超采样原则

> 来源脚本：`8.10/脚本/make_apng_lite.py`（轻量版 APNG 批量生成）
> 起因：全分辨率版 13 只 APNG 共 **52.6MB**，移动端加载卡顿，被设计评审列为 P0 问题。轻量版压到 **7.0MB（-87%）**，视觉无损。

## 这段代码解决什么问题

同一套核心算法（`key_adaptive` 抠图 + `best_seam` 接缝 + `union_bbox` 裁剪），**只换一组参数**就把体积砍掉 87%。关键不是"压缩算法"，而是**先算清楚"实际需要多少分辨率"**。

## 参数对比（全分辨率 vs 轻量版）

| 参数 | 全分辨率版 | 轻量版 | 原理 |
|---|---|---|---|
| `APNG_WIDTH` | 480 | **160** | 页面里小鸟只显示 51~78px，160px ≈ 3× 超采样 |
| `FPS` | 12 | **8** | 帧数 -33%，扇翅动画仍流畅 |
| `MARGIN` | 10 | **6** | 更紧的包围盒，减少透明空白 |
| `save(optimize=...)` | 否 | **是** | 启用 PNG zlib 压缩 |
| 单只体积 | 2~7MB | **~0.5MB** | — |

## 代码 + 逐行注释

```python
import argparse
import subprocess
import tempfile
from pathlib import Path

import imageio_ffmpeg
import numpy as np
from PIL import Image

FPS = 8                # 降到 8fps（扇翅仍流畅，帧数少 1/3）
MARGIN = 6             # 更紧包围盒
MIN_LOOP = 20          # 无缝循环最短帧数（不变）
APNG_WIDTH = 160       # 核心：3x 超采样宽度
# optimize=True 在最后 save 时启用


def make_apng(idx):
    src = VIDEO_DIR / f"bird_{idx:02d}_绿幕源.mp4"
    if not src.exists():
        print(f"[skip] bird_{idx:02d} source missing")
        return None
    with tempfile.TemporaryDirectory(prefix="apnglite_") as td:
        td = Path(td)
        # 抽帧 → 抠图 → 接缝 → 裁剪（核心算法与全分辨率版完全相同）
        files = extract_frames(src, td / "frames")
        bg = estimate_bg(Image.open(files[0]))
        rgba = [Image.fromarray(key_adaptive(np.asarray(f.convert("RGB")), bg), "RGBA")
                for f in files]
        score, a, b = best_seam(rgba)
        seg = rgba[a:b + 1]
        box = union_bbox(seg)
        seg = crop_frames(seg, box, MARGIN, APNG_WIDTH)

        out = OUT_DIR / f"bird_{idx:02d}.png"
        seg[0].save(
            out, save_all=True, append_images=seg[1:],
            duration=1000 // FPS,   # 每帧时长（毫秒）
            loop=0,                 # 无限循环
            optimize=True,          # ✅ 开启 PNG zlib 压缩
        )
        return out
```

## 关键思路（值得记的）

1. **3x 超采样原则**：目标显示宽度 W 时，源图宽度取 `max(128, W×3)` 就够。3 倍覆盖 2~3x 屏幕 DPR（高分屏），再高是浪费。**做资源优化先算"实际显示需求"**，而不是"越高越好"。
2. **降帧率是隐藏收益**：帧数 -33% 不只在体积上省，还直接减少解码负担，移动端更流畅。前提是动画仍"看起来顺"——扇翅这种周期动作 8fps 足够。
3. **包围盒收紧**：MARGIN 10→6 砍掉的是"透明空白区域"，这些区域照样占 PNG 数据量。
4. **`optimize=True` 的白赚收益**：Pillow 一个参数就能启用 zlib 压缩，几乎零成本。
5. **方法论**：体积优化是**多维叠加**（分辨率 × 帧率 × 裁剪 × 压缩），每一维都做"够用就行"的裁剪，合起来是量级级的下降。

## 校验（压缩后必须验证没压坏）

```python
# ① 边角是否还透明（没被压出绿边）
def check_alpha_edges(im):
    a = np.asarray(im.convert("RGBA"))[..., 3]
    edge = np.concatenate([
        a[:8].reshape(-1), a[-8:].reshape(-1),
        a[:, :8].reshape(-1), a[:, -8:].reshape(-1),
    ])
    return int(edge.max()) == 0     # 四周 8px 必须全透明
```

> 完整校验脚本见 07 篇（`verify_apng.py`）：边角透明 + 接缝差异 + 体积 + 触边四项全查。

## 我可以怎么改/扩展

- **量化更多**：Pillow 对 APNG 可尝试 `optimize=True` + 调色板模式（会损失真彩，慎用）；
- **WebP/WebM**：同是 alpha 透明格式，体积更小，但要查平台兼容性（iOS 上 WebM-alpha 黑底是已知坑）；
- **动态降帧**：按动画内容自动决定 FPS（动作快用 12，慢用 6），比一刀切更优。

# ai-video-keying-notes

> AI 生成绿幕视频 → 透明动图（APNG / GIF）的**精选代码笔记库**。
> 内容是实习期间从「Seedance 生成 → 自适应抠图 → 无缝循环 → 轻量化」实战中沉淀的**核心算法块**，每个片段都配了逐行注释和思路讲解。

## 为什么有这个仓库

做「AI 生成小鸟 → 透明动图」时，走通了「绿幕视频生成 → 自适应抠图 → 无缝循环 → 轻量化」的完整流水线，过程中踩到了一系列真实问题，每篇笔记就是其中一个问题的解法沉淀：

- **抠图**：AI 生成的"纯绿幕"往往不是纯绿（Seedance 实测为暗橄榄绿，g 通道溢出量 excess≈37，而非 `#00ff00` 的 excess≈255），固定绿阈值失效 → 自适应背景色 + 颜色距离（01）；主体与背景**颜色重叠**时距离判据也不够 → 连通性决定归属（03）
- **循环**：AI 动画首尾帧对不上，直接循环会"咔"一下 → 接缝搜索取最平滑段（04）
- **性能**：全分辨率 APNG 13 只共 52.6MB，移动端卡顿 → 3x 超采样轻量化（06）
- **工程化**：批量生成十几个任务易中断、重复烧钱 → 幂等 + 断点续跑（05、07）

这套方法对任何"AI 生成内容 + 透明化"的需求都通用。

## 建议阅读顺序

| # | 主题 | 对应脚本 | 核心知识点 |
|---|---|---|---|
| 01 | 背景色估计与颜色距离抠图 | `make_bird_alpha.py` | 边缘像素中位数、numpy 向量化、软 alpha |
| 02 | 绿幕 excess 抠图（另一种思路） | `make_bird_gif.py` | `g - max(r,b)` 溢出判定、spill 去绿 |
| 03 | flood-fill 连通性抠图 | 成长树透明化探索 | **颜色做种子、连通性定归属**（精华） |
| 04 | 无缝循环接缝搜索 | `make_bird_alpha.py` | 降采样加速、argmin、向量化 diff |
| 05 | 批量任务工程化 | `batch_bird_seedance.py` | 幂等、断点续跑、任务轮询、环境变量 |
| 06 | APNG 轻量化压缩 | `make_apng_lite.py` | 3x 超采样原则、参数权衡 |
| 07 | 常用小技巧 | `make_bird_gif.py` / `verify_apng.py` / `fix_v53_polish.py` | 参数解析、自动校验、BOM 处理、改前备份 |

## 通用环境

```powershell
pip install Pillow numpy imageio-ffmpeg
# ffmpeg 用 imageio_ffmpeg 捆绑的完整版（Trae 等自带精简版无 PNG 编码器）
```

> ⚠️ 调用火山方舟 Seedance 的脚本需设 `$env:ARK_API_KEY`，**密钥绝不能写进代码**。

## 配套文档

- 完整抠图方案对比与代码：见仓库 `yiyu-intern-logs` 的 `tech-notes/抠图方案与代码_小鸟与成长树.md`
- 透明动图制作规范（流程/参数/校验清单）：见同仓库 `tech-notes/`

## 关于 .gitignore

本仓库的 `.gitignore` 排除 `.venv/`、`__pycache__/`、`*.log`、`taskids.txt` 等环境与临时文件。核心原则：**密钥绝不进仓库**（用 `$env:ARK_API_KEY` 环境变量读取）、**本机绝对路径不硬编码**、**工具生成目录不提交**。详见 `github-repos/README.md` 的「.gitignore 说明」。


<div align="center">

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **中文**

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=AIMSENSE&fontSize=58&fontColor=00F5D4&desc=PUBG%20%E7%81%B5%E6%95%8F%E5%BA%A6%E5%88%86%E6%9E%90%20%C2%B7%20%E8%A7%86%E9%A2%91%20%C2%B7%20%E6%B5%8F%E8%A7%88%E5%99%A8%E5%86%85&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="AIMSENSE" width="100%" />

# 🎯 AimSense — PUBG 灵敏度分析器

**丢进一段瞄准视频，它测量画面移动，用数字告诉你灵敏度是偏高还是偏低。**

<a href="https://bigad2007.github.io/aimsense-pubg/"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E4%BD%BF%E7%94%A8-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Canvas_2D-00F5D4?style=for-the-badge&labelColor=000000" alt="Canvas" />
<img src="https://img.shields.io/badge/%E6%97%A0%E6%9C%8D%E5%8A%A1%E5%99%A8-9B5DE5?style=for-the-badge&labelColor=000000" alt="No server" />

</div>

---

## ✨ 主要功能

| 功能 | 说明 |
|---|---|
| 🎥 有视频就能分析 | MP4 · WebM · MOV · AVI，不限大小。不上传，全部在浏览器内处理 |
| 🔬 块匹配 | 直接计算画面中央区域（ROI）的帧间位移 |
| 📊 四项评分 | 稳定性 · 控制力 · 一致性 · 平滑度，加总分与 S–D 评级 |
| 🎚️ 灵敏度判定 | 过高 / 略高 / 最佳 / 略低 / 过低 五档，并给出调整建议 |
| 🔢 灵敏度估算 | 以 DPI 800 · 1920×1080 为基准的参考值与 ±18% 范围 |
| 🧬 模式分类 | 平滑跟枪 / 不规则甩枪 / 过度微调 等 |
| 📈 四张图表 | 轨迹 · 密度热力图 · 时间轴位移 · 分布 |

---

## 🧠 工作原理

不用 LLM，也没有服务器。**直接比较相邻帧的像素**，算出准星移动了多远、移动得有多均匀。

```mermaid
flowchart TD
    A["选择视频文件"] --> B["载入 video 元素<br/>画面外 1px、静音"]
    B --> C["检查元数据<br/>分辨率 · 时长 ≥ 0.2 秒"]
    C --> D["设置 ROI<br/>中心 80px（按分辨率缩放）"]
    D --> E["每 50ms seek 一次"]
    E --> F["把帧画到 canvas"]
    F --> G["转灰度<br/>复用两个 Float32Array"]
    G --> H["块匹配<br/>ROI 内各块位移的中位数"]
    H --> I["逐帧累加 dx · dy"]
    I --> J{"还有下一帧?"}
    J -->|"是"| E
    J -->|"否"| K["计算指标"]
    K --> L["稳定性 = 100 − 平均偏差×1.8"]
    K --> M["控制力 = 100 − 平均位移×2.5"]
    K --> N["一致性 = 100 − 位移标准差×5"]
    K --> O["平滑度 = 100 − 平均角度变化×(100/180)"]
    L --> P["总分 = 35·稳定 + 35·控制 + 20·一致 + 10·平滑"]
    M --> P
    N --> P
    O --> P
    P --> Q["按 FPS 归一化后判定与估算灵敏度"]
    Q --> R["渲染结果卡片 + 四张图表"]
```

### 测量方法

1. **帧采样** — 每 `50ms`（约 20fps）`seek` 一次并截取一帧。不播放，只跳到需要的时刻，所以不管视频多长，采样间隔都一致。
2. **块匹配** — 在中央 ROI 里取若干小块，在前一帧中 5px 范围内找最相似的位置，这些位移的**中位数**就是这一帧的移动量。用中位数是为了不被准星之外的背景运动和特效带偏。
3. **累计轨迹** — 把位移不断累加，得到准星偏离原点的程度。灵敏度越高，同样时间里飞得越远。
4. **平滑度** — 取相邻两个位移向量之间的角度变化平均。角度变化大，说明方向折得急，也就是甩枪多。

### 评分公式

| 指标 | 公式 | 含义 |
|---|---|---|
| 稳定性 | `100 − 平均偏差 × 1.8` | 准星能否尽量停在一个点 |
| 控制力 | `100 − 平均位移 × 2.5` | 每帧位移是否过大 |
| 一致性 | `100 − 位移标准差 × 5` | 移动幅度是否均匀 |
| 平滑度 | `100 − 平均角度变化 × 0.556` | 转向是否顺滑 |
| **总分** | `0.35·稳定 + 0.35·控制 + 0.20·一致 + 0.10·平滑` | S(88+) · A(75+) · B(60+) · C(45+) · D |

### FPS 归一化

实际采样率因设备而异，所以先把测得的平均位移换算成 `30fps` 基准，再与阈值（7.5 / 5.0 / 1.6 / 0.7）比较来判定灵敏度。有了这层换算，30fps 和 60fps 的视频才能用同一标准评价。

---

## 🗂️ 目录结构

```text
aimsense-pubg/
├── index.html   # 界面 · 视频分析引擎 · 指标计算 · 图表渲染（全部逻辑）
└── README.md
```

---

## 🚀 用法

1. 打开 <https://bigad2007.github.io/aimsense-pubg/>。
2. 拖入瞄准练习视频（Aim Lab、KovaaK's、游戏内靶场等）。
3. 按 **开始分析**，会带进度条逐帧处理。
4. 结果里有总分与评级、四项细分分数、灵敏度判定与估算值、模式分类。

> 分析结束前不要关闭标签页。中途刷新就得从头再来。

---

## ⚠️ 注意事项

- **这些只是参考数值。** 录制环境（分辨率、FOV、灵敏度设置、手抖、视频压缩）会让结果差很多。
- 灵敏度估算值按 **DPI 800 · 1920×1080 · 默认倍率** 换算，和游戏内实际灵敏度并不是 1:1 对应。
- 只看画面中央的 ROI。准星跑出画面或大幅偏离中央的视频，准确度会下降。
- 代码直接处理像素，**长视频（几分钟以上）会比较慢**。建议用 30 秒到 1 分钟的短片段。
- 视频不会被上传，所有计算都在浏览器里完成。

---

## 📄 许可与免责

- 著作权归 **Bigad**。禁止未授权复制与再分发。
- 个人练习工具。使用时请遵守 PUBG 及各游戏的服务条款。

---

<div align="center">

### 🔗 制作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>

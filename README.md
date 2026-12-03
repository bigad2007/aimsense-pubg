<div align="center">

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=AIMSENSE&fontSize=58&fontColor=00F5D4&desc=PUBG%20Sensitivity%20Analyzer%20%C2%B7%20Video%20%C2%B7%20In%20Browser&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="AIMSENSE" width="100%" />

# 🎯 AimSense — PUBG Sensitivity Analyzer

**Drop in an aim clip and it measures the on-screen movement to tell you, in numbers, whether your sensitivity is too high or too low.**

<a href="https://bigad2007.github.io/aimsense-pubg/"><img src="https://img.shields.io/badge/Open_the_app-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Canvas_2D-00F5D4?style=for-the-badge&labelColor=000000" alt="Canvas" />
<img src="https://img.shields.io/badge/No_server-9B5DE5?style=for-the-badge&labelColor=000000" alt="No server" />

</div>

---

## ✨ Features

| Feature | Detail |
|---|---|
| 🎥 Video in, analysis out | MP4 · WebM · MOV · AVI, no size limit. Nothing is uploaded — it all runs in the browser |
| 🔬 Block matching | Computes frame-to-frame displacement of the screen centre region (ROI) directly |
| 📊 Four scores | Stability · control · consistency · smoothness, plus an overall score and an S–D grade |
| 🎚️ Sensitivity verdict | Five levels from far too high to far too low, with adjustment tips |
| 🔢 Sensitivity estimate | Reference value at 800 DPI / 1920×1080, with a ±18% range |
| 🧬 Pattern classification | Smooth tracking / irregular flicking / excessive micro-correction and so on |
| 📈 Four charts | Trajectory · density heatmap · movement over time · distribution |

---

## 🧠 How it works

No LLM, no server. It **compares the pixels of successive frames** to work out how far the crosshair moved and how evenly.

```mermaid
flowchart TD
    A["Pick a video file"] --> B["Load into a video element<br/>1px offscreen, muted"]
    B --> C["Check metadata<br/>resolution · length ≥ 0.2s"]
    C --> D["Set ROI<br/>80px around centre (scaled to resolution)"]
    D --> E["Seek every 50ms"]
    E --> F["Draw the frame to canvas"]
    F --> G["Convert to grayscale<br/>reuse two Float32Arrays"]
    G --> H["Block matching<br/>median displacement of blocks in ROI"]
    H --> I["Accumulate dx · dy per frame"]
    I --> J{"More frames?"}
    J -->|"yes"| E
    J -->|"no"| K["Compute metrics"]
    K --> L["Stability = 100 − mean deviation × 1.8"]
    K --> M["Control = 100 − mean movement × 2.5"]
    K --> N["Consistency = 100 − stddev of movement × 5"]
    K --> O["Smoothness = 100 − mean angle change × (100/180)"]
    L --> P["Overall = 35·stab + 35·control + 20·consist + 10·smooth"]
    M --> P
    N --> P
    O --> P
    P --> Q["Normalise to FPS, then judge and estimate sensitivity"]
    Q --> R["Render result card + four charts"]
```

### Measurement method

1. **Frame sampling** — the video is `seek`ed every `50ms` (about 20fps) and captured. It never plays; only the moments it needs are visited, so the interval stays constant regardless of clip length.
2. **Block matching** — small blocks are taken inside the centre ROI and matched to the most similar position within 5px in the previous frame. The **median** of those displacements becomes that frame's movement. The median is there so background motion and effects off the crosshair do not sway the result.
3. **Accumulated path** — displacements are summed to see how far the crosshair drifts from the origin. Higher sensitivity means it travels further in the same time.
4. **Smoothness** — the angle change between consecutive movement vectors is averaged. A large change means hard direction breaks, i.e. lots of flicking.

### Scoring formulas

| Metric | Formula | What it means |
|---|---|---|
| Stability | `100 − mean deviation × 1.8` | Does the crosshair stay in one place |
| Control | `100 − mean movement × 2.5` | Is per-frame travel excessive |
| Consistency | `100 − stddev of movement × 5` | Is the movement size even |
| Smoothness | `100 − mean angle change × 0.556` | Are direction changes smooth |
| **Overall** | `0.35·stability + 0.35·control + 0.20·consistency + 0.10·smoothness` | S(88+) · A(75+) · B(60+) · C(45+) · D |

### FPS normalisation

Real sample rates differ by device, so the measured mean movement is converted to a `30fps` basis before being compared with the thresholds (7.5 / 5.0 / 1.6 / 0.7). That conversion is what lets 30fps and 60fps clips be judged on the same scale.

---

## 🗂️ Structure

```text
aimsense-pubg/
├── index.html   # UI · analysis engine · metrics · chart rendering (all logic)
└── README.md
```

---

## 🚀 Usage

1. Go to <https://bigad2007.github.io/aimsense-pubg/>.
2. Drag in an aim practice clip (Aim Lab, KovaaK's, the in-game range, and so on).
3. Press **Start analysis** and the frames are processed in order with a progress bar.
4. The result shows the overall score and grade, the four sub-scores, the sensitivity verdict with an estimate, and the pattern classification.

> Do not close the tab until it finishes. Refreshing mid-run means starting over.

---

## ⚠️ Caveats

- **These are reference numbers.** Results vary a lot with the recording setup: resolution, FOV, sensitivity settings, hand shake, video compression.
- The estimate is converted for **800 DPI · 1920×1080 · default multiplier**. It is not a 1:1 match with your in-game sensitivity.
- Only the centre ROI is examined. Clips where the crosshair leaves the frame or strays far from centre lose accuracy.
- The code handles pixels directly, so **long videos take a while**. Clips of 30 seconds to a minute are recommended.
- The video is never uploaded. All computation finishes inside the browser.

---

## 📄 License & disclaimer

- Copyright belongs to **Bigad**. Unauthorized copying and redistribution are not permitted.
- A personal practice tool. Use it in line with PUBG's and each game's terms of service.

---

<div align="center">

### 🔗 Made by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>

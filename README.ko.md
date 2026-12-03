<div align="center">

[English](README.md) · **한국어** · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=AIMSENSE&fontSize=58&fontColor=00F5D4&desc=PUBG%20Sensitivity%20Analyzer%20%C2%B7%20Video%20%C2%B7%20In%20Browser&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="AIMSENSE" width="100%" />

# 🎯 AimSense — PUBG 감도 분석기

**에임 영상을 올리면, 화면 움직임을 측정해 감도가 높은지 낮은지 수치로 알려줍니다.**

<a href="https://bigad2007.github.io/aimsense-pubg/"><img src="https://img.shields.io/badge/바로_사용하기-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Canvas_2D-00F5D4?style=for-the-badge&labelColor=000000" alt="Canvas" />
<img src="https://img.shields.io/badge/서버_없음-9B5DE5?style=for-the-badge&labelColor=000000" alt="No server" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🎥 영상만 있으면 분석 | MP4 · WebM · MOV · AVI, 크기 제한 없음. 업로드가 아니라 브라우저 안에서 처리 |
| 🔬 블록 매칭 측정 | 화면 중앙 영역(ROI)의 프레임 간 이동량을 직접 계산 |
| 📊 4가지 점수 | 안정성 · 통제력 · 일관성 · 부드러움 + 종합 점수와 S~D 등급 |
| 🎚️ 감도 판정 | 너무 높음 / 약간 높음 / 최적 / 약간 낮음 / 너무 낮음 5단계와 조정 팁 |
| 🔢 감도 추정 | DPI 800 · 1920×1080 기준 참고 감도와 ±18% 범위 |
| 🧬 패턴 분류 | 부드러운 추적 / 불규칙 플리킹 / 과도한 미세 조정 등 |
| 📈 4개 차트 | 궤적 · 밀도 히트맵 · 시간축 움직임 · 분포 |

---

## 🧠 작동 원리

LLM도, 서버도 쓰지 않습니다. **영상 프레임의 픽셀을 직접 비교해** 마우스(조준점)가 얼마나, 얼마나 고르게 움직였는지를 계산합니다.

```mermaid
flowchart TD
    A["영상 파일 선택"] --> B["video 엘리먼트 로드<br/>화면 밖 1px, 소리 없음"]
    B --> C["메타데이터 확인<br/>해상도 · 길이 0.2초 이상"]
    C --> D["ROI 설정<br/>중앙 반경 80px (해상도에 맞게 축소)"]
    D --> E["50ms 간격으로 seek"]
    E --> F["canvas 에 프레임 복사"]
    F --> G["그레이스케일 변환<br/>Float32Array 두 개 재사용"]
    G --> H["블록 매칭<br/>ROI 안 블록들의 이동량 중앙값"]
    H --> I["프레임별 dx · dy 누적"]
    I --> J{"다음 프레임?"}
    J -->|"예"| E
    J -->|"아니오"| K["지표 계산"]
    K --> L["안정성 = 100 - 평균편차×1.8"]
    K --> M["통제력 = 100 - 평균이동×2.5"]
    K --> N["일관성 = 100 - 이동표준편차×5"]
    K --> O["부드러움 = 100 - 평균각도변화×(100/180)"]
    L --> P["종합 = 35·안정 + 35·통제 + 20·일관 + 10·부드"]
    M --> P
    N --> P
    O --> P
    P --> Q["FPS 정규화 후 감도 판정 · 감도 추정"]
    Q --> R["결과 카드 + 4개 차트 렌더"]
```

### 측정 방법

1. **프레임 샘플링** — 영상을 `50ms`마다(약 20fps) 한 장씩 `seek`해서 캡처합니다. 재생하지 않고 필요한 순간만 이동하므로 길이와 무관하게 일정한 간격으로 볼 수 있습니다.
2. **블록 매칭** — 중앙 ROI 안에 작은 블록들을 잡고, 이전 프레임과 가장 비슷한 위치를 주변 5px 범위에서 찾습니다. 그 변위들의 **중앙값**을 그 프레임의 이동량으로 씁니다. 중앙값을 쓰는 이유는 조준점 외의 배경 움직임·이펙트에 흔들리지 않기 위해서입니다.
3. **누적 궤적** — 변위를 계속 더해 조준점이 원점에서 얼마나 벗어났는지(편차)를 계산합니다. 감도가 높으면 같은 시간에 더 멀리 튑니다.
4. **부드러움** — 연속된 두 이동 벡터 사이의 각도 변화를 평균 냅니다. 각도 변화가 크면 방향을 급하게 꺾는, 즉 플리킹이 많은 에임입니다.

### 점수 공식

| 지표 | 공식 | 의미 |
|---|---|---|
| 안정성 | `100 − 평균편차 × 1.8` | 조준점이 최대한 한 곳에 머무는가 |
| 통제력 | `100 − 평균이동 × 2.5` | 프레임당 이동량이 과하지 않은가 |
| 일관성 | `100 − 이동표준편차 × 5` | 움직임의 크기가 고른가 |
| 부드러움 | `100 − 평균각도변화 × 0.556` | 방향 전환이 매끄러운가 |
| **종합** | `0.35·안정 + 0.35·통제 + 0.20·일관 + 0.10·부드` | S(88+) · A(75+) · B(60+) · C(45+) · D |

### FPS 정규화

영상의 실제 샘플레이트가 기기마다 다르므로, 측정된 평균 이동량을 `30fps` 기준으로 환산한 뒤 임계값(7.5 / 5.0 / 1.6 / 0.7)과 비교해 감도 판정을 내립니다. 이 환산 덕분에 30fps 영상과 60fps 영상이 같은 기준으로 평가됩니다.

---

## 🗂️ 구조

```text
aimsense-pubg/
├── index.html   # UI · 영상 분석 엔진 · 지표 계산 · 차트 렌더링 (전체 로직)
└── README.md
```

---

## 🚀 사용법

1. <https://bigad2007.github.io/aimsense-pubg/> 에 접속합니다.
2. 에임 연습 영상(에임랩, 코바크, 인게임 사격장 등)을 끌어다 놓습니다.
3. **분석 시작**을 누르면 진행률과 함께 프레임을 순서대로 처리합니다.
4. 결과에서 종합 점수·등급, 4개 세부 점수, 감도 판정과 추정 감도, 패턴 분류를 확인합니다.

> 분석이 끝날 때까지 탭을 닫지 마세요. 처리 중 새로고침하면 처음부터 다시 해야 합니다.

---

## ⚠️ 알아둘 점

- **참고용 수치입니다.** 촬영 환경(해상도, FOV, 감도 설정, 손떨림, 영상 압축)에 따라 결과가 크게 달라집니다.
- 감도 추정값은 **DPI 800 · 1920×1080 · 기본 배율** 기준의 환산값입니다. 실제 인게임 감도와 1:1로 일치하지 않습니다.
- 화면 중앙 ROI만 봅니다. 조준점이 화면 밖으로 나가거나 중앙에서 크게 벗어난 영상은 정확도가 떨어집니다.
- 코드가 픽셀을 직접 다루므로 **긴 영상(수 분 이상)은 처리에 시간이 걸립니다**. 30초~1분 분량의 짧은 클립을 권장합니다.
- 영상은 업로드되지 않습니다. 모든 계산은 브라우저 안에서 끝납니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다. 무단 복제·재배포를 금합니다.
- 이 도구는 개인 연습용입니다. PUBG 및 각 게임의 이용약관을 준수해 사용하세요.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>

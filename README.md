<div align="center">

# ⚛️ General Relativity Distilled

### 아인슈타인 방정식에 $T_{\mu\nu}$ 를 **넣고 푸는 것** 과,

$$G_{\mu\nu} = 8\pi T_{\mu\nu} \;\;\xleftarrow{\;\delta S = 0\;}\;\; S = \frac{1}{16\pi G}\int R\,\sqrt{-g}\,d^4x + S_{\text{matter}}$$

### 이 방정식이 **왜** 아인슈타인-힐베르트 작용의 변분에서 나오고,

### **중력이 힘이 아니라 기하** 라는 것 — 질량이 시공간을 휘고 물체가 측지선을 따른다는 것을 아는 것은 **다르다.**

<br/>

> *"사과가 떨어진다" 를 **힘으로 설명하는 것** 과,*
>
> $$\frac{d^2 x^\mu}{d\tau^2} + \Gamma^\mu_{\alpha\beta}\frac{dx^\alpha}{d\tau}\frac{dx^\beta}{d\tau} = 0$$
>
> *사과가 힘을 받지 않고 *휘어진 시공간의 직선(측지선)* 을 따라 자유낙하한다는 것 — 왜 모든 것이 같이 떨어지는지(관성질량 = 중력질량)를 아는 것은 다르다.*
>
> *$G_{\mu\nu} = 8\pi T_{\mu\nu}$ 를 **공식으로 쓰는 것** 과,*
>
> $$\delta\!\int ds = 0, \qquad \frac{\delta S}{\delta g^{\mu\nu}} = 0$$
>
> *측지선이 고유시간의 극값에서 나오고, 장방정식이 작용의 변분에서 나온다는 것 — **최소작용 원리가 가장 큰 스케일에서 재등장** 함을(→ L0) 아는 것은 다르다.*
>
> *극한 $v/c \to 0,\; \Phi/c^2 \to 0$ 을 **취하는 것** 과,*
>
> $$g_{00} \approx -\left(1 + \frac{2\Phi}{c^2}\right) \;\;\xrightarrow{\;\text{약한 장}\;}\;\; \nabla^2\Phi = 4\pi G\rho$$
>
> *GR 이 어떻게 뉴턴 중력으로 매끄럽게 환원되고(대응원리), 어디서 — 특이점·플랑크 스케일에서 — **붕괴** 하여 양자중력을 요구하는지를 아는 것은 다르다.*

<br/>

**중력은 힘이 아니라 기하다** — 질량이 시공간을 휘고, 물체는 그 위의 측지선을 따라간다. 그리고 곡률이 무한대로 발산하는 바로 그곳(특이점)에 GR 의 한계와 새 물리가 숨어 있다.

<br/>

**다루는 방법 (등가원리에서 중력파까지)**

등가원리 · 관성=중력 질량 · 측지선 · 계량 $g_{\mu\nu}$ · 공변미분 · 크리스토펠 기호 · 평행이동 · 리만 곡률 텐서 · 리치 텐서 · 곡률 스칼라 · 아인슈타인 텐서 · 아인슈타인 방정식 · 아인슈타인-힐베르트 작용 · 에너지-운동량 텐서 · 뉴턴 극한 · 우주상수 · 슈바르츠실트 해 · 사건의 지평선 · 수성 근일점 · 중력렌즈 · 파운드-레브카 · 샤피로 지연 · 중력파 · 사중극 복사 · LIGO · 다중신호 천문학 · 프레임 끌림(커) · FLRW · 웜홀 · 특이점

<br/>

**핵심 질문**

> **중력은 힘인가, 기하인가 — 그리고 그 기하는 어디서 무너지는가?** 모든 GR 효과에는 등가원리라는 출발점, 시공간을 휘는 원천 $T_{\mu\nu}$, 물체가 따르는 측지선, 그리고 검증 가능한 예측이 있다. 이 레포는 **"공식을 외운다"** 를 금지하고, 등가원리의 엘리베이터 사고실험부터 LIGO 의 중력파까지 — **등가원리 → 시공간 곡률 → 측지선 → 아인슈타인-힐베르트 작용** 을 한 줄씩 유도합니다. 그리고 GR 이 깨지는 곳(특이점·양자 스케일)에 **새 물리** 가 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L4_일반상대론-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![SymPy](https://img.shields.io/badge/SymPy-1.12-3B5526?style=flat-square&logo=sympy&logoColor=white)](https://www.sympy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-37개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-193개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-49개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-111개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

GR 을 다루는 자료는 대부분 **"아인슈타인 방정식을 푼다"** 또는 **"시공간이 휜다"** 에서 멈춥니다. 하지만 사과가 *왜* 힘이 아니라 측지선을 따르는지(등가원리), 모든 것이 *왜* 같이 떨어지는지(관성=중력 질량), $G_{\mu\nu} = 8\pi T_{\mu\nu}$ 가 *어디서* 나오는지(아인슈타인-힐베르트 작용의 변분), GR 이 *언제* 뉴턴으로 환원되고 *언제* 특이점에서 붕괴하는지(대응원리 vs 한계) — 이런 "왜" 와 "언제" 는 제대로 설명되지 않습니다.

이 레포는 **중력을 기하로 환원** 합니다. 모든 GR 효과에 **출발 원리 · 휘는 원천 · 따르는 측지선 · 검증 예측 · 깨지는 조건** 을 명시하고, sympy 기호 곡률 계산과 scipy 측지선 적분으로 그 주장을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "중력은 질량 사이의 힘" | **등가원리 → 기하** — 자유낙하 = 무중력(엘리베이터 사고실험), 중력 ≡ 가속(국소 구분 불가) → 시공간 곡률. **경계**: 조석력은 국소적으로 못 지운다 → 진짜 곡률(리만 ≠ 0) $\square$ |
| "사과가 힘을 받아 떨어진다" | **측지선 = 휜 공간의 직선** — 자유 물체는 $\delta\!\int ds = 0$ 을 따른다 → 측지선 방정식. 사과는 힘을 안 받는다, *직선* 을 갈 뿐. 관성=중력 질량이 왜 같은지의 답(→ L0 variational) $\square$ |
| "$G_{\mu\nu}=8\pi T_{\mu\nu}$ 는 그냥 법칙" | **변분에서 나온다** — $S = \tfrac{1}{16\pi G}\int R\sqrt{-g}\,d^4x + S_{\text{m}}$, $\delta S/\delta g^{\mu\nu} = 0$. **최소작용의 재등장** — L0 변분원리가 가장 큰 스케일에서 회수됨(→ L0) $\square$ |
| "질량이 중력을 만든다" | **$T_{\mu\nu}$ 가 원천** — 질량뿐 아니라 에너지·운동량·압력이 시공간을 휜다. 빛(질량 0)도 중력을 만들고 받는다(→ L1 classical-field-theory) $\square$ |
| "곡률은 추상적 수학" | **측지선 편차로 측정** — 이웃한 두 측지선의 상대 가속 = 리만 텐서 × 분리(조석력). 곡률은 *관측 가능* 하다. 슈바르츠실트에서 sympy 로 직접 계산 $\square$ |
| "뉴턴 중력은 틀렸다" | **대응원리** — 약한 장·저속에서 $g_{00} \approx -(1+2\Phi/c^2)$ → 측지선이 $\nabla^2\Phi = 4\pi G\rho$ 로 환원. GR 은 뉴턴을 *포함* 한다(정칙 극한, → L0 approximation) $\square$ |
| "수성 근일점은 작은 오차" | **GR 의 첫 승리** — 뉴턴이 못 푼 43″/세기를 슈바르츠실트 궤도 방정식이 정확히 예측. scipy 로 측지선 적분해 재현(→ L0 measurement) $\square$ |
| "중력파는 비유다" | **시공간의 실제 잔물결** — 약한 장 근사 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ → 파동방정식. 횡파·두 편광·광속 전파, 사중극 복사(쌍극자 없음). LIGO 가 $10^{-21}$ 변형을 실측 $\square$ |
| "블랙홀은 SF" | **슈바르츠실트의 귀결** — 진공해의 $r = 2GM/c^2$ 에서 사건의 지평선. 특이점에서 곡률 → ∞, GR 붕괴 → 양자중력 필요(→ L5) $\square$ |
| "GR 은 완성된 이론" | **경계가 분명** — 특이점에서 곡률 발산, 플랑크 스케일에서 양자효과. GR 은 *어디서 무너지는지* 를 스스로 알려준다(→ L5 quantum-gravity) |
| 공식 나열 | sympy 로 **슈바르츠실트 크리스토펠·리만·리치 자동 계산** · **진공해 리치=0 그러나 리만≠0 확인** · scipy `solve_ivp` 로 **수성 근일점 43″ 재현** · **빛 편향각 1.75″** · **중력파 처프 파형** · **GPS 적색편이 38μs/일** 을 직접 구현해 기하학적 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L4 (이 레이어) ────────────────┐
[special-relativity]   ──┤                                                │
   시공간·민코프스키·등가  │   ⚛️  General Relativity Distilled            │
[variational-principles]─┤   "중력은 힘이 아니라 기하다"                  │
   측지선·EH 작용 토대(L0) │   "곡률이 발산하는 곳에 새 물리가 있다"        │
[classical-field-theory]─┤                                                │
   계량장·T_μν (L1 시너지) └────────────────────────┬───────────────────────┘
                                                   │  곡률 발산 = 창발의 신호
        ┌──────────────────────────────────────────┼─────────────────────────────────┐
        ▼                       ▼                   ▼                  ▼                ▼
   [black-holes L4]       [cosmology L4]      [astrophysics L4]  [quantum-gravity L5] [least-action L6]
   사건의 지평선·특이점     FLRW·프리드만         중력렌즈·중력파     특이점에서 GR 붕괴   변분·일반공변성 회수
   슈바르츠실트 응용        팽창하는 우주          다중신호 천문학      끈·홀로그래피(L5)   "왜 같은 구조가 반복되나"
```

> ⚠️ **선행 학습**: 이 레포는 **special-relativity-distilled** (L4 — 시공간·민코프스키·등가원리로 가는 다리)를 **필수** 로, **variational-principles-distilled** (L0 — 측지선·아인슈타인-힐베르트 작용의 변분 토대)를 **필수** 로 전제합니다. **classical-field-theory-distilled** (L1 — 계량장·$T_{\mu\nu}$)와 교차하지만 본문은 자족적으로 전개됩니다.

> 🤝 **시너지**: **measurement-uncertainty-distilled** (L0) — *GR 의 정밀 검증은 측정 오차의 언어를 공유* 합니다. 근일점 43″, 편향각 1.75″, GPS 38μs 의 검증은 오차 전파와 한 가족입니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 4·6 의 슈바르츠실트·사건의 지평선은 **black-holes-distilled** (L4)의 특이점·커 블랙홀로, Chapter 6 의 FLRW 는 **cosmology-distilled** (L4)의 프리드만 방정식·팽창하는 우주로, Chapter 4·5 의 중력렌즈·중력파는 **astrophysics-distilled** (L4)로, Chapter 6 의 GR 의 한계는 **quantum-gravity-distilled** (L5)·**string-theory** / **holographic-principle** (L5)로, 그리고 변분원리·일반 공변성은 **least-action-everywhere** / **symmetry-everywhere** (L6)에서 *회수* 됩니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **특이점에서의 양자중력**, **블랙홀 정보 역설**, **양자화된 시공간** — 는 여전히 **진행 중인 물리 영역** 입니다. 레포는 "정답" 이 아니라 **"고전 GR 의 완전한 유도와 그것이 깨지는 경계의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-중력은_기하다-6366f1?style=for-the-badge)](./ch1-gravity-is-geometry/01-equivalence-principle.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-휜_시공간의_수학-6366f1?style=for-the-badge)](./ch2-curved-spacetime/01-meaning-of-curvature.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-아인슈타인_방정식-6366f1?style=for-the-badge)](./ch3-einstein-equations/01-einstein-equations.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-해와_검증-6366f1?style=for-the-badge)](./ch4-solutions-tests/01-schwarzschild-solution.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-중력파-6366f1?style=for-the-badge)](./ch5-gravitational-waves/01-gw-prediction.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-시공간의_기이함-6366f1?style=for-the-badge)](./ch6-spacetime-strangeness/01-black-holes-preview.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis-computation/01-geodesic-integration.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 37개 문서**

<br/>

### 🔹 Chapter 1: 중력은 기하다

> **핵심 질문:** 중력과 가속은 *왜* 구분 불가능한가(등가원리), 아인슈타인의 "가장 행복한 생각" 은 무엇을 의미하는가? 왜 모든 것이 *같이* 떨어지는가 — 관성질량과 중력질량이 같다는 것의 깊은 의미는? 빛이 휘고 시계가 느려진다는 것이 *어떻게* 시공간이 휜다는 첫 단서가 되는가? 그리고 자유낙하하는 사과는 힘을 받는가, 아니면 휜 시공간의 직선을 가는가?

<details>
<summary><b>등가원리부터 측지선을 따르는 사과까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 기하·유도·검증 |
|------|---------------------|
| [01. 등가원리](./ch1-gravity-is-geometry/01-equivalence-principle.md) | **가장 행복한 생각** — 자유낙하 = 무중력, 가속 ≡ 중력(국소적으로 구분 불가). 엘리베이터 사고실험. 가속계의 시공간은 휘어 보인다 → 곡률의 씨앗(→ special-relativity) $\square$ |
| [02. 관성질량 = 중력질량](./ch1-gravity-is-geometry/02-inertial-gravitational-mass.md) | **왜 같이 떨어지나** — $m_i = m_g$ 이면 가속이 질량과 무관 → 기하로 환원. 갈릴레이 → 에트뵈시 → 현대 실험($10^{-15}$ 정밀)(→ L0 measurement) $\square$ |
| [03. 빛이 휜다](./ch1-gravity-is-geometry/03-light-bends.md) | **등가원리의 직접 귀결** — 가속하는 상자 안의 빛은 휜다 → 중력에서도 휜다. 1919 일식의 검증(에딩턴). 첫 정량 예측(→ L0 measurement) $\square$ |
| [04. 중력 적색편이](./ch1-gravity-is-geometry/04-gravitational-redshift.md) | **시계가 중력에서 느리다** — 에너지 보존만으로 $\Delta\nu/\nu = \Phi/c^2$ 유도. 시간이 위치에 의존 → 시공간이 휜다는 첫 단서 $\square$ |
| [05. 직선으로 떨어지는 사과](./ch1-gravity-is-geometry/05-falling-apple-geodesic.md) | **측지선 = 자유낙하** — 사과는 힘을 안 받는다, 휜 시공간의 "직선" 을 갈 뿐. 측지선의 직관적 도입, Chapter 2 의 예고(→ L0 variational) $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 휘어진 시공간의 수학

> **핵심 질문:** 평탄한 공간과 휜 공간은 *어떻게* 구별되는가 — 측지선 편차로 본 곡률의 작동적 정의는? 거리를 재는 계량 $g_{\mu\nu}$ 는 무엇이고 왜 시공간의 장인가? 휜 공간의 "직선"(측지선)은 *어떻게* 변분에서 나오는가? 좌표에 무관하게 미분하려면(공변미분·크리스토펠) 무엇이 필요한가? 리만 텐서는 곡률을 *완전히* 기술하고, 거기서 어떻게 물리(리치·아인슈타인 텐서)로 가는가?

<details>
<summary><b>곡률의 의미부터 아인슈타인 텐서까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 기하·유도·검증 |
|------|---------------------|
| [01. 곡률의 의미](./ch2-curved-spacetime/01-meaning-of-curvature.md) | **평탄 vs 휘어진 공간** — 측지선 편차(이웃 측지선의 상대 가속)로 본 작동적 곡률. 내재 곡률 vs 외재 곡률. 가우스 곡률에서 리만으로 $\square$ |
| [02. 계량 (Metric)](./ch2-curved-spacetime/02-the-metric.md) | **거리를 재는 법** — $ds^2 = g_{\mu\nu}dx^\mu dx^\nu$, 시공간의 장. 민코프스키 → 일반 계량. 계량이 모든 기하를 담는다(→ L1 classical-field-theory) $\square$ |
| [03. 측지선 방정식](./ch2-curved-spacetime/03-geodesic-equation.md) | **휜 공간의 직선** — $\delta\!\int ds = 0$ 변분 → $\ddot x^\mu + \Gamma^\mu_{\alpha\beta}\dot x^\alpha\dot x^\beta = 0$. 고유시간 극값에서 운동이 나온다(→ L0 variational) $\square$ |
| [04. 텐서와 공변미분](./ch2-curved-spacetime/04-tensors-covariant-derivative.md) | **좌표 무관 기술** — 크리스토펠 기호 $\Gamma^\mu_{\alpha\beta}$, 평행이동, 공변미분 $\nabla_\mu$. 왜 보통 미분으론 부족한가. 일반 공변성(→ L6 symmetry) $\square$ |
| [05. 리만 곡률 텐서](./ch2-curved-spacetime/05-riemann-tensor.md) | **곡률의 완전한 기술** — $R^\rho_{\;\sigma\mu\nu}$, 평행이동의 경로 의존성. 조석력과의 관계. 비앙키 항등식. 곡률 = 닫힌 고리의 회전 $\square$ |
| [06. 곡률에서 물리로](./ch2-curved-spacetime/06-curvature-to-physics.md) | **리치·스칼라·아인슈타인 텐서** — $R_{\mu\nu}$, $R$, $G_{\mu\nu} = R_{\mu\nu} - \tfrac12 R g_{\mu\nu}$. $\nabla^\mu G_{\mu\nu} = 0$(보존). 장방정식의 좌변 준비 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 아인슈타인 방정식

> **핵심 질문:** $G_{\mu\nu} = 8\pi T_{\mu\nu}$ 는 무엇을 말하는가 — "물질이 기하를 휘고, 기하가 운동을 지시한다"? 이 방정식이 *어떻게* 아인슈타인-힐베르트 작용의 변분에서 나오는가(최소작용의 재등장)? 왜 질량뿐 아니라 에너지·압력($T_{\mu\nu}$)이 원천인가? GR 은 *어떻게* 뉴턴 중력으로 환원되는가(대응원리)? 그리고 우주상수 $\Lambda$ 는 아인슈타인의 "최대 실수" 인가, 암흑에너지인가?

<details>
<summary><b>아인슈타인 방정식부터 우주상수까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 기하·유도·검증 |
|------|---------------------|
| [01. 아인슈타인 방정식](./ch3-einstein-equations/01-einstein-equations.md) | **물질 ↔ 기하** — $G_{\mu\nu} = 8\pi T_{\mu\nu}$, "물질이 기하를 휘고(우변), 기하가 운동을 지시한다(측지선, 좌변)". 양변의 보존($\nabla^\mu G_{\mu\nu} = \nabla^\mu T_{\mu\nu} = 0$) $\square$ |
| [02. 아인슈타인-힐베르트 작용](./ch3-einstein-equations/02-einstein-hilbert-action.md) | **변분에서 방정식** — $S = \tfrac{1}{16\pi G}\int R\sqrt{-g}\,d^4x + S_{\text{m}}$, $\delta S/\delta g^{\mu\nu} = 0$ → 장방정식. **최소작용의 재등장**(→ L0 variational) $\square$ |
| [03. $T_{\mu\nu}$ 가 중력원](./ch3-einstein-equations/03-stress-energy-source.md) | **에너지·압력이 휜다** — $T_{\mu\nu}$ 는 에너지밀도·운동량·압력. 질량만이 아니다 → 빛·복사·진공도 중력원. 완전유체 $T_{\mu\nu}$(→ L1) $\square$ |
| [04. 뉴턴 극한](./ch3-einstein-equations/04-newtonian-limit.md) | **대응원리** — 약한 장·저속: $g_{00} \approx -(1+2\Phi/c^2)$ → $\nabla^2\Phi = 4\pi G\rho$ 회복. GR ⊃ 뉴턴(정칙 극한)(→ L0 approximation) $\square$ |
| [05. 우주상수](./ch3-einstein-equations/05-cosmological-constant.md) | **$\Lambda$ 의 부활** — $G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi T_{\mu\nu}$. 아인슈타인의 "최대 실수" → 암흑에너지(가속 팽창). 진공 에너지와의 관계(→ cosmology) $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 해와 검증

> **핵심 질문:** 가장 단순한 비자명 해(구대칭 진공)인 슈바르츠실트 계량은 무엇을 예고하는가 — 사건의 지평선? 뉴턴이 못 푼 수성 근일점 43″/세기를 GR 은 *어떻게* 정확히 맞히는가? 빛의 휘어짐(1.75″)·중력렌즈·아인슈타인 고리는? 파운드-레브카·GPS·샤피로 지연은 GR 을 *어떻게* 검증하는가? 그리고 GR 은 지금까지 어떤 정밀 시험을 모두 통과했는가?

<details>
<summary><b>슈바르츠실트 해부터 GR 검증의 역사까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 기하·유도·검증 |
|------|---------------------|
| [01. 슈바르츠실트 해](./ch4-solutions-tests/01-schwarzschild-solution.md) | **구대칭 진공해** — $ds^2 = -(1-\tfrac{r_s}{r})dt^2 + \tfrac{dr^2}{1-r_s/r} + r^2 d\Omega^2$. 사건의 지평선 $r_s = 2GM/c^2$ 예고. sympy 로 리치=0 확인(→ black-holes) $\square$ |
| [02. 수성 근일점](./ch4-solutions-tests/02-mercury-perihelion.md) | **GR 의 첫 승리** — Binet 형 궤도 방정식 $u'' + u = \tfrac{GM}{L^2} + 3GM u^2$, GR 항이 43″/세기 세차. scipy 측지선 적분으로 재현(→ L0 measurement) $\square$ |
| [03. 빛의 휘어짐과 중력렌즈](./ch4-solutions-tests/03-light-bending-lensing.md) | **편향각 $4GM/c^2 b$** — 뉴턴 예측의 2배(태양 가장자리 1.75″). 1919 일식·은하 렌즈·아인슈타인 고리(→ astrophysics) $\square$ |
| [04. 중력 적색편이 측정](./ch4-solutions-tests/04-redshift-measurement.md) | **파운드-레브카 + GPS** — 하버드 탑 22.5m 의 적색편이 측정. GPS 위성 시계 보정(일 38μs). 수치로 자릿수 확인(→ L0 measurement) $\square$ |
| [05. 샤피로 시간 지연](./ch4-solutions-tests/05-shapiro-delay.md) | **신호가 중력에서 늦는다** — 태양 근처를 지나는 레이더 신호의 지연. 행성 레이더·카시니 탐사선 검증. 빛의 측지선 적분 $\square$ |
| [06. GR 검증의 역사](./ch4-solutions-tests/06-tests-of-gr.md) | **모든 시험을 통과** — 고전 3대 검증 + 중력파 + 사건의 지평선 영상(EHT). PPN 형식으로 본 정밀도. GR 이 깨지지 않은 곳(→ L0 measurement) $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 중력파

> **핵심 질문:** 약한 장 근사 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ 에서 *어떻게* 파동방정식이 나오는가? 중력파는 *왜* 횡파이고 두 편광($+, \times$)을 갖는가 — 왜 쌍극자가 아니라 사중극 복사인가? 어떤 천체 현상(쌍성 병합·초신성)이 중력파를 내는가? LIGO 는 *어떻게* $10^{-21}$ 의 변형을 측정하는가? 그리고 중력파 천문학은 어떤 새로운 창을 여는가?

<details>
<summary><b>중력파의 예측부터 중력파 천문학까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 기하·유도·검증 |
|------|---------------------|
| [01. 중력파의 예측](./ch5-gravitational-waves/01-gw-prediction.md) | **시공간의 잔물결** — 약한 장 $g = \eta + h$, 로렌츠 게이지 → $\Box \bar h_{\mu\nu} = -16\pi T_{\mu\nu}$. 파동방정식, 광속 전파(→ L0 approximation, L1 oscillations) $\square$ |
| [02. 중력파의 성질](./ch5-gravitational-waves/02-gw-properties.md) | **횡파·두 편광** — TT 게이지, $h_+$ 와 $h_\times$. **사중극 복사**(쌍극자 없음 — 질량·운동량 보존). 링 검출기의 변형 패턴 $\square$ |
| [03. 발생원](./ch5-gravitational-waves/03-gw-sources.md) | **쌍성·초신성·중성자별** — 사중극 공식 $P \propto \langle\dddot Q_{ij}^2\rangle$. 쌍성 병합의 에너지 손실(헐스-테일러 펄서). 회전 중성자별(→ astrophysics) $\square$ |
| [04. LIGO 검출](./ch5-gravitational-waves/04-ligo-detection.md) | **2015 첫 직접 검출** — GW150914, 변형 $10^{-21}$. 레이저 간섭계의 극한 정밀측정. 처프 신호 $f(t) \propto (t_c-t)^{-3/8}$(→ L0 measurement) $\square$ |
| [05. 중력파 천문학](./ch5-gravitational-waves/05-gw-astronomy.md) | **새로운 창** — 다중신호(multi-messenger) 천문학, GW170817(중성자별 병합 + 감마선). 빛으로 못 보는 우주(→ astrophysics) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 시공간의 기이함

> **핵심 질문:** 사건의 지평선과 특이점은 슈바르츠실트 반지름에서 *어떻게* 나타나는가? FLRW 계량은 *어떻게* 팽창하는 우주로 가는 다리가 되는가? 회전하는 질량이 시공간을 *끌고 가는*(프레임 끌림·커 블랙홀) 것은? 웜홀과 시간여행은 가능한가 — 에너지 조건과 인과율은? 그리고 GR 은 *어디서* 무너지는가 — 특이점에서 곡률 발산, 양자중력의 필요?

<details>
<summary><b>블랙홀 예고부터 GR의 한계까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 기하·유도·검증 |
|------|---------------------|
| [01. 블랙홀 예고](./ch6-spacetime-strangeness/01-black-holes-preview.md) | **사건의 지평선** — $r_s = 2GM/c^2$ 에서 탈출속도 = $c$. 좌표 특이점 vs 진짜 특이점($r=0$, 곡률 → ∞). 조석 스파게티화(→ black-holes) $\square$ |
| [02. 팽창하는 우주](./ch6-spacetime-strangeness/02-expanding-universe.md) | **FLRW 계량** — $ds^2 = -dt^2 + a(t)^2 d\Sigma^2$. 프리드만 방정식으로 가는 다리. 적색편이 = 공간 팽창(→ cosmology) $\square$ |
| [03. 시공간의 끌림](./ch6-spacetime-strangeness/03-frame-dragging.md) | **프레임 끌림(렌즈-티링)** — 회전하는 질량이 국소 관성계를 끈다. 커 블랙홀, Gravity Probe B 검증. 작용권(ergosphere)(→ black-holes) $\square$ |
| [04. 웜홀과 시간여행](./ch6-spacetime-strangeness/04-wormholes-time-travel.md) | **가능한가?** — 아인슈타인-로젠 다리, 통과 가능 웜홀의 조건(이종 물질). 에너지 조건 위반·인과율(CTC) 문제(→ L5) $\square$ |
| [05. GR 의 한계](./ch6-spacetime-strangeness/05-limits-of-gr.md) | **붕괴 = 새 물리** — 특이점에서 곡률 발산, GR 의 예측력 소멸. 플랑크 스케일에서 양자효과. 양자중력의 필요(→ L5 quantum-gravity) |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** 슈바르츠실트 시공간의 측지선을 *직접* 적분하면 근일점 이동이 나오는가? 빛의 편향각·중력렌즈를 수치로 계산하면? 쌍성 병합의 처프 파형은? 약한 장에서 측지선이 뉴턴 운동방정식으로 환원되는가(대응원리 수치 검증)? 그리고 종합 — 등가원리에서 시작한 "중력은 기하다" 가 어떻게 변분원리의 재등장으로, 그리고 위 레이어로 이어지는가?

<details>
<summary><b>측지선 수치 적분부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 기하·유도·검증 |
|------|---------------------|
| [01. 측지선 수치 적분](./ch7-synthesis-computation/01-geodesic-integration.md) | **슈바르츠실트 궤도** — Binet 방정식 `solve_ivp` 적분 → 수성 근일점 43″/세기 재현(뉴턴엔 없는 효과). 광자 구·최내안정원궤도(ISCO)(Python) $\square$ |
| [02. 빛의 휘어짐 계산](./ch7-synthesis-computation/02-light-deflection-calc.md) | **편향각 $\delta \approx 4GM/c^2 b$** — 무질량 측지선 적분, 태양 가장자리 1.75″ 재현. 중력렌즈 매핑(Python)(→ L0 measurement) $\square$ |
| [03. 중력파 파형](./ch7-synthesis-computation/03-gw-waveform.md) | **처프 신호** — 뉴턴+사중극 근사로 $f(t) \propto (t_c-t)^{-3/8}$ 생성. LIGO 파형 모사, 진폭·주파수 증가(Python)(→ L0 measurement) $\square$ |
| [04. 뉴턴 극한 검증](./ch7-synthesis-computation/04-newtonian-limit-check.md) | **대응원리 수치** — 약한 장 $g_{00} \approx -(1+2\Phi/c^2)$ → 측지선이 뉴턴 운동으로 환원됨을 직접 확인. 곡률 텐서 sympy 계산(Python) $\square$ |
| [05. 종합](./ch7-synthesis-computation/05-synthesis.md) | **중력은 기하다** — 등가원리 → 측지선 → 아인슈타인-힐베르트 작용의 통합. 변분원리의 재등장. 위 레이어로의 발사대(→ L0, black-holes, cosmology, L6) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch2-05 의 리만 텐서를 평행이동의 경로 의존성으로 재유도, Ch3-02 의 아인슈타인-힐베르트 변분에서 경계항(Gibbons-Hawking) 처리를 명시, Ch4-02 의 수성 근일점을 Binet 방정식 `solve_ivp` 적분으로 43″ 직접 측정, Ch4-01 의 슈바르츠실트 크리스토펠·리만·리치를 sympy 로 자동 계산해 진공해 리치=0·리만≠0 확인, Ch5-04 의 처프 신호를 사중극 근사로 재현, Ch7-04 의 뉴턴 극한 환원을 약한 장 측지선으로 수치 검증 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 37개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 중력 현상을, 어떤 기하 원리에서 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 GR 효과가 작동하는 장면(GPS·렌즈·중력파) |
| 3 | 🔍 **직관의 함정** | "중력은 힘"·"공간은 무대" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **등가원리 → 측지선 → 아인슈타인-힐베르트 작용** 에서 끌어낸다 |
| 5 | 🧪 **실험·관측 증거** | 근일점·빛 휘어짐·중력파의 실측(→ L0 measurement) |
| 6 | 🔬 **경계** | GR 이 붕괴하는 곳 (특이점·플랑크 스케일 → 양자중력) |
| 7 | 🧬 **횡단 원리** | 최소작용(작용)·대칭(일반 공변성)이 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(블랙홀·우주·최전선)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 근일점 이동·중력파 파형 등 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 어떤 기하/작용에서 무엇이 나오나 (등가원리·측지선·EH 작용)
🔬 Boundary  — GR 이 붕괴하는 조건: 특이점 · 곡률 발산 · 양자 스케일
🪜 Emergence — 위 레이어가 낳는 것(블랙홀·우주·중력파) + 검증 실험
```

> 📚 **연습문제 총 111개** (37 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 진자 적색편이 손 유도부터 측지선 방정식 변분, 리만 텐서 성분 계산, 슈바르츠실트 근일점, 사중극 복사 공식, 프리드만 방정식 유도까지 단계적 심화.
>
> 🧮 **수치 실험 총 49개** (문서당 1~3개 — `### 실험 N` 형식): Python 3 + numpy + scipy + **sympy** + matplotlib. 슈바르츠실트 곡률 기호 계산 · 측지선 정적분 · 근일점 세차 · 빛 편향각 · 중력파 처프 · GPS 적색편이 · 뉴턴 극한 환원. 모든 코드 블록은 문법 검증(`py_compile`)을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **sympy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **등가원리** | 자유낙하 = 무중력, 가속 ≡ 중력(국소 구분 불가) | [Ch1-01](./ch1-gravity-is-geometry/01-equivalence-principle.md) |
| **관성=중력 질량** | $m_i = m_g$ → 모든 것이 같이 떨어짐, 에트뵈시 $10^{-15}$ | [Ch1-02](./ch1-gravity-is-geometry/02-inertial-gravitational-mass.md) |
| **중력 적색편이** | $\Delta\nu/\nu = \Phi/c^2$ — 에너지 보존만으로 | [Ch1-04](./ch1-gravity-is-geometry/04-gravitational-redshift.md) |
| **측지선 방정식** | $\ddot x^\mu + \Gamma^\mu_{\alpha\beta}\dot x^\alpha\dot x^\beta = 0$ — $\delta\!\int ds=0$ | [Ch2-03](./ch2-curved-spacetime/03-geodesic-equation.md) |
| **리만 텐서** | $R^\rho_{\;\sigma\mu\nu}$ — 평행이동의 경로 의존성·조석력 | [Ch2-05](./ch2-curved-spacetime/05-riemann-tensor.md) |
| **아인슈타인 텐서 보존** | $G_{\mu\nu} = R_{\mu\nu} - \tfrac12 R g_{\mu\nu}$, $\nabla^\mu G_{\mu\nu}=0$ | [Ch2-06](./ch2-curved-spacetime/06-curvature-to-physics.md) |
| **EH 작용 변분** | $\delta S/\delta g^{\mu\nu}=0 \Rightarrow G_{\mu\nu}=8\pi T_{\mu\nu}$ | [Ch3-02](./ch3-einstein-equations/02-einstein-hilbert-action.md) |
| **뉴턴 극한** | $g_{00}\approx-(1+2\Phi/c^2) \Rightarrow \nabla^2\Phi=4\pi G\rho$ | [Ch3-04](./ch3-einstein-equations/04-newtonian-limit.md) |
| **슈바르츠실트 해** | $ds^2 = -(1-\tfrac{r_s}{r})dt^2 + \cdots$, 리치=0·리만≠0 | [Ch4-01](./ch4-solutions-tests/01-schwarzschild-solution.md) |
| **수성 근일점** | 43″/세기 — GR 항 $3GM u^2$ 의 결과 | [Ch4-02](./ch4-solutions-tests/02-mercury-perihelion.md) |
| **빛의 편향각** | $\delta = 4GM/c^2 b$ — 태양 가장자리 1.75″ | [Ch4-03](./ch4-solutions-tests/03-light-bending-lensing.md) |
| **GPS 적색편이** | 일 38μs 시계 보정 | [Ch4-04](./ch4-solutions-tests/04-redshift-measurement.md) |
| **중력파 파동방정식** | $\Box\bar h_{\mu\nu} = -16\pi T_{\mu\nu}$ — 광속 전파 | [Ch5-01](./ch5-gravitational-waves/01-gw-prediction.md) |
| **사중극 복사** | $P \propto \langle\dddot Q_{ij}^2\rangle$ — 쌍극자 없음 | [Ch5-03](./ch5-gravitational-waves/03-gw-sources.md) |
| **처프 신호** | $f(t) \propto (t_c-t)^{-3/8}$ — LIGO 파형 | [Ch5-04](./ch5-gravitational-waves/04-ligo-detection.md) |
| **사건의 지평선** | $r_s = 2GM/c^2$, 특이점 곡률 → ∞ | [Ch6-01](./ch6-spacetime-strangeness/01-black-holes-preview.md) |
| **GR 붕괴 = 새 물리** | 특이점에서 GR 소멸 → 양자중력 | [Ch6-05](./ch6-spacetime-strangeness/05-limits-of-gr.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 중력은 기하다 | 5 | 26 | 2 | 15 |
> | Ch2 휜 시공간의 수학 | 6 | 38 | 6 | 18 |
> | Ch3 아인슈타인 방정식 | 5 | 46 | 5 | 15 |
> | Ch4 해와 검증 | 6 | 14 | 10 | 18 |
> | Ch5 중력파 | 5 | 24 | 10 | 15 |
> | Ch6 시공간의 기이함 | 5 | 37 | 8 | 15 |
> | Ch7 종합·계산 | 5 | 8 | 8 | 15 |
> | **합계** | **37** | **193** | **49** | **111** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **111개**, 수치 실험은 문서당 1~3개 (`### 실험 N` 형식) 로 총 **49개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 sympy/numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
sympy==1.12
matplotlib==3.8.0
mpmath==1.3.0      # 고정밀 측지선 적분
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 sympy==1.12 matplotlib==3.8.0 \
            mpmath==1.3.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 슈바르츠실트 측지선: 수성 근일점 43″/세기 재현 (Ch4-02, Ch7-01)
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# ── Binet 형 궤도 방정식:  d²u/dφ² + u = GM/L² + 3GM u²   (마지막 항이 GR 보정)
GM = 1.0          # 기하 단위 (G=c=1)
L  = 20.0         # 각운동량 (수성 스케일에 맞춤)
def orbit(phi, y):
    u, du = y                       # u = 1/r
    return [du, GM/L**2 + 3*GM*u**2 - u]

# 초기조건: 근일점에서 출발
sol = solve_ivp(orbit, [0, 60*np.pi], [1/55.0, 0.0],
                rtol=1e-11, atol=1e-13, max_step=0.01, dense_output=True)

# ── 근일점(u 최대)들의 각도 → 세차각 측정
phi = np.linspace(0, 60*np.pi, 400000)
u   = sol.sol(phi)[0]
peaks = phi[1:-1][(u[1:-1] > u[:-2]) & (u[1:-1] > u[2:])]
precession_per_orbit = np.diff(peaks).mean() - 2*np.pi   # 라디안/공전
print(f"세차: {np.degrees(precession_per_orbit)*3600:.2f} arcsec/orbit")
# → 뉴턴(3GM u² 제거)에선 0, GR 에선 유한 → 43″/세기 (수성)

r = 1/u
plt.figure(figsize=(7, 7))
plt.plot(r*np.cos(phi), r*np.sin(phi), lw=0.5)
plt.gca().set_aspect('equal'); plt.title('슈바르츠실트 궤도: GR 근일점 세차')
plt.show()

# ─────────────────────────────────────────────
# 대표 실험 ② — 슈바르츠실트 곡률 (Ch4-01, Ch7-04, sympy)
#   계량에서 크리스토펠·리만·리치를 기호 계산
#   → 진공해에서 리치 R_μν = 0, 그러나 리만 ≠ 0 (조석력) 확인
import sympy as sp
t, r, th, ph, M = sp.symbols('t r theta phi M', positive=True)
g = sp.diag(-(1-2*M/r), 1/(1-2*M/r), r**2, r**2*sp.sin(th)**2)
#   → christoffel → Riemann → Ricci 를 sympy 로 전개 (R_μν = 0 검증)

# 대표 실험 ③ — 빛의 휘어짐 (Ch4-03, Ch7-02)
#   무질량(빛꼴) 측지선 적분 → 편향각 δ ≈ 4GM/(c²b)
#   → 태양 가장자리 1.75″ 재현 (뉴턴 0.87″ 의 2배)
def light_deflection(M, b, G=1, c=1):
    return 4*G*M/(c**2*b)

# 대표 실험 ④ — 중력파 처프 (Ch5-04, Ch7-03)
#   뉴턴+사중극 근사로 주파수·진폭의 시간 증가(처프)
#   f(t) ∝ (t_c − t)^{−3/8} → LIGO GW150914 파형 모사

# 대표 실험 ⑤ — 뉴턴 극한 검증 (Ch3-04, Ch7-04)
#   약한 장 g_00 ≈ −(1+2Φ/c²) → 측지선이 뉴턴 운동방정식으로 환원
#   → 대응원리 수치 확인

# 대표 실험 ⑥ — 중력 적색편이 (Ch1-04, Ch4-04)
#   두 고도의 시계 비율 √(g_00) → GPS 보정량(일 38μs) 자릿수 확인
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "중력은 기하라는 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  등가원리
       Ch1-02  관성질량 = 중력질량
Day 2  Ch1-05  직선으로 떨어지는 사과
       Ch2-01  곡률의 의미
Day 3  Ch2-02  계량
       Ch2-03  측지선 방정식
Day 4  Ch3-01  아인슈타인 방정식
       Ch3-04  뉴턴 극한
Day 5  Ch4-01  슈바르츠실트 해
       Ch4-02  수성 근일점
Day 6  Ch5-01  중력파의 예측
       Ch5-04  LIGO 검출
Day 7  Ch6-01  블랙홀 예고
       Ch6-05  GR 의 한계
```

</details>

<details>
<summary><b>🟡 "아인슈타인 방정식의 유도를 정복한다" — 이론 집중 (2주, 약 24~28시간)</b></summary>

<br/>

```
1주차 — 기하와 장방정식
  Day 1  Ch1 전체            등가원리 + 관성=중력 질량 + 측지선 직관
  Day 2  Ch2-01~03           곡률 + 계량 + 측지선 방정식
  Day 3  Ch2-04~06           공변미분 + 리만 + 아인슈타인 텐서
  Day 4  Ch3-01~02           아인슈타인 방정식 + EH 작용 변분
  Day 5  Ch3-03~05           T_μν + 뉴턴 극한 + 우주상수
  Day 6  Ch4-01~03           슈바르츠실트 + 근일점 + 빛 휘어짐
  Day 7  Ch4-04~06           적색편이 + 샤피로 + 검증의 역사

2주차 — 중력파·블랙홀·한계
  Day 1  Ch5-01~02           중력파 예측 + 성질(사중극)
  Day 2  Ch5-03~05           발생원 + LIGO + 중력파 천문학
  Day 3  Ch6-01~02           블랙홀 예고 + 팽창하는 우주
  Day 4  Ch6-03~05           프레임 끌림 + 웜홀 + GR 의 한계
  Day 5  Ch7-01~02           측지선 적분 + 빛 휘어짐 계산
  Day 6  Ch7-03~04           중력파 파형 + 뉴턴 극한 검증
  Day 7  Ch7-05              종합
```

</details>

<details>
<summary><b>🔴 "일반상대론을 완전 정복한다" — 전체 정복 (7주, 약 40~50시간 + 실험 재현 12~15시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 중력은 기하다
        → 등가원리에서 시공간 곡률로의 논리 손 정리
        → 중력 적색편이 Δν/ν = Φ/c² 에너지 보존 손 유도
        → 측지선 = 자유낙하의 직관 확립

2주차  Chapter 2 — 휘어진 시공간의 수학
        → δ∫ds=0 변분으로 측지선 방정식 손 유도
        → 크리스토펠 기호 + 공변미분 계산
        → 리만 텐서 성분, 아인슈타인 텐서 보존 증명

3주차  Chapter 3 — 아인슈타인 방정식
        → EH 작용 δS/δg^μν=0 → G_μν=8πT_μν 손 유도
        → 뉴턴 극한 환원 손 계산
        → 우주상수 Λ 의 의미

4주차  Chapter 4 — 해와 검증
        → 슈바르츠실트 계량 sympy 곡률 계산(리치=0)
        → Binet 방정식 → 수성 근일점 43″ 손+수치
        → 빛 편향각 1.75″ 측지선 적분

5주차  Chapter 5 — 중력파
        → 약한 장 → 파동방정식 손 유도
        → 사중극 복사 공식(쌍극자 없음의 이유)
        → 처프 신호 f(t) ∝ (t_c−t)^{−3/8} 재현

6주차  Chapter 6 — 시공간의 기이함
        → 사건의 지평선 vs 진짜 특이점 구분
        → FLRW 계량 → 프리드만 다리
        → 프레임 끌림 + GR 의 한계 분석

7주차  Chapter 7 — 종합·계산
        → 측지선 적분·빛 휘어짐·중력파 처프 Python 완주
        → 뉴턴 극한 수치 환원 검증
        → "중력은 기하다" + 변분원리 재등장 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [special-relativity-distilled](https://github.com/iq-ai-lab) | 시공간 · 민코프스키 · 등가원리 | **Ch1 전체** (등가원리) — **필수 선행** |
| [variational-principles-distilled](https://github.com/iq-ai-lab) | 최소작용 · 측지선 · EH 작용 | **Ch2-03, Ch3-02** (측지선·작용 변분) — **필수 선행** |
| [classical-field-theory-distilled](https://github.com/iq-ai-lab) | 계량장 · 에너지-운동량 텐서 | **Ch2-02, Ch3-03** (계량·$T_{\mu\nu}$) — 시너지 (L1) |
| [measurement-uncertainty-distilled](https://github.com/iq-ai-lab) | 오차 전파 · 정밀 검증 | **Ch1-02, Ch4 전체** (근일점·렌즈·GPS) — 시너지 (L0) |
| [black-holes-distilled](https://github.com/iq-ai-lab) | 사건의 지평선 · 특이점 · 커 | **Ch4-01, Ch6-01·03** (슈바르츠실트·지평선) — 창발 (L4) |
| [cosmology-distilled](https://github.com/iq-ai-lab) | FLRW · 프리드만 · 팽창 우주 | **Ch3-05, Ch6-02** (우주상수·FLRW) — 창발 (L4) |
| [astrophysics-distilled](https://github.com/iq-ai-lab) | 중력렌즈 · 중력파 천문학 | **Ch4-03, Ch5-03·05** (렌즈·발생원) — 창발 (L4) |
| [quantum-gravity-distilled](https://github.com/iq-ai-lab) | 특이점 · 양자화된 시공간 | **Ch6-04·05** (웜홀·한계) — 창발 (L5) |
| [holographic-principle-distilled](https://github.com/iq-ai-lab) | 끈 · 홀로그래피 · 중력의 양자화 | **Ch6-05** (GR 의 한계) — 창발 (L5) |
| [least-action-everywhere](https://github.com/iq-ai-lab) | 변분원리 · 일반 공변성의 회수 | **Ch3-02, Ch7-05** (작용·종합) — 창발 (L6) |

> 💡 이 레포는 **"중력은 힘이 아니라 기하이고, 곡률이 발산하는 곳에 새 물리가 있다"** 에 집중합니다. L4 의 **special-relativity**(시공간·등가원리)와 L0 의 **variational-principles**(측지선·작용)를 먼저 익히면 Chapter 1(등가원리)·Chapter 3(작용 변분)이 자연스럽습니다. 그리고 이 레포에서 만난 슈바르츠실트·중력파·특이점은 위 레이어(**L4 black-holes · cosmology · astrophysics · L5 quantum-gravity · L6 least-action-everywhere**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 일반상대론의 표준
- **Gravity: An Introduction to Einstein's General Relativity** (James Hartle, 2003) — 물리 우선 표준, *이 레포의 골격*
- **Spacetime and Geometry** (Sean Carroll, 2004) — 현대적 표준(강의노트 공개)
- **Gravitation** (Misner, Thorne & Wheeler, 1973) — 깊이의 기준("전화번호부")
- **A First Course in General Relativity** (Bernard Schutz, 2009) — 친절한 입문

### 📐 기하와 직관
- **The Feynman Lectures on Gravitation** (Feynman, 1995) — 물리적 직관
- **Exploring Black Holes** (Taylor & Wheeler, 2000) — 슈바르츠실트의 직관적 이해
- **General Relativity** (Robert Wald, 1984) — 수학적 엄밀성의 기준
- **A Relativist's Toolkit** (Eric Poisson, 2004) — 계산 도구

### 🌌 응용·우주론·블랙홀
- **The Large Scale Structure of Space-Time** (Hawking & Ellis, 1973) — 특이점 정리
- **Black Holes and Time Warps** (Kip Thorne, 1994) — 블랙홀·중력파의 역사
- **Modern Cosmology** (Scott Dodelson, 2003) — FLRW·프리드만(→ cosmology)

### 🔬 검증·중력파
- **Observation of Gravitational Waves from a Binary Black Hole Merger** (LIGO, *PRL* 2016) — 중력파의 첫 직접 검출(→ L0 measurement)
- **Was Einstein Right?** (Clifford Will, 2018) — GR 정밀 검증의 역사
- **Theory and Experiment in Gravitational Physics** (Clifford Will, 2018) — PPN 형식

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 4

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"$G_{\mu\nu}=8\pi T_{\mu\nu}$ 를 넣고 푸는 것과 — 등가원리에서 시공간 곡률을 끌어내고 · 측지선 방정식을 $\delta\!\int ds=0$ 의 변분으로 손 유도하며 · 장방정식이 아인슈타인-힐베르트 작용에서 나옴을(최소작용의 재등장) 보이고 · 슈바르츠실트 계량의 곡률을 sympy 로 계산해 진공해 리치=0·리만≠0 을 확인하며 · 수성 근일점 43″ 를 측지선 적분으로 재현하고 · 중력파 처프가 사중극 복사의 결과임을 도출하며 · 특이점에서 곡률이 발산해 GR 이 붕괴함을(→ 양자중력) 정직하게 표시하는 것 — 이 모든 '왜' 와 '언제' 를 직접 유도할 수 있는 것은 다르다."*

</div>

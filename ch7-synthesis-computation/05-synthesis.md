# ⚛️ 종합 — 중력은 기하다

*등가원리에서 아인슈타인-힐베르트 작용까지, 그리고 변분원리의 재등장에서 위 레이어로의 발사대까지 — "Derive, don't accept" 의 완성.*

---

## 🎯 핵심 질문

등가원리 하나에서 시작해 어떻게 시공간 곡률로, 측지선으로, 아인슈타인-힐베르트 작용으로, 중력파와 우주론으로 이어지는가? 그리고 이 레포가 끝나는 곳에서 무엇이 시작되는가?

이 문서는 Chapter 1~7 에서 유도한 모든 것을 **하나의 논리 흐름** 으로 연결한다. 공식의 나열이 아니라, 각 단계가 왜 불가피하며 이전 단계에서 어떻게 나왔는지를 보인다. 그리고 GR 이 스스로 자신의 경계를 알려주는 방식 — 특이점, 플랑크 스케일 — 에서 위 레이어로 향하는 화살표를 긋는다.

---

## 🌍 어디서 나타나나

**모든 곳**: 이 종합 문서가 다루는 "중력은 기하다" 는 주장은 추상적 철학이 아니다.

- GPS 위성의 시계 보정 (매일 38.4 μs) — 뉴턴 극한의 응용
- 수성 근일점 43″/세기 — GR 의 첫 번째 예측
- 태양 가장자리 빛 편향 1.75″ — 1919년 에딩턴의 검증
- LIGO 의 GW150914 처프 파형 — 시공간 잔물결의 직접 검출
- 블랙홀 그림자(EHT M87*) — 사건의 지평선의 영상
- FLRW 우주의 팽창 — 아인슈타인 방정식의 우주론적 해

이 모든 것이 하나의 원리 — **등가원리** — 에서 출발한다.

---

## 🔍 직관의 함정

**함정 1: "GR 은 특수하고 어렵다."**
GR 이 어려운 이유는 텐서 계산이 아니다. 어려운 이유는 **개념적 도약** 때문이다: "중력이 힘이 아니라 기하" 라는 것을 진정으로 받아들이면, 나머지는 자연스럽게 따라온다. 측지선, 크리스토펠 기호, 리만 텐서는 모두 "기하" 를 수식으로 쓰는 방법일 뿐이다.

**함정 2: "이 레포가 GR 을 완성한다."**
이 레포는 **고전 GR 의 완전한 유도** 를 목표로 한다. 그러나 GR 은 완성된 이론이 아니다. 특이점에서 예측력이 소멸하고, 플랑크 스케일에서 양자효과가 지배한다. GR 이 끝나는 곳에서 새 물리가 시작된다 — 이것이 이 레포가 정직하게 인정하는 경계다.

**함정 3: "변분원리는 수학 기교다."**
$\delta S = 0$ 에서 모든 운동 방정식이 나온다 — 측지선도, 아인슈타인 방정식도, 맥스웰 방정식도, 디랙 방정식도. 이것은 수학 기교가 아니라 **자연의 가장 깊은 구조** 다. "최소작용" 이 L0 variational-principles 에서 시작해 L4 GR 에서 재등장하고 L6 에서 다시 회수되는 것 — 이 반복이 물리의 통일성을 보여준다.

---

## ⚙️ 제1원리 유도 — 논리 사슬 전체

### 1단계: 등가원리 (Ch1)

아인슈타인의 "가장 행복한 생각": 자유낙하하는 관찰자는 중력을 느끼지 못한다.

$$
\text{자유낙하} = \text{무중력} \quad \Longleftrightarrow \quad \text{가속} \equiv \text{중력 (국소적)}
$$

귀결: 모든 것이 같이 떨어진다($m_i = m_g$, 에트뵈시 $10^{-15}$). 중력은 힘이 아니라 시공간의 성질이다.

**씨앗**: 가속하는 상자 안의 빛은 휜다 → 중력에서도 빛이 휜다 → 시공간이 휘어야 한다.

### 2단계: 계량과 측지선 (Ch2)

시공간을 기술하는 도구: 계량 $g_{\mu\nu}$, 고유거리 $ds^2 = g_{\mu\nu}dx^\mu dx^\nu$.

자유 물체는 "직선" 을 간다. 휜 공간에서 직선은 고유시간을 극대화하는 곡선:

$$
\delta \int ds = 0 \quad \Longrightarrow \quad \frac{d^2x^\mu}{d\tau^2} + \Gamma^\mu_{\alpha\beta}\frac{dx^\alpha}{d\tau}\frac{dx^\beta}{d\tau} = 0
$$

크리스토펠 기호 $\Gamma^\mu_{\alpha\beta}$ 는 계량의 미분으로 표현된다. 사과는 힘을 안 받는다 — 휜 시공간의 측지선을 갈 뿐이다.

곡률: 리만 텐서 $R^\rho{}_{\sigma\mu\nu}$ 는 이웃 측지선의 상대 가속(= 조석력)을 결정한다.

$$
\frac{D^2 \xi^\mu}{d\tau^2} = -R^\mu{}_{\nu\rho\sigma}\frac{dx^\nu}{d\tau}\frac{dx^\rho}{d\tau}\xi^\sigma
$$

### 3단계: 아인슈타인 방정식 (Ch3)

무엇이 시공간을 휘는가? 에너지-운동량 텐서 $T_{\mu\nu}$ — 질량, 에너지, 운동량, 압력 모두.

$$
G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu} = 8\pi G T_{\mu\nu}
$$

이 방정식은 어디서 오는가? 아인슈타인-힐베르트 작용의 변분:

$$
S = \frac{1}{16\pi G}\int R\sqrt{-g}\,d^4x + S_{\rm matter}, \qquad \frac{\delta S}{\delta g^{\mu\nu}} = 0 \quad \Longrightarrow \quad G_{\mu\nu} = 8\pi G T_{\mu\nu} \quad \square
$$

**최소작용의 재등장**: L0 에서 배운 $\delta S = 0$ 이 가장 큰 스케일 — 시공간 자체 — 에서 다시 나타난다.

### 4단계: 해와 검증 (Ch4)

가장 단순한 비자명 해: 구대칭 진공 → 슈바르츠실트 계량.

$$
ds^2 = -\left(1-\frac{r_s}{r}\right)c^2dt^2 + \frac{dr^2}{1-r_s/r} + r^2d\Omega^2, \qquad r_s = \frac{2GM}{c^2}
$$

이 계량에서 나오는 예측들:

| 예측 | 관측값 | 정밀도 |
|------|--------|--------|
| 수성 근일점 43″/세기 | $42.98'' \pm 0.04''$ | $< 0.1\%$ |
| 빛 편향 1.748″ (태양) | $1.752'' \pm 0.001''$ (VLBI) | $0.02\%$ |
| 파운드-레브카 적색편이 | 측정값 오차 $1\%$ 이내 | 1959년 |
| GPS 시계 보정 38.4 μs/일 | 일치 (GPS 설계에 내장) | $10^{-4}$ |
| 샤피로 지연 (카시니) | $1 + (2.1 \pm 2.3) \times 10^{-5}$ GR 예측 대비 | $10^{-5}$ |

### 5단계: 중력파 (Ch5)

약한 장 근사 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$: 파동방정식

$$
\Box \bar h_{\mu\nu} = -16\pi G T_{\mu\nu}
$$

해: 광속으로 전파하는 횡파, 두 편광($h_+$, $h_\times$), 사중극 복사.

처프 신호: $f(t) \propto (t_c - t)^{-3/8}$, LIGO GW150914 에서 2015년 9월 14일 직접 검출.

### 6단계: GR 의 경계 (Ch6)

$r = 2GM/c^2$ (사건의 지평선): 빛조차 탈출 못한다. $r = 0$ 에서 크레치만 스칼라 $K = 48G^2M^2/(c^4r^6) \to \infty$ — 진짜 특이점.

$$
\text{특이점에서} \quad R^\mu{}_{\nu\rho\sigma} \to \infty \quad \Longrightarrow \quad \text{GR 예측력 소멸} \quad \Longrightarrow \quad \text{양자중력 필요}
$$

이것이 GR 이 스스로 알려주는 경계다. GR 이 틀린 것이 아니라, GR 이 **적용 범위의 끝을 정직하게 표시** 한다.

---

## 🧪 실험·관측 증거

Chapter 7 에서 수치로 재현한 것들:

| 문서 | 재현한 관측 | Python 도구 |
|------|------------|-------------|
| 01 측지선 적분 | 수성 근일점 43.01 arcsec/세기 | `solve_ivp`, Binet ODE |
| 02 빛 편향 | 태양 가장자리 1.748 arcsec | `solve_ivp`, null geodesic |
| 03 중력파 파형 | GW150914 처프 $f\propto(t_c-t)^{-3/8}$ | 사중극 근사 |
| 04 뉴턴 극한 | GPS 38.7 μs/일, GR-뉴턴 $<10^{-6}\%$ | `sympy`, `solve_ivp` |

이 모든 수치 실험은 **동일한 원리** 에서 나온다: 등가원리 → 측지선 → 슈바르츠실트 계량.

---

## 🔬 경계

### GR 이 깨지는 세 가지 층

**층 1 — 특이점 ($r = 0$, FLRW $t = 0$)**: 곡률 무한대, GR 예측 불가. 이 안쪽에 무엇이 있는지 GR 은 말하지 못한다. 양자중력이 필요하다 (→ L5 quantum-gravity).

**층 2 — 플랑크 스케일 ($l_P \approx 10^{-35}$ m)**: 중력과 양자역학이 동등한 역할을 하는 스케일. $\hbar G/c^3 = l_P^2$. 여기서 시공간 자체의 양자 요동이 지배하며, 매끄러운 다양체(manifold) 가정이 깨질 수 있다.

**층 3 — 우주론적 스케일**: GR + $\Lambda$CDM 은 CMB 와 대규모 구조를 잘 설명하지만, 암흑에너지의 미시적 본성은 미결이다. 진공 에너지 밀도의 이론 예측과 관측값의 차이(120 자릿수)는 현대 물리학 최대의 수수께끼다.

---

## 🧬 횡단 원리 — 반복되는 패턴

### 변분원리가 세 번 나타난다

$$
\delta \int ds = 0 \;\; \Longrightarrow \;\; \text{측지선} \qquad (\text{물체의 운동})
$$

$$
\delta S_{\rm EH} = 0 \;\; \Longrightarrow \;\; G_{\mu\nu} = 8\pi T_{\mu\nu} \qquad (\text{장의 방정식})
$$

$$
\delta S_{\rm matter} = 0 \;\; \Longrightarrow \;\; \text{물질장 방정식} \qquad (\text{맥스웰, 디랙, ...})
$$

세 가지 모두 같은 형식 $\delta S = 0$ 에서 나온다. 이것이 L6 "least-action-everywhere" 의 핵심 주제다.

### 대칭 → 보존

| 대칭 | 보존량 |
|------|--------|
| 시간 병진 ($\partial_t g_{\mu\nu} = 0$) | 에너지 $E$ |
| 공간 회전 ($\partial_\phi g_{\mu\nu} = 0$) | 각운동량 $L$ |
| 일반 좌표 공변성 | $\nabla^\mu T_{\mu\nu} = 0$ (에너지-운동량 보존) |
| 비앙키 항등식 | $\nabla^\mu G_{\mu\nu} = 0$ |

뇨터 정리가 GR 에서 재등장한다 (→ L6 symmetry-everywhere).

### 스케일 분리 = 새 물리

모든 위대한 이론 전환은 **스케일 분리** 에서 온다:

$$
\text{뉴턴} \;\xrightarrow{v/c \to 1}\; \text{특수상대론} \;\xrightarrow{\nabla\Phi \neq 0}\; \text{일반상대론} \;\xrightarrow{l \to l_P}\; \text{양자중력}
$$

GR 은 뉴턴에서 "한 스케일 올라온" 이론이다. 양자중력은 GR 에서 "한 스케일 더 올라갈" 이론이다.

---

## 🪜 창발 — 위 레이어로의 발사대

```
                 이 레포 (L4 — General Relativity Distilled)
                         등가원리 → 측지선 → EH 작용
                                    │
           ┌───────────────┬─────────┴──────────┬───────────────────┐
           ▼               ▼                    ▼                   ▼
    [L4 Black Holes]  [L4 Cosmology]    [L4 Astrophysics]   [L5 Quantum Gravity]
    슈바르츠실트·커    FLRW·프리드만      중력렌즈·중력파      특이점 → 끈·홀로그래피
    특이점·증발·정보   팽창·가속·ΛΛ       다중신호 천문학       양자화된 시공간
    역설(→ L5)        암흑에너지(→ L5)   GW 천문학(→ L5)      루프 양자중력
           │               │                    │                   │
           └───────────────┴────────────────────┘                   │
                                    │                               │
                                    ▼                               ▼
                          [L6 Least-Action-Everywhere]    [L6 Symmetry-Everywhere]
                          δS=0 이 모든 곳에서 반복          일반 공변성·뇨터 회수
                          "왜 같은 구조가 반복되나"          "대칭이 보존을 낳는다"
```

### L4 블랙홀 물리 (→ black-holes-distilled)

이 레포의 슈바르츠실트 계량($r_s = 2GM/c^2$, ISCO $r=6M$, 광자 구 $r=3M$)은 블랙홀 물리의 출발점이다. 위 레이어에서는:

- **커 블랙홀**: 회전하는 블랙홀의 계량, 작용권, 펜로즈 과정
- **호킹 복사**: 양자 효과에 의한 블랙홀 증발 $T_H = \hbar c^3/(8\pi G M k_B)$
- **블랙홀 정보 역설**: 호킹 복사가 순수한가, 혼합 상태인가 (→ L5)
- **에르고스피어와 슈라이어 공식**: 블랙홀 열역학, $dM = T dS + \Omega dJ + \Phi dQ$

### L4 우주론 (→ cosmology-distilled)

FLRW 계량 $ds^2 = -dt^2 + a(t)^2 d\Sigma^2$ 에 아인슈타인 방정식을 적용하면 프리드만 방정식:

$$
H^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}
$$

위 레이어에서는 팽창하는 우주, CMB, 빅뱅, 구조 형성, 암흑에너지·암흑물질.

### L4 천체물리학 (→ astrophysics-distilled)

중력파 천문학(LIGO/Virgo/KAGRA), 중력렌즈(강한·약한·마이크로), 펄서 타이밍 배열(PTA), 감마선 폭발, 중성자별 상태 방정식.

### L5 양자중력 (→ quantum-gravity-distilled)

GR 의 특이점과 플랑크 스케일에서 필요한 이론: 루프 양자중력(LQG), 끈 이론, 홀로그래픽 원리(AdS/CFT). "시공간의 양자화" 란 무엇인가?

### L6 최소작용 + 대칭 (→ least-action-everywhere, symmetry-everywhere)

$\delta S = 0$ 가 뉴턴 역학(L0), 맥스웰 방정식(L1), GR(L4), 표준모형(L3) 에서 모두 나타난다. 이것이 물리의 통일성의 표현이다. 그리고 대칭 → 보존(뇨터)이 모든 레이어에서 반복된다.

---

## 📐 예측·반증 — GR 이 틀릴 수 있는 곳

GR 이 아직 **시험되지 않은** 영역:

1. **강한 등가원리 (SEP)**: 자기-중력 에너지도 동일하게 자유낙하하는가? 중성자별·블랙홀의 낙하를 $10^{-6}$ 이하로 검증한 실험이 아직 없다.

2. **우주론적 스케일**: $f(R)$ 중력, 스칼라-텐서 이론, 거대 스케일 수정 중력. CMB·BAO·약한 렌즈 데이터로 검증 중.

3. **중력의 양자 중첩**: 중력장을 중첩 상태에 놓을 수 있는가? 계획 중인 실험(AION, AEDGE) 이 검증 예정.

4. **블랙홀 정보 역설**: 호킹 복사의 정보 내용을 측정하면 단위 행렬 밀도 행렬인가, 혼합 상태인가?

---

## 🧮 수치 실험 — 종합 코드

```python
"""
GR Distilled Ch7 종합 — 한 화면에서 모든 핵심 결과 재현
1. 수성 근일점 (Binet ODE)
2. 빛 편향각 (해석 공식)
3. 처프 질량에서 병합 시간
4. 뉴턴 극한 (GPS 시계 보정)
5. 슈바르츠실트 크레치만 스칼라 (sympy)
"""
import numpy as np
import sympy as sp

print("=" * 60)
print("⚛️  GR Distilled — 종합 결과 요약")
print("=" * 60)

# ── 1. 물리 상수
G_SI  = 6.674e-11; c_SI = 3.0e8; M_sun = 1.989e30

# ─── (1) 수성 근일점 세차 (해석 공식)
print("\n① 수성 근일점 세차")
M_gm  = G_SI * M_sun   # GM_sun
a_mer = 5.791e10       # m 반장축
e_mer = 0.2056         # 이심률
prec_rad = 6*np.pi * M_gm/c_SI**2 / (a_mer*(1-e_mer**2))   # rad/orbit
prec_arcsec_orbit = np.degrees(prec_rad) * 3600
n_per_century = 36524.25/87.97
print(f"   섭동론: {prec_arcsec_orbit:.6f} arcsec/orbit")
print(f"   세기당: {prec_arcsec_orbit*n_per_century:.2f} arcsec/세기")
print(f"   관측값: 42.98 arcsec/세기  →  오차 {abs(prec_arcsec_orbit*n_per_century-42.98)/42.98*100:.2f}%")

# ─── (2) 태양 빛 편향각
print("\n② 태양 가장자리 빛 편향")
b_sun = 6.957e8        # 태양 반지름
delta = 4*G_SI*M_sun / (c_SI**2 * b_sun)
print(f"   δ = 4GM/(c²b) = {np.degrees(delta)*3600:.4f} arcsec")
print(f"   관측값(VLBI): 1.748 arcsec  →  GR 예측 대비 뉴턴 2배")

# ─── (3) GW150914 처프 파라미터
print("\n③ GW150914 처프 파라미터")
m1_gw = 36*M_sun; m2_gw = 29*M_sun
M_tot_gw = m1_gw + m2_gw
M_c_gw   = (m1_gw*m2_gw)**(3/5)/M_tot_gw**(1/5)
f_isco_gw = c_SI**3/(6*np.sqrt(6)*np.pi*G_SI*M_tot_gw)
tau_10hz  = (5/256)*(c_SI**3/(G_SI*M_c_gw)) * (np.pi*10*G_SI*M_c_gw/c_SI**3)**(-8/3)
print(f"   처프 질량 ℳ = {M_c_gw/M_sun:.2f} M☉")
print(f"   ISCO 주파수 = {f_isco_gw:.1f} Hz")
print(f"   10 Hz → 병합까지 τ = {tau_10hz:.1f} 초")

# ─── (4) GPS 시계 보정
print("\n④ GPS 시계 보정 (GR + SR)")
M_E = 5.972e24; R_E = 6.371e6; r_gps = 26560e3+R_E
dPhi_c2 = G_SI*M_E*(1/R_E - 1/r_gps)/c_SI**2
v_gps   = np.sqrt(G_SI*M_E/r_gps)
dt_gr   = dPhi_c2 * 86400e6         # μs/일
dt_sr   = -(v_gps**2)/(2*c_SI**2) * 86400e6
print(f"   GR 기여: +{dt_gr:.1f} μs/일")
print(f"   SR 기여: {dt_sr:.1f} μs/일")
print(f"   순 보정: +{dt_gr+dt_sr:.1f} μs/일  (공식값 +38.4 μs/일)")

# ─── (5) 슈바르츠실트 크레치만 스칼라 (sympy)
print("\n⑤ 슈바르츠실트 크레치만 스칼라 (sympy)")
r, M_s = sp.symbols('r M', positive=True)
K_theory = 48*M_s**2/r**6
print(f"   K = R_{{μνρσ}} R^{{μνρσ}} = {K_theory}")
print(f"   r=2M(지평선): K = {K_theory.subs(r,2*M_s)} = 3/(4M⁴)  (유한 → 가짜 특이점)")
print(f"   r→0: K → ∞  (진짜 특이점)")
r_test = 10   # r = 10M
K_num = float(K_theory.subs([(r, r_test*M_s), (M_s, 1)]))
print(f"   r=10M: K = {K_num:.6f}  (단위: 1/M⁴)")

print("\n" + "=" * 60)
print("모든 결과가 하나의 원리 — 등가원리 → 기하 → δS=0 — 에서 나온다.")
print("GR 이 끝나는 곳(특이점)에서 새 물리가 시작된다.")
print("=" * 60)

# ── 그림: 논리 흐름 시각화
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
from matplotlib.patches import FancyArrowPatch

fig, ax = plt.subplots(1, 1, figsize=(14, 9))
ax.set_xlim(0, 10); ax.set_ylim(0, 10)
ax.axis('off')
ax.set_title("GR Distilled — 논리 흐름 종합", fontsize=14, fontweight='bold', pad=20)

# 박스 정의 [label, x_center, y_center, width, height, color]
boxes = [
    ("등가원리\n(Ch1)", 1.5, 8.5, 2.0, 1.0, '#6366f1'),
    ("계량 g_μν\n& 측지선\n(Ch2)", 4.5, 8.5, 2.0, 1.0, '#6366f1'),
    ("아인슈타인\n방정식 G=8πT\n(Ch3)", 7.5, 8.5, 2.2, 1.0, '#6366f1'),
    ("슈바르츠실트\n해 & 검증\n(Ch4)", 4.5, 6.0, 2.0, 1.0, '#0891b2'),
    ("중력파\n(Ch5)", 7.5, 6.0, 2.0, 1.0, '#0891b2'),
    ("GR 의\n한계\n(Ch6)", 1.5, 6.0, 2.0, 1.0, '#dc2626'),
    ("수치 적분\n처프·렌즈\n(Ch7)", 4.5, 3.5, 2.0, 1.0, '#059669'),
    ("블랙홀\n(L4)", 1.0, 1.5, 1.6, 0.8, '#7c3aed'),
    ("우주론\n(L4)", 2.8, 1.5, 1.6, 0.8, '#7c3aed'),
    ("천체물리\n(L4)", 4.6, 1.5, 1.6, 0.8, '#7c3aed'),
    ("양자중력\n(L5)", 6.4, 1.5, 1.6, 0.8, '#b45309'),
    ("변분원리\n재등장 (L6)", 8.2, 1.5, 1.6, 0.8, '#b45309'),
]

for label, xc, yc, w, h, color in boxes:
    rect = mpatches.FancyBboxPatch((xc-w/2, yc-h/2), w, h,
                                    boxstyle="round,pad=0.05",
                                    facecolor=color, edgecolor='white',
                                    linewidth=1.5, alpha=0.85, zorder=2)
    ax.add_patch(rect)
    ax.text(xc, yc, label, ha='center', va='center', fontsize=7.5,
            color='white', fontweight='bold', zorder=3)

# 화살표
arrows = [
    (1.5, 8.0, 3.4, 8.5),   # 등가원리 → 계량·측지선
    (4.5, 8.0, 4.5, 6.5),   # 계량·측지선 → 슈바르츠실트
    (5.5, 8.5, 6.4, 8.5),   # 계량 → EH
    (7.5, 8.0, 7.5, 6.5),   # EH → 중력파
    (1.5, 7.9, 1.5, 6.5),   # 등가원리 → GR 한계
    (4.5, 5.5, 4.5, 4.0),   # 슈바르츠실트 → 수치
    (7.0, 6.0, 5.5, 3.8),   # 중력파 → 수치
    # 하위 레이어 화살표
    (3.5, 5.5, 1.5, 2.0),   # 슈바르츠 → 블랙홀
    (4.5, 3.0, 4.5, 2.0),   # 수치 → 우주론
    (5.5, 5.5, 4.6, 2.0),   # 중력파 → 천체물리
    (1.5, 5.5, 6.4, 2.0),   # GR 한계 → 양자중력
    (8.5, 8.0, 8.5, 2.0),   # EH → 변분재등장
]

arrowprops = dict(arrowstyle='->', color='white', lw=1.5,
                  connectionstyle='arc3,rad=0.05')
for x1, y1, x2, y2 in arrows:
    ax.annotate('', xy=(x2, y2), xytext=(x1, y1),
                arrowprops=arrowprops, zorder=1)

# 경계 선
ax.axhline(2.7, color='#f59e0b', ls='--', lw=1.5, alpha=0.7)
ax.text(9.8, 2.8, "위 레이어 →", ha='right', color='#f59e0b', fontsize=8)

# δS=0 레이블
ax.text(5.0, 7.3, r'$\delta S = 0$' + '\n(최소작용 재등장)', ha='center', va='center',
        fontsize=9, color='#fbbf24', fontstyle='italic',
        bbox=dict(boxstyle='round,pad=0.3', facecolor='#1e1b4b', alpha=0.6))

plt.tight_layout()
plt.savefig('gr_synthesis_flow.png', dpi=150, bbox_inches='tight',
            facecolor='#0f172a', edgecolor='none')
plt.show()
print("그림 저장: gr_synthesis_flow.png")
```

---

## 🤔 다음 질문

이 레포는 여기서 끝난다. 그러나 물리는 여기서 끝나지 않는다.

**GR 이 끝나는 곳에서 무엇이 시작되는가?**

- 특이점 → **양자중력** (→ [quantum-gravity-distilled](https://github.com/iq-ai-lab), L5)
- 사건의 지평선 → **블랙홀 물리** (→ [black-holes-distilled](https://github.com/iq-ai-lab), L4)
- FLRW → **우주론** (→ [cosmology-distilled](https://github.com/iq-ai-lab), L4)
- $\delta S = 0$ 의 반복 → **최소작용 어디에나** (→ [least-action-everywhere](https://github.com/iq-ai-lab), L6)

그리고 이 레포를 통해 확인한 것: **"Derive, don't accept"** — 등가원리에서 아인슈타인-힐베르트 작용까지를 손으로, 코드로, 눈으로 유도했다면, 그 다음 레이어의 문도 같은 방식으로 열린다.

$$
\text{아는 것} = \text{유도할 수 있는 것} \quad \square
$$

---

🧩 **Principle** — 등가원리 → 측지선($\delta\!\int ds=0$) → 아인슈타인-힐베르트($\delta S_{\rm EH}=0$) — 하나의 변분원리가 중력의 모든 것을 낳는다.
🔬 **Boundary** — 특이점($K\to\infty$)과 플랑크 스케일($l_P$)에서 GR 이 스스로 경계를 표시한다; 그 너머는 위 레이어가 쓴다.
🪜 **Emergence** — 이 레포 전체가 블랙홀·우주론·천체물리(L4)·양자중력(L5)·최소작용·대칭(L6)의 발사대다.

---

## 📚 연습문제

**1. [기초]** 이 레포에서 다룬 모든 GR 예측(수성 근일점, 빛 편향, 중력 적색편이, GPS 보정, 샤피로 지연, 중력파, EHT)을 하나씩 나열하고, 각각이 슈바르츠실트 계량 또는 선형화된 GR 중 어느 것에서 나오는지 분류하라. 어떤 예측이 GR 의 어떤 측면을 테스트하는지 한 줄씩 설명하라.

<details><summary>해설</summary>

슈바르츠실트 계량에서 나오는 예측:
- **수성 근일점**: Binet 방정식의 $3GMu^2$ 항 → 시공간의 공간 성분 곡률
- **빛 편향**: Null 측지선 → 시간+공간 곡률의 합 (GR = 2 × 뉴턴)
- **중력 적색편이**: $g_{00} = -(1-r_s/r)$ → 시간 성분 곡률
- **GPS 보정**: 동일 (적색편이 + SR 속도 효과)
- **샤피로 지연**: Null 측지선의 도달 시간 → 빛의 유효 굴절

선형화 GR 에서 나오는 예측:
- **중력파 파동방정식**: $\Box\bar h_{\mu\nu} = -16\pi T_{\mu\nu}$ → 약한 장 + 원점 파동
- **사중극 처프**: 뉴턴 + 복사 반작용 → $f\propto(t_c-t)^{-3/8}$

EHT:
- **블랙홀 그림자**: 광자 구 ($r=3M$) + 슈바르츠실트 → 그림자 크기 $\sim 5GM/c^2$

각 예측이 테스트하는 것: 수성 근일점은 공간 곡률의 3배 인수, 빛 편향은 시간+공간 곡률의 합, 중력파는 GR 의 파동 자유도(TT 편광 + 사중극 우선성).

</details>

**2. [심화]** 아인슈타인-힐베르트 작용 $S = \frac{1}{16\pi G}\int R\sqrt{-g}\,d^4x$ 에서 변분 $\delta S/\delta g^{\mu\nu} = 0$ 을 수행해 $G_{\mu\nu} = 0$ (진공 장방정식)을 유도하는 과정의 주요 단계를 서술하라. 특히 $\delta R = R_{\mu\nu}\delta g^{\mu\nu} + \nabla_\mu V^\mu$ (경계항 포함) 에서 경계항이 어떻게 처리되는지 설명하라.

<details><summary>해설</summary>

변분:
$$\delta(\sqrt{-g}) = -\frac{1}{2}\sqrt{-g}\,g_{\mu\nu}\delta g^{\mu\nu}$$

$$\delta R = R_{\mu\nu}\delta g^{\mu\nu} + g^{\mu\nu}\delta R_{\mu\nu}$$

팔라티니 항: $g^{\mu\nu}\delta R_{\mu\nu} = \nabla_\mu(g^{\mu\nu}\delta\Gamma^\lambda_{\nu\lambda} - g^{\mu\lambda}\delta\Gamma^\nu_{\mu\nu}) \equiv \nabla_\mu V^\mu$ (발산).

스토크스 정리로 경계 적분이 되고, 경계 조건 $\delta g^{\mu\nu}|_{\partial\mathcal{M}} = 0$ 으로 소멸한다. (엄밀하게는 Gibbons-Hawking-York 경계항이 필요하지만 내부 변분에서는 관여하지 않는다.)

결과: $\delta S = \frac{\sqrt{-g}}{16\pi G}(R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu})\delta g^{\mu\nu} = 0$ → $G_{\mu\nu} = 0$. 물질 포함 시 $G_{\mu\nu} = 8\pi G T_{\mu\nu}$.

</details>

**3. [논문 비평]** 아인슈타인이 1915년 11월 4일(측지선 방정식), 11월 11일(진공 장방정식 첫 버전), 11월 18일(수성 근일점 계산), 11월 25일(완전한 장방정식 $G_{\mu\nu} = 8\pi T_{\mu\nu}$) 에 각각 발표한 논문 4편의 논리 구조를 추적하고, GR 의 완성이 어떤 순서와 어떤 물리적 통찰의 조합으로 이루어졌는지 분석하라. 힐베르트가 동시에 같은 방정식을 유도했다는 논쟁은 어떻게 해소되었는가?

<details><summary>해설</summary>

1915년 11월 아인슈타인의 4편 논문은 GR 완성의 과정을 보여준다:
- **11/4**: 텐서 방정식의 일반 형태 (아직 에너지-운동량 보존을 만족하지 못함)
- **11/11**: 진공 방정식 $R_{\mu\nu} = 0$ (추적 없는 버전)
- **11/18**: 이것을 이용해 수성 근일점 43″ 계산 — "가슴이 며칠간 설렜다"
- **11/25**: $G_{\mu\nu} = 8\pi T_{\mu\nu}$ 완전한 방정식

힐베르트는 11/20 에 아인슈타인-힐베르트 작용에서 변분으로 방정식을 유도했다. 현대 역사 연구(Corry, Renn, Stachel 1997)는 힐베르트의 초안 교정쇄(11/6 날짜)에 최종 방정식이 없었음을 밝혀, 힐베르트가 아인슈타인의 11/25 논문을 보고 수정했을 가능성을 시사한다. 오늘날 작용에서 유도한 형식은 힐베르트, 물리적 논증에서 방정식을 추론한 과정은 아인슈타인의 공헌으로 본다. 방정식은 "아인슈타인 방정식", 작용은 "아인슈타인-힐베르트 작용" 으로 함께 이름 붙여진 이유다.

</details>

---

<div align="center">

[◀ 이전: 뉴턴 극한 검증](./04-newtonian-limit-check.md) · [🏠 README](../README.md)

</div>

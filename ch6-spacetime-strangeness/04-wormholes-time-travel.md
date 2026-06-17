# ⚛️ 웜홀과 시간여행

*아인슈타인-로젠 다리는 아름답지만 통과할 수 없다 — 통과 가능하게 만들려면 우주가 허용하지 않을 수도 있는 물질이 필요하다.*

---

## 🎯 핵심 질문

아인슈타인 방정식은 두 개의 분리된 시공간 영역을 연결하는 "지름길" 구조를 허용하는가? 만약 허용한다면, 그것을 통과할 수 있는 조건은 무엇인가 — 그리고 통과 가능한 웜홀이 존재하면 시간여행(닫힌 시간꼴 곡선, CTC)이 가능한가?

**핵심 질문:** GR 의 아인슈타인-로젠 다리가 왜 통과 불가능한지, 통과 가능 웜홀을 열어두려면 어떤 에너지 조건을 **위반**해야 하는지, 그리고 그것이 인과율과 어떤 긴장을 낳는지 유도하라.

---

## 🌍 어디서 나타나나

**슈바르츠실트 블랙홀의 최대 확장:** 크루스칼-세케레쉬(Kruskal-Szekeres) 좌표로 슈바르츠실트 계량을 완전히 확장하면, 블랙홀 "내부"가 두 개의 분리된 외부 영역을 연결하는 구조임이 드러난다 — 이것이 아인슈타인-로젠 다리다.

**양자 중력 추측:** 호킹 복사와 블랙홀 정보 역설의 맥락에서 **ER = EPR** 가설(말다세나-수스킨드 2013)이 제안되었다: 얽힘(EPR)과 웜홀(ER)이 근본적으로 동일한 현상일 수 있다.

**SF와 과학의 경계:** Thorne, Morris, Yurtsever(1988)의 논문은 SF 작가 칼 세이건의 요청으로 시작되었다. 이 논문이 통과 가능 웜홀의 조건을 처음 엄밀히 분석했다.

**이론 우주론:** 인플레이션 이론에서 양자 요동에 의한 미시 웜홀(Planck 스케일)이 진공 구조에 상시 존재할 수 있다는 제안(휠러의 "거품").

---

## 🔍 직관의 함정

**함정 1: "블랙홀을 통과하면 다른 우주로 갈 수 있다"**

클래식 슈바르츠실트 블랙홀의 아인슈타인-로젠 다리는 **통과 불가능**하다. 다리가 너무 빠르게 닫히기 때문에 — 빛도 한쪽에서 다른 쪽으로 지나갈 시간이 없다. 블랙홀에 들어간 관측자는 특이점을 만날 뿐이다.

**함정 2: "이종 물질은 단순히 음의 에너지다"**

이종 물질(exotic matter)은 관측자에게 음의 에너지 밀도처럼 보이는 물질이다. 카시미르 효과는 실험실에서 검출 가능한 음의 에너지 밀도를 만들지만, 그 규모는 거시적 웜홀을 유지하기에 천문학적으로 부족하다. 이종 물질의 존재 자체가 근본적으로 제약된다.

**함정 3: "통과 가능 웜홀이 있으면 시간여행이 자동으로 된다"**

웜홀 자체는 공간적 지름길이다. 시간여행(CTC)이 되려면 두 입구의 시간 좌표가 어긋나도록 웜홀을 가속시키거나 중력장에 넣어야 한다. 이는 부가적인 조작이 필요하다.

**함정 4: "GR 이 CTC 를 허용하므로 물리학이 무너진다"**

호킹의 **시간순서 보호 추측(Chronology Protection Conjecture):** 양자 효과가 CTC 형성을 막는다 — 규칙성을 깨는 공간시간을 양자 진공 요동이 발산적으로 교란해 닫아버린다. 아직 완전히 증명되지 않은 추측이지만, 현재까지 CTC 가 물리적으로 형성되었다는 관측 증거는 없다.

---

## ⚙️ 제1원리 유도

### 1단계: 슈바르츠실트의 완전 확장 — 크루스칼 좌표

슈바르츠실트 좌표 $(t, r)$ 은 $r = r_s$ 에서 좌표 특이점을 가진다. 이를 제거하는 크루스칼-세케레쉬 좌표:

$$T = \sqrt{\left|\frac{r}{r_s}-1\right|}\, e^{r/(2r_s)}\sinh\!\left(\frac{ct}{2r_s}\right), \quad
X = \sqrt{\left|\frac{r}{r_s}-1\right|}\, e^{r/(2r_s)}\cosh\!\left(\frac{ct}{2r_s}\right)$$

이 좌표에서 계량:

$$ds^2 = \frac{4r_s^3}{r}e^{-r/r_s}\left(-dT^2 + dX^2\right) + r^2 d\Omega^2$$

관계식: $T^2 - X^2 = -\left(\frac{r}{r_s}-1\right)e^{r/r_s}$

크루스칼 다이어그램은 네 개의 영역을 드러낸다:
- **영역 I** ($X > |T|$): 외부 우주 (우리 영역)
- **영역 II** ($T > |X|$): 블랙홀 내부 ($r < r_s$, 미래)
- **영역 III** ($X < -|T|$): 다른 외부 우주 (평행 우주)
- **영역 IV** ($T < -|X|$): 화이트홀 (백색왜성 — 블랙홀의 시간 역행)

영역 I 과 III 은 시공간의 같은 $t = 0$ 슬라이스에서 연결되어 있다 — **아인슈타인-로젠 다리**다.

### 2단계: 아인슈타인-로젠 다리는 왜 통과 불가능한가?

$t = 0$ 슬라이스에서 두 영역을 잇는 "목(throat)"의 최소 반지름:

$$r_{\rm throat}(T) \sim r_s\left(1 - \frac{T^2}{T_{\rm max}^2}\right)$$

목의 반지름이 0이 되는 시간(특이점 $r = 0$ 도달): $T_{\rm max} = e^{-1/2} r_s$. 빛이 영역 I 에서 출발해 목을 통과해 영역 III 에 도달하려면 목의 반지름이 목을 통과하는 광원뿔보다 느리게 닫혀야 한다.

빛꼴 조건에서 목을 통과하는 시간:

$$\Delta T_{\rm light} \sim \frac{r_s}{c}$$

목이 닫히는 시간:

$$\Delta T_{\rm close} \sim \frac{r_s}{c}$$

즉 빛이 목을 통과하는 시간과 목이 닫히는 시간이 같은 차수다 — 더 정확한 계산은 목이 항상 더 빨리 닫혀 **빛조차 통과하지 못함**을 보여준다. $\square$

### 3단계: 통과 가능 웜홀 — Morris-Thorne 계량

Morris와 Thorne(1988)은 통과 가능 웜홀의 조건을 역방향으로 물었다: **통과 가능한 시공간 기하는 어떤 형태인가, 그리고 그것을 지지하는 $T_{\mu\nu}$ 는 무엇인가?**

제안된 계량(정적, 구대칭):

$$ds^2 = -e^{2\Phi(l)}c^2 dt^2 + dl^2 + r(l)^2 d\Omega^2$$

여기서 $l$ 은 고유 길이 좌표 ($-\infty < l < \infty$), $\Phi(l)$ 은 중력 퍼텐셜, $r(l)$ 은 반지름 함수.

통과 가능성 조건:
1. **무지평선:** $e^{2\Phi}$ 가 어디서도 0이 되지 않아야 한다.
2. **목의 존재:** $r(l)$ 이 최솟값 $r_0$ (목의 반지름)를 갖는다.
3. **조석력 제한:** 관측자가 유한한 조석 가속을 경험해야 한다.
4. **통과 시간 제한:** 관측자가 유한한 시간 내에 통과해야 한다.

### 4단계: 이종 물질의 필요성 — 에너지 조건 분석

아인슈타인 방정식을 Morris-Thorne 계량에 적용해 $T_{\mu\nu}$ 를 역방향으로 구한다.

목 $l = 0$ ($r = r_0$) 에서의 반지름 방정식 ($b(r) \equiv r - r^2/r_s$ 형태의 적형 함수):

$$\frac{b'(r_0)}{r_0} = \frac{8\pi G}{c^4}\rho(r_0)$$

목 조건: $b(r_0) = r_0$ 이고 $b'(r_0) < 1$ (플레어링 아웃 조건).

목에서 플레어링 아웃 조건 $b'(r_0) < 1$ 을 에너지 조건과 연결하면:

**반지름 방향 압력** $p_r$ 이 에너지 밀도보다 더 음이어야 한다:

$$\rho(r_0) + p_r(r_0) < 0$$

이것은 **null energy condition(NEC)의 위반**이다:

$$\boxed{T_{\mu\nu}k^\mu k^\nu < 0}$$

(빛꼴 벡터 $k^\mu = (1/c, 1, 0, 0)$ 에 대해) $\square$

NEC: $\rho + p_r \geq 0$ 는 정상적인 물질이 만족하는 에너지 조건이다. **이를 위반하는 물질 = 이종 물질.** 고전 물질은 NEC 를 항상 만족하므로, 통과 가능 웜홀은 고전적으로 불가능하다.

### 5단계: 이종 물질의 양 추정

필요한 이종 물질의 양을 추정하기 위해 단순화된 계량을 사용한다. 목 반지름 $r_0$ 의 웜홀을 유지하는 데 필요한 음의 에너지:

$$E_{\rm exotic} \sim -\frac{c^4 r_0}{G} \sim -\frac{r_0}{1\,\text{m}} \times 10^{36}\,\text{J} \sim -\frac{r_0}{1\,\text{m}} \times \frac{M_\odot c^2}{2000}$$

$r_0 = 1\,\text{m}$ 의 웜홀조차 목성 질량의 음에너지가 필요하다 — 실용적으로 불가능해 보인다.

### 6단계: 웜홀과 시간여행 — CTC 의 생성

통과 가능 웜홀이 존재한다고 가정하면, 두 입구의 시간 좌표를 어긋나게 할 수 있다:

1. 입구 A 를 정지시키고 입구 B 를 가속 운동 후 복귀 → 쌍둥이 역설에 의해 B 의 시계가 느려짐
2. B 를 통과해 A 로 나오면, B 의 시간보다 과거의 A 시간에 도달 가능

더 정확히: 입구 A 에서 보내는 시간이 $\Delta t_A$, 입구 B 에서 보내는 시간이 $\Delta t_B < \Delta t_A$ 라면 웜홀을 통해 A에서 출발해 B 를 통과하면 출발 시각보다 이른 시각의 A에 도달 — **닫힌 시간꼴 곡선(Closed Timelike Curve, CTC)** 형성. $\square$

### 7단계: 시간순서 보호 추측

호킹(1992)은 CTC 가 형성되기 직전 양자 진공 에너지가 발산해 웜홀 자체를 파괴한다고 주장했다. 이것이 **시간순서 보호 추측**이다.

직관적 이유: CTC 위에서 양자 요동이 무한히 반복 순환하면서 에너지 밀도가 발산 → 웜홀 붕괴. 완전한 수학적 증명은 없지만, 반평탄 시공간 계산이 이를 지지한다. $\square$

---

## 🧪 실험·관측 증거

**관측 가능한 증거는 현재 없다.** 웜홀은 이론 구조물로, 직접적인 관측 증거가 존재하지 않는다.

**제약(constraint) 증거:**
- CMB 와 대규모 구조: 우주적 규모의 웜홀이 있다면 중력렌즈 효과, CMB 이방성에 특이한 패턴을 남겨야 하는데 관측되지 않는다.
- 음의 에너지: 카시미르 효과로 소규모 음의 에너지 밀도는 검출되었지만, 웜홀 유지에 필요한 규모와는 비교할 수 없다.

**이론적 제약:**
- Penrose 특이점 정리가 NEC 를 가정한다 → NEC 위반이 가능하면 특이점을 피할 수 있다는 역방향 추론.
- 호킹 복사와 정보 역설 맥락에서 Planck 스케일 웜홀(ER = EPR)이 적극 연구 중.

---

## 🔬 경계

**이종 물질의 물리학:** NEC 위반 물질이 양자 수준에서 얼마나 허용되는가? 카시미르 효과는 국소적 NEC 위반이지만 ANEC(Averaged NEC)는 만족할 수 있다. Ford-Roman 보조정리는 웜홀 유지에 필요한 이종 물질의 양에 하한을 둔다.

**ANEC(Average Null Energy Condition):** 빛꼴 측지선 위의 에너지 밀도 적분이 $\int T_{\mu\nu}k^\mu k^\nu d\lambda \geq 0$ 이어야 한다는 조건. 반평탄 시공간 계산(Wald-Yurtsever 1991)은 ANEC 가 성립함을 암시해 웜홀 유지를 더욱 어렵게 한다.

**인과율 위반의 자기일관성:** 노비코프의 자기일관성 원리: 시간여행이 가능하더라도 모순(할아버지 역설)을 일으키는 이벤트는 물리적으로 발생하지 않는다 — 과거와 일관된 역사만이 실현된다. 이 원리 하에서 CTC 는 모순 없이 존재할 수 있다(자기일관 역사).

**양자 중력:** 블랙홀 증발, 정보 역설, ER=EPR 은 모두 양자 수준에서 웜홀과 연결된다. 고전 GR 의 틀에서는 이 문제를 완전히 다룰 수 없다.

---

## 🧬 횡단 원리

**최소작용과 에너지 조건:** NEC 위반은 작용 $S$ 의 피적분 함수가 음이 될 수 있음을 의미한다. 표준 양자장 이론에서 보통 물질의 라그랑지안은 NEC 를 만족하도록 구성된다. 이를 위반하는 이론은 귀신(ghost) 자유도를 도입하거나 고차 미분 항이 필요하다.

**대칭:** Morris-Thorne 계량은 시간 대칭(정적)과 구 대칭을 가정한다. 이 대칭을 깨면 (회전하는 웜홀) 추가 자유도가 생기지만 이종 물질 요건은 유사하다.

**얽힘과 웜홀 (ER = EPR):** 말다세나-수스킨드(2013)의 ER = EPR 추측: 두 입자의 양자 얽힘과 두 블랙홀을 연결하는 아인슈타인-로젠 다리가 같은 현상의 두 면일 수 있다. 이것은 정보 역설 해결의 단서가 될 수 있다.

---

## 🪜 창발

- **quantum-gravity (L5):** ER = EPR, 홀로그래피 웜홀, Planck 스케일 거품.
- **holographic-principle (L5):** AdS/CFT 에서 웜홀은 경계 이론의 얽힘으로 이해된다.
- **시간여행 물리학 (L5/L6):** 노비코프 자기일관성, 도이치 자기일관 CTC 모형, 크론(Crono)보호 메커니즘.
- **이론 우주론 (L4):** 인플레이션 후 배경의 Planck 스케일 웜홀이 진공 에너지에 기여할 수 있다는 제안.

---

## 📐 예측·반증

| 예측/주장 | 검증 방법 | 현재 상태 |
|----------|-----------|-----------|
| 아인슈타인-로젠 다리 존재 | 슈바르츠실트 최대 확장 (이론) | ✅ 이론적으로 확립 |
| 아인슈타인-로젠 다리 통과 불가 | 빛꼴 측지선 분석 (이론) | ✅ 이론적으로 증명 |
| 통과 가능 웜홀은 NEC 위반 필요 | 에너지 조건 분석 (이론) | ✅ Morris-Thorne 1988 |
| 거시적 웜홀 관측 | 중력렌즈, CMB 이방성 | ❌ 관측 없음 |
| 시간순서 보호 (호킹 1992) | 반평탄 양자 계산, CTC 없음 | ⚠️ 미증명, 반례 없음 |
| ER = EPR (말다세나-수스킨드 2013) | 양자 중력 이론 | ⚠️ 이론적 추측 |
| 카시미르 음의 에너지 | 실험실 카시미르 실험 | ✅ 검출 (규모 불충분) |

---

## 🤔 다음 질문

- 웜홀 특이점과 블랙홀 특이점에서 GR 은 어떻게 무너지는가? → [05. GR의 한계](./05-limits-of-gr.md)
- 양자 중력은 특이점을 해결할 수 있는가? → quantum-gravity-distilled (L5)
- ER = EPR 은 정보 역설을 어떻게 해결하는가? → holographic-principle-distilled (L5)

---

## 🧮 수치 실험

### 실험 1: 크루스칼 다이어그램 — 아인슈타인-로젠 다리의 시공간 구조

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import FancyArrowPatch
from matplotlib import colors as mcolors

G = c = M = 1.0
r_s = 2 * G * M / c**2  # = 2

fig, axes = plt.subplots(1, 2, figsize=(14, 7))

# ── 왼쪽: 크루스칼 다이어그램
ax = axes[0]

# r = const 곡선: T² - X² = -(r/r_s - 1)exp(r/r_s)
for r_val in [0.5, 1.0, 1.5, 2.5, 4.0, 6.0]:
    # r/r_s < 1 (내부): T² - X² = 양수
    # r/r_s > 1 (외부): T² - X² = 음수
    factor = -(r_val/r_s - 1) * np.exp(r_val/r_s)
    if r_val < r_s:
        # 내부: 쌍곡선 T² - X² = |factor| > 0
        X_range = np.linspace(-3, 3, 500)
        T_sq = factor + X_range**2
        T_sq = np.where(T_sq > 0, T_sq, np.nan)
        T_pos = np.sqrt(T_sq)
        T_neg = -np.sqrt(T_sq)
        ax.plot(X_range, T_pos, 'r-', alpha=0.5, linewidth=1)
        ax.plot(X_range, T_neg, 'r-', alpha=0.5, linewidth=1)
    else:
        # 외부: 쌍곡선 T² - X² = 음수
        T_range = np.linspace(-3, 3, 500)
        X_sq = -factor + T_range**2
        X_sq = np.where(X_sq > 0, X_sq, np.nan)
        X_pos = np.sqrt(X_sq)
        X_neg = -np.sqrt(X_sq)
        style = 'b-' if r_val < 4 else 'c-'
        ax.plot(X_pos, T_range, style, alpha=0.4, linewidth=1)
        ax.plot(X_neg, T_range, style, alpha=0.4, linewidth=1)

# 특이점 r = 0
X_sing = np.linspace(-3, 3, 200)
T_sing_factor = -(-1) * np.exp(0)  # r=0: factor = (0-1)exp(0) = -1, T²-X² = 1
T_sing_pos = np.sqrt(1 + X_sing**2)
T_sing_neg = -np.sqrt(1 + X_sing**2)
ax.plot(X_sing, T_sing_pos, 'k-', linewidth=3, label='특이점 $r=0$')
ax.plot(X_sing, T_sing_neg, 'k-', linewidth=3)
ax.fill_between(X_sing, T_sing_pos, 3, alpha=0.2, color='black')
ax.fill_between(X_sing, -3, T_sing_neg, alpha=0.2, color='black')

# 사건의 지평선 T = ±X (r = r_s 에서 T²-X²=0)
lim = 2.8
ax.plot([-lim, lim], [-lim, lim], 'g-', linewidth=2.5, label='지평선 $T=\\pm X$')
ax.plot([-lim, lim], [lim, -lim], 'g-', linewidth=2.5)

# 영역 레이블
ax.text(1.5, 0, 'I\n(우리 우주)', ha='center', va='center', fontsize=11,
        bbox=dict(boxstyle='round', facecolor='lightblue', alpha=0.7))
ax.text(-1.5, 0, 'III\n(다른 우주)', ha='center', va='center', fontsize=11,
        bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.7))
ax.text(0, 1.5, 'II\n(블랙홀)', ha='center', va='center', fontsize=11,
        bbox=dict(boxstyle='round', facecolor='lightcoral', alpha=0.7))
ax.text(0, -1.5, 'IV\n(화이트홀)', ha='center', va='center', fontsize=11,
        bbox=dict(boxstyle='round', facecolor='lightgreen', alpha=0.7))

# t = const 직선 (슈바르츠실트 시간)
for t_ratio in [-2.0, -1.0, -0.5, 0, 0.5, 1.0, 2.0]:
    # T/X = tanh(ct/2r_s)
    slope = np.tanh(t_ratio * c / (2 * r_s))
    if abs(slope) < 0.99:
        X_t = np.linspace(-2.5, 2.5, 100)
        T_t = slope * X_t
        ax.plot(X_t, T_t, 'm--', alpha=0.25, linewidth=0.8)

ax.set_xlim(-2.8, 2.8)
ax.set_ylim(-2.8, 2.8)
ax.set_xlabel('$X$ (크루스칼)', fontsize=12)
ax.set_ylabel('$T$ (크루스칼)', fontsize=12)
ax.set_title('크루스칼 다이어그램\n(아인슈타인-로젠 다리)', fontsize=12)
ax.legend(fontsize=9, loc='lower right')
ax.grid(True, alpha=0.2)
ax.set_aspect('equal')

# ── 오른쪽: 목(throat) 반지름의 시간 변화 — 통과 불가능성 시각화
ax2 = axes[1]
T_vals = np.linspace(-2.5, 2.5, 500)

# t=0 슬라이스 (T=0): r² - 2Mr = X², r(X) 역산
# T²-X² = -(r/r_s-1)exp(r/r_s)에서 T=0: X² = (r/r_s-1)exp(r/r_s)
# x = r/r_s - 1, X² = x exp(x+1) r_s²
# r_throat(T): T²-X² = const, X=0 에서 T²=-(r/r_s-1)exp(r/r_s)
# r_s/r_s에서: T_max² = 1 (r=0 특이점)
# 목 반지름 r_throat 은 T²=-(r_throat/r_s-1)exp(r_throat/r_s), X=0

from scipy.optimize import brentq

def r_at_throat(T_val):
    """T=T_val, X=0 에서의 r 값 (목)"""
    if abs(T_val) >= 1.0:
        return 0
    def eq(r):
        if r <= 0:
            return -T_val**2
        return T_val**2 + (r/r_s - 1) * np.exp(r/r_s)
    try:
        return brentq(eq, 1e-5, r_s, xtol=1e-8)
    except:
        return 0

T_slice = np.linspace(-0.99, 0.99, 200)
r_throat_vals = [r_at_throat(T) for T in T_slice]

ax2.plot(T_slice, r_throat_vals, 'b-', linewidth=2.5, label='목 반지름 $r_{\\rm throat}(T)$')
ax2.axhline(r_s/2, color='gray', linestyle='--', alpha=0.5, label=f'$r_s/2 = {r_s/2:.1f}$')
ax2.axhline(0, color='red', linestyle='-', linewidth=1, alpha=0.5)

# 빛이 목을 통과하는 시간 (대략적 추정)
ax2.fill_between(T_slice, r_throat_vals, alpha=0.2, color='blue')
ax2.set_xlabel('크루스칼 시간 $T$', fontsize=12)
ax2.set_ylabel('목 반지름 $r_{\\rm throat}$', fontsize=12)
ax2.set_title('아인슈타인-로젠 다리의 목 반지름\n($T \\to \\pm 1$ 에서 $r \\to 0$ — 빛도 통과 불가)', fontsize=11)
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3)
ax2.text(0, r_s * 0.3, '빛이 통과하는 시간 ≈ 목이 닫히는 시간\n→ 통과 불가능', ha='center', fontsize=10,
         color='darkred',
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

plt.tight_layout()
plt.savefig('kruskal_wormhole.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: kruskal_wormhole.png")
```

---

## 📚 연습문제

**문제 1 (기초):** 슈바르츠실트 시공간의 크루스칼 좌표 변환을 사용해, 슈바르츠실트 시간 $t \to \pm\infty$ 가 크루스칼 다이어그램에서 $T = 0, X \to \pm\infty$ 의 점들로 압축됨을 보여라. 이것이 왜 슈바르츠실트 관측자가 지평선을 유한 고유 시간 내에 통과하면서도 슈바르츠실트 좌표 시간으로는 무한히 걸리는 것처럼 보이는지 설명하라.

<details>
<summary>해설</summary>

크루스칼 좌표:
$$T = \sqrt{\frac{r}{r_s}-1}\, e^{r/(2r_s)}\sinh\!\left(\frac{ct}{2r_s}\right), \quad X = \sqrt{\frac{r}{r_s}-1}\, e^{r/(2r_s)}\cosh\!\left(\frac{ct}{2r_s}\right)$$

외부 영역 ($r > r_s$, 즉 $r/r_s - 1 > 0$) 에서 $T/X = \tanh(ct/(2r_s))$.

$t \to +\infty$ 이면 $\tanh(ct/(2r_s)) \to 1$, 즉 $T/X \to 1$ — 미래 지평선($T = X$) 방향으로 점근.

$r$ 을 고정하면 $X^2 - T^2 = (r/r_s-1)e^{r/r_s}$ = 일정. 따라서 슈바르츠실트 정적 관측자($r=\text{const}$, $t \to \infty$)는 크루스칼 다이어그램에서 지평선 교점 $(X = \sqrt{(r/r_s-1)e^{r/r_s}}, T = X)$ 으로 무한히 접근한다.

한편, 자유낙하 관측자의 고유시간으로 지평선 통과를 계산하면 유한 시간이 나온다:
$$\tau_{\rm cross} \sim \frac{r_s}{c} \sim \frac{2GM}{c^3}$$

이 관측자는 크루스칼 다이어그램에서 $T = X$ 선을 유한 파라미터에 교차한다. 슈바르츠실트 좌표 $t$ 는 이 교차점에서 무한히 압축되어 있을 뿐이다. $\square$

</details>

**문제 2 (심화):** Morris-Thorne 웜홀 계량에서 '플레어링 아웃(flaring-out)' 조건이 왜 NEC 위반과 동치인지 수식으로 보여라. 구체적으로, 목 $l = 0$ 에서 $r'(0) = 0$, $r''(0) > 0$ 인 조건에서 아인슈타인 방정식을 통해 $\rho + p_r < 0$ 임을 도출하라.

<details>
<summary>해설</summary>

Morris-Thorne 계량을 고유 길이 좌표 $l$ 로:

$$ds^2 = -e^{2\Phi(l)}c^2 dt^2 + dl^2 + r(l)^2 d\Omega^2$$

크리스토펠과 리치 성분을 계산하면 아인슈타인 방정식의 반지름 성분:

$$G^l{}_l = \frac{2r''}{r} - \left(\frac{r'}{r}\right)^2 \cdot \text{(기하 항)} = \frac{8\pi G}{c^4} p_r$$

에너지 성분:

$$G^t{}_t = -\frac{2r'r''}{r^2} + \cdots = \frac{8\pi G}{c^4}\rho \cdot (-1)$$

더 직접적으로, 목 $l = 0$ 에서 $r' = 0$, $r'' > 0$ (플레어링 아웃) 을 대입하면:

에너지 방정식: $-\frac{2r''}{r} = \frac{8\pi G}{c^4}\rho \cdot c^2$ → $\rho = -\frac{c^4 r''}{4\pi G r}$

$r'' > 0$ 이면 $\rho < 0$.

반지름 압력 방정식에서 $r'' > 0$ 를 이용:

$$\rho + p_r = -\frac{c^4}{4\pi G} \cdot \frac{r''}{r} < 0 \qquad (r'' > 0이면)$$

즉 플레어링 아웃 $\Leftrightarrow$ $\rho + p_r < 0$ $\Leftrightarrow$ NEC 위반. $\square$

</details>

**문제 3 (논문 비평):** Morris, Thorne & Yurtsever(1988) "Wormholes, Time Machines, and the Weak Energy Condition" (*PRL* **61**, 1446)에서 제안한 CTC 형성 시나리오를 요약하고, 이에 대한 호킹(1992)의 시간순서 보호 추측과 노비코프(1990년대)의 자기일관성 원리가 서로 어떻게 다른 방식으로 역설을 해결하려 하는지 비교하라.

<details>
<summary>해설</summary>

**Morris-Thorne-Yurtsever(1988):** 통과 가능 웜홀의 한 입구를 광속에 가깝게 가속 운동시키면 쌍둥이 역설에 의해 두 입구 사이의 시간 차이가 발생한다. 이후 웜홀을 통과해 자신의 과거로 돌아가는 CTC 가 형성될 수 있음을 보였다. 핵심 주장: GR 의 방정식 자체는 CTC 를 금지하지 않는다.

**호킹의 시간순서 보호(1992):** CTC 가 형성되려는 시공간에서 양자 진공 에너지-운동량 텐서 $\langle T_{\mu\nu} \rangle$ 가 발산한다. 이 발산이 웜홀 구조를 파괴해 CTC 형성을 막는다. 결론: **물리학이 스스로 CTC 를 막는다.** 메커니즘은 외부 에이전트가 아니라 양자역학 자체다.

**노비코프의 자기일관성 원리:** CTC 가 형성되더라도 모순(할아버지 역설)을 일으키는 이벤트는 물리적 해(solution)가 아니다. 자기일관된 역사만이 실현 가능하다 — 즉 "시간여행자가 과거를 바꾸려 해도 자기일관성이 그것을 막는다". 결론: **CTC 자체는 허용하지만, 역설적 이벤트는 허용하지 않는다.**

비교: 호킹은 CTC **생성 자체**를 막고, 노비코프는 CTC **생성 후의 결과**를 자기일관되게 제약한다. 두 접근은 근본적으로 다르지만 둘 다 할아버지 역설이 실현되지 않는다는 결론을 공유한다. 어느 쪽이 옳은지는 미해결이다 — 완전한 양자 중력 이론이 없기 때문.

</details>

---

🧩 **Principle** — 아인슈타인-로젠 다리는 슈바르츠실트 시공간의 내재 구조지만 빛꼴 측지선 분석으로 통과 불가능하고, 통과 가능하게 열어두려면 $\rho + p_r < 0$ (NEC 위반, 이종 물질)이 필요하다.
🔬 **Boundary** — NEC 위반 물질의 부재, ANEC, 시간순서 보호 추측이 통과 가능 웜홀과 CTC 를 제약하며, 양자 중력 없이는 완전한 답을 얻을 수 없다.
🪜 **Emergence** — ER = EPR 추측, 홀로그래피 웜홀, 양자 얽힘과 시공간 연결성이 위 레이어(quantum-gravity L5, holographic-principle L5)에서 전개된다.

---

<div align="center">

[◀ 이전: 시공간의 끌림](./03-frame-dragging.md) · [🏠 README](../README.md) · [다음: GR의 한계 ▶](./05-limits-of-gr.md)

</div>

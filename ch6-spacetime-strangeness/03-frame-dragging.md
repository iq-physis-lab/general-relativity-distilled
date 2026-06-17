# ⚛️ 시공간의 끌림

*회전하는 질량은 공간을 비틀고, 그 근처에서 정지해 있으려면 회전하지 않을 수 없다.*

---

## 🎯 핵심 질문

슈바르츠실트 블랙홀은 정적(static)이다 — 아무것도 회전하지 않는다. 그런데 실제 천체는 항상 각운동량을 가진다. 회전하는 질량 주위의 시공간은 어떻게 변하는가? 회전이 "공간을 끌어당긴다"는 것은 정확히 어떤 뜻인가?

**핵심 질문:** 회전하는 질량은 어떻게 국소 관성계를 자신의 회전 방향으로 끌어당기는가(렌즈-티링 프레임 끌림), 그리고 커 블랙홀의 작용권(ergosphere)에서는 무슨 일이 일어나는가?

---

## 🌍 어디서 나타나나

**Gravity Probe B(2004–2005):** 스탠퍼드 대학이 설계한 위성으로 지구 궤도를 도는 자이로스코프 4개의 세차 운동을 측정했다. 지구의 자전이 국소 관성계를 끌어당기는 **렌즈-티링 효과**를 검출했다.

**블랙홀 주변 강착 원반:** M87* 와 Sgr A* 의 EHT 이미지에서 강착 원반의 비대칭성이 블랙홀 스핀(각운동량)과 관련된다. 스핀은 광자 고리의 형태에 영향을 준다.

**X선 관측:** Cygnus X-1, GRS 1915+105 등의 X선 쌍성계에서 강착 원반 내의 내측 안정 원궤도(ISCO) 반지름이 블랙홀 스핀에 따라 달라진다.

**LIGO 중력파:** 쌍성 블랙홀 병합에서 스핀-궤도 결합(spin-orbit coupling)과 스핀-스핀 결합이 중력파 파형에 영향을 준다. GW190412 등에서 스핀 효과를 검출.

**펄사 타이밍:** 이중 펄사 PSR J0737-3039에서 일반 상대론적 세차(사중극 세차 포함)를 검출.

---

## 🔍 직관의 함정

**함정 1: "프레임 끌림은 작은 보정 효과일 뿐이다"**

블랙홀 근처에서는 그렇지 않다. 작용권(ergosphere) 내부에서는 아무리 강하게 역추진해도 공간의 회전을 거스를 수 없다 — 광속으로 역추진해도 제자리에 있을 수 없다. 이것은 보정이 아니라 시공간 구조 자체가 바뀌는 현상이다.

**함정 2: "회전 블랙홀의 사건의 지평선은 구형이다"**

아니다. 커 블랙홀의 사건의 지평선은 적도 방향으로 납작해진 타원면이며, 작용권은 사건의 지평선 밖에서 시작된다. 작용권과 지평선은 다른 표면이다.

**함정 3: "커 블랙홀은 구 대칭이 아니므로 슈바르츠실트보다 훨씬 복잡해 해가 없다"**

커(Roy Kerr)는 1963년 회전 대칭(축 대칭, 정상) 진공에서 **정확한 해석해**를 구했다. 이것이 정리(No-hair theorem)의 핵심 — 회전 블랙홀은 질량 $M$ 과 각운동량 $J$ 만으로 완전히 기술된다.

**함정 4: "렌즈-티링 효과는 자기장 같은 것이다"**

GR 에서 프레임 끌림은 공간의 오프-다이어그 계량 성분 $g_{t\phi}$ 에서 나온다. 이것은 자기 유사 효과(gravito-magnetic effect)로 불리지만, 전자기학의 비유일 뿐이고 더 정확한 설명은 공간 자체가 회전 방향으로 "흐른다"는 것이다.

---

## ⚙️ 제1원리 유도

### 1단계: 약한 장 근사에서의 그래비토-자기장

선형화 GR 에서 중력장은 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ 로 쓴다. 회전하는 물체에 대해 로렌츠 게이지를 적용하면 슈바르츠실트 유사 항 외에 **비대각 성분** $h_{0i}$ 가 생긴다.

천천히 회전하는 질량 $M$, 각운동량 $J$ (회전축 = $z$) 에 대해, 원점에서의 선운동량 밀도 기여:

$$h_{0\phi} = -\frac{2GJ\sin^2\theta}{c^2 r}$$

이것이 공간-시간 교차 성분 — **그래비토-자기 퍼텐셜** 의 원천이다. 이 성분은 각운동량이 있을 때만 등장하고, $J = 0$ 이면 슈바르츠실트로 환원된다.

계량의 퍼텐셜 이론적 의미: 중력을 그래비토-전기장 $\mathbf{E}_g$ 와 그래비토-자기장 $\mathbf{B}_g$ 로 분리하면:

$$\mathbf{B}_g \equiv \nabla \times \mathbf{h}, \qquad \mathbf{h} \equiv (h_{01}, h_{02}, h_{03})$$

이 $\mathbf{B}_g$ 가 자이로스코프에 세차를 일으키는 **렌즈-티링 효과**의 원천이다.

### 2단계: 렌즈-티링 세차율 유도

자이로스코프(스핀 $\mathbf{S}$)가 회전 질량 주위를 공전할 때, 그래비토-자기장에 의한 세차 방정식:

$$\frac{d\mathbf{S}}{d\tau} = \boldsymbol{\Omega}_{\rm LT} \times \mathbf{S}$$

약한 장 근사에서 렌즈-티링 세차 각속도:

$$\boldsymbol{\Omega}_{\rm LT} = \frac{G}{c^2 r^3}\left[3(\mathbf{J}\cdot\hat{r})\hat{r} - \mathbf{J}\right] + \frac{2G}{c^2 r^3}\mathbf{J}$$

더 정확하게는 위성 위치 $\mathbf{r}$ 에서:

$$\boldsymbol{\Omega}_{\rm LT} = \frac{G}{c^2 r^3}\left[3(\mathbf{J}\cdot\hat{r})\hat{r} - \mathbf{J}\right]$$

$\mathbf{J} = J\hat{z}$, 궤도 평면이 적도면이면 ($\hat{r} \perp \hat{z}$):

$$\Omega_{\rm LT} = \frac{GJ}{c^2 r^3}$$

지구 적도 궤도에서의 렌즈-티링 세차율 (수치 대입):

$$\Omega_{\rm LT} = \frac{GJ_\oplus}{c^2 r_{\rm orbit}^3} \approx \frac{(6.67\times10^{-11})(7\times10^{33})}{(9\times10^{16})(7.02\times10^6)^3} \approx 0.040\,\text{arcsec/yr}$$

$\square$

### 3단계: 커 계량의 정확한 형태

회전 질량의 완전한 GR 해는 **커 계량**이다. 매개변수: 질량 $M$, 비차원 스핀 파라미터 $a \equiv J/(Mc)$ (단위: 길이, $|a| \leq GM/c^2$).

보이어-린드키스트 좌표에서:

$$ds^2 = -\left(1-\frac{r_s r}{\Sigma}\right)c^2 dt^2 - \frac{2r_s r a \sin^2\theta}{\Sigma}c\, dt\, d\phi$$
$$+ \frac{\Sigma}{\Delta}dr^2 + \Sigma\, d\theta^2 + \left(r^2 + a^2 + \frac{r_s r a^2\sin^2\theta}{\Sigma}\right)\sin^2\theta\, d\phi^2$$

여기서:
$$\Sigma \equiv r^2 + a^2\cos^2\theta, \qquad \Delta \equiv r^2 - r_s r + a^2, \qquad r_s = \frac{2GM}{c^2}$$

핵심 항: $g_{t\phi} = -\frac{r_s r a \sin^2\theta}{\Sigma}c \neq 0$ — 이것이 프레임 끌림의 수학적 원천이다. $a = 0$ 이면 $g_{t\phi} = 0$, 슈바르츠실트로 환원. $\square$

### 4단계: 사건의 지평선과 작용권

$\Delta = 0$ 을 풀면 **사건의 지평선**:

$$r_\pm = \frac{r_s}{2} \pm \sqrt{\left(\frac{r_s}{2}\right)^2 - a^2}$$

바깥 지평선: $r_+ = GM/c^2 + \sqrt{(GM/c^2)^2 - a^2}$.

**작용권(ergosphere):** $g_{tt} = 0$ 인 표면:

$$g_{tt} = -1 + \frac{r_s r}{\Sigma} = 0 \implies r_{\rm ergo} = \frac{r_s}{2} + \sqrt{\left(\frac{r_s}{2}\right)^2 - a^2\cos^2\theta}$$

적도($\theta = \pi/2$)에서 $r_{\rm ergo} = r_s$, 극($\theta = 0$)에서 $r_{\rm ergo} = r_+$.

$$r_+ \leq r_{\rm ergo} \leq r_s$$

작용권($r_+ < r < r_{\rm ergo}$)에서 정적 관측자는 존재할 수 없다. $g_{tt} > 0$ 이면 $\phi$ 방향이 시간꼴이 되어, 모든 관측자가 블랙홀 회전 방향으로 회전해야 한다. $\square$

### 5단계: 프레임 끌림 각속도

작용권 내부에서 공변 정지 관측자(ZAMO, Zero Angular Momentum Observer)의 각속도:

$$\Omega_{\rm ZAMO} = -\frac{g_{t\phi}}{g_{\phi\phi}} = \frac{r_s r a c}{(r^2+a^2)\Sigma + r_s r a^2\sin^2\theta}$$

이것이 시공간이 "흐르는" 각속도다. 사건의 지평선 $r \to r_+$ 에서:

$$\Omega_H = \frac{a c}{r_+^2 + a^2} = \frac{J c^3}{2GMr_+ \cdot M}$$

이것이 **블랙홀 지평선 각속도** — 커 블랙홀 열역학의 첫 번째 법칙에 $\Omega_H$ 가 "온도"의 역할을 한다. $\square$

### 6단계: 펜로즈 과정

작용권에서 에너지 추출이 가능하다. 입자 A 가 작용권에 진입해 B 와 C 로 분열될 때:

$$E_A = E_B + E_C$$

C 가 음에너지 궤도($E_C < 0$)로 지평선 안으로 떨어지면 B 는 에너지 $E_B = E_A - E_C > E_A$ 를 가지고 탈출한다. 에너지 보존은 만족하지만, C 가 가져간 음에너지가 블랙홀의 에너지(질량+각운동량)를 감소시킨다. 추출 가능한 최대 에너지: $a = GM/c^2$ (최대 회전)일 때 블랙홀 에너지의 약 29%. $\square$

---

## 🧪 실험·관측 증거

**Gravity Probe B (2011년 최종 결과):**
- 측지 세차(geodetic precession): GR 예측 $-6606.1\,\text{mas/yr}$, 측정 $-6601.8 \pm 18.3\,\text{mas/yr}$ (0.28% 일치)
- 렌즈-티링 세차: GR 예측 $-39.2\,\text{mas/yr}$, 측정 $-37.2 \pm 7.2\,\text{mas/yr}$ (19% 오차, 예측 방향 일치) ✅

**LAGEOS 위성 레이저 측정:** 두 레이저 거리 측정 위성의 궤도 노드 세차를 측정해 렌즈-티링 효과를 ~10% 수준에서 검출 (Ciufolini et al. 1998, 2004).

**EHT 관측 및 블랙홀 스핀:** M87* 이미지의 밝기 비대칭이 블랙홀 스핀 방향과 일관적. GRMHD 시뮬레이션과 비교해 $a/M > 0.5$ 추정.

**X선 스펙트럼 및 ISCO:** Cygnus X-1 의 강착 원반 내측 반지름에서 추론한 스핀 $a/M \approx 0.95$. 강착 원반의 ISCO 반지름 $r_{\rm ISCO}$ 가 스핀에 의존한다 ($a = M$ 에서 $r_{\rm ISCO} = r_+$, $a = 0$ 에서 $r_{\rm ISCO} = 3r_s$).

---

## 🔬 경계

**최대 스핀 한계 $a \leq GM/c^2$:** $a > GM/c^2$ 이면 $\Delta > 0$ 이 항상 성립 — 지평선이 없는 **벌거벗은 특이점(naked singularity)**이 나타난다. 우주 검열(Cosmic Censorship Conjecture, Penrose)은 이를 금지한다고 주장하지만, 수학적 반례가 일부 존재한다 — 미해결 문제.

**플랑크 각운동량:** 각운동량이 $J \sim \hbar$ (플랑크 스케일) 이 되면 스핀 파라미터 $a \sim l_P$ — 커 계량이 양자 수정을 받아야 한다.

**강착 원반 물리의 한계:** ISCO 안쪽의 입자 역학은 MHD + 복사 이송이 필요 — 순수 측지선 역학으로 기술 불가.

---

## 🧬 횡단 원리

**대칭과 보존:** 커 시공간은 두 개의 킬링 벡터를 가진다: $\partial_t$ (에너지 보존)와 $\partial_\phi$ (각운동량 보존). 추가로 숨겨진 대칭인 **카터 상수(Carter constant)** $K$ 가 존재해 측지선이 적분 가능하다. 이 네 번째 보존량은 대칭으로 직접 보이지 않는 킬링 텐서 $K_{\mu\nu}$ 에서 나온다 — 대칭이 항상 명시적이지 않다는 깊은 교훈.

**최소작용:** 커 측지선도 $\delta\int ds = 0$ 에서 나온다. 카터 상수의 발견은 이 변분 문제가 적분 가능(separable)함을 보였다 — 복잡한 시공간에서도 변분 원리는 작동한다.

**펜로즈 과정과 열역학:** 블랙홀 면적 정리($dA \geq 0$) + 펜로즈 과정 → 블랙홀 열역학 제2법칙의 씨앗. 이는 호킹 복사 이론으로 이어진다.

---

## 🪜 창발

- **black-holes-distilled (L4):** 커 블랙홀의 완전한 분석 — 카터 상수, 에너지 추출 최대 효율, 블랙홀 열역학 4법칙.
- **astrophysics-distilled (L4):** 강착 원반 물리, 상대론적 제트, 블라자(Blazar) 파워.
- **quantum-gravity (L5):** 호킹 복사 $T_H \propto 1/M$ 와 벌거벗은 특이점 문제.
- **holographic-principle (L5):** 블랙홀 엔트로피 $S = A/4l_P^2$ (베켄슈타인-호킹), 커 블랙홀의 엔트로피.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 현재 상태 |
|------|-----------|-----------|
| 렌즈-티링 세차 $\Omega_{\rm LT} \approx 39.2\,\text{mas/yr}$ (지구) | Gravity Probe B | ✅ $-37.2 \pm 7.2\,\text{mas/yr}$ |
| 측지 세차 $\approx 6606.1\,\text{mas/yr}$ | Gravity Probe B | ✅ 0.28% 일치 |
| LAGEOS 궤도 노드 렌즈-티링 | 레이저 거리 측정 | ✅ ~10% 수준 |
| 블랙홀 스핀에 따른 ISCO 반지름 | X선 스펙트럼 | ✅ Cygnus X-1 등 |
| 블랙홀 그림자의 스핀 비대칭 | EHT VLBI | ✅ M87*, Sgr A* |
| 벌거벗은 특이점 없음 (우주 검열) | 이론·수치 시뮬레이션 | ⚠️ 미확정 |
| 커 블랙홀 유일성(No-hair theorem) | 중력파 링다운 스펙트럼 | ✅ 부분 확인 |

---

## 🤔 다음 질문

- 커 블랙홀을 시간 여행 기계로 사용할 수 있는가? → [04. 웜홀과 시간여행](./04-wormholes-time-travel.md)
- GR 이 무너지는 곳 — 블랙홀 특이점, 플랑크 스케일 — 에서 어떤 일이 일어나는가? → [05. GR의 한계](./05-limits-of-gr.md)
- 블랙홀 열역학(4법칙)과 호킹 복사는 어디서 나오는가? → black-holes-distilled (L4)

---

## 🧮 수치 실험

### 실험 1: 커 블랙홀의 작용권과 사건의 지평선 시각화

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import FancyArrowPatch

# 기하 단위: G = c = 1, M = 1
M = 1.0
r_s = 2 * M  # = 2

fig, axes = plt.subplots(1, 3, figsize=(15, 6))
spin_params = [0.0, 0.6, 0.998]  # 비차원 스핀 a/M
titles = ['슈바르츠실트 ($a=0$)', '중간 스핀 ($a=0.6M$)', '최대 회전 ($a\\approx M$)']

for ax, a_spin, title in zip(axes, spin_params, titles):
    a = a_spin * M

    theta = np.linspace(0, 2*np.pi, 500)

    # 사건의 지평선 r_+
    discriminant = (r_s/2)**2 - a**2
    if discriminant >= 0:
        r_plus = r_s/2 + np.sqrt(discriminant)
    else:
        r_plus = r_s/2  # 이 경우는 발생하지 않음 (a <= M 조건)

    # 작용권: g_tt = 0 → r_ergo(θ) = r_s/2 + sqrt((r_s/2)² - a²cos²θ)
    theta_range = np.linspace(0, np.pi, 500)
    r_ergo = r_s/2 + np.sqrt(np.maximum((r_s/2)**2 - a**2 * np.cos(theta_range)**2, 0))

    # 극좌표 → 직교 좌표
    x_ergo = r_ergo * np.sin(theta_range)
    z_ergo = r_ergo * np.cos(theta_range)
    # 대칭으로 왼쪽도 그리기
    ax.plot(x_ergo, z_ergo, 'r-', linewidth=2.5, label=f'작용권 $r_{{\\rm ergo}}(\\theta)$')
    ax.plot(-x_ergo, z_ergo, 'r-', linewidth=2.5)

    # 사건의 지평선 (구)
    x_h = r_plus * np.sin(theta_range)
    z_h = r_plus * np.cos(theta_range)
    ax.fill(np.concatenate([x_h, -x_h[::-1]]),
            np.concatenate([z_h, z_h[::-1]]),
            color='black', alpha=0.8, label=f'사건의 지평선 $r_+={r_plus:.2f}M$')
    ax.fill_betweenx(z_ergo, -x_ergo, x_ergo, alpha=0.15, color='red', label='작용권 내부')

    # ISCO 반지름 (적도면)
    if a == 0:
        r_isco = 6 * M  # 슈바르츠실트
    else:
        # 근사: 공동-회전 ISCO (Bardeen 1972)
        Z1 = 1 + (1-(a/M)**2)**(1/3) * ((1+a/M)**(1/3) + (1-a/M)**(1/3))
        Z2 = np.sqrt(3*(a/M)**2 + Z1**2)
        r_isco = M * (3 + Z2 - np.sqrt((3-Z1)*(3+Z1+2*Z2)))

    circle_isco = plt.Circle((0,0), r_isco, fill=False, color='blue',
                              linewidth=1.5, linestyle='--')
    ax.add_patch(circle_isco)
    ax.text(r_isco*0.7, -r_isco*0.7, f'ISCO\n$r={r_isco:.2f}M$', fontsize=7, color='blue')

    ax.set_xlim(-4, 4)
    ax.set_ylim(-4, 4)
    ax.set_aspect('equal')
    ax.set_xlabel('$x/M$', fontsize=11)
    ax.set_ylabel('$z/M$', fontsize=11)
    ax.set_title(title, fontsize=11)
    ax.legend(fontsize=7, loc='upper right')
    ax.grid(True, alpha=0.2)
    ax.axhline(0, color='gray', alpha=0.3)
    ax.axvline(0, color='gray', alpha=0.3)

    # 스핀 화살표
    ax.annotate('', xy=(0, 2.5), xytext=(0, 1.5),
                arrowprops=dict(arrowstyle='->', color='green', lw=2))
    ax.text(0.1, 2.0, '$J$', fontsize=12, color='green')

plt.suptitle('커 블랙홀: 스핀에 따른 사건의 지평선·작용권·ISCO 변화', fontsize=12, y=1.02)
plt.tight_layout()
plt.savefig('kerr_ergosphere.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: kerr_ergosphere.png")

# 수치 출력
print("\n스핀 파라미터별 특성값 (M=1, G=c=1 단위):")
print(f"{'a/M':>6} | {'r_+/M':>6} | {'r_ergo(π/2)/M':>14} | {'r_ISCO/M':>9}")
print("-" * 45)
for a_spin in [0.0, 0.3, 0.6, 0.9, 0.998]:
    a = a_spin * M
    r_plus = r_s/2 + np.sqrt((r_s/2)**2 - a**2)
    r_ergo_eq = r_s/2 + np.sqrt((r_s/2)**2)  # θ=π/2에서 r_ergo = r_s
    if a_spin == 0:
        r_isco = 6*M
    else:
        Z1 = 1 + (1-a_spin**2)**(1/3)*((1+a_spin)**(1/3)+(1-a_spin)**(1/3))
        Z2 = np.sqrt(3*a_spin**2+Z1**2)
        r_isco = M*(3+Z2-np.sqrt((3-Z1)*(3+Z1+2*Z2)))
    print(f"{a_spin:>6.3f} | {r_plus:>6.3f} | {r_ergo_eq:>14.3f} | {r_isco:>9.3f}")
```

---

## 📚 연습문제

**문제 1 (기초):** 커 계량에서 $a = 0$ 으로 극한을 취해 슈바르츠실트 계량이 됨을 확인하라. 또한 $M \to 0$ 극한에서 어떤 계량이 나오는가?

<details>
<summary>해설</summary>

$a = 0$ 으로 두면 $\Sigma = r^2$, $\Delta = r^2 - r_s r = r(r - r_s)$, $g_{t\phi} = 0$ 이 되어:

$$ds^2 = -\left(1-\frac{r_s}{r}\right)c^2 dt^2 + \frac{dr^2}{1-r_s/r} + r^2(d\theta^2 + \sin^2\theta\, d\phi^2)$$

정확히 슈바르츠실트 계량이다. $\square$

$M \to 0$ 극한: $r_s \to 0$, $\Sigma = r^2 + a^2\cos^2\theta$, $\Delta = r^2 + a^2$. 이때:

$$ds^2 = -c^2 dt^2 + \frac{\Sigma}{\Delta}dr^2 + \Sigma\, d\theta^2 + (r^2+a^2)\sin^2\theta\, d\phi^2$$

이것은 민코프스키 시공간을 **타원체 좌표**(oblate spheroidal coordinates)로 표현한 것이다. 즉 커 계량은 $M \to 0$ 에서 평탄 시공간으로 환원된다. $\square$

</details>

**문제 2 (심화):** 커 블랙홀 주위의 적도면 원형 궤도에 대해, 에너지 $E$ 와 각운동량 $L$ 의 효율적 상관식을 이용해 ISCO(최내 안정 원궤도) 반지름이 $a = 0$ 일 때 $r_{\rm ISCO} = 6GM/c^2$, $a = M$(최대 회전, 공동-회전)일 때 $r_{\rm ISCO} = GM/c^2$ 임을 유도하는 과정을 서술하라.

<details>
<summary>해설</summary>

커 시공간의 적도면($\theta = \pi/2$) 원형 측지선에서 에너지 $E$ 와 각운동량 $L$ 은 킬링 벡터 $\partial_t, \partial_\phi$ 에서 나오는 보존량이다.

유효 퍼텐셜 $V_{\rm eff}(r; E, L, a)$ 를 정의하고, 원형 궤도 조건 $V_{\rm eff} = 0$, $V'_{\rm eff} = 0$ 을 연립해 $E(r)$, $L(r)$ 을 구한다.

ISCO 는 $V''_{\rm eff} = 0$ 조건을 추가로 만족하는 반지름이다. 이 세 조건을 연립하면 (기하 단위 $G = c = 1$, $M = 1$):

Bardeen(1972)의 결과: 공동-회전($L > 0$) ISCO,

$$r_{\rm ISCO} = M\left\{3 + Z_2 - \left[(3-Z_1)(3+Z_1+2Z_2)\right]^{1/2}\right\}$$

$$Z_1 = 1 + (1-a^2)^{1/3}\left[(1+a)^{1/3}+(1-a)^{1/3}\right]$$
$$Z_2 = (3a^2+Z_1^2)^{1/2}$$

$a = 0$: $Z_1 = 3$, $Z_2 = 3$, $r_{\rm ISCO} = 6M$ $\square$

$a = M = 1$: $Z_1 = 1$, $Z_2 = 2$, $r_{\rm ISCO} = 1 = r_+ = GM/c^2$ $\square$

물리적 의미: 스핀이 클수록 공동-회전 궤도의 ISCO 가 지평선 가까이 수축한다 → 강착 원반이 더 많은 에너지를 복사한다.

</details>

**문제 3 (논문 비평):** Gravity Probe B 의 최종 과학 결과(Everitt et al. 2011, *PRL* **106**, 221101)에서 렌즈-티링 세차의 검출 오차가 측지 세차(0.3%)보다 훨씬 큰 19%인 이유를 계통 오차 관점에서 설명하고, 향후 어떤 방법(LARES-2, pulsar timing, EHT)이 더 정밀한 렌즈-티링 측정을 가능하게 하는지 논하라.

<details>
<summary>해설</summary>

렌즈-티링 효과의 크기($\sim 39\,\text{mas/yr}$)는 측지 세차($\sim 6606\,\text{mas/yr}$)의 약 1/170 수준이다. Gravity Probe B의 주요 계통 오차:

① **자이로스코프 표면 전위 패치(patch effect):** 자이로스코프 쿼츠 구의 표면 불균일한 정전기 전위가 예상보다 훨씬 큰 드리프트를 유발했다. 이것이 렌즈-티링 추출에서 지배적 오차였다.

② 신호 방향: 렌즈-티링 세차는 남북 방향(궤도면에 수직), 측지 세차는 동서 방향이다. 두 효과를 분리하는 데 잡음이 불균등하게 기여한다.

향후 개선 방향:
- **LARES-2 (2022년 발사):** 레이저 거리 측정 위성 쌍으로 렌즈-티링 측정 정밀도를 0.2% 수준으로 목표.
- **펄사 타이밍:** 이중 펄사 PSR J0737-3039의 자이로스코프적 세차 측정으로 중성자별 주변 렌즈-티링 효과 제약.
- **EHT + GRMHD:** M87* 등의 스핀 파라미터 $a/M$ 을 고해상도 이미지와 스펙트럼으로 측정하면 커 계량을 직접 검증.

</details>

---

🧩 **Principle** — 회전하는 질량은 계량의 비대각 성분 $g_{t\phi} \neq 0$ 을 통해 국소 관성계를 자신의 회전 방향으로 끌어당기고(렌즈-티링), 작용권에서는 정적 관측자가 존재할 수 없다.
🔬 **Boundary** — $a > GM/c^2$ 이면 벌거벗은 특이점이 나타난다는 우주 검열 가설은 수학적으로 미확정이며, 블랙홀 스핀의 양자 영역은 커 계량의 수정을 요구한다.
🪜 **Emergence** — 강착 원반 물리, 상대론적 제트, 블랙홀 열역학(4법칙), 호킹 복사가 위 레이어(black-holes L4, quantum-gravity L5)에서 전개된다.

---

<div align="center">

[◀ 이전: 팽창하는 우주](./02-expanding-universe.md) · [🏠 README](../README.md) · [다음: 웜홀과 시간여행 ▶](./04-wormholes-time-travel.md)

</div>

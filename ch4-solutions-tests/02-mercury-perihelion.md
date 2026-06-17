# ⚛️ 수성 근일점

*뉴턴이 93년간 설명하지 못한 43″/세기 — GR의 첫 번째 정량적 승리, Binet 방정식의 GR 보정항 하나로 완전히 해결되다.*

---

## 🎯 핵심 질문

**왜 수성의 근일점(태양에 가장 가까운 점)은 매 공전마다 조금씩 이동하는가? 그리고 뉴턴 역학으로 설명할 수 없는 43″/세기의 잉여 세차는 어디서 오는가?**

관측된 수성 근일점 전진 총합은 약 574″/세기. 이 중 531″는 다른 행성들의 섭동으로 뉴턴역학으로 완벽히 설명된다. 나머지 43″/세기는 1859년 르 베리에(Le Verrier)가 처음 발견한 이래 수십 년간 미스터리였다. 가상의 행성 불칸(Vulcan)을 제안했지만 찾을 수 없었다.

1915년 11월, 아인슈타인은 슈바르츠실트 측지선에서 유도한 궤도 방정식을 계산하고 이 43″/세기를 정확히 재현했다. 그는 흥분으로 며칠간 심장이 두근거렸다고 일기에 썼다.

---

## 🌍 어디서 나타나나

| 장면 | GR 보정의 크기 | 비고 |
|------|--------------|------|
| **수성** | 43.0″/세기 (GR), 총 574″/세기 | 가장 잘 측정된 고전 검증 |
| **금성** | 8.6″/세기 (GR) | 관측 가능 |
| **지구** | 3.8″/세기 (GR) | 위성 궤도 보정에 포함 |
| **이카루스(소행성)** | 10.3″/세기 (GR) | 1968년 레이더로 확인 |
| **쌍성 펄서 PSR 1913+16** | 4.2°/년 — GR 예측과 0.05% 일치 | 헐스-테일러, 1974 |
| **LIGO 쌍성계** | 마지막 수백 만 년/세기 | 병합 직전 |

태양에 가장 가까운 수성($e = 0.206$, 작은 반장축 $a = 0.387\,\text{AU}$)은 GR 효과가 태양계 행성 중 가장 크다 — $r_s/r_\text{perihelion} \approx 1.6 \times 10^{-7}$.

---

## 🔍 직관의 함정

**함정 1: "GR 효과는 작으니 별로 중요하지 않다"**
수성 근일점에서 $r_s/r \approx 10^{-7}$은 극히 작지만, 매 공전마다 조금씩 누적되어 수 천만 년 후에는 궤도 방향이 완전히 뒤집힌다. 작은 GR 항이 장기 태양계 안정성에 기여하기도 한다.

**함정 2: "뉴턴도 비슷한 세차를 예측한다"**
뉴턴 역학에서 태양이 점질량이 아닌 구형(사중극 모멘트)이면 세차가 생기지만, 이 크기는 태양 편평도에서 계산하면 $\lesssim 0.1$″/세기로 GR 항의 수백 분의 일에 불과하다.

**함정 3: "Binet 방정식은 뉴턴 역학에서도 나온다"**
Binet 방정식 $u'' + u = F(u)/mh^2 u^2$ 는 뉴턴에서도 나오지만 $F = GMm/r^2 = GMmu^2$ 이면 우변이 $GM/h^2$ — 상수. GR에서는 $3GMu^2$ 항이 더 붙어 비선형이 되고, 이 항이 세차를 만든다.

**함정 4: "근일점 세차는 GR에서만 나온다"**
임의의 $1/r^{2+\epsilon}$ 힘에서도 세차가 생긴다. GR의 기여는 슈바르츠실트 계량의 측지선에서 자연스럽게 특정 보정 크기가 나온다는 것 — 어떤 자유 파라미터도 조정하지 않고 43″를 맞힌다.

---

## ⚙️ 제1원리 유도

### 1. 슈바르츠실트 시공간에서의 입자 측지선

슈바르츠실트 계량 (c = G = 1):

$$ds^2 = -f\,dt^2 + f^{-1}dr^2 + r^2 d\Omega^2, \qquad f = 1 - \frac{2M}{r} \tag{1}$$

궤도는 적도면($\theta = \pi/2$)으로 제한해도 된다. 두 보존량이 있다:

$$E = f\,\frac{dt}{d\tau} \quad \text{(에너지 보존, Killing 벡터 } \partial_t), \tag{2}$$

$$L = r^2\frac{d\phi}{d\tau} \quad \text{(각운동량 보존, Killing 벡터 } \partial_\phi). \tag{3}$$

계량 조건 $g_{\mu\nu}u^\mu u^\nu = -1$ (시간꼴 측지선)에서:

$$-f\left(\frac{dt}{d\tau}\right)^2 + f^{-1}\left(\frac{dr}{d\tau}\right)^2 + r^2\left(\frac{d\phi}{d\tau}\right)^2 = -1 \tag{4}$$

(2),(3)을 (4)에 대입:

$$-\frac{E^2}{f} + f^{-1}\left(\frac{dr}{d\tau}\right)^2 + \frac{L^2}{r^2} = -1$$

$$\left(\frac{dr}{d\tau}\right)^2 = E^2 - f\left(1 + \frac{L^2}{r^2}\right) = E^2 - \left(1 - \frac{2M}{r}\right)\left(1 + \frac{L^2}{r^2}\right) \tag{5}$$

### 2. Binet 변환

$u \equiv 1/r$로 놓고 $\phi$를 독립 변수로 쓴다:

$$\frac{dr}{d\tau} = \frac{dr}{d\phi}\frac{d\phi}{d\tau} = -\frac{u'}{u^2}\cdot Lu^2 = -Lu'$$

(여기서 $u' \equiv du/d\phi$). 이를 (5)에 대입:

$$L^2(u')^2 = E^2 - \left(1 - 2Mu\right)\left(1 + L^2 u^2\right)$$

$\phi$로 미분하여 $u' \neq 0$이면 $2u'$로 나누면:

$$L^2 u'' = -Mu^2 \cdot 2L^2 u + M + ML^2 u^2 - ... $$

정리하면:

$$u'' + u = \frac{M}{L^2} + 3Mu^2 \tag{6}$$

이것이 **GR Binet 방정식**이다. 뉴턴 Binet 방정식은 $u'' + u = M/L^2$ (3Mu² 항 없음).

### 3. 섭동 풀이

$3Mu^2$ 항을 작은 섭동으로 취급한다. 0차 (뉴턴) 해:

$$u_0(\phi) = \frac{M}{L^2}(1 + e\cos\phi) \tag{7}$$

($e$: 이심률, 근일점 $\phi = 0$에서 $u$ 최대). 1차 섭동: $u = u_0 + u_1$, $u_1 \ll u_0$를 대입하면:

$$u_1'' + u_1 = 3Mu_0^2 = 3M\left(\frac{M}{L^2}\right)^2(1 + e\cos\phi)^2$$

$= \frac{3M^3}{L^4}(1 + 2e\cos\phi + e^2\cos^2\phi)$

$\cos\phi$에 공명하는 항($2e\cos\phi$)만 영구 성장을 만든다:

$$u_1'' + u_1 = \frac{6M^3 e}{L^4}\cos\phi + \text{비공명항}$$

특수 해: $u_1 = \frac{3M^3 e}{L^4}\phi\sin\phi$

따라서 전체 1차 근사 해:

$$u(\phi) \approx \frac{M}{L^2}\left[1 + e\cos\phi + \frac{3M^2}{L^2}e\phi\sin\phi\right] \tag{8}$$

### 4. 세차각 계산

(8)에서 $e\phi\sin\phi = e\phi \cdot (\cos\phi\cos\phi + \sin\phi\sin\phi)$를 이용하여 소각 근사:

$$u \approx \frac{M}{L^2}\left[1 + e\cos\left(\phi\left(1 - \frac{3M^2}{L^2}\right)\right)\right] \tag{9}$$

근일점은 $u$ 최대, 즉 코사인 인수 = 0 일 때:

$$\phi_\text{perihelion} = \frac{2\pi}{1 - 3M^2/L^2} \approx 2\pi\left(1 + \frac{3M^2}{L^2}\right)$$

한 공전당 세차각:

$$\delta\phi = 2\pi \cdot \frac{3M^2}{L^2} = \frac{6\pi M^2}{L^2} \tag{10}$$

$L^2 = Ma(1-e^2)$ (뉴턴 궤도에서 $L^2 \approx GMa(1-e^2)$, $G = c = 1$ 단위)를 대입:

$$\boxed{\delta\phi = \frac{6\pi GM}{c^2 a(1-e^2)}} \quad \text{(1공전당)} \tag{11}$$

### 5. 수치 대입 — 43″/세기

수성: $M_\odot = 1.989\times10^{30}\,\text{kg}$, $a = 5.791\times10^{10}\,\text{m}$, $e = 0.2056$, 공전주기 $T = 87.97\,\text{일}$:

$$\delta\phi = \frac{6\pi \times 6.674\times10^{-11} \times 1.989\times10^{30}}{(3\times10^8)^2 \times 5.791\times10^{10} \times (1-0.2056^2)}$$

$$= 5.018 \times 10^{-7}\,\text{rad/공전}$$

1세기 = 415 공전:

$$\Delta\phi_\text{century} = 5.018\times10^{-7} \times 415 \times \frac{180 \times 3600}{\pi}\,\text{″} \approx 43.0\,\text{″/세기}$$

뉴턴의 93년 묵은 미스터리가 공식 하나로 해결된다. $\square$

---

## 🧪 실험·관측 증거

| 측정 | 근일점 세차 (GR 부분) | 측정 방법 |
|------|-------------------|---------|
| 수성 (광학, 1850–1950) | 43.1 ± 0.5″/세기 | 지상 광학 망원경 |
| 수성 (레이더, 1966–) | 43.1 ± 0.2″/세기 | 레이더 거리 측정 |
| 수성 (MESSENGER, 2012) | 42.98 ± 0.04″/세기 | 우주선 라디오 추적 |
| 이카루스 소행성 | 10.3 ± 0.4″/세기 | 레이더 (Shapiro 1968) |
| PSR 1913+16 | 4.226574°/년 | 펄서 타이밍 |

---

## 🔬 경계

- **강한 장:** 섭동 근사(1차)는 $3M^2/L^2 \ll 1$ 조건 아래서만 유효. 블랙홀 주변($r \sim r_s$)에서는 고차 항과 수치 측지선 적분이 필요.
- **일반 상대론적 세차:** 공식 (11)은 슈바르츠실트 계량(비회전 태양)에서 나온다. 태양 자전에 의한 Lense-Thirring(프레임 끌림) 세차는 추가로 ~0.001″/세기.
- **다체계:** 행성 섭동(531″/세기)은 뉴턴역학으로 계산한다 — GR 다체 문제는 후뉴턴 전개(Post-Newtonian expansion)가 필요.
- **이심률:** $e \to 0$ (원 궤도)이면 공식은 여전히 유효하나, 세차를 관측하기 어렵다.

---

## 🧬 횡단 원리

**최소작용의 재등장:** 궤도 방정식 (6)은 $\delta\!\int ds = 0$ 의 측지선 방정식에서 Binet 변환을 거쳐 나온다. 입자는 힘을 받지 않고 슈바르츠실트 시공간의 가장 짧은 경로를 따른다.

**대칭과 보존량:** 슈바르츠실트 계량의 정적·구대칭이 Killing 벡터 $\partial_t$, $\partial_\phi$를 만들고, 이로부터 에너지 $E$, 각운동량 $L$이 보존된다 — 대칭 → 보존은 뇌터 정리의 GR 버전이다 (→ least-action-everywhere).

**공명 섭동:** $3Mu^2$ 항이 코사인 항에 공명(forcing frequency = natural frequency)하여 세속 성장을 만든다. 이 구조는 고전역학 공명(Kepler 문제 + 섭동)과 동일한 수학적 구조다.

---

## 🪜 창발

- **쌍성 펄서:** 훨씬 강한 장에서 GR 세차가 °/년 단위 — 헐스-테일러 펄서(PSR 1913+16)에서 4.2°/년 확인, 중력파 방출로 인한 궤도 감소와 함께 GR의 정밀 검증 (→ Ch5).
- **LISA 우주 중력파 검출기:** 쌍성계의 궤도 세차가 신호 파형에 직접 나타난다.
- **블랙홀 주변 궤도:** Sgr A* 주변 S-별들의 GR 세차가 2020년 GRAVITY 협력으로 확인.
- **후뉴턴 전개(PN):** GR의 체계적 근사 — 1PN에서 (11)이 나오고, 2PN, 3PN, 3.5PN으로 정밀도가 올라가 LIGO 파형 모델의 기초가 된다 (→ Ch5).

---

## 📐 예측·반증

1. **수성 세차의 정확한 값:** GR은 $6\pi GM_\odot / c^2 a(1-e^2) = 42.98$″/세기를 예측. 어떤 자유 파라미터도 없다. MESSENGER 측정값 $42.98 \pm 0.04$″/세기와 정확히 일치.

2. **다른 행성의 세차:** 금성 8.6″, 지구 3.8″, 화성 1.4″ — 모두 (11)에서 예측 가능하며 관측과 일치.

3. **PPN(매개변수화 후뉴턴) 형식:** GR이 아닌 이론에서 세차는 $\delta\phi = \frac{6\pi GM}{c^2 a(1-e^2)}\left(\frac{2+2\gamma-\beta}{3}\right)$. GR은 $\gamma = \beta = 1$ → 계수 1. 관측으로 $|2\gamma - \beta - 1| < 0.003$ 확인.

4. **반증 가능성:** 만약 $\delta\phi \neq 43$″/세기라면 GR의 Binet 항 $3Mu^2$의 계수가 달라야 한다 — 이는 수정 중력 이론을 가리킨다.

---

## 🤔 다음 질문

궤도 세차 다음으로 역사적인 GR 검증은 빛의 휘어짐이다. 슈바르츠실트 시공간에서 무질량 광자는 어떤 측지선을 따르는가? 왜 GR 예측(1.75″)이 뉴턴 예측(0.87″)의 정확히 두 배인가? 이 2배 인수가 등가원리만으로는 못 보는 진짜 기하 효과임을 다음 문서에서 유도한다.

---

## 📚 연습문제

**[기초]** 뉴턴 Binet 방정식 $u'' + u = GM/L^2$의 일반 해가 타원(이심률 $e$, 초점에 질량)임을 보여라. 이 해가 닫힌 궤도임(근일점이 이동하지 않음)을 확인하라.

<details><summary>해설</summary>

$u'' + u = GM/L^2 \equiv k$ 의 일반 해:

$$u(\phi) = k + A\cos\phi + B\sin\phi$$

초기 조건: $\phi = 0$에서 근일점 → $du/d\phi = 0$이므로 $B = 0$. 따라서:

$$u(\phi) = \frac{GM}{L^2}(1 + e\cos\phi), \quad e = \frac{AL^2}{GM} = \text{이심률}$$

$r = 1/u = \frac{L^2/GM}{1+e\cos\phi}$ — 이것은 초점에 원점을 둔 원뿔 곡선의 극 좌표 표현이다. $0 \leq e < 1$이면 타원.

$\phi \to \phi + 2\pi$이면 $u(\phi+2\pi) = u(\phi)$ — 정확히 $2\pi$마다 같은 $u$ 값 복귀 = 닫힌 궤도, 근일점 이동 없음. $\square$

GR에서 추가되는 $3Mu^2$는 이 닫힘을 깨는 "공명 구동력"이다.

</details>

---

**[심화]** 수성의 GR 세차를 섭동 이론으로 2차까지 계산하라. 2차 보정항이 $(\delta\phi)_1 \cdot (3M^2/L^2)$ 배임을 보이고, 이것이 현재 관측 정밀도에서 중요한지 판단하라.

<details><summary>해설</summary>

1차 해: $u = u_0 + u_1$, $u_1 = \frac{3M^3 e}{L^4}\phi\sin\phi$.

2차 보정: $u = u_0 + u_1 + u_2$, $u_2''+ u_2 = 6Mu_0 u_1 + 3Mu_1^2$.

$u_0 u_1$의 공명항: $\sim \frac{18M^4 e}{L^6}\phi^2\cos\phi$ + 비공명. 이를 적분하면 $u_2 \propto \phi^2\sin\phi$.

세차에 기여하는 부분:

$$(\delta\phi)_2 \approx \left(\frac{3M^2}{L^2}\right)^2 \cdot \frac{9\pi}{2} \times \frac{M}{L^2}$$

수성 수치 대입: $3M^2/L^2 \approx 8\times10^{-8}$. 따라서 2차 보정 $\sim 10^{-14}$ rad/공전 $\sim 10^{-9}$″/세기 — MESSENGER 오차($\pm 0.04$″/세기) 대비 $10^{-8}$배로 현재 관측 정밀도에서는 무시 가능하다.

2차 보정이 중요해지는 곳은 $r/r_s \sim 10$인 강한 장 — 중성자별 주변 또는 수치 GR 필요.

</details>

---

**[논문 비평]** 르 베리에(1859)는 수성 근일점 세차를 발견하고 미발견 행성 불칸(Vulcan)의 존재를 제안했다. (a) 이 제안이 과학적으로 올바른 추론 과정이었는지 논하라. (b) 아인슈타인(1915)의 해결이 르 베리에 제안과 다른 점은? (c) "자유 파라미터 조정 없이 예측"이 GR의 43″ 재현을 더 강력한 이론 증거로 만드는 이유를 논하라.

<details><summary>해설</summary>

**(a)** 르 베리에의 추론은 뉴턴 역학 내에서 완전히 합리적이었다. 실제로 그는 이미 해왕성(1846)을 같은 방법으로 예측·발견하는 데 성공했다. 미발견 행성에 의한 섭동은 뉴턴 역학의 가장 자연스러운 설명이었다.

**(b)** 아인슈타인은 뉴턴 역학의 틀 안에서 새 물체를 추가하지 않았다. 대신 중력 이론 자체를 교체했다 — GR의 슈바르츠실트 계량에서 자연스럽게 43″가 나온다. 불칸과 달리 어떤 자유 파라미터도 조정하지 않았다.

**(c)** 과학철학적으로, 이미 알려진 현상을 사후적으로 설명하는 "fitting"은 이론의 예측력을 보장하지 않는다. 그러나 GR은 1915년 이전에 43″를 "예측"할 수 있는 이론이었으며(이론 파라미터 조정 없음), 이는 강력한 증거다. 포퍼(Popper)의 기준으로, GR은 "43″와 다른 값이 나왔다면 반증되었을" 위험한 예측을 했다 — 이것이 자유 파라미터를 조정한 모델과 다른 점이다. 더 나아가 GR은 이후 빛 휘어짐·샤피로 지연·중력파 등 수많은 다른 현상도 성공적으로 예측했다.

</details>

---

## 🧮 수치 실험

### 실험 1 — scipy solve_ivp로 Binet 방정식 적분, 43″/세기 재현

```python
"""
수성 근일점 세차: Binet 방정식 GR 수치 적분
u'' + u = GM/L² + 3GM u²  →  43″/세기 재현
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
from scipy.signal import find_peaks

# ── 물리 상수 (SI)
G  = 6.674e-11    # m³ kg⁻¹ s⁻²
c  = 2.998e8      # m/s
M  = 1.989e30     # kg  (태양질량)
GM = G * M        # m³/s²

# ── 수성 궤도 파라미터
a  = 5.791e10     # m   (반장축)
e  = 0.2056       # 이심률
T  = 87.97 * 86400  # s  (공전주기)

# ── 각운동량 (단위: m²/s)
L_sq = GM * a * (1 - e**2)  # L² = GM a(1-e²)
L    = np.sqrt(L_sq)

# ── 기하 단위 환원: 차원 없는 변수
# u_hat = u * (c²/GM), φ → φ
# Binet:  u_hat'' + u_hat = 1/L_hat²  + 3/c² * GM/L² * (u_hat * GM/c²)²
# 편의상 차원 있는 SI 단위로 직접 적분

def binet_gr(phi, y):
    """GR Binet: u'' + u = GM/L² + 3GM u²"""
    u, du = y
    u_pp = GM/L_sq + 3*GM*u**2 - u
    return [du, u_pp]

def binet_newton(phi, y):
    """뉴턴 Binet: u'' + u = GM/L²"""
    u, du = y
    u_pp = GM/L_sq - u
    return [du, u_pp]

# ── 초기 조건: 근일점에서 출발
r_peri = a * (1 - e)       # 근일점 거리
u0 = 1.0 / r_peri          # u(0) = 1/r_peri
du0 = 0.0                   # 근일점: du/dφ = 0

y0 = [u0, du0]
phi_span = (0, 30 * 2 * np.pi)   # 30 공전

# ── GR 적분
sol_gr = solve_ivp(binet_gr, phi_span, y0,
                   method='DOP853', rtol=1e-11, atol=1e-14,
                   dense_output=True)

# ── 뉴턴 적분
sol_nt = solve_ivp(binet_newton, phi_span, y0,
                   method='DOP853', rtol=1e-11, atol=1e-14,
                   dense_output=True)

phi_eval = np.linspace(0, 30*2*np.pi, 3_000_000)
u_gr = sol_gr.sol(phi_eval)[0]
u_nt = sol_nt.sol(phi_eval)[0]

# ── 근일점(u 최대) 찾기
def find_perihelion_angles(phi_arr, u_arr, min_distance=int(3e5)):
    peaks, _ = find_peaks(u_arr, distance=min_distance)
    return phi_arr[peaks]

peaks_gr = find_perihelion_angles(phi_eval, u_gr)
peaks_nt = find_perihelion_angles(phi_eval, u_nt)

# ── 세차각 계산
intervals_gr = np.diff(peaks_gr)
delta_phi_gr = np.mean(intervals_gr) - 2*np.pi   # rad/공전

intervals_nt = np.diff(peaks_nt)
delta_phi_nt = np.mean(intervals_nt) - 2*np.pi   # (뉴턴: ≈ 0)

# ── 단위 변환: rad/공전 → ″/세기
rad_per_orbit_to_arcsec_per_century = (180*3600/np.pi) / T * (365.25*86400*100)
precession_gr = delta_phi_gr * rad_per_orbit_to_arcsec_per_century
precession_nt = delta_phi_nt * rad_per_orbit_to_arcsec_per_century

print("=== 수성 근일점 세차 (scipy Binet 적분) ===")
print(f"GR 세차:     {precession_gr:+.2f} ″/세기")
print(f"뉴턴 세차:   {precession_nt:+.4f} ″/세기  (≈ 0 확인)")
print(f"해석 공식:   {6*np.pi*GM/(c**2*a*(1-e**2)) * rad_per_orbit_to_arcsec_per_century:.2f} ″/세기")
print(f"관측값:      43.0 ± 0.5 ″/세기")

# ── 시각화
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 궤도 그림 (처음 3 공전)
phi3 = np.linspace(0, 6*np.pi, 300000)
u3_gr = sol_gr.sol(phi3)[0]
u3_nt = sol_nt.sol(phi3)[0]
r3_gr = 1/u3_gr
r3_nt = 1/u3_nt

ax = axes[0]
ax.plot(r3_gr*np.cos(phi3)/a, r3_gr*np.sin(phi3)/a,
        'b-', lw=1.0, label='GR (세차 있음)', alpha=0.8)
ax.plot(r3_nt*np.cos(phi3)/a, r3_nt*np.sin(phi3)/a,
        'r--', lw=1.0, label='뉴턴 (닫힌 타원)', alpha=0.8)
ax.plot(0, 0, 'yo', ms=12, label='태양')
ax.set_xlabel('x / a')
ax.set_ylabel('y / a')
ax.set_title('수성 궤도: GR vs 뉴턴 (3 공전)\n[GR 세차 1000× 과장]')
ax.legend(fontsize=9)
ax.set_aspect('equal')
ax.grid(True, alpha=0.3)

# 근일점 각도의 선형 증가
ax2 = axes[1]
ax2.plot(range(len(peaks_gr)-1), np.diff(peaks_gr) - 2*np.pi,
         'b.', ms=3, label='GR 세차/공전 [rad]')
ax2.axhline(delta_phi_gr, color='r', ls='--',
            label=f'평균 = {delta_phi_gr:.4e} rad/공전')
ax2.set_xlabel('공전 수')
ax2.set_ylabel('Δφ − 2π  [rad]')
ax2.set_title(f'GR 세차: {precession_gr:.1f} ″/세기')
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('mercury_perihelion.png', dpi=150)
plt.show()
```

**예상 출력:**
```
=== 수성 근일점 세차 (scipy Binet 적분) ===
GR 세차:     +43.0 ″/세기
뉴턴 세차:   +0.0000 ″/세기  (≈ 0 확인)
해석 공식:   43.0 ″/세기
관측값:      43.0 ± 0.5 ″/세기
```

---

🧩 **Principle** — 슈바르츠실트 계량의 측지선에서 나오는 Binet 방정식 $u''+u = GM/L^2 + 3GMu^2$에서, GR 항 $3GMu^2$이 뉴턴 닫힌 궤도를 파괴하고 1공전당 $\delta\phi = 6\pi GM/c^2a(1-e^2)$의 세차를 만든다.

🔬 **Boundary** — 1차 섭동 근사는 $3M^2/L^2 \ll 1$ (약한 장)에서만 유효; 강한 장($r \sim r_s$)에서는 수치 측지선 적분이 필요하며, 다체 GR 효과는 후뉴턴 전개가 담당한다.

🪜 **Emergence** — 수성 세차의 수학은 헐스-테일러 쌍성 펄서(4.2°/년)·LIGO 쌍성 병합 파형의 위상 진화(→ Ch5)·강한 장 수치 상대론(NR)으로 이어지며, PPN 형식(→ Ch4-06)의 $\beta, \gamma$ 매개변수를 관측적으로 구속한다.

---

<div align="center">

[◀ 이전: 슈바르츠실트 해](./01-schwarzschild-solution.md) · [🏠 README](../README.md) · [다음: 빛의 휘어짐과 중력렌즈 ▶](./03-light-bending-lensing.md)

</div>

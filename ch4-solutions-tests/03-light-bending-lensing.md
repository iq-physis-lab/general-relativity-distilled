# ⚛️ 빛의 휘어짐과 중력렌즈

*뉴턴 예측의 정확히 두 배 — 1919년 일식이 아인슈타인을 세계적 스타로 만든 이유, 그리고 중력렌즈가 우주의 질량지도가 되기까지.*

---

## 🎯 핵심 질문

**빛은 질량이 없는데 왜 중력에 휘는가? 그리고 왜 GR 예측(1.75″)은 뉴턴 예측(0.875″)의 정확히 두 배인가?**

등가원리만으로도 빛이 중력장에서 휜다는 것은 1907년 아인슈타인이 이미 예측했다. 그러나 등가원리의 국소 프레임 논증이 주는 편향각은 뉴턴 계산과 같은 0.875″ 였다. 완성된 GR(1915)로 계산하면 1.750″ — 정확히 두 배. 그 차이는 공간의 곡률에서 온다. 시간 곡률이 절반, 공간 곡률이 나머지 절반을 기여한다.

편향각:

$$\alpha = \frac{4GM}{c^2 b}$$

여기서 $b$는 빛이 질량 $M$ 에 가장 가까이 접근하는 거리(충격 파라미터).

---

## 🌍 어디서 나타나나

| 장면 | 효과 | 규모 |
|------|------|------|
| **태양 가장자리 (1919 일식)** | 별빛 편향 | 1.75″ |
| **VLBI 전파 간섭계** | 준성(quasar) 위치 편이 | 수 mas, 정밀도 $10^{-4}$ |
| **은하단 렌즈** | 배경 은하 호 모양 왜곡 | 수십 arcsec |
| **아인슈타인 고리** | 완벽한 정렬 시 원형 상 | Hubble/JWST 관측 |
| **마이크로렌즈** | 별 밝기 일시 증가 | 수 일~월 |
| **암흑물질 지도** | 약한 렌즈로 분포 추정 | 수십 Mpc 스케일 |

---

## 🔍 직관의 함정

**함정 1: "등가원리로 1.75″를 설명할 수 있다"**
등가원리의 국소 가속 프레임 논증은 0.875″만 준다. 나머지 0.875″는 공간 곡률 — 즉 $g_{rr} \neq 1$의 효과다. 등가원리는 시간 성분($g_{tt}$)의 변화만 포착한다. GR 전체 계량이 필요하다.

**함정 2: "뉴턴은 빛의 질량을 가정해 비슷한 계산을 했다"**
뉴턴 역학에서도 질량 $m$ 의 입자가 $v = c$ 로 지나가면 0.875″의 편향을 계산할 수 있다(미첼 1784, 졸트너 1801). 그러나 이것은 빛이 입자처럼 행동한다는 가정을 필요로 한다. GR에서 빛은 영질량 측지선을 따르며, 어떤 질량 가정도 없다.

**함정 3: "아인슈타인 고리는 물리적 원형 구조다"**
아인슈타인 고리는 광원-렌즈-관측자가 완벽히 정렬될 때 나타나는 광학적 상이다. 광원이 원형이거나 특별한 구조를 가진 것이 아니라, 점 광원의 빛이 중력렌즈에 의해 모든 방향에서 고르게 휘어 원형으로 보이는 것이다.

**함정 4: "약한 렌즈 효과는 관측하기 쉽다"**
개별 은하의 형태는 본래부터 타원형이므로, 중력렌즈에 의한 타원화와 구별하기 어렵다. 약한 렌즈 신호는 수천~수만 개 은하의 통계적 상관으로 추출한다.

---

## ⚙️ 제1원리 유도

### 1. 빛의 측지선 방정식 설정

빛(광자)은 영질량이므로 null 측지선:

$$ds^2 = 0, \qquad g_{\mu\nu}\frac{dx^\mu}{d\lambda}\frac{dx^\nu}{d\lambda} = 0 \tag{1}$$

여기서 $\lambda$는 어파인 파라미터. 슈바르츠실트 계량(c = G = 1), 적도면($\theta = \pi/2$):

$$-f\dot{t}^2 + f^{-1}\dot{r}^2 + r^2\dot{\phi}^2 = 0, \qquad f = 1 - \frac{2M}{r} \tag{2}$$

보존량 (Killing 벡터):

$$E = f\dot{t}, \qquad L = r^2\dot{\phi} \tag{3}$$

충격 파라미터 $b \equiv L/E$ (입자 질량 $m \to 0$ 극한에서 유효).

### 2. 궤도 방정식

(2)에 (3)을 대입:

$$\left(\frac{dr}{d\lambda}\right)^2 = E^2 - f\frac{L^2}{r^2} = E^2\left(1 - \frac{b^2}{r^2}f\right) \tag{4}$$

$u = 1/r$, $\phi$를 독립변수로 Binet 변환:

$$\left(\frac{du}{d\phi}\right)^2 = \frac{1}{b^2} - u^2(1-2Mu) = \frac{1}{b^2} - u^2 + 2Mu^3 \tag{5}$$

$\phi$로 미분:

$$u'' + u = 3Mu^2 \tag{6}$$

(수성과 다른 점: 우변에 $M/L^2$ 항이 없다 — 광자는 유효 퍼텐셜에 상수항이 없음.)

### 3. 0차 해 (직선 전파)

$M = 0$ (평탄 시공간):

$$u_0'' + u_0 = 0 \implies u_0(\phi) = \frac{\sin\phi}{b} \implies r\sin\phi = b$$

즉 $x = b$인 직선. 빛이 $y = +\infty$에서 $y = -\infty$로 $x = b$를 따라 직선 전파.

### 4. 1차 섭동 (GR 편향)

$u = u_0 + u_1$, $u_1 \ll u_0$:

$$u_1'' + u_1 = 3Mu_0^2 = \frac{3M\sin^2\phi}{b^2} = \frac{3M}{b^2}\cdot\frac{1-\cos 2\phi}{2}$$

특수 해 ($\cos 2\phi$ 항의 특수해 + 상수항 특수해):

$$u_1 = \frac{M}{b^2}(1 + \cos^2\phi) \tag{7}$$

검증: $u_1'' + u_1 = \frac{M}{b^2}(-2\cos^2\phi + 2\sin^2\phi + 1 + \cos^2\phi) = \frac{3M\sin^2\phi}{b^2}$ ✓

### 5. 전체 1차 해에서 편향각

$$u = u_0 + u_1 = \frac{\sin\phi}{b} + \frac{M}{b^2}(1 + \cos^2\phi) \tag{8}$$

$r \to \infty$ (빛이 멀리 나간다)는 $u \to 0$을 의미:

$$0 = \frac{\sin\phi_\infty}{b} + \frac{M}{b^2}(1 + \cos^2\phi_\infty)$$

$\phi = \pi + \epsilon$ (통과 후 거의 반대 방향):

$$0 \approx \frac{-\epsilon}{b} + \frac{M}{b^2}(1 + 1) = \frac{-\epsilon}{b} + \frac{2M}{b^2}$$

$$\epsilon = \frac{2M}{b}$$

빛이 오는 방향($\phi = -\epsilon'$, $u \to 0$)에서도 마찬가지로 $\epsilon' = 2M/b$. 

총 편향각:

$$\boxed{\alpha = \epsilon + \epsilon' = \frac{4GM}{c^2 b}} \tag{9}$$

### 6. 왜 뉴턴의 두 배인가

뉴턴 입자(질량 0 극한, $v = c$) 계산: 유효 포텐셜에서 시간 성분($g_{tt} = -(1-2M/r)$)만 작용 → 편향 $2M/b$.

GR: $g_{tt}$의 기여 $2M/b$ + $g_{rr}$의 기여(공간 곡률) $2M/b$ = $4M/b$.

공간 곡률($g_{rr} \neq 1$의 효과)이 동등하게 기여한다. 등가원리의 국소 프레임 논증은 오직 $g_{tt}$만 포착하므로 절반만 준다. $\square$

### 7. 태양 가장자리에서의 수치

$M = M_\odot = 1.476 \,\text{km}$ (기하 단위), $b = R_\odot = 6.957\times10^5\,\text{km}$:

$$\alpha = \frac{4GM_\odot}{c^2 R_\odot} = \frac{4 \times 1.476}{6.957\times10^5}\,\text{rad} = 8.484\times10^{-6}\,\text{rad} = 1.751'' \tag{10}$$

---

## 🧪 실험·관측 증거

| 관측 | 결과 | GR 예측 | 정밀도 |
|------|------|---------|--------|
| 에딩턴 (1919, 프린시페 일식) | 1.61 ± 0.30″ | 1.751″ | ~20% (역사적) |
| 1922 호주 일식 | 1.72 ± 0.11″ | 1.751″ | ~6% |
| 1973 모리타니 일식 | 1.66 ± 0.18″ | 1.751″ | ~10% |
| VLBI (전파 간섭계, 1969–) | $\gamma = 0.9998 \pm 0.0003$ | $\gamma = 1$ | $3\times10^{-4}$ |
| Hipparcos 위성 (1997) | $\gamma = 0.997 \pm 0.003$ | $\gamma = 1$ | 0.3% |
| Cassini 전파 추적 (2003) | $\gamma = 1 + (2.1\pm2.3)\times10^{-5}$ | $\gamma = 1$ | $2\times10^{-5}$ |

**은하단 렌즈:**

| 관측 | 발견 |
|------|------|
| 아벨 2218 (Hubble, 1994) | 배경 은하 호(arc) 수십 개 |
| 총알 성단 (Chandra + HST, 2006) | X선 가스(가시물질) ≠ 렌즈 중심 → 암흑물질 직접 증거 |
| JWST Abell 2744 | 수천 개 렌즈 호, 고적색편이 은하 검출 |

---

## 🔬 경계

- **강한 렌즈 한계:** 선형 섭동 $M/b \ll 1$ 조건. $b \sim r_s$이면 고차 항과 수치 측지선이 필요. 광자 구($r = 3M$)에서는 빛이 원형 궤도를 돈다.
- **광원 크기 효과:** 광원이 점이 아니면 아인슈타인 고리 대신 호나 다중상이 나타난다.
- **물질 산란:** 전파는 태양풍·성간 플라즈마에 의한 굴절과 구별해야 한다. VLBI에서는 다중 주파수로 플라즈마 기여를 분리한다.
- **약한 렌즈 통계:** 은하 내재 타원율 분산 $\sigma_e \sim 0.3$ 이 신호(~1%) 보다 크므로 대규모 통계가 필수.
- **우주론적 렌즈:** 광자가 휘어진 공간(FLRW 배경) + 질량 섭동을 지날 때, 순수 슈바르츠실트 결과보다 복잡한 렌즈 방정식이 필요하다.

---

## 🧬 횡단 원리

**최소작용:** 광자는 null 측지선 $\delta\!\int 0\,d\lambda = 0$ 대신, 어파인 파라미터화된 측지선 방정식을 따른다. 이것은 더 일반적으로 $\delta\!\int g_{\mu\nu}\dot x^\mu \dot x^\nu d\lambda = 0$의 임계점이다 (→ variational-principles).

**PPN 형식:** 빛 편향에서 등장하는 매개변수 $\gamma$ (PPN: 공간 곡률 계수). GR은 $\gamma = 1$; 스칼라-텐서 중력(Brans-Dicke)에서 $\gamma = (1+\omega)/(2+\omega) < 1$. 광 편향 측정이 $\gamma$를 직접 구속한다.

**Fermat 원리와 굴절률:** 슈바르츠실트 공간에서의 빛 경로는 유효 굴절률 $n(r) = (1+2GM/c^2r)$의 매질에서의 Fermat 원리와 동등하다 — 이 아날로지는 "광학 중력 아날로그" 연구의 출발점이다.

---

## 🪜 창발

- **아인슈타인 고리 → 허블·JWST:** 고적색편이 은하를 보는 "우주 망원경" — 렌즈가 없으면 볼 수 없는 초기 우주의 빛을 증폭한다.
- **암흑물질 지도:** 약한 렌즈 통계(shear correlation)로 대규모 구조의 질량 분포를 독립적으로 측정 → 암흑물질의 직접 증거 (→ cosmology-distilled, astrophysics-distilled).
- **중력파 렌즈:** 중력파 신호도 중력렌즈를 받을 수 있다 — LIGO/Virgo 이벤트에서 렌즈 탐색이 진행 중 (→ Ch5).
- **이벤트 호라이즌 망원경:** M87* 블랙홀 그림자는 광자 구의 GR 예측과 일치 — 빛 편향의 극단 버전 (→ Ch4-06, black-holes).

---

## 📐 예측·반증

1. **편향각의 $1/b$ 의존성:** $\alpha \propto 1/b$ — 태양 가장자리($b = R_\odot$)가 아닌 다른 거리를 지나는 전파원의 편향각이 이 관계를 따르는지 VLBI로 확인 가능.

2. **파장 무관성:** 중력은 광자의 에너지(파장)에 무관 → 전파·X선·가시광이 같은 각도로 휜다. (플라즈마 굴절은 파장 의존; 이로 구별.)

3. **아인슈타인 고리 반지름:** $\theta_E = \sqrt{4GM D_{LS}/(c^2 D_L D_S)}$ ($D$: 거리). 렌즈 질량과 거리를 독립적으로 알면 $\theta_E$ 예측 → 검증 가능.

4. **반증 가능성:** PPN $\gamma \neq 1$ 이면 빛 편향이 $\frac{1+\gamma}{2}\frac{4GM}{c^2 b}$ → 현재 Cassini 한계 $|\gamma - 1| < 2.3\times10^{-5}$. 이를 벗어나면 GR 기각.

---

## 🤔 다음 질문

빛이 공간에서 휘는 것을 확인했다. 다음 질문은: 시간 방향의 곡률도 측정할 수 있는가? 파운드와 레브카는 1959년 22.5m 높이 차이에서 중력 적색편이를 측정했고, GPS 위성 시계가 매일 38 μs 씩 달라지는 것은 이 효과의 직접적 결과다. 다음 문서에서 중력 적색편이의 정밀 측정을 다룬다.

---

## 📚 연습문제

**[기초]** 편향각 공식 $\alpha = 4GM/c^2 b$ 에서, 태양 질량과 반지름을 대입해 1.751″을 수치로 확인하라. 또한 지구 질량과 반지름을 대입한 편향각은 얼마인가?

<details><summary>해설</summary>

**태양:**
$$\alpha_\odot = \frac{4 \times 6.674\times10^{-11} \times 1.989\times10^{30}}{(3\times10^8)^2 \times 6.957\times10^8}$$
$$= \frac{4 \times 1.327\times10^{20}}{9\times10^{16} \times 6.957\times10^8} = \frac{5.308\times10^{20}}{6.261\times10^{25}} = 8.48\times10^{-6}\,\text{rad}$$
$$= 8.48\times10^{-6} \times \frac{180 \times 3600}{\pi}\,'' = 1.750\,'' \approx 1.751\,'' \checkmark$$

**지구** (가상: 빛이 지구 표면 스치면):
$$\alpha_\oplus = \frac{4 \times 6.674\times10^{-11} \times 5.972\times10^{24}}{(3\times10^8)^2 \times 6.371\times10^6}$$
$$= \frac{1.594\times10^{15}}{5.734\times10^{23}} = 2.78\times10^{-9}\,\text{rad} = 5.74\times10^{-4}\,'' \approx 0.574\,\text{mas}$$

지구의 경우 관측 가능하나, 지구 표면에서는 대기 굴절이 훨씬 크기 때문에 직접 검증이 어렵다. 우주 VLBI로는 지구 가까이 지나는 전파원에서 원칙적으로 측정 가능하다.

</details>

---

**[심화]** 아인슈타인 고리의 각반지름 공식

$$\theta_E = \sqrt{\frac{4GM}{c^2}\cdot\frac{D_{LS}}{D_L D_S}}$$

을 얇은 렌즈 근사(thin lens approximation)와 편향각 $\alpha = 4GM/c^2 b$로부터 유도하라.

<details><summary>해설</summary>

**얇은 렌즈 기하 설정:**
- 광원(S): 렌즈로부터 거리 $D_S$ (관측자 기준)
- 렌즈(L): 관측자로부터 거리 $D_L$
- 렌즈-광원 거리 $D_{LS} = D_S - D_L$

광원의 참 위치를 광축에서 각도 $\beta$, 상의 위치를 $\theta$라 하면 렌즈 방정식:

$$\beta = \theta - \frac{D_{LS}}{D_S}\alpha(\theta)$$

편향각 $\alpha = 4GM/(c^2 b)$, $b = D_L \theta$ (소각 근사):

$$\beta = \theta - \frac{D_{LS}}{D_S}\cdot\frac{4GM}{c^2 D_L \theta}$$

아인슈타인 고리 조건 $\beta = 0$:

$$0 = \theta_E - \frac{4GM D_{LS}}{c^2 D_L D_S \theta_E}$$

$$\theta_E^2 = \frac{4GM}{c^2}\cdot\frac{D_{LS}}{D_L D_S}$$

$$\boxed{\theta_E = \sqrt{\frac{4GM}{c^2}\cdot\frac{D_{LS}}{D_L D_S}}} \quad \square$$

전형적 은하 렌즈: $M \sim 10^{11} M_\odot$, $D_L \sim D_{LS} \sim 1\,\text{Gpc}$ → $\theta_E \sim 1''$.

</details>

---

**[논문 비평]** 에딩턴(1919) 일식 원정의 결과는 당시 상당한 측정 오차를 포함하고 있었다. 일부 과학사가는 에딩턴이 GR을 지지하는 결과를 선택적으로 사용했다고 비판한다. (a) 에딩턴 측정의 오차 원인을 서술하라. (b) 이후 VLBI 측정이 에딩턴 결과를 어떻게 검증·보완했는가? (c) 과학에서 "정확성이 낮은 최초 측정"이 이론 수용에서 갖는 역할을 논하라.

<details><summary>해설</summary>

**(a) 오차 원인:**
- 일식 지속시간: 수분에 불과, 사진 노출 시간 제한
- 대기 굴절 보정의 불확실성
- 사진판 변형 (온도·습도에 의한 에멀전 수축)
- 프린시페 섬의 흐린 날씨 (일부 사진판 불량)
- 비교용 별 사진(야간)과 일식 당일 사진의 기준틀 맞추기의 어려움
에딩턴이 소브랄과 프린시페에서 얻은 두 세트의 결과는 $1.61 \pm 0.30''$와 $1.98 \pm 0.12''$로 서로 차이가 있었으며, 결론적으로 GR에 유리한 값이 강조되었다.

**(b) VLBI 검증:**
1969년 이후 매우 장기 기선 전파 간섭계(VLBI)로 태양 근처를 지나는 준성(quasar)의 각위치를 μas 정밀도로 추적. 전파는 일식 없이도 측정 가능(태양 전파 방출과 주파수가 달라 구별). 2004년 VLBI 결과: $\gamma = 0.9998 \pm 0.0003$ — GR 예측 $\gamma = 1$과 $3\times10^{-4}$ 수준에서 일치.

**(c) 역할:**
에딩턴의 측정은 정확성보다 "방향"이 옳았다 — 뉴턴(0.87″)과 GR(1.75″)은 충분히 달라서, 오차가 크더라도 어느 쪽이 맞는지 구별할 수 있었다. 과학에서 초기 실험은 "이론이 완전히 틀렸는지"를 배제하는 역할을 한다. 이후 정밀 측정이 이론의 정확한 계수를 검증한다. 에딩턴 논란은 오히려 측정의 독립적 반복과 다양한 방법론의 중요성을 강조한다 (→ measurement-uncertainty-distilled).

</details>

---

## 🧮 수치 실험

### 실험 1 — 광자 측지선 수치 적분과 편향각 계산

```python
"""
슈바르츠실트 시공간에서 광자 측지선 수치 적분
편향각 α = 4GM/c²b 재현
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# ── 기하 단위 (G = c = 1), M = 1
M = 1.0

# ── 빛의 Binet 방정식: u'' + u = 3M u²
def binet_light(phi, y):
    u, du = y
    return [du, -u + 3*M*u**2]

def binet_light_newton(phi, y):
    """뉴턴 광자: u'' + u = 0  → 직선"""
    u, du = y
    return [du, -u]

# ── 충격 파라미터별 편향각 계산
b_values = np.array([5, 10, 20, 50, 100]) * M  # 충격 파라미터

analytic_alpha = 4*M / b_values  # 해석 공식

numerical_alpha = []
for b in b_values:
    # 초기 조건: φ=π/2에서 u = 1/b (근접 통과점), du/dφ = -1/b² * dr/dφ
    # 더 정밀하게: r_min에서 초기조건 (dr/dφ = 0, u=1/r_min)
    # 근사적으로 r_min ≈ b (약한 장)
    u0 = 1.0 / b
    du0 = 0.0  # 최근접 접근점

    # φ: π/2 → π (빛이 질량 지나는 영역)
    phi_span = (np.pi/2, np.pi - 0.01)

    try:
        sol = solve_ivp(binet_light, phi_span, [u0, du0],
                        method='DOP853', rtol=1e-11, atol=1e-14,
                        dense_output=True)

        # u → 0 (r → ∞)이 되는 φ를 bisection으로 찾기
        from scipy.optimize import brentq

        phi_fine = np.linspace(np.pi/2, np.pi - 0.001, 100000)
        u_fine = sol.sol(phi_fine)[0]

        # u가 0을 지나는 점 찾기 (빛이 다시 무한대로 나가는 점)
        if np.any(u_fine < 0):
            idx = np.where(u_fine < 0)[0][0]
            phi_exit = brentq(lambda p: sol.sol(p)[0], phi_fine[idx-1], phi_fine[idx])
            # 편향각: 직선이면 φ_exit = π, 휘면 π + α/2
            alpha_half = phi_exit - np.pi
            numerical_alpha.append(2 * abs(alpha_half))
        else:
            numerical_alpha.append(np.nan)
    except Exception:
        numerical_alpha.append(np.nan)

numerical_alpha = np.array(numerical_alpha)

print("=== 편향각 비교 (α = 4GM/c²b) ===")
print(f"{'b/M':>8} {'해석값 [μrad]':>15} {'수치값 [μrad]':>15} {'상대 오차':>12}")
for i, b in enumerate(b_values):
    a_an = analytic_alpha[i] * 1e6
    a_nu = numerical_alpha[i] * 1e6 if not np.isnan(numerical_alpha[i]) else np.nan
    err = abs(a_nu - a_an)/a_an*100 if not np.isnan(a_nu) else np.nan
    print(f"{b/M:>8.0f} {a_an:>15.3f} {a_nu:>15.3f} {err:>11.3f}%")

# ── 태양 가장자리 계산
G  = 6.674e-11
c  = 2.998e8
M_sun = 1.989e30
R_sun = 6.957e8

alpha_sun_rad = 4*G*M_sun/(c**2 * R_sun)
alpha_sun_arcsec = alpha_sun_rad * 180 * 3600 / np.pi
print(f"\n태양 가장자리 편향각: {alpha_sun_arcsec:.4f}''")
print(f"뉴턴 예측:           {alpha_sun_arcsec/2:.4f}''")

# ── 빛 경로 시각화
fig, ax = plt.subplots(1, 1, figsize=(10, 6))

phi_range = np.linspace(0.05, np.pi - 0.02, 5000)

for b_mult in [5, 10, 20]:
    b = b_mult * M
    u0 = 1.0 / b
    sol = solve_ivp(binet_light, (np.pi/2, np.pi-0.01), [u0, 0.0],
                    method='DOP853', rtol=1e-11, atol=1e-14, dense_output=True)
    sol_n = solve_ivp(binet_light_newton, (np.pi/2, np.pi-0.01), [u0, 0.0],
                      method='DOP853', rtol=1e-11, atol=1e-14, dense_output=True)

    phi_half = np.linspace(np.pi/2, np.pi-0.02, 2000)
    u_gr = np.maximum(sol.sol(phi_half)[0], 1e-6)
    u_nt = np.maximum(sol_n.sol(phi_half)[0], 1e-6)
    r_gr = 1/u_gr
    r_nt = 1/u_nt

    ax.plot(r_gr*np.cos(phi_half)/M, r_gr*np.sin(phi_half)/M,
            lw=1.5, label=f'GR b={b_mult}M')
    ax.plot(r_nt*np.cos(phi_half)/M, r_nt*np.sin(phi_half)/M,
            '--', lw=1.0, alpha=0.5)

circle = plt.Circle((0, 0), 3*M/M, color='orange', alpha=0.5, label=r'광자구 $r=3M$')
ax.add_patch(circle)
ax.plot(0, 0, 'ko', ms=10, label='M')
ax.set_xlim(-5, 100)
ax.set_ylim(-5, 100)
ax.set_aspect('equal')
ax.set_xlabel('x / M')
ax.set_ylabel('y / M')
ax.set_title('슈바르츠실트 시공간에서 광자 경로 (실선: GR, 점선: 직선)')
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('light_bending.png', dpi=150)
plt.show()
```

### 실험 2 — 아인슈타인 고리 반지름 계산

```python
"""
아인슈타인 고리: θ_E = sqrt(4GM/c² × D_LS/(D_L D_S))
다양한 렌즈 질량·거리 조합
"""
import numpy as np

G = 6.674e-11
c = 2.998e8
Mpc = 3.086e22  # m
M_sun = 1.989e30

scenarios = [
    ("별 마이크로렌즈",    1.0*M_sun,     2e3*3.086e16, 8e3*3.086e16),
    ("은하 렌즈",          1e11*M_sun,    500*Mpc,      1000*Mpc),
    ("은하단 렌즈",        1e14*M_sun,    1000*Mpc,     2000*Mpc),
]

print(f"{'시나리오':20} {'M':>12} {'D_L':>10} {'D_S':>10} {'θ_E':>12}")
print("-"*70)
for name, M_kg, D_L, D_S in scenarios:
    D_LS = D_S - D_L
    theta_E = np.sqrt(4*G*M_kg/(c**2) * D_LS/(D_L*D_S))
    theta_arcsec = theta_E * 180*3600/np.pi
    print(f"{name:20} {M_kg/M_sun:>10.1e}M☉ {D_L/Mpc:>8.0f}Mpc {D_S/Mpc:>8.0f}Mpc {theta_arcsec:>10.3f}''")
```

---

🧩 **Principle** — 슈바르츠실트 null 측지선에서 편향각 $\alpha = 4GM/c^2 b$가 나오며, 이는 시간 곡률(등가원리, $2GM/c^2 b$)과 공간 곡률($2GM/c^2 b$)의 동등한 합 — 뉴턴 예측의 두 배다.

🔬 **Boundary** — 섭동 공식은 $M/b \ll 1$ (약한 장)에서만 유효; 광자 구($b \sim 3M$)에서는 수치 측지선이 필요하고, 약한 렌즈 통계는 내재 은하 모양 분산($\sigma_e \sim 0.3$) 이상의 샘플이 필요하다.

🪜 **Emergence** — 빛 편향은 아인슈타인 고리·은하단 렌즈·암흑물질 질량지도(→ cosmology, astrophysics)로 이어지며, EHT 블랙홀 그림자(광자 구)는 빛 편향의 극단 적용이다(→ Ch4-06, black-holes).

---

<div align="center">

[◀ 이전: 수성 근일점](./02-mercury-perihelion.md) · [🏠 README](../README.md) · [다음: 중력 적색편이 측정 ▶](./04-redshift-measurement.md)

</div>

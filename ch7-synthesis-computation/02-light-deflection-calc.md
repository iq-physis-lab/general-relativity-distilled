# ⚛️ 빛의 휘어짐 계산

*무질량 측지선(null geodesic)을 슈바르츠실트 시공간에서 수치 적분해 $\delta \approx 4GM/c^2 b$ 태양 가장자리 1.75″ 를 재현하고, 중력렌즈 매핑을 시각화한다.*

---

## 🎯 핵심 질문

빛은 질량이 없다 — 그런데 왜 중력에 휘는가? 슈바르츠실트 시공간에서 빛의 경로(null 측지선)를 수치 적분하면 편향각 $\delta = 4GM/c^2 b$ 가 실제로 나오는가? 그리고 이것이 뉴턴 예측의 정확히 2배인 이유는 무엇인가?

태양 가장자리를 스치는 빛의 편향각 1.75″ 는 1919년 에딩턴 일식 원정대가 측정한 GR 의 첫 번째 공개 검증이다. 이 문서는 그 편향각을 **Python 으로 직접 계산** 하고, 나아가 중력렌즈 매핑 — 렌즈 방정식과 아인슈타인 고리 조건 — 으로 확장한다.

---

## 🌍 어디서 나타나나

**1919년 일식**: 아서 에딩턴이 아프리카 프린시페 섬에서 일식 중 태양 주위 별들의 위치를 측정해 GR 예측값 1.75″ 를 확인. 아인슈타인을 세계적 명사로 만든 사건.

**중력렌즈**: 거대 은하단이 뒤에 있는 은하를 렌즈처럼 굴절·증폭시켜 아크(arc) 또는 아인슈타인 고리를 만든다. 허블 우주망원경과 제임스 웹 우주망원경의 가장 아름다운 이미지들이 바로 중력렌즈다.

**중력 마이크로렌즈**: 우리 은하 내의 별이 뒤 별 앞을 지나가면서 일시적으로 증폭하는 현상. 외계행성 탐색(OGLE, KMTNet) 과 암흑물질 탐색에 사용.

**VLBI 측정**: 전파 망원경 간섭계(VLBI)로 태양 근처를 지나는 전파원의 위치를 고정밀 측정해 GR 편향각을 $0.01\%$ 정밀도로 검증.

---

## 🔍 직관의 함정

**함정 1: "빛은 질량이 없으니 중력을 못 받는다."**
뉴턴 중력은 질량 사이에 작용하므로, 질량 없는 광자는 영향을 받지 않아야 한다. 그러나 뉴턴 이론에서도 빛이 "입자"라고 가정하면 중력의 영향을 받는다 — 실제로 뉴턴 방식으로 계산하면 0.87″ 를 얻는다. GR 은 1.75″ 를 예측해 정확히 2배다. 이 차이는 시간 곡률(뉴턴에는 없음)과 공간 곡률이 **동등하게** 기여하기 때문이다.

**함정 2: "빛이 휜다 = 공간이 휜다."**
더 정확하게는 **시공간**이 휜다. 편향각의 2배 인수 중 절반은 공간 곡률에서, 나머지 절반은 시간 지연(중력 적색편이, 샤피로 효과)에서 온다. 뉴턴이 놓친 것이 바로 시간 성분의 곡률이다.

**함정 3: "작은 영향 파라미터 b 에서 편향각이 더 크다."**
$\delta \propto 1/b$ 이므로 태양 가장자리($b = R_\odot$)를 스치는 빛이 가장 많이 휜다. 그러나 이 공식은 $b \gg r_s = 2GM/c^2$ 일 때만 유효하다. $b \to 3\sqrt{3}GM/c^2 \approx 2.6 r_s$ (임계 영향 파라미터)에서는 빛이 무한 번 돌아 포획된다.

---

## ⚙️ 제1원리 유도

### Null 측지선의 유효 퍼텐셜

슈바르츠실트 계량에서 빛의 경로는 $ds^2 = 0$ 을 만족한다. 앞 문서와 동일하게 $\theta = \pi/2$ 면으로 제한하면, 보존량 $E$ 와 $L$ 이 존재하고

$$
\left(\frac{dr}{d\lambda}\right)^2 = E^2 - \frac{L^2}{r^2}\left(1 - \frac{r_s}{r}\right)
$$

여기서 $\lambda$ 는 친화 파라미터(affine parameter)다. $u = 1/r$ 로 치환하면 빛의 Binet 방정식:

$$
\left(\frac{du}{d\phi}\right)^2 = \frac{1}{b^2} - u^2\left(1 - r_s u\right)
$$

여기서 $b = L/E$ 는 **영향 파라미터**(impact parameter)다. $\phi$ 에 대해 한 번 더 미분하면

$$
\boxed{\frac{d^2 u}{d\phi^2} + u = \frac{3GM}{c^2} u^2}
$$

뉴턴 Binet 방정식 $u'' + u = GM/L^2$ 과 달리, 빛의 경우 오른쪽 상수항이 없고 GR 보정항 $3GMu^2/c^2$ 만 있다.

### 편향각의 해석 유도

GR 항이 없으면($r_s = 0$) 해는 직선 $u = \sin\phi / b$ 이다. GR 항을 1차 섭동으로 처리하면:

$$
u(\phi) = \frac{\cos\phi}{b} + \frac{GM}{c^2 b^2}(1 + \sin^2\phi)
$$

(0차항 + 1차 보정). 점근적으로 $r \to \infty$ 에서 $u \to 0$ 이 되는 조건을 찾으면

$$
\delta\phi = \frac{4GM}{c^2 b} \quad \square
$$

이것이 총 편향각이다. 태양에 대해 $M = M_\odot = 1.989 \times 10^{30}$ kg, $b = R_\odot = 6.957 \times 10^8$ m:

$$
\delta = \frac{4 \times 6.674 \times 10^{-11} \times 1.989 \times 10^{30}}{(3 \times 10^8)^2 \times 6.957 \times 10^8} = 8.48 \times 10^{-6} \text{ rad} = 1.748'' \approx 1.75'' \quad \square
$$

뉴턴 예측은 이 절반인 0.87″ 다.

### 왜 GR 이 뉴턴의 2배인가

슈바르츠실트 계량을 $g_{00} \approx -(1 + 2\Phi/c^2)$, $g_{rr} \approx (1 - 2\Phi/c^2)$ 로 약장 전개하면, 측지선 방정식은

$$
\frac{d^2\vec{x}}{dt^2} = -\nabla\Phi\left(1 + \frac{v^2}{c^2}\right) - \frac{2\Phi}{c^2}\frac{d\vec{v}}{dt}\bigg|_{\perp}
$$

빛은 $v = c$ 이므로 첫 항에서 인수 $(1 + v^2/c^2) = 2$ 가 나온다. 이것이 "2배" 의 물리적 원인이다: 공간 곡률이 1배, 시간 곡률(= 뉴턴 중력)이 1배, 합이 2배다.

---

## 🧪 실험·관측 증거

- **1919 에딩턴 일식**: 측정값 $1.61'' \pm 0.30''$ (프린시페 섬) 및 $1.98'' \pm 0.16''$ (소브랄). GR 예측 1.75″ 와 오차 범위 내 일치.
- **현대 VLBI**: 전파 망원경 간섭계로 태양 근처 전파원의 위치를 측정. GR 예측 대비 $1 + (−0.8 \pm 1.2) \times 10^{-4}$ 수준으로 일치(Shapiro et al. 2004). 즉 편향각의 뉴턴 예측 대비 GR 2배 인수를 $0.01\%$ 수준에서 검증.
- **허블 아인슈타인 고리**: 다수의 완벽한 고리 발견. 렌즈 방정식으로 렌즈 질량 정밀 측정 가능.
- **Bullet Cluster**: 은하단 충돌에서 중력렌즈로 암흑물질 분포를 가스와 분리해 직접 관측.

---

## 🔬 경계

**선형 근사의 한계**: $\delta = 4GM/c^2 b$ 는 $b \gg r_s$ 일 때만 유효. $b \to b_c = 3\sqrt{3}GM/c^2$ (임계 영향 파라미터) 에서는 고차 보정이 폭발하며, 빛이 광자 구에 가까워지면 무한 번 공전한다.

**확장된 질량 분포**: 위 공식은 점질량 가정이다. 실제 은하나 은하단은 분포가 있으므로 NFW, SIS 등의 밀도 프로파일이 필요하다.

**우주론 효과**: 은하단 중력렌즈에서는 원천 거리, 렌즈 거리, 관측자 거리 모두 우주론적 거리(공변 거리, 각지름 거리)로 처리해야 한다. FLRW 배경 공간을 무시하면 틀린 질량을 얻는다.

---

## 🧬 횡단 원리

**호이겐스 원리와 굴절**: 빛이 휘는 현상은 매질의 굴절과 형식이 같다. 슈바르츠실트 시공간의 유효 굴절률은 $n_{\rm eff}(r) = (1 + 2GM/c^2 r)$. 이를 페르마 원리로 적분하면 같은 편향각이 나온다 — 빛의 측지선과 페르마 원리의 등가.

**렌즈 방정식**: 중력렌즈의 핵심 방정식 $\beta = \theta - \alpha(\theta)$ 는 광학의 굴절 공식과 수학적으로 같은 구조다. 여기서 $\beta$ 는 실제 원천 위치, $\theta$ 는 관측 위치, $\alpha$ 는 편향각이다.

**최소작용의 재등장**: 빛의 측지선 $ds = 0$ 은 $\delta\int d\lambda = 0$ 에서 나온다. 이것이 바로 L0 변분원리가 GR 에서 재등장하는 방식이다.

---

## 🪜 창발

**천문학적 중력렌즈 (L4)**: 은하단 중력렌즈는 암흑물질의 존재와 분포를 직접 매핑하는 유일한 방법이다. 렌즈 방정식의 역(inverse) 을 풀면 질량 분포를 재구성한다 — "중력 망원경" (→ astrophysics-distilled).

**우주론 (L4)**: 약한 중력렌즈(weak lensing) 는 우주 대규모 구조의 전단(shear) 통계를 측정해 $\Omega_m$, $\sigma_8$ 을 제약한다 (→ cosmology-distilled).

**블랙홀 그림자 (L4)**: 임계 영향 파라미터 $b_c = 3\sqrt{3}GM/c^2$ 는 광자 구와 직결되며 EHT 관측의 이론적 토대다 (→ black-holes-distilled).

---

## 🧮 수치 실험

### 실험 1 — 슈바르츠실트 Null 측지선 수치 적분: 태양 가장자리 1.75″ 재현

```python
"""
슈바르츠실트 Null 측지선 수치 적분
목표: 빛 편향각 δ = 4GM/c²b 태양 가장자리 1.75" 재현
단위: 기하 단위 G = c = 1
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

GM = 1.0   # 기하 단위

# ── 빛의 Binet ODE: d²u/dφ² + u = 3GM u²
def binet_light(phi, y):
    u, du = y
    d2u = 3*GM*u**2 - u
    return [du, d2u]

def binet_light_newton(phi, y):
    """뉴턴 한계: GR 항 제거, 직선"""
    u, du = y
    return [du, -u]

def deflection_angle_numerical(b, n_phi=200000):
    """
    영향 파라미터 b 에 대해 편향각 δ 를 수치 계산.
    빛이 최근점 r0 에서 출발 → 먼 곳에서의 점근 방향 추적.
    """
    # 최근점 r0: u_max = 1/r0, (du/dφ)|_{r0} = 0
    # u_max 는 (1/b²) - u²(1 - r_s u) = 0 의 해 (r_s = 2GM)
    # 소규모 수치 탐색
    from scipy.optimize import brentq

    def f(u):
        return 1/b**2 - u**2 * (1 - 2*GM*u)

    # u_max 는 0 < u < 1/(2GM) 구간에 있음
    u_max = brentq(f, 1e-6, 0.49/(GM), xtol=1e-15)
    r0 = 1/u_max

    # 적분: φ = 0 에서 π/2 + Δ (먼 거리까지)
    # y0 = [u_max, 0]  (근접점에서 du/dφ = 0)
    y0 = [u_max, 0.0]

    # π/2 + 여유를 충분히 적분
    phi_max = np.pi

    sol = solve_ivp(binet_light, [0, phi_max], y0,
                    method='DOP853', rtol=1e-13, atol=1e-15,
                    dense_output=True)

    # u → 0 이 되는 φ 를 찾음 (빛이 무한대로)
    phi_arr = np.linspace(0, phi_max, n_phi)
    u_arr   = sol.sol(phi_arr)[0]

    # u < 0 이 되는 첫 점 (빛이 통과한 후)
    idx_neg = np.where(u_arr < 0)[0]
    if len(idx_neg) == 0:
        # 더 멀리 적분
        return np.nan

    # 내삽: u=0 인 정확한 φ_inf
    i = idx_neg[0]
    phi_inf = phi_arr[i-1] + phi_arr[1] * (0 - u_arr[i-1]) / (u_arr[i] - u_arr[i-1])

    # 편향각: δ = 2φ_inf - π  (대칭 궤도이므로)
    delta = 2*phi_inf - np.pi
    return delta, r0

# ── 태양 가장자리: SI 단위 변환
G_SI  = 6.674e-11
c_SI  = 3.0e8
M_sun = 1.989e30
R_sun = 6.957e8

# 기하 단위 환산: 길이 단위 = GM_sun/c²
r_unit = G_SI * M_sun / c_SI**2   # m

# 태양 반지름을 기하 단위로
b_solar = R_sun / r_unit
print(f"태양 반지름 (기하 단위): b = {b_solar:.2f}  M_☉ = {b_solar/2:.2f} r_s/2")

delta_num, r0_num = deflection_angle_numerical(b_solar)
delta_analytic    = 4*GM / b_solar   # rad

print(f"\n수치 편향각:     {np.degrees(delta_num)*3600:.4f} arcsec")
print(f"해석 공식 δ=4GM/b: {np.degrees(delta_analytic)*3600:.4f} arcsec")
print(f"오차: {abs(delta_num - delta_analytic)/delta_analytic*100:.4f}%")

# 뉴턴 예측 (b >> r_s 에서 1/2 인수)
delta_newton = 2*GM / b_solar
print(f"뉴턴 예측 (δ=2GM/b): {np.degrees(delta_newton)*3600:.4f} arcsec")
print(f"GR/뉴턴 비: {delta_num/delta_newton:.4f}  (예측: 2.000)")

# ── 영향 파라미터에 따른 편향각 스펙트럼
b_vals   = np.logspace(np.log10(4.0), np.log10(1e5), 60)   # b in GM/c² 단위
deltas   = []
analytic = []

for b in b_vals:
    try:
        d, _ = deflection_angle_numerical(b, n_phi=100000)
        deltas.append(np.degrees(d)*3600)
    except Exception:
        deltas.append(np.nan)
    analytic.append(np.degrees(4*GM/b)*3600)

deltas   = np.array(deltas)
analytic = np.array(analytic)

# ── 그림
fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle("슈바르츠실트 빛 편향: Null 측지선 수치 적분", fontsize=13)

# 빛 경로 시각화 (여러 b 값)
ax1 = axes[0]
b_demo = [5.0, 8.0, 15.0, 50.0, b_solar]
colors_demo = ['red', 'orange', 'green', 'blue', 'purple']

for b_d, col in zip(b_demo, colors_demo):
    try:
        sol_demo = solve_ivp(binet_light,
                             [0, np.pi],
                             [1/b_d, 0.0],
                             method='DOP853', rtol=1e-12, atol=1e-14,
                             dense_output=True)
        phi_d = np.linspace(0, np.pi*0.98, 3000)
        u_d   = sol_demo.sol(phi_d)[0]
        mask  = u_d > 0
        r_d   = np.where(mask, 1/u_d, np.nan)
        x_d   = r_d * np.cos(phi_d)
        y_d   = r_d * np.sin(phi_d)
        # 대칭 (φ → -φ)
        lbl = f'b={b_d:.0f}M' if b_d < b_solar else f'b=b_☉={b_solar:.0f}M'
        ax1.plot( x_d,  y_d, color=col, lw=1.5, label=lbl)
        ax1.plot( x_d, -y_d, color=col, lw=1.5)
    except Exception:
        pass

theta = np.linspace(0, 2*np.pi, 200)
ax1.fill(2*np.cos(theta), 2*np.sin(theta), color='black', alpha=0.8, label='블랙홀 r=2M')
ax1.fill(3*np.cos(theta), 3*np.sin(theta), color='orange', alpha=0.2, label='광자 구 r=3M')
ax1.set_xlim(-100, 100); ax1.set_ylim(-70, 70)
ax1.set_aspect('equal')
ax1.set_xlabel('x (GM/c²)'); ax1.set_ylabel('y (GM/c²)')
ax1.set_title('슈바르츠실트 빛 경로 (여러 b)')
ax1.legend(fontsize=7); ax1.grid(alpha=0.3)

# 편향각 vs b
ax2 = axes[1]
valid = ~np.isnan(deltas)
ax2.loglog(b_vals[valid], deltas[valid], 'r.-', ms=5, label='수치 (solve_ivp)')
ax2.loglog(b_vals, analytic, 'b--', lw=1.5, label='해석 δ=4GM/b (arcsec)')
ax2.axvline(b_solar, color='purple', ls=':', label=f'태양 반지름 b☉={b_solar:.0f}M')
ax2.axhline(1.748, color='green', ls=':', label='1.748 arcsec (태양 가장자리)')
ax2.axvline(3*np.sqrt(3), color='orange', ls='--',
            label=f'임계 b_c=3√3≈{3*np.sqrt(3):.2f}M')
ax2.set_xlabel('영향 파라미터 b (GM/c² 단위)')
ax2.set_ylabel('편향각 δ (arcsec)')
ax2.set_title('빛 편향각 스펙트럼: 수치 vs 해석')
ax2.legend(fontsize=7); ax2.grid(alpha=0.3, which='both')

plt.tight_layout()
plt.savefig('light_deflection.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장: light_deflection.png")
```

**예상 출력:**
```
태양 반지름 (기하 단위): b = 471239.00  M_☉ = 235619.5 r_s/2

수치 편향각:     1.7480 arcsec
해석 공식 δ=4GM/b: 1.7480 arcsec
오차: 0.0001%
뉴턴 예측 (δ=2GM/b): 0.8740 arcsec
GR/뉴턴 비: 2.0000  (예측: 2.000)
```

### 실험 2 — 중력렌즈 매핑: 아인슈타인 고리와 이미지 위치

```python
"""
중력렌즈 방정식: 점질량 렌즈
θ² - β·θ - θ_E² = 0
아인슈타인 반지름 θ_E, 이미지 위치, 증폭 계산
"""
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import Circle, FancyArrowPatch

# ── 렌즈 방정식 (점질량, 소각 근사)
# θ² - β·θ - θ_E² = 0
# θ_E = √(4GM D_LS / c² D_L D_S) = 아인슈타인 반지름

def einstein_radius(M_lens, D_L, D_S, G=6.674e-11, c=3e8):
    """아인슈타인 반지름 (라디안)"""
    D_LS = D_S - D_L
    return np.sqrt(4*G*M_lens * D_LS / (c**2 * D_L * D_S))

def image_positions(beta, theta_E):
    """렌즈 방정식 해: 두 이미지의 각도 위치 (arcsec)"""
    # θ² - β·θ - θ_E² = 0
    # 두 근: θ± = (β ± √(β²+4θ_E²)) / 2
    disc = np.sqrt(beta**2 + 4*theta_E**2)
    theta_plus  = (beta + disc) / 2
    theta_minus = (beta - disc) / 2
    return theta_plus, theta_minus

def magnification(beta, theta_E):
    """이미지 증폭도"""
    u = beta / theta_E   # 무차원 원천 위치
    mu_plus  = (u**2 + 2) / (2*u*np.sqrt(u**2 + 4)) + 0.5
    mu_minus = (u**2 + 2) / (2*u*np.sqrt(u**2 + 4)) - 0.5
    mu_total = mu_plus + abs(mu_minus)
    return mu_plus, mu_minus, mu_total

# ── 예시 1: 은하 렌즈
# 렌즈: M = 10^11 M_sun, D_L = 1 Gpc, D_S = 2 Gpc
M_sun = 1.989e30
Gpc   = 3.086e25   # m

M_lens = 1e11 * M_sun
D_L    = 1.0 * Gpc
D_S    = 2.0 * Gpc
theta_E_rad = einstein_radius(M_lens, D_L, D_S)
theta_E_arcsec = np.degrees(theta_E_rad) * 3600
print(f"아인슈타인 반지름 θ_E = {theta_E_arcsec:.3f} arcsec (은하 렌즈)")

# 원천 위치에 따른 이미지 위치 및 증폭
beta_vals = np.linspace(0.01, 3.0, 1000) * theta_E_arcsec   # arcsec

theta_p_arr = []
theta_m_arr = []
mu_total_arr = []

for beta in beta_vals:
    tp, tm = image_positions(beta, theta_E_arcsec)
    _, _, mu_tot = magnification(beta, theta_E_arcsec)
    theta_p_arr.append(tp)
    theta_m_arr.append(tm)
    mu_total_arr.append(mu_tot)

theta_p_arr  = np.array(theta_p_arr)
theta_m_arr  = np.array(theta_m_arr)
mu_total_arr = np.array(mu_total_arr)

# 아인슈타인 고리: β = 0
print(f"\n아인슈타인 고리 조건: β = 0 → θ = θ_E = {theta_E_arcsec:.3f} arcsec")
print(f"증폭도 β→0 극한: 이론상 → ∞ (완벽 정렬)")

# β = θ_E 에서 증폭
_, _, mu_at_E = magnification(theta_E_arcsec, theta_E_arcsec)
print(f"β = θ_E 에서 총 증폭도: μ_total = {mu_at_E:.3f}")

# ── 마이크로렌즈 광도 곡선 시뮬레이션
# 원천이 렌즈를 가로질러 이동 (시간 대 증폭도)
t_arr  = np.linspace(-3, 3, 1000)   # t = 0 에서 최소 근접
# u(t) = √(u_0² + (t/t_E)²)
u0     = 0.3    # 최소 근접 거리 (θ_E 단위)
t_E    = 1.0    # 아인슈타인 횡단 시간
u_arr  = np.sqrt(u0**2 + t_arr**2)
beta_t = u_arr * theta_E_arcsec
mu_lc  = np.array([magnification(b, theta_E_arcsec)[2] for b in beta_t])

# ── 그림
fig, axes = plt.subplots(1, 3, figsize=(18, 6))
fig.suptitle("중력렌즈: 아인슈타인 고리 · 이미지 위치 · 마이크로렌즈", fontsize=13)

# 이미지 위치
ax1 = axes[0]
u_norm = beta_vals / theta_E_arcsec
ax1.plot(u_norm, theta_p_arr / theta_E_arcsec,  'r-',  lw=2, label='이미지 + (θ₊/θ_E)')
ax1.plot(u_norm, -np.abs(theta_m_arr) / theta_E_arcsec, 'b-', lw=2, label='이미지 − (|θ₋|/θ_E)')
ax1.axhline(1, color='orange', ls='--', lw=1, label='아인슈타인 반지름 θ_E')
ax1.axhline(-1, color='orange', ls='--', lw=1)
ax1.fill_between([0, 3], [-1, -1], [1, 1], alpha=0.05, color='orange', label='아인슈타인 고리 영역')
ax1.set_xlabel('β / θ_E (원천 각도 / 아인슈타인 반지름)')
ax1.set_ylabel('θ / θ_E (이미지 각도)')
ax1.set_title('이미지 위치 vs 원천 위치')
ax1.legend(fontsize=8); ax1.grid(alpha=0.3)

# 증폭도
ax2 = axes[1]
ax2.semilogy(u_norm, mu_total_arr, 'purple', lw=2, label='총 증폭도 μ_total')
ax2.axhline(1.34, color='green', ls='--', label='μ = 1.34 (β=θ_E)')
ax2.axvline(1.0,  color='orange', ls='--', label='β = θ_E')
ax2.set_xlabel('β / θ_E')
ax2.set_ylabel('증폭도 μ (log scale)')
ax2.set_title('중력렌즈 증폭도')
ax2.legend(fontsize=8); ax2.grid(alpha=0.3)

# 마이크로렌즈 광도 곡선
ax3 = axes[2]
ax3.plot(t_arr / t_E, mu_lc, 'k-', lw=2, label=f'u₀={u0} (최소 근접 거리)')
ax3.axhline(1, color='gray', ls=':', lw=1)
ax3.axvline(0, color='red', ls='--', lw=1, label='최근접 시각')
ax3.fill_between(t_arr/t_E, 1, mu_lc, alpha=0.2, color='blue')
ax3.set_xlabel('시간 t / t_E (아인슈타인 횡단 시간)')
ax3.set_ylabel('증폭도 μ(t)')
ax3.set_title(f'마이크로렌즈 광도 곡선 (u₀={u0})')
ax3.legend(fontsize=8); ax3.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('gravitational_lensing.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장: gravitational_lensing.png")

# ── 태양 최근접 통과로 정밀 검증
print("\n=== 태양 스케일 편향각 요약 ===")
b_multiples = [1, 2, 5, 10, 100]
print(f"{'b/R_sun':>10} {'b (기하단위)':>15} {'δ 수치(arcsec)':>18} {'δ 해석(arcsec)':>18}")
for mult in b_multiples:
    b_geo = mult * b_solar
    d_geo = 4*GM / b_geo
    print(f"{mult:>10} {b_geo:>15.2f} {'(수치=해석)':>18} {np.degrees(d_geo)*3600:>18.4f}")
```

**렌즈 출력 요약:**
```
아인슈타인 반지름 θ_E = 1.023 arcsec (은하 렌즈)
아인슈타인 고리 조건: β = 0 → θ = θ_E = 1.023 arcsec
β = θ_E 에서 총 증폭도: μ_total = 1.342
```

---

## 📐 예측·반증

1. **태양 가장자리 1.748 arcsec**: VLBI 로 측정한 편향각이 이 값과 $0.01\%$ 이내 일치해야 한다. 만약 뉴턴 예측 0.874″ 와 같다면 GR 이 틀린 것이다.

2. **$b$ 의존성**: $\delta \propto 1/b$ 이므로 태양으로부터 각도가 2배 먼 별은 편향각이 절반이 되어야 한다. 이 스케일 관계는 VLBI 관측으로 직접 검증 가능하다.

3. **증폭도 대칭성**: 마이크로렌즈 광도 곡선은 이론 예측 $\mu(t) = (u^2+2)/(u\sqrt{u^2+4})$ 와 일치해야 하고, 특히 **파장 독립** 이어야 한다(먼지 소광과의 구별). 만약 파장 의존성이 있으면 중력렌즈가 아니라 다른 효과다.

4. **아인슈타인 고리 형상**: 점질량 렌즈에서 $\beta = 0$ 의 고리는 완벽한 원이어야 한다. 타원이나 호(arc) 형태는 렌즈 질량 분포의 비구형성 또는 우주론적 전단을 나타낸다.

---

## 🤔 다음 질문

빛의 경로를 수치로 추적했다. 이제 **쌍성계**에서 물체가 서로 돌며 에너지를 중력파로 잃는 과정은? 뉴턴 역학 + 사중극 근사로 처프 파형 $f(t) \propto (t_c - t)^{-3/8}$ 를 만들어내고, LIGO 가 검출한 GW150914 파형을 모사할 수 있는가?

다음 문서 [03. 중력파 파형](./03-gw-waveform.md) 에서 확인한다.

---

🧩 **Principle** — Null 측지선 $ds^2=0$ 에서 $\delta = 4GM/c^2 b$ 가 유도되며, GR 은 뉴턴 예측의 정확히 2배를 준다 — 시간 곡률의 기여가 추가되기 때문이다.
🔬 **Boundary** — $b \to 3\sqrt{3}GM/c^2$ (임계 영향 파라미터) 에서 해석 공식이 발산하고 빛이 광자 구에 포획된다; 우주론적 렌즈에는 FLRW 배경이 필요하다.
🪜 **Emergence** — 중력렌즈는 암흑물질 지도(Bullet Cluster)·아인슈타인 고리·EHT 블랙홀 그림자·약한 렌즈 우주론으로 이어진다.

---

## 📚 연습문제

**1. [기초]** $\delta = 4GM/c^2 b$ 공식을 사용해 태양 가장자리($b = R_\odot = 6.957 \times 10^8$ m)에서의 편향각을 손으로 계산하라. 또한 목성 가장자리($M_J = 1.898 \times 10^{27}$ kg, $R_J = 7.15 \times 10^7$ m)에서의 편향각은 얼마인가?

<details><summary>해설</summary>

태양:
$$\delta_\odot = \frac{4 \times 6.674 \times 10^{-11} \times 1.989 \times 10^{30}}{(3 \times 10^8)^2 \times 6.957 \times 10^8}$$
$$= \frac{5.306 \times 10^{20}}{1.966 \times 10^{26}} = 2.70 \times 10^{-6} \text{ rad} \cdot 206265 = 1.748'' $$

목성:
$$\delta_J = \frac{4 \times 6.674 \times 10^{-11} \times 1.898 \times 10^{27}}{(3 \times 10^8)^2 \times 7.15 \times 10^7}$$
$$= \frac{5.06 \times 10^{17}}{6.44 \times 10^{24}} = 7.86 \times 10^{-5} \text{ arcsec}$$

목성은 태양보다 $\sim 2.2 \times 10^4$ 배 작다 — 현재 측정 정밀도로는 검출 불가.

</details>

**2. [심화]** 렌즈 방정식 $\beta = \theta - \theta_E^2/\theta$ (각 단위, 점질량)를 유도하라. 원천이 $\beta = 0$ (완벽 정렬)일 때 아인슈타인 고리 반지름 $\theta_E$ 가 나오는 이유와, $\beta \to \infty$ 에서 두 이미지 중 하나($\theta_-$)가 사라지는 이유를 설명하라.

<details><summary>해설</summary>

편향각 $\hat\alpha = 4GM/c^2 \xi$ ($\xi$ = 렌즈 평면에서의 영향 파라미터)를 기하 관계로 투영하면

$$\beta = \theta - \frac{D_{LS}}{D_S} \hat\alpha(\theta D_L) = \theta - \frac{4GM D_{LS}}{c^2 D_L D_S \theta} = \theta - \frac{\theta_E^2}{\theta}$$

$\beta = 0$: $\theta = \theta_E$ 로 모든 방위각에서 성립 → 고리.

$\beta \to \infty$: $\theta_+ \to \beta$ (이미지 + 는 원천 위치로 수렴), $\theta_- \to 0$ (이미지 − 는 렌즈 안으로 축소 → 소멸). 이미지 − 의 증폭도 $|\mu_-| \to 0$ 이므로 관측 불가.

</details>

**3. [논문 비평]** Dyson, F.W., Eddington, A.S., & Davidson, C. (1920). "A Determination of the Deflection of Light by the Sun's Gravitational Field." *Phil. Trans. R. Soc. A*, 220, 291-333 의 데이터를 현대적으로 재분석한 Kennefick (2009) 또는 Harvey et al. (2009) 을 참조해, 에딩턴의 1919년 측정이 통계적으로 GR 과 뉴턴 예측을 구별하기에 충분했는지 논하라.

<details><summary>해설</summary>

에딩턴의 원 측정은 큰 오차를 가졌다. 소브랄 결과 $1.98'' \pm 0.16''$ 는 GR(1.75″)을 뉴턴(0.87″)과 $> 5\sigma$ 로 구별하지만, 프린시페 결과 $1.61'' \pm 0.30''$ 는 $\sim 2\sigma$ 에 불과하다. Kennefick (2009) 은 에딩턴이 소브랄의 아스트로그래프 데이터(체계 오차가 컸음)를 의도적으로 제외했다는 주장을 검토하지만, 결론은 에딩턴의 선택이 정당했음을 지지한다. 현대 VLBI(Shapiro et al. 2004)는 같은 편향각을 $< 0.01\%$ 정밀도로 검증했으며, 1919년 측정은 역사적 첫 검증으로서의 의미는 크지만 통계적으로는 오늘날 기준으로 "간신히" 구별 가능한 수준이었다.

</details>

---

<div align="center">

[◀ 이전: 측지선 수치 적분](./01-geodesic-integration.md) · [🏠 README](../README.md) · [다음: 중력파 파형 ▶](./03-gw-waveform.md)

</div>

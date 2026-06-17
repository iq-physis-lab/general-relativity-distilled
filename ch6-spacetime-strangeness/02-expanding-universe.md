# ⚛️ 팽창하는 우주

*빛의 적색편이는 공간이 이동하는 것이 아니라 — 빛이 날아오는 동안 공간 자체가 늘어났다는 신호다.*

---

## 🎯 핵심 질문

우주가 균일하고 등방적이라면 시공간의 계량은 어떤 형태를 가져야 하는가? 그리고 그 계량에 아인슈타인 방정식을 적용하면 우주의 팽창을 지배하는 방정식 — 프리드만 방정식 — 이 어떻게 나오는가?

**핵심 질문:** FLRW 계량 $ds^2 = -dt^2 + a(t)^2 d\Sigma^2$ 는 어떤 대칭 가정에서 유일하게 결정되며, 아인슈타인 방정식은 스케일 인자 $a(t)$ 의 어떤 방정식을 주는가 — 그리고 멀리 있는 은하의 적색편이는 도플러 효과인가, 공간 팽창인가?

---

## 🌍 어디서 나타나나

**허블의 관측(1929):** 먼 은하의 후퇴 속도 $v$ 와 거리 $d$ 가 비례한다 — $v = H_0 d$. 이것이 "팽창하는 우주"의 첫 번째 직접 관측 증거다.

**우주 마이크로파 배경 복사(CMB):** 빅뱅 약 38만 년 후 방출된 광자가 온도 $T \approx 2.725\,\text{K}$ 의 흑체 복사로 균일하게 검출된다. CMB 의 $\Delta T/T \approx 10^{-5}$ 의 비균일성이 현재 대규모 구조의 씨앗이다.

**바리온 음향 진동(BAO):** 우주 초기의 음향 진동이 현재 은하 분포에 남긴 특성 스케일 $\sim 150\,\text{Mpc}$ — FLRW 계량의 직접적인 지문.

**Ia형 초신성(1998):** 우주의 팽창이 가속되고 있음을 발견. 이것이 우주상수 $\Lambda$ (암흑에너지)의 재등장을 요구한다 (→ Ch3-05).

**빅뱅 핵합성(BBN):** FLRW 우주에서의 초기 팽창률이 헬륨, 중수소 등의 원소 비율을 정확히 예측한다.

---

## 🔍 직관의 함정

**함정 1: "은하들이 공간을 가로질러 우리에게서 멀어진다"**

허블 흐름은 도플러 효과가 아니다. 은하는 공간을 가로질러 움직이는 게 아니라, **공간 자체가 늘어나면서** 은하들 사이의 공변 거리가 증가한다. 즉 은하의 고유 속도(peculiar velocity)는 작고, 관측되는 후퇴는 공간 팽창의 결과다.

**함정 2: "우주의 중심이 있고, 거기서 팽창이 시작됐다"**

FLRW 우주에는 선호되는 중심이 없다. 모든 관측자가 "자신이 중심"인 것처럼 보인다. 풍선 표면의 점들이 모두 서로에게서 멀어지는 것과 같다.

**함정 3: "적색편이 $z$ 가 크면 후퇴 속도 $v = cz$ 가 광속을 초과할 수 없다"**

공변 후퇴 속도 $v = H d$ 는 $d$ 가 충분히 크면 $c$ 를 초과할 수 있다. 이것은 특수상대론 위반이 아니다 — 국소적으로는 항상 빛보다 느리지만, 공간 팽창 자체는 $c$ 의 제약을 받지 않는다.

**함정 4: "FLRW 는 완전히 균일한 우주를 가정하므로 근사다"**

물론 현실 우주는 은하, 보이드, 필라멘트 등 구조를 가진다. 그러나 $\sim 100\,\text{Mpc}$ 이상의 스케일에서 우주는 놀랍도록 균일하고 등방적이다 — 이것이 관측적으로 확립된 **우주 원리**다.

---

## ⚙️ 제1원리 유도

### 1단계: 대칭 가정 — 균일성과 등방성

**우주 원리(Cosmological Principle):** 우주는 모든 점에서 균일(homogeneous)하고, 모든 방향에서 등방적(isotropic)이다.

수학적으로: 시간 $t = \text{const}$ 인 공간 슬라이스의 등장 대칭군이 시공간 이동과 회전을 포함해야 한다. 이러한 최대 대칭 3-공간은 세 가지만 존재한다:

- 평탄 ($k = 0$): $d\Sigma^2 = dx^2 + dy^2 + dz^2$
- 구면 ($k = +1$): $d\Sigma^2 = d\chi^2 + \sin^2\chi\, d\Omega^2$
- 쌍곡 ($k = -1$): $d\Sigma^2 = d\chi^2 + \sinh^2\chi\, d\Omega^2$

이 세 경우를 통합하면:

$$d\Sigma^2 = \frac{dr^2}{1-kr^2} + r^2 d\Omega^2$$

### 2단계: FLRW 계량

시간 방향을 고유시간 $t$ 로 선택하면 (동기화 조건 $g_{0i} = 0$, $g_{00} = -1$):

$$\boxed{ds^2 = -c^2 dt^2 + a(t)^2\left[\frac{dr^2}{1-kr^2} + r^2\left(d\theta^2 + \sin^2\theta\, d\phi^2\right)\right]}$$

여기서 $a(t)$ 는 **스케일 인자** (무차원), $k \in \{-1, 0, +1\}$ 는 공간 곡률 부호. $\square$

### 3단계: 에너지-운동량 텐서 — 완전 유체

균일·등방 우주의 에너지-운동량 텐서는 완전 유체(perfect fluid) 형태를 가져야 한다:

$$T_{\mu\nu} = (\rho + p/c^2)u_\mu u_\nu + (p/c^2)g_{\mu\nu}$$

공변 관측자(우주와 함께 흐르는 관측자)는 $u^\mu = (c, 0, 0, 0)$ 이므로:

$$T^{\mu}{}_\nu = \text{diag}(-\rho c^2,\; p,\; p,\; p)$$

### 4단계: 크리스토펠 기호 계산

FLRW 계량의 비영 크리스토펠 기호(기하 단위 $c=1$):

$$\Gamma^0_{ij} = a\dot{a}\tilde{g}_{ij}, \qquad \Gamma^i_{0j} = \frac{\dot{a}}{a}\delta^i_j$$

$$\Gamma^i_{jk} = \tilde{\Gamma}^i_{jk} \quad \text{(3-공간의 크리스토펠)}$$

여기서 $\tilde{g}_{ij}$ 는 3-공간 계량, 점은 $t$ 에 대한 미분.

### 5단계: 리치 텐서 계산

$$R_{00} = -3\frac{\ddot{a}}{a}$$

$$R_{ij} = \left[\frac{\ddot{a}}{a} + 2\left(\frac{\dot{a}}{a}\right)^2 + \frac{2k}{a^2}\right]\tilde{g}_{ij}$$

리치 스칼라:

$$R = g^{\mu\nu}R_{\mu\nu} = 6\left[\frac{\ddot{a}}{a} + \left(\frac{\dot{a}}{a}\right)^2 + \frac{k}{a^2}\right]$$

### 6단계: 아인슈타인 방정식 적용 → 프리드만 방정식

아인슈타인 방정식 $G_{\mu\nu} = 8\pi G T_{\mu\nu}/c^4$ (여기서 이하 $c=1$ 기하 단위) 의 $(0,0)$ 성분:

$$G_{00} = R_{00} - \frac{1}{2}g_{00}R = -3\frac{\ddot{a}}{a} - \frac{1}{2}(-1)\cdot 6\left[\frac{\ddot{a}}{a} + \left(\frac{\dot{a}}{a}\right)^2 + \frac{k}{a^2}\right]$$

$$G_{00} = 3\left[\left(\frac{\dot{a}}{a}\right)^2 + \frac{k}{a^2}\right] = 8\pi G\rho$$

따라서 **제1 프리드만 방정식:**

$$\boxed{\left(\frac{\dot{a}}{a}\right)^2 = \frac{8\pi G}{3}\rho - \frac{k}{a^2} + \frac{\Lambda}{3}}$$

$\square$

공간 성분 $G_{ij} = 8\pi G T_{ij}$ 에서 **제2 프리드만 방정식(가속 방정식):**

$$\boxed{\frac{\ddot{a}}{a} = -\frac{4\pi G}{3}\left(\rho + 3p\right) + \frac{\Lambda}{3}}$$

$\square$

에너지 보존($\nabla_\mu T^{\mu\nu} = 0$)에서 **연속 방정식:**

$$\dot{\rho} + 3\frac{\dot{a}}{a}(\rho + p) = 0$$

이 세 방정식 중 독립적인 것은 두 개이고, 상태 방정식 $p = w\rho$ 를 추가로 지정해야 닫힌다.

### 7단계: 적색편이 = 공간 팽창

광자가 파장 $\lambda_e$ 로 방출되어 파장 $\lambda_o$ 로 수신될 때:

빛꼴 측지선 조건 $ds^2 = 0$ 에서 $dt/a(t) = dr/\sqrt{1-kr^2}$ (공변 거리 보존). 파장은 두 연속적인 파마루 사이의 시간 간격에 비례하므로:

$$\frac{\lambda_o}{\lambda_e} = \frac{a(t_o)}{a(t_e)}$$

따라서 **우주론적 적색편이:**

$$\boxed{1 + z \equiv \frac{\lambda_o}{\lambda_e} = \frac{a(t_o)}{a(t_e)}}$$

$z > 0$ 이면 $a(t_o) > a(t_e)$ — 빛이 날아오는 동안 우주가 팽창했다. 이것은 도플러 효과가 아니라 공간 팽창의 결과다. $\square$

### 8단계: 허블 법칙의 유도

현재 시각 $t_0$ 에서 스케일 인자 $a_0 = a(t_0) = 1$ 로 정규화하면, 가까운 은하($z \ll 1$)에 대해:

$$a(t_e) \approx 1 - H_0(t_0 - t_e), \qquad H_0 \equiv \frac{\dot{a}(t_0)}{a(t_0)}$$

빛 이동 시간 $t_0 - t_e \approx d_L/c$ (광도 거리) 를 이용하면:

$$z \approx H_0 \frac{d_L}{c} \implies v_{\rm rec} \equiv cz \approx H_0 d_L$$

이것이 **허블 법칙**이다. $\square$

---

## 🧪 실험·관측 증거

**허블-르메트르 법칙:** 현재 허블 상수 $H_0 \approx 67$–$73\,\text{km/s/Mpc}$ (플랑크 위성 vs 초신성 사다리 — 현재 "허블 긴장" 논쟁 중).

**CMB 이방성:** WMAP, Planck 위성의 CMB 지도는 FLRW 이론과 $10^{-5}$ 수준의 정밀도로 일치. 우주의 기하가 $k \approx 0$ (평탄)임을 확인.

**Ia형 초신성(1998):** Riess, Perlmutter 등이 Ia형 초신성의 거리-적색편이 관계를 측정해 우주 팽창이 가속되고 있음을 발견 — 2011년 노벨 물리학상.

**빅뱅 핵합성:** 원소 수소/헬륨/중수소/리튬의 관측 비율이 FLRW 우주의 초기 팽창률 예측값과 일치.

**대규모 구조(SDSS, DESI):** 수백만 개 은하의 3차원 분포가 FLRW + 밀도 요동 모형의 예측과 일치.

---

## 🔬 경계

**초기 특이점 (빅뱅):** $a(t) \to 0$ 인 $t \to 0$ 극한에서 밀도 $\rho \to \infty$, 곡률 $\to \infty$. 이는 블랙홀 특이점과 마찬가지로 GR 이 자기 붕괴를 예고하는 지점이다. 플랑크 시간 $t_P \approx 5.4 \times 10^{-44}\,\text{s}$ 이전은 양자중력 없이 기술 불가능하다.

**우주 지평선(cosmological horizon):** 우주 팽창이 충분히 빠르면 멀리 있는 영역과는 영원히 인과 연결이 불가능하다 — 사건 지평선(event horizon)이 우주론에서도 나타난다.

**암흑 에너지의 미시 물리:** $\Lambda$ 가 무엇인지 — 진공 에너지인가, 동적 장(quintessence)인가 — 는 미해결 문제. 이론 예측값과 관측값 사이의 $\sim 10^{120}$ 배 불일치는 물리학 최대 미스터리 중 하나다.

**허블 긴장:** CMB 기반 $H_0 \approx 67.4\,\text{km/s/Mpc}$ (Planck)와 초신성 기반 $H_0 \approx 73.0\,\text{km/s/Mpc}$ (Riess et al.) 의 $\sim 5\sigma$ 불일치는 새 물리의 신호일 수 있다.

---

## 🧬 횡단 원리

**최소작용:** FLRW 계량도 아인슈타인-힐베르트 작용의 변분에서 나온다. 작용에 우주 원리 대칭(균일·등방)을 부과하면 스케일 인자만이 동역학 자유도로 남고, 프리드만 방정식이 그 운동방정식이다 — 최소작용 원리가 가장 큰 스케일에서 재등장.

**에너지 보존:** 연속 방정식 $\dot{\rho} + 3H(\rho + p) = 0$ 은 열역학 제1법칙의 GR 형태다. 물질($w=0$): $\rho \propto a^{-3}$, 복사($w=1/3$): $\rho \propto a^{-4}$, 우주상수($w=-1$): $\rho = \text{const}$.

**대칭과 킬링 벡터:** 시간 병진 대칭이 없는 FLRW 시공간에서는 에너지가 전역적으로 보존되지 않는다. 이것은 직관에 반하지만 GR 의 일반 공변성의 귀결 — 전역 에너지 보존은 시간 병진 킬링 벡터를 요구한다.

---

## 🪜 창발

- **cosmology-distilled (L4):** 이 문서는 다리다. 프리드만 방정식의 완전한 분석 — 물질/복사/Lambda 지배 시대, 감속/가속 전환, 인플레이션 이론, CMB 파워 스펙트럼 — 은 위 레이어에서 전개된다.
- **암흑 에너지 (L4):** $\Lambda$ 의 정체, quintessence, $w(z)$ 측정.
- **인플레이션 이론 (L4/L5):** 빅뱅 특이점 직후를 기술하는 이론 — 평탄성 문제, 지평선 문제 해결.
- **quantum-gravity (L5):** 빅뱅 특이점 이전의 물리.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 현재 상태 |
|------|-----------|-----------|
| 허블 법칙 $v = H_0 d$ (선형 관계) | 은하 스펙트럼 적색편이 + 표준촛불 | ✅ Hubble(1929), 이후 정밀 검증 |
| CMB 흑체 스펙트럼 $T \approx 2.725\,\text{K}$ | COBE, WMAP, Planck 위성 | ✅ 정밀 일치 |
| He 질량비 $\approx 25\%$, D/H 비율 | BBN + 관측 | ✅ 일치 |
| BAO 특성 스케일 $\sim 150\,\text{Mpc}$ | SDSS, BOSS, DESI | ✅ 검출 |
| 우주 가속 팽창 ($q_0 < 0$) | Ia형 초신성 | ✅ 1998년 발견 |
| $k \approx 0$ (평탄 우주) | CMB 음향 봉우리 위치 | ✅ Planck $|k| < 0.005$ |
| 허블 상수 $H_0$ 의 값 | CMB vs 초신성 | ⚠️ $5\sigma$ 불일치 — 미해결 |

---

## 🤔 다음 질문

- 회전하는 천체 주변에서 시공간이 끌려가는 현상은? → [03. 시공간의 끌림](./03-frame-dragging.md)
- 우주 초기 특이점(빅뱅)을 피하는 웜홀 구조가 가능한가? → [04. 웜홀과 시간여행](./04-wormholes-time-travel.md)
- 프리드만 방정식이 발산하는 초기 특이점에서 GR 은 무엇을 말하는가? → [05. GR의 한계](./05-limits-of-gr.md)

---

## 🧮 수치 실험

### 실험 1: 프리드만 방정식의 수치 적분 — FLRW 스케일 인자 $a(t)$

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# ── 프리드만 방정식 수치 적분
# (da/dt)² = H0² [Ω_m a^{-1} + Ω_r a^{-2} + Ω_Λ a² - Ω_k]
# H = ȧ/a, 기준: a(t0) = 1
#
# 현재 우주론 매개변수 (Planck 2018)
H0 = 67.4           # km/s/Mpc
Omega_m = 0.315     # 물질
Omega_r = 9.4e-5    # 복사 (광자 + 중성미자)
Omega_L = 0.685     # 우주상수 (암흑에너지)
Omega_k = 1.0 - Omega_m - Omega_r - Omega_L  # 곡률 (거의 0)

print(f"Ω_m = {Omega_m:.3f}, Ω_Λ = {Omega_L:.3f}, Ω_k = {Omega_k:.6f}")

def friedmann_rhs(t, y):
    """da/dt = H0 * sqrt(Ω_m/a + Ω_r/a² + Ω_Λ a² + Ω_k) * a"""
    a = y[0]
    if a <= 0:
        return [0]
    arg = Omega_m / a + Omega_r / a**2 + Omega_L * a**2 - Omega_k
    if arg < 0:
        return [0]
    dadt = H0 * np.sqrt(arg)  # × a 는 아래에서 정의 주의
    # 실제로 ȧ = H * a = H0 * sqrt(...) where the sqrt includes factors
    # 제대로 된 형태: (ȧ/a)² = H0² [...], so ȧ = H0 sqrt(Ω_m a^{-1} + Ω_r a^{-2} + Ω_Λ a² - Ω_k)
    return [H0 * np.sqrt(max(Omega_m / a + Omega_r / a**2 + Omega_L * a**2 - Omega_k, 0))]

# Gyr 단위: 1 Gyr = 977.8 / H0 (H0 in km/s/Mpc)
t_H = 977.8 / H0  # 허블 시간 [Gyr]
print(f"허블 시간 = {t_H:.2f} Gyr")

# 현재에서 t=0 방향으로 과거 적분
# a(t_now) = 1, t_now를 찾아야 함
# 우선 a = 0.001에서 a = 2까지 수치 적분

# a의 역방향 (η 사용) — 실용적으로 a를 시간의 함수로 얻기:
# t = ∫_0^a da' / (H0 * sqrt(Ω_m/a' + Ω_r/a'² + Ω_Λ a'²))
from scipy.integrate import quad

def integrand(a_prime):
    arg = Omega_m / a_prime + Omega_r / a_prime**2 + Omega_L * a_prime**2 - Omega_k
    return 1.0 / (H0 * np.sqrt(max(arg, 1e-30)))

a_vals = np.logspace(-4, np.log10(2.5), 500)
t_vals = []
for a in a_vals:
    t_integral, _ = quad(integrand, 1e-4, a)
    t_vals.append(t_integral)

t_vals = np.array(t_vals)
t_now_idx = np.argmin(np.abs(a_vals - 1.0))
t_now = t_vals[t_now_idx]
print(f"현재 우주 나이 ≈ {t_now:.2f} Gyr/H0 units")

# t → Gyr 변환 (단위 확인용: H0 단위에서 분리)
# 실제 적분: t [Gyr] = (977.8 Mpc·s/km/Gyr) / H0 * ∫ (1/sqrt) da
# 이미 H0 가 들어 있으니 t_vals는 Mpc·s/km 단위 → 1/H0 Gyr 단위
t_Gyr = t_vals * (977.8 / H0)  # 정확한 Gyr 변환
t_now_Gyr = t_Gyr[t_now_idx]
print(f"현재 우주 나이 = {t_now_Gyr:.2f} Gyr")

# 다양한 우주 모형 비교
fig, axes = plt.subplots(1, 2, figsize=(13, 5))

ax = axes[0]
ax.plot(t_Gyr, a_vals, 'b-', linewidth=2.5, label='ΛCDM ($Ω_Λ=0.685$)')

# 물질만 (Ω_Λ = 0)
t_m = []
for a in a_vals:
    Om_only = 0.315 / a + 9.4e-5 / a**2
    t_int, _ = quad(lambda ap: 1.0 / (H0 * np.sqrt(max(0.315 / ap + 9.4e-5/ap**2, 1e-30))),
                    1e-4, a)
    t_m.append(t_int * (977.8 / H0))
ax.plot(t_m, a_vals, 'g--', linewidth=2, label='물질만 ($Ω_Λ=0$)')

# de Sitter (Ω_Λ = 1)
t_dS = []
for a in a_vals:
    t_int, _ = quad(lambda ap: 1.0 / (H0 * np.sqrt(max(1.0 * ap**2, 1e-30))),
                    1e-4, a)
    t_dS.append(t_int * (977.8 / H0))
ax.plot(t_dS, a_vals, 'r:', linewidth=2, label='de Sitter ($Ω_Λ=1$, 지수 팽창)')

ax.axhline(1.0, color='gray', linestyle='--', alpha=0.7, linewidth=1)
ax.axvline(t_now_Gyr, color='orange', linestyle='-', linewidth=2, label=f'현재 $t_0={t_now_Gyr:.1f}$ Gyr')
ax.set_xlabel('$t$ [Gyr]', fontsize=13)
ax.set_ylabel('스케일 인자 $a(t)$', fontsize=13)
ax.set_title('FLRW 우주: 스케일 인자 $a(t)$의 진화', fontsize=12)
ax.legend(fontsize=10)
ax.set_xlim(0, 30)
ax.set_ylim(0, 2.5)
ax.grid(True, alpha=0.3)

# 허블 파라미터 H(z) = H0 sqrt(...)
ax2 = axes[1]
z_vals = np.logspace(-2, 4, 500)
a_of_z = 1.0 / (1 + z_vals)
H_of_z = H0 * np.sqrt(Omega_m / a_of_z + Omega_r / a_of_z**2 + Omega_L * a_of_z**2)
ax2.loglog(z_vals, H_of_z, 'b-', linewidth=2.5, label='$H(z)$ (ΛCDM)')
ax2.axvline(0.5, color='gray', linestyle=':', alpha=0.5)
ax2.axvline(3500, color='gray', linestyle=':', alpha=0.5)
ax2.axhline(H0, color='orange', linestyle='--', linewidth=1.5, label=f'$H_0 = {H0}$ km/s/Mpc')
ax2.set_xlabel('적색편이 $z$', fontsize=13)
ax2.set_ylabel('$H(z)$ [km/s/Mpc]', fontsize=13)
ax2.set_title('허블 파라미터 $H(z)$ — 물질 지배, 복사 지배, Λ 지배', fontsize=11)
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('flrw_scale_factor.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: flrw_scale_factor.png")
```

### 실험 2: 적색편이와 공간 팽창 — 허블 다이어그램

```python
import numpy as np
from scipy.integrate import quad
import matplotlib.pyplot as plt

H0 = 67.4   # km/s/Mpc
Omega_m = 0.315
Omega_L = 0.685
Omega_r = 9.4e-5

def comoving_distance(z):
    """공변 거리 d_C(z) = (c/H0) ∫_0^z dz'/E(z')"""
    c = 3e5  # km/s
    def integrand(zp):
        a = 1.0/(1+zp)
        E2 = Omega_m/a + Omega_r/a**2 + Omega_L*a**2
        return 1.0/np.sqrt(max(E2, 1e-30))
    result, _ = quad(integrand, 0, z)
    return (c / H0) * result  # Mpc

def luminosity_distance(z):
    """광도 거리 d_L = (1+z) d_C"""
    return (1 + z) * comoving_distance(z)

z_range = np.linspace(0.01, 2.5, 200)
d_L = np.array([luminosity_distance(z) for z in z_range])
# 거리 지수 μ = 5 log10(d_L/10pc) = 5 log10(d_L[Mpc]*1e5)
mu_vals = 5 * np.log10(d_L * 1e5)  # d_L in pc

# 물질만 (Ω_Λ = 0)
def lum_dist_matter_only(z):
    c = 3e5
    def intg(zp):
        a = 1/(1+zp)
        return 1/np.sqrt(max(0.315/a + 9.4e-5/a**2, 1e-30))
    r, _ = quad(intg, 0, z)
    return (1+z) * (c/H0) * r

mu_matter = np.array([5*np.log10(lum_dist_matter_only(z)*1e5) for z in z_range])

fig, ax = plt.subplots(figsize=(9, 6))
ax.plot(z_range, mu_vals, 'b-', linewidth=2.5, label='ΛCDM ($Ω_Λ=0.685$)')
ax.plot(z_range, mu_matter, 'g--', linewidth=2, label='물질만 ($Ω_Λ=0$)')
ax.set_xlabel('적색편이 $z$', fontsize=13)
ax.set_ylabel('거리 지수 $\\mu = 5\\log_{10}(d_L/10\\,{\\rm pc})$', fontsize=13)
ax.set_title('허블 다이어그램 — ΛCDM vs 물질 우주\n(Ia형 초신성이 위쪽 = ΛCDM 에 일치 → 가속 팽창)', fontsize=11)
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3)
ax.set_xlim(0, 2.5)

# 1998 년 초신성 발견의 핵심: z~0.5 에서 ΛCDM 이 물질만보다 더 밝게(더 멀게) 예측
z_anno = 0.8
mu_L = 5*np.log10(luminosity_distance(z_anno)*1e5)
mu_M = 5*np.log10(lum_dist_matter_only(z_anno)*1e5)
ax.annotate(f'$z={z_anno}$에서\nΔμ = {mu_L-mu_M:.2f} mag\n(초신성이 예상보다 어둡다 → 가속 팽창)',
            xy=(z_anno, (mu_L+mu_M)/2), xytext=(1.3, 40),
            arrowprops=dict(arrowstyle='->', color='red'),
            fontsize=9, color='red')
plt.tight_layout()
plt.savefig('hubble_diagram.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: hubble_diagram.png")
```

---

## 📚 연습문제

**문제 1 (기초):** 물질 지배 우주 ($\Omega_m = 1$, $k=0$, $\Lambda=0$) 에서 프리드만 방정식을 풀어 $a(t) \propto t^{2/3}$ 임을 보여라. 이 우주에서 허블 파라미터 $H(t) = \dot{a}/a$ 는 어떻게 변하는가?

<details>
<summary>해설</summary>

물질 지배, $k=0$, $\Lambda=0$ 에서 프리드만 방정식:

$$H^2 = \left(\frac{\dot{a}}{a}\right)^2 = \frac{8\pi G}{3}\rho_m$$

연속 방정식($p=0$, 먼지): $\dot{\rho} + 3H\rho = 0 \Rightarrow \rho \propto a^{-3}$.

따라서 $\dot{a}^2 = C^2 a^{-1}$ ($C$ = 상수). 분리변수: $a^{1/2} da = C\, dt$. 적분하면:

$$\frac{2}{3}a^{3/2} = Ct \implies a(t) \propto t^{2/3}$$

허블 파라미터: $H = \dot{a}/a = \frac{2}{3t}$. 즉 $H \propto t^{-1}$, 시간이 지날수록 감소.

우주 나이: $t = 2/(3H)$. 현재 물질 지배라면 $t_0 = 2/(3H_0) \approx 9.5\,\text{Gyr}$. (실제 나이 $13.8\,\text{Gyr}$ 보다 짧다 — $\Lambda$ 의 기여가 없어서.) $\square$

</details>

**문제 2 (심화):** FLRW 계량의 $(i,j)$ 아인슈타인 방정식 성분을 계산해 제2 프리드만 방정식(가속 방정식) $\ddot{a}/a = -\frac{4\pi G}{3}(\rho + 3p) + \Lambda/3$ 을 유도하라.

<details>
<summary>해설</summary>

$(i,j)$ 성분: $G_{ij} = R_{ij} - \frac{1}{2}g_{ij}R = 8\pi G T_{ij}$

이미 계산된 값 이용:
$$R_{ij} = \left[\frac{\ddot{a}}{a} + 2\left(\frac{\dot{a}}{a}\right)^2 + \frac{2k}{a^2}\right]\tilde{g}_{ij} \cdot a^2$$

(정확히는 FLRW에서 $R_{ij} = \left[\frac{\ddot a}{a} + 2H^2 + \frac{2k}{a^2}\right]g_{ij}$ where $g_{ij}$ is the spatial metric.)

스칼라 $R = 6\left[\frac{\ddot{a}}{a} + H^2 + \frac{k}{a^2}\right]$ 이므로:

$$G_{ij} = -\left[2\frac{\ddot{a}}{a} + H^2 + \frac{k}{a^2}\right]g_{ij}$$

$T_{ij} = p\, g_{ij}$ (완전 유체, 공변 성분)이므로:

$$-2\frac{\ddot{a}}{a} - H^2 - \frac{k}{a^2} = 8\pi G p$$

제1 프리드만 방정식 $H^2 + k/a^2 = \frac{8\pi G}{3}\rho$ 를 대입해 정리하면:

$$\frac{\ddot{a}}{a} = -\frac{4\pi G}{3}(\rho + 3p) + \frac{\Lambda}{3} \qquad \square$$

$\rho + 3p > 0$ 이면 $\ddot{a} < 0$ (감속), $p = -\rho$ ($\Lambda$ 항)이면 $\ddot{a} > 0$ (가속).

</details>

**문제 3 (논문 비평):** Perlmutter et al. (1999) "Measurements of $\Omega$ and $\Lambda$ from 42 High-Redshift Supernovae" (*ApJ* **517**, 565)와 Riess et al. (1998) "Observational Evidence from Supernovae for an Accelerating Universe" (*AJ* **116**, 1009)는 우주 가속 팽창을 발견했다. 두 논문에서 $\Omega_m$–$\Omega_\Lambda$ 평면의 신뢰 구간이 어떻게 그려지는지 설명하고, 당시 가장 큰 계통 오차 원인이 무엇이었는지 논하라.

<details>
<summary>해설</summary>

두 그룹은 Ia형 초신성(표준촛불)의 겉보기 밝기(거리 지수 $\mu$)를 적색편이 $z$ 의 함수로 측정했다. ΛCDM 의 광도 거리 $d_L(z; \Omega_m, \Omega_\Lambda)$ 와 비교해 $\chi^2$ 최소화로 $\Omega_m, \Omega_\Lambda$ 를 추정.

$\Omega_m$–$\Omega_\Lambda$ 평면에서 신뢰 구간은 $\Omega_\Lambda \approx 0.7$, $\Omega_m \approx 0.3$ 을 선호하며, 이것이 $\Omega_\Lambda = 0$ (순수 물질 우주)와 $> 3\sigma$ 수준에서 불일치한다는 것이 핵심 결과다. "가속 조건" $q_0 = \Omega_m/2 - \Omega_\Lambda < 0$ 에 해당하는 선이 신뢰 구간 밖에 있음을 보였다.

당시 주요 계통 오차: ① Ia형 초신성이 완전한 표준촛불이 아닐 수 있다(Phillips 관계의 불완전성), ② 조기 우주의 초신성이 현재와 다른 성질을 가질 수 있다(evolution effect), ③ 은하 간 먼지 흡수에 의한 적색화. 이후 다파장 관측(NIR)과 스펙트럼 분류로 이 오차들이 크지 않음이 확인되었고, CMB + BAO 독립 측정이 같은 $\Omega_\Lambda$ 를 지지하면서 결론이 확고해졌다.

</details>

---

🧩 **Principle** — FLRW 계량은 균일·등방 우주 원리에서 유일하게 결정되고, 아인슈타인 방정식이 스케일 인자 $a(t)$ 의 프리드만 방정식을 준다.
🔬 **Boundary** — $a \to 0$ 의 빅뱅 특이점에서 GR 의 예측력이 소멸하고, 허블 긴장($\sim 5\sigma$)은 ΛCDM 의 미완성을 암시한다.
🪜 **Emergence** — 프리드만 방정식은 인플레이션·암흑에너지·CMB 파워 스펙트럼 이론의 출발점이다(cosmology-distilled L4).

---

<div align="center">

[◀ 이전: 블랙홀 예고](./01-black-holes-preview.md) · [🏠 README](../README.md) · [다음: 시공간의 끌림 ▶](./03-frame-dragging.md)

</div>

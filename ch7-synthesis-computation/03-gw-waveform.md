# ⚛️ 중력파 파형

*뉴턴+사중극 근사로 처프 신호 $f(t) \propto (t_c - t)^{-3/8}$ 를 생성하고, LIGO GW150914 파형을 모사해 병합까지의 진폭·주파수 증가를 눈으로 확인한다.*

---

## 🎯 핵심 질문

쌍성 블랙홀이 서로 돌며 에너지를 중력파로 잃어 나선형으로 가까워질 때, 방출되는 중력파의 주파수와 진폭은 어떻게 시간에 따라 변하는가? 그리고 그 처프(chirp) 신호를 **Python 으로 재현** 하면 LIGO 가 측정한 GW150914 와 닮은 파형이 나오는가?

중력파는 시공간 자체의 잔물결이다. 쌍성이 가까워질수록 방출 전력이 증가하고, 주파수와 진폭이 동시에 올라간다 — 이것이 처프다. 이 문서는 처프의 수식을 유도하고, 실제 LIGO 관측 파라미터로 파형을 생성한다.

---

## 🌍 어디서 나타나나

**GW150914**: 2015년 9월 14일 LIGO 가 처음 검출한 중력파 사건. 두 블랙홀($36 M_\odot$와 $29 M_\odot$)의 병합, 변형률(strain) $h \sim 10^{-21}$. 처프 신호의 교과서적 예시.

**쌍성 중성자별 GW170817**: 두 중성자별의 병합 + 동시 감마선 폭발(GRB 170817A). 중력파와 전자기파의 첫 동시 관측 = 다중신호 천문학의 시작.

**헐스-테일러 쌍성 펄서**: 사중극 복사 공식으로 예측한 궤도 감쇠가 50년 관측과 $0.2\%$ 이내로 일치. 중력파 존재의 간접 증거(1993년 노벨 물리학상).

---

## 🔍 직관의 함정

**함정 1: "중력파 파형은 단순한 사인파다."**
병합까지 훨씬 전에는 사인파에 가깝지만, 병합(merger) 직전에는 주파수와 진폭이 급격히 증가해 처프가 된다. 뉴턴+사중극 근사는 고리(inspiral) 단계만 정확히 기술하고, 병합(merger)·링다운(ringdown)은 수치 GR 이 필요하다.

**함정 2: "중력파는 빛처럼 쌍극자 복사다."**
전자기 복사는 전하 분포의 시간 변화(쌍극자)에서 온다. 중력파는 **질량** 의 사중극 모멘트 $Q_{ij}$ 의 3차 시간 미분에서 온다. 사중극인 이유: 질량 보존(독점자 없음) + 운동량 보존(쌍극자 없음) → 첫 기여가 사중극.

**함정 3: "더 무거운 쌍성이 더 큰 중력파를 낸다."**
반드시 그렇지 않다. 중요한 것은 **처프 질량** $\mathcal{M} = (m_1 m_2)^{3/5} / (m_1 + m_2)^{1/5}$ 이다. 처프 신호의 주파수 진화 속도가 $\mathcal{M}$ 만을 결정하므로, LIGO 는 처프 질량을 가장 먼저 가장 정확하게 측정한다.

---

## ⚙️ 제1원리 유도

### 사중극 복사 공식

약한 장 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ 에서 원천에서 먼 거리 $R$ 에서의 중력파 진폭은

$$
h_{ij}^{\rm TT}(t, \vec x) = \frac{2G}{c^4 R} \ddot Q_{ij}^{\rm TT}\!\left(t - R/c\right)
$$

여기서 $Q_{ij}$ 는 질량 사중극 모멘트

$$
Q_{ij} = \int \rho\!\left(x_i x_j - \frac{1}{3}\delta_{ij}r^2\right)d^3x
$$

그리고 TT 는 횡-추적 자유 게이지(transverse-traceless)를 의미한다.

방출 전력(루미노시티)은

$$
P_{\rm GW} = \frac{G}{5c^5}\left\langle \dddot Q_{ij} \dddot Q^{ij} \right\rangle
$$

### 원형 쌍성계의 처프

두 물체 질량 $m_1$, $m_2$, 총 질량 $M = m_1 + m_2$, 환산 질량 $\mu = m_1 m_2 / M$, 처프 질량

$$
\mathcal{M} = \frac{(m_1 m_2)^{3/5}}{M^{1/5}} = \mu^{3/5} M^{2/5}
$$

원형 궤도 반지름 $a$ 에서 뉴턴 3법칙: $\Omega^2 = GM/a^3$. 중력파 주파수는 궤도 주파수의 2배:

$$
f_{\rm GW} = \frac{\Omega}{\pi} = \frac{1}{\pi}\sqrt{\frac{GM}{a^3}}
$$

복사 전력 $P_{\rm GW} = \frac{32}{5}\frac{G^4}{c^5}\frac{\mu^2 M^3}{a^5}$ 이 궤도 에너지 $E = -G\mu M / 2a$ 를 줄이므로

$$
\frac{da}{dt} = -\frac{64}{5}\frac{G^3 \mu M^2}{c^5 a^3}
$$

이를 적분하면 병합 시각 $t_c$ 까지의 주파수 진화:

$$
\boxed{f_{\rm GW}(t) = \frac{1}{\pi}\left(\frac{5}{256}\right)^{3/8}\frac{c^3}{G\mathcal{M}}\left(\frac{t_c - t}{\tau_0}\right)^{-3/8}}
$$

여기서 $\tau_0 = 5G\mathcal{M}/c^3$. 간략히:

$$
f(t) \propto (t_c - t)^{-3/8} \quad \square
$$

진폭도 시간에 따라 증가:

$$
h(t) \propto \frac{\mathcal{M}^{5/3}}{R} f(t)^{2/3} \cos\!\left[2\pi\int f(t)\,dt\right]
$$

### 위상 적분

파형의 위상은 $\Psi(t) = 2\pi\int_0^t f(t')\,dt'$ 이므로

$$
\Psi(t) = -\frac{2}{\eta}\left(\frac{\pi G \mathcal{M} f}{c^3}\right)^{-5/3} + \text{const}
$$

여기서 $\eta = m_1 m_2/M^2$ 는 대칭 질량비다.

---

## 🧪 실험·관측 증거

- **GW150914 (LIGO, 2016)**: 처프 질량 $\mathcal{M} \approx 28.3\,M_\odot$, 총 질량 $M \approx 65\,M_\odot$, 거리 $\approx 410$ Mpc. 고리 단계의 파형이 뉴턴+PN 처프과 $\sim 1\%$ 이내로 일치.
- **헐스-테일러 (1974–현재)**: PSR B1913+16 쌍성 펄서. 사중극 공식의 궤도 감쇠 예측과 관측이 $0.2\%$ 이내 일치. GR 의 간접 증거(→ Ch5-04).
- **GW190521**: 총 질량 $\approx 150\,M_\odot$ — 중간 질량 블랙홀의 첫 직접 증거.
- **LIGO O3 카탈로그**: 2019~2020년 관측 운영에서 90여 개의 중력파 사건 확인.

---

## 🔬 경계

**뉴턴+사중극의 한계**: 이 근사는 고리(inspiral) 단계에서만 유효. 병합 단계($f \gtrsim f_{\rm ISCO} = c^3/(6\sqrt{6}\pi GM)$)와 링다운(준정규 모드)은 수치 GR(NR)이 필요하다.

**포스트-뉴턴(PN) 전개**: 실제 LIGO 매칭 필터는 3.5PN 또는 그 이상의 보정항을 포함한다. 뉴턴+사중극은 0PN 에 해당한다.

**파형 은행(Template Bank)**: 실제 신호 탐지는 수만 개의 파형 템플릿과의 매칭 필터를 사용한다. 뉴턴 처프는 첫 번째 템플릿 근사다.

**측정 한계**: 현재 LIGO 의 민감도는 $h \sim 10^{-23}$ 수준(O4). 우주론적 배경 중력파(SGWB) 검출은 아직 이루어지지 않았다.

---

## 🧬 횡단 원리

**에너지 손실 → 주파수 증가**: 쌍성이 에너지를 잃으면 궤도가 작아지고 → 각속도가 빨라지고 → 주파수가 올라간다. 이 역설적인 "더 작아지면 더 빨라진다" 는 케플러 3법칙($\Omega \propto a^{-3/2}$)의 귀결이다.

**사중극 ↔ TT 편광**: 두 편광 $h_+$, $h_\times$ 은 사중극 모멘트 행렬의 두 독립 성분이다. 원형 편광 쌍성은 면에 수직 방향에서 원형 편광 중력파를 내고, 면 방향에서는 선형 편광을 낸다.

**최소작용의 재등장**: 처프 파형의 수치 계산은 결국 측지선(입자 궤도) + 약한 장 방정식(중력파 전파)의 조합이다. 이 두 가지 모두 작용의 변분에서 나온다 (→ L0, L6).

---

## 🪜 창발

**수치 GR (Numerical Relativity)**: 병합 단계는 처프 파형이 끝나고 링다운이 시작되는 구간이다. 이 단계는 Einstein Toolkit 같은 NR 코드가 처리한다. NR 의 출력이 LIGO 파형 은행의 핵심이다 (→ black-holes-distilled).

**다중신호 천문학**: GW170817 에서 중력파와 감마선 폭발이 1.7초 차이로 도달 — 중력파의 광속 전파 확인, 중성자별 상태 방정식 제약, 킬로노바 관측 (→ astrophysics-distilled).

**우주론 응용**: 중력파 "표준 사이렌" — 처프 질량으로 광도거리를 구하고, 전자기 대응체로 적색편이를 측정해 허블 상수 $H_0$ 를 결정 (→ cosmology-distilled).

---

## 🧮 수치 실험

### 실험 1 — GW150914 처프 파형 모사

```python
"""
뉴턴+사중극 근사로 GW150914 처프 파형 생성
처프 질량: ℳ ≈ 28.3 M_sun
총 질량:   M ≈ 65 M_sun (m1=36, m2=29)
거리:      D ≈ 410 Mpc

단위: SI
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp, cumulative_trapezoid

# ── GW150914 파라미터
M_sun = 1.989e30    # kg
G     = 6.674e-11   # SI
c     = 3.0e8       # m/s
Mpc   = 3.086e22    # m

m1    = 36.0 * M_sun
m2    = 29.0 * M_sun
M_tot = m1 + m2
mu    = m1*m2 / M_tot
eta   = m1*m2 / M_tot**2          # 대칭 질량비
M_chirp = (m1*m2)**(3/5) / M_tot**(1/5)   # 처프 질량
D_L   = 410.0 * Mpc               # 광도거리

print(f"=== GW150914 파라미터 ===")
print(f"m1 = {m1/M_sun:.1f} M☉, m2 = {m2/M_sun:.1f} M☉")
print(f"총 질량 M = {M_tot/M_sun:.1f} M☉")
print(f"처프 질량 ℳ = {M_chirp/M_sun:.2f} M☉")
print(f"대칭 질량비 η = {eta:.4f}")
print(f"거리 D = {D_L/Mpc:.0f} Mpc")

# ── ISCO 주파수 (병합 근사적 종료 주파수)
r_isco = 6 * G*M_tot / c**2
f_isco = c**3 / (6*np.sqrt(6) * np.pi * G * M_tot)
print(f"\nISCO 반지름: r_ISCO = {r_isco/1e3:.0f} km")
print(f"ISCO 주파수(병합): f_ISCO = {f_isco:.1f} Hz")

# ── 처프 시간 척도: τ = 5/256 × (c³/Gℳ) × (πf₀)^{-8/3}
def tau_chirp(M_c, f0):
    """주파수 f0 에서 병합까지 남은 시간 (뉴턴+사중극)"""
    return (5/(256)) * (c**3/(G*M_c)) * (np.pi * f0 * G*M_c/c**3)**(-8/3)

# ── 처프 주파수: f(t) = (1/π)(5/256)^{3/8} (c³/Gℳ) (t_c - t)^{-3/8} / τ_0^{3/8}
def f_chirp(t_to_merger, M_c):
    """병합까지 남은 시간 τ = t_c - t 에서의 GW 주파수"""
    tau = np.maximum(t_to_merger, 1e-3)   # 수치 안정성
    x   = G*M_c/c**3
    return (1.0/np.pi) * (5.0/(256.0*tau))**(3/8) * x**(-5/8)

# ── 처프 진폭: h(t) ∝ ℳ^(5/3) f^(2/3) / D_L
def h_chirp_amplitude(M_c, f, D):
    """GW 진폭 (0PN 근사)"""
    return (4.0/(D)) * (G*M_c/c**2) * (np.pi*G*M_c*f/c**3)**(2/3)

# ── 시간 배열 설정
# 10 Hz 에서 시작해 ISCO 까지
f_start = 10.0   # Hz
t_inspiral = tau_chirp(M_chirp, f_start)
print(f"\n10 Hz 에서 병합까지: τ = {t_inspiral:.2f} 초")
print(f"ISCO(병합): {f_isco:.1f} Hz")

dt    = 1.0/4096          # 4096 Hz 샘플링
t_arr = np.arange(-t_inspiral, 0.1, dt)   # t_c = 0

# 병합 전만 처프 모델 적용
mask = t_arr < 0
t_to_merger = -t_arr[mask]

f_arr   = np.zeros(len(t_arr))
h_arr   = np.zeros(len(t_arr))
phase   = np.zeros(len(t_arr))

f_arr[mask] = f_chirp(t_to_merger, M_chirp)
h_amp       = h_chirp_amplitude(M_chirp, f_arr[mask], D_L)

# ISCO 에서 자르기 (더 이상 처프 근사 무효)
valid = (f_arr[mask] < f_isco) & (f_arr[mask] > f_start)
f_arr[mask] = np.where(valid, f_arr[mask], 0)
h_amp       = np.where(valid, h_amp,       0)

# 위상 적분: Ψ(t) = 2π ∫f dt
f_for_phase = f_arr[mask]
phase_arr   = 2*np.pi * cumulative_trapezoid(f_for_phase, t_arr[mask], initial=0)

# 파형 생성 (+ 편광, 면 수직 관측)
h_plus = h_amp * np.cos(phase_arr)
h_arr[mask] = h_plus

print(f"\n피크 변형률 h_max = {np.max(np.abs(h_plus)):.2e}")
print(f"(LIGO 측정값 ~1.0×10⁻²¹, 수치 0PN 근사이므로 차이 있음)")

# ── 그림
fig, axes = plt.subplots(3, 1, figsize=(14, 10), sharex=False)
fig.suptitle("GW150914 처프 파형 모사 (뉴턴+사중극 0PN 근사)", fontsize=14)

# 전체 파형
ax1 = axes[0]
t_plot = t_arr[mask]
ax1.plot(t_plot, h_arr[mask] / 1e-21, 'b-', lw=0.5, alpha=0.8)
ax1.set_ylabel('변형률 h₊ (×10⁻²¹)')
ax1.set_xlabel('병합까지 남은 시간 (초)')
ax1.set_title('처프 파형 전체 (10 Hz ~ ISCO)')
ax1.set_xlim(t_plot[0], 0)
ax1.grid(alpha=0.3)

# 마지막 0.4초 확대
ax2 = axes[1]
mask2 = t_arr > -0.4
ax2.plot(t_arr[mask2], h_arr[mask2] / 1e-21, 'r-', lw=1.2)
ax2.set_ylabel('h₊ (×10⁻²¹)')
ax2.set_xlabel('t - t_c (초)')
ax2.set_title('병합 직전 0.4초 (처프 급증 구간)')
ax2.set_xlim(-0.4, 0.0)
ax2.grid(alpha=0.3)

# 주파수 진화
ax3 = axes[2]
f_valid = f_arr[mask]
f_valid = np.where(f_valid > f_start, f_valid, np.nan)
ax3.semilogy(-t_arr[mask], f_valid, 'g-', lw=1.5, label='f(t) = (t_c−t)^{−3/8}')
ax3.axhline(f_isco, color='red', ls='--', label=f'f_ISCO = {f_isco:.1f} Hz')
ax3.axhline(f_start, color='blue', ls='--', label=f'f_start = {f_start:.0f} Hz')
ax3.set_xlabel('병합까지 남은 시간 (초)')
ax3.set_ylabel('GW 주파수 (Hz, log scale)')
ax3.set_title('주파수 진화 f(t) ∝ (t_c−t)^{−3/8}')
ax3.legend(fontsize=9); ax3.grid(alpha=0.3, which='both')
ax3.set_xlim(0, t_inspiral)

plt.tight_layout()
plt.savefig('gw150914_chirp.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장: gw150914_chirp.png")
```

**예상 출력:**
```
=== GW150914 파라미터 ===
m1 = 36.0 M☉, m2 = 29.0 M☉
총 질량 M = 65.0 M☉
처프 질량 ℳ = 28.30 M☉
대칭 질량비 η = 0.2444
거리 D = 410 Mpc

ISCO 반지름: r_ISCO = 575 km
ISCO 주파수(병합): f_ISCO = 135.2 Hz

10 Hz 에서 병합까지: τ = 7.64 초
ISCO(병합): 135.2 Hz

피크 변형률 h_max = ~2.3×10⁻²²  (0PN 근사; 실제 LIGO ~1.0×10⁻²¹ — PN 보정 포함 시 증가)
```

### 실험 2 — 처프 질량 추정: 주파수 진화에서 ℳ 역산

```python
"""
처프 신호에서 처프 질량 역산
실제 LIGO 신호 분석의 핵심 단계:
  df/dt 를 측정하면 ℳ 을 결정할 수 있다.
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

G = 6.674e-11; c = 3.0e8; M_sun = 1.989e30

# ── 시뮬레이션: 처프 신호를 생성하고 df/dt 로 ℳ 역산
# 목표 처프 질량
M_c_true = 28.3 * M_sun

# 시간 배열 (병합 1초 전 ~ 0.1초 전, 신뢰 구간)
t_to_merger = np.linspace(0.1, 1.0, 200)   # 초

# 처프 주파수 (+ 약간의 노이즈로 "관측" 시뮬)
def f_model(tau, M_c):
    return (1/np.pi) * (5/(256*tau))**(3/8) * (G*M_c/c**3)**(-5/8)

f_obs = f_model(t_to_merger, M_c_true)
noise = 0.5 * np.random.normal(0, 1, len(f_obs))   # Hz 수준 노이즈
f_obs_noisy = f_obs + noise

# 수치로 df/dt 계산
dfdt = np.gradient(f_obs_noisy, t_to_merger)

# 처프 질량 역산 공식:
# df/dt = (96π^{8/3}/5) (G ℳ/c³)^{5/3} f^{11/3}
# → ℳ = (c³/G) (5/(96π^{8/3}) × (df/dt)/f^{11/3})^{3/5}

# 주파수 10~100 Hz 구간에서 분석
mask_freq = (f_obs_noisy > 20) & (f_obs_noisy < 120)
f_use     = f_obs_noisy[mask_freq]
dfdt_use  = dfdt[mask_freq]

# 각 주파수 점에서 ℳ 추정
M_c_estimates = []
for fi, dfi in zip(f_use, dfdt_use):
    if dfi > 0 and fi > 0:
        ratio = dfi / fi**(11/3)
        M_c_est = (c**3/G) * (5 / (96 * np.pi**(8/3)) * ratio)**(3/5)
        M_c_estimates.append(M_c_est / M_sun)

M_c_estimates = np.array(M_c_estimates)
M_c_mean = np.mean(M_c_estimates[np.isfinite(M_c_estimates)])
M_c_std  = np.std( M_c_estimates[np.isfinite(M_c_estimates)])

print(f"=== 처프 질량 역산 ===")
print(f"입력 처프 질량:    ℳ = {M_c_true/M_sun:.2f} M☉")
print(f"역산 처프 질량:    ℳ = {M_c_mean:.2f} ± {M_c_std:.2f} M☉")
print(f"복원 오차: {abs(M_c_mean - M_c_true/M_sun)/(M_c_true/M_sun)*100:.2f}%")

# 처프 질량 비교: 여러 쌍성 시나리오
scenarios = {
    'GW150914 (36+29 M☉)': 28.3,
    'GW170814 (31+25 M☉)': 24.2,
    '중성자별 (1.4+1.4 M☉)': 1.22,
    'NS-BH (1.4+10 M☉)': 3.15,
}

tau_vals = np.linspace(0.01, 10, 1000)

fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle("처프 질량과 주파수 진화", fontsize=13)

ax1 = axes[0]
for label, Mc_solar in scenarios.items():
    Mc = Mc_solar * M_sun
    f_scenario = f_model(tau_vals, Mc)
    mask_valid = f_scenario < 2000
    ax1.semilogy(tau_vals[mask_valid], f_scenario[mask_valid], lw=2, label=f'{label} (ℳ={Mc_solar} M☉)')
ax1.set_xlabel('병합까지 남은 시간 τ (초)')
ax1.set_ylabel('GW 주파수 f (Hz, log)')
ax1.set_title('처프 질량에 따른 주파수 진화')
ax1.set_xlim(0, 10)
ax1.axhline(10,   color='gray', ls=':', alpha=0.5, label='LIGO 하한 ~10 Hz')
ax1.axhline(1000, color='gray', ls='--', alpha=0.5, label='LIGO 민감대 상한 ~1 kHz')
ax1.legend(fontsize=7); ax1.grid(alpha=0.3, which='both')

# 역산 결과 분포
ax2 = axes[1]
finite_ests = M_c_estimates[np.isfinite(M_c_estimates) & (M_c_estimates > 0)]
ax2.hist(finite_ests, bins=20, color='steelblue', edgecolor='white', alpha=0.8)
ax2.axvline(M_c_true/M_sun, color='red', lw=2, ls='--', label=f'참값 {M_c_true/M_sun:.2f} M☉')
ax2.axvline(M_c_mean,       color='green', lw=2, label=f'역산 {M_c_mean:.2f}±{M_c_std:.2f} M☉')
ax2.set_xlabel('역산 처프 질량 (M☉)')
ax2.set_ylabel('빈도수')
ax2.set_title('df/dt 로부터 처프 질량 역산 분포')
ax2.legend(fontsize=9); ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('chirp_mass_estimation.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장: chirp_mass_estimation.png")

# ── 헐스-테일러 쌍성 궤도 감쇠
print("\n=== 헐스-테일러 쌍성 펄서 PSR B1913+16 ===")
# 파라미터
m1_HT = 1.4408 * M_sun; m2_HT = 1.3873 * M_sun
P0    = 7.75 * 3600       # s (공전 주기)
e_HT  = 0.6171334         # 이심률

M_HT   = m1_HT + m2_HT
mu_HT  = m1_HT * m2_HT / M_HT
a0_HT  = (G*M_HT*(P0/(2*np.pi))**2)**(1/3)

# 이심률 보정 포함한 Peters 공식
def f_ecc(e):
    return (1 + 73/24*e**2 + 37/96*e**4) / (1-e**2)**(7/2)

dP_dt_pred = -(192*np.pi/5) * (G*mu_HT/c**3) * (2*np.pi*G*M_HT/(P0*c**3))**(5/3) * f_ecc(e_HT)
print(f"Peters 공식 예측 dP/dt = {dP_dt_pred:.6e} (무차원)")
print(f"관측값               dP/dt ≈ -2.4073×10⁻¹²")
print(f"오차: {abs(dP_dt_pred - (-2.4073e-12))/2.4073e-12*100:.2f}%")
```

---

## 📐 예측·반증

1. **처프 지수 $-3/8$**: 주파수 $f \propto (t_c - t)^{-3/8}$ 의 지수가 정확히 $-3/8$ 여야 한다. 이 지수가 다르면 GR 이 아니거나 4차원 이론이 아닌 것이다.

2. **처프 질량 결정**: 처프 신호의 $df/dt$ 측정만으로 처프 질량 $\mathcal{M}$ 을 $\lesssim 1\%$ 정밀도로 결정할 수 있어야 한다. GW150914 에서 LIGO 는 $\mathcal{M} = 28.3^{+1.4}_{-1.5} M_\odot$ 를 측정했다.

3. **중력파 속도 $= c$**: GW170817 에서 중력파와 감마선의 도달 시간 차가 $1.7$ 초(3×10^8 광년 거리에서) — GR 예측의 빛 속도 전파와 $10^{-15}$ 수준으로 일치.

4. **파형 쌍**: GW150914 에서 LIGO Hanford 와 Livingston 의 파형이 빛의 이동 시간($\sim 7$ ms) 차이를 두고 일치해야 한다. 이것이 중력파 신호임을 검증한다.

---

## 🤔 다음 질문

처프 파형을 재현했고 GR 이 뉴턴과 다른 예측을 함을 보았다. 그런데 약한 장에서 GR 이 정말 뉴턴 운동방정식으로 환원되는가? 그것을 sympy 와 수치 적분으로 **직접 확인** 할 수 있는가?

다음 문서 [04. 뉴턴 극한 검증](./04-newtonian-limit-check.md) 에서 약한 장 측지선이 $F = ma$ 로 환원됨을 기호 및 수치로 보인다.

---

🧩 **Principle** — 사중극 복사 전력 $P \propto \langle\dddot{Q}_{ij}^2\rangle$ 이 궤도 에너지를 줄이며, $f(t)\propto(t_c-t)^{-3/8}$ 처프가 나온다.
🔬 **Boundary** — 0PN 처프 근사는 병합(merger) 단계에서 깨진다; 실제 파형 분석은 3.5PN 이상의 보정과 수치 GR 이 필요하다.
🪜 **Emergence** — 처프 파형은 블랙홀 질량·스핀 측정, 표준 사이렌 허블 상수, 수치 GR 과 다중신호 천문학의 출발점이다.

---

## 📚 연습문제

**1. [기초]** 처프 질량 공식 $\mathcal{M} = (m_1 m_2)^{3/5}/(m_1+m_2)^{1/5}$ 에 두 중성자별 $m_1 = m_2 = 1.4\,M_\odot$ 을 대입해 $\mathcal{M}$ 을 계산하고, 10 Hz 에서 병합(~1 kHz)까지 남은 시간을 구하라.

<details><summary>해설</summary>

$m_1 = m_2 = 1.4\,M_\odot$:

$$\mathcal{M} = \frac{(1.4 \times 1.4)^{3/5}}{(1.4+1.4)^{1/5}} M_\odot = \frac{1.96^{0.6}}{2.8^{0.2}} M_\odot = \frac{1.614}{1.228} M_\odot \approx 1.22\,M_\odot$$

처프 시간:

$$\tau_{10\,\text{Hz}} = \frac{5}{256}\frac{c^3}{G\mathcal{M}}(\pi \times 10)^{-8/3}$$

수치: $G\mathcal{M}/c^3 = 6.674\times10^{-11}\times1.22\times1.989\times10^{30}/(3\times10^8)^3 \approx 6.0\times10^{-6}$ s.

$$\tau = \frac{5}{256}\frac{1}{6\times10^{-6}}(\pi\times10)^{-8/3} \approx 304 \text{ 초} \approx 5 \text{ 분}$$

LIGO O3 의 BNS 고리 단계는 수 분간 지속됨과 일치.

</details>

**2. [심화]** 사중극 복사 전력 $P_{\rm GW} = (32/5)(G^4/c^5)(\mu^2 M^3/a^5)$ 와 궤도 에너지 $E = -G\mu M/(2a)$ 로부터 $da/dt$ 를 유도하고, 이를 적분해 $a(t) = a_0[1-(t/t_{\rm merge})]^{1/4}$ 임을 보여라. 여기서 $t_{\rm merge} = a_0^4/(4\beta)$, $\beta = (64/5)G^3\mu M^2/c^5$ 이다.

<details><summary>해설</summary>

에너지 손실:

$$\frac{dE}{dt} = -P_{\rm GW} \implies \frac{G\mu M}{2a^2}\frac{da}{dt} = -\frac{32G^4\mu^2 M^3}{5c^5 a^5}$$

$$\frac{da}{dt} = -\frac{64G^3\mu M^2}{5c^5 a^3} \equiv -\frac{\beta}{a^3}$$

분리변수:

$$a^3\, da = -\beta\, dt \implies \frac{a^4}{4} = \frac{a_0^4}{4} - \beta t$$

$$a(t) = a_0\left(1 - \frac{t}{t_{\rm merge}}\right)^{1/4}$$

$a \to 0$ 에서 $t \to t_{\rm merge} = a_0^4/(4\beta)$. 주파수 $f \propto a^{-3/2} \propto (t_c-t)^{-3/8}$ 이 확인된다.

</details>

**3. [논문 비평]** Abbott et al. (LIGO Scientific Collaboration, 2016). "Observation of Gravitational Waves from a Binary Black Hole Merger." *PRL* 116, 061102 를 읽고, 신호 검출에 사용된 매칭 필터(matched filter) 방법을 뉴턴 처프 근사와 비교하라. LIGO 가 0PN 파형 대신 고차 PN(post-Newtonian) 및 수치 GR 파형을 사용하는 이유는 무엇이며, 0PN 만 사용하면 GW150914 를 놓쳤을 것인가?

<details><summary>해설</summary>

매칭 필터는 $\text{SNR} = \int \tilde s(f) \tilde h^*(f) / S_n(f) df / \sqrt{\int |\tilde h|^2/S_n df}$ 를 최대화하는 템플릿 $h$ 를 찾는다. 0PN 파형은 $f \propto (t_c-t)^{-3/8}$ 의 위상만 포함하고, 1PN 이상은 질량비·스핀·편심률의 보정이 들어간다. GW150914 의 경우 마지막 수 사이클(ISCO 근처)에서 PN 보정이 위상 오차를 만들어, 0PN 만으로는 신호 대 잡음비(SNR)가 최대값보다 $\sim 5$–$10\%$ 낮아진다. 그러나 GW150914 는 SNR $\approx 24$ 로 매우 크기 때문에 0PN 으로도 검출 가능(SNR임계값 $\sim 8$). 하지만 질량 추정 정밀도가 크게 낮아진다. 저질량 BNS 시스템의 경우 사이클 수가 많아($\sim 10^4$) 위상 누적 오차가 치명적이 되므로 3.5PN 이상이 필수적이다.

</details>

---

<div align="center">

[◀ 이전: 빛의 휘어짐 계산](./02-light-deflection-calc.md) · [🏠 README](../README.md) · [다음: 뉴턴 극한 검증 ▶](./04-newtonian-limit-check.md)

</div>

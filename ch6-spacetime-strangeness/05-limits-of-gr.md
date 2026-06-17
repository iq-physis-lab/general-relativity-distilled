# ⚛️ GR의 한계

*GR 은 자신이 무너지는 곳을 스스로 예고한다 — 특이점에서 곡률이 발산하는 바로 그 지점에 새 물리가 숨어 있다.*

---

## 🎯 핵심 질문

GR 은 지금까지 시험된 모든 실험에서 살아남았다. 그런데 GR 방정식이 발산하는 영역 — 블랙홀 특이점, 빅뱅 — 이 존재한다. 이것은 GR 이 **틀렸다**는 것인가, 아니면 GR 이 **자기 적용 범위의 경계를 스스로 밝히는**것인가?

**핵심 질문:** 특이점에서 곡률이 발산해 GR 의 예측력이 소멸하는 이유는 무엇이며, 플랑크 스케일에서 양자 효과가 지배하기 시작하는 조건은 무엇인가 — 그리고 이것이 왜 양자중력 이론을 필요로 하는가?

---

## 🌍 어디서 나타나나

**블랙홀 특이점 ($r = 0$):** 슈바르츠실트 블랙홀 내부, 사건의 지평선을 통과한 관측자는 유한 고유시간 내에 $r = 0$ 에 도달한다. 크레치만 스칼라 $K = 48G^2M^2/r^6 \to \infty$ — 곡률이 무한히 커진다.

**우주 초기 특이점 (빅뱅):** FLRW 계량에서 $a(t) \to 0$ ($t \to 0$) 극한에서 에너지 밀도 $\rho \to \infty$, 온도 $T \to \infty$, 곡률 $\to \infty$. 플랑크 시간 $t_P \approx 5.4 \times 10^{-44}\,\text{s}$ 이전 시대는 GR 로 기술 불가.

**중성자별 내부 극단 조건:** 중심 밀도 $\rho \sim 10^{18}\,\text{kg/m}^3$ (핵밀도의 수 배). GR 이 유효하지만 강한 핵력·쿼크 물질의 상태방정식이 불확실 — GR + QCD 의 결합이 필요.

**양자 블랙홀 (호킹 복사):** 블랙홀이 호킹 복사로 서서히 증발하면 질량 $M \to 0$ 에서 $T_H = \hbar c^3/(8\pi GM k_B) \to \infty$ — 플랑크 질량 $M_P \equiv \sqrt{\hbar c/G} \approx 2.18 \times 10^{-8}\,\text{kg}$ 근처에서 양자 효과가 지배한다.

---

## 🔍 직관의 함정

**함정 1: "특이점은 계산 오류나 이상한 좌표의 결과다"**

$r = r_s$ 의 슈바르츠실트 좌표 특이점은 좌표의 인공물이지만, $r = 0$ 의 특이점은 **좌표 독립적인 곡률 스칼라 $K \to \infty$** 로 검증된 진짜 특이점이다. 계산 오류가 아니라 GR 이론 자체의 한계다.

**함정 2: "GR 이 무너진다는 것은 GR 이 틀렸다는 것이다"**

뉴턴 역학도 $v \to c$ 에서 무너지지만, 그것이 뉴턴 역학이 틀렸다는 것이 아니라 **적용 범위가 있다**는 것이다. GR 은 자신이 성립하는 영역과 무너지는 영역을 명확히 드러낸다 — 이것이 좋은 물리 이론의 특징이다.

**함정 3: "플랑크 스케일에서 GR 이 무너지므로 GR 은 현재도 부정확하다"**

플랑크 스케일은 $l_P \approx 1.6 \times 10^{-35}\,\text{m}$ — 현재 최고 에너지 실험(LHC, $\sim 10^{-20}\,\text{m}$)에서도 12 자릿수 멀리 있다. 우리가 접근 가능한 스케일에서 GR 은 정밀도 $\sim 10^{-4}$–$10^{-5}$ 수준까지 검증되었다.

**함정 4: "양자중력 이론은 곧 완성될 것이다"**

양자중력은 20세기의 미완성 과제이자 21세기 물리학의 핵심 미해결 문제다. 끈 이론, 루프 양자중력, 인과 동역학적 삼각분할 등 다양한 접근이 있지만, 어느 것도 완전한 관측 가능한 예측을 내놓지 못했다.

---

## ⚙️ 제1원리 유도

### 1단계: 특이점 정리 — Penrose-Hawking

**트랩 표면(trapped surface):** 어떤 닫힌 2-표면에서 출발하는 **모든** 빛꼴 측지선이 수렴한다면, 이 표면을 트랩 표면이라 한다.

**펜로즈 정리(1965):** 다음 세 조건이 성립하면 시공간에 특이점(측지선 불완전성)이 반드시 존재한다:
1. 에너지 조건(NEC): $T_{\mu\nu}k^\mu k^\nu \geq 0$ (빛꼴 벡터 $k^\mu$ 에 대해)
2. 전역 쌍곡성(global hyperbolicity): 인과 구조가 잘 정의됨
3. 트랩 표면 존재

**증명의 핵심:** 트랩 표면이 존재하고 NEC 가 성립하면, 레이쇼두리(Raychaudhuri) 방정식이 빛꼴 측지선 수렴 $\theta$ 가 발산함을 보인다:

$$\frac{d\theta}{d\lambda} = -\frac{1}{2}\theta^2 - \sigma_{\mu\nu}\sigma^{\mu\nu} + \omega_{\mu\nu}\omega^{\mu\nu} - R_{\mu\nu}k^\mu k^\nu$$

NEC: $R_{\mu\nu}k^\mu k^\nu = 8\pi G T_{\mu\nu}k^\mu k^\nu \geq 0$ (→ $\theta$ 감소 기여).

$\theta < 0$ (수렴)에서 시작하면 shear $\sigma^2 \geq 0$, 회전 없음 $\omega = 0$ 가정 하에:

$$\frac{d\theta}{d\lambda} \leq -\frac{\theta^2}{2}$$

적분하면: $\frac{1}{\theta(\lambda)} \geq \frac{1}{\theta_0} + \frac{\lambda}{2}$

이는 유한 어파인 파라미터 $\lambda_{\rm max} \leq -2/\theta_0$ 에서 $\theta \to -\infty$ (초점 생성). 이 초점 이후 측지선이 더 이상 최단 거리가 아니게 된다 — 측지선 불완전성(특이점)이 불가피. $\square$

**호킹 정리(1967, Big Bang):** 공간꼴 버전 — 에너지 조건 + 우주 팽창이 과거에 트랩 표면을 만들었다면, 과거에 특이점(빅뱅)이 존재한다.

### 2단계: GR 예측력 소멸의 정량적 기준 — 플랑크 스케일

GR 과 양자역학을 결합하면 **자연 단위**(natural scales)가 등장한다:

$$l_P \equiv \sqrt{\frac{\hbar G}{c^3}} \approx 1.616 \times 10^{-35}\,\text{m} \qquad \text{(플랑크 길이)}$$

$$t_P \equiv \frac{l_P}{c} = \sqrt{\frac{\hbar G}{c^5}} \approx 5.391 \times 10^{-44}\,\text{s} \qquad \text{(플랑크 시간)}$$

$$m_P \equiv \sqrt{\frac{\hbar c}{G}} \approx 2.176 \times 10^{-8}\,\text{kg} \approx 1.22 \times 10^{19}\,\text{GeV}/c^2 \qquad \text{(플랑크 질량)}$$

$$T_P \equiv \frac{m_P c^2}{k_B} \approx 1.417 \times 10^{32}\,\text{K} \qquad \text{(플랑크 온도)}$$

이 스케일에서 **중력 퍼텐셜 에너지 ≈ 광자 에너지 ≈ 진공 요동 에너지**:

$$\frac{Gm_P^2}{l_P} \sim m_P c^2 \sim \frac{\hbar c}{l_P}$$

즉 중력이 다른 힘들만큼 강해지고, 양자 요동이 시공간 구조를 교란한다. GR 의 고전 시공간 가정(연속적, 매끄러운 다양체)이 파괴된다. $\square$

### 3단계: 블랙홀 특이점에서의 예측력 소멸

슈바르츠실트 블랙홀 내부에서 자유낙하하는 관측자가 $r = 0$ 에 도달하는 고유시간:

$$\tau_{\rm singularity} = \frac{\pi r_s}{2c} = \frac{\pi GM}{c^3}$$

태양 질량 블랙홀: $\tau \approx 1.5 \times 10^{-5}\,\text{s}$. 하지만 이 사건은 GR 로 기술할 수 없다.

**GR 이 예측력을 잃는 반지름 추정:** 슈바르츠실트 블랙홀에서 곡률 스칼라 $K = 48G^2M^2/r^6 \sim 1/l_P^4$ 가 되는 반지름:

$$r_{\rm QG} \sim \left(48G^2M^2 l_P^4\right)^{1/6} = l_P \left(\frac{48M^2}{m_P^2}\right)^{1/6}$$

태양 질량 블랙홀 ($M = 2 \times 10^{30}\,\text{kg}$, $m_P = 2.18 \times 10^{-8}\,\text{kg}$):

$$r_{\rm QG} \sim l_P \times \left(\frac{M}{m_P}\right)^{1/3} \approx 1.6 \times 10^{-35} \times 10^{12.6} \approx 6 \times 10^{-23}\,\text{m}$$

훨씬 핵 반지름 $\sim 10^{-15}\,\text{m}$ 보다 작다 — 거시적 물리 실험으로 접근 불가. $\square$

### 4단계: 호킹 복사 — GR + 양자역학의 첫 결과

블랙홀 사건의 지평선 근처 곡선 시공간에서 양자장 이론을 적용하면, 진공 요동에서 입자-반입자 쌍이 생성될 때 한 쪽이 지평선 안으로 떨어지고 나머지가 탈출하는 **호킹 복사**가 발생한다(호킹 1974).

호킹 온도:

$$\boxed{T_H = \frac{\hbar c^3}{8\pi G M k_B}}$$

증발 시간 (에너지 손실 $\propto T_H^4 \times 4\pi r_s^2$):

$$\tau_{\rm evap} \sim \frac{5120\pi G^2 M^3}{\hbar c^4}$$

태양 질량 블랙홀: $\tau_{\rm evap} \approx 2 \times 10^{74}\,\text{yr}$ (우주 나이 $\approx 1.4 \times 10^{10}\,\text{yr}$ 보다 $10^{64}$ 배 길다). 원시 블랙홀($M \sim 10^{11}\,\text{kg}$): 지금 막 증발 완료 중.

호킹 복사가 열 복사(혼합 상태)이면, 순수 양자 상태에서 시작한 블랙홀이 증발 후 순수 상태를 잃는다 → **정보 역설.** 이것은 유니타리성(unitarity)을 요구하는 양자역학과 GR 의 첫 번째 직접 충돌이다. $\square$

### 5단계: GR 과 양자역학의 비양립성 — 재규격화 불가능성

GR 을 양자장 이론으로 취급하면(중력자 = 스핀-2 보존 보손) **재규격화 불가능(non-renormalizable)**이다.

이유: GR 의 결합 상수 $G$ 는 차원이 있다 ($[G] = L^2/M$ in natural units). 섭동론에서 루프 계산마다 새로운 역발산 항이 나타나고, 이를 없애려면 무한히 많은 상수를 측정해야 한다 — 예측력 소멸.

더 정확히: 낮은 에너지 유효 장 이론(EFT)으로서 GR 은 플랑크 스케일 **아래**에서는 잘 정의된 양자 이론이다. 플랑크 스케일 **이상**에서는 새로운 자유도가 필요하다. $\square$

### 6단계: 뉴턴-GR-양자중력의 위계

$$\underbrace{\text{뉴턴 중력}}_{\substack{v \ll c \\ \Phi \ll c^2}} \xrightarrow{v \to c \text{ 또는 } \Phi \to c^2} \underbrace{\text{일반상대론}}_{\substack{l \gg l_P \\ E \ll E_P}} \xrightarrow{l \to l_P \text{ 또는 } E \to E_P} \underbrace{\text{양자중력}}_{\text{미완성}}$$

이 위계는 에너지/곡률/시공간 스케일의 위계이며, 각 단계는 이전 단계의 **정칙 확장(regular extension)**이다. GR 은 뉴턴의 정칙 확장이고, 양자중력은 GR 의 정칙 확장이어야 한다 — 어떤 형태인지는 미해결. $\square$

---

## 🧪 실험·관측 증거

**특이점 증거 (간접):**
- EHT의 M87* 이미지: 사건의 지평선 내부 구조는 접근 불가 — 특이점을 직접 볼 수 없다.
- 중력파 링다운: 병합 직후 준정규 모드가 고전 커 블랙홀과 일치 — 지평선 밖까지는 GR 성립 확인.

**호킹 복사 유사 효과:**
- 언루(Unruh) 효과: 가속 관측자가 느끼는 열 온도. 실험실에서 직접 측정은 아직 불가.
- 음향 블랙홀(dumb hole): Steinhauer(2016)가 초냉각 원자 기체로 음향 블랙홀을 만들어 호킹 복사 유사 열 상관함수 측정.

**플랑크 스케일 탐색:**
- LHC 에너지 $\sim 10\,\text{TeV}$ vs 플랑크 에너지 $\sim 10^{16}\,\text{TeV}$ — 12자릿수 차이. 초중력, 여분 차원 없이 현재로선 플랑크 스케일 직접 접근 불가.
- 로렌츠 불변성 검증: 감마선 폭발 천문학(Fermi 위성)으로 서로 다른 에너지 광자의 도착 시간 차이 측정 → 플랑크 스케일 로렌츠 위반에 대한 제약 $E_{\rm QG} > 10^{19}\,\text{GeV}$ (플랑크 에너지보다 크거나 같음).

**우주론적 특이점:**
- CMB 관측: 우주 나이 $38\text{만 년}$ 이후의 기록. 플랑크 시간(빅뱅 직후)에 대한 직접 증거는 없다.
- 인플레이션 중력파(B 모드): BICEP/Keck이 탐색 중 — 검출되면 초기 우주 양자 요동의 직접 증거.

---

## 🔬 경계

**특이점에서의 완전한 붕괴:** 모든 알려진 물리 법칙이 적용 불가. 이것은 "GR 의 실패"가 아니라 "고전 이론의 한계" — 고전 전기역학도 점전하에서 발산한다(재규격화로 해결됨).

**정보 역설의 미해결:** 블랙홀 증발 후 정보는 어디 가는가? 호킹 복사가 열적(무정보)이라면 유니타리성 위반 — 양자역학의 근본 원리와 충돌. 현재 가장 유망한 해결 방향: 쪽 복사(Page curve)가 호킹 복사에 실려 있다(섬 공식, Penington 2020; Almheiri 2020).

**우주상수 문제:** GR + 양자장 이론에서 진공 에너지가 우주상수를 $\sim 10^{120}$ 배 과예측한다. 이것이 미해결 문제 중 하나다.

**측정 가능한 새 물리의 기대:** 원시 블랙홀이 현재 증발하고 있다면, 그 마지막 단계($M \sim m_P$)에서 양자중력 효과가 관측 가능할 수 있다. 감마선 하늘 탐색 결과는 아직 없다.

---

## 🧬 횡단 원리

**최소작용의 재등장과 그 한계:** GR 은 아인슈타인-힐베르트 작용의 변분에서 나온다. 양자중력에서는 이 작용의 **경로 적분**이 시공간 그 자체를 양자화한다 — 루프 양자중력, 끈 이론 모두 이 변분 원리를 확장하려는 시도다. 최소작용은 L0 에서 L4 를 거쳐 L5 에서도 재등장할 것이다.

**대칭의 역할:** GR 의 일반 공변성(general covariance)은 활성 diff-invariance로서, 배경 시공간이 없음을 의미한다. 양자중력은 이 대칭을 양자화된 시공간에서 어떻게 다룰 것인가? 끈 이론: 대칭을 더 큰 집합(초대칭)으로 확장. LQG: 배경 독립성을 유지. 이 선택이 이론의 구조를 결정한다.

**대응원리의 연장:** 양자중력은 플랑크 스케일 아래에서 GR 로 환원되어야 한다(대응원리). 이것이 양자중력 이론에 대한 가장 강력한 제약 중 하나다.

---

## 🪜 창발

- **quantum-gravity-distilled (L5):** 루프 양자중력(LQG), 끈 이론, 인과 동역학적 삼각분할 — 시공간 자체의 양자화.
- **holographic-principle (L5):** AdS/CFT 대응 — 중력(AdS $d+1$차원)이 경계의 CFT($d$차원)와 동치. 특이점이 경계 이론에서 어떻게 나타나는지.
- **string-theory (L5):** 초끈 이론에서 GR 은 저에너지 유효 이론으로 등장. 특이점은 이론의 유효성이 끊기는 지점.
- **least-action-everywhere (L6):** GR 의 아인슈타인-힐베르트 작용이 양자중력의 경로 적분으로 확장된다 — 변분원리가 가장 깊은 레이어에서 재등장.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 현재 상태 |
|------|-----------|-----------|
| 특이점 (펜로즈 정리) | 이론적 증명 (NEC + 트랩 표면) | ✅ 수학적으로 확립 |
| 호킹 온도 $T_H = \hbar c^3/(8\pi GMk_B)$ | 직접 관측 불가 (너무 낮음) | ✅ 이론, 음향 유사 검증 |
| 호킹 복사 정보 보존 (Page curve) | 이론 (섬 공식) | ⚠️ 부분 이론 진전 |
| 플랑크 스케일 로렌츠 위반 없음 | 감마선 폭발 도착 시간 | ✅ Fermi 위성 $E_{QG} > E_P$ |
| LHC 에서 양자중력 신호 없음 | LHC 실험 | ✅ 현재까지 없음 |
| 원시 블랙홀 $M \sim m_P$ 증발 신호 | 감마선 탐색 | ❌ 미검출 |
| CMB B 모드 (인플레이션 중력파) | BICEP/Keck | ⚠️ 상한값만 있음 |
| 양자중력 이론 | 완성된 이론 | ❌ 미완성 |

---

## 🤔 다음 질문

- GR 의 한계를 넘어서는 이론들은 어떤 구조를 가지는가? → quantum-gravity-distilled (L5)
- 홀로그래피 원리는 시공간과 정보를 어떻게 연결하는가? → holographic-principle-distilled (L5)
- 변분원리는 가장 큰 스케일에서 어떻게 재등장하는가? → least-action-everywhere (L6)
- 지금까지 배운 GR 을 수치로 어떻게 종합하는가? → [측지선 수치 적분 (Ch7-01)](../ch7-synthesis-computation/01-geodesic-integration.md)

---

## 🧮 수치 실험

### 실험 1: 호킹 온도와 블랙홀 증발 — 플랑크 스케일 접근

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint

# ── 물리 상수
hbar = 1.0545718e-34    # J·s
c    = 2.99792458e8     # m/s
G    = 6.67430e-11      # m³/(kg·s²)
k_B  = 1.380649e-23     # J/K
M_sun = 1.989e30        # kg

# ── 플랑크 단위
m_P  = np.sqrt(hbar * c / G)
l_P  = np.sqrt(hbar * G / c**3)
t_P  = np.sqrt(hbar * G / c**5)
T_P  = m_P * c**2 / k_B
E_P  = m_P * c**2

print("=== 플랑크 단위 ===")
print(f"플랑크 질량 m_P = {m_P:.3e} kg = {m_P*c**2/1.6e-13:.3e} GeV/c²")
print(f"플랑크 길이 l_P = {l_P:.3e} m")
print(f"플랑크 시간 t_P = {t_P:.3e} s")
print(f"플랑크 온도 T_P = {T_P:.3e} K")

# ── 호킹 온도
def hawking_temp(M):
    """블랙홀 질량 M [kg] → 호킹 온도 [K]"""
    return hbar * c**3 / (8 * np.pi * G * M * k_B)

# ── 증발 시간 (Stefan-Boltzmann 복사)
# dM/dt = -ħ c⁴ / (15360 π G² M²) × (1/2)... 정확히는:
# dE/dt = -L = -σ T_H⁴ × A = -(π² k_B⁴)/(60 ħ³ c²) × T_H⁴ × 4π r_s²
# 단순화: dM/dt = -α/(M²), α = ħc⁴/(15360π G²)
alpha = hbar * c**4 / (15360 * np.pi * G**2)

def evap_time(M_init):
    """증발 시간 [yr]"""
    return 5120 * np.pi * G**2 * M_init**3 / (hbar * c**4) / (365.25 * 24 * 3600)

# ── 여러 질량의 블랙홀 특성
masses = {
    '원시 BH (LHC 에너지 스케일)': 1e-23,  # kg
    '원시 BH (지금 증발중)': 1e11,          # kg (약 10^11 kg, T_H~1e11 K)
    '소행성 질량': 1e14,                    # kg
    '태양 질량': M_sun,
    '초대질량 (M87*)': 6.5e9 * M_sun,
}

print("\n=== 블랙홀 특성 ===")
print(f"{'질량 [kg]':>18} | {'T_H [K]':>14} | {'r_s [m]':>14} | {'증발 시간':>20}")
print("-" * 75)
yr_s = 365.25 * 24 * 3600

for name, M in masses.items():
    T_H = hawking_temp(M)
    r_s = 2 * G * M / c**2
    t_evap = evap_time(M)
    if t_evap < 1e-30:
        t_str = f"{t_evap*yr_s:.2e} s"
    elif t_evap < 1:
        t_str = f"{t_evap*yr_s:.2e} s"
    else:
        t_str = f"{t_evap:.2e} yr"
    print(f"  {M:>15.2e}  | {T_H:>14.3e} | {r_s:>14.3e} | {t_str:>20}")

# ── 증발 과정 시뮬레이션
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# 1. 호킹 온도 vs 질량
ax = axes[0]
M_range = np.logspace(np.log10(m_P * 1e2), np.log10(1e20), 500)
T_H_range = hawking_temp(M_range)

ax.loglog(M_range / m_P, T_H_range / T_P, 'b-', linewidth=2.5)
ax.axhline(1.0, color='red', linestyle='--', linewidth=2,
           label='$T_P$ (플랑크 온도 — GR 붕괴 경계)')
ax.axvline(1.0, color='red', linestyle=':', linewidth=2,
           label='$m_P$ (플랑크 질량)')
ax.set_xlabel('$M/m_P$', fontsize=12)
ax.set_ylabel('$T_H/T_P$', fontsize=12)
ax.set_title('호킹 온도 $T_H \\propto 1/M$\n($M \\to m_P$에서 $T_H \\to T_P$ — 양자중력 경계)', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# 2. 증발 시간 vs 초기 질량
ax2 = axes[1]
M_evap = np.logspace(np.log10(m_P), np.log10(1e15), 300)
t_evap_yr = np.array([evap_time(M) for M in M_evap])
t_evap_sec = t_evap_yr * yr_s

ax2.loglog(M_evap / m_P, t_evap_yr, 'g-', linewidth=2.5)
ax2.axhline(1.38e10, color='orange', linestyle='--', linewidth=1.5,
            label='우주 나이 $\\approx 1.38\\times10^{10}$ yr')
ax2.axvline(1.0, color='red', linestyle=':', linewidth=1.5, label='$m_P$')

# 현재 증발 완료되는 원시 BH 질량 표시
idx = np.argmin(np.abs(t_evap_yr - 1.38e10))
M_now = M_evap[idx]
ax2.scatter([M_now/m_P], [1.38e10], color='red', s=100, zorder=5,
            label=f'지금 증발 중: $M\\approx{M_now:.1e}$ kg')
ax2.set_xlabel('초기 질량 $M_0/m_P$', fontsize=12)
ax2.set_ylabel('증발 시간 [yr]', fontsize=12)
ax2.set_title('블랙홀 증발 시간 $\\tau \\propto M^3$', fontsize=11)
ax2.legend(fontsize=8)
ax2.grid(True, alpha=0.3)

# 3. 블랙홀 질량 진화 M(t) — 원시 BH
ax3 = axes[2]
# dM/dt = -α/M² → M³ dM = -α dt → M(t) = (M₀³ - 3αt)^(1/3)
M0_pbh = 1e11  # kg (지금 막 증발 중인 원시 BH 스케일)
t_evap_pbh = evap_time(M0_pbh) * yr_s  # 초
t_arr = np.linspace(0, t_evap_pbh * 0.9999, 1000)
M_arr = (M0_pbh**3 - 3 * alpha * t_arr)**(1/3)
M_arr = np.where(M_arr > m_P, M_arr, m_P)  # M_P 에서 절단

ax3.semilogy(t_arr / yr_s, M_arr / m_P, 'b-', linewidth=2.5)
ax3.axhline(1.0, color='red', linestyle='--', linewidth=2, label='플랑크 질량 $m_P$ (QG 경계)')
ax3.set_xlabel('시간 [yr]', fontsize=12)
ax3.set_ylabel('$M/m_P$', fontsize=12)
ax3.set_title(f'원시 블랙홀 ($M_0={M0_pbh:.0e}\\,\\text{{kg}}$) 증발\n($t\\to t_{{\\rm evap}}$에서 $M\\to m_P$ — GR 실패)', fontsize=10)
ax3.legend(fontsize=10)
ax3.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('hawking_evaporation.png', dpi=150, bbox_inches='tight')
plt.show()
print("\n그림 저장 완료: hawking_evaporation.png")
```

### 실험 2: 플랑크 스케일과 GR 적용 범위 지도

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

fig, ax = plt.subplots(figsize=(12, 8))

# x축: 에너지 [GeV], y축: 길이 스케일 [m]
# 로그-로그 스케일

# 플랑크 상수 조합
E_P_GeV = 1.22e19  # GeV
l_P_m   = 1.616e-35  # m

# 주요 스케일 표시
scales = {
    '원자 (1 Å)':              (1e-10, 1e-9),
    '핵 (1 fm)':               (1e-15, 1e3),
    '쿼크/전자 (<10⁻¹⁸ m)':   (1e-18, 1e6),
    'LHC (13 TeV)':            (1e-20, 1.3e4),
    '플랑크 스케일':           (l_P_m, E_P_GeV),
    'GPS 위성 ($\\sim$ km)':   (2e7, 1e-9),
    '태양 ($r_s=3$ km)':      (3e3, 1e-9),
    'M87* ($r_s\\sim 10^{10}$ m)': (1e10, 1e-30),
    '빅뱅 ($t_P$ 이전)':      (l_P_m * 0.1, E_P_GeV * 10),
}

# 영역 색칠
# GR 유효 영역: l >> l_P
ax.fill_between([l_P_m*10, 1e15], [1e-50, 1e-50], [E_P_GeV*1e-3, E_P_GeV*1e-3],
                alpha=0.1, color='blue', label='GR 유효 영역')
# 양자장 이론 유효 영역: E << E_P
ax.fill_between([1e-20, l_P_m*10], [100, 100], [E_P_GeV, E_P_GeV],
                alpha=0.1, color='green', label='양자장 이론 영역')
# 양자중력 필요 영역
ax.fill_between([1e-40, l_P_m*5], [E_P_GeV*0.1, E_P_GeV*0.1],
                [E_P_GeV*100, E_P_GeV*100],
                alpha=0.2, color='red', label='양자중력 필요')

# 플랑크 스케일 선
ax.axvline(l_P_m, color='red', linewidth=3, linestyle='--', alpha=0.7,
           label=f'플랑크 길이 $l_P = {l_P_m:.1e}$ m')
ax.axhline(E_P_GeV, color='darkred', linewidth=3, linestyle=':', alpha=0.7,
           label=f'플랑크 에너지 $E_P = {E_P_GeV:.1e}$ GeV')

# 물리 현상들 점 표시
points = {
    'LHC (13 TeV)':           (1.5e-20, 1.3e4),
    '수소 원자':               (5e-11,  2e-9),
    '양성자 (1 fm)':           (8e-16,  9.4e2),
    'Gravity Probe B\n(지구 궤도)': (7e6, 1e-24),
    '태양 슈바르츠실트': (2.9e3, 1e-30),
    '플랑크 점':               (l_P_m, E_P_GeV),
}
colors_pt = ['orange', 'cyan', 'lime', 'magenta', 'gold', 'red']
for (name, (l, E)), col in zip(points.items(), colors_pt):
    ax.scatter([l], [E], s=120, color=col, zorder=5)
    offset_x = l * 2
    offset_y = E * 2
    ax.annotate(name, (l, E), xytext=(offset_x, offset_y),
                fontsize=8, color=col,
                arrowprops=dict(arrowstyle='->', color=col, lw=0.8))

ax.set_xscale('log')
ax.set_yscale('log')
ax.set_xlabel('길이 스케일 [m]', fontsize=13)
ax.set_ylabel('에너지 스케일 [GeV]', fontsize=13)
ax.set_title('GR, 양자장 이론, 양자중력의 적용 영역\n(플랑크 스케일이 경계)', fontsize=12)
ax.set_xlim(1e-40, 1e15)
ax.set_ylim(1e-30, 1e30)
ax.legend(fontsize=9, loc='lower left')
ax.grid(True, alpha=0.2)

# 텍스트 영역 레이블
ax.text(1e-5, 1e-20, 'GR\n(고전 중력)', fontsize=14, color='blue', alpha=0.6,
        ha='center')
ax.text(1e-18, 1e8, 'QFT\n(표준 모형)', fontsize=14, color='green', alpha=0.6,
        ha='center')
ax.text(1e-37, 1e22, '양자\n중력\n영역', fontsize=12, color='red', alpha=0.7,
        ha='center')

plt.tight_layout()
plt.savefig('planck_scale_map.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: planck_scale_map.png")
```

---

## 📚 연습문제

**문제 1 (기초):** 플랑크 질량 $m_P = \sqrt{\hbar c/G}$, 플랑크 길이 $l_P = \sqrt{\hbar G/c^3}$, 플랑크 시간 $t_P = \sqrt{\hbar G/c^5}$ 를 차원 분석으로 유도하라. 이 조합이 유일한 이유는 무엇인가?

<details>
<summary>해설</summary>

양자중력 영역에서 관련 상수: $\hbar$ ($[\text{J·s}] = ML^2T^{-1}$), $G$ ($[m^3 kg^{-1} s^{-2}] = M^{-1}L^3T^{-2}$), $c$ ($[m/s] = LT^{-1}$).

질량 차원의 결합: $m_P = \hbar^a G^b c^d$ 에서 $M = (ML^2T^{-1})^a (M^{-1}L^3T^{-2})^b (LT^{-1})^d$

질량: $1 = a - b$
길이: $0 = 2a + 3b + d$
시간: $0 = -a - 2b - d$

연립: $a = 1/2$, $b = -1/2$, $d = 1/2$. 따라서 $m_P = \sqrt{\hbar c/G}$ $\square$

마찬가지로: $l_P = \sqrt{\hbar G/c^3}$, $t_P = \sqrt{\hbar G/c^5}$ — 이 조합들이 유일한 이유는 $\hbar, G, c$ 세 상수가 독립적인 차원($\hbar$: 양자, $G$: 중력, $c$: 상대론)을 가지므로 각 차원(질량·길이·시간)에 대해 유일한 조합이 결정되기 때문이다. $\square$

</details>

**문제 2 (심화):** 레이쇼두리(Raychaudhuri) 방정식을 이용해 NEC 와 $\theta_0 < 0$ 를 가정하면 유한 어파인 파라미터 내에서 $\theta \to -\infty$ 임을 증명하라. 이것이 왜 측지선 불완전성(특이점)을 의미하는지 설명하라.

<details>
<summary>해설</summary>

빛꼴 측지선의 레이쇼두리 방정식(회전 없음, $\omega = 0$):

$$\frac{d\theta}{d\lambda} = -\frac{1}{2}\theta^2 - \sigma_{\mu\nu}\sigma^{\mu\nu} - R_{\mu\nu}k^\mu k^\nu$$

NEC: $R_{\mu\nu}k^\mu k^\nu = 8\pi G T_{\mu\nu}k^\mu k^\nu \geq 0$, shear $\sigma^2 \geq 0$.

따라서:

$$\frac{d\theta}{d\lambda} \leq -\frac{\theta^2}{2}$$

$f(\lambda) = 1/\theta(\lambda)$ 로 치환하면: $\frac{df}{d\lambda} = -\frac{1}{\theta^2}\frac{d\theta}{d\lambda} \geq \frac{1}{2}$.

적분: $f(\lambda) \geq f(0) + \frac{\lambda}{2} = \frac{1}{\theta_0} + \frac{\lambda}{2}$

$\theta_0 < 0$ 이면 $1/\theta_0 < 0$. $f(\lambda) \to 0$ 이 되는 $\lambda_{\rm max}$:

$$\lambda_{\rm max} \leq -\frac{2}{\theta_0} > 0$$

$f \to 0^-$ ($\lambda \to \lambda_{\rm max}^-$) 이면 $\theta \to -\infty$.

**측지선 불완전성 의미:** $\theta \to -\infty$ 는 무한히 많은 이웃 측지선이 한 점(초점)에 집중됨을 뜻한다. 이 초점 이후 측지선은 최단 측지선이 아니게 되고(켤레점 쌍), 전역 쌍곡성 가정과 결합하면 이 측지선이 미래로 연장되지 못한다 — 즉 측지선 불완전성, 특이점. $\square$

</details>

**문제 3 (논문 비평):** Hawking(1974) "Black hole explosions?" (*Nature* **248**, 30)은 블랙홀이 흑체 복사를 방출한다고 주장했다. 이 주장의 도출에서 **반평탄 시공간 근사(semiclassical approximation)**가 무엇인지 설명하고, 이 근사가 언제 실패하는지(플랑크 스케일 접근), 그리고 이것이 완전한 양자중력 이론 없이도 호킹 온도가 **신뢰할 수 있는** 예측인 이유를 논하라.

<details>
<summary>해설</summary>

**반평탄 시공간 근사:** 시공간 계량 $g_{\mu\nu}$ 는 **고전적으로** 고정된 커 (또는 슈바르츠실트) 블랙홀 배경으로 취급하고, 그 위에서 양자 스칼라/페르미온 장을 양자화한다. 즉 중력 자체는 양자화하지 않는다($G\hbar$ 항 무시). 이것이 "반평탄(semiclassical)" 의 의미.

이 근사에서 Bogoliubov 변환으로 인-모드와 아웃-모드 사이의 보고류보프 계수를 계산하면, 아웃-모드의 평균 입자 수가 온도 $T_H = \hbar c^3/(8\pi GMk_B)$ 의 플랑크 분포를 따름이 나온다.

**근사의 실패 시점:** 블랙홀 질량 $M \to m_P$ 에서 호킹 온도 $T_H \to T_P$. 이때 시공간 자체의 양자 요동이 기대값과 비슷해진다 — 배경 시공간을 고전적으로 고정한다는 가정이 파괴된다. 또한 최후 증발 단계에서 방출 에너지가 블랙홀 질량과 비슷해져 역반응(back-reaction)이 무시할 수 없다.

**신뢰 이유:** $M \gg m_P$ 에서 $T_H$ 는 반평탄 근사가 완벽히 성립하는 영역의 예측이다. 호킹 복사의 열 스펙트럼은 QFT의 켤레 입자 생성과 보고류보프 변환이라는 **이미 잘 검증된** 수학적 구조에서 나온다. 구체적 검증: 언루 효과(가속 관측자의 열 복사)가 동일한 수학 구조를 가지며, 음향 블랙홀(Steinhauer 2016)에서 유사 호킹 복사가 실험적으로 관측되었다. 따라서 $M \gg m_P$ 에서 $T_H$ 는 양자중력 이론이 완성되지 않아도 신뢰할 수 있다 — 플랑크 스케일 접근 시에만 불확실성이 커진다.

</details>

---

🧩 **Principle** — GR 은 아인슈타인-힐베르트 작용의 변분에서 나오는 완전히 자기일관된 고전 장 이론이지만, 트랩 표면 + NEC → 특이점(펜로즈 정리)이라는 자기 붕괴를 예고하며, $l \sim l_P$ 에서 양자 요동이 고전 시공간 가정을 파괴한다.
🔬 **Boundary** — 특이점에서 곡률이 발산해 GR 의 예측력이 소멸하고($K \to \infty$, 재규격화 불가능), 플랑크 에너지 $E_P \approx 1.22 \times 10^{19}\,\text{GeV}$ 에서 양자중력이 요구된다.
🪜 **Emergence** — 루프 양자중력, 끈 이론, 홀로그래피(AdS/CFT), ER=EPR 이 위 레이어(quantum-gravity L5, holographic-principle L5)에서 GR 을 확장하고, 변분원리가 가장 깊은 레이어(least-action L6)에서 재등장한다.

---

<div align="center">

[◀ 이전: 웜홀과 시간여행](./04-wormholes-time-travel.md) · [🏠 README](../README.md) · [다음: 측지선 수치 적분 ▶](../ch7-synthesis-computation/01-geodesic-integration.md)

</div>

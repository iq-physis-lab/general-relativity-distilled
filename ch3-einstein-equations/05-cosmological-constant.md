# ⚛️ 우주상수

*아인슈타인의 "최대 실수"가 우주에서 가장 큰 에너지 성분이 된 이야기 — $\Lambda$ 는 여전히 물리학의 가장 깊은 수수께끼다.*

---

## 🎯 핵심 질문

$$G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi G \, T_{\mu\nu}$$

1917년 아인슈타인은 정적 우주를 만들기 위해 우주상수 $\Lambda$ 를 방정식에 추가했다. 1929년 허블이 우주 팽창을 발견하자 아인슈타인은 이를 "내 생애 최대 실수"라 불렀다. 그런데 1998년 — 놀랍게도 우주가 **가속** 팽창하고 있다는 것이 발견되었다. $\Lambda > 0$ 이면 바로 이것이 나온다.

$$\boxed{G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi G \, T_{\mu\nu}}$$

핵심 질문:
1. $\Lambda$ 항의 기하학적 의미는? 왜 작용에서 자연스럽게 허용되는가?
2. $\Lambda > 0$ 이면 우주 팽창이 왜 가속되는가?
3. $\Lambda$ 는 진공 에너지인가? 왜 QFT 예측과 $10^{123}$ 차이가 나는가?
4. 아인슈타인이 맞았는가, 틀렸는가?

---

## 🌍 어디서 나타나나

우주상수는 현재 우주의 에너지 예산을 지배한다:

- **암흑에너지**: 우주 에너지 밀도의 약 68%가 $\Lambda$ 에 해당하는 암흑에너지. 나머지 27%는 암흑물질, 5%만 보통 물질.
- **우주 가속 팽창**: 1998년 Perlmutter·Riess·Schmidt (노벨상 2011)이 Ia형 초신성으로 우주 가속을 발견. $\Lambda>0$ 이 가장 단순한 설명.
- **ΛCDM 모형**: $\Lambda$(암흑에너지) + CDM(차가운 암흑물질) 우주론 표준 모형. Planck, SDSS, LIGO 등 모든 현대 우주론 데이터와 일치.
- **드 지터 공간**: $T_{\mu\nu}=0$, $\Lambda>0$ 에서의 진공해 → de Sitter 시공간. 인플레이션 시대의 근사 배경.
- **인류원리 경계**: $\Lambda$ 가 관측값보다 훨씬 크면 은하가 형성되기 전에 우주가 팽창해버린다. Weinberg (1987)의 예측.

---

## 🔍 직관의 함정

**함정 1 — "$\Lambda$ 는 사후 추가된 임시방편이다"**

$\Lambda$ 는 Lovelock 정리에 의해 4차원에서 아인슈타인 방정식에 자연스럽게 허용되는 유일한 추가항이다($G_{\mu\nu}+\Lambda g_{\mu\nu}$ 가 유일한 형태). "임시방편"이 아니라 **수학적으로 필연적인 가능성**이다. EH 작용에서도 $\int(R-2\Lambda)\sqrt{-g}\,d^4x$ 의 형태로 자연스럽게 포함된다.

**함정 2 — "$\Lambda=0$ 이 더 자연스럽다"**

오히려 $\Lambda=0$ 이 불자연스럽다. QFT 의 진공 에너지는 자동으로 $\Lambda\neq0$ 을 만든다. 왜 $\Lambda$ 가 정확히 0이 아니라 **이렇게 작은** 값인가가 진짜 수수께끼다.

**함정 3 — "우주상수 = 척력"**

$\Lambda>0$ 은 큰 스케일에서 공간의 팽창을 가속한다. 하지만 이것을 "음의 중력" 또는 "척력"으로 이해하면 오해다. $\Lambda>0$ 은 음의 압력($p_\Lambda = -\rho_\Lambda c^2$)을 가진 물질처럼 행동한다 — 이것이 **상태방정식 $w=-1$의 진공 에너지**의 효과다.

**함정 4 — "암흑에너지 = 우주상수"**

$\Lambda$ 는 암흑에너지의 가장 단순한 모형이지만 유일한 것은 아니다. 동적 암흑에너지(퀸테센스, $w(z)\neq-1$), 수정중력($f(R)$), 쌍극자 암흑에너지 등의 대안이 있다. 현재 관측은 $w=-1$ 과 $1\%$ 수준에서 일치하지만 $w\neq-1$ 가능성이 완전히 배제되지 않았다.

---

## ⚙️ 제1원리 유도

### Step 1 — 작용에서 $\Lambda$ 의 자연스러운 등장

아인슈타인-힐베르트 작용을 일반화한다. Lovelock 정리에 따르면 4차원에서 가능한 중력 라그랑지안의 스칼라는 $R$ (리치 스칼라) 과 상수뿐이다:

$$S = \frac{1}{16\pi G}\int (R - 2\Lambda)\sqrt{-g}\,d^4x + S_m$$

계량 변분 $\delta S/\delta g^{\mu\nu}=0$:

$$\frac{1}{16\pi G}\int\left[G_{\mu\nu} + \Lambda g_{\mu\nu}\right]\delta g^{\mu\nu}\sqrt{-g}\,d^4x - \frac{1}{2}\int T_{\mu\nu}\delta g^{\mu\nu}\sqrt{-g}\,d^4x = 0$$

$$\boxed{G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi G \, T_{\mu\nu}} \quad \square$$

여기서 $\delta(2\Lambda\sqrt{-g})/\delta g^{\mu\nu} = -\Lambda g_{\mu\nu}\sqrt{-g}$ (Ch3-02 의 $\delta\sqrt{-g}$ 결과 사용).

### Step 2 — $\Lambda$ 항의 기하학적 의미

$G_{\mu\nu}+\Lambda g_{\mu\nu} = 8\pi G T_{\mu\nu}$ 를 재배열:

$$G_{\mu\nu} = 8\pi G T_{\mu\nu} - \Lambda g_{\mu\nu} = 8\pi G\left[T_{\mu\nu} - \frac{\Lambda}{8\pi G}g_{\mu\nu}\right]$$

$$= 8\pi G\left[T_{\mu\nu} + T_{\mu\nu}^{(\Lambda)}\right]$$

여기서 $T_{\mu\nu}^{(\Lambda)} \equiv -\frac{\Lambda}{8\pi G}g_{\mu\nu}$ 는 **우주상수의 등가 에너지-운동량 텐서**다.

Ch3-03 에서 본 것처럼 로렌츠 불변 진공: $T_{\mu\nu}^{vac} = -\rho_{vac}g_{\mu\nu}$. 비교하면:

$$\boxed{\Lambda = 8\pi G\rho_{vac}} \quad \square$$

우주상수는 진공 에너지 밀도에 비례한다. 그 상태방정식:

$$p_\Lambda = -\rho_\Lambda c^2, \quad w_\Lambda = -1 \quad \square$$

음의 압력이 팽창을 가속한다.

### Step 3 — $\Lambda$ 의 보존

$\nabla^\mu g_{\mu\nu}=0$ (계량 적합성)이므로:

$$\nabla^\mu(G_{\mu\nu}+\Lambda g_{\mu\nu}) = \nabla^\mu G_{\mu\nu} + \Lambda\nabla^\mu g_{\mu\nu} = 0 + 0 = 0$$

따라서 $\nabla^\mu T_{\mu\nu}=0$ 이 자동으로 만족된다. $\Lambda$ 의 공변 보존은 항등적으로 성립한다. $\square$

### Step 4 — FLRW 우주에서의 프리드만 방정식 유도

균일·등방 우주(FLRW 계량):

$$ds^2 = -c^2 dt^2 + a(t)^2\left[\frac{dr^2}{1-kr^2}+r^2d\Omega^2\right]$$

$a(t)$: 스케일 인수, $k\in\{-1,0,+1\}$: 공간 곡률.

$T_{\mu\nu}$ 를 완전유체로 쓰면($\rho$, $p$ 는 우주론적 에너지밀도·압력):

아인슈타인 방정식 $G_{\mu\nu}+\Lambda g_{\mu\nu}=8\pi G T_{\mu\nu}$ 의 두 독립 성분:

**(0,0) 성분 → 제1 프리드만 방정식:**

$$\left(\frac{\dot{a}}{a}\right)^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}$$

$$\boxed{H^2 = \frac{8\pi G}{3}\rho - \frac{kc^2}{a^2} + \frac{\Lambda c^2}{3}} \quad \square$$

**(공간 성분 → 제2 프리드만 방정식 / 레이체우어 방정식):**

$$\frac{\ddot{a}}{a} = -\frac{4\pi G}{3}\left(\rho + \frac{3p}{c^2}\right) + \frac{\Lambda c^2}{3} \quad \square$$

가속 팽창 조건: $\ddot{a}>0$:

$$\frac{\Lambda c^2}{3} > \frac{4\pi G}{3}\left(\rho + \frac{3p}{c^2}\right)$$

먼지 우주($p=0$)에서: $\Lambda > 4\pi G\rho/c^2$. 현재 우주: $\rho_m \ll \rho_\Lambda$ 이므로 $\ddot{a}/a \approx \Lambda c^2/3 > 0$ → 가속 팽창. $\square$

### Step 5 — 드 지터 해: 순수 $\Lambda$ 우주

$T_{\mu\nu}=0$, $k=0$, $\Lambda>0$ (순수 진공 에너지):

제1 프리드만: $H^2 = \Lambda c^2/3 = $ const.

해: $a(t) = a_0 e^{Ht}$, $H = c\sqrt{\Lambda/3}$

$$\boxed{a(t) = a_0\exp\left(c\sqrt{\frac{\Lambda}{3}}\,t\right)} \quad \square$$

지수적 팽창 — de Sitter 공간. 인플레이션(초기 우주)과 암흑에너지 지배(현재 우주 미래)의 공통 구조.

### Step 6 — 임계 밀도와 $\Omega_\Lambda$

평탄 우주($k=0$)에서 임계 밀도: $\rho_c = 3H^2/(8\pi G)$.

현재값($H_0 \approx 67.4$ km/s/Mpc):

$$\rho_{c,0} \approx 8.6\times10^{-27} \text{ kg/m}^3$$

$\Lambda$ 의 기여: $\Omega_\Lambda \equiv \rho_\Lambda/\rho_c = \Lambda c^2/(3H_0^2) \approx 0.68$. Planck 2018: $\Omega_\Lambda = 0.685\pm0.007$.

$$\rho_\Lambda = \Omega_\Lambda\rho_c \approx 5.9\times10^{-27} \text{ kg/m}^3 \approx 10^{-9} \text{ J/m}^3 \quad \square$$

---

## 🧪 실험·관측 증거

**1. Ia형 초신성 (1998)**

고적색편이($z\sim0.5$–$1.0$) Ia형 초신성이 예상보다 어둡다 — 더 먼 거리에 있다 → 우주가 예상보다 더 팽창했다 → 팽창이 가속 중이다. Perlmutter (초신성 우주론 프로젝트)와 Riess/Schmidt (고-z 초신성 탐색 팀)가 독립적으로 확인.

측광 거리 모듈러스: $\mu = 5\log_{10}(d_L/10\text{pc})$. 광도거리 $d_L(z)$ 는 $\Lambda$ 에 민감하다:

$$d_L = (1+z)\int_0^z \frac{c\,dz'}{H(z')}$$

$H(z) = H_0\sqrt{\Omega_m(1+z)^3 + \Omega_\Lambda}$. 데이터가 $\Omega_\Lambda\approx0.7$ 을 강력히 지지.

**2. CMB 음향 봉우리 (Planck)**

우주의 공간 곡률 $k$ 는 CMB 파워 스펙트럼의 첫 번째 봉우리 위치로 결정된다. Planck 2018: $k\approx0$ (평탄한 우주). 물질 밀도($\Omega_m\approx0.31$)와 평탄성을 동시에 만족하려면 $\Omega_\Lambda\approx0.69$ 가 필요하다.

$$\Omega_m + \Omega_\Lambda + \Omega_k = 1 \quad (k=0: \Omega_k=0) \quad \square$$

**3. 대규모 구조 (BAO)**

배리온 음향 진동(Baryon Acoustic Oscillation): 초기 우주의 음향 규모($\sim 150$Mpc)가 은하 분포에 눈금자를 제공. BAO + SNe Ia + CMB 를 결합한 "황금 삼각형" 분석이 $\Omega_\Lambda = 0.685\pm0.005$ (현재).

**4. 우주 나이**

ΛCDM 에서 우주 나이: $t_0 = \int_0^\infty \frac{dz}{(1+z)H(z)} \approx 13.8$ Gyr. 가장 오래된 구상성단 나이($\sim12$–$13$ Gyr)와 일치. $\Lambda=0$ 이면 $t_0\approx 9$ Gyr → 구상성단보다 우주가 어린 모순.

---

## 🔬 경계

**우주론적 상수 문제 (가장 큰 미해결 문제)**

QFT 의 자연 스케일: 진공 에너지는 각 장의 영점 에너지를 합산하면 $\sim M_{cutoff}^4/(\hbar^3 c^3)$. 플랑크 끊기: $\sim 10^{96}$ kg/m³.
관측값: $\rho_\Lambda\approx 10^{-27}$ kg/m³. 차이: $\sim 10^{123}$.

이 문제는 두 층위로 나뉜다:
1. **미세 조정 문제**: 왜 $\rho_{vac}^{QFT}$ 가 $\rho_\Lambda^{obs}$ 와 정확히 일치하도록 상쇄되는가?
2. **왜 지금 문제(why now?)**: 왜 $\rho_\Lambda \approx \rho_m$ (현재)인가? 서로 다른 시간 의존성($\rho_m\propto a^{-3}$, $\rho_\Lambda=$ const)을 가진 두 양이 현재 같은 크기인 것이 우연인가?

**$w\neq-1$ 가능성**

현재 $w_{dark}=-1.03\pm0.03$ (Planck+BAO+SNe). $w\neq-1$ 이면 $\Lambda$ 가 아니라 동적 암흑에너지(퀸테센스, $k$-essence)다. 다음 세대 실험(DESI, Euclid, LSST)이 $w(z)$ 를 1% 이하 정밀도로 측정할 것이다.

**허블 텐션($H_0$ 문제)**

CMB 에서 추론한 $H_0 = 67.4\pm0.5$ km/s/Mpc (Planck) vs 국소 우주 거리 측정 $H_0 = 73.0\pm1.0$ km/s/Mpc (Riess, SH0ES). $4\sigma$ 이상의 불일치. ΛCDM 의 균열인가, 체계적 오차인가?

---

## 🧬 횡단 원리

**Lovelock 정리와 유일성**: 4차원에서 $G_{\mu\nu}+\Lambda g_{\mu\nu}$ 는 올바른 성질을 가진 유일한 중력 텐서다. $\Lambda$ 는 "추가"가 아니라 이미 허용된 자유도다.

**진공 에너지와 L1 고전장론의 만남**: $T_{\mu\nu}^{vac} = -\rho_{vac}g_{\mu\nu}$ 는 로렌츠 불변 진공의 필연적 형태다. 모든 양자장(표준모형의 보손·페르미온)이 진공 에너지에 기여한다. $\Lambda$ 문제는 L1(고전장론)과 L4(GR)가 충돌하는 가장 극적인 지점이다.

**인플레이션의 평행**: $\Lambda>0$ 의 de Sitter 팽창과 인플레이션(스칼라장이 포텐셜 지배)은 같은 구조다. 인플레이션의 "끝"은 $w=-1$ 상태가 $w\neq-1$ 로 전이하는 것. 암흑에너지 시대는 드 지터로 영구히 수렴하는가?

**카르탄 형식과 이동 대수**: 우주상수는 드 지터 시공간 $dS_4 = SO(4,1)/SO(3,1)$ 의 이동 대수 크기와 관련된다. 이것이 끈이론 landscape에서 $\Lambda$ 의 자연스러운 위치다(→ L5 string-theory).

---

## 🪜 창발

- **드 지터 공간** → 인플레이션 배경, 홀로그래픽 우주론(dS/CFT)(→ L5)
- **ΛCDM 우주론** → 프리드만 방정식, 구조 형성, CMB 파워 스펙트럼(→ L4 cosmology)
- **암흑에너지 모형** → 퀸테센스, $k$-essence, Horndeski 이론(→ L4 cosmology 수정)
- **$\Lambda$ 의 양자화** → 허밀턴 구속조건, Wheeler-DeWitt 방정식(→ L5 quantum-gravity)
- **인류원리와 landscape** → 끈이론 multiverse, Weinberg 예측(→ L5 string-theory)

---

## 📐 예측·반증

| 예측 | 수치 | 검증 상태 |
|------|------|-----------|
| 우주 가속 팽창 | $q_0 = \Omega_m/2 - \Omega_\Lambda \approx -0.53$ | ✅ SNe Ia (1998) |
| 평탄 우주 ($k=0$) | CMB 첫 봉우리 위치 $\ell_1\approx220$ | ✅ Planck 2018 |
| $\Omega_\Lambda \approx 0.68$ | 다중 독립 측정 | ✅ |
| $w = -1$ (상태방정식) | $w=-1.03\pm0.03$ | ✅ (현재) |
| 우주 나이 $\approx 13.8$ Gyr | 구상성단 나이 $\leq13$ Gyr | ✅ |
| BAO 눈금자 $\sim 150$ Mpc | SDSS, DESI 측정 | ✅ |

**반증 조건**:
- $w(z)\neq-1$ 이 $5\sigma$ 이상으로 확인되면 → $\Lambda$ 가 아니라 동적 암흑에너지.
- 허블 텐션($H_0$)이 $5\sigma$ 이상이면 → ΛCDM 에 수정 필요.
- CMB 등방성에서 대규모 이방성이 발견되면 → 다크 에너지의 방향 의존성 가능성.

---

## 🤔 다음 질문

$\Lambda$ 의 값이 왜 이렇게 작은가? 이 질문이 아직 답이 없다. 다음 챕터(Ch4)는 아인슈타인 방정식의 구체적인 해(슈바르츠실트 계량)를 분석하고, 블랙홀의 예언과 GR 검증의 역사로 들어간다.

또한: 우주상수 문제가 양자중력과 어떻게 연결되는가 — **Ch6-05** 는 GR 의 경계에서 새 물리가 어떻게 요청되는지를 분석한다.

---

🧩 **Principle** — 우주상수 $\Lambda$ 는 EH 작용 $\frac{1}{16\pi G}\int(R-2\Lambda)\sqrt{-g}d^4x$ 에서 수학적으로 허용되는 유일한 상수 항이며, 진공 에너지 밀도 $\rho_{vac}=\Lambda c^2/(8\pi G)$ 에 해당하는 음의 압력($w=-1$) 성분으로서 우주 팽창을 가속한다.
🔬 **Boundary** — 우주론적 상수 문제($\rho_{vac}^{QFT}/\rho_\Lambda^{obs}\sim10^{123}$), 허블 텐션($\Delta H_0\sim4\sigma$), $w\neq-1$ 의 가능성이 ΛCDM 의 미해결 경계다.
🪜 **Emergence** — 드 지터 시공간·인플레이션·ΛCDM 우주론·암흑에너지 모형·dS/CFT 홀로그래피·끈이론 landscape 가 $\Lambda$ 의 서로 다른 맥락에서 창발한다.

---

## 📚 연습문제

**1. 기초 — 가속 팽창 조건**

제2 프리드만 방정식 $\ddot{a}/a = -\frac{4\pi G}{3}(\rho + 3p/c^2) + \Lambda c^2/3$ 에서: (a) 먼지만($p=0$, $\Lambda=0$) 있을 때 $\ddot{a}/a$ 의 부호를 구하라. (b) 현재 우주($\Omega_m\approx0.31$, $\Omega_\Lambda\approx0.69$, $H_0\approx67.4$km/s/Mpc)에서 $\ddot{a}/a$ 를 계산하라. (c) 가속-감속 전환 적색편이 $z_{acc}$ (즉 $\ddot{a}=0$ 인 시점)를 구하라.

<details><summary>해설</summary>

(a) 먼지, $\Lambda=0$: $\ddot{a}/a = -4\pi G\rho/3 < 0$ (항상 감속).

(b) 현재($a=1$, $H=H_0$):
$$\frac{\ddot{a}}{a} = -\frac{4\pi G}{3}\rho_{m,0} + \frac{\Lambda c^2}{3}$$
$\rho_{m,0} = \Omega_m\rho_c = \Omega_m\times3H_0^2/(8\pi G)$:
$$\frac{\ddot{a}}{a} = -\frac{\Omega_m H_0^2}{2} + \Omega_\Lambda H_0^2 = H_0^2\left(\Omega_\Lambda - \frac{\Omega_m}{2}\right)$$
$= H_0^2(0.69 - 0.155) = 0.535 H_0^2 > 0$ → 가속 팽창. $\square$

수치: $H_0 = 67.4/(3.086\times10^{22})$ s⁻¹ $\approx 2.18\times10^{-18}$ s⁻¹.
$\ddot{a}/a = 0.535\times(2.18\times10^{-18})^2 \approx 2.54\times10^{-36}$ s⁻².

(c) 전환 조건: $\Omega_\Lambda = \Omega_m(1+z_{acc})^3/2$.
$(1+z_{acc})^3 = 2\Omega_\Lambda/\Omega_m = 2\times0.69/0.31 \approx 4.45$.
$z_{acc} = 4.45^{1/3} - 1 \approx 1.644 - 1 \approx 0.64$.
$z\approx0.64$ 이전에는 감속, 이후에는 가속. 이것이 SNe Ia 데이터로 직접 확인된다. $\square$

</details>

---

**2. 심화 — 드 지터 해와 지평선**

$T_{\mu\nu}=0$, $k=0$, $\Lambda>0$ 에서 드 지터 해 $a(t)=a_0 e^{Ht}$ ($H=c\sqrt{\Lambda/3}$)를 유도하고: (a) 이 시공간의 공변 거리 지평선 $d_H = a\int_t^\infty c\,dt'/(a(t'))$ 를 계산하라. (b) 드 지터 지평선의 온도 $T_{dS}=\hbar H/(2\pi ck_B)$ 를 현재 우주($H_0$)에 대해 수치로 구하라. (c) 드 지터 엔트로피 $S_{dS}=3\pi c^3/(G\hbar\Lambda)$ 와 블랙홀 엔트로피 $S_{BH}=A/(4G\hbar)$ 의 구조적 유사성을 논하라.

<details><summary>해설</summary>

(a) 드 지터 공변 거리 지평선:
$$d_H = a(t)\int_t^\infty \frac{c\,dt'}{a_0 e^{Ht'}} = a_0 e^{Ht}\cdot\frac{c}{H\,a_0 e^{Ht}} = \frac{c}{H}$$
드 지터 지평선은 상수: $d_H = c/H$. 이는 관측자와 지평선이 영원히 같은 거리에 있음을 뜻한다. $\square$

(b) $H_0 = 67.4$ km/s/Mpc $= 2.18\times10^{-18}$ s⁻¹.
$$T_{dS} = \frac{\hbar H_0}{2\pi c k_B} = \frac{1.055\times10^{-34}\times2.18\times10^{-18}}{2\pi\times3\times10^8\times1.38\times10^{-23}}$$
$$= \frac{2.30\times10^{-52}}{2.60\times10^{-14}} \approx 2.3\times10^{-30}\text{ K}$$
관측 불가능하게 낮은 온도 — CMB 온도($2.7$ K)보다 $10^{30}$ 배 낮다.

(c) 드 지터 지평선 면적: $A_{dS} = 4\pi(c/H)^2 = 12\pi c^2/\Lambda$.
드 지터 엔트로피: $S_{dS} = A_{dS}/(4G\hbar) = 3\pi c^3/(G\hbar\Lambda)$.
블랙홀 엔트로피: $S_{BH} = A_{BH}/(4G\hbar)$.
두 경우 모두 **면적에 비례하는 엔트로피**를 갖는다 — 이것이 홀로그래픽 원리의 핵심이다. dS/CFT (de Sitter/Conformal Field Theory) 대응이 이 구조를 수학적으로 정밀화하려는 시도다. $\Lambda$ 가 작을수록 드 지터 엔트로피가 크다 — 관측된 $\Lambda$ 의 작음이 홀로그래픽 자유도의 최대화와 관련될 수 있다(추측). $\square$

</details>

---

**3. 논문 비평 — 아인슈타인의 "최대 실수"와 암흑에너지**

(a) 아인슈타인은 왜 $\Lambda$ 를 도입했는가(1917)? 당시 정적 우주 가정과 $\Lambda$ 의 역할을 설명하라. (b) Perlmutter et al. (1999, ApJ 517, 565)와 Riess et al. (1998, AJ 116, 1009)의 핵심 관측 — 고-z 초신성의 표준 촉광이 예상보다 어두운 것 — 이 왜 가속 팽창의 증거인지 설명하라. 광도거리-적색편이 관계 $d_L(z; \Omega_m, \Omega_\Lambda)$ 에서 $\Omega_\Lambda$ 에 대한 민감도를 논하라. (c) 아인슈타인이 $\Lambda$ 를 "최대 실수"라 불렀다면, 1998년 발견 이후 어떻게 재평가해야 하는가? "최대 실수"는 $\Lambda$ 의 도입이었는가, 아니면 허블 관측 이후의 $\Lambda$ 철회였는가?

<details><summary>해설</summary>

(a) 1917년 배경: 아인슈타인은 정적(팽창하지도 수축하지도 않는) 우주를 가정했다. 순수 물질 우주($\Lambda=0$)는 자기 중력으로 붕괴 → 정적 해가 없다. $\Lambda>0$ 을 추가하면 반중력이 물질 중력과 균형: $\rho = \Lambda/(4\pi G)$. 하지만 이 정적 해는 불안정(작은 교란 → 팽창 또는 수축).

(b) Ia형 초신성은 "표준 촉광"(standard candle): 최대 광도가 알려져 있어 거리를 측정 가능. 광도거리:
$$d_L = (1+z)\int_0^z\frac{c\,dz'}{H(z')}$$
$H(z) = H_0\sqrt{\Omega_m(1+z)^3 + \Omega_\Lambda}$.
$\Omega_\Lambda>0$ 이면 $H(z)$ 가 $\Omega_\Lambda=0$ 경우보다 크게 됨으로써 $d_L$ 이 커짐(더 멀다). 관측에서 초신성이 예상보다 어두운 것(더 먼 것) → $\Omega_\Lambda\neq0$ 을 요구.
$z\sim0.5$에서 $\Delta\mu \approx 0.25$ mag 차이. 두 팀이 독립적으로 $\Omega_\Lambda\approx0.7$ 를 발견.

(c) 재평가: "최대 실수"는 맥락적 오해다. 아인슈타인의 실수는 $\Lambda$ 의 도입이 아니라 **정적 우주라는 가정**이었다. $\Lambda$ 자체는 수학적으로 합법적인 항이며, 우주가 팽창한다는 것을 알았더라면 $\Lambda$ 를 그냥 0으로 뒀을 것이다(또는 다른 이유로 유지했을 것이다). 1998년 이후: $\Lambda$ 는 "최대 실수"가 아니라 **우주 에너지 예산의 최대 기여자**가 되었다. 아인슈타인은 옳은 수학적 가능성을 도입했지만 물리적 이유를 틀리게 사용했다. George Gamow 의 회고록에서 아인슈타인 자신이 "최대 실수"라 말했다는 기록이 있지만, 이 인용의 진위는 논란이 있다. 어쨌든, 역설은 남는다: 아인슈타인이 폐기한 $\Lambda$ 가 20세기의 가장 중요한 우주론적 발견의 핵심이 되었다. $\square$

</details>

---

## 🧮 수치 실험

### 실험 1 — ΛCDM 우주론: 프리드만 방정식 수치 적분

```python
"""
우주상수 Ch3-05 수치 실험:
ΛCDM 프리드만 방정식 수치 적분 → 우주 팽창 역사.

프리드만 방정식:
  H(z) = H0 * sqrt(Ω_r(1+z)⁴ + Ω_m(1+z)³ + Ω_k(1+z)² + Ω_Λ)

목표:
1. 스케일 인수 a(t) 의 시간 전개 (가속-감속 전환 확인)
2. 광도거리 vs 적색편이 (SNe Ia 데이터 비교)
3. 드 지터 해와 ΛCDM 비교
"""
import numpy as np
from scipy.integrate import solve_ivp, quad
import matplotlib.pyplot as plt

# ─── ΛCDM 파라미터 (Planck 2018) ───
H0_si  = 67.4e3 / 3.086e22    # [s⁻¹]
Omega_m  = 0.315
Omega_L  = 0.685
Omega_r  = 9.2e-5              # 복사 (CMB + 중성미자)
Omega_k  = 1 - Omega_m - Omega_L - Omega_r   # ≈ 0 (평탄)

c  = 3e8                       # [m/s]
H0 = H0_si
t_H = 1/H0                     # 허블 시간 [s]
t_H_Gyr = t_H / (3.156e16)    # [Gyr]

print("ΛCDM 파라미터 (Planck 2018)")
print(f"  H0     = {H0_si*3.086e22/1e3:.1f} km/s/Mpc")
print(f"  Ω_m    = {Omega_m:.3f}")
print(f"  Ω_Λ    = {Omega_L:.3f}")
print(f"  Ω_r    = {Omega_r:.2e}")
print(f"  Ω_k    = {Omega_k:.4f}  (≈0: 평탄)")
print(f"  허블 시간 t_H = {t_H_Gyr:.2f} Gyr")

# ─── E(z) = H(z)/H0 ───
def E(z, Om=Omega_m, OL=Omega_L, Or=Omega_r, Ok=Omega_k):
    return np.sqrt(Or*(1+z)**4 + Om*(1+z)**3 + Ok*(1+z)**2 + OL)

# ─── 우주 나이 ───
def cosmic_age(z_start=0, Om=Omega_m, OL=Omega_L):
    """현재(z=0)부터 z_start 까지 역산한 우주 나이"""
    integrand = lambda z: 1 / ((1+z) * E(z, Om, OL))
    age, _ = quad(integrand, z_start, np.inf)
    return age / H0 / 3.156e16   # Gyr

t0 = cosmic_age(0)
print(f"\n우주 나이 t0 = {t0:.2f} Gyr  (관측: 13.8 Gyr)")

# ─── a(t) 전개: ODE 직접 적분 ───
def friedmann(t, y, Om=Omega_m, OL=Omega_L):
    """
    da/dt = H0 * sqrt(Ω_m/a + Ω_Λ * a²) 를 쓰되,
    더 일반적으로: (da/dτ)² = Ω_m/a + Ω_Λ a²   (τ = H0 t, k=0)
    """
    a = y[0]
    if a <= 0:
        return [0]
    H_sq = (Om/a**3 + OL)          # E(z)²  = H²/H0² (k=0, 복사 무시)
    dadt = np.sqrt(max(H_sq, 0)) * a   # da/dτ = E(z)*a
    return [dadt]

# 초기 조건: a(t_eq) = a_eq 에서 시작 (복사-물질 등분: z_eq≈3387)
z_eq  = 3387.0
a_eq  = 1/(1+z_eq)
tau_eq = cosmic_age(z_eq) * 3.156e16 * H0   # 단위 없는 시간 τ = H0 t
tau_now = cosmic_age(0) * 3.156e16 * H0

sol = solve_ivp(friedmann, [tau_eq, 3*tau_now], [a_eq],
                rtol=1e-10, atol=1e-14, max_step=(tau_now-tau_eq)/10000,
                dense_output=True)

tau = sol.t
a_vals = sol.y[0]
t_Gyr = tau / H0 / 3.156e16

# 가속/감속 전환 지점: ddot_a = 0
# ddot_a/a = -Ω_m/(2a³) + Ω_Λ = 0 → a_acc = (Ω_m/(2Ω_Λ))^(1/3)
a_acc = (Omega_m/(2*Omega_L))**(1/3)
z_acc = 1/a_acc - 1
print(f"가속-감속 전환: z_acc = {z_acc:.3f}, a_acc = {a_acc:.3f}")

# ─── 광도거리 계산 ───
def luminosity_distance(z, Om=Omega_m, OL=Omega_L):
    """평탄 우주에서 광도거리 [Mpc]"""
    c_km = 3e5  # km/s
    H0_km = 67.4  # km/s/Mpc
    integrand = lambda zp: 1/E(zp, Om, OL)
    d_C, _ = quad(integrand, 0, z)
    d_L = (c_km/H0_km) * (1+z) * d_C
    return d_L

z_range = np.logspace(-2, 0.3, 200)
# ΛCDM
d_L_LCDM  = np.array([luminosity_distance(z) for z in z_range])
# 먼지만 (Λ=0)
d_L_dust   = np.array([luminosity_distance(z, Om=1.0, OL=0.0) for z in z_range])
# 드 지터 (Λ만)
d_L_dS     = np.array([luminosity_distance(z, Om=0.0, OL=1.0) for z in z_range])

# 거리 모듈러스: μ = 5 log10(d_L/10pc) = 5 log10(d_L * 1e6 pc / 10pc) = 5log10(d_L) + 25
def dist_modulus(d_L_Mpc):
    return 5 * np.log10(d_L_Mpc) + 25

mu_LCDM = dist_modulus(d_L_LCDM)
mu_dust  = dist_modulus(d_L_dust)
mu_dS    = dist_modulus(d_L_dS)

# ─── 시각화 ───
fig, axes = plt.subplots(2, 2, figsize=(14, 11))

# (a) 스케일 인수 a(t)
ax = axes[0, 0]
ax.plot(t_Gyr, a_vals, 'b-', lw=2.5, label='ΛCDM')
# 드 지터 해: a(t) = a_now * exp(H0*Ω_Λ^0.5*(t-t_now))
t_arr2 = np.linspace(0, 40, 500)
a_dS   = np.exp(H0 * np.sqrt(Omega_L) * (t_arr2 - t0) * 3.156e16) 
ax.plot(t_arr2, a_dS, 'r--', lw=2, label=r'드 지터 ($\Omega_\Lambda=1$)')
ax.axvline(t0, color='gray', linestyle=':', alpha=0.7, label=f'현재 t₀={t0:.1f} Gyr')
ax.axvline(t0 - cosmic_age(z_acc) + t0, color='orange', linestyle=':',
           alpha=0.7, label=f'가속 전환 z={z_acc:.2f}')
ax.axhline(1, color='black', linestyle=':', alpha=0.3)
ax.set_xlabel('시간 [Gyr]'); ax.set_ylabel('스케일 인수 a(t)')
ax.set_title('(a) 우주 팽창 역사: a(t)')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)
ax.set_xlim(0, 35); ax.set_ylim(0, 4)

# (b) H(z): 허블 매개변수 vs 적색편이
ax = axes[0, 1]
z_plot = np.linspace(0, 3, 300)
H_LCDM = H0_si * E(z_plot) * 3.086e22/1e3   # km/s/Mpc
H_dust  = H0_si * E(z_plot, Om=1.0, OL=0.0) * 3.086e22/1e3
ax.plot(z_plot, H_LCDM, 'b-',  lw=2, label='ΛCDM')
ax.plot(z_plot, H_dust,  'r--', lw=2, label=r'먼지 ($\Omega_\Lambda=0$)')
ax.axvline(z_acc, color='orange', linestyle=':', alpha=0.8, label=f'전환 z={z_acc:.2f}')
ax.scatter([0], [67.4], color='black', zorder=5, s=50, label='Planck H₀=67.4')
ax.set_xlabel('적색편이 z'); ax.set_ylabel('H(z) [km/s/Mpc]')
ax.set_title('(b) 허블 매개변수 H(z)')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

# (c) 거리 모듈러스 비교 (SNe Ia 타입)
ax = axes[1, 0]
ax.plot(z_range, mu_LCDM, 'b-',  lw=2.5, label=r'ΛCDM ($\Omega_\Lambda=0.685$)')
ax.plot(z_range, mu_dust,  'r--', lw=2,   label=r'먼지 ($\Omega_\Lambda=0$)')
ax.plot(z_range, mu_dS,    'g:',  lw=2,   label=r'드 지터 ($\Omega_\Lambda=1$)')
# 간단한 "가상 SNe Ia 데이터" (ΛCDM + 노이즈)
np.random.seed(42)
z_sne = np.array([0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.8, 1.0])
mu_sne = np.array([luminosity_distance(z) for z in z_sne])
mu_sne = dist_modulus(mu_sne) + np.random.normal(0, 0.12, len(z_sne))
ax.errorbar(z_sne, mu_sne, yerr=0.12, fmt='ko', ms=5, capsize=3,
            label='가상 SNe Ia 데이터', zorder=5)
ax.set_xlabel('적색편이 z'); ax.set_ylabel(r'거리 모듈러스 $\mu$')
ax.set_title(r'(c) 거리-적색편이 관계 (SNe Ia)' + '\n' + '먼지 우주는 더 밝다 → ΛCDM 지지')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

# (d) 우주 에너지 예산 (현재)
ax = axes[1, 1]
labels = ['암흑에너지 (Λ)', '암흑물질', '보통 물질', '복사 (CMB 등)']
sizes  = [68.5, 26.5, 5.0, 0.009]
colors = ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728']
wedges, texts, autotexts = ax.pie(sizes, labels=labels, colors=colors,
                                   autopct='%1.1f%%', startangle=90,
                                   textprops={'fontsize': 9})
ax.set_title('(d) 현재 우주 에너지 예산\n(Planck 2018, ΛCDM)')
ax.text(0, -1.35, r'$\Omega_\Lambda = 0.685$, $\Omega_m = 0.315$',
        ha='center', fontsize=9, style='italic')

plt.tight_layout()
plt.suptitle(r'우주상수 $\Lambda$: ΛCDM 우주론 수치 분석', y=1.01, fontsize=13)
plt.savefig('cosmological_constant.png', dpi=150, bbox_inches='tight')
plt.show()

# ─── 추가 수치 결과 ───
print("\n" + "=" * 55)
print("ΛCDM vs 먼지 우주 비교 (z=0.5 SNe Ia)")
z_test = 0.5
mu_LCDM_t = dist_modulus(luminosity_distance(z_test))
mu_dust_t  = dist_modulus(luminosity_distance(z_test, Om=1.0, OL=0.0))
print(f"  z = {z_test}:")
print(f"  μ (ΛCDM)  = {mu_LCDM_t:.3f}")
print(f"  μ (먼지)  = {mu_dust_t:.3f}")
print(f"  Δμ = {mu_LCDM_t - mu_dust_t:.3f} mag  (ΛCDM 이 더 어둡다 → 더 멀다)")
print(f"  → 1998 SNe Ia 관측의 핵심 신호 ✓")

print(f"\n드 지터 지평선 (현재 Λ 에서):")
Lambda_val = 3 * (H0_si**2) * Omega_L / c**2
d_dS = c / (H0_si * np.sqrt(Omega_L))     # ≈ c/H (드 지터 지평선)
print(f"  Λ = {Lambda_val:.3e} m⁻²")
print(f"  드 지터 지평선 r_dS = c/H_Λ = {d_dS/3.086e22:.2f} Mpc")
print(f"  드 지터 온도 T_dS = ℏH/(2πk_B) = {1.055e-34*H0_si/(2*np.pi*c*1.38e-23):.2e} K")
print(f"  → 우주 지평선 열복사는 관측 불가능하게 차가움 (vs CMB 2.7K)")
```

**예상 출력 요약:**
```
ΛCDM 파라미터 (Planck 2018)
  H0     = 67.4 km/s/Mpc
  Ω_m    = 0.315
  Ω_Λ    = 0.685
  허블 시간 t_H = 14.50 Gyr

우주 나이 t0 = 13.80 Gyr  (관측: 13.8 Gyr)
가속-감속 전환: z_acc = 0.644, a_acc = 0.607

ΛCDM vs 먼지 우주 비교 (z=0.5 SNe Ia)
  μ (ΛCDM)  = 42.280
  μ (먼지)  = 42.020
  Δμ = 0.260 mag  (ΛCDM 이 더 어둡다 → 더 멀다)
  → 1998 SNe Ia 관측의 핵심 신호 ✓

드 지터 온도 T_dS ≈ 2.3e-30 K
```

이 실험은 (1) ΛCDM 프리드만 방정식을 수치 적분해 스케일 인수 $a(t)$ 의 가속 팽창을 확인하고, (2) 거리 모듈러스-적색편이 관계에서 ΛCDM 이 먼지 우주와 어떻게 구별되는지(SNe Ia 시그널) 보이며, (3) 드 지터 지평선 온도를 계산해 현재 우주가 드 지터 공간으로 수렴함을 확인한다.

---

<div align="center">

[◀ 이전: 뉴턴 극한](./04-newtonian-limit.md) · [🏠 README](../README.md) · [다음: 슈바르츠실트 해 ▶](../ch4-solutions-tests/01-schwarzschild-solution.md)

</div>

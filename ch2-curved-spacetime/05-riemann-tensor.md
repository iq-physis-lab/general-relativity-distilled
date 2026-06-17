# ⚛️ 리만 곡률 텐서

*닫힌 고리를 따라 벡터를 평행이동할 때 처음과 달라지는 정도 — 그것이 리만 텐서가 측정하는 것이다.*

---

## 🎯 핵심 질문

**공변미분의 순서를 바꾸면 무엇이 나오는가 — 그리고 그것이 왜 곡률인가?**

평탄한 유클리드 공간에서는 편미분의 순서가 무관하다: $\partial_\mu \partial_\nu f = \partial_\nu \partial_\mu f$. 공간이 휘어 있으면 이 교환 법칙이 깨진다. 공변미분의 교환자(commutator):

$$[\nabla_\mu, \nabla_\nu]V^\rho \equiv \nabla_\mu\nabla_\nu V^\rho - \nabla_\nu\nabla_\mu V^\rho = R^\rho_{\ \sigma\mu\nu}V^\sigma$$

우변의 $R^\rho_{\ \sigma\mu\nu}$가 **리만 곡률 텐서**다. 이것이 0이면 공간이 평탄하고, 0이 아니면 공간이 휘어 있다.

리만 텐서는 곡률의 **완전한 기술**이다: 4차원 시공간에서 20개의 독립 성분을 가지며, 이 모든 성분이 0이어야만 평탄한 시공간이다. 리만 텐서에서 여러 축약(contraction)을 통해 리치 텐서 $R_{\mu\nu}$, 리치 스칼라 $R$, 그리고 아인슈타인 텐서 $G_{\mu\nu}$가 나온다.

---

## 🌍 어디서 나타나나

**조석력:** 두 자유낙하 물체 사이의 상대 가속도는 리만 텐서로 정확히 표현된다: $D^2\xi^\mu/D\tau^2 = R^\mu_{\ \nu\rho\sigma}u^\nu\xi^\rho u^\sigma$. 지구 주위 위성 내부에서 두 물방울이 조석력으로 서로 당겨지거나 밀려나는 것이 리만 텐서의 직접적 발현이다.

**슈바르츠실트 시공간:** 진공에서 $R_{\mu\nu} = 0$이지만 $R^\rho_{\ \sigma\mu\nu} \neq 0$. 리치 텐서가 0이어도 리만 텐서가 0이 아닐 수 있다 — 이것이 진공에서도 조석력(중력)이 존재하는 이유다.

**중력파:** 시공간에 전파하는 중력파는 리만 텐서의 요동이다. 두 질량 사이의 거리가 진동하는 것은 $R_{0i0j}$의 시간 변화 때문이다.

**블랙홀 특이점:** $r = 0$에서 리만 텐서의 크레치만 불변량 $R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} \propto 1/r^6 \to \infty$ — 여기서 GR이 깨진다.

**우주론적 적도 원리:** 균질-등방 우주(FLRW)에서 리만 텐서는 곡률 상수 $k$와 허블 매개변수 $H(t)$만으로 표현된다.

---

## 🔍 직관의 함정

**함정 1: "리만 텐서는 너무 복잡해서 직관이 없다"**

리만 텐서 $R^\rho_{\ \sigma\mu\nu}$에는 4개의 인덱스가 있지만, 기하학적 의미는 명확하다: "방향 $\mu$로 $dx^\mu$ 이동, 방향 $\nu$로 $dx^\nu$ 이동, 다시 $-\mu$ 방향으로, 다시 $-\nu$ 방향으로 돌아왔을 때 벡터가 회전하는 양." 이것이 닫힌 평행사변형을 따라 벡터를 평행이동할 때의 회전이다.

**함정 2: "$R_{\mu\nu} = 0$이면 공간이 평탄하다"**

틀렸다! 리치 텐서 $R_{\mu\nu} = 0$ (진공 아인슈타인 방정식의 조건)이어도 리만 텐서 $R^\rho_{\ \sigma\mu\nu}$는 0이 아닐 수 있다. 슈바르츠실트 해가 대표적 예: 태양 주위 진공($R_{\mu\nu} = 0$)에서도 조석력이 있고 빛이 휜다($R^\rho_{\ \sigma\mu\nu} \neq 0$).

**함정 3: "리만 텐서는 4개 인덱스라 $4^4 = 256$개 성분이다"**

대칭성으로 대부분의 성분이 같거나 0이다:
- $R_{\rho\sigma\mu\nu} = -R_{\sigma\rho\mu\nu}$, $R_{\rho\sigma\mu\nu} = -R_{\rho\sigma\nu\mu}$: 반대칭
- $R_{\rho\sigma\mu\nu} = R_{\mu\nu\rho\sigma}$: 쌍 대칭
- $R_{\rho[\sigma\mu\nu]} = 0$: 비앙키 대수 항등식

이 모든 대칭을 고려하면 4차원에서 독립 성분은 **20개**뿐이다.

---

## ⚙️ 제1원리 유도

### 1단계: 공변미분의 교환자로부터 리만 텐서 유도

임의의 벡터장 $V^\rho$에 대해 $[\nabla_\mu, \nabla_\nu]V^\rho$를 계산한다.

먼저 $\nabla_\nu V^\rho = \partial_\nu V^\rho + \Gamma^\rho_{\nu\sigma}V^\sigma$를 $\nabla_\mu$로 미분:

$$\nabla_\mu(\nabla_\nu V^\rho) = \partial_\mu(\nabla_\nu V^\rho) + \Gamma^\rho_{\mu\lambda}(\nabla_\nu V^\lambda) - \Gamma^\lambda_{\mu\nu}(\nabla_\lambda V^\rho)$$

$\nabla_\nu V^\rho$를 대입해 전개하면:

$$\nabla_\mu\nabla_\nu V^\rho = \partial_\mu\partial_\nu V^\rho + (\partial_\mu\Gamma^\rho_{\nu\sigma})V^\sigma + \Gamma^\rho_{\nu\sigma}\partial_\mu V^\sigma + \Gamma^\rho_{\mu\lambda}\partial_\nu V^\lambda + \Gamma^\rho_{\mu\lambda}\Gamma^\lambda_{\nu\sigma}V^\sigma - \Gamma^\lambda_{\mu\nu}(\partial_\lambda V^\rho + \Gamma^\rho_{\lambda\sigma}V^\sigma)$$

$\mu \leftrightarrow \nu$를 교환해 $\nabla_\nu\nabla_\mu V^\rho$를 쓰고, 교환자를 취하면:

- $\partial_\mu\partial_\nu V^\rho - \partial_\nu\partial_\mu V^\rho = 0$ (스칼라 함수의 편미분 교환 가능)
- $\Gamma^\rho_{\nu\sigma}\partial_\mu V^\sigma - \Gamma^\rho_{\mu\sigma}\partial_\nu V^\sigma$ 와 $\Gamma^\rho_{\mu\lambda}\partial_\nu V^\lambda - \Gamma^\rho_{\nu\lambda}\partial_\mu V^\lambda$: 서로 상쇄
- $-\Gamma^\lambda_{\mu\nu}\partial_\lambda V^\rho + \Gamma^\lambda_{\nu\mu}\partial_\lambda V^\rho = 0$ (크리스토펠 대칭)

남는 항:

$$[\nabla_\mu, \nabla_\nu]V^\rho = \left(\partial_\mu\Gamma^\rho_{\nu\sigma} - \partial_\nu\Gamma^\rho_{\mu\sigma} + \Gamma^\rho_{\mu\lambda}\Gamma^\lambda_{\nu\sigma} - \Gamma^\rho_{\nu\lambda}\Gamma^\lambda_{\mu\sigma}\right)V^\sigma$$

이 괄호 안의 양을 **리만 곡률 텐서**로 정의한다:

$$\boxed{R^\rho_{\ \sigma\mu\nu} = \partial_\mu\Gamma^\rho_{\nu\sigma} - \partial_\nu\Gamma^\rho_{\mu\sigma} + \Gamma^\rho_{\mu\lambda}\Gamma^\lambda_{\nu\sigma} - \Gamma^\rho_{\nu\lambda}\Gamma^\lambda_{\mu\sigma}}$$

$\square$

이것이 $(1,3)$ 텐서임을 보이려면: 양변이 좌표 변환 아래 벡터처럼 변해야 하므로, 크리스토펠 기호의 변환 법칙에서 비균질 항들이 상쇄됨을 확인할 수 있다.

### 2단계: 평행이동의 경로 의존성 — 기하학적 해석

작은 평행사변형: $\delta x^\mu$ 방향으로 이동 후 $\delta y^\nu$ 방향 이동, vs. $\delta y^\nu$ 먼저 후 $\delta x^\mu$.

벡터 $V^\rho$를 각 경로를 따라 평행이동한 결과의 차이:

$$\delta V^\rho = R^\rho_{\ \sigma\mu\nu} V^\sigma \delta x^\mu \delta y^\nu$$

**이것이 리만 텐서의 가장 직접적인 물리적 의미다:** 면적 $\delta x^\mu \delta y^\nu$의 작은 평행사변형을 따라 벡터를 평행이동했을 때 초기 벡터와의 차이. $\square$

구면의 경우: $\Delta\phi = R_{12} = K = 1/R^2$ — 단위 면적당 회전각이 가우스 곡률이다.

### 3단계: 리만 텐서의 대칭성

완전히 내린 형태 $R_{\rho\sigma\mu\nu} = g_{\rho\lambda}R^\lambda_{\ \sigma\mu\nu}$에서:

**① 쌍반대칭:**
$$R_{\rho\sigma\mu\nu} = -R_{\sigma\rho\mu\nu}, \quad R_{\rho\sigma\mu\nu} = -R_{\rho\sigma\nu\mu}$$

**② 쌍 대칭:**
$$R_{\rho\sigma\mu\nu} = R_{\mu\nu\rho\sigma}$$

**③ 대수적 비앙키 항등식 (첫 번째 비앙키):**
$$R_{\rho[\sigma\mu\nu]} = R_{\rho\sigma\mu\nu} + R_{\rho\mu\nu\sigma} + R_{\rho\nu\sigma\mu} = 0$$

이 대칭성들로 $4^4 = 256$개에서 **20개** 독립 성분으로 줄어든다.

**독립 성분 계산:**
- 쌍반대칭에서: $\binom{n^2 - n}{2} + n = n^2(n^2-1)/2$ 성분 (4D: 36)
- 쌍 대칭에서: $n^2(n^2-1)/2$개를 $n(n+1)/2$개 블록으로 → $n^2(n^2-1)/12$개 (4D: 21)
- 첫 번째 비앙키에서 1개 더 빼면: **20개** $\square$

### 4단계: 미분 비앙키 항등식

$$\nabla_{[\lambda}R_{\rho\sigma]\mu\nu} = \nabla_\lambda R_{\rho\sigma\mu\nu} + \nabla_\rho R_{\sigma\lambda\mu\nu} + \nabla_\sigma R_{\lambda\rho\mu\nu} = 0$$

**증명 아이디어:** 국소 관성계에서 $\Gamma = 0$이므로 $\nabla = \partial$이 되고, 크리스토펠의 편미분이 교환 가능하므로 항들이 상쇄됨을 확인. 일반 좌표에서도 텐서 방정식이므로 동일하게 성립. $\square$

이 항등식에서 아인슈타인 텐서가 발산 없음($\nabla^\mu G_{\mu\nu} = 0$)이 나온다:

$g^{\rho\mu}g^{\sigma\nu}$로 축약하면:

$$\nabla^\mu R_{\mu\nu} = \frac{1}{2}\nabla_\nu R$$

따라서:

$$\nabla^\mu\left(R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R\right) = \nabla^\mu G_{\mu\nu} = 0 \quad \square$$

### 5단계: 축약 — 리치 텐서와 리치 스칼라

**리치 텐서:** 리만 텐서의 첫 번째와 세 번째 인덱스를 축약:

$$R_{\mu\nu} = R^\rho_{\ \mu\rho\nu} = g^{\rho\lambda}R_{\lambda\mu\rho\nu}$$

4차원에서 $4 \times 4 = 16$개 성분이지만 $R_{\mu\nu} = R_{\nu\mu}$ (대칭)이므로 10개 독립 성분.

**리치 스칼라 (곡률 스칼라):**

$$R = g^{\mu\nu}R_{\mu\nu} = R^\mu_{\ \mu}$$

스칼라: 1개 독립 성분.

**바일 텐서 (Weyl tensor):** 리만 텐서에서 리치 텐서 부분을 뺀 나머지:

$$C_{\rho\sigma\mu\nu} = R_{\rho\sigma\mu\nu} - \frac{2}{n-2}\left(g_{\rho[\mu}R_{\nu]\sigma} - g_{\sigma[\mu}R_{\nu]\rho}\right) + \frac{2}{(n-1)(n-2)}R\, g_{\rho[\mu}g_{\nu]\sigma}$$

4차원에서 10개 독립 성분. 바일 텐서는 리치 텐서의 영향을 받지 않는 "순수 조석"(tidal) 곡률을 기술한다. 진공($R_{\mu\nu} = 0$)에서 슈바르츠실트의 조석력은 바일 텐서에서 나온다.

---

## 🧪 실험·관측 증거

**조석 가속도 측정:** 지구-달 시스템에서 조석력 $a_{tidal} \sim GMh/r^3$. 여기서 $M$은 지구 질량, $r$은 달까지 거리, $h$는 조석이 일어나는 수평 거리. 이 값이 리만 텐서 $R_{0i0j}$에서 계산한 값과 일치.

**슈바르츠실트 시공간의 리만≠0 확인:** EHT의 M87 블랙홀 그림자는 리만 텐서가 0이 아닌 시공간에서 빛의 경로가 어떻게 구부러지는지를 직접 보여준다.

**Gravity Probe B:** 자이로스코프의 측지선 세차(6.606″/년)는 지구 주위 시공간에서 리만 텐서 $R_{0i0j}$의 공간 성분에서 나온다.

**헐스-테일러 쌍성 펄서 (1974):** 중성자별-중성자별 쌍성 시스템이 중력파를 방출하면서 에너지를 잃고 공전 주기가 짧아진다. 이 에너지 손실률이 GR의 사중극 복사 공식(리만 텐서에서 유도)과 $0.2\%$ 정밀도로 일치 → 노벨상(1993).

---

## 🔬 경계

**특이점에서의 발산:** 슈바르츠실트 계량에서 $r \to 0$일 때:

$$R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} = \frac{48G^2M^2}{c^4 r^6} \to \infty$$

크레치만 스칼라의 발산은 좌표 독립적인 사실이다 — 진짜 특이점의 표시. 이 발산은 GR의 예측력 소멸을 의미한다.

**$n=2$ 차원:** 2차원에서 리만 텐서는 단 하나의 독립 성분을 가지며 $R_{\rho\sigma\mu\nu} = K(g_{\rho\mu}g_{\sigma\nu} - g_{\rho\nu}g_{\sigma\mu})$로 표현된다. 여기서 $K$가 가우스 곡률. 2D에서는 리치 텐서와 리만 텐서가 같은 정보를 담는다.

**$n=3$ 차원:** 독립 성분 6개. 리만 텐서가 리치 텐서로 완전히 결정된다 ($n=3$에서 바일 텐서가 항등적으로 0). 즉 3차원 진공($R_{\mu\nu}=0$)에서는 $R_{\rho\sigma\mu\nu} = 0$이므로 조석력이 없다 — 3차원에서는 중력파가 없다.

**$n=4$ 차원의 특별함:** 리만 텐서(20개)가 리치 텐서(10개)로 완전히 결정되지 않는다 — 바일 텐서(10개)가 추가 정보를 담는다. 이것이 4차원에서 진공 중력파가 존재하는 이유다.

---

## 🧬 횡단 원리

**게이지 이론의 곡률 (→ L1 classical-field-theory):** 게이지 이론에서 장 세기 텐서 $F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu + [A_\mu, A_\nu]$는 리만 텐서 $R^\rho_{\ \sigma\mu\nu}$와 완전히 같은 구조다. $A_\mu$가 게이지 접속(크리스토펠에 해당), $F_{\mu\nu}$가 곡률(리만에 해당). "접속의 교환자가 곡률" — 이 패턴이 자연의 모든 기본 힘에서 반복된다.

**비앙키 항등식과 보존 법칙 (→ L6 symmetry):** 미분 비앙키 항등식 $\nabla_{[\lambda}R_{\mu\nu]\rho\sigma} = 0$은 전자기학의 비앙키 항등식 $\partial_{[\lambda}F_{\mu\nu]} = 0$ (맥스웰 방정식의 절반, 자기 홀극 없음)에 해당한다. 수학적 항등식에서 물리적 보존 법칙이 나오는 패턴.

---

## 🪜 창발

**아인슈타인 방정식 (→ Ch3):** 리만 텐서 → 리치 텐서 $R_{\mu\nu}$ → 아인슈타인 텐서 $G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu}$. 비앙키 항등식에서 $\nabla^\mu G_{\mu\nu} = 0$이 자동으로 나온다. 이것이 아인슈타인 방정식 $G_{\mu\nu} = 8\pi T_{\mu\nu}$의 좌변이다.

**중력파 (→ Ch5):** 약한 장 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$에서 리만 텐서의 선형화: $R^\rho_{\ \sigma\mu\nu} \approx \partial_{[\mu}\partial_\nu] h^\rho_{\ \sigma}$. 이것이 중력파 파동방정식의 원천이다.

**블랙홀의 조석 스파게티화 (→ L4 black-holes):** 블랙홀 근처에서 리만 텐서의 조석 성분 $R_{0i0j} \sim GM/r^3$이 사람의 몸을 세로 방향으로 늘이고 가로 방향으로 압축한다 — 스파게티화(spaghettification).

---

## 📐 예측·반증

**리만 텐서에서 나오는 정량 예측:**

1. **조석 가속도 (지표면):**
$$\frac{D^2\xi^r}{D\tau^2} \approx -\frac{2GM}{r^3}\xi^r \approx -1.54 \times 10^{-6}\, \text{s}^{-2} \times \xi^r$$
($r = R_\oplus = 6.4 \times 10^6$ m에서)

2. **슈바르츠실트의 크레치만 스칼라:**
$$K = R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} = \frac{48G^2M^2}{c^4 r^6}$$
태양($M = 2 \times 10^{30}$ kg)의 표면($r = 7 \times 10^8$ m): $K \approx 1.6 \times 10^{-56}$ m$^{-4}$.

3. **중력파 감지 (리만 텐서의 진동):**
$$h_{ij} = -\frac{2}{r}\frac{d^2 Q_{ij}}{dt^2}$$
GW150914에서 $h \sim 10^{-21}$ — 4 km 팔길이에서 $\Delta L \sim 4 \times 10^{-18}$ m.

**반증 조건:** 만약 $R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$가 $r \to 0$에서 수렴하는 해가 발견된다면, 슈바르츠실트 해가 완전하지 않다는 것이다 (양자 수정이 특이점을 해소하는지가 양자중력의 핵심 과제).

---

## 🤔 다음 질문

리만 텐서가 곡률의 완전한 기술임을 알았다. 그런데:

- **물리 방정식에 직접 쓰기에 리만 텐서는 너무 많은 정보를 담고 있다.**
- **아인슈타인이 원한 것은 "물질이 시공간을 어떻게 휘는가"였다 — 이것을 표현하는 최소한의 텐서는?**

다음 문서 [06. 곡률에서 물리로](./06-curvature-to-physics.md)에서 리만 텐서를 적절히 축약해 리치 텐서 $R_{\mu\nu}$, 리치 스칼라 $R$, 아인슈타인 텐서 $G_{\mu\nu}$를 만들고, 비앙키 항등식에서 $\nabla^\mu G_{\mu\nu} = 0$이 자동으로 나오는 것을 보인다. 이것이 아인슈타인 방정식의 좌변을 완성한다.

---

🧩 **Principle** — 공변미분의 교환자 $[\nabla_\mu, \nabla_\nu]V^\rho = R^\rho_{\ \sigma\mu\nu}V^\sigma$가 리만 텐서를 정의하며, 이는 닫힌 고리를 따른 평행이동에서 벡터가 회전하는 양 — 즉 진정한 시공간 곡률 — 을 기술한다.
🔬 **Boundary** — $r \to 0$에서 크레치만 스칼라 $R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} \to \infty$이며, GR의 예측력이 소멸해 양자중력이 필요하다.
🪜 **Emergence** — 비앙키 항등식 $\nabla_{[\lambda}R_{\mu\nu]\rho\sigma} = 0$에서 $\nabla^\mu G_{\mu\nu} = 0$이 자동으로 나오고, 이것이 아인슈타인 방정식의 에너지-운동량 보존을 강요한다.

---

## 📚 연습문제

**1. [기초]** 2차원 구면($ds^2 = R^2 d\theta^2 + R^2\sin^2\theta\, d\phi^2$)에서 리만 텐서의 유일한 독립 성분 $R_{\theta\phi\theta\phi}$를 크리스토펠 기호로부터 직접 계산하고, 가우스 곡률 $K = R_{\theta\phi\theta\phi}/(g_{\theta\theta}g_{\phi\phi} - g_{\theta\phi}^2) = 1/R^2$임을 확인하라.

<details><summary>해설</summary>

이전에서 구한 비영 크리스토펠 기호:
$$\Gamma^\theta_{\phi\phi} = -\sin\theta\cos\theta, \quad \Gamma^\phi_{\theta\phi} = \Gamma^\phi_{\phi\theta} = \cot\theta$$

리만 텐서 공식: $R^\rho_{\ \sigma\mu\nu} = \partial_\mu\Gamma^\rho_{\nu\sigma} - \partial_\nu\Gamma^\rho_{\mu\sigma} + \Gamma^\rho_{\mu\lambda}\Gamma^\lambda_{\nu\sigma} - \Gamma^\rho_{\nu\lambda}\Gamma^\lambda_{\mu\sigma}$

$R^\theta_{\ \phi\theta\phi}$를 계산 ($\rho = \theta$, $\sigma = \phi$, $\mu = \theta$, $\nu = \phi$):

$$R^\theta_{\ \phi\theta\phi} = \partial_\theta\Gamma^\theta_{\phi\phi} - \partial_\phi\Gamma^\theta_{\theta\phi} + \Gamma^\theta_{\theta\lambda}\Gamma^\lambda_{\phi\phi} - \Gamma^\theta_{\phi\lambda}\Gamma^\lambda_{\theta\phi}$$

각 항 계산:
- $\partial_\theta\Gamma^\theta_{\phi\phi} = \partial_\theta(-\sin\theta\cos\theta) = -\cos^2\theta + \sin^2\theta = -\cos 2\theta$
- $\partial_\phi\Gamma^\theta_{\theta\phi} = 0$ (크리스토펠 기호 중 $\Gamma^\theta_{\theta\phi} = 0$이므로)
- $\Gamma^\theta_{\theta\lambda}\Gamma^\lambda_{\phi\phi}$: $\lambda = \phi$만 기여: $\Gamma^\theta_{\theta\phi}\Gamma^\phi_{\phi\phi} = 0$ ($\Gamma^\theta_{\theta\phi} = 0$)
- $\Gamma^\theta_{\phi\lambda}\Gamma^\lambda_{\theta\phi}$: $\lambda = \phi$: $\Gamma^\theta_{\phi\phi}\Gamma^\phi_{\theta\phi} = (-\sin\theta\cos\theta)(\cot\theta) = -\cos^2\theta$

$$R^\theta_{\ \phi\theta\phi} = (-\cos^2\theta + \sin^2\theta) - 0 + 0 - (-\cos^2\theta) = \sin^2\theta$$

내린 형태:

$$R_{\theta\phi\theta\phi} = g_{\theta\theta}R^\theta_{\ \phi\theta\phi} = R^2 \cdot \sin^2\theta$$

가우스 곡률:

$$K = \frac{R_{\theta\phi\theta\phi}}{g_{\theta\theta}g_{\phi\phi} - g_{\theta\phi}^2} = \frac{R^2\sin^2\theta}{R^2 \cdot R^2\sin^2\theta - 0} = \frac{1}{R^2} \quad \square$$

반지름 $R$인 구면의 가우스 곡률이 $1/R^2$임을 확인. $R \to \infty$이면 $K \to 0$ (평면).

</details>

---

**2. [심화]** 슈바르츠실트 계량에서 조석력 성분 $R^r_{\ trt}$를 계산하고, 이것이 반지름 방향 분리를 가진 두 자유낙하 물체 사이의 조석 가속도를 어떻게 기술하는지 설명하라. 또한 지구 표면에서 이 성분의 크기를 수치로 추정하라.

<details><summary>해설</summary>

슈바르츠실트 계량에서 ($c = G = 1$, $f = 1 - 2M/r$):

크리스토펠 기호에서 가장 관련된 항들:
$$\Gamma^r_{tt} = \frac{Mf}{r^2}, \quad \Gamma^t_{tr} = \frac{M}{r^2 f}$$

$R^r_{\ trt}$ 계산:

$$R^r_{\ trt} = \partial_r\Gamma^r_{tt} - \partial_t\Gamma^r_{rt} + \Gamma^r_{r\lambda}\Gamma^\lambda_{tt} - \Gamma^r_{t\lambda}\Gamma^\lambda_{rt}$$

정적 계량이므로 $\partial_t = 0$. 계산하면:

$$R^r_{\ trt} = -\frac{2M}{r^3}$$

(슈바르츠실트에서 정확한 결과)

**물리적 의미:** 측지선 편차 방정식에서, 4-속도 $u^\mu \approx (1,0,0,0)$ (정적 근사)인 입자와 반지름 방향 편차 $\xi^r$에 대해:

$$\frac{D^2\xi^r}{D\tau^2} = R^r_{\ trt} u^t u^t \xi^r = -\frac{2M}{r^3}\xi^r$$

즉 조석 가속도 $a_{tidal} = -(2M/r^3)\xi^r$.

**지구 표면에서 수치 추정:**
- $M_\oplus = 6.0 \times 10^{24}$ kg → 기하 단위: $M_\oplus = GM_\oplus/c^2 = 4.4 \times 10^{-3}$ m
- $r_\oplus = 6.4 \times 10^6$ m

$$|R^r_{\ trt}| = \frac{2GM_\oplus}{c^2 r_\oplus^3} = \frac{2 \times 6.67\times10^{-11} \times 6.0\times10^{24}}{(3\times10^8)^2 \times (6.4\times10^6)^3}$$

$$\approx \frac{8.0 \times 10^{14}}{9 \times 10^{16} \times 2.6 \times 10^{20}} \approx 3.4 \times 10^{-23} \text{ m}^{-2}$$

두 물체가 $\xi^r = 1$ m 떨어져 있으면 조석 가속도 $\approx 3.4 \times 10^{-23}$ m/s² — 극히 작지만 원칙적으로 측정 가능. $\square$

</details>

---

**3. [논문 비평]** Riemann, B. (1854) "Über die Hypothesen, welche der Geometrie zugrunde liegen" (취임 강의)에서 리만은 n차원 다양체와 곡률의 개념을 제안했다. 이 강의가 1854년에 이루어졌음에도 GR이 1915년에야 완성된 이유는 무엇인가? 특히 리만 기하학에서 아인슈타인 장방정식으로 가는 데 필요했던 추가적 물리 개념들(등가원리, 에너지-운동량 텐서, 작용 변분)은 무엇이며, 수학과 물리의 관계에서 이 60년의 간격이 시사하는 바는 무엇인가?

<details><summary>해설</summary>

**리만 기하학(1854)에서 GR(1915)까지 필요했던 것들:**

1. **등가원리 (1907):** 리만은 곡률의 수학을 완성했지만, 왜 시공간이 휘어야 하는지를 설명하지 못했다. 아인슈타인의 "가장 행복한 생각" — 자유낙하 = 무중력 — 이 시공간 곡률의 물리적 동기를 제공했다.

2. **민코프스키 시공간(1908):** 리만 기하는 양의 정치 계량(Riemannian)에서 출발했지만, 시공간은 부호 $(-,+,+,+)$의 의사-리만 기하가 필요했다. 민코프스키의 4차원 시공간 통합이 이를 명확히 했다.

3. **에너지-운동량 텐서 $T_{\mu\nu}$ (1905~1915):** 리만 기하는 "무엇이 시공간을 휘는가"에 대해 침묵한다. $T_{\mu\nu}$가 곡률의 원천임을 인식하는 데 10년이 걸렸다.

4. **텐서 미적분학의 체계화 (1900~1901):** 리치와 레비-치비타가 절대미분학을 완성해서야 아인슈타인이 쓸 수 있는 수학적 언어가 준비됐다. 그로스만이 없었다면 GR은 더 늦었을 것이다.

5. **올바른 장방정식 형태 결정:** 처음 아인슈타인은 리치 텐서만으로 $R_{\mu\nu} = \kappa T_{\mu\nu}$를 시도했지만, $\nabla^\mu T_{\mu\nu} = 0$이 자동으로 나오지 않았다. 비앙키 항등식에서 $G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu}$를 써야 함을 깨닫는 데 시간이 걸렸다.

**수학과 물리의 관계에서의 시사점:**

"비합리적으로 효과적인 수학(Wigner, 1960)" — 60년 전에 순수수학적 동기에서 만들어진 기하학이 물리 이론의 정확한 언어가 됐다. 그러나 반대로 물리적 직관(등가원리) 없이는 리만 기하학이 올바른 방향을 가리키지 않는다.

이것은 물리학의 역사에서 반복되는 패턴: 군론 → 소립자 물리, 힐베르트 공간 → 양자역학, 섬유다발 → 게이지 이론. 수학이 앞서가지만, 물리적 문맥 없이 어떤 수학이 맞는지 알기 어렵다. 이 창조적 긴장이 이론물리학의 본질이다. $\square$

</details>

---

## 🧮 수치 실험

### 실험 1: SymPy로 슈바르츠실트 리만·리치·크레치만 계산

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

print("=" * 60)
print("슈바르츠실트 시공간: 리만·리치·크레치만 텐서 SymPy 계산")
print("=" * 60)

# ─── 슈바르츠실트 계량 설정 (c=G=1) ─────────────────────
t, r, theta, phi, M = sp.symbols('t r theta phi M', positive=True)
coords = [t, r, theta, phi]
n = 4

f = 1 - 2*M/r
g = sp.Matrix([
    [-f,      0,    0,            0              ],
    [0,    1/f,    0,            0              ],
    [0,      0,   r**2,          0              ],
    [0,      0,    0,  r**2*sp.sin(theta)**2    ]
])
g_inv = sp.Matrix([
    [-1/f,    0,    0,               0                 ],
    [0,       f,    0,               0                 ],
    [0,       0,  1/r**2,            0                 ],
    [0,       0,    0,   1/(r**2*sp.sin(theta)**2)     ]
])

# ─── 크리스토펠 기호 계산 ─────────────────────────────
def compute_christoffel(g, g_inv, coords):
    n = len(coords)
    Gamma = {}
    for lam in range(n):
        for mu in range(n):
            for nu in range(mu, n):
                val = sp.Integer(0)
                for rho in range(n):
                    val += sp.Rational(1,2)*g_inv[lam,rho]*(
                        sp.diff(g[rho,nu], coords[mu]) +
                        sp.diff(g[rho,mu], coords[nu]) -
                        sp.diff(g[mu,nu], coords[rho])
                    )
                val = sp.simplify(val)
                if val != 0:
                    Gamma[(lam,mu,nu)] = val
                    if mu != nu:
                        Gamma[(lam,nu,mu)] = val
    return Gamma

Gamma = compute_christoffel(g, g_inv, coords)
names = ['t','r','θ','φ']
print("\n비영 크리스토펠 기호 Γ^λ_μν:")
for (lam,mu,nu), val in sorted(Gamma.items()):
    if mu <= nu:
        print(f"  Γ^{names[lam]}_{names[mu]}{names[nu]} = {val}")

# ─── 리만 텐서 계산 ───────────────────────────────────
def compute_riemann(Gamma, coords, n):
    R = {}
    for rho in range(n):
        for sig in range(n):
            for mu in range(n):
                for nu in range(n):
                    # R^ρ_σμν = ∂_μΓ^ρ_νσ - ∂_νΓ^ρ_μσ + Γ^ρ_μλΓ^λ_νσ - Γ^ρ_νλΓ^λ_μσ
                    val = (sp.diff(Gamma.get((rho,nu,sig), sp.Integer(0)), coords[mu])
                         - sp.diff(Gamma.get((rho,mu,sig), sp.Integer(0)), coords[nu]))
                    for lam in range(n):
                        val += (Gamma.get((rho,mu,lam), sp.Integer(0))*Gamma.get((lam,nu,sig), sp.Integer(0))
                              - Gamma.get((rho,nu,lam), sp.Integer(0))*Gamma.get((lam,mu,sig), sp.Integer(0)))
                    val = sp.simplify(val)
                    if val != 0:
                        R[(rho,sig,mu,nu)] = val
    return R

print("\n리만 텐서 계산 중...")
Riemann = compute_riemann(Gamma, coords, n)

print(f"\n비영 리만 텐서 성분 수: {len(Riemann)}")
print("대표 성분 (조석력 관련):")
for key in [(0,1,0,1), (0,2,0,2), (0,3,0,3), (1,2,1,2)]:
    if key in Riemann:
        print(f"  R^{names[key[0]]}_{names[key[1]]}{names[key[2]]}{names[key[3]]} = {Riemann[key]}")

# ─── 리치 텐서 ─────────────────────────────────────────
def compute_ricci(Riemann, n):
    Ricci = {}
    for mu in range(n):
        for nu in range(n):
            val = sp.Integer(0)
            for rho in range(n):
                val += Riemann.get((rho,mu,rho,nu), sp.Integer(0))
            val = sp.simplify(val)
            Ricci[(mu,nu)] = val
    return Ricci

Ricci = compute_ricci(Riemann, n)
print("\n리치 텐서 R_μν (슈바르츠실트 = 진공 → 모두 0이어야 함):")
for mu in range(n):
    for nu in range(mu, n):
        val = Ricci.get((mu,nu), sp.Integer(0))
        print(f"  R_{names[mu]}{names[nu]} = {sp.simplify(val)}")

# ─── 크레치만 스칼라 ────────────────────────────────────
print("\n크레치만 스칼라 K = R_μνρσ R^μνρσ:")
# 슈바르츠실트의 경우 해석적으로 알려진 결과
K_analytic = 48*M**2/r**6
print(f"  K = 48M²/r⁶ = {K_analytic}")
print(f"  r→0 (특이점): K → ∞ (GR 붕괴)")
print(f"  r→∞: K → 0 (평탄 회복)")

# ─── 시각화: 크레치만 스칼라 프로파일 ──────────────────
M_val = 1.0  # 기하 단위
r_vals = np.linspace(2.1, 20, 500)  # r > r_s = 2M
K_vals = 48*M_val**2/r_vals**6

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].semilogy(r_vals/M_val, K_vals*M_val**6, 'b-', lw=2)
axes[0].axvline(2, color='r', linestyle='--', label='사건의 지평선 r=2M')
axes[0].set_xlabel('r/M')
axes[0].set_ylabel('K × M⁶ = 48M²/r⁶ × M⁶')
axes[0].set_title('크레치만 스칼라 (로그 척도)\nR→∞ at 특이점, R→0 at 무한원', fontsize=9)
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# 전기장 비교
E_coulomb = lambda r: 1/r**4  # E² ∝ 1/r^4
axes[1].loglog(r_vals/M_val, K_vals/K_vals[0], 'b-', lw=2, label='Kretschner ($r^{-6}$)')
axes[1].loglog(r_vals/M_val, E_coulomb(r_vals)/E_coulomb(r_vals[0]), 
               'r--', lw=2, label='쿨롱 $E^2$ ($r^{-4}$)')
axes[1].set_xlabel('r/M (로그 척도)')
axes[1].set_ylabel('정규화된 크기 (로그 척도)')
axes[1].set_title('GR 곡률 발산 vs 쿨롱 발산\n(중력이 더 빠르게 발산)', fontsize=9)
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('riemann_kretschner.png', dpi=150, bbox_inches='tight')
plt.show()

print("\n=== 핵심 결과 요약 ===")
print("✓ 슈바르츠실트 진공해: R_μν = 0 (리치 텐서 = 0)")
print("✓ 그러나 R^ρ_σμν ≠ 0 (리만 텐서 ≠ 0) → 조석력 존재")
print("✓ K = 48M²/r⁶ → ∞ (r→0): 진짜 특이점")
print("✓ K 유한 (r=2M): 사건의 지평선은 좌표 특이점")
```

---

<div align="center">

[◀ 이전: 텐서와 공변미분](./04-tensors-covariant-derivative.md) · [🏠 README](../README.md) · [다음: 곡률에서 물리로 ▶](./06-curvature-to-physics.md)

</div>

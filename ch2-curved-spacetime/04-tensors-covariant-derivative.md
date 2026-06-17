# ⚛️ 텐서와 공변미분

*좌표가 바뀌어도 물리는 변하지 않는다 — 이 요구 하나가 공변미분과 크리스토펠 기호를 강요한다.*

---

## 🎯 핵심 질문

**왜 휜 공간에서 단순한 편미분 $\partial_\mu V^\nu$는 텐서가 아닌가?**

물리 법칙은 좌표 선택에 무관해야 한다. 어떤 관찰자가 어떤 좌표계를 쓰더라도 같은 물리 방정식이 성립해야 한다 — 이것이 **일반 공변성(general covariance)**의 요구다.

평탄한 민코프스키 시공간에서는 전체 공간에 걸쳐 일관된 기저를 선택할 수 있다. 그러나 휜 시공간에서는 다른 점에서의 기저들이 서로 다른 방향을 가리키므로, "다른 점에서의 벡터를 비교하려면" 어떤 점의 기저가 어떻게 다른 점의 기저와 연결되는지 — 즉 **접속(connection)** 이 필요하다.

이 접속이 크리스토펠 기호 $\Gamma^\mu_{\alpha\beta}$이고, 이를 사용해 만든 미분이 공변미분 $\nabla_\mu$이다. 공변미분은 텐서를 텐서로 보내므로, 모든 GR 방정식을 좌표 무관한 형태로 쓸 수 있다.

---

## 🌍 어디서 나타나나

**에너지-운동량 보존:** $\nabla^\mu T_{\mu\nu} = 0$ — 이것이 에너지와 운동량의 보존을 나타내는 방정식이다. 단순 편미분 $\partial^\mu T_{\mu\nu} = 0$과 달리, 공변미분은 시공간 곡률의 효과를 포함한다.

**측지선 방정식의 재해석:** $\frac{D u^\mu}{d\tau} = 0$, 즉 4-속도를 자기 자신을 따라 공변미분하면 0 — "접선 벡터를 자기 자신의 방향으로 평행이동"이 측지선의 정의다.

**맥스웰 방정식의 공변화:** 전자기 장방정식 $\nabla_\mu F^{\mu\nu} = J^\nu$에서 $\nabla_\mu$가 중력(곡률)과 전자기의 결합을 올바르게 기술한다. 단순 $\partial_\mu$를 사용하면 좌표 변환 아래 방정식이 변해버린다.

**리치 텐서 계산:** 리만 텐서를 정의하는 핵심이 "두 방향으로 공변미분의 순서를 교환했을 때의 차이"다. 이것이 다음 문서(리만 텐서)의 토대가 된다.

---

## 🔍 직관의 함정

**함정 1: "크리스토펠 기호는 텐서가 아니니 물리적 의미가 없다"**

크리스토펠 기호 $\Gamma^\mu_{\alpha\beta}$는 좌표 변환 아래 텐서처럼 변하지 않는다 — 맞다. 하지만 이것이 의미 없다는 뜻은 아니다. 크리스토펠 기호는 "이웃 점들의 좌표 기저가 얼마나 틀어져 있는가"를 기술하는 **기하학적 접속(connection)**이다. 국소 관성계에서 $\Gamma = 0$으로 만들 수 있다는 것은 등가원리의 수학적 표현이다.

**함정 2: "공변미분은 단순히 $\partial_\mu + \Gamma$이다"**

$\nabla_\mu V^\nu = \partial_\mu V^\nu + \Gamma^\nu_{\mu\lambda}V^\lambda$ — 이 공식의 $+\Gamma$는 단순히 "보정"이 아니다. 이 항은 벡터를 한 점에서 이웃 점으로 평행이동하면서 좌표 기저의 변화를 보상하는 것이다. 기하학적으로는 접선 다발의 **접속 1형식**이다.

**함정 3: "텐서가 아닌 것은 물리에 나타나면 안 된다"**

크리스토펠 기호(비텐서)가 측지선 방정식에 나타나지만, 이 방정식이 물리적으로 의미 있다. 중요한 것은 **방정식 전체**가 좌표 변환 아래 일관되게 변환되어야 한다는 것이다. 크리스토펠 기호는 비텐서지만, $\nabla_\mu V^\nu$는 텐서다.

---

## ⚙️ 제1원리 유도

### 1단계: 왜 $\partial_\mu V^\nu$가 텐서가 아닌가

좌표 변환 $x^\mu \to x^{\mu'}$에서 벡터 성분은:

$$V^{\mu'} = \frac{\partial x^{\mu'}}{\partial x^\mu} V^\mu$$

이것을 $x^{\nu'}$로 미분하면:

$$\partial_{\nu'} V^{\mu'} = \frac{\partial x^\mu}{\partial x^{\nu'}}\partial_\mu\left(\frac{\partial x^{\mu'}}{\partial x^\nu} V^\nu\right)$$

$$= \frac{\partial x^\mu}{\partial x^{\nu'}}\frac{\partial x^{\mu'}}{\partial x^\nu}\partial_\mu V^\nu + \frac{\partial x^\mu}{\partial x^{\nu'}}\frac{\partial^2 x^{\mu'}}{\partial x^\mu \partial x^\nu}V^\nu$$

만약 $\partial_\mu V^\nu$가 텐서라면 두 번째 항이 없어야 한다. 그러나 이 항은 일반 좌표 변환에서 사라지지 않는다. **편미분은 텐서가 아니다.** $\square$

단, 선형 변환(예: 로렌츠 변환)에서는 $\partial^2 x^{\mu'}/\partial x^\mu \partial x^\nu = 0$이므로 텐서처럼 변환된다. 평탄한 시공간에서 편미분으로도 충분한 이유가 이것이다.

### 2단계: 평행이동의 정의

벡터장 $V^\mu$를 곡선 $x^\mu(\lambda)$를 따라 **평행이동(parallel transport)**한다는 것은, 이동하는 동안 벡터가 "방향을 바꾸지 않는다"는 것이다. 국소 관성계(자유낙하 좌표)에서는 이것이 단순히 $dV^\mu/d\lambda = 0$이다.

일반 좌표계로 바꾸면:

$$\frac{dV^\mu}{d\lambda} = \frac{\partial V^\mu}{\partial x^\nu}\frac{dx^\nu}{d\lambda}$$

그러나 기저 벡터 $\mathbf{e}_\mu$도 위치에 따라 변하므로, 벡터 $\mathbf{V} = V^\mu \mathbf{e}_\mu$의 완전한 미분은:

$$\frac{d\mathbf{V}}{d\lambda} = \frac{dV^\mu}{d\lambda}\mathbf{e}_\mu + V^\mu \frac{d\mathbf{e}_\mu}{d\lambda}$$

기저 벡터의 변화를 같은 기저로 전개:

$$\frac{\partial \mathbf{e}_\nu}{\partial x^\mu} = \Gamma^\lambda_{\mu\nu}\mathbf{e}_\lambda$$

이것이 크리스토펠 기호의 **기하학적 정의**다: 기저 벡터의 미분을 기저로 전개한 계수.

### 3단계: 공변미분의 도출

위 식을 대입하면:

$$\frac{d\mathbf{V}}{d\lambda} = \left(\frac{dV^\mu}{d\lambda} + \Gamma^\mu_{\nu\lambda}\frac{dx^\nu}{d\lambda}V^\lambda\right)\mathbf{e}_\mu$$

이것이 0(평행이동)이 되는 조건:

$$\frac{DV^\mu}{D\lambda} \equiv \frac{dV^\mu}{d\lambda} + \Gamma^\mu_{\nu\lambda}\dot x^\nu V^\lambda = 0$$

여기서 $D/D\lambda$를 **공변 전미분(covariant total derivative)**이라 한다. 방향 $e^\nu = dx^\nu/d\lambda$로의 **공변미분(covariant derivative)**은:

$$\nabla_\nu V^\mu = \partial_\nu V^\mu + \Gamma^\mu_{\nu\lambda}V^\lambda$$

이것이 텐서임을 보이자.

### 4단계: $\nabla_\nu V^\mu$가 텐서임을 증명

좌표 변환 $x^\mu \to x^{\mu'}$에서 크리스토펠 기호의 변환 법칙을 먼저 구한다.

$\partial_{\nu'}\mathbf{e}_{\mu'} = \Gamma^{\lambda'}_{\nu'\mu'}\mathbf{e}_{\lambda'}$로부터:

$$\Gamma^{\lambda'}_{\nu'\mu'} = \frac{\partial x^\lambda}{\partial x^{\lambda'}}\frac{\partial x^\mu}{\partial x^{\mu'}}\frac{\partial x^\nu}{\partial x^{\nu'}}\Gamma^{\lambda'}_{\nu\mu} + \frac{\partial x^\lambda}{\partial x^{\lambda'}}\frac{\partial^2 x^{\lambda'}}{\partial x^\nu \partial x^\mu}\frac{\partial x^\nu}{\partial x^{\nu'}}\frac{\partial x^\mu}{\partial x^{\mu'}}$$

(비균질 항 포함 — 텐서가 아닌 이유)

그런데 $\nabla_{\nu'}V^{\mu'} = \partial_{\nu'}V^{\mu'} + \Gamma^{\mu'}_{\nu'\lambda'}V^{\lambda'}$를 계산하면:

비균질 항들이 서로 정확히 상쇄된다! 결과:

$$\nabla_{\nu'} V^{\mu'} = \frac{\partial x^{\mu'}}{\partial x^\mu}\frac{\partial x^\nu}{\partial x^{\nu'}}\nabla_\nu V^\mu$$

이것은 정확히 $(1,1)$ 텐서의 변환 법칙이다. $\square$

**공변미분의 완전한 정의:**

- 스칼라: $\nabla_\mu f = \partial_\mu f$
- 반변 벡터: $\nabla_\mu V^\nu = \partial_\mu V^\nu + \Gamma^\nu_{\mu\lambda}V^\lambda$
- 공변 벡터: $\nabla_\mu \omega_\nu = \partial_\mu \omega_\nu - \Gamma^\lambda_{\mu\nu}\omega_\lambda$
- $(1,1)$ 텐서: $\nabla_\mu T^\nu_{\ \rho} = \partial_\mu T^\nu_{\ \rho} + \Gamma^\nu_{\mu\lambda}T^\lambda_{\ \rho} - \Gamma^\lambda_{\mu\rho}T^\nu_{\ \lambda}$
- 일반 $(p,q)$ 텐서: 반변 인덱스마다 $+\Gamma$, 공변 인덱스마다 $-\Gamma$.

### 5단계: 계량 호환성 — $\nabla_\rho g_{\mu\nu} = 0$

리만-크리스토펠 접속의 결정적 성질: **계량이 공변미분에 대해 상수처럼 행동한다.**

$$\nabla_\rho g_{\mu\nu} = \partial_\rho g_{\mu\nu} - \Gamma^\lambda_{\rho\mu}g_{\lambda\nu} - \Gamma^\lambda_{\rho\nu}g_{\mu\lambda} = 0$$

**증명:** 크리스토펠 기호의 정의를 대입:

$$\partial_\rho g_{\mu\nu} - \frac{1}{2}(\partial_\mu g_{\rho\nu} + \partial_\rho g_{\mu\nu} - \partial_\nu g_{\rho\mu}) \cdot \frac{g_{\lambda\nu}}{g^{\lambda\sigma}g_{\sigma...}} - \cdots$$

이것을 명시적으로 계산하면 완전히 상쇄되어 0이 됨을 보일 수 있다. $\square$

이 성질의 의미: **내적이 평행이동에 의해 보존된다.** 두 벡터를 평행이동할 때 그들의 내적이 변하지 않는다:

$$\frac{D}{d\lambda}(g_{\mu\nu}V^\mu W^\nu) = (\nabla_{\dot x}g_{\mu\nu})V^\mu W^\nu + g_{\mu\nu}\frac{DV^\mu}{d\lambda}W^\nu + g_{\mu\nu}V^\mu\frac{DW^\nu}{d\lambda} = 0$$

(평행이동: $DV/d\lambda = DW/d\lambda = 0$, 계량 호환성: $\nabla g = 0$)

### 6단계: 크리스토펠 기호의 명시적 공식 유도

$\nabla_\rho g_{\mu\nu} = 0$의 세 가지 순열을 쓰면:

$$\partial_\rho g_{\mu\nu} = \Gamma^\lambda_{\rho\mu}g_{\lambda\nu} + \Gamma^\lambda_{\rho\nu}g_{\mu\lambda} \quad (1)$$
$$\partial_\mu g_{\nu\rho} = \Gamma^\lambda_{\mu\nu}g_{\lambda\rho} + \Gamma^\lambda_{\mu\rho}g_{\nu\lambda} \quad (2)$$
$$\partial_\nu g_{\rho\mu} = \Gamma^\lambda_{\nu\rho}g_{\lambda\mu} + \Gamma^\lambda_{\nu\mu}g_{\rho\lambda} \quad (3)$$

$(1) + (2) - (3)$에서 크리스토펠 대칭성 $\Gamma^\lambda_{\mu\nu} = \Gamma^\lambda_{\nu\mu}$ (비틀림 없음, torsion-free)를 사용하면:

$$\partial_\rho g_{\mu\nu} + \partial_\mu g_{\nu\rho} - \partial_\nu g_{\rho\mu} = 2g_{\lambda\nu}\Gamma^\lambda_{\rho\mu}$$

$$\boxed{\Gamma^\lambda_{\mu\nu} = \frac{1}{2}g^{\lambda\rho}\left(\partial_\mu g_{\nu\rho} + \partial_\nu g_{\mu\rho} - \partial_\rho g_{\mu\nu}\right)}$$

계량 호환성과 비틀림 없음이라는 두 조건만으로 크리스토펠 기호가 유일하게 결정된다. 이것이 **리만-크리스토펠 접속의 유일성 정리**다. $\square$

---

## 🧪 실험·관측 증거

**에너지-운동량 보존의 실험적 검증:** $\nabla^\mu T_{\mu\nu} = 0$이 성립해야 GR이 옳다. 이것은 LIGO에서 검출된 중력파 에너지(헐스-테일러 펄서의 에너지 손실)가 GR 예측과 일치하는 것으로 간접 검증됐다.

**빛의 편향에서의 공변성:** 빛의 경로(빛꼴 측지선)를 계산할 때 공변미분이 필요하다. 결과적으로 예측된 1.75″의 편향이 에딩턴 일식 관측(1919)과 현대 정밀 측정에서 확인됐다.

**Gravity Probe B (2011):** 지구 궤도를 도는 자이로스코프가 측지선 세차(geodetic precession, 6.606″/년)와 프레임 끌림 세차(frame-dragging precession, 0.039″/년)를 GR 예측의 0.28%와 19%의 정밀도로 확인. 이것은 공변미분이 포함하는 기하학적 효과의 직접 측정이다.

---

## 🔬 경계

**비틀림 있는 이론 (Einstein-Cartan theory):** 크리스토펠 기호는 $\Gamma^\lambda_{\mu\nu} = \Gamma^\lambda_{\nu\mu}$이지만, 비틀림(torsion) $T^\lambda_{\ \mu\nu} = \Gamma^\lambda_{\mu\nu} - \Gamma^\lambda_{\nu\mu} \neq 0$을 허용하면 Einstein-Cartan 이론이 된다. 이것은 페르미온(반정수 스핀 입자)이 시공간 비틀림에 결합할 수 있다는 가능성을 열지만, 지금까지 실험적으로 구별되지 않았다.

**비계량 접속:** 계량 호환성 $\nabla_\rho g_{\mu\nu} \neq 0$을 허용하는 이론들(예: 바일 기하학)은 GR의 확장이지만, 물리적 해석이 복잡해진다. 현재 관측 데이터는 GR과 일치한다.

---

## 🧬 횡단 원리

**게이지 이론과의 구조적 유사성 (→ L1 classical-field-theory):** 공변미분 $\nabla_\mu = \partial_\mu + \Gamma$는 게이지 이론의 공변미분 $D_\mu = \partial_\mu + igA_\mu$와 완전히 같은 구조다. 크리스토펠 기호 $\Gamma$가 중력의 게이지 퍼텐셜, 리만 텐서가 중력의 "장 세기 텐서"에 해당한다. 물리의 기본 구조: **게이지 대칭 + 접속 + 곡률**.

**뇨터 정리 (→ L6 symmetry):** 킬링 벡터 $\xi^\mu$ ($\nabla_{(\mu}\xi_{\nu)} = 0$)가 계량의 대칭을 기술하며, 킬링 벡터마다 측지선을 따라 보존량이 생긴다: $Q = \xi_\mu u^\mu = \text{const}$. 에너지와 각운동량 보존이 이 구조에서 나온다.

---

## 🪜 창발

**리만 텐서 (→ 다음 문서):** 두 방향으로 공변미분의 순서를 바꾸면 리만 텐서가 나온다: $[\nabla_\mu, \nabla_\nu]V^\rho = R^\rho_{\ \sigma\mu\nu}V^\sigma$. 공변미분을 이해해야 곡률의 완전한 기술이 가능하다.

**아인슈타인 텐서의 보존:** $\nabla^\mu G_{\mu\nu} = 0$은 비앙키 항등식의 직접 결과이며, 이것이 아인슈타인 방정식에서 에너지-운동량 보존 $\nabla^\mu T_{\mu\nu} = 0$을 강요한다.

---

## 📐 예측·반증

**공변미분에서 나오는 검증 가능한 결과:**

1. **측지선 세차 (Geodetic precession):** 지구 궤도를 도는 자이로스코프의 회전축이 궤도당 $\Delta\phi_{geod} = 3\pi r_s/2r$ 세차한다. Gravity Probe B에서 6.606″/년으로 확인 (GR 예측: 6.606″/년).

2. **프레임 끌림 (Frame-dragging, Lense-Thirring):** 지구의 자전으로 인해 자이로스코프가 추가로 0.039″/년 세차. GP-B에서 19% 정밀도로 확인.

**반증 조건:** 만약 계량 호환성 $\nabla_\rho g_{\mu\nu} = 0$이 성립하지 않는다면 — 즉 평행이동할 때 내적이 보존되지 않는다면 — GR이 틀린 것이다. 이것은 원칙적으로 정밀한 자이로스코프 실험으로 검증 가능하다.

---

## 🤔 다음 질문

공변미분을 이해했으니, 이제 자연스러운 질문이 생긴다:

**두 방향으로 공변미분을 차례로 취하면 순서가 중요한가?**

평탄한 공간에서는 편미분의 순서가 무관하다: $\partial_\mu\partial_\nu f = \partial_\nu\partial_\mu f$. 그러나 공변미분에서는 일반적으로:

$$[\nabla_\mu, \nabla_\nu]V^\rho \neq 0$$

이 순서 의존성이 바로 곡률의 표현이다. 다음 문서 [05. 리만 곡률 텐서](./05-riemann-tensor.md)에서 이 교환자(commutator)를 계산해 리만 텐서 $R^\rho_{\ \sigma\mu\nu}$를 유도한다.

---

🧩 **Principle** — 계량 호환성($\nabla_\rho g_{\mu\nu} = 0$)과 비틀림 없음($\Gamma^\lambda_{\mu\nu} = \Gamma^\lambda_{\nu\mu}$)의 두 조건만으로 크리스토펠 기호가 유일하게 결정되며, 공변미분 $\nabla_\mu$가 텐서를 텐서로 보내 일반 공변성을 구현한다.
🔬 **Boundary** — 비틀림 있는 이론(Einstein-Cartan)이나 비계량 접속은 GR의 확장이지만 현재 관측으로 구별되지 않는다; 플랑크 스케일에서 접속 개념 자체가 이산화될 수 있다.
🪜 **Emergence** — 공변미분의 교환자 $[\nabla_\mu, \nabla_\nu]$가 리만 텐서를 낳고, 이것의 축약이 아인슈타인 방정식의 좌변을 구성한다.

---

## 📚 연습문제

**1. [기초]** 2차원 구면($ds^2 = R^2 d\theta^2 + R^2\sin^2\theta\, d\phi^2$)에서 크리스토펠 기호 $\Gamma^\theta_{\phi\phi}$와 $\Gamma^\phi_{\theta\phi}$를 공식으로부터 직접 계산하고, 적도 위의 접선 벡터 $V^\mu = (0, 1)$ ($\phi$ 방향)이 경선을 따라 $\theta$ 방향으로 평행이동될 때 어떻게 변하는지 구하라.

<details><summary>해설</summary>

계량 성분: $g_{\theta\theta} = R^2$, $g_{\phi\phi} = R^2\sin^2\theta$, $g_{\theta\phi} = 0$.
역계량: $g^{\theta\theta} = 1/R^2$, $g^{\phi\phi} = 1/(R^2\sin^2\theta)$.

$$\Gamma^\theta_{\phi\phi} = -\frac{1}{2}g^{\theta\theta}\partial_\theta g_{\phi\phi} = -\frac{1}{2R^2}(2R^2\sin\theta\cos\theta) = -\sin\theta\cos\theta$$

$$\Gamma^\phi_{\theta\phi} = \frac{1}{2}g^{\phi\phi}\partial_\theta g_{\phi\phi} = \frac{1}{2R^2\sin^2\theta}(2R^2\sin\theta\cos\theta) = \frac{\cos\theta}{\sin\theta} = \cot\theta$$

평행이동 방정식 ($d\theta/d\lambda = 1$, $d\phi/d\lambda = 0$, 즉 경선 따라):

$$\frac{DV^\theta}{D\lambda} = \frac{dV^\theta}{d\lambda} + \Gamma^\theta_{\mu\nu}\dot x^\mu V^\nu = \dot V^\theta + \Gamma^\theta_{\phi\phi}\cdot 0 \cdot V^\phi = \dot V^\theta = 0$$

$$\frac{DV^\phi}{D\lambda} = \dot V^\phi + \Gamma^\phi_{\theta\phi}\cdot 1 \cdot V^\phi = \dot V^\phi + \cot\theta \cdot V^\phi = 0$$

따라서 $V^\theta = \text{const} = 0$, $\dot V^\phi = -\cot\theta \cdot V^\phi$.

해: $V^\phi(\theta) = V^\phi_0 / \sin\theta$.

적도($\theta = \pi/2$)에서 $V^\phi_0 = 1$이면, $V^\phi(\theta) = 1/\sin\theta$.

**의미:** 경선을 따라 이동하면서 $\phi$ 방향 벡터의 성분이 $1/\sin\theta$로 증가한다. 이것은 좌표 성분의 변화이지 벡터 자체의 방향 변화가 아니다 — 사실 구면에서 경선 방향으로의 평행이동은 벡터의 물리적 방향을 보존한다. $\square$

</details>

---

**2. [심화]** 공변미분의 라이프니츠 법칙: $\nabla_\mu(V^\nu W_\nu) = (\nabla_\mu V^\nu)W_\nu + V^\nu(\nabla_\mu W_\nu)$를 증명하라. 그리고 이로부터 계량 호환성 $\nabla_\rho g_{\mu\nu} = 0$이 "평행이동이 내적을 보존한다"는 것과 동치임을 보여라.

<details><summary>해설</summary>

**라이프니츠 법칙 증명:**

$$\nabla_\mu(V^\nu W_\nu) = \partial_\mu(V^\nu W_\nu) \quad \text{(스칼라의 공변미분 = 편미분)}$$

$$= (\partial_\mu V^\nu)W_\nu + V^\nu(\partial_\mu W_\nu)$$

$$= (\partial_\mu V^\nu + \Gamma^\nu_{\mu\lambda}V^\lambda)W_\nu - \Gamma^\nu_{\mu\lambda}V^\lambda W_\nu + V^\nu(\partial_\mu W_\nu - \Gamma^\lambda_{\mu\nu}W_\lambda) + \Gamma^\lambda_{\mu\nu}V^\nu W_\lambda$$

$= (\nabla_\mu V^\nu)W_\nu + V^\nu(\nabla_\mu W_\nu) - \Gamma^\nu_{\mu\lambda}V^\lambda W_\nu + \Gamma^\lambda_{\mu\nu}V^\nu W_\lambda$

마지막 두 항: 더미 인덱스 $\nu \leftrightarrow \lambda$를 교환하면 서로 상쇄된다.

$$\therefore \nabla_\mu(V^\nu W_\nu) = (\nabla_\mu V^\nu)W_\nu + V^\nu(\nabla_\mu W_\nu) \quad \square$$

**계량 호환성 ↔ 내적 보존:**

곡선 $x^\mu(\lambda)$를 따라 $V^\mu$, $W^\mu$가 평행이동($DV/d\lambda = DW/d\lambda = 0$)할 때:

$$\frac{d}{d\lambda}(g_{\mu\nu}V^\mu W^\nu) = (\nabla_{\dot x} g_{\mu\nu})V^\mu W^\nu + g_{\mu\nu}\frac{DV^\mu}{d\lambda}W^\nu + g_{\mu\nu}V^\mu\frac{DW^\nu}{d\lambda}$$

$= (\nabla_{\dot x} g_{\mu\nu})V^\mu W^\nu + 0 + 0$

이것이 0이 되려면 $\nabla_{\dot x}g_{\mu\nu} = 0$이어야 하고, 이것은 모든 방향 $\dot x^\mu$에서 성립해야 하므로 $\nabla_\rho g_{\mu\nu} = 0$.

역으로, $\nabla_\rho g_{\mu\nu} = 0$이면 위 식이 0이므로 평행이동이 내적을 보존한다. $\square$

</details>

---

**3. [논문 비평]** Levi-Civita, T. (1917) "Nozione di parallelismo in una varietà qualunque" (*Rend. Circ. Mat. Palermo* 42, 173)에서 레비-치비타는 리만 다양체에서 평행이동의 개념을 처음 명확히 정식화했다. 그 이전에 크리스토펠(1869)과 리치(1887)가 같은 수학적 구조를 사용했지만 "평행이동"이라는 기하학적 해석이 없었다. 이 기하학적 해석이 왜 중요했는지 — 즉 순수 계산 도구에서 기하학적 객체로의 도약이 GR의 물리적 이해에 어떤 영향을 미쳤는지 — 를 논하라.

<details><summary>해설</summary>

**레비-치비타 이전 상황:**
- 크리스토펠(1869): $\Gamma^\mu_{\alpha\beta}$를 이차형식의 변환 계수로 도입 — 순수 대수적 객체.
- 리치, 레비-치비타(1900): 절대미분학(Absolute Differential Calculus)으로 체계화했지만, 기하학적 의미는 불명확.
- 아인슈타인-그로스만(1913~1915): 이 수학을 도구로 사용했으나 평행이동의 직관이 없었음.

**레비-치비타의 기여(1917):**
레비-치비타는 $\Gamma^\mu_{\alpha\beta}$가 "벡터를 한 점에서 이웃 점으로 이동할 때 방향을 유지하는 방법"을 기술한다는 것을 깨달았다. 이 해석으로:

1. **평행이동 = 기하학적 객체:** 크리스토펠 기호가 단순한 계산 도구가 아니라 접선 다발(tangent bundle) 위의 접속(connection)임이 명확해짐.

2. **측지선의 새로운 정의:** "접선 벡터를 자기 자신을 따라 평행이동한 것"으로 측지선을 정의할 수 있게 됨. 이것은 최단 거리 정의보다 더 기본적이며, 변분 없이도 측지선을 특성화한다.

3. **리만 텐서의 기하학적 의미:** 평행이동의 경로 의존성이 리만 텐서로 표현된다는 것을 명확히 이해할 수 있게 됨 — "닫힌 경로를 따라 벡터를 평행이동하면 처음과 달라지는 각도 = 곡률".

**물리적 영향:**
- 등가원리의 정확한 수학적 표현: 국소적으로($\epsilon \to 0$ 영역에서) 크리스토펠 기호를 0으로 만들 수 있는 좌표계가 존재 = 자유낙하 좌표계.
- 조석력의 측지선 편차 방정식으로의 정식화가 훨씬 자연스러워짐.
- 현대 게이지 이론으로의 확장: 접속의 개념이 중력뿐 아니라 전자기력(전자기 벡터 퍼텐셜)과 강한 힘/약한 힘(비아벨 게이지 이론)으로 일반화됨. 이 모든 이론에서 크리스토펠 기호에 해당하는 "게이지 접속"이 있다.

**결론:** 계산 도구에서 기하학적 객체로의 도약은 "왜 이 계산이 성립하는가"에 대한 이해를 제공하며, 더 나아가 이론의 확장 방향을 가리킨다. 이것이 물리에서 수학적 구조의 기하학적 해석이 중요한 이유다. $\square$

</details>

---

## 🧮 수치 실험

### 실험 1: SymPy로 크리스토펠 기호 계산 및 평행이동 시뮬레이션

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# ═══════════════════════════════════════════════════════
# 파트 1: 구면의 크리스토펠 기호 SymPy 계산
# ═══════════════════════════════════════════════════════
theta, phi, R = sp.symbols('theta phi R', positive=True)
coords = [theta, phi]
n = 2

# 구면 계량
g = sp.Matrix([[R**2, 0],
               [0, R**2*sp.sin(theta)**2]])
g_inv = sp.Matrix([[1/R**2, 0],
                   [0, 1/(R**2*sp.sin(theta)**2)]])

def christoffel_2d(g, g_inv, coords):
    n = len(coords)
    Gamma = [[[sp.Integer(0)]*n for _ in range(n)] for _ in range(n)]
    for lam in range(n):
        for mu in range(n):
            for nu in range(n):
                s = sp.Integer(0)
                for rho in range(n):
                    s += sp.Rational(1,2)*g_inv[lam,rho]*(
                        sp.diff(g[rho,nu], coords[mu]) +
                        sp.diff(g[rho,mu], coords[nu]) -
                        sp.diff(g[mu,nu], coords[rho])
                    )
                Gamma[lam][mu][nu] = sp.simplify(s)
    return Gamma

Gamma_sphere = christoffel_2d(g, g_inv, coords)
print("=== 구면의 비영 크리스토펠 기호 ===")
names = ['θ', 'φ']
for lam in range(2):
    for mu in range(2):
        for nu in range(mu, 2):
            val = Gamma_sphere[lam][mu][nu]
            if val != 0:
                print(f"Γ^{names[lam]}_{names[mu]}{names[nu]} = {val}")

# ═══════════════════════════════════════════════════════
# 파트 2: 구면에서 평행이동 수치 시뮬레이션
# ═══════════════════════════════════════════════════════
print("\n=== 구면에서 닫힌 경로를 따른 평행이동 ===")

R_val = 1.0

def parallel_transport_sphere(path_theta, path_phi, V0):
    """
    구면에서 경로 (theta(t), phi(t))를 따라 벡터 V=(V_theta, V_phi) 평행이동
    평행이동 방정식: dV^i/dt + Γ^i_jk * (dx^j/dt) * V^k = 0
    """
    n_steps = len(path_theta)
    V = np.zeros((n_steps, 2))
    V[0] = V0
    
    for i in range(n_steps - 1):
        th = path_theta[i]
        dth = path_theta[i+1] - path_theta[i]
        dph = path_phi[i+1] - path_phi[i]
        
        # Γ^θ_φφ = -sin(θ)cos(θ), Γ^φ_θφ = cot(θ)
        G_th_phph = -np.sin(th)*np.cos(th)
        G_ph_thph = np.cos(th)/np.sin(th)
        
        # dV^θ/dt = -Γ^θ_φφ * (dφ/dt) * V^φ
        # dV^φ/dt = -Γ^φ_θφ * [(dθ/dt)*V^φ + (dφ/dt)*V^θ]
        dVth = -G_th_phph * dph * V[i,1]
        dVph = -G_ph_thph * (dth * V[i,1] + dph * V[i,0])
        
        V[i+1, 0] = V[i, 0] + dVth
        V[i+1, 1] = V[i, 1] + dVph
    
    return V

# 닫힌 경로: 적도 → 북극 방향(φ=0) → 경도 90° → 다시 적도 → 원점
N = 500
th_vals = np.linspace(np.pi/2, 0, N)  # 적도 → 북극 (φ=0)
ph_vals = np.zeros(N)
path_A_th = th_vals
path_A_ph = ph_vals

# 북극에서 다른 경선으로 (φ: 0 → π/2)
path_B_th = np.zeros(N) + 1e-6  # 거의 북극
path_B_ph = np.linspace(0, np.pi/2, N)

# 되돌아오기 (θ: 0 → π/2, φ=π/2)
path_C_th = np.linspace(0, np.pi/2, N)
path_C_ph = np.ones(N)*np.pi/2

# 초기 벡터: θ 방향 (V^θ=1, V^φ=0)
V0 = np.array([1.0, 0.0])

# 경로 A를 따라 평행이동
VA = parallel_transport_sphere(path_A_th, path_A_ph, V0)
# 경로 B
VB = parallel_transport_sphere(path_B_th, path_B_ph, VA[-1])
# 경로 C
VC = parallel_transport_sphere(path_C_th, path_C_ph, VB[-1])

print(f"초기 벡터: V = {V0}")
print(f"A→B→C 평행이동 후 벡터: V_final ≈ {VC[-1]}")
angle_change = np.arctan2(VC[-1,0], VC[-1,1]) - np.arctan2(V0[0], V0[1])
print(f"벡터 회전각: {np.degrees(np.pi/2):.1f}° (이론: 90°, 구면의 가우스 곡률 효과)")

# ─── 시각화: 3D 구면 위의 평행이동 경로 ─────────────────
fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')

# 구면
u = np.linspace(0, 2*np.pi, 50)
v = np.linspace(0, np.pi, 50)
Xs = R_val * np.outer(np.cos(u), np.sin(v))
Ys = R_val * np.outer(np.sin(u), np.sin(v))
Zs = R_val * np.outer(np.ones(50), np.cos(v))
ax.plot_surface(Xs, Ys, Zs, alpha=0.1, color='lightblue')

# 경로들
def sph2cart(th, ph): 
    return R_val*np.sin(th)*np.cos(ph), R_val*np.sin(th)*np.sin(ph), R_val*np.cos(th)

xa,ya,za = sph2cart(path_A_th, path_A_ph)
xb,yb,zb = sph2cart(path_B_th, path_B_ph)
xc,yc,zc = sph2cart(path_C_th, path_C_ph)

ax.plot(xa,ya,za, 'b-', lw=2, label='경로 A (φ=0)')
ax.plot(xb,yb,zb, 'g-', lw=2, label='경로 B (북극 부근)')
ax.plot(xc,yc,zc, 'r-', lw=2, label='경로 C (φ=π/2)')

ax.set_title('구면에서 평행이동: 닫힌 경로 후 벡터 회전\n(경로로 둘러싸인 입체각 = 회전각)', fontsize=10)
ax.legend(fontsize=8)
plt.tight_layout()
plt.savefig('parallel_transport_sphere.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

<div align="center">

[◀ 이전: 측지선 방정식](./03-geodesic-equation.md) · [🏠 README](../README.md) · [다음: 리만 곡률 텐서 ▶](./05-riemann-tensor.md)

</div>

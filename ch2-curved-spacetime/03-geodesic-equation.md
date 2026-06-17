# ⚛️ 측지선 방정식

*변분 $\delta\!\int ds = 0$ 하나에서 — 뉴턴의 제2법칙도, 행성의 궤도도, 빛의 휘어짐도 나온다.*

---

## 🎯 핵심 질문

**휜 시공간에서 자유 물체(또는 빛)는 어떤 경로를 따르는가?**

평탄한 민코프스키 시공간에서 외력이 없는 입자는 직선으로 이동한다. 이것은 뉴턴의 관성의 법칙과 동치이며, 변분 원리로 보면 "두 점 사이의 시간꼴 간격 $\int ds$를 극대화하는 경로"이기도 하다.

곡률이 있는 시공간에서는 "직선"의 개념을 일반화해야 한다. 이 일반화가 바로 **측지선(geodesic)**이다. 측지선은 스스로 가능한 한 직선을 유지하려는 곡선, 즉 접선 벡터를 자기 자신을 따라 평행이동했을 때 접선 벡터가 변하지 않는 곡선이다.

놀라운 것은 이 직관적인 정의와 변분 원리 $\delta\!\int ds = 0$이 완전히 동치라는 것이다. 그리고 이 방정식에서 나오는 크리스토펠 기호 $\Gamma^\mu_{\alpha\beta}$가 뉴턴의 중력 가속도를 포함한다.

---

## 🌍 어디서 나타나나

**행성의 궤도:** 태양 주위를 도는 행성은 자유낙하 중이다(태양의 중력에 의해 가속되지만 등가원리에 의해 국소 관성계에서는 무중력). 행성이 따르는 경로가 슈바르츠실트 시공간의 측지선이다.

**수성 근일점 이동:** 뉴턴 역학의 순수한 케플러 타원궤도가 아니라, 슈바르츠실트 측지선을 따르기 때문에 근일점이 세차한다(43″/세기).

**빛의 경로:** 빛(광자)도 측지선을 따른다. 단, 빛꼴(null) 측지선 $ds^2 = 0$이다. 태양 근처에서 빛이 1.75″ 휘는 것은 빛꼴 측지선을 따른 결과다.

**GPS:** 위성에서 지상으로 오는 신호(빛)도 측지선을 따른다. 슈바르츠실트 계량의 빛꼴 측지선이 샤피로 시간 지연을 예측한다.

**우주론적 적색편이:** 광자가 팽창하는 우주(FLRW 계량)에서 빛꼴 측지선을 따라 이동하면 파장이 늘어난다 — 우주론적 적색편이.

---

## 🔍 직관의 함정

**함정 1: "측지선은 최단 경로다"**

유클리드 공간에서는 측지선이 최단 경로이지만, 로렌츠 부호를 가진 시공간에서는 시간꼴 측지선이 **최장** 고유시간을 주는 경로다. 쌍둥이 역설에서 여행한 쌍둥이가 더 젊게 돌아오는 것은 여행 경로가 측지선이 아니라(가속이 있으므로) 더 짧은 고유시간을 가지기 때문이다.

**함정 2: "크리스토펠 기호가 중력이다"**

크리스토펠 기호 $\Gamma^\mu_{\alpha\beta}$는 좌표에 의존한다. 평탄한 민코프스키 공간도 곡선 좌표를 쓰면 $\Gamma \neq 0$이 된다(예: 극좌표). 반면 진짜 중력(곡률)은 **리만 텐서**로 표현된다. 국소적으로 자유낙하 좌표를 선택하면 $\Gamma^\mu_{\alpha\beta} = 0$이 되지만, 리만 텐서는 0이 되지 않는다.

**함정 3: "측지선 방정식에서 힘은 없다"**

측지선 방정식 $\ddot x^\mu + \Gamma^\mu_{\alpha\beta}\dot x^\alpha\dot x^\beta = 0$에는 힘 항이 없다. 사과는 힘을 받지 않는다 — 휜 시공간의 측지선을 따라갈 뿐이다. 등가원리의 수학적 표현이 바로 이것이다.

---

## ⚙️ 제1원리 유도

### 목표

계량 $g_{\mu\nu}$가 주어진 시공간에서, 두 점을 잇는 경로 $x^\mu(\lambda)$ 중 고유시간(또는 고유 간격)을 극값으로 만드는 경로를 구한다.

$$\delta \int_A^B ds = \delta \int_A^B \sqrt{-g_{\mu\nu}\, \dot x^\mu \dot x^\nu}\; d\lambda = 0$$

여기서 점은 $d/d\lambda$이고 $\lambda$는 임의의 매개변수다.

### 1단계: 변분 설정

피적분함수를 $\mathcal{L} = \sqrt{-g_{\mu\nu}\dot x^\mu \dot x^\nu}$로 정의하자. 이것은 라그랑지안으로 볼 수 있다. 그러나 제곱근은 계산이 번거로우니, 등가적 문제를 사용한다:

$$\delta \int_A^B \frac{1}{2} g_{\mu\nu}\, \dot x^\mu \dot x^\nu\; d\lambda = 0$$

이것은 $ds = \mathcal{L}\, d\lambda$가 일정한 매개변수화(예: 고유시간 $\lambda = \tau$)에서 동치임을 보일 수 있다. (고유시간으로 매개변수화하면 $g_{\mu\nu}\dot x^\mu \dot x^\nu = -1$이므로 $\mathcal{L} = 1 = \text{const}$, 그러면 $\delta\int\mathcal{L}\, d\tau$와 $\delta\int\mathcal{L}^2 d\tau$는 같은 오일러-라그랑주 방정식을 낳는다.)

새 라그랑지안:

$$L = \frac{1}{2} g_{\mu\nu}(x)\, \dot x^\mu \dot x^\nu$$

### 2단계: 오일러-라그랑주 방정식 적용

오일러-라그랑주 방정식:

$$\frac{d}{d\lambda}\frac{\partial L}{\partial \dot x^\mu} - \frac{\partial L}{\partial x^\mu} = 0$$

각 항을 계산한다.

**첫 번째 항:**

$$\frac{\partial L}{\partial \dot x^\mu} = \frac{1}{2}(g_{\mu\nu}\dot x^\nu + g_{\rho\mu}\dot x^\rho) = g_{\mu\nu}\dot x^\nu$$

($g_{\mu\nu} = g_{\nu\mu}$이므로)

$$\frac{d}{d\lambda}(g_{\mu\nu}\dot x^\nu) = \frac{\partial g_{\mu\nu}}{\partial x^\rho}\dot x^\rho \dot x^\nu + g_{\mu\nu}\ddot x^\nu$$

**두 번째 항:**

$$\frac{\partial L}{\partial x^\mu} = \frac{1}{2}\frac{\partial g_{\rho\nu}}{\partial x^\mu}\dot x^\rho \dot x^\nu$$

### 3단계: 방정식 정리

오일러-라그랑주 방정식을 쓰면:

$$g_{\mu\nu}\ddot x^\nu + \frac{\partial g_{\mu\nu}}{\partial x^\rho}\dot x^\rho \dot x^\nu - \frac{1}{2}\frac{\partial g_{\rho\nu}}{\partial x^\mu}\dot x^\rho \dot x^\nu = 0$$

인덱스 이름을 재정렬한다. $\dot x^\rho \dot x^\nu$에 대한 항들을 묶으면:

$$g_{\mu\nu}\ddot x^\nu + \frac{1}{2}\left(\frac{\partial g_{\mu\nu}}{\partial x^\rho} + \frac{\partial g_{\mu\rho}}{\partial x^\nu} - \frac{\partial g_{\rho\nu}}{\partial x^\mu}\right)\dot x^\rho \dot x^\nu = 0$$

여기서 $\frac{\partial g_{\mu\nu}}{\partial x^\rho}\dot x^\rho \dot x^\nu = \frac{1}{2}\left(\frac{\partial g_{\mu\nu}}{\partial x^\rho} + \frac{\partial g_{\mu\rho}}{\partial x^\nu}\right)\dot x^\rho \dot x^\nu$를 사용했다 ($\dot x^\rho \dot x^\nu$가 $\rho, \nu$에 대해 대칭이므로 반대칭 부분은 사라진다).

### 4단계: 크리스토펠 기호 도입

괄호 안의 식을 크리스토펠 기호로 정의한다:

$$\Gamma_{\mu\rho\nu} \equiv \frac{1}{2}\left(\partial_\rho g_{\mu\nu} + \partial_\nu g_{\mu\rho} - \partial_\mu g_{\rho\nu}\right)$$

$$\Gamma^\lambda_{\rho\nu} = g^{\lambda\mu}\Gamma_{\mu\rho\nu} = \frac{1}{2}g^{\lambda\mu}\left(\partial_\rho g_{\mu\nu} + \partial_\nu g_{\mu\rho} - \partial_\mu g_{\rho\nu}\right)$$

오일러-라그랑주 방정식에 $g^{\lambda\mu}$를 곱하면:

$$\ddot x^\lambda + \Gamma^\lambda_{\rho\nu}\dot x^\rho \dot x^\nu = 0$$

이것이 **측지선 방정식(geodesic equation)**이다. $\square$

$$\boxed{\frac{d^2 x^\mu}{d\lambda^2} + \Gamma^\mu_{\alpha\beta}\frac{dx^\alpha}{d\lambda}\frac{dx^\beta}{d\lambda} = 0}$$

### 5단계: 고유시간 매개변수화 — 뉴턴 극한

시간꼴 측지선에서 고유시간 $\tau$를 사용하면($\lambda = \tau$):

$$\frac{d^2 x^\mu}{d\tau^2} + \Gamma^\mu_{\alpha\beta}\frac{dx^\alpha}{d\tau}\frac{dx^\beta}{d\tau} = 0$$

**뉴턴 극한 ($v \ll c$, 약한 정적 장):**

$v \ll c$이면 $dx^i/d\tau \ll dx^0/d\tau \approx c$. 따라서 $\alpha, \beta \approx 0$만 기여한다:

$$\frac{d^2 x^\mu}{d\tau^2} + \Gamma^\mu_{00}\left(\frac{dt}{d\tau}\right)^2 = 0$$

정적 장에서 $\partial_0 g_{\mu\nu} = 0$이면:

$$\Gamma^\mu_{00} = \frac{1}{2}g^{\mu\rho}(2\partial_0 g_{\rho 0} - \partial_\rho g_{00}) = -\frac{1}{2}g^{\mu\rho}\partial_\rho g_{00}$$

공간 성분만 ($\mu = i$):

$$\Gamma^i_{00} = -\frac{1}{2}\eta^{ij}\partial_j g_{00} \approx -\frac{1}{2}\delta^{ij}\partial_j\left(-1-\frac{2\Phi}{c^2}\right) = \frac{1}{c^2}\partial_i\Phi$$

측지선 방정식 공간 성분:

$$\frac{d^2 x^i}{d\tau^2} = -\Gamma^i_{00}\left(\frac{dt}{d\tau}\right)^2 \approx -\frac{\partial\Phi}{\partial x^i} \cdot \frac{1}{c^2} \cdot c^2 = -\frac{\partial\Phi}{\partial x^i}$$

따라서:

$$\boxed{\mathbf{\ddot r} = -\nabla\Phi}$$

이것이 바로 뉴턴의 중력 법칙이다! 힘이 없는 측지선 방정식이 뉴턴의 관성의 법칙과 중력의 법칙을 동시에 재현한다. $\square$

### 6단계: 빛꼴 측지선 ($ds^2 = 0$)

광자의 경우 고유시간을 매개변수로 쓸 수 없다($d\tau = 0$). 대신 친화 매개변수(affine parameter) $\lambda$를 사용:

$$g_{\mu\nu}\frac{dx^\mu}{d\lambda}\frac{dx^\nu}{d\lambda} = 0 \quad \text{(빛꼴 조건)}$$

측지선 방정식은 형태가 동일하다:

$$\frac{d^2 x^\mu}{d\lambda^2} + \Gamma^\mu_{\alpha\beta}\frac{dx^\alpha}{d\lambda}\frac{dx^\beta}{d\lambda} = 0$$

단지 초기 조건만 빛꼴 조건을 만족해야 한다. 이 방정식이 빛의 경로를 결정하며, 태양 근처에서 1.75″의 편향을 예측한다.

---

## 🧪 실험·관측 증거

**수성 근일점 이동 (43″/세기):** 슈바르츠실트 계량의 시간꼴 측지선에서 Binet 방정식 $u'' + u = GM/L^2 + 3GM u^2$이 나온다. GR 보정항 $3GM u^2$가 궤도당 $\Delta\phi = 6\pi GM/(c^2 a(1-e^2))$의 세차를 준다. 수성의 경우 이것이 43.0″/세기 — 뉴턴으로 설명 불가한 나머지와 정확히 일치한다.

**빛의 편향 (1.75″):** 태양 가장자리를 스치는 빛의 편향각 $\delta = 4GM_\odot/c^2 b \approx 1.75''$. 에딩턴의 1919년 일식 관측이 이를 확인했다(오차 $\sim 20\%$). 현대 전파 천문학으로 $\sim 0.01\%$ 정밀도로 검증.

**빛꼴 측지선의 샤피로 지연:** 태양 근처를 지나는 레이더 신호가 예측보다 늦게 도달한다. 카시니 탐사선(2003) 측정: 예측 대비 $10^{-5}$ 정밀도로 일치.

**LIGO 파형:** 이진 블랙홀 병합에서 나오는 중력파의 처프 파형은 측지선 방정식에서 유도된다. GW150914의 파형이 GR 예측과 완벽히 일치.

---

## 🔬 경계

**특이점 근방:** $r \to 0$(슈바르츠실트 특이점)에서 크리스토펠 기호 발산. 측지선 방정식이 수치적으로 그리고 해석적으로 의미를 잃는다.

**양자 효과:** 플랑크 스케일에서 입자의 경로가 확정되지 않는다. 슈뢰딩거 방정식의 파동함수가 모든 경로의 중첩이듯, 양자 중력에서는 측지선이 경로 적분에서의 "고전적 경로"일 뿐이다.

**회전체 근방 (커 블랙홀):** 커 계량의 측지선은 훨씬 복잡하다. 적도면 밖에서 궤도는 더 이상 닫힌 평면 궤도가 아니다. 프레임 끌림 효과로 공간 방향에 추가적인 크리스토펠 기호가 생긴다.

---

## 🧬 횡단 원리

**최소작용 원리의 가장 순수한 형태 (→ L0 variational):** $\delta\int ds = 0$은 역학에서 $\delta\int L\, dt = 0$과 완전히 같은 구조다. 라그랑지안이 $L = \frac{1}{2}g_{\mu\nu}\dot x^\mu \dot x^\nu$이고 오일러-라그랑주 방정식이 측지선 방정식이다. 크리스토펠 기호는 이 라그랑지안에서 나오는 "위넌 힘(fictitious force)"에 해당한다.

**케플러 법칙의 계승:** 슈바르츠실트 계량의 시간 독립성과 구대칭에서 킬링 벡터 $\partial_t$와 $\partial_\phi$가 에너지 $E = (1-r_s/r)\dot t$와 각운동량 $L = r^2 \dot\phi$를 보존량으로 준다. 이것이 케플러 제2법칙(면적 속도 일정)의 GR 판이다.

**고전 역학과 일반 공변성:** 특수상대론에서 $\ddot x^\mu = 0$ (관성 운동)이 좌표 변환으로 $\ddot x^\mu + \Gamma^\mu_{\alpha\beta}\dot x^\alpha \dot x^\beta = 0$이 된다. 일반 공변성(→ L6 symmetry)은 물리 법칙이 좌표 선택에 무관해야 한다는 원리이며, 측지선 방정식은 그 가장 기본적인 예다.

---

## 🪜 창발

**슈바르츠실트 블랙홀의 궤도 역학 (→ L4 black-holes):** 슈바르츠실트 계량에서 측지선 방정식의 "유효 퍼텐셜" $V_{eff}(r) = -GM/r + L^2/(2r^2) - GML^2/(c^2 r^3)$이 원형 궤도의 가장 안쪽 안정 궤도(ISCO: Innermost Stable Circular Orbit) $r_{ISCO} = 6GM/c^2$를 결정한다. 뉴턴에는 없는 최솟값.

**빛의 구(光球, photon sphere):** 빛꼴 측지선에서 불안정 원형 궤도 $r_{ph} = 3GM/c^2$. 블랙홀 그림자의 경계를 결정한다.

**중력파 처프 (→ Ch5):** 이진 별의 공전 주기가 중력파 복사로 에너지를 잃으면서 줄어든다. 이 과정이 측지선의 변화로 기술되며, 처프 파형 $f(t) \propto (t_c - t)^{-3/8}$으로 나타난다.

---

## 📐 예측·반증

**측지선 방정식으로부터의 정량 예측:**

1. **수성 근일점 이동:** $\Delta\phi = 6\pi GM_\odot / [c^2 a(1-e^2)] = 43.0''$/세기.
   - 수성: $a = 5.79 \times 10^{10}$ m, $e = 0.206$, $T = 87.97$ 일.

2. **태양 가장자리 빛 편향:** $\delta = 4GM_\odot / (c^2 R_\odot) = 1.751''$.

3. **ISCO 반지름 (슈바르츠실트 블랙홀):** $r_{ISCO} = 6GM/c^2$. 블랙홀 질량에서 예측 가능.

**반증 조건:**

- 만약 수성 근일점 이동이 43″/세기가 아니라면(다른 GR 이론에서는 다른 값을 예측), 슈바르츠실트 계량이 틀린 것이다.
- 만약 LIGO의 중력파 파형이 GR 측지선에서 계산된 처프 패턴과 다르다면, GR이 수정되어야 한다.

---

## 🤔 다음 질문

측지선 방정식 $\ddot x^\mu + \Gamma^\mu_{\alpha\beta}\dot x^\alpha\dot x^\beta = 0$에서 크리스토펠 기호 $\Gamma^\mu_{\alpha\beta}$가 핵심 역할을 한다. 그런데:

- **크리스토펠 기호는 벡터를 어떻게 변환하는가?**
- **휜 공간에서 미분은 어떻게 해야 좌표에 무관한 결과를 주는가?**
- **왜 단순한 편미분 $\partial_\mu V^\nu$은 텐서가 아닌가?**

이것이 다음 문서 [04. 텐서와 공변미분](./04-tensors-covariant-derivative.md)의 주제다. 공변미분 $\nabla_\mu$와 크리스토펠 기호의 기하학적 의미를 이해하면, 리만 곡률 텐서가 "두 방향으로 공변미분을 바꿔서 취한 것의 차이"로 자연스럽게 나온다.

---

🧩 **Principle** — $\delta\!\int ds = 0$ 하나에서 측지선 방정식 $\ddot x^\mu + \Gamma^\mu_{\alpha\beta}\dot x^\alpha\dot x^\beta = 0$이 나오며, 이것이 힘 없이 시공간 곡률만으로 모든 자유 운동(행성 궤도, 빛의 경로)을 결정한다.
🔬 **Boundary** — 특이점 근방에서 크리스토펠 기호가 발산하고 측지선이 유한 시간 내에 끝난다; 플랑크 스케일에서는 고전적 경로 개념 자체가 깨진다.
🪜 **Emergence** — 뉴턴 중력($\ddot{\mathbf r} = -\nabla\Phi$), 수성 근일점(43″/세기), 빛의 편향(1.75″), 블랙홀의 ISCO가 모두 이 단일 방정식에서 나온다.

---

## 📚 연습문제

**1. [기초]** 극좌표 $(r, \theta)$에서 2차원 유클리드 평면의 계량은 $ds^2 = dr^2 + r^2 d\theta^2$이다. 크리스토펠 기호 $\Gamma^r_{\theta\theta}$와 $\Gamma^\theta_{r\theta}$를 계산하고, 측지선 방정식으로부터 직선이 극좌표에서 $r(\theta) = r_0/\cos(\theta - \theta_0)$ 형태임을 보여라.

<details><summary>해설</summary>

계량 성분: $g_{rr} = 1$, $g_{\theta\theta} = r^2$, $g_{r\theta} = 0$.
역계량: $g^{rr} = 1$, $g^{\theta\theta} = 1/r^2$.

크리스토펠 공식: $\Gamma^\lambda_{\mu\nu} = \frac{1}{2}g^{\lambda\rho}(\partial_\mu g_{\rho\nu} + \partial_\nu g_{\rho\mu} - \partial_\rho g_{\mu\nu})$

$$\Gamma^r_{\theta\theta} = \frac{1}{2}g^{rr}(2\partial_\theta g_{r\theta} - \partial_r g_{\theta\theta}) = \frac{1}{2}(1)(0 - 2r) = -r$$

$$\Gamma^\theta_{r\theta} = \frac{1}{2}g^{\theta\theta}(\partial_r g_{\theta\theta} + \partial_\theta g_{r\theta} - \partial_\theta g_{r\theta}) = \frac{1}{2r^2}(2r) = \frac{1}{r}$$

나머지 비영 성분: $\Gamma^\theta_{\theta r} = 1/r$ (대칭성), 나머지는 0.

측지선 방정식 ($\lambda$ 매개변수화, 점 = $d/d\lambda$):

$$\ddot r - r\dot\theta^2 = 0$$
$$\ddot\theta + \frac{2}{r}\dot r\dot\theta = 0$$

각운동량 보존: 두 번째 방정식을 보면 $\frac{d}{d\lambda}(r^2\dot\theta) = 2r\dot r\dot\theta + r^2\ddot\theta = 0$이므로 $L = r^2\dot\theta = \text{const}$.

$\theta$를 독립변수로 바꾸면 ($u = 1/r$): $\ddot u + u = 0 \Rightarrow u = A\cos\theta + B\sin\theta \Rightarrow 1/r = A\cos\theta + B\sin\theta$.

$A = \cos\theta_0/r_0$, $B = -\sin\theta_0/r_0$로 놓으면 $r = r_0/\cos(\theta-\theta_0)$ — 이것은 $y = r_0$인 수평선의 극좌표 표현이다. 유클리드 평면의 측지선(직선)이 곡선 좌표에서 이렇게 보인다. $\square$

</details>

---

**2. [심화]** 슈바르츠실트 계량의 적도면($\theta = \pi/2$) 위에서 킬링 벡터 $\xi^\mu = (1,0,0,0)$ (시간 대칭)과 $\psi^\mu = (0,0,0,1)$ (회전 대칭)으로부터 보존량 에너지 $\tilde E$와 각운동량 $\tilde L$:

$$\tilde E = \left(1-\frac{r_s}{r}\right)\frac{dt}{d\tau}, \quad \tilde L = r^2\frac{d\phi}{d\tau}$$

을 유도하고, 이를 $g_{\mu\nu}\dot x^\mu \dot x^\nu = -1$ (시간꼴 조건)에 대입해 유효 퍼텐셜 $V_{eff}(r)$을 구하라.

<details><summary>해설</summary>

킬링 벡터 $k^\mu$가 있으면 측지선을 따라 $k_\mu \dot x^\mu = g_{\mu\nu}k^\mu \dot x^\nu = \text{const}$.

시간 킬링 $\xi^\mu = (1,0,0,0)$:
$$\xi_\mu \dot x^\mu = g_{tt}\dot t = -\left(1-\frac{r_s}{r}\right)\dot t = -\tilde E$$
$$\therefore \tilde E = \left(1-\frac{r_s}{r}\right)\frac{dt}{d\tau}$$

회전 킬링 $\psi^\mu = (0,0,0,1)$ (적도면):
$$\psi_\mu \dot x^\mu = g_{\phi\phi}\dot\phi = r^2\dot\phi = \tilde L$$
$$\therefore \tilde L = r^2\frac{d\phi}{d\tau}$$

시간꼴 조건 $g_{\mu\nu}\dot x^\mu\dot x^\nu = -1$ (단위: $c=1$), $\theta = \pi/2$에서 $\dot\theta = 0$:

$$-\left(1-\frac{r_s}{r}\right)\dot t^2 + \frac{\dot r^2}{1-r_s/r} + r^2\dot\phi^2 = -1$$

$\dot t = \tilde E/(1-r_s/r)$, $\dot\phi = \tilde L/r^2$를 대입:

$$-\frac{\tilde E^2}{1-r_s/r} + \frac{\dot r^2}{1-r_s/r} + \frac{\tilde L^2}{r^2} = -1$$

양변에 $(1-r_s/r)/2$를 곱하고 정리하면:

$$\frac{1}{2}\dot r^2 = \frac{\tilde E^2 - 1}{2} + \frac{GM}{r} - \frac{\tilde L^2}{2r^2} + \frac{GM\tilde L^2}{r^3}$$

유효 퍼텐셜:

$$V_{eff}(r) = -\frac{GM}{r} + \frac{\tilde L^2}{2r^2} - \frac{GM\tilde L^2}{r^3}$$

뉴턴 항($-GM/r + \tilde L^2/2r^2$)에 GR 보정항($-GM\tilde L^2/r^3$)이 추가된 구조. 이 보정항이 수성 근일점 이동과 ISCO를 낳는다. $\square$

</details>

---

**3. [논문 비평]** Einstein, A. (1915) "Erklärung der Perihelbewegung des Merkur aus der allgemeinen Relativitätstheorie" (*Sitzungsber. Preuss. Akad. Wiss.* 831)에서 아인슈타인은 수성의 근일점 이동을 GR로 처음 계산했다. 당시 그가 사용한 근사법(포스트-뉴턴 전개)과 현대적 유효 퍼텐셜 방법을 비교하고, 두 방법이 같은 결과 $\Delta\phi = 6\pi GM/(c^2 a(1-e^2))$를 주는 이유를 설명하라. 이 결과의 물리적 의미 — 왜 GR 보정항이 $1/r^3$에 비례하는가 — 를 논하라.

<details><summary>해설</summary>

**아인슈타인의 1915년 방법:**
아인슈타인은 완전한 장방정식이 없던 시점에(11월 18일 발표, 장방정식은 11월 25일)  궤도 방정식을 포스트-뉴턴(Post-Newtonian) 전개로 계산했다. 구체적으로:

슈바르츠실트 계량(아직 슈바르츠실트 해를 모르던 상태에서 근사적으로)에서 $u = 1/r$에 대한 Binet 방정식:

$$\frac{d^2u}{d\phi^2} + u = \frac{GM}{L^2} + \frac{3GM}{c^2}u^2$$

뉴턴 항: $u_0 = (GM/L^2)(1 + e\cos\phi)$ (타원궤도).

GR 보정: $u = u_0 + u_1$에서 $u_1$은 섭동항:

$$\frac{d^2u_1}{d\phi^2} + u_1 = \frac{3GM}{c^2}u_0^2 \approx \frac{3G^3M^3}{c^2L^4}(1 + 2e\cos\phi + e^2\cos^2\phi)$$

$\cos\phi$에 공명하는 항이 섭동적으로 성장해 $u_1 \sim e\phi\sin\phi$가 된다. 이로부터:

$$\Delta\phi = \frac{6\pi GM}{c^2 L^2/GM} = \frac{6\pi GM}{c^2 a(1-e^2)}$$

**현대적 유효 퍼텐셜 방법:**
유효 퍼텐셜 $V_{eff}(r) = -GM/r + \tilde L^2/(2r^2) - GM\tilde L^2/(c^2 r^3)$에서 궤도 방정식 $d^2u/d\phi^2 + u = GM/\tilde L^2 + 3GMu^2/c^2$가 정확히 같은 Binet 방정식이 나온다.

**두 방법이 같은 이유:**
포스트-뉴턴 전개는 $GM/c^2r \ll 1$ 근사이고, 유효 퍼텐셜도 완전한 측지선 방정식의 정확한 형태를 낮은 에너지/각운동량 근사에서 쓴 것이다. 둘 다 슈바르츠실트 측지선 방정식의 같은 물리를 다른 수학적 도구로 표현한다.

**GR 보정항이 $1/r^3$인 이유:**
- 슈바르츠실트 계량의 $g_{rr}$이 뉴턴과 달리 $\propto 1/(1-r_s/r)$이므로, 이 차이에서 시공간 거리 계산에 $1/r^3$ 보정이 나온다.
- 물리적으로: 뉴턴에서 궤도 에너지는 $E = K + V$이지만, GR에서는 $g_{\mu\nu}\dot x^\mu\dot x^\nu = -1$ 조건에서 "질량 에너지 $mc^2$와 운동 에너지, 중력 퍼텐셜 에너지의 비선형 결합"이 나온다. 이 비선형 결합에서 $GM\tilde L^2/r^3 \propto (GM/r) \times (\tilde L/r)^2$가 나오는데, 이것은 "중력 + 원심력의 GR적 결합"이다.
- 더 깊이: $1/r^3$ 항은 "공간 곡률"의 기여다. 뉴턴에서는 시간 방향 퍼텐셜($g_{00}$)만 있지만, GR에서는 공간 방향 계량 성분($g_{rr}$)도 변하며, 이 공간 곡률이 추가 세차를 낳는다. 실제로 순수 시간 곡률만 있었다면 편향각은 뉴턴의 2배가 아니라 1배였을 것이다. $\square$

</details>

---

## 🧮 수치 실험

### 실험 1: 슈바르츠실트 측지선 — 크리스토펠 기호 SymPy 계산

```python
import sympy as sp
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# ═══════════════════════════════════════════════════════════════
# 파트 1: SymPy로 슈바르츠실트 크리스토펠 기호 자동 계산
# ═══════════════════════════════════════════════════════════════
t, r, theta, phi, M = sp.symbols('t r theta phi M', positive=True)
coords = [t, r, theta, phi]
n = 4

# 슈바르츠실트 계량 (c=G=1 단위)
f = 1 - 2*M/r
g_cov = sp.diag(-f, 1/f, r**2, r**2*sp.sin(theta)**2)
g_inv = sp.diag(-1/f, f, 1/r**2, 1/(r**2*sp.sin(theta)**2))

def christoffel(g, g_inv, coords):
    """크리스토펠 기호 Γ^λ_μν 계산"""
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

Gamma = christoffel(g_cov, g_inv, coords)

print("=== 슈바르츠실트 비영 크리스토펠 기호 ===")
coord_names = ['t', 'r', 'θ', 'φ']
for lam in range(n):
    for mu in range(n):
        for nu in range(mu, n):
            val = Gamma[lam][mu][nu]
            if val != 0:
                print(f"Γ^{coord_names[lam]}_{coord_names[mu]}{coord_names[nu]} = {val}")

# ═══════════════════════════════════════════════════════════════
# 파트 2: SciPy로 수성 근일점 이동 수치 재현
# ═══════════════════════════════════════════════════════════════
print("\n=== 수성 근일점 이동 수치 계산 ===")

# 기하 단위 (G = c = 1), 수성 스케일
GM_val = 1.0          # M = 태양질량 (기하 단위)
# 수성 궤도: a ≈ 0.387 AU, e ≈ 0.206
# 기하 단위에서: a ~ 55 (r_s = 2 단위에서)
L_val = 20.0          # 각운동량

# Binet 방정식: u'' + u = GM/L² + 3GM u²
def binet_rhs(phi, state):
    u, du = state
    return [du, GM_val/L_val**2 + 3*GM_val*u**2 - u]

# 초기 조건: 근일점 u_max에서 출발
u0 = 1/55.0   # 근일점 r = 55 (기하 단위)
sol = solve_ivp(binet_rhs, [0, 50*np.pi], [u0, 0.0],
                rtol=1e-11, atol=1e-13, max_step=0.01, dense_output=True)

phi_vals = np.linspace(0, 50*np.pi, 2000000)
u_vals = sol.sol(phi_vals)[0]

# 근일점 (u 최대) 위치 찾기
peaks_idx = np.where((u_vals[1:-1] > u_vals[:-2]) & 
                     (u_vals[1:-1] > u_vals[2:]))[0] + 1
peak_phis = phi_vals[peaks_idx]
deltas = np.diff(peak_phis) - 2*np.pi

print(f"공전당 세차 (GR): {np.degrees(deltas.mean())*3600:.4f} arcsec/orbit")
print(f"이론값: 6π·GM/L² = {np.degrees(6*np.pi*GM_val/L_val**2)*3600:.4f} arcsec/orbit")

# 뉴턴 비교
def binet_newton(phi, state):
    u, du = state
    return [du, GM_val/L_val**2 - u]  # GR 항 제거

sol_n = solve_ivp(binet_newton, [0, 50*np.pi], [u0, 0.0],
                  rtol=1e-11, atol=1e-13, max_step=0.01, dense_output=True)
u_n = sol_n.sol(phi_vals)[0]
peaks_n = phi_vals[np.where((u_n[1:-1] > u_n[:-2]) & (u_n[1:-1] > u_n[2:]))[0]+1]
print(f"공전당 세차 (뉴턴): {np.degrees(np.diff(peaks_n).mean()-2*np.pi)*3600:.6f} arcsec/orbit")

# ─── 궤도 시각화 ─────────────────────────────────────────────
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 처음 8바퀴
phi_short = np.linspace(0, 8*np.pi, 100000)
u_short = sol.sol(phi_short)[0]
r_gr = 1/u_short
axes[0].plot(r_gr*np.cos(phi_short), r_gr*np.sin(phi_short), 'b-', lw=0.8, label='GR 측지선')
u_n_short = sol_n.sol(phi_short)[0]
r_n = 1/u_n_short
axes[0].plot(r_n*np.cos(phi_short), r_n*np.sin(phi_short), 'r--', lw=0.8, alpha=0.6, label='뉴턴 타원')
axes[0].plot(0, 0, 'yo', ms=8, label='태양')
axes[0].set_aspect('equal')
axes[0].legend(fontsize=8)
axes[0].set_title('GR vs 뉴턴 궤도 비교\n(GR 궤도가 세차함)', fontsize=10)

# 근일점 세차 누적
axes[1].plot(np.arange(len(deltas)), np.degrees(np.cumsum(deltas))*3600, 'b-', lw=2)
axes[1].set_xlabel('공전 횟수')
axes[1].set_ylabel('누적 세차 (arcsec)')
axes[1].set_title('누적 근일점 세차\n(GR 보정항 $3GMu^2$의 효과)', fontsize=10)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('geodesic_perihelion.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

<div align="center">

[◀ 이전: 계량](./02-the-metric.md) · [🏠 README](../README.md) · [다음: 텐서와 공변미분 ▶](./04-tensors-covariant-derivative.md)

</div>

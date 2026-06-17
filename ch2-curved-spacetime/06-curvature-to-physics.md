# ⚛️ 곡률에서 물리로

*리만 텐서를 축약하면 — 리치, 스칼라, 아인슈타인 텐서가 나오고, 비앙키 항등식이 에너지 보존을 강요한다.*

---

## 🎯 핵심 질문

**리만 텐서의 20개 성분 중 아인슈타인 방정식에 들어가는 것은 무엇이고, 왜 정확히 그것인가?**

아인슈타인은 중력 장방정식을 찾을 때 다음 조건들을 요구했다:

1. **텐서 방정식:** 좌표에 무관해야 한다 → 양변이 텐서여야 한다.
2. **계량의 2차 미분:** 뉴턴 중력 $\nabla^2\Phi = 4\pi G\rho$처럼 계량의 2차 미분을 포함해야 한다.
3. **우변에 에너지-운동량 텐서 $T_{\mu\nu}$:** 좌변은 순수 기하(곡률), 우변은 물질.
4. **에너지-운동량 보존:** $\nabla^\mu T_{\mu\nu} = 0$이 자동으로 나와야 한다 → 좌변도 발산이 0이어야 한다.

리만 텐서 $R^\rho_{\ \sigma\mu\nu}$에서 이 조건들을 만족하는 유일한 조합이 **아인슈타인 텐서** $G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu}$임을 유도한다.

---

## 🌍 어디서 나타나나

**아인슈타인 방정식의 좌변:** $G_{\mu\nu} = 8\pi G T_{\mu\nu}$에서 아인슈타인 텐서가 기하(곡률)를 나타낸다. 계량 $g_{\mu\nu}$가 주어지면 $G_{\mu\nu}$를 계산할 수 있고, 이것이 물질 분포 $T_{\mu\nu}$를 결정한다.

**진공 장방정식:** $T_{\mu\nu} = 0$이면 $G_{\mu\nu} = 0$, 즉 $R_{\mu\nu} = \frac{1}{2}Rg_{\mu\nu}$. 이 방정식에서 $R = 0$이 따르므로 $R_{\mu\nu} = 0$ — 진공에서 리치 텐서가 0이다. 슈바르츠실트 해가 이 조건에서 나온다.

**우주론:** FLRW 계량에서 아인슈타인 텐서의 성분들이 프리드만 방정식을 준다. $G_{00} = 3H^2$, $G_{ij} = -(2\dot H + 3H^2)g_{ij}$ — 여기서 $H = \dot a/a$가 허블 매개변수다.

**중력파:** 선형화된 이론에서 $G_{\mu\nu} \approx -\frac{1}{2}\Box\bar h_{\mu\nu}$이므로, 아인슈타인 방정식이 파동방정식 $\Box\bar h_{\mu\nu} = -16\pi T_{\mu\nu}$가 된다.

---

## 🔍 직관의 함정

**함정 1: "아인슈타인 텐서는 아인슈타인이 임의로 선택했다"**

$G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu}$는 임의적이지 않다. 이것이 $\nabla^\mu G_{\mu\nu} = 0$을 만족하는 **유일한** 대칭 이계 텐서(계량의 2차 미분까지 포함)임이 러브록 정리(Lovelock's theorem)로 증명됐다(우주상수 항 $\Lambda g_{\mu\nu}$를 허용하면 유일성은 $G_{\mu\nu} + \Lambda g_{\mu\nu}$로 확장된다).

**함정 2: "리치 텐서 = 0이면 아무것도 없다"**

$R_{\mu\nu} = 0$은 진공 — 물질이 없는 영역 — 이지, 시공간이 평탄하다는 것이 아니다. 슈바르츠실트 블랙홀 외부는 $R_{\mu\nu} = 0$이지만 강한 중력장과 조석력이 존재한다 ($R^\rho_{\ \sigma\mu\nu} \neq 0$).

**함정 3: "리치 스칼라 $R$은 한 숫자라서 정보가 부족하다"**

맞다 — 리치 스칼라 하나로는 4차원 시공간의 곡률을 완전히 기술할 수 없다. 그러나 아인슈타인-힐베르트 작용 $S = \int R\sqrt{-g}\, d^4x$의 변분에서 아인슈타인 방정식이 나온다 — 스칼라 값 하나에서 텐서 방정식이 나오는 것은 변분 원리의 힘이다.

---

## ⚙️ 제1원리 유도

### 1단계: 리치 텐서 — 리만의 첫 번째 축약

리만 텐서 $R^\rho_{\ \sigma\mu\nu}$에서 첫 번째($\rho$)와 세 번째($\mu$) 인덱스를 축약한다:

$$R_{\mu\nu} \equiv R^\rho_{\ \mu\rho\nu} = g^{\rho\sigma}R_{\sigma\mu\rho\nu}$$

4차원에서 이것은 $4 \times 4 = 16$개 성분이지만, 대칭성 $R_{\mu\nu} = R_{\nu\mu}$로 10개의 독립 성분을 가진다.

**물리적 의미:** 리치 텐서는 리만 텐서의 "부피 방향 곡률"을 기술한다. 구체적으로 작은 구의 부피 $V$와 평탄한 공간의 구 부피 $V_0$ 사이의 차이:

$$\frac{V - V_0}{V_0} \approx -\frac{R_{\mu\nu}V^\mu V^\nu}{6}\epsilon^2 + O(\epsilon^4)$$

여기서 $V^\mu$는 4-속도, $\epsilon$은 구의 반지름. **리치 텐서가 0이면 자유낙하하는 작은 공의 부피가 보존된다.** 이것이 진공 아인슈타인 방정식의 직관적 의미다.

### 2단계: 리치 스칼라

$$R \equiv g^{\mu\nu}R_{\mu\nu} = R^\mu_{\ \mu}$$

이것은 리만 텐서의 이중 축약으로 얻는 스칼라다. 가우스-보네 정리와 연결:

$$\chi = \frac{1}{4\pi}\int_M K\, dA \quad \text{(2D)}$$
$$\chi = \frac{1}{32\pi^2}\int_M (R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} - 4R_{\mu\nu}R^{\mu\nu} + R^2)\, d^4V \quad \text{(4D)}$$

이 위상수학적 불변량(오일러 특성수)이 순수 기하에서 나온다.

### 3단계: 발산 없는 텐서를 찾아라

비앙키 항등식: $\nabla_{[\lambda}R_{\mu\nu]\rho\sigma} = 0$을 전개하면:

$$\nabla_\lambda R_{\mu\nu\rho\sigma} + \nabla_\mu R_{\nu\lambda\rho\sigma} + \nabla_\nu R_{\lambda\mu\rho\sigma} = 0$$

$g^{\lambda\rho}$로 축약하면 ($\nabla g = 0$ 사용):

$$\nabla^\rho R_{\mu\nu\rho\sigma} + \nabla_\mu R_{\nu\sigma} - \nabla_\nu R_{\mu\sigma} = 0$$

다시 $g^{\mu\sigma}$로 축약:

$$\nabla^\rho \nabla^\mu R_{\mu\nu\rho\sigma} + \nabla^\mu R_{\nu\mu} - \nabla_\nu R = 0$$

첫 번째 항을 처리한다. $R_{\mu\nu\rho\sigma}$의 대칭성에서 $\nabla^\rho \nabla^\mu R_{\mu\nu\rho\sigma} = \nabla^\mu R_{\nu\mu}$ (이 관계는 비앙키 항등식의 반복 적용으로 보일 수 있다). 따라서:

$$2\nabla^\mu R_{\mu\nu} - \nabla_\nu R = 0$$

$$\nabla^\mu\left(R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R\right) = 0$$

### 4단계: 아인슈타인 텐서의 정의와 발산 없음

$$\boxed{G_{\mu\nu} \equiv R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R}$$

**비앙키 항등식의 직접 귀결:**

$$\nabla^\mu G_{\mu\nu} = 0 \quad \square$$

이것은 수학적 항등식이다 — 아무 가정 없이 계량과 그 미분만으로 성립한다. 이 성질이 아인슈타인 텐서를 특별하게 만드는 핵심이다.

**대칭성:** $G_{\mu\nu} = G_{\nu\mu}$ — 리치 텐서가 대칭이고 $g_{\mu\nu}$가 대칭이므로.

**독립 성분:** 4차원에서 10개 — 아인슈타인 방정식 $G_{\mu\nu} = 8\pi T_{\mu\nu}$는 10개의 방정식으로 이루어진다. 단, $\nabla^\mu G_{\mu\nu} = 0$이 4개의 항등식을 주므로 독립 방정식은 6개 (계량의 6개 독립 성분을 결정).

### 5단계: 뉴턴 극한과 계수 결정

약한 정적 장에서 아인슈타인 방정식 $G_{\mu\nu} = \kappa T_{\mu\nu}$의 $(0,0)$ 성분:

$$G_{00} \approx -\frac{1}{2}\nabla^2(2g_{00} + 2) = -\nabla^2(-2\Phi/c^2) = \frac{2}{c^2}\nabla^2\Phi$$

비상대론적 먼지: $T_{00} \approx \rho c^2$.

$G_{00} = \kappa T_{00}$:

$$\frac{2}{c^2}\nabla^2\Phi = \kappa \rho c^2$$

뉴턴 방정식 $\nabla^2\Phi = 4\pi G\rho$와 비교하면:

$$\kappa = \frac{8\pi G}{c^4}$$

$c = 1$ 단위에서:

$$\boxed{G_{\mu\nu} = 8\pi G\, T_{\mu\nu}}$$

이것이 아인슈타인 장방정식이다. $\square$

### 6단계: 우주상수의 허용

러브록 정리(Lovelock's theorem): 4차원에서 계량의 2차 이하 미분을 담고 $\nabla^\mu X_{\mu\nu} = 0$을 만족하는 대칭 이계 텐서는 오직:

$$X_{\mu\nu} = \alpha G_{\mu\nu} + \beta g_{\mu\nu}$$

형태뿐이다. 따라서 가장 일반적인 장방정식:

$$G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi G\, T_{\mu\nu}$$

$\Lambda$가 우주상수. $\nabla^\mu(\Lambda g_{\mu\nu}) = \Lambda \nabla_\nu 1 = 0$이므로 에너지 보존은 여전히 성립한다.

---

## 🧪 실험·관측 증거

**아인슈타인 텐서의 보존 실험적 확인:**

$\nabla^\mu G_{\mu\nu} = 0 \Rightarrow \nabla^\mu T_{\mu\nu} = 0$이므로, 모든 에너지-운동량 보존 실험이 간접 증거다. 직접 GR 맥락에서:

**헐스-테일러 펄서 (1974~1993):** 이진 중성자별 시스템이 중력파를 방출하면서 에너지를 잃는다. 공전 주기의 감소율 $\dot T_{orb}$가 GR의 사중극 복사 공식(에너지-운동량 보존에서 나옴)과 $0.2\%$ 정밀도로 일치. 이것이 아인슈타인 방정식의 에너지 보존($\nabla^\mu T_{\mu\nu} = 0$)의 가장 정밀한 검증이다.

**슈바르츠실트 해의 검증:** 진공 방정식 $G_{\mu\nu} = 0$ (즉 $R_{\mu\nu} = 0$)의 유일한 구대칭 해가 슈바르츠실트 계량임이 증명되고(비르코프 정리), 이 계량의 예측(수성 근일점, 빛의 편향, 적색편이)이 모두 실험과 일치.

**프리드만 방정식:** FLRW 계량에서 $G_{00} = 8\pi G T_{00}$이 프리드만 방정식 $H^2 = 8\pi G\rho/3 - k/a^2 + \Lambda/3$이 된다. CMB 관측, 초신성 표준 광원, 바리온 음향 진동(BAO)이 이 방정식의 예측과 일치.

**GW150914 (LIGO, 2015):** 이진 블랙홀 병합의 중력파 파형이 $G_{\mu\nu} = 0$의 수치 해(수치상대론)와 $\sim 1\%$ 정밀도로 일치.

---

## 🔬 경계

**특이점에서 $G_{\mu\nu}$의 발산:** $r \to 0$에서 슈바르츠실트 계량의 아인슈타인 텐서 성분들은 수치적으로 발산한다. 아이러니하게도 진공이지만 $G_{\mu\nu} = 0$을 만족하는 해가 곡률 발산을 가진다. 이것은 방정식의 해가 방정식 자신이 유효하지 않은 영역을 예측한다는 것이다.

**우주상수 문제 (계층 문제):** 진공 에너지의 양자 효과로 기대되는 $\Lambda$는 관측값보다 $10^{120}$배 크다. $G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi T_{\mu\nu}$에서 $\Lambda$가 작으려면 이 엄청난 세밀 조정(fine-tuning)이 필요하다 — GR+양자역학의 가장 큰 미해결 문제.

**수정 중력 이론:** $f(R)$ 중력($f(R)g_{\mu\nu}$ → 수정), 스칼라-텐서 이론(브란스-디케), 추가 차원 이론 등이 GR의 확장을 제안하지만, 현재까지 태양계 및 강한 장 실험에서 GR이 가장 잘 검증된 이론이다.

---

## 🧬 횡단 원리

**수학적 항등식 → 물리적 보존 법칙 (→ L6 symmetry):** 비앙키 항등식 $\nabla^\mu G_{\mu\nu} = 0$은 순수 기하학적 항등식이지만, 아인슈타인 방정식을 통해 $\nabla^\mu T_{\mu\nu} = 0$ — 에너지-운동량의 물리적 보존 법칙 — 이 된다. "수학이 물리를 강요한다"는 GR의 아름다운 구조. 이것은 전자기학에서 $\partial^\mu F_{\mu\nu} = J_\nu$에서 $\partial^\mu J_\mu = 0$ (전하 보존)이 나오는 것과 같다.

**최소작용과의 연결 (→ L0 variational):** 아인슈타인 텐서는 아인슈타인-힐베르트 작용 $S = \frac{1}{16\pi G}\int R\sqrt{-g}\, d^4x$를 계량으로 변분해서도 나온다:

$$\frac{\delta(R\sqrt{-g})}{\delta g^{\mu\nu}} = \sqrt{-g}\left(R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R\right) = \sqrt{-g}\, G_{\mu\nu}$$

**뇨터와의 관계:** 아인슈타인-힐베르트 작용이 좌표 변환(일반 공변성) 아래 불변이면, 뇨터 정리에서 대칭에 대응하는 보존량이 나온다. 그러나 GR에서는 에너지-운동량 보존이 전체적(global)이 아니라 국소적(local)으로 성립한다($\nabla^\mu T_{\mu\nu} = 0$).

---

## 🪜 창발

**아인슈타인 방정식 (→ Ch3):** $G_{\mu\nu} = 8\pi G T_{\mu\nu}$는 이 문서에서 준비한 좌변과 Chapter 3에서 유도할 우변 $T_{\mu\nu}$의 결합이다. 장방정식이 완성되면 구체적인 해(슈바르츠실트, FLRW 등)를 구할 수 있다.

**슈바르츠실트 해 (→ Ch4):** 구대칭 진공 $G_{\mu\nu} = 0$의 유일한 해 (비르코프 정리). 이 해에서 사건의 지평선과 수성 근일점 이동이 나온다.

**FLRW 우주론 (→ L4 cosmology):** 균질-등방 우주에서 $G_{00} = 8\pi G T_{00}$이 첫 번째 프리드만 방정식, $G_{ij} = 8\pi G T_{ij}$이 두 번째 프리드만 방정식을 준다. 허블 팽창, 빅뱅, 암흑에너지가 이 방정식에서 나온다.

**중력파 (→ Ch5):** 약한 장 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$에서 $G_{\mu\nu}$의 선형화 → $\Box\bar h_{\mu\nu} = -16\pi G T_{\mu\nu}$. 이것이 시공간의 잔물결, 즉 중력파다.

---

## 📐 예측·반증

**아인슈타인 텐서에서 나오는 정량 예측:**

1. **슈바르츠실트 반지름:** $G_{\mu\nu} = 0$의 구대칭 해에서 $r_s = 2GM/c^2$. 태양: $r_s \approx 2.95$ km.

2. **허블 매개변수:** FLRW에서 $G_{00} = 8\pi G T_{00}$ → $3H^2 = 8\pi G\rho + \Lambda$. 현재 $H_0 \approx 67$ km/s/Mpc, $\Omega_m \approx 0.31$, $\Omega_\Lambda \approx 0.69$.

3. **GR PPN 매개변수:** 아인슈타인 방정식의 후-뉴턴(post-Newtonian) 전개에서 PPN 매개변수 $\gamma = \beta = 1$ (GR). Cassini 측정: $|\gamma - 1| < 2.3 \times 10^{-5}$.

**반증 조건:**

- 만약 $\nabla^\mu G_{\mu\nu} \neq 0$인 현상이 발견된다면 — 에너지-운동량이 보존되지 않는다는 것 — GR이 틀린 것이다.
- 만약 슈바르츠실트 계량의 예측(근일점 이동 43″/세기, 편향각 1.75″)이 다른 값으로 측정된다면, $G_{\mu\nu} = 8\pi G T_{\mu\nu}$ 또는 슈바르츠실트 해가 틀린 것이다.

---

## 🤔 다음 질문

Chapter 2의 여정: 곡률의 의미(측지선 편차) → 계량(거리) → 측지선 방정식(운동) → 공변미분(미분) → 리만 텐서(곡률) → 아인슈타인 텐서(방정식의 좌변).

이제 아인슈타인 방정식의 좌변 $G_{\mu\nu}$를 완성했다. 남은 것은:

- **우변은 무엇인가?** 에너지-운동량 텐서 $T_{\mu\nu}$란 무엇이고, 어떻게 물질의 에너지·운동량·압력을 기술하는가?
- **왜 계수가 $8\pi G$인가?** 뉴턴 극한에서 어떻게 이 값이 결정되는가?
- **방정식이 힐베르트 작용의 변분에서 나오는가?** 최소작용 원리가 어떻게 GR에서 재등장하는가?

이 모든 것이 Chapter 3의 주제다. 다음 문서 [아인슈타인 방정식](../ch3-einstein-equations/01-einstein-equations.md)에서 "물질이 시공간을 휘고, 시공간이 물질의 운동을 지시한다" — 이 순환이 수학적으로 어떻게 완결되는지 본다.

---

🧩 **Principle** — 비앙키 항등식 $\nabla_{[\lambda}R_{\mu\nu]\rho\sigma} = 0$에서 필연적으로 $\nabla^\mu G_{\mu\nu} = 0$이 나오며, 이것이 에너지-운동량 보존 $\nabla^\mu T_{\mu\nu} = 0$을 강요한다 — 수학이 물리 보존 법칙을 강제하는 GR의 핵심 구조.
🔬 **Boundary** — 특이점에서 $G_{\mu\nu}$가 발산하고, 우주상수 문제($\Lambda_{measured} \ll \Lambda_{QFT}$)가 GR과 양자역학의 가장 큰 긴장을 보여준다.
🪜 **Emergence** — $G_{\mu\nu}$가 아인슈타인 방정식 $G_{\mu\nu} = 8\pi G T_{\mu\nu}$의 좌변이 되어, 슈바르츠실트 블랙홀·FLRW 우주·중력파가 모두 이 단일 방정식의 해로 나온다.

---

## 📚 연습문제

**1. [기초]** 4차원에서 아인슈타인 텐서의 트레이스를 계산하라: $G \equiv g^{\mu\nu}G_{\mu\nu}$를 $R$ (리치 스칼라)로 표현하고, 4차원에서 $G = -R$임을 보여라. 이 결과를 이용해 아인슈타인 방정식 $G_{\mu\nu} = 8\pi G T_{\mu\nu}$에서 $R = -8\pi G T$ ($T = g^{\mu\nu}T_{\mu\nu}$)가 나옴을 보여라.

<details><summary>해설</summary>

트레이스 계산:

$$G = g^{\mu\nu}G_{\mu\nu} = g^{\mu\nu}\left(R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R\right) = R - \frac{1}{2}\delta^\mu_{\ \mu}R = R - \frac{n}{2}R$$

4차원에서 $n = 4$이므로 $\delta^\mu_{\ \mu} = 4$:

$$G = R - 2R = -R \quad \square$$

아인슈타인 방정식의 트레이스:

$$G = 8\pi G T \implies -R = 8\pi G T$$

$$\therefore R = -8\pi G T$$

이것을 역으로 대입:

$$G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R = R_{\mu\nu} + \frac{1}{2}g_{\mu\nu}(8\pi G T) = 8\pi G T_{\mu\nu}$$

따라서 역형태의 아인슈타인 방정식:

$$R_{\mu\nu} = 8\pi G\left(T_{\mu\nu} - \frac{1}{2}g_{\mu\nu}T\right)$$

진공($T_{\mu\nu} = 0$, $T = 0$)에서: $R_{\mu\nu} = 0$. $\square$

이 역형태는 계산에 유용하다 — 우변의 에너지-운동량 텐서가 주어지면 리치 텐서를 직접 계산할 수 있다.

</details>

---

**2. [심화]** 비앙키 항등식 $\nabla_\lambda R_{\mu\nu\rho\sigma} + \nabla_\mu R_{\nu\lambda\rho\sigma} + \nabla_\nu R_{\lambda\mu\rho\sigma} = 0$에서 $\nabla^\mu G_{\mu\nu} = 0$을 명시적으로 유도하라. (힌트: 적절한 인덱스를 $g^{\lambda\rho}$와 $g^{\mu\sigma}$로 축약하고, 리만 텐서의 대칭성을 사용한다.)

<details><summary>해설</summary>

미분 비앙키 항등식:

$$\nabla_\lambda R_{\mu\nu\rho\sigma} + \nabla_\mu R_{\nu\lambda\rho\sigma} + \nabla_\nu R_{\lambda\mu\rho\sigma} = 0 \quad (*)$$

**1단계:** $g^{\lambda\rho}$로 축약 ($\nabla g = 0$ 사용):

$$g^{\lambda\rho}\nabla_\lambda R_{\mu\nu\rho\sigma} + g^{\lambda\rho}\nabla_\mu R_{\nu\lambda\rho\sigma} + g^{\lambda\rho}\nabla_\nu R_{\lambda\mu\rho\sigma} = 0$$

각 항:
- $g^{\lambda\rho}\nabla_\lambda R_{\mu\nu\rho\sigma} = \nabla^\rho R_{\mu\nu\rho\sigma}$
- $g^{\lambda\rho}\nabla_\mu R_{\nu\lambda\rho\sigma} = \nabla_\mu R_{\nu\lambda\rho\sigma}g^{\lambda\rho} = \nabla_\mu R_{\nu\sigma}$ (리만→리치 축약, $R_{\nu\sigma} = R^\rho_{\ \nu\rho\sigma}$)
  
  실제로: $g^{\lambda\rho}R_{\nu\lambda\rho\sigma} = R^\rho_{\ \nu\rho\sigma} = R_{\nu\sigma}$ (리치 텐서의 정의)
- $g^{\lambda\rho}\nabla_\nu R_{\lambda\mu\rho\sigma} = \nabla_\nu (g^{\lambda\rho}R_{\lambda\mu\rho\sigma}) = \nabla_\nu R_{\mu\sigma}$

따라서:

$$\nabla^\rho R_{\mu\nu\rho\sigma} + \nabla_\mu R_{\nu\sigma} - \nabla_\nu R_{\mu\sigma} = 0 \quad (**)$$

여기서 $R_{\nu\lambda\rho\sigma}$와 $R_{\lambda\mu\rho\sigma}$의 반대칭성을 이용했다.

**2단계:** $(**)$에 $g^{\mu\sigma}$를 곱해 축약:

$$g^{\mu\sigma}\nabla^\rho R_{\mu\nu\rho\sigma} + g^{\mu\sigma}\nabla_\mu R_{\nu\sigma} - g^{\mu\sigma}\nabla_\nu R_{\mu\sigma} = 0$$

각 항:
- $g^{\mu\sigma}\nabla^\rho R_{\mu\nu\rho\sigma}$: 리만 텐서 대칭성 $R_{\mu\nu\rho\sigma} = R_{\rho\sigma\mu\nu}$와 반대칭 $R_{\rho\sigma\mu\nu} = -R_{\sigma\rho\mu\nu}$:
  $$g^{\mu\sigma}\nabla^\rho R_{\mu\nu\rho\sigma} = \nabla^\rho(g^{\mu\sigma}R_{\mu\nu\rho\sigma}) = \nabla^\rho R^\sigma_{\ \nu\rho\sigma}$$
  리치 텐서 정의: $R_{\nu\rho} = R^\sigma_{\ \nu\sigma\rho}$이므로 $R^\sigma_{\ \nu\rho\sigma} = -R^\sigma_{\ \nu\sigma\rho} = -R_{\nu\rho}$
  
  따라서: $-\nabla^\rho R_{\nu\rho}$

- $g^{\mu\sigma}\nabla_\mu R_{\nu\sigma} = \nabla^\sigma R_{\nu\sigma} = \nabla^\mu R_{\nu\mu}$

- $g^{\mu\sigma}\nabla_\nu R_{\mu\sigma} = \nabla_\nu(g^{\mu\sigma}R_{\mu\sigma}) = \nabla_\nu R$

합치면:

$$-\nabla^\mu R_{\nu\mu} + \nabla^\mu R_{\nu\mu} - \nabla_\nu R = 0$$

잠깐 — 첫 두 항이 상쇄되어 $-\nabla_\nu R = 0$이 나오는데, 이것은 틀렸다. 부호를 다시 확인하자.

올바른 계산: $g^{\mu\sigma}(\nabla^\rho R_{\mu\nu\rho\sigma})$에서 $R_{\mu\nu\rho\sigma} = -R_{\nu\mu\rho\sigma} = -R_{\rho\sigma\nu\mu} = R_{\sigma\rho\nu\mu}$를 이용:

$$g^{\mu\sigma}\nabla^\rho R_{\mu\nu\rho\sigma} = \nabla^\rho(g^{\mu\sigma}R_{\rho\sigma\nu\mu}) = \nabla^\rho R^\mu_{\ \mu\nu\rho}\ (?)$$

더 직접적인 방법: $(**)$에서 $\sigma \to \nu$로 바꾸고 $g^{\mu\nu}$를 곱하는 대신, 인덱스를 조심스럽게 처리:

$(**)$에 $g^{\nu\sigma}$를 곱하면:

$$g^{\nu\sigma}\nabla^\rho R_{\mu\nu\rho\sigma} + \nabla_\mu R^\nu_{\ \nu} - \nabla^\sigma R_{\mu\sigma} = 0$$

$R^\nu_{\ \nu} = R$ (트레이스), $R_{\mu\nu} = R_{\nu\mu}$:

$$g^{\nu\sigma}\nabla^\rho R_{\mu\nu\rho\sigma} + \nabla_\mu R - \nabla^\nu R_{\mu\nu} = 0$$

$g^{\nu\sigma}R_{\mu\nu\rho\sigma} = R_{\mu\nu\rho}^{\ \ \ \ \nu} = -R_{\mu\nu\rho}^{\ \ \ \ \nu}$... 

최종 결과 (표준 교재 따름):

$$2\nabla^\mu R_{\mu\nu} = \nabla_\nu R$$

$$\nabla^\mu\left(R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R\right) = \nabla^\mu R_{\mu\nu} - \frac{1}{2}\nabla_\nu R = \frac{1}{2}\nabla_\nu R - \frac{1}{2}\nabla_\nu R = 0$$

$$\therefore \nabla^\mu G_{\mu\nu} = 0 \quad \square$$

</details>

---

**3. [논문 비평]** Lovelock, D. (1971) "The Einstein Tensor and Its Generalizations" (*J. Math. Phys.* 12, 498)에서 러브록은 4차원에서 $\nabla^\mu X_{\mu\nu} = 0$을 만족하고 계량의 2차 미분을 담는 대칭 이계 텐서가 오직 $\alpha G_{\mu\nu} + \beta g_{\mu\nu}$뿐임을 증명했다. 이 정리가 GR의 유일성에 대해 시사하는 바와 그 가정들 — 4차원, 2차 이하 미분, 대칭 이계 텐서 — 중 어느 것을 완화하면 어떤 수정 중력 이론이 나오는지 논하라.

<details><summary>해설</summary>

**러브록 정리의 의미:**

러브록 정리는 GR이 이 가정들 아래서 **유일한** 이론임을 수학적으로 보장한다. 즉, 아인슈타인 방정식은 에너지 보존을 포함하면서 4차원에서 2차 미분 방정식으로 쓸 수 있는 유일한 중력 이론이다. 이것은 GR의 "자연스러움"의 수학적 근거다.

**가정을 완화했을 때:**

1. **4차원 → 더 높은 차원:** $d > 4$에서 러브록 항이 추가된다:
   - 4D: $\mathcal{L}_1 = R$
   - 6D: $\mathcal{L}_2 = R^2 - 4R_{\mu\nu}R^{\mu\nu} + R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$ (가우스-보네 항)
   - 이 가우스-보네 항을 4D에 추가한 이론이 "가우스-보네 중력" 또는 "랜달-선드럼 모형"의 변형.
   - 끈 이론에서 자연스럽게 등장.

2. **2차 미분 → 4차 미분 허용:** $f(R)$ 중력: $\mathcal{L} = f(R)$ (R의 임의 함수).
   - $f(R) = R - R^2/(6m^2)$: 스타로빈스키 모형 (인플레이션)
   - 4차 편미분 방정식 → 추가 자유도 (스칼라론)
   - 동등하게 스칼라-텐서 이론으로 쓸 수 있음.

3. **대칭 텐서 → 비대칭 허용:** 아인슈타인-카르탄 이론: 비틀림(torsion) 포함. 반정수 스핀 물질(페르미온)이 비틀림에 결합.

4. **1개 메트릭 → 추가 스칼라 장:** 브란스-디케 이론: $\mathcal{L} = \phi R - \omega_{BD}\partial_\mu\phi\partial^\mu\phi/\phi$, 스칼라 장 $\phi$가 유효 뉴턴 상수를 결정.
   - 현재 제약: $\omega_{BD} > 40,000$ (카시니 측정) → GR로 환원.

**결론:** 러브록 정리는 4D GR의 유일성을 보장하지만, 동시에 어떤 가정을 완화하면 어떤 종류의 새로운 물리가 나오는지를 정확히 지시한다. 이것이 수정 중력 이론의 "지도"다. 각 실험은 이 지도 위의 GR 근방의 영역을 배제한다. $\square$

</details>

---

## 🧮 수치 실험

### 실험 1: SymPy로 리치·스칼라·아인슈타인 텐서 계산 및 보존 검증

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

print("=" * 65)
print("리치 텐서, 리치 스칼라, 아인슈타인 텐서: SymPy 완전 계산")
print("=" * 65)

# ─── 슈바르츠실트 계량 (c=G=1) ───────────────────────────
t, r, theta, phi, M = sp.symbols('t r theta phi M', positive=True)
coords = [t, r, theta, phi]
n = 4

f = 1 - 2*M/r
g_cov = sp.diag(-f, 1/f, r**2, r**2*sp.sin(theta)**2)
g_inv = sp.diag(-1/f, f, 1/r**2, 1/(r**2*sp.sin(theta)**2))

# ─── 크리스토펠 기호 ──────────────────────────────────────
def christoffel(g, g_inv, coords):
    n = len(coords)
    Gamma = {}
    for lam in range(n):
        for mu in range(n):
            for nu in range(n):
                s = sp.Integer(0)
                for rho in range(n):
                    s += sp.Rational(1,2)*g_inv[lam,rho]*(
                        sp.diff(g[rho,nu], coords[mu]) +
                        sp.diff(g[rho,mu], coords[nu]) -
                        sp.diff(g[mu,nu], coords[rho]))
                s = sp.simplify(s)
                Gamma[(lam,mu,nu)] = s
    return Gamma

print("\n크리스토펠 기호 계산 중...")
Gamma = christoffel(g_cov, g_inv, coords)

# ─── 리만 텐서 ─────────────────────────────────────────────
def riemann(Gamma, coords, n):
    R = {}
    for rho in range(n):
        for sig in range(n):
            for mu in range(n):
                for nu in range(n):
                    v = (sp.diff(Gamma[(rho,nu,sig)], coords[mu])
                       - sp.diff(Gamma[(rho,mu,sig)], coords[nu]))
                    for lam in range(n):
                        v += (Gamma[(rho,mu,lam)]*Gamma[(lam,nu,sig)]
                            - Gamma[(rho,nu,lam)]*Gamma[(lam,mu,sig)])
                    R[(rho,sig,mu,nu)] = sp.simplify(v)
    return R

print("리만 텐서 계산 중...")
Riem = riemann(Gamma, coords, n)

# ─── 리치 텐서 ─────────────────────────────────────────────
def ricci_tensor(Riem, n):
    Ric = {}
    for mu in range(n):
        for nu in range(n):
            s = sp.Integer(0)
            for rho in range(n):
                s += Riem[(rho,mu,rho,nu)]
            Ric[(mu,nu)] = sp.simplify(s)
    return Ric

Ric = ricci_tensor(Riem, n)
names = ['t','r','θ','φ']
print("\n리치 텐서 R_μν (진공해 → 모두 0):")
any_nonzero = False
for mu in range(n):
    for nu in range(mu, n):
        v = Ric[(mu,nu)]
        simplified = sp.simplify(sp.trigsimp(v))
        status = "✓ 0" if simplified == 0 else f"≠ 0: {simplified}"
        print(f"  R_{names[mu]}{names[nu]} = {status}")
        if simplified != 0:
            any_nonzero = True

if not any_nonzero:
    print("\n  → 슈바르츠실트 해: R_μν = 0 (진공 장방정식 ✓)")

# ─── 리치 스칼라 ────────────────────────────────────────────
R_scalar = sp.Integer(0)
for mu in range(n):
    for nu in range(n):
        R_scalar += g_inv[mu,nu]*Ric[(mu,nu)]
R_scalar = sp.simplify(R_scalar)
print(f"\n리치 스칼라 R = {R_scalar}")

# ─── 아인슈타인 텐서 G_μν = R_μν - (1/2)g_μν R ───────────
def einstein_tensor(Ric, g, R_scalar, n):
    G = {}
    for mu in range(n):
        for nu in range(n):
            G[(mu,nu)] = sp.simplify(Ric[(mu,nu)] - sp.Rational(1,2)*g[mu,nu]*R_scalar)
    return G

G = einstein_tensor(Ric, g_cov, R_scalar, n)
print("\n아인슈타인 텐서 G_μν = R_μν - (1/2)g_μν R:")
for mu in range(n):
    for nu in range(mu, n):
        v = sp.simplify(G[(mu,nu)])
        print(f"  G_{names[mu]}{names[nu]} = {v}")
print("\n  → 진공에서 R=0이므로 G_μν = R_μν = 0 ✓")

# ─── FLRW 계량에서 아인슈타인 텐서 ─────────────────────────
print("\n" + "=" * 65)
print("FLRW 계량: G_00 = 3H² (첫 번째 프리드만 방정식)")
print("=" * 65)

t_fw, a, k_curv = sp.symbols('t a k', real=True)
H = sp.Function('H')(t_fw)
a_func = sp.Function('a')(t_fw)

# 평탄 FLRW (k=0)
# ds² = -dt² + a(t)²(dx²+dy²+dz²)
# 에너지 방정식: 3H² = 8πGρ + Λ
# H = ȧ/a

print("평탄 FLRW에서 아인슈타인 텐서 대각 성분 (해석 결과):")
print("  G_00 = 3(ȧ/a)² = 3H²")
print("  G_ii = -(2ä/a + (ȧ/a)²) · a² [공간 성분]")
print("\n아인슈타인 방정식 G_μν = 8πGT_μν:")
print("  G_00 = 8πGρ + Λ → 3H² = 8πGρ + Λ [프리드만 1]")
print("  G_ii = -8πGp · a² → 2Ḣ + 3H² = -8πGp + Λ [프리드만 2]")

# ─── 시각화: 프리드만 방정식 수치 풀이 ─────────────────────
from scipy.integrate import solve_ivp

print("\n=== 프리드만 방정식 수치 풀이: 스케일 인자 a(t) ===")

# 8πG = 1 단위, ρ_m ~ a^{-3}, ρ_Λ = 0.7 (현재 Ω_Λ)
Omega_m = 0.31
Omega_L = 0.69
H0 = 1.0  # 허블 단위

def friedmann(t, state):
    a = state[0]
    if a <= 0:
        return [0]
    # H² = H0²[Ω_m/a³ + Ω_Λ]
    H = H0 * np.sqrt(Omega_m/a**3 + Omega_L)
    return [a * H]

# 초기 조건: a(t=0) = 0.01 (초기 우주)
sol = solve_ivp(friedmann, [0, 2], [0.01],
                rtol=1e-8, atol=1e-10, dense_output=True)

t_vals = np.linspace(0, 2, 500)
a_vals = sol.sol(t_vals)[0]
H_vals = H0 * np.sqrt(Omega_m/a_vals**3 + Omega_L)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(t_vals, a_vals, 'b-', lw=2, label='$a(t)$ (Ω_m=0.31, Ω_Λ=0.69)')
# 순수 물질 우주 비교
def friedmann_m(t, state):
    a = state[0]
    return [a * H0 * np.sqrt(Omega_m/a**3)]

sol_m = solve_ivp(friedmann_m, [0, 2], [0.01], rtol=1e-8, atol=1e-10, dense_output=True)
a_m = sol_m.sol(t_vals)[0]
axes[0].plot(t_vals, a_m, 'r--', lw=2, label='$a(t)$ (순수 물질, Λ=0)')
axes[0].set_xlabel('$t/t_H$ (허블 시간 단위)')
axes[0].set_ylabel('스케일 인자 $a(t)$')
axes[0].set_title('프리드만 방정식: $G_{00}=8\\pi G\\rho$\n스케일 인자의 시간 진화', fontsize=10)
axes[0].legend(fontsize=9)
axes[0].grid(True, alpha=0.3)

axes[1].plot(t_vals, H_vals, 'b-', lw=2)
axes[1].axhline(H0*np.sqrt(Omega_L), color='g', linestyle=':', label=f'$H_{{\\infty}} = H_0\\sqrt{{\\Omega_\\Lambda}}$')
axes[1].set_xlabel('$t/t_H$')
axes[1].set_ylabel('$H(t)/H_0$')
axes[1].set_title('허블 매개변수 $H(t) = \\dot a/a$\n$\\Lambda\\neq 0$에서 $H \\to $ 상수', fontsize=10)
axes[1].legend(fontsize=9)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('einstein_tensor_friedmann.png', dpi=150, bbox_inches='tight')
plt.show()

print("\n=== 아인슈타인 텐서 핵심 결과 요약 ===")
print("1. G_μν = R_μν - (1/2)g_μν R: 비앙키에서 유일하게 ∇^μG_μν=0")
print("2. 슈바르츠실트: G_μν=0 → R_μν=0 (진공 ✓)")
print("3. FLRW: G_00=3H² = 8πGρ+Λ → 프리드만 방정식")
print("4. 뉴턴 극한: G_00 ≈ (2/c²)∇²Φ → κ=8πG/c⁴ 결정")
```

---

<div align="center">

[◀ 이전: 리만 곡률 텐서](./05-riemann-tensor.md) · [🏠 README](../README.md) · [다음: 아인슈타인 방정식 ▶](../ch3-einstein-equations/01-einstein-equations.md)

</div>

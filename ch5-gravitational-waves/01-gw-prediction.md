# ⚛️ 중력파의 예측

*시공간은 단단한 무대가 아니다 — 물질이 격렬하게 운동할 때 그 무대 자체가 잔물결처럼 출렁이고, 그 파동은 진공을 광속으로 가로질러 우리에게 닿는다.*

---

## 🎯 핵심 질문

아인슈타인 장방정식 $G_{\mu\nu} = 8\pi T_{\mu\nu}$ 는 비선형 편미분방정식이다. 그렇다면 "시공간이 잔물결처럼 진동한다" 는 중력파(gravitational wave)는 어떻게 예측되는가? 약한 장 근사 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ ($|h_{\mu\nu}| \ll 1$) 에서 선형화된 장방정식은 어떤 파동방정식으로 귀결되는가? 그 파동은 어떤 속력으로 전파되며, 편광 구조는 무엇인가? 그리고 이 방정식을 유도하는 데 필요한 "로렌츠 게이지" 는 전자기학의 로렌츠 게이지와 어떤 유사성을 갖는가?

---

## 🌍 어디서 나타나나

중력파는 **비구대칭적으로 가속하는 질량 분포** 가 있을 때 발생한다. 우주에서 이 조건이 충족되는 대표적 상황은 다음과 같다.

- **쌍성 블랙홀 병합**: 두 블랙홀이 나선형으로 접근하며 서로를 공전할 때, 사중극 모멘트가 격렬하게 변하며 중력파를 방출한다. LIGO 가 2015년 처음 검출한 GW150914 가 바로 이 경우다.
- **쌍성 중성자별 병합**: 중성자별 쌍이 병합하며 감마선 폭발(GRB)과 동반 중력파를 방출한다.
- **초신성 폭발**: 구대칭이 아닌 폭발이라면 중력파를 발생시키지만, 현재 검출기의 감도로는 우리 은하 내 초신성에서나 가능하다.
- **회전하는 비균질 중성자별**: 산(山, mountain) 같은 구조적 비대칭이 있으면 지속적인 중력파를 방출한다.

이 모든 상황에서 공통점은 하나다 — 시공간의 기하 자체가 파동처럼 출렁이고, 그 효과가 광속으로 전파된다.

---

## 🔍 직관의 함정

**함정 1: "중력파는 중력장의 진동이다(전자기파처럼)"**

전자기파는 배경 민코프스키 시공간 위를 전파하는 장의 진동이다. 반면 중력파는 **시공간 계량 자체의 진동** 이다. $h_{\mu\nu}$ 는 "중력장" 이 아니라 시공간의 계량 섭동이다. 이 구분은 심오하다 — 중력파가 지나가는 동안 공간 사이의 거리 자체가 바뀐다.

**함정 2: "중력파도 쌍극자 복사를 가질 것이다"**

전자기파는 진동하는 전기 쌍극자에서 나온다. 그러나 중력파의 쌍극자 복사는 **존재하지 않는다.** 이유는 두 가지다: (i) 중력 "전하" 는 질량(에너지)이고, 질량의 쌍극자 모멘트의 시간 미분은 운동량이며, 이것의 시간 미분은 힘, 즉 뉴턴의 제3법칙에 의해 계의 총 힘은 0이다. (ii) 단극자 복사(monopole)는 질량 보존에 의해 금지된다. 결국 중력파는 **사중극자(quadrupole) 복사** 에서 시작한다.

**함정 3: "약한 장 근사는 대략적인 것이다"**

약한 장 근사 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ 는 현실의 중력파 환경(LIGO 에서 검출하는 $h \sim 10^{-21}$)에서 **극도로 정밀하다.** 태양 근방에서도 $h \sim 10^{-6}$ 수준이므로, 실용적으로 이 근사는 거의 완벽하게 성립한다.

**함정 4: "파동방정식은 직접 나온다"**

실제 유도에서 가장 어려운 부분은 비선형 방정식을 선형화한 후 게이지 선택으로 방정식을 단순화하는 과정이다. 게이지를 잘못 선택하면 복잡한 결합 방정식이 남는다. 로렌츠 게이지는 이 복잡성을 모두 제거하여 깔끔한 파동방정식을 준다.

---

## ⚙️ 제1원리 유도

### 약한 장 선형화

민코프스키 계량 $\eta_{\mu\nu} = \text{diag}(-1,+1,+1,+1)$ 에 작은 섭동 $h_{\mu\nu}$ 를 더한다:

$$g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}, \qquad |h_{\mu\nu}| \ll 1$$

역계량은 1차 근사에서:

$$g^{\mu\nu} = \eta^{\mu\nu} - h^{\mu\nu} + O(h^2)$$

여기서 $h^{\mu\nu} \equiv \eta^{\mu\alpha}\eta^{\nu\beta}h_{\alpha\beta}$ 이다. 지수 올리고 내리기는 $\eta$ 로 한다.

### 크리스토펠 기호의 선형화

1차 근사에서 크리스토펠 기호는:

$$\Gamma^\rho_{\mu\nu} = \frac{1}{2}\eta^{\rho\sigma}\left(\partial_\mu h_{\nu\sigma} + \partial_\nu h_{\mu\sigma} - \partial_\sigma h_{\mu\nu}\right) + O(h^2)$$

### 리치 텐서의 선형화

리만 텐서를 1차로 전개하면:

$$R_{\mu\nu} = \partial_\rho \Gamma^\rho_{\mu\nu} - \partial_\nu \Gamma^\rho_{\mu\rho} + O(h^2)$$

크리스토펠 기호를 대입하고 정리하면:

$$R_{\mu\nu}^{(1)} = \frac{1}{2}\left(-\Box h_{\mu\nu} + \partial_\mu \partial^\rho h_{\rho\nu} + \partial_\nu \partial^\rho h_{\rho\mu} - \partial_\mu\partial_\nu h\right)$$

여기서 $h \equiv h^\mu_{\ \mu} = \eta^{\mu\nu}h_{\mu\nu}$ 는 대각합(trace), $\Box \equiv \eta^{\mu\nu}\partial_\mu\partial_\nu = -\partial_t^2 + \nabla^2$ 는 달랑베르시안이다.

### 아인슈타인 텐서의 선형화

$G_{\mu\nu} = R_{\mu\nu} - \tfrac{1}{2}\eta_{\mu\nu}R$ 이고, 스칼라 곡률 $R = R^{\mu}_{\; \mu}$ 를 취하면:

$$G_{\mu\nu}^{(1)} = R_{\mu\nu}^{(1)} - \frac{1}{2}\eta_{\mu\nu}R^{(1)}$$

이를 명시적으로 쓰면 복잡한 항들이 여럿 등장한다. 여기서 **대각이탈 계량(trace-reversed perturbation)** 을 도입한다:

$$\bar{h}_{\mu\nu} \equiv h_{\mu\nu} - \frac{1}{2}\eta_{\mu\nu}h$$

그러면 역관계 $h_{\mu\nu} = \bar{h}_{\mu\nu} - \tfrac{1}{2}\eta_{\mu\nu}\bar{h}$ 가 성립하고($\bar{h} = -h$), 아인슈타인 텐서는:

$$G_{\mu\nu}^{(1)} = -\frac{1}{2}\left[\Box\bar{h}_{\mu\nu} + \eta_{\mu\nu}\partial^\rho\partial^\sigma\bar{h}_{\rho\sigma} - \partial^\rho\partial_\nu\bar{h}_{\mu\rho} - \partial^\rho\partial_\mu\bar{h}_{\nu\rho}\right]$$

### 로렌츠 게이지

게이지 변환 $x^\mu \to x^\mu + \xi^\mu$ 아래 섭동은 $h_{\mu\nu} \to h_{\mu\nu} - \partial_\mu\xi_\nu - \partial_\nu\xi_\mu$ 로 변환된다. **로렌츠 게이지 조건(harmonic gauge)**:

$$\partial^\mu \bar{h}_{\mu\nu} = 0$$

을 선택하면 $\xi^\mu$ 가 $\Box\xi^\mu = \partial^\nu\bar{h}_{\nu}^{\ \mu}$ 를 만족하도록 잡아 항상 이 조건을 달성할 수 있다. 이 조건 하에서 위 아인슈타인 텐서의 마지막 세 항이 모두 사라진다:

$$G_{\mu\nu}^{(1)}\big|_{\text{Lorenz}} = -\frac{1}{2}\Box\bar{h}_{\mu\nu}$$

### 파동방정식 도출

선형화된 아인슈타인 방정식 $G_{\mu\nu}^{(1)} = 8\pi T_{\mu\nu}$ 에 위 결과를 대입하면:

$$\boxed{\Box\bar{h}_{\mu\nu} = -16\pi T_{\mu\nu}}$$

이것이 **선형화된 중력파 방정식** 이다. $\square$

진공에서 $T_{\mu\nu} = 0$ 이면:

$$\Box\bar{h}_{\mu\nu} = \left(-\frac{\partial^2}{\partial t^2} + \nabla^2\right)\bar{h}_{\mu\nu} = 0$$

이는 전형적인 파동방정식으로, **해가 광속 $c$ 로 전파하는 파동** 임을 말해준다.

### 평면파 해

진공 파동방정식의 평면파 해는:

$$\bar{h}_{\mu\nu} = A_{\mu\nu} e^{ik_\rho x^\rho}$$

여기서 $A_{\mu\nu}$ 는 진폭 텐서, $k^\rho = (\omega/c,\ \mathbf{k})$ 는 파수 4-벡터다. 파동방정식 $\Box\bar{h}_{\mu\nu} = 0$ 에 대입하면:

$$k_\rho k^\rho = 0 \quad \Longrightarrow \quad \omega^2 = c^2|\mathbf{k}|^2$$

이것은 **빛뿔(light cone) 위의 분산 관계** 다. 중력파는 진공을 **빛의 속도 $c$** 로 전파한다. $\square$

로렌츠 게이지 조건 $\partial^\mu\bar{h}_{\mu\nu} = 0$ 은 $k^\mu A_{\mu\nu} = 0$, 즉 진폭이 전파 방향에 수직임을 말한다. 이것이 중력파가 **횡파(transverse wave)** 인 이유다.

### 전자기학과의 유사성

이 유도는 전자기학에서 로렌츠 게이지 $\partial^\mu A_\mu = 0$ 아래 $\Box A^\mu = \mu_0 J^\mu$ 가 나오는 것과 **완벽하게 유사하다:**

| 전자기학 | 중력(선형 GR) |
|---------|--------------|
| $A_\mu$ (벡터 퍼텐셜) | $\bar{h}_{\mu\nu}$ (대각이탈 계량 섭동) |
| $\partial^\mu A_\mu = 0$ (로렌츠 게이지) | $\partial^\mu \bar{h}_{\mu\nu} = 0$ (하모닉 게이지) |
| $\Box A^\mu = \mu_0 J^\mu$ | $\Box\bar{h}_{\mu\nu} = -16\pi T_{\mu\nu}$ |
| 광속 전파 $\omega = c|\mathbf{k}|$ | 광속 전파 $\omega = c|\mathbf{k}|$ |
| 스핀-1 광자 | 스핀-2 중력자 |

차이는 중요하다: 전자기파는 스핀-1 장이라 쌍극자부터, 중력파는 스핀-2 장이라 사중극자부터 복사된다.

---

## 🧪 실험·관측 증거

**LIGO 의 직접 검출 (2015, GW150914)**

2015년 9월 14일, LIGO 핸퍼드와 리빙스턴 관측소는 각각 $h \sim 10^{-21}$ 의 변형률(strain)을 측정했다. 이 신호는 두 블랙홀(약 36$M_\odot$와 29$M_\odot$)의 병합에서 온 것으로, 선형화된 GR 의 파동방정식 예측과 완벽하게 일치했다.

**GW170817 (2017, 중성자별 병합)**

중력파 검출과 동시에 감마선 폭발(GRB 170817A)이 관측되었다. 두 신호의 도달 시간차는 $\Delta t < 1.74$ 초로, 중력파의 전파속도가 광속과 다를 경우 수십억 광년 전파 후 생기는 차이보다 훨씬 작다. 이로부터:

$$\left|\frac{v_{\text{gw}} - c}{c}\right| < 10^{-15}$$

중력파는 **광속으로 전파됨** 이 $10^{-15}$ 수준에서 확인되었다. $\square$

---

## 🔬 경계

**선형화 근사의 한계**

$|h_{\mu\nu}| \ll 1$ 조건은 두 블랙홀이 가까워지는 병합 순간(merger)에 깨진다. 이 영역에서는 완전한 비선형 방정식을 수치상대론(numerical relativity)으로 풀어야 한다. LIGO 파형 분석의 "링다운(ringdown)" 부분은 선형 섭동론(준정상 모드)으로 기술되지만, 병합 순간은 수치 GR 없이는 기술 불가능하다.

**양자 영역**

$\Box\bar{h}_{\mu\nu} = -16\pi T_{\mu\nu}$ 는 고전 방정식이다. "중력자(graviton)" 는 이 방정식을 양자화한 스핀-2 입자인데, 중력의 양자화는 GR 의 비재규격화 가능성(non-renormalizability) 때문에 아직 미완성이다. 플랑크 에너지 $E_P = \sqrt{\hbar c^5/G} \approx 1.22 \times 10^{19}$ GeV 에서 이 방정식은 신뢰할 수 없다.

**강한 장**

블랙홀 사건의 지평선 부근($r \to r_s$)에서는 $h_{\mu\nu}$ 를 "작다" 고 볼 수 없다. 슈바르츠실트 블랙홀의 준정상 모드 섭동 분석은 여전히 선형 섭동론이지만, 배경이 민코프스키가 아닌 슈바르츠실트 계량이다.

---

## 🧬 횡단 원리

**최소작용의 재등장**

중력파 방정식은 아인슈타인-힐베르트 작용:

$$S = \frac{1}{16\pi}\int \left(R + \mathcal{L}_{\text{matter}}\right)\sqrt{-g}\,d^4x$$

을 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ 로 전개하고 2차 항까지 남긴 선형 작용의 변분에서도 동일하게 나온다. 이것은 "변분원리가 모든 스케일에서 재등장한다(L0 variational-principles)" 는 원리의 구현이다.

**게이지 대칭**

$x^\mu \to x^\mu + \xi^\mu$ 변환은 선형화된 GR 의 게이지 대칭이며, 이는 전자기학의 $A_\mu \to A_\mu + \partial_\mu\Lambda$ 와 정확히 같은 구조다. GR 의 일반 좌표 공변성(general covariance)이 약한 장에서 게이지 대칭으로 나타난다.

**스핀-2 장**

질량 없는 스핀-2 입자는 중력자로 유일하게 동정된다. 스핀-2 장의 가장 일반적인 저에너지 유효 이론은 GR 임이 증명된다(Weinberg-Witten 정리 계열). 이는 중력파 방정식이 단순한 근사가 아니라 깊은 대칭 원리의 결과임을 보여준다.

---

## 🪜 창발

**사중극 복사 공식** (Ch5-03)

진공 파동방정식의 지연 해(retarded solution)를 원거리에서 전개하면:

$$\bar{h}_{ij}(t,\mathbf{x}) \approx \frac{2}{r}\ddot{Q}_{ij}\!\left(t - r/c\right)$$

여기서 $Q_{ij}$ 는 질량 사중극 모멘트다. 이것이 중력파 천문학의 핵심 결과이며, 쌍성의 에너지 손실·헐스-테일러 펄서·LIGO 파형의 원점이다.

**TT 게이지와 두 편광** (Ch5-02)

로렌츠 게이지 아래에도 남은 잔여 게이지 자유도를 활용해 **횡단-대각이탈(transverse-traceless, TT) 게이지** 를 추가로 선택할 수 있다. 이 게이지에서 중력파는 정확히 두 편광 $h_+$ 와 $h_\times$ 만 가짐이 드러난다.

**LIGO 와 검출기 원리** (Ch5-04)

$h \sim 10^{-21}$ 의 변형을 검출하는 레이저 간섭계의 원리는 이 파동방정식 해의 직접적 귀결이다.

---

## 📐 예측·반증

1. **광속 전파**: 중력파의 분산 관계 $\omega = c|\mathbf{k}|$ 는 군속도가 $c$ 임을 예측한다. GW170817 은 이를 $10^{-15}$ 정밀도에서 확인했다. 만약 중력자가 질량 $m_g \neq 0$ 이라면 $\omega^2 = c^2k^2 + (m_g c^2/\hbar)^2$ 으로 분산이 생기며, 이는 저주파에서 위상 지연으로 나타난다. LIGO/Virgo 데이터로부터 $m_g < 7.7 \times 10^{-23}$ eV/$c^2$ 제한이 얻어졌다.

2. **스핀-2**: 만약 중력파가 스핀-1 이라면 편광 구조가 전혀 달라진다(스핀-1은 3개 편광, 스핀-2는 2개 + 스칼라 성분). 현재 데이터는 스핀-2 와 일치한다.

3. **선형 중첩**: 약한 장 근사에서 두 중력파원의 합성 파형은 선형으로 중첩된다. 이것도 LIGO 다중원 분석에서 암묵적으로 검증된다.

4. **반증 조건**: 만약 중력파 파형이 $T_{\mu\nu}$ 로 기술되는 물질 분포 모델과 체계적으로 어긋난다면, 선형화된 GR 이 수정되어야 한다.

---

## 🤔 다음 질문

파동방정식 $\Box\bar{h}_{\mu\nu} = 0$ 이 나왔다. 그런데 실제 중력파는 어떤 모양인가? 10개 성분이 있는 $\bar{h}_{\mu\nu}$ 에서 물리적으로 의미 있는 자유도는 몇 개인가? TT 게이지를 택하면 $h_+$ 와 $h_\times$ 두 편광만 남는다 — 이 두 편광은 검출기에 어떤 서로 다른 기하학적 왜곡을 만드는가? 그리고 왜 중력파는 쌍극자 복사가 아닌 사중극자 복사인가? 이 질문들은 다음 문서(중력파의 성질)에서 TT 게이지 유도를 통해 완전히 해명된다.

---

🧩 **Principle** — 약한 장 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ 에서 로렌츠 게이지를 선택하면 선형화된 아인슈타인 방정식은 파동방정식 $\Box\bar{h}_{\mu\nu} = -16\pi T_{\mu\nu}$ 로 환원되며, 진공 해는 광속으로 전파하는 횡파다.

🔬 **Boundary** — 병합 순간의 강한 장($|h| \sim 1$)에서 선형화는 붕괴하며 수치상대론이 필요하고, 플랑크 스케일에서 중력의 양자화 문제(비재규격화)가 나타난다.

🪜 **Emergence** — 지연 해를 원거리 전개하면 사중극 복사 공식이 나오고, 잔여 게이지 자유도를 고정하면 TT 편광 $h_+,\,h_\times$ 가 창발하며, 이것이 LIGO 파형과 중력파 천문학 전체의 기반이 된다.

---

## 📚 연습문제

**문제 1 (기초)** 약한 장에서 대각이탈 계량 $\bar{h}_{\mu\nu} = h_{\mu\nu} - \tfrac{1}{2}\eta_{\mu\nu}h$ 를 도입할 때, $\bar{h}$ (대각합)과 $h$ 사이의 관계 $\bar{h} = -h$ 를 유도하라. 그리고 역관계 $h_{\mu\nu} = \bar{h}_{\mu\nu} - \tfrac{1}{2}\eta_{\mu\nu}\bar{h}$ 를 확인하라.

<details><summary>해설</summary>

$\bar{h}_{\mu\nu} = h_{\mu\nu} - \tfrac{1}{2}\eta_{\mu\nu}h$ 의 대각합을 취하면:

$$\bar{h} \equiv \eta^{\mu\nu}\bar{h}_{\mu\nu} = \eta^{\mu\nu}h_{\mu\nu} - \frac{1}{2}\eta^{\mu\nu}\eta_{\mu\nu}h = h - \frac{1}{2}(4)h = h - 2h = -h$$

따라서 $\bar{h} = -h$, 즉 $h = -\bar{h}$. 역관계:

$$\bar{h}_{\mu\nu} - \frac{1}{2}\eta_{\mu\nu}\bar{h} = h_{\mu\nu} - \frac{1}{2}\eta_{\mu\nu}h - \frac{1}{2}\eta_{\mu\nu}(-h) = h_{\mu\nu}$$

확인되었다. 이 변환이 "대각이탈" 이라 불리는 이유는 $\bar{h}_{\mu\nu}$ 의 대각합이 $h$ 와 부호가 반대이기 때문이다.

</details>

---

**문제 2 (심화)** 로렌츠 게이지 $\partial^\mu\bar{h}_{\mu\nu} = 0$ 아래에서 아인슈타인 텐서의 선형화 표현:

$$G_{\mu\nu}^{(1)} = -\frac{1}{2}\Box\bar{h}_{\mu\nu}$$

가 성립함을 리치 텐서의 선형화 $R_{\mu\nu}^{(1)} = \tfrac{1}{2}(-\Box h_{\mu\nu} + \partial_\mu\partial^\rho h_{\rho\nu} + \partial_\nu\partial^\rho h_{\rho\mu} - \partial_\mu\partial_\nu h)$ 로부터 유도하라.

<details><summary>해설</summary>

먼저 $h_{\mu\nu} = \bar{h}_{\mu\nu} - \tfrac{1}{2}\eta_{\mu\nu}\bar{h}$ 를 리치 텐서에 대입한다. $h = -\bar{h}$ 임을 쓴다.

$$R_{\mu\nu}^{(1)} = \frac{1}{2}\Big[-\Box\!\left(\bar{h}_{\mu\nu} - \tfrac{1}{2}\eta_{\mu\nu}\bar{h}\right) + \partial_\mu\partial^\rho\!\left(\bar{h}_{\rho\nu} - \tfrac{1}{2}\eta_{\rho\nu}\bar{h}\right) + \partial_\nu\partial^\rho\!\left(\bar{h}_{\rho\mu} - \tfrac{1}{2}\eta_{\rho\mu}\bar{h}\right) - \partial_\mu\partial_\nu(-\bar{h})\Big]$$

로렌츠 게이지 $\partial^\rho\bar{h}_{\rho\nu} = 0$ 을 적용하면 $\partial_\mu\partial^\rho\bar{h}_{\rho\nu} = 0$, $\partial_\nu\partial^\rho\bar{h}_{\rho\mu} = 0$. 그러면:

$$R_{\mu\nu}^{(1)} = \frac{1}{2}\left[-\Box\bar{h}_{\mu\nu} + \frac{1}{2}\eta_{\mu\nu}\Box\bar{h} - \frac{1}{2}\partial_\mu\partial_\nu\bar{h} - \frac{1}{2}\partial_\nu\partial_\mu\bar{h} + \partial_\mu\partial_\nu\bar{h}\right]$$

$$= \frac{1}{2}\left[-\Box\bar{h}_{\mu\nu} + \frac{1}{2}\eta_{\mu\nu}\Box\bar{h}\right]$$

곡률 스칼라 $R^{(1)} = \eta^{\mu\nu}R_{\mu\nu}^{(1)} = \tfrac{1}{2}[-\Box\bar{h} + 2\Box\bar{h}] = \tfrac{1}{2}\Box\bar{h}$. 아인슈타인 텐서:

$$G_{\mu\nu}^{(1)} = R_{\mu\nu}^{(1)} - \frac{1}{2}\eta_{\mu\nu}R^{(1)} = \frac{1}{2}\left[-\Box\bar{h}_{\mu\nu} + \frac{1}{2}\eta_{\mu\nu}\Box\bar{h}\right] - \frac{1}{4}\eta_{\mu\nu}\Box\bar{h} = -\frac{1}{2}\Box\bar{h}_{\mu\nu}$$

따라서 $G_{\mu\nu}^{(1)} = -\tfrac{1}{2}\Box\bar{h}_{\mu\nu}$. $\square$

</details>

---

**문제 3 (논문 비평)** 아인슈타인의 1916년 논문 "Näherungsweise Integration der Feldgleichungen der Gravitation" 에서 그는 처음에 좌표 조건으로 $\sqrt{-g} = 1$ 을 택했다. (a) 이 조건이 현대의 로렌츠 게이지와 어떻게 다른가? (b) 아인슈타인이 초기에 중력파의 전파 속도를 세 가지 종류로 분류한 오류를 서술하고, 이것이 어떻게 수정되었는지 논하라.

<details><summary>해설</summary>

(a) $\sqrt{-g} = 1$ 조건(아인슈타인의 조건)과 현대 로렌츠 게이지 $\partial^\mu\bar{h}_{\mu\nu} = 0$ 은 서로 동등하지 않다. 아인슈타인 조건은 비선형 GR 에서도 적용 가능한 좌표 조건이지만, 선형화 수준에서는 로렌츠 게이지와 다르다. 로렌츠 게이지는 선형화된 방정식을 파동방정식 형태로 만드는 데 최적화되어 있다.

(b) 1916년 아인슈타인 논문에서 그는 중력파가 세 종류의 속도로 전파될 수 있다고 주장했다: 광속, 광속의 $1/\sqrt{2}$ 배, 그리고 0. 이 오류는 좌표에 의존하는 아티팩트(artifact)였다 — 마지막 두 가지는 물리적 자유도가 아닌 게이지 모드였다. 1918년 아인슈타인은 이를 수정하여 물리적 중력파는 오직 광속으로 전파됨을 보였다. 현대의 TT 게이지 분석은 이 혼동을 완전히 해소한다: TT 게이지에서 남는 두 편광 $h_+, h_\times$ 만이 물리적이고, 이것들은 모두 $\omega = c|\mathbf{k}|$ 를 만족한다.

</details>

---

## 🧮 수치 실험

### 실험 1: 선형화된 중력파 방정식의 평면파 해 검증

```python
import numpy as np
import matplotlib.pyplot as plt

# ─────────────────────────────────────────
# 중력파 파동방정식의 평면파 해 시각화
# □ h_bar_mu_nu = 0  →  h = A * cos(k·x - ω·t)
# 분산 관계: ω = c|k| (광속 전파)
# ─────────────────────────────────────────

c = 1.0           # 기하 단위 (c=G=1)
k = 2 * np.pi     # 파수 (임의 단위)
omega = c * k     # 분산 관계: ω = c|k|

# 시공간 격자
x = np.linspace(0, 4, 1000)
t_vals = [0.0, 0.5, 1.0, 1.5]

fig, axes = plt.subplots(2, 2, figsize=(12, 8))
fig.suptitle(r'중력파 평면파 해: $\bar{h}_{+}(x,t) = A\cos(kx - \omega t)$',
             fontsize=14, fontweight='bold')

A = 1.0  # 진폭 (h ~ 1 로 규격화, 실제는 ~10^{-21})

for i, t in enumerate(t_vals):
    ax = axes[i // 2][i % 2]
    h_plus = A * np.cos(k * x - omega * t)
    ax.plot(x, h_plus, 'b-', lw=2, label=fr'$t = {t:.1f}$')
    ax.axhline(0, color='k', lw=0.5, linestyle='--')
    ax.set_xlabel('x (광속 단위)', fontsize=11)
    ax.set_ylabel(r'$\bar{h}_+(x,t)$', fontsize=11)
    ax.set_title(fr'$t = {t:.1f}$  [위상 이동 = {omega*t/(2*np.pi):.2f} 파장]',
                 fontsize=11)
    ax.legend(fontsize=10)
    ax.set_ylim(-1.4, 1.4)
    ax.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('gw_plane_wave.png', dpi=150, bbox_inches='tight')
plt.show()

# ─────────────────────────────────────────
# 분산 관계 검증
# ─────────────────────────────────────────
print("=" * 50)
print("중력파 분산 관계 검증")
print("=" * 50)
k_vals = np.linspace(0.1, 10, 100)
omega_gr = c * k_vals        # GR 예측: ω = c|k|  →  v_g = dω/dk = c
omega_massive = np.sqrt((c * k_vals)**2 + (0.01)**2)  # 질량 있는 중력자 (가상)

phase_velocity_gr = omega_gr / k_vals
group_velocity_gr = np.gradient(omega_gr, k_vals)

print(f"  위상 속도: {np.mean(phase_velocity_gr):.6f} c  (이론: 1.000000 c)")
print(f"  군속도:   {np.mean(group_velocity_gr):.6f} c  (이론: 1.000000 c)")
print(f"  분산 없음 (위상속도 = 군속도): {'O' if np.allclose(phase_velocity_gr, group_velocity_gr) else 'X'}")

# GW170817 로부터의 중력자 질량 상한
m_g_limit = 7.7e-23  # eV/c^2
hbar_eV_s = 6.582e-16  # eV·s
c_km_s = 3e5  # km/s
compton_wavelength = hbar_eV_s * c_km_s / m_g_limit
print(f"\nGW170817 중력자 질량 상한: m_g < {m_g_limit:.1e} eV/c²")
print(f"대응 컴프턴 파장: λ_g > {compton_wavelength:.2e} km")

# LIGO 주파수 범위 (10~1000 Hz)에서 분산 효과 추정
freq = 100  # Hz
E_gw = 6.626e-34 * freq / 1.6e-19  # eV (광자-유사)
delta_v_over_c = (m_g_limit * c_km_s)**2 / (2 * E_gw**2)
print(f"100 Hz 중력파에서 예상 속도 보정: |Δv/c| ~ {delta_v_over_c:.2e}  (검출 불가)")
print("=" * 50)
print("→ 중력파는 광속으로 전파한다 (실험적으로 확인) □")
```

### 실험 2: 로렌츠 게이지 조건 $\partial^\mu \bar{h}_{\mu\nu} = 0$ 확인

```python
import numpy as np

# ─────────────────────────────────────────
# 평면파 해에서 로렌츠 게이지 조건 수치 확인
# h_bar_μν = A_μν * exp(i k_ρ x^ρ)
# 조건: k^μ A_μν = 0  (횡파 조건)
# ─────────────────────────────────────────

# z 방향 전파하는 중력파
# k^μ = (ω, 0, 0, k) = (1, 0, 0, 1) (c=1, ω=k 단위)
k_mu = np.array([1.0, 0.0, 0.0, 1.0])  # (ω, kx, ky, kz) in c=1 units
# 민코프스키 부호 (+,-,-,-) 로 k_μ = (-ω, 0, 0, k) → η^μν 로 올리면 k^μ = (ω,0,0,k)

# TT 게이지 진폭 (h_+ 편광, z 방향 전파)
# A_μν 행렬 (4x4)
A_plus = np.zeros((4, 4))
A_plus[1, 1] = 1.0    # xx 성분
A_plus[2, 2] = -1.0   # yy 성분 (대각이탈 없음, 대각합=0)

# 로렌츠 게이지 확인: k^μ A_μν = 0 for all ν
# k^μ 는 위 지수 (η^μν 로): k^0=+ω=1, k^1=k^2=0, k^3=k=1
# 에타 부호: η^00 = -1, 나머지 +1
eta_inv = np.diag([-1.0, 1.0, 1.0, 1.0])
k_upper = eta_inv @ k_mu  # k^μ

for nu in range(4):
    val = np.sum(k_upper * A_plus[:, nu])
    print(f"  k^μ A_μ{nu} = {val:.4f}  {'✓ 게이지 조건 만족' if abs(val) < 1e-10 else '✗'}")

print(f"\n  진폭 대각합: A^μ_μ = {np.sum(np.diag(A_plus)):.4f}  (TT 조건: =0)")
print("  → TT 게이지에서 로렌츠 조건 자동 만족 □")
```

---

<div align="center">

[◀ 이전: GR 검증의 역사](../ch4-solutions-tests/06-tests-of-gr.md) · [🏠 README](../README.md) · [다음: 중력파의 성질 ▶](./02-gw-properties.md)

</div>

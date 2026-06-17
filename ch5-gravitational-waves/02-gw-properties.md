# ⚛️ 중력파의 성질

*중력파는 횡파이고 두 가지 편광을 가진다 — 그리고 그 편광은 공간을 회전이 아닌 전단(shear)으로 늘이고 줄인다. 전자기파의 벡터 스핀-1 과는 달리, 스핀-2 중력파는 45도 회전 대칭을 갖는 두 편광 $h_+$ 와 $h_\times$ 로 완전히 기술된다.*

---

## 🎯 핵심 질문

파동방정식 $\Box\bar{h}_{\mu\nu} = 0$ 이 나왔다. 그러나 $\bar{h}_{\mu\nu}$ 는 대칭 텐서이므로 10개의 독립 성분을 갖는다. 물리적 자유도는 몇 개인가? **TT 게이지(transverse-traceless gauge)** 를 추가로 선택하면 왜 정확히 2개의 편광만 남는가? 이 두 편광 $h_+$ (플러스)와 $h_\times$ (크로스)는 자유낙하하는 입자들의 링(ring)을 어떻게 서로 다르게 변형시키는가? 그리고 왜 중력파에는 쌍극자 복사가 없고 사중극자 복사만 있는가 — 이것은 무엇이 보존되기 때문인가?

---

## 🌍 어디서 나타나나

- **LIGO/Virgo 간섭계**: 4km 팔 길이의 레이저 간섭계가 감지하는 것은 정확히 $h_+$ 와 $h_\times$ 편광의 조합이다. 검출기의 두 팔이 만드는 각도 방향에 따라 두 편광에 대한 감도가 달라진다(안테나 패턴).

- **펄서 타이밍 배열(PTA)**: 지구-펄서 거리의 변조를 통해 나노헤르츠 대역 중력파를 검출하며, 이 때도 두 편광의 기여를 분리한다.

- **우주 마이크로파 배경(CMB)**: 원시 중력파는 CMB 의 B-모드 편광 패턴을 만든다. BICEP/Keck 실험은 이를 추적한다.

- **LISA (우주 기반 간섭계)**: 2030년대 예정. $10^{-6}$ m 기준선으로 밀리헤르츠 대역 중력파의 $h_+$, $h_\times$ 를 측정한다.

---

## 🔍 직관의 함정

**함정 1: "10개 성분 모두 물리적이다"**

$\bar{h}_{\mu\nu}$ 는 대칭 텐서라 10개 성분이 있지만, 이 중 대부분은 좌표 선택(게이지)의 아티팩트다. 로렌츠 게이지 $\partial^\mu\bar{h}_{\mu\nu} = 0$ 은 4개 조건을 부여하고, 잔여 게이지 자유도($\Box\xi^\mu = 0$ 을 만족하는 $\xi^\mu$ 의 4개 성분)를 써서 4개를 더 고정할 수 있다. $10 - 4 - 4 = 2$ 개의 물리적 자유도만 남는다.

**함정 2: "중력파도 전자기파처럼 $E$, $B$ 장이 진동한다"**

전자기파에서 $E$, $B$ 가 진동 방향의 횡방향에 놓인 벡터장인 것과 달리, 중력파에서 진동하는 것은 **계량 텐서의 성분** 이다. 즉 두 공간 방향 사이의 비율이 진동한다. 이것이 "$x$ 방향은 늘어날 때 $y$ 방향은 줄어든다" 는 타원형 변형을 만든다.

**함정 3: "중력파는 쌍극자를 가질 수 있다"**

전자기 복사에서 가장 낮은 차수는 전기 쌍극자 복사 $P_{\text{EM}} \propto |\ddot{\mathbf{d}}|^2$ 다. 중력에서 쌍극자 복사 $\ddot{d}_i = \ddot{\sum m_a x_a^i}$ 는 운동량 보존($\sum m_a \ddot{x}_a^i = 0$, 즉 내력만 있으면 계의 총 운동량이 보존)에 의해 사라진다. 단극자 복사는 질량 보존에 의해 금지된다. 따라서 중력 복사의 최저 차수는 **사중극자** 이고, 이것이 중력파가 일반적으로 전자기파보다 훨씬 약한 이유 중 하나다.

**함정 4: "TT 게이지에서 입자 좌표가 바뀐다"**

TT 게이지의 묘한 성질이 있다: 이 게이지에서 자유낙하 입자들의 **좌표** 는 중력파가 지나가도 변하지 않는다. 변하는 것은 **좌표 사이의 거리를 재는 계량** 이다. 이것은 처음엔 혼란스럽지만 일관성이 있다 — 자유낙하 입자는 측지선을 따르고, TT 게이지는 그 측지선이 좌표와 일치하도록 잡은 것이다.

---

## ⚙️ 제1원리 유도

### TT 게이지의 확립

로렌츠 게이지 $\partial^\mu\bar{h}_{\mu\nu} = 0$ 하에서도 $\Box\xi^\mu = 0$ 을 만족하는 $\xi^\mu$ 변환이 게이지 조건을 유지하면서 잔여 자유도를 준다. **z 방향으로 전파하는** 평면파의 경우, 이 잔여 자유도를 활용해 다음 두 조건을 추가로 부과할 수 있다:

**횡단(Transverse) 조건**:
$$h_{\mu 0} = 0 \quad \text{(시간 성분 소거)}$$
$$h_{\mu z} = 0 \quad \text{(전파 방향 성분 소거)}$$

**대각이탈(Traceless) 조건**:
$$h^\mu_{\ \mu} = 0$$

이 세 조건을 합쳐 **TT 게이지** 라 한다. z 방향 전파 시 계량 섭동의 행렬 형태는:

$$h_{\mu\nu}^{\text{TT}} = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & h_+ & h_\times & 0 \\ 0 & h_\times & -h_+ & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix} e^{i(kz - \omega t)}$$

여기서 $h_+$ 와 $h_\times$ 는 두 독립 편광의 진폭이다. 이것이 중력파의 **물리적 자유도 2개** 임을 보여준다. $\square$

### 편광 텐서의 구조

두 편광의 기저 텐서(polarization tensors) $e_{\mu\nu}^{+}$, $e_{\mu\nu}^{\times}$ 를 도입하면:

$$h_{\mu\nu}^{\text{TT}} = h_+ \, e_{\mu\nu}^{+} + h_\times \, e_{\mu\nu}^{\times}$$

**$h_+$ 편광** ($e^+$ 기저):

$$e_{\mu\nu}^{+} = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & -1 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}$$

**$h_\times$ 편광** ($e^\times$ 기저):

$$e_{\mu\nu}^{\times} = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}$$

두 기저 텐서는 정규직교 조건 $e^{+}_{\mu\nu}e^{+\,\mu\nu} = 2$, $e^{\times}_{\mu\nu}e^{\times\,\mu\nu} = 2$, $e^{+}_{\mu\nu}e^{\times\,\mu\nu} = 0$ 을 만족한다.

이들이 **45도** 의 차이를 갖는 두 편광임에 주목한다 — 전자기파의 선편광 두 개가 90도 차이를 갖는 것과 달리, 스핀-2 중력파의 두 편광은 45도 차이를 갖는다. 이것은 스핀-2 장의 기하학적 성질이다.

### 선원소 변형: 링 검출기

TT 게이지에서 중력파가 z 방향으로 전파할 때 xy 평면의 **선원소(line element)** 는:

$$ds^2 = -(c\,dt)^2 + [1 + h_+]\,dx^2 + [1 - h_+]\,dy^2 + 2h_\times\,dx\,dy + dz^2$$

처음에 원형으로 배열된 자유낙하 입자들의 링을 생각하자. 반지름 $R$ 인 링에서 $x = R\cos\theta$, $y = R\sin\theta$.

**$h_+$ 편광만 있을 때** ($h_\times = 0$):

링의 각 점에서 proper 거리는:
$$ds_{\perp}^2 = [1 + h_+(t)]\,dx^2 + [1 - h_+(t)]\,dy^2$$

반축(semi-axis)들이 $R_x = R\sqrt{1+h_+} \approx R(1 + h_+/2)$, $R_y = R\sqrt{1-h_+} \approx R(1 - h_+/2)$ 로 변형된다. $h_+ > 0$ 일 때 x 방향이 늘어나고 y 방향이 줄어드는 **타원형 변형** 이 발생한다. 한 주기 후에는 반대로 뒤집힌다. 패턴은 **+** 모양을 따른다.

**$h_\times$ 편광만 있을 때** ($h_+ = 0$):

$h_\times \neq 0$ 이면 선원소에 $2h_\times \,dx\,dy$ 교차항이 생긴다. 좌표를 45도 회전 $x' = (x+y)/\sqrt{2}$, $y' = (y-x)/\sqrt{2}$ 하면:

$$ds_\perp^2 = [1 + h_\times]\,dx'^2 + [1 - h_\times]\,dy'^2$$

이것은 45도 회전된 **+** 패턴이다 — **×** 모양의 변형이다.

두 편광의 관계를 그림으로 표현하면:

```
  h_+ 편광        h_× 편광
  →  ←            ↗  ↘
  ↑    ↓   vs.   ↙    ↗
  ↓    ↑          ↘  ↙
  →  ←            ↗  ↘
```

### 왜 사중극자 복사인가 — 보존법칙 논증

중력파의 복사 차수를 계통적으로 따져보자.

**단극자 복사 금지**: 단극자 모멘트 $M = \sum_a m_a$ 는 질량(에너지) 보존에 의해 $\dot{M} = 0$. 단극자 복사 없음.

**쌍극자 복사 금지**: 질량 쌍극자 모멘트 $d_i = \sum_a m_a x_a^i$. 그 시간 미분:

$$\dot{d}_i = \sum_a m_a \dot{x}_a^i = P_i^{\text{total}}$$

계의 총 선운동량이다. 운동량 보존에 의해 고립계에서 $\dot{P}_i = 0$, 따라서 $\ddot{d}_i = 0$. **쌍극자 복사 없음.** $\square$

**자기 쌍극자 유사 항 금지**: 각운동량 $L_i = \epsilon_{ijk}\sum_a m_a x_a^j \dot{x}_a^k$. 각운동량 보존에 의해 $\dot{L}_i = 0$. 전자기학의 자기 쌍극자에 해당하는 항도 없다.

따라서 가장 낮은 차수는 **사중극자** 다:

$$Q_{ij} = \sum_a m_a \left(x_a^i x_a^j - \frac{1}{3}\delta_{ij}r_a^2\right) \quad \text{(무대각 사중극 모멘트)}$$

중력파 진폭은 원거리에서:

$$h_{ij}^{\text{TT}} \approx \frac{2G}{c^4 r} \ddot{Q}_{ij}^{\text{TT}}\!\left(t_{\text{ret}}\right)$$

여기서 $t_{\text{ret}} = t - r/c$ 는 지연 시간, 위첨자 TT는 횡단-대각이탈 사영이다. $\square$

### 사중극자 공식의 정성적 이해

사중극 모멘트가 빠르게 변하려면 (i) 큰 질량, (ii) 작은 거리, (iii) 빠른 운동이 필요하다. 이것이 **쌍성 블랙홀 병합** 이 가장 강한 중력파 원인 이유다.

전자기 쌍극자 복사와 사중극자 중력 복사의 비교:

$$P_{\text{EM, dipole}} \propto \frac{e^2}{c^3}|\ddot{d}|^2 \qquad \text{vs} \qquad P_{\text{GW, quadrupole}} \propto \frac{G}{c^5}|\dddot{Q}_{ij}|^2$$

추가 인수 $G/c^5$ 의 작음($\approx 3 \times 10^{-53}$ SI 단위)이 중력파가 일반적으로 극히 약한 이유다.

---

## 🧪 실험·관측 증거

**편광 측정 — GW150914**

LIGO 핸퍼드와 리빙스턴은 서로 다른 방향으로 정렬되어 있어 안테나 패턴이 다르다. 두 검출기의 신호 비율과 위상을 비교하면 중력파의 편광 상태를 부분적으로 제한할 수 있다. GW150914 분석에서 신호는 $h_+$ 와 $h_\times$ 의 혼합으로 설명되었고, 스핀-2 편광 구조와 일치했다.

**3-검출기 네트워크 — GW170814**

2017년 8월 14일, LIGO 두 기와 Virgo 를 합친 세 검출기가 처음으로 동시에 중력파를 검출했다(GW170814, 쌍성 블랙홀). 세 검출기 데이터로 스핀-2 편광(텐서 모드)이 스핀-0(스칼라) 또는 스핀-1(벡터) 모드보다 데이터를 훨씬 잘 설명함을 통계적으로 보였다. 이것이 **중력파 편광의 직접 검증** 이다. $\square$

**PTA B-모드**

나노헤르츠 대역 중력파 배경의 헬링스-다운스(Hellings-Downs) 각상관은 TT 편광의 천구 분포에서 나오는 고유한 예측이다. 이 특징적 패턴이 2023년 NANOGrav 등에서 확인되었다.

---

## 🔬 경계

**검출기 방향 의존성**

단일 검출기는 특정 방향에서 오는 중력파를 감지 못할 수 있다 — 안테나 패턴에 "죽은 방향(blind spot)" 이 존재한다. 예를 들어 LIGO 는 팔 방향에서 바로 오는 중력파(정면입사)에 감도가 없다.

**편광 분해 한계**

둘만의 검출기(LIGO H1+L1)로는 하늘 위치와 두 편광을 완전히 결정하기 어렵다. 적어도 3개 이상의 검출기 네트워크가 필요하다.

**비선형 효과**

강한 장 $|h| \sim 1$ 에서 TT 게이지 형식이 깨지고, 편광이 혼합된다. 예를 들어 병합 순간의 링다운 신호는 선형 섭동론(준정상 모드)으로 기술하지만 초기 조건은 수치 GR 에 의존한다.

**원시 중력파(primodial GW)와 B-모드**

CMB 의 B-모드 편광은 원시 중력파의 지문이지만, 은하 먼지의 편광과 구별이 어렵다. 이것이 BICEP2 사건(2014)의 교훈이다.

---

## 🧬 횡단 원리

**스핀과 편광 수**

장의 스핀 $s$ 와 편광 수의 관계:
- 스핀-0 (스칼라): 편광 1개 (딜라톤, 히그스)
- 스핀-1 (벡터): 편광 2개 (광자 — 질량 없는 경우)
- 스핀-2 (텐서): 편광 2개 (중력자 — 질량 없는 경우)

질량 있는 경우: 스핀-$s$ 는 $2s+1$ 편광. 질량 없는 경우 2개만 남는다(빛의 원편광 두 개와 같은 논리). 중력파의 편광 수 2 는 중력자가 질량 없음의 직접 귀결이다.

**게이지 대칭과 자유도 감소**

$10 \to 6 \to 2$ 의 자유도 감소 과정:
1. $10$ (대칭 텐서) $-$ $4$ (로렌츠 게이지) $=$ $6$ 잔여
2. $6$ $-$ $4$ (잔여 게이지 자유도) $=$ $2$ 물리

이것은 QED 에서 $A_\mu$ (4개) $-$ 로렌츠 게이지(1) $-$ 잔여 게이지(1) $=$ 2 광자 편광과 **정확히 유사한** 구조다.

---

## 🪜 창발

**LIGO 안테나 패턴**

두 편광에 대한 간섭계의 응답 함수(안테나 패턴):

$$h(t) = F_+ h_+ + F_\times h_\times$$

$$F_+ = \frac{1}{2}(1 + \cos^2\iota)\cos 2\phi\cos 2\psi - \cos\iota\sin 2\phi\sin 2\psi$$

$$F_\times = \frac{1}{2}(1 + \cos^2\iota)\cos 2\phi\sin 2\psi + \cos\iota\sin 2\phi\cos 2\psi$$

여기서 $\iota$ 는 기울기 각, $\phi$, $\psi$ 는 검출기 방향 및 편광 각이다. 이 패턴은 TT 편광 구조에서 직접 나온다.

**사중극 복사 공식** (Ch5-03 로 창발)

두 편광의 진폭은 원거리에서 무대각 사중극 모멘트의 2차 시간 미분으로 결정된다:

$$h_+^{\text{TT}} = \frac{2G}{c^4 r}\left(\ddot{Q}_{xx} - \ddot{Q}_{yy}\right), \qquad h_\times^{\text{TT}} = \frac{4G}{c^4 r}\ddot{Q}_{xy}$$

(정면 방향 전파 기준)

**처프 파형** (Ch5-04)

쌍성 병합에서 사중극 모멘트가 증가하며 두 편광의 진폭과 주파수가 함께 증가한다 — 이것이 LIGO 가 보는 "처프(chirp)" 신호다.

---

## 📐 예측·반증

1. **정확히 2개 편광**: 무질량 스핀-2 중력자의 예측. 만약 스칼라-텐서 이론(예: 브란스-딕케)이 옳다면 스칼라 "숨쉬기(breathing)" 모드가 추가된다. 이것은 검출기 배열의 안테나 패턴 분석으로 원리상 구별 가능하다.

2. **$h_+$ 와 $h_\times$ 의 45도 관계**: 스핀-2 의 기하학적 예측. 두 편광이 서로 45도 차이를 갖는다는 것은 LIGO 네트워크의 다중 검출기 분석으로 검증 가능하다.

3. **링다운 진동수와 감쇠율**: 병합 후 블랙홀의 준정상 모드(QNM)은 블랙홀 질량과 스핀만으로 결정된다(털 없음 정리). 이것도 두 편광에서 동일한 진동수와 감쇠율을 가져야 한다.

4. **반증 조건**: 만약 세 편광 이상이 데이터에 유의하게 기여한다면, GR 이 수정되어야 한다(예: $f(R)$ 이론은 스칼라 모드를 가짐).

---

## 🤔 다음 질문

편광 구조가 확립되었다. 그런데 이 중력파는 어떤 천체에서 어느 정도 세기로 발생하는가? 두 블랙홀이 공전하며 중력파를 방출할 때 잃는 에너지는 얼마인가? 그 에너지 손실이 공전 주기를 단축시키고, 이것이 관측되었는가? 사중극자 공식 $P \propto \langle\dddot{Q}_{ij}^2\rangle$ 은 어떻게 유도되며, 헐스-테일러 펄서는 어떻게 이를 간접 검증했는가? 이것이 다음 문서(발생원)의 주제다.

---

🧩 **Principle** — TT 게이지에서 물리적 자유도는 정확히 2개($h_+$, $h_\times$)이며, 이들은 45도 차이의 두 전단 변형 패턴으로 자유낙하 입자 링을 변형시킨다.

🔬 **Boundary** — 단일 또는 양방향 검출기로는 편광을 완전히 분해할 수 없고, 강한 장($|h| \sim 1$)에서 선형 TT 게이지는 유효하지 않다.

🪜 **Emergence** — 두 편광에 대한 검출기 안테나 패턴, 사중극 복사 공식, 처프 파형, 그리고 스칼라-텐서 이론 검증이 여기서 창발한다.

---

## 📚 연습문제

**문제 1 (기초)** z 방향으로 전파하는 $h_+$ 편광 중력파 $h_+(t,z) = A\cos(\omega t - kz)$ 가 지나갈 때, 처음에 $(x_0, 0)$ 에 있던 자유낙하 입자의 proper 위치가 어떻게 변하는지 구하라. 또한 $(0, y_0)$ 에 있던 입자의 proper 위치 변화도 구하라.

<details><summary>해설</summary>

TT 게이지에서 선원소는:
$$ds^2 = -c^2dt^2 + [1 + h_+(t-z/c)]dx^2 + [1 - h_+(t-z/c)]dy^2 + dz^2$$

자유낙하 입자의 **좌표** 는 TT 게이지에서 변하지 않는다. 그러나 proper 거리는 계량으로 측정한다.

원점에서 $(x_0, 0, 0)$ 까지의 proper 거리:
$$\ell_x = \int_0^{x_0}\sqrt{1 + h_+}\,dx \approx x_0\left(1 + \frac{h_+}{2}\right) = x_0 + \frac{1}{2}h_+(t) x_0$$

원점에서 $(0, y_0, 0)$ 까지의 proper 거리:
$$\ell_y = \int_0^{y_0}\sqrt{1 - h_+}\,dy \approx y_0\left(1 - \frac{h_+}{2}\right) = y_0 - \frac{1}{2}h_+(t) y_0$$

따라서 $h_+ > 0$ 일 때 $x$ 방향이 늘어나고 $y$ 방향이 줄어든다. 변형의 크기:
$$\frac{\Delta\ell_x}{\ell_x} = \frac{h_+}{2}, \qquad \frac{\Delta\ell_y}{\ell_y} = -\frac{h_+}{2}$$

LIGO 의 변형률(strain) $h$ 는 바로 이 $h_+/2$ 에 해당한다. $h \sim 10^{-21}$ 이므로 4km 팔에서 $\Delta\ell \sim 4 \times 10^3 \times 10^{-21}$ m $= 4 \times 10^{-18}$ m — 원자핵 크기의 1/1000!

</details>

---

**문제 2 (심화)** 다음을 보여라: 로렌츠 게이지 $\partial^\mu\bar{h}_{\mu\nu} = 0$ 하에서 추가 게이지 변환 $\xi^\mu$ (단, $\Box\xi^\mu = 0$) 를 이용해 항상 다음 조건들을 동시에 만족하도록 잡을 수 있음을 보여라: (i) $\bar{h}_{0\nu} = 0$, (ii) $\bar{h}^i_{\ i} = 0$. (힌트: 파동 전파 방향을 z 로 잡고 $\xi^\mu$ 의 4개 자유도를 어떻게 사용하는지 셈하라.)

<details><summary>해설</summary>

로렌츠 게이지 하에서 남은 게이지 자유도는 $\Box\xi^\mu = 0$ 을 만족하는 $\xi^\mu$, 즉 평면파 해 $\xi^\mu = \epsilon^\mu e^{ikz}$ ($\omega = k$ 인 빛뿔 위) 형태다.

게이지 변환: $h_{\mu\nu} \to h_{\mu\nu} - \partial_\mu\xi_\nu - \partial_\nu\xi_\mu$, $\bar{h}_{\mu\nu} \to \bar{h}_{\mu\nu} - \partial_\mu\xi_\nu - \partial_\nu\xi_\mu + \eta_{\mu\nu}\partial^\rho\xi_\rho$.

목표 1: $\bar{h}_{0\nu} = 0$ — 4개 조건 ($\nu = 0,1,2,3$). 이를 달성하기 위해 $\epsilon^0$, $\epsilon^1$, $\epsilon^2$, $\epsilon^3$ 의 4개 자유도를 모두 사용한다. 구체적으로 변환 방정식 $\bar{h}_{0\nu} - ik(\eta_{0\nu}\epsilon^z - \epsilon_\nu) = 0$ 을 $\epsilon^\mu$ 에 대해 풀면 된다.

목표 2: $\bar{h}^i_{\ i} = 0$ — 이것은 공간 대각합이 0이라는 조건인데, TT 게이지에서 $\bar{h} = h$ (완전 대각합)도 0이 된다. 이미 $\bar{h}_{0\nu} = 0$ 을 달성했다면 로렌츠 게이지 $\partial^\mu\bar{h}_{\mu\nu} = 0$ 에서 시간 성분 $\partial^0\bar{h}_{0\nu} + \partial^i\bar{h}_{i\nu} = 0$ 이 $\partial^i\bar{h}_{i\nu} = 0$ (횡단 조건)을 준다. 나머지 자유도로 대각합 조건을 달성할 수 있다.

결론: $10 - 4(\text{Lorenz}) - 4(\text{잔여}) = 2$ 물리 자유도. $\square$

</details>

---

**문제 3 (논문 비평)** 2017년 GW170814 논문(LIGO-Virgo, *PRL* 119, 141101)에서 세 검출기 데이터를 이용해 "순수 텐서(스핀-2) 모드"가 "순수 벡터" 및 "순수 스칼라" 모드보다 선호됨을 Bayes 인자(Bayes factor)로 제시했다. (a) 왜 두 검출기로는 편광 테스트가 어렵고 세 검출기부터 가능한지 설명하라. (b) Bayes 인자 방법론의 장단점을 논하라.

<details><summary>해설</summary>

(a) 하나의 검출기는 하나의 스칼라 응답 $h(t) = F_+h_+ + F_\times h_\times$ 를 측정한다. 두 검출기는 두 선형 방정식을 주므로 이론적으로 $h_+$, $h_\times$ 를 분리할 수 있다 — **그러나** 신호의 하늘 위치(천구 좌표)도 모르기 때문에 $F_+$, $F_\times$ 값이 불확실하다. 미지수가 (하늘 위치 2개 + 편광 2개 + 거리 + 기울기 각 ...) 으로 매개변수가 많아 구속이 부족하다. 세 검출기는 세 독립 방정식을 주어 하늘 위치 삼각측량이 가능해지고, 편광 테스트의 자유도가 충분해진다.

(b) Bayes 인자 $\mathcal{B} = p(\text{data}|\text{model}_1)/p(\text{data}|\text{model}_2)$ 는 두 모델의 데이터에 대한 상대적 지지를 정량화한다. 장점: 사전 확률을 명시적으로 포함, 매개변수 공간 전체를 통합, 오캄의 면도날 효과. 단점: 사전 확률 선택에 민감, $\ln\mathcal{B} > 10$ 이라도 "결정적" 이라 부르기에는 주관적 기준이 개입, 수치 적분(nested sampling) 오차. GW170814 에서 $\ln\mathcal{B} \approx 2.3$ (텐서 대 벡터)로 "보통 선호" 수준 — 편광 결정적 검증이라 하기엔 이른 수준이다.

</details>

---

## 🧮 수치 실험

### 실험 1: 두 편광의 링 변형 시각화

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

# ─────────────────────────────────────────
# 중력파 두 편광 h_+, h_× 가 자유낙하 입자 링에 주는 변형
# TT 게이지: 좌표는 안 변하고, proper 거리가 변함
# ─────────────────────────────────────────

def get_ring_proper_positions(theta, h_plus, h_cross, R=1.0):
    """
    원형 링의 입자들에 대한 proper 위치 계산
    theta: 각도 배열 (0 ~ 2pi)
    h_plus, h_cross: 편광 진폭 (스칼라)
    """
    x0 = R * np.cos(theta)
    y0 = R * np.sin(theta)
    
    # TT 게이지에서 proper 좌표
    # δx = (h_+ x + h_× y) / 2
    # δy = (-h_+ y + h_× x) / 2
    dx = (h_plus * x0 + h_cross * y0) / 2
    dy = (-h_plus * y0 + h_cross * x0) / 2
    
    return x0 + dx, y0 + dy

theta = np.linspace(0, 2*np.pi, 200)
t_vals = np.linspace(0, 2*np.pi, 100)
A = 0.3  # 과장된 진폭 (시각화용)

fig, axes = plt.subplots(1, 2, figsize=(12, 6))
fig.suptitle('중력파 두 편광의 링 변형 패턴 (TT 게이지)', fontsize=13, fontweight='bold')

for phase_idx, (ax, polarization, color) in enumerate(zip(axes, ['+', '×'], ['royalblue', 'crimson'])):
    # 반주기의 여러 위상
    n_frames = 8
    phases = np.linspace(0, np.pi, n_frames)
    alphas = np.linspace(0.2, 1.0, n_frames)
    
    for phase, alpha in zip(phases, alphas):
        h_p = A * np.cos(phase) if polarization == '+' else 0
        h_c = A * np.cos(phase) if polarization == '×' else 0
        x_ring, y_ring = get_ring_proper_positions(theta, h_p, h_c)
        ax.plot(x_ring, y_ring, color=color, alpha=alpha, lw=1.5)
    
    # 기준 원
    ax.plot(np.cos(theta), np.sin(theta), 'k--', lw=1, alpha=0.5, label='기준')
    
    # 최대 변형
    h_p = A if polarization == '+' else 0
    h_c = A if polarization == '×' else 0
    x_ring, y_ring = get_ring_proper_positions(theta, h_p, h_c)
    ax.plot(x_ring, y_ring, color=color, lw=2.5, label=f'최대 ${h_p or h_c:.1f}$')
    
    ax.set_aspect('equal')
    ax.set_xlim(-1.6, 1.6)
    ax.set_ylim(-1.6, 1.6)
    ax.set_xlabel('x', fontsize=12)
    ax.set_ylabel('y', fontsize=12)
    ax.set_title(f'$h_{polarization}$ 편광 (45도 차이 주목)', fontsize=12)
    ax.legend(fontsize=10)
    ax.grid(alpha=0.3)
    ax.axhline(0, color='k', lw=0.5); ax.axvline(0, color='k', lw=0.5)

plt.tight_layout()
plt.savefig('gw_polarizations.png', dpi=150, bbox_inches='tight')
plt.show()

print("h_+ 편광: x 늘어날 때 y 줄어듦 (+ 모양)")
print("h_× 편광: h_+ 를 45° 회전한 패턴 (× 모양)")
print("스핀-2 중력파: 두 편광이 45° 차이 (스핀-1 광자는 90° 차이)")
```

### 실험 2: 사중극자 복사 없음 — 쌍극자 복사 금지 수치 확인

```python
import numpy as np

# ─────────────────────────────────────────
# 원형 궤도 쌍성계에서 단극자, 쌍극자, 사중극자 모멘트 계산
# 단극자: 질량 보존으로 상수
# 쌍극자: 운동량 보존으로 d²d/dt² = 0
# 사중극자: 비제로 → 중력파 복사
# ─────────────────────────────────────────

# 쌍성: m1, m2 가 r=1 거리로 원형 궤도 (질량 중심 좌표)
m1 = 1.0  # 태양질량 단위
m2 = 1.0
omega = 1.0  # 공전 각속도
t = np.linspace(0, 4*np.pi, 1000)

# 질량 중심 기준 좌표 (환산 질량)
mu = m1 * m2 / (m1 + m2)
r = 1.0  # 궤도 반지름

x1 = (m2/(m1+m2)) * r * np.cos(omega * t)
y1 = (m2/(m1+m2)) * r * np.sin(omega * t)
x2 = -(m1/(m1+m2)) * r * np.cos(omega * t)
y2 = -(m1/(m1+m2)) * r * np.sin(omega * t)

# 단극자 모멘트: M = m1 + m2 (상수)
M = m1 + m2
print(f"단극자 M = {M:.3f} (상수 → 복사 없음)")

# 쌍극자 모멘트: d_i = Σ m_a x_a^i
d_x = m1 * x1 + m2 * x2
d_y = m1 * y1 + m2 * y2
print(f"쌍극자 d_x: 최대 = {np.max(np.abs(d_x)):.6f} (질량 중심 = 0)")
print(f"쌍극자 d_y: 최대 = {np.max(np.abs(d_y)):.6f} (질량 중심 = 0)")

# 쌍극자 2차 미분 (= 복사 세기에 비례)
dd_x = np.gradient(np.gradient(d_x, t), t)
dd_y = np.gradient(np.gradient(d_y, t), t)
print(f"d²(d_x)/dt²: RMS = {np.sqrt(np.mean(dd_x**2)):.2e}  (→ 0, 운동량 보존)")
print(f"d²(d_y)/dt²: RMS = {np.sqrt(np.mean(dd_y**2)):.2e}  (→ 0, 운동량 보존)")

# 사중극자 모멘트: Q_ij = Σ m_a (x_i x_j - δ_ij r²/3)
Q_xx = m1*(x1**2 - r**2/3) + m2*(x2**2 - r**2/3)
Q_yy = m1*(y1**2 - r**2/3) + m2*(y2**2 - r**2/3)
Q_xy = m1*x1*y1 + m2*x2*y2

# 2차 시간 미분
ddQ_xx = np.gradient(np.gradient(Q_xx, t), t)
ddQ_yy = np.gradient(np.gradient(Q_yy, t), t)
ddQ_xy = np.gradient(np.gradient(Q_xy, t), t)

print(f"\n사중극자 2차 미분 RMS:")
print(f"  d²Q_xx/dt² RMS = {np.sqrt(np.mean(ddQ_xx**2)):.4f}  ≠ 0")
print(f"  d²Q_yy/dt² RMS = {np.sqrt(np.mean(ddQ_yy**2)):.4f}  ≠ 0")
print(f"  d²Q_xy/dt² RMS = {np.sqrt(np.mean(ddQ_xy**2)):.4f}  ≠ 0")
print("→ 사중극자 복사 비제로 → 중력파 방출 □")

# h_+ 와 h_× (임의 거리)
G, c, r_obs = 1.0, 1.0, 100.0
h_plus = (2*G / (c**4 * r_obs)) * (ddQ_xx - ddQ_yy)
h_cross = (4*G / (c**4 * r_obs)) * ddQ_xy

print(f"\n원거리 중력파 진폭 (r={r_obs}):")
print(f"  h_+ RMS = {np.sqrt(np.mean(h_plus**2)):.4f}")
print(f"  h_× RMS = {np.sqrt(np.mean(h_cross**2)):.4f}")
print("두 편광 모두 비제로: 원형 궤도 → 원편광 중력파")
```

---

<div align="center">

[◀ 이전: 중력파의 예측](./01-gw-prediction.md) · [🏠 README](../README.md) · [다음: 발생원 ▶](./03-gw-sources.md)

</div>

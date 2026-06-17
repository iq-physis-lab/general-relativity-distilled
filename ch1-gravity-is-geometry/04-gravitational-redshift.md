# ⚛️ 중력 적색편이

*높은 곳의 시계는 빠르고, 낮은 곳의 시계는 느리다 — 시간 자체가 위치에 의존한다는 것이 시공간이 휜다는 첫 번째 수학적 단서다.*

---

## 🎯 핵심 질문

**에너지 보존과 등가원리만으로 왜 $\Delta\nu/\nu = \Phi/c^2$가 나오는가?**

높은 곳에서 낮은 곳으로 광자를 떨어뜨리면, 광자는 에너지를 얻고 진동수가 올라간다(청색편이). 반대로 낮은 곳에서 높은 곳으로 올라가면 진동수가 내려간다(적색편이). 이것은 단순한 도플러 효과처럼 보이지만, 더 깊은 함의를 담는다: 두 고도에서 측정한 진동수가 다르다면, 두 고도에서 시계의 속도가 다르다는 뜻이다.

이것은 단순한 매체 효과가 아니다. 광자와 함께 원자 시계를 올리면, 그 시계도 느려진다. 높이에 따른 시간 흐름의 차이 — 이것이 GR에서 **중력 시간 팽창(gravitational time dilation)**이다. 그리고 시간이 위치에 의존한다는 사실이 바로 시공간이 균일하지 않다 — 즉 **휜다** — 는 첫 번째 단서다.

핵심 질문을 세 층으로 분해한다:

1. 광자 에너지 보존에서 $\Delta\nu/\nu = gh/c^2$를 어떻게 유도하는가?
2. 이것이 왜 "시간이 위치에 의존한다"는 것과 동치인가?
3. GPS는 이 효과를 얼마나 크게 보정해야 하는가?

---

## 🌍 어디서 나타나나

중력 적색편이는 작지 않다. GPS부터 중성자별까지 실제 세계에서 측정된다.

- **GPS (Global Positioning System)**: GPS 위성은 고도 $h \approx 2\times10^4$ km에서 공전. 중력 적색편이(GR)로 위성 시계가 하루 **+45.9 μs** 빨라지고, 특수상대론적 시간 지연(궤도 속도)으로 **−7.2 μs** 느려진다. 순 보정 **+38.4 μs/일**을 하지 않으면 하루에 위치 오차가 **$\sim 10$ km** 쌓인다.

- **파운드-레브카 실험 (1959)**: 하버드 대학교 제퍼슨 연구소 건물(22.5 m)에서 감마선 진동수 변화 측정. 모스바우어 효과로 $\Delta\nu/\nu = 2.5\times10^{-15}$ 를 측정 — GR 예측의 $1\%$ 정밀도.

- **중성자별 스펙트럼**: 중성자별 표면($g \sim 10^{12}$ m/s²)에서 나오는 X선 스펙트럼이 예상 파장보다 적색 쪽으로 이동. $z_{\text{grav}} = \Delta\lambda/\lambda \sim 0.35$ — 이로부터 질량/반지름 비를 추정.

- **태양 스펙트럼**: 태양 표면 중력퍼텐셜 $\Phi = -GM_\odot/R_\odot$에서 $\Delta\nu/\nu \approx 2.1\times10^{-6}$. 실제 관측은 도플러 잡음으로 어렵지만, 원반 중심과 가장자리 비교로 측정 가능.

- **Gravity Probe A (1976)**: NASA의 수소 메이저 시계를 10,000 km 고도로 쏘아 올려 지상 시계와 비교. GR 예측과 $1.4\times10^{-4}$ 내에서 일치.

---

## 🔍 직관의 함정

**함정 1: "중력 적색편이는 광자가 에너지를 잃어서 빨개진다"**

과장된 그림이다. 광자 에너지 $E = h\nu$가 보존되는 계(정적 시공간, 킬링 벡터 $\partial_t$ 존재)에서는, 광자의 에너지 자체가 바뀌는 게 아니라 **관찰자의 시계 속도가 달라서** 진동수가 다르게 측정된다. 낮은 곳의 관찰자는 시간이 더 느리게 가므로, 같은 광자를 더 높은 진동수로 측정한다.

**함정 2: "도플러 효과로 설명된다"**

도플러 효과는 송신자와 수신자의 상대 운동에 의한 것이다. 중력 적색편이는 정지한 송신자와 정지한 수신자 사이에서도 일어난다. 가속 좌표계에서 등가원리를 써서 유도하면 이 효과가 자연스럽게 나온다.

**함정 3: "적색편이 ← 시간 팽창은 단순한 비례"**

엄밀하게는 정적 구대칭 시공간(슈바르츠실트 계량)에서:
$$1 + z = \frac{\nu_{\text{emit}}}{\nu_{\text{obs}}} = \sqrt{\frac{g_{tt}(\text{obs})}{g_{tt}(\text{emit})}} = \sqrt{\frac{1 - r_s/r_{\text{obs}}}{1 - r_s/r_{\text{emit}}}}$$

약한 장 근사에서만 $\Delta\nu/\nu \approx \Delta\Phi/c^2$가 성립한다. 중성자별이나 블랙홀 근처에서는 $1+z$가 무한대로 발산한다(사건의 지평선에서).

**함정 4: "GPS 오차는 특수상대론 효과만 보정하면 된다"**

특수상대론 효과(−7.2 μs/일, 위성 속도에 의한 시간 지연)보다 중력 효과(+45.9 μs/일)가 6배 이상 크다. GR 보정 없이는 GPS가 수십 km 오차를 낸다.

---

## ⚙️ 제1원리 유도

### 단계 1: 광자 에너지와 등가원리

**방법 A: 에너지 보존 논증**

높이 $h_1$ (낮은 위치)에서 진동수 $\nu_1$의 광자가 방출된다. 광자의 에너지:
$$E_1 = h\nu_1$$

광자가 높이 $h_2 = h_1 + h$ (높은 위치)에 도달할 때, 에너지 보존을 요구한다. 중력장에서 광자도 중력 퍼텐셜 에너지를 획득해야 한다. 등가원리: 광자의 유효 질량 $m_{\text{eff}} = E_1/c^2 = h\nu_1/c^2$.

높이 $h$를 오른 후 에너지 보존:
$$E_2 = E_1 - m_{\text{eff}} g h = h\nu_1 - \frac{h\nu_1}{c^2} g h = h\nu_1\left(1 - \frac{gh}{c^2}\right) \tag{1}$$

따라서 수신 진동수:
$$\nu_2 = \nu_1\left(1 - \frac{gh}{c^2}\right) \tag{2}$$

상대적 변화:
$$\frac{\Delta\nu}{\nu} = \frac{\nu_2 - \nu_1}{\nu_1} = -\frac{gh}{c^2} = \frac{\Phi_2 - \Phi_1}{c^2} = \frac{\Delta\Phi}{c^2} \tag{3}$$

여기서 $\Phi = gh$는 균일한 중력장에서의 퍼텐셜($\Phi_2 > \Phi_1$: 높은 곳이 퍼텐셜이 높다). 빛이 위로 갈 때 $\Delta\Phi > 0$이므로 $\Delta\nu < 0$ → 적색편이. $\square$

### 단계 2: 가속 좌표계에서의 유도 — 린들러 관점

등가원리를 수학적으로 적용한다. 가속도 $g$로 위쪽으로 가속하는 로켓을 생각하자. 바닥(위치 $z=0$)에서 진동수 $\nu_1$의 광자가 방출된다.

로켓이 $t=0$에 정지해 있었다면, 빛이 거리 $h$를 이동하는 시간:
$$\Delta t \approx h/c \tag{4}$$

이 시간 동안 로켓이 얻은 속도:
$$\Delta v = g \Delta t = gh/c \tag{5}$$

도플러 효과(수신자가 광원에서 멀어짐):
$$\nu_2 = \nu_1\left(1 - \frac{\Delta v}{c}\right) = \nu_1\left(1 - \frac{gh}{c^2}\right) \tag{6}$$

등가원리: 가속 로켓 = 중력장. 따라서 중력장에서도 (6)이 성립. 단계 1과 같은 결과. $\square$

### 단계 3: 일반 중력 퍼텐셜로의 일반화

균일한 중력장 $g = \text{const}$을 넘어, 임의의 정적 중력 퍼텐셜 $\Phi(\mathbf{x})$로 일반화한다.

두 위치 A($\Phi_A$)와 B($\Phi_B$)에서:
$$\frac{\nu_A}{\nu_B} = \frac{1 - \Phi_B/c^2}{1 - \Phi_A/c^2} \approx 1 + \frac{\Phi_A - \Phi_B}{c^2} \quad (\text{약한 장}) \tag{7}$$

일반적 표현:
$$\frac{\Delta\nu}{\nu} = \frac{\Phi(\text{수신}) - \Phi(\text{방출})}{c^2} \tag{8}$$

태양 표면에서 멀리($\Phi \to 0$)로:
$$\frac{\Delta\nu}{\nu} = -\frac{GM_\odot}{R_\odot c^2} \approx -2.1\times10^{-6} \tag{9}$$

태양 스펙트럼이 예상보다 약간 적색 쪽으로 치우쳐 보이는 이유다. $\square$

### 단계 4: 시간 팽창 — 시공간 곡률의 첫 단서

(3)의 진동수 변화를 다르게 해석한다. 진동수는 단위 시간당 파동 수다. 두 시계가 다른 속도로 가면 단위 "시계 시간"당 파동 수가 다르게 된다.

높이 $h_1$의 시계 시간 $dt_1$, 높이 $h_2$의 시계 시간 $dt_2$.

같은 사건을 두 시계로 측정할 때:
$$\nu_2 dt_2 = \nu_1 dt_1 \quad (\text{도착하는 파면 수는 같다}) \tag{10}$$

(2)에서 $\nu_2 = \nu_1(1 - gh/c^2)$이므로:
$$dt_2 = dt_1 \cdot \frac{\nu_1}{\nu_2} = \frac{dt_1}{1 - gh/c^2} \approx dt_1\left(1 + \frac{gh}{c^2}\right) \tag{11}$$

높은 곳($h_2 > h_1$)의 시계가 더 빠르게 간다: $dt_2 > dt_1$.

이것이 **중력 시간 팽창(gravitational time dilation)**이다. 수학적으로:

$$\frac{d\tau_2}{d\tau_1} = \sqrt{\frac{g_{tt}(h_2)}{g_{tt}(h_1)}} \approx 1 + \frac{\Delta\Phi}{c^2} \tag{12}$$

여기서 $g_{tt}$는 시공간 계량의 시간-시간 성분이다. **$g_{tt}$가 위치에 의존한다는 것 — 이것이 시공간이 균일하지 않다, 즉 휜다는 수학적 첫 번째 단서다.** $\square$

### 단계 5: 슈바르츠실트 계량에서의 정확한 표현

GR의 슈바르츠실트 계량:
$$ds^2 = -\left(1-\frac{r_s}{r}\right)c^2 dt^2 + \cdots, \quad r_s = \frac{2GM}{c^2} \tag{13}$$

반지름 $r$에서 정지한 관찰자의 고유 시간:
$$d\tau = \sqrt{1 - \frac{r_s}{r}}\, dt \tag{14}$$

두 반지름 $r_1 < r_2$에서의 시간 비:
$$\frac{d\tau_2}{d\tau_1} = \sqrt{\frac{1 - r_s/r_2}{1 - r_s/r_1}} \tag{15}$$

$r_1 \to r_s$이면 $d\tau_1 \to 0$: 사건의 지평선에서 시계가 멈추는 것처럼 외부 관찰자에게 보인다.

약한 장 $r \gg r_s$에서:
$$\frac{d\tau_2}{d\tau_1} \approx 1 + \frac{GM}{c^2}\left(\frac{1}{r_1} - \frac{1}{r_2}\right) = 1 + \frac{\Phi_1 - \Phi_2}{c^2}$$

(4)와 일치한다. $\square$

---

## 🧪 실험·관측 증거

### 파운드-레브카 실험 (1959)

**설계**: 하버드의 로버트 파운드와 글렌 레브카가 제퍼슨 물리학 연구소의 22.5 m 엘리베이터 샤프트를 사용했다. $^{57}$Fe 핵의 14.4 keV 감마선을 모스바우어 효과(핵 반동 없는 방출/흡수)로 측정.

**예측**: 높이 $h = 22.5$ m에서:
$$\frac{\Delta\nu}{\nu} = \frac{gh}{c^2} = \frac{9.8 \times 22.5}{(3\times10^8)^2} = 2.46\times10^{-15}$$

**결과**: $\Delta\nu/\nu = (2.57 \pm 0.26)\times10^{-15}$. GR 예측의 $1\%$ 정밀도 확인.

**의의**: GR을 지구 규모의 실험실에서 처음 확인. 이전의 모든 GR 검증(일식, 수성 근일점)은 천문학적 규모였다.

### 파운드-스나이더 실험 (1964)

파운드-레브카 실험을 개선, 정밀도 향상:
$$\frac{\Delta\nu}{\nu}_{\text{측정}} = (1.05 \pm 0.10) \cdot \frac{\Delta\nu}{\nu}_{\text{GR}}$$

GR 예측과 $5\%$ 내에서 일치.

### Gravity Probe A (1976)

NASA가 수소 메이저 시계를 사운딩 로켓에 탑재, 최고 고도 $h = 10,215$ km.

예측:
$$\frac{\Delta\nu}{\nu} = \frac{gh}{c^2} \approx 4.5\times10^{-10}$$

측정값이 GR 예측과 $(1.4\pm0.1)\times10^{-4}$ 내에서 일치. 당시 최고 정밀도 검증.

### GPS 보정 (상시)

GPS 위성(고도 $h = 20,200$ km, 속도 $v = 3.87$ km/s):

**중력 효과(GR)**:
$$\frac{\Delta\nu}{\nu}\bigg|_{\text{grav}} = \frac{GM_\oplus}{c^2}\left(\frac{1}{R_\oplus} - \frac{1}{R_\oplus + h}\right) \approx +4.46\times10^{-10}$$

→ 하루 $+38.4$ μs (위성 시계가 빨라짐)

**속도 효과(SR)**:
$$\frac{\Delta\nu}{\nu}\bigg|_{\text{SR}} = -\frac{v^2}{2c^2} \approx -8.34\times10^{-11}$$

→ 하루 $-7.2$ μs (위성 시계가 느려짐)

**순 보정**: $+38.4 - 7.2 = +31.2$ μs/일 → GPS 위성 시계는 미리 $-38.4$ μs/일로 조정되어 발사 (위성 내부 클록 주파수를 $f_{\text{GPS}} \times (1 - 4.46\times10^{-10})$으로 설정).

---

## 🔬 경계

**한계 1: 약한 장 근사의 파괴**

(8)은 $|\Phi/c^2| \ll 1$인 약한 장에서 성립한다. 중성자별 표면($\Phi/c^2 \sim -0.2$)에서는 정확한 공식 (15)를 사용해야 한다. 블랙홀 사건의 지평선($r \to r_s$)에서 $g_{tt} \to 0$이므로 적색편이가 무한대로 발산 — 외부 관찰자에게 지평선에서 나오는 빛의 진동수가 0으로 떨어진다.

**한계 2: 호킹 복사와의 관계**

블랙홀의 사건의 지평선 근처에서 양자역학과 결합하면, 가상 입자 쌍이 실재화될 수 있다. 이것이 **호킹 복사**다. 호킹 온도 $T_H = \hbar c^3/(8\pi GM k_B)$는 극한 적색편이 $\Delta\nu/\nu \to \infty$의 양자역학적 귀결로 볼 수 있다. GR이 양자역학과 만나는 경계다.

**한계 3: 정적 시공간의 가정**

위의 유도는 시공간이 정적($\partial_t g_{\mu\nu} = 0$)이고 킬링 벡터 $k^\mu = (\partial/\partial t)^\mu$가 존재할 때 유효하다. 동적 시공간(예: 중력파가 지나가는 중, 팽창하는 우주)에서는 에너지가 보존되지 않아 추가 분석이 필요하다. 우주론적 적색편이($z_{\text{cos}}$)는 중력 적색편이가 아니라 공간 팽창의 효과다.

**한계 4: 등가원리의 국소성**

(2)의 유도에서 가속 로켓 논증은 균일한 가속(따라서 균일한 "중력")을 가정한다. 실제 중력 퍼텐셜이 변할 때(비균일 중력장), 광자가 이동하는 동안 $g$가 바뀐다. 균일한 장에서의 근사는 광자 이동 거리가 중력장의 특성 길이보다 훨씬 짧을 때 유효하다.

---

## 🧬 횡단 원리

**최소작용과 킬링 벡터 (→ L0 variational)**

정적 시공간에서 킬링 벡터 $k^\mu = (\partial_t)^\mu$에 대응하는 보존량은 광자의 에너지:
$$E = -g_{\mu\nu} k^\mu p^\nu = -g_{tt} p^t = h\nu \sqrt{-g_{tt}} = \text{const}$$

따라서 $\nu\sqrt{-g_{tt}} = \text{const}$ → $\nu \propto 1/\sqrt{-g_{tt}}$. 이것이 (15)의 기원이다. 에너지 보존 = 킬링 벡터 = 측지선 방정식의 적분 상수.

**열역학과의 연결**

블랙홀 열역학 제1법칙 $dM = T_H dS + \Omega dJ + \Phi dQ$에서, 호킹 온도 $T_H$는 표면 중력 $\kappa$에 비례한다: $T_H = \hbar\kappa/(2\pi c k_B)$. 이 관계는 중력 적색편이의 극한에서 나오는 열역학적 귀결이다.

**특수상대론 시간 팽창과의 구별 (→ special-relativity)**

특수상대론: $d\tau = dt\sqrt{1 - v^2/c^2}$ (운동하는 시계가 느려짐, 속도에 의존).

중력 시간 팽창: $d\tau = dt\sqrt{1 - 2GM/(rc^2)}$ (위치에 의존).

GPS는 두 효과 모두를 보정한다. 두 효과의 물리적 기원이 다르지만, GR의 계량 $g_{\mu\nu}$가 두 효과를 통합한다.

---

## 🪜 창발

**GPS와 현대 항법 (→ L0 measurement)**

중력 적색편이의 가장 실용적인 응용. 전 세계 수십억 대의 스마트폰이 매 순간 GR을 이용한다. 보정하지 않으면 하루 $\sim 10$ km의 위치 오차가 발생한다.

**중성자별 질량-반지름 관계 (→ L4 astrophysics)**

중성자별 표면에서의 적색편이 $z = \Delta\lambda/\lambda = (1 - r_s/R)^{-1/2} - 1$을 측정하면, 질량 $M$과 반지름 $R$의 비 $M/R$을 결정할 수 있다. X선 스펙트럼의 철 방출선 등을 이용.

**블랙홀 물리 (→ L4 black-holes)**

사건의 지평선에서 적색편이가 무한대 → 외부 관찰자가 지평선에서 들어가는 물체를 영원히 보는 것처럼 보임(실제로는 지수적으로 빨라지는 빛의 희석 때문에 사라져 보임). 호킹 복사는 극한 적색편이의 양자역학적 역전이다.

**우주론적 적색편이 vs 중력 적색편이 (→ L4 cosmology)**

우주론적 적색편이 $z_{\text{cos}} = (a_{\text{obs}} - a_{\text{emit}})/a_{\text{emit}}$는 공간 팽창 효과(계량의 시간 의존성). 중력 적색편이는 계량의 공간 의존성. 둘 다 $g_{\mu\nu}$의 변화에서 나오지만 물리적 기원이 다르다.

---

## 📐 예측·반증

| 예측 | 수치 | 현황 |
|------|------|------|
| 파운드-레브카 $\Delta\nu/\nu$ (22.5 m) | $2.46\times10^{-15}$ | 측정값 $2.57\pm0.26 \times10^{-15}$ |
| Gravity Probe A (10,215 km) | $4.5\times10^{-10}$ | $10^{-4}$ 정밀도 확인 |
| GPS 보정 (20,200 km) | $+38.4\,\mu$s/일 | 위성 클록에 내장된 보정값 |
| 중성자별 적색편이 | $z \sim 0.2$–$0.5$ | X선 천문학으로 확인 |
| 사건의 지평선에서 $z \to \infty$ | $r \to r_s$에서 발산 | EHT 블랙홀 그림자로 간접 확인 |

**반증 시나리오**: 만약 GPS 보정의 GR 부분이 필요 없거나 다른 값으로 측정된다면, GR의 $g_{tt}$ 표현이 틀린 것이다. 또는 중성자별 X선 스펙트럼에서 적색편이가 예측과 다르다면 GR 수정을 요구한다. 현재까지 모든 측정이 GR과 일치한다.

---

## 🤔 다음 질문

중력 적색편이는 시간이 위치에 의존한다는 것을 보여준다. 그러면 자유낙하하는 사과는 이 휜 시공간을 어떻게 통과하는가? 사과는 힘을 받는가, 아니면 단지 시공간의 "가장 직선에 가까운" 경로를 따라가는가?

- **다음 문서**: [05. 직선으로 떨어지는 사과](./05-falling-apple-geodesic.md)
  - 측지선 = 자유낙하의 의미
  - 사과는 힘을 받지 않고 휜 시공간의 "직선"을 간다
  - $\delta\int ds = 0$의 직관적 도입

- **더 깊이 (Ch4-04)**: 파운드-레브카와 GPS를 슈바르츠실트 계량 $g_{tt}$에서 정확히 유도하고, scipy 수치 계산으로 $38\,\mu$s/일 재현.

---

🧩 **Principle** — 에너지 보존과 등가원리만으로 $\Delta\nu/\nu = \Delta\Phi/c^2$를 유도할 수 있다; 이 진동수 차이는 시계 속도가 위치에 의존함 — 즉 $g_{tt}$가 공간에서 변함 — 을 의미하고, 이것이 시공간이 휜다는 첫 번째 수학적 단서다.

🔬 **Boundary** — 강한 장($r \to r_s$)에서 적색편이가 $\infty$로 발산하고 약한 장 근사가 깨진다; 지평선 근처에서 GR이 양자역학과 충돌(호킹 복사) — 양자중력 필요.

🪜 **Emergence** — 중력 시간 팽창 → GPS 항법(일상) → 중성자별 질량-반지름 제약(천체물리) → 호킹 복사와 블랙홀 열역학(양자중력 경계)으로 이어진다.

---

## 📚 연습문제

**기초**

1. 지표면에서 고도 $h = 1000$ m의 산꼭대기에 있는 원자 시계와 평지의 원자 시계를 1년 동안 비교한다. 중력 시간 팽창으로 인한 시간 차이를 계산하라(단, $g = 9.8$ m/s², 1년 $= 3.156\times10^7$ s). 이 차이를 현대 원자 시계($\Delta t/t \sim 10^{-18}$)로 측정할 수 있는가?

<details><summary>해설</summary>

중력 시간 팽창:
$$\frac{\Delta\tau}{\tau} = \frac{gh}{c^2} = \frac{9.8 \times 1000}{(3\times10^8)^2} = \frac{9800}{9\times10^{16}} \approx 1.09\times10^{-13}$$

1년 동안의 시간 차이:
$$\Delta t = \frac{\Delta\tau}{\tau} \times \tau = 1.09\times10^{-13} \times 3.156\times10^7 \approx 3.4\times10^{-6}\text{ s} = 3.4\,\mu\text{s}$$

산꼭대기 시계가 1년에 $3.4\,\mu$s 빠르게 간다.

현대 광격자 원자 시계의 안정도는 $\sim 10^{-18}$(1초에 $10^{-18}$초 수준). 1년($\sim 3\times10^7$ s) 동안 누적 오차 $\sim 3\times10^{-11}$ s. 고도 1000 m의 차이 $3.4\times10^{-6}$ s는 이보다 $10^5$배 크므로 충분히 측정 가능하다. 실제로 2022년 NIST 팀이 1 mm 고도 차이(중력 퍼텐셜 $\Delta\Phi/c^2 \sim 10^{-19}$)를 광격자 시계로 측정하는 데 성공했다.

</details>

**심화**

2. GPS 위성의 GR 및 SR 시간 보정을 상세히 유도하라. 위성 궤도 반지름 $r_{\text{sat}} = R_\oplus + h = 6.37\times10^6 + 2.02\times10^7$ m, 궤도 속도 $v_{\text{sat}} = \sqrt{GM_\oplus/r_{\text{sat}}}$을 사용하여: (a) 중력 시간 팽창 $\Delta t_{\text{GR}}/\text{day}$를 슈바르츠실트 계량 (15)에서 계산하라. (b) 특수상대론적 시간 팽창 $\Delta t_{\text{SR}}/\text{day}$를 $d\tau = dt\sqrt{1-v^2/c^2}$에서 계산하라. (c) 두 효과를 합하고, GPS가 설계상 $f_0 = 10.23$ MHz 기준 주파수를 얼마로 조정해야 하는지 계산하라.

<details><summary>해설</summary>

주어진 값: $G = 6.674\times10^{-11}$ N m²/kg², $M_\oplus = 5.972\times10^{24}$ kg, $R_\oplus = 6.371\times10^6$ m, $r_s^{\oplus} = 2GM_\oplus/c^2 \approx 8.87\times10^{-3}$ m (무시 가능하게 작음).

$r_{\text{sat}} = 6.371\times10^6 + 2.02\times10^7 = 2.657\times10^7$ m.

**(a) GR 중력 시간 팽창:**

$$\frac{d\tau_{\text{sat}}}{dt} - \frac{d\tau_{\text{ground}}}{dt} \approx -\frac{GM_\oplus}{c^2 r_{\text{sat}}} + \frac{GM_\oplus}{c^2 R_\oplus}$$

$$= \frac{GM_\oplus}{c^2}\left(\frac{1}{R_\oplus} - \frac{1}{r_{\text{sat}}}\right)$$

$$= \frac{6.674\times10^{-11} \times 5.972\times10^{24}}{(3\times10^8)^2}\left(\frac{1}{6.371\times10^6} - \frac{1}{2.657\times10^7}\right)$$

$$= 4.436\times10^{-3} \times (1.569\times10^{-7} - 3.763\times10^{-8}) = 4.436\times10^{-3} \times 1.193\times10^{-7}$$

$$\approx +5.30\times10^{-10}$$

하루 보정: $5.30\times10^{-10} \times 86400 \approx +45.8\,\mu\text{s/day}$ (위성 시계 빠름).

**(b) SR 시간 팽창:**

궤도 속도: $v_{\text{sat}} = \sqrt{GM_\oplus/r_{\text{sat}}} = \sqrt{3.986\times10^{14}/2.657\times10^7} \approx 3873$ m/s.

$$\frac{d\tau_{\text{sat}}}{dt} - 1 = -\frac{v_{\text{sat}}^2}{2c^2} = -\frac{(3873)^2}{2(3\times10^8)^2} \approx -8.35\times10^{-11}$$

하루 보정: $-8.35\times10^{-11} \times 86400 \approx -7.2\,\mu\text{s/day}$ (위성 시계 느림).

**(c) 순 보정:**

$\Delta t_{\text{total}} = +45.8 - 7.2 = +38.6\,\mu\text{s/day}$ (위성 시계 빠름).

GPS 위성의 탑재 주파수는 이 빠름을 미리 보상하여 아래로 설정:

$$f_{\text{GPS}} = f_0 \times \left(1 - \frac{\Delta t}{86400}\right) = 10.23\,\text{MHz} \times \left(1 - 4.47\times10^{-10}\right)$$

$$\approx 10.23\,\text{MHz} - 4.57\times10^{-3}\,\text{Hz} = 10{,}229{,}999.9954\,\text{Hz}$$

실제 GPS 위성의 주파수 오프셋은 $-4.464 \times 10^{-3}$ Hz로 알려져 있다(문헌에 따라 약간 다름). $\square$

</details>

**논문 비평**

3. Pound & Rebka의 원 논문 "Gravitational Red-Shift in Nuclear Resonance," *Physical Review Letters* 3, 439 (1959)와 후속 정밀 실험 Pound & Snyder (1964)를 비교 분석하라. (a) 두 실험의 정밀도 차이는 어디서 오는가 — 모스바우어 효과의 어떤 특성을 개선했는가? (b) 실험의 주요 시스템적 오차 원인을 나열하고, 각각 어떻게 제어했는지 설명하라. (c) 이 실험이 GR을 검증한다고 주장하는 것은 정당한가? 등가원리(가속 좌표에서 파생)와 GR(슈바르츠실트 계량) 두 가지 관점에서 실험이 무엇을 실제로 검증하는지 논하라.

<details><summary>해설</summary>

**(a) 정밀도 향상의 기원:**

1959년 실험: 감마선 진동수 조정을 움직이는 $^{57}$Co 선원의 기계적 도플러 이동으로 수행. 속도 제어의 한계($\sim 1\%$ 정밀도).

1964년 실험: 더 강한 선원, 개선된 속도 제어(전기 모터의 속도 변동 감소), 더 긴 적분 시간. 정밀도 $10\%$ → $1\%$ 수준으로 향상. 모스바우어 공명의 폭($\Gamma/E \approx 10^{-12}$)이 신호보다 훨씬 좁아야 하므로 선원과 흡수체의 온도 제어도 중요.

**(b) 시스템적 오차:**

1. **온도 차이**: 선원과 흡수체의 온도가 다르면 2차 도플러 이동($\Delta\nu/\nu = -3k_BT/(2mc^2)$, $T$: 온도)이 생김. 정밀한 온도 측정 및 보정 필요.
2. **기계적 진동**: 건물 진동이 선원/흡수체에 무작위 도플러 이동 유발. 진동 격리 및 장시간 평균.
3. **가속도 오차**: 속도 제어 모터의 속도 불균일. 주기적 모터 역전으로 비대칭 오차 제거.
4. **방향성 효과**: 감마선 빔이 완전히 수직이 아닐 때 가로 도플러 효과.

**(c) 무엇을 검증하는가:**

이 실험은 엄밀하게는 **등가원리 + 광자 에너지 $E = h\nu$ + 에너지 보존**을 검증한다. 슈바르츠실트 계량 전체를 검증하는 것은 아니다(약한 장 근사에서 두 이론이 같은 예측을 주기 때문). 구체적으로: $\Delta\nu/\nu = gh/c^2$는 GR의 특정 버전보다는 등가원리를 만족하는 모든 "계량 이론(metric theory)"에서 동일하게 예측된다. 따라서 GR과 스칼라-텐서 이론(예: Brans-Dicke)이 같은 예측을 주므로, 이 실험만으로는 두 이론을 구분할 수 없다. GR을 선택적으로 지지하는 실험은 빛 편향각(GR = 2× 뉴턴)이나 수성 근일점처럼 두 이론이 다른 예측을 주는 것이어야 한다.

</details>

---

## 🧮 수치 실험

### 실험 1: 중력 적색편이와 GPS 시간 보정

```python
import numpy as np
import matplotlib.pyplot as plt

# ──────────────────────────────────────────────────────
# 물리 상수
# ──────────────────────────────────────────────────────
G    = 6.674e-11    # 중력 상수 (m³ kg⁻¹ s⁻²)
c    = 3.0e8        # 광속 (m/s)
M_E  = 5.972e24     # 지구 질량 (kg)
R_E  = 6.371e6      # 지구 반지름 (m)
r_s  = 2*G*M_E/c**2  # 슈바르츠실트 반지름 (m)

print(f"지구 슈바르츠실트 반지름 r_s = {r_s*100:.3f} cm")
print()

# ──────────────────────────────────────────────────────
# 실험 1A: 높이에 따른 중력 시간 팽창
# ──────────────────────────────────────────────────────
h_vals = np.logspace(1, 8, 500)  # 10 m ~ 1e8 m

# 정확한 슈바르츠실트 공식
g_tt_ground = 1 - r_s/R_E
g_tt_sat    = 1 - r_s/(R_E + h_vals)
frac_exact  = np.sqrt(g_tt_sat/g_tt_ground) - 1  # (d_tau_sat - d_tau_ground)/d_tau_ground

# 약한 장 근사
Phi_ground  = -G*M_E/R_E
Phi_sat     = -G*M_E/(R_E + h_vals)
frac_approx = (Phi_sat - Phi_ground)/c**2

# ──────────────────────────────────────────────────────
# GPS 위성 계산 (고도 h = 20,200 km)
# ──────────────────────────────────────────────────────
h_GPS = 20.2e6          # m
r_GPS = R_E + h_GPS

# GR 효과
frac_GR = (G*M_E/c**2)*(1/R_E - 1/r_GPS)
dt_GR   = frac_GR * 86400e6  # μs/일

# SR 효과
v_GPS   = np.sqrt(G*M_E/r_GPS)
frac_SR = -v_GPS**2/(2*c**2)
dt_SR   = frac_SR * 86400e6  # μs/일

# 총 보정
dt_total = dt_GR + dt_SR

print("=" * 55)
print("GPS 시간 보정 분석")
print("=" * 55)
print(f"고도:         h = {h_GPS/1e6:.1f} km")
print(f"궤도 반지름:  r = {r_GPS/1e6:.3f} × 10⁶ m")
print(f"궤도 속도:    v = {v_GPS:.1f} m/s = {v_GPS/1e3:.2f} km/s")
print()
print(f"중력 효과 (GR):  Δf/f = +{frac_GR:.4e}")
print(f"  → 위성 시계가 {dt_GR:.2f} μs/일 빠름")
print()
print(f"속도 효과 (SR):  Δf/f = {frac_SR:.4e}")
print(f"  → 위성 시계가 {dt_SR:.2f} μs/일 느림")
print()
print(f"순 보정:          {dt_total:.2f} μs/일 빠름")
print(f"  보정 없는 위치 오차: {abs(dt_total)*1e-6 * c/1e3:.1f} km/일")
print()

# ──────────────────────────────────────────────────────
# 파운드-레브카 실험
# ──────────────────────────────────────────────────────
h_PR  = 22.5          # m
frac_PR = G*M_E*h_PR/(R_E**2 * c**2)   # ≈ gh/c²
print("=" * 55)
print("파운드-레브카 실험")
print("=" * 55)
print(f"높이 h = {h_PR} m")
print(f"예측: Δν/ν = gh/c² = {frac_PR:.3e}")
print(f"측정: Δν/ν = (2.57 ± 0.26) × 10⁻¹⁵")
print(f"비율 (측정/예측) ≈ {2.57e-15/frac_PR:.2f} (GR 예측: 1.00)")
print()

# ──────────────────────────────────────────────────────
# 그림
# ──────────────────────────────────────────────────────
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

ax1 = axes[0]
ax1.semilogx(h_vals/1e3, frac_exact*1e10,  'b-',  lw=2, label='정확한 슈바르츠실트')
ax1.semilogx(h_vals/1e3, frac_approx*1e10, 'r--', lw=2, label='약한 장 근사 (ΔΦ/c²)')
ax1.axvline(h_GPS/1e3, color='green', ls=':', lw=1.5, label=f'GPS 위성 ({h_GPS/1e6:.0f} km)')
ax1.axvline(22.5/1e3, color='orange', ls=':', lw=1.5, label='파운드-레브카 (22.5 m)')
ax1.set_xlabel('고도 h (km)', fontsize=12)
ax1.set_ylabel('시간 팽창 비율 × 10¹⁰', fontsize=12)
ax1.set_title('중력 시간 팽창 (위성 시계 빠름)', fontsize=12)
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)

# 높이별 하루 보정량 (μs/일)
h_range  = np.linspace(1e4, 5e7, 500)  # 10 km ~ 50,000 km
r_range  = R_E + h_range
frac_gr  = (G*M_E/c**2)*(1/R_E - 1/r_range)
frac_sr  = -G*M_E/(2*c**2*r_range)
dt_gr    = frac_gr * 86400e6
dt_sr    = frac_sr * 86400e6
dt_tot   = dt_gr + dt_sr

ax2 = axes[1]
ax2.plot(h_range/1e6, dt_gr,  'b-',  lw=2, label='GR 중력 효과 (+, 빠름)')
ax2.plot(h_range/1e6, dt_sr,  'r-',  lw=2, label='SR 속도 효과 (−, 느림)')
ax2.plot(h_range/1e6, dt_tot, 'g-',  lw=2, label='합계')
ax2.axhline(0, color='gray', ls='--', lw=1)
ax2.axvline(h_GPS/1e6, color='purple', ls=':', lw=1.5, label='GPS 고도')
ax2.set_xlabel('고도 h (× 10⁶ m = 1000 km)', fontsize=12)
ax2.set_ylabel('위성 시계 보정량 (μs/일)', fontsize=12)
ax2.set_title('GPS 위성 시계 보정: GR + SR 효과', fontsize=12)
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)
ax2.set_ylim(-15, 55)

plt.tight_layout()
plt.savefig('gravitational_redshift_gps.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

<div align="center">

[◀ 이전: 빛이 휜다](./03-light-bends.md) · [🏠 README](../README.md) · [다음: 직선으로 떨어지는 사과 ▶](./05-falling-apple-geodesic.md)

</div>

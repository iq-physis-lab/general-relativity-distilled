# ⚛️ 중력 적색편이 측정

*하버드 대학교 22.5m 탑에서 시간 자체가 휘는 것을 측정하다 — 파운드와 레브카의 1959년 실험, 그리고 그것이 없으면 GPS가 하루 10km씩 틀리는 이유.*

---

## 🎯 핵심 질문

**중력이 강한 곳에서 시간이 느리게 흐른다는 것을 실험실에서 직접 측정할 수 있는가? 그리고 이 효과가 무시되면 GPS는 왜 쓸모없어지는가?**

1959년 로버트 파운드(Robert Pound)와 글렌 레브카(Glen Rebka Jr.)는 하버드 제퍼슨 물리학관 탑의 22.5 m 높이 차에서 중력 적색편이를 측정했다. 감마선 광자가 아래에서 위로 올라가면 에너지를 잃어 주파수가 낮아지고($\Delta\nu/\nu \approx -2.46\times10^{-15}$), 위에서 아래로 내려오면 주파수가 높아진다. 이것은 일반상대론이 예측하는 중력 적색편이:

$$\frac{\Delta\nu}{\nu} = -\frac{g\,\Delta h}{c^2}$$

GPS 위성은 고도 20,200 km에서 지구 중력이 약해 시계가 빠르고(일 +45.9 μs), 특수상대론적 운동으로 느려져(-7.2 μs) 알짜 +38.4 μs/일 빠르다. 이 보정이 없으면 위치 오차가 10 km/일로 쌓인다.

---

## 🌍 어디서 나타나나

| 장면 | 적색편이 크기 | 비고 |
|------|------------|------|
| **파운드-레브카 실험** | $\Delta\nu/\nu = 2.46\times10^{-15}$ (22.5 m) | Mössbauer 효과 이용 |
| **GPS 위성 보정** | +38.4 μs/일 (GR) - 7.2 μs/일 (SR) | 보정 없으면 10 km/일 오차 |
| **태양 표면** | $\Delta\nu/\nu = GM_\odot/R_\odot c^2 = 2.12\times10^{-6}$ | 백색왜성은 $\sim10^{-4}$ |
| **중성자별 표면** | $\Delta\nu/\nu \sim 0.2$ — GR 강한 장 | X선 스펙트럼으로 질량-반지름 제약 |
| **Gravity Probe A** (1976) | 고도 10,000 km 로켓 — GR 4.8×10⁻¹⁰ | GR $10^{-4}$ 수준 확인 |
| **원자시계 비행 실험** | 항공기·위성 시계 비교 | Hafele-Keating(1971) |

---

## 🔍 직관의 함정

**함정 1: "중력 적색편이는 도플러 효과다"**
중력 적색편이는 광자가 중력 퍼텐셜 우물을 빠져나오며 에너지를 잃는 효과다 — 광원이나 관측자가 이동하지 않아도 발생한다. 도플러 효과는 운동에서 오고, 이것은 시공간 계량($g_{tt}$)에서 온다. 아인슈타인이 1907년에 등가원리만으로 이 효과를 처음 예측했다.

**함정 2: "22.5 m 높이 차에서는 측정할 수 없다"**
$\Delta\nu/\nu \approx 2.5\times10^{-15}$는 상상을 초월하게 작다. 이를 가능하게 한 것이 Mössbauer 효과 — 결정 격자에 박힌 원자핵이 반동 없이 감마선을 방출·흡수하면, 천연의 초정밀 단색 광원이 된다($\Delta\nu/\nu \sim 10^{-12}$ 이하의 선폭). 파운드-레브카는 이 기술이 없었다면 불가능한 실험이었다.

**함정 3: "GPS 적색편이는 특수상대론 효과가 주다"**
특수상대론(시간 팽창, SR) 기여는 -7.2 μs/일, 일반상대론(중력 적색편이, GR) 기여는 +45.9 μs/일. GR이 더 크다(6배 이상). 두 효과는 방향이 반대이며, 알짜는 GR이 이긴다.

**함정 4: "등가원리로 충분히 유도된다"**
등가원리의 에너지 보존 논증(Ch1-04 참고)으로 $\Delta\nu/\nu = \Phi/c^2$를 유도할 수 있다. 그러나 이것은 국소적 무중력 프레임을 잇는 비엄밀한 논증이다. 정확한 유도는 슈바르츠실트 계량의 $g_{tt}$ 성분에서 나온다.

---

## ⚙️ 제1원리 유도

### 1. 슈바르츠실트 계량에서 정적 관측자의 고유시간

슈바르츠실트 계량에서 정적 관측자($dr = d\theta = d\phi = 0$):

$$d\tau^2 = \left(1 - \frac{r_s}{r}\right)dt^2, \qquad r_s = \frac{2GM}{c^2} \tag{1}$$

따라서 좌표 시간 $t$와 고유 시간 $\tau$ 의 관계:

$$\frac{d\tau}{dt} = \sqrt{1 - \frac{r_s}{r}} = \sqrt{1 - \frac{2GM}{c^2 r}} \tag{2}$$

높은 곳($r_2 > r_1$)의 시계가 낮은 곳보다 빠르게 간다.

### 2. 광자의 주파수 비

광원이 $r_1$에서 주파수 $\nu_1$의 광자를 방출하고, $r_2 > r_1$의 관측자가 $\nu_2$를 측정한다. 정적 계량에서 광자 에너지는 $E = h\nu \cdot \sqrt{-g_{tt}}$가 운동상수임을 이용한다.

더 직접적으로: 광자 4-벡터 $k^\mu$와 관측자 4-속도 $u^\mu$ 의 내적이 관측 주파수를 준다:

$$\nu = -g_{\mu\nu}k^\mu u^\nu / (2\pi)$$

정적 관측자($u^\mu = (1/\sqrt{-g_{tt}}, 0, 0, 0)$):

$$\nu = \frac{-g_{tt}\,k^t}{2\pi\sqrt{-g_{tt}}} = \frac{\sqrt{-g_{tt}}}{2\pi}k^t$$

$g_{tt}\,k^t$는 측지선을 따라 보존되는 에너지 $E_\gamma = -g_{tt}k^t = $ const (Killing 벡터 $\partial_t$에 의해):

$$\nu_1 = \frac{E_\gamma}{2\pi\sqrt{f(r_1)}}, \quad \nu_2 = \frac{E_\gamma}{2\pi\sqrt{f(r_2)}}, \qquad f(r) = 1 - \frac{r_s}{r}$$

따라서:

$$\frac{\nu_2}{\nu_1} = \sqrt{\frac{f(r_1)}{f(r_2)}} = \sqrt{\frac{1 - r_s/r_1}{1 - r_s/r_2}} \tag{3}$$

$r_2 > r_1$이면 $f(r_1) < f(r_2)$이므로 $\nu_2 < \nu_1$ — 위로 올라가면 주파수 감소 = 적색편이.

### 3. 약한 장·소고도 근사

$r_s \ll r$이고 $\Delta h = r_2 - r_1 \ll r$이면:

$$\sqrt{\frac{1 - r_s/r_1}{1 - r_s/r_2}} \approx 1 - \frac{r_s}{2r_1} + \frac{r_s}{2r_2} \approx 1 - \frac{r_s \Delta h}{2r^2} = 1 - \frac{GM\Delta h}{c^2 r^2}$$

지표면 근방 $g = GM/r^2$:

$$\frac{\Delta\nu}{\nu} \equiv \frac{\nu_2 - \nu_1}{\nu_1} \approx -\frac{g\,\Delta h}{c^2} \tag{4}$$

지구 지표 $g = 9.81\,\text{m/s}^2$, $\Delta h = 22.5\,\text{m}$:

$$\frac{\Delta\nu}{\nu} = -\frac{9.81 \times 22.5}{(3\times10^8)^2} = -2.46\times10^{-15} \tag{5}$$

파운드-레브카 측정값: $(2.57 \pm 0.26)\times10^{-15}$ — GR 예측과 10% 이내에서 일치 (1959). 1964년 개선 실험에서 1% 수준. $\square$

### 4. GPS 시계 보정 유도

GPS 위성: 고도 $h = 20{,}200\,\text{km}$, 궤도 반지름 $r_\text{sat} = R_\oplus + h = 2.656\times10^7\,\text{m}$.

**GR 기여 (중력 적색편이):**

$$\frac{\Delta\tau_\text{GR}}{T} = \frac{GM_\oplus}{c^2}\left(\frac{1}{R_\oplus} - \frac{1}{r_\text{sat}}\right)$$

$$= \frac{6.674\times10^{-11}\times5.972\times10^{24}}{(3\times10^8)^2}\left(\frac{1}{6.371\times10^6} - \frac{1}{2.656\times10^7}\right)$$

$$= \frac{3.986\times10^{14}}{9\times10^{16}}\left(1.570\times10^{-7} - 3.764\times10^{-8}\right) = 5.302\times10^{-10}\,\text{s/s}$$

1일 기준: $\Delta\tau_\text{GR} = 5.302\times10^{-10}\times86400 = +45.8\,\mu\text{s/일}$ (위성 시계가 빠름)

**SR 기여 (운동에 의한 시간 팽창):**

위성 궤도 속도: 케플러 $v = \sqrt{GM_\oplus/r_\text{sat}} = \sqrt{3.986\times10^{14}/2.656\times10^7} = 3874\,\text{m/s}$

$$\frac{\Delta\tau_\text{SR}}{T} = -\frac{v^2}{2c^2} = -\frac{(3874)^2}{2(3\times10^8)^2} = -8.35\times10^{-11}\,\text{s/s}$$

1일: $\Delta\tau_\text{SR} = -8.35\times10^{-11}\times86400 = -7.2\,\mu\text{s/일}$ (위성 시계가 느림)

**알짜:**

$$\Delta\tau_\text{total} = +45.8 - 7.2 = +38.4\,\mu\text{s/일} \tag{6}$$

GPS 수신기가 이 보정을 적용하지 않으면, 광속($3\times10^8\,\text{m/s}$)과 곱할 때:

$$\Delta x = c \times 38.4\times10^{-6} \approx 11.5\,\text{km/일}$$

의 위치 오차가 매일 누적된다. $\square$

---

## 🧪 실험·관측 증거

| 실험 | 연도 | $\Delta\nu/\nu$ (측정) | GR 예측 대비 |
|------|------|----------------------|-------------|
| 파운드-레브카 (22.5m) | 1959 | $(2.57\pm0.26)\times10^{-15}$ | 10% 이내 |
| 파운드-스나이더 (개선) | 1964 | $\pm1\%$ | 1% 수준 |
| Gravity Probe A (로켓) | 1976 | $4.8\times10^{-10}$ (10,000 km) | $7\times10^{-5}$ 수준 |
| Hafele-Keating (항공기) | 1971 | SR+GR 복합 | 10% 수준 |
| GPS 운영 (매일) | 1978– | +38 μs/일 | 지속 확인 |
| 광격자 시계 비교 | 2020s | $33\,\text{cm}$ 높이 차 측정 가능 | $10^{-18}$ 정밀도 |

**2020년 주목할 실험:** 미국 NIST와 독일 PTB는 광격자(optical lattice) 원자시계를 사용해 수십 cm 높이 차에서도 중력 적색편이를 측정할 수 있음을 시연했다. 이는 소지형 측지학("relativistic geodesy") 응용으로 이어진다.

---

## 🔬 경계

- **강한 장 (중성자별):** $r_s/R_\text{NS} \sim 0.4$ — 식 (3)의 비섭동 형태가 필요하며 $\Delta\nu/\nu \sim 0.2$ 수준. X선 스펙트럼의 흡수선 적색편이로 질량-반지름 비를 측정한다.
- **블랙홀 지평선 근방:** $r \to r_s$이면 $\nu_2/\nu_1 \to 0$ — 적색편이가 무한대. 바깥 관측자에게 블랙홀로 떨어지는 광원은 무한히 적색편이되어 사라진다.
- **우주론적 적색편이:** Hubble 적색편이는 공간 자체의 팽창(FLRW 계량의 척도 인수 $a(t)$)에서 오며 중력 적색편이와 다른 메커니즘이다. 단, 둘 다 계량 $g_{\mu\nu}$에서 통일적으로 유도된다.
- **측정 한계:** 광격자 시계의 $10^{-18}$ 정밀도는 지각 변동(mm 단위 고도 변화)을 감지할 수 있어, 지진·화산 모니터링에 응용 가능.

---

## 🧬 횡단 원리

**Killing 벡터와 보존량:** $\partial_t$가 Killing 벡터이면 $g_{tt}k^t$가 측지선을 따라 보존된다. 이것이 광자 주파수의 비 (3)을 결정한다 — 대칭 → 보존의 GR 버전이다 (→ least-action-everywhere).

**에너지 보존:** 등가원리의 에너지 논증: 높이 $h$에서 $E = h\nu$인 광자가 땅에 도달할 때 $mgh$ 에너지를 얻어야 하므로 $E' = h\nu(1 + gh/c^2)$ — 즉 위로 올라가면 $\Delta E = -mgh \sim -h\nu \cdot gh/c^2$, $\Delta\nu/\nu = -gh/c^2$. 이것은 식 (4)와 일치하는데, GR 계량 없이 에너지 보존만으로 유도된 셈이다 (→ Ch1-04).

**광격자 시계와 정밀 측정의 만남:** 중력 적색편이 측정의 정밀도는 시계 기술의 한계다 — 원자시계 → 세슘 분수 시계 → 광격자 시계로 5배 이상 향상. 이것은 GR 검증과 계량학(metrology)의 교차점이다 (→ measurement-uncertainty-distilled).

---

## 🪜 창발

- **측지 측량(relativistic geodesy):** 고도 차 1 m = 시계 차이 $\sim10^{-16}$ s/s. 광격자 시계로 지표면의 등퍼텐셜면(지오이드)을 시계로 직접 측정하는 "시계 측지"가 2020년대 현실화.
- **중성자별 질량-반지름:** X선 천문학(NICER, XMM-Newton)에서 중성자별 표면 원자선의 GR 적색편이 → 반지름 추정 → 고밀도 핵물질 상태방정식 제약 (→ astrophysics-distilled).
- **백색왜성 스펙트럼:** Sirius B($r_s/R \sim 3\times10^{-4}$)의 적색편이가 수십 km/s에 해당 — 분광으로 확인.
- **표준 모형과 GR:** 원자 주파수는 양자 전기역학(QED)으로 결정되고, 그 비율을 GR 계량이 바꾼다 — "GR이 QED 원자에 어떻게 작용하는가"는 하나의 기초 물리 질문이다 (→ quantum-gravity L5).

---

## 📐 예측·반증

1. **높이 의존성:** $\Delta\nu/\nu \propto \Delta h$ — 다른 높이에서도 같은 $g/c^2$ 계수가 나와야 한다. NIST의 다양한 높이 측정이 이를 확인.

2. **GPS 보정의 정확성:** GPS 위성의 시계는 출시 전 $-38.4\,\mu\text{s/일}$ 오차를 미리 내장해 보정한다. 만약 GR이 틀렸다면, GPS 위치 오차가 매일 km 단위로 누적될 것이다 — 1978년부터 지금까지 아무런 체계적 오차가 없다.

3. **주파수 방향:** 광자가 올라갈 때 적색편이, 내려올 때 청색편이. 방향을 바꿔도 크기가 같아야 한다. 파운드-레브카 실험이 양방향 측정으로 확인.

4. **반증 가능성:** 만약 $\Delta\nu/\nu \neq -g\Delta h/c^2$이면 등가원리 또는 슈바르츠실트 계량의 $g_{tt}$ 성분이 잘못된 것이다. 현재 PPN 형식에서 이 효과를 담당하는 매개변수는 $\alpha_1, \alpha_2, \alpha_3$ (틀 선호(frame preference))로, GPS 자료로 $10^{-4}$ 수준으로 구속된다.

---

## 🤔 다음 질문

시간 곡률을 측정했다. 이제 공간에서 빛이 이동하는 시간도 중력에 의해 늦어지는가? 1964년 샤피로(Irwin Shapiro)가 예측하고 1966년 최초로 측정한 샤피로 시간 지연 — 태양 근처를 지나는 레이더 신호가 예상보다 늦게 돌아온다. 다음 문서에서 이것을 유도하고 카시니 탐사선의 $10^{-5}$ 검증을 다룬다.

---

## 📚 연습문제

**[기초]** 백색왜성 시리우스 B($M = 1.018 M_\odot$, $R = 0.0084 R_\odot$)의 표면에서 방출된 수소 Hα선($\lambda = 656.3\,\text{nm}$)이 지구에서 얼마나 적색편이되어 관측되는지 계산하라.

<details><summary>해설</summary>

식 (3)에서 $r_2 \to \infty$ (지구는 시리우스 B에 비해 매우 먼 거리:

$$\frac{\nu_2}{\nu_1} = \sqrt{1 - \frac{r_s}{R}} = \sqrt{1 - \frac{2GM}{c^2 R}}$$

수치 대입 ($M = 1.018 \times 1.989\times10^{30}\,\text{kg}$, $R = 0.0084 \times 6.957\times10^8\,\text{m}$):

$$\frac{2GM}{c^2 R} = \frac{2 \times 6.674\times10^{-11} \times 1.018 \times 1.989\times10^{30}}{(3\times10^8)^2 \times 0.0084 \times 6.957\times10^8}$$

$$= \frac{2.707\times10^{20}}{5.284\times10^{17}} = 5.12\times10^{-4}$$

$$\frac{\Delta\nu}{\nu} = \sqrt{1 - 5.12\times10^{-4}} - 1 \approx -2.56\times10^{-4}$$

파장 이동: $\Delta\lambda = -\lambda \cdot \Delta\nu/\nu = 656.3 \times 2.56\times10^{-4} = 0.168\,\text{nm}$ (적색편이)

속도 환산: $v = c\Delta\lambda/\lambda = 3\times10^8 \times 2.56\times10^{-4} = 76.8\,\text{km/s}$

관측값: 시리우스 B는 적색편이 $\sim 80\,\text{km/s}$ 측정 (시선속도 보정 후) — 일치. $\square$

</details>

---

**[심화]** GPS 위성의 GR 보정 +45.9 μs/일과 SR 보정 -7.2 μs/일을 SI 단위로 직접 계산하라. 또한 GPS 위성의 고도가 두 배($h = 40,400\,\text{km}$)가 되면 알짜 보정이 어떻게 바뀌는지 계산하라.

<details><summary>해설</summary>

주어진 상수:
- $G = 6.674\times10^{-11}$, $M_\oplus = 5.972\times10^{24}\,\text{kg}$
- $R_\oplus = 6.371\times10^6\,\text{m}$, $c = 2.998\times10^8\,\text{m/s}$
- $h = 20200\,\text{km}$, $r_\text{sat} = 2.657\times10^7\,\text{m}$
- $GM_\oplus = 3.986\times10^{14}\,\text{m}^3/\text{s}^2$

**GR (+45.8 μs/일):**
$$\frac{\Delta\tau_\text{GR}}{T} = \frac{GM_\oplus}{c^2}\left(\frac{1}{R_\oplus} - \frac{1}{r_\text{sat}}\right) = 4.429\times10^{-3}\left(1.570\times10^{-7} - 3.764\times10^{-8}\right) = 5.299\times10^{-10}$$
$\times 86400 = 45.8\,\mu\text{s/일}$ ✓

**SR (-7.2 μs/일):**
$v = \sqrt{GM_\oplus/r_\text{sat}} = \sqrt{3.986\times10^{14}/2.657\times10^7} = 3872\,\text{m/s}$
$$\frac{\Delta\tau_\text{SR}}{T} = -\frac{v^2}{2c^2} = -\frac{(3872)^2}{2(2.998\times10^8)^2} = -8.34\times10^{-11}$$
$\times 86400 = -7.2\,\mu\text{s/일}$ ✓

**고도 40,400 km 경우:**
$r_\text{sat}' = 4.071\times10^7\,\text{m}$

GR: $\frac{GM}{c^2}\left(\frac{1}{R_\oplus} - \frac{1}{r'}\right) = 4.429\times10^{-3}(1.570\times10^{-7} - 2.456\times10^{-8}) = 5.858\times10^{-10}$ → $50.6\,\mu\text{s/일}$

SR: $v' = \sqrt{3.986\times10^{14}/4.071\times10^7} = 3133\,\text{m/s}$, $-v'^2/2c^2 = -5.46\times10^{-11}$ → $-4.7\,\mu\text{s/일}$

알짜: $50.6 - 4.7 = +45.9\,\mu\text{s/일}$ (기존 38.6에서 증가 — GR 기여가 커지고 SR이 줄어 알짜 증가)

</details>

---

**[논문 비평]** 파운드와 레브카(1959)는 Mössbauer 효과를 이용해 $2.46\times10^{-15}$ 수준의 주파수 이동을 측정했다. (a) Mössbauer 효과가 이 측정을 가능하게 한 물리적 이유를 설명하라. (b) 이 실험의 주요 체계적 오차 원인을 두 가지 이상 서술하라. (c) 현재 원자시계 기술($10^{-18}$ 정밀도)이 이 실험을 어떻게 재정의하는지 논하라.

<details><summary>해설</summary>

**(a) Mössbauer 효과:**
일반 원자핵이 감마선을 방출할 때 핵이 반동(recoil)하면 에너지의 일부가 반동 운동에너지로 빠져나가 방출 주파수가 내려간다. 흡수 시에도 마찬가지로 흡수 주파수가 올라간다 — 두 효과가 겹쳐 방출/흡수 주파수가 달라지므로 공명 흡수가 안 된다.

그러나 원자핵이 결정 격자에 단단히 박혀 있으면, 반동 운동량이 결정 전체(수$\sim10^{20}$개 원자)에 분산되어 개별 핵의 반동 에너지 $\sim p^2/2M_\text{crystal} \approx 0$이 된다. 결과적으로 거의 완벽한 단색 감마선($\Delta\nu/\nu \lesssim 10^{-12}$)을 얻는다.

파운드-레브카는 $^{57}$Fe의 14.4 keV 감마선을 이용 — 자연 선폭 $\Delta\nu_\text{nat}/\nu \sim 3\times10^{-13}$으로 $2.46\times10^{-15}$를 검출할 수 있었다.

**(b) 체계적 오차:**
1. **온도 이동:** Mössbauer 공명 주파수는 온도에 민감(2차 도플러 효과, $\Delta\nu/\nu \sim -kT/Mc^2$). 탑 위와 아래의 온도 차이를 mK 수준으로 제어해야 한다.
2. **기계 진동:** 탑 구조의 진동이 음향 도플러 이동을 만든다 — 스피커(트랜스듀서)로 보정 도플러를 걸어 공명 주파수를 인위적으로 이동시켜 비교.
3. **전기자기 효과:** 철 동위원소의 초미세 구조(자기 분열) — 탑 위아래 자기장 차이 보정 필요.
4. **기하학적 정렬:** 광원-검출기 축이 정확히 수직이 아니면 방위각 도플러 기여.

**(c) 광격자 시계:**
$^{87}$Sr 광격자 시계의 정밀도 $3\times10^{-18}$은 파운드-레브카보다 $10^{6}$배 높다. 이것은 수십 cm 높이 차에서도 중력 적색편이를 측정할 수 있게 한다($gh/c^2 \sim 10^{-17}$ for $h \sim 30\,\text{cm}$). 2022년 NIST는 같은 실험실 내 두 시계를 1 mm 높이 차로 비교해 GR 효과를 측정했다. 이는 "시계 측지학(chronometric geodesy)"으로 발전 — 지하자원 탐사, 화산 감시, 지오이드 측정에 응용된다.

</details>

---

## 🧮 수치 실험

### 실험 1 — GPS 적색편이 보정 계산

```python
"""
GPS 위성 시계 보정: GR + SR 효과
- GR: 중력 적색편이 (위성이 지구보다 약한 중력 → 빠름)
- SR: 운동 시간 팽창 (위성이 빠르게 움직임 → 느림)
"""
import numpy as np
import matplotlib.pyplot as plt

# ── 물리 상수
G       = 6.674e-11    # m³/kg/s²
c       = 2.998e8      # m/s
M_earth = 5.972e24     # kg
R_earth = 6.371e6      # m
GM_e    = G * M_earth  # m³/s²

# ── 고도 배열 (0 ~ 50,000 km)
altitudes = np.linspace(0, 5e7, 1000)   # m
r_values  = R_earth + altitudes

# ── GR 기여: Δτ_GR/T = GM/c² × (1/R_E - 1/r)
gr_rate = GM_e/c**2 * (1/R_earth - 1/r_values)   # s/s

# ── SR 기여: Δτ_SR/T = -v²/2c² = -GM/(2c²r)  (원형 궤도)
sr_rate = -GM_e / (2*c**2 * r_values)            # s/s

# ── 알짜
total_rate = gr_rate + sr_rate                    # s/s

# ── μs/일 변환
to_us_per_day = 1e6 * 86400

print("=== 위성 고도별 시계 보정량 (μs/일) ===")
print(f"{'고도 (km)':>12} {'GR (μs/일)':>12} {'SR (μs/일)':>12} {'알짜 (μs/일)':>13}")
print("-"*52)
heights_show = [0, 2000, 10200, 20200, 36000, 50000]
for h_km in heights_show:
    h_m = h_km * 1e3
    r = R_earth + h_m
    gr = GM_e/c**2 * (1/R_earth - 1/r) * to_us_per_day
    v  = np.sqrt(GM_e/r)
    sr = -v**2/(2*c**2) * to_us_per_day
    tot = gr + sr
    print(f"{h_km:>12.0f} {gr:>12.2f} {sr:>12.2f} {tot:>13.2f}")

print("\n── GPS 위성 (h = 20,200 km) 상세 ──")
h_gps = 20200e3
r_gps = R_earth + h_gps
v_gps = np.sqrt(GM_e / r_gps)
gr_gps  = GM_e/c**2 * (1/R_earth - 1/r_gps) * to_us_per_day
sr_gps  = -v_gps**2/(2*c**2) * to_us_per_day
tot_gps = gr_gps + sr_gps
pos_err = tot_gps * 1e-6 * c / 1000  # km/일

print(f"  궤도 속도:         {v_gps:.1f} m/s")
print(f"  GR 보정:           +{gr_gps:.2f} μs/일")
print(f"  SR 보정:           {sr_gps:.2f} μs/일")
print(f"  알짜 보정:         +{tot_gps:.2f} μs/일")
print(f"  미보정 시 위치오차: {abs(pos_err):.1f} km/일")

# ── 시각화
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

ax = axes[0]
ax.plot(altitudes/1e3, gr_rate*to_us_per_day, 'r-', lw=2, label='GR (중력 적색편이, +)')
ax.plot(altitudes/1e3, sr_rate*to_us_per_day, 'b-', lw=2, label='SR (시간 팽창, -)')
ax.plot(altitudes/1e3, total_rate*to_us_per_day, 'k-', lw=2.5, label='알짜 (GR+SR)')
ax.axhline(0, color='gray', ls='--', alpha=0.5)
ax.axvline(20200, color='green', ls=':', alpha=0.8, label='GPS 고도 (20,200 km)')
r_neutral = 1.5*R_earth   # GR=SR 상쇄 고도: GM/c²(1/R_E - 1/r) = GM/(2c²r) → r ≈ 3R_E
# 정확한 상쇄 고도: 1/R_E - 1/r = 1/(2r) → 1/R_E = 3/(2r) → r = 1.5 R_E
h_neutral = (1.5*R_earth - R_earth)/1e3
ax.axvline(h_neutral, color='orange', ls=':', alpha=0.8,
           label=f'상쇄 고도 ≈ {h_neutral:.0f} km')
ax.set_xlabel('위성 고도 (km)')
ax.set_ylabel('시계 편차 (μs/일)')
ax.set_title('GPS 위성 시계 보정: GR vs SR vs 알짜')
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# Pound-Rebka: 높이 vs 적색편이
ax2 = axes[1]
heights = np.linspace(0, 100, 1000)  # m
g_earth = 9.81  # m/s²
dnu_over_nu = -g_earth * heights / c**2
ax2.plot(heights, np.abs(dnu_over_nu) * 1e15, 'purple', lw=2)
ax2.axvline(22.5, color='red', ls='--', label='파운드-레브카 (22.5 m)')
ax2.axhline(2.46, color='blue', ls=':', label=r'$|\Delta\nu/\nu| = 2.46\times10^{-15}$')
ax2.scatter([22.5], [2.46], color='red', s=100, zorder=5)
ax2.set_xlabel('높이 차 Δh (m)')
ax2.set_ylabel(r'$|\Delta\nu/\nu| \times 10^{15}$')
ax2.set_title('중력 적색편이: $|\Delta\nu/\nu| = g\Delta h/c^2$')
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('gps_redshift.png', dpi=150)
plt.show()
```

**예상 출력:**
```
GPS 위성 (h = 20,200 km) 상세
  궤도 속도:         3872.5 m/s
  GR 보정:           +45.83 μs/일
  SR 보정:           -7.20 μs/일
  알짜 보정:         +38.63 μs/일
  미보정 시 위치오차: 11.6 km/일
```

---

🧩 **Principle** — 슈바르츠실트 계량의 $g_{tt} = -(1-r_s/r)$에서 정적 관측자의 고유시간 비 $\nu_2/\nu_1 = \sqrt{g_{tt}(r_1)/g_{tt}(r_2)}$가 나오며, 약한 장에서 $\Delta\nu/\nu = -g\Delta h/c^2$로 환원된다.

🔬 **Boundary** — 중성자별·블랙홀 근방은 비섭동 공식이 필요 ($\Delta\nu/\nu \sim 0.2 \to \infty$); 우주론적 적색편이는 메커니즘이 다르며(FLRW 척도 인수) 중력 적색편이와 혼용하면 안 된다.

🪜 **Emergence** — 광격자 시계($10^{-18}$ 정밀도)로 중력 적색편이 측정이 mm 높이 차에서 가능해져 "시계 측지학"이 부상; 중성자별 X선 스펙트럼의 GR 적색편이는 핵물질 상태방정식을 제약한다(→ astrophysics-distilled).

---

<div align="center">

[◀ 이전: 빛의 휘어짐과 중력렌즈](./03-light-bending-lensing.md) · [🏠 README](../README.md) · [다음: 샤피로 시간 지연 ▶](./05-shapiro-delay.md)

</div>

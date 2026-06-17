# ⚛️ 샤피로 시간 지연

*빛은 태양 근처에서 느려진다 — 아니, 더 정확히는 시공간이 거기서 더 "깊어서" 빛이 더 먼 길을 간다. 레이더가 돌아오는 데 200 μs 더 걸리는 이유.*

---

## 🎯 핵심 질문

**빛의 속도는 진공에서 $c$로 일정하다고 배웠는데, 태양 근처를 지나는 레이더 신호는 왜 예상보다 늦게 돌아오는가?**

1964년 어윈 샤피로(Irwin Shapiro)는 GR의 네 번째 고전 검증을 제안했다. 지구에서 수성이나 금성으로 레이더 신호를 보내고, 행성이 태양의 반대편(상합, superior conjunction)에 있을 때 신호가 태양 근처를 지나도록 하면 — GR이 예측하는 추가 지연이 약 200 μs다. 이것은 평탄 시공간 예측과의 차이다.

샤피로 지연의 공식:

$$\Delta t_\text{Shapiro} = \frac{2GM}{c^3}\ln\!\left(\frac{4r_E r_P}{b^2}\right) \approx \frac{4GM_\odot}{c^3}\ln\!\left(\frac{4r_E r_P}{b^2}\right)$$

여기서 $r_E, r_P$는 지구·행성의 태양까지 거리, $b$는 신호가 태양에 최근접하는 거리(충격 파라미터).

---

## 🌍 어디서 나타나나

| 장면 | 지연 크기 | 비고 |
|------|---------|------|
| **수성 레이더 (1966, 샤피로)** | ~200 μs | 최초 측정 |
| **금성 레이더 (1971)** | ~200 μs | 더 정밀한 측정 |
| **화성 레이더 (Viking, 1976)** | ~250 μs | 1000분의 1 정밀도 |
| **카시니 탐사선 (2003)** | ~$6.7\times10^{-5}$ s | PPN $\gamma = 1+(2.1\pm2.3)\times10^{-5}$ |
| **펄서 타이밍** | ms 단위 | 쌍성 펄서에서 동반성 근처 통과 |
| **GPS/GNSS 신호** | ~30 ns/위성 | 고도 보정에 포함 |

---

## 🔍 직관의 함정

**함정 1: "빛이 느려지는 것이다"**
국소 속도 $c$는 변하지 않는다. 변하는 것은 좌표 속도(슈바르츠실트 좌표에서 $dr/dt$)가 태양 근처에서 감소하는 것처럼 보이는 것이다. 이것은 공간이 "더 깊어졌기(gravitational well)" 때문이다 — 빛이 더 많은 휘어진 공간을 통과한다. 샤피로 지연은 기하학적 경로 증가 + 시간 팽창의 복합 효과다.

**함정 2: "등가원리로 충분히 설명된다"**
등가원리의 국소 프레임은 국소 $c$를 보장하지만, 전체 경로의 적분에서 나오는 좌표 지연은 계량의 공간 성분($g_{rr}$)과 시간 성분($g_{tt}$) 모두를 필요로 한다.

**함정 3: "샤피로 지연은 적색편이와 같다"**
적색편이는 광자 주파수의 변화($g_{tt}$ 성분)이고, 샤피로 지연은 왕복 이동 시간의 변화 — 경로 적분에서 나온다. 관련은 있지만 다른 효과다.

**함정 4: "빛 편향이 있으면 경로가 길어지므로 이것이 지연의 원인이다"**
경로 길이 증가도 기여하지만, 주요 기여는 중력 퍼텐셜 때문에 좌표 속도 자체가 느려지는 것이다. 후자가 전자보다 훨씬 크다.

---

## ⚙️ 제1원리 유도

### 1. 슈바르츠실트 시공간에서 빛의 좌표 속도

슈바르츠실트 계량 ($c = G = 1$), 적도면의 null 측지선:

$$-f\,dt^2 + f^{-1}dr^2 + r^2 d\phi^2 = 0, \qquad f = 1 - \frac{2M}{r} \tag{1}$$

태양-지구-행성이 거의 직선으로 놓인 상황에서, 신호가 주로 반지름 방향으로 진행한다($d\phi \approx 0$)고 근사하면:

$$\frac{dr}{dt} = \pm f = \pm\left(1 - \frac{2M}{r}\right) \tag{2}$$

태양 근처($r \sim r_\odot$)에서 $f < 1$이므로 좌표 속도 $|dr/dt| < 1$ (= $c$). 이것이 지연의 직관적 원인이다.

### 2. 일반 방향 빛의 좌표 속도

충격 파라미터 $b$를 가진 경로를 고려. 보존량:

$$E = f\dot{t}, \quad L = r^2\dot{\phi}, \quad b = L/E$$

null 조건 (1)에서:

$$\left(\frac{dr}{dt}\right)^2 = f^2\left(1 - \frac{b^2 f}{r^2}\right) \tag{3}$$

유효 굴절률 $n_\text{eff}$로 쓰면:

$$\frac{dr}{dt} = f\sqrt{1 - \frac{b^2 f}{r^2}} \approx f \quad (r \gg b \text{ 에서}) \tag{4}$$

### 3. 이동 시간 계산

신호가 지구($r_E$)에서 행성($r_P$)까지 가는 데 걸리는 시간 (평탄 시공간과의 차이):

$$t = \int_{r_P}^{r_E} \frac{dr}{|dr/dt|}$$

이를 $b \ll r$ 근사 + $r = \sqrt{x^2 + b^2}$ 변수 치환으로 정리하자.

$x$ 축을 최근접 경로와 수직 방향으로 잡으면 $(r^2 = x^2 + b^2)$:

$$t = \int \frac{dr}{f\sqrt{1 - b^2 f/r^2}}$$

약한 장 $(2M/r \ll 1)$ 근사:

$$\frac{1}{f\sqrt{1-b^2f/r^2}} \approx \frac{1}{1-2M/r}\cdot\frac{1}{\sqrt{1-b^2/r^2}}(1+M/r \cdot \ldots)$$

$r^2 = x^2 + b^2$, $dr = x\,dx/r$ 로 쓰면:

$$t = \int_{-x_E}^{x_P} \frac{dx}{\sqrt{1 - b^2/(x^2+b^2)}}\cdot\frac{1}{1-2M/\sqrt{x^2+b^2}}$$

$\approx \int_{-x_E}^{x_P}\left(1 + \frac{2M}{\sqrt{x^2+b^2}}\right)dx$

$= (x_E + x_P) + 2M\left[\ln\!\left(\frac{x + \sqrt{x^2+b^2}}{b}\right)\right]_{-x_E}^{x_P}$

$= (x_E + x_P) + 2M\ln\!\left(\frac{(x_E + r_E)(x_P + r_P)}{b^2}\right)$

왕복($\times 2$) 시간에서 평탄 시공간 이동 시간 $2(x_E + x_P)$를 빼면:

$$\Delta t_\text{Shapiro} = \frac{4GM}{c^3}\ln\!\left(\frac{(x_E + r_E)(x_P + r_P)}{b^2}\right)$$

태양 상합에서 $b \ll r_E, r_P$이므로 $x_E \approx r_E$, $x_P \approx r_P$:

$$\boxed{\Delta t_\text{Shapiro} = \frac{4GM_\odot}{c^3}\ln\!\left(\frac{4r_E r_P}{b^2}\right)} \tag{5}$$

### 4. PPN 형식

GR이 아닌 일반 이론에서 샤피로 지연의 PPN 표현:

$$\Delta t = \frac{(1+\gamma)}{2}\cdot\frac{4GM_\odot}{c^3}\ln\!\left(\frac{4r_E r_P}{b^2}\right) \tag{6}$$

GR은 $\gamma = 1$. 카시니 측정 결과: $\gamma = 1 + (2.1\pm2.3)\times10^{-5}$. $\square$

### 5. 태양 근처 수성 레이더의 수치 대입

$M_\odot = 1.476\,\text{km}$ (기하 단위), $r_E = 1.496\times10^{11}\,\text{m}$, $r_P = 5.791\times10^{10}\,\text{m}$ (수성), $b = R_\odot = 6.957\times10^8\,\text{m}$ (최근접 경우):

$$\Delta t = \frac{4 \times 6.674\times10^{-11} \times 1.989\times10^{30}}{(3\times10^8)^3}\ln\!\left(\frac{4 \times 1.496\times10^{11} \times 5.791\times10^{10}}{(6.957\times10^8)^2}\right)$$

$$= \frac{4 \times 1.327\times10^{20}}{2.694\times10^{25}}\ln(75400)$$

$$= 1.970\times10^{-5}\,\text{s} \times 11.23 \approx 221\,\mu\text{s}$$

왕복이므로 $\Delta t_\text{round-trip} \approx 221\,\mu\text{s}$. 샤피로(1966)의 최초 측정은 ~$200\,\mu\text{s}$ — GR 예측과 10% 이내에서 일치.

---

## 🧪 실험·관측 증거

| 실험 | 연도 | 측정 | GR 예측 대비 |
|------|------|------|------------|
| 수성 레이더 (Shapiro) | 1966 | $200\pm20\,\mu$s | 10% |
| 금성 레이더 (Shapiro) | 1967–1971 | $180\pm20\,\mu$s | 5% |
| Mariner 6/7 | 1970 | $\gamma = 1.00\pm0.04$ | 4% |
| Viking Lander (화성) | 1976 | $\gamma = 1.000\pm0.001$ | 0.1% |
| VLBI 태양 근처 퀘이사 | 1991 | $\gamma = 0.9998\pm0.0006$ | $6\times10^{-4}$ |
| **카시니 탐사선** | **2003** | $\gamma = 1+(2.1\pm2.3)\times10^{-5}$ | **$2\times10^{-5}$** |

**카시니 (2003):** X-대역(7.2 GHz)과 Ka-대역(34 GHz) 두 주파수로 플라즈마 기여를 분리 → 현재까지 가장 정밀한 $\gamma$ 측정. 이는 스칼라-텐서 중력 이론의 Brans-Dicke 파라미터 $\omega_\text{BD} > 4\times10^4$를 제약한다.

**펄서 타이밍:** 쌍성 펄서에서 동반성(컴패니언) 뒤를 신호가 통과할 때 샤피로 지연이 수 ms 단위로 나타나 펄서 질량을 정밀 측정하는 데 쓰인다.

---

## 🔬 경계

- **$b \to r_s$ (광자 구 근방):** 섭동 공식 (5) 무효. 광자 구($b = 3\sqrt{3}M$) 근방에서 빛이 수십 바퀴 돌아 지연이 무한대로 발산 — 블랙홀 근방에서는 수치 적분이 필요.
- **플라즈마 보정:** 태양풍 전자 플라즈마는 주파수 의존 굴절로 추가 지연을 만든다. 카시니는 다중 주파수(X, Ka 대역)로 이를 분리.
- **다중 반사:** 레이더 신호가 행성 대기나 표면에서 반사되므로 표면 지형 모델이 필요.
- **우주론적 배경:** 우주 팽창은 샤피로 지연에 $H_0/c$ 단위 보정을 더하지만, 태양계 스케일에서는 무시 가능.
- **중력파 지연:** 2017년 GW170817에서 중력파와 감마선이 거의 동시에 도착하여, 중력파 이동 속도 = $c$ 확인 (→ Ch5).

---

## 🧬 횡단 원리

**Fermat 원리의 GR 버전:** 중력 퍼텐셜 $\Phi$가 있는 공간에서 광속은 유효로 $c_\text{eff} = c/(1+2\Phi/c^2)^{-1} \approx c(1+2\Phi/c^2)$가 되어 퍼텐셜 우물 안에서 느려진다. 이 유효 굴절률로 경로 적분하면 샤피로 지연과 빛 편향을 통일적으로 기술할 수 있다.

**PPN 형식의 통일:** 샤피로 지연의 $\frac{1+\gamma}{2}$ 인수는 빛 편향에서의 $\frac{1+\gamma}{2}$와 같다. 시공간 계량의 공간 곡률 계수 $\gamma$가 두 효과에 동일하게 나타나는 것은 GR의 내적 일관성이다.

**최소 시간 원리:** Fermat 원리에서 빛은 경과 시간을 최소화하는 경로를 선택한다 — 굴절률이 변하면 빛이 구부러진다(스넬 법칙). 샤피로 지연은 "중력이 시공간을 굴절률이 높은 매질처럼 만든다"는 것의 정량적 귀결이다 (→ variational-principles).

---

## 🪜 창발

- **펄서 질량 측정:** 쌍성 펄서의 샤피로 지연 → 컴패니언 질량 $m_c$와 인클리네이션(경사각) $i$ 측정 → 중성자별 질량 분포 확립 (→ astrophysics-distilled).
- **중력파 도달 시간:** GW170817의 중력파-감마선 동시 검출로 $|v_\text{GW}/c - 1| < 5\times10^{-16}$ — 중력파 전파 속도 측정 (→ Ch5). 이것은 샤피로 지연의 "중력파 버전"이 $c$와 일치하는지 확인한 것이다.
- **GNSS 보정:** GPS/Galileo/BeiDou 위성 신호에 포함되는 슈바르츠실트 보정에 샤피로 지연이 포함된다.
- **카시니 이후 실험 (BepiColombo):** 수성 탐사선 BepiColombo(2025년 도착 예정)에서 $\gamma$ 측정 정밀도를 $10^{-6}$ 수준으로 향상 목표.

---

## 📐 예측·반증

1. **로그 의존성:** $\Delta t \propto \ln(4r_E r_P/b^2)$ — 태양 상합에서 최대, 멀어질수록 감소. 관측 일정에 따른 지연 변화 곡선이 이 함수형을 따르는지 검증.

2. **주파수 독립성:** GR 샤피로 지연은 광자 에너지(주파수)에 무관하다. 플라즈마 굴절은 $\propto 1/f^2$ 의존 → 다중 주파수 측정으로 GR과 플라즈마 기여 분리.

3. **카시니 한계:** $|\gamma - 1| < 2.3\times10^{-5}$ — Brans-Dicke 이론의 스칼라 장 결합을 $\omega_\text{BD} > 4\times10^4$로 제약한다. $\omega_\text{BD} \to \infty$이면 GR로 수렴.

4. **반증 가능성:** $\gamma \neq 1$이면 GR 외의 다른 중력 이론이다. 현재까지 $\gamma = 1$에서 $2\times10^{-5}$ 이내에서 일치.

---

## 🤔 다음 질문

수성 근일점·빛 편향·중력 적색편이·샤피로 지연까지 네 가지 고전 검증을 모두 유도했다. 다음 문서에서는 이 검증들의 역사와 체계를 PPN 형식으로 통합하고, 중력파·EHT 사건의 지평선 영상으로 GR 검증이 어디까지 왔는지 — 그리고 GR이 아직 깨지지 않은 이유를 조망한다.

---

## 📚 연습문제

**[기초]** 수성이 태양 뒤편에 있을 때($b = R_\odot$), 지구-수성 왕복 레이더의 샤피로 지연을 공식 (5)로 계산하라. 광자가 추가로 이동하는 거리 $c\Delta t$는 몇 km인가?

<details><summary>해설</summary>

공식 (5), $b = R_\odot = 6.957\times10^8\,\text{m}$:

$$\Delta t = \frac{4GM_\odot}{c^3}\ln\!\left(\frac{4 r_E r_P}{b^2}\right)$$

수치:
- $4GM_\odot/c^3 = 4 \times 1.327\times10^{20}/(3\times10^8)^3 = 1.970\times10^{-5}\,\text{s}$
- $r_E = 1.496\times10^{11}\,\text{m}$, $r_P(\text{수성}) = 5.791\times10^{10}\,\text{m}$
- $4r_E r_P/b^2 = 4\times1.496\times10^{11}\times5.791\times10^{10}/(6.957\times10^8)^2 = 7.11\times10^4$
- $\ln(7.11\times10^4) = 11.17$

$$\Delta t = 1.970\times10^{-5} \times 11.17 = 2.20\times10^{-4}\,\text{s} = 220\,\mu\text{s}$$

추가 이동 거리:
$$c\Delta t = 3\times10^8 \times 2.20\times10^{-4} = 66,000\,\text{m} = 66\,\text{km}$$

빛이 $\sim66\,\text{km}$ 더 이동하는 시간이다. 이 값을 $\sim2$억 km 왕복 거리와 비교하면 $\sim3\times10^{-7}$의 상대 지연이다. $\square$

</details>

---

**[심화]** 슈바르츠실트 계량에서 빛의 샤피로 지연을 정확한 측지선 적분으로 구하라. 즉 $t = \int (E/f)\,d\lambda$를 사용하여 $r_1$에서 $r_2$까지의 좌표 시간을 구하고, 평탄 시공간과의 차이를 1차까지 전개하여 식 (5)를 유도하라.

<details><summary>해설</summary>

Null 측지선 (3)에서 $d\lambda = dr/[\dot{r}]$:

$$t = \int_{r_1}^{r_2}\frac{dt}{dr}dr = \int_{r_1}^{r_2}\frac{dt/d\lambda}{dr/d\lambda}dr$$

$\dot{t} = E/f$, null 조건에서:

$$\dot{r}^2 = E^2 - \frac{b^2 E^2 f}{r^2} = E^2\left(1 - \frac{b^2 f}{r^2}\right)$$

따라서:

$$\frac{dt}{dr} = \frac{E/f}{E\sqrt{1-b^2f/r^2}} = \frac{1}{f\sqrt{1-b^2f/r^2}}$$

$f = 1 - 2M/r$로 전개:

$$\frac{1}{f\sqrt{1-b^2 f/r^2}} = \frac{1}{(1-2M/r)\sqrt{1-b^2/r^2 + 2Mb^2/r^3}}$$

$$\approx \left(1 + \frac{2M}{r}\right)\frac{1}{\sqrt{1-b^2/r^2}}\left(1 + \frac{Mb^2}{r^3(1-b^2/r^2)}\right)$$

$r = x^2 + b^2$ 치환 ($x$: 최근접점에서의 종단 거리)으로 적분하면 본문과 동일한 결과를 얻는다.

주요 기여:
1. 0차 ($M=0$): $\int_{r_1}^{r_2} \frac{dr}{\sqrt{1-b^2/r^2}} = \sqrt{r_2^2 - b^2} + \sqrt{r_1^2 - b^2}$ (평탄 이동 시간)
2. 1차 ($M$ 항): $\int_{r_1}^{r_2}\frac{2M}{r\sqrt{1-b^2/r^2}}dr = 2M\left[\ln\!\left(\frac{r+\sqrt{r^2-b^2}}{b}\right)\right]_{r_1}^{r_2}$

왕복 지연 ($r_1 = r_P$, $r_2 = r_E$, 왕복 $\times2$):

$$\Delta t_\text{Shapiro} = 4M\ln\!\left(\frac{(x_P+r_P)(x_E+r_E)}{b^2}\right) \approx \frac{4GM_\odot}{c^3}\ln\!\left(\frac{4r_P r_E}{b^2}\right) \quad \square$$

</details>

---

**[논문 비평]** 카시니(2003)의 샤피로 지연 측정은 PPN 매개변수 $\gamma$를 $2\times10^{-5}$ 정밀도로 측정했다. (a) 이 측정이 왜 태양 근처를 지나는 전파를 사용했는지, 최대 지연이 어떤 상합 기하에서 나오는지 설명하라. (b) 다중 주파수 관측이 플라즈마 기여를 어떻게 분리하는지 설명하라. (c) $\gamma$를 $10^{-7}$ 수준으로 측정하면 어떤 물리 이론을 제약/기각할 수 있는지 논하라.

<details><summary>해설</summary>

**(a) 기하:**
샤피로 지연은 $\ln(4r_E r_P/b^2)$에 비례하므로 $b$가 작을수록 크다 — 태양 상합(신호가 태양 바로 뒤를 지날 때) 에서 $b = R_\odot$ 수준으로 최소화되어 지연 최대. 카시니는 2002년 6월 태양 상합 기간 동안 Goldstone/캔버라 심우주 안테나로 X-band (7.2 GHz), Ka-up (34 GHz), Ka-down (32 GHz)을 사용했다. 카시니가 토성 궤도($r_P \sim 9.6\,\text{AU}$)에 있어 $r_E r_P$가 크고 지연이 최대화.

**(b) 플라즈마 분리:**
자유 전자 플라즈마가 전자기파에 미치는 굴절 지연: $\Delta t_\text{plasma} \propto n_e / f^2$ ($f$: 주파수). GR 샤피로 지연은 주파수 무관. 두 주파수 $f_1, f_2$에서 측정:

$$\Delta t_\text{GR} = \Delta t_1 - \frac{f_2^2 \Delta t_1 - f_1^2 \Delta t_2}{f_1^2 - f_2^2}\cdot\frac{f_1^2}{f_2^2}$$

(정확한 조합은 측정 채널 수와 관련 — 카시니는 3채널로 GR과 플라즈마를 동시 분리)

**(c) $\gamma \sim 10^{-7}$ 의 물리:**
스칼라-텐서 이론(Brans-Dicke): $\gamma = (1+\omega_\text{BD})/(2+\omega_\text{BD})$에서 $|\gamma-1| < 10^{-7}$이면 $\omega_\text{BD} > 5\times10^6$ — 동등 원리 위반 스칼라 장은 극도로 약하게 결합되어야 한다. 추가 차원 이론: Kaluza-Klein 형 이론에서 $\gamma$가 1에서 벗어나는 정도가 여분 차원 크기에 연결 → 여분 차원 스케일 제약. 암흑에너지 스칼라장(quintessence): 일부 모델에서 $\gamma$의 미세 이탈이 예상 → 검출 또는 기각. BepiColombo ($\gamma$ to $10^{-6}$)와 미래 GRACE-FO/Solar Gravity Probe 등에서 달성 목표.

</details>

---

## 🧮 수치 실험

### 실험 1 — 샤피로 지연의 시간 변화 곡선 (수치 적분)

```python
"""
샤피로 시간 지연: 태양 상합 전후 지연 변화
- 해석 공식과 비교
- 카시니 궤도 모사
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# ── 물리 상수 (SI)
G    = 6.674e-11
c    = 2.998e8
M_s  = 1.989e30         # 태양 질량
GM   = G * M_s
AU   = 1.496e11         # m
R_sun = 6.957e8         # m

# ── 기하 단위 환원
GM_c3 = GM / c**3       # s
print(f"4GM/c³ = {4*GM_c3*1e6:.3f} μs")

# ── 샤피로 지연 해석 공식
def shapiro_delay(r_E, r_P, b, two_way=True):
    """왕복 샤피로 지연 (s)"""
    arg = 4 * r_E * r_P / b**2
    dt = 4 * GM_c3 * np.log(arg)
    return dt if two_way else dt/2

# ── 상합 전후 지연 변화 시뮬레이션
# 지구(r_E = 1 AU), 수성(r_P = 0.39 AU)
r_E = 1.0 * AU
r_P = 0.387 * AU

# 상합 기준으로 일 수 (y축: 최소 충격파라미터 b(t))
days = np.linspace(-40, 40, 1000)   # 상합 전후 ±40일
omega_mercury = 2*np.pi / (87.97 * 86400)  # 수성 각속도

# 행성의 각도 (태양 상합 = day 0)
# b(t) = b_min / sin(각도)  근사: b ≈ r_P * |angle - pi|  for small angles
# 실제로: b(t)를 상합 근방 선형 근사
omega_rel = omega_mercury  # 수성 각속도 (지구 상대적 운동 포함)
b_min = R_sun * 1.5  # 최소 충격파라미터 (태양 반지름 1.5배)

# 가정: 수성이 하늘에서 일 당 0.5도씩 이동
deg_per_day = 1.5   # 상합 근방 최대 이동 속도 deg/day
angle_rad = np.deg2rad(days * deg_per_day)
b_t = r_P * np.abs(np.tan(angle_rad))
b_t = np.where(b_t < b_min, b_min, b_t)   # 최솟값 제한

dt_t = np.array([shapiro_delay(r_E, r_P, b) * 1e6   # μs
                 for b in b_t])

# ── 피크 지연
idx_max = np.argmin(b_t)
print(f"\n최대 샤피로 지연: {dt_t[idx_max]:.1f} μs (b = {b_t[idx_max]/R_sun:.2f} R_sun)")
print(f"해석 공식 확인:   {shapiro_delay(r_E, r_P, b_min)*1e6:.1f} μs")

# ── 다양한 충격 파라미터 비교
b_array = np.array([1, 2, 5, 10, 20]) * R_sun
print("\n충격 파라미터별 샤피로 지연:")
for b in b_array:
    dt = shapiro_delay(r_E, r_P, b) * 1e6
    print(f"  b = {b/R_sun:.0f} R_sun: Δt = {dt:.1f} μs")

# ── 카시니 (r_P ~ 9.6 AU)
r_cass = 9.6 * AU
b_cass = R_sun  # 최소 b
dt_cass = shapiro_delay(r_E, r_cass, b_cass)
print(f"\n카시니 (r=9.6 AU, b=R_sun): Δt = {dt_cass*1e6:.1f} μs")

# ── PPN 게이지: γ ≠ 1일 때 지연 변화
gamma_values = [0.999, 1.000, 1.001]
b = R_sun
print(f"\nPPN γ에 따른 지연 (b=R_sun, 수성):")
for gam in gamma_values:
    dt_ppn = (1+gam)/2 * 4*GM_c3 * np.log(4*r_E*r_P/b**2) * 1e6
    print(f"  γ = {gam:.3f}: Δt = {dt_ppn:.2f} μs")

# ── 시각화
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

ax = axes[0]
ax.plot(days, dt_t, 'b-', lw=2)
ax.axvline(0, color='k', ls='--', lw=1, alpha=0.5, label='상합 (conjunction)')
ax.set_xlabel('상합으로부터 경과 일수 (일)')
ax.set_ylabel('샤피로 지연 (μs)')
ax.set_title('수성 레이더 샤피로 지연 (상합 전후)')
ax.legend(fontsize=10)
ax.grid(True, alpha=0.3)

# 충격 파라미터 vs 지연
ax2 = axes[1]
b_range = np.linspace(R_sun, 20*R_sun, 500)
dt_range = np.array([shapiro_delay(r_E, r_P, b)*1e6 for b in b_range])
ax2.plot(b_range/R_sun, dt_range, 'r-', lw=2, label='수성')
dt_cass_range = np.array([shapiro_delay(r_E, r_cass, b)*1e6 for b in b_range])
ax2.plot(b_range/R_sun, dt_cass_range, 'g-', lw=2, label=f'카시니 ({r_cass/AU:.1f} AU)')
ax2.set_xlabel('충격 파라미터 b / R_sun')
ax2.set_ylabel('샤피로 지연 (μs)')
ax2.set_title('충격 파라미터별 샤피로 지연')
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3)
ax2.set_xscale('log')

plt.tight_layout()
plt.savefig('shapiro_delay.png', dpi=150)
plt.show()
```

### 실험 2 — 수치 측지선 적분으로 샤피로 지연 직접 계산

```python
"""
슈바르츠실트 null 측지선 수치 적분으로 샤피로 지연 계산
(해석 공식과 비교)
"""
import numpy as np
from scipy.integrate import quad

G_geom = 1.0  # 기하 단위 M=1
c_geom = 1.0

def integrand(r, b, M=1.0):
    """dt/dr = 1 / [f * sqrt(1 - b²f/r²)]"""
    f = 1 - 2*M/r
    discriminant = 1 - b**2 * f / r**2
    if discriminant <= 0:
        return np.inf
    return 1.0 / (f * np.sqrt(discriminant))

def flat_integrand(r, b):
    """평탄 시공간 dt/dr = 1/sqrt(1 - b²/r²)"""
    return 1.0 / np.sqrt(1 - b**2/r**2)

# ── 기하 단위 (M=1)
M = 1.0
b_values = [10, 20, 50, 100]  # M 단위
r1 = 50   # 관측자 (지구)
r2 = 200  # 반사체 (행성)

print("샤피로 지연 (M 단위)")
print(f"{'b/M':>8} {'수치 Δt':>12} {'해석 Δt':>12} {'상대 차이':>12}")
print("-"*48)
for b in b_values:
    r_min = b   # 최근접 거리 ≈ b (약한 장)

    # 수치 적분
    t_gr, _ = quad(integrand, r_min*1.001, r2, args=(b, M), limit=200)
    t_flat, _ = quad(flat_integrand, r_min*1.001, r2, args=(b,), limit=200)
    # (r_min → r1) + (r_min → r2) 양쪽
    t_gr_left, _ = quad(integrand, r_min*1.001, r1, args=(b, M), limit=200)
    t_flat_left, _ = quad(flat_integrand, r_min*1.001, r1, args=(b,), limit=200)

    dt_numerical = 2*((t_gr + t_gr_left) - (t_flat + t_flat_left))

    # 해석 공식 (기하 단위)
    dt_analytic = 4*M * np.log(4*r1*r2/b**2)

    rel_diff = (dt_numerical - dt_analytic)/dt_analytic * 100
    print(f"{b:>8.0f} {dt_numerical:>12.4f} {dt_analytic:>12.4f} {rel_diff:>11.2f}%")
```

---

🧩 **Principle** — 슈바르츠실트 null 측지선에서 좌표 시간 적분 $t = \int dr/[f\sqrt{1-b^2f/r^2}]$은 평탄 시공간보다 $\Delta t = (4GM/c^3)\ln(4r_E r_P/b^2)$ 더 걸리며, 이는 PPN 계수 $\gamma$ (공간 곡률)를 직접 측정한다.

🔬 **Boundary** — $b \to 3\sqrt{3}M$ (광자 구)에서 지연 발산; 플라즈마 굴절($\propto 1/f^2$)과 반드시 주파수로 분리해야 하며, 블랙홀 지평선 근방은 수치 측지선 전산화가 필요하다.

🪜 **Emergence** — 샤피로 지연은 펄서 질량 측정 → 중성자별 상태방정식(→ astrophysics)·카시니 PPN $\gamma$ 측정 → 스칼라-텐서 중력 제약·BepiColombo($10^{-6}$ 목표)로 이어지며, 중력파의 "광속 도달"이 GW170817에서 확인되었다(→ Ch5).

---

<div align="center">

[◀ 이전: 중력 적색편이 측정](./04-redshift-measurement.md) · [🏠 README](../README.md) · [다음: GR 검증의 역사 ▶](./06-tests-of-gr.md)

</div>

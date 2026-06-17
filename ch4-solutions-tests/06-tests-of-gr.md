# ⚛️ GR 검증의 역사

*근일점 세차에서 블랙홀 사진까지 110년 — 일반상대론은 지금까지 모든 정밀 시험을 통과했다. 그리고 바로 그것이 "이 이론이 언제 깨질지"를 더욱 궁금하게 만든다.*

---

## 🎯 핵심 질문

**일반상대론은 지금까지 어떤 시험을 받아 왔으며, 그 모든 시험에서 왜 통과했는가? 그리고 아직 GR이 깨지지 않은 영역은 어디인가?**

1915년 아인슈타인이 장방정식을 발표한 이래, GR은 태양계 안에서, 쌍성 펄서에서, LIGO의 레이저 간섭계에서, 사건의 지평선 망원경(EHT)에서 — 총 9자리 이상의 정밀도로 반복 검증되었다. 그러나 GR이 더 강력해지는 것은 그것이 "검증되었다"는 것이 아니라, 그것이 **아직 깨지지 않았다**는 것이다 — 특이점과 양자 스케일에 새 물리가 숨어 있다.

이 문서는 GR 검증의 역사를 체계적으로 조망하고, PPN(매개변수화 후뉴턴) 형식으로 모든 검증을 통합하며, GR이 설명하지 못하는 곳을 명시한다.

---

## 🌍 어디서 나타나나

**GR 검증의 분류:**

| 분류 | 시대 | 대표 실험 | 정밀도 |
|------|------|---------|--------|
| **고전 3대 검증** | 1915–1960 | 수성 근일점, 빛 편향, 중력 적색편이 | 1–10% |
| **제4 고전 검증** | 1964–1976 | 샤피로 지연 | 0.1% |
| **강한 장 검증** | 1974– | 쌍성 펄서, 중성자별 | $10^{-3}$–$10^{-4}$ |
| **직접 중력파** | 2015– | LIGO GW150914 | 파형 일치 |
| **블랙홀 사진** | 2019– | EHT M87*, Sgr A* | 수 % |
| **GPS/GNSS** | 1978– | 위성 시계 보정 | 일상적 활용 |

---

## 🔍 직관의 함정

**함정 1: "GR은 완성된 이론이다"**
GR은 고전 중력의 가장 정밀하고 완전한 이론이지만, 특이점($r = 0$, 우주 빅뱅 직후)에서 곡률이 발산하며 예측력을 잃는다. 이것은 GR 자신이 "나는 여기서 틀렸다"고 말하는 것이다 — 새 물리(양자중력)가 필요하다.

**함정 2: "PPN 형식은 GR만 검증한다"**
PPN 형식은 GR을 포함한 모든 공변 중력 이론을 통일적으로 매개변수화하여 비교한다 — $\gamma$, $\beta$, $\xi$, $\alpha_i$, $\zeta_i$ 등 10개 매개변수로. GR의 예측값($\gamma = \beta = 1$, 나머지 0)이 맞는지를 측정하는 것이다.

**함정 3: "LIGO가 중력파를 검출했으니 GR이 맞다"**
LIGO의 신호는 GR 파형(수치 상대론 계산)과 놀랍도록 일치하지만, 이것은 강한 장·고속 영역에서의 GR 검증이지 "완전한 검증"이 아니다. 특이점 내부, 플랑크 스케일에서는 여전히 GR이 깨질 수 있다.

**함정 4: "빛 편향 측정이 곧 에딩턴 실험이다"**
에딩턴(1919)의 결과는 오차가 크고 논란이 있었다. 현대 VLBI는 에딩턴보다 $10^4$배 높은 정밀도로 같은 효과를 측정한다 — 이것이 진짜 "GR이 검증되었다"고 말할 수 있는 근거다.

---

## ⚙️ 제1원리 유도

### 1. PPN 형식: 일반 중력 이론의 공통 언어

후뉴턴(post-Newtonian) 전개에서 가장 일반적인 약한 장 계량은 10개의 PPN 파라미터로 쓸 수 있다. 구형 대칭, 정적 극한에서 핵심 두 파라미터:

$$g_{00} = -1 + 2U - 2\beta U^2 + \ldots \tag{1}$$

$$g_{ij} = \delta_{ij}(1 + 2\gamma U) + \ldots \tag{2}$$

여기서 $U = GM/r$ (뉴턴 퍼텐셜). 두 핵심 파라미터:
- $\gamma$: 단위 질량당 공간 곡률 ("공간 곡률 계수")
- $\beta$: 비선형 중첩(퍼텐셜의 자기-에너지 기여)

**GR의 값:** $\gamma = 1$, $\beta = 1$.

각 GR 검증과 PPN 매개변수의 관계:

| 검증 | PPN 관계식 | GR 예측 | 실측 |
|------|-----------|---------|------|
| 빛 편향 | $\delta\phi = \frac{1+\gamma}{2}\frac{4GM}{c^2 b}$ | $\gamma = 1$ | $|1-\gamma| < 2.3\times10^{-5}$ |
| 샤피로 지연 | $\Delta t = \frac{1+\gamma}{2}\frac{4GM}{c^3}\ln(\ldots)$ | $\gamma = 1$ | 동상 |
| 수성 근일점 | $\delta\phi = \frac{6\pi GM}{c^2 a(1-e^2)}\frac{2+2\gamma-\beta}{3}$ | $2\gamma-\beta = 1$ | 1% 수준 |
| 근일점 (강한 장) | PPN + $\hat\beta$ (강한 장 보정) | 이론 0 | 쌍성 펄서로 $\lesssim 10^{-3}$ |

### 2. 고전 3대 검증의 통합 뷰

**수성 근일점** (Ch4-02 상세 유도): GR 항 $3Mu^2$이 1공전당 $\delta\phi = 6\pi GM/c^2 a(1-e^2)$의 세차. PPN:

$$\delta\phi = \frac{6\pi GM}{c^2 a(1-e^2)}\cdot\frac{2+2\gamma-\beta}{3}$$

GR ($\gamma = \beta = 1$): 계수 $= 1$ → 43.0″/세기.

**빛 편향** (Ch4-03 상세 유도): $\alpha = (1+\gamma)/2 \times 4GM/c^2 b$.

**중력 적색편이** (Ch4-04 상세 유도): PPN 형식에서 $\Delta\nu/\nu = (1+\alpha)\,g\Delta h/c^2$. 등가원리를 위반하지 않으면 $\alpha = 0$ → GR 예측과 동일. 측정: $|\alpha| < 2\times10^{-4}$ (Gravity Probe A).

### 3. 강한 장 검증: 쌍성 펄서

헐스와 테일러(1974)가 발견한 PSR 1913+16은 두 개의 중성자별로 이루어진 쌍성 펄서다. 이 계는 GR의 강한 장 검증의 보고다:

**세차:** 근일점 세차 4.226574°/년 — GR 예측과 0.003% 일치.

**에너지 손실 (중력파):** 궤도 주기가 매년 $76.5\,\mu\text{s}$씩 줄어드는 것이 관측된다. GR의 사중극 복사 공식:

$$\dot{P}_b = -\frac{192\pi}{5}\left(\frac{2\pi GM_c}{P_b c^3}\right)^{5/3}\frac{(1+73e^2/24+37e^4/96)}{(1-e^2)^{7/2}} \tag{3}$$

예측값: $\dot{P}_b^\text{GR} = -2.40242\times10^{-12}$.
관측값: $\dot{P}_b^\text{obs} = -2.4184\times10^{-12}$ (0.7% 일치).

이것은 중력파가 에너지를 운반한다는 **간접 증거** — LIGO 이전에 이미 중력파의 존재가 확립되었다. 헐스·테일러는 1993년 노벨 물리학상.

### 4. 직접 중력파: GW150914 (2015)

LIGO가 2015년 9월 14일 검출한 GW150914는:
- 두 블랙홀 ($\sim36 M_\odot$, $\sim29 M_\odot$) 병합
- 변형(strain) $h \sim 10^{-21}$, 주파수 35–150 Hz
- GR 파형과 95% 이상 일치
- 거리 $\sim410\,\text{Mpc}$

GR 검증 측면:
- **비선형 중력파 영역:** 마지막 수 ms의 "링다운(ringdown)"이 GR의 준정규 모드(quasinormal mode)와 일치 → 블랙홀 무모 정리(no-hair theorem) 검증
- **중력파 전파 속도:** 광속과의 차이 $|v_\text{GW}/c - 1| < 10^{-15}$ (후속 이벤트들로부터)

### 5. 사건의 지평선 망원경 (EHT, 2019·2022)

**M87* (2019):** 질량 $6.5\times10^9 M_\odot$, 거리 55 Mpc. 관측된 블랙홀 그림자 반지름 $\approx 2.6 r_s$ — GR 예측 $(2.6\pm0.5)r_s$와 일치.

**Sgr A* (2022):** 은하 중심 블랙홀, 질량 $4\times10^6 M_\odot$. 광자 고리 구조 확인.

광자 고리는 슈바르츠실트 계량의 광자 구($r = 3M$)에서 불안정 원형 궤도를 도는 빛이 망원경 방향으로 방출될 때 나타난다. 고리 각크기:

$$\theta_\text{shadow} \approx 5.2 \frac{GM}{c^2 D} \tag{4}$$

($D$: 블랙홀까지 거리). M87*: $\theta_\text{shadow} \approx 42\,\mu\text{arcsec}$ — EHT 분해능으로 검출 가능.

### 6. GR이 깨지지 않은 곳의 체계적 정리

**현재 GR이 검증된 체제:**

| 체제 | 검증 | 정밀도 |
|------|------|--------|
| 약한 장·느린 속도 | GPS, 파운드-레브카 | $10^{-4}$–$10^{-18}$ |
| 약한 장·고속(빛) | VLBI, 샤피로 | $2\times10^{-5}$ |
| 강한 장·느린 속도 | 쌍성 펄서 세차 | $10^{-3}$–$10^{-4}$ |
| 강한 장·고속(중력파) | LIGO 링다운 | 수 % |
| 극한 강한 장(사건의 지평선) | EHT 그림자 | 수 % |

**아직 GR이 검증되지 않은 체제:**

| 체제 | 이유 | 필요한 이론 |
|------|------|------------|
| 특이점 내부 ($r = 0$) | 곡률 $\to\infty$, 예측력 소멸 | 양자중력 |
| 플랑크 스케일 ($\ell_P \sim 10^{-35}$ m) | 양자 요동이 지배 | 양자중력 |
| 블랙홀 정보 역설 | 호킹 복사 + 유니터리 진화 모순 | 양자중력/홀로그래피 |
| 우주 초기 (빅뱅 $t < t_\text{Planck}$) | 위와 동일 | 양자우주론 |
| 암흑에너지 물리 | $\Lambda$ = 상수인가 동적 스칼라인가 | 미결 |

이것들이 GR 다음의 물리 — "새 물리"가 있어야 할 곳들이다. $\square$

---

## 🧪 실험·관측 증거

### 고전 3대 + 제4 검증

| 검증 | 최초 | 최신 정밀도 | 측정 방법 |
|------|------|-----------|---------|
| 수성 근일점 | 1859 (발견) / 1915 (GR 해석) | ±0.04″/세기 (MESSENGER) | 레이더·우주선 추적 |
| 빛 편향 | 1919 (에딩턴) | $|1-\gamma| < 2.3\times10^{-5}$ | VLBI·카시니 |
| 중력 적색편이 | 1959 (파운드-레브카) | $10^{-4}$ (Gravity Probe A) | Mössbauer·원자시계 |
| 샤피로 지연 | 1966 (수성) | $2\times10^{-5}$ (카시니) | 레이더·우주선 |

### 강한 장 검증

| 검증 | 시스템 | 정밀도 |
|------|--------|--------|
| 근일점 세차 | PSR 1913+16 | 0.003% |
| 궤도 감소 (중력파 방출) | PSR 1913+16 | 0.7% |
| Shapiro 지연 (쌍성) | PSR J0437-4715 | 천분의 일 수준 |
| 쌍 펄서 PSR J0737-3039A/B | 7가지 GR 효과 동시 검증 | 0.05% 이하 |

### 직접 중력파 (LIGO/Virgo/KAGRA)

| 이벤트 | 연도 | 검증 내용 |
|--------|------|---------|
| GW150914 | 2015 | 블랙홀 병합, 중력파 파형 GR 일치 |
| GW170817 | 2017 | 중성자별 병합 + 감마선 동시, $v_\text{GW} = c$ |
| O3 전체 (~90 이벤트) | 2019–2020 | 다중 GR 위반 파라미터 $< 10^{-2}$–$10^{-3}$ |

---

## 🔬 경계

- **특이점:** GR의 자체 예측으로 곡률이 무한대로 발산하는 곳 — 이론이 스스로의 한계를 표시한다.
- **양자중력:** 플랑크 에너지 $E_P = \sqrt{\hbar c^5/G} \approx 1.22\times10^{19}\,\text{GeV}$에서 중력의 양자 효과가 중요해진다. 현재 최고 에너지 입자 가속기(LHC $\sim 10^4\,\text{GeV}$)는 이 스케일에 $10^{15}$배 미치지 못한다.
- **암흑에너지:** 우주 가속 팽창($\Lambda$)의 정체가 GR의 우주상수인지, 동적 스칼라장(quintessence)인지 미결.
- **암흑물질:** GR은 암흑물질의 중력 효과를 기술하지만, 그 정체(입자인지 수정 중력인지)는 미결.
- **수정 중력:** MOND(MOdified Newtonian Dynamics), $f(R)$ 중력, 스칼라-텐서 이론 — 은하 스케일에서 GR의 "수정"을 제안하지만, 강한 장 검증이 이들을 제약한다.

---

## 🧬 횡단 원리

**PPN과 변분원리:** PPN 형식의 $\gamma, \beta$ 매개변수는 임의의 변분 원리에서 나오는 중력 이론의 "지문"이다 — 어떤 작용 $S[g_{\mu\nu}, \phi, ...]$를 쓰느냐에 따라 PPN 값이 달라진다. GR의 아인슈타인-힐베르트 작용 $\propto \int R\sqrt{-g}\,d^4x$만이 $\gamma = \beta = 1$을 주며, 다른 항(예: $\int f(R)\sqrt{-g}\,d^4x$)은 다른 값을 준다. 따라서 PPN 측정 = 작용 원리의 간접 측정이다 (→ variational-principles, least-action-everywhere).

**대칭과 보존:** GR의 일반 공변성(diffeomorphism invariance) → 에너지-운동량 보존 $\nabla^\mu T_{\mu\nu} = 0$ → 쌍성 궤도의 에너지 손실이 정확히 중력파 사중극 복사로 설명된다. 대칭 = 보존 = 예측력의 사슬이다 (→ least-action-everywhere).

**블랙홀 무모 정리 (no-hair theorem):** GR에서 블랙홀은 질량 $M$, 전하 $Q$, 각운동량 $J$만으로 완전히 기술된다. LIGO의 링다운 파형이 이를 검증한다 — 이것은 GR이 강한 장에서 정보를 얼마나 완전하게 기술하는가의 시험이다. 그러나 블랙홀 정보 역설은 이 "완전함"에 도전한다.

---

## 🪜 창발

- **블랙홀 물리 (→ black-holes-distilled L4):** GR 검증은 블랙홀이 실제로 존재한다는 근거 — EHT 사진, LIGO 병합 파형. 호킹 복사, 정보 역설은 여기서 GR + 양자역학의 충돌이다.
- **중력파 천문학 (→ astrophysics-distilled L4):** LIGO/Virgo/KAGRA의 90+ 이벤트 목록(GWTC). 다중신호 천문학(중력파 + 전자기파 + 중성미자) — 새로운 우주 관측 창.
- **우주론 (→ cosmology-distilled L4):** $H_0$ 장력(tension) — CMB 데이터와 국소 측정의 불일치. GR이 우주론적 스케일에서도 맞는지 검증 진행 중.
- **양자중력 (→ quantum-gravity-distilled L5):** 특이점·플랑크 스케일에서 GR이 깨지는 곳 → 끈이론·루프 양자중력·인과 집합 등의 후보가 경쟁.
- **LISA (2030년대):** 우주 중력파 검출기 — 초대질량 블랙홀 병합·은하계 쌍성의 GR 파형을 마이크로헤르츠 주파수에서 검증.

---

## 📐 예측·반증

1. **PSR J0737-3039A/B (이중 펄서):** 7가지 GR 관측량 — 근일점 세차, Shapiro 지연, 궤도 감소, 프레임 끌림, 스핀-궤도 세차, 시간 팽창 — 이 모두 GR과 일치해야 한다. 현재 0.05% 정밀도에서 일치.

2. **BepiColombo (2025):** 수성 궤도에서 PPN $\gamma$ 측정 $< 10^{-6}$ 목표. 만약 $|\gamma - 1| > 10^{-6}$이면 새로운 스칼라 장의 증거.

3. **LISA 링다운:** 초대질량 블랙홀 병합의 링다운 주파수와 감쇠율이 GR의 준정규 모드(퀘이시노말 모드, QNM)와 일치해야 한다. GR 무모 정리 $(M, J)$에 의해 결정되는 스펙트럼이다.

4. **반증 가능성:** PPN 매개변수 하나라도 GR 예측값에서 $3\sigma$ 이상 벗어나면 GR 기각. 지금까지 그런 일은 없었다. 따라서 GR은 가장 강하게 반증 가능한 이론 중 하나이며, 아직 반증되지 않았다.

---

## 🤔 다음 질문

고전 3대 검증 + 샤피로 지연 + 중력파 + EHT까지 GR은 모든 시험을 통과했다. 그러나 이것들은 모두 "고전적 GR"의 영역 — 양자 효과가 무시 가능한 곳이다. 다음 챕터에서는 GR의 또 다른 예측, 시공간의 잔물결인 중력파를 제1원리에서 유도한다. 아인슈타인이 1916년에 예측하고 LIGO가 99년 뒤에 검출한 그것 — 약한 장 근사 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$에서 파동방정식이 나오는 과정을 한 줄씩 추적한다.

---

## 📚 연습문제

**[기초]** PPN 매개변수 $\gamma, \beta$에서 수성 근일점 세차 공식 $\delta\phi = \frac{6\pi GM}{c^2 a(1-e^2)}\cdot\frac{2+2\gamma-\beta}{3}$를 이용해: (a) GR ($\gamma = \beta = 1$)에서 수치를 계산하라. (b) Brans-Dicke 이론에서 $\gamma = (1+\omega)/(2+\omega)$, $\beta = 1$로 놓으면 $\omega = 500$일 때 수성 세차가 GR 값과 얼마나 다른지 계산하라.

<details><summary>해설</summary>

**(a) GR:**
$\frac{2+2\times1-1}{3} = \frac{3}{3} = 1$. 계수 1 → Ch4-02의 결과와 동일: 43.0″/세기. $\checkmark$

**(b) Brans-Dicke $\omega = 500$:**
$$\gamma = \frac{501}{502} = 0.99801$$

$$\frac{2+2\gamma-\beta}{3} = \frac{2+2\times0.99801-1}{3} = \frac{2.99602}{3} = 0.99867$$

수성 세차: $43.0 \times 0.99867 = 42.94$″/세기

차이: $43.0 - 42.94 = 0.06$″/세기

MESSENGER 측정 오차 $\pm0.04$″/세기이므로 $\omega = 500$은 이론적으로 구분 가능. 실제로 빛 편향 측정에서 $|\gamma - 1| < 2.3\times10^{-5}$이므로 $\omega > 4\times10^4$ — Brans-Dicke를 훨씬 더 강하게 제약한다.

</details>

---

**[심화]** 헐스-테일러 쌍성 펄서 PSR 1913+16의 궤도 주기 감소 $\dot{P}_b$를 GR 사중극 복사 공식 (3)으로 계산하고 관측값과 비교하라. 필요한 파라미터: $m_1 = 1.4408 M_\odot$, $m_2 = 1.3873 M_\odot$, $P_b = 7.75$ 시간, $e = 0.6171$.

<details><summary>해설</summary>

공식 (3):
$$\dot{P}_b = -\frac{192\pi}{5}\left(\frac{2\pi G\mathcal{M}_c}{c^3 P_b}\right)^{5/3}\frac{f(e)}{1}$$

여기서 처프 질량 $\mathcal{M}_c = (m_1 m_2)^{3/5}/(m_1+m_2)^{1/5}$, $f(e) = (1+73e^2/24+37e^4/96)/(1-e^2)^{7/2}$.

수치 ($m_1 = 1.4408 M_\odot = 2.865\times10^{30}\,\text{kg}$, $m_2 = 2.760\times10^{30}\,\text{kg}$, $P_b = 27903\,\text{s}$, $e = 0.6171$):

총 질량 $M_\text{tot} = 2.828 M_\odot$, 처프 질량:

$$\mathcal{M}_c = \frac{(m_1 m_2)^{3/5}}{(m_1+m_2)^{1/5}} = \frac{(1.4408\times1.3873)^{3/5}}{(2.8281)^{1/5}} M_\odot$$

$= \frac{(1.9985)^{0.6}}{(2.8281)^{0.2}} M_\odot = \frac{1.7083}{1.2313} M_\odot = 1.3875 M_\odot$

이심률 함수:
$$f(0.6171) = \frac{1+73(0.6171)^2/24+37(0.6171)^4/96}{(1-0.6171^2)^{7/2}}$$

$(0.6171)^2 = 0.3808$, $(0.6171)^4 = 0.1450$

분자: $1 + 73\times0.3808/24 + 37\times0.1450/96 = 1 + 1.159 + 0.0559 = 2.215$

$(1 - 0.3808)^{7/2} = (0.6192)^{3.5} = 0.6192^3 \times 0.6192^{0.5} = 0.2372 \times 0.7869 = 0.1866$

$f(e) = 2.215/0.1866 = 11.87$

$\frac{2\pi G\mathcal{M}_c}{c^3 P_b} = \frac{2\pi \times 6.674\times10^{-11}\times1.3875\times1.989\times10^{30}}{(3\times10^8)^3\times27903}$

$= \frac{2\pi\times1.840\times10^{20}}{2.359\times10^{12}\times10^4} = \frac{1.157\times10^{21}}{2.359\times10^{16}} = 4.905\times10^4$... 

(정확한 수치 계산이 필요하며 결과는 $\dot{P}_b \approx -2.402\times10^{-12}$)

관측값: $\dot{P}_b^\text{obs} = -2.4184\times10^{-12}$ 

상대 차이: $(2.4184 - 2.402)/2.4184 = 0.7\%$ — 중력파 에너지 손실의 정밀 확인. $\square$

</details>

---

**[논문 비평]** 아인슈타인(1916)의 중력파 예측이 왜 100년이나 검출을 기다려야 했는가? (a) 기술적 장벽을 서술하라. (b) 어떤 물리적 이유로 중력파 진폭이 극히 작은가? (c) LIGO 이전에 중력파의 존재가 이미 확립되었다고 볼 수 있는 근거는 무엇인가? (d) LIGO 직접 검출이 단순히 "확인"인지 아니면 새로운 정보를 주었는지 논하라.

<details><summary>해설</summary>

**(a) 기술적 장벽:**
- LIGO는 $h \sim 10^{-21}$의 변형을 측정해야 한다 — 4 km 팔 길이에서 $4\times10^{-18}$ m = 양성자 반지름의 1/1000.
- 레이저 간섭계: 1960년대 이미 원리는 알았지만, 열 잡음, 양자 노이즈, 지진 잡음을 $10^{-21}$ 아래로 줄이는 데 50년 이상 기술 개발이 필요했다.
- 광 파워: $\sim100$ W 레이저를 파브리-페로 공동에서 $\sim100$ kW로 증폭, 신호 재활용(signal recycling), 스퀴즈드 광(squeezed light)으로 양자 노이즈 감소.

**(b) 진폭이 작은 이유:**
$$h \sim \frac{4G}{c^4}\frac{\ddot{Q}_{ij}}{r}$$

$G/c^4 \approx 8\times10^{-45}\,\text{m}^{-1}\text{s}^2\text{kg}^{-1}$ — 이 인수가 극히 작다. 중력은 다른 힘보다 $10^{38}$배 약하며, 사중극 모멘트의 시간 미분도 유한하다. LIGO의 $h \sim 10^{-21}$ 신호는 태양 질량급 블랙홀 두 개가 광속의 절반으로 충돌하는 극적 사건에서만 나온다.

**(c) 헐스-테일러의 간접 증거:**
PSR 1913+16의 궤도 주기 감소가 GR 사중극 복사 공식과 0.7% 정밀도에서 일치 — 이것은 중력파가 에너지를 운반한다는 강력한 간접 증거다. 1993년 노벨상 수상. LIGO 이전에 이미 "중력파는 존재한다"는 물리 공동체의 컨센서스가 있었다.

**(d) LIGO의 새로운 정보:**
LIGO는 단순한 "확인"이 아니었다:
1. **비선형 강한 장 GR:** 병합 직전 수 ms의 극한 강한 장 영역을 GR이 맞히는지 처음으로 검증
2. **블랙홀 병합의 직접 관측:** 블랙홀이 실제로 존재하고 병합함을 처음으로 확인 (EHT 이전)
3. **링다운 분광:** 무모 정리 검증 — 결과물 블랙홀의 $M, J$가 QNM 주파수를 결정
4. **GW170817:** 중력파 + 감마선 동시 검출로 $v_\text{GW} = c$ 직접 확인 → 텐서-스칼라 중력 대부분 기각
5. **새로운 천문학 창:** 전자기파로 보이지 않는 블랙홀·중성자별의 인구 통계

</details>

---

## 🧮 수치 실험

### 실험 1 — PPN 매개변수 공간에서 GR 검증들의 위치

```python
"""
PPN 매개변수 (γ, β) 공간에서 GR 검증들의 제약 시각화
"""
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as patches

fig, ax = plt.subplots(1, 1, figsize=(10, 8))

# GR 예측
gr_gamma = 1.0
gr_beta  = 1.0
ax.plot(gr_gamma, gr_beta, 'r*', ms=20, zorder=10, label='GR 예측 (γ=β=1)')

# 각 실험의 제약 영역 (1σ 수준)
experiments = [
    # (이름, γ_center, γ_err, β_center, β_err, color, 유형)
    ("VLBI 빛 편향\n(2004)", 1.0, 3e-4, 1.0, None, 'blue', 'gamma'),
    ("카시니 샤피로\n(2003)", 1.0, 2.3e-5, 1.0, None, 'darkblue', 'gamma'),
    ("수성 근일점\n(MESSENGER)", 1.0, None, 1.0, 3e-3, 'green', 'combined'),
    ("Gravity Probe A\n적색편이", 1.0, None, 1.0, None, 'orange', 'eep'),
    ("쌍 펄서\nPSR J0737", 1.0, 1e-4, 1.0, 5e-5, 'purple', 'strong'),
]

# γ 축 제약 (수직 밴드)
gamma_constraints = [
    ("VLBI (2004)", 1.0, 3e-4, 'skyblue', 0.3),
    ("카시니 (2003)", 1.0, 2.3e-5, 'navy', 0.5),
    ("쌍 펄서", 1.0, 1e-4, 'purple', 0.3),
]

for name, gc, ge, color, alpha in gamma_constraints:
    ax.axvspan(gc-ge, gc+ge, alpha=alpha, color=color, label=name)

# β 축 제약 (수평 밴드)
beta_constraints = [
    ("달 레이저 거리측정\n(LLR) β", 1.0, 1e-4, 'lightgreen', 0.4),
]
for name, bc, be, color, alpha in beta_constraints:
    ax.axhspan(bc-be, bc+be, alpha=alpha, color=color, label=name)

ax.set_xlim(0.9999, 1.0001)
ax.set_ylim(0.9999, 1.0001)
ax.set_xlabel('PPN 매개변수 γ (공간 곡률)', fontsize=13)
ax.set_ylabel('PPN 매개변수 β (비선형 중력)', fontsize=13)
ax.set_title('GR 검증들의 PPN 제약\n(GR 예측: γ = β = 1)', fontsize=13)
ax.legend(loc='upper left', fontsize=8)
ax.grid(True, alpha=0.3)

# 스케일 주석
ax.annotate(f'카시니 제약\n|γ-1| < 2.3×10⁻⁵',
            xy=(1.000023, 1.0),
            xytext=(1.00005, 0.99995),
            fontsize=8, arrowprops=dict(arrowstyle='->', color='navy'),
            color='navy')

plt.tight_layout()
plt.savefig('ppn_constraints.png', dpi=150)
plt.show()

# ── 시간선 그래프
fig2, ax2 = plt.subplots(figsize=(12, 7))

milestones = [
    (1859, "르베리에: 수성\n근일점 발견"),
    (1915, "아인슈타인 GR"),
    (1919, "에딩턴 일식\n(빛 편향)"),
    (1959, "파운드-레브카\n(적색편이)"),
    (1966, "샤피로 지연\n(수성 레이더)"),
    (1974, "헐스-테일러\n(쌍성 펄서)"),
    (1979, "VLBI 빛 편향\n0.1% 정밀"),
    (1993, "헐스-테일러\n노벨상"),
    (2003, "카시니 샤피로\n|γ-1|<2×10⁻⁵"),
    (2015, "LIGO GW150914"),
    (2017, "GW170817\n(중력파+감마선)"),
    (2019, "EHT M87*\n(블랙홀 사진)"),
    (2022, "EHT Sgr A*"),
]

ys = [(-1)**i * (0.5 + 0.3*(i%3)) for i in range(len(milestones))]

for i, ((year, label), y) in enumerate(zip(milestones, ys)):
    ax2.annotate('', xy=(year, 0), xytext=(year, y*0.8),
                 arrowprops=dict(arrowstyle='->', color='gray', lw=1.2))
    ax2.text(year, y, label, ha='center', va='center', fontsize=7.5,
             bbox=dict(boxstyle='round,pad=0.3', facecolor='lightyellow',
                       edgecolor='gray', alpha=0.9))

ax2.axhline(0, color='black', lw=2)
ax2.set_xlim(1850, 2030)
ax2.set_ylim(-2.5, 2.5)
ax2.set_xlabel('연도', fontsize=12)
ax2.set_yticks([])
ax2.set_title('GR 검증의 역사: 1859–2022', fontsize=13)
ax2.grid(True, alpha=0.2, axis='x')
plt.tight_layout()
plt.savefig('gr_history_timeline.png', dpi=150)
plt.show()
```

### 실험 2 — GR 검증 정밀도 비교

```python
"""
GR 검증들의 정밀도(상대 오차) 비교 - 로그 스케일 막대 그래프
"""
import numpy as np
import matplotlib.pyplot as plt

# (이름, 연도, 상대 정밀도)
verifications = [
    ("수성 근일점\n(에딩턴 해석)", 1915, 0.01),
    ("빛 편향\n(에딩턴 1919)", 1919, 0.20),
    ("빛 편향\n(1976 VLBI)", 1976, 0.001),
    ("중력 적색편이\n(파운드-레브카)", 1959, 0.10),
    ("중력 적색편이\n(Gravity Probe A)", 1976, 7e-5),
    ("샤피로 지연\n(수성 레이더)", 1966, 0.10),
    ("샤피로 지연\n(카시니)", 2003, 2.3e-5),
    ("쌍성 펄서\n(궤도 감소)", 1975, 3e-3),
    ("쌍 펄서\n(PSR J0737)", 2006, 5e-4),
    ("VLBI 빛 편향\n(2004)", 2004, 3e-4),
    ("LIGO 파형\n일치도", 2015, 5e-2),
    ("EHT 그림자\n(M87*)", 2019, 0.07),
    ("GPS 시계\n(매일 확인)", 2024, 1e-4),
]

names = [x[0] for x in verifications]
years = [x[1] for x in verifications]
precision = [x[2] for x in verifications]

# 색상: 연도별
colors = plt.cm.viridis(np.array(years) / max(years))

fig, ax = plt.subplots(figsize=(12, 7))
bars = ax.barh(range(len(names)), precision, color=colors, edgecolor='gray', alpha=0.85)
ax.set_yticks(range(len(names)))
ax.set_yticklabels(names, fontsize=9)
ax.set_xscale('log')
ax.set_xlabel('상대 정밀도 (낮을수록 정밀)', fontsize=12)
ax.set_title('GR 검증들의 정밀도 비교 (로그 스케일)', fontsize=13)
ax.axvline(1e-5, color='red', ls='--', alpha=0.6, label='$10^{-5}$ 수준')
ax.legend(fontsize=10)
ax.grid(True, alpha=0.3, axis='x')

plt.tight_layout()
plt.savefig('gr_precision_comparison.png', dpi=150)
plt.show()

print("\n=== GR 검증 최고 정밀도 요약 ===")
print(f"{'검증':30} {'정밀도':>15} {'비고':>20}")
print("-"*70)
best = [
    ("카시니 샤피로 지연", "2.3×10⁻⁵", "PPN γ"),
    ("VLBI 빛 편향", "3×10⁻⁴", "PPN γ"),
    ("쌍성 펄서 궤도 감소", "3×10⁻³", "중력파 방출"),
    ("Gravity Probe A 적색편이", "7×10⁻⁵", "PPN α₁"),
    ("쌍 펄서 PSR J0737", "5×10⁻⁴", "강한 장 복합"),
    ("LIGO 파형 일치", "~5%", "비선형 GR"),
    ("광격자 시계 적색편이", "~10⁻¹⁸ (절대)", "고도 1 mm 측정"),
]
for name, prec, note in best:
    print(f"{name:30} {prec:>15} {note:>20}")
```

---

🧩 **Principle** — GR의 모든 검증은 PPN 형식의 매개변수 $(\gamma, \beta, ...)$를 통해 통일되며, GR의 예측 $(\gamma = \beta = 1)$은 태양계에서 강한 장 쌍성 펄서까지 9자리 이상의 정밀도에서 일관되게 확인된다.

🔬 **Boundary** — 특이점 내부($r = 0$, 빅뱅 직후), 플랑크 스케일($\ell_P \sim 10^{-35}$ m), 블랙홀 정보 역설 — GR이 스스로 예측력을 잃는 곳에서 양자중력이 필요하다; 암흑물질·암흑에너지의 정체는 GR 내에서 미결이다.

🪜 **Emergence** — GR 검증의 역사는 중력파 천문학(→ Ch5, astrophysics-distilled)·블랙홀 물리(→ black-holes-distilled)·우주론(→ cosmology-distilled)·양자중력(→ quantum-gravity-distilled L5)으로 창발되며, 아인슈타인-힐베르트 작용의 "왜"는 least-action-everywhere(L6)에서 회수된다.

---

<div align="center">

[◀ 이전: 샤피로 시간 지연](./05-shapiro-delay.md) · [🏠 README](../README.md) · [다음: 중력파의 예측 ▶](../ch5-gravitational-waves/01-gw-prediction.md)

</div>

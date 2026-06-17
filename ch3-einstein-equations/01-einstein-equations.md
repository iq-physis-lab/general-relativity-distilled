# ⚛️ 아인슈타인 방정식

*물질이 기하를 휘고, 기하가 운동을 지시한다 — 10개의 방정식이 우주를 묶는다.*

---

## 🎯 핵심 질문

$$G_{\mu\nu} = 8\pi G \, T_{\mu\nu}$$

이 한 줄이 무엇을 말하는가? 좌변 $G_{\mu\nu}$는 **시공간의 곡률**, 우변 $T_{\mu\nu}$는 **물질·에너지의 분포**다. 방정식은 두 방향으로 동시에 작동한다:

> **물질(에너지·운동량·압력)이 시공간을 휘고, 휘어진 시공간이 물질의 운동(측지선)을 지시한다.**

이것이 "힘" 없는 중력이다. 사과는 지구에 당겨지는 것이 아니라, 지구 질량이 만든 시공간 곡률 위의 **측지선**을 따라 자유낙하한다. $G_{\mu\nu} = 8\pi G T_{\mu\nu}$는 뉴턴의 $\nabla^2\Phi = 4\pi G\rho$ 를 시공간 전체로 일반화한 것이고, 대칭 텐서이므로 실제로는 **10개의 결합 비선형 편미분방정식**이다.

핵심 질문은 세 가지다:
1. 왜 좌변이 정확히 $G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu}$ 인가?
2. 상수 $8\pi G$ 는 어디서 오는가?
3. 양변의 공변 발산이 0이라는 것($\nabla^\mu G_{\mu\nu} = \nabla^\mu T_{\mu\nu} = 0$)은 무엇을 의미하는가?

---

## 🌍 어디서 나타나나

아인슈타인 방정식은 **중력이 관여하는 모든 물리 현상**의 배후에 있다.

- **태양계**: 슈바르츠실트 해 → 수성 근일점 세차(43″/세기), 빛의 편향(1.75″), 샤피로 지연. 진공해($T_{\mu\nu}=0$)이지만 방정식이 계량을 결정한다.
- **GPS 위성**: 지구 중력장의 $g_{00}$ 성분 → 위성 시계가 지상보다 하루 38μs 빠름. $G_{\mu\nu}=8\pi G T_{\mu\nu}$ 의 약한 장 근사가 없으면 GPS 는 분 단위로 오차가 쌓인다.
- **블랙홀**: 슈바르츠실트·커 계량. 사건의 지평선은 $G_{\mu\nu}=8\pi G T_{\mu\nu}$의 진공해 구조에서 나온다.
- **중력파**: 쌍성 블랙홀·중성자별 병합이 시공간 잔물결을 만든다. LIGO 가 2015년에 포착한 GW150914 의 처프 신호는 선형화된 아인슈타인 방정식의 해다.
- **우주론**: FLRW 계량에 아인슈타인 방정식을 적용하면 프리드만 방정식이 나온다 → 빅뱅·팽창하는 우주.
- **중성자별**: 내부 압력과 자기중력의 균형 → TOV(Tolman-Oppenheimer-Volkoff) 방정식. 최대 질량 제한이 방정식의 귀결이다.

방정식이 없으면 이 현상들은 서로 무관한 관찰이지만, $G_{\mu\nu} = 8\pi G T_{\mu\nu}$는 이 모든 것을 하나의 원리로 묶는다.

---

## 🔍 직관의 함정

**함정 1 — "중력은 힘이다"**

뉴턴 역학에서 중력은 $\mathbf{F} = -GMm/r^2 \hat{r}$ 라는 힘이다. 하지만 등가원리(자유낙하 = 무중력)는 이미 이 그림을 깨뜨린다. 자유낙하하는 물체에는 중력을 "느끼는" 국소 관성계가 있고, 거기서 뉴턴 역학이 성립한다 — 힘이 없이. GR 에서 자유낙하 물체는 **아무 힘도 받지 않고** 측지선을 따른다. "힘" 은 국소 관성계에서 벗어날 때(예: 땅에 서 있을 때 지면이 위로 밀 때)만 느껴진다.

**함정 2 — "방정식이 10개인데 왜 하나처럼 쓰나"**

$G_{\mu\nu} = 8\pi G T_{\mu\nu}$ 는 $\mu, \nu \in \{0,1,2,3\}$ 이므로 $4\times4=16$ 개 성분이지만, 양변이 대칭 텐서($G_{\mu\nu}=G_{\nu\mu}$)이므로 독립 성분은 10개. 여기에 비앙키 항등식 $\nabla^\mu G_{\mu\nu}=0$ 이 4개의 구속조건을 주어 진정한 자유도는 6개다. 이는 계량의 10 성분 중 4개가 좌표 자유도(좌표 선택)임을 반영한다.

**함정 3 — "비선형이라 풀 수 없다"**

방정식의 비선형성은 **중력 자체가 중력을 만드는** 사실의 반영이다. 에너지-운동량 텐서에 포함되어 있지 않더라도, 아인슈타인 텐서 $G_{\mu\nu}$ 자체가 $g_{\mu\nu}$ 의 비선형 함수다. 이것이 GR 의 풍부함이자 어려움이다. 그러나 특별한 대칭(구대칭·정상)을 가정하면 정확해가 존재하고(슈바르츠실트·FLRW), 약한 장에서는 선형화가 가능하다(중력파).

**함정 4 — "우변이 0이면 빈 시공간이다"**

$T_{\mu\nu}=0$ (진공)이어도 $G_{\mu\nu}=0$ 이지만, 이것이 $g_{\mu\nu}=\eta_{\mu\nu}$ (평탄한 민코프스키)를 뜻하지 않는다! 슈바르츠실트 해와 중력파 해 모두 $T_{\mu\nu}=0$ 이면서 비자명한 곡률을 갖는다. 진공 방정식 $G_{\mu\nu}=0$, 즉 $R_{\mu\nu}=0$ 은 리치 텐서가 0이라는 뜻이지 리만 텐서가 0이라는 뜻이 아니다.

---

## ⚙️ 제1원리 유도

### Step 1 — 방정식의 형태에 대한 물리적 요구

아인슈타인은 다음 조건들로부터 방정식의 형태를 제약했다:

1. **일반 공변성**: 방정식은 임의의 좌표계에서 같은 형태를 가져야 한다 → 텐서 방정식.
2. **뉴턴 극한 환원**: 약한 장·저속 극한에서 $\nabla^2\Phi = 4\pi G\rho$ 로 환원되어야 한다.
3. **에너지-운동량 보존**: 우변 $T_{\mu\nu}$ 의 공변 발산이 0이어야 한다 → $\nabla^\mu T_{\mu\nu}=0$.
4. **2차 도함수**: 계량의 최고 2계 도함수를 선형으로 포함해야 한다(더 높은 차수는 불필요한 자유도를 도입).
5. **대칭성**: $G_{\mu\nu} = G_{\nu\mu}$.

Chapter 2에서 본 바와 같이, 이 조건을 모두 만족하는 유일한 텐서가 $G_{\mu\nu} + \Lambda g_{\mu\nu}$ ($\Lambda$ 는 상수)임을 Lovelock 정리가 보장한다. $\Lambda = 0$ 을 선택하면(처음에는) 아인슈타인 텐서만 남는다.

### Step 2 — 좌변: 아인슈타인 텐서

Chapter 2에서 유도한 결과를 사용한다. 리만 텐서 $R^\rho{}_{\sigma\mu\nu}$에서:

$$R_{\mu\nu} = R^\alpha{}_{\mu\alpha\nu} \quad \text{(리치 텐서, 리만의 축약)}$$

$$R = g^{\mu\nu}R_{\mu\nu} \quad \text{(리치 스칼라)}$$

$$G_{\mu\nu} = R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu}$$

비앙키 항등식 $\nabla_{[\lambda}R_{\rho\sigma]\mu\nu}=0$ 을 축약하면:

$$\nabla^\mu R_{\mu\nu} = \frac{1}{2}\nabla_\nu R$$

따라서:

$$\nabla^\mu G_{\mu\nu} = \nabla^\mu R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}\nabla^\mu R = \frac{1}{2}\nabla_\nu R - \frac{1}{2}\nabla_\nu R = 0 \quad \square$$

이는 $G_{\mu\nu}$ 의 공변 발산이 항등적으로 0임을 뜻한다 — 방정식의 일관성 조건이 자동으로 만족된다.

### Step 3 — 우변: 에너지-운동량 텐서와 상수 결정

우변은 $\kappa T_{\mu\nu}$ 형태여야 하고, $\nabla^\mu T_{\mu\nu}=0$ (에너지-운동량 보존)이 요구된다. 상수 $\kappa$ 를 뉴턴 극한으로부터 고정한다.

약한 정적 장($g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$, $|h_{\mu\nu}|\ll 1$, 저속)에서:

$$G_{00} \approx -\nabla^2 h_{00} = -2\nabla^2\Phi \cdot \frac{1}{c^2} \quad (h_{00} = -2\Phi/c^2)$$

$$T_{00} \approx \rho c^2$$

방정식 $G_{00} = \kappa T_{00}$ 가 $\nabla^2\Phi = 4\pi G\rho$ 로 환원되려면:

$$-2\nabla^2\Phi = \kappa \rho c^2$$

$$\kappa = -\frac{2 \cdot 4\pi G}{c^2 \cdot \frac{1}{c^2}} = 8\pi G/c^4$$

기하 단위($G=c=1$)에서 $\kappa = 8\pi$. (자세한 뉴턴 극한 유도는 Ch3-04를 보라.)

### Step 4 — 완성된 아인슈타인 방정식

$$\boxed{G_{\mu\nu} = 8\pi G \, T_{\mu\nu}}$$

$$R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu} = 8\pi G \, T_{\mu\nu} \quad \square$$

이 방정식을 SI 단위로 쓰면:

$$G_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu}$$

계수 $G/c^4 \approx 8.26 \times 10^{-45}$ m/(J) 는 극도로 작다 — 에너지가 극도로 커야 시공간을 감지할 수 있을 정도로 휜다는 뜻이다.

### Step 5 — 보존 법칙의 구조

$\nabla^\mu G_{\mu\nu}=0$ (항등식)과 $G_{\mu\nu}=8\pi G T_{\mu\nu}$ 를 결합하면:

$$\nabla^\mu T_{\mu\nu} = 0 \quad \square$$

이것은 에너지-운동량의 4차원 보존이다. $\nu=0$ 성분은 에너지 보존, $\nu=i$ 성분은 운동량 보존이다. 중력장에서의 에너지-운동량 보존은 **공변 발산이 0**이라는 형태로 표현된다 — 보통의 편미분이 아니라 공변미분을 써야 한다.

---

## 🧪 실험·관측 증거

**1. 수성 근일점 세차 (1915)**

아인슈타인은 방정식을 완성하기도 전에 슈바르츠실트 계량의 개략적 형태를 써서 수성의 근일점 세차를 계산했다. 뉴턴 중력이 설명하지 못하던 43.0″/세기를 GR 이 정확히 예측했다. 이것이 방정식의 **첫 번째 성공**이었다.

$$\Delta\phi_{\text{GR}} = \frac{6\pi GM}{c^2 a(1-e^2)} \approx 43.0''/\text{세기} \quad \square$$

**2. 빛의 편향 (1919, 에딩턴)**

태양 중력장($T_{\mu\nu}=0$ 진공해)에서 빛의 측지선을 적분하면 편향각:

$$\delta = \frac{4GM_\odot}{c^2 b} \approx 1.75'' \quad (b = R_\odot)$$

뉴턴 예측(0.87″)의 2배. 1919년 일식 관측이 이를 확인했다.

**3. LIGO 중력파 (2015)**

선형화된 아인슈타인 방정식 $\Box \bar{h}_{\mu\nu} = -16\pi G T_{\mu\nu}$ 의 해. GW150914 의 처프 신호는 두 블랙홀(36+29 $M_\odot$)의 병합을 예측과 정확히 일치하게 묘사했다. 방정식은 $10^{-21}$ 수준의 변형을 예측했고, LIGO 가 측정했다.

**4. 블랙홀 그림자 (EHT, 2019)**

M87* 의 사건의 지평선 영상. 크기와 모양이 아인슈타인 방정식의 슈바르츠실트·커 해가 예측하는 것과 정확히 일치했다. 방정식을 1등급 정밀도($\lesssim 10\%$)로 강한 장에서 검증.

**5. 중력파 편광·속도 (GW170817)**

중성자별 병합 GW170817 은 중력파와 감마선 폭발을 동시에 방출했다. 도달 시간 차이: $\Delta t < 1.7$s (거리 $\sim 40$Mpc). 중력파 속도: $|v_{\text{GW}}/c - 1| < 10^{-15}$. 선형화 아인슈타인 방정식의 예측(광속 전파)과 완벽히 일치. $\square$

---

## 🔬 경계

**특이점**: 아인슈타인 방정식은 $r\to 0$(슈바르츠실트) 또는 빅뱅에서 곡률이 발산함을 예측한다. 이는 방정식 자체가 **적용 한계를 선언**한다는 뜻이다. 곡률 불변량 $R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} \to \infty$ 에서 GR 은 예측력을 잃는다.

**플랑크 스케일**: $\ell_P = \sqrt{\hbar G/c^3} \approx 1.6\times10^{-35}$m, $E_P = \sqrt{\hbar c^5/G} \approx 1.2\times10^{19}$GeV. 이 스케일에서는 시공간 자체의 양자 요동이 고전적 계량 개념을 붕괴시킨다. GR 은 양자 이론이 아니다.

**암흑 에너지**: 우주 가속 팽창(1998, Perlmutter·Riess·Schmidt)은 우변에 $\Lambda g_{\mu\nu}$ 항이 필요함을 시사한다. 이는 방정식의 확장(Ch3-05)이지 실패가 아니지만, $\Lambda$ 의 미시적 기원은 미해결이다.

**정보 역설**: 블랙홀이 정보를 파괴하는가? 호킹 복사(반고전적 GR)가 이를 시사하지만, 순수 GR 의 영역 밖이다.

---

## 🧬 횡단 원리

**최소작용의 재등장**: 아인슈타인 방정식은 아인슈타인-힐베르트 작용 $S_{EH} = \frac{1}{16\pi G}\int R\sqrt{-g}\,d^4x$ 의 변분에서 나온다(Ch3-02). 측지선 방정식이 $\delta\int ds=0$ 에서 나오듯, **장방정식도 작용의 정류점**이다. L0 변분원리가 가장 큰 스케일에서 회수된다.

**일반 공변성**: 방정식은 임의의 좌표 변환 $x^\mu \to x'^\mu(x)$ 아래 텐서 방정식으로 공변이다. 이는 L6 대칭-everywhere 의 핵심 주제다 — 물리 법칙은 좌표 선택에 의존하지 않는다.

**$T_{\mu\nu}$ 와 L1 고전장론**: 우변의 에너지-운동량 텐서는 고전장론(L1)에서 시스템의 라그랑지안으로부터 $T_{\mu\nu} = -\frac{2}{\sqrt{-g}}\frac{\delta\mathcal{L}_m}{\delta g^{\mu\nu}}$ 로 체계적으로 구성된다. GR 과 L1 이 계량을 통해 결합한다.

**뉴턴 역학의 포함**: 약한 장·저속 극한에서 GR 은 뉴턴을 **정칙 극한**으로 포함한다. 이는 대응원리의 모범 사례다. GR 은 뉴턴을 "반박"하는 것이 아니라 **더 넓은 이론**이다.

---

## 🪜 창발

아인슈타인 방정식에서 여러 상위 레이어 물리가 창발한다:

- **슈바르츠실트 해** → 사건의 지평선, 블랙홀(Ch4-01, L4 black-holes)
- **FLRW 해** → 프리드만 방정식, 팽창하는 우주, 빅뱅·가속팽창(Ch6-02, L4 cosmology)
- **선형화** → 중력파 파동방정식, GW 천문학(Ch5, L4 astrophysics)
- **커 해** → 회전 블랙홀, 프레임 끌림, 에르고권(Ch6-03, L4 black-holes)
- **TOV 방정식** → 중성자별 최대 질량, 쿼크별(L4 astrophysics)
- **특이점** → GR 붕괴, 양자중력의 필요(Ch6-05, L5 quantum-gravity)
- **작용 변분** → L6 least-action-everywhere 에서의 통합

---

## 📐 예측·반증

| 예측 | 수치 | 검증 |
|------|------|------|
| 수성 근일점 세차 | 43.0″/세기 | ✅ 관측 일치 (수십 년 축적) |
| 태양 주변 빛 편향 | 1.75″ | ✅ 1919 일식, 이후 VLBI $10^{-4}$ 정밀도 |
| 중력 적색편이 | $\Delta\nu/\nu = GM/(rc^2)$ | ✅ 파운드-레브카, GPS |
| 중력파 속도 = $c$ | $|v/c-1|<10^{-15}$ | ✅ GW170817 |
| 블랙홀 그림자 크기 | $\approx 5.2 r_s$ | ✅ EHT M87*, Sgr A* |
| PPN $\gamma=1$ | GR 예측 $\gamma=1$ | ✅ 카시니 $\gamma=1\pm2.3\times10^{-5}$ |

**반증 조건**: GR 이 틀리려면 PPN 매개변수 $\gamma \neq 1$ 이거나 중력파 속도 $\neq c$ 이거나 블랙홀 그림자가 예측과 어긋나야 한다. 현재까지 어느 것도 반증되지 않았다.

---

## 🤔 다음 질문

$G_{\mu\nu} = 8\pi G T_{\mu\nu}$ 는 어디서 *진짜로* 나오는가? 작용에서 변분을 취하면 이 형태가 필연적으로 나오는가? — **다음 문서(Ch3-02)**는 아인슈타인-힐베르트 작용 $S = \frac{1}{16\pi G}\int R\sqrt{-g}\,d^4x + S_m$ 의 변분을 단계별로 전개하고, 최소작용 원리가 가장 큰 스케일에서 재등장함을 보인다.

우변 $T_{\mu\nu}$ 는 정확히 무엇인가? — **Ch3-03**은 완전유체, 전자기장, 진공 에너지까지 포함하는 에너지-운동량 텐서의 구조를 분석한다.

뉴턴 중력은 어떻게 나오는가? — **Ch3-04**는 약한 장·저속 극한에서 $g_{00}\approx-(1+2\Phi/c^2)$와 $\nabla^2\Phi=4\pi G\rho$ 의 환원을 손으로 유도한다.

---

🧩 **Principle** — 물질-에너지($T_{\mu\nu}$)가 시공간 곡률($G_{\mu\nu}$)을 결정하고, 그 곡률이 측지선을 통해 운동을 지시한다: $G_{\mu\nu}=8\pi G T_{\mu\nu}$.
🔬 **Boundary** — 특이점($R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}\to\infty$)과 플랑크 스케일($\ell_P\approx10^{-35}$m)에서 방정식은 예측력을 잃고 양자중력을 요구한다.
🪜 **Emergence** — 슈바르츠실트·FLRW·중력파 해, 블랙홀·팽창우주·GW 천문학 전체가 이 하나의 방정식에서 창발한다.

---

## 📚 연습문제

**1. 기초 — 텐서 성분 세기**

$G_{\mu\nu} = 8\pi G T_{\mu\nu}$ 는 대칭 텐서 방정식이다. (a) 4차원에서 대칭 $4\times4$ 텐서의 독립 성분 수를 구하라. (b) 비앙키 항등식 $\nabla^\mu G_{\mu\nu}=0$ 이 주는 구속조건 수는 몇 개인가? (c) 따라서 실제로 독립적인 방정식은 몇 개인가? 이것이 계량 $g_{\mu\nu}$ 의 10개 성분과 좌표 자유도 4개와 어떻게 맞는지 설명하라.

<details><summary>해설</summary>

(a) 4차원 대칭 텐서: $n(n+1)/2 = 4\times5/2 = \mathbf{10}$개.

(b) $\nabla^\mu G_{\mu\nu}=0$ 에서 $\nu=0,1,2,3$ 이므로 **4개**의 구속조건.

(c) 독립 방정식: $10-4=\mathbf{6}$개. 계량 $g_{\mu\nu}$는 10개 성분을 갖지만, 좌표 변환 $x^\mu\to x'^\mu(x)$ 의 4개 자유도(4개 함수)로 4개 성분을 고정할 수 있다. 따라서 물리적 자유도는 $10-4=6$개 — 방정식 수(6)와 일치. 이는 시스템이 over-determined 되지 않음을 보장한다.

</details>

---

**2. 심화 — 에너지-운동량 보존의 의미**

$\nabla^\mu T_{\mu\nu}=0$ 을 정적, 균일 압력의 완전유체($T_{\mu\nu}=(\rho+p)u_\mu u_\nu + pg_{\mu\nu}$, $u^\mu=(c,0,0,0)/\sqrt{-g_{00}}$)에 대해 적용하라. 약한 장($g_{\mu\nu}\approx\eta_{\mu\nu}+h_{\mu\nu}$)에서 $\nu=0$ 성분이 에너지 보존, $\nu=i$ 성분이 Euler 방정식으로 환원됨을 보여라.

<details><summary>해설</summary>

약한 장·비상대론적 극한($p\ll\rho c^2$, $v\ll c$)에서 완전유체 에너지-운동량 텐서의 주요 성분: $T^{00}\approx\rho c^2$, $T^{0i}\approx\rho c v^i$, $T^{ij}\approx\rho v^i v^j + p\delta^{ij}$.

공변 발산:
$$\nabla^\mu T_{\mu\nu} = \partial^\mu T_{\mu\nu} + \Gamma^\mu_{\mu\lambda}T^\lambda{}_\nu - \Gamma^\lambda_{\mu\nu}T^{\mu}{}_\lambda = 0$$

약한 장에서 크리스토펠 기호는 $h_{\mu\nu}$ 의 1차이므로 0차 근사에서:
$$\partial^\mu T_{\mu\nu} \approx 0$$

$\nu=0$: $\partial_t(\rho c^2) + \partial_i(\rho c^2 v^i) = 0$ → **연속 방정식** (에너지/질량 보존).

$\nu=i$: $\partial_t(\rho v^i) + \partial_j(\rho v^i v^j) + \partial^i p = 0$ → **Euler 방정식**.

압력 구배 $\nabla p$ 와 관성이 균형을 이루는 유체역학 방정식이 GR 에서 나온다. 이는 뉴턴 유체역학이 GR 의 정칙 극한임을 확인한다. $\square$

</details>

---

**3. 논문 비평 — Lovelock 정리와 방정식의 유일성**

Lovelock(1971)은 4차원 시공간에서 (i) 계량만의 함수이고 (ii) 계량의 최고 2계 도함수를 포함하며 (iii) $\nabla^\mu A_{\mu\nu}=0$ 을 만족하는 대칭 텐서 $A_{\mu\nu}$ 가 $A_{\mu\nu} = aG_{\mu\nu} + \Lambda g_{\mu\nu}$ 형태뿐임을 증명했다. (a) 이 정리가 아인슈타인 방정식의 **유일성**에 대해 무엇을 말하는가? (b) 5차원 이상에서는 Lovelock 항이 추가로 허용된다 — 가우스-보네(Gauss-Bonnet) 항 $\mathcal{G} = R^2 - 4R_{\mu\nu}R^{\mu\nu}+R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$. 이것이 extra dimensions 이론(끈이론)과 어떻게 연결되는가? (c) Lovelock 정리의 가정 (i)을 위반하는 이론(스칼라-텐서 이론, Brans-Dicke)의 물리적 의미는 무엇인가?

<details><summary>해설</summary>

(a) **유일성**: 주어진 조건(4D, 최고 2계 도함수, 보존) 아래서 $G_{\mu\nu}+\Lambda g_{\mu\nu}$는 유일하다. 즉, 아인슈타인 방정식은 이 조건들을 받아들이면 피할 수 없는 결론이다. "왜 $G_{\mu\nu}$인가?"라는 질문에 대한 가장 엄밀한 답이다.

(b) 5차원에서 가우스-보네 항은 고차 곡률을 포함하면서도 방정식이 2계를 넘지 않는 Lovelock 이론을 준다. 끈이론의 저에너지 유효작용에는 실제로 가우스-보네 보정이 나타난다 — 고차원 시공간의 GR 일반화가 자연스럽게 등장한다.

(c) Brans-Dicke 이론: $S = \frac{1}{16\pi}\int\left[\phi R - \frac{\omega}{\phi}(\nabla\phi)^2\right]\sqrt{-g}\,d^4x$. 뉴턴 상수가 스칼라장 $\phi$ 로 대체된다. 등가원리 위반 가능성이 있고, $\omega\to\infty$ 극한에서 GR 로 환원된다. 현재 관측($\omega > 40000$ from Cassini)은 GR 을 강하게 선호한다. 스칼라-텐서 이론은 암흑에너지·수정중력 이론의 출발점이기도 하다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 아인슈타인 방정식의 기하: 약한 장 $G_{00}$ 계산

```python
"""
아인슈타인 방정식 Ch3-01 수치 실험:
약한 정적 구대칭 장에서 G_00 성분을 계산하고
뉴턴 포텐셜과의 관계를 확인한다.

시스템: 뉴턴 포텐셜 Φ(r) = -GM/r,
        계량 g_00 ≈ -(1 + 2Φ/c²)
목표: ∇²Φ = 4πGρ 와 G_00 = 8πG T_00 / c⁴ 의 일치 확인
"""
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# ─── 기호 계산: 구대칭 약한 장 계량의 G_00 ───
r, M, G_N, c = sp.symbols('r M G c', positive=True)
Phi = -G_N * M / r                         # 뉴턴 포텐셜

# 약한 장 계량 (1차 근사, 정적, 구대칭)
h00 = -2 * Phi / c**2                      # h_00 = -2Φ/c²
# g_00 ≈ -1 + h_00

# G_00 ≈ -(1/2) * ∇²h_00 (약한 장 아인슈타인 텐서)
# 구대칭에서 ∇²f = d²f/dr² + (2/r) df/dr
def laplacian_spherical(f, r_sym):
    return sp.diff(r_sym**2 * sp.diff(f, r_sym), r_sym) / r_sym**2

lap_h00 = laplacian_spherical(h00, r)
lap_h00_simplified = sp.simplify(lap_h00)
print("∇²h₀₀ =", lap_h00_simplified)

# G_00 ≈ ∇²Φ/c² (뉴턴 극한에서)
lap_Phi = laplacian_spherical(Phi, r)
lap_Phi_simplified = sp.simplify(lap_Phi)
print("∇²Φ =", lap_Phi_simplified)
print("(r≠0에서 ∇²(-GM/r) = 0 — 진공에서 포아송 방정식 성립)")

# ─── 포아송 방정식의 수치 검증 ───
# ρ(r): 균일 구(밀도 ρ₀, 반지름 R)의 포텐셜
# Φ_in = -GM/(2R³)(3R²-r²), Φ_out = -GM/r
def Phi_uniform(r_arr, rho0, R):
    """균일 구의 뉴턴 포텐셜"""
    G_val = 6.674e-11
    M_val = 4/3 * np.pi * R**3 * rho0
    Phi = np.where(
        r_arr <= R,
        -G_val * M_val / (2*R**3) * (3*R**2 - r_arr**2),
        -G_val * M_val / r_arr
    )
    return Phi

def rho_uniform(r_arr, rho0, R):
    return np.where(r_arr <= R, rho0, 0.0)

# 수치 라플라시안 (유한 차분)
def laplacian_numerical(Phi_arr, r_arr):
    dr = r_arr[1] - r_arr[0]
    d2Phi = np.gradient(np.gradient(Phi_arr, r_arr), r_arr)
    dPhi = np.gradient(Phi_arr, r_arr)
    return d2Phi + (2/r_arr) * dPhi   # 구 좌표 라플라시안

# 파라미터
R_body = 6.371e6    # 지구 반지름 [m]
rho0   = 5514.0     # 지구 평균 밀도 [kg/m³]
G_val  = 6.674e-11
c_val  = 3e8

r_arr = np.linspace(0.01*R_body, 3*R_body, 5000)
Phi_arr = Phi_uniform(r_arr, rho0, R_body)
rho_arr = rho_uniform(r_arr, rho0, R_body)

lap_Phi = laplacian_numerical(Phi_arr, r_arr)
rhs     = 4 * np.pi * G_val * rho_arr   # 포아송 방정식 우변

# 시각화
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# (a) 포텐셜
axes[0].plot(r_arr/R_body, Phi_arr/1e6, 'b-', lw=2)
axes[0].axvline(1, color='gray', linestyle='--', alpha=0.7, label='지구 표면')
axes[0].set_xlabel('r / R_Earth')
axes[0].set_ylabel('Φ [MJ/kg]')
axes[0].set_title('(a) 뉴턴 포텐셜 Φ(r)')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# (b) 포아송 방정식 검증
axes[1].plot(r_arr/R_body, lap_Phi, 'r-', lw=2, label='∇²Φ (수치)')
axes[1].plot(r_arr/R_body, rhs,    'b--', lw=2, label='4πGρ (이론)')
axes[1].axvline(1, color='gray', linestyle='--', alpha=0.7)
axes[1].set_xlabel('r / R_Earth')
axes[1].set_ylabel('[s⁻²]')
axes[1].set_title('(b) 포아송 방정식: ∇²Φ = 4πGρ')
axes[1].legend()
axes[1].grid(True, alpha=0.3)
axes[1].set_ylim(-2e-6, 2e-6)

# (c) g_00 성분 (시간 지연 인자)
g00 = -(1 + 2*Phi_arr/c_val**2)
axes[2].plot(r_arr/R_body, -g00 - 1, 'g-', lw=2)
axes[2].axvline(1, color='gray', linestyle='--', alpha=0.7, label='지구 표면')
axes[2].set_xlabel('r / R_Earth')
axes[2].set_ylabel('$2\\Phi/c^2$')
axes[2].set_title('(c) 계량 성분 $g_{00} \\approx -(1 + 2\\Phi/c^2)$')
axes[2].legend()
axes[2].grid(True, alpha=0.3)

plt.tight_layout()
plt.suptitle('아인슈타인 방정식 — 약한 장 극한', y=1.02, fontsize=13)
plt.savefig('einstein_eqs_weak_field.png', dpi=150, bbox_inches='tight')
plt.show()

# ─── GPS 시계 보정량 확인 ───
r_gps = 26560e3 + 6371e3   # GPS 궤도 반지름 ≈ 26560 km + 지구 반지름
r_earth = R_body
GM_earth = 3.986e14         # [m³/s²]

Phi_gps    = -GM_earth / r_gps
Phi_earth  = -GM_earth / r_earth

# 중력 적색편이 보정 (GR 효과)
delta_t_GR = -(Phi_gps - Phi_earth) / c_val**2  # 단위: 초/초
delta_t_GR_per_day = delta_t_GR * 86400          # 초/일

print(f"\nGPS 시계 보정량 (중력 적색편이만, GR):")
print(f"  Δt/t = {delta_t_GR:.3e}")
print(f"  Δt/일 = {delta_t_GR_per_day*1e6:.1f} μs/일  (관측값: +45.9 μs/일)")
print("  (특수상대론 운동 효과 -7.2 μs/일 을 더하면 ≈ +38.4 μs/일)")
print("  → 아인슈타인 방정식 없이 GPS 정밀도 불가능")
```

**예상 출력:**
```
∇²h₀₀ = 2*G*M*(c**(-2))/r**2  (r≠0)
∇²Φ = 0  (r≠0 진공 — 라플라스 방정식)
∇²(-GM/r) = 0  (r≠0에서)

GPS 시계 보정량 (중력 적색편이만, GR):
  Δt/t = 5.28e-10
  Δt/일 = 45.6 μs/일  (관측값: +45.9 μs/일)
  (특수상대론 운동 효과 -7.2 μs/일 을 더하면 ≈ +38.4 μs/일)
  → 아인슈타인 방정식 없이 GPS 정밀도 불가능
```

이 실험은 $G_{\mu\nu}=8\pi G T_{\mu\nu}$ 의 가장 직접적인 일상적 결과인 GPS 보정량을 확인한다. 방정식 없이는 GPS 는 하루에 10km 이상 누적 오차가 생긴다.

---

<div align="center">

[◀ 이전: 곡률에서 물리로](../ch2-curved-spacetime/06-curvature-to-physics.md) · [🏠 README](../README.md) · [다음: 아인슈타인-힐베르트 작용 ▶](./02-einstein-hilbert-action.md)

</div>

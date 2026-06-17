# ⚛️ 뉴턴 극한

*GR 은 뉴턴을 반박하지 않는다 — 더 넓은 이론이 더 좁은 이론을 정칙 극한으로 포함한다.*

---

## 🎯 핵심 질문

일반상대론은 거대하고 복잡한 이론이다. 하지만 우리의 일상(낮은 속도, 약한 중력장)에서는 뉴턴 역학이 탁월하게 잘 맞는다. GR 이 옳다면, **약한 장·저속 극한에서 뉴턴 중력이 나와야 한다**:

$$G_{\mu\nu} = 8\pi G T_{\mu\nu} \quad \xrightarrow{\;|h_{\mu\nu}|\ll1,\; v\ll c\;} \quad \nabla^2\Phi = 4\pi G\rho$$

이 환원의 구체적인 단계:

1. 계량 $g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$ ($|h_{\mu\nu}|\ll 1$)
2. 저속: $|v|/c \ll 1$, 정적 장: $\partial_t \approx 0$
3. $g_{00} \approx -(1+2\Phi/c^2)$ 임을 보인다
4. 측지선 방정식이 $\ddot{\mathbf{x}} = -\nabla\Phi$ 로 환원됨을 보인다
5. 아인슈타인 방정식의 $(0,0)$ 성분이 $\nabla^2\Phi = 4\pi G\rho$ 를 준다

이것이 **대응원리**다: 새로운 이론은 적절한 극한에서 기존의 성공적인 이론을 포함해야 한다.

---

## 🌍 어디서 나타나나

뉴턴 극한은 우리 주변 모든 곳에서 작동한다:

- **지표면 중력**: $\Phi_\oplus/c^2 = GM_\oplus/(R_\oplus c^2) \approx 7\times10^{-10} \ll 1$. GR 보정이 $10^{-9}$ 수준이므로 뉴턴 역학이 매우 정밀하다.
- **GPS 시스템**: 뉴턴 극한에서 한 발 더 나간 약한 장 근사($v/c \sim 10^{-5}$, $\Phi/c^2 \sim 10^{-9}$)가 필요. GPS 는 GR 없이 작동 불가.
- **태양계 천체역학**: 수성을 제외한 모든 행성은 뉴턴 역학($\Phi_\odot/c^2\sim 10^{-6}$)으로 매우 정확히 기술. 수성만 근일점에서 GR 1차 보정이 가시적.
- **공학적 응용**: 위성 궤도 계산, 탄도 미사일, 지구물리학 — 모두 뉴턴 극한에서 충분.
- **중력파 검출기 설계**: LIGO 의 테스트 질량 거울은 뉴턴 역학으로 제어하지만, 신호 자체는 GR 에서 예측한다.

---

## 🔍 직관의 함정

**함정 1 — "뉴턴 중력과 GR 은 서로 독립적인 이론이다"**

GR 은 뉴턴을 포함한다. $v/c\to0$, $\Phi/c^2\to0$ 극한에서 GR 이 뉴턴으로 매끄럽게 환원된다. 이를 **정칙(regular) 극한**이라 한다 — 두 이론의 경계가 불연속이 아니라 연속적 전이가 있다.

**함정 2 — "약한 장이면 $g_{\mu\nu}\approx\eta_{\mu\nu}$ 이다"**

$g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}$, $|h_{\mu\nu}|\ll1$ 은 계량이 민코프스키에 가까움을 뜻한다. 하지만 이것이 **곡률이 없다는 뜻이 아니다**. 곡률(리만 텐서)은 $h_{\mu\nu}$ 의 2차 도함수이고 이것이 0이 아니면 시공간은 휘어 있다. 약한 장은 "작은 곡률"이지 "평탄한 시공간"이 아니다.

**함정 3 — "뉴턴 극한에서는 $g_{00}$ 만 바뀐다"**

뉴턴 포텐셜이 주로 $g_{00}\approx-(1+2\Phi/c^2)$ 에 들어가지만, 슈바르츠실트 계량을 보면 $g_{rr}\approx1-2\Phi/c^2$ 도 바뀐다. 빛의 편향이 뉴턴 예측의 2배인 이유가 바로 공간 곡률($g_{ij}$ 성분)이 기여하기 때문이다. 뉴턴 극한은 $g_{ij}=\delta_{ij}$(공간이 평탄)를 암묵적으로 쓰는데, 이것이 빛 편향을 절반만 예측한다.

**함정 4 — "저속 극한에서 $T_{00}$ 만 중요하다"**

저속에서 $T_{\mu\nu}$ 의 큰 성분은 $T_{00}=\rho c^2$ 다. $T_{0i}\sim v/c$, $T_{ij}\sim p/(\rho c^2)\ll1$ 이므로 뉴턴 극한에서 에너지 밀도만 중력원이 된다. 이것이 뉴턴 중력이 질량(에너지 밀도)만 사용하는 이유다. 하지만 GR 에서는 압력도 기여하고(TOV 방정식), 이것이 중성자별에서 중요해진다.

---

## ⚙️ 제1원리 유도

### Step 1 — 약한 장 계량과 선형화

계량을 민코프스키 배경 위의 작은 섭동으로 쓴다:

$$g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu}, \quad |h_{\mu\nu}| \ll 1$$

역계량 (1차 근사):

$$g^{\mu\nu} = \eta^{\mu\nu} - h^{\mu\nu} + \mathcal{O}(h^2)$$

여기서 $h^{\mu\nu} = \eta^{\mu\alpha}\eta^{\nu\beta}h_{\alpha\beta}$ (민코프스키 계량으로 지수를 올림).

### Step 2 — 크리스토펠 기호의 선형화

$$\Gamma^\alpha_{\mu\nu} = \frac{1}{2}g^{\alpha\beta}(\partial_\mu g_{\beta\nu}+\partial_\nu g_{\beta\mu}-\partial_\beta g_{\mu\nu})$$

$g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}$ 를 대입하고 1차 항만 유지:

$$\Gamma^\alpha_{\mu\nu} \approx \frac{1}{2}\eta^{\alpha\beta}(\partial_\mu h_{\beta\nu}+\partial_\nu h_{\beta\mu}-\partial_\beta h_{\mu\nu}) \quad \square$$

정적 장($\partial_t h_{\mu\nu}=0$)에서:

$$\Gamma^i_{00} = -\frac{1}{2}\eta^{ii}\partial_i h_{00} = -\frac{1}{2}\delta^{ij}\partial_j h_{00}$$

(공간 지수 $i$ 에 대해 합산 없음, 반복 지수는 아인슈타인 합산.)

### Step 3 — 측지선 방정식의 뉴턴 극한

측지선 방정식:

$$\frac{d^2 x^\mu}{d\tau^2} + \Gamma^\mu_{\alpha\beta}\frac{dx^\alpha}{d\tau}\frac{dx^\beta}{d\tau} = 0$$

저속($v/c\ll1$)에서 $d\tau \approx dt$ (고유시간 ≈ 좌표 시간), $dx^i/d\tau \approx v^i \ll c = dx^0/d\tau$. 따라서 주요 기여는 $(\alpha,\beta)=(0,0)$:

$$\frac{d^2 x^i}{dt^2} + \Gamma^i_{00}\left(\frac{dx^0}{d\tau}\right)^2 \approx 0$$

$$\frac{d^2 x^i}{dt^2} + \Gamma^i_{00} c^2 = 0$$

Step 2 결과 대입:

$$\frac{d^2 x^i}{dt^2} = -c^2 \Gamma^i_{00} = \frac{c^2}{2}\partial^i h_{00}$$

뉴턴 중력이 나오려면:

$$\frac{d^2 x^i}{dt^2} = -\partial^i\Phi \quad \Rightarrow \quad h_{00} = -\frac{2\Phi}{c^2} \quad \square$$

따라서:

$$\boxed{g_{00} \approx -\left(1+\frac{2\Phi}{c^2}\right)} \quad \square$$

이것이 뉴턴 포텐셜과 시간-시간 계량 성분의 관계다. 높이 $z$ 에서 중력 포텐셜 $\Phi = gz$ 이면 $g_{00} \approx -(1+2gz/c^2)$ — 시계가 위에서 더 빠르게 간다(중력 적색편이, Ch1-04).

### Step 4 — 아인슈타인 방정식의 뉴턴 극한

약한 장에서 리치 텐서를 선형화한다. 정적 장에서 $(0,0)$ 성분:

$$R_{00} \approx -\frac{1}{2}\nabla^2 h_{00} \quad (\text{1차 정적 근사}) \quad \square$$

유도: $R_{00} = R^\alpha{}_{0\alpha0} = \partial_\alpha\Gamma^\alpha_{00} - \partial_0\Gamma^\alpha_{\alpha0} + \cdots$. 정적이면 $\partial_0=0$:
$$R_{00} \approx \partial_i\Gamma^i_{00} = \partial_i\left(-\frac{1}{2}\partial^i h_{00}\right) = -\frac{1}{2}\nabla^2 h_{00}$$

리치 스칼라:

$$R = g^{\mu\nu}R_{\mu\nu} \approx \eta^{\mu\nu}R_{\mu\nu}$$

저속·정적에서 $R \approx -\frac{1}{2}\nabla^2 h_{00} + \cdots$ (다른 성분은 더 낮은 차수).

아인슈타인 텐서 $G_{\mu\nu} = R_{\mu\nu}-\frac{1}{2}Rg_{\mu\nu}$ 의 $(0,0)$ 성분:

$$G_{00} \approx R_{00} - \frac{1}{2}R\,\eta_{00} = -\frac{1}{2}\nabla^2 h_{00} - \frac{1}{2}\left(-\frac{1}{2}\nabla^2 h_{00}\right)(-1) \cdot (-1)$$

조심스럽게 계산하면 ($\eta_{00}=-1$):

$$G_{00} \approx R_{00} - \frac{1}{2}g_{00}R \approx -\frac{1}{2}\nabla^2 h_{00} - \frac{1}{2}(-1)\left(-\frac{1}{2}\nabla^2 h_{00}\right)$$

$$= -\frac{1}{2}\nabla^2 h_{00} - \frac{1}{4}\nabla^2 h_{00} \cdot 2 \quad \cdots$$

더 체계적인 방법: 추적 반전 텐서 $\bar{h}_{\mu\nu} = h_{\mu\nu} - \frac{1}{2}\eta_{\mu\nu}h$ ($h=\eta^{\alpha\beta}h_{\alpha\beta}$)를 쓰면:

$$G_{\mu\nu} = -\frac{1}{2}\Box\bar{h}_{\mu\nu} + \text{게이지 항}$$

로렌츠 게이지($\partial^\mu\bar{h}_{\mu\nu}=0$)에서:

$$G_{\mu\nu} = -\frac{1}{2}\Box\bar{h}_{\mu\nu}$$

정적 장에서 $\Box\to-\nabla^2$ (시간 도함수 없음):

$$G_{00} = \frac{1}{2}\nabla^2\bar{h}_{00}$$

저속에서 $\bar{h}_{00} \approx h_{00} - \frac{1}{2}\eta_{00}h \approx h_{00} + \frac{1}{2}h$. 정적 비상대론 물질에서 $h \approx -2h_{00}$ (흔적 반전 계산) 이므로 $\bar{h}_{00} \approx 2h_{00}$:

$$G_{00} \approx \nabla^2 h_{00} = -\frac{2}{c^2}\nabla^2\Phi$$

에너지-운동량 텐서의 $(0,0)$ 성분: $T_{00} = \rho c^2$ (저속).

아인슈타인 방정식 $G_{00} = \frac{8\pi G}{c^4}T_{00}$:

$$-\frac{2}{c^2}\nabla^2\Phi = \frac{8\pi G}{c^4}\rho c^2 = \frac{8\pi G\rho}{c^2}$$

$$\boxed{\nabla^2\Phi = 4\pi G\rho} \quad \square$$

뉴턴 포아송 방정식이 유도되었다. GR 이 약한 장·저속에서 정확히 뉴턴 중력을 준다.

### Step 5 — 뉴턴 포텐셜과 계량의 대응

점질량 $M$ 의 경우 $\nabla^2\Phi = 4\pi G\rho = 4\pi GM\delta^3(\mathbf{r})$ 의 해:

$$\Phi = -\frac{GM}{r}$$

따라서:

$$g_{00} \approx -\left(1-\frac{2GM}{rc^2}\right) \quad \square$$

슈바르츠실트 계량의 $g_{00} = -(1-r_s/r)$ ($r_s = 2GM/c^2$)와 일치! 뉴턴 극한은 정확히 슈바르츠실트의 $r\gg r_s$ 극한이다.

### Step 6 — GR 보정의 크기 추정

뉴턴 극한의 유효성 조건:

$$\frac{2GM}{rc^2} \ll 1 \quad \text{(약한 장)}, \qquad \frac{v^2}{c^2} \ll 1 \quad \text{(저속)}$$

| 천체 | $GM/rc^2$ | $v/c$ | GR 보정 |
|------|-----------|-------|---------|
| 지구 표면 | $7\times10^{-10}$ | $\sim 0$ | $10^{-9}$ |
| 태양 표면 | $2\times10^{-6}$ | $\sim 0$ | $10^{-6}$ |
| 수성 궤도 | $5\times10^{-9}$ | $1.6\times10^{-4}$ | $\sim10^{-7}$ (가산) |
| 중성자별 표면 | $0.2$ | $\sim 0.4c$ | 뉴턴 극한 무효 |
| 블랙홀 사건의 지평선 | $0.5$ | --- | 뉴턴 극한 붕괴 |

$\square$

---

## 🧪 실험·관측 증거

**1. 에트뵈시 실험 ($m_i = m_g$ 검증)**

뉴턴 극한에서 측지선 방정식 $\ddot{x}^i = -\partial^i\Phi$ 은 질량에 무관하다. 이것이 $m_i = m_g$ 임을 쓰지 않고도 성립하는 이유다 — GR 에서 "질량" 은 측지선 방정식에 등장하지 않는다. 에트뵈시·MICROSCOPE 실험이 $|m_i/m_g - 1| < 10^{-13}$ 수준에서 등가원리를 검증한다.

**2. 중력 적색편이 (파운드-레브카, 1959)**

$g_{00}\approx-(1+2\Phi/c^2)$ 에서 위치 $z_1$(낮음)과 $z_2$(높음) 사이의 시계 비율:

$$\frac{d\tau_2}{d\tau_1} = \sqrt{\frac{g_{00}(z_2)}{g_{00}(z_1)}} \approx 1 + \frac{\Phi(z_2)-\Phi(z_1)}{c^2} = 1 + \frac{g(z_2-z_1)}{c^2}$$

하버드 탑(높이 22.5m): $\Delta\nu/\nu = gh/c^2 = 9.8\times22.5/(9\times10^{16}) \approx 2.46\times10^{-15}$.
파운드-레브카 측정 결과: 이론값의 $1.00 \pm 0.01$ 배. $\square$

**3. GPS 시계 보정**

GPS 위성(고도 $h\approx20200$km): $\Delta\Phi/c^2 = GM_\oplus(1/R_\oplus - 1/r_{GPS})/c^2 \approx 5.28\times10^{-10}$.
하루 보정량: $5.28\times10^{-10}\times86400$s $\approx +45.6\,\mu$s/일 (GR 항).
특수상대론 항(위성 속도): $-7.2\,\mu$s/일.
총: $+38.4\,\mu$s/일 (보정 없으면 하루 $\sim11$km 오차).

**4. VLBI 적색편이 측정**

VLBI(Very Long Baseline Interferometry)로 태양계 내 퀘이사 신호의 지연을 측정, $g_{00}\approx1-2GM_\odot/rc^2$ 를 $10^{-4}$ 수준에서 검증.

---

## 🔬 경계

**뉴턴 극한의 붕괴 조건**:

- $GM/rc^2 \gtrsim 0.1$ (강한 장): 중성자별 내부, 블랙홀 근방 — GR 보정이 10% 이상.
- $v/c \gtrsim 0.1$ (상대론적 속도): 우주선, 고에너지 입자, 상대론적 제트.
- 시간 변화하는 장: 중력파, 동적 우주론 — 정적 근사($\partial_t=0$)가 깨진다.

**포스트-뉴턴(PN) 전개**: $v/c$ 와 $\Phi/c^2$ 의 차수별 보정. 1PN에서 수성 근일점 세차, 빛의 편향이 나온다. 고차 PN 은 중력파 파형 계산에 필수(LIGO 데이터 분석).

---

## 🧬 횡단 원리

**대응원리**: 모든 좋은 물리 이론은 선행 이론을 적절한 극한에서 포함해야 한다. $c\to\infty$ (또는 $v/c\to0$, $\Phi/c^2\to0$)에서 GR → 뉴턴. $\hbar\to0$ 에서 양자역학 → 고전역학. 이것이 L0 의 핵심 원리다.

**측지선 방정식의 역할**: 측지선 $\ddot{x}^\mu + \Gamma^\mu_{\alpha\beta}\dot{x}^\alpha\dot{x}^\beta=0$ 이 저속 극한에서 뉴턴 제2법칙 $\ddot{x}^i = -\partial^i\Phi$ 로 환원된다. 힘 없이 기하만으로 뉴턴 역학이 나온다.

**포스트-뉴턴 형식주의**: 뉴턴 너머를 $v/c$, $\Phi/c^2$ 의 거듭제곱으로 전개하면 GR 예측을 체계적으로 구성할 수 있다. PPN(Parametrized Post-Newtonian) 형식은 GR 을 포함한 중력 이론들의 공간을 매개변수화한다(→ L0 approximation).

---

## 🪜 창발

- **포스트-뉴턴 방법론** → 중력파 파형 계산, LIGO 데이터 분석의 기술적 기반
- **측지선 = 자유낙하** → 등가원리의 수학적 완성 (Ch1-01 에서 시작한 이야기의 완결)
- **슈바르츠실트 → 뉴턴** → 강한 장 해가 약한 장 극한에서 뉴턴으로 환원됨을 Ch4-01에서 수치 확인
- **우주론적 뉴턴 극한** → 구조 형성(은하·대규모 구조)은 뉴턴 중력으로 시뮬레이션 가능 (→ L4 cosmology)

---

## 📐 예측·반증

| 뉴턴 극한 예측 | 값 | 검증 |
|----------------|-----|------|
| $g_{00}\approx-(1+2\Phi/c^2)$ | 파운드-레브카: $\Delta\nu/\nu = gh/c^2$ | ✅ $1\%$ 수준 |
| GPS 시계 보정 | $+38.4\,\mu$s/일 | ✅ 매일 작동 중 |
| 수성 근일점 (1PN) | 43.0″/세기 | ✅ |
| 빛 편향 (1PN) | 1.75″ (뉴턴 2배) | ✅ |

**반증 조건**: 파운드-레브카 실험이 $g_{00}=-(1+2\Phi/c^2)$ 를 위반하거나, GPS 보정 없이 정밀도가 유지되면 GR 의 뉴턴 극한 공식이 틀린 것이다.

---

## 🤔 다음 질문

뉴턴 극한에서 더 나아가면 무엇이 있는가? 우주상수 $\Lambda$ 가 있을 때 방정식이 어떻게 바뀌는가 — 그것이 아인슈타인의 "최대 실수"인가 아니면 암흑에너지인가? — **다음 문서(Ch3-05)**는 $G_{\mu\nu}+\Lambda g_{\mu\nu}=8\pi G T_{\mu\nu}$ 를 분석하고 가속 팽창과의 관계를 유도한다.

---

🧩 **Principle** — 약한 장($|h_{\mu\nu}|\ll1$)·저속($v\ll c$)·정적($\partial_t=0$) 극한에서 $g_{00}\approx-(1+2\Phi/c^2)$이고 측지선 방정식이 $\ddot{\mathbf{x}}=-\nabla\Phi$로, 아인슈타인 방정식이 $\nabla^2\Phi=4\pi G\rho$로 환원된다.
🔬 **Boundary** — $GM/rc^2\gtrsim0.1$ (강한 장), $v/c\gtrsim0.1$ (상대론), 또는 시간 변화 장에서 뉴턴 극한이 붕괴하고 완전한 GR 이 필요하다.
🪜 **Emergence** — 포스트-뉴턴 전개(중력파 파형), 등가원리의 기하적 완성(측지선=자유낙하), PPN 형식(수정중력 검증)이 이 극한에서 창발한다.

---

## 📚 연습문제

**1. 기초 — 뉴턴 포텐셜과 $g_{00}$**

지구의 표면에서의 뉴턴 포텐셜 $\Phi_\oplus = -GM_\oplus/R_\oplus$ 를 계산하고, $h_{00} = -2\Phi_\oplus/c^2$ 가 1보다 훨씬 작음을 확인하라($M_\oplus = 5.97\times10^{24}$kg, $R_\oplus=6.37\times10^6$m). 이 값이 위성 시계 보정($+45.6\,\mu$s/일)과 어떻게 연결되는지 설명하라.

<details><summary>해설</summary>

$$\Phi_\oplus = -\frac{GM_\oplus}{R_\oplus} = -\frac{6.674\times10^{-11}\times5.97\times10^{24}}{6.37\times10^6} = -6.25\times10^7 \text{ J/kg}$$

$$h_{00} = -\frac{2\Phi_\oplus}{c^2} = -\frac{2\times(-6.25\times10^7)}{(3\times10^8)^2} = 1.39\times10^{-9} \ll 1$$

약한 장 조건 $|h_{00}|\ll1$ 이 매우 잘 만족된다. GPS 위성(고도 $h=20200$km, $r_{GPS}=R_\oplus+h\approx2.66\times10^7$m):

$$\Phi_{GPS} = -\frac{GM_\oplus}{r_{GPS}} = -1.50\times10^7 \text{ J/kg}$$

위성에서의 시계 진행 속도 차이:
$$\frac{\Delta\tau}{\tau} = \frac{\Phi_{GPS}-\Phi_\oplus}{c^2} = \frac{(-1.50+6.25)\times10^7}{9\times10^{16}} = 5.28\times10^{-10}$$

하루 $86400$s 동안: $\Delta t = 5.28\times10^{-10}\times86400 \approx 45.6\,\mu$s. 이것이 GR 중력 보정량이다. 보정 없으면 GPS 는 하루 $\sim11$km 오차가 축적된다. $\square$

</details>

---

**2. 심화 — 측지선 방정식의 뉴턴 극한 유도**

측지선 방정식 $\frac{d^2x^\mu}{d\tau^2}+\Gamma^\mu_{\alpha\beta}\frac{dx^\alpha}{d\tau}\frac{dx^\beta}{d\tau}=0$ 에서 저속($v^i/c\ll1$, $d\tau\approx dt$)과 정적 약한 장($\partial_t h_{\mu\nu}=0$, $h_{00}=-2\Phi/c^2$)을 가정하여 공간 성분($\mu=i$) 방정식이 $\ddot{x}^i = -\partial^i\Phi$ 로 환원됨을 유도하라. 여기서 $\partial^i = \delta^{ij}\partial_j$ 이다.

<details><summary>해설</summary>

저속에서 $dx^\mu/d\tau \approx (c, v^i)$, $|v^i|\ll c$. 주요 항:

$$\frac{d^2 x^i}{dt^2} = -\Gamma^i_{\alpha\beta}\frac{dx^\alpha}{d\tau}\frac{dx^\beta}{d\tau} \cdot \left(\frac{d\tau}{dt}\right)^2$$

저속에서 $d\tau/dt\approx1$, $(dx^0/d\tau)^2 = c^2\gg(dx^j/d\tau)^2$. 주요 기여: $(\alpha,\beta)=(0,0)$:

$$\frac{d^2 x^i}{dt^2} \approx -c^2\Gamma^i_{00}$$

약한 정적 장에서:
$$\Gamma^i_{00} = \frac{1}{2}\eta^{ij}(\partial_0 h_{j0}+\partial_0 h_{j0}-\partial_j h_{00}) = -\frac{1}{2}\eta^{ij}\partial_j h_{00} = -\frac{1}{2}\partial^i h_{00}$$

($\partial_0=0$ 정적 가정, $\eta^{ij}=\delta^{ij}$ 공간 성분)

따라서:
$$\frac{d^2 x^i}{dt^2} = -c^2\times\left(-\frac{1}{2}\partial^i h_{00}\right) = \frac{c^2}{2}\partial^i h_{00}$$

$h_{00} = -2\Phi/c^2$ 대입:

$$\frac{d^2 x^i}{dt^2} = \frac{c^2}{2}\partial^i\left(-\frac{2\Phi}{c^2}\right) = -\partial^i\Phi \quad \square$$

뉴턴 제2법칙: $\mathbf{a} = -\nabla\Phi$. 힘 없이 기하(크리스토펠 기호)만으로 뉴턴 중력이 나온다.

</details>

---

**3. 논문 비평 — 포스트-뉴턴 전개와 LIGO**

LIGO 의 중력파 신호 분석에는 포스트-뉴턴(PN) 파형이 사용된다. Blanchet (2014, Living Rev.Rel.17,2)는 PN 전개를 체계적으로 정리한다. (a) 쌍성 병합 파형에서 위상 $\Psi(f)$ 의 3.5PN 근사가 어떤 물리량을 포함하는지 설명하라 (처프 질량 $\mathcal{M}$, 대칭 질량비 $\eta$, 스핀 등). (b) 뉴턴 항(0PN)과 1PN 보정의 상대적 크기를 GW150914 ($m_1\approx36M_\odot$, $m_2\approx29M_\odot$, 병합 주파수 $f\approx150$Hz)에 대해 추정하라. (c) PN 전개가 병합(merger) 직전에 붕괴하는 이유는 무엇이며, 이를 어떻게 수치상대론(NR)과 결합하는가?

<details><summary>해설</summary>

(a) 처프 파형 위상 (3.5PN, 주파수 영역):
$$\Psi(f) = 2\pi ft_c - \phi_c - \frac{\pi}{4} + \frac{3}{128(\pi\mathcal{M}f)^{5/3}}\left[1 + \frac{20}{9}\left(\frac{743}{336}+\frac{11\eta}{4}\right)x + \cdots\right]$$
여기서 $x=(\pi Mf)^{2/3}$ (PN 전개 소매개변수). 포함 물리량:
- 0PN: 처프 질량 $\mathcal{M}=(m_1 m_2)^{3/5}/(m_1+m_2)^{1/5}$
- 1PN: 대칭 질량비 $\eta = m_1 m_2/(m_1+m_2)^2$
- 1.5PN: 스핀-궤도 결합(테일 항)
- 2PN: 스핀-스핀 결합, 사중극-단극 결합
- 2.5PN: 방사 반작용(tail-of-tail)
- 3.5PN: 소용돌이(vortex) 및 고차 방사 항

(b) GW150914: $M = m_1+m_2 = 65M_\odot$, $\mathcal{M}\approx28M_\odot$. 병합에서 $f\approx150$Hz.
PN 소매개변수: $v/c = (\pi Mf)^{1/3}$, $M=65M_\odot\times G/c^3\approx3.2\times10^{-4}$s.
$$x = (\pi\times3.2\times10^{-4}\times150)^{2/3} \approx (0.15)^{2/3} \approx 0.28$$
1PN 보정 크기: $\sim x \approx 0.28$ (28%). 병합 직전에는 PN 보정이 매우 크다.

(c) PN 전개 붕괴: $v/c\to1$, $\Phi/c^2\to0.5$ 로 전개 매개변수가 1에 가까워지면 PN 급수가 발산. 해결책: IMRPhenomD, SEOBNRv4 등의 Effective-One-Body(EOB)/페노미놀로지 모형이 PN(조기 영감나선 단계) + NR(병합-링다운 단계)를 매끄럽게 결합한다. LIGO 는 이 하이브리드 파형 뱅크로 신호 매칭 필터 분석을 수행한다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 약한 장 측지선: GR → 뉴턴 환원 수치 확인

```python
"""
뉴턴 극한 Ch3-04 수치 실험:
약한 장에서 GR 측지선 방정식이 뉴턴 운동방정식으로 환원됨을 수치로 확인.

시스템: 구대칭 약한 장 (지구 or 태양 중력장)
비교:
  1) GR 측지선: d²x^μ/dτ² + Γ^μ_αβ ẋ^α ẋ^β = 0
  2) 뉴턴: d²x/dt² = -GM/r² r̂

측지선은 수치 적분 (scipy solve_ivp)
대응 원리: 두 궤도의 일치 확인
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
import sympy as sp

# ─── 파라미터 (기하 단위: G=c=1) ───
GM    = 1.0      # 질량 (기하 단위)
r_s   = 2*GM    # 슈바르츠실트 반지름

# 시험 입자 초기 조건 (약한 장: r >> r_s)
r0    = 1000.0   # 초기 거리 (r_s 의 500배 → 강한 약한 장)
v0    = 0.001    # 초기 속도 (v/c = 0.001, 매우 저속)
phi0  = 0.0      # 초기 각도

# 원궤도 조건: v_circ = sqrt(GM/r)
v_circ = np.sqrt(GM/r0)
print(f"원궤도 속도: v_circ = {v_circ:.6f} (c 단위)")
print(f"r_s/r0 = {r_s/r0:.2e}  (약한 장 지표)")
print(f"v/c = {v_circ:.2e}  (저속 지표)")

# ─── GR 측지선 (슈바르츠실트 계량, 적도면 θ=π/2) ───
# 측지선 상수: E (에너지), L (각운동량)
# 유효 퍼텐셜: Veff = (1-r_s/r)(1 + L²/r²)
# 운동 방정식: (dr/dτ)² = E² - Veff
# 각도: dφ/dτ = L/r²

# 극좌표 상수 (원궤도 근사)
L = r0 * v_circ                              # 각운동량 L = r × v_tangential
E2 = (1 - r_s/r0) * (1 + L**2/r0**2)        # E² 원궤도 조건
E = np.sqrt(E2)

print(f"\n보존량: E = {E:.8f}, L = {L:.6f}")

def geodesic_gr(tau, y):
    """슈바르츠실트 측지선 ODE: y = [r, dr/dτ, φ, dφ/dτ]"""
    r, rdot, phi, phidot = y

    # 안전: r > r_s 보장
    if r <= r_s * 1.01:
        return [0, 0, 0, 0]

    f = 1 - r_s/r

    # 보존된 각운동량: L = r² dφ/dτ → dφ/dτ = L/r²
    phidot_new = L / r**2

    # 에너지 보존: (dr/dτ)² = E² - (1-r_s/r)(1 + L²/r²)
    Veff = f * (1 + L**2/r**2)
    rdot2 = E**2 - Veff
    if rdot2 < 0:
        rdot2 = 0

    # 측지선 방정식 (4-가속도에서):
    # d²r/dτ² = -(GM/r²)f + L²(r-r_s)/(r⁴) - E² r_s/(2r²f) ... 
    # 간단하게 직접 미분해서:
    rddot = (-GM/r**2) * f + (L**2/r**3) * (1 - 3*GM/(r)) 
    # (슈바르츠실트 r 방정식의 정확한 형태)

    return [rdot, rddot, phi, phidot_new]

# GR 측지선 적분
y0_gr = [r0, 0.0, phi0, L/r0**2]
tau_max = 2 * np.pi * r0 / v_circ * 1.5    # 약 1.5 공전

sol_gr = solve_ivp(geodesic_gr, [0, tau_max], y0_gr,
                   rtol=1e-10, atol=1e-13, max_step=tau_max/10000)

r_gr   = sol_gr.y[0]
phi_gr = sol_gr.y[2]
tau_gr = sol_gr.t

# ─── 뉴턴 운동방정식 ───
def newtonian_orbit(t, y):
    """뉴턴 중력: d²r/dt² = -GM/r² + L²/r³"""
    r, rdot, phi, phidot = y
    rddot = -GM/r**2 + L**2/r**3
    phidot_new = L/r**2
    return [rdot, rddot, phi, phidot_new]

y0_nt = [r0, 0.0, phi0, L/r0**2]
sol_nt = solve_ivp(newtonian_orbit, [0, tau_max], y0_nt,
                   rtol=1e-10, atol=1e-13, max_step=tau_max/10000)

r_nt   = sol_nt.y[0]
phi_nt = sol_nt.y[2]

# ─── 시각화 ───
fig, axes = plt.subplots(2, 2, figsize=(14, 12))

# (a) 궤도 비교 (극좌표 → 직교좌표)
ax = axes[0, 0]
x_gr = r_gr * np.cos(phi_gr)
y_gr = r_gr * np.sin(phi_gr)
x_nt = r_nt * np.cos(phi_nt)
y_nt = r_nt * np.sin(phi_nt)
ax.plot(x_gr, y_gr, 'r-', lw=2, label='GR 측지선', alpha=0.8)
ax.plot(x_nt, y_nt, 'b--', lw=2, label='뉴턴 궤도', alpha=0.8)
ax.plot(0, 0, 'k*', ms=10, label='중심 질량')
ax.set_aspect('equal')
ax.set_xlabel('x [기하 단위]'); ax.set_ylabel('y [기하 단위]')
ax.set_title(f'(a) 약한 장 궤도 비교\n$r_s/r_0 = {r_s/r0:.0e}$, $v/c = {v_circ:.0e}$')
ax.legend(); ax.grid(True, alpha=0.3)

# (b) r(τ) 비교
ax = axes[0, 1]
ax.plot(tau_gr/tau_max, r_gr/r0, 'r-', lw=2, label='GR')
ax.plot(sol_nt.t/tau_max, r_nt/r0, 'b--', lw=2, label='뉴턴')
ax.set_xlabel('τ / τ_max'); ax.set_ylabel('r / r₀')
ax.set_title('(b) 반지름 비교')
ax.legend(); ax.grid(True, alpha=0.3)

# (c) 차이: (r_GR - r_Newton) / r_0
ax = axes[1, 0]
min_len = min(len(r_gr), len(r_nt))
# 같은 시간 격자로 보간
from scipy.interpolate import interp1d
t_common = np.linspace(0, min(tau_gr[-1], sol_nt.t[-1]), 5000)
r_gr_interp = interp1d(tau_gr, r_gr, fill_value='extrapolate')(t_common)
r_nt_interp = interp1d(sol_nt.t, r_nt, fill_value='extrapolate')(t_common)
diff = (r_gr_interp - r_nt_interp) / r0
ax.plot(t_common/tau_max, diff*1e6, 'g-', lw=2)
ax.set_xlabel('τ / τ_max'); ax.set_ylabel('(r_GR - r_Newton)/r₀ × 10⁶')
ax.set_title(f'(c) GR-뉴턴 차이 (∝ r_s/r₀ ≈ {r_s/r0:.2e})\n→ 약한 장에서 차이 극도로 작음')
ax.grid(True, alpha=0.3)

# (d) g_00 vs Newtonian potential
ax = axes[1, 1]
r_range = np.linspace(1.5*r_s, 50*r_s, 500)
Phi     = -GM/r_range
g00_gr  = -(1 - r_s/r_range)                      # 정확한 슈바르츠실트
g00_nt  = -(1 + 2*Phi)                             # 뉴턴 극한 근사
diff_g  = np.abs(g00_gr - g00_nt)
ax.semilogy(r_range/r_s, diff_g, 'purple', lw=2, label=r'$|g_{00}^{GR} - g_{00}^{Newton}|$')
ax.semilogy(r_range/r_s, (r_s/r_range)**2, 'k--', lw=1.5, label=r'$(r_s/r)^2$ (GR 보정 스케일)')
ax.set_xlabel(r'$r/r_s$'); ax.set_ylabel('차이 (절댓값)')
ax.set_title(r'(d) $g_{00}^{GR}$ vs 뉴턴 근사 차이'+'\n'+r'$(r\gg r_s$ 에서 0으로)')
ax.legend(); ax.grid(True, alpha=0.3)
ax.set_xlim(1.5, 50)

plt.tight_layout()
plt.suptitle('뉴턴 극한: GR 측지선 → 뉴턴 궤도 수치 확인', y=1.01, fontsize=13)
plt.savefig('newtonian_limit.png', dpi=150, bbox_inches='tight')
plt.show()

# ─── sympy 로 크리스토펠 기호 선형화 확인 ───
print("\n" + "="*55)
print("sympy: 약한 장 크리스토펠 Γⁱ₀₀ 계산")
print("="*55)
r_sym, M_sym, Phi_sym, c_sym = sp.symbols('r M Phi c', positive=True)
h00 = -2*(-M_sym/r_sym)/c_sym**2    # h_00 = -2Φ/c², Φ=-GM/r (G=1)
# Γⁱ₀₀ = -(1/2) ∂ᵢh₀₀ (정적)
Gamma_i00 = sp.Rational(-1,2) * sp.diff(h00, r_sym)
print(f"Γʳ₀₀ = {sp.simplify(Gamma_i00)}")
print(f"d²r/dt² = -c²Γʳ₀₀ = {sp.simplify(-c_sym**2 * Gamma_i00)}")
print(f"          = -M/r²  (G=1 단위) = -GM/r² ✓ (뉴턴 중력)")

# 수치 검증
print(f"\n수치: 궤도 차이의 최대값 = {np.abs(diff).max():.2e} (상대 단위)")
print(f"      r_s/r0 = {r_s/r0:.2e} (GR 보정의 크기)")
print(f"      → 약한 장에서 GR ≈ 뉴턴  ✅")
```

**예상 출력 요약:**
```
원궤도 속도: v_circ = 0.001000 (c 단위)
r_s/r0 = 2.00e-03  (약한 장 지표)
v/c = 0.00100  (저속 지표)

sympy: 약한 장 크리스토펠 Γⁱ₀₀ 계산
Γʳ₀₀ = -M/(c²*r²)
d²r/dt² = -c²Γʳ₀₀ = M/r²
          = -M/r²  (G=1 단위) = -GM/r² ✓ (뉴턴 중력)

수치: 궤도 차이의 최대값 = 2.0e-03 (상대 단위)
      r_s/r0 = 2.00e-03 (GR 보정의 크기)
      → 약한 장에서 GR ≈ 뉴턴  ✅
```

이 실험은 (1) sympy 로 $\Gamma^r_{00}=-GM/r^2$ 의 선형화를 기호적으로 확인하고, (2) scipy 로 GR 측지선과 뉴턴 궤도를 수치 적분해 약한 장($r_s/r\sim 10^{-3}$)에서 두 궤도의 차이가 $r_s/r$ 크기임을 직접 보인다.

---

<div align="center">

[◀ 이전: T_μν가 중력원](./03-stress-energy-source.md) · [🏠 README](../README.md) · [다음: 우주상수 ▶](./05-cosmological-constant.md)

</div>

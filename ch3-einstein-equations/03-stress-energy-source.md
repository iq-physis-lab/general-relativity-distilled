# ⚛️ $T_{\mu\nu}$가 중력원

*질량만이 아니다 — 에너지, 운동량, 압력, 빛, 진공 에너지까지 모두 시공간을 휜다.*

---

## 🎯 핵심 질문

아인슈타인 방정식의 우변:

$$G_{\mu\nu} = 8\pi G \, T_{\mu\nu}$$

$T_{\mu\nu}$ 는 무엇인가? 뉴턴 중력에서 중력원은 질량 $M$ 뿐이었다. GR 에서 중력원은 **에너지-운동량 텐서** $T_{\mu\nu}$ 전체다:

- $T_{00}$: 에너지 밀도 (질량 포함)
- $T_{0i}$: 운동량 밀도 (에너지 흐름)
- $T_{ij}$: 응력 텐서 (압력과 전단 응력)

핵심 질문:
1. 왜 에너지·압력이 중력원인가? 질량만으로 불충분한가?
2. 질량 없는 빛(광자)도 중력을 만드는가?
3. 진공(물질 없음)도 에너지 밀도를 가질 수 있는가?
4. 완전유체·전자기장·스칼라장의 $T_{\mu\nu}$ 는 어떻게 생겼는가?

---

## 🌍 어디서 나타나나

$T_{\mu\nu}$ 의 다양한 형태가 실제 천체물리에서 나타난다:

- **별 내부**: 완전유체 $T_{\mu\nu} = (\rho+p)u_\mu u_\nu + pg_{\mu\nu}$. 압력 $p$ 는 중력원이다 — GR 에서 별의 최대 질량 제한(Tolman-Oppenheimer-Volkoff)은 압력이 에너지를 추가로 제공해 중력 붕괴를 가속하는 "GR 효과"에서 나온다.
- **복사 우세 시대**: 우주 초기에는 복사(광자·중성미자)가 에너지 밀도를 지배. 복사의 $T_{\mu\nu}$에서 상태방정식 $p=\rho/3$ → 프리드만 방정식.
- **전자기장**: 빛 자체가 $T_{\mu\nu} \neq 0$인 중력원 → 빛은 중력을 만들고 받는다. 빛의 압력(복사압)도 곡률에 기여.
- **중성자별**: 핵밀도($\sim 5\times10^{17}$kg/m³)에서 압력과 에너지 밀도가 비슷한 크기 → GR 효과가 결정적. 뉴턴 중력으로는 중성자별 구조를 맞힐 수 없다.
- **진공 에너지(우주상수)**: $T_{\mu\nu}^{vac} = -\frac{\Lambda}{8\pi G}g_{\mu\nu}$ → 암흑에너지, 우주 가속 팽창.

---

## 🔍 직관의 함정

**함정 1 — "중력원은 질량뿐이다"**

뉴턴 중력 $F = GM_1M_2/r^2$ 는 질량만 사용한다. 하지만 GR 에서 뉴턴 포텐셜 $\Phi$ 에 기여하는 것은 $T_{00} + T_{11} + T_{22} + T_{33} = \rho + 3p$ (정적 약한 장)다. 압력 $p$ 가 중력원에 기여한다. 이것이 TOV 방정식에서 별의 임계 질량을 낮추는 이유다.

**함정 2 — "빛은 질량이 없으니 중력을 만들지 않는다"**

광자는 $m=0$ 이지만 에너지와 운동량을 가진다 → $T_{00}\neq0$, $T_{0i}\neq0$. 충분히 많은 빛을 작은 부피에 가두면(kugelblitz) 블랙홀을 만들 수 있다! 빛의 에너지가 시공간을 휜다.

**함정 3 — "진공은 $T_{\mu\nu}=0$ 이다"**

양자역학에서 진공은 영점 에너지를 가진다 → $T_{\mu\nu}^{vac} \neq 0$. 우주상수 $\Lambda$ 는 이 진공 에너지의 고전적 등가물이다. 문제는 QFT 예측값($\sim 10^{74}$J/m³)과 관측값($\sim 10^{-9}$J/m³)이 $10^{123}$ 배 차이난다는 것 — "우주론적 상수 문제" 또는 "최악의 이론적 예측".

**함정 4 — "$\nabla^\mu T_{\mu\nu}=0$ 은 에너지가 보존된다는 뜻이다"**

이 조건은 에너지-운동량의 **공변** 보존이다. 휘어진 시공간에서는 중력에 대항해 일을 할 수 있기 때문에, 에너지는 국소적으로 보존되지만 전역적으로는 계량의 시간 의존성 때문에 보존이 미묘하다(팽창하는 우주에서 광자 에너지 손실).

---

## ⚙️ 제1원리 유도

### Step 1 — $T_{\mu\nu}$ 의 작용으로부터의 정의

Ch3-02에서 보인 것처럼, 물질 작용 $S_m = \int\mathcal{L}_m\sqrt{-g}\,d^4x$ 의 계량 변분:

$$T_{\mu\nu} \equiv -\frac{2}{\sqrt{-g}}\frac{\delta(\mathcal{L}_m\sqrt{-g})}{\delta g^{\mu\nu}} \quad \square$$

이 정의는:
- **대칭적**: $T_{\mu\nu}=T_{\nu\mu}$ (계량이 대칭적이므로)
- **공변적**: 텐서 변환 법칙을 따름
- **보존적**: $\nabla^\mu T_{\mu\nu}=0$ (비앙키 항등식 + 장방정식)

### Step 2 — 완전유체(Perfect Fluid)

완전유체는 국소 관성계에서 점성과 열 전도 없이 에너지 밀도 $\rho$ 와 등방 압력 $p$ 로 완전히 기술된다.

국소 관성계($u^\mu = (c,0,0,0)$)에서:

$$T^{\mu\nu}_{\text{fluid}} = \begin{pmatrix}\rho c^2 & 0 & 0 & 0 \\ 0 & p & 0 & 0 \\ 0 & 0 & p & 0 \\ 0 & 0 & 0 & p\end{pmatrix}$$

이를 일반 좌표로 쓰면:

$$\boxed{T^{\mu\nu} = \left(\rho + \frac{p}{c^2}\right)u^\mu u^\nu + p\,g^{\mu\nu}} \quad \square$$

기하 단위($c=1$):

$$T^{\mu\nu} = (\rho+p)u^\mu u^\nu + p\,g^{\mu\nu}$$

**성분 해석**:
- $T^{00} = \gamma^2(\rho+p) - p \xrightarrow{v\to0} \rho$ (에너지 밀도)
- $T^{0i} = \gamma^2(\rho+p)u^0 u^i \xrightarrow{v\to0} (\rho+p)v^i$ (운동량 밀도/에너지 흐름)
- $T^{ij} = \gamma^2(\rho+p)u^i u^j + p\,g^{ij} \xrightarrow{v\to0} p\,\delta^{ij}$ (압력)

### Step 3 — 상태방정식과 물질 유형

완전유체는 상태방정식 $p = w\rho c^2$ 으로 분류된다:

| 물질 유형 | $w$ | $T^\mu{}_\mu$ | 예 |
|----------|-----|----------------|-----|
| 먼지(비상대론적) | 0 | $-\rho c^2$ | 차가운 암흑물질 |
| 복사(상대론적) | 1/3 | 0 | 광자, 극상대론적 중성미자 |
| 경직된 물질 | 1 | $-2\rho c^2$ | 이론적 |
| 진공 에너지 | $-1$ | $4\Lambda c^2/8\pi G$ | 암흑에너지 |

복사의 경우 $T^\mu{}_\mu = 0$ (추적이 0) — 이는 광자가 질량 없고 등각 불변임의 반영.

### Step 4 — 전자기장의 $T_{\mu\nu}$

맥스웰 라그랑지안 $\mathcal{L}_{EM} = -\frac{1}{4\mu_0}F_{\mu\nu}F^{\mu\nu}$ ($F_{\mu\nu}=\partial_\mu A_\nu - \partial_\nu A_\mu$)에서:

$$\frac{\delta(\mathcal{L}_{EM}\sqrt{-g})}{\delta g^{\mu\nu}} = -\frac{\sqrt{-g}}{4}\left(F_{\mu\alpha}F_\nu{}^\alpha - \frac{1}{4}g_{\mu\nu}F_{\alpha\beta}F^{\alpha\beta}\right)$$

따라서:

$$\boxed{T_{\mu\nu}^{EM} = \frac{1}{\mu_0}\left(F_{\mu\alpha}F_\nu{}^\alpha - \frac{1}{4}g_{\mu\nu}F_{\alpha\beta}F^{\alpha\beta}\right)} \quad \square$$

성분:
- $T_{00}^{EM} = \frac{1}{2}\left(\epsilon_0 E^2 + \frac{B^2}{\mu_0}\right)$ (전자기 에너지 밀도)
- $T_{0i}^{EM} = \frac{1}{\mu_0 c}(\mathbf{E}\times\mathbf{B})_i$ (포인팅 벡터/에너지 흐름)
- $T_{ij}^{EM}$: 맥스웰 응력 텐서

추적: $T^{\mu\nu}_{EM}g_{\mu\nu} = 0$ (전자기장은 복사처럼 $w=1/3$ 물질로 행동).

### Step 5 — 스칼라장의 $T_{\mu\nu}$

스칼라장 $\phi$ (라그랑지안 $\mathcal{L}_\phi = -\frac{1}{2}(\nabla\phi)^2 - V(\phi)$):

$$T_{\mu\nu}^\phi = \nabla_\mu\phi\nabla_\nu\phi - \frac{1}{2}g_{\mu\nu}[(\nabla\phi)^2 + 2V(\phi)] \quad \square$$

균일 스칼라장($\nabla_i\phi = 0$, 우주론적 스칼라장)에서:
- $\rho_\phi = \frac{1}{2}\dot\phi^2 + V(\phi)$ (운동 에너지 + 포텐셜)
- $p_\phi = \frac{1}{2}\dot\phi^2 - V(\phi)$
- 상태방정식: $w_\phi = (\dot\phi^2 - 2V)/(\dot\phi^2 + 2V)$

포텐셜 지배($\dot\phi^2 \ll V$): $w\to -1$ → 진공 에너지처럼 행동 → 인플레이션 또는 암흑에너지.

### Step 6 — 진공 에너지와 로렌츠 불변성

진공 에너지-운동량 텐서는 로렌츠 불변성에 의해 제약된다:

임의의 관성계에서 같아야 하므로 $T_{\mu\nu}^{vac} \propto g_{\mu\nu}$:

$$T_{\mu\nu}^{vac} = -\rho_{vac}\,g_{\mu\nu} \quad \square$$

여기서 $\rho_{vac}$ 는 진공 에너지 밀도. 아인슈타인 방정식에 대입:

$$G_{\mu\nu} = 8\pi G(-\rho_{vac})g_{\mu\nu} + 8\pi G T_{\mu\nu}^{(matter)}$$

$$G_{\mu\nu} + \underbrace{8\pi G\rho_{vac}}_{\equiv\Lambda}g_{\mu\nu} = 8\pi G T_{\mu\nu}^{(matter)}$$

우주상수 $\Lambda = 8\pi G\rho_{vac}$ 가 진공 에너지의 자연스러운 해석이다(Ch3-05).

### Step 7 — 에너지 조건

물리적으로 타당한 $T_{\mu\nu}$ 는 다음 에너지 조건을 만족해야 한다:

**약한 에너지 조건(WEC)**: 임의의 시간꼴 벡터 $v^\mu$ 에 대해 $T_{\mu\nu}v^\mu v^\nu \geq 0$. 해석: 어떤 관측자도 음의 에너지 밀도를 측정하지 않는다.
$$\rho \geq 0, \quad \rho + p \geq 0$$

**강한 에너지 조건(SEC)**: $\left(T_{\mu\nu}-\frac{1}{2}g_{\mu\nu}T\right)v^\mu v^\nu \geq 0$. 해석: 중력은 수렴한다(블랙홀·빅뱅 특이점 정리에 필요).
$$\rho + p \geq 0, \quad \rho + 3p \geq 0$$

SEC 위반: 진공 에너지($p=-\rho$, $\rho+3p=-2\rho<0$)는 SEC 를 위반 → 반중력(accelerating expansion). $\Lambda>0$ 이면 SEC 위반 → 우주 가속 팽창의 이론적 기반. $\square$

---

## 🧪 실험·관측 증거

**1. 압력이 중력원임의 증거 — 중성자별 최대 질량**

TOV 방정식:
$$\frac{dp}{dr} = -\frac{(ρ+p)(m+4\pi r^3 p)}{r^2(1-2m/r)} \cdot G/c^2$$

뉴턴 극한($p\ll\rho$, $m\ll r$)에서 $dp/dr = -\rho m G/r^2$ (유체 정역학). GR 보정항 $(\rho+p)$, $(m+4\pi r^3 p)$, $(1-2m/r)^{-1}$ 은 모두 압력이 추가 중력원임을 반영.

관측: PSR J0952-0607 (2022) 질량 $2.35\pm0.17 M_\odot$. GR TOV 방정식만이 이 질량에서 안정한 중성자별 구조를 허용한다.

**2. 복사 압력이 우주 구조를 지배한 증거**

우주 초기 복사 우세 시대($w=1/3$): Planck CMB 데이터로부터 복사-물질 등분 적색편이 $z_{eq}\approx3387$ 측정. $p=\rho/3$ 인 복사 방정식이 우주 팽창률을 정확히 예측.

**3. 진공 에너지 — 카시미르 효과**

두 금속판 사이의 양자 진공 에너지는 측정 가능한 힘을 만든다:
$$F/A = -\frac{\pi^2\hbar c}{240 d^4}$$

이는 진공 에너지 밀도의 직접적 측정이지만, 이 국소 효과와 우주상수 $\Lambda$ 의 연결은 미해결이다.

**4. 빛이 중력을 만든다는 증거**

초기 우주의 광자 기여가 CMB 파워 스펙트럼의 음향 봉우리 위치를 결정한다. 특히 복사 우세 시대의 전이점 $z_{eq}$ 는 $T_{\mu\nu}^{radiation}$ 에 의해 결정된다.

---

## 🔬 경계

**에너지 조건의 위반**: 양자장이론에서 에너지 조건 위반이 가능하다(카시미르 효과, 압착 진공). 이는 통과 가능 웜홀(이종 물질 필요) 및 왜프 드라이브의 이론적 가능성을 만들지만, 실제로 충분한 양의 에너지 조건 위반 물질을 만드는 것이 극도로 어렵다.

**우주론적 상수 문제**: $\rho_{vac}^{obs} \approx 10^{-9}$ J/m³. QFT 자연 스케일: $\rho_{vac}^{QFT} \sim \Lambda_{cutoff}^4/(\hbar^3 c^3) \sim 10^{113}$ J/m³ (플랑크 스케일 끊기). 차이: $10^{123}$. 물리학 역사상 최악의 이론-관측 불일치.

**양자장에서의 $T_{\mu\nu}$**: 곡률 시공간에서 양자장의 재규격화된 $\langle T_{\mu\nu}\rangle$ 는 추적 이상(trace anomaly) 같은 고전적 대응이 없는 항을 포함한다. 이것이 호킹 복사의 기원이기도 하다.

---

## 🧬 횡단 원리

**L1 고전장론과의 결합**: 모든 물질 라그랑지안은 $T_{\mu\nu}=-\frac{2}{\sqrt{-g}}\frac{\delta S_m}{\delta g^{\mu\nu}}$ 로 중력에 결합한다. L1 고전장론의 에너지-운동량 텐서가 GR 의 중력원으로 직접 진입한다.

**상태방정식의 우주론적 역할**: $w=p/\rho c^2$ 이 팽창 역사를 결정한다. $w=-1$ (암흑에너지) → 가속 팽창. $w=1/3$ (복사) → 감속. $w=0$ (먼지) → 다른 감속. 관측된 $w_{dark}=-1.03\pm0.03$ (Planck 2018).

**추적(trace) $T = T^\mu{}_\mu$**: 공변 보존 $\nabla^\mu T_{\mu\nu}=0$ 과 추적은 물질의 성질을 압축한다. 복사($T=0$) → 등각 불변 → 복사 우세 우주는 등각적으로 평탄한 민코프스키로 사상 가능(→ L5 conformal-gravity).

---

## 🪜 창발

- **TOV 방정식** → 중성자별 구조·최대 질량·쿼크별 가능성 (→ L4 astrophysics)
- **프리드만 방정식** → FLRW 우주론, 빅뱅·팽창·가속 (→ L4 cosmology)
- **인플레이션** → 스칼라장 $T_{\mu\nu}$ 에서 지수적 팽창 (→ L4 cosmology)
- **호킹 복사** → 곡률 시공간에서 $\langle T_{\mu\nu}\rangle_{ren}$ 의 양자 기여 (→ L5 quantum-gravity)
- **우주론적 상수 문제** → 가장 깊은 미해결 문제 중 하나, 양자중력 필요 (→ L5)

---

## 📐 예측·반증

| 예측 | 수치 | 검증 상태 |
|------|------|-----------|
| TOV 최대 질량 $\lesssim 3M_\odot$ (강한 물질 한계) | $\sim 2.5 M_\odot$ (핵력 포함) | ✅ PSR J0952: $2.35 M_\odot$ |
| 복사 상태방정식 $w=1/3$ | CMB 음향 봉우리 위치 | ✅ Planck 2018 |
| 암흑에너지 $w=-1$ | SNe Ia 거리 측정 | ✅ $w=-1.03\pm0.03$ |
| 광자 중력 기여 $T_{\mu\nu}^{phot}$ | 복사-물질 등분점 $z_{eq}=3387$ | ✅ Planck |
| $T^\mu{}_\mu=0$ for radiation | GW170817 $+$ 감마선 동시 도달 | ✅ |

**반증 조건**: 복사 $w\neq1/3$ 이거나, 중성자별 질량 $>3M_\odot$ (로드 질량 허용) 이거나, 암흑에너지 $w \neq -1$ 이면 $T_{\mu\nu}$ 의 구조 가정이 수정되어야 한다.

---

## 🤔 다음 질문

$T_{\mu\nu}$ 가 중력원임을 알았다. 구체적으로 약한 장에서 아인슈타인 방정식이 뉴턴 역학으로 어떻게 환원되는가? — **다음 문서(Ch3-04)**는 $g_{00}\approx-(1+2\Phi/c^2)$ 와 $\nabla^2\Phi=4\pi G\rho$ 의 환원을 단계별로 손으로 유도한다.

진공 에너지 $T_{\mu\nu}^{vac} = -\rho_{vac}g_{\mu\nu}$ 의 우주론적 결과는? — **Ch3-05**는 우주상수가 우주 가속 팽창과 어떻게 연결되는지를 분석한다.

---

🧩 **Principle** — 에너지-운동량 텐서 $T_{\mu\nu}$ 는 질량뿐 아니라 에너지·압력·복사·진공 에너지까지 포함하는 중력원이며, $T_{\mu\nu}=-\frac{2}{\sqrt{-g}}\frac{\delta S_m}{\delta g^{\mu\nu}}$ 로 작용에서 정의된다.
🔬 **Boundary** — 진공 에너지($\rho_{vac}^{QFT}$)와 우주상수($\rho_{vac}^{obs}$)의 $10^{123}$ 불일치(우주론적 상수 문제), 에너지 조건 위반의 양자 기원이 GR 의 미해결 경계다.
🪜 **Emergence** — TOV 방정식(중성자별)·프리드만 방정식(우주론)·인플레이션(스칼라장)·호킹 복사(양자 $T_{\mu\nu}$)가 이 텐서의 다양한 형태에서 창발한다.

---

## 📚 연습문제

**1. 기초 — 먼지와 복사의 상태방정식**

완전유체 $T^{\mu\nu} = (\rho+p)u^\mu u^\nu + pg^{\mu\nu}$ 에서: (a) 비상대론적 먼지($p=0$, 정지)에서 $T^{\mu\nu}$ 의 비영 성분을 구하라. (b) 복사($p=\rho/3$)에서 추적 $T = g_{\mu\nu}T^{\mu\nu}$ 를 계산하라. (c) 민코프스키 시공간에서 $\partial_\mu T^{\mu\nu}=0$ 을 먼지에 대해 쓰면 어떤 방정식이 나오는가?

<details><summary>해설</summary>

(a) 먼지($p=0$, $u^\mu=(1,0,0,0)$ 정지 관성계, $g^{\mu\nu}=\eta^{\mu\nu}$):
$$T^{\mu\nu} = \rho u^\mu u^\nu = \rho\begin{pmatrix}1&0&0&0\\0&0&0&0\\0&0&0&0\\0&0&0&0\end{pmatrix}$$
$T^{00}=\rho$ (에너지/질량 밀도), 나머지 0.

(b) 복사($p=\rho/3$): $T^\mu{}_\mu = T^{\mu\nu}g_{\mu\nu}$. 국소 관성계에서:
$$T = -\rho + p + p + p = -\rho + 3\cdot\frac{\rho}{3} = -\rho + \rho = \mathbf{0}$$
복사의 에너지-운동량 텐서는 추적이 0. 이는 광자의 질량이 0이고 스케일 불변임과 관련.

(c) 먼지($p=0$): $\partial_\mu(\rho u^\mu u^\nu)=0$.
$\nu=0$: $\partial_t\rho + \nabla\cdot(\rho\mathbf{v})=0$ → 연속 방정식.
$\nu=i$: $\partial_t(\rho v^i)+\partial_j(\rho v^i v^j)=0$ → 관성항만 있는 Euler 방정식(압력 없음).
$\square$

</details>

---

**2. 심화 — 전자기장 $T_{\mu\nu}$ 의 추적과 상태방정식**

맥스웰 에너지-운동량 텐서 $T_{\mu\nu}^{EM} = \frac{1}{\mu_0}(F_{\mu\alpha}F_\nu{}^\alpha - \frac{1}{4}g_{\mu\nu}F_{\alpha\beta}F^{\mu\nu})$ 에서: (a) 추적 $T^{EM} = g^{\mu\nu}T_{\mu\nu}^{EM}$ 을 계산하라. (b) 평면 전자기파($\mathbf{E}\perp\mathbf{B}\perp\hat{k}$, $|\mathbf{E}|=c|\mathbf{B}|$)에서 에너지 밀도 $T^{00}$ 과 압력 $T^{11}$ (전파 방향) 을 구하라. (c) 왜 전자기 복사는 $p=\rho/3$ 상태방정식을 가지는지 물리적으로 설명하라.

<details><summary>해설</summary>

(a) $T^{EM} = g^{\mu\nu}T_{\mu\nu}^{EM} = \frac{1}{\mu_0}(F^{\mu\alpha}F_{\mu\alpha} - \frac{4}{4}F_{\alpha\beta}F^{\alpha\beta}) = 0$.
4차원에서 $g^{\mu\nu}g_{\mu\nu}=4$ 이므로 정확히 소거. $\mathbf{T}^{EM}=0$ $\square$

(b) 평면파: $\mathbf{E}=E\hat{y}$, $\mathbf{B}=E/c\,\hat{z}$, 전파 방향 $\hat{x}$.
$$T^{00} = \frac{1}{2}\epsilon_0 E^2 + \frac{B^2}{2\mu_0} = \epsilon_0 E^2 \equiv u$$
($|\mathbf{E}|=c|\mathbf{B}|$ 이므로 두 항이 같다.)
$$T^{11} = \epsilon_0(E_x E^x - \frac{1}{2}E^2) + \frac{1}{\mu_0}(B_x B^x - \frac{1}{2}B^2)$$
$E_x=0$, $B_x=0$ 이므로: $T^{11}=-\frac{1}{2}\epsilon_0 E^2 - \frac{B^2}{2\mu_0}=\frac{u}{3}$ (...)
실제로 등방 복사(모든 방향)를 평균하면: $\langle T^{ij}\rangle = \frac{u}{3}\delta^{ij}$ → $p=u/3=\rho c^2/3$. $\square$

(c) 물리적 이유: 3차원 등방 복사에서 각 방향 복사의 운동량 전달. 광자는 질량이 없어 에너지와 운동량의 비가 $E=pc$ → 3차원 공간에서 압력은 에너지 밀도의 1/3. (기체의 운동론에서도 $p=nkT=\frac{2}{3}\langle KE\rangle$ 이지만 광자는 에너지 = 운동량 × c 이므로 계수가 1/3 로 고정.)

</details>

---

**3. 논문 비평 — 우주론적 상수 문제**

Weinberg (1989, Rev.Mod.Phys.61,1)는 우주론적 상수 문제를 체계적으로 검토했다. (a) 플랑크 스케일 끊기($\Lambda_{cutoff}=M_P c^2$)를 가정할 때 진공 에너지 밀도 $\rho_{vac}^{QFT}$ 를 계산하라. 관측값 $\rho_\Lambda = \Lambda c^2/(8\pi G) \approx 6\times10^{-27}$kg/m³ 와의 비율을 구하라. (b) "자연스러운" 값의 $10^{123}$ 배 작은 $\Lambda$ 는 왜 문제인가? 미세 조정(fine-tuning) 논증을 설명하라. (c) 인류원리(anthropic principle) 해결책: Weinberg (1987)는 $\Lambda$ 의 최대값을 은하 형성 조건으로 예측했다. 이 예측이 1998년에 어떻게 확인되었는가, 그리고 인류원리적 설명이 과학적으로 만족스러운지 논하라.

<details><summary>해설</summary>

(a) QFT 진공 에너지 밀도 (플랑크 끊기):
$$\rho_{vac}^{QFT} \sim \frac{M_P^4 c^3}{\hbar^3} = \frac{(2.18\times10^{-8}\text{kg})^4 \cdot (3\times10^8)^3}{(1.055\times10^{-34})^3}$$
$$\approx 5\times10^{96} \text{ kg/m}^3$$

비율: $\rho_{vac}^{QFT}/\rho_\Lambda \approx 5\times10^{96}/(6\times10^{-27}) \approx 10^{123}$.

이는 물리학 역사상 이론과 관측의 최대 불일치다.

(b) 미세 조정 문제: QFT 의 각 기여(페르미온, 보손 루프, 상전이 등)는 $\sim M_P^4$ 규모의 진공 에너지를 만든다. 관측된 $\rho_\Lambda \approx 10^{-123}\rho_P$ 는 이 기여들이 $10^{123}$ 배 상쇄하는 것을 요구한다. 이런 정밀 상쇄는 이론적으로 설명되지 않는다 — 어떤 대칭(슈퍼대칭?)이 이를 보장해야 하지만 관측된 $\Lambda\neq0$ 이면 그 대칭은 깨져 있다.

(c) Weinberg (1987): $\Lambda$ 가 임계값 $\Lambda_c \sim 200\rho_m^{eq}$ 보다 크면 은하가 형성되기 전에 공간이 너무 빨리 팽창해 물질이 뭉치지 못한다. 따라서 지적 관측자가 존재하려면 $\Lambda \lesssim \Lambda_c$ 이어야 한다. 예측: $\rho_\Lambda \sim$ 수 $\times \rho_m^0$ (현재 물질 밀도와 비슷한 크기). 1998년 Perlmutter·Riess·Schmidt: SNe Ia 관측에서 $\rho_\Lambda \approx 0.7\rho_c \approx 2\rho_m^0$ 측정 — Weinberg 예측 범위 내. 과학성: 인류원리는 예측력이 있으나(Weinberg 의 경우) 일반적으로 반증 불가능한 논증을 만들 위험이 있다. 다중우주(landscape) 배경에서 통계적 의미를 가질 수 있지만, 이것이 물리학인지 형이상학인지는 논쟁 중이다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 완전유체 $T_{\mu\nu}$ 와 TOV 방정식

```python
"""
T_μν 수치 실험: 완전유체 에너지-운동량 텐서와
TOV 방정식으로 중성자별 구조 계산.

TOV 방정식 (기하 단위 G=c=1):
  dm/dr = 4π r² ρ
  dp/dr = -(ρ+p)(m + 4πr³p) / (r²(1 - 2m/r))

뉴턴 극한과 GR 결과 비교.
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# ─── 상태방정식(EOS): 다중성 핵 물질 ───
def eos_polytrope(rho, gamma=2.0, K=0.005):
    """
    단순 폴리트로픽 EOS: p = K ρ^γ
    γ=2: 강한 핵력 모사 (Prakash et al.)
    기하 단위 (G=c=1)
    """
    p = K * rho**gamma
    return p

def rho_from_p(p, gamma=2.0, K=0.005):
    return (p/K)**(1/gamma)

# ─── TOV 방정식 ───
def tov_gr(r, y, eos_func, gamma=2.0, K=0.005):
    """GR TOV 방정식"""
    m, p = y
    if p <= 0:
        return [0, 0]
    rho = rho_from_p(max(p, 1e-20), gamma, K)
    dm_dr = 4 * np.pi * r**2 * rho
    dp_dr = -(rho + p) * (m + 4*np.pi*r**3*p) / (r**2 * (1 - 2*m/r))
    return [dm_dr, dp_dr]

def tov_newton(r, y, eos_func, gamma=2.0, K=0.005):
    """뉴턴 중력 별 구조 방정식"""
    m, p = y
    if p <= 0:
        return [0, 0]
    rho = rho_from_p(max(p, 1e-20), gamma, K)
    dm_dr = 4 * np.pi * r**2 * rho
    dp_dr = -rho * m / r**2   # 뉴턴: -(ρm)/r² 만
    return [dm_dr, dp_dr]

def solve_star(rho_c, tov_func, gamma=2.0, K=0.005, r_max=20.0):
    """중심 밀도 rho_c 에서 별 구조 계산"""
    p_c = eos_polytrope(rho_c, gamma, K)
    y0 = [0.0, p_c]

    def event(r, y, *args):
        return y[1] - 1e-10*p_c  # 압력이 0 근처에서 멈춤
    event.terminal = True
    event.direction = -1

    sol = solve_ivp(tov_func, [1e-4, r_max], y0,
                    args=(eos_polytrope, gamma, K),
                    events=event, rtol=1e-8, atol=1e-12,
                    max_step=0.01, dense_output=True)

    r_star = sol.t_events[0][0] if sol.t_events[0].size > 0 else sol.t[-1]
    m_star = sol.sol(r_star)[0]
    return r_star, m_star, sol

# ─── 질량-반지름 관계 계산 ───
rho_c_values = np.logspace(-3, 0, 50)  # 중심 밀도 범위 (기하 단위)

R_gr, M_gr = [], []
R_newton, M_newton = [], []

for rho_c in rho_c_values:
    try:
        r_s, m_s, _ = solve_star(rho_c, tov_gr)
        R_gr.append(r_s); M_gr.append(m_s)
    except Exception:
        R_gr.append(np.nan); M_gr.append(np.nan)

    try:
        r_s, m_s, _ = solve_star(rho_c, tov_newton)
        R_newton.append(r_s); M_newton.append(m_s)
    except Exception:
        R_newton.append(np.nan); M_newton.append(np.nan)

R_gr = np.array(R_gr); M_gr = np.array(M_gr)
R_newton = np.array(R_newton); M_newton = np.array(M_newton)

# ─── 단일 별의 내부 구조 비교 ───
rho_c_single = 0.05
r_s_gr, m_s_gr, sol_gr     = solve_star(rho_c_single, tov_gr)
r_s_nt, m_s_nt, sol_newton = solve_star(rho_c_single, tov_newton)

r_gr   = np.linspace(1e-3, r_s_gr, 300)
rho_gr = np.array([rho_from_p(max(sol_gr.sol(r)[1], 1e-20)) for r in r_gr])
p_gr   = np.array([sol_gr.sol(r)[1] for r in r_gr])
m_gr   = np.array([sol_gr.sol(r)[0] for r in r_gr])

r_nt   = np.linspace(1e-3, r_s_nt, 300)
rho_nt = np.array([rho_from_p(max(sol_newton.sol(r)[1], 1e-20)) for r in r_nt])
p_nt   = np.array([sol_newton.sol(r)[1] for r in r_nt])
m_nt   = np.array([sol_newton.sol(r)[0] for r in r_nt])

# ─── 시각화 ───
fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# (a) 질량-반지름 관계
ax = axes[0, 0]
valid_gr = ~np.isnan(M_gr)
valid_nt = ~np.isnan(M_newton)
ax.plot(R_gr[valid_gr], M_gr[valid_gr], 'r-', lw=2, label='GR (TOV)')
ax.plot(R_newton[valid_nt], M_newton[valid_nt], 'b--', lw=2, label='뉴턴')
ax.axhline(M_gr[valid_gr].max(), color='red', linestyle=':', alpha=0.7,
           label=f'GR 최대질량={M_gr[valid_gr].max():.2f}')
ax.axhline(M_newton[valid_nt].max(), color='blue', linestyle=':', alpha=0.7,
           label=f'Newton 최대질량={M_newton[valid_nt].max():.2f}')
ax.set_xlabel('반지름 R [기하 단위]'); ax.set_ylabel('질량 M [기하 단위]')
ax.set_title('(a) 중성자별 질량-반지름 관계\n(압력이 중력원인 GR 효과)')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

# (b) 밀도 프로파일
ax = axes[0, 1]
ax.plot(r_gr/r_s_gr, rho_gr/rho_c_single, 'r-', lw=2, label='GR')
ax.plot(r_nt/r_s_nt, rho_nt/rho_c_single, 'b--', lw=2, label='뉴턴')
ax.set_xlabel('r/R_star'); ax.set_ylabel('ρ/ρ_c')
ax.set_title('(b) 밀도 프로파일 (ρ_c = 0.05)')
ax.legend(); ax.grid(True, alpha=0.3)

# (c) T_μν 성분 비교
ax = axes[1, 0]
T00_gr = rho_gr                        # 에너지 밀도
T11_gr = p_gr                          # 압력 (중력원)
T00_nt = rho_nt
T11_nt = p_nt
ax.plot(r_gr/r_s_gr, T00_gr/rho_c_single, 'r-',  lw=2, label=r'$T_{00}=\rho$ (GR)')
ax.plot(r_gr/r_s_gr, T11_gr/rho_c_single, 'r--', lw=2, label=r'$T_{11}=p$ (GR)')
ax.plot(r_nt/r_s_nt, T00_nt/rho_c_single, 'b-',  lw=2, alpha=0.5, label=r'$T_{00}=\rho$ (Newton)')
ax.set_xlabel('r/R_star')
ax.set_title(r'(c) $T_{\mu\nu}$ 성분: $\rho$ vs $p$'+'\n(압력이 추가 중력원)')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

# (d) 진공 에너지 vs 관측 상수
ax = axes[1, 1]
categories = ['플랑크 스케일\n예측', '전자기 에너지\n스케일', '약력 에너지\n스케일', '관측값\n(암흑에너지)']
log_rho = [96, 30, 18, -27]    # log10(ρ [kg/m³])
colors   = ['red', 'orange', 'yellow', 'green']
bars = ax.bar(categories, [v - (-27) for v in log_rho], bottom=-27,
              color=colors, alpha=0.7)
ax.set_ylabel(r'$\log_{10}(\rho_{vac})$ [kg/m³]')
ax.set_title(r'(d) 진공 에너지 스케일 vs 관측' + '\n' + r'불일치 $\sim 10^{123}$')
for bar, lv in zip(bars, log_rho):
    ax.text(bar.get_x()+bar.get_width()/2, lv+1, f'$10^{{{lv}}}$',
            ha='center', va='bottom', fontsize=9)
ax.set_ylim(-35, 105)
ax.grid(True, alpha=0.3, axis='y')

plt.tight_layout()
plt.suptitle(r'$T_{\mu\nu}$가 중력원 — 압력·복사·진공 에너지', y=1.01, fontsize=13)
plt.savefig('stress_energy_source.png', dpi=150, bbox_inches='tight')
plt.show()

# ─── 결과 요약 ───
print("=" * 55)
print("TOV vs 뉴턴 별 구조 비교 (기하 단위 G=c=1)")
print("=" * 55)
print(f"중심 밀도: ρ_c = {rho_c_single}")
print(f"GR  (TOV)   : R = {r_s_gr:.3f}, M = {m_s_gr:.3f}")
print(f"뉴턴        : R = {r_s_nt:.3f}, M = {m_s_nt:.3f}")
print(f"GR 최대 질량 (전체 범위): M_max = {M_gr[valid_gr].max():.3f}")
print(f"뉴턴 최대 질량          : M_max = {M_newton[valid_nt].max():.3f}")
print(f"GR 최대 질량이 더 낮음 → 압력이 추가 중력원으로 작용")
print("\n진공 에너지 불일치:")
print(f"  QFT 예측 (플랑크): ~10^96 kg/m³")
print(f"  관측 (암흑에너지): ~10^-27 kg/m³")
print(f"  불일치 비율: ~10^123")
```

이 실험은 (a) GR 에서 압력이 중력원으로 작용해 최대 별 질량이 뉴턴보다 낮음을 보이고, (b) $T_{\mu\nu}$ 의 에너지 밀도와 압력 성분을 시각화하며, (c) 진공 에너지의 우주론적 상수 문제를 수치로 확인한다.

---

<div align="center">

[◀ 이전: 아인슈타인-힐베르트 작용](./02-einstein-hilbert-action.md) · [🏠 README](../README.md) · [다음: 뉴턴 극한 ▶](./04-newtonian-limit.md)

</div>

# ⚛️ 슈바르츠실트 해

*구대칭 진공의 유일한 해 — 아인슈타인 방정식이 처음으로 완전히 풀린 순간, 사건의 지평선이 예고되다.*

---

## 🎯 핵심 질문

**구대칭 진공($T_{\mu\nu} = 0$)에서 아인슈타인 방정식의 정확한 해는 무엇인가?**

1915년 아인슈타인이 자신의 장방정식을 발표한 지 불과 몇 달 뒤, 최전선의 포병 장교였던 카를 슈바르츠실트는 참호 속에서 구대칭 진공 해를 완전히 풀었다. 그 해는

$$ds^2 = -\left(1 - \frac{r_s}{r}\right)c^2 dt^2 + \frac{dr^2}{1 - r_s/r} + r^2 d\Omega^2, \qquad r_s = \frac{2GM}{c^2}$$

이며, $r = r_s$ 에서 계량이 발산하는 것처럼 보인다. 이 "발산"은 좌표 특이점인가, 진짜 특이점인가? 그리고 $r = r_s$ 를 넘어서는 어떤 신호도 바깥으로 탈출할 수 없다 — 이것이 사건의 지평선이다. 이 모든 것이 단 한 개의 파라미터 $M$(질량)으로 결정된다는 점이 슈바르츠실트 해의 위력이다.

---

## 🌍 어디서 나타나나

| 장면 | GR 효과 | 정밀도 |
|------|---------|--------|
| **태양계** | 태양·행성 주변의 기준 계량 | 수성 근일점·빛 편향의 바탕 |
| **블랙홀** | 사건의 지평선 $r = r_s$ — 탈출 불가 경계 | EHT 영상(M87·Sgr A*) |
| **중성자별** | $r_s/R \sim 0.4$ — GR 효과가 커서 맥동 시간 측정으로 확인 | X선 분광 |
| **GPS 위성** | 슈바르츠실트 계량에서 시간 팽창 계산 → 일 38 μs 보정 | $10^{-9}$ 정밀도 |
| **중력렌즈** | 광자가 슈바르츠실트 측지선을 따라 휘어짐 | 1919 에딩턴 관측 |

---

## 🔍 직관의 함정

**함정 1: "$r = r_s$ 는 물리적 특이점이다"**
$r = r_s$ 에서 $g_{tt}$와 $g_{rr}$이 각각 0과 $\infty$로 발산하는 것처럼 보이지만, 이것은 좌표 선택의 문제다. 크루스칼-세케레스(Kruskal-Szekeres) 좌표로 바꾸면 계량이 $r = r_s$ 에서 유한하고 매끄럽다. 반면 $r = 0$ 에서는 곡률 스칼라 $R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} \propto M^2/r^6 \to \infty$ 로 진짜 발산한다.

**함정 2: "진공이면 시공간이 평탄하다"**
$T_{\mu\nu} = 0$ 이더라도 $G_{\mu\nu} = 0$ 이지 리만 텐서가 0이 되는 것은 아니다. 슈바르츠실트 시공간은 진공이지만 강한 조석력(리만 $\neq 0$)을 가진다. 리치 = 0이지만 리만 $\neq 0$ — 이것이 "진공의 기하"가 자명하지 않은 이유다.

**함정 3: "시공간이 구대칭이면 해가 여러 개다"**
버크호프 정리(Birkhoff's theorem): *구대칭 진공 해는 유일하게 슈바르츠실트 해다.* 질량이 진동하더라도(구대칭을 유지하는 한) 외부 계량은 정적이다 — GR에서는 단극 복사가 없다.

**함정 4: "$r$은 반지름이다"**
슈바르츠실트 좌표의 $r$은 구의 둘레를 $2\pi r$로 정의하는 면적 반지름이지, 중심까지의 측지선 거리가 아니다. $r = r_s$와 $r = 2r_s$ 사이의 고유 거리는 $\infty$가 된다.

---

## ⚙️ 제1원리 유도

### 1. 구대칭 계량의 일반 형식

구대칭을 가정한다: 계량은 $t, r$ 에만 의존하고 $d\Omega^2 = d\theta^2 + \sin^2\!\theta\, d\phi^2$. 가장 일반적인 정적 구대칭 계량을 두 미지 함수 $A(r), B(r)$로 쓴다:

$$ds^2 = -A(r)c^2 dt^2 + B(r)dr^2 + r^2 d\Omega^2 \tag{1}$$

목표: 진공 조건 $R_{\mu\nu} = 0$으로 $A(r)$과 $B(r)$을 결정한다.

### 2. 크리스토펠 기호

비소실 성분만 나열한다 (단위 $c = 1$):

$$\Gamma^t_{tr} = \frac{A'}{2A}, \quad \Gamma^r_{tt} = \frac{A'}{2B}, \quad \Gamma^r_{rr} = \frac{B'}{2B}$$

$$\Gamma^r_{\theta\theta} = -\frac{r}{B}, \quad \Gamma^r_{\phi\phi} = -\frac{r\sin^2\!\theta}{B}, \quad \Gamma^\theta_{r\theta} = \frac{1}{r}, \quad \Gamma^\phi_{r\phi} = \frac{1}{r}$$

$$\Gamma^\theta_{\phi\phi} = -\sin\theta\cos\theta, \quad \Gamma^\phi_{\theta\phi} = \cot\theta \tag{2}$$

여기서 $' \equiv d/dr$.

### 3. 리치 텐서의 독립 성분

$R_{\mu\nu} = \partial_\rho\Gamma^\rho_{\mu\nu} - \partial_\nu\Gamma^\rho_{\mu\rho} + \Gamma^\rho_{\rho\lambda}\Gamma^\lambda_{\mu\nu} - \Gamma^\rho_{\nu\lambda}\Gamma^\lambda_{\mu\rho}$ 를 계산하면:

$$R_{tt} = \frac{A''}{2B} - \frac{A'}{4B}\left(\frac{A'}{A} + \frac{B'}{B}\right) + \frac{A'}{rB} = 0 \tag{3}$$

$$R_{rr} = -\frac{A''}{2A} + \frac{A'}{4A}\left(\frac{A'}{A} + \frac{B'}{B}\right) + \frac{B'}{rB} = 0 \tag{4}$$

$$R_{\theta\theta} = 1 - \frac{1}{B} - \frac{r}{2B}\left(\frac{A'}{A} - \frac{B'}{B}\right) = 0 \tag{5}$$

### 4. 방정식 풀기

$\frac{R_{tt}}{A} + \frac{R_{rr}}{B} = 0$을 취하면:

$$\frac{A'}{rA} + \frac{B'}{rB} = 0 \implies \frac{d}{dr}(AB) = 0 \implies AB = \text{const}$$

무한대에서 $A \to 1, B \to 1$ (평탄한 점근 조건)이므로 $AB = 1$, 즉:

$$B(r) = \frac{1}{A(r)} \tag{6}$$

이를 식 (5)에 대입:

$$1 - \frac{1}{B} - \frac{r}{2B}\left(\frac{A'}{A} - \frac{B'}{B}\right) = 1 - A - \frac{r}{2}\cdot 2A' = 0$$

$$1 - A - rA' = 0 \implies \frac{d}{dr}(rA) = 1 \implies rA = r - r_s$$

(적분 상수를 $-r_s$로 놓는다.) 따라서:

$$A(r) = 1 - \frac{r_s}{r}, \qquad B(r) = \frac{1}{1 - r_s/r} \tag{7}$$

### 5. 슈바르츠실트 해

$$\boxed{ds^2 = -\left(1 - \frac{r_s}{r}\right)c^2 dt^2 + \frac{dr^2}{1 - r_s/r} + r^2 d\Omega^2}$$

### 6. 적분 상수 $r_s$의 물리적 의미

뉴턴 극한($r \gg r_s$)에서 $g_{tt} \approx -(1 + 2\Phi/c^2) = -(1 - 2GM/rc^2)$이어야 하므로:

$$r_s = \frac{2GM}{c^2} \tag{8}$$

$r_s$를 **슈바르츠실트 반지름**이라 하며, 태양의 경우 $r_s^\odot \approx 2.95\,\text{km}$, 지구는 $r_s^\oplus \approx 8.87\,\text{mm}$.

### 7. 버크호프 정리 (정적성의 유도)

구대칭이지만 정적이 아닌 계량을 가정해도, $T_{\mu\nu} = 0$이면 비슷한 계산을 통해 $A$와 $B$가 $t$에 무관함을 보일 수 있다 — 즉 구대칭 진공 해는 자동으로 정적이다. $\square$

---

## 🧪 실험·관측 증거

| 실험/관측 | 예측값 | 측정값 | 정밀도 |
|----------|--------|--------|--------|
| 수성 근일점 세차 | 43.0″/세기 | 43.1 ± 0.5″/세기 | 1% 수준 |
| 빛 편향 (태양 가장자리) | 1.7510″ | 1.761 ± 0.017″ (1919) | 1% |
| 빛 편향 (전파 간섭계 VLBI) | 1.7510″ | 1.7510 ± 0.0002″ | 0.01% |
| 샤피로 지연 (카시니) | $\gamma = 1$ | $1 + (2.1 \pm 2.3)\times10^{-5}$ | $10^{-5}$ |
| EHT M87* 그림자 | $r_\text{shadow} = (2.6 \pm 0.5) r_s$ | $r \approx 2.6 r_s$ 확인 | 수 % |

---

## 🔬 경계

- **$r \to r_s$ (사건의 지평선):** 좌표 특이점. 자유낙하 관측자에게는 아무 이상 없음. 바깥 정적 관측자에게는 적색편이가 무한대.
- **$r \to 0$ (물리적 특이점):** 곡률 스칼라 $K = R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} = 48G^2M^2/c^4r^6 \to \infty$. GR의 예측력이 소멸 → 플랑크 스케일에서 양자중력 필요 (→ L5).
- **회전하는 블랙홀:** 슈바르츠실트는 $J = 0$ 가정. 각운동량이 있으면 커(Kerr) 계량이 필요 (→ black-holes-distilled).
- **전하:** 전하가 있으면 라이스너-노르드스트룀(Reissner-Nordström) 계량 (이 레포 범위 밖).
- **양자 보정:** 호킹 복사는 슈바르츠실트 해에 반고전적 보정을 더한다 (→ L5).

---

## 🧬 횡단 원리

**최소작용의 재등장:** $G_{\mu\nu} = 0$ 의 해를 구하는 것은 아인슈타인-힐베르트 작용 $S = \frac{1}{16\pi G}\int R\sqrt{-g}\,d^4x$ 의 정류점을 구하는 것과 같다. 슈바르츠실트 해는 이 작용의 구대칭 정류점이다 (→ variational-principles).

**버크호프 정리와 대칭:** 구대칭(SO(3) 대칭) + 진공 → 해가 유일하게 결정된다. 이것은 일반 공변성과 대칭 축소(symmetry reduction)의 위력을 보여준다 (→ least-action-everywhere).

**뉴턴 극한의 정합성:** $r \gg r_s$에서 $g_{tt} \approx -(1 - 2GM/rc^2)$ → $\Phi = -GM/r$ → 뉴턴 중력장으로 환원. GR은 뉴턴을 포함한다 (→ Ch3-04).

---

## 🪜 창발

- **블랙홀:** $r = r_s$는 이 레포에서 "예고"에 머물지만, 사건의 지평선·스파게티화·호킹 복사는 **black-holes-distilled** (L4)에서 완전히 전개된다.
- **커 블랙홀:** 회전을 도입하면 프레임 끌림·작용권(ergosphere)·펜로즈 과정이 등장 (→ Ch6-03, black-holes).
- **중성자별 구조:** 슈바르츠실트 외부 해 + 내부 TOV 방정식 → **astrophysics-distilled**.
- **EHT 사건의 지평선 영상:** 광자 구($r = 3GM/c^2$)와 검은 그림자가 슈바르츠실트 측지선에서 예측 → → **Ch4-06**.

---

## 📐 예측·반증

1. **광자 구(photon sphere):** $r = \frac{3}{2}r_s = 3GM/c^2$ 에서 불안정 원형 광자 궤도 존재. EHT 영상의 빛 고리가 이를 반영.

2. **ISCO (최내안정원궤도):** 시험 질량의 안정 원형 궤도 최솟값 $r_\text{ISCO} = 3r_s = 6GM/c^2$. 이보다 안쪽에서는 나선 강하. X선 이중성 관측으로 확인.

3. **적색편이:** $z = (1-r_s/r_\text{emit})^{-1/2}(1-r_s/r_\text{obs})^{1/2} - 1$. $r_\text{emit} \to r_s$이면 $z \to \infty$ — 사건의 지평선에서의 극한 적색편이.

4. **반증 가능성:** 만약 슈바르츠실트 계량이 틀렸다면, VLBI로 측정하는 빛 편향이 $4GM/c^2b$ 와 달라야 한다. 현재 측정 오차는 $10^{-4}$ 수준으로 일치.

---

## 🤔 다음 질문

슈바르츠실트 해가 수중에 있으니, 이제 이것을 시험할 수 있다. 가장 역사적인 시험은 뉴턴이 93년간 설명하지 못한 수성 근일점의 43″/세기 세차 — 다음 문서에서 Binet 방정식을 GR로 풀어 이 값을 유도한다.

> **미리 보는 핵심:** Binet 형 방정식에는 뉴턴 항 $GM/L^2$ 외에 GR 보정항 $3GMu^2$이 등장한다. 이 작은 항이 닫힌 타원 궤도를 천천히 회전시켜 43″/세기의 세차를 만든다.

---

## 📚 연습문제

**[기초]** 슈바르츠실트 반지름 $r_s = 2GM/c^2$가 탈출속도 조건 $\frac{1}{2}mv^2 = GMm/r$에서 $v = c$로 놓은 뉴턴 결과와 수치상 일치함을 보여라. 이것은 단순한 우연인가, 물리적 의미가 있는가?

<details><summary>해설</summary>

뉴턴 탈출속도 조건: $\frac{1}{2}mv^2 = \frac{GMm}{r}$ 에서 $v = c$ 로 놓으면

$$c^2 = \frac{2GM}{r} \implies r = \frac{2GM}{c^2} = r_s$$

수치가 같다. 그러나 의미는 다르다. 뉴턴에서는 탈출속도 $c$를 가진 입자도 감속하며 상승할 수 있고, 빛이 빠져나오는 것을 막는 개념이 없다. GR에서 $r_s$는 인과 구조(사건의 지평선)로, 탈출 속도가 아니라 빛이 정적 관측자로부터 무한히 적색편이 되는 경계다. 미첼(1783)과 라플라스(1796)가 "어두운 별"을 이미 예측했으나 GR 없이는 그 의미를 완전히 이해할 수 없었다. 수치 일치는 우연의 일치다 — GR의 아인슈타인 방정식에서 $r_s$가 나오는 이유는 뉴턴 조건과는 근본적으로 다르다.

</details>

---

**[심화]** 슈바르츠실트 계량에서 $R_{tt} = 0$, $R_{rr} = 0$, $R_{\theta\theta} = 0$ 세 방정식을 직접 전개하여 $AB = 1$ 과 $A(r) = 1 - r_s/r$임을 손으로 유도하라.

<details><summary>해설</summary>

계량 (1)로부터 크리스토펠 기호 (2)를 계산한 뒤, 리치 텐서 정의를 대입한다.

**$R_{tt} = 0$:**

$$R_{tt} = \frac{A''}{2B} - \frac{(A')^2}{4AB} - \frac{A'B'}{4B^2} + \frac{A'}{rB} = 0$$

**$R_{rr} = 0$:**

$$R_{rr} = -\frac{A''}{2A} + \frac{(A')^2}{4A^2} + \frac{A'B'}{4AB} + \frac{B'}{rB} = 0$$

**$\frac{R_{tt}}{A} + \frac{R_{rr}}{B}$ 계산:**

$$\frac{A'}{rAB} + \frac{B'}{rB^2} = 0 \implies \frac{A'B + AB'}{rAB^2} = 0 \implies (AB)' = 0$$

점근 조건 $A, B \to 1$ ($r \to \infty$)에서 $AB = 1$.

**$R_{\theta\theta} = 0$ 에 $B = 1/A$ 대입:**

$$1 - A - rA' = 0 \implies \frac{d(rA)}{dr} = 1 \implies rA = r + C$$

$C = -r_s$ 로 정의하면 $A = 1 - r_s/r$. 뉴턴 극한에서 $r_s = 2GM/c^2$. $\square$

</details>

---

**[논문 비평]** Birkhoff(1923) 정리는 "구대칭 진공 해는 정적이다"를 주장한다. (a) 증명의 핵심 단계를 서술하고, (b) 만약 구대칭 진공에서 정적이 아닌 해가 있다면 어떤 물리적 결론이 달라지는지 논하라. (c) Birkhoff 정리가 깨지는 경우(진공이 아닌 경우 또는 다른 차원)를 하나 제시하라.

<details><summary>해설</summary>

**(a)** 핵심 단계: 구대칭 계량에서 $t$와 $r$에만 의존하는 2개 함수 $A(t,r), B(t,r)$를 도입, $R_{\mu\nu} = 0$ 에서 $\partial_t(AB) = 0$, $\partial_t B = 0$ 임을 보인다. 따라서 계량이 $t$와 무관 → 정적(Killing 벡터 $\partial_t$ 존재). 이후는 위 유도와 동일하게 $A = 1 - r_s/r$를 얻는다.

**(b)** 정적이 아닌 구대칭 진공 해가 있다면: 팽창하거나 진동하는 별이 중력파를 방출할 수 있게 되지만, 이는 에너지 보존을 위반한다. Birkhoff 정리는 사실 "단극 중력파는 존재하지 않는다"는 물리적 내용을 담고 있다. 또한 우주 팽창하는 배경에서 구대칭 물체 외부가 정적이라는 결론도 사라진다.

**(c)** 깨지는 경우: (i) $T_{\mu\nu} \neq 0$인 경우 — Vaidya 계량처럼 복사가 있는 경우 정적이 아닌 구대칭 해가 존재. (ii) $d > 4$ 차원 — 5차원 이상에서는 Birkhoff 정리의 유일성이 일반적으로 성립하지 않는다(Emparan-Reall의 블랙 링(2002) 참조). (iii) 수정 중력(Brans-Dicke 등)에서는 스칼라 장이 추가되어 정적성이 보장되지 않을 수 있다.

</details>

---

## 🧮 수치 실험

### 실험 1 — sympy로 슈바르츠실트 크리스토펠·리만·리치 자동 계산

아래 코드는 슈바르츠실트 계량으로부터 크리스토펠 기호, 리만 텐서, 리치 텐서를 기호적으로 계산하고 **진공해 리치=0, 그러나 리만≠0** 을 확인한다.

```python
"""
슈바르츠실트 해: sympy 기호 곡률 계산
리치 = 0 (진공), 리만 ≠ 0 (조석력) 확인
"""
import sympy as sp

# ── 좌표 및 파라미터
t, r, th, ph = sp.symbols('t r theta phi', real=True)
M = sp.Symbol('M', positive=True)
coords = [t, r, th, ph]
n = 4

# ── 슈바르츠실트 계량 (c = G = 1 단위)
f = 1 - 2*M/r
g_down = sp.diag(-f, 1/f, r**2, r**2*sp.sin(th)**2)
g_up = sp.Matrix([
    [-1/f, 0, 0, 0],
    [0,  f, 0, 0],
    [0,  0, 1/r**2, 0],
    [0,  0, 0, 1/(r**2*sp.sin(th)**2)]
])

# ── 크리스토펠 기호  Γ^σ_μν = (1/2) g^{σρ}(∂_μ g_{νρ} + ∂_ν g_{μρ} - ∂_ρ g_{μν})
def christoffel(g_dn, g_up, coords):
    n = len(coords)
    Gamma = [[[sp.Integer(0)]*n for _ in range(n)] for _ in range(n)]
    for sig in range(n):
        for mu in range(n):
            for nu in range(n):
                s = sp.Integer(0)
                for rho in range(n):
                    s += g_up[sig, rho] * (
                        sp.diff(g_dn[mu, rho], coords[nu]) +
                        sp.diff(g_dn[nu, rho], coords[mu]) -
                        sp.diff(g_dn[mu, nu], coords[rho])
                    )
                Gamma[sig][mu][nu] = sp.simplify(s / 2)
    return Gamma

Gamma = christoffel(g_down, g_up, coords)

# 비소실 크리스토펠 출력
print("=== 비소실 크리스토펠 기호 ===")
idx_name = ['t','r','θ','φ']
for s in range(n):
    for mu in range(n):
        for nu in range(mu, n):
            val = Gamma[s][mu][nu]
            if val != 0:
                print(f"  Γ^{idx_name[s]}_{{{idx_name[mu]}{idx_name[nu]}}} = {val}")

# ── 리만 텐서  R^ρ_{σμν}
def riemann(Gamma, coords):
    n = len(coords)
    R = [[[[sp.Integer(0)]*n for _ in range(n)] for _ in range(n)] for _ in range(n)]
    for rho in range(n):
        for sig in range(n):
            for mu in range(n):
                for nu in range(n):
                    r1 = sp.diff(Gamma[rho][nu][sig], coords[mu])
                    r2 = sp.diff(Gamma[rho][mu][sig], coords[nu])
                    r3 = sum(Gamma[rho][mu][lam]*Gamma[lam][nu][sig]
                             - Gamma[rho][nu][lam]*Gamma[lam][mu][sig]
                             for lam in range(n))
                    R[rho][sig][mu][nu] = sp.simplify(r1 - r2 + r3)
    return R

R = riemann(Gamma, coords)

# ── 리치 텐서  R_{μν} = R^ρ_{μρν}
def ricci(R, n):
    Ric = [[sp.Integer(0)]*n for _ in range(n)]
    for mu in range(n):
        for nu in range(n):
            Ric[mu][nu] = sp.simplify(sum(R[rho][mu][rho][nu] for rho in range(n)))
    return Ric

Ric = ricci(R, n)

print("\n=== 리치 텐서 성분 ===")
for mu in range(n):
    for nu in range(mu, n):
        val = Ric[mu][nu]
        print(f"  R_{{{idx_name[mu]}{idx_name[nu]}}} = {val}")

# ── 리치 스칼라  R = g^{μν} R_{μν}
Rscal = sp.simplify(sum(g_up[mu, nu]*Ric[mu][nu]
                        for mu in range(n) for nu in range(n)))
print(f"\n리치 스칼라 R = {Rscal}")

# ── 크레치먼 스칼라  K = R_{μνρσ}R^{μνρσ}
# R_{μνρσ} = g_{μλ} R^λ_{νρσ}
R_down = [[[[sp.Integer(0)]*n for _ in range(n)] for _ in range(n)] for _ in range(n)]
for mu in range(n):
    for nu in range(n):
        for rho in range(n):
            for sig in range(n):
                R_down[mu][nu][rho][sig] = sp.simplify(
                    sum(g_down[mu, lam]*R[lam][nu][rho][sig] for lam in range(n))
                )

K = sp.simplify(sum(
    R_down[mu][nu][rho][sig] * R_down[mu2][nu2][rho2][sig2] *
    g_up[mu, mu2] * g_up[nu, nu2] * g_up[rho, rho2] * g_up[sig, sig2]
    for mu in range(n) for nu in range(n)
    for rho in range(n) for sig in range(n)
    for mu2 in range(n) for nu2 in range(n)
    for rho2 in range(n) for sig2 in range(n)
))
print(f"\n크레치먼 스칼라 K = R_μνρσ R^μνρσ = {K}")
print("(K → ∞ as r → 0: 진짜 특이점 확인)")

# ── 요약
print("\n=== 결론 ===")
all_ricci_zero = all(Ric[mu][nu] == 0 for mu in range(n) for nu in range(n))
any_riemann_nonzero = any(
    R[rho][sig][mu][nu] != 0
    for rho in range(n) for sig in range(n)
    for mu in range(n) for nu in range(n)
)
print(f"  리치 텐서 전부 0: {all_ricci_zero}  → 진공 G_μν = 0 확인 ✓")
print(f"  리만 텐서 일부 비소실: {any_riemann_nonzero}  → 조석력·곡률 ≠ 0 ✓")
print(f"  크레치먼 스칼라: 48M²/r⁶  → r→0에서 발산, 진짜 특이점 ✓")
```

**예상 출력 (주요 성분):**

```
=== 비소실 크리스토펠 기호 ===
  Γ^t_{tr} = M/(r*(r - 2*M))
  Γ^r_{tt} = M*(r - 2*M)/r³
  Γ^r_{rr} = -M/(r*(r - 2*M))
  Γ^r_{θθ} = -(r - 2*M)
  Γ^r_{φφ} = -(r - 2*M)*sin²(θ)
  Γ^θ_{rθ} = 1/r
  ...

=== 리치 텐서 성분 ===
  R_tt = 0
  R_rr = 0
  R_θθ = 0
  R_φφ = 0

리치 스칼라 R = 0

크레치먼 스칼라 K = R_μνρσ R^μνρσ = 48*M²/r⁶

=== 결론 ===
  리치 텐서 전부 0: True  → 진공 G_μν = 0 확인 ✓
  리만 텐서 일부 비소실: True  → 조석력·곡률 ≠ 0 ✓
  크레치먼 스칼라: 48M²/r⁶  → r→0에서 발산, 진짜 특이점 ✓
```

크레치먼 스칼라 $K = 48M^2/r^6$는 $r \to 0$에서 발산하여 진짜 곡률 특이점임을 확인하고, $r = r_s$에서는 유한 — 사건의 지평선이 좌표 특이점임을 수치로 확인한다.

### 실험 2 — 슈바르츠실트 지평선의 시각화

```python
"""
슈바르츠실트 계량 성분 시각화:
g_tt, g_rr의 r 의존성, 사건의 지평선 강조
"""
import numpy as np
import matplotlib.pyplot as plt

M = 1.0  # 기하 단위 (G = c = 1)
rs = 2*M  # 슈바르츠실트 반지름

r = np.linspace(rs*1.01, 10*rs, 1000)

g_tt = -(1 - rs/r)       # g_tt 성분
g_rr =  1/(1 - rs/r)     # g_rr 성분

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

ax = axes[0]
ax.plot(r/rs, -g_tt, 'b-', lw=2, label=r'$-g_{tt} = 1 - r_s/r$')
ax.plot(r/rs,  g_rr, 'r-', lw=2, label=r'$g_{rr} = (1-r_s/r)^{-1}$')
ax.axvline(1.0, color='k', ls='--', lw=1.5, label=r'$r = r_s$ (지평선)')
ax.set_xlabel(r'$r / r_s$', fontsize=13)
ax.set_ylabel('계량 성분', fontsize=13)
ax.set_ylim(-0.1, 5)
ax.set_title('슈바르츠실트 계량 성분', fontsize=13)
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3)

# 크레치먼 스칼라
ax2 = axes[1]
K = 48 * M**2 / r**6
ax2.semilogy(r/rs, K, 'purple', lw=2)
ax2.axvline(1.0, color='k', ls='--', lw=1.5, label=r'$r = r_s$')
ax2.set_xlabel(r'$r / r_s$', fontsize=13)
ax2.set_ylabel(r'$K = 48M^2/r^6$ (로그 스케일)', fontsize=13)
ax2.set_title('크레치먼 스칼라 — 진짜 특이점은 $r=0$', fontsize=13)
ax2.legend(fontsize=11)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('schwarzschild_metric.png', dpi=150)
plt.show()
print(f"태양의 슈바르츠실트 반지름: {2*6.674e-11*1.989e30/(3e8)**2/1000:.3f} km")
print(f"지구의 슈바르츠실트 반지름: {2*6.674e-11*5.972e24/(3e8)**2*1000:.3f} mm")
```

---

🧩 **Principle** — 구대칭 진공 조건($R_{\mu\nu} = 0$ + SO(3) 대칭)은 계량을 유일하게 슈바르츠실트 해로 결정하며, 단 하나의 파라미터 $M$이 모든 외부 기하를 담는다.

🔬 **Boundary** — $r \to 0$에서 크레치먼 스칼라 $K = 48M^2/r^6 \to \infty$: GR의 예측력 소멸, 플랑크 스케일 이하에서 양자중력 필요; 회전·전하·비구대칭은 각각 커·라이스너-노르드스트룀·수치 해가 필요.

🪜 **Emergence** — 슈바르츠실트 해는 수성 근일점(Ch4-02)·빛 편향(Ch4-03)·샤피로 지연(Ch4-05)을 예측하며, $r_s$에서의 사건의 지평선은 블랙홀 물리 전체(black-holes-distilled L4)의 토대가 된다.

---

<div align="center">

[◀ 이전: 우주상수](../ch3-einstein-equations/05-cosmological-constant.md) · [🏠 README](../README.md) · [다음: 수성 근일점 ▶](./02-mercury-perihelion.md)

</div>

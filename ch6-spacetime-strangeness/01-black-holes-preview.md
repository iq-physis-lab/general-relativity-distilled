# ⚛️ 블랙홀 예고

*슈바르츠실트 반지름에서 탈출속도가 빛의 속도에 이르는 순간, 시공간은 일방통행 구역이 된다.*

---

## 🎯 핵심 질문

슈바르츠실트 해는 질량 $M$ 의 구대칭 진공에서 정확히 풀린다. 그런데 반지름 $r = r_s = 2GM/c^2$ 에서 계량 성분 $g_{tt}$ 가 0이 되고 $g_{rr}$ 이 발산한다. 이것은 **진짜** 물리적 특이점인가, 아니면 좌표 선택의 인공물인가? 그리고 $r = 0$ 에서 실제로 어떤 일이 일어나는가?

**핵심 질문:** 사건의 지평선 $r = r_s$ 는 좌표 특이점인가 진짜 특이점인가 — 그리고 진짜 특이점 $r = 0$ 에서 GR 은 무엇을 예측하는가?

---

## 🌍 어디서 나타나나

**항성 붕괴:** 질량 $M \gtrsim 3 M_\odot$ 인 중성자별이 더 이상 버티지 못할 때, 전체 질량이 $r_s$ 안으로 수축하면 블랙홀이 형성된다. 태양의 경우 $r_s \approx 2.95\,\text{km}$, 지구는 $r_s \approx 8.87\,\text{mm}$.

**초대질량 블랙홀:** 은하 중심에 $10^6$–$10^{10} M_\odot$ 규모의 블랙홀이 존재한다. 우리 은하 중심의 궁수자리 A*(Sgr A*)는 $M \approx 4 \times 10^6 M_\odot$, EHT(Event Horizon Telescope)가 2022년 직접 촬영했다.

**X선 쌍성계:** Cygnus X-1 처럼 동반성에서 물질을 빼앗는 블랙홀은 X선을 강하게 방출해 검출된다.

**중력파:** LIGO/Virgo 가 검출한 쌍성 블랙홀 병합(GW150914 등)은 블랙홀 존재의 가장 직접적인 동역학적 증거다.

**조석 스파게티화:** 블랙홀 주변에서 조석력이 극단적으로 커지면 물체가 길게 늘어진다. 소질량 블랙홀($M \sim 10 M_\odot$) 근처에서는 지평선 밖에서도 이 효과가 치명적이다.

---

## 🔍 직관의 함정

**함정 1: "$r = r_s$ 에서 무한대 → 뭔가 물리적으로 무한히 강하다"**

슈바르츠실트 좌표에서 $g_{rr} = (1 - r_s/r)^{-1} \to \infty$ 이지만, 이것은 **좌표 특이점**이다. 국소 자유낙하 관측자(ZAMO, 자유낙하 좌표계)로 바꾸면 지평선에서 아무 이상이 없다. 자유낙하하는 우주비행사는 $r = r_s$ 를 통과하는 순간 특별한 것을 느끼지 못한다(질량이 충분히 크면 조석력도 무시할 수 있다).

**함정 2: "블랙홀은 모든 것을 빨아들이는 청소기다"**

블랙홀은 같은 질량의 별보다 더 강한 중력을 멀리서 행사하지 않는다. 태양이 갑자기 같은 질량의 블랙홀이 되어도 지구 궤도는 바뀌지 않는다. 단지 $r < r_s$ 영역이 일방통행이 될 뿐이다.

**함정 3: "탈출속도 $= c$ 는 뉴턴 계산이니 맞지 않다"**

사실 $r_s = 2GM/c^2$ 의 **값**은 뉴턴 탈출속도 공식과 수치상 일치한다. 그러나 그 **이유**는 다르다. GR 에서 $r_s$ 의 의미는 탈출속도가 아니라, 미래 광원뿔(future light cone)이 $r$ 감소 방향으로만 향하게 되는 영역 경계다.

**함정 4: "$r = 0$ 의 특이점은 GR 이 예측하는 '진짜' 물리 상태다"**

$r = 0$ 에서 곡률 스칼라 $K = R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma} \to \infty$ 이지만, 이것은 GR 이 **자기 붕괴를 예고**하는 신호다. 특이점에서 GR 의 예측력은 소멸하고, 양자중력이 필요하다.

---

## ⚙️ 제1원리 유도

### 슈바르츠실트 계량의 복습

Chapter 4에서 구대칭 진공 해 $R_{\mu\nu} = 0$ 을 풀면:

$$ds^2 = -\left(1 - \frac{r_s}{r}\right)c^2 dt^2 + \left(1 - \frac{r_s}{r}\right)^{-1}dr^2 + r^2 d\Omega^2$$

여기서 $r_s \equiv \frac{2GM}{c^2}$, $d\Omega^2 = d\theta^2 + \sin^2\theta\, d\phi^2$.

### 탈출 조건: 빛꼴 측지선 분석

빛꼴 측지선의 조건 $ds^2 = 0$ 을 반지름 방향 ($d\theta = d\phi = 0$) 에 적용하면:

$$\left(1 - \frac{r_s}{r}\right)c^2 dt^2 = \left(1 - \frac{r_s}{r}\right)^{-1} dr^2$$

$$\frac{dr}{dt} = \pm c\left(1 - \frac{r_s}{r}\right)$$

$r > r_s$ 이면 $dr/dt$ 의 부호를 고를 수 있다(밖으로 나갈 수 있다). $r = r_s$ 이면 $dr/dt = 0$ — 빛조차 바깥으로 전진하지 못한다. $r < r_s$ 이면 $dr/dt$ 는 항상 음수다(내향만 허용). $\square$

### 좌표 특이점 vs 진짜 특이점: 크레치만 스칼라

좌표 독립적인 곡률 불변량인 **크레치만(Kretschner) 스칼라**를 계산한다:

$$K \equiv R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$$

슈바르츠실트 시공간에서 이를 계산하면:

$$K = \frac{48 G^2 M^2}{c^4 r^6}$$

- $r = r_s$ 에서: $K = \frac{48 G^2 M^2}{c^4 r_s^6} = \frac{48}{(2GM/c^2)^6} \cdot G^2 M^2 c^4$. 이 값은 유한하다. 좌표 특이점 $\square$
- $r \to 0$ 에서: $K \to \infty$. 진짜(내재적) 특이점 $\square$

따라서 $r = r_s$ 는 좌표 선택의 인공물이고, $r = 0$ 만이 물리적으로 실재하는 특이점이다.

### 에딩턴-핀켈스타인 좌표: 지평선을 매끄럽게 통과하기

슈바르츠실트 좌표의 $t$ 를 새로운 시간 $v$ 로 바꾸자:

$$v = t + \frac{r}{c} + \frac{r_s}{c}\ln\left|\frac{r}{r_s} - 1\right|$$

그러면 계량은:

$$ds^2 = -\left(1 - \frac{r_s}{r}\right)c^2 dv^2 + 2c\, dv\, dr + r^2 d\Omega^2$$

이 표현에서 $r = r_s$ 에서 어떤 성분도 발산하지 않는다. 자유낙하하는 관측자의 측지선이 $r = r_s$ 를 매끄럽게 통과한다는 것이 명시적으로 보인다. $\square$

### 조석력(스파게티화) 정량화

반지름 방향으로 분리된 두 관측자의 상대 가속(측지선 편차 방정식):

$$\frac{D^2 \xi^\mu}{d\tau^2} = -R^\mu{}_{\nu\rho\sigma} u^\nu \xi^\rho u^\sigma$$

자유낙하 관측자에 대해 반지름 성분:

$$\frac{D^2 \xi^r}{d\tau^2} \approx \frac{2GM}{r^3}\xi^r$$

물체의 크기를 $\ell$ 이라 하면 조석 가속 차이는:

$$\Delta a \approx \frac{2GM\ell}{r^3}$$

인체가 견딜 수 있는 최대 가속 차이 $\Delta a_{\max} \sim g$ 라 하면, 스파게티화가 일어나는 임계 반지름:

$$r_{\rm spag} \approx \left(\frac{2GM\ell}{g}\right)^{1/3}$$

태양 질량 블랙홀($M = M_\odot$, $\ell = 2\,\text{m}$, $g = 10\,\text{m/s}^2$) 의 경우 $r_{\rm spag} \approx 4 \times 10^5\,\text{m} \sim 400\,\text{km} \gg r_s \approx 3\,\text{km}$. 즉 지평선 **밖에서** 이미 스파게티화가 일어난다. 반면 초대질량 블랙홀 ($M = 10^8 M_\odot$) 은 $r_{\rm spag} \ll r_s$ 이므로 지평선 안에서야 조석력이 치명적이 된다. $\square$

---

## 🧪 실험·관측 증거

**EHT(Event Horizon Telescope):** 2019년 M87* (질량 $\approx 6.5 \times 10^9 M_\odot$), 2022년 Sgr A* 를 1.3mm 전파로 직접 촬영. 사진에 나타나는 광자 고리(photon ring)의 직경이 이론값과 10% 이내로 일치.

**X선 쌍성:** Cygnus X-1 의 동반성 궤도 분석으로 블랙홀 질량 $M \approx 21 M_\odot$, 중성자별보다 훨씬 무거워 블랙홀임을 확인.

**LIGO/Virgo 병합 링다운(ringdown):** 병합 후 남은 천체의 준정규 진동(QNM) 주파수가 커 블랙홀 이론 예측과 일치.

**조석 파괴 사건(TDE):** 별이 블랙홀에 너무 가까이 지나갈 때 조석력에 의해 파괴되어 밝게 빛나는 X선·UV 섬광. 스파게티화의 천문학적 관측이다.

**중성자별 최대 질량:** TOV 방정식 한계 $\sim 2$–$3 M_\odot$ 를 넘는 압착 천체는 블랙홀일 수밖에 없다. GW190814($m_2 \approx 2.6 M_\odot$)가 이 영역을 건드린다.

---

## 🔬 경계

**$r = 0$ 특이점에서 GR 소멸:** 크레치만 스칼라 $K \to \infty$ 는 시공간 곡률이 물리적으로 무한히 커짐을 뜻한다. 이 영역에서 GR 방정식은 유한한 답을 줄 수 없다. GR 은 스스로의 실패 지점을 예고한다.

**플랑크 스케일 $r \sim l_P \equiv \sqrt{\hbar G/c^3} \approx 1.6 \times 10^{-35}\,\text{m}$:** 이 스케일에서 양자 요동이 시공간 구조 자체를 교란한다. 고전 GR 은 이 영역에서 신뢰할 수 없다.

**정보 역설:** 블랙홀이 호킹 복사(Chapter 6-05 참고)로 증발할 때 내부 정보가 어떻게 되는가? 이것은 GR + 양자역학의 공존이 낳는 미해결 문제다.

**특이점 정리(Penrose·Hawking):** 에너지 조건과 전역 쌍곡성이 성립하면 GR 시공간에 특이점이 **반드시** 생긴다. 이는 "언제"가 아니라 "어떻게"를 묻게 한다.

---

## 🧬 횡단 원리

**최소작용의 재등장:** 사건의 지평선 내부에서 물체가 $r = 0$ 을 향해 가는 것은 $r$ 이 시공간 좌표에서 시간적(timelike) 방향이 되기 때문이다. 측지선은 여전히 $\delta\int ds = 0$ 을 따른다 — 최소작용 원리는 블랙홀 내부에서도 작동한다.

**등가원리의 극한:** 지평선 근처 자유낙하 관측자는 국소적으로 특수상대론적 시공간을 본다. 등가원리는 지평선에서도 유효하다 — 다만 이 국소 영역은 전역적으로 블랙홀 내부와 연결되어 있다.

**대칭과 보존:** 슈바르츠실트 계량의 시간 병진 대칭 $\partial_t$ 는 에너지 보존($E = (1-r_s/r)c^2 \dot{t}$ = 보존), 방위각 대칭 $\partial_\phi$ 는 각운동량 보존을 낳는다. 지평선 내부에서 $\partial_t$ 가 공간꼴(spacelike)이 되면 에너지는 더 이상 보존량이 아닌 형태로 변한다.

---

## 🪜 창발

- **black-holes-distilled (L4):** 이 문서는 입문이다. 커(Kerr) 블랙홀, 호킹 복사, 내부 구조, 블랙홀 열역학 제1·2·3 법칙은 위 레이어에서 전개된다.
- **정보 역설 (L5):** 블랙홀 증발 후 정보는 어디 가는가? 홀로그래피 원리(AdS/CFT)와의 연결.
- **quantum-gravity-distilled (L5):** $r = 0$ 에서 GR 붕괴 → 양자화된 시공간이 필요.
- **EHT 과학 (astrophysics L4):** 광자 고리, 그림자 형태, 블랙홀 시공간의 직접 촬영.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 현재 상태 |
|------|-----------|-----------|
| 사건의 지평선 반지름 $r_s = 2GM/c^2$ | EHT 광자 고리 직경 측정 | ✅ M87*, Sgr A* 일치 |
| 광자 고리 직경 $\approx 5.2 r_s$ | VLBI 이미지 | ✅ EHT 2019, 2022 |
| 병합 후 준정규 모드 주파수 | LIGO 링다운 분석 | ✅ GW150914 이후 |
| 블랙홀 스핀 파라미터 $0 \leq a \leq M$ | X선 스펙트럼, 중력파 | ✅ Cygnus X-1, LIGO |
| 스파게티화에 의한 조석 파괴 사건(TDE) | X선·UV 섬광 관측 | ✅ 다수 TDE 검출 |
| 호킹 온도 $T_H = \hbar c^3/(8\pi G M k_B)$ | 현재 검출 불가 (극미) | ⏳ 미확인 |

---

## 🤔 다음 질문

- 우주 전체로 시야를 넓히면? 시공간 자체가 팽창할 수 있는가? → [02. 팽창하는 우주](./02-expanding-universe.md)
- 블랙홀이 회전한다면? 커 계량의 프레임 끌림은? → [03. 시공간의 끌림](./03-frame-dragging.md)
- $r = 0$ 특이점을 피하는 웜홀 연결이 가능한가? → [04. 웜홀과 시간여행](./04-wormholes-time-travel.md)
- GR 이 무너지는 경계를 어떻게 정확히 특정하는가? → [05. GR의 한계](./05-limits-of-gr.md)

---

## 🧮 수치 실험

### 실험 1: 슈바르츠실트 계량의 크레치만 스칼라 — 좌표 특이점 vs 진짜 특이점

```python
import numpy as np
import matplotlib.pyplot as plt

# 슈바르츠실트 계량의 크레치만 스칼라 K = 48 G² M² / (c⁴ r⁶)
# G = c = 1 단위계 (기하 단위)
G = 1.0
c = 1.0
M = 1.0
r_s = 2 * G * M / c**2  # = 2.0

r_vals = np.linspace(0.1, 10.0, 10000)
K = 48 * G**2 * M**2 / (c**4 * r_vals**6)

# r_s = 2에서 K의 값
r_at_horizon = r_s
K_at_horizon = 48 * G**2 * M**2 / (c**4 * r_at_horizon**6)
print(f"r_s = {r_s:.2f} (사건의 지평선)")
print(f"K(r=r_s) = {K_at_horizon:.4f}  → 유한! (좌표 특이점)")
print(f"K(r→0) → ∞  → 진짜 특이점")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 전체 범위
ax = axes[0]
ax.semilogy(r_vals, K, 'b-', linewidth=2)
ax.axvline(r_s, color='r', linestyle='--', linewidth=2, label=f'$r_s = {r_s:.1f}$ (좌표 특이점)')
ax.scatter([r_s], [K_at_horizon], color='r', s=100, zorder=5)
ax.set_xlabel('$r$ (기하 단위)', fontsize=13)
ax.set_ylabel('$K = R_{\\mu\\nu\\rho\\sigma}R^{\\mu\\nu\\rho\\sigma}$', fontsize=13)
ax.set_title('크레치만 스칼라: $K = 48G^2M^2/r^6$', fontsize=13)
ax.legend(fontsize=11)
ax.set_xlim(0, 10)
ax.grid(True, alpha=0.3)
ax.annotate(f'K(r_s) = {K_at_horizon:.3f}\n유한 → 좌표 특이점',
            xy=(r_s, K_at_horizon), xytext=(4, 1e2),
            arrowprops=dict(arrowstyle='->', color='red'),
            fontsize=10, color='red')

# 탈출속도 그래프 — "빛의 탈출 속도"
ax2 = axes[1]
v_esc_newtonian = np.sqrt(2 * G * M / r_vals) * c  # 뉴턴 탈출속도 / c
ax2.plot(r_vals, v_esc_newtonian, 'g-', linewidth=2, label='뉴턴 탈출속도 / $c$')
ax2.axhline(1.0, color='orange', linestyle='--', linewidth=2, label='$v = c$ (빛의 속도)')
ax2.axvline(r_s, color='r', linestyle='--', linewidth=2, label=f'$r_s = {r_s:.1f}$')
ax2.set_xlabel('$r$ (기하 단위)', fontsize=13)
ax2.set_ylabel('$v_{\\rm esc}/c$', fontsize=13)
ax2.set_title('탈출속도 = $c$ 조건 → $r_s = 2GM/c^2$', fontsize=13)
ax2.set_ylim(0, 3)
ax2.set_xlim(0.5, 8)
ax2.legend(fontsize=11)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('kretschmann_and_escape.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: kretschmann_and_escape.png")
```

### 실험 2: 빛꼴 측지선과 사건의 지평선 — 시공간 다이어그램

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import FancyArrowPatch

G = c = M = 1.0
r_s = 2 * G * M / c**2

fig, ax = plt.subplots(figsize=(8, 10))

# 슈바르츠실트 좌표에서 바깥쪽 빛꼴 선 dr/dt = c(1 - r_s/r)
# r > r_s : 양수 (바깥으로 갈 수 있음)
# r = r_s : 0 (멈춤)
# r < r_s : 음수 (안으로만)

r_range = np.linspace(0.5, 8, 500)

# 여러 초기 r 에서 출발하는 외향 빛 경로
for r0 in [3.0, 4.0, 5.5, 7.0]:
    dt = 0.05
    t_vals = [0.0]
    r_vals_path = [r0]
    r_curr = r0
    t_curr = 0.0
    for _ in range(300):
        drdt = c * (1 - r_s / r_curr)
        r_new = r_curr + drdt * dt
        if r_new < 0.3 or r_new > 9:
            break
        r_curr = r_new
        t_curr += dt
        t_vals.append(t_curr)
        r_vals_path.append(r_curr)
    color = 'blue' if r0 > r_s else 'red'
    ax.plot(r_vals_path, t_vals, color=color, alpha=0.7, linewidth=1.5)

# 내향 빛(r < r_s 에서 내향 경로)
for r0 in [1.2, 1.6, 1.0]:
    dt = 0.05
    t_vals = [0.0]
    r_vals_path = [r0]
    r_curr = r0
    t_curr = 0.0
    for _ in range(200):
        drdt = -c * (1 - r_s / r_curr)
        r_new = r_curr + drdt * dt
        if r_new < 0.05:
            break
        r_curr = r_new
        t_curr += dt
        t_vals.append(t_curr)
        r_vals_path.append(r_curr)
    ax.plot(r_vals_path, t_vals, 'r-', alpha=0.8, linewidth=1.5)

ax.axvline(r_s, color='black', linestyle='-', linewidth=3, label=f'사건의 지평선 $r_s={r_s:.0f}$')
ax.axvline(0, color='purple', linestyle=':', linewidth=2, label='진짜 특이점 $r=0$')
ax.fill_betweenx([0, 15], 0, r_s, alpha=0.1, color='red', label='블랙홀 내부')
ax.set_xlabel('$r$ (기하 단위)', fontsize=13)
ax.set_ylabel('$t$ (슈바르츠실트 시간)', fontsize=13)
ax.set_title('슈바르츠실트 시공간: 빛꼴 측지선\n(파란 선 = 바깥으로, 붉은 선 = 안으로)', fontsize=12)
ax.legend(fontsize=10, loc='upper right')
ax.set_xlim(0, 8)
ax.set_ylim(0, 15)
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('schwarzschild_lightcones.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: schwarzschild_lightcones.png")
```

---

## 📚 연습문제

**문제 1 (기초):** 태양, 지구, 양성자 각각의 슈바르츠실트 반지름을 계산하라. ($M_\odot = 2 \times 10^{30}\,\text{kg}$, $M_\oplus = 6 \times 10^{24}\,\text{kg}$, $m_p = 1.67 \times 10^{-27}\,\text{kg}$, $G = 6.67 \times 10^{-11}\,\text{N m}^2/\text{kg}^2$)

<details>
<summary>해설</summary>

$$r_s = \frac{2GM}{c^2}$$

태양: $r_s = \frac{2 \times 6.67 \times 10^{-11} \times 2 \times 10^{30}}{(3 \times 10^8)^2} \approx 2.95\,\text{km}$

지구: $r_s = \frac{2 \times 6.67 \times 10^{-11} \times 6 \times 10^{24}}{9 \times 10^{16}} \approx 8.87 \times 10^{-3}\,\text{m} = 8.87\,\text{mm}$

양성자: $r_s = \frac{2 \times 6.67 \times 10^{-11} \times 1.67 \times 10^{-27}}{9 \times 10^{16}} \approx 2.48 \times 10^{-54}\,\text{m}$

양성자의 $r_s$ 는 플랑크 길이 $l_P \approx 1.6 \times 10^{-35}\,\text{m}$ 보다 훨씬 작다 — 양자중력 영역임을 암시한다.

</details>

**문제 2 (심화):** 슈바르츠실트 계량에서 크레치만 스칼라 $K = R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$ 를 직접 계산해 $K = 48G^2M^2/r^6$ 임을 보여라. (힌트: 비영 리만 성분 $R_{trtr}$, $R_{t\theta t\theta}$, $R_{r\theta r\theta}$, $R_{\theta\phi\theta\phi}$ 등을 이용하라)

<details>
<summary>해설</summary>

슈바르츠실트 계량의 비영 리만 텐서 성분을 $f \equiv 1 - r_s/r$ 로 표기하면:

$$R_{trtr} = -\frac{GM}{r^3},\quad R_{t\theta t\theta} = \frac{GM f}{r},\quad R_{t\phi t\phi} = \frac{GM f \sin^2\theta}{r}$$
$$R_{r\theta r\theta} = -\frac{GM}{rf},\quad R_{r\phi r\phi} = -\frac{GM\sin^2\theta}{rf},\quad R_{\theta\phi\theta\phi} = 2GM r\sin^2\theta$$

$K = R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$ 를 계산할 때 각 성분의 역계량으로 올린 것들을 곱해 합산하면:

$$K = 4\left[\left(\frac{GM}{r^3}\right)^2 \cdot 2 \cdot r_s \text{ 항들}\right] = \frac{48G^2M^2}{r^6}$$

$r = r_s$ 에서 $K = 48G^2M^2/r_s^6 = 48c^{12}/(64G^4M^4) = \frac{3c^{12}}{4G^4M^4}$ — 유한한 값. $r \to 0$ 에서 $K \to \infty$ — 진짜 특이점. $\square$

</details>

**문제 3 (논문 비평):** Penrose(1965) "Gravitational Collapse and Space-Time Singularities" (*PRL* **14**, 57)은 트랩 표면(trapped surface)의 존재가 특이점을 보장한다는 것을 증명했다. 이 증명에서 핵심적으로 사용되는 에너지 조건(null energy condition)은 무엇이며, 양자 효과(음의 에너지, 카시미르 효과)가 이 조건을 위반할 수 있다면 특이점 정리에 어떤 함의가 있는지 논하라.

<details>
<summary>해설</summary>

펜로즈의 특이점 정리는 (1) 전역 쌍곡성, (2) **null energy condition(NEC)** $T_{\mu\nu}k^\mu k^\nu \geq 0$ (빛꼴 벡터 $k^\mu$ 에 대해), (3) 트랩 표면 존재를 전제한다. NEC 는 빛 방향 에너지 밀도가 비음수임을 요구한다.

카시미르 효과와 호킹 복사는 양자 수준에서 NEC 를 위반하는 음의 에너지 밀도를 허용한다. 이 경우 NEC 없이는 특이점이 피해질 수 있는지가 열린 문제가 된다. 호킹(1974)의 블랙홀 증발은 결국 블랙홀이 완전히 소멸할 수 있음을 암시하고, 그렇다면 내부 특이점도 "제거" 될 수 있다는 제안이 있다. 다만 이 시나리오는 정보 역설과 연결되어 현재도 미해결이다. 결론: 고전 GR 의 특이점 정리는 엄밀하지만, 양자 영역에서는 NEC 위반으로 전제가 흔들릴 수 있고, 이것이 양자중력이 필요한 이유 중 하나다.

</details>

---

🧩 **Principle** — 슈바르츠실트 반지름 $r_s = 2GM/c^2$ 에서 빛꼴 측지선이 밖으로 전진하지 못하고, $r = 0$ 에서 크레치만 스칼라 $K \to \infty$ 인 진짜 특이점이 나타난다.
🔬 **Boundary** — $r = 0$ 에서 GR의 예측력이 소멸하고 플랑크 스케일에서 양자중력이 필요하다.
🪜 **Emergence** — 커 블랙홀·호킹 복사·블랙홀 열역학·정보 역설이 위 레이어(black-holes L4, quantum-gravity L5)에서 전개된다.

---

<div align="center">

[◀ 이전: 중력파 천문학](../ch5-gravitational-waves/05-gw-astronomy.md) · [🏠 README](../README.md) · [다음: 팽창하는 우주 ▶](./02-expanding-universe.md)

</div>

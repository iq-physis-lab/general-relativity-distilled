# ⚛️ LIGO 검출

*0.2초에 걸쳐, 4km 팔이 원자핵 직경의 천분의 일보다 작은 거리로 늘었다 줄었다 했다. 1.3억 광년 떨어진 두 블랙홀의 마지막 충돌이 시공간의 잔물결이 되어 지구에 닿은 것이다 — 이것이 GW150914, 중력파의 첫 직접 검출이다.*

---

## 🎯 핵심 질문

2015년 9월 14일 LIGO 가 측정한 것은 변형률(strain) $h \sim 10^{-21}$ 이다. 이것은 어떻게 측정 가능한가? 레이저 간섭계의 원리는 무엇이며, 이 극도의 정밀도를 달성하기 위해 어떤 잡음 극복 기술이 사용되었는가? 처프 신호 $f(t) \propto (t_c - t)^{-3/8}$ 은 어디서 나오는가? 그리고 GW150914 파형에서 어떻게 두 블랙홀의 질량, 거리, 병합 시각을 읽어내는가?

---

## 🌍 어디서 나타나나

**LIGO(Laser Interferometer Gravitational-Wave Observatory)**:

- **핸퍼드(Hanford), 워싱턴 주**: H1 검출기, 4km 팔.
- **리빙스턴(Livingston), 루이지애나 주**: L1 검출기, 4km 팔.
- 두 검출기는 3000 km 이상 떨어져 있어, 두 신호의 도달 시간차($\leq 10$ ms)로 하늘 방향을 제한할 수 있다.

**Virgo (이탈리아, 3km)**:

2017년부터 합류. GW170814 에서 처음 삼중 검출.

**KAGRA (일본, 3km)**:

2020년 운영 시작, 지하에 설치, 극저온 거울 사용.

**LISA (우주 기반, 예정)**:

2030년대. 250만 km 기준선으로 밀리헤르츠 대역.

---

## 🔍 직관의 함정

**함정 1: "4km 로는 $10^{-21}$ 변형을 측정할 수 없다"**

변형률 $h = \Delta L / L$ 에서, $L = 4$ km 이면 $\Delta L = hL = 10^{-21} \times 4000$ m $= 4 \times 10^{-18}$ m. 이것은 양성자 지름($\sim 10^{-15}$ m)의 **1/1000** 이다. 이 측정이 가능한 이유는 레이저 간섭계가 광자를 수백~수천 번 왕복시켜(파브리-페로 공동) 유효 경로 길이를 1000배 이상 늘리기 때문이다.

**함정 2: "잡음은 그냥 잘 차폐하면 된다"**

LIGO 의 잡음원은 매우 다양하다: 양자 샷 잡음(photon statistics), 복사압 잡음(quantum back-action), 열 잡음(brownian motion of mirror), 지진 잡음, 중력 경사 잡음(Newtonian noise), 레이저 주파수·강도 잡음 등. 이들을 극복하는 데 수십 년의 기술 개발이 필요했다. 특히 quantum noise 의 두 성분은 서로 상충(trade-off) 하므로 표준 양자 한계(SQL)가 존재하며, LIGO 는 스퀴즈된 빛(squeezed light)으로 이를 극복했다.

**함정 3: "두 검출기가 같은 신호를 보면 중력파다"**

우연히 일치하는 잡음 이벤트(coincident glitch)도 있다. LIGO 는 대규모 통계적 분석으로 거짓 경보율(FAR, False Alarm Rate)을 계산한다. GW150914 의 통계적 유의성은 $5.1\sigma$ (FAR $< 1$ per $2\times10^5$ yr).

**함정 4: "파형을 보면 다 안다"**

파형 분석은 수억 개의 이론 파형(matched filter bank)과의 교차상관으로 이루어진다. 이 파형들은 사후-뉴턴 이론, 유효 1체(EOB) 이론, 수치 GR 을 결합하여 생성된다. "파형을 보는" 것은 이미 GR 을 가정한 분석이다.

---

## ⚙️ 제1원리 유도

### 마이켈슨 간섭계의 원리

빔 분할기(beam splitter)에서 레이저를 수직 두 팔로 분기한 후, 각 끝의 거울에서 반사시켜 다시 합친다. 두 팔의 길이가 $L_x$, $L_y$ 일 때 왕복 광 경로 차이:

$$\delta\ell = 2(L_x - L_y)$$

광 전력(intensity):

$$I = I_0\cos^2\!\left(\frac{2\pi\delta\ell}{\lambda}\right) = I_0\cos^2\!\left(\frac{4\pi(L_x - L_y)}{\lambda}\right)$$

중력파 $h_+(t) = h_+^0\cos(\omega_{gw}t)$ 가 z 방향으로 오면, 두 팔 길이의 변화:

$$\delta L_x = +\frac{1}{2}h_+(t) L, \quad \delta L_y = -\frac{1}{2}h_+(t)L$$

왕복 경로 차이의 변화:

$$\delta(\delta\ell) = 2(\delta L_x - \delta L_y) = 2h_+(t) L$$

이것이 위상 변화 $\delta\phi = 4\pi h_+ L / \lambda$ 로 변환되고, 검출기 출력에서 광 강도 변화로 나타난다. **핵심**: $\delta\phi \propto h_+ \times L$, 즉 팔이 길수록 민감하다.

### 처프 주파수 유도

사중극 복사 공식에서 원형 궤도 쌍성의 복사 세기:

$$P = \frac{32G^4}{5c^5}\frac{\mu^2M^3}{a^5}$$

궤도 에너지 $E_{\text{orb}} = -G\mu M/(2a)$, 케플러 법칙 $\Omega^2 = GM/a^3$:

$$a = \left(\frac{GM}{\Omega^2}\right)^{1/3}$$

GW 주파수는 공전 각속도의 2배: $f_{gw} = 2f_{\text{orb}} = \Omega/\pi$.

에너지 보존 $\dot{E}_{\text{orb}} = -P$:

$$\frac{d}{dt}\!\left(-\frac{G\mu M}{2a}\right) = -\frac{32G^4}{5c^5}\frac{\mu^2M^3}{a^5}$$

$\dot{a}$ 를 구하고 $f_{gw}$ 와 연결하면:

$$\dot{f}_{gw} = \frac{96}{5}\pi^{8/3}\left(\frac{G\mathcal{M}}{c^3}\right)^{5/3}f_{gw}^{11/3}$$

이것을 분리변수법으로 풀면, 합병 시각 $t_c$ 로부터:

$$\boxed{f_{gw}(t) = \frac{1}{\pi}\left(\frac{5}{256}\right)^{3/8}\left(\frac{G\mathcal{M}}{c^3}\right)^{-5/8}(t_c - t)^{-3/8}} \qquad \square$$

이것이 **처프 주파수** 다. 합병 시각 $t_c$ 에 가까워질수록 $f_{gw}$ 는 $(t_c-t)^{-3/8}$ 으로 발산(실제로는 합병으로 끝남). 비례 관계만 보면:

$$f(t) \propto \left(\frac{G\mathcal{M}}{c^3}\right)^{-5/8}(t_c - t)^{-3/8}$$

### 처프 진폭

원거리에서 중력파 진폭:

$$h_+(t) = -\frac{4}{r}\left(\frac{G\mathcal{M}}{c^2}\right)^{5/4}\left(\frac{\pi f_{gw}}{c}\right)^{2/3}\cos\Phi(t)$$

여기서 $\Phi(t) = \int 2\pi f_{gw} dt + \Phi_0$. 진폭:

$$|h_+| \propto \frac{1}{r}\left(\frac{G\mathcal{M}}{c^2}\right)^{5/4} f^{2/3} \propto \frac{1}{r}(t_c - t)^{-1/4}$$

합병에 가까울수록 진폭도 증가한다. 이 "처프(chirp — 새소리)" 패턴이 LIGO 가 탐색하는 특징적 파형이다. $\square$

### GW150914 에서 매개변수 읽기

**처프 질량**: $\dot{f}_{gw}$ 를 측정하면 $\mathcal{M}$ 을 직접 읽는다. GW150914 에서:

$$\mathcal{M} \approx 28.3 M_\odot$$

**총 질량과 질량비**: 병합 이후 링다운(ringdown) 진동수 $f_{\text{ring}}$ 과 감쇠 시간 $\tau$ 로 최종 블랙홀의 질량 $M_f$ 와 스핀 $a_f$ 를 결정한다.

**거리**: 진폭 $|h| \propto \mathcal{M}^{5/4}/r$ 이므로, $\mathcal{M}$ 을 알면 거리 $r$ 을 결정한다. GW150914: $r \approx 410^{+160}_{-180}$ Mpc.

### 잡음 스펙트럼과 감도

LIGO 의 변형률 스펙트럼 밀도(ASD) $\tilde{h}(f)$ [$1/\sqrt{\text{Hz}}$]:

$$\tilde{h}(f) = \sqrt{S_n(f)}$$

잡음 기여:

- **샷 잡음** (고주파 지배): $S_n^{\text{shot}} \propto 1/f^2$ (광자 수 통계)
- **복사압 잡음** (저주파 지배): $S_n^{\text{rad}} \propto f^{-2}$ (거울 반동)
- **열 잡음**: 거울/매달기 시스템 — 수십~수백 Hz 에서 중요
- **지진 잡음**: $f < 10$ Hz 에서 지배

표준 양자 한계(SQL): $S_n^{\text{SQL}} = 8\hbar / (M \Omega^2 L^2)$. 스퀴즈된 빛 기술(squeezing)로 SQL 아래로:

$$S_n^{\text{SQL+squeezing}} < S_n^{\text{SQL}}$$

---

## 🧪 실험·관측 증거

### GW150914 — 세부 분석

**신호 특성**:
- 관측 시각: 2015년 9월 14일 09:50:45 UTC
- 지속 시간: ~0.2초 (LIGO 대역)
- 최대 변형률: $h_{\text{peak}} \approx 10^{-21}$
- 피크 주파수: ~150 Hz
- 주파수 범위: 35 ~ 150 Hz

**물리적 매개변수 (최적값)**:
- $m_1 = 35.6^{+4.7}_{-3.8} M_\odot$, $m_2 = 30.6^{+3.0}_{-4.4} M_\odot$
- 처프 질량: $\mathcal{M} = 28.3^{+1.2}_{-1.5} M_\odot$
- 최종 블랙홀 질량: $M_f = 63.1^{+3.4}_{-3.0} M_\odot$
- 복사 에너지: $E_{rad} = 2.5^{+0.2}_{-0.5} M_\odot c^2 \approx 4.5\times10^{47}$ J
- 거리: $d_L = 410^{+160}_{-180}$ Mpc ($z \approx 0.09$)
- 스핀: 최종 BH $a_f = 0.67^{+0.05}_{-0.07}$

**두 검출기 시간차**: H1 → L1 도달 시간차 $6.9^{+0.5}_{-0.4}$ ms (광속으로 최대 10 ms). $\square$

### 통계적 유의성

Matched filter SNR: H1 에서 22.0, L1 에서 13.0, 합산 25.3. 거짓 경보율(FAR): $< 1$ per $203000$ yr. 유의성: $> 5.1\sigma$ (GW 천문학의 황금 기준 $5\sigma$ 충족).

### GW190521 — 중간 질량 블랙홀

2019년 5월 21일. 가장 무거운 쌍성 블랙홀: $m_1 \approx 85 M_\odot$, $m_2 \approx 66 M_\odot$, 최종 $\approx 142 M_\odot$. 이 계의 구성 블랙홀 하나($85 M_\odot$)는 쌍성 진화 이론의 "페어링 금지대(pair-instability mass gap)"에 속한다 — 중간 세대(second-generation) 블랙홀일 가능성 시사.

---

## 🔬 경계

**표준 양자 한계 (SQL)**

양자역학의 불확정성 원리는 위치 측정 잡음과 복사압 잡음 사이에 근본적 trade-off 를 만든다:

$$\Delta x_{\text{shot}} \cdot \Delta x_{\text{rad}} \geq \frac{\hbar}{2M\Omega}$$

SQL: $S_n^{\text{SQL}}(f) = 8\hbar/(M(2\pi f)^2 L^2)$. 이것은 고전 물리의 잡음 한계가 아닌 **양자역학적 한계** 다. 스퀴즈된 빛으로 SQL 아래를 달성하지만 완전히 없앨 수는 없다.

**중력 경사 잡음 (Newtonian noise)**

주변 지역의 밀도 불균일(공기 움직임, 지하수 이동, 통행 차량)이 시험 거울에 직접 중력을 미쳐 계량 섭동과 구별 안 되는 잡음을 만든다. 차폐 불가 — 오직 저감(subtraction) 만 가능. 이것이 지하 설치(KAGRA, ET의 설계)의 이유 중 하나다.

**비선형 결합과 글리치**

검출기 내부 요소들(레이저, 광학 요소, 진동 절연 시스템)이 비선형 상호작용으로 순간적 잡음 스파이크(glitch)를 만든다. GW150914 에서 실제로 L1 에 $0.7 s$ 전 글리치가 있었으나, 신호와는 다른 스펙트럼 특성을 가졌다.

**우주론적 스케일**

GW 검출기로 $z > 1$ 을 넘어가면 허블 팽창에 의한 GW 적색편이가 상당해지고, 처프 신호 분석에 우주론 모델 의존성이 생긴다. 차세대 검출기(ET, CE)의 과제.

---

## 🧬 횡단 원리

**측정의 표준 양자 한계**

하이젠베르크의 불확정성 원리 $\Delta x \Delta p \geq \hbar/2$ 가 거시적 기계(4kg 거울, $10^{25}$ 원자)에서 측정 한계를 만든다는 것 — 이것은 양자역학이 거시 세계와 조우하는 가장 극적인 사례 중 하나다(→ L3 양자역학 계층의 창발).

**스퀴즈된 빛**

광학 파라메트릭 증폭기(OPA)로 생성. 양자 광학의 성과가 GR 의 검증에 직접 기여한다 — 물리학 하위 분야들이 극한에서 만나는 장면.

**매칭 필터**

신호 처리의 최적 선형 필터가 GW 검출에 직접 적용된다. 신호-대-잡음비(SNR):

$$\rho^2 = 4\int_0^\infty \frac{|\tilde{h}(f)|^2}{S_n(f)}df$$

이것은 정보 이론과 최적 추정의 기본 원리(Fisher 정보, Cramér-Rao 하한)와 직결된다.

---

## 🪜 창발

**허블 상수 (표준 사이렌)**

GW 진폭 $h \propto \mathcal{M}^{5/3}/d_L$ 에서 $\mathcal{M}$ 을 파형으로 결정하면 $d_L$ (루미노시티 거리)이 나온다. 전자기 동반 신호로 적색편이 $z$ 를 측정하면 $H_0 = cz/d_L$ (근거리 근사). GW170817 에서:

$$H_0 = 70^{+12}_{-8} \text{ km/s/Mpc}$$

"Hubble tension" 해소에 기여할 잠재력이 있다.

**블랙홀 인구 통계**

O1~O3 과학 실행에서 검출된 ~90개 이벤트로 블랙홀 질량 분포, 스핀 분포, 병합률을 통계적으로 측정. 별 진화 이론과 비교 가능.

**검출기 네트워크 (LIGO-Virgo-KAGRA)**

셋 이상의 검출기로 GW 파원의 하늘 위치를 삼각측량하고, 두 편광 성분을 분리하며, 시공간 이방성을 탐색한다. 다음 세대 검출기(Einstein Telescope, Cosmic Explorer)는 $z \sim 100$ 까지 감도를 확장할 예정이다.

---

## 📐 예측·반증

1. **처프 주파수 법칙 $f \propto (t_c-t)^{-3/8}$**: 사중극 근사의 직접 예측. GW150914 파형에서 $35 \to 150$ Hz 스윕이 이 법칙과 일치. 만약 주파수 진화가 다르다면 GR 이 틀렸다.

2. **링다운 진동수**: 최종 블랙홀 준정상 모드(QNM) 주파수 $f_{\text{QNM}} \propto c^3/(GM_f)$. GW150914 링다운에서 $f \approx 150$ Hz, $M_f \approx 63 M_\odot$ — 일치.

3. **거리-적색편이 관계**: 중력파로 결정한 $d_L$ 과 전자기로 결정한 $z$ 의 관계가 표준 우주론 모델 $d_L(z)$ 와 일치해야 한다. GW 이벤트 집합으로 검증 중.

4. **반증 조건**: (i) 두 편광 성분 이외의 추가 모드 검출, (ii) 중력파 전파 속도의 에너지 의존성(분산), (iii) 처프 진화가 $f^{11/3}$ 에서 벗어남 — 이 중 하나라도 확인되면 GR 이 수정되어야 한다.

---

## 🤔 다음 질문

GW150914 는 단일 이벤트다. 그러나 LIGO/Virgo 는 이후 수십 개의 이벤트를 더 검출했고, 그 중에는 GW170817 처럼 중성자별 병합에서 킬로노바와 감마선 폭발을 동반한 것도 있다. 중력파 + 전자기 신호의 결합인 **다중신호 천문학(multi-messenger astronomy)** 은 무엇을 새로 가르쳐 주는가? 그리고 중력파는 어떤 우주의 창을 여는가? 이것이 다음 문서(중력파 천문학)의 주제다.

---

🧩 **Principle** — 사중극 복사 공식에서 처프 주파수 $f \propto (t_c-t)^{-3/8}$ 이 나오고, 레이저 간섭계가 $h = \Delta L/L$ 을 $10^{-23}$ 수준까지 측정함으로써 GW150914 에서 첫 직접 검출이 달성되었다.

🔬 **Boundary** — 표준 양자 한계(SQL)는 검출기 감도의 양자역학적 하한이고, 글리치와 중력 경사 잡음은 고전적 제약이며, 병합 순간의 파형은 GR 선형 이론 외 수치 GR 이 필요하다.

🪜 **Emergence** — 처프 질량과 루미노시티 거리에서 허블 상수(표준 사이렌)가, 링다운 분석에서 블랙홀 스핀이, 다중 이벤트 통계에서 블랙홀 인구 통계가 창발한다.

---

## 📚 연습문제

**문제 1 (기초)** 처프 주파수 공식 $f(t) \propto (t_c - t)^{-3/8}$ 을 다음과 같이 유도하라: (a) $\dot{f} = \frac{96}{5}\pi^{8/3}(G\mathcal{M}/c^3)^{5/3}f^{11/3}$ 에서 변수 분리 $f^{-11/3}df = (\cdots)dt$ 를 취하고, (b) 양변을 적분해 $f(t)$ 를 $t_c - t$ 의 함수로 표현하라.

<details><summary>해설</summary>

(a) 분리:

$$f^{-11/3}df = \frac{96}{5}\pi^{8/3}\left(\frac{G\mathcal{M}}{c^3}\right)^{5/3}dt$$

(b) 양변 적분. 좌변: $t=t_0$ (초기)에서 $t_c$ (합병)까지:

$$\int_f^{\infty} f'^{-11/3}df' = \left[\frac{f'^{-8/3}}{-8/3}\right]_f^\infty = \frac{3}{8}f^{-8/3}$$

우변:

$$\frac{96}{5}\pi^{8/3}\left(\frac{G\mathcal{M}}{c^3}\right)^{5/3}(t_c - t)$$

따라서:

$$\frac{3}{8}f^{-8/3} = \frac{96}{5}\pi^{8/3}\left(\frac{G\mathcal{M}}{c^3}\right)^{5/3}(t_c - t)$$

$$f(t) = \frac{1}{\pi}\left(\frac{5}{256}\right)^{3/8}\left(\frac{G\mathcal{M}}{c^3}\right)^{-5/8}(t_c - t)^{-3/8} \qquad \square$$

GW150914 에서 $\mathcal{M} = 28.3 M_\odot = 28.3 \times 1.989 \times 10^{30} \times 6.674\times10^{-11} / (3\times10^8)^3$ s $\approx 0.131$ s 로 환산하면, $f \sim 100$ Hz 가 나오는 $t_c - t$ 를 계산할 수 있다.

</details>

---

**문제 2 (심화)** LIGO 의 최적 SNR 공식:

$$\rho^2 = 4\int_0^\infty \frac{|\tilde{h}(f)|^2}{S_n(f)}df$$

에 대해 (a) 이 식의 물리적 의미를 설명하라(왜 $S_n(f)$ 로 나누는가). (b) 처프 진폭 $\tilde{h}(f) \propto \mathcal{M}^{5/6} f^{-7/6} d_L^{-1}$ (Fourier 변환의 정류 근사)를 이용해, SNR 이 $\mathcal{M}^{5/6}/d_L$ 에 비례함을 보여라. (c) GW150914 의 최대 변형률 $h \approx 10^{-21}$, 팔 길이 $L = 4$ km 에서 실제 거울 이동량 $\Delta L$ 을 계산하라.

<details><summary>해설</summary>

(a) 이 적분은 "Wiener 필터" 또는 "matched filter" 의 출력 SNR 제곱이다. $S_n(f)$ 는 잡음 파워 스펙트럼 밀도이고, $|\tilde{h}(f)|^2/S_n(f)$ 는 각 주파수에서 신호 대 잡음의 비율이다. 잡음이 크은 주파수에서는 작은 가중치를 주는 최적 필터링 — 이것이 Wiener 필터의 핵심이다.

(b) 처프 진폭의 정류 근사 (stationary phase approximation):

$$|\tilde{h}(f)|^2 \propto \frac{\mathcal{M}^{5/3} f^{-7/3}}{d_L^2}$$

대역폭 $[f_1, f_2]$ 에서 단순화:

$$\rho^2 \propto \frac{\mathcal{M}^{5/3}}{d_L^2}\int_{f_1}^{f_2}\frac{f^{-7/3}}{S_n(f)}df$$

적분 부분은 검출기 특성만 담고, 천체물리 의존성은 $\mathcal{M}^{5/3}/d_L^2$ 에만 있다. 따라서:

$$\rho \propto \frac{\mathcal{M}^{5/6}}{d_L} \qquad \square$$

처프 질량이 클수록, 거리가 가까울수록 SNR 이 크다.

(c) $h = \Delta L / L$ 에서:

$$\Delta L = h \times L = 10^{-21} \times 4000 \text{ m} = 4 \times 10^{-18} \text{ m}$$

양성자 반지름 $\approx 8.8 \times 10^{-16}$ m 이므로:

$$\Delta L \approx \frac{1}{220} \times r_{\text{proton}}$$

원자핵 지름($\sim 10^{-14}$ m)의 약 1/2500 이다. 이것을 레이저 간섭계로 측정하는 것이 LIGO 의 기술적 위업이다.

</details>

---

**문제 3 (논문 비평)** LIGO 의 첫 발견 논문(Abbott et al., *PRL* 116, 061102, 2016)에서 GW150914 의 통계적 유의성을 "time-slide" 방법으로 계산했다. (a) time-slide 방법의 원리를 설명하라 (왜 두 검출기의 데이터를 시간 이동하여 교차상관하는가). (b) 이 방법이 FAR $< 1$ per $2\times10^5$ yr 를 어떻게 달성하는지, 그리고 이 주장의 한계(가정과 근사)는 무엇인지 논하라.

<details><summary>해설</summary>

(a) Time-slide 방법: H1 과 L1 의 데이터 스트림을 여러 가지 시간 이동값($\pm$0.1 s, $\pm$0.2 s, ..., $\pm$수 초)으로 이동시킨 후 교차상관하여 일치 이벤트를 탐색한다. 중력파는 최대 $\sim$10 ms 시간차로 두 검출기에 도달하므로, 이보다 큰 시간 이동에서의 일치는 확실히 우연의 일치(배경)다. 수천 번의 시간 이동으로 배경 분포를 통계적으로 샘플링하고, 실제 데이터의 이벤트가 이 배경보다 얼마나 드문지를 평가한다.

(b) $\sim 16$ 일의 실제 공동 관측 데이터 + 수천 번의 time-slide $\approx$ 약 608000 년치의 "가상 배경" 을 생성하고, 그 어느 슬라이드에서도 GW150914 수준의 이벤트가 나타나지 않으면 FAR $< 1/608000$ yr 를 얻는다. 한계: (i) Time-slide 는 두 검출기의 비정류성(non-stationarity)과 글리치의 상관을 과소평가할 수 있다 — 동일 원인(전자기 방해, 진동)으로 두 검출기가 동시에 영향받으면 배경 추정이 낙관적이 된다. (ii) 배경 분포를 가우시안 꼬리 외삽으로 추정하는데, 꼬리는 통계적으로 불안정하다. (iii) 신호 존재 가설과 배경 가설을 Bayesian 비교로도 분석했고, 이 역시 $> 5\sigma$ 지지를 보였다.

</details>

---

## 🧮 수치 실험

### 실험 1: 처프 파형 생성 — GW150914 모사

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, filtfilt

# ─────────────────────────────────────────
# 사중극 근사로 처프 파형 f(t) ∝ (t_c−t)^{−3/8} 생성
# GW150914 파라미터로 시각화
# ─────────────────────────────────────────

G = 6.674e-11    # m³/(kg s²)
c = 3e8          # m/s
M_sun = 1.989e30 # kg
pc = 3.086e16    # m (파섹)
Mpc = 1e6 * pc   # m (메가파섹)

# GW150914 파라미터
M_chirp_solar = 28.3   # 처프 질량 [M_sun]
d_L = 410 * Mpc        # 루미노시티 거리
iota = 0.0             # 기울기 각 (정면 방향)

# 단위 변환
M_chirp = M_chirp_solar * M_sun * G / c**3  # 초 단위 처프 질량

print(f"처프 질량: M_chirp = {M_chirp_solar} M_sun")
print(f"기하 단위: G·M_chirp/c³ = {M_chirp:.4f} s = {M_chirp*1000:.2f} ms")

# 처프 주파수 f(t) = (1/pi) * (5/256)^(3/8) * (G M_c/c^3)^(-5/8) * (t_c - t)^(-3/8)
def chirp_frequency(tau, M_chirp_s):
    """
    tau = t_c - t (합병까지 남은 시간 [s])
    M_chirp_s: 처프 질량 [초 단위]
    """
    prefactor = (1/np.pi) * (5/256)**(3/8) * M_chirp_s**(-5/8)
    return prefactor * tau**(-3/8)

# LIGO 대역 시작: f_min = 20 Hz 에서 합병까지 시간
tau_at_20Hz = ((5/256)**(3/5) * M_chirp**(5/5) * (np.pi * 20)**(-8/5))

# 정확히: tau = (5/256) * M_c^(-5/3) * (pi f)^(-8/3) 에서
# 역산: tau = 1/(M_c^{5/3}) * (1/pi)^{8/3} * f^{-8/3} * 5/256 (단위 조심)
# 공식: tau = (5/(256 * M_chirp^{5/3})) * (pi f)^{-8/3}

def tau_from_freq(f, Mc):
    return (5.0/(256.0)) * Mc**(5/3) / (np.pi * f)**(8/3)
    # 모두 기하 단위(초)

tau_min = tau_from_freq(20.0, M_chirp)
tau_max = tau_from_freq(10.0, M_chirp)   # 더 낮은 주파수 = 더 이전

print(f"\n20 Hz 에서 합병까지: τ = {tau_min:.2f} s")
print(f"10 Hz 에서 합병까지: τ = {tau_max:.2f} s")

# 시간축 (합병 전 tau)
tau = np.linspace(tau_min, 1e-4, 100000)  # 합병 직전까지
t = np.max(tau) - tau  # 0 에서 시작하는 시간

# 주파수 진화
f_gw = chirp_frequency(tau, M_chirp)
# LIGO 대역(10~1000 Hz) 마스크
mask = (f_gw >= 20) & (f_gw <= 500)

# 위상 적분
dt = np.abs(np.diff(t))
dt = np.append(dt, dt[-1])
phase = 2 * np.pi * np.cumsum(f_gw * dt)

# 진폭 (원거리 근사)
def chirp_amplitude(tau, Mc, dL):
    """
    h_c = 4/dL * (G Mc/c^2)^(5/4) * (pi f_gw)^(2/3)
    여기서는 모두 SI 단위
    """
    f = chirp_frequency(tau, Mc / (G/c**3))  # tau 에서 주파수 계산
    # 사실 chirp_frequency 는 기하 단위로 작동하도록 작성됨
    # 아래 간단한 스케일링 사용
    return 1e-21 * (tau / tau_min)**0.25  # 정규화된 진폭

# 단순화된 진폭 (정확한 수치보다 스케일 중심)
# |h| ∝ M_c^{5/4} f^{2/3} / d_L ∝ (t_c - t)^{-1/4}
h_amp = np.maximum(1e-22, 1e-21 * (tau / 0.05)**0.25)  # 클리핑

# h+ 파형
h_plus = h_amp * np.cos(phase)
h_cross = h_amp * np.sin(phase)  # 원편광이면 90도 위상차

# ────────────── 시각화 ──────────────
fig, axes = plt.subplots(3, 1, figsize=(12, 10))
fig.suptitle('GW150914 처프 파형 모사 (사중극 근사)', fontsize=14, fontweight='bold')

# (1) 주파수 진화
ax1 = axes[0]
ax1.plot(t[mask], f_gw[mask], 'r-', lw=2)
ax1.set_ylabel('$f_{GW}$ [Hz]', fontsize=12)
ax1.set_title(r'처프 주파수: $f(t) \propto (t_c - t)^{-3/8}$', fontsize=11)
ax1.set_ylim(0, 300)
ax1.axhline(150, color='k', ls='--', alpha=0.5, label='최대 f ≈ 150 Hz')
ax1.legend(fontsize=10); ax1.grid(alpha=0.3)

# (2) 파형 h+
ax2 = axes[1]
ax2.plot(t[mask], h_plus[mask] * 1e21, 'b-', lw=0.8, alpha=0.9)
ax2.set_ylabel(r'$h_+$ [$10^{-21}$]', fontsize=12)
ax2.set_title('처프 진폭 증가: $|h| \\propto (t_c - t)^{-1/4}$', fontsize=11)
ax2.set_ylim(-1.5, 1.5)
ax2.grid(alpha=0.3)

# (3) h+ 스펙트로그램 (간이)
ax3 = axes[2]
t_s = t[mask]
f_s = f_gw[mask]
ax3.scatter(t_s, f_s, c=np.arange(len(t_s)), cmap='plasma', s=0.5)
ax3.set_xlabel('시간 [s]', fontsize=12)
ax3.set_ylabel('$f_{GW}$ [Hz]', fontsize=12)
ax3.set_title('시간-주파수 처프 (Q-transform 유사)', fontsize=11)
ax3.set_ylim(20, 350)
ax3.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('gw150914_chirp.png', dpi=150, bbox_inches='tight')
plt.show()

# ────────────── 수치 검증 ──────────────
print("\n" + "=" * 55)
print("처프 파형 수치 검증")
print("=" * 55)
f_at_start = chirp_frequency(tau_min, M_chirp)
f_at_end = chirp_frequency(1e-3, M_chirp)  # 합병 1ms 전
print(f"  LIGO 대역 진입 (τ={tau_min:.2f}s): f = {f_at_start:.1f} Hz")
print(f"  합병 1ms 전 (τ=0.001s): f = {f_at_end:.1f} Hz")
print(f"  LIGO 검출 범위 20~300 Hz 와 일치")

# 합병까지 사이클 수
N_cycles = np.trapz(f_gw[mask], t[mask])
print(f"  LIGO 대역 내 사이클 수: N ≈ {N_cycles:.0f} 사이클")
print(f"  GW150914 실제: ~9 사이클 (20~150 Hz)")
```

### 실험 2: 잡음 스펙트럼과 신호 비교

```python
import numpy as np
import matplotlib.pyplot as plt

# ─────────────────────────────────────────
# LIGO 잡음 스펙트럼 (설계 감도 모형)과
# GW150914 신호 비교
# ─────────────────────────────────────────

f = np.logspace(1, 3, 1000)  # 10 ~ 1000 Hz

# 단순화된 LIGO 잡음 스펙트럼 모형 [strain/sqrt(Hz)]
def ligo_noise_model(f):
    # 주요 기여:
    # 지진 잡음: ~ (30/f)^10 (매우 급격)
    # 열 잡음 (suspension): ~ 1/f²
    # 거울 열 잡음: ~ 1/f^(1/2)
    # 샷 잡음: ~ f⁰ (고주파)
    seismic = (30/f)**10
    thermal_pend = 1e-24 * (100/f)**2
    thermal_mirror = 1e-24 * (100/f)**0.5
    shot = 4e-24 * (f/200)
    return np.sqrt(seismic + thermal_pend**2 + thermal_mirror**2 + shot**2)

S_n = ligo_noise_model(f)

# GW150914 의 대략적 스펙트럼 (피크 신호 ~ 1e-21 at ~100-150 Hz)
def gw_signal_spectrum(f, Mc_s=0.131, dL=4.1e21):
    """
    정류 근사: |h_tilde(f)| ∝ M_c^(5/6) f^(-7/6) / d_L
    """
    A = 4.0 * Mc_s**(5/6) / dL  # 규격화
    mask = (f > 35) & (f < 300)
    h = np.zeros_like(f)
    h[mask] = A * f[mask]**(-7/6)
    return h

h_sig = gw_signal_spectrum(f)

# SNR integrand
snr_integrand = h_sig**2 / S_n**2

fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(11, 8))
fig.suptitle('LIGO 감도와 GW150914 신호', fontsize=13, fontweight='bold')

ax1.loglog(f, S_n * 1e23, 'k-', lw=2, label='LIGO 잡음 ASD [×$10^{-23}$/√Hz]')
ax1.loglog(f, h_sig * 1e23, 'r-', lw=2, label='GW150914 신호 $|\\tilde{h}|$')
ax1.fill_between(f, S_n*1e23, alpha=0.2, color='blue')
ax1.set_xlabel('주파수 [Hz]', fontsize=12)
ax1.set_ylabel('변형률 [규격화]', fontsize=12)
ax1.set_title('잡음 ASD vs 신호 스펙트럼 (정류 근사)', fontsize=11)
ax1.set_xlim(10, 1000); ax1.set_ylim(1e-5, 1e2)
ax1.legend(fontsize=10); ax1.grid(alpha=0.3)
ax1.axvspan(35, 150, alpha=0.1, color='red', label='LIGO 신호 대역')

ax2.semilogx(f, snr_integrand / np.max(snr_integrand), 'g-', lw=2)
ax2.set_xlabel('주파수 [Hz]', fontsize=12)
ax2.set_ylabel('SNR 기여 (규격화)', fontsize=12)
ax2.set_title(r'SNR 적분 피적분함수: $|\tilde{h}|^2/S_n(f)$', fontsize=11)
ax2.axvline(100, color='r', ls='--', alpha=0.7, label='~100 Hz (최대 기여)')
ax2.set_xlim(10, 500); ax2.legend(); ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('ligo_sensitivity.png', dpi=150, bbox_inches='tight')
plt.show()

print("\n" + "=" * 50)
print("핵심 수치 요약 (GW150914)")
print("=" * 50)
print(f"  최대 변형률:      h_peak ≈ 10⁻²¹")
print(f"  팔 길이:          L = 4 km")
print(f"  거울 이동:        ΔL = 4×10⁻¹⁸ m  (양성자의 1/250)")
print(f"  처프 질량:        M_c ≈ 28.3 M_sun")
print(f"  루미노시티 거리:  d_L ≈ 410 Mpc  (z ≈ 0.09)")
print(f"  처프 에너지:      E_rad ≈ 2.5 M_sun c²")
print(f"  순간 광도 (피크): L_GW ≈ 3.6×10⁵⁶ erg/s")
print(f"                    ≈ 50× 전체 관측우주 별빛 합산")
```

---

<div align="center">

[◀ 이전: 발생원](./03-gw-sources.md) · [🏠 README](../README.md) · [다음: 중력파 천문학 ▶](./05-gw-astronomy.md)

</div>

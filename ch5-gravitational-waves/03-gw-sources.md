# ⚛️ 발생원

*중력파를 낼 수 있는 천체는 특별하다 — 비구대칭적으로 가속하는 거대한 질량이 광속 근방에서 운동할 때, 사중극 모멘트의 격변이 시공간을 흔든다. 헐스와 테일러는 중성자별 쌍을 16년간 관측하여 에너지 손실이 GR 예측과 일치함을 보였고, 이것으로 중력파의 존재는 확실해졌다.*

---

## 🎯 핵심 질문

중력파 방정식 $\Box\bar{h}_{\mu\nu} = -16\pi T_{\mu\nu}$ 의 지연 해(retarded solution)를 원거리에서 전개하면 사중극 복사 공식이 나온다. 그 공식은:

$$P = -\frac{dE}{dt} = \frac{G}{5c^5}\left\langle\dddot{Q}_{ij}\dddot{Q}^{ij}\right\rangle$$

이다. 이것은 어떻게 유도되는가? 원형 궤도 쌍성계에서 방출되는 중력파 세기와 에너지 손실은 어떻게 계산되는가? 그 에너지 손실이 공전 주기를 어떻게 단축시키는가? 헐스-테일러 펄서(PSR B1913+16)는 이것을 어떻게 16년간의 관측으로 검증했는가? 그리고 회전하는 비균질 중성자별, 초신성, 우주론적 배경 중력파는 어떤 특성을 갖는가?

---

## 🌍 어디서 나타나나

- **쌍성 블랙홀 (BBH)**: LIGO/Virgo 가 검출한 대부분의 중력파원. 수십 태양질량의 블랙홀 쌍이 수백만~수십억 년에 걸쳐 나선형으로 접근하다 수십 밀리초 만에 병합. 방출 에너지는 수 태양질량 × $c^2$.

- **쌍성 중성자별 (BNS)**: GW170817. 중성자별 쌍의 병합은 단 전자기 신호(킬로노바, 단파 감마선 폭발)를 동반. 중원소(금, 백금, 란탄족) 합성의 현장.

- **헐스-테일러 펄서 (PSR B1913+16)**: 1974년 발견. 중성자별-펄서 쌍. 펄서의 규칙적 펄스가 정밀 시계 역할을 해서, 공전 주기 감소를 통해 중력파 에너지 손실을 간접 검증.

- **회전 중성자별 (CW)**: 산(mountain) 같은 표면 요철($\epsilon \sim 10^{-7}$)이 있으면 연속 중력파(continuous waves, CW)를 방출. 아직 검출 미확인.

- **확률론적 중력파 배경 (SGWB)**: 다수의 미분해진 쌍성 또는 초기 우주의 위상 전이에서. 2023년 PTA 검출 주장.

---

## 🔍 직관의 함정

**함정 1: "더 큰 질량 = 더 강한 중력파"**

단순히 질량이 크다고 강한 중력파가 나오지 않는다. 구대칭 질량(예: 완전한 구형 별의 맥동)은 **사중극 모멘트 변화가 없어 중력파가 전혀 없다.** 필요 조건은 비구대칭적 운동이다. 균일하게 팽창·수축하는 구는 아무리 질량이 커도 중력파를 안 낸다.

**함정 2: "블랙홀이 병합하면 모든 에너지가 중력파로"**

GW150914 에서 방출된 에너지는 약 $3M_\odot c^2 \approx 5 \times 10^{47}$ J 이다. 이것은 0.1초에 걸쳐 방출된 것으로, 그 순간의 "광도"는 가관측 우주의 모든 별의 광도 합보다 $\sim 50$ 배 크다. 그러나 초기 두 블랙홀 총 질량(65$M_\odot$)에 비하면 약 5% 만 중력파로 변환된 것이다.

**함정 3: "중력파 에너지는 계산하기 쉽다"**

GR 에서 에너지는 정의하기 까다롭다 — 일반 공변성 때문에 국소적인 중력 에너지 밀도는 좌표 의존적이다. 사중극 복사 공식의 유도에서는 "배경에서 멀리 떨어진 영역" 의 평균화된 에너지 플럭스를 정의하는 **Isaacson 에너지-운동량 텐서** (2차 섭동의 평균)를 사용한다.

**함정 4: "헐스-테일러 펄서는 직접 검출이다"**

헐스-테일러 펄서는 중력파를 직접 검출한 것이 아니다. 관측된 것은 공전 주기의 감소율이고, 이 감소율이 GR 의 복사 반작용 예측과 일치함을 보인 **간접 검증** 이다. 직접 검출은 2015년 LIGO 가 처음이다.

---

## ⚙️ 제1원리 유도

### 지연 그린 함수와 사중극 근사

진공 바깥의 약한 장에서 파동방정식의 일반 해는 지연 그린 함수를 이용한다:

$$\bar{h}_{\mu\nu}(t, \mathbf{x}) = \frac{4G}{c^4}\int \frac{T_{\mu\nu}(t_{\text{ret}}, \mathbf{x'})}{|\mathbf{x} - \mathbf{x'}|} d^3x'$$

여기서 $t_{\text{ret}} = t - |\mathbf{x} - \mathbf{x'}|/c$ 가 지연 시간이다.

관측점이 파원에서 멀리 있다($r \gg d$, $d$ 는 파원 크기)고 가정하면, $|\mathbf{x} - \mathbf{x'}| \approx r - \hat{n}\cdot\mathbf{x'}$ ($\hat{n} = \mathbf{x}/r$). 또한 비상대론적 파원($v \ll c$)이라면 **느린 운동 근사(quadrupole approximation)** 에서 지연 시간의 공간 변화가 무시 가능하다:

$$\bar{h}_{ij}(t, \mathbf{x}) \approx \frac{4G}{c^4 r}\int T_{ij}(t_{\text{ret}}, \mathbf{x'}) d^3x'$$

### 에너지 보존에 의한 단순화

에너지-운동량 텐서 보존 $\partial^\mu T_{\mu\nu} = 0$ 에서 다음 항등식을 유도할 수 있다:

$$\int T^{ij} d^3x = \frac{1}{2}\ddot{I}^{ij}$$

여기서 $I^{ij} = \int T^{00} x^i x^j d^3x / c^2$ 는 질량 이중극 모멘트 텐서다. (이 관계식의 증명: $\partial_t^2(\rho x^i x^j) = 2T^{ij} + \partial_k(\cdots)$ 형태에서 표면 항 버리면 나온다.)

따라서:

$$\bar{h}_{ij} = \frac{2G}{c^4 r}\ddot{I}_{ij}(t_{\text{ret}})$$

TT 사영($Q^{TT}$)을 취하면 무대각(traceless) 사중극 모멘트 $Q_{ij} = I_{ij} - \tfrac{1}{3}\delta_{ij}\text{tr}(I)$ 를 써서:

$$h_{ij}^{\text{TT}} = \frac{2G}{c^4 r}\ddot{Q}_{ij}^{\text{TT}}(t_{\text{ret}}) \qquad \square$$

### 복사 에너지 — 이삭슨 텐서

중력파 에너지 플럭스는 **이삭슨 에너지-운동량 텐서** (2차 섭동의 공간·시간 평균):

$$T_{\mu\nu}^{\text{GW}} = \frac{c^2}{32\pi G}\left\langle\partial_\mu h^{\text{TT}}_{\rho\sigma}\,\partial_\nu h^{\text{TT}\,\rho\sigma}\right\rangle$$

단위 입체각당 복사 세기(원거리 구면에서):

$$\frac{dP}{d\Omega} = r^2 T_{0r}^{\text{GW}} c = \frac{G}{8\pi c^5} \dddot{Q}_{ij}^{\text{TT}}\dddot{Q}^{\text{TT}\,ij}$$

이를 전 입체각에 대해 적분하면($\hat{n}$ 에 대한 TT 사영의 각도 적분):

$$\boxed{P = \frac{G}{5c^5}\left\langle\dddot{Q}_{ij}\dddot{Q}^{ij}\right\rangle}$$

**사중극 복사 공식** 이다. $\square$

(여기서 $\langle\cdots\rangle$ 는 몇 파장에 걸친 시간 평균, $\dddot{Q}_{ij} = d^3Q_{ij}/dt^3$.)

### 원형 궤도 쌍성의 복사 세기

질량 $m_1$, $m_2$, 궤도 반지름 $a$, 각속도 $\Omega$ 인 원형 궤도를 생각하자.

질량 중심 기준으로 환산 질량 $\mu = m_1 m_2/M$, $M = m_1 + m_2$:

$$x_1 = \frac{m_2}{M}a\cos\Omega t, \quad y_1 = \frac{m_2}{M}a\sin\Omega t$$
$$x_2 = -\frac{m_1}{M}a\cos\Omega t, \quad y_2 = -\frac{m_1}{M}a\sin\Omega t$$

무대각 사중극 모멘트(비상대론적, 점질량):

$$Q_{xx} = \mu a^2\left(\cos^2\Omega t - \frac{1}{3}\right) = \frac{\mu a^2}{2}\left(\cos 2\Omega t + \text{const}\right)$$
$$Q_{yy} = \mu a^2\left(\sin^2\Omega t - \frac{1}{3}\right) = -\frac{\mu a^2}{2}\left(\cos 2\Omega t + \text{const}\right)$$
$$Q_{xy} = \mu a^2 \sin\Omega t\cos\Omega t = \frac{\mu a^2}{2}\sin 2\Omega t$$

이들을 3번 미분하면 모두 $\omega_{gw} = 2\Omega$ (공전 각속도의 2배)로 진동하고:

$$\dddot{Q}_{xx} = 2\mu a^2 \Omega^3 \sin 2\Omega t, \quad \dddot{Q}_{yy} = -2\mu a^2 \Omega^3 \sin 2\Omega t, \quad \dddot{Q}_{xy} = -2\mu a^2 \Omega^3 \cos 2\Omega t$$

시간 평균:

$$\left\langle\dddot{Q}_{ij}\dddot{Q}^{ij}\right\rangle = \left\langle\dddot{Q}_{xx}^2 + 2\dddot{Q}_{xy}^2 + \dddot{Q}_{yy}^2\right\rangle = 2(2\mu a^2\Omega^3)^2 \cdot \frac{1}{2} + 2 \cdot (2\mu a^2\Omega^3)^2 \cdot \frac{1}{2} = 32\mu^2 a^4\Omega^6$$

따라서 복사 세기:

$$\boxed{P = \frac{32G}{5c^5}\mu^2 M a^4 \Omega^6}$$

케플러 제3법칙 $\Omega^2 = GM/a^3$ 을 이용해 $a$ 로 표현하면:

$$P = \frac{32G^4}{5c^5}\frac{m_1^2 m_2^2(m_1+m_2)}{a^5} \qquad \square$$

### 공전 주기 감소

에너지 손실이 궤도 에너지 $E_{\text{orb}} = -Gm_1m_2/(2a)$ 를 감소시키므로:

$$\frac{dE_{\text{orb}}}{dt} = \frac{Gm_1m_2}{2a^2}\dot{a} = -P$$

$\dot{a} = -\frac{64G^3 m_1 m_2(m_1+m_2)}{5c^5 a^3}$

공전 주기 $T_b = 2\pi/\Omega = 2\pi\sqrt{a^3/GM}$ 로부터:

$$\boxed{\dot{T}_b = -\frac{192\pi G^{5/3}}{5c^5}\left(\frac{T_b}{2\pi}\right)^{-5/3}\frac{m_1 m_2}{(m_1+m_2)^{1/3}}}$$

이것이 **GR 이 예측하는 공전 주기 감소율** 이다. $\square$

### 처프 질량과 관측량

편리한 조합 **처프 질량(chirp mass)** 을 도입한다:

$$\mathcal{M} \equiv \frac{(m_1 m_2)^{3/5}}{(m_1+m_2)^{1/5}} = \mu^{3/5}M^{2/5}$$

그러면:

$$\dot{T}_b = -\frac{192\pi}{5}\left(\frac{2\pi G\mathcal{M}}{c^3 T_b}\right)^{5/3} \cdot \frac{1}{(2\pi/T_b)}$$

처프 질량은 중력파 파형(주파수 증가율)에서 직접 측정된다 — GW150914 에서 $\mathcal{M} \approx 28.3 M_\odot$.

---

## 🧪 실험·관측 증거

### 헐스-테일러 펄서 (PSR B1913+16) — 노벨상 1993

1974년 헐스(Russell Hulse)와 테일러(Joseph Taylor)가 아레시보 305m 전파망원경으로 발견. 이 계는 두 중성자별로 이루어진 쌍성이며, 그 중 하나가 초당 17번 회전하는 밀리초 펄서다.

**궤도 매개변수**:
- $m_1 \approx 1.441 M_\odot$ (펄서), $m_2 \approx 1.387 M_\odot$
- $a \approx 1.95 \times 10^9$ m (약 태양 반지름 × 2.8)
- $T_b \approx 7.75$ 시간 = 27906.98 s
- 이심률 $e \approx 0.617$ (상당히 찌그러진 타원)

**GR 예측 주기 감소율** (이심률 보정 포함):

$$\dot{T}_b^{\text{GR}} = -\frac{192\pi G^{5/3}}{5c^5}\left(\frac{T_b}{2\pi}\right)^{-5/3}\frac{m_1 m_2}{(m_1+m_2)^{1/3}} f(e)$$

이심률 보정 함수:

$$f(e) = \frac{1 + \frac{73}{24}e^2 + \frac{37}{96}e^4}{(1-e^2)^{7/2}}$$

$e = 0.617$ 에서 $f(0.617) \approx 11.85$.

**GR 예측**: $\dot{T}_b^{\text{GR}} = -2.4025 \times 10^{-12}$

**관측값** (테일러 & 바이스버그 2004): $\dot{T}_b^{\text{obs}} = -2.4056 \times 10^{-12}$ (은하 가속도 보정 후)

**일치도**: $\dot{T}_b^{\text{obs}}/\dot{T}_b^{\text{GR}} = 1.00131 \pm 0.00021$

GR 예측과 **0.13% 이내**에서 일치한다. $\square$

1974년 발견 이후 수십 년간 축적된 데이터는 매우 선명한 그림을 보여준다: 관측된 근일점 이동은 GR 예측을 완벽히 따르고, 공전 주기는 예측과 같이 감소한다. 헐스와 테일러는 이 발견으로 1993년 노벨 물리학상을 수상했다.

### 더블 펄서 (PSR J0737-3039A/B)

2003년 발견. 두 펄서 모두 관측 가능한 유일한 계. GR 검증에 6가지 사후-뉴턴(PPN) 매개변수를 동시에 측정 가능. 주기 감소 $\dot{T}_b = -1.252 \times 10^{-12}$ (GR 예측과 0.02% 이내).

### GW150914 — 직접 검출 (2015)

쌍성 블랙홀 병합. 처프 질량 $\mathcal{M} = 28.3 M_\odot$ 으로부터 사중극 복사 공식은 병합 직전 주파수 증가율 $\dot{f} \propto \mathcal{M}^{5/3} f^{11/3}$ 을 예측하고, 이것이 LIGO 데이터와 정확히 일치했다.

---

## 🔬 경계

**포스트-뉴턴 보정**

사중극 공식은 $v/c \ll 1$ 근사다. 병합 직전($v \sim 0.5c$)에는 고차 포스트-뉴턴 항이 필요하다. 현재 GW 파형 은행(waveform bank)은 3.5PN (포스트-뉴턴 7차 보정)까지 사용한다.

**수치 상대론**

병합 순간($v \sim c$, $|h| \sim 1$)은 사중극 공식 자체가 유효하지 않다. SXS(Simulating eXtreme Spacetimes) 등의 수치 GR 코드가 필요하다. 이 코드들은 슈퍼컴퓨터에서 아인슈타인 방정식을 직접 수치적으로 풀어 파형을 생성한다.

**회전 효과 (스핀-궤도, 스핀-스핀)**

각각의 블랙홀/중성자별이 스핀을 가지면 궤도에 세차 운동이 추가되고 파형이 복잡해진다. 이것은 사중극 공식에 스핀 보정항을 더해 처리한다.

**뉴트리노와 전자기 에너지 손실**

중성자별 병합에서는 중력파 외에도 뉴트리노와 킬로노바 (r-process) 등으로 에너지가 빠져나간다. 총 에너지 보존 확인에는 이것도 고려해야 한다.

---

## 🧬 횡단 원리

**복사 반작용과 전자기 유사성**

전자기학에서 가속하는 전하는 라르모(Larmor) 공식으로 에너지를 방출하고, 복사 반작용(Abraham-Lorentz force)으로 자신의 운동이 바뀐다:

$$P_{\text{EM}} = \frac{e^2}{6\pi\epsilon_0 c^3}|\ddot{\mathbf{r}}|^2$$

중력에서 사중극 복사:

$$P_{\text{GW}} = \frac{G}{5c^5}\left\langle\dddot{Q}_{ij}^2\right\rangle$$

구조가 동일하다. 차이는 (i) 전하 → 질량, (ii) 쌍극자 → 사중극자, (iii) $e^2/c^3$ → $G/c^5$.

**처프 질량 — 관측에서 물리로**

처프 질량 $\mathcal{M}$ 은 중력파 파형의 주파수 진화에서 직접 읽힌다:

$$\frac{df}{dt} = \frac{96}{5}\pi^{8/3}\left(\frac{G\mathcal{M}}{c^3}\right)^{5/3} f^{11/3}$$

이것은 단일 관측량이 두 천체의 질량 조합을 묶어주는 아름다운 예다.

---

## 🪜 창발

**LIGO 파형 분석** (Ch5-04)

$P \propto \langle\dddot{Q}_{ij}^2\rangle$ 에서 처프 주파수 $f(t) \propto (t_c - t)^{-3/8}$ 과 처프 진폭 $h(t) \propto (t_c - t)^{-1/4}$ 이 창발한다. 이것이 LIGO 파형 분석의 기초다.

**중력파 천문학** (Ch5-05)

사중극 복사 공식이 정확하게 작동함으로써, 역으로 파형에서 처프 질량, 루미노시티 거리, 하늘 위치를 결정할 수 있다 — 중력파 표준 사이렌(standard siren)으로서 허블 상수 측정에도 활용된다.

**중원소 합성 (r-process)**

GW170817 의 킬로노바 관측은 중성자별 병합이 우주의 금(Au), 백금(Pt), 우라늄(U) 등 중원소 합성의 주 현장임을 확인했다. 사중극 복사로 에너지를 잃어 병합에 이르는 과정이 원소 합성과 직결된다.

---

## 📐 예측·반증

1. **$\dot{T}_b$ 의 GR 예측값**: 헐스-테일러 계에서 GR 은 $\dot{T}_b = -2.40\times10^{-12}$ 를 예측한다. 관측이 이것과 다르면 GR 을 수정해야 한다.

2. **처프 질량 일관성**: GW 파형에서 결정한 $\mathcal{M}$ 이 전자기 관측(중성자별 쌍인 경우 엑스선 측광 등)과 일관해야 한다. GW170817 에서 이것이 검증되었다.

3. **허블 상수**: GW 거리(루미노시티 거리) + 전자기 적색편이 = 허블 상수 $H_0$. GW170817 에서 $H_0 = 70^{+12}_{-8}$ km/s/Mpc 를 독립적으로 측정했다.

4. **반증 조건**: 만약 복수의 쌍성 펄서 계에서 $\dot{T}_b$ 가 체계적으로 GR 예측과 어긋난다면, 사중극 복사 공식 자체가 수정되어야 하고, 이것은 GR 의 심각한 위기를 의미한다.

---

## 🤔 다음 질문

사중극 복사 공식이 유도되었고, 헐스-테일러 펄서가 이를 간접 검증했다. 그런데 LIGO 는 어떻게 직접 검출에 성공했는가? $10^{-21}$ 의 변형률을 측정한다는 것은 구체적으로 어떤 기술인가? 레이저 간섭계의 작동 원리와 잡음 극복 방법은? 그리고 처프 주파수 $f(t) \propto (t_c - t)^{-3/8}$ 은 어디서 나오는가? 이것이 다음 문서(LIGO 검출)의 주제다.

---

🧩 **Principle** — 지연 해의 원거리 사중극 근사에서 $P = (G/5c^5)\langle\dddot{Q}_{ij}^2\rangle$ 가 나오고, 이것이 쌍성의 에너지 손실 → 주기 감소를 예측하며 헐스-테일러 펄서가 간접 검증했다.

🔬 **Boundary** — 병합 순간의 강한 장에서 사중극 공식은 유효하지 않아 수치 GR 이 필요하고, 완전한 포스트-뉴턴 계산에는 3.5PN 이상의 고차 보정이 요구된다.

🪜 **Emergence** — 처프 질량이 파형에서 직접 읽히고, 이것이 허블 상수 측정(표준 사이렌), 중원소 합성, 중력파 천문학 전체의 기반이 된다.

---

## 📚 연습문제

**문제 1 (기초)** 원형 궤도 쌍성에서 중력파 복사 세기가 $P = \frac{32G^4}{5c^5}\frac{m_1^2 m_2^2(m_1+m_2)}{a^5}$ 임을 확인하라. (i) 케플러 제3법칙 $\Omega^2 = G(m_1+m_2)/a^3$ 을 써서 본문의 $P = \frac{32G}{5c^5}\mu^2 Ma^4\Omega^6$ 으로부터 유도하고, (ii) 두 $1M_\odot$ 중성자별이 $a = 10^8$ m 에서 공전할 때 복사 세기를 SI 단위로 계산하라.

<details><summary>해설</summary>

(i) $\Omega^6 = (GM/a^3)^3 = G^3M^3/a^9$, $\mu^2 M = m_1^2m_2^2/M$:

$$P = \frac{32G}{5c^5} \cdot \frac{m_1^2m_2^2}{M} \cdot a^4 \cdot \frac{G^3M^3}{a^9} = \frac{32G^4m_1^2m_2^2M^2}{5c^5Ma^5} = \frac{32G^4m_1^2m_2^2(m_1+m_2)}{5c^5a^5} \quad \square$$

(ii) $m_1 = m_2 = 1.989\times10^{30}$ kg, $a = 10^8$ m, $G = 6.674\times10^{-11}$, $c = 3\times10^8$ m/s:

$$P = \frac{32 \times (6.674\times10^{-11})^4 \times (1.989\times10^{30})^4 \times 2 \times (1.989\times10^{30})}{5 \times (3\times10^8)^5 \times (10^8)^5}$$

분자: $32 \times (6.674)^4 \times 10^{-44} \times (1.989)^5 \times 10^{150} \approx 32 \times 1985 \times 10^{-44} \times 30.9 \times 10^{150}$

$\approx 1.96 \times 10^{111}$

분모: $5 \times 2.43 \times 10^{42} \times 10^{40} = 1.215 \times 10^{83}$

$P \approx 1.6 \times 10^{28}$ W $\approx 4.2 \times 10^{-5} L_\odot$ (꽤 작음 — $a = 10^8$ m 는 헐스-테일러 궤도보다 훨씬 크기 때문)

</details>

---

**문제 2 (심화)** 헐스-테일러 펄서($m_1 = 1.441 M_\odot$, $m_2 = 1.387 M_\odot$, $T_b = 27906.98$ s, $e = 0.617$) 에 대해:

(a) 이심률 보정 함수 $f(e) = (1 + \tfrac{73}{24}e^2 + \tfrac{37}{96}e^4)/(1-e^2)^{7/2}$ 를 계산하라.

(b) GR 예측 주기 감소율 $\dot{T}_b^{\text{GR}}$ 을 초당 단위로 계산하라.

(c) 합병까지 남은 시간을 추정하라.

<details><summary>해설</summary>

(a) $e = 0.617$:
- $(1-e^2) = 1 - 0.3807 = 0.6193$
- $(1-e^2)^{7/2} = (0.6193)^{3.5} = 0.6193^3 \times 0.6193^{0.5} = 0.2374 \times 0.7870 = 0.1868$
- $e^2 = 0.3807$, $e^4 = 0.1449$
- 분자: $1 + \tfrac{73}{24}\times0.3807 + \tfrac{37}{96}\times0.1449 = 1 + 1.1589 + 0.0559 = 2.2148$
- $f(0.617) = 2.2148/0.1868 \approx 11.86$

(b) 원형 공식에 이심률 보정 추가:

$$\dot{T}_b = -\frac{192\pi G^{5/3}}{5c^5}\left(\frac{T_b}{2\pi}\right)^{-5/3}\frac{m_1 m_2}{(m_1+m_2)^{1/3}} \cdot f(e)$$

$G^{5/3}/c^5 = (6.674\times10^{-11})^{5/3}/(3\times10^8)^5$, $(T_b/2\pi)^{-5/3}$ 등을 대입하면 $\dot{T}_b \approx -2.40 \times 10^{-12}$ (무차원 — 초/초) $\approx -2.40 \times 10^{-12}$.

이를 초당으로 환산: 1년 = 3.156×10⁷ s 이므로 약 −7.57×10⁻⁵ s/year.

(c) 합병까지: $a_0 = GM(T_b/2\pi)^{2/3}/M^{1/3}$ 로 $a_0 \approx 1.95\times10^9$ m. 합병 시간 $\tau \sim \frac{12}{19}\frac{c_0^4}{4\beta}$에서 이심률 보정 포함 Peters 공식으로 약 $3 \times 10^8$ 년 후 합병 예정.

</details>

---

**문제 3 (논문 비평)** 테일러(1994년 노벨 강연 논문)에서 헐스-테일러 펄서 관측 자료의 누적 공전 주기 이동이 GR 예측 곡선과 일치함을 보이는 유명한 그래프가 있다. (a) 이 그래프에서 y축이 "누적 위상 이동(cumulative period shift)" 인 이유와 이것이 $\dot{T}_b$ 와 어떻게 연결되는지 설명하라. (b) "은하 가속도 보정(galactic acceleration correction)" 이 왜 필요한지 설명하라.

<details><summary>해설</summary>

(a) 단순 $\dot{T}_b$ 측정 대신 누적 위상 이동을 쓰는 이유: $\dot{T}_b$ 는 매우 작은 수($\sim 10^{-12}$)로, 1-2회 공전의 주기 차이는 측정 정밀도보다 작다. 반면 수십 년에 걸친 **누적** 이동:

$$\Delta T_b(t) = \frac{1}{2}\dot{T}_b \cdot t^2$$

은 수년 후 수십 초 단위가 되어 측정 가능하다. 이 포물선형 누적 이동이 GR 예측 $\Delta T_b = \tfrac{1}{2}\dot{T}_b^{\text{GR}} t^2$ 과 일치함을 보인 것이 테일러 그래프의 핵심이다.

(b) 펄서는 지구에 대해 상대 운동(고유 운동)을 하며, 이 고유 운동이 도플러 효과를 통해 겉보기 주기 감소에 기여한다 (Shklovskii 효과: $\dot{T}_b^{\text{obs}} = \dot{T}_b^{\text{intrinsic}} + \dot{T}_b^{\text{Shklovskii}}$). 또한 지구-펄서 계가 은하 중심 주위를 공전하는 가속도가 시선 방향 성분을 가지면 또 다른 겉보기 주기 변화가 생긴다(은하 가속도 보정). 이 두 효과를 관측으로 독립적으로 결정하여 빼내야 순수한 중력파 복사로 인한 $\dot{T}_b^{\text{GR}}$ 를 얻을 수 있다.

</details>

---

## 🧮 수치 실험

### 실험 1: 사중극 복사 세기와 공전 주기 감소

```python
import numpy as np
import matplotlib.pyplot as plt

# ─────────────────────────────────────────
# 원형 궤도 쌍성에서 중력파 복사 세기 계산
# P = 32G^4 m1² m2² (m1+m2) / (5c⁵ a⁵)
# 그리고 공전 주기 감소율 T_dot_b
# ─────────────────────────────────────────

G = 6.674e-11        # m³/(kg s²)
c = 3e8              # m/s
M_sun = 1.989e30     # kg
yr = 3.156e7         # s

def gw_power_circular(m1, m2, a):
    """원형 궤도 중력파 복사 세기 [W]"""
    M = m1 + m2
    mu = m1 * m2 / M
    return 32*G**4 * m1**2 * m2**2 * M / (5 * c**5 * a**5)

def orbital_period(m1, m2, a):
    """케플러 공전 주기 [s]"""
    M = m1 + m2
    return 2*np.pi * np.sqrt(a**3 / (G*M))

def period_decrease_rate(m1, m2, a):
    """공전 주기 감소율 T_dot [무차원, s/s]"""
    T = orbital_period(m1, m2, a)
    P = gw_power_circular(m1, m2, a)
    E_orb = -G * m1 * m2 / (2 * a)
    # dT/dt = (3/2) T/a * da/dt, da/dt = P / (dE/da) 에서
    da_dt = -P / (G * m1 * m2 / (2 * a**2))
    dT_da = (2*np.pi) / (G*(m1+m2)) * (3/2) * np.sqrt(a / (G*(m1+m2))) * a
    return dT_da * da_dt / T  # 무차원 (s/s)

# ────────────── 헐스-테일러 펄서 파라미터 ──────────────
m1_HT = 1.441 * M_sun
m2_HT = 1.387 * M_sun
# 이심률 e=0.617 에서 반장축 a 추정 (단순 원형 근사용)
T_b_HT = 27906.98  # s
M_HT = m1_HT + m2_HT
a_HT = (G * M_HT * (T_b_HT/(2*np.pi))**2)**(1/3)

P_HT = gw_power_circular(m1_HT, m2_HT, a_HT)
T_dot_HT = period_decrease_rate(m1_HT, m2_HT, a_HT)

print("=" * 55)
print("헐스-테일러 펄서 (PSR B1913+16) 중력파 계산")
print("=" * 55)
print(f"  궤도 반장축:   a = {a_HT:.3e} m = {a_HT/1.5e11:.3f} AU")
print(f"  공전 주기:     T_b = {T_b_HT/3600:.3f} 시간")
print(f"  중력파 세기:   P = {P_HT:.3e} W")
print(f"  태양 광도 대비: P/L_sun = {P_HT/3.828e26:.3e}")
print(f"  주기 감소율:   T_dot = {T_dot_HT:.3e} (s/s)")
print(f"  연간 감소:     {T_dot_HT * yr * 1e6:.4f} μs/year")
print(f"  GR 관측값:    -76.5 μs/year (이심률 보정 포함)")
print()

# 이심률 보정 함수
e = 0.617
f_e = (1 + 73/24 * e**2 + 37/96 * e**4) / (1 - e**2)**(7/2)
print(f"  이심률 보정 f(e={e}) = {f_e:.4f}")
print(f"  이심률 보정 포함 T_dot = {T_dot_HT * f_e:.3e} (s/s)")
print(f"  = {T_dot_HT * f_e * yr * 1e6:.2f} μs/year")
print("  (이심률 ≫0 이므로 원형 근사보다 ~12배 빠름)")

# ────────────── 여러 궤도 반지름에서 P 비교 ──────────────
print("\n" + "=" * 55)
print("궤도 반지름 vs 중력파 복사 세기 (1+1 태양질량)")
print("=" * 55)
m1 = m2 = M_sun
a_vals = np.array([1e8, 1e9, 1e10, 1e11]) # m
for a in a_vals:
    P = gw_power_circular(m1, m2, a)
    T = orbital_period(m1, m2, a)
    print(f"  a = {a:.0e} m: P = {P:.2e} W, T_b = {T:.2e} s = {T/3600:.1f} h")

# ────────────── 합병 시간 추정 (Peters 공식, 원형) ──────────────
print("\n" + "=" * 55)
print("합병 시간 추정 (원형 궤도 Peters 공식)")
print("=" * 55)

def merger_time_circular(m1, m2, a0):
    """원형 궤도 합병 시간 [s]"""
    mu = m1*m2/(m1+m2)
    M = m1+m2
    return (12/19) * (c**5 * a0**4) / (32 * G**3 * mu * M**2 / 5) * (5/256)
    # Peters: T = 12/19 * 1/(4beta) * c0^4, c0=a0, beta = 64/5 G³m1m2M/c⁵

def merger_time_peters(m1, m2, a0):
    beta = 64/5 * G**3 * m1 * m2 * (m1+m2) / c**5
    return a0**4 / (4 * beta)

tau_HT = merger_time_peters(m1_HT, m2_HT, a_HT)
print(f"  헐스-테일러 (원형 근사): τ ~ {tau_HT/yr:.2e} 년")
print(f"  (이심률 보정 포함 실제 값: ~3×10⁸ 년)")

# ────────────── 복사 세기 vs a 그래프 ──────────────
a_range = np.logspace(7, 12, 500)
P_range = gw_power_circular(M_sun, M_sun, a_range)
T_range = orbital_period(M_sun, M_sun, a_range)

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(13, 5))
fig.suptitle('중력파 복사: 원형 궤도 쌍성 ($m_1 = m_2 = M_\\odot$)', fontsize=13)

ax1.loglog(a_range/1.5e11, P_range, 'b-', lw=2)
ax1.axvline(a_HT/1.5e11, color='r', ls='--', lw=1.5, label=f'헐스-테일러 $a$')
ax1.set_xlabel('궤도 반장축 $a$ [AU]', fontsize=12)
ax1.set_ylabel('복사 세기 $P$ [W]', fontsize=12)
ax1.set_title('$P \\propto a^{-5}$ (급격한 증가)', fontsize=11)
ax1.legend(); ax1.grid(alpha=0.3)

ax2.loglog(T_range/3600, P_range/3.828e26, 'g-', lw=2)
ax2.set_xlabel('공전 주기 $T_b$ [시간]', fontsize=12)
ax2.set_ylabel('복사 세기 $P$ [$L_\\odot$]', fontsize=12)
ax2.set_title('$P \\propto T_b^{-10/3}$ (Peters)', fontsize=11)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('gw_quadrupole_power.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2: 사중극 모멘트의 수치 미분과 복사 세기

```python
import numpy as np

# ─────────────────────────────────────────
# 원형 궤도의 사중극 모멘트를 수치로 계산하고
# 3차 미분을 취해 복사 세기 확인
# ─────────────────────────────────────────

G, c, M_sun = 6.674e-11, 3e8, 1.989e30
m1 = m2 = M_sun
M = m1 + m2
a = 1e9  # m (시각화 편의)
mu = m1 * m2 / M
Omega = np.sqrt(G * M / a**3)

t = np.linspace(0, 4*np.pi/Omega, 100000)
dt = t[1] - t[0]

# 위치
x1 = (m2/M) * a * np.cos(Omega * t)
y1 = (m2/M) * a * np.sin(Omega * t)
x2 = -(m1/M) * a * np.cos(Omega * t)
y2 = -(m1/M) * a * np.sin(Omega * t)

# 사중극 모멘트
Q_xx = m1*(x1**2) + m2*(x2**2) - (m1*(x1**2+y1**2) + m2*(x2**2+y2**2))/3
Q_yy = m1*(y1**2) + m2*(y2**2) - (m1*(x1**2+y1**2) + m2*(x2**2+y2**2))/3
Q_xy = m1*x1*y1 + m2*x2*y2

# 3차 수치 미분
dddQ_xx = np.gradient(np.gradient(np.gradient(Q_xx, dt), dt), dt)
dddQ_yy = np.gradient(np.gradient(np.gradient(Q_yy, dt), dt), dt)
dddQ_xy = np.gradient(np.gradient(np.gradient(Q_xy, dt), dt), dt)

# 시간 평균 복사 세기 (수치)
P_numerical = G/(5*c**5) * np.mean(dddQ_xx**2 + dddQ_yy**2 + 2*dddQ_xy**2)
P_analytical = 32*G**4*m1**2*m2**2*M / (5*c**5*a**5)

print("=" * 50)
print("사중극 공식 수치 검증")
print("=" * 50)
print(f"  수치 계산:  P = {P_numerical:.4e} W")
print(f"  해석 공식:  P = {P_analytical:.4e} W")
print(f"  상대 오차:  {abs(P_numerical-P_analytical)/P_analytical*100:.3f}%")
print(f"  → 사중극 복사 공식 수치 검증 완료 □")
```

---

<div align="center">

[◀ 이전: 중력파의 성질](./02-gw-properties.md) · [🏠 README](../README.md) · [다음: LIGO 검출 ▶](./04-ligo-detection.md)

</div>

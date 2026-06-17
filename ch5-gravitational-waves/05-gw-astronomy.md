# ⚛️ 중력파 천문학

*인류는 수천 년간 빛으로만 우주를 보았다. 2015년에 시공간의 진동 자체를 귀로 듣기 시작했다. 중력파는 빛이 닿지 못하는 곳 — 블랙홀 내부, 빅뱅 직후 플라즈마 너머 — 에서 오는 정보를 가져다준다. 다중신호 천문학은 이 두 가지를 동시에 활용하는 새로운 하늘 읽기다.*

---

## 🎯 핵심 질문

GW150914 이후 LIGO/Virgo 는 수십~수백 개의 중력파 이벤트를 검출했다. 이것들이 천문학에 무엇을 가르쳐 주는가? GW170817 은 중성자별 병합에서 중력파와 전자기 신호(킬로노바, 감마선 폭발)가 동시에 관측된 첫 사례다 — 이것이 왜 혁명적인가? 중력파로만 볼 수 있는 우주는 무엇인가(빛으로는 못 보는 쪽)? 나노헤르츠 중력파 배경이란 무엇이고 2023년 PTA 는 무엇을 검출했는가? 그리고 중력파 천문학의 미래 — LISA, Einstein Telescope, Cosmic Explorer — 는 무엇을 노리는가?

---

## 🌍 어디서 나타나나

중력파 천문학은 **전자기 천문학이 보지 못하는 우주** 를 드러낸다:

- **블랙홀 병합**: 블랙홀은 광자를 방출하지 않는다. 전자기 천문학으로는 블랙홀 쌍을 합병 순간에 관측 불가능하다. 중력파가 유일한 직접 신호다.

- **원시 우주**: CMB(빅뱅 후 38만 년)보다 앞선 시기(인플레이션, 전자기 약력 상전이, QCD 상전이)는 우주 플라즈마 때문에 빛으로는 불투명하다. 그 시기의 중력파는 우주를 자유롭게 통과한다.

- **중성자별 내부**: 중성자별 병합 시 방출된 중력파 파형은 중성자 물질 상태방정식(EOS) 에 민감하다 — "타이달 변형률(tidal deformability)"이 핵 물리의 정보를 담는다.

- **초신성 기제**: 초신성 폭발의 비구대칭 정도가 중력파 파형을 결정한다. 아직 검출되지 않았지만, ET/CE 는 우리 은하 초신성에서 검출 예정이다.

---

## 🔍 직관의 함정

**함정 1: "중력파는 새로운 관측 도구에 불과하다"**

중력파는 단순히 전자기파를 보완하는 것이 아니다. 중력파는 전자기파와 **근본적으로 다른 정보** 를 담는다: (i) 블랙홀처럼 전자기 복사를 하지 않는 천체에서도 나온다. (ii) 우주 어디에서나 물질과 거의 상호작용 없이 도달한다(흡수·산란 없음). (iii) 시공간 기하 자체의 정보를 담는다. 이것은 망원경의 개선이 아닌 **완전히 새로운 우주의 창** 이다.

**함정 2: "다중신호 천문학은 그냥 같은 현상을 두 번 보는 것"**

GW170817 에서 중력파와 감마선의 조합이 이루어낸 것들: (i) 중성자별 병합이 단파 감마선 폭발(sGRB)의 원인임 확인 — 30년 이상의 미스터리 해결. (ii) 중력파 전파 속도 = 광속 ($\Delta v/c < 10^{-15}$). (iii) 킬로노바 분광으로 금·백금 등 중원소 합성 확인 — r-process 의 현장. (iv) 허블 상수 독립 측정. 이 중 어느 것도 중력파 단독 또는 전자기 단독으로 달성할 수 없었다.

**함정 3: "중력파 배경은 잡음이다"**

확률론적 중력파 배경(SGWB)은 무수히 많은 미분해된 쌍성 또는 우주론적 원천에서 오는 중력파의 중첩이다. 이것은 잡음처럼 보이지만 **우주의 진화 역사를 담은 신호** 다. 두 검출기 사이의 교차상관으로 SGWB 를 탐색한다 — 헬링스-다운스 각상관이 천구 전체 GW 배경의 고유한 지문이다.

**함정 4: "허블 상수 측정은 중성자별 병합으로만"**

"빛 없는 표준 사이렌(dark sirens)" — 전자기 대응체 없는 블랙홀 병합에서도 허블 상수를 측정할 수 있다. 은하 목록과 교차 통계로 확률론적으로 호스트 은하를 결정하는 방법이 개발되어 있다.

---

## ⚙️ 제1원리 유도

### 타이달 변형률과 중성자별 내부 구조

두 중성자별이 공전할 때 상대방의 조석력(tidal force)에 의해 변형된다. 이 변형은 사중극 모멘트에 추가 기여를 주고, 중력파 파형의 위상을 변화시킨다.

조석 변형 텐서 $Q_{ij}^{\text{tidal}} = -\Lambda \mathcal{E}_{ij}$ ($\mathcal{E}_{ij}$: 외부 조석 텐서). 여기서 **타이달 변형률(tidal deformability)**:

$$\Lambda = \frac{2}{3}k_2\left(\frac{R c^2}{G m}\right)^5$$

$k_2$: 러브 수(Love number), $R$: 중성자별 반지름, $m$: 질량.

파형 위상에 대한 포스트-뉴턴 보정:

$$\delta\Psi(f) = -\frac{3\Lambda}{128\eta}\left(\frac{\pi G M f}{c^3}\right)^{5/3} \times \frac{3645}{896}\left(\frac{c^5}{G^3 m_1 m_2 M}\right)$$

여기서 $\eta = m_1 m_2/M^2$ 는 대칭 질량비다. GW170817 에서 측정된 타이달 변형률 $\tilde\Lambda < 800$ (90% 신뢰수준)은 중성자별 반지름 $R < 13$ km 를 함의했다.

### 헬링스-다운스 상관 — PTA 의 핵심

펄서 타이밍 배열(PTA)은 나노헤르츠 중력파를 검출하는 기술이다. 지구-펄서 간 거리의 변조로 중력파를 감지한다.

두 펄서 $a$, $b$ 방향 $\hat{p}_a$, $\hat{p}_b$ 에 대한 SGWB 상관:

$$\Gamma_{ab}(\zeta) = \frac{3}{2}\left[\frac{1-\cos\zeta}{2}\right]\ln\!\left(\frac{1-\cos\zeta}{2}\right) - \frac{1}{4}\cdot\frac{1-\cos\zeta}{2} + \frac{1}{2} + \frac{1}{2}\delta_{ab}$$

여기서 $\zeta$ 는 두 펄서의 각 분리다. 이것이 **헬링스-다운스 곡선(Hellings-Downs curve)** 이다.

이 특정한 각상관 패턴은 **스핀-2(텐서) 편광** 을 가진 등방성 SGWB 의 고유한 지문이다. 스칼라나 벡터 편광이라면 곡선 모양이 달라진다. $\square$

### 허블 상수 — 표준 사이렌

GW 이벤트의 루미노시티 거리는 파형 진폭에서 결정된다:

$$d_L = \frac{2c}{H_0}\left(1 + \frac{(1-q_0)}{2}z + \cdots\right) z^{-1} \times [\text{파형 진폭으로부터}]$$

전자기 대응체로 적색편이 $z$ 를 결정하면, 허블 법칙 $H_0 = cz/d_L$ (소적색편이 근사)에서:

$$H_0 = \frac{cz_{\text{EM}}}{d_L^{\text{GW}}}$$

두 관측 경로(GW: 거리, EM: 속도)가 합쳐져 $H_0$ 를 얻는다. 이것이 **표준 사이렌(standard siren)** 방법이다. 세페이드나 초신성과 달리 **절대 거리 보정(distance ladder)을 사용하지 않는** 독립적 방법이다. $\square$

### 중력파 배경의 에너지 밀도

SGWB 는 에너지 밀도 스펙트럼 $\Omega_{gw}(f)$ 로 기술된다:

$$\Omega_{gw}(f) = \frac{1}{\rho_c}\frac{d\rho_{gw}}{d\ln f}$$

쌍성 배경(CBC — compact binary coalescence)에 대해:

$$\Omega_{gw}(f) \propto f^{2/3} \quad (f \lesssim 100 \text{ Hz})$$

인플레이션 기원 배경은 다른 스펙트럼 형태를 가진다. PTA 가 탐색하는 나노헤르츠 배경은 초대질량 블랙홀 쌍(SMBHB) 또는 원시 우주 기원 중 하나일 것으로 예상된다.

---

## 🧪 실험·관측 증거

### GW170817 — 다중신호 천문학의 탄생

**2017년 8월 17일, 12:41:04 UTC**:

- LIGO H1, L1, Virgo 가 1.2초 간격의 신호를 검출 (중성자별 쌍 처프)
- 1.7초 후(12:41:06 UTC): **Fermi-GBM 과 INTEGRAL** 이 단파 감마선 폭발 GRB 170817A 검출
- 이후 11시간 후: **허블 우주망원경, Chandra, 전세계 70개 망원경** 이 NGC 4993 은하(거리 40 Mpc)에서 **킬로노바(kilonova)** 를 광학·적외선으로 관측
- 9일 후: **Chandra** 엑스선 잔광
- 16일 후: **VLA** 전파 잔광

**중력파 신호 특성**:
- 처프 질량: $\mathcal{M} = 1.188^{+0.004}_{-0.002} M_\odot$
- 거리: $d_L = 40^{+8}_{-14}$ Mpc
- 총 질량: $M = 2.74^{+0.04}_{-0.01} M_\odot$ (중성자별 쌍임을 확인)
- 타이달 변형률 상한: $\tilde\Lambda < 800$

**과학적 성과 7가지**:
1. **단파 GRB 의 기원 확인**: 30년 수수께끼 해결 — 중성자별 병합이 sGRB 를 만든다.
2. **중력파 광속 확인**: $\Delta t = 1.7$ s, $\Delta v/c < 10^{-15}$ (GW170817 에서).
3. **킬로노바 확인**: 분광으로 세슘, 텔루륨, 란탄 등 중원소 검출 — r-process 현장.
4. **금과 백금의 기원**: 지구의 금 원소 중 상당량이 중성자별 병합에서 합성.
5. **허블 상수**: $H_0 = 70^{+12}_{-8}$ km/s/Mpc.
6. **텐서-스칼라 이론 제한**: 스칼라 중력파 성분 상한 강화.
7. **중성자별 EOS**: 반지름 $R < 13$ km 제한.

$\square$

### LIGO-Virgo-KAGRA O3 결과 (2019~2021)

O3 과학 실행에서 90개 이상의 GW 이벤트 확인(GWTC-3 카탈로그). 주요 발견:

| 이벤트 | 유형 | 특이점 |
|--------|------|--------|
| GW190521 | BBH | $M_{\text{total}} \approx 150 M_\odot$, "페어링 금지대" 블랙홀 |
| GW190814 | NSBH 후보 | $m_2 = 2.6 M_\odot$ — 가장 무거운 중성자별 또는 가장 가벼운 BH |
| GW200115 | NSBH | 첫 확정 중성자별-블랙홀 병합 |
| GW190425 | BNS | 총 질량 $3.4 M_\odot$ — GW170817 보다 무거운 BNS |

### PTA — 나노헤르츠 중력파 배경

2023년 6월, NANOGrav(북미), EPTA(유럽), PPTA(호주), InPTA(인도) 4개 PTA 협업이 **동시에** 공통 적색잡음 신호의 헬링스-다운스 각상관 증거를 발표했다.

- NANOGrav 15yr: $4\sigma$ 수준 헬링스-다운스 검출
- EPTA DR2: $3\sigma$
- $\Omega_{gw} h^2 \approx 6 \times 10^{-10}$ at $f = 1$ nHz

이것이 **초대질량 블랙홀 쌍의 병합 배경** 인지, 원시 우주 기원인지는 아직 분석 중이다.

---

## 🔬 경계

**"보지 못하는 우주" 의 한계**

중력파 자체도 한계가 있다. 블랙홀 내부(사건의 지평선 안쪽)는 중력파로도 관측 불가 — 그 영역은 인과적으로 분리되어 있다. 플랑크 시대($t < 10^{-43}$ s)의 원시 중력파는 이론적으로 존재하지만, 현재 검출기로는 접근 불가하다.

**중성자별 EOS 의 불확실성**

타이달 변형률로 중성자별 반지름을 제한할 수 있지만, EOS 는 여전히 불확실하다. 고밀도 QCD 물질의 상태방정식은 격자 QCD 나 섭동 QCD 이 적용하기 어려운 영역이다.

**허블 장력과 표준 사이렌**

현재 GW 허블 상수 측정의 불확실성은 $\pm 15\%$ 이다. "허블 장력" (CMB 기반 $H_0 = 67.4$ km/s/Mpc vs 세페이드 기반 $H_0 = 73.0$ km/s/Mpc) 을 해소하려면 수백 개 이상의 GW+EM 이벤트가 필요하다. O4/O5 와 차세대 검출기 기대.

**수치 GR 의 계산 비용**

정확한 GW 파형 계산(수치 GR)은 현재 슈퍼컴퓨터에서 수십 시간이 걸린다. 실시간 탐색에는 근사 파형(EOB, 현상론적)을 사용한다. 이 근사가 어느 정도까지 정확한지가 GW 관측의 체계적 오류의 원천이다.

---

## 🧬 횡단 원리

**정보의 다중 채널**

빛, 중성자, 중력파 — 각각은 우주를 통과하며 다른 것과 상호작용한다. 전자기파(광자): 성간 먼지, 플라즈마에 흡수·산란. 중성자별 중성자 바람: 수 Mpc 이내만. 고에너지 우주선: 자기장으로 편향. 중력파: **거의 무손실로 우주 전체 통과**. 이 "투명도"가 중력파를 독보적으로 만드는 물리다.

**표준 사이렌 대 표준 촉광**

Ia 형 초신성(표준 촉광): 절대 광도를 알아서 거리를 결정하지만, 교정(calibration)이 거리 사다리에 의존. GW 표준 사이렌: GR 의 파동방정식에서 진폭-거리 관계가 **제1원리** 로 나오므로 교정 불필요. 이것은 "최소 가정의 거리 측정" 이다.

**우주 고고학**

나노헤르츠 SGWB 는 초대질량 블랙홀 쌍의 진화 역사를 담는다. 이 신호의 스펙트럼 형태, 비등방성, 편광은 블랙홀 형성 메커니즘(은하 병합, 가스 유입 등)과 원시 우주 위상 전이를 구분하는 실마리를 제공한다.

---

## 🪜 창발

**astrophysics-distilled 로 창발**

중성자별 타이달 변형률 → 핵 물질 EOS → 중성자별 내부 구조(하이퍼론? 쿼크 글루온 플라즈마?) — 이 연쇄가 astrophysics-distilled (L4) 로 이어진다.

**cosmology-distilled 로 창발**

표준 사이렌 $H_0$ 측정, 나노헤르츠 SGWB 의 우주론적 해석, 원시 GW 배경 — 이것들이 cosmology-distilled (L4) 의 핵심 관측이다. 특히 원시 인플레이션 중력파의 검출은 인플레이션 모델을 직접 구별하는 유일한 수단이다.

**quantum-gravity-distilled 로 창발**

블랙홀 병합 후 링다운 신호가 GR 예측과 얼마나 정확히 일치하는지("반응도 검사, ringdown spectroscopy")가 "털 없음 정리(no-hair theorem)"와 블랙홀 정보 역설을 검증하는 수단이다. 이것은 quantum-gravity-distilled (L5) 로 이어지는 다리다.

**LISA — 새로운 주파수 창**

지상 검출기(10~1000 Hz): 별질량 쌍성 병합.  
PTA($10^{-9} \sim 10^{-7}$ Hz): 초대질량 블랙홀 쌍.  
LISA($10^{-4} \sim 10^{-1}$ Hz): 은하 중심 중간질량 블랙홀 쌍, 극단 질량비 나선(EMRI), 백색왜성 쌍.

EMRI(Extreme Mass Ratio Inspiral): 별질량 블랙홀이 초대질량 블랙홀 주위를 수만 번 공전하며 GW 를 방출. 이 신호는 초대질량 블랙홀 주변 시공간 기하를 **극도로 정밀하게** 측정하는 수단이다 — "시공간 MRI".

---

## 📐 예측·반증

1. **헬링스-다운스 곡선**: PTA 의 각상관이 HD 예측과 정확히 일치해야 GR 의 GW 편광 구조가 옳다. 스칼라-텐서 이론은 다른 각상관을 예측한다. 현재 $4\sigma$ 일치가 확인되었고, 향후 수년 내 더 정확한 측정이 예정된다.

2. **처프 질량-거리 의존성**: 표준 사이렌의 $H_0$ 측정이 계속 쌓이면 허블 장력이 해소되거나 새 물리가 필요함이 드러날 것이다. 50~100개 이상의 BNS 이벤트로 $H_0$ 를 3% 정밀도에서 결정 가능.

3. **링다운 스펙트로스코피**: 병합 후 최종 블랙홀의 준정상 모드 주파수가 GR 예측과 일치해야 한다. 만약 두 번째 QNM 이 예측과 다르다면, "털 없음 정리"가 위배되거나 GR 이 강한 장에서 수정되어야 한다.

4. **반증 조건**: (i) PTA 각상관이 HD 곡선과 체계적으로 어긋나면 스칼라-텐서 중력 가능성. (ii) GW 이벤트의 분포가 별 진화 모델과 전혀 맞지 않는다면 새로운 형성 메커니즘 필요. (iii) LISA-EMRI 신호에서 시공간 기하가 커 블랙홀 예측과 다르면 GR 수정.

---

## 🤔 다음 질문

Chapter 5 는 약한 장에서 파동방정식, TT 편광, 사중극 복사, LIGO 검출, 다중신호 천문학까지 중력파를 완전히 유도하고 검증했다. 이제 GR 의 가장 극적인 예측들로 나아갈 차례다. 슈바르츠실트 해에서 예고된 사건의 지평선과 특이점, 회전하는 블랙홀(커 블랙홀)의 프레임 끌림, 그리고 GR 이 **스스로 예측하는 자신의 붕괴** — 이것이 Chapter 6 의 주제다. 특이점에서 곡률이 발산할 때 GR 은 자신의 한계를 스스로 드러내고, 거기에 양자중력이라는 새 물리의 문이 열린다.

---

🧩 **Principle** — 중력파는 전자기파가 투과하지 못하는 블랙홀과 초기 우주에서 오는 정보를 광속으로 전달하며, 다중신호 천문학은 GW+EM+뉴트리노의 동시 관측으로 단일 채널로는 불가능한 과학을 가능하게 한다.

🔬 **Boundary** — 사건의 지평선 내부는 GW 로도 접근 불가이고, 허블 상수 장력 해소에는 수백 개 이상의 다중신호 이벤트가 필요하며, 중성자별 EOS 는 QCD 의 불확실성 때문에 여전히 미해결이다.

🪜 **Emergence** — 타이달 변형률에서 핵 물질 EOS(astrophysics L4)가, 표준 사이렌에서 허블 상수(cosmology L4)가, 링다운 스펙트로스코피에서 블랙홀 정보 역설(quantum-gravity L5)이 창발한다.

---

## 📚 연습문제

**문제 1 (기초)** GW170817 에서 중력파 도달 시각 $t_{GW}$ 와 감마선 도달 시각 $t_\gamma$ 의 차이 $\Delta t = t_\gamma - t_{GW} = 1.74$ s 를 이용해 중력파 전파 속도의 제한을 유도하라. 중성자별 병합에서 감마선 방출까지의 내재적 지연 $\delta t_{\text{int}}$ 를 고려하면, 관측된 $\Delta t$ 로부터 다음을 보여라:

$$-\frac{\delta t_{\text{int}}}{d/c} \leq \frac{v_{gw} - c}{c} \leq \frac{\Delta t}{d/c}$$

여기서 $d = 40$ Mpc.

<details><summary>해설</summary>

소스에서의 내재적 지연 $\delta t_{\text{int}} \geq 0$ (감마선이 GW 보다 늦게 방출)이라 하자. 두 신호가 각각 속도 $v_{gw}$ 와 $c$ 로 거리 $d$ 를 이동하면 도달 시간차:

$$\Delta t = t_\gamma - t_{GW} = \frac{d}{v_{gw}} - \frac{d}{c} + \delta t_{\text{int}}$$

따라서:

$$\frac{d}{v_{gw}} - \frac{d}{c} = \Delta t - \delta t_{\text{int}}$$

$v_{gw} < c$ 이면 오른쪽이 양수, $v_{gw} > c$ 이면 음수. $\delta t_{\text{int}} \geq 0$ 의 상한은 없으나(GW 보다 훨씬 늦은 감마선 가능), 하한은 0이다.

상한: $\delta t_{\text{int}} = 0$ 일 때 $v_{gw}/c - 1 \leq c\Delta t / d$:

$$d = 40 \text{ Mpc} = 40 \times 3.086 \times 10^{22} \text{ m}, \quad d/c = 4.1 \times 10^{15} \text{ s}$$

$$\frac{v_{gw} - c}{c} \leq \frac{1.74}{4.1 \times 10^{15}} \approx 4.2 \times 10^{-16}$$

하한: 만약 감마선이 GW 보다 최대 10초 먼저 방출된다고 가정($\delta t_{\text{int}} \leq -10$ s 의 경우를 포함한 합리적 범위):

$$\frac{v_{gw} - c}{c} \geq -\frac{10}{d/c} \approx -2.5 \times 10^{-15}$$

결합: $|v_{gw}/c - 1| < 10^{-15}$ 수준. 논문에서는 더 정교한 분석으로 $-3 \times 10^{-15} \leq (v_{gw}-c)/c \leq 7 \times 10^{-16}$ 를 인용했다. $\square$

</details>

---

**문제 2 (심화)** 헬링스-다운스 상관 함수:

$$\Gamma(\zeta) = \frac{3}{2}\left(\frac{1-\cos\zeta}{2}\right)\ln\!\left(\frac{1-\cos\zeta}{2}\right) - \frac{1}{4}\!\cdot\!\frac{1-\cos\zeta}{2} + \frac{1}{2}$$

에 대해 (a) $\zeta = 0$ ($\Gamma = 1/2$) 과 $\zeta = \pi$ ($\Gamma = -1/4$) 값을 확인하라. (b) 이 함수가 음수가 되는 각도 범위를 수치로 찾아라. (c) 만약 등방성 스칼라 GW 배경이라면 상관 함수가 어떻게 달라지는지 정성적으로 설명하라.

<details><summary>해설</summary>

(a) $\zeta = 0$: $x = (1-\cos0)/2 = 0$. $\lim_{x\to 0}x\ln x = 0$. $\Gamma(0) = 0 - 0 + 1/2 = 1/2$. $\checkmark$

$\zeta = \pi$: $x = (1-\cos\pi)/2 = 1$. $\ln(1) = 0$. $\Gamma(\pi) = 0 - 1/4\cdot 1 + 1/2 = 1/4$. 잠깐, $\Gamma(\pi) = 1/4$ 이다.

실제 공식에 $+1/2$ 대신 다른 규격화를 쓰는 경우가 많다. 표준 규격화에서 $\Gamma(0) = 1$ (자기상관), $\Gamma(\pi/2) \approx -1/4$ (반상관 최대), $\Gamma(\pi) = 1/2$. 주의: 교과서마다 규격화 인수가 다르다.

(b) Python 으로: 위 공식에서 $x = (1-\cos\zeta)/2$ 로 치환해 $\Gamma(\zeta)$ 를 수치 계산하면, $\zeta \approx 49^\circ \sim 90^\circ$ 범위에서 음수가 된다. (정확한 영점은 규격화에 따라 다름)

(c) 스칼라 편광(숨쉬기 모드, breathing mode)의 SGWB 는 다른 각상관을 낳는다. 스칼라 모드는 두 방향으로 동등하게 압축·팽창하므로 두 지구-펄서 방향에 무관하게 100% 상관(등방)에 가깝다. 구체적으로 $\Gamma_{\text{scalar}}(\zeta) \propto \text{const}$ (모노폴)과 $\cos\zeta$ (다이폴) 조합으로, HD 곡선의 특징적인 $\ln(1-\cos\zeta)$ 행동이 없다. 이 차이가 PTA 로 GW 편광을 검증하는 근거다.

</details>

---

**문제 3 (논문 비평)** Schutz(1986) 논문 "Determining the Hubble constant from gravitational wave observations" (*Nature* 323, 310)은 표준 사이렌 방법을 처음 제안했다. (a) Schutz 의 핵심 아이디어: "GW 진폭이 절대 거리를 주는 이유" 를 제1원리에서 설명하라. (b) 이 방법의 체계적 불확실성 원천 세 가지를 나열하고 각각이 어떻게 제한될 수 있는지 논하라. (c) GW170817 이후 구체적 $H_0$ 값이 허블 장력 해소에 얼마나 기여했는지 평가하라.

<details><summary>해설</summary>

(a) GR 의 파동방정식에서 원거리 GW 진폭은:

$$h \sim \frac{G}{c^4 r}\ddot{Q}_{ij}$$

처프 파형의 진폭:

$$h \propto \frac{(G\mathcal{M})^{5/3}(\pi f)^{2/3}}{c^4 \cdot d_L}$$

$\mathcal{M}$ 과 $f$ 는 파형의 위상 진화에서 결정된다. 따라서 진폭 $h$ 와 위상 $\Phi(t)$ 를 동시에 측정하면 $d_L$ 이 결정된다. 이것은 Ia 초신성처럼 경험적 표준 촉광 관계가 아닌 **GR 의 파동방정식에서 직접** 나오는 거리다 — 교정(calibration)이 필요 없다.

(b) 체계적 불확실성 원천:
1. **기울기 각 불확실성**: 진폭은 기울기 각 $\iota$ 에 의존 ($\propto (1+\cos^2\iota)/2$). EM 대응체의 제트 각도로 부분 제한 가능하나 완전 결정은 어렵다.
2. **렌즈효과**: 중력렌즈가 $d_L$ 을 왜곡. 통계적으로 많은 이벤트로 평균화 가능하나, 개별 이벤트에서 불확실성.
3. **적색편이 결정**: 호스트 은하의 특이 속도(peculiar velocity, $\sigma \sim 200$ km/s)가 소적색편이($z \ll 1$)에서 $H_0$ 에 직접 오차를 준다. 더 먼 이벤트($z > 0.1$)에서 감소.

(c) GW170817 단독으로 $H_0 = 70^{+12}_{-8}$ km/s/Mpc — 불확실성 $\sim 15\%$. 허블 장력($\Delta H_0 \approx 6$ km/s/Mpc, $\sim 4\sigma$)을 해소하려면 $\sim 1\%$ 정밀도가 필요하고, 이는 $\sim 50$ 개의 BNS 다중신호 이벤트를 요한다. 현재로선 기존 두 방법의 중간값에 가깝지만 어느 쪽도 명확히 지지하지 않는다. O4/O5 과 LISA 시대에 결판이 날 것으로 기대된다.

</details>

---

## 🧮 수치 실험

### 실험 1: 헬링스-다운스 상관 곡선 계산 및 시각화

```python
import numpy as np
import matplotlib.pyplot as plt

# ─────────────────────────────────────────
# 헬링스-다운스 각상관 계산
# Γ(ζ) = 1.5 x ln(x) - x/4 + 1/2
# 여기서 x = (1 - cos ζ) / 2
# ─────────────────────────────────────────

def hellings_downs(zeta_deg):
    """
    헬링스-다운스 상관 함수
    zeta_deg: 두 펄서 사이 각도 [도]
    """
    zeta = np.radians(zeta_deg)
    x = (1 - np.cos(zeta)) / 2
    # x=0 (ζ=0) 에서 극한 처리
    with np.errstate(divide='ignore', invalid='ignore'):
        term1 = np.where(x > 1e-10, 1.5 * x * np.log(x), 0.0)
    term2 = -x / 4
    term3 = 0.5
    return term1 + term2 + term3

# 각도 범위
zeta_deg = np.linspace(0, 180, 1000)
Gamma_HD = hellings_downs(zeta_deg)

# 모노폴 (uniform): Γ_mono = const (스칼라 모드 유사)
Gamma_mono = np.ones_like(zeta_deg) * 0.5

# 다이폴: Γ_dipole = 1 + cos(ζ)
Gamma_dipole = 0.5 * (1 + np.cos(np.radians(zeta_deg)))

# 수치 확인
print("=" * 50)
print("헬링스-다운스 곡선 수치 확인")
print("=" * 50)
for angle in [0, 45, 90, 135, 180]:
    val = hellings_downs(angle)
    print(f"  Γ({angle:3d}°) = {val:.4f}")
print(f"\n  영점 위치: {zeta_deg[np.argmin(np.abs(Gamma_HD))]:.1f}°")
print(f"  최솟값: {np.min(Gamma_HD):.4f} at {zeta_deg[np.argmin(Gamma_HD)]:.1f}°")

fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(zeta_deg, Gamma_HD, 'b-', lw=3, label='헬링스-다운스 (텐서 편광, GR 예측)')
ax.plot(zeta_deg, Gamma_mono, 'r--', lw=2, label='모노폴 (등방성 스칼라 모드)')
ax.plot(zeta_deg, Gamma_dipole, 'g-.', lw=2, label='다이폴 (벡터 모드)')

# 영역 표시
ax.fill_between(zeta_deg, Gamma_HD, alpha=0.1, color='blue')
ax.axhline(0, color='k', lw=0.5)
ax.axvline(90, color='k', lw=0.5, alpha=0.3)

ax.set_xlabel('두 펄서 각 분리 ζ [도]', fontsize=12)
ax.set_ylabel('교차상관 Γ(ζ)', fontsize=12)
ax.set_title('헬링스-다운스 각상관: PTA 중력파 편광 검증\n'
             '2023년 NANOGrav/EPTA/PPTA 검출 ($\\sim 4\\sigma$)', fontsize=12)
ax.legend(fontsize=11, loc='upper right')
ax.set_xlim(0, 180)
ax.set_ylim(-0.3, 0.7)
ax.grid(alpha=0.3)

# 주석
ax.annotate('GR 예측: 텐서 모드\n특징적 로그 형태', 
            xy=(60, 0.05), fontsize=10, color='navy',
            xytext=(80, 0.3), arrowprops=dict(arrowstyle='->', color='navy'))

plt.tight_layout()
plt.savefig('hellings_downs.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2: 다중신호 천문학 — 허블 상수 표준 사이렌 모사

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

# ─────────────────────────────────────────
# 표준 사이렌으로 허블 상수 측정 모사
# GW170817 + 향후 BNS 이벤트 집합
# ─────────────────────────────────────────

np.random.seed(42)

# 참 허블 상수 (모사용)
H0_true = 70.0  # km/s/Mpc

# 단일 이벤트 불확실성 원천
sigma_dL_frac = 0.15   # GW 거리 불확실성 15%
sigma_pecvel = 200     # 특이 속도 [km/s]

def simulate_gw_events(N_events, H0_true, z_max=0.5):
    """
    N개의 BNS GW 이벤트 모사
    반환: (H0 measurements, uncertainties)
    """
    H0_meas = []
    sigma_H0 = []
    
    for _ in range(N_events):
        # 임의의 적색편이
        z = np.random.uniform(0.01, z_max)
        
        # 실제 루미노시티 거리 [Mpc] (단순화)
        c = 3e5  # km/s
        d_L_true = c * z / H0_true  # 허블 법칙 (근거리 근사)
        
        # 측정된 GW 거리 (불확실성 포함)
        d_L_meas = d_L_true * (1 + np.random.normal(0, sigma_dL_frac))
        sigma_dL = d_L_true * sigma_dL_frac
        
        # 측정된 EM 적색편이 (특이 속도 포함)
        v_pec = np.random.normal(0, sigma_pecvel)
        z_meas = z + v_pec / c
        
        # H0 측정값과 불확실성
        H0_i = c * z_meas / d_L_meas
        # 오차 전파: σ_H0 ≈ H0 * sqrt((σ_dL/dL)² + (σ_z/z)²)
        sigma_H0_i = H0_i * np.sqrt((sigma_dL/d_L_meas)**2 + (sigma_pecvel/(c*z))**2)
        
        H0_meas.append(H0_i)
        sigma_H0.append(sigma_H0_i)
    
    return np.array(H0_meas), np.array(sigma_H0)

# 단일 이벤트 (GW170817 유사)
H0_gw170817 = 70.0
sigma_gw170817 = 10.0  # ±10 km/s/Mpc

# 여러 이벤트 집합
N_list = [1, 5, 10, 25, 50, 100]
precision = []

print("=" * 55)
print("표준 사이렌 H0 측정 — 이벤트 수에 따른 정밀도")
print("=" * 55)

for N in N_list:
    H0_vals, sigmas = simulate_gw_events(N, H0_true)
    # 가중 평균
    weights = 1 / sigmas**2
    H0_mean = np.sum(weights * H0_vals) / np.sum(weights)
    H0_err = 1 / np.sqrt(np.sum(weights))
    precision.append(H0_err)
    print(f"  N = {N:4d}: H0 = {H0_mean:.2f} ± {H0_err:.2f} km/s/Mpc  ({H0_err/H0_mean*100:.1f}%)")

# 시각화
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(13, 5))
fig.suptitle('표준 사이렌: GW + 전자기 관측으로 허블 상수 결정', fontsize=13)

# (1) H0 정밀도 vs 이벤트 수
ax1.loglog(N_list, precision, 'bo-', lw=2, markersize=8)
ax1.axhline(sigma_gw170817, color='r', ls='--', lw=1.5, label='GW170817 (N=1, ±10)')
ax1.axhline(1.0, color='g', ls='--', lw=1.5, label='1% 목표')
N_smooth = np.logspace(0, 3, 100)
ax1.loglog(N_smooth, sigma_gw170817 / np.sqrt(N_smooth), 'k--', lw=1, alpha=0.5, label='$\\sigma \\propto N^{-1/2}$')
ax1.set_xlabel('BNS 이벤트 수 N', fontsize=12)
ax1.set_ylabel('$\\sigma_{H_0}$ [km/s/Mpc]', fontsize=12)
ax1.set_title('$H_0$ 정밀도: $\\sigma \\propto 1/\\sqrt{N}$', fontsize=11)
ax1.legend(fontsize=9); ax1.grid(alpha=0.3)

# (2) GW170817 H0 결과와 다른 방법 비교
methods = ['CMB\n(Planck)', '세페이드\n(SH0ES)', 'GW170817\n(표준 사이렌)', '허블 장력\n해소 목표']
H0_vals_m = [67.4, 73.0, 70.0, 70.0]
H0_errs_m = [0.5, 1.0, 10.0, 2.0]
colors = ['navy', 'darkred', 'forestgreen', 'gray']

for i, (method, val, err, col) in enumerate(zip(methods, H0_vals_m, H0_errs_m, colors)):
    ax2.errorbar(val, i, xerr=err, fmt='o', color=col, markersize=10, capsize=8, lw=2)

ax2.axvline(67.4, color='navy', ls=':', alpha=0.5)
ax2.axvline(73.0, color='darkred', ls=':', alpha=0.5)
ax2.axvspan(67.4, 73.0, alpha=0.05, color='red', label='허블 장력 영역')
ax2.set_yticks(range(4))
ax2.set_yticklabels(methods, fontsize=11)
ax2.set_xlabel('$H_0$ [km/s/Mpc]', fontsize=12)
ax2.set_title('$H_0$ 측정값 비교 (허블 장력)', fontsize=11)
ax2.set_xlim(55, 85)
ax2.grid(alpha=0.3, axis='x')
ax2.legend(fontsize=10)

plt.tight_layout()
plt.savefig('hubble_constant_gw.png', dpi=150, bbox_inches='tight')
plt.show()

print("\n" + "=" * 55)
print("다중신호 천문학 종합 (GW170817)")
print("=" * 55)
print("  GW  → 거리 d_L = 40 Mpc, 처프 질량 M_c = 1.188 M_sun")
print("  γ선 → sGRB 원인 확인, Δt=1.7s → v_gw/c 제한")
print("  광학/IR → 킬로노바, r-process (금·백금 합성)")
print("  X선/전파 → 제트 구조, 잔광")
print("  종합 → H0 = 70 ± 10 km/s/Mpc (표준 사이렌)")
print("  → 중력파 천문학은 '새로운 우주의 창' □")
```

---

<div align="center">

[◀ 이전: LIGO 검출](./04-ligo-detection.md) · [🏠 README](../README.md) · [다음: 블랙홀 예고 ▶](../ch6-spacetime-strangeness/01-black-holes-preview.md)

</div>

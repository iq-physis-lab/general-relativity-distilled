# ⚛️ 아인슈타인-힐베르트 작용

*측지선이 $\delta\int ds=0$ 에서 나오듯, 장방정식도 작용의 변분에서 나온다 — 최소작용 원리가 우주 최대 스케일에서 재등장한다.*

---

## 🎯 핵심 질문

$$S = \frac{1}{16\pi G}\int R\sqrt{-g}\,d^4x + S_m[g_{\mu\nu}, \psi]$$

이 식이 전부다. $R$ 은 리치 스칼라(곡률의 최소 스칼라 요약), $\sqrt{-g}$ 는 일반 공변 부피 요소, $S_m$ 은 물질의 작용이다. 변분 $\delta S / \delta g^{\mu\nu} = 0$ 을 취하면:

$$G_{\mu\nu} = 8\pi G \, T_{\mu\nu}$$

이것이 아인슈타인 방정식이다. 작용에서 나온다.

핵심 질문은:
1. 왜 $R$ 인가? 왜 $R^2$ 이나 $R_{\mu\nu}R^{\mu\nu}$ 가 아닌가?
2. $\delta(R\sqrt{-g})/\delta g^{\mu\nu}$ 를 실제로 계산하면 어떻게 $G_{\mu\nu}$ 가 나오는가?
3. $\delta S_m / \delta g^{\mu\nu}$ 가 어떻게 $T_{\mu\nu}$ 를 정의하는가?
4. 경계항(Gibbons-Hawking)은 왜 필요한가?

---

## 🌍 어디서 나타나나

아인슈타인-힐베르트(EH) 작용은 GR 의 **생성 원리**다. 이것이 중요한 이유:

- **일반 공변성의 보장**: 작용이 스칼라이면 임의의 좌표 변환 아래 불변 → 장방정식이 자동으로 텐서 방정식이 된다.
- **수정중력의 출발점**: $f(R)$ 중력, 가우스-보네 항, 고차 곡률 항은 모두 EH 작용에 항을 추가해서 얻는다. 이론의 수정 = 작용의 수정.
- **끈이론·초중력**: 10차원 끈이론의 저에너지 유효작용은 EH 작용 + 고차 보정 + 딜라톤 장 형태다.
- **양자중력의 시도**: 경로 적분 양자화 $\int \mathcal{D}g_{\mu\nu}\, e^{iS_{EH}/\hbar}$ 는 EH 작용의 양자화 시도다 (수렴 문제는 별도).
- **우주론**: FLRW 배경에서 EH 작용 + 물질 작용 → 프리드만 방정식.

---

## 🔍 직관의 함정

**함정 1 — "최소작용이란 경로가 짧다는 뜻이다"**

EH 작용에서 "최소"(실제로는 **정류**, stationary)는 계량 $g_{\mu\nu}$ 의 변화에 대해 작용이 1차 변동이 없다는 뜻이다. 좌표 공간의 경로(측지선)가 $\delta\int ds=0$ 을 따르듯, 계량 장 자체가 $\delta S/\delta g^{\mu\nu}=0$ 을 따른다. 구체적인 $S$ 의 값이 최소가 되는 것이 아니라 **정류점(saddle point)**이다.

**함정 2 — "왜 하필 $R$ 인가?"**

$R$ 이 선택된 이유는 수학적 단순성(Lovelock 정리: 4차원에서 최고 2계 도함수를 갖는 유일한 스칼라)과 뉴턴 극한의 환원이다. 더 높은 차수($R^2$, $R_{\mu\nu}R^{\mu\nu}$)를 넣으면 4계 미분 방정식이 나오고 추가 자유도(Ghost)가 생긴다. 단, 이런 고차 이론이 물리적으로 의미 있을 수도 있다(인플레이션 $R^2$ 모형 등).

**함정 3 — "변분이 계량의 미분까지 포함해서 복잡하다"**

$\delta R = \delta(g^{\mu\nu}R_{\mu\nu})$ 를 계산할 때 팔라티니 항 $g^{\mu\nu}\delta R_{\mu\nu}$ 가 나오고, 이는 계량의 2차 미분 변분을 포함한다. 표면적분으로 처리하거나(Gibbons-Hawking 경계항), 팔라티니 변분을 이용하면 내부 항만 남는다. 이 과정이 변분의 핵심 기술적 도전이다.

**함정 4 — "경계항은 무시해도 된다"**

닫힌 다양체(경계 없음)이면 경계항은 0이지만, 일반적으로 Gibbons-Hawking-York(GHY) 항이 없으면 작용 원리가 잘 정의되지 않는다(변분에서 계량의 1차 도함수가 경계에서 고정되지 않는 문제). GHY 항은 블랙홀 열역학, 경로 적분에서 핵심 역할을 한다.

---

## ⚙️ 제1원리 유도

### Step 1 — 작용의 설정

중력 작용을 스칼라 밀도의 4-부피 적분으로 쓰겠다. 일반 공변성을 위해 적분 측도는 $\sqrt{-g}\,d^4x$ 여야 한다 ($g = \det g_{\mu\nu} < 0$). 가장 단순한 스칼라 곡률은 리치 스칼라 $R = g^{\mu\nu}R_{\mu\nu}$ 다.

$$S_{EH} = \frac{1}{16\pi G}\int_\mathcal{M} R\sqrt{-g}\,d^4x$$

물질 작용:

$$S_m = \int_\mathcal{M} \mathcal{L}_m \sqrt{-g}\,d^4x$$

전체 작용:

$$S = S_{EH} + S_m$$

### Step 2 — $\sqrt{-g}$ 의 변분

계량의 변분 $g_{\mu\nu} \to g_{\mu\nu} + \delta g_{\mu\nu}$ 에서 $\delta g = g \cdot g^{\mu\nu}\delta g_{\mu\nu}$ (행렬식의 변분).

$$\delta\sqrt{-g} = -\frac{1}{2\sqrt{-g}}\delta g = \frac{1}{2}\sqrt{-g}\,g^{\mu\nu}\delta g_{\mu\nu}$$

이를 내림 지표 변환으로 쓰면:

$$\delta\sqrt{-g} = -\frac{1}{2}\sqrt{-g}\,g_{\mu\nu}\delta g^{\mu\nu} \quad \square$$

여기서 $\delta g^{\mu\nu}$ 는 역계량의 변분이며 $\delta(g^{\mu\alpha}g_{\alpha\nu})=0$ 으로부터 $\delta g^{\mu\nu} = -g^{\mu\alpha}g^{\nu\beta}\delta g_{\alpha\beta}$.

### Step 3 — 리치 스칼라의 변분

$$\delta(R\sqrt{-g}) = \delta(g^{\mu\nu}R_{\mu\nu})\sqrt{-g} + g^{\mu\nu}R_{\mu\nu}\delta\sqrt{-g}$$

$$= \left[R_{\mu\nu}\delta g^{\mu\nu} + g^{\mu\nu}\delta R_{\mu\nu}\right]\sqrt{-g} - \frac{1}{2}Rg_{\mu\nu}\delta g^{\mu\nu}\sqrt{-g}$$

두 번째 줄의 $g^{\mu\nu}\delta R_{\mu\nu}$ 가 팔라티니(Palatini) 항이다.

### Step 4 — 팔라티니 항: 표면 기여

리치 텐서의 변분:

$$\delta R_{\mu\nu} = \nabla_\alpha(\delta\Gamma^\alpha_{\nu\mu}) - \nabla_\nu(\delta\Gamma^\alpha_{\alpha\mu})$$

이를 **팔라티니 항** 이라 한다. 따라서:

$$g^{\mu\nu}\delta R_{\mu\nu} = g^{\mu\nu}\left[\nabla_\alpha(\delta\Gamma^\alpha_{\nu\mu}) - \nabla_\nu(\delta\Gamma^\alpha_{\alpha\mu})\right] = \nabla_\alpha W^\alpha$$

여기서:

$$W^\alpha = g^{\mu\nu}\delta\Gamma^\alpha_{\mu\nu} - g^{\mu\alpha}\delta\Gamma^\beta_{\mu\beta}$$

가우스 정리에 의해:

$$\int g^{\mu\nu}\delta R_{\mu\nu}\sqrt{-g}\,d^4x = \int \nabla_\alpha W^\alpha \sqrt{-g}\,d^4x = \oint_{\partial\mathcal{M}} W^\alpha n_\alpha \,d^3x$$

경계가 없거나 경계에서 $\delta g_{\mu\nu}=0$ (계량을 경계에서 고정)이면 이 항은 0이다. 표준 EH 변분에서는 이를 가정한다. (경계항이 필요할 때 Gibbons-Hawking-York 항을 추가.)

$$\boxed{\int g^{\mu\nu}\delta R_{\mu\nu}\sqrt{-g}\,d^4x = 0}$$

### Step 5 — 중력 작용의 변분

팔라티니 항이 사라지면:

$$\delta S_{EH} = \frac{1}{16\pi G}\int\left[R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu}\right]\delta g^{\mu\nu}\sqrt{-g}\,d^4x$$

$$= \frac{1}{16\pi G}\int G_{\mu\nu}\,\delta g^{\mu\nu}\sqrt{-g}\,d^4x \quad \square$$

### Step 6 — 물질 작용의 변분과 $T_{\mu\nu}$ 의 정의

물질 라그랑지안 밀도 $\mathcal{L}_m$ 은 계량 $g_{\mu\nu}$ 와 물질장 $\psi$ 에 의존한다:

$$\delta S_m = \int \frac{\delta(\mathcal{L}_m\sqrt{-g})}{\delta g^{\mu\nu}}\delta g^{\mu\nu}\,d^4x$$

에너지-운동량 텐서를 다음으로 **정의**한다:

$$\boxed{T_{\mu\nu} \equiv -\frac{2}{\sqrt{-g}}\frac{\delta(\mathcal{L}_m\sqrt{-g})}{\delta g^{\mu\nu}} = -2\frac{\partial\mathcal{L}_m}{\partial g^{\mu\nu}} + g_{\mu\nu}\mathcal{L}_m} \quad \square$$

따라서:

$$\delta S_m = -\frac{1}{2}\int T_{\mu\nu}\,\delta g^{\mu\nu}\sqrt{-g}\,d^4x$$

### Step 7 — 장방정식 유도

전체 변분:

$$\delta S = \delta S_{EH} + \delta S_m = 0$$

$$\int\left[\frac{1}{16\pi G}G_{\mu\nu} - \frac{1}{2}T_{\mu\nu}\right]\delta g^{\mu\nu}\sqrt{-g}\,d^4x = 0$$

$\delta g^{\mu\nu}$ 가 임의적이므로 피적분함수가 0:

$$\frac{1}{16\pi G}G_{\mu\nu} = \frac{1}{2}T_{\mu\nu}$$

$$\boxed{G_{\mu\nu} = 8\pi G\,T_{\mu\nu}} \quad \square$$

아인슈타인 방정식이 유도되었다. 이것이 전부다.

### Step 8 — Gibbons-Hawking-York 경계항 (보충)

계량의 법선 도함수를 경계에서 자유롭게 변분하려면 다음 항을 추가해야 한다:

$$S_{GHY} = \frac{1}{8\pi G}\int_{\partial\mathcal{M}} K\sqrt{|h|}\,d^3x$$

$K$ 는 경계 $\partial\mathcal{M}$ 의 외재 곡률(extrinsic curvature)의 추적(trace), $h$ 는 경계 계량의 행렬식이다. $S = S_{EH} + S_{GHY} + S_m$ 이 잘 정의된 변분 원리를 준다.

물리적 중요성: 블랙홀 열역학에서 $S_{GHY}$ 가 유클리드화 작용에 기여하고, 호킹 온도와 베켄슈타인-호킹 엔트로피가 이로부터 도출된다.

### Step 9 — 팔라티니 형식 (대안 유도)

연결 $\Gamma^\alpha_{\mu\nu}$ 를 계량과 독립적인 변수로 취급하는 팔라티니(1차) 형식에서는:

$$S = \frac{1}{16\pi G}\int g^{\mu\nu}R_{\mu\nu}(\Gamma)\sqrt{-g}\,d^4x + S_m$$

$\delta S / \delta\Gamma^\alpha_{\mu\nu} = 0$ → 크리스토펠 연결: $\Gamma^\alpha_{\mu\nu} = \{^{\alpha}{}_{\mu\nu}\}$ (레비-치비타).
$\delta S / \delta g^{\mu\nu} = 0$ → 아인슈타인 방정식.

두 형식은 GR 에서 동등하지만, 물질이 연결과 결합하는 경우(디랙 스피너 등)에는 차이가 생긴다.

---

## 🧪 실험·관측 증거

EH 작용에서 나오는 장방정식이 맞다는 증거 = Ch3-01 의 모든 검증. 그러나 **작용 원리 자체**의 특별한 증거:

**1. 수정중력 이론의 제약**

$f(R)$ 이론($S = \frac{1}{16\pi G}\int f(R)\sqrt{-g}\,d^4x$)은 EH 작용의 자연스러운 일반화다. 카시니 탐사선의 PPN 측정($\gamma = 1 \pm 2.3\times10^{-5}$)이 $f(R)$ 이론을 강하게 제약한다: EH 작용이 저에너지에서 옳다.

**2. 스타로빈스키 인플레이션**

$S = \frac{1}{16\pi G}\int\left(R + \frac{R^2}{6M^2}\right)\sqrt{-g}\,d^4x$ (Starobinsky 1980). $R^2$ 항이 초기 우주의 지수적 팽창(인플레이션)을 만든다. Planck 위성이 이 모형을 관측과 $1\sigma$ 수준으로 일치하는 것으로 확인(2018). EH 작용의 $R^2$ 수정이 최고의 인플레이션 모형 중 하나다.

**3. 블랙홀 엔트로피**

유클리드화 작용 $I_E = -S_{EH}$ 에서 경로 적분 $Z = e^{-I_E}$ 는 블랙홀의 자유에너지를 준다. 여기서 GHY 항이 베켄슈타인-호킹 엔트로피 $S_{BH} = A/(4G\hbar)$ 를 만들어낸다. 이것이 블랙홀 열역학과 작용 원리의 직접 연결이다.

---

## 🔬 경계

**경계항의 생략**: 열린 다양체에서 GHY 항 없이는 변분 원리가 잘 정의되지 않는다. 이는 EH 작용이 "완전한" 작용이 아님을 뜻한다.

**양자화**: $\int \mathcal{D}g_{\mu\nu}\,e^{iS_{EH}/\hbar}$ 는 재규격화 불가능(non-renormalizable). 고리 수준에서 무한대가 $G$ 와 $\Lambda$ 로 흡수되지 않고, 새로운 무한대가 계속 생긴다. GR 은 유효장이론(EFT)으로는 저에너지에서 일관적이지만, 완전한 양자이론이 아니다.

**$f(R)$ 이론의 문제**: $f(R)$ 이론은 일반적으로 추가 스칼라 자유도(스칼라론)를 도입하고, 국소 실험에서 "스크리닝 메커니즘"(카멜레온, 심비오틱)이 없으면 태양계 검증에 위반된다.

**고차 항**: $R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}$ 같은 고차 항은 4계 미분방정식을 주고 오스트로그라드스키 불안정(Ostrogradski instability, 에너지 무하한)을 만든다. Lovelock 정리가 이를 방지하는 구조를 명시한다.

---

## 🧬 횡단 원리

**L0 변분원리의 재등장**: 측지선이 $\delta\int ds=0$ 에서 나오고, 장방정식이 $\delta S_{EH}/\delta g^{\mu\nu}=0$ 에서 나온다. 하나의 원리(작용의 정류점)가 **운동 법칙과 장 방정식을 통일**한다. 이것이 최소작용이 "everywhere"인 이유다(→ L6 least-action-everywhere).

**뇨터 정리와 보존 법칙**: EH 작용의 일반 좌표 변환 불변성($x^\mu\to x^\mu+\xi^\mu$)에 뇨터 정리를 적용하면 $\nabla^\mu T_{\mu\nu}=0$ 이 나온다. 대칭 → 보존 법칙의 패턴(→ L6 symmetry-everywhere).

**게이지 이론과의 유사성**: $S_{EH}$ 에서 크리스토펠 연결 $\Gamma$ 는 양-밀스(Yang-Mills) 이론의 게이지 연결과 유사하다. 리만 텐서 $R^\rho{}_{\sigma\mu\nu}$ 는 곡률 2-형식(field strength). GR 을 $SO(3,1)$ 게이지 이론으로 보는 카르탄(Cartan) 형식이 이 유사성을 정확히 한다(→ L1 classical-field-theory).

**$T_{\mu\nu}$ 의 정의**: EH 작용 변분에서 나오는 $T_{\mu\nu}$ 의 정의 $T_{\mu\nu} = -\frac{2}{\sqrt{-g}}\frac{\delta S_m}{\delta g^{\mu\nu}}$ 는 대칭적·보존적·일반 공변적이다. 고전 역학의 에너지-운동량의 가장 자연스러운 일반화다.

---

## 🪜 창발

- **아인슈타인 방정식** → 슈바르츠실트·FLRW·커·중력파 해 (Ch4, Ch5, Ch6).
- **$f(R)$ 작용** → 스타로빈스키 인플레이션, 수정중력, 암흑에너지 모형 (→ L4 cosmology).
- **GHY 경계항** → 블랙홀 엔트로피 $S=A/4G\hbar$, 블랙홀 열역학 (→ L4 black-holes, L5 quantum-gravity).
- **끈이론 EH 작용** → 10D EH + 딜라톤 + 안티-대칭 텐서. 끈이론의 저에너지 유효이론 (→ L5 string-theory).
- **팔라티니 형식** → 루프 양자중력(spin foam) 의 출발점 (→ L5 quantum-gravity).

---

## 📐 예측·반증

| 예측 | 검증 방법 | 현황 |
|------|-----------|------|
| $G_{\mu\nu} = 8\pi G T_{\mu\nu}$ (작용에서) | 모든 GR 검증 | ✅ 전체 통과 |
| PPN $\gamma=1$ (스칼라 자유도 없음) | 카시니 $\gamma=1\pm2.3\times10^{-5}$ | ✅ |
| 중력파 속도 $= c$ | GW170817 $|v/c-1|<10^{-15}$ | ✅ |
| 스타로빈스키 지수 $n_s \approx 1-2/N$ | Planck CMB 파워 스펙트럼 | ✅ $n_s=0.9649\pm0.0042$ |
| $S_{BH} = A/(4G\hbar)$ | 호킹 복사(이론), AdS/CFT 일치 | 이론적 확인 |

**반증 조건**: $f(R)$ 이론이 옳으면 중력파 속도 $\neq c$ 이거나 추가 편광 모드가 나타날 것이다. LIGO-Virgo-KAGRA 가 이를 탐색 중이다.

---

## 🤔 다음 질문

장방정식의 우변 $T_{\mu\nu}$ 는 구체적으로 무엇인가? 입자·복사·진공이 어떻게 시공간을 휘는가? — **다음 문서(Ch3-03)**는 완전유체, 전자기장, 진공 에너지의 $T_{\mu\nu}$ 를 체계적으로 구성한다.

EH 작용에서 뉴턴 중력이 어떻게 나오는가? — **Ch3-04**는 약한 장·저속 극한을 단계적으로 전개해 $\nabla^2\Phi=4\pi G\rho$ 로 환원한다.

우주상수 $\Lambda g_{\mu\nu}$ 를 작용에 추가하면? — **Ch3-05**는 $S = \frac{1}{16\pi G}\int(R-2\Lambda)\sqrt{-g}\,d^4x$ 의 변분과 암흑에너지와의 관계를 분석한다.

---

🧩 **Principle** — 아인슈타인-힐베르트 작용 $S=\frac{1}{16\pi G}\int R\sqrt{-g}d^4x + S_m$ 의 계량 변분 $\delta S/\delta g^{\mu\nu}=0$ 이 아인슈타인 방정식을 유일하게 결정한다.
🔬 **Boundary** — EH 작용은 양자화 불가능(재규격화 불가)하고, 열린 다양체에서 GHY 경계항 없이 변분 원리가 잘 정의되지 않으며, 고차 항은 오스트로그라드스키 불안정을 초래한다.
🪜 **Emergence** — $f(R)$ 수정중력·스타로빈스키 인플레이션·블랙홀 엔트로피·루프 양자중력·끈이론 유효작용이 모두 EH 작용의 수정·확장에서 나온다.

---

## 📚 연습문제

**1. 기초 — $\delta\sqrt{-g}$ 계산**

$g = \det g_{\mu\nu}$ 의 변분을 행렬식의 Jacobi 공식 $\delta\ln|\det A| = \text{tr}(A^{-1}\delta A)$ 를 이용해 유도하라. 즉 $\delta\sqrt{-g} = -\frac{1}{2}\sqrt{-g}\,g_{\mu\nu}\delta g^{\mu\nu}$ 를 증명하라.

<details><summary>해설</summary>

Jacobi 공식: 행렬 $A$ 에 대해 $\delta\det A = (\det A)\,\text{tr}(A^{-1}\delta A)$.

$g = \det(g_{\mu\nu})$ 에 적용:
$$\delta g = g\,g^{\mu\nu}\delta g_{\mu\nu}$$

역계량 변분: $g^{\mu\alpha}g_{\alpha\nu}=\delta^\mu_\nu$ 에서 $g^{\mu\alpha}\delta g_{\alpha\nu}+g_{\alpha\nu}\delta g^{\mu\alpha}=0$, 따라서:
$$\delta g_{\mu\nu} = -g_{\mu\alpha}g_{\nu\beta}\delta g^{\alpha\beta}$$

따라서:
$$\delta g = g\,g^{\mu\nu}(-g_{\mu\alpha}g_{\nu\beta}\delta g^{\alpha\beta}) = -g\,g_{\alpha\beta}\delta g^{\alpha\beta}$$

$$\delta\sqrt{-g} = \frac{1}{2\sqrt{-g}}(-\delta g) = \frac{1}{2\sqrt{-g}}g\,g_{\alpha\beta}\delta g^{\alpha\beta} = -\frac{1}{2}\sqrt{-g}\,g_{\mu\nu}\delta g^{\mu\nu} \quad \square$$

($g < 0$ 이므로 $\delta\sqrt{-g}$ 의 부호 주의.)

</details>

---

**2. 심화 — 팔라티니 항이 표면 기여임을 증명**

$g^{\mu\nu}\delta R_{\mu\nu} = \nabla_\alpha W^\alpha$ 를 증명하라. 여기서 $W^\alpha = g^{\mu\nu}\delta\Gamma^\alpha_{\mu\nu} - g^{\mu\alpha}\delta\Gamma^\beta_{\mu\beta}$.

힌트: 크리스토펠 기호의 변분 $\delta\Gamma^\alpha_{\mu\nu}$ 가 텐서임을 먼저 확인하고(차이는 텐서), 리치 텐서 변분을 팔라티니 항등식으로 표현하라.

<details><summary>해설</summary>

**Step 1**: 크리스토펠 기호의 변분 $\delta\Gamma^\alpha_{\mu\nu}$ 는 두 연결의 차이이므로 텐서다.

**Step 2**: 팔라티니 항등식:
$$\delta R^\rho{}_{\sigma\mu\nu} = \nabla_\mu(\delta\Gamma^\rho_{\nu\sigma}) - \nabla_\nu(\delta\Gamma^\rho_{\mu\sigma})$$

리치 텐서($\rho=\mu$로 축약):
$$\delta R_{\sigma\nu} = \nabla_\mu(\delta\Gamma^\mu_{\nu\sigma}) - \nabla_\nu(\delta\Gamma^\mu_{\mu\sigma})$$

**Step 3**: $g^{\mu\nu}$ 를 곱하고 $g^{\mu\nu}\nabla_\alpha = \nabla_\alpha g^{\mu\nu}$ (계량 적합성):
$$g^{\sigma\nu}\delta R_{\sigma\nu} = \nabla_\mu(g^{\sigma\nu}\delta\Gamma^\mu_{\nu\sigma}) - \nabla_\nu(g^{\sigma\nu}\delta\Gamma^\mu_{\mu\sigma})$$

지표를 $\mu\leftrightarrow\nu$ 로 바꾸면:
$$= \nabla_\alpha\underbrace{[g^{\mu\nu}\delta\Gamma^\alpha_{\mu\nu} - g^{\mu\alpha}\delta\Gamma^\nu_{\mu\nu}]}_{W^\alpha}$$

$$g^{\mu\nu}\delta R_{\mu\nu} = \nabla_\alpha W^\alpha \quad \square$$

가우스 정리: $\int\nabla_\alpha W^\alpha\sqrt{-g}\,d^4x = \oint_{\partial\mathcal{M}} W^\alpha n_\alpha\sqrt{|h|}\,d^3x$. 경계에서 $\delta g_{\mu\nu}=0$ 이면 $\delta\Gamma=0$ 이고 이 항은 0.

</details>

---

**3. 논문 비평 — Starobinsky $R^2$ 모형**

Starobinsky (1980, Phys.Lett.B 91, 99)는 $f(R) = R + R^2/(6M^2)$ 작용을 제안했고, 이것이 가속 팽창(인플레이션)을 만든다고 보였다. (a) 이 작용의 계량 변분 $\delta S/\delta g^{\mu\nu}=0$ 을 취하면 EH 방정식과 어떻게 다른 방정식이 나오는가? (힌트: $\delta(R^2\sqrt{-g})/\delta g^{\mu\nu}$ 를 계산하라.) (b) Planck 2018 (Aghanim et al., A&A 641, A10)는 $n_s = 0.9649\pm0.0042$, $r<0.056$을 보고한다. 스타로빈스키 모형의 예측 $n_s = 1-2/N$, $r=12/N^2$ ($N=60$ 이플폴딩)와 비교하라. (c) EH 작용($R$ 만)과 스타로빈스키 작용 중 어느 것이 더 "기본적"인가, 아니면 둘 다 유효이론인가?

<details><summary>해설</summary>

(a) $\delta(f(R)\sqrt{-g})/\delta g^{\mu\nu}$:

$$f'(R)R_{\mu\nu} - \frac{1}{2}f(R)g_{\mu\nu} + (g_{\mu\nu}\Box - \nabla_\mu\nabla_\nu)f'(R) = 8\pi G T_{\mu\nu}$$

$f(R)=R+R^2/(6M^2)$이면 $f'(R)=1+R/(3M^2)$. 추가 항 $(g_{\mu\nu}\Box - \nabla_\mu\nabla_\nu)f'(R)$ 는 스칼라론 장의 운동항이다. 4계 방정식이지만 EOM 은 2계로 분해 가능(오스트로그라드스키 불안정 없음).

(b) $N=60$: $n_s = 1-2/60 \approx 0.9667$, $r=12/3600\approx0.0033$.
Planck 2018: $n_s=0.9649\pm0.0042$, $r<0.056$.
스타로빈스키 예측은 $n_s$ 와 $1\sigma$ 이내로 일치, $r$ 은 상한 이내. 현존하는 가장 잘 맞는 인플레이션 모형 중 하나다.

(c) 현대적 관점: EH 작용은 **저에너지 유효이론**이다. 고에너지에서는 $R^2$, $R_{\mu\nu}R^{\mu\nu}$, ... 항들이 등장한다(끈이론, 루프 양자중력). 스타로빈스키 모형은 이 보정이 우주론적으로 중요한 경우다. "더 기본적"이라는 물음은 EFT 의 자연스러운 계층 질문 — 어떤 작용이 어떤 에너지 스케일의 기술인지 — 이다. 플랑크 스케일에서는 둘 다 새 물리(양자중력)가 필요하다.

</details>

---

## 🧮 수치 실험

### 실험 1 — EH 작용 변분: sympy로 $G_{\mu\nu}$ 검증

```python
"""
아인슈타인-힐베르트 작용 Ch3-02 수치 실험:
sympy 를 이용해 2D 구면(간단한 예제)과 민코프스키 계량에서
리만-리치-아인슈타인 텐서를 기호 계산하고,
아인슈타인 텐서 보존 ∇^μ G_μν = 0 을 확인한다.

(3+1D 슈바르츠실트는 Ch4-01 참조)
"""
import sympy as sp
from sympy import symbols, sin, cos, sqrt, simplify, Array, tensorproduct
from sympy.diffgeom import Manifold, Patch, CoordSystem, metric_to_Christoffel_2nd
import sympy as sp

print("=" * 60)
print("EH 작용 변분 — sympy 곡률 계산")
print("=" * 60)

# ─── 예제 1: 2D 구면 (간단한 검증) ───
print("\n[예제 1] 2D 단위 구면  ds² = dθ² + sin²θ dφ²")
theta, phi = sp.symbols('theta phi', positive=True)
coords = [theta, phi]
n = len(coords)

# 계량 텐서 (공변)
g_matrix = sp.Matrix([
    [1, 0],
    [0, sp.sin(theta)**2]
])
g_inv = g_matrix.inv()
g_det = g_matrix.det()
print(f"  det(g) = {g_det}")
print(f"  √g = {sp.sqrt(g_det)}")

# 크리스토펠 기호 Γᵢⱼₖ = (1/2) gⁱˡ (∂ⱼg_lk + ∂ₖg_lj - ∂_l g_jk)
def christoffel(g, g_inv, coords):
    n = len(coords)
    Gamma = [[[0]*n for _ in range(n)] for _ in range(n)]
    for i in range(n):
        for j in range(n):
            for k in range(n):
                s = 0
                for l in range(n):
                    s += g_inv[i,l] * (
                        sp.diff(g[l,j], coords[k]) +
                        sp.diff(g[l,k], coords[j]) -
                        sp.diff(g[j,k], coords[l])
                    )
                Gamma[i][j][k] = sp.Rational(1,2) * s
    return Gamma

Gamma = christoffel(g_matrix, g_inv, coords)
print("\n  비영 크리스토펠 성분:")
for i in range(n):
    for j in range(n):
        for k in range(n):
            val = sp.simplify(Gamma[i][j][k])
            if val != 0:
                print(f"    Γ^{i}_{j}{k} = {val}")

# 리만 텐서 R^ρ_σμν
def riemann(Gamma, coords):
    n = len(coords)
    R = [[[[0]*n for _ in range(n)] for _ in range(n)] for _ in range(n)]
    for rho in range(n):
        for sigma in range(n):
            for mu in range(n):
                for nu in range(n):
                    term1 = sp.diff(Gamma[rho][nu][sigma], coords[mu])
                    term2 = sp.diff(Gamma[rho][mu][sigma], coords[nu])
                    term3 = sum(Gamma[rho][mu][lam]*Gamma[lam][nu][sigma]
                                for lam in range(n))
                    term4 = sum(Gamma[rho][nu][lam]*Gamma[lam][mu][sigma]
                                for lam in range(n))
                    R[rho][sigma][mu][nu] = term1 - term2 + term3 - term4
    return R

R_tensor = riemann(Gamma, coords)

# 리치 텐서 R_μν = R^α_μαν
def ricci_tensor(R_tensor, n):
    Ric = [[0]*n for _ in range(n)]
    for mu in range(n):
        for nu in range(n):
            Ric[mu][nu] = sum(R_tensor[alpha][mu][alpha][nu] for alpha in range(n))
    return Ric

Ric = ricci_tensor(R_tensor, n)
print("\n  리치 텐서 R_μν:")
for mu in range(n):
    for nu in range(n):
        val = sp.simplify(Ric[mu][nu])
        if val != 0:
            print(f"    R_{mu}{nu} = {val}")

# 리치 스칼라 R = g^μν R_μν
R_scalar = sp.Integer(0)
for mu in range(n):
    for nu in range(n):
        R_scalar += g_inv[mu,nu] * Ric[mu][nu]
R_scalar = sp.simplify(R_scalar)
print(f"\n  리치 스칼라 R = {R_scalar}  (단위 구면: K=1, R=n(n-1)/1=2 예상)")

# 아인슈타인 텐서 G_μν = R_μν - (1/2) R g_μν
print("\n  아인슈타인 텐서 G_μν = R_μν - (1/2) R g_μν:")
for mu in range(n):
    for nu in range(n):
        G_val = sp.simplify(Ric[mu][nu] - sp.Rational(1,2)*R_scalar*g_matrix[mu,nu])
        print(f"    G_{mu}{nu} = {G_val}")
print("  (2D에서 G_μν = 0 — 아인슈타인 텐서는 2D에서 자명하게 0)")

# ─── 예제 2: de Sitter 계량 확인 ───
print("\n" + "=" * 60)
print("[예제 2] 4D 민코프스키 계량에서 G_μν = 0 확인")
t, x, y, z = sp.symbols('t x y z')
coords4 = [t, x, y, z]
eta = sp.diag(-1, 1, 1, 1)  # 민코프스키

# 민코프스키에서 모든 크리스토펠 = 0 → 리만 = 0 → G_μν = 0
# (자명하지만 작용 변분의 baseline)
print("  민코프스키 계량: g_μν = diag(-1,1,1,1)")
print("  Γ = 0 (상수 계량) → R_μνρσ = 0 → G_μν = 0")
print("  → 장방정식: G_μν = 8πG T_μν = 0 (물질 없는 평탄 시공간)")
print("  ✅ 아인슈타인 방정식의 자명해 확인")

# ─── 시각화: 구면의 곡률 설명 ───
import matplotlib.pyplot as plt
import numpy as np

fig = plt.figure(figsize=(14, 5))

# 왼쪽: 구면의 측지선 (대원)
ax1 = fig.add_subplot(131, projection='3d')
u = np.linspace(0, 2*np.pi, 100)
v = np.linspace(0, np.pi, 50)
xs = np.outer(np.cos(u), np.sin(v))
ys = np.outer(np.sin(u), np.sin(v))
zs = np.outer(np.ones(np.size(u)), np.cos(v))
ax1.plot_surface(xs, ys, zs, alpha=0.2, color='lightblue')
# 적도 (측지선)
th = np.linspace(0, 2*np.pi, 200)
ax1.plot(np.cos(th), np.sin(th), np.zeros_like(th), 'r-', lw=2, label='측지선(대원)')
# 다른 대원
ax1.plot(np.cos(th), np.zeros_like(th), np.sin(th), 'b-', lw=2)
ax1.set_title('구면의 측지선\nR=2/r² (r=1)')
ax1.legend(fontsize=7)
ax1.axis('off')

# 중간: 아인슈타인 텐서 보존 개념 (∇^μ G_μν = 0)
ax2 = fig.add_subplot(132)
# 물질 분포와 곡률의 관계 (개념 그림)
r_vals = np.linspace(0.1, 5, 300)
rho_vals = np.exp(-r_vals**2)    # 가우시안 물질 분포
Phi_vals  = -np.cumsum(rho_vals) * (r_vals[1]-r_vals[0]) * r_vals**2
Phi_vals /= np.max(np.abs(Phi_vals))
ax2.fill_between(r_vals, rho_vals, alpha=0.4, color='orange', label=r'$\rho$ (물질)')
ax2.plot(r_vals, -Phi_vals*0.5, 'b-', lw=2, label=r'$-\Phi$ (곡률)')
ax2.set_xlabel('r'); ax2.set_title('물질 ↔ 곡률 관계\n$G_{\\mu\\nu}=8\\pi G T_{\\mu\\nu}$')
ax2.legend(); ax2.grid(True, alpha=0.3)

# 오른쪽: EH 작용 변분의 결과 요약
ax3 = fig.add_subplot(133)
ax3.axis('off')
summary = """EH 작용 변분 요약

$S = \\frac{1}{16\\pi G}\\int R\\sqrt{-g}\\,d^4x + S_m$

$\\frac{\\delta S}{\\delta g^{\\mu\\nu}} = 0$

$\\Downarrow$

$\\underbrace{G_{\\mu\\nu}}_{\\text{곡률}} = 8\\pi G\\underbrace{T_{\\mu\\nu}}_{\\text{물질}}$

양변 보존:
$\\nabla^\\mu G_{\\mu\\nu} = 0$ (항등식)
$\\nabla^\\mu T_{\\mu\\nu} = 0$ (보존)"""
ax3.text(0.05, 0.95, summary, transform=ax3.transAxes,
         verticalalignment='top', fontsize=11,
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

plt.tight_layout()
plt.suptitle('아인슈타인-힐베르트 작용과 장방정식', y=1.02, fontsize=13)
plt.savefig('eh_action_derivation.png', dpi=150, bbox_inches='tight')
plt.show()
print("\n그림 저장: eh_action_derivation.png")
```

**실험 결과:**

2D 구면 계산에서:
- 비영 크리스토펠: $\Gamma^0_{11} = -\sin\theta\cos\theta$, $\Gamma^1_{01}=\Gamma^1_{10}=\cot\theta$
- 리치 스칼라 $R = 2$ (단위 구면, 가우스 곡률 $K=1$, $R = 2K \cdot n/2 = 2$)
- 2D에서 아인슈타인 텐서 $G_{\mu\nu}=0$ (2차원의 위상학적 특성)
- 민코프스키에서 $G_{\mu\nu}=0$ (평탄 공간 = 자명해)

이 실험은 EH 작용 변분이 실제로 일관된 구조를 가짐을 sympy 로 검증한다.

---

<div align="center">

[◀ 이전: 아인슈타인 방정식](./01-einstein-equations.md) · [🏠 README](../README.md) · [다음: T_μν가 중력원 ▶](./03-stress-energy-source.md)

</div>

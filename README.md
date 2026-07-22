<div align="center">

# wrtn connecting

### GenAI 커뮤니티 & 숏폼 자동 생성 서비스

**2024 뤼튼(Wrtn) Gen AI 아이디어톤 · 본선 진출**

<img src="wrtn_ideaton_img/iPhone%2015-4.png" width="240" alt="wrtn connecting cover" />

</div>

---

## 📌 프로젝트 개요

LLM 채팅 중심의 기존 뤼튼을 넘어, **생성형 AI로 Shorts · 이미지 · 음악까지 자동 생성**하고
**관심사 기반 커뮤니티**에서 서로 공유 · 소통 · 재활용하도록 확장한 서비스 콘셉트입니다.

기존 LLM 기반 채팅 서비스가 *"답변 제공"* 에서 끝나는 한계에 주목했습니다.
사용자의 질문을 출발점으로 다양한 콘텐츠를 자동 생성하고, 이를 커뮤니티와 연결해
**생성 → 공유 → 축적 → 재활용**으로 순환하는 하나의 **AI 콘텐츠 생태계**를 제안했습니다.

| | |
|---|---|
| **프로젝트명** | wrtn connecting |
| **대회** | 제2회 뤼튼 Gen AI 아이디어톤 (본선 진출) |
| **기간** | 2024.04.23 ~ 2024.07.12 |
| **소속** | 상명대학교 (Sangmyung University) |
| **역할** | **팀장** · 자료 수집 · 아이디어 제시 · Figma 기반 발표자료(PPT) 제작 |

---

## 💡 문제 정의

> 기존 LLM 채팅 서비스는 **텍스트 답변을 제공하는 순간 사용자 여정이 끝난다.**
> 사용자가 얻은 정보를 **콘텐츠로 확장**하고, **사람들과 나누고 다시 활용**할 방법이 없었다.

이 한계를 해결하기 위해, 질문 하나가 **콘텐츠와 커뮤니티로 이어지는 흐름**을 설계했습니다.

---

## 🔧 핵심 제안

### 1. 생성 파이프라인 (Chat → Shorts)

`Chat → 스크립트 요약 → 샷리스트 / TTS → Shorts 자동 생성`

채팅 답변을 스크립트로 요약하고, 샷리스트와 TTS를 거쳐 **Shorts를 자동으로 생성**합니다.
같은 흐름 위에서 **Image · Music** 콘텐츠까지 확장됩니다.

<div align="center">
<img src="wrtn_ideaton_img/pipeline.png" width="420" alt="생성 파이프라인 다이어그램" />
</div>

### 2. 커뮤니티 연결

Q&A 결과에 맞춰 사용자의 관심사에 부합하는 **추천 커뮤니티**를 제시합니다.

### 3. 서랍장 (Library)

커뮤니티별로 생성된 **Shorts / Image / Music**을 한곳에 모아 **아카이브하고 재활용**합니다.

### 4. 모바일 온보딩 여정

`홈(탐색) → Q&A(문제 해결) → 커뮤니티(관계) → 서랍장(축적)`

탐색부터 축적까지, 사용자가 서비스 안에서 자연스럽게 머무는 여정을 설계했습니다.

---

## 📱 주요 화면

<table>
  <tr>
    <td align="center" width="25%"><img src="wrtn_ideaton_img/iPhone%2015.png" width="200" alt="홈 - 탐색" /></td>
    <td align="center" width="25%"><img src="wrtn_ideaton_img/iPhone%2015-2.png" width="200" alt="Q&A 답변 + 추천 커뮤니티" /></td>
    <td align="center" width="25%"><img src="wrtn_ideaton_img/iPhone%2015-1.png" width="200" alt="커뮤니티 - Shorts 생성 대화" /></td>
    <td align="center" width="25%"><img src="wrtn_ideaton_img/iPhone%2015-3.png" width="200" alt="서랍장 Library" /></td>
  </tr>
  <tr>
    <td align="center"><b>홈 (탐색)</b><br/>내 커뮤니티 · HOT 커뮤니티 · 급상승 Shorts</td>
    <td align="center"><b>Q&A (문제 해결)</b><br/>답변과 함께 추천 커뮤니티 제시</td>
    <td align="center"><b>커뮤니티 (관계)</b><br/>대화 속에서 Shorts 자동 생성 · 공유</td>
    <td align="center"><b>서랍장 (축적)</b><br/>Shorts / Image / Music 아카이브</td>
  </tr>
</table>

---

## 💰 비즈니스 모델

- **프리미엄 구독** — 콘텐츠 생성 횟수 확장
- **B2B / API 라이선스** — 조직 · 파트너에게 **생성 파이프라인 · 커뮤니티 모듈** 라이선스 제공

---

## 🧭 배우고 느낀 점

아이디어톤을 준비하며 가장 오래 고민한 질문은
**"이미 비슷한 서비스가 많은데, 우리 아이디어에 시장성이 있을까?"** 였습니다.

생성형 AI 기반 콘텐츠 서비스는 이미 여러 기업이 제공하고 있었고,
우리 아이디어가 그들과 견주어 경쟁력이 있는지 스스로 검증해야 했습니다.

이 과정을 통해 **좋은 아이디어를 제안하는 것보다, 시장성과 차별성을 객관적으로 검증하는 과정이 더 중요하다**는 것을 배웠습니다.
사용자의 문제를 해결하는 기능이라도 유사 서비스가 존재한다면,
**"왜 사용자가 우리 서비스를 선택해야 하는가"** 에 대한 명확한 가치 제안이 필요했습니다.

이 경험을 바탕으로, 앞으로도 **기술 구현뿐 아니라 사용자 경험과 비즈니스 관점까지 함께 고려하는 개발자**가 되고자 합니다.

---

<div align="center">

*2024 뤼튼 Gen AI 아이디어톤 본선 진출작 · @Sangmyung University*

</div>

---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.jpg')
style: |
  section {
    font-family: 'Inter', 'Noto Sans KR', sans-serif;
  }
  h1 {
    color: #004a99;
  }
  h2 {
    color: #0066cc;
    border-bottom: 2px solid #0066cc;
  }
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  blockquote {
    background: #f0f7ff;
    border-left: 10px solid #0066cc;
    margin: 1.5em 10px;
    padding: 0.5em 10px;
  }

---

# 📊 네모(nemoapp.kr) 
## 상가 매물 데이터 종합 분석 보고서

**20년 경력의 데이터 전문가가 분석한**
**상가 임대 시장의 현주소와 전략적 제언**

---

## 1. 데이터 기본 정보 점검 📋

<div class="columns">
<div>

- **전체 매물 수**: 1,895건
- **분석 변수**: 40개 항목
- **데이터 품질**: 중복 데이터 0건
- **핵심 지표**: 보증금, 월세, 권리금, 면적, 지하철역 거리 등

</div>
<div>

> 본 데이터는 서울 및 수도권 핵심 상권의 가격 역학 관계를 분석하기에 충분한 정보량을 보유하고 있습니다.

</div>
</div>

---

## 2. 보증금 분포 분석 💰

![bg right:45% 80%](images/v1_deposit_hist.png)

- **평균**: 55,044만 원
- **중앙값**: 3,500만 원
- **인사이트**: 
  - 전형적인 **롱테일 분포** (Right-skewed)
  - 1억 원 미만 실속형 매물이 주류
  - 초고가 매물이 평균을 견인

---

## 3. 월세 분포 분석 💸

![bg left:45% 80%](images/v2_rent_hist.png)

- **평균**: 416만 원
- **중앙값**: 280만 원
- **골디락스 존**: 
  - **월 100~300만 원** 매물이 가장 활발
  - 플랫폼 마케팅의 최우선 타겟 구간
  - 창업 시 가장 표준적인 월 고정비 모델

---

## 4. 업종별 트렌드 분석 🏗️

![bg right:45% 80%](images/v3_biz_large_freq.png)

- **상위 업종**: 기타(909), 일반음식점(289), 서비스업(234)
- **시장 변화**:
  - 전통 판매업 쇠퇴 📉
  - **체험형 서비스업** 부상 📈
  - 카테고리의 융복합화 가속 (기타 업종 비중 증가)

---

## 5. 면적 vs 가격 상관관계 📐

<div class="columns">
<div>

### 면적-보증금 (0.54)
![width:400px](images/v4_size_deposit_scatter.png)
입지 프리미엄이 크기보다 중요

</div>
<div>

### 면적-월세 (0.64)
![width:400px](images/v9_size_rent_scatter.png)
면적에 정비례하는 월세 책정

</div>
</div>

---

## 6. 층별 가치 곡선 🏢

![bg left:45% 80%](images/v5_floor_rent_line.png)

- **1층 프리미엄**: 가시성과 접근성이 생명
- **고층부의 역설**: 
  - 대형 병원, 대형 피트니스 등 목적형 업종 입점 시 고가 월세 형성
- **전략**: 1층은 트래픽 유도, 고층부는 프리미엄 중개 서비스 타겟

---

## 7. 권리금의 경제학 ⚖️

![bg right:45% 80%](images/v7_premium_deposit_box.png)

- **무권리금의 함정**: 상권 붕괴나 신축 공실 리스크 존재
- **승계형 창업**: 적정 권리금을 지불한 안정적 상권 진입이 유리
- **데이터 증명**: 권리금 보유 매물이 오히려 보증금 방어력이 우수

---

## 8. 매물 제목 키워드 분석 (TF-IDF) 🏷️

![bg left:45% 80%](images/v11_tfidf_keywords.png)

### 핵심 소구 포인트
1. **역세권 / 초역세권**
2. **인테리어 / 화이트톤**
3. **1층 / 대로변**
4. **무권리 / 시설 완비**

> **SNS 마케팅 시대**: 심미적 공간 가치가 입지 만큼 중요해짐

---

## 9. 종합 비즈니스 전략 제언 🚀

### 1️⃣ 공간 기획력 확보
- 공실 상가를 팝업스토어, 공유공간으로 용도 다각화

### 2️⃣ 체험 중심 MD 구성
- 1층 위주 전략에서 탈피, 고층부 특수 업종 유치로 밸류애드

### 3️⃣ 심미적 스테이징 (Staging)
- 화이트톤 기본 도장 등 소액 인테리어로 계약 전환율 극대화

---

# Q&A 💡

**데이터 기반의 스마트한 상가 전략**
**네모 플랫폼과 함께 시작하세요.**

---

<img width="70%" alt="Frame 68" src="https://github.com/user-attachments/assets/5b697cd0-cf4a-4538-bea1-0f9bd9ecb18e">


### 서비스 소개
> SIK-K 사이트는 SIK-K에 대한 다양한 소식을 한 곳에서 확인할 수 있도록 제작 된 `정보 제공` 및 `아티스트 홍보`를 위한 웹 플랫폼입니다. 

### 기획 배경
SNS를 사용하지 않아 SIK-K의 소식을 접하기 어려우셨나요?<br>
`흩어져 있는 SIK-K의 다양한 소식을 한 곳에서 확인할 수 있다면 어떨까?`라는 아이디어에서 이 프로젝트를 기획하게 되었습니다.

### 주요 기능
<img width="70%" alt="Frame 72" src="https://github.com/user-attachments/assets/59c203e3-970e-4e3d-804f-02969f8cc8f6">

### 서비스 주요 화면
<img width="70%" alt="Shot" src="https://github.com/user-attachments/assets/f5721426-0e9d-4639-80a6-0e54630c93be">


### 구현 기능

#### 1. 기획 및 디자인
1. 모바일 사용자 수의 증가를 고려하여, Mobile-First Design을 적용한 UI 설계 및 디자인

#### 2. 데이터 수집 및 제공
1. Python과 BeautifulSoup으로 앨범, 뉴스, 공연에 대한 정보를 직접 스크래핑

2. Github Actions를 이용해 스크래핑 및 반영 작업 자동화
   - 사용자에게 매주 업데이트된 정보를 제공하기 위해 Github Actions로 아래의 프로세스를 자동화 했습니다.
     <br/> : `데이터 스크래핑` → `JSON 변환` → `Github Push 및 사이트에 반영해 자동 배포`
   - 이를 통해 반복되는 작업을 자동화하여 개발 효율성을 향상시켰습니다.

#### 3. Frontend 개발

1. Media Query를 활용해 반응형 디자인을 적용
   - 다양한 기기 환경을 고려하여, 이미지 확대로 인한 깨짐 현상을 방지하는 등 유연한 UX를 제공했습니다.
<img width="70%" alt="Frame 73" src="https://github.com/user-attachments/assets/04d82aaa-b410-4335-9901-46e4cd4e928d">

2. Fade-in & Fade-out 애니메이션 적용
   - 페이지 전환 시, 즉각적인 화면 표시로 인해 사용자가 피로감을 느끼지 않도록 [`tailwind.config.js`](https://github.com/beurmuz/minsik/blob/main/tailwind.config.js) 파일에 애니메이션을 만들어 적용했습니다.

3. Chart.js로 연도별 음반 데이터를 시각화
   - 사용자가 해당 아티스트의 연도별 활동 내역을 한 눈에 파악할 수 있도록, 데이터를 그래프로 렌더링했습니다.

<img width="70%" alt="스크린샷 2024-11-06 오후 4 00 39" src="https://github.com/user-attachments/assets/877b815c-da4f-4678-824f-d9262ea1060f">

4. 웹 성능 최적화
   - 이미지 형식 변경, React memo로 렌더링 성능을 최적화 했습니다.
   - Code Splitting과 Lazy Loading으로 초기 로딩 속도를 개선해 전체적인 퍼포먼스를 약 30% 향상시키고, LCP를 60% 감소시켰습니다.

5. 웹 접근성과 SEO 향상
   - Semantic Markup, WAI-ARIA, 페이지별 메타 정보 추가로 Lighthouse 기준 접근성과 SEO 평균 점수를 높였습니다.  

<img width="70%" alt="Frame 74" src="https://github.com/user-attachments/assets/3daa52ca-c137-40d2-bc5c-d08b6afce596">

6. Modal, Scroll top Button 컴포넌트 개발
   - 공통으로 사용되는 UI 요소들을 컴포넌트화하여 재사용성을 높였습니다. 

7. 서비스 개선 작업
   - 배포 후, 계속 서비스를 하며 Google Analytics 보고서와 사용자의 피드백을 기반으로 끊임없이 개선하고 있습니다.

<img width="70%" alt="Frame 64" src="https://github.com/user-attachments/assets/05391cc4-d7ab-48c1-bbe6-a5d2a21f6633">



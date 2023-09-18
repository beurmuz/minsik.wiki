# [SIK-K](https://sik-k.netlify.app/)
- 아티스트 SIK-K에 대한 정보를 제공하는 웹 사이트

## 프로젝트 소개
### 개인 프로젝트 소개
- [기존에 개발했던 웹](https://beurmuz.github.io/ForMyArtist_Web/)을 새롭게 리뉴얼 한, SIK-K에 대한 정보를 한눈에 볼 수 있는 웹 사이트 입니다.

### 개발 기간
- 2023.05 - 2023.08, 현재 리팩토링 진행중

### 사용 기술
- JavaScript, React, Zustand, TailwindCSS, Chart.js, react-helmet-async, Github Actions, Netlify, Python, beautifulsoup, Google Analytics

## 구현
### 기획 및 디자인
- 타 팬카페 및 아티스트에 대한 정보를 제공하는 사이트가 있는지 사전조사 수행
- Mobile First 전략을 지향한 UI 설계 및 Figma를 이용해 와이어프레임, Prototype 제작

### 데이터 수집
- Python, BeautifulSoup을 이용해 데이터 스크래핑
   - 멜론, 네이버 뉴스 기사를 이용해 아티스트의 노래 정보와 최신 뉴스 정보 수집
   - playDB를 이용해 해당 아티스트의 공연 이력 정보 수집
- Github Actions로 CI/CD 구축을 통해 스크래핑 자동화 작업 구축 (매주 수요일 자동 스크래핑)

### Frontend 개발
- 상태관리 라이브러리인 zustand를 활용해 데이터를 전역적으로 관리
- 매년 활동 이력을 한눈에 파악할 수 있도록 chart.js를 이용해 연도별 음반 발매 정보 제공
- 유연한 UX를 위한 반응형 웹 구현과 웹 성능 최적화
   - Lighthouse로 각 페이지당 성능 점수 평균을 20점씩 향상시킴
- react-helmet-async로 페이지별 메타 정보를 설정함으로써 검색 엔진 최적화(SEO)
- Semantic Tag, WAI-ARIA 속성을 적용해 접근성 향상
- 모달 컴포넌트 개발
- axios의 인스턴스를 활용하여 네트워크 요청 모듈화
- Netlify를 이용한 배포
- 페이지별 사용자 방문 현황 분석을 위한 Google Anlytics와의 연동
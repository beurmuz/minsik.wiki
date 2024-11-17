<img width="80%" alt="Frame 68" src="https://github.com/user-attachments/assets/5b697cd0-cf4a-4538-bea1-0f9bd9ecb18e">


## 서비스 소개
> SIK-K 서비스는 아티스트 SIK-K에 대한 다양한 소식을 한 곳에서 확인할 수 있도록 제작 된 `정보 제공` 및 `아티스트 홍보`를 위한 웹 플랫폼입니다. 

- 운영중인 사이트: [SIK-K](https://sik-k.netlify.app/)
- Github: [Github Repository](https://github.com/beurmuz/minsik/)

## 기획 배경
SNS를 사용하지 않아 SIK-K의 소식을 접하기 어려우셨나요?<br>
`흩어져 있는 SIK-K의 다양한 소식을 한 곳에서 확인할 수 있다면 어떨까?`라는 아이디어에서 이 프로젝트를 기획하게 되었습니다.

## 주요 기능
<img width="70%" alt="Frame 72" src="https://github.com/user-attachments/assets/59c203e3-970e-4e3d-804f-02969f8cc8f6">

## 페이지 및 기능
<table>
  <th>메인 페이지</th>
  <th>메뉴 모달</th>
  <tr>
    <td><img width="200" alt="s-main" src="https://github.com/user-attachments/assets/bac53895-f4b3-42e4-bf1a-088d1d1589d8"></td>
    <td><img width="200" alt="s-menu" src="https://github.com/user-attachments/assets/1411423e-cbd1-42c4-aeee-5ce9d9246f64"></td>
  </tr>
  <tr>
    <td></td>
    <td>- 페이지 이동 버튼들<br>- SNS 버튼들</td>
  </tr>
</table>

<br>

<table>
  <th colspan="4">introduce 페이지</th>
  <tr>
    <td><img width="200" alt="s-intro-1" src="https://github.com/user-attachments/assets/42b5e093-e57e-4b87-bbca-c067fa042dbd"></td>
    <td><img width="200" alt="s-intro-2" src="https://github.com/user-attachments/assets/f02bde77-630a-49c3-b337-60044fde96d3"></td>
    <td><img width="200" alt="s-intro-3" src="https://github.com/user-attachments/assets/e9c9ee24-1021-4e67-9672-d25226187973"></td>
    <td><img width="200" alt="s-intro-4" src="https://github.com/user-attachments/assets/dafea701-a9a4-4bce-b024-4cfa030859bf"></td>
  </tr>
  <tr>
    <td colspan="4">- 아티스트 소개<br>- 이미지 슬라이드<br>- 활동 이력 정보 제공<br>- top 버튼 제공</td>
  </tr>
</table>

<br>

<table>
  <th colspan="2">Songs 페이지</th>
  <tr>
    <td><img width="200" alt="s-song-1" src="https://github.com/user-attachments/assets/c10c725b-3dee-4623-ad85-9266950c0db0"></td>
    <td><img width="200" alt="s-song-2" src="https://github.com/user-attachments/assets/a6b545cf-3a5d-44ec-8c22-e2a088432ab3"></td>
  </tr>
  <tr>
    <td colspan="2">- 가장 최근에 나온 앨범 정보 제공<br>- 연도별 음반 발매 그래프 제공<br>- 직접 발매/피처링 여부에 따른 필터링 앨범 필터링 기능<br>- 앨범 수록곡 정보를 제공하는 modal창<br>- 링크 아이콘 클릭 시 해당 해당 곡 정보를 볼 수 있는 멜론으로 이동<br>- 매주 수요일 오전 9시마다 자동 크롤링 & 반영<br>- top 버튼</td>
  </tr>
</table>

<br>

<table>
  <th colspan="2">News 페이지</th>
  <tr>
    <td><img width="200" alt="s-news-1" src="https://github.com/user-attachments/assets/064ed0e9-63aa-4d2c-8c3e-3eb21c832bff"></td>
    <td><img width="200" alt="s-news-2" src="https://github.com/user-attachments/assets/9b8b5358-bf42-4bf2-8da3-2b0254a43b51"></td>
  </tr>
  <tr>
    <td colspan="2">- 최신 뉴스 10개 정보 크롤링<br>- 기사 제목 클릭 시 해당 뉴스 링크로 이동<br>- 공연 정보 최신순으로 제공<br>- 매주 오전 9시마다 뉴스/공연 정보 자동 크롤링 & 반영<br>- top 버튼</td>
  </tr>
</table>

## 서비스 운영 및 유지보수
### 사용자 피드백 반영
- 매주 새로 발매된 음악 정보와 뉴스/공연 정보를 자동 반영하고자 Github Actions로 스크래핑 자동화 작업 구축 
- Google Analytics 보고서와 사용자의 피드백을 기반으로 지속적으로 개선중
<img width="80%" alt="Frame 64" src="https://github.com/user-attachments/assets/05391cc4-d7ab-48c1-bbe6-a5d2a21f6633">

### 최적화
- 이미지 포맷 변환(webp로 변환), 반응형 디자인 적용으로 렌더링 최적화
- code splitting과 lazy-loading으로 초기 로딩 속도 개선

> 전체 성능 약 30% 향상, LCP 60% 감소

### 접근성, SEO 점수 향상
- react-helmet-async로 페이지별 meta 정보를 동적으로 삽입
- semantic 태그와 WAI-ARIA 속성을 활용
<img width="80%" alt="Frame 74" src="https://github.com/user-attachments/assets/3daa52ca-c137-40d2-bc5c-d08b6afce596">

> 모든 페이지의 접근성 및 SEO 점수를 100점 가까이로 향상



# 용인대학교 스포츠·웰니스연구센터 홈페이지

연구센터를 소개하고, 엘리트 선수가 체력 측정 결과와 경기 기록을 관리하는 웹사이트의 프론트엔드입니다.

용인대학교 동아리 AI Service Lab의 **팀 프로젝트**이며, 디자인은 미디어디자인학과와 협업했습니다. 저는 2025년 2월부터 4월까지 Vue 화면 개발에 참여했습니다.

이 저장소는 [팀 저장소](https://github.com/YonginUniv-AI-Service-LAB/YIU-AISL-SWRC)를 포크해 README를 추가한 것입니다. 팀원들의 커밋 기록도 그대로 있습니다.

## 화면

| 내 기록 추가 | 회원가입 |
| :---: | :---: |
| <img src="docs/images/record-add.png" width="420" alt="체력 측정 기록을 입력하는 창"> | <img src="docs/images/register.png" width="420" alt="학교 이메일과 전화번호를 입력하는 회원가입 화면"> |
| **세미나실 소개** | **기관 연혁** |
| <img src="docs/images/seminar.png" width="420" alt="세미나실과 스터디룸 소개 화면"> | <img src="docs/images/history.png" width="420" alt="연도별 기관 연혁 화면"> |

프론트엔드만 로컬에서 실행하고 예시 값을 입력해 캡처했습니다. 배너와 메뉴 등 공통 부분에는 팀원의 작업이 함께 들어 있습니다.

## 구조

```mermaid
flowchart TB
    U[사용자] --> R["Vue Router"]
    subgraph F["프론트엔드 (이 저장소)"]
        R --> P["연구센터 소개"]
        R --> A["로그인, 회원가입"]
        R --> E["선수 기록 관리"]
        R --> M["관리자"]
    end
    A & E & M -->|"REST API, 토큰"| S["백엔드 서버 (Spring Boot)"]
    S --> D[("MySQL")]
```

## 원우민이 맡은 부분

- **기록 추가 창**: 체력 측정 기록과 경기 기록을 입력하는 창을 만들고, 날짜를 숫자만 입력해도 `2025.03.30` 형식으로 바뀌게 했습니다.
- **회원가입 입력**: 전화번호에 하이픈을 자동으로 넣고, 이메일 주소를 학교 도메인으로 고정했습니다.
- **상세 페이지**: 기관 연혁, 운동생리학 & 생화학, 운동역학, 세미나실 & 스터디룸
- **공통 화면**: 푸터, 선택 상자 컴포넌트, 메인 페이지 일부

## 기술

Vue 3, Vue Router, Axios, Chart.js, Vuetify, SCSS

## 실행

```bash
npm install
npm run serve
```

백엔드 주소는 `.env`의 `VUE_APP_API_BASE_URL`에 적습니다.

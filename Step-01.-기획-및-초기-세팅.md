### 1. 기획 의도
> 입사 후 다양한 개발자 분들을 만나면 늘 React가 주력언어라고 소개하지만, 사실상 회사에서 내가 주로 다루는 언어는 php이다. 지난 1월에 잠깐 업무 때문에 React를 사용했지만, 당시에는 19버전이 아직 안정화되지 않아 일부 패키지와의 호환성 문제 때문에 18버전으로 다운그레이드해서 작업했었다. 현재는 19버전이 안정적으로 자리 잡았고, 추후 실무에서도 React를 사용하기로 해서, 개인 프로젝트를 통해 최신 React를 경험하고 실력을 키워야겠다고 생각했다. <br/>
> 주말마다 꾸준히 하려면 부담스럽지 않아야 할 것 같아서, 아이템을 날씨 앱으로 선택했다. 간혹 개인 사정이나 회사 업무 때문에 생략하는 주간도 있겠지만 부지런히 작업해보려고 한다.

# 
### 2. 첫번째 기획안
* 메인 페이지
  * 검색창: 전세계 도시의 날씨 정보 검색 및 출력
    * 키보드 엔터 or 검색 버튼으로 요청 전송
    * api 응답 성공하면 즉시 상세 페이지로 이동, 응답 실패하면 토스트 알림
  * 날씨 위젯: 현재 위치를 기반으로 하는 날씨 정보 렌더링 (Geolocation API)
  * 헤더의 다크모드 토글: on/off 변경시 토스트 알림 렌더링, 로컬스토리지에 값 저장
* 상세 페이지
  * 데이터 불러오기 전에 Skeleton UI 적용
  * 페이지 제목으로 검색 결과값(도시명) 동적 출력
  * 페이지 상단 → 현재 날씨 정보: 
    * 날씨 상태(맑음, 흐림 등), 현재 온도, 체감 온도, 습도, 풍속 등
    * 날씨 아이콘이 현재 날씨에 따라 변경됨 (OpenWeather API 제공 아이콘, 혹은 react-icons 라이브러리)
  * 페이지 하단 → 5일 예보: 버튼 클릭시 아코디언처럼 펼쳐지는 구조
* 404 페이지 예외 처리

#
### 3. 프로젝트 생성 및 의존성 설치
> 사실 5월 17일에 vite로 생성했던 프로젝트가 있었는데, 작업하다가 에러가 발생했다. 기존 프로젝트에서 에러를 해결하자니 시간이 너무 오래 걸려서, 빠른 완성을 위해 기존 프로젝트를 삭제하고 CRA 명령어로 프로젝트를 다시 만들었다. 내가 그동안 React 앱을 만들때 항상 사용했던 명령어가 CRA이고, 이게 기본적인 설정이 다 되어있어서 편리하다. 단점은 2025년 2월부터 공식적인 지원이 종료되어 각종 의존성의 최신 버전을 사용하기가 어렵다는 것이다.

#### 사용할 기술 스택
| 스택/패키지  | 용도  |
| --- | --- |
| ![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black) | 프로젝트 생성 |
| ![ReactQuery](https://img.shields.io/badge/React_Query-FF4154?style=flat&logo=reactquery&logoColor=white) | API 데이터 캐싱, 상태 관리  |
| ![axios](https://img.shields.io/badge/Axios-5A29E4?style=flat&logo=axios&logoColor=white) | API 통신  |
| ![zustand](https://img.shields.io/badge/Zustand-433E38?style=flat&logo=Zustand&logoColor=white) | 전역 상태 관리  |
| ![tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat&logo=TailwindCSS&logoColor=white) | 빠른 UI 스타일링  |
| ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white) | 배포 |
| `react-router-dom` | 라우팅 (메인 페이지 ↔ 상세 페이지) |
| `react-hot-toast` | 메인 페이지 - 토스트 알림 |
| `react-icons`  | 메인+상세 페이지 - 아이콘  |
| `date-fns`  | 상세 페이지 - 날짜 포맷팅 및 비교 (오늘 날짜, 5일치 예보용) |
| `react-loading-skeleton` | 상세 페이지 - 스켈레톤 UI |

#### 사용할 API
|  API  | 용도  |
| --- | --- |
| `OpenWeatherMap API` | 날씨 데이터 출력 |
| `Geolocation API` | 현재 위치 받아오기 |

#
### 4.초기 세팅
* `npx create-react-app` 명령어로 프로젝트 생성
* `axios`, `react-query`, `zustand`, `tainwind` 등 각종 의존성 설치
* `queryClient.js`, `tailwind.config.js`, `postcss.config.js` 등 기본값 설정
* 샘플앱 세탁
* 디렉토리 구조 및 라우팅 설정 → 디렉토리 구조는 일단 아래처럼 했다.

```
public/
├── fonts/        # 페이지에 사용할 폰트 파일 (프리텐다드 사용)
├── index.html    # 최초 진입점, 기본 HTML 틀
src/
├── assets/       # 이미지, 아이콘 등 정적 자산
├── components/   # 재사용 가능한 UI 컴포넌트
├── constants/    # 상수 정의 (예: 라우트, 설정값)
├── hooks/        # 커스텀 React 훅
├── pages/        # 개별 페이지 컴포넌트
├── stores/       # 상태 관리 관련 파일 (Zustand)
├── utils/        # 유틸리티 함수
└── styles/       # 전역 스타일 및 CSS 파일
```
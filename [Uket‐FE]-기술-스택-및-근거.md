## Tech Stack
| 역할 | 종류 |
| -- | -- | 
Core | TypeScript | 
Framework | React | 
Build | Vite + SWC | 
State | Zustand |
Router | react-router + generouted |
styling | tailwindcss | 
fetching | axios, tanstack query |
formatting | eslint, prettier, husky |
package manager | yarn |
UI | shadcn |
deploy | vercel |

## Tech Stack 선정 근거
> 경험을 해봤거나 경험을 하지 않았더라도 러닝커브가 높지 않음을 전제

- **TypeScript**
  - TS는 타입을 명시적으로 선언할 수 있기에 코드의 의도가 명확하게 보인다.
  - 타입 관련 오류를 컴파일 시점에서 확인하여 런타임 오류를 줄일 수 있다. 
  - 또한, 이러한 타입 선언을 통해 안정적인 서비스 개발이 가능하다.
- **React(Vite + SWC)**
  - 요즘 자주 사용하는 또 기업 채용에서 조건으로 자주 보이는 NextJS도 고민을 했다. NextJS는 이미지 최적화, 파일 시스템 기반 라우팅, SSG, SSR 및 자동 Code Splitting, SEO 최적화 등의 좋은 DX를 제공하지만, 그만큼 상대적으로 높은 러닝커브가 존재한다.
  - 하지만 결국 React를 선택했다. 주된 이유는 서비스의 특성(티켓팅 서비스)을 고려했을 때 굳이 써야하는 이유를 발견하지 못했다. 티켓팅 서비스이기 때문에 SEO 최적화가 필요하지 않다. 또한, 많은 API 사용한다면 서버 사이드에서 호출하여 UX를 높일 수 있으나, 많은 API가 요구되지 않았다. 그 외로 NextJS를 접해보지 않았다면 2개월이라는 기간에 개발과 학습을 병행하기에는 어려움이 있다고 판단했다.
  - 그렇다면 SPA 프레임워크에서 Vue, Angular, Svelte는? -> 경험해보지 않았거나 익숙하지 않았기 때문에, 고려하지 않았다.
- **Zustand**
  - 먼저, 우리 서비스에서 "전역 상태 관리가 필요한가"라는 관점으로 생각해보자. 
    - 페이지 별로 인증된 사용자 정보가 필요한 경우가 존재한다.
    - 회원가입 시, 하나의 페이지에 모든 입력 양식이 존재하지 않는다. (입력 양식이 단계별로 존재한다.)
  - 물론 케이스가 적기 때문에 전역 상태 관리 라이브러리가 없어도 될 수 있지만, 개발 단계에서 어떻게 될지 모르기 때문에 일단 추가를 하는 방향으로 결정
  - 그리고 대부분의 상태 관리 라이브러리는 비슷하다고 생각했기에, "개발 친화적인가"가 선택 기준. Recoil, Redux 등 다른 라이브러리를 사용해봤지만 Zustand가 더 직관적이고 러닝 커브도 높지 않았다.
- **React-Router & Genrouted**
  - React-Router는 일반적으로 많이 사용하지만, 개발자가 명시적으로 route를 선언해야 한다는 번거로움을 경험했었다. 
  - 이를 해결하기 위해 file base routing을 제공하는 Genrouted를 도입했다. 이를 통해 route 설정의 번거로움을 줄일 수 있고 코드의 일관성을 높일 수 있다고 판단했다.
- **tailwindcss**
  - 가독성이 떨어지나, 컴포넌트 분리를 통해 충분히 개선할 수 있고 inline styling, 쉬운 반응형 디자인이라는 장점이 있다.
  - css framework는 이번 프로젝트 규모와 특징에 크게 구애받지 않았기에 가장 익숙한 것을 선택했다.
- **axios**
  - 이번 프로젝트에는 사용자 유형에 따라 토큰을 사용하여 API 호출을 하는데, 중복되는 로직(Authorization)을 interceptor를 통해 줄일 수 있다.
- **tanstack-query**
  - 로딩 및 에러처리가 용이하다.
  - 캐싱, 무한 스크롤, 쿼리 키를 이용한 관리 기능을 제공하여 서버 상태 관리의 간소화가 가능하다.
- **shadcn**
  - radix ui를 base로 하기에, 확장에 용이하다.(사용자 입맛에 따른 커스텀이 가능)
  - 제공되는 컴포넌트 시스템을 사용함으로써, 개발 기간 단축이 가능하다.
- **vercel**
  - 직관적인 UI, 배포의 편의성이 높다고 느낌
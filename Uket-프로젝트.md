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
  - React가 아닌 Vue, Angular, Svelte는 경험해보지 않았거나 익숙하지 않다.
  - NextJS는 이미지 최적화, 파일 시스템 기반 라우팅, SSG, SSR 및 자동 Code Splitting, SEO 최적화 등의 좋은 DX를 제공하지만, 그만큼 상대적으로 높은 러닝커브가 있으며 서비스의 특성(티켓팅 서비스)을 고려했을 때 NextJS를 굳이 써야하는 이유를 발견하지 못했다. 
    - 주된 이유는 러닝커브, NextJS를 접해보지 않았다면 2개월이라는 기간에 개발과 학습을 병행하기에는 어려움이 있다고 판단했다.
    - 또한, 티켓팅 서비스이기에 SEO의 우선순위가 높지 않았다.
- **Zustand**: 대부분의 상태 관리 라이브러리는 비슷하다고 생각했기에, "개발 친화적인가"가 선택 기준이었다. Recoil, Redux 등 다른 라이브러리를 사용해봤지만 Zustand가 더 직관적이고 러닝 커브도 높지 않았다.
- **React-Router & Genrouted**
  - React-Router는 일반적으로 많이 사용한다.
  - 하지만, 개발자가 명시적으로 route를 선언해야 한다는 번거로움이 있다.
  - 이를 해결하기 위해 file base routing을 제공하는 Genrouted를 도입했다. 이를 통해 route 설정의 번거로움을 줄일 수 있고 코드의 일관성을 높일 수 있다고 판단했다.
- **tailwindcss**
  - 가독성이 떨어지나, 컴포넌트 분리를 통해 충분히 개선할 수 있고 inline styling, 쉬운 반응형 디자인이라는 장점이 있다.
  - css framework는 이번 프로젝트 규모와 특징에 크게 구애받지 않았기에 가장 익숙한 것을 선택했다.
- **axios**
  - 이번 프로젝트에는 사용자 유형에 따라 토큰을 사용하여 API 호출을 하는데, 중복되는 로직(토큰 처리)을 interceptor를 통해 줄일 수 있다.
- **tanstack-query**
  - 로딩 및 에러처리가 용이하다.
  - 캐싱, 무한 스크롤, 쿼리 키를 이용한 관리 기능을 제공하여 서버 상태 관리의 간소화가 가능하다.
- **shadcn**
  - radix ui를 base로 하기에, 확장에 용이하다.(사용자 입맛에 따른 커스텀이 가능)
  - 제공되는 컴포넌트 시스템을 사용함으로써, 개발 기간 단축이 가능하다.
- **vercel**
  - 직관적인 UI, 배포의 편의성이 높다.
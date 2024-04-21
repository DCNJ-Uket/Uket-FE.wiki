## Genrouted는 어떻게 사용할까?
이번 프로젝트에서는 react-route를 베이스로 하고, file-based routing을 지원하는 [generouted 라이브러리](https://github.com/oedotme/generouted)를 추가적으로 사용합니다.
generouted는 react-router에서 일일히 Route를 선언적으로 정의해야함과 다르게 폴더를 생성하면 자동으로 route가 연결됩니다.
이 외에 nested, dynamic routes, route group 등을 지원합니다.

> genrouted에서 제공하는 문법에 관련해서는 [이곳](https://github.com/oedotme/generouted)을 참고해주세요.
> [NextJS Routing](https://nextjs.org/docs/app/building-your-application/routing)과 매우 유사합니다.
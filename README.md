# Branchat Web

[Branchat Chrome 확장](https://github.com/BranchatBH/Branchat)의 웹 프로젝트입니다. Next.js App Router로 구성되어 있으며, Google OAuth가 끝난 뒤 인증 결과를 로그인 창을 연 쪽으로 전달하는 콜백 페이지가 있습니다.

## 실행

Node.js 22가 필요합니다.

```sh
npm ci
npm run dev
```

[localhost:3000](http://localhost:3000)에서 개발 서버를 확인합니다. 프로덕션 빌드는 `npm run build`로 생성합니다.

| 경로 | 역할 |
| --- | --- |
| [`/`](src/app/page.tsx) | Next.js 초기 화면 |
| [`/auth/callback`](src/app/auth/callback/page.tsx) | OAuth 결과를 전달하고 로그인 창을 닫는 페이지 |

OAuth 설정 시 콜백 URL은 확장 프로그램과 [백엔드](https://github.com/BranchatBH/Branchat-SERVER)의 설정과 일치해야 합니다.

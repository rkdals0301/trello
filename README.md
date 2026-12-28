# Trello 클론 프런트엔드

Vue 기반으로 보드·리스트·카드를 다루는 학습 프로젝트입니다. 화면 상태는 Vuex, 라우팅은 Vue Router, API 호출은 Axios, 드래그 앤 드롭은 Dragula를 사용합니다. [GitHub Pages 데모](https://rkdals0301.github.io/trello/)

## 실행

Node.js 20.19 이상인 20.x 또는 Node.js 22.12 이상이 필요합니다. 로컬 API는 `http://localhost:3000`에서 [trello-server](https://github.com/rkdals0301/trello-server)를 띄웁니다.

```sh
npm ci
npm run dev
```

## 검사

```sh
npm run build
npx playwright install chromium
npm test
```

[브라우저 테스트](tests/trello.spec.mjs)는 API 응답 샘플로 빌드 결과를 검증합니다.

## 학습 자료

- [인프런 Vue.js 강의](https://www.inflearn.com/course/vuejs)
- [프런트엔드 예제 코드](https://github.com/jeonghwan-kim/lecture-vue-trello)

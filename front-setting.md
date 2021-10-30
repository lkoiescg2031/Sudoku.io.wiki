# 프로젝트 초기 환경설정  
1. react app 초기 설정. 
[cra에 typescript 추가하는 방법](https://create-react-app.dev/docs/adding-typescript/)
```
create-react-app test --templates typescript
```

2. 노드 페키지 매니저 설정
  - axios 설치
```
npm i axios
```
   - eslint   
   - prettier 
     - 참고 [eslinst prettier airbnb 설정하기](https://velog.io/@_jouz_ryul/ESLint-Prettier-Airbnb-Style-Guide%EB%A1%9C-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#21-prettier-%EC%84%A4%EC%B9%98--%EC%84%B8%ED%8C%85)

# 실행 매뉴얼
yarn build - 배표용 파일 만들기 {projectpath}/build 에 생성 (기본값)   
yarn start - 개발용 서버 띄우기 (핫리로드 적용됨)
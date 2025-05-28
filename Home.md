# 강의내용 필기 정리

## 폴더 안에 프로젝트 생성
```
 - powerShell : npm create vite@latest
 - 프로젝트 명 입력 -> 언어 선택 -> cd 프로젝트명 -> npm install -> vscode로 열기 npm run dev
```

## map()
```
[1,2,3].map(function(e){
 return ''
})
1. array 자료 갯수만큼 함수 안의 코드 실행해줌
2. 함수의 파라미터는 array 안에 있던 자료임
3. return에 뭐 적으면 array 담아줌
```

## props 
```
부모 -> 자식 state 전송하는 법
1. <자식컴포넌트 작명={state이름}>
2. props 파라미터 등록 후 props.작명 사용
```

## 기타

```
* 원래 자바스크립트는 브라우저에서만 실행가능
 - node.js 자바스크립트를 내 컴퓨터에서 실행 가능하게 해주는 실행 엔진
 - npm : 패키지 매니저 , 자바스크립트 라이브러리들을 사용
 - vite : 라이브러리 리액트,뷰 등등 프로젝트 간단하게 설치해줌 
 ㄴ 소스코드 사이즈 압축 가능, 자바스크립트 컴파일 가능, 빠른 미리보기

/* eslint-disable */
// Lint 끄는 기능

/* 컴포넌트 언제 사용 */
1. 반복적인 html 축약할 때
2. 큰 페이지들
3. 자주변경되는 것들

/* 동적인 UI 만드는 STEP */
1. html css로 미리 디자인 완성
2. UI의 현재 상태를 state로 저장
3. state에 따라 UI가 어떻게 보일지 작성 (조건문 등)

상위 html로 퍼지는 이벤트 버블링을 막고싶으면
e.stopPropagation()

```

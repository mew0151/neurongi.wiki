- **화면 확장 meta tag 추가**

viewportFit: "cover"

- **iOS safe area 투명하게**

`<meta name="mobile-web-app-capable" content="yes" />`

`<meta name="apple-mobile-web-app-status-bar-style"content="black-translucent"/>`

- **AOS safe area 투명하게**

/manifest.json

`"theme_color": "transparent"`

- **global.scss**

body {
    width: 100%;
    height: 100vh;
}


***

**참고**

[PWA 웹 앱 개발 시 상단 상태바 영역까지 작업 영역에 포함하기](https://velog.io/@rabyeoljji/PWA-%EC%9B%B9-%EC%95%B1-%EA%B0%9C%EB%B0%9C-%EC%8B%9C-%EC%83%81%EB%8B%A8-%EC%83%81%ED%83%9C%EB%B0%94-%EC%98%81%EC%97%AD%EA%B9%8C%EC%A7%80-%EC%9E%91%EC%97%85-%EC%98%81%EC%97%AD%EC%97%90-%ED%8F%AC%ED%95%A8%ED%95%98%EA%B8%B0)

[layout.tsx에 Viewport 적용](https://nextjs.org/docs/app/api-reference/functions/generate-viewport)


***



![image](https://github.com/user-attachments/assets/29217382-942a-471c-8e8c-c8a28f313808)
![image](https://github.com/user-attachments/assets/c4e693de-894e-4911-9e5f-afd3de297755)
현타온다.. 그래두 좋다 ^ㅅ^ㅋ
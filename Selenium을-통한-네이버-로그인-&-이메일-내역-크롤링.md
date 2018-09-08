# Selenium을 이용한 네이버 로그인 및 이메일 내역 크롤링

**1. Selenium**
> 1. 브라우저 드라이버 설치(필자는 ChromeDriver)
> 2. driver를 통해 로그인창에서 element를 찾아 아이디, 패스워드 입력
> 3. xpath를 찾아 해당 버튼 submit

**2. 이메일 크롤링**
> 1. driver를 통해 mail페이지로 이동
> 2. beautifulsoup를 이용해 해당 페이지의 소스에서 메일리스트 태그를 가져옴
> 3. 가져온 태그들 출력 후 드라이버 종료

## ChromeDriver
> 1. 크롬드라이버 설치를 위해 [다운로드 사이트](https://sites.google.com/a/chromium.org/chromedriver/downloads)에 접속해서 다운 받으면 됨
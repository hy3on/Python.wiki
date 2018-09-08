# virustotal API를 이용한 폴더 검사 python code 작성
**1. virustotal API**
> 1. API 호출 코드 찾는 방법
> 2. API 호출 코드 확인

**2. Python Code 내용**
> 1. excel의 워크시트 설정
> 2. apikey 등록
> 3. 만들어질 엑셀파일의 사이즈 및 컬러 설정
> 4. 검사내용을 엑셀내부에 저장

## Virustotal API
> 1. Virustotal에서 제공하는 API 호출 코드를 찾기 위해 [virustotal.com](http://www.virustotal.com)에 접속한다.
> 2. Virustotal의 API호출 코드를 사용하기 위해서는 API KEY가 필요한데, API KEY를 얻는 과정에서 회원가입이 필요하다.
> 3. 회원가입을 하고, 자신의 프로필을 확인하는 페이지에서 MY API KEY라는 항목을 선택하면 개인 API KEY와 밑에 줄에 파란색으로 링크되어 있는 [Public API Documentation](https://virustotal.com/ko/documentation/public-api/)이라는 글이 있다.
> 4. 클릭 한 후, 각각 필요한 내용에 따라 호출해야하는 API 소스 코드가 있다.
> 5. 필자의 경우, 1. 파일을 보내고 2. 보고서를 확인해야 하므로 [Sending and scanning files](https://virustotal.com/ko/documentation/public-api/#scanning-files)과 [Retrieving file scan reports](https://virustotal.com/ko/documentation/public-api/#getting-file-scans)의 내용이 필요했다.
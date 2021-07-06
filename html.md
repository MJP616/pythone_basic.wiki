* 파이썬으로 서버에 요청 보내기

import requests (selenium과는 다른 패키지 : 크롤링을 하다보면 무엇인가 입력하거나 특정 버튼을 눌러야 하는 상황이 발생합니다. 이 때 selenium을 이용)

page = requests.get("http://www.google.com") 
page.text

 클라이언트(사이트)가 서버에 요청 "구글열어줘" 
 서버는 html, css, javascript 응답 response



* 웹사이트 주소 이해하기 

https://www.ikea.com/catalog/new?sorting=price&pageNumber=4

> 1. http : 소통방식
> 2. www.ikea.com : 도메인 이름
> 3. catalog/new : 현재 페이지의 경로 
> 4. sorting=price&pageNumber=4 : 쿼리 스트링(파라미터)
> > sorting=price : 가격순으로 정렬 &(으로 파라미터연결) 페이지는 4
> > > url에서 price를 name으로 바꾸면 이름순으로 페이지가 바뀜

http://en.wikipedeia.org/wiki/Computer_programming#Debugging 

>1.#은 위 예시처럼 페이지가 바뀌는게 아니라 원래 페이지에서 섹션만 바뀜 



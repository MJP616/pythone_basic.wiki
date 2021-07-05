* Parsing 

-파싱이란 문자의 구조를 분석해서 원하는 정보를 얻어내는 걸 말한다.
+ extracting what we want from the complicated 'html' 


* Beautiful Soup 
- It is tool for parsing html 


     0. 파싱할 HTML 코드를 변수 html_code에 넣어줍시다. (파이썬에서 여러 
        줄의 텍스트를 """와 """사이에 두면, 하나의 문자열로 인식합니다.)

     1. BeautifulSoup 타입 만들기 
        HTML 코드를 파싱하려면, 먼저 HTML 코드를 'BeautifulSoup 타입'으로 
        바꿔줘야 합니다.  
        bs4 라이브러리의 BeautifulSoup을 불러옵니다.
> from bs4 import BeautifulSoup

> soup = BeautifulSoup(html_code, 'html.parser') 
html_code : BeautifulSoup 타입으로 변환
'html.parser' : HTML을 파싱한다는 의미

> print(type(soup))
type 출력


       2. 특정 태그 선택하기(.select() 메소드)
          괄호 안에 CSS 선택자를 넣으면 특정 HTML 태그만 선택
          모든 <li> 태그를 가져오고 싶으면 CSS 선택자 'li'
> li_tags = soup.select('li')
모든 <li> 태그 선택하기

> print(li_tags)
결과 출력 : [<li>커피</li>, <li>녹차</li>, <li>우유</li>]


        
        3. 태그에서 문자열 추출하기
           BeautifulSoup 태그 뒤에 .text라고 붙이면, 텍스트만 추출
> print(li_tags[0].text)
첫 번째 <li> 태그의 텍스트 출력하기




# 모든 <li> 태그 선택하기
li_tags = soup.select('li')

# 빈 리스트 만들기
beverage_names = []

# 텍스트 추출해서 리스트에 담기
for li in li_tags:
    beverage_names.append(li.text)

# 결과 출력
print(beverage_names)



css 선택자 : 스타일 적용의 범위를 정하는 코드


1. 첫 번째 CSS 선택자: 태그 이름
   CSS 선택자로 '태그의 이름'을 쓰면, 그 태그 모두에 스타일이 입혀집니다.

2. 두 번째 CSS 선택자: 아이디 (id)
   모든 태그가 아닌, 단 하나의 태그에만 스타일
   '아이디(id)'라는 속성을 사용
   아이디를 CSS 선택자로 활용하면, 그 아이디를 가진 태그에만 스타일이 입혀 
   집니다.  
   아이디를 상징하는 기호는 '#'인데, '#coffee'라고 하면 아이디가 coffee인 
   태그만 
   선택합니다.
" #coffee "	아이디가 coffee인 태그
" #tea-leaf "	아이디가 tea-leaf인 태그



3. 세 번째 CSS 선택자: 클래스(class)
   클래스는 여러 HTML 태그에 공통으로 적용할 수 있습니다.

.favorite	클래스가 favorite인 태그
.reverse	클래스가 reverse인 태그



4. 네 번째 CSS 선택자: 속성(attribute)
   예를 들어, <img> 태그에서 흔히 쓰는 alt 속성을 봅시다.  
   alt 속성은 이미지가 로딩되지 않을 경우를 대비해서, 이 이미지가 어떤 이미 
   지인지 텍스트로 알려주는 역할을 합니다.  

속성의 이름과 값으로 태그를 선택하려면, [name="value"] 형식으로 적습니다.

[alt="green-tea"]	               alt 속성의 값이 "green-tea"인 태그
[href="https://www.codeit.kr/"] 	href 속성의 값이 
                                       "https://www.codeit.kr/"인 태그



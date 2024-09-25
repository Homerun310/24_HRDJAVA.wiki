인터프리터 언어

swift/cotlin=> 'smalltalk'으로 만들어짐

o.o.p(object oriented programming)=> 객체 지향 프로그래밍
c언어에서는 오버로딩이 되지 않음
Python => o.o.p, functional programming, dynamic programming 의 특성을 다 가지고 있다
최신언어: go / Rust / 

data /
free store / 
stack / 
code /

stcak => 임시 저장소
자바는 모든파일이 클래스 안에 있어야 함

함수 : 클래스에 종속적이지 않은 
메소드: 클래스에 종속적임(this 키워드)
this 키워드로 클래스의 주소를 알아야함

자바는 메소드(함수가 아님) python은 '함수'지향적 언어

python: 병렬화 프로그램 

print( * )
* => argument : 타입을 지정 안하고 넣는
parameter : 타입을 지정해주고 넣는

a = 1
오른쪽 1이 먼저 실행되고 올라가서 a에 int 타입을 줌, 실행을 해봐야 아는( dynamic programming )

expression 

keyword(=예약어)

int value Of A =1 / value_of_a=1 => camel case / snake case

python 주석 -> #

" " => 주소를 전달해주는 연산자

(.venv): 가상 화면 

= : assignment opperator

a = 'blue' * 5 => 문자열을 5번 반복해라

old c style => 문자열에 null 문자가 포함되어있는지 여부 판단 스타일

input()은 외부로 들어오는 값은 아스키코드값으로 받아들임

print(a, b, c, sep='-') >> a-b-c
csv => comma seperate value
tsv => tab seperate value

null을 설정하고 null을 체크해주는 옵션이 필요한 이유 =>
네트워크 통신에서 데이터가 안들어올 수 있기 때문에
 ?(elvis 연산자) ,  walrus 연산자

condition(조건문)
if 조건:
TAB실행문

i++, ++i 실행안됨
do~while, switch 안됨
if문에서 if 다음에 ()은 안쓰는 것을 추천

Boxing/ Wrapper
: (slice 연산자 => for구문)

for i in range(1, 10 , 2)
   print(i, end='  ')

=> 1  3  5  7  9

*0은 들어가지 않음
for(20, 0, -2)

=> 20 18 16 14 12 10 8 6 4 2

Python 에는 배열이 없다
배열은 연결이 물리적으로 
데이터는 연결이 논리적으로 

linkedlist
헤더-테일 구조
각 요소가 다음 순번의 주소를 가르킴

리스트: 여러개의 데이터값을 하나의 변수에 담을 수 있는 데이터 구조
리스트명 = [데이터, 데이터, 데이터, ....]
서로 다른 타입의 데이터들을 담을 수 있음 => [1, 1.0, 'string']

포인터=>indirectly
[...]각 데이터들의 주소가 담겨있음(포인터 접근)

for 변수 in(연산자) range(반복 횟수의 범위)
for문이 while문보다 속도가 빠르다
for문은 배열과 잘 쓰임

초기화시 => score:list = list()
append => 데이터를 뒤에 붙인다
score[90, 80, .. ]
실제로 90이라는 데이터가 들어가 있는 것이 아니라 90이 담긴 데이터의 포인터 주소가 들어가 있는것
리스트-> 데이터를 저장할 때 변수를 여러개 만들지 않고도 여러개를 저장
set => 쓰다, 집어넣다, 세팅하다 get=> 가져오다
원본수정 => side effect
 
flowers= ['할미꽃', '무궁화', '장미', 'Iris', ] #리스트 마지막에 콤마(,)를 써도됨Traiding comma

x ,y ,z = 10 ,20 ,30 =>(    )가 없는 튜플

*튜플
1. 튜플에서는 리스트의 대괄호([ ]) 대신에 소괄호(( ))를 사용
2. 튜플에서는 리스트와는 달리 요소들의 수정과 추가가 불가

key 값의 기본형은 string

python의 함수 
def
소비형 함수 => void show(int x){......} == 리턴값이 없는
ex) print() 함수

생성형 함수, 함수형 함수, display형

python virtual machine

코드를 짜면 코드공간 -> 스택or힙 -> 전역공간(data memory)
Free Store

함수 내부 =>로컬변수
inline 함수

Local 변수(지역변수) (auto) int value = 10; (static) int value = 20;

전역변수와 지역변수 명이 같아도 함수 안에서는 전역변수에 접근하는것이 아니라 
함수 그 메모리에 있는 더 가까운 지역변수에 접근함

file =  open(file='sample.txt', encoding='UTF-8', mode='w')    open(..) -> 주소
하드디스크에 스트림과 포인터를 만들고 저장한다
file.close => 메모리 누수 방지

인스턴스 변수 & 로컬변수 차이
인스턴스변수: 순서성없음, private, public 등등 접근지정자 가능 , this.으로 포인터 접근가능  
로컬변수: 순서성있음 

jupyter - ipython

클래스안에 메소드를 선언한다고 해도  클래스의 전체적인 틀,  메소드는 각각 다른곳에 만들어짐
animal 클래스의 주소가 메소드에 들어가 있어야함 (그래야 주소를 찾고 메소드를 호출 가능)

클래스에 접근할 수 있는 포인터 변수를 '객체' 라고 함

싱글톤 : 
싱글톤 패턴은 특정 클래스의 인스턴스를 1개만 생성되는 것을 보장하는 디자인 패턴이다. 
즉, 생성자를 통해서 여러 번 호출이 되더라도 인스턴스를 새로 생성하지 않고 최초 호출 시에 만들어두었던 인스턴스를 재활용하는 패턴이다.  
메모리 낭비를 방지할 수 있다.

_ _ㅇ_ _  => 특수 기능
def__init__(self, name) ==> name = 로컬변수
self.name = name  ==> self.name= 인스턴스변수, name = 로컬변수

웹서버에 커리문을 날리면 그 명령문을 DB에 날림 브라우저에 인코딩함(HTML)
커리문
https://www.hollys.co.kr/store/korea/korStore2.do?pageNo=2&sido=&gugun=&store= 

https://www.hollys.co.kr/store/korea/korStore2.do + ~~~~

페이지에서 crtl u 
HTML은 정적 코딩

div = division 섹션 나누는


<list_reverseiterator object at 0x000002C1D7DCA1D0>
iterator => 자료가 연속적이지 않음

메소드는 원본을 수정함 / 전역함수는 원본을 수정하지 않음

#함수포인터
function_a = func; => 함수의 주소를 전달
functino_a = func(); => 함수의 리턴값을 전달

is함수 => is ... ... ? => 의문문인 함수 => 리턴값은 true/false



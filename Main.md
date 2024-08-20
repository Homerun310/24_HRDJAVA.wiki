# 객체지향 프로그래밍 기초
## 내 깃허브 자바파일: [github 자바파일](https://github.com/userhomerun/24_HRDJAVA)
## 자바day1
* 1. 자바 환경설정(https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows)

* 2. [첫번째 예제](https://github.com/userhomerun/24_HRDJAVA/blob/main/day01.java)

* 3. [나이 예제](https://school.programmers.co.kr/learn/courses/30/lessons/250131)

* 4. [자바강의교안](https://github.com/heegyun/24_HRD_JAVA/tree/main)

* 변수란?
* 정수형 상수형 문자형 논리형 문자열형

# 자바day2

* if문: if(조건식1){조건1이 true일 때 실행문}else if(조건식2){조건2이 true일 때 실행문}
* for문: for(i=초기화; 조건식; 증감식){실행문}
* while문: while(조건식){조건식이 true일 경우 실행문
* do while문: do{실행문} while(조건식);
* break: 반복문인 for문, while문, do-while문을 실행중지 하거나 조건문인 switch문을 종료할 때 사용
* continue: for문과 while문 do-while문에서만 사용/ 블록내부에서 continue 문이 실행되면 for문의 증감식 또는 while문의 조건식으로 바로 이동



# 자바day3

* 참조자료형: 모든클래스형. 인터페이스
* 배열생성
* 값 목록으로 배열생성
* 타입[] 변수 = {값0, 값1, 값2 .... }

* ````new 연산자로 배열 생성
* 타입[] 변수= new 타입[길이]

* 다차원 배열=> ``타입[][] 변수 = new 타입[1차원수][2차원수]

* 문자열 길이=> 배열변수.length() 메소드 사용

*배열 for문=>
for(클래스or타입 변수: 배열){ 반복문 실행 }

* Enum 타입: 
* 요일, 계절처럼 한정된 값을갖는 타입/ 먼저 열거 타입 이름으로 소스파일 생성후 한정된 값으로 코드 정의/ 열거타입 이름은 첫문자를 대문자로 하고 캐멀 스타일로 지어줌
* ex) public enum Week{ MONDAY, TUESDAY, WEDNESDAY, .... } 
* * 클래스=> 객체를 생성하고 객체가 가져야할 데이터 필드가 무엇이고 객체의 동작은 무엇인지를 정의
* *클래스 선언은 소스 파일명과 동일하게 작성
* ex) public class 클래스명{ }
* *클래스 변수
* 클래스로부터 객체를 생성하려면 객체 생성 연산자인 new가 필요, new 연산자는 객체를 생성시키고 객체의 주소를 리턴
* * ex) 클래스 변수형= new 클래스();
* * 예) Scanner scan = new Scanner(System.in);

* 생성자 오버로딩=> 매개변수를 달리하는 생성자를 여러개 선언하는 것
* ex) public class Car{ Car(){...}    Car(String model){...}    Car(String model, String color){...}  }
* 생성자가 오버로딩되어 있을 경우 new 연산자로 생성자를 호출할 때 제공되는 매개값의 타입과 수에 따라 실행될 생성자가 결정

*메소드 선언=> 객체의 동작을 실행 블록으로 정의하는것
* 형식: 리턴타입 메소드명 (매개변수, ...) { 실행블록 }

### 메소드 호출
* 클래스로부터 객체가생성된 후에 메소드는 생성자와 다른 메소드 내부에서 호출될 수 있고, 객체 외부에서도 호출될 수 있음
* 외부 객체에서는 참조 변수와 도트(.)연산자로 호출

*return문=> 메소드의 실행을 강제 종료하고 호출한 곳으로 돌아간다는 의미
* 메소드 선언에 리턴 타입이 있을  경우 return문 뒤에 리턴값을 추가로 지정해야 함


*메소드 오버로딩=> 메소드 이름은 같되 매개변수의 타입, 개수, 순서가 다른 메소드를 여러개 선언하는것

*정적멤버: 메소드 영역의 클래스에 고정적으로 위치하는 멤버
* static 키워드를 추가해 정적 필드와 정적 메소드로 선언
* ex) public class 클래스명 { static 타입 필드=초기값;   static 리턴타입 메소드(매개변수){ }  }

* static final 타입 상수=초기값 => 상수 선언


# 자바day4

* ArrayList<클래스> 배열이름=new ArrayList<클래스>();
* 배열이름.add(객체);
 
* Setter
* 데이터를 검증해서 유효한 값만 필드에 저장하는 메소드
 
* Getter
* 필드값이 객체 외부에서 사용하기에 부적절한 경우 적절한 값으로 변환해서 리턴할 수 있는 메소드

* ex) public 타입 getFeildName() {return feildName; }   public void setFeildName(타입 feildName){ this.feildName = feildName; } 


* if(변수 instance of 클래스){
 ((클래스)변수).메소드(); }
* ==> 리스트에 있는 객체가 해당 클래스의 인스턴스인지를 판단

* 자식타입 변수=(자식타입) 부모타입객체;
* 부모타입객체 --> 자식타입 (강제타입 변환)

# 자바day5
* 클래스 implements 인터페이스 // 인터페이스 extends 인터페이스// 클래스 extends 클래스
* 중첩클래스: 클래스 내부에 선언한 클래스
* 멤버클래스: 클래스의 멤버로서 선언되는 중첩클래스
* 로컬클래스: 메소드 내부에서 선언되는 중첩클래스

### 멤버클래스 에시
* class A {  class B {...} }  A객체를 생성해야만 B객체를 생성할 수 있음
* class A {  static class B {...} } A객체를 생성하지 않아도 B 객체를 생성할 수 있음

### 로컬클래스 예시
* class A { void method() {  class B {...}  }  }  method가 실행될 동안에만 B객체를 생성할 수 있음

* 중첩인터페이스:  해당 클래스와 긴밀한 관계를 맺는 구현 객체를 만들기 위해 클래스의 멤버로 선언된 인터페이스
* class A { public static interface B { //상수 필드, //추상메소드 //정적메소드 //디폴트메소드 } }

### 익명 객체
* 이름이 없는 객체. 명시적으로 클래스를 선언하지 않기 때문에 쉽게 객체를 생성할 수 있음
* 필드값, 로컬변수값, 매개변수값으로 주로 사용

### 익명 자식 객체: 부모 클래스를 상속받아 생성되는 객체
* new 부모생성자(매개값,...) { //필드 //메소드  }

* 익명 구현 객체: 인터페이스를 구현해서 생성되는 객체/ 인터페이스 타입의 필드. 로컬변수. 매개변수의 값으로 대입할 수 있음
* new 인터페이스() { //필드 //메소드  } 

# 자바day6

* 예외(Exception): 잘못된 사용 또는 코딩으로 인한 오류
* 예외 처리: 예외 발생시 프로그램의 갑작스러운 종료를 막고 정상 실행을 유지할 수 있게 처리하는 코드
* try{예외 발생 가능 코드...}catch(예외클래스 e){예외 처리...}finally{항상 실행...}
* 리소스: 데이터를 제공하는 객체. 리소스는 사용하기 위해 열어야하며 사용이 끝난 다음에는 닫아야(close)함
* try-with-resources 블록을 사용하면 예외 발생 여부와 상관없이 리소스를 자동으로 닫아줌
* 예외 떠넘기기: 메소드 내부에서 예외 발생 시 throws 키워드 이용해 메소드를 호출한 곳으로 떠넘기기
* throws는 메소드 선언부 끝에 작성. 떠넘길 예외 클래스를 쉼표로 구분해서 나열
* throws Ex) 리턴타입 메소드명(매개변수, ...) throws 예외클래스1, 예외클래스2,....{ }
 
### 데이터 입출력
1) 스트림이란?
* Data source(file, keyboard, 원격컴퓨터): 데이의 근원
* Data Destination(파일, 모니터, 프린터, 메모리): 데이터가 최종적으로 도착하는 곳
* 데이터소스>------>프로그램>------>데이터 목적지
* Stream 클래스의 InputStream 클래스 변수==>in  PrintStream 클래스변수==>out

* 스트림의 특징: Fifo 구조, 단방향, 

* 스트림의 구분
* 스트림에서 다루는 데이터가 무엇이냐에 따른 구분

* 바이트기반 스트림( 1바이트 단위로 데이터가 이동-->XXXOutputSTream/InputStream
* 캐릭터기반 스트림( 2바이트 단위로 데이터가 이동-->XXXWrite/Reader

* 스트링안에 들어온 데이터를 그대로 내보내느냐 아님 가공절차를 거친 뒤 내보내느냐
* Node Stream: 노드 스트림만이 데이터 소스에 직접 연결이 가능하다. 달걀 그대로 내보내는 스트림이라면
* Filter Stream: 필터 스트림은 그 달걀을 가공해서 (맥반석, 후라이, 찜) 필터스트림은 데이터 소스에 직접연결은불가능하고 데이터 소스에 직접연결하는 노드스트림을 가공하는 역할을 하는 스트림이다. 따라서 노드스트림과 연결해서 사용해야함

* 객체를 네트워크를 통해 전송하거나 파일로 저장하고자 할 때-->ObjectOutputStream/ObjectInputStream
* 이 때 저장될 객체는 반드시 java.io.Serializable을 구현하고 있어야한다

* DataInput/DataOutput: 자료형대로 데이터를 만들고 보냄
BufferedInputStream 클래스는 FilterInputStream으 상속받은

* 프로그램을 기준으로 데이터가 들어오면 입력 스트림, 데이터가 나가면 출력 스트림
* 입출력과 관련된 라이브러리를 java.io 패키지에서 제공 
* Ex) InputStream, OutputStream, Reader, Writer
* OutputStream: 바이트 출력 스트림의 최상위 클래스로 추상 클래스/ 모든 바이트 출력 스트림 클래스는 이 OutputStream 클래스를 상속받아서 만들어짐

### 보조스트림
* InputStream을 Reader로 변환
* InputStream is = new FileInputStream("..");
* Reader reader = new InputStreamReader(is);

# 자바day7
### TCP 네트워킹
T* CP 서버 프로그램을 개발하려면 우선 ServerSocket 객체를 생성, 기본생성자로 객체를 생성하고 port바인딩을 위해 bind() 메소드를 호출해도 ServerSocket생성
* ServerScocket serverSocket = new ServerSocket();
* serverSocket.bind(new InetSocketAddress(5001);
* ServerScoket이 생성되면 연결요청을 수락을 위해 accept() 메소드를 실행
* accept()는 클라이언트가 연결요청하기전까지 블로킹(실행멈춘상태)클라이언트의 연결요청이 들어오면 블로킹이 해제되고 통신용 Socket을 리턴
* 리턴된 Socket을 통해 연결된 클라이언트의 IP주소과 Port번호를 얻으려면 getRemoteSocektAddress() 메소드를 호출해서 InetSocketAddress를 얻은 다음 getHostName()과 getPort() 메소드를 호출

* ServerSocket의 close() 메소드를 호출해서 Port 번호를 인바인딩해야 서버 종료

### TCP 클라이언트
* 클라이언트가 서버에 연결 요청을 하려면 Socket 객체를 생성할 때 생성자 매개값으로 서버 IP 주소과 Port번호를 제공

* 로컬 컴퓨터에서 실행하는 서버로 연결요청을 할 경우에는 IP주소 대신 localhost 사용 가능
* Socket socket = new Socket("IP", 50001);

* Socket socket = new Socket(new InetSocketAddress("domainname ", 50001);
* 기본생성자로 Socket을 생성한 후 connect()메소드로 연결 요청 가능
* socket = new Socket();
* socket.connect(new InetSocketAddress("domanename ", 50001);


# 자바day8
### tcp 서버<>클라이언트 대화

# 자바day09
### DataBase 설정

# 자바day10
* borads 테이블로 게시판 만들기=>이것이 자바다 2권 p950~
* create, read, update, delere, clear, exit 메소드를 만들어 구현한다.
* boards 테이블의 한 개의 행(게시물)을 저장할 Board 클래스를 작성한다 컬럼 개수와 타입에 맞게 필드를 선언하고 Getter, Setter, toString() 메소드를 자동 생성시킨다.
* order by 수 desc => 내림차순 정렬



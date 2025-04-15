사물인터넷 개요
===

### 사물 인터넷 개념
: 개체나 센서, 일상용품이 네트워크에 연결되고 정보처리 능력을 갖게 되어, 인간의 개입이 거의 없이 정보를 생성, 교환, 소비하여 정해진 기능을 수행하는 것

<hr>

Arduino C++ 프로그래밍
===
### 변수 선언 형식
##### 변수형
| 변수형 | 용도 | 범위 | 크기(바이트) |
|:---|:---|:---|:---|
|**bool**|True(False)|0.1|1|
|**int**|카운트용 정수|UNO: -32,768 ~ 32,767 <br> ESP8266: 약 -21억~21억|2 <br> 4|
|**unsigned long**|가장 큰 정수, 시간 표시용|0 ~ 약 42억|4|
|**float**|소수점 있는 숫자|유효숫자 6자리|4|
|**char**|문자 한 개|-128 ~ 127|1|
|**string**|문자열을 보관하는 클래스|연속된 문자 묶음|가변|

>int형 변수는 마이크로컨트롤러의 종류에 따라 값의 범위가 달라지므로 주의

1) unsigned long, 아두이노에서 가장 큰 정수로 주로 밀리초 단위 표현에 사용
2) int or long, 정수 변수는 표현 영역의 각 절반으로 양수와 음수를 표시
3) char, 영숫자나 특수 문자 한 개를 표현한다. 실제로는 1byte를 차지하는 부호 있는 정수이며 연산도 가능
4) string, C++의 변수형이 X, 아두이노에서 만든 클래스

##### 변수명
> 영문자, 숫자, 그리고 _(underscore)를 섞어 변수명을 만듦, 숫자로 시작하면 안되며, 영문자는 대소문자를 구분
- 중간에 공백이 있으면 안됨
- 여러 단어로 변수면 만들 때, 첫 단어 소문자, 이후의 단어는 첫 글자만 대문자로 작성 (Camel Case)사용

##### 변수의 적용 범위
1) 전역 변수
- 변수를 setup()보다 앞에 선언, 모든 영역에서 변수라 부를 수 있음(global variable)
- 전역 변수는 메모리가 끝까지 유지되며, 가용 메모리가 줄어듬

2) 지역 변수
- 대부분의 변수는 프로그램의 특정 함수에서만 사용(local variable)
- 선언된 함수 또는 블록 안에서만 통용
- 메모리 활용면에서 유리

##### 변수의 속성 지정하기
1) const: 변수 선언 시 값이 중간에 바뀌지 않는다면 변수형 앞에 const를 붙이는게 좋다
2) static: 함수 안의 지역 변수라도 값이 유지되어야 하는 경우, 이때 static을 붙여 변수 선언(static변수는 값을 바꿀 수 있다)
> **static으로 선언된 변수는 메모리에서 전역 변수처럼 관리**

### 배열
> **배열?: 변수에 개수를 지정한 것 [같은 속성을 갖는 연속적인 변수는 개수를 지정하여 선언할 수 있다]**

```C++
// 선언 방식: 변수형 배열명[개수];
float temp[3];

// 초기값을 정하거나, 한꺼번에 다룰 수 있음: 변수형 배열명[n] = {초깃값0, ... 초깃값n-1};
float temp[3] = {23.5, 34.5, 34.2};

// 배열을 모두 0으로 초기화
float temp[3] = {};
```

### String Class
> **String?: String Class는 문자열을 다루는 프로그램 묶음 [아두이노에서는 쉽게 문자열을 다루기 위해, String Class 만듦]**
##### String object 만들기
- String Class는 필요할 때마다 오브젝트를 만들어서 사용하면 됨, 오브젝트를 만들 때 초깃값을 지정할 수 있음

```C++
String object1;
String object2 = "초깃값";
``` 
1) String Object, 하나의 문자열은 직접 할당할 수 있음
2) String Object, **몇개든 +로 연결** 할 수 있으며, 연결할 대상 중 **적어도 하나는 String Object 속성을 가져야 함**
3) **String은 클래스고 fullName, name, family는 object**, object를 다루는 다양한 함수(method)를 사용할 수 있음

```C++
// 상수나 변수를 String으로 감싸도 String으로 변환
String('a' , "String");
String(1);
String(var1);
String(float);
```

### 조건문
##### if문
> 가장 기초적인 명령어
```C++
if (Serial.available()) {
    // True일 때, 수행 할 명령어 | 명령어는 {}로 묶음
    char c = Serial.read();
    Serial.print(c);
}
```
- **메소드 Serial.available()은 버퍼에 문자가 도착해 있으면 True**
##### if else문
> 조건식이 거짓인 경우에도 실행하려면 else문 추가
```C++
if (조건식) {
     // True일 때, 수행 할 명령어 | 명령어는 {}로 묶음
}else if (조건식n) {
     // 조건식n 일 때, 수행 할 명령어 | 명령어는 {}로 묶음
} else {
    // True일 때, 수행 할 명령어 | 명령어는 {}로 묶음
}
```

##### 비교 연산자
> 조건식은 비교연산자로 표현되는 경우가 많음

| 비교연산자 | 의미 | 
|:---|:---|
| a == b | 같다  |
| a != b | 같지 않다 |
| a > b  | a가 b보다 큼  |
| a >= b | a가 b보다 크거나 같음  |
| a < b  | a가 b보다 작음  |
| a <= b | a가 b보다 작거나 같음  |

##### 논리 연산자 
> 참 또는 거짓인 두 값을 이용하여 새로운 참, 거짓을 찾는 연산자

| 논리연산자 | 의미 | 설명 |
|:---|:---|:---|
| !a | NOT | 참,거짓을 서로 바꿈 |
| a && b  | AND | 둘 다 참일때 참 |
| a || b  | OR | 둘 중 하나가 참이면 참 |

**&과|를 두 개씩 겹쳐 사용하는 점 주의, 한 개만 사용하면 비트 연산자로 사용되어 다른 결과가 도출됨**

##### 중첩된 조건문
> 선택이나 반복을 위한 논리식 안에 새로운 논리식을 중첩해 사용

```C++
if (조건식) {
    // True, 실행
    if (조건식) {
        // True, 실행
    }else{
        // False, 실행
    }
}else{
    // False, 실행
    if (조건식) {
        // True, 실행
    }else{
        // False, 실행
    }
}
```

##### Switch문 
> 하나의 변숫값을 비교하여 여러 값으로 나누어 수행할 때 사용
```C++
switch (정수형 변수) {
    case 값1:
        // 변수 == 값1, 수행할 명령어 그룹
        break;
    case 값2:
        // 변수 == 값2, 수행할 명령어 그룹
        break;
    default:
        // 변수에 일치하는 값 (X), 수행할 명령어 그룹
}
```

##### 삼항 연산자(?:)
> - 여러줄의 조건식을 한줄로 표현할 때 사용
```C++
변수 = 조건식 ? True(var) : False(var);
```
```C++
boolean status = true;
int value;
value = status ? LOW : HIGH;
digitalWrite(LED_BUITIN, value);
// status는 true, Low -> value
```
<hr>
시리얼 통신
===

### 시리얼 통신? 

> 정보처리기기는 기본으로 시리얼 통신을 지원, 두 기기 간에 통신 속도를 약속하고 송수신 회선을 각각 지정하여 데이터를 주고받음

- 보드에는 시리얼 통신을 지원하는 UART(Universal Asynchronous Receiver/Transmitter)가 장착되어 있음
- UART에는 TX(Transmisson), RX(Reception)이 존재, TX는 다른 기기의 RX와 연결, RX는 다른 기기의 TX와 연결, GND는 서로 연결

##### 아두이노 보드와 PC 간의 시리얼 통신
> 아두이노에는 Serial Object가 미리 생성되어 있음, D1 mini는 이를 통해 통신

- 보드와 PC 모두 USB 모듈이 있으므로 USB 케이블로 연결
- USB 모듈의 도움을 받지만 두 기기는 시리얼로로 통신

##### 시리얼 모니터로 출력
> 보드에서 Serial Object를 이용하여 데이터를 전송하면 IDE의 시리얼 모니터는 수신된 내용을 화면에 표시

| 메소드 | 의미 |
|:---|:---|
| begin(송수신 비트 수) | 초기화, 초당 송수신 비트 수 지정 <br> 주로 115200을 지정  |
| print(출력할 값) | 인수를 눈에 보이는 글자로 출력함 |
| println(출력할 값) | 인수를 눈에 보이는 글자로 출력하고 줄바꿈 |
| write(숫자 값) | 메모리상의 내용을 1바이트 출력함 |
| printf(출력 포맷, 값 리스트) | 지정한 포맷에 맞춰서 여러개의 값을 눈에 보이는 글자로 출력 |

###### begin()
> Serial Object를 사용을 위한 baud rate 지정에는 begin() 사용
```c++
Serial.begin(통신 속도);
```
###### print()
> Serial.print()는 값을 문자, 문자열 또는 10진수 숫자로 출력
```c++
Serial.print(val);
Serial.print(val, format);
Serial.println(val);
Serial.println(val. format);
```
**format으로도 DEC,BIN,OCT,HEX 지정하면 val값을 각각 10,2,8,16진수로 출력**

###### write()
1) 문자, 문자열의 경우 결과가 같으나 숫자로 출력할 경우는 다름
2) Serial.write()는 메모리 내용을 그대로 보냄
3) Serial.write()를 사용하여 숫자를 전송하면 데이터 양이 줄어들지만 다루기 불편, 필요할 때만 사용

```c++
Serial.write(byte형 val);
Serial.write(문자|문자열);
```

###### printf()
> Serial.printf()의 첫 인수는 출력을 위한 포맷으로 문자열로 표시함, %로 시작하는 형식은 다음에 오는 값 리스트(인자)와 하나씩 대응됨, Serial.print()보다 직관적임
```C++
Serial.printf(format, 값 리스트 ...);
```
##### 시리얼 모니터에서 입력
> Serial과 관련된 메소드
| 메소드 | 의미 |
|:---|:---|
|available()|입력버퍼에 도착한 문자의 개수 반환|
|read()|입력버퍼에서 한 글자를 읽어서 반환|
|parseint()|입력 버퍼에서 정수가 되는 부분까지 읽은 후 정수로 바꿔서 반환|
|parsefloat()|입력버퍼에서 소수점 있는 수가 되는 부분까지 읽은 후 float로 바꿔서 반환|
|readStringUntil()|끝 문자로 표시된 문자가 나오기 전까지 읽어서 지정한 배열에 삽입|

###### 입력한 내용을 그대로 출력
> 다음은 입력된 문자를 처리하는 전형적인 루틴
```C++
while(Serial.available()){
    char c = Serial.read();
    // 후속 처리
}
```
1) 모니터에 데이터를 입력하면 보드의 수신 버퍼에 도착, 프로그램은 Serial.available()을 통해 문자수를 확인
2) 문자수가 0이 아니면 Serial.read()를 호출하여 하나씩 읽어옴
3) Serial.available()이 알려주는 숫자는 1씩 줄어드는데 0이 되면 while을 벗어남

###### 추가 입력 문자
|추가 입력 문자|추가로 입력되는 문자|
|:---|:---|
|line ending 없음|추가 입력 문자 없음|
|새 줄|\n: New line, Line Feed, Ascii cord: 10|
|캐리지 리턴|\r: Carriage Return, Ascii cord: 13|
|Both NL & CR|\r\n: Carriage Return + New line|

###### int, float, 문자열 입력 받기
> key와 val
+ 시리얼 통신을 위해서는 데이터 형식을 먼저 정해야함
+ 데이터 key와 val을 한 쌍으로 주고받으면 편함
+ c(key)와 val(123)은 'c123' or 'c 123'으로 입력할 수 있음

|데이터|key|val의 데이터 형식|val의 변수 이름|입력 예|
|:---|:---|:---|:---|:---|
|개수|c|int|cnt|c125 or c 125|
|온도|t|float|temp|t26.6 or t 26.6|
|이름|n|String, 문자 끝에;|name|ngildong;|

### 반복문
##### while문
> 조건식이 True일 때, {} 안의 프로그램을 수행, 다시 조건식을 테스트해서 True일 경우 다시 수행하는 과정을 반복
```c++
while (조건식) {
    // True일 때, 수행할 명령어 그룹
}
```
**break: 빠져 나옴, continue: 나머지 코드 무시하고 반복할 수 있음**

##### do While문
> 조건식을 마지막 while문에서 테스트, {}안의 **프로그램은 최소 한 번 실행**
```C++
do{
    // 이 명령어 그룹 먼저 한 번 수행, 조건식 True면 계속 수행
} while (조건식) ;
```

##### for문 
> 처음 선언문을 실행 후 조건식 True면 실행, 매회 마지막 명령어를 실행하고 조건식 테스트를 반복
```C++
for ( 변수 선언문 ; 조건식 ; 매회 마지막 명령어 ){
    // 명령어 그룹
}
```
**변수 선언문은 비워두고 ;으로 조건식과 구분 가능**

### 주기적으로 if 블록 실행하기
> setup()과 loop()는 아두이노의 기본, setup()은 단 한번 수행, loop()는 반복적으로 수행된다
```C++
void setup(){
    Serial.begin(115200);
    Serial.println();
}

void loop(){
    static unsigned long loopCnt = 0;
    static unsigned long nextMil = millis() + 1000;
    // 값 유지를 위해서 static 선언
    // millis()는 가동시간을 밀리초 단위로 알려줌(내장 함수)
    // nextMil은 1초 후를 나타내는 변수, millis() + 1000으로 초기화
    loopCnt++; // loopCnt = loopCnt + 1

    if (millis() > nextMil){
        nextMil = millis() + 1000;
        Serial.println(loopCnt);
        loopCnt = 0;
    }
    // True, nextMil 1초 이후로 정해짐, 다시 1초 후 True
    // 약 94,000회마다 True, 나머지 실행은 False이므로 실행 X
}
```

### LED 제어하기
1) 아두이노 보드에는 여러 센서와 디스플레이 장치가 붙어있음
2) 프로그램 작성 시 장치들에 골고루 시간을 할당해야 함
3) 특정 기능 수행에 로직을 묶어서 다른 일을 못하게 되면, **블로킹(Blocking)** 되었다고 함
4) 반대로 여러 기능을 수행하는 것은 **논블로킹(non-blocking)** 방식이며, 아두이노에서도 논블로킹 방식으로 프로그래밍 해야함

** 꼭 non-blocking으로 해야 하는 것은 아님 **

### 타이머 사용하기
1) 인터럽트(interrupt)는 외부의 자극이나 시간에 의해 마이크로컨트롤러에 긴급히 전달되는 신호
2) 타이머는 마이크로컨트롤러에 포함된 하드웨어 장치로 보드의 종류에 따라 프로그램 작성 방법이 다름

##### simple Timer(아두이노 우노, ESP 계열)
> SimpleTimer는 하드웨어 타이머나 인터럽트 대신 millis() 함수 기반으로 작성된 통상적인 클래스, 마이크로컨트롤러 종류와 상관없이 사용가능 함

```C++
#include <SimpleTimer.h>
SimpleTimer timerCnt;

unsigned long loopCnt;

void timerCntFunc(){
    Serial.println(loopCnt);
    loopCnt = 0;
}

void setup(){
    Serial.begin(115200);
    Serial.println();

    timerCnt.setInterval(1000, timerCntFunc);

}

void loop(){
    timerCnt.run();
    loopCnt++;
}
```
- loop()의 반복 시기가 일정하지 않을 수 있음, SimpleTimer Object에서 지정한 함수의 수행 시간도 달라질 수 있음
- SimpleTimer의 주된 용도는 1초 이상의 간격으로 주기적으로 센서 데이터를 취득하는 것
- LED제어와 같이 정확한 시간이 중요하면 **Tinker**, loop의 수행 속도에 맞춰 센서 데이터를 취득하는 것이 중요한 경우 **SimpleTimer**를 사용

**Tinker, 아두이노 우노에서는 지원 X**

### 함수
##### 함수의 구조
> 함수(function)은 특정 기능을 수행하는 프로그램의 묶음
```C++
// 매개변수(parameter)가 필요 없으면 비움
전달받을_데이터형 함수 이름(매개변수 리스트) {
    // 명령어 그룹
    return 전달할 데이터형의 값이나 변수
}

void 함수 이름() {
    // 명령어 그룹
}
```

##### 함수 호출법
1) 함수의 이름만으로 호출하는 방법
2) 인수의 값을 복사하여, 매개변수로 전달하는 방법
    - Call, 인수의 변수형과 함수의 매개 변수형은 일치해야 함
    - 복사해서 전달, 두 변수는 서로 다른 영역을 가짐
    - 매개 변수의 값을 바꿔도 호출할 때 사용한 인수의 값 변하지 않음
3) 사용한 인수를 매개 변수에서 참조하여 사용하는 방법
    - 함수 호출 시 인수로 사용한 변숫값을 함수 내에서 수정하려면 함수의 매개 변수 다음에 '&'을 붙임
    - &, 변수의 주소를 전달하는 역할

##### 함수 오버로딩
> 같은 이름에 매개 변수형이나 개수를 다르게 갖는 것을 함수 오버로딩(function overloading)이라 함

##### 함수 프로토타입
> 함수의 요약정보를 함수의 프로토타입(function prototype)이라함
1) 아두이노 IDE는 전처리 과정에서 프로토타입을 setup()함수 앞부분에 자동으로 넣어줌, 아두이노 IDE 환경에서는 프로토타입을 작성하지 않음
2) c++의 기본 기능 X, IDE의 부가 기능

### 클래스(Class)
> 재사용할 수 있는 프로그램 묶음, 하나의 클래스는 공유할 수 있는 변수와 함수로 구성되어 있음

```C++
class class_name {
    public:
        // constructor
        class_name();
        class_name(argument_list);
        // method 선언
    private:
        // 내부 사용 변수 선언
}; 
```
1) Class, 함수가 아니라 명령어이므로 끝에 ;을 붙임
2) class_name, 첫문자를 대문자로 지칭, object, class와 구분하여 소문자로 작성하면 좋음
3) public, private를 붙여서 두 영역으로 나눔
4) public, 외부에 알려줘야 할 메소드의 프로토타입을 정의 | private, 메소드 안에서 사용할 함수나 변수를 선언, 외부에 값이 알려지지 않음
5) Class, 이름과 같은 이름을 가진 특별한 함수를 생성자(constructor)라고 함


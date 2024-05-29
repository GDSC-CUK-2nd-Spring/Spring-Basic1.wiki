# GDSC - Spring 기초반

JAVA 기초
- 절차적 프로그래밍 & 객체지향 프로그래밍
- 접근 제어자 (public, private, static)
- 인터페이스
- getter와 setter
- 컬렉션

Spring 
- spring Framework
- spring 장점/특징

---
## JAVA 기초 개념
스프링의 핵심원리 - 객체지향의 원리 와 스프링이 어떻게 지원하는 지

IOC(제어의 역전), DI(의존 관계), 컨테이너,  다형성

SOLID(객체지향 설계의 원칙)- SRP, OCP, DIP,

### JAVA 기초

#### 객체
- 속성 → 변수
- 기능 → 함수
---
### 객체지향 프로그래밍

컴퓨터 프로그램을 여러 독립적인 부품들의 조합, 객체들의 유기적인 협력과 결합으로 파악

일부분의 작은 부품을 먼저 만들고 여러 객체들을 조립해서 하나의 완성된 프로그램을 만드는 방법

유연하고, 변경 용이하게 → 구현 대상이 변경되어도 영향을 받지 않는

코드 변경 최소화, 유지 보수

- 추상화

  공통성과 본질을 모아 추출한다 /   **역할과 구현의 분리**

  ![자동차-추상화](https://prod-files-secure.s3.us-west-2.amazonaws.com/bfab8e96-b198-4e50-8604-f006c16e963d/479a95e5-55dd-4b19-b7ef-6670a178ac0c/Untitled.png)

  이동수단 ( 상위 클래스 )  - 자동차, 오토바이( 하위 클래스 )

  전진, 후진 공통적인 기능 (메서드)  뿐만 아닌 바퀴 공통적인 속성(변수) 도 가능

  `vehicle`이 하나의 **인터페이스** 라고 보면 됨

  `Car` 와 `MotorBike` 를 **구현체**

    ```java
    // 이동수단 인터페이스 정의 ( 객체의 역할만 정의
    public interface vehicle {
    	public abstract void start();
    	void moveForward();
    	void moveBackward();
    }
    ```

    ```java
    // Car 클래스 , motorbike 클래스
    public class Car implements vehicle{ // 이동수단을 구체화함
    	 @Override
    	public void moveForward() {
    		System.out.println("전진");
    	}
    	@Override
    	public void moveBackward() {
    		System.out.println("후진");
    	}
    }
    ```

- 상속

  기존 클래스 재활용하여 새 클래스 작성

  클래스 간 공유될 수 있는 속성, 기능을 **상위클래스로 부터 확장된 여러 개 하위클래스들이 모두 상위 클래스의 속성과 기능을 간편하게 사용**할 수 있도록 → 반복X 간편하게 접근

  ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/bfab8e96-b198-4e50-8604-f006c16e963d/c886e5a7-8240-41aa-b1bd-6af493a67015/Untitled.png)

  빨간색 → 속성과 기능 (모두 공통적인 부분

  파란색 → 자동차와 오토바이의 각자 고유의 기능들

    ```java
     // vehicle 클래스
    public class vehicle {   // 상위클래스 정의
    	String model; 
    	String color;
    	int wheels;
    	
    	void moveForward() {
    		System.out.println("전진");
    	}
    	void moveBackward() {
    		System.out.println("후진");
    	}
    }
    ```

    ```java
    // car 클래스
    public class Car extends vehicle{ // 하위클래스 car로 확장
     
     //car의 고유 기능 추가
     boolean isConvertible; 
     
     void openWindow(){
    	 System.out.println("창문열기");
    	 }
    }
    ```

    ```java
    //motorbike 클래스
    public class motorbike extends vehicle{
     
     //motorbike의 고유 기능 추가
    	boolean isRaceable;
    	
    	//매서드 오버라이딩 -> 기능 재정의
    	@Override
    	void moveForward() {
    		System.out.println("오토바이 전진");
    	}
    	public void stunt(){
    		System.out.println("묘기중");
    	}
    }
    ```

  **매서드 오버라이딩**

  → 인터페이스를 통한 구현과 상속을 구분하는 차이

  상속  : 상위클래스의 속성과 기능을 그대로 받거나 선택적으로 재정의 가능

  인터페이스를 통한 구현 : 인터페이스에 정의된 추상 메서드의 내용이 하위클래스에 정의되어야함 ( 하위 클래스에서 구체적인 구현을 하도록 함)


- 다형성
  - 어떤 객체의 속성이나 기능이 상황에 따라 여러가지 형태를 가질 수 있는 성질
      - 메서드 오버로딩, 메서드 오버라이딩
      오버 라이딩을 사용하면 같은 이름의 `moveForward()`와 `moveBackward()`를 맥락에 맞게 재정의 
      - 같은 이름의 메서드가 상황에 따라 다른 역할 수행
      - 넓은 범위의 타입(상위 클래스)의 참조변수로 하위클래스들을 참조할 수 있는 능력

- 캡슐화


---

### 접근제어자

두개 이상 같이 사용할 수 없음 
**정보 은닉** 

- private  -외부에 공개X 해당 객체의 public 메소드통해서만 가능,
public 인터페이스 직접 구성X 세부적 동작만 구현
-public - 외부공개, 어디서나 접근O
private 멤버와 프로그램 사이의 인터페이스 역할
- default - 접근 제어의 기본값, 같은 클래스와 패키지에 속한 멤버만 접근가능
- protected -부모 클래스에서는 public처럼, 외부에서는 private 멤버처럼
1. 이 멤버를 선언한 클래스 멤버
2. 이 멤버를 선언한 클래스가 속한 패키지 멤버
3. 이 멤버를 선언한 클래스를 상속받은 자식 클래스 멤버

#### 패키지...?
- 클래스들의 모음집
- 클래스명의 고유성 보장
- 서로 다른 용도의 라이브러리를 도입할 때 이름이 충돌하는 클래스들이 있을 수 있는데 패키지 기능사용하여 충돌하는 것을 방지함


## Spring
- 비즈니스 로직을 구현하는 기술을 덜 복잡하게 만듦
- java 언어 기반 - 객체 지향 언어 ( 단순, 유연, 변경 편리)


### spring framework
- 프레임 워크
    - 개발하는 데에 있어 필요한 모든 업무, 기술과 관련된 코드들의 뼈대를 제공하는 프로젝트
- 순수한 java만을 통해서 객체를 만든다 ( = POJO )
    - 외부 라이브러리, 모듈 없이
    - 객체가 외부 모듈에 의존한다면 코드 전부 변경해줘야함
    - 유연하게 변화와 확장에 대처 가능
    - => IoC/DI, AOP, PSA
- 다형성을 극대화 함 
  

### spring boot
- 스프링을 편리하게 사용할 수 있도록 지원
- 빌드, 서버 구축까지 쉽게 할 수있도록 도와줌
- 

### 좋은 객체 지향 설계
SOLID

- SRP - 단일 책임 원칙
    - 한 클래스는 하나의 책임만
    - 책임을 적절하게 잘 조절해야함
    - 기준은 변경 - 변경이 있을 때 파급효과가 적으면 잘 따른 것
    - 예) UI 변경
- OCP - 개방 폐쇄 원칙
    - 소프트웨어 요소는 확장에는 열려 있으나 변경(클라이언트 가 )에는 닫혀 있어야함
    - 기능을 추가할 때 인터페이스를 변경하는 것이 아니라 인터페이스를 활용해서 새로운 클래스를 하나더 만들어야 함
    - 객체 생성, 연관관계를 맺어주는 별도의 조립, 설정자가 필요함
- LSP - 리스코프 치환 원칙
    - 프로그램의 정확성을 깨뜨리지 않으면서 하위 타입의 인스턴스로 바꿀 수 있어야함
    - 우리끼리의 즉, 인터페이스 규약을 지켜야함
    - 예) 뒤로가는 엑셀 구현,, - 이런건 안된다
- ISP - 인터페이스 분리 원칙
    - 특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 나음
    - 자동차 인터페이스 → 운전 인터페이스(주차, 엑셀 등등) , 정비 인터페이스
    - 사용자 클라이언트 → 운전자 클라이언트, 정비사 클라이언트
    - 정비 인터페이스가 변해도 운전자 클라이언트에 영향을 주지 않
    - 인터페이스가 명확해지고 대체 가능성 높아
- DIP - 의존관계 역전 원칙
    - 클라이언트가 구현 클래스를 보지말고 인터페이스만 봐야한다!
    - 역할에 의존하게 해야한다 유연하게 구현체 변경 가능


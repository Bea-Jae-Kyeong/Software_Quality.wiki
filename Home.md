Welcome to the Software_Quality wiki!

Pass, Block, Fail

### 블랙박스 기법(명세기반 기법과 경험기반 기법을 포함함) : 

테스트 대상의 내부구조(코드)를 참조하지 않고 테스트 베이시스, 개발자와 사용자들의 결험을 바탕으로 기능적 혹은 비기능적 테스트 케이스를 도출하고 선택하는 방법이다.

화이트박스 기법(구조기반 기법) : 

컴포넌트(단위) 또는 소프트웨어(시스템)의 구조(코드)를 중심으로 테스트 케이스를 도출하는 방법이다.


### 명세기반 기법

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FCWMU3%2FbtqNXcLD6Zg%2FnCcJ3SvbiEnQzbOSsuhgdk%2Fimg.png)


▶ 등가분할(Equivalence Partitioning)

하나의 그룹으로 묶고, 대푯값을 테스트 케이스로 선정

▶ 분류 트리 기법(Classification Tree Method)

트리 구조로 나타냄

▶ 경계값 분석(Boundary Value Analysis)

근처 값을 대입해보면서 테스팅 (경계값이 0이면 -1, 1을 대입해본다는 식)

최소 9개의 테스트 케이스 선정

▶ 상태 전이 테스팅(State Transition Testing)

모든 조합으로 테이블 정의 후 테스트 케이스 설계

▶ 결정 테이블 테스팅(Decision Table Testing)

모든 조합으로 테스트 케이스 생성

▶ 원인-결과 분석(Cause-Effect Graphing)

원인은 내부 입력 상태, 결과는 출력 상태

▶ 조합 테스트 기법(Combinatorial Test Techniques)

케이스의 이상적 개수 계산하고, 최대 커버리지의 최소 개수의 테스트 케이스 제공

▶ 시나리오 테스팅(Scenario Testing)

프로세스 흐름으로 테스트 케이스 설계. 결함 발견에 유용해 인수 테스트 설계에 이용.

▶ 오류 추정(Error Guessing aka Ad-hoc Testing)

결함 상황을 리스트로 열거해보고 테스트 케이스 활용

### 구조기반 기법

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fbp04q2%2FbtqNWFOa75e%2FZuj2HKKMgoLGa2eqTUX4Ck%2Fimg.png)

▶ 구문 테스팅(Statement Testing)

▶ 결정 테스팅(Decision Testing)

▶ 조건 테스팅(Condition Testing)

▶ 데이터 흐름 테스팅(Data Flow Testing)

### SW 테스트 관련 국제표준(ISO/IEC 29119)


***
### 테스트 프로세스 단계

테스트 계획	

테스트 설계	

테스트 실행	

테스트 평가	

### V-Model

![](http://oss.kr/oss/images/swtest/swtest04_1.jpg)

### 테스트의 분류

단위테스트
(Unit Test)	

분리된 기능에 대한 검증으로 단위 테스트 프레임워크를 이용하여 개발자가 테스트

통합 테스트
(Integration Test)
	
컴포넌트간의 상호 작용에 대한 검증으로 테스트 입력 값을 만들어 실행한 후 결과를 확인

시스템 테스트
(System Test)	
전체 시스템 동작에 대한 검증으로 암·복호화 데이터의 처리결과 확인, 데이터의 처리시간을 통해 시스템 속도 측정, 정확한 데이터 처리 확인, 성공률과 실패율 확인

인수 테스트
(Acceptance Test)	

사용자 요구사항 처리에 대한 검증으로 사용자가 요구기능을 입력하고 기능이 정확하게 수행하는지 확인

알파 테스트(사용자가 개발자 환경에서 통제되어 수행)

베타 테스트(개발자 참여x, 여러 사용자들에 의해 수행)

### 통합 테스트
-하향식 통합 테스트(Top-Down)

테스트 드라이버, 스텁이 종속 모듈로 교체됨. 깊이우선/넓이우선 선택

하위 스텁은 실제 컴포넌트들로 하나씩 교체


-상향식 통합 테스트(Bottom-Up)

컴포넌트들을 클러스터로 결합함. 드라이버 사용.

### ISO/IEC 9126 품질 특성 국제표준

-기능성

-신뢰성

-사용성

-효율성

-유지 보수성

-이식성
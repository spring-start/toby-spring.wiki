### 아이템 34. int 상수 대신 열거 타입을 사용하라
- Why
    - 열거 타입은 일정 개수의 상수 값을 정의한 다음, 그 외의 값은 허용하지 않는다
    - `public static final int APPLE = 1` 같은 정수의 문제
        - 타입 안전을 보장할 수 없다
        - 서로 다른 네임스페이스여도 묶을 수 없다 (단순히 접두사 등을 사용)
    - 열거는 클래스다
        - 상수하나 당 인스턴스 하나로 싱글톤
            - [ ] 클래스에서 static class로 생성되어도 싱글톤? 클래스당 하나가 아니고?
            - 타입안정 && 네임공간 별도
        - **열거 타입은 밖에서 접근할 수 있는 생성자를 제공하지 않는다**
- How
    - 여러가지 필드와 메서드를 추가할 수 있다
    - 필드는 `private final`
    - 널리 쓰이면 톱레벨 클래스, 특정 톱레벨에서만 쓰이면 멤버 클래스로 만든다 (static)
    - 상수별로 메서드를 구현할 수도 있다
        ```java
        public enum Operation {
            PLUS {public double apply(double x, double y) {return x+y;}},
            MINUS {public double apply(double x, double y) {return x-y;}};
            
            public abstract double apply(double x, double y);
        }
        ```
    - 열거타입 별로 메서드를 지정하는 것은 코드 중복의 문제가 존재
        - switch 문은 열거값 추가시 같이 추가해야 하기 때문에 안됨
        - enum 안에 enum으로 다시 타입을 추가하여 만든다
        - 전략 열거 타입
    - **상수 집합을 컴파일 타임에 다 알 수 있으면 항상 열거타입을 사용하자**
    - 상수 개수가 영원히 고정일 필요는 없다

### 아이템 36. 비트 필드 대신 EnumSet을 사용하라
- Why
    - 열거값이 단독이 아닌 집합으로 사용되는 경우
    - EnumSet 자체도 내부는 비트 백테로 구현되어 효율적
- How
    - `EnumSet.of(Style.BOLD, Style.ITALIC`
    - Set 인터페이스 구현
    - immutable 하지 않음으로 필요하면 `Collections.unmodifiableSet`으로 감싼다
    - [ ] `Collections`에 있는 메소드들

### 아이템 37. ordinal 인덱싱 대신 EnumMap을 사용하라
- Why
    - 열거타입을 HashSet 등의 키로 사용하고 싶을 때
    - ordinal로 정수값 X => 이미 존재
- How
    - `Map<Plant.LifeCycle, Set<Plant>> plantsByLifeCycle = new EnumMap<>(Plant.LifeCycle.class);

### 아이템 38. 확장할 수 있는 열거 타입이 필요하면 인터페이스를 사용하라
- Why
    - 웬만하면 열거타입을 확장하는 것은 이상한 것
    - 필요한 경우는 연산 코드의 경우
- How
    ```java
    public interface Operation {
        double apply(double x, double y);
    }
    ```

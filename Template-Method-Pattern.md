## Template Method Pattern
- **템플릿 메서드**는 부모 클래스에서 알고리즘의 골격을 정의하지만, 해당 알고리즘의 구조를 변경하지 않고 자식 클래스들이 알고리즘의 특정 단계들을 override 할 수 있도록 하는 행동 디자인 패턴이다.
- 템플릿 기능을 가진 패턴이며, 상위 클래스 쪽에 템플릿이 될 메서드가 정의되어 있고, 그 메서드 정의에 추상 메서드가 사용된다.
- 추상 메서드를 실제로 구현하는 것은 하위 클래스이다. 하위 클래스에서 메서드를 구현하면 구체적인 처리 방식이 정해진다. 다른 하위 클래스에서 구현을 다르게 하면, 처리도 다르게 이루어진다.
- **상위 클래스에서 처리의 뼈대를 결정하고 하위 클래스에서 그 구체적 내용을 결정**한다.
## 예시
|이름|설명|
|---|---|
|AbstractDisply|메서드 display만 구현된 추상 클래스|
|CharDisplay|메서드 open, pring, close를 구현하는 클래스|
|StringDisplay|메서드 open, pring, close를 구현하는 클래스|
|Main|동작 테스트용 클래스|
- display 메서드가 template method이다.

- **AbstractDisplay**
```
package templateMethod;

public abstract class AbstractDisplay {
    // open, print, close는 하위 클래스에 구현을 맡기는 추상 메서드
    public abstract void open();
    public abstract void print();
    public abstract void close();

    // template method
    public final void display() {
        open();
        for (int i = 0; i < 5; i++) {
            print();
        }
        close();
    }
}
```
- **CharDisplay**
```
package templateMethod;

public class CharDisplay extends AbstractDisplay {
    private char ch; // 표시해야 하는 문자

    // 생성자
    public CharDisplay(char ch) {
        this.ch = ch;
    }

    @Override
    public void open() {
        System.out.print("<<");
    }

    @Override
    public void print() {
        System.out.print(ch);
    }

    @Override
    public void close() {
        System.out.println(">>");
    }
}
```

- **StringDisplay**
```
package templateMethod;

public class StringDisplay extends AbstractDisplay {
    private String string; // 표시해야 하는 문자열
    private int width; // 문자열의 길이

    public StringDisplay(String string) {
        this.string = string;
        this.width = string.length();
    }

    @Override
    public void open() {
        printLine();
    }

    @Override
    public void print() {
        System.out.println("|" + string + "|");
    }

    @Override
    public void close() {
        printLine();
    }

    private void printLine() {
        System.out.print("+");
        for (int i = 0; i < width; i++) {
            System.out.print("-");
        }
        System.out.println("+");
    }
}
```

- **Main**
```
package templateMethod;

public class Main {
    public static void main(String[] args) {
        AbstractDisplay d1 = new CharDisplay('H');
        AbstractDisplay d2 = new StringDisplay("Hello, world.");
        d1.display();
        d2.display();
    }
}
```
## 장단점

### 장점
- **로직을 공통화할 수 있다**
  - 상위 클래스의 템플릿 메서드에 알고리즘이 기술되어 있으므로, 하위 클래스 쪽에는 알고리즘을 일일이 기술할 필요가 없다.
- **하위 클래스를 상위 클래스와 동일시한다**
  - 예제에서 CharDisplay의 인스턴스와 StringDisplay의 인스턴스 모두 AbstractDisplay형 변수에 대입해서 display 메서드를 호출하고 있다.
  - 상위 클래스형 변수가 있고 그 변수에 하위 클래스 인스턴스가 대입된다고 가정했을 때, instanceof 등으로 하위 클래스의 종류를 특정하지 않아도 프로그램이 동작하게 만드는것이 좋다.
  - 상위 클래스형 변수에 하위 클래스의 인스턴스 중 어느 것을 대입해도 제대로 동작할 수 있게 하는 원칙을 **"The Liskov Substitution Principle(LSP)"** 이라고 한다.
- 중복 코드를 부모 클래스로 가져올 수 있다.

### 단점
- 일부 클라이언트들은 알고리즘의 제공된 골격에 의해 제한될 수 있다.
- 자식 클래스를 통해 디폴트 단계 구현을 억제하여 리스코프 치환 원칙을 위반할 수 있다.
- 템플릿 메서드들은 단계들이 많을수록 유지가 더 어려운 경향이 있다.

## 다른 패턴과의 관계
- **템플릿 메서드는** 상속을 기반으로 한다. 이 메서드는 자식 클래스들에서 알고리즘의 부분들을 확장하여 변경할 수 있도록 한다.
  - 템플릿 메서드는 클래스 수준에서 작동하므로 정적이다.
- **전략** 패턴은 합성을 기반으로 한다. 객체 행동의 일부분들을 이러한 행동에 해당하는 다양한 전략들을 제공하여 변경할 수 있다.
  - 전략패턴은 객체 수준에서 작동하므로 런타임에 행동들을 전환할 수 있다.

- 참고자료
  - [디자인패턴에뛰어들다](https://refactoring.guru/ko/design-patterns/book)
  - Java 언어로 배우는 디자인 패턴 입문

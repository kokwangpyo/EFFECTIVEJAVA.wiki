# 3장 모든 객체의 공통 메서드 (10-14)

Object는 객체를 만들 수 있는 **구체 클래스**지만 기본적으로는 **상속해서 사용하도록 설계**되었다. Object에서 **final이 아닌 메서드**(equals, hashCode, toString, clone, finalize)는 모두 **재정의(overriding)를 염두**에 두고 설계된 것이라 재정의 시 지켜야 하는 **일반 규약이 (general contracts) 명확히 정의되어 있다.** 그래서 **Object를 상속하는 클래스,** **즉** **모든 클래스**는 이 메서드들을 일반 규약에 맞게 재정의해야 한다. 메서드를 잘못 구현하면 대상 클래스가 이 규약을 준수한다고 가정하는 클래스(**HashMap과 HashSet 등**)를 오동작하게 만들 수 있다. 

이번 장에서는 final이 아닌 Object 메서드들을 언제 어떻게 재정의해야 하는지를 다룬다.

# 아이템 10: equals는 일반 규약을 지켜 재정의하라.

### 다음 중 하나에 해당한다면 equals를 재정의하지 않는 것이 최선이다.

- 각 인스턴스가 본질적으로 고유하다. 예를들어, [Thread](https://stackoverflow.com/questions/26382093/questions-from-effective-java-bookjoshua-bloch)
- 인스턴스의 '논리적 동치성(logical equality)’을 검사할 일이 없다. 예를들어, Pattern. 
```java
public class RegexExample {
	public static void main(String[] args)  {
    
            String pattern = "^[0-9]*$"; //숫자만
            String val = "123456789"; //대상문자열
        
            boolean regex = Pattern.matches(pattern, val);
            System.out.println(regex);
    }
}
```
- 상위 클래스에서 재정의한 equals가 하위 클래스에도 딱 들어맞는다. List, Set, Map - AbstractList, AbstractSet, AbstractMap의 equals 상속받아 사용한다.
- 클래스가 private이거나 package-private이고 equals 메서드를 호출할 일이 없다. 

### 재정의를 해야 될때는 언제일까?

객체 식별성이 아니라 (object identity 두 객체가 물리적으로 같은가) 논리적 동치성을 확인해야 하는데, 상위 클래스의equals가 논리적 동치성을 비교하도록 재정의되지 않았을 때다. 주로 값클래스들이 (Integer, String) 해당된다. 객체가 같은 지가 아니라 값이 같은지가 궁금할 것이다. 논리적 동치성을 판단하도록 재정의하면, 인스턴스 값을 비교도 할 뿐만 아니라 Map의 키와 Set의 원소로 쓸 수 있다.


## equals 메서드 재정의시 지켜야할 규약 

- 반사성 reflexibility
- 대칭성 symmetry
- 추이성 transitivity
- 일관성 consistency
- null-아님 

```java
x.equals(x)
x.equals(y) y.equals(x)
x.equals(y) y.equals(z) x.equals(z) 
x.equals(y) 반복호출
x.equals(null)
```

세상에 홀로 존해하는 클래스는 없다. 한 클래스의 인스턴스는 다른 곳으로 빈번히 전달된다. 그리고 컬렉션 클래스들을 포함해 수많은 클래스는 **전달받은 객체가 equals 규약을 지킨다고 가정하고 동작**한다.

동치관계를 만족시키기 위한 다섯 요건을 하나씩 살펴보자. 
> 동치관계 = 집합을 서로같은원소들로 이뤄진 부분집합(**동치류, equivalence class**)으로 나누는 연산. equals 메서드가 쓸모 있으려면 모든 원소가 **같은 동치류에 속한 어떤 원소와도 서로 교환할 수 있어야 한다.** 

```java
// 동치 비교(equivalence) vs 동일성 비교(identity)
Member member1 = new Member("김유철", "강남");
Member member2 = new Member("김유철", "강남");

System.out.println(member1 == member2); //false
System.out.println(member1.equals(member2); //true

//Member member1 = new Member("김유철", "강남");
//Member member2 = member1;

//System.out.println(member1 == member2); //true
//System.out.println(member1.equals(member2)); //true

------------------------------------------------------------
public class Member {
    private String name;
    private String address;

    public Member(String name, String address) {
        this.name = name;
        this.address = address;
    }
}
------------------------------------------------------------
Member member1 = new Member("김유철","강남");
Member member2 = new Member("김유철","강남");

//1 reflexibility
System.out.println(member1.equals(member1)); 

//2 symmetry
System.out.println(member1.equals(member2));
System.out.println(member2.equals(member1));

//3 transitivity
Member member3 = new Member("김유철","강남");
System.out.println(member1.equals(member2));
System.out.println(member2.equals(member3));
System.out.println(member1.equals(member3));

//4 consistency
System.out.println(member1.equals(member3));
System.out.println(member1.equals(member3));
System.out.println(member1.equals(member3));
```

### 반사성 reflexibility
이 요건은 일부러 어기는 경우가 아니라면 만족시키지 못하기 더 어렵다.

### 대칭성 symmetry

위배 사례를 보자.

```java
public final class CaseInsensitiveString {
    private final String s;

    public CaseInsensitiveString(String s) {
        this.s = Objects.requireNonNull(s);
    }

    //1 
    @Override public boolean equals(Object o) {
        if (o instanceof CaseInsensitiveString)
            return s.equalsIgnoreCase(
                    ((CaseInsensitiveString) o).s);
        if (o instanceof String) 
            return s.equalsIgnoreCase((String) o);
        return false;
    }
    
    public static void main(String[] args) {
        CaseInsensitiveString cis = new CaseInsensitiveString("Polish"); //대
        String s = "polish"; //소

        System.out.println(cis.equals(s)); //true
        System.out.println(s.equals(cis)); //false

    }
}
------------------------------------------------------
public final class CaseInsensitiveString {
    private final String s;

    public CaseInsensitiveString(String s) {
        this.s = Objects.requireNonNull(s);
    }

    //2 CaseInsensitiveString가 String과 비교를 가능하게 하겠다는 꿈을 버리자.
    @Override
    public boolean equals(Object o) {
        return o instanceof CaseInsensitiveString &&
            ((CaseInsensitiveString) o).s.equalsIgnoreCase(s);
    }

    public static void main(String[] args) {
        CaseInsensitiveString cis = new CaseInsensitiveString("Polish"); //대
        String s = "polish"; //소

        System.out.println(s.equals(cis));
        System.out.println(cis.equals(s));
    }
}

```

### 추이성 transitivity

Color enum 생성 -> Point 부모 -> ColorPoint 자식

```java
public enum Color {
    RED, GREEN, BLACK
}

//1 대칭성부터 위배
public class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public boolean equals(Object o) { 
        if (!(o instanceof Point)) return false; //상속관계에서 instanceof 비교 사용
        Point point = (Point) o;
        return x == point.x && y == point.y;
    }
}

public class ColorPoint extends Point {
    private final Color color;

    public ColorPoint(int x, int y, Color color) {
        super(x, y);
        this.color = color;
    }

    @Override public boolean equals(Object o) {
        if (!(o instanceof ColorPoint))
            return false;
        return super.equals(o) && ((ColorPoint) o).color == color;
    }

    public static void main(String[] args) {
        Point point = new Point(1, 2);
        Point colorPoint = new ColorPoint(1, 2, Color.RED);

        System.out.println(point.equals(colorPoint)); //true
        System.out.println(colorPoint.equals(point)); //false
    }
}
---------------------------------------------------------
//2 대칭성은 맞지만, 추이성 위배
public class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public boolean equals(Object o) { 
        if (!(o instanceof Point)) return false; //상속관계에서 instanceof 비교 사용
        Point point = (Point) o;
        return x == point.x && y == point.y;
    }
}

public class ColorPoint extends Point {
    private final Color color;

    public ColorPoint(int x, int y, Color color) {
        super(x, y);
        this.color = color;
    }

    @Override public boolean equals(Object o) {
        if (!(o instanceof Point))
            return false;

        if (!(o instanceof ColorPoint)) 
            return o.equals(this); // 대칭성 만족
        
        return super.equals(o) && ((ColorPoint) o).color == color;
    }

    public static void main(String[] args) {
        Point point = new Point(1, 2);
        Point colorPoint1 = new ColorPoint(1, 2, Color.GREEN);
        Point colorPoint2 = new ColorPoint(1, 2, Color.RED);

        System.out.println(point.equals(colorPoint1)); //true
        System.out.println(point.equals(colorPoint2)); //true
        System.out.println(colorPoint1.equals(colorPoint2)); //false
        //추이성 위배
    }
}
```

또다른 하위클래스 있을시, 재귀 위험도 있을 수 있다.

```java
public class SmellPoint extends Point{
    private final String name;

    public SmellPoint(int x, int y, String name) {
        super(x, y);
        this.name = name;
    }

    @Override public boolean equals(Object o) {
        if(!(o instanceof Point))
            return false;

        if (!(o instanceof SmellPoint))
            return o.equals(this);
        return super.equals(o) && ((SmellPoint) o).name.equals(name);
    }
}

public static void main(String[] args) {
    Point point = new Point(1, 2);
    Point colorPoint = new ColorPoint(1, 2, Color.GREEN);
    Point smellPoint = new SmellPoint(1,2,"Larry");

    System.out.println(point.equals(colorPoint)); //true
    System.out.println(point.equals(smellPoint)); //true
    System.out.println(colorPoint.equals(smellPoint)); //무한재귀 StackOverflowError
}
```

##### 해결 방법은 무엇일까?

구체 클래스를 확장해 새로운 값을 추가하면서 equals 규약을 만족시킬 방법은 존재하지 않는다. 객체 지향적 추상화의 이점을 포기하지 않는 한은 말이다. 이 말은 얼핏, equals 안의 instanceof 검사를 getClass 검사로 바꾸면 규약도 지키고 값도 추가하면서 구체 클래스를 상속할 수 있다는 뜻으로 들린다. (아래) 

```java
@Override public boolean equals(Object o) {
    if (o == null || o.getClass() != getClass())
        return false;
    Point p = (Point) o;
    return p.x == x && p.y == y;
}
```

하지만 실제 활용할 수는 없다. 예를 들기 위해, 주어진 점이 (반지름이 1인) 단위 원 안에 있는지를 판별하는 메서드가 필요하다고 해보자.

리스코프 치환 원칙에 따르면, Point의 하위 클래스는 정의상 여전히 Point이므로 어디서든 Point로써 활용될 수 있어야 한다. 그러나  CounterPoint의 인스턴스를 onUnitCircle 메서드에 넘기면 어떻게 될까? false반환.

Set을 포함하여 대부분의 컬렉션은 contains 작업에 equals 메서드를 이용하는데, CounterPoint의 인스턴스는 어떤 Point와도 같을 수 없기 때문이다.

```java
// Initialize unitCircle to contain all Points on the unit circle
// CounterPointTest 클래스
public class CounterPointTest {
    private static final Set<Point> unitCircle =
            Set.of(new Point(1,0),new Point(0,1),new Point(-1,0),new Point(0,-1));

    public static boolean onUnitCircle(Point p){
        return unitCircle.contains(p);
    }
    
    public static void main(String[] args) {
        CounterPoint counterPoint = new CounterPoint(1,0);
        System.out.println(onUnitCircle(counterPoint)); //false
        //Set을 포함하여 대부분의 컬렉션은 contains 작업에 equals 메서드를 이용하는데,
        // CounterPoint의 인스턴스는 어떤 Point와도 같을 수 없기 때문이다.
    }
}
---------------------------------------------------------------------
public class CounterPoint extends Point {
    private static final AtomicInteger counter =
            new AtomicInteger();
    public CounterPoint(int x, int y) {
        super(x, y);
        counter.incrementAndGet();
    }
    public static int numberCreated() { return counter.get(); }
}
```

구체 클래스의 하위 클래스에서 값을 추가할 방법은 없지만 괜찮은 우회 방법이 하나 있다. 합성.

```java
// equals 규약 위배 없이 합성 사용

public class ColorPoint {
    private final Point point;
    private final Color color;

    public ColorPoint(int x, int y, Color color) {
        point = new Point(x, y);
        this.color = Objects.requireNonNull(color);
    }

    public Point asPoint() {
        return point;
    }

    @Override public boolean equals(Object o) {
        if (!(o instanceof ColorPoint))
            return false;
        ColorPoint cp = (ColorPoint) o;
        return cp.point.equals(point) && cp.color.equals(color);
    }

    @Override public int hashCode() {
        return 31 * point.hashCode() + color.hashCode();
    }

    public static void main(String[] args) {
        Point point = new Point(1, 2);
        ColorPoint colorPoint1 = new ColorPoint(1, 2, Color.GREEN);
        ColorPoint colorPoint2 = new ColorPoint(1, 2, Color.RED);

        System.out.println(point.equals(colorPoint1)); //true
        System.out.println(point.equals(colorPoint2)); //true
        System.out.println(colorPoint2.equals(colorPoint1)); //true
    }
}
```

자바 라이브러리에도 구체 클래스를 확장해 값을 추가한 클래스가 종종 있다. Timestamp는 Date를 확장한 후 nanoseconds 필드를 추가했다. 그 결과로 Timestamp의 equals는 대칭성을 위배하며, Date 객체와 한 컬렉션에 넣거나 서로 섞어 사용하면 엉뚱하게 동작할 수 있다. Timestamp를 이렇게 설계한 것은 실수니 절대 따라 해서는 안된다.
```java
Timestamp stamp = new Timestamp(System.currentTimeMillis());
Date date = new Date(stamp.getTime());
System.out.println(stamp.equals(date));
System.out.println(date.equals(stamp));
```

### 일관성 consistency
두 객체가 같다면 (어느 하나 혹은 두 객체 모두가 수정되지 않는 한) 앞으로도 영원히 같아야 한다는 뜻이다.

클래스가 불변이든 가변이든 equals의 판단에 신뢰할 수 없는 **자원이 끼어들게 해서는 안 된다.** 이 제약을 어기면 일관성 조건을 만족시키기가 아주 어렵다. 예컨대 java.net.URL의 equlas는 URL과 IP 주소를 이용해 비교한다

URL을 저렇게 만든건 실수였으니 절대 따라 해서는 안 된다. 이런 문제를 피하려면 equals는 항시 메모리에 존재하는 객체만을 사용한 결정적(deterministic) 계산만 수행해야 한다.
```java
URL url1 = new URL("www.naver.com");
URL url2 = new URL("www.naver.com");
url1.equals(url2) //true

//중간로직


url2 = new URL("www.naver.com");
url1.equals(url2) //false


url1.equals(url2) 
```

### null-아님 

모든 객체가 null과 같지 않아야 한다는 뜻이다.

```java
// 명시적 널 검사 - 필요없다!
@Override public boolean equals(Object o) {
    if (o == null)
        return false;
    ...
}

// 묵시적 널 검사 - 이게 낫다.
@Override public boolean equals(Object o) {
    if (!(o instanceof MyType)) // 널이면 false 반환
        return false;
    MyType mt = (MyType) o;
    ...
}
```

**지금까지의 내용을 종합해서 equals 메서드 구현**

1. == 연산자를 사용해 입력이 자기 자신의 참조인지 확인한다.
2. instanceof 연산자로 입력이 올바른 타입인지 확인한다.
3. 입력을 올바른 타입으로 형변환한다. 
4. 입력 객체와 자기 자신의 대응되는 '핵심 '필드들이 모두 일치하는지 하나씩 검사한다.

```java
public final class PhoneNumber {
    private final short areaCode, prefix, lineNum;
    public PhoneNumber(int areaCode, int prefix, int lineNum) {
        this.areaCode = rangeCheck(areaCode, 999, "area code");
        this.prefix = rangeCheck(prefix, 999, "prefix");
        this.lineNum = rangeCheck(lineNum, 9999, "line num");
    }
    private static short rangeCheck(int val, int max, String arg) {
        if (val < 0 || val > max)
            throw new IllegalArgumentException(arg + ": " + val);
        return (short) val;
    }
    @Override public boolean equals(Object o) {
        if (o == this) // 1 자기 자신의 참조인지 확인
            return true;
        if (!(o instanceof PhoneNumber)) // 2 올바른 타입인지 확인
            return false;
        PhoneNumber pn = (PhoneNumber)o; // 3 올바른 타입으로 형변환, instanceof가 성공했으면 이것은 100퍼센트!
        return pn.lineNum == lineNum && pn.prefix == prefix
            && pn.areaCode == areaCode; // 4 핵심 필드들이 일치하는지 검사
    }
    ... // Remainder omitted
}


```
https://kotlinlang.org/docs/operator-overloading.html

코틀린에서는 언어 기능이 어떤 타입(클래스)과 연관되기 보다는 특정 함수 이름과 연관된다.
예를 들어 어떤 클래스 안에 plus라는 이름의 특별한 메소드를 정의하면 그 클래스의 인스턴스에 대해 + 연산자를 사용할 수 있다.

이런 식으로 어떤 언어 기능과 미리 정해진 이름의 함수를 연결해주는 기법을 코틀린에서는 관례(convention) 이라고 부른다.

언어 기능을 타입에 의존하는 자바와 달리 코틀린은 (함수 이름을 통한) 관례에 의존한다.
이러한 관례를 채택한 이유는 기존 자바 클래스를 코틀린 언어에 적용하기 위함이다.

기존 자바 클래스가 구현하는 인터페이스는 이미 고정돼 있고 코틀린 쪽에서 자바 클래스가 새로운 인터페이스를 구현하게 만들 수 없다.
반면 확장 함수를 사용하면 기존 클래스에 새로운 메소드를 추가할 수 있다.
따라서 기존 자바 클래스에 대해 확장 함수를 구현하면서 관례에 따라 이름을 붙이면 기존 자바 코드를 바꾸지 않아도 새로운 기능을 쉽게 부여할 수 있따.

예시, 화면상 점을 표현하는 Point 클래스를 예제로 사용한다.

```kt
data class Point(val x: Int, val y: Int)
```

## 7.1 산술 연산자 오버로딩
### 7.1.1 이항 산술 연산 오버로딩
#### 연산자 오버로딩 선언
* 연산자 오버로딩하는 함수 앞에는 `operator` 키워드가 필요하다.
* `operator` 키워드를 붙임으로써 어떤 함수 관례를 따르는 함수인지 선언할 수 있다.
  * 만약 존재하지 않는 관례의 `operator` 라면 `operator modifier is required...`

#### 오버로딩 가능한 이항 산술 연산자

| 표현식 | 함수 이름 |
| --- | --- |
| a + b | a.plus(b) |
| a - b | a.minus(b) | 
| a * b | a.times(b) | 
| a / b | a.div(b) | 
| a % b | a.rem(b)<br>`mod` = modulus<br>`rem` = remainder |

* 예시
```kt
operator fun Point.plus(other: Point) : Point {
    return Point(x + other.x, y + other.y)
}

fun main() {
    val p1 = Point(10, 20)
    val p2 = Point(30, 40)
    println(p1 + p2) // point(x=40, y=60)
}

// output : Point(x=40, y=60)
```

* 연산자 우선수위는 표준 숫자 타입에 대한 연산자 우선순위와 같다

#### 피연산자의 타입이 다른 연산자 정의
```kt
// double type 이항 연산자 times 함수 정의 추가
operator fun Point.times(scale: Double): Point {
    return Point((x * scale).toInt(), (y * scale).toInt())
}

fun main() {
    val p = Point(10, 20)
    println(p * 1.5)
    
}

// output : Point(x=15, y=30)
```

#### 결과타입이 피연산자 타입과 다른 연산자 정의
```kt
// char * int > string 타입으로 결과 반환
operator fun Char.times(count: Int): String {
    return toString().repeat(count)
}

fun main() {
    println('a' * 3)
}

// output : aaa
```

### 7.1.2 복합 대입 연산자 오버로딩
* plus 와 같은 `+` 연산자를 오버로딩 하면 코틀린은 그와 관련 있는 연산자인 `+=` 도 자동으로 함께 지원한다.
* +=, -= 등의 연산자는 `복합 대입(compound assignment) 연산자`라 불린다.
```kt
fun main () {
    var point = Point(1, 2)
    point += Point(3, 4)
    println(point)
}

// output : Point(x=4, y=6)
```

#### 오버로딩 가능한 복합 대입 연산자

| 표현식 | 함수 이름 |
| --- | --- |
| a += b | a.plusAssign(b) |
| a -= b | a.miusAssign(b) |
| a *= b | a.timesAssign(b) |
| a /= b | a.divAssign(b) | 
| a %= b | a.remAssign(b) | 

* 정의 및 사용 예시
```kt
// kotlin.collections 에 이미 선언되어 있음 
operator fun <T> MutableCollection<T>.plusAssign(element: T) {
    this.add(element)
}

fun main () {
    val numbers = ArrayList<Int>()
    numbers += 42
    println(numbers[0])
}

// output : 42
```

* 설계 의견
  * plus 와 plusAssign 양쪽으로 컴파일 할 수 있다 (컴파일 될 수 있다)
  * 어떤 클래스가 이 두 함수를 모두 정의하고 둘 다 +=에 사용 가능한 경우 컴파일러는 오류를 보고한다.
  * 일반적으로 새로운 클래스를 일관성 있게 설계하는게 좋으며, plus 와 plusAssign 연산을 동시에 정의하지 않도록 설계한다.
```kt
a += b
-> complie 1) a = a.plus(b)
-> complie 2) a.plusAssign(b)
```

### 7.1.3 단항 연산자 오버로딩
* 단항(unary) 도 이항(binary) 연산와 마찬가지로 확장 함수를 선언하여 정의한다.

#### 오버로딩 가능한 단항 산술 연산자

| 표현식 | 함수 이름 |
| --- | --- |
| +a | a.unaryPlus() |
| -a | a.unaryMinus() |
| !a | a.not() |
| ++a, a++ | a.inc() | 
| a--, --a | a.dec() |

* unaryMinus
```kt
operator fun Point.unaryMinus() : Point {
    return Point(-x, -y)
}

fun main() {
    val p = Point(10, 20)
    println(-p)
}

// output : Point(x=-10, y=-20)
```

* 전위/후위 증가/감소 연산자는 java 와 같은 연산자 우선순위로 값을 변경/반환한다

```kt
operator fun BigDecimal.inc() = this + BigDecimal.ONE

fun main() {
    var bigNumber = BigDecimal.ZERO
    println(bigNumber++) // 후위 증가 연산자 : 0
    println(++bigNumber) // 전위 증가 연산자 : 2
}


// output : 0
// output : 2
```
* 기타 사례 enum 에서의 !(not) 연산자 표현

```kt
enum class Color {
    BLACK, RED, CYAN, WHITE;

    operator fun not() = when (this) {
        BLACK -> WHITE
        RED -> CYAN
        CYAN -> RED
        WHITE -> BLACK
    }
}

fun main() {
    println(!Color.BLACK)
    println(!Color.RED)
}

// output : WHITE
// output : READ
```

## 7.2 비교 연산자 오버로딩
* 산술 연산자와 마찬가지로 원시 타입 뿐만 아니라 모든 객체에 대해 비교 연산을 수행할 수 있다.
* equals 나 compareTo 를 호출해야 하는 자바와 달리, 코틀린에서는 `==` 비교 연산자를 직접 사용할 수 있어 코드 비교가 간결하며 이해하기 쉽다.

### 7.2.1 동등성 연산자 : equals




* `==` 연산자 호출은 equlas 메소드로 컴파일 되며, `!=` 또한 equals 의 역으로 컴파일된다.
* 또한, 인자가 널인지 검사하므로 다른 연산과 달리 `널이 될 수 있는 값에도 적용 가능`하다.
* compile 예시 : null 검사로 컴파일 된다.

#### 오버라이드 가능한 동등성 연산자

| 표현식 | 함수 이름 |
| --- | --- |
| a == b | 	a?.equals(b) ?: (b === null) |
| a != b | !(a?.equals(b) ?: (b === null)) |

* equlas) 예시

```kt
data class Point(val x: Int, val y: Int) {

    override fun equals(obj: Any?): Boolean {
        if (obj === this) return true // this 와 같은 객체 인지 검사 (주의, 식별자 비교 identity equlas ===)
        if (obj !is Point) return false // 파라미터 타입 검사
        return obj.x == x && obj.y == y
    }
}

fun main() {
    println(!Color.BLACK)
    println(!Color.RED)

    println(Point(10, 20) == Point(10, 20)) // true
    println(Point(10, 20) != Point(5, 5)) // true
    println(null == Point(1, 2)) // false
}
```

### 7.2.2 순서 연산자 : compareTo
* 자바 정렬이나 최대/최소값 비교 알고리즘을 사용할때, `Comparable` 인터페이스를 구현해야 한다.
* `Comparable#compareTo` 메소드는 한 객체와 다른 객체의 크기를 비교해 정수로 반환한다.
* 코틀린도 `Comparable` 인터페이스를 지원하며, 인터페이스 안에 `compareTo` 메소드를 호출하는 순서 연산자로 호출하는 관례로 제공한다.

#### 오버로드 가능한 순서 연산자
| 표현식 | 함수 이름 |
| --- | --- |
| a > b | a.compareTo(b) > 0 |
| a < b | a.compareTo(b) < 0 |
| a >= b | a.compareTo(b) >= 0  |
| a <= b | a.compareTo(b) <= 0 |


* compareTo) 예시
```kt
data class Person (val lastName: String, val firstName: String) : Comparable<Person> {
    override fun compareTo(other: Person): Int {
        return compareValuesBy(this, other, Person::lastName, Person::firstName)
    }
}

fun main () {
    val p1 = Person("강", "호동")
    val p2 = Person("유", "재석")
    println(p1 < p2) // 강 < 유 유니코드 문자 코드표의 값이 유가 더 큼
}

// output : true
```

## 7.3 컬렉션과 범위에 대해 쓸 수 있는 관례
* 컬렉션을 다룰 때 가장 많이 쓰는 연산은 인덱스를 사용해 원소를 읽거나 쓰는 연산과 컬렉션에 속해 있는 값을 검사하는 연산이다.
* 이러한 연산들을 표현식으로 나타낼 수 있다.


### 7.3.1 인덱스로 원소에 접근: get과 set
* 코틀린에서 맵의 원소에 접근할 떄나 자바에서 배열 원소에 접근할 때 모두 각괄호(`[]`)를 사용하는 것을 보았다.
```kt
mutableMap[key] = newValue
```

#### 오버로드 가능한 인덱스 연산자

| 표현식 | 함수 이름 |
| --- | --- |
| a[i] | a.get(i) |
| a[i, j] | a.get(i, j) |
| a[i_1, ..., i_n] | a.get(i_1, ..., i_n) |
| a[i] = b | a.set(i, b) |
| a[i, j] = b | a.set(i, j, b) |
| a[i_1, ..., i_n] = b | a.set(i_1, ..., i_n, b) |

* get) 예시

```kt
operator fun Point.get(index: Int): Int {
    return when(index) {
        0 -> x
        1 -> y
        else -> throw IndexOutOfBoundsException("Invalid coordinate $index")
    }
}

fun main() {
    val p = Point(10, 20)
    println(p[1])
}
// output : 20
```

* get 메소드의 파라미터로 Int 가 아닌 타입도 사용할 수 있다.
  * 맵 인덱스 연산의 경우 get의 파라미터 타입은 맵의 키 타입과 같은 임의의 타입이 된다.
  * 또한 여러 파라미터를 사용하는 get을 정의할 수도 있다. 
  * 예를 들어 2차원 행렬이나 배열을 표현하는 클래스에 `operator fun get(rowIdx: Int, colIdx: Int)`를 정의하면, `matrix[row, col]` 로 호출할 수 있다.

* set 예시)

```kt
data class MutablePoint(var x: Int, var y: Int) {
    operator fun set(index: Int, value: Int) {
        when(index) {
            0 -> x = value
            1 -> y = value
            else -> throw IndexOutOfBoundsException("Index coordinate $index")
        }
    }
}

fun main() {
    val p = MutablePoint(10, 20)
    p[1] = 42
    println(p)
}

// output : MutablePoint(x=10, y=42)
```

### 7.3.2 in 관례
* 컬렉션이 지원하는 다른 연산자로 `in` 이 있다.
* `in`은 객체가 컬렉션에 들어있는지 검사(membership test)한다. 
* `in` 연산자와 대응하는 함수는 `contains`다.

#### 오버로드 가능한 in 연산자

| 표현식 | 함수 이름 |
| --- | --- |
| a in b | b.contains(a) |
| a !in b | !b.contains(a) |

* in 예시)
```kt
data class Rectangle(val upperLeft: Point, val lowerRight: Point) {
    operator fun contains(p: Point): Boolean {
        return p.x in upperLeft.x until lowerRight.x && // left.x <= x < right.x 
                p.y in upperLeft.y until lowerRight.y  // left.y <= y < right.y
    }
}

fun main() {
    val rectangle = Rectangle(Point(0, 0), Point(50, 50))
    println(Point(10, 20) in rectangle) // true
    println(Point(5, 60) in rectangle)  // false
}

// output : true
// output : false
```

### 7.3.3 rangeTo 관례
* 범위를 만들려면 `..` 표현식을 사용해야 한다.
* e.g) 1..10 은 1부터 10까지 모든 수가 들어있는 범위를 나타낸다.

#### 오버로드 가능한 범위 연산자
| 표현식 | 함수 이름 |
| --- | --- |
| a..b | a.rangeTo(b) |

* rangeTo 함수는 범위를 반환한다. 이 연산자는 어떠한 클래스에나 정의할 수 있다.
* 그러나 어떤 클래스가 `Comparable` 인터페이스를 구현하면 `rangeTo`를 정의할 필요가 없다.
* 코틀린 표준 라이브러리에는 모든 Comparable 객체에 대한 적용 가능한 rangeTo 함수가 들어가 있다.
```kt
operator fun <T: Comparable<T>> T.rangeTo(that: T): ClosedRange<T>
```

* rangeTo 예시)
```kt
fun main() {
    val now = LocalDate.now()
    val vacation = now..now.plusDays(30)
    println(now.plusWeeks(1) in vacation)
}

// output : true
```

* 범위 연산자 유의사항) 범위 연산자는 우선순위가 낮아 괄호로 둘러싸야 한다.
```kt
fun main() {
    val n = 9
    println(0..n + 1) // 0..10 과 같다. 즉, n + 1 이 범위 연산자 `..` 보다 우선순위가 높다.
    // 오류 0..n.forEach {} 와 같은 식은 컴파일 할 수 없다, 범위 연산자는 우선 순위가 낮아 괄호로 둘러 싸야 한다.
    (0..n).forEach {print(it) }
}

// output : 0..10
// output : 0123456789
```

#### 7.3.4 for 루프를 위한 iterator 관례
* for 루프는 범위 검사와 같은 `in` 연산자를 사용하지만 이 경우 `in` 의 의미는 다르다.
* `for (x in list) { }` 와 같은 문장은 `list.iterator()`를 호출해서 이터레이터를 얻은 다음, 자바와 마찬가지로 그 이터레이터에 대한 `hasNext` 와 `next` 호출을 반복하는 식으로 변환된다.
  * 즉, 앞선 표현식에서의 `rangeTo` 와 for 루프에서의 `list.iterator` 는 서로 다른 메소드의 구현이다.
* 코틀린에서는 이 또한 관례이므로 확장 함수로 정의할 수 있다.
* iterator 예시)

```kt
operator fun ClosedRange<LocalDate>.iterator(): Iterator<LocalDate> = object: Iterator<LocalDate> {
    var current = start
    override fun hasNext() = current <= endInclusive
    override fun next() = current.apply {
        current = plusWeeks(1) // 현재 날짜를 1주일 단위로 변경 한다.
    }
}

fun main() {
    val newYear = LocalDate.ofYearDay(2023, 1)      // 2023-01-01
    val daysOff = newYear.minusDays(31)..newYear    // 2022-12-01..2023-01-01
    for (dayOff in daysOff) { println(dayOff) }
}

// output
// 2022-12-01
// 2022-12-08
// 2022-12-15
// 2022-12-22
// 2022-12-29
```

## 7.4 구조 분해 선언과 component 함수
* 구조 분해 선언 (destructuring declaration) 를 사용하면 복합적인 값을 분해해서 여러 다른 변수를 한꺼번에 초기화 할 수 있다.
* 구조 분해 선언 예시)
```kt
fun main() {
    val p = Point(10, 20)
    val (x, y) = p
    println(x) // 10
    println(y) // 20
}
```

* 구조 분해 선언은 일반 변수 선언과 비슷해 보인다.
* `= (assignment)` 좌변에 `여러 변수`를 괄호로 묶었다는 점이 다르다.
* 내부에서 구조 분해 선언은 다시 관례를 사용한다.
* 구조 분해 선언의 각 변수를 초기화하기 위해 `componentN`이라는 함수를 호출한다.
* 여기서 N은 구조 분해 선언에 있는 변수 위치에 따라 붙는 번호다.
* 앞선 예시 complie)

```kt
// val (a, b) = p
val a = p.component1()
val b = p.component2()
```

* 중요) `data 클래스`의 주 생성자에 들어있는 프로퍼티에  대해서는 컴파일러가 자동으로 `componentN` 함수를 만들어 준다.
* 일반 클래스 타입 함수의 경우, 아래와 같이 구현 할 수 있다.

```kt
class PointEx(val x: Int, val y: Int) {
    operator fun component1() = x
    operator fun component2() = y
}

fun main() {
    val p = PointEx(10, 20)
    val (x, y) = p
    println(x) // 10
    println(y) // 20
}

// output : 10
// output : 20
```

* 구조 분해 선언은 함수에서 여러 값을 반환할때 유용
* 구조 분해 선언을 통함 여러 값 반환하기 예시)

```kt
data class NameComponents(val name: String, val extension: String) // 값을 저장하기 위한 데이터 클래스

fun splitFilename(fullName: String): NameComponents {
    val result = fullName.split('.', limit = 2)
    return NameComponents(result[0], result[1]) // 함수에서 데이터 클래스의 인스턴스를 반환
    
    // others : 컬렉션에 대한 구조 분해 선언 사용하기
    // val (name, extension) = fullName.split('.', limit = 2)
    // return NameComponents(name, extension)
}

fun main() {
    val (name, ext) = splitFilename("example.kt") // 구조 분해 선언 구문을 사용해 데이터 클래스를 푼다.
    println(name)   // example
    println(ext)    // kt
}

// output : example
// output : kt
```

* 코틀린 표준 라이브러리에서는 `맨 앞의 다섯 원소`에 대한 componentN을 제공한다.
* 표준 라이브러리의 Pair 나 Triple 클래스를 사용하면 함수에서 여러 값을 더 간단하게 반환 할 수 있다.
   * 원소의 의미를 말해주지 않으므로 경우에 따라 가독성이 떨어질 수 있는 반면, 직접 클래스를 작성할 필요가 없어 코드는 더 단순해진다.

* 구조 분해 선언과 루프 예시)

```kt
fun printEntries(map: Map<String, String>) {
    for ((key, value) in map) { // 루프 변수에 구조 분해 선언을 사용
        println("$key -> $value")
    }
}

fun main() {
    val map = mapOf("Oracle" to "Java", "JetBrains" to "Kotlin")
    printEntries(map)
}

// output : Oracle -> Java
// output : JetBrains -> Kotlin
```

* 이는 `Map.Entry` 에 대한 확장 함수로 component1과 component2 를 제공한다
* compile 예시)
```kt
for (entry in map.entries) {
   val key = entry.component1()
   val value = entry.component2()

}
```


## 7.5 프로퍼티 접근자 로직 재활용: 위임 프로퍼티
* 코틀린이 제공하는 관례에 의존하는 특성 중에 독특하면서 강력한 기능인 위임 프로퍼티(delegated property)다.
* 위임 프로퍼티를 사용하면 값을 뒷받침하는 필드에 단순히 저장하는 것보다 `더 복잡한 방식으로 작동하는 프로퍼티`를 쉽게 구현할 수 있다.
* 자신의 값을 필드가 아니라 데이터베이스 테이블이나 브라우저 세션, 맵 등에 저장할 수 있다.
* 이런 특성 기반에는 `위임`이 있다. 위임은 객체가 직접 작업을 수행하지 않고 다른 도우미 객체가 그 작업을 처리하게 맡기는 디자인 패턴을 말한다.
* 이때 처리하는 도우미 객체를 `위임 객체(delegate)`라고 부른다.

### 7.5.1 위임 프로퍼티 소개
* 일반적인 문법

```kt
class Foo {
    val p: Type by Delegate()
}
```

* p 프로퍼티는 접근자 로직을 다른 객체에 위임
* Delegate 클래스의 인스턴스를 위임 객체로 사용한다.
* by 뒤에 있는 식을 계산해서 위임에 쓰일 곅채를 얻는다.


* 위임 프로퍼티를 사용하지 않은 구현 방법

```kt
class Foo {
    private val delegate = Delegate() // 도우미 프로퍼티 인스턴스
    var p: Type
    set(value: Type) = delegate.setValue(..., value) 
    get() = delegate.getValue(...)
}
```

* 위임 프로퍼티 관례를 따르는 Delegate 클래스는 `getValue`와 `setValue` 메소드를 제공해야 한다. 
* Delegate 클래스를 단순화 하면 다음과 같다.

```kt
class Delegate {
    operator fun getValue(...) { ... } // getValue는 게터를 구현하는 로직을 담는다.
    operator fun setValue(..., value: Type) { ... } // setValue 는 세터를 구현하는 로직을 담는다.
}

class Foo {
    var p: Type by Delegate() // "by" 키워드는 프로퍼티와 위임 객체를 연결한다.
}

fun main() {
    val foo = Foo()
    val oldValue = foo.p    // foo.p 라는 프로퍼티는 내부에서 delegate.getValue 를 호출
    foo.p = newValue        // 프로퍼티 값을 변경하는 문장은 내부에서 delegate.setValue(..., newValue) 를 호출
}
```

* `foo.p` 는 일반 프로퍼티처럼 쓸 수 있고, 일반 프로퍼티 같아 보이지만 실제로는 p의 게터나 세터는 `Delegate` 타입의 위임 프로퍼티 객체에 있는 메소드를 호출한다.
* 이를 활용해, 코틀린 라이브러리는 프로퍼티 위임을 사용해 프로퍼티 초기화를 지연(lazy) 시켜줄 수 있다.

### 7.5.2 위임 프로퍼티 사용: by lazy()를 사용한 프로퍼티 초기화 지연
* 지연 초기화(lazy initialzation)는 객체의 일부분을 초기화하지 않고 남겨뒀다가 실제로 그 부분의 값이 필요할 경우 초기화 한다.
* 초기화 과정에 자원을 많이 사용하거나 객체를 사용할 때마다 반드시 초기화하지 않아도 되는 프로퍼티에 대해 지연 초기화 패턴을 사용할 수 있다.
* 예시 
  * person 클래스는 사용자가 작성한 이메일 목록을 제공한다고 가정하자. 이메일은 데이터베이스에 들어있고 불러오려면 시간이 오래 걸린다. 
  * 그래서 이메일 프로퍼티의 값을 최초로 사용할 때 단 한번만 이메일을 데이터베이스에서 가져오고 싶다.

* 예시코드) 지연 초기화를 `뒷받침하는 프로퍼티`를 통한 구현하기

```kt
class Email { /*...*/ }
fun loadEmails(person: Person): List<Email> {
    println("${person.name} 의 이메일을 가져옴")
    return listOf(/*...*/)
}

class Person(val name: String) {
    private var _emails: List<Email>? = null // 뒷받침 프로퍼티 (backing property)
    val emails: List<Email>
        get() {
            if (_emails == null) {
                _emails = loadEmails(this)
            }

            return _emails!!
        }
}

fun main() {
    val p = Person("Alice")
    p.emails // 이때 최초로 emails 를 읽을때 단 한번만 이메일 을 가져온다.
    p.emails // loadEmails 호출되지 않음
}

// output : Alice의 이메일을 가져옴
```

* 여기서 `뒷받침하는 프로퍼티 (backing property)` 라를 기법을 사용한다.
* `_emails`라는 프로퍼티는 값을 저장하고, 다른 프로퍼티 `emails`는 `_emails`라는 프로퍼티에 대한 읽기 연산을 제공한다.
* `_emails`는 nullalbe 이지만, `emails`는 그렇지 않다.
* 그러나, 이러한 코드는 복잡하고, 스레드 세이프 하지 않아 언제나 제대로 작동한다고 말할 수 없다.

* `위임 프로퍼티`를 사용하면 코드가 훨씬 간결해진다. 
  * 이는, 뒷받침하는 프로퍼티와 값이 오직 한 번만 초기화됨을 보장하는 로직을 캡슐화해준다.

* 예시) 지연 초기화를 위임 프로퍼티를 통해 구현하기
```kt
// 위의 예시 중 Person 클래스에 위임 프로퍼티를 적용

class Person(val name: String) {
    val emails by lazy { loadEmails(this) } // 뒷받침하는 프로퍼티를 위임 프로퍼티로 변경
}
```

* lazy 함수는 코틀린 관례에 맞는 시그니처인 getValue 메소드가 들어있는 객체를 반환한다.
* 따라서, lazy 를 by 키워드와 함께 사용해 `위임 프로퍼티`를 만들 수 있다.
* lazy 함수는 기본적으로 thread-safety. 필요에 따라 동기화에 사용할 락을 lazy 함수에 전달할 수도 있고, 다중 스레드 환경에서 사용하지 않을 프로퍼티를 위해 lazy 함수가 동기화를 하지 못하게 막을 수 있다.

### 7.5.3 위임 프로퍼티 구현

* `PropertyChangeSupport` 클래스는 리스너의 목록을 관리하고 `PropertyChangeEvent`이벤트가 들어오면 목록의 모든 리스너에게 이벤트를 통지
* 이러한 처리를 위임방식으로 구현을 주로하며, 해당 방식의 예시로 위임 프로퍼티를 사용해보자

* step1) 프로퍼티 변경 통지를 직접 구현하기

```kt
open class PropertyChangeAware {
    protected val changeSupport = PropertyChangeSupport(this)
    fun addPropertyChangeListener(listener: PropertyChangeListener) {
        changeSupport.addPropertyChangeListener(listener)
    }
    fun removePropertyChangeListener(listener: PropertyChangeListener) {
        changeSupport.removePropertyChangeListener(listener)
    }
}

class Person(val name: String, age: Int, salary: Int) : PropertyChangeAware() {
    var age: Int = age
        set(newValue) {
            val oldValue = field // 뒷받침하는 필드에 접글할 때 field 식별자를 사용
            field = newValue
            changeSupport.firePropertyChange("age", oldValue, newValue)
        }
    var salary: Int = salary
        set(newValue) {
            val oldValue = field // 뒷받침하는 필드에 접글할 때 field 식별자를 사용
            field = newValue
            changeSupport.firePropertyChange("salary", oldValue, newValue)
        }
}

fun main() {
    val p = Person("Dmitry", 34, 2000)
    p.addPropertyChangeListener(
        PropertyChangeListener { event ->
            println("Property ${event.propertyName} changed from ${event.oldValue} to ${event.newValue}" )
        }
    )

    p.age = 35
    p.salary = 2100
}

// output : Property age changed from 34 to 35
// output : Property salary changed from 2000 to 2100
```

* step2) 도우미 클래스를 통해 프로퍼티 변경 통지 구현하기

```kt
class ObservableProperty (
    val propName: String, var propValue: Int,
    val changeSupport: PropertyChangeSupport
) {
    fun getValue(): Int = propValue
    fun setValue(newValue: Int) {
        val oldValue = propValue
        propValue = newValue
        changeSupport.firePropertyChange(propName, oldValue, newValue)
    }
}

class Person(val name: String, age: Int, salary: Int) : PropertyChangeAware() {
    val _age = ObservableProperty("age", age, changeSupport)
    var age: Int
        get() = _age.getValue()
        set(value) { _age.setValue(value) }

    val _salary = ObservableProperty("salary", salary, changeSupport)
    var salary: Int
        get() = _salary.getValue()
        set(value) { _salary.setValue(value) }
}

fun main() {
    val p = Person("Dmitry", 34, 2000)
    p.addPropertyChangeListener(
        PropertyChangeListener { event ->
            println("Property ${event.propertyName} changed from ${event.oldValue} to ${event.newValue}" )
        }
    )

    p.age = 35
    p.salary = 2100
}

// output : Property age changed from 34 to 35
// output : Property salary changed from 2000 to 2100
```

* step3) ObservableProperty 를 프로퍼티 위임에 사용할 수 있게 변경한 모습

```kt
class ObservableProperty (
    val propName: String, var propValue: Int,
    val changeSupport: PropertyChangeSupport
) {
    operator fun getValue(p: Person, prop: KProperty<*>): Int = propValue
    operator fun setValue(p: Person, prop: KProperty<*>, newValue: Int) {
        val oldValue = propValue
        propValue = newValue
        changeSupport.firePropertyChange(propName, oldValue, newValue)
    }
}


class Person(val name: String, age: Int, salary: Int) : PropertyChangeAware() {
    var age: Int by ObservableProperty(age, changeSupport)
    var salary: Int by ObservableProperty(salary, changeSupport)
}
```
* 이전 코드와의 차이
  * 코틀린 관례에 사용하는 함수와 마찬가지로 getValue, setValue 함수에 operator 가 붙음
  * getValue, setValue 프로퍼티가 포함된 객체와 프로퍼티를 표현하는 객체를 파라미터로 받음
  * KProperty 타입의 객체를 사용해 프로퍼티를 표현
  * KProperty 인자를 통해 프로퍼티 이름을 전달 받으므로 주 생성자에서는 name 프로퍼티를 없앰
  * by 키워드를 사용해 위임 객체를 지정하여 age, salary 의 작업을 컴파일러가 자동으로 처리해줌
## 11.3 고차 함수와 DSL (Domain Specific Language)

### 11.3.0. 고차함수(high order function)와 중위(infix) 함수
* 고차함수(high order function) : `고차 함수`는 람다나 다른 함수를 인자로 받거나 함수를 반환하는 함수다. (즉, 일급시민)
```kt
// 코틀린에서는 람다 함수를 변수 선언 할 수 있고,
val sum = {x : Int, y : Int -> x + y}


// Calculator는 고차함수
fun Calculator(a : Int, b : Int, p: (Int, Int) -> Int){ 
    println("$a, $b -> ${p(a, b)}")
}

In : Calculator(3, 5) { a, b -> a + b }
Out : 3, 5 -> 8
```

* 중위 함수(infix function) : 두개의 변수 가운데 오는 함수를 말합니다
* kotlin 에서 대표적인 중위함수 : Pair
```kt
// 중위함수 구현
public infix fun <A, B> A.to(that: B): kotlin.Pair<A, B> { /* compiled code */ }

fun main() {
    val map1 = mapOf(Pair("key1", "value1"), Pair("key2", "value2"))
    val map2 = mapOf("key1" to "value1", "key2" to "value2")
}
```

* infix notation 정의 : `infix fun dispatcher.함수명(receiver): 리턴타입 { 구현부 }`
  * 점과, 괄호를 생략하여 함수를 호출할 수 있음
```kt
// 중위함수 정의
infix fun String.add(other:String): String {
    return this + other
}

fun main() {
    println("Hello" add "World") // "Hello".add("World") = HelloWorld
}
```

### 11.3.1. 중위 함수를 사용해 플루언트 DSL 만들기
* `중위함수`를 사용하여 가독성 좋은 (fluent, human readable) API 를 만들기
* goal : 컬렉션 데이터에 대한 sql 과 비슷한 문법을 사용하는 간단한 DSL 정의
* goal 예시)
```kt
val nums = listOf(2, 8, 9, 1, 3, 6, 5)
val query = from(nums) where { it > 3 } select { it * 2 } orderBy { it } // DSL 사용
println(query.items.toList())
```

* 구성 요소
  1. from 절은 대상 컬렉션을 지정한다.
  2. 선택적으로 where 절이 온다. 이 절은 걸러낼 조건을 기술
  3. 선택적으로 select 절이 온다. 이 절은 원래 데이터를 출력값으로 매핑해준다.
  4. select 절이 있는 경우, 원한다면 orderBy 절을 추가할 수 있다. 이 절은 결과의 순서를 정할때 사용할 키를 지정


#### 11.3.1.1 DSL 구현
* 참고, generic 공변
```
out = ? extends E = Producers = covariance(공변) = input(argument)
in = ? super E = Consumers = contravariance(반변) = output(return)
```

* 구현
```kt
// step1. 중간 구조를 표현하는 클래스 정의,
// 원소의 시퀀스를 반환하는 공통 인터페이스를 정의
interface ResultSet<out T> {
    val items: Sequence<T>
}

// step2. 질의 구성 요소(from, where, select, order-by)를 표현 하는 클래스 정의
// step2.1 From 구성 요소 정의
class From<out T>(
    private val source: Iterable<T>
    ) : ResultSet<T> {
    override val items: Sequence<T>
        get() = source.asSequence()
}

// step2.2 Where 구성 요소 정의
class Where<out T>(
    private val from: ResultSet<T>, private val condition: (T) -> Boolean
) : ResultSet<T> {
    override val items: Sequence<T>
        get() = from.items.filter(condition)
}

// step2.3 Select 구성 요소 정의
class Select<out T, out U>(
    private val from: ResultSet<T>, private val output: (T) -> U
) : ResultSet<U> {
    override val items: Sequence<U>
        get() = from.items.map(output)
}

// step2.4 OrderBy 구성 요소 정의
class OrderBy<out T, in K : Comparable<K>>(
    private val select: ResultSet<T>, private val orderKey: (T) -> K
) : ResultSet<T> {
    override val items: Sequence<T>
        get() = select.items.sortedBy(orderKey)
}

// step3. 중위 함수 구현
// step3.1 from 뒤에 where 이 올 수 있음
infix fun <T> From<T>.where(condition: (T) -> Boolean) = Where(this, condition)

// step3.2 from/where 뒤에 select 가 올 수 있음
infix fun <T, U> From<T>.select(output: (T) -> U) = Select(this, output)
infix fun <T, U> Where<T>.select(output: (T) -> U) = Select(this, output)

// step3.3 select 뒤에 orderBy가 올 수 있음
infix fun <T, K : Comparable<K>> Select<*, T>.orderBy(orderKey: (T) -> K) = OrderBy(this, orderKey)

// step4. 질의를 시작한다. (시작 부분이기에, 중위 함수가 아님)
fun <T>from(source: Iterable<T>) = From(source)

fun main() {
    val nums = listOf(2, 8, 9, 1, 3, 6, 5)
    val query = from(nums) where { it > 3 } select { it * 2 } orderBy { it }
    println(query.items.toList())

```

### 11.3.2. 타입 안전한 빌더 사용하기
* 타입 안정성을 보장하는 빌더 구현

#### 수신 객체에 람다를 사용해 string builder 확장
* step1) 수신 객체에 람다를 사용해 string builder 확장
```kt
fun buildString(
    builderAction: (StringBuilder) -> Unit
): String {
    val sb = StringBuilder()
    builderAction(sb)
    return sb.toString()
}

fun main() {
    val s = buildString {
        it.append("Hello, ")
        it.append("World!!")
    }

    println(s) // Hello, World!
}
```

* step2) 확장 함수 타입 선언을 통한 it 제거
```kt
package chap8

fun buildString2(
    builderAction: StringBuilder.() -> Unit // 확장함수 타입 선언 (람다의 파라미터 목록에 있던 수신 객체 타입을 파라미터 목록을 여는 괄호 앞으로 빼 놓으면서 중간에 마침표(.)를 붙인 형태
): String {
    val sb = StringBuilder()
    sb.builderAction()
    return sb.toString()
}

fun main() {
    val s = buildString2 {
        append("Hello, ") // this 키워드는 StringBuilder 를 가르킨다.
        append("World!!") // this 인스턴스를 생략해도 묵시적으로 StringBuilder 로 취급된다.
    }

    println(s) // Hello, World!!
}
```

#### 수신 객체에 람다를 사용해 string builder 확장
* https://kotlinlang.org/docs/typesafe-html-dsl.html
* HTML 빌더를 위한 태그 클래스
```kt
open class Tag(val name: String) {
    private val children = mutableListOf<Tag>()
    protected fun <T : Tag> doInit(child: T, init: T.() -> Unit) {
        child.init()
        children.add(child)
    }

    override fun toString() = "<$name>${children.joinToString("")}</$name>"
}


fun table(init: TABLE.() -> Unit) = TABLE().apply(init)

class TABLE : Tag("table") {
    fun tr(init : TR.() -> Unit) = doInit(TR(), init)
}

class TR : Tag("tr") {
    fun td(init : TD.() -> Unit) = doInit(TD(), init)
}

class TD : Tag("td")

fun main() {
    fun createTable() = table {
        for (i in 1..2) {
            tr {
                td {
                }
            }
        }
    }

    println(createTable()) // <table><tr><td></td></tr><tr><td></td></tr></table>
}
```
* https://kotlinlang.org/docs/reflection.htm

## 10.2 리플렉션(reflection)
### 리플렉션이란
* 실행 시점에 (동적으로) 객체의 프로퍼티와 메소드에 접근할 수 있게 해주는 방법
* 타입과 관계없이 객체를 다뤄야 하거나, 객체가 제공하는 메소드나 프로퍼티 이름을 오직 런타임에만 알 수 있는 경우에 사용
  * 예시) json serialize library
  * 어떤 객체든 json 으로 변화할 수 있어 런타임 시점이 되기 전까지 라이브러리가 직렬화할 프로퍼티나 클래스에 대한 정보를 알 수 없는 경우

### kotlin reflection
* 코틀린에서 reflection 은 두 가지 서로 다른 api 를 다뤄야 한다.
1) `java.lang.reflect` 패키지 통한 자바 표준 api
  * 코틀린과 표준 api 는 바이트코드로 컴파일 되므로 완전히 호환됨
2) `kotlin.reflect` 패키지를 통한 코틀린 api
  * 자바에는 없는 프로퍼티나 널이 될 수 있는 타입과 같은 코틀린 고유 개념에 대해 리플렉션을 제공
  * 다른 jvm 언어에서 생성한 바이트코드도 다룰 수 있다.
  * 그러나, 현재 자바 표준 리플렉션 api 의 기능을 완전히 대체할 수 없음
* 따라서, kotlin 에서는 1,2 api 를 함께 다뤄야 한다.


### kotlin reflection api
#### [`KAnnotatedElement`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-annotated-element)
* 모든 reflection type 은 `KAnnotatedElement` 의 자손이다.
* `KAnnotatedElement` 는  함수, 프로퍼티, 클래스 등 구체적인 언어 요소에 정의된 애너테이션에 접근하는 기능을 제공한다.
  * 클래스 리터럴의 `annotations` property 를 통해 연관된 애너테이션을 가져올 수 있다.
  * [`KAnnotatedElement#annotations`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-annotated-element/#properties)

```kt
@Component(dependency = Dependency(IO:class, Logger::class))
class Main

fun main() {
  val component = Main::class.annotations // 클래스 리터럴을 통한 KAnnotatedElement#annotations 프로퍼티 접근
                 .filterIsInstance<Component>()
                 .firstOrNull() ?: return

  println("Component name: ${component.name}")
}
```

#### [KClass](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-class/)
* `java.lang.Class`에 해당하는 `KClass`를 사용하면 클래스 안에 있는 모든 선언을 열거하고,<br>
   각 선언에 접근하거나 클래스의 상위 클래스를 얻는 등의 작업이 가능

##### `KClass` 인스턴스를 얻는 방법
1) `::class` syntax 를 사용한 획득 (컴파일 시점에 정확히 대상을 아는 경우)
```kt
String::class
(1 + 2)::class // class kotlin.Int
"abc"::class   // class kotlin.String
```

2) `java.lang.Class` 인스턴스를 `KClass`로 변환 : `.kotlin` extension property (런타임에 동적으로 얻는 경우)
```kt
Class.forName("java.lang.String").kotlin
```

#### `KClass, KCallable, KFuncation, KProperty` 
<img src="https://user-images.githubusercontent.com/3926598/197512701-12cd8711-72c5-4047-afcf-3a0885d2ff98.png" width=600>

* [`KClass`](https://github.com/JetBrains/kotlin/blob/1.7.20/libraries/stdlib/jvm/src/kotlin/reflect/KClass.kt) 의 모든 멤버 목록 (`members`)는 KCallable 인스턴스의 컬렉션이다.
* [`KCallable`](https://github.com/JetBrains/kotlin/blob/1.7.20/libraries/stdlib/jvm/src/kotlin/reflect/KCallable.kt) 은 함수와 프로퍼티의 게터를 호출할 수 있다.
```kt
public actual interface KClass<T : Any> : KDeclarationContainer, KAnnotatedElement, KClassifier {
    public actual val simpleName: String?
    public actual val qualifiedName: String?
    override val members: Collection<KCallable<*>>
    public val constructors: Collection<KFunction<T>>
    public val nestedClasses: Collection<KClass<*>>
    ...
}

public actual interface KCallable<out R> : KAnnotatedElement {
    public val parameters: List<KParameter>
    public val returnType: KType
    public fun call(vararg args: Any?): R
    ...
}

public interface KParameter : KAnnotatedElement {


public actual interface KFunction<out R> : KCallable<R>, Function<R> {

public actual interface KProperty<out V> : KCallable<V> {
```

* call 을 사용할때 함수 인자를 vararg 리스트로 전달
```kt
// ex1)
fun foo(x: Int) = println(x)
>>> val kFunction = ::foo 
>>> kFunction.call(42) // 매칭되는 파라미터 갯수의 함수가 없다면 IllegalArgumentException: Callable expects 1 arguments, but 0 were provided

42 


// ex2)
// import kotlin.reflect.KFunction0 (인자가 0이고 return type만 있는경우)
// import kotlin.reflect.KFunction1 (인자가 1이고 return type이 있는경우)
import kotlin.reflect.KFunction2 (인자가 2이고 return type이 있는경우)

fun sum(x: Int, y: Int) = x + y
>>> val kFunction: KFunction2<Int, Int, Int> = ::sum
>>> println(kFunction.invoke(1, 2) + kFunction(3, 4))
10

>>> kFuncation(1) // ERROR: No value passed for parameter p2
                  // invoke 메소드를 호출할때는 인자 개수나 타입이 맞지 않으면 "컴파일" 오류 발생, 따라서 type-safe 를 원한다면 invoke 사용 
```
* [`KProperty`](https://github.com/JetBrains/kotlin/blob/1.7.20/libraries/stdlib/jvm/src/kotlin/reflect/KProperty.kt) 를 통해 getter 호출 방법
   1) `#call` 메소드
   2) `KPropertyN#get` 메소드
     * KProperty0 : 최상위 프로퍼티로 수신 객체가 없는 경우
     * KProperty1 : 멤버 프로퍼티는 KProperty1 인스턴스로 표혐되며, 인자기 1개인 get 메소드,
     * KProperty2 : 인자가 2개인 경우
```kt
### ex1)
var counter = 0

>>> val kProperty = ::counter
>>> kProperty.setter.call(21) // 리플렉션을 통해 setter 의 call 을 통해 21인자를 전달
>>> println(kProperty.get())  // kProperty == KProperty0 인터페이스의 인스턴스
21

#### ex2)
class Person(val name: String, val age: Int)
>>> val person = Person("Alice", 29)
>>> val memberProperty = Person::age // 멤버 프로퍼티 리터럴 접근, KProperty1 를 반환함
>>> pringln(memberProperty.get(person))
29
```

### 요약
* 리플렉션 api 를 통해 실행 시점에 객체의 메소드와 프로퍼티를 열거하고 접근할 수 있다.
* 리플렉션 api 에는 클래스(KClass), 함수(KFunction) 등 여러 종류의 선언을 표현하는 인터페이스가 들어가있다.
* 클래스를 컴파일 시점에 알고 있다면 KClass 인스턴스를 얻기 위해 `{ClassName}::class`를 사용한다. <br>
  하지만, 런타임 시점에 인스턴스로 부터 얻기 위해서는 `{intance name}.javaClass.kotlin` 을 사용한다.
* KFuntion과 KProperty 인터페이스 모두 KCallable 을 확장한다. KCallable 은 제네릭 call 메소드를 제공한다.
* KFunction0, KFunction1 등의 인터페이스는 모두 파라미터 수가 다른 함수를 표현하며, invoke 메소드를 사용하여 함수를 호출한다.
* KProperty0 은 최상위 프로퍼티나 변수, KProperty1 은 수신 객체가 있는 프로퍼티에 접근할 때 쓰는 인터페이스다.
  * 두 인터페이스 모두 get 메소드를 사용해 프로퍼티 값을 가져올 수 있다.



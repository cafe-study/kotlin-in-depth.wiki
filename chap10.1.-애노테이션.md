* https://kotlinlang.org/docs/annotations.html

### 애너테이션
- 커스텀 메타 데이터를 정의하고 이 메타데이러틀 소스코드상의 선언, 식, 전체 파일 등의 요소에 엮는 방법을 제공
- 자바와 마찬가지로 애너테이션을 런타임에 접근할 수 있음
- 애너테이션은은 메타데이터를 코드에 첨부하는 수단으로. 선언은 애너테이션 변경자를 클래스 앞에 선언한다.

```kt
// 선언
annotation class MyAnnotation

// 사용
@MyAnnotation fun annotatedFun() { }
```

### 메타 애너테이션(mata-annotation)
* 애너테이션 클래스에 메타 애너테이션을 추가하여 추가 속성을 지정할 수 있다.
* [`@Target`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.annotation/-target/)
  * 애노테이션을 선언 가능한 요소를 지정한다.
  * 클래스(classes), 함수(functions), 속성(properties), 표현식(expressions) 등

* [`@Retention`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.annotation/-retention/)
  * 애노테이션을 컴파일된 클래스에 포함(stored)할 지 여부와 런타임에 리플렉션을 통해 접근(visible) 할 수 있을지 여부
  * 기본값은 둘 다 true
* [`@Repetable`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.annotation/-repeatable/)
  * 한 요소(클래스, 함수, 속성 등)에 애노테이션을 두 번 이상 적용 가능함을 나타냄
* [`@MustBeDocumented`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.annotation/-must-be-documented/)
  * 애노테이션이 공개 API에 속하는지와 생성한 API문서의 클래스나 메서드 시그니처에 포함되어야 하는지를 지정한다.

* 메타 애너테이션 예시)
```kt
@Target(AnnotationTarget.CLASS, AnnotationTarget.FUNCTION,
        AnnotationTarget.TYPE_PARAMETER, AnnotationTarget.VALUE_PARAMETER,
        AnnotationTarget.EXPRESSION)
@Retention(AnnotationRetention.SOURCE)
@MustBeDocumented
annotation class Fancy
```

### 애너테이션 사용
```kt
@Fancy class Foo {
    @Fancy fun baz(@Fancy foo: Int): Int {
        return (@Fancy 1)
    }
}


// 기본 생성자에 애너테이션을 추가하는 경우, 생성자 선언 후 생성자 앞에 주석을 추가해야 한다
class Foo @Inject constructor(dependency: MyDependency) { ... }


// 속성 접근자에도 애너테이션을 추가할 수 있다.
class Foo {
    var x: MyDependency? = null
        @Inject set
}
```


### 애노테이션 매개변수
* 애노테이션 생성자 매개변수를 가질 수 있다.
```kt
annotation class Special(val why: String)

@Special("example") class Foo {}
```
* 허용되는 생성자 매개변수
  * 자바에서의 primitive types 와 같은 원시 타입 (Int, Long ...)
  * String
  * Enum
  * 클래스 리터럴 (Foo:class)
  * 다른 애노테이션
  * 위에 열거한 타입의 배열(arrays)
* 애노테이션 매개변수는 null 이 될 수 없다.
* 애노테이션에서 다른 애노테이션 사용시 @ 접두사를 사용하지 않는다.
```kt
annotation class ReplaceWith(val expression: String)

annotation class Deprecated(
        val message: String,
        val replaceWith: ReplaceWith = ReplaceWith(""))

@Deprecated("This function is deprecated, use === instead", ReplaceWith("this === other"))
```

* 클래스를 지정해야 하는 경우 Kotlin 클래스(KClass)를 사용한다.
* Kotlin 컴파일러는 이를 Java 클래스로 변환하여 Java 코드가 주석 및 인수에 정상적으로 액세스 할 수 있도록 한다.
```kt
import kotlin.reflect.KClass

annotation class Ann(val arg1: KClass<*>, val arg2: KClass<out Any>)

@Ann(String::class, Int::class) class MyClass
```

### 애노테이션 인스턴스
* java 에서는 애노테이션이 인터페이스의 형태이므로, 이를 구현(implementation)하고, 인스턴스화 할 수 있었다.
* java : Create an instance of an annotation
* https://stackoverflow.com/questions/16299717/how-to-create-an-instance-of-an-annotation
```java
public @interface MyAnnotation
{

    String foo();

}

class MyApp
{
    MyAnnotation getInstanceOfAnnotation(final String foo)
    {
        MyAnnotation annotation = new MyAnnotation()
        {
            @Override
            public String foo()
            {
                return foo;
            }

            @Override
            public Class<? extends Annotation> annotationType()
            {
                return MyAnnotation.class;
            }
        };

        return annotation;
    }
}
```
* 이러한 매커니즘으로, kotlin 을 사용하면 임의의 코드에서 애노테이션 클래스의 생성자를 호출하고, 인스턴스화 할 수 있다.
```kt
annotation class InfoMarker(val info: String)

fun processInfo(marker: InfoMarker): Unit = TODO()

fun main(args: Array<String>) {
    if (args.isNotEmpty())
        processInfo(getAnnotationReflective(args))
    else
        processInfo(InfoMarker("default"))
}
```

### 람다(lambdas)
* 애노테이션은 람다에서도 사용할 수 있다.
* 람다 본문이 생성되는 invoke() 메서드에 적용된다.
```kt
annotation class Suspendable

val f = @Suspendable { Fiber.sleep(10) }
```

### 사용 지점 대상(Annotation use-site targets﻿)

```kt
class Person(val name: String)
```
* `val name: String` 의 경우 생성자 파라미터와 게터가 있는 클래스 프로퍼티이다.
* 각 요소 (필드, 게터 등) 마다 애노테이션을 붙일 수 있도록 지원한다.

* 예시
```kt
class Example(@field:Ann val foo,    // annotate Java field
              @get:Ann val bar,      // annotate Java getter
              @param:Ann val quux)   // annotate Java constructor parameter

```

* 사용 지점 대상 전체 목록
  * file : 파일
  * property : 프로퍼티 자체
  * field : 프로퍼티를 뒷받침 하는 필드
  * get : 프로퍼티 게터
  * set : 프로퍼티 세터
  * receiver : 확장함수의 매개변수
  * param : 생성자 파라미터 (val/var 붙은 매개변수에만)
  * setparam : 프로퍼티 세터의 파라미터를 대상 (가변 프로터피에만)
  * delegate : 위임 객체를 저장하는 필드를 대상 (위임 프로퍼티에만)


### 반복 가능 어노테이션 (Repeatable annotations)
* 이슈
  * [java 8 repeating annotation](https://docs.oracle.com/javase/tutorial/java/annotations/repeating.html)
```java
import java.lang.annotation.Repeatable;

@Repeatable(Schedules.class)
public @interface Schedule {
  String dayOfMonth() default "first";
  String dayOfWeek() default "Mon";
  int hour() default 12;
}

public @interface Schedules {
    Schedule[] value();
}


@Schedule(dayOfMonth="last")
@Schedule(dayOfWeek="Fri", hour="23")
public void doPeriodicCleanup() { ... }


Schedules[] schedules = this.getClass().getAnnotation(Schedules.class);
```
* kotlin 1.6 이전에는 오류 발생
  * [`Repeatable annotations with non-SOURCE retention are not yet supported`](https://darkstart.tistory.com/289)
* kotlin 1.6 에서 지원 (@kotlin.annotation.Repeataable)
  * https://kotlinlang.org/docs/annotations.html#repeatable-annotations
  * https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.annotation/-repeatable/


### 요약
* 코틀린에서 애노테이션을 적용할 때 사용하는 문법은 자바와 거의 같다.
* 코틀린에서는 자바보다 더 넓은 대상에 애노테이션을 적용할 수 있다. (e.g 파일과 표현식)
* 애노테이션 인자로 원시 타입 값, 문자열, 이넘, 클래스 참조, 다른 애노테이션 클래스의 인스턴스 등 말한 유형의 값으로 이뤄진 배열을 사용할 수 있다.
* e.g) `@get:Rule`을 사용해 애노테이션의 사용 대상 (use targe)을 명시하면 코틀린 선언이 여러 가지 바이트코드 요소를 만들어내는 경우 정확한 부분에 애노테이션을 적용할 수 있다.
* 매타애노테이션 (`e.g @Target`)을 사용해 대상, 애노테이션 유지 방식 등 여러 애노테이션 특성을 지정할 수 있다.
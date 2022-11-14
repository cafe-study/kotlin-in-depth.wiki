
코틀린과 자바 타입이 서로 어떻게 맵핑되는지 살펴보고, 코틀린 선언을 자바에서 보면 어떤 식으로 보이는지, 반대로 자바 선언을 코틀린에서 어떻게 바라보는지 설명한다.
* 자바 코드를 코틀린에서 사용하기
* 코틀린 코드를 자바에서 사용하기


## 12.1 자바 코드를 코틀린에서 사용하기
### 12.1.1 자바 메서드와 필드 
* 대부분의 경우 자바 메서드를 아무 문제 없이 코틀린 함수처럼 노출시킬 수 있다.
* 캡슐화되지 않은 자바 필드를 코틀린에서는 기본 getter/setter가 있는 프로퍼티처럼 사용할 수 있다.

### 12.1.2 Unit과 void
* 코틀린에는 반환값이 없음을 나타내는 void 키워드가 없다.
* 따라서 자바 void 함수는 코틀린에서 Unit을 반환하는 함수로 보인다. 
 
### 12.1.3 합성 프로퍼티
* 자바에는 합성 프로퍼티가 없고, 게터와 세터를 사용하는 일이 많다.
* 이로 인해 코틀린 컴파일러는 자바 게터나 세터를 일반적인 코틀린 프로퍼티처럼 쓸 수 있게 합성 프로퍼티를 노출시켜준다.
* Person 클래스에 getAge()가 있다면 코틀린에서는 person.age와 같은 식으로 쓸 수 있다.
```java
public class Person {
  private String name;
  private int age;

  // getter & setter 존재
}
```
```kt
fun main() { 
  val person = Person("John", 25)
  person.name = "Harry"
  person.age = 30

  println("${person.name}, ${person.age}) // Harry, 30
```

* getter 이름이 is로 시작할 수도 있다. 이 때 코틀린 코드는 isEmployed 프로퍼티로 사용할 수 있다.
```java
public class Person {
   ...
   private boolean isEmployed;
   ...
}
```
```kt
fun main() { 
  ...
  person.isEmployed = false
}
```

### 12.1.4 플랫폼 타입 
* 자바가 null이 될 수 있는 타입/아닌 타입을 구분하지 않기 때문에, 코틀린 컴파일러는 자바 코드에서 비롯된 객체가 null인지 여부에 대해 아무런 가정을 할 수 없다.
  * 항상 null이 될 수 있는 타입으로 변환하면 일일이 null 검사를 수행해야 하기 때문에 비효율적 
* 따라서 코틀린 컴파일러는 자바 타입을 명확한 null 가능성이 지정되지 않은 타입 => `플랫폼 타입(platform type)`이라는 특별한 타입으로 지정한다.
  * 플랫폼 타입은 null이 될 수 있는 타입이기도 하고, null이 될 수 없는 타입이기도 함 
  * 어느 문맥에서 사용해도 되지만, null이 될 수 없는 문맥에서 `플랫폼 타입`을 사용할 경우 런타임에 NPE가 발생할 수도 있다.

```java
public class Person {
  private String name;
  private int age;
 
  .. getter & setter 존재
}
```
```kt
fun main() {
  val person = Person("John", 25)
  println(person.name.length) // 4

fun main() {
  val person = Person(null, 25)
  println(person.name.length) // 컴파일은 되지만 런타임에 NPE 
```
* `플랫폼 타입`을 코틀린 소스코드에서 명시할 수는 없고, 컴파일러만 `플랫폼 타입`을 구성할 수 있다.
  * 인텔리J 플러그인으로 플랫폼타입을 살펴볼 수 있음 (`(Ctrl + Shift + P)` or `(Cmt + Shift + P)` or `Show expression type`)
  * ex) String! 라고 나오는데, 이는 표시된 타입이 String? 일수도 String 일수도 있다는 뜻이다.

* 플랫폼 타입의 식을 변수에 대입하거나 명시적으로 타입을 지정하지 않으면 `플랫폼 타입` 그대로 전파된다.
* 타입을 명시적으로 지정하면 null이 될 수 있는 타입/없는 타입으로 강제로 지정할 수 있다.

* 코틀린은 자바 컬렉션 타입을 표현할 때에도 `플랫폼 타입`을 쓴다. 코틀린과 달리 자바는 가변 컬렉션과 불변컬렉션을 구분하지 않기 때문이다.

### 12.1.5 널 가능성 애너테이션 
* @NotNull과 같이 null 안정성을 보장하는 어노테이션을 쓴 경우, 플랫폼 타입으로 지정되지 않고 null이 될 수 없는 타입으로 정해진다.
```java
public class Person {
  @NotNull private String name;
  
  public Person(@NotNull String name) {
    this.name = name;
  }
  
  @NotNull public String getName() { return name; }
  public void setName(@NotNull String name) {
    this.name = name;
  }
}
```

```kt
  val person = Person("John")
  println(person.name.length) // person.name => String 타입 (null 불가)
```

코틀린 컴파일러가 지원하는 null 가능성 어노테이션들 
* 젯브레인즈 @Nullable, @NotNull (org.jetbrains.annotations 패키지)
* 안드로이드 SDK의 여러가지 @Nullable과 @NotNull 들 
* ...


### 12.1.6 자바/코틀린 타입 맵핑 
* 코틀린 컴파일러는 JVM 플랫폼에서 실행되도록 컴파일하는 경우, 자바 코드에 선언된 내용을 코틀린 코드에서 사용하거나 코틀린 코드에 선언된 타입을 자바 코드에서 사용할 때 서로 상응하는 타입을 변환해준다.
  * 자바 원시타입인 int, boolean은 코틀린 내장타입인 Int, Boolean에 해당함
  * 아래 표는 양방향으로 적용됨 

### 원시/박싱 타입 맵핑 
| 자바 타입 | 코틀린 타입  |
| --- | --- |
| byte/Byte | Byte |
| short/Short | Short |
| int/Integer | Int |
| long/Long | Long |
| char/Character | Char |
| float/Float | Float |
| double/Double | Double |

#### 컬렉션 타입 맵핑
* 코틀린 표준 컬렉션 타입 (불변과 가변 모두) 는 java.util 패키지에 있는 상응하는 컬렉션 타입으로 맵핑된다.
* 하지만 자바 -> 코틀린 방향으로의 맵핑은 앞에서 설명한 것처럼 플랫폼 타입을 만들어낸다. 자바 컬렉션은 불변/가변이 같은 API를 사용하기 때문이다.
  * Iterable, Collection, Set, List, ....

#### 제네릭 타입 맵핑 
* TreeNode<? extends Person> -> TreeNode\<out Person>
* TreeNode<? super Person> -> TreeNode\<in Person>
* TreeNode -> TreeNode<*>



### 12.1.7 단일 추상 메서드 인터페이스 
* 추상 메서드가 하나뿐인 자바 인터페이스(단일 추상 메서드(SAM))가 있다면, 이 인터페이스는 기본적으로 코틀린 함수 타입처럼 동작한다.

```java
public interface Runnable {
  public void run();
}
```

* executor.execute() 는 Runnable 객체를 인자로 받는다.
* 코틀린은 Runnable을 SAM 인터페이스로 판정하기 때문에 코틀린 코드에서 execute() 메서드에 람다를 넘길 수 있다.
```kt
fun main() {
  val executor = ScheduledThreadPoolExecutor(5)
  
  /**
  executor.execute(object : Runnable {
    override fun run() {
      println("Working on asynchronous task..")
    }
  }
  **/
  executor.execute {
    println("Working on asynchronous task..")
  }
  executor.shutdowon()
```

* ExecutorService는 Callbale과 Runnable 모두 인자로 받을 수 있는데, 코틀린 코드에서 람다를 submit()에 전달하면 컴파일러는 Runnable을 선택한다. 
  * Runnable 타입이 가장 구체적인 시그니처를 가졌기 때문 
  * ExecutorService.submit(Callable), ExecutorService.submit(Runnable) 

```kt
val executor = ScheduledThreadPoolExecutor(5)
// 암시적으로 Runnable로 변환됨
val future = executor.submit { 1 + 2 }
```

* 대신 Callable을 전달하고 싶다면, 타입을 지정해서 변환을 명시해야 한다.
```kt
val executor = ScheduledThreadPoolExecutor(5)
val future = executor.submit(Callable { 1 + 2})
```

### 12.1.8 자바를 코틀린으로 변환하는 변환기 사용하기 
* 인텔리J 플러그인에는 자바 소스 파일을 동등한 코틀린 코드로 변환해주는 도구가 들어있다. 기존 자바코드를 코틀린으로 마이그레이션할 때 도움이 될 것.
  * (ctrl + alt + shift + K) or (Convert java File to Kotlin File)


## 12.2 코틀린 코드를 자바에서 사용하기 
* 대부분의 코틀린 코드는 크게 신경쓰지 않고 자바와 통합할 수 있지만, 자바에 직접적으로 대응하는 코틀린 기능이 없을 때에도 있다. 
* 이 절에서는 이러한 기능을 설명하고, 자바 관점에서 코틀린 코드가 노출하는 내용을 미세하게 조정하는 방법을 설명한다.


### 12.2.1 프로퍼티 접근 
* 자바나 JVM에는 프로퍼티라는 개념이 없으므로 코틀린 프로퍼티를 자바에서 직접 접근할 수는 없다. 
* 하지만 컴파일된 JVM 바이트코드에서는 각 프로퍼티가 접근자 메서드로 표현되기 때문에, 자바 클라이언트는 일반적인 메서드와 마찬가지로 프로퍼티에 접근할 수 있다. 
  * `게터`는 파라미터가 없는 메서드이며 게터의 반환타입은 원래 프로퍼티 타입과 같다. 게터의 이름은 프로퍼티 이름의 첫번째 글자를 대문자로 바꾼 다음, 앞에 get을 붙여 생성된다.
  * `세터`는 새로운 값에 해당하는 파라미터를 하나만 받는 메서드다. 세터의 이름은 프로퍼티 이름의 첫 번째 글자를 대문자로 바꾼 다음, 앞에 set을 붙여 생성된다.


```kt
class Person(var name: String, val age: Int)
```

```java
public class Person {
  @NotNull
  public String getName() {...}
  public void setName(@NotNull String value) {...}
  public int getAge() {...}
}
```

* 따라서 자바 클라이언트 코드는 접근자 메서드를 통해 프로퍼티에 접근할 수 있다.
```java
public class Main {
  public static void main(String[] args) {
    Person person = new person("John", 25);
    System.out.println(person.getAge()); //25
  }
}
```

* 프로퍼티 이름이 is로 시작할 경우 
  * `게터` 이름 - 프로퍼티와 같다.
  * `세터` 이름 - 맨 앞의 is를 set으로 바꾼 이름이다.

```kt
class Person(var name: String, val age:Int, var isEmployed: Boolean)
```

```java
Person person = new Peson("John", 25, false);
person.setEmployed(true);
System.out.println(person.isEmployed()); //true
```

* 오직 이름으로만 판단하고 Boolean타입과는 아무 관계가 없다 (혼동을 막기 위해 is~ 는 오직 Boolean 프로퍼티에서만 사용할 것을 강력히 권장) 


* 자바 클라이언트쪽에 프로퍼티 필드를 노출시키고 싶으면 `@JvmField` 어노테이션을 붙이면 된다. 
 * private backingField + public getter&setter 로 만들어지던 것이,  `@JvmField`를 붙이면 public backingField + getter & setter 없음 으로 생성됨 

```kt
class Person(@JvmField var name: String, @JvmField val age: Int)
```

```java
  Person person = new Person("John", 25);
  System.out.println(person.age); // 25
  person.name = "Harry";
  System.out.println(person.name); / Harry
```

* 아래와 같이 기본 getter & setter가 아니라면 @JvmField를 사용할 수 없다.
```kt
  @JvmField val fullName get() = "$firstName $familyName" // ERROR
```

* 객체의 프로퍼티에 대해 `@JvmField`를 적용하면 인스턴스 필드가 아닌 정적 필드를 만든다.
```kt
object Application {
  @JvmField val name = "My Application"
```
```java
public class Main {
  public static void main(String[] args) {
    System.out.println(Application.name);
  }
}
```

* 뒷받침하는 필드를 노출하는 다른 방법으로 lateinit 프로퍼티를 활용하는 방법이 있다.
  * lateinit 프로퍼티에는 `@JvmField`를 붙일 수 없다.
```kt
class Person(val firstName: String, val familyName: String) { 
  lateinit var fullName : String

  fun init() {
    fullName = "$firstName $familyName"
  }
}
```
```java
public class Main {
  public static void main (String[] args) {
    Person person = new Person("John", "Doe");
    person.init();
    System.out.println(person.fullName); // 필드에 직접 접근 
    System.out.println(person.getFullName()); // 접근자 호출 
```

### 12.2.2 파일 퍼사드와 최상위 선언 
* 코틀린에서는 다른 선언 내부가 아니라 패키지 바로 아래에 두는 최상위 선언을 자주 사용한다. 자바에서는 일반적으로 메서드는 어떤 클래스에 속해야한다.
* 이러한 요구사항을 만족시키기 위해, 코틀린 컴파일러는 최상위 함수와 프로퍼티를 자동으로 생성된 `파일 퍼사드(file facade)`라는 클래스에 넣는다.
  * 기본적으로 퍼사드 클래스 이름은 소스코드 이름 뒤에 Kt를 덧붙인 이름이 된다.

```kt
class Person(val firstName: String, val familyName: String)

val Person.fullName
  get() = "$firstName $familyName"

fun readPerson(): Person? {
  val fullName = readLine() ?: return null
  val p = fullName.infexOf(' ')
  return if (p >= 0) {
    Person(fullName.subString(0, p), fullName.substring(p + 1))
  } else {
    Person(fullName, "")
  }
}
```

* 다음과 같은 퍼사드 클래스가 만들어진다.
  * 최상위에 선언된 클래스는 들어가지 않는다.
  * 정적 메서드가 생성되므로 인스턴스하지 않고 바로 사용할 수 있다.
```java
public class UtilKt {
  @NotNull
  public static String getFullName(@NotNull Person person) {...}
  @Nullable
  public static Person readPerson() {...}
}
```

* `@JvmName` 애너테이션을 붙이면 퍼사드 클래스의 이름을 지정할 수 있다.
```kt
@file:JvmName("MyUtils")
class Person(val firstName: String, val familyName: String)

val Person.fullName
  get() = "$firstName $familyName"
```

```java
public class Main {
  public static void main(String[] args) {
    Person person = new Person("John", "Doe");
    System.out.println(MyUtils.getFullName(person));
  }
}
```

* 추가로 여러 파일에 있는 최상위 선언을 한 클래스로 모으고 싶다면, `@JvmMultifileClass` 어노테이션을 붙이고 `@JvmName` 으로 클래스 네임을 지정해야 한다.
```kt
// utils1.kt
@file:JvmMultifileClass
@file:JvmName("MyUtils")
val Person.fullName
  get() = "$firstName $familyName"

// utils2.kt
@file:JvmMultifileClass
@file:JvmName("MyUtils")
fun readPerson(): Person? { ... }
```

* 두 선언을 MyUtil 클래스 안에서 찾을 수 있다.
```java
public class Main {
  public static void main(String[] args) {
    Person person = MyUtils.readPerson();
    ...
  }
}
```

### 12.2.3 객체와 정적 멤버
* JVM에서 코틀린 객체 선언은 정적인 INSTANCE 필드가 있는 클래스로 컴파일된다. 
Application.INSTANCE 필드를 통해 객체의 멤버에 접근할 수 있다.
```kt
object Application {
  val name = "My Application"
  fun exit() { }
}
```
```java
public class Main {
  public static void main(String[] args) {
    System.out.println(Application.INSTANCE.getName());
    ...
  }
}
```
* `@JvmStatic` 어노테이션 사용하면 객체 함수나 프로퍼티 접근자를 정적 메서드로 만들 수 있다. -> 인스턴스 지정하지 않아도 프로퍼티에 접근 가능 
```kt
object Application {
  @JvmStatic fun exit() {}
}
```

```java
public class Main {
  public static void main(String[] args) {
    Application.exit();
  }
}
```

### 12.2.4 노출된 선언 이름 변경하기 
* `@JvmName` 어노테이션은 파일에만 적용할 수 있는 것이 아니라, 함수나 프로퍼티 접근자에도 적용할 수 있다. 이를 통해 프로퍼티 접근자 이름을 변경할 수 있다.
  * 이 기능에 주된 용도는 코틀린에서는 올바른 선언이지만 자바에서는 금지된 선언이 되는 시그니처 충돌을 막는 것 

```kt
val Person.fullName
  get() = "$firstName $familyName"

fun getFullName(person: Person): String {
  return "${person.familyName}, ${person.firstName}"
}
```

* 코틀린에서는 프로퍼티와 함수를 쉽게 구분할 수 있지만, JVM상에서는 getFullName() 이라는 똑같은 시그니처의 메서드를 만들어내고 이로 인해 모호성이 생기기 때문에
컴파일 오류가 난다.
* 이 때 `@JvmName` 을 사용하면 충돌이 일어나는 이름을 바꿔서 문제를 해결할 수 있다.
  * 자바 클라이언트는 이 함수를 getFullNameFamilyFirst()로 호출할 수 있지만, 코틀린은 여전히 원래의 getFullName()을 사용해야 한다.
```kt
@JvmName("getFullNameFamilyFirst)
fun getFullName(person Person): String {
  return "${person.familyName}, ${person.firstName}"
```

* 아래와 같이 프로퍼티 접근자나 프로퍼티 자체에 어노테이션을 붙일 수도 있고, 접근자 표준 명명 방식도 변경할 수 있다. 또한 goto와 같이 함수명이 예약된 키워드와 겹쳤을 경우에도 `@JvmName`으로 이름을 변경하여 문제를 회피할 수 있다.
```kt
val Person.fullName
  @JvmName("getFullNameFamilyLast")
  get() = "$firstName $familyName"

@get:JvmName("getFullNameFamilyLast")
val Person.fullname
  get() = "$firstName $familyName"

// 자바 코드에서 setName()이 아니라 changeName() 메서드가 포함된다. 
class Person(@set:JvmName("changeName") var name: String, val age: Int)
```

### 12.2.5 오버로딩한 메서드 생성하기 
* 코틀린 함수에 디폴트 값이 지정된 경우, 함수 인자 중 일부를 생략할 수 있기 때문에 함수를 호출할 때 인자의 수가 달라질 수 있다.
```kt
// util.kt
fun restrictToRange(what:Int, from:Int = Int.MIN_VALUE, to:Int = Int.MAX_VALUE): Int {
  return Math.max(from, Math.min(to, what))
}

fun main(){ 
  println(restrictToRange(100, 1, 10)) // 10
  println(restrictToRange(100, 1)) // 100
  println(restrictToRange(100)) // 10
}
```

* 하지만 자바에서는 디폴트 값이라는 개념이 없으므로 아래와 같이 보이고, 결과적으로 자바는 디폴트 값을 사용하고 싶더라도 항상 모든 인자를 넘겨야 한다. 
```
public int restrictToRange(int what, int from, int to) {...} 
```

* 코틀린은 이에 대한 해법으로 @JvmOverLoads 애너테이션을 제공하고, 원래 코틀린 함수 외에 오버로딩된 함수를 추가로 생성해준다. 
```kt
// util.kt
@JvmOverloads
fun restrictToRange(what:Int, from:Int = Int.MIN_VALUE, to:Int = Int.MAX_VALUE): Int {
  return Math.max(from, Math.min(to, what))
}
```

```java
public int restrictToRange(int what, int from, int to) { ... }
public int restrictToRange(int what, int from) { ... }
public int restrictToRange(int what) { ... }
```
* `@JvmOverloads` 애너테이션에 의해 생성되는 오버로딩된 함수들은 컴파일된 바이너리상에 존재하기는 하지만, 코틀린에서 이런 함수를 호출할 수는 없다. 
이런 오버로딩된 함수는 오직 자바와 상호 운용하려는 목적으로 추가된 것이다. 

### 12.2.6 예외 선언하기 
* 코틀린은 throws 절 등의 코드를 추가할 필요 없이 예외를 그냥 던진다. 반면 자바에서는 명시적으로 외부로 던져지는 검사 예외 목록을 함수에 추가해야 한다.
  이로 인해 자바 코드가 코틀린 선언을 호출할 때 코틀린 선언에서 발생하는 검사 예외를 처리하고 싶을 때 문제가 생긴다. 

* 예시) data.txt를 읽을 수 없는 경우 loadData()는 IOException을 던지고, main 쓰레드를 중단시킴.
  * 그렇다고 try/catch로 IOException 처리를 넣으면 선언되지 않는 검사 예외를 금지하므로 컴파일 오류가 난다. 
```kt
// util.kt
fun loadData() = File("data.txt").readLines()
```

```java
public class Main {
  public static void main(String[] args) {
    for (String line : UtilKt.loadData()) {
      System.out.println(line);
    }
  }
}
```

* 해결방법은 `@Throws` 애너테이션으로 예외 클래스를 지정해야 한다.
``` 
@Throws(IOException::class)
fun loadData() = File("data.txt").readLines()
```


* 코틀린 컴파일러는 특정 클래스의 멤버와 그 자식 클래스의 멤버에 붙은 @Throws 애너테이션의 예외 선언의 일관성을 검증하지 않는다.
```kt
abstract class Loader {
  abstract fun loadData(): List<String>
}

class FileLoader(val path:String) : Loader() {
  @Throws(IOException::class)
  override fun loadData() = File(path).readLines()
}
```

* 이러한 경우 자바는 오버라이드한 메서드에서 throws에 검사 예외를 추가하는 것이 금지되어 있으므로, 자바에서는 이런 선언을 사용할 수 없다.

### 12.2.7 인라인 함수 
* 자바에는 인라인 함수가 없어, inline 변경자가 붙은 함수는 자바에 일반 메서드로 노출된다.
* 자바 코드에서 이런 메서드를 호출할 수는 있지만, 이 경우 인라인 함수의 본문이 호출하는 자바 코드로 인라인되지는 않는다.

### 12.2.8 타입 별명 
* 코틀린 타입 별명은 자바 코드에서 쓸 수 없다.
* 자바에서 볼 때 타입 별명을 참조하는 선언은 모두 원래 타입을 가리키는 것으로 보인다. 

```kt
typealias Name = String
class Person(val firstName: Name, val familyName: Name)
// 자바에서 Person의 정의는 Name이라는 별명을 String으로 치환한 Person 클래스로 보인다
```
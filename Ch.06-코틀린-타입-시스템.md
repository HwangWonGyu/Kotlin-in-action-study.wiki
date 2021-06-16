코틀린은 nullable 타입, 읽기 전용 컬렉션등 새로운 타입 시스템을 도입했다.
또한 배열과 같이 자바 타입 시스템에서 불필요한 부분들을 제거하였다.

## 널 가능성(nullability)

NullPointerException 오류를 피할 수 있게 돕기 위한 코틀린 타입 시스템의 특성으로 컴파일 시점에 null 에러를 파악할 수 있도록 해준다.

코틀린은 기본 타입이 null이 불가능하며, nullable 타입을 위해 ?를 붙이면 된다.

```kotlin
fun strLenSafe(s: String?) = ... // 함수 인자를 String과 null로 받을 수 있다.
```

### 안전한 호출 연산자 - ?.

null 검사와 프로퍼티/메서드 호출을 한 번의 연산으로 수행한다.

### 엘비스(Elvis) 연산자 - ?:

어떤 값이 null일 때 그 값대신 사용할 기본 값을 지정할 수 있다.

```kotlin
data class Address(val city: String, val country: String)

data class Company(val name: String, val address: Address?)

data class Employee(val name: String, val company: Company?)

fun print(employee: Employee) {
  // 엘비스 연산자로 throw도 가능
  val address = employee?.company?.address ?: throw IllegalArgumentException("Need Address")
  with(address) {
    print("city: $city, countyL $country")
  }
}

// ...
fun foo (s: String?) {
	val t: String = str ?: "Default" // str이 null이면 결과는 "Default"
}
```

### 안전한 캐스트: as?

어떤 값을 지정한 타입으로 캐스트한다. 값을 대상 타입으로 변환할 수 없으면 null을 반환한다.

그래서 ClassCastException을 방지할 수 있다.

```kotlin
fun findAddressCity(any: Any): String {
  val address = any as? Address ?: throw IllegalArgumentException("It is not address")
  return address.city
}
```

코틀린은 as?를 통해 ClassCastException이 발생하지 않도록 할 수 있다.

### null 아님 단언: !!

어떤 값이든 널이 될 수 없는 타입으로 강제로 바꿀 수 있다.

```kotlin
fun ignoreNulls(s: String?) {
	val sNotNull: String = s!! // 예외는 sNotNull을 사용하는 지점이 아니라 이 지점을 가리킨다.
	println(sNotNull.length)
}

ignoreNulls(null)
// Exception in thread "main" kotlin.KotlinNullPointerException
// at <...>.ignoreNulls(07_NotnullAssertions.kt:2)
```

!!는 null이 아님을 확신할 때 사용하는 것으로 NPE를 감수할 수 있을 때 사용한다.

### let 함수

안전한 호출 연산자와 함께 사용하면, 원하는 식을 평가해서 결과가 널인지 검사한 다음 그 결과를 변수에 넣는 작업을 간단한 식을 사용해 한꺼번에 처리할 수 있다.

let 함수는 자신의 수신 객체를 인자로 전달받은 람다에게 넘긴다. 널이 될 수 있는 값에 대해 안전한 호출 구문을 사용해 let을 호출하되 널이 될 수 없는 타입을 인자로 받는 람다를 let에 전달한다. 이렇게하면 널이 될 수 있는 타입의 값을 널이 될 수 없는 타입의 값으로 바꿔서 람다에 전달하게 된다.

즉, nullable한 타입의 값일 때 null이 불가능한 함수의 파라미터로 넘기려고 할 때 let을 활용하면 된다.

```kotlin
fun sendEmail(message: String) = print(message)

fun main() {
  var email: String? = "email"

  // null 아니므로 함수 호출됨
  email?.let { sendEmail(it) }

  email = null

  // null 이므로 함수 호출안됨
  email?.let { sendEmail(it) }
}
```

### 나중에 초기화할 프로퍼티

null이 불가능한 타입을 사용하지만 상황에 따라 지연 초기화가 필요할 때가 존재한다.
그럴땐 lateinit을 활용하면 null이 불가능한 타입을 사용할 수 있다.
덕분에 초기화하지 않고는 null이 될 수 없는 것이다.
그러므로 프로퍼티 초기화 전에 접근 시에는 예외가 발생한다.

```kotlin
class LateInit {
  private lateinit var kotlinService: Any
}
```

### 타입 파라미터와 nullable

```kotlin
// 타입 파라미터는 유일하게 Any?로 추론되므로 nullable하다.
fun <T> some1(): T = TODO()

// 상한을 두어 null이 불가능하게 할 수도 있다.
fun <T : Any> some2(): T = TODO()
```

### 플랫폼 타입

코틀린이 null에 대한 정보를 알수 없는 타입으로 처리를 개발자에게 전적으로 맡긴다.
**오직 자바에서 가져온 타입만 플랫폼 타입이 될 수 있다.**
즉, 자바에서 가져온 타입을 쓸 땐 null에 대해 주의를 기울여야 한다.

**왜 플랫폼 타입이 생겼나?**

만약 자바타입을 모두 Nullable 타입으로 취급했다면 컬렉션을 사용할 때 ArrayList<String?>? 이런식으로 ?를 남발해야 한다.
모든 자바타입에 null 검사를 하는건 null 안정성보다 비용이 더 크기 때문에 플랫폼 타입을 두어 개발자가 처리할 수 있도록 하였다.

### **자바 메서드 오버라이드**

자바 메서드를 오버라이드하고, 메서드 변수가 null 불가능한 타입으로 선언된다면
null 아님을 단언하는 validation을 자동으로 추가해준다.

## 원시 타입

코틀린은 원시 타입과 래퍼 타입의 구분이 없다. 코틀린 내부적으로 런타임에 가장 효율적인 방식으로 처리한다.

대부분의 Int 타입은 자바 int로 컴파일되며, 컬렉션이나 제네릭 같은곳에서만 래퍼 객체를 사용한다.

### 숫자 변환

코틀린은 한 타입의 숫자를 다른 타입의 숫자로 변환하지 않는다.

```kotlin
val i = 1
val l: Long = i // Error: type mismatch

val i = 1
val l: Long = i.toLong()
```

### **Any, Any?: 최상위 타입**

자바의 Object와 비슷하다. 즉 Any는 자바에서 Object로 컴파일 된다.

```kotlin
val answer: Any = 42 // Any가 참조 타입이기 때문에 42가 박싱된다.
```

### Unit 타입: 코틀린의 void

```kotlin
fun f(): Unit { ... }

fun f() { ... } // 반환 타입을 명시하지 않았다. 위 코드와 같은 코드이다.
```

### Nothing 타입: 이 함수는 결코 정상적으로 끝나지 않는다.

코틀린에는 결코 성공적으로 값을 돌려주는 일이 없으므로 '반환 값'이라는 개념 자체가 의미 없는 함수가 일부 존재한다.

Nothing 타입은 오직 반환 타입으로만 쓸 수 있으며 Nothing을 반환하는 함수는 정상적으로 끝나지 않음을 의미한다.

```kotlin
// 정상적으로 끝날 수 없는 함수
fun fail(message: String): Nothing {
  throw RuntimeException(message)
}

fun main() {
  // fail은 정상적으로 끝나지 않는 함수임을 알수 있으므로
	// country가 null이 아님을 확신할 수 있다.
  val country = Address("city", "country").country ?: fail("No City")
}
```

## 컬렉션과 배열

### 코틀린과 자바 컬렉션

코틀린의 모든 컬렉션은 자바 컬렉션 인터페이스의 구현체이므로 언제든지 서로 오갈 수 있다.

코틀린은 자바 컬렉션을 구현했지만 읽기 전용 클래스와 변경 가능 컬렉션(MutableCollection)을 분리했다.

### 배열

```kotlin
fun main(args: Array<String>) {
  // array index for
  for (index in args.indices) {
  }

  // list -> array
  listOf(1).toIntArray()

  // array도 람다식으로 생성 가능
  val array: Array<String> = Array(12) { it.toString() } // Array는 자바 배열로 컴파일
  IntArray(5)
  intArrayOf(1, 2, 3, 4, 5)

  // array map도 가능하며 결과는 List가 됨
  val map: List<String> = array.map { it + 1 }

  // index, element for문도 가능하다.
  array.forEachIndexed { index, element -> println("index: $index, value: $element") }
}
```
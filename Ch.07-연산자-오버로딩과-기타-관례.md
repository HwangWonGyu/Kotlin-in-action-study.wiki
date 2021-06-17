## 관례(convention)

어떤 언어 기능과 미리 정해진 이름의 함수를 연결해주는 기법을 코틀린에서는 관례라고 부른다.
자바에서는 for ... in 루프가 java.lang.Iterable 이라는 타입과 연결되기도 하고, try문에 java.lang.AutoCloseable 이라는 타입이 연결되기도 한다.

그러나 코틀린에서는 어떠한 언어 기능이 타입(클래스)과 연관되기 보다는 특정 함수 이름과 연관된다.
예를 들면 어떤 클래스 안에 plus라는 이름의 특별한 메서드를 정의하면, 그 클래스의 인스턴스에 대해 + 연산자를 사용할 수 있다.

## 산술 연산자 오버로딩

```kotlin
/**
 * a * b = times
 * a / b = div
 * a % b = mod(1.1부터 rem)
 * a + b = plus
 * a - b = minus
 *
 * 연산자 우선순위는 숫자 형태와 동일하게 적용된다.
 */
data class Point(val x: Int, val y: Int) {
  // 연산자 오버로딩은 opertator를 붙여줘야 한다.
  operator fun plus(other: Point): Point = Point(x + other.x, y + other.y)

  // 연산자 오버로딩도 오버로딩이 가능하므로 다양하게 만들 수 있다.
  operator fun plus(number: Int) = Point(x + number, y + number)
}

// 확장 함수로도 가능하다.
operator fun Point.minus(other: Point) = Point(x - other.x, y - other.y)

// 연산자 오버로딩 함수의 두 파라미터가 꼭 같은 타입일 필요는 없다.
operator fun Point.times(scale: Double) = Point((x * scale).toInt(), (y * scale).toInt())

// 교환 법칙은 성립되지 않으므로 이렇게 반대로 사용하기 위해 직접 정의해줘야 한다.
operator fun Double.times(p: Point) = Point((p.x * this).toInt(), (p.y * this).toInt())

fun main() {
  val p1 = Point(10, 20)
  val p2 = Point(30, 70)
  println(p1 + p2)
  println(p2 - p1)
  println((p2 + p1) * 0.3)
  println(0.3 * (p2 + p1))
}
```

### 복합 대입 연산자 오버로딩

```kotlin
// 반환 타입이 Unit인 plusAssign 함수를 정의하면 코틀린은 += 연산자에 그 함수를 사용한다.
// 다른 복합 대입 연산자 함수도 비슷하게 minusAssign, timesAssign 등의 이름을 사용한다.
// 현재 리스트를 그대로 유지하면서 복합 연산자 오버로딩을 수행한다.
operator fun <T> MutableCollection<T>.plusAssign(element: T) {
  this.add(element)
}

fun main() {
  val numbers = arrayListOf<Int>()
  numbers += 1
  println(numbers[0])
  // 사실 +=는 plus, plusAssign 모두 컴파일 가능하다. 그러므로 둘 중하나만 정의해야 한다.
  // 빌더와 같이 변경 가능한 클래스라면 plusAssign, 그렇지 않고 불변 객체라면 plus를 제공해주자.
  numbers += 2
  println(numbers[1])
}
```

+=와 같은 복합 대입 연산자는 연산 후 참조를 그대로 유지하고 싶을때 유용하다.

### **코틀린 표준 라이브러리의 연산자 오버로딩 규칙**

+, -는 항상 새로운 컬렉션을 반환한다.

+=, -=는 변경 가능한 컬렉션에 작용해 메모리에 있는 객체 상태를 변화시킨다.
읽기 전용 컬렉션에서 +=, -=의 경우 변경을 적용한 복사본을 반환한다.

### 단항 연산자 오버로딩

```kotlin
/** 단항 연산자 (함수 파라미터가 없다)
 *  +a = unaryPlus
 *  -a = unaryMinus
 *  !a = not
 *  ++a, a++ = inc (표현은 같지만 실행 시점이 다름)
 *  --a, a-- = dec (표현은 같지만 실행 시점이 다름)
 */
operator fun Point.unaryMinus() = Point(-x, -y)

fun main() {
  val p1 = Point(10, 20)
  println(-p1)
}
```

## 비교 연산자 오버로딩

```kotlin
/** 동등 비교 연산자
 * a == b -> a?.equals(b) ?: (b == null)
 * - 동등성 검사는 null 검사도 하기때문에 null도 동등성 검사가 가능해진다.
 * - != 는 ==의 반대 결과 값을 반환해준다.
 * - equals도 Any를 확인해보면 연산자 오버로딩을 활용한 것이다.
 */

/** 순서 연산자
 *  자바의 Comparable에 들어있는 메서드를 관례로 사용한다.
 *  a >= b -> a.compareTo(b) >= 0
 */

class Person(
        val firstName: String, val lastName: String
) : Comparable<Person> {
  override fun compareTo(other: Person): Int {
    // 인자로 받은 함수를 차례로 호출하면서 값을 비교해줌
    return compareValuesBy(this, other, Person::lastName, Person::firstName)
  }
}

fun main() {
  // Comparable을 연산자 오버로딩으로 사용하기 때문에 기본 JAVA 클래스가 Comparable을 구현했다면 연산자 오버로딩을 사용할 수 있다.
  println("asd" < "csd")
}
```

## 컬렉션과 범위에 대해 쓸 수 있는 관례

### 인덱스로 원소에 접근: get, set

```kotlin
// get 관례는 [index or key]와 같이 접근을 가능하게 해준다.
operator fun Point.get(index: Int): Int {
  return when (index) {
    0 -> x
    1 -> y
    else -> throw IndexOutOfBoundsException("Invalid")
  }
}

data class MutablePoint(var x: Int, var y: Int)

// set 또한 관례가 존재하며 p[index] = value로 값을 세팅할 수 있다.
// 마지막 파라미터만 연산자의 우항, 나머지는 연산자의 좌항의 []안에 들어가게 된다.
// 즉 x[a, b] = c -> x.set(a, b, c) 이런식으로 사용할 수 있다.
operator fun MutablePoint.set(index: Int, value: Int) {
  when (index) {
    0 -> x = value
    1 -> y = value
    else -> throw IndexOutOfBoundsException("Invalid")
  }
}

fun main() {
  val point = Point(10, 20)
  println(point[0])
  println(point[1])

  val mutablePoint = MutablePoint(10, 20)
  println(mutablePoint)
  mutablePoint[0] = 30
  println(mutablePoint)
}
```

### in 관례

```kotlin
data class Rectangle(val upperLeft: Point, val lowerRight: Point)

// in 연산자는 contains와 대응된다.
operator fun Rectangle.contains(p: Point): Boolean =
// until은 x <= value < y 인 범위를 의미한다.
// ..은 x  <= value <= y를 의미힌다.
  p.x in (upperLeft.x until lowerRight.x) &&
  p.y in (upperLeft.y until lowerRight.y)

fun main() {
  val p1 = Point(10, 20)
  val p2 = Point(50, 50)
  val rectangle = Rectangle(p1, p2)

  // in의 좌항이 해당 함수의 파라미터가 되고 우항은 contains를 소유한 객체이다.
  println(Point(20, 30) in rectangle)
}
```

### rangeTo 관례

```kotlin
/** start..end -> start.rangeTo(end)
 *  - rangeTo는 함수의 **범위를 반환**
 *  - Comparable 인터페이스를 구현하고 있으면 rangeTo를 정의할 필요가 없다.
 *  - 코틀린 표준 라이브러리를 통해 비교 가능한 원소로 만들 수 있다.
 *      - operator fun <T: Comparable<T>> T.rangeTo(that: T): ClosedRange<T>
 */

fun main() {
  val now = LocalDate.now()

  // now.range(now.plusDays(10)) 이 된다.
  val vacation = now..now.plusDays(10) // now부터 시작해 10일짜리 범위를 만들었다.
  println(now.plusDays(3) in vacation) // 특정 날짜가 범위 안에 들어가는지 검사한다.
}
```

### for 루프를 위한 iterator 관례

for 루프에서 사용하는 in은 iterator를 호출해 hasNext, next 호출을 반복하는 식으로 변환된다.

```kotlin
// range에 대한 for문을 돌리기 때문에 ClosedRange<>.iterator를 정의한다.
operator fun ClosedRange<LocalDate>.iterator(): Iterator<LocalDate> =
        object : Iterator<LocalDate> {
          var current = start

          override fun hasNext() = current <= endInclusive

          override fun next() = current.apply {
            current = current.plusDays(1)
          }
        }

fun main() {
  // iterator 메서드를 확장 함수로 정의할 수 있기 떄문에 자바 문자열에 대한 for 루프가 가능해진다.
  for (c in "asd") {
    println(c)
  }

  val now = LocalDate.now()
  // 위에서 정의한 iterator를 이용해 for문을 돌릴 수 있다.
  for (date in (now..now.plusDays(10))) {
    println(date)
  }
}
```

## 구조 분해 선언과 component 함수

```kotlin
/** 구조 분해 관례
 *  - val (a, b) = p --> a = p.component1(), b = p.component2()
 *  - data 클래스는 주 생성자 들에 들어 있는 프로퍼티에 대해서는 자동으로 컴파일러가 componentN을 만들어 준다.
 *  - 구조분해는 이터레이터와 함께 루프문에서 매우 유용하다.
 */

// 일반 클래스에는 직접 정의할 수 있다.
class NewPoint(val x: Int, val y: Int) {
  operator fun component1() = x
  operator fun component2() = y
  // (x, y) = NewPoint(1, 2) 이렇게 가능
}

// data class에 대해선 컴파일러가 자동으로 componentN 함수를 만들어준다.
data class NamedComponents(val name: String, val extension: String)

fun splitFilename(fullName: String): NamedComponents {
  val result = fullName.split('.', limit = 2)
  return NamedComponents(result[0], result[1])
}

fun splitFilename2(fullName: String): NamedComponents {
  // 배열도 component를 제공하므로 이렇게 써도 된다.
  // 코틀린 표준 라이브러리에서는 맨 앞의 다섯 원소에 대해 componentN을 제공한다.
  val (name, extesion) = fullName.split('.', limit = 2)
  return NamedComponents(name, extesion)
}

fun main() {
  // 구조 분해를 활용하면 값을 간단히 풀어서 가져올 수 있다.
  val (name, extension) = splitFilename("helloWorld.kt")
  println("$name.$extension")
}
```

## 프로퍼티 접근자 로직 재활용: 위임 프로퍼티

### 위임 프로퍼티 소개

위임 프로퍼티를 사용하면 값을 단순히 backing field에 저장하는것 보다 더 복잡한 방식으로 작동하는 프로퍼티를 구현할 수 있다.

예를들어 프로퍼티 위임을 통해 자신의 값을 필드가 아닌 DB 테이블, 세션, 맵 등에 저장이 가능하다.

이는 도우미 객체인 위임 객체가 필요하다.

```kotlin
class Foo {
  // 이렇게 위임을 설정할 수 있다.
  var p: Type by Delegate()

  // 위와 같이 설정하면 실제 set, get은 delegate로 위임되어 로직이 수행될 것이다.
  private val delegate = Delegate()
  var p: Type
    set(value: Type) = delegate.setValue(..., value)
  get() = delegate.getValue(...)
}
```

### 위임 프로퍼티 사용: by lazy()를 사용한 프로퍼티 초기화 지연

예를 들어 Person 클래스가 자신이 작성한 이메일의 목록을 제공한다고 가정하자.
이메일은 DB에 들어있고 불러오려면 시간이 오래 걸린다
그래서 이메일 프로퍼티의 값을 최초로 사용할 때 단 한 번만 이메일을 데이터베이스에서 가져오고 싶다.

```kotlin
/** 이러한 패턴은 매우 자주 사용된다.
 * - '뒷받침하는 프로퍼티'를 이용해 데이터를 지연 초기화 하는 기법이다.
 * - 하지만 이 방식은 스레드 안전하지 않고 프로퍼티가 많을 수록 귀찮아 질 것이다.
 */
class Person3(val name: String) {
  // 데이터를 저장하고 emails의 위임 객체 역할을 하는 _emails 프로퍼티
  private var _emails: List<String>? = null
	
	// emails는 _emails라는 프로퍼티에 대한 읽기 연산을 제공
	// _emails는 널이 될 수 있는 타입인 반면
	// emails는 널이 될 수 없는 타입이므로 프로퍼티를 두 개 사용해야 한다.
  val emails: List<String>
    get() {
      // emails은 딱 한번만 가져온다.
      if (_emails == null) {
        _emails = loadEmails(this) // 최초 접근 시 이메일을 가져온다.
      }
      return _emails!! // 저장해 둔 데이터가 있으면 그 데이터를 반환한다.
    }
}
```

하지만 이런 코드를 만드는 일은 약간 성가시다. 지연 초기화해야 하는 프로퍼티가 많아지면 코드가 어떻게 될까? 게다가 이 구현은 스레드 안전하지 않아서 언제나 제대로 작동한다고 말할 수도 없다. 코틀린은 더 나은 해법을 제공한다.

```kotlin
class Person4(val name: String) {
  /** 위임 프로퍼티는 백킹 필드와 값이 오직 한번만 초기화 됨을 보장하는 get 로직을 함께 캡슐화 해준다.
   *  - lazy 함수가 위임 객체를 반환하는 표준 라이브러리이다.
   *  - lazy 함수는 코틀린 관례에 맞는 getValue 메서드가 들어있는 객체를 반환해준다.
   **/
  val emails by lazy { loadEmails(this) }
}
```
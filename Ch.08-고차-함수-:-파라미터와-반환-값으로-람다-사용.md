## 고차 함수 정의

### 고차함수

고차 함수는 다른 함수(람다)를 인자로 받거나 함수를 반환하는 함수이다.
그러므로 filter, map, with 등이 모두 고차 함수로 볼 수 있다.

### 함수 타입

함수 타입을 정의하려면 함수 파라미터의 타입을 괄호 안에 넣고, 그 뒤에 화살표(→)를 추가한 다음, 함수의 반환 타입을 지정하면 된다.

```kotlin
(Int, String) -> Unit
|-----------|    |--|
  파라미터 타입    반환 타입
```

```kotlin
fun main() {
  // 함수도 타입이 존재한다. 타입을 명시하면 실제 람다식은 타입 추론이 가능하다.
  
	// Int 파라미터를 2개 받아서 Int 값을 반환하는 함수
	val sum: (Int, Int) -> Int = { x, y -> x + y }
  // nullable도 가능
  val sumNullable: (Int, Int) -> Int? = { x, y -> x + y }

	// 아무 인자도 받지 않고 아무 값도 반환하지 않는 함수
  val actions: () -> Unit = { println(123) }
  // 함수 전체에 대해서도 nullable을 정의할 수 있다.
  val actionsNullable: (() -> Unit)? = { println(123) }

  fun performRequest(
          url: String,
          // 가독성을 위해 파라미터 이름을 정의할 수 있다.
          callback: (code: Int, contnet: String) -> Unit
  ) {
    callback(1, "Hello")
  }
  performRequest("url") { code, contnet -> //TODO()
  }

  // 함수 타입만 미리 정해놓을 수도 있다.
  fun toAndThree(operation: (Int, Int) -> Int) {
    val result = operation(2, 3)
    println("The result is $result")
  }
}
```

💡 IntelliJ에는 디버깅할 때 람다 코드 내부를 한 단계씩 실행해 볼 수 있는 스마트 스테핑을 제공한다.

### 자바에서 코틀린 함수 타입 사용

컴파일된 코드 안에서 함수 타입의 변수는 FunctionN 인터페이스를 구현한 객체를 저장한다.
FunctionN 인터페이스에는 invoke 메서드 정의가 하나 들어있기 때문에
자바에서도 코틀린 함수타입을 invoke를 통해 호출할 수 있게 된다.

### 디폴트 값을 지정한 함수 타입 파라미터

```kotlin
fun <T> Collection<T>.joinToString(
				separator: String = ", ",
				prefix: String = "",
				postfix: String = "",
				transform: (T) -> String = { it.toString() }
				// 함수 타입 파라미터를 선언하면서 람다를 디폴트 값으로 지정한다.
): String {
	val result = StringBuilder(prefix)
	
	for((index, element) in this.withIndex()) {
		if(index > 0) result.append(separator)
		result.append(transform(element)) // transform 파라미터로 받은 함수를 호출한다.
	}
	result.append(postfix)
	return result.toString()
}

val letters = listOf("Alpha", "Beta")
println(letters.joinToString()) // 디폴트 변환 함수를 사용한다.
// Alpha, Beta
println(letters.joinToString { it.toLowerCase() }) // 람다를 인자로 전달한다.
// alpha, beta
println(letters.joinToString(separator = "! ", postfix = "! ",
... transform = { it.toUpperCase() } ))
// 이름 붙은 인자 구문을 사용해 람다를 포함하는 여러 인자를 전달한다.
ALPHA! BETA!
```

### 널이 될 수 있는 함수 타입 파라미터

```kotlin
fun <T> Collection<T>.joinToString(
        separator: String = ", ",
        prefix: String = "",
        suffix: String = "",
        transform: ((T) -> String)? = null // 널이 될 수 있는 함수 타입의 파라미터를 선언
): String {
  val list = this
  return buildString {
    append(suffix)
    for ((index, element) in list.withIndex()) {
      if (index > 0) append(separator)
      // 람다식은 invoke 함수를 가지는 인터페이스임을 활용하여 null check를 사용할 수 있다.
      val str = transform?.invoke(element) // 안전 호출을 사용해 함수를 호출
					?: element.toString() // 엘비스 연산자를 사용해 람다를 인자로 받지 않은 경우를 처리
      append(str)
    }
    append(suffix)
  }
}
```

### 함수를 반환하는 함수

```kotlin
data class Person(
        val firstName: String,
        val lastName: String,
        val phoneNumber: String?
)

fun getPredicate(prefix: String = "", onlyWithPhoneNumber: Boolean = false): (Person) -> Boolean {
  val startsWithPrefix = { p: Person -> p.firstName.startsWith(prefix) || p.lastName.startsWith(prefix) }
  if (!onlyWithPhoneNumber) {
    return startsWithPrefix // 함수 타입의 변수를 반환한다.
  }
  // 함수 반환 타입으로 유추가 가능하므로 람다식을 반활할때도 it을 활용할 수 있다. 
  return { startsWithPrefix(it) && it.phoneNumber != null } // 람다를 반환한다.
}
```

## 인라인 함수: 람다의 부가 비용 없애기

코틀린이 보통 람다를 익명 클래스로 컴파일하지만, 그렇다고 람다를 사용할 때마다 익명 클래스처럼 새로운 클래스를 만들지 않는다. 하지만 람다가 변수를 포획하여 상태를 가지고 있게 되면 람다가 생성되는 시점마다 새로운 익명 클래스 객체가 생성될 것이다. 이런 경우에는 실행 시점에 익명 클래스 생성에 대한 부가 비용이 발생하여 성능저하가 일어날 수 있다.

**inline** 변경자를 활용하면 컴파일러는 해당 인라인 함수를 호출하는 곳에 함수 본문에 해당하는 바이트 코드를 복사하여 컴파일 시켜준다.

### 인라이닝이 작동하는 방식

```kotlin
// 이 함수는 inline을 사용했으므로 자바의 synchronized 문과 같을 것이다.
inline fun <T> synchronized(lock: Lock, action: () -> T): T {
  lock.lock()
  try {
    return action()
  } finally {
    lock.unlock()
  }
}

// ### 기존 함수 -> 실제 컴파일 시 인라인된 foo 함수처럼 바이트코드가 함수 본문에 삽입된다.
fun foo(l: Lock) {
  println("Before sync")

  synchronized(l) {
    println("Action")
  }
  println("AfterSync")
}

// ### 인라인된 foo 함수 ###
fun foo(l: Lock) {
  println("Before sync")

  // synchronized 함수의 본문뿐 아니라
	// synchronized에 전달된 람다의 본문도 함께 인라이닝 된다는 점에 유의하자.          
  lock.lock() // synchronized 함수가 인라이닝된 코드
  try { // synchronized 함수가 인라이닝된 코드
    println("Action") // 람다 코드의 본문이 인라이닝된 코드
  } finally { // synchronized 함수가 인라이닝된 코드
    lock.unlock() // synchronized 함수가 인라이닝된 코드
  } // synchronized 함수가 인라이닝된 코드
  println("AfterSync")
}
```

### 인라인 함수의 한계

**모든 람다식을 인라이닝할 수 없다.**

인라인 함수의 본문에서 람다 식을 바로 호출하거나, 해당 람다 식을 인자로 전달받아 바로 호출하는 경우에 해당 람다를 인라이닝할 수 있다.

인라이닝은 람다식을 본문에 직접 펼치기 때문에 상황에 따라 이러한 방식이 불가능 할 때가 존재한다.
예를들어 함수의 파라미터에 람다식이 있고 그 람다식을 바로 호출한다면 쉽게 인라이닝이 가능하다.
하지만 파라미터로 받은 람다를 다른 변수에 저장하고 나중에 그 변수를 사용한다면, 람다를 표현하는 객체가 어딘가는 존재해야 하기 때문에 람다를 인라이닝할 수 없다.
이 경우엔 함수의 본문에서 람다에 대한 참조를 가져야 하므로 인라이닝이 불가능하다.

이러한 상황에 대비하여 의도적으로 인라이닝을 하지 못하도록 notinline 변경자를 붙여 인라인을 금지시킬 수 있다. (하지만 자바 상호운용성에 약간 제약이 있다.)

### 컬렉션 연산 인라이닝 : 성능을 중심으로

컬렉션의 filter 같은 함수는 인라인 함수이기 때문에 filter 함수의 바이트코드는 그 함수에 전달된 람다 본문의 바이트코드와 함께 filter를 호출한 위치에 들어가게 된다.
그러므로 직접 if문을 작성하는 것과 바이트코드는 거의 동일하여 성능은 차이가 없다.

시퀀스는 지연 계산을 위해 filter와 같은 함수를 객체로 가지고 있어야 하므로 인라이닝할 수 없다.
그러므로 지연 계산을 지원하는 시퀀스가 기본 컬렉션 함수보다 성능이 항상 좋은건 아니다.
오직 지연 계산의 이점이 필요할때만 성능이 좋다.

### 함수를 인라인으로 선언해야 하는 경우

람다를 인자로 받는 함수를 인라이닝하면 이점이 많다. 그 이점은 아래와 같다.

- JVM은 함수 호출과 람다를 인라이닝 해줄 정도로 똑똑하지 못하기 때문에 성능을 향상시킬 가능성이 있다.
- 인라이닝을 활용하면 함수 호출 비용을 줄일 수 있고, 람다로 표현하는 클래스와 람다 인스턴스에 해당하는 객체를 만들 필요가 없어진다.
- 일반 람다 표현식으로는 하지 못하는 non-local return 같은 기능도 활용할 수 있다. (non-local return은 뒤에서 설명)

### 함수를 인라인으로 선언하지 말아야 하는 경우

람다를 인자로 받는 함수 같은 경우가 아니라 일반 함수 호출은 경우엔 JVM이 이미 강력하게 최적화를 시켜준다.
JIT 컴파일러가 기계어로 변환할 때 캐싱 기법 등을 활용하여 일반 함수 호출에 대한 최적화를 시켜준다.
만약 코틀린 인라이닝을 사용하게 되면 바이트코드 중복이 발생하므로 오히려 성능에 불리하다!

### 인라인 함수를 사용할 때 주의할 점

인라인 함수는 해당 함수의 본문에 해당하는 바이트코드를 호출 지점에 복사하기 때문에 인라인 함수의 코드 크기가 크다면 바이트코드가 상대적으로 매우 커질 수 있으므로 인라인 함수는 최대한 짧게 정의하는 것이 좋다.

코틀린 기본 지원 inline 함수들을 보면 모두 크기가 아주 작다는 사실을 알 수 있다.

```kotlin
fun main() {
  // Closeable을 구현체들은 inline 확장함수인 use를 사용할 수 있다.
  // use 인라이닝 함수는 내부적으로 자원 할당을 해제해주기 때문에
	// 간편히 Closeable 구현체를 사용할 수 있다.
	// 자바의 try-with-resource에 해당한다.
  BufferedReader(FileReader(""))
          .use { doRun(it) }
}

fun doRun(bufferedReader: BufferedReader): List<String> {
  return listOf(bufferedReader.readLine())
}
```

## 고차 함수 안에서 흐름 제어

### 인라인 함수의 non-local return

자신의 상위 스코프의 블록을 반환하게 만드는 것을 non-local return 이라고 부른다.

```kotlin
fun lookForAlice(people: List<Person2>) {
  // 일반적인 for문에서는 발견즉시 for문을 종료하여 함수를 리턴할 수 있다.
  for (person in people) {
    if (person.name == "Alice") {
      println("Found")
      return
    }
  }
  println("Alice is not found")

  // 코틀린은 자바와 다르게 forEach에서도 for문과 같이 return이 가능해진다.
  // 여기서 return은 lookForAlice 함수의 return이 된다.
  // inline 함수가 되어 forEach 구문의 바이트코드가 실제 lookForAlice 본문에 존재하게 되므로
	// 이러한 동작이 가능하다.
  people.forEach {
    if (it.name == "Alice") {
      println("Found")
      return
    }
  }
  println("Alice is not found")
}
```

### 레이블을 활용한 local return

람다 식에서도 local return을 사용할 수 있다. for루프의 break와 비슷한 역할을 한다.
사용 방법은 '레이블'에 해당하는 '@'를 람다식 앞에 붙이면 된다.

단, 람다식의 레이블을 명시하면 함수명을 활용할 수 없다. 그리고 람다 식에는 레이블이 2개 이상 붙을 수 없다.

```kotlin
fun lookForAlice(people: List<Person>) {
	people.forEach label@{ // 람다 식 앞에 레이블을 붙인다.
		if (it.name == "Alice") return@label // return@label은 앞에서 정의한 레이블을 참조
	}
	
	println("Alice might be somewhere") // 항상 이 줄이 출력된다.
}

fun main2() {
  // 레이블은 this에도 적용된다.
  // 레이블을 걸면 일반 this는 외부 참조를 가지게 될 것이다.
  StringBuffer().apply sb@{
    this@sb.append("Hello World")
  }
}
```

그런데 local 반환문은 장황하고, 람다 안에 여러 위치에 return@label이 필요해지면 사용하기 불편해진다.
그래서 코틀린은 코드 블록을 여기저기 전달하기 위한 다른 해법을 제공하며 그것이 바로 **`익명 함수`**이다.

### 익명 함수: 기본적으로 로컬 return

익명함수는 일반 함수와 동일하나 함수 이름이나 파라미터 타입을 생략할 수 있는 차이일 뿐이다.

```kotlin
fun lookForAlice3(people: List<Person2>) {
  people.forEach(fun(person) { // 람다식 대신 익명 함수를 사용한다.
    // return은 가장 가까운 함수를 가리키는데,
		// 이 위치에서 가장 가까운 함수는 익명 함수이다.
    if (person.name == "Alice") return
    println("${person.name} is not Alice")
  })

  // 반환 타입은 명시해줘야 한다.
  people.filter(fun(person): Boolean { return person.age < 30 })

  // 식이 본문인 함수를 활용하면 리턴타입 및 명시적 리턴이 필요없다.
  people.filter(fun(person) = person.age < 30)
}
```

### 람다 함수와 익명 함수의 비교

람다 함수는 기본적으로 논로컬 리턴을 특징으로 하고 익명 함수는 로컬 리턴을 특징으로 한다.

- 람다는 label을 통해 로컬 리턴이 가능하지만 익명 함수는 논로컬 리턴이 불가능하다.
- 익명 함수는 일반 함수와 같아보이지만 사실 람다 식의 문법적 편의일 뿐이다.
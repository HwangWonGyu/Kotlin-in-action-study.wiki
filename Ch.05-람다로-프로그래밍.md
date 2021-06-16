## 람다 식과 멤버 참조

### 람다

다른 함수에 넘길 수 있는 작은 코드 조각

### 람다 식의 문법

```kotlin
 |----파라미터----|   |-본문-|
{ x: Int, y: Int -> x + y  } // 항상 중괄호 사이에 위치함, 화살표로 인자 목록과 람다 본문을 구분
```

### 람다와 컬렉션

```kotlin
fun main() {
  val items = listOf(Item("item1", 10000), Item("item2", 20000))
  println(items.maxByOrNull { it.price }) // 스트림 원소를 it으로 바로 참조 가능하다.
  println(items.maxByOrNull(Item::price)) // 멤버 참조, 메서드 참조도 가능

  // 람다를 변수에 직접 할당할 수 있다.
  val sum = { x: Int, y: Int -> x + y }

  // { println("Hello World") }()
  //  람다를 위와 같이 호출할 수도 있지만 더 간단하게 run 함수를 활용하면 람다 본문을 호출할 수 있다.
  run { println("Hello World") }
}
```

자바와 다르게 코틀린은 람다에서 final이 아닌 변수에 접근이 가능하다.

컴파일러가 특별한 wrapper로 감싸서 참조는 그대로두고 내부의 값을 변경할 수 있도록 해준다.

### 람다를 함수 안에서 정의하기

```kotlin
fun printMessagesWithPrefix(messages: Collection<String>, prefix: String) {
	messages.forEach {
		println("$prefix $it") // 람다 안에서 함수의 "prefix" 파라미터를 사용한다.
	}
}
```

### 변수 포획

```kotlin
fun printProblemCounts(responses: Collection<String>) {
	var clientErrors = 0 // 람다에서 사용할 변수를 정의한다.
	var serverErrors = 0
	responses.forEach {
		if(it.startsWith("4")) {
			clientErrors++ // 람다 안에서 람다 밖의 변수를 변경한다.
		} else if (it.startsWith("5")) {
			serverErrors++
		}
	}
}
```

자바와 달리 람다에서 람다 밖 함수에 있는 파이널이 아닌 변수에 접근할 수 있고, 그 변수를 변경할 수도 있다.

위의 prefix, clientErrors, serverErrors 처럼 람다 안에서 사용하는 외부 변수를 '람다가 포획(capture)한 변수'라고 부른다.

💡 람다를 실행 시점에 표현하는 데이터 구조는 람다에서 시작하는 모든 참조가 포함된 닫힌(closed) 객체 그래프를 람다 코드와 함께 저장해야 한다. 그런 데이터 구조를 **클로저(closure)**라고 부른다. 함수를 쓸모 있는 1급 시민으로 만들려면 포획한 변수를 제대로 처리해야 하고, 포획한 변수를 제대로 처리하려면 클로저가 꼭 필요하다. 그래서 람다를 클로저라고 부르기도 한다. **람다, 무명 함수, 함수 리터럴, 클로저**를 서로 혼용하는 일이 많다.

### 멤버 참조

코틀린에서는 자바 8과 마찬가지로 함수를 값으로 바꿀 수 있다. 이때 이중 콜론(::)을 사용 한다.

```kotlin
val getAge = Person::age
```

::를 사용하는 식을 멤버 참조(member reference)라고 부른다.
멤버 참조는 프로퍼티나 메서드를 단 하나만 호출하는 함수 값을 만들어준다.

최상위에 선언된(그리고 다른 클래스의 멤버가 아닌) 함수나 프로퍼티를 참조할 수도 있다.

```kotlin
fun salute() = println("Salute!")
```

생성자 참조(constructor reference)를 사용하면 클래스 생성 작업을 연기하거나 저장해둘 수 있다.
:: 뒤에 클래스 이름을 넣으면 생성자 참조를 만들 수 있다.

```kotlin
data class Person(val name: String, val age: Int)

val createPerson = ::Person // Person의 인스턴스를 만드는 동작을 값으로 저장한다.
val p = createPerson("Alice", 29)
println(p)
//Person(name=Alice, age=29)
```

확장 함수도 멤버 함수와 똑같은 방식으로 참조할 수 있다.

```kotlin
fun Person.isAdult() = age >= 21
val predicate = Person::isAdult
```

## 컬렉션 함수형 API 예시

```kotlin
fun main() {
  val items = listOf(Item("item1", 10000), Item("item2", 20000))
  items.all { it.price < 10000 } // 모두 만족?
  items.any { it.price < 10000 } // 하나라도 만족?
  items.count { it.price < 10000 } // 카운팅
	// cf. size와 count가 있는데, size는 조건을 만족하는 원소가 들어가는 중간 컬렉션이 생긴다.
	// 따라서 원소 개수만 추적하는 count가 훨씬 효율적이다.

  val itemsList = listOf(items, items)
  val flattedItems = itemsList.flatten() // 단순히 펼치려면 flatten 쓰면된다.
	// flattedItems를 print하면
  // [Item(name=item1, cost=10000), Item(name=item2, cost=20000), Item(name=item1, cost=10000), Item(name=item2, cost=20000)]

  val maps = mapOf(1 to "1", 2 to "2")
  maps.mapValues { it + it } // mapValues 가능 
  maps.mapKeys { it + 1 } // mapKeys 가능
}
```

## 지연 계산(lazy) 컬렉션 연산

map, filter 같은 몇 가지 컬렉션 함수를 살펴봤다. 그런 함수는 결과 컬렉션을 **즉시(eagerly)** 생성한다. 이는 컬렉션 함수를 연쇄하면 매 단계마다 계산 중간결과를 새로운 컬렉션에 임시로 담는다는 말이다. **시퀀스(sequence)** 를 사용하면 중간 임시 컬렉션을 사용하지 않고도 컬렉션 연산을 연쇄할 수 있다.

기본 함수형 API는 지연 계산을 하지 않으므로 지연 계산이 필요하다면 asSequence() or stream()를 사용하면 된다.

```kotlin
fun main() {
  val items = listOf(Item("item1", 10000), Item("item2", 20000))

  // 기본 확장 함수는 지연 계산을 하지 않는다.
  items.filter { it.price < 1000 }
          .map { it.price }

  // 지연 계산을 위해 asSequence를 이용하면된다.
  // - 자바 스트림과 동일하므로 stream을 써도된다. 자바 8 이전의 호환성을 위해 asSequence가 생김
  items.asSequence()
          .filter { it.price < 1000 }
          .map { it.price }
          .toList() // 결과 시퀀스를 다시 리스트로 변환한다.

  // 무한 시퀀스를 만들 수 있다.
  generateSequence(0) { it + 1 }
          .takeWhile { it <= 100 }
          .forEach { println(it) }

  // 확장함수와 무한 시퀀스를 활용하여 부모 파일이 hidden일 때 까지 계속 탐색하도록 함수를 만듬
  fun File.isInsideHiddenDirectory() =
          generateSequence(this) { it.parentFile }
                  // hidden file을 찾으면 멈춘다.
                  .any { it.isHidden }

  File("/Users/Projects/sample/src/main/java/com/example/demo/kotlin/lambda.kt")
          .isInsideHiddenDirectory()
}
```

참고로 시퀀스를 다시 컬렉션으로 돌리는 경우는 인덱스를 사용해 접근하는 등의 다른 API 메서드가 필요한 경우이다.

### 시퀀스 연산 실행: 중간 연산과 최종 연산

```kotlin
                 중간 연산
         |---------| |------------|
sequence.map { ... }.filter { ... }.toList()
                                    |------|
                                     최종 연산
```

중간 연산은 항상 지연 계산 된다. 

```kotlin
listOf(1, 2, 3, 4).asSequene()
								.map { print("map($it) "); it * it }
								.filter { print("filter($it) " ); it % 2 == 0 }
```

map과 filter 변환이 늦춰져서 결과를 얻을 필요가 있을 때(즉, 최종 연산이 호출될 때) 적용된다는 뜻이다.

또한 지연계산은 원소를 한번에 하나씩만 처리하기 때문에 즉시계산처럼 전체 컬렉션에 연산을 적용하는것보다 효율적인 편이다.

💡 지연계산 참고자료

[Kotlin Collections에서 지연 계산(lazy)의 이점을 알아보자.](https://thdev.tech/kotlin/2020/10/06/kotlin_effective_05/)

💡 **자바 스트림과 코틀린 시퀀스 비교**

자바 8을 채택하면 현재 코틀린 컬렉션과 시퀀스에서 제공하지 않는 중요한 기능을 사용할 수 있다. 바로 스트림 연산(map과 filter 등)을 여러 CPU에서 병렬적으로 실행하는 기능이 그것이다.

## 자바 함수형 인터페이스 활용

### 람다 vs 익명 클래스

람다와 익명 클래스는 간결성에서도 차이가 나지만, 재사용에서도 차이가 있다.

익명 클래스는 생성마다 새로운 인스턴스를 만들지만 람다는 재사용한다.

### SAM(Single Abstract Method) 생성자: 람다를 함수형 인터페이스로 명시적 변경

```kotlin
// Runnable 같은 함수형 인터페이스는 SAM 생성자를 활용하자
fun createRunable() = Runnable { println("RUN!") }
val runnable = Runnable { println("RUN!") }
```

함수형 인터페이스의 인스턴스를 반환하는 메서드가 있으면 람다로 반환이 불가능하고 SAM 생성자로 감싸주어야 한다.

## 수신 객체 지정 람다: with와 apply

### 수신 객체 지정 람다(lambda with receiver)

수신 객체를 명시하지 않고 람다의 본문 안에서 다른 객체의 메서드를 호출할 수 있게 하는 것

### with

어떤 객체의 이름을 반복하지 않고도 그 객체에 대해 다양한 연산을 수행할 수 있다면 좋을 것이다. 다양한 언어가 그런 기능을 제공한다. 코틀린도 마찬가지 기능을 제공하지만 언어 구성요소로 제공하지 않고 with라는 라이브러리 함수를 통해 제공한다.

```kotlin
fun buildString(): String {
  return with(StringBuilder()) { // with 활용
    append("Hello")
    append(" ")
    append("World")
    return toString()
  }
}

fun buildString2(): String =
        with(StringBuilder()) { // with 활용
          append("Hello")
          append(" ")
          append("World")
          toString() // 반환 값
        }
```

### apply

apply는 항상 자신에게 전달된 객체(즉, 수신 객체)를 반환한다.

apply는 확장 함수로 정의돼 있다.

```kotlin
fun buildString3(): String =
        StringBuilder().apply {
          append("Hello")
          append(" ")
          append("World")
        }.toString() // 수신 객체를 반환하므로 toString을 호출

class User4() {
  var name: String = ""
    get() {
      TODO()
    }
  var age: Int = 0
    get() {
      TODO()
    }
}

// apply를 통해 빌더처럼 사용 가능
// 객체의 인스턴스를 만들면서 즉시 프로퍼티 중 일부를 초기화해야 하는 경우 유용하다.
fun main() {
  User4().apply {
    name = "DEXTER"
    age = 13
  }
}
```
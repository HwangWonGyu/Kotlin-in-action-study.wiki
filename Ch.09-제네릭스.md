자바와 다르게 코틀린은 raw 타입을 허용하지 않으므로 제네릭 타입의 타입인자를 컴파일러가 알 수 있게 해줘야 한다. 코틀린은 처음부터 제네릭을 도입했기 때문이다.

제네릭의 기본적인 특징은 자바랑 대부분 동일하다.

```java
// Java raw type

// Raw 타입은 generic 클래스 혹은 인터페이스에 타입인자가 없는 것을 말한다.
public class Box<T> {
    public void set(T t) { /* ... */ }
    // ...
}

// Box의 매개변수화된 타입을 만들면서, 타입매개변수 T에 해당하는 Integer를 타입인자로 제공하였다.
Box<Integer> intBox = new Box<>();

// 타입인자가 생략된 경우 Box의 Raw 타입을 만들수 있다.
Box rawBox = new Box();

// 자바는 맨 처음에 제네릭 지원이 없었고 자바 1.5에 뒤늦게 제네릭을 도입했기 때문에
// 이전 버전과 호환성을 유지하기 위해 타입 인자가 없는 제네릭 타입(raw)을 허용한다.
```

## 제네릭 타입 파라미터

### 타입 파라미터 제약

```kotlin
// Kotlin

// 타입 파라미터에 여러 제약을 가할 수 있다.
// T 타입은 반드시 CharSequence와 Appendable을 구현한 구현체여야 한다.
fun <T> ensureTrailing(seq: T)
        where T : CharSequence, T : Appendable {
    if (!seq.endsWith('.')) {
        seq.append('.')
    }
}

// 타입파라미터는 nullable하므로 null 불가능하게 막을 수 있다.
fun <T : Any> test(t: T): Nothing = TODO()
```

## 실행 시 제네릭스의 동작: 소거된 타입 파라미터와 실체화된 타입 파라미터

### 런타임의 제네릭: 타입 검사와 캐스트

코틀린도 자바와 동일하게 런타임엔 타입 파라미터 정보는 제거된다.
즉, 런타임에 타입 정보가 제거되므로 런타임에 제네릭 타입에 대한 검사는 불가능하다.

예를 들어 자바에선 타입을 검사할 때**`stringList is List`**와 같이 제네릭 타입을 제외하고 검사하지만
코틀린은 제네릭 클래스에 반드시 제네릭 타입을 명시해야 한다.

**`stringList is List<*>`**와 같이 스타 프로젝션(star projection)을 활용할 수 있으며 런타임에 타입 정보를 알 수 있도록 **inline, reified**를 활용하면 **`stringList is List<String>`**와 같이 타입 검사가 가능하다.

(스타 프로젝션에 대해서는 뒤에서 더 자세히 다룬다.)

### 실체화한 타입 파라미터를 사용한 함수 선언

제네릭 클래스건 함수건 런타임엔 타입이 소거되어 확인이 불가능하지만, 인라인 함수의 타입 파라미터는 실체화시킬 수 있다.

```kotlin
// inline 함수와 reified를 활용하면 '실체화'된 타입으로 취급할 수 있다.
// reify : 실체화
inline fun <reified T> isA(value: Any) = value is T

fun main() {
    println(isA<String>(1)) // false
    println(isA<String>("1")) // true

    // 실체화된 타입을 활용할 수 있는 예(원하는 타입의 원소만 가져옴)
    val items = listOf(1, "2", 3)
    println(items.filterIsInstance<Int>())
}
```

### **왜 인라인 함수에서만 실체화된 타입을 쓸 수 있을까?**

컴파일러는 인라인 함수의 바이트코드를 해당 함수를 호출한 모든 곳에 복사하여 삽입하는데
이 때 컴파일러는 실체화된 타입 인자를 통해 함수를 호출하는 곳에서의 정확한 타입을 알 수 있게 해준다.

자바에서는 inline 함수도 보통의 함수처럼 호출하므로 reified를 사용하는 inline 함수를 호출할 수 없다.

실체화한 타입 파라미터가 있는 함수는 타입 인자를 바이트코드에 넣기 위해 일반 함수보다 더 많은 작업이 필요하고 이를 위해 반드시 inline이 가능해야 한다.

### 실체화한 타입으로 클래스 참조하기

실체화한 타입 파라미터는 타입 검사, 리플렉션 등으로 사용할 순 있지만
해당 인스턴스를 생성하거나, 동반 객체 메서드를 호출하는 등의 작업은 불가능하다.

```kotlin
// class에 대한 정보를 파라미터로 받음
fun <T> printClass(clazz: Class<T>) = println(clazz)

// 실체화를 통해 타입 정보를 타입 파라미터로 받아서 활용할 수 있음
inline fun <reified T> printClassUsingReified() = printClass(T::class.java)

fun main() {
    printClass(Integer::class.java)
    printClassUsingReified<Integer>()
}

// class java.lang.Integer
// class java.lang.Integer
```

## 변성: 제네릭과 하위 타입

변성(variance)[공변성, 무공변성, 반공변성] 개념은
List<String>와 List<Any>와 같이 기저 타입(base type)이 같고 타입 파라미터가 다른 여러 타입이
서로 어떤 관계가 있는지 설명하는 개념으로  제네릭을 제대로 활용하기 위해 꼭 필요하다.

### 변성이 있는 이유: 인자를 함수에 넘기기

```kotlin
fun addContent(list: MutableList<Any>) {
  list.add(1)
}

fun main() {
  val strings = mutableListOf("a")
  // String은 Any의 하위타입이므로
	// List<Any>를 받는 함수 파라미터에 List<String>을 넘겨줄 수 있을것 같지만 
  // 실제 addContent 함수에서 처럼 Integer 타입이 추가될 수 있어서
	// 런타임 에러가 발생해 타입 안전성을 보장해줄 수 없으므로 컴파일이 불가능하다.
  addContent(strings)  // ## 컴파일 에러 ##
}
```

strings가 addContent의 파라미터로 들어가기 위해선
일반적인 함수 호출 방식에 따라 MutableList<String>이 MutableList<Any>의 하위 타입이 되어야 한다.

코틀린에서 T는 T?의 하위 타입이다.
즉 한 클래스에 두 가지 타입(nullable type, not nullable type)이 존재한다.

### 공변성(covariance): 하위 타입 관계를 유지

A가 B의 하위 타입일 때 Service<A>가 Service<B>의 하위 타입이라면 이는 공변성을 가진다.

**제네릭은 기본적으로 무공변성(invariance)을 지니기 때문에** MutableList<Any>을 기대하는 곳에 MutableList<String>을 넣을 수 없다. (하위 타입이 아니기 때문에)

하지만 코틀린은 타입 파라미터에 **`out`**이라는 명령어를 통해 타입 파라미터가 공변성을 가지도록 할 수 있다.

```kotlin
open class Animal
class Cat : Animal()
class Dog : Animal()

// out을 붙여 공변성을 지니게 하면 타입 안전성을 위해 해당 클래스는
// 타입 파라미터를 오직 out 위치(생산, produce)에 둘 수 있다.
class Herd<out T : Animal> {
  // T가 out 위치에 있으므로 가능. 해당 타입을 읽어 반환하는건 가능하다.
  fun getTypeParameter(): T = TODO()

  // T가 in 위치에 있으므로 에러 발생. 소비(consume, 쓰기)는 불가능
  // 공변성을 제공하게 되면 Herd<T>는 하위 타입인 Herd<Dog> or Herd<Cat>도 가능해진다. 
  // ## 만약 add 메서드를 사용할 수 있게 되면
	// Herd<Cat>인 인스턴스에서 add(t: Dog)가 호출될 수 있고 
	// Dog는 Cat이 될 수 없어 런타임 에러를 발생시킬 수 있다. ## 
  // fun add(t: T) = TODO()
}

// Head<Dog> or Herd<Cat>이 오더라도
// Head<>엔 소비하는 코드가 없고 오직 생산하는 코드만 있으므로 문제가 되지 않는다.
// - Dog이던 Cat이던 결국 상위 타입인 Animal이 될 수 있기 때문에 런타임 에러를 유발하지 않는다.
fun feedAll(animalHerd: Herd<Animal>) {
  for (animal in animalHerd.animals) {
    TODO()
  }
}

fun catTest(catHerd: Herd<Cat>) {
    // out을 지정해 공변성을 가지도록 하였으므로
		// Herd<Cat>은 Herd<Animal>의 하위 타입이 되어 호출이 가능하다.
    feedAll(catHerd)
}
```

out 키워드를 붙이면 공변성은 제공해주나 이를 보장하기 위해 내부에서 타입 파라미터를 소비하는건 불가능하다.
List는 읽기 전용이므로 내부에서 요소를 소비할 일이 없기 때문에 out을 붙여 공변성을 보장해주도록 했다.
그래서 MutableList<>와 달리 List<>는 공변성을 제공한다.

변성(variance)은 코드에서 위험할 여지가 있는 함수를 호출하지 못하게 만들어 제네릭 타입의 안전성을 제공한다.
out 키워드는 내부에서 소비를 막아 공변성을 제공 하더라도 제네릭 타입을 안전하게 사용할 수 있음을 보장한다.

💡 **생산, 소비 개념**

만약 파라미터로 넘어가는 "이 놈" 이 값을 뱉어내는 놈이다. -> 값을 생산하는 놈이다.

만약 파라미터로 넘어가는 "이 놈" 은 값을 뱉지는 않고, 되려 가져가는 놈이다. -> 값을 소비만 하는 놈이다.

### 반공변성(contravariance): 뒤집힌 하위 타입 관계

```kotlin
interface Comparator<in T> {
  /**
   * - 반공변하므로 Comparator<String>를 파라미터로 가지는 메서드에
	 * Comparator<Any>가 전달될 수 있고
   * compare 메서드에 String 타입이 전달될 것이다.
   * - String은 Any의 하위타입이므로
	 * compare(e1: Any, e2: Any)에 String이 타입이 전달되어 사용이 가능하다.
   */
  fun compare(e1: T, e2: T): Int

  /** T가 out 위치에 있으므로 컴파일 에러 발생.
   *  - 현재 Comparator는 반공변성을 제공하므로
	 * Comparator<Any>는 Comparator<String>의 하위 타입이 되어
	 * Comparator<String>를 파라미터로 가지는 메서드에 Comparator<Any>를 전달할 수 있다.
   *  - 만약 해당 메서드에서 Comparator<Any>가 전달되었는데 get()을 호출하게 되면
   * String인 T가 반환되어야 한다.
   * -하지만 실제론 Any이기 때문에 하위 타입인 String으로 반환이 불가능하다.
   */
  // fun get(): T
}

class StringComparator: Comparator<String> {
  override fun compare(e1: String, e2: String): Int {
    TODO("Not yet implemented")
  }
}

class AnyComparator: Comparator<Any> {
  override fun compare(e1: Any, e2: Any): Int {
    TODO("Not yet implemented")
  }
}

// Comparator<String>를 파라미터로 가지지만 반공변성을 가지므로 Comparator<Any>가 올 수 있다.
fun test(comparator: Comparator<String>) {
  comparator.compare("1", "2")
}

fun main() {
  val stringComparator = StringComparator()
  test(stringComparator)

  // Comparator는 반공변성을 가지므로 Comparator<Any>는 Comparator<String>의 하위타입이 되어 test 메서드를 호출할 수 있다.
  val anyComparator = AnyComparator()
  test(anyComparator)
}
```

### 사용 지점 변성: 타입이 언급되는 지점에서 변성 지정

위에서 사용한 out, in 방식은 **선언 지점 변성**이라고 하며 클래스 선언 시 변성을 지정하면 모든 장소에 영향을 끼치므로 편리하다.

하지만 자바에서는 제네릭 클래스를 사용할 때마다 필요하다면 와일드 카드를 통해 직접 변성을 정의해야 하며 이를 **사용 지점 변성**이라고 한다.

```java
public interface Stream<T> extends BaseStream<T, Stream<T>> {
    <R> Stream<R> map(Function<? super T, ? extends R> mapper);
}
```

자바는 사용 지점 변성이기 때문에 위와 같이 Function을 사용하는 모든곳에서 직접 변성을 지정해야 한다.

```kotlin
// 코틀린도 사용 지점 변성을 지원한다.
// 만약 클래스 에서 이미 변성이 지정되어 있다면 따로 사용 지점 변성을 하지 않아도 된다.
// 사용 지점 변성은 자바와 동일하기 때문에
// out T -> ? extends T, in T -> ? super T와 동일하다.
fun<T> copyData(source: MutableList<out T>,
                destination: MutableList<in T>) {
    for (item in source) {
        destination.add(item)
    }
}
```

### 스타 프로젝션: 타입 대신 *

자바의 와일드 카드와 동일하게 생각하면 된다.

Service<*>는 사실 Service<out Any?>로 동작한다고 할 수 있다.

*는 어떤 타입을 넣을 지 정확히 모르지만 제네릭 안전성을 위해선 오직 out만 가능하다.

스타 프로젝션은 자바 와일드 카드처럼 타입의 데이터를 읽기만하지만 어떤 타입인지 알 필요 없을 때 일반 제네릭 타입 파라미터보다 간결하게 사용할 수 있다.
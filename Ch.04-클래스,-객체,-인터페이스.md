## 클래스 계층 정의

### 코틀린 인터페이스

자바 8 인터페이스와 비슷하다.

코틀린 인터페이스 안에는 추상 메서드뿐 아니라 구현이 있는 메서드도 정의할 수 있다.
(이는 자바 8의 디폴트 메서드와 비슷하다.)

다만 인터페이스에는 아무런 상태(필드)도 들어갈 수 없다.

```kotlin
interface Clickable {
    // 일반 메서드 선언
		fun click()

    // 자바 디폴트 메서드 같이 구현 정의 가능. (상태를 가질 순 없다.)
		// 따라서 Clickable 인터페이스를 구현하는 클래스에서는
		// showOff 함수를 꼭 오버라이드할 필요는 없다
    fun showOff() = println("Clickable Interface")
}

// 구현, 상속은 :로 표현한다.
class Button : Clickable {
    override fun click() { // 자바의 @Override 애노테이션과 비슷한 override 변경자
        TODO("Not yet implemented")
    }
}
```

자바와 달리 코틀린에서는 override 변경자를 꼭 사용해야 한다.

override 변경자는 실수로 상위 클래스의 메서드를 오버라이드하는 경우를 방지해준다.

### open, final, abstract 변경자: 기본적으로 final

- 취약한 기반 클래스(fragile base class)

    하위 클래스가 기반 클래스에 대해 가졌던 가정이 기반 클래스를 변경함으로써 깨져버린 경우게 생긴다.
    자신을 상속하는 방법에 대해 정확한 규칙을 제공하지 않는다면, 그 클래스의 클라이언트는 기반 클래스를 작성한 사람의 의도와 다른 방식으로 메서드를 오버라이드할 위험이 있다.
    모든 하위 클래스를 분석하는 것은 불가능하므로 기반 클래스를 변경하는 경우 하위 클래스의 동작이 예기치 않게 바뀔 수도 있다는 면에서 기반 클래스는 '취약'하다.

위 문제를 해결하기 위해 'Effective Java' 책에서는 다음과 같은 조언을 한다.

> '상속을 위한 설계와 문서를 갖추거나, 그럴 수 없다면 상속을 금지하라'

웬만하면 final로 만들라는 뜻이다.

코틀린도 이 철학을 따르는데, 기본적으로 final 이지만 상속을 허용하려면 클래스 앞에 open 변경자를 붙여야 한다. 오버라이드를 허용하고 싶은 메서드나 프로퍼티 앞에도 open 변경자를 붙여야 한다.

```kotlin
open class RichButton : Clickable {
	fun disable() {} // 이 함수는 final이다.

	open fun animate() {} // 이 함수는 열려있다.

	override fun click() {} // 이 함수는 열려있는 메서드를 오버라이드 한다.
	// 오버라이드한 메서드는 기본적으로 열려있다.

	// final override fun click() {}
	// 여기 있는 "final"은 쓸데 없이 붙은 중복이 아니다.
	// "final"이 없는 "override" 메서드나 프로퍼티는 기본적으로 열려있다.
}
```

abstract는 자바와 동일하게 추상 메서드를 의미한다.

인터페이스 멤버의 경우 final, open, abstract를 사용하지 않는다.

인터페이스 멤버는 항상 열려 있으며 final로 변경할 수 없다.

인터페이스 멤버에게 본문이 없으면 자동으로 추상 멤버가 되지만, 그렇더라도 따로 멤버 선언 앞에 abstract 키워드를 덧붙일 필요가 없다.

### 스마트 캐스트와 상속

이전에 스마트 캐스팅을 위해선 클래스의 프로퍼티가 val이면서 커스텀 접근자를 구현하지 않아야 가능하다고 했다.

이는 클래스에도 적용되기 때문에 만약 클래스가 open되어 있다면 스마트 캐스트는 불가하다.

### 가시성 변경자: 기본적으로 공개(public)

가시성 변경자(visibility modifier)는 코드 기반에 있는 선언에 대한 클래스 외부 접근을 제어한다.
어떤 클래스의 구현에 대한 접근을 제한함으로써 그 클래스에 의존하는 외부 코드를 깨지 않고도 클래스 내부 구현을 변경할 수 있다.

public, internal, private, protected의 가시성 변경자가 존재하며 protected를 제외하곤 최상위에 선언도 가능하다.

**코틀린의 가시성 변경자와 자바**

public, protected, private은 자바의 바이트코드 안에서 그대로 유지된다.
하지만 private class같이 자바에서 구현이 불가능한 것들은 private 클래스를 패키지-전용 클래스로 컴파일한다.

자바의 기본 가시성인 패키지 전용(package-private)은 코틀린엔 없다. 그래서 등장한게 internal 변경자이다.
internal은 '모듈 내부에서만 볼 수 있음' 이라는 뜻이다. 여기서 모듈이란 한 번에 한꺼번에 컴파일되는 코틀린 파일들을 의미한다. 인텔리J나 이클립스, 메이븐, 그레이들 등의 프로젝트가 모듈이 될 수 있고, 태스크가 한 번 실행될 때 함께 컴파일되는 파일의 집합도 모듈이 될 수 있다.

internal 변경자도 자바에서 지원되지 않는 변경자이므로 바이트코드상으론 public이 된다.
그러므로 자바에서 접근이 가능하지만 internal 멤버의 이름을 의도적으로 바꾸어 외부에서 사용을 하기 어렵게 컴파일한다.

```kotlin
interface Focusable {
  fun showOff() = println("I`m Focusable showOff")
}

internal open class TalkativeButton : Focusable {
  private fun yell() = println("yell")
  protected fun whisper() = println("whisper")
}

// 확장하려는 클래스가 internal이므로 가시성이 수준이 같거나 더 낮아야 한다.
internal fun TalkativeButton.giveSpeech() {
//    yell()  private이므로 호출 불가
//    whisper()  자바와 다르게 protected는 오직 하위 클래스에서만 사용 가능
							// 자바는 같은 패키지 안이라면 접근할 수 있다. 
}
```

### 내부 클래스와 중첩된 클래스: 기본적으로 중첩 클래스

코틀린의 중첩 클래스는 명시적으로 요청하지 않는 한 바깥쪽 클래스 인스턴스에 대한 접근 권한이 없다는 점이다.

```kotlin
class Outer {
    class Inner1 {
        // 코틀린은 기본이 자바의 static 클래스처럼 외부의 참조가 없는 중첩 클래스이다.
        // fun test() = this@Outer 외부 참조가 없으니 불가능 
    }
    
    // 바깥쪽 클래스에 대한 참조를 포함하게 만들고 싶을때 
		// inner를 명시적으로 붙여줘야 한다.    
		inner class Inner2 {
        fun test() = this@Outer // 바깥쪽 클래스인 Outer 참조에 접근
    }
}
```

### 봉인된 클래스: 클래스 계층 정의 시 계층 확장 제한(sealed)

상위 클래스에 sealed 변경자를 붙이면 그 상위 클래스를 상속한 하위 클래스 정의를 제한할 수 있다. sealed 클래스의 하위 클래스를 정의할 때는 반드시 상위 클래스 안에 중첩시켜야 한다.

```kotlin
// 계층 확장 제한을 가능하게 해주는 봉인 클래스
// (자신의 외부에 자신을 상속한 클래스를 둘 수 없음)
sealed class Expr2 {
    class Num(val value: Int) : Expr2()
    class Sum(val left: Expr2, val right: Expr2) : Expr2()
}

// 봉인 클래스를 활용하면 when절에서 else를 사용하지 않아도 된다.
// 새로운 중첩 클래스가 생겼을 때 해당 클래스에 대해
// when절을 구현하지 않으면 컴파일 에러가 발생한다.
fun eval2(e: Expr2): Int =
        when (e) {
            is Expr2.Num -> TODO()
            is Expr2.Sum -> TODO()
        }
```

## 뻔하지 않은 생성자와 프로퍼티를 갖는 클래스 선언

### 클래스 초기화: 주 생성자와 초기화 블록

코틀린 클래스의 생성자는 크게 주 생성자와, 부 생성자로 구분할 수 있다.
주 생성자는 클래스 본문이 아닌 괄호 안에서 정의, 부 생성자는 클래스 본문 안에서 정의한다.

또한 초기화 블록을 통해 초기화 로직을 추가할 수 있다.

```kotlin
// 주 생성자
// 이 앞에 별다른 애노테이션이나 가시성 변경자가 없다면 constructor를 생략해도 된다.
open class User (val name: String) {}

// 위를 풀어쓰면 아래와 같다.
class User2 constructor(_name: String) {
    val name: String
    init {
		// 초기화 블록, 클래스의 객체가 만들어질 때(인스턴스화될 때) 실행될 초기화 코드가 들어간다.
	  // 초기화 블록은 주 생성자와 함께 사용된다.
		// 주 생성자는 제한적이기 때문에 별도의 코드를 포함할 수 없으므로 초기화 블록이 필요하다. 
	     name = _name
    }
}

// 부모의 생성자 호출은 아래와같이 가능하며 괄호를 붙여 부모 클래스 생성자를 호출해줘야 한다.
class SubUser(name: String) : User(name)
```

constructor 키워드는 주 생성자나 부 생성자 정의를 시작할 때 사용한다.

init 키워드는 초기화 블록을 시작한다.

### 부 생성자: 상위 클래스를 다른 방식으로 초기화

```kotlin
open class View { // 주 생성자를 선언하지 않았다.
	constructor(ctx: Context) { // 부 생성자, constructor 키워드로 시작한다.
		// 코드
	}

	constructor(ctx: Context, attr: AttributeSet) { // 부 생성자
		// 코드
	}
}

class MyButton : View {
	constructor(ctx: Context)
		: super(ctx) { // 상위 클래스의 생성자를 호출
			// ...
		}

	constructor(ctx: Context, attr: AttributeSet)
		: super(ctx, attr) { // 상위 클래스의 생성자를 호출
			// ...
		}
}
```

### 인터페이스에 선언된 프로퍼티 구현

인터페이스에서 상태를 가질 순 없지만 추상 프로퍼티 정의가 가능하다.

```kotlin
interface Member {
	// name을 얻을 수 있는 방법을 반드시 구현해야 한다.
  val name: String

  // 다른 프로퍼티를 활용하여 커스텀 접근자를 가지는 프로퍼티를 구현할 수는 있다.
	// (상태를 가지면 안되므로 뒷받침하는 필드[Backing Field]가 존재 안함)
  val listCharName: Char
    get() = name.lastChar
}

// 추상 프로퍼티는 반드시 구현되어야 한다.
class PrivateMember(override val name: String) : Member {}
```

```kotlin
interface User {
	val nickname: String
}

class PrivateUser(override val nickname: String) : User
// 주 생성자에 있는 프로퍼티
// User의 추상 프로퍼티를 구현하고 있으므로 override를 표시해야 한다.

class SubscribingUser(val email: String) : User {
    override val nickname: String
				// 뒷받침하는 필드[Backing Field]에 값을 저장하지 않고 매번 이메일 주소에서 별명을 계산해서 반환
        get() = email.substringBefore('@') // 커스텀 게터
}

class FacebookUser(val accountId: Int) : User {
    override val nickname = getFacebookName(accountId) // 프로퍼티 초기화 식
		// 객체 초기화하는 단계에 한 번만 getFacebookName을 호출하게 설계
		// 객체 초기화 시 계산한 데이터를 뒷받침하는 필드[Backing Field]에 저장했다가 불러옴
		// getFacebookName 함수는 다른곳에 정의돼있다고 가정
}
```

인터페이스에는 추상 프로퍼티 뿐 아니라 게터와 세터가 있는 프로퍼티를 선언할 수도 있다. 물론 그런 게터와 세터는 뒷받침하는 필드를 참조할 수 없다. (뒷받침하는 필드가 있다면 인터페이스에 상태를 추가하는 셈인데 인터페이스는 상태를 저장할 수 없다.)

### 게터와 세터에서 뒷받침하는 필드[Backing Field]에 접근

프로퍼티는 값을 직접 저장하는 프로퍼티와 커스텀 접근자를 활용해 매번 새로운 값을 계산하는 프로퍼티가 존재한다.
이 두가지 방법을 조합하여 값이 변경할 때 이전 값과 현재 저장할 값을 이용하여 원하는 로직을 수행하도록 할 수 있다.
이를 위해 접근자 안에서 해당 프로퍼티의 Backing field에 접근할 수 있어야 한다.

```kotlin
class User(val name: String) {
    var address: String = "unspecified"
        set(value: String) {
            println("""
                Address was changed for $name:
                "$field" -> "$value".""".trimIndent())
            field = value // field라는 특별한 식별자를 통해 Backing Field 값 쓰기
        }
}

fun main(args: Array<String>) {
    val user = User("Alice")
    user.address = "Elsenheimerstrasse 47, 80687 Muenchen"
		// Backing Field 값(이전값) : unspecified, 새로운 값 : Elsenheimerstrasse 47, 80687 Muenchen
}

```

### **클라이언트 입장에서의 Backing Field**

해당 프로퍼티를 사용하는 클라이언트 입장에서는 Backing Field에 대해 알 필요가 없다.
디폴트 접근자로 구현을 하더라도 코틀린 내부적으로 Backing Field를 생성해주기 때문이다.
단, 직접 커스텀 접근자를 구현하였는데 거기서 Backing Field를 사용하지 않으면 Backing Field는 존재하지 않게 된다.

### 접근자의 가시성 변경

```kotlin
class LengthCounter {
    var counter: Int = 0
        private set // 이 클래스 밖에서 이 프로퍼티의 값을 바꿀 수 없다.

    fun addWord(word: String) {
        counter += word.length
    }
}
```

## 컴파일러가 생성한 메서드: 데이터(data) 클래스와 클래스 위임

### 데이터 클래스

JVM언어에서는 hash 컬렉션의 사용 방식으로 인해 equals, hashCode를 반드시 동시에 알맞게 구현해줘야 하는 규칙이 있다. 최적화를 위해 hashCode로 비교 후 equals로 한번 더 비교하기 때문이다.

```kotlin
class Client(val name: String, val postalCode: Int) {
    override fun equals(other: Any?): Boolean {
        if (other == null || other !is Client)
            return false
        return name == other.name &&
               postalCode == other.postalCode
    }
    override fun toString() = "Client(name=$name, postalCode=$postalCode)"
}

fun main(args: Array<String>) {
    val processed = hashSetOf(Client("Alice", 342562))
    println(processed.contains(Client("Alice", 342562)))
}

// false
// HashSet은 원소를 비교할 때 비용을 줄이기 위해 먼저 객체의 해시 코드를 비교하고
// 해시 코드가 같은 경우에만 실제 값을 비교한다.

override fun hashCode() : Int = name.hashCode() * 31 + postalCode
```

그런데, 이런 보일러 플레이트(최소한의 변경으로도 여러 곳에 재사용되며 반복적으로 비슷한 형태를 띄는 코드) 같은 메서드들을 자동 구현해주는 data class가 존재한다!

```kotlin
**data class User(val name: String) // data!!**
```

단, 주 생성자 밖에 정의된 프로퍼티는 equals나 hashCode를 계산할 때 고려의 대상이 아니라는 사실에 유의해야 한다.

💡 **코틀린의 == 연산자**

두 객체를 비교하는 기본적인 방법이다. 내부적으로는 equals를 호출하므로 클래스가 equals를 오버라이드하면 ==를 통해 안전하게 그 클래스의 인스턴스를 비교할 수 있다.
참조 비교를 위해서는 === 연산자를 사용할 수 있다.

**copy() 메서드**

데이터 클래스 인스턴스를 불변 객체로 쉽게 활용할 수 있게 코틀린 컴파일러는 한 가지 편의 메서드인 copy()를 제공한다. 이는 객체를 복사하면서 일부 프로퍼티를 바꿀 수 있게 해준다.
객체를 메모리상에서 직접 바꾸는 대신 복사본을 만드는 편이 더 낫다.
원본과 다른 생명주기를 가지며, 복사를 하면서 일부 프로퍼티 값을 바꾸거나 복사본을 제거해도 원본을 참조하는 다른 부분에 전혀 영향이 없다.

```kotlin
class Client(val name: String, val postalCode: Int) {
	...
	fun copy(name: String = this.name,
						postalCode: Int = this.postalCode) = 
			Client(name, postalCode)
}

val lee = Client("이이이", 4122)
println(lee.copy(postalCode = 4000)
// Client(name=이이이, postalCode=4000)
```

### 클래스 위임(class delegation) : by 키워드

상속을 하지 않고 클래스에 새로운 동작을 추가하기 위해선 주로 **데코레이터 패턴**을 활용한다.
데코레이터 패턴을 위해선 동일한 인터페이스를 구현해야하고, 관련되지 않은 모든 동작도 하나씩 위임해줘야 한다. 코틀린은 언어적으로 이러한 위임을 간편히 할 수 있도록 제공해준다.

```kotlin
// 직접 구현하지 않으면 innerList로 전부 위임하도록 해준다.
class DelegatingCollection<T>(innerList: Collection<T> = ArrayList<T>())
			: Collection<T> by innerList {
    override fun isEmpty(): Boolean {
        TODO("Not yet implemented") // 이 메서드는 새로운 구현을 제공한다.
    }
```

## object 키워드: 클래스 선언과 인스턴스 생성

object 키워드는 클래스 선언과 동시에 인스턴스를 생성하여 싱글톤을 보장해준다.

아래는 object 키워드를 사용하는 여러 상황이다.

- 객체 선언(object declaration)은 **싱글턴**을 정의하는 방법 중 하나다.
- **동반 객체(companion object)**는 인스턴스 메서드는 아니지만 어떤 클래스와 관련 있는 메서드와 팩토리 메서드를 담을 때 쓰인다. 동반 객체 메서드에 접근할 때는 동반 객체가 포함된 클래스의 이름을 사용할 수 있다.
- 객체 식은 자바의 **익명 내부 클래스** 대신 쓰인다.

```kotlin
// 싱글톤이면 충분한 것들에서 유용하게 사용된다.
object StringComparator : Comparator<String> {
    override fun compare(o1: String?, o2: String?): Int {
        TODO("Not yet implemented")
    }
}

data class Person(val name: String) {
    //  중첩(nested) 객체로도 사용하며 외부에서 정적 메서드를 호출하는 것처럼 접근이 가능해진다.
    object NameComparator : Comparator<String> {
        override fun compare(o1: String?, o2: String?): Int {
            TODO("Not yet implemented")
        }

    }
}
```

### 동반 객체: 팩토리 메서드와 정적 멤버가 들어갈 장소

코틀린은 클래스 내부에서 static 메서드를 제공해주지 않는다. 최상위 함수와 객체 선언이 가능해서이다.
하지만 최상위 함수의 경우 상황에 따라 클래스 내부에 private 접근자로 접근하기 위해 클래스 내부에 구현되어야 할 필요가 있다.
이런경우 동반 객체를 활용하여 private 접근자에 접근이 가능하도록 할 수 있다.

**최상위 함수** - static 메서드를 대신할 수 있는 함수

**객체 선언** - 최상위 함수가 접근할 수 없는 클래스 내에 private 멤버 변수에 접근할 때 사용하는 객체

클래스 안에 정의된 객체 중 하나에 companion 이라는 특별한 표시를 붙이면 그 클래스의 동반 객체로 만들 수 있다. 단, companion object (동반 객체)는 클래스 내에 하나만 생성할 수 있다.

```kotlin
class BUser private constructor(val name: String) {
    companion object {
        // private 생성자로 접근가능, 사용처에선 static 메서드처럼 호출 가능!
        fun newUser(name: String) = BUser(name)
    }
}

// 동반객체도 인터페이스를 구현하여 다형성을 활용할 수 있다.
interface JSONFactory<T> {
    fun fromJSON(jsonText: String): T
}

class CUser(val name: String) {
    // 동반 객체도 인터페이스를 구현할 수 있다.
    companion object : JSONFactory<CUser> {
        override fun fromJSON(jsonText: String): CUser {
            TODO("Not yet implemented")
        }
    }
}

fun <T> loadFromJSON(factory: JSONFactory<T>): T {
    TODO()
}

fun main() {
    // 동반 객체가 구현한 인터페이스를 파라미터로 가지는 메서드에 CUser를 넘겨 다형성 활용 가능
    loadFromJSON(CUser)
}
```

### 객체 식 : 익명 내부 클래스

```
interface Sender {
    fun send()
}

fun sendSend(sender: Sender) = sender.send()

fun main() {
    sendSend(object : Sender {
        override fun send() {
          TODO("Not yet implemented")
        }
    })
}
```
object : className() {} 로 익명 내부 클래스를 정의할 수 있다.
주로 메서드에 넘겨줄 객체를 즉시 생성할 때 사용된다.
이 경우 object는 싱글톤을 보장하지 않는다. 호출될 때 마다 새로운 object를 생성한다. 


***


**추가** **참고자료**

[https://pompitzz.github.io/blog/Kotlin/kotlinInAction.html#컬렉션-함수형-api](https://pompitzz.github.io/blog/Kotlin/kotlinInAction.html#%E1%84%8F%E1%85%A5%E1%86%AF%E1%84%85%E1%85%A6%E1%86%A8%E1%84%89%E1%85%A7%E1%86%AB-%E1%84%92%E1%85%A1%E1%86%B7%E1%84%89%E1%85%AE%E1%84%92%E1%85%A7%E1%86%BC-api)

[https://jaejong.tistory.com/105](https://jaejong.tistory.com/105)
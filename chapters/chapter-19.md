# 19장. 가상성 (Virtuality)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 19장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 19`)를 그대로 옮겼고, 코드 안의 설명 주석은 한국어로 번역했습니다.

16장에서 보았듯이, 한때 직관적으로 분명했을 상등 개념이 클래스가 관련될 때 다소 흐려집니다. 상속은 상등과 대입에 관한 자체적인 문제를 일으킵니다. 상속으로 관련된 클래스들은 서로 어느 정도 동등할까요?

C# 같은 객체 지향 언어는 가상 메서드(virtual method)의 편리함과 다재다능함으로 정점에 이르는, 상속과 관련된 몇 가지 흥미로운 기능을 제공합니다.

이 기능들 중 가장 기본적인 것은 변환과 관련됩니다. 특히 C#은 임의의 객체에서 임의의 조상 형식(ancestral type)으로의 암시적 변환을 제공합니다. 이 변환을 탐구하기 위해, 앞 장의 `ExtendedDate` 클래스를 예로 사용하겠습니다. 기억하겠지만, 이 클래스는 17장의 `Date` 클래스로부터 파생했고, `Date` 클래스는 암묵적으로 `System.Object`(C# 키워드 `object`로도 알려진)로부터 파생합니다. `object`와 `Date` 모두 `ExtendedDate`의 조상 형식입니다.

이 코드는 `ExtendedDate` 형식의 객체를 생성합니다:

```csharp
ExtendedDate exdt = new ExtendedDate();
```

C#은 `exdt`에서 임의의 조상 형식의 객체로의 암시적 변환을 제공합니다. 이는 `exdt`를 `Date` 형식으로 선언된 객체에 대입할 수 있다는 뜻입니다:

```csharp
Date dt = exdt;
```

이 문장으로 새 객체가 생성되지 않습니다. 우리가 다루는 유일한 객체는 앞 문장의 `new` 식으로 생성되었습니다. 그 식은 힙에 `ExtendedDate` 형식의 객체를 생성하고 그것에 대한 참조를 반환했습니다. 이제 `dt` 변수는 같은 객체를 참조합니다. 이 식은 `true`를 반환합니다:

```csharp
exdt == dt
```

C#은 두 가지 이유로 `ExtendedDate` 형식에서 `Date` 형식으로의 변환을 허용합니다.

첫째, `ExtendedDate` 형식의 객체와 `Date` 형식의 객체는 참조이고, 모든 참조는 같은 크기입니다. 컴파일러는 `exdt`와 `dt` 모두를 위해 스택에 공간을 예약했고, 두 경우 모두 이 공간은 참조를 저장하기에 충분합니다. 참조를 스택의 한 슬롯에서 다른 슬롯으로 복사하는 데 실용적인 문제가 없습니다.

둘째, 이 특정 경우 C#은 `ExtendedDate`가 `Date`로부터 파생하기 때문에 변환을 허용합니다. 매우 실질적인 의미에서, `ExtendedDate` 객체는 `Date` 객체로서의 자격이 있는데, `Date` 객체가 할 수 있는 무엇이든 `ExtendedDate` 객체도 할 수 있기 때문입니다. 예를 들어, 이 식은 문제없습니다:

```csharp
dt.DayOfYear()
```

`dt`가 실제로는 `ExtendedDate` 객체를 저장하지만, `ExtendedDate`는 `Date`로부터 `DayOfYear` 메서드를 상속했습니다.

하지만 이 식은 문제입니다:

```csharp
dt.CommonEraDay
```

우리의 작은 예에서 `dt` 변수가 실제로 `ExtendedDate` 객체를 저장하고 `ExtendedDate`가 `CommonEraDay` 속성을 지원하더라도, C# 컴파일러는 이 식을 통과시키지 않습니다. `dt` 변수는 `Date` 형식의 객체로 선언되었고, `Date` 클래스에는 `CommonEraDay` 속성이 없습니다. C#은 이 식을 오류로 간주합니다.

객체를 조상 형식의 변수에 대입하는 것을 명시적 캐스트가 필요 없음에도 불구하고 때때로 업캐스팅(upcasting)이라고 합니다. 변환은 암시적이며 항상 허용됩니다.

`ExtendedDate` 형식의 객체를 `Date` 변수에 대입할 수 있는 것처럼, `object` 형식의 변수를 선언하고 `ExtendedDate` 객체를 거기에 대입할 수 있습니다:

```csharp
object obj = exdt;
```

모든 객체가 `object`로부터 파생하는 클래스나 구조체에서 생성되기 때문에, 이 `obj` 변수에 어떤 객체든 대입할 수 있습니다. 모든 객체는 `object`입니다.

`ExtendedDate` 객체를 대입한 `obj` 변수는 여전히 자신의 진짜 본성을 "알고" 있습니다. 그 정보는 객체 자체의 인스턴스 필드와 함께 힙에 저장되는 것의 일부입니다. 예를 들어, `obj`를 `Console.WriteLine` 메서드에 전달할 수 있습니다:

```csharp
Console.WriteLine(obj);
```

날짜가 표시되는 것을 보게 됩니다. `Console.WriteLine`은 사실상 `obj`의 `ToString` 메서드를 호출하는데, `System.Object`가 애초에 `ToString` 메서드를 정의했기 때문에 그것이 유효합니다. `Date`는 날짜를 표시하기 위해 `ToString` 메서드를 재정의했고, `ExtendedDate`는 그 재정의된 `ToString` 메서드를 상속했습니다. 올바른 `ToString` 메서드가 호출되는 것은 가상 메서드를 선언하고 재정의하는 것과 관련된 즐거움의 일부입니다. 그것이 바로 이 장의 전부입니다.

다음 코드 중 일부는 조금 혼란스러울 수 있으므로, 변수의 선언된 형식(declared type)과 실제 형식(actual type)을 구별하고 싶습니다. `ExtendedDate` 클래스의 인스턴스를 대입한 `obj` 변수를 생각해 봅시다. 그것의 선언된 형식은 `object`이지만 실제 형식은 `ExtendedDate`입니다. 변수의 선언된 형식은 결코 바뀌지 않으며, 제 예에서는 변수의 이름이 그것이 무엇인지 나타냅니다. 변수의 실제 형식은 변수가 다른 객체를 대입받으면서 바뀔 수 있습니다. 하지만 변수의 실제 형식이 그냥 아무것이나 될 수는 없습니다. 그것은 항상 선언된 형식이거나 선언된 형식의 후손입니다.

C#은 임의의 객체에서 임의의 조상 형식으로의 암시적 변환을 제공합니다. 반대 방향으로 가는 것(다운캐스팅(downcasting)이라고 함)은 명시적 캐스트가 필요합니다:

```csharp
ExtendedDate exdt2 = (ExtendedDate) obj;
```

`obj`에 `ExtendedDate` 형식의 객체가 한 번도 대입된 적이 없더라도, C# 컴파일러는 여전히 이 캐스트를 허용합니다. `ExtendedDate`가 `object`로부터 파생하기 때문에, `obj`가 `ExtendedDate` 형식의 객체를 저장하고 있을 수 있으므로, C# 컴파일러는 그 캐스트와 대입문에 좋은 프로그래밍 승인 도장을 부여합니다.

하지만 여전히 런타임을 고려해야 합니다. 런타임에 `obj`가 실제로 `ExtendedDate` 객체(또는 그런 클래스가 존재한다면 `ExtendedDate`에서 파생된 클래스의 인스턴스)가 아니면, 대입문은 `InvalidCastException`을 던집니다.

`obj`의 실제 형식이 진짜로 `ExtendedDate`라면, 그것을 캐스트하고 단일 식에서 속성에 접근할 수 있습니다:

```csharp
((ExtendedDate) obj).CommonEraDay
```

캐스팅은 단항 연산이고 마침표는 단항 연산보다 높은 우선순위를 가진 기본 연산이기 때문에 이중 괄호가 필요합니다. `obj` 주위로 확장되는 괄호가 없으면, 캐스트가 `CommonEraDay` 속성에서 반환된 값에 적용되는 것처럼 보일 것입니다.

`Date`에 선언된 속성에 접근하거나 메서드를 호출하기 위해 `obj`를 `Date` 객체로 캐스트할 수도 있습니다:

```csharp
((Date) obj).DayOfYear()
```

`obj`를 `ExtendedDate`로 캐스트해도 `DayOfYear` 호출은 작동할 것입니다. 하지만 `obj`를 (그런 클래스가 존재한다면) `ExtendedDate`에서 파생된 클래스로 캐스트할 수는 없을 것입니다. 그 캐스트는 런타임에 실패할 것이고, 그래야 마땅합니다. `ExtendedDate`에서 파생된 클래스는 `ExtendedDate`보다 더 많은 일을 할 수 있는데 `obj`의 실제 형식은 단지 `ExtendedDate`이기 때문입니다.

`obj`가 실제로 `ExtendedDate`(또는 `ExtendedDate`에서 파생된 클래스)의 인스턴스가 아닌데 그것을 `ExtendedDate` 객체로 캐스트하려 하면, 예외가 발생합니다. 예외 발생을 피하기 위해, 대신 `as` 연산자를 사용할 수 있습니다:

```csharp
ExtendedDate exdt2 = obj as ExtendedDate;
```

`as` 연산자는 `obj`가 `ExtendedDate` 객체가 아니어도 예외를 발생시키지 않는다는 점을 제외하면 캐스팅과 비슷합니다. 그 경우, `as` 연산자는 `null`을 반환합니다. (값 형식을 캐스트하는 데 `as`를 사용할 수 없습니다.) `as` 연산자를 사용하는 프로그램은 `null` 결과에 대비하여 코드에서 그것을 확인해야 합니다:

```csharp
if (exdt2 != null)
{
    ...
}
```

프로그램이 객체를 캐스트하려 하기 전에 객체의 실제 형식을 판단하는 것도 가능합니다. `System.Object` 클래스는 모든 클래스와 구조체에 상속되는 `GetType`이라는 이름의 메서드를 구현합니다. `GetType`은 `Type` 형식의 객체를 반환합니다. 우습게 들리겠지만, `System` 네임스페이스에는 `Type`이라는 이름의 클래스가 있고, 그것이 `GetType`이 반환하는 것입니다:

```csharp
Type typeObjVariable = obj.GetType();
```

`Type` 클래스에는 프로그램이 `obj`가 인스턴스인 클래스에 관한 정보를, 그 모든 속성, 메서드 등을 포함하여 얻는 데 사용할 수 있는 수많은 속성과 메서드가 있습니다. `GetType`은 `null` 객체에 적용되면 `NullReferenceException`을 발생시킵니다.

C#은 또한 클래스, 구조체, 열거형 등에 적용할 수 있는 `typeof`라는 이름의 연산자를 지원합니다. `typeof`를 객체와 함께 사용하지 않습니다. `GetType`처럼, `typeof` 연산자는 `Type` 형식의 객체를 반환합니다:

```csharp
Type typeExtendedDateClass = typeof(ExtendedDate);
```

.NET Framework의 `Type` 클래스 문서는 "형식을 나타내는 `Type` 객체는 고유하다. 즉, 두 `Type` 객체 참조는 같은 형식을 나타낼 때에만 같은 객체를 참조한다. 이는 참조 상등을 사용한 `Type` 객체의 비교를… 가능하게 한다"고 말합니다. 이는 `Type` 객체와 상등 연산자를 사용할 수 있다는 뜻입니다. 식

```csharp
obj.GetType() == typeof(ExtendedDate)
```

은 `obj`의 실제 형식이 `ExtendedDate`이면 `true`입니다. 하지만 그렇다면, 식

```csharp
obj.GetType() == typeof(Date)
```

은 `ExtendedDate`가 `Date`로부터 파생하고 `obj`를 `Date` 객체로 캐스트할 수 있다는 사실에도 불구하고 `false`를 반환합니다.

`GetType`과 `typeof`의 차이를 분명히 해 둡시다. 둘 다 `Type` 형식의 객체를 반환합니다. 하지만 `GetType`은 특정 객체에 대해 호출하는 인스턴스 메서드인 반면, `typeof`는 구조체나 클래스 같은 형식에 적용하는 C# 연산자입니다.

`is` 연산자를 사용하여 객체가 특정 형식인지 판단할 수도 있습니다. `as` 연산자에서처럼, `is` 연산자의 왼쪽에 항상 객체가 나타나고 오른쪽에 형식이 나타납니다. 식

```csharp
obj is ExtendedDate
```

은 `obj`가 실제로 `ExtendedDate`의 인스턴스이면 `true`를 반환합니다. `GetType`이 관련된 비교에 대한 `is`의 한 가지 장점은 `obj`가 `null`이어도 `is`가 예외를 발생시키지 않는다는 것입니다. 그냥 `false`를 반환합니다. (대부분의 애플리케이션에서) 또 다른 장점은 `ExtendedDate`가 파생하는 어떤 클래스에 대해서도 `true`를 반환한다는 것입니다. `obj`가 실제로 `ExtendedDate`의 인스턴스이면, 이 식도 `true`를 반환합니다:

```csharp
obj is Date
```

`is` 연산자는 왼쪽 객체가 오른쪽 형식으로 캐스트될 수 있는 어떤 형식에 대해서도 `true`를 반환합니다.

`is` 연산자를 사용하여 객체의 실제 형식이 특정 인터페이스를 구현하는지 판단할 수도 있습니다. 예를 들어, `foreach` 문은 `IEnumerable` 인터페이스를 구현하는 어떤 클래스에서도 작동합니다. (인터페이스를 구현한다는 것은 그 인터페이스가 선언하는 모든 메서드를 포함한다는 뜻입니다.) 특정 객체가 `IEnumerable` 인터페이스를 구현하는 클래스의 인스턴스인지 판단하고 싶다면, 다음 식을 사용할 수 있습니다:

```csharp
obj is IEnumerable
```

`System.Object` 클래스는 모든 클래스와 구조체에 상속되는 여러 메서드를 정의합니다. 14장에서 클래스가 객체의 텍스트 표현을 제공하기 위해 `ToString` 메서드를 포함할 수 있는 방법을 보았습니다. `ToString` 메서드는 `System.Object`에 가상 메서드로 선언됩니다:

```csharp
public virtual string ToString()
```

여러분 자신의 클래스에서 `ToString` 메서드를 재정의하려면 `override` 키워드를 사용합니다:

```csharp
public override string ToString()
```

메서드와 속성만 가상으로 선언할 수 있습니다. 필드는 그럴 수 없습니다. 어떤 파생 클래스든 가상 메서드나 속성을 재정의할 수 있습니다.

`virtual` 키워드는 재정의될 의도인 메서드와 속성에 사용됩니다. (`ToString` 외에, 클래스가 역시 `System.Object`에 선언된 가상 `Equals`와 `GetHashCode` 메서드를 재정의할 수 있는 방법을 다음 장에서 보게 됩니다.) 가상 메서드를 재정의할 때 메서드의 접근성(즉, 메서드를 public에서 private으로 변경)이나 반환 형식을 바꿀 수 없습니다. `override`로 재정의된 어떤 가상 메서드든 이후 후손 클래스에 대해 가상 메서드로 남습니다.

기존 클래스에서 클래스를 파생하면서 가상으로 선언되지 않은 메서드나 속성의 새 버전을 제공하고 싶은 때가 있을 것입니다. 또는 메서드의 선언된 접근을 protected에서 public으로 또는 그 반대로 바꾸고 싶을 수 있습니다. 또는 어쩌면 메서드의 반환 형식을 바꿔야 할 수 있습니다. 기반 클래스의 어떤 멤버든 — 그리고 그것은 메서드와 속성뿐만 아니라 필드도 포함합니다 — `new` 키워드를 사용하여 파생 클래스에서 재정의될 수 있습니다. 이것을 때때로 기반 멤버를 숨긴다(hiding)고 합니다.

흥미롭게도, `new` 키워드가 엄밀히 필수는 아니지만, 컴파일러가 그 생략에 대해 경고합니다. 물론 그 경고는 도움이 되려는 것입니다. 컴파일러는 여러분이 무심코 기반 클래스의 멤버를 숨기는 것을 막으려 합니다.

필요하다면, 파생 클래스의 메서드나 속성은 메서드나 속성 이름 앞에 `base` 키워드를 붙여 기반 클래스의 재정의된 메서드를 사용할 수 있습니다. (예는 이 장 뒤의 `SoundEngineer` 클래스를 참고하십시오.) 물론, 클래스는 상속하지만 재정의하지 않는 기반 클래스의 메서드를 그냥 메서드 이름으로 참조할 수 있습니다.

이 짧은 프로그램이 시연하듯이, `override`와 `new` 키워드는 상당히 다른 효과를 갖습니다.

**InheritedMethods.cs**

```csharp
//-------------------------------------------------
// InheritedMethods.cs (c) 2006 by Charles Petzold
//-------------------------------------------------
using System;

class BaseClass
{
    public virtual void VirtualMethod()
    {
        Console.WriteLine("VirtualMethod in BaseClass");
    }
    public void NonVirtualMethod()
    {
        Console.WriteLine("NonVirtualMethod in BaseClass");
    }
}

class DerivedClass : BaseClass
{
    public override void VirtualMethod()
    {
        Console.WriteLine("VirtualMethod in DerivedClass");
    }
    public new void NonVirtualMethod()
    {
        Console.WriteLine("NonVirtualMethod in DerivedClass");
    }
}

class InheritedMethods
{
    static void Main()
    {
        DerivedClass dc = new DerivedClass();
        BaseClass bc = dc;

        bc.VirtualMethod();
        bc.NonVirtualMethod();
    }
}
```

목록은 가상 메서드 하나와 비가상 메서드 하나를 가진 클래스인 `BaseClass`의 정의로 시작합니다. 두 메서드 모두 자신이 무엇이고 어디에 있는지 나타내는 텍스트를 표시하기만 합니다. `DerivedClass`는 `BaseClass`로부터 파생하여 가상 메서드를 `override` 키워드로, 비가상 메서드를 `new` 키워드로 재정의합니다. `Main` 메서드는 `DerivedClass`의 인스턴스를 생성한 다음 그것을 `BaseClass` 형식의 객체에 대입합니다:

```csharp
DerivedClass dc = new DerivedClass();
BaseClass bc = dc;
```

`bc`의 선언된 형식은 `BaseClass`이지만 실제 형식은 `DerivedClass`입니다. 다음으로, `Main`은 `bc`를 사용하여 두 메서드를 호출합니다:

```csharp
bc.VirtualMethod();
bc.NonVirtualMethod();
```

프로그램이 표시하는 결과는 흥미롭고 가상 메서드에 대해 알아야 할 것의 대부분을 드러냅니다:

```
VirtualMethod in DerivedClass
NonVirtualMethod in BaseClass
```

프로그램이 이 두 메서드를 `BaseClass` 형식으로 선언된 변수로 호출한다는 사실에도 불구하고, 객체의 실제 형식은 `DerivedClass`입니다. 호출하는 어떤 가상 메서드든 실제 형식인 `DerivedClass`의 것입니다. 비가상 메서드는 다릅니다. 호출되는 메서드는 실제 형식이 아니라 선언된 형식을 기반으로 합니다.

가상 메서드의 이 특성을 때때로 다형성(polymorphism)이라고 하는데, 그리스어 "many forms(여러 형태)"에서 유래한 단어입니다. 가상 메서드는 후손 클래스에서 재정의되면서 여러 형태를 취합니다.

`dt`가 `Date` 클래스의 인스턴스라고 가정해 봅시다. 다음 메서드 호출을 생각해 봅시다:

```csharp
Console.WriteLine(dt);
```

`Console.WriteLine`의 모든 오버로드에 대한 .NET Framework 문서를 뒤져 봐도, `Date` 인수를 받는 것을 찾지 못합니다. 어떻게 있을 수 있겠습니까? 하지만 `object` 형식의 인수를 받는 `WriteLine` 오버로드가 있습니다. `Date` 형식의 인수로 `Console.WriteLine`을 호출하면, C# 컴파일러는 가장 가까운 `WriteLine` 오버로드가 `object` 형식의 인수를 가진 것이라고 판단합니다. `Date`에서 `object`로 암시적 캐스트가 허용되기 때문에 받아들여집니다.

`WriteLine` 메서드(또는 `WriteLine`이 사용하는 `String.Format` 메서드)의 본문 어딘가에서 `object` 매개변수의 `ToString` 메서드가 호출됩니다. 매개변수의 실제 형식이 `Date`이고 `ToString`이 가상 메서드이기 때문에, 실행되는 `ToString` 버전은 `Date` 클래스의 것입니다.

가상 메서드와 비가상 메서드의 차이는 컴파일러의 역할을 고려하면 더 분명해질 수 있습니다. 프로그램에 객체 선언이 있다고 가정해 봅시다:

```csharp
SomeClass someObject;
```

또는 어쩌면 `someObject`가 메서드의 매개변수 목록에 나타납니다. 나중에, 코드에 다음 메서드 호출이 있습니다:

```csharp
someObject.SomeMethod();
```

하지만 여기 작은 문제가 있습니다. `someObject` 변수는 선언된 대로 `SomeClass`의 인스턴스일 수도 있고, `SomeClass`에서 파생된 클래스의 인스턴스일 수도 있습니다.

컴파일러는 무엇을 해야 할까요? (뒤따르는 설명은 컴파일러 동작의 정확한 설명이라기보다 개념적입니다.) 그것이 하는 첫 번째 일은 `SomeClass`의 `SomeMethod` 선언을 검사하는 것입니다. `SomeMethod`가 `SomeClass`의 일부가 아니면, 컴파일러는 `SomeClass`가 상속하는 클래스를 검사하고, `SomeMethod`를 찾을 때까지 계속합니다. (컴파일러가 `SomeMethod`를 결코 찾지 못하면 그것은 컴파일 오류입니다.) 컴파일러가 `SomeMethod`를 찾으면, 메서드가 가상인지 확인합니다. 즉, `virtual` 한정자를 가졌는지 아니면 조상 클래스의 가상 메서드를 재정의하는 `override` 한정자를 가졌는지? 메서드가 가상이 아니면, 컴파일러는 쉽습니다. 컴파일러는 `someObject`에 대해 `SomeMethod`가 호출될 때 정확히 어떤 메서드가 호출되어야 하는지 압니다. 그것은 `SomeClass`에 바로 선언된 것이거나 `SomeClass`가 상속하는 것입니다. 컴파일러는 코드를 정확한 메서드 호출과 맞출 수 있습니다.

하지만 `SomeMethod`가 가상 메서드라면, 컴파일러에게 문제가 있습니다. 컴파일러는 어떤 버전의 `SomeMethod`가 호출되어야 하는지 알아낼 충분한 정보가 없습니다. 그것은 `someObject`의 실제 형식에 달려 있고, 일반적으로 그것은 컴파일 시점에 알려지지 않습니다. `someObject`의 실제 형식은 프로그램이 실행되고 `SomeMethod`가 호출될 때에만 알려집니다. 런타임에만 `SomeMethod`의 올바른 버전이 호출될 수 있습니다. 런타임에만 `Console.WriteLine`의 그 `ToString` 호출이 적절한 `ToString` 메서드와 연결될 수 있습니다. 메서드 호출을 가상 메서드와 연결하는 과정은, 프로그램이 실제로 실행되는 동안 일어나기 때문에 늦은 바인딩(late binding)으로 알려져 있습니다.

가상 메서드는 객체 지향 프로그래밍의 필수 부분입니다. 가상 메서드가 없으면, 다음 같은 식은

```csharp
obj.ToString()
```

쓸모없을 것입니다. 하지만 가상 메서드는 런타임에 약간의 추가 오버헤드를 필요로 하므로, 무분별하게 사용해서는 안 됩니다. 일반적인 경우가 있고, 그다음 그 일반적인 경우의 변형들이 있으며, 이 변형들에 같은 속성이나 메서드 이름을 사용하고 싶지만 구현은 다르기를 원하는 상황에서 아마 가상 메서드를 사용하고 싶을 것입니다.

예를 들어, 다음은 가상 메서드를 담은 일반적인 경우입니다:

```csharp
class BaseClass
{
    public virtual int DoSomething()
    {
        ...
    }
    ...
}
```

첫 번째 변형은 `BaseClass`로부터 파생하여 가상 메서드를 재정의합니다:

```csharp
class FirstVariation: BaseClass
{
    public override int DoSomething()
    {
        ...
    }
    ...
}
```

두 번째 변형도 마찬가지로 합니다:

```csharp
class SecondVariation: BaseClass
{
    public override int DoSomething()
    {
        ...
    }
    ...
}
```

이 후손 클래스를 원하는 만큼 많이 만들 수 있습니다. `FirstVariation`과 `SecondVariation`이 `BaseClass`로부터 파생하기 때문에, 이 형식들의 객체는 캐스팅 없이 `BaseClass` 형식의 객체로 변환될 수 있습니다. 이 간단한 사실의 함의는 놀랍습니다. `FirstVariation`과 `SecondVariation` 형식의 객체를 `BaseClass` 형식의 배열에 저장할 수 있습니다. 또는 이 객체들을 `BaseClass` 매개변수를 가진 메서드에 전달할 수 있습니다. 이 객체들을 마치 `BaseClass` 객체인 것처럼 다루더라도, `DoSomething`을 호출할 때마다 `FirstVariation`이나 `SecondVariation`의 `DoSomething` 버전이 실행됩니다. `GetType` 메서드를 호출하여 객체의 실제 형식이 무엇인지 항상 판단할 수 있지만, 실제 형식을 걱정하지 않고 이 객체들을 일관되게 다루는 것이 편리하다는 것을 알게 될 수 있습니다. 그리고, 나중에 코드의 나머지에 최소한의 영향으로 `BaseClass`의 추가 후손을 정의할 수 있습니다.

더 구체적인 예로, 공연당 일률적으로 100달러를 음악가에게 지불하는 오케스트라를 봅시다(예술에 대한 공적 자금 지원이 그러하니). 다음은 음악가의 이름을 저장하는 생성자, 음악가의 이름을 얻는 읽기 전용 속성, 그리고 `decimal` 값 100을 반환하는 `CalculatePay` 메서드를 담은 간단한 클래스입니다.

**Musician.cs**

```csharp
//-----------------------------------------
// Musician.cs (c) 2006 by Charles Petzold
//-----------------------------------------
class Musician
{
    // private 필드
    string strName;

    // 공개 속성
    public string Name
    {
        get
        {
            return strName;
        }
    }

    // 생성자
    public Musician(string strName)
    {
        this.strName = strName;
    }

    // 가상 메서드
    public virtual decimal CalculatePay()
    {
        return 100;
    }
}
```

`CalculatePay`가 가상 메서드인 것에 주목하십시오. 그것이 가상인 것은 모든 음악가가 100달러를 받는 것은 아니기 때문입니다. 예를 들어 하프 연주자는 하프의 무게에 따라 지불받습니다.

**Harp.cs**

```csharp
//-------------------------------------
// Harp.cs (c) 2006 by Charles Petzold
//-------------------------------------
class Harp: Musician
{
    int weight;

    public Harp(string strName, int weight): base(strName)
    {
        this.weight = weight;
    }
    public override decimal CalculatePay()
    {
        return 1.5m * weight;
    }
}
```

`Harp` 클래스는 `Musician` 클래스를 서브클래싱합니다. 그것은 이름과 하프 무게 모두에 대한 자체 생성자를 선언한 다음 생성자 초기화자를 사용하여 하프 연주자의 이름을 저장하기 위해 `Musician`의 생성자를 실행합니다. `Harp` 클래스 자체는 하프의 무게를 저장합니다. 새 `CalculatePay` 메서드는 `override` 한정자를 가지며 자체 급여 공식을 구현합니다.

바이올린 연주자는 다른 음악가보다 조금 더 받지만, 공연 중에 현을 끊으면 벌금도 받습니다.

**Violin.cs**

```csharp
//---------------------------------------
// Violin.cs (c) 2006 by Charles Petzold
//---------------------------------------
class Violin: Musician
{
    int numBrokenStrings;

    public Violin(string strName, int numBrokenStrings): base(strName)
    {
        this.numBrokenStrings = numBrokenStrings;
    }
    public override decimal CalculatePay()
    {
        return 125 - 50 * numBrokenStrings;
    }
}
```

프렌치 호른은 악명 높게 어려운 악기이고, 연주자는 정확한 음표와 실수한 음표의 수에 따라 지불받습니다.

**FrenchHorn.cs**

```csharp
//-------------------------------------------
// FrenchHorn.cs (c) 2006 by Charles Petzold
//-------------------------------------------
class FrenchHorn: Musician
{
    int numGoodNotes, numFlubbedNotes;

    public FrenchHorn(string strName, int numGoodNotes, int numFlubbedNotes):
        base(strName)
    {
        this.numGoodNotes = numGoodNotes;
        this.numFlubbedNotes = numFlubbedNotes;
    }
    public override decimal CalculatePay()
    {
        return 1.5m * numGoodNotes + 0.75m * numFlubbedNotes;
    }
}
```

어쩐 일인지 음향 엔지니어는 일반 음악가가 받는 것의 125%를 받게 되었습니다.

**SoundEngineer.cs**

```csharp
//----------------------------------------------
// SoundEngineer.cs (c) 2006 by Charles Petzold
//----------------------------------------------
class SoundEngineer: Musician
{
    public SoundEngineer(string strName): base(strName)
    {
    }
    public override decimal CalculatePay()
    {
        return 1.25m * base.CalculatePay();
    }
}
```

`Musician` 클래스의 `CalculatePay` 메서드를 참조하기 위해 `base` 키워드를 사용하는 것에 주목하십시오.

이 모든 클래스는 `PayTheMusicians` 프로젝트의 일부이며, 이 프로젝트는 `Main` 메서드를 가진 다음 클래스도 담고 있습니다.

**PayTheMusicians.cs**

```csharp
//------------------------------------------------
// PayTheMusicians.cs (c) 2006 by Charles Petzold
//------------------------------------------------
using System;

class PayTheMusicians
{
    static void Main()
    {
        Musician[] musicians = 
            {
                new Musician("Leonard"),
                new Harp("Sam", 62),
                new Violin("Sydney", 0),
                new FrenchHorn("Janet", 46, 23),
                new Musician("Chuck"),
                new Harp("Arien", 78),
                new Violin("Jason", 2),
                new FrenchHorn("Deirdre", 52, 25),
                new SoundEngineer("Fitz")
            };

        foreach (Musician mus in musicians)
            Console.WriteLine("Pay {0} the amount of {1:C}",
                mus.Name, mus.CalculatePay());
    }
}
```

프로그램은 `Musician`과 그 후손을 기반으로 아홉 객체를 생성하고, 이 모든 객체를 `Musician` 형식의 배열에 저장합니다. 여기 다섯 개의 다른 클래스가 관련된다는 사실에도 불구하고, 단일 배열이 그것들을 모두 저장합니다. 그런 다음 `foreach` 문이 배열을 순회하면서 `Name` 속성으로 음악가의 이름을 표시하고 `CalculatePay` 메서드를 호출합니다. 결과는 각 음악가가 (그다지 적절하지는 않더라도) 올바른 금액을 지불받음을 드러냅니다:

```
Pay Leonard the amount of $100.00
Pay Sam the amount of $93.00
Pay Sydney the amount of $125.00
Pay Janet the amount of $86.25
Pay Chuck the amount of $100.00
Pay Arien the amount of $117.00
Pay Jason the amount of $25.00
Pay Deirdre the amount of $96.75
Pay Fitz the amount of $125.00
```

분명히 여기 무대 뒤에서 많은 일이 일어나고 있습니다. 가상 메서드가 없으면, 이런 식의 계산을 맞춤화하는 데 아마 `if` 문 한 무더기나 `switch`가 필요할 것입니다. 가상 메서드로는 훨씬 깔끔한 방식으로 같은 효과를 얻습니다. `Musician`으로부터 파생하는 새 클래스를 선언하여 대체 급여 체계를 쉽게 추가할 수 있습니다. `foreach` 루프나 `Musician` 형식의 객체를 조작하는 다른 어떤 코드도 건드릴 필요가 없습니다.

결국 모든 음악가가 특별한 급여 체계를 가질 수 있고, 그러면 `Musician` 형식의 객체를 아예 생성하지 않게 됩니다. 그 경우, `Musician` 클래스에 `abstract` 한정자를 사용할 수 있습니다:

```csharp
abstract class Musician
{
    ...
}
```

추상 클래스(abstract class)는 인스턴스화될 수 없는데, 이는 C# 컴파일러가 추상 클래스가 관련된 `new` 식을 허용하지 않는다는 뜻입니다. 하지만 여전히 `Musician` 형식의 변수를 선언할 수 있고, 여전히 `Musician` 형식의 배열을 가질 수 있습니다. 프로그램에 대한 다른 모든 것은 같게 유지될 것입니다.

`Musician`의 후손이 `CalculatePay` 메서드를 재정의하지 않으면, 그 후손은 `Musician`에 정의된 `CalculatePay` 버전을 갖게 됩니다. `Musician`을 추상 클래스로 선언하고 또한 `Musician`의 모든 후손이 자체 `CalculatePay` 메서드를 구현하도록 강제하고 싶을 수 있습니다. 그 경우, `Musician`의 `CalculatePay` 메서드에도 `abstract` 키워드를 사용할 수 있습니다:

```csharp
public abstract decimal CalculatePay();
```

추상 메서드(또는 속성)는 암묵적으로 가상입니다. 이 메서드는 결코 호출되지 않으므로 본문이 없습니다. 그런 상황에서, 파생 클래스의 `CalculatePay` 메서드에서 (`SoundEngineer` 클래스에서처럼) 기반 클래스 메서드로의 호출은 허용되지 않을 것입니다.

추상 메서드를 가진 추상 클래스의 실생활 예는 `DateTime` 구조체와 함께 사용되는 `Calendar` 클래스입니다. 이 클래스는 23장에서 다루겠습니다.

추상 클래스의 반대는 봉인 클래스(sealed class)입니다. 추상 클래스는 프로그램에 어떤 가치를 가지려면 서브클래싱되어야 합니다. 봉인 클래스는 서브클래싱될 수 없습니다. `Console`, `Convert`, `Math`처럼 정적 필드, 메서드, 속성만 담은 일부 클래스는 정적 클래스로 선언되는데, 정적 클래스는 암묵적으로 봉인됩니다. 구조체도 암묵적으로 봉인됩니다.

이제 왜 구조체에 상속이 허용되지 않는지 이해해야 합니다. 잠깐 미친 순간을 가정해, 한 구조체를 다른 구조체에서 파생할 수 있다고 가정해 봅시다. 두 정수 필드를 정의하는 `MyStruct1`과, `MyStruct1`로부터 파생하여 두 정수 필드를 더 정의하는 `MyStruct2`가 있다고 가정해 봅시다. 이제 `MyStruct1`의 인스턴스를 선언합니다:

```csharp
MyStruct1 ms1 = new MyStruct1();
```

알다시피, `ms1`은 스택에서 64바이트(*옮긴이 주: 원문 그대로의 예시 수치*)를 차지합니다. 이제 `MyStruct2`의 인스턴스를 선언합니다:

```csharp
MyStruct2 ms2 = new MyStruct2();
```

이 `MyStruct2` 인스턴스는 스택에서 128바이트를 필요로 합니다. 그러면 업캐스팅을 이용하여 `ms2`를 `ms1`에 대입하면 어떻게 될까요?

```csharp
ms1 = ms2;
```

그것은 클래스에는 합법적인 대입인데, 한 변수에서 다른 변수로 참조를 복사하기 때문입니다. 하지만 구조체에 대한 그런 대입은 스택의 128바이트를 64바이트만 들어갈 수 있는 영역으로 복사해야 할 것입니다.

그리고 그것이 구조체에 상속이 허용되지 않는 이유입니다.

하지만 그렇다고 구조체에 업캐스팅이 허용되지 않는다는 뜻은 아닙니다….

이 장 시작에서, C#이 객체를 임의의 조상 형식으로 암시적으로 변환하는 것을 허용한다고 언급했습니다. 모든 객체가 궁극적으로 `object`로부터 파생하기 때문에, `object` 형식으로 선언된 변수에 어떤 객체든 대입할 수 있습니다. `object` 형식의 배열은 어떤 객체든 저장할 수 있습니다. `object` 매개변수를 가진 메서드(예: `WriteLine`)에 어떤 객체든 전달할 수 있습니다.

어떤 객체든. `int`, `decimal`, `bool` 같은 값 형식과 여러분이 선언하는 어떤 구조체든 마찬가지입니다. 예를 들면:

```csharp
decimal pi = 3.14159m;
object obj = pi;
```

이것이 맞을까요? 이 두 간단한 (그리고 완전히 합법적인) 문장을 더 공부할수록, 더 이상해 보일 수 있습니다. `pi`를 저장하기 위해 C# 컴파일러는 스택에 16바이트를 할당합니다. `obj`를 위해 C# 컴파일러는 참조를 저장하기에 충분한 공간을 스택에 할당합니다. 보통 `obj`는 힙에서 할당된 메모리에 대한 참조이겠지만, 여기 `new` 식이 없다는 것은 힙 메모리가 할당되지 않았음을 나타내는 것 같습니다.

그러면 `obj` 같은 참조가 어떻게 16바이트짜리 `decimal`을 저장할 수 있을까요?

답은 "박싱(boxing)"으로 알려진 약간의 무대 뒤 속임수입니다. 값 형식이 `object` 형식의 변수에 대입될 때마다, 그 값 형식을 저장하기에 충분한 메모리가 힙에서 할당됩니다. 이 예에서, 그것은 `decimal` 값을 위한 16바이트 더하기 객체의 형식을 저장하는 데 필요한 오버헤드입니다. 그런 다음 `decimal` 값이 스택에서 힙으로 복사됩니다. 그것이 `obj` 변수가 `decimal`을 참조할 수 있는 방법입니다.

어느 시점에 객체를 되찾고 싶을 수 있습니다:

```csharp
decimal m = (decimal) obj;
```

그러면 값 형식이 언박싱(unboxing)됩니다. 값이 힙에서 추출되어 스택으로 다시 복사됩니다.

박싱과 언박싱은 시간이 좀 걸리며 프로그램의 성능에 영향을 줄 수 있습니다. 그런 이유로, 많은 값 형식을 `object`로 변환하는 어떤 코드든 경계하고 조심해야 합니다.

다음은 박싱의 성능 타격을 드러내는 작은 테스트 프로그램입니다. 그것은 `AddIntegers`와 `AddObjects`라는 이름의 두 메서드를 담고 있으며, 각 메서드를 무작위 인수로 1억 번 호출합니다.

**TestBoxingHit.cs**

```csharp
//----------------------------------------------
// TestBoxingHit.cs (c) 2006 by Charles Petzold
//----------------------------------------------
using System;
using System.Diagnostics;

class TestBoxingHit
{
    static void Main()
    {
        const int reps = 100000000;
        Random rand = new Random();
        Stopwatch watch = new Stopwatch();

        // 박싱이 관련되지 않은 메서드 테스트.
        watch.Start();
        for (int i = 0; i < reps; i++)
            AddIntegers(rand.Next(), rand.Next());
        watch.Stop();

        Console.WriteLine("Method call with no boxing: " + watch.Elapsed);

        // 박싱과 언박싱이 있는 메서드 테스트.
        watch.Reset();
        watch.Start();
        for (int i = 0; i < reps; i++)
            AddObjects(rand.Next(), rand.Next());
        watch.Stop();

        Console.WriteLine("Method call with boxing and unboxing: " + 
                            watch.Elapsed);
    }
    static int AddIntegers(int i1, int i2)
    {
        return i1 + i2;
    }
    static int AddObjects(object obj1, object obj2)
    {
        return (int)obj1 + (int)obj2;
    }
}
```

`AddIntegers` 메서드는 박싱이나 언박싱이 필요 없습니다. `AddObjects` 메서드는 메서드가 호출될 때 두 번의 박싱 연산을, 메서드 안에서 두 번의 언박싱 연산을 필요로 합니다. 제 느린 컴퓨터에서 `AddIntegers` 호출은 총 약 5초 걸리지만, `AddObjects` 호출은 약 13초 필요합니다.

`object` 매개변수를 가진 `AddObjects` 같은 메서드가 있고 많은 값 형식을 그 메서드에 전달한다면, 그 값 형식들에 대해 구체적으로 오버로드를 작성하는 것을 고려하십시오. `WriteLine`을 살펴보십시오. `WriteLine`은 `object` 매개변수를 가진 버전 외에 모든 C# 기본 형식에 대한 오버로드를 가집니다. `WriteLine`은 박싱을 피하려 하고, 여러분도 그래야 합니다.

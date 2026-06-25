# 27장. 제네릭 (Generics)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 27장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 27`)를 그대로 옮겼고, 코드 안의 설명 주석은 한국어로 번역했습니다.

C# 제네릭(generics)은 C# 2.0과 함께 도입되었으며, C++ 템플릿과 비슷한 문법을 사용합니다. 제네릭은 클래스가 다른 데이터 형식에 맞게 맞춤화될 수 있게 하여 클래스를 더 다재다능하게 만드는 데 도움이 됩니다. 특정 상황에서, 제네릭은 그렇지 않으면 강한 형식 지정(strong typing)을 포기해야 할 곳에서 그것을 보존합니다.

2차원 그래픽 프로그래밍 시스템을 설계하고 있고, 시스템을 사용하는 프로그래머가 좌표점을 두 가지 다른 방식으로 표현하기를 원한다고 가정해 봅시다. 성능을 위해 정수 좌표를, 정밀도를 위해 부동 소수점 좌표를 원합니다.

두 개의 다른 클래스를 설계하기 시작할 수 있습니다. 다음은 `IntegerPoint` 클래스의 극히 초기 버전입니다:

```csharp
class IntegerPoint
{
    public int X;
    public int Y;

    public double DistanceTo(IntegerPoint pt)
    {
        return Math.Sqrt((X - pt.X) * (X - pt.X) + 
                         (Y - pt.Y) * (Y - pt.Y));
    }
}
```

물론, 결국 `X`와 `Y`라는 이름의 공개 속성과, 아마 `x`와 `y`라는 이름의 private 필드를 갖게 될 것이고, 생성자와 아마 다른 속성과 메서드도 원할 것입니다. 하지만 이것이 시작하는 방식입니다. `DistanceTo` 메서드가 또 다른 `IntegerPoint` 객체의 매개변수를 갖고 피타고라스 정리를 사용하여 두 점 사이의 거리를 계산하는 것에 주목하십시오.

`DoublePoint`라는 이름의 클래스도 생성합니다:

```csharp
class DoublePoint
{
    public double X;
    public double Y;

    public double DistanceTo(DoublePoint pt)
    {
        return Math.Sqrt((X - pt.X) * (X - pt.X) + 
                         (Y - pt.Y) * (Y - pt.Y));
    }
}
```

이 클래스에서 두 필드는 `double` 형식으로 선언되고, `DistanceTo`의 매개변수는 `DoublePoint`입니다.

이 단계에서도, 이 두 클래스가 데이터 형식을 제외하면 꽤 비슷할 것임을 알고, 많은 코드를 복제하고 싶지 않을 것입니다. 해결책은 제네릭 `Point` 클래스를 만드는 것입니다:

```csharp
class Point<T>
{
    public T X;
    public T Y;

    public double DistanceTo(Point<T> pt)
    {
        ...
    }
}
```

제네릭 클래스를 만들려면, 클래스 이름 뒤에 흔히 "type(형식)"을 뜻하는 `T`로 이름 붙이는(원하는 대로 이름 붙일 수 있음) 자리 표시자를 둘러싼 꺾쇠 괄호(`< >`)를 붙입니다. 이것을 형식 매개변수(type parameter)라고 합니다. 두 필드가 이제 `T` 형식이고, `DistanceTo` 메서드의 매개변수가 `Point<T>` 형식의 객체인 것에 주목하십시오. 하지만 `DistanceTo`의 반환값은 여전히 `double`인데, 그것이 계산에 사용되는 `Math.Sqrt` 메서드의 반환값이기 때문입니다. (제네릭 구조체와 제네릭 인터페이스도 정의할 수 있습니다.)

좌표가 정수인 `Point` 객체를 선언하려면, 다음을 사용합니다:

```csharp
Point<int> pti;
```

제네릭 `Point` 클래스의 객체를 선언할 때 클래스 이름 뒤에 꺾쇠 괄호 안의 실제 형식, 이 경우 `int`를 붙여야 합니다. 클래스에 기본 매개변수 없는 생성자가 있기 때문에 `new` 식을 제공할 수도 있습니다:

```csharp
Point<int> pti = new Point<int>();
```

꺾쇠 괄호 안의 형식이 있는 클래스 이름도 `new` 식의 일부입니다. 이 경우, `pti` 객체의 필드는 `int` 형식이고, 이 필드들에 정수 값을 대입할 수 있습니다:

```csharp
pti.X = 26;
pti.Y = 14;
```

좌표가 `double` 값인 `Point` 객체를 다음을 사용하여 선언할 수 있습니다:

```csharp
Point<double> ptd;
```

이제 `X`와 `Y` 필드의 형식은 `double`이고, 필드에 `double` 값을 대입할 수 있습니다:

```csharp
ptd.X = 13.25;
ptd.Y = 3E-1;
```

좌표가 `object` 값인 `Point` 객체도 선언할 수 있습니다:

```csharp
Point<object> pto;
```

물론, 이것이 정확히 무엇을 의미하는지는 전혀 분명하지 않습니다.

제네릭 `Point` 클래스의 `DistanceTo` 메서드 본문을 아직 보여 드리지 않았는데, 거기에 큰 문제가 있기 때문입니다. `DistanceTo` 메서드는 `X`와 `Y`의 값이 서로 빼지기를 요구합니다. `X`와 `Y`의 형식은 무엇일까요? 음, 제네릭 `Point` 클래스의 객체가 선언될 때 꺾쇠 괄호에 들어가는 무엇이든입니다. `int`일 수 있습니다. `double`일 수 있습니다. `DateTime`일 수 있습니다. `FileStream`일 수 있습니다. `object`일 수 있습니다. 이 모든 형식이 뺄셈 연산자를 지원할까요? 아니요, 그렇지 않습니다. 그래서 C# 컴파일러는 다음과 같은 `DistanceTo` 메서드를 작성하는 것을 허용하지 않습니다:

```csharp
public double DistanceTo(Point<T> pt)    // 작동하지 않습니다!
{
    return Math.Sqrt((X - pt.X) * (X - pt.X) + 
                     (Y - pt.Y) * (Y - pt.Y));
}
```

`X`와 `Y`가 어떤 형식이든 될 수 있다면, 이 코드는 임의의 형식에 대해 실행될 수 없기 때문에 문법적으로 부정확합니다.

`Math.Sqrt` 메서드의 인수가 `double` 형식이기 때문에, 이 메서드에서 `X`와 `Y`를 `double` 형식으로 캐스트하는 것을 고려할 수 있습니다. 그것도 작동하지 않는데, 임의의 객체를 `double`로 캐스트할 수 없기 때문입니다. 하지만 올바른 방향으로 가고 있습니다.

이런 문제를 해결하는 데 도움을 주기 위해, C# 제네릭은 제약 조건(constraint)을 지원하는데, 이는 클래스를 특정 형식으로 제한합니다. 제약 조건은 `where` 키워드를 사용합니다. 예를 들어, 다음 문법으로 형식 매개변수를 `SomeBaseClass`와 `SomeBaseClass`로부터 파생하는 모든 클래스로 제한할 수 있습니다:

```csharp
class Point<T> where T: SomeBaseClass
```

다음을 사용하여 형식 매개변수를 값 형식으로 제한할 수 있습니다:

```csharp
class Point<T> where T: struct
```

또는 `class`라는 단어를 사용하여 형식 매개변수를 참조 형식으로 제한할 수 있습니다. 형식 매개변수가 매개변수 없는 생성자를 갖도록 요구할 수도 있습니다:

```csharp
class Point<T> where T: new()
```

또는 형식 매개변수를 매개변수 없는 생성자를 가진 클래스로 제약할 수 있습니다:

```csharp
class Point<T> where T: class, new()
```

이 중 어느 것도 우리 문제를 해결하지 못합니다. 예를 들어, 형식이 뺄셈 연산자를 지원함을 나타낼 수 있는 제약 조건은 없습니다.

하지만 `T`가 특정 인터페이스(또는 여러 인터페이스)를 구현함을 나타낼 수 있고, 이것이 우리를 구해 줄 기능입니다. `System` 네임스페이스에 정의된 `IConvertible` 인터페이스를 보십시오. 이 인터페이스를 구현하는 클래스나 구조체는 기본 형식으로 변환하는 여러 메서드, 특히 `ToDouble`을 지원해야 합니다. 모든 기본 형식과 — 일부 다른 형식도 — `IConvertible` 인터페이스를 구현합니다.

제네릭 `Point` 클래스는 다음과 같이 `IConvertible` 제약 조건을 포함할 수 있습니다:

```csharp
class Point<T> where T:IConvertible
```

이제 컴파일러는 `T` 형식의 어떤 객체든 `ToDouble`이라는 이름의 메서드를 갖는다는 것을 알며, `DistanceTo` 메서드를 다음과 같이 작성할 수 있습니다:

```csharp
public double DistanceTo(Point<T> pt)
{
    return Math.Sqrt(Math.Pow(X.ToDouble(fmt) - pt.X.ToDouble(fmt), 2) +
                     Math.Pow(Y.ToDouble(fmt) - pt.Y.ToDouble(fmt), 2));
}
```

`ToDouble` 메서드의 `fmt` 인수는 `IFormatProvider` 인터페이스를 구현하는 형식의 객체여야 하는데, 이 경우 `NumberFormatInfo.CurrentInfo` 같은 `NumberFormatInfo` 형식의 객체가 적합합니다.

그리고 다음은 제네릭 `Point` 클래스입니다.

**Point.cs**

```csharp
//--------------------------------------
// Point.cs (c) 2006 by Charles Petzold
//--------------------------------------
using System;
using System.Globalization;

class Point<T> where T:IConvertible
{
    public T X;
    public T Y;
    NumberFormatInfo fmt = NumberFormatInfo.CurrentInfo;

    // 매개변수 없는 생성자
    public Point()
    {
        X = default(T);
        Y = default(T);
    }

    // 두 매개변수 생성자
    public Point(T x, T y)
    {
        X = x;
        Y = y;
    }

    public double DistanceTo(Point<T> pt)
    {
        return Math.Sqrt(Math.Pow(X.ToDouble(fmt) - pt.X.ToDouble(fmt), 2) +
                         Math.Pow(Y.ToDouble(fmt) - pt.Y.ToDouble(fmt), 2));
    }
}
```

그것들이 어떤 모습인지 보여 드리기 위해 매개변수 없는 생성자와 두 매개변수 생성자도 추가했습니다. 매개변수 없는 생성자는 사실 두 필드를 0으로 설정하고 싶어 하지만, 그럴 수 없습니다. 대신, 값 형식을 그 0 값으로, 참조 형식을 `null`로 설정하는 `default` 연산자를 사용합니다.

Point.cs 파일은 `GenericPoints` 프로젝트의 일부이며, 이 프로젝트는 제네릭 `Point` 클래스를 테스트하는 다음 파일도 포함합니다.

**GenericPoints.cs**

```csharp
//----------------------------------------------
// GenericPoints.cs (c) 2006 by Charles Petzold
//----------------------------------------------
using System;

class GenericPoints
{
    static void Main()
    {
        // 정수 기반 점
        Point<int> pti1 = new Point<int>();
        Point<int> pti2 = new Point<int>(5, 3);

        Console.WriteLine(pti1.DistanceTo(pti2));

        // double 기반 점
        Point<double> ptd1 = new Point<double>(13.5, 15);
        Point<double> ptd2 = new Point<double>(3.54, 5E-1);

        Console.WriteLine(ptd2.DistanceTo(ptd1));

        // 문자열 기반 점
        Point<string> pts1 = new Point<string>("34", "27");
        Point<string> pts2 = new Point<string>("0", "0");

        Console.WriteLine(pts1.DistanceTo(pts2));
    }
}
```

프로그램은 `Point<int>` 형식의 객체 두 개, `Point<double>` 형식의 객체 두 개, 그리고 — 놀랍게도 — `Point<string>` 형식의 객체 두 개를 생성합니다. 그렇습니다, `String` 클래스도 `IConvertible` 인터페이스를 구현하며, 틀림없이 `Double.Parse`를 호출하는 `ToDouble`이라는 이름의 메서드를 포함합니다. `DateTime`도 `IConvertible`을 구현하기 때문에 `Point<DateTime>` 형식의 객체도 선언할 수 있습니다. 하지만 `Point<Object>`는 작동하지 않습니다.

.NET Framework에서 제네릭이 가장 큰 영향을 미친 곳은 `System.Collections` 네임스페이스입니다. .NET 2.0과 함께, 그 네임스페이스는 대부분 `System.Collections.Generic` 네임스페이스로 대체되었는데, 이는 `Queue`, `Stack`, `Dictionary`, `SortedList`, 그리고 `List`(이는 `ArrayList`의 제네릭 버전)의 제네릭 버전을 포함합니다. 이 버전들은 비제네릭 버전이 제공하지 않는 형식 안전성을 제공하며, 이제 대부분의 애플리케이션에서 선호됩니다.

예를 들어, `DateTime` 객체의 컬렉션을 유지해야 하고, 결국 필요할 개수를 판단할 수 없어서 배열을 사용할 수 없다면, 제네릭 `List` 클래스를 사용할 수 있습니다:

```csharp
List<DateTime> lst = new List<DateTime>();
```

`Add` 같은 모든 메서드는 매개변수가 `DateTime` 형식일 것을 요구하고, 인덱서도 `DateTime` 형식입니다.

`Dictionary` 같은 제네릭 클래스가 시연하듯이, 제네릭 클래스 정의에 여러 형식을 갖는 것이 가능합니다:

```csharp
public class Dictionary<TKey, TValue>
```

`Dictionary`는 `IDictionary<TKey, TValue>`를 포함한 많은 인터페이스를 구현합니다.

# 20장. 연산자 오버로딩 (Operator Overloading)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 20장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 20`)를 그대로 옮겼고, 코드 안의 설명 주석은 한국어로 번역했습니다. 이 장의 프로젝트는 `Date.cs`와 `ExtendedDate.cs`에 대한 링크가 필요합니다.

18장의 `ExtendedDate` 클래스에 도입된 `CommonEraDay` 속성은 임의의 두 날짜 사이의 일수를 찾는 방법을 제공합니다. `CommonEraDay` 속성을 빼기만 하면 됩니다.

하지만 그냥 한 `Date` 객체에서 다른 객체를 빼는 것이 훨씬 더 편리할 수 있습니다:

```csharp
int numDays = dateMoonLanding - dateYourBirthday;
```

그것은 뺄셈인데, 덧셈은 어떨까요? 두 날짜를 더하는 것이 말이 될까요? 음, 사실 아닙니다. 하지만 날짜와 정수를 더하는 것은 매우 말이 됩니다. 그 계산은 특정 날짜로부터 일정 일수 후의 날짜가 무엇인지 알려 줍니다:

```csharp
dateTenThousandDaysOld = dateYourBirthday + 10000;
```

이것을 연산자 오버로딩(operator overloading)이라고 하며, 객체 지향 언어의 흔한 기능입니다. 여러분이 정의하는 어떤 클래스나 구조체든 더하기와 빼기 같은 표준 C# 연산자가 그 형식의 객체에서 어떻게 작동해야 하는지 지정할 수 있습니다. 예를 들어 `String` 클래스는 덧셈을 연결(concatenation) 연산자로 정의합니다. (물론, 클래스에 대해 연산자를 정의해야 하는 것은 아닙니다. 연산자 오버로딩은 쉽게 남용되므로, 오버로드하는 모든 연산자에 대해 좋은 정당성을 떠올리려 노력하십시오.)

클래스나 구조체가 오버로드할 수 있는 연산자는 C# Language Specification §7.2.2와 §10.9에 나열되어 있습니다. 오버로드 가능한 단항 연산자는 `+`, `-`, `!`, `~`, `++`, `--`, `true`, `false`입니다. 오버로드 가능한 이항 연산자는 산술 연산자(`+`, `-`, `*`, `/`, `%`), 논리 및 비트 연산자(`&`, `|`, `^`), 상등 연산자(`==`, `!=`), 관계 연산자(`<`, `<=`, `>`, `>=`), 그리고 시프트 연산자(`<<`, `>>`)입니다. 복합 대입 연산자(예: `+=`)는 대응하는 이항 연산자로 정의되기 때문에, 그것들을 공짜로 얻습니다. 조건 연산자 `&&`와 `||`는 오버로드할 수 없지만, `&`와 `|` 그리고 `true`와 `false`를 정의하면 클래스에 적용 가능합니다. 자세한 내용은 C# Language Specification §7.11.2를 참고하십시오.

이 장 끝에서 `ExtendedDate`로부터 파생하여 여러 C# 연산자를 정의하는 `SuperDate`라는 완전한 클래스를 보여 드리겠습니다. 그래서 제가 보여 드릴 예는 `SuperDate` 객체를 가리킵니다.

연산자 선언은 메서드 선언과 많이 닮았습니다. 그것들은 항상 `public`과 `static` 한정자를 포함하고, 그다음 `operator` 키워드, 그다음 연산자 자체가 옵니다. 뺄셈 같은 이항 연산자에는 두 매개변수가 있는데, 빼기 기호 왼쪽의 객체와 빼기 기호 오른쪽의 객체입니다. 매개변수 중 적어도 하나는 클래스와 같은 형식이어야 합니다. 그런 이유로, 조상 클래스에 이미 선언된 연산자를 선언할 때 `new` 한정자가 결코 필요하지 않습니다. 두 선언의 피연산자는 결코 같을 수 없으므로, 그것들은 별개의 메서드를 구성합니다. 연산자는 결코 가상으로 선언되지 않습니다.

다음은 뺄셈 연산자의 정의입니다. 두 매개변수는 `SuperDate` 형식의 객체이고 뺄셈 연산자는 `int`를 반환합니다:

```csharp
public static int operator - (SuperDate sdLeft, SuperDate sdRight)
{
    return sdLeft.CommonEraDay - sdRight.CommonEraDay;
}
```

이런 연산자가 정의되면, 한 `SuperDate` 객체에서 다른 객체를 빼서 두 날짜 사이의 일수를 얻을 수 있습니다.

`SuperDate` 클래스를 중간 언어로 변환할 때, C# 컴파일러는 뺄셈 연산자를 구현하는 `op_Subtraction`이라는 이름의 정적 메서드를 만들어 냅니다. 이것은 또한 자체 연산자를 정의하는 클래스와 구조체에 대해 .NET Framework 클래스 라이브러리 문서에서 보게 될 이름입니다. (예를 들어 `System.Decimal` 구조체의 문서를 보십시오.)

공통 언어 명세는 언어가 기본이 아닌 형식 사이의 더하기와 빼기 같은 연산을 인식하도록 요구하지 않습니다. 이것은 `SuperDate` 클래스를 어떤 .NET 언어에서든 접근 가능한 동적 링크 라이브러리에 넣으면 문제가 됩니다. 임의의 객체 사이의 뺄셈 연산자를 허용하지 않는 언어에서, 프로그래머는 대신 `op_Subtraction` 메서드를 사용해야 합니다:

```csharp
op_Subtraction(sdYourBirthday, sdMoonWalk)
```

이것은 그다지 매력적이지 않습니다. 게다가, 누군가는 `Add`와 `Subtract` 같은 흔한 이름으로 연산을 가리키는 스크립트 언어에 `SuperDate` 클래스를 포함하고 싶을 수 있습니다.

이런 이유로, 연산자 오버로딩을 구현할 때 이 연산들을 구현하는 `Add`, `Subtract`, `Multiply`, `Divide` 등의 이름을 가진 정적 메서드도 정의하는 것이 권장됩니다. 안내를 위해 `Decimal` 구조체를 보십시오.

이 메서드들을 구현하기 위해, 먼저 정적 `Subtract` 메서드를 정의할 수 있습니다:

```csharp
public static int Subtract(SuperDate sdLeft, SuperDate sdRight)
{
    return sdLeft.CommonEraDay - sdRight.CommonEraDay;
}
```

그런 다음 `Subtract`로 뺄셈 연산자를 정의할 수 있습니다:

```csharp
public static int operator - (SuperDate sdLeft, SuperDate sdRight)
{
    return Subtract(sdLeft, sdRight);
}
```

또는 뺄셈 연산자로 `Subtract`를 정의하여 반대로 할 수 있습니다.

덧셈 연산자의 경우, 먼저 `SuperDate` 객체와 정수를 더해 또 다른 `SuperDate` 객체를 반환하는 `Add` 메서드를 정의할 수 있습니다. 메서드가 어떤 모습일지는 다음과 같습니다:

```csharp
public static SuperDate Add(SuperDate sdLeft, int daysRight)
{
    ...
}
```

이 `Add` 메서드는 `SuperDate` 형식의 객체를 반환해야 하므로, 그 형식의 객체를 생성해야 합니다. 클래스가 클래스 형식의 객체를 생성한다는 것이 조금 이상하게 들리지만, 정적 메서드가 그렇게 하는 데 문제가 없습니다. 다음은 `Add` 메서드의 가능한 구현입니다:

```csharp
public static SuperDate Add(SuperDate sdLeft, int daysRight)
{
    SuperDate sdReturn = new SuperDate();
    sdReturn.CommonEraDay = sdLeft.CommonEraDay + daysRight;
    return sdReturn;
}
```

메서드는 `SuperDate` 형식의 객체를 생성한 다음 그 객체의 `CommonEraDay` 속성을 덧셈의 계산된 값으로 설정하면서 시작합니다. 그런 다음 메서드는 그 객체를 반환합니다.

`SuperDate`에 추가 생성자 — 서기 일수를 나타내는 인수를 기반으로 `SuperDate` 객체를 생성하는 것 — 가 있으면 `Add` 메서드가 훨씬 쉬울 것입니다:

```csharp
public SuperDate(int dayCommonEra)
{
    CommonEraDay = dayCommonEra;
}
```

이제 `Add` 메서드의 본문을 한 줄로 작성할 수 있습니다:

```csharp
public static SuperDate Add(SuperDate sdLeft, int daysRight)
{
    return new SuperDate(sdLeft.CommonEraDay + daysRight);
}
```

그런 다음 `Add` 메서드로 더하기 연산자를 정의할 수 있습니다:

```csharp
public static SuperDate operator + (SuperDate sdLeft, int daysRight)
{
    return Add(sdLeft, daysRight);
}
```

날짜와 정수 사이의 덧셈은 물론 교환 법칙이 성립하지만, C# 컴파일러는 그것을 모릅니다. 서로 다른 두 형식 사이의 교환 법칙이 성립하는 연산을 정의하고 싶다면, 교환 법칙을 고려하기 위해 연산자 선언 두 개가 필요합니다. 다음은 두 번째 `Add` 메서드와 두 번째 더하기 연산자입니다. 두 번째 `Add` 메서드가 첫 번째 것으로 작성된 것에 주목하십시오:

```csharp
public static SuperDate Add(int daysLeft, SuperDate sdRight)
{
    return Add(sdRight, daysLeft);
}
public static SuperDate operator + (int daysLeft, SuperDate sdRight)
{
    return Add(daysLeft, sdRight);
}
```

이제 덧셈을 구현했으니, 뺄셈을 다시 고려하고 싶을 수 있습니다. 한 날짜에서 다른 날짜를 빼는 것 외에, 날짜에서 정수를 빼는 것도 말이 됩니다:

```csharp
public static SuperDate Subtract(int SuperDate sdLeft, int daysRight)
{
    return new SuperDate(sdLeft.CommonEraDay - daysRight);
}
public static SuperDate operator - (int SuperDate sdLeft, int daysRight)
{
    return Subtract(sdLeft, daysRight);
}
```

하지만 정수에서 날짜를 빼는 것은 말이 되지 않습니다.

`SuperDate`에 대해 두 단항 증가 및 감소 연산자도 선언할 수 있습니다. 이 연산자들에는 표준 이름이 없으므로, 연산을 직접 정의하면 됩니다. 다음은 증가입니다:

```csharp
public static SuperDate operator ++ (SuperDate sd)
{
    return new SuperDate(sd.CommonEraDay + 1);
}
```

감소도 비슷합니다. 증가와 감소를 정의할 때 메서드 본문에서 매개변수를 변경하고 싶은 유혹이 있습니다. 그렇게 하지 마십시오. 그러지 않으면 연산자가 올바르게 작동하지 않습니다.

아마 상등 연산자도 원할 것입니다. 상등 연산자는 항상 `bool`을 반환하지만, 여전히 반환 형식을 나타내야 합니다:

```csharp
public static bool operator == (SuperDate sdLeft, superDate sdRight)
{
    return sdLeft.CommonEraDay == sdRight.CommonEraDay;
}
```

상등 연산자 선언을 포함하는 클래스는 부등 연산자도 포함해야 하는데, 이는 상등으로 정의할 수 있습니다:

```csharp
public static bool operator != (SuperDate sdLeft, superDate sdRight)
{
    return !(sdLeft == sdRight);
}
```

마찬가지로, 관계 연산자를 선언할 수 있습니다:

```csharp
public static bool operator < (SuperDate sdLeft, SuperDate sdRight)
{
    return sdLeft.CommonEraDay < sdRight.CommonEraDay;
}
```

그런 다음 논리 부정을 사용하여 반대 관계 연산자를 선언할 수 있습니다:

```csharp
public static bool operator >= (SuperDate sdLeft, SuperDate sdRight)
{
    return !(sdLeft < sdRight);
}
```

큰지 비교 연산자와 작거나 같은지 비교 연산자도 비슷하게 선언하고 싶을 것입니다.

상등과 부등 연산자를 선언하면, `System.Object`에 정의된 가상 `Equals`와 `GetHashCode` 메서드에 대한 재정의도 선언하지 않은 것에 대해 C# 컴파일러로부터 경고 메시지를 받습니다. 16장에서 기억하겠지만, `System.Object`의 `Equals` 메서드는 참조 상등을 구현하고, (모든 구조체가 파생하는) `System.ValueType`의 `Equals` 메서드는 값 상등(value equality)으로도 알려진 비트별 상등을 구현합니다.

`SuperDate`가 클래스이지만, 같은 `CommonEraDay` 속성을 가진 두 날짜를 비교할 때 `Equals` 메서드가 `true`를 반환하기를 원합니다. `System.Object` 클래스의 `Equals` 메서드 문서는 메서드가 예외를 발생시키지 말아야 한다고 나타냅니다. 특히, `Equals`의 인수가 `null`이거나 올바른 형식이 아니면, `Equals`는 그냥 `false`를 반환해야 합니다. 다음은 `SuperDate`를 위한 다소 긴 `Equals` 메서드입니다:

```csharp
public override bool Equals(object obj)
{
    if (obj == null) || GetType() != obj.GetType())
        return false;

    SuperDate sd = (SuperDate) obj;
    return CommonEraDay == sd.CommonEraDay;
}
```

다음은 `SuperDate`에 이미 선언된 상등 연산자를 사용하는 더 간단한 구현입니다:

```csharp
public override bool Equals(object obj)
{
    return obj is SuperDate && this == (SuperDate) obj;
}
```

`SuperDate`가 클래스가 아니라 구조체였다면, 이 메서드는 박싱과 언박싱 연산을 포함할 것이고, 그것들은 피해야 합니다.

인수가 명시적으로 `SuperDate` 객체인 `Equals` 메서드의 오버로드도 정의할 수 있습니다:

```csharp
public bool Equals(SuperDate sd)
{
    return this == sd;
}
```

`System.Object`는 또한 두 매개변수가 모두 `Object` 형식인 정적 `Equals` 메서드를 정의합니다. 역시, `SuperDate`가 클래스가 아니라 구조체였다면, 두 `SuperDate` 형식 객체에 대해 그 메서드를 호출하는 것이 박싱을 포함할 것이므로, 아마 두 명시적 `SuperDate` 매개변수를 가진 메서드로 그 정적 메서드를 보완하고 싶을 것입니다:

```csharp
public static bool Equals(SuperDate sd1, SuperDate sd2)
{
    return sd1 == sd2;
}
```

C# 컴파일러가 재정의하기를 원하는 `System.Object`의 다른 가상 메서드는 `GetHashCode`인데, 이는 32비트 정수를 반환합니다. 해시 코드(hash code)는 프로그램이 객체를 저장하고 검색하는 것을 돕는 데 사용할 수 있는 숫자입니다. `Equals` 메서드에 따라 같은 두 객체는 `GetHashCode`에서 같은 정수를 반환해야 합니다. 하지만 같지 않은 객체가 고유한 해시 코드를 반환할 필요는 없습니다. (그러는 것이 분명히 바람직하지만, 필수는 아니며, 일반적인 경우에는 가능하지도 않습니다. 클래스나 구조체가 2³²개를 넘는 고유한 객체가 가능하다면 — `long`, `double`, `decimal`이 그렇습니다 — `GetHashCode`의 가능한 반환값보다 더 많은 고유 객체가 있는 것입니다.)

일반적으로, `GetHashCode`는 보통 클래스나 구조체의 필드에 어떤 연산을 수행합니다. 예를 들어, 정수 `x`와 `y` 필드를 담은 `Point` 구조체의 경우, `GetHashCode`는 `x ^ y`를 반환할 수 있습니다. `SuperDate` 객체에서는 운이 좋았습니다. `SuperDate` 객체는 고유한 정수, 즉 `CommonEraDay` 속성으로 나타낼 수 있습니다. `GetHashCode`는 다음처럼 간단하게 구현할 수 있습니다:

```csharp
public override int GetHashCode()
{
    return CommonEraDay;
}
```

`SuperDate` 객체와 정수 사이의 암시적 변환을 원하나요, 명시적 변환을 원하나요? 저라면 암시적 변환은 피하겠지만, 캐스팅을 사용하는 명시적 변환은 합리적으로 보입니다. 명시적 변환을 선언하는 문법은 `explicit` 키워드를 포함합니다. 다음은 `SuperDate`에서 `int`로의 명시적 변환을 허용하는 메서드입니다:

```csharp
public static explicit operator int (SuperDate sd)
{
    return sd.CommonEraDay;
}
```

마찬가지로, 이 선언은 정수에서 `SuperDate` 객체로의 명시적 변환을 허용합니다:

```csharp
public static explicit operator SuperDate(int dayCommonEra)
{
    return new SuperDate(dayCommonEra);
}
```

암시적 변환을 선언하려면 `implicit` 키워드를 사용합니다.

다음은 이 장에서 설명한 모든 연산자를 담은 `SuperDate` 클래스입니다.

**SuperDate.cs**

```csharp
//------------------------------------------
// SuperDate.cs (c) 2006 by Charles Petzold
//------------------------------------------
using System;

partial class SuperDate: ExtendedDate
{
    // 생성자
    public SuperDate()
    {
    }
    public SuperDate(int year, int mon, int day): base(year, mon, day)
    {
    }
    public SuperDate(int dayCommonEra)
    {
        CommonEraDay = dayCommonEra;
    }

    // 상등 연산자
    public static bool operator == (SuperDate sdLeft, SuperDate sdRight)
    {
        return sdLeft.CommonEraDay == sdRight.CommonEraDay;
    }
    public static bool operator != (SuperDate sdLeft, SuperDate sdRight)
    {
        return !(sdLeft == sdRight);
    }
    
    // 관계 연산자
    public static bool operator < (SuperDate sdLeft, SuperDate sdRight)
    {
        return sdLeft.CommonEraDay < sdRight.CommonEraDay;
    }
    public static bool operator > (SuperDate sdLeft, SuperDate sdRight)
    {
        return sdLeft.CommonEraDay > sdRight.CommonEraDay;
    }
    public static bool operator <= (SuperDate sdLeft, SuperDate sdRight)
    {
        return !(sdLeft > sdRight);
    }
    public static bool operator >= (SuperDate sdLeft, SuperDate sdRight)
    {
        return !(sdLeft < sdRight);
    }

    // 산술 연산자
    public static SuperDate Add(SuperDate sdLeft, int daysRight)
    {
        return new SuperDate(sdLeft.CommonEraDay + daysRight);
    }
    public static SuperDate operator +(SuperDate sdLeft, int daysRight)
    {
        return Add(sdLeft, daysRight);
    }
    public static SuperDate Add(int daysLeft, SuperDate sdRight)
    {
        return sdRight + daysLeft;
    }
    public static SuperDate operator +(int daysLeft, SuperDate sdRight)
    {
        return Add(sdRight, daysLeft);
    }
    public static int Subtract(SuperDate sdLeft, SuperDate sdRight)
    {
        return sdLeft.CommonEraDay - sdRight.CommonEraDay;
    }
    public static int operator -(SuperDate sdLeft, SuperDate sdRight)
    {
        return Subtract(sdLeft, sdRight);
    }
    public static SuperDate Subtract(SuperDate sdLeft, int daysRight)
    {
        return new SuperDate(sdLeft.CommonEraDay - daysRight);
    }
    public static SuperDate operator -(SuperDate sdLeft, int daysRight)
    {
        return Subtract(sdLeft, daysRight);
    }

    // 단항 연산자
    public static SuperDate operator ++ (SuperDate sd)
    {
        return new SuperDate(sd.CommonEraDay + 1);
    }
    public static SuperDate operator -- (SuperDate sd)
    {
        return new SuperDate(sd.CommonEraDay - 1);
    }

    // 명시적 캐스트
    public static explicit operator int (SuperDate sd)
    {
        return sd.CommonEraDay;
    }
    public static explicit operator SuperDate (int daysCommonEra)
    {
        return new SuperDate(daysCommonEra);
    }

    // System.Object 메서드의 재정의
    public override bool Equals(object obj)
    {
        return obj is SuperDate && this == (SuperDate) obj;
    }
    public override int GetHashCode()
    {
        return CommonEraDay;
    }
}
```

다음 `OperatorTest` 프로그램은 앞 장의 `CommonEraDayTest` 프로그램과 비슷하지만, `SuperDate`에 선언된 연산자 몇 가지를 사용합니다. `OperatorTest`는 객체를 직접 비교하고 뺍니다.

**OperatorTest.cs**

```csharp
//---------------------------------------------
// OperatorTest.cs (c) 2006 by Charles Petzold
//---------------------------------------------
using System;

class OperatorTest
{
    static void Main()
    {
        Console.Write("Enter the year of your birth: ");
        int iYear = Int32.Parse(Console.ReadLine());

        Console.Write("And the month: ");
        int iMonth = Int32.Parse(Console.ReadLine());

        Console.Write("And the day: ");
        int iDay = Int32.Parse(Console.ReadLine());

        SuperDate sdBirthday = new SuperDate(iYear, iMonth, iDay);
        SuperDate sdMoonWalk = new SuperDate(1969, 7, 20);

        if (sdBirthday > sdMoonWalk)
            Console.WriteLine(
                "You were born {0:N0} days after the moon walk.",
                sdBirthday - sdMoonWalk);

        else if (sdBirthday == sdMoonWalk)
            Console.WriteLine(
                "You were born on the day of the moon walk.");

        else
            Console.WriteLine(
                "You were born {0:N0} days before the moon walk.",
                sdMoonWalk - sdBirthday);
    }
}
```

`OperatorTest` 프로젝트는 SuperDate.cs와 함께 Date.cs와 ExtendedDate.cs에 대한 링크를 담아야 합니다. 분명히 이 프로그램은 `SuperDate` 클래스의 모든 연산자를 철저히 테스트하지는 않지만, 시작입니다.

`SuperDate` 정의 맨 앞의 `partial` 키워드를 알아챘을 수 있습니다. 그 키워드는 `SuperDate` 클래스가 이 한 파일 이상일 수 있음을 나타냅니다. `SuperDate` 클래스의 일부가 다른 파일에 정의되어 있을 수 있습니다. 하지만 이 장에서는 `SuperDate`가 실제로 이 한 파일뿐입니다. 전체 클래스가 존재할 때도 `partial` 키워드를 사용하는 것이 허용됩니다.

필요하지 않은데 왜 갑자기 `partial` 키워드를 도입할까요? 문제는 이것입니다.

지난 여러 장에서 `Date`, `ExtendedDate`, `SuperDate` 클래스를 사용하여 상속뿐만 아니라 객체 지향 프로그래밍의 다른 측면도 시연해 왔습니다. 이 장들에 걸쳐, 이 클래스들에 메서드, 생성자, 속성, 연산자를 점진적으로 추가했습니다. 자료를 별도의 클래스로 나누는 데 상속을 사용하는 것이 매우 편리했습니다. 상속이 없었다면, 전체 클래스의 크기와 내용이 하나의 큰 장에서 다루기에 너무 많았을 것입니다.

실제 세계에서, 상속이 클래스의 크기를 책의 한 장에서 논의될 만큼 짧게 제한하는 데 자주 사용되지는 않습니다. 사실, 날짜를 나타내는 데 아마 클래스가 아니라 구조체를 사용할 것입니다. (다시 한다면, 제 `Date` 구조체의 유일한 필드는 0 기반 서기 일수일 것입니다.) 구조체는 특정 숫자 값을 가진 객체와 더 밀접하게 연관됩니다. 따라서 연산자 오버로딩은 클래스에서보다 구조체에서 훨씬 더 흔합니다.

구조체는 상속될 수 없는데, 그것은 사실 구조체가 연산자 선언을 담을 때 장점입니다. 클래스의 연산자는 클래스가 상속될 때 문제가 될 수 있습니다.

예를 들어, `SuperDate`로부터 상속하는 `HyperDate`라는 또 다른 클래스를 정의한다고 가정해 봅시다:

```csharp
class HyperDate: SuperDate
{
    // 아직 아무것도 없음.
}
```

프로그램에서, `HyperDate` 객체를 다음과 같이 선언합니다:

```csharp
HyperDate hdSputnik = new HyperDate(1957, 10, 4);
```

`HyperDate`는 `SuperDate`에 선언된 모든 메서드와 연산을 상속하지만, 그중 일부는 더 이상 그렇게 사용하기 쉽지 않습니다. 이것을 시도해 보십시오:

```csharp
HyperDate hd = hdSputnik + 7;    // 작동하지 않습니다!
```

이 문장은 `SuperDate`에 선언된 더하기 연산자를 사용합니다. 적절한 오버로드는 두 매개변수, `SuperDate` 객체와 정수를 갖습니다. `HyperDate` 객체를 `SuperDate`의 더하기 연산자에 전달하는 것은 문제없는데, `HyperDate`가 `SuperDate`로 암시적으로 변환될 수 있기 때문입니다. 문제는 `HyperDate` 객체에 대입되는 반환값입니다. 더하기 연산자의 반환값은 `SuperDate`이고, `SuperDate` 객체에서 `HyperDate`로의 암시적 또는 명시적 변환이 없습니다. 그런 문장이 작동하게 하려면, `HyperDate`가 자체 더하기 연산자를 선언해야 합니다.

그리고 그것이 다음 장에서 `HyperDate` 클래스를 정의하지 않을 이유입니다. 하지만 다음 장은 `SuperDate`를 기반으로 또 다른 흥미로운 기능을 추가할 것입니다.

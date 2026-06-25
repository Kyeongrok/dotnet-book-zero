# 14장. 인스턴스 메서드 (Instance Methods)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 14장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 14`)를 그대로 옮겼습니다.

날짜를 다룰 때 흔한 작업 하나는 연중 일수(day-of-year) 값을 계산하는 것인데, 이는 연초부터 특정 날까지의 일수입니다.

이 작업의 한 부분은 어떤 해가 윤년인지 아닌지 판단하는 것입니다. 이 정적 메서드가 그 작업을 합니다:

```csharp
static bool IsLeapYear(int year)
{
    return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0);
}
```

11장에서는 윤년을 무시하는 정적 `DayOfYear` 메서드를 보였습니다. 그 메서드는 작업을 단순화하기 위해 `daysCumulative`라는 이름의 정적 배열을 사용했습니다:

```csharp
static int[] daysCumulative = { 0, 31, 59, 90, 120, 151,
                                181, 212, 243, 273, 304, 334 };

static int DayOfYear(int month, int day)
{
    return daysCumulative[month - 1] + day;
}
```

그 장에서 발견했듯이, 초기화된 배열은 지역 변수가 아니라 정적 필드로 선언하는 것이 좋은데, 그래야 한 번만 초기화되기 때문입니다.

`DayOfYear` 메서드는 윤년을 고려하도록 꽤 쉽게 고칠 수 있습니다. 해가 윤년이고 월이 3월 이후일 때 1을 더하기만 하면 됩니다:

```csharp
static int DayOfYear(int year, int month, int day)
{
    return daysCumulative[month - 1] + day +
        (month > 2 && IsLeapYear(year) ? 1 : 0);
}
```

연도를 위한 추가 매개변수가 추가되어야 했고, 메서드가 `IsLeapYear` 메서드를 사용한다는 것에 주목하십시오.

하지만 우리가 원래 날짜를 단일 개체로 다루는 것이 최선일 수 있다고 결정한 이유 중 하나는 `DayOfYear` 같은 메서드에 세 개의 매개변수를 두는 것을 피하기 위함이었습니다. `Date` 형식의 매개변수 하나만 갖는 것이 훨씬 나을 것입니다:

```csharp
static int DayOfYear(Date dateParam)
{
    return daysCumulative[dateParam.month - 1] + dateParam.day +
        (dateParam.month > 2 && IsLeapYear(dateParam.year) ? 1 : 0);
}
```

이제 메서드의 `year`, `month`, `day` 매개변수를 참조하는 대신, `dateParam.year`, `dateParam.month`, `dateParam.day`를 참조합니다. 안타깝게도, 매개변수 목록을 단순화하니 메서드의 본문이 더 복잡해진 것 같습니다. 걱정하지 마십시오 — 이 장 끝나기 전에 다시 크기가 줄어들 것입니다.

이 모든 것을 작동하는 프로그램에 넣어 봅시다. 이 프로그램은 `StructureAndMethodsOne`이라고 하는데, 전통적인 절차적 프로그래밍에서 객체 지향 프로그래밍으로 진화하는 3부작의 첫 번째이기 때문입니다. 이 프로그램은 `Date`를 구조체로 선언하지만, 이 장의 어떤 것도 그것에 의존하지 않습니다. `Date`를 클래스로 바꿔도 이 장의 모든 프로그램은 똑같이 작동합니다.

**StructureAndMethodsOne.cs**

```csharp
//-------------------------------------------------------
// StructureAndMethodsOne.cs (c) 2006 by Charles Petzold
//-------------------------------------------------------
using System;

struct Date
{
    public int year;
    public int month;
    public int day;
}

class StructureAndMethodsOne
{
    static void Main()
    {
        Date dateMoonWalk = new Date();

        dateMoonWalk.year = 1969;
        dateMoonWalk.month = 7;
        dateMoonWalk.day = 20;

        Console.WriteLine("Moon walk: {0}/{1}/{2} Day of Year: {3}", 
            dateMoonWalk.month, dateMoonWalk.day, dateMoonWalk.year,
            DayOfYear(dateMoonWalk));
    }
    static bool IsLeapYear(int year)
    {
        return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0);
    }

    static int[] daysCumulative = { 0, 31, 59, 90, 120, 151,
                                    181, 212, 243, 273, 304, 334 };

    static int DayOfYear(Date dateParam)
    {
        return daysCumulative[dateParam.month - 1] + dateParam.day +
            (dateParam.month > 2 && IsLeapYear(dateParam.year) ? 1 : 0);
    }
}
```

`Date` 구조체는 앞 장의 것과 같습니다. 제가 한 일은 특정 `Date` 객체의 연중 일수를 계산하기 위해 `StructureAndMethods` 클래스에 정적 필드 하나와 정적 메서드 두 개를 추가한 것뿐입니다. `DayOfYear` 호출은 `Main`의 `Console.WriteLine` 호출에서 일어납니다.

이 프로그램에 정말로 잘못된 점은 없지만, C에서도 못 할 것이 별로 없습니다. 객체 지향 프로그래밍의 목표 중 하나는 재사용 가능하고, 어쩌면 동적 링크 라이브러리에서도 접근 가능한 코드를 작성하는 것입니다. `Date`라는 이름의 구조체가 있다면, 그 구조체 자체가 이 날짜와 관련된 메서드를 담고 있는 것이 도움이 됩니다.

C는 구조체에 코드를 넣는 것을 허용하지 않지만, C++과 C# 같은 객체 지향 언어는 클래스와 구조체가 코드와 데이터를 모두 담는 것을 허용합니다. (물론, 여러분은 이미 이것을 압니다. `Main` 같은 메서드를 담은 클래스가 필드도 담을 수 있기 때문입니다.)

**StructureAndMethodsTwo.cs**

```csharp
//-------------------------------------------------------
// StructureAndMethodsTwo.cs (c) 2006 by Charles Petzold
//-------------------------------------------------------
using System;

struct Date
{
    public int year;
    public int month;
    public int day;

    public static bool IsLeapYear(int year)
    {
        return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0);
    }

    static int[] daysCumulative = { 0, 31, 59, 90, 120, 151,
                                    181, 212, 243, 273, 304, 334 };

    public static int DayOfYear(Date dateParam)
    {
        return daysCumulative[dateParam.month - 1] + dateParam.day +
            (dateParam.month > 2 && IsLeapYear(dateParam.year) ? 1 : 0);
    }
}

class StructureAndMethodsTwo
{
    static void Main()
    {
        Date dateMoonWalk = new Date();

        dateMoonWalk.year = 1969;
        dateMoonWalk.month = 7;
        dateMoonWalk.day = 20;

        Console.WriteLine("Moon walk: {0}/{1}/{2} Day of Year: {3}", 
            dateMoonWalk.month, dateMoonWalk.day, dateMoonWalk.year,
            Date.DayOfYear(dateMoonWalk));
    }
}
```

이것은 사실 무언가가 옮겨졌다는 점을 제외하면 프로그램의 첫 번째 버전과 꽤 비슷합니다. 두 정적 메서드와 정적 필드를 `Date` 구조체 자체로 잘라내어 붙여 넣었습니다. `DayOfYear` 메서드는 클래스 바깥에서 접근되어야 하기 때문에 `public` 한정자를 주었습니다. 혹시 누군가 그것을 사용하고 싶을 경우를 대비해 `IsLeapYear`에도 `public` 한정자를 주었습니다. 하지만 `daysCumulative`는 이 배열이 외부 클래스에 그다지 중요하지 않을 것이라는 가정 하에 private으로 남겨 두었습니다.

`IsLeapYear`가 필드 중 하나와 같은 이름의 매개변수를 갖는 것을 알아챌 수 있습니다. 괜찮습니다. 메서드 안에서 `year`는 메서드 매개변수를 가리킵니다.

`Main`의 유일한 실제 차이는 `DayOfYear` 메서드가 호출되는 방식입니다. 그것이 `Main`과 같은 클래스에 있었을 때는 다음과 같이 호출되었습니다:

```csharp
DayOfYear(dateMoonWalk)
```

이제 그것은 `Date` 구조체의 정적 메서드이므로 구조체 바깥에서 호출될 때 구조체 이름을 앞에 붙여야 합니다:

```csharp
Date.DayOfYear(dateMoonWalk)
```

하지만 `DayOfYear`는 두 메서드가 같은 구조체에 있기 때문에 여전히 구조체 이름을 앞에 붙이지 않고 `IsLeapYear`를 참조할 수 있습니다.

프로그램의 다음 개선은 분명히 그것을 단순화합니다. 이 개선은 `DayOfYear`를 정적 메서드에서 인스턴스 메서드로 바꿉니다. 정적 `DayOfYear` 메서드를 `Date` 구조체로 옮긴 것은 이 훨씬 더 중요한 변경을 위한 예비 단계일 뿐이었습니다.

**StructureAndMethodsThree.cs**

```csharp
//---------------------------------------------------------
// StructureAndMethodsThree.cs (c) 2006 by Charles Petzold
//---------------------------------------------------------
using System;

struct Date
{
    public int year;
    public int month;
    public int day;

    public static bool IsLeapYear(int year)
    {
        return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0);
    }

    static int[] DaysCumulative = { 0, 31, 59, 90, 120, 151,
                                    181, 212, 243, 273, 304, 334 };

    public int DayOfYear()
    {
        return DaysCumulative[month - 1] + day +
            (month > 2 && IsLeapYear(year) ? 1 : 0);
    }
}

class StructureAndMethodsThree
{
    static void Main()
    {
        Date dateMoonWalk = new Date();

        dateMoonWalk.year = 1969;
        dateMoonWalk.month = 7;
        dateMoonWalk.day = 20;

        Console.WriteLine("Moon walk: {0}/{1}/{2} Day of Year: {3}", 
            dateMoonWalk.month, dateMoonWalk.day, dateMoonWalk.year,
            dateMoonWalk.DayOfYear());
    }
}
```

앞 프로그램의 정적 버전 `DayOfYear`는 메서드에 대한 `Date` 매개변수를 기반으로 연중 일수 값을 계산했습니다. 그것은 연중 일수 값을 계산하는 특정 `Date` 구조체의 세 필드를 참조하기 위해 이 매개변수를 필요로 했습니다.

인스턴스 버전의 `DayOfYear`는 매개변수가 없습니다. 대신, 구조체의 세 인스턴스 필드를 직접 참조합니다. `DayOfYear` 코드가 얼마나 단순화되었는지 보십시오. `dateParam.month` 대신 이제 그냥 `month`를 참조할 수 있습니다. 클래스나 구조체의 어떤 인스턴스 메서드든 그 클래스나 구조체의 인스턴스 필드에 직접 접근할 수 있습니다.

이제 `Main`을 보십시오. 이전에 `Main`은 메서드가 선언된 `Date` 구조체를 지정하고 메서드에 `Date` 객체를 전달하여 정적 `DayOfYear` 메서드를 호출해야 했습니다:

```csharp
Date.DayOfYear(dateMoonWalk)
```

새 버전은 `Date` 인스턴스를 사용하여 매개변수 없는 `DayOfYear` 메서드를 호출합니다:

```csharp
dateMoonWalk.DayOfYear()
```

`DayOfYear` 메서드는 기본적으로 이전과 같은 정보 — 연도, 월, 일 — 를 필요로 합니다. 정적 버전에서는 이 정보를 메서드 매개변수를 통해 얻고 있었습니다. 인스턴스 버전의 메서드는 항상 구조체의 특정 인스턴스를 기반으로 호출되므로 메서드가 구조체 인스턴스 필드에 직접 접근할 수 있습니다.

이 코드 변경은 관점의 변화도 가져옵니다. 이전에 `Main`은 `Date` 구조체의 `DayOfYear` 메서드에게 `Date`의 특정 인스턴스에 대한 연중 일수 값을 계산하도록 요청하고 있었습니다. 이제 `Main` 메서드는 `dateMoonWalk`라는 이름의 `Date` 인스턴스에게 자신의 연중 일수 값을 계산하도록 요청하고 있습니다.

다양성을 위해 `IsLeapYear`는 정적 메서드로 유지했습니다. 아마 프로그램이 실제로 `Date` 구조체의 인스턴스를 생성하지 않고 특정 해가 윤년인지 판단하고 싶을 때 정적 `IsLeapYear` 메서드가 유용할 수 있습니다.

클래스나 구조체의 어떤 인스턴스 메서드든 그 클래스나 구조체의 인스턴스 필드에 접근할 수 있습니다. 또한 어떤 인스턴스 메서드든 그 클래스나 구조체의 다른 어떤 인스턴스 메서드든 호출할 수 있습니다. 어떤 인스턴스 메서드든 정적 필드에 접근하고 그 클래스나 구조체의 어떤 정적 메서드든 호출할 수 있습니다.

하지만 반대 방향으로는 갈 수 없습니다. 정적 메서드는 같은 클래스나 구조체의 인스턴스 필드에 접근할 수 없고, 인스턴스 메서드를 호출할 수 없습니다. (음, 사실, 정적 메서드는 인스턴스 메서드를 호출하거나 인스턴스 필드에 접근할 수 있지만, 그 정적 메서드가 클래스의 인스턴스에 접근할 수 있는 경우에만 — `StructureAndMethodsTwo` 프로그램의 `DayOfYear`처럼 — 그렇습니다. 일반적으로는 그렇지 않습니다.) 정적 메서드가 호출될 때 클래스의 인스턴스가 존재할 필요조차 없기 때문에 정적 메서드는 인스턴스 필드에 접근하거나 인스턴스 메서드를 호출할 수 없습니다.

이 책에서 처음 만난 인스턴스 메서드는 `ToString`이었습니다. 발견했듯이, 프로그램이 어떤 객체든 `Console.WriteLine`에 전달할 수 있고 `ToString` 메서드가 객체의 어떤 텍스트 표현을 제공하는 것이 가능합니다. 다음 문장을 삽입하여 `Date` 구조체로 이것을 시도해 보고 싶을 수 있습니다:

```csharp
Console.WriteLine(dateMoonWalk.ToString());
```

또는 그냥:

```csharp
Console.WriteLine(dateMoonWalk);
```

어느 경우든, 다음 문자열을 얻습니다:

```
Date
```

이것은 `Date` 구조체의 이름 그 이상도 이하도 아닙니다. `Date` 구조체에는 분명히 `ToString` 메서드가 있는 것 같지만, 지금으로서는 그다지 흥미로운 일을 하지 않습니다.

.NET Framework의 모든 클래스와 모든 구조체는 — 여러분이 직접 작성한 클래스와 구조체를 포함하여 — `ToString` 메서드를 가집니다. `ToString`의 편재성은 상속(inheritance)을 통해 가능해지는데, 이는 객체 지향 프로그래밍의 주요 특성 중 하나입니다. 한 클래스가 다른 클래스로부터 상속(또는 파생)하면, 새 클래스는 상속받는 클래스의 모든 비공개(non-private) 필드와 메서드를 획득하고, 거기에 자신의 필드와 메서드를 추가할 수 있습니다. 새 클래스가 파생되는 클래스를 기반 클래스(base class)라고 하며, `base`도 C# 키워드입니다.

클래스와 구조체의 주요 차이 중 하나는 상속과 관련됩니다. 클래스는 다른 클래스로부터 상속할 수 있지만, 구조체는 대부분 고립되어 존재합니다. 구조체는 다른 무엇으로부터도 명시적으로 상속할 수 없고, 어떤 것도 구조체로부터 상속할 수 없습니다.

모든 클래스와 구조체는 .NET Framework의 위대한 시조 `System.Object`로부터 파생됩니다. C#에서 `object` 키워드는 `System.Object`의 별칭입니다.

`System` 네임스페이스의 또 다른 중요한 클래스는 `System.ValueType`인데, 이는 `System.Object`로부터 직접 상속합니다. 구조체는 다른 무엇으로부터도 명시적으로 상속할 수 없지만, 모든 구조체는 암묵적으로 `System.ValueType`으로부터 파생됩니다.

상속의 기법과 함의는 앞으로의 장들에서 더 분명해질 것입니다. 지금으로서는, `ToString` 메서드가 모든 클래스와 구조체에 존재하는 것은 그것이 `System.Object` 클래스에 다음과 같이 정의되어 있기 때문이라는 것을 알아야 합니다:

```csharp
public virtual string ToString()
{
    ...
}
```

사실, `ToString`의 기본 구현이 길고 정교한 코드 덩어리라고 생각하지 않도록, 그것이 다음과 같이 구현되어 있다 해도 놀라지 않을 것입니다:

```csharp
public virtual string ToString()
{
    return GetType().FullName;
}
```

`GetType`은 `System.Object`가 정의한 또 다른 메서드입니다. 그것은 `Type` 형식의 객체를 반환하며, `FullName`은 형식의 네임스페이스와 이름을 반환하는 `Type` 클래스의 속성입니다.

어쨌든, `virtual` 키워드에 주목하십시오. 이 키워드는 어떤 클래스나 구조체든 `System.Object`에 선언된 것을 대체하는 맞춤형 `ToString` 메서드를 제공할 수 있다는 것을 뜻합니다. 이것을 메서드 재정의(overriding)라고 하며, `override` 키워드를 사용하여 합니다. 맞춤형 `ToString` 메서드를 제공하려면 다음과 같이 선언합니다:

```csharp
public override string ToString()
{
    ...
}
```

메서드에 대한 다른 모든 것 — `public` 키워드의 존재, `string` 반환값, 매개변수의 부재 — 은 같아야 합니다.

`virtual`과 `override` 키워드는 밀접하게 관련됩니다. 한 클래스의 `virtual` 메서드는 파생 클래스의 `override` 메서드로 대체될 수 있습니다. 이에 대해서는 19장에서 더 다루겠습니다.

맞춤형 `ToString` 메서드는 `string` 형식의 객체를 반환해야 하며, 자주 표시를 위한 데이터 서식화에 `String.Format` 정적 메서드를 사용합니다. 다음은 그런 `ToString` 메서드를 가진 `Date` 구조체의 새 버전입니다.

**StructureWithToString.cs**

```csharp
//------------------------------------------------------
// StructureWithToString.cs (c) 2006 by Charles Petzold
//------------------------------------------------------
using System;

struct Date
{
    public int year = 1;
    public int month;
    public int day;

    public static bool IsLeapYear(int year)
    {
        return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0);
    }

    static int[] daysCumulative = { 0, 31, 59, 90, 120, 151,
                                    181, 212, 243, 273, 304, 334 };

    public int DayOfYear()
    {
        return daysCumulative[month - 1] + day +
            (month > 2 && IsLeapYear(year) ? 1 : 0);
    }

    static string[] strMonths = { "Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"};

    public override string ToString()
    {
        return String.Format("{0} {1} {2}", day, strMonths[month - 1], year);
    }
}

class StructureWithToString
{
    static void Main()
    {
        Date dateMoonWalk = new Date();

        dateMoonWalk.year = 1969;
        dateMoonWalk.month = 7;
        dateMoonWalk.day = 20;

        Console.WriteLine("Moon walk: {0}, Day of Year: {1}", 
            dateMoonWalk, dateMoonWalk.DayOfYear());
    }
}
```

`ToString`은 물론 인스턴스 메서드이므로 `Date` 구조체의 필드를 직접 참조할 수 있습니다. 그것은 또한 월 이름의 정적 배열을 사용하고, 날짜를 유럽식으로 서식화하기로 선택합니다.

이제 `Main`은 `dateMoonWalk` 같은 인스턴스를 `Console.WriteLine`에 전달하기만 하면 날짜를 표시할 수 있습니다. `Console.WriteLine`은 객체를 `String.Format`에 전달하고, `String.Format`은 객체의 `ToString` 메서드를 호출하며, 그 메서드도 `String.Format`을 호출합니다.

하지만 유효하지 않은 날짜의 문제가 훨씬 더 심각해지고 있습니다. 다음 두 문장을 시도해 보십시오:

```csharp
Date dateDefault = new Date();
Console.WriteLine(dateDefault);
```

`Date`의 `ToString` 메서드는 이제 `strMonths`에 -1 인덱스로 접근하려 시도하기 때문에 예외를 던집니다. `DayOfYear`도 비슷한 문제가 있습니다. 그것은 `ToString`이나 `DayOfYear`에 잘못이 있어서 고쳐야 한다는 것을 시사할 수 있습니다. 하지만 그렇지 않습니다. 문제는 훨씬 더 일찍, `Date`가 애초에 유효하지 않은 날짜를 생성하도록 허용할 때 발생합니다. 그런 일이 일어나는 것을 막아야 합니다.

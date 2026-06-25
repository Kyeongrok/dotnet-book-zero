# 17장. 필드와 속성 (Fields and Properties)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 17장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 17`)를 그대로 옮겼습니다.

클래스와 구조체에는 여러 종류의 멤버가 있는데, 가장 두드러진 것은 필드, 메서드, 생성자, 속성(property)입니다. 이 책에서 이미 여러 속성을 만났지만, .NET의 큰 틀에서 속성이 얼마나 중요해졌는지 아직 강조하지 않았습니다. C#이 Microsoft에서 처음 등장했을 때, 속성은 단지 프로그래머를 위한 문법적 편의처럼 보였습니다. 최근 몇 년간 속성은 .NET Framework의 극도로 중요한 기능으로 진화했습니다.

속성이 매우 중요해진 것은 대부분 XML이 중요해졌기 때문입니다. Windows Presentation Foundation(WPF) 같은 최근 프로그래밍 인터페이스에서, 프로그래머는 창과 컨트롤의 레이아웃을 정의할 때 XML 기반의 Extensible Application Markup Language(XAML)을 사용할 수도 있습니다.

다음은 약간의 WPF 코드입니다:

```csharp
Button btn = new Button();
btn.Foreground = Brushes.LightSeaGreen;
btn.FontSize = 32;
btn.Content = "Hello, WPF!";
```

매개변수 없는 생성자 뒤에 `Button` 클래스의 세 속성을 설정하는 코드가 사용된 것에 주목하십시오. 다음은 XAML의 동등물입니다:

```xml
<Button Foreground="LightSeaGreen" FontSize="32" 
        Content="Hello, WPF!" />
```

코드와 XAML 사이의 이 변환이 이렇게 쉽고 직관적인 것은 주로 `Button`이 매개변수 없는 생성자를 갖고 색, 글꼴 크기, 내용을 설정하는 속성을 정의하기 때문입니다. `Button`이 매개변수가 있는 생성자만 가졌고, 특성을 설정하는 데 속성이 아니라 다양한 메서드를 가졌다면 변환이 얼마나 엉망이 될지 상상해 보십시오.

`Date` 클래스에 속성을 좀 넣어 봅시다. 분명히 그것을 고칠 무언가가 필요한데, 15장에서 `Date` 클래스의 세 매개변수 생성자에 구현된 일관성 검사에도 불구하고 클래스가 여전히 유효하지 않은 날짜로부터 안전하지 않기 때문입니다. 클래스를 사용하는 프로그램이 생성자 중 하나로 유효한 날짜를 생성한 다음 필드 한두 개를 설정하기만 하면 날짜를 유효하지 않게 만들 수 있습니다:

```csharp
Date dt = new Date(2007, 2, 2);
dt.day = 31;
```

이것이 가능한 것은 필드가 공개이기 때문입니다. 클래스를 사용하는 프로그램이 클래스의 필드를 바꾸지 못하게 하려면, 그것들을 private으로 만들어야 합니다:

```csharp
private int year;
private int month;
private int day;
```

`private`이 기본값이므로, 접근 한정자를 완전히 제거하기만 하면 됩니다:

```csharp
int year;
int month;
int day;
```

그것은 유효하지 않은 날짜 문제를 해결하지만, 심각한 대가를 치릅니다. 우연히 `Date` 객체를 만난 코드는 그 객체가 나타내는 날짜가 무엇인지 알아낼 수조차 없습니다! (음, 전적으로 사실은 아닙니다. 일부 코드는 `ToString`을 호출한 다음 반환된 문자열을 검사하여 날짜를 알아낼 수 있습니다.) 더 나은 해결책은 필드를 공개로 만들되 읽기 전용으로 표시하는 것입니다:

```csharp
public readonly int year;
public readonly int month;
public readonly int day;
```

`readonly` 한정자는 필드에만 사용할 수 있습니다. 구조체로 작업하는 것이 아니라면, 선언에서 읽기 전용 필드를 초기화할 수 있습니다:

```csharp
public readonly int year = 1;
```

생성자에서도 읽기 전용 필드를 설정할 수 있습니다:

```csharp
class Date
{
    public readonly int year, month day;

    public Date(int year, int month, int day)
    {
        this.year = year;
        ...
    }
    ...
}
```

하지만 생성자가 끝난 후에는, 읽기 전용 필드가 고정되어 바꿀 수 없습니다.

필드에 `readonly`를 사용하면 본질적으로 `Date` 객체를 불변(immutable)으로 만듭니다. 생성 시 값을 설정하고, 그다음에는 그것에 묶입니다. 그것이 반드시 나쁜 것은 아닙니다. 불변 객체가 어떤 경우에는 바로 필요한 것일 수 있습니다. .NET Framework의 `DateTime` 구조체는 불변입니다.

지금쯤 필드와 메서드에 사용할 수 있는 여러 한정자를 보았습니다. 이 한정자들은 항상 필드의 형식이나 메서드의 반환 형식 앞에 나타나지만, 자기들끼리는 어떤 순서로든 있을 수 있습니다.

여러분이 본 접근 한정자는 `public`과 `private`입니다. (사실 세 가지 접근 한정자가 더 있습니다 — `protected`, `internal`, `internal protected`.) 이 다섯 한정자는 상호 배타적이며, 필드나 메서드가 클래스(또는 구조체) 바깥에서 접근 가능한지 아니면 그 사용이 클래스 내부로 제한되는지를 나타냅니다.

`static` 한정자는 필드나 메서드가 클래스의 인스턴스가 아니라 클래스(또는 구조체)와 연결되어 있음을 나타냅니다. 정적 필드나 메서드는 클래스나 구조체 이름을 앞에 붙여 참조합니다. 인스턴스 필드나 메서드는 객체 이름을 앞에 붙여 참조합니다. 정적 메서드는 같은 클래스나 구조체의 인스턴스 필드를 참조할 수 없고, 인스턴스 메서드를 호출할 수 없습니다.

`const`를 사용하여 상수를 생성할 수 있습니다. 상수가 필드라고 말하는 것은 그다지 정확하지 않습니다. (C# Language Specification은 그것들을 §10.3과 §10.4 두 개의 별도 섹션에서 다룹니다. 하지만 .NET Framework 클래스 라이브러리 문서에서는 상수가 Fields 범주 아래에 나열됩니다.) 지역 상수(즉, 메서드 안에 선언된 상수)에서처럼, 상수의 값은 선언에서 설정되어야 하고 컴파일 시점에 사용 가능해야 합니다. 상수의 값은 코드로 바꿀 수 없습니다. 상수에는 `static` 키워드를 사용할 수 없지만, 상수는 본질적으로 정적이며 클래스의 모든 인스턴스 사이에서 공유됩니다. 상수 필드가 공개이면, 클래스 이름을 앞에 붙여 클래스 바깥에서 참조할 수 있습니다. `Math.PI`는 상수입니다.

`readonly` 한정자는 필드에만 유효합니다. 읽기 전용 필드의 값은 선언이나 생성자로 설정되어야 합니다. 생성자가 끝난 후에는, 읽기 전용 필드를 수정할 수 없습니다.

`static`, `const`, `readonly` 한정자는 다소 관련됩니다. 상수는 인스턴스와 관계없이 단 하나의 값만 가지므로, 상수는 본질적으로 정적입니다. 읽기 전용 필드는 일반적으로 인스턴스 필드이지만, 생성자가 실행을 마친 후에는 바꿀 수 없다는 점에서 상수와 비슷해집니다.

상수를 선언하고 싶지만 값이 컴파일 시점에 사용 가능하지 않은 경우가 있습니다. `new` 식을 사용하여 상수를 설정하려 하면 그렇습니다:

```csharp
const Date dateSputnik = new Date(1957, 10, 4);     // 작동하지 않습니다!
```

`new`를 사용하는 식은 런타임에만 실행될 수 있습니다. C# Language Specification §10.4.2.1에 해결책이 있습니다. `const` 대신 `static readonly`를 사용하십시오:

```csharp
static readonly Date dateSputnik = new Date(1957, 10, 4);
```

하지만 이것은 `dateSputnik`이 다른 `Date` 객체로 설정될 수 없다는 것만 보장합니다. `dateSputnik`이 참조하는 `Date` 객체가 불변이 되도록 정의되지 않는 한, 그 객체 자체가 바뀌는 것으로부터 면역이라는 것은 보장하지 않습니다.

생성자가 끝난 후 바꿀 수 없는 읽기 전용 필드를 가진 불변 `Date` 객체에 만족할 수 있습니다. 하지만 나중에 바뀔 수 있는 `Date` 객체를 원할 수도 있습니다. 그렇다면 다른 접근법을 추구해 봅시다. 필드를 private으로 유지하되, private 필드에 접근하고 바꿀 수 있는 메서드를 클래스에 제공해 봅시다. private 필드를 바꾸는 메서드는 일관성 검사도 수행하고 유효하지 않은 날짜의 생성을 막을 수 있습니다.

전통적으로, 그런 메서드는 Set과 Get이라는 단어로 시작합니다. 다음은 private `year` 필드를 바꾸는 공개 `SetYear` 메서드입니다:

```csharp
public void SetYear(int year)
{
    if (year < 1)
        throw new ArgumentOutOfRangeException("Year");

    this.year = year;
}
```

메서드는 공개입니다. 필드는 private입니다. 이 일관성 검사에는 사실 곧 다룰 문제가 있습니다. 지금으로서는, 일반적인 아이디어를 분명히 이해할 것입니다. Set 메서드는 유효하지 않은 날짜를 막는 코드를 담을 수 있습니다. `GetYear` 메서드는 꽤 간단합니다:

```csharp
public int GetYear()
{
    return year;
}
```

두 메서드는 다소 대칭적입니다. `SetYear` 메서드는 단일 `int` 인수와 (`void` 키워드로 표시되는) 반환값 없음을 갖습니다. `GetYear` 메서드는 인수가 없지만 `int`를 반환합니다. 마찬가지로, `SetMonth`, `GetMonth`, `SetDay`, `GetDay` 메서드도 작성할 수 있습니다.

이제 세 매개변수 생성자로 `Date` 객체를 생성하거나, 매개변수 없는 생성자로 `Date` 객체를 생성한 다음 Set 메서드를 호출할 수 있습니다:

```csharp
Date dateSputnik = new Date();
dateSputnik.SetYear(1957);
dateSputnik.SetMonth(10);
dateSputnik.SetDay(4);
```

마찬가지로, `GetYear`, `GetMonth`, `GetDay` 메서드로 연도, 월, 일에 접근할 수 있습니다.

하지만 말했듯이, 그것은 전통적인 접근법입니다. C#으로 프로그래밍할 때는 대신 속성을 사용할 수 있는데, 이는 조금 더 깔끔하고, 조금 더 쉽고, 조금 더 예쁩니다.

메서드, 필드, 생성자처럼, 속성은 클래스와 구조체의 멤버입니다. 우리는 이미 기본 데이터 형식의 일부 속성을 만났습니다. `String` 클래스의 `Length` 속성은 문자열의 문자 수를 나타냅니다. `Array` 클래스는 `Length` 속성과 `Rank` 속성을 모두 정의합니다. 이 모든 속성이 마침 읽기 전용이지만, 여러분이 클래스와 구조체에 선언하는 속성은 그럴 필요가 없습니다.

사용 시, 속성은 정확히 필드처럼 보입니다. 다음은 `Year`, `Month`, `Day`라는 이름의 속성을 사용하여 `Date` 객체를 정의하는 방법입니다:

```csharp
Date dateSputnik = new Date();
dateSputnik.Year = 1957;
dateSputnik.Month = 10;
dateSputnik.Day = 4;
```

속성 이름은 종종 대문자로 시작합니다. 속성을 마치 필드인 것처럼 설정할 수 있듯이, 속성을 마치 필드인 것처럼 접근할 수 있습니다:

```csharp
Console.WriteLine("Sputnik was launched in " + dateSputnik.Year);
```

두 코드 모두 Set과 Get 메서드를 사용하는 동등한 코드보다 더 매력적이고 읽기 쉽습니다.

그러면서도 속성은 코드를 담고 있으므로 Set과 Get 메서드만큼 강력합니다. 그런 이유로, 속성은 종종 "스마트" 필드라고 불리는데, 필드를 설정하고 접근하는 데 (일관성과 유효성 검사를 위한) 약간의 코드를 추가할 수 있기 때문입니다. 종종 공개 속성은 private 필드(때때로 "지원 필드(backing field)"라고 함)와 연결되지만, 그것이 요건은 아닙니다.

속성 선언에는 C#에서 메서드와 필드 모두로부터 구별되는 특별한 문법이 있습니다. 다음은 앞에 보인 `SetYear`와 `GetYear` 메서드와 기능적으로 동등한 `Year` 속성의 선언입니다:

```csharp
public int Year
{
    set
    {
        if (value < 1)
            throw new ArgumentOutOfRangeException("Year");

        year = value;
    }
    get
    {
        return year;
    }
}
```

속성 선언은 선택적 접근 한정자로 시작합니다. 속성은 매우 자주 공개입니다. 속성은 `static` 한정자나 메서드에 사용되는 다른 어떤 한정자도 포함할 수 있습니다. 그다음에 속성의 형식이 옵니다. 여기서는 `int`입니다. 그것은 앞의 `SetYear` 메서드의 인수 형식이자 `GetYear` 메서드의 반환 형식입니다. 그 대칭이 두 메서드가 하나의 속성으로 결합될 수 있는 방법입니다.

속성의 이름은 `Year`입니다. 왼쪽 중괄호가 뒤따릅니다. 그것이 컴파일러가 그것이 메서드나 필드가 아님을 아는 방법입니다. `Year`가 메서드라면 왼쪽 괄호가 뒤따를 것입니다. `Year`가 필드라면 쉼표, 등호, 또는 세미콜론이 뒤따를 것입니다.

바깥 중괄호 안에는 `get`과 `set`이라는 단어로 시작하는 한두 개의 섹션(접근자(accessor)라고 함)이 있습니다. 종종 두 섹션이 모두 존재합니다. `get` 접근자만 존재하면 속성은 읽기 전용입니다. (모두가 여러분이 속성에 대해 말하고 있다는 것을 알도록 "get 전용" 또는 "gettable"이라고 말하고 싶을 수 있습니다.) 속성은 `set` 접근자만 가질 수 있지만, 그것은 다소 드뭅니다. `get`과 `set`이라는 단어는 변수 이름으로 사용할 수 있기 때문에 C# 키워드로 간주되지 않습니다. 그것들은 속성 선언의 이 특정 위치에서만 특별한 의미를 가집니다. 속성 선언의 본문 안에서, `set`과 `get` 둘 다 또 다른 중괄호 쌍이 뒤따릅니다. `set` 접근자에서 특별한 단어 `value`는 속성에 설정되는 값을 가리킵니다. `get` 접근자는 값을 반환하기 위해 `return` 문을 가져야 합니다.

속성은 사실 공통 언어 명세(CLS)의 일부가 아니며 중간 언어로 구현되지도 않습니다. 예를 들어 `Year`라는 이름의 속성을 선언하면, C# 컴파일러는 속성 코드를 담은 `set_Year`와 `get_Year`라는 이름의 메서드를 만들어 냅니다. (C++ 같은) 속성을 지원하지 않는 언어를 사용한다면, 이 메서드 이름을 사용하여 속성을 참조해야 합니다. C# 클래스에 컴파일러가 생성하는 이름과 중복되는 메서드 이름을 가질 수 없습니다. (C# Language Specification §10.2.7.1 참고.) `Year` 속성을 선언하면, `get_Year`라는 이름의 메서드도 선언할 수 없습니다.

.NET에 경험이 많은 프로그래머들은 거의 인스턴스 필드는 항상 private이어야 하고, 이 private 필드에 대한 공개 접근은 유효하지 않은 값을 막는 공개 속성을 통해 이루어져야 한다는 결론에 도달했습니다. 공개 속성은 항상 대문자로 시작하는 이름을 가지고, private 필드는 종종 소문자나 어쩌면 밑줄로 시작하는 이름을 가집니다.

`Month`와 `Day` 속성의 코드는 아직 보이지 않았는데, 부분적으로는 `Year` 속성에 보여 드린 코드가 마음에 들지 않기 때문입니다. 그것에 문제가 있다고 언급했습니다. 다음과 같이 `Date` 객체를 생성한다고 가정해 봅시다:

```csharp
Date dt = new Date(2008, 2, 29);
```

2008년은 윤년이므로 그것은 유효한 날짜입니다. 하지만 이제 `Year` 속성이 다른 것으로 설정된다고 가정해 봅시다:

```csharp
dt.Year = 2007;
```

이제 그것은 유효하지 않은 날짜이지만, 위에 작성된 `Year` 속성은 그 문제를 잡지 못했습니다. 다음은 더 나은 `Year` 속성입니다:

```csharp
public int Year
{
    set
    {
        if (value < 1 || (!IsLeapYear(value) && Month == 2 && 
                                                Day == 29))
            throw new ArgumentOutOfRangeException("Year");

        year = value;
    }
    get
    {
        return year;
    }
}
```

이 향상된 `Year` 속성으로도, 일부 일관성 검사 문제가 지속됩니다. 다시 그 윤일 날짜입니다:

```csharp
Date dt = new Date(2008, 2, 29);
```

이제 프로그램이 세 속성을 다른 것으로 설정합니다:

```csharp
dt.Year = 2007;
dt.Month = 3;
dt.Day = 1;
```

결과 날짜가 유효하다는 것이 코드에서 분명하지만, 그래도 `Year` 속성이 설정되자마자 예외가 발생합니다. 문장의 순서를 재배열하면 아무도 불평하지 않습니다:

```csharp
dt.Month = 3;
dt.Day = 1;
dt.Year = 2007;
```

이 문제는 해결할 수 없습니다. 프로그램이 새 날짜를 설정할 수 있게 하는 공개 속성을 제공하고 싶고 유효하지 않은 날짜를 막고 싶다면, 일부 코드 시퀀스는 작성된 순서로 작동하지 않을 것입니다. 하지만 말할 수 있는 최악은 코드가 과보호적이라는 것뿐입니다.

다음 파일은 오로지 `Date`라는 이름의 클래스만 다룹니다. 이것이 `Date`의 최종 버전이므로 자체 파일(Date.cs라는 이름)에 있고 다른 프로그램에서 사용될 수 있습니다. 클래스는 `Year`, `Month`, `Day` 속성을 담고 있습니다. 저는 클래스를 private 필드로 시작하고 공개 속성이 뒤따르도록 배열하는 것을 좋아합니다. 그다음에 생성자, 그다음에 메서드가 옵니다. 이 메서드들 중에는 세 속성이 모두 유효하지 않은 날짜의 발생을 막기 위해 사용하는 `IsConsistent`라는 이름의 정적 메서드가 있습니다.

**Date.cs**

```csharp
//-------------------------------------
// Date.cs (c) 2006 by Charles Petzold
//-------------------------------------
using System;

class Date
{
    // private 필드
    int year = 1;
    int month = 1;
    int day = 1;

    // 공개 속성
    public int Year
    {
        set
        {
            if (!IsConsistent(value, Month, Day))
                throw new ArgumentOutOfRangeException("Year");

            year = value;
        }
        get
        {
            return year; 
        }
    }

    public int Month
    {
        set
        {
            if (!IsConsistent(Year, value, Day))
                throw new ArgumentOutOfRangeException("Month = " + value);

            month = value;
        }
        get
        {
            return month; 
        }
    }

    public int Day
    {
        set
        {
            if (!IsConsistent(Year, Month, value))
                throw new ArgumentOutOfRangeException("Day");

            day = value;
        }
        get
        {
            return day; 
        }
    }

    // 매개변수 없는 생성자
    public Date()
    {
    }

    // 매개변수가 있는 생성자
    public Date(int year, int month, int day)
    {
        Year = year;
        Month = month;
        Day = day;
    }

    // 속성이 사용하는 private 메서드
    static bool IsConsistent(int year, int month, int day)
    {
        if (year < 1)
            return false;

        if (month < 1 || month > 12)
            return false;

        if (day < 1 || day > 31)
            return false;

        if (day == 31 && (month == 4 || month == 6 ||
                           month == 9 || month == 11))
            return false;

        if (month == 2 && day > 29)
            return false;

        if (month == 2 && day == 29 && !IsLeapYear(year))
            return false;

        return true;
    }

    // 공개 속성
    public static bool IsLeapYear(int year)
    {
        return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0);
    }

    static int[] daysCumulative = { 0, 31, 59, 90, 120, 151,
                                    181, 212, 243, 273, 304, 334 };

    public int DayOfYear()
    {
        return daysCumulative[Month - 1] + Day +
            (Month > 2 && IsLeapYear(Year) ? 1 : 0);
    }

    static string[] strMonths = { "Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                  "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"};

    public override string ToString()
    {
        return String.Format("{0} {1} {2}", Day, 
            strMonths[Month - 1], Year);
    }
}
```

세 매개변수 생성자가 필드가 아니라 속성을 설정하는 것에 주목하십시오. 속성의 set 접근자조차도 필드에 접근하는 대신 다른 속성을 참조합니다. 이것은 요건이 아닙니다. 클래스의 메서드는 클래스 속성이나 필드 자체 중 하나를 사용할 수 있습니다. 하지만 제가 왜 필드 접근을 최소한으로 유지하도록 클래스를 구조화하는 것을 좋아하는지 곧 보게 됩니다.

다음은 `Date` 클래스를 테스트하는 간단한 프로그램입니다:

**PropertyTest.cs**

```csharp
//---------------------------------------------
// PropertyTest.cs (c) 2006 by Charles Petzold
//---------------------------------------------
using System;

class PropertyTest
{
    static void Main()
    {
        Date dateMoonWalk = new Date();
        
        dateMoonWalk.Year = 1969;
        dateMoonWalk.Month = 7;
        dateMoonWalk.Day = 20;

        Console.WriteLine("Moon walk: {0}, Day of Year: {1}", 
            dateMoonWalk, dateMoonWalk.DayOfYear());
    }
}
```

Date.cs와 PropertyTest.cs 둘 다 `PropertyTest` 프로젝트의 일부입니다. 클래스가 제대로 작동하는지 확인하기 위해 다른 날짜로 실험할 수 있습니다. 물론, 실제 프로그램에서는 `Date`가 예외를 발생시킬 가능성이 있는 어떤 코드든 `try` 블록에 넣어야 합니다.

때때로 특정 코드 덩어리가 메서드여야 하는지 속성이어야 하는지 분명하지 않습니다. 속성은 종종 객체의 특성으로 간주되는 반면, 메서드는 종종 행동을 수행합니다. 객체 자체가 명사라면, 속성은 형용사이고 메서드는 동사입니다. get과 set이라는 단어를 메서드와 연관시킬 수 있다면, 아마 그것을 속성으로 만들고 싶을 것입니다. 예를 들어 저라면 `DayOfYear`를 읽기 전용 속성으로 만드는 쪽으로 기울 것입니다. 유일한 실제 규칙은 이것입니다. 값을 얻는 데 매개변수가 필요하거나 값을 설정하는 데 추가 매개변수가 필요하다면, 그것은 메서드여야 합니다.

날짜를 캡슐화한다는 아이디어를 처음 시작했을 때, 그것을 클래스나 구조체로 구현하는 것을 탐구했습니다. 곧 구조체를 사용하는 데 뚜렷한 문제가 있다는 것이 분명해졌습니다. 매개변수 없는 생성자로 구조체에서 객체가 생성될 때, 필드를 0이나 `null` 외의 다른 무엇으로도 초기화할 방법이 없습니다.

다시 우리 자신에게 질문해 봅시다. 어떻게 `Date`를 구조체로 구현하면서 매개변수 없는 생성자가 객체를 생성하는 데 사용될 때 유효하지 않은 날짜를 막을 수 있을까요?

큰 힌트: 속성의 get 접근자가 반드시 그저 필드의 값을 반환해야 하는 것은 아닙니다.

get 접근자는 필드의 값 더하기 1을 반환할 수 있습니다. 다시 말해, private `year`, `month`, `day` 필드는 0 기반일 수 있지만, 공개 `Year`, `Month`, `Day` 속성은 1 기반일 수 있습니다. 다음은 이 기법을 사용하는 수정된 `Year` 속성입니다:

```csharp
public int Year
{
    set
    {
        if (!IsConsistent(value, Month, Day))
            throw new ArgumentOutOfRangeException("Year");

        year = value - 1;
    }
    get
    {
        return year + 1;
    }
}
```

유일한 차이는 set 접근자가 `year` 필드를 `value` 빼기 1로 설정하고, get 접근자가 `year` 필드 더하기 1을 반환한다는 것입니다. 기본 `year` 필드는 0이지만 `Year` 속성은 1을 반환합니다. 속성은 필드 주위에 일종의 버퍼를 제공하므로, 클래스나 구조체의 내부를 바깥에서 보이는 것과 다르게 만들 수 있습니다.

그 달의 일수를 공개 속성으로 사용할 수 있게 하고 싶다고 가정해 봅시다. 문자열 배열 형식의 공개 정적 속성을 정의하고 월 이름의 전체 배열을 그냥 반환할 수 있습니다:

```csharp
public static string[] MonthNames
{
    get
    {
        return strMonths;
    }
}
```

그러면, 예를 들어 프로그램이 1월의 약어 이름을 원한다면, 식은 `Date.MonthNames[0]`이 될 것입니다. 속성이 전체 배열을 반환하는 것처럼 보이지만, 사실은 배열에 대한 참조만 반환하고 있는 것인데, 그 참조는 그다음 속성에 접근하는 코드에 의해 인덱싱됩니다. (`System.Globalization` 네임스페이스의 `DateTimeFormatInfo` 클래스에는 문자열 배열을 반환하는 `MonthNames` 속성이 있지만, 월 이름은 특정 문화권과 언어에 특화되어 있습니다.)

클래스가 속성과 다소 비슷하게 선언되는 인덱서(indexer)라는 특별한 멤버를 갖는 것도 가능합니다. 인덱서는 항목의 컬렉션을 저장하는 클래스나 구조체를 위한 것이므로 `Date` 클래스에 그다지 적합하지 않습니다.

하지만 예를 들어 `dt`라는 이름의 특정 `Date` 객체에 대해, 때때로 속성 `dt.Year`를 `dt[0]`으로, 속성 `dt.Month`를 `dt[1]`로, 속성 `dt.Day`를 `dt[2]`로 참조하는 것이 편리한 특정 애플리케이션이 있다고 가정해 봅시다. 사실상 객체를 마치 배열인 것처럼 인덱싱하고 싶은 것입니다.

다음은 그런 인덱서가 어떤 모습일지입니다:

```csharp
public int this[int i]
{
    get
    {
        switch (i)
        {
        case 0: return Year;
        case 1: return Month;
        case 2: return Day;
        default: throw ArgumentOutOfRangeException("index = " + i);
        }
    }
}
```

인덱서의 선언이 `this`라는 이름의 속성과 닮은 것으로 시작하고, 그다음에 인덱서의 값을 담은 대괄호가 뒤따르는 것에 주목하십시오. 여기 구현된 대로, 이것은 읽기 전용 인덱서이지만, 원한다면 set 로직도 만들 수 있습니다.

인덱스가 다른 형식이면 여러 인덱서를 가질 수 있습니다. 그것이 정수일 필요는 없습니다. 다음 것은 텍스트 인덱스를 지정할 수 있게 해 줍니다:

```csharp
public int this[string str]
{
    get
    {
        switch (str.ToLower())
        {
        case "year": return Year;
        case "month": return Month;
        case "day": return Day;
        default: throw ArgumentOutOfRangeException("index = " + i);
        }
    }
}
```

이런 인덱서로, `dt`가 `Date` 형식의 객체라면 `dt["MONTH"]`는 월을 얻습니다.

.NET 문서에서 인덱서는 종종 속성 이름 `Item`으로 나타납니다. (`String` 클래스에서 이름은 `Chars`입니다.) C#으로 프로그래밍할 때, 인덱서를 참조하는 데 그 이름을 절대 사용하지 않습니다. 그냥 객체를 인덱싱합니다. 속성에서처럼, C#은 `get_Item`과 `set_Item`이라는 이름의 메서드를 생성하여 인덱서를 만들어 냅니다.

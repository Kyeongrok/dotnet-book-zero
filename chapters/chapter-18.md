# 18장. 상속 (Inheritance)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 18장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 18`)를 그대로 옮겼습니다. 이 장의 프로젝트는 17장의 `Date.cs`에 대한 링크가 필요합니다.

어떤 클래스도 섬이 아닙니다. 모든 클래스는 어떤 식으로든 서로 관련되어 있습니다. 모든 클래스는 자동으로 `ToString`과 `Equals`라는 이름의 메서드를 갖는데, 이 두 메서드가 `System.Object` 클래스 — C# 키워드 `object`로도 지칭되는 클래스 — 에 정의되어 있기 때문입니다. 다른 모든 클래스가 `ToString`과 `Equals` 메서드를 담는 것은 모든 클래스가 궁극적으로 `System.Object`로부터 파생(또는 상속)하기 때문입니다.

상속은 객체 지향 프로그래밍의 주요 기능 중 하나입니다. 새 클래스가 기존 클래스로부터 파생할 때(또는 기존 클래스를 서브클래싱(subclass)할 때), 그것은 기존 클래스에 선언된 모든 비공개(non-private) 메서드, 속성, 필드를 상속합니다. 그러면 새 클래스는 그 메서드, 속성, 필드에 추가하거나 그것들을 교체하여 기존 클래스를 확장할 수 있습니다. 그 과정은 누적적입니다. 클래스는 자신에게 선언된 모든 비공개 메서드, 속성, 필드와, `System.Object`로 거슬러 올라가는 모든 조상 클래스의 것들을 담습니다.

이것은 모두 코드를 재사용하는 것에 관한 것입니다. 상속은 이미 작성된 코드를 재사용하는 구조화된 방법을 제공하지만, 또한 코드를 더 유용하거나 편리하게 만드는 방식으로 변경하거나 향상시키는 방법도 제공합니다.

상속 능력은 클래스와 구조체의 큰 차이 중 하나입니다. 구조체는 상속을 허용하지 않습니다. 모든 구조체는 암묵적으로 `System.ValueType`으로부터 파생하는데, 그 자체는 `System.Object`로부터 파생합니다. 하지만 구조체로부터 상속하는 클래스를 정의하거나, 다른 구조체로부터 상속하는 구조체를 정의할 수 없습니다. 구조체를 일단 정의하면, 그것이 종착점입니다.

상속을 사용하고 싶은 이유는 많습니다. 대부분의 요구 사항에는 괜찮지만 단지 몇 가지 작은 변경이 필요한 클래스가 있다고 가정해 봅시다. 소스 코드에 접근할 수 있더라도 원래 클래스를 바꾸고 싶지 않을 수 있습니다. 어쩌면 그 클래스가 다른 애플리케이션에서 잘 작동하고 있어서, "고장 나지 않았으면 고치지 마라"는 규칙을 현명하게 존중할 수 있습니다. 또는 어쩌면 코드에 접근할 수 없을 수 있습니다. 어쩌면 그 클래스가 동적 링크 라이브러리에 컴파일된 형태로만 제공될 수 있습니다.

(다소 시시해 보일 수 있는 상속 사용의 또 다른 이유는 이것입니다. 객체 지향 프로그래밍에 관한 책을 쓰고 있다고 가정해 봅시다. 앞 장에서 방금 `Date`라는 완전한 클래스를 제시했고, 이제 거기에 몇 가지 기능을 추가하고 싶습니다. 그냥 거기서 파생하여 새 기능을 그런 식으로 보여 줄 수 있는데, 왜 앞 클래스를 지금보다 더 길게 만들겠습니까?)

하지만 대부분 상속은 프로그래머가 코드 중복을 피할 수 있게 해 주는 구조적 메커니즘으로 사용됩니다. 종종 프로그래머는 특정 작업이 여러 클래스를 필요로 한다는 것을 알게 됩니다. 추가 작업과 설계를 통해, 이 클래스들 중 둘이 코드의 약 75%를 공유할 수 있을 것처럼 보입니다. 이 클래스들 중 하나가 다른 하나로부터 상속하여, 아마 메서드 한두 개를 교체하고, 아마 메서드 한두 개를 추가하고, 필요한 무엇이든 하는 것이 합리적입니다. 객체 지향 설계는 그 자체로 예술(이자 과학)이며, 이 책은 표면만 긁을 뿐입니다.

운이 좋다면, 여러분보다 앞선 프로그래머들이 자신의 기술을 사용하여 지능적인 상속 구조를 보이는 객체 지향 라이브러리를 만들었을 것입니다. Windows Presentation Foundation을 사용하여 Windows 애플리케이션을 작성한다면, 버튼, 스크롤바 등 시각적 사용자 인터페이스 객체인 컨트롤을 많이 다루게 됩니다. 이 컨트롤들은 방대한 상속 계층 구조에 선언되어 있는데, 그중 아주 일부만 여기 보입니다:

```
Control
 ContentControl
  Label
  ButtonBase
   Button
   RepeatButton
   ToggleButton
    CheckBox
    RadioButton
 RangeBase
  ScrollBar
  ProgressBar
  Slider
```

이 형식은 상속을 보여 주는 표준적인 방법입니다. 들여쓰기의 각 추가 수준은 또 다른 상속 수준을 보여 줍니다. 예를 들어, `ContentControl`은 `Control`로부터 파생하고, `Label`과 `ButtonBase` 모두 `ContentControl`로부터 파생합니다. (보이지 않는 것은 `Control`이 `FrameworkElement`로부터 파생하고, 그것이 `UIElement`로부터, 그것이 `Visual`로부터, 그것이 `DependencyObject`로부터, 그것이 `DispatcherObject`로부터, 그것이 `Object`로부터 파생한다는 사실입니다.)

일반적으로, 클래스가 다른 클래스로부터 파생함에 따라 덜 일반화되고 더 구체적이 됩니다. Windows Presentation Foundation은 기존 컨트롤로부터 서브클래싱하여 그것들을 훨씬 더 구체적으로 만들 수 있게 해 줍니다 — 예를 들어, 항상 빨간 이탤릭체 텍스트를 가진 버튼.

이 장에서는 앞 장에 보인 최종 `Date` 클래스로부터 파생하는 `ExtendedDate`라는 클래스를 만들겠습니다.

가장 단순한 서브클래싱 문법은 다음과 같습니다:

```csharp
class ExtendedDate: Date
{
}
```

`ExtendedDate` 클래스의 이름 뒤에 콜론이 오고, 그다음 그것이 서브클래싱하는 클래스의 이름, 이 경우 `Date`가 옵니다. `Date`는 `ExtendedDate`의 기반 클래스(base class)로 알려져 있습니다. 많은 프로그래머가 콜론 앞에 공백을 두지만 필수는 아닙니다. 클래스를 선언할 때 기반 클래스를 나타내지 않으면, 그 클래스는 `object`로부터 파생하는 것으로 가정됩니다. 클래스는 다른 하나의 클래스로부터만 상속할 수 있습니다. 다중 상속(multiple inheritance) — 클래스가 여러 클래스로부터 상속할 수 있는 일부 객체 지향 언어의 기능 — 은 C#에서 지원되지 않습니다.

`ExtendedDate`의 단순한 선언으로, `Date`의 모든 비공개 메서드, 속성, 필드를 담은 새 클래스가 정의되었습니다.

`ExtendedDate`가 `Date`로부터 상속하지 *않는* 것은 생성자입니다. 생성자는 상속되지 않습니다. 다시 말합니다. 생성자는 상속되지 않습니다.

위에 보인 단순한 `ExtendedDate` 클래스가 `Date`의 어떤 생성자도 상속하지 않기 때문에, C#은 자동으로 매개변수 없는 생성자를 제공합니다. 이 생성자는 다음과 같이 `ExtendedDate` 객체를 생성할 수 있게 해 줍니다:

```csharp
ExtendedDate exdt = new ExtendedDate();
```

그런 다음 `ExtendedDate`가 `Date`로부터 상속한 `Year`, `Month`, `Day` 속성을 사용할 수 있습니다. 하지만 `Date`에 선언된 세 매개변수 생성자를 사용하여 `ExtendedDate` 객체를 생성할 수는 없습니다.

`ExtendedDate`에 세 매개변수 생성자를 제공하고 싶다면, 명시적으로 선언해야 합니다. 그렇게 하면 C#은 더 이상 매개변수 없는 생성자를 자동으로 제공하지 않으므로, 아마 그것도 제공하고 싶을 것입니다. 다음은 `Date`와 같은 생성자를 가진 `ExtendedDate`의 버전입니다:

```csharp
class ExtendedDate: Date
{
    public ExtendedDate()
    {
    }
    public ExtendedDate(int year, int month, int day)
    {
        Year = year;
        Month = month;
        Day = day;
    }
}
```

세 매개변수 생성자가 `Date`가 정의한 세 속성을 참조하는 것에 주목하십시오. `ExtendedDate`가 그 속성들을 상속했으므로 괜찮습니다. 하지만 `ExtendedDate`에 세 매개변수 생성자를 선언하는 더 나은 방법은 그것이 `Date`의 세 매개변수 생성자를 사용하게 하는 것입니다. 이것은 특별한 문법을 필요로 합니다:

```csharp
class ExtendedDate: Date
{
    public ExtendedDate()
    {
    }
    public ExtendedDate(int year, int month, int day) : 
                   base(year, month, day)
    {
    }
}
```

매개변수 목록 뒤의 콜론에 주목하십시오. 이 콜론 뒤에는 `Date`의 기반 클래스를 가리키는 `base` 키워드가 옵니다. `base` 키워드 뒤에는 괄호 안의 세 인수가 오므로, 그것은 `Date`의 세 매개변수 생성자를 가리킵니다. 세 매개변수 `ExtendedDate` 생성자가 실행될 때, `Date`의 세 매개변수 생성자가 먼저 호출되고, 그런 다음 실행이 `ExtendedDate` 생성자 본문의 코드(있다면)로 계속됩니다.

15장에서 `base`가 아니라 `this` 키워드를 사용하여 이와 비슷한 기능을 보여 드렸습니다. 통틀어, 이 생성자 호출을 생성자 초기화자(constructor initializer)라고 합니다. 생성자 초기화자는 생성자 본문의 코드보다 먼저 같은 클래스나 기반 클래스의 다른 생성자가 실행되게 합니다.

생성자당 하나의 생성자 초기화자만 허용됩니다. 하나를 제공하지 않으면, 기반 클래스의 매개변수 없는 생성자를 호출하는 것이 여러분을 위해 제공됩니다. 다시 말해, `base()` 생성자 초기화자를 제공할 필요가 결코 없습니다. 그 초기화자는 대안을 제공하지 않으면 자동으로 생성됩니다.

일련의 클래스를 상상해 보십시오. `Instrument`는 `object`로부터 파생하고, `Woodwind`는 `Instrument`로부터, `Oboe`는 `Woodwind`로부터 파생합니다. 이 모든 클래스는 명시적 생성자 초기화자가 없는 매개변수 없는 생성자를 가집니다. `Oboe` 형식의 객체를 생성하면, `Oboe`의 생성자는 먼저 `Woodwind`의 매개변수 없는 생성자를 실행하고, 그것은 먼저 `Instrument`의 매개변수 없는 생성자를 실행하고, 그것은 먼저 `object`의 매개변수 없는 생성자를 실행하는데, 그것은 사실 아무 일도 하지 않습니다. 이 중첩된 생성자 호출 사슬의 최종 결과는 모든 매개변수 없는 생성자가 `object`로 시작하여, 그다음 `Instrument`, 그다음 `Woodwind`, 마지막으로 `Oboe` 순서로 실행된다는 것입니다. 이것은 매개변수가 있는 `Oboe`의 생성자를 사용하더라도 일어납니다. 그 생성자에 명시적 생성자 초기화자가 없으면, `object`, `Instrument`, `Woodwind`의 매개변수 없는 생성자가 `Oboe`의 생성자 코드보다 먼저 실행됩니다.

요약하면, 명시적 생성자 초기화자가 없는 생성자는 자동으로 기반 클래스의 매개변수 없는 생성자를 먼저 실행합니다. 생성자가 (`base`든 `this`든) 생성자 초기화자를 포함하면 그 생성자가 실행됩니다. 다른 어떤 것도 자동으로 일어나지 않습니다.

특히, 매개변수가 있는 생성자는 `this()` 생성자 초기화자로 명시적으로 지시하지 않는 한 같은 클래스의 매개변수 없는 생성자를 자동으로 실행하지 않습니다.

다음과 같이 생각하는 또 다른 방법이 있습니다. 프로그램이 객체를 생성할 때마다, `System.Object`의 매개변수 없는 생성자가 항상 먼저 실행되고, 그다음 객체를 생성하는 데 사용하는 클래스에 이르기까지 `object`의 모든 후손에서 적어도 하나의 생성자가 실행됩니다.

흥미로운 것은 기반 클래스의 어떤 생성자의 실행도 결코 막을 수 없다는 것입니다. 생각해 보십시오. 생성자가 기반 클래스의 매개변수 없는 생성자를 호출하는 것을 막고 싶다면, 생성자 초기화자를 제공해야 합니다. 기반 클래스의 어떤 생성자도 실행되기를 원하지 않는다면, `base`가 아니라 `this`를 사용하는 생성자 초기화자를 지정해야 합니다. 하지만 클래스의 모든 생성자에 대해 그렇게 할 수는 없습니다. 결국 생성자 호출의 순환 사슬이 되는데, 이는 상식(과 C# Language Specification §10.10.1)에 의해 금지됩니다.

기반 클래스의 어떤 생성자가 항상 실행되는 것이 중요한데, 그것이 필드가 초기화되는 방법이기 때문입니다. 모든 생성자는 사실 먼저 선언에서 초기화된 필드의 값을 설정하면서 시작합니다. 그런 다음 (생성자 초기화자로) 명시적으로든 기반 클래스의 매개변수 없는 생성자 호출로 암묵적으로든 다른 생성자가 실행됩니다. 기반 클래스의 생성자가 결코 호출되지 않으면, 기반 클래스의 필드가 초기화되지 않을 것이고, 그것은 아마 문제를 일으킬 것입니다.

다음 프로그램은 기반 클래스의 대응하는 생성자를 호출하는 두 생성자를 선언하는 `ExtendedDate`의 단순한 정의를 담고 있습니다.

**Inheritance.cs**

```csharp
//--------------------------------------------
// Inheritance.cs (c) 2006 by Charles Petzold
//--------------------------------------------
using System;

class ExtendedDate : Date
{
    public ExtendedDate()
    {
    }
    public ExtendedDate(int iYear, int iMonth, int iDay) : 
                                base(iYear, iMonth, iDay)
    {
    }
}

class Inheritance
{
    static void Main()
    {
        ExtendedDate dateMoonWalk = new ExtendedDate(1969, 7, 20);

        Console.WriteLine("Moon walk: {0}, Day of Year: {1}", 
            dateMoonWalk, dateMoonWalk.DayOfYear());
    }
}
```

`ExtendedDate`가 `Date`로부터 파생하므로, `Inheritance` 프로젝트는 앞 장의 Date.cs 파일에 대한 링크를 포함해야 합니다.

`Date` 클래스는 `public` 접근 한정자를 가진 생성자, 메서드, 속성을 담고 있고, 또한 접근 한정자가 없는(즉 `private` 접근 한정자와 같은) 메서드 하나(`IsConsistent`)와 세 필드를 담고 있습니다. `public` 접근 한정자는 클래스의 멤버가 다른 클래스에서 접근될 수 있게 합니다. `private` 한정자는 클래스 바깥에서의 접근을 금지합니다.

이 제약은 파생 클래스에도 적용됩니다. `ExtendedDate` 클래스는 `Date`가 정의한 공개 `Year`, `Month`, `Day` 속성에 접근할 수 있지만, `Date`의 private `year`, `month`, `day` 필드에는 접근할 수 없습니다.

`public`과 `private`의 양극단 사이에 `protected`가 있습니다. `protected`로 선언된 메서드, 속성, 필드는 (물론) 그것이 선언된 클래스에서 접근 가능하고, 또한 그 클래스로부터 파생하는 어떤 클래스에서도 접근 가능합니다. `Date`에 `protected`로 선언된 메서드, 속성, 필드가 있다면, 그것은 보통 `Date` 클래스 바깥에서 접근 가능하지 않겠지만 `ExtendedDate`에는 접근 가능할 것입니다.

`public`, `private`, `protected`를 지능적인 방식으로 사용하는 것은 어느 정도 생각과 연습이 필요합니다. 때때로 초보 프로그래머는 모든 클래스가 다른 모든 클래스의 모든 것에 접근할 수 있도록 모든 것을 `public`으로 선언하고 싶어 합니다. (Microsoft Visual Basic은 모든 것이 기본적으로 공개이기 때문에 사실 이런 태도를 조장합니다.) 하지만 원칙적으로 클래스는 최소한의 공개 메서드를 가져야 합니다. 다른 클래스가 그것에 영향을 주거나 접근하는 방법이 제한되어 있으면 클래스를 디버깅하기가 훨씬 쉽습니다. 디버깅할 때 여러분은 때때로 범죄를 해결하는 탐정과 같으며, "범인은 이 문이나 저 창문으로만 들어올 수 있었다"고 말할 수 있는 것이 도움이 됩니다. 너무 많은 공개 멤버는 데이터를 숨기는 개념을 위반하고 클래스가 코드의 블랙박스가 되는 것을 막습니다.

무언가를 `protected`로 선언한다는 것은 상속된 클래스에 무엇이 유용할 수 있는지에 대해 어느 정도 생각하고 있다는 뜻입니다. 종종 무언가가 보호되어야 한다는 사실은 실제로 파생 클래스의 일부 메서드나 속성을 코딩할 때에야 드러납니다.

다음 파일은 단지 생성자를 재정의하는 것 이상을 하는 `ExtendedDate`의 버전을 담고 있습니다. 이 클래스는 `CommonEraDay`라는 이름의 새 속성을 포함합니다. 이 속성은 서기(Common Era) 시작 이후의 일수를 반환합니다. 날짜 1/1/1은 `CommonEraDay` 속성이 1입니다. 이 속성에는 set 접근자도 있습니다. ExtendedDate.cs는 `CommonEraDayTest`라는 프로젝트의 일부이며, 이 프로젝트도 Date.cs 파일에 대한 링크가 필요합니다.

**ExtendedDate.cs**

```csharp
//---------------------------------------------
// ExtendedDate.cs (c) 2006 by Charles Petzold
//---------------------------------------------
using System;

class ExtendedDate: Date
{
    // 생성자는 기반 클래스의 생성자를 실행하기만 한다.
    public ExtendedDate()
    {
    }
    public ExtendedDate(int iYear, int iMonth, int iDay): 
                    base(iYear, iMonth, iDay)
    {
    }

    // CommonEraDay는 서기 시작 이후의 일수를 설정/가져온다.
    public int CommonEraDay
    {
        get
        {
            return DaysBeforeYear() + DayOfYear();
        }
        set
        {
            Day = 1;    // 계산 중 일관성 문제가 생기지 않도록 막는다.

            // 윤년이 4년마다였다고 가정한 연도 계산.
            Year = (int)((value - .125m) / 365.25m) + 1;
            int iDayOfYear = value - DaysBeforeYear();

            // 100년마다의 윤년 변칙을 보정한다.
            if (iDayOfYear > (IsLeapYear(Year) ? 366 : 365))
            {
                iDayOfYear -= IsLeapYear(Year) ? 366 : 365;
                Year++;
            }

            // 월과 일을 찾는다
            for (Month = 12; Month > 0; Month--)
            {
                if (iDayOfYear >= DayOfYear())
                {
                    Day = iDayOfYear - DayOfYear() + 1;
                    break;
                }
            }
        }
    }

    // CommonEraDay 속성이 사용하는 private 메서드.
    int DaysBeforeYear()
    {
        int iYear = Year - 1;

        return (int) (365.25m * iYear) - iYear / 100 + iYear / 400;
    }
}
```

`CommonEraDay` 속성을 지원하는 코드는 우리가 현재 지키는 윤년 규칙이 서기 시작부터 시행되었다고 가정합니다. 실제로는, 서구 세계의 상당 부분이 1582년 그레고리력 도입까지 예외 없이 4년마다 윤년을 기념했습니다. 율리우스력이 일으킨 손상을 보정하기 위해 달력을 재조정하면서, 10일이 건너뛰어졌습니다. 1582년 10월 4일 다음은 1582년 10월 15일이었습니다. 율리우스력에서 그레고리력으로의 전환을 고려하는 알고리즘은 정말 지저분합니다. (관련된 것의 맛보기는 Jean Meeus의 *Astronomical Algorithms*(Willmann-Bell, 1991) 5장을 참고하십시오.) 제 단순화된 접근법은 그만큼 나쁘지는 않지만 완벽하지는 않습니다. 다행히, 48,702년까지는 고장 나지 않습니다. 잘 이해되지 않더라도 걱정하지 마십시오. 계산의 세부 사항은 이 연습의 핵심이 아닙니다.

`CommonEraDayTest` 프로젝트는 `ExtendedDate`를 사용하여 두 날짜의 차이를 계산하는 CommonEraDayTest.cs 파일로 마무리됩니다.

**CommonEraDayTest.cs**

```csharp
//-------------------------------------------------
// CommonEraDayTest.cs (c) 2006 by Charles Petzold
//-------------------------------------------------
using System;

class CommonEraDayTest
{
    static void Main()
    {
        Console.Write("Enter the year of your birth: ");
        int year = Int32.Parse(Console.ReadLine());

        Console.Write("And the month: ");
        int month = Int32.Parse(Console.ReadLine());

        Console.Write("And the day: ");
        int day = Int32.Parse(Console.ReadLine());

        ExtendedDate exdtBirthday = new ExtendedDate(year, month, day);
        ExtendedDate exdtMoonWalk = new ExtendedDate(1969, 7, 20);

        int daysElapsed = exdtMoonWalk.CommonEraDay - 
                                exdtBirthday.CommonEraDay;

        if (daysElapsed > 0)
            Console.WriteLine(
                "You were born {0:N0} days before the moon walk.",
                daysElapsed);

        else if (daysElapsed == 0)
            Console.WriteLine(
                "You were born on the day of the moon walk.");

        else
            Console.WriteLine(
                "You were born {0:N0} days after the moon walk.",
                -daysElapsed);
    }
}
```

이 프로그램은 두 날짜의 `CommonEraDay` 속성을 빼서 두 날짜의 차이를 계산합니다. 그냥 한 객체에서 다른 객체를 빼면 좋지 않을까요? 그것은 20장에서 현실이 됩니다.

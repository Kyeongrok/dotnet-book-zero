# 13장. 클래스, 구조체, 객체 (Classes, Structures, and Objects)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 13장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 13`)를 그대로 옮겼습니다.

.NET Framework는 많은 클래스와 구조체를 정의하지만 — `int`와 `string` 같은 C#의 기본 데이터 형식을 지원하는 것들을 포함하여 — C# 같은 객체 지향 언어는 프로그래머인 여러분이 자신만의 클래스와 구조체를 정의할 수 있게 해 줍니다.

매우 자주, 다양한 종류의 프로그램이 달력 날짜(calendar date)를 다뤄야 합니다. 날짜를 나타내도록 설정할 수 있는 세 정수를 프로그램에 정의하는 것은 충분히 쉽습니다:

```csharp
int year, month, day;
```

하지만 이 날짜를 어떤 식으로든 다뤄야 하는 메서드가 있다면, 그 메서드는 세 개의 매개변수를 필요로 합니다. 두 날짜 사이의 일수를 알아내는 메서드를 작성하고 싶다고 가정해 봅시다. 그 메서드는 여섯 개의 매개변수를 필요로 합니다.

이런 이유들과 다른 이유들로, 특정 날짜를 세 개의 별도 숫자가 아니라 단일 개체(entity)로 다루는 것이 아마 훨씬 더 편리할 것입니다. 이 편리함이 객체 지향 프로그래밍의 주된 동기입니다.

.NET Framework가 이미 날짜를 나타내는 클래스나 구조체를 정의하고 있을 것이라고 가정할 수 있는데, 그 가정은 옳습니다. `System` 네임스페이스의 `DateTime` 구조체는 .NET 프로그래밍에서 매우 중요하며, 그래서 23장 전체를 그것에 할애합니다.

하지만 이 장에서 시작하여 이후 여러 장에서 계속되는 이 연습을 위해, `DateTime`이 존재하지 않는다고 가정하고 싶습니다. 또는 아마, 여러분이 속속들이 아는 `DateTime`의 대안을 사용하기로 했다고 칩시다.

객체 지향 프로그래밍 시대 이전에, 많은 언어가 프로그래머에게 여러 변수를 때때로 프로그래머 정의 데이터 형식(programmer-defined data type), 복합 데이터 형식(compound data type)이라고 불리지만 매우 자주 구조체(structure)라고 불리는 개체로 통합할 수 있게 해 주었습니다. 다음은 날짜를 나타내는 C 구조체입니다:

```c
struct Date
{
    int year;
    int month;
    int day;
};
```

`struct` 키워드 뒤에 구조체의 이름이 옵니다. 구조체의 본문은 중괄호로 둘러싸여 있습니다. 이 특정 구조체는 세 멤버를 담고 있는데, 모두 필드이고 모두 `int` 형식입니다.

C#에서도 같은 방식으로 `Date` 구조체를 정의할 수 있지만, 그다지 유용하지 않을 것입니다. 구조체가 필드만 담고 있다면, 그 필드들은 구조체 바깥에서 접근 가능해야 하고, 그런 이유로 `public` 키워드가 앞에 와야 합니다:

```csharp
struct Date
{
    public int year;
    public int month;
    public int day;
}
```

`public` 키워드는 접근 한정자(access modifier)로 알려져 있으며, 필드가 구조체 바깥의 코드에서 접근될 수 있게 해 줍니다. 원한다면 세 필드를 하나의 선언으로 통합할 수 있습니다:

```csharp
struct Date
{
    public int year, month, day;
}
```

`public` 접근 한정자는 세 필드 모두에 적용됩니다. (다만, `public` 한정자를 여러 필드에 적용하는 C++ 문법은 사용할 수 없습니다.) 또한 중요한 것은 이 세 필드가 `static` 키워드를 포함하지 않는다는 사실인데, 이는 이것들이 정적 필드가 아니라 인스턴스 필드(instance field)라는 뜻입니다. `instance` 키워드는 없습니다. `static`으로 정의되지 않은 클래스나 구조체의 멤버는 기본적으로 인스턴스입니다.

우리는 정적 메서드와 인스턴스 메서드 둘 다와 자주 접촉해 왔습니다. 식

```csharp
i.ToString()
```

은 특정 정수 — `Int32` 구조체의 인스턴스 — 에 적용되는 인스턴스 메서드를 호출합니다. 식

```csharp
Int32.Parse(str)
```

은 정적 메서드를 호출합니다. 정적 메서드는 항상 그것이 속한 클래스나 구조체 이름을 앞에 붙입니다. `Parse`를 호출하기 위해 실제 정수(`Int32` 구조체의 인스턴스라고도 함)가 필요하지 않습니다.

`Math` 클래스의 `PI` 필드 같은 정적 필드와도 마주친 적이 있습니다. (사실 `PI`는 상수이지만, 상수 필드도 암묵적으로 정적입니다.) 정적 필드는 클래스 이름을 앞에 붙여 참조합니다:

```csharp
Math.PI
```

인스턴스 필드는 다릅니다. 인스턴스 필드는 클래스나 구조체 이름을 앞에 붙여 참조할 수 없습니다. 예를 들어, `Date` 구조체의 `year` 필드를 구조체 이름을 앞에 붙여 참조할 수 없습니다:

```csharp
Date.year = 1969;    // 작동하지 않습니다!
```

대신, 먼저 `Date` 구조체의 인스턴스를 생성해야 하는데, `Date` 형식의 변수를 선언하여 할 수 있습니다:

```csharp
Date dateMoonWalk;
```

클래스나 구조체의 인스턴스 이름을 지을 때, 저는 종종 소문자 클래스나 구조체 이름, 또는 그 이름의 약어로 시작하는 변수 이름을 사용합니다. 변수 `dateMoonWalk`를 "Date 구조체의 인스턴스" 또는 "Date 형식의 객체"라고 부를 수 있습니다.

`Date` 객체를 선언하고 나면, 필드 앞에 변수 이름을 붙여 그 객체의 필드를 참조할 수 있습니다:

```csharp
dateMoonWalk.year = 1969;
```

또는:

```csharp
Console.WriteLine("The year of the first moon walk was " +
                  dateMoonWalk.year);
```

다음은 `Date` 구조체를 정의하고, 그 필드를 설정한 다음, 정보를 표시하는 완전한 프로그램입니다.

**SimpleDateStructureDemo.cs**

```csharp
//--------------------------------------------------------
// SimpleDateStructureDemo.cs (c) 2006 by Charles Petzold
//--------------------------------------------------------
using System;

struct Date
{
    public int year;
    public int month;
    public int day;
}

class SimpleDateStructureDemo
{
    static void Main()
    {
        Date dateMoonWalk;

        dateMoonWalk.year = 1969;
        dateMoonWalk.month = 7;
        dateMoonWalk.day = 20;

        Console.WriteLine("Moon walk: {0}/{1}/{2}", 
            dateMoonWalk.month, dateMoonWalk.day, dateMoonWalk.year);
    }
}
```

이 파일은 `Date` 구조체의 정의와, `Date` 구조체를 참조하는 `Main` 메서드를 담은 `SimpleDateStructureDemo`라는 클래스의 정의를 담고 있습니다. 이 두 정의의 순서는 상관없습니다. `Date` 구조체가 `SimpleDateStructureDemo` 클래스보다 먼저 정의될 필요는 없습니다.

구조체와 클래스를 별도의 파일에 정의할 수도 있지만, 두 파일은 같은 프로젝트의 일부여야 합니다. 여러 프로젝트에서 재사용하고 싶은 클래스나 구조체를 개발한다면, 그 클래스나 구조체를 자체 파일에 두는 것이 매우 중요합니다.

`Date` 구조체를 `SimpleDateStructureDemo` 클래스 안에 (다만 `Main` 메서드 안은 아니고) 정의할 수도 있습니다. 결과는 다음과 비슷한 모습일 수 있습니다:

```csharp
class SimpleDateStructureDemo
{
    struct Date
    {
        public int year;
        public int month;
        public int day;
    }

    static void Main()
    {
        ...
    }
}
```

하지만 이 `Date` 구조체는 `SimpleDateStructureDemo` 클래스 안의 코드에서만 접근 가능할 것입니다.

`Main` 메서드의 코드는 `Date` 구조체 사용에 대한 명시되지 않은 "규칙" 몇 가지를 보여 줍니다. `month`와 `day` 필드 모두 0 기반이 아니라 1 기반입니다. `month` 값은 1월부터 12월까지 1에서 12까지의 범위입니다. `day` 값은 익숙한 그 달의 날짜입니다. 물론, 이 단순한 `Date` 구조체에는 이 규칙들을 강제할 방법이 없지만, 그것은 나중의 개선 사항이 될 것입니다.

나중에 등장할 또 다른 규칙도 정하겠습니다. `year` 필드는 그레고리력(Gregorian calendar)의 서기(common era) 연도를 가리킵니다. 그레고리력은 1582년 교황 그레고리오 13세가 제정했고, 결국 서구 세계의 나머지 대부분이 율리우스 카이사르 시대부터 시행되던 율리우스력(Julian calendar)을 대체하기 위해 채택했습니다. 율리우스력은 4년마다 윤년이 있었습니다. 그레고리력에서는 100으로 나누어떨어지는 해는 윤년이 아니지만, 그 해가 400으로도 나누어떨어지면 예외입니다.

보다시피, `Int32` 구조체의 인스턴스를 정의하는 것만큼이나 쉽게 `Date` 구조체의 인스턴스를 선언할 수 있습니다:

```csharp
Date dateApollo11Launch, dateMoonWalk, dateApollo11SplashDown;
```

하지만 (아직은) 선언문에서 바로 구조체의 초깃값을 정의하는 것은 불가능합니다.

`SimpleDateStructureDemo` 프로그램은 `Date` 형식의 객체를 다음과 같이 선언합니다:

```csharp
Date dateMoonWalk;
```

대안으로, 다음과 같이 `new` 식을 사용하는 선언으로 `Date` 구조체를 초기화할 수 있습니다:

```csharp
Date dateMoonWalk = new Date();
```

또는 단순 선언 후에 `dateMoonWalk`를 `new` 식으로 설정할 수 있습니다:

```csharp
dateMoonWalk = new Date();
```

어느 경우든, `new` 식은 모든 필드가 0으로 설정된 `Date` 구조체를 반환합니다. 이 식에서, 그것은 `dateMoonWalk`를 이 0 값으로 초기화하는 효과가 있습니다. `new` 식은 본질적으로 객체를 "0으로 만듭니다(zeroes out)". 구조체가 마침 참조 형식(예: `string`)인 필드를 포함한다면, 그 필드들은 `null`로 설정됩니다.

분명히 `SimpleDateStructureDemo` 프로그램은 `Date` 객체를 정의할 때 `new` 식을 필요로 하지 않습니다. 프로그램은 잘 컴파일되고 실행됩니다. 그것은 프로그램이 `Date` 객체의 각 필드에 접근하기 전에 그 필드를 설정하기 때문입니다. `new` 식이나 대입문을 통해 명시적으로 설정되지 않은 필드는 초기화되지 않은 것으로 간주되며, C# 컴파일러는 그 필드에 접근하지 못하게 합니다.

구조체가 점점 커지고 복잡해지기 시작하면, C# 컴파일러가 특정 필드가 설정되었는지 아닌지 항상 판단할 수 있는 것은 아닙니다. 구조체의 인스턴스를 정의할 때 `new` 식을 사용하는 습관을 들이는 것이 좋습니다.

이 특정 프로그램에서, `new` 식을 사용하되 필드를 명시적으로 설정하지 않으면, 날짜는 다음과 같이 표시됩니다:

```
0/0/0
```

그 날짜는 유효하지 않습니다. 유효하지 않은 월이고, 유효하지 않은 일이며, 유효하지 않은 연도입니다. 0년은 없습니다. 서기 1년 이전 해는 기원전 1년입니다.

가능하다면, 기본값 — `new` 식으로 0이 될 때 객체가 갖는 값 — 이 유효하고, 더 나아가 그 특정 객체에 대해 0과 유사한 무언가를 나타내도록 구조체를 정의해야 합니다. 이론적으로, 그런 `Date` 구조체의 기본값은 아마 1년 1월 1일이어야 하지만, (아직은) 그렇게 하는 것이 그다지 가능해 보이지 않습니다.

데이터 형식 뒤에 대괄호 안의 배열 크기를 붙인 `new` 식을 사용하여 `Date` 구조체의 배열을 정의할 수 있습니다:

```csharp
Date[] dates = new Date[5];
```

이 특정 `new` 식은 다섯 개의 `Date` 객체를 저장하기에 충분한 메모리를 힙에 할당합니다. 각 `Date` 객체는 각각 4바이트인 세 필드를 가지므로, 총 60바이트입니다. (약간의 오버헤드도 필요합니다.)

이 배열의 특정 요소를 다음과 같이 설정할 수 있습니다:

```csharp
dates[3].year = 1969;
dates[3].month = 7;
dates[3].day = 20;
```

그리고 비슷하게 필드를 표시할 수 있습니다. 대괄호로 배열을 인덱싱한 다음, 마침표와 필드 이름으로 그 요소의 필드를 참조합니다. 연산자 우선순위 및 결합성 표에서, 배열 인덱싱(표에서 `a[x]`로 상징됨)과 점 연산자(`x.y`) 둘 다 같은 우선순위를 갖고 왼쪽에서 오른쪽으로 결합됩니다.

다음은 `Date`가 구조체가 아니라 클래스로 정의된다는 점을 제외하면 기본적으로 `SimpleDateStructureDemo`와 같은 프로그램입니다.

**SimpleDateClassDemo.cs**

```csharp
//----------------------------------------------------
// SimpleDateClassDemo.cs (c) 2006 by Charles Petzold
//----------------------------------------------------
using System;

class Date
{
    public int year;
    public int month;
    public int day;
}

class SimpleDateClassProgram
{
    static void Main()
    {
        Date dateMoonWalk = new Date();

        dateMoonWalk.year = 1969;
        dateMoonWalk.month = 7;
        dateMoonWalk.day = 20;

        Console.WriteLine("Moon walk: {0}/{1}/{2}", 
            dateMoonWalk.month, dateMoonWalk.day, dateMoonWalk.year);
    }
}
```

클래스는 참조 형식입니다. 다음과 같이 클래스를 사용하여 변수를 그냥 선언하면

```csharp
Date dateMoonWalk;
```

`dateMoonWalk`는 초기화되지 않은 것으로 간주됩니다. `null`과도 같지 않습니다. 힙에서 메모리가 할당되지 않았습니다. 값을 담을 메모리가 없기 때문에 필드에 아무것도 대입할 수 없습니다. `dateMoonWalk`를 사용하기 전에 `new` 연산자를 사용하여 `Date` 클래스의 새 인스턴스를 생성해야 합니다. 이것을 선언문 자체에서 하거나

```csharp
Date dateMoonWalk = new Date();
```

대입문에서 할 수 있습니다:

```csharp
dateMoonWalk = new Date();
```

어느 경우든, `Date` 클래스의 인스턴스를 위한 충분한 메모리가 힙에서 할당됩니다. (오버헤드를 더해 12바이트입니다.) 힙 메모리는 자동으로 0으로 설정되므로, 인스턴스의 모든 필드가 사실상 0으로 설정됩니다.

`Date` 객체의 배열도 선언할 수 있습니다:

```csharp
Date[] dates;
```

이 시점에서 `dates` 배열은 초기화되지 않았습니다. `new` 식만 단독으로 사용하여 배열을 위한 메모리를 할당하거나

```csharp
dates = new Date[5];
```

선언문에서 바로 할 수 있습니다:

```csharp
Date[] dates = new Date[5];
```

`Date`가 구조체였을 때, `new` 식은 구조체의 인스턴스 5개에 충분한 메모리를 힙에서 할당했습니다. `Date`가 클래스일 때는 참조 5개에 충분한 메모리가 힙에서 할당됩니다. 이 참조들 각각은 `null`로 초기화됩니다. 이제 여러분이 가진 것은 5개의 널 참조 배열입니다.

이 배열의 어떤 요소든 사용하려면 먼저 그 요소에 대해 `new` 식을 사용해야 합니다:

```csharp
dates[0] = new Date();
```

아마도 `for` 루프에서 배열의 각 요소에 메모리를 할당할 것입니다:

```csharp
for (int i = 0; i < dates.Length; i++)
    dates[i] = new Date();
```

이 작업에는 `foreach`를 사용할 수 없는데, `foreach`의 본문에서 배열 요소가 읽기 전용이기 때문입니다.

다음은 `Date`가 클래스일 때 `Date` 객체의 배열을 선언하고, 생성하고, 초기화하는 또 다른 방법입니다:

```csharp
Date[] dates = new Date[5] { new Date(), new Date(), new Date(),
                             new Date(), new Date() };
```

평소처럼, 선언문에서 배열을 초기화할 때 첫 번째 `new` 식을 생략할 수 있습니다.

정리해 봅시다.

`Main` 같은 메서드 안에서 `Date` 형식의 객체를 다음과 같이 선언할 수 있습니다:

```csharp
Date dateMoonWalk;
```

`Date`가 클래스든 구조체든, `dateMoonWalk`를 위한 공간이 스택에 마련됩니다. `Date`가 구조체라면, 스택의 공간은 구조체의 크기, 즉 12바이트입니다. `Date`가 클래스라면, 스택의 공간은 참조의 크기입니다. 어느 경우든 객체는 초기화되지 않았습니다.

`Date`가 클래스인 경우에만 `dateMoonWalk`에 널 참조를 대입할 수 있습니다:

```csharp
dateMoonWalk = null;
```

객체는 더 이상 초기화되지 않은 상태가 아니지만, 아무것도 참조하지 않습니다.

객체에 `new` 연산자를 사용할 수도 있습니다:

```csharp
dateMoonWalk = new Date();
```

`Date`가 구조체라면, 구조체의 필드가 모두 0으로 설정됩니다. 이제 객체가 초기화되었습니다. `Date`가 클래스라면, `Date` 객체를 저장하기에 충분한 메모리가 힙에서 할당됩니다. 힙 메모리는 0으로 설정되어, 사실상 클래스의 필드를 0으로 설정합니다. 이제 객체가 초기화되었습니다.

`Date` 객체의 배열도 선언할 수 있습니다:

```csharp
Date[] dates;
```

참조를 위한 공간이 스택에 마련됩니다. `dates` 배열은 `Date`가 클래스든 구조체든 참조입니다. 그것은 초기화되지 않았습니다.

배열 자체는 항상 힙에 저장됩니다. `new` 연산자를 사용하여 이 힙 메모리를 할당합니다:

```csharp
dates = new Date[27];
```

`Date`가 구조체라면, `Date` 구조체의 인스턴스 27개를 각각 12바이트로 저장하기에 충분한 메모리가 힙에서 할당됩니다. 이 인스턴스들 각각은 0이 되고 초기화된 것으로 간주됩니다. `Date`가 클래스라면, 참조 27개를 저장하기에 충분한 메모리가 할당됩니다. 배열의 각 요소는 사실상 `null`로 초기화되며 `new` 식으로 개별적으로 할당되어야 합니다.

구조체의 인스턴스는 클래스의 인스턴스보다 더 적은 메모리와 더 적은 오버헤드를 필요로 하며, 배열이 관련될 때 훨씬 적은 활동을 필요로 합니다. 구조체는 경량 객체, 특히 어떤 식으로든 숫자와 유사한 객체에 적합합니다. 단지 몇 개의 필드만 가진 새 클래스나 구조체가 필요할 때마다, 특히 그 객체의 배열을 생성할 것으로 예상된다면 아마 그것을 구조체로 만들어야 합니다.

하지만 분명히 절충점이 있습니다. 앞으로의 장들에서 보겠지만, 구조체에는 몇 가지 뚜렷한 단점이 있습니다.

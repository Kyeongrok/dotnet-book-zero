# 21장. 인터페이스 (Interfaces)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 21장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 21`)를 그대로 옮겼습니다. 이 장의 프로젝트는 `Date.cs`, `ExtendedDate.cs`, `SuperDate.cs`에 대한 링크가 필요합니다.

앞 장의 `SuperDate` 객체 배열이 있고 그것들을 정렬하고 싶다고 가정해 봅시다. 정렬 알고리즘을 직접 작성할 수도 있고(분명히 좋은 연습일 것입니다) `Array` 클래스의 정적 `Sort` 메서드 중 하나를 사용할 수도 있습니다. 하지만 `Sort`를 사용하려면, 배열의 요소가 `IComparable` 인터페이스를 구현해야 합니다.

"`IComparable` 인터페이스를 구현한다"는 것은 무슨 뜻일까요? `IComparable`은 `System` 네임스페이스에 정의되어 있는데, 아마 이렇게 간단할 것입니다:

```csharp
public interface IComparable
{
    int CompareTo(object obj);
}
```

`IComparable`이라는 이름의 클래스나 구조체처럼 보이기 시작하는데, 다만 `class`나 `struct` 대신 `interface` 키워드가 나타납니다. 그다음 `object` 매개변수를 갖고 `int`를 반환하는 `CompareTo`라는 이름의 메서드가 있지만, 메서드에 본문이 없습니다.

인터페이스는 전적으로 골격(overhead)입니다! 코드를 담고 있지 않습니다. .NET Framework에 정의된 모든 인터페이스는 대문자 I로 시작하지만, 그것은 단지 관례입니다. 여러분 자신의 인터페이스는 원하는 대로 이름 지을 수 있습니다.

인터페이스는 일반적으로 본문 없는 메서드의 모음이지만, 인터페이스는 속성(역시 빈 본문을 가져야 함) 같은 다른 종류의 멤버도 담을 수 있습니다. `IComparable` 인터페이스에는 `int`를 반환하는 `CompareTo`라는 이름의 단일 메서드가 있습니다. `CompareTo` 문서는 일련의 규칙을 제공합니다:

- 인스턴스가 매개변수보다 작으면, `CompareTo`는 음수를 반환합니다.
- 인스턴스가 매개변수와 같으면, `CompareTo`는 0을 반환합니다.
- 인스턴스가 매개변수보다 크면, `CompareTo`는 양수를 반환합니다.
- 매개변수가 `null`이면, `CompareTo`는 양수를 반환합니다.
- 매개변수가 잘못된 형식이면, `CompareTo`는 `ArgumentException`을 던집니다.

모든 기본 숫자 형식과 `String` 클래스가 `IComparable` 인터페이스를 구현한다는 것을 알 수 있습니다.

`SuperDate`가 `IComparable` 인터페이스를 구현하게 하려면, `SuperDate` 클래스 선언의 맨 위에서 `SuperDate`가 상속하는 클래스인 `ExtendedDate`와 함께 `IComparable`을 나열합니다:

```csharp
class SuperDate: ExtendedDate, IComparable
```

클래스는 다른 하나의 클래스로부터만 파생할 수 있지만, 클래스(또는 구조체)는 여러 인터페이스를 구현할 수 있는데, 이것들은 쉼표로 구분되어야 합니다.

인터페이스를 구현하는 클래스는 그 인터페이스의 모든 메서드를 포함해야 합니다. `IComparable` 인터페이스를 구현하려면, `SuperDate`는 앞에 나열된 규칙에 따라 `CompareTo` 메서드를 선언해야 합니다.

다음은 `CompareTo` 메서드를 포함하여 `IComparable` 인터페이스를 구현하는 `SuperDate`의 부분 클래스 정의를 담은 SuperDate2.cs라는 파일입니다.

**SuperDate2.cs**

```csharp
//-------------------------------------------
// SuperDate2.cs (c) 2006 by Charles Petzold
//-------------------------------------------
using System;

partial class SuperDate : ExtendedDate, IComparable
{
    public int CompareTo(object obj)
    {
        if (obj == null)
            return 1;

        if (!(obj is SuperDate))
            throw new ArgumentException();

        return this - (SuperDate)obj;
    }
}
```

이 파일은 앞 장의 SuperDate.cs 파일에 있는 부분 `SuperDate` 클래스 정의를 보완하기 위한 것입니다.

`IComparable`을 구현하는 한 가지 이유는 정적 `Array.Sort` 메서드를 사용하여 배열을 쉽게 정렬하는 것입니다. 배열은 어떤 형식의 객체든 담을 수 있기 때문에, `Sort`는 배열의 한 요소가 다른 요소보다 작은지, 같은지, 큰지 판단할 어떤 방법이 필요합니다. `Sort`는 그것을 스스로 알아낼 수 없습니다. 그런 이유로, `Sort`는 그 인수가 요소들이 `IComparable` 인터페이스를 구현하는 배열일 것을 요구합니다. `Sort` 메서드가 정말 원하는 것은 배열의 요소들에 대해 `CompareTo`를 호출하는 것입니다. 그것이 `Sort`가 익숙하지 않은 객체들의 배열을 정렬하는 방법을 아는 유일한 방법입니다.

시도해 봅시다. 다음 프로그램은 성(last name)으로 알파벳 순으로 정렬된 유명한 작곡가들의 배열을 담고 있습니다. 대응하는 `SuperDate` 객체 배열은 이 작곡가들의 출생일을 담고 있습니다. 프로그램은 배열을 출생일로 정렬하고 결과를 표시합니다.

`DateSorting` 프로젝트는 SuperDate2.cs와 DateSorting.cs를 포함하며 Date.cs, ExtendedDate.cs, SuperDate.cs에 대한 링크를 가집니다.

**DateSorting.cs**

```csharp
//-------------------------------------------
// DateSorting.cs (c) 2006 by Charles Pezold
//-------------------------------------------
using System;

class DateSorting
{
    static void Main()
    {
        string[] strComposers = 
            {
                "John Adams",         "Johann Sebastian Bach",
                "Bela Bartok",        "Ludwig van Beethoven",
                "Hector Berlioz",     "Pierre Boulez",
                "Johannes Brahms",    "Benjamin Britten",
                "Aaron Copland",      "Claude Debussy",
                "Philip Glass",       "George Frideric Handel",
                "Franz Joseph Haydn", "Gustav Mahler",
                "Claudio Monteverdi", "Wolfgang Amadeus Mozart",
                "Sergei Prokofiev",   "Steve Reich",
                "Franz Schubert",     "Igor Stravinsky",
                "Richard Wagner",     "Anton Webern"
            };
        SuperDate[] sdBirthDates =
            {
                new SuperDate(1947, 2, 15),  new SuperDate(1685, 3, 21),
                new SuperDate(1881, 3, 25),  new SuperDate(1770, 12, 17),
                new SuperDate(1803, 12, 11), new SuperDate(1925, 3, 26),
                new SuperDate(1833, 5, 7),   new SuperDate(1913, 11, 22),
                new SuperDate(1900, 11, 14), new SuperDate(1862, 8, 22),
                new SuperDate(1937, 1, 31),  new SuperDate(1685, 2, 23),
                new SuperDate(1732, 3, 31),  new SuperDate(1860, 7, 7),
                new SuperDate(1567, 5, 15),  new SuperDate(1756, 1, 27),
                new SuperDate(1891, 4, 23),  new SuperDate(1936, 10, 3),
                new SuperDate(1797, 1, 31),  new SuperDate(1882, 6, 17),
                new SuperDate(1813, 5, 22),  new SuperDate(1883, 12, 3)
            };

        Array.Sort(sdBirthDates, strComposers);

        for (int i = 0; i < strComposers.Length; i++)
            Console.WriteLine("{0} was born on {1}.",
                strComposers[i], sdBirthDates[i]);
    }
}
```

`Array` 클래스는 정적 `Sort` 메서드의 많은 오버로드를 담고 있습니다. 가장 단순한 버전은 단일 배열을 정렬하는데, 이 프로그램에는 그다지 충분하지 않습니다. 우리는 두 번째로 단순한 정렬이 필요한데, 그것은 두 배열 인수를 갖습니다. `Sort` 메서드는 첫 번째 배열의 요소 정렬을 기반으로 두 배열을 같은 방식으로 재배열합니다. 두 배열이 그런 식으로 사용될 때, 첫 번째 배열의 요소들을 때때로 키(key)라고 합니다. 결과는 다음과 같습니다:

```
Claudio Monteverdi was born on 15 May 1567.
George Frideric Handel was born on 23 Feb 1685.
Johann Sebastian Bach was born on 21 Mar 1685.
Franz Joseph Haydn was born on 31 Mar 1732.
Wolfgang Amadeus Mozart was born on 27 Jan 1756.
Ludwig van Beethoven was born on 17 Dec 1770.
Franz Schubert was born on 31 Jan 1797.
Hector Berlioz was born on 11 Dec 1803.
Richard Wagner was born on 22 May 1813.
Johannes Brahms was born on 7 May 1833.
Gustav Mahler was born on 7 Jul 1860.
Claude Debussy was born on 22 Aug 1862.
Bela Bartok was born on 25 Mar 1881.
Igor Stravinsky was born on 17 Jun 1882.
Anton Webern was born on 3 Dec 1883.
Sergei Prokofiev was born on 23 Apr 1891.
Aaron Copland was born on 14 Nov 1900.
Benjamin Britten was born on 22 Nov 1913.
Pierre Boulez was born on 26 Mar 1925.
Steve Reich was born on 3 Oct 1936.
Philip Glass was born on 31 Jan 1937.
John Adams was born on 15 Feb 1947.
```

다음과 같이 `Array.Sort` 메서드의 인수 순서를 바꿔 보십시오:

```csharp
Array.Sort(strComposers, sdBirthDates);
```

다시 컴파일하고 프로그램을 실행합니다. `String` 클래스도 `IComparable` 인터페이스를 구현하므로, 이제 작곡가들이 이름으로 정렬되는데, 성이 아니라 이름(first name)으로 정렬됩니다.

성으로 정렬하려면, 아마 `FirstName`과 `LastName`이라는 이름의 두 `String` 속성을 갖고 또한 `IComparable` 인터페이스를 구현하는 클래스나 구조체(예를 들어 `Name`이라는 이름)를 원할 것입니다. `Name`의 `CompareTo` 메서드는 `LastName` 속성의 `CompareTo` 메서드를 사용할 것입니다.

.NET 2.0 이상을 사용한다면, `IComparable` 인터페이스 외에 문서에 "IComparable 제네릭 인터페이스(IComparable Generic Interface)"라는 것도 나열되어 있음을 알아챌 것입니다. 제네릭은 27장에서 다루겠습니다.

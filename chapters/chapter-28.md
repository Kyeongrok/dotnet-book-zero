# 28장. 널 가능 형식 (Nullable Types)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 28장 한국어 번역
>
> **옮긴이 참고:** 이 장에는 별도 소스코드 폴더가 없습니다. 본문 코드 조각은 설명을 위한 것이며, 코드 안의 설명 주석은 한국어로 번역했습니다.

클래스는 참조 형식이고 구조체는 값 형식입니다. 어떤 클래스의 인스턴스든 널(null) 값을 가질 수 있지만, 구조체의 인스턴스는 그럴 수 없습니다.

많은 애플리케이션에서, 이 구분(과 그 결과인 제한)은 잘 작동합니다. 하지만 때때로 값 형식에 약간의 정보를 더 동반시키면 좋을 것입니다.

예를 들어, 데이터베이스 애플리케이션이 데이터베이스에서 무언가를 낚아 올리는 `Fish`라는 이름의 메서드를 호출한다고 가정해 봅시다. 항목을 찾을 수 없어서 `Fish` 메서드는 `null`을 반환합니다. `null` 값은 기본적으로 "그것이 거기 없다" 또는 "찾을 수 없다"를 의미합니다. 이 방식은 `Fish` 메서드가 클래스의 인스턴스를 검색한다면 잘 작동합니다. 하지만 `Fish` 메서드가 값 형식의 인스턴스, 아마 특정 기준을 만족하는 `DateTime`을 찾고 있다고 가정해 봅시다. `DateTime`이 구조체이기 때문에 `Fish` 메서드는 `null`을 반환할 수 없습니다. 할 수 있는 최선은 "그것이 거기 없다" 경우를 나타내는 미리 정의된 어떤 `DateTime` 값, 아마 `DateTime.MinValue`나 `DateTime.MaxValue`를 반환하는 것입니다.

또 다른 예입니다. `Count` 속성이 보통 정수로 설정되는 일부 XML에 접근하고 있습니다. 하지만 `Count` 속성은 선택적이고, 그것의 부재는 이 특정 경우 `Count`가 "해당 없음"임을 의미합니다. 프로그램에서 `Count`의 값을 어떻게 저장할까요? "해당 없음" 경우를 고려하지 않기 때문에 그냥 `int`로 만들 수 없습니다. `CountIsApplicable`이라는 이름의 `bool`을 만들 수도 있지만, "해당 없음" 경우가 `Count` 자체와 같은 변수에 어떻게든 저장되면 더욱 좋을 것입니다.

이것이 .NET 2.0에서 구현된 "널 가능(nullable)" 형식 뒤의 근거입니다. 어떤 값 형식이든 — `int`, `bool`, `DateTime`, 또는 여러분이 정의하는 어떤 구조체든 — "널 가능"으로 만들 수 있는데, 여기서 조금 혼란스러워집니다. 값 형식을 널 가능으로 만들면, 사실 그 객체가 널 값을 가질 수 있다는 뜻이 *아닙니다*. C#으로 코딩할 때만 그 능력이 있는 것처럼 보입니다. 실제로, 값 형식은 단지 값이 존재하는지 아니면 "그것이 거기 없는지"를 나타내는 `bool`과 연결될 뿐입니다. 문법적으로, "그것이 거기 없다" 경우는 C#에서 널로 취급됩니다. 널 가능 형식을 더 깊이 탐구하면서 이 모든 것이 더 분명해질 것입니다.

널 가능 형식은 이미 사용되고 있습니다. Windows Presentation Foundation에서, `CheckBox` 컨트롤의 `IsChecked` 속성은 널 가능 `bool`인데, 이는 그것이 `true`, `false`, 또는 `null`일 수 있다는 뜻입니다. `null` 값은 3상태(tri-state) `CheckBox`의 "불확정(indeterminate)" 상태를 나타냅니다.

저도 제 WPF 책을 쓸 때 널 가능 형식이 편리하다는 것을 발견했습니다. 출생일과 사망일을 `DateTime` 객체로 나타내고 싶었지만, 누군가가 아직 살아 있음을 나타내는 방법도 원했습니다. 사망일에 널 가능 `DateTime`을 사용했는데, 여기서 `null` 값은 기본적으로 "해당 없음"을 의미합니다.

.NET 2.0과 C#의 널 가능 형식 구현은 세 영역의 변경을 필요로 했습니다:

- `System` 네임스페이스에 `Nullable` 제네릭 구조체가 추가되었습니다.
- C#이 일부 경우 널 가능 형식을 인식해야 했습니다.
- CLR이 박싱을 위해 널 가능 형식을 인식해야 했습니다.

이 변경들을 제가 나열한 순서로 다루겠습니다. 그것이 가장 명확한 접근법이라고 생각하는데, 다만 초기 문법은 다소 투박해 보일 수 있습니다.

저는 .NET의 내부에 정통하지 않지만, `Nullable` 제네릭 구조체의 핵심 기능이 다음과 비슷한 모습이라고 꽤 확신합니다:

```csharp
public struct Nullable<T> where T : struct    // 순전히 추측
{
    T value;
    bool hasValue;

    // 생성자
    public Nullable(T value)
    {
        this.value = value;
        hasValue = true;
    }

    // 읽기 전용 속성
    public bool HasValue
    {
        get { return hasValue; }
    }
    public T Value
    {
        get 
        {
            if (!HasValue)
                throw new InvalidOperationException(
                            "Nullable object must have a value");
            return value; 
        }
    }
    ...
}
```

기저 형식(underlying type)이 값 형식으로 제한된 것에 주목하십시오. `Nullable` 제네릭 구조체는 물론 기본 빈 매개변수 없는 생성자와 매개변수가 있는 생성자를 가집니다. 그것에는 `HasValue`와 `Value`라는 이름의 공개 읽기 전용 속성 두 개가 있습니다.

매개변수 없는 생성자를 사용하여 널 가능 `DateTime` 형식의 객체를 생성해 봅시다:

```csharp
Nullable<DateTime> ndt = new Nullable<DateTime>();
```

이 변수를 "널 가능 DateTime(nullable DateTime)"을 뜻하는 `ndt`로 이름 붙였습니다. 여기서 매개변수 없는 생성자가 사용되기 때문에, `hasValue` 필드는 기본값 `false`를 갖고, `HasValue`도 `false`를 반환합니다. `Value` 매개변수에 접근하려는 어떤 시도든 `InvalidOperationException`을 발생시킵니다.

이제 다른 생성자를 사용해 봅시다. 널 가능 `DateTime`을 생성한다면, 생성자는 `DateTime` 인수를 필요로 합니다:

```csharp
Nullable<DateTime> ndt = new Nullable<DateTime>(DateTime.Now);
```

이제 `ndt.HasValue`는 `true`와 같고, `ndt.Value`는 `DateTime` 형식의 객체를 반환합니다. 널 가능 `DateTime` 형식의 객체를 다뤄야 하는 코드를 작성한다면, 다음과 비슷한 코드를 작성할 수 있습니다:

```csharp
if (ndt.HasValue)
    Console.WriteLine(ndt.Value.Year);
else
    Console.WriteLine("Year not available");
```

또는 널 가능 `DateTime` 객체에서 실제 `DateTime` 객체를 추출한 다음 그것을 사용하고 싶을 수 있습니다:

```csharp
if (ndt.HasValue)
{
    DateTime dt = ndt.Value;
    Console.WriteLine(dt.Year);
    ...
}
```

`Nullable` 제네릭 구조체는 또한 일부 문법을 쉽게 하기 위해 암시적 캐스트와 명시적 캐스트를 정의합니다:

```csharp
public struct Nullable<T> where T : struct    // 순전히 추측
{
    ...

    public static implicit operator Nullable<T>(T value)
    {
        return new Nullable<T>(value);
    }
    public static explicit operator T(Nullable<T> value)
    {
        return value.Value;
    }

    ...
}
```

암시적 캐스트는 널 가능 형식의 객체를 기저 형식으로부터 직접 설정할 수 있게 합니다. 널 가능 `DateTime`의 예에서, 다음과 같이 할 수 있습니다:

```csharp
ndt = DateTime.Now;
```

반대 방향으로 가는 것은 더 문제가 됩니다:

```csharp
DateTime dt = ndt;     // 작동하지 않습니다!
```

널 가능 `DateTime`을 `DateTime`에 대입하는 암시적 캐스트는 없으며, 그 이유는 쉽게 알 수 있습니다. `ndt.HasValue`가 `false`이면 대입이 작동하지 않습니다. 널 가능을 널 불가능에 대입할 때는 명시적 캐스트가 필요합니다:

```csharp
DateTime dt = (DateTime) ndt;
```

이제 프로그래머의 의도가 분명하고, 프로그래머가 자신이 무엇을 하는지 안다고 가정됩니다. `ndt.HasValue`가 실제로 `false`라면, 명시적 캐스트를 위한 코드에서 `Value` 속성에 접근될 때 문장이 `InvalidOperationException`을 발생시킵니다.

`Nullable` 구조체에는 일부 경우에 편리할 수 있는 `GetValueOrDefault`라는 이름의 메서드 두 버전도 있습니다. `Value` 속성처럼, 이 메서드는 기저 형식의 객체를 반환하지만, `HasValue`가 `false`이면 예외를 발생시키지 않습니다. 대신, 기저 형식의 기본값을 반환합니다.

예를 들면:

```csharp
DateTime dt = ndt.GetValueOrDefault();
```

`ndt.HasValue`가 `true`이면, 메서드는 `ndt.Value`를 반환합니다. 그렇지 않으면, 메서드는 매개변수 없는 생성자로 생성된 `DateTime`의 새 인스턴스, 즉 `DateTime.MinValue`를 반환합니다.

`GetValueOrDefault` 메서드의 오버로드는 객체가 널이면 반환되는 값을 지정할 수 있게 합니다. 예를 들면:

```csharp
DateTime dt = ndt.GetValueOrDefault(new DateTime(1900, 1, 1));
```

이제 `ndt.HasValue`가 `false`이면, `dt`는 1900년 1월 1일로 설정됩니다.

`GetValueOrDefault`가 다음과 비슷하게 구현되어 있다고 짐작합니다:

```csharp
public struct Nullable<T> where T : struct    // 순전히 추측
{
    ...

    public T GetValueOrDefault()
    {
        return HasValue ? Value : new T();
    }
    public T GetValueOrDefault(T defaultValue)
    {
        return HasValue ? Value : defaultValue;
    }

    ...
}
```

널 가능의 인스턴스를 `ToString`에 전달하고 합리적인 무언가가 일어나기를 원할 것입니다. `Nullable` 제네릭 구조체가 `ToString`을 재정의하기 때문에 그렇게 할 수 있습니다. `GetHashCode`도 재정의됩니다:

```csharp
public struct Nullable<T> where T : struct    // 순전히 추측
{
    ...

    public override string ToString()
    {
        return HasValue ? Value.ToString() : "";
    }
    public override int GetHashCode()
    {
        return HasValue ? Value.GetHashCode() : 0;
    }

    ...
}
```

식

```csharp
ndt.ToString()
```

은 완벽하게 유효하지만, 식

```csharp
ndt.ToString("D")    // 좋지 않습니다!
```

은 그렇지 않습니다. 다음도 마찬가지입니다:

```csharp
ndt.ToLongDateString()    // 좋지 않습니다!
```

기본 매개변수 없는 `ToString` 메서드 외의 무언가를 사용하고 싶다면, `Value` 속성에 접근해야 합니다:

```csharp
ndt.Value.ToString("D")
ndt.Value.ToLongDateString()
```

`Nullable` 구조체는 `Equals` 메서드도 재정의합니다. 같은 널 가능 형식의 두 객체는 그 `HasValue` 속성이 같고, `HasValue`가 `true`이면 그 `Value` 속성이 같을 때에만 같다고 간주됩니다:

```csharp
public struct Nullable<T> where T : struct    // 순전히 추측
{
    ...
    public override bool Equals(object obj)
    {
        if (obj.GetType() != GetType())
            return false;

        Nullable<T> nt = (Nullable<T>)obj;

        if (nt.HasValue != HasValue)
            return false;

        return HasValue && Value.Equals(nt.Value);
    }
}
```

그리고 그것이 제 제네릭 `Nullable` 구조체 재현의 끝이며, 이 시점에서 왜 그것이 `Nullable`이라고 이름 붙여졌는지 궁금할 수 있습니다. 주변에 `null` 키워드를 본 적이 있나요? `Nullable`은 구조체이고, 구조체의 어떤 인스턴스도 널일 수 없으며, `Nullable`의 기저 형식도 구조체입니다.

그러면 널은 어디서 등장할까요?

그것이 바로 C# 컴파일러가 방정식에 더하는 것입니다. C#이 널 가능 형식과 정확히 얼마나 관여하는지는 모르지만, 약간의 실험을 하고 CIL을 보면, 다음과 같은 대입문이

```csharp
Nullable<DateTime> ndt = null;
```

다음과 같은 CIL을 생성한다는 것을 직접 보게 됩니다:

```csharp
Nullable<DateTime> ndt = new Nullable<DateTime>();
```

객체가 실제로 널로 설정되는 것이 아닙니다! 그것은 단지 `HasValue` 속성이 `false`를 반환하도록 다시 생성될 뿐입니다. 마찬가지로, C#은 식

```csharp
ndt == null
```

을 마치 실제로 다음 코드를 사용한 것처럼 취급합니다:

```csharp
!ndt.HasValue
```

같지 않음과 널을 사용하는 코드에 대해서도 마찬가지입니다. 기본적으로, C# 컴파일러는 `HasValue`가 널인 조건을 마치 객체 자체가 널인 것처럼 취급할 수 있게 합니다. 분명히 그렇지 않은데도 말입니다.

C# 컴파일러는 또한 두 객체 모두에서 `GetValueOrDefault`를 호출하는 코드를 생성하여 작음과 큼 비교도 만집니다. (하지만 피연산자 중 하나만 — 둘 다는 아니고 — `HasValue` 속성이 `false`이면, 어떤 작음이나 큼 비교든 `false`를 반환합니다.)

C# 컴파일러는 또한 널 가능 형식을 정의하는 문법을 단순화합니다. 다음 대신

```csharp
Nullable<DateTime> ndt;
```

별칭을 사용할 수 있습니다:

```csharp
DateTime? ndt;
```

`Nullable` 클래스가 제공하는 생성자, 속성, 메서드 중 어느 것도 사용할 필요가 없고, 대신 단순화된 C# 문법을 사용할 수 있습니다. 이 문장은 널 가능 `bool`을 정의하고 그것을 널로 설정합니다:

```csharp
bool? nb = null;
```

또는 널이 아닌 값으로 설정할 수 있습니다:

```csharp
bool? nb = true;
```

또는 널 불가능 `bool`로부터 설정할 수 있습니다:

```csharp
bool? nb = IsEnabled;
```

객체를 널과 비교하여 테스트할 수 있고, 캐스팅과 함께 식에서 사용할 수 있습니다:

```csharp
if (nb != null)
{
    if ((bool)nb)
    {
        ... // true 경우
    }
    else
    {
        ... // false 경우
    }
}
```

널 가능 `bool`을 `if` 문에 직접 넣을 수 없다는 것에 주목하십시오:

```csharp
if (nb)    // 작동하지 않습니다!
```

널 가능 형식을 다루는 데 도움을 주기 위해 새 연산자가 C#에 추가되었습니다. 이것은 널 병합 연산자(null coalescing operator)로, 물음표 한 쌍으로 구성됩니다. `ndt`가 널 가능 `DateTime` 객체라고 가정해 봅시다. 다음과 같이 `DateTime` 형식의 객체를 대입할 수 있습니다:

```csharp
DateTime dt = ndt ?? new DateTime(2007, 1, 1);
```

`ndt`가 널이 아니면, `dt`는 `ndt.Value`로 설정됩니다. 그렇지 않으면, `dt`는 2007년 1월 1일의 `DateTime` 객체로 설정됩니다. *(옮긴이 주: 원문에 "ndt is set to"로 표기된 오타가 있으나, 실제로는 `dt`가 설정됩니다.)*

`Nullable` 제네릭 구조체 외에, `System` 클래스(*옮긴이 주: 정확히는 `System` 네임스페이스*)는 `Nullable` 클래스도 담고 있습니다. 이것은 널 가능 형식 기반 두 객체를 비교하는 데 사용할 수 있는 정적 클래스이며, 리플렉션과 관련하여 사용할 수 있는 `GetUnderlyingType`이라는 이름의 정적 메서드도 가집니다.

처음에는 공통 언어 런타임에 어떤 변경도 없이 널 가능 형식을 구현할 수 있다고 믿어졌습니다. 하지만 그렇지 않은 것으로 드러났습니다. 널 가능 `int`가 있다고 가정해 봅시다:

```csharp
int? ni;
```

그다음 `ni`를 어떤 값으로 설정하거나 널로 설정할 수 있는 코드가 있고, 그다음 `ni`가 `object` 형식의 객체로 캐스트됩니다:

```csharp
object obj = ni;
```

또는 어쩌면 이 캐스팅이 `ni`가 메서드에 전달될 때 일어나고

```csharp
bool IsNull = TestForNull(ni);
```

메서드가 `object` 형식의 인수로 정의됩니다:

```csharp
bool TestForNull(object obj)
{
    return obj == null;
}
```

어느 경우든, 박싱 연산이 일어나고, CLR이 작동하는 방식상 박싱된 값 형식은 절대 널이 아닙니다. 그래서 `ni`가 널로 설정되어 있더라도, 그것이 `obj`로 캐스트되면 `obj`는 널이 아닙니다.

짐작하겠지만, 이 동작은 바람직하지 않은 것으로 간주되어 CLR이 변경되었습니다. 이제 널 가능 형식의 인스턴스가 `object` 형식의 객체로 캐스트되고 `HasValue` 속성이 `false`이면, `object` 형식의 객체는 널이 됩니다.

---

*— .NET Book Zero 끝 —*

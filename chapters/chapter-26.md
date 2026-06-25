# 26장. 문자열 이론 (String Theory)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 26장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 26`)를 그대로 옮겼습니다.

C# 문자열은 일단 생성되면, 길이도 문자열을 구성하는 개별 문자도 바꿀 수 없습니다. 따라서 C# 문자열은 불변(immutable)이라고 합니다. 문자열을 어떤 식으로든 바꿔야 할 때마다, 또 다른 문자열을 생성해야 합니다. `String` 클래스의 많은 멤버가 기존 문자열을 기반으로 새 문자열을 생성합니다. .NET Framework 전반의 많은 메서드와 속성이 문자열을 생성하고 반환합니다.

`String` 객체를 자주 다시 생성하는 것과 관련된 성능 불이익이 있는지 궁금할 수 있습니다. 큰 문자열을 구성하기 위해 10,000번의 문자열 추가 연산에서 덧셈 복합 대입 연산자를 사용하는 다음 프로그램을 생각해 봅시다.

**StringAppend.cs**

```csharp
//---------------------------------------------
// StringAppend.cs (c) 2006 by Charles Petzold
//---------------------------------------------
using System;
using System.Diagnostics;

class StringAppend
{
    const int iterations = 10000;

    public static void Main()
    {
        Stopwatch watch = new Stopwatch();
        string str = String.Empty;

        watch.Start();

        for (int i = 0; i < iterations; i++)
            str += "abcdefghijklmnopqurstuvxyz\r\n";

        watch.Stop();
        Console.WriteLine(watch.ElapsedMilliseconds);
    }
}
```

프로그램은 경과 시간을 계산하기 위해 `System.Diagnostics` 네임스페이스의 `Stopwatch` 클래스를 사용합니다. 스톱워치는 `for` 루프 전에 시작되고 후에 정지되며, 그다음 밀리초 단위의 경과 시간이 표시됩니다. (`Stopwatch` 클래스는 `System.dll` 어셈블리에 대한 참조가 필요합니다.)

각 문자열 추가 연산은 새 문자열 객체가 생성되게 하며, 이는 또 다른 메모리 할당을 필요로 합니다. 이전 각 문자열은 가비지 컬렉션 대상으로 표시됩니다. 이 프로그램이 얼마나 빠르게 실행되는지는 컴퓨터가 얼마나 빠른지에 달려 있습니다. 제 느린 컴퓨터는 약 8초가 필요합니다.

이 경우 더 나은 해결책은 적절하게 이름 붙은 `StringBuilder` 클래스인데, 이는 `System.Text` 네임스페이스에 정의되어 있습니다. `String` 클래스가 유지하는 문자열과 달리, `StringBuilder`가 유지하는 문자열은 변경될 수 있습니다. `StringBuilder`는 문자열에 사용되는 메모리를 동적으로 재할당합니다. 문자열의 크기가 메모리 버퍼의 크기를 초과하려고 할 때마다, 버퍼가 두 배 크기로 늘어납니다. `StringBuilder` 객체를 `String` 객체로 변환하려면 `ToString` 메서드를 호출합니다.

다음은 `StringBuilder`를 사용하는 수정된 버전의 프로그램입니다.

**StringBuilderAppend.cs**

```csharp
//----------------------------------------------------
// StringBuilderAppend.cs (c) 2006 by Charles Petzold
//----------------------------------------------------
using System;
using System.Diagnostics;
using System.Text;

class StringBuilderAppend
{
    const int iterations = 10000;

    public static void Main()
    {
        StringBuilder builder = new StringBuilder();
        Stopwatch watch = new Stopwatch();
        watch.Start();

        for (int i = 0; i < iterations; i++)
            builder.Append("abcdefghijklmnopqurstuvxyz\r\n");

        string str = builder.ToString();
        watch.Stop();
        Console.WriteLine(watch.ElapsedMilliseconds);
    }
}
```

이 프로그램이 앞 프로그램보다 1,000배 빠르게 작업을 한다는 것을 알게 될 것입니다. 제 컴퓨터에서는 4밀리초가 필요했습니다.

또 다른 효율적인 접근법은 `System.IO` 네임스페이스에 정의된 `StringWriter` 클래스를 사용하는 것입니다. 25장에서 나타냈듯이, `StringWriter`와 (텍스트 파일 쓰기에 사용하는) `StreamWriter` 모두 추상 `TextWriter` 클래스로부터 파생합니다. `StringBuilder`처럼, `StringWriter`는 복합 문자열을 조립합니다. `StringWriter`의 큰 장점은 `TextWriter` 클래스에 정의된 `Write`와 `WriteLine` 메서드의 전체 배열을 사용할 수 있다는 것입니다. 다음은 앞 두 프로그램과 같은 작업을 수행하지만 `StringWriter` 객체를 사용하는 예제 프로그램입니다.

**StringWriterAppend.cs**

```csharp
//---------------------------------------------------
// StringWriterAppend.cs (c) 2006 by Charles Petzold
//---------------------------------------------------
using System;
using System.Diagnostics;
using System.IO;

class StringWriterAppend
{
    const int iterations = 10000;

    public static void Main()
    {
        StringWriter writer = new StringWriter();
        Stopwatch watch = new Stopwatch();
        watch.Start();

        for (int i = 0; i < iterations; i++)
            writer.WriteLine("abcdefghijklmnopqurstuvxyz");

        string str = writer.ToString();
        watch.Stop();
        Console.WriteLine(watch.ElapsedMilliseconds);
    }
}
```

이 프로그램의 속도는 `StringBuilderAppend`에 필적합니다.

이 모든 것에 교훈이 있습니다. 운영 체제, 프로그래밍 언어, 클래스 라이브러리, 프레임워크가 점점 더 높은 수준의 추상화를 제공하면서, 우리 프로그래머는 때때로 표면 아래에서 진행되는 모든 메커니즘을 놓칠 수 있습니다. 코드에서 단순한 덧셈처럼 보이는 것이 사실 여러 층의 저수준 활동을 포함할 수 있습니다.

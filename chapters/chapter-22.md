# 22장. 상호 운용성 (Interoperability)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 22장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 22`)를 그대로 옮겼습니다. 이 장의 프로젝트는 이전 `SuperDate` 파일들, `ExtendedDate.cs`, `Date.cs`에 대한 링크가 필요합니다.

.NET 클래스를 작성하다가 Windows 응용 프로그래밍 인터페이스(API)가 제공하지만 어떤 .NET 클래스에서도 사용할 수 없는 무언가가 필요한 때가 올 수 있습니다. 또는, .NET으로 작성되지 않았지만 .NET 프로그램에서 사용하고 싶은 동적 링크 라이브러리(DLL) 한 무더기가 있을 수 있습니다.

이 장에서 보여 드릴 예는 이 범주들 중 어느 것에도 맞지 않지만, 어쨌든 .NET 프로그램에서 Win32 API 함수에 접근하게 해 주는 플랫폼 호출(platform invoke, 때때로 PInvoke로 줄여 씀)을 사용하는 것을 시연합니다.

어떤 C# 프로그램에서든 상호 운용성을 사용할 수 있지만, 일반적으로 코드를 클래스 안에 넣어 두고 그것을 위한 "래퍼(wrapper)"를 제공하고 싶을 것입니다. 이 예에서, `SuperDate`를 다시 한 번 확장하여 오늘 날짜에 대한 `SuperDate` 객체를 반환하는 `Today`라는 이름의 정적 메서드를 제공하겠습니다. .NET `DateTime` 구조체는 이 정보를 제공하는 `Now`라는 이름의 정적 속성을 제공하지만, 그것을 무시하고 대신 Win32 `GetSystemTime` 함수를 호출하여 `SYSTEMTIME` 구조체를 전달하겠습니다.

상호 운용성에 사용하는 많은 클래스가 `System.Runtime.InteropServices` 네임스페이스에 정의되어 있으므로, 아마 그 네임스페이스에 대한 `using` 지시문을 원할 것입니다.

`GetSystemTime` 함수는 Win32 문서에서 C 문법으로 다음과 같이 정의됩니다:

```c
void GetSystemTime(LPSYSTEMTIME lpSystemTime);
```

단일 인수는 `SYSTEMTIME` 구조체에 대한 포인터입니다. `SYSTEMTIME` 구조체는 C 문법으로 다음과 같이 정의됩니다:

```c
typedef struct _SYSTEMTIME 
{
    WORD wYear;
    WORD wMonth;
    WORD wDayOfWeek;
    WORD wDay;
    WORD wHour;
    WORD wMinute;
    WORD wSecond;
    WORD wMilliseconds;
} SYSTEMTIME, *PSYSTEMTIME;
```

`WORD` 형식 정의는 16비트 부호 없는 정수입니다. 첫 번째 단계는 이 C 구조체를 닮았지만 C# 문법을 사용하는 클래스나 구조체를 정의하는 것입니다. 다음은 한 가지 가능성입니다:

```csharp
[StructLayout(LayoutKind.Sequential)]
class SystemTime
{
    public ushort wYear;
    public ushort wMonth;
    public ushort wDayOfWeek;
    public ushort wDay;
    public ushort wHour;
    public ushort wMinute;
    public ushort wSecond;
    public ushort wMilliseconds;
}
```

같은 필드 이름을 유지했지만 그것들을 `ushort`이자 공개로 만들었습니다. 이것을 `SystemTime`이라는 이름의 구조체가 아니라 클래스로 만들었습니다. 클래스 정의 앞에 대괄호 안에 일부 정보가 있습니다. 이것을 특성(attribute)이라고 합니다. 특성은 형식이나 형식의 멤버에 첨부할 수 있는 정보입니다. 그 정보는 컴파일된 코드와 함께 메타데이터로 저장됩니다.

`StructLayoutAttribute`는 `System.Runtime.InteropServices` 네임스페이스에 정의된 클래스이며, 클래스나 구조체의 필드가 어떻게 해석되어야 하는지 설명하는 데 사용됩니다. `LayoutKind.Explicit`를 제공하고 모든 필드에 대해 바이트 오프셋을 줄 수도 있습니다.

코드는 또한 호출해야 할 Win32 함수의 선언, 이 경우 `GetSystemTime`이 필요합니다:

```csharp
[DllImport("kernel32.dll")]
static extern void GetSystemTime(SystemTime st);
```

`extern` 키워드에 주목하십시오. 이는 그것이 프로그램 외부에 있다는 뜻입니다. 특성은 함수가 저장된 동적 링크 라이브러리를 나타냅니다.

다음은 `GetSystemTime`을 호출하는 `Today`라는 이름의 정적 메서드를 담은 부분 `SuperDate` 클래스입니다.

**SuperDate3.cs**

```csharp
//-------------------------------------------
// SuperDate3.cs (c) 2006 by Charles Petzold
//-------------------------------------------
using System;
using System.Runtime.InteropServices;

partial class SuperDate
{
    [StructLayout(LayoutKind.Sequential)]
    class SystemTime
    {
        public ushort wYear;
        public ushort wMonth;
        public ushort wDayOfWeek;
        public ushort wDay;
        public ushort wHour;
        public ushort wMinute;
        public ushort wSecond;
        public ushort wMilliseconds;
    }

    [DllImport("kernel32.dll")]
    static extern void GetSystemTime(SystemTime st);

    public static SuperDate Today()
    {
        SystemTime systime = new SystemTime();
        GetSystemTime(systime);
        return new SuperDate(systime.wYear, systime.wMonth, systime.wDay);
    }
}
```

`Today` 메서드는 `SystemTime` 형식의 새 객체를 생성하고, Win32 `GetSystemTime` 함수를 호출한 다음, `SystemTime` 클래스의 필드로부터 `SuperDate` 객체를 생성합니다.

다음은 이 정적 메서드를 사용하여 오늘 날짜를 표시하는 프로그램입니다.

**GetTodaysDate.cs**

```csharp
//----------------------------------------------
// GetTodaysDate.cs (c) 2006 by Charles Petzold
//----------------------------------------------
using System;

class GetTodaysDate
{
    static void Main()
    {
        SuperDate sdToday = SuperDate.Today();
        Console.WriteLine("Today's date is " + sdToday);
    }
}
```

`GetTodaysDate` 프로젝트는 이전 `SuperDate` 파일들, ExtendedDate.cs, Date.cs도 포함합니다.

SuperDate3.cs에서 `SystemTime`을 클래스가 아니라 구조체로 정의할 수도 있습니다:

```csharp
struct SystemTime
```

그 경우, `GetSystemTime` 함수에 구조체에 대한 참조를 전달하고 싶을 것입니다:

```csharp
static extern void GetSystemTime(out SystemTime st);
```

`out` 키워드의 사용에 주목하십시오. 이는 함수에 참조가 전달되지만 객체가 먼저 초기화될 필요가 없다는 뜻입니다. 그러면 `Today`의 처음 두 문장은 다음과 같을 수 있습니다:

```csharp
SystemTime systime;
GetSystemTime(out systime);
```

PInvoke와 함께 사용할 Win32 구조체와 함수 호출의 시그니처를 정의하는 데 도움이 필요하다면, 많은 유용한 정보를 담은 위키가 있다는 것을 알면 기쁠 것입니다:

http://www.pinvoke.net

이제 날짜를 저장하는 자신만의 클래스를 구현하는 방법을 보았으니, .NET Framework의 설계자들이 그것을 어떻게 했는지 살펴봅시다.

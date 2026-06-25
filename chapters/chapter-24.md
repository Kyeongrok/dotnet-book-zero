# 24장. 이벤트와 대리자 (Events and Delegates)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 24장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 24`)를 그대로 옮겼습니다.

A와 B라는 이름의 두 클래스가 있는 시나리오를 가정해 봅시다. 클래스 A는 정보를 얻어 클래스 B에 전달하는 일을 합니다. 어떻게 할까요?

한 가지 접근법은 클래스 B가 클래스 A의 `GotNewInformation`이라는 이름의 부울 속성을 주기적으로 확인하는 것일 수 있습니다. `GotNewInformation`이 `true`이면, 클래스 B는 A의 `GetInformation`이라는 이름의 메서드를 호출할 수 있습니다. 이것은 폴링(polling)으로 알려진 기법이며, 자원 면에서 다소 낭비적인 것으로 간주됩니다.

더 나은 접근법은 클래스 A가 B의 특정 메서드, 아마 `TheNewStuffIsReady`라는 이름의 메서드를 호출하는 것일 수 있습니다. 하지만 그것은 클래스 B가 클래스 A와 상호 작용해야 할 때마다 `TheNewStuffIsReady`라는 이름의 메서드를 가져야 한다는 뜻입니다. 아마 B가 A와 해야 할, 이 정보 전달과 관련 없는 다른 활동들이 있을 수 있습니다.

이런 시나리오를 다루는 메커니즘이 .NET에 내장되어 있으며 이벤트(event)로 알려져 있습니다. 이벤트는 본질적으로 콜백 함수(call-back function)를 정의하기 위한 형식 안전(type-safe) 메커니즘입니다. 콜백 함수가 대리자(delegate)로 정의된 특정 시그니처를 가져야 하기 때문에 형식 안전으로 간주됩니다.

이 시나리오에서, 클래스 A는 이벤트를 정의하고, 클래스 B는 이벤트 처리기(event handler)로 기능할 메서드를 정의할 것입니다. 클래스 B는 이 이벤트 처리기를 클래스 A의 이벤트에 등록하고, 그러면 클래스 A는 클래스 B에 흥미로울 수 있는 새 정보가 있을 때마다 사실상 그 이벤트 처리기를 호출합니다.

여러 부분을 봅시다. 클래스 A는 다음처럼 간단하게 공개 이벤트 멤버를 정의할 것입니다:

```csharp
public event EventHandler InformationAlert;
```

이 이벤트의 이름은 `InformationAlert`입니다. 그것은 .NET Framework에 정의된 `EventHandler`라는 이름의 대리자와 연결됩니다. `System` 네임스페이스를 보면, `EventHandler`가 다음과 같이 정의된 것을 볼 수 있습니다:

```csharp
public delegate void EventHandler(Object sender, EventArgs e);
```

`EventArgs`는 `System` 네임스페이스에 정의된 클래스이며, 이벤트와 관련하여 사용되는 많은 파생 클래스의 기반 클래스입니다.

대리자는 `InformationAlert` 이벤트와 연결된 이벤트 처리기의 시그니처를 정의합니다. 클래스 B는 다음과 같이 이벤트 처리기로 기능할 메서드를 선언합니다:

```csharp
void MyInformationAlertHandler(object sender, EventArgs e)
{
    // 이벤트 처리
}
```

클래스 B는 이 이벤트 처리기를 원하는 대로 이름 지을 수 있지만, `EventHandler` 대리자와 같은 반환 형식(이 경우 `void`)과 같은 매개변수를 가져야 합니다. `EventArgs` 매개변수를 `e`로 이름 짓는 것이 흔해졌지만, 사실 원하는 대로 이름 지을 수 있습니다. (저 자신은 `args`를 선호합니다.)

이제 B는 A로부터의 이벤트 통지를 처리하기에 적합한 메서드를 가집니다. 클래스 B는 또한 이벤트 처리기를 A에 등록해야 합니다. 여기서 `a`가 클래스 B가 생성한 A 클래스의 인스턴스라고 가정하겠습니다. B는 다음과 같은 특별한 문법으로 이벤트 처리기를 "설치(install)" 또는 "등록(register)"합니다:

```csharp
a.InformationAlert += new EventHandler(MyInformationAlertHandler);
```

이벤트를 정의한 클래스의 인스턴스 뒤에 마침표와 이벤트 이름, 그다음 복합 대입 연산자, 그다음 대리자 생성자와 이벤트 처리기의 이름이 옵니다.

이제 클래스 A는 새 정보가 있을 때마다 다음과 같은 코드로 `InformationAlert` 이벤트를 "발생시킵니다(raise)" 또는 "발화시킵니다(fire)":

```csharp
if (InformationAlert != null)
    InformationAlert(this, new EventArgs());
```

이 이벤트에 등록된 이벤트 처리기가 없으면 `InformationAlert`는 `null`입니다. 등록된 이벤트 처리기가 있으면(둘 이상일 수 있음), 클래스 A는 뒤따르는 문장으로 사실상 그 모든 이벤트 처리기를 호출합니다. `InformationAlert` 뒤의 두 매개변수가 이벤트 처리기의 두 매개변수가 됩니다. 첫 번째는 이벤트를 발화시키는 객체이고, 두 번째는 `EventArgs` 형식의 인스턴스입니다. (더 많은 정보가 이벤트 처리기에 전달되어야 한다면, `EventArgs`로부터 파생하는 클래스가 대신 사용되고, 다른 대리자가 이벤트와 연결될 것입니다.)

클래스 A가 `InformationAlert` 이벤트를 발화시키면, 클래스 B의 `MyInformationAlertHandler` 메서드가 호출됩니다.

언제든지, 클래스 B는 다음과 같은 코드로 이벤트 처리기를 등록 해제할 수 있습니다:

```csharp
a.InformationAlert -= new EventHandler(MyInformationAlertHandler);
```

이번에는 복합 대입 연산자가 뺄셈을 위한 것임에 주목하십시오.

.NET 2.0에서는 이벤트 처리기를 등록하고 등록 해제하는 문법이 다소 단순화되었습니다. 다음과 같이 이벤트 처리기를 등록하는 대신

```csharp
a.InformationAlert += new EventHandler(MyInformationAlertHandler);
```

이제 그냥 메서드 이름을 사용할 수 있습니다:

```csharp
a.InformationAlert += MyInformationAlertHandler;
```

물론, `MyInformationAlertHandler`는 여전히 `EventHandler` 대리자에 따라 정의되어야 합니다.

이벤트는 문자 모드 프로그래밍에서 많이 사용되지 않지만, 그래픽 인터페이스에서 광범위하게 사용됩니다. 키보드, 마우스, 모든 종류의 컨트롤과 메뉴 — 모든 것이 이벤트를 생성하며, 이벤트 처리는 그래픽 인터페이스 프로그래밍에 필요한 기술 중 하나입니다.

그래도, 문자 모드 프로그램에 이벤트 처리기를 넣어 봅시다. 제가 선택한 클래스는 `System.Timers` 네임스페이스의 `Timer` 클래스입니다. `Timer` 클래스는 일정 시간이 경과했을 때 클래스에 주기적으로 통지하는 역할을 합니다. 그것은 다음과 같이 정의된 이벤트 처리기로 이를 합니다:

```csharp
public event ElapsedEventHandler Elapsed;
```

이벤트의 이름은 `Elapsed`이며, `ElapsedEventHandler`라는 이름의 대리자와 연결되고 `System.Timers` 네임스페이스에 다음과 같이 정의됩니다:

```csharp
public delegate void ElapsedEventHandler(Object sender, 
                                         ElapsedEventArgs e)
```

`ElapsedEventArgs` 클래스도 `System.Timers`에 정의되어 있으며, `SignalTime` 속성을 정의하는데, 이는 이벤트가 발생했을 때의 `DateTime` 객체입니다.

다음은 `Timer` 형식의 객체를 생성하고 매초 통지받도록 이벤트 처리기를 설치하는 프로그램입니다. 이 프로그램은 `System.dll` 어셈블리에 대한 참조가 필요합니다.

**SetTimer.cs**

```csharp
//-----------------------------------------
// SetTimer.cs (c) 2006 by Charles Petzold
//-----------------------------------------
using System;
using System.Timers;

class SetTimer
{
    static void Main()
    {
        Timer tmr = new Timer();
        tmr.Elapsed += TimerTickHandler;
        tmr.Interval = 1000;
        tmr.Enabled = true;

        Console.ReadLine();
        tmr.Elapsed -= TimerTickHandler;
    }
    static void TimerTickHandler(object sender, ElapsedEventArgs args)
    {
        Console.Write("\r{0} ", args.SignalTime.ToLongTimeString());
    }
}
```

`Main` 메서드는 `Timer` 형식의 객체를 생성하고 `Elapsed` 이벤트에 대한 처리기를 설치합니다. `TimerTickHandler` 메서드는 `ElapsedEventHandler` 대리자에 따라 정의됩니다. `Interval`은 1초로 설정되고 타이머가 활성화됩니다.

이 시점에서, `TimerTickHandler`는 `Timer` 객체에 의해 매초 호출됩니다. 이 메서드가 필요하다면, `sender` 매개변수를 `Timer` 객체로 캐스트하여 이벤트를 발생시키는 `Timer` 객체에 접근할 수 있습니다. 하지만 이 처리기는 `ElapsedEventArgs` 매개변수의 `SignalTime` 속성을 사용하여 현재 시간을 표시하기만 합니다. 캐리지 리턴의 사용이 새 시간이 옛 시간을 덮어쓰게 합니다.

사용자가 Enter 키를 누르면, `Console.ReadLine` 메서드가 반환되고 프로그램이 종료됩니다. 여기서 이벤트 처리기를 제거하는 것이 엄밀히 필요하지는 않지만, 해롭지 않습니다.

.NET 2.0부터는 이벤트와 함께 사용할 익명 메서드(anonymous method)를 정의하는 것이 가능합니다. 이벤트 처리기를 위한 메서드를 선언하는 대신, 보통 처리기를 설치하는 문장에 이벤트 처리 코드를 넣습니다. 다음은 이 기법의 시연입니다.

**SetTimerWithAnonymousMethod.cs**

```csharp
//------------------------------------------------------------
// SetTimerWithAnonymousMethod.cs (c) 2006 by Charles Petzold
//------------------------------------------------------------
using System;
using System.Timers;

class SetTimer
{
    static void Main()
    {
        Timer tmr = new Timer();
        tmr.Elapsed += delegate(object sender, ElapsedEventArgs args)
        {
            Console.Write("\r{0} ", args.SignalTime.ToLongTimeString());
        };
        tmr.Interval = 1000;
        tmr.Enabled = true;

        Console.ReadLine();
    }
}
```

복합 대입문 뒤에 `delegate` 키워드와 괄호 안의 대리자 매개변수가 옵니다. 중괄호가 익명 메서드의 본문을 구분합니다.

이벤트 처리기의 매개변수가 필요 없다면, 이것을 더욱 단순화할 수 있습니다:

```csharp
tmr.Elapsed += delegate
{
    Console.Write("\r{0} ", DateTime.Now.ToLongTimeString());
};
```

이제 코드는 `ElapsedEventArgs`의 `SignalTime` 속성이 아니라 정적 `DateTime.Now` 속성을 사용하여 현재 시간을 얻으므로, 메서드의 두 매개변수를 제거할 수 있습니다.

익명 메서드가 때때로 편리하지만, C# 언어의 가장 미학적으로 매력적인 기능은 아니며, 그것들이 나타나는 메서드의 지역 변수에 접근할 때 사용하기 까다로울 수 있습니다.

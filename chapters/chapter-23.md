# 23장. 날짜와 시간 (Dates and Times)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 23장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 23`)를 그대로 옮겼습니다.

.NET Framework 전반에서, 특정 시점은 `System` 네임스페이스에 정의된 구조체인 `DateTime` 형식의 객체로 표현됩니다. 일반적으로 두 가지 방법 중 하나로 `DateTime` 형식의 객체를 생성합니다. `DateTime`의 생성자 중 하나를 사용하여 특정 날짜와 시간을 나타내는 객체를 생성하거나, 세 속성(`Now`, `UtcNow`, `Today`) 중 하나를 사용하여 현재 시간이나 날짜를 나타내는 `DateTime` 객체를 생성할 수 있습니다.

다음은 `DateTime` 생성자 중 하나입니다:

```csharp
DateTime dt = new DateTime(2007, 8, 29, 15, 30, 0);
```

생성자의 여섯 인수는 연도, 월, 일, 시, 분, 초입니다. 이 생성자는 2007년 8월 29일 오후 3시 30분의 시간과 날짜를 지정합니다.

`DateTime` 생성자는 또한 연도, 월, 일만 지정하거나, 시간과 함께 밀리초를 포함하도록 정의되어 있습니다.

연도 인수는 1부터 9999까지, 월은 1부터 12까지, 일은 1부터 31까지, 시는 0부터 23까지, 분과 초 인수는 0부터 59까지, 밀리초 인수는 0부터 999까지의 범위를 가질 수 있습니다. 이 범위를 벗어나는 것은 `ArgumentOutOfRangeException`을 발생시킵니다.

`DateTime` 구조체는 `MinValue`(1년 1월 1일 자정을 나타냄)와 `MaxValue`(10,000년 1월 1일 자정 1밀리초 전)라는 이름의 `DateTime` 형식 정적 읽기 전용 필드 두 개를 정의합니다. 매개변수 없는 생성자로 `DateTime` 객체를 생성하면, 그것은 `DateTime.MinValue`와 같은 날짜와 시간을 나타냅니다.

`DateTime` 생성자는 또한 연도, 월, 일 인수의 조합이 일관되지 않으면 예외를 던집니다. 월 인수 2와 일 29는 윤년에만 받아들여집니다. `DateTime` 구조체는 1582년 교황 그레고리오 13세가 제정하고 그 후 수년과 수세기에 걸쳐 결국 전 세계적으로 채택된 그레고리력과 연관된 윤년 규칙을 사용합니다. 그레고리력에서 어떤 해는 4로 나누어떨어지지만 100으로 나누어떨어지지 않으면(400으로 나누어떨어지는 경우는 제외) 윤년입니다. 1900년은 윤년이 아니었지만 2000년은 윤년이었습니다.

그레고리력 채택 이전에 시행되던 달력은 이제 율리우스력으로 알려져 있는데, 이는 율리우스 카이사르의 치세 동안 도입되었습니다. 윤년이 예외 없이 4년마다 기념되었습니다. `DateTime` 생성자는 그레고리력 발명 이전 연도에 대해서도 그레고리력 윤년 규칙을 따릅니다. 서기(Common Era) 이전 연도를 지정하는 데 `DateTime`을 사용할 방법은 없습니다.

`DateTime`은 `DateTime` 객체가 나타내는 날짜와 시간을 나타내는 `Int32` 형식의 get 전용 속성 아홉 개를 정의합니다. 이 속성들은 `Year`, `Month`, `Day`, `Hour`, `Minute`, `Second`, `Millisecond`, `DayOfWeek`(일요일에 대한 0부터 토요일에 대한 6까지의 값), `DayOfYear`(1부터 366까지의 값)라는 이름입니다.

이 속성들이 get 전용임을 강조하겠습니다. 일단 생성되면, `DateTime` 객체는 불변입니다.

`DateTime`은 현재 날짜와 시간을 나타내는 `DateTime` 형식의 객체를 생성할 수 있게 해 주는 정적 속성 세 개를 포함합니다. `Now` 속성은 현재 지역 날짜와 시간으로 `DateTime` 객체를 생성합니다:

```csharp
DateTime dtLocal = DateTime.Now;
```

정적 `Today` 속성은 현재 지역 날짜로, 다만 `Hour`, `Minute`, `Second`, `Millisecond` 속성이 모두 0으로 설정된 `DateTime` 객체를 생성합니다:

```csharp
DateTime dateToday = DateTime.Today;
```

이 코드는 다음과 동등합니다:

```csharp
DateTime dateToday = DateTime.Now.Date;
```

`Date` 인스턴스 속성은 기존 `DateTime` 객체를 기반으로 하되 `Hour`, `Minute`, `Second`, `Millisecond` 속성이 0으로 설정된 새 `DateTime` 객체를 생성합니다.

정적 `UtcNow` 속성은 협정 세계시(Coordinated Universal Time, UTC)의 현재 날짜와 시간에 대한 `DateTime`을 반환합니다:

```csharp
DateTime dtUtc = DateTime.UtcNow;
```

알다시피, 전 세계 정부들은 수많은 시간대를 정의하여 지역 시간이 UTC로부터 한 시간 또는 30분 단위의 오프셋으로 계산되게 했는데, UTC는 기본적으로 한때 그리니치 표준시(GMT)라고 불리던 것입니다.

영국 그리니치는 시간 표준의 발전에서 중요한 역할을 했는데, 그것이 1675년 바다의 선박을 위한 천문 항법 기술을 개발하기 위해 설립된 왕립 그리니치 천문대(RGO)의 소재지이기 때문입니다. 1760년대에 천문대는 편의를 위해 본초 자오선(경도 0°선)을 그리니치에 둔 항해 연감을 출판하기 시작했습니다. 이 자오선 체계는 결국 1884년에 세계 표준으로 합의되었지만, 프랑스는 1911년까지 파리를 본초 자오선으로 계속 사용했습니다.

그리니치 표준시는 1833년 천문대가 매일 오후 1시에 템스강의 선박에게 보이는 공을 떨어뜨리기 시작하면서 시작되었습니다. 1840년대에 GMT는 수년에 걸쳐 발전한 다양한 시간대를 대체하기 위해 영국 전체의 표준 시간으로 선언되었습니다.

요즘 협정 세계시라는 용어의 사용이 그리니치 표준시보다 과학적으로 더 정확한 것으로 간주됩니다. 협정 세계시는 영어 어순(약어 CUT를 함의함)과 프랑스어 *Temps Universel Coordonné*(약어 TUC를 가짐) 사이의 일종의 타협으로 UTC로 줄여 씁니다. 1972년 이후 국제 협정에 의해, UTC는 전 세계가 동일합니다.

UTC 초의 길이는 천문 관측이 아니라 원자 표준을 기반으로 합니다. 지구의 자전이 점차 느려지고 있기 때문에, 가끔 UTC를 천문 태양시와 동기화하기 위해 조정해야 합니다. 이것은 윤초(leap second)의 도입으로 이루어집니다.

Windows가 유지하는 시스템 날짜와 시간은 지역 시간이 아니라 UTC이며, 요즘 그 시간은 보통 인터넷 시간 서버에서 설정(되고 자동으로 보정)됩니다. Windows는 또한 현재 시간대를 유지하는데, 사용자가 제어판에서 열거나 Windows 작업 표시줄의 시간을 더블 클릭하여 여는 날짜/시간 속성 대화 상자에서 설정합니다. Windows 애플리케이션이 지역 시간을 필요로 할 때마다, 그 시간은 현재 시간대를 기반으로 UTC로부터 계산됩니다. (한때 그랬던 것처럼) 지역 시간이 아니라 UTC로 시스템 시간을 유지하면 Windows가 시간대나 일광 절약 시간의 변화에 맞춰 조정하기 더 쉽습니다.

일광 절약 시간(daylight saving time)은 많은 지역에서 지키는, 1년에 두 번 시계를 바꾸는 기묘한 관습입니다. 그 뒤의 원리는 간단합니다. 하지(summer solstice)가 다가오면서 해가 더 일찍 뜨고 더 늦게 지므로, 조금 일찍 일어나 저녁에 더 많은 햇빛을 즐기는 것이 별일 아닙니다. 어떤 나라는 일광 절약 시간을 지키고 어떤 나라는 지키지 않으며, 지키는 나라들도 자주 다른 날짜에 그것을 시작하고 끝냅니다. 일부 나라, 특히 미국 내에서도 일광 절약 시간은 일관되지 않게 구현되며, 때로는 같은 주 안에서도 그렇습니다. 날짜/시간 속성 대화 상자는 사용자가 Windows가 일광 절약 시간에 맞춰 자동으로 조정할지 지정할 수 있게 합니다.

.NET 1.X에서는 특정 `DateTime` 객체가 UTC를 나타내는지 지역 시간을 나타내는지 함의하는 것이 `DateTime` 구조체에 없었습니다. 이 구조체를 사용하는 프로그램은 그 특정 정보를 스스로 추적해야 했습니다.

.NET 2.0에서는 `Kind`라는 이름의 새로운 get 전용 속성이 `DateTime` 구조체에 도입되었는데, `DateTimeKind` 형식으로, 이는 `Unspecified`, `Local`, `Utc` 세 멤버를 담은 열거형입니다.

정적 `Now`나 `Today` 속성으로 `DateTime` 객체를 생성하면, `Kind` 속성은 `DateTimeKind.Local`과 같습니다. 반면, 정적 `DateTime.UtcNow` 속성은 `Kind` 속성이 `DateTimeKind.Utc`로 설정된 `DateTime` 객체를 반환합니다.

위에 보인 생성자로 `DateTime` 객체를 생성하면:

```csharp
DateTime dt = new DateTime(2007, 8, 29, 15, 30, 0);
```

`Kind` 속성은 `DateTimeKind.Unspecified`로 설정됩니다. 하지만 .NET 2.0은 또한 시간의 종류를 지정할 수 있게 해 주는 추가 생성자를 도입했습니다:

```csharp
DateTime dtLocal = new DateTime(2007, 8, 29, 15, 30, 0,
                                DateTimeKind.Local);
```

이 `DateTime` 객체는 `DateTimeKind.Local`의 `Kind` 속성을 가집니다.

`DateTime`은 UTC와 지역 시간 사이를 변환하는 `ToLocalTime`과 `ToUniversalTime`이라는 이름의 인스턴스 메서드 두 개를 정의합니다. 예를 들면:

```csharp
DateTime dtUtc = dtLocal.ToUniversalTime();
```

`ToLocalTime`과 `ToUniversalTime` 메서드는 `DateTime` 객체의 `Kind` 속성을 검사하고, 시간이 이미 원하는 종류이면 변환을 수행하지 않습니다. 예를 들어, 다음 코드를 생각해 봅시다:

```csharp
DateTime dtNew = dt.ToLocalTime();
```

`dt`의 `Kind` 속성이 `DateTimeKind.Unspecified`나 `DateTimeKind.Utc`와 같으면, `ToLocalTime` 메서드는 `dt`가 UTC 시간을 나타낸다는 가정 하에 지역 시간을 반환합니다. 하지만 `dt`의 `Kind` 속성이 `DateTimeKind.Local`이면, `ToLocalTime`은 `dt`에 인코딩된 것과 같은 시간을 반환합니다.

`DateTime`의 모든 속성처럼, `Kind` 속성은 get 전용입니다. 특정 `DateTime` 객체의 `Kind` 속성을 바꿔야 한다면, 정적 `SpecifyKind` 메서드를 사용하여 새 `DateTime` 객체를 생성할 수 있습니다:

```csharp
DateTime dtLocal = DateTime.SpecifyKind(dt, DateTimeKind.Local);
```

## 틱 카운트 (Tick Counts)

날짜와 시간을 나타내는 또 다른 방법은 100나노초 클록 틱(tick)의 수로 하는 것입니다. 내부적으로, `DateTime` 구조체는 날짜와 시간을 서기 1년 1월 1일 자정 이후의 틱 수로 저장합니다. 이 값은 `long` 형식의 get 전용 `Ticks` 속성에서 얻을 수 있습니다.

2001년 1월 1일 자정을 나타내는 `DateTime` 객체의 경우, `Ticks` 속성은 631,139,040,000,000,000 값을 반환합니다. 1밀리초에 10,000 틱, 1초에 10,000,000 틱, 1분에 600,000,000 틱, 1시간에 36,000,000,000 틱, 하루에 864,000,000,000 틱이 있습니다. 이는 그 2000년 동안 730,485일이 경과했다는 뜻이며, 연평균 365.2425일입니다.

연평균 365.2425일이라는 값은 그레고리력에 대해 정확합니다. 대부분의 해는 365일입니다. 4년마다의 추가 하루는 연평균 일수에 0.25를 더합니다. 100년마다 추가 하루를 제외하면 연평균 일수가 0.01 줄어듭니다. 400년마다 추가 하루를 포함하면 연평균 일수가 0.0025 늘어납니다. 다시 말해,

```
365 + ¼ - 1/100 + 1/400 = 365.2425
```

`DateTime` 구조체는 1/1/1 날짜 이후의 틱 수로부터 `DateTime` 객체를 생성할 수 있게 해 주는 생성자를 정의합니다. 추가 생성자는 `DateTimeKind` 인수를 포함합니다.

## DateTime 계산과 TimeSpan

`DateTime` 구조체는 날짜와 시간에 대한 계산을 수행할 수 있게 해 주는 여러 메서드와 오버로드된 연산자를 담고 있습니다. 비교 연산자(`==`, `!=`, `<`, `>`, `<=`, `>=`)는 모두 `DateTime` 객체에 유효합니다. 덧셈과 뺄셈도 지원됩니다.

한 `DateTime` 객체에서 다른 객체를 빼면, 결과는 `TimeSpan` 형식의 객체입니다:

```csharp
TimeSpan ts = dt1 - dt2;
```

`TimeSpan`은 `System` 네임스페이스에 정의된 또 다른 구조체로, 100나노초 단위의 경과 시간을 나타내는데, 이는 `DateTime`의 `Ticks` 속성과 같은 단위입니다. `TimeSpan`도 `Ticks` 속성과, 100나노초 단위의 인수를 받는 생성자를 가집니다.

`DateTime`과 `TimeSpan`의 `Ticks` 속성은 비슷해 보일 수 있지만, 그것들을 구별하는 것이 중요합니다. `DateTime`의 `Ticks` 속성은 항상 서기 1년 1월 1일 이후의 100나노초 간격의 수입니다. `TimeSpan` 객체는 경과 시간의 기간을 나타내므로, 그 `Ticks` 속성은 두 시점 사이의 100나노초의 수입니다. 상등 연산자 오른쪽에 암시적 `TimeSpan` 객체가 관련된 다음 식은 항상 `true`를 반환합니다:

```csharp
dt.Ticks == (dt - DateTime.MinValue).Ticks
```

`TimeSpan` 객체의 `Ticks` 속성은 음수일 수 있습니다. `DateTime`의 `Ticks` 속성은 항상 음이 아닙니다.

`TimeSpan`은 특정 일수, 시, 분, 초, 밀리초를 지정할 수 있게 해 주는 여러 생성자를 정의합니다. 예를 들어, 다음 생성자는 40일 30시간 20분 10초의 기간을 나타내는 `TimeSpan` 객체를 반환합니다:

```csharp
TimeSpan ts = new TimeSpan(40, 30, 20, 10);
```

월이나 연도는 고정된 일수를 갖지 않기 때문에 월이나 연도가 관련된 `TimeSpan` 생성자는 없습니다. `TimeSpan` 생성자의 값들은 특정 일수, 시간 수 등을 나타냅니다. 그것들은 `DateTime` 생성자의 값처럼 제한되지 않으며, 음수일 수 있습니다. 다음 문장은 완벽하게 합법적입니다:

```csharp
TimeSpan ts = new TimeSpan(4000, -3000, -2000, 1000);
```

`TimeSpan`은 `Ticks` 외에 get 전용 속성 열 개를 정의합니다. `TimeSpan` 객체에 전달된 인수와 관계없이, `Days` 속성은 정수 일수입니다. `Hours` 속성은 0부터 23까지, `Minutes`와 `Seconds` 속성은 0부터 59까지, `Milliseconds` 속성은 0부터 999까지의 범위입니다.

나머지 다섯 `TimeSpan` 속성은 모두 `double` 형식이며 원하는 단위로 `TimeSpan` 객체를 제공합니다. 이 속성들은 `TotalDays`, `TotalHours`, `TotalMinutes`, `TotalSeconds`, `TotalMilliseconds`라는 이름입니다. 값은 `Ticks` 속성을 `TicksPerDay`, `TicksPerHour` 등의 이름을 가진 상수 필드로 나누어 계산됩니다.

## 전 세계의 달력 (Calendars Around the World)

네 개의 `DateTime` 생성자는 `Calendar` 형식의 인수를 가집니다. 예를 들면:

```csharp
new DateTime(year, month, day, cal);
```

마지막 인수는 `Calendar` 형식이며 연도, 월, 일 인수가 어떻게 해석되어야 하는지 나타냅니다. `Calendar` 인수가 없는 생성자는 그레고리력의 날짜를 가리키는 것으로 가정됩니다. 이 다른 생성자들은 인수가 다른 달력의 날짜를 가리킬 수 있게 합니다.

`Calendar`는 `System.Globalization` 네임스페이스에 정의된 추상 클래스로, 이 네임스페이스에는 `Calendar`로부터 파생하는 클래스들도 포함됩니다:

```
Object
 Calendar
  EastAsianLunisolarCalendar
  GregorianCalendar
  HebrewCalendar
  HijriCalendar
  JapaneseCalendar
  JulianCalendar
  KoreanCalendar
  PersianCalendar
  TaiwanCalendar
  ThaiBuddhistCalendar
  UmAlQuraCalendar
```

`Calendar` 객체를 `DateTime` 생성자의 마지막 인수로 포함하면, 다른 일관성 규칙이 적용됩니다. 예를 들어,

```csharp
new DateTime(1900, 2, 29)
```

은 1900년이 그레고리력에서 윤년이 아니기 때문에 예외를 생성합니다. 하지만,

```csharp
new DateTime(1900, 2, 29, new JulianCalendar())
```

은 율리우스력에서 4로 나누어떨어지는 모든 해가 윤년이기 때문에 예외를 일으키지 않습니다.

게다가, `JulianCalendar` 객체를 사용하여 실제로 그 `DateTime` 객체를 생성한 다음 `DateTime` 구조체의 개별 속성을 보면, `Month`가 3(3월)과 같고 `Day`가 13과 같음을 발견합니다. `DateTime` 구조체의 `Year`, `Month`, `Day` 속성은 항상 그레고리력의 날짜를 나타냅니다. 생성자는 사실상 특정 달력의 날짜를 틱 카운트로 변환합니다. `DateTime` 속성은 그 틱 카운트에서 그레고리력의 날짜로 변환합니다.

그레고리력의 원래 채택은 1582년 10월 4일 다음 날짜가 1582년 10월 15일이 되게 하여 사실상 10일을 건너뛰었습니다. 다음을 호출하면

```csharp
new DateTime(1582, 10, 5, new JulianCalendar())
```

결과 `DateTime` 객체의 `Month` 속성은 10이고 `Day` 속성은 실제로 15가 됩니다.

더 흥미로워집니다. 다음을 호출한다고 가정해 봅시다:

```csharp
new DateTime(5762, 5, 20, new HebrewCalendar())
```

그것은 히브리력 5762년 셰바트(Shevat)월 20일입니다. 결과 `DateTime` 구조체는 2002의 `Year` 속성과, 둘 다 2와 같은 `Month`와 `Day` 속성을 가집니다. 기본적으로 여기서 여러분이 가진 것은 히브리력에서 그레고리력으로의 변환입니다. `DateTime` 생성자의 마지막 인수가 `HebrewCalendar` 객체일 때, `Month` 인수는 일부 연도에 13으로 설정될 수 있습니다.

마찬가지로, 이슬람력의 날짜를 지정할 수 있습니다:

```csharp
new DateTime(1422, 11, 20, new HijriCalendar())
```

그것은 1422년 두 알 카다(Dhu'l-Qa'dah)월 20일입니다. 역시, 결과 `DateTime` 구조체는 2002의 `Year` 속성과 둘 다 2와 같은 `Month`와 `Day` 속성을 가집니다.

그레고리력 날짜에서 다른 달력으로 변환하려면, 특정 달력의 인스턴스를 생성해야 합니다. 예를 들면,

```csharp
HebrewCalendar hebrewcal = new HebrewCalendar();
HijriCalendar hijrical = new HijriCalendar();
```

`DateTime` 객체도 필요합니다:

```csharp
DateTime dt = new DateTime(2002, 2, 2);
```

이 그레고리력 날짜를 히브리력이나 이슬람력의 날짜로 변환하려면, `Calendar`가 정의하고 `HebrewCalendar`와 `HijriCalendar`가 상속한 `GetYear`, `GetMonth`, `GetDayOfMonth` 메서드를 호출하여 변환할 `DateTime` 객체를 전달합니다. 예를 들어, 식

```csharp
hijrical.GetYear(dt)
```

은 1422를 반환합니다.

## 읽기 좋은 표현 (A Readable Rendition)

`DateTime`에서 가장 중요한 메서드 중 일부는 날짜와 시간을 사람이 읽을 수 있는 형태로 서식화하는 것들입니다. `DateTime` 서식화는 구분자와 월 이름, 사용자 언어의 요일 이름을 포함하여 사용자의 선호하는 문화권 설정을 포함합니다.

날짜와 시간을 표시할 때, 일반적으로 서식화가 문화권에 특화되기를 원합니다. 하지만 때때로 그것이 바람직하지 않습니다. 때때로 날짜와 시간은 여러 문화권의 사람들이 봐야 하거나 비슷한 문서와 병합되어야 하는 문서에 포함되어야 합니다. 이 경우, 프로그램은 아마 어떤 국제 표준에 따라 일관된 날짜와 시간 형식을 사용해야 합니다. .NET Framework의 용어로, 그런 형식을 문화권 불변(culture-invariant)이라고 합니다.

`DateTime`이 정의한 `ToString` 메서드는 물론 인수 없는 버전을 갖지만, 서식 문자열이나 `IFormatProvider` 인터페이스를 구현하는 클래스의 인스턴스, 또는 둘 다를 받는 오버로드도 갖습니다. `DateTime` 객체를 서식화하기 위해, `IFormatProvider`를 구현하는 적절한 클래스는 `System.Globalization` 네임스페이스에 있는 `DateTimeFormatInfo`입니다. `DateTimeFormatInfo`는 `DateTimeFormatInfo`의 인스턴스를 반환하는 `CurrentInfo`와 `InvariantInfo`라는 이름의 정적 속성 두 개를 가집니다.

다음 프로그램은 현재 날짜와 시간을 서식화하기 위해 서식 문자열과 `DateTimeFormatInfo` 객체의 조합을 보여 줍니다.

**DateAndTimeFormatting.cs**

```csharp
//------------------------------------------------------
// DateAndTimeFormatting.cs (c) 2006 by Charles Petzold
//------------------------------------------------------
using System;
using System.Globalization;

class DateAndTimeFormatting
{
    static DateTime dt = DateTime.Now;

    static void Main()
    {
        ShowFormatting(DateTimeFormatInfo.InvariantInfo, "InvariantInfo");
        ShowFormatting(DateTimeFormatInfo.CurrentInfo, "CurrentInfo");
    }
    static void ShowFormatting(DateTimeFormatInfo format, string strLabel)
    {
        Console.WriteLine(strLabel);
        Console.WriteLine(new string('-', strLabel.Length));

        string[] strFormats = {"d", "D", "f", "F", "g", "G", "m", 
                               "r", "s", "t", "T", "u", "U", "y" };

        foreach (string strFormat in strFormats)
            Console.WriteLine("{0}: {1}", strFormat,
                              dt.ToString(strFormat, format));
        Console.WriteLine();
    }
}
```

`ShowFormatting` 메서드의 `strFormats` 배열에 주목하십시오. 그 배열은 `ToString` 메서드에서 사용할 수 있는 서식 문자열을 담고 있습니다. (`Console.WriteLine`의 서식 문자열의 자리 표시자에서도 같은 글자들을 사용할 수 있습니다.) 프로그램은 먼저 `DateTimeFormatInfo.InvariantInfo`에 대한 서식화를 보여 줍니다:

```
InvariantInfo
-------------
d: 12/02/2006
D: Saturday, 02 December 2006
f: Saturday, 02 December 2006 16:48
F: Saturday, 02 December 2006 16:48:43
g: 12/02/2006 16:48
G: 12/02/2006 16:48:43
m: December 02
r: Sat, 02 Dec 2006 16:48:43 GMT
s: 2006-12-02T16:48:43
t: 16:48
T: 16:48:43
u: 2006-12-02 16:48:43Z
U: Saturday, 02 December 2006 21:48:43
y: 2006 December
```

제 지역 설정이 미국 영어로 설정되어 있어서, `DateTimeFormatInfo.CurrentInfo`에 대해 다음 서식화가 표시됩니다:

```
CurrentInfo
-----------
d: 12/2/2006
D: Saturday, December 02, 2006
f: Saturday, December 02, 2006 4:48 PM
F: Saturday, December 02, 2006 4:48:43 PM
g: 12/2/2006 4:48 PM
G: 12/2/2006 4:48:43 PM
m: December 02
r: Sat, 02 Dec 2006 16:48:43 GMT
s: 2006-12-02T16:48:43
t: 4:48 PM
T: 4:48:43 PM
u: 2006-12-02 16:48:43Z
U: Saturday, December 02, 2006 9:48:43 PM
y: December, 2006
```

글자들은 일종의 연상 기호(mnemonic)입니다:

| 글자 | 연상 |
|---|---|
| d | Date(날짜) |
| f | Full(전체) |
| g | General(일반) |
| m | month/day(월/일) |
| r | RFC |
| s | sortable(정렬 가능) |
| t | time(시간) |
| u | universal(세계시) |
| y | year/month(연/월) |

대문자와 소문자 글자가 다른 결과를 낼 때(예: `d`와 `D`), 대문자 글자가 더 긴 문자열을 냅니다. `r`, `R`, `s`, `u` 서식 문자열의 경우, `ToString`의 두 번째 인수와 관계없이 결과가 같습니다. (자신만의 서식화를 정의할 수도 있습니다.)

`null`이거나 없는 서식 문자열 인수를 가진 `ToString` 메서드는 `G`와 같습니다. `DateTimeFormatInfo` 인수가 없는 `ToString`은 `DateTimeFormatInfo.CurrentInfo`와 같습니다.

`r`이나 `R`을 사용하면 RFC 1123 형식이 됩니다. (RFC는 Request for Comments의 약자입니다. RFC는 인터넷 표준의 문서이며 인터넷 엔지니어링 태스크 포스(http://www.ietf.org)의 웹 사이트를 포함한 많은 출처에서 얻을 수 있습니다.) `s` 형식은 ISO 8601 형식으로 알려져 있으며, 세계적이고 쉽게 정렬 가능하도록 의도되었습니다. 가운데의 `T`는 시간 지정자(time designator)로 알려져 있으며 날짜와 시간을 구분합니다. 월이나 그 달의 일로 시작하는 날짜는 그만큼 쉽게 정렬될 수 없습니다. `u` 형식은 시간 지정자가 빠지고 문자열이 `Z`로 끝난다는 점을 제외하면 `s`와 비슷합니다. 군과 무선 분야에서, UTC는 때때로 줄루(Zulu) 시간으로 알려져 있는데, 줄루는 `Z`를 나타내는 데 사용되고, `Z`는 경도 0도를 가리킵니다.

`U` 형식 옵션은 `DateTime` 값이 지역 시간이면 UTC로 변환을 수행합니다.

`DateTime` 구조체에는 네 가지 다른 편리한 문화권별 서식화 메서드가 있습니다:

- `ToShortDateString`은 `d` 서식화와 동등합니다.
- `ToLongDateString`은 `D` 서식화와 동등합니다.
- `ToShortTimeString`은 `t` 서식화와 동등합니다.
- `ToLongTimeString`은 `T` 서식화와 동등합니다.

이제 국가별 옵션 대화 상자로 가서 로케일을 프랑스로 바꾸십시오. `InvariantInfo` 서식화는 같지만, `CurrentInfo` 결과는 분명히 다릅니다:

```
CurrentInfo
-----------
d: 02/12/2006
D: samedi 2 décembre 2006
f: samedi 2 décembre 2006 17:07
F: samedi 2 décembre 2006 17:07:24
g: 02/12/2006 17:07
G: 02/12/2006 17:07:24
m: 2 décembre
r: Sat, 02 Dec 2006 17:07:24 GMT
s: 2006-12-02T17:07:24
t: 17:07
T: 17:07:24
u: 2006-12-02 17:07:24Z
U: samedi 2 décembre 2006 22:07:24
y: décembre 2006
```

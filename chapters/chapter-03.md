# 3장. 런타임과 SDK (Runtimes and SDKs)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 3장 한국어 번역

> **옮긴이 참고:** 이 장의 다운로드 URL과 버전 정보(.NET 1.1/2.0/3.0, Visual Studio 2005, Visual C# 2005 Express 등)는 책이 집필된 2006~2007년 당시 기준입니다. 오늘날에는 무료 [.NET SDK](https://dotnet.microsoft.com/download)와 [Visual Studio](https://visualstudio.microsoft.com/) 또는 Visual Studio Code를 사용하면 되며, 문서는 [Microsoft Learn](https://learn.microsoft.com/dotnet/)에서 온라인으로 볼 수 있습니다. 본문은 원문의 역사적 내용을 그대로 옮깁니다.

여러분의 컴퓨터에서 .NET 프로그램을 **실행**하려면, .NET **"런타임(runtime)"**, **"런타임 구성 요소(runtime components)"**, **"재배포 패키지(redistributable)"** 또는 **"재배포 가능 패키지(redistributable package)"** 등으로 다양하게 불리는 소프트웨어가 설치되어 있어야 합니다. **"재배포 가능(redistributable)"** 이라는 용어는, 여러분 같은 소프트웨어 개발자가, .NET Framework가 있어야 실행되는 애플리케이션의 설치 과정의 일부로서 .NET 런타임을 함께 배포할 수 있다는 뜻입니다.

.NET 프로그램을 실행하려면 .NET 런타임 구성 요소가 필요합니다. 그리고 여러분의 컴퓨터에서 .NET 프로그램을 **개발**하려면 **.NET Framework 소프트웨어 개발 키트(Software Development Kit, SDK)** 도 설치해야 합니다. 런타임과 SDK는 모두 무료이며, 보통 같은 웹 페이지나 관련 웹 페이지에서 다운로드할 수 있습니다.

현재 여러분의 컴퓨터에 어떤 버전의 .NET이 (만약 있다면) 설치되어 있는지 확인하려면, 다음 기술 지원(Knowledge Base) 문서가 도움이 됩니다:

http://support.microsoft.com/kb/318785

.NET Framework 1.1과 그 SDK를 설치하려면 이 페이지로 가십시오:

http://msdn2.microsoft.com/netframework/aa569264.aspx

이 페이지에는 .NET 1.1용 재배포 패키지가 포함되어 있지만, 최종 사용자는 Windows 업데이트의 일부로 .NET 1.1 런타임 구성 요소를 설치하는 것이 권장됩니다.

.NET Framework 2.0은 여기로 가십시오:

http://msdn2.microsoft.com/netframework/aa731542.aspx

.NET Framework 3.0은 여기로 가십시오:

http://msdn2.microsoft.com/windowsvista/aa904955.aspx

이 페이지에서 SDK는 **"Windows SDK"** 라고 지칭됩니다. 이 글을 쓰는 시점에서 .NET 버전 3.0은 비교적 최신이지만, Microsoft Windows Vista에 내장되어 있기 때문에 .NET의 "표준" 버전이 될 가능성이 높습니다. 다만, 기존 사용자 기반이 더 낮은 버전의 .NET을 지원하는 것이 확실하다면, 그 더 낮은 버전을 대상으로 삼고 싶을 수도 있습니다.

Microsoft Visual Studio의 가장 최신 버전은 Visual Studio 2005이며, 여기에는 .NET Framework 2.0 SDK가 포함되어 있습니다. 다음 버전의 Visual Studio에는 .NET Framework 3.0 SDK가 포함될 것입니다. 그동안, Visual Studio로 .NET 3.0 프로그래밍을 하고 싶다면 Visual Studio 2005와 함께 3.0 SDK를 설치해야 합니다. .NET 3.0의 특정 하위 시스템(예: Windows Presentation Foundation, Windows Communication Foundation, Windows Workflow Foundation 등)을 위한 프로그래밍이 필요하다면, Visual Studio 2005용 확장(extension)을 설치할 수 있습니다. 이 확장들은 .NET Framework 3.0 페이지에서 링크로 제공됩니다.

Microsoft는 또한 무료 **Visual C# 2005 Express Edition** 을 제공하는데, 여기에서 다운로드할 수 있습니다:

http://msdn.microsoft.com/vstudio/express/visualcsharp

이 패키지는 .NET 2.0 런타임과 SDK의 상당 부분을 설치합니다. (Visual C# Express Edition에 더해 2.0 SDK를 추가로 설치할 수도 있습니다.) 설치 과정에서 MSDN을 설치할지 묻는데, MSDN은 Microsoft Developer Network의 약자로 .NET 클래스 라이브러리를 포함한 문서를 가리킵니다. 이 문서는 거의 틀림없이 설치하고 싶을 것입니다.

엄밀히 말하면, .NET을 위한 프로그래밍을 하는 데 Visual Studio나 Visual C#이 반드시 필요한 것은 아닙니다. .NET Framework SDK에는 명령줄(command-line) 버전의 C# 컴파일러가 함께 들어 있으므로, 그것을 사용할 수 있습니다. 다만, Visual Studio와 Visual C#은 .NET 프로그래밍의 여러 측면을 단순화해 줍니다.

컴파일러 자체를 제외하면, SDK에서 아마 가장 중요한 부분은 .NET 클래스 라이브러리의 문서일 것입니다. SDK 중 하나를 설치하면 SDK 자체가 Windows 시작 메뉴에 나타나고, 그 그룹 안에 Documentation(문서) 항목이 나타납니다. (Visual C# 2005 Express Edition만 설치한 경우에는, Visual C#의 Help 메뉴에서 Contents를 선택하여 문서를 불러올 수 있습니다.)

.NET 문서는 **Document Explorer** 애플리케이션으로 표시됩니다. Document Explorer 창의 왼쪽에는 하단의 탭으로 Content(목차) 보기와 Index(색인) 보기를 전환할 수 있는 창(pane)이 있습니다. 오른쪽 창에는 선택한 항목에 대한 정보가 표시됩니다.

Content 탭을 선택하십시오. .NET 클래스 라이브러리의 문서를 찾아보시기 바랍니다. .NET 1.1 SDK를 설치했다면, 다음 계층 구조에서 Class Library 항목을 찾으면 됩니다:

```
.NET Framework SDK
  Reference
    Class Library
```

더 나중에 나온 SDK에서는 계층 구조가 조금 더 짧습니다:

```
.NET Framework SDK
  Class Library
```

또는:

```
.NET Framework Development
  Class Library
```

이것을 찾으면, 항목들이 길게 나열되어 있는 모습을 보고 바로 알아챌 수 있습니다. 앞쪽의 많은 항목들은 **Microsoft** 라는 단어로 시작합니다. 뒤쪽의 항목들은 **System** 이라는 단어로 시작합니다. 여기서 여러분이 보고 있는 것이 .NET Framework의 기본 클래스 문서이며, 여러분은 이 문서와 많은 시간을 보내게 될 것입니다. .NET Framework 문서는 다음 페이지에서 온라인으로도 접근할 수 있습니다:

http://msdn2.microsoft.com/library/aa388745.aspx

이 긴 목록에서 **Microsoft** 또는 **System** 이라는 단어로 시작하는 최상위 항목들을 **네임스페이스(namespace)** 라고 합니다. 네임스페이스는 .NET Framework를 기능별 그룹으로 나누는 역할을 합니다. 예를 들어 `System.Windows.Forms`는 Windows Forms의 기본 네임스페이스입니다. 네임스페이스는 또한 중복된 클래스 이름으로 인해 생기는 문제를 피하는 데도 도움이 됩니다. .NET Framework에는 같은 이름을 가진 서로 다른 클래스들이 있을 수 있습니다. 이 클래스들이 서로 다른 네임스페이스에 있다면 이름 충돌(name clash)이 일어나지 않습니다. 예를 들어 `Timer`라는 이름의 클래스는 세 개가 있는데, 모두 서로 다른 네임스페이스에 있습니다.

이 네임스페이스들 중 일부는 여러분의 삶에 친밀한 일부가 될 것이고, 다른 일부는 아마 평생 알게 될 일이 없을 것입니다. 인기 있는 티셔츠 문구처럼, "이렇게 많은 .NET 네임스페이스… 그런데 시간은 너무 부족하네(So many .NET namespaces… so little time)."

가장 중요한 네임스페이스는 **System** 이며, 이 책에서 제가 가장 많이 언급할 네임스페이스가 바로 그것입니다. 몇몇 다른 네임스페이스도 전통적인 문자 모드 프로그램에서조차 종종 유용합니다. `System.Globalization` 네임스페이스에는 여러분의 프로그램을 국제 시장에 맞게 조정하는 데 도움이 되는 클래스들이 들어 있습니다. `System.Collections`와 `System.Collections.Generic`에는 큐(queue), 스택(stack), 딕셔너리(dictionary)와 같은 익숙한 컬렉션에 정보를 저장하는 데 도움이 되는 클래스들이 들어 있습니다. `System.IO` 네임스페이스에는 파일과 스트림을 다루기 위한 필수 클래스들이 들어 있고, `System.Xml`은 XML을 다루기 위해 그러한 클래스들을 보완합니다.

문서에서 이 네임스페이스들 중 하나를 열어 보면, 그 네임스페이스에 정의된 여러 형식(type)을 볼 수 있습니다. 이 형식들 대부분은 클래스(class)입니다. 일부는 구조체(structure)입니다. 다른 것들은 인터페이스(interface), 열거형(enumeration), 대리자(delegate)입니다. 이 다섯 가지 형식에 대해서는 이어지는 본문에서 더 자세히 배우게 됩니다. 클래스나 구조체를 열어 보면, 그 형식의 멤버(member)들을 볼 수 있습니다. 이 멤버들에는 생성자(constructor), 필드(field), 메서드(method), 속성(property), 이벤트(event)가 포함될 수 있는데, 이것들에 대해서도 이어지는 본문에서 더 자세히 배우게 됩니다.

.NET 프로그래밍을 할 때마다(또는 이 책이나 다른 .NET 프로그래밍 책을 읽을 때마다), 여러분은 아마도 .NET 문서를 열어 두고 언제든 찾아볼 수 있도록 준비해 두고 싶을 것입니다.

클래스 문서에서 특정 항목을 빠르게 찾으려면, 왼쪽 창의 Index 탭을 클릭하십시오. Look For(찾을 대상) 필드에 찾고자 하는 것을 입력합니다. 예를 들어 "Timer class"라고 입력합니다. 목록에서 "about Timer class"를 선택합니다. 오른쪽 아래에 세 개의 `Timer` 클래스가 괄호 안의 네임스페이스와 함께 표시됩니다. 원하는 것을 선택하면 그 클래스 문서의 첫 페이지가 나타납니다. 그런 다음 도구 모음에서 Sync With Table Of Contents 버튼을 클릭하면 Contents 보기로 되돌아가 해당 클래스를 계속 탐색할 수 있습니다. (.NET Framework 1.1 SDK에서는 작동 방식이 조금 다릅니다. 색인 결과를 위한 별도의 창이 없고, 세 개의 `Timer` 클래스가 색인에 각각 따로 나열됩니다.)

.NET Framework의 모든 클래스 문서를 제공하는 것 외에도, .NET Framework 문서의 또 다른 중요한 역할은 **겸손함을 가르치는 것**입니다. 여러분은 결코, 절대로, .NET 클래스 라이브러리 전체에 대해 그 어떤 종류의 친숙함에도 가까이 다가가지 못할 것입니다. (하지만 언제든 시도해 볼 수는 있습니다.)

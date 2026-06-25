# 1장. 이 책을 쓴 이유 (Why This Book?)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 1장 한국어 번역

어떤 책에는 "0장(Chapter Zero)"이 있습니다. 0장이란 독자가 1장을 읽기 전에 먼저 알아 두어야 할 내용을 담은 장입니다. 0장은 독자가 예전에는 알고 있었지만 지금은 잊어버린 주제를 다시 복습하는 과정일 수도 있고, 혹은 책의 나머지 부분을 읽기 위한 사전 지식을 간략하고 빠르게 요약한 것일 수도 있습니다.

이 책은 원래 제 책 *Applications = Code + Markup: A Guide to the Microsoft Windows Presentation Foundation* (Microsoft Press, 2006)의 0장으로 시작되었습니다. 그 책은 Microsoft .NET 3.0과 Microsoft Windows Vista의 일부인 새로운 Windows 클라이언트 프로그래밍 플랫폼을 다룹니다.

저는 *Applications = Code + Markup* 이 거의 전적으로 Windows Presentation Foundation에만 집중하기를 바랐습니다. 일반적인 .NET 프로그래밍과 C#의 기초를 다루지 않더라도 다룰 내용이 충분하다는 것을 알고 있었습니다. 하지만 제 독자들이 .NET을 얼마나 알고 있을지 확신할 수 없었습니다. 그래서 처음으로 .NET을 접하는 C 및 C++ 프로그래머들을 위해 .NET과 C#의 모든 기초를 요약하는 0장을 쓰기 시작했습니다.

그런데 이 0장이 매우 길어질 것이 곧 분명해졌습니다. 문득 이 내용을 따로 떼어내어 한 권의 책으로 만들 수 있겠다는 생각이 들었습니다. 그래서 실제로 그렇게 했고, 그것이 바로 이 책입니다. 여러분이 지금 손에 들고 있는(혹은 화면으로 읽고 있는) 이 책은 C#에 대한 입문서이자, 모든 .NET 프로그래밍에서 일반적으로 마주치게 되는 .NET 주제들을 다룬 책입니다.

C#은 C와 (어느 정도는) C++ 및 Java의 문법을 기반으로 한 현대적이고 형식 안전(type-safe)하며 객체 지향적인 프로그래밍 언어입니다. 여러분이 숙련된 C++ 프로그래머라 하더라도 몇 가지 놀라운 점을 발견하게 될 수 있습니다. 예를 들어 클래스(class)와 구조체(struct)의 차이를 안다고 생각할 수 있지만, C#에서 클래스와 구조체의 차이는 C++의 그것과는 완전히 다릅니다. (그 차이는 사실 C++의 가장 형편없는 기능 중 하나이자, C#의 가장 심오한 기능 중 하나입니다.) 그런 이유 등으로, 이 책에서는 객체 지향 프로그래밍 개념을 마치 여러분이 그것을 처음 배우는 것처럼 접근합니다.

다만, 여러분이 C 계열 언어로 어느 정도 프로그래밍 경험이 있다고 가정합니다. 만약 C#을 첫 번째 프로그래밍 언어로 배우는 중이라면, 제 책 *Programming in the Key of C#: A Primer for Aspiring Programmers* (Microsoft Press, 2003)처럼 더 천천히, 더 친절하게 설명하는 입문서가 더 나을 수 있습니다.

*.NET Book Zero*의 내용에 대한 저작권은 저에게 있지만, 이 책은 자유롭게 배포할 수 있습니다. 누구에게나 줄 수 있고, 복사할 수 있으며, 인쇄해서 나눠 줄 수도 있습니다. 다만 책으로 돈을 받을 수는 없고, 내용을 수정할 수도 없으며, 제 허락 없이 이 책의 어떤 부분도 다른 저작물에 사용할 수 없습니다.

여러분의 웹 사이트에서 이 책을 참조하고 싶다면, 이 책이 게시된 제 웹 사이트 페이지로 링크를 거는 방식으로 해 주시기를 부탁드립니다. 그 페이지는 다음과 같습니다:

http://www.charlespetzold.com/dotnet

이 페이지에서 사람들은 책의 최신 버전을 찾을 수 있고, 이어지는 본문에서 제가 보여 주는 소스 코드를 내려받을 수 있습니다.

이 책이 마음에 드신다면, 제가 쓴 다른 책들도 읽어 보고 싶으실지 모릅니다. 제 웹 사이트 www.charlespetzold.com 에 오셔서 살펴보세요. 안타깝게도 이 다른 책들은 무료가 아닙니다. 돈을 내셔야 합니다. 하지만 여러분이 지불하는 책값의 일부를 제가 받는다는 사실을 알면 기쁘실 것입니다. 그 돈은 제가 집세를 내고 생계를 유지하는 데 도움이 되며, 앞으로 더 많은 책을 쓸 수 있게 해 줍니다.

이 책을 쓰면서 저는 C#과 .NET Framework에 관해 예전에 썼던 글들을 일부 활용했습니다. 앞부분의 일부 장들은 *Programming Microsoft Windows with C#* (Microsoft Press, 2001)의 1장을 개정한 것인데, 그 책은 Windows Forms 프로그래밍에 대한 입문서입니다. 뒷부분의 일부 장들은 그 책의 부록에서 가져온 것입니다. C#의 객체 지향 프로그래밍 측면을 다룬 장들은 제 책 *Programming in the Key of C#*에서 가져왔습니다.

.NET 프로그래머로서 여러분은 아마도 .NET의 특정 분야를 전문적으로 다루게 될 것이고, 그 주제에 관한 책을 몇 권 사게 될 것입니다. 하지만 모든 C# 및 .NET 프로그래머가 반드시 갖추어야 할 두 권의 필수 도서가 있습니다.

첫 번째 필수 도서는 Anders Hejlsberg, Scott Wiltamuth, Peter Golde가 쓴 *The C# Programming Language* (2판, Addison-Wesley, 2006)입니다. 이 책은 C# 언어의 공식 기술 명세서입니다. 언어를 배우기 위한 튜토리얼은 결코 아니지만, C# 프로그래밍에 능숙해진 뒤에 읽기에 훌륭한 책입니다. *The C# Programming Language*의 다운로드 가능한 버전은 *C# Language Specification*이라는 제목으로 다음 웹 페이지에서 제공됩니다:

http://msdn2.microsoft.com/en-us/vcsharp/aa336809.aspx

온라인 제목인 *C# Language Specification*이 사실 책 제목인 *The C# Programming Language*보다 더 정확하기 때문에, 가끔 장과 절 번호로 이 책을 참조할 때는 책 제목이 아니라 이 온라인 제목을 사용하겠습니다.

두 번째 필수 .NET 도서는 Jeffrey Richter의 *CLR via C#* (Microsoft Press, 2006)인데, 이는 사실 *Applied Microsoft .NET Framework Programming*의 2판입니다. .NET 프로그래밍에는 미묘하고 흥미로운 측면이 많은데, Richter의 책은 제가 이어지는 본문에서 다루는 것보다 훨씬 더 깊이 있게 그것들을 탐구합니다.

*.NET Book Zero*와 제 다른 책들에서, 저는 Microsoft Visual Studio보다는 C# 언어와 .NET Framework 클래스 라이브러리에 더 초점을 맞추는 경향이 있습니다. 여러분도 잘 알겠지만, Visual Studio는 .NET 애플리케이션을 만드는 주요 프로그래밍 환경입니다. C#과 .NET 학습을 보완하기 위해 Visual Studio에 특화된 책을 따로 보고 싶을 수도 있습니다.

이 책은 C#과 .NET의 기초를 가르치는 것이 목적이기 때문에, 이어지는 본문에서 제가 보여 주는 코드의 상당수는 문자 모드(character-mode) 프로그래밍 인터페이스를 사용하는 전통적인(그리고 대체로 한물간) 명령줄(command line)을 대상으로 합니다. 여러분이 결국에는 그래픽 환경을 위한 코딩을 하게 될 것이고, 문자 모드 프로그래밍을 배우는 것이 완전히 시간 낭비라고 생각할 수도 있다는 점을 저도 잘 알고 있습니다. 하지만 그렇지 않습니다. 여기서 배우는 문자 서식(character-formatting) 기법은 그래픽 프로그래밍에도 그대로 적용됩니다.

이 책은 튜토리얼 형식으로 쓰여 있으며, 이는 순서대로 읽도록 의도되었다는 뜻입니다. 독자가 책에서 마주치는 프로그램을 직접 타이핑해 보고, 실행해 보고, 이리저리 실험해 볼 것을 권장합니다.

&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;\*

이 책의 버전 1.0은 2006년 12월 4일 www.charlespetzold.com/dotnet 에 게시되었습니다.

버전 1.1은 2007년 1월 1일에 게시되었습니다. 여기에는 Larry Danielle, Paul Dougherty, Paul Duggan, David Evans, Thorsten Franz, Konstantin Korobkov, Tyson Maxwell, Ryan McFarren, Larry Smith 님이 보고해 준 여러 사소한 수정 사항이 반영되었습니다.

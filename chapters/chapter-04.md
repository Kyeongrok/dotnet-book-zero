# 4장. 편집, 컴파일, 실행, 디스어셈블 (Edit, Compile, Run, Disassemble)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 4장 한국어 번역
>
> **옮긴이 참고:** 이 장의 명령줄 도구(`csc`, `ildasm`, `msbuild`)와 Visual Studio 2005 설명은 집필 당시(2006~2007년) 기준입니다. 오늘날에는 `dotnet` CLI(`dotnet new console`, `dotnet build`, `dotnet run`)와 최신 Visual Studio / VS Code를 사용하지만, C# 컴파일러(`csc`)와 IL 디스어셈블러(`ildasm`)의 개념은 그대로 유효합니다. 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 04`)를 그대로 옮겼습니다.

C# 코드를 담은 파일은 일반적으로 "C Sharp(씨 샵)"을 뜻하는 `.cs` 라는 파일 확장자를 가집니다. 다음은 간단한 예제입니다(맨 위에 굵게 표시된 파일 이름은 프로그램의 일부가 아닙니다):

**FirstProgram.cs**

```csharp
//---------------------------------------------
// FirstProgram.cs (c) 2006 by Charles Petzold
//---------------------------------------------

class FirstProgram
{
    public static void Main() 
    { 
        System.Console.WriteLine("Hello, Microsoft .NET Framework!"); 
    }
}
```

먼저 이 프로그램을 만들고, 컴파일하고, 실행해 본 다음, 그 구조와 내용을 설명하겠습니다.

여러분은 결국 .NET 프로그램을 개발하는 데 Microsoft Visual Studio를 사용하게 될 가능성이 높지만, 그것만이 유일한 선택지는 아닙니다. 실제로 여러분은 MS-DOS 명령줄(command line)에서 .NET 프로그램을 편집하고, 컴파일하고, 실행할 수 있습니다. 여러 면에서, 명령줄에서 C# 프로그램을 컴파일하는 것은 20년 전 명령줄에서 C 프로그램을 컴파일했을 법한 방식과 상당히 비슷합니다.

Windows 같은 현대적인 그래픽 환경에서 MS-DOS 명령줄로 .NET 프로그램을 컴파일하는 것은 이상하고 별난 관행처럼 보일 수 있지만, 저는 초보 .NET 프로그래머가 적어도 한 번은 그것을 시도해 보는 것이 중요하다고 생각합니다. 적어도, 앞으로 작성할 모든 .NET 프로그램을 컴파일하는 데 Visual Studio의 강력한 자원이 필요하다는 생각만큼은 깨끗이 사라질 것입니다.

(이 장의 일부 정보는 .NET 1.1 SDK에는 적용되지 않습니다. 만약 그것을 사용하고 있다면, 명령줄, IL 디스어셈블러, IL 어셈블러에 대한 정보를 얻기 위해 Windows 시작 메뉴의 Microsoft .NET Framework SDK v1.1 항목에서 Tools 항목을 선택하면 됩니다.)

Visual Studio 2005와 .NET 2.0 및 3.0 SDK는 모두 명령줄 창을 실행하기 위한 항목을 Windows 시작 메뉴에 만듭니다. 여러분이 사용해야 할 것이 바로 이것입니다. 일반적인 Windows 명령 프롬프트(Command Prompt) 창은 MS-DOS가 C# 컴파일러를 찾을 수 있도록 하는 적절한 환경 변수가 설정되어 있지 않기 때문에 컴파일에 사용하기가 더 어렵습니다.

이런 명령줄 창 중 하나를 실행하면, 프로그램을 저장하고 싶은 특정 디렉터리로 이동할 수 있습니다. 명령줄에서 다음을 입력하면

```
notepad
```

Windows 메모장이 실행됩니다. 또는 다음과 같이 Windows 메모장에 파일 이름을 인수로 입력할 수도 있습니다:

```
notepad firstprogram.cs
```

그러면 메모장은 그 파일을 생성할지 묻습니다.

메모장에서 위에 보인 프로그램을 입력합니다. C#은 대소문자를 구분하는(case-sensitive) 언어입니다. `class`, `public`, `static`, `void`라는 단어는 전부 소문자로 입력해야 합니다. `Main`, `System`, `Console`이라는 단어는 첫 글자만 대문자로 하고 나머지는 소문자로 입력해야 합니다. `WriteLine`은 첫 글자가 대문자이고 중간에도 대문자가 들어간다는 점을 확인하십시오. `FirstProgram`은 원하는 대로 입력해도 되고(또는 다른 이름을 써도 됩니다), 다만 이름 중간에 공백을 넣지 말고 숫자로 시작하지 마십시오. 이중 슬래시(`//`)로 시작하는 줄은 포함하지 않아도 됩니다.

메모장에서 파일을 `firstprogram.cs`라는 이름으로(또는 원한다면 다른 이름으로) 저장합니다. (이 시점에서 메모장을 종료할 필요는 없지만, 파일은 저장해야 합니다.) 그런 다음 명령줄에서 C# 컴파일러를 실행하는데, 이것은 `csc.exe`라는 이름의 프로그램입니다:

```
csc firstprogram.cs
```

C# 컴파일러는 여러분의 소스 코드를 읽고 (모든 것이 정상이라면) `firstprogram.exe`라는 이름의 파일을 만들어 내며, 이것을 다음과 같이 실행할 수 있습니다:

```
firstprogram
```

프로그램은 텍스트 인사말을 표시한 다음 종료됩니다.

2장에서 .NET 실행 파일이 실제로는 공통 중간 언어(CIL) 코드를 담고 있다고 말씀드렸습니다. .NET SDK에는 IL 디스어셈블러(`ildasm.exe`)라는 도구가 들어 있는데, 이것은 .NET 실행 파일을 디스어셈블하여 CIL 문(statement)을 보여 줍니다. Windows 시작 메뉴에서 SDK 그룹을 찾은 다음, IL Disassembler라는 이름의 도구를 실행하십시오. 또는 그냥 명령줄에서 다음을 입력하면 됩니다:

```
ildasm
```

File Open 대화 상자에서 지금까지 사용해 온 디렉터리로 이동하여 `FirstProgram.exe`를 불러옵니다. `FirstProgram` 클래스를 열고 `Main`을 더블 클릭합니다. 그것이 CIL로 표현된 여러분의 프로그램입니다. `ldstr` 명령은 텍스트 문자열을 스택에 적재하고, 그다음 `call` 명령이 `System.Console.WriteLine`을 호출하여(다만 C++을 더 연상시키는 문법으로) 문자열을 표시합니다. 프로그램을 실행하면, .NET 공통 언어 런타임(CLR)이 CIL을 여러분의 특정 프로세서에 맞는 기계어로 컴파일합니다.

CIL을 배우는 것에 흥미가 있다면, 여기에서 더 많은 것을 알 수 있습니다:

http://www.ecma-international.org/publications/standards/Ecma-335.htm

.NET SDK에는 `ilasm.exe`라는 이름의 CIL용 어셈블러 프로그램이 들어 있습니다. CIL로 직접 작성된 프로그램도 C#으로 작성된 프로그램과 똑같이 관리되고(managed) 똑같이 이식 가능합니다(portable).

물론, 대부분의 .NET 프로그래머는 CIL을 전혀 모르며, 실제로 CIL로 코딩할 수 있을 만큼 충분히 아는 사람은 더욱 적습니다. 하지만 C# 컴파일러가 만들어 내는 CIL을 살펴보는 것은 때때로 유익하고 깨우침을 줄 수 있으며, 이 책에서도 가끔 그것에 주의를 환기시키겠습니다.

이제 명령줄 프로그래밍에서 정반대 극단으로 건너뛰어, Visual Studio 2005 또는 Visual C# 2005 Express Edition을 실행해 봅시다.

메뉴에서 File을 선택한 다음 New와 Project를 선택합니다. Visual Studio에서는 먼저 왼쪽에서 Visual C#과 Windows를 선택합니다. 어느 에디션에서든 오른쪽에서 Empty Project를 선택합니다. 프로젝트에 이름을 지정합니다(예를 들어 FirstProgram). Visual Studio에서는 프로젝트의 디렉터리 위치를 선택하고 Create Directory For Solution 체크박스를 해제해야 합니다. Visual C# Express Edition에서는 프로젝트를 저장할 때 디렉터리를 선택합니다.

오른쪽의 Solution Explorer에서 FirstProgram 프로젝트를 마우스 오른쪽 버튼으로 클릭하고 Add와 New Item을 선택합니다. (또는 Project 메뉴에서 Add New Item을 선택합니다.) Code File을 선택하고 파일 이름을 `FirstProgram.cs`로 지정합니다.

이제 위에 보인 프로그램을 입력합니다. 입력하다 보면 Visual Studio가 여러분에게 필요한 것을 미리 예측하려 한다는 것을 알게 됩니다. 예를 들어 `System`과 마침표를 입력하면 그 네임스페이스에 있는 형식들의 목록을 보여 주고, `Console`과 마침표를 입력하면 `Console` 클래스의 멤버 목록을 보여 줍니다. 이것이 Visual Studio의 인텔리센스(Intellisense)인데, 여러분은 이것에 중독될 수도 있고, 그러고 나서 너무 의존하는 자신을 미워하게 될지도 모릅니다.

Debug 메뉴에서 Start Without Debugging을 선택하거나 Ctrl-F5를 눌러 프로그램을 컴파일하고 실행할 수 있습니다. 프로그램이 컴파일되어 명령줄 창에서 실행됩니다.

여기서 여러분이 한 일은 FirstProgram이라는 이름의 Visual Studio 프로젝트를 만든 것이며, 이 프로젝트는 FirstProgram 디렉터리를 차지합니다. 프로젝트는 일반적으로 하나의 실행 파일 또는 하나의 동적 링크 라이브러리(DLL)를 만들어 냅니다. (Visual Studio에서는 여러 개의 관련된 프로젝트를 솔루션(solution)으로 묶을 수도 있습니다.) 프로젝트는 하나 이상의 C# 소스 코드 파일을 담을 수 있습니다. 가장 단순한 경우, 프로젝트는 하나의 C# 파일을 담으며, 편의상 그 C# 파일에는 일반적으로 프로젝트와 같은 이름에 `.cs` 확장자를 붙인 이름을 줍니다.

다시 명령줄이나 Windows 탐색기로 돌아가 보면, Visual Studio가 FirstProgram 디렉터리에 `FirstProgram.csproj`라는 이름의 프로젝트 파일을 만들었음을 볼 수 있습니다. 이것은 `.cs` 파일을 참조하고, Visual Studio가 프로젝트를 유지·관리하고 컴파일하는 데 필요한 다른 모든 정보를 담고 있는 XML 파일입니다.

컴파일하는 동안, Visual Studio는 또한 FirstProgram의 `obj`라는 하위 디렉터리에 몇 가지 중간 파일을 만들었습니다. 실행 파일은 `bin` 아래의 `Release` 또는 `Debug`라는 하위 디렉터리(Visual Studio에서 선택한 구성에 따라)에 있습니다.

.NET 3.0을 실행 중이라면, 다시 명령줄로 돌아갑니다. `FirstProgram.csproj` 파일이 현재 디렉터리에 있는지 확인하고 다음을 실행합니다:

```
msbuild firstprogram.csproj
```

MSBuild 프로그램은 프로젝트를 컴파일하고 (기본적으로) 실행 파일을 `bin\Debug` 디렉터리에 넣습니다.

MSBuild 프로그램은 .NET 3.0에서 필요해졌는데, 부분적으로는 Windows Presentation Foundation 프로그램이 C# 파일과 XAML(Extensible Application Markup Language) 파일 양쪽으로부터 빌드될 수 있기 때문입니다. MSBuild 프로그램은 C# 컴파일러와 다른 도구들을 호출하여 전체 실행 파일을 조립합니다. 원한다면 여러분이 직접 `.csproj` 프로젝트 파일을 작성할 수도 있습니다.

명령 프롬프트와 Visual Studio라는 양극단 사이에는, 제가 직접 만든 KeyOfCSharp.exe 같은 다른 .NET 프로그래밍 도구들도 있는데, 여기에서 다운로드할 수 있습니다:

http://www.charlespetzold.com/keycs

이 책에 나오는 예제 프로그램들을 직접 입력하지 않고 실행해 보고 싶다면, 이 책을 받은 바로 그 페이지에서 모든 소스 코드를 다운로드할 수 있습니다:

http://www.charlespetzold.com/dotnet

하지만 코드를 직접 입력해 보는 편이 여러분의 두뇌와 손가락을 C# 코드에 더 잘 익숙해지게 할 것입니다.

프로그램 목록을 다시 살펴봅시다:

**FirstProgram.cs**

```csharp
//---------------------------------------------
// FirstProgram.cs (c) 2006 by Charles Petzold
//---------------------------------------------

class FirstProgram
{
    public static void Main() 
    { 
        System.Console.WriteLine("Hello, Microsoft .NET Framework!"); 
    }
}
```

맨 위에는 익숙한 이중 슬래시로 시작하는 한 줄짜리 주석(single-line comment)이 몇 개 있습니다. C#은 `/*`와 `*/`로 구분되는 여러 줄짜리(multi-line) 또는 줄의 일부(partial-line) 주석도 지원합니다.

C# 프로그램의 모든 코드는 클래스(class) 또는 구조체(structure) 안에 있어야 합니다. 이 특정 프로그램은 `FirstProgram`이라는 이름의 클래스(`class` 키워드로 표시됨)를 정의합니다:

```csharp
class FirstProgram
{
    // 클래스의 내용
}
```

중괄호(`{ }`)는 클래스의 내용을 구분합니다. `struct` 키워드를 사용하여 그 클래스를 구조체로 바꿀 수 있습니다:

```csharp
struct FirstProgram
{
    // 구조체의 내용
}
```

프로그램은 똑같이 컴파일되고 똑같이 실행됩니다.

클래스나 구조체를 `public` 키워드로 정의하는 것이 흔합니다:

```csharp
public class FirstProgram
{
    // 클래스의 내용
}
```

하지만 클래스에 `public` 키워드를 사용하는 것은 프로그램 코드에서 일반적으로 필수는 아닙니다. (필수인 경우도 일부 있습니다.) 클래스에 적용된 `public` 키워드는 일반적으로 동적 링크 라이브러리(DLL)에 기여하는 코드에서 훨씬 더 많이 발견됩니다.

Visual Studio에서 이 프로젝트를 만들 때, 저는 C# 파일 이름과 같은 프로젝트 이름을 사용했고, 그것은 다시 그 파일에 정의된 클래스 이름과 같습니다. 이런 이름들이 일치해야 한다는 요건은 전혀 없습니다. 사실, C# 파일은 여러 개의 클래스 정의를 담을 수 있고, 그중 어느 것도 파일 이름과 일치하지 않아도 됩니다. 클래스는 또한 여러 파일로 나뉠 수 있으며, 그 파일들의 이름 중 어느 것도 클래스 이름과 일치할 필요가 없습니다. 이 이름들 중 어느 것도 프로젝트 이름과 같을 필요가 없습니다.

다만 혼동을 피하기 위해, 저는 보통 제 C# 소스 코드 파일을 단 하나의 클래스 또는 구조체로 제한하고, 그 클래스나 구조체 이름과 일치하는 파일 이름을 사용하는 것을 선호합니다. (하지만 이 책에서는 가끔 이 규칙을 어깁니다.)

`FirstProgram` 클래스(또는 구조체) 안에는 `Main`이라는 이름의 메서드가 하나 있습니다. C# 프로그램의 진입점(entry point)은 항상 `Main`이라는 이름의 메서드이며, 첫 글자는 반드시 대문자여야 합니다. C#은 대소문자를 구분하는 언어입니다.

`Main` 메서드는 `public`과 `static` 키워드로 정의됩니다:

```csharp
public static void Main()
{
    // 메서드의 내용
}
```

`public` 키워드는 이 메서드가 정의된 클래스 외부에서 보인다는 것을 나타냅니다. `public` 키워드는 사실 `Main` 메서드에 필수는 아니며, 그것 없이도 프로그램은 잘 컴파일되고 실행됩니다. 저는 `Main`에 `public`을 쓸 때도 있고 안 쓸 때도 있습니다. 알 수 없는 일이죠.

`static` 키워드는 이 메서드가 그 클래스의 인스턴스(instance)가 아니라 클래스 자체와 연결되어 있다는 것을 뜻합니다. 클래스는 기본적으로 아이스크림 디스펜서(ice cream dispenser)이고, 클래스의 인스턴스는 선디(sundae, 아이스크림 디저트)입니다. 안타깝게도 이 간단한 프로그램은 어떤 선디도 만들지 않습니다. 그런데 `instance`라는 키워드는 없는데, 왜냐하면 정적(static) 메서드는 일반적으로 규칙이라기보다는 예외이기 때문입니다. 세상에는 아이스크림 디스펜서보다 선디가 훨씬 더 많고, 일반적으로 선디가 더 흥미롭습니다.

이 특정 `Main` 메서드는 매개변수(parameter)가 없으며 — `Main` 뒤의 빈 괄호로 표시됩니다 — 호출자(caller)에게 아무것도 반환하지 않는데, 이는 `void` 키워드로 표시됩니다. (`Main`을 텍스트 문자열의 배열인 매개변수를 갖도록 정의할 수도 있는데, 이 배열에는 프로그램의 명령줄 인수가 설정됩니다. `Main`은 또한 종료 코드로서 정수를 반환할 수도 있습니다. 자세한 내용은 C# Language Specification §3.1을 참고하십시오.)

메서드의 본문(body)은 중괄호로 구분됩니다. 이 `Main` 메서드의 본문 전체는 다음 문(statement)입니다:

```csharp
System.Console.WriteLine("Hello, Microsoft .NET Framework!");
```

C와 C++에서처럼, C#의 문은 세미콜론(`;`)으로 끝납니다. 이 문은 메서드 호출입니다. 인수는 큰따옴표로 둘러싸인 문자열 리터럴(string literal)입니다. C#에서 문자열 리터럴은 한 줄로 제한됩니다. 다시 말해, 문자열을 구분하는 두 개의 따옴표는 같은 줄에 나타나야 합니다. (긴 문자열을 여러 줄로 나눠야 한다면, 다음 장에서 보여 드리듯이 더하기 연산자(`+`)를 사용하여 여러 문자열 리터럴을 연결할 수 있습니다.)

문자열 리터럴은 한 줄에 나타나야 하지만, 그 외에는 C#을 자유롭게 서식화할 수 있습니다. 다음과 같이 써도 됩니다:

```csharp
class  
    FirstProgram
                {
public  
             static  
     void  
                Main
        (
                       )
    {
  System
                   .
         Console
      .
          WriteLine
                   (
  "Hello, Microsoft .NET Framework!"
              )
               ;
        }
              }
```

이렇게 써도 됩니다:

```csharp
class FirstProgram{public static void Main(
){System.Console.WriteLine("Hello, Microsoft .NET Framework!");}}
```

하지만 이렇게 코딩하면 아무도 여러분의 친구가 되어 주지 않을 것입니다.

`FirstProgram`은 `System.Console.WriteLine`이라는 이름의 메서드를 호출하는 것 외에는 별로 하는 일이 없습니다. 그것은 정규화된 메서드 이름(fully-qualified method name)입니다. 로맨스 소설가들처럼, .NET Framework의 메서드들은 일반적으로 세 개의 이름을 가집니다:

- `System`은 네임스페이스입니다.
- `Console`은 그 네임스페이스에 있는 클래스입니다.
- `WriteLine`은 그 클래스에 있는 메서드입니다.

.NET 클래스 문서를 보면 `Console` 클래스에는 실제로 `WriteLine`이라는 이름의 메서드가 많이 있음을 알 수 있습니다. 이렇게 여러 버전이 있는 `WriteLine` 메서드를 오버로드(overload)라고 합니다. 이 특정 프로그램에서 제가 사용하는 것은 다음과 같이 정의되어 있습니다(문서에 있는 줄 바꿈은 제거함):

```csharp
public static void WriteLine(string value)
```

또 그 `static` 키워드가 나오는데, 여기서 그것이 뜻하는 바는 `WriteLine`이 `Console` 클래스의 인스턴스가 아니라 `Console` 클래스 자체와 연결된 메서드라는 것입니다. `static` 키워드는 그 메서드가 정의된 클래스의 이름을 마침표로 구분하여 앞에 붙여서 참조해야 한다는 것을 뜻합니다. 그 클래스는 다시 그것이 정의된 네임스페이스의 이름을 역시 마침표로 구분하여 앞에 붙입니다.

`System.Console.WriteLine`의 코드, 즉 실제로 텍스트를 콘솔에 표시하는 코드는 어디에 있을까요? `Console` 클래스 문서의 첫 페이지를 보면 맨 위 근처에서 다음과 같은 내용을 볼 수 있습니다:

```
Assembly: mscorlib (in mscorlib.dll)
```

이것은 `Console` 클래스의 코드가 `mscorlib`라는 이름의 어셈블리(assembly)에 있음을 나타냅니다. 어셈블리는 여러 파일로 구성될 수 있지만, 이 경우에는 단 하나의 파일이며, 그것은 동적 링크 라이브러리인 `mscorlib.dll`입니다. `mscorlib.dll` 파일은 .NET에서 매우 중요합니다. 이 파일 이름은 한때 "Microsoft Common Object Runtime Library"를 의미했지만, 지금은 "Multilanguage Standard Common Object Runtime Library"를 의미합니다. 이것은 .NET에서 클래스 라이브러리의 주요 DLL이며, 모든 기본 .NET 클래스와 구조체를 담고 있습니다.

여러분도 알다시피, C나 C++ 프로그램을 컴파일할 때는 일반적으로 맨 위에 헤더 파일(header file)을 참조하는 `#include` 지시문(directive)이 필요합니다. include 파일은 컴파일러에게 함수 프로토타입(function prototype)을 제공합니다.

C# 컴파일러는 헤더 파일이 필요하지 않습니다. 컴파일하는 동안, C# 컴파일러는 `mscorlib.dll` 파일에 직접 접근하여 그 파일의 메타데이터(metadata)로부터 그 안에 정의된 모든 클래스와 다른 형식들에 관한 정보를 얻습니다. C# 컴파일러는 `mscorlib.dll`이 실제로 `System`이라는 네임스페이스에 `Console`이라는 이름의 클래스를 담고 있고, 그 클래스에 `string` 형식의 인수 하나를 받는 `WriteLine`이라는 메서드가 있음을 확인할 수 있습니다. C# 컴파일러는 그 `WriteLine` 호출이 유효한지 판단할 수 있고, 실행 파일 안에 `mscorlib` 어셈블리에 대한 참조를 설정합니다.

인텔리센스 또한 `mscorlib.dll`을 참조하고 그 DLL로부터 네임스페이스, 형식, 멤버에 관한 정보를 얻는 방식으로 작동합니다.

여러분도 아마 알겠지만, C나 C++ 프로그램을 컴파일하는 것은 실행 파일을 만드는 첫 번째 단계일 뿐입니다. 그다음에는 (명시적으로든 암묵적으로든) 라이브러리 파일에 접근하는 링커(linker)를 실행해야 합니다. 전통적으로, 표준 런타임 라이브러리의 코드는 실행 파일 안에 바로 삽입됩니다. DLL의 코드의 경우에는 참조만 삽입됩니다.

C# 컴파일러는 라이브러리 파일을 필요로 하지 않습니다. 컴파일러가 이미 실제 DLL에 접근하고 있기 때문에, 그 DLL에 대한 참조를 실행 파일 안에 삽입할 수 있습니다. 프로그램이 실행되는 시점에, CLR이 그 프로그램을 `mscorlib.dll`의 실제 메서드 호출과 연결(link)합니다.

많은 기본 클래스와 구조체가 `mscorlib.dll`에 포함되어 있습니다. 명령줄을 넘어서면, 다른 DLL에 저장된 클래스들을 만나기 시작할 것입니다. 예를 들어 `System.Windows.Forms` 네임스페이스의 클래스들은 `system.windows.forms` 어셈블리, 즉 `system.windows.forms.dll`이라는 DLL에 저장되어 있습니다.

C# 컴파일러는 기본적으로 `mscorlib.dll`에 접근하지만, 다른 DLL의 경우에는 그 클래스들이 어느 어셈블리에 있는지 컴파일러에게 알려 줘야 합니다. 이것을 참조(reference)라고 합니다. Visual Studio에서는 Solution Explorer의 프로젝트 이름 아래에 있는 References를 마우스 오른쪽 버튼으로 클릭하고 Add Reference를 선택합니다. 또는 Project 메뉴에서 Add Reference를 선택합니다. (명령줄 컴파일러에서는 `/r` 컴파일러 스위치로 참조를 지정합니다.)

텍스트 한 줄을 표시하려고 `System.Console.WriteLine`을 입력하는 것이 큰 번거로움처럼 보일 수 있는데, 그래서 C# 언어는 입력량을 조금 줄여 주는 지시문을 지원합니다. 다음 프로그램은 앞에 보인 프로그램과 기능적으로 동등합니다:

**SecondProgram.cs**

```csharp
//----------------------------------------------
// SecondProgram.cs (c) 2006 by Charles Petzold
//----------------------------------------------
using System;

class SecondProgram
{
    public static void Main()
    {
        Console.WriteLine("Hello, Microsoft .NET Framework!");
    }
}
```

`Console.WriteLine` 호출 앞에 더 이상 `System` 네임스페이스가 붙지 않습니다. 이것은 맨 위 근처에 있는 `using` 키워드로 시작하는 줄 덕분에 가능해졌습니다. 이 줄은 지시문(directive)이라고 불리는데, 엄밀히 말하면 문(statement)이 아니기 때문입니다. 이 줄은 클래스 같은 어떤 형식 정의보다도 앞에 나타나야 합니다. `using` 지시문은 기본적으로 C# 컴파일러에게, `Console.WriteLine`이라는 이름의 정적 메서드를 찾을 수 없으면 앞에 `System`을 붙여 `System.Console.WriteLine`으로 만들어 그것을 찾아보라고 알려 줍니다.

물론 `using` 지시문이 프로그램의 크기를 딱히 줄이지는 않았지만, 만약 `WriteLine` 호출이 매우 많았다면 분명히 줄여 줬을 것입니다. 이제부터 모든 예제 프로그램에는 `System` 네임스페이스에 대한 `using` 지시문이 있고, 가끔 다른 네임스페이스에 대한 것도 있을 것입니다.

`using` 지시문은 헤더 파일과 같지 않고, 라이브러리 파일과도 같지 않습니다. 그것은 파일을 참조하지 않습니다. `using` 지시문은 네임스페이스만 가리킬 뿐이며, C# 프로그램에서 `using` 지시문을 갖는 것이 필수인 경우는 결코 없습니다.

`using` 지시문의 약간 다른 형태는 별칭(alias)을 정의하여 반복적인 입력을 더욱 줄여 줍니다.

**ThirdProgram.cs**

```csharp
//---------------------------------------------
// ThirdProgram.cs (c) 2006 by Charles Petzold
//---------------------------------------------
using C = System.Console;

class ThirdProgram
{
    public static void Main()
    {
        C.WriteLine("Hello, Microsoft .NET Framework!");
    }
}
```

이제 `System.Console` 클래스에 대한 어떤 참조든 대문자 `C` 하나로 줄일 수 있습니다. 여기서 얻을 수 있는 가장 간결한 형태에 가깝습니다. (그다음 단계는 `WriteLine`을 호출하는 짧은 이름의 메서드를 직접 정의하는 것이 될 것입니다.)

이 별칭 기능이 얼마나 제한적인지 경고해 둘 필요가 있습니다. `using` 지시문은 코드에 나오는 모든 대문자 `C`를 `System.Console`로 치환하지 않습니다. `using` 지시문에서 등호의 오른쪽은 네임스페이스나 형식이어야 하며, 이 특정 예제는 컴파일러가 `WriteLine` 메서드를 가진 `C`라는 이름의 클래스를 찾을 수 없을 때에만 작동합니다.

또한 C# 문화는 코드를 필요 이상으로 알아보기 어렵게 만드는 이런 기법의 사용을 권장하지 않는다는 점도 명심하십시오. 이 형태의 `using` 문은 주로 서로 다른 두 네임스페이스에서 같은 이름의 클래스를 참조해야 하는 상황을 위한 것입니다.

예를 들어, Bovary Enterprises와 Karenina Software로부터 DLL 형태의 유용한 클래스 라이브러리 두 개를 구입했다고 가정해 봅시다. 이 두 라이브러리 모두 `SuperString`이라는 이름의 클래스를 담고 있는데, 각 DLL에서 완전히 다르게 구현되어 있지만 두 버전 모두 여러분에게 유용합니다. 두 회사 모두 자기 클래스에 고유한 네임스페이스 이름을 정의했기 때문에, 두 `SuperString` 클래스를 모두 사용하는 것은 문제가 되지 않습니다.

Bovary의 사람들은 자신들의 `SuperString` 클래스를 `BovaryEnterprises.VeryUsefulLibrary`라는 이름의 네임스페이스에 넣었습니다. 그렇습니다, 네임스페이스에 마침표가 포함되어 있는데, 이는 통용되는 관행에 부합합니다. 회사 이름이 먼저 오고, 그다음에 제품 이름이 옵니다. Bovary에서 개발된 코드는 다음과 비슷한 모습이었습니다:

```csharp
namespace BoveryEnterprises.VeryUsefulLibrary
{
    public class SuperString
    {
        ...
    }
}
```

Karenina의 영리한 프로그래머들도 통용되는 명명 규칙을 사용하여 자신들의 `SuperString` 클래스를 `KareninaSoftware.HandyDandyLibrary` 네임스페이스에 넣었습니다.

그래서 여러분의 프로그램에서 이 두 DLL을 모두 사용할 때, 다음과 같이 정규화된 이름을 사용하여 두 `SuperString` 클래스 중 어느 것이든 참조할 수 있습니다:

```
BovaryEnterprises.VeryUsefulLibrary.SuperString
```

또는:

```
KareninaSoftware.HandyDandyLibrary.SuperString
```

그리고 바로 여기서 별칭 형태의 `using` 지시문이 등장합니다. 입력을 단순화하기 위해, 프로그램에 다음 두 `using` 지시문을 포함할 수 있습니다:

```csharp
using Emma = BovaryEnterprises.VeryUsefulLibrary;
using Anna = KareninaSoftware.HandyDandyLibrary;
```

이제 두 클래스를 다음과 같이 참조할 수 있습니다:

```
Emma.SuperString
```

그리고:

```
Anna.SuperString
```

DLL을 위한 코드를 작성하고 있고, 특히 이 DLL을 다른 사람들이 사용할 수 있게 할 생각이라면, 모든 것을 여러분의 회사와 제품을 식별하는 네임스페이스 안에 넣어야 합니다.

DLL이 아닌 프로그램 코드에서도 네임스페이스 정의를 사용할 수 있지만, 여기서는 그렇게 중요하지 않습니다. 제가 처음 쓴 몇 권의 .NET 프로그래밍 책에서는 프로그램에 네임스페이스를 전혀 사용하지 않았습니다. 최근에 쓴 Windows Presentation Foundation에 관한 책에서는, 제 이름 뒤에 프로젝트 이름을 붙인 네임스페이스를 프로그램 코드에 사용했습니다. 두 가지 이유로 그렇게 했습니다. 가장 중요하게는, C# 코드를 XAML과 통합할 때 프로그램 코드가 네임스페이스 안에 있는 것이 도움이 됩니다. 또한 한 프로젝트가 다른 프로젝트의 코드를 참조할 때(제 WPF 책에서처럼), 네임스페이스는 참조된 코드가 어디서 오는지 식별하는 데 도움이 됩니다.

다음 프로그램은 여러분 자신의 프로그램 코드를 네임스페이스 정의 안에 넣는 방법을 보여 줍니다.

**FourthProgram.cs**

```csharp
//----------------------------------------------
// FourthProgram.cs (c) 2006 by Charles Petzold
//----------------------------------------------
using System;

namespace Petzold.FourthProgram
{
    class FourthProgram
    {
        public static void Main()
        {
            Console.WriteLine("Hello, Microsoft .NET Framework!");
        }
    }
}
```

하지만 이 작은 책에서 네임스페이스 정의를 보게 되는 것은 이것이 마지막입니다.

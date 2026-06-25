# 5장. 문자열과 콘솔 (Strings and the Console)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 5장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 05`)를 그대로 옮겼습니다. 본문 중 짧은 코드 조각은 설명을 위한 것이며, 완전한 프로그램은 파일 이름과 함께 표시했습니다.

앞 장에서 `Console.WriteLine` 메서드에 전달된 인수는 다음과 같았습니다:

```csharp
"Hello, Microsoft .NET Framework"
```

이것을 문자열 리터럴(string literal)이라고 합니다. 이것은 큰따옴표로 구분된 여러 문자로 이루어져 있습니다. 이 문자들은 유니코드(Unicode)인데, 이는 각 문자가 16비트 숫자로 표현된다는 뜻입니다. (유니코드에 관한 더 많은 정보는 www.unicode.org 에서 찾을 수 있습니다.)

C와 C++에서처럼, 백슬래시(`\`) 문자는 이스케이프 문자(escape character)로 해석되며, 그 뒤에 오는 문자는 특별하게 취급됩니다. 이를 통해 그렇지 않으면 불가능한 문자들을 문자열에 포함시킬 수 있습니다. 다음 표는 지원되는 이스케이프 시퀀스와 그에 해당하는 유니코드 값을 16진수로 보여 줍니다.

| 이스케이프 시퀀스 | 결과 | 유니코드 인코딩 |
|---|---|---|
| `\0` | 널(Null) | 0x0000 |
| `\a` | 경고음(Alert, beep) | 0x0007 |
| `\b` | 백스페이스(Backspace) | 0x0008 |
| `\t` | 수평 탭(Horizontal tab) | 0x0009 |
| `\n` | 줄 바꿈(New line) | 0x000A |
| `\v` | 수직 탭(Vertical tab) | 0x000B |
| `\f` | 폼 피드(Form feed) | 0x000C |
| `\r` | 캐리지 리턴(Carriage return) | 0x000D |
| `\"` | 큰따옴표(Double quote) | 0x0022 |
| `\'` | 작은따옴표(Single quote) | 0x0027 |
| `\\` | 백슬래시(Backslash) | 0x005C |
| `ꯍ` 또는 `\xABCD` | 유니코드 문자 | 0xABCD |

문자열 안에서 작은따옴표 앞에 백슬래시를 붙여야 할 필요는 한 번도 느껴 본 적이 없습니다. (문자 리터럴(character literal)을 정의할 때는 그렇게 해야 하는데, 문자 리터럴은 작은따옴표로 구분되기 때문입니다.) 표의 마지막 항목은 임의의 유니코드 문자를 문자열에 포함시키는 방법을 나타냅니다. `ABCD` 문자는 임의의 4자리 16진수를 의미합니다. 예를 들어:

```csharp
"Hello, Microsoft\x00AE .NET Framework"
```

이제 "Microsoft"라는 단어 뒤에 변호사들을 만족시키기 위한 ® 기호가 붙습니다. 하지만 콘솔은 ASCII가 아닌 문자를 잘 지원하지 않으므로, 앞 장의 프로그램에서 실제로 이렇게 바꾼다면 아마 그냥 소문자 'r'로 표시될 것입니다.

정말, 정말, 정말로 프로그램이 ® 기호를 표시하는 것을 보고 싶다면, 콘솔을 포기하고 작은 Windows Forms 프로그램을 작성하면 됩니다. Windows Forms는 모든 버전의 .NET에서 지원되는 Windows 클라이언트 플랫폼입니다.

**TextWithUnicodeChar.cs**

```csharp
//----------------------------------------------------
// TextWithUnicodeChar.cs (c) 2006 by Charles Petzold
//----------------------------------------------------
using System.Windows.Forms;

class TextWithUnicodeChar
{
    public static void Main()
    {
        MessageBox.Show("Hello, Microsoft\x00AE .NET Framework");
    }
}
```

`Show`는 `MessageBox` 클래스의 정적 메서드이며, `MessageBox`는 `System.Windows.Forms` 네임스페이스에 있습니다. `using` 지시문이 없다면, 이 메서드를 끔찍한 정규화된 이름으로 호출해야 합니다:

```csharp
System.Windows.Forms.MessageBox.Show(
            "Hello, Microsoft\x00AE .NET Framework");
```

Windows Forms 클래스들은 `System.Windows.Forms` 어셈블리, 즉 `System.Windows.Forms.dll` 파일에 있습니다. 이 프로그램을 컴파일하려면 그 어셈블리에 대한 참조가 필요합니다. Visual Studio의 Solution Explorer에서 References를 마우스 오른쪽 버튼으로 클릭한 다음 Add Reference를 선택합니다. (또는 Project 메뉴에서 Add Reference를 선택합니다.) Add Reference 대화 상자에서 .NET 탭과 `System.Windows.Forms` 어셈블리를 선택합니다. 명령줄에서 컴파일할 때는 `/r` 스위치로 다른 어셈블리를 지정합니다.

`MessageBox.Show` 메서드는 OK 버튼이 있는 Windows 메시지 상자를 표시합니다. OK 버튼을 클릭하면 메시지 상자가 화면에서 사라지고, `MessageBox.Show`가 반환되며, 프로그램이 종료됩니다.

Windows Forms 프로그램은 ® 기호를 올바르게 표시하지만, 모든 글꼴이 모든 유니코드 문자를 지원하는 것은 아니라는 점을 명심하십시오.

변수 이름에도 유니코드 이스케이프 시퀀스를 사용할 수 있습니다. 자세한 내용은 C# Language Specification §2.4.1을 참고하십시오.

어떤 경우에는 문자열 리터럴을 여러 개의 백슬래시로 인코딩하고 싶을 수 있습니다. 이것은 디렉터리 경로에서 흔합니다:

```csharp
"\\Documents and Settings\\Charles\\Favorites"
```

대안으로, **축자 문자열 리터럴(verbatim string literal)** 이라고 하는 종류의 문자열 리터럴을 사용할 수 있습니다. 첫 번째 큰따옴표 앞에 `@` 기호를 붙입니다:

```csharp
@"\Documents and Settings\Charles\Favorites"
```

백슬래시는 더 이상 이스케이프 문자가 아니므로 각 구분자마다 백슬래시가 하나만 필요합니다. 일반적인 이스케이프 시퀀스는 어느 것도 허용되지 않습니다. 문자열에 큰따옴표를 포함시켜야 한다면, 큰따옴표를 연속으로 두 개 사용합니다.

```csharp
@"The symbol \ is called a ""backslash"""
```

축자 문자열은 한 줄에서 시작하여 다음 줄로 이어질 수 있는데, 다만 결과 문자열에는 캐리지 리턴과 라인 피드 문자가 포함됩니다.

C와 C++과 달리, C#은 문자열을 저장하기 위한 `string` 데이터 형식을 지원합니다. `Main` 같은 메서드 안에서 선언문(declaration statement)을 사용하여 `string` 형식의 변수를 선언할 수 있습니다:

```csharp
string str;
```

모든 변수는 사용되기 전에 선언되어야 합니다. 변수 이름은 일반적으로 문자나 밑줄(`_`)로 시작하며 숫자도 포함할 수 있지만, 변수 이름에 어떤 유니코드 문자가 허용되는지에 대한 규칙은 상당히 복잡합니다. (C# Language Specification §2.4.2 참고.) 물론 변수 이름이 반드시 `str`로 시작해야 하는 것은 아니지만, 저는 이것이 문자열 변수라는 것을 상기시켜 주기 때문에 그렇게 하는 것을 좋아합니다.

변수를 선언할 때 선택적으로 초기화할 수 있습니다:

```csharp
string str = "This is an initialized string";
```

또는 선언한 후에 대입문(assignment statement)으로 문자열의 값을 설정할 수 있습니다:

```csharp
string str;
str = "This is an assigned string";
```

선언문에서 문자열을 초기화하는 것과 선언문 바로 다음에 대입하는 것 사이에는 차이가 없습니다.

하나의 선언문에서 쉼표로 구분하여 여러 문자열 변수를 선언할 수 있습니다:

```csharp
string str1, str2, str3;
```

이 변수들의 전부 또는 일부를 초기화할 수 있습니다:

```csharp
string str1, str2 = "initialized", str3;
```

문자열 변수에 값이 대입되기 전까지 그것은 초기화되지 않은(uninitialized) 것으로 간주되며, C# 컴파일러는 그 변수의 사용을 허용하지 않습니다. 다음은 잘못된 문장 시퀀스입니다:

```csharp
string str;
Console.WriteLine(str);
```

C#은 "할당되지 않은 지역 변수 'str'의 사용(Use of unassigned local variable 'str')"에 대해 불평할 것입니다.

문자열 변수를 빈 문자열로 설정할 수 있습니다:

```csharp
string str = "";
```

또는 문자열 변수를 C# 키워드 `null`로 설정할 수 있습니다:

```csharp
string str = null;
```

어느 경우든 변수는 이제 초기화된 것으로 간주되지만, 두 가지 명확히 다른 방식입니다. 첫 번째 경우, `str` 변수는 우연히 문자가 하나도 없는 문자열을 참조합니다. 두 번째 경우, `str` 변수는 널 참조(null reference)를 갖는 것으로 간주되는데, 이는 그것이 아무것도 참조하지 않는다는 뜻입니다. 어느 경우든 `Console.WriteLine`은 그 문자열에 대해 아무것도 표시하지 않습니다.

다음은 `Main`에서 초기화된 문자열을 사용하는 완전한 프로그램입니다:

```csharp
class Program
{
    static void Main()
    {
        string strDisplay = "Hello, Microsoft .NET Framework";
        System.Console.WriteLine(strDisplay);
    }
}
```

문자열 변수는 사용되기 전에 선언되고 설정되어야 합니다. 이 코드는 좋지 않습니다:

```csharp
class Program
{
    static void Main()
    {
        System.Console.WriteLine(strDisplay);
        string strDisplay = "Hello, Microsoft .NET Framework";
    }
}
```

"현재 컨텍스트에 'strDisplay'라는 이름이 존재하지 않습니다(The name 'strDisplay' does not exist in the current context)"라는 컴파일러 오류 메시지가 나옵니다. 이 코드도 좋지 않습니다:

```csharp
class Program
{
    static void Main()
    {
        string strDisplay;
        System.Console.WriteLine(strDisplay);
        strDisplay = "Hello, Microsoft .NET Framework";
    }
}
```

변수가 선언되었지만 `WriteLine`이 호출되는 시점에는 초기화되지 않았습니다. 컴파일러 오류 메시지는 "할당되지 않은 지역 변수 'strDisplay'의 사용(Use of unassigned local variable 'strDisplay')"입니다.

`strDisplay` 변수는 메서드(이 경우 `Main`) 안에서 선언되었기 때문에 지역 변수(local variable)라고 하며, 이 변수는 그 메서드 안에서만 보입니다. `Main` 바깥이지만 클래스 안에서 변수를 선언할 수도 있습니다:

```csharp
class Program
{
    static string strDisplay = "Hello, Microsoft .NET Framework";

    static void Main()
    {
        System.Console.WriteLine(strDisplay);
    }
}
```

이제 `strDisplay` 변수는 필드(field)라고 하며, `Program` 클래스 안의 어떤 메서드에서든 잠재적으로 접근할 수 있습니다. `strDisplay`와 `Main` 모두 클래스의 멤버로 간주됩니다. `strDisplay`가 `static`으로 선언된 것에 주목하십시오. 이는 그것이 클래스의 인스턴스가 아니라 클래스 자체의 일부라는 뜻입니다. 프로그램은 클래스 이름을 앞에 붙여 `strDisplay`를 참조할 수 있습니다:

```csharp
System.Console.WriteLine(Program.strDisplay);
```

`strDisplay` 필드가 클래스 안의 어디에 선언되는지는 상관없습니다. 이것도 잘 작동합니다:

```csharp
class Program
{
    static void Main()
    {
        System.Console.WriteLine(strDisplay);
    }

    static string strDisplay = "Hello, Microsoft .NET Framework";
}
```

이것은 조금 이상해 보일 수 있습니다. 클래스 전체의 맥락에서 `strDisplay`가 사용된 후에 선언되었기 때문입니다. 하지만 그 규칙은 지역 변수에만 적용됩니다. `Main`과 `strDisplay` 모두 클래스의 멤버이며, 멤버의 순서는 보통 상관없습니다. (다만, 한 필드가 다른 필드의 값으로부터 설정되는 경우에는 순서가 중요합니다.)

필드를 선언하되 메서드 안에서 그 값을 설정할 수도 있습니다:

```csharp
class Program
{
    static void Main()
    {
        strDisplay = "Hello, Microsoft .NET Framework";
        System.Console.WriteLine(strDisplay);
    }

    static string strDisplay;
}
```

`Main`에서 대입문을 빼더라도 프로그램은 여전히 잘 컴파일되고 실행되지만, 아무것도 표시되지 않습니다. 명시적으로 초기화되지 않으면, 필드는 항상 암묵적으로 0 값으로 초기화됩니다. 문자열 필드(와 다른 참조 형식)는 `null`로 초기화됩니다.

하지만 메서드 바깥에 대입문을 둘 수는 없습니다. 이 코드는 전혀 컴파일되지 않습니다:

```csharp
class Program
{
    static string strDisplay;
    strDisplay = "Hello, Microsoft .NET Framework";

    static void Main()
    {
        System.Console.WriteLine(strDisplay);
    }
}
```

컴파일러 오류 메시지는 "클래스, 구조체 또는 인터페이스 멤버 선언에 잘못된 토큰 '='이 있습니다(Invalid token '=' in class, struct, or interface member declaration)"입니다. 이는 C# 컴파일러가 프로그램을 파싱할 때 등호에 도달하기 전까지는 모든 것이 정상으로 보였다는 뜻입니다.

필드와 지역 변수에 같은 이름을 사용할 수 있습니다:

```csharp
class Program
{
    static string strDisplay = "This is a field";

    static void Main()
    {
        string strDisplay = "This is a local variable";
        System.Console.WriteLine(strDisplay);
    }
}
```

`Main` 안에서는 지역 변수가 우선하므로 프로그램은 "This is a local variable"을 표시합니다. 다만, 필드가 이 프로그램에서 아무 목적도 없는 것처럼 보이기 때문에, C# 컴파일러는 "전용 필드 'Program.strDisplay'가 할당되었지만 값이 사용되지 않습니다(The private field 'Program.strDisplay' is assigned but its value is never used)"라는 경고 메시지를 내보냅니다.

그 경고 메시지는 지역 변수 대신 필드에 접근하는 방법을 시사합니다:

```csharp
class Program
{
    static string strDisplay = "This is a field";

    static void Main()
    {
        string strDisplay = "This is a local variable";
        System.Console.WriteLine(Program.strDisplay);
    }
}
```

`WriteLine` 호출에서 이제 `strDisplay` 앞에 클래스 이름이 붙은 것에 주목하십시오. 프로그램은 "This is a field"를 표시합니다. 하지만 컴파일러는 이제 "변수 'strDisplay'가 할당되었지만 값이 사용되지 않습니다(The variable 'strDisplay' is assigned but its value is never used)"라는 경고 메시지로 불평합니다.

`Console` 클래스, 특히 `WriteLine` 메서드의 문서를 보면 여러 다른 버전을 발견할 수 있습니다. 지금까지 우리가 암묵적으로 사용해 온 것은 다음과 같이 정의된 것입니다(C# 문법으로):

```csharp
public static void WriteLine(string value)
```

이 메서드는 인수로 전달된 문자열을 표시한 다음 다음 줄로 건너뜁니다. `void` 키워드는 메서드가 호출자에게 아무것도 반환하지 않는다는 것을 나타냅니다. `Console` 클래스를 더 살펴보면, `Write`라는 이름의 메서드도 발견할 수 있는데, `Write` 메서드의 한 버전은 다음과 같이 정의됩니다:

```csharp
public static void Write(string value)
```

`Write` 메서드는 인수를 표시하지만 다음 줄로 건너뛰지는 않습니다. 다음 줄로 건너뛰는 것 외에는 아무것도 하지 않는 `WriteLine` 버전도 있습니다:

```csharp
public static void WriteLine()
```

`Write`의 매개변수 없는 버전은 없는데, 그것은 아무 일도 하지 않을 것이기 때문입니다. `FirstProgram`의 핵심 부분을 다음과 같이 다시 작성할 수 있습니다:

```csharp
Console.Write("Hello, ");
Console.Write("Microsoft ");
Console.Write(".NET ");
Console.Write("Framework!");
Console.WriteLine();
```

처음 세 문자열이 공백으로 끝나서 단어들이 여전히 잘 분리되는 것에 주목하십시오.

`Console` 문서를 더 살펴보면, `ReadLine`이라는 이름의 메서드를 발견할 수 있습니다:

```csharp
public static string ReadLine()
```

이 메서드는 매개변수가 없지만 문자열을 반환합니다. 이 메서드는 사용자가 입력한 텍스트를 얻어서 프로그램에 반환합니다. 이 반환값을 문자열 변수에 저장한 다음 나중에 표시할 수 있습니다.

**GetTheUsersName.cs**

```csharp
//------------------------------------------------
// GetTheUsersName.cs (c) 2006 by Charles Petzold
//------------------------------------------------
using System;

class GetTheUsersName
{
    static void Main()
    {
        Console.Write("Type your name and press Enter: ");
        string strName = Console.ReadLine();
        Console.Write("Your name is ");
        Console.WriteLine(strName);
    }
}
```

첫 번째 `Console.Write` 호출이 프롬프트를 표시하는 데 어떻게 사용되는지 주목하십시오. 새 줄이 표시되지 않고 커서는 콜론에서 한 칸 떨어진 곳에 위치합니다. `Console.ReadLine` 호출은 입력된 문자를 콘솔에 그대로 출력하지만 사용자가 Enter를 누를 때까지 반환되지 않으며, Enter를 누르면 커서도 다음 줄로 건너뜁니다. 그런 다음 `Console.Write`와 `Console.WriteLine`의 조합이 정보를 한 줄로 출력합니다.

더하기 연산자(`+`)를 사용하여 여러 문자열을 연결할 수 있는데, 이는 마지막 두 문장을 다음과 같이 작성할 수도 있었다는 뜻입니다:

```csharp
Console.WriteLine("Your name is " + strName);
```

문자열 리터럴은 한 줄에 나타나야 하므로(여러 줄에 걸칠 수 있는 축자 문자열은 예외), 연결 연산자는 한 줄에 편안하게 들어가기에 너무 긴 문자열을 결합하는 좋은 방법입니다.

**Limerick.cs**

```csharp
//-----------------------------------------
// Limerick.cs (c) 2006 by Charles Petzold
//-----------------------------------------
using System;

class Limerick
{
    static void Main()
    {
        string strLimerick =
            "There once was a coder named Otto\r\n" +
            "Who had a peculiar motto:\r\n" +
            "    \"The goto is king,\r\n" +
            "    To thee I sing!\"\r\n" +
            "Maybe that's why he's often quite blotto.\r\n";

        Console.WriteLine(strLimerick);
    }
}
```

셋째 줄과 넷째 줄에 포함된 큰따옴표를 위한 이스케이프 시퀀스, 그리고 다섯 줄 각각이 캐리지 리턴과 라인 피드를 위한 이스케이프 시퀀스로 끝나는 것에 주목하십시오. 이는 MS-DOS 환경과 Windows에서 줄을 끝내는 관례적인 방법입니다. 마지막 줄에 캐리지 리턴과 라인 피드가 있고 전체 문자열이 `Console.WriteLine`으로 표시되기 때문에, 리머릭(limerick, 5행시) 끝 뒤에 빈 줄이 나타납니다.

`Console` 클래스의 문서에서 `Write`, `WriteLine`, `ReadLine` 메서드는 모두 "Methods(메서드)"라고 표시된 섹션에 나타납니다. "Properties(속성)"라고 표시된 섹션도 보게 됩니다. .NET Framework 1.0 또는 1.1용 SDK가 설치되어 있다면 그 제목 아래에 몇 개의 항목만 보입니다. 하지만 2.0 이상 버전에서는 훨씬 더 많이 보입니다. 이 항목들 중 몇 가지를 살펴봅시다.

`Title`이라는 이름의 속성이 C# 문법으로 문서화된 모습은 다음과 같습니다:

```csharp
public static string Title { get; set; }
```

`Console`의 메서드들처럼, 이 속성은 `public`인데, 이는 우리가 `Console` 클래스 외부, 예를 들어 우리의 프로그램에서 `Title` 속성에 접근할 수 있다는 뜻입니다. 이 속성은 또한 `static`인데, 이는 우리가 실제로 그것을 `Console.Title`로 참조하게 된다는 뜻입니다. 각 속성은 형식을 가지며, 이 `Title` 속성의 형식은 `string`입니다. 중괄호 안에는 `get`과 `set`이라는 단어가 나타납니다. 이는 이 속성을 읽을("get") 수도 있고 설정할("set") 수도 있다는 뜻입니다. (17장에서 다룰) 여러분 자신의 속성을 작성할 때, 이 `get`과 `set`이라는 단어가 속성 정의에서 어떻게 등장하는지 보게 됩니다.

`Console.Title` 속성은 "가져올 수 있는(gettable)" 것인데, 이는 다음과 같이 속성의 값을 얻어 저장할 수 있다는 뜻입니다:

```csharp
string strTitle = Console.Title;
```

또는 `Console.Title`을 `WriteLine`에 전달하여 속성의 값을 표시할 수 있습니다:

```csharp
Console.WriteLine(Console.Title);
```

이 코드를 Limerick.cs의 맨 위에 두면, `Limerick`이 실행되는 콘솔 창의 제목 표시줄에 표시된 것과 같은 제목을 표시합니다.

`Title` 속성은 또한 "설정할 수 있는(settable)" 것인데, 이는 Limerick.cs에 다음 문장을 넣을 수 있다는 뜻입니다:

```csharp
Console.Title = "Limerick";
```

그러면 이 제목이 콘솔 창의 맨 위에 나타납니다. (다만, 명령줄에서 컴파일하고 실행하는 경우에는 제목이 프로그램이 실행되는 동안에만 변경되는데, 이는 매우 짧은 시간입니다. 새 제목이 적용되는 것을 실제로 보려면 프로그램 맨 아래에 `Console.ReadLine` 호출을 넣고 싶을 수 있습니다.)

보다시피, `Title`을 가져오고 설정하는 데 관련된 문법은 마치 필드처럼 보이게 합니다. 하지만 그렇게 단순하지 않습니다. 속성이 사용 면에서 필드와 분명히 닮았지만, 속성은 실제로 코드로 구현됩니다. 속성을 얻거나 설정할 때 실제 코드가 실행됩니다.

`Limerick` 프로그램에서 `Title`에 접근하고 변경하는 문장을 삽입한 다음 IL 디스어셈블러로 실행 파일을 보면, `Title`이 마법처럼 `get_Title`과 `set_Title`이라는 메서드 호출로 바뀐 것을 볼 수 있습니다. 속성은 필드의 문법을 갖지만, `Console` 클래스에서 메서드로 구현됩니다.

`Console` 클래스는 또한 `BackgroundColor`와 `ForegroundColor`라는 이름의 속성을 정의합니다. 이 두 속성도 가져올 수 있고 설정할 수 있지만, 속성의 형식은 `ConsoleColor`입니다. 대체 `ConsoleColor`가 무엇일까요? `System` 네임스페이스 문서를 조금 더 살펴보면 실제로 "ConsoleColor Enumeration"이라는 제목의 페이지를 볼 수 있습니다.

`ConsoleColor`는 열거형(enumeration)인데, 이는 정수와 연결된 멤버들의 모음을 갖는다는 뜻입니다. C#에서 열거형은 강력하게 형식화되어(strongly typed) 있으며, 열거형 멤버는 열거형 이름을 앞에 붙여야 합니다. 프로그램에서 배경색과 전경색을 설정하는 방법은 다음과 같습니다:

```csharp
Console.BackgroundColor = ConsoleColor.Yellow;
Console.ForegroundColor = ConsoleColor.Blue;
```

C#에서 열거형을 사용하는 것은 여러분이 익숙한 것보다 입력이 조금 더 많지만, 혼동이나 실수의 여지는 매우 적습니다.

그 배경색과 전경색 문장을 Limerick.cs의 맨 위에 두면, 프로그램이 표시하는 문자만 이 새 색으로 렌더링되기 때문에 결과가 그다지 보기 좋지 않을 것입니다. 색을 설정한 후에는, 아마 정적 메서드 호출로 콘솔 화면을 지우고 싶을 것입니다:

```csharp
Console.Clear();
```

Limerick.cs 파일은 모든 줄을 `\r`과 `\n` 문자로 끝내는데, 이는 캐리지 리턴과 라인 피드를 나타냅니다. `\n`은 그 자체로 다음 줄로 건너뛰는 역할을 하지만, `\r`만으로는 다음 줄이 끝난 줄을 덮어쓰게 됩니다. 알다시피, 다음 줄 문자는 운영 체제 플랫폼에 따라 다른데, 프로그램이 어느 정도 플랫폼 독립성을 갖도록 정말 돕고 싶다면 대신 정적 속성 `Environment.NewLine`을 사용하는 것을 고려할 수 있습니다. 이것은 `Environment` 클래스의 정적 `NewLine` 속성으로, 역시 `System` 네임스페이스의 일부입니다. 이 속성은 프로그램이 실행되는 특정 환경에 적합하도록 의도되었습니다.

`Environment.NewLine` 속성은 C# 문법으로 다음과 같이 문서화됩니다:

```csharp
public static string NewLine { get; }
```

형식은 `string`이지만, 이 속성은 get 전용입니다. `Environment.NewLine` 속성은 설정할 수 없습니다. Limerick.cs에서 사용하는 방법은 다음과 같을 수 있습니다:

```csharp
"There once was a coder named Otto" + Environment.NewLine +
```

이것을 다섯 번 반복해야 한다면 그다지 유쾌한 해결책은 아닙니다. 대신, 줄 바꿈 시퀀스만을 위한 지역 변수를 먼저 정의할 수 있습니다:

```csharp
string NL = Environment.NewLine;
```

또는 둘 이상의 메서드에서 필요하다면 `NL`을 필드로 정의할 수 있습니다. 어느 쪽이든 각 줄 끝에서 `NL`을 참조할 수 있습니다:

```csharp
"There once was a coder named Otto" + NL +
```

훨씬 낫습니다!

C#은 또한 단일 16비트 유니코드 문자를 저장하기 위한 `char` 형식을 정의합니다. 하지만 엄밀히 말하면, `char`는 C와 C++에서와 달리 숫자 형식이 아닙니다. signed char나 unsigned char 같은 것은 없습니다. 문자 리터럴은 작은따옴표로 정의되며, 이 장 앞부분에서 보인 모든 이스케이프 시퀀스가 유효합니다:

```csharp
char chBackSlash = '\\';
```

`char` 변수를 문자열 변수나 리터럴 문자열과 연결할 수 있습니다:

```csharp
string strDirectory = "C:" + chBackSlash + "Windows";
```

문자열과 정수를 연결할 수도 있습니다. 예를 들면:

```csharp
Console.WriteLine("Schubert was " + 31 + " when he died.");
```

이것은 다음과 같이 표시됩니다:

```
Schubert was 31 when he died.
```

여기서 무대 뒤에서 벌어지는 일은 사실 여러분이 상상하는 것보다 조금 더 복잡하지만, 아직 비밀을 누설하고 싶지 않습니다.

C와 C++에서처럼, C#의 기본 정수 데이터 형식은 `int`입니다. `int`를 다음과 같이 선언하고 초기화할 수 있습니다:

```csharp
int age = 31;
```

그런 다음 그 변수를 문자열과 연결할 수 있습니다:

```csharp
Console.WriteLine("Schubert was " + age + " when he died.");
```

결과는 이전과 같습니다. 슈베르트가 태어나고 죽은 연도를 사용하여 `Console.WriteLine` 문장에서 계산을 수행해 볼 수 있습니다:

```csharp
Console.WriteLine("Schubert was " + 1828 - 1797 + " when he died.");
```

이것은 작동하지 않습니다. C#은 (C와 C++처럼) 더하기와 빼기 같은 가산 연산자를 왼쪽에서 오른쪽으로 평가합니다. 첫 번째 더하기 기호가 숫자 `1828`을 문자열 "Schubert was "에 연결하여 결과는 "Schubert was 1828"이 됩니다. 그다음 빼기 기호가 있는데, 이제 문자열에서 숫자를 빼는 셈이 되므로 문제가 됩니다.

계산 주위에 간단한 괄호를 두면 도움이 됩니다:

```csharp
Console.WriteLine("Schubert was " + (1828 - 1797) + " when he died.");
```

이제 빼기가 먼저 수행되고 그 결과가 문자열과 연결됩니다. 다음 요다(Yoda) 어법 변형처럼 숫자로 시작할 수도 있습니다:

```csharp
Console.WriteLine(31 + " when he died Schubert was.");
```

이것도 작동합니다:

```csharp
Console.WriteLine(1828 - 1797 + " when he died Schubert was.");
```

C와 C++에서처럼, C#의 표준 부동 소수점 데이터 형식은 `double`입니다. 다음은 선언되고 초기화된 `double`과 그 값을 표시하는 문장입니다:

```csharp
double onethird = 1 / 3.0;
Console.WriteLine("One divided by three equals " + onethird);
```

알다시피, 변수 `onethird`에 설정된 식은 `1 / 3`으로 쓰이지 않았습니다. C와 C++처럼, C#은 소수점이 없는 숫자 리터럴을 정수로 해석하고, 정수 나눗셈은 잘림(truncation)으로 수행되므로 결과는 0이 됩니다. 두 숫자 중 하나를 부동 소수점 리터럴로 표현하면 나눗셈을 위해 다른 하나가 부동 소수점으로 변환됩니다. 이 `WriteLine` 문장은 다음을 표시합니다:

```
One divided by three equals 0.333333333333333
```

`System` 네임스페이스의 `Math` 클래스는 대부분 로그 및 삼각 계산을 수행하는 정적 메서드들의 모음을 담고 있습니다. `Math` 클래스는 또한 `double` 형식인 `PI`와 `E`라는 이름의 두 상수 필드를 담고 있습니다. 다음은 `Math.PI`를 사용하는 문장입니다:

```csharp
Console.WriteLine("A circle's circumference divided by its diameter is "
                  + Math.PI);
```

그 문장은 다음을 표시합니다:

```
A circle's circumference divided by its diameter is 3.14159265358979
```

일부 프로그래머들은 분명 알고 싶어 합니다. C#은 문자열을 어떻게 저장할까요? 문자열은 C와 C++에서처럼 0 문자로 끝날까요, 아니면 다른 무언가일까요? 답은 "다른 무언가"입니다.

C#의 `string` 키워드는 사실 `System` 네임스페이스의 `String`이라는 이름의 클래스에 대한 별칭입니다. 대소문자 차이에 주목하십시오. C# 키워드는 `string`이지만 클래스는 `String`입니다. 어떤 C# 프로그램에서든 `string`이라는 단어를 `System.String`으로 바꿀 수 있고 프로그램은 정확히 똑같습니다:

```csharp
System.String str = "Just a string";
```

`System` 네임스페이스에 대한 `using` 지시문이 있다면, `string`을 `String`으로 바꾸고 두 형태를 서로 바꿔 쓸 수 있습니다:

```csharp
String str = "Another string";
```

할 수 없는 것은 `System.string` 클래스(소문자 `string`에 주목)를 참조하는 것입니다:

```csharp
System.string str = "Not a workable string";    // 작동하지 않습니다!
```

`string`이 `System.String`의 별칭이기 때문에, 그것은 `System.System.String`으로 번역되는데, 이는 존재하지 않습니다.

마찬가지로, `char` 데이터 형식은 구조체 `System.Char`의 별칭이고, `int` 데이터 형식은 구조체 `System.Int32`의 별칭이며, `double`은 `System.Double`의 별칭입니다. Jeffrey Richter가 지적하듯이(*CLR via C#*, 119쪽), 마치 모든 C# 프로그램에 다음과 같은 `using` 지시문이 들어 있는 것과 같습니다:

```csharp
using string = System.String;
using char = System.Char;
using int = System.Int32;
using double = System.Double;
```

등등. (이 네 가지 외에도 더 많은 기본 데이터 형식이 있습니다.)

더 심오한 영향은 이것입니다. 어떤 문자열 변수든 "String 형식의 객체" 또는 "String 클래스의 인스턴스"라고도 할 수 있습니다. 그리고 `String` 클래스 자체는 많은 좋은 것들을 제공합니다. `String` 클래스의 문서를 살펴보면 어렴풋이 익숙한 이름의 많은 메서드를 발견할 수 있습니다. `Substring`, `LastIndexOf`, `ToLower`, `ToUpper` 등 훨씬 더 많습니다. 이 모든 메서드는 문자열에 대한 다양한 조작을 수행합니다.

`String` 클래스는 또한 두 개의 중요한 속성을 가집니다. `Length` 속성은 다음과 같이 정의됩니다:

```csharp
public int Length { get; }
```

이 속성은 `int` 형식이고 get 전용입니다. 하지만 지금까지 본 다른 속성들과의 큰 차이점은 `static` 키워드가 없다는 것입니다. `Length`는 `String` 클래스의 정적 속성이 아닙니다. 대신 `Length`는 인스턴스 속성(instance property)인데, 이는 그것이 `String` 클래스가 아니라 특정 문자열 변수에 적용된다는 뜻입니다. 큰 틀에서 보면, 인스턴스 속성(과 인스턴스 메서드)이 정적 속성과 정적 메서드보다 훨씬 더 흔합니다 — 너무나 흔해서 속성과 메서드는 기본적으로 인스턴스입니다.

`Length` 속성 앞에 `String` 클래스 이름을 붙이지 않습니다. `String.Length`라는 식을 사용하지 않습니다. 그것이 도대체 무엇을 의미할 수 있겠습니까? 대신, `Length` 속성을 `String` 클래스의 인스턴스 — 우리가 무심코 문자열 변수라고 불러 온 것 — 와 함께 사용합니다:

```csharp
string strMyString = "This is my string";
Console.WriteLine(strMyString.Length);
```

`strMyString.Length` 식은 문자열의 길이, 이 경우 숫자 17을 반환합니다.

`Length`는 `String` 클래스라는 아이스크림 디스펜서에 관한 정보를 반환하지 않습니다. `Length`는 개별 선디의 크기를 잽니다.

문자열 리터럴에도 `Length` 속성을 적용할 수 있습니다:

```csharp
"This is a string literal".Length
```

그 식의 값은 24입니다.

`String` 클래스에는 두 개의 속성이 있고, 다른 속성은 `Chars`라는 이름인 것 같습니다. 실제로 일부 프로그래밍 언어에서는 그 속성 이름을 실제로 사용할 수 있습니다. 하지만 `Chars` 속성 선언의 C# 표현에서는 다음을 보게 됩니다:

```csharp
public char this [int index] { get; }
```

이 선언에는 `Chars`라는 단어가 나타나지 않습니다. 대신, 이름이 `this`인 것처럼 보이는 속성이 있고, 그 속성은 `char` 형식입니다. 그런데 `this`는 사실 C# 키워드이며, 이 맥락에서 그것은 다소 특별한 문법입니다. 이 선언은 `String` 클래스에 대한 인덱서(indexer)를 정의하는데, 이는 대괄호를 사용하여 문자열 변수를 인덱싱하고 그 문자를 얻을 수 있음을 나타냅니다. 예를 들어, 다음 식은

```csharp
strMyString[0]
```

`strMyString`의 첫 번째 문자를 반환하는데, 위에 정의된 대로 그것은 문자 'T'입니다.

문법은 C나 C++ 배열을 인덱싱하는 것과 같습니다(그리고 사실 C#에서 배열을 인덱싱하는 것과도 같습니다). 인덱싱은 0에서 시작하므로, `strMyString[5]` 식은 문자열의 6번째 문자, 즉 'i'입니다. 문자열 리터럴도 인덱싱할 수 있습니다:

```csharp
"This is a string literal"[15]
```

그것은 문자 'g'입니다. 인덱스는 0부터 문자열의 `Length` 속성보다 1 작은 값까지의 범위일 수 있습니다. 다음은 `Length`와 인덱서 속성을 시연하는 작은 프로그램입니다.

**StringProperties.cs**

```csharp
//-------------------------------------------------
// StringProperties.cs (c) 2006 by Charles Petzold
//-------------------------------------------------
using System;

class StringProperties
{
    static void Main()
    {
        Console.Write("Enter some text: ");
        string strEntered = Console.ReadLine();
        Console.WriteLine();
        Console.WriteLine("The text you entered has " + strEntered.Length + 
                          " characters");
        Console.WriteLine("The first character is " + strEntered[0]);
        Console.WriteLine("The last character is " + 
                                    strEntered[strEntered.Length - 1]);
        Console.WriteLine();
    }
}
```

물론, 여러분은 호기심 많은 사람이므로, 텍스트를 전혀 입력하지 않고 Enter 키를 누르면 어떻게 되는지 보고 싶을 것입니다. 그 경우 `Console.ReadLine` 메서드는 빈 문자열을 반환하고, 빈 문자열의 `Length` 속성은 0이지만, 첫 번째 인덱서인 `strEntered[0]`은 반환할 문자가 없기 때문에 약간의 문제가 생깁니다. 아마 문제를 알리는 대화 상자가 나타난 다음, 콘솔 창에 다음과 같이 시작하는 텍스트가 나올 것입니다:

```
Unhandled Exception: System.IndexOutOfRangeException: Index was outside
the bounds of the array.
```

이 메시지에는 정규화된 StringProperties.cs 파일 이름과 문제가 발생한 줄 번호도 표시됩니다. 그 줄 번호는 Debug 모드로 컴파일하는 경우에는 정확할 수 있고, 또는 그것이 발생한 메서드만 가리킬 수도 있습니다.

어쨌든, 프로그램은 우아하게 종료되었습니다. 멈추거나, 화면에 이상한 문자들을 잔뜩 표시하거나, Windows를 함께 다운시키지 않았습니다. 메시지가 "Unhandled Exception(처리되지 않은 예외)"이라고 말하는 것에 주목하십시오. 이는 프로그래머인 여러분이 프로그램을 종료시키지 않고 이 문제를 처리하는 코드를 작성할 방법이 있다는 것을 암시합니다. (12장에서 예외를 처리하는 방법을 보게 됩니다.) `IndexOutOfRangeException`은 `System` 네임스페이스의 클래스이며, 프로그램이 만날 수 있는 다양한 종류의 예외를 위한 여러 클래스 중 하나입니다. 저는 일반적인 예외를 가리키는 데 이 클래스 이름들을 사용하겠습니다.

예외 메시지는 "인덱스가 배열의 범위를 벗어났습니다(Index was outside the bounds of the array)"라고 나타내는데, 이는 여러분에게 다음을 묻게 할지도 모릅니다. 문자열은 정말 그저 문자의 배열일까요? C와 C++ 문자열이 문자의 배열인 것과 같은 의미에서는 분명 아닙니다. 큰 차이점은 인덱서의 정의에 암시되어 있습니다:

```csharp
public char this [int index] { get; }
```

이 속성은 get 전용입니다. 다음과 같은 코드는 그냥 허용되지 않습니다:

```csharp
strMyString[5] = 'a';    // 할 수 없습니다!
```

문자열이 일단 생성되면, 개별 문자를 변경할 수 없습니다. 또한 `String` 클래스에는 문자열의 문자를 변경할 수 있는 메서드가 없습니다. 문자열은 불변(immutable)이라고 합니다.

이것이 무슨 뜻일까요? 음, 이것이 분명히 암시하지 *않는* 것은 문자열 변수를 다른 문자열로 설정하는 것에 대한 금지입니다. 이 코드는 완벽하게 합법적입니다:

```csharp
string str = "first string";
str = "second string";
```

하지만 그것이 사실 문자열 변수의 내용을 변경할 수 있는 유일한 방법입니다. 기존 문자열의 문자를 변경하는 것이 아니라 변수를 다른 문자열로 설정해야 합니다.

문자열이 불변이기 때문에, C와 C++에서 흔한 특정 연산들이 C#에서는 더 이상 가능하지 않습니다. 예를 들어, Microsoft C와 C++에는 문자열을 대문자로 변환하는 `_strupr`이라는 라이브러리 함수가 있습니다. C 프로그램에서 `pMyCString`이 char에 대한 포인터나 char 배열이라면 `_strupr`을 다음과 같이 사용합니다:

```c
_strupr(pMyCString);
```

`_strupr` 함수는 `pMyCString`의 각 문자를 대문자로 변환하여 같은 자리에 다시 저장합니다. `_strupr` 함수는 변환된 문자열에 대한 포인터를 반환하지만, 그것은 함수에 전달된 것과 같은 포인터입니다.

`String` 클래스의 동등한 메서드는 `ToUpper`입니다. 하지만 `strMyCSharpString`이라는 이름의 문자열 인스턴스에 대해 다음과 같이 메서드를 그냥 호출할 수는 없습니다:

```csharp
strMyCSharpString.ToUpper();    // 아무 일도 일어나지 않습니다!
```

문법적으로 이 문장은 유효하지만, `strMyCSharpString` 변수에는 아무런 영향이 없습니다. 문자열은 불변이므로 `strMyCSharpString`의 문자는 변경될 수 없습니다. `ToUpper` 메서드는 실제로 새 문자열을 생성합니다. `ToUpper`의 반환값을 문자열 변수에 대입해야 합니다:

```csharp
string strMyUpperCaseString = strMyCSharpString.ToUpper();
```

또는 반환값을 같은 문자열 변수에 대입할 수 있습니다:

```csharp
strMyCSharpString = strMyCSharpString.ToUpper();
```

두 번째 경우, 원래 문자열(소문자가 들어 있는 것)은 여전히 존재하지만, 아마 프로그램의 어디에서도 더 이상 참조되지 않으므로 가비지 컬렉션 대상이 됩니다.

자, 다음과 같이 정의된 문자열이 있고

```csharp
string str = "abcdifg";
```

다섯 번째 문자를 'e'로 바꾸고 싶다고 가정해 봅시다. 이렇게 할 수 없다는 것은 압니다:

```csharp
str[4] = 'e';    // 작동하지 않습니다!
```

인덱서는 get 전용입니다. 그러면 어떻게 할까요? `String` 문서를 뒤져 찾을 수 있는 몇 가지 가능한 접근법이 있습니다. 다음 메서드 호출은

```csharp
str = str.Replace('i', 'e');
```

모든 'i'가 'e'로 바뀐 문자열을 반환합니다. `Replace`의 반환값이 메서드에 들어간 것과 같은 변수에 대입되는 것에 주목하십시오. 대안으로, 먼저 `Remove`를 호출하여 지정된 인덱스에서 지정된 길이만큼 하나 이상의 문자를 제거한 새 문자열을 생성할 수 있습니다. 예를 들어, 다음 호출은

```csharp
str = str.Remove(4, 1);
```

네 번째 위치의 문자 하나('i')를 제거합니다. 그런 다음 `Insert`를 호출하여 새 문자열을 삽입할 수 있는데, 이 경우에는 단일 문자입니다:

```csharp
str = str.Insert(4, "e");
```

또는 두 작업을 한 문장으로 할 수 있습니다:

```csharp
str = str.Remove(4, 1).Insert(4, "e");
```

`str`이라는 단일 문자열 변수를 사용함에도 불구하고, 이 마지막 문장의 두 메서드 호출은 두 개의 추가 문자열을 생성하며, 따옴표로 묶인 "e"는 또 다른 문자열입니다.

또는 부분 문자열로부터 새 문자열을 짜맞출 수 있습니다:

```csharp
str = str.Substring(0, 4) + "e" + str.Substring(5);
```

이제 `String` 클래스 문서를 살펴보게 되었으니, "String Constructor(String 생성자)"라고 표시된 섹션이 포함되어 있음을 알아챌 것입니다. 생성자(constructor)는 객체를 생성하고 초기화하는 역할을 합니다. 사용 시, 생성자는 `new` 키워드 뒤에 클래스 이름 자체와 괄호 안의 가능한 인수들을 필요로 합니다. 다음은 `String` 클래스가 정의한 생성자 중 하나를 사용하는 문자열 변수 선언입니다:

```csharp
string strAtSigns = new string('@', 15);
```

생성자를 호출할 때 소문자 `string` 키워드나 대문자 `String` 클래스 중 하나를 사용할 수 있습니다. 이 특정 생성자는 첫 번째 매개변수로 `char`를, 두 번째 매개변수로 `int`를 받도록 정의되어 있습니다. 이것은 `@` 문자가 15번 나오는 문자열을 생성하는데, 참 팔찌(charm bracelet)에 충분한 양입니다:

```
@@@@@@@@@@@@@@@
```

많은 문자열 생성자가 포인터를 기반으로 문자열을 생성하지만, 유용한 것 하나는 문자 배열로부터 문자열을 생성합니다. 이 생성자는 특정 문자열에서 문자를 바꾸는 또 다른 접근법을 시사합니다. 문자열을 문자 배열로 변환하고, 배열의 적절한 요소를 설정한 다음, 문자 배열을 기반으로 새 문자열을 생성할 수 있습니다. C#에서 배열 변수는 배열의 형식 뒤에 빈 대괄호(`[]`)를 붙여 선언합니다:

```csharp
char[] buffer = str.ToCharArray();
buffer[4] = 'e';
str = new string(buffer);
```

그 배열 문법은 C와 C++ 프로그래머에게 조금 이상해 보일 수 있지만, 10장에서 자세히 다루겠습니다.

언급했듯이, `string`이 `System.String` 클래스의 별칭인 것처럼, C#의 `char`, `int`, `double` 키워드도 별칭입니다. 하지만 이것들은 `System` 네임스페이스의 클래스에 대한 별칭이 아닙니다. 대신, 그것들은 구조체에 대한 별칭입니다.

클래스와 구조체의 차이는 이후 장들에서 더 분명해질 것입니다. 하지만 여러 면에서 클래스와 구조체는 비슷하며, "이것은 내 int 변수다"라고 말하는 대신 "이것은 Int32 구조체의 인스턴스다" 또는 "이것은 Int32 형식의 객체다" 또는 "이것은 Int32 객체다"라고 말할 수 있습니다. 그러면 보잘것없는 것이 조금 더 중요하게 들립니다.

`Int32`와 `Double` 구조체의 문서에는 어떤 생성자도 나열되어 있지 않지만, 두 구조체 모두 객체의 0 값을 반환하는 기본 매개변수 없는 생성자를 가지고 있습니다. 그래서 `int`를 다음과 같이 초기화하는 대신

```csharp
int index = 0;
```

다음과 같이 할 수 있습니다:

```csharp
int index = new int();
```

또는 이렇게:

```csharp
System.Int32 index = new int();
```

또는 이렇게:

```csharp
int index = new System.Int32();
```

또는 `System` 네임스페이스에 대한 `using` 지시문이 있다면 이렇게:

```csharp
Int32 index = new Int32();
```

또는 다른 어떤 조합이든. 이 모든 선언은 동등합니다.

.NET 2.0부터는 `default` 키워드를 사용하여 `int`의 기본값을 얻을 수도 있습니다:

```csharp
int index = default(int);
```

`String` 클래스의 문서에서 보았듯이, `string` 데이터 형식이 클래스의 별칭인 데는 많은 좋은 이유가 있는 것 같습니다. 하지만 `int`와 `double` 형식이 `Int32`와 `Double` 구조체의 별칭인 데에는 어떤 이유가 있을까요?

오, 물론입니다. 두 구조체 모두 객체를 문자열로 변환하는 `ToString`이라는 이름의 인스턴스 메서드를 가지고 있습니다. 사실, .NET Framework의 모든 클래스와 구조체는 — 여러분이 직접 만들 것들을 포함하여 — `ToString`이라는 이름의 인스턴스 메서드를 가집니다. 이것은 `System.Object` 클래스(C# 별칭 `object`로도 알려진)가 `ToString`이라는 이름의 메서드를 정의하기 때문입니다. `System.Object` 클래스는 모든 .NET 클래스와 구조체의 위대한 시조(matriarch)이며, 그것들은 모두 이 멋진 `ToString` 메서드를 상속받고, 많은 클래스와 구조체가 `ToString`을 자신의 요구 사항에 맞게 조정합니다.

다음 코드를 생각해 봅시다:

```csharp
int i = 55;
string str = i.ToString();
```

`ToString` 메서드는 `int` 변수를 문자열로 변환하는데, 이 경우에는 문자열 "55"입니다. 정수 리터럴에도 `ToString`을 적용할 수 있습니다:

```csharp
12345.ToString()
```

그 `ToString` 호출은 문자열 "12345"를 반환합니다.

그리고 이것이 바로 문자열 객체와 문자열이 아닌 객체의 연결이 작동하는 방식입니다. 더하기 기호의 어느 한쪽에 문자열 변수나 리터럴이 있고 다른 쪽에 문자열이 아닌 것이 있으면, 문자열이 아닌 객체는 그 `ToString` 메서드 호출로 문자열로 변환됩니다. 항상 작동합니다!

앞에서 `Environment` 클래스의 정적 `NewLine` 속성을 사용하는 방법을 보였습니다. `Environment` 클래스에는 프로그램이 실행되는 컴퓨터에 관한 정보를 줄 수 있는 다른 좋은 것들도 있습니다. 다음은 이 항목들 중 몇 가지만 보여 주는 프로그램입니다.

**ShowEnvironmentStuff.cs**

```csharp
//-----------------------------------------------------
// ShowEnvironmentStuff.cs (c) 2006 by Charles Petzold
//-----------------------------------------------------
using System;

class ShowEnvironmentStuff
{
    static void Main()
    {
        Console.WriteLine("My Documents is actually " +
            Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments));
        Console.WriteLine();

        int msec = Environment.TickCount;
        Console.WriteLine("Windows has been running for " +
                          msec + " milliseconds");
        Console.WriteLine("\tor " + msec / 3600000.0 + " hours");
        Console.WriteLine();

        Console.WriteLine("You are running " + Environment.OSVersion);
        Console.WriteLine("\tand .NET version " + Environment.Version);
        Console.WriteLine();
    }
}
```

프로그램은 먼저 My Documents라고 불리는 실제 디렉터리를 얻는 것으로 시작합니다. 이것은 문자열을 반환하는 정적 `Environment.GetFolderPath` 메서드를 통해 얻을 수 있습니다. 인수는 `SpecialFolder` 열거형의 멤버인데, `SpecialFolder` 열거형은 사실 `Environment` 클래스 안에 정의되어 있으며, 그래서 긴 멤버 이름이 `Environment.SpecialFolder.MyDocuments`인 것입니다.

정적 `Environment.TickCount` 속성은 현재 Windows 세션이 실행된 밀리초 수를 나타내는 `int`를 반환합니다. 프로그램의 한 `WriteLine` 호출은 이 값을 직접 표시하고, 다른 하나는 그것을 3600000.0으로 나누어 시간 단위의 부동 소수점 값을 얻습니다.

이 프로그램을 Windows XP에서 실행했을 때, 프로그램의 처음 두 섹션은 다음 정보를 표시했습니다:

```
My Documents is actually C:\Documents and Settings\Charles\My Documents

Windows has been running for 16729593 milliseconds
        or 4.64710916666667 hours
```

이 프로그램을 Windows Vista 파티션에서 실행했을 때, 첫 번째 항목은 다음과 같이 표시되었습니다:

```
My Documents is actually H:\Users\Charles\Documents
```

프로그램의 마지막 섹션은 `Environment.OSVersion`과 `Environment.Version`이라는 이름의 두 정적 속성을 표시합니다. `Version` 속성은 `System` 네임스페이스에 정의된 클래스인 `Version` 형식의 객체를 반환하는 것으로 문서화되어 있습니다. `Version`이라는 이름의 속성이 `Version` 형식의 객체를 반환한다는 것이 다소 혼란스러울 수 있지만, 그 명명 규칙은 .NET에서 꽤 흔합니다.

(역시 `System` 네임스페이스에 정의된) `Version` 클래스는 `Major`, `Minor`, `Build`, `Revision`이라는 이름의 네 가지 중요한 `int` 속성을 가집니다. `Version` 클래스가 정의한 `ToString` 메서드는 이 네 숫자를 마침표로 구분하여 멋지게 표시하는데, 우리가 버전 번호가 표시될 것으로 기대하는 바로 그 방식입니다.

`Environment.OSVersion` 속성은 `OperatingSystem` 형식의 객체를 반환합니다. `OperatingSystem` 클래스의 중요한 속성은 `Platform`(`PlatformID` 열거형의 멤버), `Version`(`Version` 형식의 객체), 그리고 문자열인 `ServicePack`입니다. 역시 `ToString` 메서드가 이 정보를 읽기 좋은 형태로 멋지게 렌더링하므로, `ShowEnvironmentStuff` 프로그램의 마지막 섹션은 (Windows XP에서 실행했을 때) 다음 정보를 표시합니다:

```
You are running Microsoft Windows NT 5.1.2600 Service Pack 2
        and .NET version 2.0.50727.42
```

Windows Vista에서 프로그램은 다음과 같이 보고했습니다:

```
You are running Microsoft Windows NT 6.0.6000
        and .NET version 2.0.50727.312
```

`OSVersion`과 `Version` 속성에서 반환되는 객체에 대해 조금 더 명시적으로 하고 싶다면, 다음과 같이 할 수 있습니다:

```csharp
Version vers = Environment.Version;
OperatingSystem opsys = Environment.OSVersion;
Console.WriteLine("You are running " + opsys);
Console.WriteLine("\tand .NET version " + vers);
```

여기서 `vers`는 `Version` 형식의 객체로 선언되고, `opsys`는 `OperatingSystem` 형식의 객체로 선언되는데, 이는 `Environment.Version`과 `Environment.OSVersion`에서 반환되는 객체의 형식입니다.

C#을 배우는 것은 일반적으로 정적 `Main` 메서드와 `Console` 클래스의 정적 메서드로 시작하지만, 정적 메서드와 속성은 일반적으로 규칙이라기보다 예외입니다. 일반적으로 프로그램은 클래스와 구조체의 인스턴스를 다룹니다.

`Console`이 전적으로 정적인 유일한 이유는 어떤 애플리케이션에든 콘솔이 하나만 있기 때문입니다. 만약 애플리케이션이 여러 콘솔을 생성할 수 있다면, `Console` 클래스는 `Console` 클래스의 인스턴스를 반환하는 생성자를 가질 것이고, `WriteLine`은 인스턴스 메서드일 것입니다. 텍스트를 표시하고 싶은 콘솔을 나타내기 위해 `WriteLine` 앞에 `Console` 클래스의 인스턴스 중 하나를 붙이게 될 것입니다.

`Environment`도 정적 메서드와 속성의 모음인데, 어떤 애플리케이션에든 그것이 실행되는 운영 체제 환경과 컴퓨터가 하나만 있기 때문입니다. (다만, `Environment`의 속성들은 다른 클래스의 인스턴스를 반환합니다.)

.NET 1.0에서는 다음과 같은 `new` 식을 사용하여 `Console`과 `Environment` 클래스의 인스턴스를 실제로 생성할 수 있었습니다:

```csharp
Console cons = new Console();    // 더 이상 작동하지 않습니다.
```

하지만 그것은 더 이상 작동하지 않습니다. `Console`과 `Environment` 모두 정적 메서드와 속성만 담고 있으므로, 클래스 정의 자체에도 `static` 키워드가 들어 있습니다:

```csharp
public static class Console
{
    ...
}
```

`Console` 클래스의 인스턴스를 생성할 수 없기 때문에, `Console`에서 `ToString` 메서드를 호출할 수 없는데, `ToString`은 항상 인스턴스 메서드이기 때문입니다.

`Int32`와 `Double` 구조체는 주로 `int`와 `double` 인스턴스를 다루기 위한 것이지만, 이 구조체들에도 몇 가지 정적 멤버가 있습니다. 특히, 이 구조체들에는 문자열을 숫자로 변환하는 `Parse`라는 이름의 정적 메서드가 있습니다.

정적 `Int32.Parse` 메서드는 문자열 인수를 받아 `Int32` 형식의 객체를 반환합니다. `Parse` 메서드는 `ToString`과 거의 정반대입니다. 지금쯤 알다시피, `ToString`은 특정 정수에 적용되기 때문에 인스턴스 메서드입니다. `Int32` 구조체의 `ToString` 메서드를 호출하려면 정수 — 변수든 리터럴이든 아니면 메서드의 반환값이든 — 가 있어야 합니다:

```csharp
int i = 275;
string str = i.ToString();
```

`Int32.Parse`는 정적 메서드입니다. 이 메서드를 메서드 이름 왼쪽에 `Int32` 구조체를 지정하여 사용합니다. `Int32.Parse`를 호출하기 위해 정수가 있을 필요가 없습니다. 메서드가 여러분을 위해 정수를 생성합니다:

```csharp
string str = "275";
int i = Int32.Parse(str);
```

`int`가 `System.Int32`의 별칭이기 때문에, 실제로 `Parse`를 다음과 같이 호출할 수 있습니다:

```csharp
int i = int.Parse(str);
```

완벽하게 합법적이긴 하지만, 분명히 기이해 보입니다. 저는 정적 메서드를 호출할 때 실제 클래스나 구조체 이름을 사용하는 것을 선호합니다.

`System.Double` 구조체에도 `Parse`라는 이름의 정적 메서드가 있으며, 두 구조체의 `Parse` 메서드에는 `Parse`가 받아들일 입력의 종류를 다스리는 `NumberStyles` 열거형의 멤버를 받는 오버로드가 있습니다.

다음은 전적으로 정적인 `Math` 클래스의 정적 메서드와 함께 `Double.Parse`를 사용하여 거듭제곱을 계산하는 프로그램입니다.

**Exponentiation.cs**

```csharp
//-----------------------------------------------
// Exponentiation.cs (c) 2006 by Charles Petzold
//-----------------------------------------------
using System;

class Exponentiation
{
    static void Main()
    {
        Console.Write("Enter the base: ");
        double number = Double.Parse(Console.ReadLine());

        Console.Write("Enter the power: ");
        double power = Double.Parse(Console.ReadLine());

        Console.WriteLine(number + " to the " + power + " power equals " +
                          Math.Pow(number, power));
    }
}
```

두 경우 모두 `Double.Parse`의 인수가 `Console.ReadLine` 호출인 것에 주목하십시오. 이는 문자열을 반환하고, 그 문자열이 `Parse` 메서드에 전달됩니다.

`Parse`가 처리할 수 없는 것을 입력하면 `FormatException`이 발생합니다. 그 예외를 가로채거나, 부적절한 입력에 대해 예외를 발생시키지 않는 `TryParse`라는 대안 메서드를 사용할 수 있습니다. (두 접근법 모두 12장에서 설명하겠습니다.)

.NET Framework에 정의된 일부 일반적인 클래스와 구조체는 여러 버전의 `ToString` 메서드를 정의합니다. 예를 들어 `Double` 구조체는 네 가지 다른 `ToString` 메서드를 정의합니다:

```csharp
string ToString()
string ToString(string format)
string ToString(IFormatProvider provider)
string ToString(string format, IFormatProvider provider)
```

`ToString` 메서드의 두 번째 버전은 한 글자에 선택적으로 숫자가 뒤따르는 서식 문자열(formatting string)을 사용할 수 있게 해 줍니다. 예를 들어, `num`이 `double` 형식의 변수라면

```csharp
num.ToString("F3");
```

은 `num`을 소수점 이하 세 자리의 "고정 소수점(fixed-point)" 스타일로 표시합니다. 다음 프로그램은 숫자를 표시할 때 가질 수 있는 옵션 중 일부를 시연합니다.

**NumericFormatting.cs**

```csharp
//--------------------------------------------------
// NumericFormatting.cs (c) 2006 by Charles Petzold
//--------------------------------------------------
using System;

class NumericFormatting
{
    static void Main()
    {
        Console.WriteLine("Currency    C3: " + Math.PI.ToString("C3"));
        Console.WriteLine("Exponential E3: " + Math.PI.ToString("E3"));
        Console.WriteLine("Fixed-Point F3: " + Math.PI.ToString("F3"));
        Console.WriteLine("General     G3: " + Math.PI.ToString("G3"));
        Console.WriteLine("Number      N3: " + Math.PI.ToString("N3"));
        Console.WriteLine("Percent     P3: " + Math.PI.ToString("P3"));
        Console.WriteLine("Round-Trip  R3: " + Math.PI.ToString("R3"));
        Console.WriteLine();
        Console.WriteLine("Fixed-Point F3: " + 12345678.9.ToString("F3"));
        Console.WriteLine("General     G3: " + 12345678.9.ToString("G3"));
        Console.WriteLine("Number      N3: " + 12345678.9.ToString("N3"));
        Console.WriteLine();
        Console.WriteLine("Decimal     D3: " + 55.ToString("D3"));
        Console.WriteLine("General     G3: " + 55.ToString("G3"));
        Console.WriteLine("Hexadecimal X3: " + 55.ToString("X3"));
    }
}
```

처음 일곱 문장은 π를 표시하며, 지역을 미국으로 설정하고 이 프로그램을 실행하면 다음 결과가 나타납니다:

```
Currency    C3: $3.142
Exponential E3: 3.142E+000
Fixed-Point F3: 3.142
General     G3: 3.14
Number      N3: 3.142
Percent     P3: 314.159 %
Round-Trip  R3: 3.1415926535897931
```

많은 경우, 서식 문자열에 제공하는 숫자는 소수점 이하 자릿수를 나타냅니다. 예외는 일반(General) 서식인데, 이 경우 숫자는 표시되는 전체 자릿수를 나타냅니다. 일반 서식은 특정 숫자에 대해 가장 경제적인 것에 따라 지수(Exponential) 또는 고정 소수점(Fixed-Point) 서식을 사용합니다. 매개변수 없는 버전의 `ToString`을 사용하면 그것은 "G"와 동등합니다.

보다시피, 왕복(Round-Trip) 서식은 서식 문자열의 숫자를 무시하고, `Parse`에 전달하여 원래 숫자를 다시 얻을 수 있는 문자열을 생성합니다.

프로그램의 다음 세 문장은 소수점 왼쪽에 더 많은 자릿수를 가진 숫자에서 어떤 일이 일어나는지 보여 줍니다:

```
Fixed-Point F3: 12345678.900
General     G3: 1.23E+07
Number      N3: 12,345,678.900
```

이 경우, 일반 서식은 더 경제적이기 때문에 지수 형식을 사용합니다. 숫자(Number) 서식 문자열은 천 단위 구분자로 쉼표를 삽입합니다(또는 지역에 적절한 무엇이든).

서식 옵션 중 두 가지 — 10진수(Decimal)와 16진수(Hexadecimal) — 는 정수에만 사용됩니다. 둘 다 서식 문자열에 지정한 숫자만큼의 폭이 되도록 필요한 경우 숫자 왼쪽에 0을 삽입합니다:

```
Decimal     D3: 055
General     G3: 55
Hexadecimal X3: 037
```

D나 X 뒤의 숫자를 1로 바꾸면, 결과에서 실제 자릿수가 잘려 나가지 않는다는 것을 알고 기뻐할 것입니다.

제어판으로 가서 국가 및 언어 옵션(Regional and Language Options) 애플릿을 호출하면, `ToString`이 숫자를 표시하는 방식에 영향을 주는 일부 설정 — 예를 들어 통화 기호와 천 단위 구분자 — 을 변경할 수 있습니다. 기본적으로 `ToString`은 지역 설정을 사용하지만, 이 동작이 어떤 경우에는 바람직하지 않을 수 있습니다. 사용자의 지역 설정과 관계없이 통화를 달러나 유로로 표시하고 싶을 수 있습니다. 이 옵션은 `ToString` 메서드의 세 번째와 네 번째 오버로드로 가능해지는데, 다음 문법을 갖습니다:

```csharp
string ToString(IFormatProvider provider)
string ToString(string format, IFormatProvider provider)
```

`System` 네임스페이스 문서를 보면, `IFormatProvider`가 인터페이스로 식별되어 있는 것을 발견할 수 있습니다. (관례에 따라, .NET Framework의 모든 인터페이스는 대문자 I로 시작합니다.) 또한 `IFormatProvider`에 `GetFormat`이라는 이름의 메서드 하나가 정의되어 있는 것도 보게 됩니다.

인터페이스는 자체적인 코드를 담지 않습니다. .NET Framework의 소스 코드 어딘가에서 `IFormatProvider`는 아마 다음과 같이 전체적으로 정의되어 있을 것입니다:

```csharp
public interface IFormatProvider
{
    object GetFormat(Type formatType);
}
```

`ToString` 메서드에 실제로 전달해야 하는 것은 `IFormatProvider` 인터페이스를 구현하는(implement) 클래스의 인스턴스인데, 이는 그 클래스가 `IFormatProvider`의 시그니처와 같은 방식으로 정의되었지만 실제 코드를 가진 `GetFormat`이라는 이름의 메서드를 담고 있다는 뜻입니다.

숫자 서식 작업을 위해, `IFormatProvider` 인터페이스를 구현하는 관련 클래스의 이름은 `NumberFormatInfo`이며, 이것은 `System.Globalization` 네임스페이스에 정의되어 있습니다. 프로그램에서 `NumberFormatInfo` 클래스를 참조하려면, 클래스 이름 앞에 `System.Globalization`을 붙이거나 `System.Globalization`에 대한 `using` 지시문을 제공해야 합니다. (저는 후자를 가정하겠습니다.)

`ToString`에 의한 숫자 서식을 사용자 지정하려면, `NumberFormatInfo` 클래스의 인스턴스가 필요합니다. 이 클래스의 속성을 보면 `CurrencySymbol`, `CurrencyDecimalSeparator`, `PercentSymbol` 같은 것들을 볼 수 있습니다. 이 모든 속성은 설정 가능하고 가져올 수 있습니다. 이는 `NumberFormatInfo` 형식의 객체를 생성하고, 원하는 대로 속성을 설정한 다음, 그 객체를 `ToString`에 전달하여 원하는 결과를 얻을 수 있다는 뜻입니다.

클래스가 정의한 매개변수 없는 생성자를 사용하여 `NumberFormatInfo` 형식의 객체를 생성할 수 있습니다:

```csharp
NumberFormatInfo info = new NumberFormatInfo();
```

그런 다음 일부 속성을 다음과 같이 설정할 수 있습니다:

```csharp
info.CurrencySymbol = "\x20AC";
info.CurrencyPositivePattern = 3;
info.CurrencyNegativePattern = 8;
```

유니코드 문자 0x20AC는 유로(Euro) 기호입니다. `CurrencyPositivePattern` 문서를 보면, 값 3은 통화 기호가 숫자 뒤에 공백으로 구분되어 표시되어야 한다는 것을 의미합니다. `CurrencyNegativePattern`이 8이면 음수의 경우 기호가 같은 자리에 나타나지만 숫자 앞에 음수 기호가 나타납니다.

생성자를 명시적으로 사용하지 않고도 `NumberFormatInfo` 클래스의 인스턴스를 얻는 다른 방법들이 있습니다. `NumberFormatInfo` 클래스에는 `NumberFormatInfo` 클래스의 인스턴스를 반환하는 `CurrentInfo`와 `InvariantInfo`라는 이름의 두 정적 멤버가 있습니다.

클래스의 정적 메서드가 클래스의 인스턴스를 반환한다는 것이 조금 기이하게 들릴 수 있지만, 완벽하게 합당합니다. 문법은 다음과 같은 모습일 수 있습니다:

```csharp
NumberFormatInfo info = NumberFormatInfo.CurrentInfo;
```

`CurrentInfo`는 `NumberFormatInfo` 클래스의 정적 속성이므로 클래스 이름을 앞에 붙여야 합니다. 그것은 get 전용이고, `NumberFormatInfo` 형식의 객체를 반환하는데, 그것을 `NumberFormatInfo` 형식의 변수에 저장할 수 있습니다. `CurrentInfo` 속성의 코드는 분명히 `NumberFormatInfo` 생성자를 호출하여 클래스의 인스턴스를 생성합니다. 그런 다음 그 객체에 여러 인스턴스 속성을 설정합니다.

정적 `NumberFormatInfo.CurrentInfo` 속성은 여러분이 제어판에서 지정한, 여러분의 특정 문화권(culture)에 적용 가능한 설정을 가진 `NumberFormatInfo` 객체를 반환합니다.

마찬가지로, 정적 `NumberFormatInfo.InvariantInfo` 속성은 "고정(invariant)" 설정, 즉 어떤 특정 문화권에도 의존하지 않으며 프로그램이 실행되는 컴퓨터와 관계없이 동일한 설정으로 초기화된 `NumberFormatInfo`의 인스턴스를 반환합니다. `NumberFormatInfo` 생성자는 고정 정보로 초기화된 `NumberFormatInfo` 인스턴스를 생성합니다. 정적 `NumberFormatInfo.InvariantInfo` 속성은 생성자에 대한 단순한 호출로 구현될 가능성이 높습니다.

`NumberFormatInfo` 형식의 객체로 `ToString`을 호출하려면, `NumberFormatInfo.InvariantInfo`나 `NumberFormatInfo.CurrentInfo`를 `ToString` 메서드에 직접 전달하기만 하면 됩니다. (더 단순한 형태의 `ToString`을 사용하면 `NumberFormatInfo.CurrentInfo`가 기본으로 사용됩니다.)

다음 프로그램은 숫자를 `NumberFormatInfo.InvariantInfo`(¤ 통화 기호를 사용), `NumberFormatInfo.CurrentInfo`(제어판에서 지정한 통화 기호를 사용), 그리고 유로 기호를 표시하는 사용자 지정 버전(안타깝게도 콘솔에 렌더링되지 않고 물음표로 표시됨)으로 통화 형식으로 표시합니다.

**CurrencyFormatting.cs**

```csharp
//---------------------------------------------------
// CurrencyFormatting.cs (c) 2006 by Charles Petzold
//---------------------------------------------------
using System;
using System.Globalization;

class CurrencyFormatting
{
    static void Main()
    {
        double money = 1234567.89;

        Console.WriteLine("InvariantInfo: " + 
            money.ToString("C", NumberFormatInfo.InvariantInfo));

        Console.WriteLine("CurrentInfo:   " + 
            money.ToString("C", NumberFormatInfo.CurrentInfo));
        
        NumberFormatInfo info = new NumberFormatInfo();
        info.CurrencySymbol = "\x20AC";
        info.CurrencyPositivePattern = 3;
        info.CurrencyNegativePattern = 8;

        Console.WriteLine("Custom Info:   " + money.ToString("C", info));
    }
}
```

`System.Globalization` 네임스페이스에 대한 `using` 지시문에 주목하십시오.

여러분이 정말, 정말로 유로 기호를 보고 싶어 한다는 것을 알기에, 이 기본 로직을 작은 Windows Forms 프로그램에 넣어 봅시다. 다음 프로젝트를 위해서는 `System.Windows.Forms.dll`에 대한 참조를 추가해야 합니다.

**CurrencyFormattingMessageBox.cs**

```csharp
//-------------------------------------------------------------
// CurrencyFormattingMessageBox.cs (c) 2006 by Charles Petzold
//-------------------------------------------------------------
using System;
using System.Globalization;
using System.Windows.Forms;

class CurrencyFormatting
{
    static void Main()
    {
        double money = 1234567.89;
        string strDisplay;

        strDisplay = "InvariantInfo: " +
            money.ToString("C", NumberFormatInfo.InvariantInfo) +
            Environment.NewLine;

        strDisplay += "CurrentInfo: " + 
            money.ToString("C", NumberFormatInfo.CurrentInfo) +
            Environment.NewLine;
        
        NumberFormatInfo info = new NumberFormatInfo();
        info.CurrencySymbol = "\x20AC";
        info.CurrencyPositivePattern = 3;
        info.CurrencyNegativePattern = 8;

        strDisplay += "Custom Info: " + money.ToString("C", info);

        MessageBox.Show(strDisplay, "Currency Formatting");
    }
}
```

`System.Windows.Forms`에 대한 `using` 지시문에 주목하십시오. 이 프로그램에서 `strDisplay` 변수는 대입문과 복합 대입문(compound assignment statement)의 왼쪽에 세 번 나타나고, `MessageBox.Show` 정적 메서드의 첫 번째 인수가 됩니다.

`ToString`은 분명 서식을 위한 강력한 도구입니다. 하지만 일반적인 실무에서는 C와 C++의 `printf` 함수와 매우 유사한 다소 다른 접근법이 사용됩니다. `Console.WriteLine`의 첫 번째 인수는 서식 문자열이고, 이후 인수들은 표시할 항목들입니다. 예를 들면:

```csharp
Console.WriteLine("{0} times {1} equals {2}", A, B, A * B);
```

서식 문자열에서 중괄호로 둘러싸인 숫자는 자리 표시자(placeholder)입니다. 숫자는 이후 인수들에 대응되는데, 0은 이후 인수들 중 첫 번째, 1은 두 번째 등입니다. 서식 문자열의 자리 표시자 숫자는 숫자 순서일 필요가 없습니다:

```csharp
Console.WriteLine("{2} equals {0} times {1}", A, B, A * B);
```

특정 자리 표시자 숫자를 반복할 수 있습니다:

```csharp
Console.WriteLine("{0} times {0} equals {1}", A, A * A);
```

자리 표시자 숫자를 건너뛸 수 있습니다. 다음 경우, 변수 C, D, E는 무시되고 표시되지 않습니다:

```csharp
Console.WriteLine("{1} times {2} equals {4}", C, A, B, D, A * B, E);
```

유일한 제한은 이후 인수의 개수가 가장 높은 자리 표시자 숫자보다 커야 한다는 것입니다.

서식 문자열 안에 중괄호를 표시해야 한다면, 중괄호 쌍을 사용합니다. `{{` 또는 `}}`는 표시 가능한 기호로 해석됩니다.

개별 인수의 서식을 제어하려면, 자리 표시자 숫자 뒤에 콜론과 `ToString` 메서드에 전달할 것과 같은 서식 문자열을 붙입니다:

```csharp
Console.WriteLine("{0:N2} times {1:N2} equals {2:N4}", A, B, A * B);
```

기본적으로 이 문장은 다음과 동등합니다:

```csharp
Console.WriteLine(A.ToString("N2") + " times " + B.ToString("N2") +
                  " equals " + (A * B).ToString("N4"));
```

`ToString`에서 반환된 문자열에 허용되는 필드의 폭도 제어할 수 있습니다. 자리 표시자 숫자 뒤에 쉼표와 문자 단위의 필드 폭을 붙여서 이렇게 합니다:

```csharp
Console.WriteLine("{0,5:N2} times {1,5:N2} equals {2,10:N4}", 
                  A, B, A * B);
```

여기서 나타내는 것은 최소 필드 폭입니다. 메서드는 `ToString`의 결과를 자르지 않습니다. 이 예에서 A와 B는 최소 5자 폭의 필드에 표시되고, 곱은 10자 폭으로 표시됩니다. 숫자는 필드에서 오른쪽 정렬되고, 왼쪽을 채우는 데 공백이 사용됩니다. 왼쪽 정렬을 위해서는 음수 필드 폭을 사용합니다:

```csharp
Console.WriteLine("{0,-5:N2} times {1,-5:N2} equals {2,-10:N4}", 
                  A, B, A * B);
```

이 필드 폭은 여러 행을 표시할 때 열에 숫자를 정렬하는 데 유용합니다.

보았듯이, 개별 클래스와 구조체의 `ToString` 메서드가 서식 작업의 대부분을 담당합니다. 나머지는 사실 `Console.WriteLine`이 처리하지 않습니다. 서식 문자열을 사용하면, `Console.WriteLine`은 그 작업을 `String.Format`이라는 이름의 또 다른 정적 메서드에 넘깁니다. `Console.WriteLine`이 C#판 `printf`라면, `String.Format`은 C#판 `sprintf`입니다.

그래서 남은 평생 콘솔 프로그램을 다시는 작성하지 않더라도, 여러분은 아마 표시를 위한 객체 서식화에 `String.Format`을 여전히 사용하게 될 것입니다.

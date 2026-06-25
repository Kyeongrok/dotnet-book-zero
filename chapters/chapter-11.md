# 11장. 메서드와 필드 (Methods and Fields)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 11장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 11`)를 그대로 옮겼습니다.

프로그램이 실행되는 동안 특정 코드 블록을 여러 번 실행해야 할 때, 그것을 루프에 넣는 것이 흔합니다. 같은 코드 블록을 프로그램의 다른 부분에서 실행해야 한다면, 그것을 여러 언어에서 서브루틴(subroutine)이나 함수(function)라고 불리지만 C#에서는 메서드(method)라고 부르는 단위로 분리하는 것이 흔합니다. 모든 C# 프로그램은 `Main`이라는 이름의 메서드를 담아야 합니다. 가장 사소한 것을 제외한 모든 C# 프로그램은 추가 메서드도 담습니다.

예를 들어, 사용자에게 어떤 정보 — 아마도 이름(first name), 성(last name), 나이(age) — 를 입력하도록 요청하는 프로그램을 작성해야 한다고 가정해 봅시다. 세 항목 각각은 "Enter your first name." 같은 프롬프트를 표시하기 위한 `Console.Write` 호출을 필요로 합니다. 세 항목 각각은 사용자가 입력하는 정보를 얻기 위한 `Console.ReadLine` 호출을 필요로 합니다. 다음은 모든 것을 `Main` 메서드에 넣는 접근법입니다.

**Interrogation1.cs**

```csharp
//-----------------------------------------------
// Interrogation1.cs (c) 2006 by Charles Petzold
//-----------------------------------------------
using System;

class Interrogation1
{
    static void Main()
    {
        Console.Write("Enter your first name: ");
        string strFirstName = Console.ReadLine();

        Console.Write("Enter your last name: ");
        string strLastName = Console.ReadLine();

        Console.Write("Enter your age: ");
        string strAge = Console.ReadLine();

        Console.WriteLine();
        Console.WriteLine("First name: " + strFirstName);
        Console.WriteLine("Last name: " + strLastName);
        Console.WriteLine("Age: " + strAge);
    }
}
```

물론, 실제 프로그램에서는 나이가 문자열에 저장되지 않을 것입니다. 정수로 저장될 것이고, 이는 `Int32.Parse` 호출이 있을 것이라는 뜻이지만, 여기서는 단순하게 유지하려 합니다.

프롬프트를 표시하기 위해 `Console.Write`를 세 번 호출하고 사용자가 입력하는 것을 얻기 위해 `Console.ReadLine`을 세 번 호출하는 대신, `Main` 메서드가 또 다른 메서드를 세 번 호출하는 것이 더 편리할 것입니다. 아마 이 메서드는 `GetInfo`라고 불립니다. `Main`의 첫 부분은 다음과 비슷하게 단순화될 수 있습니다:

```csharp
string strFirstName = GetInfo("Enter your first name: ");
string strLastName = GetInfo("Enter your last name: ");
string strAge = GetInfo("Enter your age: ");
```

다음은 궂은일을 하는 `GetInfo` 메서드입니다:

```csharp
static string GetInfo(string strPrompt)
{
    Console.Write(strPrompt);
    string strReturn = Console.ReadLine();
    return strReturn; 
}
```

`Main`처럼, `GetInfo` 메서드도 `static`이어야 합니다. (비정적(non-static) 메서드는 13장에서 등장합니다.) `static` 키워드 뒤에는 `string`이 오는데, 이것은 `GetInfo` 메서드의 반환 형식입니다. 메서드가 `void` 외의 반환 형식을 갖는다면, 메서드 안의 모든 코드 경로는 적절한 형식의 객체를 반환하는 `return` 문으로 끝나야 합니다. (`void` 반환 형식을 가진 메서드는 메서드 실행을 끝내기 위해 `return` 문만 단독으로 가질 수 있습니다.) 매개변수도 문자열이며, 메서드 안에서 `strPrompt`라고 불립니다.

`GetInfo` 메서드는 프롬프트를 표시하고, `Console.ReadLine`의 반환값을 `strReturn`에 저장한 다음 그것을 반환합니다. C와 C++에서처럼, 반환값은 괄호 안에 있을 필요가 없지만, 많은 프로그래머가 괄호를 사용하는 경향이 있습니다:

```csharp
return (strReturn);
```

`strReturn` 변수는 `GetInfo`에 지역적이며, 선언 후 `GetInfo` 안에서만 보입니다. 마지막 두 문장을 합치고 `strReturn` 변수를 완전히 없애 메서드를 조금 단순화할 수 있습니다:

```csharp
return Console.ReadLine();
```

각 프롬프트를 콜론으로 끝내고 싶은지 아직 확실하지 않을 수 있습니다. 아마 작은 화살표로 바꾸고 싶을 수도 있다고 생각할 수 있습니다. 그 경우, `GetInfo`의 첫 문장을 다음과 같이 작성할 수 있습니다:

```csharp
Console.Write(strPrompt + ": ");
```

그리고 `GetInfo`를 다음과 같이 호출합니다:

```csharp
string strFirstName = GetInfo("Enter your first name");
```

다음은 이 변경 사항이 반영된 전체 프로그램입니다.

**Interrogation2.cs**

```csharp
//-----------------------------------------------
// Interrogation2.cs (c) 2006 by Charles Petzold
//-----------------------------------------------
using System;

class Interrogation2
{
    static void Main()
    {
        string strFirstName = GetInfo("Enter your first name");
        string strLastName = GetInfo("Enter your last name");
        string strAge = GetInfo("Enter your age");

        ShowInfo(strFirstName, strLastName, strAge);
    }
    static string GetInfo(string strPrompt)
    {
        Console.Write(strPrompt + ": ");
        return Console.ReadLine();
    }
    static void ShowInfo(string strFirstName, string strSurName, 
                         string strYearsOld)
    {
        Console.WriteLine("First name: " + strFirstName);
        Console.WriteLine("Last name: " + strSurName);
        Console.WriteLine("Age: " + strYearsOld);
    }
}
```

정보를 표시하는 `ShowInfo`라는 두 번째 메서드도 추가했습니다. `ShowInfo`가 `Main`에서 한 번만 호출되지만, 그렇다고 그것이 별도의 메서드가 되는 것을 반드시 막지는 않습니다. `ShowInfo`는 세 개의 매개변수를 갖지만 반환값은 `void`입니다.

클래스 안의 메서드 순서는 상관없습니다. 메서드는 참조되기 전에 선언될 필요가 없습니다.

`ShowInfo`의 두 매개변수는 `Main`에 정의된 문자열 변수와 약간 다른 이름을 갖습니다. 그것들이 같든 다르든 상관없습니다. `Main`에 정의된 변수는 `ShowInfo`에서 보이지 않고, `ShowInfo` 매개변수는 `Main`에서 보이지 않습니다.

`GetInfo`와 `ShowInfo` 모두 `static`입니다. `Main` 메서드는 이 메서드들을 이름만으로 참조할 수 있지만, 메서드 이름 앞에 클래스 이름을 붙일 수도 있습니다:

```csharp
string strFirstName = Interrogation2.GetInfo("Enter your first name");
```

`ShowInfo`는 표시해야 할 각 항목에 대한 매개변수를 가집니다. 얻는 정보 목록에 더 많은 항목을 추가하기 시작하기 전까지는 이 접근법에 정말로 잘못된 점이 없습니다. 새 항목마다 물론 또 다른 문자열 변수와 또 다른 `GetInfo` 호출이 필요하고, 새 항목을 표시하기 위해 `ShowInfo`에 줄을 추가해야 합니다. 또한 `ShowInfo`에 또 다른 매개변수를 추가해야 하는데, 이는 메서드 자체와 그 메서드 호출을 바꿔야 한다는 뜻입니다.

그리고 사용자에게 스무 개의 정보를 요청하는 지점에 이르면 어떻게 될까요? `ShowInfo`에 스무 개의 인수가 있어야 하고, `ShowInfo` 호출이 모든 인수를 올바른 순서로 갖도록 매우 주의해야 합니다.

또 다른 접근법은 사용자의 응답을 필드로 저장하는 것입니다. 알다시피, 필드는 메서드 안에 정의되지 않는다는 점을 제외하면 지역 변수처럼 보입니다. 그것들은 클래스 안이지만 모든 메서드 바깥에 정의되며, 클래스의 어떤 메서드에서든 접근할 수 있습니다.

**Interrogation3.cs**

```csharp
//-----------------------------------------------
// Interrogation3.cs (c) 2006 by Charles Petzold
//-----------------------------------------------
using System;

class Interrogation3
{
    static string strFirstName, strLastName, strAge;

    static void Main()
    {
        strFirstName = GetInfo("Enter your first name");
        strLastName = GetInfo("Enter your last name");
        strAge = GetInfo("Enter your age");

        ShowInfo();
    }
    static string GetInfo(string strPrompt)
    {
        Console.Write(strPrompt + ": ");
        return Console.ReadLine();
    }
    static void ShowInfo()
    {
        Console.WriteLine();
        Console.WriteLine("First name: " + strFirstName);
        Console.WriteLine("Last name: " + strLastName);
        Console.WriteLine("Age: " + strAge);
    }
}
```

`Interrogation3` 클래스 맨 위에 선언된 `string` 형식의 세 필드에 주목하십시오. 필드를 클래스 맨 위에 두는 것이 흔하지만, 그것들이 거기 있을 필요는 없습니다. 모든 메서드 뒤 클래스 맨 아래에 있어도 되고, 두 메서드 사이에 있어도 되고, 메서드들 사이에 흩어져 있어도 됩니다.

이제 `ShowInfo`는 매개변수가 없고, `ShowInfo`의 세 문장은 `Main` 메서드에서 설정된 필드를 참조합니다. 추가 항목마다 세 가지 변경이 필요합니다. 새 필드, 새 `GetInfo` 호출, 그리고 `ShowInfo`의 새 줄입니다.

프롬프트 끝의 콜론에 대해 아직 확신이 없지만, 그것을 바꾸면 `ShowInfo`의 세 문장도 마찬가지로 바꾸고 싶을 것임을 압니다. 이 문자 시퀀스를 단 한 번만 정의하고 필요한 곳마다 사용하면 좋을 것입니다. 그것도 필드로 만들 수 있습니다:

```csharp
static string strDelimiter = ": ";
```

그런 다음 `GetInfo`의 `Console.Write` 문장과 `ShowInfo`의 세 문장을 다음과 같이 바꿀 수 있습니다:

```csharp
Console.WriteLine("First name" + strDelimiter + strFirstName);
```

이것은 꽤 좋지만, 고려해 볼 또 다른 변경이 있습니다. `strDelimiter`라는 이름의 필드는 프로그램이 실행되는 동안 절대 바뀌지 않습니다. 사실, 그것이 절대 바뀌지 않도록 확실히 하고 싶습니다. 여러분 자신(또는 다른 누군가)이 프로그램을 수정하면서 무심코 `strDelimiter`를 바꾸는 코드를 추가하는 것을 막고 싶습니다. 이를 하는 한 가지 방법은 `readonly`라는 이름의 한정자(modifier)를 추가하는 것입니다:

```csharp
static readonly string strDelimiter = ": ";
```

`static`과 `readonly` 키워드의 순서는 상관없지만, 둘 다 필드의 형식(`string`) 앞에 와야 합니다. `readonly` 한정자가 있으면, `strDelimiter`의 값을 바꾸려는 어떤 코드든 C# 컴파일러가 오류로 표시합니다. (전적으로 사실은 아닙니다. 17장에서 보겠지만 생성자는 값을 바꿀 수 있습니다.)

또 다른 가능성은 이것입니다:

```csharp
const string strDelimiter = ": ";
```

상수는 선언문에서 초기화되어야 합니다. `const`는 암묵적으로 정적입니다.

`const`와 `static readonly` 사이에는 큰 차이가 있습니다. `const`는 컴파일 중에 평가되고 그 값이 사용되는 곳마다 대체됩니다. `static readonly` 필드는 런타임에 평가됩니다. 하지만 실무에서는 거의 같습니다.

C와 C++에서는 지역 변수를 `static`으로 정의할 수 있고, 그 변수는 함수 호출 사이에 값을 유지합니다. 그 옵션은 C#에서 사용할 수 없습니다. 다만 지역 `const`는 가질 수 있는데, 이는 가시성이 메서드로 제한된 상수입니다. 하지만 `readonly` 한정자는 필드에만 적용 가능하며 지역 변수에는 사용할 수 없습니다.

C++에서처럼 C#에서도 같은 이름의 여러 메서드를 가질 수 있습니다. 이것을 오버로드(overload)라고 합니다. 이 여러 메서드는 인수의 개수가 다르거나 형식이 다른 인수를 가짐으로써 구별되어야 합니다. C#에서는 같은 클래스에 같은 이름이면서 반환 형식만 다른 두 메서드를 가질 수 없습니다.

다음은 매개변수가 있는 버전의 `GetInfo`를 호출하는 매개변수 없는 `GetInfo` 메서드를 가진 또 다른 버전의 Interrogation 프로그램입니다:

**Interrogation4.cs**

```csharp
//-----------------------------------------------
// Interrogation4.cs (c) 2006 by Charles Petzold
//-----------------------------------------------
using System;

class Interrogation4
{
    const string strDelimiter = ": ";
    static string strFirstName, strLastName, strAge;

    static void Main()
    {
        GetInfo();
        ShowInfo();
    }
    static void GetInfo()
    {
        strFirstName = GetInfo("Enter your first name");
        strLastName = GetInfo("Enter your last name");
        strAge = GetInfo("Enter your age");
    }
    static string GetInfo(string strPrompt)
    {
        Console.Write(strPrompt + strDelimiter);
        return Console.ReadLine();
    }
    static void ShowInfo()
    {
        Console.WriteLine();
        Console.WriteLine("First name" + strDelimiter + strFirstName);
        Console.WriteLine("Last name" + strDelimiter + strLastName);
        Console.WriteLine("Age" + strDelimiter + strAge);
    }
}
```

때때로 어떤 오버로드 메서드를 호출할지 선택하는 것이 C# 컴파일러에게 까다로울 수 있습니다. 예를 들어, 같은 이름의 두 메서드가 있는데 하나는 `long` 매개변수를, 다른 하나는 `double` 매개변수를 갖는다고 가정해 봅시다. 어떤 코드가 `int` 인수로 그 메서드를 호출합니다. C#은 어떤 메서드를 선택할까요? 오버로드 해결(overload resolution)은 C# Language Specification §7.4.2에 설명되어 있습니다.

이 Interrogation 일련의 프로그램들의 다음 단계는 `strFirstName`, `strLastName`, `strAge`라는 인스턴스 필드를 가진 `Person`이라는 새 클래스를 정의하고 객체 지향 프로그래밍으로 곧장 뛰어드는 것일 수 있습니다. 하지만 그것은 한두 장 더 미뤄 두고, 메서드와 관련된 다른 몇 가지 문제를 탐구해 봅시다.

메서드에 대한 인수는 보통 값으로 전달(passed by value)되는데, 이는 다음 프로그램이 55가 아니라 22를 표시한다는 뜻입니다:

**PassByValue.cs**

```csharp
//--------------------------------------------
// PassByValue.cs (c) 2006 by Charles Petzold
//--------------------------------------------
using System;

class PassByValue
{
    static void Main()
    {
        int i = 22;
        AlterInteger(i);
        Console.WriteLine(i);
    }
    static void AlterInteger(int i)
    {
        i = 55;
    }
}
```

`AlterInteger` 같은 메서드가 실행 중일 때, 그 스택에는 메서드의 모든 매개변수(이 경우 `int` 하나)와 모든 지역 변수(이 경우 없음)를 위한 공간이 들어 있습니다. `AlterInteger`가 `Main`에서 호출될 때, `AlterInteger`에 전달된 인수의 복사본이 `AlterInteger`가 사용하도록 스택에 저장됩니다. `AlterInteger`는 `Main`이 참조하는 정수가 아니라 그 정수의 복사본을 참조합니다.

하지만 숫자나 다른 객체를 메서드에 참조로 전달(passed by reference)하여, 메서드 안에서 객체에 가한 변경이 메서드가 끝난 후의 값에 반영되기를 원하는 경우가 있습니다.

다음 프로그램에서 시연하듯이 `ref` 키워드를 사용하여 이를 할 수 있습니다. 이 프로그램은 55를 표시합니다.

**PassByReference.cs**

```csharp
//------------------------------------------------
// PassByReference.cs (c) 2006 by Charles Petzold
//------------------------------------------------
using System;

class PassByReference
{
    static void Main()
    {
        int i = 22;
        AlterInteger(ref i);
        Console.WriteLine(i);
    }
    static void AlterInteger(ref int i)
    {
        i = 55;
    }
}
```

`ref` 키워드가 메서드 선언과 메서드 호출 양쪽에서 필요하다는 것에 주목하십시오. 이 이중 요건은 프로그래머인 여러분이 실수하는 것을 막기 위한 것입니다.

`AlterInteger` 안에서 스택에는 정수 자체가 아니라 참조가 들어 있습니다. 그 참조는 `Main`의 원래 정수에 대한 것입니다.

C# 언어는 `out`이라는 이름의 비슷한 키워드도 지원합니다. (6장의 `Math.DivRem` 메서드에서 `out`을 보았습니다. 12장의 `TryParse` 메서드에서 다시 보게 됩니다.) 중간 언어로 컴파일되면, `ref`와 `out` 키워드는 동일합니다. 하지만 `ref`를 사용할 때, C# 컴파일러는 참조를 사용하는 변수가 이미 초기화되어 있을 것을 요구합니다. `out`을 사용할 때는 변수가 초기화되어 있을 필요가 없습니다.

예를 들어, 앞 프로그램에서

```csharp
int i = 22;
```

를

```csharp
int i;
```

로 바꾸면, 메서드가 호출될 때 변수가 초기화되지 않았기 때문에 프로그램은 더 이상 컴파일되지 않습니다. `ref`의 두 출현을 `out`으로 바꾸면, C#은 기꺼이 코드를 컴파일합니다. 하지만 이제 `AlterInteger`를 다음과 같이 바꿔 보십시오:

```csharp
static void AlterInteger(out int i)
{
    i += 33;
}
```

이것은 이제 C# 컴파일러에게 받아들여지지 않는데, 메서드의 본문이 메서드가 호출되기 전에 매개변수가 이미 설정되었음을 암시하기 때문입니다.

`ref`나 `out` 키워드를 사용하지 않으면, 메서드에 대한 인수는 값으로 전달됩니다. 본질적으로, 객체의 복사본이 만들어져 메서드가 사용하도록 스택에 놓입니다. 이 객체가 참조 형식(즉, 배열이나 클래스의 인스턴스)이라면 메서드가 사용하도록 참조의 복사본이 만들어집니다.

그래서 매개변수가 참조 형식이라면, 다음 프로그램이 시연하듯이 메서드에 전달되는 값은 사실 참조입니다.

**PassArrayByValue.cs**

```csharp
//-------------------------------------------------
// PassArrayByValue.cs (c) 2006 by Charles Petzold
//-------------------------------------------------
using System;

class PassArrayByValue
{
    static void Main()
    {
        int[] arr = new int[10];
        arr[0] = 22;
        AlterInteger(arr);
        Console.WriteLine(arr[0]);
    }
    static void AlterInteger(int[] arr)
    {
        arr[0] = 55;
    }
}
```

이 프로그램은 정수 배열을 생성하고 첫 번째 요소를 22로 설정합니다. 그런 다음 이 배열을 `AlterInteger`에 전달합니다. 하지만 그렇다고 전체 배열이 스택에 복사된다는 뜻은 아닙니다. 배열은 참조이므로, `AlterInteger` 메서드가 사용하도록 그 참조의 복사본만 만들어집니다. 참조의 복사본이지만, 두 참조 모두 같은 힙 메모리에 접근합니다. `AlterInteger`는 원래 배열의 요소를 바꿀 수 있습니다. 프로그램은 55를 표시합니다.

이제 `AlterInteger`의 맨 아래에 다음 문장을 추가하십시오:

```csharp
arr = null;
```

프로그램은 여전히 이전처럼 작동합니다. 메서드는 자신의 `arr` 참조 복사본만 `null`로 설정하므로, `Main`은 여전히 원래 `arr` 참조를 가지고 있고 나쁜 일은 일어나지 않습니다.

이제 메서드 매개변수에 `ref` 키워드를 추가하고 어떤 일이 일어나는지 봅시다.

**PassArrayByReference.cs**

```csharp
//-----------------------------------------------------
// PassArrayByReference.cs (c) 2006 by Charles Petzold
//-----------------------------------------------------
using System;

class PassArrayByReference
{
    static void Main()
    {
        int[] arr = new int[10];
        arr[0] = 22;
        AlterInteger(ref arr);
        Console.WriteLine(arr[0]);
    }
    static void AlterInteger(ref int[] arr)
    {
        arr[0] = 55;
        arr = new int[5];
    }
}
```

이제 `Main`에 선언된 `arr` 참조 자체가 참조로 전달되므로, 메서드는 배열의 요소뿐만 아니라 `Main`의 `arr` 자체를 바꿀 수 있습니다. 메서드는 `arr`을 새 배열로 설정하고, 새로 할당된 배열의 각 요소는 초기화된 값 0을 갖습니다. 프로그램은 숫자 0을 표시합니다.

C#에서 값 형식과 참조 형식의 차이는 익숙해지는 데 시간이 좀 걸릴 수 있습니다. 실험을 권장합니다. 이 주제는 16장에서 더 탐구하겠습니다.

앞 두 프로그램은 전체 배열을 메서드에 전달할 수 있음을 시연합니다. 그러면 메서드는 `Length` 속성으로 배열의 크기를 알아내고 배열 요소를 검사하거나 바꿀 수 있습니다. 하지만 다음 프로그램이 시연하듯이, 배열 매개변수로 선언된 메서드는 `params` 키워드로 조금 더 다재다능해질 수 있습니다.

**PassParamsArray.cs**

```csharp
//------------------------------------------------
// PassParamsArray.cs (c) 2006 by Charles Petzold
//------------------------------------------------
using System;

class PassParamsArray
{
    static void Main()
    {
        int[] arr = { 22, 33, 55, 100, 10, 2 };
        Console.WriteLine(AddUpArray(arr));
        Console.WriteLine(AddUpArray(22, 33, 55, 100, 10, 2));
    }
    static int AddUpArray(params int[] arr)
    {
        int sum = 0;

        foreach (int i in arr)
            sum += i;

        return sum;
    }
}
```

`params` 키워드가 없으면, 메서드는 정수 배열인 인수를 받아 요소를 더하고 합을 반환할 수 있습니다. `params` 키워드가 있으면 또 다른 옵션이 가능해집니다. (두 번째 `WriteLine`의) 두 번째 `AddUpArray` 호출이 시연하듯이, 정수 목록을 그냥 메서드에 전달할 수 있습니다.

무대 뒤에서, 정수 목록은 배열로 만들어지므로 가변 인수 목록을 제공하는 데 분명히 성능 이점은 없습니다. 메서드에는 `params` 매개변수가 하나를 넘으면 안 되고, 그것은 마지막 매개변수여야 합니다. 이 규칙들이 없으면 생길 수 있는 혼란을 생각해 보면 이 규칙들은 명백합니다.

`Console.WriteLine`과 `String.Format`의 가장 일반화된 형태는 서식 문자열 뒤의 객체 목록에 `params` 매개변수를 사용합니다. 두 클래스 모두 서식 문자열 뒤에 한 개, 두 개, 또는 세 개의 객체를 가진 메서드도 제공하여, 단 몇 개의 항목만 서식화될 때 무대 뒤의 배열 생성을 막습니다.

다뤘듯이, 메서드가 실행을 시작하면 메서드의 모든 지역 변수를 위한 공간이 스택에 예약됩니다. 배열의 경우, 스택에 필요한 공간의 양은 참조의 크기입니다. 배열 선언이 요소 초기화도 포함하면, 컴파일러는 힙에서 메모리를 할당하고 배열의 모든 요소 값을 하나씩 초기화하는 코드를 생성합니다.

배열이 `Main`에 선언되면, 배열 생성과 초기화는 프로그램이 시작할 때 한 번 일어납니다. 하지만 배열이 다른 메서드에 있다고 가정해 봅시다. 다음은 1 기반 월(month)과 일(day) 매개변수를 기반으로 연중 일수(day-of-year) 값을 계산하는(윤년 무시) 작은 메서드입니다:

```csharp
static int DayOfYear(int month, int day)
{
    int[] daysCumulative = { 0, 31, 59, 90, 120, 151,
                             181, 212, 243, 273, 304, 334 };

    return cumulativeDays[month - 1] + day;
}
```

예를 들어 식 `DayOfYear(5, 10)`은 5월 10일의 연중 일수 값, 즉 130을 반환합니다.

프로그램이 파일을 처리하면서 이 메서드를 수백, 수천, 심지어 수백만 번 호출하고 있을 수 있습니다. `DayOfYear` 메서드가 호출될 때마다 매번 배열이 힙에서 할당되고 초기화되어야 합니다. 메서드가 종료된 후, 힙에서 할당된 메모리 블록은 더 이상 참조되지 않고 가비지 컬렉션 대상이 됩니다.

이 전체 과정은 일종의 상수 배열을 외치는 것처럼 보입니다. 하지만 `const`를 사용하여 배열을 선언할 수 없습니다. 상수는 컴파일 시점에 사용 가능한 값으로만 설정될 수 있습니다. 배열은 `new` 연산을 필요로 하고, `new` 연산은 런타임에 일어납니다.

하지만 할 수 있는 것은, 배열을 `static`으로 정의하는 것인데, 이는 그것이 한 번만 초기화된다는 뜻입니다. 그러나 그러면 배열을 그것이 사용되는 메서드 안에 둘 수 없습니다. 배열은 필드여야 합니다.

다음 프로그램은 두 개의 `DayOfYear` 메서드를 정의하는데, 하나는 메서드 안에서 배열을 사용하고, 다른 하나는 메서드 바깥의 정적 배열을 사용합니다. 프로그램은 또한 난수를 생성하기 위해 `Random` 클래스를, 1천만 번의 계산이 일어나는 데 걸리는 시간을 측정하기 위해 `Stopwatch` 클래스를 사용합니다.

이 프로젝트의 `Stopwatch` 클래스는 `System.Diagnostics` 네임스페이스에 있으며, `System` 어셈블리(`System.dll`)에 있으므로 그 라이브러리에 대한 참조가 필요합니다. Visual Studio의 Solution Explorer에서 References를 마우스 오른쪽 버튼으로 클릭하고 메뉴에서 Add Reference를 선택한 다음 System을 찾으십시오.

**TestArrayInitialization.cs**

```csharp
//--------------------------------------------------------
// TestArrayInitialization.cs (c) 2006 by Charles Petzold
//--------------------------------------------------------
using System;
using System.Diagnostics;

class TestArrayInitialization
{
    const int iterations = 10000000;

    static int[] daysCumulativeDays = { 0, 31, 59, 90, 120, 151,
                                    181, 212, 243, 273, 304, 334 };
    
    public static void Main()
    {
        Stopwatch watch = new Stopwatch();
        Random rand = new Random();

        watch.Start();

        for (int i = 0; i < iterations; i++)
            DayOfYear1(rand.Next(1, 13), rand.Next(1, 29));

        watch.Stop();
        Console.WriteLine("Local array:  " + watch.Elapsed);

        watch.Reset();
        watch.Start();

        for (int i = 0; i < iterations; i++)
            DayOfYear2(rand.Next(1, 13), rand.Next(1, 29));

        watch.Stop();
        Console.WriteLine("Static array: " + watch.Elapsed);
    }

    static int DayOfYear1(int month, int day)
    {
        int[] daysCumulative1 = { 0, 31, 59, 90, 120, 151,
                                 181, 212, 243, 273, 304, 334 };

        return daysCumulative1[month - 1] + day;
    }

    static int DayOfYear2(int month, int day)
    {
        return daysCumulativeDays[month - 1] + day;
    }
}
```

메서드 안에 정의된 배열은 여러분이 예상하는 것보다 빠릅니다. 다행히 배열 초기화는 최적화되어 있으므로, 지역적으로 사용되는 배열을 메서드 안에 두고 너무 걱정하지 않아도 됩니다.

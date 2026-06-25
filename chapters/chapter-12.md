# 12장. 예외 처리 (Exception Handling)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 12장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 12`)를 그대로 옮겼고, 코드 안의 설명 주석은 한국어로 번역했습니다.

C#은 구조적 예외 처리(structured exception handling)를 지원합니다. 경험했듯이, 예외(exception)는 런타임에 발생하며 `DivideByZeroException` 클래스 같은 클래스로 식별됩니다. 대부분의 기본 예외 클래스는 `System` 네임스페이스에서 찾을 수 있고, 일부는 C# Language Specification §16.4에 명시적으로 나열되어 있습니다. 종종 다양한 클래스, 메서드, 속성의 문서가 어떤 예외가 발생할 수 있는지 정확히 나타냅니다.

예를 들어, 정적 `Double.Parse` 메서드는 세 종류의 예외를 발생시킬 수 있다고 나타냅니다:

- 인수가 올바른 형식이 아니면 `FormatException`.
- 결과 숫자가 `Double.MinValue`보다 작거나 `Double.MaxValue`보다 크면 `OverflowException`.
- 메서드의 문자열 인수가 `null`이면 `ArgumentNullException`.

예를 들어, `Double.Parse`에 전달된 문자열 "5.45E400"은 지수가 너무 크기 때문에 `OverflowException`을 발생시킵니다.

이런 문제를 공통 언어 런타임(CLR)이 아니라 프로그램이 우아하게 처리하기를 원한다면, `Double.Parse` 호출을 `try` 블록으로 감쌀 수 있는데, 그 뒤에는 예외를 다루는 `catch` 절이 옵니다:

```csharp
double input;

try
{
    input = Double.Parse(Console.ReadLine());
}
catch
{
    Console.WriteLine("You typed an invalid number");
    input = Double.NaN;
}
```

`input` 변수가 `try` 블록 앞에 선언된 것에 주목하십시오. 그것이 `try` 블록 안에 선언되면 `try` 블록 바깥에서 사용할 수 없고 다른 곳에서 참조될 수 없습니다.

`Double.Parse`가 입력 문자열을 `double`로 변환하는 데 성공하면, 실행은 `catch` 블록 다음 문장에서 계속됩니다. `Parse`가 예외를 던지면 `catch` 블록이 그것을 잡습니다. `catch` 블록의 코드가 실행되고, 그런 다음 정상 실행이 `catch` 블록 다음 코드에서 재개됩니다. 이 특정 `catch` 블록은 메시지를 표시한 다음 `input`을 NaN으로 설정합니다. (선언문에서 `input`을 NaN으로 초기화하고 이 대입을 생략할 수도 있습니다.) 아마 `catch` 블록 다음 코드가 `input`의 값이 NaN인지 확인하고 사용자에게 숫자를 다시 입력하도록 요청할 것입니다.

사용자로부터 숫자 값을 읽는 실제 프로그램에서는, 다음 프로그램이 시연하듯이 `try`와 `catch` 블록을 `do` 루프에 넣고 `Parse`가 제대로 반환할 때까지 사용자에게 값을 다시 입력하도록 계속 요청할 것입니다.

**InputDoubles.cs**

```csharp
//---------------------------------------------
// InputDoubles.cs (c) 2006 by Charles Petzold
//---------------------------------------------
using System;

class InputDoubles
{
    static void Main()
    {
        double num = GetDouble("Enter the base: ");
        double exp = GetDouble("Enter the exponent: ");
        Console.WriteLine("{0} to the power of {1} is {2}",
                    num, exp, Math.Pow(num, exp));
    }
    static double GetDouble(string strPrompt)
    {
        double input = Double.NaN;

        do
        {
            Console.Write(strPrompt);

            try
            {
                input = Double.Parse(Console.ReadLine());
            }
            catch
            {
                Console.WriteLine();
                Console.WriteLine("You typed an invalid number!");
                Console.WriteLine("Please try again.");
                Console.WriteLine();
            }
        }
        while (Double.IsNaN(input));

        return input;
    }
}
```

`Parse`가 예외를 던지면, `Parse` 메서드가 보통 반환하는 방식으로 프로그램에 실제로 반환하지 않는다는 것을 인식하는 것이 중요합니다. 실행은 `Parse` 메서드 깊숙한 곳 어딘가에서 `catch` 절로 도약합니다. 이 프로그램에서, 선언문에서 `input`의 값을 초기화하지 않으면(또는 `Double.Parse`를 호출하기 전에 `input`을 명시적으로 어떤 값으로 설정하지 않으면), `input`은 `catch` 블록에서 초기화되지 않은 상태가 됩니다.

`InputDoubles` 프로그램의 `catch` 절은 일반 catch 절(general catch clause)로 알려져 있습니다. 그것은 `try` 블록에서 발생한 어떤 예외든 잡습니다. 대신 `catch` 절이 특정 종류의 예외에만 적용되도록 나타낼 수 있습니다. 예를 들어, 다음은 특정 `catch` 절을 포함하는 기본 `try` 문의 작은 변형입니다:

```csharp
try
{
    // 시도할 문장 또는 문장들
}
catch (System.Exception exc)
{
    // 오류 처리
}
```

`catch` 키워드 뒤에는 괄호와 변수 선언이 오는데, 이는 마치 메서드의 매개변수 목록처럼 보이게 합니다. `Exception`은 `System` 네임스페이스의 클래스이고(물론 `System`에 대한 `using` 지시문이 있다면 `System` 접두사를 생략할 수 있습니다), `exc`(원하는 대로 이름 지을 수 있음)는 `Exception` 형식의 객체로 선언됩니다. `catch` 블록 안에서, 이 `Exception` 객체를 사용하여 오류에 대한 더 많은 정보를 얻을 수 있습니다. 객체의 `Message` 속성을 다음과 같이 표시할 수 있습니다:

```csharp
Console.WriteLine(exc.Message);
```

`InputDoubles` 프로그램의 경우, `Message` 속성은 (예를 들어) 사용자가 숫자가 아니라 글자를 입력하면 다음 문자열이거나

```
Input string was not in a correct format.
```

또는 다음입니다:

```
Value was either too large or too small for a Double.
```

이 오류는 숫자가 너무 크거나 너무 작은 지수의 과학적 표기법으로 입력되면 발생할 수 있습니다. 여러분이 직접 만든 메시지보다 이런 메시지를 사용자에게 표시하는 것을 선호할 수도 있습니다.

`Exception` 객체를 다음과 같이 `WriteLine`에 직접 전달하면

```csharp
Console.WriteLine(exc);
```

사실상 `Exception` 클래스의 `ToString` 메서드를 호출하는 것인데, 이는 스택 추적(stack trace)을 포함한 상세 정보를 표시합니다. 이것은 프로그램 개발 중에 매우 유용합니다.

`Exception` 객체를 가진 `catch` 절이 특정 catch 절로 분류되지만, 사실 일반 catch 절만큼이나 일반적입니다. 그것은 모든 다양한 예외 클래스(예: `DivideByZeroException`과 `OverflowException`)가 `Exception`을 맨 위에 둔 클래스 계층 구조에 정의되어 있기 때문입니다. (사실, Jeff Richter가 *CLR via C#* 426~427쪽에서 언급하듯이, CIL 코드가 `Exception`에서 파생되지 않은 예외를 던지는 것도 가능합니다.)

앞에서 `Double.Parse`가 발생시킬 수 있는 다양한 예외를 나타냈습니다. 이 예외들 각각을 처리하는 방식에서 매우 구체적일 수 있습니다:

```csharp
try
{
    input = Double.Parse(Console.ReadLine());
}
catch (FormatException exc)
{
    // 형식 예외 처리
}
catch (OverflowException exc)
{
    // 오버플로 예외 처리
}
catch (ArgumentNullException exc)
{
    // 널 인수 예외 처리
}
catch (Exception exc)
{
    // 다른 모든 예외 처리 (있다면)
}
```

`catch` 절들은 예외와 일치하는 첫 번째 것을 찾기 위해 순서대로 검사됩니다. 마지막 `catch` 절은 대신 매개변수가 없는 일반 절일 수 있습니다. 어쨌든, 개별 종류의 예외를 검사한다면, 개별적으로 처리되지 않은 모든 예외를 처리하기 위해 끝에 일반 `catch` 절이나 `Exception`을 사용하는 `catch` 절을 항상 포함해야 합니다.

이 특정 예에서, 끝에서 두 번째 `catch` 절은 절대 실행되지 않아야 하는데, `Console.ReadLine`이 절대 `null`을 반환하지 않기 때문입니다. 하지만 작동하지 않는 `catch` 절을 포함하는 것은 결코 해롭지 않은데, 그것이 단지 다음 문장만 담고 있더라도 그렇습니다:

```csharp
Console.WriteLine("This statement should never be executed");
```

그런 메시지를 얼마나 자주 보게 되는지 놀라울 정도입니다!

이 예의 `try` 블록은 사실 두 개의 메서드 호출을 갖습니다. `Console.ReadLine`이 먼저 실행되고 그다음 `Double.Parse`입니다. `Console.ReadLine`은 세 종류의 예외를 발생시킬 수 있습니다:

- 입력 오류가 발생하면 `IOException`.
- 문자열 객체를 저장하기에 충분한 메모리가 없으면 `OutOfMemoryException`.
- 사용자가 입력한 문자 수가 `Int32.MaxValue`(2,147,483,647)보다 크면 `ArgumentOutOfRangeException`.

물론, `Console.ReadLine`이 이 세 예외 중 어느 것을 발생시킬 가능성은 극히 낮으며, 극도로 강박적인(또는 치명적으로 비관적인) 사람만이 모든 `Console.ReadLine` 문을 `try` 블록으로 감쌀 것입니다. 하지만 어떤 메모리 할당이든 예외를 발생시킬 수 있다는 점을 명심하는 것이 유용합니다.

`try` 문에서 사용할 수 있는 세 번째 절이 있는데, `finally` 절이라고 합니다. `finally` 절은 다음과 같이 모든 `catch` 절 뒤에 옵니다:

```csharp
finally
{
    // finally 블록의 문장들
}
```

`finally` 절의 문장들은 (예외가 던져지지 않으면) `try` 절의 실행 후나 관련 `catch` 절 후에 실행되는 것이 보장됩니다.

처음에는 `finally` 절이 필요해 보이지 않습니다. `try`와 `catch` 후에 코드를 실행하고 싶다면, 그냥 `catch` 절 자체 뒤에 두면 안 될까요?

답은 간단합니다. `try`나 `catch` 절이 제어를 호출 메서드로 반환하거나 (메서드가 `Main`이라면) 프로그램을 종료하는 `return` 문을 담을 수 있습니다. 그 경우, `try` 문의 마지막 `catch` 절 다음 문장들은 실행되지 않습니다. 바로 그곳에서 `finally` 절이 도움을 줍니다. `try`나 `catch` 절이 `return` 문을 담더라도, `finally` 절의 문장들은 관계없이 실행되는 것이 보장됩니다. 곧 설명할 `goto`나 `throw` 문으로 `try`나 `catch` 절을 빠져나가는 것도 가능합니다. 그 경우에도 `finally` 절의 문장들이 실행됩니다.

일반적으로 `finally` 절은 정리(clean up)에 사용합니다. 예를 들어 `finally` 절이 파일을 닫을 수 있습니다.

`try` 절 뒤에 `catch` 절 없이 `finally` 절을 두는 것도 가능합니다. 이 경우, 사용자는 프로그램이 예외를 처리하지 않은 것처럼 오류를 통지받지만, 프로그램이 종료되기 전에 `finally` 절이 실행됩니다.

예외를 잡는 것 외에, 예외를 던지는 방법도 알아야 합니다. 다양한 종류의 문제를 만날 수 있는 메서드를 작성한다면, 일반적으로 메서드가 이 문제들을 메서드 호출 코드에 통지하기 위해 예외를 던지기를 원할 것입니다. `throw` 문은 다음처럼 간단할 수 있습니다:

```csharp
throw;
```

하지만 이 단순한 형태의 `throw` 문은 예외를 다시 던지기 위해 `catch` 블록에서만 사용할 수 있습니다.

그렇지 않으면, 인수를 제공해야 하는데, 이는 `Exception` 클래스나 여러분이 직접 작성한 클래스를 포함하여 `Exception`에서 파생된 임의의 클래스의 인스턴스입니다. 다음은 가장 단순한 경우입니다:

```csharp
throw new Exception();
```

하지만 그것은 발생한 오류의 종류에 대해 불필요하게 모호합니다. 더 구체적인 예외 중 하나를 사용하려고 하십시오. 매우 자주 `System` 네임스페이스에서 원하는 것에 가까운 `Exception`의 후손을 발견할 수 있습니다. 예를 들어, 메서드에 문자열 매개변수가 있고 `null` 인수가 전달되면 메서드가 작동할 수 없다면, 아마 다음과 같은 코드를 갖게 될 것입니다:

```csharp
if (strInput == null)
    throw new ArgumentNullException();
```

문제를 일으킨 특정 메서드 매개변수를 나타내기 위해 `ArgumentNullException` 생성자에 문자열 인수를 전달할 수도 있습니다:

```csharp
throw new ArgumentNullException("Input string");
```

전달하는 그 문자열은 `catch` 절에서 예외 메시지의 일부가 됩니다. `Message` 속성이

```
Value cannot be null.
```

대신 다음이 됩니다:

```
Value cannot be null.
Parameter name: Input string
```

`throw` 문이 실행되자마자 메서드는 끝납니다. 더 이상의 코드는 실행되지 않습니다. `throw`가 `if` 문의 일부로 실행되면 `else` 절을 두는 것은 의미가 없습니다:

```csharp
if (strInput == null)
    throw new ArgumentNullException();
else
{
    // 예외가 던져지지 않으면 할 일
}
```

`throw`를 담은 `if` 문 뒤에 그냥 다른 코드를 둘 수 있습니다:

```csharp
if (strInput == null)
    throw new ArgumentNullException();

// 예외가 던져지지 않으면 할 일
```

부호 없는 정수를 위한 우리만의 `Parse` 메서드를 작성해 봅시다. 부호 없는 정수로 제한하면 음수 기호가 허용되지 않으므로 로직이 단순해집니다. 이 메서드는 보통의 `Parse` 메서드와 같은 세 가지 예외를 던집니다.

**MethodWithThrows.cs**

```csharp
//-------------------------------------------------
// MethodWithThrows.cs (c) 2006 by Charles Petzold
//-------------------------------------------------
using System;

class MethodWithThrows
{
    static void Main()
    {
        uint input;

        Console.Write("Enter an unsigned integer: ");

        try
        {
            input = MyParse(Console.ReadLine());
            Console.WriteLine("You entered {0}", input);
        }
        catch (Exception exc)
        {
            Console.WriteLine(exc.Message);
        }
    }
    static uint MyParse(string str)
    {
        uint result = 0;
        int i = 0;
 
        // 인수가 null이면 예외를 던진다.
        if (str == null)
            throw new ArgumentNullException();

        // 공백을 제거한다.
        str = str.Trim();

        // 적어도 한 문자가 있는지 확인한다.
        if (str.Length == 0)
            throw new FormatException(); 

        // 문자열의 모든 문자를 반복한다.
        while (i < str.Length)
        {
            // 다음 문자가 숫자가 아니면 예외를 던진다.
            if (!Char.IsDigit(str, i))
                throw new FormatException();

            // 다음 자릿수를 누적한다 ("checked"에 주목).
            result = checked(10 * result + (uint) str[i] - (uint) '0');

            i++;
        }
        return result;
    }
}
```

`MyParse` 메서드는 `String` 클래스의 `Trim` 메서드를 사용하여 공백을 잘라낸 다음 `while` 문을 사용하여 문자열의 모든 문자를 반복합니다. 문자가 `IsDigit` 테스트를 통과하면, 메서드는 `result`에 10을 곱하고 유니코드에서 숫자 값으로 변환된 새 자릿수를 더합니다. `MyParse`는 `OverflowException`을 명시적으로 던지지 않습니다. 대신 보통의 `OverflowException`을 생성하기 위해 계산을 `checked` 문에서 수행합니다. `Main` 메서드는 `MyParse`로 실험할 수 있게 해 주고, 그것이 던질 수 있는 어떤 예외든 잡습니다.

`Parse`가 분명히 예외 처리의 좋은 예를 제공하지만, 사실 대안이 있습니다. 모든 숫자 형식은 `TryParse`라는 이름의 메서드도 지원합니다. 이 메서드는 예외를 발생시키지 않습니다. 대신, 문자열이 성공적으로 파싱되었는지 나타내는 `bool`을 반환합니다. 성공하면, 숫자는 `out` 키워드를 사용하여 정의된 인수로 반환됩니다.

다음은 `TryParse`를 사용하도록 변환된 `InputDoubles` 프로그램입니다:

**InputDoublesWithTryParse.cs**

```csharp
//---------------------------------------------------------
// InputDoublesWithTryParse.cs (c) 2006 by Charles Petzold
//---------------------------------------------------------
using System;

class InputDoublesWithTryParse
{
    static void Main()
    {
        double num = GetDouble("Enter the base: ");
        double exp = GetDouble("Enter the exponent: ");
        Console.WriteLine("{0} to the power of {1} is {2}",
                    num, exp, Math.Pow(num, exp));
    }
    static double GetDouble(string strPrompt)
    {
        double input;
        Console.Write(strPrompt);

        while (!Double.TryParse(Console.ReadLine(), out input))
        {
            Console.WriteLine();
            Console.WriteLine("You typed an invalid number!");
            Console.WriteLine("Please try again: ");
            Console.WriteLine();
            Console.Write(strPrompt);
        }
        return input;
    }
}
```

`while` 문이 `Double.TryParse`의 반환값을 부울 인수로 사용하는 것에 주목하십시오. 또한 `TryParse` 메서드의 두 번째 인수가 `out` 키워드를 포함하는 것에 주목하십시오.

`TryParse` 메서드는 Windows Forms 같은 그래픽 환경에서 특히 편리합니다. 예를 들어, `btnOK`라는 이름의 OK 버튼과 사용자가 부동 소수점 숫자를 입력하는 `txtbox`라는 이름의 `TextBox`가 있는 대화 상자가 있다고 가정해 봅시다. `TextBox`에 `TextChanged` 이벤트 처리기를 설치하고 텍스트가 바뀔 때마다 다음 호출을 할 수 있습니다:

```csharp
btnOK.Enabled = Double.TryParse(txtbox.Text, out input);
```

따라서 `TextBox`에 적절한 입력이 있을 때까지 OK 버튼은 활성화조차 되지 않습니다.

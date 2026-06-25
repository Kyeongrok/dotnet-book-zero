# 8장. 선택과 반복 (Selection and Iteration)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 8장 한국어 번역

C#은 C와 C++에서 사용되는 것과 같은 선택(selection), 반복(iteration), 흐름 제어(flow control) 문을 지원하지만, 일반적으로 몇 가지 제약이 있습니다. 이 제약들은 심하지 않으며 일반적으로 흔한 코딩 버그를 피하도록 돕기 위한 것입니다. 이 장에서는 `if`, `else`, `switch`, `case`, `default`, `do`, `while`, `for`, `foreach`, `in`, `break`, `continue`, `goto` 키워드를 중심으로 한 문들을 다룹니다.

## 선택문 (Selection Statements)

기본 선택문은 `if`와 `else` 키워드와 관련됩니다. `if` 키워드 뒤에는 괄호 안의 부울(Boolean) 식이 와야 합니다. 부울 식이 `true`로 평가되면 뒤따르는 문이 실행됩니다:

```csharp
if (a < 5)
    b += 27;
```

괄호 안에 부울 식이 들어가야 한다는 요건은 흔한 C 버그의 한 부류 전체를 없앱니다. 거의 모든 C 및 C++ 프로그래머는 비교를 의도했는데 실수로 대입을 테스트 식으로 사용하는 흔한 함정에 빠진 적이 있습니다:

```csharp
if (a = 5)
```

C# 컴파일러는 이 문을 오류로 표시하는데, 아마 그렇게 해 주는 것에 감사하게 될 것입니다.

물론, 어떤 컴파일러도 프로그래머의 졸음으로부터 완전한 보호를 제공할 수는 없습니다. 제가 초기에 작성한 한 C# 프로그램에서, `trigger`라는 이름의 `bool` 변수를 정의했는데, 다음 문을 작성하는 대신

```csharp
if (trigger)
```

어떤 이유로 조금 더 명시적이고 싶어서 다음을 입력하려 했습니다:

```csharp
if (trigger == true)
```

그런데 대신 이렇게 입력하고 말았습니다:

```csharp
if (trigger = true)
```

`trigger`가 `bool`로 정의되어 있다면 이것은 C#에서 완벽하게 유효한 문이지만 분명히 제가 원한 것을 하지는 않았습니다.

둘 이상의 문이 실행되어야 한다면, 중괄호로 묶어 문장 블록(block)으로 그룹화할 수 있습니다:

```csharp
if (a < 5)
{
    b += 27;
    c = 0;
}
```

일부 프로그래머는 첫 번째 중괄호를 `if` 키워드가 있는 줄 끝에 두는 것을 선호하는데, 물론 그것도 허용됩니다.

`if` 문은 `else` 절을 포함할 수 있습니다:

```csharp
if (a < 5)
    b += 27;
else
    b -= 7;
```

`if`나 `else` 절 뒤에 단일 문이 오더라도, 일부 프로그래머는 단일 문을 중괄호로 묶는 것을 선호합니다.

```csharp
if (a < 5)
{
    b += 27;
}
else
{
    b -= 7;
}
```

`if` 문을 중첩할 수 있으며, `else` 절이 또 다른 전체 `if` 문으로만 구성되는 경우가 흔합니다:

```csharp
if (a < 5)
{
    …
}
else 
{
    if (a > 5)
    {
        …
    }
    else
    {
        …
    }
}
```

두 번째 `else` 절의 문들은 `a`가 5와 같을 때 실행되도록 의도되었습니다. 첫 번째 `else` 절 안의 `if` 문이 단일 문이기 때문에, 중괄호를 제거하고 두 번째 `if` 키워드를 첫 번째 `else`와 같은 줄로 옮길 수 있는데, 다음과 같은 흔한 형태입니다:

```csharp
if (a < 5)
{
    …
}
else if (a > 5)
{
    …
}
else
{
    …
}
```

중괄호와 중괄호 안의 문들을 블록(block)이라고 합니다. (C# Language Specification §8.2 참고.) 블록 안에서 새 변수를 선언할 수 있지만, 그것들은 그 블록과 모든 중첩된 블록 안에서만 보입니다.

부모 블록에 이미 선언된 것과 같은 이름의 변수를 선언할 수 없습니다. 예를 들면:

```csharp
int A;
...
{
    int A;    // 허용되지 않습니다!
    ...
}
```

두 번째 선언에 대한 오류 메시지는 다음과 같습니다: "이 범위에 'A'라는 지역 변수를 선언할 수 없습니다. 이미 'A'를 다른 것을 나타내는 데 사용 중인 '부모 또는 현재' 범위에서 'A'에 다른 의미를 부여하게 되기 때문입니다." 역시 이 제약은 흔한 버그를 피하는 데 도움이 됩니다.

하지만 형제(sibling) 블록에서 같은 이름의 변수를 선언하는 것은 허용됩니다:

```csharp
{
    int A;
    ...
}
...
{
    int A;    // 문제 없습니다!
    ...
}
```

C#의 `switch`와 `case` 구문에는 C에는 없는 제약이 있습니다. C와 C++에서는 다음과 같이 할 수 있습니다:

```csharp
switch(a)
{
case 3:
    b = 7;
                // C#에서는 폴 스루(fall through)가 허용되지 않습니다
case 4:
    c = 3;
    break;

default:
    b = 2;
    c = 4;
    break;
}
```

C나 C++에서, `a`가 3과 같은 경우 하나의 문이 실행된 다음 실행이 `a`가 4와 같은 경우로 빠져 내려갑니다(fall through). 그것이 여러분이 의도한 것일 수도 있고, 또는 `break` 문을 입력하는 것을 잊었을 수도 있습니다. 그런 버그를 피하도록 돕기 위해, C# 컴파일러는 오류를 보고합니다. C#은 case에 문이 없을 때에만 그 case가 다음 case로 빠져 내려가는 것을 허용합니다. 다음은 C#에서 허용됩니다:

```csharp
switch (a)
{
case 3:
case 4:
    b = 7;
    c = 3;
    break;

default:
    b = 2;
    c = 4;
    break;
}
```

폴 스루에 대한 제약을 보완하기 위해, C#은 한 case의 끝에서 `goto` 문을 사용하여 다른 case로 분기하는 것을 허용합니다. 다음은 앞에 보인 불법적인 `switch` 블록의 합법적인 C# 구현입니다:

```csharp
switch(a)
{
case 3:
    b = 7;
    goto case 4;
                
case 4:
    c = 3;
    break;

default:
    b = 2;
    c = 4;
    break;
}
```

`goto`가 대신 있다면 case 끝의 마지막 `break`는 필요 없습니다. `default` case로 분기할 수도 있습니다:

```csharp
switch(a)
{
case 1:
    b = 2;
    goto case 3;
                
case 2:
    c = 7;
    goto default;

case 3:
    c = 5;
    break;

default:
    b = 2;
    goto case 1;
}
```

`switch` 문의 식은 임의의 정수 형식, `char`, `string`, 또는 열거형으로 평가되어야 하며, case 레이블의 형식과 일치해야 합니다.

실제로 `switch` 문에서 문자열 변수를 사용하여 `case` 문의 리터럴 문자열과 비교할 수 있습니다:

```csharp
switch (strCity)
{
case "Boston":
    …
    break;

case "New York":
    …
    break;

case "San Francisco":
    …
    break;

default:
    …
    break;
}
```

물론, 이것은 바로 성능에 집착하는 C와 C++ 프로그래머를 움츠러들게 하는 종류의 것입니다. 그 모든 문자열 비교가 매우 효율적일 수는 없습니다. 사실, 문자열 인터닝(string interning, 프로그램에서 사용되는 모든 고유 문자열의 테이블을 포함하는 기법)이라고 알려진 기법 덕분에, 여러분이 생각하는 것보다 훨씬 빠릅니다.

## 반복문 (Iteration Statements)

C#은 또한 조건이 `true`인 동안 문장 그룹을 반복하기 위한 `while` 문을 지원합니다. 블록의 맨 위에서 조건을 테스트하거나

```csharp
while (a < 5)
{
    …
}
```

블록의 맨 아래에서 테스트할 수 있습니다:

```csharp
do
{
    …
}
while (a < 5);
```

`if` 문에서처럼, 괄호 안의 식은 `bool`로 평가되어야 합니다. 두 번째 예에서, 블록은 `a`의 값과 관계없이 적어도 한 번 실행됩니다.

`while`이나 `do` 블록은 `break` 문을 담을 수 있는데, 그 경우 실행은 `while`이나 `do` 블록 다음의 첫 번째 문으로 계속됩니다. 블록은 또한 `continue` 문을 담을 수 있는데, 이것은 나머지 문들을 건너뛰고 맨 위로 돌아갑니다.

`for` 문은 C와 C++에서와 같은 모습입니다:

```csharp
for (i = 0; i < 100; i++)
{
    …
}
```

괄호 안에서, 첫 번째 부분은 루프의 어떤 것보다도 먼저 실행되는 초기화자(initializer)입니다. 두 번째 부분은 부울 식입니다. 블록의 내용은 그 식이 `true`일 때에만 실행됩니다. 마지막 부분은 블록의 끝에서 실행됩니다. `A`, `B`, `C`가 식이라면, 다음 문은

```csharp
for (A; B; C)
{
    …
}
```

대략 다음과 동등합니다:

```csharp
A;
while (B)
{
    …
    C;
}
```

"대략"이라고 말하는 것은, `for` 블록이 블록의 나머지를 건너뛰고 다음 반복으로 시작하기 위한 `continue` 문을 담을 수 있기 때문입니다. 하지만 그 경우에도 `C` 식은 여전히 실행되는 반면, `while` 문에서는 그렇지 않을 것입니다. `for` 블록은 블록을 빠져나가기 위한 `break` 문을 담을 수 있습니다.

C++에서처럼, C# 프로그래머가 `for` 문에서 바로 반복 변수를 정의하는 것은 매우 흔합니다:

```csharp
for (float a = 0; a < 10.5f; a += 0.1f)
{
    …
}
```

변수 `a`는 `for` 문 안에서만 유효합니다.

C#이 C와 C++에서 물려받은 반복문에 더해진 편리한 추가 사항은 `foreach` 문인데, C#은 이것을 Visual Basic에서 가져왔습니다. 배열을 다루는 10장에서 `foreach`의 예를 몇 가지 보여 드리겠습니다. `foreach` 문은 다른 종류의 컬렉션, 그리고 문자열에서도 작동합니다. `str`이라는 이름의 문자열의 모든 문자를 각각 별도의 줄에 표시하고 싶다고 가정해 봅시다. `for` 루프로는 코드가 다음과 같습니다:

```csharp
for (int i = 0; i < str.Length; i++)
    Console.WriteLine(str[i]);
```

`foreach` 문은 상당히 더 간단합니다:

```csharp
foreach (char ch in str)
    Console.WriteLine(ch);
```

괄호는 `char` 형식인 `ch`라는 이름의 변수 정의로 구성됩니다. 이 변수는 배열이나 컬렉션의 요소 형식과 일치해야 합니다. 그 뒤에 `in` 키워드가 오고, 그다음에 요소들을 담은 변수가 옵니다. `foreach` 블록 안에서 `break`와 `continue` 문을 사용할 수 있습니다.

`foreach` 블록 안에서 반복 변수는 읽기 전용입니다. 이것은 문자열의 경우 다소 명백한데(어차피 문자열은 열거 가능하기 때문), 10장에서는 `foreach` 문을 사용하여 배열의 요소를 초기화할 수 없다는 것을 보게 됩니다.

`foreach` 문은 C# Language Specification §8.8.4에 힘들여 설명된 대로 특정 메서드를 지원하는 컬렉션을 필요로 합니다. 실용적인 의미에서, `foreach` 문은 `IEnumerable` 인터페이스를 구현하는 컬렉션에서 작동한다고 말할 수 있습니다.

## 점프문 (Jump Statements)

C# Language Specification §8.9는 점프문(jump statement)의 범주를 `break`, `continue`, `return`을 포함하는 것으로 정의합니다. `return`은 11장에서 더 자세히 다루겠습니다. 이 범주에는 12장에서 설명할 `throw`, 그리고 마지막으로 `goto`도 포함됩니다.

`switch` 문에서 `goto`를 사용하는 방법은 이미 보았습니다. 레이블(label)로 분기하기 위해 `goto`를 사용할 수도 있습니다. 레이블은 식별자 뒤에 콜론을 붙여 정의합니다:

```csharp
NowhereElseToGo:
```

다음 문으로 그 레이블의 문으로 분기할 수 있습니다:

```csharp
goto NowhereElseToGo;
```

레이블은 변수처럼 범위(scope)를 가지며, 레이블은 `goto` 문과 같은 블록이나 부모 블록에 있어야 합니다. 다시 말해, 블록의 한가운데로 점프할 수 없습니다. 블록 밖으로 점프할 수는 있지만, 블록 안으로는 점프할 수 없습니다.

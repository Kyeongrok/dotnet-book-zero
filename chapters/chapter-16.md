# 16장. 상등의 개념 (Concepts of Equality)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 16장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 16`)를 그대로 옮겼습니다.

`Date` 클래스를 계속하기 전에, 클래스(참조 형식)와 구조체(값 형식)의 차이를 더 깊이 탐구하는 것이 유용할 수 있습니다. 알다시피, C#은 상등 연산자(equality operator)

```csharp
A == B
```

와 부등 연산자(inequality operator)를 지원합니다:

```csharp
A != B
```

상등 연산자는 두 피연산자가 같으면 `true`를 반환하고, 부등 연산자는 두 피연산자가 같지 않으면 `true`를 반환합니다. 이 연산자들은 숫자 형식뿐만 아니라 `char`, `bool`, `string`에서도 작동합니다.

모든 클래스와 구조체는 `Equals`라는 이름의 메서드를 포함합니다. 이 메서드는 `System.Object` 클래스에 가상(virtual) 메서드로 정의됩니다:

```csharp
public virtual bool Equals(object obj)
```

이 메서드는 여러분이 정의하는 것을 포함한 다른 모든 클래스와 구조체에 상속됩니다. 두 문자열이 같은 문자열을 나타내는지 판단하기 위해 `Equals`를 사용할 수 있습니다. 비교는 대소문자를 구분합니다. 예를 들면:

```csharp
string str = "abc";
bool b1 = str.Equals("abc");
bool b2 = str.Equals("Abc");
```

이 코드에서 `b1`은 `true`로 설정되지만 `b2`는 `false`로 설정됩니다. 정수와도 `Equals`를 사용할 수 있습니다:

```csharp
int i1 = 55, i2 = 55;
bool b3 = i1.Equals(i2);
```

이 코드에서 `b3`은 `true`로 설정됩니다.

`Equals`는 다른 모든 클래스와 구조체에 상속되므로, 여러분이 직접 정의하는 클래스와 구조체에서 그것이 어떻게 작동하는지 보는 것이 도움이 됩니다. 다음은 아마도 2차원 좌표점을 나타내기 위해 `x`와 `y`라는 이름의 두 공개 필드를 담은 `PointClass`라는 작은 클래스입니다.

**PointClass.cs**

```csharp
//-------------------------------------------
// PointClass.cs (c) 2006 by Charles Petzold
//-------------------------------------------
class PointClass
{
    public int x, y;
}
```

그리고 다음은 같은 두 필드를 정의하는 구조체입니다.

**PointStruct.cs**

```csharp
//--------------------------------------------
// PointStruct.cs (c) 2006 by Charles Petzold
//--------------------------------------------
struct PointStruct
{
    public int x, y;
}
```

`EqualsTest` 프로젝트는 이 두 파일과 아래에 보인 EqualsTest.cs를 포함합니다. (Visual Studio에서 프로젝트에 추가 소스 코드 파일을 추가하려면, Solution Explorer에서 프로젝트 이름을 마우스 오른쪽 버튼으로 클릭하고 메뉴에서 Add와 New Item을 선택합니다. 또는 Project 메뉴에서 Add New Item을 선택합니다.)

**EqualsTest.cs**

```csharp
//-------------------------------------------
// EqualsTest.cs (c) 2006 by Charles Petzold
//-------------------------------------------
using System;

class EqualsTest
{
    static void Main()
    {
        PointStruct ps1 = new PointStruct();
        ps1.x = ps1.y = 55;

        PointStruct ps2 = new PointStruct();
        ps2.x = ps2.y = 55;

        PointClass pc1 = new PointClass();
        pc1.x = pc1.y = 55;

        PointClass pc2 = new PointClass();
        pc2.x = pc2.y = 55;

        Console.WriteLine("ps1.Equals(ps2) results in " + ps1.Equals(ps2));
        Console.WriteLine("ps1.Equals(pc1) results in " + ps1.Equals(pc1));
        Console.WriteLine("pc1.Equals(pc2) results in " + pc1.Equals(pc2));
        Console.WriteLine("pc1 == pc2 results in " + (pc1 == pc2));
        // Console.WriteLine("ps1 == ps2 results in " + (ps1 == ps2));
    }
}
```

`Main` 메서드는 `ps1`과 `ps2`라는 이름의 두 `PointStruct` 객체와 `pc1`과 `pc2`라는 이름의 두 `PointClass` 객체를 생성하고, 모든 필드를 55로 설정합니다. 그런 다음 `Equals` 메서드와 (두 클래스에 대해서만) 상등 연산자를 사용하여 그것들을 비교합니다. 프로그램이 표시하는 내용은 다음과 같습니다:

```
ps1.Equals(ps2) results in True
ps1.Equals(pc1) results in False
pc1.Equals(pc2) results in False
pc1 == pc2 results in False
```

첫 번째 `Equals` 호출은 두 구조체를 비교하고, 이 호출은 `true`를 반환합니다. 필드가 같은 값으로 설정된 두 구조체가 같다고 간주된다는 것이 우리를 만족시켜야 합니다.

두 번째 `Equals` 호출은 구조체 중 하나를 클래스 중 하나와 비교하고, `false`를 반환합니다. 어쩌면 다른 형식의 두 객체를 비교하는 것은 그냥 말이 안 되는 것일 수 있습니다.

세 번째 `Equals` 호출은 `PointClass` 클래스의 두 인스턴스를 비교하는데, 여기서 다소 불안한 무언가가 드러납니다. 두 객체가 동일해 보임에도 불구하고 `Equals`는 `false`를 반환합니다. 게다가, 두 객체를 상등 연산자로 비교해도 `false`를 반환합니다. 왜 그럴까요?

클래스는 참조 형식입니다. `pc1`과 `pc2`는 정말 무엇일까요? 그것들은 힙에 할당된 메모리 블록에 대한 참조입니다. 두 객체는 동일한 정보를 담을 수 있지만 분리되어 있고 별개입니다. 참조는 같지 않습니다. 그런 이유로, `Object`의 `Equals` 메서드(`PointClass`가 상속하는)는 `false`를 반환합니다.

`ValueType` 클래스(모든 구조체의 암묵적 기반 클래스)는 `Equals` 메서드를 재정의하므로, 그것이 모든 구조체에 적용되는 것입니다. `ValueType`은 객체의 실제 필드가 관련된 다른 종류의 비교를 수행하기 위해 자신만의 `Equals` 개념을 구현합니다. 두 객체가 같은 구조체의 인스턴스이고 모든 필드가 같으면 `Equals`는 `true`를 반환합니다. 이것을 비트별 상등 검사(bitwise equality test)라고 합니다.

클래스와 상등 연산자를 사용할 수 있으며, 그것은 `Equals` 메서드와 같은 값을 반환합니다. 기본 상등 연산자는 참조 상등(reference equality)을 구현합니다.

상등 연산자와 부등 연산자는 구조체 형식에 대해 구현되지 않습니다. 구조체가 상등 연산자와 부등 연산자를 구현하기를 원한다면, 20장에서 시연하듯이 직접 정의해야 합니다.

이 다른 상등 개념은 또한 참조 형식과 값 형식의 응용과 관련된 구분을 함의합니다. 구조체는 다소 숫자 같은 객체를 생성하는 데 가장 적합합니다. 같은 `x`와 `y` 값을 가진 두 좌표점은 분명히 같다고 취급되어야 합니다.

하지만 사람을 나타내는 객체를 다룬다고 가정해 봅시다. 사람의 이름, 생년월일, 키, 몸무게를 저장하는 필드를 정의합니다. 두 사람이 같은 이름, 생년월일, 키, 몸무게를 갖는다면, 그들은 같은 사람일까요? 반드시 그렇지는 않으며, 아마 이 두 사람이 두 개의 다른 객체로 표현된다는 사실이 이것들이 사실 두 명의 다른 사람임을 말해 줍니다. (다만, 두 객체가 SocialSecurityNumber(주민등록번호) 필드에 같은 값을 가졌다면, 그것들은 아마 같은 사람을 나타내며 같다고 취급되어야 할 것입니다.) 마찬가지로, 두 그래픽 버튼이 같은 텍스트, 같은 크기, 화면의 같은 위치를 갖는다면, 그것들은 같을까요? 그것들은 같은 버튼일까요? 아닙니다. 그것들이 두 개의 다른 객체라면, 그것들은 두 개의 다른 버튼이며, 하나가 다른 하나 위에 놓여 있는 것입니다.

클래스나 구조체를 생성할 때마다, 상등의 개념에 대해 어느 정도 생각해야 합니다. 여러분의 개념이 기본 구현과 일치하지 않으면, `Equals` 메서드를 재정의할 수 있습니다. (방법은 곧 보여 드리겠습니다.) 20장에서 시연하듯이 상등 연산자와 부등 연산자도 정의할 수 있습니다.

`String` 클래스를 생각해 봅시다. `String`은 클래스이므로, `Equals` 메서드와 상등 연산자는 보통 참조 상등을 구현할 것입니다. 하지만 `String`은 이 메서드와 상등 연산자를 재정의하여 참조 비교가 아니라 문자열의 비교를 수행하게 합니다. 이런 종류의 비교가 우리에게 더 가치 있습니다.

클래스와 구조체의 관련된 차이는 대입(assignment)과 관련됩니다. 두 정수를 다음과 같이 정의한다고 가정해 봅시다:

```csharp
int i1 = 22, i2 = 33;
```

먼저 `i1`을 `i2`와 같게 설정한 다음, `i2`를 다른 것으로 설정합니다:

```csharp
i1 = i2;
i2 = 55;
```

`i1`은 무엇과 같을까요? 분명히 33인데, 이는 `i2`의 원래 값을 대입받았을 때 얻은 값입니다. 하지만 때때로 대입은 그다지 직관적이지 않은데, 때때로 대입이 참조를 포함하기 때문입니다.

다음은 `AssignmentTest`라는 또 다른 프로젝트입니다. AssignmentTest.cs 파일은 아래에 보이지만, 이 프로젝트는 `EqualsTest` 프로젝트의 PointClass.cs와 PointStruct.cs 파일도 사용합니다.

이 파일들을 직접 입력하는 경우, 파일의 여러 복사본이 돌아다니는 것을 원하지 않을 것입니다. 대신, `AssignmentTest` 프로젝트가 기존 파일에 대한 링크를 갖기를 원합니다. Visual Studio에서는 Solution Explorer에서 프로젝트 이름을 마우스 오른쪽 버튼으로 클릭하고 메뉴에서 Add와 Existing Item을 선택할 수 있습니다. 또는 Project 메뉴에서 Add Existing Item을 선택합니다. `EqualsTest` 디렉터리로 이동하여 링크를 원하는 파일을 선택하고, OK 버튼 옆의 화살표를 클릭한 다음 Add As Link를 선택합니다.

**AssignmentTest.cs**

```csharp
//-----------------------------------------------
// AssignmentTest.cs (c) 2006 by Charles Petzold
//-----------------------------------------------
using System;

class AssignmentTest
{
    static void Main()
    {
        PointStruct ps1 = new PointStruct();
        ps1.x = ps1.y = 22;

        PointStruct ps2 = new PointStruct();
        ps2.x = ps2.y = 33;

        ps1 = ps2;
        ps2.x = ps2.y = 55;

        Console.WriteLine("ps1 is ({0}, {1})", ps1.x, ps1.y);
        Console.WriteLine("ps2 is ({0}, {1})", ps2.x, ps2.y);
        Console.WriteLine("ps1.Equals(ps2) results in " + ps1.Equals(ps2));

        PointClass pc1 = new PointClass();
        pc1.x = pc1.y = 22;

        PointClass pc2 = new PointClass();
        pc2.x = pc2.y = 33;

        pc1 = pc2;
        pc2.x = pc2.y = 55;

        Console.WriteLine("pc1 is ({0}, {1})", pc1.x, pc1.y);
        Console.WriteLine("pc2 is ({0}, {1})", pc2.x, pc2.y);
        Console.WriteLine("pc1.Equals(pc2) results in " + pc1.Equals(pc2));
        Console.WriteLine("pc1 == pc2 results in " + (pc1 == pc2));
    }
}
```

`Main`의 전반부는 방금 정수로 보인 예와 대략 평행하지만, `ps1`과 `ps2`라는 이름의 두 구조체로 합니다. `ps1`의 두 필드에 먼저 둘 다 22가 대입되고, `ps2`의 두 필드는 33을 받습니다. 그런 다음 `ps1`이 `ps2`로 설정됩니다:

```csharp
ps1 = ps2;
```

그런 다음 `ps2`의 두 필드에 55가 대입됩니다. `ps1`은 무엇과 같을까요? 프로그램이 보고하는 내용은 다음과 같습니다:

```
ps1 is (33, 33)
ps2 is (55, 55)
ps1.Equals(ps2) results in False
```

`ps1`의 두 필드는 나중에 `ps2`에 설정된 값이 아니라 `ps1`이 `ps2`로부터 대입되었을 때 얻은 값입니다. 코드는 정수에서와 같은 방식으로 작동합니다.

`Main`의 후반부는 `PointStruct`가 아니라 `PointClass`를 사용하는 평행 코드를 담고 있습니다. `pc1`과 `pc2`라는 이름의 두 객체가 생성되고 값이 대입되며, `pc1`이 `pc2`로 설정됩니다:

```csharp
pc1 = pc2;
```

그런 다음 프로그램은 `pc2`의 두 필드에 55를 대입하고 결과를 표시합니다:

```
pc1 is (55, 55)
pc2 is (55, 55)
pc1.Equals(pc2) results in True
pc1 == pc2 results in True
```

여기서 무슨 일이 일어났을까요? 왜 `pc1`은 나중에 `pc2`에 대입된 것과 같은 값을 가질까요?

클래스는 참조 형식입니다. `pc1`과 `pc2` 변수는 힙에 할당된 메모리 블록에 대한 참조입니다. 대입문

```csharp
pc1 = pc2;
```

후에 `pc1`과 `pc2` 모두 같은 참조를 저장하므로 같은 메모리 블록을 참조합니다. `pc1`의 필드에 하는 무엇이든 `pc2`의 필드에도 영향을 미칩니다. 마찬가지로, `pc2`의 필드에 대한 어떤 변경이든 `pc1`의 필드에도 영향을 미칩니다. 프로그램이 끝에서 `Equals` 메서드와 상등 연산자를 사용하여 시연하듯이, `pc1` 참조는 `pc2` 참조와 같습니다.

`PointStruct`는 구조체이므로, 문장

```csharp
PointStruct ps1 = new PointStruct();
```

은 힙에서 어떤 메모리 할당도 일으키지 않습니다. `ps1` 변수는 스택에 저장되고 `new` 연산자는 그냥 그 모든 필드를 0이나 `null`과 같게 설정합니다. 반면, 문장

```csharp
PointClass pc1 = new PointClass();
```

은 힙에서 메모리 할당을 일으킵니다. 마찬가지로,

```csharp
PointClass pc2 = new PointClass();
```

은 또 다른 메모리 할당을 필요로 합니다. 대입문

```csharp
pc1 = pc2;
```

후에 두 변수는 같은 값이고 힙에서 할당된 두 번째 메모리 블록을 참조합니다.

첫 번째 메모리 블록은 어떻게 될까요? 그것은 고아가 된 것처럼 보이고, 이 간단한 프로그램에서는 그렇습니다. 그 첫 번째 메모리 블록에 대한 모든 참조가 이제 사라졌습니다. 프로그램이 그 참조를 되찾을 방법이 없습니다. 따라서 그 블록은 가비지 컬렉션 대상이 됩니다. 시스템은 더 많은 메모리 공간을 얻기 위해 필요하면 그 메모리 블록을 해제할 수 있습니다.

또 다른 관련 문제는 메서드 호출에 전달되는 객체와 관련됩니다. 다음 프로그램도 PointClass.cs와 PointStruct.cs 파일에 대한 링크를 가지며 클래스와 구조체 필드의 값을 바꾸는 메서드를 정의합니다.

**MethodCallTest.cs**

```csharp
//-----------------------------------------------
// MethodCallTest.cs (c) 2006 by Charles Petzold
//-----------------------------------------------
using System;

class MethodCallTest
{
    static void Main()
    {
        PointStruct ps = new PointStruct();
        ps.x = ps.y = 22;

        Console.WriteLine("Before method: ps is ({0}, {1})", ps.x, ps.y);
        ChangeStructure(ps);
        Console.WriteLine("After method:  ps is ({0}, {1})", ps.x, ps.y);

        PointClass pc = new PointClass();
        pc.x = pc.y = 22;

        Console.WriteLine("Before method: pc is ({0}, {1})", pc.x, pc.y);
        ChangeClass(pc);
        Console.WriteLine("After method:  pc is ({0}, {1})", pc.x, pc.y);
    }
    static void ChangeStructure(PointStruct ps)
    {
        ps.x = ps.y = 33;
    }
    static void ChangeClass(PointClass pc)
    {
        pc.x = pc.y = 33;
    }
}
```

배열을 탐구할 때, 메서드가 메서드에 전달된 배열의 요소를 바꿀 수 있다는 것을 발견했습니다. 메서드는 클래스의 필드도 바꿀 수 있지만 구조체의 필드는 바꿀 수 없습니다. 프로그램은 다음 결과를 표시합니다:

```
Before method: ps is (22, 22)
After method:  ps is (22, 22)
Before method: pc is (22, 22)
After method:  pc is (33, 33)
```

프로그램이 메서드 호출을 준비하면서 객체를 메서드에 전달할 때, 무슨 일이 일어나는지는 객체가 클래스 기반인지 구조체 기반인지에 달려 있습니다. 객체가 값 형식이면, 메서드가 사용하도록 비트별 복사본이 만들어집니다. 객체가 참조 형식이면, 메서드가 사용하도록 참조 자체가 복사됩니다. 메서드는 이 참조를 사용하여 클래스의 어떤 필드든 바꿀 수 있습니다. 이 변경은 원래 객체에 영향을 미칩니다.

두 경우 모두, 메서드는 항상 복사본으로 작업합니다. 값 형식에는 비트별 복사본이고, 참조 형식에는 참조의 복사본입니다.

`MethodCallTest` 프로그램의 `ChangeClass` 메서드는 심지어 매개변수를 `null`로 설정하면서 끝낼 수 있습니다:

```csharp
static void ChangeClass(PointClass pc)
{
    pc.x = pc.y = 33;
    pc = null;
}
```

프로그램은 똑같이 작동합니다. 메서드가 그 참조의 복사본을 받기 때문에 `Main`에 저장된 원래 참조는 영향받지 않습니다.

물론, `ref`나 `out` 키워드로 매개변수를 정의하여 구조체의 필드를 바꾸는 메서드를 작성할 수 있습니다. 이는 구조체가 값이 아니라 참조로 전달되게 합니다. 그것은 사실 큰 값 형식에 대해 효율성을 향상시키는데, 전체 구조체가 아니라 참조만 스택에 복사되면 되기 때문입니다.

대입, 메서드 호출, 상등 검사는 모두 구조체 기반 객체와 클래스 기반 객체에 대해 조금 다르게 작동합니다. 이 차이의 기저에는 `new` 연산자에 관한 중요한 사실이 있습니다.

클래스의 경우, 클래스의 새 인스턴스를 생성하려면 `new` 연산자 호출이 필요합니다. `new` 연산자는 매우 진지한 활동을 시작합니다. `new` 연산자는 객체를 저장하기 위해 힙에서 메모리를 할당하고 클래스의 생성자 중 하나를 호출합니다. 이것은 임의로 일어나기를 원하는 일이 아니며, 보통 그렇지 않습니다. 예를 들면:

```csharp
PointClass pc1 = new PointClass();
PointClass pc2 = pc1;
```

이 코드에는 `new` 식이 하나뿐이므로 `PointClass`의 인스턴스가 하나만 생성됩니다. `pc1`과 `pc2` 모두 그 단일 인스턴스를 참조합니다. 다음 코드는 두 개의 별개 객체를 생성하기 때문에 훨씬 다릅니다:

```csharp
PointClass pc1 = new PointClass();
PointClass pc2 = new PointClass();
```

마찬가지로, 객체가 메서드에 전달될 때 `new` 연산은 일어나지 않습니다. 메서드는 자신에게 전달된 같은 객체로 작업합니다.

이 전체 문제는 단지 몇 개의 필드를 초기화하는 것 이상을 하는 생성자를 가진 클래스로 작업하기 시작할 때 매우 중요해집니다. 예를 들어 일부 클래스는 읽기나 쓰기를 준비하면서 디스크 파일을 여는 생성자를 가집니다. 객체를 메서드에 전달할 때 같은 파일이 다시 열리기를 원하지 않습니다. 버튼이나 대화 상자 같은 사용자 인터페이스 객체로 작업할 때, 그것들을 메서드에 전달할 때 새 객체가 생성되기를 분명히 원하지 않습니다.

클래스의 새 인스턴스를 생성하는 것은 종종 진지한 일이며, 그래서 그것이 보통 프로그래머인 여러분이 알지 못하는 사이에 일어나지 않습니다.

구조체의 새 인스턴스를 생성하는 것은 훨씬 덜 진지합니다. 구조체가 관련된 이 코드

```csharp
PointStruct ps1 = new PointStruct();
PointStruct ps2 = ps1;
```

는 두 개의 `new` 연산자를 가진 코드와 동등합니다:

```csharp
PointStruct ps1 = new PointStruct();
PointStruct ps2 = new PointStruct();
```

이 두 작은 코드 블록은 동등한데, 구조체의 매개변수 없는 생성자가 모든 구조체 필드를 0이나 `null`로 초기화하기만 하기 때문입니다. 그리고 그것은 결코 다른 어떤 일도 할 수 없습니다. 구조체의 필드를 0이 아닌 값으로 초기화하거나 자신만의 매개변수 없는 생성자를 작성하는 것은 허용되지 않습니다. 그 특권은 클래스에 예약되어 있습니다.

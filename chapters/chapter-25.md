# 25장. 파일과 스트림 (Files and Streams)

> .NET Book Zero — Charles Petzold 지음 / 버전 1.1
> 원문 25장 한국어 번역
>
> **옮긴이 참고:** 코드 예제는 책의 소스코드(`DotNetBookZeroSourceCode10/Chapter 25`)를 그대로 옮겼습니다.

`System.IO` 네임스페이스는 이진 파일과 텍스트 파일 모두의 파일 입출력에 필수적인 지원을 제공합니다. 하지만 읽고 써야 하는 텍스트 파일이 사실 XML 파일이라면, 아마 `System.Xml` 네임스페이스의 더 높은 수준의 클래스를 사용하는 것이 더 만족스러울 것입니다.

`fopen`, `fread`, `fwrite`, `fprintf` 같은 라이브러리 함수가 주요 파일 I/O 도구 무기인 C 프로그래머에게, `System.IO` 네임스페이스는 지나치게 복잡하고 난해해 보일 수 있습니다. 이 장은 `System.IO`를 안내하여 중요한 클래스들과 그 복잡성의 근거에 대한 감을 얻을 수 있도록 의도되었습니다. 전체 파일을 읽는 몇 가지 지름길이 있지만, 그것들은 이 장의 맨 끝까지 보여 드리지 않겠습니다.

이 장은 처음에는 전적으로 합리적으로 보이지 않을 수 있는 다소 우회적인 경로로 `System.IO`를 통과하므로, 여기서 요약하겠습니다.

- 제가 설명할 첫 번째 파일 I/O 클래스는 `FileStream`인데, 바이트나 바이트 배열을 읽고 쓸 수 있게 해 줍니다. 이것이 아마 수행하고 싶을 가장 낮은 수준의 파일 I/O입니다.
- 다음으로 텍스트 파일과 스트림을 읽고 쓰는 클래스를 다루겠습니다. 이 클래스들은 `StreamReader`와 `StreamWriter`, 그리고 몇 가지 관련 클래스입니다.
- 그다음 `BinaryReader`와 `BinaryWriter`로 이진 파일로 돌아가겠습니다. 이 클래스들은 다른 C# 데이터 형식뿐만 아니라 문자열을 읽고 쓰는 것도 포함하기 때문에 텍스트 I/O 클래스 뒤에 다룹니다.
- 그다음 `Environment`, `Path`, `DirectoryInfo`, `Directory`, `FileInfo`, `File` 같은 클래스로 파일 시스템과 디렉터리를 공략할 때입니다.
- 마지막으로, `File` 클래스가 전체 파일을 다루는 더 높은 수준의 메서드를 어떻게 제공하는지 보여 드리겠습니다.

## 스트림 개요 (Overview of Streams)

.NET Framework는 파일과 스트림을 구별합니다. 파일(file)은 이름과 (종종) 디렉터리 경로를 가진, 디스크에 저장된 데이터의 모음입니다. 읽기나 쓰기를 위해 파일을 열면, 그것은 스트림(stream)이 됩니다. 스트림은 읽기와 쓰기 연산을 수행할 수 있는 무언가입니다. 하지만 스트림은 열린 디스크 파일 이상을 포함합니다. 네트워크를 통해 오는 데이터는 스트림이고, 메모리에 스트림을 생성할 수도 있습니다. 콘솔 애플리케이션에서 키보드 입력과 텍스트 출력도 스트림입니다.

`Stream`은 `System.IO` 네임스페이스에 정의된 추상 클래스입니다. 이 클래스 계층 구조는 `Stream`으로부터 파생하는 가장 중요한 클래스들을 보여 줍니다.

```
Object
 MarshalByRefObject
  Stream (abstract)
   BufferedStream
   FileStream
   MemoryStream
   NetworkStream
```

일반적으로, 스트림은 바이트를 읽고, 바이트를 쓰고, 특정 위치로 탐색(seek)할 수 있게 해 주는 객체입니다. 하지만 모든 스트림이 이 모든 연산을 수행할 수 있는 것은 아닙니다. `Stream` 클래스는 `CanRead`, `CanWrite`, `CanSeek`, `CanTimeout`이라는 이름의 `bool` 속성 네 개를 정의합니다.

`CanRead`가 `true`이면, `Stream` 객체에서 `ReadByte`를 호출하여 단일 바이트를 읽거나, `Read`를 호출하여 여러 바이트를 바이트 배열로 읽을 수 있습니다.

`CanWrite`가 `true`이면, `WriteByte`를 호출하여 단일 바이트를 스트림에 쓰거나, `Write`를 호출하여 바이트 배열에서 여러 바이트를 쓸 수 있습니다. `Flush` 메서드는 버퍼된 출력을 스트림에 씁니다.

`CanSeek`가 `true`이면(파일 기반 스트림이 그렇습니다), `Length` 속성으로 스트림의 길이를 얻을 수 있고, `Position` 속성으로 현재 위치를 얻거나 설정할 수 있습니다. 두 속성 모두 `long` 형식입니다. 오프셋과 `SeekOrigin` 열거형의 멤버(`Begin`, `Current`, `End`)를 조합하여 `Seek` 메서드를 사용할 수도 있습니다.

`CanWrite`와 `CanSeek`가 모두 `true`이면, `SetLength` 메서드를 호출하여 스트림의 새 길이를 설정할 수 있습니다.

`CanTimeout`이 `true`이면(네트워크 스트림이 그럴 수 있습니다), `ReadTimeout`과 `WriteTimeout` 속성으로 시간 초과 값을 얻거나 지정할 수 있습니다.

`BeginRead`, `EndRead`, `BeginWrite`, `EndWrite` 메서드로 스트림을 비동기적으로 읽거나 쓸 수 있습니다.

`Close` 메서드는 스트림을 닫습니다.

## FileStream 클래스 (The FileStream Class)

`FileStream` 클래스는 `Stream`으로부터 파생하며 가장 기초적인 파일 I/O를 수행합니다. `System.IO` 네임스페이스에서 단 하나의 클래스만 배우는 것으로 자신을 제한하고 싶다면, 이것이 필요한 그 클래스입니다.

기존 파일을 열거나 새 파일을 생성하려면, 파일 이름을 나타내는 문자열 인수로 시작하는 생성자 중 하나를 사용하여 `FileStream` 형식의 객체를 생성합니다. 다른 생성자는 운영 체제 파일 핸들을 기반으로 파일을 열 수 있게 해 주는데, 이것들은 기존 코드와의 인터페이스에 유용합니다.

하지만 순수 .NET 프로그램의 경우, 가장 단순한 생성자는 두 인수를 필요로 하며, 그 결과 읽기와 쓰기 모두를 위해 파일이 열립니다. 첫 번째 인수는 파일 이름이고, 두 번째 인수는 `FileMode` 열거형의 멤버입니다:

| 멤버 | 값 | 주의 |
|---|---|---|
| `FileMode.CreateNew` | 1 | 파일이 존재하면 실패 |
| `FileMode.Create` | 2 | 파일이 이미 존재하면 내용 삭제 |
| `FileMode.Open` | 3 | 파일이 존재하지 않으면 실패 |
| `FileMode.OpenOrCreate` | 4 | 파일이 존재하지 않으면 새 파일 생성 |
| `FileMode.Truncate` | 5 | 파일이 존재하지 않으면 실패; 파일 내용 삭제 |
| `FileMode.Append` | 6 | 읽기로 열리면 실패; 파일이 없으면 생성; 파일 끝으로 탐색 |

생성자는 `IOException`이나 `FileNotFoundException` 같은 예외를 발생시켜 실패합니다. 거의 항상 파일의 추정된 존재나 부재에 관한 어떤 문제로부터 우아하게 복구하기 위해 `FileStream` 생성자를 `try` 블록에서 호출해야 합니다.

필수 두 생성자 인수에 더해, 세 번째 인수를 제공할 수 있는데, 이는 `FileAccess` 열거형의 멤버입니다:

| 멤버 | 값 | 설명 |
|---|---|---|
| `FileAccess.Read` | 1 | `CreateNew`, `Create`, `Truncate`, `Append`에 실패 |
| `FileAccess.Write` | 2 | 파일이 읽기 전용이면 실패 |
| `FileAccess.ReadWrite` | 3 | `Append`이거나 파일이 읽기 전용이면 실패 |

`FileAccess` 인수가 필요한 경우는 하나뿐입니다. `FileMode.Append`로 파일을 열 때, 파일이 읽기로 열리면 생성자가 실패합니다. 파일은 기본적으로 읽기와 쓰기로 열리기 때문에, 다음 생성자는 항상 실패합니다:

```csharp
new FileStream(strFileName, FileMode.Append)
```

`FileMode.Append`를 사용하려면 `FileAccess.Write` 인수를 포함해야 합니다:

```csharp
new FileStream(strFileName, FileMode.Append, FileAccess.Write)
```

`FileShare` 인수를 지정하지 않으면, 파일은 여러분의 프로세스의 독점 사용을 위해 열립니다. 다른 어떤 프로세스(또는 같은 프로세스)도 같은 파일을 열 수 없습니다. 게다가, 다른 어떤 프로세스가 이미 파일을 열어 두었고 `FileShare` 인수를 지정하지 않으면, `FileStream` 생성자가 실패합니다. `FileShare` 인수는 공유에 대해 더 구체적으로 할 수 있게 합니다:

| 멤버 | 값 | 설명 |
|---|---|---|
| `FileShare.None` | 0 | 다른 프로세스의 접근 불허; 기본값 |
| `FileShare.Read` | 1 | 다른 프로세스의 읽기 허용 |
| `FileShare.Write` | 2 | 다른 프로세스의 쓰기 허용 |
| `FileShare.ReadWrite` | 3 | 다른 프로세스의 전체 접근 허용 |

파일에서 읽기만 하면 될 때, 다른 프로세스도 읽도록 허용하는 것이 흔합니다. 다시 말해, `FileAccess.Read`는 보통 `FileShare.Read`를 동반해야 합니다. 이 예의는 양방향입니다. 다른 프로세스가 `FileAccess.Read`와 `FileShare.Read`로 파일을 열어 두었다면, 여러분도 두 플래그를 모두 지정하지 않는 한 그것을 열 수 없습니다. `FileStream` 클래스는 공유 파일에 접근하기 위한 `Lock`과 `Unlock` 메서드를 정의합니다.

`FileStream` 생성자 중 하나로 파일을 열면, 위에서 설명한 `Stream` 클래스가 정의한 속성과 메서드에 접근할 수 있습니다. `CanRead`와 `CanWrite` 속성은 지정한 `FileAccess` 값에 따라 달라집니다.

`CanSeek` 속성은 열린 파일에 대해 항상 `true`인데, 이는 `Length`와 `Position` 속성이 유효하다는 뜻입니다. `Length` 속성은 읽기 전용이고, `Position` 속성은 읽기/쓰기입니다. 두 속성 모두 `long` 형식이며, 이는 최대 9테라바이트(9 × 10⁹ 바이트)의 파일 크기를 허용한다는 뜻입니다.

`Position` 속성을 설정하여 파일의 어느 지점으로든 탐색할 수 있습니다. 예를 들어, 파일의 100번째 바이트로 탐색하거나

```csharp
fs.Position = 100;
```

(아마 추가를 위해) 파일 끝으로 탐색할 수 있습니다:

```csharp
fs.Position = fs.Length;
```

`Seek` 메서드는 C의 파일 탐색 함수와 비슷합니다. `SeekOrigin` 열거형(`Begin`, `Current`, `End` 값)은 오프셋 인수가 어디서부터 측정되는지 나타냅니다.

`ReadByte`로 개별 바이트를 읽거나 `Read`로 여러 바이트를 배열로 읽을 수 있습니다. 둘 다 `int` 값을 반환하지만 의미가 다릅니다. `ReadByte`는 보통 파일의 다음 바이트를 부호 확장 없이 `int`로 캐스트하여 반환합니다. 예를 들어 바이트 0xFF는 정수 0x000000FF, 즉 255가 됩니다. -1의 반환값은 파일 끝을 넘어 읽으려는 시도를 나타냅니다.

`Read` 메서드는 `byte` 형식의 배열을 필요로 합니다:

```csharp
byte[] buffer = new byte[1000];
fs.Read(buffer, 0, buffer.Length);
```

두 번째 인수는 버퍼 안의 오프셋이고, 세 번째 인수는 읽을 바이트 수입니다. `Read`는 실제로 읽은 바이트 수를 반환하는데, 파일의 경우 끝에 도달하지 않은 한 `Read`의 세 번째 인수와 같습니다. 0의 반환값은 더 이상 읽을 바이트가 없음을 나타냅니다. 다른 종류의 스트림의 경우, `Read`는 세 번째 인수보다 작은 값을 반환할 수 있지만, 전체 스트림을 다 읽지 않은 한 항상 적어도 1입니다.

`WriteByte`와 `Write` 메서드도 비슷합니다.

`FileStream` 객체의 가비지 컬렉션의 결과로 무엇이 일어나든 일어나지 않든, 여는 모든 파일에 대해 항상 `Close` 메서드를 명시적으로 호출해야 합니다.

`FileStream`은 전통적인 16진 덤프(hex-dump) 프로그램에 훌륭한 선택입니다.

**HexDump.cs**

```csharp
//----------------------------------------
// HexDump.cs (c) 2006 by Charles Petzold
//----------------------------------------
using System;
using System.IO;

class HexDump
{
    public static int Main(string[] strArgs)
    {
        if (strArgs.Length > 0)
        {
            foreach (string strFileName in strArgs)
                DumpFile(strFileName);
        }
        else
        {
            string strFileName;

            do
            {
                Console.Write("Enter filename (or Enter to end): ");
                strFileName = Console.ReadLine();
                if (strFileName.Length > 0)
                    DumpFile(strFileName);
            }
            while (strFileName.Length > 0);
        }
        return 0;
    }
    protected static void DumpFile(string strFileName)
    {
        FileStream fs;

        try
        {
            fs = new FileStream(strFileName, FileMode.Open,
                                FileAccess.Read, FileShare.Read);
        }
        catch (Exception exc)
        {
            Console.WriteLine("HexDump: {0}", exc.Message);
            return;
        }
        Console.WriteLine(strFileName);
        DumpStream(fs);
        fs.Close();
    }
    static void DumpStream(Stream stream)
    {
        byte[] buffer = new byte[16];
        long addr = 0;
        int count;

        while ((count = stream.Read(buffer, 0, 16)) > 0)
        {
            Console.WriteLine(ComposeLine(addr, buffer, count));
            addr += 16;
        }
    }
    static string ComposeLine(long addr, byte[] buffer, int count)
    {
        string str = String.Format("{0:X4}-{1:X4}  ",
                            (uint)addr / 65536, (ushort)addr);

        for (int i = 0; i < 16; i++)
        {
            str += (i < count) ?
                           String.Format("{0:X2}", buffer[i]) : "  ";
            str += (i == 7 && count > 7) ? "-" : " ";
        }
        str += " ";

        for (int i = 0; i < 16; i++)
        {
            char ch = (i < count) ? Convert.ToChar(buffer[i]) : ' ';
            str += Char.IsControl(ch) ? "." : ch.ToString();
        }
        return str;
    }
}
```

이 프로그램은 단일 인수를 가진 `Main` 버전을 사용하는데, 그 인수는 문자열 배열이며 각 문자열은 프로그램의 명령줄 인수입니다. C의 `main` 함수와 달리, C#의 `Main` 메서드는 인수 개수를 포함하지 않고 인수에 프로그램 이름도 포함하지 않습니다. 와일드카드는 자동으로 확장되지 않습니다. (그 작업은 이 장 뒤에서 다루겠습니다.) 인수가 없으면 프로그램은 파일 이름을 요청합니다. Visual Studio에서 프로그램을 실행한다면 `hexdump.exe`가 인수로 작동합니다.

`HexDump`가 각 파일을 성공적으로 열면, 프로그램은 `Read` 메서드를 사용하여 파일에서 16바이트 청크를 읽고, `HexDump`의 `ComposeLine` 메서드가 그것들을 표시합니다.

`FileStream`이 파일을 읽고 쓰는 데 `System.IO`에서 가장 필수적인 클래스이지만, 대부분의 경우 부적절하다는 것이 드러납니다. 문제는 C#이 캐스팅에서 C만큼 유연하지 않다는 것입니다. 예를 들어, C 프로그래머는 일련의 바이트를 배열로 읽은 다음 이 배열에 대한 포인터를 사용하여 그것들을 다른 데이터 형식으로 캐스트할 수 있습니다. C#에서는 이렇게 할 수 없고, 아마 다른 데이터 형식을 그 구성 바이트로부터 수동으로 조립해야 할 것입니다.

그래서, 바이트 배열을 읽고 쓰는 것이 전적으로 만족스럽지 않다면, 아마 파일 I/O 지식을 `FileStream` 클래스로 제한할 수 없을 것입니다. 텍스트 파일을 읽고 쓰는 데 `StreamReader`와 `StreamWriter`를, 바이트 배열 외의 형식의 이진 파일을 읽고 쓰는 데 `BinaryReader`와 `BinaryWriter`를 사용하게 될 것입니다.

## 텍스트 파일 I/O (Text File I/O)

분명히 중요한 한 가지 파일 유형은 텍스트 파일인데, 이는 줄 끝 표시(end-of-line marker)로 구분된 텍스트 줄로만 구성됩니다. `System.IO` 네임스페이스에는 텍스트 파일을 읽고 쓰는 특정 클래스가 있습니다. 클래스 계층 구조는 다음과 같습니다:

```
Object
 MarshalByRefObject
  TextReader (abstract)
   StreamReader
   StringReader
  TextWriter (abstract)
   StreamWriter
   StringWriter
   …
```

이 클래스들이 `Stream`의 후손은 아니지만, 분명히 `Stream` 클래스를 사용합니다.

여기서 집중할 두 클래스는 텍스트 파일이나 텍스트 스트림을 읽고 쓰도록 설계된 `StreamReader`와 `StreamWriter`입니다. 다른 두 비추상 클래스는 `StringReader`와 `StringWriter`인데, 엄밀히 파일 I/O 클래스는 아니지만 비슷한 메서드를 사용하여 문자열을 읽고 씁니다. 이 클래스들은 다음 장 끝 부분에서 다루겠습니다.

텍스트는 매우 단순한 데이터 저장 형태로 보일 수 있지만, 최근 몇 년간 유니코드의 사용이 늘어나면서 텍스트는 복잡성의 한 층을 더했습니다. C# `char`와 `string` 데이터 형식은 텍스트를 유니코드 문자로 저장하지만, 대부분의 경우 텍스트를 16비트 문자로 쓰고 싶지 않을 것입니다. 특히 파일을 읽는 프로그램이 ASCII나 유니코드의 더 효율적인 인코딩 중 하나를 만날 것으로 예상한다면 그렇습니다.

다행히, `StreamWriter` 클래스는 C# 프로그램의 유니코드 문자열이 파일에 저장되기 위해 어떻게 변환되는지를 제어할 수 있게 해 줍니다. 이 제어는 `System.Text` 네임스페이스에 정의된 클래스를 통해 행사합니다. 마찬가지로, `StreamReader`는 프로그램이 다양한 형식의 텍스트 파일을 읽고 파일의 텍스트를 프로그램의 유니코드 문자열로 변환할 수 있게 해 줍니다.

`StreamWriter`를 먼저 봅시다. 이 클래스를 사용하여 새 텍스트 파일이나 기존 텍스트 파일에 씁니다. `StreamWriter`에는 파일 이름을 지정할 수 있게 해 주는 생성자 네 개가 있습니다:

```csharp
new StreamWriter(string filename)
new StreamWriter(string filename, bool append)
new StreamWriter(string filename, bool append, Encoding enc)
new StreamWriter(string filename, bool append, Encoding enc, int size)
```

이 생성자들은 아마 `FileStream` 생성자를 사용하여 쓰기를 위해 파일을 엽니다. 기본적으로, 파일이 존재하면 그 내용이 파괴됩니다. 그것을 피하려면 두 번째 인수를 `true`로 설정합니다. `size` 인수는 버퍼 크기입니다.

다른 세 `StreamWriter` 생성자는 기존 `Stream` 객체를 사용합니다:

```csharp
new StreamWriter(Stream strm)
new StreamWriter(Stream strm, Encoding enc)
new StreamWriter(Stream strm, Encoding enc, int size)
```

`Encoding` 인수가 없는 생성자를 사용하면, 결과 `StreamWriter` 객체는 문자열을 문자당 2바이트의 유니코드 형식으로 파일에 저장하지 않습니다. 문자열을 ASCII로 변환하지도 않습니다. 대신, `StreamWriter`는 UTF-8로 알려진 인기 있는 인코딩 형식을 사용합니다.

`Encoding` 인수를 지정하고 싶다면, `Encoding` 형식의 객체가 필요한데, 이는 `System.Text` 네임스페이스에 정의된 클래스입니다. 이 객체를 얻으려면 `Encoding` 클래스의 정적 속성 중 하나를 사용하는 것이 가장 쉽습니다(그리고 대부분의 경우 충분합니다):

```csharp
Encoding.Default
Encoding.Unicode
Encoding.BigEndianUnicode
Encoding.UTF8
Encoding.UTF7
Encoding.ASCII
```

`StreamWriter`의 `Encoding` 인수는 `Encoding`으로부터 파생하는 `System.Text`의 클래스 중 하나의 인스턴스일 수도 있는데, 그것들은 `ASCIIEncoding`, `UnicodeEncoding`, `UTF7Encoding`, `UTF8Encoding`입니다. 이 클래스들의 생성자에는 종종 몇 가지 옵션이 있으므로, 정적 속성이 원하는 것을 정확히 하지 않는다면 그것들을 확인해 보고 싶을 수 있습니다.

`Encoding.Unicode` 인코딩을 지정하면, 각 문자가 인텔 마이크로프로세서의 이른바 리틀 엔디언(little-endian) 아키텍처에 따라 최하위 바이트가 먼저 오는 2바이트로 파일에 쓰여집니다. 파일이나 스트림은 바이트 0xFF와 0xFE로 시작하는데, 이는 유니코드 표준에서 바이트 순서 표시(byte order mark, BOM)로 정의된 유니코드 문자 0xFEFF에 대응합니다.

`Encoding.BigEndianUnicode` 인코딩은 각 문자의 최상위 바이트를 먼저 저장합니다. 파일이나 스트림은 바이트 0xFE와 0xFF로 시작하는데, 이 역시 유니코드 문자 0xFEFF에 대응합니다. 유니코드 문자 0xFFFE는 의도적으로 정의되지 않아 애플리케이션이 유니코드 파일의 처음 두 바이트로부터 바이트 순서를 판단할 수 있습니다.

(리틀 엔디언과 빅 엔디언 마이크로프로세서 아키텍처 중 어느 것이 우월한지 확신이 없는 독자는 조너선 스위프트의 *걸리버 여행기* 1부 4장을 참고해야 합니다.)

문자열을 유니코드로 저장하되 바이트 순서 표시가 방출되기를 원하지 않는다면, 대신 `UnicodeEncoding` 형식의 객체를 생성하여 `StreamWriter` 생성자의 `Encoding` 인수를 얻을 수 있습니다:

```csharp
new UnicodeEncoding(isBigEndian, includeByteOrderMark)
```

두 부울 인수를 그에 맞게 설정합니다.

UTF-8은 0 바이트를 사용하지 않고(따라서 C와 UNIX 친화적으로) 유니코드 문자를 나타내도록 설계된 문자 인코딩입니다. UTF는 UCS Transformation Format의 약자입니다. UCS는 Universal Character Set의 약자로, 이는 유니코드와 호환되는 문자 인코딩 표준인 ISO 10646의 또 다른 이름입니다.

UTF-8에서 각 유니코드 문자는 1~6개의 0이 아닌 바이트 시퀀스로 번역됩니다. ASCII 범위(0x000~0x007F)의 유니코드 문자는 단일 바이트 값으로 직접 번역됩니다. 따라서 ASCII만 담은 유니코드 문자열은 ASCII 파일로 번역됩니다. UTF-8은 RFC 2279에 문서화되어 있습니다.

`Encoding.UTF8`을 지정하면, `StreamWriter` 클래스는 유니코드 텍스트 문자열을 UTF-8로 변환합니다. 또한, 파일이나 스트림의 시작에 세 바이트 0xEF, 0xBB, 0xBF를 씁니다. 이 바이트들은 UTF-8로 변환된 유니코드 BOM입니다.

UTF-8 인코딩을 사용하되 그 세 바이트가 방출되기를 원하지 않는다면, `Encoding.UTF8`을 사용하지 마십시오. 대신 `Encoding.Default`나 `Encoding` 인수가 없는 생성자 중 하나를 사용하십시오. 이 옵션들도 UTF-8 인코딩을 제공하지만, 세 식별 바이트는 방출되지 않습니다.

대안으로, `UTF8Encoding` 형식의 객체를 생성하여 그 객체를 `StreamWriter`의 인수로 전달할 수 있습니다. 세 바이트를 억제하려면 `new UTF8Encoding()` 또는 `new UTF8Encoding(false)`를 사용하고, 식별 바이트를 방출하려면 `new UTF8Encoding(true)`를 사용합니다.

UTF-7은 RFC 2152에 문서화되어 있습니다. 유니코드 문자는 항상 상위 비트가 0인 바이트 시퀀스로 번역됩니다. UTF-7은 전자 메일처럼 7비트 값만 사용할 수 있는 환경을 위한 것입니다. UTF-7 인코딩을 위해서는 `StreamWriter` 생성자에서 `Encoding.UTF7`을 사용합니다. UTF-7에는 식별 바이트가 관련되지 않습니다.

`Encoding.ASCII` 인코딩을 지정하면, 결과 파일이나 스트림은 ASCII 문자, 즉 0x00~0x7F 범위의 문자만 담습니다. 이 범위에 없는 유니코드 문자는 물음표(ASCII 코드 0x3F)로 변환됩니다. 이것은 데이터가 실제로 손실되는 유일한 인코딩입니다.

또 다른 중요한 옵션은 Windows ANSI 문자 집합의 문자(0x00~0xFF)만 문자당 1바이트 형식으로 담는 텍스트 파일입니다. 0x80~0xFF 문자가 물음표로 대체되기 때문에 `Encoding.ASCII`를 사용할 수 없습니다. 그리고 0x80~0xFF 문자가 한 쌍의 바이트로 파일에 쓰이기 때문에 `Encoding.UTF8`을 사용할 수 없습니다. 그런 경우 `Encoding` 클래스의 정적 `GetEncoding` 메서드를 1252(Windows 문자 집합의 코드 페이지 식별자) 인수로 사용하여 `Encoding` 객체를 얻어야 합니다. 이것이 `StreamWriter` 생성자에 전달하는 인수입니다:

```csharp
Encoding.GetEncoding(1252)
```

`StreamWriter` 클래스에는 몇 가지 편리한 속성이 있습니다. get 전용 `BaseStream` 속성은 `StreamWriter` 객체를 생성하는 데 사용한 `Stream` 객체나, `StreamWriter` 클래스가 제공한 파일 이름을 기반으로 생성한 `Stream` 객체를 반환합니다. 기본 스트림이 탐색을 지원하면, 그 객체를 사용하여 스트림에 탐색 연산을 수행할 수 있습니다.

`StreamWriter`의 `Encoding` 속성은 생성자에서 지정한 `Encoding` 객체, 또는 그렇지 않으면 `UTF8Encoding` 객체입니다. `AutoFlush` 속성을 `true`로 설정하면 모든 쓰기 후에 버퍼를 비웁니다.

`NewLine` 속성은 `TextWriter`로부터 상속됩니다. 기본적으로 그것은 문자열 "\r\n"(캐리지 리턴과 라인 피드)이지만, 대신 "\n"으로 바꿀 수 있습니다. 다른 어떤 것이든, 파일은 `StreamReader` 객체로 제대로 읽을 수 없습니다.

`StreamWriter` 클래스의 다재다능함은 그 클래스가 `TextWriter`로부터 상속하는 수많은 `Write`와 `WriteLine` 메서드를 볼 때 명백해집니다. 이 메서드들은 `Console` 클래스의 것들과 평행하지만 대신 텍스트를 파일에 씁니다. `WriteLine` 메서드는 줄 바꿈 문자를 쓰면서 끝납니다. `Write` 메서드는 그렇지 않습니다. 서식 문자열이 있는 버전도 포함됩니다. `StreamWriter` 메서드는 `TextWriter`로부터 `Flush`와 `Close` 메서드도 상속합니다.

다음은 프로그램을 실행할 때마다 같은 파일에 텍스트를 추가하는 작은 프로그램입니다. 파일은 StreamWriterDemo.exe 파일과 같은 디렉터리에서 찾을 수 있습니다.

**StreamWriterDemo.cs**

```csharp
//--------------------------------------------------
// StreamWriterDemo.csn (c) 2006 by Charles Petzold
//--------------------------------------------------
using System;
using System.IO;

class StreamWriterDemo
{
     public static void Main()
     {
          StreamWriter sw = new StreamWriter("StreamWriterDemo.txt", true);

          sw.WriteLine("You ran the StreamWriterDemo program on {0}",
                       DateTime.Now);

          sw.Close();
     }
}
```

기존 파일에 추가될 것임을 나타내는 생성자의 `true` 인수에 주목하십시오. `WriteLine` 문장의 유니코드 문자열은 UTF-8로 변환되지만, 프로그램이 ASCII가 아닌 문자를 사용하지 않으므로 파일은 ASCII로 보일 것입니다.

`StreamReader` 클래스는 텍스트 파일이나 스트림을 읽기 위한 것입니다. 다음은 읽기를 위해 텍스트 파일을 여는 파일 생성자입니다(*옮긴이 주: 원문에 `StreamWriter`로 표기된 오타가 있으나 실제로는 `StreamReader` 생성자입니다*):

```csharp
new StreamReader(string filename);
new StreamReader(string filename, Encoding enc);
new StreamReader(string filename, bool detect);
new StreamReader(string filename, Encoding enc, bool detect);
new StreamReader(string filename, Encoding enc, bool detect, int size);
```

추가 다섯 생성자는 기존 스트림을 기반으로 `StreamReader` 객체를 생성합니다:

```csharp
new StreamReader(Stream strm);
new StreamReader(Stream strm, Encoding enc);
new StreamReader(Stream strm, bool detect);
new StreamReader(Stream strm, Encoding enc, bool detect);
new StreamReader(Stream strm, Encoding enc, bool detect, int size);
```

`detect` 인수를 `true`로 설정하면, 생성자는 처음 두세 바이트로부터 파일의 인코딩을 판단하려 시도합니다. 또는 인코딩을 명시적으로 지정할 수 있습니다. `detect`를 `true`로 설정하고 인코딩도 지정하면, 생성자는 파일의 인코딩을 감지할 수 없을 때에만 지정된 인코딩을 사용합니다. (예를 들어, ASCII와 UTF-7은 BOM으로 시작하지 않고 둘 다 0x00~0x7F 범위의 바이트만 담기 때문에 검사로 구별할 수 없습니다.)

`StreamReader` 클래스는 get 전용 속성 `BaseStream`과 `CurrentEncoding`을 담고 있습니다. 후자 속성은 객체가 생성되는 시점과 파일에 첫 번째 읽기 연산이 수행되는 시점 사이에 바뀔 수 있는데, 객체가 첫 번째 읽기 후에만 식별 바이트의 지식을 얻기 때문입니다.

`StreamReader`가 정의한 `Peek`와 `Read` 메서드를 사용하여 텍스트 파일을 문자별로 읽을 수 있습니다. 둘 다 스트림의 다음 문자나, 스트림 끝에 도달했으면 -1을 반환합니다. 반환값이 -1이 아니면 반환값을 `char`로 명시적으로 캐스트해야 합니다. 또는 여러 문자를 `char` 형식의 배열로 읽을 수 있습니다. 이 `Read` 오버로드는 배열로 읽은 문자 수나, 스트림 끝에 도달했으면 0을 반환합니다.

텍스트 파일에서는 개별 문자보다 전체 줄을 읽는 것이 더 흔합니다. `ReadLine` 메서드는 다음 줄 끝 표시까지 다음 줄을 읽고, 결과 문자열에서 줄 끝 문자를 제거합니다. 텍스트 줄이 줄 끝 표시만 담고 있으면 메서드는 길이가 0인 문자열을 반환합니다. 스트림 끝에 도달했으면 메서드는 `null`을 반환합니다.

`ReadToEnd`는 현재 위치부터 파일 끝까지 모든 것을 반환합니다. 스트림 끝에 도달했으면 메서드는 `null`을 반환합니다.

다음은 웹에 있는 HTML 파일(또는 다른 텍스트 파일)의 URI를 묻는 프로그램입니다. (HTTP 접두사가 포함되어야 합니다.) 그것은 `WebRequest`와 `WebResponse` 클래스가 관련된 상용구 코드를 사용하여 그 파일에 대한 `Stream`을 얻습니다. 그런 다음 그 스트림으로부터 `StreamReader` 객체를 생성하고, `ReadLine`을 사용하여 각 줄을 읽고, `Console.WriteLine`으로 줄 번호와 함께 각 줄을 표시합니다.

**HtmlDump.cs**

```csharp
//-----------------------------------------
// HtmlDump.cs (c) 2006 by Charles Petzold
//-----------------------------------------
using System;
using System.IO;
using System.Net;

class HtmlDump
{
    public static void Main()
    {
        Console.Write("Enter a URI: ");
        string strUri = Console.ReadLine();

        if (strUri.Length == 0)
            return;

        WebRequest webreq;
        WebResponse webres;

        try
        {
            webreq = WebRequest.Create(strUri);
            webres = webreq.GetResponse();
        }
        catch (Exception exc)
        {
            Console.WriteLine("HtmlDump: {0}", exc.Message);
            return;
        }

        if (webres.ContentType.Substring(0, 4) != "text")
        {
            Console.WriteLine("HtmlDump: URI must be a text type.");
            return;
        }

        Stream stream = webres.GetResponseStream();
        StreamReader strrdr = new StreamReader(stream);
        string strLine;
        int line = 1;

        while ((strLine = strrdr.ReadLine()) != null)
            Console.WriteLine("{0:D5}: {1}", line++, strLine);

        stream.Close();
        return;
    }
}
```

## 이진 파일 I/O (Binary File I/O)

텍스트 파일이 아닌 어떤 파일이든 이진 파일입니다. 바이트와 바이트 배열로 파일을 읽고 쓸 수 있게 해 주는 `FileStream` 클래스는 이미 다뤘습니다. 하지만 대부분의 이진 파일은 다른 데이터 형식으로 구성됩니다. 정수와 다른 형식을 그 구성 바이트로부터 구성하고 분해하는 코드를 작성하고 싶지 않다면, `Object`로부터 파생하는 `BinaryReader`와 `BinaryWriter` 클래스를 활용하고 싶을 것입니다:

```
Object
 BinaryReader
 BinaryWriter
```

두 클래스 모두 생성자가 `Stream` 객체를 필요로 합니다. (이것은 나중에 get 전용 `BaseStream` 속성에서 사용할 수 있습니다.) 선택적으로, 파일이 포함된 문자열을 담는 경우를 위해 생성자에 `Encoding` 인수를 포함할 수도 있습니다.

`BinaryWriter` 클래스는 `Write` 메서드의 오버로드 18개를 포함합니다. 이 중 16개는 인수가 하나뿐인데, 이는 `bool`, `byte`, `sbyte`, `byte[]`, `char`, `char[]`, `string`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`, `double`, `decimal` 형식의 객체입니다.

이 `Write` 메서드들은 데이터 형식에 관한 어떤 정보도 저장하지 않습니다. 각 형식은 필요한 만큼의 바이트를 사용합니다. 예를 들어, `float`은 4바이트로 저장됩니다. `bool`은 1바이트가 필요합니다. 배열의 크기는 저장되지 않습니다. 256요소 바이트 배열은 256바이트로 저장됩니다.

파일에 저장된 문자열은 7비트로 인코딩된 정수로 저장된 바이트 길이가 앞에 옵니다. (7비트 정수 인코딩은 정수를 7비트 청크로 저장하기 위해 필요한 만큼의 바이트를 사용합니다. 첫 번째 저장 바이트는 정수의 최하위 7비트이고, 이런 식으로 이어집니다. 각 바이트의 상위 비트는 더 많은 바이트가 있으면 1입니다. `BinaryWriter` 클래스는 이 인코딩을 수행하는 `Write7BitEncodedInt`라는 이름의 protected 메서드를 포함합니다.)

또한, 두 `Write` 메서드는 바이트나 char 배열에서 여러 바이트나 문자를 쓸 수 있게 합니다. `BinaryWriter` 클래스는 `Seek` 메서드, `Flush` 메서드, 그리고 `BinaryWriter`가 기반하는 기저 스트림을 닫는 `Close` 메서드를 포함합니다.

`BinaryReader` 클래스에는 모든 다양한 형식을 읽는 개별 메서드가 있습니다: `ReadBoolean`, `ReadByte`, `ReadBytes`(배열용), `ReadSByte` 등. 이 메서드들은 스트림 끝에 도달했으면 `EndOfStreamException` 형식의 예외를 던집니다.

대부분의 경우, 프로그램은 접근하는 이진 형식에 대한 친밀한 지식을 가지므로, 보통 스트림 끝 조건을 피할 수 있습니다. 하지만 최대한의 보호를 위해, 손상된 파일을 만나는 경우를 대비하여 읽기 문장을 `try` 블록에 넣어야 합니다.

`PeekChar`와 `Read` 메서드는 파일의 다음 char를 반환합니다. 생성자에서 인코딩을 지정하지 않으면 UTF-8 인코딩이 가정됩니다. 메서드는 스트림 끝에 도달했으면 -1을 반환합니다.

## Environment 클래스 (The Environment Class)

`System` 네임스페이스의 `Environment` 클래스에는 `GetLogicalDrives`라는 이름의 메서드가 있는데, 이는 사용자 시스템의 모든 드라이브를 "A:\", "C:\" 등의 형태로 담은 문자열 배열을 반환합니다. .NET 2.0에서 이 메서드는 `System.IO` 네임스페이스의 `DriveInfo` 클래스 도입으로 거의 한물갔습니다.

인수가 드라이브 문자인 생성자를 사용하여 `DriveInfo` 형식의 객체를 생성할 수 있습니다:

```csharp
DriveInfo info = new DriveInfo("C");
```

하지만 아마 시스템의 각 드라이브마다 하나씩 `DriveInfo` 객체의 배열을 반환하는 정적 `GetDrives` 메서드를 더 많이 쓸 것입니다:

```csharp
DriveInfo[] infos = DriveInfo.GetDrives();
```

`DriveInfo`의 `DriveType` 속성은 `DriveType` 열거형의 멤버인데, 이는 `Removable`, `Fixed`, `CDRom` 같은 멤버를 가집니다. `DriveInfo` 클래스에는 다른 속성도 있는데, 그 대부분이 시스템의 모든 드라이브에 관한 정보를 표시하는 이 작은 프로그램으로 시연됩니다.

**GetMyDrives.cs**

```csharp
//--------------------------------------------
// GetMyDrives.cs (c) 2006 by Charles Petzold
//--------------------------------------------
using System;
using System.IO;

class GetMyDrives
{
    static void Main()
    {
        DriveInfo[] infos = DriveInfo.GetDrives();

        foreach (DriveInfo info in infos)
        {
            Console.Write("{0} {1}, ", info.Name, info.DriveType);

            if (info.IsReady)
                Console.WriteLine("Label: {0}, Format: {1}, Size: {2:N0}",
                                  info.VolumeLabel, info.DriveFormat, 
                                  info.TotalSize);
            else
                Console.WriteLine("Not ready");
        }
    }
}
```

프로그램이 시스템이 드라이브에 접근해야 하는 정보를 표시하려 시도하기 전에 `IsReady` 속성을 확인하는 것에 주목하십시오. 그 확인이 없으면, 드라이브가 준비되지 않은 경우 일부 속성이 예외를 발생시킬 수 있습니다. 제가 이 글을 쓰면서 사용하는 시스템에서 프로그램은 다음 정보를 표시합니다:

```
A:\ Removable, Not ready
C:\ Fixed, Label: Windows XP Pro, Format: NTFS, Size: 52,427,898,880
D:\ Fixed, Label: Available, Format: NTFS, Size: 52,427,898,880
E:\ Removable, Not ready
F:\ CDRom, Not ready
G:\ CDRom, Not ready
H:\ Fixed, Label: Windows Vista, Format: NTFS, Size: 32,570,863,616
I:\ Removable, Label: BOOKS, Format: FAT, Size: 1,041,989,632
```

`Fixed` 드라이브는 모두 단일 하드 드라이브의 파티션입니다. 두 번째 `CDRom` 드라이브는 사실 DVD 드라이브인데, `DriveInfo`는 그것을 구별하지 않습니다. A 드라이브는 물론 거의 사용하지 않는 플로피 드라이브입니다. E 드라이브는 내장 Iomega Zip 드라이브(역시 요즘 거의 사용하지 않음)이고, I는 USB 플래시 드라이브이자 제 가장 귀중한 소유물 중 하나입니다.

정적 `Environment.GetFolderPath` 메서드는 5장에서 별칭 My Documents에 대응하는 현재 사용자의 실제 디렉터리를 표시하기 위해 시연되었습니다. `GetFolderPath`의 인수는 `Environment.SpecialFolder` 열거형의 멤버입니다. My Documents의 경우, 열거형 멤버는 `Personal`입니다.

이 `SpecialFolder` 열거형은 `Environment` 클래스 안에 정의되어 있다는 점에서 다소 이상합니다. 다음과 같이 `GetFolderPath`를 호출하는 대신

```csharp
Environment.GetFolderPath(SpecialFolder.Personal)    // 작동하지 않습니다!
```

`SpecialFolder` 앞에 그것이 정의된 클래스를 붙여야 합니다:

```csharp
Environment.GetFolderPath(Environment.SpecialFolder.Personal)
```

다행히, 이런 종류의 클래스와 열거형의 조직은 드뭅니다.

다음 프로그램은 정적 `Enum.GetValues` 메서드를 사용하여 `Environment.SpecialFolder` 열거형의 모든 멤버를 배열로 얻습니다. 그런 다음 `foreach`를 사용하여 배열을 순회하면서 열거형의 각 멤버와 연관된 디렉터리를 표시합니다.

**ShowSpecialFolders.cs**

```csharp
//---------------------------------------------------
// ShowSpecialFolders.cs (c) 2006 by Charles Petzold
//---------------------------------------------------
using System;

class ShowSpecialFolders
{
    static void Main()
    {
        Environment.SpecialFolder[] folders = (Environment.SpecialFolder[])
                        Enum.GetValues(typeof(Environment.SpecialFolder));

        foreach (Environment.SpecialFolder folder in folders)
            Console.WriteLine("{0}: {1}", folder, 
                              Environment.GetFolderPath(folder));
    }
}
```

`Environment` 클래스에는 `Environment.SpecialFolder.System` 인수를 가진 `GetFolderPath`와 같은 디렉터리를 반환하는 get 전용 `SystemDirectory` 속성이 있습니다.

정적 `Environment.CurrentDirectory` 속성은 프로그램이 애플리케이션의 현재 드라이브와 디렉터리를 얻거나 설정할 수 있게 합니다. 디렉터리를 설정할 때, 부모 디렉터리를 나타내는 ".." 문자열을 포함하여 상대 디렉터리 경로를 사용할 수 있습니다. 다른 드라이브의 루트 디렉터리로 바꾸려면, 다음과 같이 드라이브 문자를 사용합니다:

```csharp
Environment.CurrentDirectory = "D:\\";
```

## 파일 및 경로 이름 파싱 (File and Path Name Parsing)

때때로 파일 이름과 경로 이름을 파싱하고 스캔해야 합니다. 프로그램에 정규화된 파일 이름이 있고 디렉터리나 드라이브만 필요할 수 있습니다.

`System.IO` 네임스페이스에 정의된 `Path` 클래스는 이런 작업을 쉽게 해 주는 정적 메서드와 정적 읽기 전용 필드로만 구성됩니다.

`Path` 클래스의 여러 정적 메서드는 문자열 형태의 경로 이름 인수를 받아 그것에 관한 정보를 반환합니다:

- `Path.IsPathRooted`는 경로 이름이 드라이브나 백슬래시로 시작하는지 알려 줍니다.
- `Path.HasExtension`은 파일 이름에 확장자가 있는지 알려 줍니다.
- `Path.GetFileName`은 파일 경로의 파일 이름 부분만 반환합니다.
- `Path.GetFileNameWithoutExtension`은 확장자 없는 파일 이름을 반환합니다.
- `Path.GetExtension`은 파일 이름 확장자만 반환합니다.
- `Path.GetDirectoryName`은 파일 경로의 디렉터리 경로만 반환합니다.
- `Path.GetFullPath`는 가능하면 현재 드라이브와 디렉터리를 파일 경로 앞에 붙입니다.
- `Path.GetPathRoot`는 초기 드라이브나 백슬래시(있다면)를 얻습니다.

이 메서드들 중 어느 것도 경로나 파일이 실제로 존재할 것을 요구하지 않습니다. 그것들은 사실 가능하면 현재 드라이브와 디렉터리를 조합하여 어떤 문자열 파싱과 조작을 수행할 뿐입니다.

`Path.Combine` 메서드는 두 인수를 갖습니다. 메서드는 경로 이름(첫 번째 인수)을 경로 및/또는 파일 이름(두 번째 인수)과 결합합니다. 이 작업에는 문자열 연결 대신 `Path.Combine`을 사용하십시오. 그렇지 않으면, 첫 번째 인수 끝이나 두 번째 인수 시작에 백슬래시가 있는지 걱정해야 합니다.

`Path.ChangeExtension` 메서드도 두 인수를 갖습니다. 경로 이름이나 파일 이름과, 마침표를 포함한 새 확장자입니다. 확장자를 제거하려면 두 번째 인수를 `null`로 설정합니다.

세 메서드는 임시 데이터를 저장하기 위한 적절한 디렉터리를 반환합니다. `TempPath`는 디렉터리 이름을 반환하고, `GetTempFileName`과 `GetRandomFileName`은 모두 정규화된 고유 파일 이름을 반환합니다.

`Path` 클래스의 읽기 전용 필드는 파일 및 경로 이름에 사용되는 문자를 저장합니다.

## 평행 클래스 (Parallel Classes)

또 다른 흔한 파일 I/O 작업은 특정 디렉터리의 모든 파일과 하위 디렉터리 목록을 얻는 것입니다. 역사적으로, 이 작업은 항상 다소 어색했습니다. C 프로그래밍 언어와 연관된 표준 라이브러리는 그런 기능을 포함하지 않았는데, 아마 UNIX 디렉터리 목록이 프로그램이 직접 접근하고 파싱할 수 있는 텍스트 파일이었기 때문일 것입니다.

네 클래스가 파일과 디렉터리에 관한 정보를 제공합니다: `Directory`, `File`, `DirectoryInfo`, `FileInfo`:

```
Object
 Directory
 File
 MarshalByRefObject
  FileSystemInfo (abstract)
   DirectoryInfo
   FileInfo
```

`Directory`와 `File` 클래스는 정적으로 선언되어, 정적 메서드만 담고 있다는 뜻입니다. 반면, `DirectoryInfo`와 `FileInfo`는 정적 속성이나 메서드를 담고 있지 않습니다. 이 클래스들을 사용하려면 `DirectoryInfo`나 `FileInfo` 형식의 객체를 생성해야 합니다.

이름이 시사하듯이, `Directory`와 `DirectoryInfo` 모두 비슷한 메서드를 제공하는데, 다만 `Directory` 메서드는 정적이고 디렉터리 이름인 인수를 필요로 합니다. `DirectoryInfo` 속성과 메서드는 정적이 아닙니다. 생성자 인수가 속성과 메서드가 적용되는 디렉터리 이름을 나타냅니다.

마찬가지로, `File`과 `FileInfo` 클래스는 비슷한 메서드를 제공하는데, 다만 정적 `File` 메서드에서는 특정 파일 이름을 나타내고 `FileInfo` 생성자에서 파일 이름을 지정하여 `FileInfo`의 인스턴스를 생성합니다.

특정 파일에 관한 정보가 필요하다면, `File`이나 `FileInfo`(또는 디렉터리에 대해서도 마찬가지로 `Directory`나 `DirectoryInfo`) 중 어느 것을 사용하는 것이 최선인지 궁금할 수 있습니다. 정보 항목이 하나만 필요하다면 아마 정적 클래스를 사용하는 것이 가장 쉽습니다. 하지만 여러 항목이 필요하다면 `FileInfo`나 `DirectoryInfo` 형식의 객체를 생성한 다음 인스턴스 속성과 메서드를 사용하는 것이 더 합리적입니다. 하지만 한 클래스를 다른 것보다 우선하여 사용해야 한다는 압박을 느끼지 마십시오.

## 디렉터리 작업 (Working with Directories)

`DirectoryInfo` 클래스의 속성이나 메서드를 사용하려면, `DirectoryInfo` 객체가 필요합니다. 그런 객체를 얻는 한 가지 방법은 `DirectoryInfo` 생성자를 사용하는 것입니다:

```csharp
DirectoryInfo dirinfo = new DirectoryInfo(strPath);
```

디렉터리가 존재할 필요는 없습니다. 실제로, 새 디렉터리를 생성하고 싶다면 `DirectoryInfo` 형식의 객체를 생성하는 것이 첫 단계입니다.

`DirectoryInfo` 형식의 객체를 생성한 후, `Exists` 속성으로 디렉터리가 존재하는지 판단할 수 있습니다. 디렉터리가 존재하지 않더라도, 마치 존재하는 것처럼 그것에 관한 정보를 얻을 수 있습니다. `Name`(하위 디렉터리만), `FullName`(정규화된 디렉터리), `Extension`(있다면) 같은 것들입니다. `Parent`와 `Root` 속성 모두 `DirectoryInfo` 형식의 객체를 반환합니다.

`DirectoryInfo`의 몇 가지 속성은 `Directory` 클래스에 정적 메서드로도 중복됩니다. 이것들은 `Exists`, `GetDirectoryRoot`, `GetParent`입니다.

존재하지 않는 디렉터리를 기반으로 `DirectoryInfo` 객체를 생성할 수 있습니다. 그런 다음 `Create` 메서드를 호출하여 그 디렉터리를 디스크에 생성할 수 있습니다. 디렉터리에서 `CreateSubdirectory`를 호출할 수도 있습니다:

```csharp
DirectoryInfo subdir = dirinfo.CreateSubdirectory(strSubPath);
```

`CreateSubdirectory`는 새 디렉터리에 관한 정보를 가진 또 다른 `DirectoryInfo` 객체를 반환합니다. 나타낸 디렉터리가 이미 존재하면 예외가 던져지지 않습니다. `DirectoryInfo` 객체를 생성하는 데 사용된 디렉터리 이름(또는 `CreateSubdirectory` 메서드에 전달된 이름)은 여러 수준의 디렉터리 이름을 담을 수 있습니다.

`DirectoryInfo` 객체를 생성할 때 디렉터리가 존재하지 않다가 `Create`를 호출하면, `Exists` 속성이 갑자기 `true`가 되지는 않습니다. `DirectoryInfo` 정보를 새로 고치려면 `Refresh` 메서드를 호출해야 합니다.

`Directory` 클래스에도 새 디렉터리를 생성하는 정적 메서드가 있습니다. `Directory`와 `DirectoryInfo` 모두 디렉터리를 제거하는 `Delete`라는 이름의 메서드를 가집니다. 두 클래스 모두 삭제가 모든 파일과 하위 디렉터리도 포함할지 나타내는 `bool` 인수를 지정할 수 있게 해 주는 `Delete` 오버로드를 가집니다. 그렇지 않으면, 디렉터리가 비어 있어야 하며 그러지 않으면 예외가 던져집니다.

`DirectoryInfo`에는 디렉터리의 `Attributes`, `CreationTime`, `LastAccessTime`, `LastWriteTime`을 얻을 수 있게 해 주는 읽기-쓰기 속성 네 개가 있습니다. (`Attributes`를 제외하고, 이 속성들은 `Directory` 클래스에 정적 메서드로 중복됩니다.) `Attributes` 속성은 `FileAttributes` 열거형 멤버의 비트별 조합입니다. 이 열거형의 각 멤버는 `ReadOnly`, `Hidden`, `System`, `Directory`, `Archive` 등 꽤 익숙한 이름을 가지며, 각 멤버의 숫자 값은 2의 거듭제곱입니다. 비트가 설정되었는지 테스트하려면 비트 AND 연산자를 사용하고 싶을 것입니다. `dirinfo`가 `DirectoryInfo` 형식의 객체라면, 다음 식은 0이 아닙니다:

```csharp
dirinfo.Attributes & FileAttributes.Directory
```

`DirectoryInfo`의 `MoveTo` 메서드나 정적 `Directory.Move` 메서드로 디렉터리와 그 내용을 같은 디스크의 다른 위치로 옮길 수 있습니다.

여기서 다루고 싶은 `Directory`와 `DirectoryInfo`의 나머지 메서드는 모두 디렉터리의 파일이나 하위 디렉터리 배열을, 또는 와일드카드(물음표와 별표)를 사용하여 지정된 패턴과 일치하는 파일이나 디렉터리만 얻습니다.

`Directory` 클래스의 정적 메서드는 모두 문자열 배열을 반환합니다. `Directory.GetDirectories`는 디렉터리 경로와 선택적 검색 패턴을 필요로 하며 지정된 디렉터리의 모든 하위 디렉터리 배열을 반환합니다. 마찬가지로, `Directory.GetFiles`는 디렉터리의 파일 배열을 반환합니다. `Directory.GetFileSystemEntries`는 하위 디렉터리와 파일을 반환합니다. 이 마지막 메서드는 용도가 제한적입니다. 얻는 것이 문자열 배열뿐이기 때문에, 아마 어느 것이 하위 디렉터리이고 어느 것이 파일인지 즉시 알 수 없을 것입니다.

`DirectoryInfo` 클래스에는 비슷한 인스턴스 메서드가 있습니다. 하지만 이 메서드들은 문자열 배열을 반환하지 않습니다. `GetDirectories` 메서드는 `DirectoryInfo` 객체의 배열을 반환합니다:

```csharp
DirectoryInfo[] subdirs = GetDirectories();
```

마찬가지로, `GetFiles` 메서드는 `FileInfo` 객체의 배열을 반환하고, `GetFileSystemInfos` 메서드는 `FileSystemInfo` 객체의 배열을 반환합니다. 이 마지막 메서드는 하위 디렉터리와 파일을 모두 반환하지만, `Attributes` 속성의 `FileAttributes.Directory` 비트를 검사하여 어느 것이 어느 것인지 즉시 알 수 있습니다.

이 메서드들은 앞에서 보인 `HexDump` 프로그램이 와일드카드 파일 지정과 작동하도록 향상시킬 수 있게 합니다. 다음은 `WildCardHexDump`입니다.

**WildCardHexDump.cs**

```csharp
//----------------------------------------------
// WildCardHexDump.cs © 2001 by Charles Petzold
//----------------------------------------------
using System;
using System.IO;

class WildCardHexDump: HexDump
{
     public new static int Main(string[] strArgs)
     {
         if (strArgs.Length > 0)
         {
             foreach (string strFileName in strArgs)
                 ExpandWildCard(strFileName);
         }
         else
         {
             string strFileName;

             do
             {
                 Console.Write("Enter filename (or Enter to end): ");
                 strFileName = Console.ReadLine();
                 if (strFileName.Length > 0)
                     ExpandWildCard(strFileName);
             }
             while (strFileName.Length > 0);
         }
         return 0;
     }
     static void ExpandWildCard(string strWildCard)
     {
          string[] strFiles; 

          try
          {
               strFiles = Directory.GetFiles(strWildCard);
          }
          catch 
          {
               try
               {
                    string strDir  = Path.GetDirectoryName(strWildCard);
                    string strFile = Path.GetFileName(strWildCard);

                    if (strDir == null || strDir.Length == 0)
                         strDir = ".";

                    strFiles = Directory.GetFiles(strDir, strFile);
               }
               catch
               {
                    Console.WriteLine(strWildCard + ": No Files found!");
                    return;
               }
          }
          if (strFiles.Length == 0)
               Console.WriteLine(strWildCard + ": No files found!");

          foreach(string strFile in strFiles)
               DumpFile(strFile);
     }
}
```

`WildCardHexDump` 클래스는 `HexDump` 클래스로부터 파생하므로, 프로젝트는 HexDump.cs에 대한 링크가 필요합니다. `WildCardHexDump`에 자체 `Main` 메서드가 있기 때문에, 그 메서드는 C# 컴파일러의 경고 메시지를 피하기 위해 `new` 키워드가 필요합니다. 또한, C# 컴파일러에게 어느 `Main` 메서드가 프로그램의 실제 진입점인지 나타내야 합니다. Visual Studio에서 Project Properties 페이지를 열고, 왼쪽에서 Application 탭을 선택한 다음, Startup Object 드롭다운에서 `WildCardHexDump`를 선택하여 이를 합니다.

일반 와일드카드 외에, 디렉터리 이름만 인수로 지정할 수 있기를 원했습니다. 예를 들어, `C:\`가 `C:\*.*`와 동등하기를 원했습니다. `ExpandWildCard` 메서드는 `Directory.GetFiles` 호출로 특정 인수에 대한 모든 파일을 얻으려 시도하면서 시작합니다. 이 호출은 `strWildCard`가 디렉터리만 지정하면 작동합니다. 그렇지 않으면 예외를 던지는데, 그래서 그것이 `try` 블록에 있습니다. `catch` 블록은 명령줄 인수에 경로와 파일 이름 구성 요소가 있다고 가정하고, `Path`의 정적 `GetDirectoryName`과 `GetFileName` 메서드를 사용하여 이 구성 요소를 얻습니다. 하지만 `Directory`의 `GetFiles` 메서드는 `null`이거나 빈 문자열인 첫 번째 인수를 원하지 않습니다. `GetFiles`를 호출하기 전에, 프로그램은 경로 이름을 현재 디렉터리를 나타내는 "."로 설정하여 그 문제를 피합니다.

## 파일 조작과 정보 (File Manipulation and Information)

`Directory`와 `DirectoryInfo` 클래스처럼, `File`과 `FileInfo` 클래스는 매우 비슷하고 많은 기능을 공유합니다. `Directory` 클래스처럼, `File` 클래스는 정적이고 전적으로 정적 메서드로 구성됩니다. 모든 메서드의 첫 번째 인수는 파일 이름을 나타내는 문자열입니다. `FileInfo` 클래스는 `FileSystemInfo`로부터 상속합니다. 전체 또는 상대 디렉터리 경로를 포함할 수 있는 파일 이름을 기반으로 `FileInfo` 형식의 객체를 생성합니다:

```csharp
FileInfo fileinfo = new FileInfo(strFileName);
```

파일이 존재할 필요는 없습니다. 읽기 전용 속성 `Exists`, `Name`, `FullName`, `Extension`, `DirectoryName`(문자열을 반환), `Directory`(`DirectoryInfo` 객체를 반환), `Length`를 사용하여 파일이 존재하는지 판단하고 파일에 관한 다른 정보를 얻을 수 있습니다. `Exists` 속성만 `File` 클래스의 메서드로 중복됩니다.

`FileInfo`에는 가져올 수 있고 설정할 수 있는 속성 `Attributes`, `CreationTime`, `LastAccessTime`, `LastWriteTime`이 있습니다. 이 속성들은 `File` 클래스에 정적 메서드로 중복됩니다.

`FileInfo`의 `CopyTo`, `MoveTo`, `Delete` 메서드는 `File`의 `Copy`, `Move`, `Delete` 메서드로 중복됩니다.

`File` 클래스는 또한 새 파일을 생성하거나 기존 파일을 여는 메서드 모음을 담고 있습니다. 이 메서드들은 `DirectoryInfo` 객체에서 `GetFiles` 호출로 `FileInfo` 객체 배열을 얻었고 각 파일을 들여다보고 싶을 때 편리합니다.

`fileinfo`가 `FileInfo` 형식의 객체라면, 다음 메서드들은 모두 열린 `FileStream` 객체를 반환합니다. 이 호출들에서 `mode`는 `FileMode` 열거형의 멤버, `access`는 `FileAccess` 열거형의 멤버, `share`는 `FileShare` 열거형의 멤버입니다.

```csharp
FileStream fstream = fileinfo.Create();
FileStream fstream = fileinfo.Open(mode);
FileStream fstream = fileinfo.Open(mode, access);
FileStream fstream = fileinfo.Open(mode, access, share);
FileStream fstream = fileinfo.OpenRead();
FileStream fstream = fileinfo.OpenWrite();
```

다음 메서드들은 텍스트 파일을 생성하거나 엽니다:

```csharp
StreamWriter writer = fileinfo.CreateText();
StreamWriter writer = fileinfo.AppendText();
StreamReader reader = fileinfo.OpenText();
```

`File` 클래스에는 비슷한 정적 메서드가 있는데, 각각 파일 이름을 첫 번째 인수로 필요로 합니다. 하지만 이 정적 메서드들은 `FileStream`, `StreamReader`, `StreamWriter` 클래스의 적절한 생성자를 사용하는 것보다 실질적인 이점을 제공하지 않습니다. 실제로, `File` 클래스에 이 정적 메서드들이 존재한다는 것 자체가 제가 처음에 전체 `System.IO` 네임스페이스에서 가장 혼란스럽게 느낀 측면 중 하나였습니다. `FileStream` 속성과 메서드를 사용할 수 있도록 단지 `FileStream` 형식의 객체를 얻기 위해 `File` 같은 클래스를 사용하는 것은 말이 되지 않았습니다(그리고 여전히 그렇습니다). 단일 클래스가 목적에 충분하다면 그것을 고수하는 것이 더 쉽습니다.

## File 클래스 지름길 (File Class Shortcuts)

하지만 .NET 2.0에서 매우 합리적인 추가 정적 메서드가 `File` 클래스에 추가되었습니다. 이 메서드들은 한 문장으로 파일을 열고, 읽고(또는 쓰고), 닫을 수 있게 해 줍니다.

다음은 전체 파일을 읽는 정적 메서드입니다:

```csharp
byte[] buffer = File.ReadAllBytes(strPathName);
string strFile = File.ReadAllText(strPathName);
string[] strLines = File.ReadAllLines(strPathName);
```

텍스트 파일을 읽는 두 메서드는 선택적 `Encoding` 인수도 지정할 수 있게 합니다.

다음 메서드들에서 `buffer`는 바이트 배열이고 `lines`는 문자열 배열입니다.

```csharp
File.WriteAllBytes(strPathName, buffer);
File.WriteAllText(strPathname, strFileText);
File.AppendAllText(strPathName, strAppendText);
File.WriteAllLines(strPathName, lines);
```

텍스트 파일이 관련된 세 메서드는 선택적 `Encoding` 인수를 지정할 수 있게 합니다.

전체 파일을 교체하면서 그 과정에서 기존 파일을 백업 사본으로 만들 필요가 있다면, 역시 .NET 2.0에서 새로 추가된 `File.Replace` 메서드도 탐구하고 싶을 것입니다.

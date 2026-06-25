# .NET Book Zero (한국어 번역)

> **.NET Book Zero: What the C or C++ Programmer Needs to Know About C# and the .NET Framework**
> 원저: Charles Petzold / 버전 1.1 (2007년 1월 1일)

C와 C++ 프로그래머가 C#과 .NET Framework를 처음 배울 때 알아야 할 내용을 다루는 Charles Petzold의 무료 입문서 *.NET Book Zero*를 챕터별로 한국어로 번역한 저장소입니다.

원서는 튜토리얼 형식으로 순서대로 읽도록 쓰였으며, 콘솔(문자 모드) 프로그램을 중심으로 C# 언어와 .NET Framework 클래스 라이브러리의 기초를 설명합니다. 날짜를 표현하는 `Date` 클래스를 점진적으로 발전시키며 클래스·구조체·상속·연산자 오버로딩·인터페이스 등 객체 지향 개념을 자연스럽게 익히도록 구성되어 있습니다.

> 원서 및 최신 버전: <http://www.charlespetzold.com/dotnet>

---

## 번역에 대하여

- **본문 번역**: 존댓말 + 기술 용어는 한글(영어 병기) 방식.
- **코드 예제**: 원서의 소스코드(`DotNetBookZeroSourceCode10/`)에 있는 실제 `.cs` 파일을 그대로 코드 블록에 반영했습니다. 소스 폴더가 없는 장(1~3, 6~10, 28장 등)은 본문 코드 조각으로 처리했습니다.
- **코드 주석**: 설명용 주석은 한국어로 번역했고, 파일 헤더의 저작권 배너(`// FileName.cs (c) 2006 by Charles Petzold`)는 원문 그대로 유지했습니다.
- **옮긴이 주**: 집필 당시(2006~2007년) 기준의 URL·버전 정보, 원문의 오타 등에는 *옮긴이 참고* 표시를 추가했습니다.

> **시대적 배경**: 이 책은 .NET 3.0 / Visual Studio 2005 시절에 쓰였습니다. 명령줄 도구(`csc`, `ildasm`, `msbuild`)나 SDK 설치 안내는 당시 기준이며, 오늘날에는 [`dotnet` CLI](https://dotnet.microsoft.com/download)와 최신 Visual Studio / VS Code, [Microsoft Learn 문서](https://learn.microsoft.com/dotnet/)를 사용하면 됩니다. 다만 C# 언어와 .NET의 핵심 개념은 지금도 그대로 유효합니다.

---

## 목차

### 1부. 시작하기

| 장 | 제목 | 비고 |
|---|---|---|
| 1 | [이 책을 쓴 이유 (Why This Book?)](chapters/chapter-01.md) | |
| 2 | [왜 .NET인가? (Why .NET?)](chapters/chapter-02.md) | |
| 3 | [런타임과 SDK (Runtimes and SDKs)](chapters/chapter-03.md) | |
| 4 | [편집, 컴파일, 실행, 디스어셈블 (Edit, Compile, Run, Disassemble)](chapters/chapter-04.md) | 첫 프로그램 |
| 5 | [문자열과 콘솔 (Strings and the Console)](chapters/chapter-05.md) | |

### 2부. 언어 기초

| 장 | 제목 | 비고 |
|---|---|---|
| 6 | [기본 데이터 형식 (Primitive Data Types)](chapters/chapter-06.md) | |
| 7 | [연산자와 식 (Operators and Expressions)](chapters/chapter-07.md) | |
| 8 | [선택과 반복 (Selection and Iteration)](chapters/chapter-08.md) | |
| 9 | [스택과 힙 (The Stack and the Heap)](chapters/chapter-09.md) | 값 형식 vs 참조 형식 |
| 10 | [배열 (Arrays)](chapters/chapter-10.md) | |
| 11 | [메서드와 필드 (Methods and Fields)](chapters/chapter-11.md) | |
| 12 | [예외 처리 (Exception Handling)](chapters/chapter-12.md) | |

### 3부. 객체 지향 프로그래밍

| 장 | 제목 | 비고 |
|---|---|---|
| 13 | [클래스, 구조체, 객체 (Classes, Structures, and Objects)](chapters/chapter-13.md) | `Date` 클래스 시작 |
| 14 | [인스턴스 메서드 (Instance Methods)](chapters/chapter-14.md) | |
| 15 | [생성자 (Constructors)](chapters/chapter-15.md) | |
| 16 | [상등의 개념 (Concepts of Equality)](chapters/chapter-16.md) | |
| 17 | [필드와 속성 (Fields and Properties)](chapters/chapter-17.md) | |
| 18 | [상속 (Inheritance)](chapters/chapter-18.md) | `ExtendedDate` |
| 19 | [가상성 (Virtuality)](chapters/chapter-19.md) | 다형성, 박싱 |
| 20 | [연산자 오버로딩 (Operator Overloading)](chapters/chapter-20.md) | `SuperDate` |
| 21 | [인터페이스 (Interfaces)](chapters/chapter-21.md) | `IComparable` |

### 4부. .NET Framework 활용

| 장 | 제목 | 비고 |
|---|---|---|
| 22 | [상호 운용성 (Interoperability)](chapters/chapter-22.md) | P/Invoke |
| 23 | [날짜와 시간 (Dates and Times)](chapters/chapter-23.md) | `DateTime`, `TimeSpan` |
| 24 | [이벤트와 대리자 (Events and Delegates)](chapters/chapter-24.md) | |
| 25 | [파일과 스트림 (Files and Streams)](chapters/chapter-25.md) | `System.IO` |
| 26 | [문자열 이론 (String Theory)](chapters/chapter-26.md) | `StringBuilder` |
| 27 | [제네릭 (Generics)](chapters/chapter-27.md) | |
| 28 | [널 가능 형식 (Nullable Types)](chapters/chapter-28.md) | |

---

## 디렉터리 구조

```
net-book-zero/
├── README.md                      # 이 파일
├── DotNetBookZero11.pdf           # 원서 PDF
├── chapters/                      # 한국어 번역 (chapter-01.md ~ chapter-28.md)
└── DotNetBookZeroSourceCode10/    # 원서 예제 소스코드 (Chapter 04, 05, 11~27)
```

---

## 저작권

원서 *.NET Book Zero*의 저작권은 Charles Petzold에게 있습니다. 원서는 자유롭게 배포할 수 있으나(판매·수정 불가), 본 번역물 역시 원서의 라이선스를 따릅니다. 학습 목적의 비공식 번역이며, 상업적 이용이나 재배포 시 원저자의 정책을 반드시 확인하십시오.

원서 소개 페이지: <http://www.charlespetzold.com/dotnet>

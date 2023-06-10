## Rust setup for SAMSUNG
1. env. setup for curl/rust
>   export https_proxy="http://168.219.61.252:8080"
>   ref: nas1:~trupeace/env/proxy/README.md

2. install rust
>   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
>   rustup component add rustfmt clippy rls rust-analysis rust-src
>   rustup toolchain install nightly
>   rustup toolchain list
>   cargo install cargo-expand
>   rustup update


-----
## 1. Systems Programmers Can Have Nice Things
- 속도, 병렬성, 보안
- 미정의 동작
    + C프로그래밍 표준: 본 국제 표준이 요건을 부과하지 않는, 이식할 수 없거나 잘못된 프로그램 구문 요소 또는 잘못된 데이터를 사용할 때의 동작
- C/C++는 미정의 동작을 회피하기 위한 규칙이 수백 개. 프로그램가 회피해야할 책임

### Rust Shoulders the Load for You
- 미정의 동작(Dangling Pointer, Double Free, Null Dereference,...) -> 비정상동작, Crash, 보안결함
- 러스트 언어의 약속: 미정의 동작이 없다.
- 러스트의 목표: 안정성 + 쾌적한 사용성
- 미정의 동작을 컴파일 시점에 잡고 결함 발생시 오류메시지와 함께 안전하게 종료
- 버그가 있더라도 다른 부분이 망가질 가능성이 없으므로 디버깅이 단순해진다.

### Parallel Programming Is Tamed
- 메모리 안정성을 위한 제약 -> 데이터 경합이 없는 프로그램
- 동시성 도구: Mutex, CondVar, Channel, Atomics

### And Yet Rust Is Still Fast
- System Programming: 머신을 한꼐까지 사용
- 러스트: 효율적인 기본값을 가지고 설계, 메모리 사용방식과 프로세서의 관심이 할애되는 방식을 프로그래머가 제어

### Rust Makes Collaboration Easier
- 코드 공유와 재사용성
- Cargo and `crates.io`
- 협업 지원
    + trait, generic, fundamental types


-----
## 2. A Tour of Rust

### rustup and Cargo
- `rustup update`
- `cargo`: compilation manager, package manager
    + `cargo.toml`: manifest file for 패키지 메타데이터
- `rustc`: rust compiler
- `rustdoc`: 문서화 도구

### Rust Functions
- 정수 타입: [iu]<size>
    + i: signed, u: unsigend
    + <size>: bit크기: 8, 16, 32, 64, 128, size
- 변수: 불변, mut 만 변경 가능
- macro: `!`포함. `assert!`, `debug_assert!`
- code block: `{`, `}`
- if/while문: 조건에 `(`, `)` 불필요
- 함수 표현식: `;`가 없는 마지막 표현식이 함수의 반환 값

### Writing and Running Unit Tests
- `#[test]`: 테스트 함수 attribute
- `cargo test`

### Handling Command-Line Arguments
- `use std::env;`
- `env::args().skip(1)`: 첫번째인자(실행파일 이름)을 제외한 나머지 argments의 iterator
- 러스트는 예외가 없다. 모든 오류는 Result나 panic처리
    + `Result`: Ok(v), Err(e)
- Reference: `&`, `*`
- 오류상태로 종료: `expect`, `std::process::exit`
- `rustup doc --std`

### Serving Pages to the Web
- `Cargo.toml`
    + `actix-web = "1.0.8"`
    + `serde = { version = "1.0", features = ["derive"] }`
- 원시 문자열: `r#".."\.."#`
- `#[derive(Deserialize)]` attribute from serde

### Concurrency
- 메모리 오류 제거 위한 규칙 -> 데이터 경합이 없는 프로그램
- mutex, sharing read-only data, ownership
- 모든 러스트 함수는 thread-safe

#### What the Mandelbrot Set Actually Is
- `loop {}`
- `Option<T>`:  `Some(v)`, `None`
- `for i in 0..limit`
- docu. comment: `///`

#### Parsing Pair Command-Line Arguments
- generic function
    ```rust
    match s.find(separator) {
        None => None,
        Some(index) => {
            match (T::from_str(&s[..index]), T::from_str(&s[index + 1..])) {
                (Ok(l), Ok(r)) => Some((l, r)),
                _ => None
            }
        }
    }
    ```
- `<T: FromStr>`: FromStr 트레이트를 구현하는 임의의 타입 T(type parameter)에 대하여
- `_=> None`: wild card pattern `_`: 모든 것과 매칭 가능(default), 값은 무시
- struct 축약 표기법

#### Mapping from Pixels to Complex Numbers
- tuple: `pixel: (usize, usize)` -> `pixel.0`, `pixel.1`

#### Plotting the Set

#### Writing Image Files
- unit type: `()`: void와 유사
- `?` 연산자: expect()와 유사하나 panic대신 오류를 return

#### A Concurrent Mandelbrot Program
- `vec![v;n]`: 요소가 모두 v값인 길이 n짜리 벡터 생성
- `&mut pixel`: mutable reference 빌리기
- `crossbeam` crate: scoped thread등 유요한 동시성 기능 제공
- `bands.into_iter().enumerate()`: 
    + `iter(&T)`, `iter_mut(&mut T)`: borrow
    + `into_iter(T)`: move
- Closures
    + `|_| {...}`
    + `move |_| {...}`: 해당 cloure가 사용하는 변수들의 소유권을 갖는다.

#### Running the Mandelbrot Plotter

#### Safety Is Invisible
- 러스트의 동시성 지원: 컴파일러의 정적 검사

### Filesystems and Command-Line Tools
- `bat` crate: cat의 기능에 구문강조 추가
- `hyperfine` crate: 명령/파이프라인 실행에 대한 벤처마킹 기능
- [semantic versioning rules(유의적 버전 관리 규칙)](https://semver.org/lang/ko/)

#### The Command-Line Interface
- `#[derive(Debug)]`: `{:?}` in `println!`, `format!`
- `text-colorizer` crate: `"...".green().bold()`

#### Reading and Writing Files

#### Find and Replace
- `regex` crate: 


-----
## 3. Fundamental Types
- 타입 중심 설계
    + 단순함과 비용사이의 균형 <- 적합한 데이터 표현 선택
    + 메모리와 스레드 안정성 <- 타입시스템의 건전성
    + 유연성 <- 제네릭 타입과 트레이트
- Type inference
- Generic Function
- Rust Data Types
    + `()`: unit type, zero tuple
    + `char`: 32bit Unicode
    + `String`: utf8 문자열
    + `&i32`, `&mut i32`: 공유 레퍼런스, mutable reference
    + `&[u8]`, `&mut [u8]`: slice reference
    + `&dyn Any`, `&mut dyn Read`: trait object

### Fixed-Width Numeric Types
- 이름: 사용하는 표현 + 비트단위 크기 

#### Integer Types
- 바이트: u8
- 배열의 색인, 크기: usize
- 정수리터럴: type suffix 추가 가능, `1729usize`
- prefix: `0x`, `0o`, `0b`
- `_`: 자리 구분자, 0x00b0_33_44_777_1
- byte literal: `b'X'`
- 대리 표기법: `b'\'', b'\\', b'\n', b'\r', b'\t'`
- typecasting: `as`, `10_i8 as u16`, `1024_u16 as u8`
- `(-4_i32).abs()` != `-4_i32.abs()`

#### Checked, Wrapping, Saturating, and Overflowing Arithmetic
- Overflow: debug->panic, release->wrap-around 
- prefix: `checked_`, `wrapping_`, `saturating_`, `overflowing_`
- suffix(operation): `add`, `sub`, `mul`, `div`, `rem`, `neg`, `abs`, `pow`, `shl`, `shr`
- `checked_xxx` returns Option
- `overflowing_xxx` returns (result, overflowed)
    + `overflowing_shl`, `overflowing_shr`: overflow of shift value

#### Floating-Point Types
- `INFINITY`, `NEG_INFINITY`, +0, -0, `NAN`, `MIN`, `MAX`
- 31415.92e-4f64: 31415: 정수, 92:소수, e-4: 지수, f64: type suffix
- 정수, 부동소수간 암묵적 변환 불가
- 러스트는 암묵적인 수치변환을 거의 수행하지 않는다. as연산자로 명시적 변환 필요

### The bool Type
- either true or false
- if 조건은 반드시 bool 표현식이어야 한다.
    + `if x {...}` 가 아니라 `if x!=0 {...}`
- bool은 1byte

### Characters
- `char`: 32bit unicode
- 개별문자는 char, 문자열/텍스트 스트림은 utf-8
- unicode 표기는 `'\u{HHHHHH}'`
    + unicode중 ascii 코드범위는 `'\xHH'`: `'*'`, `'\x2A'`
    + 서로게이트쌍인 `0xd800-0xdbff`, `0xdc00-0xdfff` 및 `0x110000-`범위는 사용금지
- `u8 as char`은 가능 나머지는 `char` 변환 불가
- `std::char::from_u32` 는 Option return

### Tuples
- 요소는 `t.0`, `t.1` 같은 식으로 접근
    + 색인은 상수만 가능, 변수 불가
- 튜플은 요소의 타입이 다를 수 있으나 배열은 같아야 한다.
- 여러인자 반환시 사용 또는 간단한 struct로도 사용
- `()`: Zero Tuple, Unit Type
- 마지막 요소뒤 쉼표(후행 쉼표) 허용
    + 한개의 값을 갖는 tuple은 `(&str,)`처럼 후행 쉼표 필수

### Pointer Types
- 다른 값을 가리키는 값 표현

#### References
- 러스트의 기본 포인터 타입
- `&x`: x의 레퍼런스를 빌려온다.
- `*x`: x가 가리키는 값
- 레퍼런스는 Null이 될 수 없다.
- `&T`: 공유된 레퍼런스
- `&mut T`: 변경가능한 배타적 레퍼런스
- Single Writer or Multiple Readers rule

#### Boxes
- 힙에 값을 할당

#### Raw Pointers
- 원시 포인터: `*mut T`, `*const T`, C/C++의 포인터와 동일
- unsafe블럭안에서만 역참조 가능

### Arrays, Vectors, and Slices
- `[T; N]`: T타입의 값 N개 짜리 배열
- `Vec<T>`
- `&[T]` or `&mut [T]`: 공유 슬라이스, 변경가능 슬라이스

#### Arrays
- `let lazy: [u32; 6] = [1,2,4,7,11,16];`
- `let flag: = [1; 1000];`
- 러스트는 초기화되지 않은 배열을 위한 표기법은 없다.
- 배열의 길이는 타입의 일부이며 컴파일 타임에 고정
- 대부분의 메소드는 슬라이스의 것
- 배열->슬라이스 변환은 암묵적

#### Vectors
- Heap에 할당
- `let primes = vec![2,3,5,7];`
- `let flag = vec![0;rows*cols];`
- 벡터->슬라이스 변환은 암묵적
- 3 word 값(버퍼주소, 현재 길이, 용량)
- `Vec::with_capacity` 

#### Slices
- 배열이나 벡터의 한 영역
- fat pointer(첫번 째 요소 위치, 요소의 개수)
- 슬라이스 레퍼런스는 연속된 여러값을 가리키는 소유권이 없는 포인터
    + 일반적인 레퍼런스: 단일값을 가리키는 소유권 없는 포인터

### String Types
#### String Literals
- `"..."`
- 여러줄일때 각 줄이 `\`로 끝나면 새줄 문자와 다음줄의 선행 공백이 삭제
- 원시문자열: `r###"..."###`

#### Byte Strings
- `b"..."`: `&[u8, N]`
- `br".."`: 원시 바이트 문자열

#### Strings in Memory
- UTF-8로 heap에 저장
- &str: 적격한 UTF-8만 담는 &[u8]

#### String
- `&str`:`String` = `&[T]`:`Vec<T>`
- `to_string`: `&str`를 `String`변환, 문자열 복사 수반
- `to_owned`: 복사가 필요한 경우 `&T`형에 대해서는 `clone()`이 불가하여 `ToOwned` trait 구현된 경우 `to_owned()`로 복사 수행, &T를 빌려올수 있으면 수행가능
- `format!`
- `concat`, `join`

#### Using Strings
- 동일한 문자에 대해 여러개의 unicode존재시 rust는 서로 다른 값으로 처리

#### Other String-Like Types
- `String`, `&str`: unicode text
- `std::path::PathBuf`, `&Path`: 파일 이름
- `Vec<u8>`, `&[u8]`: binary data
- `OsString`, `&OsStr`: 환경변수, 명령줄 인수
- `std::ffi::CString`, `&CStr`: 널종료 문자열

### Type Aliases
- `type Bytes = Vec<u8>;`

### Beyond the Basics


-----
## 4. Ownership and Moves
- 메모리 관리에 대한 기대
    + 할당된 메모리가 원하는 시점에 지체없이 해제되어 메모리 사용량을 통제
    + No dangling pointer; dangling pointer -> 미정의 동작 -> crash or security holes
- 기존 방법
    + 안전 우선 진영(Python, JS, Ruby, Java, c#, Haskell,...) -> Garbage Collector(GC)
        * GC는 무겁고 메모리 해제 시점 이해하기 어려운 경우가 있다.
    + 제어 우선 진영(C/C++) -> 프로그래머가 책임
- Rust
    + 컴파일 시점 검사를 통해 Dangling Pointer, Double Free, Uninitialized Memory등 메모리 안전성 오류가 없음을 검증
    + 메모리 안전성 -> 데이터 경합 없음 -> 안전한 동시적 프로그래밍 주체
        * Multi-thread 특유의 비결정적 행동이 mutex, message channel, atomics 등의 기능 안에 격리

### Ownership
- 러스트는 소유의 개념이 언어자체에 내장되어 있다.
- 모든 값은 자신의 수명을 결정하는 소유자가 하나 뿐이다.
    + 소유자와 이들이 소유한 값은 트리 구조를 이룬다.
- 소유자가 drop되면 소유한 값도 drop된다.
    + Vec가 drop되면 할당된 heap 공간도 해제
    + Box가 drop되면 할당된 heap 공간도 해제
- 변수는 자신의 값을 소유하고 변수는 선언된 코드블럭을 벗어날 때 drop된다.
- struct, tuple, array, vector도 자신의 요소들을 소유한다.
- 러스트는 보통 명시적으로 drop하지 않고 범위 벗어나거나 요소를 삭제할 때 소유 관계 트리에서 제거되면 drop한다.
- 소유의 확장
    + 값의 소유자가 바뀔 수 있다. -> 이동
    + Copy Type: 정수, 부동소수점 수, 문자 등은 소유규칙 적용대상에서 제외한다.
    + 여러 소유자가 필요한 경우를 위해 레퍼런스 카운터 기반 포인터 `Rc<T>`, `Arc<T>` 를 제공한다.
    + 값이면 레퍼런스를 빌릴수 있다. 레퍼런스는 한정된 수명을 지닌 소유권이 없는 포인터이다.

### Moves
- 1. 변수에 배정하거나, 2. 값을 함수에 전달하거나, 3. 값을 함수에서 반환할때 대부분 이동된다.
- 언어별 Assignment(배정)
    + Python: 레퍼런스 카운터 기반 -> Reference Counter==0인 경우 GC
    + C++: 벡터의 복사본 생성 -> 깊은 복사시 비용이 커진다.
- Rust 
    + 배정시 원주인의 값을 새주인으로 옮기고 원주인은 미초기화 상태로 남겨둔다.
    + 복사본이 필요한 경우 명시적으로 요청한다. -> C++형태 지원
    + `Rc<T>`, `Arc<T>` 레퍼런스 카운트 기반 포인터를 제공한다. -> Python 형태 지원

#### More Operations That Move
- 변수에 재배정하는 경우 기존값은 drop된다.
- 러스트는 Copy Type을 제외한 모든 곳에 Move Semantics(이동의미론)을 적용한다.
    + 새 값을 생성할때(구조체 초기화시 전달되는 String값)
    + 함수의 return값
    + 함수로 전달되는 parameters
- move의 적용 대상은 stack에 저장되는 변수의 값이지 heap공간이 아니다. 러스트 컴파일러는 데이터 이동시 중간 과정 없이 최종 위치로 전달하는 등의 최적화를 수행한다.

#### Moves and Control Flow
- `loop {...}`안에서 변수 이동은 할 수 없다.
    + 다음 반복전에 변수에 새로운 값이 배정되는 경우는 허용

#### Moves and Indexed Content
- `let e = vector[2];`와 같이 vector의 특정 요소를 다른 변수에 대입하는 형태의 이동은 불가하다.
    + 레퍼런스를 쓰거나
    + `pop`, `swap_remove`, `replace`를 통해 적적하게 해당 요소를 밖으로 이동시킬 수 있다.
- 구조체내의 요소등에서 이동이 필요한 경우 해당 변수를 Option으로 구현할 수 있다.
    ```rust
    let first_name = std::mem::replace(&mut composers[0].name, None);
    assert_eq!(first_name, Some("Palestrina".to_string()));
    assert_eq!(composers[0].name, None);
    ```
- `Option<T>`는 `task`메소드를 제공하며 해당 함수는 `mem::replace(self, None)`로 구현되어 있다.
    `let first_name = composers[0].name.take();`

### Copy Types: The Exception to Moves
- 정수나 문자 같은 단순한 type은 배정시 stack상에 완벽한 복제본이 생기므로 메모리 안전성 문제가 없다.
- integer, floating point, char, bool + copy type으로만 구성된 tuple, Array
    + `String`, `File`, `Box<T>` 등 drop시 heap해제와 같은 특별한 처리가 필요한 type은 Copy가 될 수 없다.
- struct, enum은 기본 상태에서 copy가 아니나 구성요소가 모두 copy인 경우 `#[derive(Copy, Clone)]` attribute를 정의에 추가하여 Copy Type으로 만들수 있다.
    + Type을 copy로 만들려면 구현자의 확실한 의지 표명이 필요하다.
    + None Copy Type을 복사하려면 `clone` 호출처럼 명시적이어야 한다.

### Rc and Arc: Shared Ownership
- Arc는 스레드간 공유를 지원하고 Rc는 공유 불가한 대신 좀 더 빠르다.
- Rc는 레퍼런스 카운트를 내장한 힙에 할당된 T를 가리키는 포인터이다.
    + `let s = Rc<String>::new("hello")`시 
        * Stack에는 Rc 변수 (Reference)
        + heap1에는 Reference Counter + String 값(address, capacity, length)
        + heap2에는 "hello"를 저장하는 String buffer가 생성
- Rc 포인터가 소유한 값은 변경할 수 없다. (Mutable이 아니다)
    + interior mutability(내부가변성)을 이용해 변경 가능
    `Rc::new(RefCell::new(Thing { num: 50 }));`
- [AI] `std::rc::Weak`: weak pointer. Rc 포인터 순환 구조 형성을 피하기 위한 기법
    + [weak pointer](https://taegit.tistory.com/17)
    + Weak는 Reference Count를 증가시키지 않는다. 따라서 참조시 실패할 가능성이 있으며 upgrade시 `Option<Rc<T>`로 변환된다.


-----
## 5. References
- `Box<T>` 힙포인터, `String`/`Vec` 값 내부의 포인터는 모두 소유권을 갖는 포인터이다.
- 레퍼런스는 소유권을 갖지 않는 포인터 타입이다.
    + 레퍼런스는 가리키는 대상보다 오래 살아서는 안된다.
    + 레포런스는 값을 borrow했다가 돌려준다.

### References to Values
- `show(table: Table)`로 정의된 함수를 `show(table)`과 같이 호출하면 table이 이동하고 호출부의 table이 미초기화상태가 된다.
- 레퍼런스를 쓰면 소유권에 영향을 주지 않고 값에 접근가능하다.
    + 공유된 레퍼런스(shared reference): `&T`, `&e`, 읽기 전용, shared reference는 Copy이다.
    + 변경가능한 레퍼런스(mutable reference): `&mut T`, `&mut e`, RW 가능, 배타적(같은 값을 사용하는 다른 모든 레퍼런스 사용불가), mutable reference는 Copy가 아니다.
- multiple reader or single writer 규칙
- `show(table: &Table)`선언 및 `show(&table)`로 호출 -> 함수 호출 완료후 reference는 drop되어도 호출부의 table은 여전히 소유권 있음
- 값전달(pass by value): 소유권이 함수안으로 이동
- 레퍼런스전달(pass by reference): 레퍼런스를 통해 함수가 접근 권한 획득, 소유권이동은 발생하지 않음
    + 단 레퍼런스가 살있는 동안 원래값은 R만 가능하거나(shared reference) RW 모두 불가(mutable reference)

### Working with References

#### Rust References Versus C++ References
- C++ reference와 Rust reference는 모두 머신수준의 주소
- Rust reference는 `&`연산자를 통해 명시적으로 만들어지고 `*`연산자를 통해 명시적으로 역참조된다.
- struct 요소 접근등을 할 때 쓰이니 `.`연산자는 왼쪽 피연산자를 암묵적으로 역참조한다.
    + `anime_ref.name` = `*anime_ref.name`     
- `.`연산자는 필요한 경우 왼쪽 피연산자의 레퍼런스를 빌려올수 있다.
    + `v.sort();` = `(&v).sort();`
#### Assigning References
- rust의 레퍼런스는 새로 배정할 수 있다.
    + c++의 경우 초기화때 배정후 다른 값의 레퍼런스로 변경 불가
    ```rust
    let mut r = &x;
    r = &y;
    ```

#### References to References
- 중첩된 reference인 경우 최종대상까지 역참조한다.
```rust
let r: &Point = &point;
let rr: &&Point = &r;
let rrr: &&&Point = &rr;
assert_eq!(rrr.y, 729);
```

#### Comparing References
- 비교연산자도 `.`연산자 처럼 최종 타겟까지 암묵적으로 역참조한다.
- 비교 연산시 레퍼런스의 메모리가 필요한 경우 `std::ptr::eq`를 사용한다.
    ```rust
    assert!(rrx == rry);    // 주소가 아니 x와 y의 값을 비교
    assert!(!std::ptr::eq(rx, ry)); // but occupy different addresses
    ```
- 비교하는 피연산자는 같은 타입이어야 한다.
    ```rust
    assert!(rx == rrx); // error: type mismatch: `&i32` vs `&&i32`
    assert!(rx == *rrx); // this is okay
    ```

#### References Are Never Null
- `Option<&T>`: `Some(x)` or `None`
- `Some(x)`은 x로 자동 변환되지 않는다. 따라서 None확인 과정이 반드시 코드에 들어가게 된다.

#### Borrowing References to Arbitrary Expressions
- 어떤 표현식도 가리지 않고 그 산출 값의 레퍼런스를 빌릴수 있다.
```rust
let r = &factorial(6);
// Arithmetic operators can see through one level of references. 숫자의 경우 비교시 ref와 값으로 다른 타입을 지원(?)
let x = 10;
assert_eq!(x + 1009, 1019); // okay
assert_eq!(&x + 1009, 1019); // okay
assert_eq!(&x + &1009, 1019); // okay
```  

#### References to Slices and Trait Objects
- 슬라이스 레퍼런스와 트레이트 객체는 단순 주소값의 레퍼런스가 아니라 fat pointer이다.
    + fat pointer: pointer + 추가 정보를 갖는 2 word 크기의 값
- slice reference: 시작 주소 + 길이
- trait objects: 값의 주소 + 트레이트 구현의 포인터

### Reference Safety
- 수명 매개 변수(lifetime parameter)

#### Borrowing a Local Variable
- Rust는 모든 reference 타입에 쓰임새에 맞는 제약조건 이 반영된 **수명**을 부여한다.
- 수명은 컴파일시점에만 존재한다.
- 수명
    + upper bound: 변수의 수명 $ \supset $ 변수에서 차용된 레퍼런스의 수명
    + lower bound: 레퍼런스를 저장하는 변수 수명 $ \supset $ 레퍼런스 수명

#### Receiving References as Function Arguments
```rust
static mut STASH: &i32 = &10;
fn f(p: &'static i32) {
    unsafe {
        STASH = p;
    }
}
static WORTH_POINTING_AT: i32 = 1000;
f(&WORTH_POINTING_AT)
```
- `static`: 전역 변수
    + 모든 static은 반드시 초기화되어야 한다.
    + 변경가능한 static은 not thread safe이므로 unsafe 블럭에서만 접근 가능하다.
- `'static ` 수명
    + static은 프로그램 내내 살아 있으므로 이를 쥐려는 레퍼런스, 이에 배정되는 값 모두 동일한 수명을 가져야 한다.
- 러스트에서는 function signature가 본문의 행동을 드러낸다.

#### Passing References to Functions
- 수명 매개변수는 함수 정의시에만 명시하고 호출시에는 쓰지않아도 자동 추론해준다.
 
#### Returning References
- 함수의 인수가 하나뿐이고 인수와 반환값의 타입이 모두 레퍼런스일때 러스트는 둘이 같은 수명을 가질 것이라고 가정한다.
- `fn smallest(v: &[i32]) -> &i32`는 `fn smallest<'a>(v: &'a [i32]) -> &'a i32`과 같다.

#### Structs Containing References
- 레퍼런스 타입을 다른 정의안에 둘 때 반드시 수명을 함께 기재하여야 한다.
    ```rust
    struct S {
        r: &'static i32
    }
    ```
    ```rust
    struct S<'a> {
        r: &'a i32
    }
    ```
- function signature가 함수에 전달되는 레퍼런스의 쓰임새를 드러낸다.
- 타입의 수명 매개변수가 타입안에 수명을 가진 레퍼런스의 존재 여부와 수명의 종류를 드러낸다.

#### Distinct Lifetime Parameters
```rust
struct S<'a, 'b> {
    x: &'a i32,
    y: &'b i32
}
```
- S의 요소 x와 y가 각각 독립된 수명 `'a`와 `'b`를 갖는다.

#### Omitting Lifetime Parameters
- 누가 어떤 수명을 가져야하는지 명백하면 수명을 생략할 수 있다.
    + `fn sum_r_xy(r: &i32, s: S) -> i32`
    + => `fn sum_r_xy<'a, 'b, 'c>(r: &'a i32, s: S<'b, 'c>) -> i32`
- 매개변수에 배정되는 수명이 하나뿐이면 그수명을 반환값에도 배정한다.
    + `fn first_third<'a>(point: &[i32; 3]) -> (&i32, &i32)`
    + => `fn first_third<'a>(point: &'a [i32; 3]) -> (&'a i32, &'a i32)`
- `self`매개변수를 받는 경우 self의 수명이 반환값에 배정된다.
    + `fn find_by_prefix(&self, prefix: &str) -> Option<&String>`
    + => `fn find_by_prefix(&'a self, prefix: &'b str) -> Option<&'a String>`
    + 의도와 다르면 언제든 수명을 명시적으로 기재할 수 있다.

### Sharing Versus Mutation
- 공유된 레퍼런스는 살아 있는 동안 참조대상을 읽기 전용으로 설정해 두기 때문에 참조 대상에
배정하거나 해당 값을 이동할 수 없다.
- `extend(&mut wave, &wave);`: 오류발생, wave 벡터의 mutable reference나 shared reference를 빌릴 수는 있지만 두 레퍼런스의 수명이 겹치는 것은 안된다.
- 러스트의 변경과 공유에 관한 규칙
    + 공유된 접근은 읽기 전용 접근이다.
    + 변경할 수 있는 접근은 배타적인 접근이다.
- 한 개의 스트럭쳐안에 여러 요소가 있는 경우 요소별로 따로 서로 다른 reference를 가질수 있다.
- C++의 두가지 버그, 자기 배정에 대처하지 못하는 것과 무효환된 이터레이터를 사용하는 것은 근본적으로 같은 종류의 버그이다.
- 러스트는 mutable reference를 배타적으로 취급해서 다양한 유형의 실수를 막아낸다.
- unsafe 코드를 쓰지 않는 동시적 러스트 프로그램은 구조적으로 데이터 경합이 생길 수 없다.
- C/C++의 const 키워드는 참조대상을 상수로 만들지 못하지만 rust의 shared reference는 reference 수명동안 참조대상을 변경할 수 없도록 만든다.

### Taking Arms Against a Sea of Objects
- 러스트는 소유 모델이 객체의바다(모두가 모두에게 의존하는 구조)를 어느정도 걸러 준다
- 러스트 포인터, 소유권, 데이터 흐름이 시스템 전반에서 한방향으로 흐르는 것을 선호한다.
- 러스트에서 순환 참조 구조를 만들려면 Rc와 함께 내부가변성등을 활용해야 한다.
- 러스트는 프로그램을 이해하는데 따르는 고통을 미래에서 현재로 옮겨낸다.
    + 러스트는 스레드 안정성을 이해하고 어느 정도 높은 수준의 아키텍처를 설계하도록 요구한다.


-----
## 6. Expressions

### An Expression Language
- 러스트는 표현식 언어이다; lisp의 철학
- if, match가 값을 산출 할 수 있다.
    + `let a = if cond {1} else {10}`같은 표현이 가능하므로 삼항연산자가 필요없다.
 
### Precedence and Associativity

![rust_expression_precedences](https://github.com/trupeace/mystudy/assets/4771446/8649602e-a607-4b8e-a643-c871158fa2fd)

 Expression type            | Example                                       | Related traits
 -------------------------- | --------------------------------------------- | ----------------
 Array literal              | `[1, 2, 3]`                                   | -
 Repeat array literal       | `[0; 50]`                                     | -
 Tuple                      | `(6, "crullers")`                             | -
 -----                      | -----                                         | -----
 Grouping                   | `(2 + 2)`                                     | -
 Block                      | `{ f(); g() }`                                | -
 Control flow expressions   | `if ok { f() }`                               | -
 ^                          | `if ok { 1 } else { 0 }`                      | -
 ^                          | `if let Some(x) = f() { x } else { 0 }`       | -
 ^                          | `match x { None => 0, _ => 1 }`               | -
 ^                          | `for v in e { f(v); }`                        | `std::iter::IntoIterator`
 ^                          | `while ok { ok = f(); }`                      | -
 ^                          | `while let Some(x) = it.next() { f(x); }`     | -
 ^                          | `loop { next_event(); }`                      | -
 ^                          | `break`                                       | -
 ^                          | `continue`                                    | -
 ^                          | `return 0`                                    | -
 Macro invocation           | `println!("ok")`                              | -
 Path                       | `std::f64::consts::PI`                        | -
 -----                      | -----                                         | -----
 Struct literal             | `Point {x: 0, y: 0}`                          | -
 Tuple field access         | `pair.0`                                      | Deref, DerefMut
 Struct field access        | `point.x`                                     | Deref, DerefMut
 Method call                | `point.translate(50, 50)`                     | Deref, DerefMut
 Function call              | `stdin()`                                     | `Fn(Arg0, ...) -> T`, `FnMut(Arg0, ...) -> T`, `FnOnce(Arg0, ...) -> T`
 Index                      | `arr[0]`                                      | Index, IndexMut, Deref, DerefMut
 Error check                | `create_dir("tmp")?`                          | -
 -----                      | -----                                         | -----
 Logical/bitwise NOT        | `!ok`                                         | Not
 Negation                   | `-num`                                        | Neg
 Dereference                | `*ptr`                                        | Deref, DerefMut
 Borrow                     | `&val`                                        | -
 -----                      | -----                                         | -----
 Type cast                  | `x as u32`                                    | -
 -----                      | -----                                         | -----
 Multiplication             | `n * 2`                                       | Mul
 Division                   | `n / 2`                                       | Div
 Remainder (modulus)        | `n % 2`                                       | Rem
 -----                      | -----                                         | -----
 Addition                   | `n + 1`                                       | Add
 Subtraction                | `n - 1`                                       | Sub
 -----                      | -----                                         | -----
 Left shift                 | `n << 1`                                      | Shl
 Right shift                | `n >> 1`                                      | Shr
 -----                      | -----                                         | -----
 Bitwise AND                | `n & 1`                                       | BitAnd
 -----                      | -----                                         | -----
 Bitwise exclusive OR       | `n ^ 1`                                       | BitXor
 -----                      | -----                                         | -----
 Bitwise OR                 | `n | 1`                                       | BitOr
 -----                      | -----                                         | -----
 Less than                  | `n < 1`                                       | std::cmp::PartialOrd
 Less than or equal         | `n <= 1`                                      | std::cmp::PartialOrd
 Greater than               | `n > 1`                                       | std::cmp::PartialOrd
 Greater than or equal      | `n >= 1`                                      | std::cmp::PartialOrd
 Equal                      | `n == 1`                                      | std::cmp::PartialEq
 Not equal                  | `n != 1`                                      | std::cmp::PartialEq
 -----                      | -----                                         | -----
 Logical AND                | `x.ok && y.ok`                                | -
 -----                      | -----                                         | -----
 Logical OR                 | `x.ok || backup.ok`                           | -
 -----                      | -----                                         | -----
 End-exclusive range        | `start .. stop`                               | -
 End-inclusive range        | `start ..= stop`                              | -
 -----                      | -----                                         | -----
 Assignment                 | `x = val`                                     | -
 Compound assignment        | `x *= 1`                                      | MulAssign
 ^                          | `x /= 1`                                      | DivAssign
 ^                          | `x %= 1`                                      | RemAssign
 ^                          | `x += 1`                                      | AddAssign
 ^                          | `x -= 1`                                      | SubAssign
 ^                          | `x <<= 1`                                     | ShlAssign
 ^                          | `x >>= 1`                                     | ShrAssign
 ^                          | `x &= 1`                                      | BitAndAssign
 ^                          | `x ^= 1`                                      | BitXorAssign
 ^                          | `x \|= 1`                                      | BitOrAssign
 -----                      | -----                                         | -----
 Closure                    | `|x, y| x + y`                                | -

- 연결가능한 대부분의 연산자는 왼쪽결합이다.(`a-b-c` = `(a-b)-c` != `a-(b-c)`
- compare, assign, range(`..`, `..=`) 연산자는 연결해 쓸 수 없다. (`a=b=c` 사용불가)

### Blocks and Semicolons
- 블록은 가장 일반적인 표현식이며 값을 산출한다.
- `;`으로 종료되는 블록은 `()`를 산출한다. `ip.to_string()`과 같이 마지막 표현식에 semicolon이 없으면 블록은 해당 표현식의 산출값을 return한다.
- 따라서 rustc 컴파일시 블록 마지막에 `;`이 없는 경우 에러가 생기면 `;`누락이 아니라 type 불일치라고 에러를 보여준다.

### Declarations
- `let`선언문은 초기화없이 변수를 선언할 수 있으며 나중에 배정을 통해 초기화된다.
    + 이경우 재배정이 아니라 한번만 초기화되므로 `mut`는 필요없다. 
- 기존 선언된 변수를 다시 `let`으로 선언하는 경우(**shadowing**) 타입이 달라질 수 있다.
- 모든 블록은 fn을 포함할 수 있으며 해당 블록 전체에서 사용가능하다.
    + 그러나 closure와 달리 해당 블록내 지역변수에 접근 불가

### if and match
- if문의 condition은 반드시 bool type이어야 하고 `()`는 필요없다.
- else 블록 이 없는 if표현식은 `()`를 반환하는 else가 있는 것과 동일하다.
- match문은 가능한 모든 값을 다뤄야 한다.
- match문에서 wild card pattern `_`는 모든 것을 매칭하므로 반드시 맨 끝에 와야 한다.(C의 switch/default와 유사)
- 컴파일러는 jump table, 상수 배열등으로 match 문을 최적화할 수 있다.
- match문의 패턴 매칭은 범위, 튜플 풀기, 스트럭처 개별 필드 매칭 등 많은 일을 할 수 있다.
- if/match 표현식의 모든 갈래는 반드시 같은 타입을 가져야 한다.

### if let
- if let문은 `Option`/`Result`에서 데이터를 꺼낼 때 쓰기 좋다.
- `if let Some(cookie) = request.session_cookie { return restore_session(cookie); }`
- `if let pattern = expr {...}` => `match expr {pattern => {...}, _ => () }`

### Loops
- `while` loop는 C와 동일하며 condition은 bool type이다.: `while cond {...}`
- `while let` loop는 if let과 비슷하다. `while let pattern = expr {...}`
- `loop`는 무한루프로 break, return을 포함하거나 무한 반복실행한다. `loop {...}`
- `for` loop: `for i in 0..10 {...}`
- for loop로 값을 반복처리하면 값이 이동한다.
    + `for s in strings`: for 문 수행후 strings사용 불가
    + `for s in &strings`: s는 `&e`
    + `for s in &mut strings`: s는 `&mut e`

### Control Flow in Loops
- loop에서 `break expr`과 같이 루프의 값을 산출 가능하다. (for, while은 불가)
- loop lablel: loop는 수명과 함께 lable을 가질 수 있으며 이를 이용해 중첩 loop에서 outer loop를 break할 수 있다.

```rust
// Find the square root of the first perfect square
// in the series.
let sqrt = 'outer: loop {
    let n = next_number();
    for i in 1.. {
        let square = i * i;
        if square == n {
            // Found a square root.
            break 'outer i;
        }
        if square > n {
            // `n` isn't a perfect square, try the next
            break;
        }
    }
};
```

### return Expressions
- return표현식은 함수 호출부에 값을 반환하며 `return;`은 `return ();`과 동일
- `?`연산자는 match에서 error return문의 축약 표기이다.
- `let output = File::create(filename)?;`는 아래 코드와 동일하다.
    ```rust
    let output = match File::create(filename) {
        Ok(f) => f,
        Err(err) => return Err(err)
    };
    ```

### Why Rust Has loop
- flow sensitve analysis(흐름을 고려한 분석)
    + 함수의 모든 경로가 예정된 반환 타입의 값을 반환한다.
    + 지역변수가 초기화없이 쓰이지 않는다.
    + 도달할 수 없는코드는 경고한다.
    + java의 확정 배정 분석과 동일
- flow sensitive analysis는 loop 조건 자체는 검사하지 않고 모든 갈래에 대해 검사한다.
- 일탈 함수(divergent function): 무한 루프에서 `panic!`, `std::process::exit` 호출로 끝나는 경우 
    + `fn exit(code: i32) -> !`
    + 반환 타입이 `!`이면 일탈함수로 절대 복귀하지 않는 다는 의미이며 함수가 정상적으로 복귀하는 경우 오류로 간주한다.

### Function and Method Calls
- 러스트는 레퍼런스와 이들이 참조하는 값을 구분한다.
    + `.`연산자는 이런 규칙을 완화한다.
    + `.`연산자는 필요에 따라 역참조, 레퍼런스 빌리기를 수행한다.
- 타입 연관함수는 C++의 정적 메소드와 유사하다. `let mut numbers = Vec::new();`
- 표현식에서 제네릭함수 사용하기
    + 표현식은 `<`, `>`을 비교 연산자로 사용한다.
    + 터보피시(turbofish): `<T>`대신 `::<T>`를 사용한다. `return Vec::<i32>::with_capacity(1000);`
    + 반환될 표현식에 타입매개변수가 필요하면 함수 선언부에 명시하여 타입추론한다.
        * `return Vec::<i32>::with_capacity(1000);` => `return Vec::with_capacity(1000);` with `fn xxx() -> Vec<i32>`
    + 변수 배정이면 변수의 타입을 명시하여 타입추론한다.
        * `let ramp = (0 .. n).collect::<Vec<i32>>();` => `let ramp: Vec<i32> = (0 .. n).collect();`
     
### Fields and Elements
- L value 자동 역참조: `.`연산자 왼쪽 값 or 대괄호 외쪽 값
    * `a.x` => `(*a).x`; 필드 접근
    * `a[i]` => `(*a)[i]`; 배열, 슬라이스, 벡터의 요소
    * mut 변수 선언된 경우 허용
- 슬라이스 범위
    + `..` = `RangeFull`
    + `a..` = `RangeFrom{start: s}`
    + `..b` = `RangeTo{end: b}`
    + `a..b` = `Range {start:a, end: b}`
    + `..=b` = `RangeToInclusive{end: b}`
    + `a..=b` = `RangeInclusive::new(a,b)`
    + 범위는 시작 값을 포함한 경우에만 반복처리 가능

### Reference Operators
- `.`연산자의 자동 역참조 기능때문에 `*`연산자는 레퍼런스가 가리키는 값 자체를 접근하는 경우만 필요
- `for e in &Vec::<u64>::new(...) {...}` 에서 `e`는 `&u64`이고 `*e`가 `u64`이다.

### Arithmetic, Bitwise, Comparison, and Logical Operators
- 산술: 디버그빌드 && 정수 오버플로우 -> 패닉
    + prefix: `checked_`, `wrapping_`, `saturating_`, `overflowing_`
    + suffix(operation): `add`, `sub`, `mul`, `div`, `rem`, `neg`, `abs`, `pow`, `shl`, `shr`
- 단항 연산자 `-`: 부호없는 정수에 사용불가, `-100u32`는 에러
- bitwise: `&,|,^,<<,>>`는 C와 동일 단 bitwise NOT은 `~`이 아니고 `!`
    + `!n`은 bool이 아니므로 `n==0`으로 명시 필요
- 약간의 연산 우선 순위 차이
    + `x & BIT != 0`
    + rust: `(x&BIT) != 0`
    + C: `x & (BIT!=0)`
- 러스트의 비교연산자 양 쪽은 반드시 동일한 타입이어야 한다.

### Assignment
- `=` 연산자
    + mut 변수 또는 그것의 필드에 대한 배정용도
    + 단 Non-`Copy` type인 경우 move 된다.
    + chaining assignemnt 지원 불가 `a=b=3` 불가능
- 복합배정(compound assignment): `*=`, `/=`, `%=`, `+=`, `-=`, `<<=`, `>>=`, `&=`, `^=`, `|=`
- `++`, `--` 미지원

### Type Casts
- 타입간 변환은 명시적 캐스팅 필요: `as`연산자
- 수치 타입간 캐스팅 지원
- `bool`, `char`, C-style enum은 정수로 캐스팅 가능
- u16, u32 -> char로 변환 불가
    + unicode 유효범위가 있으므로 `std::char::from_u32()`가 `Option<char>`를 반환하면 검사후 사용
- u8 -> char는 변환 가능
- unsafe pointer 타입 변환
- 예외적인 자동 변환
    + mut reference -> non-mut reference
    + `&String` -> `&str`
    + `&Vec<T>` -> `&[T]`
    + `&Box<T>` -> `&T`
    + 아래 3가지경우 Deref trait를 구현하는 type에 적용되어 Deref coercion(Deref 강제변환)이라고 한다.

### Closures
- `let is_even = |x| x % 2 == 0;`
- 인수 타입과 반환 타입 명시
    + `let is_even = |x: u64| -> bool x % 2 == 0; // error`
    + `let is_even = |x: u64| -> bool { x % 2 == 0 }; // ok`

### Onward


-----
## 7. Error Handling                             
- Result: 프로그램 외부에 의한 문제를 표현; 잘못된 입력, 네트워크 중단, 권한 문제
- 패닉: 절대로 발생해서는 안되는 오류

### Panic
- 모두 공통점은 프로그램의 실수: rule of thumb: Don't panic!
    + Out-of-bounds array access
    + integer division by 0
    + Err인 Result에 `.expect()`호출
    + assertion 실패
- panic시 처리: stack unwinding(default) or abort

#### Unwinding (해제)
- integer division by 0 발생시 C++은 undefined
- Rust는 panic을 trigger
    + error 메시지 출력 (RUST_BACKTRACE=1시 stack dump)
    + stack unwinding(생성의 반대순으로 지역 변수들이 해제되며 drop발생) 
        * 현재 함수의 자원 해제 완료후 함수 호출부의 스택으로 가서 다시 해제를 반복
    + 스레드 종료
        * panic thread가 main thread이면 전체 프로세스 종료
- panic은 잘 정의되어 있다. 다만 발생하면 안될 뿐...
- catch stack unwinding: 스레드가 죽지 않고 계속 실행 가능
    + `std::panic::catch_unwind()`: 테스트 도구가 단언문 실패시 해당 메커니즘으로 원상 복구한다.
    + 그러나 모든 panic이 unwinding하는 것은 아니다. 즉 stack unwinding panic만 catch가능하다.

#### Aborting
- panic처리시 수행되는 `.drop()`호출이 2차 패닉을 일으키는 경우 => 전체 프로세스 중단
- `-C panic=abort`로 컴파일시

### Result
- 러스트는 예외가 없는 대신 실패할 수 있는 함수가 `Result<T, E>`를 반환한다.
- Result내의 T를 바로 쓸 수 없고 무언가 에러 처리가 필요하다.

#### Catching Errors
- match expression
- `result.is_ok()`, `result.is_err()`: bool 반환
- `result.ok()`, `result.err()`: Result -> Option
- `result.unwrap_or(대체값)`, `result.unwrap_or_else(대체값생성함수)`, 
- `result.unwrap()`, `result.expect(msg)`
- `result.as_ref()`, `result.as_mut()`: result를 소비하지 않고 접근

#### Result Type Aliases
- `Result<T, E>`보다는 보통 오류 타입이 생략된 축약 표기형태 `Result<T>`로 사용한다.
    + `pub type Result<T> = result::Result<T, Error>;`
    + `fn remove_file(path: &Path) -> Result<()>`

#### Printing Errors
- format: `{}`, `{:?}`
- `err.to_string()`, `err.source()`
- `err.source().source()...` until None
- stack trace 포함한 오류를 받고자 하는 경우 `anyhow` trait 사용

```rust
fn print_error(mut err: &dyn Error) {
    let _ = writeln!(stderr(), "error: {}", err);   //writeln error 무시하기 위해 _ wild card pattern 사용
    while let Some(source) = err.source() {
        let _ = writeln!(stderr(), "caused by: {}", source);
        err = source;
    }
}
```


#### Propagating Errors
- `?`연산자를 통해 오류가 호출 스택을 타고 전달될 수 있다.
    + Result, Option 모두 사용가능
- `let weather = get_weather(hometown)?;`
    + 성공시 성공값을 `weather`에 저장하고 실패시 오류결과를 호출체인 위로 전달
- `try!` 매크로: Rust 1.13에서 `?`연산자를 도입하기 이전 오류전파를 위해 사용한 매크로

#### Working with Multiple Error Types
- 블록내에서 여러 `?`연산자가 서로 다른 오류 type을 return할 때 해결방법
    + 자체 오류 타입 + 오류 변환 코드 추가: `thiserror` crate 사용 추천
    + 러스트 내장 기능 + 타입 별칭 사용: `anyhow` crate 사용 추천
    ```rust
    type GenericError = Box<dyn std::error::Error + Send + Sync + 'static>;
    type GenericResult<T> = Result<T, GenericError>;
    ```
- 특정 유형의 오류만 처리하고 나머지는 전파할 경우
    ```rust
    match compile_project() {
        Ok(()) => return Ok(()),
        Err(err) => {
            if let Some(mse) = err.downcast_ref::<MissingSemicolonError>() {
                insert_semicolon_in_source_code(mse.file(), mse.line())?;
                continue; // try again!
            }
            return Err(err);
        }
    }
    ```

#### Dealing with Errors That “Can’t Happen”
- Vec<u8>에 write하는 코드처럼 절대 실패할리가 없는 코드라면 `.unwrap()` 이나 `.expect(message)`를 붙여 불필요한 Result 처리를 생략할 수 있다.

#### Ignoring Errors
- `let _ = writeln!(stderr(), "error: {}", err);`

#### Handling Errors in main()
- `main()`의 반환타입이 Result가 아니면 `?`연산자를 사용할 수 없다.
    + `.expect()`를 사용하여 패닉 발생
- main signature를 바꿔서 Result 반환하여 `?`연산를 사용한다.
    + 코드블럭 마지막에 return 표현식 (`Ok(())`추가해야 한다.
    + `fn main() -> Result<(), TideCalcError> { let x = f()?; ... Ok(()) }`
- 오류타입이 복잡하거나 추가정보를 넣고 싶은 경우 직접 출력한다.(`if let`문 등을 활용)
    ```rust
    fn main() {
        if let Err(err) = calculate_tides() {
            print_error(&err);
            std::process::exit(1);
        }
    }
    ````

#### Declaring a Custom Error Type
- 오류 처리용 크레이트: `thiserror`
```rust
use thiserror::Error;
#[derive(Error, Debug)]
#[error("{message:} ({line:}, {column})")]
pub struct JsonError {
    message: String,
    line: usize,
    column: usize,
}
```

#### Why Results?
- 러스트는 오류가 발생가능한 모든 위치에서 프로그래머가 모종의 결정을 하고 그것을 코드에 기록하도록 요구한다.
- `?`연산자로 오류를 전파할 수 있다.
- 오류 가능성이 반환 타입에 명시된다.(Result)
- 러스트는 Result값의 사용여부를 확인한다.


-----
## 8. Crates and Modules                           
- 프로그램이 커지면 구조화가 필요하다. -> crates & modules

### Crates
- 러스트 프로그램은 crates로 구성된다; 각 crate는 하나의 완전하고 응집력 있는 단위다.
- `cargo build --verbose`
- 다른 crate사용 -> 여러개의 use 선언문
- `Cargo.toml`
    + crate와 version, feature등을 명시
    + transitive dependency
    + dependancy graph
- rlib 생성: `rustc --crate-type lib`
    + 타입 정보, inline 함수, generic, macro 포함
- bin 생성: `rustc -crate-type bin`

#### Editions
- 2015: rust 1.0
- 2018: rust 1.31. async, await keywrod 도입, 모듈 간소화
- 2021: rust 1.56. 열 사용 개선, std prelude 추가
- 에디션 구분은 코드 컴파일후 사라진다.-> 크레이트별 에디션 다르게 빌드 가능
- 가능한 최신 사용을 권장
    + `cargo fix`: 코드를 최신 에디션으로 upgrade
- [rust edition guide](https://doc.rust-lang.org/edition-guide/)

#### Build Profiles
- `Cargo.toml`영역: `[profile.dev]`, `[profile.release]`, `[profile.test]`
    + `debug=true`: 디버그 심볼 생성(rustc의 `-g`)

### Modules
- module: crate내의 코드 구성
    + namespace, 함수, 타입, 상수등을 담는 container
- 모듈은 item(struct, fn, ...)의 집합체
- `pub`가 아니면 비공개, pub=export
    + pub가 아니면 모듈내 sibling 또는 자식 모듈만 접근 가능

#### Nested Modules
- `pub fn`, `pub(crate) fn`, `pub(super)`, `pub (in<path>)`, `fn`의 차이 구분 필요
    + `pub(in crate::plant_structures::roots)`
- 중첩된 모듈에서 아이템 자체와 바깥쪽 모듈 전부 공개로 표시해야 공개된다.

#### Modules in Separate Files
- 러스트는 크레이트를 빌드하다가 `mod <modulename>`을 만나면
    + `<modulename>.rs`를 찾거나
    + `<modulename>/mod.rs`를 찾는다.
- 러스트의 모듈 시스템은 3가지 프로젝트 구조를 가질 수 있다.
    1. 자체 파일로 된 모듈
    2. 자체 디렉토리와 mod.rs로 된 모듈
    2. 자체 파일과 하위 모듈을 포함하는 보조 디렉토리로 된 모듈

#### Paths and Imports
```rust
std::mem::swap(&mut s1, &mut s2);

use std::mem;
mem::swap(&mut s1, &mut s2);

use std::collections::{HashMap, HashSet};
use std::fs::{self, File};
use std::io::prelude::*;
use std::io::Result as IOResult;
use super::AminoAcid; // explicitly import from parent
use ::image::Pixels; // the `image` crate's `Pixels`
```

- `self`: 현재 모듈
- `super`: 부모 모듈
- `crate`: 현재 모듈을 포함한 크레이트
- 절대경로: `::`로 시작하는 경로, 항상 외부크레이트를 참조
- 비교
| File System   | Rust Module   |
| ------------- | ------------- |
| ln(link)      | use           |
| .             | self          |
| ..            | super         |
| /a/b          | crate::a::b   |

#### The Standard Prelude
- Vec, Result 처럼 자주 쓰는 아이템을 가져오는 방법
    + 암묵적으로 `use std::prelude::v1::*;`가 자동 포함된다.
- prelude란 보통 `*`를 써서 가져와야 한다는 것을 알리는 관례

#### Making use Declarations pub
- `pub use self::roots::Root;`

#### Making Struct Fields pub
```rust
pub struct Fern {
    pub roots: RootSet, // export
    stems: StemSet,     // hidden.
} 
```

#### Statics and Constants
- `pub const ROOM_TEMPERATURE: f64 = 20.0;`: `#define`문과 유사
- `pub static ROOM_TEMPERATURE: f64 = 68.0;`: 주로 데이터양이 많거나 상수 값의 레퍼런스를 빌리는 경우 사용
    + static 은 mut가 가능하나 unsafe하다.
    + 러스트는 변경할 수 있는 전역상태를 권장하지 않는다.

### Turning a Program into a Library
- `src/main.rs` -> `src/lib.rs`
- 공개용 item에 `pub` 키워드 추가
- Root Module: `src/lib.rs`에 있는 코드로 다른 크레이트는 이 루트모듈의 공개 아이템만 접근 가능
- cargo는 소스파일을 보고 무엇을 할지 결정한다.

### The src/bin Directory
- 크레이트를 라이브러리처럼 사용
- `cargo build`로 lib와 bin 모두 빌드
- `cargo run --bin efern`로 efern.rs 또는 efern/main.rs 실행
- 그외에 완전히 독립된 프로세트를 만들고  Cargo.toml에 `fern_sim = { path = "../fern_sim" }`과 같이 crate 의존성 추가할 수 있다.

### Attributes
- 애트리뷰트는 컴파일러에 내리는 각종 지시와 권고를 작성하기 위한 범용 문법
- 낙타표기법무시: `#[allow(non_camel_case_types)]`
- inline 확장: `#[inline]`, `#[inline(always)]`, `#[inline(never)]`, 
- 조건부 컴파일: `#[cfg(target_os = "android")]`

 #[cfg(...)] option             | Enabled when
 ------------------------------ | ----------------
 test                           | Tests are enabled (compiling with cargo test or rustc --test).
 debug_assertions               | Debug assertions are enabled (typically in nonoptimized builds).
 unix                           | Compiling for Unix, including macOS.
 windows                        | Compiling for Windows
 target_pointer_width = "64"    | Targeting a 64-bit platform. The other possible value is "32".
 target_arch = "x86_64"         | Targeting x86-64 in particular. Other values: "x86", "arm", "aarch64", "powerpc", "powerpc64", "mips".
 target_os = "macos"            | Compiling for macOS. Other values: "windows", "ios", "android", "linux", "freebsd", "openbsd", "netbsd", "dragonfly".
 feature = "robots"             | The user-defined feature named "robots" is enabled (compiling with cargo build --feature robots or rustc --cfg feature='"robots"'). Features are declared in the [features] section of Cargo.toml.
 not(A)                         | A is not satisfied. To provide two different implementations of a function, mark one with #[cfg(X)] and the other with #[cfg(not(X))].
 all(A,B)                       | Both A and B are satisfied (the equivalent of &&).
 any(A,B)                       | Either A or B is satisfied (the equivalent of \|\|)

- 대부분의 경우 개별 아이템 별 지정
- 전체 지정시 맨위에 추가하고 `#` 대신  `#!` 사용
    + `#[allow(non_camel_case_types)]`
    + `#![allow(non_camel_case_types)]`
- `#![feature(trace_macros)]`: `#![feature]`는 불안정한 기능을 활성화하는 것으로 nightly version필요

### Tests and Documentation
- 단위 테스트 프레임워크 내장: `#[test]` 
- `cargo test`
- `cargo test math`: math가 이름에 포함된 테스트 실행
- `assert!`/`assert_eq!` vs. `debug_assert!`/`debug_assert_eq!`
- 오류상황 테스트: 
    + `#[allow(unconditional_panic, unused_must_use)]`
    + `#[should_panic(expected="divide by zero")]`
- 테스트가 지원 코드(테스트 전용 함수등)을 필요로 할 만큼 커지면 관례상 tests 모듈에 넣고 `#[cfg]` 애트리뷰트로 전체 모듈을 테스트 전용으로 선언한다.
    + `#[cfg(test)]`
- 러스트는 멀티스레드를 써서 한번에 여러개의 테스트를 실행한다.
    + `cargo test -- --test=trheads 1`
- 통과한 테스트의 출력: `cargo test -- --no-capture`

#### Integration Tests
- src 디렉토리 옆에 위치한 test directory에 들어있는 .rs 파일들
- 크레이트를 사용자처럼 바깥에서 바라보며 공개 API 테스트
- `cargo test --test unfurl`: tests/unfurl.rs내 테스트 실행

#### Documentation
- `cargo doc`
- `cargo doc --no-deps`: 문성 생성중 의존 크레이트에 대한 내용은 제외
- `cargo doc --open`
- `///...`: `#[doc = "..."]` 와 동일
- `//!...`: `#![doc = "..."]` 와 동일, 보통 모듈이나 크레이트 시작 부분에서 전체 설명
- 마크다운 형식: `leaves::leaf`와 같은 러스트 아이템 경로 사용 가능
- search aliases: `#[doc(alias = "route")] pub struct VascularPath {...}`: `route`로 `VascularPath` 검색 가능
- `README.md`: `#![doc = include_str!("../README.md")]`
- 코드 삽입
    + backtick \`...\`
    + 4 blank 삽입 `    `
    + fenced block code \`\`\`...\`\`\`
    + 문서에 삽입된 코드가 자동으로 테스트로 바뀐다.

#### Doc-Tests
- 러스트는 문서에 포함된 모든 코드가 실행되고 작동하는지 확인한다.

```rust
/// Let the sun shine in and run the simulation for a given
/// amount of time.
///
/// # use fern_sim::Terrarium;      //#으로 시작하는 코드는 코드샘플에서 숨겨짐
/// # use std::time::Duration;
/// # let mut tm = Terrarium::new();
/// tm.apply_sunlight(Duration::from_secs(60));
///
```

- `fn main`으로 시작하는 코드는 완전한 코드로 간주하고 아무것도 추가하지 않는다.
- 컴파일만 하고 실행하지 않는 코드: \`\`\`no_run ... \`\`\`
- 컴파일도 하지 않는 코드: \`\`\`ignore ... \`\`\`

### Specifying Dependencies
- `image="0.6"`
- `image = { git = "https://github.com/Piston/image.git", rev = "528f19c" }`
- `image = { path = "vendor/image" }`: directory 지정

#### Versions
- [Semantic Versioning](https://semver.org)
- [cargo versionoing](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)

 Cargo.toml line            | Meaning
 -------------------------- | ------------
 image = "1"                | 1.x.y중에 최신 version 사용. 2.x.y 불가
 image = "1.1"              | 1.1.y중에 최신 version 사용. 1.2.y 불가
 image = "=0.10.0"          | Use only the exact version 0.10.0
 image = ">=1.0.5"          | Use 1.0.5 or any higher version (even 2.9, if it’s available)
 image = ">1.0.5 <1.1.9"    | Use a version that’s higher than 1.0.5, but lower than 1.1.9
 image = "<=2.7.10"         | Use any version up to 2.7.10

- `*`: wild card, 어떤 버전이든 좋으므로 가장 최신 버전 사용


#### Cargo.lock
- 처음 빌드할 때 가져온 크레이트의 정확한 버전을 기록
- `cargo update` 또는 `Cargo.toml`에서 버전 수정시에만 버전이 변경됨

### Publishing Crates to crates.io
- `cargo package`
- `crates.io`에 upload위해서는 `cargo login ...`로 키등록 필요

### Workspaces
- 워크스페이스는 공통 빌드 디렉토리와 Cargo.lock파일을 공유하는 크레이트들의 집합체
- 루트에 Cargo.toml생성
    ```rust
    [workspace]
    members = ["fern_sim", "fern_img", "fern_video"]
    ```
- `cargo build --workspace`
- `cargo test --workspace`
- `cargo doc --workspace`

### More Nice Things
- [travis CI](travis-ci.org)
- README.md 자동 생성:  `cargo install cargo-readme`

-----
## 9. Structs
- 3 types
    + Named-Field Struct
    + Tuple-like Struct
    + Unit-like Struct
- type name: CamelCase
- field/method name: snake_case

### Named-Field Structs
- struct표현식 및 축약표기법
    ```rust
    struct GrayscaleMap {
        pixels: Vec<u8>,
        size: (usize, usize)
    }
    let image = GrayscaleMap {
        pixels: vec![0; width * height],
        size: (width, height)
    };
    let image2 = GrayscaleMap { pixels, size };
    ```
- 필드 접근시 `.`연산자
- 기본 비공개, 공개할 아이템마다 `pub` 필요
    + String, Vec등은 필드가 비공개이므로 스트럭트 표현식 사용 불가
    + 비공개 필드있는 경우 `Vec::new()`와 같은 타입 연관 메소드 사용 필요
- 다른 스트럭트를 사용한 초기화
    ```rust
    fn chop(b: Broom) -> (Broom, Broom) {
        // Initialize `broom1` mostly from `b`, changing only `height`. Since
        // `String` is not `Copy`, `broom1` takes ownership of `b`'s name.
        let mut broom1 = Broom { height: b.height / 2, .. b };
        // Initialize `broom2` mostly from `broom1`. Since `String` is not
        // `Copy`, we must clone `name` explicitly.
        let mut broom2 = Broom { name: broom1.name.clone(), .. broom1 };
        ...
    }
    ```
    + 주의: `..EXPR` 에서 non-copy type사용시 move 발생

### Tuple-Like Structs
- `struct Bounds(usize, usize);`
- `let image_bounds = Bounds(1024, 768);`: tuple형 struct초기화인데 함수처럼 보인다.
    + 실제로 해당 타입정의시 생성자 함수 `fn Bounds(elem0: usize, elem1: usize) -> Bounds { ... }`가 암묵적으로 정의된다.
- 구성요소가 하나인 튜플형 스트럭트로 newtype 정의하여 엄격한 타입검사를 활용할 수 있다.

### Unit-Like Structs
- 요소를 갖지 않는 struct type, 하나의 값만 있는 타입
- `()` 유닛 타입과 동일하게 메모리 차지하지 않는다.
- `..` = `RangeFull`

### Struct Layout
- C/C++와 달리 스트럭트 필드나 요소의 순서 배치에 대한 규정이 없다.
- rustc가 알아서 결정하며 바뀔수 있다.
- `#[repr(C)]` 애트리뷰트로 C/C++방식으로 배치가능

### Defining Methods with impl
- C++ class 와 달리 struct정의 안이 아닌 별도의 impl 블록
- impl 블록안에 정의된 함수: 연관 함수 <-> 자유 함수
- 보통 `&self` 또는 `&mut self`, `self`를 인자로 받는다.
    + `self` 인자로 받는 함수는 `split` 함수처럼 self의 소유권을 받아 소모
- `Box<Self>`, `Rc<Self>`, `Arc<Self>`등 스마트 포인터 인자 사용 가능

#### Passing Self as a Box, Rc, or Arc

#### Type-Associated Functions
- 타입연관함수: impl블록 안에 있으나 self인수를 받지 않는 함수
- `Vec::new`

### Associated Consts
- 연관상수: 타입 그자체와 연관된 값
- 원래 타입외의 임의의 type일 수 있다.

### Generic Structs
- `struct Queue<T> {...}`
- `<T>`: 타입 매개변수 T
    + 임의의 요소 타입 T에 대하여
- `impl<T> Queue<T>`: 임의의 타입 T에 대해 `Queue<T>`와 사용가능한 연관함수는 다음과 같다.
    + `Self`: 자신의 대상 타입
- enum도 유사

### Structs with Lifetime Parameters
- 스트럭트 타입이 레퍼런스를 갖는 경우 반드시 해당 레퍼런스의 수명을 지정해야 한다.
- `Extrema<'elf>`: 수명 `'elf`를 갖는 `Extrema`
- 인수가 하나인 경우 수명후보가 하나 뿐이므로 생략가능

### Generic Structs with Constant parameter
- `struct Polynomial<const N: usize> {...}`
- `impl<const N: usize> Polynomial<N>`
- generic parameter 순서: 수명매개변수, 타입, const 순
    + `struct A<'a, T, const N:usize> {...}`
- 현재, 대부분의 경우 단순 리터럴외에 표현식은 적용 불가 

### Deriving Common Traits for Struct Types
- `Copy`, `Clone`, `Debug`, `PartialEq`: 필드가 해당 trait구현시 `#[derive(Copy, Clone)]`같은 애트리뷰트 추가로 자동 구현 가능하다.

### Interior Mutability
- 내부가변성: 변경할 수 없는 값안에서 일부 데이터를 변경하고 싶은 경우
- `Cell<T>`: `get`함수는 T를 반환하므로 Copy 트레이트 구현한 경우만 동작 가능
    + `Cell::new(value)`, `cell.get()`, `cell.set(value)` 
- `RefCell<T>`: File같이 Copy불가한 경우 T값의 레퍼런스를 빌려올수 있다.
    + `RefCell::new(value)`, `ref_cell.borrow()`, `ref_cell.borrow_mut()`, `ref_cell.try_borrow()`, `ref_cell.try_borrow_mut()`
- 일반적인 경우 컴파일 시점에 레퍼런스 검사가 이루어지나 RefCell은 실행시점 검사
- 셀은 사용하기 쉽지만 스레드 안전성이 없다.
    + => `Mutex<T>`, Atomics, 전역변수


-----
## 10. Enums and Patterns
- `enum Ordering {...}`
    + aka. sum type, discriminated union, algebraic data type

### Enums
- enum variant는 C/C++와 달리 데이터를 가질수 있고 서로 다른 데이터 타입도 지원
- C style enum은 수용가능한 가장 작은 크기의 기본 제공 정수 타입을 사용
    + C style enum은 정수로 캐스팅 가능, 반대는 불가
    + 메모리 표현 재정의가능: `#[repr(i16)]`
- enum도 struct처럼 impl코드 블럭으로 메서드 정의 가능

```rust
enum HttpStatus {
    Ok = 200,       // integer생략 가능
    NotModified = 304,
    NotFound = 404,
    ...
}
```

#### Enums with Data
- 3 types of enum variants
    + C-style variants
    + tuple variants: `enum RoughTime { InThePast(TimeUnit, u32), JustNow, InTheFuture(TimeUnit, u32), }`
    + struct variants: `enum Shape { Sphere { center: Point3d, radius: f32 }, Cuboid { corner1: Point3d, corner2: Point3d }, }`
    + 각각 unit struct, tuple struct, named field struct에 대응
- 하나의 enum type이 세종류의 variants를 모두 가질 수 있다.

#### Enums in Memory
- 작은 integer tag + 가장큰 variants의 필드를 모두 담을 수 있는 메모리
- 러스트는 최적화를 위해 enum layout을 임의의로 변경할 수 있다.

#### Rich Data Structures Using Enums
```rust
use std::collections::HashMap;
enum Json {
    Null,
    Boolean(bool),
    Number(f64),
    String(String),
    Array(Vec<Json>),
    Object(Box<HashMap<String, Json>>),
}
```
- `Box<HashMap>`으로 heap에 할당된 포인터만 저장하여 enum 크기를 줄일수 있다.

#### Generic Enums
- `enum Option<T> { None, Some(T), }`
- `enum Result<T, E> { Ok(T), Err(E), }`
- `T`가 레퍼런스거나 포인터인 경우 실제 내부 구현은 Option을 0값을 None에 매핑하여 1 word로 표현한다.
    + 러스트의 타입시스템은 Some(T)를 확인하도록 요구하므로 null pointer deref는 발생하지 않는다.

### Patterns
- enum안의 데이터에 접근하는 유일하고 안전한 방법은 패터을 쓰는 것이다.
- `match`는 패터매칭을 수행한다.
    + 표현식은 값을 생산하고 패턴은 값을 소비한다.
    + Expressions produce values; patterns consume values.

 Pattern type               | Example                                                                                           | Notes
 -------------------------- | ------------------------------------------------------------------------------------------------- | -----
 Literal                    | `100`, `"name"`                                                                                   | Matches an exact value; the name of a const is also allowed
 Range                      | `0 ..= 100`, `'a' ..= 'k'`                                                                        | Matches any value in range, including the end value
 Wildcard                   | `_`                                                                                               | Matches any value and ignores it
 Variable                   | `name`, `mut count`                                                                               | Like _ but moves or copies the value into a new local variable
 ref variable               | `ref field`,  `ref mut field`                                                                     | Borrows a reference to the matched value instead of moving or copying it
 Binding with subpattern    | `val @ 0 ..= 99`, `ref circle @ Shape::Circle { .. }`                                             | Matches the pattern to the right of @, using the variable name to the left
 Enum pattern               | `Some(value)`, `None`, `Pet::Orca`                                                                | -
 Tuple pattern              | `(key, value)`, `(r, g, b)`                                                                       | -
 Array pattern              | `[a, b, c, d, e, f, g]`, `[heading, carom, correction]`                                           | -
 Slice pattern              | `[first, second]`, `[first, _, third]`,  `[first, .., nth]`,  `[]`                                | -
 Struct pattern             | `Color(r, g, b)`, `Point { x, y }`, `Card { suit: Clubs, rank: n }`, `Account { id, name, .. }`   | -
 Reference                  | `&value`, `&(k, v)`                                                                               | Matches only reference values
 Multiple patterns          | `'a' \| 'A'`                                                                                      | In refutable patterns only (match, if let, while let)
 Guard expression           | `x if x * x <= r2`                                                                                | In match only (not valid in let, etc.)

#### Literals, Variables, and Wildcards in Patterns
- 범용 패턴: 어떤 값과도 매칭될 수 있어 switch case의 default와 유사하다.
    + 값이 필요하면 상기 패턴 테이블의 variable을 사용
    + 값이 필요없으면 상기 패턴 테이블의 wild card(`_`) 사용

#### Tuple and Struct Patterns
- tuple: 하나의 match에서 여러 데이터를 다루고자 할 때
- struct: 각 필드에 대한 서브패턴 사용 가능
    + 관심있는 필드이외에는 `..`을 사용하여 나머지 필드 무시가능

#### Array and Slice Patterns
- 배열 패턴은 값을 필터링하거나 위치에 따라 의미가 다른 경우에 유용
- 슬라이스 패턴에서 `..`는 여러 요소 매칭

#### Reference Patterns
- `ref var` 패턴은 매칭 값의 일부를 빌려오고, `&var`는 레퍼런스를 매칭한다.
- 패턴과 표현식은 원래 반대관계이다. 표현식의 `&`는 레퍼런스를 생성하고 패턴의 `&`는 레퍼런스를 매칭한다.

#### Match Guards
- 만드시 만족해야 하는 추가 조건
```rust
match point_to_hex(click) {
    None => Err("That's not a game space."),
    Some(hex) if hex == current_hex => Err("You are already there! You must click somewhere else"),
    Some(hex) => Ok(hex)
}
```

#### Matching Multiple Possibilities
- `pat1 | pat2` 형태
- `0 ..= 9`
    + 현재 `0..9`와 같이 끝이 포함되지 않거나 `..`같은 무제한 범위는 패터으로 쓸수 없다.

#### Binding with @ Patterns
- `rect @ Shape::Rect(..) => { optimized_paint(&rect) }`
- `match chars.next() { Some(digit @ '0'..='9') => read_number(digit, chars), ...  },`

#### Where Patterns Are Allowed
- match 표현식 뿐 아니라 식별자 대신 사용 가능 
- 러스트는 패턴을 만나면 패턴 매칭을 수행하여 값을 분해한다
    + 유사: JS의 destructuring, Python의 unpacking
- Irrefutable patterns
    + match와 달리 반드시 매칭되는 패턴 사용처
    + let 뒤: `let Track { album, track_number, title, .. } = song;`
    + 함수 인수안: `fn distance_to((x, y): (f64, f64)) -> f64 { ... }`
    + for 뒤: `for (id, document) in &cache_map { ... }`
    + 클로저 인수안: `let sum = numbers.fold(0, |a, &num| a + num);`
- Refutable patterns
    + match 표현식
    + if let, while let 표현식

#### Populating a Binary Tree
```rust
// An ordered collection of `T`s.
enum BinaryTree<T> {
    Empty,
    NonEmpty(Box<TreeNode<T>>),
}
// A part of a BinaryTree.
struct TreeNode<T> {
	element: T,
    left: BinaryTree<T>,
    right: BinaryTree<T>,
}

impl<T: Ord> BinaryTree<T> {
    fn add(&mut self, value: T) {
        match *self {
            BinaryTree::Empty => {
                *self = BinaryTree::NonEmpty(Box::new(TreeNode { element: value, left: BinaryTree::Empty, right: BinaryTree::Empty, }))
            }
            BinaryTree::NonEmpty(ref mut node) => {
                if value <= node.element {
                    node.left.add(value);
                } else {
                    node.right.add(value);
                }
            }
        }
    }
}
```

### The Big Picture
- enum은 값의 후보가 여럿일때 사용한다.
- enum은 유연성이 제한되어 최종 사용자가 variant를 추가하여 확장할 수 없다.
	+ variant 추가는 enum선언을 변경해야 하고 이경우 match표현식을 전부 찾아서 새로운 variant에 대한 처리 갈래(arm)을 추가해야 한다.
- 유연성이 더 요구되는 경우 trait를 사용할 수 있다.


-----
## 11. Traits and Generics                           

### Using Traits

#### Trait Objects

#### Generic Functions and Type Parameters

#### Which to Use

### Defining and Implementing Traits

#### Default Methods

#### Traits and Other People’s Types

#### Self in Traits

#### Subtraits

#### Type-Associated Functions

### Fully Qualified Method Calls

### Traits That Define Relationships Between Types

#### Associated Types (or How Iterators Work)

#### Generic Traits (or How Operator Overloading Works)

#### impl Trait

#### Associated Consts

### Reverse-Engineering Bounds

### Traits as a Foundation


now
-----
## 12. Operator Overloading                          

### Arithmetic and Bitwise Operators

#### Unary Operators

#### Binary Operators

#### Compound Assignment Operators

### Equivalence Comparisons

### Ordered Comparisons

### Index and IndexMut

### Other Operators


-----
## 13. Utility Traits                              

### Drop

### Sized

### Clone

### Copy

### Deref and DerefMut

### Default

### AsRef and AsMut

### Borrow and BorrowMut

### From and Into

### TryFrom and TryInto

### ToOwned

### Borrow and ToOwned at Work: The Humble Cow


-----
## 14. Closures                                

### Capturing Variables

#### Closures That Borrow

#### Closures That Steal

### Function and Closure Types

### Closure Performance

### Closures and Safety

#### Closures That Kill

#### FnOnce

#### FnMut

#### Copy and Clone for Closures

### Callbacks

### Using Closures Effectively


-----
## 15. Iterators

### The Iterator and IntoIterator Traits

### Creating Iterators

#### iter and iter_mut Methods

#### IntoIterator Implementations

#### from_fn and successors

#### drain Methods

#### Other Iterator Sources

### Iterator Adapters

#### map and filter

#### filter_map and flat_map

#### flatten

#### take and take_while

#### skip and skip_while

#### peekable

#### fuse

#### Reversible Iterators and rev

#### inspect

#### chain

#### enumerate

#### zip

#### by_ref

#### cloned, copied

#### cycle

### Consuming Iterators

#### Simple Accumulation: count, sum, product

#### max, min

#### max_by, min_by

#### max_by_key, min_by_key

#### Comparing Item Sequences

#### any and all

#### position, rposition, and ExactSizeIterator

#### fold and rfold

#### try_fold and try_rfold

#### nth, nth_back

#### last

#### find, rfind, and find_map

#### Building Collections: collect and FromIterator

#### The Extend Trait

#### partition

#### for_each and try_for_each

### Implementing Your Own Iterators


-----
## 16. Collections

### Overview

### Vec<T>

#### Accessing Elements

#### Iteration

#### Growing and Shrinking Vectors

#### Joining

#### Splitting

#### Swapping

#### Sorting and Searching

#### Comparing Slices

#### Random Elements

#### Rust Rules Out Invalidation Errors

### VecDeque<T>

### BinaryHeap<T>

### HashMap<K, V> and BTreeMap<K, V>

#### Entries

#### Map Iteration

### HashSet<T> and BTreeSet<T>

#### Set Iteration

#### When Equal Values Are Different

#### Whole-Set Operations

### Hashing

### Using a Custom Hashing Algorithm

### Beyond the Standard Collections


-----
## 17. Strings and Text

### Some Unicode Background

#### ASCII, Latin-1, and Unicode

#### UTF-8

#### Text Directionality

### Characters (char)

#### Classifying Characters

#### Handling Digits

#### Case Conversion for Characters

#### Conversions to and from Integers

### String and str

#### Creating String Values

#### Simple Inspection

#### Appending and Inserting Text

#### Removing and Replacing Text

#### Conventions for Searching and Iterating

#### Patterns for Searching Text

#### Searching and Replacing

#### Iterating over Text

#### Trimming

#### Case Conversion for Strings

#### Parsing Other Types from Strings

#### Converting Other Types to Strings

#### Borrowing as Other Text-Like Types

#### Accessing Text as UTF-8

#### Producing Text from UTF-8 Data

#### Putting Off Allocation

#### Strings as Generic Collections

### Formatting Values

#### Formatting Text Values

#### Formatting Numbers

#### Formatting Other Types

#### Formatting Values for Debugging

#### Formatting Pointers for Debugging

#### Referring to Arguments by Index or Name

#### Dynamic Widths and Precisions

#### Formatting Your Own Types

#### Using the Formatting Language in Your Own Code

### Regular Expressions

#### Basic Regex Use

#### Building Regex Values Lazily

### Normalization

#### Normalization Forms

#### The unicode-normalization Crate


-----
## 18. Input and Output                            

### Readers and Writers

#### Readers

#### Buffered Readers

#### Reading Lines

#### Collecting Lines

#### Writers

#### Files

#### Seeking

#### Other Reader and Writer Types

#### Binary Data, Compression, and Serialization

### Files and Directories

#### OsStr and Path

#### Path and PathBuf Methods

#### Filesystem Access Functions

#### Reading Directories

#### Platform-Specific Features

### Networking


-----
## 19. Concurrency                              

### Fork-Join Parallelism

#### spawn and join

#### Error Handling Across Threads

#### Sharing Immutable Data Across Threads

#### Rayon

#### Revisiting the Mandelbrot Set

### Channels

#### Sending Values

#### Receiving Values

#### Running the Pipeline

#### Channel Features and Performance

#### Thread Safety: Send and Sync

#### Piping Almost Any Iterator to a Channel

#### Beyond Pipelines

### Shared Mutable State

#### What Is a Mutex?

#### Mutex<T>

#### mut and Mutex

#### Why Mutexes Are Not Always a Good Idea

#### Deadlock

#### Poisoned Mutexes

#### Multiconsumer Channels Using Mutexes

#### Read/Write Locks (RwLock<T>)

#### Condition Variables (Condvar)

#### Atomics

#### Global Variables

### What Hacking Concurrent Code in Rust Is Like


-----
## 20. Asynchronous Programming                       

### From Synchronous to Asynchronous

#### Futures

#### Async Functions and Await Expressions

#### Calling Async Functions from Synchronous Code: block_on

#### Spawning Async Tasks

#### Async Blocks

#### Building Async Functions from Async Blocks

#### Spawning Async Tasks on a Thread Pool

#### But Does Your Future Implement Send?

#### Long Running Computations: yield_now and spawn_blocking

#### Comparing Asynchronous Designs

#### A Real Asynchronous HTTP Client

### An Asynchronous Client and Server

#### Error and Result Types

#### The Protocol

#### Taking User Input: Asynchronous Streams

#### Sending Packets

#### Receiving Packets: More Asynchronous Streams

#### The Client’s Main Function

#### The Server’s Main Function

#### Handling Chat Connections: Async Mutexes

#### The Group Table: Synchronous Mutexes

#### Chat Groups: tokio’s Broadcast Channels

### Primitive Futures and Executors: When Is a Future Worth Polling Again?

#### Invoking Wakers: spawn_blocking

#### Implementing block_on

### Pinning

#### The Two Life Stages of a Future

#### Pinned Pointers

#### The Unpin Trait

### When Is Asynchronous Code Helpful?


-----
## 21. Macros

### Macro Basics

#### Basics of Macro Expansion

#### Unintended Consequences

#### Repetition

### Built-In Macros

### Debugging Macros

### Building the json! Macro

#### Fragment Types

#### Recursion in Macros

#### Using Traits with Macros

#### Scoping and Hygiene

#### Importing and Exporting Macros

### Avoiding Syntax Errors During Matching

### Beyond macro_rules!


-----
## 22. Unsafe Code                              

### Unsafe from What?

### Unsafe Blocks

### Example: An Efficient ASCII String Type

### Unsafe Functions

### Unsafe Block or Unsafe Function?

### Undefined Behavior

### Unsafe Traits

### Raw Pointers

#### Dereferencing Raw Pointers Safely

#### Example: RefWithFlag

#### Nullable Pointers

#### Type Sizes and Alignments

#### Pointer Arithmetic

#### Moving into and out of Memory

#### Example: GapBuffer

#### Panic Safety in Unsafe Code

### Reinterpreting Memory with Unions

### Matching Unions

### Borrowing Unions


-----
## 23. Foreign Functions

### Finding Common Data Representations

### Declaring Foreign Functions and Variables

### Using Functions from Libraries

### A Raw Interface to libgit2

### A Safe Interface to libgit2

### Conclusion


-----
## rust materials
- Considering Rust
    + [Youtube](https://www.youtube.com/watch?v=DnT-LUQgc7s&t=1404s): 1H
    + [Slide](https://docs.google.com/presentation/d/1Ckv7qiUWXn8cFWYX6YdzeczI7uV1cIl8J3O6wdsZfL8/edit#slide=id.g7dd780854c_0_16)
- Rust Essential Training
    + Samsung U에서 검색: 7H
    + [Link](https://www.linkedin.com/learning/rust-essential-training/what-you-should-know?autoSkip=true&autoplay=true&dApp=6529135&leis=LAA&resume=false&u=42009460)



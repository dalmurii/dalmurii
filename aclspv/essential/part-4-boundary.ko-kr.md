# 편 IV — 경계 — 이식성은 타협하지 않는다

---

[개요](aclspv-essential.ko-kr.md) · [편 I](part-1-input.ko-kr.md) · [편 II](part-2-shape.ko-kr.md) · [편 III](part-3-foundation.ko-kr.md) · **편 IV**

---

**핵심 논지:** 남의 코드는 고치지 않는다. 내 파이프라인 쪽에서 변환한다. **부채를 갚은 게 아니라, 부채가 생길 자리를 없앴다.**

| 절 | 내용 | 근거 |
|---|---|---|
| 4.1 문제 | spirv-headers 가 C90 을 따르지 않음 — **마지막 쉼표로 끝나는 enum 197개** (libclang 은 0) | 실측 |
| 4.2 잘못된 해법 | 손으로 벤더링한 헤더를 저장소에 커밋 | `inc/aclspv3rd/clang/idx.h` (**−6,982줄**) |
| 4.3 뒤집기 | 시스템 헤더를 읽어 C90 용으로 변환하는 작업을 **`cmake --build` 단계에 예약** | `CMakeLists.txt` 의 `ae2fpreproctent_rel(port89 ...)` + `add_custom_command` |
| 4.4 변환 규칙 | ① `long long` → typedef ② 쉼표를 다음 줄 맨 앞으로 ③ `unsigned` 표식 = **잃은 타입을 잃지 않기** ④ `cppcheck-suppress-file` | 원본/산출물 diff |
| 4.5 **같은 발상, 내 코드에도** | `ae2f_MAC` 이 `.cc` 를 헤더로 펼치면서 **매크로 인자에서 사라진 타입을 `/* ... */ r,` 로 남긴다** | `src/lib/util/vcopr.cc`, 생성물 `build/.../.aclspv/util/vcopr.h` |
| 4.6 왜 매크로였나 | 연산자 토큰(`|=`, `++`)을 인자로 받아야 했다. C 에는 그 방법이 매크로뿐 | `ae2f_MAC((L, k_oper, k_oper_inc, ))` |
| 4.7 결정성 | 정적 벤더링 → 동적 변환. **부채를 갚은 게 아니라, 부채가 발생할 수 없게 만들었다** | `git log -S"port89" -- CMakeLists.txt` → `97c263f` 단 한 건 |
| 4.8 **주소 모델이 언어를 정한다** | logical 에서는 `p + n` 이 거부되고 physical 에서는 `OpPtrAccessChain` 이 된다. **같은 C 코드가 모델에 따라 되기도 하고 안 되기도 한다** | `ACLSPV_COMPILE_POINTER_ARITHMETIC`, `aclang.adoc` Addressing model |
| 4.8.1 **matrix = 타입이 명령어** | `aclspv_mat_coop` → `OpTypeCooperativeMatrixKHR`, **`OpTypeMatrix` 가 아니다.** opaque 라 `m.[i]` 가 없다 → 컴파일 오류 | `lib/aclattr/mat.h`, `test/mat/` 42 + `mat-fail/` 19 |
| 4.8.2 **같은 결론** | "비슷하게 생겼으니 비슷하게 동작할 것" 을 조용히 만족시키지 않는다. 3.10 의 문장이 여기서 반복된다 | — |
| 4.9 결합 | 이 작업이 `aclcur` 이주와 **같은 커밋**에서 일어남. 기반을 갈아엎으면서 "앞으로 손 벤더링은 없다" 는 규칙도 세움 | `97c263f` |

**핵심 문장:** *"변환은 손실이다. 그리고 좋은 변환기는 자기가 무엇을 잃었는지 적어 둔다."*

**보조 문장:** *"C90 이라는 원칙을 자기 코드에만 적용하면 그건 취향이고, 외부 의존성까지 밀어붙이면 그건 이식성이다."*

**구조:** 4.4(남의 헤더를 변환하며 타입을 주석으로 남김) → 4.5(내 코드를 매크로로 펼치며 같은 일) → 4.7(그래서 자동화) 로 이어지는 세 단계가 이 편의 앞 절반을 만든다. 뒤 절반은 4.8(주소 모델과 matrix)이 "타겟이 허용하는 것과 언어가 허용하는 것을 분리한다" 로 닫는다.

---

## 4.1 내 코드는 C90 인데, 헤더는 아니다

이 프로젝트는 strict ISO C90 이다.
`for` 안에서 변수를 선언하지 않고, `//` 주석을 쓰지 않고, 선언은 블록 맨 앞에 모은다.

그런데 이 프로젝트가 쓰는 헤더는 내가 쓴 것이 아니다.

- **libclang** — `clang-c/*.h` (13개 파일)
- **SPIR-V headers** — `spirv/*.h` (28개 파일)

C90 은 `enum { A, B, }` 를 허용하지 않는다. 마지막 원소 뒤의 쉼표가 문법 오류다.
C99 부터 허용된다.

실제로 세어 보면 이렇다. 빌드가 glob 하는 파일 기준이다.

| 헤더 | 파일 | 마지막 쉼표로 끝나는 enum 블록 |
|---|---|---|
| `spirv/unified1/spirv.h` | 1 | **75** |
| `spirv/1.0`, `1.1`, `1.2` 의 `spirv.h` | 3 | 39 × 3 = **117** |
| `OpenCL.std.h` 4종 | 4 | **5** |
| `clang-c/*.h` | 13 | **0** |
| **합계** | 28 | **197** |

두 가지가 보인다.

**첫째, libclang 은 이 문제가 없다.** 0개다.
C90 을 어기는 것은 **SPIR-V 헤더뿐**이다.

**둘째, 손으로 고치던 시절에는 75개만 보고 있었다.**
당시 벤더링한 것은 `inc/aclspv3rd/` 아래 일곱 개 파일이었고, 그중 SPIR-V 는 **`spirv-unified1.h` 하나**였다 (`97c263f^`).
`unified1` 의 enum 75개. 그게 내가 상대하던 전부라고 생각했다.

그런데 빌드가 `spirv/*.h` 를 전부 glob 하게 되자 실제 대상은 **197개**가 됐다.
1.0 / 1.1 / 1.2 의 사본까지 포함하면 그렇다.

이 차이가 이 편의 요점이다.
**손으로 고치는 방식에서는 몇 개인지조차 정확히 몰랐다.**
하나씩 만나서 고쳤기 때문이다. 세어 본 적이 없다.

CMake 가 전부 glob 하고 자동으로 변환하게 되자, 처음으로 전체 개수를 세게 됐다.
**자동화의 첫 번째 산출물이 "문제의 크기" 였다.**

그리고 이 수는 내가 통제할 수 없는 값이다. Khronos 가 릴리스할 때마다 달라진다.

## 4.2 처음엔 손으로 벤더링했다

처음 선택은 단순했다. **고친 헤더를 저장소에 커밋한다.**

`inc/aclspv3rd/` 아래에 헤더 사본을 넣었다. 일곱 개 파일이었다.

| 파일 | 성격 |
|---|---|
| `clang/idx.h` | libclang `Index.h` (**6,982줄**) |
| `clang/errcode.h`, `file.h`, `platform.h`, `str.h`, `extern-c.h` | libclang 의 나머지 |
| `spirv-unified1.h` | SPIR-V 헤더 |

디렉터리 전체로는 일곱 파일에 **12,893줄**이었다.

이게 얼마나 나쁜 선택인지는 두 가지로 드러난다.

첫째, **내 저장소에 남의 코드 12,893줄이 들어온다.** 내가 쓴 코드는 아닌데 diff 에는 내 이름으로 찍힌다.

둘째, **갱신이 불가능하다.** clang 이 18로 올라가면 6,982줄을 다시 비교하고 다시 고쳐야 한다.
그래서 실무에서는 이 상태가 유지된다. 안 갱신하는 쪽으로.

## 4.3 뒤집기 — 빌드가 헤더를 고치게 한다

`aclcur` 이주와 같은 커밋에서 이걸 바꿨다 (`97c263f`).

**시스템 헤더를 읽어서 C90 로 변환하는 작업을 `cmake --build` 단계에 예약했다.**

```cmake
ae2fpreproctent_rel(port89 ${ae2f_port89_Wh} "ae2f/port89")
...
file(GLOB_RECURSE spirv_headers ${spirv_inc}/spirv/*.h)
file(GLOB_RECURSE clang_headers ${clang_inc}/clang-c/*.h)

foreach(header ${clang_headers})
    file(RELATIVE_PATH header_rel ${clang_inc} ${header})
    set(header_out ${PROJECT_BINARY_DIR}/3rdinc/${header_rel})
    add_custom_command(
        OUTPUT ${header_out}
        DEPENDS ${header} ${port89_dep}
        COMMAND ${port89_exe} "aclspv_swrd2_t" "aclspv_wrd2_t" ${header} ${header_out}
        )
    set(head_gen ${head_gen} ${header_out})
endforeach()
```

포인트는 세 가지다.

1. **입력이 시스템 헤더다.** 내 저장소에 사본이 없다
2. **출력이 `build/3rdinc/` 다.** 소스트리가 아니다
3. **`DEPENDS ${header}`** — 시스템 헤더가 바뀌면 자동으로 다시 변환된다

그래서 `inc/aclspv3rd/` 12,893줄이 삭제됐다.
그게 편 III 의 −15,852줄 중 81% 다.

## 4.4 변환이 실제로 하는 일

변환기는 `ae2f/port89` 다. 이름은 C90(ISO/IEC 9899:1990, 흔히 ANSI C / C89)에서 왔다.
호출 인자는 이렇게 생겼다.

```cmake
COMMAND ${port89_exe} "aclspv_swrd2_t" "aclspv_wrd2_t" ${header} ${header_out}
#                     부호 있음        부호 없음
```

`aclspv_swrd2_t` / `aclspv_wrd2_t` 는 이 프로젝트가 정의한 64비트 정수 typedef 다 (`inc/aclspv/wrd.h`).
시스템 헤더와 빌드 산출물을 diff 떠 보면 변환 규칙이 네 가지로 정리된다.

**① `long long` 을 typedef 로 바꾼다**

C90 에는 `long long` 이 없다. C99 부터다.
libclang 헤더는 64비트 커서 값을 `long long` 으로 돌려준다.

```diff
-CINDEX_LINKAGE long long clang_getEnumConstantDeclValue(CXCursor C);
+CINDEX_LINKAGE  aclspv_swrd2_t clang_getEnumConstantDeclValue(CXCursor C);
```

```diff
-CINDEX_LINKAGE unsigned long long
-clang_Cursor_getTemplateArgumentUnsignedValue(CXCursor C, unsigned I);
+CINDEX_LINKAGE /** unsigned */  aclspv_wrd2_t
+clang_Cursor_getTemplateArgumentUnsignedValue(CXCursor C /** unsigned */  , unsigned I);
```

**② 쉼표를 다음 줄 맨 앞으로 옮긴다**

이게 197 군데 enum 문제의 해법이다.
마지막 쉼표를 **지우는** 게 아니라, **모든 쉼표를 앞으로 옮긴다.**
그러면 쉼표 뒤에 원소가 반드시 오고, `}` 앞에는 쉼표가 오지 않는다.
원소를 추가/삭제해도 쉼표 위치를 다시 따질 필요가 없다.

```diff
-  CXAvailability_Available,
-  CXAvailability_Deprecated,
+  CXAvailability_Available
+   , CXAvailability_Deprecated
```

**③ 타입 없는 `unsigned` 와 이름 없는 인자에 표식을 붙인다**

C90 은 `unsigned` 만 써도 `unsigned int` 로 해석한다. 문법적으로는 문제가 없다.
그런데도 변환기는 다음처럼 표식을 남긴다.

```diff
-CINDEX_LINKAGE void clang_CXIndex_setGlobalOptions(CXIndex, unsigned options);
+CINDEX_LINKAGE void clang_CXIndex_setGlobalOptions(CXIndex /** unsigned */  , unsigned options);
```

```diff
-  unsigned long Length;
+  /** unsigned */  unsigned long Length;
```

이유는 이렇다. `port89` 는 `long long` 을 만나면 `aclspv_swrd2_t` 로 바꾼다.
그런데 **바꾸고 나면 원래 타입이 뭐였는지 알 수 없다.**

`unsigned` / `unsigned long` / `unsigned long long` / `long long`.
이 넷 중 무엇이었는지 구분해야 할 때가 있다. 특히 `unsigned` 와 `unsigned long long` 은
바뀐 결과가 각각 `aclspv_wrd2_t` 와 같아질 수 있어서, **결과만 봐서는 역추적이 안 된다.**

그래서 처음엔 디버깅용으로 주석을 박았다.
그런데 그게 **바뀐 자리에 원래 타입이 무엇이었는지 확인할 수 있는 장치**로 남았다.

지금은 이런 식으로 읽힌다.

```c
/** unsigned */  aclspv_wrd2_t ...
```

**"이건 원래 `unsigned long long` 이었다"** 가 타입 이름만 보고 읽힌다.

이 편의 주제와 정확히 같은 결론이다.
**변환은 손실이다.** 그리고 좋은 변환기는 자기가 무엇을 잃었는지 적어 둔다.

**④ 헤더 전체를 도구에 대해 침묵시킨다**

```diff
+/* cppcheck-suppress-file * */
```

이건 남의 코드를 내 정적 분석 파이프라인에 끌고 들어오면서, **남의 코드를 고치지 않기로** 한 선언이다.
13,000줄짜리 남의 헤더를 내 린트 규칙에 맞추는 것은 시간 낭비고, 맞춘들 다음 갱신에서 다시 틀어진다.

## 4.5 같은 짓을 내 코드에도 한다 — `ae2f_MAC`

③의 "잃은 것을 주석으로 남긴다" 를 나는 **내 도구에서도** 한다.

이 프로젝트에는 `src/lib/**/*.cc` 라는 디렉터리가 있다.
그 안에 `ae2f_MAC(...)` 으로 시작하는 함수들이 있다.

```c
/** @brief I'm already screwed, so I'll enjoy it. Let's all die. - DXDXFFG */
ae2f_MAC((L, k_oper, k_oper_inc, )) v_aclutil_vcopr(
        aclspv_wrd_t* const ae2f_restrict r,
        const aclspv_wrd_t* const rd,
        const aclspv_wrd_t c) {
    /* ... */
}
```

**이 파일들은 컴파일되지 않는다.**
빌드 전에 `ae2f_MAC` 이 **헤더로 펼쳐지고**, 실제로 컴파일되는 것은 그 헤더다.

펼쳐진 결과는 이렇게 생겼다.

```c
#define _v_aclutil_vcopr( \
    /** tparam */ \
        L,k_oper,k_oper_inc, \
 \
    /** param */ \
        /*    ,aclspv_wrd_t*  const ae2f_restrict */ r, \
        /*     constaclspv_wrd_t*  const ae2f_restrict */ rd, \
        /*     const aclspv_wrd_t */ c \
) { \
    ...
```

`r`, `rd`, `c` 는 매크로 인자다.
매크로 인자에는 타입이 없다. **오직 이름뿐이다.**

그래서 생성기는 **원본에 있던 타입을 주석으로 만들어 앞에 박아 둔다.**

```c
/*    ,aclspv_wrd_t*  const ae2f_restrict */ r,
/*     const aclspv_wrd_t */ c
```

이걸 읽으면 이렇게 된다.

> `r` 은 `aclspv_wrd_t* const ae2f_restrict` 였다.

③의 `/** unsigned */` 와 **완전히 같은 발상**이다.
**타입을 지우는 변환을 하고, 지운 타입을 주석으로 남긴다.**

여기서 이 편의 주제가 두 번 반복된다는 걸 알 수 있다.

| 어디서 | 무엇을 잃었나 | 어떻게 남겼나 |
|---|---|---|
| `port89` | `long long` 이라는 원래 타입 | `/** unsigned */` 주석 |
| `ae2f_MAC` 생성기 | 매크로 인자에 없어진 타입 | `/* ... */ r,` 주석 |

이건 둘 다 **내가 만든 도구**다. 남의 헤더를 변환하는 도구와, 내 코드를 매크로로 펼치는 도구.
다른 문제를 풀면서 **같은 해법에 도달했다.**

## 4.6 그런데 왜 매크로로 썼나

여기서 정직하게 말해야 할 것이 있다.
`ae2f_MAC` 을 쓴 이유는 **"타입을 주석으로 남기기 위해서" 가 아니다.**

이 함수는 `|=` 와 `++` 같은 **연산자 토큰**을 인자로 받는다.
C 에는 연산자를 인자로 받는 방법이 없다. 전처리기로만 가능하다.
벡터 복사 연산을 8-way 로 풀어 쓰면서, 연산자만 바꿔 여러 벌 만들고 싶었다.

그래서 매크로가 필요했고, 매크로는 타입을 지운다.
그래서 타입을 주석으로 남겼다.

**해법이 문제보다 먼저 온 게 아니다.** 문제를 피하려고 도구를 만들었고, 도구의 부작용을 다시 도구로 막았다.

## 4.7 이게 왜 결정성인가

여기서 하고 싶은 말은 "이식성 잘 챙겼다" 가 아니다.
가장 중요한 성질은 이거다.

> **손으로 벤더링하면 부채가 생긴다. 빌드가 변환하면 부채가 생길 자리가 없어진다.**

부채를 갚은 게 아니다. **부채가 자라는 토양을 없앴다.**

이걸 확인할 수 있는 증거가 git log 에 있다.

```
git log -S"port89" -- CMakeLists.txt
```

결과가 **`97c263f` 단 한 건**이다.

즉 이 결정이 **한 번** 내려졌고, 지금까지 **한 번도 손대지 않았다는** 뜻이다.
헤더가 갱신될 때마다 무언가를 고치는 일이 없어졌기 때문이다.

## 4.8 주소 모델이 언어를 정한다

4.1 에서 말한 건 "헤더가 C90 이 아니다" 였다.
더 깊은 층에도 같은 문제가 있다. **타겟이 허용하는 것과 내 언어가 허용하는 것을 분리해서 다뤄야 한다**는 것이다.

포인터가 그 예다.
SPIR-V 는 주소 모델을 둘로 나눈다. 그리고 그 둘은 **포인터가 무엇인지를 다르게 정의한다.**

| | `Logical` (기본) | `Physical32` / `Physical64` / `PhysicalStorageBuffer64` |
|---|---|---|
| 포인터란 | 크기 없는 추상 핸들 | **주소** — 크기가 있고 step 이 있다 |
| `p[i]` | `p[0]` 만 허용 (`p[0]` 은 `p` 자신) | `OpPtrAccessChain` |
| `p + n` | **거부** (`ACLSPV_COMPILE_POINTER_ARITHMETIC`) | `OpPtrAccessChain` |
| `p == q` | **거부** | `OpPtrEqual` / `OpPtrNotEqual` |
| `p - q` | **거부** | `OpPtrDiff` |

**같은 C 코드가 주소 모델에 따라 컴파일되기도 하고 안 되기도 한다.**
`p + 1` 은 logical 에서 의미가 없고 physical 에서 의미가 있다.
그걸 f32 로 몰래 넓히는 것처럼 "알아서 해 주기"로 처리할 수 없다.
**logical pointer 에는 step 이라는 개념 자체가 없기 때문이다.**

그래서 에러를 하나 만들었다.

```c
ACLSPV_COMPILE_POINTER_ARITHMETIC
```

이름이 "지원 안 함"이 아니라 **"이 모델에서는 산술이 아니다"** 를 말한다.

### 4.8.1 matrix — 타입이 곧 명령어다

같은 종류의 결정이 matrix 에도 있다.

C 의 2차원 배열로 matrix 를 흉내낼 수 있다. 하지만 SPIR-V 에는 `OpTypeMatrix` 가 따로 있다.
그리고 cooperative matrix 는 아예 **다른 타입**이다.

```c
/* lib/aclattr/mat.h */
/** only the cooperative marker changes the SPIR-V type: it is opaque, so it
 * is an `OpTypeCooperativeMatrixKHR` and not an `OpTypeMatrix` at all, and
 * its scope and use are operands OF that type. */
```

`aclspv_mat_coop(scope, use)` 를 붙이면 `OpTypeCooperativeMatrixKHR` 이 나간다.
**`OpTypeMatrix` 가 아니라 완전히 다른 타입이다.**

그리고 opaque 라는 말에는 대가가 따른다.

> a cooperative matrix is opaque: its memory size is 0, and it has no addressable element.
> reading or writing `m.[i]` on one is refused (`ACLSPV_COMPILE_UNHANDLED_CARVE`), because **no such value exists in the module**.

배열처럼 생겼지만 배열이 아니다. `m.[i]` 로 원소를 꺼낼 수 없다.
값을 넣고 빼는 길은 `aclspv_mat_coopload` / `aclspv_mat_coopstore` 뿐이다.

여기서도 선택은 같았다.
**배열처럼 보이게 해 주는 대신, 배열이 아니라고 말한다.**

### 4.8.2 두 사례가 같은 결론으로 간다

| | 표면 | 실제 |
|---|---|---|
| 포인터 산술 | C 스럽게 쓸 수 있다 | logical 에서는 step 이 없다 |
| cooperative matrix | 배열처럼 보인다 | opaque 라 원소가 없다 |

둘 다 **"비슷하게 생겼으니 비슷하게 동작할 것이다"** 라는 기대를 깨는 지점이다.
이 프로젝트는 그 기대를 조용히 만족시키지 않는다. 컴파일을 멈추고 이름을 붙인다.

> 받아들이는 문법에 의미를 끝까지 붙이지 않으면, 그건 컴파일러가 아니다.

이건 3.10 에서 쓴 문장이다.
C++ 소멸자를 두고 한 말이었는데, 주소 모델과 matrix 에서 똑같이 적용된다.

## 4.9 그리고 이걸 이주와 같은 커밋에서 했다

`97c263f` 는 두 개의 다른 종류의 변경을 담고 있다.

| | 종류 | 성격 |
|---|---|---|
| ① | memory-based → register-based | **코드를** 바꾼다 |
| ② | 손 벤더링 → 빌드 타임 변환 | **앞으로 무엇을 안 할지를** 정한다 |

이 둘을 한 커밋에 묶은 것에는 의도가 있다.
**기반을 갈아엎는 그 시점에, 다시는 되돌리지 않을 규칙도 같이 세운 것이다.**

편 III 에서 말한 "AI 가 없었다" 는 이야기와 같은 결론으로 간다.
대가는 이미 정해져 있고, 사람이 지불한다.
그런데 **지불해야 할 일을 줄일 수 있다면, 그건 지금 줄여야 한다.**
다음에도 같은 일을 하고 있는 자기 자신을 봐야 하니까.

> 변환은 손실이다. 그리고 좋은 변환기는 자기가 무엇을 잃었는지 적어 둔다.

---

---

[개요](aclspv-essential.ko-kr.md) · [편 I](part-1-input.ko-kr.md) · [편 II](part-2-shape.ko-kr.md) · [편 III](part-3-foundation.ko-kr.md) · **편 IV**

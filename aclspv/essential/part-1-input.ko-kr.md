# 편 I — 입력 — 정보를 잃는 IR 은 쓸 수 없다

---

[개요](aclspv-essential.ko-kr.md) · **편 I** · [편 II](part-2-shape.ko-kr.md) · [편 III](part-3-foundation.ko-kr.md) · [편 IV](part-4-boundary.ko-kr.md)

---

**핵심 논지:** 아키텍처를 정한 건 성능이 아니라 **표현 가능한 정보**였다.

| 절 | 내용 | 근거 |
|---|---|---|
| 1.1 동기 | clspv 링킹 → siof / 무한루프 → 경계 통제 불가 | *(3문장, 짧게)* |
| 1.2 첫 시도 | C++/LLVM pass 기반. OpenCL C → LLVM IR 을 입력으로 받음 | `ed49c54`, `6ac04ae`, `a77bf13` |
| 1.3 좌절 | opaque pointer 이후 LLVM IR 에 포인터 타입이 남지 않음. 주소공간·layout 을 pass 가 읽을 수 없음. **죽지는 않지만 조용히 틀리는** 실패 | `d7bad98` |
| 1.4 전환 결정 | libclang AST. 이유 둘 — (a) 타입이 원형대로 남음 (b) C API 의 ABI 안정성 | `01bfe53`, `5041a0c` |
| 1.5 남은 흔적 | 공개 API 가 지금도 `CXTranslationUnit` 을 그대로 받고, 호출자가 소유하며 `build1` 까지 살아 있어야 한다는 주석 | `inc/aclspv/ctx/comp.h` |
| 1.6 배운 것 | 입력 형식을 바꾸는 결정이 가장 비싼 결정이다. 그래서 가장 먼저 해야 한다 | — |
| 1.7 **엔트리포인트 재설계** | 비포인터 인자를 **하나의 거대한 push constant 싱글톤**에 넣던 방식 → **인자마다 자기 `PushConstant` 구조체 포인터**. 배치 권한을 호스트로 넘김 | `157c644`, `args.c` −361줄 |
| 1.7.1 **약어 변경** | **Another CL → Annotated C-style Language**. `__kernel` 폐기, `aclspv_execmodel` 어노테이션 도입. 이름이 거짓말이 되어서 바뀜 | `122f047` (`OpenCL.md`→`ACL.md`), `157c644` |
| 1.8 순서 자기 지적 | std140 구현(10월) → 싱글톤 폐기(11월). **레이아웃 계산기를 만들고 나서야 레이아웃을 컴파일러가 정하면 안 된다는 걸 알았다** | — |

**핵심 문장:** *"타입을 지우는 IR 은 내 문제에 쓸 수 없었다. 그래서 입력을 IR 에서 AST 로 바꿨다 — 파이프라인 전면 재작성이라는 대가를 치르고."*

---

## 1.1 왜 직접 쓰나

셰이더 컴파일러를 C 프로젝트에 붙이려고 clspv 를 링킹했다.
빌드는 됐지만 정적 초기화 순서(siof)와 무한루프가 나왔다.
디버깅을 하다 깨달은 건, 문제가 clspv 자체가 아니라 **컴파일 경계가 내 코드 밖에 있다**는 사실이었다.
내가 통제할 수 없는 라이브러리의 초기화 순서와 런타임 동작을, 내 프로세스가 떠받치고 있어야 했다.

그래서 경계를 안으로 가져오기로 했다.

## 1.2 첫 시도 — LLVM pass

처음 잡은 구조는 clspv 에서 영감을 받은 것이었다.
**OpenCL C 를 clang 으로 LLVM IR 까지 내리고, 그 IR 에 pass 를 걸어 SPIR-V 로 바꾼다.**

당시 커밋이 남아 있다 (`6ac04ae`, `a77bf13`, `60abc88`).
`lib/pass/` 아래에 pass 스텁이 줄줄이 들어갔다.
`60abc88` 하루에만 **25개**가 새 파일로 들어왔다.

```
rewr_kern_fn            kernel 시그니처를 SPIR-V 호환 형태로
cluster_pod_kern_args   POD 인자를 하나의 struct 로 묶기
alloc_descriptor        descriptor 할당
infer_addr_space        주소공간 추론
lower_opq_ptr           opaque pointer 하강
simplify_ptr_bitcast    포인터 bitcast 단순화
```

이름만 보면 그럴듯하다. 만들고 싶었던 것도 명확했다.
문제는 **이 pass 들이 읽어야 하는 정보가 IR 에 없다**는 것이었다.

## 1.3 좌절 — 포인터에 타입이 없다

pass 시그니처는 이렇게 생겼다.

```c
typedef e_fn_aclspv_pass fn_aclspv_pass_t(LLVMModuleRef);
```

`LLVMModuleRef` 를 받아서 pass 들이 순서대로 돈다.

문제는 `infer_addr_space` 였다. 커널 인자가 global 인지 local 인지 constant 인지는
**인자에서 가리키는 대상**을 봐야 알 수 있다.

typed pointer 시절에는 포인터가 대상 타입을 들고 있었다.
`<4 x float>* addrspace(1)*` 같은 것. pass 는 `LLVMGetElementType` 으로 대상을 꺼내 주소공간과 layout 을 판단할 수 있었다.

그런데 opaque pointer 이후, 포인터 타입은 `ptr` 하나다.

```llvm
; 남는 것
%arg = ptr addrspace(1)

; 알 수 없는 것: 대상이 4 x float 인가, struct 인가? stride 는?
```

주소공간은 남아 있었다.
하지만 **가리키는 대상의 타입과 layout 은 타입 시스템에서 사라졌다.**
남은 것은 metadata 와 이름`(kernarg)` 뿐이었다.

그래서 `infer_addr_space` 는 **죽지 않는다.** 그저 주소공간을 잘못 추론한다.
컴파일은 성공하고, `spirv-val` 도 통과하고, 세이더만 틀린다.

당시 커밋이 이걸 적어 두었다 (`d7bad98`, 2025.12.15):

```
fixed pass is not enough: the output is still being opencl-targetted!
```

`fixed` 는 과거형이 아니다. **"pass 를 고쳐 봤다. 그걸로는 부족했다"** 는 뜻이다.

2주 동안 나는 pass 를 고치고 있었다. 맨땅에 헤딩이었으니까,
처음엔 내가 pass 를 잘못 짠 줄 알았다. 그래서 고쳤다. 또 고쳤다.
그리고 그날, 고치는 것으로는 도달할 수 없는 벽이라는 걸 인정했다.

**이 문장이 이 편의 전부다.**
문제는 내 구현이 아니라 **입력 형식**이었다. pass 를 아무리 잘 고쳐도,
IR 에 없는 정보는 IR 에서 나오지 않는다.

흐름을 시간순으로 놓으면 이렇다.

| 날짜 | 무엇을 했나 | 커밋 |
|---|---|---|
| 12.06 | **패스 26종을 한꺼번에 선언** (아직 구현 없음) | `6ac04ae` |
| 12.07 | 3개 스텁, 이어서 **하루에 25개** pass 를 새 파일로 추가 | `a77bf13`, `60abc88` |
| 12.08 | **`lower_opq_ptr` 삭제.** "pass, from start again" | `b06d169` |
| 12.10–15 | 그래도 pass 를 계속 만든다 (mem_access, layout, bltin, entp_abi ...) | `e38add8`, `36b32f4` 등 |
| **12.15** | **"찾았다: pass 로는 부족하다"** | `d7bad98` |

12월 8일에 `lower_opq_ptr` 을 지웠다.
이름부터가 **opaque pointer 를 하강시키는** pass 다. 문제를 이미 정확히 알고 있었던 셈이다.

그런데도 그것이 문제라는 인정은 **일주일 뒤**에 왔다.
지운 것과 인정한 것은 다른 일이었다.
`lower_opq_ptr` 하나를 포기한 것이었다. 그런데 그건 "**그 pass 가 내 문제를 풀지 않는다**" 는 사실을 인정하는 일이었다.

편 III 에서 말한 "이름 붙이기" 의 반대 사례가 여기 있다.
**이름이 있어도 책임을 못 지는 모듈은 사라진다.**

## 1.4 전환 — 입력을 IR 이 아니라 AST 로

libclang 으로 가기로 한 데는 두 가지 이유가 있었다.

**첫째, 타입이 원형대로 남아 있다.**
`CXType` 은 그냥 이름이 아니다. 주소공간 qualifier, `ext_vector_type`, struct 의 멤버 layout 이
IR 로 내려가기 전의 형태를 그대로 들고 있다.
내가 읽어야 하는 것은 **추론의 결과**가 아니라 **추론의 재료**였다.

**둘째, C API 의 ABI 안정성.**
이 전에 CodeGen 를 위해 C++ wrapper 를 채택한 적이 있다 (`01bfe53`, 2025.12.04).
libclang C API 는 그보다 훨씬 물러 있고, 버전이 올라가도 심볼이 유지된다.
C90 라이브러리에서 C++ wrapper 를 끌고 다니는 것은 이 프로젝트의 전제와도 맞지 않았다.

12월 28일, 루트 cursor visitor 가 들어갔다 (`5041a0c`).
그날부터 파이프라인의 시작점이 `LLVMModuleRef` 에서 `CXCursor` 로 바뀌었다.

## 1.5 그 결정이 남긴 흔적

지금 공개 API 는 번역 단위를 그대로 받는다.

```c
ae2f_extern aclspv_compile_t aclspv_ctx_build1(
    const h_aclspv_ctx_t  h_ctx,
    CXTranslationUnit     h_tu);
```

그리고 헤더 주석이 이렇게 못박혀 있다.

> the translation unit must stay alive until the build call: the cursors held by this phase are the compiler's handles into it, and the context never takes ownership of it.

이건 설계의 대가를 그대로 드러내는 문장이다.
컴파일러는 AST 노드를 복사해 갖지 않는다. **clang 이 만든 트리를 손가락으로 가리키며** 그 자리에서 SPIR-V 를 만든다.
그래서 호출자가 TU 소유권을 쥐고 있어야 한다.

IR 을 입력으로 받았다면 이 제약은 없었을 것이다.
IR 은 값이고, 복사할 수 있고, 필요할 때 다시 읽을 수 있다.
하지만 IR 은 내가 필요한 정보를 이미 지운 상태였다.
**복사할 수 있는 대신 아무것도 말해주지 않는 입력**과, **살아 있어야 하는 대신 모든 것을 말해주는 입력** 중에서 후자를 골랐다.

## 1.6 배운 것

입력 형식을 바꾸는 결정은 가장 먼저 해야 한다.
그 결정 위에 모든 것이 쓸리기 때문에, 나중에 바꾸면 지금까지 쓴 것이 전부 다시 쓰인다.

실제로 cost 는 이렇게 나왔다.

| 시도 | 기간 | 결과 |
|---|---|---|
| LLVM pass | 2025.12.03 – 12.15 (2주) | 버림 |
| AST 경로로 재시작 | 2025.12.28 – | 지금까지 이어짐 |

버린 2주는 손해가 아니었다.
"IR 에는 정보가 없다"는 사실을, pass 를 **25개 예약하고 그것들을 고쳐 본 다음에야** 받아들였다.
글로 쓰면 3줄이지만, 코드로 확인하지 않았으면 3달을 태웠을 것이다.

## 1.7 그런데 입력만 바꾼다고 끝나지 않는다 — 엔트리포인트를 다시 엎었다

입력을 AST 로 바꾼 것은 2025년 12월이었다.
그 뒤로 거의 1년이 지나서, 나는 **엔트리포인트 설계를 통째로 다시 엎었다.**

무엇을 잘못 잡았는지 보려면 원래 규칙을 봐야 한다. 그때 명세 한 줄은 이랬다.

> for non-pointers will be an element appended on one push constant block.

**"one push constant block"** 에 전부가 들어 있다.

포인터가 아닌 인자는 전부 **하나의 거대한 push constant 구조체**에 때려박혔다.
`void t(int a, int b, float c, ...)` 이면 `a`, `b`, `c`, ... 가 순서대로 그 싱글톤 구조체의 필드가 된다.

테스트 코드가 그때 무엇을 검사하고 있었는지 보면 명확하다.

```c
- * member, not a variable of its own: all members of one entry point share
- * a single OpVariable with storage class PushConstant. the test checks
- *  - exactly one PushConstant OpVariable is emitted for two arguments
```

**인자가 몇 개든 `PushConstant` 변수는 하나다.**

한 함수만 보면 편하다. 컴파일러가 알아서 다 넣어 주니까.
그런데 이 프로젝트의 목표 중 하나가 **여러 translation unit 를 하나의 모듈로 누적**하는 것이었다 (1.5 의 그 설계다).

그때 이 싱글톤이 터진다.

```
/* tu1.c */  void t_a(int a, int b, ...);
/* tu2.c */  void t_b(int x, float y, ...);
/* tu3.c */  ...
```

인자를 하나 더 받는 함수가 생길 때마다 **그 거대한 구조체를 다시 설계해야 한다.**
누가 그 구조체를 소유하는가? 두 TU 가 서로 다른 필드를 쓰려고 하면?
필드 순서를 바꾸면 이미 컴파일된 다른 TU 는 어떻게 되는가?

Vulkan 의 push constant 는 크기 제한이 있다 (보통 128바이트).
싱글톤 구조체는 그 한도를 **모든 엔트리포인트가 나눠 쓰는** 구조다.
엔트리포인트가 늘어날수록 한도에 가까워지고, 어느 순간 넘는다.

그리고 더 나쁜 것.
호스트 코드가 그 구조체를 채운다. 필드 순서와 패딩을 **호스트와 셰이더가 똑같이 믿어야 한다.**
컴파일러가 조용히 정한 배치를 호스트가 추측하고 있으면,
둘이 어긋나는 순간 **아무도 모르게 틀린다.** 1.3 의 그 실패 모양이다.

그래서 2026년 11월 19일, 규칙을 뒤집었다 (`157c644`).

> a push-constant argument is a pointer to a struct with `aclspv_storage_class(9)`: it gets its own `PushConstant` variable, so the block layout and its padding belong to that argument alone.

**포인터가 아닌 인자를 없앴다.**
push constant 를 쓰려면 **`storage class` 어트리뷰트를 단 구조체 포인터**로 넘긴다.
그러면 인자마다 자기 `PushConstant` 변수와 자기 블록 레이아웃을 갖는다.

테스트 주석도 그렇게 바뀌었다.

```c
+ * a push-constant argument is a pointer to a struct with
+ * `aclspv_storage_class(9)`. each argument owns its OpVariable, so the block
+ * layout — including its padding — belongs to that argument alone, and one
+ * entry point's choice cannot constrain another's.
```

이게 무엇을 바꾸는가.

| | 이전 (싱글톤) | 이후 (인자마다) |
|---|---|---|
| `PushConstant` 변수 개수 | **엔트리포인트당 1개** | **인자당 1개** |
| 블록 레이아웃의 주인 | 컴파일러 내부의 거대 구조체 | 그 인자를 쓴 호스트 코드 |
| 한 엔트리포인트의 변경 | 다른 엔트리포인트에 영향 | 무관 |
| 128바이트 한도 | 모든 엔트리포인트가 공유 | 엔트리포인트별 |
| TU 누적 | 싱글톤을 계속 재설계 | 영향 없음 |

**배치를 정하는 권한을 사용자에게 넘긴 것이다.**

## 1.7.1 그리고 여기서 프로젝트 이름이 거짓말이 됐다

이 변경에는 결과가 하나 더 있었다. **약어의 뜻이 바뀌었다.**

`aclspv` 는 원래 이랬다.

> **A**nother **C**L to **SP**IR-**V**

clspv 에서 영감을 받았으니 그런 이름이었다 (편 I 1.1, 1.2).
"OpenCL C 를 SPIR-V 로" 라는 뜻이고, **OpenCL C 의 엔트리포인트 모델을 그대로 쓸 것**이라는 선언이었다.

그 모델은 이미 2026년 5월에 깨졌다.

```
2026-05-03  UPDATE:  this project's input language will not strictly follow OpenCL C.
             renamed:    OpenCL.md -> ACL.md
```

엔트리포인트를 `__kernel` 로 표시하지 않게 되면서 확실해졌다.
지금은 이렇게 쓴다.

```c
/** this is an entry point of vertex.
 * (0 is a number for vertex execution model) */
__attribute__((annotate("aclspv_execmodel(0)")))
void vs(void) { ... }
```

`__kernel` 은 이제 **진짜 키워드가 아니다.**
`src/ocl.h` 에 호환용 매크로로만 남아 있다.

```c
#define	kernel_raw(a)	aclattr("aclspv_execmodel( " #a " )")

#define	__kernel	kernel_raw(5)
#define	__global	storage_class(12)
#define	__local		storage_class(4)
```

`__kernel` 은 `aclspv_execmodel(5)` 어노테이션으로 **전개되는 매크로**다.
컴파일러는 `__kernel` 이라는 단어를 모른다. 그냥 어노테이션이 붙은 함수를 본다.

이게 OpenCL C 와의 관계를 정확히 보여준다.

| | OpenCL C | 이 프로젝트 |
|---|---|---|
| `__kernel` | 언어 키워드 | 어노테이션으로 전개되는 매크로 (선택) |
| entry point 표시 | 문법이 정함 | `aclspv_execmodel(n)` 이 정함 |
| 실행 모델 | `__kernel` = GLCompute 고정 | 0(vertex)~5(GLCompute) 전부 |

**OpenCL C 로 쓰는 길을 막은 게 아니라, 선택지로 강등시켰다.**
`__kernel` 을 쓰면 GLCompute 하나뿐이고, 어노테이션을 쓰면 vertex 도 fragment 도 된다.

어떤 push constant 를 받을지도 전부 어노테이션으로 정한다. 키워드는 관여하지 않는다.

그래서 약어도 바뀌었다.

> **A**nnotated **C**-style **L**anguage to **SP**IR-**V**

이제 README 첫 줄도, `aclang.adoc` 첫 줄도 그렇게 말한다.

```
aclang, annotated C-family language parses subset of clang ast.
```

**이름이 나중에 따라온 게 아니라, 이름이 거짓말이 돼서 바꾼 것이다.**

어노테이션 기반 엔트리포인트는 편 II 에서 그랬던 것과 같은 방식으로 정당화된다.
`__kernel` 은 **"너는 OpenCL C 다"** 를 전제한다. 그러면 OpenCL C 의 규칙을 다 따라야 한다.
어노테이션은 **"평범한 C 중 이 함수는 셰이더다"** 만 말한다. 나머지는 내가 정할 수 있다.

1.7 에서 push constant 규칙을 엎은 것도 이 연장이다.
**OpenCL C 였다면 그 규칙을 내 마음대로 못 바꿨다.**

처음엔 이게 후퇴처럼 보인다. 편의를 뺏은 것이니까.
"그냥 인자 쓰면 알아서 해 주면 안 되나" 싶다.

하지만 아니었다. **블록 배치는 원래 호스트가 알아야 하는 정보다.**
컴파일러가 대신 정해 주면 편해 보이지만, 그건 편의가 아니라 **숨은 결합**이다.
서로 다른 TU 를 컴파일하는 두 사람이 같은 구조체 정의를 믿어야 한다는 뜻이기 때문이다.

이 변경으로 `args.c` 에서 **361줄이 사라졌다.**
블록을 하나로 합치고, 멤버 순서를 추적하고, 패딩을 맞추던 코드 전부다.
지운 것이 기능이 아니라 **책임**이었다.

## 1.8 순서가 이상하다는 걸 안다

여기서 정직하게 말해 두어야 할 것이 있다.
std140/std430 레이아웃을 구현한 것은 2026년 10월이었다 (`97c263f`, `aclty/layout.h`).
push constant 싱글톤을 버린 것은 그로부터 **한 달 뒤** (`157c644`, 11월 19일)다.

**레이아웃 계산기를 다 만들고 나서야, 레이아웃을 컴파일러가 정하지 말아야 한다는 걸 알았다.**

순서가 거꾸로다.
1년 전에 편 III 에서 그랬던 것과 같은 실수를 다시 했다. (편 III 는 "구조를 바꾸려면 그 구조로 무엇을 할지 먼저 알아야 한다" 는 이야기다.)

편 I 1.6 에서 "입력 형식은 가장 먼저 정하라" 고 썼는데,
엔트리포인트의 인자 규칙도 똑같이 **가장 먼저 정했어야 할 것**이었다.
그걸 1년 뒤에 엎었다.

그래서 편 I 의 결론은 이것 하나로 정리되지 않는다.
**입력을 정하는 것으로도 부족했다.** 입력 안에 들어오는 것이 무엇을 의미하는지,
그 의미를 누가 정할 것인지가 그 다음 문제로 남았다.

이걸 1년에 걸쳐 두 번 배웠다. 편 I 은 한 번, 편 III 는 그 다음.

---

---

[개요](aclspv-essential.ko-kr.md) · **편 I** · [편 II](part-2-shape.ko-kr.md) · [편 III](part-3-foundation.ko-kr.md) · [편 IV](part-4-boundary.ko-kr.md)

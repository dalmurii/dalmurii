# aclspv-essential

> 주석 달린 C-family 소스를 libclang AST로 받아 SPIR-V 를 직접 내리는 C90 컴파일러 라이브러리.
> 59k LOC · 414 커밋 · 2025.12 – 2026.11

문서 종류: **4부작 테크니컬 에세이 + 랜딩 1페이지 + 데모 1개**
상태: **5편 원고 완료**, 게시 전 작업 남음
갱신: 2026-11-27

---

**개요** · [편 I](part-1-input.ko-kr.md) · [편 II](part-2-shape.ko-kr.md) · [편 III](part-3-foundation.ko-kr.md) · [편 IV](part-4-boundary.ko-kr.md)

---

## 목차

| 문서 | 내용 | 절 |
|---|---|---|
| **[개요 (이 페이지)](aclspv-essential.ko-kr.md)** | 타임라인 · 한 줄 정의 · 분량 · **랜딩 1페이지** | §0 §1 §2 랜딩 |
| [편 I](part-1-input.ko-kr.md) | 입력 — 정보를 잃는 IR 은 쓸 수 없다 | 1.1 – 1.8 |
| [편 II](part-2-shape.ko-kr.md) | 모양 — 재귀를 버리고, 스택을 만들었다 | 2.1 – 2.6 |
| [편 III](part-3-foundation.ko-kr.md) | 기반 — 요구사항 변경의 가격표 | 3.1 – 3.9 |
| [편 IV](part-4-boundary.ko-kr.md) | 경계 — 이식성은 타협하지 않는다 | 4.1 – 4.8 |

> 본문 4편은 각각 별도 페이지다. 랜딩을 읽고 내려가면 된다.

---

## 0. 타임라인 (커밋 근거)

1년치 커밋 중 서사를 만든 분기점은 넷이다.

| 시기 | 사건 | 커밋 |
|---|---|---|
| 2025.12 | clspv 를 링킹하다 실패. LLVM pass 로 시작 | `2d58d34` … `d7bad98` |
| **2025.12.28** | **입력을 IR → AST 로.** 같은 밤, 재귀 문제가 코드에 나타남 | `df47999`, `5041a0c` |
| 2026.05–06 | OpenCL C 를 그대로 따르지 않기로. visit / carve 분리 | `122f047`, `3ce532a` |
| **2026.10.08** | **`aclcur` 대이주** — memory → register-based (193 files) | `97c263f` |
| 2026.11.19–26 | 엔트리포인트 규칙 전환, RAII, 맹글링 | `157c644`, `e846153` |

<details>
<summary>전체 커밋 타임라인</summary>

| 시기 | 사건 | 근거 커밋 |
|---|---|---|
| 2025.12.03 | initial commit, LLVM/clang 링크 시도 | `2d58d34`, `ed49c54` |
| 2025.12.04 | CodeGen 용 C++ wrapper 채택 | `01bfe53` |
| 2025.12.06–07 | LLVM pass stub 연쇄 (`rewr_kern_fn` 등) | `6ac04ae`, `a77bf13`, `60abc88` |
| 2025.12.15 | **pass 만으로는 부족** — 출력이 여전히 OpenCL 타겟 | `d7bad98` |
| 2025.12.16 | `x_scale` 최초 등장 (당시 `lib/pass/scale.h`, 후 `aclutil/scale.h`) | `77349c0` |
| 2025.12.28 21:28 | **입력을 IR → AST 로** (`LLVMModuleRef → CXTranslationUnit`) | `df47999` |
| 2025.12.28 22:05 | root cursor visitor — 재귀 문제가 코드에 나타남 | `5041a0c` |
| 2026.01–05 | entrypoint → expression 순서로 확장 | `5614361` 등 |
| 2026.05.03 | assign 로직이 carve 밖으로, OpenCL C 를 그대로 따르지 않기로 | `122f047` |
| 2026.05.29–06.02 | carve 분리 → mass refactour → migration | `6bec7db`, `5aa86b7`, `c66e57b`, `3ce532a` |
| 2026.06.22 | 타인 PR, C90 형변환 수정 (414 커밋 중 유일한 AI 공동저자) | `9d1f1af` (#7) |
| **2026.10.08** | **`aclcur` 대이주** — memory-based → register-based + 벤더 헤더 폐기 | `97c263f` (#8, 193 files) |
| 2026.10.14 | view-based access + SSA tracking 완성 | `0777354` |
| 2026.10.24 | opcode 는 visit 에서 결정, carve 는 switch 로 소비 | `0d3d252` |
| 2026.11.19 | 추적 값 해제 버그 수정 | `c7ffee8` |
| 2026.11.26 | nested carve slice id 탈취 수정 | `c614c15` |

</details>

---

## 1. 한 줄 정의

> 주석 달린 C-family 소스를 libclang AST 로 받아 SPIR-V 를 직접 내리는 C90 컴파일러 라이브러리.

**랜딩 헤드라인:**
> *정보를 잃는 IR 은 쓸 수 없다 — clang AST 에서 SPIR-V 까지, 1년간 내린 4개의 결정*

---

## 2. 형태와 분량

- 4부작 테크니컬 에세이 + 랜딩 1페이지 + 데모 1개
- 통합 마크다운 1개로 작성 후 위키 게시 (편별 절 분리로 발행 가능하게 구성)
- 원고 완료. 분량은 아래 실측치 (코드블록·표·집필노트 제외, 한글자 + 영단어 기준)

| 편 | 제목 | 원고 | 성격 |
|---|---|---|---|
| 랜딩 | — | 848 | 1페이지, 동기 3문장 고정 |
| I | 입력 — 정보를 잃는 IR 은 쓸 수 없다 | 3,158 | 가장 읽히는 글. 엔트리포인트 재설계 + 약어 변경 포함 |
| II | 모양 — 재귀를 버리고, 스택을 만들었다 | 2,309 | 가장 희귀한 소재. 유입 훅 |
| III | 기반 — 요구사항 변경의 가격표 | 3,669 | 가장 두껍다. AI 가 없는 편 + RAII 로 마무리 |
| IV | 경계 — 이식성은 타협하지 않는다 | 2,178 | 시리즈의 주제를 두 번 반복해 닫는다 |
| | **합계** | **12,162** | |

---

## 3. 랜딩 1페이지 — 원고

### aclspv-essential

**주석 달린 C 를 SPIR-V 로 직접 내리는 C90 컴파일러 라이브러리**

clang AST 에서 출발해 SPIR-V 를 손으로 조립한다. LLVM IR 을 거치지 않는다.
C90 으로 쓰였고, 외부 헤더까지 C90 으로 강제한다.

`59k LOC` · `C90` · `libclang` · `SPIR-V` · `2025.12 – 현재 진행 중`

---

#### 왜 만들었나

clspv 를 C 프로젝트에 링킹했더니 정적 초기화 순서(siof)와 무한루프를 만났다.
문제는 clspv 가 아니라, 셰이더 컴파일 경계를 내가 통제할 수 없다는 사실이었다.
그래서 경계를 내 코드 안으로 가져오기로 했다.

---

#### 무엇을 하는가

C-family 소스에 주석(annotation)으로 SPIR-V 의 의미를 붙이고, 그것을 SPIR-V 모듈로 내린다.

```c
__attribute__((annotate("aclspv_execmodel(5)")))
__attribute__((annotate("aclspv_wrkgroup_size(1,1,1)")))
void t(
    __attribute__((annotate("aclspv_storage_class(1)"))) float* in,
    __attribute__((annotate("aclspv_storage_class(3)"))) float* out) {
    *out = *in * 2.0f;
}
```

호스트 쪽 API 는 이게 전부다.

```c
aclspv_compile_t c = ctx.build1(tu);   /* AST → 모듈 */
ctx.dump_output1(n, buf);              /* 모듈 → 워드 배열 */
```

`tu` 는 호출자가 소유하고 `build1` 까지 살아 있어야 한다. 컨텍스트는 번역 단위의 소유권을 갖지 않는다.

---

#### 무엇이 다른가

- **입력이 IR 이 아니라 AST 다.** LLVM IR 은 포인터 타입을 남기지 않는다. 주소공간과 layout 은 커널 산술의 정확성을 좌우하는데, 그 정보를 pass 가 읽을 수 없다. → *편 I*
- **재귀를 스택으로 바꿨다.** `clang_visitChildren` 의 재귀에 값을 돌려줄 곳이 없어서, operand 수를 헤더에 적고 쌓는 명시적 스택을 만들었다. visit 은 그 스택의 입구, carve 는 출구다. → *편 II*
- **기반은 한 번 갈아엎었다.** memory-based 에서 register-based 로. 커밋 스스로 "요구사항 변경의 가격표" 라고 적어 두었다. → *편 III*
- **C90 을 외부 의존성까지 강제한다.** libclang 과 spirv-headers 의 trailing comma 를 `cmake --build` 단계에서 변환한다. 손으로 벤더링하지 않는다. → *편 IV*

---

#### 검증

- 모든 테스트 모듈을 `spirv-val` 로 검증한다 — `test/compile/` **61 케이스** + 좁은 float 별도 7 케이스
- 언어 명세 **1,818줄** — `aclang.adoc`
- 어노테이션 속성 **23 종**, 좁은 float(f16 · bf16 · fp8 두 인코딩), structured control flow, inliner, C++ 소멸자

> 빌드가 통과하면 구조가 맞다. 통과하지 않으면 어디가 틀렸는지 컴파일러가 말해준다.

---

#### 지금 못 하는 것

미완성 프로젝트다. 다음은 의도적으로 지원하지 않는다.

- 전역 변수, 지정 초기화 목록, OpenCL 메모리 모델, `VK_KHR_relaxed_block_layout`
- `bf16` / `fp8` 블록 스코프 변수 — 인자·포인티·반환값·식 값으로만 존재한다
- fp8 산술·비교·math — 인코딩이 그런 명령을 정의하지 않는다. **f32 로 몰래 넓히지 않고** 컴파일 오류로 거부한다
- `enum` 과 `void *` 을 타입으로 쓰는 것. `short`/`char` 스칼라, 인라인 선언한 익명 struct, 함수 포인터, 배열→포인터 decay
- **logical addressing 에서의 포인터 산술·비교** (`p + n`, `p == q`) — logical pointer 는 크기가 없는 추상 핸들이라 step 이 없다. `p[0]` 은 `p` 자신이라 된다
- 재귀 호출 (직접·상호) — 기본은 거부하고 `ACLSPV_COMPILE_RECURSIVE_CALL` 로 보고한다. SPIR-V 자체는 재귀 `OpFunctionCall` 을 허용하지만 **Vulkan 은 순환 없는 호출 그래프를 요구한다** (`VUID-StandaloneSpirv-None-04634`). 타겟이 허용하면 `ACLSPV_CTX_FLAG0_ALLOW_RECURSION` 로 켤 수 있다

물리 주소 지정(`Physical32`/`Physical64`/`PhysicalStorageBuffer64`)에서는 반대다.
`p[i]` 가 `OpPtrAccessChain` 이 되고, 포인터 산술·비교가 **전부 동작한다** (`OpPtrDiff`, `OpPtrEqual`, …).

전체 목록은 [`aclang.adoc` 의 Restriction 절](https://github.com/aclspv/essential/blob/master/aclang.adoc#Restriction) 에 있다.

---

#### 더 읽기

1. **입력** — 정보를 잃는 IR 은 쓸 수 없다
2. **모양** — 재귀를 버리고, 스택을 만들었다
3. **기반** — 요구사항 변경의 가격표
4. **경계** — 이식성은 타협하지 않는다 — 대신 유지비를 0 으로

---

---

**개요** · [편 I](part-1-input.ko-kr.md) · [편 II](part-2-shape.ko-kr.md) · [편 III](part-3-foundation.ko-kr.md) · [편 IV](part-4-boundary.ko-kr.md)

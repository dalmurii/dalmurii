# 편 II — 모양 — 재귀를 버리고, 스택을 만들었다

---

[개요](aclspv-essential.ko-kr.md) · [편 I](part-1-input.ko-kr.md) · **편 II** · [편 III](part-3-foundation.ko-kr.md) · [편 IV](part-4-boundary.ko-kr.md)

---

**핵심 논지:** 층이 둘이다. **AI 가 강제한 것은 "직접 만들어야 한다" 는 조건**이고, **재귀가 강제한 것은 visit | carve 라는 형태**다. 순서를 섞으면 둘 다 틀린 이야기가 된다.

| 절 | 내용 | 근거 |
|---|---|---|
| 2.1 **동기 (1층)** | AI 가 없는 libclang API 를 지어냄 → 대화로 못 잡음 → **직접 만들어야 한다는 압박**. 아키텍처를 내가 잡기로 한 이유 | — |
| 2.2 **형태 (2층)** | **`clang_visitChildren` 재귀의 값을 돌려줄 곳이 없다.** 재귀를 스택으로 바꾸는 visit/carve 를 고른 이유 | `df47999`, `5041a0c` |
| 2.3 해법 ① | operator 를 만나면 **파싱시킬 operator 와 operand 수를 헤더로 넘기고**, operand 수를 다 읽으면 carve 로 넘기면서 헤더 하나를 부순다 | `lib/aclexpr/visit/`, `lib/aclexpr/carve/` |
| 2.4 해법 ② | **`x_scale` — 포인터 없는 연결리스트 스택.** 마지막 element 의 allocation 크기만 가변. 모든 링크는 오프셋 | `lib/aclutil/scale.h`, `df47999` |
| 2.5 AI 와의 관계 | 패턴이 쌓이자 AI 가 따라오기 시작했다. **"동기는 AI, 형태는 재귀"** 를 표로 명시해 두 층을 섞지 않는다 | `0d3d252` |
| 2.6 지금 되돌아보면 | "기괴하다" 는 평가도 틀렸고, "AI 방어 설계" 도 틀렸다. **재귀를 자료구조로 바꾼 것**이다 | — |
**핵심 문장:** *"재귀의 값을 동적 할당에 넘기고 싶지 않았다. 그래서 operand 가 헤더에 적힌 수만큼 쌓이기를 기다리는 스택을 만들었다. visit 과 carve 는 그 스택의 양쪽 끝이다."*

**주의:** 두 층을 섞지 않는다. "AI 방어를 위해 visit/carve 를 설계했다" 도, "AI 는 부산물일 뿐" 도 **둘 다 틀렸다.** AI 는 아키텍처를 직접 만들게 한 **조건**이고, visit/carve 는 재귀 문제가 정한 **형태**다.

---

이 편에는 층이 두 개다. 먼저 구분해 두고 시작한다.

| 층 | 질문 | 답 |
|---|---|---|
| **동기** | 왜 이 아키텍처를 **내가 직접** 만들어야 했나 | **AI 가 신뢰할 수 없어서.** 남에게 맡길 수 없었다 |
| **형태** | 왜 그게 하필 **visit / carve** 인가 | **재귀의 값을 돌려줄 곳이 없어서.** 스택으로 바꿨다 |

AI 가 만든 것은 이 구조의 **형태**가 아니다.
AI 가 강제한 것은 **"이걸 직접 만들어야 한다"** 는 조건이다.
그 조건 아래에서 형태를 정한 것은 재귀 문제다. 둘 다 실재하고, 순서가 있다.

---

## 2.1 그때의 상황 — 직접 만들어야 한다는 압박

entrypoint(`__kernel` 함수)를 먼저 짜고, 다음으로 식(expression) 처리로 넘어갔다.
이 당시 개발 도구는 **무료 티어의 Gemini CLI** 였다.

entrypoint 는 모양이 정해져 있었다.
함수 시그니처를 읽고, 인자에 storage class 를 붙이고, 데코레이션을 붙이고 `OpEntryPoint` 를 내린다.
입력이 작고 출력이 뻔하니 AI 가 만든 코드도 대부분 맞았다.

식은 달랐다.
operator 마다 operand 수와 타입 규칙이 다르고, 상수 기록(fold)과 부수효과 순서가 걸린다.

여기서 AI 는 **libclang 에 존재하지 않는 API 함수**를 지어내기 시작했다.
`clang_Cursor_` 로 시작하고, 시그니처도 그럴싸하다. 컴파일하면 그 자리에서 터진다.

그럴듯하기 때문에 더 나쁘다.
한 번 나오면 그다음 대화에서도 전제로 쓰인다.
AI 가 없는 함수를 코드에 박으면, 사라지는 것은 함수 하나가 아니라 **그 함수를 쓰는 설계 전체**다.

나는 그걸 잡으려고 대화를 계속 했다.
"그 함수 없어요." 그러면 AI 는 사과하고, 다른 없는 함수를 쓴다.
그리고 이 과정이 반복된다. **시간이 해결되지 않고 계속 지워진다.**

그때 든 생각은 이거였다.

> 이걸 AI 에 맡길 수 없다. 근본부터 **내가 만들어야 한다.**

이게 이 편의 출발점이다.
표현이 안 좋아서, 인프라가 없어서, 성능이 아쉬워서가 아니라
**확신할 수 없는 도구 위에 컴파일러를 쌓을 수 없어서** 아키텍처를 직접 잡기로 했다.

이건 기술 판단이라기보다 **신뢰의 문제**였다.
그리고 신뢰 문제에는 보통 답이 하나다. **내가 이해하는 것만 쓴다.**

## 2.2 그래서 형태는? — 재귀가 싫었다

여기서부터 완전히 다른 문제가 시작된다.
직접 만들기로 한 것과 별개로, 식(expression)을 어떻게 처리할지 정해야 했다.

식 하나를 처리하려면 트리를 내려가야 한다.
libclang 은 그걸 `clang_visitChildren` 로 시킨다.
그런데 이건 **callback 을 주고 재귀를 맡기는** 형태다.

2025년 12월 28일 21시 28분, `LLVMModuleRef` 를 `CXTranslationUnit` 으로 바꾸는 커밋이 올라갔다 (`df47999`).
그리고 **37분 뒤** 22시 05분에 루트 cursor visitor 가 들어갔다 (`5041a0c`).
입력을 IR 에서 AST 로 바꾼 날, 그날 밤에 재귀의 문제가 처음 코드로 나타났다.

```c
ae2f_inline static enum CXChildVisitResult iter_root(CXCursor h_cur, CXCursor h_cur_parent, CXClientData _h_ctx) {
#define h_ctx	((x_aclspv_ctx* ae2f_restrict)_h_ctx)
	assert(h_ctx); assert(h_cur.kind); assert(h_cur_parent.kind);
#undef	h_ctx
	return CXChildVisit_Recurse;
}
```

**함수 전체가 `return CXChildVisit_Recurse;` 한 줄이다.**
재귀는 내가 다룰 수 있는 코드가 아니라 **clang 이 내 대신 도는 드라이버 루프**다.

그러면 문제는 이렇게 귀결된다.

```c
/* 재귀로 작성하면 */
visit(expr) {
    lhs_value = visit(expr->lhs);   /* 돌아온 값을 어디에 둘 것인가 */
    rhs_value = visit(expr->rhs);   /* 두 번째 값은? */
    emit(op, lhs_value, rhs_value);
}
```

**재귀의 값을 돌려줄 곳이 없다.**
`clang_visitChildren` 의 callback 은 `CXChildVisitResult` 만 돌려준다. `CXChildVisit_Continue` 는 "다음 형제로" 라는 뜻이지 "내가 계산한 값"을 들고 갈 수 있다는 뜻이 아니다.
지역 변수는 callback 사이에 살아 있지 않다.

그러면 선택지는 둘이었다.

1. 재귀의 반환값을 **동적할당한 곳에** 넣고 callback 사이에 넘긴다
2. **재귀를 포기**하고, operand 를 세는 자료구조를 만든다

나는 2 번을 골랐다. 이게 visit/carve 와 `x_scale` 의 출발점이다.
AI 가 아니고, **`clang_visitChildren` 의 재귀 모델**이다.

## 2.3 해법 ① — 헤더로 operand 수를 약속한다

operator 를 만나면, 그 순간 **파싱시킬 operator 와 operand 수를 헤더에 적는다.**
그리고 operand 수를 다 읽으면 carve 로 넘기면서 **헤더 하나를 부순다.**

header 는 내가 쓴 것이 아니라, 실제 `enum ACLEXPR_OPBINCFG_` 다.

```c
enum ACLEXPR_OPBINCFG_ {
	ACLEXPR_OPBINCFG_NUMOPRND,      /* 몇 개 들어오나 */
	ACLEXPR_OPBINCFG_SPECCONSTANTOP,
	ACLEXPR_OPBINCFG_RESTYID,
	ACLEXPR_OPBINCFG_RESID,
	ACLEXPR_OPBINCFG_OPCODE,        /* 무엇을 할 건가 */
	ACLEXPR_OPBINCFG_END            /* 여기부터는 operand 들의 자리 */
};
```

무엇을 할 건가는 이 enum 의 값으로만 표현된다. 실제로는 이런 것들이다.

```c
enum ACLEXPR_OP_ {
	/* `&x`: 아무 명령도 내지 않는다. 결과는 operand 의 m_addr */
	ACLEXPR_OP1_ADDRESS,
	/* `*p`: operand 의 포인터 값에서 OpLoad */
	ACLEXPR_OP1_DEREF,

	/* `s.b`: OpCompositeExtract, 멤버 인덱스는 extra[1] 의 리터럴 */
	ACLEXPR_OP1_MEMBERREAD,

	/* `s.b = x`: OpCompositeInsert 로 합성한 뒤 store.
	 * RHS 는 operand slot 1, 베이스와 인덱스는 carve 때 커서에서 재도출 */
	ACLEXPR_OP2_MEMBERWRITE,
	/* `*p = x`: deref lvalue 의 포인터로 OpStore */
	ACLEXPR_OP2_DEREFWRITE,

	ACLEXPR_OP2_ADD,
	ACLEXPR_OP2_COMMA,   /* 양쪽 다 평가하고 값을 내지 않는다 */
	/* ... */
};
```

주목할 점은 **`visit` 의 결정이 "어떤 op 인가" 한 가지로 압축된다**는 것이다.
`ACLEXPR_OP2_MEMBERWRITE` 하나만 봐도 carve 가 무엇을 해야 하는지 안다.
멤버 인덱스가 어디 있는지, 커서를 다시 봐야 하는지까지 주석에 적혀 있다.
**작업 지시서가 enum 값 하나에 다 담겨 있다.**

`visit/op2/cmp.h` 는 실제로 이렇게 쓴다.

```c
VEC[ACLEXPR_OPBINCFG_NUMOPRND] = 2;      /* <-- 내가 두 개를 기다리겠다고 약속 */
VEC[ACLEXPR_OPBINCFG_SPECCONSTANTOP] = aclspv_opcode_to_wrd(SpvOpSpecConstantOp, 5);
VEC[ACLEXPR_OPBINCFG_OPCODE] = (aclspv_wrd_t) OPCODE;
```

그러면 `ACLEXPR_OPBINCFG_END` 뒤에 operand 두 자리가 남는다.
**frame 을 push 하고, 채워지기를 기다리고, 다 채워지면 pop 한다.**
재귀가 아니라 **명시적 스택**이다. 그 스택의 위쪽 절반이 visit 이고, 아래쪽 절반이 carve 다.

## 2.4 해법 ② — `x_scale`, 포인터없는 연결리스트 스택

여기서 사실 하나를 밝혀두자.
**`x_scale` 은 재귀 문제보다 먼저 존재했다** (2025.12.16, `77349c0`, 당시 `lib/pass/scale.h`).
LLVM pass 시절부터 쓰던 유틸리티다.
그래서 정확히는 "스택을 만들었다" 가 아니라 **"이미 있던 그릇이 이 문제에 정확히 들어맞았다"** 다.

그 그릇이 뭐였는지가 중요하다.

스택을 만들려면, **지금 맨 위 element 의 크기만 바꿀 수 있는** 리스트가 필요했다.

```c
/** @brief Kind of single linked list where only last one could be resized. */
struct x_scale {
	aclspv_wrd_t	m_id;
	aclspv_wrd_t	m_nxt;   /* 포인터가 아니라 **오프셋** */
	aclspv_wrd_t	m_prv;   /* 이것도 오프셋 */
	aclspv_wrd_t	m_buf;
	aclspv_wrd_t	m_sz;
};
```

`m_nxt` 와 `m_prv` 에 **주소가 아니라 base 로부터의 거리**가 들어간다.
꺼낼 때는 `base + offset` 으로 계산한다.

```c
#define get_nxt_from_scale(h_alloc, c_scale) \
	((x_scale*)((uintptr_t)(h_alloc)->m_p + (uintptr_t)(c_scale).m_nxt))
```

왜 포인터를 피했는가.
**block 이 realloc 되는 순간 모든 포인터가 죽는다.**
오프셋이면 base 만 새로 알려주면 전체가 산 채로 남는다. 이게 `x_scale` 의 전부다.

그 리스트는 **마지막 하나만 커질 수 있다**.

```c
ae2f_inline static aclspv_bool_t grow_last_scale(...)
{
	if(get_last_scale_from_vec(h_alloc)->m_nxt) return 1; /* 마지막이 아니면 거부 */
	ae2f_ifnezerr_strict(aclmem_cgrow(h_alloc, c_newsize + get_last_scale_from_vec(h_alloc)->m_buf)) return 1;
	...
}
```

frame 을 push 하면 그게 새 마지막이 된다.
operand 를 채우는 중에는 그 마지막만 늘어난다.
pop 하면 헤더를 하나 부수고 위의 것이 다시 마지막이 된다.

이 하나의 구조로 **visit 과 carve 가 같은 스택의 양쪽을 보게 되었다.**
visit 은 frame 을 만들고 채우고, carve 는 다 채워진 frame 만 소비한다.

처음에는 visit 과 carve 가 1:1 로 묶여 있었다.
지금은 그럴 필요가 없어졌다. 한 visit 이 여러 carve 를 만들 수도 있고, carve 만 있는 경우도 있다.
**재귀를 스택으로 바꾸놓으니 단계 수를 자유롭게 다룰 수 있게 된 것이다.**
이건 그때 의도한 게 아니라 나중에 생긴 이점이다.

## 2.5 AI 와의 관계 — 동기는 AI, 형태는 재귀

2.1 에서 미뤄 둔 이야기를 여기서 한다.

무료 티어 Gemini CLI 와 작업하면서 가장 자주 부딪힌 것은 **구조가 아니라 심볼**이었다.
AI 는 libclang 에 없는 함수를 만들고, 나는 그 함수를 찾느라 시간을 썼다.
"그런 함수 없어요" 라고 하면 다른 없는 함수를 들고 왔다.

이걸 대화로 고치는 건 끝이 없다.
**LLM 은 그럴싸한 다음 토큰을 생성할 뿐이고, 그 문장이 존재하는 심볼인지는 모른다.**
검증은 컴파일러만 할 수 있다.

그런데 구조를 손으로 먼저 짜 놓고 나서부터는 이 문제가 **설계 쪽으로 밀려났다.**
operator 하나를 맡기면 `visit/op1/foo.h` 와 `carve/op1/foo.c` 를 만들고, `enum ACLEXPR_OP_` 에 값을 붙이고,
헤더에 operand 수를 적어 냈다. 코드는 대체로 맞았다. **패턴을 학습한 것이다.**

이유는 단순하다. **내가 손으로 직접 몇 개를 같은 모양으로 써 놓았기 때문이다.**
유선이 남아 있으면 AI 는 그 선을 따라서 걷는다.

그리고 틀리면 대화가 아니라 **빌드가** 말해준다.
두 단계 사이에 오가는 것이 스택의 값뿐이라, AI 가 "그럴싸하게" 중간 상태를 하나 더 만들 자리도 없다.
모든 오류가 빌드 시점에, 설명이 필요 없는 형태로 뭉쳐 나온다.

여기까지 읽고 이렇게 정리하면 정확하다.

| | 무엇이 정했나 |
|---|---|
| **이 구조를 직접 만들기로 한 것** | AI 가 신뢰할 수 없었다 |
| **이 구조가 visit / carve 인 것** | 재귀의 값을 돌려줄 곳이 없었다 |
| **이 구조가 AI 와 잘 맞는 것** | 위 둘의 결과다. 의도가 아니다 |

**동기는 AI, 형태는 재귀.** 이 순서를 섞으면 둘 다 틀린 이야기가 된다.
AI 가 visit/carve 를 설계한 게 아니고, AI 없이도 이 구조는 필요했을 것이다.
다만 AI 가 없었다면 이 구조를 **내가 직접 쓰고 있었을지**는 확신이 없다.

## 2.6 지금 되돌아보면

당시 나는 이 구조를 스스로 "기괴하다" 라고 불렀다.
함수 하나로 끝낼 일을 두 파일로 나누고, 스택을 거쳐 값을 넘기고, 라벨을 `void*` 로 넘기니 이상할 만하다.

하지만 지금 보면 이건 **재귀를 포기하고 자료구조를 샀다는 것**뿐이다.

재귀는 코드가 짧다. 대신 값을 돌려줄 곳이 없다.
명시적 스택은 코드가 길다. 대신 값을 넣는 곳과 꺼내는 곳이 분리된다.
후자를 골랐다고 해서 그게 "기괴한" 것이 아니라 **재귀를 감당하지 않기로 한 선택**이다.

> 재귀의 값을 동적 할당에 넘기고 싶지 않았다. 그래서 operand 가 헤더에 적힌 수만큼 쌓이기를 기다리는 스택을 만들었다. visit 과 carve 는 그 스택의 양쪽 끝이다.

정리하면 이렇다.
**AI 때문에 이 아키텍처를 만들었고, 재귀 때문에 visit/carve 가 됐다.**
그리고 그 결과가 AI 를 다루기 좋은 형태였던 것은, 두 번째 결정의 부수적 성질이다.

---

---

[개요](aclspv-essential.ko-kr.md) · [편 I](part-1-input.ko-kr.md) · **편 II** · [편 III](part-3-foundation.ko-kr.md) · [편 IV](part-4-boundary.ko-kr.md)

# 편 III — 기반 — 요구사항 변경의 가격표

---

[개요](aclspv-essential.ko-kr.md) · [편 I](part-1-input.ko-kr.md) · [편 II](part-2-shape.ko-kr.md) · **편 III** · [편 IV](part-4-boundary.ko-kr.md)

---

**핵심 논지:** 추상화 교체의 진짜 대가는 코드량이 아니라 **이전 구조에는 없던 버그 종류가 생긴다**는 것이다.

| 절 | 내용 | 근거 |
|---|---|---|
| 3.1 요구사항 | memory-based → register-based. SPIR-V logical addressing 에서 SSA / phi 를 제대로 하려면 값이 레지스터여야 함 | — |
| 3.2 가격표 | 커밋 메시지를 그대로 인용: **"# THIS SHOULD BE MARKED AS A REMINDER HOW A CHANGE OF REQUIREMENTS COULD COST"** | `97c263f` |
| 3.3 통계 (정직한 분해) | 193 files, +12,933 / −15,852. **단, 두 종류의 변경이 섞여 있다** — ① 구조 교체 ② 손 벤더링 헤더 폐기 (편 IV) | `97c263f` |
| 3.4 고치는 동안 | 구체적 증거 — 추적 값 해제 버그, nested carve 가 바깥 slice 의 id 를 훔침 | `c7ffee8`, `c614c15` |
| 3.4.1 **AI 없음** | 전체 414 커밋 중 AI 공동저자는 `9d1f1af` 단 한 건. `97c263f` 에는 없음. 시리즈에서 유일하게 "대가를 지불만 한" 편 | `git log --grep` |
| 3.5 다음 커밋에서 완성 | view-based access + SSA tracking (`reg/view.c`, `reg/var.c`) | `0777354` |
| 3.6 이름 붙이기 | `aclty` / `aclexpr` 를 "utility" 라 부르던 시절이 끝나고 각자 **책임과 이름**을 갖게 됨. 이름 붙이기 = 리팩터링의 완료 조건 | — |
| 3.7 inliner 서브섹션 | **single-iteration loop scaffold** — early return 을 `OpSelection` 밖으로 branch 하지 않기 위해 loop 로 감싸 back-edge 로 되돌린다. slice-local register 문제와 직결 | `aclang.adoc` Inline 절, `c614c15` |
| 3.8 **scaffold vs 폴딩** | single-iteration loop scaffold 가 **리터럴 폴딩을 죽인다.** return 이 하나뿐인 본문은 scaffold 없이 carve 해서 리터럴을 살린다. API 가 리터럴 상태를 아웃파라미터로 돌려줘야 한다 | `ef69199`, `aclemit/inline.h`, `test/compile/inline-literal-fold.1.0.c` |
| 3.9 **RAII + 맹글링** | 소멸자 스코프 스택이 **다시 `x_scale`** 이다. 서브오브젝트 소멸자는 뷰라서 `OpFunctionCall` 불가 → **인라인 필수, 아니면 컴파일 오류** | `e846153`, `aclemit/dtor.h`, `aclemit/dtor.c` |
| 3.9.2 맹글링 + USR | Itanium 맹글링을 받아들이면 `static` 이름 충돌이 생긴다 → **USR 캐시와 한 쌍**. C++ 메서드와 `static` 을 같은 커밋에서 처리 | `68410a9`, `aclsym/fn.h` |
| 3.10 **왜 만들었나** | 셰이더에 C++ 소멸자가 꼭 필요한 건 아니다. 하지만 무시하면 "죽지 않고 조용히 틀리는" 실패다. **받아들이는 문법에 의미를 끝까지 붙이지 않으면 그건 컴파일러가 아니다** | — |

**핵심 문장:** *"구조를 바꾸면, 이전 구조에서는 존재하지 않았던 버그 종류가 생긴다. 그게 내가 지불한 가격표다."*

---

## 3.1 요구사항이 바뀌었다

처음엔 식 하나를 처리할 때마다 값을 어딘가에 **적어 두는** 방식이었다.
연산을 내리면 결과를 메모리에 앉히고, 다음 식은 거기서 읽는다.
단순하고, 항상 맞다. 로딩과 스토어만 제대로 나가면 된다.

그런데 SPIR-V 를 Vulkan 으로 쓰려면 logical addressing 을 쓰고,
그러면 SSA 와 phi 를 제대로 다뤄야 한다.
메모리 기반으로는 phi 를 만들 수 없다. phi 는 **레지스터의 값**에 대한 것이지 메모리 칸의 값에 대한 것이 아니기 때문이다.

그래서 요구사항이 바뀌었다.
**값은 메모리가 아니라 레지스터여야 한다.** 메모리는 레지스터가 될 수 없을 때만 쓰는 fallback 이 된다.

2026년 10월 8일, 이걸 결정했다.

## 3.2 가격표 — 커밋 메시지가 스스로 적어 두었다

그날 커밋의 첫 줄은 이렇다 (`97c263f`).

```
# THIS SHOULD BE MARKED AS A REMINDER HOW A CHANGE OF REQUIREMENTS COULD COST

jokes aside:
make middleware which is VERY similar to spir-v to make emission more dynamic
without copying ALL blocks while pushing middle-where of emission buffer.
```

처음부터 정답을 알았던 것이 아니다.
**"요구사항 하나가 이만큼 비싸다"는걸 내가 직접 지불하고 나서 커밋에 적어 둔 것**이다.
지금 와서 보면 이 문장은 자기 변호가 아니라 **예약된 교훈**이다.

## 3.3 통계는 정직하게 나눠야 한다

```
193 files changed, 12933 insertions(+), 15852 deletions(-)
```

이 숫자만 보면 "기반을 갈아엎었다" 로 읽힌다.
정확히 말하면 **두 종류의 변경이 한 커밋에 섞여** 있다.

| 종류 | 파일 | 추가 | 삭제 |
|---|---|---|---|
| ① 구조 교체 (`aclcur` 신규 등) | 186 | **12,933** | 2,959 |
| ② 손 벤더링 헤더 폐기 (`inc/aclspv3rd/`) | 8 | 0 | **12,893** |

삭제된 15,852줄 중 **81%가 ②번**이다.
`inc/aclspv3rd/` 는 8개 파일뿐인데 12,893줄이었다. `clang/idx.h` 하나가 6,982줄이었다.

②는 이 이야기의 주인공이 아니다. 자세한 것은 편 IV 에서 다룬다.
여기서 중요한 것은 **①만 봐도 186개 파일에서 9,974줄이 순증했다**는 사실이다.
파일 186개를 건드리고서 "리팩터링 좀 했다" 고 말할 수는 없다.

그리고 이 커밋은 **`aclcur/` 를 5,679줄 새로 만든 커밋**이다.
기존 코드를 고친 게 아니라, **옆에 새 기반을 세우고 옛것을 그 위로 옮긴** 작업이다.

## 3.4 고치는 동안 무엇이 깨지는가

가장 힘든 것은 코드를 고치는 게 아니라, **고치는 동안 무슨 일이 벌어지는지 모른 채 고치는 것**이었다.

옛 코드는 메모리 기반이라 "값이 여기 있다" 가 분명했다.
새 코드는 "값이 이 레지스터에 있다, 근데 그 레지스터는 아직 안 만들어졌을 수도 있다" 가 된다.
**두 모델이 동시에 트리에 살아 있는 기간**이 가장 위험했다.

그 기간 동안 나온 버그가 있다. 모두 `0777354` 이후의 커밋이다.

**`c7ffee8` — "aclcur_store_reg released the reg's previous tracked value"**

레지스터가 "추적 중" 상태를 쓰다가, 스토어가 그 **이전** 추적 값을 해제해 버렸다.
메모리 기반에서는 이런 개념이 없었다.
스토어는 그냥 메모리에 쓰는 것이었다. "이전 값이 무엇이었다" 는 상태가 아예 존재하지 않았다.

**`c614c15` — "the nested carve stole the outer slice's ids"**

더 나쁜 것도 있었다.
바깥 인라이닝 구간이 자기 id 를 **예약**만 해 둔 상태에서, 그 안에서 중첩 인라이닝이 일어나면 **바깥 구간의 id 를 가져갔다.**
결과적으로 바깥 슬라이스의 레지스터에 다른 슬라이스의 루프가 쓴다.
그 레지스터에 대한 이후 모든 읽기가 **남의 루프에 속한 노드**로 해석됐다.

이것도 메모리 기반에서는 있을 수 없는 버그다.
**id 예약이라는 개념 자체가 없었기 때문이다.**

> 구조를 바꾸면, 이전 구조에서는 존재하지 않았던 버그 종류가 생긴다.

이게 이 커밋을 내고 치른 값이다.

## 3.4.1 이 편에는 AI 가 없다

여기서 이 시리즈의 다른 편과 결정적으로 갈린다.
**이 커밋에는 AI 가 기여하지 않았다.**

전체 414개 커밋을 뒤져 보면, AI 공동 저자 표기(`Co-authored-by`)는 **단 한 번** 나온다.
2026년 6월 22일, `9d1f1af` — 다른 사람이 올린 PR 이고, 내용은 **C90 암시적 형변환 누락 수정**(4 files, ±18줄)이다.
본문에 `chatgpt` · `claude` · `gemini` 같은 단어도, `Generated-by` 류의 꼬리표도 없다.

`97c263f` 에는 그런 꼬리표가 없다.
커밋 메시지가 스스로 자기 상태를 적어 두었다.

```
# THIS SHOULD BE MARKED AS A REMINDER HOW A CHANGE OF REQUIREMENTS COULD COST
```

이 대문자 경고문은 AI 가 쓰지 않는다.
AI 는 "이 변경이 요구사항 하나 때문에 이만큼 비쌌다" 는 판단을 하지 않는다. 그건 **비용을 실제로 지불한 사람만 쓸 수 있는 문장**이다.

그래서 이 편은 시리즈에서 가장 어두운 편이다.
편 I 은 입력을 고른 이야기이고, 편 II 는 자료구조를 고른 이야기이고, 편 IV 는 도구를 만든 이야기다.
셋 다 **옳은 선택**이 있었다.

편 III 은 그런 게 없다.
**옳은 선택은 이미 되어 있었고, 남은 것은 그 대가를 186개 파일에 걸쳐 지불하는 일뿐이었다.**
그리고 그것을 대신 해 줄 도구도, 대신 해 줄 사람도 없었다.

## 3.5 구조가 아니라 보기를 갈랐다

여기서 한 번 더 방향을 바꿨다. 10월 14일, `0777354`.

**view-based access.**

```c
/** this register is a typed view of another register's storage.
 * things could be:
 * - member of a struct/union
 * - element of an array
 * - dereference of a pointer with smaller types than original
 * */
ACLCUR_FLAG0_REG_ALIAS2,
```

레지스터를 그대로 두고, **그 저장소를 다르게 보는 것**을 레지스터로 만들었다.
`s.b` 도, `arr[i]` 도, 작은 타입 포인터의 역참조도 **view** 다.
레지스터 하나를 통째로 만들지 않고, **base + 인덱스 체인**으로 가리킨다.

이때 ALIAS 와 뷰(`ACLCUR_FLAG0_REG_ALIAS2`) 를 구분한 것이 중요했다.
둘 다 "다른 레지스터를 가리키는" 레지스터지만, **어디까지 가서 멈추는가**가 다르다.

```c
/** unlike ACLCUR_FLAG0_REG_ALIAS, a view IS an operation subject:
 * it has its own type (m_ty) and its own interface callbacks
 * (m_in.m_addr, m_in.m_load, m_in.m_store, ...) which compute
 * parent-relative access. LOAD/STORE/PHI nodes may reference a
 * view directly, and aclcur_reg_resolve() stops at it. */
```

**ALIAS 는 컴파일 타임 간접이다.**
resolve 가 부모로 끝까지 올라가고, 자기 값 추적은 아예 조회되지 않으며, LOAD/STORE 노드가 ALIAS 를 참조하는 일은 없다.
즉 도중에 보이는 별칭일 뿐, 트리에 흔적을 남기지 않는다.

**뷰는 거기서 멈춘다.**
자기 타입과 자기 인터페이스(`m_addr` / `m_load` / `m_store`)를 갖고, `resolve` 가 더 올라가지 않는다.
LOAD/STORE/PHI 가 뷰를 **직접** 참조한다.

주목할 점은, 그런데도 **저장소는 여전히 부모의 것이다.**
헤더가 "the storage is owned by the register at m_...m_ref.m_id" 라고 못박는다.
뷰는 소유하는 대신 **주소를 계산하는 방법**(`m_addr`)을 소유한다.

이 구분이 없으면 "별칭" 과 "주소 계산" 이 섞인다.
ALIAS 가 연산 대상이 되어 LOAD/STORE 노드에 박히는 순간, resolve 가 끝까지 올라가야 할 곳과 멈춰야 할 곳이 구분되지 않는다.

또 하나의 설계 판단이 더 보인다.
`*p` 는 멤버 뷰가 아니다. **부모 없는 GHOST 레지스터**다.

```c
/** create (or reuse) a GHOST register anchored on the pointer VALUE c_base
 * (D6): a parentless DEREF view. its m_ty is the pointee of c_base's
 * pointer type ... all address work is forwarded through m_base */
aclspv_id_t aclcur_reg_ghost(aclspv_id_t c_base, h_aclspv_ctx_t h_ctx);
```

`s.b` 는 **부모의 저장소 안 오프셋**이지만, `*p` 는 **포인터 값이 가리키는 곳**이다.
전자에는 부모가 있고, 후자에는 부모가 없다.
같은 "뷰" 로 묶어 버렸다면 `m_addr` 이 무엇을 기준으로 OpAccessChain 을 만들지가 경우마다 달라졌을 것이다.

그리고 쓰기가 일어나면 이 계층을 따라 **무효화가 연쇄된다.**

```c
/** writing a view invalidates the tracking of the view itself,
 * of every ALIAS2 ancestor (aggregate no longer matches memory)
 * and of every ALIAS2 descendant (sub-view of the written region) */
```

`arr[i] = v` 하나로 조상인 `arr` 과 자손 뷰들이 같이 "최신 아님" 이 된다.
이건 뷰가 값을 **소유하지 않기 때문**에 필요해진 규칙이다.
메모리 기반에서는 `arr[i] = v` 가 그냥 스토어 한 번이고 끝이었다.
레지스터 기반에서는 **캐시해 둔 값이 언제 거짓이 되는지를 명시해야** 한다.

## 3.6 이름 붙이기 = 리팩터링의 완료 조건

`97c263f` 에는 숫자보다 더 좋은 변경이 들어 있다.

**디렉터리 이름.**

| 이전 | 이후 |
|---|---|
| `lib/util/constant.c`, `lib/util/fn.h`, `lib/util/emitx.h` ... | `aclconst/`, `aclutil/`, `aclty/`, `aclval/`, `aclcur/`, `aclcfg/` |

`lib/util/` 은 **잡동사니 서랍**이었다.
받을 만한 데가 없으면 `util` 에 넣었다.
상수 도 있는 곳, 함수도 있는 곳, 타입도 있는 곳, 커서도 있는 곳.

갈아엎으면서 이걸 **전부 쪼갰다.**
이름이 붙은 순간 각 모듈은 **책임을 갖게 되었다.**
'상수를 다루는 곳에 있으니 상수를 다루는 게 맞다' 는 판단이 이름만으로 가능해졌다.

지금 보면 이게 이 커밋의 진짜 완료 선언이다.
구조를 바꾼 것도, 버그를 고친 것도 아닌 **"이름이 맞는 것"** 이 리팩터링의 끝이다.
지금도 `aclty` 안에는 타입만 있고, `aclcur` 에는 커서와 레지스터만 있다.

## 3.7 서브섹션 — 인라이너와 single-iteration loop

이 구조 전환과 정확히 맞물리는 기능이 **인라이너**다.

`always_inline` 을 함수 호출 없이 펼치려면, 그 본문의 `return` 을 **호출자의 `return`** 으로 바꿀 수 없다.
그리고 구조적 제어흐름에서는 `OpSelection` 안에서 밖으로 나가는 branch 를 만들 수 없다.

해법은 **본문을 single-iteration loop 로 감싸는** 것이었다.

```c
/* lib/aclemit/inline.h */
/** multiple returns through if/switch are inlined through a single-iteration
 * loop scaffold; returns under a nested loop are not a structured exit from
 * that loop, so such bodies fall back to OpFunctionCall. */
```

```c
/* lib/aclemit/inline.h */
/* the body is wrapped in a single-iteration loop; its return paths branch to
 * the loop continue target and the result / done flag are carried by
 * loop-header phis, so the caller's own return state is untouched. */
```

`return` 이 발견되면 **그 loop 의 continue 타깃으로 branch** 하고,
반환값과 종료 플래그는 **loop-header 의 phi** 가 나른다.
`OpReturn` 은 루프가 끝난 뒤 껍질에서 한 번만 나간다.

여기서 앞의 `c614c15` 가 다시 등장한다.
중첩 인라인이 일어나는 순간, **바깥 루프의 phi 가 안쪽 루프의 값**을 보게 된다.
그래서 이 처리를 이렇게 고쳤다:

```c
/** the scaffold's own ids, and the registers named straight away.
 * taking and naming the registers before anything else keeps them out of reach. */
```

**이건 버그 수정이 아니라 모델의 한계가 드러난 것이다.**
메모리 기반에서는 루프가 무엇을 나르는지를 걱정할 필요가 없었다.
레지스터 기반에서는 **모든 phi 의 소유권**을 명시적으로 정해야 한다.

> 인라이너를 만들려고 register 로 갔더니, 인라이너를 만들려면 다시 그 레지스터의 소유권 문제를 풀어야 했다.

## 3.8 그런데 그 scaffold 가 폴딩을 죽였다

3.7 을 다 만든 직후에, 다른 문제가 드러났다 (`ef69199`, 2026-11-27).

```c
__attribute__((always_inline)) int add3(int a) { return a + 3; }
void entry(int* out) { *out = add3(4) + 1; }
```

`add3` 의 본문은 `return a + 3` 하나다.
이걸 3.7 의 scaffold 로 감싸면, `a` 는 loop-header phi 를 거쳐 읽힌다.
그 순간 `4` 는 **리터럴이 아니라 런타임 값**이 된다.

그러면 `add3(4) + 1` 은 상수 8 로 접히지 않는다.
`OpConstant 8` 대신 `OpLoad` + `OpIAdd` 가 나간다.
**최적화를 켜려고 만든 구조가, 다른 최적화를 껐다.**

### 3.8.1 해법 — scaffold 를 안 쓰는 경우를 하나 더 만든다

본문 모양이 하나뿐인 경우에는 scaffold 가 필요 없다.

```c
/* lib/aclemit/inline.h */
/** a body whose only return is the last statement of its block is carved
 * straight into the caller's block: the return stores the result and leaves
 * the block open, so no scaffold, no carry phi — which is what keeps a literal
 * argument a literal on the way in AND on the way out. */
```

**return 이 블록의 마지막 문장 하나뿐이면**, 그 본문은 호출자의 블록에 **그대로** 조각난다.
블록을 닫지 않고 결과만 스토어하고 열어 두면, 파라미터 읽기가 여전히 호출자의 SSA 값이다.

| 본문 모양 | 처리 | 리터럴 |
|---|---|---|
| return 이 블록 마지막 하나 | scaffold 없이 그대로 carve | **유지** → `add3(4) + 1` = 상수 8 |
| return 여러 개 / selection 안 | single-iteration loop scaffold | phi 를 거쳐 런타임 값으로 붕괴 |

### 3.8.2 API 가 리터럴 상태를 돌려줘야 했다

여기서 함수 시그니처가 바뀐다.

```c
aclspv_bool_t aclemit_inline_fn(
		CXCursor	c_fn,
		CXCursor	c_body,
		const aclspv_id_t* c_args,
		aclspv_wrd_t	c_num,
		aclspv_id_t*	wr_ret,
		acltrl_mask_t*	wr_lit_mask_opt,   /* 추가 */
		acltrl_t*	wr_literal_opt,        /* 추가 */
		h_aclspv_ctx_t	h_ctx
		);
```

주석이 이유를 직접 말한다.

```c
/* wr_lit_mask_opt / wr_literal_opt receive that value's literal state: a
 * literal return value stays a literal here instead of collapsing into the
 * runtime phi, so a call site can keep folding (`f(4) + 1`). */
```

**인라이닝이 끝난 뒤에도 그 값이 리터럴이었는지를 호출자가 알아야 한다.**
모르면 `add3(4) + 1` 의 오른쪽 항을 붙일 때 접을 수 없다.

이게 편 III 의 반복된 교훈을 또 한 번 보여준다.
**값을 넘기는 것과, 그 값이 무엇인지 함께 넘기는 것은 다른 일이다.**

### 3.8.3 그래서 이 절은 3.7 의 반전이다

3.7 에서 scaffold 는 **early return 을 구조적으로 처리하는 해법**이었다.
참이다. 그게 없으면 `OpSelection` 밖으로 나가는 branch 를 만들어야 한다.

하지만 그 해법은 **phi 를 하나 더 만드는 일**이고, phi 는 리터럴을 지운다.
그래서 최적화와 구조적 제어흐름이 같은 자리에서 충돌했다.

답은 하나를 포기하는 게 아니었다.
**필요 없는 경우에는 scaffold 를 안 쓰는 것**이었다.
return 이 하나면 scaffold 는 애초에 필요 없다. 필요할 때만 쓴다.

> 구조를 정당화한 논리와, 그 구조를 피하는 논리가, 같은 파일의 위아래 주석에 나란히 있다.

## 3.9 그 다음에 온 것 — RAII 와 맹글링

`aclcur` 이주가 10월이었고, 그 위에 C++ 객체 모델을 올린 것이 **11월 26일**이다.
문서 기준으로 거의 마지막 작업이다.

그날 하루에 **14커밋**이 올라갔다.
인라인 관련 수정만 네 개, 소멸자 두 개, 맹글링, `c89 on windows` 수정, 예제, 문서.
이 시리즈의 후반부 작업이 전부 이 하루에 몰려 있다.

`always_inline` 이 생기고 나니 그 위에 얹을 수 있는 게 생겼다.
**소멸자다.** RAII.

```c
struct A { int x; A(){x=1;} ~A(){x=0;} };
struct B { A a; A arr[2]; int y; B(){y=2;} ~B(){y=3;} };
void entry(void) { B b{}; }
```

`b` 가 스코프를 벗어나면 `~B()` 가 돌고, 그 안에서 `~A()` 가 세 번(멤버 하나, 배열 둘) 돈다.

이걸 하려고 만든 것이 **소멸자 스코프 스택**이다.

```c
/* lib/aclemit/dtor.h */
/** enter a lexical block. */
aclspv_bool_t aclemit_dtor_push(h_aclspv_ctx_t h_ctx);

/** leave the current lexical block, emitting its live destructors in reverse
 * declaration order. */
aclspv_bool_t aclemit_dtor_pop(h_aclspv_ctx_t h_ctx);

/** flush and remove every frame whose scale id is greater than c_base_id.
 * used by the inliner when an inlined body returns. */
aclspv_bool_t aclemit_dtor_flush_to(
		h_aclspv_ctx_t	h_ctx,
		aclspv_wrd_t	c_base_id
		);
```

**여기서 `x_scale` 이 다시 나온다.**
`flush_to` 가 받는 `c_base_id` 는 scale 의 id 다. 소멸자 스택이 곧 `x_scale` 이다.

편 II 에서 재귀를 피하려고 만든 그 자료구조가, 여기서는 **어느 블록이 어느 블록 안에 있는지**를 나타내는 데 다시 쓰인다.
`return` 이나 `break` 로 블록을 빠져나가면, 그 프레임보다 안쪽 것만 골라서 소멸자를 돌려야 한다. 그게 `flush_to` 다.

## 3.9.1 그리고 여기서 소유권 문제가 한 번 더 터진다

소멸자를 붙이자마자, 편 III 앞부분의 주제가 또 나온다.

**SPIR-V 는 서브오브젝트의 포인터를 `OpFunctionCall` 인자로 넘기는 것을 거부한다.**

`b.a` 의 소멸자를 호출하려면 `&b.a` 를 넘겨야 하는데, logical addressing 에서 그건 `OpAccessChain` 뷰다.
뷰를 함수 인자로 못 넘긴다. (3.5 에서 본 그 뷰다.)

그래서 이렇게 처리했다.

```c
/* lib/aclemit/dtor.c */
/** a subobject is an OpAccessChain view; SPIR-V rejects it as an
 * OpFunctionCall pointer argument, so the destructor body has to be
 * carved here. ... a destructor declared neither way cannot be
 * carved, and so cannot be used on a subobject. */
if(p_reg->m_flag0 & aclcur_flag0_reg(ACLCUR_FLAG0_REG_ALIAS2)) {
	if(aclattr_is_noinline(c_rec->m_cur)
			|| !(aclattr_is_always_inline(c_rec->m_cur)
				|| clang_Cursor_isFunctionInlined(c_rec->m_cur))) {
		err_puts("[dtor] a subobject destructor must be inlinable");
		_aclctx_err(h_ctx, ACLSPV_COMPILE_SUBOBJECT_DTOR_NOT_INLINE);
		return 0;
	}
```

**서브오브젝트 소멸자는 반드시 인라인할 수 있어야 한다.**
아니면 컴파일 오류다. 조용히 건너뛰지 않는다.

이건 제약이지만, 조용히 틀리는 것보다 낫다.
소멸자를 못 불렀는데 컴파일이 성공하면, 그건 **자원이 안 풀리는 셰이더**다.

그리고 이 제약이 편 II 와 만난다.
소멸자를 인라인하려면 single-iteration loop scaffold 가 필요하고, 그건 레지스터 소유권 문제(3.7)를 부른다.
**C++ 소멸자 하나 붙이려고 편 II 와 편 III 의 거의 모든 것이 필요했다.**

## 3.9.2 맹글링 — 그리고 이게 왜 같은 커밋에 있었나

같은 날, 다른 커밋에서 **맹글링을 받아들이게** 했다 (`68410a9`).

```c
/* lib/aclsym/fn.h */
/** the name is the symbol name: clang_Cursor_getMangling(), or the spelling
 * when clang has no mangling for it. this is what OpName and
 * LinkageAttributes carry, so the display name and the symbol name are one
 * string. C and `extern "C"` declarations come out unmangled; C++
 * declarations carry their Itanium name. */
```

이게 없으면 C++ 메서드는 쓸 수 없다.
`A::A()` 와 `A::~A()` 는 C 에 없는 개념이고, 소스상 이름은 `A` 로 같다.
Itanium 맹글링을 그대로 받아야 서로 구분된다.

주의할 점은 **둘을 동시에 처리했다**는 것이다.

```c
/** two static entities may share one mangled/display name; the
 * USR keeps them apart. zero for a normal symbol. */
aclspv_wrd_t	m_idx_usr;
```

맹글링은 C++ 를 위해 필요했고, **USR 은 `static` 함수를 위해** 필요했다.
맹글링을 도입하면 서로 다른 두 `static` 함수가 같은 이름을 가질 수 있게 된다.
그래서 맹글링과 USR 캐시는 **한 쌍**이었다.

여기서도 편 II 의 결론이 반복된다.
**한쪽을 바꾸면 다른 쪽 규칙이 따라 바뀐다.**
이름을 받아들이는 순간, 이름의 유일성이 깨지고, 그걸 다시 보장할 장치가 필요해진다.

## 3.10 그런데 이걸 왜 만들었나

여기까지만 보면 기술 나열이다. 정직하게 말해야 한다.

**Vulkan 컴퓨트 셰이더에 C++ 소멸자와 맹글링이 꼭 필요한가?**
아니다. 필요하지 않다.

그런데도 만들었다.

2025년 12월에 이 프로젝트를 시작한 이유가 **"라이브러리 경계를 통제할 수 없다"** 였다 (편 I 1.1).
그 경계 안으로 들어온 이상, **C++ 코드를 받았을 때 어디까지 의미가 보존되는지**가 프로젝트의 정직성 문제가 된다.

소멸자를 무시하고 컴파일하면 어떻게 되는가.
SPIR-V 는 나오고 `spirv-val` 도 통과하고, 셰이더는 돌고, **자원은 안 풀린다.**
편 I 1.3 의 "죽지 않지만 조용히 틀리는" 실패와 정확히 같은 모양이다.

그래서 둘 중 하나를 골라야 했다.
**소멸자를 제대로 구현하거나, 소멸자가 있는 코드를 거부하거나.**
무시하는 선택지는 없었다.

이 프로젝트는 전자 중에서 **가능한 만큼**을 골랐다.
정확히는 편 I 에서 쓰던 논리 그대로다.

> C90 이라는 원칙을 자기 코드에만 적용하면 그건 취향이고, 외부 의존성까지 밀어붙이면 그건 이식성이다.

입력 언어에 대해서도 같다.
**받아들이는 문법에 의미를 끝까지 붙이지 않으면, 그건 컴파일러가 아니다.**

---

---

[개요](aclspv-essential.ko-kr.md) · [편 I](part-1-input.ko-kr.md) · [편 II](part-2-shape.ko-kr.md) · **편 III** · [편 IV](part-4-boundary.ko-kr.md)

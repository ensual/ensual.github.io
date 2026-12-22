# 100 Problems for Lean 4, Computational Mathematics

written by Heesung Shin, Inha University, March 2027

- 코드를 [Lean 4 웹 에디터](https://live.lean-lang.org/#project=mathlib-stable)에 붙여 넣고 `sorry`를 지워 완성하여라.
- Lean 00-49는 `import` 없이 순수 Lean으로 푼다. Lean 44까지는 자동 전술을 쓰지 않고, Lean 45부터 `omega`와 `simp`를 쓴다.
- Lean 50-99는 파일 첫 줄에 `import Mathlib`이 필요하다.
- 차시 첫머리에 준비 코드가 있으면, 그 차시의 문제보다 먼저 붙여 넣는다.
- 앞 문제의 함수나 정리를 쓰는 문제가 있으므로, 같은 차시의 문제는 차례로 이어 붙인다.
- 검증한 버전: Lean v4.37.1, Mathlib v4.37.1

## 0차시. Lean 시작하기: Python과 Lean은 무엇이 다른가

**학습목표**

- Python과 Lean의 목표가 어떻게 다른지 설명한다.
- 계산, 주장, 증명을 구별한다.
- `def`로 함수를 정의하고, 타입이 하는 일을 이해한다.

### Lean 00
다음 코드의 결과를 먼저 예측한 뒤 실행하여 확인하여라.
Python에서 `7 / 2`, `3 - 5`, `7 / 0`을 실행한 결과와 어떻게 다른지 설명하여라.

```lean
#eval 7 / 2
#eval 7 % 2
#eval 3 - 5
#eval 7 / 0
#eval 2 ^ 100
```

### Lean 01
다음 식의 타입을 예측한 뒤 확인하여라.
특히 마지막 두 식이 `true`나 `false`가 아니라 `Prop`(명제)이라는 것을 확인하고,
`3 = 5`는 거짓인데도 오류가 나지 않는 까닭을 생각하여 보아라.

```lean
#check 3 + 4
#check (3 : Int)
#check "3"
#check 3 == 5
#check 3 < 5
#check 3 = 5
```

### Lean 02
타입을 적절히 지정하여, `3 - 5`를 계산한 값이 `-2`가 되도록 `minusTwo`를,
`7 / 2`를 계산한 값이 `3.5`가 되도록 `threeHalf`를 완성하여라.
`-2`나 `3.5`를 직접 쓰지 말고 뺄셈과 나눗셈을 사용하여라.

```lean
def minusTwo : Int :=
  sorry

def threeHalf : Float :=
  sorry

#eval minusTwo     -- 기대값: -2
#eval threeHalf    -- 기대값: 3.500000
```

### Lean 03
다음 Python 코드는 `1`을 출력하고 문제없이 끝난다. `"one" + 1`이라는 잘못된 식이 있는데도 왜 오류가 나지 않는가?

    def label(b):
        if b:
            return 1
        else:
            return "one" + 1

    print(label(True))

Lean에서는 어떤지 보자. 아래 첫 줄의 `--`를 지워 오류 메시지를 읽어 보아라.
한 번도 실행하지 않았는데 오류가 나는 까닭을 설명하고, 첫 줄은 되돌려 놓아라.
그 뒤 `b`가 참이면 `"1"`, 거짓이면 `"one"`을 돌려주는 올바른 함수 `label`을 완성하여라.

```lean
-- def label (b : Bool) : Nat := if b then 1 else "one"

def label (b : Bool) : String :=
  sorry

#eval label true      -- 기대값: "1"
#eval label false     -- 기대값: "one"
```

### Lean 04
`2 + 3`이 `6`과 같다는 거짓을 세 가지 방법으로 써 보자. 처음 두 줄의 결과를 예측하고 확인하여라.
셋째 줄은 `--`를 지워 어떻게 되는지 본 뒤 되돌려 놓아라. 세 줄은 각각 계산, 주장, 증명 중 무엇인가?

마지막으로, 등호 오른쪽의 `sorry`에 알맞은 수를, 끝의 `sorry`에 `rfl`을 써서 옳은 증명을 완성하여라.

```lean
#eval 2 + 3 == 6
#check 2 + 3 = 6
-- example : 2 + 3 = 6 := rfl

example : 17 * 3 = sorry := sorry
```

### Lean 05
두 자연수의 차이를 돌려주는 함수 `distance`를 완성하여라. 어느 쪽이 크더라도 올바른 값이 나와야 한다.
단순히 `a - b`라고 쓰면 왜 안 되는지 설명하여라.

```lean
def distance (a b : Nat) : Nat :=
  sorry

#eval distance 10 3     -- 기대값: 7
#eval distance 3 10     -- 기대값: 7
```

### Lean 06
연도 `y`가 윤년이면 `true`, 아니면 `false`를 돌려주는 함수 `isLeap`을 완성하여라.
윤년은 4의 배수이면서 100의 배수가 아닌 해, 또는 400의 배수인 해이다.

```lean
def isLeap (y : Nat) : Bool :=
  sorry

#eval isLeap 2024     -- 기대값: true
#eval isLeap 2026     -- 기대값: false
#eval isLeap 1900     -- 기대값: false
#eval isLeap 2000     -- 기대값: true
```

### Lean 07
인하대학교 학번 `12XXYYYY`에서 3번째와 4번째 숫자는 입학년도를 의미한다. (Python 13을 떠올려 보자.)
학번을 문자열이 아니라 **자연수**로 받아 입학년도 두 자리를 돌려주는 함수 `entryYear`를 완성하여라.
`/`와 `%`만 사용하여라.

```lean
def entryYear (id : Nat) : Nat :=
  sorry

#eval entryYear 12345678     -- 기대값: 34
#eval entryYear 12261234     -- 기대값: 26
```

### Lean 08
오일러는 식 `n² + n + 41`의 값에 소수가 많다는 것을 발견하였다. 이 식을 계산하는 함수 `euler`를 완성하여라.

그러면 `n`이 0부터 39까지일 때 모두 소수인지 확인하는 줄이 `true`가 된다.
40번이나 확인했으니 "모든 자연수 `n`에 대하여 `n² + n + 41`은 소수이다"라고 말해도 되는가?
소수가 아닌 경우를 찾아 `counterexample`에 쓰고, 마지막 줄을 `rfl`로 증명하여라.

`isPrime`은 미리 만들어 두었다. 안에 쓰인 `fun`과 리스트는 1차시에 배우므로 지금은 읽지 않아도 된다.

```lean
def isPrime (n : Nat) : Bool :=
  n >= 2 && (List.range n).all (fun d => d < 2 || n % d != 0)

def euler (n : Nat) : Nat :=
  sorry

#eval euler 1                                             -- 기대값: 43
#eval (List.range 40).all (fun n => isPrime (euler n))    -- 기대값: true

def counterexample : Nat :=
  sorry

#eval isPrime (euler counterexample)                      -- 기대값: false

example : euler counterexample = 41 * 41 :=
  sorry
```

### Lean 09 (도전)
세 변의 길이 `a`, `b`, `c`를 받아 삼각형의 종류를 돌려주는 함수 `triangle`을 완성하여라.

- 삼각형을 만들 수 없으면 `"없음"`
- 세 변이 모두 같으면 `"정삼각형"`
- 두 변만 같으면 `"이등변삼각형"`
- 나머지는 `"일반삼각형"`

여러 경우는 `if ... then ... else if ... then ... else ...`로 나눈다.

```lean
def triangle (a b c : Nat) : String :=
  sorry

#eval triangle 1 2 3     -- 기대값: "없음"
#eval triangle 5 5 5     -- 기대값: "정삼각형"
#eval triangle 5 3 5     -- 기대값: "이등변삼각형"
#eval triangle 3 4 5     -- 기대값: "일반삼각형"
```

## 1차시. 재귀와 패턴 매칭

**학습목표**

- 함수를 값처럼 주고받는다.
- 자연수와 리스트가 어떻게 만들어지는지 이해한다.
- `for`나 `while` 대신 재귀로 반복을 표현한다.
- 재귀가 반드시 끝나야 하는 까닭을 설명한다.

### Lean 10
함수 `mystery`가 `mystery 3`을 계산하는 과정을 종이에 한 단계씩 적어 보아라.
그 뒤 `mystery 5`와 `mystery 100`을 예측하고 확인하여라. `mystery n`은 무엇을 계산하는 함수인가?

```lean
def mystery : Nat → Nat
  | 0 => 0
  | n + 1 => mystery n + 2

#eval mystery 5
#eval mystery 100
```

### Lean 11
`0`부터 `n`까지의 합을 돌려주는 함수 `sumTo`를 재귀로 완성하여라.

```lean
def sumTo : Nat → Nat
  | 0 => sorry
  | n + 1 => sorry

#eval sumTo 0       -- 기대값: 0
#eval sumTo 10      -- 기대값: 55
#eval sumTo 100     -- 기대값: 5050
```

### Lean 12
함수 `twice`는 함수 `f`를 두 번 적용한다. 아래 등식의 오른쪽에 들어갈 값을 예측하여라.
등호 오른쪽의 `sorry`에는 예측한 값을, 마지막 `sorry`에는 `rfl`을 써서 증명을 완성하여라.
예측이 틀리면 Lean이 증명을 거부한다.

```lean
def twice (f : Nat → Nat) (x : Nat) : Nat := f (f x)

example : twice (fun n => n * 2) 5 = sorry := sorry

example : twice (twice (fun n => n + 3)) 10 = sorry := sorry
```

### Lean 13
리스트의 길이를 돌려주는 함수 `len`을 완성하여라.
쓰지 않는 값은 이름 대신 `_`로 적을 수 있다.

```lean
def len : List Nat → Nat
  | [] => sorry
  | x :: xs => sorry

#eval len []               -- 기대값: 0
#eval len [80, 75, 55]     -- 기대값: 3
```

### Lean 14
시험 점수의 리스트가 있다. 모든 원소의 합을 돌려주는 함수 `total`을 완성하고,
이것과 `len`을 사용하여 평균의 정수 부분을 돌려주는 함수 `mean`을 완성하여라.

```lean
def total : List Nat → Nat
  | [] => sorry
  | x :: xs => sorry

def mean (xs : List Nat) : Nat :=
  sorry

#eval total [80, 75, 55, 70, 95]     -- 기대값: 375
#eval mean [80, 75, 55, 70, 95]      -- 기대값: 75
```

### Lean 15
다음 Python 함수는 짝수를 넣으면 그 절반을 돌려준다. 그런데 `half(7)`을 실행하면 어떻게 되는가?

    def half(n):
        return 0 if n == 0 else half(n - 2) + 1

같은 함수를 Lean으로 옮기면 처음부터 거부된다. 아래 네 줄의 `--`를 지워 오류 메시지를 읽고,
**빠뜨린 경우**(Missing cases)가 무엇인지 확인한 뒤 되돌려 놓아라.
메시지에 나오는 `Nat.zero`는 0, `Nat.succ n`은 `n + 1`이라는 뜻이다.
그 뒤 홀수에서는 나머지를 버리는 함수 `half`를 완성하여라. `/`는 사용하지 않는다.

```lean
-- def badHalf : Nat → Nat
--   | 0 => 0
--   | n + 2 => badHalf n + 1
-- #eval badHalf 6

def half : Nat → Nat
  | 0 => sorry
  | 1 => sorry
  | n + 2 => sorry

#eval half 10     -- 기대값: 5
#eval half 7      -- 기대값: 3
```

### Lean 16
리스트에 들어 있는 짝수의 개수를 돌려주는 함수 `countEven`을 완성하여라.
재귀 안에서 `if`를 사용하여라.

```lean
def countEven : List Nat → Nat
  | [] => sorry
  | x :: xs => sorry

#eval countEven [1, 2, 3, 4, 6]     -- 기대값: 3
#eval countEven [1, 3, 5]           -- 기대값: 0
```

### Lean 17
두 리스트를 이어 붙이는 함수 `append`를 완성하여라. `++`는 사용하지 않는다.
두 리스트 중 어느 쪽을 나누어야 하는지 먼저 생각하여라.

```lean
def append : List Nat → List Nat → List Nat
  | [], ys => sorry
  | x :: xs, ys => sorry

#eval append [1, 2] [3, 4, 5]     -- 기대값: [1, 2, 3, 4, 5]
#eval append [] [7]               -- 기대값: [7]
```

### Lean 18
리스트를 뒤집는 함수 `rev`를 완성하여라. 앞에서 만든 `append`를 사용하여라.
원소가 하나인 리스트는 `[x]`라고 쓴다.

```lean
def rev : List Nat → List Nat
  | [] => sorry
  | x :: xs => sorry

#eval rev [1, 2, 3, 4]     -- 기대값: [4, 3, 2, 1]
```

### Lean 19 (도전)
`noDivisor n k`는 `2` 이상 `k` 이하인 수 중에 `n`의 약수가 **없으면** `true`를 돌려준다.
이 함수를 완성하고, 이것을 사용하여 소수를 판별하는 함수 `isPrime`을 완성하여라.

마지막 줄은 Python 27의 `524287`을 확인한다. `724`까지만 확인해도 충분한 까닭을 설명하여라.

```lean
def noDivisor (n : Nat) : Nat → Bool
  | 0 => sorry
  | 1 => sorry
  | k + 2 => sorry

def isPrime (n : Nat) : Bool :=
  sorry

#eval isPrime 1                  -- 기대값: false
#eval isPrime 2                  -- 기대값: true
#eval isPrime 91                 -- 기대값: false
#eval isPrime 97                 -- 기대값: true
#eval noDivisor 524287 724       -- 기대값: true
```

## 2차시. 명제와 증명: 이면, 그리고, 또는

**학습목표**

- 증명을 "가정으로 목표를 만드는 일"로 이해한다.
- `→`, `∧`, `∨`가 들어간 명제를 기본 전술로 증명한다.
- 한국어로 쓴 문장을 Lean의 명제로 옮긴다.

### Lean 20
다음 정리를 증명하여라. `sorry`를 지우고 각 줄에 커서를 두어 목표가 어떻게 바뀌는지 설명하여라.

```lean
theorem lean_20 (P : Prop) : P → P := by
  sorry
```

### Lean 21
다음을 증명하여라. 쓰지 않는 가정이 있어도 괜찮다.

```lean
theorem lean_21 (P Q : Prop) : P → Q → P := by
  sorry
```

### Lean 22
"P이면 Q이고, Q이면 R이면, P이면 R이다." 이것을 삼단논법이라고 한다. 증명하여라.
한 함수의 결과를 다음 함수에 넣는 것과 어떤 점이 같은가? 1차시의 `twice`를 떠올려 보아라.

```lean
theorem lean_22 (P Q R : Prop) : (P → Q) → (Q → R) → (P → R) := by
  sorry
```

### Lean 23
`∧`의 순서를 바꾸어도 된다는 것을 증명하여라.

```lean
theorem lean_23 (P Q : Prop) : P ∧ Q → Q ∧ P := by
  sorry
```

### Lean 24
다음을 증명하여라. `h.right.left`처럼 이어서 쓸 수 있다.

```lean
theorem lean_24 (P Q R : Prop) : P ∧ (Q ∧ R) → (P ∧ Q) ∧ R := by
  sorry
```

### Lean 25
`∨`의 순서를 바꾸어도 된다는 것을 증명하여라.
`left`나 `right`를 먼저 쓰면 막힌다. 왜 그런가?

```lean
theorem lean_25 (P Q : Prop) : P ∨ Q → Q ∨ P := by
  sorry
```

### Lean 26
다음을 증명하여라. 왼쪽은 "P와 Q를 묶어서 받는 함수", 오른쪽은 "P와 Q를 차례로 받는 함수"로 볼 수 있다.

```lean
theorem lean_26 (P Q R : Prop) : (P ∧ Q → R) → (P → Q → R) := by
  sorry
```

### Lean 27
분배법칙을 증명하여라. 곱셈의 분배법칙 `p(q + r) = pq + pr`과 모양을 비교해 보아라.

```lean
theorem lean_27 (P Q R : Prop) : P ∧ (Q ∨ R) → (P ∧ Q) ∨ (P ∧ R) := by
  sorry
```

### Lean 28 (형식화)
다음 문장을 Lean의 명제로 옮겨라. 콜론 뒤의 `(sorry : Prop)`을 지우고 명제를 쓴다. 증명은 `sorry`로 두어도 된다.

> "P이면 Q이다"와 "P이면 R이다"가 모두 참이면, "P이면 Q이고 R이다"도 참이다.

```lean
theorem lean_28 (P Q R : Prop) : (sorry : Prop) := by
  sorry
```

### Lean 29 (도전)
다음을 증명하여라. 같은 가정 `h`를 두 번 사용해야 한다.

```lean
theorem lean_29 (P Q : Prop) : ((P ∨ (P → Q)) → Q) → Q := by
  sorry
```

## 3차시. 아니다, 동치, 모든, 존재한다

**학습목표**

- 부정 `¬P`를 "P이면 모순"으로 이해하고 증명한다.
- `↔`, `∀`, `∃`가 들어간 명제를 증명한다.
- "모든"과 "존재한다"가 섞인 문장을 순서에 맞게 형식화한다.

### Lean 30
"P이면, P가 아닌 것은 아니다"를 증명하여라. `¬¬P`는 `(P → False) → False`이다.

```lean
theorem lean_30 (P : Prop) : P → ¬¬P := by
  sorry
```

### Lean 31
어떤 명제와 그 부정이 동시에 참일 수 없음을 증명하여라.

```lean
theorem lean_31 (P : Prop) : ¬(P ∧ ¬P) := by
  sorry
```

### Lean 32
다음을 증명하여라. `P ∨ Q`에서 P가 아니면 Q일 수밖에 없다.

```lean
theorem lean_32 (P Q : Prop) : (P ∨ Q) → ¬P → Q := by
  sorry
```

### Lean 33
`∧`의 양쪽을 바꾼 명제가 서로 동치임을 증명하여라. 두 방향을 모두 보여야 한다.

```lean
theorem lean_33 (P Q : Prop) : P ∧ Q ↔ Q ∧ P := by
  sorry
```

### Lean 34
"모든 x가 p와 q를 만족하면, 모든 x가 p를 만족한다"를 증명하여라.

```lean
theorem lean_34 (p q : Nat → Prop) : (∀ x, p x ∧ q x) → ∀ x, p x := by
  sorry
```

### Lean 35
다음 두 명제를 증명하여라. 알맞은 수를 찾는 것이 증명의 핵심이다.

```lean
theorem lean_35a : ∃ n : Nat, n * n = 144 := by
  sorry

theorem lean_35b : ∃ a b : Nat, a * a + b * b = 13 * 13 ∧ a = 5 := by
  sorry
```

### Lean 36
드모르간의 법칙을 증명하여라.

```lean
theorem lean_36 (P Q : Prop) : ¬(P ∨ Q) ↔ ¬P ∧ ¬Q := by
  sorry
```

### Lean 37 (형식화)
다음 문장을 Lean의 명제로 옮겨라. 증명은 `sorry`로 두어도 된다.

> 모든 자연수에 대하여, 그보다 큰 자연수가 존재한다.

```lean
theorem lean_37 : (sorry : Prop) := by
  sorry
```

### Lean 38 (형식화)
다음 문장을 Lean의 명제로 옮겨라. 증명은 `sorry`로 두어도 된다.
"가장 큰 자연수"가 무슨 뜻인지 먼저 `∀`를 써서 풀어 보아라.

> 가장 큰 자연수는 존재하지 않는다.

```lean
theorem lean_38 : (sorry : Prop) := by
  sorry
```

### Lean 39 (도전)
"모든 x가 p를 만족하는 것은 아니다"에서 "p를 만족하지 않는 x가 존재한다"를 이끌어 내어라.
`by_cases`를 두 번 사용한다. 처음에는 목표 자체가 참인지 거짓인지로 나누어 보아라.

```lean
theorem lean_39 (p : Nat → Prop) : ¬(∀ x, p x) → ∃ x, ¬p x := by
  sorry
```

## 4차시. 등식과 수학적 귀납법

**학습목표**

- `rfl`과 `rw`로 등식을 증명한다.
- `induction`으로 모든 자연수, 모든 리스트에 대한 성질을 증명한다.
- 1차시에 만든 함수가 올바르다는 것을 증명한다.
- 귀납법의 계산을 자동 전술 `omega`와 `simp`에게 맡긴다.

### 준비 코드

```lean
def double : Nat → Nat
  | 0 => 0
  | n + 1 => double n + 2

def sumTo : Nat → Nat
  | 0 => 0
  | n + 1 => sumTo n + (n + 1)

def len : List Nat → Nat
  | [] => 0
  | _ :: xs => len xs + 1

def append : List Nat → List Nat → List Nat
  | [], ys => ys
  | x :: xs, ys => x :: append xs ys

def rev : List Nat → List Nat
  | [] => []
  | x :: xs => append (rev xs) [x]
```

### Lean 40
다음 두 정리는 모두 `rfl`로 증명된다. 확인하여라.
그런데 `0 + n = n`은 `rfl`로 증명되지 않는다. 직접 시도해 보고, 그 까닭을 생각하여 보아라.
(덧셈은 1차시의 `addTo`처럼 **오른쪽** 수에 대한 재귀로 정의되어 있다.)

```lean
theorem lean_40a : sumTo 4 = 10 := by
  sorry

theorem lean_40b (n : Nat) : n + 0 = n := by
  sorry
```

### Lean 41
`rw`를 사용하여 증명하여라.

```lean
theorem lean_41 (a b c : Nat) (h : a = b) : a * c + a = b * c + b := by
  sorry
```

### Lean 42
두 등식을 차례로 사용하여 증명하여라. 한 번은 `←`가 필요할 수도 있다.

```lean
theorem lean_42 (a b c : Nat) (h1 : a = b) (h2 : c = b) : a = c := by
  sorry
```

### Lean 43
`Nat.add_comm`과 `Nat.add_assoc`을 사용하여 증명하여라.
한 단계씩 바꾸면서 목표가 어떻게 변하는지 확인하여라.

```lean
theorem lean_43 (a b c : Nat) : a + b + c = c + b + a := by
  sorry
```

### Lean 44
첫 번째 귀납법이다. `Nat.zero_add`를 쓰지 않고 증명하여라.
`succ`의 경우 목표는 `0 + (n + 1) = n + 1`이다. `← Nat.add_assoc`으로 괄호를 옮긴 뒤 귀납 가정을 사용하여라.

```lean
theorem lean_44 (n : Nat) : 0 + n = n := by
  induction n with
  | zero =>
    sorry
  | succ n ih =>
    sorry
```

### Lean 45
함수 `double`이 정말로 두 배를 계산한다는 것을 두 가지 방법으로 증명하여라.

- `lean_45a`: `double`의 정의, 귀납 가정, `Nat.mul_add`를 `rw`에 사용한다.
- `lean_45b`: `rw [double]` 다음의 계산을 `omega`에게 맡긴다.

그다음 `lean_45b`에서 `induction`을 쓰지 않고 `omega`만 써 보아라. 왜 실패하는가?
`Lean4.lean`에는 `import`가 없다. 이 사실에서 `omega`에 대하여 무엇을 알 수 있는가?

```lean
theorem lean_45a (n : Nat) : double n = 2 * n := by
  sorry

theorem lean_45b (n : Nat) : double n = 2 * n := by
  sorry
```

### Lean 46
리스트 뒤에 빈 리스트를 붙여도 변하지 않음을 증명하여라.
`append`가 첫 번째 리스트에 대한 재귀이므로, 귀납법도 `xs`에 대하여 사용한다.

```lean
theorem lean_46 (xs : List Nat) : append xs [] = xs := by
  sorry
```

### Lean 47
세 리스트를 이어 붙일 때 괄호의 위치는 상관없음을 증명하여라.
세 리스트 중 어느 것에 대하여 귀납법을 써야 하는가?

```lean
theorem lean_47 (xs ys zs : List Nat) :
    append (append xs ys) zs = append xs (append ys zs) := by
  sorry
```

### Lean 48 (형식화)
다음 문장을 함수 `sumTo`를 사용하여 Lean의 명제로 옮겨라. 증명은 `sorry`로 두어도 된다.
자연수의 나눗셈은 몫만 남기므로, 분수를 쓰지 않는 형태로 바꾸어 표현하는 것이 좋다.

> 모든 자연수 $n$에 대하여 $0 + 1 + 2 + \cdots + n = \dfrac{n(n+1)}{2}$이다.

```lean
theorem lean_48 : (sorry : Prop) := by
  sorry
```

### Lean 49 (도전)
이어 붙인 리스트를 뒤집으면, 각각 뒤집어 **순서를 바꾸어** 이어 붙인 것과 같음을 증명하여라.
앞에서 증명한 `lean_46`과 `lean_47`을 `rw`나 `simp`에 사용할 수 있다.

```lean
theorem lean_49 (xs ys : List Nat) :
    rev (append xs ys) = append (rev ys) (rev xs) := by
  sorry
```

## 5차시. Mathlib과 자동 전술

**학습목표**

- 수학 라이브러리 Mathlib을 불러온다는 것이 어떤 의미인지 설명한다.
- 목표의 모양을 보고 알맞은 자동 전술을 고른다.
- 문장을 형식화하고 증명까지 완성한다.

### Lean 50
`import Mathlib`은 무엇을 가져오는가? 웹 에디터를 새 탭에서 하나 더 열고, 아래 다섯 줄을
`import Mathlib` **없이** 붙여 넣는다. 어느 줄에서 오류가 날지 먼저 예측한 뒤 확인하여라.

1. 다섯 줄을 "Lean에 원래 있는 것"과 "Mathlib이 가져온 것"으로 나누어라.
2. Mathlib이 가져온 것은 각각 정의, 정리, 전술 중 무엇인가?
3. Python의 `import math`와 비슷한 점과 다른 점을 하나씩 써라.

```lean
#check Nat.add_comm
#check Nat.Prime
#check ℝ
example (n : Nat) (h : n % 6 = 4) : n % 2 = 0 := by omega
example (a b : Nat) : (a + b) * (a + b) = a * a + 2 * a * b + b * b := by ring

-- 1.
-- 2.
-- 3.
```

### Lean 51
남이 만든 것을 믿어도 되는가? `lean_51a`는 Lean 43에서 `rw`로 한 단계씩 증명한 명제이다.
이번에는 `ring`에게 맡겨라. `lean_51b`는 Mathlib의 정리 `Nat.exists_infinite_primes`를 인용하여 증명하여라.
(이 정리는 9차시에 직접 증명한다.)

1. `sorry`를 채우기 전과 후에 `#print axioms`의 결과가 어떻게 달라지는가?
2. `#print lean_51a`를 실행하여라. `ring`이 한 일은 무엇인가?
3. 마지막 줄의 주석을 지워 보아라. `ring`은 거짓인 등식도 증명해 주는가?
4. Mathlib과 자동 전술을 써도 증명을 믿을 수 있는 이유를 한두 문장으로 써라.
   그래도 사람이 확인해야 하는 것은 무엇인가?

```lean
theorem lean_51a (a b c : ℕ) : a + b + c = c + b + a := by
  sorry

theorem lean_51b (n : ℕ) : ∃ p, n ≤ p ∧ Nat.Prime p := by
  sorry

#print axioms lean_51a
#print axioms lean_51b
-- example (a b c : ℕ) : a + b + c = c + b := by ring

-- 1.
-- 2.
-- 3.
-- 4.
```

### Lean 52
다음 세 명제에 `norm_num`, `ring`, `omega` 중 어떤 전술을 써야 하는지 예측한 뒤 증명하여라.
다른 전술을 쓰면 어떤 메시지가 나오는지도 살펴보아라.

```lean
theorem lean_52a : (2 : ℝ) / 3 - 1 / 6 = 1 / 2 := by
  sorry

theorem lean_52b (a b : ℝ) : (a - b) * (a ^ 2 + a * b + b ^ 2) = a ^ 3 - b ^ 3 := by
  sorry

theorem lean_52c (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := by
  sorry
```

### Lean 53
연립방정식의 해를 증명하여라. 목표가 `∧`이므로 먼저 둘로 나눈다.

```lean
theorem lean_53 (x y : ℝ) (h1 : 2 * x + y = 7) (h2 : x - y = -1) : x = 2 ∧ y = 3 := by
  sorry
```

### Lean 54
다음 부등식을 증명하여라. 종이에서는 두 가정을 어떻게 더하면 되는지도 적어라.

```lean
theorem lean_54 (x y : ℝ) (h1 : x < y) (h2 : y ≤ 3) : 2 * x + y < 9 := by
  sorry
```

### Lean 55
Python 27과 Lean 19에서는 `524287`이 소수인지 **계산**하였다. 이번에는 소수임을 **증명**하여라.

```lean
theorem lean_55 : Nat.Prime 524287 ∧ (2 : ℕ) ^ 19 - 1 = 524287 := by
  sorry
```

### Lean 56
4차시에는 리스트의 성질을 귀납법으로 증명하였다. Lean에 들어 있는 리스트로 다음을 증명하여라.
`simp` 대신 `simp?`를 쓰면 어떤 정리를 사용했는지 알려 준다. 4차시에 직접 증명한 것이 있는지 찾아보아라.

```lean
theorem lean_56 (xs ys : List ℕ) : (xs ++ ys).reverse.length = ys.length + xs.length := by
  sorry
```

### Lean 57
다음 부등식을 증명하여라. 우변에서 좌변을 뺀 식을 제곱의 합으로 나타내면 힌트를 찾을 수 있다.

```lean
theorem lean_57 (a b c : ℝ) : a * b + b * c + c * a ≤ a ^ 2 + b ^ 2 + c ^ 2 := by
  sorry
```

### Lean 58 (형식화)
다음 문장을 Lean의 명제로 옮기고 **증명까지** 완성하여라. `have`로 두 수를 먼저 구하면 편하다.

> 합이 10이고 차가 4인 두 실수의 곱은 21이다.

```lean
theorem lean_58 : (sorry : Prop) := by
  sorry
```

### Lean 59 (도전)
Lean 57에서 등호가 성립하면 세 수가 모두 같음을 증명하여라.
먼저 `have h1 : (a - b) ^ 2 = 0`을 증명해 보아라.
`pow_eq_zero_iff`를 사용하는 `have h2 : a - b = 0 := by simpa using h1`이 도움이 된다.

```lean
theorem lean_59 (a b c : ℝ) (h : a ^ 2 + b ^ 2 + c ^ 2 = a * b + b * c + c * a) :
    a = b ∧ b = c := by
  sorry
```

## 6차시. 정수론: 짝수, 약수, 소수

**학습목표**

- 짝수, 홀수, 약수의 정의가 모두 `∃`라는 것을 이해하고 이용한다.
- `obtain`으로 꺼내고 `use`로 제시하는 증명의 틀을 익힌다.
- Mathlib에서 필요한 정리를 찾는다.

### Lean 60
결과를 예측한 뒤 실행하여 확인하여라. 마지막 줄은 Python 26의 소인수분해이다.

```lean
#eval Nat.gcd 84 36
#eval Nat.lcm 4 6
#eval decide (7 ∣ 91)
#eval Nat.primeFactorsList 360
#eval Nat.primeFactorsList 239578885
```

### Lean 61
`use`를 사용하여 세 명제를 증명하여라.

```lean
theorem lean_61a : Even 2026 := by
  sorry

theorem lean_61b : Odd 2027 := by
  sorry

theorem lean_61c : 13 ∣ 2028 := by
  sorry
```

### Lean 62
두 짝수의 합은 짝수임을 증명하여라.

```lean
theorem lean_62 (m n : ℕ) (hm : Even m) (hn : Even n) : Even (m + n) := by
  sorry
```

### Lean 63
다음을 증명하여라. 정의에서 약수를 뜻하는 수를 꺼낸 뒤, 무엇을 `use`해야 하는지 종이에 먼저 적어라.

```lean
theorem lean_63 (a b c : ℕ) (h : a ∣ b) : a ∣ b * c := by
  sorry
```

### Lean 64
약수 관계를 이어 갈 수 있음을 증명하여라.

```lean
theorem lean_64 (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  sorry
```

### Lean 65
홀수의 제곱은 홀수임을 증명하여라.

```lean
theorem lean_65 (n : ℕ) (h : Odd n) : Odd (n ^ 2) := by
  sorry
```

### Lean 66
이웃한 두 자연수의 곱은 항상 짝수임을 증명하여라. `n`이 짝수인 경우와 홀수인 경우로 나눈다.

```lean
theorem lean_66 (n : ℕ) : Even (n * (n + 1)) := by
  sorry
```

### Lean 67
다음은 Mathlib에 이미 있는 정리이다. `exact?`로 찾아서 증명을 완성하고, 찾은 정리의 이름을 해석하여라.
마지막에는 `exact?`를 지우고 찾은 정리로 바꾸어 적어라.

```lean
theorem lean_67a (p : ℕ) (hp : Nat.Prime p) (h : p ≠ 2) : Odd p := by
  sorry

theorem lean_67b (d a b : ℕ) (h1 : d ∣ a) (h2 : d ∣ b) : d ∣ Nat.gcd a b := by
  sorry
```

### Lean 68 (형식화)
다음 문장을 Lean의 명제로 옮기고 **증명까지** 완성하여라.
`by_contra`로 시작하면 좋다. `Nat.not_even_iff_odd : ¬Even n ↔ Odd n`과 Lean 65를 사용할 수 있다.

> 자연수의 제곱이 짝수이면 그 수도 짝수이다.

```lean
theorem lean_68 : (sorry : Prop) := by
  sorry
```

### Lean 69 (도전)
모든 자연수 `n`에 대하여 `n³ + 2n`은 3의 배수임을 귀납법으로 증명하여라.
`(n+1)³ + 2(n+1)`에서 `n³ + 2n`을 빼면 무엇이 남는지 먼저 계산하여라.

```lean
theorem lean_69 (n : ℕ) : 3 ∣ n ^ 3 + 2 * n := by
  sorry
```

## 7차시. 집합과 함수

**학습목표**

- 집합의 포함과 연산을 2-3차시의 논리로 바꾸어 증명한다.
- 단사, 전사의 정의를 읽고 구체적인 함수에 대하여 증명한다.
- 집합과 함수에 대한 문장을 형식화한다.

### 준비 코드

```lean
open Function

variable {α β γ : Type}
```

### Lean 70
다음 두 명제를 증명하여라. `show`로 집합의 원소라는 말을 조건으로 바꾸어 보아라.
`∉`는 `¬(... ∈ ...)`이다.

```lean
theorem lean_70a : 15 ∈ {n : ℕ | n % 5 = 0} := by
  sorry

theorem lean_70b : 7 ∉ {n : ℕ | n % 5 = 0} := by
  sorry
```

### Lean 71
교집합은 원래 집합의 부분집합임을 증명하여라.

```lean
theorem lean_71 (A B : Set α) : A ∩ B ⊆ A := by
  sorry
```

### Lean 72
포함 관계를 이어 갈 수 있음을 증명하여라. 2차시의 삼단논법과 비교하여라.

```lean
theorem lean_72 (A B C : Set α) (h1 : A ⊆ B) (h2 : B ⊆ C) : A ⊆ C := by
  sorry
```

### Lean 73
교집합의 순서를 바꾸어도 같은 집합임을 증명하여라. Lean 33을 떠올려 보아라.

```lean
theorem lean_73 (A B : Set α) : A ∩ B = B ∩ A := by
  sorry
```

### Lean 74
일차함수 `2x + 1`이 단사임을 증명하여라.

```lean
theorem lean_74 : Injective (fun x : ℝ => 2 * x + 1) := by
  sorry
```

### Lean 75
같은 함수가 전사임을 증명하여라. 방정식 `2x + 1 = b`를 먼저 종이에 풀어 보아라.
정의역이 `ℕ`이라면 이 함수는 전사인가?

```lean
theorem lean_75 : Surjective (fun x : ℝ => 2 * x + 1) := by
  sorry
```

### Lean 76
단사함수의 합성은 단사임을 증명하여라. 목표가 `a = b`일 때 `apply hf`를 쓰면 어떻게 되는지 관찰하여라.

```lean
theorem lean_76 (f : α → β) (g : β → γ) (hf : Injective f) (hg : Injective g) :
    Injective (g ∘ f) := by
  sorry
```

### Lean 77
집합의 분배법칙을 증명하여라. Lean 27의 증명을 한 방향에 다시 사용할 수 있다.

```lean
theorem lean_77 (A B C : Set α) : A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  sorry
```

### Lean 78 (형식화)
다음 문장을 Lean의 명제로 옮기고 **증명까지** 완성하여라. 합성은 `g ∘ f`로 쓴다.

> 두 함수 $f : \alpha \to \beta$, $g : \beta \to \gamma$에 대하여, $g \circ f$가 전사이면 $g$도 전사이다.

```lean
theorem lean_78 (f : α → β) (g : β → γ) : (sorry : Prop) := by
  sorry
```

### Lean 79 (도전)
`f`가 단사이면, `A`의 상의 역상은 다시 `A`가 됨을 증명하여라.
단사라는 가정은 두 방향 중 어디에 필요한가?

```lean
theorem lean_79 (f : α → β) (hf : Injective f) (A : Set α) : f ⁻¹' (f '' A) = A := by
  sorry
```

## 8차시. 합의 공식과 귀납법

**학습목표**

- `∑` 기호로 유한합을 쓰고 계산한다.
- 합의 공식을 귀납법으로 증명하는 틀을 익힌다.
- 자연수의 나눗셈을 피하는 방법과 실수로 옮기는 방법을 안다.

### 준비 코드

```lean
open Finset
```

### Lean 80
결과를 예측한 뒤 실행하여 확인하여라. 각각 Python의 `sum(...)`으로도 써 보아라.

```lean
#eval ∑ i ∈ range 4, i ^ 2
#eval ∑ i ∈ range 10, (2 * i + 1)
#eval ∏ i ∈ range 5, (i + 1)
#eval ∑ i ∈ range 0, (i + 100)
```

### Lean 81
같은 수를 `n`번 더하면 곱셈이 됨을 귀납법으로 증명하여라.
더하는 값이 `i`와 상관없으므로 이름을 `_i`로 적었다.

```lean
theorem lean_81 (n : ℕ) : ∑ _i ∈ range n, 3 = 3 * n := by
  sorry
```

### Lean 82
4차시에 형식화한 합의 공식을 증명하여라. (Lean 48과 비교하여 보아라.)
`rw [sum_range_succ, mul_add, ih]`가 필요하다.

```lean
theorem lean_82 (n : ℕ) : 2 * ∑ i ∈ range (n + 1), i = n * (n + 1) := by
  sorry
```

### Lean 83
2의 거듭제곱의 합에 대한 공식을 증명하여라. 뺄셈을 피하려고 1을 왼쪽에 더해 두었다.
`rw`가 잘 되지 않으면 `rw [sum_range_succ, pow_succ]` 다음에 `omega`를 써 보아라.

```lean
theorem lean_83 (n : ℕ) : (∑ i ∈ range n, 2 ^ i) + 1 = 2 ^ n := by
  sorry
```

### Lean 84
이번에는 실수에서 합의 공식을 증명하여라. 나눗셈을 그대로 쓸 수 있다. `push_cast`를 사용하여라.

```lean
theorem lean_84 (n : ℕ) : ∑ i ∈ range (n + 1), (i : ℝ) = n * (n + 1) / 2 := by
  sorry
```

### Lean 85
모든 자연수 `n`에 대하여 `n < 2^n`임을 귀납법으로 증명하여라.

```lean
theorem lean_85 (n : ℕ) : n < 2 ^ n := by
  sorry
```

### Lean 86
제곱의 합의 공식을 증명하여라.

```lean
theorem lean_86 (n : ℕ) :
    6 * ∑ i ∈ range (n + 1), i ^ 2 = n * (n + 1) * (2 * n + 1) := by
  sorry
```

### Lean 87
1이 아닌 실수 `r`에 대하여 등비수열의 합의 공식을 증명하여라.
`have h2 : r - 1 ≠ 0 := sub_ne_zero.mpr h`를 먼저 세우고, 분모를 없애는 전술 `field_simp`를 사용하여라.

```lean
theorem lean_87 (r : ℝ) (h : r ≠ 1) (n : ℕ) :
    ∑ i ∈ range n, r ^ i = (r ^ n - 1) / (r - 1) := by
  sorry
```

### Lean 88 (형식화)
다음 문장을 Lean의 명제로 옮기고 **증명까지** 완성하여라. 분수가 없는 형태로 바꾸는 것이 좋다.

> 모든 자연수 $n$에 대하여
> $1 \cdot 2 + 2 \cdot 3 + \cdots + n(n+1) = \dfrac{n(n+1)(n+2)}{3}$이다.

```lean
theorem lean_88 : (sorry : Prop) := by
  sorry
```

### Lean 89 (도전)
세제곱의 합은 합의 제곱과 같음을 증명하여라.

$1^3 + 2^3 + \cdots + n^3 = (1 + 2 + \cdots + n)^2$

오른쪽의 합에도 `sum_range_succ`를 쓰면 `(S + (n+1))²`이 된다.
이것을 전개한 뒤 `lean_82`를 사용할 방법을 찾아보아라.

```lean
theorem lean_89 (n : ℕ) :
    ∑ i ∈ range (n + 1), i ^ 3 = (∑ i ∈ range (n + 1), i) ^ 2 := by
  sorry
```

## 9차시. 종합: 소수의 무한성과 √2의 무리성

**학습목표**

- 2000년이 넘은 두 정리를 처음부터 끝까지 형식화한다.
- 큰 증명을 작은 보조정리로 나누고, 다시 조립한다.

### 준비 코드

```lean
open Nat

theorem even_of_even_sq (n : ℕ) (h : Even (n ^ 2)) : Even n := by
  rw [Nat.even_pow] at h
  exact h.left
```

### Lean 90
팩토리얼은 항상 0보다 큼을 귀납법으로 증명하여라.
`Nat.factorial_succ n`은 `(n + 1) ! = (n + 1) * n !`이다. 곱이 0보다 큼은 `positivity`로 증명한다.

```lean
theorem lean_90 (n : ℕ) : 0 < n ! := by
  sorry
```

### Lean 91
`1` 이상 `n` 이하인 자연수는 `n!`의 약수이다. Mathlib에 있는 정리를 `exact?`로 찾아라.

```lean
theorem lean_91 (k n : ℕ) (h1 : 0 < k) (h2 : k ≤ n) : k ∣ n ! := by
  sorry
```

### Lean 92
이웃한 두 자연수를 모두 나누는 수는 1뿐임을 증명하여라.
`(Nat.dvd_add_right h1).mp h2`가 무엇의 증명인지 `have`로 확인하고, `Nat.dvd_one`을 사용하여라.

```lean
theorem lean_92 (d m : ℕ) (h1 : d ∣ m) (h2 : d ∣ m + 1) : d = 1 := by
  sorry
```

### Lean 93
`n! + 1`은 소수인 약수를 가짐을 증명하여라.
`Nat.exists_prime_and_dvd : m ≠ 1 → ∃ p, Nat.Prime p ∧ p ∣ m`과 `lean_90`을 사용하여라.

```lean
theorem lean_93 (n : ℕ) : ∃ p, Nat.Prime p ∧ p ∣ n ! + 1 := by
  sorry
```

### Lean 94
`n! + 1`을 나누는 소수는 `n`보다 큼을 증명하여라. `by_contra`로 시작하고 `lean_91`과 `lean_92`를 사용하여라.
`hp.pos`는 `0 < p`, `hp.ne_one`은 `p ≠ 1`의 증명이다.

```lean
theorem lean_94 (n p : ℕ) (hp : Nat.Prime p) (h : p ∣ n ! + 1) : n < p := by
  sorry
```

### Lean 95 (형식화)
다음 문장을 Lean의 명제로 옮기고 **증명까지** 완성하여라. "무한히 많다"를 어떻게 표현할지 먼저 정하여라.

> 소수는 무한히 많다.

```lean
theorem lean_95 : (sorry : Prop) := by
  sorry
```

### Lean 96
`a² = 2b²`이면 `a`가 짝수임을 증명하여라. 준비된 정리 `even_of_even_sq`를 사용하여라.

```lean
theorem lean_96 (a b : ℕ) (h : a ^ 2 = 2 * b ^ 2) : Even a := by
  sorry
```

### Lean 97
같은 가정에서 `b`도 짝수임을 증명하여라. `lean_96`으로 `a = k + k`인 `k`를 꺼내어 대입하여라.

```lean
theorem lean_97 (a b : ℕ) (h : a ^ 2 = 2 * b ^ 2) : Even b := by
  sorry
```

### Lean 98
서로소인 두 자연수는 `a² = 2b²`을 만족할 수 없음을 증명하여라.
`Even a`에서 `2 ∣ a`를 얻는 정리는 `Even.two_dvd`이다. `h.two_dvd`처럼 쓴다.
두 수를 모두 나누는 수는 최대공약수도 나눈다. (Lean 67)

```lean
theorem lean_98 (a b : ℕ) (hab : Nat.Coprime a b) : a ^ 2 ≠ 2 * b ^ 2 := by
  sorry
```

### Lean 99 (도전)
제곱하여 2가 되는 유리수는 없음을 증명하여라. 이것으로 √2가 무리수임을 증명한 것이다.

유리수 `q`의 분자는 `q.num`(정수), 분모는 `q.den`(자연수)이고, `q.reduced`는 둘이 서로소라는 증명이다.
분자가 음수일 수 있으므로 절댓값 `q.num.natAbs`에 `lean_98`을 적용한다.
처음 두 줄이 주어져 있다. 남은 목표를 완성하여라.

```lean
theorem lean_99 (q : ℚ) : q ^ 2 ≠ 2 := by
  intro hq
  apply lean_98 q.num.natAbs q.den q.reduced
  sorry
```

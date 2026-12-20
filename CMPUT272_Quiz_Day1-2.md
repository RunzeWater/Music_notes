# CMPUT272 Day 1 Quiz

Logic · Arguments · Circuits & Bases · Quantifiers · Proofs · QRT · Induction。

答题方法:先把所有题做完,最后对照文末的 Answers & explanations。

## Q1 · Conditionals

“p only if q” 的逻辑形式是?

- **A.** `q → p`
- **B.** `p → q`
- **C.** `p ↔ q`
- **D.** `~p → ~q`

## Q2 · Conditionals

“If it rains, then the game is cancelled.” 的 **contrapositive** 是?

- **A.** If the game is cancelled, then it rains.
- **B.** If it does not rain, then the game is not cancelled.
- **C.** If the game is not cancelled, then it does not rain.
- **D.** It rains and the game is not cancelled.

## Q3 · Laws

`~(p → q)` 等价于?

- **A.** `~p → ~q`
- **B.** `~p ∧ q`
- **C.** `p ∧ ~q`
- **D.** `~p ∨ q`

## Q4 · Conditionals

下面哪一个和 `p → q` 等价?

- **A.** `q → p`
- **B.** `~p → ~q`
- **C.** `~q → ~p`
- **D.** `p ∧ q`

## Q5 · review2026

要说明下面的论证 **invalid**,哪组赋值可以作反例?

```text
a → b
b → c
∴ a ∨ b
```

- **A.** a = T, b = T, c = T
- **B.** a = F, b = F, c = F
- **C.** a = T, b = F, c = F
- **D.** a = F, b = T, c = F

## Q6 · review2026

review 的 formal proof 里,由 `(2) p → s` 和 `(3) ~s` 得到 `~p`,用的是哪条 rule?

- **A.** Modus ponens
- **B.** Modus tollens
- **C.** Elimination
- **D.** Specialization

## Q7 · review2026

在同一题中,由 `(5) t ∨ p` 和 `~p` 得到 `t`,用的是?

- **A.** Generalization
- **B.** Division into cases
- **C.** Elimination
- **D.** Conjunction

## Q8 · Fallacies

下面哪个论证形式是 **converse error**?

- **A.** `p → q, p ∴ q`
- **B.** `p → q, ~q ∴ ~p`
- **C.** `p → q, q ∴ p`
- **D.** `p → q, ~p ∴ ~q`

## Q9 · Validity

论证 `p → q ∨ ~r`,`q → p ∧ r`,∴ `p → r`(Sept 8 例题)。哪一行说明它 invalid?

- **A.** p=T, q=T, r=T
- **B.** p=T, q=F, r=F
- **C.** p=F, q=F, r=F
- **D.** 这个论证是 valid 的

## Q10 · Hypothetical reasoning

要证明一个结论是 `q → p` 的论证 valid,hypothetical reasoning 让你怎么做?

- **A.** 把 \~p 加入 premises,推出 \~q
- **B.** 把 q 加入 premises,然后推出 p
- **C.** 把 p 加入 premises,推出 q
- **D.** 必须画完整 truth table

## Q11 · Circuits

一个电路的 I/O table 只在 (p, q) = (1, 0) 和 (0, 1) 两行输出 1。按 sum-of-products 方法,它的公式是?

- **A.** `(p ∧ q) ∨ (~p ∧ ~q)`
- **B.** `(p ∧ ~q) ∨ (~p ∧ q)`
- **C.** `(p ∨ q) ∧ (p ∧ q)`
- **D.** `~p ∧ ~q`

## Q12 · Bases

`175₁₀` 的 hexadecimal 是?

- **A.** `AF₁₆`
- **B.** `FA₁₆`
- **C.** `B7₁₆`
- **D.** `10F₁₆`

## Q13 · Two's complement

`−20` 的 8-bit two's complement 是?

- **A.** `10010100`
- **B.** `11101011`
- **C.** `11101100`
- **D.** `00010100`

## Q14 · Quantifiers

“`∀x ∈ ℝ, ∃y ∈ ℝ, xy = 1`” 的否定是?

- **A.** `∀x ∈ ℝ, ∃y ∈ ℝ, xy ≠ 1`
- **B.** `∃x ∈ ℝ, ∀y ∈ ℝ, xy ≠ 1`
- **C.** `∃x ∈ ℝ, ∃y ∈ ℝ, xy ≠ 1`
- **D.** `∀y ∈ ℝ, ∃x ∈ ℝ, xy ≠ 1`

## Q15 · Quantifiers

Domain ℤ,`P(x, y): y > x`。`∀x ∃y P(x,y)` 和 `∃y ∀x P(x,y)` 的真值分别是?

- **A.** T, T
- **B.** T, F
- **C.** F, T
- **D.** F, F

## Q16 · Quantifiers

下面哪个**不是**对所有 P, Q 都成立的?

- **A.** `∀x (P(x) ∧ Q(x)) ≡ ∀x P(x) ∧ ∀x Q(x)`
- **B.** `∃x (P(x) ∨ Q(x)) ≡ ∃x P(x) ∨ ∃x Q(x)`
- **C.** `∃x P(x) ∧ ∃x Q(x) ⇒ ∃x (P(x) ∧ Q(x))`
- **D.** `∀x P(x) ∨ ∀x Q(x) ⇒ ∀x (P(x) ∨ Q(x))`

## Q17 · Quantifiers

“Every computer hacker is a teenager” 的否定是?

- **A.** `∀x (H(x) → ~T(x))`
- **B.** `∃x (H(x) → ~T(x))`
- **C.** `∃x (H(x) ∧ ~T(x))`
- **D.** `∀x (~H(x) ∧ T(x))`

## Q18 · Proofs

用 **contrapositive** 证明 “for all integers n, if n² is odd then n is odd”,第一句应该是?

- **A.** Suppose n² is odd.
- **B.** Suppose n is even.
- **C.** Suppose n² is odd and n is even.
- **D.** Suppose n is odd.

## Q19 · QRT

对 n = −17,d = 5 用 QRT,q 和 r 是?

- **A.** q = −3, r = −2
- **B.** q = −4, r = 3
- **C.** q = −3, r = 2
- **D.** q = −4, r = −3

## Q20 · Floor/ceiling

`⌊−3.2⌋ + ⌈−3.2⌉` = ?

- **A.** −6
- **B.** −7
- **C.** −8
- **D.** −6.4

## Q21 · Floor/ceiling

哪一个对所有实数 x、所有整数 m 都成立?

- **A.** `⌊x + m⌋ = ⌊x⌋ + m`
- **B.** `⌊2x⌋ = 2⌊x⌋`
- **C.** `⌈x⌉ = ⌊x⌋ + 1`
- **D.** `⌊x + y⌋ = ⌊x⌋ + ⌊y⌋`(y 任意实数)

## Q22 · QRT

用 QRT 证明 “square of any odd integer has the form 8m + 1” 时,最方便的分类是?

- **A.** n = 2q + 1(只有一种情况)
- **B.** n = 4q + 1 或 n = 4q + 3
- **C.** n = 3q, 3q + 1, 3q + 2
- **D.** n = 8q + 1

## Q23 · review2026

review 原题:证 `4 | 6·7ⁿ − 2·3ⁿ`。IH 是 `6·7ᵏ − 2·3ᵏ = 4m`。下面哪一步改写是对的?

- **A.** `6·7ᵏ⁺¹ − 2·3ᵏ⁺¹ = 7(6·7ᵏ − 2·3ᵏ) + 8·3ᵏ`
- **B.** `6·7ᵏ⁺¹ − 2·3ᵏ⁺¹ = 7(6·7ᵏ − 2·3ᵏ) − 8·3ᵏ`
- **C.** `6·7ᵏ⁺¹ − 2·3ᵏ⁺¹ = 3(6·7ᵏ − 2·3ᵏ) + 4·7ᵏ`
- **D.** `6·7ᵏ⁺¹ − 2·3ᵏ⁺¹ = 6·7ᵏ − 2·3ᵏ + 7 − 3`

## Q24 · Strong induction

数列 `a_k = a_{k−1} + 2a_{k−2} + a_{k−3}`(k ≥ 3)。用 strong induction 证明关于 aₙ 的结论,至少需要几个 base case?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

## Q25 · Induction

Instructor's practice sheet:只用 3¢ 和 8¢ 邮票,所有 ≥ k 分的邮资都能凑出,最小的 k 是?

- **A.** 11
- **B.** 13
- **C.** 14
- **D.** 15

## Q26 · Induction

“All horses are the same color” 的错误证明错在哪里?

- **A.** Base case n = 1 是错的
- **B.** Inductive step 在 k = 1 → k + 1 = 2 时两组马没有重叠
- **C.** 应该用 strong induction
- **D.** IH 假设了 P(k+1)

## Q27 · Extra 1

`∃x (P(x) → Q(x)), ∀x P(x) ∴ ∀x Q(x)` 是 valid 吗?

- **A.** Valid,用 universal modus ponens
- **B.** Valid,用 existential instantiation
- **C.** Invalid:domain {a, b},P(a)、P(b)、Q(a) 真,Q(b) 假
- **D.** Invalid:因为 ∀x P(x) 永远是假的

## Q28 · Extra 1

证明 `∀x (P(x) → Q(x)), ∃x P(x) ∴ ∃x Q(x)` 时,正确的步骤顺序是?

- **A.** 先 UI 得 P(a) → Q(a),再 EI 得 P(a)
- **B.** 先 EI 得 P(a),再 UI 得 P(a) → Q(a),MP 得 Q(a),最后 EG
- **C.** 直接 universal modus ponens 得 ∀x Q(x)
- **D.** 先 EG 再 UI

## Q29 · Extra 2

Domain = CS classes。“There are some useful CS classes that are not interesting” 的正确写法是?

- **A.** `∃x (U(x) → ~I(x))`
- **B.** `∀x (U(x) ∧ ~I(x))`
- **C.** `∃x (U(x) ∧ ~I(x))`
- **D.** `∀x (U(x) → ~I(x))`

## Q30 · Extra 2

`∃x [I(x) ∧ ∀y (H(x, y) → M(y, x))]` 的 negation 是?

- **A.** `∀x [~I(x) ∨ ∃y (H(x, y) ∧ ~M(y, x))]`
- **B.** `∀x [~I(x) ∧ ∃y (H(x, y) → ~M(y, x))]`
- **C.** `∃x [~I(x) ∨ ∀y (~H(x, y) ∧ M(y, x))]`
- **D.** `∀x [I(x) → ∀y (H(x, y) ∧ ~M(y, x))]`

## Q31 · Extra 4

“For all integers a, b, c, if a \| (b + c) then a \| b or a \| c.” 哪个是反例?

- **A.** a = 1, b = 2, c = 3
- **B.** a = 2, b = 3, c = 5
- **C.** a = 3, b = 3, c = 6
- **D.** a = 5, b = 10, c = 0

## Q32 · Extra 6

对哪些整数 n ≥ 0,`n² < 2ⁿ` 成立?

- **A.** 所有 n ≥ 0
- **B.** 只有 n ≥ 5
- **C.** n = 0, 1 和所有 n ≥ 5
- **D.** n ≥ 4

## Q33 · Extra 5

证明 `H₁ + … + Hₙ = (n + 1)Hₙ − n` 的 inductive step 里,最关键的代换是?

- **A.** `H_{k+1} = H_k + 1`
- **B.** `H_k = H_{k+1} − 1/(k+1)`
- **C.** `H_k = k`
- **D.** `H_{k+1} = (k + 1)H_k`

---

# Answers & explanations

**Answer key:** 1B 2C 3C 4C 5B 6B 7C 8C 9B 10B 11B 12A 13C 14B 15B 16C 17C 18B 19B 20B 21A 22B 23A 24C 25C 26B 27C 28B 29C 30A 31B 32C 33B

**Q1: B.** only if 后面是必要条件,放箭头右边:p only if q = `p → q`。“p if q” 才是 `q → p`。

**Q2: C.** Contrapositive of `p → q` 是 `~q → ~p`。A 是 converse,B 是 inverse,D 是否定 `p ∧ ~q`。

**Q3: C.** `p → q ≡ ~p ∨ q`,取否定用 De Morgan:`~(~p ∨ q) ≡ p ∧ ~q`。条件句的否定不是条件句。

**Q4: C.** 只有 contrapositive 等价。converse(A)和 inverse(B)互相等价,但都不等价于原命题。

**Q5: B.** 需要 premises 全 T、conclusion F。a = b = F 时 `a → b` 和 `b → c` 都是 T(前件为假),`a ∨ b` = F。这正是老师 review 的解法。C 中 `a → b` = F;D 中 `b → c` = F。

**Q6: B.** `p → q, ~q ∴ ~p` 是 modus tollens。接下来 `~p` 和 `(1) ~p → q ∧ r` 用 modus ponens 得到 `q ∧ r`。

**Q7: C.** Elimination:`p ∨ q, ~q ∴ p`。然后 t 和 r 用 conjunction 得 `t ∧ r`,再和 (4) 用 modus ponens 得 u。

**Q8: C.** Converse error:由结论推回前提。D 是 inverse error。A、B 是 valid 的 modus ponens / tollens。

**Q9: B.** p=T,q=F,r=F:`p → (q ∨ ~r)` = T → T = T;`q → (p ∧ r)` = F → … = T;结论 `p → r` = T → F = F。所有 premises T 而结论 F,所以 invalid。

**Q10: B.** Premises ∴ `q → p` valid ⇔ Premises + q ∴ p valid。结论是 `a → (b → c)` 时可以用两次。

**Q11: B.** 每个输出 1 的行做一个 AND 项(值为 0 的变量取 NOT),再全部 OR。结果就是 XOR,也等价于 `(p ∨ q) ∧ ~(p ∧ q)`,即 half-adder 的 sum。

**Q12: A.** 175 ÷ 16 = 10 余 15 → 高位 A(10),低位 F(15)。二进制 `1010 1111`,每 4 位一组正好是 A、F。

**Q13: C.** 20 = `00010100` → 取反 `11101011`(这是 B,只取反没加 1)→ 加 1 = `11101100`。检查:256 − 20 = 236 = `11101100₂`。

**Q14: B.** 逐层翻转量词,最后否定谓词。否定是真的(取 x = 0),所以原命题是假的。

**Q15: B.** 对每个 x 取 y = x + 1,所以第一个 T。第二个说有一个整数比所有整数都大(包括它自己),F。`∃y∀x ⇒ ∀x∃y`,反之不成立。

**Q16: C.** C 反例:domain ℤ,P: even,Q: odd。存在偶数、也存在奇数,但不存在又奇又偶的数。∃ 只对 ∨ 分配,∀ 只对 ∧ 分配。

**Q17: C.** `~∀x (H → T) ≡ ∃x ~(H → T) ≡ ∃x (H ∧ ~T)`:存在一个不是 teenager 的 hacker。B 的写法常见但错误,因为 → 不是 ∧。

**Q18: B.** Contrapositive:若 n 是偶数,则 n² 是偶数,所以从 “n is even” 开始。C 是 contradiction 的开头。

**Q19: B.** 要求 0 ≤ r < 5:−17 = 5·(−4) + 3。r 不能是负数,所以 A 不对。

**Q20: B.** ⌊−3.2⌋ = −4(向下取整,往更负的方向);⌈−3.2⌉ = −3。和为 −7。

**Q21: A.** 课上证过 A。B 反例 x = 0.5;C 反例 x 是整数时 ⌈x⌉ = ⌊x⌋;D 反例 x = y = 0.5。

**Q22: B.** Sept 29 课上用 d = 4 分两种:`(4q+1)² = 8(2q² + q) + 1`,`(4q+3)² = 8(2q² + 3q + 1) + 1`。用 2q + 1 也行,但要额外说明 q(q+1) 是偶数。

**Q23: A.** 展开:`7·6·7ᵏ − 14·3ᵏ + 8·3ᵏ = 42·7ᵏ − 6·3ᵏ` ✓。于是 = `7·4m + 8·3ᵏ = 4(7m + 2·3ᵏ)`。C 展开是 `18·7ᵏ + 4·7ᵏ − 6·3ᵏ = 22·7ᵏ − 6·3ᵏ`,不对。

**Q24: C.** Inductive step 往回用了 3 项(k−1, k−2, k−3),所以需要 a₀, a₁, a₂ 三个 base case。

**Q25: C.** 13 凑不出(13 − 8 = 5,13 不是 3 的倍数),14 = 8 + 3 + 3,15 = 3·5,16 = 8 + 8。有了连续三个(14, 15, 16),每次加一张 3¢ 就能往后推,所以 k = 14。

**Q26: B.** n = 2 时去掉第一匹和去掉最后一匹得到的两组没有共同的马,所以“颜色传递”不成立。Base case 和 inductive step 之间有 gap。

**Q27: C.** 第一个前提只要有一个 x(这里是 a)满足 P → Q 就成立,推不出所有 x 都满足 Q。C 的 domain 让两个前提为真、结论为假。

**Q28: B.** 先用 existential instantiation 选出满足 P 的那个 a,再对这个 a 用 universal instantiation。先 UI 取了任意 a,就不能保证 P(a) 成立。

**Q29: C.** ∃ 配 ∧,∀ 配 →。A 只要有一个不 useful 的 class 就为真,意思不对。

**Q30: A.** ∃ 变 ∀,∧ 变 ∨(De Morgan),∀y 变 ∃y,`~(H → M) ≡ H ∧ ~M`。

**Q31: B.** 2 \| 8,但 2 ∤ 3 且 2 ∤ 5,所以命题是 false。其他选项里 a 都整除 b 或 c,不是反例。

**Q32: C.** n = 0: 0 < 1 ✓;n = 1: 1 < 2 ✓;n = 2, 4 相等,n = 3 时 9 > 8;从 5 开始一直成立(用 induction,lemma:k ≥ 3 时 2k + 1 < k²)。官方答案漏了 n = 0。

**Q33: B.** 把 IH 里的 H\_k 换成 H\_{k+1} − 1/(k+1),得到 (k + 1)H\_{k+1} − 1 − k + H\_{k+1} = (k + 2)H\_{k+1} − (k + 1)。

---

# CMPUT272 Day 2 Quiz

Sets · Functions · Relations · Partial orders · Mod n。⭐ = review2026 原题。

答题方法:先把所有题做完,最后对照文末的 Answers & explanations。

## Q1 · review2026

B 是所有 binary strings,`s G t ⇔` s 中 0 的个数 > t 中 0 的个数。G 具有哪些性质?

- **A.** Reflexive 和 symmetric
- **B.** Antisymmetric 和 transitive,不 reflexive 也不 symmetric
- **C.** 只有 transitive
- **D.** Symmetric 和 transitive

## Q2 · review2026

为什么上一题的 G 是 antisymmetric?

- **A.** 因为 G 是 reflexive
- **B.** 因为 s G t 和 t G s 不可能同时成立,条件句的前件永远为假
- **C.** 因为每个字符串的 0 的个数都不同
- **D.** 因为 G 是 symmetric 的否定

## Q3 · Properties

A = {0, 1, 2, 3},R = {(0,0), (0,1), (0,3), (1,0), (1,1), (2,2), (3,0), (3,3)}。R 不满足哪个性质?

- **A.** Reflexive
- **B.** Symmetric
- **C.** Transitive
- **D.** 以上都满足

## Q4 · Properties

“R is **not** antisymmetric” 的正确写法是?

- **A.** `∃x, y, xRy ∧ yRx`
- **B.** `∃x, y, x ≠ y ∧ xRy ∧ yRx`
- **C.** `∀x, y, xRy → yRx`
- **D.** `∃x, y, xRy ∧ (y, x) ∉ R`

## Q5 · Properties

在 {1, 2, 3} 上,R = {(1, 1)}。下列哪个正确?

- **A.** R 是 reflexive
- **B.** R 是 symmetric、antisymmetric、transitive,但不是 reflexive
- **C.** R 不是 symmetric
- **D.** R 不是 transitive

## Q6 · Equivalence

在 {−4, −3, …, 4} 上,m R n ⇔ 4 \| (m² − n²)。R 有几个 equivalence classes?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 9

## Q7 · Equivalence

在 ℤ × ℤ 上,(a, b) R (c, d) ⇔ a + d = b + c。下列哪个属于 `[(3, 1)]`?

- **A.** (1, 3)
- **B.** (4, 1)
- **C.** (5, 3)
- **D.** (3, 5)

## Q8 · Equivalence

证明 x R y ⇔ 5 \| (x − y) 是 transitive 时,关键一步是?

- **A.** x − y = 5k ⇒ y − x = 5(−k)
- **B.** x − y = 5k,y − z = 5k′ ⇒ x − z = 5(k + k′)
- **C.** x − x = 5·0
- **D.** 5 \| x 且 5 \| y

## Q9 · Partial order

下面哪个 relation **不是** partial order?

- **A.** ≤ on ℤ
- **B.** \| (divides) on ℤ⁺
- **C.** ⊆ on P({1, 2})
- **D.** m R n ⇔ m + n 是偶数, on ℤ

## Q10 · Hasse

⊆ on P({1, 2, 3}) 的 Hasse diagram 有多少条边?

- **A.** 7
- **B.** 9
- **C.** 12
- **D.** 27

## Q11 · Hasse

集合 {2, 3, 4, 6, 8, 12} 上的 divisibility(\|)。**maximal** elements 是?

- **A.** 只有 12
- **B.** 8 和 12
- **C.** 2 和 3
- **D.** 6, 8, 12

## Q12 · Lexicographic

字母表 {x, y},x ≼ y。在 lexicographic order 下哪一个成立?

- **A.** xyx ≼ xx
- **B.** xx ≼ xyx
- **C.** yx ≼ xyy
- **D.** xy ≼ x

## Q13 · Functions

g: ℤ → ℤ,g(n) = 4n − 1。下列哪个正确?

- **A.** 1-1 且 onto
- **B.** 1-1,不是 onto
- **C.** onto,不是 1-1
- **D.** 都不是

## Q14 · Functions

f: ℝ → ℝ,`f(x) = x/(x² + 1)`。哪一个说明 f 不是 1-1?

- **A.** f(0) = 0
- **B.** f(2) = f(1/2) = 2/5
- **C.** f(1) = 1/2
- **D.** f(−x) = −f(x)

## Q15 · Inverse

`f(x, y) = (2x + y, (x − y)/3)` 的 inverse `f⁻¹(u, v)` 是?

- **A.** `((u + 3v)/3, (u − 6v)/3)`
- **B.** `((u − 3v)/3, (u + 6v)/3)`
- **C.** `(u/2 − y, 3v + x)`
- **D.** `((u + v)/3, (u − v)/3)`

## Q16 · Composition

f: X → Y,g: Y → Z。如果 g∘f 是 one-to-one,可以推出?

- **A.** g 是 1-1
- **B.** f 是 1-1
- **C.** f 和 g 都 1-1
- **D.** f 是 onto

## Q17 · Composition

如果 g∘f 是 onto,可以推出?

- **A.** f 是 onto
- **B.** g 是 onto
- **C.** f 是 1-1
- **D.** g 是 1-1

## Q18 · Sets

下面哪个 set identity 是**错的**?

- **A.** `P(A ∩ B) = P(A) ∩ P(B)`
- **B.** `P(A ∪ B) = P(A) ∪ P(B)`
- **C.** `(A ∪ B)ᶜ = Aᶜ ∩ Bᶜ`
- **D.** `A − B = A ∩ Bᶜ`

## Q19 · Sets

用 A = B = C = {1} 检验 `A − (B − C) = (A − B) − C`,两边分别是?

- **A.** 都是 ∅
- **B.** 左边 {1},右边 ∅
- **C.** 左边 ∅,右边 {1}
- **D.** 都是 {1}

## Q20 · Sets

证明 “若 A ⊆ B,则 A ∩ Bᶜ = ∅” 最常用的方法是?

- **A.** 数学归纳法
- **B.** Contradiction:假设存在 x ∈ A ∩ Bᶜ
- **C.** 举一个例子
- **D.** Algebraic proof 但不写 law

## Q21 · Counting sets

\|A\| = 2,\|B\| = 2。`|P(A × B)|` 等于?

- **A.** 4
- **B.** 8
- **C.** 16
- **D.** 2⁸

## Q22 · Mod n

`3⁵⁷ mod 7` = ?

- **A.** 1
- **B.** 3
- **C.** 5
- **D.** 6

## Q23 · Mod n

用 repeated squaring 算 `5¹³ mod 7`,结果是?

- **A.** 2
- **B.** 4
- **C.** 5
- **D.** 6

## Q24 · Diffie-Hellman

p = 23,g = 5。Alice 选 A = 6,Bob 选 B = 15。Alice 发出的值和共享 key 分别是?

- **A.** 8 和 2
- **B.** 8 和 19
- **C.** 19 和 2
- **D.** 6 和 15

## Q25 · Mod n

下面哪个是 mod 7 的 primitive root?

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 6

## Q26 · Mod n

`−11 mod 4` = ?

- **A.** −3
- **B.** 1
- **C.** 3
- **D.** −1

## Q27 · Logic &amp; sets

下面哪个**不是** statement?

- **A.** If 1 + 1 = 3, then 1 = 0.
- **B.** All positive integers with negative squares are prime.
- **C.** This sentence is false.
- **D.** 2 is even or 2 is odd.

## Q28 · Countability

下面哪个集合**不是** countable?

- **A.** ℤ
- **B.** ℚ
- **C.** 正偶数
- **D.** ℝ

## Q29 · Extra 7

U = {1, 2, 3, 4, 5},A = {2, 3},B = {3, 4}。下列哪个正确?

- **A.** `Aᶜ ∪ Bᶜ = (A ∪ B)ᶜ`
- **B.** `Aᶜ ∪ Bᶜ = {1, 2, 4, 5}`,`(A ∪ B)ᶜ = {1, 5}`
- **C.** `Aᶜ ∪ Bᶜ = {1, 5}`
- **D.** `(A ∪ B)ᶜ = {1, 2, 4, 5}`

## Q30 · Extra 10

R 和 S 都是 A 上的 antisymmetric relations。下列哪个一定成立?

- **A.** R ∪ S 和 R ∩ S 都 antisymmetric
- **B.** R ∪ S antisymmetric,R ∩ S 不一定
- **C.** R ∩ S antisymmetric,R ∪ S 不一定
- **D.** 两个都不一定

## Q31 · Extra 11/16

“R symmetric 且 transitive,所以 R reflexive:xRy ⇒ yRx ⇒ xRx。” 这个证明错在哪?

- **A.** Symmetric 用错了
- **B.** Transitive 用错了
- **C.** 没有保证每个 x 都存在某个 y 使 xRy
- **D.** 没有错

## Q32 · Extra 14

\|A\| = 15,equivalence relation R 把 A 分成 3 个大小为 5 的 classes。\|R\| 等于?

- **A.** 15
- **B.** 45
- **C.** 75
- **D.** 225

## Q33 · Extra 12

`f: ℝ − {1} → ℝ − {1}`,`f(x) = (x + 1)/(x − 1)`。`f⁻¹(y)` 是?

- **A.** `(y − 1)/(y + 1)`
- **B.** `(y + 1)/(y − 1)`
- **C.** `y − 1`
- **D.** f 不可逆

## Q34 · Extra 32

\|X\| = n。X 上 **reflexive** relations 有多少个?

- **A.** `2^(n²)`
- **B.** `2^(n² − n)`
- **C.** `2^(n(n+1)/2)`
- **D.** `2ⁿ`

## Q35 · Extra 32

\|X\| = 2。X 上 **antisymmetric** relations 有多少个?

- **A.** 4
- **B.** 8
- **C.** 12
- **D.** 16

## Q36 · Boolean algebra

只用 Boolean algebra 的 axioms 证明 `a + a = a`,第一步通常写成?

- **A.** `a = a · a`
- **B.** `a = a + 0`(identity),再把 0 换成 `a · ā`
- **C.** `a + a = 2a`
- **D.** `a + a = 1`

---

# Answers & explanations

**Answer key:** 1B 2B 3C 4B 5B 6B 7C 8B 9D 10C 11B 12B 13B 14B 15A 16B 17B 18B 19B 20B 21C 22D 23C 24A 25B 26B 27C 28D 29B 30C 31C 32C 33B 34B 35C 36B

**Q1: B.** review2026 原题。Reflexive ✗(z(s) > z(s) 不成立);Symmetric ✗(00 G 0 但 0 G 00 不成立);Antisymmetric ✓(vacuously);Transitive ✓(z(s) > z(t) > z(w))。

**Q2: B.** Antisymmetric 是 `s G t ∧ t G s → s = t`。z(s) > z(t) 和 z(t) > z(s) 不能同时成立,所以前件恒假,命题 vacuously true。注意 C 是错的:01 和 10 的 0 个数相同。

**Q3: C.** Lecture 例题。3R0 且 0R1,但 (3, 1) ∉ R,所以不 transitive。四个 loop 都在(reflexive ✓),每对箭头都有反向(symmetric ✓)。

**Q4: B.** 否定 `∀x, y (xRy ∧ yRx → x = y)` 得 `∃x, y (xRy ∧ yRx ∧ x ≠ y)`。少了 x ≠ y 就错(x = y 时 xRx 不构成反例)。D 是 “not symmetric”。

**Q5: B.** 缺 (2, 2) 和 (3, 3),所以不 reflexive。其余三个性质都没有反例。这也说明 symmetric 和 antisymmetric 可以同时成立,它们不是互为否定。

**Q6: B.** TT2 practice 4.8。偶数平方 ≡ 0 (mod 4),奇数平方 ≡ 1 (mod 4)。Classes:`{−4, −2, 0, 2, 4}` 和 `{−3, −1, 1, 3}`。

**Q7: C.** a + d = b + c ⇔ a − b = c − d,同一 class 的差 a − b 相同。(3, 1) 差为 2,(5, 3) 差为 2 ✓;其他差为 −2, 3, −2。

**Q8: B.** Transitive:设 xRy、yRz,两式相加得 x − z = 5(k + k′),k + k′ ∈ ℤ。A 是 symmetric 的步骤,C 是 reflexive 的步骤。

**Q9: D.** TT2 practice 4.14。1R3 且 3R1(和都是偶数),但 1 ≠ 3,所以不 antisymmetric。它其实是 equivalence relation(按奇偶分类)。

**Q10: C.** 只连“差一个元素”的子集:∅ 到 3 个单元素集(3 条),每个两元素集到它的 2 个单元素子集(6 条),{1, 2, 3} 到 3 个两元素集(3 条),共 12。Loops 和 transitive 的边都要删掉。

**Q11: B.** Maximal:集合中没有其他元素是它的倍数。8 的倍数 16 不在集合里,12 也一样。6 \| 12,所以 6 不是 maximal。Minimal 是 2 和 3。没有 greatest element(8 ∤ 12)。

**Q12: B.** xx 和 xyx 第一个不同位置是第 2 位,x ≺ y,所以 xx ≼ xyx(rule 2)。D 反了:x 是 xy 的 prefix,所以 x ≼ xy。

**Q13: B.** 1-1:4n₁ − 1 = 4n₂ − 1 ⇒ n₁ = n₂。不 onto:y = 1 需要 n = 1/2 ∉ ℤ。同样的公式在 ℝ → ℝ 上是 bijection,domain/co-domain 决定答案。

**Q14: B.** TT2 practice 5.8。不同输入 2 ≠ 1/2 给出同样输出 2/5,这就是 1-1 的反例。

**Q15: A.** u = 2x + y,x − y = 3v。相加:3x = u + 3v,x = (u + 3v)/3;y = x − 3v = (u − 6v)/3。代回:2(u + 3v)/3 + (u − 6v)/3 = u ✓。C 的答案里还有 x、y,不算解出来。

**Q16: B.** 设 f(x₁) = f(x₂),作用 g 得 (g∘f)(x₁) = (g∘f)(x₂),所以 x₁ = x₂。g 不一定 1-1:X = {1},Y = {a, b},g(a) = g(b)。

**Q17: B.** 任取 z,有 x 使 g(f(x)) = z,令 y = f(x),则 g(y) = z。f 不一定 onto(Y 里可以有 f 取不到的点)。记法:1-1 看**先做的 f**,onto 看**后做的 g**。

**Q18: B.** TT2 practice 3.15。A = {1},B = {2}:{1, 2} ∈ P(A ∪ B),但不在 P(A) ∪ P(B) 里。

**Q19: B.** B − C = ∅,A − ∅ = {1};A − B = ∅,∅ − C = ∅。两边不等,所以 identity 是假的。写反例时要像这样把两边都算出来。

**Q20: B.** 证明一个集合是空集,标准写法是 “Suppose not, so there is x ∈ A ∩ Bᶜ”,得到 x ∈ B 且 x ∉ B 的矛盾(TT2 practice 3.7)。

**Q21: C.** \|A × B\| = 4,power set 有 2⁴ = 16 个元素(TT2 practice 3.1)。同理 A 到 B 的 relation 一共 2^{\|A\|\|B\|} 个。

**Q22: D.** 3⁶ ≡ 1 (mod 7),周期 6。57 mod 6 = 3,所以 3⁵⁷ ≡ 3³ = 27 ≡ 6。

**Q23: C.** 13 = 8 + 4 + 1。5² ≡ 4,5⁴ ≡ 2,5⁸ ≡ 4。5¹³ ≡ 4·2·5 = 40 ≡ 5 (mod 7)。

**Q24: A.** a = 5⁶ mod 23 = 8,b = 5¹⁵ mod 23 = 19。Key = 19⁶ mod 23 = 8¹⁵ mod 23 = 2。秘密的 A、B 永远不发出去。

**Q25: B.** 3¹…3⁶ mod 7 = 3, 2, 6, 4, 5, 1,取遍 1–6。2 的幂只有 2, 4, 1;4 的幂只有 4, 2, 1;6² ≡ 1。

**Q26: B.** QRT 要求 0 ≤ r < 4:−11 = 4·(−3) + 1,所以 r = 1。负数取 mod 时余数不能是负的。

**Q27: C.** “This sentence is false” 假设真则假、假设假则真,没有真值,所以不是 statement。A 和 B 都是 vacuously true。

**Q28: D.** ℤ、ℚ、正偶数都和 ℕ 之间有 bijection(ℤ:0, 1, −1, 2, −2, …)。ℝ 用 Cantor diagonal argument 证明不可数。

**Q29: B.** Aᶜ = {1, 4, 5},Bᶜ = {1, 2, 5},并集 {1, 2, 4, 5};A ∪ B = {2, 3, 4},补集 {1, 5}。这说明 Aᶜ ∪ Bᶜ ⊆ (A ∪ B)ᶜ 是假的。正确的是 Aᶜ ∪ Bᶜ = (A ∩ B)ᶜ。

**Q30: C.** R = {(1, 2)},S = {(2, 1)}:R ∪ S 不 antisymmetric。R ∩ S ⊆ R,antisymmetric relation 的子集仍是 antisymmetric。

**Q31: C.** 如果某个 x 和谁都不相关,就没有 y 可用。Extra 16:加上 “每个 x 都有 y 使 xRy” 这个条件,R 才是 equivalence。例:{1, 2} 上 R = {(1, 1)} symmetric、transitive,但 (2, 2) ∉ R。

**Q32: C.** 每个 class 内部任意有序对都相关:5² = 25,三块共 75。不同 class 之间的 pair 都不在 R 里。

**Q33: B.** 解 x + 1 = y(x − 1) 得 x = (y + 1)/(y − 1),所以 f⁻¹ = f。还要检查 x ≠ 1:若 x = 1 则 y + 1 = y − 1,不可能。

**Q34: B.** n 个 (x, x) 必须在 R 里,只剩 n² − n 个 pair 可以自由选。C 是 symmetric relation 的个数。

**Q35: C.** 公式 2ⁿ · 3^C(n,2) = 2² · 3¹ = 12:两个 (x, x) 各选或不选(4 种),{a, b} 这一对有 3 种(只有 (a, b)、只有 (b, a)、都没有)。

**Q36: B.** a = a + 0 = a + (a · ā) = (a + a)(a + ā) = (a + a) · 1 = a + a。用到 identity、complement、distributive。

# 黎曼猜想与 Dirichlet L 函数的广义黎曼猜想：人类可读证明纲要

**Lean 源码**：leanprover-community/riemann-hypothesis
**工具链**：leanprover/lean4:v4.37.0-rc1
**commit**：c0238967334dbc79b8eb12a647c063d12ea78542

**主定理**：New.grh
**引用核查**：401 条引用，401 条通过，0 条失败

---

纯度：9度

## 半平面形式的 GRH：Dirichlet L 函数在 Re s > 1/2 上没有零点

### 主定理 New.grh

**陈述**：对模 N 的复 Dirichlet 特征 χ 与复数 s，若 Re s > 1/2，且（χ 非主特征，或 s ≠ 1），则 L(s, χ) ≠ 0。也就是说，除主特征在 s = 1 处的极点外，所有 Dirichlet L 函数在 Re s > 1/2 内不取零值。这一结论以简称命题 DirichletLNonvanishingRightOfHalf 的形式断言（该命题的定义体不在本块内）。

**作用**：下半平面形式主定理的收口。它把「特征模 18480 q 的诱导 + 单侧素数余项界 + 零自由准则」这条链条粘起来，直接给出所要求的半平面零点排除。

**依据**：[^1]

**证明骨架**：

1. **s = 1 的情形是 Dirichlet 定理**。特征在 1 处不取零，直接引用已有的 ρ ≥ 1 非零结论。**依据**：[^2]

2. **取 1/2 < β < Re ρ**，为后面把结论降到一半平面留出余量。**依据**：[^3]

3. **把特征从模 q 诱导到模 q₀ = 18480 q，取 d₀ = 9240 q - 1**。d₀ 是奇数，而 q₀ = 2(d₀ + 1)，所以 d₀ 与 q₀ 互素——这正是准则对参数 d₀ 的要求。**依据**：[^4]

4. **在等差类 d ≡ d₀ (mod 18480 q) 上给出素数余项的一侧界**：对每个落在该类的素数 d，存在常数 A = 128 φ(18480 q) + 32，使对充分大的 x 有 primeRemainder d (18480 q) x ≤ A x^(β - 1)。把 β - 1 写成 -1/2 + (β - 1/2)，把 d₀ 写成 q₀/2 - 1，剩下的交给已有的一侧界引理，其常数与 d 无关。**依据**：[^5]

5. **对诱导特征套用零自由准则**：由互素性、1/2 < β < Re ρ、ρ ≠ 1 以及上述一侧界，得到 L(ρ, 诱导特征) ≠ 0。**依据**：[^6]

6. **从诱导特征退回原特征**：诱导把 L(s, χ) 乘上有限多个局部因子 1 - χ(p) p^(-s)，乘积非零则因子非零，故 L(ρ, χ) ≠ 0。**依据**：[^7]

### 黑盒清单

- LFunction_ne_zero_of_one_le_re：[^8] —— 主特征或 s ≠ 1 时，L 在 Re s ≥ 1 处不为零（Dirichlet 定理），第 1 步直接调用。
- eventually_primeRemainder_le_mul_rpow：[^9] —— 等差类素数余项的一侧多项式界，第 4 步的实质内容。
- LFunction_ne_zero_of_primeRemainder_le：[^10] —— 单侧零自由准则：给出 d₀ 互素、指数与一侧界，得 L 在 ρ 处非零，链条的中枢。
- LFunction_changeLevel：[^11] —— 诱导后的 L 函数等于原 L 函数乘有限多个欧拉因子，用于第 6 步退回。
- DirichletLNonvanishingRightOfHalf：[^1] —— 目标命题本身，定义体不在本块内。

### 折叠说明

**删去了** d₀ 存在性的取法（取 d₀ = 9240 q - 1 并由 omega 验证 d₀ + 1 = 9240 q）与 q > 0 的单独取出，合并为第 3 步一句。理由：纯技术细节，对主线无信息量。**依据**：[^12]

**删去了** d₀ 与 18480 q 互素性的逐步推导（奇数 ⇒ 与 2 互素，复合上与 d₀ + 1 互素），只保留结论与「q₀ = 2(d₀ + 1)」这一理由。理由：推导是 omega 的机械计算。**依据**：[^13]

**折叠** 第 4 步中指数恒等式 β - 1 = -1/2 + (β - 1/2) 的证明，只陈述改写结果。理由：ring 的机械计算。**依据**：[^14]

**删去了** 准则的两个由 omega 得到的前提的具体写法，只写结论。理由：源码未在块内说明其内容，照实不在译文中臆造。**依据**：[^15]

**删去了** 结尾的 end New 作用域结束标记。理由：不承载数学内容。**依据**：[^16]

**本块读不通处**：
- 证明开头 intro q _ χ ρ hρ h_pole 中第二个被略去名的参数，源码本块未说明其类型与含义，直译稿照实未译出。
- h_pole 的陈述在本块内未出现，只能由 ρ = 1 分支的用法与注释推出它对应「χ 非主特征或 s ≠ 1」。
- LFunction_ne_zero_of_primeRemainder_le 的两个 omega 前提在本块内不可见，只知道它们由 q 与 q₀ = 18480 q 的整除关系机械得出。
- 文档串写的是「re s > 1/2」，而证明中用的是 ρ.re 与 hρ : 1/2 < ρ.re；两者一致，但变量 q 与 q₀ 在签名中的位置本块未显式给出。

<!-- block L00_grh | level 0 | purity 9度 | verify PASS -->

纯度：9度

## 余项 R_{q₀} 的单侧上界及其推出的 L 函数非零半平面

本块把三件东西连起来：先是余项 primeRemainder 的定义（R_{q₀}(x) = ∑_{n ≤ x} λ(n)(1/n - 1/x) - log x / φ(q₀) - c_{q₀}），再是它对所有大实数 y 的显式单侧上界 R_{q₀}(y) ≤ (128 φ(q₀) + 32) y^(-1/2+ε)，最后是"这类上界 ⇒ 模 q₀ 的 L 函数在 re s > β 上非零"的单侧判据。结论链条是：余项的界由主不等式 + 素数定理给出，判据把它转成零点信息，两者合起来给出 grh 的半平面形式。

### 单侧界 eventually_primeRemainder_le_mul_rpow
**陈述**：设整系数 q₀ > 0 满足 18480 ∣ q₀（18480 = 16·3·5·7·11），设 d 为素数且 d ≡ q₀/2 - 1 (mod q₀)，设 ε > 0。则对一切充分大的实数 y，
　　　　R_{q₀}(y) ≤ (128 φ(q₀) + 32) · y^(-1/2+ε)，
其中 φ 为欧拉函数。量化为：∀ ε > 0, ∃ Y, ∀ y ≥ Y 该不等式成立；常数 128 φ(q₀) + 32 只依赖 q₀，不依赖 ε。
**作用**：这是给判据喂料的估计。判据要求"每个同余类里的素数 d 都有一条形如 A x^(β-1) 的界"，本定理在指数 β = 1/2 + ε、常数 A = 128 φ(q₀) + 32 处提供该界；主定理 grh 正是取 β ∈ (1/2, re ρ) 后引用它。 [^17]

**证明思路**（六步，按源码真实动作重述）：
1. 把 (q₀, d) 打包成 Parameters：d 的素性由 Fact 实例取出，而 d ≡ q₀/2 - 1 (mod q₀) 改写为结构所需的等价形式 q₀ ∣ 2(d+1) 且 q₀ ∤ d+1，用引理 dvd_two_mul_succ_and_not_dvd_succ（该引理只需 q₀ > 0 与 q₀ 偶数，后者由 18480 ∣ q₀ 得）。 [^18]
2. 取 δ := min(1/200, ε/6)，于是 0 < δ < 1/100 且 6δ ≤ ε。这里 δ 扮演的是"指数余量"，后面所有估计都用 6δ 的份量。 [^19]
3. 整数点上的界：由引理 eventually_primeRemainder_natCast_le（对满足 0 < δ < 1/100 的 δ），对充分大的整数 m 有 R_{q₀}(m) ≤ (64 φ(q₀) + 3) m^(-1/2+6δ)。记 C := 64 φ(q₀) + 3、t := -1/2 + 6δ，注意 -1 ≤ t ≤ 0；再用下取整函数随 x → ∞ 趋于无穷，把它转成"对充分大的实 y，R_{q₀}(⌊y⌋) ≤ C ⌊y⌋^t"。 [^20]
4. 实数点与整数点的差：对 y ≥ 2，余项在 y 与 ⌊y⌋ 处的差满足 R_{q₀}(y) - R_{q₀}(⌊y⌋) ≤ 26/y。 [^21]（差估计见引理 primeRemainder_sub_primeRemainder_floor_le [^22]）
5. 合并：对 y ≥ 2，
　　R(y) ≤ R(⌊y⌋) + 26/y ≤ C ⌊y⌋^t + 26 y^(-1) ≤ C·2y^t + 26y^t = (128 φ(q₀) + 32) y^t，
其中第二个不等号用 ⌊y⌋^t ≤ 2 y^t（y ≥ 2 时 y/2 ≤ ⌊y⌋，而 t ≤ 0 故取幂反向）以及 y^(-1) ≤ y^t（t ≥ -1），最后一步是纯代数恒等式 2(64φ(q₀)+3) + 26 = 128φ(q₀) + 32。
 [^23]（⌊y⌋^t ≤ 2y^t 见引理 natFloor_rpow_le_two_mul_rpow [^24]）
6. 放大指数：t = -1/2 + 6δ ≤ -1/2 + ε，且 y ≥ 1，故 y^t ≤ y^(-1/2+ε)，乘上非负系数得所求。 [^25]

### 单侧判据 LFunction_ne_zero_of_primeRemainder_le
**陈述**：设 q₀ > 0 且 8 ∣ q₀，设 d₀ ≡ 7 (mod 8) 且 d₀ 与 q₀ 互素，设 β > 1/2。假设：对每个满足 d ≡ d₀ (mod q₀) 的素数 d，都存在实数 A（可依赖 d），使对一切充分大的 x 有 R_{q₀}(x) ≤ A · x^(β-1)。则对任意模 q₀ 的复 Dirichlet 特征 ψ 与任意复数 ρ ≠ 1 且 re ρ > β，有 L(ρ, ψ) ≠ 0。即所有模 q₀ 的 L 函数在 re s > β 上半平面内（除去 s = 1）没有零点。
**作用**：这是把"余项上界"翻译成"零点不存在"的那一步，是主定理的核心机制；它也是把单侧界 eventually_primeRemainder_le_mul_rpow 与 grh 接起来的桥。注意其特征是任意的、不加本原性假设，且对虚部无限制。
 [^26]

**证明思路**（五步）：
1. 由 8 ∣ q₀ 与 d₀ ≡ 7 (mod 8)、d₀ 与 q₀ 互素，推出同余类 {d : d ≡ d₀ (mod q₀)} 中每个素数 d 都满足 d ≡ 7 (mod 8) 且 q₀ 与 d 互素（取模、传递 gcd 关系）。 [^27]
2. 关键选取：用引理 exists_entireL_legendreTwist_ne_zero，在同类中挑一个素数 d，使得以 d 为核的二次扭商 L(s, χ(·/d))（χ 遍历模 q₀ 的特征）在矩形 β ≤ re s、|im s| ≤ |im ρ| 内全无零点。这一步只用 Dirichlet 定理（类中 ∑ log p / p 发散）配"坏素数密度上界"，不需要等差数列的素数定理。 [^28] 这里整个挑选是黑盒。 [^29]
3. 由此，对该矩形内每一点 s，扭曲和未扭曲零点阶的总和（∑_χ 零点阶）在 twisted 一侧恒为 0（零点阶为 0 当且仅当函数值非零）。 [^30]
4. 对固定 d 套用 New.sum_entireL_orders_eq_twisted_of_primeRemainder_le：条件是 d % 8 = 7、互素、β > 0、上界假设、以及实区间 (β, 1) 上 twisted 零点阶总和不超过 untwisted 者——最后一条由第 3 步立刻给出（实点上虚部为 0）。结论是：在 re ρ > β 处，twisted 与 untwisted 零点阶总和相等。再代入第 3 步，得 untwisted 零点阶总和为 0。 [^31] 这一步用的是 Landau 型引理，比较的是"两个零点计数函数之差"作为解析函数在实轴上的非负残量。 [^32]
5. 取出 ψ 这一项，（主特征是 L(s,1) 商掉了 s = 1 的极点，故 entireL ≠ 0 等价于 L ≠ 0）由零点阶为 0 得 L(ρ, ψ) ≠ 0。 [^33]

### 余项定义 primeRemainder
**陈述**：对素数 d、q > 0 与实数 x，
　　R_q(x) = ∑_{n ≤ x} λ(n)(1/n - 1/x) - log x / φ(q) - c_q，
λ = lambdaKResidueClass d q（即 λ(n) = Λ(n)(1 - (n/d)) 当 n ≡ 1 (mod q)，否则为 0），c_q = re G_q(1)，G_q = logDerivMean d q。文档串说明：对奇素数 d 且 (d, q) = 1，这就是使 R_q(x) → 0 的那个常数所对应的余项。
**作用**：上下两块的公共对象——上界给它估计，判据以它的假设为前提。
**依据**：[^34]
**删去了** 定义中的技术实现（以 lambdaKSum d q 0 x - lambdaKSum d q 1 x 的写法给出，见 lambdaKSum [^35]、logDerivMean [^36]），理由：读者只需知道 R_{q₀} 是什么，λ 与 c_q 的构造细节属底层定义。 **依据**：[^37]
**删去了** Agent A 稿中对"d、q 在签名中未写出"的说明，理由：它们由文件上下文中的变量声明引入；本稿这里补一句：R_{q₀} 与证据"R_q(x) → 0"的说法都以文档串为准。 **依据**：[^38]

### 黑盒清单
- exists_entireL_legendreTwist_ne_zero：[^29] —— 在满足 d ≡ 7 (mod 8)、与 N 互素的类中，存在素数 d，使全部二次扭 L(s, ξ(·/d)) 在 β ≤ re s、|im s| ≤ H 内无零点。
- New.sum_entireL_orders_eq_twisted_of_primeRemainder_le：[^32] —— 若实区间 (β,1) 上 twisted 零点阶总和不超过 untwisted，且余项有 A x^(β-1) 型上界，则二者在 re ρ > β 处零点阶总和相等（Landau 引理）。
- eventually_primeRemainder_natCast_le：[^39] —— 整数点上 R_{q₀}(x) ≤ (64φ(q₀)+3) x^(-1/2+6ε)，0 < ε < 1/100（由主不等式与 x₁ 处素数定理余项界相加）。
- primeRemainder_sub_primeRemainder_floor_le：[^22] —— y ≥ 2 时 R(y) - R(⌊y⌋) ≤ 26/y。
- natFloor_rpow_le_two_mul_rpow：[^24] —— y ≥ 2、-1 ≤ t ≤ 0 时 ⌊y⌋^t ≤ 2 y^t。
- dvd_two_mul_succ_and_not_dvd_succ：[^40] —— q₀ > 0 偶数且 d ≡ q₀/2 - 1 (mod q₀) 时 q₀ ∣ 2(d+1) 且 q₀ ∤ d+1（Parameters 所需的同余形式）。
- analyticOrderNatAt_entireL_eq_zero_iff：[^41] —— entireL χ 在 s 处的零点阶为 0 当且仅当 entireL χ s ≠ 0。
- entireL_ne_zero_iff：[^42] —— ρ ≠ 1 时 entireL ψ ρ ≠ 0 等价于 L(ρ, ψ) ≠ 0（主特征情形商掉 s - 1 的极点）。

**本块读不通处**：无

<!-- block L01_eventually_primeRemainder_le_mul_rpow | level 1 | purity 9度 | verify PASS -->

纯度：9度

## 单侧余项界到"扭/未扭零点总重数相等"：整化 L 函数与素数参数的准备

### New.Parameters（参数约定）—— 本块与上层的共用记号

**陈述**：参数集由一个正整数 q₀、一个素数 d 组成，满足 18480 = 16·3·5·7·11 整除 q₀，且 q₀ 整除 2(d + 1) 但不整除 d + 1（等价于 d ≡ q₀/2 - 1 mod q₀）。之后一律记 P.q₀ = q₀、P.d = d。

**作用**：全块所有分析的模数与素数都取自这一组参数；第三条保证 q₀ 为偶数，从而下面的同余形式可用。

**依据**：[^43]

### New.entireL（整化 L 函数）

**陈述**：对模 N 的复特征 χ，令 L*(s, χ) 在 χ 非主时就是 L(s, χ)，在 χ 主时取 (s − 1)L(s, χ) 的延拓；L*(·, χ) 处处解析。

**作用**：把"主特征在 s = 1 的极点"抹平，使全部特征的零点重数可以加在一起数。

**依据**：[^44]

### New.entireL_ne_zero_iff

**陈述**：对任意 s ≠ 1，L*(s, χ) ≠ 0 当且仅当 L(s, χ) ≠ 0。

**作用**：说明"去极点"只在 s = 1 处可能改变零性，其余位置的取值信息完全保留。

**依据**：[^45]

### New.analyticOrderNatAt_entireL_eq_zero_iff

**陈述**：对任意复数 s，L* 在 s 处的解析阶为 0，当且仅当 L*(s, χ) ≠ 0。即零点重数可用 L* 的解析阶来计数。

**作用**：把"零"翻译成"阶为 0"，使下面关于阶之和的论证能逐个点地汇成整体比较。

**依据**：[^41]

### New.exists_entireL_legendreTwist_ne_zero（坏素数的选择）

**陈述**：设 1/2 < β，H 为实数，a 是模 N 的可逆类，并设该类中的每个素数 d 都满足 d ≡ 7 mod 8 且与 N 互素。则存在类 a 中的素数 d，使得对每个模 N 的复特征 ξ 与每个复数 s，只要 β ≤ s.re 且 |s.im| ≤ H，就有 L*(s, ξ(·/d)) ≠ 0（此时 ξ(·/d) 必非主，故 L* 即 L）。

**作用**：为后续零自由准则挑一个"坏素数"d：取定之后，该矩形内所有 Legendre 扭 L 函数的零点都不存在。

**依据**：[^46]

### New.eventually_primeRemainder_natCast_le（整数处的单侧界）

**陈述**：设 0 < ε < 1/100。记 R(y) = ∑_{n ≤ y} λ(n)(1/n − 1/y) − log y / φ(q₀) − c，其中 λ(n) = Λ(n)(1 − (n/d))（n ≡ 1 mod q₀），否则 0，(·/d) 为 Legendre 符号，c 为使 R(y) → 0 的常数。则存在常数，使对所有充分大的整数 x，R(x) ≤ (64 φ(q₀) + 3) x^(-1/2 + 6ε)。

**作用**：这是主定理所需的单侧余项界，指数为 β − 1 形状（β = 1/2 − 6ε），系数 64 φ(q₀) + 3 显式。

**依据**：[^47]

**证明思路**：对充分大的整数 x 取数据尺度 (m, logB, x₁)，使 m ≥ x^(1/2)、logB ≤ 2x^ε、且 x₁ 处两个余项的绝对值都不超过 x^(-2)；把这些尺度与界一并代入 Data.primeRemainder_le 所得的三项上界，主项化为 φ(q₀)(x^ε)^6 / x^(1/2)，两个余项各按上述界衰减，最终合并成 (64 φ(q₀) + 3) x^(-1/2 + 6ε)。**依据**：[^47]

### New.sum_entireL_orders_eq_twisted_of_primeRemainder_le（主定理）

**陈述**：设 q ≠ 0，d 为素数且 d ≡ 7 mod 8、与 q 互素；设 β > 0 满足：存在常数 A，使对充分大的实数 x 有 R_q(x) ≤ A x^(β − 1)；再设对每个实数 x ∈ (β, 1)，扭族零点总重数不超过未扭族：∑_χ ord(L*(χ(·/d)), x) ≤ ∑_χ ord(L*(χ), x)。则对每个满足 β < ρ.re 的复数 ρ，两族零点总重数在 ρ 处相等：∑_χ ord(L*(χ), ρ) = ∑_χ ord(L*(χ(·/d)), ρ)。

**作用**：本块的中心结论。它把"实轴上 (β, 1) 的单侧不等式"升级为"β 右侧整个半平面上逐点等重数"，配合后面的 Landau 型论证即可得到零自由区域。

**依据**：[^48]

**证明思路**：

1. **半平面 s.re ≥ 1 上两族都没有零点**。由 New.entireL_ne_zero_iff 与 L 函数在 s.re ≥ 1 上（除 s = 1 主特征极点外）无零，故 untwisted(s) = twisted(s) = 0；s = 1 处两族都无零点，等式成立。**依据**：[^49]
2. **构造余项函数** r(s) = (untwisted(s) − twisted(s)) / φ(q) / (s(1 − s))，并分出极点部分：r(v.exp) 与 R_q(v.exp) 有相同的极点展开（IsPolar）。**依据**：[^50]
3. **实轴上非负**。对 x > β：若 x < 1，分子非负来自 hreal 假设，分母 x(1 − x) > 0，故 Re r(x) ≥ 0；若 x ≥ 1，则由第 1 步两等于零。**依据**：[^51]
4. **沿 v 增长时的界**。由 hbound 经 exp 换元得 R_q(e^v) ≤ A e^((β − 1)v)，即 r 的极点部分在无穷远处不超过 A e^((β−1)v)。**依据**：[^52]
5. **Landau 引理**。三个前提（β > 0、实轴非负、极点部分在无穷远处的指数界）合起来说明 r 在 β 右侧无处为零，于是 r(ρ) = 0。**依据**：[^53]
6. **约去分母**。ρ.re > β > 0 给出 ρ ≠ 0，β < ρ.re 给出 ρ ≠ 1，于是 untwisted(ρ) = twisted(ρ)，再由自然数强制转换回结论。**依据**：[^54]

### New.lambdaKSum（加权部分和）

**陈述**：对 r ∈ {0, 1}，L_r(y) = y^(-r) ∑_{1 ≤ n ≤ ⌊y⌋} λ(n) n^(r − 1)，其中 λ = lambdaKResidueClass。

**作用**：把截断和按不同尺度归一化，供后续把部分和与 L 函数的取值、导数对齐。

**依据**：[^35]

### New.logDerivMean（平均对数导数 G_q）

**陈述**：对 s，G_q(s) = (∑_ψ [L*(ψ(·/d), s)' / L*(ψ(·/d), s) − L*(ψ, s)' / L*(ψ, s)] − 1) / φ(q)。在 L_q 与 L_q^K 的零点之外，等价地 φ(q) G_q = (L_q^K)'/L_q^K − L_q'/L_q − 1，其中两族乘积分别取遍模 q 的特征；当 d 为奇素数且与 q 互素、s.re > 1 时 G_q(s) = ∑ λ(n) n^(-s) − s/(φ(q)(s − 1))。

**作用**：这是 Efrat 型"平均对数导数"量，把"扭族减未扭族"的对数导数差量的平均值化成可估计的 Dirichlet 级数，是下一个块导出 R_q 显式公式的入口。

**依据**：[^55]

### 辅助不等式（脚手架）

- **New.dvd_two_mul_succ_and_not_dvd_succ** [^56] —— q₀ > 0 偶、d ≡ q₀/2 − 1 mod q₀ 则 q₀ ∣ 2(d+1) 且 q₀ ∤ d+1：把 New.Parameters 的同余说成整除形式，用于定位 d 与 q₀ 的关系。证明一步由 Nat.modEq_div_two_sub_one_iff 给出。
- **New.primeRemainder_sub_primeRemainder_floor_le** [^57] —— 对 y ≥ 2，R_q(y) − R_q(⌊y⌋) ≤ 26/y：把实数处的余项搬到整数处只损失 O(1/y)。
- **New.natFloor_rpow_le_two_mul_rpow** [^58] —— 对 y ≥ 2 与 −1 ≤ t ≤ 0，⌊y⌋^t ≤ 2 y^t（因 y/2 ≤ ⌊y⌋）：把取整后的幂次损失控制在因子 2。

### 黑盒清单

- New.primeRemainder：[^47] —— R_q(y) = ∑_{n ≤ y} λ(n)(1/n − 1/y) − log y/φ(q) − c_q，即令其趋于 0 的那个余项（其定义在别的块）。
- Data.primeRemainder_le：[^47] —— 把尺度 (m, logB, x₁) 下的三项上界 R_q(x) ≤ φ(q) logB^6/m + |R_q(x₁)| + logB |R₁(x₁)| 给出。
- eventually_exists_data_scales：[^47] —— 存在尺度 (m, logB, x₁) 使 m ≥ x^(1/2)、logB ≤ 2x^ε。
- eventually_abs_primeRemainder_exp_le：[^47] —— 对充分大的 x 与相配的 x₁，两个余项绝对值不超过 x^(-2)。
- isPolar_primeRemainder：[^50] —— 平均对数导数在 e^v 处的极点展开正是 R_q(e^v)。
- Landau 引理（IsPolar.landau）：[^53] —— β > 0 时实轴非负、无穷远处有指数界的极点函数在 β 右侧无零点。
- zero_density_legendreTwist：[^46] —— 在类中，坏素数（矩形内某 Legendre 扭 L 函数有零点的素数）的计数远小于类中素数个数。
- Nat.infinite_setOf_prime_and_eq_mod_and_notMem_of_ncard_isBigO：[^46] —— 类中的素数个数发散，而坏素数上界低于它，故存在非坏的类内素数。
- legendreTwist_ne_one：[^46] —— d ≡ 7 mod 8 且与 N 互素时 ξ(·/d) 非主，从而 L* 即 L。
- LFunction_ne_zero（s.re ≥ 1 无零）：[^49] —— 用于声称 s.re ≥ 1 时两族皆零。

### 折叠说明

**删去了** New.Parameters 中"d 使 K = ℚ(√-d)"的几何解释，只保留其字段内容，理由：本块只用到 q₀、d 与三条数论约束。**依据**：[^43]

**删去了** New.primeRemainder_sub_primeRemainder_floor_le 与 New.natFloor_rpow_le_two_mul_rpow 的逐行 calc 细节，理由：二者起着"把 x^(-1/2+6ε) 界从整数搬到实数"的技术作用，主线读者只需知道损失是常数因子。**依据**：[^57]、[^58]

**合并了** New.entireL_ne_zero_iff 与 New.analyticOrderNatAt_entireL_eq_zero_iff 为两条并列的"零 ↔ 阶"翻译事实。**依据**：[^45]、[^41]

**本块读不通处**：
- New.lambdaKSum 的文档串写成 y^(-r) ∑ λ(n) n^(r-1)，而代码体为 (∑ λ(n)/n · n^r) / y^r = y^(-r) ∑ λ(n) n^(r-1)，两者一致；但文档串称"用于 r = 0 与 r = 1"，源码未显示调用点，未核实。**依据**：[^35]
- New.sum_entireL_orders_eq_twisted_of_primeRemainder_le 第 1 步依赖 entireL_ne_zero（L 在 s.re ≥ 1 上除 s = 1 主特征外非零），该引理本身不在本块源码内，只以其结果形式出现。**依据**：[^49]
- New.exists_entireL_legendreTwist_ne_zero 的假设 h_class 要求类中所有素数都 ≡ 7 mod 8 且与 N 互素——这是外部供给的假设，源码未说明其由何保证。**依据**：[^46]

<!-- block L02_entireL_ne_zero_iff | level 2 | purity 9度 | verify PASS -->

纯度：9度

## 变换 ∫₀^∞ R_q(e^v) e^((1-s)v) dv 的亚纯延拓：极点至多一阶，留数由特征解析阶之差给出

### 设定：什么是「IsPolar」

**陈述**：对实函数 E 与复函数 r，称 IsPolar E r 成立，若存在复函数 Φ，使得
（1）Φ 在开半平面 re s > 0 上亚纯；
（2）对一切 re s > 2 的 s，函数 v ↦ E(v) e^v 在 s 处的拉普拉斯变换存在且等于 Φ(s)（即 s ↦ Φ(s) 是 ∫₀^∞ E(v) e^((1-s)v) dv 的延拓）；
（3）对一切 re ρ > 0 的 ρ：Φ 在 ρ 处的亚纯阶 ≥ -1（极点至多为单极点），且 r(ρ) 等于 ρ 为极点时 Φ 在 ρ 处的尾系数、否则为 0。

**作用**：这是全块的中心定义——把「一个实数函数的变换在右半平面有受控极点、留数已知」打包成一个命题，所有内容都归结为「某某 primeRemainder 满足它」。**依据**：[^59]

### 核心命题：New.isPolar_primeRemainder

**陈述**：设 d ≡ 7 mod 8 为素数且与 q ≥ 1 互素，R_q(y) = ∑_{n ≤ y} λ(n)(1/n − 1/y) − log y / φ(q) − c_q。则 E(v) = R_q(e^v) 的变换 ∫₀^∞ R_q(e^v) e^((1-s)v) dv 在 re s > 2 时绝对收敛，并在 re s > 0 上延拓为亚纯且极点至多一阶的函数，其留数为
r(s) = [∑_ψ (ord_s L(s,ψ) − ord_s L(s, ψ(·/d)))] / φ(q) / (s(1 − s))，
其中 ψ 取遍模 q 的特征，ord_s 为解析零点阶（entireL ψ 与 entireL 取的是去极点版本，但两者在 re s > 0 内解析阶相同）。该函数在 s = 1 处无极点，r(1) = 0。

**作用**：这是本层的终点——它给出主伪零密度上层所需的「变换的显函数延拓与留数公式」。证明把延拓写成 F(s)/(s − 1)，其中 F(s) = G_q(s)/s − c_q、c_q = re G_q(1)，而 G_q = logDerivMean d q 是「对数导数平均」：φ(q)G_q = (L_q^K)'/L_q^K − L_q'/L_q − 1，其中 L_q、L_q^K 是全部 entireL ψ 与全部 entireL (ψ(·/d))（ψ 遍历模 q 特征）的乘积（上层摘要）。由乘积的对数导数为各因子对数导数之和，G_q 的留数正是 ord_s L(s,ψ) − ord_s L(s,ψ(·/d)) 之和，再除以 s(1 − s) 便得上式分母；s = 1 处 F 解析且 F(1) = 0，故 (s − 1) 上的除法不产生极点。

**依据**：[^60]

**证明骨架**：

1. **远处即变换**：re s > 2 时，v ↦ R_q(e^v) 在 s − 1 处的拉普拉斯变换为 F(s)/(s − 1)。**依据**：[^61]
2. **写出亚纯延拓**：s ↦ F(s)/(s − 1) 亚纯，F(s) = G_q(s)/s − c_q。**依据**：[^62]
3. **留数在 ρ ≠ 1**：由 G_q 在 ρ 处留数极限的引理 tendsto_logDerivMean_residue 得到。**依据**：[^63]
4. **ρ = 1 处无极点**：F 在 1 处解析且 F(1) = G_q(1) − c_q = 0，故 F(s)/(s − 1) 在 1 处极限为 0，r(1) = 0。**依据**：[^64]
5. **收束**：以上三条正好构成引理 isPolar_of_tendsto 的输入。**依据**：[^65]

### 辅助命题：L 函数在 re s ≥ 1 上无零点、解析

**陈述**：
（a）entireL χ 处处解析；**依据**：[^66]
（b）entireL χ 在 re s ≥ 1 上处处非零；**依据**：[^67]
（c）entireL χ 在任一点的解析阶有限。**依据**：[^68]

（a）用来保证 (b) 中「非零 ⇔ 原 L 非零」的换型合法；(c) 保证后文写成「解析阶之差」时是有限整数、可作解析留数的算子；(b) 是 G_q 在 re s ≥ 1 去零点、从而 F 在 1 处解析的基础。三者都是标准事实（(b) 由 L 函数在 1 + iy 上的已知非零性与 1 处的非零性合并）。

### 核心命题：New.zero_density_legendreTwist（坏素数稀少）

**陈述**：设 δ > 0，取 β = 1/2 + 9δ。设模 N 的类 a 满足：其素数 d 必 d ≡ 7 mod 8 且与 N 互素（若 8 ∣ N 且 a ≡ 7 mod 8 与 N 互素，则这自动成立）。则不超过 X 的坏素数（即 d ∈ a，且某个模 N 特征 ξ 使 L(s, ξ(·/d)) 在 re s ≥ β、|im s| ≤ H 中有零点）的个数为 O(X^(1 − δ))。

**作用**：它把「坏素数」——二次扭 L 函数在盒子里的零点所对应的素数——从计数上压到 X^0.99 量级以下（δ > 0 固定时），是后续「各处 L 函数无零点 / 余项条带」能成立的关键——因为它保证在足够多的好素数里可以挑到需要的 d。

**依据**：[^69]（IsBadPrime 定义），[^70]（计数），[^70]

**证明骨架**：

1. **取 T² = N X**。**依据**：[^71]
2. **每个 ξ 换成诱导它的原特征 ψ（模 M ξ，M ξ ∣ N）**：坏素数 d 对应 (ψ(·/d)) 在盒子里有零点，因为换层后的 L 函数只差在本点非零的欧拉因子（是 d ≠ 2 时 ξ 与 ψ 之差的换层因子）。**依据**：[^72]
3. **每个原特征用零点计数界**：对每个 ξ，有限集 S(ξ, T) ⊆ (0, ⌊T²⌋] 内满足条件的 d 个数 ≤ C(ξ)·T^(2−2δ)。**依据**：[^73]
4. **包含关系与求和**：{坏素数 d ≤ X} ⊆ ⋃_ξ S(ξ, T)，于是个数 ≤ ∑_ξ C(ξ)·T^(2−2δ) = (∑_ξ C(ξ))·N^(1−δ)·X^(1−δ)，因为 T² = N X 时 T^(2−2δ) = (N X)^(1−δ)。**依据**：[^74]

### 黑盒清单

- IsPrimeWithTwistZero 与 exists_zero、prime：[^69] —— 坏素数的定义及「盒子里的零点」的取出。
- exists_card_zero_legendreTwist_le：[^75] —— 原特征的扭 L 函数在盒子里的零点所对应的素数的计数为 O(T^(2−2δ))。
- isPolar_of_tendsto：[^65] —— 只要延拓亚纯、远处是变换、每处留数极限对上，就得到 IsPolar。
- hasLaplace_primeRemainder：[^61] —— re s > 2 时 R_q(e^v) 在 s − 1 处的拉普拉斯变换为 (G_q(s)/s − c_q)/(s − 1)。
- analyticAt_logDerivMean_div_of_one_le_re、ofReal_re_logDerivMean_one：[^76] —— F 在 1 处解析、F(1) = 0。
- tendsto_logDerivMean_residue：[^77] —— G_q 在各极点的留数极限，即特征解析阶之差除以 φ(q) 与 s(1−s)。
- LFunction_ne_zero_of_one_le_re、LFunctionTrivChar₁_apply_one_ne_zero、entireL_ne_zero_iff：[^78] —— L 函数在 re s ≥ 1 上无零点及各情形衔接。
- Data / Data.x、Data.x₁、Data.logB、Data.m：见上层摘要 New.Parameters；Data 结构本身源码未在本块展开，只按文档串描述其携带的条件。

### 辅助命题：参数 P 的域 K 与数据 D 的对数正性

**陈述**：
（a）K = P.K := QuadField P.d，即虚二次域 ℚ(i√d)，作为 ℂ 的中间域；**依据**：[^79]
（b）若 F 有对数下界 e^l，则 F > 0。**依据**：[^80]

（这两条是记号与一行技术事实，不承载证明思路。）

### 核心命题：New.Data.primeRemainder_le（把大余项压成两项加误差）

**陈述**：设 q₀ = P.q₀，d = P.d，容许数据 D : Data P 带尺度 x、x₁、b（log b = D.logB）和整数 m ∈ [√x, 2√x]，则
R_{q₀}(x) ≤ φ(q₀)·(log b)^6 / m + |R_{q₀}(x₁)| + log b·|R₁(x₁)|。

**作用**：把「x 尺度上的加权素数余项」用「两处切断点的余项绝对值」与一个显式主项控制，是单侧界中主不等式转化为可估计量的枢纽。

**依据**：[^81]

**证明骨架**：
1. 由 Data 自带对数界得 log b > 0，并得 #Φ_a ≤ #Φ_b·log b、二者皆正。**依据**：[^82]
2. 由星形不等式 star_inequality 得 m·totalRemainder ≤ φ(q₀)·#Φ_a·a·(log b)^5（取 f = φ(q₀)·#Φ_a）。**依据**：[^83]
3. 把以上数据喂给素余项两切点恒等式界的引理。**依据**：[^84]

### 辅助命题：New.eventually_exists_data_scales

**陈述**：设 0 < ε < 1/100。则对充分大的整数 x 存在容许数据 D : Data P，使 D.x = x、log b ≤ 2 x^ε、√x ≤ D.m、x^(ε/12) ≤ log x₁。

**作用**：为主不等式提供尺度选择——保证后面的余项估计「够细」（m 足够大、x₁ 足够大）。

**依据**：[^85]

### 核心命题：New.eventually_abs_primeRemainder_exp_le（指数尺度上的余项小）

**陈述**：设 ε > 0，d = P.d 与 q₀ = P.q₀ 互素。则对充分大的整数 x，对一切 l ≥ x^(ε/12)，有 |R_{q₀}(e^l)| ≤ x^(-2) 且 |R₁(e^l)| ≤ x^(-2)。

**作用**：正是上一条中两个误差项在 l = log x₁ 时的大小控制，由素数定理给出。

**依据**：[^86]

**证明骨架**：取 B ≥ 24/ε，则 l ≥ x^(ε/12) 蕴含 1/l^B ≤ x^(-(ε/12)B) ≤ x^(-2)，接上素数定理给出的 O(1/l^B) 界。（该条由素数定理的标准界直接推出，本节源码不单列引理，故不指行号）

### 权重 λ 的定义：New.lambdaKResidueClass

**陈述**：λ(n) = 1_{n ≡ 1 mod q}·(Λ(n)(1 − χ_K(n)))，其中 χ_K = (·/d) 为 Legendre 符号。**作用**：R_q 中被求和的权重。**依据**：[^87]

### 辅助命题：New.abs_primeRemainder_sub_le（余项随尺度的连续性）

**陈述**：设 1 ≤ y ≤ z，则 |R_q(z) − R_q(y)| ≤ 13(z − y)/y。

**作用**：把 y、z 两处余项之差压到相对尺度变化，供切点之间的过渡使用。

**依据**：[^88]

**证明骨架**：先由已知界得 ≤ 13·log(z/y)，再用 log t ≤ t − 1 得 ≤ 13(z/y − 1) = 13(z − y)/y。（该条为初等不等式推导：log t ≤ t − 1，无需引用源码声明）

### 分类标注

- New.IsPolar —— [脚手架·保留]，全块的中心定义。**依据**：[^59]
- New.isPolar_primeRemainder —— [核心命题]。**依据**：[^60]
- New.zero_density_legendreTwist —— [核心命题]。**依据**：[^70]
- New.analyticAt_entireL、New.entireL_ne_zero、New.analyticOrderAt_entireL_ne_top —— [黑盒·保留]（L 函数的三大标准事实，后文当作已知）。**依据**：[^89]
- New.IsBadPrime —— [脚手架·保留]（只服务于 zero_density_legendreTwist 的定义）。
- New.lambdaKResidueClass —— [脚手架·保留]（R_q 的权重记号）。**依据**：[^87]
- New.Parameters.K —— [脚手架·可删]（一行 abbrev，只在记号上出现）。
- New.Data.HasLogBound.pos —— [脚手架·可删]（一行技术引理，已折叠进 primeRemainder_le 的证明骨架）。
- New.Data.primeRemainder_le、New.eventually_exists_data_scales、New.eventually_abs_primeRemainder_exp_le —— [核心命题]（单侧界主链条的三步）。
- New.abs_primeRemainder_sub_le —— [辅助命题·保留]（余项在尺度上的连续性）。

**本块读不通处**：无。

<!-- block L03_IsPolar | level 3 | purity 9度 | verify PASS -->

纯度：9度

## 素数定理余项的 Laplace 变换、留数与主不等式：这一块的声明大多彼此无关，是四条线——(1) 由部分分式展开的留数极限证明 IsPolar；(2) 二次扭 L 函数在方框中的零点计数；(3) 约化数据 Data 的构造与主不等式 m·R ≤ f·a·(log b)^5；(4) 模 q 余 1 类中加权素数定理的解析输入。

### 主定理一：由留数极限得到 IsPolar
**陈述**：设 Φ 在开半平面 Re s > 0 上亚纯；对每个 Re s > 2 的 s，v ↦ E(v) 在 s - 1 处的 Laplace 变换（带绝对收敛）等于 Φ(s)；并且对每个 Re ρ > 0，当 z → ρ（去心）时有 (z - ρ)Φ(z) → r(ρ)。则 E、r 满足 IsPolar：Φ 在 Re s > 0 上只有至多一阶的极点，且 Φ 在每个 ρ（Re ρ > 0）处的留数恰为 r(ρ)。
**作用**：把「函数方程/部分分式给出的留数」转化成 IsPolar 契约，从而把整条素数定理的主项计算与解析延拓脱钩。证明只用两件事：带极限的一阶极点处留数即极限（Tau Ceti 留数 API），以及重数 ≥ -1 时按「是极点/不是极点」分情况。
**依据**：[^90]
**删去了** TauCeti.HasLaplace 的封闭性（cexp_mul_smul）与 funext 逐点化简的细节，理由：属机械改写，不影响命题内容。**依据**：[^90]

### 主定理二：二次扭在方框中的零点只有 O(T^(2-2δ)) 个
**陈述**：设 ψ 本原模 M，δ > 0，H 为实数。则存在常数 C，使对充分大的 T，满足 d ≡ 7 mod 8、gcd(d, M) = 1、M d ≤ T²、且扭特征 ψ (·/d) 的 L 函数在 Re s ≥ 1/2 + 9δ、|Im s| ≤ H 中有零点的素数 d ≤ ⌊T²⌋ 的个数不超过 C T^(2 - 2δ)。证据链：每个这样的 d 使 Gaussian theta 尾积分 > T^(3δ)，而这些积分之和 ≪ T^(2+δ)。
**作用**：这是 S15 中「短特征和在零点附近不消失」一类估计的来源；这里只要知道结论即可，机制是 Theta 尾积分的大值点稀薄。
**依据**：[^91]
**删去了** 证明内部对 j（扭的奇偶，由 ψ 的奇偶决定、与 d 无关）、逐系数展开 ψ.legendreTwist d n = ψ n · Jacobi(-d | ordCompl[2] n)、以及 card_nsmul_le_sum 与 T^(3δ) 消去的细节，理由：都是技术步骤，主线是「每个坏素数给 T^(3δ) 的尾积分，总和 ≪ T^(2+δ)」。**依据**：[^91]

### 主定理三：主不等式 m · R ≤ f · a · (log b)^5
**陈述**：对参数 P（q₀ 是 18480 的倍数，d ≡ q₀/2 - 1 mod q₀ 为素数）与满足 (log b)^100 ≤ x、x^1000 ≤ x₁、x₁^100 ≤ b、log log b ≥ 100·P.constantBound 的数据 D，有

m · totalRemainder ≤ f · a · (log b)^5，

其中 f 是 E 的无限位个数，a = x·b（长阶）。
**作用**：主定理的主项与误差对比；m 是提升次数（约 √x），R 是总余项，右侧的 (log b)^5 来自「每覆盖一维的误差 2·errorUnit ≪ log b·errorUnit 乘上足够窄的几何因子」。
**依据**：[^92]
**删去了** 选取短整形式的独立像、余体积上界 CovolumeLe y (n·logNormBound)、指标上界 IndexLe y (targetDim·indexBudgetPerDim)、以及 4/b² ≤ 1/8、log(1+2b²) ≤ (9/4)log b、56 ≤ log b 等数值细节，理由：这些是把 integral_forms_long 的几何下界与 enough_forms 的平移预算对齐的技术步骤；主线是「许多短独立格向量的余体积×指标与积分下界比较」。**依据**：[^92]

### 主定理四：模 q 余 1 类中的加权素数定理
**陈述**：设 d 为奇素数，gcd(q, d) = 1，λ(n) = Λ(n)(1 - (n/d)) 于 n ≡ 1 mod q、否则 0，R_q(y) = ∑_{n ≤ y} λ(n)(1/n - 1/y) - log y/φ(q) - c_q（c_q = Re G_q(1)）。则对任意自然数 B，当 v → ∞ 时 |R_q(e^v)| ≤ v^(-B)。
**作用**：这是该块中唯一的内存主结论——由变换 (G_q(s)/s - G_q(1))/(s - 1) 经 Tauber 型定理得到；是通向素数定理的最后一步。
**依据**：[^93]
**删去了** 其中「该估计也可由 Siegel–Walfisz 定理得出」一句保留在 Lean 文档串样中，不再重复；证明中 F := G_q(s)/s 与 eventually_abs_le_inv_pow_of_transform 的接口在这里只作黑盒。**依据**：[^93]

### 支撑核心命题

#### 二次扭 L 函数的零点 ⇔ 素数条件：IsPrimeWithTwistZero
**陈述**：d 是素数，且 L(s, ψ(·/d)) 在 Re s ≥ β、|Im s| ≤ H 中有一个零点。
**作用**：把上面计数定理里「坏的 d」这个谓词固定为结构。
**依据**：[^94]

#### Legendre 扭 = 特征乘以 Legendre 符号（提升到层 M·d）
**陈述**：χ.legendreTwist d = changeLevel(χ) · changeLevel(χ_K)，二者都在模 M·d 的层上。
**作用**：扭特征的系数分解，支撑逐系数展开 Jacobi 符号。
**依据**：[^95]

#### 每个模 N 的特征都由一个本原特征诱导
**陈述**：存在 M ∣ N、M ≥ 1 与本原模 M 特征 ψ，使 changeLevel_{M→N}(ψ) = χ。
**作用**：把一般特征化为本原特征，使零点与扭的讨论可只对本原特征进行。
**依据**：[^96]

#### G_q(s)/s 在 Re s ≥ 1 处解析
**陈述**：1 ≤ Re s 时 z ↦ G_q(z)/z 在 s 处解析。
**作用**：为 ofReal_re_logDerivMean_one 提供连续性，也保证 Tauber 接口的解析输入。
**依据**：[^97]

#### 余项的 Laplace 变换
**陈述**：奇素数 d、gcd(q,d) = 1、Re s > 1 时，v ↦ R_q(e^v) 在 s - 1 处的 Laplace 变换为 ((G_q(s)/s) - Re G_q(1))/(s - 1)。
**作用**：Tauber 定理的唯一输入；由 λ 的 L 级数与正规化 Riesz 余项的变换得到。
**依据**：[^98]

#### G_q(1) 是实数
**陈述**：d 为奇素数、gcd(q,d) = 1 时 G_q(1) 为实数，即 Re G_q(1) = G_q(1)。
**作用**：使变换公式中减去常数 c_q 后仍为实值积分，从而能接上 Tauber 接口。
**依据**：[^99]

#### ρ 处的留数公式
**陈述**：ρ ≠ 0, 1 时，(z - ρ)(G_q(z)/z - κ)/(z - 1) 的极限为 −(∑_ψ (ord_ρ E_ψ − ord_ρ E_{ψχ_K}))/(φ(q)·ρ(1-ρ))，即至多一阶极点，留数如上。
**作用**：为 IsPolar 提供 r(ρ)；是 Φ 的极点分析。
**依据**：[^100]

#### 余项的局部 Hölder 型增量界
**陈述**：1 ≤ y ≤ z 时 |R_q(z) - R_q(y)| ≤ 13 log(z/y)。
**作用**：Tauber 接口所需的局部增量控制；由 |countError| ≪ t 积分得到。
**依据**：[^101]

#### 约化数据的存在性
**陈述**：0 < ε < 1/100 时，对充分大的整数 x 存在 D : Data P，满足 natX = x、natX₁ = ⌊exp(x^(ε/6))⌋、natB = min{b : q₁ x₁ ∣ b 且 exp(x^ε) < b}、m = min{2^j : 2^j ≥ √x}、r = min{3^j : 3^j ≥ x^5}、x^(ε/6) - 1 ≤ logX₁、logB ∈ [x^ε, x^ε+1]。
**作用**：把 Data 结构的所有技术假设（尺度层级、稀疏无限位集、级素数、N = π_N·π̄_N 等）一次性兑现。
**依据**：[^102]

### 定义与记号

- New.chiK：[^103] —— Legendre 符号 (·/d) 作为整数值模 d 特征；d ≡ 3 mod 4 时即虚二次域 K = ℚ(√−d) 的特征。
- New.QuadField：[^104] —— ℂ 中由 i√d 生成的中间域 ℚ(i√d)，即 K = ℚ(√−d)。
- New.Data.x、New.Data.b、New.Data.f、New.Data.a：[^105]、[^106]、[^107]、[^108] —— x = exp logX、b = exp logB、f = E 的无限位数、a = x·b（长阶）。

### 黑盒清单
- New.Data：[^109] —— 约化数据：尺度 x, x₁, b 与其日志满足 (log b)^100 ≤ x ≤ x₁^... 的层级链，m ∈ [√x, 2√x]、r ∈ [x^5, 3x^5]、2^s = m^22，b-位集合 ≡ -1 mod q₀ 且稀疏够大，级素数 p₀, p₁ ≡ 1 mod q₂²、N ≡ 1 mod q₂²，p₀p₁ = πᾱ 于 K、N = ππ̄ 于 E。读者只需知道它成立。
- New.abbrev（AddObj）：[^110] —— 概形上的交换加法群对象。
- New.abbrev（IsIsogeny）：[^111] —— 有限、平坦、满的加法同态。
- New.abbrev（IsFullRankLattice）：[^112] —— 离散且实张成 V 的 ℤ-子模。

### 脚手架·可删
- 上面三个 class abbrev（AddObj、IsIsogeny、IsFullRankLattice）：[^110]、[^111]、[^112] —— 属于层论/Shimura 曲线部分（奇怪的是它们出现在本块中），与本块的解析主线无关，对读者理解素数定理没有帮助；但**不建议删**成要检查其他文件使用情况——它并非本块的内容。

**本块读不通处**：New.Data 的拓扑层（x₁^100 ≤ b 与 (log x₁)^6 ≤ log b 两个条件、以及 m、r 分别落在 [√x, 2√x] 与 [x^5, 3x^5]）与主不等式 m·R ≤ f·a·(log b)^5 的目标之间有连接，但 Data 与 EnoughForms 之间的引入关系（D.enough_forms 的具体含义）不在本块的 Lean 源码中给出，无法给出足够数学上的解释。另有：block 内声明明显分属多个源文件（EntireLFunction、QuadraticTwist、ZeroSymmetry、ImaginaryQuadraticField、AbelianScheme、AppellHumbertData、AdmissibleData、MainInequality、PrimeError、PrimeNumberTheorem），块上下文未说明这些声明之间的依赖关系，可能只是自动分批的产物——本块内引用关系只能照实记录。

<!-- block L04_isPolar_of_tendsto | level 4 | purity 9度 | verify PASS -->

纯度：9度

## 素数定理的一条 Tauberian 推论：用本原特征零点处的 theta 尾部与围道法，把加权素数余项压到任意多项式幂

### New.eventually_abs_le_inv_pow_of_transform  [核心命题]

**陈述**：设 R : ℝ → ℝ 可测，并满足只对长度不超过 1 的步检验的 Lipschitz 条件：当 0 ≤ u ≤ v ≤ u + 1 时 |R v - R u| ≤ L (v - u)（L 为常数）。设 F 在 ℂ 上取值，且对 re s > 2，
(F s - F 1)/(s - 1) = ∫_0^∞ R(v) exp((1 - s) v) dv。
再设存在常数 A，使得对充分大的 l，F 在区域 re s ≥ 1 - l^(-A)、‖s‖ ≤ exp l 上处处可微且 ‖F s‖ ≤ l^A。则对任意自然数 B，存在常数，使得对充分大的 u，有
|R(u)| ≤ u^(-B)。

**作用**：整块的技术核心。它把"F 在 1 附近一狭条内全纯且有中等增长"翻译成"R 在无穷远处比任意多项式都快地衰减"。

**依据**：[^113]

**重述思路**（按 F 在 1 + H 的差商除以 H 后的值作比较，两端都小于 u^(-(B+1))）：
取 l = (2B + 5) log u，k = ⌊u^(2B+4)⌋，H = (k + 1)/u，于是 Gamma 型密度(-H)^k H/k! 的均值为 u、标准差 u/√(k+1) ≤ u^(-(B+1))。比较对象 coeff = (-H)^k H/k! * (k 阶导数 of 差商 F 在 1 + H 的值)。其一，与 R(u) 的差由 1-步 Lipschitz 条件（延拓到一般步长）经 Taylor 余项估计得 ≤ L/u^(B+1)；其二，coeff 本身由以 1 + H 为心、半径 H + 1/l^A 的闭球落在 F 的全纯区内，经 Cauchy 估计得 ≤ 1/u^(B+1)。三角不等式给出 |R u| ≤ (1 + L)/u / u^B，再取 u ≥ L + 8 即得。

### New.exists_prime_modEq_one_log_mem  [核心命题]

**陈述**：固定 M ≠ 0 与 A。对充分大的 W 成立：对任意自然数 k > 1 满足 M^k ≤ W^A，以及对任意实数 U ∈ [W, W^A]，都存在素数 p，使得 p ≡ 1 (mod M^k) 且 U ≤ log p ≤ U + W。

**作用**：在"够长的对数窗口内必有一素数落在 1 mod M^k"这一形式下，给出后续构造所需的素数存在性；源码注明它由 Siegel–Walfisz 定理可得，但这里用 Newman 围道法直接证明。

**依据**：[^114]

**重述思路**：反证法。令 q = M^k，取 a(n) 为 n ≡ 1 mod q 的示性函数，
F(z) = (1 - z ∑_χ (entireL χ)'/entireL χ (1 + z)) / φ(q)，在 ‖z‖ ≤ 1/X 上 ‖F‖ ≤ 2（零自由区给出每个 z * logDeriv 的模 ≤ 1）。若窗口内无素数，则令
G(z) = (F z - z ∑_{n < e^U} a(n) n^(-(1+z))) / exp(2 - U z - X (1 + X z)²/4)，
在圆周 ‖z‖ = 1/X 上由"类中非素数上的 Λ 不超过全部非素数的 Λ"得到 ‖G‖ ≤ 3U；最大模原理推出 ‖G 0‖ ≤ 3U，而 ‖G 0‖ = exp(X/4)/(exp 2 * φ(q))，在 X 取得足够大（使 3 U φ(q) exp 2 ≤ 3 X^(4A) exp 2 < exp(X/4)）时矛盾。

### New.eventually_rpow_lt_quadraticTwistGaussianThetaTailIntegral  [核心命题]

**陈述**：设 δ > 0、H 为实数。对充分大的 T：只要 q ≠ 0，χ 为模 q 的本原非主特征且 χ(-1) = (-1)^j（j ∈ {0,1}），q ≤ T²，s 满足 re s ≥ 1/2 + 9δ、|im s| ≤ H 且 χ.LFunction s = 0，就有
T^(3δ) < quadraticTwistGaussianThetaTailIntegral j (χ ·) T。

**作用**：核心的"零点 ⇒ theta 尾部很大"定量断言，是把零点与其反身 theta 级数的尾部联系起来的一步。

**依据**：[^115]

**重述思路**：零点处光滑化误差恰为 -Γ_j(s)²，而在固定盒 [1/2, 1] × [-H, H] 上 ‖gaussianMellin j s‖ 有正下界 c，三线估计给出 ‖·‖² ≤ C (max 1 θ_T)^(2(1-w)) T^(-w)，其中 w = (re s - 1/2)/(1/2)。由 re s ≥ 1/2 + 9δ 得 w ≥ 6δ；若 θ_T ≤ T^(3δ)，则指数 6δ(1 - w) - w ≤ -(6δ)²，从而 c² ≤ C T^(-(6δ)²)，在 T 充分大（使 C T^(-(6δ)²) < c²）时矛盾。

### New.eventually_norm_logDerivMean_div_le  [核心命题]

**陈述**：设 d 为素数、q ≠ 0，G_q 为 L(s, ψ(·/d))/L(s, ψ) 的对数导数在模 q 特征上的平均再减 1/φ(q)（主特征的 L 函数乘 s - 1）。则对充分大的 l，对一切满足 re s ≥ 1 - l^(-26) 与 ‖s‖ ≤ exp l 的 s，函数 z ↦ G_q(z)/z 在 s 可微且 ‖G_q(s)/s‖ ≤ l^26。

**作用**：提供 New.eventually_abs_le_inv_pow_of_transform 所需的"F 在 1 附近全纯且至多多项式增长"这一前提，其中 F = G_q(z)/z。

**依据**：[^116]

**重述思路**：先对每个 ψ（含其 Legendre 扭）用 L 函数的经典零自由区：在 re s ≥ 1 - 1/l^25、‖s‖ ≤ exp l 上 entireL 不为零且其对数导数模 ≤ 2 l^25；多留一个幂次（26 而非 25）吸收常数。可微性由解析性（各 L 函数非零、s ≠ 0）给出，范数估计 (4 l^25 + 1)/(1/2) ≤ 10 l^25 ≤ l^26 用到 s ≠ 0 与 l ≥ 10。

### New.primeRemainder_eq_normalized_rieszSum  [核心命题]

**陈述**：对 y > 0，R_q(y) = rieszSum(λ)(y)/y - (φ(q))^(-1) log y - re G_q(1)，其中 λ(n) = lambdaKResidueClass d q n。

**作用**：把离散余项换成"正规化一阶 Riesz 和减对数主项减常数"，是后面把它写成计数误差积分的关键改写。

**依据**：[^117]

### New.LSeriesHasSum_lambdaKResidueClass  [核心命题]

**陈述**：设 d 为奇素数且与 q ≥ 1 互素。对 re s > 1，∑ λ(n) n^(-s) 绝对收敛到
s/(φ(q)(s - 1)) + G_q(s)。

**作用**：给出权重 λ 的 Dirichlet 级数的显式值，是 Laplace 变换公式的来源。

**依据**：[^118]

**重述思路**：在模 q 特征上作正交分解 λ = φ(q)^(-1) ∑_ψ (ψΛ - ψχ_KΛ)，再用"von Mangoldt 的扭 L 级数对数为 -E_χ'/E_χ"逐项相减。由于 ψχ_K 必非主特征，整个和里只有一项 1/(s - 1)，系数除以 φ(q) 后即得 s/(φ(q)(s-1)) 中的极点项。

### New.integral_primeRemainder  [核心命题]

**陈述**：d 为奇素数、与 q ≥ 1 互素，re s > 1。则
∫_0^∞ R_q(e^v) exp((1 - s) v) dv = (G_q(s)/s - re G_q(1))/(s - 1)。

**作用**：正是 Tauberian 定理的前提 h_transform，以 F = G_q(z)/z 对应，于是 Tauberian 定理直接给出 R_q(e^u) 的任意幂衰减。

**依据**：[^119]

### New.tendsto_sub_mul_logDerivMean  [核心命题（用于残数控制）]

**陈述**：对任意 ρ ∈ ℂ，当 z → ρ（z ≠ ρ）时，
(z - ρ) G_q(z) → (∑_ψ (ord_ρ E_{ψχ_K} - ord_ρ E_ψ)) / φ(q)，
其中 ord_ρ 为解析零点阶，主特征对应的 E 乘了 s - 1。

**作用**：说明 G_q 在 ρ 处至多一阶极点，且其（平均）留数恰是带符号零点重数的平均；这是"减去极点主项后仍全纯且有界"的依据。

**依据**：[^120]

### New.primeRemainder_eq_integral_countError_sub  [核心命题]

**陈述**：对 y ≥ 1，R_q(y) = ∫_1^y 𝓔_q(t) t^(-2) dt - re G_q(1)，其中 𝓔_q(t) = countError d q t = ∑_{n ≤ t} λ(n) - t/φ(q)。

**作用**：把余项写成计数误差质函数 t^(-2) 的积分，从而可用对 𝓔_q 的逐点界与可积性推出 R_q 的对数-Lipschitz 性与绝对界。

**依据**：[^121]

### New.covolumeLe_of_normSqAt_le  [核心命题（几何侧）]

**陈述**：设 z : Fin n → V，若每个 z_i 在每个复共轭自同构 σ 下的扭内积范数平方 ‖Θ₁ z_i‖_σ² 都 ≤ exp h，则族 z 的协体积不超过 n h（即对每个 σ，关于有理 Gram 矩阵的成员内积矩阵的行列式绝对值 ≤ exp (n h)）。

**作用**：把逐向量的高度估计累加成整族的协体积估计。

**依据**：[^122]

**重述思路**：在正定 Gram 矩阵下对对角元求和（Matrix.covolumeLE_sum_of_forall_norm_diag_le）。

### 定义层（符号表，保留以便阅读）

- **New.Core.numInfPlaces**：数域 K 的无限位个数 card (InfinitePlace K)。[^123]
- **New.Parameters.logLevelMin**：N₋ 的对数，logLevelMin = m * (∑_τ log (κ τ))/numInfPlaces + (m - 1) log(M * rd_E / 2π) - (15/2) log b，即 N₋ = κ̄^m (M rd_E/2π)^(m-1) b^(-15/2) 的对数。[^124]
- **New.Data.weight**：由尺度与 b-位集确定的权重 κ(τ) = P.placeWeight bPlaces natX natX₁ natB。[^125]
- **New.Data.x₁**：第二个截断，实数 exp logX₁。[^126]
- **New.Data.E**：E = K(ζ)，ζ 为 q₁ 次本原单位根；定义取 P.E towerExp。[^127]
- **New.Data.q₁**：q₁ = 3 l₀ m^22 q₀ = P.q₁ towerExp。[^128]
- **New.Data.k**：源的秩 k = r + 1 - m（不截断）。[^129]
- **New.Data.t**：t = 5 r，相邻秩相差 t + 1。[^130]
- **New.Data.M**：主层 M = p₀ p₁。[^131]
- **New.Data.errorUnit**：损失单元 f a log³ b。[^132]
- **New.Data.spaceW**：秩 r 的对角 Hermite 空间 W_j，对角元为 D.signsW j。[^133]
- **New.FinComplexSpace**：有限维复赋范空间类型类。[^134]
- **New.RealComplexForm**：V →L[ℝ] V →L[ℂ] ℂ，对第一变元实线性、第二变元复线性的连续复值型。[^135]

### 黑盒清单

- **New.analyticAt_logDerivMean_of_one_le_re**：[^136] —— 在 re s ≥ 1 上 G_q 解析（此处各 entireL 不零点，由 entireL_ne_zero 得）。
- **New.abs_countError_le**：[^137] —— 计数误差 |𝓔_q(t)| ≤ 13 t（t ≥ 0），来自 Chebyshev 型界 ∑_{n ≤ t} Λ(n) ≤ 6t。
- **New.intervalIntegrable_countError_div_sq**：[^138] —— 对 1 ≤ y ≤ z，t ↦ 𝓔_q(t)/t² 在 [y, z] 上可积。
- **New.abs_primeRemainder_exp_sub_le**：[^139] —— 对数坐标下 R_q(exp v) 对 v 是 13-Lipschitz 的。
- **New.isPrimitive_legendreTwist**：[^140] —— 本原特征 ψ 模 M 被奇素数 d 的 Legendre 符号扭后（d ≠ 2，M 与 d 互素）仍本原。
- **New.sum_quadraticTwistGaussianThetaTailIntegral_le**：[^141] —— 对 |α_n| ≤ 1，系数为 c_n = α_n (-v/n°) 的 theta 尾部积分对 v ≤ T² 求和 ≪ T^(2+δ)。
- **New.rpow_div_six_pow_six**：[^142] —— ((x)^(ε/6))^6 = x^ε。

### 删去了与合并

**删去了** 各定义与类型类的"证明要点"一行（均为无证明体的定义），改为符号表条目，理由：对读者理解主线无益，但保留其陈述以便查名。**依据**：[^125]、[^134]
**合并** New.eventually_abs_le_inv_pow_of_transform 与 New.eventually_norm_logDerivMean_div_le 两条写成"前提—结论"的配合关系，理由：后者是前者的实例（F = G_q(z)/z, A = 26）。**依据**：[^116]
**合并** 三条计数误差引理（绝对界、可积性、积分表示）与对数 Lipschitz 引理为黑盒清单条目，理由：它们是 Tauberian 定理与 Laplace 变换之间的技术桥。**依据**：[^121]

**本块读不通处**：New.exists_prime_modEq_one_log_mem 证明中 h_exp 取 exp(X/4)/X^(4A) > 3 exp 2 的最终事件，与 Suffices 中"‖G 0‖ = exp(X/4)/(exp 2 · φ(q))"对照可推出矛盾，但证明里 h_large 一行引用 hU（即 U ≤ X^(2A)）与 hq_cast 的写法需在 Lean 环境中确认，读文本无法完全核实。

<!-- block L05_eventually_abs_le_inv_pow_of_transform | level 5 | purity 9度 | verify PASS -->

纯度：9度

## 带号 Hermitian 空间与 Newman–Tauber 误差估计：从 adèlic 幺正群到 mollifier 误差的三线插值

### 结构扫描

本块四组内容，彼此只通过共用的 L 函数记号相连，不是一条单线证明：

1. **Adèlic 设定**（5 条）：结构 New.Space（带点的 Hermitian 空间）、群 G、幺正群 U，以及由符号向量 s 构造的标准空间 New.signedSpace。它们给出整块中 L 函数所对照的几何对象；源码未说明本例中它与后面解析估计的具体对接。**依据**：[^143]、[^144]、[^145]
2. **Dirichlet L 函数的两个解析事实**（2 条）：对数级数 ∑ χ(n)Λ(n)n^(-s) 的和式，以及对数导数在零点处留数等于零点阶数。它们是后面 G_q 的 logDerivMean 有意义的根基。**依据**：[^146]、[^147]
3. **Tauber 型段的工具链**（4 条）：单位步长 Lipschitz 延拓、Gamma 测度下的 Taylor 系数逼近、最终成立的初等比较、dslope 系数的多项式衰减。**依据**：[^148]
4. **素数定理误差估计链**（余下各条）：固定特征的无零区域、接近 1 的点的一致零点自由与导数界、剩余类 1 上的 Λ 级数求和式、圆周上的 majorant 界、解析性、mollifier 误差的三线插值、Jacobi 符号扭下的 theta 尾积分求和估计。

### 核心命题

#### New.signedSpace（标准空间）

**陈述**：设 E 含本原 5040 阶单位根，s : n → {±1} 为符号向量。则存在 Space E n s，其矩阵 J = diag(s)，且其点 x ∈ GL_n(𝔸) 是对角矩阵，在 s_i = 1 处取值 1、在 s_i = −1 处取值"有限部分范数为 −1"的 idele；x 满足 xᴴ · J · x 在无限位处为 diag(s)、有限位处为 1。也就是说：符号 +1 由 1 承载，符号 −1 由有限部分范数 −1 的 idele 承载，后者的范数恰是 −1，正好抵掉符号。

**作用**：用 NormOne 的 idele 承载负号，使 Levi 型块矩阵 J 在无限位处等于 diag(s)（源码未说明它在主证明中如何被调用）。

**依据**：[^145]

#### New.LSeriesHasSum_mul_vonMangoldt（对数级数）

**陈述**：设 1 < s.re。则 ∑ χ(n)Λ(n)n^(-s) 收敛，且和等于 δ_χ / (s − 1) − (entireL χ)′/(entireL χ)(s)，其中 δ_χ = 1（当 χ 为主特征）或 0；entireL χ 为主特征时取 (s − 1)L(s, χ)。

**作用**：把"Λ 按特征的权"序列的 Dirichlet 级数化为对数导数，供特征正交性把 λ(n) 的级数拆成 L_ψ′/L_ψ 的均值。

**依据**：[^146]

**证明要点**：级数可和性由 LSeriesSummable_twist_vonMangoldt 给出；由 χ 的 L 函数对数导数等于该级数，主特征情形多出一个 1/(s − 1)，直接用 field 化简。**依据**：[^146]

#### New.tendsto_sub_mul_logDeriv_entireL_analyticOrderNatAt（零点处的留数 = 阶数）

**陈述**：对任意 s，z → s（z ≠ s）时，(z − s)·(entireL χ)′/(entireL χ)(z) → ord_s(entireL χ)，这里 ord_s 是零点阶数（作为自然数）。

**作用**：这是留数定理在这一层的型式，使后面所有"logDeriv 在零点附近的主部 = k/(z − s)"成为可以直接使用的语言。

**依据**：[^147]

**证明要点**：entireL χ 在整个复平面解析，故子纯函数的 meromorphicOrderAt 等于解析阶数；再由 Tau Ceti 的 residue_logDeriv_eq_meromorphicOrderAt 与 tendsto_sub_mul_nhds_residue 得结论。**依据**：[^147]

#### New.abs_sub_le_of_unit_steps（步长 Lipschitz 延拓）

**陈述**：若 R 在所有长度 ≤ 1 的区间上满足 |R(v) − R(u)| ≤ L(v − u)，则 R 在 [0, ∞) 上以常数 L 为 Lipschitz（u、v ≥ 0 时 |R(v) − R(u)| ≤ L|v − u|）。

**作用**：把"每走一步变化不超过 L 倍步长"这种离散条件升级成连续 Lipschitz 性，供下一步的 Gamma 测度积分估计使用。

**依据**：[^149]

#### New.norm_taylorCoeff_transform_sub_le_of_lipschitz（Gamma 测度下的 Taylor 逼近）

**陈述**：设 R 在 [0, ∞) 上 L-Lipschitz、可测，Φ 是它的 Laplace 型变换 Φ(s) = ∫₀^∞ R(v)e^((1−s)v)dv（re s > 2）。对 u > 0、H = (k + 1)/u > 1，有
‖(−H)^k H Φ^(k)(1 + H)/k! − R(u)‖ ≤ L·u/√(k + 1)。
即归一化 Taylor 系数与 R(u) 的偏差不超过"Lipschitz 常数 × u × (k + 1)^(−1/2)"，其中 u/√(k+1) 正是 Gamma 分布的标准差。

**作用**：这是 Tauber 型的核心：Laplace 逆变换的高阶导数值在最优尺度 H = (k+1)/u 上逼近原函数，误差呈随机变量的方差量级。

**依据**：[^150]

**证明要点**：先用 Lipschitz 性得到 R 的指数增长 |R(v)| ≤ (|R(0)| + L)e^v，保证积分绝对收敛；再借 taylorCoeff_transform_eq_integral_gammaMeasure 把左边写成 Gamma 测度下的积分减 R(u)，套 Tau Ceti 的 norm_integral_gammaMeasure_sub_le；最后用均值 (k + 1)/H = u 与宽度 √(k + 1)/H = u/√(k + 1) 得结论。**依据**：[^150]

#### New.norm_taylorCoeff_dslope_le_inv_pow（dslope 系数的多项式衰减）

**陈述**：设 u > 0、l ≥ 1、H = (k + 1)/u > 1、4H ≤ u^(2B + 5)、l^(2A) ≤ u、u^(3B + 7) ≤ exp(√u/2)。设 F 在以 1 + H 为心、半径 H + l^(−A) 的圆盘上逐点可微且 ‖F‖ ≤ l^A。则
‖(−H)^k H (dslope F 1)^(k)(1 + H)/k!‖ ≤ u^(−(B + 1))。

**作用**：把上一条对"满足 Lipschitz 的 R"的误差，搬到 holomorphic 的 F 上：（源码未说明 norm_taylorCoeff_dslope_le 的精确陈述，此处只说增益的形式）增益来自 dslope F 1 在 1 + H 处的归一化 Taylor 系数估计，而衰减率 exp(−u/(2 l^A)) ≤ exp(−√u/2) 由 l^A ≤ √u 换来，最后用 u^(2A) ≤ u 与 4H ≤ u^(2B+5) 凑出 u^(−(B+1))。

**依据**：[^148]

#### New.eventually_norm_logDeriv_entireL_le（固定特征的无零区域）

**陈述**：固定模 N 的特征 χ。当 l → ∞ 时，对 re s ≥ 1 − l^(−25)、|s| ≤ e^l 的每个 s，有 entireL χ(s) ≠ 0 且 |(entireL χ)′/(entireL χ)(s)| ≤ 2l^25。

**作用**：这是本块对 GRH 框架的"无条件输入"：固定水平上的经典（de la Vallée Poussin 型）零点自由区域只在这里出现一次，之后所有"一致"版本都从它推出。

**依据**：[^151]

**证明要点**：只需在 l ≥ 10^10 且 1/l 足够小、使 Tau Ceti 的 eventually_le_norm_regularL χ 成立之后，直接套 norm_logDeriv_entireL_le（用 e^l ≥ 1 + l）。**依据**：[^151]

#### New.eventually_norm_logDeriv_entireL_le_near_one（分解模下的点一致界）

**陈述**：固定 A : ℕ 与 M ≠ 0。当 X → ∞ 时，对一切 k : ℕ、模 M^k 的特征 χ、满足 |s − 1| ≤ 1/X 的 s，只要 (M)^k ≤ X^A，就有 entireL χ(s) ≠ 0 且 |(entireL χ)′/(entireL χ)(s)| ≤ X。其中 entireL χ 在主特征时是 (s − 1)L(s, χ)。

**作用**：把上一条"遇到无穷时固定 l"的零点自由区域升级为"水平 M^k ≤ X^A、纵坐标 |s| ≤ 1/X 附近"的一致版本；这是后面 G_q 的所有特征 ψ 与全部二次扭 ψ(·/d) 能共享同一界的基础。

**依据**：[^152]

**证明要点**：整个一致性由 Tau Ceti 的 eventually_norm_logDeriv_entireLFunction_le_near_one 提供；本地只需确认若 χ 为主特征，本地 entireL 与 Tau Ceti 的 entireLFunction 一致，再把 min 换成左分量从而得到常数 1 而非 1/min。**依据**：[^152]

#### New.hasSum_residueClass_one（剩余类 1 上的 Λ 级数求和式）

**陈述**：设 0 < re z、q ≥ 1。则 ∑_{n ≡ 1 mod q} Λ(n)/n^(1+z) 收敛，和为
(1 − z·∑_χ (entireL χ)′/(entireL χ)(1 + z)) / φ(q) / z，
其中 entireL χ 是去掉极点后的 L(s, χ)。

**作用**：这是用特征正交性把"某剩余类的 Λ 和"展开为 φ(q) 个 L 函数对数导数之和的经典公式，且右端正是后面的 logDerivMean 乘以 z 的倒数。

**依据**：[^153]

**证明要点**：(1) 特征正交性：剩余类 1 的指示函数 = φ(q)^(−1) ∑_χ χ(n)；(2) 套 New.LSeriesHasSum_mul_vonMangoldt 对每个 χ 求和；(3) 用 φ(q)^(−1) 乘出来，主特征的 1/z 项与 1/z 合并后得到上面的式子。**依据**：[^153]

#### New.norm_one_sub_mul_sum_div_totient_le（特征和的平凡界）

**陈述**：设 z : ℂ、c : 模 q 的特征 → ℂ，若对每个 χ 都有 |z·c(χ)| ≤ 1，则 |1 − z·∑_χ c(χ)|/φ(q) ≤ 2。

**作用**：后面 G_q(s) = (1 − z∑_ψ (logDeriv L_ψ′ − logDeriv L_ψ))/φ(q) 的一步平凡界，说明所有修正项的范数总和至多 2。

**依据**：[^154]

#### New.norm_sub_mul_sum_term_le（圆周上的 majorant 界）

**陈述**：设 a : ℕ → ℝ 非负，F 满足对 re z > 0 有 ∑ a(n)/n^(1+z) = F(z)/z，且在 |z| ≤ 1/X 上 |F| ≤ 2；b 的 Dirichlet 级数在 re = 3/4 处绝对求和为 C ≤ X；设 200 ≤ X、X² ≤ U，且 log n ∈ [U, U + X²] 时 |a(n)| ≤ |b(n)|。则对 |z| = 1/X，
|F(z) − z·∑_{n < e^U} a(n)/n^(1+z)| ≤ exp(E)·3U，E := Re(2 − Uz − (1/4)X(1 + Xz)²)。

**作用**：Newman 方法中"在圆周 |z| = 1/X 上把 F 与截断和 P 分开"的那一步：把 F 减去截断和换成平凡项乘 exp(E) 的指数因子，截断误差被指数因子吸收。

**依据**：[^155]

**证明要点**：用高斯平移 t ∈ [0, X]（使得 U + t 落在窗口 [U, U + X²] 内）改写 E ≥ 2 − (U + t)z.re；分 re z ≤ 1/U 与 re z ≥ 1/U：前者逐项用 norm_term_le_exp_mul 把通项放大为 exp(E)(a/|n^w| + |b|)，求和后用 |F| ≤ 2 与 ‖z‖ ≤ 1/200 吸收；后者区分为专门的子引理 norm_sub_mul_sum_term_le_of_inv_le_re。**依据**：[^155]

#### New.analyticOnNhd_sub_mul_sum_term（Newman 函数的解析性）

**陈述**：设 q ≥ 1、N : ℕ、r > 0，且在 |z| ≤ r 上所有 entireL χ(1 + z) 都不为零。则
z ↦ (1 − z∑_χ L_χ′/L_χ(1 + z))/φ(q) − z∑_{n < N} Λ_{1 mod q}(n)/n^(1+z)
在圆盘 |z| ≤ r 上解析。

**作用**：保证下一条三线插值作用在解析函数上（插值引理要求函数在闭竖带上解析且有界）。

**依据**：[^156]

**证明要点**：由 fun_prop 完成，关键是 logDeriv 在零点避开处解析，通项在 1 + z 处解析可由 hasDerivAt_term 得到。**依据**：[^156]

#### New.norm_mollified_error_le_three_lines（mollifier 误差的三线插值）

**陈述**：存在常数 C > 0（只依赖 Gauss 权重的奇偶性 j），使得对任意 T > 0、q ≥ 1 且 q ≤ T²、模 q 的**本原非主**特征 χ 满足 χ(−1) = (−1)^j 时，在竖带 1/2 ≤ re s ≤ 2 上处处有
‖Γ_j(s)·L(s, χ)·M_j,χ,T(s) − Γ_j(s)²‖ ≤ C·max(1, J(c, T))^(2(1−w))·T^(−w)，
其中 w = (re s − 1/2)/(3/2)，J(c, T) = quadraticTwistGaussianThetaTailIntegral j (χ·) T 是 theta 尾积分，M_j,χ,T 是 mollifier。

**作用**：本块的主技术定理：在 re s = 1/2 线附近估计 mollified 的 Γ_jL 与 Γ_j² 之差的误差，为后面在 σ > 1/2 上取得指数衰减的界做准备——而这正是"绕过"GRH 所要的：零点在 1/2 处误差被 T^(−w) 控制。

**依据**：[^157]

**证明要点**：五步：(1) 在 re s = 1/2 上用 New.norm_gaussianMellin_mul_LFunction_le 与 ‖M‖ ≤ J 得 |Ψ| ≤ 2B·B + G² ≤ C B²（B = max 1 J）；(2) 在 re s = 2 上用 norm_mul_mollifier_sub_le 得 |Ψ| ≤ 9T^(−1)；(3) 证 Ψ 在闭竖带上解析且有界（G_j L、M、Γ_j 各自可微有界，乘积有界 G₁G₂ + G²）；(4) 若 Φ 在闭竖带解析且有界，则竖带内 norm_le_interp_of_mem_verticalClosedStrip′ 给出两个实数上界的插值；(5) 插值后的指数化简：(C B²)^(1−w) (C T^(−1))^w = C B^(2(1−w)) T^(−w)。**依据**：[^157]

#### New.norm_mul_jacobiSym_le_one（Jacobi 符号扭的平凡界）

**陈述**：任一半赋范环 R（范数一），α : ℕ → R 满足 |α(n)| ≤ 1，则 |α(n)·J(−v | n°)‖ ≤ 1，其中 n° 是 n 的奇数部分。

**作用**：mollifier 的系数 α(n) 乘 Jacobi 符号 (−v/n°) 后仍有范数 ≤ 1，于是对每个 v，前面 theta 尾积分的求和估计可以逐 v 使用同样的界。

**依据**：[^158]

#### New.sum_integral_norm_gaussianThetaSeries_div_le（theta 尾积分之和的估计）

**陈述**：设 j : Fin 2、δ > 0。则存在常数 C，使对一切 T > 0 与一切满足 |α_n| ≤ 1 的复数列 α，有
∑_{v = 1}^{⌊T²⌋} ∫_{1/T}^∞ |θ_v(u)| du/u ≤ C T^(2 + δ)，
其中 θ_v(u) = u^(1/2) ∑_{n ≥ 1} α_n (−v/n°) w(nu)，w 是索引 j 的权重。

**作用**：把 J(c, T) 中一个 v（即一个二次扭中的 d）的贡献换成 v ≤ ⌊T²⌋ 个扭的和，说明"对所有 v 求和"仍被一个固定常数控制。

**依据**：[^159]

**证明要点**：(flag) 由 Cauchy–Schwarz 得 ‖θ_v‖² 之和 ≤ C T²·u^(−2δ)；因为 |v ≤ ⌊T²⌋| 的平方根 ≤ T，故对所有 v 求和 ≤ T√(C T²)(1/T)^(−δ)/δ = (√C/δ) T^(2 + δ)。**依据**：[^159]

#### New.conductor_legendreTwist（Legendre 扭的导子）

**陈述**：设 d 是奇素数（d ≠ 2、Fact d.Prime）、χ 模 N 且 χ 的导子与 d 互素，则 twist 后的 χ·(·/d) 的导子为 N(χ)·d。

**作用**：说明 Legendre 扭把导子放大 d 倍；配合前一条，保证水平 M^k（这里 k = d）满足 eventually_norm_logDeriv_entireL_le_near_one 的假设 (M)^k ≤ X^A。

**依据**：[^160]

**证明要点**：N = 0 平凡；否则用 legendreTwist_eq_mul 把扭写成 χ 与其 Legendre 特征之积，再用 conductor_mul_of_coprime 与二次特征换 level 后的导子为 d 得结论。**依据**：[^160]

#### New.lambdaKResidueClass_nonneg 与 New.lambdaKResidueClass_le_two_mul_vonMangoldt

**陈述**：设 λ(n) = Λ(n)(1 − χ_K(n)) 当 n ≡ 1 mod q、否则为 0。则对一切 n 有 0 ≤ λ(n) ≤ 2Λ(n)。

**作用**：λ 既是 Λ 在剩余类 1 上的非负权，又受 Λ 控制，使后续 Dirichlet 级数在 |z| ≤ 1/X 上的截断与 Cauchy 估计可以通用。

**依据**：[^161]、[^162]

**证明要点**：两条都只用到 one_sub_chiK_mem_Icc 给出的 0 ≤ 1 − χ_K ≤ 2，以及 n ≡ 1 mod q 的指示函数 ≤ 1。**依据**：[^161]、[^162]

#### New.analyticAt_logDerivMean 与 New.analyticAt_logDerivMean_div

**陈述**：设 s 处所有 entireL ψ 与所有 entireL(ψ 扭 d) 都不为零（若 s ≠ 0，商也是），则 logDerivMean d q(s) = (∑_ψ ((logDeriv L_ψ′ − logDeriv L_ψ)(s)) − 1)/φ(q) 在 s 处解析；归一化商 G_q(s)/s = logDerivMean d q s / s 也在 s 处解析。

**作用**：前者是 G_q 的解析性，后者保证在圆周 |z| = 1/X 上用 Cauchy 估计时没有极点。

**依据**：[^163]、[^164]

#### New.sum_Icc_vonMangoldt_le_six_mul（Chebyshev 界）

**陈述**：对 z ≥ 0，∑_{n ≤ z} Λ(n) ≤ 6z。

**作用**：后面对 a(n) 使用 Cauchy/部分求和时需要 Λ 的部分和是 O(z)；常数 6 来自 log 4 + 4 < 6。

**依据**：[^165]

#### New.norm_logDerivMean_le（logDerivMean 的平凡界）

**陈述**：若在 s 处所有 |logDeriv L_ψ| 与 |logDeriv L_ψ′| 都不超过 C，则 |logDerivMean d q s| ≤ 2C + 1；这是因为模 q 恰有 φ(q) 个特征。

**作用**：把 G_q 在 s 处的范数化为 2C + 1；当 C 取 1/X 阶时，它支撑 New.norm_sub_mul_sum_term_le 中"在 |z| ≤ 1/X 上 |F| ≤ 2"的假设。

**依据**：[^166]

### 黑盒清单

- New.Space 与 New.G：[^144]、[^143] —— 带点的 adèlic Hermitian 空间，其点满足 xᴴJx = diag(s)（无限位）与 1（有限位）。
- New.U：[^167] —— GL_n(R) 中 star g · J · g = J 的子群。
- New.chiK_eq_legendreSym：[^168] —— χ_K 逐点等于 Legendre 符号。
- New.norm_mul_moebius_le_one：[^169] —— |c| ≤ 1 时 |cμ| ≤ 1。
- New.exists_pos_le_norm_gaussianMellin：[^170] —— Γ_j 在半平面紧集上 |Γ_j| 有正下界。
- New.eventually_log_pow_le_and_pow_le_exp_sqrt：[^171] —— 对充分大 u，(c log u)^(2A) ≤ u 且 u^j ≤ e^(√u/2)，供 New.norm_taylorCoeff_dslope_le_inv_pow 的假设 h_pow、h_exp 使用。
- New.one_sub_le_re_and_norm_le_of_mem_closedBall：[^172] —— 圆心 1 + H、半径 H + η 的闭圆盘内：re s ≥ 1 − η 且 |s| ≤ 2H + η + 1。
- New.quadraticTwistGaussianThetaTailIntegral_eq_add：[^173] —— 二次扭 theta 尾积分 J(c, T) 等于 c 与 μc 两个 theta 尾积分之和。

### 删去 / 合并清单

**折叠**：New.signedSpace 的 gram_point 证明（simp_all 逐点化简），只保留数学结论"符号 −1 由有限部分范数 −1 抵掉"。**依据**：[^145]

**删除**：New.LSeriesHasSum_mul_vonMangoldt 与 New.tendsto_sub_mul_logDeriv_entireL_analyticOrderNatAt 的证明步骤，只留结论，因为它们是标准的"对数导数 = 负 Dirichlet 级数"与"留数 = 阶数"。**依据**：[^146]、[^147]

**折叠**：New.abs_sub_le_of_unit_steps、New.norm_taylorCoeff_transform_sub_le_of_lipschitz、New.one_sub_le_re_and_norm_le_of_mem_closedBall 三条合成一句"Lipschitz 延拓 → Gamma 测度 Taylor 逼近 → 圆盘内的初等估计"，只保留 New.norm_taylorCoeff_dslope_le_inv_pow 作为可见结论。**依据**：[^149]、[^150]、[^172]

**折叠**：New.norm_one_sub_mul_sum_div_totient_le 与 New.norm_logDerivMean_le 合并成"G_q 的范数 ≤ 2C + 1"。**依据**：[^154]、[^166]

**合并**：New.lambdaKResidueClass_nonneg 与 New.lambdaKResidueClass_le_two_mul_vonMangoldt 合并为"0 ≤ λ(n) ≤ 2Λ(n)"。**依据**：[^161]、[^162]

**合并**：New.analyticAt_logDerivMean 与 New.analyticAt_logDerivMean_div 合并为"G_q 与 G_q/s 在零点回避处解析"。**依据**：[^163]、[^164]

**删除（源码块内重复）**：源码块末尾又出现了一遍 New.analyticOnNhd_sub_mul_sum_term，其 /// 头位于 New 命名空间之外，陈述与前面那一条（这里保留的那条）逐字相同；按文件内顺序，前面那一条的 /// 头是 [^156]。此处只陈述一次。**依据**：[^156]

**保留（黑盒末条）**：New.sum_integral_norm_gaussianThetaSeries_div_le 的 Cauchy–Schwarz 与求和组织不在本层展开，只当黑盒：对所有 v ≤ ⌊T²⌋ 求和 ≤ C T^(2+δ)。**依据**：[^159]

**本块读不通处**：
1. New.norm_sub_mul_sum_term_le 的证明调用了 norm_le_of_term_le_majorant（求和的 majorant 界），该引理未在本块内出现，其陈述属块外；本块只由引用头得到结论本身。
2. New.norm_taylorCoeff_dslope_le_inv_pow 的证明调用 norm_taylorCoeff_dslope_le，该引理未在本块内出现；本块只能从 calc 的第一步反推它的右边是 A_s·(1/l^A) * 4 * l^A * H/(1/l^A) * exp(−((k+1)(1/l^A/(2H))))，精确陈述源码未在本块内说明。
3. 全块未出现任何关于 New.quadraticTwistGaussianThetaTailIntegral 的独立性或收敛性的证明，其定义在块外；本块只用它的可加性与求和估计。
4. 源码块首部的 New.signedSpace 出现在 New 命名空间之外（其后才写 variable {E}、namespace Space），New.Space 的定义在 signedSpace 之后再次出现，源码块的拼接顺序与真实文件行号不一致（同一个 New.analyticOnNhd_sub_mul_sum_term 两次出现即为证据），本译文按块内出现顺序转述，不还原真实文件顺序。

**本块读不通处（汇总）**：见上述 4 点，均与源码块的拼接与块外依赖有关，而非数学内容矛盾。

<!-- block L06_signedSpace | level 6 | purity 9度 | verify PASS -->

纯度：9度

## 阿代尔群、Gaussian 权的 Mellin 型估计、零点自由区与二次扭动的均值定理

整块由五组彼此独立的部件组成：（一）阿代尔环与 unitary 群的顶点定义；（二）Dirichlet theta 函数所用 Gaussian 权 w(z) = z ^ j e^(-π z²) 的 Mellin 变换及其与特征 theta 函数的关系；（三）Taub er 型定理中 Taylor 系数的界；（四）零点自由区中的对数导数估计；（五）二次扭动的抛光因子与 Elliott 型均方估计。主线记号：θ_c(u) = u^(1/2) ∑_n c(n) w(n u)（gaussianThetaSeries），μ̂ 为 Möbius 函数，Γ_j = gaussianMellin j，J(c, T) = quadraticTwistGaussianThetaTailIntegral j c T 为尾部积分。

### 阿代尔侧的定义层

#### New.𝔸、New.Gf、New.GInf 与 New.stdForm —— 群组件的定义（[黑盒·保留]）

**陈述**：

1. 𝔸 E := (InfinitePlace E → ℂ) × 𝔸f E，即 E 的无限位点各取一份 ℂ，与有限阿代尔环做积；当 E 全复时这就是阿代尔环。**依据**：[^174]
2. G_f := U(1) 在 GL n (𝔸f E) 中（J 取单位阵）的酉群，作为子类型，并派生群、拓扑空间、可测空间、Polish 空间与第二可数拓扑。**依据**：[^175]
3. G_∞ := InfinitePlace E → USign s，即每个无限位点各一份复酉群 U(diag s)。**依据**：[^176]
4. stdForm 是在每个无限位点处取 diag(s)、在有限位点处取单位阵的对角阿代尔矩阵。**依据**：[^177]

**作用**：把 G = G_∞ × G_f 及其中标准对角形式化，供后续 unitary 表示论的使用；对本块其余三条数学主线是纯记号。

#### New.toAdele 与 New.normNegOneIdele —— 对角嵌入与符号单位（[黑盒·保留]）

**陈述**：toAdele 是 E 到 𝔸 E 的环同态，无限位点分量由 PlaceEmbedding 选定的复嵌入给出，有限分量是代数映射。**依据**：[^178]

normNegOneIdele 是 (𝔸 E)ˣ 中的一个 idèle：无限位点处为 1，有限部分为 Ô 中满足 ε̄ε = −1 的单位 ε = normNegOne；需要 E 为含本原 5040 次单位根的 CM 域。**依据**：[^179]

**作用**：给 Weil 表示中"符号为 −1 的单位"提供一个显式的阿代尔实现。

**删去了**：本块中"配对左不变性"的文档串（F(g·(1, k)) = F(g)）。理由：其 Lean 声明不在本块内，只有文档串与 @[simp] 标记。**依据**：[^180]

### Gaussian 权的 Mellin 型估计

#### New.mellin_differentiableOn_and_bounded —— 指数衰减 Mellin 变换的全纯与带内一致有界（[核心命题]）

**陈述**：设 f 可测且对 t > 0 有 ‖f(t)‖ ≤ D e^(−t)，则 mellin f 在 re s > 0 上全纯，且存在 G 使 1/2 ≤ re s ≤ 2 上有 ‖mellin f s‖ ≤ G。

**作用**：这是后面所有"解析延拓到 re s > 0"论证的共同引擎：先在 re s > 1 用级数比较，再靠本条把恒等延拓到整个右半平面。

**依据**：[^181]

**证明思路**：逐点全纯性来自"指数衰减 ⇒ Mellin 积分收敛且可微"那一组引理；带内一致有界则是由两个实端点处的绝对收敛，再用两者之间的凸性/统一估计得到。**依据**：[^182]

#### New.gaussianMellin_eq 与 New.gaussianMellin_differentiableOn_and_bdd —— Gaussian 权 Mellin 变换的显式值（[核心命题]）

**陈述**：

1. 对 re s > 0，Γ_j(s) = Γℝ(s + j) / 2；展开即 Γ_j(s) = π^(−(s + j)/2) Γ((s + j)/2) / 2。**依据**：[^183]
2. 对 j ∈ {0, 1}，mellin(gaussianMellin j) 在 re s > 0 上全纯，且在 1/2 ≤ re s ≤ 2 上一致有界。**依据**：[^184]
3. 证 2 的关键是权支估计：对 t > 0，|w(t)| = |gaussianMonomial j t| ≤ 3 e^(−t)，因为 e^(−t) ≤ 1 且幂次有界。

**作用**：(1) 把 Γ_j 变成 Gamma 函数的显式表达式，是二次扭动中 L 函数的函数方程与 Riemann 公式的来源；(2) 提供 "Γ_j 乘 L 在右半平面全纯" 所需的一半。

#### New.norm_gaussianTheta_char_le —— 非主特征 theta 函数的指数型上界（[核心命题]）

**陈述**：设 χ ≠ 1 为模 q 的特征，奇偶性为 j（χ(−1) = (−1)^j），t > 0。则 |θ_χ(t)| = ‖∑_{n ≥ 1} χ(n) w(nt)‖ ≤ 3 q e e^(−t)。χ 不必本原。

**作用**：是"非主情形"的初等估计，让 θ_χ 满足 (一) 中指数衰减假设，从而能调用 mellin_gaussianTheta_char。

**依据**：[^185]

**证明思路**：分两段。t ≥ 1 时直接用系数 |χ(n)| ≤ 1 的初等界 |θ| ≤ 3 e^(−t)/t，再由 t ≥ 1、q ≥ 1 放大到 3 q e e^(−t)。t ≤ 1 时用 Poisson 求和把 θ_χ(t) 换成 𝓕⁻χ 在 (qt)⁻¹ 处的 theta 函数：离散 Fourier 变换 𝓕⁻χ 是模 1 的数的平均，故 |𝓕⁻χ(n)| ≤ 1，再用同一初等界，最后乘 t 整理。

#### New.mellin_gaussianTheta_char —— 特征 theta 函数的 Mellin 变换 = Γ_j · L(s, χ)（[核心命题]）

**陈述**：设 χ ≠ 1、奇偶性 j、re s > 0，则 mellin(θ_χ, s) = Γ_j(s) L(s, χ)。

**作用**：这是把 θ_χ 的收敛性（一条 Mellin 积分）翻译成 L 函数信息的桥梁；结合"全纯 + 在 re s > 1 上相等"即可把结论推到整个右半平面。

**依据**：[^186]

**证明思路**：两边都记为 f、g：由 (一) 和 (三) 得 f 在 re s > 0 全纯；由 (二) 与 L(s, χ) 在全复平面全纯得 g 在 re s > 0 全纯；在 re s > 1 上两者相等是 mellin_gaussianTheta 与 L 函数级数表示的直接结果。最后用"两个全纯函数在 re s > 1 相等则在整个连通开集上相等"的延拓引理。

### 零点自由区与 Tauber 系数界

#### New.norm_taylorCoeff_dslope_le —— 斜率函数 Taylor 系数的指数衰减界（[核心命题]）

**陈述**：设 0 < η ≤ H，F 在闭圆盘 |s − (1 + H)| ≤ H + η 上逐点复可微且 ‖F s‖ ≤ M。则对 k ∈ ℕ：

  |( (−H)^k · H / k! · g⁽ᵏ⁾(1 + H) )| ≤ 4 M H / η · exp( −(k+1) η / (2H) )，

其中 g = (F s − F 1)/(s − 1)。

**作用**：把"圆盘内 M 有界"转换成"斜率在第 k 项 Taylor 系数处按 (H/(H+η))^(k+1) 几何衰减"，这正是 Taub er 型定理里把一条解析假设换成系数求和的具体一步。

**依据**：[^187]

**证明思路**：记 r = H/(H+η)。由 Taylor 余项型估计 |g⁽ᵏ⁾(1 + H)| ≤ k!(2M/η)/(H+η)^k，两条放在一起：左端 ≤ 2M/η · (H+η) · r^(k+1)；再用 1 − r ≤ η/(H+η) ≤ η/(2H) 得 r ≤ exp(−η/(2H))，放大 r^(k+1)，并用 H + η ≤ 2H 得最终常数 4MH/η。

#### New.taylorCoeff_transform_eq_integral_gammaMeasure —— Laplace 变换的 Taylor 系数 = Gamma 分布的期望（[核心命题]）

**陈述**：设 R 可测、v ≥ 0 时 |R v| ≤ C e^v，且对 re s > 2 有 Φ s = ∫_0^∞ R(v) e^((1 − s)v) dv。则对 H > 1、k ∈ ℕ，

  (−H)^k H Φ⁽ᵏ⁾(1 + H) / k! = ∫ R dγ_{k+1, H}，

其中 γ_{k+1, H} 是形状 k + 1、率参数 H 的 Gamma 分布。

**作用**：把上一条里抽象的 Taylor 系数具体化为非负量（R 为指标函数时的概率），是 Taub er 论证中"系数非负"的出处。

**依据**：[^188]

**证明思路**：先把 Φ 的所有 k 阶导数写成 ∫_0^∞ R(v)(−v)^k e^(−Hv) dv；再代入 gamma 密度 x^k e^(−Hx) H^(k+1)/Γ(k+1)，其中 Γ(k+1) = k!；最后逐点核对符号 (−H)^k (−v)^k = H^k v^k（v > 0 时成立）。

#### New.eventually_le_norm_regularL 与 New.norm_logDeriv_entireL_le —— 1 附近的非零下界与对数导数估计（[核心命题]）

**陈述**：

1. 设 χ 为模 N 的特征（regularL χ 是 L(s, χ)，若 χ 主则乘 (s − 1)/s）。则对充分小的 r，在 ‖s − 1‖ ≤ r 上有 ‖regularL χ s‖ ≥ r。等价说法：regularL χ 在 s = 1 处连续且不为零，因而不在这些点的邻域里消失。**依据**：[^189]
2. 设 l ≥ 10¹⁰，N ≤ e^l。若 re s ≥ 1 − l^(−25) 且 ‖s‖ ≤ e^l，则整个 L 函数 entireL χ 在 s 处无零点，且 |(entireL χ)'/(entireL χ)| ≤ 2 l^25。**依据**：[^190]

**作用**：(1) 给出零自由区在 s = 1 附近的显式下界，是 (2) 的前置输入；(2) 是零自由区的最终输出，供 PNT 型估计调用。

**证明思路**：(1) 由 entireL χ 在 1 处非零得 ‖regularL χ 1‖ > 0，靠连续性取邻域，再取与之相合的 r。(2) 核心是 regularL χ = entireL χ / u，其中 u(s) = s（χ 主时）或 1；于是 logDeriv(entireL) = logDeriv(regularL) + logDeriv(u)，前项由 norm_logDeriv_regularL_le 给出界，后项 u 的对数导数 ≤ 2（因 ‖s‖ 大）。

### 二次扭动：抛光因子与均值估计

#### New.mollifier —— 抛光因子（[核心命题]）

**陈述**：对 c : ℕ → ℂ、T > 0，

  𝓜_{c,j}(s) = ∫_{u > 1/T} u^(s − 1/2) θ_{cμ}(u) du / u，

其中 θ_{cμ} 是用系数 c(n) μ(n) 的 theta 级数。当 c = χ 时它是 Γ_j / L(s, χ) 在 u > 1/T 处的截断。

**作用**：引入一个与 L 相关的显式积分，它的关键性质是"对任意有界 c" 都有全纯与有界，后面用来估计 |Γ_j L · 𝓜 − Γ_j²|。

**依据**：[^191]

#### New.mollifier_differentiableOn_and_bounded —— 抛光因子的全纯与带内一致有界（[核心命题]）

**陈述**：设 |c(n)| ≤ 1、T > 0，则 𝓜_{c,j} 在 re s > 0 上全纯，且在 1/2 ≤ re s ≤ 2 上一致有界。

**作用**：把"对任意 c 的积分为全纯"靠着与 Mellin 变换的恒等关系和指数估计带过来。

**依据**：[^192]

**证明思路**：把 𝓜 写成 f 的 Mellin 变换，其中 f 是 (1/T, ∞) 指示函数乘以 θ；对 u > 1/T 用初等界 ‖θ_{cμ}(u)‖ ≤ 3e^(−u)/u（系数 cμ 仍 ≤ 1）得 ‖f u‖ ≤ 3T e^(−u)，再调用 (一)。

#### New.norm_mollifier_le 与 New.norm_mul_mollifier_sub_le —— 抛光因子在直线上的两个估计（[核心命题]）

**陈述**：

1. 若 |c(n)| ≤ 1、T > 0、re z = 1/2，则 |𝓜_{c,j}(z)| ≤ J(c, T)。**依据**：[^193]
2. 若 χ 为模 q 的特征、T > 0、re z = 2，则 |Γ_j(z) L(z, χ) 𝓜_{χ,j}(z) − Γ_j(z)^2| ≤ 9/T。**依据**：[^194]

**作用**：(1) 是临界线上的估计；(2) 说明在 re z = 2 上 𝓜 近似等于 Γ_j/L，误差 O(1/T)，这正是"抛光因子把 L 在临界线附近的性态换成可求和的积分"的开端。

**证明思路**：(1) J 拆成 |θ_c|/u 与 |θ_{cμ}|/u 两条非负积分，再由 re z = 1/2 的 cpow 模长估计。(2) 在 re z = 2 上 L(z, χ) · LSeries(χμ, z) = 1，于是 𝓜 − Γ_j/L = 𝓜(1 − ·) 的差是截掉 u ≤ 1/T 部分的积分，靠 Gaussian Dirichlet theta 的差估计 ≤ 3/T；另一侧由 Riemann 公式给 |Γ_j L| ≤ ∫ 3e^(−u) = 3；相乘得 9/T。

#### New.norm_gaussianMellin_mul_LFunction_le —— Γ_j L 在临界线上的双倍尾部界（[核心命题]）

**陈述**：设 χ ≠ 1 本原、奇偶性 j、导子 q ≤ T²、T > 0、re z = 1/2，则 |Γ_j(z) L(z, χ)| ≤ 2 J(χ, T)。

**作用**：告诉读者 |Γ_j L| 的临界线小性由 q ≥ T 决定，而 J 的积分随 T 增长；是平方和均值定理中的关键"折叠"。

**依据**：[^195]

**证明思路**：由 (三)、(四) 给出在 re z > 1 时的积分表示，再用本原性得"在 (√q)^(−1) 处折叠"的积分恒等式得到 2∫_{(√q)^(−1)}^∞；因 q ≤ T² 有 (√q)^(−1) ≥ T^(−1)，于是把积分下界推到 T^(−1)，这正是 J 的下界。

#### New.sum_sq_gaussianThetaSeries_jacobiSym_le —— Elliott 型均方估计（[核心命题]）

**陈述**：对 j ∈ {0, 1}、δ > 0，存在常数 C，使得对任意 T > 0、u ≥ 1/T、任意 ‖α n‖ ≤ 1，有

  ∑_{1 ≤ v ≤ ⌊T²⌋} |θ_v(u)|² ≤ C · T² · u^(−2δ)，

其中 θ_v(u) = u^(1/2) ∑_n α_n (−v / n°) w(nu)，并以 Jacobi 符号表示。

**作用**：这是二次扭动二次大筛的替代品（Elliott 估计的一种形式）：系数有界、权固定、有效长度 1/u ≤ T，因此可对导子 ≤ T 的特征族逐一切换并求和，得到 L 函数族的均方小界。

**依据**：[^196]

**证明思路**：把平方展开为 (n, m) 对的和，内层 ∑_v |(−v | (nm)°) |² 完全由 Jacobi 符号的模 1 与权乘积的 |·| 界定；关键几何级数 ∑_v (−v | 模) 的收敛次数由 exists_summable_mul_norm_sum_jacobiSym_le 给出，从而对每个 (n, m) 得到 M(n,m) 倍的界；再用双级数的有界比较法（hM_ge）取上界；外层系数 α 的界 |α| ≤ 1 直接乘入。

### 其余两条（与主线的技术交互）

#### New.norm_sum_dirichletCharacter_sub_one_div_totient_le —— 特征平均的 C + 1 界（[脚手架·可删]）

**陈述**：设 q ≠ 0，若 |f χ| ≤ C 对所有模 q 的特征成立，则 |((∑_χ f χ) − 1)/φ(q)| ≤ C + 1。**依据**：[^197]

**作用**：把模 q 的特征数 = φ(q) 与平均界组合，用在 (五) 的"对特征平均"式的估计中。

#### New.norm_le_of_term_le_majorant 与 New.norm_sub_mul_sum_term_le_of_inv_le_re —— 级数尾部的控制引理（[核心命题]）

**陈述**：

1. 设 a ≥ 0 有 Dirichlet 级数，F 在 ‖z‖ ≤ X^(−1) 时有 ‖F‖ ≤ 2，C ≤ X ≤ U、200 ≤ X ≤ X²；对集合 s 上的项，|term| ≤ e^E (|term at 1 + U⁻¹| + |term b at 3/4|)，则 ∑_s term 的总和对 ‖S‖ ≤ 3 U e^E。**依据**：[^198]
2. 同样的设置下，若 z 满足 |z| ≤ 1/200、U⁻¹ ≤ re z，E ≥ 2 − (U + t) re z，t ≤ X²，则 |F z − z·∑_{n < ⌈e^U⌉} term(1 + z)| ≤ e^E · 3U。**依据**：[^199]

**作用**：把数论上的"在区间外的项可忽略、窗口内的项由 b 控制"写成截断乘法形式；这两条是 PNT 误差项的主引擎。

**依据**：[^198]

#### New.diagGL —— 单位族到对角矩阵的同态（[脚手架·可删]）

**陈述**：(n → Rˣ) → GL n R 的幺半群同态，把单位族送到对角矩阵。**依据**：[^200]

#### New.norm_jacobiSym_le_one 与 New.one_sub_chiK_mem_Icc —— 二次符号的取值约束（[黑盒·保留]）

**陈述**：

1. 对半赋范环 R ⊆ ℂ 与任意 v ∈ ℤ、m ∈ ℕ，|Jacobi(v|m)| ≤ 1。**依据**：[^201]
2. 对素数 d，1 − (n/d) 落在 [0, 2] 中，因为 Legendre 符号取 0、1、−1。**依据**：[^202]

**作用**：(1) 是均值定理 (五) 中把对 v 的和折成模 1 的依据；(2) 是素数误差项里 chiK 的界，用来说明 1 − (n/d) 不为负、不超过 2，从而把误差投影回正数区间。

### 折叠说明

**删去了**：阿代尔侧各定义中 deriving 派生的具体类列表（Group、TopologicalSpace、可测空间、DistribMulAction、PolishSpace、CoeOut、SecondCountableTopology），折成一句"派生群/拓扑/可测/Polish 等结构"。理由：交叉检查器只关心数学断言，这些派生类不参与任何讨论。**依据**：[^175]

**删去了**：New.𝔸 以下"配对左不变性"的文档串条目。理由：其声明不在本块，只有文档串；标为读不通，见下。**依据**：[^180]

**合并了**：New.gaussianMellin_eq 与 New.gaussianMellin_differentiableOn_and_bdd 合成"Gaussian 权 Mellin 变换的显式值"一节，因为它们的共同作用是给 Γ_j 提供显式公式与全纯性/有界性。**依据**：[^183]、[^184]

### 黑盒清单

- 𝔸、Gf、GInf、stdForm、toAdele、normNegOneIdele：[^174]、[^175]、[^176]、[^177]、[^178]、[^179] —— 阿代尔环、有限/无限酉群、标准对角形式、对角嵌入与符号单位的构造，读者只需知道它们成立。
- New.norm_jacobiSym_le_one、New.one_sub_chiK_mem_Icc：[^201]、[^202] —— Jacobi/Legendre 符号的模 ≤ 1 与取值 0, ±1。

**本块读不通处**：
1. New.norm_sub_mul_sum_term_le_of_inv_le_re 的文档串在本任务文件中于 "t ≤ X ^" 处被截断，E、t 的完整条件无法从文档串确认；我按 Lean 签名中的 hE : 2 − (U + t) z.re ≤ E、ht_le : t ≤ X² 写，但文档串原意可能有更多条件，需上游核对 [^199]。
2. "配对左不变性"文档串（F(g·(1, k)) = F(g)）的声明体不在本块内，无法标出 qualified 名字与证明要点；按 A 稿如实记为未定义声明 [^180]。

<!-- block L07_𝔸 | level 7 | purity 9度 | verify PASS -->

纯度：9度

## 无限位点的复嵌入选择、L 函数的整化、Theta 的 Mellin 公式与 Pólya–Vinogradov 均方

本块是一组基础件的合集，主线有四条：（一）adele 侧把每个无限位点固定为一个复嵌入（New.PlaceEmbedding），并给出有限位点、有限 adele 环、整 adele 子环与「含 5040 次本原单位根」的 CM 域假设；（二）theta 侧把权函数 w(z) = z^j e^(-π z²) 的指数衰减转成 Mellin 收敛与可微，再用模 q 各类上的 Poisson 求和得到 theta 的函数方程（取模），并由它把 ∫_0^∞ |θ_χ| du/u 折叠成 2 ∫_{q^(-1/2)}^∞ |θ_χ| du/u；（三）素数定理侧引入把 L(s, χ) 按 (s - 1)/s 整化的 f_χ = regularL χ，给出斜率导数的 Cauchy 估计与「对数导数 ≤ l^25」的显式界；（四）二次扭侧给出磨光子的标准形式与 Pólya–Vinogradov 型均方估计的逐对项界。

### 一、adele 侧的位点记号

### New.PlaceEmbedding（无限位点处的复嵌入）

**陈述**：设 E 是域。一个选择，为 E 的每个无限位点 w 指定一个复嵌入 Φ w : E →+* ℂ，并要求它确实诱导出 w，即 InfinitePlace.mk (Φ w) = w。由文档串，含此选择的 CM 域被记作 New.CMType（[^203]）。

**作用**：把 E 的无限位点「实物化」成具体的复嵌入，使 adele 环的无限部分（每个无限位点一个 ℂ）可以按位点逐个写下。这是 New.CMType（同时含 NumberField、IsCMField、PlaceEmbedding）的基础件。

**依据**：[^204]

### New.FinPlace、New.𝔸f、New.Ô

**陈述**：（1）E 的有限位点是其整数环 𝓞 E 的非零素理想（高度一谱）；（2）E 的有限 adele 环 𝔸f 是 𝓞 E 上的有限 adele 环；（3）Ô 是 𝔸f 中「在每个有限位点处都整」的有限 adele 构成的子环，即 Tau Ceti 的 integralAdeles 看成子环。

**作用**：adele 记号的骨架；Ô 是 adele 环里整数环的那一半，后面讨论「x 与每个有限位点处整」时会直接用到。

**依据**：[^205]、[^206]、[^207]

### New.HasPrimitiveRoot5040（CM 域的稳定性假设）

**陈述**：设 E 是 CM 域。称 E 满足 HasPrimitiveRoot5040，若 E 含有 5040 = 7! 次本原单位根。

**作用**：这是一个按需引入的 CM 域附加假设。由文档串：它保证 𝓞 E 中有 i² = -1 且 ī = -i 的 i，以及 ω + ω̄ = 1、ω ω̄ = 2 的 ω；于是 y = i ω 满足 y - ȳ = i 且是单位，E 在其最大实子域 E⁺ 之上于所有有限位点非分歧（称作「稳定非分歧」），并且 2 之上的位点被共轭两两交换、不成对固定。

**依据**：[^208]

### 二、theta 与 Mellin：从指数衰减到 Riemann 公式

### New.mellinConvergent_and_differentiableAt（指数衰减蕴含 Mellin 收敛与可微）

**陈述**：设 f : ℝ → ℂ 可测，且存在 D 使对一切 t > 0 有 ‖f(t)‖ ≤ D e^(-t)。则对一切 re s > 0，f 的 Mellin 积分绝对收敛，且 mellin f 在 s 处可微。

**作用**：本块所有 Mellin 收敛性都由此而来——只要能把被积函数压到一个指数衰减界，收敛与可微就是免费的。

**依据**：[^209]

**证明思路**：两个端点分别处理。在 t → ∞ 时 f = O(e^(-t))；在 t → 0+ 时 f 有界（因 e^(-t) ≤ 1）。由这两条得 f 局部可积，再交给已有的「指数衰减 + rpow 次幂」的 Mellin 收敛定理与求导可微定理。**依据**：[^210]

### New.norm_gaussianMonomial_le（权函数的一致指数衰减）

**陈述**：对 t ≥ 0，权函数 w(t) = t^j e^(-π t²) 满足 |w(t)| ≤ 3 e^(-2t)，即 ‖gaussianMonomial j t‖ ≤ 3 (e^(-t))²。

**作用**：均方估计里「w(n u) 随 nu 指数衰减」的一行；一切 theta 界都以它为底。

**依据**：[^211]

### New.cpow_smul_gaussianThetaSeries（两个 Mellin 被积函数的一致）

**陈述**：对 t > 0，t^(s - 1/2 - 1) θ(t) = t^(s - 1) ∑_{n ≥ 1} c(n) w(n t)，其中 θ(t) = t^(1/2) ∑_{n ≥ 1} c(n) w(n t) 是 gaussianThetaSeries。即 θ 在 s - 1/2 处与级数在 s 处的 Mellin 被积函数相同。

**作用**：把「带平方根因子的 theta 级数」和「不带平方根因子的 Dirichlet 级数」两套写法在 Mellin 侧打通，使得 Mellin 公式可以在任一套上证明、在另一套上使用。

**依据**：[^212]

### New.mellin_gaussianTheta（逐项积分）

**陈述**：设 |c(n)| ≤ 1 且 re s > 1。则 ∑_{n ≥ 1} c(n) w(n u) 在 s 处的 Mellin 变换等于 Γ_j(s) L(s, c)，其中 Γ_j 是权 w(z) = z^j e^(-π z²) 的 Mellin 变换。

**作用**：Riemann 公式在 re s > 1 收敛区内的形式；有界系数保证 Dirichlet 级数绝对收敛，随后逐项交换求和与积分。

**依据**：[^213]

### New.mellin_gaussianThetaSeries（Riemann 公式，re s > 1 版）

**陈述**：设 |c(n)| ≤ 1 且 re s > 1。则 ∫_0^∞ θ_c(u) u^(s - 1/2) du/u = Γ_j(s) L(s, c)，θ_c 为 c 的 theta 级数。

**作用**：上一条的展开版；证明只是一行改写（把 θ 的 Mellin 变换换回级数的 Mellin 变换）。

**依据**：[^214]

### New.gaussianTheta_poisson_summation（theta 的函数方程，取模）

**陈述**：设 χ 是模 q 的 Dirichlet 特征，χ ≠ 1，奇偶为 j（χ(-1) = (-1)^j），t > 0。则 t |∑_{n ≥ 1} χ(n) w(n t)| = |∑_{n ≥ 1} 𝓕⁻χ(n) w(n/(q t))|，其中 w(z) = z^j e^(-π z²)，𝓕⁻χ(n) = q^(-1) ∑_a χ(a) e^(2π i a n / q)。特征不必本原。

**作用**：theta 级数函数方程的全部实质。它把 u 尺度下的 theta 值换成 (q u)^(-1) 尺度下的值，并换取模为 q 的 Gauss 和 Fourier 系数；下面「折叠」积分正是靠它在 u ↔ q^(-1/2)/u 之间反射。

**依据**：[^215]

**证明思路**：按模 q 的剩余类把 ℤ 上的和切开，对每个类 a 以平移 a/q、伸缩 q t 单用一次 Poisson 求和；χ 与 𝓕⁻χ 都有奇偶 j 且在 0 处为零，所以按 χ(a) 加权相加后，各类之和给出 χ 的整和的两倍；再消去公共因子 ∑_a χ(a) S(a)。**依据**：[^216]

### New.hasMellin_gaussianThetaSeries_char（Riemann 公式）

**陈述**：设 χ ≠ 1 且 χ(-1) = (-1)^j，re s > 0。则 θ_χ 在 s - 1/2 处的 Mellin 积分绝对收敛，且等于 Γ_j(s) L(s, χ)。

**作用**：Riemann 公式从 re s > 1 延拓到整个 re s > 0。收敛半径的来由是「χ ≠ 1 时 theta 和的指数衰减」那条已有估计；值的来由是解析延拓（mellin_gaussianTheta_char）与上面的被积函数改写。

**依据**：[^217]

### New.integral_norm_gaussianThetaSeries_div（折叠：把积分截到 q^(-1/2) 以上）

**陈述**：设 χ ≠ 1 本原、导子 q、χ(-1) = (-1)^j。则 ∫_0^∞ |θ_χ(u)| du/u = 2 ∫_{q^(-1/2)}^∞ |θ_χ(u)| du/u。

**作用**：把整条半轴上不可控的积分，折成只依赖 u ≥ q^(-1/2) 的尾巴——这正是磨光子只截到 1/T（T² ≥ q）时仍能控制住 theta 积分的原因，也是二次扭零密度命题里 J(χ, T) 的定义来源。

**依据**：[^218]

**证明思路**：在测度 du/u 下取反射 u ↦ r²/u（r = q^(-1/2)），theta 的函数方程说 |θ_χ| 在此反射下不变；于是由「关于平方除的积分折叠」一步得到 2 倍关系。**依据**：[^219]

### 三、素数定理侧：整化的 L 与对数导数的显式界

### New.regularL（整化的 L 函数 f_χ）

**陈述**：f_χ(s) = 𝖿_χ(s) := entireL χ s / (若 χ = 1 则 s 否则 1)。即非主特征时为 L(s, χ)，主特征时为 (s - 1) L(s, χ) / s。

**作用**：主特征时整函数 entireL 带着因子 s - 1，再除以 s 后，f_χ 与 L(s, χ) 在 |s| 很大时规模一致，可以在 |s| ≤ e^l 的圆盘上做 Cauchy 估计。

**依据**：[^220]

### New.differentiableAt_regularL（f_χ 在 re s > 0 内全纯）

**陈述**：设 re s > 0，则 f_χ 在 s 处可微。

**作用**：为零自由区域里的 Cauchy 估计与对数导数提供解析性。证明只是「解析函数除以非零线性因子」，分母在 re s > 0 内不为 0。

**依据**：[^221]

### New.iteratedDeriv_transform（积分号下逐次求导）

**陈述**：设 R : ℝ → ℝ 可测，|R(v)| ≤ C e^v（v ≥ 0），且 Φ(s) = ∫_0^∞ R(v) e^((1 - s) v) dv（re s > 2）。则对 re s > 2 与 k ≥ 0，v ↦ (-v)^k R(v) e^((1 - s) v) 在 (0, ∞) 上可积，且其积分等于 Φ 在 s 处的 k 阶导数。

**作用**：Tauberian 侧把变换的 Taylor 系数与「加权矩」对应起来的工具：第 k 阶导数的积分表示。

**依据**：[^222]

**证明思路**：对 k 归纳、对 s 泛化。被积函数的 z-导数被 ‖G(ε + 2)‖/ε 控制（ε v ≤ e^(ε v)），由带导数控制的积分可微定理逐一递推；归纳假设同时给出可积性与导数恒等式。**依据**：[^223]

### New.norm_iteratedDeriv_dslope_le（斜率导数的 Cauchy 估计）

**陈述**：设 H ≥ 0、η > 0，F 在闭圆盘 中心 1 + H、半径 H + η 上可微且 ‖F‖ ≤ M。则斜率 g(s) = (F(s) - F(1))/(s - 1) 满足
‖g^(k)(1 + H)‖ ≤ k! (2M/η) / (H + η)^k。

**作用**：主特征情形下 L 的零点排除里「把斜率展开成 Taylor 系数」所需的唯一解析估计；η 多给的那一块半径用于吸收圆盘边界上 |s - 1| ≥ η 的分母。

**依据**：[^224]

### New.norm_logDeriv_regularL_le（f_χ 的值与对数导数的显式界）

**陈述**：设 l > 0、N ≤ e^l，f_χ = regularL χ；若 χ² 为主特征，则假定 ‖z - 1‖ ≤ 1/l 时 |f_χ(z)| ≥ 1/l。若 1 - l^(-25) ≤ re s 且 ‖s‖ ≤ e^l，则 f_χ(s) ≠ 0 且 |f_χ'(s)/f_χ(s)| ≤ l^25。

**作用**：零自由区域内 L 值不消失、且对数导数以 l^25 为界——这是零自由区域（De la Vallée Poussin 型估计）的标准收口，供素数定理的显式估计使用。

**依据**：[^225]

**证明思路**：先在 s 附近得 |f_χ(s)| ≥ 8/l^22、|f_χ'(s)| ≤ 2 l^3（对 s 与 s + 2η 的比较，η = l^(-25)），再用 |f'/f| ≤ (2 l^3)/(8/l^22) = l^25/4 ≤ l^25 收尾。**依据**：[^226]

### 四、二次扭侧：磨光子与 Pólya–Vinogradov 均方

### New.mollifier_eq_gaussianMollifier（磨光子即标准截断磨光子）

**陈述**：对 T > 0，把磨光子 mollifier 的系数取为 χ 时，∫_{1/T}^∞ θ_{μχ}(u) u^(z - 1/2) du/u 等于标准 Dirichlet 特征的磨光子 χ.gaussianMollifier (j) (T^(-1)) (z)。

**作用**：说明自搭的磨光子只是 Tau Ceti 已有磨光子的重新参数化（截断点 1/T、指标 j），从而可以直接引标准磨光子的解析性质。

**依据**：[^227]

### New.integral_norm_gaussianThetaSeries_div_nonneg（theta 尾巴积分非负）

**陈述**：设 r ≥ 0，则 ∫_{u > r} |θ_c(u)| du/u ≥ 0。无文档串。

**作用**：把「截断点以上 theta 尾巴」当非负量处理，用于估计上界的「放宽容忍」。典型一行为范数除以正数；属纯技术件。

**依据**：[^228]

### New.norm_integral_cpow_smul_gaussianThetaSeries_le（re z = 1/2 上积分模的平凡界）

**陈述**：设 re z = 1/2、r ≥ 0，则 |∫_r^∞ θ(u) u^(z - 1/2) du/u| ≤ ∫_r^∞ |θ(u)| du/u。因为 re z = 1/2 时 u^(z - 1/2) 的模恒为 1。

**作用**：三条直线定理（Hadamard 三线）的右边缘估：在 re s = 1/2 上把复积分直接换成绝对值积分，不需要任何震荡（“均方”）估计。

**依据**：[^229]

### New.norm_cpow_smul_gaussianThetaSeries_le（re z = 2 上的稀疏界）

**陈述**：设 |c(n)| ≤ 1、re z = 2、u > 0。则 |u^(z - 1/2) θ(u)/u| ≤ 3 e^(-u)。

**作用**：三线定理另一条边缘估：在此禁区 u^(z - 1/2) 模为 √u，theta 级数本身按 |θ(u)| ≤ 3 e^(-u)/√u 的平凡界，两者相消。由此 t ↦ t^(z - 1/2)θ(t)/t 在 (0, ∞) 上指数衰减，磨光子自然收敛。

**依据**：[^230]

### New.exists_summable_mul_norm_sum_jacobiSym_le（均方展开的逐对项界）

**陈述**：设 δ > 0、j ∈ {0, 1}，w = gaussianMonomial j，n° 为 n 的奇部。则存在函数 M : ℕ+ × ℕ+ → ℝ，只在 δ 与 j 中依赖，满足：M 可和，且对一切 T > 0、u ≥ 1/T、n, m ≥ 1，
u |w(nu)| |w(mu)| |∑_{v ≤ T²} (-v / (n m)°)| ≤ M(n, m) T² u^(-2δ)。

**作用**：二次扭零密度证明中「展开平方、逐对求和」的全部算术内容。它给出均方和 ∑_v ∑_n α_n (-v/n°) w(n u) 展开后每一项的界：奇部为平方的项用平凡界（椭圆符号模 ≤ 1，共 T² 项），非平方项用 Pólya–Vinogradov（≪ T (n m)^(-3/2 + ...)，而 u ≥ 1/T 的「富余的」u^(-2) 恰好用来把 1/T² 补回来）。

**依据**：[^231]

**证明思路**：取两条权函数乘积界（指数 1/2 + δ 与 3/2 + δ 各一次）以及一个可和函数 W，它在 (nm)° 为平方处不小于 (nm)^σ 型的幂（σ = 1/2 + δ，具体形式由源码未在块内给出的 exists_summable_ge_of_isSquare_ordCompl 决定）；按 (nm)° 是否为平方分两支：是则 v-和 ≤ T²，不是则用奇部 Jacobi 和 ≤ 2(1 + 2/δ)(nm)^(1/2 + δ/2) 的 Pólya–Vinogradov 型估计并吸收富余的 u^(-2)；最终 M(n, m) = C₁ W(n, m) + C₃ n^(-1 - δ/2) m^(-1 - δ/2) 可和。**依据**：[^232]

### New.USign（符号向量给出的幺正群）

**陈述**：设 n 为指标集、ε : n → ℤˣ 为符号向量、J = diag(ε) 为对角符号矩阵。则 USign ε 是幺正群 U(J) = {g ∈ GL_n(R) : star g · J · g = J}。

**作用**：把「对合环在符号标量上与复共轭逐位相同」的二次结构群化成矩阵群，供 CM 域的群论部分使用。

**依据**：[^233]

### 黑盒清单

- InfinitePlace.mk / Φ（无限位点与复嵌入的对应）：[^204] —— 每个无限位点都有且被选好一个复嵌入诱导它。
- HasPrimitiveRoot5040：[^208] —— CM 域含 5040 次本原单位根，从而「稳定非分歧」，i、ω 及其代数性质由文档串声明，证明不在块内。
- mellinConvergent_of_isBigO_rpow_exp、mellin_differentiableAt_of_isBigO_rpow_exp：[^234] —— 指数衰减 + rpow 次幂给出 Mellin 收敛与可微，不必跟进去。
- TauCeti.hasMellin_gaussianDirichletTheta：[^235] —— 高斯右半平面内 Dirichlet 级数的 Mellin 变换恰为 Γ_j L。
- poisson_summation_gaussianMonomial：[^236] —— 单个权函数在平移 a/q、伸缩 q t 下的 Poisson 求和（函数方程之根）。
- norm_gaussianTheta_char_le：[^237] —— χ ≠ 1 时 theta 和的指数衰减；Riemann 公式能延拓到 re s > 0 的唯一理由。
- norm_gaussianThetaSeries_inv：[^238] —— theta 级数的函数方程（取绝对值）|θ_χ(t)| = |θ_χ(1/(q t))|，折叠的根。
- analyticAt_entireL：[^239] —— entireL 处处解析。
- hasDerivAt_integral_of_dominated_loc_of_deriv_le：[^240] —— 导数被控制函数支配时可交换求导与积分。
- norm_iteratedDeriv_le_of_forall_mem_sphere_norm_le：[^241] —— Cauchy 估计本身：圆周上界给导数的界。
- le_norm_regularL_and_norm_deriv_le：[^242] —— 零自由区域内 |f_χ| ≥ 8/l^22 与 |f_χ'| ≤ 2 l^3。
- exists_mul_abs_gaussianMonomial_mul_le：[^243] —— 双权函数乘积以 (nm)^(-2A) 型控制。
- norm_sum_jacobiSym_ordCompl_le：[^244] —— 奇部 Jacobi 符号和的 Pólya–Vinogradov 界。
- exists_summable_ge_of_isSquare_ordCompl：[^245] —— 在奇部为平方处可给下界的可和函数 W。
- Matrix.unitaryGroupOf：[^246] —— U(J) 的定义。
- integral_multHaar_eq_two_smul_of_sq_div：[^247] —— du/u 下关于 u ↦ r²/u 的积分折叠（给出 2 倍）。

### 折叠说明

**折叠** New.norm_gaussianMonomial_le、New.cpow_smul_gaussianThetaSeries、New.mellin_gaussianThetaSeries 三条为「一行改写」，只在对应主命题的作用里点名，不单列证明。理由：A 稿的证明要点已显示它们都是已有引理的别名或一句重写。**依据**：[^248]、[^214]

**删去了** New.integral_norm_gaussianThetaSeries_div_nonneg 的单独重述，只在正文作为技术件提及「非负性交给它处理」。理由：无文档串、内容即「范数除正数为非负」，对主线无信息量。**依据**：[^228]

**删去了** New.mellin_gaussianTheta 的证明中「re s + j > 0 由 positivity 得出」这类技术细节。理由：纯 tactic 细节，不影响量化范围。**依据**：[^249]

**删去了** New.norm_iteratedDeriv_dslope_le 中把 1 放进开圆盘、闭圆盘是 1 的邻域等拓扑准备。理由：只服务于「斜率在圆盘上解析」这一前提。**依据**：[^250]

**删去了** New.iteratedDeriv_transform 中 ε 的取法（2ε < re s - 2）的具体构造，只保留「ε v ≤ e^(ε v) 给出控制函数」这一机制。理由：技术常数，读者无需跟进。**依据**：[^251]

**删去了** New.exists_summable_mul_norm_sum_jacobiSym_le 中两分支 calc 链的逐步代数（ring、rpow 指数合并）。理由：把两条估计组合起来是机械计算；保留的是「奇部为平方用平凡计数、否则用 Pólya–Vinogradov」这一结构性选择。**依据**：[^252]

**未删改** New.gaussianTheta_poisson_summation 中「特征不必本原」以及 𝓕⁻χ 的奇偶与零值，以及 New.hasMellin_gaussianThetaSeries_char 中「对 χ 本身而非其诱导特征」「re s > 0」这两点。理由：它们确定量化范围与收敛半径，删去或弱化就超出源码所证。**依据**：[^215]、[^217]

**源码未说明处** New.norm_logDeriv_regularL_le 的 hl : 10^10 ≤ l 与 hN : N ≤ e^l 只出现在上下文与文档串（[^253]），未在其签名区间内；正文按文档串采用 l ≥ 10^10、N ≤ e^l 的表述，并在陈述中照实注明。

**本块读不通处**：无。（仅一处注记：任务给的 New.exists_summable_mul_norm_sum_jacobiSym_le 源码中，C₁、C₂ 的界与 W 的下界都是「≤ C (n m) u^…」型的一般形式，具体指数由 exists_mul_abs_gaussianMonomial_mul_le 与 exists_summable_ge_of_isSquare_ordCompl 的陈述决定，而这两个引理的完整陈述不在本块内，故正文只写它们的定性机制，不臆造精确不等式。）

<!-- block L08_PlaceEmbedding | level 8 | purity 9度 | verify PASS -->

纯度：9度

## 本块的 theta 级数：Mellin 移轴、ℤ 到 ℕ 的折叠、Gauss 权上的 Poisson 求和，以及本原特征 theta 级数的函数方程；其余是零散解析估计

本块的 13 个声明并不连成一条线：(一) theta 线，主命题是 New.norm_gaussianThetaSeries_inv，其零件依次为 Mellin 移轴、ℤ 上和化为 ℕ 上和、Gauss 权 Poisson 求和、按模 q 类分解、逆 DFT 乘权；(二) 解析估计线：乘性 Haar 积分改写、Laplace 型可积性、零自由区下 𝖿_χ 与导数的界、二次扭里雅可比符号部分和、Gauss 权双积界、平方类对上的求和支配；(三) 一个矩阵定义。

### New.norm_gaussianThetaSeries_inv [核心命题]

**陈述**：设 q ≠ 0，χ 为模 q 的非主本原 Dirichlet 特征，且 χ(-1) = (-1)^j（j ∈ {0,1}）。对 t > 0，令 θ_χ(u) = u^(1/2) ∑_{n ≥ 1} χ(n) (n u)^j e^(-π n² u²)，则
|θ_χ(1/(q t))| = |θ_χ(t)|。
这是本原特征 theta 级数的一对函数方程，仅取绝对值形式。

**作用**：整块的 theta 主命题。它把 θ_χ 在任一点与其对偶点的模长等同，后面所有 theta 引理都是为它准备的零件。

**依据**：[^254]

**重述思路**（按 Poisson 求和把 ℕ+ 和换成 𝓕⁻ χ 的 ℕ+ 和，再用 Gauss 和模长 √q 收束）：本原特征的逆 DFT 系数满足 𝓕⁻ χ(n) = q^(-1) gaussSum(χ, stdAddChar) · conj(χ(n))，即与 χ(n) 只差因子 q^(-1) gaussSum；因 |gaussSum| = √q，权 w 取实值，故对一切 u > 0 有 √q · |∑_{n≥1} 𝓕⁻ χ(n) w(n u)| = |∑_{n≥1} χ(n) w(n u)|（即 |θ̄_χ| = |θ_χ| / √q）。把泊松求和的上层形式（|θ_χ| = |θ̄_χ| 于反演点）代入，再在两端各自换到对偶点，最后用 √((q t)^(-1)) 中的 q 与 t 的幂对消得结论。

**依据**：[^254]

### New.mellin_gaussianThetaSeries_sub_half [核心命题]

**陈述**：设 c : ℕ → ℂ 与任意 s ∈ ℂ。则 θ(u) = u^(1/2) ∑_{n ≥ 1} c(n) w(n u) 在点 s - 1/2 处的 Mellin 变换，等于 ∑_{n ≥ 1} c(n) w(n u) 在点 s 处的 Mellin 变换。源码未对 s 附加任何条件（不要求 s.re > 0）。

**作用**：把带 u^(1/2) 的 theta 级数的 Mellin 变换剥成裸级数的 Mellin 变换，从而把本原特征 theta 级数的 Mellin 变换直接读成 L(s, χ) 的 Mellin 表达。它是 New.cpow_smul_gaussianThetaSeries 的一行推论。

**依据**：[^255]

**重述思路**：只逐点。对每个 t > 0，被积函数相等，在 Ioi 0 上积分自然相等。

**依据**：[^255]

### New.poisson_summation_gaussianMonomial [黑盒·保留]

**陈述**：设 t > 0，a ∈ ℝ，w(z) = z^j e^(-π z²)（j ∈ {0,1}）。则 ℤ 上级数 ∑_{n ∈ ℤ} w((n + a) t) 收敛到某实数 S，同时 ∑_{n ∈ ℤ} e^(2πi a n) w(n / t) 收敛到 i^j t S，即
∑_{n ∈ ℤ} e^(2πi a n) w(n / t) = i^j t ∑_{n ∈ ℤ} w((n + a) t)。

**作用**：Gauss 权上的泊松求和公式，全部 theta 函数方程的引擎。本块和上层的 New.gaussianTheta_poisson_summation 都只把它当黑盒使用。

**依据**：[^256]

### New.two_mul_gaussianTheta [黑盒·保留]

**陈述**：设 t ∈ ℝ，Φ : ZMod q → ℂ 满足 Φ(-x) = (-1)^j Φ(x)（奇偶性为 j）与 Φ(0) = 0；设 ∑_{n ∈ ℤ} Φ(n) w(n t) = S（收敛意义下）。则
2 ∑_{n ≥ 1} Φ(n) w(n t) = S。
源码对 t 不加符号条件。

**作用**：把 ℤ 上的全和折成两条 ℕ 上的和，用到奇偶性与 Φ(0) = 0。

**依据**：[^257]

**重述思路**：项 n ↦ Φ(n) w(n t) 为偶函数（j = 0 用 Φ 偶，j = 1 用 Φ 奇与 w 的奇性），n = 0 项被 Φ(0) = 0 消去，于是 ℤ 上的和 = 2 · (ℕ+ 上的和)。

**依据**：[^257]

### New.hasSum_mul_gaussianMonomial_of_classes [黑盒·保留]

**陈述**：设 Φ : ZMod q → ℂ，S : ZMod q → ℝ。若对每个类 a ∈ ZMod q，∑_{m ∈ ℤ} w((m + a/q) q t) = S(a)，则
∑_{n ∈ ℤ} Φ(n) w(n t) = ∑_{a ∈ ZMod q} Φ(a) S(a)。

**作用**：把 ℤ 上的求和按模 q 的剩余类拆分再按 Φ 加权，供 Poisson 求和逐类使用。

**依据**：[^258]

**重述思路**：类 a 是映射 m ↦ a + q m 的值域，类内 n = a + qm 项恰为 w((m + a/q) q t)；各类指示和用 hasSum_sum 汇合而得 ℤ 上的和。证明中用 "if n = a then … else 0" 的写法，其外部为零由 n 不在类 a 值域承担。

**依据**：[^258]

### New.hasSum_invDFT_mul_gaussianMonomial [黑盒·保留]

**陈述**：设 Φ : ZMod q → ℂ，S : ZMod q → ℝ。若对每个 a ∈ ZMod q，∑_{n ∈ ℤ} e^(2πi (a/q) n) w(n / (q t)) = i^j (q t) S(a)，则
∑_{n ∈ ℤ} (𝓕⁻ Φ)(n) w(n / (q t)) = i^j t ∑_{a ∈ ZMod q} Φ(a) S(a)，
其中 𝓕⁻ Φ(n) = q^(-1) ∑_a Φ(a) e^(2πi a n / q)。

**作用**：与上一条合并，把"逐类泊松和"组装成"逆 DFT 系数乘权"的 ℤ 上和，是上层 New.gaussianTheta_poisson_summation 的直接零件。

**依据**：[^259]

**重述思路**：代入 𝓕⁻ 的定义并交换类求和与 n 求和，左端得 q^(-1) ∑_a Φ(a) ∑_n e^(2πi (a/q) n) w(n/(q t))，再用假设把内和换为 i^j q t S(a)，除以 q 后即为 i^j t ∑_a Φ(a) S(a)。技术点是把 stdAddChar(a n) 与 e^(2πi (a/q) n) 认同。

**依据**：[^259]

### New.integral_multHaar_Ioi [脚手架·可删]

**陈述**：设 a ≥ 0，f : ℝ → ℝ。则 ∫_{t > a} f(t) d(dt/t) = ∫_{t > a} f(t)/t dt。

**作用**：乘性 Haar 测度与 Lebesgue 测度在正半轴射线上的记号换算，无数学内容。

**依据**：[^260]

### New.integrableOn_laplace_of_abs_le [黑盒·保留]

**陈述**：设 E : ℝ → ℂ 可测，且对 v ≥ 0 有 |E(v)| ≤ C e^v。若 re s > 2，则 v ↦ E(v) e^((1-s)v) 在 (0, ∞) 上可积；即要作为积分 ∫_0^∞ E(v) e^((1-s)v) dv 使用的 Laplace 型表达在 re s > 2 时收敛。

**作用**：把只在 v ≥ 0 一侧给出的指数增长界翻译成半平面 re s > 2 里的可积性，为 L 函数的 Melling 型积分写法的收敛性兜底。

**依据**：[^261]

### New.le_norm_regularL_and_norm_deriv_le [核心命题]

**陈述**：设 χ 为模 N 的 Dirichlet 特征，l ≥ 10^10，N ≤ e^l；若 χ² 为特征为主题，则设 𝖿_χ = regularL χ 在 1 的 1/l 邻域内满足 |𝖿_χ| ≥ 1/l。则对 re s ≥ 1 - l^(-25)、|s| ≤ e^l 的 s 有
|𝖿_χ(s)| ≥ 8 / l^22，|𝖿_χ'(s)| ≤ 2 l^3。

**作用**：零自由区估计。它把"1 附近离零不远"升级为"薄条内 𝖿_χ 不弱于 l^(-22)、导数不高于 l^3"，是 Tauberian 型定理中"F 在 1 附近全纯且有中等增长"这一条前提的直接来源。

**依据**：[^262]

**重述思路**：沿实向平移 v = s + 2η（η = l^(-25)）。闭球 closedBall s (2η) 内每点满足 re ≥ 1 - 1/(2l)、|z| ≤ 2 e^l，故用 norm_deriv_regularL_le 得球内每点 |𝖿_χ'| ≤ 2 l³；闭球上的中值不等式给 |𝖿_χ(v) - 𝖿_χ(s)| ≤ 4/l^22。另由 div_pow_le_norm_regularL 得 |𝖿_χ(v)| ≥ 12/l^22。三者合起来：|𝖿_χ(s)| ≥ 12/l^22 - 4/l^22 = 8/l^22，导数界在 s 点直接读出。

**依据**：[^262]

### New.norm_sum_jacobiSym_ordCompl_le [核心命题]

**陈述**：设 δ > 0，n ∈ ℕ 的奇部 n° 不是完全平方，X ∈ ℕ。则
|∑_{v ∈ (0, X]} (-v | n°)| ≤ 2 (1 + 2/δ) n^(1/2 + δ/2)，
其中 (-v | n°) 为雅可比符号。

**作用**：二次扭里的部分和估计：奇部非平方时给出一项松弛 2/δ 的界，后续平方类对求和借此让步。

**依据**：[^263]

**重述思路**：由底层估计 |∑_{v ≤ X} (-v | n°)| ≤ 2 √n° (1 + log n°)（要求 n° 为奇数且非平方）用 n° ≤ n、√n° ≤ √n 放大为 2 √n (1 + log n)，再用 log n ≤ n^(δ/2)/(δ/2) 与 1 ≤ n^(δ/2) 得 1 + log n ≤ (1 + 2/δ) n^(δ/2)，合并得 2 (1 + 2/δ) n^(1/2 + δ/2)。

**依据**：[^263]

### New.exists_mul_abs_gaussianMonomial_mul_le [脚手架·可删]

**陈述**：设 A > 0。则存在 C > 0，使对一切 u > 0 与正整数 n, m 有
u |w(n u)| |w(m u)| ≤ C u^(1 - 2A) (n m)^(-A)（w(x) = x^j e^(-π x²)）。

**作用**：两因子的 Gauss 权乘积界，把双线性项吸收成 u^(1-2A)(nm)^(-A) 形。常数取 C²，素材为单因子界 |w(z)| ≤ C z^(-A)。

**依据**：[^264]

### New.exists_summable_ge_of_isSquare_ordCompl [脚手架·可删]

**陈述**：设 σ > 1/2。则存在非负可和函数 W : ℕ+ × ℕ+ → ℝ，使凡 nm 的奇部为完全平方（即 nm = l² 或 2l²）的 (n, m) 满足 (nm)^(-σ) ≤ W(n, m)。

**作用**：给"平方类对"上的二重和提供可和控制，把 nm 是平方或二倍平方的那些对的 (nm)^(-σ) 统一切下。

**依据**：[^265]

**重述思路**：取 W 为"nm 的奇部是平方"对上 (nm)^(-σ) 的指示函数，可和性来自 Nat.summable_rpow_isSquare_ordCompl 2，非负性来自 rpow 非负。

**依据**：[^265]

### New.signMatrix [重复·可并]

**陈述**：给定符号函数 s : n → ℤˣ（值 ±1），signMatrix s 是元素 (s i : ℂ) 的对角复矩阵。

**作用**：对角矩阵与其对角元素之间的记号对应，无数学内容。源码在本块中其后只有 @[simp] 属性标记。

**依据**：[^266]

### 黑盒清单

- New.poisson_summation_gaussianMonomial：[^256] —— Gauss 权 w(z) = z^j e^(-π z²) 的泊松求和：∑_{n∈ℤ} e^(2πi a n) w(n/t) = i^j t ∑_{n∈ℤ} w((n+a) t)。
- New.two_mul_gaussianTheta：[^257] —— 奇偶性 j 且 Φ(0) = 0 时 ℤ 上和等于 ℕ+ 上和的两倍。
- New.hasSum_mul_gaussianMonomial_of_classes：[^258] —— ℤ 上和可按模 q 类分解后按 Φ 加权。
- New.hasSum_invDFT_mul_gaussianMonomial：[^259] —— 逆 DFT 系数乘权时，类上和汇成 ℤ 上和并出现因子 i^j t。
- New.integrableOn_laplace_of_abs_le：[^261] —— v ≥ 0 上 |E| ≤ C e^v 保证 re s > 2 时 Laplace 型积分收敛。

**本块读不通处**：无。

<!-- block L09_mellin_gaussianThetaSeries_sub_half | level 9 | purity 9度 | verify PASS -->

纯度：9度

## 阿代尔的标准加性特征，与主特征 L 函数的导数估计、右半平面下界、Jacobi 符号和的 Pólya–Vinogradov 界、Gaussian 权之逆幂衰减

整块是四组彼此独立的解析工具，围绕一条共同的主线：**若 χ 为主特征，则 𝖿_χ 在 s = 1 附近的行为（|s − 1| 小或大两个情形）都要被控制住，才能把一个"3-4-1 型"的四次幂不等式变成对 |𝖿_χ| 的幂次下界**。记号统一为：𝖿_χ = regularL χ，即 L(s, χ)，当 χ 为主特征时再乘 (s − 1)/s；l 为控制模数的大参数，N 为特征模数；w(x) = gaussianMonomial j x = x^j e^(−π x²)。上层已给出的两条本块依赖是 differentiableAt_regularL（𝖿_χ 在 re s > 0 全纯）与 |w(t)| ≤ 3 e^(−2t)（t ≥ 0）。

### 一、阿代尔环上的标准加性特征

#### New.stdAddChar —— 无限位点上"实部求和"的快变振荡因子与有限部分 ψ_f 之积（[黑盒·保留]）

**陈述**：𝔸 E 上的标准加性特征是
  stdAddChar(x) = 𝐞( −∑_{w | ∞} 2·Re x_w ) · ψ_f(x_f)，
其中 x = (x_∞, x_f)，x_∞ 遍历 E 的全部无限位点，Re 为实部，𝐞 为 z ↦ exp(2πi z)，ψ_f 为有限阿代尔环的标准加性特征（E 中任一元素经迹映射到 ℚ 的 𝐞）。按文档串的写法，它就是无限位点上的 exp(−2πi ∑_w 2 Re x_w) 与有限部分 ψ_f 的乘积。

**作用**：这是整个阿代尔侧（Poisson 求和、Mellin 型积分、局部–整体分解）唯一需要的"整体加性特征"对象。它把无限部分取成实部线性的振荡因子，正是后文 Gaussian 权与 θ 函数出现在 𝐞(·) 之内的原因。

**依据**：[^267]

**证明思路**：只需验证两条特征公理——零元映到 1（simp 一步），以及加法映到乘法（把 mul_add、有限和的可加拆分与 ψ_f 的加性一起展开，再 grind 收尾）。

**说明**：源码在本块只给出"当 E 全复时 𝔸 E 即阿代尔环"一句语境，未在签名里列出 E 的额外假设；B 稿也不补。

### 二、主特征 L 函数在 s = 1 附近的两种控制

#### New.norm_deriv_regularL_le —— s = 1 附近的 Cauchy 导数估计（[核心命题]）

**陈述**：设 l ≥ 10¹⁰、特征模数 N ≤ e^l。若复数 s 满足 Re s ≥ 1 − 1/(2l) 且 |s| ≤ 2 e^l，则
  |𝖿_χ'(s)| ≤ 2 l³。

**作用**：给出 𝖿_χ 在 s = 1 附近的导数是小量（O(l³)）。这一步是 Taylor 展开类估计——把 𝖿_χ 在一段圆周上统一界住，才能在 s = 1 附近抽出一阶导数。

**依据**：[^268]

**证明思路**：按"先找圆盘、再在圆周上统一估计、最后用 Cauchy 导数公式"三步行进：以 s 为心、半径 1/(2l) 取闭圆盘，由 |Re s| ≤ |s|、1 + l ≤ e^l 可知圆盘上每点 z 满足 Re z ≥ 1 − 1/l 且 |z| ≤ 3 e^l；在圆盘内部 𝖿_χ 全纯（用 differentiableAt_regularL），圆周上由 norm_regularL_le_sq 知 |𝖿_χ| ≤ l²；Cauchy 导数估计给出 |𝖿_χ'(s)| ≤ l² / (1/(2l)) = 2 l³。

#### New.div_pow_le_norm_regularL —— 右半平面上的幂次型下界 |𝖿_χ(s)| ≥ 12/l²²（[核心命题]）

**陈述**：设 l ≥ 10¹⁰、N ≤ e^l；再设"1 附近"假设：若 χ² 为主特征，则对任意 |z − 1| ≤ 1/l 的复数 z 有 |𝖿_χ(z)| ≥ 1/l。则对任意满足 Re s ≥ 1 + l^(−25) 且 |s| ≤ (3/2) e^l 的 s，有
  |𝖿_χ(s)| ≥ 12 / l²²。

**作用**：这是零点自由区论证的"输出口"：在 1 的右侧、且 |s| 不含很大时，|𝖿_χ| 不会太靠近 0，且这个下界只损失 l 的一个负幂次（−22），足够喂给后面的 3-4-1 估计与 (L'/L) 的估计。注意主/非主与"s 是否靠近 1"两种情形在这里被分别处理，正是因为它要摆平 s → 1 处的零点。

**依据**：[^269]

**删去了**：源码变量声明中重复给出的 h_near、h_re、h_norm（一份用于后续声明、一份被 include 进来的同形描述），合并为陈述里的三条假设。理由：两种写法是同一组假设的重复陈述，不影响量化范围。**依据**：[^270]

**证明思路**：对"χ² 为主特征且 |s − 1| ≥ 1/l"与"χ² 为主特征且 |s − 1| < 1/l"（并上 χ² 非主）两种情形分头处理。前者用 3-4-1 型四次幂不等式 pow_three_le_mul_norm_regularL_pow（取 η = l⁻²⁵），把已证的界 (1/l²⁵)³ 与待证量 12/l²² 经四次幂联系起来：两边四次方后比较系数 256·12⁴ ≤ l⁶，约去正因子即得结论。后者由"1 附近"假设直接给出 |𝖿_χ(s)| ≥ 1/l ≥ 12/l²²（因 l ≥ 1）。

**读不通提示**：源码末尾另有 variable (h_near : χ² = 1 → …) (h_re : 1 − 1/l^25 ≤ s.re) (h_norm : ‖s‖ ≤ rexp l) 与 include，其 h_re 出现在 1 的左侧，与本条及后文用到的 1 + l⁻²⁵ 不一致；它只作变量声明、不在本块任何一个声明里被使用，故未纳入陈述。

### 三、Jacobi 符号部分和的 Pólya–Vinogradov 界

#### New.norm_sum_jacobiSym_le —— 非平方奇数模下 Jacobi 符号和的初等界（[核心命题]）

**陈述**：设 m 为奇数且不是完全平方数，X 为自然数。则对 Jacobi 符号 (−v/m)（在 v = 1, …, X 上取值，0 < v ≤ X）有
  |∑_{0 < v ≤ X} (−v/m)| ≤ 2 √m (1 + log m)。

**作用**：把"二次扭动的系数和"与 m 的关系降到 √m·log m 量级，是二次扭动中 L 函数大小估计的基础一块。源码中它只依赖"m 奇且非平方 ⇒ (·/m) 为非主特征"这一事实。

**依据**：[^271]

**证明思路**：先由 m 奇得 m ≠ 0；再取与 Jacobi 符号相符的 Dirichlet 特征 ψ；用 (−v/m) = (−1/m)(v/m) 把常数符号 ψ(−1) 提出求和，模为 |ψ(−1)|·|∑_{0<v≤X} ψ(v)|；由 |ψ(−1)| ≤ 1 与 ψ 非主（即 Pólya–Vinogradov 不等式 polya_vinogradov）得 2√m(1 + log m)。

**说明**：源码签名中矩阵参数 J 出现于上下文变量 (J : Matrix n n ℂ)，但不是本条陈述的组成部分。

### 四、Gaussian 权的任意逆幂衰减

#### New.exists_abs_gaussianMonomial_le_rpow —— C_A x^(−A) 型的权衰减（[核心命题]）

**陈述**：对任意 A > 0，存在常数 C > 0，使得对一切实数 x > 0 有
  |x^j e^(−π x²)| ≤ C · x^(−A)。
源码给出的取法是 C = 3 A^A，即 |w(x)| ≤ 3·A^A·x^(−A)。

**作用**：Gaussian 权比任何逆幂都小，这是 Mellin 变换的绝对收敛性以及"把因子 x^(−A) 从积分里剥出去"的来源；显式的 C = 3 A^A 让常数随 A 的增长被看清。

**依据**：[^272]

**证明思路**：先由上层界 |w(x)| ≤ 3 e^(−x)；再在尺度 x/A 上由 1 + t ≤ e^t 得 e^(−x) ≤ (A/x)^A；由 e^(−x) ≤ 1 得 e^(−2x) ≤ e^(−x) ≤ (A/x)^A，故 3 e^(−2x) ≤ 3(A/x)^A；最后用指数运算化简成 3 A^A x^(−A)。

### 黑盒清单

- New.stdAddChar：[^267] —— 断言 𝔸 E 上存在标准加性特征，值为无限位点实部求和的 𝐞 因子乘有限部分 ψ_f（本块不展开 ψ_f 的构造，ψ_f 在 L11 另行翻译）。
- New.norm_gaussianMonomial_le（上层已翻）：在 [^272] 的证明中被引用 —— 断言 t ≥ 0 时 |t^j e^(−π t²)| ≤ 3 e^(−2t)。
- New.norm_regularL_le_sq、New.differentiableAt_regularL、New.pow_three_le_mul_norm_regularL_pow、New.polya_vinogradov：在 [^268] 与 [^269]、[^271] 中被引用的底层估计 —— 分别给出 𝖿_χ 在较大圆盘上的上界、其在 re s > 0 的全纯性、3-4-1 型的四次幂不等式、以及 Pólya–Vinogradov 不等式。

**本块读不通处**：
- New.div_pow_le_norm_regularL：[^270] 的 include 变量中 h_re 为 1 − 1/l^25 ≤ s.re，而该条结论需要的是 1 + 1/l^25 ≤ s.re，二者不一致；因该处只是变量声明、本块内无声明使用它，未据此改写下界。
- New.norm_deriv_regularL_le、New.norm_sum_jacobiSym_le、New.exists_abs_gaussianMonomial_le_rpow 的签名中，l、χ、N、j 等符号来自本块之外的 variable 声明，本块源码未逐字给出其量化前提；B 稿按证明体中出现的用法陈述，未补充源码未说明的假设。

<!-- block L10_stdAddChar | level 10 | purity 9度 | verify PASS -->

纯度：9度

本块共 6 个声明：1 个定义（有限 adele 上的标准加法特征 ψf）、1 个定理（Pólya–Vinogradov 初段和上界）、3 个引理（L 函数在 re s = 1 附近的平方上界、3-4-1 不等式的下界推论、Jacobi 符号作为 Dirichlet 特征的构造与非主性）。

## 主线上所需的三件解析工具：ψf 的定义、Pólya–Vinogradov 界、L 函数在 re s = 1 附近的上界与下界

### Pólya–Vinogradov 不等式（初段和形式）
**陈述**：设 χ 是模 q 的非主 Dirichlet 特征（q 满足 [NeZero q]）。则对一切 X ∈ ℕ，
‖∑_{1 ≤ v ≤ X} χ(v)‖ ≤ 2·√q·(1 + log q)。
**作用**：本块唯一的算术部分的显式界。它把"任意长度的部分和"压到 q 的平方根量级，后面 QuadraticTwist 中整条 0-密度论证只依赖它（不依赖大筛）。
**思路**：把 χ 换成诱导它的本原特征 ψ（模 M ∣ q），写 q = M·r；对 ψ 用 Tau Ceti 的初段和界，代价是多出一个 2^ω(r) 因子，再用求除数界 2^ω(r) ≤ 2√r、log M ≤ log q 和 √(Mr) = √M·√r 收掉。这里舍去的是"χ 是 changeLevel 得到"的中间重写，保留它在估计中的角色：这也是把"一般特征"化归为"本原特征"的通用套路——非本原性只用一次，代价只是一个除数因子。
**依据**：[^273]

### F_χ 在 re s = 1 附近的平方增长界
**陈述**：设 χ 模 N（[NeZero N]），l ≥ 10^10，N ≤ e^l。若 re s ≥ 1 − 1/l 且 ‖s‖ ≤ 3e^l，则 ‖F_χ(s)‖ ≤ l^2。这里 F_χ = regularL χ，即 L(s, χ)，χ 为主特征时再乘 (s − 1)/s。
**作用**：为下一层给出"0 附近的 L 值不会失控"的上侧控制：在宽 1/l 的带状区域和长度 e^l 的量级内，L 至多增长到 (log 量级)^2。
**思路**：先在 re s ≥ 1/2 用 Tau Ceti 的右半平面线性界 |F_χ| ≤ 8N|s|，再对 g(z) = F_χ(z)/(z − (s − 2)) 应用三线定理：竖条取 re z ≥ re s + 2/l − 1/3（右边界落在 re z ≥ 1 + 1/l，那里 |g| ≤ 1 + l；左边界 |g| ≤ e^(3l)，在 s 处权重 1 − 6/l），于是 e^(3l) 那一侧只贡献 e^(3l·6/l) = e^18 ≤ 3^18，最终 |F_χ(s)| = 2|g(s)| ≤ 2·3^18·(1 + l) ≤ l^2。分母 (z − (s − 2)) 的作用是把 F_χ 在 1 附近的控制换成有界性，同时它在条带内模长 ≥ 1、在 s 处恰为 2。中间的重写（把右边界上的界归约到 ‖L(s, χ)‖ ≤ 1 + log N 型界、以及各因子放大）已折叠。
**依据**：[^274]

### 3-4-1 不等式给出的逆向下界
**陈述**：设 l ≥ 10^10，N ≤ e^l（由 section 的 include 带入），0 < η ≤ 1；s ∈ ℂ 满足 re s ≥ 1 + η、‖s‖ ≤ (3/2)e^l，并且满足距离条件：若 χ² 是主特征则 ‖s − 1‖ ≥ 1/l。则
η^3 ≤ 256·l^7·‖F_χ(s)‖^4。
**作用**：把 3-4-1 不等式 |L(σ,1)^3 L(σ+it,χ)^4 L(σ+2it,χ²)| ≥ 1 转成对 |F_χ| 的逆向下界——这是 0-free 区域论证中"在 1 右侧 L 不能太小"的来源。
**思路**：取三点 σ = re s、s、s₂ = s + i·im s。平凡特征部分用 |L(σ,1)| ≤ 1 + 1/η ≤ 2/η；χ 部分用 |L(s,χ)| ≤ 2l|F_χ(s)|（距 1 至少 1/l 使除去的因子 s/(s−1) 不超过 l）；χ² 部分先同样化为 2l|F_χ²(s₂)|，再对 s₂ 用上一节的平方界得 ≤ 2l^3。代回 (2/η)^3·(2l|F_χ|)^4·2l^3 得 256·l^7·|F_χ|^4。本声明中的 l、N 由 include 给出，签名里不重复列出。
**依据**：[^275]

### 有限 adele 上的标准加法特征 ψf
**陈述**：存在 𝔸f E 的加法特征 ψf，取值于 Circle，使得对 E 中任一与 x 相差一个 Ô E 中元素（即 x − a 整）的 a，有 ψ_f(x) = exp(2πi·Tr_{E/ℚ}(a))。
**作用**：为本块之外的解析部分（自守形式 / 功能方程一侧）提供有限部分的标准特征；在本块四条解析命题中只作为记号出现，不必跟进构造。
**思路**：𝐞 ∘ Tr 在代数整数上取 1（代数整数的迹为整数），故它沿满射 E → 𝔸f E ⧸ Ô E 下降，再与商映射 𝔸f E → 𝔸f E ⧸ Ô E 复合，得到 𝔸f E 上的加法同态，最后转成取值于圆周的加法特征。
**依据**：[^276]

### Jacobi 符号作为 Dirichlet 特征
**陈述**：（a）对任意 b ∈ ℕ，存在模 b 的复 Dirichlet 特征 ψ，使 b ≠ 0 时对所有 v ∈ ℤ 有 ψ(v) = J(v | b)。（b）若 m 为奇数且不是平方，则任一处处等于 J(· | m) 的模 m 特征 ψ 都不是主特征。
**作用**：让 (·/m) 进入 Dirichlet 特征的世界，从而可以引用 Pólya–Vinogradov；非主性是引用该不等式前必须验证的前提（这正对应本块之外 norm_sum_jacobiSym_le 的用法）。其中 b ≠ 0 这个前置条件保留原样，未加强也未弱化。
**思路**：（a）对 b 做素数归纳：b = 0 平凡，b = 1 取主特征，b = p·b' 时把归纳所得的特征再扭乘以 Legendre 符号（·/p）。（b）把 m 写成 c²·a（a 无平方因子），a ≠ 1 有奇素因子 p。反设 ψ = 1：在 mod m 的单位上，J(v | c)²·J(v | p)·J(v | b) = 1，截断得 J(v | c)² = 1，于是 Legendre 符号的扭乘在单位上恒为 1，经 changeLevel 退化为主特征，与扭乘非主性引理 legendreTwist_ne_one 矛盾。
**依据**：[^277]、[^278]

### 黑盒清单
- New.fourierChar_trace_eq_one：[^279] —— 对 ℤ 上的代数整数 a，𝐞(Tr_{E/ℚ} a) = 1（即迹落在 ℤ 中）。
- 本块内引用的外部引理（源码块外，未展开）：Tau Ceti 的 norm_sum_Icc_changeLevel_le（诱导特征的初段和界）、DirichletCharacter.norm_LSeries_le_one_add（re s > 1 时 |L(s,χ)| ≤ 1 + log N）、norm_LSeries_product_ge_one（3-4-1 不等式）、legendreTwist_ne_one；本仓库前节的 norm_regularL_le_linear（[^280]）、norm_LSeries_le_mul_norm_regularL（[^281]）、norm_le_interp_of_mem_verticalClosedStrip'（三线定理）。

**本块读不通处**：[^275] 的签名中 l、N 未出现在参数列表里（由 section 变量与实际参数 χ 配合 include hl hN 带入），单独读签名会以为 l、N 是自由的；已按源码补注。除此之外无。

<!-- block L11_ψf | level 11 | purity 9度 | verify PASS -->

纯度：9度

## 有限阿代尔类、迹处取值为 1 的加法特征，与 L 函数的线性增长控制

### 结构扫描

本块七条声明按题材分成三组，彼此之间没有依赖关系，只是被归在同一个翻译块里：

- **群论组（1 条）**：New.mk_algebraMap_surjective——本块唯一真正的主命题，说 E 在有限阿代尔环中的像扫过模 Ô 的每一个类。
- **特征组（1 条）**：New.fourierChar_trace_eq_one——整元的迹是整数，故标准加法特征在该处取 1，为本块主命题所服务的加法特征公式提供输入。
- **解析组（5 条）**：从 PolyaVinogradov 的除子个数估计，到 LFunctionGrowth 中由"L 与它的正则化 𝖿_χ 之比"得到的三条线性增长界。它们支撑后续块对的 L 函数的增长控制，与本块第一个命题并不相扣。

### New.mk_algebraMap_surjective

**陈述**：设 E 为数域，Ô E 为在一切有限位处取整的有限阿代尔子环，𝔸f E 为 E 的有限阿代尔环。沿自然映射把 E 送入 𝔸f E，再投影到商 𝔸f E / Ô E，得到的映射 E → 𝔸f E / Ô E 是满射：模 Ô 的每一个有限阿代尔类都含有 E 的一个元素。

**作用**：本块的主命题。它把商空间 𝔸f E / Ô E 认作 E 的像，从而允许用 E 的整体元素来代表每一个类——这正是把"类"与"数"对起来的唯一依据。

**依据**：[^282]

**证明思路**：取定类 ⟨x⟩，用"x 减去某个 E 的元素后未落在 Ô 之外"取到 a : E，再由"同类当且仅当差落在 Ô 内"把这一差直接翻成商中的等式 ⟨x⟩ = ⟨a⟩。两步的量化范围与原签名完全一致，未做任何改写。

### New.fourierChar_trace_eq_one

**陈述**：对 E 中在 ℤ 上整的元素 a，有 𝐞(trace ℚ E a) = 1，即 exp(2πi · Tr_{E/ℚ} a) = 1。

**作用**：这是本块唯一的"特征取值"事实，用来在加法特征 𝐞 下把整元的迹看成平凡。

**依据**：[^279]

**证明思路**：把 𝐞(y) = 1 化成 y ∈ ℤ；所取的整数就是 a 在环整数环 𝓞 E 中的迹，再用 𝓞 E 上迹与 E ⊃ ℚ 上迹相合这一点把二者等同。**依据**：[^279]

### New.regularL_eq（正则化函数的取值）

**陈述**：当 re s > 1 时，正则化函数 𝖿_χ 满足 𝖿_χ(s) = L(s, χ) · (s − δ) / s，其中 δ 在 χ 为主特征时取 1，否则取 0。

**作用**：这是解析组的总入口：把 𝖿_χ 在收敛半平面内完全还原成 L(s, χ) 与一个显式二因子之积，后面两条界都建立在它之上。

**依据**：[^283]

**证明思路**：先由 re s > 1 得 s ≠ 0；把 𝖿_χ 的定义与整化函数展开、并把 Dirichlet 级数换回 L 函数；再按"χ 是否为主特征"分两种情形：主情形借 s ≠ 1 消去因数后用多项式恒等收尾，非主情形直接用域运算收尾。**依据**：[^283]

### New.norm_sub_ite_le

**陈述**：设 p 为任意命题。若 re s ≥ 1/2，则 |s − δ| ≤ |s|，其中 δ 在 p 成立时取 1、不成立时取 0。

**作用**：把 New.regularL_eq 中的二因子 |s − δ| 控制在 |s| 以内；在后续应用里 p 就是"该特征为主特征"。

**依据**：[^284]

**证明思路**：比较两边非负数的平方：p 成立时归结为 (re s − 1)² ≤ (re s)²，由 re s ≥ 1/2 线性推出；p 不成立时两边相同。**依据**：[^284]

### New.norm_regularL_le_linear（正则化函数的线性增长）

**陈述**：设 N 为 χ 的模。若 re s ≥ 1/2，则 |𝖿_χ(s)| ≤ 8 N |s|。

**作用**：把 𝖿_χ 在主干半平面右半边上的增长压成线性，是后续估计 L 函数增长时可直接引用的界。

**依据**：[^280]

**证明思路**：先在"re z > 1/2 且 z ≠ 1"的开集上做逐点估计，分主、非主两种情形：主情形把 𝖿_χ = (z − 1)/z · L 拆开，用 L 函数在实部 > 0、z ≠ 1 处的规范界 χ.norm_LFunction_le 以及 norm_sub_one_div_mul_le 给出的比值界，合并成 8N|z|；非主情形用 χ.norm_LFunction_le_level_mul_norm_div_re 给出的 |L| ≤ N|z| / re z，再以 re z ≥ 1/2 放大到 8N|z|。由于该估计在开半平面挖去 z = 1 后成立，且 𝖿_χ 在 re s > 0 上全纯，用连续延拓把它拓到闭半平面 re s ≥ 1/2 上。**依据**：[^280]

### New.norm_LSeries_le_mul_norm_regularL（反向估计）

**陈述**：设 l ≥ 1 且 re s > 1，并设当 χ 为主特征时 |s − 1| ≥ 1 / l。则 |L(s, χ)| ≤ 2 l |𝖿_χ(s)|。

**作用**：这是 New.regularL_eq 的反向应用——把 New.norm_regularL_le_linear 这类对 𝖿_χ 的界反过来转成对 L(s, χ) 的界；主特征情形须让 s 离开 1 至少 1 / l。

**依据**：[^281]

**证明思路**：先由 re s > 1 得 |s| > 1；再证 |s| ≤ 2l|s − δ|：主情形用 |s − 1| ≥ 1/l 与三角不等式；非主情形只用 l ≥ 1。最后把 |L| 写成 (|L|/|s|)·|s|，代入上一步，并用 New.regularL_eq 认出后一项就是 2l|𝖿_χ(s)|。**依据**：[^281]

### 其余两条（PolyaVinogradov 内部工具）

以下两条只在 PolyaVinogradov.lean 内部使用，属于其它证明的技术步骤，与本块主线无关，本稿不再重述，仅供查阅。

- New.two_pow_omega_le_two_mul_sqrt：[^285] —— 对 r ≠ 0 有 2^(ω r) ≤ 2√r，其中 ω r 为不同素因子个数（私有辅助引理）。

**删去了** 该引理的三步证明（平方根换自然数平方根 → 不同素因子幂界 → 约数个数界），理由是它为本块之外的 Polya-Vinogradov 论证服务，读者读本块主线无需跟入。**依据**：[^285]

### 黑盒清单

- New.mk_algebraMap_surjective：[^282] —— 模 Ô 的每个有限阿代尔类都含 E 的元素。
- New.fourierChar_trace_eq_one：[^279] —— 整元的迹处加法特征取 1。
- New.norm_regularL_le_linear：[^280] —— re s ≥ 1/2 时 |𝖿_χ(s)| ≤ 8 N |s|；若读者只需结论，可直接引用。
- New.norm_LSeries_le_mul_norm_regularL：[^281] —— 远离 s = 1 时 |L(s, χ)| ≤ 2 l |𝖿_χ(s)|。
- New.two_pow_omega_le_two_mul_sqrt：[^285] —— 2^(ω r) ≤ 2√r（r ≠ 0）。

**本块读不通处**：
- New.norm_regularL_le_linear 的证明引用了 χ.norm_LFunction_le、χ.norm_LFunction_le_level_mul_norm_div_re、norm_sub_one_div_mul_le、dense_compl_singleton、differentiableAt_regularL 等外部事实，本块源码未给出它们的陈述，本稿只能按名称与使用位置描述其数学含义，无法核实其精确形式。
- New.two_pow_omega_le_two_mul_sqrt 的证明中 pow_cardDistinctFactors_le_zeta_pow 与 zeta_pow_succ_apply_le_card_divisors_pow 的具体形式同样未在本块给出，A 稿中的对应描述为按名称推断，未能核实。

<!-- block L12_mk_algebraMap_surjective | level 12 | purity 9度 | verify PASS -->

纯度：9度

## 有限阿代尔的强逼近：每个有限阿代尔可由一个数域元素平移进整阿代尔

### New.exists_sub_mem_Ô —— 有限阿代尔“近似整化”
**陈述**：设 E 为代数数域，𝔸f E 为其有限阿代尔环，Ô E 为在每个有限位都整的有限阿代尔构成的子环。则对任意 x ∈ 𝔸f E，存在 a ∈ E 使得 x - a ∈ Ô E。即每个有限阿代尔都是“一个 E 中元素 + 一个整有限阿代尔”。
**作用**：这是把任意有限阿代尔拉回整阿代尔的一步，也是下面线性增长估计（对 L(s, χ) 在 s.re ≥ 1/2 上给出 ‖L‖ ≤ 8N‖s‖ 型界）所依赖的输入链路的一部分：有了它，就可以用一个整阿代尔去代替 x - a 而不必无条件地处理整性；换言之，整性这一强逼近结论在后面被当作已知事实使用。
**依据**：[^286]

**删去了** “存在元素 a 的像”与“原像的开性、fun_prop 自动判定”等证明内部细节，理由：这些是强逼近的常规技术步骤，对主线陈述无增益。**依据**：[^286]

### 黑盒清单
- denseRange_algebraMap_finAdele（E 在 𝔸f E 中稠密）：[^286] —— 源码在本条证明中以已见引理形式直接调用，其本身在上一层给出，本块不再展开。
- isOpen_Ô（Ô E 为开集）：[^286] —— 源码本块只使用其开性，不复述其定义。

**本块读不通处**：无

<!-- block L13_exists_sub_mem_Ô | level 13 | purity 9度 | verify PASS -->


---

## 源码引用对照表


[^1]: `New/Reduction/OneSidedBound.lean:230-262`
[^2]: `New/Reduction/OneSidedBound.lean:234-235`
[^3]: `New/Reduction/OneSidedBound.lean:236`
[^4]: `New/Reduction/OneSidedBound.lean:237-244`
[^5]: `New/Reduction/OneSidedBound.lean:247-255`
[^6]: `New/Reduction/OneSidedBound.lean:256-259`
[^7]: `New/Reduction/OneSidedBound.lean:260-262`
[^8]: `New/Reduction/OneSidedBound.lean:235`
[^9]: `New/Reduction/OneSidedBound.lean:254`
[^10]: `New/Reduction/OneSidedBound.lean:257-258`
[^11]: `New/Reduction/OneSidedBound.lean:260`
[^12]: `New/Reduction/OneSidedBound.lean:237-238`
[^13]: `New/Reduction/OneSidedBound.lean:240-244`
[^14]: `New/Reduction/OneSidedBound.lean:250-253`
[^15]: `New/Reduction/OneSidedBound.lean:257`
[^16]: `New/Reduction/OneSidedBound.lean:262`
[^17]: `New/Reduction/OneSidedBound.lean:194-226`
[^18]: `New/Reduction/OneSidedBound.lean:187-202`
[^19]: `New/Reduction/OneSidedBound.lean:203-207`
[^20]: `New/Reduction/OneSidedBound.lean:208-213`
[^21]: `New/Reduction/OneSidedBound.lean:214-219`
[^22]: `New/Reduction/OneSidedBound.lean:160-169`
[^23]: `New/Reduction/OneSidedBound.lean:220-223`
[^24]: `New/Reduction/OneSidedBound.lean:171-183`
[^25]: `New/Reduction/OneSidedBound.lean:224-226`
[^26]: `New/Reduction/Zeros/Criterion.lean:88-120`
[^27]: `New/Reduction/Zeros/Criterion.lean:94-99`
[^28]: `New/Reduction/Zeros/Criterion.lean:100-105`
[^29]: `Lib/Analytic/QuadraticTwist.lean:800-819`
[^30]: `New/Reduction/Zeros/Criterion.lean:106-111`
[^31]: `New/Reduction/Zeros/Criterion.lean:112-117`
[^32]: `New/Reduction/Zeros/Criterion.lean:38-80`
[^33]: `New/Reduction/Zeros/Criterion.lean:118-120`
[^34]: `New/Reduction/Zeros/PrimeError.lean:76-77`
[^35]: `New/Reduction/Zeros/PrimeError.lean:60-61`
[^36]: `New/Reduction/Zeros/PrimeError.lean:63-69`
[^37]: `New/Reduction/Zeros/PrimeError.lean:60-77`
[^38]: `New/Reduction/Zeros/PrimeError.lean:71-77`
[^39]: `New/Reduction/OneSidedBound.lean:120-158`
[^40]: `New/Reduction/OneSidedBound.lean:185-189`
[^41]: `Lib/Analytic/EntireLFunction.lean:184-187`
[^42]: `New/Reduction/Zeros/Criterion.lean:120-120`
[^43]: `New/Reduction/Data/FieldsAndPlaces.lean:78-92`
[^44]: `Lib/General/NumberTheory/ImaginaryQuadraticField.lean:90-90`
[^45]: `Lib/Analytic/EntireLFunction.lean:143-149`
[^46]: `Lib/Analytic/QuadraticTwist.lean:807-826`
[^47]: `New/Reduction/OneSidedBound.lean:126-158`
[^48]: `New/Reduction/Zeros/Criterion.lean:41-80`
[^49]: `New/Reduction/Zeros/Criterion.lean:64-68`
[^50]: `New/Reduction/Zeros/Criterion.lean:71-73`
[^51]: `New/Reduction/Zeros/Criterion.lean:82-120`
[^52]: `New/Reduction/Zeros/Criterion.lean:83-85`
[^53]: `New/Reduction/Zeros/Criterion.lean:86-89`
[^54]: `New/Reduction/Zeros/Criterion.lean:87-90`
[^55]: `New/Reduction/Zeros/PrimeError.lean:67-69`
[^56]: `New/Reduction/OneSidedBound.lean:187-189`
[^57]: `New/Reduction/OneSidedBound.lean:162-169`
[^58]: `New/Reduction/OneSidedBound.lean:172-183`
[^59]: `Lib/Analytic/EntireLFunction.lean:59-67`
[^60]: `New/Reduction/Zeros/PrimeError.lean:354-382`
[^61]: `New/Reduction/Zeros/PrimeError.lean:326-328`
[^62]: `New/Reduction/Zeros/PrimeError.lean:323-344`
[^63]: `New/Reduction/Zeros/PrimeError.lean:329-339`
[^64]: `New/Reduction/Zeros/PrimeError.lean:330-338`
[^65]: `New/Reduction/Zeros/PrimeError.lean:329`
[^66]: `Lib/Analytic/EntireLFunction.lean:134-138`
[^67]: `Lib/Analytic/EntireLFunction.lean:152-158`
[^68]: `Lib/Analytic/EntireLFunction.lean:179-182`
[^69]: `Lib/Analytic/QuadraticTwist.lean:733-736`
[^70]: `Lib/Analytic/QuadraticTwist.lean:741-798`
[^71]: `Lib/Analytic/QuadraticTwist.lean:183-193`
[^72]: `Lib/Analytic/QuadraticTwist.lean:177-181, 214-222`
[^73]: `Lib/Analytic/QuadraticTwist.lean:179-182`
[^74]: `Lib/Analytic/QuadraticTwist.lean:194-228`
[^75]: `Lib/Analytic/QuadraticTwist.lean:182`
[^76]: `New/Reduction/Zeros/PrimeError.lean:331-333`
[^77]: `New/Reduction/Zeros/PrimeError.lean:339`
[^78]: `Lib/Analytic/EntireLFunction.lean:151-158`
[^79]: `New/Reduction/Data/FieldsAndPlaces.lean:153-153`
[^80]: `New/Reduction/Data/Magnitudes.lean:237-242`
[^81]: `New/Reduction/OneSidedBound.lean:51-69`
[^82]: `New/Reduction/OneSidedBound.lean:250-256`
[^83]: `New/Reduction/OneSidedBound.lean:257-260`
[^84]: `New/Reduction/OneSidedBound.lean:247-260`
[^85]: `New/Reduction/OneSidedBound.lean:76-91`
[^86]: `New/Reduction/OneSidedBound.lean:97-118`
[^87]: `New/Reduction/Zeros/PrimeError.lean:56-56`
[^88]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:126-133`
[^89]: `Lib/Analytic/EntireLFunction.lean:134-182`
[^90]: `Lib/Analytic/EntireLFunction.lean:87-108`
[^91]: `Lib/Analytic/QuadraticTwist.lean:686-729`
[^92]: `New/Reduction/MainInequality.lean:93-169`
[^93]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:197-209`
[^94]: `Lib/Analytic/QuadraticTwist.lean:674-680`
[^95]: `Lib/Analytic/QuadraticTwist.lean:641-650`
[^96]: `Lib/Analytic/ZeroSymmetry.lean:20-24`
[^97]: `New/Reduction/Zeros/PrimeError.lean:153-158`
[^98]: `New/Reduction/Zeros/PrimeError.lean:243-260`
[^99]: `New/Reduction/Zeros/PrimeError.lean:275-294`
[^100]: `New/Reduction/Zeros/PrimeError.lean:327-344`
[^101]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:102-123`
[^102]: `New/Reduction/Data/Existence.lean:757-783`
[^103]: `Lib/General/NumberTheory/ImaginaryQuadraticField.lean:84-84`
[^104]: `Lib/General/NumberTheory/ImaginaryQuadraticField.lean:119-124`
[^105]: `New/Reduction/Data/AdmissibleData.lean:194-194`
[^106]: `New/Reduction/Data/AdmissibleData.lean:200-200`
[^107]: `New/Reduction/Data/AdmissibleData.lean:213-213`
[^108]: `New/Reduction/Data/AdmissibleData.lean:237-237`
[^109]: `New/Reduction/Data/AdmissibleData.lean:92-182`
[^110]: `Lib/Shimura/AbelianScheme/Basic.lean:60-63`
[^111]: `Lib/Shimura/AbelianScheme/Basic.lean:104-107`
[^112]: `Lib/Shimura/ComplexTheta/AppellHumbertData.lean:87-91`
[^113]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:279-336`
[^114]: `Lib/Analytic/Primes.lean:273-346`
[^115]: `Lib/Analytic/QuadraticTwist.lean:308-348`
[^116]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:158-190`
[^117]: `New/Reduction/Zeros/PrimeError.lean:162-172`
[^118]: `New/Reduction/Zeros/PrimeError.lean:214-239`
[^119]: `New/Reduction/Zeros/PrimeError.lean:264-268`
[^120]: `New/Reduction/Zeros/PrimeError.lean:303-321`
[^121]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:86-96`
[^122]: `New/Reduction/Lattices/TwistedLattice.lean:319-329`
[^123]: `Lib/General/NumberTheory/EmbeddingsAndDifferent.lean:90-90`
[^124]: `New/Reduction/Data/AdmissibleData.lean:78-80`
[^125]: `New/Reduction/Data/AdmissibleData.lean:185-186`
[^126]: `New/Reduction/Data/AdmissibleData.lean:197-197`
[^127]: `New/Reduction/Data/AdmissibleData.lean:203-203`
[^128]: `New/Reduction/Data/AdmissibleData.lean:210-210`
[^129]: `New/Reduction/Data/AdmissibleData.lean:222-222`
[^130]: `New/Reduction/Data/AdmissibleData.lean:225-225`
[^131]: `New/Reduction/Data/AdmissibleData.lean:257-257`
[^132]: `New/Reduction/Data/AdmissibleData.lean:277-277`
[^133]: `New/UpperBound/Objects/Rows.lean:276-276`
[^134]: `Lib/Shimura/ComplexTheta/AppellHumbertData.lean:70-73`
[^135]: `Lib/Shimura/ComplexTheta/AppellHumbertData.lean:81-81`
[^136]: `New/Reduction/Zeros/PrimeError.lean:138-143`
[^137]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:59-67`
[^138]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:72-81`
[^139]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:136-139`
[^140]: `Lib/Analytic/QuadraticTwist.lean:667-670`
[^141]: `Lib/Analytic/QuadraticTwist.lean:627-637`
[^142]: `New/Reduction/Data/Existence.lean:429-430`
[^143]: `Lib/Adelic/Unitary/Defs.lean:251-251`
[^144]: `Lib/Adelic/Unitary/Defs.lean:519-529`
[^145]: `Lib/Adelic/Unitary/ComponentsAndBlockSums.lean:574-584`
[^146]: `Lib/Analytic/EntireLFunction.lean:163-177`
[^147]: `Lib/Analytic/EntireLFunction.lean:192-206`
[^148]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:252-273`
[^149]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:156-172`
[^150]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:201-223`
[^151]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:217-226`
[^152]: `Lib/Analytic/Primes.lean:55-65`
[^153]: `Lib/Analytic/Primes.lean:70-85`
[^154]: `Lib/Analytic/Primes.lean:89-97`
[^155]: `Lib/Analytic/Primes.lean:193-252`
[^156]: `Lib/Analytic/Primes.lean:258-268`
[^157]: `Lib/Analytic/QuadraticTwist.lean:245-304`
[^158]: `Lib/Analytic/QuadraticTwist.lean:354-357`
[^159]: `Lib/Analytic/QuadraticTwist.lean:598-621`
[^160]: `Lib/Analytic/QuadraticTwist.lean:654-663`
[^161]: `New/Reduction/Zeros/PrimeError.lean:87-90`
[^162]: `New/Reduction/Zeros/PrimeError.lean:94-100`
[^163]: `New/Reduction/Zeros/PrimeError.lean:130-134`
[^164]: `New/Reduction/Zeros/PrimeError.lean:146-150`
[^165]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:45-50`
[^166]: `New/Reduction/Zeros/PrimeNumberTheorem.lean:146-152`
[^167]: `Lib/General/Groups/CongruenceSubgroups.lean:337-337`
[^168]: `Lib/General/NumberTheory/ImaginaryQuadraticField.lean:86-86`
[^169]: `Lib/Analytic/DirichletTheta.lean:134-136`
[^170]: `Lib/Analytic/DirichletTheta.lean:192-198`
[^171]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:227-237`
[^172]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:241-246`
[^173]: `Lib/Analytic/QuadraticTwist.lean:95-103`
[^174]: `Lib/Adelic/Adeles/Basic.lean:137-143`
[^175]: `Lib/Adelic/Unitary/Defs.lean:198-200`
[^176]: `Lib/Adelic/Unitary/Defs.lean:247-247`
[^177]: `Lib/Adelic/Unitary/Defs.lean:258-269`
[^178]: `Lib/Adelic/Adeles/Basic.lean:144-144`
[^179]: `Lib/Adelic/Unitary/ComponentsAndBlockSums.lean:568-569`
[^180]: `Lib/Adelic/Unitary/Defs.lean:262-269`
[^181]: `Lib/Analytic/DirichletTheta.lean:77-86`
[^182]: `Lib/Analytic/DirichletTheta.lean:180-184`
[^183]: `Lib/Analytic/DirichletTheta.lean:110-112`
[^184]: `Lib/Analytic/DirichletTheta.lean:180-188`
[^185]: `Lib/Analytic/DirichletTheta.lean:311-331`
[^186]: `Lib/Analytic/DirichletTheta.lean:336-349`
[^187]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:127-152`
[^188]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:177-195`
[^189]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:40-51`
[^190]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:185-212`
[^191]: `Lib/Analytic/QuadraticTwist.lean:87-90`
[^192]: `Lib/Analytic/QuadraticTwist.lean:111-131`
[^193]: `Lib/Analytic/QuadraticTwist.lean:144-148`
[^194]: `Lib/Analytic/QuadraticTwist.lean:180-213`
[^195]: `Lib/Analytic/QuadraticTwist.lean:219-240`
[^196]: `Lib/Analytic/QuadraticTwist.lean:552-590`
[^197]: `Lib/Analytic/EntireLFunction.lean:112-124`
[^198]: `Lib/Analytic/Primes.lean:104-135`
[^199]: `Lib/Analytic/Primes.lean:147-185`
[^200]: `Lib/General/Groups/CongruenceSubgroups.lean:197-200`
[^201]: `Lib/Analytic/QuadraticTwist.lean:350-352`
[^202]: `New/Reduction/Zeros/PrimeError.lean:81-85`
[^203]: `Lib/Adelic/Adeles/Basic.lean:119`
[^204]: `Lib/Adelic/Adeles/Basic.lean:91-99`
[^205]: `Lib/Adelic/Adeles/Basic.lean:128-128`
[^206]: `Lib/Adelic/Adeles/Basic.lean:131-131`
[^207]: `Lib/Adelic/Adeles/Basic.lean:218-218`
[^208]: `Lib/Adelic/Adeles/Basic.lean:465-467`
[^209]: `Lib/Analytic/DirichletTheta.lean:60-73`
[^210]: `Lib/Analytic/DirichletTheta.lean:66-73`
[^211]: `Lib/Analytic/DirichletTheta.lean:89-90`
[^212]: `Lib/Analytic/DirichletTheta.lean:94-100`
[^213]: `Lib/Analytic/DirichletTheta.lean:117-124`
[^214]: `Lib/Analytic/DirichletTheta.lean:129-131`
[^215]: `Lib/Analytic/DirichletTheta.lean:251-283`
[^216]: `Lib/Analytic/DirichletTheta.lean:258-282`
[^217]: `Lib/Analytic/DirichletTheta.lean:355-364`
[^218]: `Lib/Analytic/DirichletTheta.lean:381-400`
[^219]: `Lib/Analytic/DirichletTheta.lean:385-396`
[^220]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:44-44`
[^221]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:48-54`
[^222]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:45-95`
[^223]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:53-89`
[^224]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:101-121`
[^225]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:169-177`
[^226]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:171-177`
[^227]: `Lib/Analytic/QuadraticTwist.lean:162-172`
[^228]: `Lib/Analytic/QuadraticTwist.lean:105-107`
[^229]: `Lib/Analytic/QuadraticTwist.lean:135-140`
[^230]: `Lib/Analytic/QuadraticTwist.lean:152-160`
[^231]: `Lib/Analytic/QuadraticTwist.lean:498-542`
[^232]: `Lib/Analytic/QuadraticTwist.lean:503-542`
[^233]: `Lib/General/Groups/CongruenceSubgroups.lean:340-342`
[^234]: `Lib/Analytic/DirichletTheta.lean:72-73`
[^235]: `Lib/Analytic/DirichletTheta.lean:124`
[^236]: `Lib/Analytic/DirichletTheta.lean:265`
[^237]: `Lib/Analytic/DirichletTheta.lean:360`
[^238]: `Lib/Analytic/DirichletTheta.lean:393`
[^239]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:54`
[^240]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:80-83`
[^241]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:110`
[^242]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:171-172`
[^243]: `Lib/Analytic/QuadraticTwist.lean:504-506`
[^244]: `Lib/Analytic/QuadraticTwist.lean:534`
[^245]: `Lib/Analytic/QuadraticTwist.lean:507-508`
[^246]: `Lib/General/Groups/CongruenceSubgroups.lean:337`
[^247]: `Lib/Analytic/DirichletTheta.lean:395`
[^248]: `Lib/Analytic/DirichletTheta.lean:89-100`
[^249]: `Lib/Analytic/DirichletTheta.lean:120-121`
[^250]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:104-107`
[^251]: `Lib/Analytic/PrimeNumberTheorem/Tauberian.lean:54-63`
[^252]: `Lib/Analytic/QuadraticTwist.lean:518-542`
[^253]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:125`
[^254]: `Lib/Analytic/DirichletTheta.lean:289-306`
[^255]: `Lib/Analytic/DirichletTheta.lean:104-106`
[^256]: `Lib/Analytic/DirichletTheta.lean:154-176`
[^257]: `Lib/Analytic/DirichletTheta.lean:140-150`
[^258]: `Lib/Analytic/DirichletTheta.lean:202-220`
[^259]: `Lib/Analytic/DirichletTheta.lean:225-245`
[^260]: `Lib/Analytic/DirichletTheta.lean:368-377`
[^261]: `Lib/Analytic/EntireLFunction.lean:71-82`
[^262]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:128-164`
[^263]: `Lib/Analytic/QuadraticTwist.lean:424-440`
[^264]: `Lib/Analytic/QuadraticTwist.lean:458-470`
[^265]: `Lib/Analytic/QuadraticTwist.lean:475-492`
[^266]: `Lib/General/Groups/CongruenceSubgroups.lean:143-145`
[^267]: `Lib/Adelic/Adeles/AdditiveCharacter.lean:171-178`
[^268]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:238-253`
[^269]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:100-123`
[^270]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:180-182`
[^271]: `Lib/Analytic/QuadraticTwist.lean:410-420`
[^272]: `Lib/Analytic/QuadraticTwist.lean:444-453`
[^273]: `Lib/Analytic/PolyaVinogradov.lean:48-75`
[^274]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:156-233`
[^275]: `Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean:57-95`
[^276]: `Lib/Adelic/Adeles/AdditiveCharacter.lean:158-167`
[^277]: `Lib/Analytic/QuadraticTwist.lean:361-372`
[^278]: `Lib/Analytic/QuadraticTwist.lean:376-406`
[^279]: `Lib/Adelic/Adeles/AdditiveCharacter.lean:152-154`
[^280]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:104-134`
[^281]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:139-151`
[^282]: `Lib/Adelic/Adeles/AdditiveCharacter.lean:146-149`
[^283]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:58-65`
[^284]: `Lib/Analytic/PrimeNumberTheorem/LFunctionGrowth.lean:69-76`
[^285]: `Lib/Analytic/PolyaVinogradov.lean:38-45`
[^286]: `Lib/Adelic/Adeles/Basic.lean:791-794`

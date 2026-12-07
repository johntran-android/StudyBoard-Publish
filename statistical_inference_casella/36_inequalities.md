# 3.6 Inequalities

📊 **Progress:** `9` Notes | `12` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**9 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Theorem 3.6.1 — Chebyshev's inequality** · Định lý 3.6.1 — Bất đẳng thức Chebyshev |
| 1 | [Theorem 3.6.1 — statement and proof](#node-u9zgfoi)<br><sub>Định lý 3.6.1 — phát biểu và chứng minh</sub> |
| 2 | [Theorem 3.6.1 — standard form and interpretation](#node-8q2eo23)<br><sub>Định lý 3.6.1 — dạng chuẩn tắc và ý nghĩa</sub> |
| | **Example 3.6.3 — Conservativeness of Chebyshev's inequality** · Ví dụ 3.6.3 — Tính bảo thủ của bất đẳng thức Chebyshev |
| 3 | [Example 3.6.3 — conservativeness of Chebyshev's bound](#node-nmymxe7)<br><sub>Ví dụ 3.6.3 — tính bảo thủ của chặn Chebyshev</sub> |
| | **Discrete recurrence relations** · Hệ thức đệ quy cho phân phối rời rạc |
| 4 | [Discrete recurrence relations — poisson example and proof](#node-3wnz8p8)<br><sub>Hệ thức đệ quy rời rạc — ví dụ Poisson và chứng minh</sub> |
| | **Theorem 3.6.4 — Gamma distribution identity** · Định lý 3.6.4 — Đẳng thức phân phối Gamma |
| 5 | [Theorem 3.6.4 — statement and proof](#node-pc1n71r)<br><sub>Định lý 3.6.4 — phát biểu và chứng minh</sub> |
| | **Lemma 3.6.5 — Stein's lemma** · Bổ đề 3.6.5 — Bổ đề Stein |
| 6 | [Lemma 3.6.5 — statement and proof via integration by parts](#node-x7i764m)<br><sub>Bổ đề 3.6.5 — phát biểu và chứng minh bằng tích phân từng phần</sub> |
| | **Example 3.6.6 — Expectation of a chi-squared variable** · Ví dụ 3.6.6 — Kỳ vọng của biến Chi bình phương |
| 7 | [Example 3.6.6 — expectation of a chi-squared variable](#node-j3ve8th)<br><sub>Ví dụ 3.6.6 — kỳ vọng của biến Chi bình phương</sub> |
| | **Theorem 3.6.7 — Hwang's theorem** · Định lý 3.6.7 — Định lý Hwang |
| 8 | [Theorem 3.6.7 — statement of Hwang's identity](#node-va86ec1)<br><sub>Định lý 3.6.7 — phát biểu đẳng thức Hwang</sub> |
| | **Example 3.6.8 — Higher moments of Poisson distribution** · Ví dụ 3.6.8 — Mô-men bậc cao của phân phối Poisson |
| 9 | [Example 3.6.8 — application of Hwang's identity to Poisson moments](#node-19ngua9)<br><sub>Ví dụ 3.6.8 — ứng dụng đẳng thức Hwang tính mô-men Poisson</sub> |

---

<a id="node-je90bvn"></a>

<br>

<a id="node-u9zgfoi"></a>

## Theorem 3.6.1 — statement and proof
<sub>Định lý 3.6.1 — phát biểu và chứng minh</sub>

<p align="center"><kbd><img src="assets/6e1agkhaq85.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là cái bất đẳng thức hữu ích nhất chính là Chebyshev: Cho hàm g(x)
> là hàm không âm, thì với mọi số dương r thì P(g(X) ≥ r) ≤ Eg(X) / r
>
>
>
> Chứng minh rất đơn giản:
>
>
>
> Ta sẽ xem vế phải: Eg(X), theo LOTUS, = ∫-inf:inf g(x)fX(x)dx
>
>
>
> Mà vì fX(x) là pdf nên không âm, và g(x) cũng ko âm, nên g(x)fX(x) không âm
> do đó ∫-inf:inf g(x)fX(x)dx, vốn mang ý nghĩa là diện tích của phần bao quanh
> bởi đồ thị hàm số và trục x, xét từ -inf đến inf, thế thì vì phần đồ thị luôn nằm
> trên trục x nên đương nhiên là khi xét trong một phạm vi nhỏ hơn là {x: g(x) >
> r} thì diện tích sẽ nhỏ hơn.
>
>
>
> Do đó ∫-inf:inf g(x)fX(x)dx ≥ ∫{x:g(x) ≥ r} g(x)fX(x)dx
>
>
>
> Mà đến đây thì ta có thể có tiếp kết quả ∫{x:g(x) ≥ r} g(x)fX(x)dx ≥ ∫{x:g(x) ≥ r}
> rfX(x)dx vì đơn giản là sử dụng sự thật là đang xét tích phân trong đoạn mà
> g(x) ≥ r
>
>
>
> ∫{x:g(x) ≥ r} g(x)fX(x)dx ≥ ∫{x:g(x) ≥ r} rfX(x)dx = r ∫{x:g(x) ≥ r} fX(x)dx
>
>
>
> Và cái này ∫{x:g(x) ≥ r} fX(x)dx là gì?
>
>
>
> chính là P({x: g(x) ≥ r}) và nó chính là P(g(X) ≥ r) vì theo định nghĩa P(g(X) ≥ r)
> = P({x: g(x) ≥ r}) chứ gì nữa.
>
>
>
> Vậy ta có  ∫-inf:inf g(x)fX(x)dx ≥ P({x: g(x) ≥ r})
>
>
>
> ⇔ Eg(X) ≥ rP(g(X) ≥ r) ⇔ **Eg(X)/r ≥ P(g(X) ≥ r)
>
>
>
> (Trong stat110 thì hình như gs Blizstein gọi đây là Markov inequality)**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu sâu sắc từng bước chứng minh từ bản chất hình học của tích phân đến định nghĩa xác suất, đồng thời có liên hệ mở rộng rất chuẩn xác về tên gọi.
>
> **🟡 Minor issues**
>
> **1.** *"Vậy ta có  ∫-inf:inf g(x)fX(x)dx ≥ P({x: g(x) ≥ r})"*
>
> Lỗi gõ thiếu hệ số r ở vế phải (đúng ra phải là r * P({x: g(x) ≥ r})). Tuy nhiên ngay dòng tiếp theo bạn đã viết lại đúng là Eg(X) ≥ rP(g(X) ≥ r) nên đây chỉ là sơ suất khi chép/gõ công thức.
>
> **2.** *"khi xét trong một phạm vi nhỏ hơn là {x: g(x) > r}"*
>
> Dấu bất đẳng thức trong tập hợp xét tích phân là {x: g(x) ≥ r} thay vì g(x) > r.
>
>
> **✓ Strengths**
> - Giải thích trực quan và chính xác lý do bất đẳng thức tích phân đầu tiên đúng nhờ tính không âm của g(x) và pdf f_X(x).
> - Hiểu rõ việc thay g(x) bằng hằng số r trên miền tích phân tương ứng để đưa r ra ngoài dấu tích phân.
> - Nhận xét chuẩn xác về mặt thuật ngữ: trong hầu hết giáo trình hiện đại (như Stat 110 của GS. Blitzstein), dạng tổng quát này thường được gọi là bất đẳng thức Markov, còn Casella & Berger lại gọi nó là bất đẳng thức Chebychev.
>
> **💡 Deeper notes**
> - Chứng minh trong giáo trình đang dùng tích phân cho biến ngẫu nhiên liên tục; đối với biến ngẫu nhiên rời rạc, các bước tương tự được thực hiện bằng tổng sigma thay vì tích phân.

**🔗 See also:** [Theorem 5.5.2 — statement and Chebyshev proof](./55_convergence_concepts.md#node-j5m3pa1) · [Theorem 10.1.3 — statement and Chebyshev inequality proof](./101_point_estimation.md#node-u07qsmw)

<br>

<a id="node-8q2eo23"></a>

### Theorem 3.6.1 — standard form and interpretation
<sub>Định lý 3.6.1 — dạng chuẩn tắc và ý nghĩa</sub>

<p align="center"><kbd><img src="assets/t7jxevfdm9.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là cái bdt này áp dụng nhiều nhất là dính tới mean và variance:
>
>
>
> Cho g(x) = (x - μ)² / σ², μ = EX, σ² - VarX, viết constant r ở dạng t²
> cho tiện
>
>
>
> ÁP dụng Chebyshev's inequality:
>
>
>
> P(g(X) ≥ r) ≤ Eg(X) / r
>
>
>
> P((X - μ)² / σ² ≥ t²) ≤ E[(X - μ)² / σ²] / t²
>
>
>
> Xét vế phải E[(X - μ)² / σ²] = E[(X² + μ² - 2Xμ) / σ²]
>
>
>
> = [E(X²) + Eμ² - 2μEX)] / σ²
>
>
>
> = [E(X²) + μ² - 2μ²)] / σ²
>
>
>
> = [E(X²) - μ²)] / σ²
>
>
>
> = [E(X²) - (EX)²)] / σ²
>
>
>
> = Var(X) / σ² = σ² / σ² = 1
>
>
>
> ⇨ (1) ⇔ P((X - μ)² / σ² ≥ t²) ≤ 1 / t² (2)
>
>
>
> Mà xét event (X - μ)² / σ² ≥ t²
>
>
>
> Về bản chất nó là event trong sample space gốc: {s ∈ Ω: (X({s}) - μ)² /
> σ² ≥ t²}
>
>
>
> Mà [X({s}) - μ]² / σ² ≥ t²
>
>
>
> ⇔ |X({s}) - μ) / σ| ≥ t
>
>
>
> Nên {s ∈ Ω: (X({s}) - μ)² / σ² ≥ t²}
>
>
>
> = {s ∈ Ω: |X({s}) - μ) | ≥ σt}
>
>
>
> Chính là (|(X - μ)| ≥ σt)
>
>
>
> Do đó ta có (2) ⇔ **P(|(X - μ)| ≥ σt)  ≤ 1 / t²**
>
>
>
> ⇨ **P(|(X - μ)| ≤ σt)  ≥ 1 - 1 / t²
>
>
>
> Và cái này ý nghĩa là: Nó đem lại một lower bound cho độ lệch  |X - μ| 
> theo σ
>
>
>
> Ví dụ với t = 1, bất đẳng thức cho ta biết P(|(X - μ)| ≤ σ) ≥ 1 - 1 / 1 = 0
>
>
>
> mang ý nghĩa là độ lệch giữa giá trị quan sát được của X với μ phải luôn
> nhỏ hơn σ
>
>
>
> Với t = 2: P(|(X - μ)| ≥ 2σ) ≤ 1/2² = 0.25 nói rằng sẽ có 25% thời gian X
> mang giá trị mà độ lệch của nó so với μ là lớn hơn 2σ**

<br>

<a id="node-nmymxe7"></a>

#### Example 3.6.3 — conservativeness of Chebyshev's bound
<sub>Ví dụ 3.6.3 — tính bảo thủ của chặn Chebyshev</sub>

<p align="center"><kbd><img src="assets/gpumhhiec0q.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/j06m8tih38.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là một ví dụ minh họa cho nhận định rằng tuy bất đẳng thức
> Chebyshev được dùng rộng rãi nhưng nó tương đối là bảo thủ.
>
>
>
> Trong một số distribution, ta có thể có được bound chặt hơn là cái
> bound có từ Chebyshev.
>
> QUAY LẠI SAU

<br>

<a id="node-3wnz8p8"></a>

##### Discrete recurrence relations — poisson example and proof
<sub>Hệ thức đệ quy rời rạc — ví dụ Poisson và chứng minh</sub>

<p align="center"><kbd><img src="assets/f28bc8stsdu.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này là nói về một số identities (tạm hiểu là một số công thức sẵn có)
> rất hữu ích trong nhiều việc tính toán hoặc chứng minh định lý.
> Và có thể xem đây là một bộ các identity có dạng "recursion relation" tức
> là mối quan hệ đệ quy.
>
>
>
> Ví dụ như với Pois(λ) : P(X = x + 1) = λ/(x+1) P(X=x) cho phép ta tính xác
> suất của Poisson recursively bắt đầu từ P(X = 0)
>
>
>
> Thử chứng minh lại xem:
>
>
>
> Ta biết pmf của Pois(λ) fX(k) = P(X = k) = e^-λ λ^k / k! λ > 0 và k = 0,1,...
>
>
>
> P(X = k + 1) = e^-λ λ^(k+1) / (k+1)!
>
>
>
> = e^-λ λλ^k / (k+1)k! = [λ / (k+1)] [ e^-λ λ^k / k! ] 
>
>
>
> = [λ / (k+1)] P(X = k) chứng minh song
>
>
>
> Nói chung là gs cho biết hầu hết các distribution rời rạc đều có identity
> kiểu này

<br>

<a id="node-pc1n71r"></a>

###### Theorem 3.6.4 — statement and proof
<sub>Định lý 3.6.4 — phát biểu và chứng minh</sub>

<p align="center"><kbd><img src="assets/g4v53kde7oa.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem 3.6.4 là nói về một identity như vậy của Γ distribution
> Cho X_α, β ~ Γ(α, β) pdf f(x|α,β) và α > 1. Với mọi a, b ta đều có:
>
>
>
> P(a < X_α, β < b) = βf(a|α, β) - f(b|α, β) + P(a < X_α-1, β) < b)
>
>
>
> Thử chứng minh:
>
>
>
> Theo định nghĩa thì P(a < X_α, β < b) = ∫a:b f(x|α,β) dx
>
>
>
> = ∫a:b [1/Γ(α)β^α] x^(α-1)e^-x/β dx
>
>
>
> = [1/Γ(α)β^α]  ∫a:b x^(α-1)e^-x/β dx  (*) | Đưa constant ra
>
>
>
> Xét cái tích phân, dùng integration by part:
>
>
>
> (công thức là:
>
>
>
> duv = du v + u dv ⇨ ∫d(uv) = ∫ (du v + u dv) =  ∫du v + ∫u dv
>
>
>
> ⇨ uv = ∫vdu + ∫udv ⇔ **∫udv = uv - ∫vdu**)
>
>
>
> **Đặt u = x^(α-1) ⇨** du = (α-1)x^(α-2)dx
>
>
>
> Và dv = e^-x/β dx ⇨ **v = (-β) e^-x/β**
>
>
>
> ⇨ ∫a:b x^(α-1)e^-x/β dx 
>
>
>
> = x^(α-1) (-β) e^-x/β | a:b - ∫(-β) e^-x/β (α-1)x^(α-2)dx
>
>
>
> = - β x^(α-1) e^-x/β | a:b + ∫ β e^(-x/β) (α-1)x^(α-2)dx
>
>
>
> = - [β **b^(α-1) e^-b/β** - β **a^(α-1) e^-a/β]** + ∫ β e^(-x/β) (α-1)x^(α-2)dx
>
>
>
> = β [**a^(α-1) e^-a/β** - **b^(α-1) e^-b/β**] + ∫ β e^(-x/β) (α-1)x^(α-2)dx (1)
>
>
>
> ====
>
>
>
> f(x | α, β) = [1/Γ(α)β^α] x^(α-1)e^-x/β
>
>
>
> ⇨ f(a| α, β) = [1/Γ(α)β^α] a^(α-1)e^-a/β
>
>
>
> ⇨ a^(α-1)e^-a/β = f(a| α, β) Γ(α)β^α
>
>
>
> f(b| α, β) = [1/Γ(α)β^α] b^(α-1)e^-b/β
>
>
>
> ⇨ b^(α-1)e^-b/β = f(b| α, β) Γ(α)β^α
>
>
>
> ====
>
>
>
> ⇨ (1) = β [f(a| α, β) Γ(α)β^α - f(b| α, β) Γ(α)β^α] + ∫ β e^(-x/β) (α-1)x^(α-2)dx 
>
>
>
> = Γ(α)β^α β [f(a| α, β) - f(b| α, β)] + ∫a:b β e^(-x/β) (α-1)x^(α-2)dx
>
>
>
> ⇨ (*) = β [f(a| α, β) - f(b| α, β)] + [1/Γ(α)β^α] ∫a:b β e^(-x/β) (α-1)x^(α-2)dx
>
>
>
> = **β [f(a| α, β) - f(b| α, β)] + [(α-1)/Γ(α)β^(α-1)] ∫a:b x^(α-2) e^(-x/β) dx
>
>
>
> Dùng identity đã biết Γ(α) = (α-1)Γ(α-1)** 
>
>
>
> ⇨ [(α-1)/Γ(α)β^(α-1)] ∫a:b x^(α-2) e^(-x/β) dx
>
>
>
> = [(α-1)/(α-1)Γ(α-1)β^(α-1)] ∫a:b x^(α-2) e^(-x/β) dx
>
>
>
> = [1/Γ(α-1)β^(α-1)] ∫a:b x^(α-2) e^(-x/β) dx
>
>
>
> = ∫a:b [1/Γ(α-1)β^(α-1)] x^(α-2) e^(-x/β) dx
>
>
>
> **Ỏ trong tích phân (kernel) chính là pdf của Γ(α-1, β) nên tích phân này
> chính là P(α < X_α-1, β < β)**
>
>
>
> Vậy cuối cùng ta có:
>
>
>
> β [f(a | α, β) - f(b | α, β)] + P(α < X_α-1, β < β)
>
>
>
> ====
>
>
>
> Ý cuối nói rằng nếu α là số nguyên, lặp lại identity này nhiều lần sẽ dẫn đến
> một cái tích phân mà ta có thể tính được (evaluated analytically) vì với
> α = 1, thì Γ(1, β) chính là exponential distribution (theo link)

**🔗 See also:** [Gamma distribution — chi-squared and exponential special cases](./33_continuous_distribution.md#node-cvm81t8)

<br>

<a id="node-x7i764m"></a>

###### Lemma 3.6.5 — statement and proof via integration by parts
<sub>Bổ đề 3.6.5 — phát biểu và chứng minh bằng tích phân từng phần</sub>

<p align="center"><kbd><img src="assets/106ojf6yovv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wfpica9leai.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là gs cho biết có một loạt các identities dựa trên integration by part.
> Đầu tiên ta sẽ học về Bổ đề Stein's: Nói rằng cho X ~ n(θ, σ²) và hàm g
> khả vi thỏa E|g'(X)| < inf. Khi đó E[g(X)(X - θ)] = σ²Eg'(X)
>
>
>
> Thử tính E[g(X)(X - θ)]
>
>
>
> theo định nghĩa và lotus: = ∫-inf:inf g(x)(x - θ)fX(x)dx
>
>
>
> =  ∫-inf:inf g(x)(x - θ) [1/σ√2π] e^[-(x - θ)²/2σ²] dx
>
>
>
> = [1/σ√2π]  ∫-inf:inf g(x) (x - θ) e^[-(x - θ)²/2σ²] dx
>
>
>
> Đặt u = g(x), du = g'(x)dx. 
>
>
>
> dv = (x - θ) e^[-(x - θ)²/2σ²] dx
>
>
>
> ⇨ v(x) = -σ² e^[-(x - θ)²/2σ²] 
>
>
>
> (vì d/dx v(x) = d/dx { -σ² e^[-(x - θ)²/2σ²] }
>
>
>
> = -σ² d/dx e^[-(x - θ)²/2σ²] 
>
>
>
> = -σ² d/d [-(x - θ)²/2σ²] e^[-(x - θ)²/2σ²] . d/d(x - θ) [-(x - θ)²/2σ²] . d/dx (x - θ)
>
>
>
> = -σ² e^[-(x - θ)²/2σ²] . (1/2σ²) [-2(x - θ)] . 1
>
>
>
> = (x - θ) e^[-(x - θ)²/2σ²] 
>
>
>
> Áp dụng integration by part: ∫udv = uv - ∫vdu
>
>
>
> ⇨ ∫-inf:inf g(x) (x - θ) e^[-(x - θ)²/2σ²] dx
>
>
>
> = g(x) [-σ² e^[-(x - θ)²/2σ²] ] |-inf:inf - ∫-inf:inf [-σ² e^[-(x - θ)²/2σ²] ] g'(x)dx. 
>
>
>
> = - σ² g(x) e^[-(x - θ)²/2σ²]  |-inf:inf - ∫-inf:inf [-σ² e^[-(x - θ)²/2σ²] ] g'(x)dx.
>
>
>
> Và xét cái term đầu:
>
>
>
> x → +inf ⇨ e^[-(x - θ)²/2σ²] →  - σ² g(x) e^[-(x - θ)²/2σ²]   → 0
>
>
>
> (vì hàm g có độ dốc trung bình hữu hạn thể hiện bởi E|g'(X)| < inf) nên khi x
> → inf, do hàm g(x) có thể tăng nhưng vì exponential term → 0 nhanh nên
> kết quả vẫn → 0.
>
>
>
> tương tự x → -inf thì cả term cũng → 0
>
>
>
> Vậy term đầu bằng 0.
>
>
>
> Term sau: ∫-inf:inf [-σ² e^[-(x - θ)²/2σ²] ] g'(x)dx.
>
>
>
> = σ² ∫-inf:inf g'(x) e^[-(x - θ)²/2σ²] dx = **σ² Eg'(X)
>
>
>
> Thế thì áp dụng cái bổ đề này giúp tính moment bậc cao của normal
> dễ dàng: QUAY LẠI SAU**

<br>

<a id="node-j3ve8th"></a>

###### Example 3.6.6 — expectation of a chi-squared variable
<sub>Ví dụ 3.6.6 — kỳ vọng của biến Chi bình phương</sub>

<p align="center"><kbd><img src="assets/7w7akzdwqd5.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/noorva6j2tc.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-va86ec1"></a>

###### Theorem 3.6.7 — statement of Hwang's identity
<sub>Định lý 3.6.7 — phát biểu đẳng thức Hwang</sub>

<p align="center"><kbd><img src="assets/qejil6rrzoq.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-19ngua9"></a>

###### Example 3.6.8 — application of Hwang's identity to Poisson moments
<sub>Ví dụ 3.6.8 — ứng dụng đẳng thức Hwang tính mô-men Poisson</sub>

<p align="center"><kbd><img src="assets/bce7qrm12qw.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>


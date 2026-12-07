# 12.9 Duality

📊 **Progress:** `8` Notes | `12` Screenshots | `8` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**7 note · 6 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Dual problem for convex programming** · Bài toán đối ngẫu cho quy hoạch lồi | |
| 1 | [Dual problem — definition](#node-nr19nrj)<br><sub>Bài toán đối ngẫu — định nghĩa</sub> |  |
| | **Theorem 12.10 — Concavity of dual objective** · Định lý 12.10 — Tính lõm của hàm mục tiêu đối ngẫu | |
| 2 | [Theorem 12.10 — proof](#node-qaxpu6x)<br><sub>Định lý 12.10 — chứng minh</sub> | [▶ Video 1](https://www.youtube.com/watch?v=UGddFxbogXU)<br><sub>Tính lõm hàm đối ngẫu — Numerical Optimization_J.Nocedal</sub> |
| | **Theorem 12.11 — Weak duality** · Định lý 12.11 — Đối ngẫu yếu | |
| 3 | [Theorem 12.11 — statement and proof](#node-pm4rolj)<br><sub>Định lý 12.11 — phát biểu và chứng minh</sub> | [▶ Video 2](https://www.youtube.com/watch?v=GtOATZjDGQs)<br><sub>Theorem 12.11 Weak Duality — Numerical Optimization_J.Nocedal</sub> |
| | **Theorem 12.12 — Strong duality** · Định lý 12.12 — Đối ngẫu mạnh | |
| 4 | [Theorem 12.12 — proof: convexity of Lagrangian](#node-5koe9af)<br><sub>Định lý 12.12 — chứng minh: tính lồi của Lagrangian</sub> | [▶ Video 3](https://www.youtube.com/watch?v=qSrfcPuiA4k)<br><sub>KKT Conditions and Dual Problem — Numerical Optimization_J.Nocedal</sub> |
| | **Theorem 12.13 — Primal solutions and strict convexity** · Định lý 12.13 — Nghiệm gốc và tính lồi ngặt | |
| 5 | [Theorem 12.13 — statement](#node-3r5tueo)<br><sub>Định lý 12.13 — phát biểu</sub> | [▶ Video 4](https://www.youtube.com/watch?v=PzLtTlIO-kE)<br><sub>Dual Solutions and Strict Convexity — Numerical Optimization_J.Nocedal</sub> |
| | **Theorem 12.14 — Wolfe duality** · Định lý 12.14 — Đối ngẫu Wolfe | |
| 6 | [Theorem 12.14 — statement and proof](#node-awruifo)<br><sub>Định lý 12.14 — phát biểu và chứng minh</sub> | [▶ Video 5](https://www.youtube.com/watch?v=HB2-G1ppSjQ)<br><sub>Đối ngẫu Wolfe — Numerical Optimization_J.Nocedal</sub> |
| | **Example 12.11 — Linear programming dual** · Ví dụ 12.11 — Đối ngẫu trong quy hoạch tuyến tính | |
| 7 | [Example 12.11 — dual formulation](#node-8y68v2o)<br><sub>Ví dụ 12.11 — thiết lập bài toán đối ngẫu</sub> | [▶ Video 6](https://www.youtube.com/watch?v=j85JoFMH0F0)<br><sub>Example 12.11 Linear Programming Dual — Numerical Optimization_J.Nocedal</sub> |

---

<a id="node-j9in33p"></a>

<p align="center"><kbd><img src="assets/1dalpzawkpg.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại khái là nói về ý tưởng duality: Tạo ra bài toán đối ngẫu với bài toán gốc.
>
>
>
> Vài tác dụng của nó, ví dụ đôi khi giải bài toán dual dễ hơn
>
>
>
> Đôi khi dùng bài toán dual để có chặn dưới của optimal value của bài toán gốc (primal)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất tốt và chính xác nội dung cốt lõi của đoạn văn về khái niệm tính đối ngẫu (duality) cùng các lợi ích chính của nó.
>
> **✓ Strengths**
> - Nắm bắt chính xác bản chất của duality là xây dựng một bài toán đối ngẫu (dual) từ dữ liệu của bài toán gốc (primal).
> - Nêu đúng hai lợi ích quan trọng được đề cập: bài toán dual đôi khi dễ giải hơn và có thể cung cấp chặn dưới cho giá trị tối ưu của bài toán primal.
>
> **💡 Deeper notes**
> - Đoạn văn còn nhắc đến một ứng dụng quan trọng khác là dùng lý thuyết đối ngẫu để thiết kế các thuật toán giải bài toán gốc (ví dụ như Augmented Lagrangian).
> - Lưu ý rằng tính chất 'cung cấp chặn dưới' (lower bound) thường ngầm định bài toán gốc là bài toán cực tiểu hóa (minimization).

<br>

<a id="node-nr19nrj"></a>

## Dual problem — definition
<sub>Bài toán đối ngẫu — định nghĩa</sub>

<p align="center"><kbd><img src="assets/3tecf6kh8e8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/v9ns8oqwooo.png" width="80%"></kbd></p>

> [!NOTE]
> Okay thì cái phần này đại ý là đưa ra một số cái định nghĩa mà cái này mình đã học ở bên cái cuốn sách hoặc là bên cái khóa học EE364 Tối ưu lồi của giáo sư Stephen Boyd rồi, cho nên là cũng khá quen thuộc. Thì đại khái đầu tiên á là ở đây chỉ xét những cái bài toán không có ràng buộc đẳng thức và hàm mục tiêu cũng như là hàm ràng buộc bất đẳng thức á đều là hàm lồi, convex function. Và để cho đơn giản thì coi như là có m hàm ràng buộc, có m cái ràng buộc bất đẳng thức. Rồi, và người ta mới đặt ra một cái hàm vector gom mấy thằng c1, c2, ....cm lại thành vector, không có gì khó hết. Thì với cái cách làm đó á thì cái hàm Lagrangian sẽ có cái dạng là f(x) trừ cho λ chuyển vị c(x), trong đó λ là một cái vector nhiều cái multiplier, mỗi một cái multiplier λ i là nó gắn với một cái ràng buộc ci. 
>
>
>
> Khi đó mình mới đặt ra một cái định nghĩa đầu tiên là định nghĩa về cái hàm mục tiêu của bài toán đối ngẫu, của bài toán dual problem. Đó là nó gọi là hàm q của λ được định nghĩa bằng cách là mình lấy infimum của cái hàm Lagrangian, infimum đối với x. Thì về cơ bản mình hiểu rồi là mình sẽ giải cái bài toán là mình minimize cái hàm Lagrangian theo x thì mình sẽ có được một cái hàm theo λ. Bởi vì cái hàm Lagrangian á là cái hàm theo cả x và cả λ, cho nên khi minimize cái hàm Lagrangian theo x á thì mình sẽ có một cái hàm không còn phụ thuộc x nữa và nó là hàm chỉ còn phụ thuộc λ, mình đặt nó là hàm q(λ). 
>
>
>
> Bài toán dual problem á sẽ là cái bài toán sau: đó là mình sẽ maximize cái hàm q(λ) này theo λ. Thế thì trước đó, vì có một số giá trị λ sẽ khiến cho cái chuyện là khi mà minimize cái hàm Lagrangian á thì nó sẽ ra âm vô cùng. Do đó mình mới đặt ra cái domain của cái hàm q sẽ là những cái λ mà khiến cho q nó xác định.
>
> Và dẫn đến là mình sẽ có một cái bài toán, có một cái định nghĩa của cái bài toán dual problem. Đó là mình sẽ maximize over λ, tìm λ để mà maximize cái hàm q(λ) với cái ràng buộc là λ phải luôn luôn không âm.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất của hàm Lagrangian, hàm mục tiêu đối ngẫu và bài toán đối ngẫu. Chỉ có một điểm không chuẩn xác nhỏ do nhầm lẫn quy ước dấu của hàm ràng buộc giữa sách của Boyd và Nocedal & Wright.
>
> **🟡 Minor issues**
>
> **1.** *"hàm mục tiêu cũng như là hàm ràng buộc bất đẳng thức á đều là hàm lồi, convex function."*
>
> Trong tài liệu đang xét (Nocedal & Wright), bài toán viết dưới dạng $c_i(x) \ge 0$, do đó điều kiện để bài toán là tối ưu lồi là $-c_i$ phải là hàm lồi (tức $c_i$ là hàm lõm). Có thể bạn nhớ theo chuẩn của Boyd ($f_i(x) \le 0$ với $f_i$ lồi), nhưng nếu giữ dạng $c_i(x) \ge 0$ mà $c_i$ lồi thì miền ràng buộc chưa chắc đã là tập lồi.
>
>
> **✓ Strengths**
> - Hiểu chính xác cách hình thành hàm đối ngẫu $q(\lambda)$ bằng cách triệt tiêu biến $x$ qua phép lấy infimum của Lagrangian.
> - Nhận diện đúng vai trò và số chiều của vector nhân tử Lagrange $\lambda$ gắn với $m$ ràng buộc $c_i$.
> - Nắm rõ khái niệm miền xác định (domain) của $q(\lambda)$ khi loại bỏ các giá trị làm infimum đạt $-\infty$.
>
> **💡 Deeper notes**
> - Lưu ý lỗi in ấn (typo) trong ảnh gốc ở công thức (12.82) và (12.84): sách viết nhầm $q: \mathbb{R}^n \to \mathbb{R}$ và $\max_{\lambda \in \mathbb{R}^n}$, trong khi đúng bản chất phải là $\lambda \in \mathbb{R}^m$ như bạn đã nhận định.
> - Khi $-c_i$ lồi và $\lambda \ge 0$, hàm $-\lambda_i c_i(x)$ là hàm lồi, dẫn đến Lagrangian $\mathcal{L}(\cdot, \lambda)$ lồi theo $x$, giúp mọi điểm cực tiểu địa phương đều là cực tiểu toàn cục.

**🔗 See also:** [Theorem 12.12 — proof: convexity of Lagrangian](#node-5koe9af) · [Theorem 12.13 — statement](#node-3r5tueo)

<br>

<a id="node-qaxpu6x"></a>

### Theorem 12.10 — proof
<sub>Định lý 12.10 — chứng minh</sub>

> ▶ **Video 1/6** bắt đầu ở note này (note 2/7) · [Video 2 ↓](#node-pm4rolj) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/lopkugddcfr.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem này nói đại ý rằng hàm dual objective q(λ) = inf_x L(x, λ) là hàm concave và domain 𝒟 là tập convex.
>
>
>
> Minh nghĩ phần chứng minh hiểu như sau:
>
>
>
> Đầu tiên, xét λ0, λ1 ∈ R^m bất kì. Và bất kì α ∈ \[0,1\] ta có:
>
>
>
> \- linear combination x, y: αx + βy
>
>
>
> \- affine combination x, y: αx + βy, α + β = 1
>
>
>
> \- convex combination x, y: αx + βy, α + β = 1, α, β ≥ 0
>
>
>
> θx + (1-θ)y, θ ∈ \[0,1\]
>
>
>
> ---
>
>
>
>
>
> ℒ(x, λ) = f(x) + λᵀc(x)
>
>
>
> ⇒ ℒ(x, (1-α)λ0 + αλ1) = f(x) + \[(1-α)λ0 + αλ1\]ᵀc(x)
>
>
>
> = f(x) + (1-α)λ0ᵀc(x) + αλ1ᵀc(x) (nhân phân phối vào)
>
>
>
> = (1-α+α)f(x) + (1-α)λ0ᵀc(x) + αλ1ᵀc(x)
>
>
>
> = (1-α)f(x) + αf(x) + (1-α)λ0ᵀc(x) + αλ1ᵀc(x)
>
>
>
> = (1-α)f(x) + (1-α)λ0ᵀc(x) + αf(x) + αλ1ᵀc(x)
>
>
>
> = (1-α)\[f(x) + λ0ᵀc(x)\] + α\[f(x) + λ1ᵀc(x)\]
>
>
>
> = (1-α)ℒ(x,λ0) + αℒ(x,λ1)
>
>
>
> Viết lại: ℒ(x, (1-α)λ0 + αλ1) = (1-α)ℒ(x,λ0) + αℒ(x,λ1)
>
>
>
> ---
>
>
>
> Tới đây, dùng tính chất: Nếu có hàm g(x) và h(x) thì inf_x g(x) + inf_x h(x) ≤ inf_x \[g(x) + h(x)\]. Chứng minh rất dễ:
>
>
>
> Gọi inf_x g(x) = c1, inf_x h(x) = c2. Ta có c1 ≤ g(x) ∀x và c2 ≤ h(x) ∀x.
>
>
>
> ⇒ c1 + c2 ≤ g(x) + h(x) ∀x
>
>
>
> ⇒ c1 + c2 ≤ inf_x \[g(x) + h(x)\]
>
>
>
> Vậy inf_x g(x) + inf_x h(x) ≤ inf_x \[g(x) + h(x)\]
>
>
>
> ---
>
>
>
> Nên áp dụng cái này, ta có:
>
>
>
> inf_x \[(1-α)ℒ(x,λ0)\] + inf_x \[αℒ(x,λ1)\] ≤ inf_x \[ℒ(x, (1-α)λ0 + αλ1)\]
>
>
>
> ⇔ (1-α) inf_x ℒ(x,λ0) + α inf_x ℒ(x,λ1) ≤ inf_x \[ℒ(x, (1-α)λ0 + αλ1)\]
>
>
>
> ⇔ (1-α) q(λ0) + α q(λ1) ≤ q((1-α)λ0 + αλ1) (1)
>
>
>
> Và ta nhớ, theo định nghĩa của hàm convex là hàm
>
>
>
> mà với mọi x, y: (1-α)f(x) + αf(y) ≥ f((1-α)x+αy)
>
>
>
> (nôm na là convex combination của f luôn ≥ f của convex combination)
>
>
>
> Vậy thì ở đây (1) sẽ tương đương: (1-α) \[-q(λ0)\] + α \[-q(λ1)\] ≥ -q((1-α)λ0 + αλ1)
>
>
>
> nên -q là hàm convex, và do đó q là hàm concave
>
>
>
> ---
>
>
>
> Và lập luận sau đó đại khái là nếu λ0, λ1 thuộc domain 𝒟 của q, mà theo định nghĩa 𝒟, nó phải là điểm khiến q xác định (&gt; -∞). Thì khi đó ta sẽ dựa vào kết quả (1),
>
>
>
> (1-α) q(λ0) + α q(λ1) ≤ q((1-α)λ0 + αλ1)
>
>
>
> để lập luận rằng: À, λ0 khiến -∞ &lt; q(λ0) , và λ1 khiến -∞ &lt; q(λ1) vậy:
>
>
>
> \-∞ &lt; (1-α) q(λ0) + α q(λ1)
>
>
>
> ⇒ -∞ &lt; q((1-α)λ0 + αλ1)
>
>
>
> À, như vậy có nghĩa là (1-α)λ0 + αλ1 cũng là điểm khiến q xác định, nên nó cũng thuộc domain 𝒟.
>
>
>
> Và điều này có nghĩa là, với λ0, λ1 thuộc 𝒟, thì convex combination của chúng cũng thuộc 𝒟, nên theo định nghĩa của convex set, thì 𝒟 chính là convex set.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=UGddFxbogXU)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích chi tiết và tự chứng minh lại đầy đủ các bước mà tài liệu gốc chỉ tóm tắt (tính tuyến tính của hàm Lagrange theo lambda, bất đẳng thức infimum, tính lõm và tính lồi của miền xác định).
>
> **✓ Strengths**
> - Khai triển đại số chi tiết chứng minh tính affine/tuyến tính của hàm Lagrange theo tham số nhân tử Lagrange.
> - Chứng minh tường minh bổ đề về infimum của tổng lớn hơn hoặc bằng tổng các infimum.
> - Lập luận chặt chẽ và chuẩn xác về việc miền xác định D là tập lồi dựa trên điều kiện giá trị hàm lớn hơn âm vô cùng.
>
> **💡 Deeper notes**
> - Khi đưa nhân tử ra ngoài infimum như inf[α*h(x)] = α*inf[h(x)], điều kiện cần là α ≥ 0 (ở đây α ∈ [0, 1] nên luôn thỏa mãn).
> - Bản chất hàm dual q(λ) là infimum của một họ các hàm affine theo λ; vì infimum từng điểm (pointwise infimum) của một họ các hàm concave/affine luôn là một hàm concave, nên q(λ) luôn concave ngay cả khi bài toán gốc không lồi.

**🔗 See also:** [Convex function *(EE364a, Convex Optim_S.Boyd)*](../ee364a_convex_optim_sboyd/lec_3.md#node-zktzuo5) · [linked note *(EE364a, Convex Optim_S.Boyd)*](../ee364a_convex_optim_sboyd/lec_2.md#node-65mxxf3) · [Theorem 12.14 — statement and proof](#node-awruifo)

<br>

<a id="node-pm4rolj"></a>

#### Theorem 12.11 — statement and proof
<sub>Định lý 12.11 — phát biểu và chứng minh</sub>

> ▶ **Video 2/6** bắt đầu ở note này (note 3/7) · [↑ Video 1](#node-qaxpu6x) · [Video 3 ↓](#node-5koe9af) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/vli512mx80e.png" width="80%"></kbd></p>

> [!NOTE]
> Định lý Weak Duality, đã học trong sách Boyd:
>
>
>
> Đại ý là với mọi x̄ feasible và λ̃ ≥ 0, ta sẽ có q(λ̃) ≤ f(x̄).
>
>
>
> Chứng minh cũng đơn giản:
>
>
>
> ℒ(x, λ) = f(x) - λᵀc(x)
>
>
>
> Theo định nghĩa, q(λ) = inf_x ℒ(x, λ) nên đương nhiên q(λ) ≤ ℒ(x̄, λ) ∀x̄
>
>
>
> ⇔ q(λ) ≤ f(x̄) - λᵀc(x̄), và cái này cũng đúng với mọi λ, nên:
>
>
>
> q(λ̃) ≤ f(x̄) - λ̃ ᵀc(x̄)
>
>
>
> Tiếp, vì λ̃ ≥ 0 và x̄ feasible nên c(x̄) ≥ 0 ⇒ - λ̃ ᵀc(x̄) ≤ 0
>
>
>
> ⇒ f(x̄) - λ̃ ᵀc(x̄) ≤ f(x̄).
>
>
>
> Vậy q(λ̃ ) ≤ f(x̄)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=GtOATZjDGQs)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chép rất tốt, diễn giải các bước chứng minh định lý Đối ngẫu yếu (Weak Duality) một cách tường minh và chính xác.
>
> **✓ Strengths**
> - Hiểu bản chất và diễn giải chi tiết chuỗi bất đẳng thức từ định nghĩa hàm đối ngẫu (infimum của Lagrangian) đến việc áp dụng tính khả thi và điều kiện dấu của biến đối ngẫu.
>
> **💡 Deeper notes**
> - Ký hiệu trong sách gốc là lambda gạch ngang (\bar{\lambda}) thay vì lambda ngã (\tilde{\lambda}), và bước thay công thức Lagrangian nên dùng dấu suy ra hoặc dấu bằng thay vì dấu tương đương (\Leftrightarrow).

<br>

<a id="node-5koe9af"></a>

##### Theorem 12.12 — proof: convexity of Lagrangian
<sub>Định lý 12.12 — chứng minh: tính lồi của Lagrangian</sub>

> ▶ **Video 3/6** bắt đầu ở note này (note 4/7) · [↑ Video 2](#node-pm4rolj) · [Video 4 ↓](#node-3r5tueo) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/x0hymphrcca.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/noitq2rfx8o.png" width="80%"></kbd></p>

> [!NOTE]
> Vài điểm mấu chốt của chứng minh:
>
>
>
> i) vì f(x), -ci(x) i=1,2...m đều là convex nên với mọi θ ∈ \[0,1\]
>
>
>
> f(θx+(1-θ)y) ≤ θf(x) + (1-θ)f(y)
>
>
>
> \-ci(θx+(1-θ)y) ≤ -θci(x) - (1-θ)ci(y) ∀i=1,2...m
>
>
>
> Với λ̂ ≥ 0 (λ̂ i ≥ 0 ∀i) thì ta có
>
>
>
> ⇔ -λ̂ i ci(θx+(1-θ)y) ≤ -θλ̂ ici(x) - (1-θ)λ̂ ici(y) ∀i=1,2...m
>
>
>
> ⇒ -Σi λ̂ i ci(θx+(1-θ)y) ≤ Σi \[-θλ̂ ici(x) - (1-θ)λ̂ ici(y)\] (cộng vế theo vế)
>
>
>
> ⇒ -Σi λ̂ i ci(θx+(1-θ)y) ≤ -θ Σi λ̂ ici(x) - (1-θ) Σi λ̂ ici(y)
>
>
>
> ⇒ f(θx+(1-θ)y) -Σi λ̂ i ci(θx+(1-θ)y) ≤ θf(x) + (1-θ)f(y) -θ Σi λ̂ ici(x) - (1-θ) Σi λ̂ ici(y)
>
>
>
> ⇔ f(θx+(1-θ)y) -Σi λ̂ i ci(θx+(1-θ)y) ≤ θf(x) -θ Σi λ̂ ici(x) + (1-θ)f(y) - (1-θ) Σi λ̂ ici(y)
>
>
>
> ⇔ f(θx+(1-θ)y) -Σi λ̂ i ci(θx+(1-θ)y) ≤ θ\[f(x) - Σi λ̂ ici(x)\] + (1-θ)\[f(y) - Σi λ̂ ici(y)\]
>
>
>
> ℒ(θx+(1-θ)y), λ̂) ≤ θ ℒ(x, λ̂) + (1-θ)ℒ(y, λ̂)
>
>
>
> Vậy ℒ(x, λ̂) convex
>
>
>
> ---
>
>
>
> Dùng định lý Taylor:
>
>
>
> f(x0 + p) = f(x0) + ∇f(x0)ᵀp + (1/2)pᵀ∇²f(x0 + αp)p for some α ∈ (0,1)
>
>
>
> Nếu f convex thì Hessian luôn xác định bán dương khiến hạng tử thứ 3 luôn không âm dẫn đến f(x0 + p) ≥ f(x0) + ∇f(x0)ᵀp
>
>
>
> Áp dụng cái này có ℒ ta có:
>
>
>
> ℒ(x, λ̂) ≥ ℒ(x̄, λ̂) + ∇\_xℒ(x̄, λ̂ )ᵀ(x-x̄)
>
>
>
> ---
>
>
>
> Tuy nhiên lập luận trên cần giả định hàm f khả vi kép, nên ta có thể làm kiểu khác:
>
>
>
> Dựa vào định nghĩa hàm lồi: θf(x) + (1-θ)f(y) ≥ f(θx+(1-θ)y)
>
>
>
> ⇔ θf(x) + f(y) - θf(y) ≥ f(θx+(1-θ)y)
>
>
>
> ⇔ θf(x) - θf(y) + f(y) ≥ f(θx-θy+y)
>
>
>
> ⇔ θ\[f(x) - f(y)\] ≥ f(θ(x-y)+y) - f(y)
>
>
>
> ⇔ f(x) - f(y) ≥ \[f(θ(x-y)+y) - f(y)\]/θ
>
>
>
> Lấy lim θ → 0 hai vế ta có:
>
>
>
> Vế phải lim θ→0 \[f(θ(x-y)+y) - f(y)\]/θ chính là gì?
>
>
>
> \[f(y + θp) - f(y)\]/θ
>
>
>
> Nó chính là định nghĩa của directional hàm f theo hướng d = x-y, và như vậy cũng chính là ∇f(y)ᵀ(x-y)
>
>
>
> Do đó f(x) - f(y) ≥ ∇f(y)ᵀ(x-y)
>
>
>
> Áp dụng cho convex function ℒ(x, λ̂ ):
>
>
>
> ℒ(x, λ̂ ) ≥ ℒ(x̄, λ̂ ) + ∇\_x ℒ(x̄, λ̂ )ᵀ(x - x̄ )
>
>
>
>
>
> ---
>
>
>
> Và vì x̄ là điểm thỏa KKT nên theo stationary condition, ta có: ∇\_xℒ(x̄, λ̂ ) = 0, suy ra:
>
>
>
> ℒ(x, λ̂ ) ≥ ℒ(x̄, λ̂ ) ∀x
>
>
>
> ---
>
>
>
> Tiếp, theo định nghĩa hàm q: q(λ̂ ) = inf_x ℒ(x, λ̂ )
>
>
>
> Mà ở trên ta có ℒ(x, λ̂) ≥ ℒ(x̄, λ̂) ∀x nên ℒ(x̄, λ̂ ) chính là inf_x ℒ(x, λ̂ )
>
>
>
> Vậy q(λ̂ ) = ℒ(x̄, λ̂ )
>
>
>
> ⇔ q(λ̂ ) = f(x̄) - λ̂ ᵀc(x̄ )
>
>
>
> Và đề bài cho λ̂ (và x̄ ) thỏa KKT nên theo complementary condition của KKT, ta có: λ̂ ᵀc(x̄ ) = 0
>
>
>
> Vậy q(λ̂ ) = f(x̄)
>
>
>
> ---
>
>
>
> Cuối cùng, vì theorem 12.11 vừa rồi thì với mọi λ ≥ 0 thì q(λ) ≤ f(x̄ )
>
>
>
> ⇒ q(λ) ≤ q(λ̂ ) với mọi λ ≥ 0
>
>
>
> Tới đây giúp kết luận λ̂ chính là solution của bài toán maximize\_λ q(λ) s.t λ ≥ 0

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=qSrfcPuiA4k)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã tự chứng minh chi tiết các bước cốt lõi của định lý 12.12 một cách rất chặt chẽ, đặc biệt là việc tự dẫn xuất điều kiện bậc nhất của hàm lồi mà không cần giả định khả vi bậc hai.
>
> **🟡 Minor issues**
>
> **1.** *"Lấy lim θ → 0 hai vế ta có: Vế phải lim θ→0 [f(θ(x-y)+y) - f(y)]/θ chính là gì?"*
>
> Về mặt giải tích, giới hạn này cần xác định là giới hạn một phía từ bên phải (θ → 0⁺) vì bất đẳng thức chỉ giữ nguyên chiều khi θ > 0 (với θ ∈ (0, 1]).
>
>
> **✓ Strengths**
> - Chứng minh chi tiết và chặt chẽ tính lồi của hàm Lagrange từ định nghĩa tổ hợp lồi có trọng số không âm.
> - Rất nhạy bén khi nhận ra định lý Taylor đòi hỏi tính khả vi cấp 2 và đã thay thế bằng dẫn xuất chặt chẽ qua đạo hàm theo hướng (directional derivative).
> - Kết nối mạch lạc từ điều kiện KKT (stationarity, complementary slackness) tới tính đối ngẫu yếu để chứng minh nghiệm tối ưu của bài toán đối ngẫu.
>
> **💡 Deeper notes**
> - Để đạo hàm theo hướng dọc theo d = x - y bằng chính xác ∇f(y)ᵀ(x - y), hàm f cần khả vi Fréchet/Gâteaux tại y. Giả thiết của định lý đã đảm bảo tính khả vi tại x̄ nên lập luận hoàn toàn hợp lệ.

**🔗 See also:** [Theorem 2.1 — multivariate mean value theorem derivation](./21_funds_of_unconstrained_optim_whats_solution.md#node-zekxi9u) · [Convex function *(EE364a, Convex Optim_S.Boyd)*](../ee364a_convex_optim_sboyd/lec_3.md#node-zktzuo5) · [Dual problem — definition](#node-nr19nrj)

<br>

<a id="node-3r5tueo"></a>

###### Theorem 12.13 — statement
<sub>Định lý 12.13 — phát biểu</sub>

> ▶ **Video 4/6** bắt đầu ở note này (note 5/7) · [↑ Video 3](#node-5koe9af) · [Video 5 ↓](#node-awruifo) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/56drcf0eyap.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/t28o16qho5c.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, nếu thỏa điều kiện nhất định, thì solution của bài toán dual có thể được dùng để giải bài toán primal. Điều kiện cụ thể là, hàm Lagrangian có tính lồi ngặt (strict convexity), xảy ra khi một trong các hàm f, hay -ci lồi ngặt (đương nhiên các hàm còn lại lồi)
>
>
>
> Theorem 12.13
>
>
>
> Cho x̄ là solution của 12.81, tức là bài toán minimize f(x) s.t ci(x) ≥ 0. Cho LICQ - chính là linearly independent constraint qualification - các ∇ci(x) đều độc lập tuyến tính.
>
>
>
> λ̂ solve 12.84 tức là bài toán maximize\_λ q(λ), nên q(λ) ≤ q(λ̂ ) ∀λ.
>
>
>
> Và x̂ = argmin_x ℒ(x, λ̂ ), cũng là ℒ(x̂, λ̂ ) ≤ ℒ(x, λ̂ ) ∀x
>
>
>
> Và ta giả sử ℒ(., λ̂ ) lồi ngặt.
>
>
>
> Khi đó, theorem này nói rằng x̂ phải bằng x̄, tức là: Cái thằng x̂ giúp minimize hàm ℒ(., λ̂ ) với λ̂ là nghiệm của bài toán dual lại cũng chính là nghiệm của bài toán primal.
>
>
>
> Ta có x̄ là primal solution (chính là x\* trong sách Boyd). ƛ là Lagrange multipler.
>
>
>
> Rồi λ̂ là dual solution, x̂ là minimizer của ℒ(., λ̂ )
>
>
>
> Đầu tiên chứng minh ℒ(x̄, ƛ) = q(ƛ) = q(λ̂ ) = ℒ(x̂, λ̂ )
>
>
>
> x̂ là minimizer của ℒ(., λ̂ ) ⇒ ℒ(x̂, λ̂ ) = inf_x ℒ(x, λ̂ )
>
>
>
> mà theo định nghĩa q(λ) = inf_x ℒ(x, λ) nên q(λ̂ ) = inf_x ℒ(x, λ̂ ) vậy nên q(λ̂ ) = ℒ(x̂, λ̂ ) → dấu bằng thứ 3.
>
>
>
> Theo theorem 12.12, nói rằng Lagrange multipler ƛ tương ứng với primal solution x̄ thì cũng chính là solution của dual problem và vì λ̂ cũng là dual solution, nên ta có q(ƛ) = q(λ̂ ) = sup\_λ q(λ) → dấu bằng thứ 2
>
>
>
> Còn dấu bằng thứ 1? x̄ là primal solution, nên ∇ℒ(x̄, ƛ) = 0. Mà vì do f, -ci đều là convex, với ít nhất một hàm trong đó strictly convex, nên ℒ(x, λ) = f(x) - λᵀc(x) cũng convex, việc gradient của ℒ vanish tại x̄ cho thấy x̄ cũng là minimizer của ℒ: ℒ(x̄, ƛ) = inf_x ℒ(x, ƛ). 
>
>
>
> Do đó, ℒ(x̄, ƛ) = q(ƛ) và ta có dấu bằng thứ 1.
>
>
>
> ---
>
>
>
> Tiếp, giả định x̂ khác x̄, và dùng tính strict convexity của ℒ(., λ̂ ) ta có:
>
>
>
> f(x) ≈ f(x0) + ∇f(x0)ᵀ(x-x0) + (1/2)(x-x0)ᵀ∇²f(x0)(x-x0)
>
>
>
> ℒ(x̄ , λ̂ ) - ℒ(x̂, λ̂ ) &gt; ∇\_x ℒ(x̂, λ̂ )ᵀ(x̄ - x̂ )
>
>
>
> Mà x̂ là là minimizer của ℒ(x, λ̂ ), nên ∇\_x ℒ(x̂, λ̂ ) = 0
>
>
>
> ⇒ ℒ(x̄ , λ̂ ) - ℒ(x̂, λ̂ ) &gt; 0 ⇔ ℒ(x̄ , λ̂ ) &gt; ℒ(x̂, λ̂ )
>
>
>
> Dùng chuỗi dấu bằng ở trên ta có ℒ(x̄, ƛ) = ℒ(x̂, λ̂ )
>
>
>
> Nên ℒ(x̄ , λ̂ ) &gt; ℒ(x̂, λ̂ ) ⇔ ℒ(x̄ , λ̂ ) &gt; ℒ(x̄, ƛ)
>
>
>
> f(x̄ ) - λ̂ ᵀc(x̄ ) &gt; f(x̄ ) - ƛᵀc(x̄ )
>
>
>
> ⇔ -λ̂ ᵀc(x̄ ) &gt; -ƛᵀc(x̄ )
>
>
>
> Và ƛ và x̄ lại thỏa complementary nên ƛᵀc(x̄ ) = 0
>
>
>
> Vậy -λ̂ ᵀc(x̄ ) &gt; 0, tới đây vì x̄ là primal solution nên c(x̄ ) ≥ 0, còn λ̂  là solution của dual problem (maximize q(λ) s.t λ ≥ 0)  nên nó phải ≥ 0. nên -λ̂ ᵀc(x̄ ) không thể &gt; 0 được. Do đó giả định x̄ khác x̂ dẫn đến mâu thuẫn, vậy x̂ cũng phải là solution của primal problem.
>
>
>
> Còn f(x̄) = ℒ(x̂, λ̂ )?
>
>
>
> À thì là vì theo chuỗi dấu bằng thì ℒ(x̂, λ̂ ) = ℒ(x̄, ƛ ) = f(x̄ ) - ƛᵀc(x̄ ). Mà theo complementary condition thì ƛᵀc(x̄ ) = 0, vậy ℒ(x̂, λ̂ ) = ℒ(x̄, ƛ ) = f(x̄ ) + ƛᵀc(x̄ ) = f(x̄ )
>
>
>
>
>
> ---
>
>
>
> Active recall chút xíu kiến thức đã học trong Convex Optimimization S.Boyd, lập luận như sau:
>
>
>
> Ta có:
>
>
>
> λ\*, ν\* là solution của dual problem: q(λ, ν) ≤ q(λ\*, ν\*) ∀λ, ν
>
>
>
> q(λ, ν) = (def) inf_x ℒ(x, λ, ν) ⇒ q(λ, ν) ≤ ℒ(x, λ, ν) ∀x,λ,ν
>
>
>
> ⇒ q(λ, ν) ≤ q(λ\*, ν\*) ≤ ℒ(x, λ\*, ν\*) = f(x) + Σi λ\*i ci(x) + Σi ν\*i hi(x) ∀x
>
>
>
> và vì vậy
>
>
>
> ⇒ q(λ, ν) ≤ q(λ\*, ν\*) ≤ ℒ(x\*, λ\*, ν\*) = f(x\*) + Σi λ\*i ci(x\*) + Σi ν\*i hi(x\*)
>
>
>
> Với x\* thì hi(x\*) = 0 và ci(x\*) ≤ 0 nên cũng với λ\*i ≥ 0 ta suy ra Σi λ\*i ci(x) + Σi ν\*i hi(x) ≤ 0.
>
>
>
> Vậy f(x\*) + Σi λ\*i ci(x) + Σi ν\*i hi(x) = f(x\*) + số không dương ≤ f(x\*)
>
>
>
> Suy ra:
>
>
>
> q(λ, ν) ≤ q(λ\*, ν\*) = d\* (dual optimal) ≤ ℒ(x\*, λ\*, ν\*) = f(x\*) + Σi λ\*i ci(x\*) + Σi ν\*i hi(x\*) ≤ f(x\*) = p\* (primal optimal)
>
>
>
> Và tới đây, với điều kiện CQ, ví dụ như Slater CQ, thì ta có strong duality: d\* = p\* dẫn đến hai dấu ≤ thứ 2 và 3 ở trên trở thành dấu =:
>
>
>
> q(λ, ν) ≤ q(λ\*, ν\*) = d\* (dual optimal) = ℒ(x\*, λ\*, ν\*) = f(x\*) + Σi λ\*i ci(x\*) + Σi ν\*i hi(x\*) = f(x\*) = p\* (primal optimal)
>
>
>
> Và ý nghĩa của mỗi cái là:
>
>
>
> Dấu bằng thứ nhất q(λ\*, ν\*) = ℒ(x\*, λ\*, ν\*): Cho thấy x\* chính là minimizer của ℒ(x, λ\*, ν\*). Đây chính là điều mà theorem 12.13 này đang nói: Có nghĩa là, bằng cách giải tìm dual solution λ\*, ν\*, lắp vào ℒ, và đi giảm tìm x minimize ℒ, ta sẽ có được primal solution (solution của bài toán gốc)
>
>
>
> Dấu bằng thứ hai f(x\*) + Σi λ\*i ci(x\*) + Σi ν\*i hi(x\*) = f(x\*) cho thấy: λ\*, Lagrange multipler chính là dual solution, cái này chính là theorem 12.12 nói rằng Lagrange multipler gắn với primal solution sẽ chính là cái solve bài toán dual: Tức là, nếu x\* là primal solution, để rồi λ\*, ν\* là Lagrange multipler tương ứng: để cùng nhau chúng thỏa stationary condition ∇ℒ(x\*, λ\*, ν\*) = 0, và complementary Σi λ\*i ci(x\*) = 0 thì λ\*, ν\* cũng chính là nghiệm của dual problem: maximize λ,ν q(λ, ν)
>
>
>
> ---

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=PzLtTlIO-kE)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu bài rất sâu sắc, liên hệ chính xác với kiến thức từ sách Boyd và diễn giải chi tiết, mạch lạc từng bước chứng minh của Định lý 12.13.
>
> **🟡 Minor issues**
>
> **1.** *"Cho LICQ - chính là linearly independent constraint qualification - các ∇ci(x) đều độc lập tuyến tính."*
>
> Định nghĩa LICQ chỉ yêu cầu gradient của các ràng buộc tích cực (active constraints, tức ci(x̄) = 0) tại điểm nghiệm x̄ là độc lập tuyến tính, chứ không phải toàn bộ tất cả ràng buộc.
>
> **2.** *"xảy ra khi một trong các hàm f, hay -ci lồi ngặt (đương nhiên các hàm còn lại lồi)"*
>
> Nếu dựa vào ràng buộc để hàm Lagrangian lồi ngặt, cần thêm điều kiện nhân tử Lagrange tương ứng phải dương nghiêm ngặt (λ̂_i > 0), nếu λ̂_i = 0 thì thành phần đó triệt tiêu và không đóng góp tính lồi ngặt vào Lagrangian.
>
>
> **✓ Strengths**
> - Nắm rất vững ý nghĩa cầu nối giữa nghiệm bài toán dual và nghiệm bài toán primal thông qua hàm Lagrangian.
> - Liên hệ rất tốt chuỗi bất đẳng thức duality từ sách của Boyd để làm sáng tỏ các dấu bằng trong giáo trình Nocedal & Wright.
> - Tự diễn giải lại chứng minh phản chứng của Định lý 12.13 một cách logic, dễ hiểu và chính xác từng bước.
>
> **💡 Deeper notes**
> - Định lý 12.13 còn mang ý nghĩa tính duy nhất của nghiệm primal: nếu ℒ(·, λ̂) lồi ngặt thì điểm cực tiểu x̂ là duy nhất, do đó x̄ = x̂ chính là nghiệm duy nhất của bài toán primal ban đầu.

**🔗 See also:** [Dual problem — definition](#node-nr19nrj) · [Theorem 12.13 — statement](#node-3r5tueo)

<br>

<a id="node-awruifo"></a>

###### Theorem 12.14 — statement and proof
<sub>Định lý 12.14 — phát biểu và chứng minh</sub>

> ▶ **Video 5/6** bắt đầu ở note này (note 6/7) · [↑ Video 4](#node-3r5tueo) · [Video 6 ↓](#node-8y68v2o) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/y8vev8kndvn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/yyqv7bwha1e.png" width="80%"></kbd></p>

> [!NOTE]
> Nhắc lại chút xíu, bài toán dual bữa trước là maximize\_λ q(λ) s.t λ ≥ 0, mà dual solution λ̃ có thể giúp giải tìm primal solution x̄ thông qua theorem vừa rồi - là nếu thỏa vài điều kiện thì bằng cách minimize_x ℒ(x, λ̃ ) thì solution của bài toán này cũng chính là primal solution)
>
>
>
> q(λ) = inf_x ℒ(x, λ)
>
>
>
> Vậy thì đây, là một bài toán dual khác, (mà giải nó cũng có thể giúp giải bài toán primal): maximize x, λ ℒ(x, λ) s.t ∇\_x ℒ(x, λ) = 0, λ ≥ 0.
>
>
>
> Theorem 12.14 đại ý nói rằng nếu vài điều kiện (như f và -ci lồi) và có LICQ, thì nghiệm của bài toán primal (x̄, ƛ) cũng là nghiệm của bài toán Wolfe dual ta cùng phân tích phần chứng minh:
>
>
>
> ---
>
>
>
> Bắt đầu từ ℒ(x̄, ƛ) với (x̄, ƛ) solve bài toán gốc nên ta có vài thứ sau liệt kê ra để dành xài:
>
>
>
> minimize f(x) s.t c(x) ≥ 0
>
>
>
> x̄ dĩ nhiên phải thỏa constraint: c(x̄ ) ≥ 0 (a)
>
>
>
> (x̄, ƛ) thỏa complementary condition của KKT: ƛᵀc(x̄ ) = 0 (b)
>
>
>
> (x̄, ƛ) cũng thỏa stationary condition của KKT: ∇\_x ℒ(x̄, ƛ) = 0 (c)
>
>
>
> ƛ dĩ nhiên ≥ 0 (vì đây là ràng buộc λ khi thiết lập Lagrangian) (d)
>
>
>
> ℒ(x̄, ƛ) = f(x̄ ) - ƛᵀc(x̄) và do (b) nên = f(x̄ ) - 0 = f(x̄) → hàng thứ nhất của chứng minh
>
>
>
> Tiếp, với cặp (x, λ) bất kì thỏa 12.88b, tức ∇\_x ℒ(x, λ) = 0 và λ ≥ 0 thì như vậy với việc λ ≥ 0, và do (a) nên đương nhiên λᵀc(x̄ ) ≥ 0 nên f(x̄) phải ≥ f(x̄) - λᵀc(x̄ )
>
>
>
> Vậy f(x̄) phải ≥ f(x̄) - λᵀc(x̄ ) = ℒ(x̄, λ) → hàng thứ 2,3 của chứng minh
>
>
>
> ---
>
>
>
> Tiếp , ℒ(x̄, λ) = 1 × f(x̄ ) + Σi λi (-ci(x̄ )) do là tổ hợp tuyến tính với các hệ số không âm của các hàm lồi (f(x), -ci(x)) , xét với tư cách hàm theo x, nó cũng là hàm lồi.
>
>
>
> Dùng điều kiện lồi bậc nhất: f(x) ≥ f(x0) + ∇f(x0)ᵀ(x-x0) 
>
>
>
> (cái này dễ nhớ: Nhớ theo kiểu trực giác dùng điều kiện non-negative curvature: Hessian không âm, nên term bậc hai không âm hoặc dùng hình ảnh hàm số cong lên nên tiếp tuyến luôn nằm dưới đồ thị hàm số). Vậy áp dụng cho ℒ:
>
>
>
> ℒ(x̄, λ) ≥ ℒ(x, λ) + ∇ℒ(x, λ)ᵀ(x̄ - x)
>
>
>
> Và vì ∇\_x ℒ(x, λ) = 0 nên ta có ℒ(x̄, λ) ≥ ℒ(x, λ) → hàng 4,5
>
>
>
> Cuối cùng ráp lại hết ta có ℒ(x̄, ƛ) ≥ ℒ(x, λ)
>
>
>
> Và x̄, ƛ thỏa ∇\_x ℒ(x̄, ƛ) = 0 do (c) và ƛ ≥ 0 do (d)
>
>
>
> cho thấy đúng là x̄, ƛ sẽ maximize ℒ(x, λ) s.t ∇\_x ℒ(x, λ) = 0 và λ ≥ 0

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=HB2-G1ppSjQ)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã giải thích chi tiết, chính xác và trực quan từng bước biến đổi trong chứng minh của Định lý 12.14 về Wolfe dual.
>
> **✓ Strengths**
> - Hiểu rất rõ và bóc tách mạch lạc các điều kiện KKT (feasibility, complementary slackness, stationarity, dual feasibility) làm cơ sở cho chứng minh.
> - Giải thích chính xác nguồn gốc tính lồi của hàm Lagrange theo x (tổ hợp tuyến tính với hệ số không âm của các hàm lồi) và cách áp dụng bất đẳng thức đặc trưng bậc nhất của hàm lồi.
>
> **💡 Deeper notes**
> - Trong định lý, giả thiết LICQ chủ yếu dùng để đảm bảo sự tồn tại của nhân tử Lagrange (KKT multiplier) lambda_bar tại nghiệm x_bar; khi đã có KKT thì phần suy dẫn Wolfe dual diễn ra hoàn toàn đại số như bạn đã chỉ ra.

**🔗 See also:** [Theorem 12.10 — proof](#node-qaxpu6x) · [Theorem 12.1 — statement of KKT conditions](./123_first_order_optimality_condition.md#node-hvhhcds)

<br>

<a id="node-8y68v2o"></a>

###### Example 12.11 — dual formulation
<sub>Ví dụ 12.11 — thiết lập bài toán đối ngẫu</sub>

> ▶ **Video 6/6** bắt đầu ở note này (note 7/7) · [↑ Video 5](#node-awruifo) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/75lrgdbbx59.png" width="80%"></kbd></p>

> [!NOTE]
> Bài toán được đặt ra là cực tiểu hóa hàm mục tiêu dưới dạng tích vô hướng c^T x, thỏa mãn điều kiện ràng buộc Ax - b &gt;= 0. Trong bài toán tổng quát, các ràng buộc thường được biểu diễn dưới dạng c_i(x) &gt;= 0 với i = 1, 2, ..., m. Khi gom toàn bộ các thành phần c_i thành một hàm vector, ta thu được điều kiện ràng buộc c(x) &gt;= 0, trong đó hàm vector này chính là Ax - b. Do Ax - b là một vector, mỗi thành phần c_i(x) tương ứng với tích vô hướng giữa hàng thứ i của ma trận A với x trừ đi phần tử b_i tương ứng của vector b. Cụ thể, ràng buộc thứ nhất c_1(x) &gt;= 0 tương đương với tích vô hướng của hàng thứ nhất của A với x trừ đi b_1 &gt;= 0; ràng buộc thứ hai c_2(x) &gt;= 0 tương đương với tích vô hướng của hàng thứ hai của A với x trừ đi b_2 &gt;= 0. Cách biểu diễn này làm rõ mối liên hệ giữa bài toán cụ thể và dạng tổng quát c(x) &gt;= 0 thường gặp. Tiếp theo, ta xét bản chất của hàm mục tiêu đối ngẫu (dual objective function). 
>
>
>
> Theo định nghĩa, hàm mục tiêu đối ngẫu là infimum theo x của hàm Lagrangian, do đó cần xác định hàm Lagrangian trước. Trong trường hợp này, hàm Lagrangian được xác định bởi L(x, λ) = f(x) - λ^T(Ax - b) = c^T x - λ^T(Ax - b). Bằng cách cực tiểu hóa (lấy infimum) hàm Lagrangian này theo biến x, ta thu được hàm mục tiêu đối ngẫu phụ thuộc vào biến λ. Khi khai triển và nhóm các số hạng chứa biến x, ta nhận thấy đây là một hàm tuyến tính đối với x. 
>
>
>
> Tương tự như trong trường hợp đơn giản một biến ax + b đại diện cho một đường thẳng: khi hệ số a dương, đường thẳng dốc lên; khi a âm, đường thẳng dốc xuống. Dù dốc lên hay dốc xuống, khi tìm giá trị x để hàm số đạt cực tiểu, hàm số đều tiến về trừ vô cùng (-∞). Nói cách khác, đối với một hàm tuyến tính, nếu hệ số a khác 0 thì infimum của hàm theo x sẽ bằng -∞. Đối với hàm tuyến tính đa biến, tính chất này vẫn giữ nguyên, tương tự như việc lấy infimum của một mặt phẳng nghiêng trong không gian. Từ đây, ta liên hệ đến khái niệm tập xác định của hàm đối ngẫu, tức là tập hợp các giá trị λ sao cho hàm q(λ) lớn hơn -∞. Để bài toán đối ngẫu có ý nghĩa, hàm đối ngẫu bắt buộc phải xác định, tức là phải khác -∞. Do đó, điều kiện tiên quyết là λ phải thỏa mãn A^T λ = c để đảm bảo q(λ) xác định trước. Khi đó, hàm Lagrangian chỉ còn lại b^T λ, và infimum của nó theo x cũng chính bằng b^T λ. Như vậy, hàm đối ngẫu hoàn toàn xác định và nhận giá trị q(λ) = b^T λ. 
>
>
>
> Trong bài toán đối ngẫu, điều kiện A^T λ = c đóng vai trò là một ràng buộc. Theo tài liệu về tối ưu lồi của Stephen Boyd, điều kiện này được gọi là ràng buộc ngầm (implicit constraint). Trước khi xem xét các ràng buộc tường minh (explicit constraints) như λ &gt;= 0, bài toán bắt buộc phải thỏa mãn ràng buộc ngầm nhằm đảm bảo λ nằm trong tập xác định của hàm q, tức là miền giá trị khiến cho q(λ) &gt; -∞. Công thức 12.90 là một minh chứng cụ thể cho việc thiết lập ràng buộc ngầm này.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=j85JoFMH0F0)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích trực quan và chính xác về bản chất của hàm mục tiêu đối ngẫu cũng như nguồn gốc của ràng buộc ngầm theo quan điểm tối ưu lồi.
>
> **✓ Strengths**
> - Giải thích cặn kẽ cách biểu diễn ràng buộc dạng vector Ax - b >= 0 từ các thành phần ràng buộc vô hướng c_i(x) >= 0.
> - Sử dụng trực giác hình học chính xác (đường thẳng/mặt phẳng nghiêng) để giải thích vì sao infimum của hàm tuyến tính bằng -vô cùng khi gradient khác 0.
> - Liên hệ chuẩn xác với khái niệm 'ràng buộc ngầm' (implicit constraint) từ miền xác định của hàm đối ngẫu theo tài liệu của Boyd.
>
> **💡 Deeper notes**
> - Điều kiện λ >= 0 xuất phát trực tiếp từ việc nhân tử Lagrange cho ràng buộc bất đẳng thức dạng Ax - b >= 0 phải không âm để hàm Lagrangian luôn là chặn dưới của bài toán gốc.

<br>


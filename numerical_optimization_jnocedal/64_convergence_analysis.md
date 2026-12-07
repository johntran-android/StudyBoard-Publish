# 6.4 Convergence Analysis

📊 **Progress:** `5` Notes | `6` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Introduction** · Mở đầu |
| 1 | [Introduction — challenges in quasi-Newton convergence analysis](#node-r7rljvg)<br><sub>Mở đầu — thách thức trong phân tích hội tụ quasi-Newton</sub> |
| | **Assumption 6.1 — Strictly convex level sets** · Giả định 6.1 — Tập dưới mức lồi ngặt |
| 2 | [Assumption 6.1 — smoothness, convexity, and Hessian bounds](#node-b16qi3b)<br><sub>Giả định 6.1 — tính trơn, tính lồi và chặn ma trận Hessian</sub> |
| | **Theorem 6.5 — Global convergence of BFGS** · Định lý 6.5 — Hội tụ toàn cục của BFGS |
| 3 | [Theorem 6.5 — proof (1/3): curvature bounds from average Hessian](#node-tyeym11)<br><sub>Định lý 6.5 — chứng minh (1/3): chặn độ cong qua Hessian trung bình</sub> |
| 4 | [Theorem 6.5 — proof (2/3): trace formula for the BFGS update](#node-gt8mtjy)<br><sub>Định lý 6.5 — chứng minh (2/3): công thức vết cho cập nhật BFGS</sub> |
| 5 | [Theorem 6.5 — proof (3/3): convergence conclusion and practical relevance](#node-e4msnnl)<br><sub>Định lý 6.5 — chứng minh (3/3): kết luận hội tụ và ý nghĩa thực tế</sub> |

---

<a id="node-haesk0l"></a>

<br>

<a id="node-r7rljvg"></a>

## Introduction — challenges in quasi-Newton convergence analysis
<sub>Mở đầu — thách thức trong phân tích hội tụ quasi-Newton</sub>

<p align="center"><kbd><img src="assets/w28teck7el.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là mở đầu gs nói trước rằng, ta chưa thể chứng minh được là quasi-Newton (như BFGS hay SR1) sẽ hội tụ được đến stationary point với initial point bất kì cũng như cách xấp xỉ Hessian bất kì.
>
> Do đó trong phần này, gs sẽ dựa trên một số điều kiện như hàm objective convex hoặc các iterate thỏa mãn một vài tính chất nhất định nào đó.

<br>

<a id="node-b16qi3b"></a>

### Assumption 6.1 — smoothness, convexity, and Hessian bounds
<sub>Giả định 6.1 — tính trơn, tính lồi và chặn ma trận Hessian</sub>

<p align="center"><kbd><img src="assets/i540g4dnrj.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là phần này gs sẽ chứng minh tính hội tụ toàn cục của BFGS với practical line search, và hàm số mục tiêu có tính smooth và convex, điểm ban đầu x0 tùy ý, matrix Hessian approx H0 cũng được khởi tạo tùy ý sao cho đối xứng và xác định dương.
>
> Về mặt toán học thì những giả định này được thể hiện bởi 
>
> i) hàm f twice continuously differentiable  → đây là ý cho hàm trơn 
>
> Convex: trong level set L = {x: f(x) ≤ f(x0)}, là convex set, và tồn tại hai hằng số dương sao cho m||z||² ≤ zᵀG(x)z ≤ M||z||² ∀z và x ∈ L
>
> → Cái này đại khái nghĩa là quadratic form của Hessian tại mọi điểm trong L đều bị chặn dưới và trên, tức là nó không thể quá nhỏ → độ cong (Hessian man thông tin độ cong) quá nhỏ, hàm gần như phẳng, nhưng không thể quá to → khiến hàm thay đổi quá nhanh.
>
> Và gs nói ý ii) hàm chứa Hessian G(x) xác định dương và bài toán có một minimizer x* độc nhất thuộc L
>
> → Ý này dễ thấy, vì với mọi z thì 0 < m||z||² ≤ zᵀG(x)z → G(x) ≻ 0
>
> Còn vụ unique minimizer là vì trong tập L, G(x) luôn xác định dương → hàm số f gọi là strictly convex. Và điều kiện m||z||² ≤ zᵀG(x)z ≤ M||z||² cũng sẽ hàm ý là tập L là tập đóng. Như vậy có nghĩa là khi → ra khỏi tập này từ bất kì hướng nào, hàm f sẽ vọt lên. Do đó nhất định tồn tại cực tiểu nằm trong L, và cùng với tính lồi chặt sẽ cho thấy nó là unique.

<br>

<a id="node-tyeym11"></a>

#### Theorem 6.5 — proof (1/3): curvature bounds from average Hessian
<sub>Định lý 6.5 — chứng minh (1/3): chặn độ cong qua Hessian trung bình</sub>

<p align="center"><kbd><img src="assets/khdjej25nm.png" width="80%"></kbd></p>

> [!NOTE]
> 6.12: yk = Gbark αkpk = Gbark sk với vì Gbar là trung bình Hessian từ xk → xk+1:∫0:1 G(xk + ταkpk)dτ
>
> ykTsk = (Gbark sk)ᵀsk = skT Gbark sk và: 
>
> 1) vì Gbar là hessian trung bình như định nghĩa trên, mà pk phải là descent direction cùng với cái ý gọi là practical line search (khiến tính ra αk hợp lí) nên nó không thể dẫn ta đi ra khỏi level set L, 
>
> 2) và đặc biệt là L là tập lồi, nên nếu xk, xk+1 thuộc L thì mọi điểm trên line segment nói chúng đều thuộc L, như vậy đủ cơ sở để nói mọi matrix G(xk + ταkpk) đều thỏa assumption (6.1)
>
> Vậy ykTsk / skTsk = skTGbarksk / skTsk ≥ m (6.40)
>
> -----
>
> Tiếp, tiếp tục với ý mọi matrix G(xk + ταkpk) đều thỏa assumption (6.1), tức xác định dương, thì như vậy Gbark cũng xác định dương (tổng của các xác định dương thì cũng xdd). Do đó, mọi trị riêng đều dương, nên có thể tách Gbark = (Gbark)^(1/2)(Gbark)^(1/2)
>
> ⇨ ykTyk = (skTGbark)(Gbarkᵀsk) = skT (Gbark)² sk 
>
> = skT (Gbark)^1/2 Gbark (Gbark)^1/2 sk 
>
> = zkT Gbark zk (Đặt zk = (Gbark)^(1/2)sk)
>
> ⇨ ykTyk / ykTsk = zkT Gbark zk / zkTzk ≤ M (6.41)
>
> Tạm hiểu là tí nữa ta sẽ xài hai cái kết quả này
>
> -----
>
> Cuối cùng, gs nói để phân tích hội tụ của quasi Newton, sẽ khó hơn là các pp khác, vì trong pp này, matrix approx Hessian thay đổi liên tục trong quá trình thuật toán chạy. Nên ta khó mà nắm bắt được trị riêng của nó. Nên ta sẽ sử dụng hai công cụ quan trọng là trace và det, như đã biết từ 1806: là tổng và tích của trị riêng, ý nghĩa là nếu ko nắm bắt được cụ thể giá trị của trị riêng, nhưng nếu nắm bắt được cái tổng và tích thì ta cũng có thể chỉ ra giới hạn của trị riêng (nắm bắt ở đây ý nói, nắm bắt hành vi, khoảng giá trị của nó)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Ghi chú rất chính xác trong việc tái hiện các công thức và cung cấp cái nhìn sâu sắc về lý do tại sao các công cụ như trace và determinant lại hữu ích trong phân tích. Tuy nhiên, một vài điểm giải thích chi tiết hơn về các giả định không được trình bày trực tiếp trong đoạn văn bản gốc.

**🔗 See also:** [Secant equation — rationale for matching gradients at adjacent iterates](./61_the_bfgs_method.md#node-j54km63)

<br>

<a id="node-gt8mtjy"></a>

##### Theorem 6.5 — proof (2/3): trace formula for the BFGS update
<sub>Định lý 6.5 — chứng minh (2/3): công thức vết cho cập nhật BFGS</sub>

<p align="center"><kbd><img src="assets/pf0jlr5kav.png" width="80%"></kbd></p>

> [!NOTE]
> Công thức update Bk 6.19 bữa trước: 
>
> Bk+1 = Bk - BkskskTBk / skTBksk + ykykT / ykTsk
>
> Tính trace Bk+1:
>
> tr(Bk+1) = tr[Bk - BkskskTBk / skTBksk + ykykT / ykTsk]
>
> ⇔ tr(Bk+1) = tr(Bk) - tr(BkskskTBk / skTBksk) + tr(ykykT / ykTsk) | trace có tính linearity
>
> =  tr(Bk) - tr(BkskskTBk) / skTBksk + tr(ykykT) / ykTsk) | vẫn là tính linearity (αA) = α tr(A)
>
> =  tr(Bk) - tr((skTBk)ᵀskTBk) / skTBksk + tr(ykykT) / ykTsk) 
>
> Tới đây nhớ lại bản chất của trace: tổng entries đường chéo:
>
> tr(AᵀA) = Σii (AᵀA)_ii = Σi (aiTai) = Σij(Aij)² = ||A||² , chính là Frobenius norm (hay còn gọi là Eucledian norm)
>
> ⇨ ..= tr(Bk) - ||Bksk||² / skTBksk + ||yk||² / ykTsk  (6.44)
>
> (với tr(ykykT) thì coi như tr((ykTI)ᵀ(ykTI)) = ||ITyk|| = ||yk|| thôi)
>
> Nhưng cũng có cách khác cũng dễ: tr(AB) = tr(BA) ⇨ tr(ykykT) = tr(ykTyk) = ykTyk (trace của scalar = scalar) = ||yk||². và tr(BkskskTBk) = tr(BkTskskTBk) = tr(vvT) với v = BkTsk, = tr(vTv) = vTv = ||v||² = ||BkTsk||²

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **93/100** · ✓ Move on
>
> Bạn đã trình bày một cách xuất sắc việc chứng minh công thức (6.44), với các bước rất chi tiết và sử dụng đúng các tính chất của trace. Đặc biệt, việc sử dụng tính chất tr(AB) = tr(BA) là một cách rất thanh lịch để đơn giản hóa các số hạng, giúp bài giải rõ ràng và chính xác hơn.

**🔗 See also:** [BFGS properties — computational efficiency and superlinear convergence rate](./61_the_bfgs_method.md#node-af7o6pq)

<br>

<a id="node-e4msnnl"></a>

###### Theorem 6.5 — proof (3/3): convergence conclusion and practical relevance
<sub>Định lý 6.5 — chứng minh (3/3): kết luận hội tụ và ý nghĩa thực tế</sub>

<p align="center"><kbd><img src="assets/1yeiesku7id.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/chlvlur8sei.png" width="80%"></kbd></p>

> [!NOTE]
> (TẠM DỪNG Ở ĐÂY, QUAY LẠI PHẦN NÀY SAU, VÌ CHỦ YẾU CHỈ LÀ DÙNG KIẾN THỨC GIẢI TÍCH THỰC ĐỂ CHỨNG MINH VỀ MẶT TOÁN HỌC RẰNG THUẬT TOÁN VỚI ĐIỀU KIỆN LÍ TƯỞNG SẼ HỘI TỤ, KHÔNG CÓ GIÁ TRỊ NHIỀU TRONG THỰC TIỄN)

<br>


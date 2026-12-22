# 3.5.2 Maximizing the evidence function

📊 **Progress:** `3` Notes | `4` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Maximization with respect to α** · Tối đa hóa theo α |
| 1 | [Maximizing for α — eigenvalue decomposition setup](#node-nc5qxnz)<br><sub>Tối đa hóa theo α — thiết lập khai triển trị riêng</sub> |
| 2 | [Maximizing for α — iterative update formula](#node-vstyyq2)<br><sub>Tối đa hóa theo α — công thức cập nhật lặp</sub> |
| | **Maximization with respect to β** · Tối đa hóa theo β |
| 3 | [Maximizing for β — derivative of marginal log-likelihood](#node-l71837c)<br><sub>Tối đa hóa theo β — đạo hàm log-likelihood biên</sub> |

---

<a id="node-672b1t4"></a>

<br>

<a id="node-nc5qxnz"></a>

## Maximizing for α — eigenvalue decomposition setup
<sub>Tối đa hóa theo α — thiết lập khai triển trị riêng</sub>

<p align="center"><kbd><img src="assets/5dbozml4vmg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5jwvkqoof24.png" width="80%"></kbd></p>

> [!NOTE]
> Cùng tìm hiểu phần này.
>
>
>
> Đầu tiên gs nói ta sẽ đi maximizing model evidence p(𝐭|α, β) theo α. Ý nghĩa về model evidence này trong các note trước mình đã nói nhiều nên ko nói lại nữa cho bớt, dài nhưng có thể nói cực nhanh, rằng cái này chính là p(𝒟|**ℳ**i) là kết qủa khi đã average out p(𝒟|**ℳ**i, 𝐰) over 𝐰 \~ p(𝐰|α) và với ℳi là distribution model cụ thể sau đây: T|𝐱 \~ 𝒩(𝐰ᵀΦ(𝐱), 1/β). Nên p(𝒟|ℳi) này chính là p(𝐭|β, α,𝐗), bỏ đi 𝐗 cho gọn bớt thì ta có p(𝐭|α, β).
>
>
>
> ---
>
>
>
> Thế thì trước khi đi giải bài toán tối ưu maximize over α {p(𝐭|α, β}, tức tìm α, để p(𝐭|α, β) lớn nhất gs làm vài công tác chuẩn bị: định nghĩa ra equation (β𝚽ᵀ𝚽)ui = λi ui và nói với 3.81 thì 𝐀 có eigenvalues là α + λi. Thế là thế nào nhỉ?
>
>
>
> Là vầy: Theo link (Hessian of Regularized Error Function) ta thấy phần trước, ta đã đặt matrix 𝐀 = α𝐈 + β 𝚽ᵀ𝚽. Mà (β𝚽ᵀ𝚽 )𝐮i = λi 𝐮i ở đây chỉ đơn giản là có nghĩa là ta gọi λi và 𝐮i là eigenvalue và eigenvector tương ứng của matrix β𝚽ᵀ𝚽 (vì như đã học trong MIᵀ 18.06, eigenvector và eigenvalue của matrix 𝐀 là scalar λ và vector thỏa 𝐀**𝐮** = λ𝐮, mang ý nghĩa là thông qua linear transformation bởi matrix 𝐀, vector 𝐮 chỉ bị kéo giãn bởi scalar λ chứ không bị đổi hướng). Thế thì lập luận như sau:
>
>
>
> (β𝚽ᵀ𝚽)𝐮i = λi 𝐮i, cộng hai vế cho α𝐮i
>
>
>
> ⇔ (β𝚽ᵀ𝚽)𝐮i + α𝐮i= λi 𝐮i + α 𝐮i
>
>
>
> ⇔ (β𝚽ᵀ𝚽 + α𝐈) 𝐮i= λi 𝐮i + α 𝐮i
>
>
>
> ⇔ (β𝚽ᵀ𝚽 + α𝐈) 𝐮i= (λi + α) 𝐮i
>
>
>
> và với equation này, theo định nghĩa của eigenvector ta kết luận 𝐮i cũng là eigenvector của 𝐀 = β𝚽ᵀ𝚽 + α𝐈 với eigenvalue là λi + α.
>
>
>
> ---
>
>
>
> Tiếp, lôi ra lại công thức 3.86 bữa trước (xem link Log Marginal Likelihood Derivation):
>
>
>
> ln p(𝐭|α, β) = (M/2) ln(α) + (N/2) ln (β) - E(𝐦N) - 1/2 ln |𝐀| - (N/2) ln(2π),
>
>
>
> và xét ln |𝐀|:
>
>
>
> Ta sẽ tính đạo hàm theo α. (có thể hiểu là tí nữa mình sẽ dùng điều kiện tối ưu bậc chất: đạo hàm của objective function p(𝐭|α,β), d/dα p(𝐭|α, β) = 0, nên đây là ta đang chuẩn bị trước)
>
>
>
> d/dα ln |𝐀| = d/dα ln |β𝚽ᵀ𝚽 + α𝐈|, có kết quả như công thức 3.88. Thử giải thích xem vì sao?
>
>
>
> → Là vầy, cũng không khó hiểu, ta đã nói ở trên, matrix 𝐀 có các eigenvalues là λi + α. Mà trong MIT 18.06 mình đã học, det (định thức của matrix) chính là tích các eigenvalue. Nên |𝐀|, hay det A = Πi (λi + α).
>
>
>
> ⇒ d/dα ln |A| = d/dα ln \[Πi (λi + α)\] = d/dα Σi \[ln (λi + α)\] (dùng tính chất hàm log)
>
>
>
> = Σi d/dα \[ln (λi + α)\] (đạo hàm của tổng = tổng đạo hàm)
>
>
>
> = Σi \[d/d((λi + α)) \[ln (λi + α)\] . d/dα (λi + α)\] (chain rule)
>
>
>
> = Σi \[1 / (λi + α)\] → đây là 3.88
>
>
>
> ---
>
>
>
> Tiếp, như đã nói ở trên, để giải bài toán tối ưu maximize over α p(𝐭|α, β), ta sẽ chuyển sang bài toán tương đương là maximize over α ln p(t|α, β) ta dùng điều kiện cần bậc nhất:
>
>
>
> d/dα ln p(𝐭|α, β) = 0
>
>
>
> Thay công thức ln p(𝐭|α, β) bữa trước vào:
>
>
>
> ⇔ d/dα \[(M/2) ln(α) + (N/2) ln (β) - E(𝐦N) - 1/2 ln |𝐀| - (N/2) ln(2π)\] = 0
>
>
>
> ⇔ d/dα \[(M/2) ln(α)\] + d/dα \[E(𝐦N)\] - 1/2 d/dα ln |𝐀| = 0  
>
>
>
> ---
>
>
>
> Xét riêng đạo hàm theo α của E(𝐦N):
>
>
>
> dE = ∇E(𝐦N)ᵀd𝐦N = 𝟎ᵀ\[d𝐦N/dα\]dα = 0 dα ⇒ dE/dα = 0
>
>
>
> ---
>
>
>
> ⇔ d/dα \[(M/2) ln(α) - (β/2) ||𝐭 - 𝚽𝐦N||² - (α/2)(𝐦N)ᵀ𝐦N - 1/2 ln |𝐀|\] = 0
>
>
>
> ⇔ M/2α - (1/2) (𝐦N)ᵀ𝐦N - 1/2 \[Σi \[1 / (λi + α)\]\] = 0 → 3.89
>
>
>
> ⇔ M - α(𝐦N)ᵀ𝐦N - α \[Σi \[1 / (λi + α)\]\] = 0
>
>
>
> ⇔ α(𝐦N)ᵀ𝐦N = M - α Σi \[1 / (λi + α)\], đặt là γ
>
>
>
> ⇔ α = γ / (𝐦N)ᵀ𝐦N, đây là critical point (hay stationary point).
>
>
>
> Và tới đây để kết luận γ / (𝐦N)ᵀ𝐦N là maximizer thì đúng ra ta phải check điều kiện bậc hai nữa: Nhưng gs bỏ qua, ta cũng tạm tin theo vậy.
>
>
>
> Nói thêm cái đoạn đặt γ = M - α Σi \[1 / (λi + α)\], biến đổi tí xíu:
>
>
>
> = Σi=1:M (1 - α \[1 / (λi + α)\])
>
>
>
> = Σi=1:M (λi + α - α) / (λi + α)
>
>
>
> = Σi=1:M \[λi / (λi + α)\] → 3.91

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú rất tốt, tự suy luận và chứng minh chi tiết các bước Bishop viết vắn tắt như giá trị riêng của A, đạo hàm log-định thức và biến đổi của γ. Chỉ còn một chỗ bỏ ngỏ về đạo hàm của E(m_N) và cần làm rõ rằng hệ thức cho α là phương trình ẩn.
>
> **🟡 Minor issues**
>
> **1.** *"𝐗ét riêng đạo hàm theo α của E(𝐦N) = (β/2) ||𝐭 - 𝚽𝐦N||² + (α/2)(𝐦N)ᵀ𝐦N)
với 𝐦N = β𝐀⁻¹ 𝚽ᵀ𝐭
..."*
>
> Bạn chưa hoàn thành bước này: vì m_N cũng phụ thuộc vào α nên khi lấy đạo hàm toàn phần theo α của E(m_N), đúng ra phải có thêm số hạng theo quy tắc chuỗi liên quan đến dm_N/dα. Tuy nhiên số hạng này triệt tiêu vì m_N làm cực tiểu hoá E(w), tức ∇_w E(m_N) = 0.
>
> **2.** *"⇔ α = γ / (𝐦N)ᵀ𝐦N, đây là critical point (hay statationary point)."*
>
> Cần lưu ý rằng đây không phải là nghiệm tường minh (closed-form solution) để tính ngay ra α, vì cả γ và m_N đều là các hàm phụ thuộc vào α. Đây là một phương trình ẩn (implicit equation) dùng cho thuật toán lặp điểm bất động (fixed-point iteration).
>
>
> **✓ Strengths**
> - Chứng minh tường minh và chặt chẽ việc ma trận A có các giá trị riêng λ_i + α từ phương trình vector riêng ban đầu.
> - Tự triển khai đầy đủ các bước tính đạo hàm d/dα ln|A| dựa trên tính chất định thức bằng tích các giá trị riêng.
> - Biến đổi đại số chính xác từ điều kiện điểm dừng ra dạng gọn của hệ thức α và định nghĩa của γ.
>
> **💡 Deeper notes**
> - Đạo hàm toàn phần của E(m_N) theo α: theo định lý bao (envelope theorem), d/dα E(m_N) = ∂E/∂α + (∇_w E(m_N))^T (dm_N/dα). Vì m_N là điểm cực tiểu của E(w) nên ∇_w E(m_N) = 0, làm thành phần gián tiếp qua m_N biến mất, chỉ còn lại ∂E/∂α = 1/2 m_N^T m_N.
> - Công thức (3.92) định nghĩa một phép lặp: ở mỗi bước, ta cố định α hiện tại để tính m_N và γ, sau đó dùng hệ thức này để cập nhật giá trị α mới cho đến khi hội tụ.

**🔗 See also:** [Log marginal likelihood — step 1/2: completing square of error function](./351_evaluation_of_the_evidence_function.md#node-vpu7vqs) · [Lecture 21: Eigenvalues And Eigenvectors *(Mit 18.06)*](../mit1806_gstrang/lecture_21_eigenvalues_and_eigenvectors.md#node-aiwkaf3) · [Log marginal likelihood — step 2/2: gaussian integration](./351_evaluation_of_the_evidence_function.md#node-ddcs0pi) · [Maximizing for β — derivative of marginal log-likelihood](#node-l71837c) · [Iterative re-estimation — convergence and Figure 3.16](./353_effective_number_of_parameters.md#node-00gilsq) · [Exercise 3.21 — proof using eigenvalues and eigenvectors](./37_exercises.md#node-3ldsqi5) · [Evidence Framework Alpha Estimation](./572_hyperparameter_optimization.md#node-y03z4dg) · [Differential of A⁻¹ — derivation via product rule on identity *(MIT 18S096 Matrix Calculus for ML)*](../mit_18s096_matrix_calculus_for_ml/lec_2_part_2_vectorization_of_matrix_function.md#node-ms9bk9i)

<br>

<a id="node-vstyyq2"></a>

### Maximizing for α — iterative update formula
<sub>Tối đa hóa theo α — công thức cập nhật lặp</sub>

<p align="center"><kbd><img src="assets/xqrk194gewl.png" width="80%"></kbd></p>

> [!NOTE]
> 𝐦N = β**S𝐍Φ**ᵀ𝐭
>
>
>
> γ = Σi=1:M \[λi / (λi + α)\]
>
>
>
> Rồi, thế thì, đại khái là trong công thức minimizer của bài tóan, α = γ / (𝐦N)ᵀ𝐦N, thì có đặc điểm là γ, cũng phụ thuộc α và 𝐦N, với ý nghĩa như ta đã biết bữa trước rằng nó là mean của posterior f(𝐰|𝒟,α), mà cái này ∝ f(𝒟|𝐰)f(𝐰|α) nên dĩ nhiên 𝐦N cũng phụ thuộc α. Vậy công thức trên vẫn chỉ là một hàm theo α.
>
>
>
> Do đó gs nói ta sẽ dùng một cơ chế iterative, bắt đầu với việc chọn α0, rồi lặp lại các bước: Từ α0, tính mN, γ, thay vào tính α1, lặp lại như vậy để có α2,.. cứ thế cho đến khi hội tụ. (chưa hiểu cụ thể, vì gs chỉ nói sơ)
>
>
>
> Một điểm nữa, trong quá trình tính ta sẽ cần λi, là eigenvalue của β𝚽ᵀ𝚽, và ta sẽ tính eigenvalue của 𝚽ᵀ𝚽 rồi nhân β (cái này đơn giản, vì dĩ nhiên eigenvalue của β𝚽ᵀ𝚽 = β × eigenvalue của 𝚽ᵀ𝚽)
>
>
>
> ---
>
>
>
> Cuối cùng ông nhấn mạnh quá trình xác định α hoàn toàn chỉ dựa trên training data. Khác với các làm của MLE, nơi ta phải tách riêng dataset để làm việc này. Hiểu ý này thế nào?
>
>
>
> Đó là, mình nhớ trong note trước đây có nói, **nếu ta đi tìm α theo cách maximize likelihood, thì nó sẽ cho ra kết quả bị overfit**. Lí do là trước đây ta đã hiểu regularization hyperparam thực chất là α/β (xem note Ước lượng Bayes và MAP). Do đó khi ta đi tìm α theo cách maximize likelihood, chính là ta tìm λ để giảm regularization loss, và với ràng buộc λ ≥ 0, cơ bản là nó sẽ set λ = 0, tạo ra một mô hình phức tạp hết cỡ (vì ko còn ràng buộc nào cho tham số w) dẫn đến overfit training set. Do đó, nếu làm theo cách này, bắt buộc phải dùng validation set. 
>
> Trong khi đó, với cách làm maximize model evidence, thì chỉ cần làm trực tiếp trên training set. Vì trong cả hai trường hợp là mô hình quá phức tạp hay quá đơn giản thì model evidence đều sẽ cao, mà ta đã thấy minh họa trong bài trước khi đã thấy đồ thị của model evidence theo M (M ở đây cũng là hyperparameter quy định độ phức tạp của mô hình).  Tương tự, với α, β cũng vậy, đều sẽ chi phối độ phức tạp của mô hình. Và việc tìm chúng theo cách maximize model evidence sẽ ra kết quả là giá trị khiến mô hình ko quá phức tạp cũng ko quá đơn giản

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **82/100** · ✓ Move on
>
> Ghi chú nắm rất tốt cơ chế lặp (iterative procedure), cách tối ưu tính toán trị riêng và bản chất vì sao Evidence Approximation không cần tập validation. Tuy nhiên, có một điểm nhầm lẫn ngược từ ('cao' thay vì 'thấp') khi giải thích về model evidence ở hai cực đoan.
>
> **🟡 Minor issues**
>
> **1.** *"Vì trong cả hai trường hợp là mô hình quá phức tạp hay quá đơn giản thì model evidence đều sẽ cao"*
>
> Đây là sự nhầm lẫn câu chữ (lapsus calami): model evidence thực tế đều sẽ THẤP (bị phạt/giảm) ở cả hai cực đoan (quá đơn giản thì underfit, quá phức tạp thì bị phạt bởi Occam factor do xác suất bị dàn mỏng). Do đồ thị của evidence có dạng đỉnh ở khoảng giữa nên việc tối đa hóa (maximize) nó mới chọn được mô hình cân bằng như câu sau bạn đã kết luận.
>
> **2.** *"trong công thức minimizer của bài tóan, α = γ / (𝐦N)ᵀ𝐦N"*
>
> Về mặt thuật ngữ, bài toán ở đây là cực đại hóa bằng chứng thực nghiệm (maximize marginal likelihood / model evidence), nên điểm dừng (stationary point) này tương ứng với nghiệm cực đại (maximizer), không phải minimizer.
>
>
> **✓ Strengths**
> - Hiểu chính xác bản chất nghiệm ẩn (implicit solution) của alpha và lý do vì sao phải dùng thuật toán lặp.
> - Nắm được mẹo tối ưu tính toán: ma trận thiết kế cố định nên chỉ cần tính trị riêng của Phi^T Phi một lần rồi nhân beta.
> - Hiểu sâu sắc sự khác biệt cốt lõi giữa MLE (bị overfit nếu tự học hyperparameter trên tập train, dẫn đến lambda=0) và Bayesian Evidence (tự động điều hòa mà không cần tập validation tách riêng).
>
> **💡 Deeper notes**
> - Bishop dùng từ 'mode m_N' thay vì 'mean' vì nghiệm tổng quát của xấp xỉ evidence áp dụng cho posterior mode; trong mô hình tuyến tính Gaussian thì mode trùng với mean, nhưng với các mô hình phi tuyến hoặc phân loại sau này thì mode và mean có thể phân kỳ.
> - Cơ chế lặp cập nhật alpha và beta thực chất có thể được nhìn nhận dưới góc độ của thuật toán EM (Expectation-Maximization), trong đó w là biến ẩn (latent variable).

**🔗 See also:** [Posterior distribution — meaning: mode and point estimation](./331_bayesian_linear_regression.md#node-nt82rck) · [3.2.0 The Bias-Variance Decomposition](./320_the_bias_variance_decomposition.md#node-0nolzxg) · [Bayesian curve fitting — posterior distribution and MAP estimation](./125_curve_fitting_re_visited.md#node-8z48xwr)

<br>

<a id="node-l71837c"></a>

#### Maximizing for β — derivative of marginal log-likelihood
<sub>Tối đa hóa theo β — đạo hàm log-likelihood biên</sub>

<p align="center"><kbd><img src="assets/l2y2r0uaog.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, ta làm cho β, maximize over β f(𝐭|α, β), và cũng equivalent với maximize ln f(𝐭|α,β):
>
>
>
> Điều kiện cần bậc nhất:
>
>
>
> d/dβ ln f(𝐭|α,β)\] = 0
>
>
>
> ⇔ d/dβ \[(M/2) ln(α) + (N/2) ln (β) - E(𝐦N) - 1/2 ln |𝐀| - (N/2) ln(2π)\] = 0\
> \
> với E(𝐦N) = (β/2) ||𝐭 - **Φm**N||² + (α/2)(𝐦N)ᵀ𝐦N), chỉ có term đầu dính tới β
>
>
>
> ⇔d/dβ \[(N/2) ln (β) - (β/2) ||𝐭 - **Φm**N||² - 1/2 ln |𝐀|\] = 0
>
>
>
> ⇔ d/dβ \[(N/2) ln (β) - (β/2) ||𝐭 - **Φm**N||² - 1/2 ln \[Πi (λi + α)\]\] = 0
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - d/dβ\[1/2 ln \[Πi (λi + α)\]\] = 0
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - (1/2) Σi d/dβ ln(λi + α)\] = 0
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - (1/2) Σi \[1/ (λi + α) . dλi/dβ\] = 0
>
>
>
> Đến đây ta cần dλi/dβ, lập luận như sau. 𝐗ét (β𝚽ᵀ𝚽)𝐮i = λi 𝐮i, chia hai vế cho β, ta có 𝚽ᵀ**Φ u**i = (λi/β) 𝐮i ⇒ (λi/β) là eigenvalue của 𝚽ᵀ𝚽, với eigenvector là 𝐮i, ta đặt scalar này là 𝐞i: ei = λi/β.
>
>
>
> Như vậy với ei là eigenvalue của 𝚽ᵀ𝚽, ta có hàm λi = ei β, là hàm tuyến tính theo β vì ei chỉ là constant. Do đó dλi/dβ = ei.
>
>
>
> Và ei lại là λi/β. Vậy dλi/dβ = λi/β.
>
>
>
> ---
>
>
>
> Thay kết qủa trên vào
>
>
>
> ..⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - (1/2) Σi \[1/ (λi + α) . λi/β\] = 0
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - (1/2) Σi \[λi/(λi + α)β\] = 0
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - (1/2β) Σi \[λi/(λi + α)\] = 0
>
>
>
> Thay γ = Σi \[λi/(λi + α)\]
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - (1/2β) γ = 0
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² - γ/2β = 0 → đây là 3.94
>
>
>
> ⇔ N/2β - (1/2) ||𝐭 - **Φm**N||² = γ/2β
>
>
>
> ⇔ N/β -  ||𝐭 - **Φm**N||² = γ/β 
>
>
>
> ⇔ - ||𝐭 - **Φm**N||² = γ/β - N/β
>
>
>
> ⇔ - ||𝐭 - **Φm**N||² = 1/β(γ - N)
>
>
>
> ⇔ \[- 1/(γ - N)\] ||𝐭 - **Φm**N||² = 1/β
>
>
>
> ⇔ \[1/(N-γ)\] ||𝐭 - **Φm**N||² = 1/β
>
>
>
> Tới đây nhớ lại 𝚽 là design matrix có các hàng chính là Φi(𝐱)ᵀ,...ΦM(𝐱). Nên **Φm**N là vector có các phần tử là dot product của mN với các vector hàng này.
>
>
>
> .. ⇔ 1/β = \[1/(N-γ)\] \[Σi (ti - 𝐦NᵀΦ(𝐱i))²\] 
>
>
>
> Và tương tự như α ta cũng phải giải tìm β theo lối iterative.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã tự mình triển khai chi tiết từng bước đạo hàm từ hàm mục tiêu đến công thức (3.94) và (3.95). Có một điểm chưa chặt chẽ nhỏ về việc phụ thuộc của m_N vào beta (triệt tiêu nhờ gradient bằng 0) cần lưu ý thêm.
>
> **🟡 Minor issues**
>
> **1.** *"với E(𝐦N) = (β/2) ||𝐭 - ΦmN||² + (α/2)(𝐦N)ᵀ𝐦N), chỉ có term đầu dính tới β"*
>
> Thực chất m_N cũng phụ thuộc vào beta (và alpha). Tuy nhiên, vì m_N là điểm cực tiểu của E(w) nên gradient theo m_N bằng 0 (∇ E(m_N) = 0), khiến đạo hàm theo m_N qua quy tắc chuỗi triệt tiêu. Nói 'chỉ có term đầu dính tới beta' là chưa chính xác về mặt giải tích nhiều biến dù kết quả đạo hàm riêng phần trực tiếp vô tình trùng khớp.
>
> **2.** *"Tới đây nhớ lại Φ là design matrix có các hàng chính là Φi(𝐱)ᵀ,...ΦM(𝐱)."*
>
> Ma trận thiết kế Φ có kích thước N x M, các hàng của nó ứng với N điểm dữ liệu ϕ(x_n)ᵀ (n chạy từ 1 đến N) chứ không phải chạy theo chiều feature M.
>
>
> **✓ Strengths**
> - Tự triển khai đầy đủ các bước biến đổi trung gian của Bishop thay vì chỉ chép lại công thức.
> - Chứng minh rất rõ ràng và mạch lạc việc dλ_i/dβ = λ_i/β thông qua bài toán tìm trị riêng của ma trận ΦᵀΦ.
> - Biến đổi đại số chính xác từ phương trình đạo hàm bằng 0 về dạng nghiệm ẩn (implicit solution) 1/β.
>
> **💡 Deeper notes**
> - Lý do đạo hàm dE(m_N)/dβ chỉ giữ lại phần đạo hàm riêng theo β mà không cần tính qua dm_N/dβ là hệ quả của Envelope Theorem (định lý bao hình): vì m_N làm dừng hàm năng lượng E(w).

**🔗 See also:** [Maximizing for α — eigenvalue decomposition setup](#node-nc5qxnz) · [Iterative re-estimation — convergence and Figure 3.16](./353_effective_number_of_parameters.md#node-00gilsq)

<br>


# 10.3 Hypothesis Testing

📊 **Progress:** `22` Notes | `26` Screenshots | `21` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**22 note · 3 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Section 10.3 — Asymptotic hypothesis testing** · Mục 10.3 — Kiểm định giả thuyết tiệm cận | |
| 1 | [Section 10.3 — motivation and active recall of hypothesis testing](#node-zkjc4fc)<br><sub>Mục 10.3 — động lực và gợi nhớ bài toán kiểm định giả thuyết</sub> |  |
| | **Section 10.3.1 — Asymptotic distribution of LRTs** · Mục 10.3.1 — Phân phối tiệm cận của LRT | |
| 2 | [Section 10.3.1 — definition of likelihood ratio test statistic](#node-br8m56p)<br><sub>Mục 10.3.1 — định nghĩa thống kê kiểm định tỉ số hợp lý</sub> |  |
| 3 | [Section 10.3.1 — review of level-α test and error probabilities](#node-frcfkif)<br><sub>Mục 10.3.1 — ôn lại kiểm định mức α và xác suất sai lầm</sub> |  |
| | **Theorem 10.3.1 — Asymptotic distribution of LRT** · Định lý 10.3.1 — Phân phối tiệm cận của LRT | |
| 4 | [Theorem 10.3.1 — statement and Taylor expansion proof](#node-d1so0li)<br><sub>Định lý 10.3.1 — phát biểu và chứng minh bằng khai triển Taylor</sub> |  |
| | **Example 10.3.2 — Poisson LRT** · Ví dụ 10.3.2 — LRT cho phân phối Poisson | |
| 5 | [Example 10.3.2 — derivation of rejection region](#node-zvfelb6)<br><sub>Ví dụ 10.3.2 — xác định miền bác bỏ</sub> |  |
| 6 | [Example 10.3.2 — simulation of test statistic distribution](#node-goitpzx)<br><sub>Ví dụ 10.3.2 — mô phỏng phân phối của thống kê kiểm định</sub> |  |
| | **Theorem 10.3.3 — General asymptotic distribution of LRT** · Định lý 10.3.3 — Phân phối tiệm cận tổng quát của LRT | |
| 7 | [Theorem 10.3.3 — statement and degrees of freedom](#node-pa8m0ub)<br><sub>Định lý 10.3.3 — phát biểu và bậc tự do</sub> |  |
| 8 | [Theorem 10.3.3 — practical application and intuition](#node-dtu02mz)<br><sub>Định lý 10.3.3 — Ý nghĩa thực tế và trực giác</sub> |  |
| | **Example 10.3.4 — Multinomial LRT** · Ví dụ 10.3.4 — LRT cho phân phối đa thức | |
| 9 | [Example 10.3.4 — likelihood function and test setup](#node-geri9d1)<br><sub>Ví dụ 10.3.4 — hàm hợp lý và thiết lập kiểm định</sub> |  |
| | **Section 10.3.2 — Other large-sample tests** · Mục 10.3.2 — Các kiểm định mẫu lớn khác | |
| 10 | [Section 10.3.2 — motivation and general idea](#node-22q15ch)<br><sub>Mục 10.3.2 — động lực và ý tưởng tổng quát</sub> |  |
| 11 | [Section 10.3.2 — role of asymptotic normality of MLE](#node-l86tt7u)<br><sub>Mục 10.3.2 — vai trò tính chuẩn tiệm cận của MLE</sub> |  |
| 12 | [Section 10.3.2 — construction of two-sided tests](#node-sh74ft0)<br><sub>Mục 10.3.2 — xây dựng kiểm định hai phía</sub> |  |
| 13 | [Section 10.3.2 — construction of one-sided tests](#node-viv57fg)<br><sub>Mục 10.3.2 — xây dựng kiểm định một phía</sub> |  |
| | **The Wald test** · Kiểm định Wald | |
| 14 | [Wald test — definition of the Wald test statistic](#node-2zkyopq)<br><sub>Kiểm định Wald — định nghĩa thống kê kiểm định Wald</sub> |  |
| | **Large-sample binomial tests** · Kiểm định mẫu lớn cho phân phối nhị thức | |
| 15 | [Binomial tests — one-sided Wald test for proportion](#node-8xsav7v)<br><sub>Kiểm định nhị thức — kiểm định Wald một phía cho tỉ lệ</sub> | [▶ Video 1](https://www.youtube.com/watch?v=UmyowzIGpGE)<br><sub>Large-Sample Binomial Tests — Statistical Inference - Casella</sub> |
| 16 | [Binomial tests — two-sided test and standard error choices](#node-c96epf4)<br><sub>Kiểm định nhị thức — kiểm định hai phía và lựa chọn sai số chuẩn</sub> |  |
| 17 | [Binomial tests — role of continuity correction](#node-ebeglx6)<br><sub>Kiểm định nhị thức — vai trò của hiệu chỉnh liên tục</sub> |  |
| | **The score test** · Kiểm định điểm (Score test) | |
| 18 | [Score test — definition and zero mean of score statistic](#node-wzyceag)<br><sub>Kiểm định Score — định nghĩa và kỳ vọng bằng không của hàm điểm</sub> | [▶ Video 2](https://www.youtube.com/watch?v=RBcsZYaHM-Q)<br><sub>Kỳ vọng của Score Statistic — Statistical Inference - Casella</sub> |
| 19 | [Score test — variance and asymptotic normality of score statistic](#node-xudioev)<br><sub>Kiểm định Score — phương sai và tính chuẩn tiệm cận của hàm điểm</sub> |  |
| 20 | [Score test — application to binomial proportion](#node-3qjyz3i)<br><sub>Kiểm định Score — áp dụng kiểm định điểm cho tham số nhị thức</sub> |  |
| | **Robust tests with M-estimators** · Kiểm định vững dựa trên M-ước lượng | |
| 21 | [Robust tests — background and motivation of M-estimators](#node-h69718k)<br><sub>Kiểm định vững — khái niệm và động lực của M-ước lượng</sub> | [▶ Video 3](https://www.youtube.com/watch?v=Z_OW_2fvLbE)<br><sub>Robust Tests with M-Estimators — Statistical Inference - Casella</sub> |
| 22 | [Robust tests — first-order expansion for asymptotic distribution](#node-sza0hhp)<br><sub>Kiểm định vững — khai triển bậc nhất cho phân phối tiệm cận</sub> |  |

---

<a id="node-zhfsuqo"></a>

<br>

<a id="node-zkjc4fc"></a>

## Section 10.3 — motivation and active recall of hypothesis testing
<sub>Mục 10.3 — động lực và gợi nhớ bài toán kiểm định giả thuyết</sub>

<p align="center"><kbd><img src="assets/ukpfs7zs7x.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này đại ý là ta sẽ bàn về bài toán hypothesis testing trong các trường hợp phức tạp.
>
>
>
> Cụ thể là khi các bài toán không có optimal test, ví dụ như không có UMP test.
>
>
>
> Đã học hypothesis testing từ chap 8, có lẽ nên active recall chút xíu:
>
>
>
> Đầu tiên, bài toán hypothesis testing cũng là bài toán inference (model parameter), giống như bài toán point estimator. Với point estimation, trong đó, cho sample X1,...Xn \~ f(x|θ) (và ta giả định f(x|θ) là một dạng, một loại nào đó, và đây gọi là cách tiếp cận parameteric model) và mục tiêu là đi tìm một estimator - theo định nghĩa, là một hàm của sample W(𝐗), để với observed value 𝐱 của 𝐗, W(𝐱) sẽ cho ta một point estimate của θ.
>
>
>
> Còn với hypothesis testing, nhiệm vụ cũng là đưa ra một hàm số của sample, nhưng thay vì tính ra point estimate của θ, hàm này sẽ đưa ra quyết định giữa một trong hai giả thuyết: θ nằm trong Θ0 (gọi là H0) hay θ nằm trong Θ0c (gọi là H1). Và để làm vậy, ta sẽ xây dựng một hypothesis testing, có bản chất là một hàm quyết định: nhận vào một possible value của sample, tính ra một hàm của sample (gọi là test statistic δ(𝐗)), và từ giá trị của nó, ta sẽ đưa ra output: kết luận θ thuộc Θ0 hay θ thuộc Θ0c (ví dụ như so δ(𝐱) với một ngưỡng nào đó)
>
>
>
> Và cũng đồng nghĩa, phép thử sẽ tạo ra một cái gọi rejection region R, chứa các input x khiến kết quả phép thử là reject H0 (tức kết luận cho rằng θ ∈ Θ0c): 
>
>
>
> R = {𝐱 ∈ **𝒳**: δ(𝐱) = reject H0}
>
>
>
> Và từ đó, cũng như ta có các cách tiếp cận để có point estimator W(𝐗) tối ưu, thì ở đây ta cũng sẽ đánh giá để tìm ra hypothesis testing tối ưu.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **90/100** · ✓ Move on
>
> Bạn đã tóm tắt chính xác ý chính và có tư duy liên hệ xuất sắc khi chủ động ôn lại các khái niệm nền tảng từ chương trước. Tuy nhiên, để đầy đủ hơn, bạn nên bổ sung hai phương pháp cụ thể được nhắc đến ở cuối bài là kiểm định tỷ số khả biến mẫu lớn và các kiểm định xấp xỉ mẫu lớn.

<br>

<a id="node-br8m56p"></a>

### Section 10.3.1 — definition of likelihood ratio test statistic
<sub>Mục 10.3.1 — định nghĩa thống kê kiểm định tỉ số hợp lý</sub>

<p align="center"><kbd><img src="assets/tjl268i007c.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên gs nói rằng đại ý là một trong nhưng method hữu ích nhất cho các mô hình phức tạp là likelihood ratio method, vì nó cho ta một định nghĩa tường minh của test statistic, cũng như rejection region có dạng tường minh.
>
>
>
> Dừng lại chút ôn lại cái này: Như note trước mình vừa recall lại, rằng trong bài toán hypothesis testing, nhiệm vụ là đi tìm, xây dựng một test statistic để dựa vào giá trị của nó để đưa ra kết luận về θ thuộc Θ0 (H0) hay Θ0c (H1). Vậy thì một cách đó là dùng test statistic sau: likelihood ratio test (LRT) kí hiệu λ(𝐱), có công thức là:
>
>
>
> λ(𝐱) = sup\_{θ∈Θ0}  {L(𝐱|θ)} / sup\_{θ∈Θ} {L(𝐱|θ)}, có ý nghĩa là:
>
>
>
> với observed data 𝐗 = 𝐱, thì tỉ số giữa độ hợp lí lớn nhất của θ tìm được trong tập Θ0 so với độ hợp lí lớn nhất của θ tìm được trong toàn không gian parameter space Θ là bao nhiêu.
>
>
>
> Và với LRT thì decision rule là: So với một threshold c nào đó, để nếu λ(𝐱) ≤ c thì kết luận reject H0, và ngược lại. Và điều này mang ý nghĩa là "nếu tìm trong Θ0 mà kết quả chỉ có độ hợp lí quá nhỏ so với kết quả khi tìm trong toàn parameter space Θ, thì ta kết luận θ không nằm trong Θ0".
>
> Đương nhiên để hoàn thành một hypothesis test, ta vẫn phải chọn giá trị của c, nhưng cách thức là như vậy.
>
>
>
> Như vậy, với LRT, rejection region là: R = {𝐱 ∈ 𝒳: λ(𝐱) ≤ c}.
>
>
>
> Dễ thấy cái mẫu số chính là là giá trị của likelihood tại MLE θ^, vì theo định nghĩa của MLE, θ^ chính là argmax\_Θ L(θ|𝐱).
>
>
>
> Và theo gs Casella, dù cho việc tính hai cái đỉnh của hàm likelihood khi xét θ trong Θ0 hay Θ có thể không tính được theo lối analytic (ví dụ như dùng giải tích để có closed form formula để tính) thì ta vẫn có thể tính theo lối numerically (ám chỉ các thuật toán tối ưu). Do đó dù không có công thức tính tử số và mẫu số ta vẫn có thể tính giá trị của λ(𝐱) dựa trên thuật toán.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú cực kỳ chi tiết và chính xác, thể hiện sự hiểu biết sâu sắc về mặt toán học cũng như ý nghĩa thực tiễn của phương pháp LRT. Bạn chỉ cần lưu ý một chút về ký hiệu truyền thống của hàm likelihood là L(\theta|\mathbf{x}) thay vì viết ngược lại, nhưng tổng thể bài viết là xuất sắc.
> ### Điểm mạnh
> - **Hiểu rõ bản chất trực quan:** Bạn đã giải thích rất hay và chính xác ý nghĩa của tỷ số $\lambda(\mathbf{x})$: đó là sự so sánh giữa độ hợp lý tối đa trong tập giả thuyết không $H_0$ (phạm vi hẹp) so với toàn bộ không gian tham số $\Theta$ (phạm vi rộng).
> - **Liên hệ kiến thức tốt:** Việc bạn tự nhận ra mẫu số chính là giá trị của hàm khả hợp tại điểm MLE $\hat{\theta}$ cho thấy nền tảng kiến thức thống kê của bạn rất vững chắc.
> - **Hiểu đúng về tính toán số học (numerical computation):** Bạn đã giải thích chính xác ý kiến của tác giả về việc sử dụng các thuật toán tối ưu để tính toán giá trị của $\lambda(\mathbf{x})$ ngay cả khi không có công thức dạng closed-form giải tích.
>
> ### Điểm cần cải thiện
> - **Nhầm lẫn ký hiệu tập hợp:** Ở đoạn cuối, bạn viết "*khi xét $\theta$ trong $\Theta_0^c$ hay $\Theta$*". Thực chất, hai tập hợp được lấy cực trị (supremum) là $\Theta_0$ (ở tử số) và $\Theta$ (ở mẫu số) như công thức định nghĩa, chứ không phải tập đối thuyết $\Theta_0^c$.
> - **Kí hiệu hàm khả hợp (Likelihood function):** Trong công thức viết lại, bạn dùng $L(\mathbf{x}|\theta)$. Trong sách của Casella & Berger, ký hiệu chuẩn là $L(\theta|\mathbf{x})$ để nhấn mạnh rằng sau khi có dữ liệu $\mathbf{x}$, hàm khả hợp là một hàm theo biến tham số $\theta$.
>
> ### Gợi ý học tập
> - Hãy cẩn thận hơn khi viết các ký hiệu tập hợp trong phần diễn giải để tránh những nhầm lẫn nhỏ giữa $\Theta_0$ và $\Theta_0^c$.
> - Bạn có thể tìm hiểu thêm về định lý Wilks (Wilks' Theorem) để thấy được phân phối tiệm cận của $-2\log\lambda(\mathbf{X})$ sẽ quy về phân phối Chi-bình phương như thế nào khi cỡ mẫu lớn, đây là bước tiếp theo rất quan trọng của phần học này.
>
> **⭐ Bonus points**
> - Học viên tự liên hệ chính xác mẫu số của công thức LRT với giá trị của hàm khả hợp tại ước lượng hợp lệ cực đại (MLE).

<br>

<a id="node-frcfkif"></a>

#### Section 10.3.1 — review of level-α test and error probabilities
<sub>Mục 10.3.1 — ôn lại kiểm định mức α và xác suất sai lầm</sub>

<p align="center"><kbd><img src="assets/oj3bpuwdtl9.png" width="80%"></kbd></p>

> [!NOTE]
> Và ở đây nhắc lại về khái niệm level-α test, cũng là dịp để active recall chút xíu:
>
>
>
> Như đã nói, cũng như với point estimator, ta sẽ có cách (tiêu chí) để evaluate chúng, thì với hypothesis test cũng vậy.
>
>
>
> Thế thì đối với test, nó có thể có hai loại error: Kết luận H0 khi θ ∈ Θ0c hoặc ngược lại kết luận H1 khi θ ∈ Θ0, gọi là Type I và Type II error.
>
>
>
> Như vậy, với LRT, event Type I error xảy ra khi λ(𝐗) ≤ c khi θ ∈ Θ0, và xác suất mắc Type I error là: P(λ(𝐗) ≤ c) khi θ ∈ Θ0. Tương tự event Type II error xảy ra khi λ(𝐱) &gt; c khi θ thuộc Θ0c.
>
>
>
> Và từ đó ta có định nghĩa của level α test: Đó là phép thử mà xác suất mắc Type error I không vượt quá α: sup\_θ∈Θ0 P(λ(𝐗) ≤ c) ≤ α.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt và chính xác khi giải thích rõ mối liên hệ giữa sai lầm Loại I (Type I error) và định nghĩa của level-α test từ hình ảnh. Điểm cần lưu ý nhỏ là ở câu cuối bạn nên viết rõ là 'sai lầm Loại I' thay vì ghi chung chung là 'Type error' để tránh nhầm lẫn.

<br>

<a id="node-d1so0li"></a>

##### Theorem 10.3.1 — statement and Taylor expansion proof
<sub>Định lý 10.3.1 — phát biểu và chứng minh bằng khai triển Taylor</sub>

<p align="center"><kbd><img src="assets/wgkr53q5a7q.png" width="80%"></kbd></p>

> [!NOTE]
> Định lí 10.3.1, xét một bài toán testing giữa H0: θ = θ0 vs H1: θ ≠ θ0, cho X1,....Xn iid \~f(x|θ), với θ^ là MLE của θ, và f(x|θ) thỏa regularity condition. Khi đó, theorem nói rằng:
>
>
>
> Under H0 (tức là nếu θ = θ0), thì -2log λ(𝐗) → (d) χ²\_1
>
>
>
> Chứng minh như sau:
>
>
>
> Đầu tiên, khai triển Taylor quanh θ^ đối với hàm log likelihood l(θ|𝐱) = log L(θ|𝐱):
>
>
>
> l(θ|𝐱) = l(θ^|𝐱) + l'(θ^|𝐱)(θ-θ^) + (1/2)l''(θ^|𝐱)(θ-θ^)² + ....
>
>
>
> = l(θ^|𝐱) + 0 × (θ-θ^) + (1/2)l''(θ^|𝐱)(θ-θ^)² + ....
>
>
>
> = l(θ^|𝐱) + (1/2)l''(θ^|𝐱)(θ-θ^)² + ....
>
>
>
> Thay θ = θ0:
>
>
>
> l(θ0|𝐱) = l(θ^|𝐱) + (1/2)l''(θ^|𝐱)(θ0-θ^)² + ....
>
>
>
> ⇒ l(θ0|𝐱) ≈ l(θ^|𝐱) + (1/2)l''(θ^|𝐱)(θ0-θ^)²
>
>
>
> Tiếp, xét cái -2 log λ(𝐱). Như đã ôn lại, λ(𝐱) = sup\_Θ0 L(θ|𝐱) / sup\_Θ L(θ|𝐱),
>
>
>
> và θ^ là MLE của θ nên mẫu số chính là L(θ^|𝐱) nên ta có:
>
>
>
> và gọi θ^0 là restricted MLE, tức là argmax\_Θ0 L(θ|𝐱), và vì ở đây Θ0 = {θ0}, nên θ^0 = θ0
>
>
>
> ⇒ -2 log λ(𝐱) = -2 log \[L(θ0|𝐱) / L(θ^|𝐱)
>
>
>
> = -2 (log L(θ0|𝐱) - log L(θ^|𝐱))
>
>
>
> = -2 (l(θ0|𝐱) - l(θ^|𝐱))
>
>
>
> Thay l(θ0|𝐱) ≈ l(θ^|𝐱) + (1/2)l''(θ^|𝐱)(θ0-θ^)² vào:
>
>
>
> ..= -2 (l(θ^|𝐱) + (1/2)l''(θ^|𝐱)(θ0-θ^)² - l(θ^|𝐱))
>
>
>
> = - l''(θ^|𝐱)(θ0-θ^)²
>
>
>
> Vậy ta có -2 log λ(𝐱) ≈ - l''(θ^|𝐱)(θ0-θ^)² = (θ0-θ^)² \[-l''(θ^|𝐱)\]
>
>
>
> (chỗ này trong sách ghi là chia cho l''(θ^|𝐱) mình cho là bị in lỗi thiếu ^(-1), tức mẫu số đúng phải là l''(θ^|𝐱)\]^(-1))
>
>
>
> Vậy -2 log λ(𝐗) ≈ (θ0-θ^)² \[- l''(θ^|𝐗)\]
>
>
>
> ---
>
>
>
> Xét - l''(θ^|𝐗):
>
>
>
> \- l''(θ^|𝐗) = \[-∂²/∂θ² log L(θ|𝐗)\] | θ=θ^
>
>
>
> Xét -∂²/∂θ² log L(θ|𝐗)
>
>
>
> = -∂²/∂θ² log f(𝐗|θ)
>
>
>
> = - ∂²/∂θ² log Πi f(Xi|θ)
>
>
>
> = - ∂²/∂θ² (Σi log f(Xi|θ))
>
>
>
> = - Σi \[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> Nếu xét random variable -∂²/∂θ² log f(X|θ) thì -∂²/∂θ² log f(Xi|θ) với i=1,2....n sẽ làm một random sample iid size n
>
>
>
> và sample mean sẽ là:
>
>
>
> \-Σi \[∂²/∂θ² log f(Xi|θ)\] / n
>
>
>
> (= -\[∂²/∂θ² log L(θ|𝐗)\]/n = -l''(θ^|𝐗)/n)
>
>
>
> Theo luật số lớn nó sẽ hội tụ xác suất về true mean, tức:
>
>
>
> \-Σi \[∂²/∂θ² log f(Xi|θ)\] / n → (p) E\_θ{-∂²/∂θ² log f(X1|θ)}
>
>
>
> Và E\_θ{-∂²/∂θ² log f(X1|θ)} theo bổ đề 7.3.11 (xem link) sẽ bằng E\_θ\[∂/∂θ log f(X1|θ)\]²
>
>
>
> và cái này chính là I1(θ), tức information number của sample size 1
>
>
>
> Vậy -l''(θ|𝐗)/n → (p) I1(θ)
>
>
>
> và vì θ^ → θ
>
>
>
> nên -l''(θ^|𝐗)/n = -l''(θ|𝐗)/n | θ=θ^ → (p) I1(θ)
>
>
>
> viết lại -l''(θ^|𝐗)/n → (p) I1(θ)
>
>
>
> ---
>
>
>
> Đến đây, xét MLE θ^ theo định lý (...) là estimator hiệu quả tiệm cận, nên Avar(θ^) = 1/I1(θ), cũng là:
>
>
>
> √n(θ^ - θ) → (d) n(0, 1/I1(θ))
>
>
>
> ⇔ √I1(θ) √n(θ^ - θ) → (d) √I1(θ) n(0, 1/I1(θ)) = n(0, 1)
>
>
>
> ⇒ \[√I1(θ) √n(θ^ - θ)\]² → (d) χ²\_1
>
>
>
> ⇔ I1(θ) n (θ^ - θ)² → (d) χ²\_1
>
>
>
> ⇔ n (θ^ - θ)² → (d) χ²\_1 / I1(θ)
>
>
>
> ---
>
>
>
>  Vậy -2 log λ(𝐗) ≈ (θ0-θ^)² \[- l''(θ^|𝐗)\]
>
> = n(θ0-θ^)² \[- l''(θ^|𝐗) / n\]
>
>
>
> i) n (θ^ - θ)² → (d) χ²\_1 / I1(θ)
>
>
>
> ii) -l''(θ^|𝐗) / n → (p) I1(θ)
>
>
>
> Theo Slusky theorem (nói nếu Xn → (d) X, Yn → (p) Y thì XnYn → (d) XY
>
>
>
> ⇒ (θ0-θ^)² \[- l''(θ^|𝐗)\] → (d) I1(θ) × χ²\_1 / I1(θ)
>
>
>
> ⇔ (θ0-θ^)² \[- l''(θ^|𝐗)\] → (d) χ²\_1
>
>
>
> ⇔ -2 log λ(𝐗)  → (d) χ²\_1

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Bài viết rất xuất sắc, trình bày cực kỳ chi tiết và chính xác từng bước chứng minh toán học của định lý, đặc biệt là việc phát hiện ra lỗi in ấn ở mẫu số trong sách giáo khoa và giải thích tường tận cách áp dụng Định lý Slutsky.

**🔗 See also:** [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](./73_methods_of_evaluating_estimators.md#node-sttybm4) · [Variance of MLEs — delta method variance approximation](./101_point_estimation.md#node-2mwxabg) · [Theorem 10.1.12 — statement and asymptotic normality](./101_point_estimation.md#node-n1mqtrr) · [LRT intervals — construction by inverting the likelihood ratio test](./104_interval_estimation.md#node-025zirs)

<br>

<a id="node-zvfelb6"></a>

###### Example 10.3.2 — derivation of rejection region
<sub>Ví dụ 10.3.2 — xác định miền bác bỏ</sub>

<p align="center"><kbd><img src="assets/4l3usqy1ydq.png" width="80%"></kbd></p>

> [!NOTE]
> Áp dụng theorem 10.3.1, -2 log λ(𝐱) sẽ hội tụ về một χ²\_1.
>
>
>
> Nên để ta có một leve α test, tức là test có P(Type I error) ≤ α
>
>
>
> ⇔ P(reject H0) ≤ α khi θ ∈ Θ0
>
>
>
> ⇔ P(λ(𝐗) ≤ c) ≤ α khi θ ∈ Θ0
>
>
>
> ⇔ P(log λ(𝐗) ≤ log c) ≤ α khi θ ∈ Θ0
>
>
>
> ⇔ P(-2log λ(𝐗) ≥ - 2log c) ≤ α khi θ ∈ Θ0
>
>
>
> Và với việc khi n rất lớn thì -log λ(𝐗) trở thành χ²\_1
>
>
>
> Ta có ⇔ P(χ²\_1 ≥ - 2log c) ≤ α khi θ ∈ Θ0
>
>
>
> Từ đó ta có thể tìm ra c1 (=-2log c) khiến thỏa P(χ²\_1 ≥ c1) ≤ α. Và đó chính là χ²\_1,α
>
>
>
> Như vậy level alpha sẽ test rule là reject H0 khi observed value 𝐱 thỏa: -2log λ(𝐱) ≥ χ²\_1,α

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú của bạn rất xuất sắc, trình bày logic chặt chẽ để chứng minh miền bác bỏ của kiểm định tỷ số khả trị (LRT) dựa trên định lý Wilks. Tuy nhiên, có một lỗi gõ nhỏ ở dòng gần cuối khi ghi thiếu số 2: '-log λ(X)' cần sửa thành '-2log λ(X)'.

<br>

<a id="node-goitpzx"></a>

###### Example 10.3.2 — simulation of test statistic distribution
<sub>Ví dụ 10.3.2 — mô phỏng phân phối của thống kê kiểm định</sub>

<p align="center"><kbd><img src="assets/7ccqr1glt2f.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, ở đây gs sẽ minh họa như sau:
>
>
>
> Như ta vừa đã hiểu, rằng test rule là reject H0 khi observed value 𝐱 thỏa: -2log λ(𝐱) ≥ χ²\_1,α, có nghĩa là, chỉ việc tính -2 log λ(𝐱) và so nó với giá trị χ²\_1,α (ví dụ với α = 0.05 thì tra bảng xem con số χ²\_1,0.05 là bao nhiêu. Còn -2 log λ(𝐱) thì trong bài toán đang xét ta đã có công thức.
>
>
>
> Như vậy, ở đây gs cho sampling 10.000 bộ sample size 25 từ f(x|λ0=5), và tính -2 log λ(𝐱) từ 10.000 sample này, vẽ vẽ được histogram trong hình.
>
>
>
> Ta hiểu histogram được vẽ như sau: trục ngang chia thành những ô nhỏ bề rộng Δ. Với mỗi sample 𝐱 (tổng cộng có 10.000 sample), là một bộ 25 con số (x1,...xn), ta sẽ tính -2 log λ(𝐱) và xem giá trị của nó rơi vào ô nào thì cho chiều cao cột của ô đó trong histogram tăng lên một đơn vị, và sau cùng thì ta chia cho 10000Δ. Vậy chiều cao của các cột so với nhau của histogram tại một ô sẽ là tỉ lệ số lượng sample 𝐱 có -2 log λ(𝐱) rơi vào ô đó.
>
>
>
> (Ví dụ có 3 cột với chiều cao h1 = 1000/10000Δ, h2 = 7000/10000Δ, h3 = 2000/10000Δ) Tổng diện tích các cột = 1: h1 Δ + h2 Δ + h3 Δ = 1)
>
>
>
> Lúc này có thể coi như một pmf. Và tăng số lượng 10000 lên vô cùng, thì chiều cao tại đó sẽ trở thành:
>
>
>
> lim N → ∞ \[số điểm giá trị (của random variable Y = -2 log λ(𝐗) rơi vào vùng có bề rộng Δ quanh mốc a\] / NΔ
>
>
>
> Và đây chính là định nghĩa theo trường phái cổ điển (Frequentist) của xác suất Y rơi vào vùng Δ quanh (mốc a nào đó): P(a ≤ Y ≤ a + Δ)
>
>
>
> Và khi cho Δ → 0, thì ta có: lim Δ → 0 P(a ≤ Y ≤ a + Δ) / Δ,
>
>
>
> và đây chính là định nghĩa của probability density pdf: f(a).
>
>
>
> Do đó ta có thể hiểu rằng histogram này là phiên bản chưa tiến hóa của pdf -log λ(𝐗), khi số lượng sample là 10.000. Nếu cho con số 10.000 tăng lên vô hạn và cho bề rộng ô nhỏ lại về 0 thì histogram sẽ ngày càng mượt, trở thành đường cong pdf.
>
>
>
> Tiếp theo người ta lại vẽ pdf của χ²\_1 là đường cong màu đen.
>
>
>
> Kết quả thể hiện qua hình vẽ 10.3.1 cho thấy nó rất match với histogram dù đây chỉ là phiên bản chưa tiến hóa, nhưng các histogram thể hiện khá sát với pdf của χ²\_1. Và cũng thể hiện qua con số trong cái bảng bên dưới khi ta so các phân vị.
>
>
>
> Hiểu cái bảng đó như sau:
>
>
>
> Ví dụ percentile 0.8, theo định nghiã ví dụ percentile 0.80 thì có nghĩa là: Ta lấy cái order statistic mà 80% các sample còn lại đều nhỏ hơn (hoặc bằng). Và khi tính cho bảng này, ta sẽ coi như có sample với size 10.000: X1,...X10.000, rồi xếp từ nhỏ đến lớn thành bộ order statistic X\_{1}, ...X\_{10.000} và lấy ra cái order statistic mà 80% đều nhỏ hơn (hoặc bằng). Giá trị của order statsitic này chính là 1.630.
>
>
>
> Soi chiếu nó trên cái histogram, thì đây sẽ là cái mốc trên trục ngang mà tại đó: diện tích của caí histogram (tổng diện tích bằng 1) sẽ bị chia làm 2 phần với phần bên trái chiếm 80%. Vì sao? Vì như đã nói cách vẽ cái histogram này: chiều cao mỗi ô là là tỉ lệ của số sample trong 10.000 sample có giá trị -2log λ(𝐱) rơi vào ô đó, chia cho 10.000. Vậy nếu giả sử ta có cái mốc a nào đó, thì tổng chiều cao các cột bên trái nó sẽ chính là tỉ lệ của số sample trong 10.000 sample có giá trị -2log λ(x) nhỏ hơn mốc a đó. Và để a đạt 80%. ta sẽ kéo nó về bên phải cho đến khi thỏa. Và dễ thấy là nó sẽ nằm trúng ngay cái order statistic X\_{8000} vì đây là nó sẽ hơn hoặc bằng 8000 thằng trong 10000 (lớn hơn 7999 thằng và kể cả nó là 8000).
>
>
>
> Vậy ta hiểu vì sao cái X\_{8000}, có giá trị 1.630, chính là cái mốc mà chia histogram thành hai phần tỉ lệ (theo diện tích, hay theo tổng hiểu cao đều được, vì các phần có bề rộng như nhau, nên ví dụ bên trái có 2 cột cao h1, h2 bên phải có 3 cột h3,4. thì tỉ lệ diện tích là (Δ h1 + Δ h2) / (Δ h3 + Δ h4) cũng chính là (h1 + h2) / (h3 + h4).
>
>
>
> Và khi ta làm vậy với pdf của χ²\_1: Lấy mốc chia diện tích của pdf thành hai phần tỉ lệ 80:20, nó ra con số 1.642. Rất gần với 1.63.
>
>
>
> Tương tự cho các mốc khác. Minh họa về mặt số liệu cho hình ảnh đường cong pdf của χ²\_1 match với đồ thị histogram.
>
>
>
> Điều này minh họa cho ý mà theorem vừa rồi đã tuyên bố, khi n tăng lên vô cùng thì -2 log λ(𝐗) sẽ hội tụ phân phối về χ²\_1.
>
>
>
> Và thật ra cần hiểu thế này: Việc phiên bản chưa tiến hóa đã có thể match khá tốt đường pdf của χ²\_1 có ý nghĩa như sau:
>
>
>
> Có nghĩa là, từ nay về sau, cứ việc lôi χ²\_1 ra mà tính, tức là, cứ dùng bảng tra các mốc phân vị của χ²\_1 để dùng, hay nói cách khác, cứ coi -2 log λ(𝐗) như biến χ²\_1.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú giải thích rất xuất sắc, chính xác và trực quan cả về lý thuyết thống kê (định lý Wilks) lẫn cách dựng histogram thực nghiệm. Một điểm lưu ý nhỏ là định nghĩa phân vị nên diễn đạt chặt chẽ hơn một chút (80% số quan sát nhỏ hơn hoặc bằng giá trị đó), nhưng tổng thể tài liệu cực kỳ chất lượng.

**🔗 See also:** [Sample statistics — sample percentile formula](./54_order_statistic.md#node-87bnmo9) · [Continuous random variables — proof that P(X = x) = 0](./16_pdf_pmf.md#node-29g5dq1)

<br>

<a id="node-pa8m0ub"></a>

###### Theorem 10.3.3 — statement and degrees of freedom
<sub>Định lý 10.3.3 — phát biểu và bậc tự do</sub>

<p align="center"><kbd><img src="assets/ap3adni0r8c.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bo0yzy52oq.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, từ cái theorem vừa rồi, khi đại ý nói rằng khi n lớn lên vô cùng thì - 2 log λ(𝐗) sẽ trở thành một χ²\_1, do đó, theorem này mới đem áp dụng điều này vào bài toán hypothesis testing, cụ thể là như sau:
>
>
>
> Như bối cảnh bữa giờ là, ta quan tâm đến bài toán hypothesis testing: H0: θ ∈ Θ0 vs H1: θ ∉ Θ0, và một loại test khá hữu ích là Likelihood Ratio Test (LRT), với test rule là λ(𝐱) ≤ c. Và λ(𝐱) ≤ c ⇔ -2 log λ(𝐱) ≥ -2 log(c)
>
>
>
> Và để có một level α test, thì c phải là mốc nào đó khiến khi θ ∈ Θ0 thì P(reject H0) = P(𝐗 ∈ Rejection region) = P(-2 log λ(𝐗) ≥ -2 log(c)) ≤ α.
>
>
>
> Đặt c\* = -2 log(c), bài toán trở thành: tìm c\* để P(-2 log λ(𝐗) ≥ c\*) ≤ α.
>
>
>
> Khi đó tính c từ c\*, thì ta sẽ có một level α LRT test: Reject H0 khi λ(𝐗) ≤ c,
>
>
>
> hay cứ để theo c\* cũng được: Reject H0 khi -2 log λ(𝐱) ≥ c\*
>
>
>
> Vấn đề là để tìm c\* thỏa P(-2 log λ(𝐗) ≥ c\*) ≤ α rất khó.
>
>
>
> Vì, khi xét sự thật rằng đây là xác suất liên của một event liên quan đến statistic -2 log λ(𝐗), và ta không biết distribution của nó. Ví dụ như nếu biết nó là Z \~ normal(0, 1) chẳng hạn, thì bài toán trở thành tìm c\* để P(Z ≥ c\*) ≤ α, ta chỉ việc tìm mốc phần diện tích pdf bên phải bằng α là xong, và ta có thể tra bảng để có mốc này, và nó chính là cái được kí hiệu bởi Z\_α.
>
>
>
> Nhưng sự thật thì ta không biết distribution của Y = -2 log λ(𝐗) là gì.
>
>
>
> Tuy nhiên, một theorem đã chứng minh rằng Y = -2 log λ(𝐗) là một random variable hội tụ phân phối về χ²\_1.
>
>
>
> Từ đó ta có thể xấp xỉ việc tìm c\* thỏa P(-2 log λ(𝐗) ≥ c\*) ≤ α bằng bài toán:
>
>
>
> tìm c\* để P(χ²\_1 ≥ c\*) ≤ α, và như vậy, có thể tra bản để có mốc c\*, tương tự như Z\_α, thì ở đây chính là χ²\_1\_α.
>
>
>
> ---
>
>
>
> Tuy nhiên theorem này nói rằng, ta không cần dùng χ²\_1, tứcχ²\_ν với ν = 1, thay vào đó, ông nói ta có thể dùng ν theo định nghĩa trong theorem 10.3.3 mà mình sẽ nói sau (ở đây hiểu bức tranh toàn cảnh trước) Nhưng dù gì đi nữa, cơ bản chỉ là, dựa vào bảng tra của χ²\_ν, ta tra ra mốc χ²\_ν,α. Và đó chính là c\*
>
>
>
> Từ đó, ta có level α LRT test rule là: Reject H0 khi -2 log λ(𝐗) ≥ χ²\_ν,α
>
>
>
> Và theorem này cũng nói rằng, khi n tăng lên, thì cái test này, không chỉ là level α test, mà nó thậm chí dần trở thành size α test, tức là xác suất mắc Type I error không chỉ ≤ α mà sẽ trở nên gần bằng α. Và gs Casella gọi là **Asymptotic size α test**.
>
>
>
> ---
>
>
>
> Recall chút về size α vs level α test. 
>
>
>
> Với level α test, với định nghĩa là test có xác suất mắc Type I error không lớn hơn α: Tức là sup\_θ∈Θ0 P(reject H0) ≤ α
>
>
>
> còn size α test, là test có sup\_θ∈Θ0 P(reject H0) = α
>
>
>
> Vậy thì gs lưu ý rằng, cái định nghĩa **asymptotic size α test** chỉ có nghĩa là: khi n → ∞ thì P(reject H0) → α với mỗi θ ∈ Θ, nhưng có thể chưa chắc (hay đôi khi thì không thỏa) n → ∞ thì sup\_θ∈Θ0 P(reject H0) = α (cái này hơi khó hiểu), nhưng đại ý gs nói là thực tế thì ta có thể coi như khi n → ∞ thì ta sẽ có size α test.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất của kiểm định tỉ số hợp lý tiệm cận (Asymptotic LRT), lý do cần xấp xỉ phân phối khi mẫu lớn và mốc phân vị cắt bỏ. Chỉ có một chút hiểu nhầm nhỏ ở câu cuối về việc hội tụ điểm (pointwise) so với hội tụ đều (uniform/supremum) của kiểm định kích thước tiệm cận.
>
> **🟡 Minor issues**
>
> **1.** *"nhưng đại ý gs nói là thực tế thì ta có thể coi như khi n → ∞ thì ta sẽ có size α test."*
>
> Câu trong sách 'This is usually the case for asymptotic size α tests' bổ nghĩa cho câu trước đó (tức là: thông thường các kiểm định kích thước tiệm cận chỉ đảm bảo hội tụ điểm lim P_θ = α với từng θ ∈ Θ₀, chứ không bảo đảm hội tụ của sup). Tác giả không có ý nói rằng thực tế ta có thể coi như sup hội tụ về α.
>
> **2.** *"với mỗi θ ∈ Θ"*
>
> Viết nhầm không gian tham số: phải là mỗi θ ∈ Θ₀ (thuộc không gian giả thuyết H₀), vì đây là xác suất mắc sai lầm loại I.
>
>
> **✓ Strengths**
> - Giải thích rất trực quan và mạch lạc chuỗi biến đổi từ λ(X) ≤ c sang -2 log λ(X) ≥ c* và sự tương đương của miền bác bỏ.
> - Hiểu đúng lý do cốt lõi phải dùng định lý tiệm cận: do phân phối chính xác của thống kê kiểm định dưới mẫu hữu hạn thường không khả thi để giải tích trực tiếp.
> - Nhận diện chính xác mốc tới hạn χ²_{ν, α} thay vì chỉ giới hạn ở 1 bậc tự do.
>
> **💡 Deeper notes**
> - Sự khác biệt giữa lim_{n→∞} P_θ(reject) = α và lim_{n→∞} sup_θ P_θ(reject) = α chính là sự khác biệt giữa hội tụ từng điểm (pointwise) và hội tụ đều (uniform). Định lý Wilks thông thường chỉ bảo đảm hội tụ từng điểm cho mỗi θ cố định trong phần trong của Θ₀.

<br>

<a id="node-dtu02mz"></a>

###### Theorem 10.3.3 — practical application and intuition
<sub>Định lý 10.3.3 — Ý nghĩa thực tế và trực giác</sub>

<p align="center"><kbd><img src="assets/53z1x6iz3t.png" width="80%"></kbd></p>

> [!NOTE]
> Active recall: Trước khi vài ví dụ, đã vài ngày trôi qua nên mình thấy cần gợi nhớ chủ động chút xíu về những gì bữa giờ đang học.
>
>
>
> Nói chung là, nhìn lại, mình đang hiểu gs Casella đang chỉ cho ta cách để áp dụng likelihood ratio test trong thực tế.
>
>
>
> Nói vậy là sao, vì sao lại là "trong thực tế", câu hỏi này có phải gợi ý là vì trong lí thuyết nó sẽ khác hay sao?
>
>
>
> Câu trả lời đúng là vậy, và để hiểu vì sao, ta sẽ nói về bài toán hypothesis testing, và sau đó là likelihood ratio test.
>
>
>
> Trong bài toán hypothesis testing, dựa trên một observed value của sample 𝐗 = 𝐱, f(x|θ) ta muốn đưa ra inference: θ thuộc Θ0 hay Θ0c, chính là một trong hai hypothesis: H0: θ ∈ Θ vs H1 ∈ Θ0c. Và để làm điều này, chính là ta sẽ xây dựng một phép thử (hypothesis test), về bản chất, là một decision function, nhận vào giá trị của sample 𝐗, và đưa ra kết luận là H0 hoặc H1. Và "trong cái ruột của function này", ta sẽ tính ra một hàm số nào đó, rồi có thể là so sánh giá trị của nó với một ngưỡng (threshold) nào đó để kết luận. Thì cái hàm số của sample đó, chính là một statistic, gọi là test statistic.
>
>
>
> Và với một test, nó sẽ chia không gian 𝒳 thành hai miền: những 𝐱 khiến test kết luận reject H0 và đám còn lại, từ đó ta có khái niệm rejection region: R = {𝐱 ∈ 𝒳: test statistic (𝐱) khiến reject H0}
>
>
>
> Vậy thì cũng như trong bài toán inference point estimation, trong vô vàn các hàm số có thể dùng để estimate cho θ, thì maximum likelihood estimator là một estimator tốt. Thì ở đây, likelihood ratio test (LRT) là một loại test tốt. Và cái test này có rule có dạng là:
>
>
>
> Reject H0 khi λ(𝐱) ≤ c, với c là threshold nào đó nằm trong khoảng từ 0 tới 1.
>
>
>
> với λ(𝐱) = sup\_Θ0 L(θ|𝐱) / sup\_Θ L(θ|𝐱) = L(θ^0|𝐱) / L(θ^|𝐱) (θ^ chính là MLE, còn θ^0 là restricted MLE, tạm hiểu là thằng MLE nửa mùa, khi chỉ tìm kiếm trong phạm vi giới hạn là Θ0)
>
>
>
> Đương nhiên, đây chỉ là một nửa của một test hoàn chỉnh, vì để có test hoàn chỉnh phải định ra giá trị của threshold nữa.
>
>
>
> Thế thì, để có c, ta sẽ dựa theo tiêu chí đánh giá một test: Xác suất mắc Type I và Type II error. Và cụ thể ta sẽ tập trung vào Type I error, là loại error khi test reject H0 trong khi θ thực sự thuộc Θ0. Do đó, xác suất một LRT mắc Type I error là:
>
>
>
> P(observed value của 𝐗 khiến khi đưa vào test, nó reject H0) = P(λ(𝐗) ≤ c). Và cái này chỉ dựa trên điều kiện là θ ∈ Θ0 (vì nếu θ ∈ Θ0c) thì event "Test reject H0" không phải là event "Type I error".
>
>
>
> Một điểm hết sức chú ý, cái event trên, hay tính không chắc chắn của nó, là đến từ tính không chắc của giá trị 𝐗. Nói đơn giản, đây là một event, mà tính không chắc chắn (để từ đó ta mới nói chuyện xác suất của event) là gắn với một hàm số của random variable (vector) 𝐗. Chứ đây là cách tiếp cận của trường phái Frequentist, nơi ta coi θ của population distribution là cố định, nhưng chưa biết (fixed & unknown). Do đó, sẽ là sai nếu ta nghĩ xác suất mắc Type I error theo kiểu P(θ ∈ Θ0 và test reject H0) theo cách hiểu đây là joint event: θ ∈ Θ0 và Test reject H0. Thay vào đó, cách hiểu đúng đó là, ta có một random variable λ(𝐗) là hàm số của random sample 𝐗, và sự kiện mà λ(𝐗) ≤ c chính là một Type I error nếu như θ thực sự thuộc Θ0. Cũng chính vì vậy, xác suất của event này, vì phụ thuộc vào distribution của 𝐗, nên cũng phụ thuộc θ. Thành ra người ta ghi là: P\_θ(λ(𝐗) ≤ c)
>
>
>
> Thế thì, để đặt ra tiêu chí cho test, ta có khái niệm level α và size α test: là test có xác suất mắc Type I error không vượt quá α hoặc bằng đúng α. Và ví dụ như ta muốn có một level 0.05 test, tức là ta muốn có phép thử mà dù θ thật sự bằng bao nhiêu, thì xác suất mắc Type I error của nó cũng không qúa 0.05.
>
>
>
> Và bài toán đặt ra là. chọn c thế nào để ta có một level α likelihood ratio test: Tức là test có:
>
>
>
> sup\_θ∈Θ0 P\_θ(λ(𝐗) ≤ c) ≤ α
>
>
>
> Vấn đề đặt ra là, nếu ta biết distribution của λ(𝐗) (nó cũng là một random variable thôi, vì nó là hàm số của random variable 𝐗) thì khi đó chọn c để thỏa cái này rất dễ dàng. Ví dụ như, nếu ta có Z \~ normal(0,1), và muốn tìm cái mốc c để P(Z ≤ c) ≤ α (mà cũng chính là ta muốn tìm c để P(Z ≤ c) = α) thì chỉ việc tra bảng cdf của n(0,1), sẽ tìm ra c khiến F(c) = α, cũng là c khiến diện tích pdf bên trái mốc này = α, đây là cái mà người ta gọi là Z\_α
>
>
>
> Nhưng λ(𝐗) là một hàm số phức tạp, nên rất khó để biết distribution của nó.
>
>
>
> Tuy nhiên một định lí quan trọng giúp ta điều sau đây:
>
>
>
> Định lí, ý chính cốt lõi của nó nói rằng: Nếu ta có sự thật là θ = θ0, và vài điều kiện cần thiết, thì phân phối limit của cái statistic -2 log λ(𝐗) chính là phân phối χ²\_1, thể hiện theo toán là -2 log λ(𝐗) → (d) χ²\_1
>
>
>
> Dựa vào định lí này, ta mới có một hướng đi trong việc áp dùng LRT cho bài toán testing mà Θ0 = {θ0}, Θ0c = {θ: θ ≠ θ0}. Cụ thể là, ta sẽ biến đổi chút xíu λ(𝐗) ≤ c như sau:
>
>
>
> λ(𝐗) ≤ c ⇔ log λ(𝐗) ≤ log (c) (vì hàm log monotone increasing)
>
>
>
> ⇔ -2 log λ(𝐗) ≥ -2 log (c)
>
>
>
> ⇒ P\_θ(λ(𝐗) ≤ c) = P\_θ(-2 log λ(𝐗) ≥ -2 log (c))
>
>
>
> Từ đó, việc tìm c để LRT test của bài toán này có level α, tức:
>
>
>
> sup\_θ∈Θ0 P\_θ(λ(𝐗) ≤ c) ≤ α
>
>
>
> tương đương tìm c để:
>
>
>
> sup\_θ∈Θ0 P\_θ(-2 log λ(𝐗) ≥ -2 log (c)) ≤ α
>
>
>
> ⇔ tìm c để sup\_θ=θ0 P\_θ(-2 log λ(𝐗) ≥ -2 log (c)) ≤ α
>
>
>
> ⇔ tìm c để P\_θ0(-2 log λ(𝐗) ≥ -2 log (c)) ≤ α
>
>
>
> Và nếu dựa trên giả định θ = θ0 thì định lí ở trên nói rằng khi n lớn vô cùng thì -2 log λ(𝐗) là một χ²\_1 random variable. Nên khi n rất lớn, ta có thể coi như bài toán trở thành:
>
>
>
> tìm c để P\_θ0(χ²\_1 ≥ -2 log(c)) ≤ α
>
>
>
> đặt d = -2 log(c), cũng như χ²\_1 không còn phụ thuộc θ, ta ko cần care về θ nữa, bài toán tiếp tục tương đương:
>
>
>
> tìm d để P(χ²\_1 ≥ d) ≤ α
>
>
>
> Và để giải tìm d rất đơn giản, tra bảng pdf của χ²\_1, tìm cái mốc cần thiết, và đây chính là χ²\_1, α.
>
>
>
> Đó chính là ý tưởng chính của cái theorem 10.3.3 nói rằng: Trong bài toán test ting H0: Θ={θ0} này thì nếu ta dùng cái test rule đó là, giả sử ta muốn level α = 0.05, tra bảng xem χ²\_1,0.05 là bao nhiêu đó chính là d, từ d tình ra c. Thì cái rule "reject H0 khi λ(x) ≤ c" sẽ có thể dần trở thành một level size 0.05 test khi n lớn.
>
>
>
> Nhưng khái quát hơn, đó là ta không tra bảng χ²\_1, mà tra bảng χ²\_ν với ν là số bậc tự do còn lại. Cũng dễ hiểu thôi, làm như sau:
>
>
>
> Giả sử ta có Θ là không gian parameter, có q chiều. (Ví dụ, giả sử ta giải bài toán hypothesis mà θ là parameter của normal, thì Θ sẽ là R², vì θ lúc này là vector (μ, σ²)) Sau đó, Θ0 lại chỉ có p &lt; q chiều (ví dụ, ta xét H0 là {(μ, σ²) ∈ R²: μ = 5}. Khi đó ν sẽ là q - p = 2 - 1 = 1.
>
>
>
> (còn trong ví dụ từ trên đến giờ, là θ là đơn, nên Θ là trục R, có số chiều là 1, và Θ0 là {θ0} (1 điểm) có số chiều p = 0, nên ν = 1 - 0 = 1, nên ta theorem mới nói -2 log λ(X) → χ²\_1)
>
>
>
> Tóm lại, nhờ cái định lý này, gọi là định lý Wilkin, ta có thể dùng bảng tra của χ², để có các threshold, giúp lắp vào LRT test rule, ta sẽ có test rule level α tiệm cận (asymptotically level α test)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú của bạn cực kỳ chi tiết, chính xác và thể hiện sự hiểu bài sâu sắc từ bản chất kiểm định tỷ số khả hợp (LRT) cho đến cách tính bậc tự do của định lý Wilks ($q - p$) như trong ảnh. Để hoàn thiện hơn, bạn có thể lưu ý thêm rằng định lý tiệm cận này đòi hỏi một số điều kiện chuẩn tắc (regularity conditions) nhất định để nghiệm đúng.

<br>

<a id="node-geri9d1"></a>

###### Example 10.3.4 — likelihood function and test setup
<sub>Ví dụ 10.3.4 — hàm hợp lý và thiết lập kiểm định</sub>

<p align="center"><kbd><img src="assets/hru3qhfusyd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0kzokdhejyen.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9if043d6wlq.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, ta sẽ áp dụng theorem vừa rồi: Cho θ là R^5 vector, (p1,p2,...p5) với tổng pj = 1, và đều không âm. X1,...Xn iid, discrete với P(Xi - j) = pj. Tức là population distribution là một discrete distribution, X có 5 discrete possible value, pmf tại j, P(X = j) pj
>
>
>
> Thử xem vì sao likelihood function lại là:
>
>
>
> L(θ|𝐱) = Πi=1:n f(xi|θ) = (p1^y1)(p2^y2)(p3^y3)(p4^y4)(p5^y5) với yj là số x1,...xn = j
>
>
>
> Ta nhớ lại, định nghĩa của hàm likelihood là: Là hàm của tham số θ, kí hiệu L(θ|𝐱) (nói vậy có nghĩa là, hàm nhận input là θ, còn 𝐱 chỉ coi như hằng số), mà giá trị của nó tính bởi f(𝐱|θ), mang ý nghĩa là độ hợp lí của θ dựa trên giá trị quan sát của data là 𝐱. Nên L(θ|𝐱) = f(𝐱|θ).
>
>
>
> Mà f(𝐱|θ), dĩ nhiên là joint pmf của X1,...Xn, đồng thời do tính iid, joint pmf = tích các marginal pmf:
>
>
>
> f(𝐱|θ) = Πi f(xi|θ)
>
>
>
> đề bài cho các random variable X có pmf f(j|θ) = pj
>
>
>
> nên nếu xi lần lượt bằng 1,2,3,4,5 thì f(xi|θ) sẽ lần lượt bằng p1,p2,p3,p4,p5
>
>
>
> Nếu đặt y1 = Σi=1:n I\_{xi=1}, y2 = Σi=1:n I\_{xi=2},... thì dễ thấy Πi f(xi|θ) = (p1^y1)(p2^y2)(p3^y3)(p4^y4)(p5^y5)
>
>
>
> Không có gì quá khó hiểu.
>
>
>
> ---
>
>
>
> Tiếp, theo, nói đến hai giả thuyết của bài toán testing: H0: p1=p2=p3 và p4=p5 vs H1: H0 ko đúng.
>
>
>
> Nhiệm vụ cần làm tiếp theo là xác định bậc tự do ν là gì. Vậy thử hỏi q là gì p là gì.
>
>
>
> q là dimension của parameter space Θ. θ ở đây tuy là 5-D vector, nhưng thật ra ta không thể chọn 5 con số bất kì, mà chúng phải không âm. Nên với ý này, chúng chỉ là một nửa của không gian 5D. Tiếp, chúng có ràng buộc tổng = 1, điều này có nghĩa nếu biết 4 thằng thì sẽ biết thằng số 5. Do đó q = 4.
>
>
>
> Còn H0, với việc yêu cầu p1=p2=p3 và p4=p5, thì bậc tự do chỉ còn 1, vì chọn p1, là tự biết 4 thằng còn lại.
>
>
>
> Vậy ν = 4-1 = 3.
>
>
>
> (trong sách giải thích kĩ hơn nhưng mình hiểu đại khái là vậy được rồi)
>
>
>
> ---
>
>
>
> Vậy cái rule cho một tiệm cận level alpha LRT test là: Đi tìm cái mốc χ²\_3, giải bài toán -2 log (c) = χ²\_3 từ đó là ta đã có cái threhold c. Để rồi nhiệm vụ chỉ là nhận 𝐱, tính ra λ(𝐱), và so với c để ra quyết định reject H0 nếu λ(𝐱) ≤ c và ngược lại là xong.
>
>
>
> Vậy còn một bước phải làm, là đi tìm công thức của λ(𝐱) trong bài toán cụ thể này (công thức L(θ^0|𝐱) / L(θ^|𝐱) chỉ là khái quát thôi, đâu biết hình thù nó ra sao mà tính)
>
>
>
> Như ta phải đi giải 2 bài toán tối ưu: 
>
>
>
> maximize\_Θ L(θ|𝐱)
>
>
>
> ⇔ maximize\_{pj ≥ 0, Σj pj = 1} (p1^y1)(p2^y2)(p3^y3)(p4^y4)(p5^y5)
>
>
>
> ⇔ maximize\_{pj ≥ 0, Σj pj = 1} log \[(p1^y1)(p2^y2)(p3^y3)(p4^y4)\] (chuyển thành bài toán tương đương với hàm log)
>
>
>
> ⇔ maximize\_{pj ≥ 0, Σj pj = 1} {log (p1^y1) + log (p2^y2) + log (p3^y3) + log (p4^y4)}
>
>
>
> ⇔ maximize\_{pj ≥ 0, Σj pj = 1} {y1 log (p1) + y2 log (p2) + y3 log (p3) + y4 log (p4) + y5 log (p5)}
>
>
>
> ⇔ maximize\_{pj ≥ 0, Σj pj = 1} Σj yj log(pj)
>
>
>
> Đây là bài toán tối ưu có ràng buộc đẳng thức + bất đẳng thức. Ta sẽ dùng kiến thức KKT conditions đã học trong Convex Boyd hoặc Numerical Optimization (J. Nocedal).
>
>
>
> maximize Σj yj log(pj) s.t pj ≥ 0, j=1,2,3,4,5. Σj pj - 1 = 0
>
>
>
> Lagrangian: L(**p**, **λ**, ω) = Σj yj log(pj) - Σj λj pj + ω (Σj pj - 1)
>
>
>
> Stationary condition:
>
>
>
> ∇\_p L(**p\***, **λ\***, ω\*) = 0
>
>
>
> ⇔ d/d**p** \[Σj yj log(pj) - Σj λj pj + ω (Σj pj - 1)\] = 0
>
>
>
> ⇔ d/d**p** \[𝐲Tlog(**p**) - **λ**T**p** + ω (**p**T**1** - 1)\] = 0
>
>
>
> ⇔ d/d**p** \[𝐲Tlog(**p**)\] - d/d**p** \[**λ**T**p**\] + d/d**p** \[ω (**p**T**1** - 1)\] = 0
>
>
>
> i) d/d**p** \[𝐲Tlog(**p**)\]: d\[𝐲Tlog(**p**)\] = 𝐲Tlog(**p**+d**p**) - 𝐲Tlog(**p**)
>
>
>
> = 𝐲T\[log(**p**+d**p**) - log(**p**)\]
>
>
>
> = Σi yi × log\[(pi+dpi)/pi\]
>
>
>
> = Σi yi × log(1+dpi/pi)
>
>
>
> ≈ Σi yi × dpi/pi
>
>
>
> = Σi yi/pi × dpi
>
>
>
> = \[y1/p1, y2/p2...,y5/p5\]T d**p**
>
>
>
> Vậy d\[𝐲Tlog(**p**)\] = \[y1/p1, y2/p2...,ỵ5/p5\]T d**p** ⇒ ∇\[𝐲Tlog(**p**)\] = \[y1/p1, y2/p2...,y5/p5\]
>
>
>
> ii) d/d**p** \[**λ**T**p**\] = **λ**
>
>
>
> iii) d/d**p** \[ω (**p**T**1** - 1)\] = ω d/d**p** \[**p**T**1**\] = w × **1** (tức là vector \[w,w,w,w,w\]
>
>
>
> Vậy ∇\_p L(**p\***, **λ\***, ω\*) = 0 ⇔ \[y1/p1, y2/p2...,y5/p5\] - **λ**  + w × **1** = **0**
>
>
>
> ⇔ yj/pj - λj + ω = 0
>
>
>
> ⇔ yj/pj = λj - ω
>
>
>
> ⇔ yj = pjλj - pj ω (j=1,2..5) (1)
>
>
>
> ---
>
>
>
> Dùng điều kiện Complementary slackness: λj pj = 0 j=1,2,3,4,5
>
>
>
> Khi đó (1) tương trở thành:
>
>
>
> yj = - pj ω (j=1,2..5) 
>
>
>
> ⇔ pj = -yj/ω  (j=1,2..5) 
>
>
>
> ---
>
>
>
> Dùng tới điều kiện Σj pj = 1 
>
>
>
> ⇔ Σj (-yj/ω) = 1
>
>
>
> ⇔ -(Σj yj) = ω
>
>
>
> Mà yj theo định nghĩa trên thì (Σj yj) chính là n
>
>
>
> ⇔ ω = -n
>
>
>
> Vậy pj = -yj/(-n) = yj / n  (j=1,2..5). Ta đã tìm được MLE của **p**: p^j = yj / n
>
>
>
> Thế **p**^ vào L(p|𝐱) ta có mẫu số là:
>
>
>
> Πj=1,2..5 pj^yj | pj=p^j=yj / n
>
>
>
> = Πj (yj / n)^yj
>
>
>
> ---
>
>
>
> Tiếp theo là giải bài tóan restricted MLE:
>
>
>
> ⇔ maximize\_{p1=p2=p3, p4=p5, 3p1 + 2p4 = 1, p1,p4 ≥ 0} (p1^y1)(p2^y2)(p3^y3)(p4^y4)(p5^y5)
>
>
>
> Lúc này objective chỉ là (p1^y1)(p1^y2)(p1^y3) \[(1-3p1)/2\]^y4 \[(1-3p1)/2\]^y5
>
>
>
> = p1^(y1+y2+y3) \[(1-3p1)/2\]^(y4+y5)
>
>
>
> Đặt (y1+y2+y3) là c1, (y4+y5) = c2 cho gọn, Objective trở thành p1^c1 \[(1-3p1)/2\]^c2
>
>
>
> Bài toán có các constraint p1=p2=p3, p4=p5, 3p1 + 2p4 = 1, p1,p4 ≥ 0 nhưng bằng cách đưa các constraint này vào objective, constraint còn lại chỉ là: p1,p4 ≥ 0
>
>
>
> DÙng hàm log chuyển thành bài toán tương đương: 
>
>
>
> log {p1^c1 \[(1-3p1)/2\]^c2} = c1 log p1 + c2 log \[(1-3p1)/2\]
>
>
>
> = c1 log p1 + c2 log (1-3p1) - c2 log (2)
>
>
>
> Đạo hàm = c1 / p1 + c2 (-3) \[1/(1-3p1)\]
>
>
>
> = c1 / p1 - 3c2 / (1-3p1)
>
>
>
> Đièu kiện tối ưu bậc nhất: c1 / p1 - 3c2 / (1-3p1) = 0
>
>
>
> ⇔ c1 / p1 = 3c2 / (1-3p1) 
>
>
>
> ⇔ c1(1-3p1) = 3c2p1 
>
>
>
> ⇔ c1 - 3c1p1 = 3c2p1 
>
> \
> ⇔ c1 = 3c2p1 + 3c1p1
>
>
>
> ⇔ c1 = 3(c2+ c1)p1
>
>
>
> ⇔ c1/3(c2+ c1) = p1
>
>
>
> Thay c1, c2 vào, ta có p1 = (y1+y2+y3)/3(y1+y2+y3+y4+y5) = (y1+y2+y3)/3n
>
>
>
> Đây chính là restricted MLE của p1, và từ đó cũng là của p2,p3 và ta suy ra restricted MLE của p4,p5 là:
>
>
>
> (1-3p1)/2 | p1=(y1+y2+y3)/3n
>
>
>
> = \[1-3(y1+y2+y3)/3n\] /2
>
>
>
> = \[y1+y2+y3+y4+y5-(y1+y2+y3)\]/2n
>
>
>
> = \[y4+y5\]/2n
>
>
>
> Thế vào L(p|𝐱), ta có:
>
>
>
> \[(y1+y2+y3)/3n\]^c1 \[y4+y5\]/2n\]^c2
>
>
>
> ---
>
>
>
> Và từ đó ta có công thức λ(𝐱)
>
>
>
> = {\[(y1+y2+y3)/3n\]^c1 \[y4+y5\]/2n\]^c2} chia Πj (yj / n)^yj  
>
>
>
> Triệt tiêu bớt ta sẽ còn:
>
>
>
> cái công thức dài như trong sách.
>
>
>
> Và như vậy, cùng với việc đã có threshold χ²\_3,α ta sẽ đã có cái level α (tiệm cận) LRT

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú cực kỳ chi tiết và chính xác, tự chứng minh và giải quyết triệt để các bước tối ưu hóa (như dùng điều kiện KKT) mà sách giáo khoa bỏ qua. Bạn đã hiểu rất sâu sắc bản chất toán học của kiểm định tỷ số hợp lý (LRT) này.

**🔗 See also:** [ML paradigms — supervised and unsupervised learning *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/10_into.md#node-qebm7e9)

<br>

<a id="node-22q15ch"></a>

###### Section 10.3.2 — motivation and general idea
<sub>Mục 10.3.2 — động lực và ý tưởng tổng quát</sub>

<p align="center"><kbd><img src="assets/dzkuykkvx9u.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là phần này sẽ nói về một phương pháp xây dựng large sample test statistic khác trong đó ta sẽ dựa trên một estimator nào đó mà khi n lớn, distribution của nó sẽ converge về standard normal.
>
>
>
> Có thể liên hệ cái này với phần trước để thấy ý định của nó. Trong phần trước, khi ta nói về likelihood ratio test, ta đã đi đến một ý đó là, một level α LRT sẽ có rule là: Reject H0 khi sup Θ0 P(λ(𝐗) ≤ c) ≤ α. Từ đó, ta mới đặt câu hỏi là, làm sao có distribution của statistic λ(𝐗) để mà chọn ra mốc c. Thì một trường hợp khi áp dụng cho một hypothesis testing trong đó Θ0 = {θ0} thì nó trở thành P\_θ0(λ(𝐗) ≤ c) ≤ α ⇔ P\_θ0(-2log λ(𝐗) ≥ -2log c) ≤ α. Lúc này, định lí Wilks cho ta biết rằng -2log λ(𝐗) khi n lớn, sẽ có limit distribution là χ²\_1. Và như vậy, khi n đủ lớn, ta có thể dùng phân phối của χ², là một phân phối đã biết để tính ra threshold giúp ta có một asymptotically level α LR test.
>
>
>
> Vậy thì ở đây cũng tương tự, đó là giả sử nếu ta có thể dùng CLT (chính xác hơn là một dạng nào đó của CLT) để chỉ ra một estimator W(𝐗) của θ thỏa mãn: (Wn(𝐗) - θ) / σn → (d) n(0,1). Thì khi đó ta có thể dùng n(0,1) để xây dựng test (y như ta dùng χ² để thay cho -2log λ(𝐗) (vốn là một statistic mà ta ko biết distribution))

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất tốt ý tưởng cốt lõi và có sự liên hệ sâu sắc, chính xác với định lý Wilks trong Likelihood Ratio Test ở phần trước. Điểm chưa hoàn toàn chặt chẽ duy nhất là câu mở đầu nói hơi tắt về việc estimator hội tụ về standard normal thay vì dạng chuẩn hóa của nó.
>
> **🟡 Minor issues**
>
> **1.** *"dựa trên một estimator nào đó mà khi n lớn, distribution của nó sẽ converge về standard normal."*
>
> Cách diễn đạt này hơi tắt: bản thân estimator $W_n$ không hội tụ về $N(0, 1)$ mà có phân phối xấp xỉ chuẩn (asymptotic normal), và chỉ sau khi được chuẩn hóa $(W_n - \theta)/\sigma_n$ thì mới hội tụ theo phân phối về standard normal $N(0, 1)$ (dù ở đoạn cuối bạn đã viết công thức chuẩn xác).
>
>
> **✓ Strengths**
> - Hiểu rất rõ bức tranh toàn cảnh về cách dùng phân phối tiệm cận (asymptotic distribution) để tìm ngưỡng bác bỏ khi không biết phân phối chính xác của thống kê kiểm định ở mẫu hữu hạn.
> - Liên hệ rất hay và chính xác với định lý Wilks và kiểm định tỷ số hợp lý (LRT) ở bài trước để thấy tính tương đồng về mặt tư tưởng.
>
> **💡 Deeper notes**
> - Trong thực tế khi kiểm định giả thuyết $H_0: \theta = \theta_0$, phương sai $\sigma_n^2 = \text{Var}(W_n)$ thường cũng phụ thuộc vào tham số $\theta$ chưa biết. Khi đó ta thường thay $\theta$ bằng $\theta_0$ (dưới $H_0$) hoặc dùng ước lượng vững $S_n$ cho $\sigma_n$ kết hợp định lý Slutsky để thống kê vẫn hội tụ về $N(0, 1)$.

<br>

<a id="node-l86tt7u"></a>

###### Section 10.3.2 — role of asymptotic normality of MLE
<sub>Mục 10.3.2 — vai trò tính chuẩn tiệm cận của MLE</sub>

<p align="center"><kbd><img src="assets/5m7h2iqy1li.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, vì phương pháp (xây dựng test) này, như đã nói sẽ dựa trên một estimator Wn nào đó mà (Wn - θ) / σn → (d) n(0,1)) thì Wn ở đây có thể là gì, statistic nào có tính chất này?
>
>
>
> → Đó có thể là MLE, vì định lý 10.1.12 đã học nói rằng với θ^ là MLE của θ, thì √n \[τ(θ^) - τ(θ)\] → n(0, ν(θ)) với ν là CRLB.
>
>
>
> Để hiểu rõ ngọn ngành đoạn này. Phải ôn lại chút xíu về i) Thế nào gọi là một estimator tiệm cận hiệu quả và ii) Định lý nói MLE là một estimator như vậy.
>
>
>
> ---
>
>
>
> i) Trong định nghĩa về khái niệm thế nào là một estimator tiệm cận hiệu quả của τ(θ), đó là:
>
>
>
> Wn là asymptotically effiicient estimator của τ(θ) thì có phương sai tiệm cận là ν(θ) = \[τ'(θ)\]² / I1(θ)
>
>
>
> thể hiện toán học bởi: √n(Wn - τ(θ)) → n(0, ν(θ) = \[τ'(θ)\]² / I1(θ)) (1)
>
>
>
> (và cái này đồng nghĩa nói Avar(Wn) = \[τ'(θ)\]² / I1(θ))
>
>
>
> và cái này có nghĩa là khi n lớn Var\[√n(Wn - τ(θ))\] ≈ \[τ'(θ)\]² / I1(θ)) (1)
>
>
>
> ⇔ nVar(Wn) ≈ \[τ'(θ)\]² / I1(θ))
>
>
>
> ⇔ Var(Wn) ≈ \[τ'(θ)\]² / nI1(θ))
>
>
>
> ⇔ Var(Wn) ≈ \[τ'(θ)\]² / 𝐈n(θ))
>
>
>
> Và vế phải chính là CRLB của một estimator unbiased (unbiased: E\[Un\] = τ(θ) hoặc khi n lớn thì E\[Un\] → τ(θ). Vì CRLB của Un define bởi \[d/dθ E(Un)\]² / 𝐈n(θ). Nên mới nói nếu Wn là estimator hiệu qủa tiệm cận của τ(θ) thì variance của nó sẽ dần đạt mức nhỏ nhất của Variance của một unbiased estimator của τ(θ)
>
>
>
> ---
>
>
>
> Và ii) định lí 10.1.2 nói rằng với θ^ là MLE của θ thì √n(τ(θ^) - τ(θ)) → n(0, ν(θ)). Cũng chính là nói Avar(τ(θ^)) = ν(θ) = \[τ'(θ)\]² / I1(θ) và theo định nghĩa (i) thì MLE τ(θ^) chính là estimator tiệm cận hiệu quả của τ(θ).
>
>
>
> Nếu ta chọn τ là identity function thì kết quả trên cũng cho biết θ^ cũng là estimator tiệm cận hiệu quả của θ. Và biểu thức toán học là:
>
>
>
> √n(θ^ - θ) → n(0, ν(θ)) với ν(θ) = \[τ'(θ)\]² / I1(θ), vì τ(θ) = θ nên lúc này ν(θ) = \[1\]² / I1(θ) = 1/I1(θ)
>
>
>
> Và như vậy đồng nghĩa khi n lớn, Var\[√n(θ^ - θ)\] ≈ 1/I1(θ) ⇔ Var(θ^) ≈ 1/nI1(θ) = 1/In(θ)
>
>
>
> Vậy với việc θ^ là MLE của θ thì khi n lớn Var(θ^) ≈ 1/In(θ), cũng là STD(θ^) ≈ 1/√In(θ)
>
>
>
> ---
>
>
>
> Vậy thì sao, liên quan gì?
>
>
>
> Câu trả lời đó là: Wn, nếu là MLE của θ, thì vừa nói ở trên, Wn sẽ là estimator tiệm cận hiệu quả của θ, và thể hiện bởi:
>
>
>
> √n(Wn - θ) →(d) n(0, 1/I1(θ))
>
>
>
> (cái này cũng chính là nói Avar(Wn) = 1/I1(θ))
>
>
>
> Mà √I1(θ) →ᵖ √I1(θ), áp dụng Slutsky theorem, hoặc đơn giản là vì √I1(θ) là constant nên:
>
>
>
> √n(Wn - θ) × √I1(θ) →(d) √I1(θ) × n(0, ν(θ) = 1/I1(θ)),
>
>
>
> vế phải lúc này chính là n(0, (√I1(θ))² × 1/I1(θ)) = n(0,1)
>
>
>
> Vậy ta có (với Wn là MLE của θ thì) √n√I1(θ) (Wn - θ) → n(0,1)
>
>
>
> Tiếp, với việc Wn là MLE thì STD(Wn) ≈ 1/√In(θ)
>
>
>
> Vậy: √n√I1(θ) (Wn - θ) = (Wn - θ) / \[1/√n√I1(θ)\]
>
>
>
> = (Wn - θ) / \[1/√nI1(θ)\]
>
>
>
> chính là (Wn - θ) / STD(Wn) = (Wn - θ) /  σn
>
>
>
> Như vậy ta có: với Wn là MLE của θ thì: (Wn - θ)/σn → (d) n(0,1)
>
>
>
> Cũng là khi n đủ lớn ta có thể coi (Wn - θ)/σn như một n(0,1). và từ đó xây dựng hypothesis test.
>
>
>
> ---
>
>
>
> Vấn đề là, có thể thấy trong bước lập luận (!!!) ở trên, để từ
>
>
>
> √n(Wn - θ) →(d) n(0, 1/I1(θ))
>
>
>
> sang
>
>
>
> √n√I1(θ) (Wn - θ) → n(0,1)
>
>
>
> thì ta phải coi như √I1(θ) là constant, fix.
>
>
>
> Do đó, giúp mình hiểu đại khái gs nói "một cách formally hơn, ta phải hiểu là, với mỗi giá trị θ fixed thì nếu ta dùng phân phối của Wn, và std tương ứng của σn thì (Wn - θ) / σn mới hội tụ về n(0,1))"
>
>
>
> Để từ đó, ta sẽ áp dụng điều này để xây dựng hypothesis test như sau:
>
>
>
> (Cần nói trước, sẽ chỉ dùng cho một hypothesis test nào đó mà null hypothesis H0: Θ0 = {θ0})
>
>
>
> Quy trình sẽ là, tương tự như khi ta xây dựng level α LRT là test thỏa:
>
>
>
> sup\_Θ0 P\_θ(λ(x) ≤ c) ≤ α
>
>
>
> với việc Θ0 = {θ0} cho phép cái điều kiện này trở thành P\_θ0(λ(x) ≤ c) ≤ α. (Từ đó chuyển thành điều kiện liên quan đến -2 log λ(x), và dùng định lý Wilks để dùng χ²)
>
>
>
> Thì ở đây cũng vậy, giả sử ta dùng Wn để xây dựng một test rule có dạng:
>
>
>
> reject H0 khi (Wn - θ) / σn(θ) cách quá xa một mốc c nào đó, thể hiện bởi |(Wn - θ) / σn(θ)| ≥ c
>
>
>
> ---
>
>
>
> (Ôn nhanh cách hiểu nôm na về cách đặt rule:
>
>
>
> One-side test (left): H0: θ &lt; θ0, tức là cho rằng θ nhỏ, ta đặt test rule là \[giá trị test statisic lớn (hơn mốc nào đó) thì bác bỏ H0
>
>
>
> One-side test (right): H0: θ &gt; θ0, tức là cho rằng θ lớn, ta đặt test rule là \[giá trị test statistic nhỏ (hơn mốc nào đó) thì bác bỏ H0
>
>
>
> Two-side test: H0: θ = θ0, tức là cho rằng θ = giá trị nào đó, thì ta đặt test rule là \[giá trị test statistic không luẩn quẩn quanh mốc nào đó, mà cách xa mốc đó, thì bác bỏ H0))
>
>
>
> ---
>
>
>
> (Wn là MLE của θ, σn(θ) là STD của Wn, phụ thuộc θ như nói ở trên)
>
>
>
> thì để có level α, test này sẽ thỏa: sup\_Θ0={θ0} P\_θ(|(Wn - θ) / σn(θ)| ≥ c) ≤ α
>
>
>
> tương đương P\_θ0(|(Wn - θ0) / σn(θ0)| ≥ c) ≤ α (nhờ Θ0={θ0}, nên ta nhét θ0 vào thay θ)
>
>
>
> Đến đây, ta dùng lập luận rằng khi n lớn thì (Wn - θ0) / σn(θ0) sẽ giống một n(0,1) để biến điều kiện thành:
>
>
>
> P\_θ0(|Z| ≥ c) ≤ α với Z \~ n(0,1)
>
>
>
> Và tới đây, với tính chất đối xứng của ta sẽ thấy điều kiện này trở thành:
>
>
>
> |Z| ≥ z\_α/2
>
>
>
> Và chỉ việc tra bảng normal là tính được z\_α/2 để thỏa yêu cầu level α test.
>
>
>
> Còn 1 ý nữa:
>
>
>
> Giả sử khi đó để có α = 0.05, ta tính được threshold c rồi thì ta có hoàn chỉnh một level 0.05 test có test rule như sau: reject H0 nếu |(Wn - θ0)| / σn ≥ z\_α/2
>
>
>
> từ đó dùng cái test này như sau: Với observed value 𝐗 = 𝐱, ta tính Wn, σn(θ0), và so cụm (Wn - θ0) / σn(θ0) với c để ra quyết định.
>
>
>
> Do đó mình cũng hiểu được vì sao gs Casella nói "σn is a calculable constant may depend on θ but not any other unknown parameters". Là bởi giả sử σn còn phụ thuộc unknown parameters nào khác thì ta sẽ không tính được σn(θ0).
>
>
>
> ---
>
>
>
> Đây cũng là điều gs nói ở đoạn kế tiếp, trong trường hợp ta ko tính được σn vì nó phụ thuộc tham số khác chưa biết, thì ông cho rằng ta có thể dùng Sn, một estimator của σn có tính chất σn /Sn →ᵖ 1 với lập luận sau:
>
>
>
>  σn/Sn →ᵖ 1
>
>
>
> và (Wn - θ)/σn →(d) n(0,1)
>
>
>
> Theo định lý Slusky đã học ở chap 5 (xem link), nói rằng nếu ta có Xn →(d) X, Yn →ᵖ Y thì Xn Yn sẽ → (d) XY.
>
>
>
> Áp dụng vào ta có:
>
>
>
> (σn/Sn) × (Wn - θ)/σn → (d) n(0,1)
>
>
>
> ⇔ (Wn - θ)/Sn → (d) n(0,1)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú của bạn cực kỳ xuất sắc, thể hiện sự hiểu biết sâu sắc và chính xác về toán thống kê từ tính hiệu quả tiệm cận của MLE đến việc xây dựng kiểm định giả thuyết. Việc giải thích chi tiết ý nghĩa của việc cố định theta dưới H0 để tính toán sigma_n là hoàn toàn chính xác.

**🔗 See also:** [Theorem 10.1.12 — statement and asymptotic normality](./101_point_estimation.md#node-n1mqtrr) · [Theorem 7.3.9 — statement: cramér-Rao lower bound inequality](./73_methods_of_evaluating_estimators.md#node-1qs416c) · [Definition 10.1.11 — attaining the Cramér-Rao lower bound](./101_point_estimation.md#node-bgijdqy) · [Example 8.3.6 — constructing a size α LRT](./83_methods_of_evaluating_test.md#node-8t9g9rt)

<br>

<a id="node-sh74ft0"></a>

###### Section 10.3.2 — construction of two-sided tests
<sub>Mục 10.3.2 — xây dựng kiểm định hai phía</sub>

<p align="center"><kbd><img src="assets/kvlbgt4hbt.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, với những hiểu biết từ hai note trước ta hoàn toàn có thể hiểu đoạn này, đại khái là như sau:
>
>
>
> Đầu tiên cần nhớ, z\_α/2, theo định nghĩa, nó là cái mốc mà với một normal(0,1), P(|Z| ≥ cái mốc này) = α ⇔ P(Z ≥ z\_α/2 hoặc Z ≤ -z\_α/2) = α. Ý nghĩa là, \[phần diện tích của pdf ở bên phải z\_α/2\] + \[phần diện tích của pdf ở bên trái mốc -z\_α/2\] = α. Nên z\_α/2 sẽ là số cố định, đã biết từ trước, lấy từ bảng tra pdf của normal (α bao nhiêu thì ta có z\_α/2 bấy nhiêu)
>
>
>
> Thế thì, phần trước mình đã hiểu nguyên lý của cái cách xây dựng test này.
>
>
>
> Giả sử ta có hypothesis test: H0: θ = θ0 vs H1: θ ≠ θ0: Dựa trên một statistic Wn nào đó mà có được tính chất **DƯỚI ĐIỀU KIỆN** θ = θ0 thì (Wn - θ0)/Sn → n(0,1)
>
>
>
> Chú ý: Cái này **dễ sai, khi nghĩ rằng (Wn - θ0) / Sn là tự động hội tụ về n(0,1)**. Không phải! nó chỉ hội tụ khi θ0 là true param (tức X1,...Xn \~ f(x|θ0)). đó là lí do vì sao tác giả Casella viết "**If H0 is true, then θ = θ0 and Zn converges in distribution to Z \~ n(0,1)**)
>
>
>
> Thì ta có thể xây dựng một cái test mà level của nó sẽ tiệm cận α như sau.
>
>
>
> Đầu tiên, vì đây là 2 side test, với H0 nói rằng θ bằng đúng giá trị θ0, nên cái rule ta sẽ đặt là: "nếu như quan sát được data, và tính ra test statistic value ra quá lớn hoặc quá bé, thì ta sẽ bác bỏ H0", thể hiện bởi: Reject H0 khi |test statisitic| ≥ c.
>
>
>
> Thứ hai, test statistic ta chọn là (Wn - θ0)/Sn để lợi dụng sự thật là cái này, DƯỚI ĐIỀU KIỆN θ = θ0 sẽ hội tụ phân phối về một random variable \~ n(0,1).
>
>
>
> Khi đó, nhiệm vụ lúc này là tìm c. Thế thì theo định nghĩa của level alpha test, đó là test có xác suất mắc Type I error không quá α: sup\_Θ0 P(Reject H0) ≤ α.
>
>
>
> Nên muốn test "Reject H0 khi |(Wn - θ0)/Sn| ≥ c" có level alpha, ta cần c phải thỏa:
>
>
>
> sup\_Θ0 P\_θ(|(Wn - θ0)/Sn| ≥ c) ≤ α.
>
>
>
> Vì Θ chỉ có θ0, nên tương đương
>
>
>
> P\_θ0(|(Wn - θ0)/Sn| ≥ c) ≤ α (1)
>
>
>
> Và sử dụng the fact là: dưới điều kiện true param là θ0 thì (Wn - θ0)/Sn → (d) Z \~ n(0,1)
>
>
>
> (phải nhấn mạnh lần nữa: ko phải (Wn - θ0)/Sn mặc định converge về n(0,1) mà chỉ đúng nếu distribution của 𝐗 có tham số thực sự là θ0)
>
>
>
> nên P\_θ0(|(Wn - θ0)/Sn| ≥ c) → P\_θ0(|Z| ≥ c), và cái P\_θ0(|Z| ≥ c) này không phụ thuộc θ0 nữa, nên ghi là P(|Z| ≥ c)
>
>
>
> Do đó khi n lớn ta xấp xỉ điều kiện tìm c để có level alpha test (1) bởi:
>
>
>
> P(|Z| &gt; c) ≤ α (2), và c thỏa cái này chính là cái z\_α/2 nói lúc đầu.
>
>
>
> Như vậy, ở (1), P\_θ0(|(Wn - θ0)/Sn| ≥ c) ≤ α, ta không thể tìm được c nếu không biết distribution của cái statistic |(Wn - θ0)/Sn|, nên không thể có được một test có level alpha chính xác.
>
>
>
> Nhưng vì khi n lớn, các statistic |(Wn - θ0)/Sn| dần trở thành một biến \~ n(0,1), nên (1) cũng dần trở thành (2) và từ đó ta có thể tra bảng tính ra c
>
>
>
> Nhưng dĩ nhiên trong thực tế n ko thể là vô hạn, chỉ là rất lớn, nên đại ý là cái threshold z\_α/2 chỉ là giá trị gần đúng nên thực tế, level của test: Reject H0 khi |(Wn - θ0)/Sn| ≥ z\_α/2 chỉ được gọi là tiệm cận α.
>
>
>
> ---
>
>
>
> Còn đoạn sau, để hiểu cần active recall về cái gọi là power function được định nghĩa là:  β(θ) = P(reject H0) = P\_θ(𝐗 ∈ R) (Xem link)
>
>
>
> Trong hai loại error, Type I và Type II, thì với Type I, ta muốn khống chế nó bởi việc đi xây dựng level α test, có xác suất mắc Type I error không quá α.
>
>
>
> Với Type II error, tức dạng error khi "không reject H0 trong khi nên vậy, tức θ ∈ Θ0c", ta cũng muốn nó nhỏ, và dĩ nhiên đồng nghĩa muốn xác suất "Làm đúng, tức reject H0 khi θ ∈ Θ0c, càng lớn càng tốt".
>
>
>
> Để rồi cái test mà có power lớn nhất được gọi là **Uniform Most Power** test (UMP): với mọi θ ∈ Θ0c, thì beta của UMP luôn lớn hơn hoặc bằng beta của các test khác.
>
>
>
> Và dĩ nhiên ta sẽ thấy power lớn nhất là = 1 (vì nó là P\_θ(𝐗 ∈ R))
>
>
>
> Cho nên ở đây. Chính là gs chỉ ra rằng, cái test (tiệm cận level alpha) mà ta vừa làm cũng sẽ có power tiệm cận 1. Hiểu đại khái như sau:
>
>
>
> Đầu tiên cần nhắc lại, ta chỉ muốn power lớn khi θ ∈ Θ0c, vì khi đó power là xác suất làm đúng (reject H0 khi thật sự là nên reject H0). Chứ còn khi θ ∈ Θ0, thì ta muốn power nhỏ.
>
>
>
> Vậy thì xét trường hợp true parameter θ ∈ Θ0c, và ở đây tức là θ ≠ θ0, thì VỚI MỌI θ như vậy, Wn - θ / Sn → n(0,1). Vì sao?
>
>
>
> Vì như đã nhấn mạnh ở trên rằng, "(Wn - ?) / Sn → n(0,1)" chỉ đúng khi ta gắn true parameter vào dấu hỏi.
>
>
>
> Tức là:
>
>
>
> "(Wn - θ0) / Sn → n(0,1)" chỉ đúng nếu trong trường hợp param thực sự là θ0, cũng chính là nói rằng "under H0"
>
>
>
> "(Wn - 5) / Sn → n(0,1)" chỉ đúng nếu trong trường hợp param thực sự là 5
>
>
>
> Vậy tương tự, khi đang "under H1", tức là đang xét case mà tham số thật sự đang là θ khác θ0 thì ta có "(Wn - θ) / Sn → n(0,1)".
>
>
>
> Khi đó (Wn - θ0)/Sn = (Wn - θ + θ - θ0)/Sn = (Wn - θ)/Sn + (θ - θ0)/Sn
>
>
>
> hạng tử (Wn - θ)/Sn → Z\~ n(0,1)
>
>
>
> hạng tử (θ - θ0)/Sn, thì vì Sn trong phần trên được đặt cho một estimator của σn hội tụ về σn ("..In such a case, we look for an estimate Sn of σn with the property that σn/Sn converges in probability to 1") nên Sn → σn và σn thì lại → 0 Do ta đang dùng một statistic mà có tính chất Wn - θ / Sn → n(0,1) và với tính chất này, thì Var(Wn) phải hội tụ về 0
>
>
>
> Do đó tùy vào (θ - θ0) dương hay âm mà (θ - θ0)/Sn sẽ → ∞ hoặc -∞
>
>
>
> Khiến tổng hai hạng tử cũng sẽ → Z\~ n(0,1) + ∞ = ∞ hoặc Z\~ n(0,1) -∞ = -∞
>
>
>
> Từ đó under H1, P(reject H0) = P(|Zn| ≥ z\_α/2) = P(Zn ≤ -z\_α/2 or Zn ≥ z\_α/2) → P(-∞ &lt; -z\_α/2 or z\_α/2 &lt; ∞) và xác xuất này dĩ nhiên = 1.
>
>
>
> Như vậy mục đích cuối cùng là nói: Giả sử ta muốn alpha = 0.01 đi, cái test rule xây dựng theo kiểu này sẽ có đặc điểm:
>
>
>
> Nếu H0 là đúng thì xác suất mắc Type 1 error sẽ nhỏ tiệm cận level 0.01 tức là tốt, good
>
>
>
> Còn nếu H1 là đúng thì cái test rule này sẽ cũng là cái tiệm cận power 1 với mọi θ, tức cũng là là trùm luôn, là dĩ nhiên cũng tốt.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác bản chất hội tụ của thống kê kiểm định dưới cả giả thuyết vô hiệu và đối thuyết. Có một vài điểm diễn đạt còn mang tính trực giác phi hình thức và đồng nhất tính nhất quán (asymptotic power = 1) với tính tối ưu (UMP) cần lưu ý chỉnh lại.
>
> **🟡 Minor issues**
>
> **1.** *"Còn nếu H1 là đúng thì cái test rule này sẽ cũng là cái tiệm cận power 1 với mọi θ, tức cũng là là trùm luôn, là dĩ nhiên cũng tốt."*
>
> Có asymptotic power dần về 1 khi n tiến ra vô cùng đối với mọi đối thuyết cố định thực chất là tính nhất quán của kiểm định (consistent test). Rất nhiều kiểm định khác nhau đều đạt tính chất này khi n đủ lớn, nên điều này không đồng nghĩa kiểm định này là UMP (Uniformly Most Powerful test) hay tối ưu tuyệt đối ('trùm') trong mọi bối cảnh.
>
> **2.** *"Khiến tổng hai hạng tử cũng sẽ → Z~ n(0,1) + ∞ = ∞ hoặc Z~ n(0,1) -∞ = -∞

Từ đó under H1, P(reject H0) = P(|Zn| ≥ z_α/2) = P(Zn ≤ -z_α/2 or Zn ≥ z_α/2) → P(-∞ < -z_α/2 or z_α/2 < ∞)"*
>
> Cách viết 'Z + ∞ = ∞' và 'P(-∞ < -z_α/2...)' là cách ký hiệu trực giác nhưng không chuẩn xác trong giải tích xác suất. Về mặt toán học, số hạng thứ nhất là Op(1) trong khi số hạng thứ hai phân kỳ ra vô cùng theo xác suất, dẫn đến Zn phân kỳ ra vô cùng theo xác suất (Zn -> ±∞ in probability), do đó P(|Zn| >= z_α/2) -> 1.
>
>
> **✓ Strengths**
> - Phân biệt rất sắc bén việc thống kê chuẩn hóa chỉ hội tụ về N(0,1) khi trừ đi đúng tham số thực (true parameter), đây là điểm sinh viên rất hay nhầm lẫn.
> - Tách và phân tích chính xác hai số hạng trong Zn dưới H1: một số hạng bị chặn ngẫu nhiên và một số hạng phân kỳ ra vô hạn do sai số chuẩn Sn tiến về 0.
> - Hiểu rõ bản chất tiệm cận của mức ý nghĩa (asymptotic size alpha) đến từ việc xấp xỉ phân phối khi n lớn.
>
> **💡 Deeper notes**
> - Để so sánh chất lượng giữa các kiểm định đều có power tiến về 1 khi n -> ∞ (đều consistent), thống kê tiệm cận thường phải dùng khái niệm đối thuyết cục bộ Pitman (local alternatives θ_n = θ_0 + h/√n) thay vì một θ cố định.
> - Điều kiện để (θ - θ0)/Sn phân kỳ ra ±∞ yêu cầu Sn là đại lượng dương và hội tụ về 0 theo xác suất (thường thỏa mãn vì Sn ước lượng cho độ lệch chuẩn σn).

**🔗 See also:** [UMP introduction — concept of uniformly most powerful tests](./83_methods_of_evaluating_test.md#node-i8kwc7p) · [Definition 8.3.1 — definition and ideal behavior of power function](./83_methods_of_evaluating_test.md#node-bksfmes)

<br>

<a id="node-viv57fg"></a>

###### Section 10.3.2 — construction of one-sided tests
<sub>Mục 10.3.2 — xây dựng kiểm định một phía</sub>

<p align="center"><kbd><img src="assets/tgl0sszgzjg.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này nói về việc nếu ta có one-sided hypothesis có dạng H0: θ ≤ θ0 vs H1: θ &gt; θ0 thì cũng có thể dùng cách này để xây dựng test.
>
>
>
> Vì bài toán này có dạng H0: θ ≤ θ0, tức nôm na là θ "nhỏ", nên test rule theo quy tắc sẽ là "reject H0 khi test statistic lớn", tức: reject H0 khi test statistic &gt; threshold c nào đó.
>
>
>
> Rồi, lập luận tương tự. ta sẽ dùng test statistic có dạng (Wn - θ0)/Sn
>
>
>
> Vậy thì:
>
>
>
> Để có level α test: ta cần tìm c sao cho sup\_Θ0 Pθ(reject H0) ≤ α
>
>
>
> ⇔ sup\_θ≤θ0 Pθ(\[(Wn - θ0)/Sn\] ≥ c) ≤ α
>
>
>
> ⇔ sup\_θ≤θ0 Pθ(\[(Wn - θ + θ - θ0)/Sn\] ≥ c) ≤ α
>
>
>
> ⇔ sup\_θ≤θ0 Pθ(\[(Wn - θ)/Sn\] + \[(θ - θ0)/Sn\] ≥ c) ≤ α
>
>
>
> ⇔ sup\_θ≤θ0 Pθ(\[(Wn - θ)/Sn\] ≥ c - \[(θ - θ0)/Sn\]) ≤ α (1)
>
>
>
> under H0: θ≤θ0 thì \[(Wn - θ)/Sn\] → (d) Z \~ 𝒩(0,1)
>
>
>
> nên khi n lớn thì c thỏa (1) sẽ cũng xấp xỉ thỏa:
>
>
>
> sup\_θ≤θ0 Pθ(Z ≥ c - \[(θ - θ0)/Sn\]) ≤ α (2)
>
>
>
> Xét vế trái, khi θ chạy từ -∞ tới θ0 thì c - \[(θ - θ0)/Sn\] chạy từ +∞ tới 0, tức là từ rất lớn đến c. Đương nhiên xác suất của event một standard normal Z mang giá trị lớn hơn cái threshold như vậy sẽ tăng từ 0 lên Pθ(Z ≥ c) = P(Z ≥ c).
>
>
>
> Do đó sup\_θ≤θ0 Pθ(Z ≥ c - \[(θ - θ0)/Sn\]) = P(Z ≥ c)
>
>
>
> Như vậy (2) trở thành P(Z ≥ c) ≤ α ⇒ c = z\_α
>
>
>
> Như vậy, khi n lớn, ta test rule: reject H0 khi (Wn - θ0)/Sn ≥ z\_α sẽ có level tiệm cận α.
>
>
>
> ---
>
>
>
> Còn vì sao nói power sẽ converge về 0, α hoặc 1 tùy theo θ &lt; | = | &gt; θ0?
>
>
>
> power function là P\_θ(reject H0),
>
>
>
> = P\_θ(\[(Wn - θ0)/Sn\] ≥ z\_α) = P\_θ(\[(Wn - θ + θ - θ0)/Sn\] ≥ z\_α)
>
>
>
> = P\_θ(\[(Wn - θ)/Sn\] ≥ z\_α - (θ - θ0)/Sn)
>
>
>
> khi n → ∞, cái này tương đương:
>
>
>
> lim n → ∞ P\_θ(\[(Wn - θ)/Sn\] ≥ z\_α - (θ - θ0)/Sn)
>
>
>
> Nếu θ = θ0:
>
>
>
> lim n → ∞ P\_θ(\[(Wn - θ)/Sn\] ≥ z\_α - (θ - θ0)/Sn) = lim n → ∞ P\_θ(\[(Wn - θ)/Sn\] ≥ z\_α) = P\_θ(Z ≥ z\_α) = α
>
>
>
> Nếu θ &lt; θ0: thì - (θ - θ0)/Sn → ∞, khiến
>
>
>
> lim n → ∞ P\_θ(\[(Wn - θ)/Sn\] ≥ z\_α - (θ - θ0)/Sn) = P\_θ(Z ≥ +∞) = 0
>
>
>
> Nếu θ &gt; θ0: thì - (θ - θ0)/Sn → -∞, khiến
>
>
>
> lim n → ∞ P\_θ(\[(Wn - θ)/Sn\] ≥ z\_α - (θ - θ0)/Sn) = P\_θ(Z ≥ -∞) = 1

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú của bạn giải thích cực kỳ chi tiết, chính xác và chặt chẽ các bước lập luận toán học mà sách đã lược bớt, đặc biệt là phần tìm supremum dưới H0 và phân tích giới hạn của hàm power. Hãy tiếp tục phát huy tư duy phân tích xuất sắc này trong các bài học tiếp theo!

<br>

<a id="node-2zkyopq"></a>

###### Wald test — definition of the Wald test statistic
<sub>Kiểm định Wald — định nghĩa thống kê kiểm định Wald</sub>

<p align="center"><kbd><img src="assets/351uvpxtvj2.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vk479i3rg5.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này là sao?
>
>
>
> Đại khái là như ta đã làm bữa giờ, bằng cách dùng một test statistic có dạng (Wn - θ0)/Sn với θ0 là giá trị giả thiết (hypothesized value) của θ, Wn là một estimator của θ và Sn là estimator của σn (standard deviation của Wn).
>
>
>
> Có lẽ nên active recall chút xíu ý tưởng chính:
>
>
>
> Ý tưởng chính đó là, nếu (Wn - θ0)/Sn được chọn (chọn Wn, Sn) sao cho nếu θ0 là true parameter, (Wn - θ0)/Sn → (d) n(0,1) thì một test dựa trên statistic này với threshold chọn bằng bảng tra pdf sao cho test dựa trên Z \~ n(0,1) có level alpha sẽ là test có level tiệm cận α. Tức là: Ta dựa trên statistic Z \~ n(0,1), để định ra threshold giúp có test level α, rồi dùng cái threshold này với test statistic (Wn - θ0)/Sn thì ta sẽ có test level tiệm cận α.
>
>
>
> (một cái test của hypothesis test chỉ là gồm một test statistic nào đó: nhận vào giá trị observed data và trả ra giá trị statistic, và 2) là một decision rule nào đó, mà thường là so cái statistic với một threshold. Nên để định ra một test, cơ bản là trả lời hai chuyện: Dùng test statistic gì và dùng decision rule + threshold gì thôi)
>
>
>
> Và đây được gọi với tên chung là Wald test.
>
>
>
> ---
>
>
>
> Vậy thì khi dùng Wald test, Wn, như yêu cầu, là một estimator của θ.
>
>
>
> Thật ra mình nghĩ không cần phải nói, vì bản chất định nghĩa của estimator của θ là "any function of sample", thành ra miễn Wn là một statistic, mặc định nó là estimator của θ rồi.
>
>
>
> Nhưng cái quan trọng là Sn. Ông nói nó phải là standard error cho Wn, tức là một estimator của STD(Wn). Vì sao như vậy?
>
>
>
> Vì sao, (Wn - θ0)/Sn → (d) n(0,1) thì Sn lại là standard error của Wn?
>
>
>
> Theo định nghĩa, standard error của Wn, chỉ đơn giản là "estimator của STD(Wn), hay estimator của √Var(Wn)". Và ta đã gặp cái này rồi, ví dụ, ta xét sample mean, X̄, với variance của nó ta có thể chứng minh được là σ²/n = population variance/n. Thì đương nhiên STD(X̄) = σ/√n. Và vì ta không có population variance σ², ta dùng sample variance s² để thay vào, thì ta sẽ có estimate của STD(X̄), chính là standard error. Nên mới có công thức nói standard error của X̄ là s/√n là vậy.
>
>
>
> Có nghĩa là cái định nghĩa của standard error của Wn rất đơn giản:
>
>
>
> Là estimate của STD(Wn), mà một ví dụ để hiểu estimate là như vừa nói:
>
>
>
> Công thức chính xác STD(X̄) = √(σ²/n)
>
>
>
> Công thức estimate STD(X̄) = √(s²/n) (thay sample variance cho p. variance), thì đây là standard error.
>
>
>
> Nhưng vẫn chưa trả lời được **vì sao, (Wn - θ0)/Sn → (d) n(0,1) thì Sn lại là standard error của Wn**?
>
>
>
> Là vì: với việc ta có (Wn - θ0)/Sn → (d) n(0,1) đồng nghĩa: khi n lớn (và ta có quyền vì ta sẽ chỉ dùng cái lí thuyết này để xây dựng test khi có n lớn) thì ta có:
>
>
>
> Var\[(Wn - θ0)/Sn\] ≈ 1
>
>
>
> Khi xét tại n vô cực, Sn sẽ hội tụ về một fixed value nên coi như constant, nên ta có thể áp dụng tính chất Variance đưa nó ra.
>
>
>
> ⇔ Var\[Wn\]/(Sn)² ≈ 1
>
>
>
> ⇔ Var\[Wn\] ≈ (Sn)²
>
>
>
> ⇔ STD\[Wn\] ≈ Sn
>
>
>
> Như vậy, khi n lớn thì Sn chính là STD\[Wn\], nên khi "n chưa lớn", Sn chính là estimate của STD\[Wn\], và như vậy ta gọi nó là standard error của Wn. (1)
>
>
>
> ---
>
>
>
> Rồi, ở trên là nói Wn chung chung, miễn là có (Wn-θ0)/Sn → (d) n(0,1), còn ở đây nói riêng trường hợp khi Wn là MLE của θ0 ông Casella nói rằng lúc này: 1/√In(Wn) là **reasonable standard error** cho Wn. Vì sao vậ?
>
>
>
> Ý giáo sư Casella là vầy: Như đoạn trên, để xây dựng Wald test, ta phải kiếm được Wn, Sn thỏa (Wn-θ0)/Sn → (d) n(0,1)), và điều này hàm ý **hai thứ**:
>
>
>
> i) Sn là estimate của STD(Wn), mà ta gọi là standard error, cái này là vì lập luận ở (1) ở trên
>
>
>
> ii) và Wn và Sn phải thỏa (Wn-θ0)/Sn → (d) n(0,1))
>
>
>
> Như vậy ta phải **kiếm** **Wn sao cho standard error Sn của nó** (tức estimate ch STD(Wn)) phải thỏa (Wn-θ0)/Sn → (d) n(0,1)) chứ **không phải cứ dùng statistic bất kì nào rồi lấy cái standard error của nó ra** là được. Vì chưa chắc chúng đã thỏa (Wn-θ0)/Sn → (d) n(0,1)).
>
>
>
> Vậy thì nếu Wn là một MLE của θ, thì Sn có thể chọn cái gì đây: Gs Casella cho biết, đó chính là Sn = 1/√In(Wn).
>
>
>
> Vậy câu hỏi nên đặt ra là, **vì sao Sn** = **1/√In(Wn) lại là một estimate của STD(Wn)**, và **vì sao Sn này thỏa (Wn-θ0)/Sn → (d) n(0,1))**
>
>
>
> ---
>
>
>
> Câu trả lời là đây là dựa trên kết quả đã thảo luận ở 10.1.3. Như sau:
>
>
>
> Ta có định lí 10.1.12 (xem link) nói nếu Wn là MLE của τ(θ) thì cũng sẽ là estimator tiệm cận hiệu quả (asymptotically efficient), mà điều này thể hiện bởi phương sai tiệm cận của nó đặt CRLB:
>
>
>
> √n(Wn - τ(θ)) → n\[0, ν(θ)\], ν(θ) = \[τ'(θ)\]² / I1(θ))
>
>
>
> (I1(θ) là information number của sample size 1)
>
>
>
> Với τ(θ) = θ thì τ'(θ) = 1.
>
>
>
> Nên áp dụng vào đây, nơi ta đang có **Wn là estimator của θ0**, sẽ cho ta kết qủa sau:
>
>
>
>  √n(Wn - θ0) → (d) n(0, 1 / I1(θ0))
>
>
>
> Dùng Slusky theorem: √I1(θ0) →ᵖ √I1(θ0), ta có cái trên tương đương với:
>
>
>
> √I1(θ0) √n(Wn - θ0) → (d) √I1(θ0) × n(0, 1 / I1(θ0))
>
>
>
> .. ⇔ (Wn - θ0) / √(1/nI1(θ0)) → (d) n(0, 1)
>
>
>
> nI1(θ0) = 𝐈n(θ0) (dùng tính iid, cái này đã nói nhiều lần trước đây)
>
>
>
> ... ⇔ (Wn - θ0) / (1/√In(θ0)) → (d) n(0, 1) (AAA)
>
>
>
> ---
>
>
>
> Kết luận thứ nhất từ (AAA): Cho thấy khi n lớn, Var(Wn) ≈ 1/In(θ0)
>
>
>
> cũng là STD(Wn) ≈ √(1/In(θ0))
>
>
>
> Nên nếu ta dùng Wn thay cho θ0, thì √(1/In(Wn)) sẽ trở thành estimate của STD(Wn), chính là được gọi là standard error của Wn.
>
>
>
> Và Wn là MLE, tính chất tiệm cận hiệu quả còn ngầm cho ta một thứ nữa:
>
>
>
> Wn là consistent estimator của θ0, tức Wn →ᵖ θ0, giúp cho ta có STD^(Wn) = √(1/In(Wn)) sẽ →ᵖ √(1/In(θ0)), mang ý nghĩa là: Estimator (của STD(Wn), tức standard error) Sn = √(1/In(Wn)) sẽ là một consistent etimator cho STD(Wn)
>
>
>
> Tóm lại ta có:
>
>
>
> Nếu đặt Sn = 1/√In(Wn), thì Sn sẽ là một consistent estimator cho √(1/In(θ0)), mà cái này (khi n lớn) chính là STD(Wn). Nên theo định nghĩa standard error đã nói ở trên, Sn = 1/√In(Wn), là estimator của STD(Wn) nên cũng chính là standard error của Wn
>
>
>
> và ta cũng có Sn →ᵖ (1/√In(θ0)) ⇒ Sn / (1/√In(θ0)) →ᵖ 1
>
>
>
> ---
>
>
>
> Kết luận thứ hai từ (AAA):
>
>
>
> (Wn - θ0) / √(1/In(θ0)) → (d) n(0, 1)
>
>
>
> ⇔ \[(Wn - θ0) / Sn\] \[Sn / 1/√In(θ0)\] → (d) n(0, 1)
>
>
>
> và như vậy dùng Slusky và ta có:
>
>
>
> \[(Wn - θ0) / Sn\] \[Sn / 1/√In(θ0)\] → (d) n(0, 1) × 1 = n(0,1)
>
>
>
> Vậy \[(Wn - θ0) / Sn\] → (d) n(0,1). Cho thấy việc dùng Sn = 1/√In(Wn) thỏa điều kiện có thể dùng để xây dựng Wald test với Wn là MLE, giúp ta hiểu vì sao nói "1/√In(Wn) là reasonable standard error cho Wn"
>
>
>
> ---
>
>
>
> Và ý cuối cùng, ông Casella nói đại ý là ta cũng có thể dùng cách khác (alternatively), đó là dùng..:
>
>
>
> Sn = 1/√I^n(Wn) với I^n(Wn) = - \[∂²/∂θ² log L(θ|𝐗)\] | θ=Wn
>
>
>
> và cái này gọi là observed information number
>
>
>
> Là sao ta? Tại sao lại có thể dùng Sn này?
>
>
>
> Lí do là vì I^n(Wn) sẽ lại là một good estimate cho 𝐈n(Wn) (xem link tới theorem 10.1.6 giải thích rất kĩ rồi)
>
>
>
> nên 1/√I^n(Wn) cũng là good estimate cho 1/√In(θ0).

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác bản chất của Wald test, cách dùng định lý tiệm cận của MLE kết hợp với định lý Slutsky để chuẩn hóa bằng thông tin Fisher kỳ vọng và quan sát.
>
> **🟡 Minor issues**
>
> **1.** *"Var[(Wn - θ0)/Sn] ≈ 1 ... Khi xét tại n vô cực, Sn sẽ hội tụ về một fixed value nên coi như constant, nên ta có thể áp dụng tính chất Variance đưa nó ra. ⇔ Var[Wn]/(Sn)^2 ≈ 1"*
>
> Lập luận này mang tính trực giác ngược. Về mặt toán học, hội tụ phân phối Zn →d N(0,1) không tự động kéo theo hội tụ về phương sai Var(Zn) → 1 (cần điều kiện khả tích đều). Hơn nữa, logic chuẩn tắc là: ta đã có Sn là ước lượng nhất quán của STD(Wn) trước, từ đó mới áp dụng Slutsky để suy ra tỷ số tiến về N(0,1), chứ không phải vì tỷ số tiến về N(0,1) nên mới rút ra Sn ≈ STD(Wn).
>
> **2.** *"[(Wn - θ0) / Sn] [Sn / 1/√In(θ0)] → (d) n(0, 1) và như vậy dùng Slusky và ta có: [(Wn - θ0) / Sn] [Sn / 1/√In(θ0)] → (d) n(0, 1) × 1 = n(0,1) Vậy [(Wn - θ0) / Sn] → (d) n(0,1)."*
>
> Cách trình bày bước Slutsky bị ngược chiều đại số: ta đã biết An = (Wn - θ0)/(1/√In(θ0)) →d N(0,1) và Bn = Sn/(1/√In(θ0)) →p 1, thì áp dụng Slutsky cho phép chia An / Bn →d N(0,1)/1 = N(0,1), chứ không phải viết tích An = Xn * Bn rồi nhân thêm 1.
>
>
> **✓ Strengths**
> - Hiểu rất rõ cơ chế xây dựng Wald test và vai trò của phân phối tiệm cận chuẩn trong việc thiết lập miền bác bỏ với mức ý nghĩa tiệm cận alpha.
> - Chứng minh được tính tương đương tiệm cận khi thay θ0 bằng ước lượng MLE Wn trong thông tin Fisher nhờ tính nhất quán và định lý Slutsky.
> - Phân biệt rõ ràng giữa thông tin Fisher kỳ vọng In(Wn) và thông tin Fisher quan sát În(Wn).
>
> **💡 Deeper notes**
> - Định lý 10.1.12 đòi hỏi các điều kiện chính quy (regularity conditions) như miền xác định của mẫu không phụ thuộc tham số θ, θ0 nằm trong phần trong của không gian tham số, và hàm log-likelihood khả vi bậc ba.
> - Trong kiểm định Wald, sai số chuẩn Sn được ước lượng tại Wn (MLE không ràng buộc), khác với Score test (kiểm định Rao) ước lượng thông tin Fisher tại chính giá trị giả thiết θ0.

**🔗 See also:** [Variance of MLEs — overview of estimation via Fisher information](./101_point_estimation.md#node-iwgmm5t) · [Theorem 5.5.14 — statement](./55_convergence_concepts.md#node-32vkewg) · [Definition 10.1.11 — attaining the Cramér-Rao lower bound](./101_point_estimation.md#node-bgijdqy) · [Theorem 10.1.12 — statement and asymptotic normality](./101_point_estimation.md#node-n1mqtrr) · [Variance of MLEs — delta method variance approximation](./101_point_estimation.md#node-2mwxabg) · [Variance of MLEs — consistency of observed Fisher information](./101_point_estimation.md#node-cpdjv2x)

<br>

<a id="node-8xsav7v"></a>

###### Binomial tests — one-sided Wald test for proportion
<sub>Kiểm định nhị thức — kiểm định Wald một phía cho tỉ lệ</sub>

> ▶ **Video 1/3** bắt đầu ở note này (note 15/22) · [Video 2 ↓](#node-wzyceag) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/7wjci4qox6.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, ta áp dụng lí thuyết Wald test: Ôn lại nhanh, một cách khái quát, nếu ta có statistic Wn và standard error Sn của nó (là estimate của STD(Wn), và phải là consistent estimate của STD(Wn)) sao cho (Wn - θ0)/Sn → n(0,1), với θ0 là hypothesis value của θ, thì ta có thể dùng để xây dựng Wald test. Và nếu Wn là MLE thì Sn có thể chọn là 1/√In(Wn) hoặc 1/√în(Wn). (1)
>
>
>
> Vậy thì bài toán ở đây là ta có X1,...Xn là random sample \~ Bern(p). Và xem xét hai hypothesis: H0: p ≤ p0 vs H1: p &gt; p0 với 0 &lt; p0 &lt; 1. MLE của p là p̂ n = (Σi Xi)/n, chính là sample mean.
>
>
>
> Và vì nó là sample mean, nên theo CLT nói rằng với random sample Xi có mean μ, variance σ² thì: √n(X̄ - μ)/σ → n(0,1) (xem link)
>
>
>
> Áp dụng ở đây ta có population mean và variance là p và p(1-p) (mean của Bern(p) là p thì dễ rồi, còn variance Var(X) = EX² - (EX)² = \[1²P(X=1)+0²P(X=0)\] - p² = p - p² = p(1-p)), ta có:
>
>
>
> √n(p̂n - p)/√\[p(1-p)\] → (d) n(0,1)
>
>
>
> ⇔ (p̂n - p)/√\[p(1-p)\]/n → (d) n(0,1) (1)
>
>
>
> Thế thì theo lí thuyết, ta cần test có dạng (Wn-θ0)/Sn với Sn là consistent estimator của STD(Wn), vậy ở đây là gì:
>
>
>
> (1) cho biết khi n lớn Var{√n(p̂n - p)/√\[p(1-p)\]/n} ≈ 1
>
>
>
> Dùng Var(cX+d) = c² VarX, và ở đây p và √\[p(1-p)\]/n là constant đối với việc tính variance
>
>
>
> ⇔ Var(p̂n) / {\[p(1-p)\]/n} ≈ 1
>
>
>
> ⇔ Var(p̂n) ≈ \[p(1-p)\]/n
>
>
>
> Vậy \[p(1-p)\]/n là variance của p ̂n khi n lớn, tức √{p(1-p)\]/n} là std của p ̂n khi n lớn.
>
>
>
> Nhưng ở trường hợp này khi p̂n là sample mean, ta biết công thức của variance sample mean X̄: Var(X̄) = population varinace / n = σ²/n, do đó đây thật ra \[p(1-p)\]/n cũng chính (công thức chính xác của) Var(p̂n).
>
>
>
> Tóm lại Var(p̂n) = \[p(1-p)\]/n ⇒ STD(p̂n) = √{\[p(1-p)\]/n }
>
>
>
> Nên và ta không biết p, nên dùng chính MLE của p, là p ̂n, để estimate cho p, thế chỗ của p trong công thức trên, để được:
>
>
>
> √{\[p ̂n(1-p ̂n)\]/n}, thì cái này đương nhiên cũng là estimate của standard deviation của p ̂n, nên nó chính là standard error của p ̂n
>
>
>
> Hơn nữa, như sách nói, bài tập 5.32 đã chứng minh √{\[p ̂n(1-p ̂n)\]/n} →ᵖ √{\[p (1-p )\]/n} do đó √{\[p ̂n(1-p ̂n)\]/n} là consistent estimator của STD(p ̂n).
>
>
>
> Như vậy đã đủ hết các điều kiện mà ta nhắc lại ở (1), tức là với Wn = p ̂n, Sn = √{\[p ̂n(1-p ̂n)\]/n}, θ0 = p0, ta có (Wn - θ0)/Sn → n(0,1), nên có thể xây dựng Wald test: Vì đây là one-side test với H0: p &lt; p0 nên test rule sẽ là: reject H0 nếu test statistic lớn quá, lớn hơn threshold nào đó:
>
>
>
> Test rule: Reject H0 nếu Zn = (p ̂n - p0)/ √{\[p ̂n(1-p ̂n)\]/n} ≥ threshold
>
>
>
> Và để có test level tiệm cận α thì threshold này chính là z\_α. Khi đó:
>
>
>
> khi n → ∞, (p ̂n - p0)/ √{\[p ̂n(1-p ̂n)\]/n} → (d) Z \~ n(0,1)
>
>
>
> nên sup\_{p≤p0} P_p((p ̂n - p0)/ √{\[p ̂n(1-p ̂n)\]/n} ≥ z\_α) → sup\_{p≤p0} P(Z ≥ z\_α) = P(Z ≥ z\_α) = α
>
>
>
> ---
>
>
>
> Và gs nói ta cũng có thể dễ dàng check để thấy cái Sn = √{\[p ̂n(1-p ̂n)\]/n} chính là 𝐈n(p̂n) (để từ đó thấy nó chính là 1/In(Wn) mà lí thuyết (1) nói). Check như sau:
>
>
>
> Công thức của 𝐈n(θ) là -E\_θ\[∂²/∂θ² log L(θ|𝐗)\]
>
>
>
> Ở đây 𝐈n(p) là -E_p\[∂²/∂p² log L(p|𝐗)\]
>
>
>
> L(p|𝐗) = f(𝐗|p) = Πi f(Xi|p) (tính iid và định nghĩa của Likelihood)
>
>
>
> = Πi (p^Xi)(1-p)^(1-Xi) (pmf của Bern(p): P(X=x) = p ^x(1-p)^(1-x))
>
>
>
> ⇒ log L(p|𝐗) = log Πi (p^Xi)(1-p)^(1-Xi)
>
>
>
> = Σi \[log (p^Xi)(1-p)^(1-Xi)\]
>
>
>
> = Σi \[log (p^Xi) + log (1-p)^(1-Xi)\]
>
>
>
> = Σi \[Xi log(p) + (1-Xi) log (1-p)\]
>
>
>
> = log(p) Σi Xi + log (1-p) Σi (1-Xi)
>
>
>
> = log(p) ΣiXi + log (1-p) (n-Σi Xi)
>
>
>
> ⇒ ∂²/∂p² log L(p|𝐗) = ∂/∂p \[∂/∂p L(p|𝐗)\]
>
>
>
> = ∂/∂p \[∂/∂p (log(p) ΣiXi + log (1-p) (n-Σi Xi))\]
>
>
>
> = ∂/∂p \[(1/p) ΣiXi - \[1/(1-p)\] (n-ΣiXi))\]
>
>
>
> = ∂/∂p \[(1/p) ΣiXi - \[1/(1-p)\] (n-ΣiXi))\]
>
>
>
> = (-1/p²) ΣiXi - \[1/(1-p)²\] (n-ΣiXi))\]
>
>
>
> = (-1/p²) ΣiXi - \[1/(1-p)²\] (n-ΣiXi)
>
>
>
> ⇒ E_p\[∂²/∂p² log L(p|𝐗)\] = E_p{(-1/p²) ΣiXi - \[1/(1-p)²\] (n-ΣiXi)}
>
>
>
> = E_p{(-1/p²) ΣiXi} - E_p{\[1/(1-p)²\] (n-ΣiXi)}
>
>
>
> = (-1/p²) E_p{ΣiXi} - \[1/(1-p)²\] E_p{(n-ΣiXi)}
>
>
>
> = (-1/p²) Σi E_p{Xi} - \[1/(1-p)²\] \[E_p{n} - E_p{ΣiXi)}
>
>
>
> = (-1/p²) Σi E_p{Xi} - \[1/(1-p)²\] \[E_p{n} - Σi E_p{Xi)}
>
>
>
> = (-1/p²) Σi p - \[1/(1-p)²\] (n - Σi p)
>
>
>
> = (-1/p²) np - \[1/(1-p)²\] (n - np)
>
>
>
> = (-1/p²) np - \[1/(1-p)²\] (n(1 - p))
>
>
>
> = (-1/p) n - \[1/(1-p)\] (n)
>
>
>
> = (-n(1-p) - np)/\[p(1-p)\]
>
>
>
> = (-n + np - np)/\[p(1-p)\]
>
>
>
> = -n/\[p(1-p)\]
>
>
>
> Vậy 𝐈n(p) = -E_p\[∂²/∂p² log L(p|𝐗)\] = n/\[p(1-p)\]
>
>
>
>  ⇒ 1/In(p̂n) = \[p̂n(1-p̂n)\]/n chứng minh xong Sn = √{\[p̂n(1-p̂n)\]/n} chính là 1/√In(p)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=UmyowzIGpGE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu bài sâu sắc và tự diễn giải, tính toán chi tiết Fisher Information chuẩn xác để khớp với công thức sách giáo khoa.
>
> **🟡 Minor issues**
>
> **1.** *"Hơn nữa, như sách nói, bài tập 5.32 đã chứng minh √{\[p ̂n(1-p ̂n)\]/n} →ᵖ √{\[p (1-p )\]/n}"*
>
> Cả hai đại lượng đều tiến về 0 khi n → ∞, nên phát biểu chuẩn xác của sách là tỉ số σn / Sn hội tụ theo xác suất về 1 (tức Sn/σn →ᵖ 1), hoặc viết dưới dạng phương sai không chứa mẫu n: p̂n(1 - p̂n) →ᵖ p(1 - p).
>
> **2.** *"nên sup_{p≤p0} P_p((p ̂n - p0)/ √{\[p ̂n(1-p ̂n)\]/n} ≥ z_α) → sup_{p≤p0} P(Z ≥ z_α) = P(Z ≥ z_α) = α"*
>
> Ký hiệu có phần giản lược: biến ngẫu nhiên giới hạn Z ~ N(0, 1) chỉ đạt được tại điểm biên p = p0. Với các điểm p < p0 thì đại lượng (p̂n - p0)/Sn sẽ phân kỳ về -∞ (xác suất reject tiến về 0). Do đó supremum theo p ≤ p0 đạt tại p = p0 và có giới hạn bằng α.
>
>
> **✓ Strengths**
> - Tự lực biến đổi đạo hàm và kỳ vọng để tính toán Fisher Information In(p) của phân phối Bernoulli rất chính xác và chi tiết.
> - Nắm vững bản chất liên hệ giữa độ lệch chuẩn mẫu, standard error và nghịch đảo căn bậc hai của thông tin Fisher trong kiểm định Wald.
>
> **💡 Deeper notes**
> - Trong kiểm định tỷ lệ Bernoulli (large-sample binomial test), ngoài Wald test dùng Sn = √[p̂n(1 - p̂n)/n], người ta còn thường dùng Score test (hoặc Rao test) thay Sn bằng σ0 = √[p0(1 - p0)/n] dưới giả thuyết H0; sách có nhắc đến 'alternative estimate of σn' ở câu cuối chính là hướng đi này.

**🔗 See also:** [Theorem 5.5.14 — statement](./55_convergence_concepts.md#node-32vkewg) · [Score test — application to binomial proportion](#node-3qjyz3i) · [Binomial comparison — wald interval versus score interval](./104_interval_estimation.md#node-67eu3ou)

<br>

<a id="node-c96epf4"></a>

###### Binomial tests — two-sided test and standard error choices
<sub>Kiểm định nhị thức — kiểm định hai phía và lựa chọn sai số chuẩn</sub>

<p align="center"><kbd><img src="assets/5uy6vmgzv96.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này ý là, nếu là bài toán two-sided test: H0: p = p0 vs H1: p ≠ p0 với 0 &lt; p0 &lt; 1. Thì cách làm trên vẫn được, nhưng còn có cách khác:
>
>
>
> Để thấy nó khác nên nhắc lại cách trước trước:
>
>
>
> Là dùng statistic Wn, Sn có (Wn - θ0)/Sn → (d) n(0,1) với Sn là standard error, consistent estimator của STD(Wn), để rồi khi Wn là MLE của θ ta có thể dùng Sn = 1/√In(Wn) hay 1/√în(Wn).
>
>
>
> Và trong note trước Sn = √{\[p̂n(1-p̂n)\]/n}.
>
>
>
> Thế thì nếu qua bài toán 2-sided hypothesis này, ta vẫn có thể dùng test rule này, tức: 
>
>
>
> Reject H0 khi test statistic là (p̂n - p0) / √{\[p̂n(1-p̂n)\]/n} cách xa một threshold nào đó: |(p̂n - p0) / √{\[p̂n(1-p̂n)\]/n}| &gt; threshold c nào đó.
>
>
>
> Từ đó, dựa trên việc (p̂n - p0) / √{\[p̂n(1-p̂n)\]/n} → (d) Z \~ n(0,1), ta sẽ chọn c = z\_α/2, giúp có test với level tiệm cận α.
>
>
>
> **Cơ sở lí thuyết của cái này là do Wn là MLE**, nên có tính **tiệm cận hiệu quả**: 
>
>
>
> √n(Wn - p) → n(0, 1/I1(θ))
>
>
>
> nên khi n lớn, Var(√n(Wn-p)) ≈ 1/I1(θ) ⇔ Var(Wn) = 1/n I1(θ) = 1/In(θ). 
>
>
>
> Và vì vậy 1/In(p) là phương sai của của Wn khi n lớn vô cùng 
>
>
>
> Do đó cho nên ta cũng có thể được phép coi nó là phương sai Wn n lớn) và như vậy **thay θ bởi Wn**, thì 1/In(p) sẽ là estimate của Var(Wn), 1/√In(Wn) là **estimate của STD(Wn).**
>
>
>
> Thêm nữa, √n(Wn - p) → n(0, 1/I1(θ)) thì √I1(θ)√n(Wn - p) → √I1(θ) × n(0, 1/I1(θ)) ⇔ √I1(θ)√n(Wn - p) → n(0,1) ⇔ (Wn - p) / (1/√In(θ)) → n(0,1) ⇔ (Wn - p) / STD(Wn) → n(0,1).
>
>
>
> Nhưng vì 1/√In(Wn) là consitent estimate của STD(Wn) = 1/√In(θ) nên theo Slusky:
>
>
>
> \[(Wn - p) / STD(Wn)\] × STD(Wn) / \[estimate của STD(Wn)\] → n(0,1) × 1
>
>
>
> \[(Wn - p) / \[estimate của STD(Wn)\]\] → n(0,1) 
>
>
>
> chính là \[(Wn - p) / \[1/√In(Wn)\] → n(0,1) 
>
>
>
> Đây là lí thuyết của **Wald** **test**, là kiếm cái test statistic có tính (Wn - θ) / Sn → (d) n(0,1), với **Sn là estimate của STD(Wn)**, nên gọi là **standard error** của Wn, và ở đây có thể dùng 1/√In(Wn) hoặc 1/√în(Wn)
>
>
>
> ---
>
>
>
> Còn cách thứ hai nói ở đây, lại không phải là dựa trên cơ sở lí thuyết trên
>
>
>
> Còn cách khác đơn giản là: vì under H0, thì Var(p̂n) chính là p0(1-p0)/n, nên theo thuần túy CLT, là định lý nói rằng:
>
>
>
> Với sample X1,...Xn có EX = μ, Var(X) = σ² &lt; ∞ thì ta sẽ có: √n(X̄ - μ)/ σ → (d) n(0,1) 
>
>
>
> do đó ở đây dưới giả định H0: thì sample có true mean là p0 và variance là p0(1-p0), STD là √p0(1-p0) nên: 
>
>
>
> √n(p̂n - p0)/√p0(1-p0) → (d) n(0,1) 
>
>
>
> nên ta khỏi cần phải mượn Sn =  √{\[p̂n(1-p̂n)\]/n} như cách ở trên làm gì nữa, mà chỉ việc dùng test statistic là √n(p̂n - p0)/√p0(1-p0), từ đó test rule là: Reject H0 nếu |√n(p̂n - p0)/√p0(1-p0)| ≥  z\_α/2
>
>
>
> ---
>
>
>
> Tóm lại, hai cách **khác nhau ở cái test statistic** (còn threshold đều là z\_α/2):
>
>
>
> Cách 1: Test statistic là |(p̂n - p0) / √{\[p̂n(1-p̂n)\]/n}|, tức là bỏ observed value 𝐗 = 𝐱, tính ra giá trị của cái cục này rồi so với z\_α/2, nếu lớn hơn thì reject H0
>
>
>
> Cách 2: Test statistic là |√n(p̂n - p0)/√p0(1-p0)|, đồng nghĩa khỏe hơn, không cần phải tính √{\[p̂n(1-p̂n)\]/n} rườm ra. Và cũng là tính giá trị của nó với 𝐗 = 𝐱 rồi so với z\_α/2
>
>
>
> ---
>
>
>
>  Vậy khúc cuối nói đại ý là nếu có hai cách thì cách nào nên dùng Câu trả lời là tùy, vì power function của chúng cross nhau nên có khi cách này tốt hơn có khi cách kia tốt hơn

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm bắt bản chất sự khác biệt giữa Wald test (dùng ước lượng sai số chuẩn cắm p_hat) và Score test/CLT trực tiếp dưới H0 (dùng p0 trong mẫu số), cũng như tính chất giao nhau của hàm lực lượng kiểm định (power function).
>
> **🟡 Minor issues**
>
> **1.** *"nên theo Slusky"*
>
> Lỗi chính tả tên nhà toán học Slutsky (Slutsky's theorem).
>
> **2.** *"nên khi n lớn, Var(√n(Wn-p)) ≈ 1/I1(θ) ⇔ Var(Wn) = 1/n I1(θ) = 1/In(θ)"*
>
> Cần lưu ý về mặt thuật ngữ: đây là 'phương sai tiệm cận' (asymptotic variance) chứ không nhất thiết là phương sai mẫu hữu hạn của MLE trong trường hợp tổng quát (dù đối với tỷ lệ mẫu của Bernoulli thì nó trùng khớp).
>
>
> **✓ Strengths**
> - Hiểu rất rõ cơ chế lý thuyết của Wald test: dùng tính tiệm cận của MLE kết hợp bổ đề Slutsky để chuẩn hóa bằng ước lượng sai số chuẩn Sn.
> - Phân biệt chính xác kiểm định thay thế (score-type test) trong bài: dưới H0, tham số p = p0 đã biết nên dùng trực tiếp CLT mà không cần xấp xỉ mẫu số qua Slutsky.
> - Nắm đúng lý do tại sao không có kiểm định nào vượt trội hoàn toàn: hai đường hàm lực lượng (power function) cắt nhau trên không gian tham số.
>
> **💡 Deeper notes**
> - Cách 1 (dùng p_hat ở mẫu số) chính là Wald test, còn Cách 2 (dùng p0 ở mẫu số) thực chất là Rao's Score test (hoặc LM test) cho phân phối Bernoulli.
> - Trong thống kê thực hành cho bài toán 1-sample proportion test, Cách 2 thường được ưu tiên hơn (cho kiểm định giả thuyết) vì kiểm soát sai lầm loại I tốt hơn ở cỡ mẫu vừa và nhỏ, trong khi Cách 1 thường dùng để lập khoảng tin cậy (Wald confidence interval).

**🔗 See also:** [Theorem 5.5.14 — statement](./55_convergence_concepts.md#node-32vkewg)

<br>

<a id="node-ebeglx6"></a>

###### Binomial tests — role of continuity correction
<sub>Kiểm định nhị thức — vai trò của hiệu chỉnh liên tục</sub>

<p align="center"><kbd><img src="assets/5v0abomn2fc.png" width="80%"></kbd></p>

> [!NOTE]
> (Quay lại ý này sau)

<br>

<a id="node-wzyceag"></a>

###### Score test — definition and zero mean of score statistic
<sub>Kiểm định Score — định nghĩa và kỳ vọng bằng không của hàm điểm</sub>

> ▶ **Video 2/3** bắt đầu ở note này (note 18/22) · [↑ Video 1](#node-8xsav7v) · [Video 3 ↓](#node-h69718k) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/kh6h6brsed9.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này gs nói về một loại large-sample test tên là Score test, với score statistic là:
>
>
>
> S(θ) = ∂/∂θ log f(𝐗|θ) = ∂/∂θ log L(θ|𝐗)
>
>
>
> ---
>
>
>
> Vì sao E\_θ(S(θ)) = 0 với mọi θ. Chú ý cái này là điểm rất dễ lú.
>
>
>
> Làm từng bước, đầu tiên hãy xem kĩ hàm g(𝐱, θ) = ∂/∂θ log f(𝐱|θ):
>
>
>
> đạo hàm của hàm log f(𝐱|θ) = log L(θ|𝐱) đối với θ, sẽ là một hàm theo θ.
>
>
>
> nên g vẫn là hàm theo θ: nên phải sửa lại là g(𝐱, θ)
>
>
>
> và áp hàm này lên random sample 𝐗 ta có random variable S(θ) = g(𝐗, θ).
>
>
>
> Vậy thì S(θ)|θ=10, tức S(10) có phải là random variable không. Vẫn là random variable, có được bởi việc áp hàm g(𝐱, 10) lên random sample 𝐗. Và S(5), S(100) vẫn vậy, là random variable.
>
>
>
> Giờ nói tới kì vọng của S(10), theo LOTUS (ôn nhanh LOTUS (xem link): Ta có X \~ fX(x), và Y = g(X), thì LOTUS cho phép tính EY = Eg(X) = ∫g(x)fX(x)dx)
>
>
>
> Theo đó:
>
>
>
> E\[S(10)\] = ∫g(𝐱,10)f(𝐱|θ)d𝐱
>
>
>
> Tới đây, ta sẽ thây g(𝐱,10) vào, nhưng cần cẩn thận hai thứ:
>
>
>
> i) g(𝐱, θ) theo định nghĩa ở trên ta vừa nói là hàm này: g(𝐱, θ) = ∂/∂θ log f(𝐱|θ), là một hàm theo θ có được khi đạo hàm hàm log f đối với θ. Nên g(𝐱, 10) là giá trị của hàm số g(𝐱, θ) này tại θ = 10, tức g(𝐱, θ)|θ=10, và nó cũng là \[∂/∂θ log f(𝐱|θ)\]|θ=10. Sẽ là hoàn toàn sai nếu ghi là ∂/∂θ log f(𝐱|10), vì lúc này nó lại là đạo hàm của hàm số log f(𝐱|10) theo θ, và cái này bằng 0 vì hàm log f(𝐱|10) không còn phụ thuộc θ nữa.
>
>
>
> ii) θ trong g(𝐱, θ) = ∂/∂θ log f(𝐱|θ) chỉ là dummies variable. Nó đang đóng vai trò y như h(u) = u² vậy, tức là ta có thể thay bằng v, s gì cũng được: h(s) = s², h(v) = v² mà vẫn không thay đổi bản chất định nghĩa hàm h.
>
>
>
> Tương tự, nếu gọi / đặt tên tham số là θ thì ta có hàm log f(𝐱|θ), và đạo hàm là ∂/∂u log f(𝐱|θ). Đặt tên tham số là ω thì ta có hàm log f(𝐱|ω), và đạo hàm là ∂/∂ω log f(𝐱|ω).
>
>
>
> Do đó ta dùng chữ khác thay cho θ cũng không thay đổi bản chất hàm g: g(𝐱, u) = ∂/∂u log f(𝐱|u), vẫn mang bản chất là lấy đạo hàm của hàm log likelihood của tham số của population theo tham số đó.
>
>
>
> Mục đích của bước này là, để khi ta thay vào tích phân, nơi có sẵn f(𝐱|θ) đứng ở đó, thì không bị trùng tên biến. Vì θ trong f(𝐱|θ) mang ý nghĩa khác: là giá trị thật của tham số, không phải là dummies variable.
>
>
>
> Tóm lại ta sẽ thay g(𝐱, 10) = \[∂/∂u log f(𝐱|u)\]|u=10
>
>
>
> (ở trên) = ∫ \[\[∂/∂u log f(𝐱|u)\]|u=10\] f(𝐱|θ)d𝐱
>
>
>
> ---
>
>
>
> Tới đây, vì ∂/∂u log f(𝐱|u) theo chain rule, = (1/f(𝐱|u)) . ∂/∂u f(𝐱|u), nên:
>
>
>
> \[∂/∂u log f(𝐱|u)\]|u=10 = \[(1/f(𝐱|u)) . ∂/∂u f(𝐱|u)\]|u=10
>
>
>
> và ta có thể thay số 10 vào cái chữ u của 1/f(𝐱|u) (vì nó đã không còn đạo hàm nữa), để có: (1/f(𝐱|10)) . \[∂/∂u f(𝐱|u)\]|u=10
>
>
>
> ---
>
> nên đẳng thức tiếp tục bằng:
>
>
>
> ...= ∫ (1/f(𝐱|10)) × \[∂/∂u f(𝐱|u)\]|u=10 × f(𝐱|θ)d𝐱
>
>
>
> = ∫ \[∂/∂u f(𝐱|u)\]|u=10 × f(𝐱|θ) / f(𝐱|10) d𝐱 (1)
>
>
>
> Tới đây ta sẽ thấy rõ: **chỉ khi giá trị thật sự của population parameter θ** **là 10 thì cái kết quả trên mới trở thành**:
>
>
>
> = ∫ \[∂/∂u f(𝐱|u)\]|u=10 × f(𝐱|10) / f(𝐱|10) d𝐱
>
>
>
> = ∫ \[∂/∂u f(𝐱|u)\]|u=10 d𝐱
>
>
>
> = \[∂/∂u ∫ f(𝐱|u) d𝐱\] | u=10
>
>
>
> = \[∂/∂u (1)\] | u=10
>
>
>
> = 0 | u=10
>
>
>
> tới đây u=10 không còn ý nghĩa gì nữa.
>
>
>
> = 0
>
>
>
> ---
>
>
>
> Như vậy, mean của S(10) = 0 khi và chỉ khi θ = 10, tương tự mean của S(5) = 0 khi và chỉ khi θ = 5.
>
>
>
> Và như vậy E\[S(θ)\] chỉ bằng 0 khi và chỉ khi true distribution là θ (2)
>
>
>
> Hơn nữa, nhìn lại công thức E\[S(10)\] = ∫ \[∂/∂u f(𝐱|u)\]|u=10 × f(𝐱|θ) / f(𝐱|10) d𝐱 ở trên, ta thấy nếu chưa biết θ thì đây vẫn là kết quả phụ thuộc / chứa θ, do đó ta ghi là E\_θ\[S(10)\] để biểu thị ý nghĩa này.
>
>
>
> Và như vậy kết hợp ý (2) nói trên ta hiểu E_10\[S(10)\] = 0, E_5\[S(5)\] = 0, ...và E\_θ\[S(θ)\] với mọi θ chính là như vậy. Nhưng E_10\[S(5)\], E_10\[S(1 tỷ)\] thì chưa chắc bằng 0.
>
>
>
> Do đó cái chỗ nói E\_θ\[S(θ)\] với mọi θ rất dễ gây lú lẫn. Nhưng hiểu được rồi ta sẽ hiểu ý sau của giáo sư Casella khi nói: Under H0 (dưới giả định giá trị thật θ là θ0) thì mean của S(θ0) bằng 0. Nhờ đoạn trên ta hiểu điều này là đương nhiên: Vì chỉ khi θ = θ0, thì mean của S(θ0) mới là E\_θ0(S(θ0)), và cái này mới bằng 0.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=RBcsZYaHM-Q)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú xuất sắc, bóc tách rất sâu sắc và chính xác bản chất toán học của Score statistic và ký hiệu kỳ vọng $E_\theta[S(\theta)] = 0$. Người học đã giải quyết triệt để sự nhập nhằng giữa biến hình thức (dummy variable) và tham số thật sinh dữ liệu.
>
> **🟡 Minor issues**
>
> **1.** *"Tương tự, nếu gọi / đặt tên tham số là θ thì ta có hàm log f(𝐱|θ), và đạo hàm là ∂/∂u log f(𝐱|θ)."*
>
> Lỗi gõ phím nhỏ (typo): Khi đặt tên tham số là $\theta$ thì đạo hàm phải là $\partial/\partial\theta \log f(\mathbf{x}|\theta)$, bạn vô tình viết nhầm thành $\partial/\partial u$ trước khi chính thức đổi biến sang $u$ ở câu tiếp theo.
>
> **2.** *"= [∂/∂u ∫ f(𝐱|u) d𝐱] | u=10"*
>
> Việc hoán đổi thứ tự giữa dấu tích phân và đạo hàm (đưa $\partial/\partial u$ ra ngoài dấu tích phân) ngầm thừa nhận các điều kiện chính quy (regularity conditions, ví dụ miền giá trị của $\mathbf{X}$ không phụ thuộc vào $\theta$). Bạn nên lưu ý điều kiện này.
>
>
> **✓ Strengths**
> - Phân biệt rất rõ ràng giữa hàm số toán học, biến ngẫu nhiên và việc thế giá trị cụ thể vào hàm trước hay sau khi đạo hàm.
> - Làm rõ được sự khác nhau căn bản giữa biến lấy đạo hàm (dummy variable) và giá trị tham số thực của phân phối dùng để tính tích phân kỳ vọng.
> - Giải thích chuẩn xác lý do vì sao $E_\theta[S(\theta)] = 0$ với mọi $\theta$, nhưng $E_{\theta}[S(\theta_0)]$ chỉ bằng 0 khi $\theta = \theta_0$ (dưới $H_0$).
>
> **💡 Deeper notes**
> - Khẳng định 'mean của S(10) = 0 khi và chỉ khi $\theta = 10$' về mặt toán học đòi hỏi thêm điều kiện mô hình định danh được (identifiable) và hàm score đơn ánh theo kỳ vọng; tuy nhiên trong ngữ cảnh trực giác thống kê thông thường, cách hiểu này là hoàn toàn hợp lý.
> - Hoán đổi đạo hàm và tích phân $\int \frac{\partial}{\partial \theta} f(\mathbf{x}|\theta) d\mathbf{x} = \frac{\partial}{\partial \theta} \int f(\mathbf{x}|\theta) d\mathbf{x}$ là một trong những điều kiện chính quy Cramér-Rao cốt lõi, không áp dụng được cho các phân phối có support phụ thuộc tham số như Uniform$(0, \theta)$.

**🔗 See also:** [Definition 2.2.1 — definition and LOTUS formula](./22_expected_value.md#node-p3585vu) · [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](./73_methods_of_evaluating_estimators.md#node-sttybm4) · [Score intervals — definition and asymptotic normality](./104_interval_estimation.md#node-k8b5j5h) · [CRLB calculation — meaning: fisher information and information inequality](./73_methods_of_evaluating_estimators.md#node-ihoar4m)

<br>

<a id="node-xudioev"></a>

###### Score test — variance and asymptotic normality of score statistic
<sub>Kiểm định Score — phương sai và tính chuẩn tiệm cận của hàm điểm</sub>

<p align="center"><kbd><img src="assets/6qqwq5kgn66.png" width="80%"></kbd></p>

> [!NOTE]
> Note trước ta đã qua được chỗ dễ gây lú nhất.
>
>
>
> Nay xét Var\_θ\[S(θ)\]
>
>
>
> dùng công thức variance VarX = E\[X²\] - (EX)², ta có:
>
>
>
> Var\_θ\[S(θ)\]
>
>
>
> = E\_θ\[S(θ)²\] - (E\_θ\[S(θ)\])²
>
>
>
> = E\_θ\[S(θ)²\] (do E\_θ\[S(θ)\] = 0 với mọi θ như đã hiểu ở note trước)
>
>
>
> = E\_θ\[(∂/∂θ log L(θ|𝐗))²\]. Và theo Lemma 7.3.11, cái này chính là -E\_θ\[∂²/∂θ² log f(𝐗|θ)\], cũng là 𝐈n(θ) (information number of sample size n)
>
>
>
> Rồi, như vậy. Nếu đặt Z_S = S(θ0) / √In(θ0) thì dưới giả định H0:
>
>
>
> E\_θ0(Z_S) = E\_θ0\[S(θ0) / √In(θ0)\]
>
>
>
> = E\_θ0\[S(θ0)\] / √In(θ0) (dùng tính linearity của kì vọng)
>
>
>
> = 0 / √In(θ0) = 0
>
>
>
> Var\_θ0(Z_S) = Var\_θ0(S(θ0) / √In(θ0))
>
>
>
> = Var\_θ0(S(θ0)) / 𝐈n(θ0) (dùng tính Var(cX) = c²Var(X))
>
>
>
> = 𝐈n(θ0)/In(θ0) = 1
>
>
>
> ---
>
>
>
> Vậy theo 10.1.12 nói rằng Z_S → n(0,1) là sao?
>
>
>
> Phân tích S(θ) chút xíu:
>
>
>
> S(θ) = ∂/∂θ log L(θ|𝐗) = ∂/∂θ log f(𝐗|θ) (chỉ là d=lôi lại định nghĩa S(θ)
>
>
>
> = ∂/∂θ log Πi f(Xi|θ)
>
>
>
> = ∂/∂θ Σi log f(Xi|θ)
>
>
>
> = Σi ∂/∂θ log f(Xi|θ)
>
>
>
> Nên S(θ0) = \[Σi ∂/∂θ log f(Xi|θ)\]θ=θ0
>
>
>
> = Σi \[∂/∂θ log f(Xi|θ)\]θ=θ0
>
>
>
> Đặt Yi = \[∂/∂θ log f(Xi|θ)\]θ=θ0, ta có S0 = Σi Yi
>
>
>
> Xét ∂/∂θ log f(Xi|θ) = (1/f(Xi|θ)) ∂/∂θ f(Xi|θ) (chain rule)
>
>
>
> Nên Yi = \[∂/∂θ log f(Xi|θ)\]θ=θ0 = {(1/f(Xi|θ)) ∂/∂θ f(Xi|θ) }|θ=θ0
>
>
>
> ⇔ Yi = {(1/f(Xi|θ0)) ∂/∂θ f(Xi|θ) }|θ=θ0
>
>
>
> ⇔ Yi = \[∂/∂θ f(Xi|θ)\]|θ=θ0 / f(Xi|θ0)
>
>
>
> Lấy kì vọng theo LOTUS: E\_θ0(Yi) = ∫ {\[∂/∂θ f(xi|θ)\]|θ=θ0 / f(xi|θ0)} f(xi|θ0) dxi
>
>
>
>  = ∫ {\[∂/∂θ f(xi|θ)\]|θ=θ0 dxi
>
>
>
>  = (∂/∂θ ∫f(xi|θ) dxi) |θ=θ0
>
>
>
>  = (∂/∂θ (1) |θ=θ0
>
>
>
>  = 0 |θ=θ0
>
>
>
> = 0
>
>
>
> Vậy E\_θ0(Yi) = 0 với mọi i
>
>
>
> Var\_θ0(Yi) = E\_θ0(Yi²) - \[E\_θ0(Yi)\]² = E\_θ0(Yi²)
>
>
>
> = ∫ {\[∂/∂θ f(xi|θ)\]|θ=θ0 / f(xi|θ0)}²  f(xi|θ0) dxi
>
>
>
> = ∫ \[\[∂/∂θ f(xi|θ)\]|θ=θ0\]² / \[f(xi|θ0)\]² × f(xi|θ0) dxi
>
>
>
> = ∫ \[\[∂/∂θ f(xi|θ)\]|θ=θ0\]² / \[f(xi|θ0)\] dxi
>
>
>
> = ∫ \[\[∂/∂θ f(xi|θ)\]|θ=θ0\]² / \[f(xi|θ0)\] dxi (1) 
>
>
>
> ---
>
>
>
> Tới đây nếu biến đổi tiếp để cho ra I1(θ) thì hơi rối ta sẽ nhìn lại định nghĩa của I1(θ) = E\_θ\[(∂/∂θ log f(Xi|θ))² \], và triển khai ra để cho thấy nó chính là kết quả trên (1):
>
>
>
> Dùng LOTUS triển khai ra:
>
>
>
> I1(θ) = E\_θ\[(∂/∂θ log f(Xi|θ))²\] = ∫ (∂/∂θ log f(xi|θ))² f(xi|θ) dxi
>
>
>
> ⇔ I1(θ) = ∫ \[(1/f(xi|θ)) ∂/∂θ f(xi|θ)\]² f(xi|θ) dxi
>
>
>
> ⇔ I1(θ) = ∫ \[\[∂/∂θ f(xi|θ)\]² / f(xi|θ) dxi
>
>
>
> Vậy ⇔ I1(θ0) = ∫ \[\[∂/∂θ f(xi|θ)\]² / f(xi|θ) dxi |θ=θ0
>
>
>
> = ∫ \[\[∂/∂θ f(xi|θ)|θ=θ0\]² / f(xi|θ0) dxi  → ta thấy nó chính là (1)
>
>
>
> ---
>
>
>
> Vậy Var\_θ0(Yi) = I1(θ0)
>
>
>
> E\_θ0(Yi) = 0
>
>
>
> Gọi Sample mean Ybar = (Σi Yi)/n 
>
>
>
> Theo CLT: √n(Ybar - E\_θ0(Yi)) / √Var\_θ0(Yi) → (d) n(0,1)
>
>
>
> tức là √n(Ybar) /  √I1(θ0) → (d) n(0,1)
>
>
>
>
>
> Mà √n(Ybar) / √I1(θ0) là cái gì, thế công thức Yi vào lại:
>
>
>
> Ybar = (Σi Yi)/n  = S0/n
>
>
>
> Như vậy ta có √n(S0/n) /  √I1(θ0) → (d) n(0,1)
>
>
>
> ⇔ (S0/√n√I1(θ0) → (d) n(0,1)
>
>
>
> ⇔ (S0/√nI1(θ0) → (d) n(0,1)
>
>
>
> ⇔ (S0/√In(θ0) → (d) n(0,1)
>
>
>
> Vế trái chính là Z_S, vậy ta chứng minh xong Z_S → (d) n(0,1)
>
>
>
> ---
>
>
>
> Và khi đã có Z_S → (d) n(0,1), ta có thể dùng nó để tạo large sample test cho bài toán two-sides test, như đã làm nhiều lần: Reject H0 khi |Z_S| lớn hơn mốc nào đó 
>
>
>
> Để rồi nếu chọn mốc này là z\_α/2, là giá trị của normal(0,1) sao cho P(Z ≥ z\_α/2) = α/2 và P(Z ≤ -z\_α/2) = α/2 ta sẽ có level của cái test này như sau:
>
>
>
> sup\_Θ0 P\_θ(Reject H0) = sup\_θ=θ0 P\_θ(Reject H0)
>
>
>
>  = P\_θ0(Reject H0)
>
>
>
>  = P\_θ0(|Z_S| ≥ z\_α/2)
>
>
>
>  = P\_θ0(Z_S ≥ z\_α/2 or Z_S ≤ -z\_α/2)
>
>
>
>  = P\_θ0(Z_S ≥ z\_α/2) + P\_θ0(Z_S ≤ -z\_α/2)
>
>
>
> Và vì khi n → ∞ thì Z_S → (d) n(0,1) nên:
>
>
>
> sup\_Θ0 P\_θ(Reject H0) → P\_θ0(Z ≥ z\_α/2) + P\_θ0(Z ≤ -z\_α/2), và cái này theo định nghĩa của z\_α/2 ở trên, sẽ = α/2 + α/2 = α. Có nghĩa là ta có test dựa trên Z_S sẽ là một phép thử có level tiệm cận α
>
>
>
> ---
>
>
>
> Còn khúc cuối nói về Lagrangian multipler test, quay lại sau.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích rất cặn kẽ và chính xác bản chất hội tụ theo định lý giới hạn trung tâm (CLT) của thống kê kiểm định điểm số (score test). Mọi phép biến đổi vi tích phân và kỳ vọng đều chuẩn xác, chỉ có một vài lỗi nhỏ về dấu đóng ngoặc và giả định hoán đổi tích phân - đạo hàm.
>
> **🟡 Minor issues**
>
> **1.** *"= (∂/∂θ ∫f(xi|θ) dxi) |θ=θ0"*
>
> Phép hoán đổi giữa dấu tích phân và đạo hàm (Leibniz integral rule) ngầm định các điều kiện chính quy (regularity conditions) của họ phân phối, cụ thể là miền xác định không phụ thuộc vào θ và hàm mật độ đủ trơn.
>
> **2.** *"⇔ I1(θ) = ∫ [[∂/∂θ f(xi|θ)]² / f(xi|θ) dxi"*
>
> Lỗi gõ thiếu dấu ngoặc đóng ']' trong biểu thức giải tích.
>
> **3.** *"⇔ (S0/√n√I1(θ0) → (d) n(0,1)"*
>
> Lỗi typo thiếu dấu ngoặc đóng ')' ở vế trái.
>
>
> **✓ Strengths**
> - Chứng minh rất rõ ràng việc Z_S có mean = 0 và variance = 1 chính xác dưới giả thuyết H0.
> - Tự triển khai thành công bước trung gian quy S(θ0) về tổng các biến độc lập ngẫu nhiên cùng phân phối (i.i.d) để áp dụng định lý giới hạn trung tâm (CLT).
> - Kết nối chính xác quan hệ In(θ) = n * I1(θ) đối với mẫu i.i.d để hoàn tất chứng minh Z_S hội tụ về phân phối chuẩn tắc N(0,1).
> - Trình bày mạch lạc logic xác định miền bác bỏ hai phía và định nghĩa mức ý nghĩa tiệm cận alpha (asymptotic level).
>
> **💡 Deeper notes**
> - Lưu ý rằng thông tin Fisher In(θ) = n * I1(θ) chỉ áp dụng trực tiếp khi mẫu X1, ..., Xn là độc lập và cùng phân phối (i.i.d).
> - Khi H0 là giả thuyết phức hợp (composite hypothesis), θ0 sẽ được thay bằng ước lượng hợp lý cực đại có điều kiện (restricted MLE), khi đó việc phân tích tiệm cận sẽ cần thêm các khai triển Taylor bậc cao.

**🔗 See also:** [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](./73_methods_of_evaluating_estimators.md#node-sttybm4) · [Theorem 10.1.12 — statement and asymptotic normality](./101_point_estimation.md#node-n1mqtrr)

<br>

<a id="node-3qjyz3i"></a>

###### Score test — application to binomial proportion
<sub>Kiểm định Score — áp dụng kiểm định điểm cho tham số nhị thức</sub>

<p align="center"><kbd><img src="assets/bgwgt7f58xj.png" width="80%"></kbd></p>

> [!NOTE]
> Active recall về lí thuyết score test:
>
>
>
> Là test dùng statistic Z_S = S(θ0) / √In(θ0), để rồi với bài toán 2-sided test H0: θ=θ0 thì test rule có level tiệm cận α sẽ là: Reject H0 khi |Z_S| ≥ z\_α/2
>
>
>
> Trong đó S(θ) = ∂/∂θ log f(𝐗|θ), với chú ý đã nói trong note trước θ ở đây chỉ là dummies name, nên có thể thay bằng S(ε), S(ω) gì cũng được mà cái chính là S là statistic define bởi g(𝐱, ω) áp dụng lên random sample 𝐗 với g(𝐱, ω) = ∂/∂ω log f(𝐗|ω).
>
>
>
> Nói bằng lời cho dễ hiểu hàm g(𝐱, ω) nó như cái function trong code: nhận vào input 𝐱, ω, để rồi trong ruột của nó, nó coi ω như parameter của hàm pdf: f(𝐱|ω), rồi lấy đạo hàm theo ω, được một hàm cũng theo 𝐱 và ω, và evaluate hàm này tại 𝐱 và trả ra kết quả. Từ đó khi lấy hàm này áp lên random variable 𝐗 ta có statistic S(ω).
>
>
>
> Và dùng chain rule, S(ω) = \[∂/∂ω f(𝐗|ω)\] / f(𝐗|ω)
>
>
>
> Cho nên nếu lấy kì vọng của S(ω), với 𝐱 \~ f(𝐱|θ) ta sẽ có:
>
>
>
> E\_θ\[S(ω)\] = ∫\[\[∂/∂ω f(𝐱|ω)\] / f(𝐱|ω)\] f(𝐱|θ) d𝐱
>
>
>
> ∫\[\[∂/∂ω f(𝐱|ω)\] / f(𝐱|ω)\] f(𝐱|θ) d𝐱
>
>
>
> và kết quả sẽ không rút gọn được gì.
>
>
>
> Nhưng nếu xét E\_θ\[S(θ)\], thì sẽ bằng:
>
>
>
> = ∫\[∂/∂θ f(𝐱|θ)\]d𝐱 = ∂/∂θ \[∫f(𝐱|θ) d𝐱\] = ∂/∂θ \[1\] = 0.
>
>
>
> Do đó E\_θ\[S(θ)\] luôn bằng 0 với mọi θ.
>
>
>
> Từ đó Under H0, tức dưới giả định θ = θ0, ta có E\_θ0\[S(θ0)\] = 0.
>
>
>
> Kế tới, nếu đặt Z_S = S(θ0)/√In(θ0) ta chứng minh được là dưới giả định Z_S → (d) n(0,1) nên từ đó ta dùng Z_S để tạo test nói trên.
>
>
>
> ---
>
>
>
> Quay lại đây, ta áp dụng:
>
>
>
> S(p) = ∂/∂p log f(𝐗|p)
>
>
>
> = ∂/∂p log f(𝐗|p)
>
>
>
> Xét f(𝐗|p) = Πi f(Xi|p) = Πi \[p^(Xi)(1-p)^(1-Xi)\] = p^(ΣiXi) (1-p)^(n-ΣiXi)
>
>
>
> ⇒ ∂/∂p log f(𝐗|p) = ∂/∂p log \[p^(ΣiXi) (1-p)^(n-ΣiXi)\]
>
>
>
> = ∂/∂p { log \[p^(ΣiXi)\] + log \[(1-p)^(n-ΣiXi)\] }
>
>
>
> = ∂/∂p { (ΣiXi) log(p) + (n-ΣiXi) log(1-p) }
>
>
>
> = ∂/∂p \[(ΣiXi) log(p)\] + ∂/∂p \[(n-ΣiXi) log(1-p)\]
>
>
>
> = (ΣiXi) ∂/∂p log(p) + (n-ΣiXi) ∂/∂p log(1-p)
>
>
>
> = (ΣiXi)/p + (n-ΣiXi) \[∂/∂(1-p) log(1-p)\] \[∂/∂p (1-p)\]
>
>
>
> = (ΣiXi)/p + (n-ΣiXi) \[1/(1-p)\] (-1)
>
>
>
> = (ΣiXi)/p - (n-ΣiXi)/(1-p)
>
>
>
> = \[(ΣiXi)(1-p) - (n-ΣiXi)p\] / p(1-p)
>
>
>
> = \[(ΣiXi) - (ΣiXi)p - np + (ΣiXi)p\] / p(1-p)
>
>
>
> = \[(ΣiXi) - np\] / p(1-p)
>
>
>
> = n\[(ΣiXi)/n - p\] / p(1-p)
>
>
>
> = n\[p̂n - p\] / p(1-p)
>
>
>
> = \[p̂n - p\] / \[p(1-p)/n\]
>
>
>
> Vậy S(p) = (p̂n - p) / \[p(1-p)/n\]
>
>
>
> ---
>
>
>
> Còn 𝐈n(p) thì trong ví dụ 10.3.5 (xem link) mình đã derive ra công thức = n/\[p(1-p)\]
>
>
>
> Vậy Z_S = {(p̂n - p0) / \[p0(1-p0)/n\]} / √n/\[p0(1-p0)\]
>
>
>
> = {(p̂n - p0) / √\[p0(1-p0)/n\]
>
>
>
> và kết quả này giống y như 10.3.4 nơi mà đã nói cái cách thứ hai đó chính là Score test

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu bản chất thống kê kiểm định Score (Rao score test) và tự biến đổi đạo hàm log-likelihood cùng thống kê $Z_S$ hoàn toàn chính xác.
>
> **🟡 Minor issues**
>
> **1.** *"Kế tới, nếu đặt Z_S = S(θ0)/√In(θ0) ta chứng minh được là dưới giả định Z_S → (d) n(0,1) nên từ đó ta dùng Z_S để tạo test nói trên."*
>
> Câu viết bị nhầm từ ngữ: cần viết rõ là 'dưới giả thuyết $H_0$' (under $H_0$) thay vì 'dưới giả định', vì phân phối tiệm chuẩn chuẩn tắc chỉ đúng khi tham số thực sự bằng $\theta_0$.
>
> **2.** *"Vậy Z_S = {(p̂n - p0) / [p0(1-p0)/n]} / √n/[p0(1-p0)]"*
>
> Cách viết dấu căn '√n/[p0(1-p0)]' dễ gây hiểu lầm là $\frac{\sqrt{n}}{p_0(1-p_0)}$ thay vì $\sqrt{\frac{n}{p_0(1-p_0)}}$, dù bước rút gọn tiếp theo bạn đã ra kết quả đúng.
>
>
> **✓ Strengths**
> - Trực giác rất tốt về bản chất của hàm score $S(\omega)$ như một hàm hai biến được evaluate trên mẫu ngẫu nhiên $\mathbf{X}$.
> - Chứng minh chặt chẽ tính chất kì vọng của score bằng 0 tại giá trị tham số đúng $\mathbb{E}_\theta[S(\theta)] = 0$.
> - Từng bước biến đổi đạo hàm log-likelihood của mô hình Bernoulli rất chi tiết, mạch lạc và chuẩn xác.
>
> **💡 Deeper notes**
> - Việc hoán đổi thứ tự đạo hàm và tích phân $\int \frac{\partial}{\partial \theta} f d\mathbf{x} = \frac{\partial}{\partial \theta} \int f d\mathbf{x}$ đòi hỏi các điều kiện chính quy (regularity conditions), cụ thể là miền giá trị (support) của $X$ không được phụ thuộc vào tham số $\theta$.

**🔗 See also:** [Binomial tests — one-sided Wald test for proportion](#node-8xsav7v) · [Example 10.4.2 — inverting the score test to obtain the interval](./104_interval_estimation.md#node-9xoyatw)

<br>

<a id="node-h69718k"></a>

###### Robust tests — background and motivation of M-estimators
<sub>Kiểm định vững — khái niệm và động lực của M-ước lượng</sub>

> ▶ **Video 3/3** bắt đầu ở note này (note 21/22) · [↑ Video 2](#node-wzyceag) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/iex06pzbt1.png" width="80%"></kbd></p>

> [!NOTE]
> Để hiểu phần này nên active recall về khái niệm M-estimator chút xíu:
>
>
>
> Khi được học về M-estimator, đầu tiên ta được khai sáng bởi một ý như sau: Có nhiều estimator thực chất là kết qủa có được khi giải một bài toán tối ưu với tiêu chí nào đó.
>
>
>
> Ví dụ, với random sample X1,...Xn iid \~ f(x|θ), và ta muốn xây dựng một point estimator cho θ.
>
>
>
> Một điển hình là MLE: W là nghiệm của bài toán: maximize L(W|𝐱) = f(𝐱|W)
>
>
>
> Còn nếu dùng objective là {Σi (W - xi)²} thử giải bài toán này: minimize (over W) {Σi (W - xi)²}.
>
>
>
> {Σi (W - Xi)²}
>
>
>
> Đặt W𝟏 là scalar W nhân vector 𝟏, với 𝟏 là vector có n phần tử là 1: \[1, 1,...,1\]ᵀ:
>
>
>
> = (W𝟏 - 𝐱)ᵀ(W𝟏 - 𝐱)
>
>
>
> = (W𝟏ᵀ - 𝐱ᵀ)(W𝟏 - 𝐱)
>
>
>
> = W𝟏ᵀW𝟏 - 𝐱ᵀW𝟏 - W𝟏ᵀ𝐱 + 𝐱ᵀ𝐱
>
>
>
> = W² 𝟏ᵀ𝟏 - W𝐱ᵀ𝟏 - W𝟏ᵀ𝐱 + 𝐱ᵀ𝐱
>
>
>
> 𝟏ᵀ𝟏 = n
>
>
>
> = n W² - 2W𝐱ᵀ𝟏 + 𝐱ᵀ𝐱
>
>
>
> d/dW \[{Σi (W - Xi)²}\] = 2nW - 2𝐱ᵀ𝟏
>
>
>
> Điều kiện tối ưu cần bậc nhất: 2nW - 2𝐱ᵀ𝟏 = 0
>
>
>
> ⇔ W = (𝐱ᵀ𝟏)/n = (Σi xi)/n, chính là sample mean.
>
>
>
> ---
>
>
>
> Tương tự nếu đặt objective là Σi |xi - w|, thì nghiệm bài toán sẽ cho ra sample median.
>
>
>
> Như vậy sample mean, MLE, sample meadian đều thuộc dạng này.
>
>
>
> Và ta lại biết sample mean và sample median đều có những ưu nhược điểm. Từ đó, để có một estimator có tính robust tốt, cân bằng ưu nhược điểm của hai loại này, người ta đặt ra Huber estimator, là nghiệm của bài toán với objective lai tạo: Minimize Σi ρ(xi - w) với ρ(x) = (1/2) x² khi |x| ≤ k và k|x| - k²/2 khi |x| ≥ k
>
>
>
> ---
>
>
>
> Và ở dạng khái quát, khi ρ là function bất kì nào đó, ta gọi estimator tạo ra kiểu này là M-estimator.
>
>
>
> Vậy thì để ý chỗ này: VÌ CÁCH ĐỊNH NGHĨA CỦA M-ESTIMATOR, LÀ NGHIỆM CỦA MỘT BÀI TOÁN TỐI ƯU có objective function là Σi ρ(xi - w). Nên ta sẽ dùng sự thật rằng, tại M-estimator = θ^\_M, đạo hàm hàm ojective bằng 0, từ đó ta sẽ có thể lợi dụng nó như sau:
>
>
>
> Đặt ψ(xi - w) là ρ'(xi - w).
>
>
>
> ρ'(xi - w)|(w=θ^\_M) = ψ(θ^\_M) = 0
>
>
>
> Xấp xỉ tuyến tính hàm Σi ψ(xi - w) tại θ:
>
>
>
> Σi ψ(xi - w) ≈ Σi ψ(xi - θ) + \[Σi ψ'(xi - θ)\](w-θ)
>
> \
> Evaluate tại w = θ^\_M, vế trái thành 0:
>
>
>
> 0 ≈ Σi ψ(xi - θ) + \[Σi ψ'(xi - θ)\](θ^\_M-θ)
>
>
>
> ⇔ -Σi ψ(xi - θ) = \[Σi ψ'(xi - θ)\](θ^\_M-θ)
>
>
>
> ⇔ \[-Σi ψ(xi - θ)\]/\[Σi ψ'(xi - θ)\] = (θ^\_M-θ)
>
>
>
> ⇔ θ^\_M - θ = \[-Σi ψ(xi - θ)\] / \[Σi ψ'(xi - θ)\]
>
>
>
> ---
>
>
>
> Tới đây, nhân tử số và mẫu số vế phải hai vế cho 1/n:
>
>
>
> ⇔ (θ^\_M - θ) = - (1/n) \[Σi ψ(xi - θ)\] / (1/n) \[Σi ψ'(xi - θ)\]
>
>
>
> Cái này thầm hiểu đang là (θ^\_M(𝐱) - θ), tức là hàm của 𝐱, giờ ta sẽ xét cái này tư cách là hàm của random sample (tức là thay các xi bởi Xi)
>
>
>
> (θ^\_M(𝐗) - θ) = - (1/n) \[Σi ψ(Xi - θ)\] / (1/n) \[Σi ψ'(Xi - θ)\]
>
>
>
> Nhân hai vế cho √n:
>
>
>
> √n(θ^\_M(𝐗) - θ) = - √n (1/n) \[Σi ψ(Xi - θ)\] / (1/n) \[Σi ψ'(Xi - θ)\] 
>
>
>
>
>
> ---
>
>
>
>
>
> Ta sẽ thấy tử số của bên phải, - √n (1/n) \[Σi ψ(Xi - θ)\]:
>
>
>
> Phần (1/n) \[Σi ψ(Xi - θ)\] có dạng của sample mean: \[Σi ψ(Xi - θ)\]/n. Thật vậy, với random sample X1,....Xn, iid thì cũng tương ứng một random sample iid: Y1 = ψ(X1 - θ), Y2 = ψ(X2 - θ),....Với sample mean là (1/n) Σi ψ(Xi - θ).
>
>
>
> Theo CLT, nói rằng nếu ta có random sample X1,...Xn có true mean μ, true variance σ², thì:
>
>
>
> √n(X̄ - μ)/σ → (d) n(0,1)
>
>
>
> Vậy áp dụng CLT, ở đây, ta giả định true mean E\[Yi\] = 0. Thì Var(Yi) = E\[Yi²\], ta có:
>
>
>
> √n\[(1/n) Σi ψ(Xi - θ) - 0\] / √E\[Yi²\] → (d) n(0,1)
>
>
>
> Áp dụng Sluky:
>
>
>
> ⇔ - √n\[(1/n) Σi ψ(Xi - θ)\] → (d) (-√E\[Yi²\]) × n(0, 1)
>
>
>
> ⇔ - √n\[(1/n) Σi ψ(Xi - θ)\] → (d) n(0, E\[Yi²\])
>
>
>
> ⇔ -(1/√n) Σi ψ(Xi - θ) → (d) n(0, E\_θ\[(ψ(X - θ))²\])
>
>
>
> ---
>
>
>
> Giờ xét mẫu số: (1/n) Σi ψ'(Xi - θ), có thể thấy cũng là sample mean, nên theo LLN, sẽ hội tụ xác suất về true mean
>
>
>
> (1/n) Σi ψ'(Xi - θ) →ᵖ E\_θ\[ψ'(Xi - θ)\] = E\_θ\[ψ'(X - θ)\]
>
>
>
> ---
>
>
>
> Vậy tử số → (d) n(0, E\_θ\[(ψ(X - θ))²\])
>
>
>
> còn mẫu số →ᵖ E\_θ\[ψ'(X - θ)\]
>
>
>
> Nên theo định lý Slusky:
>
>
>
> Tử số / mẫu số → (d) n(0, E\_θ\[(ψ(X - θ))²\]) / E\_θ\[ψ'(X - θ)\])
>
>
>
> Tức là: √n(θ^\_M(𝐗) - θ)→ (d) n(0, E\_θ\[(ψ(X - θ))²\]) / E\_θ\[ψ'(X - θ)\]) = n(0, E\_θ\[(ψ(X - θ))²\] / (E\_θ\[ψ'(X - θ)\])²
>
>
>
> Và theo định nghĩa của phương sai tiệm cận (asymptotic variance) thì đây chính là nói Avar(θ^\_M(𝐗)) = E\_θ\[(ψ(X - θ))²\] / (E\_θ\[ψ'(Xi - θ)\])²
>
>
>
> Cũng là nói khi n lớn Var\[√n(θ^\_M(𝐗) - θ)\] ≈ E\_θ\[(ψ(X - θ))²\] / (E\_θ\[ψ'(Xi - θ)\])²
>
>
>
> ⇔ Var(θ^\_M(𝐗)) ≈ E\_θ\[(ψ(X - θ))²\] / n(E\_θ\[ψ'(Xi - θ)\])²
>
>
>
> ---
>
>
>
> Rồi, như vậy, mình có thấy framework của Wald test:
>
>
>
> Wn chính θ^\_M(𝐗), Sn là consistent estimate của STD(Wn), tức là √{ E\_θ\[(ψ(X - θ))²\] / n(E\_θ\[ψ'(Xi - θ)\])² }
>
>
>
> thì cơ sở lí thuyết trên √n(θ^\_M(𝐗) - θ)→ (d) n(0, E\_θ\[(ψ(X - θ))²\] / (E\_θ\[ψ'(X - θ)\])²
>
>
>
> Cũng là (θ^\_M(𝐗) - θ) / √Var(θ^\_M(𝐗)) → (d) n(0,1)
>
>
>
> chính là cơ sở của một Wald test.
>
>
>
> Do đó, ta sẽ dùng test statistic là: (θ^\_M(𝐗) - θ) / (√Var^(θ^\_M(𝐗))/√n)
>
>
>
> Đây chính là Z_GW, và có thể thấy nó nằm trong framework của Wald test, nên ta gọi là generalized Wald statistic.
>
>
>
> Và để có Sn, (standard error của Wn) estimate cho STD(θ^\_M(𝐗)), tức (√Var^(θ^\_M(𝐗))/√n)
>
>
>
> = √ {E\_θ\[(ψ(X - θ))²\] / n(E\_θ\[ψ'(X - θ)\])²}
>
>
>
> thì một cách làm là thay θ bởi θ^\_M(𝐗):
>
>
>
> √ {E\_θ\[(ψ(X - θ^\_M(𝐗)))²\] / n(E\_θ\[ψ'(X - θ^\_M(𝐗))\])²}
>
>
>
> Đồng thời thay kì vọng bằng trung bình mẫu luôn:
>
>
>
> √ { \[(1/n) Σi (ψ(Xi - θ^\_M(𝐗)))²\] / n \[(1/n) Σi \[ψ'(X - θ^\_M(𝐗))\]\]² }
>
>
>
> (đây là một cách trong nhiều cách để có Sn, estimate của STD(Wn), với Wn = θ^\_M(𝐗))
>
>
>
> ---

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=Z_OW_2fvLbE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú xuất sắc, thể hiện tư duy toán thống kê rất sâu sắc khi chủ động chứng minh lại phân phối tiệm cận của M-estimator và giải thích bản chất của generalized Wald test.
> ### Điểm mạnh (Strengths)
> - **Tư duy toán học rất chặt chẽ và sâu sắc:** Bạn không chỉ đọc công thức trong sách mà còn tự mình tái hiện lại toàn bộ quá trình chứng minh phân phối tiệm cận của M-estimator thông qua khai triển Taylor bậc nhất, Luật số lớn (LLN), Định lý giới hạn trung tâm (CLT) và Định lý Slutsky.
> - **Trực quan hóa và hệ thống hóa kiến thức tốt:** Việc liên hệ M-estimator từ bài toán tối ưu với sample mean (chuẩn $L_2$), sample median (chuẩn $L_1$) và Huber estimator giúp bạn hiểu rõ bản chất thống kê bền vững (robust statistics).
> - **Kết nối chính xác với sách:** Bạn đã suy luận chính xác dạng phương sai tiệm cận $\text{Var}_{\theta_0}(\hat{\theta}_M)$ cũng như công thức ước lượng plug-in ở công thức (10.3.6) trong bài đọc.
>
> ### Điểm cần cải thiện (Areas for Improvement)
> - **Quy tắc đạo hàm hợp (Chain Rule):** Khi đạo hàm theo $w$ biểu thức $\sum_i \rho(x_i - w)$, đạo hàm của $\rho(x_i - w)$ theo $w$ thực chất là $-\psi(x_i - w)$ do dấu âm trước $w$. Tương tự, đạo hàm của $\psi(x_i - w)$ theo $w$ sẽ là $-\psi'(x_i - w)$. Do hai dấu trừ triệt tiêu lẫn nhau và mẫu số sau này được bình phương nên kết quả phương sai tiệm cận không bị ảnh hưởng, nhưng bạn nên chú ý tính chính xác về mặt giải tích.
> - **Lỗi chính tả thuật ngữ:** Bạn viết nhầm tên định lý *Slutsky* thành *Sluky*.
> - **Generalized Score statistic ($Z_{GS}$):** Bạn mới tập trung giải thích kiểm định Wald ($Z_{GW}$). Chú ý rằng sách còn đề cập $Z_{GS}$, trong đó mẫu số dùng trực tiếp $\text{Var}_{\theta_0}(\hat{\theta}_M)$ được tính tại giá trị giả thuyết không $\theta_0$ chứ không cần ước lượng $\widehat{\text{Var}}$.
>
> ### Gợi ý nâng cao (Suggestions)
> - Hãy thử đối chiếu thêm: Tại sao khi áp dụng công thức này cho MLE (tức $\rho(x) = -\log f(x)$), đại lượng $\text{Var}_{\theta_0}(\hat{\theta}_M)$ lại suy biến về nghịch đảo của thông tin Fisher $1/I(\theta_0)$ nhờ đồng nhất thức Bartlett (Bartlett's identity)?
>
> **⭐ Bonus points**
> - Tự suy diễn và chứng minh phân phối chuẩn tiệm cận của M-estimator bằng khai triển Taylor, CLT, LLN và định lý Slutsky.
> - Kết nối M-estimator với các trường hợp đặc biệt như sample mean (bình phương cực tiểu), sample median (độ lệch tuyệt đối) và hàm mất mát kết hợp Huber.
> - Sử dụng đại số tuyến tính dạng vector để chứng minh sample mean là nghiệm bài toán tối ưu OLS.

**🔗 See also:** [M-estimators — motivation: estimators as optimization solutions](./102_robustness.md#node-wq8irqn) · [Asymptotics of M-estimators — derivation via Taylor expansion](./102_robustness.md#node-qm1tb5s)

<br>

<a id="node-sza0hhp"></a>

###### Robust tests — first-order expansion for asymptotic distribution
<sub>Kiểm định vững — khai triển bậc nhất cho phân phối tiệm cận</sub>

<p align="center"><kbd><img src="assets/zalet2qjr57.png" width="80%"></kbd></p>

> [!NOTE]
> Active recall nhanh:
>
>
>
> Với M-estimator của θ, kí hiệu θM thì theo định nghĩa nó là nghiệm của d/dw \[Σi ρ(Xi - θM)\] = 0.
>
>
>
> ⇔ Σi \[d/dw ρ(Xi - w)\] = 0
>
>
>
> ⇔ Σi \[d/d(Xi - w) ρ(Xi - w) . d/dw (Xi - w)\] = 0 (chain rule)
>
>
>
> ⇔ Σi \[ρ'(Xi - w) . (-1)\] = 0
>
>
>
> ⇔ - Σi \[ρ'(Xi - w)\] = 0
>
>
>
> ⇔ - Σi \[ψ(Xi - w)\] = 0 (ψ = ρ')
>
>
>
> Vậy - Σi \[ψ(Xi - w)\] | w=θM = 0
>
>
>
> ⇔ - Σi \[ψ(Xi - θM)\] = 0 (1)
>
>
>
> ---
>
>
>
> Xét hàm Σi \[ψ(Xi - w)\], xấp xỉ bậc nhất tại θ (true param)
>
>
>
> Σi \[ψ(Xi - w)\] ≈ Σi \[ψ(Xi - θ)\] + \[d/dw Σi \[ψ(Xi - w)\]\]|w=θ (w-θ)
>
>
>
> = Σi \[ψ(Xi - θ)\] + \[Σi d/dw \[ψ(Xi - w)\]\]|w=θ (w-θ)
>
>
>
> = Σi \[ψ(Xi - θ)\] - \[Σi \[ψ'(Xi - w)\]|w=θ (w-θ)
>
>
>
> = Σi \[ψ(Xi - θ)\] - \[Σi \[ψ'(Xi - θ)\] (w-θ)
>
>
>
> Evaluate hai vế tại w = θM
>
>
>
> Σi \[ψ(Xi - w)\] |w=θM ≈ Σi ψ(Xi - θ) - \[Σi \[ψ'(Xi - θ)\] (w-θ)\] |w=θM
>
>
>
> ⇔ Σi \[ψ(Xi - θM)\] ≈ Σi ψ(Xi - θ) - \[Σi \[ψ'(Xi - θ)\] (θM-θ)\]
>
>
>
> ⇔ 0 ≈ Σi ψ(Xi - θ) - Σi \[ψ'(Xi - θ)\] (θM-θ)
>
>
>
> ⇔ Σi ψ(Xi - θ) = Σi \[ψ'(Xi - θ)\] (θM-θ)
>
>
>
> ⇔ θM-θ = Σi ψ(Xi - θ) / Σi \[ψ'(Xi - θ)\]
>
>
>
> ⇔ √n(θM-θ) = √n (1/n)Σi ψ(Xi - θ) / (1/n) Σi \[ψ'(Xi - θ)\]
>
>
>
> Xét tử số √n (1/n)Σi ψ(Xi - θ). Đặt Ui = ψ(Xi - θ), thì cái ta có là √n Ū
>
>
>
> Giả định E\[Ui\] = 0, Var\[Ui\] = E\[Ui²\] = E\[(ψ(Xi - θ))²\].
>
>
>
> Ta có (√n Ū - 0) / √E\[(ψ(Xi - θ))²\] → (d) n(0,1) theo CLT
>
>
>
> ⇔ (√n Ū) / √E\[(ψ(Xi - θ))²\] → (d) n(0,1)
>
>
>
> ⇔ (√n Ū) → (d) n(0, E\[(ψ(Xi - θ))²)
>
>
>
> ---
>
>
>
>
>
> Xét mẫu số: (1/n) Σi \[ψ'(Xi - θ)\], đặt Vi = ψ'(Xi - θ) thì đây là V̄, theo LLN, sẽ →ᵖ E\[Vi\]
>
>
>
> Vậy theo Slusky: (√n Ū) / V̄ → (d) n(0, E\[(ψ(Xi - θ))²) / E\[Vi\]
>
>
>
> ⇔ (√n Ū) / V̄ → (d) n(0, E\[(ψ(Xi - θ))² / (E\[ψ'(Xi - θ)\])²)
>
>
>
> Như vậy vế trái √n(θM-θ) cũng → (d) n(0, E\[(ψ(Xi - θ))² / (E\[ψ'(Xi - θ)\])²)
>
>
>
> Cũng là √n(θM-θ) / √\[E\[(ψ(Xi - θ))² / (E\[ψ'(Xi - θ)\])²)\] → (d) n(0,1)
>
>
>
> Và điều này đồng nghĩa: Avar(θM) = E\[(ψ(Xi - θ))² / (E\[ψ'(Xi - θ)\])²
>
>
>
> Khi n lớn Var(√n(θM-θ)) ≈ E\[(ψ(Xi - θ))² / (E\[ψ'(Xi - θ)\])²
>
>
>
> ⇔ Var(θM) ≈ E\[(ψ(Xi - θ))² / n(E\[ψ'(Xi - θ)\])²
>
>
>
> Do đó nếu ta có Sn là consistent estimator của σn = √Var(θM), thì:
>
>
>
> (θM - θ)/Sn = \[(θM - θ)/σn\] (σn/Sn) → n(0,1) × 1 = n(0,1)
>
>
>
> Điều này biện minh cho việc dùng statistic (θM - θ)/ Sn
>
>
>
> ---
>
>
>
> Vậy nhiệm vụ ở đây là: Tìm một estimate của √Var(θM)
>
>
>
> Trước tiên là derive công thức của Var(θM) đã:
>
>
>
> Var(θM) ≈ E\[(ψ(X - θ))²\] / n(E\[ψ'(X - θ)\])²
>
>
>
> Với Huber estimator, ρ(x) = {x²/2 khi |x| ≤ k và k|x| - (1/2)k² khi |x| ≥ k}
>
>
>
> E\[(ψ(X - θ))²\]
>
>
>
> Đặt Y = X - θ ⇒ E\[(ψ(X - θ))²\] = E\[ψ(Y)²\]
>
>
>
> Dĩ nhiên đây là expected value của random varialble có được bởi việc áp hàm ψ(y)² lên random variable Y, nên nếu gọi fY(y) là pdf của y, theo LOTUS, ta có:
>
>
>
> E\[ψ(Y)²\] = ∫(ψ(y))² fY(y)dy
>
>
>
> Với ρ(x) = {x²/2 khi |x| ≤ k và k|x| - (1/2)k² khi |x| ≥ k}
>
>
>
> ⇒ ψ(x) = {x khi |x| ≤ k và k sign(x) khi |x| ≥ k}
>
>
>
> (đạo hàm của |x| đối với x sẽ là +1 hoặc -1 tùy theo x ban đầu mang dấu gì, thì trong toán, ta có hàm sign(x), mang dấu +1 hoặc -1 tùy theo dấu của x.)
>
>
>
> ⇒ ψ(y) = {y khi |y| ≤ k và k sign(y) khi |y| ≥ k}
>
>
>
> Ta sẽ thay ψ(y) vào tích phân, nhưng trước đó, tách thành hai miền trước:
>
>
>
> E\[ψ(Y)²\] = ∫\_{|y| ≤ k}(ψ(y))² fY(y)dy + ∫\_{|y| &gt; k}(ψ(y))² fY(y)dy
>
>
>
> Thay ψ(y) tương ứng ở mỗi miền vào:
>
>
>
> ∫\_{|y| ≤ k} y² fY(y)dy + ∫\_{|y| &gt; k}(k sign(y))² fY(y)dy
>
>
>
> = ∫\_{|y| ≤ k} y² fY(y)dy + ∫\_{|y| &gt; k} k² \[sign(y)\]² fY(y)dy
>
>
>
> = ∫\_{|y| ≤ k} y² fY(y)dy + k² ∫\_{|y| &gt; k} fY(y)dy
>
>
>
> (Do \[sign(y)\]² = 1, và đưa k² ra ngoài)
>
>
>
> = ∫\_{|y| ≤ k} y² fY(y)dy + k² \[∫\_{y &gt; k} fY(y)dy + ∫\_{y &lt; -k} fY(y)dy
>
>
>
> = ∫\_{|y| ≤ k} y² fY(y)dy + k² \[P\_θ(Y &gt; k) + P\_θ(Y &lt; -k)\]
>
>
>
> = ∫\_{|y| ≤ k} y² fY(y)dy + k² P\_θ(|Y| &gt; k)
>
>
>
> Tới đây, để tính được cái này, ta sẽ phải đi tìm fY(y):
>
>
>
> Đề bài cho X có pdf fX(x|θ) = f(x-θ), dùng transformation để tìm pdf của Y
>
>
>
> Theo transformation theorem, pdf của Y và của X liên hệ với nhau như sau:
>
>
>
> fY(y) = fX(x) |dx/dy|
>
>
>
> y = x + θ ⇔ x = y + θ
>
>
>
> nên vế phải = fX(y+θ) |d/dy (y + θ)|
>
>
>
> = fX(y+θ) (do d/dy (y + θ) = 1)
>
>
>
> Vậy fY(y) = fX(y+θ), mà fX(x) = f(x - θ), nên fY(y) = fX(y+θ) = f(y+θ - θ) = f(y). Vậy pdf của Y, fY(y) = f(y) là hàm không còn phụ thuộc θ nữa.
>
>
>
> Nên E\[ψ(Y)²\]= ∫\_{|y| ≤ k} y² f(y)dy + k² P(|Y| ≥ k)
>
>
>
> Thay lại Y = X - θ, thay f(y) = f(x - θ), dy = dx
>
>
>
> E\[ψ(X - θ)²\]= ∫\_{|(x-θ)| ≤ k} (x-θ)² f(x - θ)dx + k² P(|X - θ| ≥ k) (2)
>
>
>
> Mà vì **pdf của Y không phụ thuộc θ**, nên cả vế phải hai trái đều hoàn toàn không phụ thuộc θ. Nên ta cho nó bằng bao nhiêu cũng được. Và ta sẽ cho nó bằng 0, đẳng thức trở thành
>
>
>
> E\[ψ(Y)²\] = E\[ψ(X - 0)²\] = E\[ψ(X)²\]
>
>
>
> = ∫\_{|x| ≤ k} x² f(x)dx + k² P_0(|X| ≥ k) (lúc này θ = 0, nên ta ghi P_0(|X| ≥ k))
>
>
>
> = ∫\_{-k ≤ x ≤ k} x² f(x)dx + k² P_0(|X| ≥ k)
>
>
>
> Đây chính là tử số của công thức 10.3.7
>
>
>
> ---
>
>
>
> Còn mẫu số n(E\[ψ'(X - θ)\])², tương tự, với Y = X - θ
>
>
>
> n(E\[ψ'(X - θ)\])² = n(E\[ψ'(Y)\])²
>
>
>
> (dùng LOTUS)
>
>
>
> = n \[∫ψ'(y)f(y)dy\]²
>
>
>
> Xét ψ(x) = {x khi |x| ≤ k và k sign(x) khi |x| ≥ k}
>
>
>
> nên ψ'(x) = {1 khi |x| ≤ k và 0 khi |x| ≥ k}
>
>
>
> Nên ở trên bằng tiếp:
>
>
>
> = n \[∫\_|y| ≤ k f(y)dy\]²
>
>
>
> = n (P(|Y| ≤ k)²
>
>
>
> = n (P(|X - θ| ≤ k)² 
>
>
>
> Vậy n(E\[ψ'(X - θ)\])² = n (P(|X - θ| ≤ k)² (3)
>
>
>
> Và again, pdf của Y không phụ thuộc θ, nên n (P(|X - θ| ≤ k)² cũng không phụ thuộc θ, nên ta có quyền chọn θ = 0, để cái này trở thành:
>
>
>
> n (P0(|X| ≤ k)²
>
>
>
> Từ đó ta có:
>
>
>
> Variance của θM với θ = 0:
>
>
>
> Var_0(θM)≈ \[∫\_{|x| ≤ k} x² f(x)dx + k² P0(|X| ≥ k)\] / n(P0(|X| ≤ k)² → 10.3.7
>
>
>
> ---
>
>
>
> Tuy nhiên, nếu ta ko biết pdf của X, thì cũng ko tể tính được cái tích phân này. Do đó, ta sẽ consistent estimate của Var_0(θM):
>
>
>
> Lôi ra lại công thức ban đầu: Var(θM) ≈ E\[(ψ(X - θ))²\] / n(E\[ψ'(X - θ)\])²
>
>
>
> và dùng lại kết quả (2) và (3) 
>
>
>
> E\[ψ(X - θ)²\] = ∫\_{|(x-θ)| ≤ k} (x-θ)² f(x - θ)dx + k² P(|X - θ| ≥ k) 
>
>
>
>  n(E\[ψ'(X - θ)\])² = n (P(|X - θ| ≤ k)² 
>
>
>
> Ta sẽ coi như x1,...xn là possible value của discrete uniform X. Có nghĩa là thay vì sự thật X là random varible mà ta ko biết distribution, ta sẽ xem nó là discrete uniform có các possible value = x1,...xn với xác suất bằng nhau = 1/n.
>
>
>
> Khi đó E\[ψ(X - θ)²\] tính bằng:
>
>
>
> ∫\_{|(x-θ)| ≤ k} (x-θ)² f(x - θ)dx sẽ thay bằng:
>
>
>
> Σ\_{xi: |xi-θ| ≤ k} (x-θ)² × (1/n)
>
>
>
> = Σi (x-θ)² × (1/n) × I\_{|xi-θ| ≤ k}
>
>
>
> = (1/n) Σi (x-θ)² × I\_{|xi-θ| ≤ k}
>
>
>
> Còn k² P(|X - θ| ≥ k) tính bằng:
>
>
>
> k² P(|X - θ| ≥ k) = k² \[P(X - θ ≥ k) + P(X - θ ≤ -k)\]
>
>
>
> = k² \[∪i P({X=xi | xi - θ ≥ k}) + ∪i P({X=xi: xi - θ ≤ -k}\]
>
>
>
> = k² \[∪i P({X=xi | |xi| - θ ≥ k})
>
>
>
> = k² \[Σi (1/n) × I\_{|xi| - θ ≥ k})
>
>
>
> = k² ((1/n) Σi I\_{|xi| - θ ≥ k})
>
>
>
> Vậy tử số trở thành (estimate):
>
>
>
> (1/n) Σi (x-θ)² × I\_{|xi-θ| ≤ k} + k² ((1/n) Σi I\_{|xi| - θ ≥ k})
>
>
>
> Còn mẫu số: n (P(|X - θ| ≤ k)² :
>
>
>
> Xét P(|X - θ| ≤ k) = Σ\_{xi:|xi-θ|≤k} P(X=xi)
>
>
>
> = Σ\_{xi:|xi-θ|≤k} (1/n)
>
>
>
> = (1/n) Σ\_{xi:|xi-θ|≤k} 
>
>
>
> = (1/n) Σi I\_{|xi-θ|≤k} 
>
>
>
> Nên n (P(|X - θ| ≤ k)² = n ((1/n) Σi I\_{|xi-θ|≤k} )²
>
>
>
> = (1/n) \[Σi I\_{|xi-θ|≤k} \]²
>
>
>
> ---
>
>
>
> Và động tác cuối cùng là: Thay θ bởi θM:
>
>
>
> (1/n) Σi (x-θM)² × I\_{|xi-θM| ≤ k} + k² ((1/n) Σi I\_{|xi| - θM ≥ k}) chia (1/n) \[Σi I\_{|X - θM| ≤ k}\]² 
>
>
>
> Chỗ này hình như sách Casella viết sai, vì tự nhiên lại ghi mẫu số của 10.3.8 là 1 - (1/n) \[Σi I\_{|X - θM| ≤ k}\]²
>
>
>
> Nói chung, động tác estimate cho Var(θM) ở đây là coi X có discrete uniform có các possible value x1,...xn. Và thay θ (giá trị thật) bởi giá trị estimate θM.
>
>
>
> ---
>
>
>
> Trong sách cũng nói một công thức đơn giản hơn nữa để estimate cho Var(θM)
>
>
>
> đó là dùng công thức của Variance của sample mean, và thay θM thế chỗ cho θ:
>
>
>
> Var^\_3(θM) = (1/n) Σi (xi - θM)².
>
>
>
> ---
>
>
>
> (Tiếp sau)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Bản ghi chép xuất sắc, tái hiện mạch lạc toàn bộ quá trình khai triển Taylor dẫn đến phân phối tiệm cận của M-estimator và tính toán tiệm cận phương sai cho Huber estimator. Người học đặc biệt tinh ý khi phát hiện ra điểm bất hợp lý (lỗi in ấn quen thuộc) ở mẫu số công thức (10.3.8) trong sách giáo khoa.
>
> **🟡 Minor issues**
>
> **1.** *"y = x + θ ⇔ x = y + θ"*
>
> Lỗi gõ nhầm (typo) nhỏ: ở dòng trên đặt Y = X - θ nhưng dòng dưới lại viết nhầm thành y = x + θ. Tuy nhiên biểu thức chuyển đổi x = y + θ và đạo hàm ngay sau đó vẫn hoàn toàn chính xác.
>
> **2.** *"k² [∪i P({X=xi | xi - θ ≥ k}) + ∪i P({X=xi: xi - θ ≤ -k}]"*
>
> Ký hiệu phép hợp (∪) đặt trong xác suất chưa chuẩn xác về mặt hình thức (thực chất đang lấy tổng xác suất rời rạc theo empirical distribution).
>
> **3.** *"Avar(θM) = E[(ψ(Xi - θ))² / (E[ψ'(Xi - θ)])²"*
>
> Quy ước chuẩn trong thống kê: phương sai tiệm cận (Asymptotic Variance) là giới hạn phương sai của đại lượng chuẩn hóa √n(θM - θ). Đại lượng Var(θM) thực tế xấp xỉ Avar/n.
>
>
> **✓ Strengths**
> - Khai triển Taylor bậc nhất cho phương trình ước lượng ψ để tìm phân phối tiệm cận qua CLT và định lý Slutsky rất rõ ràng và chuẩn xác.
> - Sử dụng định lý LOTUS và biến đổi biến ngẫu nhiên để chỉ ra tích phân không phụ thuộc vào tham số θ một cách chặt chẽ.
> - Rất nhạy bén khi đối chiếu giữa lý thuyết và công thức (10.3.8) trong sách để phát hiện ra lỗi đánh máy của tác giả (viết nhầm 1 - P(|X| < k) thay vì P(|X| <= k) hoặc 1 - P(|X| > k)).
>
> **💡 Deeper notes**
> - Hàm ψ của Huber không khả vi tại 2 điểm x = ±k; trong lý thuyết M-estimator chuẩn, điều kiện kỳ vọng E[ψ'(X - θ)] được hiểu dưới dạng đạo hàm yếu hoặc hoán đổi đạo hàm tích phân theo phân phối liên tục của X.

**🔗 See also:** [M-estimators — example 10.2.5: huber estimator](./102_robustness.md#node-xv75rqm) · [M-estimators — motivation: estimators as optimization solutions](./102_robustness.md#node-wq8irqn)

<br>


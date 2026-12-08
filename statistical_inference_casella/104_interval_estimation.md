# 10.4 Interval Estimation

📊 **Progress:** `15` Notes | `23` Screenshots | `14` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**15 note · 4 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Introduction to Section 10.4** · Mở đầu mục 10.4 | |
| 1 | [Section 10.4 intro — motivation for large-sample interval estimation](#node-nojdikt)<br><sub>Mở đầu mục 10.4 — động lực cho ước lượng khoảng mẫu lớn</sub> |  |
| | **Approximate maximum likelihood intervals** · Khoảng tin cậy hợp lý cực đại xấp xỉ | |
| 2 | [Approximate MLE intervals — asymptotic distribution of MLE and variance](#node-tsuffya)<br><sub>Khoảng MLE xấp xỉ — phân phối tiệm cận của MLE và phương sai</sub> | [▶ Video 1](https://www.youtube.com/watch?v=beyWo5KCi6c)<br><sub>Approximate Maximum Likelihood Intervals — Statistical Inference - Casella</sub> |
| 3 | [Approximate MLE intervals — recall of confidence interval concepts](#node-wgk17b3)<br><sub>Khoảng MLE xấp xỉ — nhắc lại khái niệm khoảng tin cậy</sub> |  |
| | **Example 10.4.1 — Odds ratio interval** · Ví dụ 10.4.1 — Khoảng cho tỉ số chênh | |
| 4 | [Example 10.4.1 — approximate confidence interval for the odds ratio](#node-0r0xeb1)<br><sub>Ví dụ 10.4.1 — khoảng tin cậy xấp xỉ cho tỉ số chênh</sub> |  |
| | **Score statistic confidence intervals** · Khoảng tin cậy dựa trên thống kê score | |
| 5 | [Score intervals — definition and asymptotic normality](#node-k8b5j5h)<br><sub>Khoảng score — định nghĩa và tính chuẩn tiệm cận</sub> |  |
| 6 | [Score intervals — asymptotic optimality property](#node-ggsgt5l)<br><sub>Khoảng score — tính tối ưu tiệm cận</sub> |  |
| | **Example 10.4.2 — Binomial score interval** · Ví dụ 10.4.2 — Khoảng score nhị thức | |
| 7 | [Example 10.4.2 — score statistic derivation for binomial](#node-xi6jvh6)<br><sub>Ví dụ 10.4.2 — đạo hàm thống kê score cho phân phối nhị thức</sub> | [▶ Video 2](https://www.youtube.com/watch?v=t5L8jQeG_nU)<br><sub>Example 10.4.2 Binomial Score Interval — Statistical Inference - Casella</sub> |
| 8 | [Example 10.4.2 — inverting the score test to obtain the interval](#node-9xoyatw)<br><sub>Ví dụ 10.4.2 — nghịch đảo kiểm định score để tìm khoảng tin cậy</sub> | [▶ Video 3](https://www.youtube.com/watch?v=UO_2KJVR6fY)<br><sub>Inverting the Score Statistic — Statistical Inference - Casella</sub> |
| | **Likelihood ratio confidence intervals** · Khoảng tin cậy dựa trên tỉ số hợp lý | |
| 9 | [LRT intervals — construction by inverting the likelihood ratio test](#node-025zirs)<br><sub>Khoảng LRT — cách xây dựng bằng nghịch đảo kiểm định tỉ số hợp lý</sub> |  |
| | **Subsection 10.4.2 — Other large-sample intervals** · Mục 10.4.2 — Các khoảng tin cậy mẫu lớn khác | |
| 10 | [Subsection 10.4.2 — approximate pivot method using asymptotic normality](#node-9u86a8k)<br><sub>Mục 10.4.2 — phương pháp pivot xấp xỉ dùng tính chuẩn tiệm cận</sub> |  |
| | **Example 10.4.4 — Approximate interval for the mean** · Ví dụ 10.4.4 — Khoảng xấp xỉ cho kỳ vọng | |
| 11 | [Example 10.4.4 — derivation using CLT and Slutsky's theorem](#node-jyt3fl4)<br><sub>Ví dụ 10.4.4 — dẫn xuất dùng CLT và định lý Slutsky</sub> |  |
| 12 | [Example 10.4.4 — coverage probability and finite-sample performance](#node-ou7niep)<br><sub>Ví dụ 10.4.4 — xác suất bao phủ và hiệu năng cỡ mẫu hữu hạn</sub> |  |
| | **Example 10.4.5 — Approximate Poisson interval** · Ví dụ 10.4.5 — Khoảng xấp xỉ cho phân phối Poisson | |
| 13 | [Example 10.4.5 — comparing general method with model-specific interval](#node-entp6bp)<br><sub>Ví dụ 10.4.5 — so sánh phương pháp tổng quát với khoảng đặc thù</sub> | [▶ Video 4](https://www.youtube.com/watch?v=qi2c2LvaefU)<br><sub>Example 10.4.5 Approximate Poisson Interval — Statistical Inference - Casella</sub> |
| | **Comparison of binomial intervals** · So sánh các khoảng tin cậy nhị thức | |
| 14 | [Binomial comparison — wald interval versus score interval](#node-67eu3ou)<br><sub>So sánh khoảng nhị thức — khoảng Wald so với khoảng score</sub> |  |
| 15 | [Binomial comparison — performance comparison of Wald, score, and LRT](#node-kjfkeh5)<br><sub>So sánh khoảng nhị thức — so sánh hiệu năng giữa Wald, score và LRT</sub> |  |

---

<a id="node-wt27aoy"></a>

<br>

<a id="node-nojdikt"></a>

## Section 10.4 intro — motivation for large-sample interval estimation
<sub>Mở đầu mục 10.4 — động lực cho ước lượng khoảng mẫu lớn</sub>

<p align="center"><kbd><img src="assets/hdw76pugwup.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, qua phần 10.4. Thì đầu tiên là mình nên hiểu lại hoặc là nhìn lại những cái phần trước, hoặc là trong bối cảnh chương 10 này, để mình hiểu là mình đang làm cái gì. Thì cái ý tưởng xuyên suốt của chương 10 là muốn deal với một vấn đề. Mình lấy ví dụ, trong cái phần 10.3 đó, khi mình bàn về bài toán hypothesis testing đó, thì mình gặp một số những cái test statistic mà bản chất của nó, cái hàm phân phối, cái phân phối xác suất của nó, nó rất phức tạp. Ví dụ như đối với cái gọi là likelihood ratio test, để mà mình xem xét cái phân phối xác suất của nó, mình sẽ thấy nó phức tạp. Và từ đó nếu như mình muốn xây dựng ra một cái phép thử để đạt một cái level alpha nào đó, và thông qua đó là mình cần phải chọn ra được cái ngưỡng, thì vì mình deal với một cái bài toán mà cái xác suất là gắn với một cái statistic có cái phân phối phức tạp, nên mình sẽ rất khó để mà xác định ra chính xác cái ngưỡng nào để rồi hoàn thành để mà có được một cái phép thử mà đạt yêu cầu. 
>
>
>
> Đó. Vậy thì cái chương này nó chỉ cho mình cách để mình deal với vấn đề đó bằng cách là mình áp dụng những cái định lý, ví dụ như định lý giới hạn trung tâm, định lý luật số lớn, mà những cái định lý này nó cho phép mình có được một cái chuyện đó là khi mà số lượng mẫu nó tiến tới vô cùng, tức là vô cùng lớn, thì những cái statistic này sẽ hội tụ phân phối về phân phối chuẩn. Và như vậy có nghĩa là nếu như mình xét số lượng mẫu, phải không, kích thước mẫu ở một cái mức độ lớn, thì mình có thể coi, mình có thể được phép xấp xỉ những cái statistic đó bởi một cái random variable normal.
>
>
>
>
>
> Và từ đó là mình có thể dùng cái phân phối xác suất của Normal. Vậy thì cái phần cuối của chương 10 này sẽ là deal với cái bài toán interval estimation, không? Là cái bài toán statistical inference thứ ba ở trong ba loại là point estimation, hypothesis testing, và interval estimation. Thì ý của tác giả nói đây nè là sẽ nói về một số những phương pháp mà có thể được dùng trong những cái tình huống mà phức tạp. Và trong hầu hết trường hợp thì những cái phương pháp này nó cho ra những cái kết quả không phải là tốt nhất, nhưng trong nhiều trường hợp đây là những cái tốt nhất mà mình có.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bức tranh tổng quan của chương 10 và ngữ cảnh của mục 10.4 về ước lượng khoảng xấp xỉ/tiệm cận.
>
> **🟡 Minor issues**
>
> **1.** *"Ví dụ như đối với cái gọi là likelihood ratio test... những cái statistic này sẽ hội tụ phân phối về phân phối chuẩn"*
>
> Trong kiểm định tỷ số hợp lý (Likelihood Ratio Test - LRT), thống kê kiểm định -2 log(lambda) hội tụ về phân phối Chi bình phương (theo định lý Wilks), chứ không phải phân phối chuẩn. Phân phối chuẩn thường áp dụng trực tiếp cho các ước lượng như MLE hoặc thống kê Wald/Score.
>
>
> **✓ Strengths**
> - Hiểu rất rõ logic chuyển tiếp và mối liên hệ xuyên suốt giữa ba bài toán suy diễn thống kê lớn: ước lượng điểm, kiểm định giả thuyết và ước lượng khoảng.
> - Nắm bắt chính xác thông điệp tác giả truyền tải: phương pháp tiệm cận giúp giải quyết các tình huống phức tạp để đưa ra câu trả lời khả dĩ, dù không phải tối ưu tuyệt đối nhưng thường là cách tốt nhất ta có.
>
> **💡 Deeper notes**
> - Khái niệm 'confidence sets' tổng quát hơn 'confidence intervals' vì nó bao gồm cả trường hợp tham số đa chiều hoặc không gian tham số có cấu trúc bất kỳ.

<br>

<a id="node-tsuffya"></a>

### Approximate MLE intervals — asymptotic distribution of MLE and variance
<sub>Khoảng MLE xấp xỉ — phân phối tiệm cận của MLE và phương sai</sub>

> ▶ **Video 1/4** bắt đầu ở note này (note 2/15) · [Video 2 ↓](#node-xi6jvh6) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/7p6ylj8nbdj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rrrkvz5mgm.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên ta sẽ xem xét Maximum Likelihood Intervals.
>
>
>
> Gs cho biết đại ý là từ những thảo luận ở 10.1, ta đã có phương pháp chung để có phân phối tiệm cận của một MLE. Từ đó ta sẽ có thể xây dựng confidence interval.
>
>
>
> Tí nữa mình sẽ active recall chút xíu về bài toán confidence interval, và vì sao gọi là Maximum Likelihood Interval.
>
>
>
> Thế thì cho X1,...Xn iid \~ f(x|θ), θ^ là mle của θ, thì theo 10.1.6, variance của h(θ^) có thể được estimate bởi \[h'(θ)\]²|θ=θ̂ / \[-∂²/∂θ² log L(θ|𝐱)|θ=θ̂.
>
>
>
> Thử giải thích cái này, cũng là ôn lại.
>
>
>
> Còn nhớ, có một theorem (theorem 10.1.12, xem link) nói rằng, nếu Wn là MLE của τ(θ) thì nó là một **asymptotically efficient & consistent estimator.**
>
>
>
> Và theo định nghĩa của khái niệm này (xem cross-link tới định nghĩa 10.1.11), nói rằng nếu Wn asymptotically efficient estimator của τ(θ) thì: √n(Wn - τ(θ)) → (d) n(0, ν(θ)) với ν(θ) = Cramer Rao Lower Bound = \[d/dθ τ(θ)\]² / E\_θ\[(∂/∂θ log f(X|θ))²\].
>
>
>
> Và lại theo định nghĩa của asymptotically variance, nói √n(Wn - τ(θ)) → (d) n(0, ν(θ)) chính là nói Wn có assymtotically variance = ν(θ)
>
>
>
> Kết hợp 3 thứ trên thì ở đây cho θ^ là mle của θ thì h(θ^) cũng là mle của h(θ) nên phương sai tiệm cận của h(θ^):
>
>
>
> Avar(h(θ^)) = \[d/dθ h(θ)\]² / E\_θ\[(∂/∂θ log f(X|θ))²\]\]
>
>
>
> = \[h'(θ)\]² / E\_θ\[(∂/∂θ log f(X|θ))²\])
>
>
>
> Thể hiện theo toán bởi:
>
>
>
> √n\[h(θ^) - h(θ)\] → (d) n(0, \[h'(θ)\]² / E\_θ\[(∂/∂θ log f(X|θ))²\])
>
>
>
> Và như vậy, khi n lớn, Var\[√n\[h(θ^) - h(θ)\]\] ≈ \[h'(θ)\]² / E\_θ\[(∂/∂θ log f(X|θ))²\])
>
>
>
> ⇔ nVar\[h(θ^)\] ≈ \[h'(θ)\]² / E\_θ\[(∂/∂θ log f(X|θ))²\]
>
>
>
> ⇔ Var\[h(θ^)\] ≈ \[h'(θ)\]² / n E\_θ\[(∂/∂θ log f(X|θ))²\]
>
>
>
> (Vì sao n E\_θ\[(∂/∂θ log f(X|θ))² = E\_θ\[(∂/∂θ log f(𝐗|θ))², xem lại link tới Chứng minh Cramer-Rao từ Cauchy-Schwarz)
>
>
>
> ⇔ Var\[h(θ^)\] ≈ \[h'(θ)\]² / E\_θ\[(∂/∂θ log f(𝐗|θ))²\]
>
>
>
> Và một định lý khác (chính xác xem link tới bổ đề 7.3.11), đã chứng minh:
>
>
>
> E\_θ\[(∂/∂θ log f(X|θ))²\] = -E\_θ\[∂²/∂θ² log f(X|θ)\]
>
>
>
> Vậy ở trên ⇔ Var\[h(θ^)\] ≈ \[h'(θ)\]² / -E\_θ\[∂²/∂θ² log f(𝐗|θ)\]
>
>
>
> Đây là kết quả cho ta thấy công thức của Var\[h(θ^)\] (khi n lớn) chính là \[h'(θ)\]² / -(∂²/∂θ² log f(𝐗|θ)\]
>
>
>
> Và từ đó ta làm 2 động tác sau để công thức trên trở thành ESTIMATE của Var\[h(θ^)\]:
>
>
>
> i) Thay kì vọng -E\_θ\[∂²/∂θ² log f(𝐗|θ)\] ở mẫu số bởi -∂²/∂θ² log f(𝐱|θ), chính là thay vì dùng **information** **number** of sample size n, ta dùng **observed** **information** **number** (xem link tới 10.1.7)
>
>
>
> ii) thay θ bởi θ^, tức là dùng MLE của θ thay cho giá trị thật của θ.
>
>
>
> Ta sẽ có công thức estimate của Var\[h(θ^)\], kí hiệu Var^\[h(θ^)\] = \[h'(θ)\]²|θ=θ̂ / -(∂²/∂θ² log f(𝐗|θ)\] |θ=θ̂
>
>
>
> ---
>
>
>
> Bên cạnh đó, √n\[h(θ^) - h(θ)\] → (d) n(0, \[h'(θ)\]² / E\_θ\[(∂/∂θ log f(X|θ))²\]) cũng tương đương:
>
>
>
> √n\[h(θ^) - h(θ)\] → (d) h'(θ) / √E\_θ\[(∂/∂θ log f(X|θ))²\] × n(0, 1)
>
>
>
> ⇔ \[√n\[h(θ^) - h(θ)\] / h'(θ)\] / √E\_θ\[(∂/∂θ log f(X|θ))²\] → (d) n(0, 1)
>
>
>
> ⇔ \[h(θ^) - h(θ)\] / \[h'(θ) / √n√E\_θ\[(∂/∂θ log f(X|θ))²\]\] → (d) n(0, 1)
>
>
>
> ⇔ \[h(θ^) - h(θ)\] / \[h'(θ) / √nE\_θ\[(∂/∂θ log f(X|θ))²\]\] → (d) n(0, 1)
>
>
>
> ⇔ \[h(θ^) - h(θ)\] / \[h'(θ) / √E\_θ\[(∂/∂θ log f(𝐗|θ))²\]\] → (d) n(0, 1)
>
>
>
> ⇔ \[h(θ^) - h(θ)\] / SD\[h(θ^)\] → (d) n(0, 1)
>
>
>
> Và kết quả này sẽ cho thấy rằng nếu gọi σn là SD(h(θ^)) thì \[h(θ^) - h(θ)\]/σn → (d) n(0,1)
>
>
>
> Và ta dùng định lý Slusky, nói rằng nếu Xn → (d) X, Yn → (p) Y thì XnYn → (d) XY để chỉ ra rằng nếu ta thay √Var\[h(θ^)\] bởi Sn = √Var^\[h(θ^)\] thì \[Wn - h(θ)\] / √Var^\[h(θ^)\] vẫn converge phân phối về n(0,1):
>
>
>
> \[h(θ^) - h(θ)\]/σn → (d) n(0,1)
>
>
>
> Sn → (p) σn ⇔ σn/Sn → (p) 1
>
>
>
> Áp dụng Slutsky: (\[h(θ^) - h(θ)\]/σn) × (σn/Sn) → (d) n(0,1) × 1
>
>
>
> ⇔ \[h(θ^) - h(θ)\]/Sn → (d) n(0,1)
>
>
>
> Như vậy, \[h(θ^) - h(θ)\] / √Var^\[h(θ^)\] → (d) n(0,1)
>
>
>
> Đây là kết quả đóng khung đỏ mà ta muốn giải thích.
>
>
>
> ---
>
>
>
> Và như vậy, dựa trên điều này, ta sẽ có thể xây dựng một approximate confidence interval (nói tiếp ở note sau, ta sẽ ôn lại confidence interval là gì)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=beyWo5KCi6c)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tái hiện và kết nối chính xác nguồn gốc lý thuyết của công thức tính phương sai tiệm cận (thông tin Fisher, delta method) và việc áp dụng định lý Slutsky để chuẩn hóa phân phối.
>
> **🟡 Minor issues**
>
> **1.** *"⇔ [h(θ^) - h(θ)] / [h'(θ) / √nE_θ[(∂/∂θ log f(X|θ))²]] → (d) n(0, 1)"*
>
> Lỗi gõ phím nhỏ: ở bước trung gian này bị thiếu dấu căn bậc hai ở mẫu số kỳ vọng (dòng trước đó có '√n√E', dòng sau đã gom lại thành căn của cả n mẫu nên kết quả cuối vẫn đúng).
>
> **2.** *"Sn → (p) σn ⇔ σn/Sn → (p) 1"*
>
> Cách viết hơi phi hình thức vì cả Sn và σn đều phụ thuộc vào n và tiến về 0. Về mặt toán học chuẩn mực, ta thường nhân thêm √n vào cả tử và mẫu (√n Sn →(p) √ν(θ) và √n σn = √ν(θ)), từ đó suy ra tỷ số Sn/σn →(p) 1.
>
>
> **✓ Strengths**
> - Hiểu rất rõ cơ chế chuyển dịch từ Information number (kỳ vọng) sang Observed Information (thông tin quan sát) tại θ = θ̂.
> - Kết nối chính xác các mắt xích kiến thức từ Delta method, cận Cramer-Rao đến định lý Slutsky để thu được phân phối N(0,1).
>
> **💡 Deeper notes**
> - Để tỷ số hội tụ theo xác suất về 1 và áp dụng được Slutsky, các điều kiện chính quy (regularity conditions) cần đảm bảo đạo hàm cấp hai liên tục tại lân cận của θ và luật số lớn áp dụng được cho observed information.

**🔗 See also:** [Theorem 10.1.12 — statement and asymptotic normality](./101_point_estimation.md#node-n1mqtrr) · [Variance of MLEs — overview of estimation via Fisher information](./101_point_estimation.md#node-iwgmm5t) · [Definition 10.1.11 — attaining the Cramér-Rao lower bound](./101_point_estimation.md#node-bgijdqy) · [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](./73_methods_of_evaluating_estimators.md#node-sttybm4) · [Theorem 7.3.9 — proof (2/2): deriving Cramér-Rao bound using Cauchy-Schwarz](./73_methods_of_evaluating_estimators.md#node-bevjtm7)

<br>

<a id="node-wgk17b3"></a>

#### Approximate MLE intervals — recall of confidence interval concepts
<sub>Khoảng MLE xấp xỉ — nhắc lại khái niệm khoảng tin cậy</sub>

<p align="center"><kbd><img src="assets/tfz87rmb7bh.png" width="80%"></kbd></p>

> [!NOTE]
> Active recall confidence interval là gì:
>
>
>
> Trong sách này, mình hiểu chap 7,8,9 lần lượt giới thiệu 3 bài toán statistical inference: Cho random sample X1,...Xn iid \~ f(x|θ) và muốn suy luận ra giá trị của θ. Với **point estimation**, ta muốn xây dựng một hàm W(𝐗), để estimate cho giá trị θ, để rồi khi bỏ vào observed value của 𝐗 = 𝐱, ta sẽ có W(𝐱) là một point estimate value của θ.
>
>
>
> Với **hypothesis testing**, ta muốn xây dựng một hypothesis test, có bản chất chỉ là một decision rule, nhận vào giá trị observed value của 𝐗 (=𝐱) thì decision rule này sẽ đưa ra infercence là θ nằm trong Θ0 hay Θ0c (tức không reject H0 hay reject H0)
>
>
>
>
>
> Và cuối cùng, với interval estimation, ta muốn xây dựng một **random interval / random set** C(𝐗), có xác suất C(𝐗) chứa θ là bao nhiêu phần trăm mong muốn nào đó.
>
>
>
> Và khi θ là scalar, thì random set trở thành **random interval**, có dạng \[L(𝐗), U(𝐗)\].
>
>
>
> θ fixed unknonw
>
>
>
> Dĩ nhiên, trong cả ba bài toán, ta đều phải có các cách tiếp cận sao cho có được một estimator, hypothesis test, confidence interval tốt. Do đó người ta đặt ra các yếu tố để evaluate chất lượng của chúng. Với point estimation thì thông qua các tiêu chí như unbias và có variance thấp nhất có thể (đỉnh cao là có variance đạt mức đáy Cramer Rao Lower Bound), bên cạnh đó là các tính chất như consistent, efficient, robustness. Với test thì ta muốn có level α test giúp khống chế Type I error, cũng như Type II error.
>
>
>
> Thì với confidence interval cũng vậy, ta muốn xây dựng một interval mà xác suất bắt được, chứa được h(θ) sẽ đạt mức nào đó.
>
>
>
> Do đó, ta giả sử muốn một confidence set có P(L(𝐗) ≤ h(θ) ≤ U(𝐗)) ≈ 1-α
>
>
>
> Thế thì, vì \[h(θ^) - h(θ)\] / √Var^(h(θ^|θ)) → (d) n(0,1) nên:
>
>
>
> đại khái là khi n lớn ta có thể coi nó như Z \~ n(0,1)
>
>
>
> Từ đó để có một confidence interval có xác suất bắt được h(θ) xấp xỉ 1-α (ví dụ α = 0.05, 1 - α = 0.95) ta làm như sau:
>
>
>
> Đó là L(𝐗) = h(θ^) - z\_α/2 √Var^(h(θ^|θ)) và
>
>
>
> U(𝐗) = h(θ^) + z\_α/2 √Var^(h(θ^|θ))
>
>
>
> Vì khi đó: P(L(𝐗) ≤ h(θ) ≤ U(𝐗)))
>
>
>
> = P(h(θ^) - z\_α/2 √Var^(h(θ^|θ)) ≤ h(θ) ≤ h(θ^) + z\_α/2 √Var^(h(θ^|θ)))
>
>
>
> = P(-z\_α/2 ≤ \[h(θ^) - h(θ)\] / √Var^(h(θ^|θ)) ≤ z\_α/2 )
>
>
>
> khi n → inf thì:
>
>
>
> P(-z\_α/2 ≤ \[h(θ^) - h(θ)\] / √Var^(h(θ^|θ)) ≤ z\_α/2 )
>
>
>
> → P(-z\_α/2 ≤ Z ≤ z\_α/2) và cái này = 1-α
>
>
>
> Như vậy khi n lớn P(h(θ^) - z\_α/2 √Var^(h(θ^|θ)) ≤ h(θ) ≤ h(θ^) + z\_α/2 √Var^(h(θ^|θ))) ≈ 1 - α.
>
>
>
> (Nhớ lại khái niệm z\_α, nó là mốc mà P(Z ≥ z\_α), tức phần đồ thị pdf từ mốc z\_α trở đi = α. Và vì tính đối xứng của n(0,1) nên P(Z ≤ -z\_α) cũng = α. Như vậy thì:
>
>
>
> P(-z\_α/2 ≤ Z ≤ z\_α/2 ) = 1 - P(Z ≤ -z\_α/2) - P(Z ≥ z\_α/2) = 1 - α/2 - α/2 = 1 - α.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hệ thống hóa bài bản mối liên hệ giữa ước lượng điểm, kiểm định giả thuyết và ước lượng khoảng, đồng thời biến đổi đại số để tìm khoảng tin cậy tiệm cận hoàn toàn chính xác.
>
> **✓ Strengths**
> - Khái quát hóa mạch lạc bức tranh tổng quan của suy diễn thống kê từ ước lượng điểm đến khoảng tin cậy.
> - Biến đổi chuẩn xác các bất đẳng thức xác suất để đưa khoảng tin cậy về dạng chuẩn hóa hội tụ theo phân phối.
> - Giải thích cặn kẽ ý nghĩa hình học và tính đối xứng của giá trị tới hạn z_{alpha/2} trên phân phối chuẩn tắc.
>
> **💡 Deeper notes**
> - Trong tài liệu gốc, định lý Slutsky đóng vai trò mấu chốt để thay thế phương sai lý thuyết Var(h(theta^)|theta) bằng ước lượng nhất quán của nó là Var^(h(theta^)|theta) mà vẫn bảo toàn sự hội tụ về n(0, 1).
> - Ký hiệu Var^(h(theta^)|theta) là một thống kê (statistic) tính từ dữ liệu mẫu X (thường bằng cách thay theta bằng theta^ trong biểu thức phương sai tiệm cận), đảm bảo hai đầu mút L(X) và U(X) không còn phụ thuộc vào tham số chưa biết theta.

<br>

<a id="node-0r0xeb1"></a>

##### Example 10.4.1 — approximate confidence interval for the odds ratio
<sub>Ví dụ 10.4.1 — khoảng tin cậy xấp xỉ cho tỉ số chênh</sub>

<p align="center"><kbd><img src="assets/ksosx16co1.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, cái ví dụ này là sao?
>
>
>
> Cực đơn giản thôi: Bài toán cho random sample iid X1,....Xn \~ Bern(p)
>
>
>
> Bằng cách thay p bởi p̂ (MLE của p) ta có được một MLE của odds ratio p/(1-p): p̂/(1-p̂)
>
>
>
> Và ta cũng có estimate của Var\[p̂/(1-p̂)\], kí hiệu Var^\[p̂/(1-p̂)\] ≈ p̂ /n(1-p̂)³
>
>
>
> (công thức này ở đâu ra? mình sẽ active recall làm lại ở dưới)
>
>
>
> Nên ta có thể dùng tính chất: nói rằng nếu Wn là MLE của θ và Sn là một consistent estimator của SD(Wn) thì (Wn - θ)/Sn → (d) Z \~ n(0,1) (cái này đã nói nhiều lần trong các ví dụ về Wald test) để tạo một confidence interval có P\_θ(confidence interval chứa được θ) ≈ 1-α như sau:
>
>
>
> Đầu tiên nếu ta có Z \~ n(0,1) thì, theo định nghĩa của z\_α thì:
>
>
>
> P(Z ≤ -z\_α/2) + P(Z ≥ z\_α/2) = α/2 + α/2 = α
>
>
>
> ⇒ P(-z\_α/2 ≤ Z ≤ z\_α/2) = 1-α
>
>
>
> Mà (Wn - θ)/Sn → (d) Z \~ n(0,1), nên khi n lớn P(-z\_α/2 ≤ (Wn - θ)/Sn ≤ z\_α/2) ≈ 1-α
>
>
>
> ⇔ P(-z\_α/2 ≤ (p̂/(1-p̂) - p/(1-p)) / √\[p̂ /n(1-p̂)³\] ≤ z\_α/2) ≈ 1-α
>
>
>
> ⇔ P(-z\_α/2 √\[p̂ /n(1-p̂)³\] ≤ p̂/(1-p̂) - p/(1-p) ≤ z\_α/2 √\[p̂ /n(1-p̂)³\]) ≈ 1-α
>
>
>
> ⇔ P(p̂/(1-p̂) - z\_α/2 √\[p̂ /n(1-p̂)³\] ≤ p/(1-p) ≤ p̂/(1-p̂) + z\_α/2 √\[p̂ /n(1-p̂)³\]) ≈ 1-α
>
>
>
> Và như vậy \[ L(𝐗) = p̂/(1-p̂) - z\_α/2 √\[p̂ /n(1-p̂)³\]; U(𝐗) = p̂/(1-p̂) + z\_α/2 √\[p̂ /n(1-p̂)³\] \] sẽ là một confidence interval có xác suất chứa true value của odds rations p/(1-p) là 1-α
>
>
>
> ---
>
>
>
> Thử làm lại vì sao Var^\[p̂/(1-p̂)\] ≈ p̂ /n(1-p̂)³
>
>
>
> Đại ý là dùng tính chất nói rằng nếu Wn là MLE của τ(θ) thì nó là một asymptotically efficient estimator của τ(θ), mà theo định nghĩa của khái niệm này, thì tức là phương sai tiệm cận của Wn là bằng Cramer Rao Lower Bound: ν(θ) = \[d/dθ τ(θ)\]² / I1(θ), với I1(θ) là information number của sample size 1, = E\_θ\[(∂/∂θ log L(θ|X))²\].
>
>
>
> Ở đây τ(p) = p/(1-p) ⇒ τ'(p) = \[(d/dp p)(1-p) - p\[d/dp (1-p)\] / (1-p)² = (1-p+p)/(1-p)² = 1/(1-p)²
>
>
>
> ⇒ \[τ'(p)\]² = 1/(1-p)⁴
>
>
>
> Vậy Avar(Wn) = 1/\[(1-p)⁴I1(p)\], trong đó Wn = p̂/(1-p̂) là MLE estimate của τ(p) = p/(1-p)
>
>
>
> Theo định nghĩa của phương sai tiệm cận, cái này cũng được thể hiện bởi:
>
>
>
> √n(Wn - τ(θ)) → (d) n(0, 1/(1-p)⁴I1(p))
>
>
>
> Nên khi n lớn, nVar(Wn) ≈ 1/(1-p)⁴I1(p) ⇔ Var(Wn) ≈ 1/(1-p)⁴In(p)
>
>
>
> Xét In(p): là information number của sample size n, = E\_θ\[(∂/∂θ log L(θ|𝐗))²\]
>
>
>
> Xét trước ∂/∂θ log f(𝐗|θ)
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
> = ∂/∂θ Σi log \[(θ^Xi)(1-θ)^(1-Xi)\]
>
>
>
> = ∂/∂θ Σi {log (θ^Xi) + log \[(1-θ)^(1-Xi)\]}
>
>
>
> = ∂/∂θ Σi {Xi log θ + (1-Xi) log (1-θ)}
>
>
>
> = ∂/∂θ { Σi Xi log θ + Σi (1-Xi) log (1-θ)}
>
>
>
> = (Σi Xi) ∂/∂θ log θ + \[Σi (1-Xi)\] ∂/∂θ log (1-θ)
>
>
>
> = (Σi Xi) / θ - (n-ΣiXi) / (1-θ)
>
>
>
> = n \[ X̄ / θ - (1-X̄) / (1-θ)\]
>
>
>
> = n \[ X̄ (1-θ) - θ(1-X̄)\] / \[θ(1-θ)\]
>
>
>
> = n \[ X̄ -X̄ θ - θ+θX̄ \] / \[θ(1-θ)\]
>
>
>
> = n(X̄ -θ) / \[θ(1-θ)\]
>
>
>
> ⇒ E\_θ\[(∂/∂θ log L(θ|𝐗))²\] = E\_θ\[(n(X̄ -θ) / \[θ(1-θ)\])²\]
>
>
>
> = E\_θ\[n²(X̄ -θ)² / \[θ(1-θ)\]²\]
>
>
>
> = n² E\_θ\[(X̄ -θ)²\] / \[θ(1-θ)\]²
>
>
>
> E\_θ\[(X̄ -θ)²\] chính là Var(X̄), theo công thức = Var(X)/n
>
>
>
> Thay θ = p, In(p) = n² Var(X) / n\[p(1-p)\]²
>
>
>
> Với X \~ Bern(p), EX = p, E(X²) = 0² × (1-p) + 1² × p = p ⇒ Var(X) = EX² - (EX)² = p - p² = p(1-p)
>
>
>
> ⇒ .. = In(p) = \[n² p(1-p)\] / n\[p(1-p)\]² = n / \[p(1-p)\]
>
>
>
> ⇒ Var(Wn) = 1 / \[(1-p)⁴In(p)\] = 1 / {(1-p)⁴ n / \[p(1-p)\]}
>
>
>
> = \[p(1-p)\] / {n(1-p)⁴}
>
>
>
> = p / \[n(1-p)³\]
>
>
>
> ---
>
>
>
> Rồi, như vậy Var(Wn) = Var\[p̂/(1-p̂)\] ≈ p / \[n(1-p)³\]
>
>
>
> Thay p bởi p̂ ta có công thức xấp xỉ Var^(Wn) ≈ p̂ / \[n(1-p̂)³\]

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú cực kỳ xuất sắc và chi tiết! Bạn không chỉ hiểu đúng cách xây dựng khoảng tin cậy tiệm cận (Wald-type CI) mà còn tự chứng minh lại chính xác công thức phương sai tiệm cận thông qua Fisher Information và Delta Method.
>
> **✓ Strengths**
> - Hiểu bản chất việc áp dụng định lý giới hạn trung tâm kết hợp định lý Slutsky để dựng khoảng tin cậy Wald.
> - Tự suy luận (active recall) và tính toán đạo hàm, Fisher Information của phân phối Bernoulli cực kỳ chuẩn xác và mạch lạc.
> - Áp dụng chính xác phương pháp Delta (hoặc tính tiệm cận của MLE đạt CRLB) để tìm phương sai tiệm cận của hàm tham số tau(p).
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ, việc suy ra Var tiệm cận qua tau'(p)^2 / In(p) thực chất chính là Delta Method áp dụng cho phân phối tiệm cận của p_hat ~ N(p, p(1-p)/n).
> - Khoảng tin cậy này là khoảng tin cậy tiệm cận (approximate / asymptotic CI), độ tin cậy xấp xỉ 1 - alpha khi n đủ lớn và p không quá gần 0 hoặc 1.

**🔗 See also:** [Variance of MLEs — synthesis of asymptotic variance framework](./101_point_estimation.md#node-13p5sy2)

<br>

<a id="node-k8b5j5h"></a>

###### Score intervals — definition and asymptotic normality
<sub>Khoảng score — định nghĩa và tính chuẩn tiệm cận</sub>

<p align="center"><kbd><img src="assets/nm97oekcd8a.png" width="80%"></kbd></p>

> [!NOTE]
> Qua cái này, tác giả nói ta có thể dựng trên score statistic để xây dựng interval tốt hơn (nếu áp dụng được):
>
>
>
> Dựa vào việc Q(𝐗|θ) = ∂/∂θ log L(θ|𝐗) / √-E\_θ(∂²/∂θ² log L(θ|𝐗)) → (d) n(0,1).
>
>
>
> Giải thích chỗ này:
>
>
>
> ∂/∂θ log L(θ|𝐗) gọi là score statistic, được nhắc đến lần đầu tiên trong phần ta nói về score test. Thế thì đại ý là, cái statistic này nó có đặc điểm là kì vọng của nó bằng 0 (đã được chứng minh trong 7.3.2, tí mình sẽ chứng minh lại). Bên cạnh đó, variance của nó, chính là In(θ) (information number của sample size n). Và hơn nữa, bản thân nó có thể chỉ ra là một sample mean. Từ đó, ta có thể dùng CLT: (X̄ - E\[X\])/SD(X) → (d) n(0,1) để xây dựng score test hoặc score interval.
>
>
>
> Nó là sample mean: ∂/∂θ log L(θ|𝐗) = ∂/∂θ log f(𝐗|θ) (theo định nghĩa likelihood)
>
>
>
> = ∂/∂θ log Πi f(Xi|θ) (tính iid)
>
>
>
> = ∂/∂θ Σi log f(Xi|θ) = Σi ∂/∂θ log f(Xi|θ)
>
>
>
> = Σi ∂/∂θ log f(Xi|θ)
>
>
>
> Tới đây có thể thấy nó là tổng của các random variable Yi = ∂/∂θ log f(Xi|θ), i = 1,2,...n. Nhân thêm và chia bớt n, ta sẽ có ∂/∂θ log L(θ|𝐗) là nȲ
>
>
>
> ---
>
>
>
> Kì vọng của Y = ∂/∂θ log L(θ|X) sẽ bằng 0:
>
>
>
> ∂/∂θ log L(θ|X) = (1/L(θ|X)) ∂/∂θ L(θ|X) = ∂/∂θ L(θ|X) / L(θ|X) (chain rule của đạo hàm)
>
>
>
> Nhìn thế này: Y chỉ là một random variable có dạng là một hàm g(x) áp lên random variable X, với g(x) = ∂/∂θ L(θ|x) / L(θ|x). Nên áp dụng LOTUS (xem link tới bài giảng LOTUS trong Stat110) ta có thể tính kì vọng của Y: E\[Y\] = ∫g(x)f(x)dx, và vì X \~ f(x|θ), nên E\[Y\] sẽ phụ thuộc θ, E\_θ\[Y\]:
>
>
>
> ⇒ E\[Y\] = E\_θ\[∂/∂θ log L(θ|X)\] = E\_θ\[(1/L(θ|X)) ∂/∂θ L(θ|X)\]
>
>
>
> =∫\[(1/L(θ|x)) ∂/∂θ L(θ|x)\] f(x|θ) dx
>
>
>
> Dùng định nghĩa hàm likelihood: Likelihood chỉ là hàm số đo độ hợp lý của θ khi quan sát thấy giá trị cụ thể của data, và có thể là một quan sát (X=x) hoặc n quan sát (𝐗=𝐱). Nên ở đây L(θ|x) là độ hợp lí của θ khi quan sát thấy X = x, và được định nghĩa bởi pdf/pmf của data tại giá trị quan sát, f(x|θ).
>
>
>
> =∫\[(1/f(x|θ)) ∂/∂θ L(θ|x)\] f(x|θ) dx
>
>
>
> =∫ ∂/∂θ L(θ|x) dx (triệt tiêu f(x|θ))
>
>
>
> =∫ ∂/∂θ f(x|θ) dx (lại dùng định nghĩa likelihood)
>
>
>
> =∂/∂θ \[∫ f(x|θ) dx\] (đổi chỗ đạo hàm và tích phân, điều này không luôn đúng nhưng ở đây ta assume là đủ điều kiện)
>
>
>
> =∂/∂θ \[1\]
>
>
>
> = 0 (đạo hàm của constant không phụ thuộc θ).
>
>
>
> ---
>
>
>
> Tiếp, xét Var(Y), trong Stat110 (Xem link), theo công thức thứ hai Var(Y) = E(Y²) - (EY)² = E(Y²) (do mean đã = 0)
>
>
>
> = E\_θ\[(∂/∂θ log L(θ|X))²\]
>
>
>
> và cái này, theo định nghĩa, chính là information number (xem link), theo một bổ đề (Lemma 7.3.11) ta có:
>
>
>
> E\_θ\[(∂/∂θ log L(θ|X))²\] = - E\_θ\[∂²/∂θ² log L(θ|X)\]
>
>
>
> Vậy Var(Y) = - E\_θ\[∂²/∂θ² log L(θ|X)\]
>
>
>
> Bên cạnh đó, cũng có thể chứng minh nI1(θ) = In(θ) ), gọi là information number of sample size n, tức là:
>
>
>
> n E\_θ\[(∂/∂θ log L(θ|X))²\] = E\_θ\[(∂/∂θ log L(θ|𝐗))²\]
>
>
>
> và again theo bổ đề 7.3.11, = - E\_θ\[∂²/∂θ² log L(θ|𝐗)\])
>
>
>
> Từ tất cả những điều này, tổng hợp lại ta sẽ áp dụng CLT như sau:
>
>
>
> CLT nói rằng nếu random sample X1,...Xn có EX = μ, Var(X) = σ² &lt; ∞, thì:
>
>
>
> √n(X̄ - μ)/σ → (d) n(0,1)
>
>
>
> Nên ở đây ta có Y1,...Yn iid, có EY = 0, Var(Y) = I1(θ) nên:
>
>
>
> √n(Ȳ - 0)/√I1(θ) → (d) n(0,1)
>
>
>
> Thay ∂/∂θ log L(θ|𝐗) = nȲ ⇔ Ȳ = (1/n) ∂/∂θ log L(θ|𝐗)
>
>
>
> √n((1/n) ∂/∂θ log L(θ|𝐗) - 0)/√I1(θ) → (d) n(0,1)
>
>
>
> ⇔ ∂/∂θ log L(θ|𝐗) / √n√I1(θ) → (d) n(0,1)
>
>
>
> ⇔ ∂/∂θ log L(θ|𝐗) / √In(θ) → (d) n(0,1)
>
>
>
> Thay In(θ) = - E\_θ\[∂²/∂θ² log L(θ|𝐗)\]
>
>
>
> ⇔ ∂/∂θ log L(θ|𝐗) / √-E\_θ\[∂²/∂θ² log L(θ|𝐗)\] → (d) n(0,1)
>
>
>
> ---
>
>
>
> Như vậy, ta hiểu được vì sao, dựa vào đâu Q(𝐗|θ) → (d) n(0,1). Có thể nhắc lại một nhận định đã từng nói: rằng cái này, là dựa vào thuần túy CLT, khác với các Wald statistic, sẽ cần dựa vào một MLE (để rồi dựa vào tính hiệu quả tiệm cận của nó)
>
>
>
> ---
>
>
>
> Như vậy áp dụng cái này, thì để có confidence interval có xác suất chứa được θ xấp xỉ 1-α ta sẽ xài threshold z:
>
>
>
> Lập luận quen thuộc:
>
>
>
> Ta có (theo định nghĩa của z\_α/2): P(-z\_α/2 ≤ Z ≤ z\_α/2) = 1-α
>
>
>
> ⇒ P(-z\_α/2 ≤ Q(𝐗|θ) ≤ z\_α/2) ≈ 1-α (a)
>
>
>
> ⇒ {θ: -z\_α/2 ≤ Q(𝐱|θ) ≤ z\_α/2} chính là confidence set có xác suất chứa θ xấp xỉ 1-α (b)
>
>
>
> Giải thích thêm chỗ này, từ (a) dẫn tới (b) là sao?
>
>
>
> Cần hiểu trong bài toán confidence interval hoặc interval estimation, cái ta cần tìm là một random set C(𝐗), sao cho xác suất nó (random quantity) chứa được θ (fixed & unknown) đạt mức nào đó, ví dụ 1-α: P(C(𝐗) chứa θ) hay P(θ ∈ C(𝐗)) = 1-α. Cần nhấn mạnh θ không phải biến ngẫu nhiên, và yếu tố ngẫu nhiên là random set C(𝐗), vì nếu coi θ là biến ngẫu nhiên, ta sẽ bước sang Bayesian approach, khi đó không gọi là confidence set mà gọi là credible set. Tiếp, thế thì khi C(𝐗) có dạng một interval, ta gọi nó là confidence interval, có dạng tạo bởi hai random variable L(𝐗), U(𝐗): \[L(𝐗), U(𝐗)\].
>
>
>
> Thấy thì ở đây ta có P(-z\_α/2 ≤ Q(𝐗|θ) ≤ z\_α/2) = 1-α
>
>
>
> Đặt A(θ) = {𝐱: -z\_α/2 ≤ Q(𝐱|θ) ≤ z\_α/2} và
>
>
>
> Đặt C(𝐱) = {θ: -z\_α/2 ≤ Q(𝐱|θ) ≤ z\_α/2}
>
>
>
> Thì 𝐱 ∈ A(θ) khi và chỉ khi θ ∈ C(𝐱)
>
>
>
> Mà -z\_α/2 ≤ Q(𝐗|θ) ≤ z\_α/2 có bản chất là {𝐱: -z\_α/2 ≤ Q(𝐗|θ) ≤ z\_α/2}
>
>
>
> nên P(-z\_α/2 ≤ Q(𝐗|θ) ≤ z\_α/2) = P({𝐱: -z\_α/2 ≤ Q(𝐗|θ) ≤ z\_α/2})
>
>
>
> và P({𝐱: -z\_α/2 ≤ Q(𝐗|θ) ≤ z\_α/2}) = P({𝐱: 𝐱 ∈ A(θ)}) = P(𝐗 ∈ A(θ))
>
>
>
> Và vì 𝐱 ∈ A(θ) ⇔ θ ∈ C(𝐱)
>
>
>
> Nên P(𝐗 ∈ A(θ)) = P(θ ∈ C(𝐗))
>
>
>
> Vậy P(𝐗 ∈ A(θ)) = 1-α nên P(θ ∈ C(𝐗)) = 1-α, nên C(𝐱) = {θ: -z\_α/2 ≤ Q(𝐱|θ) ≤ z\_α/2} là tập có xác suất chứa θ bằng 1-α

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích rất sâu sắc và chính xác về mặt toán học từ việc phân rã score statistic thành tổng iid để áp dụng CLT đến kỹ thuật đảo test statistic để suy ra confidence set.
>
> **🟡 Minor issues**
>
> **1.** *"Và hơn nữa, bản thân nó có thể chỉ ra là một sample mean... Tới đây có thể thấy nó là tổng của các random variable Yi = ∂/∂θ log f(Xi|θ), i = 1,2,...n. Nhân thêm và chia bớt n, ta sẽ có ∂/∂θ log L(θ|𝐗) là nȲ"*
>
> Về mặt thuật ngữ, ∂/∂θ log L(θ|𝐗) là tổng (nȲ) chứ không phải trực tiếp là sample mean (Ȳ). Dù sau đó bạn đã viết chính xác là nȲ, câu mở đầu nói 'bản thân nó là một sample mean' có thể hơi thiếu chặt chẽ một chút.
>
>
> **✓ Strengths**
> - Hiểu rất rõ và chứng minh chi tiết việc kỳ vọng của score function bằng 0 dựa trên việc hoán đổi đạo hàm và tích phân.
> - Chứng minh chặt chẽ phân phối tiệm chuẩn của Q(X|θ) thuần túy thông qua CLT cho tổng các biến ngẫu nhiên iid.
> - Giải thích xuất sắc bản chất của confidence set qua việc đảo test acceptance region (inverting the test statistic) và phân biệt rành rọt giữa Frequentist confidence set và Bayesian credible set.
>
> **💡 Deeper notes**
> - Việc hoán đổi đạo hàm và tích phân (hoặc tổng) đòi hỏi các điều kiện chính quy (regularity conditions), cụ thể là miền giá trị của X (support) không được phụ thuộc vào tham số θ (ví dụ: không áp dụng được trực tiếp cho Uniform(0, θ)).
> - Tập hợp C(x) = {θ: |Q(x|θ)| ≤ z_{α/2}} là một confidence set; để nó trở thành một 'interval' liên tục [L(x), U(x)], hàm Q(x|θ) thường cần đơn điệu theo θ trên không gian tham số.

**🔗 See also:** [Score test — definition and zero mean of score statistic](./103_hypothesis_testing.md#node-wzyceag) · [Lec 14: Location, Scale, Lotus *(STAT110_Havard)*](../stat110_havard/lec_14_location_scale_lotus.md#node-2oglyyh) · [Variance & SD — motivation and failure of unsquared difference *(STAT110_Havard)*](../stat110_havard/lec_12_discrete_vs_continuous_the_uniform.md#node-cmnrs7p) · [CRLB calculation — meaning: fisher information and information inequality](./73_methods_of_evaluating_estimators.md#node-ihoar4m) · [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](./73_methods_of_evaluating_estimators.md#node-sttybm4) · [Theorem 9.2.2 — geometric mapping between sample and parameter spaces](./92_methods_of_finding_interval_estimators.md#node-cebe6p1)

<br>

<a id="node-ggsgt5l"></a>

###### Score intervals — asymptotic optimality property
<sub>Khoảng score — tính tối ưu tiệm cận</sub>

<p align="center"><kbd><img src="assets/7fsm59kr82d.png" width="80%"></kbd></p>

> [!NOTE]
> Chưa hiểu lắm, quay lại sau.

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **0/100** · ✗ Fix first
>
> Ghi chú chưa có nội dung ghi nhận hay phân tích kiến thức nào từ tài liệu. Bạn hãy quay lại đọc hiểu phần kỳ vọng, phương sai của hàm điểm và tính tối ưu tiệm cận của khoảng tin cậy Wilks rồi tóm tắt lại nhé.
>
> **🔴 Critical issues**
>
> **1.** *"Chưa hiểu lắm, quay lại sau."*
>
> Ghi chú chưa chứa bất kỳ nội dung, suy luận hay tóm tắt kiến thức nào để thể hiện việc tiếp thu bài học.
>
>
> **💡 Deeper notes**
> - Đoạn tài liệu chỉ ra rằng thống kê $Q(\mathbf{X}|\theta)$ dựa trên hàm điểm (score function) chuẩn hóa có kỳ vọng bằng 0 và phương sai bằng 1 (khớp với hai moment đầu của phân phối chuẩn tắc $N(0, 1)$).
> - Định lý của Wilks (1938) chứng minh rằng các khoảng tin cậy xây dựng từ phương pháp này đạt tính tối ưu tiệm cận (ngắn nhất tiệm cận trong một lớp khoảng tin cậy nhất định).

<br>

<a id="node-xi6jvh6"></a>

###### Example 10.4.2 — score statistic derivation for binomial
<sub>Ví dụ 10.4.2 — đạo hàm thống kê score cho phân phối nhị thức</sub>

> ▶ **Video 2/4** bắt đầu ở note này (note 7/15) · [↑ Video 1](#node-tsuffya) · [Video 3 ↓](#node-9xoyatw) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/nfjlp2uguw8.png" width="80%"></kbd></p>

> [!NOTE]
> Y = Σi Xi, Xi \~ Bern(p)
>
>
>
> Ở phần trước mình đã hiểu rằng Q(𝐗|θ) = ∂/∂θ log L(θ|𝐗) / √-E\_θ(∂²/∂θ² log L(θ|𝐗)) → (d) n(0,1)
>
>
>
> Áp dụng vào đây. Với Xi \~ Bern(p)
>
>
>
> ⇒ L(θ|𝐗) = f(𝐗|θ) = Πi f(Xi|θ) ⇒ ∂/∂θ log L(θ|𝐗) = ∂/∂θ log Πi f(Xi|θ)
>
>
>
> = ∂/∂p Σi log f(Xi|p)
>
>
>
> thay pmf của Bern(p) vô: P(X=1) = p, P(X=0) = 1-p ⇒ P(X=x) = (p^x)(1-p)^(1-x)
>
>
>
> = ∂/∂p Σi log \[(p^Xi)(1-p)^(1-Xi)\]
>
>
>
> = ∂/∂p \[Σi log(p^Xi) + Σi log(1-p)^(1-Xi)\]
>
>
>
> = ∂/∂p \[Σi Xi log(p) + Σi (1-Xi)log(1-p)\]
>
>
>
> = ∂/∂p {log(p)(Σi Xi) + \[log(1-p)\] Σi (1-Xi)}
>
>
>
> = \[∂/∂p log(p)\] × (Σi Xi) + \[∂/∂p log(1-p)\] × Σi (1-Xi)}
>
>
>
> (∂/∂p log(1-p) = ∂/∂(1-p) log(1-p) . ∂/∂p (1-p) = -1/(1-p) (-1) = 1/(1-p)
>
>
>
> = (Σi Xi)/p - Σi (1-Xi)/(1-p)
>
>
>
> = (Σi Xi)/p - (n-Σi Xi)/(1-p)
>
>
>
> = Y/p - (n-Y)/(1-p)
>
>
>
> = \[Y(1-p) - p(n-Y)\]/p(1-p)
>
>
>
> = (Y-Yp - pn+pY)/p(1-p)
>
>
>
> = (Y-pn)/p(1-p)
>
>
>
> Viết lại ∂/∂θ log L(θ|𝐗) = (Y-pn)/p(1-p)
>
>
>
> ---
>
>
>
> Còn mẫu số:  √-E\_θ(∂²/∂θ² log L(θ|𝐗)):
>
>
>
> ∂/∂p log L(θ|𝐗) = Y/p - (n-Y)/(1-p)
>
>
>
> ⇒ ∂²/∂p² log L(θ|𝐗) = ∂/∂p (Y/p) - ∂/∂p\[(n-Y)/(1-p)\]
>
>
>
> = Y ∂/∂p (1/p) - (n-Y) ∂/∂p\[1/(1-p)\]
>
>
>
> = Y (-1/p²) - (n-Y) \[-1/(1-p)² × (-1)\]
>
>
>
> = -Y/p² - (n-Y)/(1-p)²
>
>
>
> ⇒ E_p\[∂²/∂p² log L(θ|𝐗)\] = E_p\[-Y/p² - (n-Y)/(1-p)²\]
>
>
>
> = E_p\[-Y/p²\] - E_p\[(n-Y)/(1-p)²\] (linearity)
>
>
>
> = -E_p\[Y\]/p² - E_p\[n-Y\]/(1-p)² (linearity: E\[cX\] = cE\[X\])
>
>
>
> (E_p\[Y\] = E_p\[Σi Xi\] = Σi E_p\[Xi\] = Σi p = np
>
>
>
> = -np/p² - (n-np)/(1-p)²
>
>
>
> = -n/p - n(1-p)/(1-p)²
>
>
>
> = -n/p - n/(1-p)
>
>
>
> = \[-n(1-p) - np\]/p(1-p)
>
>
>
> = \[-n+ np - np\]/p(1-p)
>
>
>
> = -n/p(1-p)
>
>
>
> ⇒ -E_p\[∂²/∂p² log L(θ|𝐗)\] = n/p(1-p)
>
>
>
> ⇒ √-E_p\[∂²/∂p² log L(θ|𝐗)\] = √\[n/p(1-p)\]
>
>
>
> Vậy Q(𝐗|p) = \[(Y-pn)/p(1-p)\] / √\[n/p(1-p)\]
>
>
>
> Y = Σi Xi = np̂, p̂ = (Σi Xi) / n
>
>
>
> ..= \[(np̂ -pn) / p(1-p)\] / √\[n/p(1-p)\]
>
>
>
> = \[n(p̂ -p)\] / \[p(1-p)\] × \[√p(1-p) / √n\]
>
>
>
> = \[n(p̂ -p)\] / \[√p(1-p)\] × \[1 / √n\]
>
>
>
> = \[n(p̂ -p)\] / √\[np(1-p)\]
>
>
>
> = √n(p̂ -p) / √\[p(1-p)\]
>
>
>
>
>
> ---
>
>
>
> Dựa vào việc ta đã nhờ CLT chứng minh Q(𝐗|p) → (d) Z \~ n(0,1)
>
>
>
> P(Z ≤ -z\_α/2 ∪ z\_α/2 ≤ Z) = α
>
>
>
> ⇒ P(|Z| ≤ z\_α/2) = 1 - α
>
>
>
> ⇒  P(|√n(p̂ -p) / √\[p(1-p)\] | ≤ z\_α/2) ≈ 1 - α đây chính là 10.4.4 (mình chỉ là để √n trên tử thay vì lộn nó dưới mẫu.
>
>
>
> Và đến đây ta chỉ việc giải tìm p thỏa: |√n(p̂ -p) / √\[p(1-p)\]| ≤ z\_α/2
>
>
>
> bằng cách bình phương hai vế ta có:  {√n(p̂ -p) / √\[p(1-p)\]}² ≤ (z\_α/2)²
>
>
>
> ⇔ n(p̂ -p)² / \[p(1-p)\] ≤ (z\_α/2)²
>
>
>
> ⇔ n(p̂ -p)² ≤ (z\_α/2)² p(1-p)
>
>
>
> ⇔ np̂ ² - 2np̂p + np² ≤ (z\_α/2)² p - (z\_α/2)²p²
>
>
>
> ⇔ np̂ ² - 2np̂p - (z\_α/2)² p + np² + (z\_α/2)²p² ≤ 0
>
>
>
> ⇔ \[n + (z\_α/2)²\]p² - \[2np̂ + (z\_α/2)²\]p + np̂ ² ≤ 0
>
>
>
> và ta sẽ giải ra được khoảng (interval) chứa p

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=t5L8jQeG_nU)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc và chi tiết; bạn đã tự mình triển khai toàn bộ các bước đạo hàm hàm score, tính Fisher information và thiết lập chính xác phương trình bậc hai theo p để đảo ngược thống kê kiểm định.
>
> **✓ Strengths**
> - Đạo hàm log-likelihood và tính kỳ vọng của đạo hàm bậc hai để ra Fisher information rất chuẩn xác, mạch lạc từng bước.
> - Biến đổi đại số đưa về dạng thống kê kiểm định chuẩn hoá Q(X|p) hoàn toàn chính xác.
> - Thiết lập bất phương trình bậc hai theo p đúng chuẩn để chuẩn bị giải ra khoảng tin cậy Wilson score.
>
> **💡 Deeper notes**
> - Ký hiệu phân phối chuẩn nên dùng N(0, 1) hoặc chữ in hoa thay vì n(0, 1) để tránh nhầm lẫn với cỡ mẫu n.
> - Hệ số của p² là n + (z_α/2)² luôn dương, do đó tập nghiệm của bất phương trình bậc hai dạng A*p² + B*p + C ≤ 0 sẽ là đoạn nằm giữa hai nghiệm thực [p_lower, p_upper], bảo đảm khoảng tin cậy luôn đóng và bị chặn.

<br>

<a id="node-9xoyatw"></a>

###### Example 10.4.2 — inverting the score test to obtain the interval
<sub>Ví dụ 10.4.2 — nghịch đảo kiểm định score để tìm khoảng tin cậy</sub>

> ▶ **Video 3/4** bắt đầu ở note này (note 8/15) · [↑ Video 2](#node-xi6jvh6) · [Video 4 ↓](#node-entp6bp) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/xrnr79zbp8l.png" width="80%"></kbd></p>

> [!NOTE]
> Nói thêm vế ý này, vì sao lại gọi là cái interval trên là kết quả của việc inverting the score statistic.
>
>
>
> Trong ví dụ 10.3.6, ta có bài toán hypothesis testing: H0: p = p0 vs H1: p ≠ p0. Và ta dùng score statistic test:
>
>
>
> reject H0 nếu |(p̂n - p0) / √\[p0(1-p0)/n\]| ≥ z\_α/2
>
>
>
> Đây sẽ là một **test có size xấp xỉ α**. Vì sao?
>
>
>
> (Nói nhanh: vì |(p̂n - p0) / √\[p0(1-p0)/n\]| → (d) Z \~ n(0,1). Mà P(|Z| &gt; z\_α/2) = α nên P_p0(|(p̂n - p0) / √\[p0(1-p0)/n\]| &gt; z\_α/2) ≈ α
>
>
>
> Cũng là sup\_Θ0={p0} P_p0(𝐗 ∈ R) ≈ α
>
>
>
> Vậy nên theo định nghĩa, đây là test có size xấp xỉ α
>
>
>
> ---
>
>
>
> Và đi nghịch đảo cái test này ta sẽ có cái confidence interval hồi nãy.
>
>
>
> Là sao?
>
>
>
> Active recall lại lí thuyết:
>
>
>
> Giả sử ta có bài toán kiểm định H0: θ=θ0 (Θ0 = {θ0}) vs H1: θ≠θ0 và ta đã có cái test có level α, tức sup\_Θ0 P\_θ(𝐗 ∈ R) ≤ α.
>
>
>
> ⇔ sup\_{θ0} P\_θ(𝐗 ∈ R) ≤ α
>
>
>
> ⇔ P\_θ0(𝐗 ∈ R) ≤ α
>
>
>
> ⇔ 1 - P\_θ0(𝐗 ∈ Rc) ≤ α
>
>
>
> ⇔ P\_θ0(𝐗 ∈ Rc) ≥ 1 - α
>
>
>
> Đặt Rc = A(θ0) = {𝐱: accept H0}
>
>
>
> Và đặt C(𝐱) = {θ0: 𝐱 ∈ A(θ0)}
>
>
>
> thì dĩ nhiên là nếu 𝐱 ∈ A(θ0) thì θ0 ∈ C(𝐱)
>
>
>
> và nếu θ0 ∈ C(𝐱) thì 𝐱 ∈ A(θ0)
>
>
>
> Vậy nên 𝐱 ∈ A(θ0) ⇔ θ0 ∈ C(𝐱)
>
>
>
> Lại xét P\_θ0(𝐗 ∈ A(θ0)), có bản chất là P\_θ0({s ∈ Ω, 𝐗(s) = 𝐱: 𝐱 ∈ A(θ0)})
>
>
>
> Mà 𝐱 ∈ A(θ0) ⇔ θ0 ∈ C(𝐱)
>
>
>
> ⇒ {s ∈ Ω, 𝐗(s) = 𝐱: 𝐱 ∈ A(θ0)} = {s ∈ Ω, 𝐗(s) = 𝐱: θ0 ∈ C(𝐱)}
>
>
>
> ⇒ P({s ∈ Ω, 𝐗(s) = 𝐱: 𝐱 ∈ A(θ0)}) = P({s ∈ Ω, 𝐗(s) = 𝐱: θ0 ∈ C(𝐱)})
>
>
>
> ⇔ P\_θ0(𝐗 ∈ A(θ0)) = P\_θ0(θ0 ∈ C(𝐗)) và do đó, P\_θ0(θ0 ∈ C(𝐗)) ≥ 1 - α
>
>
>
> Vì θ0 có thể mang giá trị bất kì, nên C(𝐗) cũng là tập thỏa: inf\_Θ P\_θ(θ ∈ C(𝐗)) ≥ 1 - α suy ra C(𝐗) chính là confidence set có confidence coefficient = 1-α, gọi là 1-α confidence set.
>
>
>
> ---
>
>
>
> Với score statistic ta có cái level α test cho bài toán H0: p=p0 vs H1: p≠p0
>
>
>
> là reject H0 nếu |(p̂n - p0) / √\[p0(1-p0)/n\]| ≥ z\_α/2 
>
>
>
> cũng là R = {𝐱 ∈ 𝓧: |(p̂n - p0) / √\[p0(1-p0)/n\]| ≥ z\_α/2}
>
>
>
> nên acceptance region Rc = {𝐱 ∈ 𝓧: |(p̂n - p0) / √\[p0(1-p0)/n\]| &lt; z\_α/2}
>
>
>
> Ta đặt tập này là A(p0).
>
>
>
> Xét cái bất đẳng thức:
>
>
>
> |(p̂n - p0) / √\[p0(1-p0)/n\]| &lt; z\_α/2
>
>
>
> ⇔ (p̂n - p0)² / \[p0(1-p0)/n\] &lt; (z\_α/2)²
>
>
>
> ⇔ n(p̂n - p0)² &lt; (z\_α/2)² p0 (1-p0)
>
>
>
> ⇔ n(p̂n² + p0² - 2p̂np0) &lt; (z\_α/2)² p0 (1-p0)
>
>
>
> ⇔ np̂n² + np0² - n2p̂np0) &lt; (z\_α/2)² (p0-p0²)
>
>
>
> ⇔ np̂n² + np0² - n2p̂np0) &lt; (z\_α/2)² p0 - (z\_α/2)² p0²
>
>
>
> ⇔ np0² + (z\_α/2)² p0² - n2p̂np0) - (z\_α/2)² p0 &lt; -np̂n²
>
>
>
> ⇔ \[n + (z\_α/2)²\] p0² + \[-2np̂n - (z\_α/2)²\] p0 + np̂n² &lt; 0
>
>
>
> Tới đây, xét phương trình Ax² + Bx + C = 0, tính Δ = B² - 4AC. Nếu Δ &gt; 0, hai nghiệm là (-B ∓ √Δ)/2A
>
>
>
> Giải ra ta sẽ có: L(𝐱) ≤ p0 ≤ U(𝐱)
>
>
>
> Vậy |(p̂n - p0) / √\[p0(1-p0)/n\]| &lt; z\_α/2 ⇔ L(𝐱) ≤ p0 ≤ U(𝐱)
>
>
>
> Nếu A(p0) = {𝐱: |(p̂n - p0) / √\[p0(1-p0)/n\]| ≤ z\_α/2}
>
>
>
> và C(𝐱) = {p0: L(𝐱) ≤ p0 ≤ U(𝐱)}
>
>
>
> ta có 𝐱 ∈ A(p0) ⇔ p0 ∈ C(𝐱)
>
>
>
> Và reject H0 nếu |(p̂n - p0) / √\[p0(1-p0)/n\]| ≥ z\_α/2  là level α test nên:
>
>
>
> sup\_Θ0 P_p(𝐗 ∈ R) ≤ α
>
>
>
> ⇔ sup\_{p0} P_p(𝐗 ∈ R) ≤ α
>
>
>
> ⇔ P_p0(𝐗 ∈ R) ≤ α
>
>
>
> ⇔ 1- P_p0(𝐗 ∈ A(p0)) ≤ α
>
>
>
> ⇔ P_p0(𝐗 ∈ A(p0)) ≥ 1 - α
>
>
>
> Mà 𝐗 ∈ A(p0) có bản chất là {s ∈ Ω: 𝐗(s) ∈ A(p0)}
>
>
>
> = {s ∈ Ω, 𝐗(s) = 𝐱: |(p̂n - p0) / √\[p0(1-p0)/n\]| ≤ z\_α/2}
>
>
>
> Mà |(p̂n - p0) / √\[p0(1-p0)/n\]| ≤ z\_α/2 ⇔ L(𝐱) ≤ p0 ≤ U(𝐱)
>
>
>
> nên {s ∈ Ω, 𝐗(s) = 𝐱: |(p̂n - p0) / √\[p0(1-p0)/n\]| ≤ z\_α/2}
>
>
>
> = {s ∈ Ω, 𝐗(s) = 𝐱: L(𝐱) ≤ p0 ≤ U(𝐱)}
>
>
>
> ⇒ P_p0({s ∈ Ω, 𝐗(s) = 𝐱: |(p̂n - p0) / √\[p0(1-p0)/n\]| ≤ z\_α/2})
>
>
>
> = P_p0({s ∈ Ω, 𝐗(s) = 𝐱: L(𝐱) ≤ p0 ≤ U(𝐱)})
>
>
>
> ⇔ P_p0(𝐗 ∈ A(p0)) = P_p0(L(𝐗) ≤ p0 ≤ U(𝐗))
>
>
>
> Và P_p0(𝐗 ∈ A(p0)) ≥ 1 - α
>
>
>
> nên P_p0(L(𝐗) ≤ p0 ≤ U(𝐗)) ≥ 1 - α
>
>
>
> Do đó \[L(𝐗),U(𝐗)\] là approx 1 - α confidence interval

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=UO_2KJVR6fY)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã tái hiện và chứng minh rất chi tiết, mạch lạc toàn bộ cơ chế đảo ngược kiểm định (test inversion) từ kiểm định Score để thu được khoảng tin cậy (Wilson score interval).
>
> **🟡 Minor issues**
>
> **1.** *"nên acceptance region Rc = {𝐱 ∈ 𝓧: |(p̂n - p0) / √[p0(1-p0)/n]| < z_α/2} ... Nếu A(p0) = {𝐱: |(p̂n - p0) / √[p0(1-p0)/n]| ≤ z_α/2}"*
>
> Có sự hoán đổi nhỏ giữa dấu '<' và '≤' trong định nghĩa miền chấp nhận A(p0), tuy nhiên với các biến ngẫu nhiên liên tục hoặc phân phối xấp xỉ liên tục (Normal) thì xác suất tại biên bằng 0 nên không làm ảnh hưởng bản chất toán học.
>
>
> **✓ Strengths**
> - Biến đổi đại số chính xác phương trình bậc hai theo p0 từ bất đẳng thức của Score test statistic.
> - Chứng minh chặt chẽ mối liên hệ đối ngẫu x ∈ A(p0) ⇔ p0 ∈ C(x) cùng xác suất phủ (coverage probability) theo đúng định nghĩa chuẩn của Test Inversion.
> - Hiểu sâu sắc việc áp dụng supremum trên tập không gian giả thuyết đơn Θ0 = {p0}.
>
> **💡 Deeper notes**
> - Khoảng tin cậy thu được từ việc đảo ngược Score statistic ở đây chính là Wilson Score Interval, thường có độ phủ thực tế tốt hơn nhiều so với Wald Interval (khoảng tin cậy thông thường dùng p̂ ± z*SE) khi cỡ mẫu nhỏ hoặc p gần 0 và 1.

**🔗 See also:** [Score test — application to binomial proportion](./103_hypothesis_testing.md#node-3qjyz3i) · [Definition 9.1.4 — definitions of coverage probability and confidence coefficient](./91_introduction.md#node-hs10f26)

<br>

<a id="node-025zirs"></a>

###### LRT intervals — construction by inverting the likelihood ratio test
<sub>Khoảng LRT — cách xây dựng bằng nghịch đảo kiểm định tỉ số hợp lý</sub>

<p align="center"><kbd><img src="assets/m1mn5e2lpap.png" width="80%"></kbd></p>

> [!NOTE]
> Vì sao {θ: -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α} là approximate 1-α confidence interval?
>
>
>
> Vì ta có -2 log λ(𝐗) là statistic có tính chất: -2 log λ(𝐗) → (d) χ²1 (theo theorem 10.3.1, xem link)
>
>
>
> Tiếp, vì định nghĩa của χ²1,α:
>
>
>
> P(χ²1 ≥ χ²1,α) = α
>
>
>
> ⇔ P(χ²1 ≤ χ²1,α) = 1-α
>
>
>
> ⇒ P(-2 log λ(𝐗) ≤ χ²1,α) ≈ 1-α
>
>
>
> Mà -2 log λ(𝐗) ≤ χ²1,α có bản chất là {s ∈ Ω, 𝐗(s) = 𝐱: -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α}
>
>
>
> Mà -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α (1)
>
>
>
> ⇔ L(𝐱) ≤ θ ≤ U(𝐱) (2) với L(𝐱) và U(𝐱) là hai hàm nào đó ta derive được để (2) ⇔ (1)
>
>
>
> Và nếu đặt A(θ) = {𝐱: -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α}
>
>
>
> và C(𝐱) = {θ: L(𝐱) ≤ θ ≤ U(𝐱)}
>
>
>
> thì dĩ nhiên 𝐱 ∈ A(θ) ⇔ θ ∈ C(𝐱)
>
>
>
> Nên {s ∈ Ω, 𝐗(s) = 𝐱: -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α}
>
>
>
> = {s ∈ Ω, 𝐗(s) = 𝐱: L(𝐱) ≤ θ ≤ U(𝐱)}
>
>
>
> ⇒ P\_θ({s ∈ Ω, 𝐗(s) = 𝐱: -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α})
>
>
>
> = P\_θ({s ∈ Ω, 𝐗(s) = 𝐱: L(𝐱) ≤ θ ≤ U(𝐱)})
>
>
>
> ⇒ P\_θ(-2 log \[L(θ|𝐗)/L(θ̂ |𝐗)\] ≤ χ²1,α) = P\_θ(L(𝐗) ≤ θ ≤ U(𝐗))
>
>
>
> Mà P(-2 log λ(𝐗) ≤ χ²1,α) ≈ 1-α
>
>
>
> ⇒ P\_θ(L(𝐗) ≤ θ ≤ U(𝐗)) ≈ 1-α
>
>
>
> Vậy nên {θ: L(𝐱) ≤ θ ≤ U(𝐱)} cũng là {θ: -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α} chính là approximate 1-α confidence interval.
>
>
>
> ---
>
>
>
> Ý cuối nói 10.4.5 chỉ là highest likelihood region là sao?
>
>
>
> \-2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α
>
>
>
> ⇔  log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≥ -(1/2)χ²1,α
>
>
>
> ⇔  L(θ|𝐱)/L(θ̂ |𝐱) ≥ exp\[-(1/2)χ²1,α\]
>
>
>
> ⇔  L(θ|𝐱) ≥ L(θ̂ |𝐱) exp\[-(1/2)χ²1,α\]
>
>
>
> Vậy {θ: -2 log \[L(θ|𝐱)/L(θ̂ |𝐱)\] ≤ χ²1,α} = {θ: L(θ|𝐱) ≥ L(θ̂ |𝐱) exp\[-(1/2)χ²1,α\]}
>
>
>
> Và exp\[-(1/2)χ²1,α\] là số nhỏ hơn 1, vì sao? vì -(1/2)χ²1,α &lt; 0, mà đồ thị hàm eˣ có dạng gì: khi x từ -inf → 0 → inf, eˣ sẽ từ 0 → e^0 = 1 → inf. Vậy nên với -(1/2)χ²1,α &lt; 0 thì exp\[-(1/2)χ²1,α\] luôn nằm trong \[0,1\], khiến cho L(θ̂ |𝐱) exp\[-(1/2)χ²1,α\]} là giá trị mang ý nghĩa là một tỉ lệ nào đó của L(θ̂ |𝐱), ví dụ 0.8 L(θ̂ |𝐱)
>
>
>
> Từ đó,  {θ: L(θ|𝐱) ≥ L(θ̂ |𝐱) exp\[-(1/2)χ²1,α\]} mang ý nghĩa là: lấy tất cả các θ sao cho likelihood - độ hợp lí của θ luôn ở mức cao hơn mốc nào đó trở lên L(θ̂ |𝐱), ví dụ từ 0.8  L(θ̂ |𝐱) trở lên. Mà L(θ̂ |𝐱) là cái gì, chính là likelihood cao nhất (do θ̂ là MLE), nên cái khoảng này chính là tập hợp, vùng chứa các θ có likelihood cao nhất.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, lập luận chặt chẽ về mặt toán học thông qua nguyên lý đảo kiểm định (test inversion) và giải thích rõ bản chất không gian biến cố s ∈ Ω. Chỉ có một điểm lưu ý nhỏ là tập nghiệm có thể không luôn là một khoảng liên tục duy nhất nếu likelihood đa đỉnh.
>
> **🟡 Minor issues**
>
> **1.** *"-2 log [L(θ|𝐱)/L(θ̂ |𝐱)] ≤ χ²1,α (1) ⇔ L(𝐱) ≤ θ ≤ U(𝐱) (2)"*
>
> Phép tương đương này giả định ngầm rằng hàm likelihood đơn đỉnh (unimodal) theo θ. Nếu hàm likelihood có nhiều đỉnh cục bộ (multimodal), tập nghiệm có thể là hợp của nhiều khoảng rời nhau (confidence set) thay vì một đoạn đơn [L(x), U(x)].
>
>
> **✓ Strengths**
> - Vận dụng chính xác định lý Wilks về phân phối tiệm cận của thống kê tỉ số hợp lý LRT.
> - Hiểu rất sâu và mô tả chính xác bản chất không gian mẫu (s ∈ Ω) cùng nguyên lý đảo miền chấp nhận A(θ) thành tập tin cậy C(x).
> - Trình bày logic mạch lạc từ định nghĩa phân vị chi-bình phương đến mức độ tin cậy xấp xỉ 1 - α.
>
> **💡 Deeper notes**
> - Định lý tiệm cận chi-bình phương (Wilks' theorem) đòi hỏi các điều kiện chính quy (regularity conditions), chẳng hạn giá trị tham số thực θ_0 nằm trong phần trong (interior) của không gian tham số và tồn tại đạo hàm cấp cao của log-likelihood.
> - Bậc tự do ở đây là 1 tương ứng với trường hợp θ là tham số vô hướng 1 chiều; nếu θ là vector p chiều thì bậc tự do sẽ là p và vùng tin cậy là miền nhiều chiều.

**🔗 See also:** [Theorem 10.3.1 — statement and Taylor expansion proof](./103_hypothesis_testing.md#node-d1so0li) · [Example 9.2.3 — general form of LRT confidence sets](./92_methods_of_finding_interval_estimators.md#node-dscz8lz)

<br>

<a id="node-9u86a8k"></a>

###### Subsection 10.4.2 — approximate pivot method using asymptotic normality
<sub>Mục 10.4.2 — phương pháp pivot xấp xỉ dùng tính chuẩn tiệm cận</sub>

<p align="center"><kbd><img src="assets/s3wk6liit9r.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này là sao?
>
>
>
> Nếu ta có statistic W và V sao cho (W - θ)/V → (d) n(0,1) thì ta có thể xây dựng approximate confidence interval cho θ:
>
>
>
> W - z\_α/2 V ≤ θ ≤ W + z\_α/2 V.
>
>
>
> Là sao nhỉ?
>
>
>
> Nếu (W - θ)/V → (d) n(0,1). Thì vì P(Z ≥ z\_α/2) = α/2 và P(Z ≤ -z\_α/2) = α/2 ⇒ P(-z\_α/2 ≤ Z ≤ z\_α/2) = P(|Z| ≤ z\_α/2) = 1-α.
>
>
>
> Và vì vậy nên P\_θ(|(W - θ)/V| ≤ z\_α/2) ≈ 1-α
>
>
>
> ⇔ P\_θ({s ∈ Ω: |(W(s)-θ)/V(s)| ≤ z\_α/2}) ≈ 1-α
>
>
>
> ⇔ P\_θ({s ∈ Ω: -z\_α/2 ≤ (W(s)-θ)/V(s) ≤ z\_α/2}) ≈ 1-α
>
>
>
> ⇔ P\_θ({s ∈ Ω: -V(s) z\_α/2 ≤ W(s)-θ ≤ V(s) z\_α/2}) ≈ 1-α
>
>
>
> ⇔ P\_θ({s ∈ Ω: θ ≤ W(s)+V(s) z\_α/2 ; W(s)-V(s) z\_α/2 ≤ θ}) ≈ 1-α
>
>
>
> ⇔ P\_θ({s ∈ Ω: W(s)-V(s) z\_α/2 ≤ θ ≤ W(s)+V(s) z\_α/2 }) ≈ 1-α
>
>
>
> ⇔ P\_θ(W-V z\_α/2 ≤ θ ≤ W + V z\_α/2) ≈ 1-α
>
>
>
> và như vậy \[W-V z\_α/2, W+V z\_α/2\] là một confidence interval có coverage probability ≈ 1-α, ta gọi nó là approximate 1-α confidence interval.
>
>
>
> Và cũng để ý, vì P(Z ≥ z\_α/2) = α/2 không phụ thuộc θ (do Z là normal(0,1) không còn phụ thuộc θ), nên kết quả P\_θ(W-V z\_α/2 ≤ θ ≤ W + V z\_α/2) ≈ 1-α thật ra không phụ thuộc θ, điều này đồng nghĩa:
>
>
>
> inf\_θ P\_θ(W-V z\_α/2 ≤ θ ≤ W + V z\_α/2) ≈ 1-α
>
>
>
> Do đo đây cũng là confidence coefficient xấp xỉ 1- α

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú giải thích rất chi tiết và chuẩn xác các bước biến đổi đại số để từ pivot tiệm cận suy ra khoảng tin cậy xấp xỉ. Bạn chỉ cần lưu ý điều kiện $V > 0$ khi nhân chéo bất đẳng thức.
>
> **🟡 Minor issues**
>
> **1.** *"⇔ P_θ({s ∈ Ω: -V(s) z_α/2 ≤ W(s)-θ ≤ V(s) z_α/2}) ≈ 1-α"*
>
> Khi nhân cả hai vế với $V(s)$ mà không đổi chiều bất đẳng thức, bạn đang ngầm giả định $V(s) > 0$. Trong thống kê, $V$ thường là ước lượng sai số chuẩn (standard error) nên luôn dương, tuy nhiên nên ghi rõ điều kiện $V > 0$ để lập luận chặt chẽ.
>
>
> **✓ Strengths**
> - Diễn giải tường minh cách chuyển đổi từ phân phối tiệm cận sang xác suất bao phủ thông qua biến cố trên không gian mẫu.
> - Liên hệ chính xác giữa xác suất bao phủ không phụ thuộc vào θ với khái niệm hệ số tin cậy (confidence coefficient / infimum xác suất).
>
> **💡 Deeper notes**
> - Về mặt lý thuyết tiệm cận chặt chẽ, việc lấy $\inf_\theta$ xấp xỉ $1-\alpha$ đòi hỏi tính hội tụ đều (uniform convergence) theo $\theta$, thay vì chỉ hội tụ theo từng điểm (pointwise convergence).

**🔗 See also:** [Definition 9.1.4 — definitions of coverage probability and confidence coefficient](./91_introduction.md#node-hs10f26)

<br>

<a id="node-jyt3fl4"></a>

###### Example 10.4.4 — derivation using CLT and Slutsky's theorem
<sub>Ví dụ 10.4.4 — dẫn xuất dùng CLT và định lý Slutsky</sub>

<p align="center"><kbd><img src="assets/duz0xbr179d.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/96sjia7ovgl.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ cho cái cách làm này là dùng CLT, nói rằng khi ta có X1,....Xn iid. Với EX = μ, VarX = σ² thì: √n(X̄ - μ)/σ → (d) n(0,1). Và bên cạnh đó, nếu ta có S →ᵖ σ ⇔ σ/S →ᵖ 1 thì áp dụng Slutsky theorem: Xn → (d) X, Yn →ᵖ Y thì XnYn →(d) XY ta có:
>
>
>
> \[√n(X̄ - μ)/σ\] \[σ/S\]→ (d) n(0,1) × 1 = n(0,1)
>
>
>
> ⇔ √n(X̄ - μ)/S → (d) n(0,1).
>
>
>
> Lập luận tương tự như note trước: 
>
>
>
> Ta có P(|Z| ≤ z\_α/2) = 1-α
>
>
>
> ⇒ P(|√n(X̄ - μ)/S| ≤ z\_α/2) ≈ 1-α
>
>
>
> P(-z\_α/2 ≤ √n(X̄ - μ)/S ≤ z\_α/2) ≈ 1-α
>
>
>
> ⇔ P(-z\_α/2 S/√n ≤ X̄ - μ ≤ z\_α/2 S/√n) ≈ 1-α
>
>
>
> ⇔ P(μ ≤ X̄ + z\_α/2 S/√n ; X̄ - z\_α/2 S/√n ≤ μ) ≈ 1-α
>
>
>
> ⇔ P(X̄ - z\_α/2 S/√n ≤ μ ≤ X̄ + z\_α/2 S/√n) ≈ 1-α
>
>
>
> ⇒ \[x̄ - z\_α/2 s/√n ≤ μ ≤ x̄ + z\_α/2 s/√n\] là approximate 1-α confidence interval

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc khi tự chứng minh chi tiết bước áp dụng định lý Slutsky và các biến đổi đại số để ra khoảng tin cậy xấp xỉ mà sách chỉ nêu vắn tắt.
>
> **🟡 Minor issues**
>
> **1.** *"n(0,1) × 1 = n(0,1)"*
>
> Cách viết phân phối nhân trực tiếp với số vô hướng mang tính ký hiệu tắt cá nhân; về mặt chặt chẽ, định lý Slutsky phát biểu rằng tích hai biến ngẫu nhiên hội tụ theo phân phối về $1 \cdot Z = Z$ với $Z \sim N(0,1)$.
>
>
> **✓ Strengths**
> - Hiểu rất rõ cơ chế áp dụng định lý Slutsky thông qua việc phân tích tỷ số thành dạng $[	ext{CLT}] \times [\sigma / S]$.
> - Biến đổi đại số từng bước từ bất đẳng thức xác suất sang khoảng tin cậy cho $\mu$ rất chuẩn xác và phân biệt rõ biến ngẫu nhiên với giá trị quan sát $(\bar{x}, s)$.
>
> **💡 Deeper notes**
> - Việc suy ra $\sigma/S \xrightarrow{P} 1$ từ $S^2 \xrightarrow{P} \sigma^2$ dựa trên định lý ánh xạ liên tục (Continuous Mapping Theorem) với hàm liên tục $g(t) = \sigma/\sqrt{t}$ khi $\sigma > 0$.

<br>

<a id="node-ou7niep"></a>

###### Example 10.4.4 — coverage probability and finite-sample performance
<sub>Ví dụ 10.4.4 — xác suất bao phủ và hiệu năng cỡ mẫu hữu hạn</sub>

<p align="center"><kbd><img src="assets/hs7x4yk7q4u.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là người ta, thử nghiệm thì thấy với n chỉ cần 15 mà các approximate interval này đã cho ra coverage probability khá tốt (gần đạt mức mong muốn)
>
>
>
> Tác giả cũng lưu ý, vì xác suất bao phủ này, đều là có được dựa trên đại lượng pivot, ý nói, xác suất này không còn phụ thuộc θ nữa, nên đương nhiên ta cũng có xác suất bao phủ nhỏ nhất xấp xỉ 1-α, đồng nghĩa đây cũng chính là confidence coefficient.
>
>
>
> Và giải thích cho nguyên nhân overage probability khá tốt chứ vẫn ko đạt là vì ta đã dùng ngưỡng z\_α/2, của Z, nhưng cái cục này chỉ theo phân phối Z khi n lớn thôi, với n = 15 thì chưa đủ lớn.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú tóm tắt rất tốt nội dung chính từ giáo trình, nắm bắt chính xác ý nghĩa của đại lượng pivotal và kết quả mô phỏng cho cỡ mẫu nhỏ.
>
> **🟡 Minor issues**
>
> **1.** *"nhưng cái cục này chỉ theo phân phối Z khi n lớn thôi, với n = 15 thì chưa đủ lớn"*
>
> Giải thích này đúng về mặt tiệm cận nhưng chưa làm nổi bật nguyên nhân cụ thể mà tác giả đề cập: việc dùng ngưỡng z_{α/2} được xem là 'lạc quan' vì bỏ qua độ biến thiên ngẫu nhiên của độ lệch chuẩn mẫu S (variability in S). Nếu bù trừ cho biến thiên này (chẳng hạn dùng phân phối Student-t với bậc tự do phù hợp khi dữ liệu chuẩn), độ bao phủ sẽ đạt đúng mức danh định.
>
>
> **✓ Strengths**
> - Hiểu chính xác bản chất của đại lượng pivotal: xác suất bao phủ không phụ thuộc vào tham số nên xác suất bao phủ hằng số này chính là hệ số tin cậy (confidence coefficient).
> - Nắm bắt đúng kết quả thực nghiệm là cỡ mẫu n = 15 cho độ bao phủ tiệm cận khá tốt nhưng vẫn chưa đạt mức danh định (nominal level).
>
> **💡 Deeper notes**
> - Khái niệm hệ số tin cậy (confidence coefficient) vốn được định nghĩa là infimum (cận dưới lớn nhất) của xác suất bao phủ trên toàn bộ không gian tham số; do đại lượng là pivotal nên xác suất bao phủ là hằng số với mọi θ, khiến cận dưới này bằng chính xác suất bao phủ đó.
> - Bảng mô phỏng cũng minh họa tính vững (robustness) của xấp xỉ này: dù phân phối thực tế có đuôi dày hơn chuẩn (như t_5 hay Double Exponential), độ bao phủ vẫn duy trì rất sát nhau quanh mức 86-88% (cho nominal 90%) và 92-93% (cho nominal 95%).

<br>

<a id="node-entp6bp"></a>

###### Example 10.4.5 — comparing general method with model-specific interval
<sub>Ví dụ 10.4.5 — so sánh phương pháp tổng quát với khoảng đặc thù</sub>

> ▶ **Video 4/4** bắt đầu ở note này (note 13/15) · [↑ Video 3](#node-9xoyatw) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/9su54e6idhf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/w6y5qni3eva.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này rất hay, đại khái là như sau:
>
>
>
> Đại ý là cách làm (xây dựng approximate confidence interval) dựa trên quantity (W-θ)/V → (d) n(0,1) tuy vẫn là một cách thức khá ổn (ví dụ như trong phần trước, tác giả đã chỉ ra với n = 15 mà ta đã có interval với confidence coefficient khá tốt).
>
>
>
> Tuy nhiên, vì cách làm này về cơ bản là không cần dựa trên, không cần biết sampling distribution, tức là, ta không cần giả định, hay không cần biết population gốc là gì cả, do đó nếu như trong trường hợp mà ta biết, hoặc đặt ra giả định về population gốc, thì ta có thể dùng thông tin này để có cách để tạo confidence interval tốt hơn.
>
>
>
> Lấy ví dụ xét trường hợp X1,...Xn là \~ Poisson(λ).
>
>
>
> Thì cách xây dựng interval thứ nhất là dùng cái khung hồi này: Đó là ta đã có true mean là λ. Với variance σ², ta dùng sample variance S², là consistent estimator của σ. Cũng là dùng sample standard deviation S để estimate cho σ, hay STD(X)
>
>
>
> Từ đó, dựa trên CLT: √n(X̄ - λ)/ STD(X) → (d) n(0,1)
>
>
>
> và S →ᵖ STD(X), nên theo Slutsky ta có √n(X̄ - λ)/ S → (d) n(0,1), và từ đó ta có approximate 1-α confidence interval: \[x̄ - z\_α/2 s/√n; x̄ + z\_α/2 s/√n\]
>
>
>
> √n(X̄ - λ)/ STD(X) → (d) n(0,1) (CLT)
>
>
>
> S →ᵖ STD(X) ⇔ STD(X)/S →ᵖ 1 (do S² là consistent estiamtor của Var(X))
>
>
>
> Áp dụng Slutsky:
>
>
>
> \[√n(X̄ - λ)/ STD(X)\] × \[STD(X)/S\] → (d) n(0,1) × 1
>
>
>
> ⇔ √n(X̄ - λ)/S → (d) Z \~ n(0,1)
>
>
>
> P(Z ≥ z\_α/2) = α/2 và P(Z ≤ -z\_α/2) = α/2
>
>
>
> ⇔ P(-z\_α/2 ≤ Z ≤ z\_α/2) = 1 - α
>
>
>
> P(-z\_α/2 ≤ √n(X̄ - λ)/S ≤ z\_α/2) ≈ 1-α
>
>
>
> ⇔ P(-z\_α/2 S/√n≤ X̄ - λ ≤ z\_α/2 S/√n ) ≈ 1-α
>
>
>
> ⇔ P(λ ≤ X̄ + z\_α/2 S/√n; X̄ - z\_α/2 S/√n ≤ λ) ≈ 1-α
>
>
>
> ⇔ P(X̄ - z\_α/2 S/√n ≤ λ ≤ X̄ + z\_α/2 S/√n) ≈ 1-α
>
>
>
> \[x̄ - z\_α/2 s/√n, x̄ + z\_α/2 s/√n\] là approximate 1-α confidence interval
>
>
>
> Và rõ ràng là cách làm này ta chả cần dùng để sự thật rằng ta biết X1,...Xn là Poisson, là vì khi áp CLT ta không cần biết population distribution là gì hết.
>
>
>
> ---
>
>
>
> Thế thì cách làm thứ hai, ta sẽ dùng sự thật rằng X1,...Xn \~ Pois(λ).
>
>
>
> Thì đại ý là vầy, vẫn dùng cái mà CLT cho: √n(X̄ - λ)/ STD(X) → (d) n(0,1)
>
>
>
> Nhưng, với X \~ Pois(λ) thì EX = Var(X) = λ (xem link tới hai note của Stat110, tính mean và variance). Và như vậy thì sao? Thì có nghĩa là nếu ta có X̄, mà ta biết là MLE của true mean λ, thì ở đây, nó cũng là MLE của true variance Var(X). Thành ra, ta có thể thay vì dùng sample variance để estimator cho Var(X), thì ta dùng một estimator tốt hơn cho Var(X): X̄ (đồng nghĩa √X̄ sẽ là estimate tốt hơn cho STD(X) hơn là S)
>
>
>
> Khi đó cái interval estimation là: \[x̄ - (z\_α/2 √x̄ /√n); x̄ + (z\_α/2 √x̄ /√n)\], và cái này sẽ tốt hơn cái trên, do trong trường hợp này √X̄ estimate STD(X) tốt hơn S.
>
>
>
> ---
>
>
>
> Rồi, tiếp, cuối cùng là vì trong trường hợp này, ta biết Var(X) = λ luôn, nên có thể khỏi cần thay Var(X) bằng cái estimator nào hết, cứ phang λ vào, tức là khỏi cần mượn Slutsky (nhờ Slutsky mới có thể thay σ trong √n(X̄ - μ)/σ → (d) n(0,1) bởi một thằng S, là estimator của σ):
>
>
>
> √n(X̄ - λ)/√λ → (d) n(0, 1).
>
>
>
> Để rồi từ lại theo logic P(-z\_α/2 ≤ Z ≤ z\_α/2) = 1-α
>
>
>
> ⇒ P(-z\_α/2 ≤ √n(X̄ - λ)/√λ ≤ z\_α/2) = 1-α
>
>
>
> Thì tới đây, ta sẽ phải vất vả hơn tí thì mới rút ra được hai đầu của interval:
>
>
>
> \-z\_α/2 ≤ √n(X̄ - λ)/√λ ≤ z\_α/2
>
>
>
> ⇔ n(X̄ - λ)²/λ ≤ (z\_α/2)²
>
>
>
> ⇔ n(X̄ - λ)² ≤ (z\_α/2)² λ
>
>
>
> ⇔ nX̄ ²- 2nX̄ λ + nλ² ≤ (z\_α/2)² λ
>
>
>
> ⇔ nλ² - (z\_α/2)² λ - 2nX̄ λ + nX̄ ² ≤ 0
>
>
>
> ⇔ nλ² + \[- (z\_α/2)² - 2nX̄ \]λ + nX̄ ² ≤ 0
>
>
>
> Ta sẽ giải cái này ra để có kết quả: L(𝐗) ≤ λ ≤ U(𝐗).
>
>
>
> Và cái này sẽ là cái confidence interval tốt nhất trong 3 cái, đơn giản là vì ta không estimate Var(X) (cũng là STD(X)) gì cả.
>
>
>
> Đây cũng là ý của đoạn cuối: khi tác giả nói nói chung, nguyên tắc cứ là ràng xài càng ít estimate càng tốt và càng nhiều parameter càng tốt, ví dụ thay vì estimate STD(X) bởi S hay √X̄, ta xài luôn STD(X) = √λ, thì sẽ tốt nhất. Đơn giản là vì estimate thì sao tốt bằng giá trị chính xác được, hay estiamtor vốn là random variable (là hàm của sample) nên nó sẽ có yếu tố biến động / không chắc, còn dùng giá trị chính xác của param thì sẽ không mang theo yếu tố không chắc nào.
>
>
>
> Và nó chính là cái có được khi đảo ngược Score test

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=qi2c2LvaefU)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu bản chất ba phương pháp xây dựng khoảng tin cậy xấp xỉ cho tham số Poisson và chỉ ra được mối liên hệ giữa CLT, Slutsky, Wald test và Score test.
>
> **🟡 Minor issues**
>
> **1.** *"Và cái này sẽ là cái confidence interval tốt nhất trong 3 cái, đơn giản là vì ta không estimate Var(X) (cũng là STD(X)) gì cả."*
>
> Giải thích này mang tính trực giác của người học (không ước lượng mẫu cho mẫu số thì ít sai số hơn). Về mặt lý thuyết thống kê, tính tối ưu theo Wilks (1938) đến từ các tính chất bậc cao (higher-order asymptotic properties) và tính bất biến của Score/Likelihood ratio test so với Wald test, chứ không thuần túy chỉ do việc 'không cần ước lượng phương sai'.
>
>
> **✓ Strengths**
> - Phân biệt rành mạch 3 cấp độ thông tin: phân phối tự do (CLT + S), Wald test (dùng MLE của lambda để cắm vào phương sai), và Score test (giữ nguyên lambda trong phương sai dưới H0).
> - Trình bày chi tiết và chính xác cách dùng bổ đề Slutsky kết hợp với tính nhất quán (consistency) của S để suy ra phân phối chuẩn tắc.
> - Biến đổi đại số chính xác bất đẳng thức bậc hai của Score test để dẫn tới khoảng tin cậy dạng đóng L(X) <= lambda <= U(X).
>
> **💡 Deeper notes**
> - Bất phương trình bậc hai n*lambda^2 - (2n*X_bar + z^2)*lambda + n*X_bar^2 <= 0 có biệt thức Delta = 4n*z^2*X_bar + z^4 >= 0, dẫn tới hai nghiệm tường minh rất đẹp: X_bar + z^2/(2n) +- (z/sqrt(n)) * sqrt(X_bar + z^2/(4n)). Tâm của khoảng tin cậy này hơi lệch sang phải so với X_bar một lượng z^2/(2n) (tương tự như hiệu chỉnh Wilson score interval cho tỷ lệ nhị thức p).
> - Ở bước dùng CLT √n(X̄ - λ)/√λ → n(0,1), về mặt bản chất đây là thống kê Score (hoặc Rao score statistic), đánh giá độ dốc hàm log-likelihood tại giá trị null lambda.

**🔗 See also:** [Poisson distribution — expected value calculation E(X) = λ *(STAT110_Havard)*](../stat110_havard/lec_11_poisson_distribution.md#node-wed0u02) · [Poisson variance — setup for second moment using LOTUS *(STAT110_Havard)*](../stat110_havard/lec_14_location_scale_lotus.md#node-bjcdm0n) · [Theorem 5.5.14 — statement](./55_convergence_concepts.md#node-32vkewg) · [Theorem 5.5.17 — statement](./55_convergence_concepts.md#node-uwbmbt7)

<br>

<a id="node-67eu3ou"></a>

###### Binomial comparison — wald interval versus score interval
<sub>So sánh khoảng nhị thức — khoảng Wald so với khoảng score</sub>

<p align="center"><kbd><img src="assets/vnv9bdkavu.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/2yu493fi8o1.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/yrm5l1a6oim.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này đại ý là:
>
>
>
> Nhờ những phần trước cho đến giờ mình đã biết rằng:
>
>
>
> (p̂ - p)/√\[p̂(1-p̂)/n\] và (p̂ - p)/√\[p(1-p)/n\] đều → (d) n(0,1)
>
>
>
> Trong đó có thể nhớ lại (p̂ - p)/√\[p(1-p)/n\] chính là dựa trên CLT: √n(X̄ - E\[X\])/STD(X) → (d) n(0,1), áp dụng cho case này khi sample Xi \~ Bern(p), thì E\[X\] = p, Var(X) = p(1-p).
>
>
>
> Còn cái đầu tiên chỉ đơn giản là ta thay dùng p̂ để estimate cho p ở mẫu số, và hành động thay standard deviation σ = STD(X) bởi một consistent estimator cuả nó, để nhờ tính consistent, ta có thể dựa trên Slutsky + CLT: \[√n(X̄ - p)/ σ\] × \[σ/S\] → (d) n(0,1) × 1 = n(0,1), và từ đó xây dựng test thì đây gọi là Wald test.
>
>
>
> Còn cái trên khi dùng chính xác STD(X) thì ta có score test.
>
>
>
> ---
>
>
>
> Thế thì từ Wald test và score test ta invert chúng để có confidence interval, hoặc là dựa vào việc chúng hội tụ về Z, thì ta dựng nên approximate confidence interval đều như nhau.
>
>
>
> Thử làm lại, cũng là active recall cho nhớ:
>
>
>
> Dùng Wald test của bài toán testing H0: p=p0, H1: p≠p0
>
>
>
> (p̂ - p)/√\[p̂(1-p̂)/n\] → (d) Z \~ n(0,1)
>
>
>
> Với bài toán two side test, ta sẽ có rule là: reject H0 khi test statistic cách xa một mốc nào đó quá lớn: Reject H0 khi |test statistic| ≥ some threshold
>
>
>
> Chọn cái threshold này dựa vào Z:
>
>
>
> Ta theo định nghĩa: P(Z ≥ z\_α) = α và do tính đối xứng của normal (0,1) quanh 0, P(Z ≤ -z\_α) = α. Nên ta có P(|Z| ≥ z\_α/2) = P(Z ≤ -z\_α/2 ∪ Z ≥ z\_α/2) = α/2 + α/2 = α.
>
>
>
> Và do (p̂ - p)/√\[p̂(1-p̂)/n\] → (d) Z \~ n(0,1) nên ta có:
>
>
>
> P(|(p̂ - p)/√\[p̂(1-p̂)/n\]| ≥ z\_α/2) ≈ α
>
>
>
> Và điều này đương nhiên đúng với mọi p, vì nó dựa trên CLT, và Slutsky không care p là gì. Nên ta cũng có:
>
>
>
> P(|(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≥ z\_α/2) ≈ α
>
>
>
> Và đương nhiên cũng tương đương sup\_Θ0 P_p0(|(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≥ z\_α/2) ≈ α
>
>
>
> và như vậy cái ta đang có chính sup\_{p ∈ Θ0} P_p(𝐗 ∈ Rejection region R) ≈ α, như vậy kết luận đây là một phép thử của bài toán kiểm định này có size xấp xỉ α.
>
>
>
> Giờ ta invert cái phép thử nà, y cũng là mình tìm cách ví von để hiểu cái quan hệ cốt lõi của cái cách đảo ngược test ra inverval:
>
>
>
> Reject H0: p=p0 khi |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≥ z\_α/2
>
>
>
> Nhắc lại lý thuyết chung tí xíu: Ta có phép thử của bài toán kiểm định H0: θ ∈ Θ0 vs H1: θ ∈ Θ0c, define bởi rejection region R, giả sử là một level α test, và acceptance region Rc, ta đặt tập này là A(θ0), đương nhiên nó là tập chứa các 𝐱 sao cho H0: θ = θ0 "được accept". Thế thì ta mới định nghĩa tập C(𝐱) là tập mà: {θ: 𝐱 ∈ A(θ)}, và vì cách định nghĩa của tập C(𝐱) nên đương nhiên nếu θ ∈ C(𝐱) thì 𝐱 phải ∈ A(θ). Và ngược lại, nếu 𝐱 ∈ A(θ) thì đương nhiên θ phải ∈ C(𝐱). Cái này mình có thể hình dung ví von thế này:
>
>
>
> A(θ0) là tập chứa 𝐱 khiến H0: θ ∈ Θ0 được accept (không bị reject). Ta có thể ví nó như đây là tập các anh chàng thích cô gái θ0.
>
>
>
> Sau đó ta lại đặt ra tập C(𝐱), là tập {θ: 𝐱 ∈ A(θ)}, thì đây có thể ví như là tập các cô mà anh chàng 𝐱 này thích.
>
>
>
> Như vậy, nếu cô gái θ thuộc tập C(𝐱) của anh chàng 𝐱, thì dĩ nhiên anh chàng 𝐱 phải thuộc tập hợp các anh chàng theo đuổi cô θ: 𝐱 ∈ A(θ)
>
>
>
> Và ngược lại, nếu anh chàng 𝐱 nằm trong nhóm các anh thích cô θ: 𝐱 ∈ A(θ) thì cô θ dĩ nhiên phải nằm trong nhóm các cô mà anh 𝐱 thích: θ ∈ C(𝐱).
>
>
>
> Như vậy với ví von này cái tautology θ ∈ C(𝐱) ⇔ 𝐱 ∈ A(θ) trở nên rất dễ hiểu, và nó làm cơ sở cho phép đảo nghịch test để có interval:
>
>
>
> Quay lại với test rule Reject H0: p=p0 khi |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≥ z\_α/2
>
>
>
> Thì như vậy A(p0), tập các anh chàng 𝐱 thích cô p0 là {𝐱: |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≤ z\_α/2}
>
>
>
> thì ta có thể ví vọn là cái điều kiện |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≤ z\_α/2 giống như mô tả cái lí do mà anh 𝐱 thích cô p0 vậy, nó sẽ cho thấy gu bạn gái của anh 𝐱.
>
>
>
> Để rồi ta biến đổi |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≤ z\_α/2 thành L(𝐱) ≤ p0 ≤ U(𝐱), thì lúc này {p: L(𝐱) ≤ p ≤ U(𝐱)} chính là tập các cô p hợp gu anh 𝐱
>
>
>
> Và vì vậy tập C(𝐱) = {p: L(𝐱) ≤ p ≤ U(𝐱)} sẽ là tập các cô p mà anh 𝐱 thích.
>
>
>
> Do đó, again ta lại có ví von: nếu cô p thỏa L(𝐱) ≤ p ≤ U(𝐱), thì cô p hợp gu anh 𝐱, nên sẽ thuộc tập các cô mà ảnh thích C(𝐱), và vì vậy, anh 𝐱 đương nhiên cũng nằm trong nhóm các anh thấy cô p hợp gu: {𝐱: |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≤ z\_α/2}, nên anh ấy đương nhiên nằm trong nhóm theo đuổi cô p: A(p)
>
>
>
> Ngược lại, nếu anh 𝐱 nằm trong nhóm theo đuổi cô p: 𝐱 ∈ A(p), thì dĩ nhiên anh 𝐱 phải thấy cô p hợp gu: 𝐱 thỏa |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≤ z\_α/2, và vì vậy, cô p phải là cô có nét vừa mắt với anh 𝐱: p thỏa L(𝐱) ≤ p ≤ U(𝐱), từ đó cô ấy phải thuộc nhóm trong mộng của anh 𝐱: p ∈ C(𝐱).
>
>
>
> À như vậy, đến đây:
>
>
>
> ta đã có tập, C(𝐱) = {p: L(𝐱) ≤ p ≤ U(𝐱)}, và thêm vài lập luận để kết luận nó là confidence interval level xấp xỉ 1-α:
>
>
>
> Ta có sup\_{p0} P_p(𝐗 ∈ R) = P_p0(𝐗 ∈ R) ≈ α ⇒ P_p0(𝐗 ∈ A(p0)) ≈ 1-α.
>
>
>
> P_p0(𝐗 ∈ A(p0)), mang ý nghĩa: Xác suất của event "có một anh chàng nào đó thích cô p0",
>
>
>
> theo lí thuyết xác suất, bản chất của nó là P({s ∈ Ω, 𝐱 = 𝐗(s): 𝐱 ∈ A(p0)}), ý nghĩa: "xác suất của tập hợp tất cả các anh trong vũ trụ thích cô p0"
>
>
>
> và vì 𝐱 ∈ A(p0) ⇔ p0 ∈ C(𝐱), ý nghĩa như đã nói: anh 𝐱 thích cô p0 thì cô p0 phải thuộc tập mà anh ấy thích.
>
>
>
> nên P({s ∈ Ω, 𝐱 = 𝐗(s): 𝐱 ∈ A(p0)}) = P({s ∈ Ω, 𝐱 = 𝐗(s): p0 ∈ C(𝐱)}),
>
>
>
> và như vậy P_p0(𝐗 ∈ A(p0)) = P_p0(p0 ∈ C(𝐗)) và ≈ 1 - α
>
>
>
> Vậy C(𝐗) = \[L(𝐗), U(𝐗)\] là một random interval có coverage probability là 1 - α, gọi là approximate 1-α confidence interval.
>
>
>
> ---
>
>
>
> Quay lại bổ sung phần biến đổi: |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≤ z\_α/2 thành L(𝐱) ≤ p0 ≤ U(𝐱)
>
>
>
> |(p̂ - p0)/√\[p̂(1-p̂)/n\]| ≤ z\_α/2 ⇔ -z\_α/2 ≤ (p̂ - p0)/√\[p̂(1-p̂)/n\] ≤ z\_α/2
>
>
>
> ⇔ -z\_α/2 × √\[p̂(1-p̂)/n\] ≤ (p̂ - p0) ≤ z\_α/2 × √\[p̂(1-p̂)/n\]
>
>
>
> ⇔ p0 ≤ p̂ + z\_α/2 × √\[p̂(1-p̂)/n\] ; p̂ - z\_α/2 × √\[p̂(1-p̂)/n\] ≤ p0
>
>
>
> ⇔ p̂ - z\_α/2 × √\[p̂(1-p̂)/n\] ≤ p0 ≤ p̂ + z\_α/2 × √\[p̂(1-p̂)/n\] ⇒ L(𝐱) = p̂ - z\_α/2 × √\[p̂(1-p̂)/n\], U(𝐱) = p̂ + z\_α/2 × √\[p̂(1-p̂)/n\]
>
>
>
> ---
>
>
>
> Cuối cùng, thử không invert test mà xây dựng bằng lập luận, thì nhanh hơn nhiều.
>
>
>
> Ta có (p̂ - p)/√\[p̂(1-p̂)/n\] → (d) n(0,1)
>
>
>
> Mà P(-z\_α/2 ≤ Z ≤ z\_α/2) = 1-α
>
>
>
> ⇒ P_p(-z\_α/2 ≤ (p̂ - p)/√\[p̂(1-p̂)/n\] ≤ z\_α/2) ≈ 1-α
>
>
>
> ⇔ P_p(p̂ - z\_α/2 × √\[p̂(1-p̂)/n\] ≤ p ≤ p̂ + z\_α/2 × √\[p̂(1-p̂)/n\]\]) ≈ 1-α
>
>
>
> Vậy \[L(𝐗),U(𝐗)\] với L(𝐗) = p̂ - z\_α/2 × √\[p̂(1-p̂)/n\], U(𝐗) = p̂ + z\_α/2 × √\[p̂(1-p̂)/n\] là approximate 1-α confidence interval.
>
>
>
> ---
>
>
>
> Nhắc lại, ở trên nói dài vậy là để active recall cách thức cũng như bản chất cốt lõi của phương pháp invert một test để cho ra interval.
>
>
>
> Giờ ta nói về cái score test, thì chỉ việc giải cái này:
>
>
>
> \-z\_α/2 ≤ (p̂ - p)/√\[p(1-p)/n\] ≤ z\_α/2
>
>
>
> để tìm ra L(𝐗) ≤ p ≤ U(𝐗)
>
>
>
> thì vì lần này ở mẫu cũng có p, nên ta sẽ phải bình phương hai vế, và thu gọn, để đưa về dạng
>
>
>
> Ap² + Bp + C ≤ 0
>
>
>
> Và nhờ A là dương, nên đây là cái parabol ngửa lên, và xét biệt thức thì phương trình có nghiệm, tức parabol có cắt trục hoành tại 2 điểm, ta gỉai ra hai nghiệm này thì chính là có L(𝐗), U(𝐗) là công thức dài thòng 10.4.7 mà ông Casella nói tuy nó nhìn gớm ghiếc nhưng nó tốt hơn cái ở trên (dựa trên Wald test), vì sao thì mình biết rồi, vì ta ko estimate STD(X) mà dùng thẳng STD(X) trong mẫu số của cái statistic converge phân phối về n(0,1) theo CLT, điều này giúp giảm sai số so với dùng estimate của STD(X)
>
>
>
> ---
>
>
>
> Khúc cuối đại ý là có thể còn cải thiện thêm nữa sử dụng continuity correction gì đó, chưa hiểu lắm.
>
>
>
> Nói chung cái note này chủ yếu là active recall lại vụ nghịch đảo một test để ra interval. Và phát minh ra cái phép ví von giúp dễ hiểu cái tautology: 𝐱 ∈ A(θ) ⇔ θ ∈ C(𝐱).

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm vững bản chất toán học từ CLT, định lý Slutsky cho đến cơ chế nghịch đảo miền chấp nhận (test inversion) để tạo khoảng tin cậy. Phép ẩn dụ để ghi nhớ điều kiện tương đương x ∈ A(θ) ⇔ θ ∈ C(x) rất trực quan và chính xác.
>
> **🟡 Minor issues**
>
> **1.** *"Ta có sup_{p0} P_p(𝐗 ∈ R) = P_p0(𝐗 ∈ R)"*
>
> Ký hiệu bị nhầm nhẹ giữa P_p và P_{p0} khi lấy supremum trên tập đơn điểm Θ0 = {p0}, dù không ảnh hưởng đến bản chất lập luận.
>
>
> **✓ Strengths**
> - Giải thích rất chuẩn xác nguồn gốc của thống kê Wald thông qua việc kết hợp CLT và định lý Slutsky khi thay thế độ lệch chuẩn bằng ước lượng vững.
> - Trình bày mạch lạc bản chất của phương pháp đảo ngược kiểm định (test inversion) và chứng minh chặt chẽ tính tương đương x ∈ A(θ) ⇔ θ ∈ C(x).
> - Hiểu rõ tại sao score test dẫn đến phương trình bậc 2 với p và tại sao khoảng tin cậy tạo bởi score test thường tốt hơn khoảng Wald (do không phải chịu sai số ước lượng mẫu ở mẫu số).
>
> **💡 Deeper notes**
> - Continuity correction (hiệu chỉnh tính liên tục ± 1/(2n)) xuất phát từ việc xấp xỉ biến ngẫu nhiên rời rạc (Binomial) bằng biến ngẫu nhiên liên tục (Normal), giúp diện tích tích phân xấp xỉ khớp hơn với tổng xác suất rời rạc tại các điểm biên.
> - Ở các trường hợp biên đặc biệt như ∑xi = 0 hoặc ∑xi = n, khoảng Wald sẽ bị suy biến (độ rộng bằng 0 do p̂(1-p̂) = 0), trong khi score interval vẫn cho ra khoảng tin cậy hợp lệ.

**🔗 See also:** [Binomial tests — one-sided Wald test for proportion](./103_hypothesis_testing.md#node-8xsav7v)

<br>

<a id="node-kjfkeh5"></a>

###### Binomial comparison — performance comparison of Wald, score, and LRT
<sub>So sánh khoảng nhị thức — so sánh hiệu năng giữa Wald, score và LRT</sub>

<p align="center"><kbd><img src="assets/uwzgv052fpn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/umoc7pq031.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/63ziauy0qpi.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/sj0l11wkje.png" width="80%"></kbd></p>

> [!NOTE]
> Quay lại sau, đại ý là so sánh 3 loại interval Score / Wald / LRT cho thấy Score là tốt nhất.

<br>


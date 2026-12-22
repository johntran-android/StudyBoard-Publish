# 3.4 Bayesian Model Comparison

📊 **Progress:** `11` Notes | `15` Screenshots | `11` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**11 note · 1 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Section 3.4 — Introduction** · Mục 3.4 — Mở đầu | |
| 1 | [Introduction — motivation and advantages of the Bayesian approach](#node-4d86aho)<br><sub>Mở đầu — động lực và ưu điểm của cách tiếp cận Bayes</sub> |  |
| | **Bayesian model comparison framework** · Khuôn khổ so sánh mô hình theo Bayes | |
| 2 | [Framework — definition of models and comparison goals](#node-mg5ehv8)<br><sub>Khuôn khổ — định nghĩa mô hình và mục tiêu so sánh</sub> | [▶ Video 1](https://www.youtube.com/watch?v=tycNSi6cf2E)<br><sub>Bayesian Model Comparison — Pattern Recognition Machine Learning_C.Bishop</sub> |
| 3 | [Framework — model evidence, priors, and Bayes factor](#node-5ef8t75)<br><sub>Khuôn khổ — bằng chứng mô hình, tiên nghiệm và thừa số Bayes</sub> |  |
| | **Model averaging and model selection** · Trung bình hóa và lựa chọn mô hình | |
| 4 | [Averaging and selection — predictive distribution as mixture](#node-n24grkd)<br><sub>Trung bình và lựa chọn — phân phối dự đoán dạng hỗn hợp</sub> |  |
| 5 | [Averaging and selection — point selection versus full averaging](#node-tmo40n6)<br><sub>Trung bình và lựa chọn — lựa chọn điểm so với trung bình hóa đầy đủ</sub> |  |
| | **Marginal likelihood and Occam factor** · Hợp lý biên và thừa số Occam | |
| 6 | [Occam factor — marginal likelihood via parameter integration](#node-dmy6nc7)<br><sub>Thừa số Occam — hợp lý biên qua tích phân loại bỏ tham số</sub> |  |
| 7 | [Occam factor — evidence approximation (1/2): one-parameter derivation](#node-qzhn5db)<br><sub>Thừa số Occam — xấp xỉ bằng chứng (1/2): dẫn xuất với một tham số</sub> |  |
| 8 | [Occam factor — evidence approximation (2/2): complexity penalty interpretation](#node-3bm8r68)<br><sub>Thừa số Occam — xấp xỉ bằng chứng (2/2): Ý nghĩa phạt độ phức tạp</sub> |  |
| | **Occam's razor and model complexity** · Lưỡi dao Occam và độ phức tạp mô hình | |
| 9 | [Occam's razor — evidence distribution over datasets](#node-l55vqkg)<br><sub>Lưỡi dao Occam — phân phối bằng chứng trên không gian tập dữ liệu</sub> |  |
| | **Average Bayes factor and KL divergence** · Thừa số Bayes trung bình và khoảng cách KL | |
| 10 | [KL divergence — expectation of log Bayes factor favoring true model](#node-7rkr8xy)<br><sub>Khoảng cách KL — kỳ vọng log thừa số Bayes ưu tiên mô hình thực</sub> |  |
| | **Limitations of Bayesian model comparison** · Hạn chế của so sánh mô hình theo Bayes | |
| 11 | [Limitations — sensitivity to prior distributions](#node-w40fj3i)<br><sub>Hạn chế — độ nhạy cảm với phân phối tiên nghiệm</sub> |  |

---

<a id="node-8mjaf9g"></a>

<br>

<a id="node-4d86aho"></a>

## Introduction — motivation and advantages of the Bayesian approach
<sub>Mở đầu — động lực và ưu điểm của cách tiếp cận Bayes</sub>

<p align="center"><kbd><img src="assets/0ze59meze2vk.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đại khái là trong chapter 1 mình đã biết về overfit, cũng như việc sử dụng cross-validation technique để chọn giá trị của regularization parameters, mang ý nghĩa là, ta sẽ chọn ra giá trị quy định mức độ phức tạp của mô hình một cách phù hợp.
>
>
>
> Thì phần này, ta sẽ tiếp cận lại vấn đề này theo trường phái Bayesian.
>
>
>
> Tiếp theo ông nói sơ vài ưu điểm của trường phái Bayesian trong việc tiếp cận vấn đề overfit và model selection: Cụ thể với overfit, ta sẽ thấy, thay vì dùng ước lượng điểm (như MLE) để lắp vào hàm dự đoán, sẽ gây overfit, ta có thể làm cách khác, đó là marginalizing over mọi giá trị khả dĩ của tham số mô hình, và từ đó có một hàm prediction map trực tiếp giữa input và target, không phụ thuộc tham số mô hình nữa, cách làm này sẽ giảm overfit.
>
>
>
> Và các ưu điểm khác như cho phép so sánh giữa mô hình với nhau một cách trực tiếp dựa trên training data, không cần thông qua validation data, từ đó giúp giảm lãng phí data và giảm chi phí tính toán khi phải giải bài toán tìm regularization parameter tối ưu (dựa trên cross validation).
>
>
>
> Và một tính chất chưa hiểu lắm nhưng ta sẽ đào sâu ở chapter 7 - Relevance vector machine.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất tốt và chính xác nội dung giới thiệu về so sánh mô hình theo quan điểm Bayesian so với cách tiếp cận truyền thống (cross-validation).
>
> **✓ Strengths**
> - Hiểu đúng bản chất việc triệt tiêu over-fitting trong Bayesian đến từ thao tác marginalize (tích phân/tổng) qua không gian tham số thay vì ước lượng điểm (point estimate).
> - Nắm rõ các ưu điểm thực tế của Bayesian model comparison: tận dụng toàn bộ tập dữ liệu huấn luyện, không cần validation set và tránh chi phí tính toán lặp lại nhiều lần của cross-validation.
>
> **💡 Deeper notes**
> - Trong bối cảnh 'Model Comparison', việc marginalizing qua tham số mô hình (weights) chủ yếu dùng để tính 'Model Evidence' hay 'Marginal Likelihood' $p(D|M_i)$, từ đó so sánh xác suất hậu nghiệm của từng mô hình $p(M_i|D)$, phân biệt với việc marginalize để ra phân phối dự đoán $p(t|x, D)$ cho dữ liệu mới.

<br>

<a id="node-mg5ehv8"></a>

### Framework — definition of models and comparison goals
<sub>Khuôn khổ — định nghĩa mô hình và mục tiêu so sánh</sub>

> ▶ **Video 1/1** bắt đầu ở note này (note 2/11) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/tglphu0ktj.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đoạn này nói về đại ý của cách tiếp cận Bayesian đối với bài toán model comparision (hay selection, cũng như nhau)
>
>
>
> Có lẽ nên dừng lại tí nói về vì sao lại gọi là model comparision (so sánh model) hay selection (chọn model), và vì sao lại thường đi kèm với việc nói về overfit: Đầu tiên, nó thường đi kèm với overfit và cả underfit là vì đương nhiên là ta không muốn một mô hình bị overfit hay underfit. Nhưng trước hết, model, mô hình là cái gì cái đã. Mình hiểu, mô hình là một mô hình mô phỏng thực tế, là cái ta dựng lên, và tìm cách làm sao cho nó giống với thực tế nhất. Về mặt từ ngữ, thì ý nghĩa của từ mô hình là vậy. Ví dụ, ta mô hình hóa / dựng mô hình một toà nhà, thì dĩ nhiên ta tìm cách dựng nên một mô hình giống với tòa nhà nhất có thể. Thế thì ở đây, cái ta muốn, là dựng nên một mô hình mô phỏng sát nhất với cái quy luật chi phối dữ liệu ở ngoài đời thực mà dữ liệu ta quan sát thấy được sinh ra từ đó.
>
>
>
> Ví dụ, ta quan sát được một chuỗi số 𝐗1,.....𝐗n. Và ta muốn dựng mô hình cái quy luật sinh ra bộ giá trị này, thì cái quy luật này, chính là phân phối xác suất (population distribution), và nó chỉ là một cái hàm số, quy định rằng với giá trị nào đó, thì xác suất sinh ra data có giá trị đó nên cao hay thấp. Vậy ta dựng mô hình bằng cách nào. Có hai cách, một là mô hình có tham số (parametric model), trong đó ta dùng một hàm số, có quy luật bị chi phối bởi tham số: f(x|θ) và ta sẽ đi tìm cái tham số cũng như dạng của hàm f này và hai là, mô hình phi tham số (non-parametric model).
>
>
>
> Vậy thì, bài toán đi tìm cái hàm f chi phối quy luật của data thật sự là rất phức tạp, vì ta không biết phải làm gì, hay dạng của f thật sự là gì cả. Do đó, ta mới tiếp cận theo lối: chấp nhận rủi ro, thông qua việc đặt ra vài giả định, nhằm đơn giản bớt bài toán. Ví dụ, ta giả định phân phối f là một phân phối có dạng nào đó, ví dụ normal(μ, σ²), và từ đó dùng các cách tiếp cận như MLE, Bayes, ta đi tìm cách estimator ra μ, σ². Đây chính là bài toán inference - point estimation cho population parameter. Như vậy, đã giả định thì có thể sai, có thể phân phối gốc hoàn toàn không phải là normal, thì cái estimator của ta tìm ra dù có tốt mấy cũng thành sai. Từ đó mới đẻ ra các tiêu chí như robustness mà mình đang học ở Chapter 10 - Casella, đó là: dưới sự thật rằng giả định ban đầu bị sai thì estimator còn tốt không?
>
>
>
> Quay lại bối cảnh machine learning với bài toán regression, giả sử quan sát được bộ dữ liệu (𝐱1, t1), ....(𝐱n, tn), mục đích tối thượng cũng là, ta muốn mô phỏng cái quy luật giúp map 𝐱 với t. Vậy thì để mô phỏng, ta cũng có thể dùng parametric model, đi tìm một hàm số y(𝐱,𝐰) với dạng và giá trị 𝐰 sao cho hàm này phản ánh, mô phỏng sát nhất với quy luật thực tế giữa 𝐱 và t. Hoặc cũng có thể dùng non-parametric model.
>
>
>
> Vậy thì giả sử chọn parametric model, ta cũng sẽ thấy bài toán đặt ra quá phức tạp, vì đâu có biết cái quy luật thực tế của 𝐱 và t nó có hình thù ra sao. Do đó, ta cũng đơn giản hóa bài toán, bằng cách đặt ra các giả định. Ví dụ, ta cho rằng quy luật này là một hàm tuyến tính đối với 𝐰, và phi tuyến đối với 𝐱, để rồi theo các cách tiếp cận đã biết, ta đi tìm ra 𝐰.
>
>
>
> Tới đây ta có thể hiểu model là cái gì - nó chỉ là mô hình ta muốn xây dựng để mô phỏng thực tế:
>
>
>
> Với bài toán population parameter inference, thì mô hình là cái distribution f(x|θ) của 𝐗1,𝐗2,...𝐗n mà ta muốn tìm dạng của nó và giá trị parameter θ.
>
>
>
> Với machine learning, mô hình có thể là **joint distribution** của (T1,𝐗1), (T2,𝐗2),...(Tn,𝐗n): f(t1,..tn,𝐱1,..𝐱n|𝐰) hoặc **conditional distribution** T1,T2,..Tn dựa trên input 𝐱1,..𝐱n: f(t1,t2,...tn|𝐰,𝐱1,..𝐱n) như trong bài toán regression
>
>
>
> Và trong cả hai, thường thì ta đặt ra giả định về dạng của nó để giúp đơn giản hóa bớt, chỉ còn phải đi ước lượng tham số của nó.
>
>
>
> Ví dụ giả định f(x|θ) là 𝒩(x|μ,σ²) ⇒ f(𝐱|θ) = Πi 𝒩(xi|μ, σ²) đi estimate μ, σ²
>
>
>
> giả định Ti|𝐱i \~ 𝒩(𝐰ᵀΦ(𝐱i), 1/β) ∀i=1,...N (1)
>
>
>
> ⇒ f(t1,t2,...tn|𝐰,β,𝐱1,𝐱2,..𝐱n) = Πi 𝒩(ti | 𝐰ᵀΦ(𝐱i), 1/β)
>
>
>
> và ta đi estimate 𝐰, β
>
>
>
> ---
>
>
>
> Vậy sao phải so sánh model với nhau. À thì là vì, ví dụ như trong bài toán regression, nếu data ít, và ta giả định dùng mô hình (1) nhưng có độ phức tạp cao ví dụ dùng 𝐰 có số chiều lớn bằng cách dùng nhiều hàm basis phức tạp thì có thể dẫn tới overfit, kết quả prediction có thể sẽ tệ (không generalize tốt)
>
>
>
> Nhưng nếu gỉam số tham số, và basis function, thì kết quả lại có thể khiến mô hình bị underfit, không đủ độ phức tạp
>
>
>
> Khi đó, bằng kĩ thuật regularization, ta vẫn dùng mô hình có độ phức tạp cao, nhưng đi tối ưu một tham số (regularization) để chọn ra giá trị (giúp kiểm soát) mức độ phức tạp của mô hình phù hợp.
>
>
>
> Và việc ta chọn, đi tìm giá trị tối ưu của regularization parameter này chính là model selection / comparision (bởi lẽ đó chính là ta đang so sánh các mô hình với mức complexity khác nhau để mà chọn ra cái tốt nhất).
>
>
>
> ---
>
>
>
> Rồi, quay lại bài. ý tưởng của Bayesian trong bài toán model comparision rất đơn giản: Là ta cũng **thể hiện sự không chắc chắn nên dùng model nào thông qua việc coi nó như biến ngẫu nhiên**.
>
>
>
> Giả sử ta phải so sánh L model: {ℳ1, ...ℳL}
>
>
>
> Cái này y như cách tiếp cận Bayesian cho bài toán point estimator của tham số mô hình 𝐰 vậy. Đó là, ta coi nó như random variable. Rồi chọn priori f(𝐰), và dùng Bayes rule để có posterior distribution f(𝐰|𝒟) ∝ f(𝒟|𝐰) f(𝐰). Có nghĩa là, nguyên lý chung của Bayesian, là cái gì mà ta ko chắc chắn thì cứ coi nó là biến ngẫu nhiên, rồi đi xây dựng posterior distribution cho nó, từ đó, dựa vào decision theory để mà ra quyết định.
>
>
>
> Và như vậy , thì ta sẽ **coi như ta có một random variable ℳ** (có các possible value là ℳ1,...ℳL). Rồi cũng chọn prior distribution của nó f(ℳ), và dùng Bayes rule để xây dựng posterior distribution:
>
>
>
> f(ℳ|𝒟) = f(𝒟|**ℳ**) f(ℳ) / f(𝒟)
>
>
>
> π(θ|𝐱) = f(𝐱|θ)f(θ)/f(𝐱)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=tycNSi6cf2E)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện tư duy hệ thống rất tốt, hiểu sâu bản chất 'mô hình' trong thống kê/ML là một phân phối xác suất và nắm vững triết lý Bayesian khi coi chính mô hình/chỉ số mô hình là một biến ngẫu nhiên để áp dụng quy tắc Bayes.
>
> **✓ Strengths**
> - Giải thích rất chính xác định nghĩa kỹ thuật của 'mô hình' trong Machine Learning (là phân phối hợp joint hoặc phân phối điều kiện conditional trên tập dữ liệu quan sát).
> - Kết nối mạch lạc lý do cần so sánh mô hình với bài toán overfit/underfit và điều chỉnh độ phức tạp (complexity).
> - Nắm trọn vẹn triết lý cốt lõi của Bayesian: bất kỳ đại lượng nào chưa chắc chắn (từ tham số w cho đến chính mô hình M) đều được gán prior distribution và cập nhật qua định lý Bayes.
>
> **💡 Deeper notes**
> - Trong công thức Bayes cho mô hình, thành phần p(D|M_i) được gọi là model evidence (hoặc marginal likelihood). Đây không phải là hàm likelihood thông thường mà là tích phân triệt tiêu tham số bên trong mô hình: p(D|M_i) = ∫ p(D|w, M_i) p(w|M_i) dw.
> - Ở mẫu số f(D), theo luật xác suất tổng (sum rule), nó là tổng rời rạc qua tất cả L mô hình: p(D) = ∑_{j=1}^L p(D|M_j) p(M_j).

**🔗 See also:** [Occam's razor — evidence distribution over datasets](#node-l55vqkg)

<br>

<a id="node-5ef8t75"></a>

#### Framework — model evidence, priors, and Bayes factor
<sub>Khuôn khổ — bằng chứng mô hình, tiên nghiệm và thừa số Bayes</sub>

<p align="center"><kbd><img src="assets/k9q5rh88uuj.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì f(ℳ) là cách để ta đưa vào PREFERENCE / PRIOR BELIEF về mô hình - ý là, cũng là việc ví dụ như ta ưu ái những mô hình này hơn mô hình kia (thông qua việc đưa nó vào danh sách, và thông qua việc gán giá trị xác suất lớn nhỏ cho nó).
>
>
>
> Và ở đây ta sẽ giả định các ℳ\_i đều có xác suất như nhau.
>
>
>
> Còn f(𝒟|**ℳ**\_i), được gọi là model evidence, thể hiện preference show bởi data cho các model khác nhau. Và có khi người ta gọi là **marginal likelihood** vì nó có thể được nhìn nhận theo kiểu là likelihood function over space of models, trong đó paramter được marginalized out.
>
>
>
> Đoạn này nghĩa là sao?
>
>
>
> Mình nghĩ để dễ hiểu cứ thử liên hệ nó với θ (là tham số mô hình, mà trong chương này ví dụ nó là 𝐰)
>
>
>
> posterior distribution của θ: π(θ|𝐱) ∝ f(𝐱|θ) π(θ) = L(θ|𝐱) π(θ)
>
>
>
> Thì π(θ) mang ý nghĩa là phản ánh niềm tin ban đầu của mình (experimenter) về giá trị của θ. Ví dụ như mình tin θ là biến rời rạc có các possible value θ1,..θL, nhưng ko favor thằng nào, khi đó ta cho priori là discrete uniform distribution.
>
>
>
> còn f(𝐱|θ) = L(θ|𝐱), như đã biết, thể hiện độ hợp lí của θ khi quan sát được giá trị của data.
>
>
>
> Vậy tương tự thôi
>
>
>
> posterior distribution của ℳ: f(ℳ|𝒟) ∝ f(𝒟|ℳ)f(**ℳ**)
>
>
>
> thì f(ℳ) mang ý nghĩa phản ánh niềm tin ban đầu của ta (preference của ta) về các giá trị mô hình khác nhau. Và ở đây ta tin biến ngẫu nhiên ℳ có L possible value ℳ1,...ℳL, nhưng ta cũng không chắc, không favor thằng nào nên cho chúng có xác suất như nhau
>
>
>
> còn f(𝒟|**ℳ**), tương tự như f(𝐱|θ) = L(θ|𝐱), ta cũng có thể gọi nó là L(ℳ|𝒟), marginal likelihood function mang ý nghĩa, **độ hợp lí của model ℳ khi giá trị dữ liệu quan sát được là 𝒟**.
>
>
>
> Còn sở dĩ gọi là marginal likelihood vì ý là, model ℳ thì nếu xét kĩ ra thì sẽ có phụ thuộc các giá trị của parameter nữa, nhưng ta marginalizing - tức lấy trung bình mọi giá trị khả dĩ của parameter, để không còn phụ thuộc parameter nữa.
>
>
>
> Và cuối cùng, tỉ lệ của hai model evidence f(𝒟|**ℳ**i)/f(𝒟|**ℳ**j) gọi là **Bayes factor**.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã hiểu sâu sắc bản chất của model evidence thông qua việc so sánh tương đồng trực quan với suy diễn tham số ở cấp độ mô hình.
>
> **✓ Strengths**
> - Sử dụng phép tương đương (analogy) giữa posterior của tham số theta và posterior của model M rất chính xác và sáng tỏ.
> - Nắm vững bản chất của marginal likelihood: xem model M như một 'tham số' cấp cao hơn và tích hợp/loại bỏ (marginalize out) các tham số bên trong bằng tích phân kỳ vọng theo prior.
> - Hiểu đúng vai trò của prior trên không gian mô hình và định nghĩa Bayes factor.
>
> **💡 Deeper notes**
> - Khi nói 'lấy trung bình mọi giá trị khả dĩ của parameter', về mặt toán học chính xác là lấy tích phân kỳ vọng có trọng số theo phân phối tiên nghiệm của tham số: p(D|M) = ∫ p(D|w, M) p(w|M) dw.

**🔗 See also:** [Occam factor — evidence approximation (2/2): complexity penalty interpretation](#node-3bm8r68) · [KL divergence — expectation of log Bayes factor favoring true model](#node-7rkr8xy) · [Section 5.7.2 Hyperparameter Optimization](./572_hyperparameter_optimization.md#node-lp5frz3)

<br>

<a id="node-n24grkd"></a>

##### Averaging and selection — predictive distribution as mixture
<sub>Trung bình và lựa chọn — phân phối dự đoán dạng hỗn hợp</sub>

<p align="center"><kbd><img src="assets/kwccpvuo3k.png" width="80%"></kbd></p>

> [!NOTE]
> Và khi đã derive được posterior distribution f(ℳ|𝒟), ta sẽ xây dựng predictive distribution
>
>
>
> f(t|𝐱, 𝒟) = Σi=1:L f(t|𝐱, ℳi, 𝒟) f(ℳi|𝒟)
>
>
>
> Giải thích công thức này: Rất đơn giản, giống như ta có f𝐗,Y(x,y) với 𝐗,Y là discrete random variable, thì bằng cách marginalizing joint pdf của 𝐗,Y over mọi possible value y1,...yK của Y ta sẽ có marginal distribution của 𝐗: f𝐗(x) = Σi=1,2..K f𝐗,Y(𝐗,yi). Và f(𝐗, yi) = f(𝐗|yi)fY(yi). Nên:
>
>
>
> f𝐗(x) = Σi=1,2..K f(𝐗|yi)fY(yi)
>
>
>
> với việc ta coi ℳ là random variable có các possible value ℳ1,...ℳL thì thì joint distribution của T|𝐱 và ℳ là f(t, ℳ|𝐱, **𝒟**). Marginalizing joint pdf của T|𝐱 và ℳ, ta sẽ có pdf của T|𝐱:
>
>
>
> f(t|𝐱, 𝒟) = Σi=1:L f(t|𝐱, ℳi, 𝒟) f(ℳi|𝒟)
>
>
>
> hoặc cũng có thể hiểu như sau:
>
>
>
> Trước đây predictive distribution f(t|𝐱, 𝒟) thật ra là đang dựa trên một model cụ thể (ví dụ như mô hình linear với regularization factor là bao nhiêu đó), kí hiệu nó là **ℳ**, nên ta có thể ghi là f(t|𝐱, ℳ, 𝒟) với ℳ chỉ là fix value, chỉ một mô hình cụ thể. Và với ℳ, 𝒟, 𝐱 đều fix, thì f(t|𝐱, ℳ, 𝒟) là một fixed value.
>
> Nhưng nay, với cách tiếp cận Bayesian, ta coi ℳ là random variable, và posterior distribution là f(ℳ|𝒟). Thì lúc này f(t|𝐱, ℳ, 𝒟) không còn là fixed value nữa, nó là hàm của random variable ℳ nên bây giờ nó trở thành random variable luôn (nhớ thần chú thầy Joe mập trong Stat110: hàm của random variable là random variable). Và vì là random variable ta có thể lấy kì vọng:
>
>
>
> E\[f(t|𝐱, ℳ, 𝒟)\] với chú thích đây là E\[g(ℳ)\] với g(ℳ) = f(t|𝐱, ℳ, 𝒟) và **ℳ** \~ f(ℳ|𝒟)
>
>
>
> Dùng LOTUS (ôn nhanh, cho discrete 𝐗 \~ f(x) có các possible value x1,...xN, thì với Y = g(𝐗), LOTUS cho phép tính E\[Y\] = E\[g(𝐗)\] = Σi=1:N g(xi)f(xi).
>
>
>
> Vậy ở đây, E\[g(ℳ)\] = Σi=1:L g(ℳi)f(ℳi|𝒟)
>
>
>
> thế hàm g(ℳ) = f(t|𝐱, ℳ, 𝒟) vô lại ta sẽ có:
>
>
>
> E\[f(t|𝐱, ℳ, 𝒟)\] = Σi=1:L f(t|𝐱, ℳi, 𝒟) f(ℳi|𝒟)
>
>
>
> Như vậy, góc nhìn này giúp ta thấy rõ hơn bản chất chỉ là ta đang lấy average (của f(t|𝐱, ℳ, 𝒟) trên mọi possible value của ℳ (bản chất của kì vọng / expected value chỉ là lấy trung bình thôi có trọng số thôi)
>
>
>
> Và nhờ đó ta cũng hiểu câu dưới khi gs Bishop nói cái này là một ví dụ của MIXTURE DISTRIBUTION, trong đó ta averaging các predictive distribution f(t|𝐱, ℳi, 𝒟) với trọng số (weight) là posterior distribution f(ℳi|𝒟).
>
>
>
> ---
>
>
>
> Ông cho biết thêm, lấy ví dụ, nếu ta có hai model ℳ1, ℳ2, có posterior equally likely (ý là xác suất bằng nhau). Và trong đó một cái cho ra predictive distribution f(t|𝐱, ℳ1, 𝒟) có dạng tập trung quanh mốc t = a. Còn cái kia cho f(t|𝐱, ℳ2, 𝒟) có dạng tập trung quanh mốc t = b. Thì cái overal predictive distribution sẽ là BI-MODAL (!) model - tức là một mô hình có 2 đỉnh tại a, b thay vì chỉ có một đỉnh tại (a+b)/2
>
>
>
> (!) Chú ý, ko phải binomial đâu nhé, đừng có bị nhầm.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích cặn kẽ bản chất của công thức (3.67) qua cả hai góc nhìn: luật xác suất toàn phần (marginalization) và kỳ vọng (LOTUS / mixture distribution).
>
> **🟡 Minor issues**
>
> **1.** *"joint distribution của T|𝐱 và ℳ là f(t, ℳ|𝐱, 𝒟). Marginalizing joint pdf của T|𝐱 và ℳ, ta sẽ có pdf của T|𝐱"*
>
> Khi khai triển f(t, ℳ|𝐱, 𝒟) = f(t|𝐱, ℳ, 𝒟)f(ℳ|𝐱, 𝒟), bạn đã ngầm dùng giả thiết f(ℳ|𝐱, 𝒟) = f(ℳ|𝒟). Về mặt kỹ thuật, posterior của mô hình ℳ chỉ phụ thuộc vào tập dữ liệu huấn luyện 𝒟, hoàn toàn độc lập với điểm truy vấn mới 𝐱.
>
>
> **✓ Strengths**
> - Liên hệ rất chuẩn xác công thức Bayesian Model Averaging với luật xác suất toàn phần và marginalization của biến ngẫu nhiên rời rạc.
> - Góc nhìn đưa predictive distribution về dạng kỳ vọng E[g(ℳ)] qua định lý LOTUS rất trực quan, làm sáng tỏ bản chất của mixture distribution.
> - Hiểu chính xác ví dụ phân phối đa đỉnh (bimodal) và phân biệt rõ ràng giữa bimodal với binomial.
>
> **💡 Deeper notes**
> - Trong thực tế, việc lấy tổng qua toàn bộ không gian mô hình (L mô hình) thường bất khả thi nếu không gian mô hình quá lớn hoặc liên tục, khi đó người ta thường dùng xấp xỉ (như MAP model selection, BIC) hoặc lấy mẫu MCMC.

<br>

<a id="node-tmo40n6"></a>

###### Averaging and selection — point selection versus full averaging
<sub>Trung bình và lựa chọn — lựa chọn điểm so với trung bình hóa đầy đủ</sub>

<p align="center"><kbd><img src="assets/xn0guxtuv2e.png" width="80%"></kbd></p>

> [!NOTE]
> Ý này là sao? khi gs nói rằng một cách đơn giản để "model averaging" (tạm dịch là lấy trung bình qua các model) là ta sẽ dùng cái model có xác suất cao nhất (most probable), và chỉ lấy mình nó (alone) để mà dự đoán.
>
>
>
> Cái này nó y chang như khi ta tìm 𝐰 (nói theo ngôn ngữ thống kê là ta đi infer (suy luận) giá trị của 𝐰 bằng cách tìm một point estimation (là một hàm số dựa trên data) cho 𝐰) mà khi theo Bayesian approach, ta sẽ đi tìm posterior distribution của nó: f(𝐰|𝒟), từ đó, ta có thể dựa vào decision theory giúp chỉ cho ta cách để đưa ra point estimation thế nào cho tối ưu, và kết quả có thể là mean hoặc median hoặc gì gì đó của posterior distribution. Ví dụ như khi tìm ra posterior là Normal, thì một cách hợp lý để point estimate đó là dùng cái mean nơi có posterior probability cao nhất. Nhưng đi xây dựng posterior distribution rồi lại lấy một point estimation để lắp vào hàm dự đoán y(𝐰,𝐱) thì nó mang tính Bayesian nửa mùa. Do đó, cách làm Bayesian hoàn chỉnh là không cần care về ước lượng điểm cho w làm gì, mà chỉ việc dùng cái distribution đó, để marginalizing f(t|𝐱,𝐰) over mọi possible value của 𝐰 tuân theo f(𝐰|𝒟). Khi đó predictive distribution f(t|𝐱,𝒟) mang ý nghĩa đã tính trung bình trên mọi 𝐰 rồi.
>
>
>
> Vậy thì ở đây cũng y hệt, khi ta có posterior distribution của model f(ℳ|𝒟), thì cách làm trọn vẹn theo Bayesian chính là ta sẽ dùng distribution này để marginalizing over mọi possible value của model, để có predictive distribution. Thế thì cái ở đoạn trên ta cũng có predictive distribution nhưng phải hiểu là đang làm việc với một model cụ thể nào đó, ví dụ có thể gọi là f(t|𝐱) ở trên là f(t|𝐱,ℳ,𝒟). Còn bây giờ, ta cũng tính trung bình trên mọi possible value của model, để có f(t|𝐱,𝒟) không còn phụ thuộc model cụ thể nào nữa.
>
>
>
> Thế thì, tuy đó là cách làm mang tính là thuần túy Bayesian, nhưng quay ngược lại, ta cũng có thể làm theo kiểu nửa mùa Bayessian, đó là lại đi chọn một cái point estimation của model ℳ (y như làm nửa mùa bằng cách lấy point estimation của 𝐰 và ráp vào y(𝐰,𝐱) đã nói ở trên). Và một cách hợp lý để chọn là lấy cái model có xác suất cao nhất (y như lấy 𝐰 có posterior probability cao nhất), à cái này được gọi là model selection.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện khả năng liên hệ và tư duy trực quan rất xuất sắc khi so sánh sự tương đồng giữa 'marginalization over parameters vs. MAP' với 'Bayesian Model Averaging vs. Model Selection'.
>
> **✓ Strengths**
> - Nắm bắt rất chính xác bản chất của Model Selection như một dạng xấp xỉ điểm (tương tự MAP) cho việc lấy trung bình Bayes (Bayesian Model Averaging).
> - Hiểu rõ vai trò của việc marginalize trên không gian tham số cũng như không gian mô hình để tạo ra predictive distribution hoàn chỉnh.
>
> **💡 Deeper notes**
> - Trong không gian mô hình, tập hợp các mô hình {M_m} thường là tập rời rạc, do đó phép tích phân (marginalizing) thực tế thường là phép lấy tổng có trọng số theo posterior: p(t|x, D) = sum_m p(t|x, M_m, D) p(M_m|D).
> - Việc chọn mô hình có xác suất hậu nghiệm lớn nhất p(M|D) (Maximum A Posteriori Model) tương ứng với hàm loss 0-1 trong lý thuyết quyết định (Decision Theory) ở cấp độ mô hình.

<br>

<a id="node-dmy6nc7"></a>

###### Occam factor — marginal likelihood via parameter integration
<sub>Thừa số Occam — hợp lý biên qua tích phân loại bỏ tham số</sub>

<p align="center"><kbd><img src="assets/oq6sviqwik.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo qua đoạn này, đại ý là vầy:
>
>
>
> Ta đã hiểu rằng model thì có tham số 𝐰. Ý là, nói về một model cụ thể nào đó, ví dụ ℳ1, thì bản thân nó, cũng có vô số giá trị tham số 𝐰. Vậy thì đại ý là dùng sum rule và product rule, ta sẽ thấy f(𝒟|**ℳ**) chính là kết quả khi ta tính trung bình f(𝒟|**ℳ**) trên mọi giá trị khả dĩ của tham số 𝐰.
>
>
>
> Để hiểu công thức 3.68 thật ra có nhiều cách. Một cách đơn giản, đó là:
>
>
>
> xét hàm số sau: nhận input là model ℳi, và giá trị tham số 𝐰, và dưới mô hình này, thì ta sinh ra (sampling ra) data 𝒟, thì ta tính xác suất của giá trị cụ thể data 𝒟 là bao nhiêu (tương tự như f(𝐱|θ), mang ý nghĩa dựa giá trị population parameter θ thì xác xuất sample 𝐗 mang giá trị cụ thể 𝐱 là bao nhiêu). Và ta kí hiệu nó là f(𝒟|**ℳ**i, 𝐰).
>
>
>
> Dĩ nhiên, với ℳi fixed, 𝐰 fixed, thì đây chỉ là một fixed number.
>
>
>
> Thế rồi, ta mới không coi w là fixed nữa, mà nó là một random variable có phân phối là f(𝐰|ℳi)...
>
>
>
> (chú ý chỗ này dễ lú: chỗ này không phải là f(𝐰|𝒟), mà ở đây ý là nói về prior distribution của 𝐰 khi mô hình là ℳi. Hay nói cách khác, bữa giờ ta nói về prior và posterior distribution của 𝐰, thì có thể hiểu là với model cụ thể nào đó, nên chúng là f(𝐰|ℳ) và f(𝐰|𝒟, ℳ) thì cái đang nói ở đây chính là cái prior distribution như vậy)
>
>
>
> ..thì lúc này, f(𝒟|**ℳ**i, 𝐰), là hàm số của một random variable, nên cũng là random variable. Và ta sẽ lấy kì vọng của cái random variable này, tức E\[f(𝒟|**ℳ**i, 𝐰)\] với 𝐰 \~ f(𝐰|ℳi) Theo LOTUS, nhắc lại nhanh, nói rằng khi ta có 𝐗 có distribution pdf f(x), và Y = g(𝐗), thì EY = ∫g(x)f(x)dx, vậy thì ở đây áp dụng LOTUS ta cũng có:
>
>
>
> E\[f(𝒟|**ℳ**i, 𝐰)\] với 𝐰 \~ f(𝐰|ℳi) = ∫f(𝒟|**ℳ**i, 𝐰) f(𝐰|ℳ) d𝐰, chính là công thức 3.68.
>
>
>
> Như vậy, ta có thể thấy f(𝒟|ℳ) có bản chất chỉ là ta đang tính f(𝒟|**ℳ**i, 𝐰) - mang ý nghĩa là xác suất của data 𝒟 dựa trên model ℳi có bộ tham số giá trị cụ thể 𝐰, nhưng lấy trung bình qua mọi possible value của 𝐰, với 𝐰 \~ f(𝐰|ℳi)
>
>
>
> Và đây cũng chính là ý tiếp theo khi gs nói, với góc nhìn (perspective) sampling, thì cái này chính là xác suất của việc sinh ra dataset 𝒟 từ một model (**ℳ**i) có giá trị tham số là 𝐰 được sampled randomly từ prior distribution f(𝐰|ℳi). Hiểu thế này, nói rằng theo sampling perspective, thì tức là ta sẽ làm như sau:
>
>
>
> sampling w từ f(w|ℳi), lắp w vào hàm f(𝒟|ℳi, w), tính ra ví dụ f1,
>
>
>
> sampling w từ f(w|ℳi), lắp w vào hàm f(𝒟|ℳi, w), tính ra ví dụ f2,
>
>
>
> ..
>
>
>
> sampling w từ f(w|ℳi), lắp w vào hàm f(𝒟|ℳi, w), tính ra ví dụ fn,
>
>
>
> và ta đây chính là một sample: F1,...Fn có observed value f1,...fn. với F = f(𝒟|ℳi, w) (F là random variable có được bởi áp hàm f(𝒟|ℳi, w) lên random variable w).
>
>
>
> và ta lấy trung bình Fbar = (Σi Fi)/n.
>
>
>
> Theo Law Of Large number, đã học (Casella, hay Stat110, xem link) thì sample mean sẽ converge in probabililty về true mean, mà true mean ở đây chính là E\[F\], chính là E\[f(𝒟|**ℳ**i, 𝐰)\] ở trên.
>
>
>
> ---
>
>
>
> Còn nếu muốn giải thích theo sum rule hay product rule cũng được:
>
>
>
> Đơn giản là, ta xét joint probability: f(𝒟, 𝐰|ℳi), và đi marginalizing over mọi possible value của 𝐰 với 𝐰 \~ f(𝐰|ℳi) thì như đã học ở Stat110 hay Casella, khi marginalizing joint pdf của 𝐗, Y over y thì ta có marginal pdf của 𝐗: f𝐗(x) = ∫f(x,y)dy. Thay f(x,y) bằng f(x|y)f(y), ta có f𝐗(x) = ∫f(x|y)f(y)dy. Vậy ở đây cũng vậy:
>
>
>
> f(𝒟|**ℳ**i) = ∫f(𝒟, 𝐰|**ℳ**i)d𝐰 = ∫f(𝒟|**ℳ**i,𝐰)f(𝐰|ℳi)d𝐰
>
>
>
> Vậy thì cái vụ marginalizing joint pdf của 𝐗, Y over y sẽ cho ra marginal distribution của 𝐗 chính là sum rule và product rule đó, mà ta còn nhớ, nguồn gốc của nó trong Stat110, chính là có cái tên gọi là LOTP: Luật xác suất toàn phần.
>
>
>
> ---
>
>
>
> Cuối cùng, chỉ là ông nói rằng, cái f(𝒟|**ℳ**i) thật ra chính là cái xuất hiện ở mẫu số trong:
>
>
>
> f(w|𝒟, ℳi) = f(𝒟|w, ℳi) f(w|ℳi) / f(𝒟|ℳi)
>
>
>
> Ý này ko có gì đặc biệt.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu bài rất tốt, giải thích rõ ràng công thức 3.68 dưới nhiều góc nhìn (kỳ vọng/LOTUS, Monte Carlo, và luật xác suất toàn phần). Có một lỗi đánh máy nhỏ và một điểm khác biệt nhỏ về góc nhìn lấy mẫu (sampling perspective) cần lưu ý.
>
> **🟡 Minor issues**
>
> **1.** *"ta sẽ thấy f(𝒟|ℳ) chính là kết quả khi ta tính trung bình f(𝒟|ℳ) trên mọi giá trị khả dĩ của tham số 𝐰."*
>
> Lỗi gõ nhầm ký hiệu: vế sau phải là tính trung bình của f(𝒟|w, ℳ) qua mọi giá trị w (như bạn đã viết đúng ở các đoạn sau), chứ không phải f(𝒟|ℳ).
>
> **2.** *"sampling w từ f(w|ℳi), lắp w vào hàm f(𝒟|ℳi, w), tính ra ví dụ f1,... và ta lấy trung bình Fbar = (Σi Fi)/n."*
>
> Cách bạn diễn giải ở đây là ước lượng Monte Carlo cho kỳ vọng của likelihood. Trong khi đó, ý nguyên văn của Bishop ('sampling perspective') đề cập đến quy trình sinh dữ liệu (generative process): bốc ngẫu nhiên w ~ p(w|ℳ), sau đó sinh tập dữ liệu 𝒟 ~ p(𝒟|w, ℳ). Xác suất để quy trình này sinh ra đúng tập 𝒟 chính là p(𝒟|ℳ).
>
>
> **✓ Strengths**
> - Vận dụng chính xác định lý LOTUS để giải thích tích phân như một kỳ vọng của likelihood dưới prior distribution.
> - Liên hệ rất tốt quy tắc sum/product rule với marginalization và định lý xác suất toàn phần (LOTP).
> - Hiểu bản chất marginal likelihood đóng vai trò là hằng số chuẩn hóa (normalizing constant) trong mẫu số của định lý Bayes.
>
> **💡 Deeper notes**
> - Dù việc dùng Monte Carlo sample w rồi tính trung bình likelihood là trực giác tính toán hợp lý cho tích phân, việc hiểu theo nghĩa generative model (sample w trước, rồi dùng w đó sinh data) sẽ giúp bạn dễ nắm bắt bản chất của các mô hình sinh (Generative Models) sau này hơn.

**🔗 See also:** [Theorem 5.5.2 — statement and Chebyshev proof *(Statistical Inference - Casella)*](../statistical_inference_casella/55_convergence_concepts.md#node-j5m3pa1) · [Theorem 5.5.9 — statement *(Statistical Inference - Casella)*](../statistical_inference_casella/55_convergence_concepts.md#node-0yeml4r)

<br>

<a id="node-qzhn5db"></a>

###### Occam factor — evidence approximation (1/2): one-parameter derivation
<sub>Thừa số Occam — xấp xỉ bằng chứng (1/2): dẫn xuất với một tham số</sub>

<p align="center"><kbd><img src="assets/ocexek5e5ra.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lqifmwkfmic.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đoạn này là sao, cùng tìm hiểu:
>
>
>
> Đại ý là, gs nói rằng ta sẽ có thể có vài insight (tạm hiểu là hiểu biết) về model evidence (tức là cái f(𝒟|**ℳ**i) nãy giờ đang nói) bằng cách làm như sau:
>
>
>
> Đầu tiên, để đơn giản ta xét 𝐰 chỉ là scalar, tức là model chỉ có một paramter thôi.
>
>
>
> Và xét posterior distribution của **w:** như đã biết f(w|𝒟, ℳi) = f(𝒟|ℳi,w) f(w|ℳi) / f(𝒟i|ℳi)
>
>
>
> bỏ bớt ℳi cho gọn về mặt kí hiệu (chứ phải hiểu là phải đang trong một model ℳi cụ thể):
>
>
>
> f(w|𝒟) = f(𝒟|w) f(w) / f(𝒟i)
>
>
>
> và dùng cách thể hiện proportional cho gọn, vì f(𝒟i) chỉ là constant dương.
>
>
>
> f(w|𝒟) ∝ f(𝒟|w) f(w)
>
>
>
> Tiếp, ta sẽ giả định (Để đơn giản hóa bài toán) là cái posterior distribution over parameter này nó có dạng kiểu như mọi xác suất đều dồn hết về 1 vùng có bề rộng Δw_posterior, và tại điểm wMAP, với chiều cao là xác suất tại đó f(wMAP|𝒟).
>
>
>
> Và ta giả định tiếp prior distribution là uniform (α, β) có bề rộng α đến β là Δw_prior.
>
>
>
> Rồi, thế thì lôi lại công thức f(𝒟|**ℳ**i) = ∫f(𝒟|**ℳ**i, 𝐰) f(𝐰|ℳ) d𝐰
>
>
>
> và bỏ đi ℳi cho gọn như đã nói, cũng như 𝐰 là scalar (nên viết chữ thường) ta sẽ có:
>
>
>
> f(𝒟) = ∫f(𝒟|w) f(w) dw
>
>
>
> với prior distribution là uniform (α, β), ta có f(w) = 1/(β - α) = 1/Δw_prior
>
>
>
> ⇒ f(𝒟) = ∫f(𝒟|w) \[1/Δw_prior\] dw
>
>
>
> = \[1/Δw_prior\] ∫f(𝒟|w) dw (đưa ra ngoài tích phân)
>
>
>
> = \[1/Δw_prior\] ∫f(𝒟|w) dw
>
>
>
> Tiếp, ∫f(𝒟|w) dw bằng cái gì?
>
>
>
> Một điểm rất quan trọng cần chú ý: Cái ta cần tính là ∫f(𝒟|w)dw, thì phải hiểu, nó là diện tích của đồ thị hàm f(𝒟|w) với tư cách là hàm của w, xét trên miền w từ -∞ tới ∞. Và ta lập luận như sau.
>
>
>
> Ta đã giả định f(w|𝒟) có dạng hình chữ nhật tại wMAP, rộng Δw_posterior, cao f(wMAP|𝒟), đương nhiên vì tính valid của pdf, diện tích của hình chữ nhật này Δw_posterior × f(wMAP|𝒟) phải ≈ 1 (dù rằng ta sẽ không xét đến đặc điểm này)
>
>
>
> Thế thì f(w|𝒟) = f(𝒟|w)f(w)/f(𝒟), với f(w) với giả định của prior distribution, ta coi như constant, f(𝒟) cũng vậy. Cho nên, f(𝒟|w), với tư cách là hàm theo w, sẽ = f(w|𝒟) nhân một constant c = f(𝒟)/f(w) = f(𝒟) Δw_prior
>
>
>
> f(𝒟|w) = c × f(w|𝒟)
>
>
>
> **Khúc này quan trọng:**
>
>
>
> Đến đây hãy hình dung khi w chạy trên trục số, khi nó chạy qua vùng có bề rộng Δw_posterior quanh wMAP, thì hàm f(w|D) và f(D|w) (trong tư cách là hàm theo w) sẽ đều nhảy vọt lên. Với f(w|𝒟) thì nó nhảy lên để mang giá trị f(wMAP|𝒟) thì f(D|w) nó sẽ nhảy vọt lên để mang giá trị nào đó, ta gọi là f(𝒟|wMAP). (dĩ nhiên hai cái này không bằng nhau), và khi đi qua vùng đó thì đồ thị xuống lại.
>
>
>
> như vậy, cái tích phân ∫f(𝒟|w) dw vốn bản chất chỉ là diện tích của đồ thị hàm f(𝒟|w) trong tư cách là hàm theo w, xét từ -∞ tới ∞, thì có thể hiểu cũng chỉ là diện tích của cái hình chữ nhật bề rộng Δw_posterior cao f(𝒟|wMAP) đặt tai w = wMAP mà thôi.
>
>
>
> Vậy cái tích phân này = f(𝒟|wMAP) × Δw_posterior
>
>
>
> Do đó f(𝒟) = \[1/Δw_prior\] × f(𝒟|wMAP) × Δw_posterior
>
>
>
> = f(𝒟|wMAP) × \[Δw_posterior / Δw_prior\]
>
>
>
> Lấy log ta sẽ có 3.71:
>
>
>
> ln f(𝒟) = ln \[f(𝒟|wMAP) × \[Δw_posterior / Δw_prior\]\]
>
>
>
> ⇔ ln f(𝒟) = ln \[f(𝒟|wMAP)\] + ln \[Δw_posterior / Δw_prior\]

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú giải thích rất chi tiết, mạch lạc và trực quan bản chất hình học của phép xấp xỉ tích phân model evidence. Có một lỗi ký hiệu nhỏ không đáng kể.
>
> **🟡 Minor issues**
>
> **1.** *"f(w|𝒟, ℳi) = f(𝒟|ℳi,w) f(w|ℳi) / f(𝒟i|ℳi)"*
>
> Lỗi gõ phím nhỏ ở mẫu số: biến cố dữ liệu là 𝒟 chứ không mang chỉ số i (𝒟i), trong khi ℳ mới mang chỉ số mô hình i.
>
>
> **✓ Strengths**
> - Diễn giải trực quan xuất sắc: hiểu đúng bản chất phép xấp xỉ tích phân là diện tích hình chữ nhật (chiều cao tại cực đại nhân bề rộng dải nhọn).
> - Lập luận chặt chẽ khi chứng minh rằng dưới prior phẳng, hàm likelihood f(𝒟|w) cũng có đỉnh nhọn cùng bề rộng Δw_posterior quanh w_MAP như posterior.
> - Từng bước biến đổi toán học rõ ràng và khớp hoàn toàn với hai công thức (3.70) và (3.71) trong tài liệu gốc.
>
> **💡 Deeper notes**
> - Khi prior p(w) là phẳng (flat prior), điểm cực đại hậu nghiệm w_MAP thực chất trùng với điểm cực đại hợp lý w_ML (Maximum Likelihood).
> - Phép xấp xỉ này ngầm giả định rằng khoảng hỗ trợ Δw_prior bao trùm hoàn toàn vùng nhọn Δw_posterior và p(w) không đổi đáng kể trên toàn bộ vùng có khối lượng xác suất của likelihood.

<br>

<a id="node-3bm8r68"></a>

###### Occam factor — evidence approximation (2/2): complexity penalty interpretation
<sub>Thừa số Occam — xấp xỉ bằng chứng (2/2): Ý nghĩa phạt độ phức tạp</sub>

<p align="center"><kbd><img src="assets/sjbxv70235f.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/2gz7xeffjvp.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là kết quả này, cho ta một góc nhìn quan trọng.
>
>
>
> ln f(𝒟) = ln \[f(𝒟|wMAP)\] + ln \[Δw_posterior / Δw_prior\]
>
>
>
> Nên nhớ thêm rằng các ta đang xét một model cụ thể ℳi nào đó, chẳng qua là ta bỏ (omit) cho bớt dài dòng. Nên đúng ra sẽ là:
>
>
>
> ln f(𝒟|**ℳ**i) = ln \[f(𝒟|wMAP,**ℳ**i)\] + ln \[Δw_posterior / Δw_prior\]
>
>
>
> 𝐗ét term thứ nhất ln f(𝒟|wMAP,**ℳ**i), nó là cái gì?
>
>
>
> thì f(𝒟|wMAP, **ℳ**i) chính là: xác suất (pdf) của observed data 𝒟 nếu như / dựa trên việc mô hình là **ℳ**i và giá trị tham số của ℳi lấy bằng ước lượng điểm (của tham số) có posterior probability cao nhất (maximum posterior) wMAP. Mà ta có thể nói theo cách khác: Nếu distribution ℳi, với tham số wMAP, thì xác suất của data quan sát được 𝒟 là bao nhiêu.
>
>
>
> Và nếu nhớ lại hàm likelihood, L(w|𝒟) (hay ghi thêm **ℳ**i để cho rõ là ta đang xét model ℳi, L(w|𝒟, **ℳ**i), có định nghĩa là độ hợp lý của giá trị tham số w (của mô hình ℳi), khi data quan sát được là 𝒟, và có giá trị theo định nghĩa chính là bằng f(𝒟|w,**ℳ**i). Thì như vậy, f(𝒟|wMAP, **ℳ**i) cũng có thể được hiểu là **độ hợp lý của wMAP khi giá trị quan sát được của data là 𝒟**.
>
>
>
> (Đương nhiên nếu ta tìm w giúp tối đa hóa cái này L(w|𝒟, **ℳ**i) thì đó là maximum likelihood estimate của w, tức wML, và L(wML|𝒟, **ℳ**i) = f(𝒟|wML,**ℳ**i) sẽ chính là xác suất của observed data 𝒟 nếu mô hình ℳi có tham số là wML và cũng là tại wML, độ hợp lí sẽ lớn nhất)
>
>
>
> ---
>
>
>
> 𝐗ét cái term thứ hai: ln \[Δw_posterior / Δw_prior\]
>
>
>
> Nói lại nhanh, ta đang giả định posterior distribution của w dồn lại thành một cột có bề rộng Δw_posterios tại wMAP. Trong khi đó prior distribution của w thì trải dài đều nhau trong một vùng có bề rộng Δw_prior.
>
>
>
> Thế thì hàm ln(x), có tính chất là khi x chạy từ 0 → inf thì ln(x) sẽ từ -∞ → ∞. Do đó, nếu như với prior, xác suất của w dàn trải trên vùng rộng, nhưng sau khi quan sát data 𝒟, posterior co hẹp lại một vùng càng hẹp, thì tỉ lệ Δw_posterior / Δw_prior sẽ càng nhỏ, khiến ln của tỉ lệ này càng tiến về âm.
>
>
>
> Và do đó, nó sẽ bóp cái vế phải nhỏ lại.
>
>
>
> ---
>
>
>
> Như vậy độ lớn của của model evidence f(𝒟|ℳi), cái mà ta đã nói, mang ý nghĩa là, xác suất của giá trị quan sát được của data 𝒟 nếu như model thật sự là ℳi, lấy trung bình trên mọi giá trị khả dĩ của tham số của ℳi.
>
>
>
> Và nếu mượn khái niệm likelihood, để đặt ra hàm likelihood L(ℳi|𝒟) mang ý nghĩa độ hợp lý của model ℳi nếu như data quan sát được là 𝒟. Và trong phần trên (𝐗em link Model Evidence and Bayes Factor), gs Bishop cũng có nói ý này, đó ta model evidence có thể được gọi là marginal likelihood vì ta có thể xem nó như likelihood function xét trên không gian models.
>
>
>
> ("The model evidence is sometimes also called the marginal likelihood because it can be viewed as a likelihood function over the space of models, in which the parameters have been marginalized out.")
>
>
>
> Và như vậy thì ta sẽ thấy rằng độ hợp lý của ℳi sẽ:
>
>
>
> Càng **lớn** nếu như dưới giả định ℳi, độ hợp lý của wMAP (của model ℳi) khi giúp giải thích cho 𝒟 càng lớn.
>
>
>
> Ví dụ, ln f(𝒟|wMAP)\_**ℳ**1 lớn hơn f(𝒟|wMAP)\_**ℳ**2 thì cái term 1 đang giúp độ hợp lý của ℳ1 cao hơn so với độ hợp lý của ℳ2.
>
>
>
> Càng **nhỏ** nếu như dưới giả định ℳi, sự chênh lệch của prior distribution và posterior distribution càng lớn. Ví dụ như dưới giả định ℳ1, thì tỉ lệ của Δw_posterior/ Δw_prior nhỏ hơn tỉ lệ này khi giả định model ℳ2 thì term 2 sẽ giúp độ hợp lí của ℳ2 cao hơn độ hợp lí của ℳ1
>
>
>
> ---
>
>
>
> Và như vậy, trong cuộc đua của ℳ1 và ℳ2, thì cái term số 2, chính là cái term khiến phạt model overfit với data.
>
>
>
> ---
>
>
>
> Và ý tiếp theo là, nếu ta xét qua model có không phải chỉ 1 parameter w như nãy giờ đang xét mà là M parameter, và gỉa định thêm là M cái w1,...wM này cũng đều có cùng một tỉ lệ Δw_posterior / Δw_prior. Khi đó nếu lặp lại các bước khai triển ban đầu ta sẽ có kết quả:
>
>
>
> ln f(𝒟) = ln \[f(𝒟|𝐰MAP)\] + M ln \[Δw_posterior / Δw_prior\] (w giờ là vector, nên viết đậm 𝐰)
>
>
>
> Để rồi ta sẽ có thể có thêm nhận định quan trọng như sau:
>
>
>
> Đó là, giả sử như ln \[Δw_posterior / Δw_prior\] đang âm, thể hiện mức phạt cho việc làm cho prior và posterior quá khác nhau. Thì khi ta tăng số lượng tham số lên, mức phạt này sẽ bị nhân lên M lần. Do đó, mới nói, mức phạt dành cho sự tăng lên của độ phức tạp mô hình (complexity penalty) sẽ tăng tuyến tính với số lượng parameter M.
>
>
>
> Và dĩ nhiên khi tăng số lượng tham số, thì term đầu sẽ tăng vì mô hình càng phức tạp thì càng dễ fit với data.
>
>
>
> Như vậy, để chọn ra model có độ phức tạp tối ưu, ta sẽ phải cân nhắc giữa sự đánh đổi của term 1 và term 2. Và những phần sau ta sẽ có cách tiếp cận cho bài toán này.
>
>
>
> Tóm lại mình hiểu thế này:
>
>
>
> Nếu giữa hai model có cùng số lương tham số.
>
>
>
> thì cái nào giúp fit data tốt hơn (độ hợp lý của wMAP giúp giải thích cho data quan sát được 𝒟 cao hơn) sẽ là điểm cộng
>
>
>
> còn cái nào bóp méo, tạo sự chênh lệch lớn hơn giữa prior và posterior distribution của w, sẽ bị trừ điểm.
>
>
>
> Và nếu xét thêm số tham số nhiều hơn, thì tuy điểm cộng cũng sẽ tăng do model phức tạp hơn thì fit data tốt hơn nhưng những điểm trừ thì tăng tuyến tính với số tham số. Nên chưa chắc là cứ tăng số tham số là model luôn tốt hơn đâu.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu bài rất sâu sắc và trực quan về bản chất của Occam's razor và Bayesian model comparison; bạn đã diễn giải chính xác vai trò của từng thành phần trong xấp xỉ model evidence.
>
> **🟡 Minor issues**
>
> **1.** *"ln f(𝒟) = ln [f(𝒟|wMAP)] + ln [Δw_posterior / Δw_prior]"*
>
> Đây là công thức xấp xỉ (biểu diễn bằng dấu ≃ trong sách) dựa trên giả định phân phối đều hình hộp chữ nhật của prior và posterior, không phải dấu bằng tuyệt đối (=).
>
> **2.** *"ln f(𝒟|wMAP)_ℳ1 lớn hơn f(𝒟|wMAP)_ℳ2"*
>
> Có một sơ suất nhỏ về ký hiệu: bạn thiếu hàm ln ở vế sau khi so sánh ln f(𝒟|wMAP, ℳ1) với ln f(𝒟|wMAP, ℳ2).
>
>
> **✓ Strengths**
> - Hiểu rất chính xác bản chất marginal likelihood / model evidence như một hàm likelihood trên không gian các mô hình khi đã tích phân triệt tiêu tham số w.
> - Nắm rõ cơ chế phạt của số hạng thứ hai (complexity penalty / Occam factor) khi tỉ lệ Δw_posterior / Δw_prior < 1 dẫn đến giá trị âm.
> - Hiểu đúng sự đánh đổi (trade-off) giữa độ khớp dữ liệu (term 1) và độ phức tạp tỉ lệ tuyến tính với số lượng tham số M (term 2).
>
> **💡 Deeper notes**
> - Xấp xỉ (3.71) và (3.72) dựa trên giả định rất đơn giản hóa (prior phân phối đều trên bề rộng Δw_prior, posterior khu trú trong bề rộng Δw_posterior, và các chiều tham số độc lập nhau). Ở phần sau của giáo trình, xấp xỉ Laplace dựa trên phân phối Gaussian quanh mode MAP sẽ cung cấp công thức tổng quát và chặt chẽ hơn (thông qua định thức của ma trận Hessian).

**🔗 See also:** [Framework — model evidence, priors, and Bayes factor](#node-5ef8t75) · [Model evidence — likelihood formulation and notation](./441_model_comparison_and_bic.md#node-vwb8lk4)

<br>

<a id="node-l55vqkg"></a>

###### Occam's razor — evidence distribution over datasets
<sub>Lưỡi dao Occam — phân phối bằng chứng trên không gian tập dữ liệu</sub>

<p align="center"><kbd><img src="assets/our06oh0z0k.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vmjslnmxaq8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/cm5kiyfnnvc.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đoạn này, ta có thể có thể insight về việc so sánh các model khác nhau theo trường phái Bayesian như sau:
>
>
>
> Đại ý là vầy, trong cái hình 3.13, trục ngang biểu diễn các điểm dữ liệu (điểm ở đây là cả 1 bộ data có gía trị cụ thể nào đó, nhưng ta coi như 1 điểm trong không gian dữ liệu, chứ ko phải là 1 data point theo nghĩa (x1, t1) (x2, t2)). Hình dung thế này: tòan bộ trục ngang thể hiện toàn bộ giá trị của dataset tồn tại trong vũ trụ. Và ta đang quan tâm xác suất của bộ giá trị data cụ thể là 𝒟0 dưới các giả định model ℳi khác nhau, ý là nếu phân phối thật là ℳi, i=1,2,3 thì xác suất sinh ra data có giá trị là 𝒟0 là bao nhiêu.
>
>
>
> Thế thì xét ba model ℳ1,2,3 có độ phức tạp từ nhỏ đến lớn. Và ta hiểu quy trình sinh data từ các model này như sau: Ví dụ, dùng model ℳ1, thì trước tiên cần nhớ, model ở đây, như gs đã nhấn mạnh, phải hiểu là một giả định về population distribution đứng đằng sau chi phối sự xuất hiện của data. (xem lại link "Bayesian Model Comparison", trong trang trước gs nói : "Here a model refers to a probability distribution over the observed data D". Tương tự như ta có 1 chuỗi số, không biết nó sinh ra từ distribution nào, và ta giả định là ℳ1 rằng distribution của nó là normal, ℳ2 - distribution của nó là exponential).
>
>
>
> Vậy thì, dưới giả định là population distribution là ℳ1, và tham số của nó, ta sampling từ prior distribution f(w|ℳ1), rồi lắp w vào ℳ1, và tiến hành sampling ra data bằng phân phối (ℳ1, w) này.
>
>
>
> Khi đó, lập luận sẽ là: Nếu như model ℳ1 đơn giản, thì data sampling từ f(𝒟|**ℳ**1,w) sẽ đều ra giống giống nhau. Và do đó, data quan sát được khi sampling từ ℳ1 sẽ chỉ cover một phần nhỏ trong không gian vũ trụ toàn bộ các giá trị khả dĩ của data. Điều này thể hiện bởi đồ thị của ℳ1 khi mà bề rộng của nó chỉ chiếm phần nhỏ nhất trong trục 𝒟, và đáng chú ý, 𝒟0 không chứa trong đó, ý nói, với model ℳ1 thì khó mà, hiếm có thể quan sát được data có giá trị 𝒟0.
>
>
>
> Ở chiều ngược lại, với model ℳ3 phức tạp, thì data sampling từ mô hình xác suất ℳ3, (với tham số cũng sampling từ prior distribution f(w|ℳ3) sẽ có thể rất đa dạng, và do đó, ℳ3 có thể cover một vùng rất rộng các giá trị của 𝒟, và dư sức chứa 𝒟0, mang ý nghĩa là nếu quan sát được 𝒟0 thì khả năng, độ hợp lí của ℳ3 là có, là cao, hơn hẳn, độ hợp lí của ℳ1.
>
>
>
> Tuy nhiên, vì ℳ3 phức tạp, cover rộng, nên xác suất mà nó dành cho giá trị khả dĩ 𝒟0 là không cao.
>
>
>
> Từ đó ta mới xét ℳ2, có độ phức tạp vừa vừa, khiến cho quy trình sinh data của nó, có thể sinh ra data đa dạng hơn của ℳ1 nhưng không bằng ℳ3. Nhưng cũng vì vậy, cho trước giá trị quan sát 𝒟0, thì xác suất của f(𝒟0|**ℳ**2) lại cao nhất. Cái đường chấm chấm màu đỏ chính là thể hiện: nó cao hơn của màu xanh (ℳ3) và của ℳ1 (thằng này không cover nổi 𝒟0, nên f(𝒟0|ℳ1) coi như = 0)
>
>
>
> Và như vậy, dưới mô hình này, thì mô hình có độ phức tạp vừa vừa (intermediate complexity\_ lại là cái được favor (ưu tiên). Và nói tóm lại là: mô hình đơn giản quá thì ko thể sinh ra dữ [liệu 𝒟0. Mà mô hình phức tạp quá thì phổ data nó có thể sinh ra lại quá rộng, khiến xác suất tại một điểm cũng nhỏ. Chỉ có cái vừa vừa lại là vừa có thể sinh ra 𝒟0 và có xác suất cao nhất.](http://xn--liu-5kz.Ma)
>
>
>
> Mình có thể dùng ví von sau: Có 3 anh họa sĩ, và muốn truy tìm bức tranh đẹp đang có là ai vẽ.
>
>
>
> Anh họa sĩ ℳ1 non qúa thì chỉ vẽ những bức bình thường, nên xác suất anh ta vẽ ra bức này sẽ rất thấp, hoặc bằng 0.
>
>
>
> Anh họa sĩ tài hoa ℳ3 do quá giỏi nên range các bức tranh của anh ta rất đa dạng, khiến xác suất bức này do anh ta vẽ cũng có nhưng không cao
>
>
>
> Chỉ có anh thứ hai ℳ2, trình độ khá, nên khả năng anh ta vẽ cái này là cao nhất.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải rất trực quan bản chất của Bayesian model comparison và nguyên lý Occam's razor qua Hình 3.13. Bạn hiểu đúng việc mỗi điểm trên trục hoành là một tập dữ liệu hoàn chỉnh và cơ chế sinh dữ liệu theo quan điểm Bayes.
>
> **🟡 Minor issues**
>
> **1.** *"Mà mô hình phức tạp quá thì phổ data nó có thể sinh ra lại quá rộng, khiến xác suất tại một điểm cũng nhỏ."*
>
> Nên nhấn mạnh rõ điều kiện cốt lõi trong sách: các phân phối p(D|Mi) bắt buộc phải được chuẩn hóa (tổng tích phân diện tích dưới đường cong luôn bằng 1). Chính ràng buộc diện tích bằng 1 này mới buộc phân phối càng trải rộng theo chiều ngang thì chiều cao (mật độ xác suất) tại từng điểm cụ thể càng phải thấp xuống.
>
>
> **✓ Strengths**
> - Phân biệt chính xác trục hoành là không gian chứa toàn bộ các tập dữ liệu khả dĩ (dataset) chứ không phải từng điểm dữ liệu đơn lẻ (x, t).
> - Mô tả đúng và trực quan quy trình sinh dữ liệu của Bayesian: lấy mẫu tham số w từ prior trước rồi mới lấy mẫu D từ likelihood.
> - Ẩn dụ về ba họa sĩ rất sáng tạo, thể hiện sự thấu hiểu trực giác đằng sau việc phạt mô hình quá phức tạp (Occam's razor tự nhiên trong Bayesian).
>
> **💡 Deeper notes**
> - Cần lưu ý thêm rằng giả định các đường cong dạng hộp phẳng (như trong hình vẽ minh họa 3.13) chỉ là sơ đồ khái niệm trực quan; trong thực tế, phân phối biên p(D|M) thường có dạng phức tạp với các đỉnh tập trung ở các vùng dữ liệu mà mô hình có prior mass lớn.

**🔗 See also:** [Framework — definition of models and comparison goals](#node-mg5ehv8) · [Model evidence — likelihood formulation and notation](./441_model_comparison_and_bic.md#node-vwb8lk4)

<br>

<a id="node-7rkr8xy"></a>

###### KL divergence — expectation of log Bayes factor favoring true model
<sub>Khoảng cách KL — kỳ vọng log thừa số Bayes ưu tiên mô hình thực</sub>

<p align="center"><kbd><img src="assets/7vb67j3w6bn.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là một ý rất hay, đó là nói rằng, trong khuôn khổ của việc tiếp cận bài toán model selection / comparison theo trường phái Bayes, thì ta có một giả định ngầm rằng: trong tập các model (có độ phức tạp khác nhau) mà ta đang muốn so sánh để tìm ra cái tốt nhất, thì đã có sẵn trong đó cái đúng nhất, cái model thật sự đứng sau chi phối data.
>
>
>
> Thế thì giả sử ta đang so đó ℳ1 và ℳ2 trong đó ℳ1 chính là cái hàng thật (distribution thật, của vũ trụ, giúp từ đó mà 𝒟 được sinh ra).
>
>
>
> Vậy thì ta nhắc lại khái niệm Bayes factor, đơn giản chỉ là tỉ số của hai model evidence: Bayes factor của ℳ1 so với ℳ2 = f(𝒟|ℳ1) / f(𝒟|ℳ2). 
>
>
>
> và Bayes factor của ℳ2 so với ℳ1 = f(𝒟|ℳ2) / f(𝒟|ℳ1)
>
>
>
> Và ta giả sử là Bayes factor của ℳ2 đang cao hơn, có nghĩa là cái model sai đang có điểm số cao hơn. Và nếu lấy ln \[f(𝒟|ℳ1) / f(𝒟|ℳ2)\], thì do tỉ số này &lt; 1, nên ln của cái này âm.
>
>
>
> Nhưng nếu tính trung bình ln \[f(𝒟|ℳ1) / f(𝒟|ℳ2)\] trên mọi dataset:
>
>
>
> Tức là giống như ta xem như có random variable h(𝒟) = ln \[f(𝒟|ℳ1) / f(𝒟|ℳ2)\], thì theo LOTUS ta có:
>
>
>
> E{ln\[f(𝒟|ℳ1) / f(𝒟|ℳ2)\]} = ∫h(𝒟) f(𝒟|ℳ1) d𝒟
>
>
>
> = ∫ ln\[f(𝒟|ℳ1) / f(𝒟|ℳ2)\] f(𝒟|ℳ1) d𝒟
>
>
>
> Và cái này lại chính là khái niệm KL divergenve mà ta đã học ở chap 2. Và đại ý là cái này nó có tính chất không âm, và chỉ bằng 0 khi f(𝒟|ℳ1) trùng khít với f(𝒟|ℳ2)
>
>
>
> Vậy E{ln \[f(𝒟|ℳ1) / f(𝒟|ℳ2)\]} ≥ 0
>
>
>
> ⇔ E{ln f(𝒟|ℳ1)} - E{ln f(𝒟|ℳ2)} ≥ 0
>
>
>
> ⇔ E{ln f(𝒟|ℳ1)} ≥ E{ln f(𝒟|ℳ2)}
>
>
>
> Như vậy với một dataset 𝒟 cụ thể thì model evidence có thể ℳ1 đang kém so với model evidence của ℳ2
>
>
>
> Nhưng nếu tính trung bình trên mọi dataset thì model evidence của model thật sự chi phối data (ℳ1) sẽ luôn lớn hơn. Do đó, mới nói Bayes factor tính trên trung bình mọi data sẽ luôn ưu tiên cái model đúng.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải rất chuẩn xác bản chất của công thức (3.73) qua phân phối Kullback-Leibler (KL divergence) và định lý LOTUS. Bạn hiểu đúng việc lấy kỳ vọng theo phân phối dữ liệu thật để chứng minh mô hình đúng sẽ được ưu tiên hơn trên trung bình.
>
> **🟡 Minor issues**
>
> **1.** *"Nhưng nếu tính trung bình trên mọi dataset thì model evidence của model thật sự chi phối data (ℳ1) sẽ luôn lớn hơn."*
>
> Nói thật chặt chẽ thì giá trị kỳ vọng của log-evidence (hoặc kỳ vọng của log Bayes factor) sẽ lớn hơn, chứ không phải trung bình trực tiếp của bản thân model evidence (không có ln). Dù vậy các biến đổi toán học bên trên của bạn đều ghi rõ ln nên không ảnh hưởng đến bản chất.
>
>
> **✓ Strengths**
> - Hiểu rất rõ và diễn giải rành mạch giả định cốt lõi: phân phối thật nằm trong tập các mô hình xem xét và ta coi M1 là phân phối thật.
> - Nhận diện chính xác tích phân kỳ vọng dạng E[ln(p1/p2)] chính là KL divergence và áp dụng đúng tính chất không âm của KL divergence.
>
> **💡 Deeper notes**
> - Trong sách, Bishop viết 'expected Bayes factor' nhưng công thức (3.73) thực chất là 'expected log Bayes factor'. Ghi chú của bạn đã nhận diện và xử lý trực tiếp trên ln, điều này hoàn toàn chuẩn xác về mặt toán học.

**🔗 See also:** [Framework — model evidence, priors, and Bayes factor](#node-5ef8t75) · [Relative entropy — proof: non-negativity of KL divergence](./16_information_theory.md#node-hh2wohi)

<br>

<a id="node-w40fj3i"></a>

###### Limitations — sensitivity to prior distributions
<sub>Hạn chế — độ nhạy cảm với phân phối tiên nghiệm</sub>

<p align="center"><kbd><img src="assets/xub7au8bux.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, cái đoạn cuối cùng đại ý giáo sư nói thế này, là mình đã thấy cái cách tiếp cận Bayesian nó giúp mình tránh cái vấn đề overfitting rồi, và nó cũng giúp mình có thể so sánh các cái mô hình khác nhau, những cái model khác nhau chỉ cần dựa trên cái bộ dữ liệu huấn luyện thôi, chứ không cần phải có cái gọi là validation set, hay là dùng cái kỹ thuật cross-validation giống như cái cách tiếp cận cổ điển nữa. Tuy nhiên là ông nói rằng dù là cái cách tiếp cận theo Bayesian thì mình vẫn phải đặt ra một số cái giả định nào đó về mô hình, và nếu giả định này sai thì mình sẽ vẫn dẫn đến kết quả sai. Cụ thể là nó rất là bị nhạy cảm với cái phân phối tiên nghiệm (prior) của tham số.
>
>
>
> Mình nên hiểu thế này: cái model evidence như đã nói ở những cái note trước đó, nó mang ý nghĩa giống như là độ hợp lý của một cái mô hình xác suất, tức là của một cái model đó ℳi, khi mà cái dữ liệu quan sát được là 𝒟. Tuy nhiên là mình cũng đã hiểu rằng, nói về ℳi thì còn phải nói về giá trị tham số của nó w. Do đó, ở đây, ta sẽ lấy trung bình trên mọi cái giá trị khả dĩ của tham số w của cái mô hình đó.
>
>
>
> f(𝒟|ℳi) = ∫f(𝒟|ℳi, 𝐰) f(𝐰|ℳi) d𝐰
>
>
>
> Như vậy  thì **đương nhiên là nó sẽ phụ thuộc vào cái phân phối tiên nghiệm** f(𝐰|ℳ) và cái giả định này nó sẽ ảnh hưởng đến cái model evidence, nếu chọn một phân phối tiên nghiệm không hợp lệ về toán học (gọi là improper), ví dụ, ta muốn thể hiện sự không biết gì về giá trị của w, và dùng constant để thể hiện chuyện này, thì đây sẽ improper (vì nó không thỏa các tiên đề xác suất, tích phân không bằng 1), khi đó, cái model evident cũng sẽ không được định nghĩa đúng về toán học.
>
>
>
> (Điều này cũng được giải thích khi ta thấy model evidence xuất hiện trong: 
>
>
>
> f(𝐰|ℳi, 𝒟) = f(𝒟|ℳi,𝐰)f(𝐰|ℳi)/ f(𝒟|ℳi))
>
>
>
> để thấy f(𝒟|ℳi) chính là đóng vai normalizing constant. Vậy nếu f(w|ℳi) không valid (là một pdf, hay improper) thì normalizing constant sẽ cũng không đúng.
>
>
>
> Thế thì gs lại nói, nếu ta lại làm theo cách, ví dụ chọn một prior proper, như normal(μ, σ²) rồi cho cái σ² lớn vô hạn để cũng có được cái prior mang tính unbias như hằng số nói trên, khi đó đương nhiên xác suất tiên nghiệm lại sẽ → 0 (xác suất dàn trải ra vô hạn nhưng vì là proper, nên tổng phải bằng 1, nên f(w|ℳi) sẽ → 0). Khi đó, bỏ vào tích phân f(𝒟|ℳi) = ∫f(𝒟|ℳi, 𝐰) f(𝐰|ℳi) d𝐰, sẽ khiến ta có f(𝒟|ℳi) → ∫f(𝒟|ℳi, 𝐰) × 0 d𝐰 = 0, tức model evidence cũng thành ra zero.
>
>
>
> Và chốt hạ, trong thực tế, gs nói, ta nên khôn hồn mà giữ lại một bộ data độc lập để test performance cuối cùng.
>
>
>
> Thì cái này mình nên nhớ nó không phải là validation set. Đây là test set, và mình liên hệ đến cái điều mà mình đã học ở trong cái lớp machine learning của ông Andrew Ng thì cũng nói, hoặc là trong CS221 cũng nói là mình sẽ có cái bộ test set, cái bộ training set, cái bộ validation set. Thì luôn luôn cái bộ test set là cái bộ giữ lại cuối cùng, không đụng tới trong toàn bộ quá trình, chỉ dùng để kiểm tra cái chất lượng của mô hình lần cuối thôi, chứ không được dùng để fine-tune hay là lựa chọn cái gì hết. Thì cái ý này nó cũng đồng cái ý với trong sách ở đoạn này ông Bishop nói đây. Có nghĩa là ở đây nó không phải là bộ validation set, đây là cái bộ test set dùng để test cái performance lần cuối, chứ còn đã theo cái Bayesian framework là mình không có cần validation set nữa.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú cực kỳ chính xác và sâu sắc, thể hiện sự hiểu biết vững chắc về toán học đằng sau 'model evidence' và phân biệt rõ ràng giữa validation set và test set. Phân tích chi tiết về giới hạn của phân phối Gaussian khi phương sai tiến ra vô hạn là một điểm cộng lớn.

<br>


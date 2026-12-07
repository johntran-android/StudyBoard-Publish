# 8.2 Method Of Finding Tests

📊 **Progress:** `21` Notes | `26` Screenshots | `7` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**21 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Definition 8.2.1 — Likelihood ratio test** · Định nghĩa 8.2.1 — Kiểm định tỉ số hợp lý |
| 1 | [Definition 8.2.1 — motivation](#node-sec6vtb)<br><sub>Định nghĩa 8.2.1 — động lực</sub> |
| 2 | [Definition 8.2.1 — definition](#node-b3cjkf1)<br><sub>Định nghĩa 8.2.1 — định nghĩa</sub> |
| 3 | [Definition 8.2.1 — intuition](#node-eg90igs)<br><sub>Định nghĩa 8.2.1 — ý nghĩa</sub> |
| | **Example 8.2.2 — Normal LRT** · Ví dụ 8.2.2 — LRT phân phối chuẩn |
| 4 | [Example 8.2.2 — setup](#node-kbapjux)<br><sub>Ví dụ 8.2.2 — thiết lập</sub> |
| 5 | [Example 8.2.2 — test statistic and rejection region](#node-326k3hu)<br><sub>Ví dụ 8.2.2 — thống kê kiểm định và miền bác bỏ</sub> |
| | **Example 8.2.3 — Exponential LRT** · Ví dụ 8.2.3 — LRT phân phối mũ |
| 6 | [Example 8.2.3 — likelihood function](#node-nl8sk1y)<br><sub>Ví dụ 8.2.3 — hàm hợp lý</sub> |
| 7 | [Example 8.2.3 — LRT statistic](#node-hdo1xts)<br><sub>Ví dụ 8.2.3 — thống kê LRT</sub> |
| 8 | [Example 8.2.3 — rejection region](#node-efq5sem)<br><sub>Ví dụ 8.2.3 — miền bác bỏ</sub> |
| | **Theorem 8.2.4 — LRT and sufficiency** · Định lý 8.2.4 — LRT và tính đủ |
| 9 | [Theorem 8.2.4 — motivation](#node-decrd99)<br><sub>Định lý 8.2.4 — động lực</sub> |
| 10 | [Theorem 8.2.4 — statement](#node-gfm4olm)<br><sub>Định lý 8.2.4 — phát biểu</sub> |
| 11 | [Theorem 8.2.4 — role of sufficient statistics](#node-8hiqyvn)<br><sub>Định lý 8.2.4 — vai trò của thống kê đủ</sub> |
| | **Example 8.2.6 — Normal LRT with nuisance parameter** · Ví dụ 8.2.6 — LRT phân phối chuẩn có tham số gây nhiễu |
| 12 | [Example 8.2.6 — derivation with nuisance parameter](#node-elajwsz)<br><sub>Ví dụ 8.2.6 — biến đổi với tham số gây nhiễu</sub> |
| | **Bayesian tests** · Kiểm định Bayes |
| 13 | [Bayesian tests — motivation and posterior distribution](#node-zi3rdod)<br><sub>Kiểm định Bayes — động lực và phân phối hậu phương</sub> |
| 14 | [Bayesian tests — comparison with classical testing](#node-y2elxyy)<br><sub>Kiểm định Bayes — so sánh với kiểm định cổ điển</sub> |
| 15 | [Bayesian tests — decision rule](#node-40sn9pl)<br><sub>Kiểm định Bayes — quy tắc quyết định</sub> |
| | **Example 8.2.7 — Normal Bayesian test** · Ví dụ 8.2.7 — Kiểm định Bayes phân phối chuẩn |
| 16 | [Example 8.2.7 — derivation of decision rule](#node-zk8yeue)<br><sub>Ví dụ 8.2.7 — biến đổi quy tắc quyết định</sub> |
| | **Union-intersection tests** · Kiểm định hợp-giao |
| 17 | [Union-intersection tests — motivation](#node-hyypk0c)<br><sub>Kiểm định hợp-giao — động lực</sub> |
| | **Example 8.2.8 — Two-sided normal test** · Ví dụ 8.2.8 — Kiểm định hai phía phân phối chuẩn |
| 18 | [Example 8.2.8 — one-sided component test](#node-ouhenhy)<br><sub>Ví dụ 8.2.8 — kiểm định thành phần một phía</sub> |
| 19 | [Example 8.2.8 — combining tests and LRT equivalence](#node-qo5rly2)<br><sub>Ví dụ 8.2.8 — kết hợp kiểm định và tương đương LRT</sub> |
| | **Intersection-union tests** · Kiểm định giao-hợp |
| 20 | [Intersection-union tests — definition and rejection region](#node-3ebhe5o)<br><sub>Kiểm định giao-hợp — định nghĩa và miền bác bỏ</sub> |
| | **Example 8.2.9 — Acceptance sampling** · Ví dụ 8.2.9 — Lấy mẫu nghiệm thu |
| 21 | [Example 8.2.9 — problem statement](#node-x3ah7f9)<br><sub>Ví dụ 8.2.9 — phát biểu bài toán</sub> |

---

<a id="node-ddu990f"></a>

<br>

<a id="node-sec6vtb"></a>

## Definition 8.2.1 — motivation
<sub>Định nghĩa 8.2.1 — động lực</sub>

<p align="center"><kbd><img src="assets/jsmvbsh25b.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/yjpf9ijeiib.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này ta sẽ thảo luận 4 phương pháp để tìm / xây dựng test procedure.
> Và chúng sẽ hữu ích trong nhiều hoàn cảnh khác nhau. Đầu tiên là một
> method luôn có thể ứng dụng được, và trong một số tình huống thì nó là tối
> ưu.
>
>
>
> Đó chính là Likelihood Ratio Test. Đại ý là cái này nó có liên quan đến
> maximum likelihood estimator. và cũng giống như mle, nó rất được áp dụng
> rộng rãi.
>
>
>
> Dừng lại chút để nhớ lại về MLE:
>
>
>
> Còn nhớ, maximum likelihood estimator là cách xây dựng estimator thứ hai
> trong sách này, sau method of moment, và Bayes estimator. Thế thì, đầu tiên
> ta phải nói về cái gọi là likelihood function.Còn nhớ, nó là hàm của θ, được
> định nghĩa bởi / có giá trị tính bởi joint pdf của random sample tại observed
> value 𝐱 của 𝐗: L(θ|𝐱) = f(𝐱|θ)= nhờ iid = Πi=1:n f(xi|θ). Và ý
> nghĩa của nó là: với giá trị quan sát thấy 𝐗 = 𝐱. Thì L(θ|𝐱) sẽ cho
> biết độ hợp lí của giá trị θ (input)
>
>
>
> Thế thì, nếu ta giải bài toán tối ưu sau:
>
>
>
> maximize over θ {L(θ|𝐗)}, ta sẽ được một function không còn phụ thuộc θ
> nữa, mà chỉ còn phụ thuộc 𝐗: Tức là,
>
>
>
> mle(𝐗) = argmax_θ L(θ|𝐗), đó chính là định nghĩa của mle.
>
>
>
> Chú ý, estimator, theo định nghĩa chính thức, là any function of random
> sample, thì mle(𝐗) define ở trên cũng thỏa định nghĩa này.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc ý chính của phần mở đầu và liên hệ chính xác kiến thức về Likelihood function cùng MLE từ chương trước. Có một điểm nhỏ cần lưu ý là phương pháp này 'hầu như luôn' (almost always) áp dụng được chứ không phải tuyệt đối mọi trường hợp.
>
> **🟡 Minor issues**
>
> **1.** *"Đầu tiên là một method luôn có thể ứng dụng được"*
>
> Nguyên văn trong tài liệu là 'almost always applicable' (hầu như luôn áp dụng được), việc bỏ chữ 'almost' làm mất đi sắc thái rằng vẫn có những ngoại lệ hiếm hoi không thể áp dụng.
>
>
> **✓ Strengths**
> - Hiểu và tóm tắt chính xác mục đích tổng quan của mục 8.2 và 8.2.1.
> - Khái quát lại bản chất của hàm hợp lý (likelihood function) và cực đại hóa hợp lý (MLE) rất rõ ràng và chuẩn xác về mặt trực giác toán học.
>
> **💡 Deeper notes**
> - Về mặt chặt chẽ, điểm cực đại argmax_θ L(θ|X) không phải lúc nào cũng tồn tại duy nhất trên không gian tham số, dù khi tồn tại duy nhất thì nó tạo thành một estimator chuẩn tắc.

<br>

<a id="node-b3cjkf1"></a>

### Definition 8.2.1 — definition
<sub>Định nghĩa 8.2.1 — định nghĩa</sub>

<p align="center"><kbd><img src="assets/44298woaltr.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ có định nghĩa của một LIKELIHOOD RATIO TEST như sau:
>
>
>
> Thì đầu tiên, cần biết định nghĩa của LIKELIHOOD RATIO TEST
> STATISTIC Đó là, statistic được define như vầy:
>
>
>
> λ(𝐱) = sup_Θ0 L(θ, 𝐱) / sup_Θ L(θ, 𝐱)
>
>
>
> Dừng lại xíu. Nhờ học qua EE364A Convex Optimization mà mình đã biết
> suplemum: Tử số và mẫu số cơ bản là ta giải hai bài toán tối ưu. Tử số,  là
> tìm trong subset Θ0 của parameter space Θ, để maximize likelihood
> L(θ|𝐱) và mẫu số thì tìm trong parameter space Θ để maximize
> likelihood L(θ|𝐱)
>
>
>
> Chú ý, dù phức tạp, thì sup_Θ0 L(θ, 𝐱) / sup_Θ L(θ, 𝐱) vẫn chỉ là một
> function của 𝐱, chỉ phụ thuộc 𝐱, đúng định nghĩa của statistic, là
> function của random sample 𝐗. (tức là, cái trên là nói về function, còn
> muốn ghi kiểu này cũng  được:
>
>
>
> λ(𝐗) = sup_Θ0 L(θ, 𝐗) / sup_Θ L(θ, 𝐗)
>
>
>
> Thế thì, khi đó ta có định nghĩa của LIKELIHOOD RATION TEST:
>
>
>
> là **BẤT KÌ PHƯƠNG THỨC TEST NÀO MÀ CÓ REJECTION REGION
> CÓ  DẠNG** {𝐱: λ(𝐱) < c} với c là số dương nào đó trong [0,1].
>
>
>
> Nhắc lại chút, ở phần giới thiệu mình đã biết định nghĩa của một test
> (hypothesis) testing procedure: Đơn giản nó chỉ là một cái rule, một "
> binary" function, nhận input là giá trị của random sample 𝐱 và spit out
> một trong 2 gía trị H0 hoặc H1. Thì  ở đây ta thấy theo định nghĩa này, thì
> LRT là cái function mà cách thức hoạt động sẽ dựa vào việc **SO SÁNH
> LIKELIHOOD RATIO TEST STATISTIC VỚI MỘT NGƯỠNG c NÀO ĐÓ
> TRONG [0,1]**, để rồi nếu λ(𝐱) ≤ c → reject H0 và ngược lại.

**🔗 See also:** [Theorem 8.3.21 — rejection region of UIT based on LRTs](./83_methods_of_evaluating_test.md#node-oaiy187)

<br>

<a id="node-eg90igs"></a>

#### Definition 8.2.1 — intuition
<sub>Định nghĩa 8.2.1 — ý nghĩa</sub>

<p align="center"><kbd><img src="assets/88z1hb2741d.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/csp91jxldre.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì ta có thể hiểu đại khái cái "lí lẽ" của phương thức test này như
> sau:
>
>
>
> Nói ngắn gọn trước: ta sẽ đo độ uy tín của H0. Nếu nó uy tín thấp thì
> reject H0,  nó uy tín cao thì accept / fail to reject H0 , thế thôi.
>
>
>
> Và ta đo / định nghĩa độ uy tín của nó của nó như vầy: Trước tiên, với
> giá trị quan sát thấy, thì thằng θ hợp lí nhất là gì (ta sẽ tìm trong toàn
> bộ không gian parameter, dễ thấy, đây chính là mle) và độ hợp lí nhất
> đó là bao nhiêu (Đây chính là mẫu số)
>
>
>
> Rồi, nhớ lại, H0 là gì, H0 là một trong hai giả thuyết, và nó nói rằng /
> nhận định  rằng: "θ NẰM TRONG KHÔNG GIAN CON Θ0". Vậy thì dựa
> trên việc thấy 𝐱, ta tìm trong Θ0 xem độ hợp lí cao nhất được bao
> nhiêu (chính là tử số).
>
>
>
> Thế thì nếu tỉ số này cao (thể hiện qua > c, c bằng nhiêu thì 8.3 sẽ bàn)
> thì có nghĩa dễ hiểu là H0 nó nói khá đúng, lời của nó đáng tin cậy →
> chấp nhận nó.
>
>
>
> Ngược lại, nếu tỉ số này thấp, thì đồng nghĩa là, nó nói sai, vì nếu nó
> nói θ thật sự nằm trong Θ0 thì tại sao tìm cái θ khiến tăng tối đa độ hợp
> lí lại không cao nổi. Như vậy ta sẽ reject H0. Đơn giản vậy thôi.
>
>
>
> Như vậy, nhớ lại định nghĩa của H0: θ ∈ Θ0: Tức là nó tuyên bố: θ thật
> sự của population nằm trong Θ0.
>
>
>
> Thì cái likelihood ratio test, thật ra đang mượn maximum likelihood
> estimator của θ để làm công cụ. Để rồi lí luận nôm na là: "**ê, H0, mày
> nói θ thật sự nằm trong trong đội Θ0 của mày" nhưng mà dựa trên
> X=x, thì cái độ hợp lí lớn nhất của θ trong đội mày lại yếu xìu không
> khớp được cái độ hợp lí có được mà tao tìm trong toàn không gian,
> vậy là mày ko uy tín lắm → reject**"
>
>
>
> Rồi, đoạn sau thì dễ hiểu thôi. Vì vừa nói ở trên, cái mẫu số, khi ta tìm
> θ trong toàn parameter space để maximize L(θ|𝐱) thì đó chính là mle,
> tức là mẫu số chính là giá trị của hàm likelihood tại mle θ^. 
>
>
>
> Còn tử số, thì cũng có thể coi là ta có mle nhưng không gian tìm kiếm
> chỉ trong Θ0. Nên kí hiệu là θ^_0, để rồi tử số là likelihood function evaluate
> tại θ^_0.
>
>
>
> Khi đó ta sẽ thấy λ(𝐱), LRT có liên quan đến MLE là vậy

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm bắt rất chính xác và trực quan bản chất của kiểm định tỷ số hợp lý (LRT) thông qua sự so sánh giữa hợp lý cực đại có điều kiện (tử số) và toàn cục (mẫu số). Lập luận logic rõ ràng, bám sát sách tham khảo.
>
> **✓ Strengths**
> - Giải thích trực quan và chính xác vai trò của tử số (restricted MLE trên không gian con Θ0) và mẫu số (unrestricted MLE trên toàn không gian Θ).
> - Hiểu đúng quy tắc bác bỏ của LRT: tỷ số nhỏ nghĩa là H0 kém khả tín so với giả thuyết đối, dẫn đến bác bỏ H0.
>
> **💡 Deeper notes**
> - Vì Θ0 là tập con của toàn bộ không gian tham số Θ, nên giá trị cực đại trên Θ0 không bao giờ vượt quá giá trị cực đại trên toàn không gian Θ; do đó giá trị thống kê λ(x) luôn nằm trong đoạn [0, 1] và hằng số c cũng thỏa mãn 0 <= c <= 1.
> - Trong thống kê hiện đại, khi λ(x) lớn, người ta thường dùng thuật ngữ 'chưa đủ cơ sở bác bỏ H0' (fail to reject H0) thay vì 'chấp nhận H0 là đúng' (accept H0), dù trong ngữ cảnh đoạn trích sách gốc có dùng lối diễn đạt này.

<br>

<a id="node-kbapjux"></a>

##### Example 8.2.2 — setup
<sub>Ví dụ 8.2.2 — thiết lập</sub>

<p align="center"><kbd><img src="assets/tit771g2yde.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, cho X1,...Xn là random sample từ n(θ,1). Và ta đặt hai giả
> thuyết H0: θ = θ0 và H1: θ ≠ θ0. θ0 là fixed number.
>
>
>
> Ôn lại một chút những gì đã học hôm qua: Đầu tiên, hypothesis testing là gì,
> đó là một phương pháp suy luận về parameter khác, bên cạnh point
> estimation đã học ở chapter 7. Nói vậy để thấy, mục tiêu của nó, cũng là để
> ta có thể suy diễn, suy luận về population parameter dựa trên giá trị quan sát
> được của random sample.
>
>
>
> Cách thức của nó, đó là ta sẽ đặt ra hai giả thuyết (hypothesis) kí hiệu H0 và
> H1. Trong đó H0: θ ∈ Θ0, mang tính ý nghĩa giải thuyết này nhận định rằng
> (statement) θ nằm trong subset Θ0 của parameter space Θ.Còn H1: θ ∈ Θ1,
> nhận định rằng θ nằm trong phần bù Θ1.
>
>
>
> Thế thì, mục tiêu của ta là tìm cách dựa vào observed value 𝐱, để bác bỏ
> (reject) H0 hoặc (không thể reject H0 (cái này thằng Gemini nó góp ý mình).
>
>
>
> (trong đó reject H0, tạm coi như là accept H1).
>
>
>
> Vậy để làm điều này, ta sẽ xây dựng một quy trình kiểm tra giả thuyết
> (hypothesis testing procedure), mà theo định nghĩa, nó chỉ giống như một
> binary function, nhận đầu vào là 𝐱, và đầu ra là một trong hai giá trị để đại
> diện cho H0 hoặc H1.
>
>
>
> Thế thì, có mấy cách tiếp cận cho hypothesis testing, thì đầu tiên, phổ biến
> nhất, và trong nhiều hoàn cảnh là tối ưu, chính là likelihood ratio test.
>
>
>
> Ý tưởng của nó là: Giả sử ta quan sát được giá trị của sample 𝐗 = 𝐱.
> Thì, likelihood function tại mle sẽ cho ta độ hợp lí lớn nhất có thể khi tìm kiếm
> trong toàn bộ param space. Thế thì, nếu như độ hợp lí lớn nhất có thể khi tìm
> kiếm trong subspace Θ0 mà chỉ bằng một phần rất nhỏ của độ hợp lí lớn
> nhất. Thì điều đó cho thấy H0 không đủ uy tín, ta sẽ reject H0. (và ngược lại)
> Và những phần sau ta sẽ học cách quyết định ngưỡng thế nào là nhỏ.
>
>
>
> Thì với ý tưởng như vậy, ta sẽ có likelihood ratio test (LRT):
>
>
>
> λ(𝐱) ≤ c → reject H0
>
>
>
> với λ(𝐱) = sup_Θ0 L(θ, 𝐱) / sup_Θ L(θ, 𝐱), gọi là **likehood ratio test statistic**
>
>
>
> = L(θ^_0 | 𝐱) / L(θ^ | x) với θ^ và θ^_0 là mle thật và mle khi coi parameter
> space là Θ0.
>
>
>
> ====
>
>
>
> Như vậy, quay lại đây:
>
>
>
> như tử số trong công thức λ(𝐱) sẽ là sup_{θ0} L(θ|𝐱), dĩ nhiên nó =
> L(θ0|𝐱) vì search trong không gian Θ0 là một singleton, tập chỉ có mỗi θ0.
>
>
>
> Còn mẫu số, là LIKELIHOOD TẠI MLE (chú ý, không phải MLE, mà là
> likelihood function evaluate tại MLE) như đã nói, thế thì với normal(θ,1) trong
> ví dụ 7.2.5 ta đã biết θ^_mle(𝐗) chính là X̄ ⇨ mẫu số là L(θ^_mle|𝐱)
> = L(X̄|𝐱)

**🔗 See also:** [Example 8.3.6 — constructing a size α LRT](./83_methods_of_evaluating_test.md#node-8t9g9rt)

<br>

<a id="node-326k3hu"></a>

###### Example 8.2.2 — test statistic and rejection region
<sub>Ví dụ 8.2.2 — thống kê kiểm định và miền bác bỏ</sub>

<p align="center"><kbd><img src="assets/zw69ffa0vn.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp, ta sẽ khai triển ra:
>
>
>
> λ(𝐱) = L(θ0|𝐱) / L(X̄|𝐱)
>
>
>
> = f(𝐱|θ0) / f(𝐱|x̄)
>
>
>
> = Πi f(xi|θ0) / Πi f(xi|x̄)  (do iid, joint pdf = tích marginal pdf)
>
>
>
> = Πi (1/σ√2π) exp[-(xi-θ0)²/2σ²] / Πi (1/σ√2π) exp[-(xi-x̄)²/2σ²]
>
>
>
> σ = 1
>
>
>
> ..= Πi (1/√2π) exp[-(xi-θ0)²/2] / Πi (1/√2π) exp[-(xi-x̄)²/2]
>
>
>
> = (1/√2π)^n Πi  exp[-(xi-θ0)²/2] / (1/√2π)^n Πi exp[-(xi-x̄)²/2]
>
>
>
> = Πi exp[-(xi-θ0)²/2] / Πi exp[-(xi-x̄)²/2]
>
>
>
> = exp [-Σi(xi-θ0)²/2] / exp [-Σi(xi-x̄)²/2]
>
>
>
> = exp [-Σi(xi-θ0)²/2 + Σi(xi-x̄)²/2]
>
>
>
> = exp [-Σi(xi-θ0)² + Σi(xi-x̄)²]/2
>
>
>
> = exp [-Σi(xi-θ0+x̄-x̄)² + Σi(xi-x̄)²]/2
>
>
>
> = exp [-Σi(xi-x̄+x̄-θ0)² + Σi(xi-x̄)²]/2
>
>
>
> = exp [-Σi[(xi-x̄)²+2(xi-x̄)(x̄-θ0)+(x̄-θ0)²] + Σi(xi-x̄)²]/2
>
>
>
> = exp [-Σi(xi-x̄)²-Σi2(xi-x̄)(x̄-θ0)-Σi(x̄-θ0)²] + Σi(xi-x̄)²]/2
>
>
>
> = exp [-Σi2(xi-x̄)(x̄-θ0)-Σi(x̄-θ0)²]/2
>
>
>
> = exp [-2(x̄-θ0)Σi(xi-x̄)-Σi(x̄-θ0)²]/2
>
>
>
> = exp [-2(x̄-θ0)(nx̄-nx̄)-Σi(x̄-θ0)²]/2
>
>
>
> = exp [-2(x̄-θ0)(0)-Σi(x̄-θ0)²]/2
>
>
>
> = exp [-Σi(x̄-θ0)²]/2
>
>
>
> = exp [-n(x̄-θ0)²]/2
>
>
>
> Vậy λ(𝐱) = exp [-n(x̄-θ0)²/2]
>
>
>
> Đến đây, bài trước cũng đã biết về việc, đại khái là khi có hypothesis test rồi,
> tức là cái rule để xác định xem với observed value thì reject hay không reject
> H0. Thì từ đó kiểu như range của 𝐗 sẽ được chia làm hai subset:
>
>
>
> {𝐱 ∈ 𝐗: dựa vào 𝐱 thì test sẽ reject H0}, đây gọi là **rejection region**
>
>
>
> và {𝐱 ∈ 𝐗: dựa vào x thì test sẽ không thể reject H0}.
>
>
>
> Vậy ở đây, với likelihood ratio test, ta đã nói là sẽ reject H0 khi ratio nhỏ, so
> với ngưỡng c nào đó. Vậy nên rejection region là: {𝐱: λ(x) ≤ c}
>
>
>
> = {𝐱: exp [-n(x̄-θ0)²/2] ≤ c}
>
>
>
> = {𝐱: [-n(x̄-θ0)²/2] ≤ log(c)}
>
>
>
> = {𝐱: (x̄-θ0)² ≥ -2log(c)/n}
>
>
>
> = {𝐱: |x̄-θ0| ≥ √[-2log(c)/n]}
>
>
>
> Vậy từ đây mới có nhận định như vầy:
>
>
>
> Đại khái là ta nói c là ngưỡng để quyến định xem ratio có nhỏ quá không, để
> mà reject H0. Và c là con số từ 0 đến 1.
>
>
>
> Vậy thì nhìn vào kết quả trên mình có thể giải thích để hiểu việc thay đổi
> ngưỡng c này sẽ là như thế nào.
>
>
>
> Khi c ≈ 0, thì log c ≈ -inf → -2log(c)/n ≈ inf → √[-2log(c)/n] ≈ inf, là con số rất
> lớn.
>
>
>
> Và khoảng cách giữa x̄ và θ0 phải lớn hơn con số rất lớn này thì ta mới
> bác bỏ H0 và rõ ràng điều này rất khó xảy ra Vậy có nghĩa là sao, có nghĩa là
> ta rất nhân ái, dễ  dãi với với H0, và tập 𝐱 khiến H0 bị bác sẽ rất nhỏ, vì rất
> ít x khiến x̄ cách θ0 một khoảng xa vô cùng lớn như vậy.
>
>
>
> Ngược lại, khi c ≈ 1, thì log c ≈ 0 → √[-2log(c)/n] ≈ 0, là con số rất nhỏ, lúc
> này điều kiện để bác bỏ H0 chỉ là khoảng cách giữa x̄ và θ0 lớn hơn một
> con số rất nhỏ, hay, x̄ chỉ cần lệch hỏi θ0 chút xíu là ta sẽ reject H0. Ý
> nghĩa là ta rất khắt khe với H0, hở một chút là đuổi nó đi ngay (reject nó). Và
> rất dễ, rất nhiều x khiến x̄ lệch khỏi θ0 tí xíu, nên vùng rejection mở rộng
> rất lớn.

**🔗 See also:** [Theorem 8.2.4 — role of sufficient statistics](#node-8hiqyvn)

<br>

<a id="node-nl8sk1y"></a>

###### Example 8.2.3 — likelihood function
<sub>Ví dụ 8.2.3 — hàm hợp lý</sub>

<p align="center"><kbd><img src="assets/65d3wrj50tl.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ tiếp, X1,...Xn là random sample từ exponential có pdf:
>
>
>
> f(x|θ) = e^-(x-θ), x ≥ θ.
>
>
>
> Dừng lại chút xíu: Ôn lại pdf của expo(λ):
>
>
>
> f(x|β) = (1/β) e^(-x/β).
>
>
>
> ⇨ pdf expo(1): f(x) = e^(-x)
>
>
>
> Và các thành viên trong location family với standard member là expo(1)
> ứng với location θ sẽ có pdf là f(x) = e^(-(x-θ))
>
>
>
> Dĩ nhiên x ≥ 0 không phải là tập xác định của expo(1) pdf f(x) = e^-x,
> mà nó là support của distribution, tập các x khiến f(x) > 0.
>
>
>
> Thế thì quay lại đây, thử xây dựng likelihood: Như đã quen rồi, likelihood
> là hàm của θ, được định nghĩa là L(θ|𝐱) = f(𝐱|θ) mang ý nghĩa độ hợp lí
> của θ (input) khi observed giá trị của sample 𝐗 = 𝐱. Và nhờ iid nên:
>
>
>
> L(θ|𝐱) = f(𝐱|θ) = Πi f(xi|θ) = Πi e^[-(xi-θ)]
>
>
>
> = e^Σi[-(xi-θ)]
>
>
>
> = e^[-(Σixi-Σiθ)]
>
>
>
> = e^[-(Σixi-nθ)]
>
>
>
> = e^(-Σixi+nθ)
>
>
>
> Support của f(xi|θ) là xi ≥ θ ⇨ min(xi) ≥ θ, tức x(1) ≥ θ.
>
>
>
> Do đó sách ghi là L(θ|𝐱) = e^(-Σixi+nθ) khi x(1) ≥ θ và = 0 khi x(1) < θ 
> là vậy.

**🔗 See also:** [Example 8.3.6 — simplification when null space is a singleton](./83_methods_of_evaluating_test.md#node-csqvj7r)

<br>

<a id="node-hdo1xts"></a>

###### Example 8.2.3 — LRT statistic
<sub>Ví dụ 8.2.3 — thống kê LRT</sub>

<p align="center"><kbd><img src="assets/mjkc3341z7g.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, tác giả cho biết ta cân nhắc hai giả thuyết: H0: θ ≤ θ0, H1: θ > θ0.
>
>
>
> Thế thì, likelihood ratio λ(𝐱) = L(θ^0|𝐱) / L(θ^|𝐱)
>
>
>
> Mẫu số, là likelihood tại θ^_mle. Có nghĩa là ta phải giải bài toán: 
>
>
>
> maximize {e^[-Σixi + nθ]} để tìm mle, cũng như likelihood tại đó.
>
>
>
> Chú ý, θ ≤ x(1) không phải là ràng buộc của θ, nó chỉ là là tập khiến likelihood 
> > 0 thôi.
>
>
>
> Vậy thì ta sẽ không khó để thấy e^[-Σixi + nθ] chỉ là function e^[nθ + constant]
> nên nó sẽ monotone increasing theo θ vì tính chất hàm exp(.)
>
>
>
> Vậy khi θ → x(1) thì hàm tăng liên tục, và sau khi θ vượt qua x(1) thì nó drop
> thành 0. Nên sup_θ L(θ|𝐱) = L(x(1)|θ)
>
>
>
> Còn tử số, thì vẫn là likelihood tại mle nhưng không là mle khi chỉ tìm trong 
> subset Θ0, thay vì toàn bộ Θ. Và Θ0 ở đây là (-inf, θ0].
>
>
>
> Thế thì, nảy sinh hai trường hợp:
>
>
>
> θ0 < x(1):
>
>
>
> Khi đó khi θ tăng dần từ -inf đến θ0 thì hàm likelihood tăng liên tục, nên đạt
> max tại θ0. ⇨ L(θ^0|𝐱) = L(θ0|𝐱)
>
>
>
> θ0 ≥ x(1)
>
>
>
> Lúc này khi θ tăng từ -inf đến x11 thì hàm likelihood tăng liên tục và đạt max
> tại x(1), như tăng tiếp khi vượt qua x(1) thì nó drop thành 0. Vậy ở case này
> L(θ^0|x) = L(x(1)|𝐱).
>
>
>
> Do đó, λ(𝐱) (likelihood ratio test statistic) sẽ là:
>
>
>
> L(θ0|𝐱) / L(x(1)|𝐱) khi x(1) > θ0
>
>
>
> L(x(1)|𝐱) / L(x(1)|𝐱) = 1 khi x(1) ≤ θ0

<br>

<a id="node-efq5sem"></a>

###### Example 8.2.3 — rejection region
<sub>Ví dụ 8.2.3 — miền bác bỏ</sub>

<p align="center"><kbd><img src="assets/ayadqwtnq5.png" width="80%"></kbd></p>

> [!NOTE]
> hình ảnh cho thấy λ(𝐱). như vừa thấy, khi x(1) ≤ θ0, λ(𝐱) = 1, và khi θ0 < x(1)
> λ(𝐱) = L(θ0|𝐱) / L(x(1)|𝐱).
>
>
>
> Vậy thử nghĩ xem vì sao nó giảm dần?
>
>
>
> L(θ0|𝐱) = e^[-Σixi + nθ0]
>
>
>
> L(x(1)|𝐱) = e^[-Σixi + nx(1)]
>
>
>
> khi x(1) vượt qua θ0 càng xa thì đơn giản là mẫu số ngày càng lớn hơn tử số
> nên tỉ số giảm dần.
>
>
>
> Thế thì: rejection region là gì:
>
>
>
> Còn nhớ {x: reject H0}
>
>
>
> λ(x) ≤ c
>
>
>
> ⇔ e^[-Σixi + nθ0]/e^[-Σixi + nx(1)] ≤ c
>
>
>
> ⇔ e^[-Σixi + nθ0 + Σixi - nx(1)] ≤ c
>
>
>
> ⇔ e^[nθ0 - nx(1)] ≤ c
>
>
>
> ⇔ nθ0 - nx(1) ≤ log(c)
>
>
>
> ⇔ nθ0 - log(c) ≤ nx(1)
>
>
>
> ⇔ θ0 - log(c)/n ≤ x(1)
>
>
>
> ⇨ reject region: {𝐱: θ0 - log(c)/n ≤ x(1)}
>
>
>
> và cũng dễ thấy region region chỉ phụ thuộc sample thông qua cái statistic X(1)
> tức min_i Xi và những bài trước (xem link) ta đã biết các order statistic đều là 
> sufficient statistic.

**🔗 See also:** [Example 6.2.5 — order statistics and data reduction](./62_the_sufficient_principle.md#node-n7hexnk)

<br>

<a id="node-decrd99"></a>

###### Theorem 8.2.4 — motivation
<sub>Định lý 8.2.4 — động lực</sub>

<p align="center"><kbd><img src="assets/urvjlknkles.png" width="80%"></kbd></p>

> [!NOTE]
> đại ý là ví dụ vừa rồi minh họa cho một nhận định đã nói trước đây rằng
> lấy đạo hàm không phải là cách duy nhất để mà tìm MLE.
>
>
>
> Tiếp theo, đại khái là gs nhắc đến sufficient statistic. Mình nhớ rằng,
> sufficient statistic là một statistic mà một khi đã biết giá trị của nó, ta có
> thể vứt đi random sample 𝐗, bởi vì tính chất của sufficient là giá trị của
> nó đã đủ hết mọi thông tin dùng để suy luận ra θ có trong 𝐗 rồi, hay nói
> cách khác, suy diễn của ta về θ dựa trên 𝐗 cũng phải y như suy diễn
> cuả ta về θ dựa trên sufficient statistic T(𝐗)
>
>
>
> Do đó, ở đây mới nói, nếu đã vậy thì ta sẽ nghĩ đến việc thiết kế một
> likelihood ratio test statistic dựa trên T(𝐱) thay vì 𝐱, và vì thông tin
> chứa trong T(𝐱) đã đủ, thì bài test dùng T(𝐱) cũng phải tốt như bài
> test dùng 𝐱. Và theorem tiếp sau đây sẽ khẳng định điều này

<br>

<a id="node-gfm4olm"></a>

###### Theorem 8.2.4 — statement
<sub>Định lý 8.2.4 — phát biểu</sub>

<p align="center"><kbd><img src="assets/3kypz51oz1j.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/fxjh8ubp5oe.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem 8.2.4 phát biểu lại cái nhận định vừa rồi: Đại khái là nếu ta có
> T(𝐗) là sufficient statistic cho θ và λ*(t) và λ(𝐱) là likelihood ratio test
> statistic dựa  trên T và dựa trên 𝐗. Thì λ*(T(𝐱)) = λ(𝐱) với mọi 𝐱
> trong sample space.
>
>
>
> Dừng lại để ôn lại chút xíu về LRT statistic: Theo định nghĩa, hypothesis
> testing chỉ là một quy tắc (rule) giúp ta đưa ra quyết định giữa H0 và H1 dựa
> trên gía trị quan sát được của random sample 𝐗.Và cái rule đầu tiên
> được học trong 4 rule là likelihood ratio test: λ(𝐱) ≤ c thì reject H0 và
> ngược lại thì không thể reject H0. Trong đó λ(𝐗) = sup_Θ0 L(θ|𝐗) /
> sup_Θ L(θ|𝐗) được gọi là likelihood ratio test statistic, được tính bằng tỉ
> số giữa các giá trị của likelihood function evaluate tại mle nhưng ở mẫu, là
> MLE thật, khi ta tối đa hóa likelihood với θ được tìm kiếm trong toàn bộ
> parameter space Θ. Còn ở tử số, thì không gian tìm kiếm chỉ là subset Θ0
> của Θ.
>
>
>
> Nhớ lại khái niệm statistic, định nghĩa của statistic chỉ là một random
> variable có được khi apply một function nào đó lên random sample 𝐗,
> vậy thì ở đây, function đó là function g(**u**) = sup_Θ0 L(θ|**u**) / sup_Θ
> L(θ|**u**) thôi, nên λ(𝐗) là statistic
>
>
>
> Vậy thì quay lại đây LRT statistic dựa trên 𝐗 là sao mà dựa trên T(𝐗)
> là sao?
>
>
>
> Đơn giản thôi, dựa trên 𝐗 thì LRT statistic sẽ tính bởi tỉ số của likelihood
> function dựa trên 𝐗, còn dựa trên T thì likelihood function dựa trên T:
>
>
>
> Vậy thì phải ôn lại định nghĩa của likelihood function L(θ|𝐱), theo định
> nghĩa, nó là function của θ, tính bởi L(θ|𝐱) = f(𝐱|θ), f(𝐱|θ) là joint pdf
> của random sample, mang ý nghĩa là, nhận vào giá trị input θ thì độ hợp lí
> của θ đó là bao nhiêu khi mà thực tế quan sát được là 𝐗=𝐱.
>
>
>
> Đây là likelihood function define dựa trên random sample 𝐗.
>
>
>
> Thì tương tự, likelihood function dựa trên quan sát giá trị của statistic T sẽ
> là:
>
>
>
> L(θ|t) = fT(t|θ)
>
>
>
> Với fT(t|θ) là pdf của statistic T, mang ý nghĩa là độ hợp lí của θ khi quan sát
> thấy giá trị của statistic T = t là bao nhiêu. Dĩ nhiên giá trị quan sát được t
> của T cũng là gián tiếp bởi quan sát thấy 𝐱 của 𝐗 mà thôi. Nên ta ghi:
>
>
>
> L(θ|T(𝐱)) = g(T(𝐱)|θ)
>
>
>
> ⇨ λ*(T(𝐱)) = sup_Θ0 L(θ|T(𝐱)) / sup_Θ L(θ|T(𝐱))
>
>
>
> Thế thì theorem này, nói rằng λ(x) = λ*(T(x)). Chứng minh cũng đơn giản:
>
>
>
> Nhờ một theorem đã học ở chapter 7: Factorization theorem (còn gọi là
> Neyman-Fisher), nói rằng điều kiện cần và đủ để T(𝐗) là một sufficient
> statistic là tồn tại hàm g(T|θ) và h(𝐱) sao cho pdf của random sample
> f(x|θ) có thể được factor thành f(𝐱|θ) = g(T(𝐱)|θ)h(𝐱), tức là tích của
> một hàm còn phụ thuộc θ và  phụ thuộc 𝐱 nhưng chỉ thông qua T(𝐱) và
> một hàm h(𝐱) không phụ thuộc θ.
>
>
>
> Do đó, vì ở đây ta có T(𝐗) là sufficient statistic, nên tồn tại g và h như
> vậy:
>
>
>
> λ(𝐱) = sup_Θ0 L(θ|𝐱) / sup_Θ L(θ|𝐱)
>
>
>
> = sup_Θ0 f(𝐱|θ) / sup_Θ f(𝐱|θ)
>
>
>
> = sup_Θ0 g(T(𝐱)|θ)h(𝐱) / sup_Θ g(T(𝐱)|θ)h(𝐱)
>
>
>
> = sup_Θ0 g(T(𝐱)|θ) / sup_Θ g(T(𝐱)|θ)
>
>
>
> (vì h(𝐱) không phụ thuộc θ nên đưa nó ra khỏi supremum)
>
>
>
> = đến đây mình sẽ cần làm rõ một điểm trong Factorization theorem: trong
> theorem đó, họ không hề nói g(T(𝐱)|θ) là pdf/pmf của T(𝐗). Do đó kết quả
> đang đi đến ở trên hoàn toàn không có lí do gì để tự mặc định là
>
>
>
> sup_Θ0 fT(T(x)|θ) / sup_Θ fT(T(x)|θ) để rồi kết luận ta đang có tỉ số của 
> likelihood L(θ^_0|t) / L(θ^|t), và kết luận đây là λ*(t)
>
>
>
> Tuy nhiên ta sẽ lập luận như sau để thấy thật ra điều này đúng:
>
>
>
> Xét pdf/pmf của T(𝐗), giả sử ta xét T(X) discrete rv
>
>
>
> fT(t|θ) = P_θ(T(𝐗) = t)
>
>
>
> Nhờ stat110 và những chương đầu của sách này mình hiểu bản chất của
> nó là:
>
>
>
> P_θ(T(𝐗) = t) = P({o ∈ Ω: T(𝐗)(o) = t})
>
>
>
> (Vì bản chất T(X) chỉ là function map giữa original sample
> space Ω tới induced sample space = range của T)
>
>
>
> = P({o ∈ Ω: T(𝐗(o)) = t})   
>
>
>
> (hàm hợp: Bản chất của T(𝐗)(o) chỉ là apply hàm T lên X để có hàm T(𝐗),
> rồi apply lên o thì cũng bằng apply hàm 𝐗 lên o trước rồi apply T lên 𝐗(o))
>
>
>
> = P({o ∈ Ω, 𝐗(o) = 𝐱, T(𝐱) = t}) 
>
>
>
> = Σ_{o ∈ Ω, 𝐗(o) = 𝐱, T(𝐱) = t} P({o})  
>
>
>
> = Σ{𝐱:T(𝐱) = t} Σ_{o ∈ Ω: 𝐗(o) = 𝐱} P({o}) 
>
>
>
> Và Σ_{o ∈ Ω: X(o) = x} P({o}) chính là P_θ(𝐗 = 𝐱)
>
>
>
> = Σ{𝐱:T(𝐱) = t} P_θ(𝐗 = 𝐱)
>
>
>
> Vậy P_θ(T(𝐗) = t) = Σ{𝐱:T(𝐱) = t} P_θ(𝐗 = 𝐱)
>
>
>
> hay fT(t|θ) = Σ{𝐱:T(𝐱) = t} f(𝐱|θ)
>
>
>
> Rồi, áp dụng Factorization theorem thay f(x|θ) = g(T(𝐱)|θ)h(𝐱)
>
>
>
> fT(t|θ) = Σ{𝐱:T(𝐱) = t} g(T(𝐱)|θ)h(𝐱)
>
>
>
> = Σ{𝐱:T(𝐱) = t} g(t|θ)h(𝐱) | vì T(𝐱) = t mà
>
>
>
> = g(t|θ) Σ{𝐱:T(𝐱) = t} h(𝐱)
>
>
>
> Vậy fT(t|θ) = g(t|θ) Σ{𝐱:T(𝐱) = t} h(𝐱) 
>
>
>
> Đặt nhân tử thứ hai là c(t), nó không phụ thuộc θ, ta có:
>
>
>
> fT(t|θ) = g(t|θ) c(t)
>
>
>
> Đến đây, xét λ*(T(𝐱)) = sup_Θ0 g(T(𝐱)|θ) / sup_Θ g(T(𝐱)|θ)
>
>
>
> = sup_Θ0 [fT(T(𝐱)|θ) / c(T(𝐱))] / sup_Θ [fT(T(𝐱)|θ) / c(T(𝐱))]
>
>
>
> Vì c(T(𝐱)) không phụ thuộc θ ta đưa ra ngoài sup, để rồi cancel out tử mẫu
>
>
>
> = sup_Θ0 fT(T(𝐱)|θ) / sup_Θ fT(T(𝐱)|θ))
>
>
>
> Tới đây, cái ta có chính là = sup_Θ0 L(θ|T(𝐱)) / sup_Θ L(θ|T(𝐱))
>
>
>
> chính là λ*(T(𝐱)).
>
>
>
> Chứng minh xong.

**🔗 See also:** [Theorem 6.2.6 — statement and necessary condition proof](./62_the_sufficient_principle.md#node-dyi91g8)

<br>

<a id="node-8hiqyvn"></a>

###### Theorem 8.2.4 — role of sufficient statistics
<sub>Định lý 8.2.4 — vai trò của thống kê đủ</sub>

<p align="center"><kbd><img src="assets/vk48edoisn.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì đại khái tác giả nói là, khi nãy, làm ví dụ 8.2.2, thì kiểu như là
> mình có thể thấy qúa trình bắt đầu với một nùi rất lằng nhằng, và cuối cùng
> ta thu gọn λ(𝐱) rất gọn = exp [-n(x̄-θ0)²/2]
>
>
>
> Thì thật ra, đây chính là điều mà theorem vừa rồi đã nói: Vì X̄ thật ra
> chính là một sufficient statistic T(𝐗), nên LRT statistic, cuối cùng cũng chỉ
> còn phụ thuộc 𝐗 thông qua T(𝐗) mà thôi. Nên kiểu như nhờ theorem
> này mà ta "không ngạc nhiên rằng cái kết quả trên ra như vậy vì nó bắt
> buộc phải như vậy, chỉ còn phụ thuộc X thông qua một sufficient static nào
> đó
>
>
>
> Và ví dụ 8.2.5 đại ý nói là nếu ta dùng likelihood function dựa trên X̄ (tức
> L(θ|X̄)) thay vì L(θ|X)), và X̄ là sufficient statistic, thì kết quả của
> likelihood ratio test phải cũng ra y như ví dụ 8.2.2, và quá trình sẽ dễ hơn,
> gọn hơn
>
>
>
> Tương tự với 8.2.3, ta cũng có X(1) là order statistic, cũng là một sufficient
> statistic, nên cũng có thể dùng likelihood gắn với X(1) để cho ra kết quả như
> vậy

**🔗 See also:** [Example 8.2.2 — test statistic and rejection region](#node-326k3hu)

<br>

<a id="node-elajwsz"></a>

###### Example 8.2.6 — derivation with nuisance parameter
<sub>Ví dụ 8.2.6 — biến đổi với tham số gây nhiễu</sub>

<p align="center"><kbd><img src="assets/mgc0us04m2.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nw5ehgly9r.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại ý tác giả là, likelihood ratio test cũng hữu ích trong những tình huống mà ta có các tham số gây nhiễu (nuisance parameter), mà sự hiện diện của chúng không ảnh hưởng đến phương pháp LRT. 
>
>
>
> Thế thì ví dụ này, cho X1,...Xn \~ n(μ, σ²) và ta chỉ quan tâm đến việc suy luận về μ thôi, nên σ đóng vai tham số gây nhiễu. Cụ thể hai giả thuyết là H0: μ ≤ μ0, và H1: μ &gt; μ0.
>
>
>
> Xây dựng LRT statistic:
>
>
>
> λ(𝐱) = sup\_Θ0 L(θ|𝐱) / sup\_Θ L(θ|𝐱)
>
>
>
> = sup\_{μ ≤ μ0, σ² ≥ 0} L(μ, σ²|𝐱) / sup\_{μ ∈ (-inf,inf), σ² ≥ 0} L(μ, σ²|𝐱)
>
>
>
> Mẫu số, như đã biết, sẽ là likelihood function tại MLE (kí hiệu μ^ và (σ²)^): L(μ^, (σ²)^|𝐱)
>
>
>
> Còn tử số, sup\_{μ ≤ μ0, σ² ≥ 0} L(μ, σ²|x), ta sẽ xét hai trường hợp:
>
>
>
> Trường hợp 1: μ^ ≤ μ0. Có nghĩa là sao? Có nghĩa là lúc này, cái đỉnh L(μ^, (σ²)^|𝐱) nó nằm bên trong / xảy ra bên trong phạm vi (μ, σ²) ∈ Θ0. Do đó dĩ nhiên tử số, cũng phải là L(μ^, (σ²)^|𝐱) Vì tìm kiếm trong cả Θ tìm thấy tại (μ^, (σ²)^) khiến L lớn nhất, thì khi (μ^, (σ²)^) nằm trong Θ0, thì đó cũng phải là nơi khiến L cao nhất khi tìm kiếm trong Θ0
>
>
>
> Trường hợp 2: μ^ &gt; μ0. Lúc này ta cần hiểu như sau:
>
>
>
> Hàm likelihood L(μ, σ²|𝐱) như đã biết:
>
>
>
> = f(𝐱|μ, σ²) = Πi=1:n f(xi|μ, σ²)
>
>
>
> = Πi=1:n (1/σ√2π) exp\[-(xi-μ)²/2σ²
>
>
>
> = (1/σ√2π)^n Πi=1:n exp\[-(xi-μ)²/2σ²
>
>
>
> = (1/σ√2π)^n exp Σi=1:n\[-(xi-μ)²/2σ²
>
>
>
> = (1/σ√2π)^n exp \[-Σi=1:n\[(xi-μ)²\]/2σ²
>
>
>
> Khi giải bài toán tối ưu hàm này, ta sẽ được quyền giải bài toán equivalent: dùng log của nó:
>
>
>
> ⇨ log (1/σ√2π)^n exp \[-Σi=1:n\[(xi-μ)²\]/2σ²
>
>
>
> = log (1/σ√2π)^n + log\[ exp \[-Σi=1:n\[(xi-μ)²\]/2σ² \]
>
>
>
> = n log (1/σ√2π) - Σi=1:n\[(xi-μ)²\]/2σ²
>
>
>
> Và để rồi ta sẽ thấy, với σ² fixed, thì đây là quadratic function của μ.
>
>
>
> Một điểm nữa, đã học trong Convex Optimization về việc ta có thể tạo bài toán tối ưu equivalent bằng cách tối ưu hóa theo từng biến.
>
>
>
> Như vậy, khi maximize theo μ, cơ bản là ta maximize một hàm bậc hai
>
>
>
> Và μ^ là solution, tức maximum.
>
>
>
> Như vậy khi μ đi từ -inf → μ^ thì hàm likelihood, cũng như log likelihood monotone increasing. và từ μ^ → inf, thì nó monotone decreasing.
>
>
>
> Do đó, nếu μ0 &lt; μ^ thì khi giới hạn vùng tìm kiếm của μ trong (-inf, μ0) thì hàm phải đạt max tại μ0.
>
>
>
> Sau đó khi maximize hàm này theo σ² để có (σ²)^\_0 (chưa chắc trùng với (σ²)^, cụ thể nó sẽ bằng (1/n) Σi (xi - μ0)².
>
>
>
> Đó là lí do mà trong trường hợp này, tử số chính là L(μ0, (σ²)^\_0)|𝐱)
>
>
>
> ⇨ λ(x) = 1 hoặc L(μ0, (σ²)^\_0)|𝐱) / L(μ^, (σ²)^|𝐱) tùy theo μ^ ≤ hay &gt; μ0.
>
>
>
> Vậy thì đại ý tác giả dùng ví dụ này để ta thấy, dù thứ muốn test là μ, và σ² thì không biết. Nhưng cách làm của likelihood khiến cho ta không bị vướng ở σ², vì đơn giản là ta sẽ dùng mle (σ²)^ và (σ²)^\_0 thôi.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích cặn kẽ và chặt chẽ bản chất hình học/tối ưu hóa của hàm likelihood khi tìm restricted MLE dưới sự hiện diện của tham số gây nhiễu.
>
> **🟡 Minor issues**
>
> **1.** *"khi giới hạn vùng tìm kiếm của μ trong (-inf, μ0) thì hàm phải đạt max tại μ0."*
>
> Về mặt ký hiệu tập hợp, không gian tham số dưới H0 là nửa khoảng đóng $(-\infty, \mu_0]$ chứ không phải khoảng mở $(-\infty, \mu_0)$.
>
>
> **✓ Strengths**
> - Hiểu rất rõ và giải thích trực quan tại sao khi $\hat{\mu} \le \mu_0$ thì giá trị restricted supremum trùng với unrestricted supremum.
> - Chứng minh thuyết phục tính đơn điệu của hàm likelihood theo $\mu$ (thông qua hàm bậc hai đối với $\mu$ khi cố định $\sigma^2$) để khẳng định cực đại bị chặn đạt tại biên $\mu_0$ khi $\hat{\mu} > \mu_0$.
> - Nắm vững nguyên lý profiling (tối ưu hóa theo từng biến) khi xử lý tham số gây nhiễu trong LRT.
>
> **💡 Deeper notes**
> - Từ biểu thức tỷ số $\lambda(\mathbf{x})$, khi thay các dạng phân phối chuẩn vào và rút gọn, tỷ số likelihood sẽ là một hàm nghịch biến theo thống kê kiểm định $t = \frac{\bar{X} - \mu_0}{S / \sqrt{n}}$, từ đó kiểm định LRT tương đương với One-sample Student's t-test quen thuộc.

**🔗 See also:** [Example 8.2.8 — one-sided component test](#node-ouhenhy) · [Theorem 11.2.6 — deriving the t-test via likelihood ratio test](./111_2_introduction_one_way_anova.md#node-gjyj05b)

<br>

<a id="node-zi3rdod"></a>

###### Bayesian tests — motivation and posterior distribution
<sub>Kiểm định Bayes — động lực và phân phối hậu phương</sub>

<p align="center"><kbd><img src="assets/ynvdxlp9zr.png" width="80%"></kbd></p>

> [!NOTE]
> Qua method thứ hai: Bayesian Test (method thứ nhất là Likelihood Ratio
> Test)
>
>
>
> Thế thì đại ý là tác giả nhắc lại cho ta về Bayesian approach. Còn nhớ, ý
> tưởng khác biệt cốt lỗi của cái này là ta sẽ xem parameter θ như random
> variable. Và distribution của nó là π(θ), gọi là prior distribution. Cụ thể loại
> distribution là gì thì thường được chọn bởi quan điểm / niềm tim của
> experimenter. Sau khi quan sát được giá trị của random sample 𝐗 = 𝐱,
> thì ta sẽ cập nhật lại distribution của θ bằng cách sử dụng Bayes theorem:
> f(x|y)f(y) = f(y|x)f(x) để có π(θ|𝐱), gọi là posterior distribution. Và mọi suy
> luận của ta về θ sẽ đều dùng cái này.
>
>
>
> Với việc ta có π(θ|𝐱), dĩ nhiên nó là pdf/pmf của θ.
>
>
>
> Đến đây hãy nhớ lại nhiệm vụ của bài toán hypothesis testing, vốn dĩ là ta sẽ
> muốn xây dựng một cái rule (một "binary decision function) giúp nhận vào
> một giá trị của random sample 𝐱, và trả ra một trong hai giá trị đại diện
> cho H0: θ ∈ Θ0 hoặc H1: θ ∈ Θ0_c.
>
>
>
> Thế thì, mỗi hypothesis, theo định nghĩa, chỉ là một nhận định (statement) về
> θ. Và H0 nhận định rằng θ ∈ subset Θ0, và H1 nhận định θ ∈ Θ0_c. Vậy hãy
> chú ý mỗi nhận định THỰC RA CHÍNH LÀ MỘT EVENT / và như đã biến
> bản chất của nó, cũng chỉ là một subset của original sample space.
>
>
>
> Do đó, dĩ nhiên ta có thể tính **XÁC SUẤT CÁC EVENT NÀY XẢY RA**:
>
>
>
> P(θ ∈ Θ0|𝐱) = P(H0 is true|𝐱)
>
>
>
> và
>
>
>
> P(θ ∈ Θ0c|𝐱) = P(H1 is true|𝐱)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải trực quan tư tưởng cốt lõi của Bayesian Hypothesis Testing từ đoạn văn bản. Chỉ có một điểm thuật ngữ nhỏ cần làm rõ giữa không gian tham số và không gian mẫu.
>
> **🟡 Minor issues**
>
> **1.** *"cũng chỉ là một subset của original sample space"*
>
> Về mặt thuật ngữ chuẩn xác, $\Theta_0$ là tập con của không gian tham số (parameter space $\Theta$), không phải 'sample space' (không gian mẫu - thường dùng để chỉ không gian chứa dữ liệu quan sát $\mathbf{x}$). Dù trong Bayesian thì $\theta$ là biến ngẫu nhiên nên $\{\theta \in \Theta_0\}$ thực sự là một biến cố (event), việc gọi là sample space dễ gây nhầm lẫn với không gian mẫu của dữ liệu.
>
>
> **✓ Strengths**
> - Hiểu rất rõ bản chất của Bayesian approach: xem tham số là biến ngẫu nhiên, từ đó biến giả thuyết thành các biến cố (events) có thể tính được xác suất trực tiếp.
> - Tóm tắt mạch lạc chu trình từ Prior -> Bayes' Theorem -> Posterior -> Tính xác suất $P(H_0|\mathbf{x})$ và $P(H_1|\mathbf{x})$.
>
> **💡 Deeper notes**
> - Khác với kiểm định Frequentist (nơi $H_0$ là một trạng thái cố định và chỉ có thể tính $P(\text{data}|H_0)$, việc tính $P(H_0|\text{data})$ là vô nghĩa), trong Bayesian ta tính được trực tiếp xác suất tiên lượng $P(H_0 \text{ is true}|\mathbf{x})$.
> - Để thực sự đưa ra quyết định (test rule), bước tiếp theo của Bayesian test thường gắn thêm hàm mất mát (loss function) hoặc so sánh tỉ số posterior odds với prior odds (Bayes factor).

<br>

<a id="node-y2elxyy"></a>

###### Bayesian tests — comparison with classical testing
<sub>Kiểm định Bayes — so sánh với kiểm định cổ điển</sub>

<p align="center"><kbd><img src="assets/wz3h721o8m.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là. Cái vụ tính xác suất H0 hay H1 xảy ra dựa trên **x CHỈ
> CÓ NGHĨA VỚI BAYESIAN APPROACH**.
>
>
>
> Vì chỉ khi coi θ như random variable, để rồi dùng Bayes theorem xây dựng
> posterior π(θ|𝐱) thì P(H0 xảy ra = θ ∈ Θ0|𝐱) và P(H1 xảy ra = θ ∈
> Θ0c|𝐱) MỚI PHỤ THUỘC 𝐱, và từ đó, mới có tỏ ra có ích.
>
>
>
> Nói cách khác, vì cách tiếp cận cổ điển (classical statistic) coi θ như fixed
> nhưng unknown khiến cho P(θ ∈ Θ0|𝐱) = 1, và P(θ ∈ Θ0c|𝐱) = 0 với
> mọi x nếu θ thật sự ∈ Θ0, và P(θ ∈ Θ0|𝐱) = 0, và P(θ ∈ Θ0c|𝐱) = 1
> với mọi x nếu θ thật sự ∈ Θ0c. Mà với việc **không biết thì θ thì cái lập
> luận trên chả ích lợi gì vì đằng nào nào có thêm giá trị của x hay không thì
> ta cũng chả rút ra được suy luận gì**. Do đó, classical statistic không dùng
> cái này.
>
>
>
> Nhưng quay lại Bayesian approach, **việc quan sát được x sẽ giúp thay
> đổi distribution của θ (posterior) và giúp cho xác suất H0 và xác suất H1
> dựa trên x ⇨ từ đó giúp việc có được x trở nên có tác dụng**

<br>

<a id="node-40sn9pl"></a>

###### Bayesian tests — decision rule
<sub>Kiểm định Bayes — quy tắc quyết định</sub>

<p align="center"><kbd><img src="assets/d2vo48u62k4.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là tác giả nói đến một cách mà ta có thể dùng Bayesian
> approach cho việc xây dựng hypothesis test đó là: accept H0 khi P(H0 is
> true|𝐗) lớn hơn P(H1 is true|𝐗), đương nhiên cái này đồng nghĩa
> accept H0 khi P(H0 is true|𝐗) > 1/2.
>
>
>
> Dừng lại để ôn lại một chút: Như vừa nói lại ở note trước, mục tiêu của
> hypothesis testing là xây dựng một cái rule, như một function nhận vào 𝐱
> và spit out một trong hai H0, H1. Thì hiểu nôm na, bên trong cái ruột của
> function này ta sẽ tính toán gì đó với 𝐱, và như vậy, sẽ có một statistic
> (vì statistic là random variable có được khi apply một function lên random
> sample), và nó được gọi là test statistic.
>
>
>
> Còn nhớ trong cách thứ nhất để xây dựng hypothesis test: likelihood ratio
> test, thì cái rule để reject H0 là λ(𝐱) ≤ c, và rejection region là {x: λ(𝐱) ≤ c}
> trong đó λ(𝐱) = sup_Θ0 L(θ|𝐱) / sup_Θ L(θ|𝐱), chính là test statistic.
>
>
>
> Thế thì quay lại đây, test statistic là gì? Chính là P(H0 is true|𝐗), hay
> P(θ ∈ Θ0|𝐗), vì đây, chính là random variable có được khi áp function 
> g(**u**) = P(θ ∈ Θ0|**u**) lên 𝐗 mà thôi.
>
>
>
> Rồi, như vậy cũng dễ hiểu rejection region sẽ là {𝐱: P(θ ∈ Θ0_c|𝐱) ≥ 1/2}
>
>
>
> Một điểm nữa, tác gỉa nói, có khi ta cũng có thể chọn một ngưỡng reject
> cao hơn, thậm chí lên tới 0.99, để tránh khả năng reject sai, khi đó rejection
> region là {𝐱: P(θ ∈ Θ0_c) ≥ 0.99}

<br>

<a id="node-zk8yeue"></a>

###### Example 8.2.7 — derivation of decision rule
<sub>Ví dụ 8.2.7 — biến đổi quy tắc quyết định</sub>

<p align="center"><kbd><img src="assets/i7atw3pulbk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mo04dtfl0g.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, cho X1,...Xn iid n(θ, σ²) và cho prior distribution là n(μ, τ²)
> trong đó σ², τ², μ đã biết.
>
>
>
> Xem xét hai giả thuyết H0: θ ≤ θ0 vs H1: θ > θ0.
>
>
>
> Dùng lại kết quả ở ví dụ 7.2.16, ta đã derive được posterior distribution
> của θ là normal với:
>
>
>
> Mean = [τ²/(τ²+σ²/n)] x̄ + [(σ²/n)/(τ²+σ²/n)] μ
>
>
>
> = (nτ²x̄ + σ²μ)/(nτ²+σ²)
>
>
>
> Variance = τ²(σ²/n)/(τ²+σ²/n)
>
>
>
> Thế thì nếu mình dùng rule là accept H0 khi P(θ ∈ Θ0|𝐱) ≥ P(θ ∈ Θ0c|𝐱)
> thì đồng nghĩa 1/2 ≤ P(θ ∈ Θ0|𝐱)
>
>
>
> ⇔ 1/2 ≤ P(θ ≤ θ0|𝐱)
>
>
>
> Thế thì ta đã biết đặc điểm của normal, trong stat110 đã học: 
>
>
>
> X ~ normal(μ, σ²) có dạng cái chuông mà mean tại μ), thì P(X ≤ μ) = P(μ < X) 
> = 1/2
>
>
>
> Nên để 1/2 ≤ P(θ ≤ θ0|𝐱) ⇨ mean của distribution ≤ θ0
>
>
>
> ⇔ (nτ²x̄ + σ²μ)/(nτ²+σ²) ≤ θ0
>
>
>
> ⇔ nτ²x̄ + σ²μ ≤ θ0 (nτ²+σ²)
>
>
>
> ⇔ nτ²x̄ ≤ θ0 (nτ²+σ²) - σ²μ
>
>
>
> ⇔ x̄ ≤ θ0 (nτ²+σ²)/nτ² - σ²μ/nτ²
>
>
>
> ⇔ x̄ ≤ θ0nτ²/nτ² + θ0σ²/nτ² - σ²μ/nτ²
>
>
>
> ⇔ x̄ ≤ θ0 + σ²(θ0 - μ)/nτ²
>
>
>
> Và như vậy mình hiểu, **test statistic ở đây chính là X̄**
>
>
>
> Nếu μ = θ0 thì cái rule trở thành: accept H0 khi x̄ ≤ θ0 và ngược lại.

**🔗 See also:** [Example 7.2.16 — normal model with Normal prior setup](./72_method_of_finding_estimators.md#node-5ldrh78) · [Example 7.3.32 — calculation: normal posterior distribution and Bayes estimator](./73_methods_of_evaluating_estimators.md#node-vscj9eh)

<br>

<a id="node-hyypk0c"></a>

###### Union-intersection tests — motivation
<sub>Kiểm định hợp-giao — động lực</sub>

<p align="center"><kbd><img src="assets/3dkm0wfh45w.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này hiểu thế nào, thử giải thích lại: Đầu tiên có lẽ cần ôn lại,
> những khái niệm trong hypothesis testing.
>
>
>
> Hypothesis testing là một phương pháp suy diễn thống kê, mà trong đó
> ta muốn đưa ra dự đoán, hay nhận định về parameter thông qua việc
> bác bỏ và chấp nhận một trong hai giả thuyết H0: θ ∈ Θ0 vs H1: θ ∈
> Θ0_c với Θ0 và Θ0_c là hai tập con bù nhau của parameter space Θ.
>
>
>
> Thế thì, mục tiêu của bài toán này, là có thể dựa vào data quan sát được
> (observed value của random sample) để mà đưa ra kết luận bác bỏ H0
> hoặc accept H0. Do đó, nhiệm vụ là xây dựng một rule, một decision
> function, nhận vào một giá trị 𝐱 của 𝐗, và đưa ra một trong hai giá
> trị đại diện cho H0 hoặc H1. Cái rule này chính là định nghĩa của
> hypothesis testing procedure.
>
>
>
> Trong cái ruột của function này. Dĩ nhiên sẽ tính toán gì đó với 𝐱, mà
> như đã biết, khi apply một function lên random sample 𝐗, ta sẽ có
> một statistic, nên sẽ xuất hiện một statistic trong quá trình, chính là
> hypothesis testing statistic
>
>
>
> Dĩ nhiên, sau khi có testing statistic, thì cuối cùng ta vẫn phải đưa ra
> quyết định H1, hoặc H0 dựa trên giá trị của statistic này. Và từ đó, nó sẽ
> tạo nên một cái gọi là rejection region, là tập **x khiến giá trị của**
> T(𝐱) giúp rule quyết định H0.
>
>
>
> Trong phần trước, ta đã học về likelihood ratio testing, thì khi đó test
> statistic chính là λ(𝐗), = sup_Θ0 L(θ|𝐗) / sup_Θ0_c L(θ|𝐗), và
> cái rule sẽ là: reject H0 nếu λ(𝐗) quá nhỏ và ngược lại. Như thế nào
> là quá nhỏ sẽ thể hiện bởi λ(𝐗) ≤ c và ta sẽ bàn về việc chọn c sau
> này.
>
>
>
> Có nghĩa là tính T(𝐗) thì còn phải xây dựng cái rule để kết luận từ
> T(𝐗) nữa, mà trong LRT thì chính là quyết định c là bao nhiêu.
>
>
>
> Nên trong LRT, reject region là {𝐱: λ(𝐱) ≤ c} (c là số trong [0,1])
> cũng có thể thể hiện region region = {𝐱: λ(x) ∈ R = (-inf, c]}
>
>
>
> Nói lại chút xíu về ý nghĩa của LRT, đó là, nó dựa trên việc đánh giá H0
> thông qua khả năng Θ0 chứa những giá trị θ khiến việc quan sát được
> dữ liệu thực tế 𝐱 là cỡ nào. Cụ thể là với 𝐗 = 𝐱, độ hợp lí
> (likelihood) của θ tốt nhất (θ^_mle)  **sẽ có được bằng likelihood
> function tại θ^_mle, so với cái này, thì khi tìm kiếm  trên Θ0 thì độ hợp lí
> lớn nhất được tới đâu.** Nếu nó chỉ bằng một phần nhỏ  chứng tỏ H0
> không đủ tin cậy → reject.
>
>
>
> Rồi qua Bayes test. Thì ta lại theo cách tiếp cận của Bayesian, trong đó
> ta xem θ như random variable với prior distribution π(θ), để rồi sau khi
> có observed value  𝐗 = 𝐱, ta sẽ cập nhật lại distribution bằng
> Bayes rule, để có posterior distribution π(θ|𝐱). Thế thì nhờ việc có
> distribution của θ, mà ta có thể tính toán xác suất  của event θ ∈ Θ0 và
> xác suất của event θ ∈ Θ0c, và xây dựng rule quyết định H0 hoặc H1
> dựa trên cái này. Để rồi giả sử ta dùng rule: reject H0 khi P(θ ∈ Θ0|𝐱)
> ≤ 1/2 thì test statistic chính là P(θ ∈ Θ0|𝐗) và rejection region là {𝐱:
> P(θ ∈ Θ0|𝐱) ≤ 1/2} cũng là {𝐱: P(θ ∈ Θ0|𝐱) ∈ [0, 1/2]}
>
>
>
> Quay lại đây, bối cảnh là giả sử ta có null hypothesis là intersection của
> nhiều null hypothesis đơn giản hơn: Θ0 = ∩ Θ0_γ. Và với mỗi Θ0_γ, ta
> có một hypothesis test giữa H0_γ: θ ∈ Θ0_γ vs H1_γ: θ ∈ Θ0c_γ, với
> rule để reject H0_γ: Tγ(𝐱) ∈ Rγ đồng nghĩa rejection region {𝐱:
> Tγ(𝐱) ∈ Rγ}
>
>
>
> Thế thì, nên nhớ, mục tiêu của bài toán luôn là xây dựng decision rule,
> giúp reject hay accept H0.
>
>
>
> Thế thì, với các test γ, đã có rule là: reject H0_γ nếu Tγ(𝐱) ∈ Rγ.
>
>
>
> Do đó, nếu Tγ(𝐱) ∈ R γ với một γ nào đó, thì H0_γ đó bị reject. Đồng
> nghĩa, với kết luận ta không tin θ ∈ Θγ với mọi γ, như vậy θ không ∈ ∩{γ
> ∈ Γ} Θγ ⇨ reject H0
>
>
>
> Do đó, rule của bài toán gốc là: Tγ(𝐱) ∈ R γ với một γ bất kì → reject H0.
>
>
>
> Và rejection region sẽ là {x: Tγ(x) ∈ R γ với một γ nào đó}
>
>
>
> = {x: Tγ(𝐱) ∈ U{γ ∈ Γ} R γ}
>
>
>
> Thế thì giả sử các rule Tγ(x) ∈ Rγ đều có dạng Tγ(𝐱) > c
>
>
>
> Thì khi đó rule của bài toán gốc là reject H0 khi Tγ(𝐱) > c với một γ nào đó
>
>
>
> ⇨ rejection region là {𝐱: tồn tại γ ∈ Γ: Tγ(𝐱) > c}
>
>
>
> thì điều này đồng nghĩa {𝐱: thằng lớn nhất trong các Tγ(𝐱) (γ∈Γ) > c}
>
>
>
> = {𝐱: sup_γ∈Γ Tγ(𝐱) > c}
>
>
>
> Do đó, trong bài toán này, test statistic là sup_γ∈Γ Tγ(𝐗)

<br>

<a id="node-ouhenhy"></a>

###### Example 8.2.8 — one-sided component test
<sub>Ví dụ 8.2.8 — kiểm định thành phần một phía</sub>

<p align="center"><kbd><img src="assets/mv8z0txlax.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, X1,...Xn iid ~ n(μ, σ²). Xem xét test hai giả thuyết H0: μ = μ0 vs H1: μ khác μ0.
>
>
>
> Ta có thể viết H0 = {μ: μ ≤ μ0} ∩ {μ: μ ≥ μ0}
>
>
>
> LRT cho H0L: μ ≤ μ0 vs H1L: μ > μ0 sẽ là:
>
>
>
> reject H0L và chọn H1L khi (X̄ - μ0) / (S/√n) ≥ tL
>
>
>
> Là sao nhỉ?
>
>
>
> Ta biết trong LRT thì test procedure là: reject H0 khi λ(𝐱) ≤ c, và statistic là:
>
>
>
> λ(𝐱) = L(θ^_0|𝐱) / L(θ^|𝐱) = sup_Θ0 L(θ|𝐱) / sup_Θ L(θ|𝐱)
>
>
>
> Bữa trước trong ví dụ 8.2.6, (xem link) kết quả này là:
>
>
>
> λ(𝐱) = 1 khi μ^ ≤ μ0 và = L(μ^0|𝐱) / L(μ^|𝐱) khi μ0 < μ^
>
>
>
> (μ^ là MLE của μ, hay unrestricted likelihood maximizer, μ^0 là  restricted likelihood maximizer)
>
>
>
> Vậy thì: với λ(𝐱) như vậy thì điều kiện reject H0L sẽ là:
>
>
>
> λ(x) = L(θ^0|𝐱) / L(θ^|𝐱) ≤ c và μ0 < μ^
>
>
>
> ⇔ L(μ^0, (σ²)^0|𝐱) / L(μ^, (σ²)^|𝐱) ≤ c và μ0 < μ^
>
>
>
> Tính L(μ^0, (σ²)^0|𝐱) và L(μ^, (σ²)^|𝐱)
>
>
>
> Likelihood function:
>
>
>
> L(μ, σ²|𝐱) = f(𝐱|μ, σ²) = Πi f(xi|μ, σ²)
>
>
>
> = Πi (1/√2πσ²) exp[-(xi-μ)²/2σ²]
>
>
>
> = Πi (√2πσ²)^-1 exp[-(xi-μ)²/2σ²]
>
>
>
> = (√2πσ²)^(-n) Πi exp[-(xi-μ)²/2σ²]
>
>
>
> = (√2πσ²)^(-n) exp[-Σi[(xi-μ)²/2σ²]]
>
>
>
> Bữa trước đã biết:
>
>
>
> μ^ = x̄, (σ²)^ = (1/n) Σi (xi - x̄)²
>
>
>
> μ^0 = μ0, (σ²)^0 = (1/n) Σi (xi - μ0)²
>
>
>
> ⇨ Likelihood function tại mle μ^, (σ²)^:
>
>
>
> (√2π(σ²)^)^(-n) exp[-Σi[(xi-μ)²/2(σ²)^]]
>
>
>
> Xét cái cụm trong exp(.):
>
>
>
> -Σi[(xi-μ)²/2(σ²)^]
>
>
>
> = -[Σi (xi - μ)²] / 2(σ²)^
>
>
>
> = -[Σi (xi - x̄)²] / 2[(1/n) Σi (xi - x̄)²]
>
>
>
> = -1 / 2[(1/n)]
>
>
>
> = -n/2.
>
>
>
> ⇨ L(μ^, (σ²)^|𝐱) = (√2π(σ²)^)^(-n) exp(-n/2)
>
>
>
> -----
>
>
>
> Likelihood tại μ^0, (σ²)^0:
>
>
>
> = (√2π(σ²)^0)^(-n) exp[-Σi[(xi-μ^0)²/2(σ²)^0]]
>
>
>
> Xét phần trong exp(.):
>
>
>
> -Σi[(xi-μ^0)²/2(σ²)^0]
>
>
>
> Thay μ^0 = μ0, (σ²)^0 = (1/n) Σi (xi - μ0)²
>
>
>
> = -Σi[(xi - μ0)²] / 2 [(1/n) Σi (xi - μ0)²]]
>
>
>
> = -Σi[(xi - μ0)²] / 2 [(1/n) Σi (xi - μ0)²]]
>
>
>
> = -1 / 2 [(1/n)]
>
>
>
> = -n/2
>
>
>
> ⇨ L(μ^0, (σ²)^0|𝐱) = (√2π(σ²)^0)^(-n) exp(-n/2)
>
>
>
> Vậy tỉ số hai cái likelihood tại mle và "restricted mle" chỉ còn:
>
>
>
> Để bớt rối đặt a = (σ²)^0, b= (σ²)^
>
>
>
> (√2πa)^(-n) / (√2πb)^(-n)
>
>
>
> = (√a)^(-n) √2π)^(-n) / (√b)^(-n)(√2π)^(-n)
>
>
>
> = (√a)^(-n) / (√b)^(-n)
>
>
>
> = a^(-n/2) / b^(-n/2)
>
>
>
> = b^(n/2) / a^(n/2)
>
>
>
> = (b/a)^(n/2)
>
>
>
> = [(σ²)^ / (σ²)^0]^(n/2)
>
>
>
> (tức là tỉ lệ của unrestricted mle của variance / restricted mle của variance, tất cả mũ n/2)
>
>
>
> Nên nhớ, cái ta đang có chính là LRT statistic λ(𝐱) của bài toán hypo testing H0L: μ ≤ μ0 vs H1L: μ > μ0
>
>
>
> Vậy thì như đã biết, nhắc lại lần nữa, với LRT, testing procedure sẽ là:
>
>
>
> Reject H0L khi λ(𝐱) ≤ c
>
>
>
> ⇔ [(σ²)^0 / (σ²)^]^(n/2) ≤ c
>
>
>
> Thế công thức của (σ²)^ = (1/n) Σi (xi - x̄)² (còn nhớ, nó là unbiased estimator của σ²)
>
>
>
> và (σ²)^0 = (1/n) Σi (xi - μ0)²
>
>
>
> Ta có ⇔ { [(1/n) Σi (xi - x̄)²] / [(1/n) Σi (xi - μ0)²] }^(n/2) ≤ c
>
>
>
> ⇔ { [Σi (xi - x̄)²] / [Σi (xi - μ0)²] }^(n/2) ≤ c (1)
>
>
>
> Xét riêng Σi (xi - μ0)²
>
>
>
> = Σi (xi - x̄ + x̄ - μ0)²
>
>
>
> = Σi [(xi - x̄)² + (x̄ - μ0)² + 2(xi - x̄)(x̄ - μ0)]
>
>
>
> = Σi [(xi - x̄)² + (x̄ - μ0)²] + Σi [2(xi - x̄)(x̄ - μ0)]
>
>
>
> = Σi [(xi - x̄)² + (x̄ - μ0)²] + 2(x̄ - μ0)Σi[(xi - x̄)]
>
>
>
> = Σi [(xi - x̄)² + (x̄ - μ0)²] + 2(x̄ - μ0)(nx̄ - nx̄)
>
>
>
> = Σi [(xi - x̄)² + (x̄ - μ0)²]
>
>
>
> ⇨ (1) ⇔ { [Σi (xi - x̄)²] / Σi [(xi - x̄)² + (x̄ - μ0)²] }^(n/2) ≤ c
>
>
>
> ⇔ { [Σi (xi - x̄)²] / Σi [(xi - x̄)² + (x̄ - μ0)²] }^(n/2) ≤ c
>
>
>
> ⇔ {Σi(xi - x̄)² / [Σi(xi - x̄)² + Σi (x̄ - μ0)²] }^(n/2) ≤ c
>
>
>
> ⇔ {1 / [1 + Σi(x̄ - μ0)² / Σi(xi - x̄)²] }^(n/2) ≤ c
>
>
>
> (Thay Σi(x̄ - μ0)² = n(x̄ - μ0)²)
>
>
>
> ⇔ {1 / [1 + n(x̄ - μ0)² / Σi(xi - x̄)²] }^(n/2) ≤ c
>
>
>
> Xét cụm n(x̄ - μ0)² / Σi(xi - x̄)²
>
>
>
> = n(x̄ - μ0)² / (Σi(xi - x̄)² (n-1) / (n-1))
>
>
>
> (nhân thêm chia bớt mẫu cho n-1, để xuất hiện sample variance S²)
>
>
>
> ⇔ (x̄ - μ0)² / S² (n-1)
>
>
>
> ⇔ [(x̄ - μ0)² / S²] / (n-1)
>
>
>
> ⇔ [(x̄ - μ0) / (S/√n)]² / (n-1)]
>
>
>
> Và tới đây nhận thấy (x̄ - μ0) / (S/√n), chính là một Student's t statistic (Xem link)
>
>
>
> Đặt là T, ta có T²/(n-1)
>
>
>
> ⇨ bất đẳng thức trở thành: { 1 / [1 + T²/(n-1)] }^(n/2) ≤ c
>
>
>
> ⇔ 1 / [1 + T²/(n-1)] ≤ c^(2/n)
>
>
>
> ⇔ 1 / c^(2/n) ≤ [1 + T²/(n-1)]
>
>
>
> ⇔ 1 / c^(2/n) - 1 ≤ T²/(n-1)
>
>
>
> ⇔ (n-1) [1 / c^(2/n) - 1] ≤ T²
>
>
>
> ⇔ √[(n-1) [1 / c^(2/n) - 1]] ≤ T
>
>
>
> Và như vậy, đặt vế trái là tL, thì H0L sẽ bị reject khi T ≥ tL này.
>
>
>
> Và cũng có nghĩa là, LST statistic hóa ra chính là Student's t statistic T(𝐗) = (X̄ - μ0) / (S/√n)
>
>
>
> như đã nói ở ví dụ 8.2.6

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú rất tốt khi chủ động tự chứng minh lại vì sao LRT một phía tương đương với One-sided Student's t-test thay vì chỉ chép lại kết quả. Chỉ có một vài nhầm lẫn nhỏ ở phần bình luận phụ (như gọi MLE của phương sai là unbiased) và một lỗi gõ công thức đảo nghịch tỉ số.
>
> **🟡 Minor issues**
>
> **1.** *"(σ²)^ = (1/n) Σi (xi - x̄)² (còn nhớ, nó là unbiased estimator của σ²)"*
>
> Ước lượng MLE (σ²)^ = (1/n)Σ(xi - x̄)² là ước lượng chệch (biased) vì có kỳ vọng bằng (n-1)/n σ². Ước lượng không chệch (unbiased) của phương sai là S² = 1/(n-1)Σ(xi - x̄)².
>
> **2.** *"⇔ [(σ²)^0 / (σ²)^]^(n/2) ≤ c"*
>
> Gõ nhầm thứ tự tử/mẫu so với dòng tính toán ngay phía trên (vốn là (σ²)^ / (σ²)^0). Rất may ở bước thế số ngay bên dưới bạn đã lấy đúng tỷ số nên không ảnh hưởng đến toàn bộ phép biến đổi tiếp theo.
>
>
> **✓ Strengths**
> - Tự lực biến đổi toàn diện từ tỷ số Likelihood Ratio sang Student's t statistic T thay vì chấp nhận công thức có sẵn.
> - Tách đúng điều kiện x̄ > μ0 kết hợp với T² ≥ c' để suy ra miền bác bỏ một phía T ≥ tL một cách chặt chẽ.
>
> **💡 Deeper notes**
> - Cần lưu ý thêm rằng ngưỡng tL được xác định theo mức ý nghĩa α dựa vào phân phối t của Student với n-1 bậc tự do dưới giả thuyết null tại biên μ = μ0.

**🔗 See also:** [Example 8.2.6 — derivation with nuisance parameter](#node-elajwsz) · [t distribution — motivation: estimating variance of the sample mean](./53_sampling_from_the_normal_distribution.md#node-153vzn2) · [Example 8.3.8 — evaluating size for union-intersection test](./83_methods_of_evaluating_test.md#node-aruspge) · [Example 8.3.22 — equivalence of two one-sided t-tests to LRT](./83_methods_of_evaluating_test.md#node-27dn67w) · [Theorem 11.2.6 — deriving the t-test via likelihood ratio test](./111_2_introduction_one_way_anova.md#node-gjyj05b)

<br>

<a id="node-qo5rly2"></a>

###### Example 8.2.8 — combining tests and LRT equivalence
<sub>Ví dụ 8.2.8 — kết hợp kiểm định và tương đương LRT</sub>

<p align="center"><kbd><img src="assets/iun2mtnwwf.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, xét hypothesis testing problem H0U: μ ≥ μ0 vs H1U: μ < μ0 hoàn toàn
> tương tự ta cũng sẽ ra test rule:
>
>
>
> reject H0U khi (X̄ - μ0) / (S/√n) ≤ tU.
>
>
>
> Như vậy còn nhớ note trước, ta đã hiểu rằng, với bài tóan mà H0 có thể thể
> hiện bởi intersection của các H0γ đơn giản hơn. Thì rule để reject H0 là bất
> kì H0_γ nào bị reject.
>
>
>
> Do đó, ở đây, rule để reject H0 là:
>
>
>
> H0L bị reject hoặc H0U bị reject
>
>
>
> ⇔  (X̄ - μ0) / (S/√n) ≥ tL hoặc (X̄ - μ0) / (S/√n) ≤ tU
>
>
>
> Để rồi giả sử tL = -tU
>
>
>
> Khi đó ta có rule để reject H0 là
>
>
>
> (X̄ - μ0) / (S/√n) ≤ -tL hoặc (X̄ - μ0) / (S/√n) ≥ tL
>
>
>
> ⇔ |X̄ - μ0| / (S/√n) ≥ tL
>
>
>
> CÓ NGHĨA LÀ, test statistic của bài toán gốc chính là |X̄ - μ0| / (S/√n)
>
>
>
> Và giáo sư nói, ta có thể chứng minh, NÓ CŨNG CHÍNH LÀ LRT STATISTIC
> CỦA BÀI TOÁN GỐC. Có nghĩa là ta sẽ không dùng intersection - unions (tức
> là xây dựng cái test dựa trên kĩ thuật union-intersection, gọi là UIT), mà 
> xây dựng LRT trực tiếp thì ta sẽ ra LRT statistic, và sẽ thấy nó chính là cái 
> trên |X̄ - μ0| / (S/√n))
>
>
>
> Và cái test này được gọi là **2-sided t test**.
>
>
>
> Có một điểm **cần nhắc lại / nhấn mạnh để hiểu rõ**:
>
>
>
> Nãy giờ là ta đang làm ra một cái gọi là Union Intersection Test, cho bài toán
> gốc. Mà nói vậy có nghĩa là ta xây dựng cái test cho bài toán gốc thông qua
> việc dùng test của hai bài toán đơn lẻ mà "kĩ thuật" UIT cho phép làm. 
>
>
>
> Nhưng thật ra nếu ta đi xây dựng LRT cho bài toán gốc, thì kết
> quả cũng ra giống vậy. (mình đã tự làm lại trong ví dụ 8.3.28, xem link)
>
>
>
> Vậy thì để ý thế này: Dùng kĩ thuật Union Intersection, để "hợp nhất" hai cái
> test của hai bài toán riêng lẻ. Thì mỗi cái đó là một cái one-side t test, và 
> bài toán kiểm định giả thuyết mà trong đó giả thuyết có cái dạng: H0: θ = θ0
> vs H1: θ < θ0 gọi là bài toán one-size test. 
>
>
>
> Còn trong bài toán mà giả thuyết có dạng H0: θ = θ0 vs H1: θ ≠ θ0 thì gọi là
> bài toán 2-sided test. 
>
>
>
> Như vậy mới nói là Union Intersection Test xây dựng bởi 2 cái one-sided t test
> thì chính là / equivalent với cái LRT của bài toán 2-sided test

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải trực quan, chính xác bản chất của Union-Intersection Test khi kết hợp hai kiểm định một phía để tạo thành two-sided t-test tương đương với LRT.
>
> **🟡 Minor issues**
>
> **1.** *"Để rồi giả sử tL = -tU"*
>
> Cần thêm điều kiện t_L = -t_U ≥ 0 để phép gộp hai bất đẳng thức thành giá trị tuyệt đối |X̄ - μ0| / (S/√n) ≥ t_L có nghĩa hoàn chỉnh.
>
> **2.** *"bài toán one-size test"*
>
> Lỗi gõ phím nhỏ (typo), chính xác là 'one-sided test'.
>
>
> **✓ Strengths**
> - Hiểu rất rõ nguyên lý của Union-Intersection Test (bác bỏ H0 khi bất kỳ H0 thành phần nào bị bác bỏ).
> - Kết nối chính xác giữa việc hợp nhất hai one-sided t-test thành two-sided t-test và sự tương đương của nó với LRT trực tiếp.
>
> **💡 Deeper notes**
> - Trong thực tế với kiểm định hai phía đối xứng ở mức ý nghĩa α, người ta thường chọn t_L = -t_U = t_{n-1, α/2} để xác suất sai lầm loại I được chia đều cho hai đuôi.

**🔗 See also:** [Example 8.3.8 — evaluating size for union-intersection test](./83_methods_of_evaluating_test.md#node-aruspge) · [Example 8.3.28 — computing two-sided p-value for normal mean](./83_methods_of_evaluating_test.md#node-yn1ggv1)

<br>

<a id="node-3ebhe5o"></a>

###### Intersection-union tests — definition and rejection region
<sub>Kiểm định giao-hợp — định nghĩa và miền bác bỏ</sub>

<p align="center"><kbd><img src="assets/mg005tnwby.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại chút, union-intersection method sẽ áp dụng khi Θ0 là intersect của
> Θ0_γ, để rồi, θ ∈ Θ0 = ∩{γ∈Γ} Θ0_γ ⇔ θ ∈ Θ0_γ ∀ γ ∈ Γ. 
> ⇨ muốn accept θ ∈ ∩{γ∈Γ} Θ0_γ thì chỉ khi tất cả các bài toán con đều 
> accept H0_γ: θ ∈ Θ0_γ.
>
>
>
> Và cũng đồng nghĩa: θ không thuộc Θ0 ⇔ θ không thuộc Θγ với γ nào đó. 
>
>
>
> ⇨ chỉ cần một trong số H0_γ: θ ∈ Θ0_γ bị reject, thì H0 sẽ bị reject,
> dẫn tới rejection rule (hypothesis testing rule của bài toán gốc là:
>
>
>
> Reject H0 nếu H0_γ bị reject với γ  nào đó trong Γ
>
>
>
> Và rejection region là union của các rejection region "con": U{γ∈Γ}{𝐱: T_γ(𝐱)
> ∈ Rγ}
>
>
>
> Thì tương tự, nếu như Θ0 là là union của Θ0_γ, Θ0 = U{γ∈Γ} thì để θ ∈ Θ0
> thì chỉ cần θ ∈ Θ0_γ với γ nào đó. Hay ngược lại, để kết luận θ không thuộc
> Θ0 thì phải kết luận θ không thuộc Θ0_γ với mọi γ. Do đó rejection rule của
> bài toán này là:
>
>
>
> reject H0: θ ∈ Θ0 khi reject H0_γ: θ ∈ Θ0_γ với mọi γ.
>
>
>
> Như vậy rejection region của bài toán sẽ là {x: T_γ(𝐱) ∈ Rγ ∀ γ}
>
>
>
> = ∩{γ∈Γ}{𝐱: T_γ(𝐱) > c}
>
>
>
> Và khi các rejection region của các bài toán con có dạng {𝐱: T_γ(𝐱) > c} thì
> ⇨ rejection của bài toán gốc sẽ là {𝐱: inf_γ ∈ Γ {T_γ(𝐱)} > c}

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác bản chất logic đối nghịch giữa phương pháp Union-Intersection và Intersection-Union. Lập luận bác bỏ giả thuyết gốc dựa trên các bài toán kiểm định con hoàn toàn chuẩn xác.
>
> **🟡 Minor issues**
>
> **1.** *"Θ0 = U{γ∈Γ}"*
>
> Lỗi gõ thiếu ký hiệu tập con Θ_γ (đúng ra là ⋃_{γ∈Γ} Θ_γ).
>
> **2.** *"= ∩{γ∈Γ}{𝐱: T_γ(𝐱) > c}"*
>
> Dòng này bị viết tắt/nhảy cóc trước khi nêu giả định rằng các miền bác bỏ thành phần có dạng {𝐱: T_γ(𝐱) ≥ c}, và dùng dấu '>' thay vì '≥' như trong giáo trình (dù về mặt bản chất kiểm định liên tục thì không làm thay đổi tư duy).
>
>
> **✓ Strengths**
> - Giải thích trực quan và chính xác logic mệnh đề: phủ định của hội là tuyển và ngược lại để xác định miền bác bỏ.
> - Hiểu đúng việc chuyển từ giao của các tập {T_γ(𝐱) ≥ c} sang thống kê infimum: inf T_γ(𝐱) ≥ c.
>
> **💡 Deeper notes**
> - Cần lưu ý thêm điều kiện hằng số ngưỡng c độc lập với γ (c independent of γ) thì mới gom gọn về dạng inf_{γ∈Γ} T_γ(X) ≥ c được.

<br>

<a id="node-x3ah7f9"></a>

###### Example 8.2.9 — problem statement
<sub>Ví dụ 8.2.9 — phát biểu bài toán</sub>

<p align="center"><kbd><img src="assets/96oh1s4y0r.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>


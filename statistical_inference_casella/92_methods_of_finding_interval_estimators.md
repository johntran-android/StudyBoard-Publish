# 9.2 Methods Of Finding Interval Estimators

📊 **Progress:** `52` Notes | `61` Screenshots | `16` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**53 note · 3 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

<details><summary>Bảng 53 note (bấm để mở)</summary>

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Introduction to interval estimation methods** · Mở đầu về các phương pháp ước lượng khoảng | |
| 1 | [Introduction — overview of interval estimation methods](#node-a31idqf)<br><sub>Mở đầu — tổng quan các phương pháp ước lượng khoảng</sub> |  |
| | **Theorem 9.2.2 — Inverting a test statistic** · Định lý 9.2.2 — Đảo ngược thống kê kiểm định | |
| 2 | [Theorem 9.2.2 — duality between testing and interval estimation](#node-qofmyhz)<br><sub>Định lý 9.2.2 — sự đối ngẫu giữa kiểm định và ước lượng khoảng</sub> | [▶ Video 1](https://www.youtube.com/watch?v=nC7WkJULeTs) · [▶ Video 2](https://www.youtube.com/watch?v=OcJDysX87L0)<br><sub>Đảo ngược test statistic — Statistical Inference - Casella</sub><br><sub>Cách đảo ngược acceptance region thành khoảng tin cậy cho μ?</sub> |
| 3 | [Theorem 9.2.2 — relationship between acceptance region and confidence set](#node-lyfpryv)<br><sub>Định lý 9.2.2 — mối liên hệ giữa miền chấp nhận và tập tin cậy</sub> |  |
| 4 | [Theorem 9.2.2 — graphical duality between A(θ) and C(x)](#node-zp0egnh)<br><sub>Định lý 9.2.2 — minh họa đồ thị đối ngẫu giữa A(θ) và C(x)</sub> |  |
| 5 | [Theorem 9.2.2 — geometric mapping between sample and parameter spaces](#node-cebe6p1)<br><sub>Định lý 9.2.2 — ánh xạ hình học giữa không gian mẫu và tham số</sub> |  |
| 6 | [Theorem 9.2.2 — statement: inverting level α acceptance regions](#node-v7ov102)<br><sub>Định lý 9.2.2 — phát biểu: đảo ngược miền chấp nhận mức α</sub> | [▶ Video 3](https://www.youtube.com/watch?v=DwlKo2-RcYc)<br><sub>Làm sao biến acceptance region A(θ0) thành confidence set C(X)?</sub> |
| 7 | [Theorem 9.2.2 — proof of confidence coefficient 1 - α](#node-4x9sjxz)<br><sub>Định lý 9.2.2 — chứng minh hệ số tin cậy 1 - α</sub> |  |
| 8 | [Theorem 9.2.2 — utility of test inversion for interval construction](#node-56k0gw3)<br><sub>Định lý 9.2.2 — tính hữu dụng của phép đảo kiểm định để dựng khoảng</sub> |  |
| 9 | [Theorem 9.2.2 — alternative hypotheses and shape of confidence sets](#node-y9cjzgq)<br><sub>Định lý 9.2.2 — giả thuyết đối và hình dạng của tập tin cậy</sub> |  |
| | **Example 9.2.3 — Inverting an LRT for exponential mean** · Ví dụ 9.2.3 — Đảo ngược LRT cho kỳ vọng phân phối mũ | |
| 10 | [Example 9.2.3 — deriving the LRT statistic for exponential mean](#node-jw4zng6)<br><sub>Ví dụ 9.2.3 — xây dựng thống kê LRT cho kỳ vọng phân phối mũ</sub> |  |
| 11 | [Example 9.2.3 — visualising acceptance region and confidence set](#node-ejlee85)<br><sub>Ví dụ 9.2.3 — trực quan hóa miền chấp nhận và khoảng tin cậy</sub> |  |
| 12 | [Example 9.2.3 — formulating the interval endpoints L and U](#node-9p7bal4)<br><sub>Ví dụ 9.2.3 — xác lập các cận khoảng tin cậy L và U</sub> |  |
| 13 | [Example 9.2.3 — general form of LRT confidence sets](#node-dscz8lz)<br><sub>Ví dụ 9.2.3 — dạng tổng quát của tập tin cậy từ LRT</sub> |  |
| 14 | [Example 9.2.3 — independence of threshold k' from parameter](#node-r96nyc1)<br><sub>Ví dụ 9.2.3 — sự độc lập của ngưỡng k' đối với tham số</sub> |  |
| | **Example 9.2.4 — Normal upper confidence bound** · Ví dụ 9.2.4 — Chặn trên tin cậy cho kỳ vọng chuẩn | |
| 15 | [Example 9.2.4 — motivation: upper bound via one-sided test inversion](#node-lw30f8x)<br><sub>Ví dụ 9.2.4 — động lực: chặn trên qua đảo ngược kiểm định một phía</sub> |  |
| 16 | [Example 9.2.4 — derivation of upper confidence bound for μ](#node-uohg28e)<br><sub>Ví dụ 9.2.4 — thiết lập chặn trên tin cậy cho μ</sub> |  |
| | **Example 9.2.5 — Binomial lower confidence bound** · Ví dụ 9.2.5 — Chặn dưới tin cậy cho tham số nhị thức | |
| 17 | [Example 9.2.5 — problem formulation: lower bound for binomial p](#node-xgaovbl)<br><sub>Ví dụ 9.2.5 — đặt bài toán: chặn dưới cho tham số p nhị thức</sub> |  |
| 18 | [Example 9.2.5 — UMP test based on sufficient statistic T](#node-lbufvmo)<br><sub>Ví dụ 9.2.5 — kiểm định UMP dựa trên thống kê đủ T</sub> |  |
| 19 | [Example 9.2.5 — determining threshold k(p0) for discrete distribution](#node-50n8cdi)<br><sub>Ví dụ 9.2.5 — xác định ngưỡng k(p0) cho phân phối rời rạc</sub> |  |
| 20 | [Example 9.2.5 — inverting the UMP test to obtain lower bound](#node-svku8eg)<br><sub>Ví dụ 9.2.5 — đảo ngược kiểm định UMP để nhận chặn dưới</sub> |  |
| | **Definition 9.2.6 — Pivotal quantities** · Định nghĩa 9.2.6 — Đại lượng then chốt | |
| 21 | [Definition 9.2.6 — motivation: coverage probability and interval estimation](#node-dgml8lx)<br><sub>Định nghĩa 9.2.6 — động lực: xác suất bao phủ và ước lượng khoảng</sub> |  |
| 22 | [Definition 9.2.6 — definition of pivotal quantity](#node-hi75sor)<br><sub>Định nghĩa 9.2.6 — định nghĩa đại lượng then chốt</sub> |  |
| 23 | [Definition 9.2.6 — pivots in location and scale families](#node-4msae59)<br><sub>Định nghĩa 9.2.6 — pivot trong các họ vị trí và tỉ lệ</sub> |  |
| 24 | [Definition 9.2.6 — pivot for exponential distribution](#node-47nzsh2)<br><sub>Định nghĩa 9.2.6 — pivot cho phân phối mũ</sub> |  |
| 25 | [Definition 9.2.6 — identifying pivots from the PDF structure](#node-ff32hql)<br><sub>Định nghĩa 9.2.6 — nhận diện pivot từ cấu trúc hàm mật độ PDF</sub> |  |
| 26 | [Definition 9.2.6 — general method for confidence sets from pivots](#node-33zn53r)<br><sub>Định nghĩa 9.2.6 — phương pháp tổng quát dựng tập tin cậy từ pivot</sub> |  |
| | **Examples 9.2.9 & 9.2.10 — Pivotal intervals for exponential and normal** · Ví dụ 9.2.9 & 9.2.10 — Khoảng tin cậy từ pivot cho phân phối mũ và chuẩn | |
| 27 | [Examples 9.2.9 & 9.2.10 — example 9.2.9: exponential mean CI via χ²](#node-hmy0ory)<br><sub>Ví dụ 9.2.9 & 9.2.10 — ví dụ 9.2.9: CI cho kỳ vọng mũ qua χ²</sub> |  |
| 28 | [Examples 9.2.9 & 9.2.10 — example 9.2.10: normal mean CI with known variance](#node-g9mg0da)<br><sub>Ví dụ 9.2.9 & 9.2.10 — ví dụ 9.2.10: CI cho kỳ vọng chuẩn khi biết phương sai</sub> |  |
| 29 | [Examples 9.2.9 & 9.2.10 — example 9.2.10: normal variance CI via χ²](#node-ek0kk9r)<br><sub>Ví dụ 9.2.9 & 9.2.10 — ví dụ 9.2.10: CI cho phương sai chuẩn qua χ²</sub> |  |
| | **Example 9.2.11 — Non-monotone pivots and Sterne's method** · Ví dụ 9.2.11 — Pivot không đơn điệu và phương pháp Sterne | |
| 30 | [Example 9.2.11 — monotonicity requirement for connected interval estimators](#node-viuegt2)<br><sub>Ví dụ 9.2.11 — yêu cầu tính đơn điệu để ước lượng khoảng liên tục</sub> |  |
| 31 | [Example 9.2.11 — sterne's method and non-monotone acceptance regions](#node-imd32vw)<br><sub>Ví dụ 9.2.11 — phương pháp Sterne và miền chấp nhận không đơn điệu</sub> |  |
| | **Theorem 9.2.12 & Example 9.2.13 — Pivoting a continuous CDF** · Định lý 9.2.12 & Ví dụ 9.2.13 — Đảo ngược CDF liên tục | |
| 32 | [Theorem 9.2.12 — probability integral transform as a uniform pivot](#node-d806mzg)<br><sub>Định lý 9.2.12 — biến đổi tích phân xác suất thành pivot đều</sub> |  |
| 33 | [Theorem 9.2.12 — acceptance region and confidence set from CDF pivot](#node-s0xbsjo)<br><sub>Định lý 9.2.12 — miền chấp nhận và tập tin cậy từ pivot CDF</sub> |  |
| 34 | [Theorem 9.2.12 — statement: inverting continuous CDF to find bounds](#node-9rq2i5l)<br><sub>Định lý 9.2.12 — phát biểu: đảo ngược CDF liên tục tìm các cận</sub> |  |
| 35 | [Theorem 9.2.12 — monotonicity and interval form derivation](#node-mg4nskf)<br><sub>Định lý 9.2.12 — tính đơn điệu và thiết lập dạng khoảng tin cậy</sub> |  |
| 36 | [Theorem 9.2.12 — example 9.2.13: location exponential parameter CI](#node-zex540f)<br><sub>Định lý 9.2.12 — ví dụ 9.2.13: CI cho tham số vị trí phân phối mũ</sub> |  |
| 37 | [Theorem 9.2.12 — numerical inversion of CDF equations](#node-4qv2i8o)<br><sub>Định lý 9.2.12 — giải số các phương trình đảo ngược CDF</sub> |  |
| | **Theorem 9.2.14 & Example 9.2.15 — Pivoting a discrete CDF** · Định lý 9.2.14 & Ví dụ 9.2.15 — Đảo ngược CDF rời rạc | |
| 38 | [Theorem 9.2.14 — inverting discrete CDFs via stochastic ordering](#node-96jhc8n)<br><sub>Định lý 9.2.14 — đảo ngược CDF rời rạc qua thứ tự ngẫu nhiên</sub> |  |
| 39 | [Theorem 9.2.14 — example 9.2.15: setting up Poisson parameter CI](#node-z5eytsr)<br><sub>Định lý 9.2.14 — ví dụ 9.2.15: thiết lập CI cho tham số Poisson</sub> |  |
| 40 | [Theorem 9.2.14 — example 9.2.15: connecting Poisson CDF to χ²](#node-s6r23qr)<br><sub>Định lý 9.2.14 — ví dụ 9.2.15: liên hệ CDF Poisson với χ²</sub> |  |
| 41 | [Theorem 9.2.14 — example 9.2.15: numerical calculation of Poisson interval](#node-p5oozlt)<br><sub>Định lý 9.2.14 — ví dụ 9.2.15: tính toán số cho khoảng tin cậy Poisson</sub> |  |
| | **Bayesian intervals and Example 9.2.16** · Khoảng Bayes và Ví dụ 9.2.16 | |
| 42 | [Bayesian intervals — frequentist vs Bayesian interpretation of intervals](#node-n5w17cn)<br><sub>Khoảng Bayes — so sánh cách diễn giải khoảng theo cổ điển và Bayes</sub> |  |
| 43 | [Bayesian intervals — posterior distribution and credible set definition](#node-1agxnpl)<br><sub>Khoảng Bayes — định nghĩa phân phối hậu nghiệm và tập đáng tin</sub> |  |
| 44 | [Bayesian intervals — example 9.2.16: poisson posterior with Gamma prior](#node-ahces3c)<br><sub>Khoảng Bayes — ví dụ 9.2.16: hậu nghiệm Poisson với tiên nghiệm Gamma</sub> |  |
| 45 | [Bayesian intervals — example 9.2.16: credible vs confidence interval](#node-fo5vh2r)<br><sub>Khoảng Bayes — ví dụ 9.2.16: so sánh khoảng đáng tin và khoảng tin cậy</sub> |  |
| | **Evaluating coverage vs credible probability** · Đánh giá xác suất bao phủ so với xác suất đáng tin | |
| 46 | [Coverage vs credible probability — distinct mathematical definitions](#node-kdyn56v)<br><sub>Bao phủ vs đáng tin — các định nghĩa toán học phân biệt</sub> |  |
| 47 | [Coverage vs credible probability — credible probability of Poisson confidence interval](#node-m77g4jo)<br><sub>Bao phủ vs đáng tin — xác suất đáng tin của khoảng tin cậy Poisson</sub> |  |
| 48 | [Coverage vs credible probability — visual comparison of probability curves](#node-h01qtjd)<br><sub>Bao phủ vs đáng tin — so sánh trực quan các đường xác suất</sub> |  |
| 49 | [Coverage vs credible probability — pitfalls of cross-evaluating interval criteria](#node-695tsck)<br><sub>Bao phủ vs đáng tin — sai lầm khi đánh giá chéo tiêu chí khoảng</sub> |  |
| | **Example 9.2.17 — Cross-evaluation in normal model** · Ví dụ 9.2.17 — Đánh giá chéo trong mô hình chuẩn | |
| 50 | [Example 9.2.17 — posterior distribution for normal mean](#node-s6b012i)<br><sub>Ví dụ 9.2.17 — phân phối hậu nghiệm cho kỳ vọng chuẩn</sub> |  |
| 51 | [Example 9.2.17 — derivation of normal credible interval](#node-p26ry6u)<br><sub>Ví dụ 9.2.17 — thiết lập khoảng đáng tin chuẩn</sub> |  |
| 52 | [Example 9.2.17 — coverage probability of normal credible interval](#node-7bzqqs2)<br><sub>Ví dụ 9.2.17 — xác suất bao phủ của khoảng đáng tin chuẩn</sub> |  |
| 53 | [Example 9.2.17 — credible probability of frequentist normal confidence interval](#node-nyh5c4k)<br><sub>Ví dụ 9.2.17 — xác suất đáng tin của khoảng tin cậy chuẩn cổ điển</sub> |  |

</details>

---

<a id="node-7s1kn1j"></a>

<br>

<a id="node-a31idqf"></a>

## Introduction — overview of interval estimation methods
<sub>Mở đầu — tổng quan các phương pháp ước lượng khoảng</sub>

<p align="center"><kbd><img src="assets/v7wrdgaobe.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này ta sẽ học 4 phương pháp để tìm / xây dựng một interval estimator
> giáo sư nói rằng tuy trông có vẻ là 4 phương pháp khác nhau nhưng thực ra
> cách triển khai đều giống: dựa trên chiến lược ĐẢO NGƯỢC MỘT TEST
> STATISTIC. Chỉ có cái cuối, Bayesian intervals thì hơi khác

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất tốt ý chính của đoạn giới thiệu: các phương pháp tìm khoảng ước lượng trong phần này về bản chất đều quy về việc đảo ngược kiểm định thống kê (inverting a test statistic), ngoại trừ phương pháp Bayes.
>
> **🟡 Minor issues**
>
> **1.** *"Chỉ có cái cuối, Bayesian intervals thì hơi khác"*
>
> Cách diễn đạt 'hơi khác' làm giảm nhẹ sự khác biệt bản chất: khoảng Bayesian sử dụng phân phối hậu nghiệm (posterior distribution) để xây dựng credible interval, đây là một hướng tiếp cận và triết lý hoàn toàn khác biệt chứ không phải chỉ là biến thể 'hơi khác' của việc đảo ngược kiểm định.
>
>
> **✓ Strengths**
> - Nắm bắt chính xác thông điệp cốt lõi của tác giả: bề ngoài có nhiều phương pháp nhưng về mặt thao tác đều dựa trên việc đảo ngược thống kê kiểm định.
> - Nhận diện được ngoại lệ quan trọng là phương pháp Bayesian.
>
> **💡 Deeper notes**
> - Ba tiểu mục đầu tiên (Inverting a Test Statistic, Pivotal Quantities, Pivoting CDFs) thực chất có mối liên hệ mật thiết và đều thuộc trường phái Frequentist thông qua việc đảo ngược miền bác bỏ/kiểm định; trong khi Bayesian Interval tiếp cận theo trường phái Bayes với tham số được coi là biến ngẫu nhiên.

<br>

<a id="node-qofmyhz"></a>

### Theorem 9.2.2 — duality between testing and interval estimation
<sub>Định lý 9.2.2 — sự đối ngẫu giữa kiểm định và ước lượng khoảng</sub>

> ▶ **Video 1–2/3** bắt đầu ở note này (note 2/53) · [Video 3 ↓](#node-v7ov102) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/0o3u5mj02gpn.png" width="80%"></kbd></p>

> [!NOTE]
> Chiến lược đầu tiên: Đảo ngược một test statistic. Mở đầu gs nói có một sự **TƯƠNG ỨNG RẤT MẠNH GIỮA MỘT HYPOTHESIS TESTING** và **INTERVAL ESTIMATION**. Thậm chí ta có thể nói rằng, nói chung, **MỌI CONFIDENCE SET**đều tương ứng với một **TEST** và ngược lại.
>
>
>
> Có lẽ nên ôn một tí những định nghĩa hôm qua đã học: Đầu tiên, bài toán interval estimation là gì? Bắt đầu với việc nhớ lại trong point estimation, ta sẽ thực hiện một inference bằng cách đưa ra một point estimate cho giá trị của θ. Với bài toán hypothesis testing thì một inference là một kết luận / nhận định là θ nằm ở Θ0 hay Θ0c. Vậy thì với interval estimation, một inference là việc ta đưa ra nhận định rằng θ NẰM TRONG một tập C(𝐱). Do đó, so với point estimation thì inference của bài toán interval estimation hi sinh sự chính xác, nhưng bù lại, có được một cái mà point estimation không có: khả năng đánh giá mức độ tự tin về inference. Vì so với P\_θ(W(𝐗) = θ) = 0, thì P\_θ(C(𝐗) chứa θ) sẽ dương.
>
>
>
> Thế thì thật ra ở dạng khái quát thì phải gọi là bài toán set estimation mới đúng. nhưng phần lớn thời gian ta sẽ deal với θ ∈ R, nên C(𝐗) khi đó trở thành một interval \[L(𝐗), U(𝐗)\], gọi là random interval, dẫn đến cái tên interval estimation.
>
>
>
> Như vậy, định nghĩa chính thức của một interval estimatior chính là một random interval \[L(𝐗), U(𝐗)\], mà một khi quan sát được giá trị của 𝐗 = 𝐱, ta sẽ xác lập được một inference: θ ∈ \[L(𝐱), U(𝐱)\] (y như khi trong bài toán point estimation, khi quan sát được 𝐗 = 𝐱, thì ta sẽ xác lập một inference θ^ = W(𝐱), với W là point estimator, hoặc trong bài toán hypothesis testing thì khi thấy 𝐗 = 𝐱, sẽ xác lập inference là 𝐗 ∈ R / reject H0 hay không).
>
>
>
> Qua đó cũng thấy sự giống nhau của interval estimation và hypothesis testing: Trong hypothesis testing, cái rejection region đã được xác lập sẵn, {𝐱 ∈ R: T(𝐗) khiến reject H0} để rồi khi quan sát 𝐗 = 𝐱 lập tức inference được thiết lập: reject H0 (θ ∈ Θ0) nếu 𝐱 ∈ R hay accept H0 Còn với interval estimation, khi quan sát 𝐗 = 𝐱, thì C(𝐱) mới được hình thành, và inference được thiết lập: θ ∈ C(𝐱)
>
>
>
> Tiếp, xét cái xác suất P\_θ(L(𝐗) ≤ θ ≤ U(𝐗)), thì cái này được gọi là **COVERAGE PROBABILITY**, nó là hàm theo θ, giúp đánh giá mức tự tin của một interval estimation, tương tự như power của một test (nhớ lại β(θ) = P\_θ(𝐗 ∈ R), giúp đánh giá xác suất làm đúng việc accept H1 khi θ ∈ Θ0c của test)
>
>
>
> Và nếu lấy minimum: inf\_θ∈Θ P\_θ(L(𝐗) ≤ θ ≤ U(𝐗)) thì ta sẽ có một hàm không phụ thuộc θ nữa, gọi là **CONFIDENCE COEFFICIENT** Để rồi nếu ta có giá trị của cái này, ví dụ 1 - α thì ta gọi nó (cái interval estimator) là một 1 - α confidence set.
>
>
>
> ====
>
>
>
> Thế thì ở ví dụ này, cho X1,...Xn là iid normal(μ, σ²) và xem xét test giữa H0: μ = μ0 vs H1: μ ≠ μ0 Với một fixed α level thì gs nói cái test mà reasonable nhất, mà quả thật nó chính là cái **most power unbiased test** chính là cái này: reject H0 nếu |X̄ - μ0| &gt; z\_α/2 (σ/√n).
>
>
>
> Dừng lại một tí:
>
>
>
> Most power test là ý nói uniformly most powerful test UMP:
>
>
>
> Theo định nghĩa, là test mà β của nó lớn hơn mọi β của các test khác tại θ bất kì thuộc Θ0c
>
>
>
> Còn unbiased, theo định nghĩa là test mà β(θ') ≥ β(θ'') với mọi θ' ∈ Θ0c và θ'' ∈ Θ0
>
>
>
> Nên xét ta sẽ đi tìm trong mọi unbiased test, cái nào là UMP thì ta sẽ có most powerful unbiased test.
>
>
>
> Tiếp, có thể dễ hiểu rằng với cái test có rule reject H0 khi |X̄ - μ0| &gt; z\_α/2 σ/√n thì nó sẽ accept H0 khi |X̄ - μ0| ≤ z\_α/2 (σ/√n)
>
>
>
> ⇔ -z\_α/2 σ/√n ≤ X̄ - μ0 ≤ z\_α/2 σ/√n
>
>
>
> ⇔ μ0 ≤ X̄ + z\_α/2 σ/√n & X̄ - z\_α/2 σ/√n ≤ μ0
>
>
>
> ⇔ X̄ - z\_α/2 σ/√n ≤ μ0 ≤ X̄ + z\_α/2 σ/√n
>
>
>
> Tiếp, đây là size α test, còn nhớ, theo định nghĩa: tức là sup\_θ∈Θ0 P(𝐗 ∈ R) = α
>
>
>
> P\_θ(𝐗 ∈ R), R = {𝐱 ∈ 𝒳: reject H0 cũng là |X̄(𝐱) - μ0| ≤ z\_α/2 (σ/√n)}
>
>
>
> ⇔ sup\_μ=μ0 P\_μ,σ²(reject H0) = α
>
>
>
> ⇔ P\_μ0,σ²(reject H0) = α
>
>
>
> ⇔ P\_μ0,σ²(accept H0) = 1 - α
>
>
>
> ⇔ P\_μ0,σ²(X̄ - z\_α/2 σ/√n ≤ μ0 ≤ X̄ + z\_α/2 σ/√n) = 1 - α
>
>
>
> Tiếp, vì cái này đúng với mọi μ0: Dễ hiểu, vì lập luận trên không ràng buộc gì với μ0 cả. Nên ta có:
>
>
>
> P\_μ,σ²(X̄ - z\_α/2 σ/√n ≤ μ ≤ X̄ + z\_α/2 σ/√n) = 1 - α ∀μ ∈ R
>
>
>
> Tới đây ta có gì? Chính là một interval estimator \[L(𝐗), U(𝐗)\] với L(𝐗) = X̄ - z\_α/2 σ/√n và U(𝐗) = X̄ + z\_α/2 σ/√n. Và coverage probability là 1 - α, và cũng là confidence coefficient vì inf\_μ P(1 - α) = 1 - α
>
>
>
> Vậy ta đã có một **1 - α confidence interval** (hay 1 - α interval estimator) được xây dựng đơn giản chỉ bằng cách đảo ngược một hypothesis test

📹 Video 1: [Đảo ngược test statistic — Statistical Inference - Casella](https://www.youtube.com/watch?v=nC7WkJULeTs)

📹 Video 2: [Cách đảo ngược acceptance region thành khoảng tin cậy cho μ?](https://www.youtube.com/watch?v=OcJDysX87L0)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc bản chất mối liên hệ giữa hypothesis testing và confidence interval qua việc đảo ngược acceptance region. Chỉ có vài lỗi ký hiệu nhỏ không làm ảnh hưởng đến bản chất.
>
> **🟡 Minor issues**
>
> **1.** *"P_μ0,σ²(Xbar - z_α/2 σ/√n ≤ μ ≤ Xbar + z_α/2 σ/√n) = 1 - α ∀μ ∈ R"*
>
> Lỗi ký hiệu nhỏ ở chỉ số dưới (subscript): khi đã thay giá trị cụ thể μ0 thành tham số tổng quát μ trong biểu thức, chỉ số dưới của xác suất phải đổi thành P_μ,σ² thay vì vẫn giữ P_μ0,σ² như sách giáo khoa ghi P_μ(...).
>
> **2.** *"sup_θ∈Θ0 (X ∈ R) = α"*
>
> Viết thiếu ký hiệu xác suất P_θ, biểu thức chính xác là sup_{θ ∈ Θ0} P_θ(X ∈ R) = α.
>
>
> **✓ Strengths**
> - Hệ thống hóa rất mạch lạc các khái niệm nền tảng từ point estimation, hypothesis testing đến interval estimation.
> - Nắm vững và diễn giải chính xác vai trò của coverage probability và confidence coefficient.
> - Tự đào sâu và nhắc lại chuẩn xác định nghĩa của UMP test và unbiased test trước khi bước vào chi tiết bài toán.
> - Các bước biến đổi đại số từ acceptance region sang khoảng tin cậy của μ0 được trình bày rất rõ ràng, chuẩn xác.
>
> **💡 Deeper notes**
> - Nhận xét P_θ(W(X) = θ) = 0 chủ yếu đúng với các phân phối liên tục; với các phân phối rời rạc thì xác suất ước lượng điểm trùng chính xác giá trị tham số vẫn có thể dương.
> - Trong ví dụ này, giả định phương sai σ² đã biết trước đóng vai trò then chốt để test statistic tuân theo phân phối chuẩn tắc Z thay vì phân phối Student's t.

**🔗 See also:** [Definition 8.3.7 — definition of an unbiased test](./83_methods_of_evaluating_test.md#node-21ae20z)

<br>

<a id="node-lyfpryv"></a>

#### Theorem 9.2.2 — relationship between acceptance region and confidence set
<sub>Định lý 9.2.2 — mối liên hệ giữa miền chấp nhận và tập tin cậy</sub>

<p align="center"><kbd><img src="assets/mp26tuq106.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/stb9e0mquc.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu đại khái là gs nói về mối liên hệ giữa acceptance region trong hypothesis test và confidence interval trong interval estimation,
>
>
>
> Với bài toán test giữa H0: θ ∈ Θ0 vs H1: θ ∈ Θ0c, như đã biết, rejection region R = {𝐱: reject H0} mà trong ví dụ vừa rồi là R = {**x:** |x̄ - μ0| &gt; z\_α/2 σ/√n}
>
>
>
> ⇒ Acceptance region = {𝐱: |x̄  - μ0| ≤ z\_α/2 σ/√n
>
>
>
> = {𝐱: |x̄ - μ0| ≤ z\_α/2 σ/√n}
>
>
>
> = {𝐱: -z\_α/2 σ/√n ≤ x̄ - μ0 ≤ z\_α/2 σ/√n}
>
>
>
> Đặt kí hiệu nó là A(μ0)
>
>
>
> Thì dĩ nhiên đây là subset trong sample space 𝓧.
>
>
>
> Còn trong interval estimation, thì confidence set là:
>
>
>
> C(𝐱) = {μ: x̄ - z\_α/2 σ/√n ≤ μ ≤ x̄ + z\_α/2 σ/√n}
>
>
>
> Và hai tập này kết nối với nhau qua quan hệ:
>
>
>
> 𝐱 ∈ A(μ0) ⇔ μ0 ∈ C(𝐱)
>
>
>
> Để rồi đại khái là sau khi đã thiết lập một cái test nào đó ví dụ cái test tốt nhất rồi, nó sẽ cho phép ta:
>
>
>
> Trong bài toán testing: ta giữ cố định parameter θ và đặt vấn đề là "𝐱 bằng bao nhiêu thì sẽ phù hợp với θ đó" (thấy 𝐱 bằng bao nhiêu thì ta sẽ accept θ đó, ám chỉ acceptance region)
>
>
>
> Còn trong bài toán interval estimation: ta giữ cố định 𝐱, và đặt câu hỏi là θ nào phù hợp nhất với (giá trị quan sát thấy) của 𝐱 đó
>
>
>
> Ví dụ minh họa trong hình:
>
>
>
> Sử dụng cái most reasonable test (most power unbiased test rule) giúp thiết lập ra rejection / acceptance region
>
>
>
> Thì kiểu như nếu ta **cá cược rằng μ = μ0**, thì sẽ thiết lập đoạn A(μ0) là vùng mà **nếu sau này ta quan sát** được 𝐗 = 𝐱 **nằm trong này thì sẽ giúp kết luận mình đúng: accept μ = μ0** (accept H0 trong bài toán hypothesis test)
>
>
>
> Còn nếu ta làm ngược lại, **dựa quan sát thấy** 𝐗 = 𝐱\*, để có x̄\*, thì cái rule này sẽ **giúp xác lập** C(𝐱\*) (hay C(x̄\*) cũng được)sẽ là **khoảng phù hợp mà ta cho rằng nhất định μ phải nằm trong đó**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải rất chuẩn xác bản chất đối ngẫu (duality) giữa acceptance region và confidence interval. Chỉ có một điểm diễn đạt chưa chặt chẽ về mặt xác suất khi cho rằng tham số 'nhất định phải nằm trong đó'.
>
> **🟡 Minor issues**
>
> **1.** *"khoảng phù hợp mà ta cho rằng nhất định μ phải nằm trong đó"*
>
> Cách dùng từ 'nhất định μ phải nằm trong đó' dễ gây ngộ nhận là khoảng tin cậy đảm bảo chắc chắn 100% chứa μ. Về mặt bản chất thống kê tần suất, khoảng tin cậy được xây dựng với độ tin cậy 1 - α, nghĩa là vẫn có xác suất α tham số thực rơi ra ngoài khoảng.
>
>
> **✓ Strengths**
> - Hiểu chính xác không gian của hai tập hợp: acceptance region thuộc sample space, còn confidence set thuộc parameter space.
> - Nắm chuẩn xác mối liên hệ tương đương x ∈ A(μ0) ⇔ μ0 ∈ C(x).
> - Diễn đạt rất trực quan và đúng bản chất hai góc nhìn: kiểm định cố định tham số để tìm mẫu phù hợp, ước lượng khoảng cố định mẫu để tìm các giá trị tham số hợp lý.
>
> **💡 Deeper notes**
> - Khái niệm 'accept H0' trong thống kê hiện đại thường được phát biểu thận trọng hơn là 'fail to reject H0' (chưa đủ bằng chứng để bác bỏ), vì việc mẫu rơi vào A(μ0) chỉ phản ánh dữ liệu nhất quán với μ0 chứ không chứng minh μ = μ0 là sự thật tuyệt đối.

<br>

<a id="node-zp0egnh"></a>

##### Theorem 9.2.2 — graphical duality between A(θ) and C(x)
<sub>Định lý 9.2.2 — minh họa đồ thị đối ngẫu giữa A(θ) và C(x)</sub>

<p align="center"><kbd><img src="assets/kxzwt8c3qxq.png" width="80%"></kbd></p>

> [!NOTE]
> Hình này rất quan trọng giúp hiểu:
>
>
>
> Luồng màu xanh dương:
>
>
>
> i) Quan sát thấy 𝐗 = 𝐱\* (và→ X̄ = x̄\*) thì cái test rule của umpu test sẽ giúp kết luận C(x̄) có thể bao phủ μ với độ tin cậy 1-α
>
>
>
> ii) Còn muốn kết luận μ = μ0, thì phải quan sát thấy x̄ nằm trong đoạn này A(μ0)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn bản chất tính đối ngẫu (duality) giữa miền chấp nhận của kiểm định giả thuyết (lát cắt dọc) và khoảng tin cậy (lát cắt ngang).
>
> **🟡 Minor issues**
>
> **1.** *"Còn muốn kết luận μ = μ0, thì phải quan sát thấy xbar nằm trong đoạn này A(μ0)"*
>
> Về mặt thuật ngữ thống kê chính xác, khi xbar rơi vào miền chấp nhận A(μ0), ta kết luận là 'chưa có đủ bằng chứng để bác bỏ H0: μ = μ0' (fail to reject H0), chứ không khẳng định tuyệt đối hay chứng minh được μ = μ0.
>
>
> **✓ Strengths**
> - Hiểu chính xác cơ chế đảo kiểm định (inverting a test): cố định xbar quan sát được để suy ra khoảng tin cậy C(xbar) cho μ theo trục ngang.
> - Hiểu đúng vai trò của lát cắt dọc A(μ0) là miền chấp nhận tương ứng với một giả thuyết cụ thể μ0.
>
> **💡 Deeper notes**
> - Khoảng tin cậy tương ứng thu được từ việc đảo họ kiểm định UMPU (Uniformly Most Powerful Unbiased) hai phía này chính là khoảng tin cậy UMAU (Uniformly Most Accurate Unbiased) mức 1 - α.

<br>

<a id="node-cebe6p1"></a>

###### Theorem 9.2.2 — geometric mapping between sample and parameter spaces
<sub>Định lý 9.2.2 — ánh xạ hình học giữa không gian mẫu và tham số</sub>

<p align="center"><kbd><img src="assets/amz16d0vxro.png" width="80%"></kbd></p>

> [!NOTE]
> Màu xanh: lấy 𝐱 cụ thể nào đó. gom hết các ông θ0 ∈ θ có A(θ0) chứa 𝐱, tạo thành C(𝐱)
>
>
>
> Màu đỏ: lấy θ0 gom hết các ông 𝐱 ∈ 𝐗 mà C(𝐱) chứa θ0, đặt là A(θ0)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú giải thích rất chính xác và trực quan mối quan hệ đối ngẫu (test inversion) giữa miền chấp nhận $A(\theta_0)$ và khoảng tin cậy $C(x)$ thông qua hai lát cắt ngang và dọc trên đồ thị.
>
> **✓ Strengths**
> - Hiểu chính xác bản chất đối ngẫu hai chiều: $C(x) = \{\theta_0: x \in A(\theta_0)\}$ (lát cắt ngang) và $A(\theta_0) = \{x: \theta_0 \in C(x)\}$ (lát cắt dọc).
> - Đối chiếu màu sắc trực quan tương ứng chuẩn xác với các lát cắt hình học trên đồ thị.
>
> **💡 Deeper notes**
> - Trên hình viết tay có chỗ ghi nhầm ký hiệu thuộc $\in$ ngược chiều (như $A(\theta_0) \in x$ hoặc $C(x) \in \theta_0$), chuẩn ký hiệu tập hợp nên là $x \in A(\theta_0)$ (hoặc $A(\theta_0) \ni x$) và $\theta_0 \in C(x)$.

**🔗 See also:** [Score intervals — definition and asymptotic normality](./104_interval_estimation.md#node-k8b5j5h)

<br>

<a id="node-v7ov102"></a>

###### Theorem 9.2.2 — statement: inverting level α acceptance regions
<sub>Định lý 9.2.2 — phát biểu: đảo ngược miền chấp nhận mức α</sub>

> ▶ **Video 3/3** bắt đầu ở note này (note 6/53) · [↑ Video 1](#node-qofmyhz) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/07qhdsbr6ae.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem 9.2.2 này sẽ chính thức tuyên bố quan hệ này: Hiểu đại khái cái theorem này như sau:
>
>
>
> Đầu tiên, nó nói nếu như ta xét tập A(θ0) là acceptance region, (đương nhiên, nó là tập chứa 𝐱) của một bài toán kiểm định H0: θ=θ0, và cái test tạo acceptance region này có level α.
>
>
>
> VÀ, **QUAN TRỌNG LÀ: TA CÓ ĐIỀU NÀY VỚI MỖI θ0 TRONG Θ!** (cái chữ For each này cực quan trọng)
>
>
>
> Thì ta có thể dùng nó để tạo một confidence set C(𝐗) có coefficient 1-α bằng cách như sau:
>
>
>
> Xây dựng một hàm tập: 𝐱 → tập C(𝐱) chứa các θ0 mà tập A(θ0) của nó có chứa 𝐱. Nói bằng lời, cái hàm hàm này nhận vào 𝐱,rồi bên trong gom các θ0 mà A(θ0) chứa 𝐱 lại, và trả cái tập đó ra. Thì với cái hàm tập C(𝐱) này, áp nó lên random sample 𝐗, ta sẽ có một RANDOM SET C(𝐗). Và, đây chính là một confidence set có confidence coefficient 1 - α (theo định nghĩa, interval estimator, hay confidence set về bản chất chỉ là một random interval hay khái quát hơn là random set)
>
>
>
> ---
>
>
>
> Ở chiều ngược lại, nó nói, nếu ta có một confidence set C(𝐗) (mà bản chất như vừa nói, chỉ là một random set, define bởi một hàm tập - set function c(𝐱) áp lên random variable 𝐗) có coefficient 1-α. Thì theorem này nói rằng ta có thể dùng nó để mà xây dựng một test cho bài toán kiểm định H0: θ = θ0 có level α. Làm như sau: Ta sẽ dùng cái hàm tập này, để tạo một tập như sau: gom các 𝐱 mà C(x) chứa θ0, thành tập kí hiệu là A(θ0), thì cái tập này chính là acceptance region của cái test đang cần, dĩ nhiên đồng nghĩa đã định ra cái test đó.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=DwlKo2-RcYc)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú giải thích rất xuất sắc, nắm trọn vẹn bản chất hai chiều của Định lý 9.2.2 về mối tương quan giữa miền chấp nhận (acceptance region) và tập tin cậy (confidence set).
>
> **✓ Strengths**
> - Nhận thức rất chính xác tầm quan trọng của điều kiện 'với mỗi θ0' để có thể gom thành tập C(x).
> - Phân biệt rành mạch giữa tập giá trị quan sát C(x) và tập ngẫu nhiên C(X).
> - Diễn giải trực quan và chính xác phép nghịch đảo x ∈ A(θ0) tương đương θ0 ∈ C(x) ở cả hai chiều.
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ chặt chẽ trong giáo trình (Casella & Berger): test có 'level α' (nghĩa là xác suất bác bỏ sai ≤ α) sẽ tạo ra '1 - α confidence set' (xác suất bao phủ ≥ 1 - α). Nếu test có đúng 'size α' thì confidence coefficient mới đạt chính xác bằng 1 - α.

**🔗 See also:** [Inference for β — confidence interval construction for slope](./113_simple_linear_regression.md#node-ph4z8v7)

<br>

<a id="node-4x9sjxz"></a>

###### Theorem 9.2.2 — proof of confidence coefficient 1 - α
<sub>Định lý 9.2.2 — chứng minh hệ số tin cậy 1 - α</sub>

<p align="center"><kbd><img src="assets/ete1jab3xe5.png" width="80%"></kbd></p>

> [!NOTE]
> Phần chứng minh:
>
>
>
> Nhớ rằng điều kiện là VỚI MỖI θ0 ∈ Θ, TA SẼ CÓ MỘT BÀI TOÁN (H0: θ = θ0 vs H1: θ ≠ θ0), VÀ ĐỀU CÓ MỘT PHÉP KIỂM ĐỊNH LEVEL α
>
>
>
> Xét một θ0 cụ thể và 1 bài toán kiểm định cụ thể
>
>
>
> i) Ý đầu tiên nói nếu ta có A(θ0) là một tập acceptance region (của một test) có level α cho bài toán kiểm tra H0: θ = θ0, thì ta sẽ có thể xây dựng một confidence set có coefficient 1 - α bằng cách như sau: Tạo hàm tập nhận vào một giá trị 𝐱, trả ra tập như sau: Xem trong các θ0 ∈ Θ, cái nào có A(θ0) chứa 𝐱, thì gom lại thành tập C(𝐱) = {θ0 ∈ Θ: 𝐱 ∈A(θ0)}. Khi đó áp cái hàm này lên 𝐗, sẽ cho ta một random set, hay random interval, là nó chính là một confidence set có confidence coefficient = 1-α:
>
>
>
> Vậy đầu tiên ta có level α test nên gọi R(θ0) = cũng là complement của A(θ0) là rejection region của bài toán này, ta có: 
>
>
>
> sup\_θ∈Θ0 P\_θ(𝐗 ∈ R(θ0)) ≤ α.
>
>
>
> ⇔ P\_θ0(𝐗 ∈ R(θ0)) ≤ α.
>
>
>
> ⇔ 1 - P\_θ0(𝐗 ∈ A(θ0)) ≤ α
>
>
>
> ⇔ 1 - α ≤ P\_θ0(𝐗 ∈ A(θ0))
>
>
>
> ---
>
>
>
> Tiếp theo gọi C(𝐱) = {θ ∈ Θ: A(θ) chứa 𝐱}
>
>
>
> Ví von cho dễ hiểu: C(𝐱) là tập các cô θ mà thằng 𝐱 thích. Và A(θ) là tập các anh 𝐱 thích cô này. Thì đương nhiên ta sẽ có quan hệ: Anh 𝐱 thuộc tập A(θ) (tức anh 𝐱 thích cô θ) đương nhiên cô θ phải thuộc tập C(𝐱) (tức cô θ nằm trong list anh 𝐱 để ý). Và đây là một quan hệ logic đúng với mọi anh 𝐱 cụ thể và cô θ cụ thể.
>
>
>
> Do đó, xét cô θ0: thì một anh 𝐱 thích cô θ0: 𝐱 ∈ A(θ0) thì dĩ nhiên cô θ0 thuộc danh sách các cô mà anh 𝐱 thích: θ0 ∈ C(𝐱). (và ngược lại) 
>
>
>
> Vậy θ0 ∈ C(𝐱) ⇔ 𝐱 ∈ A(θ0)
>
>
>
> Nên thay 𝐱 bởi 𝐗 ta có hai event tương đương: θ0 ∈ C(𝐗) ⇔ 𝐗 ∈ A(θ0)
>
>
>
> ---
>
>
>
> Nếu lập luận về bản chất để thấy rõ ý trên thì như sau: 
>
>
>
> Rồi, vậy giờ xét P\_θ0(𝐗 ∈ A(θ0)), về bản chất nó là cái gì:
>
>
>
> theo lí thuyết xác suất, nó chính là: P\_θ0({s ∈ Ω: 𝐗(s) ∈ A(θ0)})
>
>
>
> = P\_θ0({𝐱 ∈ range 𝐗: 𝐱 ∈ A(θ0)})
>
>
>
> mà 𝐱 ∈ A(θ0) ⇔ θ0 ∈ C(𝐱)
>
>
>
> ⇨ = P\_θ0({x ∈ range 𝐗: x ∈ A(θ0)}) = P\_θ0({𝐱 ∈ range 𝐗: θ0 ∈ C(x)})
>
>
>
> và đây chính là P\_θ0(θ0 ∈ C(𝐗))
>
>
>
> ---
>
>
>
> Như vậy ta có C(𝐗) là một random set có tính chất:
>
>
>
> 1 - α ≤ P\_θ0(θ0 ∈ C(𝐗))
>
>
>
> ---
>
>
>
> Và như đã nói, điều kiện ban đầu của theorem đó là VỚI MỖI θ0 ∈ Θ THÌ bài toán testing H0: θ = θ0 vs not H0, ĐỀU CÓ MỘT LEVEL α test
>
>
>
> nên ta có thể nói VỚI MỌI giá trị thật θ0 của θ thì 1 - α ≤ P\_θ0(θ0 ∈ C(𝐗))
>
>
>
> và do đó 1 - α ≤ inf\_θ∈Θ P\_θ(θ ∈ C(𝐗))
>
>
>
> Và đây chính là định nghĩa của một 1-α confidence set, một cái lưới giăng bẫy θ mà xác suất bắt dính được θ (dù chưa biết nó ở đâu) cũng luôn từ 1-α trở lên.
>
>
>
> ====
>
>
>
> Ngược lại, nếu có 1-α confidence interval C(𝐗) tức inf\_ θ∈Θ P\_θ(θ ∈ C(𝐗)) ≥ 1-α
>
>
>
> ⇒  P\_θ0(θ0 ∈ C(𝐗)) ≥ 1-α
>
>
>
> ⇔ P\_θ0(𝐗 ∈ A(θ0)) ≥ 1-α
>
>
>
> ⇔ 1 - P\_θ0(𝐗 ∈ A(θ0)\_c) ≥ 1-α
>
>
>
> ⇔ P\_θ0(𝐗 ∈ A(θ0)\_c) ≤ α
>
>
>
> ⇔ sup\_θ∈{θ0} P\_θ0(𝐗 ∈ A(θ0)\_c) ≤ α
>
>
>
> Do đó A(θ0)\_c: {𝐱: θ0 ∈ C(𝐱)}\_c = {𝐱: θ0 ∉ C(𝐱)} chính là rejection region của 1 level α test của bài toán kiểm định H0: θ = θ0 vs H1 = not H0

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc mối quan hệ đối ngẫu hai chiều giữa miền chấp nhận của kiểm định giả thuyết và tập tin cậy (test inversion). Lập luận logic, trực quan và giải thích rõ bản chất xác suất.
>
> **🟡 Minor issues**
>
> **1.** *"= P_θ0({𝐱 ∈ range 𝐗: 𝐱 ∈ A(θ0)})"*
>
> Về mặt ký hiệu lý thuyết xác suất chặt chẽ, P_θ0 là độ đo xác suất trên không gian mẫu gốc Ω (xét biến cố {s ∈ Ω: X(s) ∈ A(θ0)}). Khi chuyển sang miền giá trị (range/support của X), ta đang dùng phân phối cảm sinh (induced measure) P_X. Cách viết này tuy trực giác nhưng hơi lẫn lộn giữa biến ngẫu nhiên và biến cố gốc.
>
>
> **✓ Strengths**
> - Nắm vững tính tương đương logic then chốt giữa sự kiện x ∈ A(θ0) và θ0 ∈ C(x).
> - Hiểu rõ bản chất việc lấy infimum trên toàn bộ không gian tham số Θ để định nghĩa confidence coefficient 1 - α.
> - Chứng minh đầy đủ cả hai chiều (từ họ phép kiểm định suy ra tập tin cậy và ngược lại) một cách mạch lạc.
>
> **💡 Deeper notes**
> - Định nghĩa tập tin cậy 1 - α chuẩn mực trong sách thường yêu cầu inf_θ P_θ(θ ∈ C(X)) ≥ 1 - α (đôi khi gọi là level 1 - α), và nếu đạt dấu bằng thì gọi là confidence coefficient chính xác bằng 1 - α.

<br>

<a id="node-56k0gw3"></a>

###### Theorem 9.2.2 — utility of test inversion for interval construction
<sub>Định lý 9.2.2 — tính hữu dụng của phép đảo kiểm định để dựng khoảng</sub>

<p align="center"><kbd><img src="assets/aklem5idw1e.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại khái gs nói là cái sự thật mà ta vừa được biết rằng có thể đảo
> ngược một cái test để có một cái interval estimator (hay ta nhớ nó còn có cái
> tên khác là confidence interval, và khái quát hơn là confidence set) và ngược
> lại rất hay nhưng thật sự thì cái phần đầu mới là hữu ích (tức có test, invert để
> có interval estimator)
>
>
>
> Và nó hữu ích là bởi vì thực tế việc **xây dựng một cái interval estimator
> thường khó**, nhưng việc **xây dựng cái level α acceptance region** (ý là cái
> level α test) thì thường là dễ, nên cách vụ **invert test ra interval estimator này
> rất có lợi**. Mà xây dựng test thì ta đã biết các cách để làm như hồi chap
> trước rồi.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn xác ý nghĩa cốt lõi của đoạn văn: việc nghịch đảo miền chấp nhận của kiểm định mức alpha để tạo tập tin cậy có tính ứng dụng cao vì xây dựng kiểm định thường dễ hơn nhiều.
>
> **✓ Strengths**
> - Tóm tắt đúng và đủ luận điểm chính của tác giả về tính bất đối xứng trong ứng dụng thực tế giữa hai chiều của định lý.
> - Hiểu rõ mối liên hệ giữa kiểm định giả thuyết (chương trước) và việc suy luận ra khoảng/tập tin cậy.
>
> **💡 Deeper notes**
> - Dù về mặt lý thuyết chỉ cần 'invert' miền chấp nhận $A(\theta_0)$ để thu được $C(x) = \{\theta_0: x \in A(\theta_0)\}$, trong thực tế đôi khi việc giải bất phương trình theo $\theta_0$ để ra dạng tường minh (closed-form) có thể phức tạp về mặt đại số, nhưng hoàn toàn khả thi bằng phương pháp giải số (numerical methods).

<br>

<a id="node-y9cjzgq"></a>

###### Theorem 9.2.2 — alternative hypotheses and shape of confidence sets
<sub>Định lý 9.2.2 — giả thuyết đối và hình dạng của tập tin cậy</sub>

<p align="center"><kbd><img src="assets/xz8i47fwtf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/t17b79rgb5i.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp đại khái là theorem 9.2.2 ta chỉ nói đến bài toán mà null hypothesis là H0:
> θ = θ0, và yêu cầu chỉ là bắt đầu với acceptance region có P_θ0 (X ∈ A(θ0)) ≥
> 1-α  (để từ đó ta có thể invert để có 1-α confidence set)
>
>
>
> Tuy nhiên gs nói, ta **cũng phải xem xét cái H1 là gì nữa**: là **2 side test (H1: θ ≠
> θ0) hay 1-side test** (H0: θ > θ0) vì cái này sẽ ảnh hưởng đến dạng của A(θ0).
> và từ đó ảnh hưởng đến dạng của confidence set C(𝐱).
>
>
>
> Ngoài ra, gs còn nói ta nên để ý là theorem chỉ dùng từ confidence set (thay
> vì confidence interval) vì không có gì đảm bảo C(𝐱) sẽ là một interval. Tuy
> vậy **phần lớn trường hợp** ta sẽ thấy **one-sided test sẽ cho ta one-sided
> interval,** **two side test sẽ cho ta two-sides interval**....
>
>
>
> Một điểm nữa cũng dễ hiểu, gs nói là các tính chất tốt đẹp của một test cũng
> sẽ được chuyển sang cho confidence set. Ví dụ như bắt đầu với unbiased
> test ta cũng sẽ có unbiased confidence set.
>
>
>
> Hoặc là ta cũng đã biết có thể xây dựng test dựa trên sufficient statistic thay
> vì random sample, thì inverting cũng sẽ giúp tạo confidence set như vậy.
>
>
>
> Cuối cùng, gs nói ta sẽ thấy cái này hữu ích nhiều nhất khi gặp tình huống
> mà ta ko có ý niệm gì về một reasonable set, (ý là ko có bất cứ ý niệm nào về
> cái interval mà ta nên tạo ra) thì khi đó bài toán trở về là đi theo cách tiếp cận
> đã  biết để tạo ra một reasonable test trước, rồi invert để có reasonable
> confidence set

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất tốt và chính xác toàn bộ các ý cốt lõi từ sách về việc đảo kiểm định (test inversion) để tìm tập tin cậy. Chỉ có một lỗi đánh máy nhỏ khi viết nhầm ký hiệu giả thuyết thay thế.
>
> **🟡 Minor issues**
>
> **1.** *"hay 1-side test (H0: θ > θ0)"*
>
> Lỗi gõ nhầm ký hiệu: đây là giả thuyết đối (alternative hypothesis), nên phải là H1: θ > θ0 chứ không phải H0.
>
>
> **✓ Strengths**
> - Nắm vững mối quan hệ giữa dạng của miền chấp nhận A(θ0) (do giả thuyết đối quyết định) và hình dạng của tập tin cậy C(x).
> - Hiểu rõ tại sao dùng thuật ngữ 'confidence set' thay vì 'interval', cùng tính chất bảo toàn (như tính không chệch - unbiasedness, và thống kê đủ - sufficient statistics).
> - Nắm đúng trực giác thực tế của phương pháp: giải cứu khi trực giác không đoán trước được khoảng tin cậy phù hợp bằng cách quy về bài toán dựng kiểm định quen thuộc.
>
> **💡 Deeper notes**
> - Tính chất của kiểm định khi chuyển dịch sang tập tin cậy đôi khi cần được điều chỉnh đôi chút về mặt định nghĩa hình thức (như sách có mở ngoặc 'sometimes suitably modified') trước khi áp dụng cho tập tin cậy.

**🔗 See also:** [Theorem 9.3.5 — proof](./93_methods_of_evaluating_interval_estimators.md#node-6ofz752)

<br>

<a id="node-jw4zng6"></a>

###### Example 9.2.3 — deriving the LRT statistic for exponential mean
<sub>Ví dụ 9.2.3 — xây dựng thống kê LRT cho kỳ vọng phân phối mũ</sub>

<p align="center"><kbd><img src="assets/9b0pxf7xz8q.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, ta cần xây dựng confidence interval cho mean của một
> expo(λ) population.
>
>
>
> Thế thì ta sẽ dùng inverting a test technique, và sẽ dùng một level α
> likelihood ratio test của bài toán testing H0: λ = λ0 vs H1: λ ≠ λ0.
>
>
>
> Đây là dịp ôn lại LRT là gì: LRT test, là một cái test, dùng likelihood ratio
> test statistic: λ(𝐗) = sup_θ∈Θ0 L(θ|𝐱) / sup_θ∈Θ L(θ|𝐱) =
> L(θ^0|𝐱)/L(θ|𝐱) chính là likelihood function tại restricted to Θ0 MLE và
> unrestricted MLE.
>
>
>
> Còn còn nhớ, likelihood function là function của θ, được định nghĩa là
> L(θ|𝐱) = f(𝐱|θ) (là joint pdf/pmf của random sample) mang ý nghĩa là
> độ hợp lí của θ  khi quan sát được 𝐗 = 𝐱.
>
>
>
> Cho nên ở đây, với expo(λ), L(λ|𝐱) = f(𝐱|λ) = Πi=1:n f(xi|λ)
>
>
>
> = (1/λ) e^-xi/λ  (do tính iid)
>
>
>
> = Πi=1:n (1/λ) e^-xi/λ
>
>
>
> = (1/λ)^n Πi=1:n e^-xi/λ
>
>
>
> = (1/λ)^n e^(-Σxi/λ)
>
>
>
> ⇨ λ(𝐱) = sup_λ=λ0 {(1/λ)^n e^(-Σxi/λ)} / sup_λ {(1/λ)^n e^(-Σxi/λ)}
>
>
>
> = (1/λ0)^n e^(-Σxi/λ0) / sup_λ {(1/λ)^n e^(-Σxi/λ)}
>
>
>
> Xét cái mẫu, giải nhanh bài toán maximize_λ (1/λ)^n e^(-Σxi/λ)
>
>
>
> equivalent maximize_λ log f(λ)
>
>
>
> = log [(1/λ)^n e^(-Σxi/λ)]
>
>
>
> = log [λ^(-n) e^(-Σxi/λ)]
>
>
>
> = log [λ^(-n)] + [log e^(-Σxi/λ)]
>
>
>
> = -n log λ + -Σxi/λ
>
>
>
> f'(λ) = -n/λ +Σxi/λ²
>
>
>
> f'(λ) = 0
>
>
>
> ⇔ -n/λ +Σxi/λ² = 0
>
>
>
> ⇔ Σxi/λ² = n/λ
>
>
>
> ⇔ Σxi/n = λ
>
>
>
> f''(λ) = n/λ² + Σxi [-1/(λ²)²] 2λ
>
>
>
> = n/λ² - 2Σxi /λ³
>
>
>
> tại λ^ = Σxi/n → f''(λ^) = n/(Σxi/n)² - 2Σxi / (Σxi/n)³
>
>
>
> = n³ / (Σxi)² - 2 n³ / (Σxi)²
>
>
>
> = - n³ / (Σxi)² < 0
>
>
>
> hay -n³/(nλ)² = -n/(λ^)² < 0
>
>
>
> → λ^ = Σxi/n là maximum
>
>
>
> Và L(λ^|𝐱) là mle, = (1/λ^)^n e^(-Σxi/λ^)
>
>
>
> = (1/(Σxi/n))^n e^(-Σxi/(Σxi/n))
>
>
>
> = (n/(Σxi))^n e^(-n)
>
>
>
> ⇨ λ(𝐱) = (1/λ0)^n e^(-Σxi/λ0) / (n/(Σxi))^n e^(-n)
>
>
>
> = ((Σxi)/nλ0)^n e^(-Σxi/λ0 - (-n))
>
>
>
> = (Σxi/nλ0)^n e^(n)e^(-Σxi/λ0) là công thức trong sách.
>
>
>
> ====
>
>
>
> Thế thì với LRT thì cái rule sẽ là: reject H0 khi λ(𝐱) ≤ c với c là con số
> nào đó từ 0 tới 1, ⇨ reject region là {𝐱: λ(𝐱) ≤ c} (và acceptance
> region là {**x:** λ(𝐱) > c})
>
>
>
> Thế thì để có một level α test, hay ở đây ta thấy gs nói về luôn một size α
> test (là thằng tệ nhất trong đám level α test) thì c phải được chọn sao cho
> sup_θ∈Θ0 P_θ(reject H0) = α ⇔ P_λ0(λ(𝐗) ≤ c) = α
>
>
>
> ⇔ P_λ0((Σxi/nλ0)^n e^(n)e^(-Σxi/λ0) ≤ c) = α
>
>
>
> ⇔ P_λ0((Σxi/λ0)^n e^(-Σxi/λ0) ≤ cn^n/e^(n)) = α
>
>
>
> Và gọi c được chọn, hay cả cái cục c(n^n)/e^(n) là k*. Ta có:
>
>
>
> P_λ0((Σxi/λ0)^n e^(-Σxi/λ0) ≤ k*) = α
>
>
>
> Và ta có rejection region: R = {𝐱: (Σxi/λ0)^n e^(-Σxi/λ0) ≤ k*}
>
>
>
> Và acceptance region: Rc = {𝐱: (Σxi/λ0)^n e^(-Σxi/λ0) > k*}, đặt nó là
> A(λ0)
>
>
>
> thì cái ta đang có chính là một level α acceptance region của bài toán kiểm
> tra H0: λ = λ0
>
>
>
> ----
>
>
>
> Đến đây, ôn lại theorem 9.2.2 một chút, ý (i) của nó nói rằng: nếu ta có
> A(θ0) là acceptance region tạo bởi một level α test, thì có thể xây dựng một
> 1-α confidence set như sau: tạo hàm-tập C(𝐱): nhận vào 𝐱, xem hết
> các θ0 ∈ Θ, cái nào có A(θ0) chứa **x,** thì gom lại tạo tập C(𝐱).
>
>
>
> C(𝐱) = {θ0 ∈ Θ: 𝐱 ∈ A(θ0)},
>
>
>
> trong cách ghi vừa rồi θ0 hay θ hay u gì đều được, vì nó là dummies
> variable.
>
>
>
> Nên ta sẽ ghi là C(𝐱) = {θ ∈ Θ: 𝐱 ∈ A(θ)}
>
>
>
> thì khi đó C(𝐗) chính là một 1-α confidence set.
>
>
>
> Vậy ở đây ta có A(θ0) là A(λ0) = {𝐱: (Σxi/λ0)^n e^(-Σxi/λ0) > k*}
>
>
>
> Ta sẽ làm như theorem: tạo hàm tập C(𝐱) bằng cách gom những θ (λ)
> mà A(θ) chưá 𝐱: C(𝐱) = {λ: A(λ) chứa 𝐱} = {λ: 𝐱 ∈ A(**λ**)}
>
>
>
> mà 𝐱 ∈ A(λ) thì tức là 𝐱 thỏa cái rule (Σxi/λ)^n e^(-Σxi/λ) > k* giúp định
> ra tập A(λ) đó
>
>
>
> ⇨ C(𝐱) = {λ: (Σxi/λ)^n e^(-Σxi/λ) > k*}
>
>
>
> Và từ đó, ta có random set:
>
>
>
> C(𝐗) = {λ: (ΣXi/λ)^n e^(-ΣXi/λ) > k*} chính là một 1-α confidence set.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự giải chi tiết toàn bộ các bước từ tìm MLE, đạo hàm bậc hai, lập thống kê LRT cho đến việc áp dụng định lý nghịch đảo để tìm khoảng tin cậy.
>
> **🟡 Minor issues**
>
> **1.** *"A(λ0) = {x: (Σxi/λ0)^n e^(-Σxi/λ0) > k*}"*
>
> Trong giáo trình thường dùng dấu lớn hơn hoặc bằng $(\ge k^*)$ cho miền chấp nhận (acceptance region). Tuy nhiên, vì phân phối Exponential là liên tục nên xác suất tại điểm biên bằng 0, sự khác biệt giữa '>' và '≥' không làm thay đổi xác suất phủ.
>
> **2.** *"= (1/λ) e^-xi/λ  (do tính iid)

 

= Πi=1:n (1/λ) e^-xi/λ"*
>
> Có một dòng viết lặp/nháp trước dấu tích $\prod$: dòng đầu ghi hàm mật độ đơn lẻ $f(x_i|\lambda)$ trước khi nhân tích i.i.d.
>
>
> **✓ Strengths**
> - Tự tính toán đạo hàm cấp 1 và cấp 2 để chứng minh chặt chẽ nghiệm cực đại MLE của phân phối Exponential.
> - Hiểu rất rõ bản chất của việc nghịch đảo miền chấp nhận A(lambda_0) qua theorem 9.2.2 để chuyển từ không gian mẫu sang không gian tham số.
>
> **💡 Deeper notes**
> - Hàm số $g(t) = t^n e^{-t}$ với $t = \sum x_i / \lambda$ là hàm unimodal (đơn đỉnh), do đó tập nghiệm thỏa mãn $g(t) \ge k^*$ thực sự là một khoảng liên tục $(a, b)$, đảm bảo $C(\mathbf{x})$ là một confidence interval chứ không bị rời rạc.

**🔗 See also:** [Pivotal intervals — inverting likelihood ratio tests](./93_methods_of_evaluating_interval_estimators.md#node-uj1aylo)

<br>

<a id="node-ejlee85"></a>

###### Example 9.2.3 — visualising acceptance region and confidence set
<sub>Ví dụ 9.2.3 — trực quan hóa miền chấp nhận và khoảng tin cậy</sub>

<p align="center"><kbd><img src="assets/pbhe351lb0o.png" width="80%"></kbd></p>

> [!NOTE]
> Mình hiểu rằng tập A(λ0) là tập chứa 𝐱 thỏa cái rule .. ≥ k* , mà cái rule này
> có thể thể hiện bởi Σxi, nên nếu vẽ đồ thị Σixi vs (Σxi/λ0)^n exp(-Σxi/λ0) 
> thì cái đoạn của Σxi mà đồ thị cao hơn k* chính là cái đoạn sẽ TƯƠNG ỨNG
> VỚI CÁI ĐOẠN CỦA 𝐱 TRONG A(λ0) (phải nói vậy là vì A(λ0) là tập chứa 𝐱,
> là một range của **x, không phải range của Σixi**) 
>
>
>
> Nói ngắn gọn A(λ0) ở trong hình không phải là A(λ0) thật, nó chỉ là đoạn
> tương ứng của Σixi ứng với các 𝐱 trong A(λ0)
>
>
>
> Còn hình thứ hai, ta vẽ cái đồ thị của λ vs (Σxi/λ)^n exp(-Σxi/λ). Thì vì C(𝐱)
> là tập chứa λ thỏa cái rule này, nên đoạn λ mà ở đó đồ thị cao hơn k* quả
> thật chính là C(𝐱) (khác với case trên)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu biết rất sâu sắc và chính xác về mặt bản chất: phân biệt rõ không gian mẫu đa chiều của x (được rút gọn qua thống kê đủ Σxi) và không gian tham số một chiều của λ.
>
> **✓ Strengths**
> - Phát hiện rất chính xác rằng A(λ₀) thực chất là tập con trong không gian mẫu của x (thường là đa chiều ℝⁿ), do đó đoạn trên trục hoành chỉ là ảnh của A(λ₀) qua thống kê đủ Σxi chứ không phải bản thân A(λ₀).
> - Hiểu đúng rằng C(x) là tập con của không gian tham số một chiều của λ, do đó đoạn biểu diễn trên trục λ chính là khoảng tin cậy C(x).
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ hình học, vì x là vector quan sát x = (x₁, ..., xₙ) ∈ ℝⁿ, tập A(λ₀) là một miền trong không gian n chiều (chẳng hạn một dải giữa hai siêu phẳng Σxᵢ = c₁ và Σxᵢ = c₂), nên gọi là 'vùng/miền' (region/subset) sẽ chuẩn hơn từ 'đoạn/range'.

<br>

<a id="node-9p7bal4"></a>

###### Example 9.2.3 — formulating the interval endpoints L and U
<sub>Ví dụ 9.2.3 — xác lập các cận khoảng tin cậy L và U</sub>

<p align="center"><kbd><img src="assets/hf0hm1pd2r.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/eg71hytx8xt.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/a75pv079t8.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, xét C(𝐗) = {λ: (ΣXi/λ)^n e^(-ΣXi/λ) > k*} mà ta đã nói chính là một
> 1-α confidence set. Nên nhắc lại lần nữa, nó là tập chứa λ, thỏa cái rule f(λ)
> = (Σixi/λ)^n exp[-Σixi/λ] ≥ k*
>
>
>
> Thế thì, vì parameter space của λ là R, nên dĩ nhiên cái random set này là
> một random interval. Có nghĩa là với observed value 𝐗 = 𝐱, ta sẽ có
> C(𝐱) là một interval có dạng [λ_low, λ_high] mà với λ trong đó f(λ) ≥ k*.
>
>
>
> Thế thì, dĩ nhiên λ_low là giá trị cụ thể của hàm L(𝐱)nào đó và λ_high
> = U(𝐱) nào đó.
>
>
>
> Hoặc là ta cũng có thể thay cách thể hiện hàm số trên bằng L(Σixi) và
> U(Σixi) để có thể thể hiện C(𝐗) ở trên = [L(Σixi, U(Σixi)] với **L, U được
> define sao cho với mọi λ** ∈ **[λlow = L(Σixi), λhigh = U(Σixi)] thì f(λ) ≥ k*
> (1)**
>
>
>
> Và vì k* là con số để thỏa A(λ0) là một level α acceptance region để rồi
> C(𝐗) theo định nghĩa trên ({λ: (ΣXi/λ)^n e^(-ΣXi/λ) > k*}) là một 1-α
> confidence interval,  nên giờ yêu cầu L, U thỏa cái (1) cũng chính là nói
> **cần tìm L,U sao cho khiến C(x)  = [L(x), U(x)] là một 1-α confidence
> interval
>
>
>
> Do đó điều (1) viết lại thành: inf_λ P_λ(λ** ∈ **[L(X), U(X)] = 1 - α** 
>
>
>
> Vậy câu hỏi là **đi tìm L(.), U(.)**:
>
>
>
> Đầu tiên, dựa vào đồ thị, ta thấy: với observed value 𝐗=𝐱
>
>
>
> f(λ)|λ=λlow = f(λ)|λ=λhigh
>
>
>
> ⇔ f(λ)|λ=L(Σixi) = f(λ)|λ=U(Σixi)
>
>
>
> ⇔ (Σixi/L(Σixi))^n exp[-Σixi/L(Σixi)] = (Σixi/U(Σixi))^n exp[-Σixi/U(Σixi)]
>
>
>
> Đặt a = Σixi/L(Σixi), b = Σixi/U(Σixi)
>
>
>
> Nếu ta có thể tìm a, b sao cho
>
>
>
> i) a^n exp(-a) = b^n exp(-b)
>
>
>
> ii) a và b phải sao đó thỏa với mọi λ ∈ [L(Σixi) = Σixi/a, U(Σixi) = Σixi/b] thì
> f(λ) ≥ k*
>
>
>
> thì khi đó ta sẽ đã xây dựng xong C(𝐗) = [L(ΣiXi), U(ΣiXi)] là một 1-α
> confidence set
>
>
>
> ====
>
>
>
> Vậy thì để kiểu như ta có thể có một bài toán cụ thể để mà giải tìm một
> confidence set có level cụ thể nào đó. Người ta mới cho n = 2.
>
>
>
> Lúc này, xét điều kiện i) trở thành a² e^-a = b² e^-b
>
>
>
> và ii) trở thành tìm a, b sao cho inf_λ P_λ(λ ∈ [L(𝐗), U(𝐗)]) = 1 - α
>
>
>
> ⇔ 1 - α ≤ P_λ(L(𝐗) ≤ λ ≤ U(𝐗))
>
>
>
> ⇔ 1 - α ≤ P_λ(ΣiXi/a ≤ λ ≤ ΣiXi/b)
>
>
>
> ⇔ 1 - α ≤ P_λ(ΣiXi ≤ aλ, λb ≤ ΣiXi)
>
>
>
> ⇔ 1 - α ≤ P_λ(b ≤ ΣiXi/λ ≤ a)
>
>
>
> Rồi. Thế thì với expo(λ), ta biết nó cũng chính là một Γ(1, λ) distribution.
> (location param = 1, scale param = λ)
>
>
>
> Và ví dụ 4.6.7 ta cũng đã biết tổng của các iid Γ(αi, β) sẽ là một Γ(Σiαi, β)
>
>
>
> ⇨ ΣiXi ~ Γ(n, λ)
>
>
>
> và do đó theo lí thuyết location scale family, thì ΣiXi / λ là thành viên   có
> scale là 1: Γ(n, 1)
>
>
>
> Vậy Y = ΣiXi / λ ~  Γ(2, 1) như sách nói là vậy.
>
>
>
> Và P_λ(b ≤ ΣiXi/λ ≤ a) dĩ nhiên là ∫b:a fY(y)dy
>
>
>
> = ∫b:a ye^-ydy dùng tích phân từng phần ta sẽ giải ra cái này là
>
>
>
> e^-b(b+1) - e^-a(a+1)
>
>
>
> Áp vào điều kiện:
>
>
>
> 1 - α ≤ e^-b(b+1) - e^-a(a+1)
>
>
>
> Và a² e^-a = b² e^-b
>
>
>
> Chọn α = 0.1, có cách để giải ra a, b như vậy từ đó ta có một [L(𝐗),
> U(𝐗)] là một  1-α confidence set (cái này gs không nói)

**🔗 See also:** [MGFs of sums — sum of independent Gamma variables](./46_multi_variate_distribution.md#node-08ciur5)

<br>

<a id="node-dscz8lz"></a>

###### Example 9.2.3 — general form of LRT confidence sets
<sub>Ví dụ 9.2.3 — dạng tổng quát của tập tin cậy từ LRT</sub>

<p align="center"><kbd><img src="assets/4pk4zylzs13.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đoạn này đại khái là vầy: như ví dụ vừa rồi cũng đã ôn lại, một cái LRT sẽ có
> dạng như sau: reject H0 khi λ(𝐗) ≤ c với λ(𝐗) là LRT test statistic, có công thức
> = L(θ^0|𝐱) / L(θ^|𝐱) với θ^0 và θ^ là restricted on Θ0 và unrestricted MLE. Nên
> reject region sẽ là R = {𝐱: L(θ^0|𝐱) / L(θ^|𝐱) ≤ c}, hay acceptance region là Rc
> = {𝐱: L(θ^0|𝐱) / L(θ^|𝐱) > c}
>
>
>
> Với bài toán test H0: θ=θ0 thì dĩ nhiên L(θ^0|𝐱) = L(θ0|𝐱)
>
>
>
> ⇨ Rc = {𝐱: L(θ0|𝐱) / L(θ^|𝐱) > c}
>
>
>
> Và để thể hiện c sẽ là một ngưỡng, được chọn cụ thể cho cái test đang phục vụ bài
> toán testing H0: θ=θ0. người ta dùng k(θ0) (ý nói, với θ0 khác nhau, ta dùng các
> threshold khác nhau, chỉ vậy thôi)
>
>
>
> Do đó gs Casella mới nói "cái region" là {𝐱: L(θ0|𝐱) / L(θ^|𝐱) ≥ k(θ0)}
>
>
>
> gs dùng dấu ≥ (trong sách in sai với dấu ≤), vì phần lớn ta sẽ deal với biến liên  tục,
> nên dấu > hay ≥ thì cũng như nhau thôi.
>
>
>
> Tiếp {𝐱: L(θ0|𝐱) / L(θ^|𝐱) ≥ k(θ0)} = {𝐱: L(θ0|𝐱) ≥ k(θ0) L(θ^|𝐱)}
>
>
>
> mà L(θ^|𝐱) có giá trị phụ thuộc **x ,** ⇨ ta sẽ nhập luôn nó với k(θ0) để thành một
> ngưỡng k'(θ0,𝐱) mới, để rồi thể hiện acceptance region bởi:
>
>
>
> {𝐱: L(θ0|𝐱) ≥ k'(θ0,𝐱)}, đây là kí hiệu A(θ0), và muốn có level α acceptance
> region thì ta sẽ chọn k'(θ0,𝐱) phù hợp
>
>
>
> thế thì từ đó, theo cách làm của theorem 9.2.2 mà ta đã nói đi nói lại nãy giờ, bằng
> cách invert cái tập này, cụ thể là tạo hàm tập C(𝐱) = {θ0 ∈ Θ: A(θ0) chứa 𝐱} hoặc
> dùng dummies variable θ, C(𝐱) = {θ ∈ Θ: A(θ) chứa 𝐱} thì C(𝐗) = {θ:
> L(θ|𝐗) ≥ k'(θ,𝐱)} chính là 1-α confidence set.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc và chính xác! Bạn đã phát hiện đúng lỗi in ấn kinh điển trong sách Casella & Berger và giải thích cặn kẽ từng bước từ kiểm định LRT đến việc nghịch đảo acceptance region để tạo confidence region.
>
> **✓ Strengths**
> - Phát hiện chính xác lỗi in sai dấu (typo) trong sách giáo khoa tại bước định nghĩa miền chấp nhận (accept H0).
> - Giải thích rõ ràng tại sao tỉ số likelihood ratio phải lớn hơn hoặc bằng ngưỡng thì mới chấp nhận H0.
> - Trình bày mạch lạc quá trình gộp số hạng mẫu số L(theta_hat|x) vào ngưỡng k'(x, theta) và nghịch đảo họ miền chấp nhận A(theta0) thành tập tin cậy C(x).
>
> **💡 Deeper notes**
> - Lỗi in ấn này có trong danh sách đính chính chính thức (official errata) của sách Casella & Berger (trang 422, dòng 4 sửa từ <= thành >=).

**🔗 See also:** [LRT intervals — construction by inverting the likelihood ratio test](./104_interval_estimation.md#node-025zirs)

<br>

<a id="node-r96nyc1"></a>

###### Example 9.2.3 — independence of threshold k' from parameter
<sub>Ví dụ 9.2.3 — sự độc lập của ngưỡng k' đối với tham số</sub>

<p align="center"><kbd><img src="assets/6ejqxb73u2w.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, cuối cùng, đại ý gs là có khi k' (θ0) lại không phụ thuộc θ0, là constant.
> Tức là trong những tình huống đó, cái ngưỡng để có một test có level 
> mong muốn luôn là constant đối với θ0, bất kể đang test H0: θ = θ0 bao 
> nhiêu, tức k'(θ,𝐱) chỉ còn phụ thuộc **x.** Ta sẽ thấy nó xuất hiện sau này.
>
>
>
> Và hơn nữa, theo lí thuyết thì invert cái test nào cũng sẽ ra một confidence
> set, mà ví dụ vừa rồi ta invert một LRT.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác và nắm trọn vẹn hai thông điệp cốt lõi từ sách: ngưỡng k' độc lập với θ dẫn đến vùng khả tích hợp lý cao nhất, và tính tổng quát của phương pháp nghịch đảo kiểm định (test inversion).
>
> **✓ Strengths**
> - Hiểu chính xác ý nghĩa khi hàm k' không phụ thuộc vào θ: ngưỡng cắt chỉ phụ thuộc vào dữ liệu mẫu x, giúp tập tin cậy có ý nghĩa trực quan là tập các giá trị θ có hàm hợp lý (likelihood) cao nhất.
> - Nắm rõ tính tổng quát của phương pháp đảo kiểm định (có thể áp dụng cho mọi loại kiểm định, không chỉ riêng LRT).
>
> **💡 Deeper notes**
> - Khi k' chỉ phụ thuộc vào x mà không phụ thuộc vào θ, tập tin cậy thu được tương ứng với vùng HPD (Highest Posterior Density) trong trường hợp tiên nghiệm đều (flat prior) theo góc nhìn Bayes (như tác giả có nhắc tới ở hệ quả 9.3.10).

<br>

<a id="node-lw30f8x"></a>

###### Example 9.2.4 — motivation: upper bound via one-sided test inversion
<sub>Ví dụ 9.2.4 — động lực: chặn trên qua đảo ngược kiểm định một phía</sub>

<p align="center"><kbd><img src="assets/s4vqxpf0m5i.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này, xét một random sample X1..Xn ~ n(μ, σ²). Đại khái là ta sẽ muốn
> tạo một confidence set cho μ (có coefficient 1-α nào đó). Nhưng lần này, ta
> muốn confidence set có dạng: upper confidence bound tức là, interval sẽ có
> dạng one-side: (-inf, U(𝐗)].
>
>
>
> Nhớ lại chút, confidence set, hay interval estimator là bài toán inference mà ta
> muốn xây dựng một random set C(𝐗), và nếu có thể có một 1-α confidence
> set thì ta sẽ có một set mà chắc chắn rằng xác suất θ nằm trong đó là từ 1-α
> trở lên. Thế thì ở đây, ta muốn một upper bound U(𝐗) sao cho dù μ có bằng
> bao nhiêu thì xác suất nó nằm dưới cái bound này ít nhất là 1-α trở lên.
>
>
>
> inf_μ P_μ(μ ∈ (-inf, U(𝐗)]) = inf_μ P_μ(μ < U(𝐗)) = 1 - α.
>
>
>
> Thế thì theo gs, ta sẽ xây dựng cái interval này bằng cách invert một cái one-
> side test có dạng: H0: μ = μ0 vs H1: μ < μ0. Câu hỏi là, tại sao invert cái test
> này lại cho ta một cái upper confidence bound.
>
>
>
> Thử xét cái test của bài toán này, giả sử mình có một cái test có rule: reject H0
> nếu T(𝐗) ≤ c (ví dụ X̄ ≤ μ0 - margin chẳng hạn, để về trực giác rất dễ
> thấy: ta đang test giữa H0: μ = 100 vs H1: μ < 100 thì nếu quan sát thấy x̄
> tức giá trị trung bình chỉ là 10, thì ta sẽ reject H0 mà cho rằng H1 mới đúng tức
> μ thật sự nhỏ hơn 100 nhiều)
>
>
>
> Thì khi đó, cái rejection region sẽ là: R = {𝐱: x̄ ≤ μ0 - margin} và
> acceptance  region là
>
>
>
> Rc = {𝐱: x̄ > μ0 - margin}.
>
>
>
> Thế thì đên đây ta mới làm theo theorem Tautology 9.2.2: Còn nhớ, nó nói
> rằng i) nếu ta có một level α acceptance region của bài toán testing: H0: θ =
> θ0, đặt là A(θ0).Thì ta có thể xây dựng một 1-α confidence set cho θ như sau:
>
>
>
> Tạo hàm C(𝐱) nhận vào 𝐱 ∈ range 𝐗, trả ra tập các θ0 ∈ Θ mà A(θ0)
> chứa 𝐱: C(𝐱) = {θ0: 𝐱 ∈ A(θ0)} = {**θ**: 𝐱 ∈ A(**θ**)}
>
>
>
> Khi đó C(𝐗) chính là 1-α confidence set của θ.
>
>
>
> Vậy thì ở đây, nếu gọi Rc ở trên, là A(μ0). Thì bằng cách đặt C(𝐱) là tập
> chứa các μ0 ∈ R sao cho A(μ0) chứa 𝐱:
>
>
>
> C(𝐱) = {μ0 ∈ R: 𝐱 ∈ A(μ0)} = {μ: 𝐱 ∈ A(μ)}
>
>
>
> thì C(𝐱) sẽ là 1-α confidence set. Nhưng cái quan trọng là mình sẽ thấy
> C(𝐱) có dạng gì:
>
>
>
> Nó chứa những μ0 mà A(μ0) chứa 𝐱
>
>
>
> Nếu A(μ0) chứa 𝐱, tức 𝐱 thuộc acceptance region của bài toán test H0:
> μ = μ0  vs H1: μ < μ0, như vậy x̄ > μ0 - margin.
>
>
>
> Vậy C(𝐱) = {μ: 𝐱 ∈ A(μ)}
>
>
>
> = {μ: x̄ > μ - margin}
>
>
>
> = {μ: μ < x̄ + margin}
>
>
>
> VÀ ĐÂY CHO THẤY C(𝐗) CÓ DẠNG (-inf, U(𝐗)], đúng là dạng của một
> confidence upper bound

<br>

<a id="node-uohg28e"></a>

###### Example 9.2.4 — derivation of upper confidence bound for μ
<sub>Ví dụ 9.2.4 — thiết lập chặn trên tin cậy cho μ</sub>

<p align="center"><kbd><img src="assets/lzv9isona2m.png" width="80%"></kbd></p>

> [!NOTE]
> Và quả thật là như vậy, với bài toán testing này, trong các ví dụ trước mình đã
> xây dựng ra cái size α LRT, có rule như sau:
>
>
>
> reject H0 nếu (X̄ - μ0) / (S/√n) < -tn-1,α 
>
>
>
> Do đó Rc, hay A(μ0) sẽ là {𝐱: (x̄ - μ0) / (s/√n) ≥ -tn-1,α}
>
>
>
> Dùng Theorem 9.2.2, ta tạo C(𝐱) = {μ0: 𝐱 ∈A(μ0)} 
>
>
>
> = {μ: 𝐱 ∈ A(μ)} (μ hay μ0 chỉ là dummies variable)
>
>
>
> Mà 𝐱 ∈ A(μ0) ⇔ (x̄ - μ0) / (s/√n) ≥ -tn-1,α
>
>
>
> hay 𝐱 ∈ A(μ) ⇔ (x̄ - μ) / (s/√n) ≥ -tn-1,α
>
>
>
> = {μ: (x̄ - μ) / (s/√n) ≥ -tn-1,α}
>
>
>
> = {μ: (x̄ - μ)  ≥ -(tn-1,α)(s/√n)}
>
>
>
> = {μ: (x̄ + (tn-1,α)(s/√n)  ≥ μ}
>
>
>
> = {μ: μ ≤ (x̄ + (tn-1,α)(s/√n)}
>
>
>
> Và Theorem 9.2.2 nói rằng C(𝐗) chính là một 1-α confidence set
>
>
>
> C(𝐗) = {μ: μ ≤ (X̄ + (tn-1,α)(S/√n)}
>
>
>
> Và quan trọng là ta thấy nó có dạng (-inf, U(𝐗)] với U(𝐗) = (X̄ + (tn-1,α)(S/√n)

<br>

<a id="node-xgaovbl"></a>

###### Example 9.2.5 — problem formulation: lower bound for binomial p
<sub>Ví dụ 9.2.5 — đặt bài toán: chặn dưới cho tham số p nhị thức</sub>

<p align="center"><kbd><img src="assets/2dbzixbnu6x.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo sẽ là môt ví dụ khó hơn trong việc xây dựng một one-sided 
> confidence interval, cùng nhau tìm hiểu:
>
>
>
> Đầu tiên, bài toán đặt ra là ta muốn xây dựng một lower confidence bound 
> chặn dưới) của p, tham số của một Binomial(n,p) population, và ta muốn
> confidence coefficient là 1-α.
>
>
>
> Vài thứ có thể ôn lại: Nhờ Stat110 cũng như trong sách này, mình đã biết
> story của Binomial(n,p) rv là số trial success trong n iid Bern(p) trials.
> Và định nghĩa của 1-α confidence set là confidence set (hay còn gọi là 
> interval estimator nếu như không gian tham số là trục số thực) có xác 
> xuất chứa θ luôn từ 1-α trở lên dù chưa biết θ bằng bao nhiêu:
>
>
>
> 1-α = inf_θ P_θ(θ ∈ C(𝐗)), ⇨ 1-α ≤ P_θ(θ ∈ C(𝐗))
>
>
>
> ở đây ta muốn tìm lower confidence bound, nên C(𝐗) có dạng [L(𝐗), inf) 
> và θ ở đây là p, có Θ chỉ là [0,1]:
>
>
>
> → 1-α ≤ P_p(p ∈ [L(𝐗), 1))
>
>
>
> Thế thì, gs nói, ta sẽ xây dựng cái C(𝐗) nói trên bằng cách invert cái test
> của bài toán one-side test: H0: p = p0 vs H1: p > p0.

<br>

<a id="node-lbufvmo"></a>

###### Example 9.2.5 — UMP test based on sufficient statistic T
<sub>Ví dụ 9.2.5 — kiểm định UMP dựa trên thống kê đủ T</sub>

<p align="center"><kbd><img src="assets/37bq2nq6lbu.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp. gs cho biết để đơn giản hóa, ta sẽ based cái test trên T = ΣiXi thay vì
> 𝐗, bởi vì T là sufficient statistic của p. Là sao nhỉ?
>
>
>
> → Có nghĩa là ta sẽ dùng test statistic là T(𝐗) = ΣiXi. Cái này thì chưa cần
> liên quan gì đến tính đủ của T. Vì mình còn nhớ, cái statistic nào cũng có thể
> dùng làm test statistic cả. Tuy nhiên, tính đủ của T(𝐗) sẽ phát huy tác dụng
> chốc nữa.
>
>
>
> Việc T là sufficient statistic của p, ta sẽ chứng minh sau. Có thể là bằng cách
> dùng Factorization theorem, chứng minh pdf/pmf của X có thể được tách thành
> dạng g(T(𝐗)|p)h(𝐗).
>
>
>
> Tiếp, gs nói ta sẽ dựa vào sự thật là binomial có tính MRT: monotone likelihood
> ratio nên theo **Karlin-Rubin** Theorem, cái test có rule: reject H0 nếu T >
> k(p0) sẽ là một UMP test. Và k(p0) là constant được chọn (cho cái test của bài
> toán H0:p=p0) sao cho test có level α.
>
>
>
> Chỗ này là sao:
>
>
>
> Thật ra chỗ này nên dựa vào **Neyman-Pearson** theorem:
>
>
>
> Vì trong theorem đó, nói rằng, xét bài toán test giữa H0: θ = θ0 vs H1: θ = θ1
> (θ0 < θ1), nếu ta có cái test có rule: reject H0 khi f(𝐱|θ0)/f(𝐱|θ1) > k for
> some k thì nó chính là UMP test trong đám test có level = size của test đó.
>
>
>
> Sau đó, nếu ta có sufficient statistic T(𝐗). mà pdf/pmf family của nó {g(t|θ)}
> lại có tính monotone likelihood ratio (MLR) thì sẽ dẫn đến:
>
>
>
> Xét cái tule của cái test  (mà N-P nói rằng nó là UMP trong đám có level = size
> của nó)
>
>
>
> f(𝐱|θ0)/f(𝐱|θ1) > k for some k (i)
>
>
>
> ⇔ g(t|θ1)h(𝐱)/g(t|θ0)h(𝐱) > k | do T sufficient, dùng Factorization theorem
>
>
>
> ⇔ g(t|θ1)/g(t|θ0) > k
>
>
>
> ⇔ Likelihood Ratio (t) > k
>
>
>
> ⇔ t > t0 (do Likelihood Ratio (.) monotone), for some t0
>
>
>
> Kết luận: vì N-P nói cái test có rule (i) là UMP của đám test có level = size của
> nó
>
>
>
> mà rule này thì tương đương rule (ii)
>
>
>
> mà cái test ko có gì khác ngoài bản chất chỉ là cái rule
>
>
>
> nên kết luận cái test có rule T > t0 là UMP của đám test có level = size của nó,
>
>
>
> tức là nó là UMP level α = sup_θ ∈ {θ0} P_θ(reject H0) = P_θ0(T > t0) (thật ra
> cái test dựa theo x hay dưa theo T thì cái size như nhau thôi, vì:
>
>
>
> P_θ0(T > t0) = P_θ0(Likelihood Ratio (t) > k) = P_θ0(f(𝐱|θ1)/f(𝐱|θ0) > k)
>
>
>
> Như vậy, trong bài toán test H0: θ = θ0 vs H1: θ1 (θ1 > θ0) thì test có rule
> reject H0 khi T > t0 là UMP level α = P_θ0(T > t0)
>
>
>
> **NHƯNG CÁI TEST RULE NÀY LẠI KHÔNG PHỤ THUỘC θ1. NÊN DÙ θ1
> BẰNG BAO NHIÊU TRONG (θ0, inf) THÌ TEST T VẪN LÀ UMP LEVEL α CỦA
> BÀI TOÁN H0: θ = θ0 vs H1: θ1**
>
>
>
> Mà xét khái niệm UMP test của class C, theo định nghĩa, β của nó sẽ luôn hơn
> hoặc bằng β  của mọi test khác trong class, tại mọi θ ∈ Θ0c.
>
>
>
> Nên việc test T là UMP level α của mọi bài toán H0: θ = θ0 vs H1: θ1 với θ1
> khác nhau ∈ (θ0, inf) có nghĩa là:
>
>
>
> ∀ θ1 ∈ (θ0, inf), β(θ1) ≥ β'(θ1)
>
>
>
> với β' là test bất kì thuộc level α test của bài toán H0: θ = θ0 vs H1: θ1, tức tập
> các test có:
>
>
>
> {test: sup_θ ∈ Θ0={θ0} P_θ(reject H0) = P_θ0(reject H0) ≤ α}
>
>
>
> Cái tập này ko phụ thuộc θ1, nên dù θ1 bằng bao nhiêu ta cũng có cùng một
> tập.
>
>
>
> Bây giờ, nếu xét bài toán H0: θ = θ0 vs H1: θ0 < θ thì cái tập level α test của
> bài toán này  sẽ là: {test: P_θ0(reject H0) ≤ α}, cũng chính là tập các test trên.
> Và trong cái tập này, thì thằng test T luôn có β mạnh hơn các thằng khác tại
> mọi θ ∈ (θ0, inf).
>
>
>
> Do đó theo định nghĩa test T là UMP level α của bài toán H0: θ = θ0 vs H1: θ0
> < θ với α = size của test T = P_θ0(T > t0)
>
>
>
> Đây là giải thích cho câu nói của gs: cái test reject H0 nếu T > k(p0) là UMP
> test of its size (t0 ở đây có thể hiểu là k(p0), nó là cái threshold nào đó giúp
> test T có size mong muốn thôi)

**🔗 See also:** [Theorem 8.3.17 — proof sketch via Neyman-Pearson lemma](./83_methods_of_evaluating_test.md#node-r9it3lg)

<br>

<a id="node-50n8cdi"></a>

###### Example 9.2.5 — determining threshold k(p0) for discrete distribution
<sub>Ví dụ 9.2.5 — xác định ngưỡng k(p0) cho phân phối rời rạc</sub>

<p align="center"><kbd><img src="assets/wcqz3ie59en.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ nói tiếp về k(p0), là cái ngưỡng nào đó giúp test T có level 
> nào đó mong muốn.
>
>
>
> Nhớ lại, test có level α là test có sup_θ∈Θ0 P_θ(reject H0) ≤ α 
>
>
>
> nên ở đây nếu ta muốn test T có level α, tức là:
>
>
>
> sup_θ∈Θ0={θ0} P_θ(reject H0) ≤ α 
>
>
>
> ⇔ P_θ0(reject H0) ≤ α
>
>
>
> ⇔ P_θ0(T > k(p0)) ≤ α 
>
>
>
> Rồi, mình cũng nhớ, trong những level α test, thì để có cái có β lớn
> nhất, ta sẽ lấy cái test có size = α. Mang ý nghĩa, việc cũng là level α giúp
> xác xuất mắc lỗi loại I không lớn hơn α, và việc có β lớn nhất, giúp khi H0
> nên được reject thì test sẽ làm tốt nhất trong việc reject H0.
>
>
>
> Nên ta sẽ muốn:
>
>
>
> P_θ0(T > k(p0)) = α 
>
>
>
> Tuy nhiên, vấn đề là ở đây T là binomial, một discrete random variable.
> Nên xác suất của event T > k(p0) bằng y chóc a là rất khó xảy ra trừ một 
> vài giá trị a cụ thể nào đó. Vì sao? Vì xác suất này là tổng khối lượng xác
> suất (pmf) tại các điểm từ k(p0) trở lên n (range của T là 0,1,2....n), và do
> đó nó là hàm bậc thang. Và để hàm bậc thang bằng đúng α thì chỉ có vài
> α là phù hợp thôi.
>
>
>
> Như vậy, không thể / khó có thể có k(p0) giúp equation thỏa, để có size α 
> test. Do đó, ta phải chấp nhận một level α test với size < α. Vậy phải tìm
> cái con số nguyên (trong range của T) sao cho tại đó xác suất trên vẫn < α 
> nhưng nhích thêm một, thì thành ra > α (tức là ta cần tìm cái ngưỡng nhỏ nhất)
> Cho nên điều kiện tìm k(p0) mới thành ra hai bất phương trình:
>
>
>
> P_θ0(T > k(p0)) ≤ α
>
>
>
> P_θ0(T > k(p0) - 1) > α
>
>
>
> (bất phương trình sau lại có dạng như vậy, là vì như đã nói, xác suất này là
> tổng pmf tại các điểm bên phải mốc k(p0), cho đến t = n, nên nếu nhích qua 
> phải thì xác suất sẽ giảm, nhích qua trái (tức -1) thì nó sẽ tăng)
>
>
>
> ⇔ 1 - P_θ0(T ≤ k(p0)) ≤ α
>
>
>
> và 1- P_θ0(T ≤ k(p0) - 1) > α
>
>
>
> ⇔ 1 - α ≤ P_θ0(T ≤ k(p0)) 
>
>
>
> và 1 - α > P_θ0(T ≤ k(p0) - 1) 
>
>
>
> T, hay T(𝐗) = ΣiXi, với Xi là iid Bern(p), T(𝐗) chính là Binomial(n,p)
>
>
>
> .. ⇔ Σt=0:k(p0) (n choose t)p0^t(1-p0)^(n-t) ≥ 1 - α
>
>
>
> và Σt=0:k(p0)-1 (n choose t)p0^t(1-p0)^(n-t) < 1 - α
>
>
>
> Đây chính là 9.2.8

<br>

<a id="node-svku8eg"></a>

###### Example 9.2.5 — inverting the UMP test to obtain lower bound
<sub>Ví dụ 9.2.5 — đảo ngược kiểm định UMP để nhận chặn dưới</sub>

<p align="center"><kbd><img src="assets/cz1fjx2jyt.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/e0wh7jjtynh.png" width="80%"></kbd></p>

> [!NOTE]
> hôm qua đến giờ đang ráng hiểu các đoạn rời rạc của bức tranh, chỉ nhớ là ta
> đang đi tìm CI bằng cách invert một test.
>
>
>
> Vậy thì nhìn lại, ban đầu ta đã kiểu như giải thích lại, chứng minh lại để hiểu vì
> sao tác giả nói là cái test dựa trên T: reject H0: p = p0 khi T > k(p0),  là một UMP
> test trong đám test có level = size của test T = P_p0(T > k(p0))
>
>
>
> Sau đó, ta đã phân tích nếu k(p0) thỏa mãn hai bất đẳng thức này, thì ta sẽ có
> một level α test.
>
>
>
> Vậy thì ở đây mình nên ôn lại Theorem Tautology: Mà ý i) của nó nói rằng, nếu
> ta có một level α test của bài toán testing: H0: θ = θ0, và thể hiện bởi
> acceptance của nó, đặt là A(θ0) (acceptance của bài toán testing H0: θ = θ0), thì
> bằng cách dựng hàm tập C(x), nhận vô x ∈ range X, trả ra tập chứa các θ0 ∈ Θ
> sao cho A(θ0) chứa x: C(x) = {θ0: x ∈ A(θ0)} = {θ: x ∈ A(θ)}  thì khi đó C(X) chính
> là confidence set có coefficient 1-α.
>
>
>
> Vậy câu hỏi nên là acceptance A(θ0), hay A(p0) của level α test (test T) là gì:
>
>
>
> → Dĩ nhiên là complement của R = {t: t > k(p0)}, tức {t: t ≤ k(p0)}
>
>
>
> Vậy, theo Theorem, ta mới tạo hàm tập c(t) = {p0 ∈ Θ: t ∈ A(p0)} thì C(T) sẽ là CI
> cần tìm.
>
>
>
> = {p0 ∈ Θ: t ≤ k(p0)}
>
>
>
> Mà k(p0) là hàm bậc thang non-decreasing (mình sẽ quay lại ý này)
>
>
>
> nên với fixed t, thì để có các thằng p0 mà k(p0) > t thì nhất định tương đương p0
> phải từ một cái mốc nào đó trở lên, gọi nó là u, và cái này sẽ phụ thuộc t, ta kí
> hiệu u(t)
>
>
>
> Vậy thì ta sẽ có C(t) = {p0: u(t) < p0 ≤ 1} là tập chứa các p0 ∈ Θ sao cho A(p0)
> chứa t.
>
>
>
> Nên kết luận C(T) = (U(T), 1] là confidence set cần tìm.
>
>
>
> ------
>
>
>
> Dĩ nhiên ta sẽ đi tìm u(t) là cái gì:
>
>
>
> Nhắc lại, nó là cái mốc của p0 mà từ đó trở đi k(p0) >= t
>
>
>
> Mà k(p0) lại là cái thỏa hai bất phương trình:
>
>
>
> 1 - α ≤ P_p0(T ≤ k(p0))
>
>
>
> và 1 - α > P_p0(T ≤ k(p0) - 1)
>
>
>
> -------
>
>
>
> Đến đây mình phải tìm hiểu hàm k(p0):
>
>
>
> nó là hàm mà với input p0, output của nó sẽ là cái ngưỡng giúp test T có level α.
>
>
>
> Vậy thì mình sẽ xem vì sao gs nói nó là hàm tăng, và có dạng bậc thang (giống
> như cdf  của biến rời rạc vậy)
>
>
>
> Vậy cùng phân tích hành vi của k(p0):
>
>
>
> dĩ nhiên p0, là biến đầu vào, sẽ chạy từ 0 → 1. và chú ý, p0, là giá trị liên tục
> trong khoảng [0,1], vì nó là xác suất thành công của Bern trial mà)
>
>
>
> khi p0 nhỏ, tức xác suất Bern trial ra success nhỏ → giá trị quan sát của T ~
> binomial(n, p0) cũng sẽ có xu hướng nhỏ, cho nên với một 1-α cho trước mong
> muốn, thì để 1-α ≤ P_p0(T < k(p0)) thì thì ta sẽ cần ngưỡng k(p0) thấp thôi, ví
> bản chất là số trial có xác suất thành công thấp thì xác suất mà tổng số trial
> thành công ở dưới một ngưỡng nhỏ cũng sẽ cao đủ yêu cầu.
>
>
>
> Giả sử tại p0 = p0_1, ta có ngưỡng k(p0_1).
>
>
>
> sau đó tăng dần p0 lên một mức α nào đó, để có p0_2 và với giá trị này xác suất
> Bern trial thành công cao hơn → T có xu hướng lớn hơn → xác suất T nhỏ hơn
> một ngưỡng nhỏ (k(p0_1)) đã nhỏ đi →  và giả sử nó đã không còn lớn hơn 1-α
> nữa: 1-α > P_p0_2(T < k(p0_1)) dẫn đến cái ngưỡng cũ k(p0_1) không còn thỏa
> yêu cầu của hai inequalities (giúp test có level α) nữa. Do đó, ta sẽ phải TĂNG
> ngưỡng lên, vì khi đó sẽ giúp xác suất T (vốn đang lớn lên) nhỏ hơn cái ngưỡng
> mới (to hơn), sẽ nhỏ lại, giúp thỏa 1-α < P_p0_2(T < k(p0_2)).
>
>
>
> Và tương tự như vậy, cứ tăng p0, thì để cái ngưỡng k(p0) vẫn thỏa hai
> inequalities thì nó sẽ phải tăng theo. → Giúp kết luận hàm k(p0) là hàm
> NON-DECREASING.
>
>
>
> Còn vì sao k(p0) cũng có dạng bậc thang?
>
>
>
> Là vì hãy nhìn: 1-α > P_p0_2(T < k(p0_1)), 1-α < P_p0_2(T < k(p0_2))
>
>
>
> mà hàm P_p0(T < k(p0)) là hàm bậc thang nên để giá trị của nó thay đổi, thì k
> phải tăng hay giảm một khoảng nào đó chứ không phải chỉ nhích một chút là
> hàm P thay đổi.
>
>
>
> Như vậy, giả sử tại k1 không đạt và k2 đạt thì giữa chúng phải là một bước
> nhảy. Ta sẽ tìm hiểu liên hệ của bước  nhảy này với xác suất của T:
>
>
>
> (cũng trong câu chuyện cho p0 tăng từ p0_1 → p0_2 khiến ngưỡng k phải tăng
> theo)
>
>
>
> gọi P1 là giá trị của f(k1) = P_p0_2(T < k1), mà 1-α > P1 (lúc này ngưỡng k vẫn
> giữ k1 = k(p0_1), khiến không đạt, phải tăng lên để đạt, tức thỏa 2 inequalities)
>
>
>
> và P2 là gía trị của f(k2) = P_p0_2(T < k2) mà 1-α < P2
>
>
>
> Có nghĩa là ta đang đặt hàm f(k) = P_p0_2(T < k)
>
>
>
> Như vậy P2 - P1 = f(k2) - f(k1) = P_p0_2(T < k2) - P_p0_2(T < k1)
>
>
>
> mà P_p0_2(T < k) là cdf, mang ý nghĩa phần diện tích đồ thị hàm pmf/cdf bên
> trái ngưỡng đang xét.
>
>
>
> nên cái ta có ở đâu chín là phần diện tích của pdf trong khoãng giữa hai mốc k1,
> k2. hoặc với pmf thì nó là tổng probability mass function tại cái điểm nằm giữa
> hai mốc này.
>
>
>
> Σk1≤k là số nguyên <k2 P_p0_2(T=k)
>
>
>
> Và giả sử tại k1 = 4 không đạt, thì phải tăng lên thì k2 sẽ là bao nhiêu: Câu trả
> lời k2 chính là 5, vì k1 là cái ngưỡng mà thỏa hai inequalities:
>
>
>
> 1-α < P_p0_1(T < k1)
>
>
>
> Sau đó p tăng lên MỘT CÁCH LIÊN TỤC từ p0_1 dần thì xác suất P_p(T < k1)
> giảm dần MỘT CÁCH LIÊN TỤC. Có nghĩa là từ từ nó sẽ vượt qua để rồi rớt
> xuống cái mốc 1-α.
>
>
>
> Lúc này, ta sẽ cần tăng k, mà bước tăng k sẽ tạo một bước tăng của hàm P có
> độ lớn bằng giá trị của cái tổng pmf của T tại một điểm nào đó. Nhưng  vì chỉ
> cần sự tăng của P nhích lên thêm 1 nấc là đã đủ để kéo P lên cao hơn 1-α rồi.
> Do đó khoảng tăng Δk chỉ cần để để nhích cái hàm P sao cho nó gặm  thêm một
> cục pmf nữa là được. Do đó, k2=k1+1.
>
>
>
> Một lưu ý nữa, k tuy ko cần phải là số nguyên nhưng để cho dễ ta cứ dùng số
> nguyên vì P(T < 3.5) thì cũng không khác gì P(T < 4) vì T là biến rời rạc mang
> giá trị nguyên.
>
>
>
> Do đó, một bức tranh mô tả hành vi của hàm k(p0) có thể hình dung như sau:
>
>
>
> p0 tăng liên tục từ 0 → 1
>
>
>
> Gọi p01 là điểm mà:
>
>
>
> từ 0 → p01 nhỏ, khiến T xu hướng nhỏ, nên chỉ cần ngưỡng k nhỏ = 1 thì đã đủ
> làm cho 1-α < P_p01(T ≤ 1) → k(p0) = 1. Và tại đây, P_p01(T ≤ 1) vẫn lớn hơn
> 1-α nhưn nó đã sát mép rồi.
>
>
>
> Từ p01 tăng lên ε nhỏ tí, P_p0(T ≤ 1) giảm khoảng δ cũng nhỏ tí nhưng đủ khiến
> P_p01(T ≤ 1) đã thấp hơn 1-α. Lúc này phải tăng k lên.
>
>
>
> thì như đã nói ở trên, chỉ cần tăng thêm 1 thành 2 là đã đủ để P_p0(T ≤ 2)
> ngoạm thêm một cục pmf: P_p0(T=2) mang giá trị dương và chắc chắn dư sức
> để bù cái khoảng δ giúp lúc này P_p0(T ≤ 2) đã cao hẳn bên trên lên mốc 1-α.
>
>
>
> tiếp tục p0 tăng lên, P_p0(T<2) giảm dần liên tục
>
>
>
> thì gọi p02 là đoạn mà từ p01+ε → p02 thì P_p0(T ≤ 2) vẫn > 1-α nhưng tại p02
> thì P_p0(T ≤ 2) đã sát mép 1-α rồi
>
>
>
> câu chuyện lặp lại, tăng p0 lên một khoảng nhỏ thành p02 + ε, khiến P_p0(T ≤ 2)
> đã lủng mép 1-α, yêu cầu phải tăng k. Và y như lúc trước, k chỉ cần tăng lên 3
> để P_p0(T < k) ngoạm thêm một cục pmf P(T = 3) nữa là đủ để kéo lên lại cao
> hơn 1-α.
>
>
>
> Cứ thế tiếp tục như vậy, giúp ta thấy hành vi của hàm k(p0): Nó sẽ tăng từng
> bậc  có bước nhảy bằng 1, nói cách khác khi p0 chạy từ 0 đến 1 thì k sẽ giật lên
> 1 → 2 → 3,...→ n
>
>
>
> Với ý nghĩa hàm k(p0), thì ví dụ k(p0*),tức k(p0)|p0=p0* = 3 có nghĩa là 3 là cái
> ngưỡng khiến khi p0 chạy từ 0 → p0=p0* thì P_p0(T < 3) ≥ 1-α
>
>
>
> Do đó p0* = giá trị p0 lớn nhất mà tại đó P_p0(T < 3) ≥ 1-α
>
>
>
> và ta thể hiện theo toán học như sau:
>
>
>
> p0* thỏa k(p0*)= 3 chính là sup_p0 {P_p0(T < 3) ≥ 1-α }
>
>
>
> suy ra:
>
>
>
> p0* thỏa k(p0*) = t chính là sup_p0 {P_p0(T < t) ≥ 1-α}
>
>
>
> ráp pmf của binomial vô:
>
>
>
> p0* thỏa k(p0*) = t chính là sup_p0 {Σi=0:t-1 (n choose y) p0^y(1-p0)^n-y ≥ 1-α}
>
>
>
> Và đây chính là kinv(t) công thức 9.2.10.
>
>
>
> Thật ra ta nói u(t) là cái mốc của p0 mà từ đó trở đi k(p0) ≥ t, nhưng với k là số
> nguyên thì cái mốc này cũng là cái mà k(p0) = t.
>
>
>
> Và như vậy 1-α Confidence Set của bài toán này là:
>
>
>
> (sup_p0 {Σi=0:T-1 (n choose y) p0^y(1-p0)^n-y ≥ 1-α}, 1]

<br>

<a id="node-dgml8lx"></a>

###### Definition 9.2.6 — motivation: coverage probability and interval estimation
<sub>Định nghĩa 9.2.6 — động lực: xác suất bao phủ và ước lượng khoảng</sub>

<p align="center"><kbd><img src="assets/8mfkd0ktbng.png" width="80%"></kbd></p>

> [!NOTE]
> Qua phần này, trước tiên ôn lại một chút các khái niệm để hiểu coverage
> probability là gì?
>
>
>
> Ta còn nhớ, bài toán interval estimation, là tên khái quát hơn nên là set
> estimation bài toán mà ta sẽ tìm cách xây dựng một set C(𝐗) để khi khi
> nhận giá trị quan sát 𝐗 = 𝐱, thì inference của ta, nhận định của ta là
> (nói rằng) θ nằm trong C(𝐗) này. Và **coverage probability** của một
> confidence set / interval estimator là một hàm theo θ, define bởi P_θ(θ ∈
> C(𝐗)). Từ đó nếu ta lấy inf_θ P_θ(θ ∈ C(𝐗)) thì sẽ được confidence
> coefficient. Khi parameter space Θ là trục số thực, thì confidence set
> C(𝐗) sẽ là một interval có dạng [L(𝐗), U(𝐗)]
>
>
>
> Bản thân C(𝐗) nên hay là một random set, [L(𝐗), U(𝐗)] là random
> interval nên bài toán interval estimator cơ bản là đi xây dựng một random
> set hay random interval, nên đi interval estimator có bản chất là một
> random interval, cũng y như một point estimator có bản chất cũng chỉ là
> một random variable / statistic thôi.
>
>
>
> Vậy thì ở đây gs nhắc lại hồi ví dụ 9.1.6, ta xét hai ví dụ của interval
> estimator trong đó một cái cho ra kết quả là coverage probability của
> interval estimator không phụ thuộc θ, một cái thì có phụ thuộc.
>
>
>
> Và lí do là, cái coverage probability không phụ thuộc θ là vì nó  P_θ(θ ∈
> [L(𝐗), U(𝐗)] (xác suất của một event liên quan đến hai rvs là L(𝐗),
> U(𝐗), lại có thể được thể hiện bởi xác suất của một event liên quan đến
> một rv khác, nhưng rv này **LẠI CÓ PHÂN PHỐI KHÔNG PHỤ THUỘC θ**,
> dẫn đến xác suất của event này không còn phụ thuộc θ luôn.
>
>
>
> Cụ thể là, trong ví dụ 9.1.6, probability coverage (cái mà ko phụ thuộc θ)
>
>
>
> là P_θ(θ ∈ [aY, bY]) (đây là P_θ(θ ∈ [L(𝐗), U(𝐗)] thông thường) với
> L(𝐗) = a max {Xi}
>
>
>
> U(𝐗) = b max {Xi}
>
>
>
> nhưng sau đó chuyển thành
>
>
>
> P_θ(Y/θ ∈ [a, b]) (thì đây chính là xác suất của event liên quan đến rv Y/θ,
> hay max {Xi} / θ  và distribution của nó lại không còn phụ thuộc θ khiến xác
> suất này cũng không còn  phụ thuộc θ nữa.
>
>
>
> Và người ta gọi random variable (đóng vai trò tạo thành random interval
> [L(𝐗), U(𝐗)]) mà có tính chất như trên là **PIVOTAL QUANTITY**. Và cái
> nhánh đi xây dựng một confidence set dùng pivotal quantity được gọi là
> **PIVOTAL INFERENCE**

**🔗 See also:** [Example 9.1.5 — coverage probability for scale interval estimator [aY, bY]](./91_introduction.md#node-bmbbuwh)

<br>

<a id="node-hi75sor"></a>

###### Definition 9.2.6 — definition of pivotal quantity
<sub>Định nghĩa 9.2.6 — định nghĩa đại lượng then chốt</sub>

<p align="center"><kbd><img src="assets/rpav5q3czha.png" width="80%"></kbd></p>

> [!NOTE]
> Nhờ hiểu như note vừa rồi nên ta hiểu cái định nghĩa chính thức của pivotal
> quantity: Đại khái là, nó là một random variable có được khi áp một cái hàm
> có dính đến θ lên random sample **X:** Q(𝐗, θ) nhưng distribution của nó
> không còn phụ thuộc θ
>
>
>
> Ta đã luôn nhắc đi nhắc lại  rằng khi apply một function lên random variable
> thì ta sẽ được một random variable, nên nó sẽ có distribution. Và nếu áp một
> function lên sample 𝐗 - một vector các random variable thì ta sẽ có
> random variable gọi là statistic
>
>
>
> Nhưng statistic thì phải chỉ là function of random sample thôi, g(𝐗), nên
> Q(𝐗, θ) k**hông phải là statistic** mà là **function của cả statistic và
> parameter**. Nhưng nó vẫn là một random variable, và do đó có distribution,
> để rồi đặt ra yêu cầu là distribution không dính tới θ.
>
>
>
> Còn cái câu nếu 𝐗 ~ F(𝐱|θ) thì Q(𝐗, θ) có cùng distribution với mọi θ
> thì chính là nói distribution của Q(𝐗, θ) ko phụ thuộc θ đó.
>
>
>
> Và vì vậy đương nhiên xác suất của event P_θ(Q(𝐗, θ) ∈ tập A bất kì sẽ
> không phụ thuộc θ (tại phân phối xủa Q còn dính tới θ nữa đâu). Kí hiệu thì
> vẫn ghi P_θ bởi khi  ghi một cách khái quát thì Q(𝐗, θ) vẫn dính tới θ do θ
> là input của Q(.) và bản thân thằng 𝐗 cũng có phân phối phụ thuộc θ.
> nhưng phải hiểu là **với việc Q là pivotal thì kết quả này nhất định không còn
> dính tới θ**.
>
>
>
> Cuối cùng, gs nói, thách thức của việc xây dựng interval estimator từ pivotal
> quantity bây giờ trở thành:
>
>
>
> làm sao tìm được Q(𝐱, θ)
>
>
>
> thì sau đó với A bất kì, ta đặt tập C(𝐗) = {θ: Q(𝐗,θ) ∈ A}
>
>
>
> vì định nghĩa, θ ∈ C(𝐱) ⇔ Q(𝐱, θ) ∈ A
>
>
>
> thì P_θ(θ ∈ C(𝐗) = {θ: Q(𝐗,θ) ∈ A} ) (tức probability coverage của
> C(𝐗))
>
>
>
> = P_θ(Q(𝐗, θ) ∈ A) , và cái này không phụ thuộc θ
>
>
>
> Do đó C(𝐗) sẽ là một **interval mà có probability coverage không phụ
> thuộc θ nữa**

<br>

<a id="node-4msae59"></a>

###### Definition 9.2.6 — pivots in location and scale families
<sub>Định nghĩa 9.2.6 — pivot trong các họ vị trí và tỉ lệ</sub>

<p align="center"><kbd><img src="assets/lxw4esehy7b.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại chút xíu về khái niệm pivotal quantities đã học hôm qua:
>
>
>
> Đại khái là khi ta có một confidence set (hay interval estimator) mà  có
> thể được thể hiện bởi một quantity có dạng Q(𝐗, θ), và cái này thì lại
> có distribution không phụ thuộc θ, dẫn đến là khi đó, xác suất của event
> θ ∈ C(𝐗), tức coverage proabability P_θ(θ ∈ C(𝐗)) có thể được thấy như 
> xác suất của một event liên quan đến rv Q, và vì distribution của Q không 
> phụ thuộc θ nên P_θ(θ ∈ C(𝐗)) cũng không phụ thuộc θ luôn. Thì Q được 
> gọi là pivotal quantity.
>
>
>
> Ở đây có vài ví dụ về pivotal quantities, tác giả nói để chứng minh nó là
> pivotal thì chỉ cần chứng minh pdf/pmf của chúng ko phụ thuộc θ.
>
>
>
> ví dụ với location family f(x - μ), vì sao X̄ - μ là pivotal quantity?
>
>
>
> Ta còn nhớ, một định lí của location family, nếu X ~ fX là thành viên với
> location μ thì Z = X - μ sẽ là thành viên với location 0 (standard member)
>
>
>
> Vậy thì ở đây X̄ - μ = ΣiXi/n - μ = (ΣiXi - nμ)/n = Σi(Xi - μ) / n
>
>
>
> = Σi Zi/n với Zi = Xi - μ, Như trên vừa nhắc lại, ta có Xi ~ thành viên của
> location family có location μ thì Zi có location 0 (đồng nghĩa là pdf sẽ 
> không còn phụ thuộc μ), nên đương nhiên Σi Zi / n cũng vậy. → X̄ - μ
> có distribution không còn phụ thuộc μ 
>
>
>
> Tương tự, X̄ / σ = ΣiXi / nσ = Σi(Xi/σ)/n.
>
>
>
> với Xi ~ scale family có scale factor σ thì Xi / σ là member có scale 1, đồng
> nghĩa distribution không phụ thuộc σ 
>
>
>
> ⇨ (1/n) Σi(Xi/σ) cũng sẽ có distribution không còn phụ thuộc σ
>
>
>
> Hoàn toàn tương tự với location - scale family
>
>
>
> Cuối cùng, ta cũng đã biết cái vụ nếu Xi ~ normal(μ, σ²) thì X̄ sẽ có
> distribution normal(μ, σ²/n), và (X̄ - μ) / (S/√n) ~ tn-1, hoàn toàn chỉ
> phụ thuộc n không phụ thuộc μ hay σ nữa.
>
>
>
> Cuối cùng, gs nói không có chiến lược nào đảm bảo sẽ luôn giúp  tìm được
> interval chỉ dựa trên pivotal quantities nhưng nói chung là ta có thể nhớ là
> với location family thì dùng difference, với scale family thì dùng ratios

<br>

<a id="node-47nzsh2"></a>

###### Definition 9.2.6 — pivot for exponential distribution
<sub>Định nghĩa 9.2.6 — pivot cho phân phối mũ</sub>

<p align="center"><kbd><img src="assets/7iay7dn2rrv.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ, nếu X1,...Xn iid ~ expo(λ) thì T = ΣiXi là sufficient statistic của λ
> (cái này trong phần trước đã làm). Và T ~ gamma(n, λ), và nó là một thành
> viên của scale family với scale = λ. Do đó T/λ sẽ là một thành viên của family
> có scale = 1 → 2T/λ là thành viên có scale = 2, tức gamma(n, 2)
>
>
>
> (hay α T / λ với α constant sẽ là thành viên có scale α, γ(n, α) → distribution
> của nó không còn phụ thuộc λ nữa
>
>
>
> Như vậy Q(T, λ) = 2T/λ (hay αT/λ) sẽ là pivotal quantities.
>
>
>
> Riêng 2T/λ thì nó cũng chính là chi-square 2n bậc tự do: χ²_2n

<br>

<a id="node-ff32hql"></a>

###### Definition 9.2.6 — identifying pivots from the PDF structure
<sub>Định nghĩa 9.2.6 — nhận diện pivot từ cấu trúc hàm mật độ PDF</sub>

<p align="center"><kbd><img src="assets/xvj81ymbzge.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này gs cho biết đại khái là đôi khi ta còn có thể nhìn vào công thức pdf
> để mà nghĩ đến cái nào là pivot.
>
>
>
> Lấy ví dụ như trong công thức pdf của T ~ expo(λ), ta sẽ thấy nó có dính
> đến t/λ, và hóa ra T/λ là pivot thật (đương nhiên dẫn tới αT/λ cũng vậy) Hoặc
> như trong pdf của normal. ta thấy có (x̄ - μ)/σ để rồi quả thật X̄ - μ / σ
> cũng là pivot. Làm rõ chỗ này chút xíu:
>
>
>
> → Tức là gs đang nói đến pdf của X̄, là một sufficient statistic của μ 
> mà ta đã biết nó sẽ có phân phối normal(μ, σ²/n)
>
>
>
> → pdf fX̄(x̄) = (1/√2π(σ²/n)) exp[-(x̄-μ)²/2(σ²/n)]
>
>
>
> = (1/√2π(σ²/n)) exp[-(n/2)(x̄-μ)²/σ²]
>
>
>
> = (1/√2π(σ²/n)) exp{-(n/2)[(x̄-μ)/σ]²}
>
>
>
> ta sẽ thấy trong đó xuất hiện (x̄ - μ) / σ và quả thật nó chính là pivol
>
>
>
> và với Xi ~normal(μ, σ²). nó là một thành viên của location scale family ứng
> với location μ, scale σ → Xi - μ / σ là thành viên chuẩn (scale 1, location 0),
> cũng  chính là standard normal (normal(0,1)) ⇨ Σi[(Xi - μ)/σ]/n chắc chắn là
> rv có distribution không còn dính tới μ, σ²
>
>
>
> ====
>
>
>
> Và nói chung, gs nói giải sử ta có pdf của một statistic T f(t|θ) có thể được
> thể hiện ở dạng f(t|θ) = g(Q(t, θ)) |∂/∂t Q(t, θ)| với some function g và some
> monotone function Q thì theorem 2.1.5 có thể dùng để chỉ ra Q(T, θ) là pivot
> Thử chứng minh:
>
>
>
> Nhắc lại theorem transformation, nếu ta có fX là pdf của X, và Y = g(X) thì
> nếu g là mapping 1-1 giữa x và y: y = g(x) ⇔ x = g⁻¹(y) thì ta sẽ có:
>
>
>
> fY(y) = fX(x) |d/dy x(y)| = fX(x) |d/dy g⁻¹(y)|
>
>
>
> Giả thuyết cho fT(t|θ) có thể được express ở dạng:
>
>
>
> fT(t|θ) = g(Q(t,θ)) |∂/∂t Q(t, θ)|
>
>
>
> Ta sẽ đặt function dùng để tạo Q là h: Q = h(T, θ)
>
>
>
> → fT(t|θ) = g(h(t,θ)) |∂/∂t h(t, θ)|
>
>
>
> Vì Q, hay h là một hàm monotone theo t với mọi θ) thì tức là mapping 
> giữa t → q là 1-1: q = h(t, θ) ⇔ t = h⁻¹(q, θ)
>
>
>
> khi đó, transformation theorem cho ta biết:
>
>
>
> fQ(q) = fT(t) |∂/∂q t(q)|
>
>
>
> = fT(h⁻¹(q, θ)) |∂/∂q h⁻¹(q, θ)|
>
>
>
> Thế mà nếu ta lại có fT(t|θ) có thể được express ở dạng:
>
>
>
> fT(t|θ) = g(h(t,θ)) |∂/∂t h(t, θ)|
>
>
>
> ⇨ fQ(q) = fT(t) |∂/∂q t(q, θ)| 
>
>
>
> = g(h(t,θ)) |∂/∂t h(t, θ)| |∂/∂q h⁻¹(q, θ)|
>
>
>
> = g(q) |∂/∂t q| |∂/∂q t|
>
>
>
> = g(q) |∂q/∂t| |∂t/∂q|
>
>
>
> = g(q) |∂q/∂t . ∂t/∂q|
>
>
>
> = g(q). như vậy fQ(q) = g(q) **hoàn toàn không phụ thuộc θ** nữa.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu đúng bản chất trực giác từ công thức pdf và tự hoàn thiện chứng minh $f_Q(q) = g(q)$ bằng định lý đổi biến một cách rõ ràng.
>
> **✓ Strengths**
> - Hiểu rất rõ cách biến đổi đại số để làm xuất hiện dạng pivot trong hàm mật độ của trung bình mẫu.
> - Tự lực triển khai chứng minh hoàn chỉnh cho Bài tập 9.10 bằng định lý biến đổi biến (Theorem 2.1.5), chỉ ra Jacobian triệt tiêu và $f_Q(q) = g(q)$ không phụ thuộc $\theta$.
>
> **💡 Deeper notes**
> - Để $Q(T, \theta)$ là một pivot hoàn chỉnh, ngoài việc hàm mật độ $g(q)$ không phụ thuộc vào $\theta$, miền giá trị (support) của $Q(T, \theta)$ cũng cần độc lập với tham số $\theta$.

<br>

<a id="node-33zn53r"></a>

###### Definition 9.2.6 — general method for confidence sets from pivots
<sub>Định nghĩa 9.2.6 — phương pháp tổng quát dựng tập tin cậy từ pivot</sub>

<p align="center"><kbd><img src="assets/kcup2h8a4he.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đã có pivot, câu hỏi là làm sao để xây dựng confidence set.
>
>
>
> Câu trả lời rất đơn giản:
>
>
>
> Đầu tiên ta sẽ tìm hai con số a, b sao cho P_θ(a ≤ Q(𝐗, θ) ≤ b) ≥ 1 - α
>
>
>
> vì là pivot nên distribution của Q(𝐗, θ) không phụ thuộc θ, và a, b không
> phụ thuộc θ thì cái xác suát này sẽ có kết quả không phụ thuộc θ.
>
>
>
> Và sau đó, với mỗi θ0 ∈ Θ thì tập A(θ0) = {𝐱: a ≤ Q(𝐱, θ0) ≤ b} sẽ là
> acceptance region của level α test of H0: θ = θ0. Là sao?
>
>
>
> → Thì bởi vì cái test accept H0 khi Q(𝐗, θ0 thỏa ∈ [a,b] sẽ có:
>
>
>
> P_θ(reject H0) = 1 - P_θ(accept H0) = 1 - P_θ(Q(𝐗, θ0) ∈ [a,b])
>
>
>
> mà P_θ(Q(𝐗, θ0) ∈ [a,b]) ≥ 1-α ⇨ 1-P_θ(Q(𝐗, θ0) ∈ [a,b]) ≤ α
>
>
>
> ⇨ P_θ(reject H0) ≤ α → test có acceptance region này là một level α test
>
>
>
> Và tới đây ta dùng Theorem Tautology: Ôn lại theorem này một chút, nó nói
> rằng: Giả sử ta có A(θ0 là một level α acceptance region của bài toán testing
> H0: θ = θ0, ta  có thể dùng nó để xây dựng một interval estimator /
> confidence set có confidence coefficient 1-α:
>
>
>
> Chuẩn bị hàm tập C(𝐱): nhận vào 𝐱, trả ra tập các θ0 thỏa A(θ0) chứa
> 𝐱:
>
>
>
> C(𝐱) = {θ0 ∈ Θ: x ∈ A(θ0)} hay (thay dummies variable θ) {θ ∈ Θ: 𝐱 ∈
> A(θ)}
>
>
>
> Khi đó, C(𝐗) (có thể hiểu như áp cái hàm c(𝐱) lêm 𝐗), ta sẽ có một
> random set, và theorem này nói rằng, cái random set này chính là 1-α
> confidence set.
>
>
>
> Như vậy ở đây, ta sẽ có C(𝐱) = {θ: 𝐱 ∈ A(θ)} = {θ: a ≤ Q(𝐱, θ) ≤ b}
>
>
>
> Và C(𝐗) = {θ: a ≤ Q(𝐗, θ) ≤ b} (hay {θ0: a ≤ Q(𝐗, θ0) ≤ b} cũng
> được) chính là 1-α confidence set for θ.
>
>
>
> Dừng lại chút xíu để nhận định lại:
>
>
>
> A(θ0) = {𝐱: a ≤ Q(𝐱, θ0) ≤ b} là acceptance region level α của bài toán
> testing H0: θ = θ0.
>
>
>
> C(𝐱) = {θ: a ≤ Q(𝐱, θ) ≤ b} là confidence interval / interval estimator có
> confidence coefficient 1-α cho θ.
>
>
>
> Như vậy, cái sự tiện lợi của việc dùng pivotal quantity là, nếu nhìn dưới góc
> độ bài toán hypothesis testing, ta đang muốn tìm bằng chứng (𝐗) để
> accept H0: θ = θ0 thì chỉ cần đợi 𝐱 khiến Q(𝐱, θ0) thuộc [a,b] với xác
> suất sai sót chỉ < α. Ngược lại, trong bài toán interval estimator, thì nếu quan
> sát được 𝐗 = 𝐱, ta sẽ có thể có cái lưới {θ: a ≤ Q(𝐱, θ) ≤ b} để đảm
> bảo θ nằm trong đó với độ tự tin 1-α .
>
>
>
> Và cái tập C(𝐗) = {θ: a ≤ Q(X, θ) ≤ b}, trong trường hợp θ là real value,
> và nếu hàm Q monoton theo θ ở mọi 𝐱 ∈ range 𝐗 thì C(𝐗) sẽ là một
> random interval.
>
>
>
> Để rồi nếu monotone increasing, thì ta có random interval có dạng [L(𝐗,a)
> ≤ θ < U(𝐗,b)] và ngược lại, ta sẽ có dạng [L(𝐗,b) ≤ θ < L(𝐗,a)]

<br>

<a id="node-hmy0ory"></a>

###### Examples 9.2.9 & 9.2.10 — example 9.2.9: exponential mean CI via χ²
<sub>Ví dụ 9.2.9 & 9.2.10 — ví dụ 9.2.9: CI cho kỳ vọng mũ qua χ²</sub>

<p align="center"><kbd><img src="assets/bewu7ffbqkb.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, tiếp nối của 9.2.8. Đại khái là gs nhắc lại trong ví dụ 9.2.3
> mình đã tìm được confidence interval cho mean λ của expo(λ) pdf bằng
> cách invert một LRT có level α của bài toán testing H0: λ = λ0 vs H1: λ ≠
> λ0.
>
>
>
> Trong ví dụ 9.2.8 ta đã thấy Q(𝐗, λ) = c T / λ với T = ΣiXi, c là constant
> bất kì,  là một pivot (distribution của nó không phụ thuộc λ).
>
>
>
> Vậy thì dựa vào kiến thức vừa nói, nếu ta có pivot Q(𝐗, θ), thì bằng
> cách tìm constant a, b sao cho P_θ(a ≤ Q(𝐗, θ) ≤ b) ≥ α thì C(𝐗) = {θ:
> a ≤ Q(𝐗, θ) ≤ b}  chính là 1-α confidence set cho θ.
>
>
>
> Thế thì, áp dụng cái này, cho trước α mong muốn ta sẽ chọn a, b sao cho
> P_θ(a ≤ c T(𝐗) / λ ≤ b) ≥ 1 - α.
>
>
>
> Tuy nhiên, vì ta biết nếu c = 2, thì 2T/λ chính là Chi-square χ²_2n, nên đại
> khái là ta sẽ dùng c = 2, để từ đó có thể tra bảng của Chi-square χ²_2n
> để chọn a, b. Ví dụ như để có con số (1-α) = .95 thì ta cần a = 9.59, b = 34.
> 17
>
>
>
> Khi đó, như lí thuyết đã nói A(λ0) = {𝐱: a ≤ 2T(𝐱)/λ ≤ b} chính là α
> level acceptance  region trong bài toán testing H0: λ = λ0
>
>
>
> Và C(𝐗) = {a ≤ 2 T(𝐗) / λ ≤ b} = { 2T(𝐗)/b ≤ λ ≤ 2T(𝐗)/a } chính
> là 1-α confidence  interval.
>
>
>
> Và ở đây cũng xác nhận việc vừa nói rằng nếu Q là hàm monotone
> increasing  đối với λ với mọi x, thì C(𝐗) sẽ có dạng [L(𝐗, a), U(𝐗,
> b)] và ngược lại nếu Q là  hàm monotone decreasing thì C(𝐗) sẽ có
> dạng [L(𝐗, b), U(𝐗, a)]
>
>
>
> và ở đây Q(λ, t) với t fixed = 2t/λ  là monotone decreasing theo λ ⇨ C(𝐗)
> có dạng [L(𝐗, b) = 2T(𝐗)/b, U(𝐗, a) = 2T(𝐗)/a]

<br>

<a id="node-g9mg0da"></a>

###### Examples 9.2.9 & 9.2.10 — example 9.2.10: normal mean CI with known variance
<sub>Ví dụ 9.2.9 & 9.2.10 — ví dụ 9.2.10: CI cho kỳ vọng chuẩn khi biết phương sai</sub>

<p align="center"><kbd><img src="assets/daf5of8hoc5.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại chút về cách xây dựng confidence interval từ pivot Q(𝐗, θ).
>
>
>
> Ta sẽ tìm a, b sao cho P_θ(a ≤ Q(𝐗, θ) ≤ b) ≥ 1-α, khi đó, A(θ0)
> = {𝐱: a ≤ Q(𝐱, θ0) ≤ b} chính là α level acceptance region của bài toán
> testing H0: θ = θ0. Và như vậy dùng Tautology theorem ta sẽ có
> C(𝐗) = {θ0: a ≤ Q(𝐗, θ0) ≤ b} chính là 1-α confidence set cho θ.
>
>
>
> Thế thì ở đây, ta xem xét lại trường hợp của X1,....Xn ~ normal(μ, σ²)
> và gs nói rằng thật ra ta đã dùng cái vụ pivot này một cách vô tình rồi.
>
>
>
> Cụ thể là, ta đã biết X̄ chính là một normal(μ, σ²/n)
>
>
>
> và (X̄ - μ) / (σ/√n) chính là một standard normal, normal(0,1) có distr
> bution không còn phụ thuộc μ, σ².
>
>
>
> Do đó, cho trước α mong muốn:
>
>
>
> Ta sẽ tìm a, b sao cho P_μ(a ≤ (X̄ - μ) / (σ/√n) ≤ b) ≥ 1-α 
>
>
>
> Với việc Z = (X̄ - μ) / (σ/√n) là normal(0,1) ta có thể tra bảng để 
> có a, b.
>
>
>
> Khi đó, A(μ0) = {x: a ≤ (x̄ - μ) / (σ/√n) ≤ b } sẽ là level α acceptance
> region của bài toán testing H0: μ = μ0
>
>
>
> Và C(𝐗) = {μ: a ≤ (X̄ - μ) / (σ/√n) ≤ b}
>
>
>
> = {μ: b (σ/√n) ≤ (X̄ - μ) /  ≤ a (σ/√n)}
>
>
>
> = {μ: x̄ - aσ/√n ≤ μ ≤ X̄ - bσ/√n}
>
>
>
> chính là 1-α confidence interval cho μ.
>
>
>
> (Dĩ nhiên đây là xét case ta biết σ²)
>
>
>
> Nếu không biết σ².
>
>
>
> Thì ta có thể dùng cách khác, một pivot khác: Đó là ta biết (X̄ - μ) / (S/√n)
> sẽ là một Student t bậc tự do n-1: tn-1, cũng có distribution không phụ thuộc 
> μ, σ 
>
>
>
> Khi đó, tương tự, ta sẽ chọn a, b sao cho P_θ(a ≤ Tn-1 ≤ b) = 1-α 
>
>
>
> từ đó, C(X) = {μ: a ≤ (X̄ - μ) / (S/√n) ≤ b}
>
>
>
> = {μ: a (S/√n) ≤ X̄ - μ ≤ b (S/√n)}
>
>
>
> = {μ: a (S/√n) ≤ X̄ - μ , X̄ - μ ≤ b (S/√n)}
>
>
>
> = {μ: μ ≤ X̄ - a (S/√n) , X̄ - b (S/√n) ≤ μ}
>
>
>
> = {μ: X̄ - b (S/√n) ≤ μ ≤ X̄ - a (S/√n)}
>
>
>
> chính là 1-α confidence interval cho μ 
>
>
>
> ====
>
>
>
> Vì tính đối xứng của normal (0,1) và student t bậc n-1, đại khái là ta có thể
> chỉ cần tìm a, tức tìm a sao cho P_μ(-a ≤ Z ≤ a) = 1 - α.
>
> ⇔ 1 - P_μ(-a ≤ Z ≤ a) = α
>
>
>
> ⇔ P_μ(Z ≤ -a U a ≤ Z) = α
>
>
>
> ⇔ 2P_μ(a ≤ Z) = α
>
>
>
> ⇔ P_μ(a ≤ Z) = α/2
>
>
>
> a = z_α/2
>
>
>
> ⇨ confidence interval: {μ: x̄ - z_α/2 σ/√n ≤ μ ≤ x̄ + z_α/2 σ/√n}
>
>
>
> Tương tự, cũng chỉ cần tìm a sao cho P_μ(-a ≤ Tn-1 ≤ a) = 1-α 
>
>
>
> ⇨ a = tn-1_α/2 
>
>
>
> ⇨ confidence interval: {μ: x̄ - tn-1_α/2 s/√n ≤ μ ≤ x̄ + tn-1_α/2 s/√n}

**🔗 See also:** [Theorem 5.3.1 — statement and properties of sample mean and variance](./53_sampling_from_the_normal_distribution.md#node-aytwme7)

<br>

<a id="node-ek0kk9r"></a>

###### Examples 9.2.9 & 9.2.10 — example 9.2.10: normal variance CI via χ²
<sub>Ví dụ 9.2.9 & 9.2.10 — ví dụ 9.2.10: CI cho phương sai chuẩn qua χ²</sub>

<p align="center"><kbd><img src="assets/pez8aisxnn.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, tiếp theo, có thể ôn nhanh chút xíu cái lí thuyết khái quát của việc xây
> dụng confidence interval dựa trên một pivot Q(𝐗, θ):
>
>
>
> Lí thuyết nói rằng nếu có Q(𝐗, θ), bằng cách chọn a, b sao cho P_θ(a ≤ Q
> ≤ b) ≥ 1-α với α mong muốn cho trước. thì khi đó, ta sẽ có:
>
>
>
> A(θ0) = {𝐱: a ≤ Q(𝐱, θ0) ≤ b} là level α acceptance region của bài toán
> test H0: θ = θ0
>
>
>
> Vì sao level α? Vì P_θ(reject H0) = 1 - P_θ(accept H0) = 1 - P(𝐗 ∈ A(θ0))
>
>
>
> = 1 - P_θ(a ≤ Q(𝐗, θ0) ≤ b)
>
>
>
> mà a, b được chọn sao cho P_θ(a ≤ Q(𝐗, θ0) ≤ b) ≥ 1-α
>
>
>
> ⇨ 1 - P_θ(a ≤ Q(𝐗, θ0) ≤ b) ≤ 1 - (1 - α) = α.
>
>
>
> ⇨ P_θ(reject H0) ≤ α ⇨ đây là level α test, và A(θ0) là level α acceptance
> region.
>
>
>
> Khi đó, dùng Tautology theorem: Xây dựng C(𝐱) = {θ0: A(θ0) chứa 𝐱}
>
>
>
> = {θ0: 𝐱 ∈ A(θ0)}
>
>
>
> = {θ0: a ≤ Q(𝐱, θ0) ≤ b}
>
>
>
> ⇨ C(𝐗) = {θ0: a ≤ Q(𝐗, θ0) ≤ b} chính là 1-α confidence set cho θ
>
>
>
> ====
>
>
>
> Quay lại đây, sau khi đã dùng kiến thức này để tìm confidence interval cho μ.
> Ta có thể tìm luôn cho σ²:
>
>
>
> Dựa trên việc đã biết (n-1)S²/σ² ~ Chi-square bậc n-1 (theo link xem  lại
> theorem)
>
>
>
> Như vậy đây chính là cho ta một đại lượng trục (pivot) Q(𝐗, σ²)
>
>
>
> = (n-1)S²(𝐗)/σ² (ôn lại: pivotal quantity là một function of statistic và
> parameter, (dĩ nhiên cũng là một random variable) có distribution không còn
> phụ thuộc θ)
>
>
>
> Áp dụng cách thức trên, ta có thể chọn a, b sao cho thỏa:
>
>
>
> P_σ²(a ≤ một Chi-square bậc n-1 ≤ b) ≥ (hay =) 1-α
>
>
>
> Tra bảng hay sao đó pdf của Chi-square n-1 ta sẽ có a, b. (chú ý, bằng hay ≥
> thì cũng là như nhau thôi, vì ví dụ tìm cái mốc mà tại đó con số bắt đầu lớn
> hơn x thì cũng chính là tìm cái mốc mà con số nó bằng x)
>
>
>
> Khi đó, C(𝐗) = {σ²: a ≤ (n-1)S²/σ² ≤ b}
>
>
>
> = {σ²: a σ² ≤ (n-1)S² ≤ b σ²}
>
>
>
> = {σ²: (n-1)S² / b ≤ σ² ≤ (n-1)S² / a}
>
>
>
> = {σ: √[(n-1)S² / b] ≤ σ ≤ √[(n-1)S² / a]}
>
>
>
> sẽ chính là 1-α confidence interval của σ²
>
>
>
> ====
>
>
>
> Thế thì đại khái gs nói là, ta có thể chọn a = Chisquare_n-1_1-α/2 và b =
> Chi-square_α/2 (tương tự như z_α/2) để có xác suát mỗi bên bằng nhau.
>
>
>
> Tuy nhiên vì phân phối chisquare không đối xứng nên đại khái là cách chọn a,
> b này có thể không tối ưu.
>
>
>
> -------
>
>
>
> Cuối cùng, gs nói ta cũng có thể tìm ra cái confidence interval của μ và σ²
> cùng lúc (thay vì làm riêng từng cái như trên) dựa trên cái gọi là Bonferonni 
> Inequality

<br>

<a id="node-viuegt2"></a>

###### Example 9.2.11 — monotonicity requirement for connected interval estimators
<sub>Ví dụ 9.2.11 — yêu cầu tính đơn điệu để ước lượng khoảng liên tục</sub>

<p align="center"><kbd><img src="assets/obms40rweo.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là trong phần vừa rồi, ta đã học các xây dựng confidence set dựa
> trên pivotal quantities Q(𝐗, θ). Ôn lại nhanh:
>
>
>
> Theo định nghĩa, pivot là một random variable có được khi áp một function
> lên một statistic và parameter θ, nhưng phân phối của nó lại không còn phụ
> thuộc θ nữa. Khi đó, với α / 1-α cho trước mong muốn, bằng cách chọn a, b
> sao cho P_θ(a ≤ Q(𝐗, θ) ≤ b) ≥ 1-θ thì ta sẽ có A(θ0) = {𝐱: a ≤ Q(𝐱,
> θ0) ≤ b} là một level α acceptance region của bài toán testing H0: θ = θ0.
>
>
>
> (Vì khi đó: 
>
>
>
> sup_θ∈Θ0={θ0} P_θ(reject H0) =
>
>
>
> = P_θ0(reject H0)
>
>
>
> = 1 - P_θ0(accept H0) 
>
>
>
> = 1 - P_θ0(𝐗 ∈ A(θ0))
>
>
>
> = 1 - P_θ0(a ≤ Q(𝐗, θ0) ≤ b) ≤ 1-(1-α) = α
>
>
>
> Do đó theo Theorem Tautology, C(𝐗) = {θ0: a ≤ Q(𝐗, θ0) ≤ b} chính là
> 1-α confidence set của θ.
>
>
>
> Thế thì ta cũng đã biết, khi hàm Q là hàm monotone theo θ với mọi 𝐱 thì
> C(𝐗) sẽ là một interval (có dạng [L(𝐗,a), U(𝐗,b)] khi Q monotone
> increasing và [L(𝐗,b), U(𝐗,a)] khi Q monotone decreasing)
>
>
>
> Thì đại khái là, cho tới nay cách tiếp cận để tìm confidence set từ pivot chủ
> yếu xoay quanh location - scale, (ví dụ như nếu có statistic U ~ fU là
> member của location scale family ứng với location μ, scale σ thì (U - μ) / σ
> sẽ là  rv ~ member chuẩn, có location 0, không còn phụ thuộc μ → chính là
> một pivot)
>
>
>
> Và gs nói trước đó là, thông thường, khi ko biết nên làm gì, thì ta cứ nên
> dùng cách invert một LRT, tuy chưa chắc cho ra một confidence set tối ưu
> nhưng chắc chắn là ko tệ. Tuy nhiên đôi khi cách này khó, thì ta có thể có
> một cách tiếp cận khác.

<br>

<a id="node-imd32vw"></a>

###### Example 9.2.11 — sterne's method and non-monotone acceptance regions
<sub>Ví dụ 9.2.11 — phương pháp Sterne và miền chấp nhận không đơn điệu</sub>

<p align="center"><kbd><img src="assets/43ipg4v3m08.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/hwgh4gt7ba.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái hiểu vầy: Theo lí thuyết Tautology, miễn là ta có A(θ0) là level α
> acceptance region của bài toán testing H0: θ = θ0 thì bằng cách invert cái test
> này, ta sẽ có 1-α confidence set. Có điều nếu muốn kết quả là interval ở dạng
> một đoạn liên tục (chứ không phải là chắp nối nhiều đoạn) thì ta phải dùng
> pivot có tính monotone. Và ví dụ này ông tác giả muốn minh họa là nếu mà có
> A(θ0) level α nhưng ko dựa trên một pivot monotone, thì kết quả sẽ ra interval
> chắp vá.
>
>
>
> Còn cách làm cụ thể trong thì cũng ko có gì khó hiểu: Chỉ cần nhớ ổng đang
> tìm cách xây dựng một level α acceptance region của bài toán testing H0: θ =
> θ0
>
>
>
> Mà level α acceptance region A(θ0) của bài toán testing H0: θ = θ0 là gì:
>
>
>
> Chính là {𝐱: accept H0} với
>
>
>
> sup_θ∈Θ0={θ0} P_θ(reject H0) 
>
>
>
> = P_θ0(reject H0) ≤ α ⇔ 1 - P_θ(accept H0) ≤ α
>
>
>
> ⇔ P_θ0(accept H0) ≥ 1-α
>
>
>
> ⇔ P_θ0(𝐗 ∈ A(θ0)) ≥ 1-α
>
>
>
> Do đó ở đây, A(p0) của bài toán testing H0: p = p0 sẽ có thể được xây như
> sau:
>
>
>
> Tính hết pmf tại các possible value 𝐱 của 𝐗, sau đó, gom những thằng
> có pmf cao nhất vào một tập, dĩ nhiên khi lần lượt bỏ vào tập thì xác suất
> 𝐗 thuộc tập đó sẽ cao dần lên, cho đến khi nào vượt 1-α thì thôi. Khi đó ta
> đã có tập chứa các possible value 𝐱 của 𝐗 mà thỏa P_θ(𝐗 ∈ tập đó)
> ≥ 1-α. Đó chính là một level α acceptance region của bài toán testing H0: p =
> p0. Cái vụ bỏ các 𝐱 vào dần dần theo pmf của chúng đơn giản là cách để
> mau chóng có một tập chứa 𝐱 mà xác suất vượt 1-α mong muốn thôi.
>
>
>
> Và kết quả khi invert cái test có acceptance region này, thì confidence set quả
> thật cũng là các đoạn (vì tham số p là real value), nhưng chúng ko liên tục,
> mà là chắp nối nhiều đoạn. Từ đó minh họa rõ cho ta thấy, vì cách xây dựng
> tập A(p0) như vậy, ko dựa vào một monotone pivot nào, nên confidence set
> cho ra rất xấu xí (dù vẫn đúng là một 1-α confidence set).
>
>
>
> Và phần này, ta sẽ học một cách tiếp cận đảm bảo có được một monotone
> pivot.

<br>

<a id="node-d806mzg"></a>

###### Theorem 9.2.12 — probability integral transform as a uniform pivot
<sub>Định lý 9.2.12 — biến đổi tích phân xác suất thành pivot đều</sub>

<p align="center"><kbd><img src="assets/c0bkvmfzjw.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, như đã nói, mục tiêu là tìm ra một monotone pivot để từ đó ta sẽ có thể
> đảm bảo là cái confidence set xây dựng ra sẽ là một interval đẹp (ko chắp
> nối).
>
>
>
> Thế thì ta sẽ dùng một statistic T có cdf FT(t|θ) và đầu tiên xét case đây là
> biến liên tục.
>
>
>
> Gs nhắc lại trong chapter 2 ta đã học theorem PIT để biết rằng khi ném
> random variable T vào hàm cdf của chính nó, ta sẽ được một rv mới tuân
> theo phân phối uniform(0,1). Theorem này dễ, thử chứng minh lại:
>
>
>
> Gọi U = FT(T|θ), dùng transformation theorem, tìm pdf của U:
>
>
>
> Đầu tiên, FT là cdf của T, dĩ nhiên nó là một monotone -nondecreasing function
> do đó đảm bảo mapping 1-1 giữa T và U: u = FT(t|θ) ⇔ t = FT⁻¹(u|θ)
>
>
>
> Còn nhớ stat110, thầy Joe Blizstein đã dạy: đi tìm distribution của biến liên tục
> thì ta sẽ nên đi tìm cdf của nó, còn của biến rời rạc thì pmf. Đi tìm cdf của U:
>
>
>
> FU(u|θ), theo định nghĩa của cdf, là hàm: P_θ(U ≤ u)
>
>
>
> về bản chất, nó chính là:
>
>
>
> = P_θ({s ∈ Ω: U(s) ≤ u})
>
>
>
> = P_θ({s ∈ Ω: FT(T|θ)(s) ≤ u})
>
>
>
> = P_θ({s ∈ Ω: FT(T(s)|θ) ≤ u}) 
>
>
>
> Mà FT là cdf nên nó monotone non-decreasing như nói ở trên:
>
>
>
> FT(T(s)|θ) ≤ u ⇔ T(s) ≤ FT⁻¹(u|θ)
>
>
>
> ⇨ P_θ({s ∈ Ω: FT(T(s)|θ) ≤ u}) = P_θ({s ∈ Ω: T(s) ≤ FT⁻¹(u|θ)})
>
>
>
> = P_θ(T ≤ FT⁻¹(u|θ))
>
>
>
> = FT(FT⁻¹(u|θ)|θ) theo định nghĩa cdf   
>
>
>
> = u 
>
>
>
> Như vậy FU(u) = P_θ(U ≤ u) = u, đủ để kết luận U ~ uniform(0,1).
>
>
>
> ====
>
>
>
> Chứng minh ý hai của PIT luôn: Nếu ta có F là một valid cdf, thì F⁻¹(U) với U
> ~ unform(0,1) chính là một rv ~ F
>
>
>
> Tức là ta cần chứng minh X = F⁻¹(U) là rv có pdf là F:
>
>
>
> Xét FX(x), theo định nghĩa, = P(X ≤ x), 
>
>
>
> = P({s ∈ Ω: X(s) ≤ x})
>
>
>
> = P({s ∈ Ω: F⁻¹(U)(s) ≤ x})
>
>
>
> = P({s ∈ Ω: F⁻¹((U(s)) ≤ x})
>
>
>
> Nếu F là valid cdf, tức là monotone non-decreasing ta sẽ có:
>
>
>
> F⁻¹((U(s)) ≤ x ⇔ F[F⁻¹((U(s))] ≤ F(x) ⇔ U(s) ≤ F(x)
>
>
>
> = P({s ∈ Ω: U(s) ≤ F(x)})
>
>
>
> = PU(F(x))
>
>
>
> với việc U là uniform(0,1)
>
>
>
> ⇨ PU(F(x)) = F(x)
>
>
>
> Vậy FX(x) = F(x) → chứng minh xong.

**🔗 See also:** [Inverse CDF method — theorem 2.1.10 and probability integral transform](./56_generating_random_sample.md#node-ezy1q8o)

<br>

<a id="node-s0xbsjo"></a>

###### Theorem 9.2.12 — acceptance region and confidence set from CDF pivot
<sub>Định lý 9.2.12 — miền chấp nhận và tập tin cậy từ pivot CDF</sub>

<p align="center"><kbd><img src="assets/qylsy11yyv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/z7800ikc66.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên thử chứng minh vì sao gs nói:
>
>
>
> Nếu α1 + α2 = α, thì tập {t: α1 ≤ FT(t|θ0) ≤ 1 - α2} chính là một level α
> acceptance region của bài toán testing H0: θ = θ0
>
>
>
> P_θ0(reject H0) = 1 - P_θ0(accept H0)
>
>
>
> = 1 - P_θ0(T ∈ {t: α1 ≤ FT(t|θ0) ≤ 1 - α2}}
>
>
>
> = 1 - P_θ0(α1 ≤ FT(T|θ0) ≤ 1-α2)
>
>
>
> = 1 - P(α1 ≤ uniform(0,1) rv ≤ 1-α2)
>
>
>
> = 1 - (FU(1-α2) - FU(α1))
>
>
>
> = 1 - (1 - α2 - α1)
>
>
>
> = 1 - 1 + α2 + α1
>
>
>
> = α
>
>
>
> Vậy P_θ0(reject H0) = α ⇔ sup_θ∈Θ0={θ0} P_θ(reject H0) = α
>
>
>
> ⇨ đây là một size α test, đương nhiên cũng là level α test.
>
>
>
> Như vậy thì A(θ0) = {t: α1 ≤ FT(t|θ0) ≤ 1-α2} là một level α acceptance
> region của bài toán testing H0: θ = θ0.
>
>
>
> Mà FT(T|θ0) là một uniform (0,1), không phụ thuộc θ. Do đó, nó chính
> là một pivot.
>
>
>
> Và như vậy cái mà ta đang có chính là có {𝐱: α1 ≤ Q(𝐗, θ) ≤ α2} 
> = với Q(𝐗, θ) = FT(T(𝐗)|θ) là một pivot.
>
>
>
> Do đó C(𝐗) 
>
>
>
> = {θ: α1 ≤ Q(𝐗, θ) ≤ α2} 
>
>
>
> = {θ: α1 ≤ FT(T|θ) ≤ α2}
>
>
>
> chính là một 1-α confidence set

<br>

<a id="node-9rq2i5l"></a>

###### Theorem 9.2.12 — statement: inverting continuous CDF to find bounds
<sub>Định lý 9.2.12 — phát biểu: đảo ngược CDF liên tục tìm các cận</sub>

<p align="center"><kbd><img src="assets/0ms3dydf2e2r.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem 9.2.12, tương đối khó hiểu, nhưng đại ý là thế này:
>
>
>
> Cho rằng ta có statistic T có cdf liên tục FT(t|θ), và α1 + α2 = α, với α là giá trị 
> cố định từ 0 đến 1. Giả sử với một t ∈ range T.
>
>
>
> Vừa rồi mình đã hiểu vì sao {t: α1 ≤ FT(t|θ) ≤ α2} là một level α acceptance region
> của θ. Dẫn đến thì {θ: α1 ≤ FT(t|θ) ≤ α2} là 1-α confidence set. 
>
>
>
> Thì theorem này chẳng qua chỉ là nói đến cái confidence set này sẽ có thể
> thể hiện ở dạng interval [θL(t), θU(t)] như sau:
>
>
>
> Đơn giản là là ta cần tìm θL sao cho α1 = FT(t|θL), giải ra ta sẽ có θL, nhưng vì
> quá trình này sẽ dính đến t, nên mới ghi nó là θL(t).
>
>
>
> Tương tự, giải tìm θU sao cho α2 = FT(t|θU)
>
>
>
> khi đó ta sẽ có {θ: α1 ≤ FT(t|θ) ≤ α2} = {θ: θL(t) ≤ θ ≤ θU(t)}
>
>
>
> Nhưng cái này chỉ đúng nếu như FT thỏa tính chất α1 = FT(t|θL) < α2 = FT(t|θU))
> ⇔ θL < θU, tức là hàm FT đồng biến (monotone increasing) theo θ.
>
>
>
> Còn nếu như FT nghịch biến theo θ thì α1 < α2 thì phải gán θL cho solution của
> α2 = FT(t|θ) và θU cho solution của α1 = FT(t|θ).

<br>

<a id="node-mg4nskf"></a>

###### Theorem 9.2.12 — monotonicity and interval form derivation
<sub>Định lý 9.2.12 — tính đơn điệu và thiết lập dạng khoảng tin cậy</sub>

<p align="center"><kbd><img src="assets/4uxq65odbqt.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại chút về những gì đã học hôm qua: Điểm băn khoăn mà người ta
> đang bàn tới, là tính monotone của pivot. Là sao. Cần nhớ lại pivot là rv có
> được bởi áp một hàm lên statistic và θ. Q(𝐗, θ) mà distribution của nó lại
> không phụ thuộc θ. Dẫn tới, nếu ta có thể tìm được a, b sao cho:
>
>
>
> P_θ(a ≤ Q(𝐗, θ) ≤ b) ≥ 1-α thì cũng đồng nghĩa là
>
>
>
> tập A(θ0) = {𝐱: a ≤ Q(𝐱, θ0) ≤ b} sẽ có đặc địểm sau:
>
>
>
> Khi xét bài toán testing H0: θ = θ0, và xét một cái test có acceptance region
> là A(θ0) thì ta sẽ thấy rằng sup_θ ∈ Θ0 = {θ0} P_θ(𝐗 ∈ A(θ0)_c)
>
>
>
> = P_θ0(𝐗 ∈ A(θ0)_c) = 1 - P_θ0(𝐗 ∈ A(θ0))  ≤ 1 - (1 - α) = α
>
>
>
> Như vậy, theo định nghĩa, đây là một level α test, A(θ0) là level α
> acceptance region.
>
>
>
> Từ đó, theo Theorem Tautology, ta sẽ có thể xây dựng C(𝐱):
>
>
>
> C(𝐱) = {θ0: 𝐱 ∈ A(θ0)} = {θ0: a ≤ Q(𝐱, θ0) ≤ b}
>
>
>
> thì C(𝐗) = {θ0: a ≤ Q(𝐗, θ0) ≤ b} , hay  {θ: a ≤ Q(𝐗, θ) ≤ b}  chính là
> 1-α confidence set của θ.
>
>
>
> Nói ngắn gọn, cái hay của pivot là một khi ta đã có a, b khiến  P_θ(a ≤
> Q(𝐗, θ) ≤ b) ≥ 1-α
>
>
>
> thì {x: a ≤ Q(𝐱, θ0) ≤ b} là level α acceptance region của bài toán testing
> H0: θ = θ0
>
>
>
> mang ý nghĩa, nếu ta muốn tìm bằng chứng để ko reject H0 (accept H0: θ =
> θ0) thì ta cần 𝐱 xuất hiện trong tập này.
>
>
>
> và {θ: a ≤ Q(𝐱, θ) ≤ b} là 1-α confidence set của θ. Mang ý nghĩa, nếu
> dựa trên quan sát 𝐗 = 𝐱 thì ta có thể kết luận θ nằm trong vùng này
> với độ tin cậy 1-α
>
>
>
> Vấn đề là: Ta cần Q monotone theo θ, vì khi đó cái tập của θ: {θ: a ≤ Q(𝐱,
> θ) ≤ b} mới có thể chuyển thành, thể hiện thành một interval. [L(.), U(.)] Cụ
> thể, nếu Q monotone increasing, ta sẽ có [L(𝐗,a), U(𝐗,b)] và ngược
> lại nếu Q monotone decreasing thì ta sẽ có [L(𝐗,b), U(𝐗,a)]
>
>
>
> Và trong ví dụ trước ta cũng đã thấy một minh họa về việc tạo confidence
> set từ một acceptance region mà ko dựa trên một monotone pivot dẫn đến
> confidence set là các interval chắp nối.
>
>
>
> Tóm lại, yêu cầu đặt ra là xác định pivot, cái này vốn dĩ là có thể nhờ
> location scale family để tìm. Nhưng quan trọng hơn, ta cần pivot monotone.
>
>
>
> Đó là lúc ta mới nhớ về định lý PIT: ném X vào cdf của nó FX sẽ cho ta một
> uniform rv. Nên nếu thằng statistic T có pdf FT còn phụ thuộc θ thì FT(T|θ)
> sẽ chính là một uniform(0,1), có distribution không phụ thuộc θ nữa, để cho
> ta một pivot.
>
>
>
> Đồng thời hàm FT (đóng vai trò như hàm Q) chính là một hàm có phẩm
> chất monotone: **Chú ý**, ta cần nó **monotone theo θ** với mỗi t chứ ko
> phải  là monotone theo t (ta cần Q(𝐱, θ) monotone theo θ với mỗi 𝐱)
>
>
>
> Do đó, nếu ta có α1 + α2 = α cho trước, thì {t: α1 ≤ FT(t|θ0) ≤ 1-α2} sẽ là
> một level α  acceptance region của bài toán testing H0: θ = θ0:
>
>
>
> Vì sup θ∈Θ0={θ0) P_θ(reject H0) = P_θ0(reject H0) = 1 - P_θ0(accept H0)
>
>
>
> = 1 - P_θ0(𝐗 ∈ Acceptance region)
>
>
>
> = 1 - P_θ0(T ∈ {t: α1 ≤ FT(t|θ0) ≤ 1-α2})
>
>
>
> = 1 - P_θ0(α1 ≤ FT(T|θ0) ≤ 1-α2)
>
>
>
> = 1 - P_θ0(α1 ≤ uniform(0,1) ≤ 1-α2)
>
>
>
> = 1 - [FU(1-α2) - FU(α1)]
>
>
>
> = 1 - [1 - α2 - α1]
>
>
>
> = α2 + α1 = α
>
>
>
> Và theo Tautology theorem, {θ0: α1 ≤ FT(t| θ0) ≤ 1-α2} chính là 1-α
> confidence set của θ.
>
>
>
> Và vấn đề chỉ là để chuyển thành dạng [L, U] thì ta sẽ cần giải:
>
>
>
> Nếu FT increasing
>
>
>
> FT(t|θ) = α1 → giải ra θL(t, α1), hay nói trong sách là FT(t| θL(t)) = α1
>
>
>
> và cũng có thể thể hiện bởi pdf của T: ∫-inf:t fT(u| θL(t))du = α1
>
>
>
> FT(t|θ) = 1-α2 → giải ra θU(t, α2), hay viết như trong sách là FT(t|θU(t)) = 1-α2
>
>
>
> thể hiện bởi pdf của T: ∫-inf:t fT(u| θU(t))du = 1-α2
>
>
>
> ⇔ ∫t:inf fT(u| θU(t))du = α2
>
>
>
> Néu FT decreasing.
>
>
>
> FT(t|θ) = 1-α2 → giải ra θL(t, α2), hay FT(t| θL(t)) = 1-α2
>
>
>
> thể hiện bởi pdf của T: ∫-inf:t fT(u| θL(t))du = 1-α2
>
>
>
> ⇔ ∫t:inf fT(u| θU(t))du = α2
>
>
>
> FT(t|θ) = α1 → giải ra θL(t, α1) hay FT(t| θL(t)) = α1
>
>
>
> thể hiện bởi pdf của T: ∫-inf:t fT(u| θU(t))du = α1
>
>
>
> Hay với α1, α2 đã biết gọi chung là θL(t), θU(t) thì [θL(t), θU(t)] chính là 1-α
> confidence interval

<br>

<a id="node-zex540f"></a>

###### Theorem 9.2.12 — example 9.2.13: location exponential parameter CI
<sub>Định lý 9.2.12 — ví dụ 9.2.13: CI cho tham số vị trí phân phối mũ</sub>

<p align="center"><kbd><img src="assets/lig7r5t8p6p.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này áp dụng cái vụ vừa học: Đại khái là ta có random sample X1,..Xn ~ f(x|μ) =
> exp{-(x-μ)}I_[μ, inf)(x)
>
>
>
> Dừng lại chút, cái này là sao? → nó chính là cách để integrate range của x vào trong
> công thức hàm pdf luôn: Ta còn nhớ:
>
>
>
> pdf của expo(β): f(x|β) = (1/β)exp(-x/β), với 0 ≤ x ≤ inf, β > 0
>
>
>
> thế thì exp{-(x-μ)I_[μ, inf)(x)} chính là tương đương với:
>
>
>
> exp{-(x-μ)} 0 ≤ x-μ ≤ inf, β = 1
>
>
>
> Đây là thành viên của location family exp(1) ứng với location μ.
>
>
>
> Có nghĩa là, f(x) = exp{-x/1} là standard member của family, ứng với location 0
>
>
>
> thì f(x - μ) = exp(-(x-μ)) là member của family ứng với location μ.
>
>
>
> Tiếp, khi đó Y = min_i {Xi} là sufficient statistic for μ (cái này trong các phần trước đã
> chứng minh rồi), có pdf fY(y|μ) = nexp[-n(y-μ)] I_[μ, inf)(y)
>
>
>
> Giữ α fixed, ta sẽ define μL(y) và μU(y) thỏa:
>
>
>
> ∫μU(y):y nexp[-n(y-μU(y))] du = α/2
>
>
>
> ∫y:inf nexp[-n(y-μL(y))] du = α/2
>
>
>
> Dựng lại chút: Chỗ này là sao vậy?
>
>
>
> Ôn lại (kết nối với cái note lí thuyết mà mình mới hệ thống lại) thì sẽ thấy ở đây gs
> Casella đang làm gì:
>
>
>
> Theo lí thuyết, ta đã nói là nếu có statistic T, thì FT(T|θ) chính là một pivot, và và từ
> đó, nếu có α1 + α2 = α mong muốn thì A(θ0) = {t: α1 ≤ FT(t|θ0) ≤ 1-α2} chính là level
> α acceptance region của bài toán testing H0: θ = θ0. Và tautology theorem cho ta
> C(T) = {θ0: α1 ≤ FT(T|θ0) ≤ 1-α} chính là 1-α confidence set của θ0. Để rồi tùy vào
> việc FT(t|θ) là hàm monotone increasing hay decreasing đối với θ mà ta sẽ giải FT(t|
> θU(t)) = 1-α2 hoặc α1 và FT(t| θL(t)) = α1 hoặc 1-α2 để có thể thể hiện confidence
> set ở dạng interval [θL(t), θU(t)] Hơn nữa, cũng có thể thể hiện ở dạng pdf của T:
>
>
>
> FT(t| θU(t)) = ∫-inf:t fT(u| θU(t)) du =1-α2 hoặc α1
>
>
>
> ⇔ ∫t:inf fT(u| θU(t)) du = α2 hoặc ∫-inf:t fT(u| θU(t)) du = α1
>
>
>
> FT(t| θL(t)) = ∫-inf:t fT(u| θL(t)) du = α1 hoặc 1-α2
>
>
>
> ⇔ ∫-inf:t fT(u| θL(t)) du = α1 hoặc ∫t:inf fT(u| θL(t)) du = α2
>
>
>
> Vậy thì ở đây, Y chính là đóng vai T:
>
>
>
> Và cho α1 = α2 = α/2 thì cơ bản ta khỏi cần quan tâm FY tăng hay giảm
>
>
>
> nếu FT tăng: ∫y:inf fY(u| μU(y)) du = α/2 và ∫-inf:y fY(u| μL(y)) du = α/2
>
>
>
> nếu FT giảm: ∫-inf:y fY(u| μU(y)) du = α/2 và ∫y:inf fY(u| μL(y)) du = α/2
>
>
>
> thì hai cái này là giống nhau, vì ∫-inf:t fT(u| μU(t)) du = α/2 cũng tương đương ∫t:inf
> fT(u| vU(t)) du = α/2. Và ∫t:inf fT(u| μL(t)) du = α/2 cũng tương đương với ∫-inf:t fT(u|
> μL(t)) du = α/2.
>
>
>
> Vậy hệ cần giải là:
>
>
>
> ∫-inf:y fY(u| μU(y)) du = α/2 và ∫y:inf fY(u| μL(y)) du = α/2
>
>
>
> nhưng support set của Y là [μ, inf) nên ∫-inf:y fY(u| μU(y)) du = ∫μU(y):y fY(u| μU(y))
> du
>
>
>
> vậy hệ cần giải là:
>
>
>
> ∫μU(y):y fY(u| μU(y)) du = α/2 và ∫y:inf fY(u| μL(y)) du = α/2
>
>
>
> Thay pdf của Y vô sẽ giúp hiểu vì sao sách ghi vậy.
>
>
>
> ∫μU(y):y nexp[-n(u-μU(y))] du = α/2
>
>
>
> và ∫y:inf nexp[-n(u-μL(y))] du = α/2
>
>
>
> -----
>
>
>
> Thế thì thử giải hai phương trình tích phân này: (nhớ chú ý u,du chỉ là dummies
> variable, μU(y) là kí hiệu cho cận dưới - Under của μ, và nó sẽ là hàm theo y, giống
> như θU(t) là cận dưới cho θ, là hàm theo t vậy)
>
>
>
> Phương trình 1:
>
>
>
> ∫μU(y):y nexp[-n(u-μU(y))] du = α/2
>
>
>
> ⇔ n ∫μU(y):y exp[-n(u-μU(y))] du = α/2
>
>
>
> ⇔ n [nguyên hàm của exp[-n(u-μU(y))]] | μU(y):y = α/2
>
>
>
> ⇔ n [exp[-n(u-μU(y))] / (-n)] | μU(y):y = α/2
>
>
>
> ⇔ - exp[-n(u-μU(y))]  | μU(y):y = α/2
>
>
>
> ⇔ - exp[-n(y-μU(y))] + exp[-n(μU(y)-μU(y))] = α/2
>
>
>
> ⇔ - exp[-n(y-μU(y))] + 1 = α/2
>
>
>
> ⇔ 1 - exp[-n(y-μU(y))] = α/2 → như trong sách
>
>
>
> ⇔ 1 - α/2 = exp[-n(y-μU(y))]
>
>
>
> ⇔ log(1 - α/2) = -n(y-μU(y)) = -ny + nμU(y))
>
>
>
> ⇔ log(1 - α/2) / n + y = μU(y))
>
>
>
> ⇔ μU(y)) = y + (1/n) log(1 - α/2) → giống trong sách.
>
>
>
> Phương trình 2:
>
>
>
> ∫y:inf nexp[-n(u-μL(y))] du = α/2
>
>
>
> ⇔ n ∫y:inf exp[-n(u-μL(y))] du = α/2
>
>
>
> ⇔ n [nguyên hàm của exp[-n(u-μL(y))]] | y:inf = α/2
>
>
>
> ⇔ n [exp[-n(u-μL(y))] / (-n)] | y:inf = α/2
>
>
>
> ⇔ -exp[-n(u-μL(y))] | y:inf = α/2
>
>
>
> ⇔ -exp[-n(inf-μL(y))] + exp[-n(y-μL(y))] = α/2
>
>
>
> ⇔ 0 + exp[-n(y-μL(y))] = α/2
>
>
>
> ⇔ exp[-n(y-μL(y))] = α/2 → giống trong sách.
>
>
>
> ⇔ -n(y-μL(y)) = log (α/2)
>
>
>
> ⇔ -y + μL(y)) = (1/n) log (α/2)
>
>
>
> ⇔ μL(y)) = y + (1/n) log (α/2) → giống trong sách.
>
>
>
> Như vậy: 1-α confidence interval cho μ cần tìm chính là:
>
>
>
> C(Y) = [μL(Y), μU(Y)]
>
>
>
> = {μ:  Y + (1/n) log (α/2) ≤ μ ≤ Y + (1/n) log(1 - α/2)}

<br>

<a id="node-4qv2i8o"></a>

###### Theorem 9.2.12 — numerical inversion of CDF equations
<sub>Định lý 9.2.12 — giải số các phương trình đảo ngược CDF</sub>

<p align="center"><kbd><img src="assets/hnznuqgyggc.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý đoạn này tạm hiểu là gs lưu ý rằng ta chỉ cần giải tìm θL(t), θU(t) dựa
> trên giá trị thực sự quan sát được của t (tức là t = T(𝐱)). Tức là ý gs nói
> rằng, ta ko cần phải đi tìm cái hàm θL(t), θU(t) mà chỉ là lắp giá trị quan sát
> được của T, ví dụ T = t0 vào, và giải ra hai CON SỐ θL(t0) và θU(t0) mà thôi.
>
>
>
> Và việc giải cái này, không cần phải giải ra analytically mà có thể numerically.
> Là sao ? Tạm hiểu ý gs nói là vì trong theorem chẳng có ý nào bắt buộc
> nghiệm giải ra phải là giải từ công thức toán học, nên ta có thể giải hai cái
> phương  trình này theo lối numerically cũng được, thì vẫn sẽ có 1-α
> confidence interval. (giải theo lối numerically thì mình có thể liên hệ với tối ưu
> hóa, ví dụ giải Ax = b mà theo lối analytically thì ta sẽ tính A⁻¹, nhân với b.
> Nhưng nếu giải theo thuật toán iteratively thì ta sẽ tạo chuỗi {xi} tiến dần về x
> = A⁻¹ b, đó chính là numerically,

<br>

<a id="node-96jhc8n"></a>

###### Theorem 9.2.14 — inverting discrete CDFs via stochastic ordering
<sub>Định lý 9.2.14 — đảo ngược CDF rời rạc qua thứ tự ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/by0jss48xqv.png" width="80%"></kbd></p>

> [!NOTE]
> Nhớ lại về việc construct một confidence interval từ invert một cdf.
>
>
>
> Với statistic T là biến liên tục, thì nếu ta có α1 + α2 = α, thì {t: α1 ≤ FT(t|θ0) ≤
> 1-α2} là  một level α acceptance region của bài toán testing H0: θ=θ0.
>
>
>
> Vì sup_θ∈Θ0={θ0} P_θ(reject H0) = P_θ0(reject H0) = 1 - P_θ0(accept H0)
>
>
>
> = 1 - P_θ0(T ∈ {t: α1 ≤ FT(t|θ0) ≤ 1-α2}) = 1 - P_θ0(α1 ≤ FT(T|θ0) ≤ 1-α2)
>
>
>
> = 1 - P(α1 ≤ Uniform(0,1) ≤ 1-α2)
>
>
>
> = 1 - [FU(1-α2) - FU(α1)]
>
>
>
> = 1 - (1 - α2 - α1)
>
>
>
> = α2 + α1 = α
>
>
>
> Vậy đây là cái test có size α (cũng là level α) của bài toán accept H0: θ = θ0
>
>
>
> Và từ đó, theo Tautology theorem, {θ0: α1 ≤ FT(t|θ0) ≤ θ1} chính là 1-α
> confidence set. Từ đó, tùy vào việc FT(t|θ) là hàm monotone increasing hay
> decreasing theo  θ mà ta sẽ giải FT(t|θL(t)) = α1 hay 1-α2 và FT(t|θU(t)) = 1-α2
> hay α1 để có một interval [θL(t), θU(t)]
>
>
>
> Thế thì ở đây, nếu statistic T là biến rời rạc. thì FT(T|θ0) không phải là uniform để
> mà áp dụng lập luận trên vì ta sẽ ko thể có:
>
>
>
> P_θ0(α1 ≤ FT(T|θ0) ≤ 1-α2) = P(α1 ≤ Uniform(0,1) ≤ 1-α2), từ đó ko thể cho ra
> kết quả tập {t: α1 ≤ FT(t|θ) ≤ α2} là level α acceptance region test của bài toán
> testing H0: θ = θ0
>
>
>
> Thay vào đó là tập này {t: FT(t|θ0) ≥ α1 và FbarT(t|θ0) ≥ α2} sẽ là level α
> acceptance region của bài toán testing H0: θ = θ0.
>
>
>
> Trong đó FbarT(t|θ0) là hàm define bởi P_θ0(T ≥ t), chú ý, do đó FbarT(t|θ0)
> không bằng 1 - FT(t|θ0) với T là biến rời rạc đâu nhé, vì cả hai thằng ko phải là
> bù nhau, vì chúng để có chứa pmf tại t.
>
>
>
> Chứng minh:
>
>
>
> sup_θ∈Θ0={θ0} P_θ(reject H0) = P_θ0(reject H0) = 1 - P_θ0(accept H0)
>
>
>
> = 1 - P_θ0(α1 ≤ FT(T|θ0) và α2 ≤ FbarT(T|θ0))
>
>
>
> Dùng định lí De Morgan nói rằng 1 - P(A ∩ B) = P(Ac U Bc):
>
>
>
> = P_θ0(α1 > FT(T|θ0) U α2 > FbarT(T|θ0))
>
>
>
> ≤ P_θ0(α1 > FT(T|θ0)  + P_θ0(α2 > FbarT(T|θ0))
>
>
>
> = P_θ0(FT(T|θ0 < α1)  + P_θ0(FbarT(T|θ0) < α2)
>
>
>
> ≤ P_θ0(FT(T|θ0 ≤ α1)  + P_θ0(FbarT(T|θ0) < α2)
>
>
>
> Dùng P_θ0(FT(T|θ0 ≤ α1) ≤ α1, P_θ0(FbarT(T|θ0) ≤ α2) ≤ α2 do tính chất  "
> stochastically greater than uniform" của FT(t) và FbarT(t)
>
>
>
> (tính chất này là sao, mình sẽ chứng minh lại trong note kế tiếp)
>
>
>
> ≤ α1 + α2 = α
>
>
>
> Như vậy {t: FT(t|θ0) ≥ α1 và FbarT(t|θ0) ≥ α2} sẽ là level α acceptance region
> của bài toán testing H0: θ = θ0
>
>
>
> Nên theo Tautology theorem, {θ0: α1 ≤ FT(t|θ0), α2 ≤ FbarT(t|θ0)} chính là 1-α
> confidence set của θ. (sách viết sai dấu).
>
>
>
> Ta sẽ tìm cách đưa về dạng [θL(t), θU(t)]:
>
>
>
> Biện luận như sau:
>
>
>
> a) Nếu FT đồng biến, thì FbarT nghịch biến, khi đó
>
>
>
> Giải α1 = FT(t|θ), giả sử ra θ=θ1. Khi đó, vì FT đồng biến nên muốn α1 ≤ FT(t|θ)
> thì θ1 phải ≤ θ. Nên nghiệm của α1 ≤ FT(t|θ) là θ1 ≤ θ. Như vậy việc giải α1 =
> FT(t|θ) sẽ cho ra cái chặn dưới, hay thể hiện bởi: α1 = FT(t|θL(t))
>
>
>
> Tương tự, giải phương trìmh α2 = FbarT(t|θ), giả sử ra nghiệm θ = θ2. Thì vì
> FbarT nghịch biến nên để α2 ≤ FbarT(t|θ) thì θ phải < θ2. Do đó, θ2 chính là
> chặn trên, hay và thể hiện bởi: α2 = FbarT(t| θU(t))
>
>
>
> Như vậy nếu FT đồng biến, ta sẽ giải hai phương trình α1 = FT(t|θL(t)) và α2 =
> FbarT(t|θU(t)) để tìm ra [θL(t), θU(t)]
>
>
>
> b) Nếu FT nghịch biến, thì FbarT đương nhiên đồng biến lập luận tương tự:
>
>
>
> Giải α1 = FT(t|θ) giả sử ra θ = θ1, vì FT nghịch biến, nên để α1 ≤ FT(t|θ) thì θ ≤
> θ1 Nên θ1 chính là chặn trên, θU(t). Nên mới nói α1 = FT(t| θU(t))
>
>
>
> Giải α2 = FbarT(t|θ) giả sử ra θ = θ2, vì FTbar đồng biến nên để α2 ≤ FbarT(t|θ)
> thì θ2 phải ≤ θ. Nên θ2 chính là chặn dưới, tức θL(t). Vậy α2 = FbarT(t| θL(t))
>
> Nói về cái vụ "stochastically greater than a uniform"
>
>
>
> Đại khái cái này có nghĩa là, nếu ta có X là biến rời rạc có cdf FX, thì đặt Y =
> FX(X) thì phân phối của Y sẽ có tính chất FY(y) ≤ y Khác với nếu X là biến liên
> tục, thì Y = FX(X) chính là một uniform và FY(y) chính là cdf của uniform(0,1), = y.
> Còn ở trên là dấu "≤" thay vì dấu "=", do đó gọi là "stochastically greater than
> uniform"
>
>
>
> Cái lí do có chữ greater là vì:
>
>
>
> FY(y) ≤ y thì cũng chính là FY(y) ≤ FU(y) với FU là cdf của Uniform(0,1)
>
>
>
> ⇔ P(Y ≤ y) ≤ P(U ≤ y) với U là rv ~ Uniform(0,1)
>
>
>
> thay y bằng a, b, x, ε gì đó vẫn đúng:
>
>
>
> P(Y ≤ ε) ≤ P(U ≤ ε)
>
>
>
> ⇔ 1 - P(Y > ε) ≤ 1 - P(U > ε)
>
>
>
> ⇔ P(Y > ε) ≥ P(U > ε)
>
>
>
> VÀ Ý NGHĨA CỦA CHỮ GREATER LÀ Ở CHỖ NÀY: VÌ CÁI TÍNH CHẤT NÀY NÓ
> DẪN ĐẾN VIỆC XÁC SUẤT MỘT BIẾN Y ĐƯỢC TẠO RA TỪ FX(X) CÓ GIÁ TRỊ
> LỚN HƠN ε NÀO ĐÓ LUÔN LỚN HƠN XÁC SUẤT MỘT UNIFORM CÓ GIÁ TRỊ
> LỚN HƠN CON SỐ ĐÓ.
>
>
>
> VÀ NÓ CÓ NGHĨA LÀ, VỀ MẶT THỐNG KÊ, THÌ GIÁ TRỊ CỦA Y LUỐN ÍT NHẤT
> LÀ BẰNG HOẶC HƠN U. NHƯNG VÌ ĐÂY LÀ RANDOM VARIABLE VỚI NHAU,
> NÊN TA KO THỂ NÓI Y GREATER THAN U NÊN PHẢI NHÉT VÀO CÁI CHỮ "
> STOCHASTICALLY" (NGẪU NHIÊN)  LÀ VẬY.
>
>
>
> Chứng minh thì dễ thôi
>
>
>
> Vì X là biến rời rạc, ta gọi tập support set của nó là tập finite các giá trị SX = {x1,..
> ..xk} với x1 < x2 < .. xk
>
>
>
> Và vì Y = FX(X) nên tập support set của Y cũng là tập các giá trị rời rạc SY = {y1,.
> ...yk} với yi = FX(xi). Và vì hàm FX là cdf nên nó cũng non-decreasing giúp ta có
> y1 ≤ y2 ≤ ...≤ yk
>
>
>
> Ta cần chứng minh FY(y) ≤ y.
>
>
>
> Gọi y* là gía trị trong tập {y1,..}  sao cho nó là giá trị lớn nhất nhưng không vượt
> quá y.
>
>
>
> Thế thì xét FY(y), theo định nghĩa là P(Y ≤ y),
>
>
>
> cũng chính là Σ_{yj ∈ SY, yj ≤ y} P(Y = yj)
>
>
>
> cũng bằng Σ{y1,..,y*} P(Y = y), = P(Y ≤ y*) = FY(y*)
>
>
>
> Vậy FY(y) = FY(y*)
>
>
>
> P(Y ≤ y) = P(Y ≤ y*)
>
>
>
> Xét P(Y ≤ y*)
>
>
>
> nó = P(FX(X) ≤ FX(x*)) (x* là cái mà FX(x*) = y*, hay nói cách khác x* = FX⁻¹(y*)
>
>
>
> có bản chất là P({s ∈ Ω: FX(X)(s) ≤ FX(x*)})
>
>
>
> = P({s ∈ Ω: FX(X(s)) ≤ FX(x*)})
>
>
>
> mà hàm FX non-decreasing nên FX(X(s)) ≤ FX(x*) ⇔ X(s) ≤ x*
>
>
>
> Và như vậy {s ∈ Ω: FX(X(s)) ≤ FX(x*)} = {s ∈ Ω: X(s) ≤ x*}
>
>
>
> ⇨ P({s ∈ Ω: FX(X)(s) ≤ FX(x*)}) = P({s ∈ Ω: X(s) ≤ x*})
>
>
>
> và cái này chính là P(X ≤ x*) cũng là FX(x*) và nó chính là y*
>
>
>
> Vậy: P(Y ≤ y*) = y*
>
>
>
> ⇨ P(Y ≤ y) = y*, mà y* theo định nghĩa thì là số lớn nhất trong tập SY mà ko
> vượt quá y, nên ta có y* ≤ y
>
>
>
> Vậy P(Y ≤ y) ≤ y. Chứng minh xong

<br>

<a id="node-z5eytsr"></a>

###### Theorem 9.2.14 — example 9.2.15: setting up Poisson parameter CI
<sub>Định lý 9.2.14 — ví dụ 9.2.15: thiết lập CI cho tham số Poisson</sub>

<p align="center"><kbd><img src="assets/0g17267vo2sv.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, áp dụng vô ví dụ này thế nào. X1,...Xn là random sample từ Poisson population
> parameter λ và Y = ΣiXi, Y ~ Poisson(nλ), là sufficient statistic cho λ.
>
>
>
> Để quá trình áp dụng được trơn tru, có lẽ nên ôn lại phần lí thuyết đã học hôm qua.
> Đại khái là ta đang ở trong bối cảnh là muốn DỰA TRÊN MỘT MONOTONE PIVOT
> để xây dựng được confidence set có dạng một INTERVAL Vắn tắt chút xíu: Trước đó,
> ta đã biết về việc dùng pivot, là rv có dạng Q(𝐗, θ) mà distribution của nó không
> phụ thuộc θ. Để rồi nếu xác định được a,b sao cho với α mong muốn cho trước thì
> P_θ(a ≤ Q(𝐗, θ) ≤ b) ≥ 1-α thì khi đó với bài toán testing H0: θ = θ0, tập A(θ0) =
> {𝐱: a ≤ Q(𝐱, θ) ≤ b} chính là một level α acceptance region, để rồi theo Tautology
> theorem, C(𝐗) = {θ: a ≤ Q(𝐗, θ) ≤ b} chính là 1-α confidence set của θ. Rồi sau
> đó, tùy vào việc hàm Q monotone increasing / decreasing theo θ với mọi x thì ta sẽ
> giải tìm L(𝐗, a hoặc b) và U(𝐗, b hoặc a) để có interval có dạng [L(𝐗),
> U(𝐗)].
>
>
>
> Thế rồi, location scale family cho ta một cách tiếp cận để tìm pivot. Bên cạnh đó còn
> một cách tiếp cận khác. Dùng theorem PIT. Nói rằng nếu ta có X ~ FX thì FX(X) ~
> Uniform(0,1). Nên nếu ta có statistic T, thì FT(T|θ) sẽ là uniform(0,1) rv, có distribution
> không phụ thuộc θ. Từ đó, với case liên tục thì ta có theorem giúp xây confidence set
> của θ đại khái là như sau: là nếu có α1 + α2 = α thì dựa vào pivot FT(T|θ), thì {t: α1 ≤
> FT(t|θ0) ≤ 1-α2} chính là level α acceptance region của bài toán testing H0: θ = θ0.
> Để rồi, theo Tautology, {θ: α1 ≤ FT(t|θ) ≤ 1-α2} chính là 1-α confidence set của θ.
> Tương tự, tùy vào FT là hàm monotone increasing hay decreasing đối với θ, thì ta sẽ
> giải các hệ phương trình để tìm ra chặn trên và chặn dưới, giúp thể hiện confidence
> set ở dạng một interval. Cụ thể là nếu FT monotone increasing thì α1 = FT(t|θL(t)) và
> 1-α2 = FT(t|θU(t)). Ngược lại nếu FT monotone decreasing thì α1 = FT(t|θU(t)) và 1-α
> = FT(t|θL(t)).
>
>
>
> Rồi, bây giờ ta mới tiến sang case biến rời rạc. Vấn đề là với biến rời rac, thì không
> có chuyện nếu X ~ FX thì FX(X) là uniform(0,1), để rồi, cdf của nó tại θ, tức P(FX(X) ≤
> θ) bằng đúng θ. Trong case liên tục thì ta có điều này, nên mới dùng nó để chứng
> minh cái tập {t: α1 ≤ FT(t|θ0) ≤ α2} là size α acceptance region của bài toán testing
> H0: θ = θ0 Còn trong discrete case, ta sẽ ko làm vậy được.
>
>
>
> Thay vào đó ta mới dựa trên tính chất gọi là "**stochastically greater than uniform**" của
> một biến rời rạc được tạo thành bởi áp cdf của X lên chính nó: P(FX(X) ≤ ω) ≤ ω
> (không phải là dấu bằng như của case liên tục). Và với FbarX(u) được định nghĩa là
> = P(X ≥ u) thì FbarX(X) cũng có tính stochastically greater than uniform, nên
> P(FbarX(X) ≤ ε) ≤ ε.
>
>
>
> Từ đó, ta có thể chứng minh một theorem nói rằng, nếu ta có statistic T với cdf FT và
> define hàm FbarT(t|θ) = P_θ(T ≥ t) như trên thì tập sau đây sẽ là level α acceptance
> region của bài toán testing H0: θ = θ0:
>
>
>
> A(θ0) = {t: α1 ≤ FT(t|θ) và α2 ≤ FbarT(t|θ)}
>
>
>
> Khúc này mình sẽ chứng minh lại luôn:
>
>
>
> sup_θ ∈ Θ0={θ0) P_θ(reject H0) = P_θ0(reject H0)
>
>
>
> = 1 - P_θ0(accept H0) = 1 - P_θ0(T ∈ A(θ0)
>
>
>
> = 1 - P_θ0(α1 ≤ FT(T|θ) ∩ α2 ≤ FbarT(T|θ))
>
>
>
> Tại đây dùng một định lí chuyển xác suất của intersection của hai event thành xác
> suất của union của complement (phần bù của nó): De Morgan theorem: (A ∩ B)c = Ac
> U Bc  ⇨ P[(A ∩ B)c] = P(Ac U Bc) ⇔ 1 - P(A ∩ B) = P(Ac U Bc)
>
>
>
> ⇨ .. = P_θ0(α1 > FT(T|θ) U α2 > FbarT(T|θ))
>
>
>
> Dùng thêm định lí P(A U B) ≤  P(A) + P(B)
>
>
>
> ⇨ .. ≤ P_θ0(α1 > FT(T|θ)) + P(α2 > FbarT(T|θ))
>
>
>
> viết lại cho thuận mắt
>
>
>
> = P_θ0(FT(T|θ) < α1) + P(FbarT(T|θ) < α2)
>
>
>
> Với tính chất stochastic greater than uniform của FT(T|θ), và FbarT(T|θ) thì ta có
> P_θ0(FT(T|θ) < α1) ≤ α1 và P(FbarT(T|θ) < α2) ≤ α2
>
>
>
> .. ≤ α1 + α2 = α
>
>
>
> Như vậy đã chứng minh được A(θ0) là một level α acceptance region của bài toán
> testing H0: θ = θ0.
>
>
>
> Và do đó, again, theo Tautology theorem. thì C(T) = {θ: α1 ≤ FT(T|θ), α2 ≤ FbarT(T|θ)}
> chính là 1-α confidence set của θ.
>
>
>
> Để rồi ta sẽ chuyển sang dạng [L(𝐗), U(𝐗)] bằng cách giải các phương trình:
>
>
>
> Nếu FT monotone increasing theo θ với mọi t, khi đó, theo định nghĩa cua FbarT thì
> nó sẽ  monotone decreasing theo θ với mọi t:
>
>
>
> thì giải α1 = FT(t|θ) sẽ cho ta chặn dưới, nói cách khác α1 = FT(t|θL(t)) và giải α2 =
> FbarT(t|θ) sẽ cho ta chặn trên, nói cách khác α2 = FbarT(t|θU(t))
>
>
>
> Ngược lại, nếu FT monotone decreasing thì giải α1 = FT(t|θ) sẽ cho ta chặn trên
> θU(t) và giải phương trình α2 = FbarT(t|θ) sẽ cho ta chặn dưới θL(t).
>
>
>
> =====
>
>
>
> Bây giờ sau khi đã nhớ lại lí thuyết, ta sẽ áp dụng vào bài toán này: Thì Y là tổng Xi,
> là một sufficient statistic, có cdf FY là cdf của Poisson(nλ). Thế thì áp dụng lí thuyết
> trên ta sẽ có A(λ0) = {y: α1 ≤ FY(y|λ0), α2 ≤ FbarY} là level α acceptance region của
> bài toán testing H0: λ = λ0. Để rồi C(Y) = {λ: α1 ≤ FY(Y|λ), α2 ≤ FbarY(Y|λ)} chính là
> 1-α confidence set của λ.
>
>
>
> Và với giá trị quan sát được Y = y0, α1 = α2 = α/2, ta sẽ giải hai phương trình:
>
>
>
> alpha 1 = α/2 = FY(y0|λ) và α2 = α/2 = FbarY(y0|λ)
>
>
>
> Việc còn phải làm là xem FY(y|λ) là hàm monotone increasing hay decreasing theo λ
> để xác định cái nào là chặn trên hay dưới
>
>
>
> Vậy phải xem lại cdf của Poisson. Ta có pmf của X ~ Poisson(λ) fX(x) = P(X=x)
>
>
>
> = exp(-λ) λ^x / x!
>
>
>
> ⇨ cdf FX(x) = P(X ≤ x) = Σk=0,1,..x exp(-λ) λ^k / k!
>
>
>
> và FbarX(X) = P(X ≥ x) = Σk=x,x+1,..inf exp(-λ) λ^k / k!
>
>
>
> Áp dụng vào đây, với giá trị quan sát Y = y0 ta sẽ cần giải phương trình:
>
>
>
> FY(y0|λ) = Σk=0,1,..y0 exp(-nλ) (nλ)^k / k! = α/2
>
>
>
> FbarY(y0|λ) = Σk=y0,y0+1,..inf exp(-nλ) (nλ)^k / k! = α/2
>
>
>
> Đây chính là hai phương trình 9.2.16 trong sách.

**🔗 See also:** [HPD regions — poisson HPD versus equal-tailed credible set](./93_methods_of_evaluating_interval_estimators.md#node-yh9h8wy)

<br>

<a id="node-s6r23qr"></a>

###### Theorem 9.2.14 — example 9.2.15: connecting Poisson CDF to χ²
<sub>Định lý 9.2.14 — ví dụ 9.2.15: liên hệ CDF Poisson với χ²</sub>

<p align="center"><kbd><img src="assets/5quhpos80r3.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs nhắc lại ví dụ 3.3.1 nói về một quan hệ giữa Gamma và Poisson
> distribution: Nếu X ~ Γ(**α**, β) thì với mọi x: P(X ≤ 𝐱) = P(Y ≥ **α**) với Y ~
> Pois(𝐱/β) (lúc đó mình tạm bỏ qua chưa note chứng minh)
>
>
>
> Ở đây ta đang có Y ~Pois(nλ), và đang giải hai phương trình:
>
>
>
> FY(y0|λ) = α/2 và FbarY(y0|λ) = α/2
>
>
>
> FY(y0|λ) theo định nghĩa, chính là P_λ(Y ≤ y0), = 1 - P_λ(Y > y0), và vì Y discrete
> nên cái này = 1 - P_λ(Y ≥ y0 + 1)
>
>
>
> Và 3.3.1 giúp ta có, vì Y ~ Pois(nλ) coi như Pois(2nλ/2) (2nλ đóng vai x, 2 đóng
> vai β)
>
>
>
> Thì khi đó gọi X là Γ(y0+1, 2) thì P_λ(Y ≥ y0 + 1) chính là P(X < 2nλ)
>
>
>
> ⇨ 1 - P_λ(Y ≥ y0 + 1) = 1 - P(X < 2nλ)  = P(X ≥ 2nλ)
>
>
>
> Tới đây gs Casella lại liên hệ Γ với Chi-Square nữa: χ²_p chính là Γ(p/2,2) Nên
> Γ(y0+1, 2) chính là χ²_2(y0+1), là Chi-quare bậc tự do 2(y0 + 1).
>
>
>
> Nên thành ra phương trình cần giải FY(y0|λ) = α/2 chính là P(X ≥ 2nλ) = α/2 cũng
> là P(χ²_2(y0+1) ≥ 2nλ) (Vì X là rv ~ Γ(y0+1, 2), cũng là ~ χ²_2(y0+1))
>
>
>
> Và dùng cdf của χ²_2(y0+1), giúp ta giải ra λ:
>
>
>
> P(χ²_2(y0+1) ≥ 2nλ) = α/2
>
>
>
> ⇔ 2nλ = χ²_2(y0+1),α/2
>
>
>
> ⇔ λ = χ²_2(y0+1),α/2 / 2n
>
>
>
> Cái chỗ này dễ lú, phải hiểu thế này, χ²_2(y0+1) chỉ là kí hiệu ám chỉ X trong
> phương trình P(X ≥ 2nλ) = α/2 là một biến thuộc phân phối Chi-square có bậc tự
> do 2(y0 + 1), y như khi nếu như X là Normal(0,1) thì ta sẽ viết phương trình là
> P(Normal(0,1) ≥ 2nλ) = α/2 vậy, χ²_2(y0+1) nó chỉ là kí hiệu của Chi-square
> distribution.
>
>
>
> Rồi, giả sử như X là Normal(0,1), mà mình hay dùng kí hiệu là Z, thì phương trình
> cần giải sẽ là P(Z ≥ 2nλ) = α/2, và ta đã biết, dùng bảng tra pdf của  Normal 0,1,
> thì cái mốc mà 2nλ cần bằng để P(Z ≥ 2nλ) = α/2 chính là / hay được kí hiệu là
> Z_α/2
>
>
>
> Thì tương tự như vậy, ở đây X là Chi-square bậc tự do 2(y0 + 1), kí hiệu
> χ²_2(y0+1)  (thay cho Z) thì cái mốc giá trị mà 2nλ cần bằng để P(Z ≥ 2nλ) = α/2
> chính là hay được kí hiệu là χ²_2(y0+1)_α/2, hay χ²_2(y0+1), α/2, chỉ vậy thôi.
>
>
>
> Do đó 2n λ = χ²_2(y0+1), α/2
>
>
>
> ⇨ λ = (1/2n) χ²_2(y0+1), α/2
>
>
>
> Và hoàn toàn tương tự ta sẽ giải ra cái mốc trên.
>
>
>
> Đáng lí nên có bước biện luận là FY(y|λ) là hàm monotone increasing .
> decreasing để biết hai cái mốc này cái nào là λL(y0) cái nào là λU(y0) nữa.
> Nhưng cũng dễ thôi. Có thể làm theo calculus, hoặc dùng story của phân phối
> Poisson.
>
>
>
> Phân phối Posson(λ), còn nhớ trong Stat110 với gs Joe, ta biết story của nó là
> rate of event. ví dụ số lần xuất hiện của một event trong một khoảng thời gian.
> Nếu và λ đóng vai tỉ lệ xuất hiện, nên dễ thấy này tăng lên, thì trong 1 khoảng
> thời  gian nhất định, số event xuất hiện sẽ tăng lên.
>
>
>
> Do đó xét FY(y|λ) = P_λ(Y ≤ y) với y fixed, thì khi λ tăng, tức tỉ lệ xuất hiện tăng
> thì xác suất để Y nhỏ hơn con số y fixed sẽ nhỏ lại, vì Y sẽ có xu hướng tăng lên
> do nó là số lần event xuát hiện mà. Như vậy dễ thấy FY(y|λ) là monotone
> decreasing đối với λ. Do đó λ mà ta có được ở phương trình đầu chính là chặn
> trên λU(y0) và cái kia là λL(y0)

**🔗 See also:** [Gamma distribution — cdf derivation and Poisson relation](./33_continuous_distribution.md#node-ip8ufue)

<br>

<a id="node-p5oozlt"></a>

###### Theorem 9.2.14 — example 9.2.15: numerical calculation of Poisson interval
<sub>Định lý 9.2.14 — ví dụ 9.2.15: tính toán số cho khoảng tin cậy Poisson</sub>

<p align="center"><kbd><img src="assets/kgul9dprrdi.png" width="80%"></kbd></p>

> [!NOTE]
> Còn khúc nhỏ này, đại khái
> là gs cho ví dụ thôi

<br>

<a id="node-n5w17cn"></a>

###### Bayesian intervals — frequentist vs Bayesian interpretation of intervals
<sub>Khoảng Bayes — so sánh cách diễn giải khoảng theo cổ điển và Bayes</sub>

<p align="center"><kbd><img src="assets/517nau9ga2s.png" width="80%"></kbd></p>

> [!NOTE]
> Qua **Bayesian** **Interval**, đoạn này nhấn mạnh lại một ý rất quan
> trọng. đó là bữa giờ, ta luôn nói theo kiểu: interval "bao trùm"
> parameter, thay vì nói parameter "nằm trong" interval. Là bởi vì, bữa
> giờ, cái interval là cái random, có dạng [L(𝐗), U(𝐗)], gọi là
> random interval, hay nếu nói ở dạng khái quát C(𝐗) thì nó là
> random set.
>
>
>
> Cụ thể lấy ví dụ nếu ta quan sát y0 = 6, thì một cái 90% confidence
> interval cho λ sẽ là 0.262 ≤ λ ≤ 1.184. Khi đó, gs nói ta **DỄ BỊ CÁM
> DỖ** bởi việc gọi là / nói là "**Xác suất λ nằm trong đoạn [0.262, 1.184]
> là 90%**".
>
>
>
> Tuy nhiên, theo trường phái thống kê cổ điển, **NÓI VẬY LÀ HOÀN
> TOÀN SAI**. Vì ta nhớ, theo trường phái này, θ là FIXED BUT
> UNKNOWN, không phải random quantity, thành ra, nếu quan sát
> thấy y0, từ đó xác định được  hai random variable trong random
> interval sẽ có phân phối cụ thể là Chi-square bậc mấy (2y0 và
> 2(y0+1)  từ đó xác định được hai cái χ²_2y0, .95 và χ²_2(y0+1), .
> 05 để có được [0.262, 1.184]
>
>
>
> Thì cho trước một khoảng như vậy, thì một là λ nằm trong đó, hai là
> nó nằm ngoài, đồng nghĩa xác suất này chỉ là 100% hoặc 0%.
>
>
>
> CÁCH HIỂU ĐÚNG, NHƯ ĐÃ NÓI, **PHẢI CHÚ TRỌNG VÀO CÁI
> RANDOM INTERVAL**. Tức là xác suất cái random interval [L(X), U(X)]
> = [χ²_2Y,.95, χ²_2(Y+1),.05] CHỨA λ LÀ 90%.
>
>
>
> Điều này có nghĩa là: **NẾU XÉT MỌI POSSIBLE VALUES CỦA HAI
> RANDOM VARIABLE χ²_2Y,.95, χ²_2(Y+1),.05 KHI CHO Y NHẬN
> MỌI POSSIBLE VALUE y CỦA NÓ. NHƯ VẬY, THÌ SẼ CÓ 90% CÁC
> GIÁ TRỊ y CỦA Y (*) TẠO RA CÁC CẶP χ²_2y,.95, χ²_2(y+1) GIÚP
> TẠO RA MỘT KHOẢNG SẼ CHỨA λ**.
>
>
>
> Nếu Y là biến liên tục, thì ta có thể hiểu ý (*) theo cách: tạo vô số lần
> random sample Y từ phân phối của nó, thì sẽ có 90% lần được giá trị
> y khiến tạo ra khoảng [χ²_2y,.95, χ²_2(y+1)] chứa λ.

<br>

<a id="node-1agxnpl"></a>

###### Bayesian intervals — posterior distribution and credible set definition
<sub>Khoảng Bayes — định nghĩa phân phối hậu nghiệm và tập đáng tin</sub>

<p align="center"><kbd><img src="assets/jj4bmpky0m.png" width="80%"></kbd></p>

> [!NOTE]
> Giờ nói về trường phái Bayesian, nhớ lại chút xíu. Trong Bayesian, người
> ta coi parameter là random variable, thay vì fixed but unknown. Mà đã là rv,
> thì dĩ nhiên có distribution. Thế thì, phân phối của nó gọi là prior distribution,
> kí hiệu π(θ). Nhưng khi quan sát thấy dữ liệu 𝐗 = 𝐱, thì ta có thể dùng
> định lí Bayes f(𝐱|θ)π(θ) = π(θ|𝐱)f(𝐱) ⇨ π(θ|𝐱) = f(x|θ)π(θ)/f(𝐱)
> để có được phân phối của θ dựa trên giá trị quan sát được của 𝐗. Đó
> được gọi là posterior distribution của θ. Và cũng vì vậy mà trường phái này
> đặt tên là Bayesian.
>
>
>
> Thế thì trong chap 7, mình đã học cái gọi là Bayes estimator. Estimator
> được định nghĩa là một function của random sample W(𝐗) được xây
> dựng nhằm mục đích dựa trên quan sát thấy 𝐗 = 𝐱, ta sẽ có một suy
> luận về giá trị của θ: W(𝐱) Điển hình là các các tiếp cận như method of
> moment, maximum likelihood estimator Ví dụ, với MLE, thì function W đó
> chính là: θ^_mle = argmax_θ L(θ|𝐱), mang ý nghĩa: dựa trên gía trị quan
> sát thấy 𝐗 = 𝐱 thì θ nào trong không gian Θ sẽ có độ hợp lí lớn nhất
> dựa trên quan sát thấy 𝐱. Nên θ^_mle(𝐗) = argmax_θ L(θ|𝐗)Vậy thì qua Bayes estimator, vì coi θ như random variable, nên nó có
> distribution prior distribution π(θ) và posterior distribution π(θ|𝐱). Và **ĐỐI
> DIỆN VỚI MỘT DISTRIBUTION THÌ ĐIỀU HỢP LÍ LÀ DÙNG MEAN CỦA
> NÓ, DĨ NHIÊN SẼ LÀ MỘT CON SỐ CỐ ĐỊNH**. Và đó **CHÍNH LÀ ĐỊNH
> NGHĨA CỦA BAYES ESTIMATOR**: θ^_B(𝐗) = E[θ|𝐗]
>
>
>
> Vậy quay lại đây, với việc coi θ như random variable thì trường phái
> **BAYESIAN CHO PHÉP NÓI: XÁC SUẤT θ NẰM TRONG MỘT KHOẢNG
> NÀO ĐÓ**. Lúc này, khoảng là cố định, và yếu tố random đến từ θ. Và ví dụ
> như xét xác suất λ ∈ [.262, 1.184] thì ta sẽ tính nó với xác suất posterior
> của λ: π(λ|𝐱), không phải với prior distribution.
>
>
>
> Và để nhấn mạnh sự khác nhau giữa hai khoảng của hai trường phái, thì
> Bayesian gọi nó là **CREDIBLE SET / INTERVAL.**
>
>
>
> Định nghĩa chính thức của một credible set đơn giản là **bất kì tập con nào
> của Θ**. Và ta sẽ có cái gọi là **CREDIBLE PROBABILITY của A** được định
> nghĩa là:
>
>
>
> P(θ ∈ A|𝐱) = ∫_A π(θ|𝐱)dθ

<br>

<a id="node-ahces3c"></a>

###### Bayesian intervals — example 9.2.16: poisson posterior with Gamma prior
<sub>Khoảng Bayes — ví dụ 9.2.16: hậu nghiệm Poisson với tiên nghiệm Gamma</sub>

<p align="center"><kbd><img src="assets/fm0s6ccmsp6.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, ví dụ này cho X1,..Xn là iid Pois(λ) và cho rằng prior distribution của 
> λ là Γ(a,b). Thì khi đó posterior pdf của λ là π(λ| ΣiXi = Σixi) sẽ là 
> Γ(a + Σx, [n + (1/b)]^-1
>
>
>
> Đây là nội dung của bài tập 7.24, thử làm lại cho nhớ:
>
>
>
> Theo lí thuyết vừa ôn lại ban nãy:
>
>
>
> π(λ|𝐱) = f(𝐱|λ)π(λ)/f(𝐱) 
>
>
>
> Với với X1,...Xn là iid Poison(λ) ta có f(𝐱|λ) như sau:
>
>
>
> f(𝐱|λ) = Πi f(xi|λ) (do tính iid)
>
>
>
> = Πi [exp(-λ) λ^xi / xi!]
>
>
>
> = Πi exp(-λ) Πi λ^xi / Πi xi!
>
>
>
> = exp(-Σiλ) λ^(Σixi) / Πi xi!
>
>
>
> = exp(-nλ) λ^(Σixi) / Πi xi!
>
>
>
> Với λ, ta đang giả định prior distribution của nó là  Γ(a,b), nên: 
>
>
>
> π(λ) = [1/Γ(a)b^a] λ^(a-1) exp(-λ/b)   
>
>
>
> Còn f(𝐱) là prior distribution của 𝐗 tại 𝐱, chỉ là constant nào đó, ta ko care
>
>
>
> Như vậy dùng notation tỉ lệ thuận ∝ ta có:
>
>
>
> f(𝐱|λ) ∝ exp(-nλ) λ^(Σixi) λ^(a-1) exp(-λ/b) 
>
>
>
> = exp(-nλ-λ/b) λ^(Σixi+a-1) 
>
>
>
> = λ^(Σixi+a-1) exp(-nλ-λ/b)
>
>
>
> = λ^(Σixi+a-1) exp[-λ(n+1/b)]
>
>
>
> = λ^(Σixi+a-1) exp[-λ(nb+1)/b)]
>
>
>
> = λ^(Σixi+a-1) exp[-λ/[b/(nb+1)]]
>
>
>
> Đây chính là cái ruột (kernel) của công thức pdf của Γ(Σixi+a, b/(nb+1))
>
>
>
> = Γ(Σixi+a, 1/[(nb+1)/b])
>
>
>
> = Γ(Σixi+a, 1/[n+1/b])
>
>
>
> = Γ(Σixi+a, [n+1/b]^-1)
>
>
>
> (những gì còn lại để tạo nên pdf đầy đủ sẽ chỉ là normalizing constant
> mà ta tin chắc là các term liên quan đến 𝐱, không dính tới λ sẽ cùng
> nhau tạo thành)
>
>
>
> Do đó, ta có thể kết luận posterior distribution của λ dựa trên quan sát
> 𝐗 = 𝐱 sẽ chính là Γ(Σixi+a, [n+1/b]^-1) chính là 9.2.19
>
>
>
> Ok, vậy thì đại ý là, để tạo một 1-α CREDIBLE INTERVAL của λ, ta sẽ tìm 
> set đơn giản như sau: 
>
>
>
> Tìm set A sao cho P(λ ∈ A|𝐱) = 1-α 
>
>
>
> set A sẽ là một interval, nên ta biết:
>
>
>
> P(lower bound ≤ λ ≤ upper bound|𝐱) = 1-α
>
>
>
> Nhưng làm vậy thì sẽ đại khái là sẽ hơi khó, vì thật ra mình có thể chọn
> lower bound nào đó, rồi dựa vào pdf của λ, giải phương trình để tìm upper
> bound, hoặc ngược lại.
>
>
>
> Thế thì ở đây gs cho cách làm đơn giản hơn: Dựa trên việc mình biết
> quan hệ của Γ và Chi-square: Chi-square p bậc tự do, kí hiệu χ²_p chính
> là một Γ(p/2,2). Vậy thì ở đây ta có λ là một Γ(Σixi+a, [n+1/b]^-1)
>
>
>
> Dẫn đến, theo location scale family, thì nếu X có pdf/pmd là thành viên của family
> ứng với location μ. scale σ thì X/σ sẽ là rv có pdf là thành viên có scale 1.
> Xem link, trong phần đó, tác giả cũng cho ta biết Γ(α, β) nếu giữ α fixed, thì nó là 
> một scale family với scale param là β. Như vậy distribution của λ là thành viên
> của scale family ứng với scale param = [n+1/b]^-1. Nên như trên, λ / [n+1/b]^-1
> = [n+1/b] λ CHÍNH LÀ THÀNH VIÊN ỨNG VỚI SCALE PARAM = 1.
>
>
>
> Và như vậy cũng dễ hiểu [n+1/b] λ sẽ là thành viên trong họ với scale param = 2.
>
>
>
> Nói cách khác, 2[n+1/b] λ = [2(nb+1)/b] λ CHÍNH LÀ MỘT Γ(Σixi+a, 2)
>
>
>
> Mà như ta cũng biết Γ(p/2,2) chính là χ²_p
>
>
>
> ⇨ [2(nb+1)/b] λ CŨNG CHÍNH LÀ MỘT χ²_2(Σixi+a), TỨC CHI-SQUARE
> BẬC TỰ DO 2(Σixi+a).
>
>
>
> Từ đó, ta có thể tìm khoảng credible dựa theo distribution của CHI-SQUARE, như
> sau:
>
>
>
> Ta muốn tìm khoảng [l, u] sao cho P(l ≤ λ ≤ u) = 1-α 
>
>
>
> Xét riêng vế trái: P(l ≤ λ ≤ u), có bản chất chỉ là:
>
>
>
> P({o ∈ Ω: l ≤ λ(o) ≤ u})
>
>
>
> Mà l ≤ λ(o) ≤ u ⇔ l*(2[n+1/b]) ≤ 2[n+1/b] λ ≤ u*(2[n+1/b])
>
>
>
> ⇨ P({o ∈ Ω: l ≤ λ(o) ≤ u}) = P({o ∈ Ω: l*(2[n+1/b]) ≤ 2[n+1/b] λ ≤ u*(2[n+1/b])})
>
>
>
> = P(L(n,b) ≤ χ²_2(Σixi+a) ≤ U(u,n,b))
>
>
>
> với L(l,n,b) = l*(2[n+1/b]), U(u,n,b) = u*(2[n+1/b])
>
>
>
> Và như vậy, cái khoảng cần tìm l,u trở thành cái khoảng L, U cần tìm sao cho:
>
>
>
> P(L(n,b) ≤ χ²_2(Σixi+a) ≤ U(u,n,b)) = 1 - α 
>
>
>
> Và đây là xác suất của event liên quan đến rv distribution χ²_2(Σixi+a)
>
>
>
> Cách làm rất đơn giản: 
>
>
>
> Chọn mốc L là mốc mà P(χ²_2(Σixi+a) < L) = α/2
>
>
>
> cũng chính là P(χ²_2(Σixi+a) ≥ L) = 1-α/2
>
>
>
> , mốc này chính là đươc kí hiệu là χ²_2(Σixi+a), 1-α/2
>
>
>
> (với một distribution, thì cái mốc k khíến P(X > k) = α thì k = [tên distribution]_α 
> ví dụ ta hay gặp Z ~ normal(0,1), thì mốc P(Z > k) = α thì k = z_α.
>
>
>
> Chọn mốc U là mốc mà P(U < χ²_2(Σixi+a) = α/2, mốc này đựơc kí hiệu là
> χ²_2(Σixi+a), α/2
>
>
>
> Như vậy, P[L ≤ χ²_2(Σixi+a) ≤U]
>
>
>
> = 1 - P(χ²_2(Σixi+a) < L) - P(U <  χ²_2(Σixi+a)) = 1 - α/2 - α/2 = 1 - α NHƯ
> YÊU CẦU.
>
>
>
> Tuy nhiên đây chỉ là khoảng của χ²_2(Σixi+a), tức 2(Σixi+a)λ 
>
>
>
> Ta cần gỉai ra hai cái mốc l,u của λ:
>
>
>
> L(l,n,b) = χ²_2(Σixi+a), 1-α/2 = l*(2[n+1/b]) = l * 2(nb+1)/b
>
>
>
> ⇔ l = **[b/2(nb+1)] χ²_2(Σixi+a), 1-α/2**
>
>
>
> U(u,n,b) = χ²_2(Σixi+a), α/2 = u*(2[n+1/b]) = u * 2(nb+1)/b
>
>
>
> ⇔ u = **[b/2(nb+1)] χ²_2(Σixi+a), α/2**
>
>
>
> Vật 1-α CREDIBLE INTERVAL của λ là: 
>
>
>
> [b/2(nb+1)] χ²_2(Σixi+a), 1-α/2 →  [b/2(nb+1)] χ²_2(Σixi+a), α/2]
>
>
>
> Chính là 9.2.20

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chứng minh chi tiết từ việc tìm posterior, biến đổi scale family sang phân phối Chi-square, đến xác định đúng các phân vị quantile của khoảng tin cậy. Chỉ có một vài nhầm lẫn nhỏ về thuật ngữ và ký hiệu gõ nhầm không ảnh hưởng tới bản chất suy luận.
>
> **🟡 Minor issues**
>
> **1.** *"Còn f(x) là prior distribution của X tại x, chỉ là constant nào đó, ta ko care"*
>
> Thuật ngữ chưa chuẩn xác: f(x) là marginal distribution (phân phối biên/biên duyên) của dữ liệu mẫu X, không phải là 'prior distribution' của X.
>
> **2.** *"f(x|λ) ∝ exp(-nλ) λ^(Σixi) λ^(a-1) exp(-λ/b)"*
>
> Lỗi gõ nhầm vế trái (typo): vế trái phải là posterior pdf π(λ|x) chứ không phải likelihood f(x|λ).
>
> **3.** *"Tuy nhiên đây chỉ là khoảng của X^2_2(Σixi+a), tức 2(Σixi+a)λ"*
>
> Lỗi gõ nhầm biểu thức: biến ngẫu nhiên tương ứng là [2(nb+1)/b]λ chứ không phải 2(Σixi+a)λ (dù ngay dòng tính toán tiếp theo bạn vẫn áp dụng đúng biểu thức 2(nb+1)/b).
>
>
> **✓ Strengths**
> - Tự suy diễn lại kernel của posterior Gamma từ likelihood Poisson và prior Gamma một cách mạch lạc, chính xác.
> - Hiểu sâu sắc và giải thích rõ bản chất scale family để chuyển hóa Gamma(Σx+a, [n+1/b]^-1) thành Chi-square bậc tự do 2(Σx+a).
> - Xác định chính xác các điểm phân vị upper/lower quantile của phân phối Chi-square để tạo nên khoảng 1-alpha cân đối hai phía.
>
> **💡 Deeper notes**
> - Sách gốc có giả định kèm theo: 'assuming that a is an integer' để bậc tự do 2(Σx_i + a) của phân phối Chi-square là một số nguyên dương chuẩn mực, vì bảng tra Chi-square truyền thống thường chỉ lập cho bậc tự do nguyên.

**🔗 See also:** [Coverage vs credible probability — credible probability of Poisson confidence interval](#node-m77g4jo) · [HPD regions — poisson HPD versus equal-tailed credible set](./93_methods_of_evaluating_interval_estimators.md#node-yh9h8wy)

<br>

<a id="node-fo5vh2r"></a>

###### Bayesian intervals — example 9.2.16: credible vs confidence interval
<sub>Khoảng Bayes — ví dụ 9.2.16: so sánh khoảng đáng tin và khoảng tin cậy</sub>

<p align="center"><kbd><img src="assets/l5tdsmc51.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đại khái là gs nói nếu lấy a = b = 1 thì ta sẽ có 2(n+1)λ sẽ là
> một Chi-square_2(Σx+1), và làm giống ví dụ 9.2.15 (nơi ta cũng lấy
> ví dụ này, nhưng tìm confidence interval) với n = 10, Σx = 6, thì ta
> sẽ có 90% credible interval là [.299, 1.077].
>
>
>
> Kết quả này hơi khác so với kết quả confidence interval mà ta giải
> ra ở bài đó: [.262, 1.184].
>
>
>
> Và gs cho biết, nếu ta lấy tính và vẽ hai cái này với các observed
> value của Σx khác nhau, thì ta sẽ thấy credible set NGẮN HƠN
> cũng như ĐIỂM CUỐI CỦA NÓ GẦN 0 HƠN, điều này được cho
> là phản ánh cái prior distribution của λ

<br>

<a id="node-kdyn56v"></a>

###### Coverage vs credible probability — distinct mathematical definitions
<sub>Bao phủ vs đáng tin — các định nghĩa toán học phân biệt</sub>

<p align="center"><kbd><img src="assets/swyp3fc3e4m.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/drkp2ozsvjn.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là chỗ này gs nhấn mạnh cần phân biệt ý nghĩa khác nhau của
> credible probability và coverage probability.
>
>
>
> Như đã biết, credible probability của một credible interval là xác suất mà
> parameter (theo Bayesian, là random variable) nằm trong interval đó, với
> phân phối của parameter là posterior distribution π(θ|𝐱).
>
>
>
> Nếu gọi A là credible interval thì nó là P(θ ∈ A) = ∫_A π(θ|𝐱)dθ
>
>
>
> Trong khi đó, coverage probability, nhớ lại một chút về khái niệm này: Nó
> là xác suất mà một confidence set, hay confidence interval (là một random
> inverval) che phủ được giá trị thực sự của θ (vốn dĩ là giá trị cố định
> nhưng chưa biết).
>
>
>
> Nếu gói C(𝐗) = [L(𝐗), U(𝐗)] là confidence interval thì coverage
> probability là P_θ(L(𝐗) ≤ θ ≤ U(𝐗)), và đây là xác suất của joint
> event của hai statistic L(𝐗) và U(𝐗).
>
>
>
> (và sẵn nói luôn, nếu lấy infimum: inf_θ P_θ(L(𝐗) ≤ θ ≤ U(𝐗)) thì
> chính là confidence coefficient của interval estimator / confidence interval.
> [L(𝐗), U(𝐗)]
>
>
>
> Thế thì quay lại, đây, dễ hiểu điều tác giả nói, cái credible probability là
> xác xuất của một event liên quan đến random variable θ, tuân theo
> posterior distrib π(θ|𝐱), mà dĩ nhiên là cũng sẽ liên đới tới prior
> distribution π(θ) **được** **chọn. Do đó, NÓ ÍT NHIỀU PHẢN ẢNH NIỀM
> TIN BAN ĐẦU của experimenter khi chọn prior distribution của θ.**
>
>
>
> Và việc ta có P(θ ∈ A) = 90% sẽ mang ý nghĩa là: θ có phân phối xác
> suất khiến nếu lấy **ngẫu nhiên giá trị của nó vô số lần thì 90% nó sẽ nằm
> trong khoảng A này**.Trong khi đó, coverage probability là xác suất che phủ được θ mang giá
> trị cố định của random interval [L(𝐗), U(𝐗)], lại liên quan đến
> distribution của 𝐗. Và xác suất coverage 90% sẽ mang ý nghĩa là: nếu
> ta sampling giá trị của **X vô số lần thì 90% giá trị quan sát được sẽ tạo
> nên một khoảng L(x), U(x) chứa θ.** Do đó, chính là ý giáo sư Casella nói
> ở câu "**reflect the uncertainty in the sampling procedure**"
>
>
>
> Thằng Gemini có cái ví von rất hay mình copy của nó:
>
>
>
> **Frequentist** (Coverage Probability): **Đánh giá sự rủi ro của CÔNG CỤ
> ĐO LƯỜNG** (Sampling procedure). Tham số $\\θ$ là cái **cọc sắt đóng
> cứng trên đất**. Cái **Interval** là cái vòng. Mày **ném vòng vô số lần**
> (lấy mẫu $X$ vô số lần), **90% số vòng sẽ trúng cọc.**
>
>
>
> **Bayesian** (Credible Probability): **Đánh giá sự bất định** của **CHÂN
> LÝ** (True parameter). Cái Interval là một **cái lồng sắt mày vừa đóng
> xuống đất** (dựa vào Data 𝐗 đã cố định). Tham số θ là **con chim
> bay lượn ngẫu nhiên** (dựa trên Prior + Data = Posterior). Mày khẳng
> định có **90% khả năng con chim đang đậu** trong cái lồng này.
>
>
>
> Đoạn cuối gs Casella nói về quan điểm của ông về hai trường phái thống
> kê: ko có cái nào ưu việt hơn cái nào. Mà tùy hoàn cảnh mà vận dụng.

<br>

<a id="node-m77g4jo"></a>

###### Coverage vs credible probability — credible probability of Poisson confidence interval
<sub>Bao phủ vs đáng tin — xác suất đáng tin của khoảng tin cậy Poisson</sub>

<p align="center"><kbd><img src="assets/gongd3cb5nd.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này, đại ý là vầy:
>
>
>
> Gs xét (để so sánh) hai cái:
>
>
>
> Cái thứ nhất: Lấy cái 1-α confidence interval của λ mà ta đã làm ở ví dụ
> trước (cái vụ dùng tính chất "stochastically greater than uniform" để xây
> dựng level α acceptance region của bài toán testing H0: λ = λ0 và sau đó
> dùng Tautology để có C(𝐗) là 1-α confidence set. Rồi lập luận dựa trên
> tính monotone increasing / decreasing của FY(y|λ) để mà giải ra hai cái
> chặn λL(y0) và λU(y0) đó.
>
>
>
> Thế thì gs viết lại cái confidence interval đó ở đây, và xét **CREDIBLE
> PROBABILITY** của cái tập CONFIDENCE, tức là, xét **XÁC SUẤT BIẾN λ
> NẰM TRONG CÁI CONFIDENCE SET NÀY**.
>
>
>
> Và vẽ giá trị xác suất này khi giá trị quan sát y0, tức Σixi khác nhau.
>
>
>
> Và nhận xét thấy rằng nó GIẢM DẦN. Mình sẽ quay lại nói vì sao nó giảm
> mà ko còn giữ giá trị 1-α.
>
>
>
> Cái thứ hai: Lấy cái 1-α credible interval mà ta vừa làm: là khoảng biến
> ngẫu nhiên  λ theo phân phối posterior π(λ|𝐱) nằm trong đó là 1-α.
>
>
>
> Xác suất credible của cái này DĨ NHIÊN LÀ CỐ ĐỊNH, luôn bằng 1-α. VÌ
> SAO?
>
>
>
> MÌNH HIỂU THẾ NÀY: LÀ **BỞI VÌ KHI MÌNH XÂY DỰNG CÁI KHOẢNG
> CREDIBLE NÀY**, VỚI MỤC TIÊU LÀ **TÌM 1 KHOẢNG** MÀ **XÁC SUẤT
> λ NẰM TRONG ĐÓ**, DỰA TRÊN PHÂN PHỐI POSTERIOR CỦA NÓ, SẼ
> = **1 - α** . ĐỂ RA KẾT QUẢ NHƯ VẬY, thì ĐẠI KHÁI LÀ, **NÓ KHÔNG
> PHỤ THUỘC GIÁ TRỊ CỦA X**.
>
>
>
> Hay nói cách khác, việc ta thiết lập được khoảng
>
>
>
> A = [l = [b/2(nb+1)] χ²_2(Σixi+a), 1-α/2 ; u = [b/2(nb+1)] χ²_2(Σixi+a),
> α/2]
>
>
>
> khiến P(λ ∈ A) = 1-α vốn dĩ đã luôn đối xử với A như khoảng cố định rồi, giá
> trị này  chỉ phụ thuộc phân phối của λ. Do đó, P(λ ∈ A) = 1-α luôn đúng với
> mọi gía trị 𝐱 củau 𝐗 (cũng là với mọi **Σixi**)
>
>
>
> Nhưng vì sao **credible probability** của **confidence interval** của case
> thứ nhất lại thay đổi theo 𝐱: Là vì LÚC XÂY DỰNG RA confidence
> interval, ta KHÔNG COI λ LÀ BIẾN SỐ. Mà chỉ coi nó là số cố định,
> L(𝐗), U(𝐗) mới là biến số. Nên giờ đây ta lại coi λ là biến số, có
> distribution thì khi xét xác suất λ nằm trong khoảng này nó giống như là ta
> **LÀM MỘT ĐẰNG** mà **XÀI MỘT KIỂU** khác vậy,
>
>
>
> Tức là **DÙNG KHÔNG ĐÚNG CÁCH!**, thì dĩ nhiên là ko thể đòi xác suất
> này luôn = 1 - α được. Dùng đúng **cách phải là tiếp tục coi λ là fixed,
> confidence interval mới là random element.
>
>
>
> Và sở dĩ nó giảm khi dùng ko đúng cách là bởi: khi dùng theo cách đó, coi
> λ là biến thì nó bị chi phối bởi prior belief → khiến giá trị của nó bị kéo gần
> về 0**
>
>
>
> Nói chung đại khái nguyên nhân vẫn là ta **thiết kế một đằng mà sử dụng
> một nẻo.**
>
>
>
> Và vì dùng ko đúng cách thì đừng nói nó gì giảm, ko còn giữ giá trị 1-α
> mà thận chí nó còn có thể **TRỞ THÀNH 0 LUÔN**. Và điều này ko có gì
> mâu thuẫn cả, vì đã nói, vì ta dùng sai cách mà.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Bạn đã nắm rất tốt bản chất sự khác biệt triết học giữa Frequentist (Confidence Interval) và Bayesian (Credible Interval), cũng như hiểu đúng vì sao Credible Probability của tập Confidence lại thay đổi theo dữ liệu quan sát thay vì cố định ở mức 1-α.
>
> **🟡 Minor issues**
>
> **1.** *"Và sở dĩ nó giảm khi dùng ko đúng cách là bởi: khi dùng theo cách đó, coi λ là biến thì nó bị chi phối bởi prior belief → khiến giá trị của nó bị kéo gần về 0"*
>
> Giải thích trực giác này chưa chính xác về mặt Bayesian. Khi quan sát thấy tổng quan sát Σx_i tăng rất lớn (tiến ra vô cùng), dữ liệu thực tế (likelihood) sẽ áp đảo hoàn toàn niềm tin ban đầu (prior distribution), chứ prior không thể kéo giá trị về 0 được. Sự lệch và giảm dần của xác suất hậu nghiệm đối với khoảng tin cậy này xuất phát từ sự bất đối xứng trong việc chọn bậc tự do (2Σx và 2(Σx + 1)) khi đảo ngược kiểm định rời rạc bảo thủ của Poisson so với phân phối hậu nghiệm liên tục Gamma.
>
>
> **✓ Strengths**
> - Phân biệt rất rõ ràng hai góc nhìn: Frequentist coi tham số λ là cố định và khoảng ngẫu nhiên, còn Bayesian coi dữ liệu đã cố định và tham số λ là biến ngẫu nhiên tuân theo phân phối hậu nghiệm.
> - Hiểu chính xác vì sao tập Credible luôn giữ xác suất 1-α với mọi x (do được thiết kế tích phân trực tiếp trên posterior để bằng 1-α), trong khi tập Confidence khi bị đánh giá dưới lăng kính Credible thì xác suất đó sẽ phụ thuộc vào dữ liệu quan sát x.
> - Bắt trọn ý nghĩa cốt lõi của ví dụ: hai phương pháp được tối ưu hóa theo hai tiêu chí khác nhau nên không thể đòi hỏi tiêu chí này thỏa mãn tiêu chí kia.
>
> **💡 Deeper notes**
> - Trong bài toán Poisson rời rạc, khoảng tin cậy frequentist (9.2.21) thực chất là khoảng bảo thủ (conservative) với cận trên dùng bậc tự do 2(Σx + 1) để đảm bảo độ bao phủ coverage ≥ 1-α cho mọi λ. Khi Σx → ∞, độ lệch tích lũy giữa các phân vị chi bình phương của khoảng này so với phân phối hậu nghiệm Gamma thực sự khiến credible probability tiến về 0 (như kết quả của Bài tập 9.30).

**🔗 See also:** [Bayesian intervals — example 9.2.16: poisson posterior with Gamma prior](#node-ahces3c)

<br>

<a id="node-h01qtjd"></a>

###### Coverage vs credible probability — visual comparison of probability curves
<sub>Bao phủ vs đáng tin — so sánh trực quan các đường xác suất</sub>

<p align="center"><kbd><img src="assets/af9uxeqdhj.png" width="80%"></kbd></p>

<br>

<a id="node-695tsck"></a>

###### Coverage vs credible probability — pitfalls of cross-evaluating interval criteria
<sub>Bao phủ vs đáng tin — sai lầm khi đánh giá chéo tiêu chí khoảng</sub>

<p align="center"><kbd><img src="assets/q3s1hfomu9l.png" width="80%"></kbd></p>

> [!NOTE]
> Và sau đó,hoàn toàn tương tự, là nếu ta lại lấy **CREDIBLE SET** đem tính
> **COVERAGE PROBABILITY**, thì again, cũng lại là làm một đằng mà xài
> một kiểu: Sai mục đích.
>
>
>
> Do đó ko có gì đảm bảo mọi chuyện còn đúng nữa, cụ thể, khi thay đổi
> **λ, giá trị xác suất này cũng có thể trở thành lớn vô cùng** (việc chứng
> minh cụ thể có thể xem lại sau, nhưng đại ý là vậy)Vì sao "dùng sai mục đích", thì bởi **credible set được thiết kế bằng cách
> coi λ  là random variable có posterior distribution**, trong khi đó **lúc "xài"
> lại đem tính coverage probability, tức là lại coi yếu tố random đến từ hai
> cái chặn**, và coi λ  là fixed, vậy là sai rồi

<br>

<a id="node-s6b012i"></a>

###### Example 9.2.17 — posterior distribution for normal mean
<sub>Ví dụ 9.2.17 — phân phối hậu nghiệm cho kỳ vọng chuẩn</sub>

<p align="center"><kbd><img src="assets/r7z7e9ekcpk.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này gs sẽ minh họa chuyện dùng sai vừa nói.
>
>
>
> Cho X1,...Xn là iid n(θ, σ²) và θ là prior pdf n(μ, τ²) với μ, σ, τ đều đã biết.
> Gs nhắc lại trong ví dụ 7.2.16 ta đã có kết quả: π(θ|x̄) ~ n(δB(x̄),
> Var(θ|x̄) với δB(x̄) và Var(θ|x̄) có công thức như vậy.
>
>
>
> Là sao nhỉ?
>
>
>
> Chỉ cần nhớ Bayes estimator của θ là cái gì: Theo định nghĩa, nó chính là
> mean của posterior distribution của θ, tức π(θ|𝐱), và còn nhớ, estimator là
> function của random sample, và với Bayes estimator ta kí hiệu với chữ B:
> δB(𝐗) (vs MLE: δ_mle(𝐗)) mà function của 𝐗 hay của X̄ thì cơ
> bản là như nhau, nên trong sách ở đây ghi là δB(x̄)
>
>
>
> Thành ra mình biết posterior distribution của θ cũng là normal, thì mình sẽ
> ghi là π(θ|𝐱) ~  normal(δB(𝐗), variance)
>
>
>
> variance thì ta sẽ bàn sau.
>
>
>
> Còn thử chứng minh π(θ|𝐱) cũng là normal:
>
>
>
> π(θ|𝐱) ∝ f(𝐱|θ)π(θ) = Πi f(xi|θ)π(θ)
>
>
>
> = {Πi (1/√2πσ²) exp[-(xi-θ)²/2σ²]} (1/√2πτ²) exp[-(θ-μ)²/2τ²]
>
>
>
> = (1/√2πσ²)^n exp[-Σi(xi-θ)²/2σ²] (1/√2πτ²) exp[-(θ-μ)²/2τ²]
>
>
>
> = (1/√2πσ²)^n (1/√2πτ²) exp[-Σi(xi-θ)²/2σ²] exp[-(θ-μ)²/2τ²]
>
>
>
> Gom lại, ta có thể chỉ ra nó có dạng kernel của normal pdf, và mean và
> variance là gì. Từ đó kết luận posterior distribution là normal. Dĩ nhiên cũng
> sẽ cho ta luôn mean và variance thì mean chính là Bayes estimator δB(𝐗)
>
>
>
> Còn cái variance sẽ kí hiệu là Var(θ|**X)**
>
>
>
> Để kết luận posterior π(θ|𝐱) ~ normal(δB(𝐱), Var(θ|𝐱))
>
>
>
> (hay ghi như trong sách normal(δB(x̄), Var(θ|x̄) cũng được (vì
> một function của x̄ thì cũng là function của 𝐱 thôi)
>
>
>
> Và như θ theo posterior distribution ~ normal(δB(x̄), Var(θ|x̄))
>
>
>
> Từ đó theo location scale theorem, thì vì normal là một location scale family
> các pdf, với location chính là mean, scale chính là standard deviation và θ 
> thuộc thành viên ứng với location δB(x̄), scale là √Var(θ|x̄). Nên 
> [θ - δB(x̄)] / √Var(θ|x̄) thì chính là thành viên chuẩn của family, location
> 0 scale 1, tức là, và do đó, với việc đang xét normal. thì:
>
>
>
> [θ - δB(x̄)] / √Var(θ|x̄) ~ normal(0,1)

**🔗 See also:** [Example 7.2.16 — normal model with Normal prior setup](./72_method_of_finding_estimators.md#node-5ldrh78)

<br>

<a id="node-p26ry6u"></a>

###### Example 9.2.17 — derivation of normal credible interval
<sub>Ví dụ 9.2.17 — thiết lập khoảng đáng tin chuẩn</sub>

<p align="center"><kbd><img src="assets/1iee3qmtoq8.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì vì sao gs nói 1 - α credible set của θ là cái này?
>
>
>
> À thì là vì, nếu xét A là 1-α credible set của θ, thì có nghĩa là credible probability của nó là 1-α, theo định
> nghĩa ta có:
>
>
>
> P(θ ∈ A) = 1-α
>
>
>
> Bản chất của vế trái là: P({s ∈ Ω: θ(s) ∈ A})
>
>
>
> Gọi A có dạng là interval θL, θU: θ(s) ∈ A ⇔ θL ≤ θ(s) ≤ θU
>
>
>
> ⇔ θL - δB(x̄) ≤ θ(s) - δB(x̄) ≤ θU - δB(x̄)
>
>
>
> ⇔ [θL - δB(x̄)] / √Var(θ|x̄) ≤ [θ(s) - δB(x̄)] / √Var(θ|x̄) ≤ [θU - δB(x̄)] / √Var(θ|x̄)
>
>
>
> ⇔ [θL - δB(x̄)] / √Var(θ|x̄) ≤ Z(s) ~ normal(0,1) ≤ [θU - δB(x̄)] / √Var(θ|x̄)
>
>
>
> Vậy P({s ∈ Ω: θ(s) ∈ A})
>
>
>
> = P({s ∈ Ω: [θL - δB(x̄)] / √Var(θ|x̄) ≤ Z(s) ~ normal(0,1) ≤ [θU - δB(x̄)] / √Var(θ|x̄)})
>
>
>
> = P([θL - δB(x̄)] / √Var(θ|x̄) ≤ Z ≤ [θU - δB(x̄)] / √Var(θ|x̄))
>
>
>
> = FZ([θU - δB(x̄)] / √Var(θ|x̄)) - FZ([θL - δB(x̄)] / √Var(θ|x̄))
>
>
>
> Bài toán trở thành tìm θU, θL sao cho:
>
>
>
> = FZ([θU - δB(x̄)] / √Var(θ|x̄)) - FZ([θL - δB(x̄)] / √Var(θ|x̄)) = 1-α
>
>
>
> Chọn [θU - δB(x̄)] / √Var(θ|x̄) sao cho P(Z ≥ [θL - δB(x̄)] / √Var(θ|x̄)) = α/2
>
>
>
> ⇨ [θU - δB(x̄)] / √Var(θ|x̄) = z_α/2
>
>
>
> ⇨ θU = δB(x̄) + z_α/2 Var(θ|x̄)
>
>
>
> Chọn [θL - δB(x̄)] / √Var(θ|x̄) sao cho P(Z ≤ [θL - δB(x̄)] / √Var(θ|x̄)) = α/2
>
>
>
> ⇔ 1 - P(Z > [θL - δB(x̄)] / √Var(θ|x̄)) = α/2
>
>
>
> ⇔ 1 - α/2 = P(Z > [θL - δB(x̄)] / √Var(θ|x̄))
>
>
>
> Và như vậy [θL - δB(x̄)] / √Var(θ|x̄) = z_1-α/2
>
>
>
> Nhưng vì tính đối xứng qua 0 của normal(0,1) nên z_1-α/2, tức là 
>
>
>
> mốc z_1-α/2 mà tại đó P(Z > z_1-α/2) = 1-α/2
>
>
>
> thì **đổi dấu của nó** chính là **mốc mà P(Z < -z_1-α/2) = 1-α/2 (vì tính đối xứng nên cắm
> hai cái mốc đối xứng thì sẽ tạo hai cái đuôi có diện tích bằng nhau)**
>
>
>
> ⇔ α/2 = 1 - P(Z < -z_1-α/2)
>
>
>
> ⇔ α/2 = P(Z ≥ -z_1-α/2)
>
>
>
> ⇨ -z_1-α/2 cũng chính là z_α/2
>
>
>
> ⇨ **z_1-α/2 = -z_α/2.**
>
>
>
> ⇨ [θL - δB(x̄)] / √Var(θ|x̄) = -z_α/2
>
>
>
> ⇨ θL =  δB(x̄) - z_α/2√Var(θ|x̄)
>
>
>
> khi đó P([θL - δB(x̄)] / √Var(θ|x̄) ≤ Z ≤ [θU - δB(x̄)] / √Var(θ|x̄)) = 1 - α/2 - α/2 = 1-α
>
>
>
> Vậy 1-α credible interval A cần tìm chính là [δB(x̄) - z_α/2√Var(θ|x̄), δB(x̄) + z_α/2 √Var(θ|x̄)]

<br>

<a id="node-7bzqqs2"></a>

###### Example 9.2.17 — coverage probability of normal credible interval
<sub>Ví dụ 9.2.17 — xác suất bao phủ của khoảng đáng tin chuẩn</sub>

<p align="center"><kbd><img src="assets/ncbn101k89.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ta sẽ thử đi tính coverage probability của cái 1-α credible interval
>
>
>
> [δB(x̄) - z_α/2√Var(θ|x̄), δB(x̄) + z_α/2 √Var(θ|x̄)]
>
>
>
> Có nghĩa là ta sẽ làm cái việc như sau: Nếu coi đây là một interval estimator
> hay còn gọi là confidence interval, thì coverage probability là gì, có còn là 1-α
> không.
>
>
>
> Cần ôn lại chút: Bản chất của interval estimator, hay confidence interval chỉ là
> một random set / interval C(𝐗) = [L(𝐗), U(𝐗)]. Và có thể hiểu theo
> cách, ta sẽ có được cái này bằng cách app một "set function" hay "interval"
> function c(𝐱) như sau: nhận vào 𝐱, trả ra một tập các θ, hay một đoạn các
> θ chặn bởi hai  đầu là L(𝐱) và U(𝐱). Áp cái hàm này vào random sample
> 𝐗, ta sẽ có một random set, hay random interval C(𝐗) = [L(𝐗), C(𝐗)]
> (y như cái logic hay dùng là áp một function g(𝐱) lên random variable 𝐗,
> sẽ cho ta một random variable mới g(𝐗) vậy
>
>
>
> Thế thì note trước ta đã có [δB(x̄) - z_α/2√Var(θ|x̄), δB(x̄) + z_α/2
> √Var(θ|x̄)] là một 1-α credible set, mang ý nghĩa là khi coi θ như con chim
> bay lượn (random variable), thì dù 𝐗 có observed bằng bao nhiêu (để có
> 𝐱, và x̄) thì xác suất nó đậu vào khoảng này luôn là 1-α.
>
>
>
> Nhưng bây giờ, ta lấy cái khoảng này ra, coi nó như hàm c(𝐱), để áp vào
> 𝐗, thì nó cũng sẽ cho ta một random interval như vừa mới nói:
>
>
>
> C(𝐗) =  [δB(X̄) - z_α/2√Var(θ|X̄), δB(X̄) + z_α/2 √Var(θ|X̄)]
>
>
>
> (chú ý, lúc này x̄ phải ghi là X̄)
>
>
>
> Đây dĩ nhiên là một random interval [L(𝐗), U(𝐗)] với
>
>
>
> L(𝐗) = δB(X̄) - z_α/2√Var(θ|X̄)
>
>
>
> và U(𝐗) = δB(X̄) + z_α/2 √Var(θ|X̄)
>
>
>
> Và ta sẽ đi tính coverage probability của cái interval estimator này.
>
>
>
> Theo định nghĩa, sẽ là P_θ(θ ∈ C(𝐗))
>
>
>
> Điểm mà gs Casella đã nhấn mạnh nhiều lần ban nãy, đó là lúc này ta coi θ là
> fixed và chưa biết, và nó sẽ chi phối phân phối xác suất của 𝐗. Yếu tố ngẫu
> nhiên lúc này là 𝐗, tuân theo  phân phối f(𝐱|θ), nên cái xác suất của event
> này là liên quan đến distribution của 𝐗.
>
>
>
> P_θ(θ ∈ C(𝐗)) =  P_θ(δB(X̄) - z_α/2√Var(θ|X̄) ≤ θ ≤ δB(X̄) + z_α/2
> √Var(θ|X̄))
>
>
>
> dĩ nhiên, ta nên thấy đây là xác suất của joint event:
>
>
>
> P_θ(δB(X̄) - z_α/2√Var(θ|X̄) ≤ θ; θ ≤ δB(X̄) + z_α/2 √Var(θ|X̄))
>
>
>
> Thay công thức của δB(X̄) và Var(θ|X̄) và Đặt γ = σ²/(nτ²)
>
>
>
> δB(X̄) = (σ² / (σ² + nτ²)) μ + (n τ² / (σ² + n τ²)) X̄
>
>
>
> = (σ²/nτ² / (σ²/nτ² + 1)) μ + (1 / (σ²/n τ² + 1)) X̄
>
>
>
> = (γ / (γ + 1)) μ + (1 / (γ + 1)) X̄
>
>
>
> Var(θ|X̄) = σ² τ² / (σ² + nτ²)
>
>
>
> = σ²/nτ² τ² / (σ²/nτ² + 1)
>
>
>
> = γ τ² / (γ + 1)
>
>
>
> = (γ / (γ + 1)) τ²
>
>
>
> (với θ fixed, hai cái này bây giờ chỉ là function của X̄):
>
>
>
> và X̄ như đã biết là normal(θ, σ²/n) ⇨ (X̄ - θ)/ (σ/√n) ~ normal(0,1)
>
>
>
> ⇨ P_θ(δB(X̄) - z_α/2√Var(θ|X̄) ≤ θ ≤ δB(X̄) + z_α/2 √Var(θ|X̄))
>
>
>
> = P_θ((γ / (γ + 1)) μ + (1 / (γ + 1)) X̄ - z_α/2√[(γ / (γ + 1)) τ²] ≤ θ;
>
>
>
> θ ≤ (γ / (γ + 1)) μ + (1 / (γ + 1)) X̄ + z_α/2 √[(γ / (γ + 1)) τ²]) (A)
>
>
>
> a) Xét (γ / (γ + 1)) μ + (1 / (γ + 1)) X̄ - z_α/2√[(γ / (γ + 1)) τ²] ≤ θ
>
>
>
> ⇔ (1 / (γ + 1)) X̄ - θ ≤ z_α/2√[(γ / (γ + 1)) τ²] - (γ / (γ + 1)) μ
>
>
>
> ⇔ (1 / (γ + 1)) X̄ - θ (γ + 1) / (γ + 1) ≤ z_α/2 τ √[γ / (γ + 1)] - (γ / (γ + 1)) μ
>
>
>
> ⇔ (1 / (γ + 1)) [X̄ - θ (γ + 1)] ≤ z_α/2 τ √[γ / (γ + 1)] - (γ / (γ + 1)) μ
>
>
>
> ⇔ (1 / (γ + 1)) [X̄ - θ - θγ] ≤ z_α/2 τ √[γ / (γ + 1)] - (γ / (γ + 1)) μ
>
>
>
> ⇔ (1 / (γ + 1)) [X̄ - θ] ≤ z_α/2 τ √[γ / (γ + 1)] - (γ / (γ + 1)) μ + θγ / (γ + 1)
>
>
>
> ⇔ X̄ - θ ≤ z_α/2 τ √[γ(y+1)] - γμ + θγ
>
>
>
> ⇔ (X̄ - θ) / σ/√n ≤ [z_α/2 τ √[γ(y+1)] - γμ + θγ] / σ/√n
>
>
>
> Nhớ lại γ ta đặt là σ²/nτ² ⇔ (σ/√n)² = γτ² ⇨ σ/√n = τ√γ
>
>
>
> ..⇔ (X̄ - θ) / σ/√n ≤ [z_α/2 τ √[γ(y+1)] - γμ + θγ] / τ√γ
>
>
>
> ⇔ (X̄ - θ) / σ/√n ≤ z_α/2 √(y+1) + (θ - μ)γ / τ√γ
>
>
>
> ⇔ (X̄ - θ) / σ/√n ≤ z_α/2 √(y+1) + γ(θ - μ) / σ/√n
>
>
>
> b) Hoàn toàn tương tự:
>
>
>
> θ ≤ (γ / (γ + 1)) μ + (1 / (γ + 1)) X̄ + z_α/2 √[(γ / (γ + 1)) τ²])
>
>
>
> ⇔ -z_α/2 √(γ+1) + γ(θ - μ) / σ/√n ≤ (X̄ - θ) / σ/√n
>
>
>
> ⇨ Xác suất (A) cần tính =
>
>
>
> P(-z_α/2 √(γ+1) + γ(θ - μ) / σ/√n ≤ (X̄ - θ) / σ/√n ≤ z_α/2 √(γ+1) + γ(θ - μ) /
> σ/√n)
>
>
>
> = P(-z_α/2 √(γ+1) + γ(θ - μ) / σ/√n ≤ Normal(0,1) ≤ z_α/2 √(γ+1) + γ(θ - μ) /
> σ/√n)
>
>
>
> → như trong sách.
>
>
>
> ------
>
>
>
> Và ta sẽ thấy như sau: xác suất này ko những ko còn là 1-α mà nó còn có thể
> không hành sử bình thường:
>
>
>
> Chọn τ = σ/√n ⇨ γ = 1, giúp khoảng này luôn có bề rộng cố định là :
>
>
>
> z_α/2 √(γ+1) + γ(θ - μ) / σ/√n - [-z_α/2 √(γ+1) + γ(θ - μ) / σ/√n]
>
>
>
> = z_α/2 √(γ+1) + γ(θ - μ) / σ/√n + z_α/2 √(γ+1) - γ(θ - μ) / σ/√n]
>
>
>
> = 2 z_α/2 √(γ+1)
>
>
>
> = 2√2 z_α/2
>
>
>
> cho σ/√n → 0 thì γ(θ - μ) / σ/√n → +inf hoặc -inf tùy theo θ > hay < hơn μ.
>
>
>
> Khi đó cái khoảng này, dù bề rộng cố định là, nhưng nó sẽ ở -inf hoặc +inf.
> Hình dung ta lấy một khúc bề rộng cố định áp lên đồ thị hình chuông và trượt nó
> ra hai cái đuôi hình chuông, và xét cái diện tích của hình chuông giữa khúc đó
>
>
>
> Khi đó dễ thấy là phần diện tích này sẽ → 0.
>
>
>
> Trong khi đó, nếu θ = μ thì thì khi đó, cái khung này sẽ nằm ngay đỉnh hình
> chuông và do đó diện tích sẽ dương.
>
>
>
> Nhưng ý nói là: **NẾU TA LẤY CÁI CREDIBLE SET ĐEM DÙNG LÀ
> CONFIDENCE INTERVAL**, thì sẽ giống như lấy cái công thức tính hai cái mốc
> mà 90% con chim θ sẽ đậu vào, đem dùng làm công thức tính ra cái mốc của
> hai đầu lưới dùng để ném vào một cái cọc trên mặt đất: Cơ bản là **HAI
> CHUYỆN ĐÓ CHẢ LIÊN QUAN CON KHỈ GÌ**.
>
>
>
> Và NÓ CHỈ **VÔ TÌNH TỎ RA HUỮ ÍCH** NẾU NHƯ θ = μ, TỨC LÀ, THAM SỐ
> CỦA PRIOR DISTRIBUTION μ (khi coi θ là biến) BẰNG ĐÚNG GIÁ TRỊ CỦA θ
> (khi coi nó là fixed but unknown)
>
>
>
> ĐIỂM CHÍNH CUỐI CÙNG LẠI MUỐN NÓI: VẪN LÀ VÌ **LÚC THIẾT KẾ THÌ LÀM
> MỘT ĐẰNG MÀ LÚC XÀI THÌ XÀI MỘT NẺO**, NÊN TA CÓ CÁI TÌNH HUỐNG
> LÀ TỤI NÓ **CHẢ LIÊN QUAN GÌ NHAU** HẾT. LẤY KHOẢNG CREDIBLE SET
> ĐÊM DÙNNG NHƯ CONFIDENCE INTERVAL HOẶC NGƯỢC LẠI ĐỀU TRỚT
> QUỚT.

<br>

<a id="node-nyh5c4k"></a>

###### Example 9.2.17 — credible probability of frequentist normal confidence interval
<sub>Ví dụ 9.2.17 — xác suất đáng tin của khoảng tin cậy chuẩn cổ điển</sub>

<p align="center"><kbd><img src="assets/0ribs6du7u1.png" width="80%"></kbd></p>

> [!NOTE]
> Khúc sau là làm ngược lại: Dùng cái 1-α confidence interval, đem đi tính  credible probability. Chỉ cần hiểu, nó cũng là cái sự stupid. Vì
> khi thiết kế ra 1-α confidence interval, ta đang cói θ fixed. Nên khi đêm tính credible probability lại chính là đang coi θ là biến. Nên dĩ
> nhiên trớt quớt, chả liên quan mẹ gì. Thành ra xác suất credible cũng ko nhũng ko có lí do gì vẫn giữ giá trị 1-α mà còn hành xử rất tào
> lao.
>
>
>
> Rồi, ta sẽ xét một 1-α confidence interval cho θ: {θ: |θ - x̄| ≤ z_α/2 σ/√n}
>
>
>
> Vì sao đây là 1-α confidence interval?
>
>
>
> Chech P_θ(θ ∈ tập này)
>
>
>
> = P_θ(|θ - X̄| ≤ z_α/2 σ/√n)
>
>
>
> = P_θ(|X̄ - θ| ≤ z_α/2 σ/√n)
>
>
>
> = P_θ(-z_α/2 σ/√n ≤ X̄ - θ ≤ z_α/2 σ/√n)
>
>
>
> = P_θ(-z_α/2 ≤ (X̄ - θ) / σ/√n ≤ z_α/2)
>
>
>
> = P(-z_α/2 ≤ Z ~ Normal(0,1) ≤ z_α/2)
>
>
>
> = 1 - P(Z ≤ -z_α/2) - P(Z ≥ z_α/2)
>
>
>
> = 1 - α/2 - α/2 = 1 - α
>
>
>
> Giờ ta sẽ xét credible interval: {θ: |θ - x̄| ≤ z_α/2 σ/√n} và xem thử credible probability, dĩ nhiên lúc này ta sẽ coi θ như random
> variable có posterior distribution là normal(δB(x̄), Var(θ|x̄)):
>
>
>
> P_x̄(|θ - x̄| ≤ z_α/2 σ/√n)
>
>
>
> = P_x̄(-z_α/2 σ/√n ≤ x̄ - θ ≤ z_α/2 σ/√n)
>
>
>
> = P_x̄(x̄ - z_α/2 σ/√n ≤ θ ≤ x̄ + z_α/2 σ/√n)
>
>
>
> Với θ ~ normal(δB(x̄), Var(θ|x̄))
>
>
>
> ⇨ [θ - δB(x̄)] / √Var(θ|x̄) ~ normal(0,10
>
>
>
> P_x̄(x̄ - z_α/2 σ/√n ≤ θ ≤ x̄ + z_α/2 σ/√n)
>
>
>
> = P_x̄([x̄ - z_α/2 σ/√n] - δB(x̄)] / √Var(θ|x̄) ≤ θ - δB(x̄)] / √Var(θ|x̄) ≤ [x̄ + z_α/2 σ/√n] - δB(x̄)] / √Var(θ|x̄))
>
>
>
> = P_x̄([x̄ - z_α/2 σ/√n] - δB(x̄)] / Var(θ|x̄) ≤ Z ≤ [x̄ + z_α/2 σ/√n] - δB(x̄)] / Var(θ|x̄))
>
>
>
> Biến đổi chút nữa thì sẽ ra như sách thôi

<br>


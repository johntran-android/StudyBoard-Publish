# 3.5 Evidence Approximation

📊 **Progress:** `6` Notes | `7` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**6 note · 1 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Section 3.5 — Introduction to the evidence approximation** · Mục 3.5 — Mở đầu về xấp xỉ evidence | |
| 1 | [Section 3.5 — motivation: limitations of fixed hyperparameters in Bayesian regression](#node-b9cf3zb)<br><sub>Mục 3.5 — động lực: giới hạn của siêu tham số cố định trong hồi quy Bayesian</sub> | [▶ Video 1](https://youtu.be/ycaqhgLsrg8)<br><sub>Tại sao không thể tích phân hoàn toàn theo alpha và beta?</sub> |
| | **Evidence approximation framework** · Khuôn khổ xấp xỉ evidence | |
| 2 | [Evidence framework — step (1/3): fully Bayesian predictive distribution](#node-0sy5yof)<br><sub>Khuôn khổ evidence — bước (1/3): phân phối dự đoán Bayesian đầy đủ</sub> |  |
| 3 | [Evidence framework — step (2/3): approximation via sharply peaked posterior](#node-emrqua3)<br><sub>Khuôn khổ evidence — bước (2/3): xấp xỉ qua hậu nghiệm có đỉnh nhọn</sub> |  |
| 4 | [Evidence framework — step (3/3): point estimation of hyperparameters via evidence](#node-8npf22g)<br><sub>Khuôn khổ evidence — bước (3/3): ước lượng điểm siêu tham số qua evidence</sub> |  |
| | **Full marginalization with conjugate priors** · Tích phân hoàn toàn với tiền nghiệm liên hợp | |
| 5 | [Full marginalization — comparison: gamma priors and Laplace approximation](#node-cq897a6)<br><sub>Tích phân hoàn toàn — so sánh: tiền nghiệm Gamma và xấp xỉ Laplace</sub> |  |
| | **Maximizing the evidence function** · Cực đại hóa hàm evidence | |
| 6 | [Evidence maximization — methods: analytical optimization versus EM algorithm](#node-x5m4676)<br><sub>Cực đại hóa evidence — phương pháp: tối ưu hóa giải tích so với thuật toán EM</sub> |  |

---

<a id="node-nkgulg6"></a>

<br>

<a id="node-b9cf3zb"></a>

## Section 3.5 — motivation: limitations of fixed hyperparameters in Bayesian regression
<sub>Mục 3.5 — động lực: giới hạn của siêu tham số cố định trong hồi quy Bayesian</sub>

> ▶ **Video 1/1** bắt đầu ở note này (note 1/6) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/qjaliil2od.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/dgmom608noo.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể tóm tắt nhanh vài ý chính: Khi tiếp cận bài toán regression theo Bayesian approach, ta sẽ coi tham số 𝐰 như random variable, sau đó, chọn prior distribution f(𝐰) (ví dụ f(𝐰|α) là normal(0, (1/α)𝐈) và dùng Bayes theorem xây dựng posterior distribution f(𝐰|𝒟) (ví dụ ra một normal distribution). Để rồi, nếu theo Bayesian "nửa mùa", ta sẽ lấy một point estimate của 𝐰 từ posterior (ví dụ dùng 𝐰 có posterior probability cao nhất, 𝐰MAP) để gắn vào hàm prediction y(𝐰, 𝐱). Hoặc làm Bayesian "hoàn toàn", thì ta marginalizing f(t|x, 𝐰, 𝒟) over w theo posterior distribution của, để có predictive distribution f(t|𝐱, 𝒟) không còn phụ thuộc 𝐰 nữa. Vậy thì có thể thấy, trong quá trình đó ta cũng đã đặt ra giả định về prior distribution của 𝐰, cụ thể là dạng của nó và (siêu) tham số α.
>
>
>
> Bên cạnh đó, trong lúc xây dựng mô hình dự đoán, ta cũng đặt giả định là nhiễu (error, ε = T - y(𝐰, 𝐱) sẽ tuân theo phân phối n(0, 1/β). Và β, lại là một giá trị mà ta chọn / giả định.
>
>
>
> Do đó, ở đây gs Bishop mới nói rằng, nếu làm theo fully Bayesian, thì đáng lẽ sẽ phải coi α, β là random variable luôn, và chọn distribution cho nó, và marginalizing over mọi giá trị khả dĩ của chúng, chứ không phải là chọn giá trị cụ thể ban đầu (hành động này hoàn tòan mang ý nghĩa ước lượng điểm đối với chúng, đi ngược với nguyên lý Bayesian approach).
>
>
>
> Tuy nhiên, nếu mà làm vậy, thì bài toán là intractable - quá cồng kềnh và không khả thi, dù về lí thuyết là được.
>
>
>
> Do đó ở đây, ta sẽ thảo luận một hướng, trong đó ta sẽ làm theo lối XẤP XỈ HÓA. Và ý tưởng cũng đơn giản, giống như khi ta không marginalizing over mọi 𝐰, để có predictive distribution, thì ta có thể làm theo lối xấp xỉ bằng cách dùng 𝐰 có posterior distribution cao nhất rồi lắp vào hàm prediction mà ta nói là làm theo kiểu nửa mùa ở trên. Thì đây cũng vậy, ta không marginalizing over mọi α, β. Thì ta chọn point estimate α, β theo tiêu chí nào đó, Và cụ thể là: maximize marginal likelihood (và cách làm này có vài tên khác như empirical Bayes, ....)
>
>
>
> ---
>
>
>
> Phần ghi chú trong video:
>
>
>
> Linear regression model:
>
>
>
> (𝐱1, t1), (𝐱2, t2), ...(𝐱n, tn)
>
>
>
> Set các assupmtions:
>
>
>
> 𝐱1, 𝐱2...là các vector mang giá trị đã biết 𝐗
>
>
>
> 𝐭 = t1, t2,....là giá trị quan sát được của các random variables T1, T2,....Tn (conditional independent) độc lập
>
>
>
> 𝒟 = (𝐭, 𝐗)
>
>
>
> Conditional normal: 𝐰, β
>
>
>
> Ti \~ 𝒩(μ(𝐱i), 1/β), μ(𝐱i) = 𝐰ᵀφ(𝐱i)
>
>
>
> Frequentist: Coi 𝐰, β fixed & unknown.
>
>
>
> Maximum Likelihood Estimation: 𝐰ML, βML là giá trị khiến maximize L(𝐰, β|𝒟)
>
>
>
> Bayesian: Coi 𝐰, β là biến ngẫu nhiên.
>
>
>
> Chọn prior distribution của 𝐰: 𝒩(𝟎, (1/α) 𝐈)
>
>
>
> Chọn prior distribution của β: p(β)
>
>
>
> Chọn prior distribution của α: p(α)
>
>
>
> Dựa trên Bayes, xây dựng posterior distribution.
>
>
>
> p(𝐰|𝐭,𝐗) = p(𝐭|𝐰,𝐗)p(𝐰|α)/p(𝐭|𝐗,α,β)
>
>
>
> p(𝐰|𝐭) ∝ p(𝐭|𝐰)p(𝐰|α)
>
>
>
> Trong video mình viết là:
>
>
>
> p(β|𝐭)∝ p(𝐭|β)p(β)
>
>
>
> p(α|𝐭)∝ p(𝐭|α)p(α)
>
>
>
> Nhưng phải **đính chính** rằng, nói cho chính xác thì phải xây dựng joint distribution của α, β: p(α, β|𝐭), nhưng ý chính là, phải làm cho cả α, β thì mới là "fully Bayesian"
>
>
>
> p(t|𝐱,𝐰,β) = 𝒩(t|μ(𝐱), 1/β) = 1/√\[2π(β⁻¹)\] exp\[-(t-𝐰ᵀφ(𝐱))²/2β⁻¹\]
>
>
>
> Frequentist: p(t|𝐱,𝐰ML,βML) = 1/√2π(β⁻¹) exp\[-(t-𝐰MLᵀφ(𝐱))²/2(βML)⁻¹\]
>
>
>
> Bayesian: p(𝐰|𝐭)
>
>
>
> Decision theory: Inference - Prediction
>
>
>
> 𝐱, t = E\[T|𝐱\]
>
>
>
> Frequentist: E\[T|𝐱\] = 𝐰MLᵀφ(𝐱)
>
>
>
> Bayesian cách 1: E\[T|𝐱\] = 𝐰MAPᵀφ(𝐱)
>
>
>
> Bayesian cách 2: p(t|𝐱,β,α) = ∫p(t|𝐱,𝐰,β)p(𝐰|𝒟,α,β) d𝐰
>
>
>
> p(t|𝐱,α) = ∫p(t|𝐱,β,α)p(β|𝐭)dβ
>
>
>
> p(t|𝐱) = ∫p(t|𝐱,α)p(α|𝐭) dα
>
>
>
> p(t|𝐱) = ∫∫∫p(t|𝐱,𝐰,β) p(𝐰|𝐭,α,β) p(α,β|𝐭) d𝐰dβdα

📹 [Xem video trên YouTube](https://youtu.be/ycaqhgLsrg8)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu biết rất sâu sắc và rõ ràng về bản chất của phương pháp Bayesian đầy đủ (fully Bayesian), lý do dẫn đến tính bất khả quy (intractability), và động lực hình thành xấp xỉ bằng chứng (evidence approximation / empirical Bayes).
>
> **✓ Strengths**
> - Nắm rất vững sự khác biệt giữa ước lượng điểm (Frequentist ML, Bayesian MAP), tích phân biên (marginalization) từng phần và marginalization toàn phần.
> - Giải thích chính xác vì sao Bishop gọi việc cố định alpha, beta là chưa fully Bayesian và việc tối đa hóa marginal likelihood (evidence) là một dạng xấp xỉ điểm cho siêu tham số.
> - Tự phát hiện và đính chính chuẩn xác về việc cần xây dựng phân phối đồng thời p(alpha, beta|t) thay vì xét rời rạc từng siêu tham số khi làm fully Bayesian.
>
> **💡 Deeper notes**
> - Sách của Bishop có một chi tiết kỹ thuật thú vị: ta có thể tích phân giải tích riêng biệt theo w (khi cố định alpha, beta) HOẶC tích phân riêng theo hyperparameters (nếu dùng conjugate priors thích hợp), nhưng không thể lấy tích phân giải tích đồng thời trên toàn bộ các biến này.
> - Việc tối đa hóa marginal likelihood p(t|alpha, beta) để tìm alpha, beta thực chất tương đương với MAP trên siêu tham số dưới giả định prior p(alpha, beta) là phân phối đều (flat prior).

<br>

<a id="node-0sy5yof"></a>

### Evidence framework — step (1/3): fully Bayesian predictive distribution
<sub>Khuôn khổ evidence — bước (1/3): phân phối dự đoán Bayesian đầy đủ</sub>

<p align="center"><kbd><img src="assets/rxnry0di7t.png" width="80%"></kbd></p>

> [!NOTE]
> Như vừa nói ở note trước, ý tưởng chỉ là vậy. Coi α, β làm random variable nốt, và chọn prior distribution cho nó.
>
>
>
> Khi đó, ta có predictive distribution là công thức 3.74. Thử giải thích cái công thức dài thòng này:
>
>
>
> Câu chuyện là, ta đã có prior / và posterior distribution của 𝐰: f(𝐰|α) và f(𝐰|𝒟,α,β)
>
>
>
> với 𝒟 là observed data, mà ở đây, chính là (các cặp (𝐱1, t1),...(𝐱N, tN) làm thành matrix 𝐗 và vector 𝐭). Gs Bishop ghi là p(𝐰|𝐭,α,β) thì phải hiểu nó là p(𝐰|𝐭,𝐗,α, β), hay p(𝐰|𝒟,α,β).
>
>
>
> Từ đó ta có predictive distribution f(t|𝒟,α,β), hay f(t|𝐭,α,β) bằng cách marginalizing over all 𝐰 \~ posterior.
>
>
>
> f(t|𝐭,α,β) = ∫f(t|𝐰,β)f(𝐰|𝐭,α,β)d𝐰 (1)
>
>
>
> Nay coi α, β là random variable có joint distribution f(α, β|𝐭) nữa, thì ta lại marginalizing f(t|𝐭,α,β) over distribution này, để ko còn α, β:
>
>
>
> ∫∫f(t|𝐭,α,β) f(α, β|𝐭) dα dβ (tích phân kép, vì ta đang tích phân over α và β)
>
>
>
> Thay cái (1) vô ta được:
>
>
>
> = ∫∫∫f(t|𝐰,β)f(𝐰|𝐭,α,β)d𝐰 f(α, β|𝐭) dα dβ
>
>
>
> = ∫∫∫f(t|𝐰,β)f(𝐰|𝐭,α,β)f(α, β|𝐭) d𝐰 dα dβ → 3.74
>
>
>
> ---
>
>
>
> Mình muốn nói vài lời: Thật ra nó **CHỈ RẮC RỐI LÀ DO QUÁ NHIỀU KÍ HIỆU**, rồi lại bỏ bớt đi để cho nó bớt cluttered, và khiến ta phải tự hiểu. Nên mình muốn **VIẾT MỘT PHIÊN BẢN DÀI DÒNG MỘT CHÚT NHƯNG SẼ PHẢN ÁNH TOÀN BỘ BẢN CHẤT.**
>
>
>
> ---
>
>
>
> Ban đầu, ta có bộ dữ liệu quan sát được, là những cặp (vector input, và target value): (𝐱1, t1),...,(𝐱N, tN).
>
>
>
> Ta gom 𝐱1,...𝐱N thành matrix 𝐗, có các hàng là (𝐱1)ᵀ,....(𝐱N)ᵀ
>
>
>
> Gom t1,...tN thành vector 𝐭.
>
>
>
> Và có thể đặt 𝒟 (data), là cái cục (𝐗, t) này, là toàn bộ dữ liệu quan sát được.
>
>
>
> Rồi, kế đến ta xây dựng mô hình dựa đoán, có bản chất chỉ là cái hàm y(𝐰, 𝐱), nhận vào input vector x, và dự đoán ra t. Ví dụ ta chọn hàm tuyến tính của 𝐰: y(𝐰, 𝐱) = 𝐰ᵀΦ(𝐱).
>
>
>
> Và để tìm 𝐰 theo trường phái Bayesian, ta coi nó như random variable, giả định prior distribution của nó là f(𝐰|α), ví dụ n(0, (1/α)𝐈). Đến đây, cái vụ ghi là "|α" trong f(𝐰|α) là vì hàm pdf của 𝐰 phụ thuộc α, vậy thôi.
>
>
>
> Rồi, dùng Bayes theorem, ta mới derive posterior của 𝐰:
>
>
>
> Và Bayes rule nói rằng f(x|y) = f(y|x)f(x)/f(y). Áp dụng cho 𝐰, và 𝒟 thì đáng lí nếu chỉ chỉ cần ghi thế này là gọn.
>
>
>
> f(𝐰|𝒟) = f(𝒟|𝐰)f(𝐰)/f(𝒟)
>
>
>
> hay f(𝐰|(𝐗,𝐭)) = f((𝐗,𝐭)|𝐰)f(𝐰)/f((𝐗,𝐭))
>
>
>
> hay với việc f(𝒟), chỉ là constant, ta chuyển sang dùng kí hiệu ∝:
>
>
>
> f(𝐰|𝒟) ∝ f(𝒟|𝐰)f(𝐰)
>
>
>
> hay f(𝐰|(𝐗,𝐭)) ∝ f((𝐗,𝐭)|𝐰)f(𝐰)
>
>
>
> Có điều, rắc rối là, f(𝐰) phụ thuộc α, nên phải ghi là f(𝐰|α). Nên trở thành:
>
>
>
> f(𝐰|𝒟) ∝ f(𝒟|𝐰)f(𝐰|α)
>
>
>
> Vế phải xuất hiện α thì vế trái cũng phải vậy, vì khi đó vế trái cũng phụ thuộc α:
>
>
>
> f(𝐰|𝒟,α) ∝ f(𝒟|𝐰)f(𝐰|α)
>
>
>
> hay f(𝐰|(𝐗,𝐭),α) ∝ f((𝐗,𝐭)|𝐰)f(𝐰|α)
>
>
>
> Tiếp, lại thêm một vụ nữa, rằng khi ta đặt ra gỉa định nhiễu \~ n(0,1/β), để rồi điều này tương đương gỉa định T \~ n(y(𝐱,𝐰), 1/β). Thì lúc này ta có phân phối của T,𝐗 sẽ phụ thuộc thêm β nữa: f(𝐱,t|𝐰,β). Do đó f((𝐗,𝐭)|𝐰) cũng thành f((𝐗,𝐭)|𝐰,β)
>
>
>
> f(𝐰|𝒟,α) ∝ f(𝒟|𝐰,β)f(𝐰|α)
>
>
>
> hay f(𝐰|(𝐗,𝐭),α,β) ∝ f((𝐗,𝐭)|𝐰,β)f(𝐰|α)
>
>
>
> Tiếp theo, lại rắc rối ở chỗ, trong bài toàn regression, người ta CHỈ COI t, TỨC TARGET LÀ RANDOM VARIABLE. Nên thay vì xem (𝐗, 𝐭) là observed value của \[random variable matrix 𝐗, random variable vector 𝐓\]. Nay, ta chỉ coi 𝐭|𝐗 là observed value của random variable vector 𝐓 dựa trên input là matrix 𝐗.
>
>
>
> Nên f(𝐰|𝒟,α,β) ∝ f(𝒟|𝐰,β)f(𝐰|α) trở thành:
>
>
>
> f(𝐰|𝐭,α,β,𝐗) ∝ f(𝐭|𝐰,β,𝐗)f(𝐰|α)
>
>
>
> với 𝐗 đứng trong điều kiện của bên chỉ như là hằng số. Thành ra người ta (ông Bishop) mới lờ nó đi luôn. Và viết thành:
>
>
>
> f(𝐰|𝐭,α,β) ∝ f(𝐭|𝐰,β)f(𝐰|α)
>
>
>
> Nhưng nếu ta không lờ thằng 𝐗 đi, ta sẽ có
>
>
>
> f(𝐰|𝐭,α,β,𝐗) ∝ f(𝐭|𝐰,β,𝐗)f(𝐰|α)
>
>
>
> ---
>
>
>
> Tới đây, lôi cái f(t,𝐱|𝐰,β), lúc này (sau khi nói chỉ coi T là random variable), nó trở thành f(t|𝐱,𝐰,β). Thì, ta mới marginalizing over 𝐰 để có predictive distribution, không còn phụ thuộc 𝐰:
>
>
>
> mà bản chất chỉ là ta coi f(t|𝐱,𝐰,β) như random variable phụ thuộc random variable 𝐰, và ta lấy kì vọng của random variable này:
>
>
>
> E\[f(t|𝐱,𝐰,β)\] với 𝐰 \~ f(𝐰|𝐭,α,β,𝐗), sẽ bằng:
>
>
>
> ∫f(t|𝐱,𝐰,β)f(𝐰|𝐭,α,β,𝐗)d𝐰
>
>
>
> và cái này dĩ nhiên là không còn phụ thuộc 𝐰, nhưng nó vẫn phải phụ thuộc đầy đủ bộ sậu: input 𝐱 (là cái input vào y(𝐱,𝐰)), 𝐭, α, β, 𝐗. Nên nó sẽ phải là f(t|𝐭,𝐱,β,α,𝐗)
>
>
>
> Và nếu lờ 𝐱, **𝐗 cho gọn** đi như cách gs Bishop làm, thì nó ra f(t|𝐭,α,β) chính là cái predictive distribution 3.57 (xem link), nhưng ta biết đầy đủ của nó phải là f(t|𝐭,𝐱,β,α,𝐗).
>
>
>
> ---
>
>
>
> Tới đây, cầm cái f(t|𝐭,𝐱,β,α,𝐗) này, ta lại coi α, β như random variable.
>
>
>
> Để rồi y như khi ta marginalize f(t|𝐱,𝐰,β) với 𝐰 \~ f(𝐰|𝐭,α,β,𝐗)...
>
>
>
> thì nay ta marginalizing f(t|𝐭,𝐱,β,α,𝐗) over (α, β) \~ f(α,β|𝐭,𝐗)
>
>
>
> Và như vậy, với t fixed, 𝐱 fixed, 𝐗 fixed, nhưng α, β biến ngẫu nhiên, thì f(t|𝐭,𝐱,β,α,𝐗) **LẠI LÀ BIẾN NGẪU NHIÊN**, và ta lại marginalizing, hay nói cách khác là lấy kì vọng của biến ngẫu nhiên này:
>
>
>
> E\[f(t|𝐭,𝐱,β,α,𝐗)\] với α,β \~ joint distribution f(α,β|𝐭,𝐗)
>
>
>
> sẽ bằng:
>
>
>
> ∫∫f(t|𝐭,𝐱,β,α,𝐗) f(α,β|𝐭,𝐗) dα dβ
>
>
>
> thay f(t|𝐭,𝐱,β,α,𝐗) = ∫f(t|𝐱,𝐰,β)f(𝐰|𝐭,α,β,𝐗)d𝐰 ta có
>
>
>
> ∫∫∫f(t|𝐱,𝐰,β)f(𝐰|𝐭,α,β,𝐗)d𝐰 f(α,β|𝐭,𝐗) dα dβ
>
>
>
> = ∫∫∫f(t|𝐱,𝐰,β)f(𝐰|𝐭,α,β,𝐗) f(α,β|𝐭,𝐗) d𝐰 dα dβ
>
>
>
> và bỏ đi / lờ đi cái 𝐱, 𝐗 cho bớt dài dòng thì nó chính là
>
>
>
> = ∫∫∫f(t|𝐰,β)f(𝐰|𝐭,α,β) f(α,β|𝐭) d𝐰 dα dβ
>
>
>
> và thêm bước nữa, thay vì dùng chữ f thì dùng chữ p
>
>
>
> = ∫∫∫p(t|𝐰,β) p(𝐰|𝐭,α,β) p(α,β|𝐭) d𝐰 dα dβ
>
>
>
> ta sẽ có công thức 3.74 trong sách.
>
>
>
> Và với ở đây ta cũng có thể có một thắc mắc, rằng gọi f(α,β|𝐭,𝐗) (hay như ông Bishop bỏ đi 𝐗, là p(α,β|𝐭)) mà ông gọi là HYPER-PRIOR, tức hyperparameter prior distribution của α, β. Mình cho là không đúng, vì nó rõ ràng là posterior distribution (giống như f(𝐰|𝐭,α,β,𝐗) vậy). Do đó mình đoán phải hiểu cái hyper-prior không phải là nói về f(α,β|𝐭,𝐗) hay p(α,β|𝐭), mà cái này là hyper-posterior. Còn ông Bishop nói vậy là ý là, "à nếu ta cũng coi α, β là random variable có prior distribution f(α,β) và dùng Bayes rule để derive posterior cho nó f(α,β|𝐭,𝐗), thì ta sẽ marginalizing over cả α và β theo posterior distribution này để có 3.74.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, hiểu rất sâu và chính xác bản chất xác suất cũng như lý do lược bỏ ký hiệu của Bishop. Lập luận phân tách vai trò của input X, target t và việc tích phân biên (marginalization) rất rõ ràng.
>
> **✓ Strengths**
> - Giải thích chính xác việc Bishop ẩn các biến điều kiện x và X (input data matrix) để tránh cồng kềnh ký hiệu.
> - Bản chất tích phân biên (marginalization) được nhìn nhận chuẩn xác dưới góc độ kỳ vọng (Law of Total Probability) theo các phân phối hậu nghiệm.
> - Nhận diện cực kỳ sắc bén rằng p(α, β|t) là hyper-posterior chứ không phải hyper-prior, hiểu đúng câu văn dẫn dắt của Bishop (đặt hyper-prior p(α, β) rồi mới suy ra hyper-posterior để tích phân).
>
> **💡 Deeper notes**
> - Trong mô hình phân cấp đầy đủ (hierarchical Bayesian model), cấu trúc đồ thị nhân quả thường giả định tính độc lập tiên nghiệm p(α, β) = p(α)p(β), và w độc lập với β khi đã biết α; sau khi quan sát dữ liệu t, α và β mới trở nên phụ thuộc có điều kiện trong hyper-posterior p(α, β|t).

**🔗 See also:** [3.3.2 Predictive distribution](./332_predictive_distribution.md#node-wdjepxb)

<br>

<a id="node-emrqua3"></a>

#### Evidence framework — step (2/3): approximation via sharply peaked posterior
<sub>Khuôn khổ evidence — bước (2/3): xấp xỉ qua hậu nghiệm có đỉnh nhọn</sub>

<p align="center"><kbd><img src="assets/9f84qmd2aog.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn tiếp theo hiểu thế này:
>
>
>
> Đầu tiên như trong note trước, mình đã nói, bản chất của ∫∫∫f(t|𝐰,β)f(𝐰|𝐭,α,β)f(α, β|𝐭) d𝐰 dα dβ, chỉ là:
>
>
>
> giá trị trung bình, expectation của f(t|𝐭,α,β), với tư cách nó là random variable có được bởi vì nó là hàm số của hai random variable α, β: E\[f(t|𝐭,α,β)\], với α,β \~ f(α,β|𝐭). 
>
>
>
> Mà bản chất của kì vọng, còn nhớ trong Stat110, gs Joe đã nói, nó chỉ là weighted average. Ví dụ với discrete variable 𝐗 có 3 possible value x1,x2,x3. Thì E𝐗 chỉ là trung bình của 3 giá trị này, với trọng số là P(𝐗=x1),P(𝐗=x2),P(𝐗=x3) tương ứng: E𝐗 = Σi=1,2,3 {xi P(𝐗=xi)}. Và với biến liên tục thì chuyển thành tích phân nhưng ý nghĩa nó vẫn vậy. Và như đã hiểu bản chất của tích phân, ∫xf(x)dx, có thể coi như là tổng vô hạn các hạng tử xi f(xi) δ (với δ nhỏ về 0) mà trong MIT 18.01 gọi là Riemann sum.
>
>
>
> Vậy thì ở đây nói nếu như distribution f(α,β|𝐭) nó có dạng là tập trung hầu hết xác suất vào hai giá trị α̂ và β̂ . lúc này mình có thể hiểu như sau: Ta sẽ coi tích phân ∫f(t|𝐭,α,β)f(α,β|𝐭) dα dβ, dưới dạng Riemann sum như trên:
>
>
>
> ∫f(t|𝐭,α,β)f(α,β|𝐭) dα dβ ≈ Σi f(t|𝐭,αi,βi) f(αi,βi|𝐭) δα,β (δα ,δβ rất nhỏ)
>
>
>
> Và với dạng phân phối của α,β tập trung hầu hết vào α̂, β̂ nên:
>
>
>
> tại vị trí tương ứng với α̂ và β̂ , f(α̂,β̂|𝐭) δαδβ ≈ 1 và
>
>
>
> còn những chỗ còn lại, f(αi,βi|𝐭) δαδβ ≈ 0
>
>
>
> Do đó ta sẽ có thể xấp xỉ bởi:
>
>
>
> ≈ f(t|𝐭,α̂,β̂ ) × 1 + Σ{các hạng tử khác} f(t|𝐭,αi,βi) × 0
>
>
>
> ≈ f(t|𝐭,α̂,β̂ )
>
>
>
> Do đó E\[f(t|𝐭,α,β)\] ≈ f(t|𝐭,α̂,β̂ )
>
>
>
> và = ∫f(t|𝐰,β̂ )f(𝐰|𝐭,α̂,β̂ ) d𝐰 → chính là 3.75

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú giải thích rất trực quan và chính xác bản chất xác suất của phép xấp xỉ khi phân phối hậu nghiệm tập trung nhọn quanh một điểm.
>
> **✓ Strengths**
> - Hiểu chính xác bản chất tích phân dự đoán toàn phần là kỳ vọng của p(t|t, α, β) theo phân phối p(α, β|t).
> - Dùng trực giác tổng Riemann và trung bình có trọng số để giải thích vì sao tích phân suy biến về giá trị tại điểm cực trị rất dễ hiểu và hợp lý.
>
> **💡 Deeper notes**
> - Về mặt toán học giải tích nâng cao, việc xấp xỉ một phân phối xác suất liên tục có dạng 'sharply peaked' thường được biểu diễn chặt chẽ thông qua hàm Dirac delta: p(α, β|t) ≈ δ(α - α̂)δ(β - β̂), qua đó tính chất chọn lọc (sifting property) của hàm delta cho thẳng ra p(t|t, α̂, β̂).

<br>

<a id="node-8npf22g"></a>

##### Evidence framework — step (3/3): point estimation of hyperparameters via evidence
<sub>Khuôn khổ evidence — bước (3/3): ước lượng điểm siêu tham số qua evidence</sub>

<p align="center"><kbd><img src="assets/gwambpfmgxq.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, tiếp tục nói về f(t|𝐭) = E\[f(t|𝐭,α,β)\] dưới α,β \~ f(α,β|𝐭), thì note vừa rồi chỉ là trường hợp đặc biệt nếu phân phối xác suất của f(α,β|𝐭) dồn hết tại α^, β^, thì khi đó E\[f(t|𝐭,α,β)\] ≈ f(t|𝐭,α^,β^) = ∫f(t|𝐰,β)f(𝐰|𝐭,α^,β^) d𝐰 như đã hiểu.
>
>
>
> Nhưng trong trường hợp khác, mình hiểu đại ý là ta vẫn dùng một point estimate α^ β^ để thay vào E\[f(t|𝐭,α,β)\] ≈ f(t|𝐭,α^,β^), và đó là maximum posterior estimator.
>
>
>
> Chú ý, nhắc lại: Trên hết, ta muốn tính E\[f(t|𝐭,α,β)\] với α,β \~ f(α,β|𝐭). Nhưng, nếu tình huống thuận lợi, khi xác suất f(α,β|𝐭) tập trung hết vào α^, β^, thì ta sẽ có thể xấp xỉ tốt E\[f(t|𝐭,α,β)\] bởi f(t|𝐭,α^,β^). Nhưng khi không được như vậy, ta đành gắn một point estimate khác vào. Và dùng point estimate nào thì câu chuyện y chang như khi ta có posterior distribution của 𝐰: f(𝐰|𝒟) hay f(𝐰|𝐭,α,β), ta lấy cái wMAP - tức là cái khiến f(𝐰|𝒟) lớn nhất, để gắn vào f(t|𝐱,𝐰,𝒟,α,β) thay vì marginalizing over 𝐰 để có predictive distribution f(t|𝐱,α,β,𝒟) và từ đó đưa ra hàm dự đoán chỉ phụ thuộc 𝐱, 𝒟.
>
>
>
> Cho nên điều ta sẽ làm là (tìm α,β giúp) maximize posterior f(α,β|𝐭). Mà theo Bayes rule, nó ∝ f(𝐭|α,β)f(α,β). Để rồi nếu coi f(α,β) là giống như uniform, (relative flat), đồng nghĩa f(α,β) giống như hằng số, thì bài toán này sẽ trở thành đi tìm α,β giúp maximize f(𝐭|α,β), và cái này lại chính là evidence,hay marginal likelihood.
>
>
>
> Và cái này thì liên quan gì mà gs lại nói là "nó cho phép ta xác định giá trị của các hyperparameter CHỈ DỰA TRÊN TRAINING DATA mà không cần phải làm cái cách làm của Frequentist là cross-validation"" (chia training data thành 1 phần dành cho validation set, khiến lãng phí data).
>
>
>
> Đó là vì α/β chính là tương đương với regularization parameter, nên ý quan trọng muốn nói ở đây:
>
>
>
> BÀI TOÁN MÀ MÌNH VỪA NÓI: ĐI TÌM α, β GIÚP MA𝐗IMIZE f(α,β|𝐭), CHÍNH LÀ CÁCH ĐỂ TUNING REGULARIZATION HYPERPARAMETER MÀ KHÔNG CẦN DÙNG VALIDATION SET.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và sâu sắc bản chất của evidence framework: tối đa hóa marginal likelihood để tìm hyperparameter (tương đương hệ số regularization) chỉ từ training data mà không cần cross-validation.
>
> **🟡 Minor issues**
>
> **1.** *"nếu tình huống thuận lợi, khi xác suất f(α,β|𝐭) tập trung hết vào α^, β^... Nhưng khi không được như vậy, ta đành gắn một point estimate khác vào."*
>
> Trong evidence framework, việc dùng mode (giá trị cực đại của posterior/marginal likelihood) không phải là hai trường hợp tách rời ('thuận lợi thì dồn hết', 'không thuận lợi thì lấy point estimate khác'). Thực chất, giả định posterior tập trung nhọn (sharply peaked) quanh mode chính là cơ sở toán học biện minh cho việc xấp xỉ tích phân bằng point estimate tại mode đó.
>
>
> **✓ Strengths**
> - Liên hệ rất chính xác giữa tỉ số α/β với tham số regularization và giải thích rõ tại sao phương pháp này giúp tối ưu hyperparameter mà không cần chia tập validation.
> - Hiểu đúng vai trò của giả định prior 'flat' để chuyển từ bài toán MAP sang tối đa hóa marginal likelihood (evidence).
> - So sánh tương quan chuẩn xác giữa việc chọn point estimate cho hyperparameter với việc lấy w_MAP thay vì marginalize qua w.
>
> **💡 Deeper notes**
> - Dù evidence framework tránh được cross-validation, marginal likelihood có thể có nhiều cực trị địa phương (local maxima) và việc tối ưu hoàn toàn trên training data vẫn có thể tiềm ẩn rủi ro overfit hyperparameter nếu tập dữ liệu quá nhỏ.

<br>

<a id="node-cq897a6"></a>

###### Full marginalization — comparison: gamma priors and Laplace approximation
<sub>Tích phân hoàn toàn — so sánh: tiền nghiệm Gamma và xấp xỉ Laplace</sub>

<p align="center"><kbd><img src="assets/y5lo9wfhcfh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đoạn tiếp theo đại ý là" nhớ hồi nãy gs có nói, nếu ta coi α,β (bên cạnh w bữa giờ) là random variable, rồi đi marginalizing hết (tính cái tích phân 3 lớp hồi nãy), thì ta sẽ có f(t|𝐭):
>
>
>
> f(t|𝐭) = ∫∫∫f(t|𝐰,β)f(𝐰|𝐭,α,β) f(α,β|𝐭) d𝐰 dα dβ
>
>
>
> Tuy nhiên, gs nói rằng, có một trừong hợp đặc biệt, là khi ta chọn prior của α, β (tức là f(α,β)) là Gamma.
>
>
>
> Thì khi marginalizing over α,β ta sẽ có ∫f(𝐰|𝐭,α,β)f(α,β)dαdβ hóa ra là phân phối Student't (là cái phân phối rất khó chịu)
>
>
>
> Và như vậy cái tích phân 3 lớp trên trở thành ∫f(t|𝐰,β)f(𝐰|𝐭) d𝐰 với f(𝐰|𝐭) là pdf của Student t's. 
>
>
>
> Khi đó việc tính cái tích phân này là không còn tính được (no longer analytically tracable) Tuy nhiên ta có thể làm bằng cách dùng xấp xỉ Laplace. Tuy nhiên, cách làm này có vài nhược điểm. (chưa hiểu lắm nhưng có thể các chương sau sẽ nói)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú nắm rất tốt mạch lập luận từ việc chọn tiên nghiệm Gamma để ra phân phối Student's t đến việc xấp xỉ tích phân theo w bằng Laplace. Cần lưu ý chuẩn hóa ký hiệu khi tích phân triệt tiêu tham số beta và bổ sung lý do trực tiếp khiến Laplace thất bại.
>
> **🟡 Minor issues**
>
> **1.** *"∫f(t|𝐰,β)f(𝐰|𝐭) d𝐰"*
>
> Trong biểu thức này, biến beta vẫn còn sót lại trong thành phần f(t|w, beta). Vì beta đã được tích phân triệt tiêu (marginalized out) cùng với alpha, hàm dưới dấu tích phân chỉ còn là hàm phụ thuộc vào w và t.
>
> **2.** *"Tuy nhiên, cách làm này có vài nhược điểm. (chưa hiểu lắm nhưng có thể các chương sau sẽ nói)"*
>
> Đoạn văn đã nêu rõ lý do Laplace thất bại: hàm dưới tích phân theo w thường có mode bị lệch mạnh (strongly skewed mode), khiến phép xấp xỉ Gauss đối xứng quanh mode bỏ sót phần lớn khối lượng xác suất (probability mass).
>
>
> **✓ Strengths**
> - Hiểu chính xác rằng việc đặt tiên nghiệm Gamma cho alpha và beta cho phép tích phân giải tích ra phân phối Student's t.
> - Nắm được việc tích phân còn lại theo w không còn dạng giải tích kín và dẫn đến ý tưởng dùng Laplace approximation để xấp xỉ quanh mode.
>
> **💡 Deeper notes**
> - Sự xuất hiện của phân phối Student's t là kết quả kinh điển của việc cận biên hóa precision của một phân phối Gauss có tiên nghiệm Gamma (conjugate prior).
> - Xấp xỉ Laplace dựa trên phân phối chuẩn đối xứng quanh mode, nên đối với các hàm mục tiêu bất đối xứng (skewed), mode không đại diện tốt cho vùng tập trung xác suất, dẫn đến kết quả kém hơn việc tối đa hóa evidence.

<br>

<a id="node-x5m4676"></a>

###### Evidence maximization — methods: analytical optimization versus EM algorithm
<sub>Cực đại hóa evidence — phương pháp: tối ưu hóa giải tích so với thuật toán EM</sub>

<p align="center"><kbd><img src="assets/ikhah3uu15j.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, cuối cùng, gs nói, quay lại bài toán tìm α,β khiến maximize hàm f(t|α,β) (evidence). thì ta có thể làm theo giải tích (tức tìm đạo hàm, cho bằng 0 (điều kiện cần bậc nhất và giải ra) hoặc dùng một thuật toán gọi là Expectation Maximization, sẽ học trong chapter 9.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác hai hướng tiếp cận để tối đa hóa evidence tìm α và β theo bài giảng. Bạn có thể tự tin tiếp tục.
>
> **✓ Strengths**
> - Nắm bắt chính xác hai phương pháp tối ưu hàm log evidence: giải tích (đạo hàm bằng 0) và thuật toán kỳ vọng cực đại (EM).
>
> **💡 Deeper notes**
> - Việc cho đạo hàm bằng 0 ở phương pháp giải tích không dẫn đến nghiệm đóng (closed-form) ngay lập tức, mà dẫn tới các công thức tái ước lượng dạng lặp (re-estimation equations) cho α và β.
> - Giáo trình cũng nhấn mạnh thêm một điểm quan trọng là cả hai phương pháp này (giải tích và EM) đều sẽ hội tụ về cùng một nghiệm.

<br>


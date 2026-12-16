# 5.7.2 Hyperparameter optimization

📊 **Progress:** `1` Notes | `4` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**2 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [Section 5.7.2 Hyperparameter Optimization](#node-lp5frz3) | [▶ Video 1](https://www.youtube.com/watch?v=FXZJdWvYTa4) · [▶ Video 2](https://www.youtube.com/watch?v=zN8OKJaXohE)<br><sub>Tại sao tính model evidence phải tích phân qua trọng số w?</sub><br><sub>Dùng xấp xỉ Laplace để tính model evidence như thế nào?</sub> |
| 2 | [Evidence Framework Alpha Estimation](#node-y03z4dg) |  |

---

<a id="node-wp2717r"></a>

<br>

<a id="node-lp5frz3"></a>

## Section 5.7.2 Hyperparameter Optimization

> ▶ **Video 1–2/2** bắt đầu ở note này (note 1/2) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/d0vc1jhiwgf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/g6o97ou5wip.png" width="80%"></kbd></p>

> [!NOTE]
> Model là gì?
>
> Model?
>
>
>
> Giả định về phân phối của dữ liệu mà mình có.
>
>
>
> (𝐱1, t1), (𝐱2, t2),....(𝐱n, tn)
>
>
>
> 𝐱1, 𝐱2 ...là các vector đã biết
>
>
>
> t1, t2,...là observed values của T1, T2,....Tn. (conditional independence) độc lập.
>
>
>
> Ti \~ 𝒩(μ(𝐱i, 𝐰), 1/β1)
>
>
>
> μ(𝐱i, 𝐰) = 𝐰ᵀφ(𝐱i): Linear regression model
>
>
>
> μ(𝐱i, 𝐰) = y(𝐰, 𝐱i): Neural network regression model
>
>
>
> 𝐰: chọn p(𝐰) \~ 𝒩(𝟎, (1/α) 𝐈)
>
>
>
> ℳ1: α1, β1
>
>
>
> ℳ2: α2, β2
>
>
>
> Model evidence / marginal likelihood
>
>
>
> Likelihood: L(𝐰|𝒟) = p(𝒟|𝐰) = p(t1,t2,....|𝐰,𝐱1,𝐱2,..)
>
>
>
> Joint pdf p(t1,t2,...|𝐰,𝐱1,𝐱2,..) = Πi p(ti|𝐰,𝐱i)
>
>
>
> L(𝐰|𝒟)|𝐰=𝐰1: độ hợp lí của 𝐰1
>
>
>
> L(𝐰|𝒟)|𝐰=𝐰2: độ hợp lí của 𝐰2 
>
>
>
> 𝐰ML: maximum likelihood estimate
>
>
>
> ℳ1 vs ℳ2
>
>
>
> Model evidence / Marginal Likelihood: L(ℳ|𝒟) = p(𝒟|ℳ)
>
>
>
> L(ℳ|𝒟)|ℳ=ℳ1 = p(𝒟|ℳ1) = ∫p(t1,t2,..|𝐱1,𝐱1,𝐰,β1)p(𝐰|α1) d𝐰
>
>
>
> L(ℳ|𝒟)|ℳ=ℳ2 = p(𝒟|ℳ1) = ∫p(t1,t2,..|𝐱1,𝐱1,𝐰,β2)p(𝐰|α2) d𝐰
>
>
>
> p(𝒟|α,β) = ∫p(𝒟|𝐰,β) p(𝐰|α) d𝐰
>
>
>
> L(ℳ(α2,β2)|𝒟) = p(𝒟|α2,β2) 
>
>
>
> p(𝒟|α,β) = ∫p(𝒟|𝐰,β) p(𝐰|α) d𝐰
>
>
>
> X, Y: f(x|y) = f(x, y)/f(y) = f(y|x)f(x)/f(y)
>
>
>
> f(x|y) = f(y|x)f(x)/f(y)
>
>
>
> ∫f(x|y)dx = 1 ⇔ ∫f(y|x)f(x)/f(y)dx = 1 ⇔ (1/f(y))∫f(y|x)f(x)dx = 1
>
>
>
> ⇔ ∫f(y|x)f(x)dx = f(y) ⇒ f(y) = normalizing constant của f(y|x)f(x)
>
>
>
> f(y|x)f(x), c = ∫f(y|x)f(x)dx = f(y)
>
>
>
> g(x) = exp(-x²)
>
>
>
> h(x) = g(x)/c ≥ 0
>
>
>
> ∫\[g(x)/c\]dx = 1 ⇔ (1/c) ∫g(x)dx = 1 ⇔ c = ∫g(x)dx
>
>
>
> g(x) ≥ 0, c =∫g(x)dx
>
>
>
> f(y|x)f(x): c = f(y) =∫f(y|x)f(x)dx
>
>
>
> p(𝒟) = ∫p(𝒟|𝐰) p(𝐰) d𝐰
>
>
>
> p(𝒟) chính là normalizing constant p(𝒟|𝐰) p(𝐰)
>
>
>
> f(𝐳), thì normarling constant Z ≈ f(𝐳0) (2π)^(M/2) / √|A|
>
>
>
> f(𝐰) = p(𝒟|𝐰) p(𝐰), thì n.c ≈ p(𝒟|𝐰MAP) p(𝐰MAP) (2π)^(W/2) / √|A|
>
>
>
> p(𝒟|α, β) ≈ p(𝒟|𝐰MAP,β) p(𝐰MAP|α) (2π)^(W/2) / √|A|
>
>
>
> ln p(𝒟|α, β) ≈ ln \[p(𝒟|𝐰MAP,β) p(𝐰MAP|α) (2π)^(W/2) / √|A|\]
>
>
>
> ln p(𝒟|α, β) ≈ ln \[p(𝒟|𝐰MAP,β) p(𝐰MAP|α) (2π)^(W/2) / √|A|\]
>
>
>
> ln p(𝒟|α, β) ≈ ln \[p(𝒟|𝐰MAP,β)\] + ln p(𝐰MAP|α) + ln (2π)^(W/2) - ln √|A|\]
>
>
>
> ---
>
>
>
> Xét p(𝒟|𝐰MAP,β)
>
>
>
> p(𝒟|𝐰,β) = p(t1,t2,..|𝐱1,𝐱2,..𝐰,β)
>
>
>
> ⇒ p(𝒟|𝐰MAP,β) = p(t1,t2,..|𝐱1,𝐱2,..𝐰,β)|𝐰=𝐰MAP
>
>
>
> = Πi p(ti|𝐰,𝐱i,β)|𝐰=𝐰MAP
>
>
>
> (Ti \~ 𝒩(y(𝐰,𝐱i), β⁻¹)  = p(ti|𝐰,𝐱i,β) = 𝒩(ti|y(𝐰,𝐱i), β⁻¹)
>
>
>
> = 1/√(2πβ⁻¹) exp{-(ti-y(𝐰,𝐱i))²/2β⁻¹}
>
>
>
> = Πi 𝒩(ti|y(𝐰,𝐱i), β⁻¹)|𝐰=𝐰MAP
>
>
>
> = Πi \[1/√(2πβ⁻¹) exp{-(ti-y(𝐰MAP,𝐱i))²/2β⁻¹}\]
>
>
>
> ⇒ ln \[p(𝒟|𝐰MAP,β)\] = ln {Πi \[1/√(2πβ⁻¹) exp{-(ti-y(𝐰MAP,𝐱i))²/2β⁻¹}\]}
>
>
>
> Áp dụng tính chất ln AB = ln A + ln B
>
>
>
> = Σi ln \[1/√(2πβ⁻¹) exp{-(ti-y(𝐰MAP,𝐱i))²/2β⁻¹}\]
>
>
>
> = Σi { ln \[1/√(2πβ⁻¹)\] + ln exp{-(ti-y(𝐰MAP,𝐱i))²/2β⁻¹} }
>
>
>
> = Σi ln \[1/√(2πβ⁻¹)\] + Σi ln exp{-(ti-y(𝐰MAP,𝐱i))²/2β⁻¹} 
>
>
>
> = Σi ln \[(2πβ⁻¹)^(-1/2)\] + Σi ln exp{-(ti-y(𝐰MAP,𝐱i))²/2β⁻¹} 
>
>
>
> ln a^x = x ln a
>
>
>
> = (-1/2) Σi ln (2πβ⁻¹) + Σi {-(ti-y(𝐰MAP,𝐱i))²/2β⁻¹} 
>
>
>
> = (-1/2) Σi ln (2π) + (1/2) Σi ln(β) + (-β/2) Σi (ti-y(𝐰MAP,𝐱i))²
>
>
>
> = (-N/2) ln (2π) + (N/2) ln(β) - (β/2) Σi (ti-y(𝐰MAP,𝐱i))²
>
>
>
> ---
>
>
>
> Xét ln p(𝐰MAP|α)
>
>
>
> Ta có: p(𝐰|α) \~ 𝒩(𝟎, (1/α) 𝐈)
>
>
>
> 𝒩(𝐱|𝛍, 𝚺) = (2π)^(-D/2) |det 𝚺|^(-1/2) exp\[-(1/2)(𝐱 - 𝛍)ᵀ 𝚺⁻¹(𝐱 - 𝛍)\]
>
>
>
> ⇒ 𝒩(𝐰|𝟎, (1/α) 𝐈) = (2π)^(-W/2) |det 𝚺|^(-1/2) exp\[-(1/2)𝐰ᵀ 𝚺⁻¹𝐰\]
>
>
>
> det |(1/α) 𝐈| = (1/α)^W = α^(-W)
>
>
>
>  = (2π)^(-W/2) (α^(W/2)) exp\[-(α/2)𝐰ᵀ𝐰\]
>
>
>
> = ln {(2π)^(-W/2) (α^(W/2)) exp\[-(α/2)𝐰MAPᵀ𝐰MAP\]}
>
>
>
> = ln (2π)^(-W/2) + ln (α^(W/2)) + ln exp\[-(α/2)𝐰MAPᵀ𝐰MAP\]
>
>
>
> = (-W/2) ln (2π) + (W/2) ln (α) -(α/2)𝐰MAPᵀ𝐰MAP
>
>
>
>
>
> ---
>
>
>
> Thay vào:
>
>
>
> ln p(𝒟|α, β) ≈ ln \[p(𝒟|𝐰MAP,β)\] + ln p(𝐰MAP|α) + ln (2π)^(W/2) - ln √|A|\]
>
>
>
> = (-N/2) ln (2π) + (N/2) ln(β) - (β/2) Σi (ti-y(𝐰MAP,𝐱i))² 
>
>
>
> \+  (-W/2) ln (2π) + (W/2) ln (α) -(α/2)𝐰MAPᵀ𝐰MAP + ln (2π)^(W/2) - ln √|A|\]
>
>
>
>
>
> = - (β/2) Σi (ti-y(𝐰MAP,𝐱i))² - (α/2)𝐰MAPᵀ𝐰MAP - ln √|A|\] + (W/2) ln (α)  + (N/2) ln(β) + (-N/2) ln (2π)
>
>
>
> E(𝐰MAP) = (β/2) Σi (ti-y(𝐰MAP,𝐱i))² + (α/2)𝐰MAPᵀ𝐰MAP 
>
>
>
> = - E(𝐰MAP) - ln √|A|\] + (W/2) ln (α)  + (N/2) ln(β) + (-N/2) ln (2π)
>
>
>
>
>
>
>
>
>
>
>
>
>
> Ôn lại khái niệm model evidence, hay còn gọi là marginal likelihood.
>
>
>
> Một cách ngắn gọn nhất, nó tương tự như likelihood: Với likelihood, cơ bản mang ý nghĩa của độ hợp lí của giá trị tham số của một model cụ thể nào đó, dựa trên dữ liệu quan sát được.
>
>
>
> Thì nay, marginal likelihood sẽ là: độ hợp lí của một model, trong đó trọng số lấy trung bình (theo phân phối tiên nghiệm), dựa trên dữ liệu quan sát được.
>
>
>
> Mà model ở đây, có thể hiểu là: các giả định về phân phối của dữ liệu khác nhau.
>
>
>
> Ví dụ:
>
>
>
> model ℳ1: t1,t2...là observed values của Ti|𝐱i, i=1,2...n độc lập, và Ti|𝐱i \~ 𝒩(y(𝐰, 𝐱i), 1/β1) với 𝐰 \~ prior 𝒩(𝟎, (1/α1) 𝐈)
>
>
>
> model ℳ2: t1,t2...là observed values của Ti|𝐱i, i=1,2...n độc lập, và Ti|𝐱i \~ 𝒩(y(𝐰, 𝐱i), 1/β2) với 𝐰 \~ prior 𝒩(𝟎, (1/α2) 𝐈)
>
>
>
> ...
>
>
>
> một model khác, có thể trong đó ta giả định phân phối của Ti và 𝐰 khác.
>
>
>
> Nhưng ở đây, ta đang xét các model mà trong đó đều có dạng như trên, chỉ khác α, β.
>
>
>
> Vậy thì có thể hiểu là marginal likelihood / model evidence của model ℳ1 là độ hợp lí của model ℳ1 khi lấy trung bình trên không gian trọng số:
>
>
>
> p(𝒟|ℳ) = ∫p(𝒟|ℳ, 𝐰)p(𝐰|ℳ)d𝐰
>
>
>
> Nếu xét các model ℳ(α, β) là conditional model: Ti|𝐱\~𝒩(y(𝐱i, 𝐰), β⁻¹), 𝐰 \~ 𝒩(𝟎, α⁻¹ 𝐈) thì ta có thể biểu thị model evidence bởi:
>
>
>
> p(𝒟|α, β) = ∫p(𝒟|𝐰, β)p(𝐰|α)d𝐰 = ∫ Πi 𝒩(ti|y(𝐰,𝐱i), β⁻¹)𝒩(𝐰|𝟎,α⁻¹𝐈) d𝐰
>
>
>
> ---
>
>
>
> Xét p(𝒟|𝐰)p(𝐰)/p(𝒟) chính là p(𝐰|𝒟) theo Bayes theorem:
>
>
>
> ∫p(𝐰|𝒟) d𝐰 = 1 (do tính valid của pdf)
>
>
>
> ⇔  ∫p(𝒟|𝐰)p(𝐰)/p(𝒟) d𝐰 = 1
>
>
>
> ⇔  \[∫p(𝒟|𝐰)p(𝐰)d𝐰\] /p(𝒟) = 1
>
>
>
> ⇔  \[∫p(𝒟|𝐰)p(𝐰)d𝐰\] = p(𝒟)
>
>
>
> do đó p(𝒟) chính là normalizing constant của p(𝒟|𝐰)p(𝐰)
>
>
>
> (viết đầy đủ, p(𝒟|α,β) chính là normalizing constant của p(𝒟|𝐰,β)p(𝐰|α))
>
>
>
> ---
>
>
>
> Xét hàm f(𝐳), theo 4.135 (xem link) nói rằng ta có thể có normalizing constant của nó:
>
>
>
> Z ≈ f(𝐳0) (2π)^(M/2) / |𝐀|^(1/2)
>
>
>
> Áp dụng cho f(𝐰) = p(𝒟|𝐰)p(𝐰)
>
>
>
> Z ≈ f(𝐰MAP) (2π)^(W/2) / |𝐀|^(1/2)
>
>
>
> = p(𝒟|𝐰MAP)p(𝐰MAP) (2π)^(W/2) / |𝐀|^(1/2)
>
>
>
> Vậy p(𝒟) ≈ p(𝒟|𝐰MAP)p(𝐰MAP) (2π)^(W/2) / |𝐀|^(1/2)
>
>
>
> ghi đầy đủ:
>
>
>
> p(𝒟|α, β) ≈ p(𝒟|𝐰MAP,β)p(𝐰MAP|α) (2π)^(W/2) / |𝐀|^(1/2)
>
>
>
> ---
>
>
>
> lấy ln:
>
>
>
> ln p(𝒟|α, β) ≈ ln {p(𝒟|𝐰MAP,β)p(𝐰MAP|α) (2π)^(W/2) / |𝐀|^(1/2)}
>
>
>
> ⇔ ln p(𝒟|α, β) ≈ ln p(𝒟|𝐰MAP,β) + ln p(𝐰MAP|α) + ln (2π)^(W/2) - ln |𝐀|^(1/2)
>
>
>
> ⇔ ln p(𝒟|α, β) ≈ ln p(𝒟|𝐰MAP,β) + ln p(𝐰MAP|α) + (W/2) ln (2π) - ln |𝐀|^(1/2)
>
>
>
> ---
>
>
>
> Xét ln p(𝒟|𝐰MAP,β) = ln Πi 𝒩(ti|y(𝐱i,𝐰MAP),β⁻¹)
>
>
>
> = Σi ln 𝒩(ti|y(𝐱i,𝐰MAP),β⁻¹) = Σi ln (2πβ⁻¹)^(-1/2) exp\[-(ti-y(𝐱i,𝐰MAP))²/2β⁻¹\]
>
>
>
> = Σi ln (2πβ⁻¹)^(-1/2) + Σi ln exp\[-(ti-y(𝐱i,𝐰MAP))²/2β⁻¹\]
>
>
>
> = Σi (-1/2) ln (2πβ⁻¹) - β/2 Σi (ti-y(𝐱i,𝐰MAP))²
>
>
>
> = (-N/2) ln (2π) + (-N/2) ln β⁻¹ - β/2 Σi (ti-y(𝐱i,𝐰MAP))²
>
>
>
> = (-N/2) ln (2π) + (N/2) ln β - β/2 Σi (ti-y(𝐱i,𝐰MAP))²
>
>
>
> ---
>
>
>
> Xét ln p(𝐰MAP|α): = ln 𝒩(𝐰|𝟎,α⁻¹𝐈)|𝐰=𝐰MAP
>
>
>
> = ln {(2π)^(-W/2) (det α⁻¹𝐈)^(-1/2) exp\[-(𝐰-𝟎)ᵀ(α𝐈)(𝐰-𝟎)/2\]}|𝐰=𝐰MAP
>
>
>
> = { ln (2π)^(-W/2) - (1/2) ln (det α⁻¹𝐈) -(α/2)𝐰ᵀ𝐰\] } |𝐰=𝐰MAP
>
>
>
> = (-W/2) ln (2π) - (1/2) ln α^(-W) -(α/2)𝐰MAPᵀ𝐰MAP
>
>
>
> = (-W/2) ln (2π) + (W/2) ln α - (α/2)𝐰MAPᵀ𝐰MAP
>
>
>
> Gom lại ta có:
>
>
>
> (-N/2) ln (2π) + (N/2) ln β - β/2 Σi (ti-y(𝐱i,𝐰MAP))² + (-W/2) ln (2π) + (W/2) ln α - (α/2)𝐰MAPᵀ𝐰MAP
>
>
>
> \+ (W/2) ln (2π) - ln |𝐀|^(1/2)
>
>
>
> = -E(𝐰MAP) - (1/2) ln |𝐀| + (W/2) ln α + (N/2) ln β -(N/2) ln (2π)
>
>
>
> Với E(𝐰) = β/2 Σi (ti-y(𝐱i,𝐰))² + (α/2)𝐰ᵀ𝐰

📹 Video 1: [Tại sao tính model evidence phải tích phân qua trọng số w?](https://www.youtube.com/watch?v=FXZJdWvYTa4)

📹 Video 2: [Dùng xấp xỉ Laplace để tính model evidence như thế nào?](https://www.youtube.com/watch?v=zN8OKJaXohE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã giải thích trực giác về model evidence rất rõ ràng và hoàn thành đầy đủ, chính xác từng bước biến đổi đại số để chứng minh công thức (5.175) theo bài tập 5.39.
>
> **✓ Strengths**
> - Trình bày trực giác về marginal likelihood/model evidence như một độ đo tính hợp lý khi trung bình hóa trên không gian trọng số rất tự nhiên và chính xác.
> - Nhận diện đúng hằng số chuẩn hóa Z trong công thức xấp xỉ Laplace (4.135) tương ứng với tích phân marginal likelihood.
> - Biến đổi chi tiết, chuẩn xác từng số hạng (log likelihood, log prior, và số hạng thể tích từ ma trận Hessian), thấy rõ sự triệt tiêu của số hạng (W/2)ln(2pi) để ra đúng dạng (5.175).
>
> **💡 Deeper notes**
> - Để bài giải hoàn thiện trọn vẹn hơn nữa, bạn có thể nêu rõ định nghĩa của ma trận A: A là ma trận Hessian của hàm sai số chính quy hóa E(w) tính tại điểm cực trị w_MAP, tức A = ∇∇ E(w_MAP).

**🔗 See also:** [Multivariate Gaussian — derivation from standard normal vector](./124_the_gaussian_distribution.md#node-40ke7sj) · [Normalizing constant — derivation via Laplace approximation](./441_model_comparison_and_bic.md#node-lln8f53) · [Framework — model evidence, priors, and Bayes factor](./34_bayesian_model_comparison.md#node-5ef8t75)

<br>

<a id="node-y03z4dg"></a>

### Evidence Framework Alpha Estimation

<p align="center"><kbd><img src="assets/1zhbicjy0kr.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/b6n9h3ut4hs.png" width="80%"></kbd></p>

**🔗 See also:** [Maximizing for α — eigenvalue decomposition setup](./352_maximizing_the_evidence_function.md#node-nc5qxnz)

<br>


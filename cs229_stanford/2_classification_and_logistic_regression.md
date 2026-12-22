# 2 Classification and logistic regression

📊 **Progress:** `2` Notes | `11` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**2 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [2.1 Logistic regression](#node-ekw4f0r) | [▶ Video 1](https://www.youtube.com/watch?v=sePt1jQv8pE)<br><sub>Tại sao hàm sigmoid xuất hiện tự nhiên trong logistic regression?</sub> |
| 2 | [Derivative of the Sigmoid Function](#node-w04axua) | [▶ Video 2](https://www.youtube.com/watch?v=2ggYVk3DoDo)<br><sub>Làm sao xây dựng hàm likelihood từ phân phối Bernoulli?</sub> |

---

<a id="node-9xj0wmj"></a>

<br>

<a id="node-ekw4f0r"></a>

## 2.1 Logistic regression

> ▶ **Video 1/2** bắt đầu ở note này (note 1/2) · [Video 2 ↓](#node-w04axua) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/vxp3dg3d777.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/7icuupz6jw4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/i6a9ian0k7d.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/l41e9n19l5.png" width="80%"></kbd></p>

> [!NOTE]
> Ở đây thầy Andrew đơn giản hóa rất nhiều với lập luận chính chỉ là:
>
>
>
> Ta muốn hàm dự đoán y từ x. Với giá trị của y bây giờ là rời rạc, ví dụ như chỉ 1 hoặc 0 với bài toán binary classification.
>
>
>
> Thế thì nếu như dùng hàm tuyến tính h\_𝛉(𝐱) = 𝛉ᵀ𝐱 thì output của nó sẽ mang giá trị thực liên tục. Do đó dễ thấy không phù hợp lắm với việc dự đoán ra giá trị rời rạc 0 hoặc 1 của y. Từ đó ta mới xét hàm khác:
>
>
>
> h\_𝛉(𝐱) = σ(𝛉ᵀ𝐱), với σ(u) là hàm logistic sigmoid, giúp output sẽ bị chặn trong (0,1).
>
> Từ đó, ta mới giả định P(Y=1|𝐱) = h(𝐱) và P(Y=0|𝐱) = 1-h(𝐱)
>
>
>
> Và xây dựng hàm likelihood, và đi tìm 𝛉 giúp maximize hàm likelihood.
>
>
>
> ---
>
>
>
> Active recall chút xíu từ chương 4 Bishop
>
>
>
> Đại khái là:
>
>
>
> Nếu gọi Y là random variable đại diện cho class. có hai possible values 𝒞1, 𝒞2. Ta có
>
>
>
> A,B: P(A|B)P(B) = P(B|A)P(A)
>
>
>
> X,Y, f(x), f(y): f(x|y) = f(y|x)f(x)/f(y)
>
>
>
> X, P(X=x) = p(x), 𝐘 p(𝐲): p(x|𝐲) = p(𝐲|x)p(x)/p(𝐲)
>
>
>
> p(𝒞|𝐱) = p(𝐱|𝒞)p(𝒞)/p(𝐱)
>
>
>
> 𝒞1: nhà biệt thự, 𝒞2: nhà cấp bốn
>
>
>
> p(𝐱|𝒞1)
>
>
>
> p(𝐱|𝒞2)
>
>
>
> p(𝐱|𝒞) gọi là class conditional density.
>
>
>
> p(𝒞|𝐱) gọi là posterior class probability
>
>
>
> p(𝒞1) gọi là prior class probability
>
>
>
> p(𝒞=𝒞1|𝐱) = p(𝒞1|𝐱) = p(𝐱|𝒞1)p(𝒞1)/p(𝐱)
>
>
>
> p(𝒞=𝒞2|𝐱) = p(𝒞2|𝐱) = p(𝐱|𝒞2)p(𝒞2)/p(𝐱)
>
>
>
> Và nếu ta gỉa định class conditional density là
>
>
>
>  p(𝐱|𝒞1) = 𝒩(𝐱|𝛍1, 𝚺) 
>
>
>
> p(𝐱|𝒞2) = 𝒩(𝐱|𝛍2, 𝚺)
>
>
>
> khái quát hơn, nếu giả định conditional density p(𝐱|𝒞k) là exponential family có chung scale
>
>
>
> thì khi đó posterior class probabililty sẽ có dạng σ(hàm tuyến tính của 𝐱) (chứng minh lại ở dưới)
>
>
>
> Thành ra với logistic sigmoid, ta giả định luôn posterior class là dạng p(𝒞|𝐱) = σ(hàm tuyến tính của 𝐱) thì cũng bao quát trường hợp là ta đang giả định như trên (conditional density exponential family)
>
>
>
> Vậy nên mô hình logistic regression phát biểu đầy đủ là:
>
>
>
> 𝐱1, 𝐱2,...là các vector đã biết
>
>
>
> y1, y2,...là các observed values của random variables Y1, Y2,...độc lập \~ Bern(p(𝐱i)) với p(𝐱i) = σ(𝛉ᵀ𝐱i)
>
>
>
> ---
>
>
>
> p(𝒞k|𝐱) = p(𝐱|𝒞k)p(𝒞k)/p(𝐱)
>
>
>
> ln p(𝒞k|𝐱) = ln p(𝐱|𝒞k)p(𝒞k)/p(𝐱)
>
>
>
> ln p(𝒞k|𝐱) = ln p(𝐱|𝒞k) + ln p(𝒞k) - ln p(𝐱)
>
>
>
> ⇔ ln p(𝒞k|𝐱) = ln 𝒩(𝐱|𝛍k, 𝚺) + ln p(𝒞k) - ln p(𝐱)
>
>
>
> ⇔ ln p(𝒞k|𝐱) = ln c exp(-(1/2)(𝐱-𝛍k)ᵀ𝚺⁻¹(𝐱-𝛍k)) + ln p(𝒞k) - ln p(𝐱)
>
>
>
> ⇔ ln p(𝒞k|𝐱) = ln c + ln exp(-(1/2)(𝐱-𝛍k)ᵀ𝚺⁻¹(𝐱-𝛍k)) + ln p(𝒞k) - ln p(𝐱)
>
>
>
> ⇔ ln p(𝒞k|𝐱) = ln c - (1/2)(𝐱-𝛍k)ᵀ𝚺⁻¹(𝐱-𝛍k) + ln p(𝒞k) - ln p(𝐱)
>
>
>
> ln p(𝒞1|𝐱) = ln c - (1/2)(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1) + ln p(𝒞1) - ln p(𝐱)
>
>
>
> và ln p(𝒞2|𝐱) = ln c - (1/2)(𝐱-𝛍2)ᵀ𝚺⁻¹(𝐱-𝛍2) + ln p(𝒞2) - ln p(𝐱)
>
>
>
> ln p(𝒞1|𝐱) - ln p(𝒞2|𝐱) = -(1/2)\[(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1)-(𝐱-𝛍2)ᵀ𝚺⁻¹(𝐱-𝛍2)\] + ln p(𝒞1) - ln p(𝒞2)
>
>
>
> ln \[p(𝒞1|𝐱)/p(𝒞2|𝐱)\] = -(1/2)\[(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1)-(𝐱-𝛍2)ᵀ𝚺⁻¹(𝐱-𝛍2)\] + ln \[p(𝒞1)/p(𝒞2)\]
>
>
>
> ln \[odds\] = -(1/2)\[(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1)-(𝐱-𝛍2)ᵀ𝚺⁻¹(𝐱-𝛍2)\] + ln \[p(𝒞1)/p(𝒞2)\]
>
>
>
> với K = 2: p(𝒞2|𝐱) = 1-p(𝒞1|𝐱)
>
>
>
> và vế phải cơ bản chỉ là hàm tuyến tính của 𝐱 có dạng 𝐰ᵀ𝐱 + w0 (do 𝚺 giống nhau nên hạng tử bậc 2 triệt tiêu)
>
>
>
> ln {p(𝒞1|𝐱)/\[1-p(𝒞1|𝐱)\]} = 𝐰ᵀ𝐱 + w0
>
>
>
> exp ln {p(𝒞1|𝐱)/\[1-p(𝒞1|𝐱)\]} = exp (𝐰ᵀ𝐱 + w0)
>
>
>
> ⇔ p(𝒞1|𝐱)/\[1-p(𝒞1|𝐱)\] = exp(𝐰ᵀ𝐱 + w0)
>
>
>
> ⇔ p(𝒞1|𝐱)/\[1-p(𝒞1|𝐱)\] = exp(𝐰ᵀ𝐱 + w0)
>
>
>
> ⇔ p(𝒞1|𝐱) = exp(𝐰ᵀ𝐱 + w0) - p(𝒞1|𝐱)exp(𝐰ᵀ𝐱 + w0)
>
>
>
> ⇔ p(𝒞1|𝐱) + p(𝒞1|𝐱)exp(𝐰ᵀ𝐱 + w0) = exp(𝐰ᵀ𝐱 + w0)
>
>
>
> ⇔ p(𝒞1|𝐱)\[1 + exp(𝐰ᵀ𝐱 + w0)\] = exp(𝐰ᵀ𝐱 + w0)
>
>
>
> ⇔ p(𝒞1|𝐱) = exp(𝐰ᵀ𝐱 + w0) / \[1 + exp(𝐰ᵀ𝐱 + w0)\]
>
>
>
> ⇔ p(𝒞1|𝐱) = 1 / \[1 + 1/exp(𝐰ᵀ𝐱 + w0)\] = σ(𝐰ᵀ𝐱 + w0)
>
>
>
> class condition denstity
>
>
>
> p(𝐱|𝒞1) = 𝒩(𝐱|𝛍1, 𝚺)
>
>
>
> p(𝐱|𝒞2) = 𝒩(𝐱|𝛍2, 𝚺)
>
>
>
> p(𝒞1|𝐱) = σ(𝐰ᵀ𝐱 + w0)
>
>
>
> p(Y=1|𝐱) = σ(𝛉ᵀ𝐱 + θ0)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=sePt1jQv8pE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích rõ ràng trực giác từ bài giảng của Andrew Ng và tự tái hiện chính xác bước biến đổi từ mô hình sinh (Generative Gaussian/LDA) sang dạng sigmoid của Logistic Regression trong Bishop.
>
> **✓ Strengths**
> - Nắm chắc lý do cần chuyển từ Linear Regression sang Logistic Regression cho bài toán phân loại nhị phân.
> - Chứng minh đầy đủ và chính xác từ tỷ số log-odds với giả định phân phối chuẩn cùng ma trận hiệp phương sai dẫn đến hàm sigmoid.
> - Phát biểu đúng bản chất xác suất của Logistic Regression (các biến ngẫu nhiên Y tuân theo phân phối Bernoulli có tham số phụ thuộc vào x).
>
> **💡 Deeper notes**
> - Nếu khai triển tường minh hạng tử bậc nhất và tự do, ta sẽ có công thức đẹp mắt: w = Σ⁻¹(μ₁ - μ₂) và w₀ = -(1/2)μ₁ᵀΣ⁻¹μ₁ + (1/2)μ₂ᵀΣ⁻¹μ₂ + ln[p(𝒞₁)/p(𝒞₂)].
> - Cần lưu ý tính chất một chiều: phân phối thuộc họ Exponential Family (hoặc Gaussian cùng Σ) suy ra posterior có dạng sigmoid (Logistic Regression), nhưng ngược lại Logistic Regression là mô hình phân biệt (discriminative) không bắt buộc dữ liệu thực tế phải tuân theo phân phối chuẩn.

<br>

<a id="node-w04axua"></a>

### Derivative of the Sigmoid Function

> ▶ **Video 2/2** bắt đầu ở note này (note 2/2) · [↑ Video 1](#node-ekw4f0r) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/0f39801pciuk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/be3d3d8cik7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4gium9gg9xk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rp6osd43s5k.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xttgutlf09.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/v2x48b1644.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/220jdh1mc0k.png" width="80%"></kbd></p>

> [!NOTE]
> Linear Regression model: dữ liệu (𝐱1, y1), (𝐱2, y2), ...(𝐱n, yn)
>
>
>
> Giả định:
>
>
>
> 𝐱1, 𝐱2,...là những vector mang giá trị đã biết
>
>
>
> y1, y2,....là những observed values của random variable Y1, Y2,..., độc lập với: 
>
>
>
> Yi \~ 𝒩(μ(𝐱i, 𝛉), σ²), μ(𝐱i, 𝛉) = 𝛉ᵀ𝐱i
>
>
>
> Conditional normal
>
>
>
> ---
>
>
>
> Logistic regression model: dữ liệu (𝐱1, y1), (𝐱2, y2), ...(𝐱n, yn)
>
>
>
> 𝐱1, 𝐱2,...là những vector mang giá trị đã biết
>
>
>
> y1, y2,....là những observed values của random variable Y1, Y2,..., độc lập với 
>
>
>
> Y1|𝐱1 độc lập Y2|𝐱2
>
>
>
> Yi \~ Bernoulli(μ(𝐱i, 𝛉))  conditional Bern
>
>
>
> μ(𝐱i, 𝛉) = P(Yi = 1|𝐱i) = σ(𝛉ᵀ𝐱i)
>
>
>
> ---
>
>
>
> Maximum Likelihood: ước lượng hợp lí nhất
>
>
>
> 𝒟 = (𝐱1, y1), (𝐱2, y2), ...(𝐱n, yn)
>
>
>
> Y1, p(y1) = P(Y1=y1|𝐱1)
>
>
>
> Joint conditional pmf của Y1, Y2,.. Yn
>
>
>
> p(y1,y2,....yn|𝐱1, 𝐱2,...𝐱n,𝛉) = P(Y1=y1, Y2=y2, ...Yn=yn|𝐱1, 𝐱2,...𝐱n,𝛉)
>
>
>
> p(𝐲| 𝐗, 𝛉)
>
>
>
> = P(Y1=y1|𝐱1,𝛉)P(Y2=y2|𝐱2,𝛉)...P(Yn=yn|𝐱n,𝛉)
>
>
>
> = Πi=1:n P(Yi=yi|𝐱i,𝛉)
>
>
>
> Likelihood L(𝛉|𝒟) = Πi=1:n P(Yi=yi|𝐱i, 𝛉)
>
>
>
> ---
>
> Lắp công thức pmf của Bern(p):
>
>
>
> Y \~ Bern(p): P(Y=1) = p, P(Y=0) = 1-p
>
>
>
> P(Y=y) = p^y (1-p)^(1-y)
>
>
>
> Yi \~ Bern(μ(𝐱i, 𝛉)) = Bern(h\_𝛉(𝐱i)) với h\_𝛉(𝐱i) = σ(𝛉ᵀ𝐱i)
>
>
>
> ⇒ P(Yi=yi|𝐱i, 𝛉) = h\_𝛉(𝐱i)^yi (1-h\_𝛉(𝐱i))^(1-yi)
>
>
>
> ---
>
>
>
> ..= Πi=1:n P(Yi=yi|𝐱i, 𝛉)
>
>
>
> = Πi=1:n h\_𝛉(𝐱i)^yi (1-h\_𝛉(𝐱i))^(1-yi)
>
>
>
> = Πi=1:n \[σ(𝛉ᵀ𝐱i)\]^yi (1-\[σ(𝛉ᵀ𝐱i)\])^(1-yi) → likelihood L(𝛉)
>
>
>
> L(𝛉)|𝛉=𝛉1 = 0.8: độ hợp lí của 𝛉1 khi giải thích cho dữ liệu mà mình có = 0.8
>
>
>
> L(𝛉)|𝛉=𝛉2 = 0.9: độ hợp lí của 𝛉2 khi giải thích cho dữ liệu mà mình có = 0.9
>
>
>
> L(𝛉)|𝛉=𝛉3 = 0.2: độ hợp lí của 𝛉3 khi giải thích cho dữ liệu mà mình có = 0.2
>
>
>
> L(𝛉)|𝛉=𝛉ML = 0.95: độ hợp lí của 𝛉ML khi giải thích cho dữ liệu mà mình có = 0.95, là cao nhất trong mọi 𝛉: gọi là maximum likelihood estimate của 𝛉
>
>
>
> maximize\_𝛉 L(𝛉)
>
>
>
> maximize\_𝛉 log L(𝛉) 
>
>
>
> log L(𝛉) = log \[Πi=1:n \[σ(𝛉ᵀ𝐱i)\]^yi (1-σ(𝛉ᵀ𝐱i))^(1-yi)\]
>
>
>
> = Σi=1:n log \[ \[σ(𝛉ᵀ𝐱i)\]^yi (1-σ(𝛉ᵀ𝐱i))^(1-yi)\]
>
>
>
> = Σi=1:n {log \[σ(𝛉ᵀ𝐱i)\]^yi + log (1-σ(𝛉ᵀ𝐱i))^(1-yi)\]}
>
>
>
> = Σi=1:n {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log (1-σ(𝛉ᵀ𝐱i))}
>
>
>
> tìm 𝛉 sao cho maximize log likelihood
>
>
>
> tìm 𝛉 sao cho minimize negative log likelihood = binary cross entropy loss
>
>
>
> gradient descent
>
>
>
> tìm 𝛉 sao cho minimize negative log likelihood = sum of squared loss
>
>
>
> gradient descent
>
>
>
> ---
>
>
>
> Tính đạo hàm:
>
>
>
> l(𝛉) = Σi=1:n {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log (1-σ(𝛉ᵀ𝐱i))}
>
>
>
> = Σi=1:n li(𝛉)
>
>
>
> ∂/∂θj l(𝛉) = ∂/∂θj Σi li(𝛉) = Σi ∂/∂θj li(𝛉)
>
>
>
> = Σi { ∂/∂θj {yi log \[σ(𝛉ᵀ𝐱i)\]} + ∂/∂θj {(1-yi) log (1-σ(𝛉ᵀ𝐱i)}}
>
>
>
> Xét ∂/∂θj {yi log \[σ(𝛉ᵀ𝐱i)\]}
>
>
>
> = yi ∂/∂θj log \[σ(𝛉ᵀ𝐱i)\]
>
>
>
> = yi (∂/∂\[σ(𝛉ᵀ𝐱i)\] log \[σ(𝛉ᵀ𝐱i)\] . ∂/∂\[𝛉ᵀ𝐱i\] σ(𝛉ᵀ𝐱i) . ∂/∂θj 𝛉ᵀ𝐱i\]
>
>
>
> = yi \[1/σ(𝛉ᵀ𝐱i)\] . σ'(𝛉ᵀ𝐱i). 𝐱ij\]
>
>
>
> ---
>
>
>
> σ'(z) = σ(z)(1-σ(z))
>
>
>
> ---
>
>
>
> .. = yi \[1/σ(𝛉ᵀ𝐱i)\] σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\]𝐱ij
>
>
>
> = yi \[1-σ(𝛉ᵀ𝐱i)\]𝐱ij
>
>
>
> ---
>
>
>
> Xét ∂/∂θj {(1-yi) log (1-σ(𝛉ᵀ𝐱i)
>
>
>
> = (1-yi) ∂/∂θj log (1-σ(𝛉ᵀ𝐱i)) 
>
>
>
> = (1-yi) d/d\[1-σ(𝛉ᵀ𝐱i)\] log (1-σ(𝛉ᵀ𝐱i)) . d/d\[𝛉ᵀ𝐱i\] \[1-σ(𝛉ᵀ𝐱i)\] . ∂/∂θj \[𝛉ᵀ𝐱i\]
>
>
>
> = -(1-yi) \[1/(1-σ(𝛉ᵀ𝐱i)\] . σ'(𝛉ᵀ𝐱i) . 𝐱ij
>
>
>
> = -(1-yi) \[1/(1-σ(𝛉ᵀ𝐱i)\] . σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] . 𝐱ij
>
>
>
> = -(1-yi) σ(𝛉ᵀ𝐱i) 𝐱ij
>
>
>
> Ghép lại: 
>
>
>
> yi \[1-σ(𝛉ᵀ𝐱i)\]𝐱ij - (1-yi) σ(𝛉ᵀ𝐱i) 𝐱ij
>
>
>
> = \[yi - yiσ(𝛉ᵀ𝐱i)\]𝐱ij - \[σ(𝛉ᵀ𝐱i) - yiσ(𝛉ᵀ𝐱i)\] 𝐱ij
>
>
>
> = \[yi - yiσ(𝛉ᵀ𝐱i) - σ(𝛉ᵀ𝐱i) + yiσ(𝛉ᵀ𝐱i)\] 𝐱ij
>
>
>
> = \[yi  - σ(𝛉ᵀ𝐱i)\] 𝐱ij
>
>
>
> = \[yi  - h\_𝛉(𝐱i)\] 𝐱ij
>
>
>
> ⇒ ∂/∂θj l1(𝛉) = \[y1  - h\_𝛉(𝐱1)\] 𝐱1j
>
>
>
> (𝐱, y): ∂/∂θj l(𝛉) = \[y  - h\_𝛉(𝐱)\] 𝐱j

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=2ggYVk3DoDo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, chi tiết và chính xác từng bước biến đổi đạo hàm log-likelihood cho hồi quy logistic, bám sát và làm rõ các bước tính toán trong tài liệu tham khảo.
>
> **🟡 Minor issues**
>
> **1.** *"tìm 𝛉 sao cho minimize negative log likelihood = sum of squared loss"*
>
> Câu này đặt ngay dưới phần phân loại nhị phân mà không ghi rõ là đang liên hệ lại với mô hình Linear Regression (với giả định nhiễu Gaussian), dễ khiến người đọc thoáng qua bị nhầm là áp dụng cho Logistic Regression.
>
>
> **✓ Strengths**
> - Khai triển đạo hàm bằng quy tắc chuỗi (chain rule) cực kỳ chi tiết, tính riêng từng số hạng một cách rõ ràng và chuẩn xác.
> - Nêu bật được bản chất xác suất: giả định biến ngẫu nhiên Bernoulli với tham số điều kiện cho Logistic Regression và Gaussian cho Linear Regression.
> - Hiểu rõ mối quan hệ giữa việc tối đa hóa Likelihood (Gradient Ascent) và tối thiểu hóa Negative Log-Likelihood (Gradient Descent / Cross-Entropy Loss).
>
> **💡 Deeper notes**
> - Quy tắc cập nhật tham số của Logistic Regression có dạng đại số giống hệt quy tắc LMS (Least Mean Squares) trong Hồi quy tuyến tính, nhưng hàm giả thuyết $h_\theta(x)$ ở đây là hàm phi tuyến; nguyên nhân sâu xa của sự tương đồng này đến từ việc cả hai phân phối (Bernoulli và Gaussian) đều thuộc họ phân phối mũ (Exponential Family) trong mô hình tuyến tính tổng quát (GLM).

<br>


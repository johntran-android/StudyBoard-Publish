# 2 Classification and logistic regression

📊 **Progress:** `4` Notes | `21` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note · 3 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [2.1 Logistic regression](#node-ekw4f0r) | [▶ Video 1](https://www.youtube.com/watch?v=sePt1jQv8pE)<br><sub>Tại sao hàm sigmoid xuất hiện tự nhiên trong logistic regression?</sub> |
| 2 | [Derivative of the Sigmoid Function](#node-w04axua) | [▶ Video 2](https://www.youtube.com/watch?v=2ggYVk3DoDo)<br><sub>Làm sao xây dựng hàm likelihood từ phân phối Bernoulli?</sub> |
| 3 | [Section 2.3 Newton's Method](#node-5dco4w1) | [▶ Video 3](https://www.youtube.com/watch?v=u9ZkgPTCV8Y)<br><sub>Làm sao dùng phương pháp Newton tối đa hoá hàm log-likelihood?</sub> |
| 4 | [Newton's Method for Maximization](#node-o2b7ctb) |  |

---

<a id="node-9xj0wmj"></a>

<br>

<a id="node-ekw4f0r"></a>

## 2.1 Logistic regression

> ▶ **Video 1/3** bắt đầu ở note này (note 1/4) · [Video 2 ↓](#node-w04axua) · [🗺️ Bản đồ](#ban-do)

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

> ▶ **Video 2/3** bắt đầu ở note này (note 2/4) · [↑ Video 1](#node-ekw4f0r) · [Video 3 ↓](#node-5dco4w1) · [🗺️ Bản đồ](#ban-do)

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
> Yi \~ Bernoulli(μ(𝐱i, 𝛉)) conditional Bern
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
> tìm 𝛉 sao cho maximize log likelihood, dùng gradient ascent.
>
>
>
> tương tự như linear regression: tìm 𝛉 sao cho minimize negative log likelihood = sum of squared loss, dùng gradient descent
>
>
>
> thì ở đây tìm 𝛉 sao cho maximize log likelihood dùng gradient ASscent thì cũng tương đương minimize negative log likelihood = binary cross entropy loss dùng gradient descent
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
> = \[yi - σ(𝛉ᵀ𝐱i)\] 𝐱ij
>
>
>
> = \[yi - h\_𝛉(𝐱i)\] 𝐱ij
>
>
>
> ⇒ ∂/∂θj l1(𝛉) = \[y1 - h\_𝛉(𝐱1)\] 𝐱1j
>
>
>
> (𝐱, y): ∂/∂θj l(𝛉) = \[y - h\_𝛉(𝐱)\] 𝐱j

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=2ggYVk3DoDo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, trình bày chi tiết từ bản chất xác suất (mô hình điều kiện Bernoulli), thiết lập hàm log-likelihood đến từng bước đạo hàm theo quy tắc chuỗi (chain rule).
>
> **✓ Strengths**
> - Hiểu rõ bản chất thống kê của Logistic Regression thông qua giả định phân phối có điều kiện Bernoulli.
> - Khai triển quy tắc chuỗi (chain rule) để tính đạo hàm log-likelihood cực kỳ cẩn thận, tường minh từng số hạng.
> - Nắm chắc mối liên hệ giữa việc cực đại hóa log-likelihood (gradient ascent) và cực tiểu hóa binary cross-entropy loss (gradient descent).
>
> **💡 Deeper notes**
> - Trong thực tế với tập dữ liệu gồm n mẫu, tích các xác suất Bernoulli (likelihood) thường rất nhỏ (tiến gần về 0), đây cũng là một lý do quan trọng ngoài việc thuận tiện tính toán khiến ta chuyển sang log-likelihood để tránh lỗi tràn số dưới (underflow).

<br>

<a id="node-5dco4w1"></a>

#### Section 2.3 Newton's Method

> ▶ **Video 3/3** bắt đầu ở note này (note 3/4) · [↑ Video 2](#node-w04axua) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/fjzolet3oj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lm5p9bicjqa.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/jtv54zf8ar.png" width="80%"></kbd></p>

> [!NOTE]
> Mở đầu của phần này, khi nói về thuật toán khác (gradient ascent để maximize l(𝛉)), thầy Andrew nói về Newton's method. Đây là kiến thức đã học trong giải tích đơn biến (MIT 1801), active recall chút xíu:
>
>
>
> Đại khái phương pháp này, mục đích là muốn giải phương trình f(x) = 0. Và cách làm là theo kiểu lặp đi lặp lại như sau:
>
>
>
> Bắt đầu từ một điểm x0
>
>
>
> Vẽ tiếp tuyến của hàm f(x) tại x0, phương trình cuả nó cũng chính là xấp xỉ bậc nhất của f(x) tại x0: g(x) = f(x0) + f'(x0)(x-x0) (= f'(x0)x + f(x0)-f'(x0)x0)
>
>
>
> Tìm giao điểm của nó với trục hoành: Đồng nghĩa giải g(x) = 0
>
>
>
> ⇔ f'(x0)x + f(x0) - f'(x0)x0 = 0
>
>
>
> ⇔ f'(x0)x + f(x0) = f'(x0)x0
>
> \
> ⇔ f'(x0)x = f'(x0)x0 - f(x0)
>
>
>
> ⇔ x = f'(x0)x0/f'(x0) - f(x0)/f'(x0) (giả định f'(x0) khác 0)
>
>
>
> ⇔ x = x0 - f(x0)/f'(x0)
>
>
>
> gọi đây là x1
>
>
>
> Lặp lại các bước trên (xét tiếp tuyến tại x1, tìm giao điểm với trục hoành,....)
>
>
>
> Kết quả là, nếu điểm khởi đầu x0 không quá xa nghiệm thật của f(x) = 0, thì thuật toán sẽ hội tụ về nghiệm thật.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=u9ZkgPTCV8Y)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác và rõ ràng. Bạn đã tự diễn giải và chứng minh lại công thức cập nhật của phương pháp Newton bằng xấp xỉ tuyến tính một cách mạch lạc.
>
> **✓ Strengths**
> - Tự suy dẫn lại công thức cập nhật từ phương trình tiếp tuyến một cách chính xác từng bước.
> - Nêu rõ điều kiện kỹ thuật f'(x0) khác 0 để công thức cập nhật có nghĩa.
> - Nắm đúng bản chất trực quan hình học và điều kiện điểm khởi đầu không được quá xa nghiệm để thuật toán hội tụ.
>
> **💡 Deeper notes**
> - Khi điểm khởi đầu đủ gần nghiệm (và f'(nghiệm) khác 0), phương pháp Newton có tốc độ hội tụ bậc 2 (quadratic convergence), giải thích lý do bài giảng dùng từ 'rapidly approach'.
> - Sau này khi áp dụng Newton's method để tối đa hóa hàm mục tiêu l(θ), ta sẽ tìm nghiệm của đạo hàm bậc nhất, tức giải phương trình l'(θ) = 0, dẫn đến công thức chứa đạo hàm bậc hai (Hessian ở trường hợp nhiều chiều).

**🔗 See also:** [Newton's method — motivation and root finding *(Mit 18.01)*](../a0_mit1801/lec_13_newtons_method.md#node-fy1rxa9)

<br>

<a id="node-o2b7ctb"></a>

##### Newton's Method for Maximization

<p align="center"><kbd><img src="assets/7ls2ursi0lb.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wdnr1hed7c.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1762kb6fltg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/7wkbxjpr6ef.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/o3kxspr3p0e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ftmu63h4df6.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/yu9xnxroy6j.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, chưa bàn đến bản chất của nó, (tí nữa mình sẽ nói), thì có thể áp dụng nó vào việc giải bài toán đi tìm MLE của 𝛉: maximize theo 𝛉 hàm log likelihood l(𝛉) ra sao?
>
>
>
> À là vì, điều kiện cần tối ưu bậc nhất nói để tìm cực trị ta sẽ tìm ứng cử viên, là điểm thỏa đạo hàm bằng 0:
>
>
>
> ví dụ hàm l(θ) đơn biến: l'(θ) = 0
>
>
>
> hay với hàm đa biến, là vector gradient = 0, tức ∇l(𝛉) = 0.
>
>
>
> Như vậy có thể áp dụng Newton's method để giải l'(θ) = 0:
>
>
>
> Bắt đầu với θ = θ0 nào đó, update theo thuật toán: θ := θ - l'(θ)/l''(θ)
>
>
>
> Với hàm l(𝛉) đa biến, rule này trở thành 𝛉 := 𝛉 - 𝐇⁻¹∇l(𝛉), với 𝐇 là matrix Hessian của l(𝛉) (chú ý, đây là Hessian của log likelihood, không phải là hessian của hàm j, mà trong câu a của ps1 ta đi tìm và chứng minh nó positive semi definite, dù hai cái có liên hệ nhau vì J = (1/m) negative log likelihood, nên 𝐇\_J = (-1/m) 𝐇\_l, Hessian của của J = (-1/m) Hessian của log likelihood)
>
>
>
> So với batch gradient ascent, thì Newton's method thường là nhanh hơn (hội tụ nhanh hơn). Nhưng nhược điểm chính là tính toán tốn kém do phải tính toán với matrix Hessian. Do đó khi bài toán lớn (deep learning), người ta không dùng cái này, còn ở phạm vi assigmnent, có thể dùng được. Và thuật toán này, khi dùng trong việc tìm 𝛉 giúp maximize log likelihood thì người ta gọi là Fisher scoring.
>
>
>
> (trong Casella, mình được biết, đạo hàm hàm log likelihood được gọi là hàm score)
>
>
>
> ∂/∂𝛉 log L(𝛉|𝐱)
>
>
>
> ---
>
>
>
> Phần này mình sẽ nói về bản chất của Newton's method, cũng là giúp hiểu công thức khái quát 𝛉 := 𝛉 - 𝐇⁻¹∇l(𝛉):
>
>
>
>
>
> BẢN CHẤT LÀ: TẠI MỘT ĐIỂM ĐANG ĐỨNG, ĐỂ TÌM HƯỚNG ĐI ĐẾN ĐIỂM TIẾP THEO, (LÊN, HOẶC XUỐNG, TÙY THEO ĐANG MAXIMIZE HAI MINIMIZE) TA COI HÀM SỐ NHƯ HÀM BẬC HAI.
>
>
>
>
>
> Ví dụ, đang muốn maximize theo 𝐱 hàm f(𝐱), là một hàm phi tuyến phức tạp, khiến không biết cách nào để từ 𝐱0, nhảy đến (+ 𝐝) để có 𝐱\*, nơi f(𝐱) max:
>
>
>
> Thì từ 𝐱0 là điểm đang đứng, ta coi f như hàm bậc hai, tức là thay f(𝐱) bởi hàm g(𝐱) là xấp xỉ bậc hai của nó tại 𝐱0: f(𝐱) ≈ f(𝐱0) + ∇f(𝐱0)(𝐱 - 𝐱0) + (1/2)(𝐱 - 𝐱0)ᵀ ∇²f(𝐱0)(𝐱 - 𝐱0), tức là xét hàm g(𝐱):
>
>
>
> g(𝐱) = f(𝐱0) + ∇f(𝐱0)ᵀ(𝐱 - 𝐱0) + (1/2)(𝐱 - 𝐱0)ᵀ ∇²f(𝐱0)(𝐱 - 𝐱0)
>
>
>
> Đổi biến thành g(𝐝): 𝐝 = 𝐱 - 𝐱0:
>
>
>
> g(𝐱) = f(𝐱0) + ∇f(𝐱0)ᵀ𝐝 + (1/2)𝐝ᵀ ∇²f(𝐱0)𝐝
>
>
>
> = (1/2)𝐝ᵀ ∇²f(𝐱0)𝐝 + ∇f(𝐱0)ᵀ𝐝 + f(𝐱0)
>
>
>
> Đây có dạng hàm bậc hai (1/2) 𝐝ᵀ𝐏𝐝 + 𝐪ᵀ𝐝 + r.
>
>
>
> với 𝐏 = ∇²f(𝐱0), 𝐪 = ∇f(𝐱0), và r = f(𝐱0)
>
>
>
> Nếu 𝐏 đối xứng thì 𝐏 chính là Hessian của hàm bậc hai này (nếu không thì Hessian là 𝐏/2 + 𝐏ᵀ/2) , và nếu 𝐏 đối xứng xác định âm thì hàm này lõm ngặt, còn xác định bán âm thì là hàm lõm. Trong cả hai case, thì tìm được local maximum thì cũng là global maximum.
>
>
>
> Đồng thời, gradient của hàm bậc hai này chính là 𝐏𝐝 + 𝐪 (nếu 𝐏 không đối xứng thì là (1/2)(𝐏 + 𝐏ᵀ)𝐝 + 𝐪), cho gradient bằng 0 ta có điểm dừng: 𝐏𝐝 + 𝐪 = 0. Và nếu 𝐏 khả nghịch, thì 𝐝 = - 𝐏⁻¹𝐪
>
>
>
> Vậy áp vào đây, matrix 𝐏 đang là ∇²f(𝐱0), vì là Hessian của f, nên nó đối xứng. Và giả sử nó xác định bán âm, ta sẽ có hàm g(𝐱) là hàm lõm như nói ở trên. Và gỉa sử nó khả nghịch luôn (điều này + với xác định bán âm sẽ đồng nghĩa nó xác định âm luôn) thì ta sẽ có điểm dừng là: - 𝐏⁻¹𝐪 = - ∇²f(𝐱0)⁻¹∇f(𝐱0). Và như vậy đây cũng là maximizer.
>
>
>
> Do đó, nếu coi hàm f như hàm bậc hai, thì từ 𝐱0, vector 𝐝 giúp maximize hàm này là - ∇²f(𝐱0)⁻¹∇f(𝐱0). Cũng chính là khi tính 𝐱1 = 𝐱0 - ∇²f(𝐱0)⁻¹∇f(𝐱0), thì chính là ta đang thực hiện bước nhảy từ 𝐱0 đến điểm giúp maximize hàm bậc hai xấp xỉ hàm f tại 𝐱0.
>
>
>
> Đó chính là ý nghĩa của Newton method.
>
>
>
> Áp dụng cho bài toán maximize hàm l(𝛉), thì bước update sẽ là:
>
>
>
> 𝛉1 = 𝛉0 - ∇²l(𝛉0)⁻¹∇l(𝛉0)
>
>
>
> hay 𝛉 := 𝛉 - ∇²l(𝛉)⁻¹∇l(𝛉)
>
>
>
> nếu gọi 𝐇 là hessian tại 𝛉 thì ta có công thức trong lecture note:
>
>
>
> 𝛉 := 𝛉 - 𝐇⁻¹∇l(𝛉)
>
>
>
> Như vậy, có thể thấy câu a của PS1 muốn ta chứng minh Hessian của J positive semi definite nhằm đảm bảo thỏa điều kiện hàm J lồi, giúp hàm log likelihood concave, giúp thỏa nếu tìm được điểm dừng thì cũng chính là global maximizer (của l(𝛉)).
>
>
>
> Nhưng có thể hiểu, là để dùng Newton step, thì Hessian của J phải khả nghịch để khả ngịch, và cùng với xác định bán dương thì nó thành xác định dương
>
>
>
> ---
>
> (phần note ghi trong video)
>
>
>
>  h(θ) = l(θ0) + l'(θ0)(θ-θ0) + (1/2) l''(θ0) (θ-θ0)²
>
>
>
> Đặt d = θ-θ0, h(d) = l(θ0) + l'(θ0)d + (1/2) l''(θ0) d²
>
>
>
> minimize_d h(d) = (1/2) l''(θ0) d² + l'(θ0)d + l(θ0)
>
>
>
> a = l''(θ0), b = l'(θ0), c = l(θ0)
>
>
>
> h(d) = (1/2) ad² + bd + c
>
>
>
> h'(d) = ad + b
>
>
>
> h'(d) = 0 ⇔ d = -b/a = -l'(θ0)/ l''(θ0)
>
>
>
> θ := θ - l'(θ0)/ l''(θ0)
>
>
>
> ---
>
>
>
> l(𝛉)
>
>
>
> h(𝛉) là xấp xỉ bậc hai của l(𝛉) tại 𝛉0:
>
>
>
> Đơn biến: l(θ) ≈ l(θ0) + l'(θ0)(θ-θ0) + (1/2) l''(θ0) (θ-θ0)²
>
>
>
> Đa biến: l(𝛉) ≈ l(𝛉0) + ∇l(𝛉0)ᵀ(𝛉-𝛉0) + (1/2)(𝛉-𝛉0)ᵀ∇²l(𝛉0)(𝛉-𝛉0)
>
>
>
> minimize 𝛉 h(𝛉) = l(𝛉0) + ∇l(𝛉0)ᵀ(𝛉-𝛉0) + (1/2)(𝛉-𝛉0)ᵀ∇²l(𝛉0)(𝛉-𝛉0)
>
>
>
> đặt 𝐝 = 𝛉-𝛉0
>
>
>
> minimize 𝐝 h(𝐝) = l(𝛉0) + ∇l(𝛉0)ᵀ𝐝 + (1/2)𝐝ᵀ∇²l(𝛉0)𝐝
>
>
>
> = (1/2)𝐝ᵀ∇²l(𝛉0)𝐝 + ∇l(𝛉0)ᵀ𝐝 + l(𝛉0)
>
>
>
> ---
>
>
>
>  Dạng hàm bậc hai tổng quát: f(𝐱) = (1/2)𝐱ᵀ𝐏𝐱 + 𝐪ᵀ𝐱 + r
>
>
>
>  ∇f(𝐱) = (1/2)(𝐏 + 𝐏ᵀ)𝐱 + 𝐪
>
>
>
> Nếu 𝐏 đối xứng:  ∇f(𝐱) = 𝐏𝐱 + 𝐪
>
>
>
> ---
>
>
>
>  Gradient của h(𝐝): ∇h(𝐝) = ∇²l(𝛉0)𝐝 + ∇l(𝛉0)
>
>
>
> Cho gradient = 0: ∇²l(𝛉0)𝐝 + ∇l(𝛉0) = 0
>
>
>
> ⇔ ∇²l(𝛉0)𝐝 = -∇l(𝛉0)
>
>
>
> ⇔ 𝐝 = -\[∇²l(𝛉0)\]⁻¹∇l(𝛉0)
>
>
>
> 𝛉1 = 𝛉0 - 𝐇⁻¹∇l(𝛉0)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc bản chất tối ưu của phương pháp Newton qua xấp xỉ Taylor bậc hai và biến đổi đại số chuẩn xác.
>
> **✓ Strengths**
> - Nắm vững bản chất hình học và đại số của Newton's method: xấp xỉ hàm mục tiêu bằng một paraboloid (hàm bậc hai) rồi nhảy thẳng tới điểm cực trị của hàm xấp xỉ đó.
> - Tự dẫn xuất đầy đủ đạo hàm của dạng toàn phương đa biến (1/2)d^T P d + q^T d + r và chỉ ra điều kiện để điểm dừng là cực đại toàn cục (ma trận đối xứng xác định âm).
> - Phân biệt chính xác mối quan hệ giữa hàm mất mát J(θ) (negative log-likelihood) và log-likelihood l(θ), bao gồm cả hệ số tỉ lệ (-1/m) giữa hai ma trận Hessian.
>
> **💡 Deeper notes**
> - Về thuật ngữ 'Fisher scoring': Trong trường hợp tổng quát, Fisher scoring thay ma trận Hessian quan sát (observed Hessian) bằng kỳ vọng của ma trận thông tin Fisher (expected Fisher information). Với Logistic Regression (thuộc họ GLM với hàm canonical link), Hessian thực tế không phụ thuộc vào nhãn y nên hai ma trận này trùng nhau, do đó Newton-Raphson trùng với Fisher scoring.
> - Về quy ước hàm l(θ): Ở nửa đầu ghi chú bạn xét bài toán maximize log-likelihood l(θ) (Hessian âm), còn ở phần chép video bên dưới bạn ghi 'minimize_d h(d)' tương ứng với việc coi l(θ) là negative log-likelihood (hàm lồi, Hessian dương). Bản chất công thức cập nhật θ := θ - H^{-1}∇ giữ nguyên vì dấu của gradient và Hessian tự triệt tiêu lẫn nhau.

<br>


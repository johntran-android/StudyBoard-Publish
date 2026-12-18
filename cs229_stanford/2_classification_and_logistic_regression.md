# 2 Classification and logistic regression

📊 **Progress:** `1` Notes | `8` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note · 1 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [2.1 Logistic regression](#node-ekw4f0r) | [▶ Video 1](https://www.youtube.com/watch?v=sePt1jQv8pE)<br><sub>Tại sao hàm sigmoid xuất hiện tự nhiên trong logistic regression?</sub> |
| 2 | [Derivative of the Sigmoid Function](#node-w04axua) |  |
| 3 | [Gradient Ascent Update Rule](#node-4gg0da9) |  |

---

<a id="node-9xj0wmj"></a>

<br>

<a id="node-ekw4f0r"></a>

## 2.1 Logistic regression

> ▶ **Video 1/1** bắt đầu ở note này (note 1/3) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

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

<p align="center"><kbd><img src="assets/0f39801pciuk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/be3d3d8cik7.png" width="80%"></kbd></p>

<br>

<a id="node-4gg0da9"></a>

#### Gradient Ascent Update Rule

<p align="center"><kbd><img src="assets/0m0lkdbmceqg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6qnfox47vu.png" width="80%"></kbd></p>

<br>


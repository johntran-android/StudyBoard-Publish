# 1 Linear Regression

📊 **Progress:** `2` Notes | `8` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**2 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [1 Linear Regression](#node-lgqrv79) | [▶ Video 1](https://www.youtube.com/watch?v=9bqQuZJyQdk)<br><sub>Tại sao cực tiểu tổng bình phương sai số tương đương MLE? (phần 1)</sub> |
| 2 | [1.1 LMS Algorithm](#node-hysxlho) | [▶ Video 2](https://www.youtube.com/watch?v=sqzGZXxg4dU)<br><sub>Làm sao suy ra quy tắc cập nhật LMS từ gradient descent? (phần 2)</sub> |

---

<a id="node-lgqrv79"></a>

> ▶ **Video 1/2** bắt đầu ở note này (note 1/2) · [Video 2 ↓](#node-hysxlho) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/m28vml7cyeh.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6bon092zqo4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/2t53xmtru7i.png" width="80%"></kbd></p>

> [!NOTE]
> Thầy Andrew cho bộ dataset thế này, (𝐱i, ti) là cặp (vector feature 𝐱: ngôi nhà gồm diện tích và số phòng, t = giá bán)
>
>
>
> Lưu ý rằng khi tự thiết kế một learning problem, ta sẽ tự quyết định sẽ dùng feature nào.
>
>
>
> ---
>
>
>
> Kế đến chính là nói đến việc chọn một mô hình.Hiểu đơn giản thì là chọn một cách biểu diễn hàm h\_θ(x), ví dụ, dùng dạng tuyến tính:
>
>
>
> h\_𝛉(𝐱) = 𝛉ᵀ𝐱 (hay h(𝐱) cho gọn)
>
>
>
> Với 𝐱 là (1, x1,...xd)ᵀ và 𝛉 = (θ0,...θd)ᵀ, θ0 là bias, θ1,..là weights), như vậy với các 𝛉 khác nhau sẽ làm thành một không gian (space) các hàm tuyến tính map từ 𝒳 tới 𝒴 (𝒳 chỉ là không gian chứa mọi vector 𝐱, ví dụ ở đây là R^d+1, 𝒴 ở đây là R)
>
>
>
> sau đó ta mới định nghĩa ra hàm cost để đo độ chênh giữa dự đoán (h(𝐱i) và yi (hay ti)):
>
>
>
> J(𝛉) = (1/2) Σi (h(𝐱i) - yi)²
>
>
>
> Để rồi đi tìm 𝛉 sao cho minimize hàm J này.
>
>
>
> ---
>
>
>
> Đó là góc nhìn hoàn toán là bài toán tối ưu thuần túy, còn nếu nhìn nó theo bài toán suy luận thống kê (Bishop, Casella) thì ta sẽ thấy như sau: Chính là ta chọn mô hình: Linear Regression model, cơ bản là ta đang giả định như sau:
>
>
>
> 𝐱1,𝐱2,...là các vector đã biết
>
>
>
> t1,t2 ....là observed values của các random variable T1,T2,...độc lập nhau dựa trên 𝐱i (condional indepedent), và tụi này có phân phối như sau:
>
>
>
> Ti \~ 𝒩(μ(𝐱i, 𝛉), 1/β)) với μ(𝐱i, 𝛉) = 𝛉ᵀ𝐱i
>
>
>
> Có nghĩa là: Ta đang giả định rằng Ti là random variable có phân phối conditional normal với mean là hàm tuyến tính theo 𝐱 và 𝛉: E\[T|𝐱\] = 𝛉ᵀ𝐱, và phương sai thì giống nhau ở mọi Ti, (mean thì khác nhau do phụ thuộc 𝐱i khác nhau.)
>
>
>
> Để rồi, với giả định này (mô hình này), ta đi thực hiện suy luận: ước lượng (estimate) tham số của phân phối điều kiện này:
>
>
>
> Nếu giả định rằng T trong thực tế thật sự tuân theo phân phối conditional normal như trên, thì μ(𝐱, 𝛉) sẽ là hàm tuyến tính với bộ tham số 𝛉 thật sự nào đó, để ta có một hàm μ(𝐱, 𝛉) thật, giúp nhận vào 𝐱 tính ra E\[T|𝐱\]. Nhưng dĩ nhiên ta không biết hàm này, hay 𝛉 thật là gì, vậy thì toán thống kê cho ta công cụ để ước lượng giá trị của 𝛉, cũng là ước lượng ra hàm μ(𝐱, 𝛉) thật, mà phương pháp điển hình là MLE:
>
>
>
> Hàm likelihood: L(𝛉|𝒟) = f(𝒟|𝛉) = f(t1,t2,....|𝐱1,𝐱2, 𝛉)
>
>
>
> do giả định Ti độc lập:
>
>
>
> .. = Πi f(ti|𝐱i, 𝛉)
>
>
>
> Log likelihood: log Πi f(ti|𝐱i, 𝛉) = Σi log f(ti|𝐱i, 𝛉) = Σi log \[c1 exp\[-(ti-𝛍(𝐱i, 𝛉))²/2(1/β)\]
>
>
>
> = c2 + Σi log exp\[-(β/2)(ti-𝛍(𝐱i, 𝛉))²\]
>
>
>
> = c2 + Σi \[-(β/2)(ti-𝛍(𝐱i, 𝛉))²\]
>
>
>
> = c2 - (β/2) Σi (ti-𝛍(𝐱i, 𝛉))²
>
>
>
> Vì hàm log monotone, nên 𝛉 giúp maximize log likelihood cũng sẽ maximize likelihood, cũng như có thể bỏ các hằng số đi, ta có bài toán:
>
>
>
> maximize\_𝛉 - (β/2) Σi (ti-𝛍(𝐱i, 𝛉))²
>
>
>
> tương đương tiếp, đổi sang minimize và bỏ đi β vốn là precision, phải dương
>
>
>
> minimize\_𝛉 (1/2) Σi (ti-𝛍(𝐱i, 𝛉))²
>
>
>
> Như vậy, đi tìm MLE estimator của 𝛉 cũng chính là đi tìm 𝛉 giúp minimize SSE cost function J

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=9bqQuZJyQdk)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn không chỉ nắm vững nội dung bài giảng của Andrew Ng về Linear Regression mà còn chủ động mở rộng, kết nối rất chuẩn xác sang góc nhìn suy luận thống kê (MLE dưới giả định phân phối chuẩn) theo sách Bishop.
>
> **✓ Strengths**
> - Hiểu đúng và biểu diễn chuẩn xác dạng hàm giả thuyết (hypothesis) tuyến tính $h(x) = \theta^T x$ với quy ước thêm intercept term $x_0 = 1$.
> - Kết nối mượt mà giữa góc nhìn tối ưu hóa thuần túy (minimize hàm loss bình phương) với góc nhìn thống kê suy luận (Maximum Likelihood Estimation).
> - Khai triển toán học cho hàm log-likelihood và bước chuyển từ maximize sang minimize hàm $J(\theta)$ rất chặt chẽ, chính xác.
>
> **💡 Deeper notes**
> - Khi giả định $T_i \sim \mathcal{N}(\mu(x_i, \theta), 1/\beta)$, giả định phương sai không đổi với mọi $x$ được gọi là tính đẳng phương sai (homoscedasticity).
> - Về mặt ký hiệu: Trong slide của Andrew Ng, chỉ số mẫu thường được đặt ở số mũ trong ngoặc đơn như $x^{(i)}$, còn chỉ số dưới $x_j$ dành cho feature. Bạn dùng $x_i$ (theo chuẩn Bishop) là hoàn toàn hợp lệ, chỉ cần chú ý phân biệt khi đọc song song cả hai tài liệu.

<br>

<a id="node-hysxlho"></a>

## 1.1 LMS Algorithm

> ▶ **Video 2/2** bắt đầu ở note này (note 2/2) · [↑ Video 1](#node-lgqrv79) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/752vt6ztp19.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/im907bwmse.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/hztehsv4d08.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vh3jkdkigd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ded6e3bh6q.png" width="80%"></kbd></p>

> [!NOTE]
> Nói về thuật toán Least Mean Square
>
>
>
> Cơ bản thì đây là thuật toán gradient steepest descent: Dùng hướng dốc xuống nhất để đi, step size α.
>
>
>
> Vì sao steepest decrease?
>
>
>
> Vì ∇J chính là hướng dốc lên nhất: giải bài toán maximize ∇Jᵀd (directional derivative) s.t ||d|| = 1, ta sẽ có d = ∇J/||∇J||
>
>
>
> Thuật toán: 𝛉 := 𝛉 + α (-∇J)
>
>
>
> ---
>
>
>
> J(𝛉): vector - scalar
>
>
>
> ∇J = (∂J/∂θ0, ∂J/∂θ1, ...)
>
>
>
> Tính ∇J:
>
>
>
> J(𝛉) = Σi=1:n (1/2) (h(𝐱i, 𝛉) - yi)²
>
>
>
> Vì J = Σi=1:n Ji (error tính bởi data point i'th)
>
>
>
> nên ∇J = Σi ∇Ji
>
>
>
> (d/d𝛉 J(𝛉) = d/d𝛉 Σi Ji(𝛉) = Σi d/d𝛉 Ji(𝛉) = Σi ∇Ji(𝛉))
>
>
>
> Với Ji = (1/2) (h(𝐱i) - yi)² = (1/2) (𝛉ᵀ𝐱i - yi)² = (1/2) \[(𝛉ᵀ𝐱i)² - 2(𝛉ᵀ𝐱i)yi + yi²\]
>
>
>
> = (1/2) (𝛉ᵀ𝐱i 𝛉ᵀ𝐱i) - yi(𝐱iᵀ𝛉) + (1/2)yi²
>
>
>
> = (1/2) (𝛉ᵀ𝐱i𝐱iᵀ𝛉) - yi(𝐱iᵀ𝛉) + (1/2)yi²
>
>
>
> yi (𝐱iᵀ𝛉) = (yi𝐱iᵀ𝛉)
>
>
>
> = (1/2) (𝛉ᵀ𝐱i𝐱iᵀ𝛉) - (yi 𝐱i)ᵀ𝛉 + (1/2)yi²
>
>
>
> ∇Ji = 𝐱i𝐱iᵀ𝛉 - yi 𝐱i
>
>
>
> (f(𝐱) = (1/2)𝐱ᵀ𝐏𝐱 + 𝐪ᵀ𝐱 + r
>
>
>
> ∇f(𝐱) = (1/2)(𝐏 + 𝐏ᵀ)𝐱 + 𝐪, nếu 𝐏 đối xứng: 𝐏𝐱 + 𝐪
>
>
>
> df = f(𝐱 + d𝐱) - f(𝐱) = \[(1/2)(𝐏 + 𝐏ᵀ)𝐱 + 𝐪\]ᵀd𝐱 ⇒ ∇f(𝐱) = (1/2)(𝐏 + 𝐏ᵀ)𝐱 + 𝐪)
>
>
>
>
>
> ∇Ji = 𝐱i(𝐱iᵀ𝛉) - yi 𝐱i = 𝐱iᵀ𝛉 𝐱i - yi 𝐱i = (𝐱iᵀ𝛉 - yi) 𝐱i = \[h(𝐱i) - yi\] 𝐱i
>
>
>
> ⇒ -∇Ji = \[yi - h(𝐱i)\] 𝐱i
>
>
>
> \-∇J = Σi (-∇Ji) = Σi \[yi - h(𝐱i)\] 𝐱i
>
>
>
> ---
>
>
>
> Vậy: 
>
>
>
> Nếu dùng ∇Ji để update thì sẽ là:
>
>
>
> (toàn bộ vector) 𝛉 := 𝛉 + α (-∇Ji) = 𝛉 + α (yi - h(𝐱i)) 𝐱i
>
>
>
> (từng phần tử) θj := θj + α (yi - h(𝐱i)) xij
>
>
>
> Nếu dùng ∇J để update thì sẽ là:
>
>
>
> (toàn bộ vector) 𝛉 := 𝛉 + α(-∇J) = 𝛉 + α Σi (-∇Ji) 
>
>
>
> = 𝛉 + α Σi \[yi - h(𝐱i)\] 𝐱i
>
>
>
> = 𝛉 + α { \[y1 - h(𝐱1)\] 𝐱1 +  \[y2 - h(𝐱2)\] 𝐱2 + ....\]
>
>
>
> = 𝛉 +  α\[y1 - h(𝐱1)\] 𝐱1 +  α\[y2 - h(𝐱2)\] 𝐱2 + ....
>
>
>
>
>
> (từng phần tử) θj := θj + Σi α (yi - h(𝐱i)) xij
>
>
>
> ---
>
>
>
> Vì sao nói hàm J convex quadratic:
>
>
>
> J = (1/2) Σi (h(𝐱i) - yi)² 
>
>
>
> = (1/2) Σi (𝐱iᵀ𝛉 - yi)² = (1/2)||𝐗𝛉 - 𝐲||² = (1/2) (𝐗𝛉 - 𝐲)ᵀ(𝐗𝛉 - 𝐲)
>
>
>
> = (1/2) (𝛉ᵀ𝐗ᵀ - 𝐲ᵀ)(𝐗𝛉 - 𝐲)
>
>
>
> = (1/2) (𝛉ᵀ𝐗ᵀ𝐗𝛉 - 𝐲ᵀ𝐗𝛉 - 𝛉ᵀ𝐗ᵀ𝐲 + 𝐲ᵀ𝐲)
>
>
>
> = (1/2) (𝛉ᵀ𝐗ᵀ𝐗𝛉 - 𝐲ᵀ𝐗𝛉 - 𝐲ᵀ𝐗𝛉 + 𝐲ᵀ𝐲)
>
>
>
> = (1/2) 𝛉ᵀ𝐗ᵀ𝐗𝛉 - 𝐲ᵀ𝐗𝛉 + (1/2)(𝐲ᵀ𝐲)
>
>
>
> ⇒ đây là quadratic function theo 𝛉. với Hessian 𝐗ᵀ𝐗 là matrix đối xứng xác định bán dương, nên đây là hàm lồi
>
>
>
> positive semi definite: 𝐳ᵀ𝐗ᵀ𝐗𝐳 = (𝐗𝐳)ᵀ(𝐗𝐳) = ||𝐗𝐳||² ≥ 0 với mọi 𝐳
>
>
>
>
>
> nếu 𝐗 full column rank tức các cột độc lập tuyến tính, 𝐗ᵀ𝐗 sẽ full rank, đồng nghĩa det khác 0, khi đó, cũng xác định dương, dẫn đến bài toán lồi ngặt, giúp global minimum là duy nhất

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=sqzGZXxg4dU)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu bản chất toán học từ đạo hàm vector, nghiệm bài toán hướng dốc nhất (directional derivative) cho đến tính lồi (convexity) và Hessian của hàm mục tiêu.
>
> **✓ Strengths**
> - Giải thích bản chất 'steepest decrease' qua bài toán tối ưu đạo hàm theo hướng (directional derivative) kết hợp chuẩn vector rất trực quan và chính xác.
> - Tự triển khai đạo hàm vector và ma trận thay vì chỉ chép lại đạo hàm từng phần tử theo scalar như trong tài liệu gốc.
> - Chứng minh chặt chẽ tính lồi của hàm bậc hai qua ma trận Hessian $X^T X$ và điều kiện full column rank để có nghiệm cực tiểu toàn cục duy nhất.
>
> **💡 Deeper notes**
> - Quy tắc LMS (Widrow-Hoff) ở trang 2 áp dụng cho từng mẫu (online/stochastic gradient descent), trong khi ở trang 3 tính tổng qua toàn bộ $n$ mẫu là Batch Gradient Descent.
> - Điều kiện hội tụ của Gradient Descent đối với hàm toàn phương lồi ngặt yêu cầu learning rate $\alpha < 2 / \lambda_{\max}(X^TX)$.

<br>


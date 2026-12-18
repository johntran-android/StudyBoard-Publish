# 1 Linear Regression

📊 **Progress:** `9` Notes | `33` Screenshots | `8` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**12 note · 6 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [1 Linear Regression](#node-lgqrv79) | [▶ Video 1](https://www.youtube.com/watch?v=9bqQuZJyQdk)<br><sub>Tại sao cực tiểu tổng bình phương sai số tương đương MLE?</sub> |
| 2 | [1.1 LMS Algorithm](#node-hysxlho) | [▶ Video 2](https://www.youtube.com/watch?v=sqzGZXxg4dU)<br><sub>Làm sao suy ra quy tắc cập nhật LMS từ gradient descent? (phần 2)</sub> |
| 3 | [Batch Gradient Descent Fitting](#node-y3hhliw) | [▶ Video 3](https://youtu.be/7CkjGmaO5UA)<br><sub>Vì sao Stochastic Gradient Descent nhanh hơn Batch Gradient Descent?</sub> |
| 4 | [1.2 The normal equations](#node-lit3wmx) |  |
| 5 | [Matrix Derivatives for Normal Equations](#node-pnl1rq5) | [▶ Video 4](https://www.youtube.com/watch?v=kcJ_nArR8b4)<br><sub>Làm sao dùng vi phân ma trận để tìm nghiệm normal equation?</sub> |
| 6 | [Least-Squares Cost Function](#node-szwyc05) | [▶ Video 5](https://www.youtube.com/watch?v=joRr5-iQwSc)<br><sub>Tại sao chiếu y lên không gian cột suy ra normal equation?</sub> |
| 7 | [1.3 Probabilistic interpretation](#node-zprj43m) |  |
| 8 | [Section 1.3 Probabilistic Interpretation](#node-egifnud) | [▶ Video 6](https://www.youtube.com/watch?v=gmMGJ9dlX0A)<br><sub>Vì sao hồi quy tuyến tính dùng tổng bình phương sai số?</sub> |
| 9 | [Maximum Likelihood Estimation](#node-7979yen) |  |
| 10 | [1.4 Locally weighted linear regression (optional](#node-t9nzqos) |  |
| 11 | [Locally Weighted Linear Regression](#node-v409r5n) |  |
| 12 | [Locally Weighted Linear Regression](#node-lbmre3k) |  |

---

<a id="node-lgqrv79"></a>

> ▶ **Video 1/6** bắt đầu ở note này (note 1/12) · [Video 2 ↓](#node-hysxlho) · [🗺️ Bản đồ](#ban-do)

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

> ▶ **Video 2/6** bắt đầu ở note này (note 2/12) · [↑ Video 1](#node-lgqrv79) · [Video 3 ↓](#node-y3hhliw) · [🗺️ Bản đồ](#ban-do)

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
> = 𝛉 + α { \[y1 - h(𝐱1)\] 𝐱1 + \[y2 - h(𝐱2)\] 𝐱2 + ....\]
>
>
>
> = 𝛉 + α\[y1 - h(𝐱1)\] 𝐱1 + α\[y2 - h(𝐱2)\] 𝐱2 + ....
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

**🔗 See also:** [Matrix Derivatives for Normal Equations](#node-pnl1rq5)

<br>

<a id="node-y3hhliw"></a>

### Batch Gradient Descent Fitting

> ▶ **Video 3/6** bắt đầu ở note này (note 3/12) · [↑ Video 2](#node-hysxlho) · [Video 4 ↓](#node-pnl1rq5) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/my0s7xs4sgp.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xoiib7grdy.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/2ebur11geek.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/aqhj1xsdg9g.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý: nếu dùng gradient từ error của toàn bộ training set để update 𝛉, đó gọi là batch gradient descent.
>
>
>
> Còn nếu mỗi lần update chỉ dùng gradient của error từ một training sample, thì gọi là stochastic gradient descent.
>
>
>
> Khi train với large dataset, stochastic GD thường được dùng hơn vì nó tiếp cận vùng gần minimum nhanh hơn, tuy nhược điểm là có thể sẽ không bao giờ hội tụ chính xác về minimum nhưng thường như vậy là đủ tốt rồi. Còn batch gradient decent tuy sẽ đảm bảo hội tụ về minimum nhưng chậm hơn và chi phí tính toán cao hơn khi large dataset.

📹 [Xem video trên YouTube](https://youtu.be/7CkjGmaO5UA)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác và đầy đủ sự khác biệt cốt lõi giữa Batch Gradient Descent và Stochastic Gradient Descent theo tài liệu học.
>
> **✓ Strengths**
> - Phân biệt chuẩn xác cơ chế cập nhật tham số: BGD dùng toàn bộ tập dữ liệu cho mỗi bước, còn SGD cập nhật ngay trên từng mẫu dữ liệu riêng lẻ.
> - Nêu bật được đánh đổi thực tế (trade-off) về tốc độ tính toán trên tập dữ liệu lớn và đặc tính hội tụ (SGD dao động quanh cực tiểu thay vì hội tụ tuyệt đối).
>
> **💡 Deeper notes**
> - Để giúp SGD thực sự hội tụ về điểm cực tiểu thay vì dao động mãi xung quanh nó, trong thực tế người ta thường áp dụng kỹ thuật giảm dần tốc độ học (learning rate decay / annealing) theo thời gian.

<br>

<a id="node-lit3wmx"></a>

## 1.2 The normal equations

<br>

<a id="node-pnl1rq5"></a>

### Matrix Derivatives for Normal Equations

> ▶ **Video 4/6** bắt đầu ở note này (note 5/12) · [↑ Video 3](#node-y3hhliw) · [Video 5 ↓](#node-szwyc05) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/qb8iqpvfolc.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/z8gzjcknoki.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/hmt4c85k3tn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/kn69tek789b.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wiy8xvh7o6o.png" width="80%"></kbd></p>

> [!NOTE]
> J(𝛉) = (1/2) Σi (hi - yi)² = Σi Ji(𝛉)
>
>
>
> Xét Σi (ui)² = ||𝐮||² = 𝐮ᵀ𝐮
>
>
>
> ⇒ Σi (hi - yi)² = ||𝐡 - 𝐲||² = (𝐡 - 𝐲)ᵀ(𝐡 - 𝐲)
>
>
>
> với 𝐲 = (y1, y2,....)ᵀ
>
>
>
> và 𝐡 = (h1, h2,....)ᵀ = (h(𝐱1), h(𝐱2),...)ᵀ
>
>
>
> = (𝛉ᵀ𝐱1, 𝛉ᵀ𝐱2,...)ᵀ = 𝐗𝛉
>
>
>
> Nên J(𝛉) = (1/2)(𝐗𝛉 - 𝐲)ᵀ(𝐗𝛉 - 𝐲)
>
>
>
> biến đổi tí xíu 
>
>
>
>  J(𝛉) = (1/2) 𝛉ᵀ𝐗ᵀ𝐗𝛉 - 𝐲ᵀ𝐗𝛉 + (1/2)(𝐲ᵀ𝐲)
>
>
>
> Xét dạng tổng quát của hàm bậc hai đa biến:
>
>
>
> f(𝐱) = (1/2)𝐱ᵀ𝐏𝐱 + 𝐪ᵀ𝐱 + r
>
>
>
> ∇f(𝐱):
>
>
>
> df = f(𝐱 + d𝐱) - f(𝐱)
>
>
>
> = \[(1/2)(𝐱 + d𝐱)ᵀ𝐏(𝐱 + d𝐱) + 𝐪ᵀ(𝐱 + d𝐱) + r\] - (1/2)𝐱ᵀ𝐏𝐱 - 𝐪ᵀ𝐱 - r
>
>
>
> = \[(1/2)(𝐱ᵀ𝐏 + d𝐱ᵀ𝐏)(𝐱 + d𝐱) + 𝐪ᵀ(𝐱 + d𝐱) + r\] - (1/2)𝐱ᵀ𝐏𝐱 - 𝐪ᵀ𝐱 - r
>
>
>
> = \[(1/2)(𝐱ᵀ𝐏𝐱 + (d𝐱ᵀ𝐏𝐱)ᵀ + 𝐱ᵀ𝐏d𝐱 + d𝐱ᵀ𝐏d𝐱) + 𝐪ᵀ𝐱 + 𝐪ᵀd𝐱 + r\] - (1/2)𝐱ᵀ𝐏𝐱 - 𝐪ᵀ𝐱 - r
>
>
>
> = (1/2)(𝐱ᵀ𝐏𝐱 + 𝐱ᵀ(𝐏ᵀ + 𝐏)d𝐱 + d𝐱ᵀ𝐏d𝐱) + 𝐪ᵀd𝐱 - (1/2)𝐱ᵀ𝐏𝐱 
>
>
>
> = (1/2)(𝐱ᵀ𝐏𝐱 + 𝐱ᵀ(𝐏ᵀ + 𝐏)d𝐱) + 𝐪ᵀd𝐱 - (1/2)𝐱ᵀ𝐏𝐱  (bỏ hạng tử bậc cao của d𝐱)
>
>
>
> = (1/2)(𝐱ᵀ𝐏𝐱) + (1/2)𝐱ᵀ(𝐏ᵀ + 𝐏)d𝐱 + 𝐪ᵀd𝐱 - (1/2)𝐱ᵀ𝐏𝐱
>
>
>
> = (1/2)𝐱ᵀ(𝐏ᵀ + 𝐏)d𝐱) + 𝐪ᵀd𝐱 
>
>
>
> = \[(1/2)(𝐏 + 𝐏ᵀ)𝐱 + 𝐪\]ᵀd𝐱 
>
>
>
> ⇒ ∇f(𝐱) = (1/2)(𝐏 + 𝐏ᵀ)𝐱 + 𝐪
>
>
>
> nếu 𝐏 đối xứng, ∇f(𝐱) = 𝐏𝐱 + 𝐪
>
>
>
> f(𝐱) = (1/2)𝐱ᵀ𝐏𝐱 + 𝐪ᵀ𝐱 + r
>
>
>
> Áp dụng  J(𝛉) = (1/2) 𝛉ᵀ𝐗ᵀ𝐗𝛉 + (-𝐗ᵀ𝐲)ᵀ𝛉 + (1/2)(𝐲ᵀ𝐲)
>
>
>
> ⇒ ∇J(𝛉) = 𝐗ᵀ𝐗𝛉 - 𝐗ᵀ𝐲
>
>
>
> ---
>
>
>
> Theo điều kiện cần tối ưu bậc nhất: 
>
>
>
> 𝐗ᵀ𝐗𝛉 - 𝐗ᵀ𝐲 = 0 ⇔ 𝐗ᵀ𝐗𝛉 = 𝐗ᵀ𝐲
>
>
>
> Giả định 𝐗ᵀ𝐗 invertible: nhân hai vế cho (𝐗ᵀ𝐗)⁻¹
>
>
>
> (𝐗ᵀ𝐗)⁻¹𝐗ᵀ𝐗𝛉 = (𝐗ᵀ𝐗)⁻¹𝐗ᵀ𝐲
>
>
>
> ⇔ 𝐈𝛉 = (𝐗ᵀ𝐗)⁻¹𝐗ᵀ𝐲
>
>
>
> ⇔ 𝛉 = (𝐗ᵀ𝐗)⁻¹𝐗ᵀ𝐲

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=kcJ_nArR8b4)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn không chỉ nắm vững cách chuyển biểu thức tổng sang dạng ma trận/vector mà còn tự chứng minh gradient của hàm bậc hai tổng quát bằng vi phân một cách rất chặt chẽ.
>
> **✓ Strengths**
> - Biểu diễn bài toán bình phương tối thiểu sang dạng ma trận rất rõ ràng và chuẩn xác.
> - Chứng minh công thức đạo hàm hàm bậc hai nhiều biến f(x) = (1/2)x^T P x + q^T x + r qua vi phân df rất chặt chẽ và tổng quát.
> - Nhận diện chính xác tính chất đối xứng của ma trận P (ở đây là X^T X) để suy ra đạo hàm rút gọn Px + q.
> - Ghi chú rõ giả định X^T X khả nghịch khi nhân ma trận nghịch đảo để tìm nghiệm theta.
>
> **💡 Deeper notes**
> - Điều kiện để X^T X khả nghịch trong thực tế đòi hỏi ma trận X phải có đủ hạng cột (full column rank), tức các đặc trưng (features) độc lập tuyến tính và số mẫu n >= d + 1.
> - Nếu X^T X không khả nghịch (do đa cộng tuyến hoặc n < d), ta vẫn có thể tìm nghiệm chuẩn tối thiểu thông qua giả nghịch đảo Moore-Penrose (pseudoinverse).

**🔗 See also:** [1.1 LMS Algorithm](#node-hysxlho)

<br>

<a id="node-szwyc05"></a>

#### Least-Squares Cost Function

> ▶ **Video 5/6** bắt đầu ở note này (note 6/12) · [↑ Video 4](#node-pnl1rq5) · [Video 6 ↓](#node-egifnud) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/qr9megh95tl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1d7uwmbgpxb.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0fprtwidezj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lvjx3t3vss.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vle234igq9h.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/jcy3qekoe3b.png" width="80%"></kbd></p>

> [!NOTE]
> (Ghi chú này là do AI chuyển từ lời mình nói trong bài giảng, khác với các ghi chú thông thường do mình viết)
>
>
>
> **Ý chính:** normal equation XᵀXθ = Xᵀy có thể dẫn ra bằng đại số tuyến tính (chiếu vuông góc), không cần lấy đạo hàm J(θ) rồi cho bằng 0.
>
> ---
>
> **1. Bài toán ban đầu: muốn giải hệ Xθ = y**
>
> Mong muốn: h\_θ(x⁽ⁱ⁾) = y⁽ⁱ⁾ với mọi nhà i, tức là θᵀx⁽ⁱ⁾ = y⁽ⁱ⁾ (i = 1..n).
>
> Vì θᵀx⁽ⁱ⁾ là số vô hướng nên θᵀx⁽ⁱ⁾ = (x⁽ⁱ⁾)ᵀθ. Xếp các hàng (x⁽ⁱ⁾)ᵀ thành ma trận X, ta được hệ Xθ = y.
>
> Hệ này có nghiệm ⇔ J(θ) = ½‖Xθ − y‖² = 0 ⇔ có một đường thẳng đi qua **mọi** điểm dữ liệu. Với dữ liệu giá nhà thì không thể → hệ vô nghiệm, nên mới chuyển sang bài toán minimize J(θ).
>
> ---
>
> **2. Góc nhìn cột: Xθ là tổ hợp tuyến tính các cột của X**
>
> Gọi các cột của X là c₁, c₂, … thì Xθ = θ₁c₁ + θ₂c₂ + …
>
> Giải Xθ = y ⇔ tìm bộ hệ số θ tổ hợp các cột của X ra đúng y ⇔ y ∈ C(X) (không gian cột = tập mọi tổ hợp tuyến tính các cột của X).
>
> Hệ vô nghiệm vì **y nằm ngoài C(X)**. Minh hoạ trong ℝ³: X có 2 cột, C(X) là một mặt phẳng qua gốc, còn y nằm ngoài mặt phẳng đó.
>
> Ví von: c₁ = bột, c₂ = đường. C(X) = mọi loại bánh chỉ làm từ bột và đường; θ là công thức (bao nhiêu bột, bao nhiêu đường). y là bánh socola, cần thêm socola nên không công thức bột–đường nào làm ra được.
>
> ---
>
> **3. Đổi bài toán: tìm p ∈ C(X) gần y nhất**
>
> Thay vì giải Xθ = y (vô nghiệm), giải Xθ = p với p là điểm trong C(X) gần y nhất (cái bánh bột–đường giống bánh socola nhất). p ∈ C(X) nên hệ này luôn có nghiệm.
>
> Trực giác hình học: p chính là **hình chiếu vuông góc** của y lên C(X).
>
> ---
>
> **4. Dẫn ra normal equation**
>
> Phần dư e = y − p vuông góc với C(X).
>
> Cặp không gian bù trực giao: C(X) ⊥ N(Xᵀ). Vì e ⊥ C(X) nên e ∈ N(Xᵀ), tức là Xᵀe = 0.
>
> ⇒ Xᵀ(y − p) = 0 ⇒ Xᵀy = Xᵀp. Thay p = Xθ:
>
> **XᵀXθ = Xᵀy** (normal equation)
>
> Nếu X có các cột độc lập tuyến tính (full column rank) thì XᵀX khả nghịch:
>
> **θ = (XᵀX)⁻¹Xᵀy** (nghiệm least squares)
>
> θ này là "công thức bột–đường" cho cái bánh giống y nhất. Trên hình dữ liệu, nó cho đường thẳng h\_θ(x) = θ₀ + θ₁x khớp dữ liệu tốt nhất, tức là minimize J(θ) = ½Σ(h\_θ(x⁽ⁱ⁾) − y⁽ⁱ⁾)².
>
> ---
>
> **Tóm tắt:** Xθ = y vô nghiệm vì y ∉ C(X) → chiếu y lên C(X) được p → e = y − p ∈ N(Xᵀ) → Xᵀ(y − Xθ) = 0 → XᵀXθ = Xᵀy.
>
> *(Trong video có chỗ lỡ nói "CA": ý là C(X).)*

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=joRr5-iQwSc)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích trực quan và chặt chẽ bản chất hình học của phương trình chuẩn (Normal Equation) thông qua phép chiếu trực giao lên không gian cột C(X).
>
> **✓ Strengths**
> - Trình bày mạch lạc, logic từ việc giải thích tại sao hệ Xθ = y vô nghiệm đến việc chuyển bài toán sang tìm hình chiếu vuông góc p trên không gian cột C(X).
> - Kết nối chính xác quan hệ đối ngẫu trực giao C(X) ⊥ N(Xᵀ) để dẫn ra phương trình sai số Xᵀe = 0 và thu được Normal Equation mà không cần giải tích vi phân.
> - Nêu rõ điều kiện cần để tồn tại nghiệm duy nhất dạng nghịch đảo (X có các cột độc lập tuyến tính / full column rank).
>
> **💡 Deeper notes**
> - Trong trường hợp ma trận X không đạt full column rank (ví dụ số lượng đặc trưng lớn hơn số mẫu dữ liệu hoặc các đặc trưng phụ thuộc tuyến tính), XᵀX không khả nghịch; khi đó ta thường sử dụng giả nghịch đảo Moore-Penrose (pseudoinverse) hoặc thêm thành phần chính quy hóa (regularization / Ridge regression) để giải.

<br>

<a id="node-zprj43m"></a>

## 1.3 Probabilistic interpretation

<br>

<a id="node-egifnud"></a>

### Section 1.3 Probabilistic Interpretation

> ▶ **Video 6/6** bắt đầu ở note này (note 8/12) · [↑ Video 5](#node-szwyc05) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/3v58uq600bq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/m3vchdo9jq.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này sẽ cung cấp góc nhìn xác suất đối với bài toán least square, giúp giải thích vì sao lại chọn hàm cost là tổng bình phương sai số như phần trước đã biết.
>
>
>
> ---
>
>
>
> Statistical inference: Bài toán point estimation
>
>
>
> Giả sử có bộ giá trị quan sát được: x1,x2,... = 1,2,3,4,5,6,7,3,4,5
>
>
>
> Ta ko biết nó sinh ra từ population distribution gì (ví dụ Gaussian(μ=?, σ²=?)
>
>
>
> Bước 1: Gỉa định phân phối của nó là Gaussian n(μ, σ²):
>
>
>
> 1,2,3,4,5,6,....,7,3,4,5 là giá trị quan sát của X1,X2,...độc lập \~ n(μ, σ²), 
>
>
>
> Bước 2: Đi ước lượng của tham số μ, σ², mà cách điển hình là Maximum Likelihood Estimator. 
>
>
>
> Mức độ hợp lí. Ước lượng hợp kí cực đại.
>
>
>
> Định nghĩa hàm hợp lí (likelihood): joint probability tính tại observed value 
>
>
>
> Joint pmf của X1,X2,...Xn: f(𝐱|μ, σ²)|𝐱=(1,2,3,4,5,6,....,7,3,4,5)
>
>
>
> Likelihood của μ, σ²: L(μ, σ²|𝐱) = f(𝐱|μ, σ²)|𝐱=(1,2,3,4,5,6,....,7,3,4,5)
>
>
>
> L(μ, σ²|𝐱)|μ=3, σ²=2 = 5
>
>
>
> L(μ, σ²|𝐱)|μ=3.1, σ²=2.1 = 5.5
>
>
>
> L(μ, σ²|𝐱)|μ=μ̂ \_ML, σ²=σ̂ ²\_ML = 100
>
>
>
> maximize\_μ, σ² L(μ, σ²|𝐱)
>
>
>
> bài toán tương đương: 
>
>
>
> maximize\_μ, σ² log L(μ, σ²|𝐱)
>
>
>
> μ̂ \_ML, σ̂ ²\_ML
>
>
>
>
>
>
>
>
>
> ---
>
>
>
> Quay lại đây. ta có bộ dữ liệu: 
>
>
>
> (𝐱1, y1), (𝐱2, y2),....(𝐱n, yn).
>
>
>
> Bước 1, giả định mô hình: (cũng chính là đặt ra một mô hình (model), là tập các giả định)
>
>
>
> 𝐱1,𝐱2,....là các vector có giá trị đã biết
>
>
>
> y1,y2,....yn là observed values của các random variables Y1, Y2,.....Yn
>
>
>
> Y1 = 𝛉ᵀ𝐱1 + ε1, ε1 \~ 𝒩(0, σ²)
>
>
>
> Y2 = 𝛉ᵀ𝐱2 + ε2, ε2 \~ 𝒩(0, σ²)
>
>
>
> Yi = 𝛉ᵀ𝐱i + εi, εi \~ 𝒩(0, σ²)
>
>
>
> ε1,ε2,....độc lập (independent) cùng phân phối (identically distributed): iid
>
>
>
> ---
>
>
>
> Thì giả định trên cũng tương đương:
>
>
>
> (Do Z \~ 𝒩(0, σ²) ⇒ Y = c + Z \~ 𝒩(c, σ²))
>
>
>
> Yi = 𝛉ᵀ𝐱i + εi, εi \~ 𝒩(0, σ²)
>
>
>
> ⇒ Yi \~ 𝒩(𝛉ᵀ𝐱i , σ²)
>
>
>
> Y1, Y2,...không cùng phân phối (không identically distributed)
>
>
>
> Y1|𝐱1, Y2|𝐱2,... độc lập
>
>
>
> ---
>
>
>
> Hàm pdf của X \~ 𝒩(μ, σ²):
>
>
>
> f(x) = 𝒩(x|μ, σ²) = 1/√(2πσ²) exp{-(x - μ)²/2σ²}
>
>
>
> ⇒ 𝒩(ε|0, σ²) = 1/√(2πσ²) exp{-ε²/2σ²}
>
>
>
> ⇒ 𝒩(yi|𝛉ᵀ𝐱i, σ²) = 1/√(2πσ²) exp{-(yi - 𝛉ᵀ𝐱i)²/2σ²}

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=gmMGJ9dlX0A)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, không chỉ tóm tắt đúng nội dung mà còn liên hệ tốt với bài toán point estimation và làm rõ bản chất biến ngẫu nhiên Y|x so với phần dư ε.
>
> **✓ Strengths**
> - Liên hệ chính xác mô hình hồi quy tuyến tính với bài toán ước lượng điểm (point estimation / MLE) trong thống kê.
> - Phân biệt rõ ràng giữa giá trị quan sát (y_i) và biến ngẫu nhiên (Y_i), cùng giả định các x_i đã biết.
> - Hiểu đúng việc các Y_i độc lập nhưng không cùng phân phối do kỳ vọng θᵀx_i thay đổi theo từng x_i.
> - Suy diễn chính xác dạng hàm mật độ xác suất (PDF) của y_i từ tính chất dịch chuyển của phân phối chuẩn.
>
> **💡 Deeper notes**
> - Trong tài liệu gốc có nhấn mạnh ký hiệu p(y|x; θ) dùng dấu chấm phẩy ';' thay vì gạch đứng '|' đối với θ để nhấn mạnh θ là tham số cố định cần ước lượng (parameter), không phải là biến ngẫu nhiên để lấy điều kiện (conditioning) theo quan điểm Frequentist.

**🔗 See also:** [Normal models — formulation of conditional normal model *(Statistical Inference - Casella)*](../statistical_inference_casella/113_simple_linear_regression.md#node-lur3wot)

<br>

<a id="node-7979yen"></a>

#### Maximum Likelihood Estimation

<p align="center"><kbd><img src="assets/1uk8lb4e8vj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xqqt2larymd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ti3gn9tpxn8.png" width="80%"></kbd></p>

> [!NOTE]
> Yi \~ 𝒩(𝛉ᵀ𝐱i, σ²), và Yi|𝐱i độc lập, i=1,2...
>
>
>
> joint pdf của Y1,...Yn:
>
>
>
> (Áp dụng X,Y joint pdf f(x,y) X, Y độc lập: f(x,y) = f(x)f(y))
>
>
>
> p(y1,y2,....|𝐗;𝛉) = p(y1|𝐱1; 𝛉)p(y2|𝐱2; 𝛉).....p(yn|𝐱n; 𝛉)
>
>
>
> = Πi p(yi|𝐱i; 𝛉)
>
>
>
> Lắp dữ liệu vào: p(𝐲|𝐗;𝛉)|𝐲,𝐗=𝒟
>
>
>
> = Πi p(yi|𝐱i; 𝛉)|𝐲,𝐗=𝒟
>
>
>
> = Πi p(yi|𝐱i; 𝛉)
>
>
>
> Thay pdf của normal:
>
>
>
> p(yi|𝐱i; 𝛉) = 𝒩(yi|𝛉ᵀ𝐱i, σ²) = 1/√(2πσ²) exp{-(yi-𝛉ᵀ𝐱i)²/2σ²}
>
>
>
> .. = Πi 1/√(2πσ²) exp{-(yi-𝛉ᵀ𝐱i)²/2σ²}
>
>
>
> ---
>
>
>
> Log likelihood:
>
>
>
> l(𝛉) = log {Πi 1/√(2πσ²) exp{-(yi-𝛉ᵀ𝐱i)²/2σ²}}
>
>
>
> = log { Πi 1/√(2πσ²) Πi exp{-(yi-𝛉ᵀ𝐱i)²/2σ²}}
>
>
>
> log(AB) = log A + log B
>
>
>
> = log {Πi 1/√(2πσ²)} + log Πi exp{-(yi-𝛉ᵀ𝐱i)²/2σ²}
>
>
>
> = const + Σi log exp{-(yi-𝛉ᵀ𝐱i)²/2σ²}
>
>
>
> = const - Σi (yi-𝛉ᵀ𝐱i)²/2σ²
>
>
>
> = const + (1/σ²)(-1/2) Σi (yi-𝛉ᵀ𝐱i)²
>
>
>
> maximize\_𝛉 log likelihood l(𝛉)
>
>
>
> tương đương:
>
>
>
> maximize\_𝛉 (-1/2) Σi(yi-𝛉ᵀ𝐱i)²
>
>
>
> tương đương:
>
>
>
> minimize\_𝛉 (1/2) Σi (yi-𝛉ᵀ𝐱i)² = J(𝛉) Sum of Square error

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, trình bày chi tiết và chính xác từng bước biến đổi từ hàm hợp xác suất (joint pdf) sang log-likelihood và rút ra hàm mất mát Least Squares.
>
> **✓ Strengths**
> - Hiểu rõ và diễn giải rành mạch tính chất độc lập có điều kiện để tách tích các xác suất.
> - Khai triển log-likelihood từng bước rất rõ ràng bằng các quy tắc logarit cơ bản.
> - Kết luận chuẩn xác về mối liên hệ tương đương giữa cực đại hóa log-likelihood và cực tiểu hóa hàm sai số bình phương J(θ).
>
> **💡 Deeper notes**
> - Khi triệt tiêu hằng số và hệ số 1/σ² để chuyển từ cực đại hóa sang cực tiểu hóa, cần lưu ý điều kiện ngầm định là σ > 0 và σ không phụ thuộc vào θ (xem như hằng số đối với bài toán tối ưu theo θ).
> - Phép biến đổi từ tối ưu hóa Likelihood sang Log-Likelihood dựa trên tính chất hàm logarit là hàm đồng biến nghiêm ngặt (strictly increasing function).

<br>

<a id="node-t9nzqos"></a>

## 1.4 Locally weighted linear regression (optional

<br>

<a id="node-v409r5n"></a>

### Locally Weighted Linear Regression

<p align="center"><kbd><img src="assets/7xyvebi2aq7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9ugds3zqq1k.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là giới thiệu khái niệm underfit / overfit.
>
>
>
> Bằng cách thêm vào feature, có thể sẽ giúp fit tốt hơn nhưng nhiều quá thì cũng có thể gây overfit.

<br>

<a id="node-lbmre3k"></a>

#### Locally Weighted Linear Regression

<p align="center"><kbd><img src="assets/fcrojgowxh.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/v8820lb2dzs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zlntg0i4rp.png" width="80%"></kbd></p>

> [!NOTE]
> Ý tưởng của mô hình này là đại khái là thêm vào trọng số cho sai số error_i: w_i, biến hàm loss thành Σi wi ei² (ei = yi - 𝛉ᵀ𝐱i).
>
>
>
> Và trọng số wi có thể lấy ví dụ như: wi = exp(-(xi-x)²/2τ²), hay với 𝐱i là vector: wi = exp\[-(𝐱i-𝐱)ᵀ𝚺(𝐱i-𝐱)/2τ²\] với 𝚺 và τ chọn theo cách nào đó.
>
>
>
> Nói chung cái này giống như khái niệm Gaussian basis function trong Bishop, nhịệm vụ của nó chỉ là: tùy theo 𝐱i gần hay xa 𝐱 (query point) mà ta có trọng số lớn hay nhỏ, từ đó kiểu như ưu tiên giảm sai số dự đoán khi 𝐱i gần 𝐱 và bớt ưu tiên (hoặc có thể phớt lờ) sai số của khi dự đoán các 𝐱i ở xa 𝐱. Tham số τ chỉ là chi phối phạm vi gần hay xa của khoảng lân cận 𝐱 mà ta muốn ưu tiên (nên gọi là bandwidth parameter)
>
>
>
> Và ông nói đây là ví dụ đầu tiên của non-parametric model, mà hiểu nôm na gần đúng là dạng mô hình phải lưu giữ training set (khác với parametric, khi training xong có thể vứt training set đi)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác các ý chính: từ hàm mục tiêu có trọng số, trực giác về vai trò của khoảng cách và bandwidth $\tau$, cho đến bản chất của thuật toán phi tham số (non-parametric).
>
> **✓ Strengths**
> - Diễn giải trực quan và chính xác cơ chế hoạt động của hàm trọng số cục bộ theo khoảng cách tới query point x.
> - Mở rộng tốt sang trường hợp vector nhiều chiều với dạng toàn phương.
> - Nắm đúng định nghĩa và trực giác cốt lõi về sự khác biệt giữa thuật toán parametric và non-parametric trong việc lưu trữ dữ liệu huấn luyện.
>
> **💡 Deeper notes**
> - Một hệ quả kỹ thuật quan trọng của LWR là tại mỗi điểm truy vấn x mới cần dự đoán, ta đều phải giải lại bài toán tối ưu (fit lại một bộ tham số theta riêng cho x đó), dẫn đến chi phí tính toán khi inference (dự đoán) là rất lớn.

<br>


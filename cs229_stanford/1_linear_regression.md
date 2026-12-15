# 1 Linear Regression

📊 **Progress:** `5` Notes | `28` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**9 note · 5 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [1 Linear Regression](#node-lgqrv79) | [▶ Video 1](https://www.youtube.com/watch?v=9bqQuZJyQdk)<br><sub>Tại sao cực tiểu tổng bình phương sai số tương đương MLE?</sub> |
| 2 | [1.1 LMS Algorithm](#node-hysxlho) | [▶ Video 2](https://www.youtube.com/watch?v=sqzGZXxg4dU)<br><sub>Làm sao suy ra quy tắc cập nhật LMS từ gradient descent? (phần 2)</sub> |
| 3 | [Batch Gradient Descent Fitting](#node-y3hhliw) | [▶ Video 3](https://youtu.be/7CkjGmaO5UA)<br><sub>Vì sao Stochastic Gradient Descent nhanh hơn Batch Gradient Descent?</sub> |
| 4 | [1.2 The normal equations](#node-lit3wmx) |  |
| 5 | [Matrix Derivatives for Normal Equations](#node-pnl1rq5) | [▶ Video 4](https://www.youtube.com/watch?v=kcJ_nArR8b4)<br><sub>Làm sao dùng vi phân ma trận để tìm nghiệm normal equation?</sub> |
| 6 | [Least-Squares Cost Function](#node-szwyc05) | [▶ Video 5](https://www.youtube.com/watch?v=joRr5-iQwSc)<br><sub>Tại sao chiếu y lên không gian cột suy ra normal equation?</sub> |
| 7 | [1.3 Probabilistic interpretation](#node-zprj43m) |  |
| 8 | [Section 1.3 Probabilistic Interpretation](#node-egifnud) |  |
| 9 | [Maximum Likelihood Estimation](#node-7979yen) |  |

---

<a id="node-lgqrv79"></a>

> ▶ **Video 1/5** bắt đầu ở note này (note 1/9) · [Video 2 ↓](#node-hysxlho) · [🗺️ Bản đồ](#ban-do)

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

> ▶ **Video 2/5** bắt đầu ở note này (note 2/9) · [↑ Video 1](#node-lgqrv79) · [Video 3 ↓](#node-y3hhliw) · [🗺️ Bản đồ](#ban-do)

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

> ▶ **Video 3/5** bắt đầu ở note này (note 3/9) · [↑ Video 2](#node-hysxlho) · [Video 4 ↓](#node-pnl1rq5) · [🗺️ Bản đồ](#ban-do)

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

> ▶ **Video 4/5** bắt đầu ở note này (note 5/9) · [↑ Video 3](#node-y3hhliw) · [Video 5 ↓](#node-szwyc05) · [🗺️ Bản đồ](#ban-do)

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

> ▶ **Video 5/5** bắt đầu ở note này (note 6/9) · [↑ Video 4](#node-pnl1rq5) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/qr9megh95tl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1d7uwmbgpxb.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0fprtwidezj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lvjx3t3vss.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vle234igq9h.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/jcy3qekoe3b.png" width="80%"></kbd></p>

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=joRr5-iQwSc)

<br>

<a id="node-zprj43m"></a>

## 1.3 Probabilistic interpretation

<br>

<a id="node-egifnud"></a>

### Section 1.3 Probabilistic Interpretation

<p align="center"><kbd><img src="assets/3v58uq600bq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/m3vchdo9jq.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này sẽ cung cấp góc nhìn xác suất đối với bài toán least square, giúp giải thích vì sao lại chọn hàm cost là tổng bình phương sai số như phần trước đã biết.
>
>
>
> (𝐱1, y1), (𝐱2, y2),....(𝐱n, yn).
>
>
>
> Statistical inference:
>
>
>
> 1,2,3,4,5,6,7,3,4,5 population distribution Gaussian(μ=5, σ²=2)
>
>
>
> Gỉa định: Assume: Gaussian n(μ, σ²)
>
>
>
> Maximum Likelihood Estimator của μML=4, σ²ML = 3

<br>

<a id="node-7979yen"></a>

#### Maximum Likelihood Estimation

<p align="center"><kbd><img src="assets/1uk8lb4e8vj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xqqt2larymd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ti3gn9tpxn8.png" width="80%"></kbd></p>

<br>


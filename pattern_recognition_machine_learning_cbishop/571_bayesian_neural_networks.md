# 5.7.1 Bayesian Neural Networks

📊 **Progress:** `5` Notes | `12` Screenshots | `5` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note · 3 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [Section 5.7 Bayesian Neural Networks](#node-4sr4fq1) | [▶ Video 1](https://www.youtube.com/watch?v=Qg07gd_PD54)<br><sub>Ôn lại trước 5.7: Maximum Likelihood, MAP và Bayes đầy đủ cho neural net (phần 1)</sub> |
| 2 | [Bayesian Treatment of Neural Networks](#node-ltn2u8d) | [▶ Video 2](https://www.youtube.com/watch?v=mHawPnU2Jlo)<br><sub>Tại sao phân phối hậu nghiệm neural net cần xấp xỉ Laplace?</sub> |
| 3 | [5.7 Bayesian Neural Networks](#node-ek7fo10) |  |
| 4 | [Gaussian Approximation to Posterior](#node-q7v0xpl) |  |
| 5 | [Linear-Gaussian Approximation via Taylor Expansion](#node-ivyl9h8) | [▶ Video 3](https://www.youtube.com/watch?v=0VPYiAh9Nic)<br><sub>Vì sao tuyến tính hoá mạng quanh w_MAP, và phân phối dự đoán 𝒩(y, β⁻¹ + gᵀA⁻¹g) từ đâu ra?</sub> |

---

<a id="node-a87cndq"></a>

<br>

<a id="node-4sr4fq1"></a>

## Section 5.7 Bayesian Neural Networks

> ▶ **Video 1/3** bắt đầu ở note này (note 1/5) · [Video 2 ↓](#node-ltn2u8d) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/1yv4dul188z.png" width="80%"></kbd></p>

> [!NOTE]
> (Note này mình nhờ AI chép lại từ lời mình giảng trong video và mấy dòng ghi nhanh trên màn hình, rồi sửa luôn mấy chỗ ghi sai. Mấy chỗ sửa nằm ở mục Đính chính cuối note.)
>
> Video này chủ yếu là ôn lại mấy chương trước, để có bối cảnh mà vào 5.7. Đoạn mở đầu của 5.7 nói: tới giờ mình chỉ dùng maximum likelihood để tìm weight và bias của neural net; nếu có regularization thì có thể hiểu nó như MAP, với regularizer là log của prior; còn cách làm Bayesian thật sự thì phải marginalize theo phân phối của tham số rồi mới dự đoán. Muốn hiểu câu đó thì phải ôn lại từ đầu.
>
>
>
> **1. Mô hình: những giả định mình đặt ra**
>
> Dữ liệu: (𝐱1, t1), (𝐱2, t2), ..., (𝐱N, tN)
>
> 𝐱1, ..., 𝐱N là những vector biết trước. t1, ..., tN là giá trị quan sát được của các biến ngẫu nhiên T1, ..., TN độc lập.
>
> Ti \~ 𝒩(μ(𝐱i, 𝐰), 1/β). Ở đây β là precision, phương sai là 1/β.
>
> Hồi quy tuyến tính: μ(𝐱i, 𝐰) = 𝐰ᵀφ(𝐱i). Tuyến tính theo 𝐰, nhưng phi tuyến theo 𝐱 nhờ hàm basis φ cố định.
>
> Neural net regression: μ(𝐱i, 𝐰) = y(𝐱i, 𝐰). Chỉ đổi một chỗ: hàm basis không cố định nữa mà được neural net học từ dữ liệu. 𝐰 của hồi quy tuyến tính giống như weight của layer cuối, còn weight của các layer trước là phần tính ra basis.
>
> Thật ra mình không biết μ là hàm gì. Nên có hai bước: chọn dạng của μ (tuyến tính hay neural net), rồi tìm giá trị cụ thể của tham số. Chọn dạng cũng là giả định, có thể sai: chọn đơn giản quá thì underfit, phức tạp quá thì overfit. Cách người ta hay làm là cứ chọn hàm phức tạp (neural net) rồi khống chế độ phức tạp bằng regularization. Ví von: bắt thằng lớp 12 giải bài lớp 6 bằng cách của lớp 6 thì dễ hơn là bắt thằng lớp 1 giải bài lớp 6.
>
>
>
> **2. Trường phái tần suất: Maximum Likelihood**
>
> Joint pdf của T1, ..., TN:
>
> p(t1, ..., tN | 𝐱1, ..., 𝐱N, 𝐰, β) = p(t1 | 𝐱1, 𝐰, β) p(t2 | 𝐱2, 𝐰, β) ... = Πi p(ti | 𝐱i, 𝐰, β) (vì T1, ..., TN độc lập)
>
> Lúc định nghĩa hàm thì t, 𝐱 chỉ là biến tạm. Lắp dữ liệu quan sát được vào thì nó chỉ còn là hàm của 𝐰 và β. Đó là hàm likelihood L(𝐰, β).
>
> L lớn nghĩa là cặp (𝐰, β) đó hợp lý hơn với dữ liệu. Ví dụ L(𝐰1, β1) = 10, L(𝐰2, β2) = 1 thì 𝐰1, β1 hợp lý hơn. 𝐰ML, βML là cặp làm L lớn nhất.
>
> maximize L(𝐰, β) ⇔ maximize ln L(𝐰, β) ⇔ minimize −ln L(𝐰, β)
>
> −ln L = −Σi ln \[ c·exp(−(β/2)(ti − μ(𝐱i, 𝐰))²) \] = −N ln c + (β/2) Σi (ti − μ(𝐱i, 𝐰))², với c = √(β/2π)
>
> Nên tìm 𝐰ML là minimize (1/2) Σi (ti − μ(𝐱i, 𝐰))², tức sum of squares.
>
> Regularization là thêm hàm phạt vào, nó không tự sinh ra từ ML:
>
> Hồi quy tuyến tính: minimize (1/2) Σi (ti − 𝐰ᵀφ(𝐱i))² + (λ/2)‖𝐰‖²
>
> Neural net: minimize (1/2) Σi (ti − y(𝐱i, 𝐰))² + (λ/2)‖𝐰‖²
>
> Thường chỉ phạt weight, không phạt bias. Có hàm phạt thì 𝐰 phải giữ nhỏ, nhờ vậy bớt overfit.
>
>
>
> **3. Từ ước lượng tới dự đoán**
>
> Lắp 𝐰ML, βML vào: T | 𝐱new \~ 𝒩(μ(𝐱new, 𝐰ML), 1/βML)
>
> Tới đây mới xong bước suy luận (inference). Cái mình có chỉ là một phân phối của T, giống cái bản đồ cho biết chỗ nào mật độ cao, chỗ nào thấp. Muốn ra một con số dự đoán (ước lượng điểm) thì dùng decision theory (phần 1.5): nếu đo sai số bằng squared loss thì dự đoán tối ưu là mean có điều kiện.
>
> y(𝐱new) = μ(𝐱new, 𝐰ML), với hồi quy tuyến tính là 𝐰MLᵀφ(𝐱new)
>
> Dùng hàm loss khác (ví dụ trị tuyệt đối) thì dự đoán tối ưu không còn là mean nữa.
>
>
>
> **4. Trường phái Bayes**
>
> Coi 𝐰 là vector ngẫu nhiên, nên mới nói tới phân phối của nó.
>
> Prior (niềm tin ban đầu, prior belief): p(𝐰) = 𝒩(𝐰 | 𝟎, (1/α)𝐈). Ma trận hiệp phương sai là đường chéo nên các wj độc lập, mỗi wj \~ 𝒩(0, 1/α).
>
> Định lý Bayes: P(A|B) = P(B|A)P(A)/P(B). Với pdf: f(x|y) = f(y|x)f(x)/f(y).
>
> Posterior: p(𝐰 | 𝐭) = p(𝐭 | 𝐰)p(𝐰)/p(𝐭) ∝ p(𝐭 | 𝐰)p(𝐰)
>
> (Đúng ra mọi thứ đều condition theo 𝐗, và còn β, nhưng bỏ đi cho gọn giống Bishop. p(𝐭) không phụ thuộc 𝐰 nên thay dấu bằng thành dấu tỉ lệ.) p(𝐭 | 𝐰), nhìn như hàm của 𝐰, chính là likelihood.
>
> Với hồi quy tuyến tính, posterior cũng là Gaussian 𝒩(𝐰 | 𝐦N, 𝐒N) (phần 3.3).
>
> Có posterior rồi thì dùng sao? Có hai cách:
>
> (a) MAP: lấy 𝐰 có mật độ hậu nghiệm cao nhất, gọi là 𝐰MAP, rồi lắp vào: y(𝐱new) = 𝐰MAPᵀφ(𝐱new), hoặc y(𝐱new, 𝐰MAP) với neural net. Cách này vẫn là ước lượng điểm, kiểu Bayes "nửa mùa": có cả phân phối hậu nghiệm mà rốt cuộc chỉ lấy một điểm.
>
> (b) Bayes đầy đủ: lấy trung bình theo posterior (marginalize):
>
> p(t | 𝐱new, 𝒟) = ∫ p(t | 𝐱new, 𝐰) p(𝐰 | 𝒟) d𝐰
>
> Tích phân theo 𝐰 rồi thì kết quả không còn phụ thuộc 𝐰 nữa. Đây là predictive distribution, đã tính tới mọi giá trị khả dĩ của 𝐰 chứ không đoán một giá trị rồi lắp vào. Bayesian neural net cũng theo ý tưởng này.
>
>
>
> **5. Vì sao MAP giống ML có regularization**
>
> maximize\_𝐰 p(𝐭 | 𝐰)p(𝐰) ⇔ maximize\_𝐰 ln p(𝐭 | 𝐰) + ln p(𝐰) ⇔ minimize\_𝐰 −ln p(𝐭 | 𝐰) − ln p(𝐰)
>
> −ln p(𝐭 | 𝐰) = c1 + (β/2) Σi (ti − μ(𝐱i, 𝐰))²
>
> −ln p(𝐰) = −ln \[ c·exp(−(α/2)𝐰ᵀ𝐰) \] = c2 + (α/2)‖𝐰‖²
>
> Bỏ hằng số rồi chia cho β:
>
> minimize (1/2) Σi (ti − μ(𝐱i, 𝐰))² + (λ/2)‖𝐰‖², với λ = α/β
>
> Vậy regularizer chính là −log của prior (bỏ hằng số). Đó là ý "regularizer có thể xem như log của prior" trong đoạn mở đầu 5.7.
>
>
>
> **Đính chính (so với video)**
>
> i) Dòng cuối mình ghi trên màn hình, "c1 + (c2/2)(SSE) + ln\[c exp\[𝐰ᵀ𝐰\]\]", sai dấu và thiếu hệ số. Đúng là −ln p(𝐰) = c2 + (α/2)𝐰ᵀ𝐰, và λ = α/β như mục 5. Lúc nói mình nói đúng ý (dấu trừ đưa ra thành dấu cộng), chỉ ghi sai.
>
>
>
> ii)Trong video mình nói likelihood Gaussian với prior Gaussian thì posterior cũng Gaussian. Câu này chỉ đúng với hồi quy tuyến tính. Với neural net, y(𝐱, 𝐰) phi tuyến theo 𝐰 nên posterior không còn Gaussian, và tích phân ở mục 4(b) không tính chính xác được. Phần sau của 5.7 sẽ dùng xấp xỉ Laplace cho chuyện này.
>
>
>
> iii)Đầu video có lúc mình gọi β là phương sai. β là precision, phương sai là 1/β (trong video mình cũng đã đính chính).

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=Qg07gd_PD54)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích cặn kẽ và chính xác từng ý trong đoạn mở đầu của mục 5.7 từ nền tảng xác suất, mối liên hệ giữa ML, MAP và Regularization, đến bản chất của suy diễn Bayesian đầy đủ.
>
> **✓ Strengths**
> - Diễn giải toán học rất chặt chẽ từ hàm likelihood phân phối chuẩn đến tổng bình phương sai số (sum-of-squares) và chỉ ra chính xác hệ số điều hòa λ = α/β.
> - Phân biệt rành mạch giữa point estimation (ML, MAP) và suy diễn Bayes chuẩn tắc (marginalization để tìm phân phối dự đoán).
> - Phần đính chính cho thấy tư duy phản biện tốt khi tự nhận diện được tính phi tuyến của neural network làm mất tính liên hợp (conjugacy), khiến posterior không còn là Gaussian.
>
> **💡 Deeper notes**
> - Sách gốc nói 'regularizer can be viewed as the logarithm of a prior' dựa trên góc nhìn bài toán cực đại hóa log-posterior (maximize ln p(D|w) + ln p(w)). Khi chuyển sang bài toán tối thiểu hóa hàm mất mát (loss minimization), hàm phạt tương ứng với -ln p(w), điều này đã được ghi chú xử lý chuẩn xác.

<br>

<a id="node-ltn2u8d"></a>

### Bayesian Treatment of Neural Networks

> ▶ **Video 2/3** bắt đầu ở note này (note 2/5) · [↑ Video 1](#node-4sr4fq1) · [Video 3 ↓](#node-ivyl9h8) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/wh95lr428x.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/68q60xq5zde.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/58lfz5dp8wp.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là trong chương 3 - linear regression model, với giả định Gaussian (Ti|𝐱i độc lập và có phân phối 𝒩(𝐰ᵀφ(𝐱i), 1/β)) thì khi tiếp cận theo Bayesian, với prior distribution của 𝐰 là 𝒩(𝟎, (1/α)𝐈) thì posterior distribution của 𝐰 hóa ra cũng là Gaussian: 𝒩(𝐦, 𝐒).
>
>
>
> Khi đó, ta có thể dùng point estimate 𝐰MAP = 𝐦. Hoặc marginalizing p(t|𝐱,𝐰) theo p(𝐰|𝒟) để có predictive distribution không phụ thuộc 𝐰 nữa. Và cái chính đó là, việc tính tích phân này là khả thi, cũng như nhờ posteriori là Gaussian nên ta có thể có mean của nó = 𝐰MAP
>
>
>
> Tuy nhiên, chuyển qua neural net regression, khi ta không còn biểu diễn conditional mean E\[T|𝐱\] bởi linear function của 𝐰 nữa, mà lúc này là hàm phi tuyến biểu diễn bởi neural network, thì cho dù vẫn là chọn prior distribution của 𝐰 là 𝒩(𝟎, (1/α) 𝐈) nhưng có thể hình dung rằng khi xây dựng posterior: p(𝐰|𝒟) ∝ p(𝐭|𝐰)p(𝐰) thì bên phải sẽ có dạng exp(hàm phi tuyến phức tạp của 𝐰) chứ không còn là exp(hàm bậc hai của 𝐰), do đó, posterior distribution không còn là Gaussian nữa.
>
>
>
> Ngoài ra, càng không thể tích phân để có predictive distribution không phụ thuộc 𝐰.
>
>
>
> Ta đã gặp tình trạng tương tự khi xét logistic regression theo Bayesian, và ở đó được học một cách giải quyết là dùng Laplace approximation. Kĩ thuật này đại khái là ta sẽ xấp xỉ hàm p(𝐰|𝒟) bởi một phân phối Gaussian, có đỉnh tại 𝐰MAP. Và từ đó, dùng cái Gaussian xấp xỉ này để marginalizing.
>
>
>
> Vậy thì ở đây, ta cũng sẽ làm như vậy, có thêm một giả định về covariance của Gaussian nữa (sẽ hiểu rõ hơn sau), giúp có thể xấp xỉ tuyến tính hàm neural net, và từ đó, ta lại có thể có một mô hình tương tự như linear regression, để rồi dùng các kết qủa của chương 3.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=mHawPnU2Jlo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm bắt chính xác và trực quan bản chất chuyển tiếp từ Bayesian Linear Regression sang Bayesian Neural Networks cũng như lý do áp dụng Laplace approximation.
>
> **✓ Strengths**
> - Hiểu rõ tại sao sự phi tuyến của hàm mạng theo tham số w dẫn đến posterior không còn là Gaussian (số mũ không còn là hàm bậc hai theo w).
> - Nắm chắc vai trò của phép xấp xỉ Laplace và mục đích của giả định hiệp phương sai nhỏ (để xấp xỉ tuyến tính hàm mạng quanh mode, tận dụng lại kết quả của linear regression).
>
> **💡 Deeper notes**
> - Khác với Bayesian Logistic Regression (hàm log-posterior thường là hàm lõm strictly concave, chỉ có một cực đại duy nhất), đối với Neural Network hàm lỗi có nhiều cực tiểu cục bộ nên log-posterior là non-convex; do đó xấp xỉ Laplace ở đây chỉ tập trung vào một mode (cực đại cục bộ) cụ thể chứ không bao quát toàn bộ posterior.

**🔗 See also:** [Multivariate Gaussian — derivation from standard normal vector](./124_the_gaussian_distribution.md#node-40ke7sj)

<br>

<a id="node-ek7fo10"></a>

#### 5.7 Bayesian Neural Networks

<p align="center"><kbd><img src="assets/67xpus7p52h.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì như đã nói, việc (tìm một Gaussian) xấp xỉ posterior bao gồm bước đầu tiên là tìm một đỉnh của posterior distribution để mà dùng làm tâm của Gaussian. Như vậy, ta sẽ giải bài toán maximize\_𝐰 p(𝐰|𝒟), và (như đã biết, đây chính là đi minimize hàm sse với L2 regularization)
>
>
>
> maximize\_𝐰 p(𝐰|𝒟)
>
>
>
> ≡ maximize\_𝐰 p(𝒟|𝐰)p(𝐰)
>
>
>
> ≡ maximize\_𝐰 log p(𝒟|𝐰)p(𝐰)
>
>
>
> ≡ maximize\_𝐰 log p(𝒟|𝐰) + log p(𝐰)
>
>
>
> ≡ maximize\_𝐰 log L(𝐰|𝒟) + log \[c1 exp\[-(α/2)𝐰ᵀ𝐰\]\]
>
>
>
> ≡ maximize\_𝐰 Σi log c2 exp\[(-β/2)(ti - y(𝐰, 𝐱i))²\] + log exp\[-(α/2)𝐰ᵀ𝐰\] + const
>
>
>
> ≡ maximize\_𝐰 Σi log c2 + Σi log exp\[(-β/2)(ti - y(𝐰, 𝐱i))²\] - (α/2)𝐰ᵀ𝐰\] + const
>
>
>
> ≡ maximize\_𝐰 Σi \[(-β/2)(ti - y(𝐰, 𝐱i))²\] - (α/2)𝐰ᵀ𝐰 + const
>
>
>
> ≡ maximize\_𝐰 - (β/2) Σi (ti - y(𝐰, 𝐱i))² - (α/2)𝐰ᵀ𝐰 + const → 5.165
>
>
>
> ≡ minimize\_𝐰 (β/2) Σi (ti - y(𝐰, 𝐱i))² + (α/2)𝐰ᵀ𝐰 + const
>
>
>
> ≡ minimize\_𝐰 (1/2) Σi (ti - y(𝐰, 𝐱i))² + (λ/2)𝐰ᵀ𝐰 với λ = α/β
>
>
>
> Và để giải cái này, ta sẽ phải dùng thuật toán tối ưu như CG, đã học bên Nocedal (Phần 5.2 CG phi tuyến)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, bạn đã tự suy diễn chi tiết từng bước từ phân phối tiên nghiệm và hàm hợp lý để ra được công thức (5.165) cùng mối liên hệ chặt chẽ với hàm mất mát MSE có L2 regularization.
>
> **✓ Strengths**
> - Tự triển khai đầy đủ các bước đại số biến đổi từ p(w|D) sang hàm regularized sum-of-squares thay vì chỉ chép lại công thức của sách.
> - Nắm vững bản chất bước đầu tiên của xấp xỉ Laplace là tìm nghiệm MAP làm tâm (kỳ vọng) cho phân phối Gaussian.
> - Liên hệ thực hành tốt với các thuật toán tối ưu phi tuyến (Nonlinear Conjugate Gradients) từ giáo trình tối ưu.
>
> **💡 Deeper notes**
> - Trong mạng nơ-ron, hàm mục tiêu là phi lồi (non-convex), do đó việc tìm cực đại posterior bằng thuật toán lặp số học chỉ đảm bảo hội tụ về cực trị địa phương (local maximum/w_MAP), và xấp xỉ Laplace sẽ mang tính cục bộ quanh đỉnh tìm được đó.

**🔗 See also:** [5.1 Linear Conjugate Gradient *(Numerical Optimization_J.Nocedal)*](../numerical_optimization_jnocedal/51_linear_conjugate_gradient.md#node-ezxbb8s)

<br>

<a id="node-q7v0xpl"></a>

##### Gaussian Approximation to Posterior

<p align="center"><kbd><img src="assets/qalxdkrutqg.png" width="80%"></kbd></p>

> [!NOTE]
> negative log posteriori: (β/2) Σi (ti - y(𝐰, 𝐱i))² + (α/2)𝐰ᵀ𝐰 + const
>
>
>
> Hessian của negative log posteriori:
>
>
>
> ∇² \[-log p(𝐰|𝒟)\] = ∇² \[(β/2) Σi (ti - y(𝐰, 𝐱i))² + (α/2)𝐰ᵀ𝐰 + const\]
>
>
>
> = β ∇²\[(1/2) Σi (ti - y(𝐰, 𝐱i))²\] + α∇²\[(1/2)𝐰ᵀ𝐰\]
>
>
>
> (f(𝐱) = (1/2) 𝐱ᵀ𝐏𝐱 + 𝐪ᵀ𝐱 + r nếu 𝐏 đối xứng thì ∇f(𝐱) = 𝐏𝐱 + 𝐪, ∇²f(𝐱) = 𝐏)
>
>
>
> = β𝐇 + α𝐈
>
>
>
> ∇² \[-log p(𝐰|𝒟)\] = 𝐀
>
>
>
> hay - ∇²\[log p(𝐰|𝒟)\] = 𝐀
>
>
>
> ---
>
>
>
> Ôn nhanh lập luận xây dựng xấp xỉ Laplace:
>
>
>
> Ý tưởng là: với f(𝐱), có đỉnh tại 𝐱0, ta làm như sau:
>
>
>
> Xấp xỉ bậc hai hàm g(𝐱) = log f(𝐱) tại 𝐱0:
>
>
>
> g(x), second approx: x0: g(x) ≈ g(x0) + g'(x0)(x-x0) + (1/2)g''(x0)(x-x0)²
>
>
>
> g(𝐱) ≈ g(𝐱0) + ∇g(𝐱0)ᵀ(𝐱-𝐱0) + (1/2)(𝐱-𝐱0)ᵀ∇²g(𝐱0)(𝐱-𝐱0)
>
>
>
> g(𝐱) = log f(𝐱)
>
>
>
> (tìm ∇g(𝐱): Coi g như hàm của f: g(f) = log f: dg = g'(f)df = (1/f)df = (1/f) ∇f(𝐱)ᵀd𝐱
>
>
>
> dg = (1/f(𝐱)) ∇f(𝐱)ᵀd𝐱 = \[∇f(𝐱)/f(𝐱)\]ᵀd𝐱  ⇒ ∇g(𝐱) = ∇f(𝐱)/f(𝐱))
>
>
>
> Nếu 𝐱0 là đỉnh của g(𝐱), thì tại đó gradient vanish:  ∇g(𝐱0) = 0, ta có:
>
>
>
>  g(𝐱) ≈ g(𝐱0) + (1/2)(𝐱-𝐱0)ᵀ∇²g(𝐱0)(𝐱-𝐱0)
>
>
>
> ⇔ log f(𝐱) ≈ log f(𝐱0) + (1/2)(𝐱-𝐱0)ᵀ∇²g(𝐱0)(𝐱-𝐱0)
>
>
>
> ⇔ exp log f(𝐱) ≈ exp \[log f(𝐱0) + (1/2)(𝐱-𝐱0)ᵀ∇²g(𝐱0)(𝐱-𝐱0)\]
>
>
>
> ⇔ exp log f(𝐱) ≈ exp log f(𝐱0) × exp (1/2)(𝐱-𝐱0)ᵀ∇²g(𝐱0)(𝐱-𝐱0)
>
>
>
> ⇔ f(𝐱) ≈ f(𝐱0) exp \[(1/2)(𝐱-𝐱0)ᵀ∇²g(𝐱0)(𝐱-𝐱0)\]
>
>
>
> ⇔ f(𝐱) ≈ f(𝐱0) exp \[(-1/2)(𝐱-𝐱0)ᵀ\[-∇²g(𝐱0)\](𝐱-𝐱0)\]
>
>
>
>  ⇔ f(𝐱) ≈ f(𝐱0) exp \[(-1/2)(𝐱-𝐱0)ᵀ\[-\[∇²g(𝐱0)\]⁻¹\]⁻¹(𝐱-𝐱0)\]
>
>
>
> vế phải có dạng pdf của 𝒩(𝐱0, -∇²g(𝐱0)⁻¹)
>
>
>
> như vậy Gaussian approx của f(𝐱) (đã normalized) là 𝒩(𝐱0, -∇²g(𝐱0)⁻¹)
>
>
>
> ---
>
>
>
> Vậy ở trên ta đã có p(𝐰|𝒟) có đỉnh tại 𝐰MAP, và -∇²\[log p(𝐰|𝒟)\] = 𝐀
>
>
>
> nên 𝒩(𝐰MAP, 𝐀⁻¹) chính là Gaussian xấp xỉ của posterior p(𝐰|𝒟):
>
>
>
> q(𝐰|𝒟) = 𝒩(𝐰|𝐰MAP, 𝐀⁻¹)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, bạn đã tự suy diễn và giải thích tường minh từ nguồn gốc ma trận Hessian A cho đến bản chất của phép xấp xỉ Laplace.
>
> **✓ Strengths**
> - Tự triển khai chi tiết cách lấy đạo hàm bậc hai của negative log posterior để ra A = αI + βH thay vì chỉ chép lại công thức.
> - Trình bày rõ ràng, mạch lạc bản chất của xấp xỉ Laplace qua khai triển Taylor bậc hai của log-density quanh điểm cực đại (mode).
>
> **💡 Deeper notes**
> - Để xấp xỉ Gaussian N(w_MAP, A⁻¹) hợp lệ, ma trận Hessian A = -∇² log p(w|D) tại w_MAP phải là ma trận xác định dương (positive definite), tương ứng với việc w_MAP là một cực đại địa phương thực sự.
> - Khi chuẩn hóa hàm xấp xỉ f(x) về dạng pdf Gaussian, hằng số f(x₀) sẽ được thay thế bằng hệ số chuẩn hóa (2π)^(-D/2) |A|^(1/2).

**🔗 See also:** [Laplace derivation — derivation (2/2): multivariate extension](./44_laplace_approximation.md#node-x9ndslg)

<br>

<a id="node-ivyl9h8"></a>

###### Linear-Gaussian Approximation via Taylor Expansion

> ▶ **Video 3/3** bắt đầu ở note này (note 5/5) · [↑ Video 2](#node-ltn2u8d) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/n3awg3b2q1.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/byijpdvxk9b.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/s35307093zd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lexqfzeey0e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5o7n91fm7w8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/b3bh5n4p4si.png" width="80%"></kbd></p>

> [!NOTE]
> Với q(𝐰|𝒟) là hàm pdf của Gaussian xấp xỉ cho posterior p(𝐰|𝒟), ta thay nó cho p trong predictive probability:
>
>
>
> p(t|𝐱,𝒟) = ∫p(t|𝐱,𝐰) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰
>
>
>
> = ∫𝒩(t|y(𝐱,𝐰), (1/β)) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰
>
>
>
> Tuy nhiên, tơi đây vẫn chỉ giải quyết được một vấn đề: Thay p(𝐰|𝒟), là cái pdf mà ta ko biết chính xác, cũng ko biết là phân phối gì, nay đã thay bởi pdf một Gaussian đã biết tham số.
>
>
>
> Vấn đề vẫn còn đó là: Tích phân này vẫn ko tính được: Để hiểu, ta cần nhớ, trong chapter 3, sở dĩ tính được là vì, khi gom hai cái normal pdf này lại, thì bên trong exp(..) sẽ vẫn là hàm bậc hai của 𝐰, mà yếu tố quyết định là do mean của cái normal đứng trước là một hàm tuyến tính theo 𝐰. Và từ đó, ta có thể làm theo kiểu khớp mẫu (cũng là hoàn thành bình phương) để thêm bớt hằng số chuẩn hóa, rồi dùng tính chất valid của pdf, giúp biến tích phân thành 1, từ đó, không còn tích phân nữa, chỉ còn một hàm số ko phụ thuộc 𝐰.
>
>
>
> Nhưng nay, với việc mean của normal này là hàm biểu diễn bởi neural net, khiến khi gom lại thì bên trong exp(...) ko còn là hàm bậc hai theo 𝐰, không còn có thể làm như vừa nói được nữa.
>
>
>
> Chính vì vậy, ta phải xấp xỉ hàm phi tuyến y(𝐰, 𝐱) bởi một hàm tuyến tính.
>
>
>
> Nhưng xấp xỉ tuyến tính thì xấp xỉ ở đâu và nó cũng chỉ được phép xấp xỉ quanh lân cận một điểm đó.
>
>
>
> Thì điểm đó là 𝐰MAP. 
>
>
>
> p(t|𝐱, 𝒟) = ∫𝒩(t|y(𝐱,𝐰), (1/β)) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰 (1)
>
>
>
> = ∫c exp(-(β/2)\[t - y(𝐱,𝐰)\]²) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰
>
>
>
> = ∫c exp(-(β/2) \[t - (y(𝐱, 𝐰MAP) + ∇y(𝐱, 𝐰MAP)ᵀ(𝐰-𝐰MAP) + (1/2)(..) + .. \]²) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰
>
>
>
> nếu giả định phương sai của posterior (và q) rất nhỏ thì:
>
>
>
> Ta biết tích phân, ví dụ hàm đơn biến, có bản chất chỉ là tính diện tích bên dưới đồ thị hàm số.
>
>
>
> nên ở đây, là diện tích bên dưới đồ thị hàm số trong tích phân, với 𝐰 tính trên toàn miền.
>
>
>
> nhìn như góc nhìn của tổng Reiman, thì ta có vô số các hình chữ nhật có chiều cao bằng chiều cao hàm số, bề rộng vi phân.
>
>
>
> Thế thì nếu như hàm số có dạng g(w) f(w) với f(w) là pdf của một normal mean w0 có phương sai rất nhỏ, thì cơ bản là các hình chữ nhật đều có chiều cao ≈ 0 ở mọi nơi trừ các vị trí lân cận w0. Khi đó, tích phân này coi như bằng các cái hình chữ nhật quanh lân cận w0.
>
>
>
> Thế thì, như vậy nếu g(w) khai triển Taylor thành g(w0) + g'(w0)(w-w0) + (1/2)g''(w0)(w-w0)² + .., thì vì cái tích phân cơ bản chỉ tính bởi diện tích cái hình chữ nhật tại w0, nên hàm g(w) cũng chỉ xấp xỉ bởi g(w0) + g'(w0)(w-w0), bởi giá trị của nó khi đi xa hơn w chỉ tham gia tính các diện tích các hình chữ nhật khác, mà khi đó vì f(w) nhỏ, nên cũng bị vô hiệu.
>
>
>
> Do đó, bằng cách giả định posterior có phương sai nhỏ, ta có thể thay y(𝐱, 𝐰) bởi xấp xỉ tuyến tính của nó tại 𝐰MAP: y(𝐱, 𝐰MAP) + ∇y(𝐱, 𝐰MAP)ᵀ(𝐰-𝐰MAP)
>
>
>
> = ∫c exp(c2 \[t - (y(𝐱, 𝐰MAP) + ∇y(𝐱, 𝐰MAP)ᵀ(𝐰-𝐰MAP)\]²) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰
>
>
>
> và từ đó, normal này lại là một normal có mean là hàm tuyến tính theo 𝐰 (linear normal)
>
>
>
> viết lại (1)
>
>
>
> p(t|𝐱, 𝒟) = ∫𝒩(t|y(𝐱,𝐰MAP) + ∇y(𝐱, 𝐰MAP)ᵀ(𝐰-𝐰MAP), (1/β)) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰
>
>
>
> = ∫𝒩(t|y(𝐱,𝐰MAP) + 𝐠ᵀ(𝐰-𝐰MAP), (1/β)) 𝒩(𝐰|𝐰MAP, 𝐀⁻¹) d𝐰
>
>
>
> và như vậy, ta lại có thể làm theo cách của chương 3 nói trên, và chỉ cần áp dụng kết quả chương 3. (chính xác là chương 2: 2.115)
>
>
>
> p(𝐱) = 𝒩(𝐱|𝛍, 𝚲⁻¹)
>
>
>
> p(𝐲|𝐱) = 𝒩(𝐲|𝐀𝐱 + 𝐛, 𝐋⁻¹)
>
>
>
> ⇒ p(𝐲) = 𝒩(𝐲|𝐀𝛍 + 𝐛, 𝐋⁻¹ + 𝐀𝚲⁻¹𝐀ᵀ)
>
>
>
> Ở đây:
>
>
>
> p(𝐱) tương đương q(𝐰|𝒟) = 𝒩(𝐰|𝐰MAP, 𝐀⁻¹)
>
>
>
> → 𝛍 ≡ 𝐰MAP, 𝚲 ≡ 𝐀 (mô hình)
>
>
>
> p(𝐲|𝐱) tương đương p(t|𝐱, 𝐰) = 𝒩(t|y(𝐱, 𝐰MAP) + 𝐠ᵀ(𝐰-𝐰MAP), β⁻¹)
>
>
>
> → 𝐀𝐱 + 𝐛 tương đương 𝐠ᵀ𝐰 - 𝐠ᵀ𝐰MAP + y(𝐱, 𝐰MAP)
>
>
>
> = 𝐠ᵀ𝐰 + \[-𝐠ᵀ𝐰MAP + y(𝐱, 𝐰MAP)\]
>
>
>
> → 𝐀 ≡ 𝐠ᵀ, 𝐛 tương đương \[-𝐠ᵀ𝐰MAP + y(𝐱, 𝐰MAP)\]
>
>
>
> Và 𝐋⁻¹ tương đương β⁻¹
>
>
>
> ---
>
>
>
> ⇒ p(𝐲) = 𝒩(𝐲|𝐀𝛍 + 𝐛, 𝐋⁻¹ + 𝐀𝚲⁻¹𝐀ᵀ)
>
>
>
> sẽ tương đương p(t|𝐱): là 𝒩(t| mean, variance)
>
>
>
> Mean: 𝐀𝛍 + 𝐛
>
>
>
> tương đương 𝐠ᵀ𝐰MAP + \[-𝐠ᵀ𝐰MAP + y(𝐱, 𝐰MAP)\]
>
>
>
> cũng chính là y(𝐱, 𝐰MAP)
>
>
>
> Variance: 𝐋⁻¹ + 𝐀𝚲⁻¹𝐀ᵀ
>
>
>
> tương đương β⁻¹ + 𝐠ᵀ𝐀⁻¹(𝐠ᵀ)ᵀ = β⁻¹ + 𝐠ᵀ𝐀⁻¹𝐠
>
>
>
> Vậy p(t|𝐱, 𝒟) = 𝒩(t|y(𝐱, 𝐰MAP), β⁻¹ + 𝐠ᵀ𝐀⁻¹𝐠)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=0VPYiAh9Nic)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm rất vững bản chất tại sao tích phân không giải được dạng giải tích và tại sao xấp xỉ Taylor bậc 1 cho hàm mạng lại đưa về mô hình tuyến tính - Gauss để áp dụng công thức 2.115.
>
> **✓ Strengths**
> - Giải thích rất trực quan và chính xác lý do cần khai triển Taylor tại w_MAP nhờ giả định posterior có phương sai nhỏ.
> - Khớp nối các thành phần vào công thức biên tuyến tính - Gauss (2.115) rất mạch lạc, xử lý tốt việc trùng ký hiệu ma trận A.
> - Hình vẽ minh họa trực quan tốt tư duy tích phân diện tích khi nhân một hàm với một phân phối có độ tập trung cao.
>
> **💡 Deeper notes**
> - Cần lưu ý phân biệt: ta khai triển Taylor bậc 1 cho hàm đầu ra mạng nơ-ron y(x, w) theo w chứ không phải khai triển trực tiếp toàn bộ hàm likelihood p(t|x, w) như mô hình đồ họa g(w)f(w) mà bạn vẽ phác thảo, dù trực giác về việc phân phối tập trung quanh lân cận hẹp là hoàn toàn tương đương.

**🔗 See also:** [Bayes' theorem — prior to posterior summary](./233_bayess_theorem_for_gaussian_variables.md#node-zswmsts)

<br>


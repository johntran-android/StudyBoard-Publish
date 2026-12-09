# 5.7 Bayesian Neural Networks

📊 **Progress:** `1` Notes | `1` Screenshots | `1` AI Reviews

---
<a id="node-a87cndq"></a>

<br>

<a id="node-4sr4fq1"></a>

## Section 5.7 Bayesian Neural Networks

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


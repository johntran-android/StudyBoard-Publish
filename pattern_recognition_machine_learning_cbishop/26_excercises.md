# 2.6 Excercises

📊 **Progress:** `2` Notes | `3` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**2 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Ex 2.8 Adam's Law & Eve's Law](#node-ldzznae) |
| 2 | [Ex 2.17 + 2.22 Symmetry of Gaussian Precision Matrix](#node-30i8g3x) |

---

<a id="node-q1bjnsl"></a>

<br>

<a id="node-ldzznae"></a>

## Ex 2.8 Adam's Law & Eve's Law

<p align="center"><kbd><img src="assets/xwcjaqrc4v.png" width="80%"></kbd></p>

> [!NOTE]
> Chứng minh Adam's Law: E𝐗 = E\[E(𝐗|Y)\]
>
>
>
> E(𝐗|Y) là cái gì, hay nên nhìn nhận nó như thế nào? và vì sao lại lấy kì vọng của cái này, và vì sao khi làm vậy lại ra E𝐗.
>
>
>
> Đầu tiên, để có thể lấy kì vọng của nó E\[E(𝐗|Y)\], thì nó phải là một random variable. Vậy thì có phải nó là random variable?
>
>
>
> 𝐗ét E(𝐗|Y), bản chất của cái này là gì, thì trước tiên xét bản chất của E𝐗 là gì trước.
>
>
>
> E𝐗, theo định nghĩa mà thầy Joe trong Stat110 dạy rằng, nó chỉ là giá trị trung bình. Vì 𝐗 là random variable, vốn có bản chất là một hàm số map từ một possible outcome trong original sample space sang một con số thực. Nên với các possible outcome khác nhau, ta có các possible value khác nhau của 𝐗. Và E𝐗 chỉ là trung bình của đám này. Chấm hết. Có điều, khi tính trung bình, ta sẽ gán trọng số vào các giá trị, sao cho cái nào xuất hiện nhiều thì trọng số lớn, và ngược lại. Và trọng số đó chính là xác suất possible value đó xảy ra, hay pmf của 𝐗: P(𝐗=x) Nên E𝐗 = Σ{mọi possible value x của 𝐗} P(𝐗=x) x, hay viết vầy cho gọn Σi xi f(xi) Với biến liên tục thì nó trở thành ∫xf(x)dx với f(x) là pdf của 𝐗
>
>
>
> Vậy quay lại nói về E(𝐗|Y). Thì hãy cho Y = một possible value y nào đó trước rồi nói tiếp: E(𝐗|Y=y), hay viết gọn là E(𝐗|y), hoàn toàn tương tự theo định nghĩa trên cũng chỉ là giá trị trung bình của 𝐗, chấm hết. Chỉ có điều ta cũng gán trọng số, và lần này, trọng số là xác suất mà một possible value x nào đó của 𝐗 xuất hiện khi đã biết Y=10. Nên:
>
>
>
> E(𝐗|Y=10) = Σ{mọi possible value x của 𝐗} x P(𝐗=x|Y=10), hay viết gọn là Σi xi f(xi|y)
>
>
>
> Thế thì, kết quả này (E(𝐗|10)) vì mình đã trung bình mọi possible value của 𝐗 rồi NÊN NÓ KHÔNG PHỤ THUỘC 𝐗 NỮA, HAY NÓI CÁCH KHÁC, NÓ LÀ MỘT CON SỐ CỐ ĐỊNH.
>
>
>
> Tuy nhiên, nên nhớ là ta đang tính với Y=10, tức là đã biết giá trị của Y, nên kết quả E(𝐗|10) ra một con số cố định.
>
>
>
> Chứ nếu thay 10 bằng y, thì bản thân E(𝐗|y) dĩ nhiên sẽ là một hàm theo y.
>
>
>
> Vậy thì dừng lại đây, để nhớ một lời dạy khác của gs Joe trong Stat110: Bất kì khi nào ta có hàm g(x), ví dụ g(x) = x² + 1. Và ta đem áp vào random variable 𝐗: Để có g(𝐗) = 𝐗² + 1, thì ta sẽ có MỘT RANDOM VARIABLE MỚI. Tức là g(𝐗) là một random variable.
>
>
>
> Quay lại ý trên, ta đã nói E(𝐗|y) là một hàm số theo biến y, ví dụ gọi là g(y)
>
>
>
> Ta đem áp hàm số này vào random variable Y, để có g(Y) = E(𝐗|Y), thì như vừa nói, ta sẽ được một random variable mới.
>
>
>
> Vậy, E(𝐗|Y) chính là random variable có được khi áp hàm g(t) = E(𝐗|y) vào random variable Y. Và vì vậy, dĩ nhiên ta có thể bàn về kì vọng của nó: E\[E(𝐗|Y)\]
>
>
>
> Và việc hiểu bản chất này cũng sẽ giúp ta chứng minh vì sao E\[E(𝐗|Y)\] = E𝐗
>
>
>
> Cụ thể là: ta vừa kết luận E(𝐗|Y) có bản chất chỉ là g(Y) với g(y) = E\[𝐗|y\]. và mình muốn tính kì vọng của g(Y). Thì trong Stat110, đã học LOTUS tức Law Of Unconscious Statistician cho phép ta tính kì vọng của một biến ngẫu nhiên nhiên có được từ việc áp một hàm số lên biến ngẫu nhiên khác như sau:
>
>
>
> Eg(Y) = Σ{mọi possible value y của Y} g(y)P(Y=y)
>
>
>
> = Σ{mọi possible value y của Y} E\[𝐗|y\] P(Y=y)
>
>
>
> viết gọn lại Σ{mọi y} E\[𝐗|y\] P(Y=y)
>
>
>
> Đến đây thay E\[𝐗|y\] ở trên vào, = Σ{mọi possible value x của 𝐗} xP(𝐗=x|Y=y)
>
>
>
> viết gọn Σ{mọi x} xP(𝐗=x|Y=y)
>
>
>
> ta có Eg(Y) = E\[E\[𝐗|Y\]\] = Σ{mọi y} \[Σ{mọi x} xP(𝐗=x|Y=y)\] P(Y=y)
>
>
>
> = Σ{mọi y} P(Y=y) \[Σ{mọi x} xP(𝐗=x|Y=y)\]
>
>
>
> Đưa P(Y=y) đang đứng ngoài cái tổng ở trong vào trong cái tổng đó:
>
>
>
> .. = Σ{mọi y} \[ Σ{mọi x} xP(𝐗=x|Y=y)P(Y=y) \]
>
>
>
> Thay P(𝐗=x|Y=y)P(Y=y) = P(𝐗=x,Y=y), đây là định nghĩa của conditional probability
>
>
>
> = Σ{mọi y} \[ Σ{mọi x} xP(𝐗=x,Y=y)\]
>
>
>
> Đây là tổng của tổng, ta có thể đổi chỗ hai tổng:
>
>
>
> = Σ{mọi x} \[Σ{mọi y}xP(𝐗=x,Y=y)\]
>
>
>
> x ở trong tổng y không phụ thuộc y, đưa ra
>
>
>
> = Σ{mọi x} x \[Σ{mọi y}P(𝐗=x,Y=y)\]
>
>
>
> đến đây, cái tổng ở trong: Σ{mọi y}P(𝐗=x,Y=y) chính là marginalizing joint pmf của 𝐗,Y over mọi possible value của Y, ta biết một theorem nói rằng, nó chính là marginal pmf của 𝐗, tức P(𝐗=x). Cái này có thể chứng minh dễ dàng bằng LOTP (Định lí xác suất toàn phần)
>
>
>
> Vậy ta có Σ{mọi x} x P(𝐗=x) và cái này chính là E𝐗 theo định nghĩa
>
>
>
>
>
> ---
>
>
>
> Chứng minh Eve's Law: Var(Y) = E\[Var(Y|𝐗)\] + Var\[E(Y|𝐗)\]
>
>
>
> Tính chất thứ hai liên quan đến một tính chất của variance đã học trong Stat110: Eve's Law
>
>
>
> Var(Y) = E\[Var(Y|𝐗)\] + Var\[E(Y|𝐗)\]
>
>
>
> Var(Y) = E\[(Y - EY)²\] (định nghiã của variance)
>
>
>
> = E\[(Y - E\[Y|𝐗\] + E\[Y|𝐗\] - EY)²\]
>
>
>
> = E\[(Y - E\[Y|𝐗\])² + 2(Y - E\[Y|𝐗\])(E\[Y|𝐗\] - EY) + (E\[Y|𝐗\] - EY)²\]
>
>
>
> = E\[(Y - E\[Y|𝐗\])² + 2E\[(Y - E\[Y|𝐗\])(E\[Y|𝐗\] - EY)\] + E\[(E\[Y|𝐗\] - EY)²\]
>
>
>
> 𝐗ét hạng tử đầu tiên: E\[(Y - E\[Y|𝐗\])²\], đặt Z = (Y - E\[Y|𝐗\])²
>
>
>
> Áp dụng Adam's Law: E\[Z\] = E\[E\[Z|𝐗\]\]
>
>
>
> = E\[E\[(Y - E\[Y|𝐗\])²|𝐗\]\]
>
>
>
> cái này chính là E\[Var(Y|𝐗)\]. vì sao?
>
>
>
> Vì theo định nghĩa của variance của Y, Var(Y) = E\[(Y - EY)²\]
>
>
>
> thì variance của Y conditioned on 𝐗 sẽ là Var(Y|𝐗) = E\[(Y - E(Y|𝐗))²|𝐗\]
>
>
>
> 𝐗ét hạng tử thứ ba: E\[(E\[Y|𝐗\] - EY)²\]
>
>
>
> E\[Y|𝐗\] là random variable có được bởi việc áp hàm E\[Y|𝐗=x\] lên 𝐗.
>
>
>
> 𝐗ét mean của nó E\[E\[Y|𝐗\]\], theo Adam's law, chính là bằng EY.
>
>
>
> vậy E\[(E\[Y|𝐗\] - EY)²\] = E\[(E\[Y|𝐗\] - E\[E\[Y|𝐗\]\])²\] nhìn thì rối, nhưng nếu đặt cái random variable E\[Y|𝐗\] là Z ta sẽ thấy nó là E\[(Z - EZ)²\] nên đây chính là Var(Z).
>
>
>
> Vậy term thứ ba chính là Var\[E(Y|𝐗)\]
>
>
>
> 𝐗ét term thứ hai: 2E\[(Y - E\[Y|𝐗\])(E\[Y|𝐗\] - EY)\]
>
>
>
> Coi nguyên cục trong kì vọng là U, thì term thứ 2 là 2E(U). Áp dụng Adam's law: EU = E\[E(U|𝐗)\]
>
>
>
> E\[U|𝐗\] là random variable có được bởi việc áp hàm E\[U|𝐗=x\] lên x.
>
>
>
> ⇨ E\[E\[U|𝐗\]\] = ∫ E\[U|𝐗=x\] f𝐗(x) dx
>
>
>
> E\[U|𝐗=x\] = E\[(Y - E\[Y|𝐗\])(E\[Y|𝐗\] - EY)|𝐗=x\]
>
>
>
> vì đã condition on 𝐗=x, nên E\[Y|𝐗\] không còn là random variable, mà là fixed value E\[Y|𝐗=x\]
>
>
>
> = E\[(Y - E\[Y|𝐗=x\])(E\[Y|𝐗=x\] - EY)|𝐗=x\]
>
>
>
> dẫn đến E\[Y|𝐗=x\] - EY trở thành fixed value, đưa ra ngoài kì vọng theo tính linearity
>
>
>
> = (E\[Y|𝐗=x\] - EY) E\[(Y - E\[Y|𝐗=x\])|𝐗=x\]
>
>
>
> tới đây thừa số E\[(Y - E\[Y|𝐗=x\])|𝐗=x\], theo linearity = E(Y|𝐗=x) - E\[E(Y|𝐗=x)|𝐗=x\]
>
>
>
> = E(Y|𝐗=x) - E(Y|𝐗=x) = 0 (Do E(Y|𝐗=x) là constant, nên E\[E(Y|𝐗=x)|𝐗=x\] = E(Y|𝐗=x)
>
>
>
> Như vậy term thứ hai = (E\[Y|𝐗=x\] - EY) . 0 = 0
>
>
>
> Kết luận Var(Y) = E\[Var(Y|𝐗)\] + Var\[E(Y|𝐗)\]

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã giải thích trực giác bản chất của biến ngẫu nhiên điều kiện rất tường minh và hoàn thành cả 2 phép chứng minh toán học một cách chặt chẽ, chính xác.
>
> **🟡 Minor issues**
>
> **1.** *"Chứng minh Eve's Law: Var(Y) = E[Var(Y|X)] + Var[E(Y|X)]"*
>
> Đề bài yêu cầu chứng minh theo x: var[x] = E_y[var_x[x|y]] + var_y[E_x[x|y]], bạn đã hoán đổi vai trò của X và Y trong phần chứng minh Eve's law. Về mặt bản chất toán học điều này hoàn toàn tương đương, chỉ cần lưu ý đối chiếu đúng ký hiệu của bài toán gốc.
>
>
> **✓ Strengths**
> - Giải thích trực giác rất sâu sắc về việc vì sao E[X|Y] lại là một biến ngẫu nhiên thông qua hàm g(Y) và việc áp dụng LOTUS.
> - Chứng minh Eve's law thông qua kỹ thuật phân tích hiệu bình phương và triệt tiêu số hạng chéo (cross-term) rất rõ ràng, chuẩn xác.
>
> **💡 Deeper notes**
> - Ở phần chứng minh Adam's law bạn dùng biến rời rạc (tổng Σ), còn ở phần Eve's law bạn lại viết tích phân liên tục cho kỳ vọng ngoài; dù cả hai cách đều đúng, việc giữ nhất quán ký hiệu kỳ vọng tổng quát E[...] hoặc viết rõ trường hợp rời rạc/liên tục sẽ giúp ghi chú đồng bộ hơn.

**🔗 See also:** [Frequentist properties — law of total expectation](./21_binary_variables.md#node-uj4v7gz)

🔗 **Video liên quan:** [Làm sao chứng minh luật Eve Var(X) = EVar(X|Y) + Var(EX|Y)?](https://www.youtube.com/watch?v=3NWxyJ2ZEG8) · [Đọc ghi chú: "Theorem 4.4.7 — statement and proof"](../statistical_inference_casella/44_hierarchical_model_mixture_distribution.md#node-ivmktz5)

🔗 **Video liên quan:** [Làm sao chứng minh luật Adam EX = EEX|Y? (phần 1)](https://youtu.be/OV40HUr1rCE) · [Đọc ghi chú: "Theorem 4.4.7 — statement and proof"](../statistical_inference_casella/44_hierarchical_model_mixture_distribution.md#node-ivmktz5)

<br>

<a id="node-30i8g3x"></a>

### Ex 2.17 + 2.22 Symmetry of Gaussian Precision Matrix

<p align="center"><kbd><img src="assets/quxi2dj1bma.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6dxnwobd4vc.png" width="80%"></kbd></p>

> [!NOTE]
> Đã giải note liên kết với note này (𝐗em link)

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **0/100** · ✗ Fix first
>
> Ghi chú chưa có bất kỳ nội dung lời giải hay biến đổi toán học nào cho bài tập được giao. Bạn cần trình bày chi tiết chứng minh trực tiếp tại đây thay vì chỉ để lại liên kết.
>
> **🔴 Critical issues**
>
> **1.** *"Đã giải note liên kết với note này (Xem link)"*
>
> Ghi chú không thực hiện chứng minh bài toán (viết ma trận hiệp biến nghịch đảo thành tổng đối xứng và phản đối xứng, rồi chỉ ra số hạng phản đối xứng triệt tiêu trong dạng toàn phương ở số mũ).
>
>
> **💡 Deeper notes**
> - Để chứng minh số hạng phản đối xứng A triệt tiêu: với đại lượng vô hướng y = (x - μ)ᵀ A (x - μ), ta có y = yᵀ = (x - μ)ᵀ Aᵀ (x - μ) = -(x - μ)ᵀ A (x - μ) = -y, từ đó suy ra 2y = 0 hay y = 0.

**🔗 See also:** [Gaussian geometry — symmetry of the covariance matrix](./230_gaussian_distribution.md#node-ubkik90)

<br>


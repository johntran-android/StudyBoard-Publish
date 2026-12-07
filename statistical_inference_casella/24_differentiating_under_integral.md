# 2.4 Differentiating Under Integral

📊 **Progress:** `11` Notes | `19` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**11 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Introduction — Differentiating under an integral** · Mở đầu — Đạo hàm dưới dấu tích phân |
| 1 | [Introduction — motivation and fundamental theorem of calculus](#node-817xtmo)<br><sub>Mở đầu — động lực và định lý cơ bản của giải tích</sub> |
| | **Theorem 2.4.1 — Leibniz's rule** · Định lý 2.4.1 — Quy tắc Leibniz |
| 2 | [Theorem 2.4.1 — statement and reduction to limit interchange](#node-or3ajbc)<br><sub>Định lý 2.4.1 — phát biểu và quy về đổi chỗ giới hạn</sub> |
| | **Theorem 2.4.2 — Interchanging limit and integral** · Định lý 2.4.2 — Đổi chỗ giới hạn và tích phân |
| 3 | [Theorem 2.4.2 — statement and application to derivatives](#node-khwznuf)<br><sub>Định lý 2.4.2 — phát biểu và áp dụng cho đạo hàm</sub> |
| | **Theorem 2.4.3 — Interchanging derivative and integral** · Định lý 2.4.3 — Đạo hàm dưới dấu tích phân |
| 4 | [Theorem 2.4.3 — mean value theorem condition](#node-brxodwp)<br><sub>Định lý 2.4.3 — điều kiện từ định lý giá trị trung bình</sub> |
| | **Example 2.4.4 — Moments of exponential distribution** · Ví dụ 2.4.4 — Momen của phân phối mũ |
| 5 | [Example 2.4.4 — differentiating EXⁿ under integral](#node-hpuoadp)<br><sub>Ví dụ 2.4.4 — đạo hàm EXⁿ dưới dấu tích phân</sub> |
| 6 | [Example 2.4.4 — recurrence formula for higher moments](#node-m94jjdl)<br><sub>Ví dụ 2.4.4 — công thức đệ quy tính momen bậc cao</sub> |
| | **Example 2.4.5 — Normal distribution** · Ví dụ 2.4.5 — Phân phối chuẩn |
| 7 | [Example 2.4.5 — interchange justification for standard normal](#node-f1srg8g)<br><sub>Ví dụ 2.4.5 — biện minh đổi chỗ cho phân phối chuẩn</sub> |
| | **Integrating under an integral** · Tích phân dưới dấu tích phân |
| 8 | [Integrating under integral — overview](#node-nu0vtkw)<br><sub>Tích phân dưới dấu tích phân — tổng quan</sub> |
| | **Differentiating under a summation sign** · Đạo hàm dưới dấu tổng |
| 9 | [Differentiating sums — motivation and geometric distribution setup](#node-xsgavig)<br><sub>Đạo hàm dưới dấu tổng — động lực và thiết lập phân phối hình học</sub> |
| 10 | [Differentiating sums — statement of uniform convergence theorem](#node-njwmqfu)<br><sub>Đạo hàm dưới dấu tổng — phát biểu định lý hội tụ đều</sub> |
| 11 | [Differentiating sums — verification for geometric distribution](#node-g9asefx)<br><sub>Đạo hàm dưới dấu tổng — kiểm tra điều kiện cho phân phối hình học</sub> |

---

<a id="node-jv0kuie"></a>

<br>

<a id="node-817xtmo"></a>

## Introduction — motivation and fundamental theorem of calculus
<sub>Mở đầu — động lực và định lý cơ bản của giải tích</sub>

<p align="center"><kbd><img src="assets/kyvc2nfvq4.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là phần này sẽ bàn về một vấn đề rất hay gặp trong xác suất
> thống kê là việc tính đạo hàm của một tích phân. Và cụ thể là ta sẽ bàn
> về những điều kiện  cần thiết để việc đưa đạo hàm vào trong tích phân
> được hợp lệ.
>
>
>
> Thì gs nói cái này dựa trên Leibnitz's rule và là một ứng dụng của FTC
>
>
>
> Sẵn ôn lại về FTC: Trong MIT 18.01 đã học: FTC2 nói rằng khi một hàm
> G(x) được định nghĩa bởi ∫-inf: xf(t)dt thì G chính là nguyên hàm của f
> d/dx G(x) = f(x), hay G'(x) = f(x). Chú ý nó có nghĩa là đạo hàm theo x
> của G ta sẽ được một hàm số G', hay d/dx G. Và nó sẽ bằng với hàm f
> tại mọi điểm x. 
>
>
>
> FTC1 thì cho biết, nếu G(x) là nguyên hàm của f(x): Tức d/dx G(x) = f(x)
> thì ∫a:b f(x)dx = G(b) - G(a)

**🔗 See also:** [Asymptotics of M-estimators — efficiency tradeoff: ARE vs MLE](./102_robustness.md#node-wzfdc2h)

<br>

<a id="node-or3ajbc"></a>

### Theorem 2.4.1 — statement and reduction to limit interchange
<sub>Định lý 2.4.1 — phát biểu và quy về đổi chỗ giới hạn</sub>

<p align="center"><kbd><img src="assets/2xhetcfmeuo.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/jylfxjx3mf.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ học về Leibnitz rule:
>
>
>
> Đại khái là nếu có f(x, θ), a(θ), b(θ) đều khả vi đối với θ (tức tồn tại đạo hàm đối với θ) thì
>
>
>
> d/dθ ∫a(θ):b(θ) f(x,θ)dx
>
>
>
> = f(b(θ, θ))d/dθ b(θ) - f(a(θ), θ) d/dθ a(θ) + ∫a(θ):b(θ) ∂/∂θ f(x, θ)dx
>
>
>
> Nếu a , b là constant thì dĩ nhiên hai cái đầu bằng 0.
>
>
>
> Nên d/dθ ∫a:b f(x, θ)dx = ∫a:b d/dθ f(x, θ)dx
>
>
>
> Khúc dưới chưa hiểu lắm, nhưng đại khái ý là gs nêu vấn đề rằng liệu có thể biện minh (justify) cho việc đổi vị trí của tích phân và đạo hàm như trong theorem trên hay không.
>
>
>
> Thì ông nói câu hỏi này thực chất là liệu có thể biện minh cho việc đổi vị trí của tích phân và limit không, vì bản chất đạo hàm chỉ là một dạng đặc biệt của limit.
>
>
>
> Cái này thì mình hoàn toàn hiểu.
>
>
>
> MIT 18.01 đã học định nghĩa của đạo hàm (hàm đơn biến f(x)) evaluate tại x: d/dx f(x) | x, hay f'(x):
>
>
>
> lim δx → 0 \[f(x + δx) - f(x)\] / δx , tức là giá trị của difference quotient tại limit của δx
>
>
>
> Với hàm đa biến f(x, θ) ta cũng có tương tự, partial derivative của f wrt θ evaluate tại x, θ sẽ được định nghĩa là:
>
>
>
> ∂/∂θ f(x, θ) = lim δ → 0 \[f(x, θ + δ) - f(x, θ)\] / δ
>
>
>
> ====
>
>
>
> Vậy thì theo định nghĩa đạo hàm như vậy, có bản chất là một cái lim
>
>
>
> thì ta sẽ thấy:
>
>
>
> **d/dθ ∫-inf:inf f(x, θ)dx:**
>
>
>
> thì ta sẽ coi cái tích phân như một hàm số thôi:
>
>
>
> = lim δ → 0 \[∫-inf:inf f(x, θ + δ)dx - ∫-inf:inf f(x, θ)dx\] / δ
>
>
>
> = **lim δ → 0 \[∫-inf:inf \[f(x, θ + δ) - f(x, θ)\]dx\] / δ**
>
>
>
> Còn **∫-inf:inf ∂/∂θ f(x, θ)dx:**
>
>
>
> thì lại áp dụng định nghĩa đạo hàm là một cái lim vào cái integrant:
>
>
>
> **= ∫-inf:inf lim δ → 0 \[f(x, θ + δ) - f(x, θ)\] / δ**
>
>
>
> Vậy từ đó nếu ta chứng minh :
>
>
>
> lim δ → 0 \[∫-inf:inf \[f(x, θ + δ) - f(x, θ)\]dx\] / δ BẰNG CÁI
>
>
>
> ∫-inf:inf lim δ → 0 \[f(x, θ + δ) - f(x, θ)\] / δ
>
>
>
> THÌ TA SẼ BIỆN MINH ĐƯỢC CHO :
>
>
>
> d/dθ ∫-inf:inf f(x, θ)dx BẰNG ∫-inf:inf ∂/∂θ f(x, θ)dx
>
>
>
> Có nghĩa là, nếu chứng minh được việc ta có thể đổi chỗ giữa tích phân là limit, thì sẽ biên minh được cho việc đổi chỗ giữa tích phân và đạo hàm
>
>
>
> Và để chứng minh cái này gs cho rằng cần công tục measure theory

<br>

<a id="node-khwznuf"></a>

#### Theorem 2.4.2 — statement and application to derivatives
<sub>Định lý 2.4.2 — phát biểu và áp dụng cho đạo hàm</sub>

<p align="center"><kbd><img src="assets/mrzvt2dt1xf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/sggzlgaiwq9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/yjwepvmob9e.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là theorem 2.4.2 nói rằng: Cho rằng ta có function h(x, y) **liên tục tại y0**
> **với mỗi giá trị của x**. Và **gỉa sử** ta **có một function g(x)** sao cho:
>
>
>
> **với mọi x, y thì |h(x, y)|** **đều nhỏ hơn g(x)** và quan trọng hơn là **tích phân của g(x)
> là xác định**. Khi đó TA CÓ THỂ ĐỔI CHỖ TÍCH PHÂN VÀ LIMIT:
>
>
>
> **lim y → y0 ∫-inf:inf h(x, y) dx = ∫-inf:inf lim y → y0 h(x, y)dx**
>
>
>
> Mình chỉ tạm hiểu có theorem này chứ ko thấy chứng minh.
>
>
>
> Thế thì cái ý chính là, áp dụng cái theorem trên với hàm h(x, y) cụ thể hơn:
>
>
>
> h(x, θ) = ∂/∂θ f(x, θ) | θ = θ0
>
>
>
> (Dĩ nhiên theo định nghĩa ta đã biết:
>
>
>
> ∂/∂θ f(x, θ) | θ = θ0 chính là **lim δ → 0 [f(x, θ0 + δ) - f(x, θ0] / δ )**
>
>
>
> thì ta có theorem (nhấn mạnh, ta chỉ là đang nhắc lại theorem 2.4.2 với hàm
> h(x, θ) = ∂/∂θ f(x, θ) | θ = θ0 thôi:
>
>
>
> Giả sử **tồn tại** **g(x, θ0)** và **hằng số δ0 > 0 (CHƯA HIỂU TẠI SAO)** sao cho:
>
>
>
> i) |[f(x, θ0 + δ) - f(x, θ0] / δ| ≤ g(x, θ0) với **mọi x** và **|δ| ≤ δ0** | cái này tương ứng với 
>
>
>
> điều kiện |h(x, y)| < g(x) với mọi x, y
>
>
>
> ii) ∫-inf:inf g(x, θ0) dx < inf | cái này tương ứng với điều kiện ∫-inf:inf g(x) dx < inf
>
>
>
> KHi đó ta có quyền **đổi chỗ tích phân và limit:**
>
>
>
> lim δ → 0 ∫-inf:inf { [f(x, θ0 + δ) - f(x, θ0] / δ } dx
>
>
>
> = ∫-inf:inf { lim δ → 0 [f(x, θ0 + δ) - f(x, θ0] / δ } dx
>
>
>
> Vế trái lim δ → 0 ∫-inf:inf { [f(x, θ0 + δ) - f(x, θ0] / δ } dx 
>
>
>
> tương ưng với lim y → y0 ∫-inf:inf h(x, y) dx, 
>
>
>
> thì nó chính là d/dθ ∫-inf:inf f(x, θ)dx | θ = θ0 
>
>
>
>
> Vế phải ∫-inf:inf { lim δ → 0 [f(x, θ0 + δ) - f(x, θ0] / δ } dx 
>
>
>
> tương ứng với ∫-inf:inf lim y → y0 h(x, y)dx
>
>
>
> thì nó chính là
>
>
>
> ∫-inf:inf [∂/∂θ f(x, θ) | θ = θ0] dx
>
>
>
> Do đó ta có:
>
>
>
> **d/dθ ∫-inf:inf f(x, θ)dx | θ = θ0 = ∫-inf:inf [∂/∂θ f(x, θ) | θ = θ0] dx**
>
>
>
> ====
>
>
>
> NÓI CHUNG KHÚC Ở TRÊN TẠM HIỂU NÓ NÓI VỀ THEOREM CHO PHÉP
> TA ĐỔI CHỖ TÍCH PHÂN VÀ LIMIT KHI THỎA ĐIÈU KIỆN CẦN THIẾT
>
>
>
> Và cái điều kiện i) gs cho rằng trông giống một thứ mà mình đã gặp trong 
> EE364A: LIPCHITZ condition.
>
>
>
> Đại khái, Lipschitz condituous là một..condition, rằng hàm số không có sự thay
> đổi độ dốc quá đột ngột, và nó thể hiện điều này bằng một cái bound của đạo
> hàm cấp 2: khi di chuyển từ x đến y thì đạo hàm cấp hai không được thay đổi
> quá nhanh: ||∇²f(x) - ∇²f(y)||2 ≤ L||x - y||2 với L là constant nào đó.
>
>
>
> ====
>
>
>
> Quay lại đây, đại ý là cái theorem đó nó nói về / áp dụng cho một điểm θ0 mà
> ở đó hàm f khả vi. Vậy nên với mọi θ mà f khả vi thì ta đều có cái này.
>
>
>
> Dẫn tới với mọi θ sao cho f(x, θ) khả vi tại θ, ta có 
>
>
>
> [ d/dθ ∫-inf:inf f(x, θ)dx | θ = θ ] = ∫-inf:inf [∂/∂θ f(x, θ) | θ = θ] dx
>
>
>
> Hay  **d/dθ ∫-inf:inf f(x, θ)dx = ∫-inf:inf [∂/∂θ f(x, θ) dx**
>
> Ở ĐAY CÓ CHỖ CHƯA HIỂU LÀ TẠI
> SAO PHẢI CÓ MỘT  GIỚI HẠN |δ| ≤ δ0

<br>

<a id="node-brxodwp"></a>

##### Theorem 2.4.3 — mean value theorem condition
<sub>Định lý 2.4.3 — điều kiện từ định lý giá trị trung bình</sub>

<p align="center"><kbd><img src="assets/iyzwwqv9lhn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/pjv1rfboc88.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là mit 1801 đã học về mean value theorem, đại ý của nó là độ
> dốc trung bình giữa hai điểm a, b sẽ bằng độ dốc của hàm số tại một
> điểm nào đó trong đạon a, b.
>
>
>
> Áp dụng vào đây, ta có thể làm cho điều kiện i tương đương với:
>
>
>
> Điều kiện i là (tồn tại g(x, θ0) sao cho với mọi x và |δ| ≤ δ0: thì:
>
>
>
> |[f(x, θ0 + δ) - f(x, θ0] / δ| ≤ g(x, θ0)
>
>
>
> Thế thì vế trái chính là độ dóc trung bình của f tại a = (x, θ0) và b = (x, 
> θ0 + δ)
>
>
>
> Nên ta có thể thay nó bằng độ dốc tại một điểm nào đó giữa hai điểm này:
>
>
>
> Thể hiện điểm nào đó đó bởi (x, θ0 + δ*(x)), tại sao lại là θ0 + δ*(x), vì
> cái điểm ở giữa (x, θ0) và (x, θ0 + δ) mà độ dốc bằng độ dốc trung bình
> của hai điểm này sẽ có dạng (x, θ0 + gì đó) và cái yếu tố "gì đó" ở đây
> không cố định mà sẽ phụ thuộc x.
>
>
>
> và độ dốc (theo phương θ) của f tại đó:
>
>
>
> ∂/∂θ f(x, θ) | θ = θ0 + δ*(x) 
>
>
>
> Ta sẽ cần điều kiện δ*(x) ≤ δ0 vì yêu cầu là mọi |δ| đều ≤ δ0 nên δ*(x) cũng
> phải thỏa
>
>
>
> Vậy điều kiện i có thể thay thế bằng:
>
>
>
> | ∂/∂θ f(x, θ) | θ = θ0 + δ*(x) | ≤ g(x, θ0) 
>
>
>
> mà nêú đạt θ' = θ0 + δ*(x) với |δ*(x)| ≤  δ0 ⇔ |θ' - θ0| = |δ*(x)| ≤ δ0 
>
>
>
> thì cái trên ⇔ | ∂/∂θ f(x, θ) | θ = θ' | ≤ g(x, θ0) với |θ' - θ0| ≤ δ0
>
>
>
> Do đó mới nói nếu tồn tại g(x, θ) sao cho thỏa cái điều kiện tương đương
> với i vừa rồi, và điều kiện ii, thì ta sẽ có quyền đổi chỗ tích phân và đạo hàm
>
>
>
>
> ====
>
>
>
> Và đơn giản Hệ quả 2.4.4 là nói lại cái vừa rôi, rằng nếu f(x, θ) khả vi tại 
> θ và tồn tại g(x, θ) sao cho | ∂/∂θ f(x, θ) | θ = θ' | ≤ g(x, θ0) với |θ' - θ0| ≤ δ0
> và điều kiện ii) của Theorem 2.4.3: ∫-inf:inf g dx < inf thì Theorem 2.4.3 sẽ
> thỏa
>
>
>
> VÀ NÓI CHUNG CẢ HAI THEOREM ĐỀU NÓI VỀ ĐIỀU KIỆN NÀO ĐÓ
> VỀ TÍNH ĐỒNG ĐỀU CỦA HÀM SỐ PHẢI ĐƯỢC GIỚI HẠN (Ý LÀ
> NÓ PHẢI NẰM TRONG KHUON KHỔ CHO PHÉP NÀO ĐÓ VỀ TÍNH 
> ĐỒNG ĐỀU) ĐỂ CHO PHÉP TÍCH PHÂN VÀ ĐẠO HÀM CÓ THỂ ĐỔI CHỖ

<br>

<a id="node-hpuoadp"></a>

###### Example 2.4.4 — differentiating E[Xⁿ] under integral
<sub>Ví dụ 2.4.4 — đạo hàm E[Xⁿ] dưới dấu tích phân</sub>

<p align="center"><kbd><img src="assets/x6no4oo0uc.png" width="80%"></kbd></p>

> [!NOTE]
> Nói chung là một ví dụ áp dụng mấy cái định lí vừa rồi, cụ thể là ta sẽ 
> tính đạo hàm của EX^n, với X ~ Expo(λ) để rồi bài toán này cần đạo
> hàm của một tích phân. Và ta sẽ đưa đạo hàm vào tích phân và biện
> minh điều này bằng cách chỉ ra rằng ta có thể thỏa hai điều kiện
> của theorem hồi nãy,
>
>
>
> Thử xem tại sao có kết quả 2.4.6:
>
>
>
> Bài toán là tính d/dλ EX^n, tức là đạo hàm theo λ của n'th moment của
> X ~ Expo(λ). Với expo mình đã biết pdf của nó là (1/λ) e^-x/λ (nhớ lại
> việc khai triển pdf của Expo ta sẽ dùng story của nó: Thời gian chờ
> nhận email đầu tiên, với số email nhận trong khoảng thời gian t sẽ
> là một rv N ~ Pois(λt). Từ đó ta xây dựng cdf của T = P(T ≤ t) = 1 - P(T > t)
> = 1 - P(N = 0) và áp dụng pmf của Pois(λ) vào sẽ giúp ta có cdf của T, 
> lấy đạo hàm ta sẽ có pdf)
>
>
>
> Thế thì áp dụng LOTUS: EX^n = ∫-inf:inf x^n fX(x)dx với domain của pdf
> expo là (0, inf) nên EX^n = **∫0:inf x^n (1/λ) e^-x/λ dx**
>
>
>
> Ta tính: d/dλ ∫0:inf x^n (1/λ) e^-x/λ dx
>
>
>
> = ∫0:inf d/dλ [x^n (1/λ) e^-x/λ] dx
>
>
>
> = ∫0:inf x^n d/dλ [ (1/λ) e^-x/λ] dx (1)
>
>
>
> Tính d/dλ [ (1/λ) e^-x/λ] = d/dλ [ (e^-x/λ) / λ) ]: 
>
>
>
> Dùng quotient rule: (u/v)' = u'v - v'u/v)
>
>
>
> Bản chất cũng chỉ là product rule: 
>
>
>
> (uz)' = u'z + uz' 
>
>
>
> với z(x) = 1/v(x) = v(x)^-1 ⇨ z'(x) = d/dv z . d/dx v = -v^-2v' = -v'/v²
>
>
>
> ⇨ (u/v)' = u'/v + u (-v'/v²) = **(u'v - uv')/v²**
>
>
>
> ⇨ d/dλ [ (e^-x/λ) / λ) ] = { d/dλ e^(-x/λ) . λ  -  e^(-x/λ) d/dλ [λ] } / λ²
>
>
>
> =  { d/d(-x/λ) e^(-x/λ) . d/dλ (-x/λ) . λ  -  e^(-x/λ) . 1 } / λ²
>
>
>
> =  { e^(-x/λ) . -x d/dλ (1/λ) . λ  -  e^(-x/λ) } / λ²
>
>
>
> =  { e^(-x/λ) . -x (-1/λ²) . λ  -  e^(-x/λ) } / λ²
>
>
>
> =  { e^(-x/λ) . x (1/λ)  -  e^(-x/λ) } / λ²
>
>
>
> =  { e^(-x/λ) [ (x/λ)  -  1] } / λ²
>
>
>
> =   (1/ λ²) [ (x/λ)  -  1] e^(-x/λ) 
>
>
>
> Do đó (1) = ∫0:inf x^n (1/ λ²) [ (x/λ)  -  1] e^(-x/λ) ] dx 
>
>
>
> = ∫0:inf [ x^n (1/ λ²) (x/λ) e^(-x/λ)  -  x^n (1/ λ²) 1 e^(-x/λ) ] dx 
>
>
>
> = ∫0:inf [ x^n (1/ λ²) (x/λ) e^(-x/λ) ] dx  - ∫0:inf [ x^n (1/ λ²) e^(-x/λ) ] dx 
>
>
>
> = (1/ λ²) ∫0:inf [ x^n+1 (1/λ) e^(-x/λ) ] dx  - (1/ λ) ∫0:inf [ x^n (1/λ)e^(-x/λ) ] dx 
>
>
>
> = **EX^(n+1) / λ²  -  EX^n/ λ**
>
> Bây giờ để biện minh thì ta cần chứng minh gì?
>
>
>
> Theo theorem vừa nãy ta cần chứng mình:
>
>
>
> 1)  | ∂/∂θ f(x, θ) | θ = θ' | ≤ g(x, θ0) với |θ' - θ0| ≤ δ0
>
>
>
> Ở đây f chính là **x^n (1/λ) e^-x/λ** (integrant của tích phân)
>
>
>
> Thế thì ∂/∂λ [ x^n (1/λ) e^-x/λ ] như vừa tính =
>
>
>
> x^n  ∂/∂λ [ (1/λ) e^-x/λ ]  = x^n (1/ λ²) [ (x/λ)  -  1] e^(-x/λ)
>
>
>
> = **[ x^n e^(-x/λ) / λ²] [ (x/λ)  -  1]
>
>
>
> ⇨** | ∂/∂λ [ x^n (1/λ) e^-x/λ ] |
>
>
>
> = | [ x^n e^(-x/λ) / λ²] [ (x/λ)  -  1] | = [ x^n e^(-x/λ) / λ²] | [ (x/λ)  -  1] |  (vì cái cục trước đó dương cả
> rồi)≤ [ x^n e^(-x/λ) / λ²] [ (x/λ)  +  1]  |
>
>
>
> CHƯA HIỂU TẠI SAO
>
>
>
> QUAY LẠI SAU. NHƯNG NÓI CHUNG LÀ CHO THẤY THỎA HAI
> CONDITIONS DO ĐÓ BIỆN MINH ĐƯỢC CHO CÁCH LÀM ĐỔI CHỖ
> TÍCH PHÂN VÀ ĐẠO HÀM
>
> QUAY LẠI SAU

<br>

<a id="node-m94jjdl"></a>

###### Example 2.4.4 — recurrence formula for higher moments
<sub>Ví dụ 2.4.4 — công thức đệ quy tính momen bậc cao</sub>

<p align="center"><kbd><img src="assets/767vpgnjte.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là kết quả vừa rồi
>
>
>
> d/dλ EX^n = EX^(n+1) / λ²  -  EX^n/ λ
>
>
>
> ⇔ EX^(n+1) / λ² =  EX^n/ λ + d/dλ EX^n
>
>
>
> giúp ta có công thức để tính moment bậc cao hơn từ moment bậc trước đó
> của expo
>
>
>
> Và tính chất này cũng xuất hiện ở một số distribyution khác ví dụ N(μ ,1)

<br>

<a id="node-f1srg8g"></a>

###### Example 2.4.5 — interchange justification for standard normal
<sub>Ví dụ 2.4.5 — biện minh đổi chỗ cho phân phối chuẩn</sub>

<p align="center"><kbd><img src="assets/ohbesy9wzhh.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU.
>
>
>
> CƠ BẢN LÀ BIỆN MINH ĐỐI VỚI N(0, 1) THÌ TA CŨNG CÓ THỂ ĐỔI CHỖ
> TÍCH PHÂN VÀ ĐẠO HÀM
>
> QUAY LẠI SAU

<br>

<a id="node-nu0vtkw"></a>

###### Integrating under integral — overview
<sub>Tích phân dưới dấu tích phân — tổng quan</sub>

<p align="center"><kbd><img src="assets/e3duc8q5y1q.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-xsgavig"></a>

###### Differentiating sums — motivation and geometric distribution setup
<sub>Đạo hàm dưới dấu tổng — động lực và thiết lập phân phối hình học</sub>

<p align="center"><kbd><img src="assets/jd0tsl0926.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/t7x8ujqst2i.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là biện minh cho việc đổi chỗ giữa Σ và tích phân, xuát hiện nhiều
> khi ta làm việc vói  discrete rv
>
>
>
> CHÚ Ý RẰNG, CÁI VIỆC BIỆN MINH CHỈ CẦN KHI ĐANG XÉT TỔNG VÔ
> HẠN HẠNG TỬ (Σx=0:inf) CÒN VỚI TỔNG HỮU HẠN THÌ KHỎI CẦN,
> LUÔN LUÔN CÓ THỂ ĐỔI CHỖ ĐƯỢC
>
>
>
> Thế thì đầu tiên ta gặp lại Geometric distribution. Còn nhớ trong stat110
> r.v ~ Geom(θ) có story là số lần fail cho đến khi success lần đầu trong
> bối cảnh là chuỗi vô tận các Bern(θ) trial 
>
>
>
> Và nó có hai dạng là theo convention có hoặc không có tính lần success.
>
>
>
> Thử lập luận ra pmf của nó từ story này. Trong sách này theo convention ko 
> tính success vào. 
>
>
>
> Thử tìm P(X = x), dễ thấy x sẽ chỉ có possible value rời rạc 0,1,.....(nếu không 
> tính success) hoặc (1,2....nếu có tính success)
>
>
>
> Để cho dễ ví dụ x = 5
>
>
>
> (X = 5) sẽ có nghĩa là có 5 lần fail trước khi success. Như vậy nó chính là chuỗi
> kết quả của các Bern(p) trial có dạng: FFFFFS
>
>
>
> ⇨ (X = 5) = {s ∈ Ω: s có dạng FFFFFS}
>
>
>
> và nó chính là intersection của các set sau:
>
>
>
> {s ∈ Ω: s có dạng F...}, và cũng chính là ("trial thứ nhất ra F")
>
>
>
> {s ∈ Ω: s có dạng *F...}, và cũng chính là ("trial thứ hai ra F")
>
>
>
> {s ∈ Ω: s có dạng **F...}, và cũng chính là ("trial thứ ba ra F")
>
>
>
> {s ∈ Ω: s có dạng ***F...}, và cũng chính là ("trial thứ tư ra F")
>
>
>
> {s ∈ Ω: s có dạng ****F...}, và cũng chính là ("trial thứ năm ra F")
>
>
>
> {s ∈ Ω: s có dạng *****S}, và cũng chính là ("trial thứ sau ra S")
>
>
>
> Mà các Bern(p) trial độc lập nên các set trên cũng độc lập
>
>
>
> ⇨ P intersection  = tích các P
>
>
>
> Vậy P(X = 5) = P[{s ∈ Ω: s có dạng F...} ∩ {s ∈ Ω: s có dạng *****S}]
>
>
>
> = P({s ∈ Ω: s có dạng F...})*...*P({s ∈ Ω: s có dạng *****S})
>
>
>
> = P("trial thứ nhất ra F")*...*P("trial thứ năm ra F")*P("trial thứ sau ra S")
>
>
>
> Mà P("trial thứ nhất ra F") thì cũng bằng P("trial ra F") vì các trial độc lập nên
> thứ mấy không quan trọng. Tương tự với mấy cái kia
>
>
>
> = (1-θ)(1-θ)(1-θ)(1-θ)(1-θ) θ = (1-θ)^5θ  
>
>
>
> Khái quát lên ta có **P(X = x) = θ(1-θ)^x**
>
> Rồi ông nói Σx θ(1 - θ)^x = 1, cái này đơn giản chỉ là vì tính valid của pmf
>
>
>
> Thế thì **giả sử có thể biện minh cho đạo hàm của tổng bằng tổng đạo hàm**
>
>
>
> khi đó ta sẽ tính ra d/dθ Σx θ(1 - θ)^x, và dùng sự thật vốn dĩ cái này sẽ bằng 0
> vì  đã nói ở trên cái tổng này bằng 1, từ đó ta có công thức 2.4.10. Thử làm lại
>
>
>
> d/dθ Σx θ(1 - θ)^x = Σx d/dθ [ θ(1 - θ)^x ]
>
>
>
> = Σx [ (d/dθ θ) (1 - θ)^x + θ d/dθ (1 - θ)^x ] | product rule
>
>
>
> = Σx [ (1) (1 - θ)^x + θ d/d(1 - θ) (1 - θ)^x . d/dθ (1 - θ)  | chain rule
>
>
>
> = Σx [(1 - θ)^x + θ x(1 - θ)^(x-1) (-1) ]
>
>
>
> = Σx [(1 - θ)^x - θ x(1 - θ)^(x-1) ]
>
>
>
> = Σx [ (θ/θ) (1 - θ)^x - θ x(1 - θ)^(x-1) ]
>
>
>
> = Σx (θ/θ) (1 - θ)^x - Σx θ x(1 - θ)^(x-1) 
>
>
>
> = **(1/θ) Σx θ(1 - θ)^x - [1/(1 - θ)] Σx θx(1 - θ)^x** 
>
>
>
> Như đã nói cái này sẽ bằng 0: 
>
>
>
> (1/θ) Σx θ(1 - θ)^x - [1/(1 - θ)] Σx θx(1 - θ)^x = 0
>
>
>
> Mà Σx θ(1 - θ)^x chính là 1 vì đây là tổng giá trị của pmf trên
> mọi possible value của X.
>
>
>
> Và Σx θx(1 - θ)^x = Σx x θ(1 - θ)^x chính là EX:
>
>
>
> ⇨ Ta có: (1/θ) 1 - [1/(1 - θ)] EX = 0
>
>
>
> ⇔ 1/θ - EX/(1 - θ) = 0 ⇨ **EX = (1 - θ) / θ**

<br>

<a id="node-njwmqfu"></a>

###### Differentiating sums — statement of uniform convergence theorem
<sub>Đạo hàm dưới dấu tổng — phát biểu định lý hội tụ đều</sub>

<p align="center"><kbd><img src="assets/6pkipnbdjg.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem này sẽ cho phép biện minh việc có thể đổi chỗ giữa dấu tích
> phân và Σ
>
>
>
> Đại khái là điều kiện là tổng Σx=0:inf h(θ,x) converge với mọi θ nằm trong
> khoảng số thực (a, b) đồng thời i) h(θ, x) liên tục tại θ với mỗi x.
>
>
>
> và ii) Σ ∂/∂θ h(θ, x) converge uniformly trên mọi closed bounded
> sub-interval of (a, b)
>
>
>
> CHƯA HIỂU

<br>

<a id="node-g9asefx"></a>

###### Differentiating sums — verification for geometric distribution
<sub>Đạo hàm dưới dấu tổng — kiểm tra điều kiện cho phân phối hình học</sub>

<p align="center"><kbd><img src="assets/ie7hhb4q05.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mkt70eks6ih.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nj0slrjj7x.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9q0k2ddkni.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là để biện minh cho việc đổi chỗ tích phân và Σ khi ta tính
> Expectation của Geometric distribution hồi nãy. thì theo theorem này, 
> ta cần phải cho thấy nó thỏa i) ∂/∂θ h(θ, x) liên tục với mội x và ii) 
> Σx=0:inf ∂/∂θ h(θ, x) hội tụ uniformly ... (khúc này chưa hiểu)
>
>
>
> Theo kết quả hồi nãy ta đã có: Với h = θ(1 - θ)^x
>
>
>
> ⇨ ∂/∂θ h(θ, x) = (θ/θ) (1 - θ)^x - Σx θ x(1 - θ)^(x-1)
>
>
>
> Xét tổng Sn(θ) = Σx=0:n [(1 - θ)^x - θx(1 - θ)^(x - 1)]
>
>
>
> Đây là cái ta cần chứng minh nó hội tụ uniformly gì đó
>
>
>
> = Σx=0:n (1 - θ)^x - Σx=0:n θx(1 - θ)^(x - 1)
>
>
>
> Áp dụng công thức partial Σ của geometric series:
>
>
>
> Σk=1:n t^(k-1) = (1 - t^n) / (1 - t)
>
>
>
> Cũng là:
>
>
>
> Σk=0:n-1 t^k = (1 - t^n) / (1 - t)
>
>
>
> ⇨ **Σk=0:n y^k = (1 - y^(n+1)) / (1 - y) (1)**
>
>
>
> Áp dụng vào hạng tử thứ 1 Σx=0:n (1 - θ)^x
>
>
>
> = (1 - y^(n+1)) / (1 - y) với y = (1 - θ), k = x
>
>
>
> = (1 - (1 - θ)^(n+1)) / (1 - (1 - θ))
>
>
>
> = **(1 - (1 - θ)^(n+1)) / θ**
>
>
>
> Và hạng tử thứ 2 Σx=0:n θx(1 - θ)^(x - 1)
>
>
>
> = θ Σx=0:n x(1 - θ)^(x - 1) 
>
>
>
> = θ Σx=0:n x(1 - θ)^(x - 1)
>
>
>
> = θ Σx=0:n - ∂/∂θ (1 - θ)^x | vì ∂/∂θ (1 - θ)^x = x(1 - θ)^(x - 1) 
>
>
>
> = - θ Σx=0:n ∂/∂θ (1 - θ)^x
>
>
>
> Ở đây là tổng hữu hạn, nên ta được quyền đưa dấu đạo hàm ra ngoài
>
>
>
> = - θ d/dθ Σx=0:n (1 - θ)^x | Đưa ra ngoài thì chuyển thành kí hiệu đạo hàm
>
>
>
> Lí do là vì: Ở bên trong, thì (1 - θ)^x là hàm của θ và x. Nên đạo hàm 
> của nó đối với θ là đạo hàm partial derivative. Còn xét cả cái tổng, thì
> nó không còn là hàm theo x nữa, mà chỉ còn là hàm theo θ. Nên chỉ cần
> kí hiệu đạo hàm
>
>
>
> = - θ d/dθ Σk=0:n y^k  với y = (1 - θ), k = x
>
>
>
> = - θ d/dθ (1 - y^(n+1)) / (1 - y) | Áp dụng (1)
>
>
>
> = - θ d/dθ (1 - (1 - θ)^(n+1)) / (1 - (1 - θ)) 
>
>
>
> = - θ d/dθ (1 - (1 - θ)^(n+1)) / θ
>
>
>
> = **- θ d/dθ [ (1 - (1 - θ)^(n+1)) / θ] 
>
>
>
> Tính cái đạo hàm này: d/dθ [ (1 - (1 - θ)^(n+1)) / θ]** 
>
>
>
> Có thể dùng quotient rule, ko khó nên bỏ qua khỏi tự làm điKết quả Σx=0:n θx(1 - θ)^(x-1)  = ...
>
>
>
> Và **Sn(θ) = (n + 1)(1 - θ)^n
>
>
>
> KHÚC NÀY MỚI QUAN TRỌNG ĐÂY:
>
>
>
> RẤT DỄ ĐỂ THẤY NẾU 0 < θ < 1 thì 1 - θ cũng vậy, nên khi n → inf thì 
> (n + 1)(1 - θ)^n sẽ → 0
>
>
>
> VÀ DÙ theta θ bằng bao nhiêu trong khoảng (0,1) thì lim n → inf Sn(θ)
> đều bằng 0 
>
>
>
> DO ĐÓ, Ở ĐÂY TA CÓ Sn(θ) LIÊN TỤC, VÀ CONVERGENCE IS UNIFORM
> TRONG ĐOẠN (0, 1) (LÀ CLOSED BOUNDED INTERVAL)
>
>
>
> Vậy nó thỏa theorem trên từ đó biện minh cho việc hoán đổi.**

<br>


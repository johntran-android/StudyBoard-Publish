# Lec 5 P2: Forward Automatic Differentiation Via Dua Numbers

📊 **Progress:** `22` Notes | `23` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**22 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Introduction: Differentiation methods** · Mở đầu: Các phương pháp tính đạo hàm |
| 1 | [Differentiation methods — motivation: concept of automatic differentiation](#node-za51kve)<br><sub>Phương pháp đạo hàm — động lực: khái niệm vi phân tự động</sub> |
| 2 | [Differentiation methods — comparison: symbolic differentiation](#node-8iycbio)<br><sub>Phương pháp đạo hàm — so sánh: đạo hàm ký hiệu</sub> |
| 3 | [Differentiation methods — comparison: finite difference method](#node-6a5hhyh)<br><sub>Phương pháp đạo hàm — so sánh: phương pháp sai phân hữu hạn</sub> |
| | **Babylonian square root algorithm** · Thuật toán tính căn bậc hai Babylon |
| 4 | [Babylonian algorithm — definition: iterative square root algorithm](#node-95is36z)<br><sub>Thuật toán Babylon — định nghĩa: thuật toán lặp tính căn bậc hai</sub> |
| 5 | [Babylonian algorithm — example: differentiation with ForwardDiff](#node-fzybqnv)<br><sub>Thuật toán Babylon — ví dụ: tính đạo hàm với ForwardDiff</sub> |
| 6 | [Babylonian algorithm — verification: accuracy of square root evaluation](#node-5xsqb5n)<br><sub>Thuật toán Babylon — kiểm tra: độ chính xác khi tính căn bậc hai</sub> |
| 7 | [Babylonian algorithm — convergence: behavior across iterations](#node-x9bv6wo)<br><sub>Thuật toán Babylon — sự hội tụ: hành vi qua các bước lặp</sub> |
| | **Minimal forward AD via Julia operator overloading** · Cài đặt vi phân tự động tiến qua nạp chồng toán tử trong Julia |
| 8 | [Julia forward AD — definition: type for value-derivative pairs](#node-nodabc4)<br><sub>Autodiff tiến trong Julia — định nghĩa: kiểu dữ liệu lưu cặp giá trị và đạo hàm</sub> |
| 9 | [Julia forward AD — implementation (1/4): addition operator overloading](#node-2905d0b)<br><sub>Autodiff tiến trong Julia — cài đặt (1/4): nạp chồng toán tử cộng</sub> |
| 10 | [Julia forward AD — example: evaluation of addition operator](#node-8ntia8s)<br><sub>Autodiff tiến trong Julia — ví dụ: đánh giá phép cộng trên kiểu mới</sub> |
| 11 | [Julia forward AD — implementation (2/4): division operator with quotient rule](#node-vynds7i)<br><sub>Autodiff tiến trong Julia — cài đặt (2/4): nạp chồng toán tử chia theo quy tắc đạo hàm</sub> |
| 12 | [Julia forward AD — implementation (3/4): conversion and promotion rules](#node-2y8m9tt)<br><sub>Autodiff tiến trong Julia — cài đặt (3/4): quy tắc chuyển đổi và nâng kiểu</sub> |
| 13 | [Julia forward AD — implementation (4/4): differentiating Babylonian function](#node-f7sb90a)<br><sub>Autodiff tiến trong Julia — cài đặt (4/4): tính đạo hàm hàm Babylon</sub> |
| | **Line-by-line algorithmic differentiation** · Vi phân từng dòng lệnh của thuật toán |
| 14 | [Algorithmic differentiation — convergence: convergence of derivative approximation](#node-h05vccf)<br><sub>Vi phân thuật toán — sự hội tụ: sự hội tụ của xấp xỉ đạo hàm</sub> |
| 15 | [Algorithmic differentiation — meaning: iterations as rational function compositions](#node-d7f05m2)<br><sub>Vi phân thuật toán — Ý nghĩa: các bước lặp dưới dạng hàm hữu tỉ</sub> |
| 16 | [Algorithmic differentiation — meaning: rational function derivative approximation](#node-j0vywj4)<br><sub>Vi phân thuật toán — Ý nghĩa: xấp xỉ đạo hàm bằng hàm hữu tỉ</sub> |
| 17 | [Algorithmic differentiation — method: explicit line-by-line code differentiation](#node-1heia2k)<br><sub>Vi phân thuật toán — cách làm: đạo hàm hiện thức từng dòng mã nguồn</sub> |
| 18 | [Algorithmic differentiation — verification: evaluating line-by-line derivative at π](#node-kw6cnc1)<br><sub>Vi phân thuật toán — kiểm tra: đánh giá đạo hàm từng dòng tại π</sub> |
| | **Dual numbers and forward differentiation theory** · Số dual và lý thuyết vi phân tự động chiều tiến |
| 19 | [Dual numbers — concept: operator overloading and local gradients](#node-p3jb9d5)<br><sub>Số dual — khái niệm: nạp chồng toán tử và gradient cục bộ</sub> |
| 20 | [Dual numbers — definition: dual numbers a + bε and arithmetic](#node-s7kvchg)<br><sub>Số dual — định nghĩa: số dual a + bε và các phép toán</sub> |
| 21 | [Dual numbers — example: symbolic dual number quotient](#node-evhcnoa)<br><sub>Số dual — ví dụ: phép chia số dual dạng biểu thức ký hiệu</sub> |
| 22 | [Dual numbers — meaning: dual numbers as first-order Taylor expansions](#node-dx1ck3l)<br><sub>Số dual — Ý nghĩa: số dual như khai triển Taylor bậc nhất</sub> |

---

<a id="node-h44i1rr"></a>

> [!NOTE]
> LEC 5 P2: FORWARD AUTOMATIC
> DIFFERENTIATION VIA DUA NUMBERS

<br>

<a id="node-za51kve"></a>

## Differentiation methods — motivation: concept of automatic differentiation
<sub>Phương pháp đạo hàm — động lực: khái niệm vi phân tự động</sub>

<p align="center"><kbd><img src="assets/0x7fb1l2joh9.png" width="80%"></kbd></p>

<br>

<a id="node-8iycbio"></a>

### Differentiation methods — comparison: symbolic differentiation
<sub>Phương pháp đạo hàm — so sánh: đạo hàm ký hiệu</sub>

<p align="center"><kbd><img src="assets/vinz563miln.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs nói automatic differentiation ko phải là cái này, nơi mà ta
> dựa vào bảng các công thức tính đạo hàm để tính

<br>

<a id="node-6a5hhyh"></a>

#### Differentiation methods — comparison: finite difference method
<sub>Phương pháp đạo hàm — so sánh: phương pháp sai phân hữu hạn</sub>

<p align="center"><kbd><img src="assets/p0k13z1eq6.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là ta có thể kiểm tra bằng numerical gradient, có thể có các 
> cách làm khác nhau như đã biết.
>
>
>
> Tuy nhiên câu hỏi luôn là, nên lấy Δx như thế nào. Tất nhiên ta muốn
> Δx rất nhỏ, nhưng nhỏ quá thì sẽ gây lỗi (catastrophic cancellation)
>
>
>
> Và trong bài trước gs Steve đã nói về good rule of thumb cho cái này
> (Cái biểu đồ error giảm dần khi Δx nhỏ dần nhưng nhỏ quá thì nó
> lại tăng vọt lên)

**🔗 See also:** [Error analysis — observation: non-monotonic V-shaped error curve](./lec_3_part_2_finite_difference_approximations.md#node-hcfn8zf)

<br>

<a id="node-95is36z"></a>

##### Babylonian algorithm — definition: iterative square root algorithm
<sub>Thuật toán Babylon — định nghĩa: thuật toán lặp tính căn bậc hai</sub>

<p align="center"><kbd><img src="assets/oi36nspwpx.png" width="80%"></kbd></p>

> [!NOTE]
> gs lấy ví dụ về cái algoritm cổ đại này Babylonian square root: Thuật
> toán là ta sẽ đi tìm √x. Bằng cách tính t = (1+x)/2  và sau đó chạy vòng
> lặp liên tục tính và gán t = (t + x/t)/2 thì dần dần t sẽ → √x
>
>
>
> trong hình là define hàm Babylonian nhận vào x là con số cần tính căn
> bậc hai, và N là số vòng lặp, default = 10

<br>

<a id="node-fzybqnv"></a>

###### Babylonian algorithm — example: differentiation with ForwardDiff
<sub>Thuật toán Babylon — ví dụ: tính đạo hàm với ForwardDiff</sub>

<p align="center"><kbd><img src="assets/wvgmdd364g.png" width="80%"></kbd></p>

> [!NOTE]
> Gs dùng ForwardDiff.derivative(Babylonian, 2) và tính 1/2 √2
> ra chung kết quả.
>
>
>
> Là sao nhỉ, gs chưa giải thích

<br>

<a id="node-5xsqb5n"></a>

###### Babylonian algorithm — verification: accuracy of square root evaluation
<sub>Thuật toán Babylon — kiểm tra: độ chính xác khi tính căn bậc hai</sub>

<p align="center"><kbd><img src="assets/hpqytgcslmf.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là check thì có vẻ cái hàm Babylonian làm tốt
> nó tính ra √2 cùng đáp án với hàm square root

<br>

<a id="node-x9bv6wo"></a>

###### Babylonian algorithm — convergence: behavior across iterations
<sub>Thuật toán Babylon — sự hội tụ: hành vi qua các bước lặp</sub>

<p align="center"><kbd><img src="assets/fkvnhvxwpqj.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là cái hình này gs muốn ta hiểu rằng đúng là cái Babylonian
> algorithm work, vì với các iteration khác nhau, thì dần dần đồ thị của
> số (một hàm số định nghĩa bởi việc chạy Babylonian với số vòng
> lặp khác nhau). Thì thấy khi càng nhiều vòng lặp thì hàm số nó càng
> trở nên giống hàm bậc hai.

<br>

<a id="node-nodabc4"></a>

###### Julia forward AD — definition: type for value-derivative pairs
<sub>Autodiff tiến trong Julia — định nghĩa: kiểu dữ liệu lưu cặp giá trị và đạo hàm</sub>

<p align="center"><kbd><img src="assets/ifg9ybs7xpm.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì mục tiêu là ta sẽ xây dựng hàm đạo hàm của Babylonian.
>
>
>
> Thế thì như đã nói, "hàm" Babylonian đang ráng làm cái việc của
> hàm f(x) = √x.
>
>
>
> Vậy thì ta dù biết rằng f'(x) = -1/√x. Đó là (symbolic) derivative.
>
>
>
> Gs cho rằng ta sẽ ko cần cái này, và cũng ko tính đạo hàm theo
> kiểu finite difference luôn. 
>
>
>
> Cụ thể ta sẽ chỉ cần 9 dòng code để làm.
>
>
>
> 3 Dòng đầu tiên gs define một Julia type (kiểu như class),
>
>
>
> Và nó đơn giản chỉ là đại diện cho MỘT CẶP SỐ, ví dụ như
> dùng nó để tạo cặp số (1,2)
>
>
>
> Ví dụ như trong java mình tạo class có 2 field để chứa 2 số vậy
> và mục đích là để một số chứa giá trị của hàm số, một số chứa
> giá trị của đạo hàm

<br>

<a id="node-2905d0b"></a>

###### Julia forward AD — implementation (1/4): addition operator overloading
<sub>Autodiff tiến trong Julia — cài đặt (1/4): nạp chồng toán tử cộng</sub>

<p align="center"><kbd><img src="assets/0vaua71nabm9.png" width="80%"></kbd></p>

> [!NOTE]
> 5 dòng tiếp theo là gs kiểu như yêu cầu Julia cho phép định nghĩa
> lại  phép cộng và chia giữa hai cặp số
>
>
>
> Thì với định nghĩa phép cộng đại khái giống như nói rằng:
>
>
>
> Khi tao cộng hai cái D object thì giá trị hàm số kết qủa sẽ là tổng
> của hai giá trị hàm số (con số thứ nhất của mỗi D)
>
>
>
> Và giá trị đạo hàm cũng là tổng hai giá trị đạo hàm (con số thứ 2)
>
>
>
> Nhìn kĩ: + (x::D, y::D) = D(x.f **.+** yf)  thì **.+ chính là
> elementwise cộng hai vector x.f và y.f**
>
>
>
> mà x.f[1], y.f[1] chính là con số thứ 1 của mỗi cặp, như đã nói sẽ
> thể hiện gía trị hàm số. Còn x.f[2], y.f[2] sẽ là số thứ hai thể hiện
> giá trị đạo hàm
>
>
>
> như vậy mình hình dung rằng tí nữa, khi "forward" mà nó  CỘNG
> HAI NODE LẠI, thì ĐẠO HÀM CỦA CŨNG LÀ TỔNG ĐẠO HÀM

<br>

<a id="node-8ntia8s"></a>

###### Julia forward AD — example: evaluation of addition operator
<sub>Autodiff tiến trong Julia — ví dụ: đánh giá phép cộng trên kiểu mới</sub>

<p align="center"><kbd><img src="assets/ibpksdiek18.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ cộng D(2,3) với D(3,4)

<br>

<a id="node-vynds7i"></a>

###### Julia forward AD — implementation (2/4): division operator with quotient rule
<sub>Autodiff tiến trong Julia — cài đặt (2/4): nạp chồng toán tử chia theo quy tắc đạo hàm</sub>

<p align="center"><kbd><img src="assets/dmplt7nok29.png" width="80%"></kbd></p>

> [!NOTE]
> tương tự với phép chia.
>
>
>
> Với phép chia, thì khi con số thứ nhất (tức giá trị hàm số) 
> của kết quả thì dĩ nhiên là lấy số thứ nhất của x (x.f[1]) chia
> số thứ nhất của y (y.f[1])
>
>
>
> Nhưng đạo hàm thì theo quotiont rule ta biết (u/v)' = (u'v - v'u)/v²
> nên nó sẽ lấy (x.f[2]*y.f[1] - x.f[1]*y.f[2]) / y.f[1])²

<br>

<a id="node-2y8m9tt"></a>

###### Julia forward AD — implementation (3/4): conversion and promotion rules
<sub>Autodiff tiến trong Julia — cài đặt (3/4): quy tắc chuyển đổi và nâng kiểu</sub>

<p align="center"><kbd><img src="assets/5mo9gotnxwb.png" width="80%"></kbd></p>

> [!NOTE]
> Hai dòng convert.. với promote.. đơn giản là đặt ra rule cho Julia
> rằng khi nó nó gặp số thực thì tự động chuyển nó thành D object
> với giá trị thứ 2 cho bằng 0.
>
>
>
> Còn dòng promote thì bảo Julia là khi nó thấy yêu cầu cộng một
> D với một con số, thì tự động hiểu rằng kết quả sẽ được nâng
> thành D (nâng như thế nào thì được định nghĩa bởi dòng convert)

<br>

<a id="node-f7sb90a"></a>

###### Julia forward AD — implementation (4/4): differentiating Babylonian function
<sub>Autodiff tiến trong Julia — cài đặt (4/4): tính đạo hàm hàm Babylon</sub>

<p align="center"><kbd><img src="assets/04dmjiyy5p78.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì cái hay là, dù không cần chỉnh sửa gì cái hàm Babylonian lúc nãy
> thì bây giờ gọi nó với input là một D object, có giá trị của số thứ nhất là x,
> giá trị của số thứ hai là 1.
>
>
>
> Tại sao số thứ 2 là 1 gs sẽ giải thích sau
>
>
>
> Thì kết qủa cho thấy nó tính ra giá trị f(x) |x= 49 = √49 đúng là 7 và quan
> trọng là f'(x) |x = 49 đúng là = 1/2√x | x=49 = 0.0714...
>
>
>
> f(x) = √x = x^1/2 → f'(x) = 1/2x^(-1/2) = 1/2√x

<br>

<a id="node-h05vccf"></a>

###### Algorithmic differentiation — convergence: convergence of derivative approximation
<sub>Vi phân thuật toán — sự hội tụ: sự hội tụ của xấp xỉ đạo hàm</sub>

<p align="center"><kbd><img src="assets/zxzyjegtb8.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là tương tự, biểu đồ cho thấy với các iterative thì hàm đạo
> hàm do thuật toán babylonian cũng ngày càng giống đồ thị của hàm
> 1/2√x (chưa hiểu lắm nhưng đại ý là minh họa rằng thuật toán work
> ok)

<br>

<a id="node-d7f05m2"></a>

###### Algorithmic differentiation — meaning: iterations as rational function compositions
<sub>Vi phân thuật toán — Ý nghĩa: các bước lặp dưới dạng hàm hữu tỉ</sub>

<p align="center"><kbd><img src="assets/vlm2up7ylgd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/v67kwr1cdkh.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là, như ta còn nhớ, thuật toán Babylonian về cơ bản là
> bắt đầu với t = (1+x)/2
>
>
>
> Sau đó nó cứ lặp đi lặp lại việc tính trung bình của t và x/t:
>
>
>
> ⇨ t2 = [(1+x)/2 + x/[(1+x)/2]]/2
>
>
>
> = [(1+x)/2 + 2x/(1+x)]/2
>
>
>
> = (1+x)/4 + x/(1+x)
>
>
>
> = (1+x)²/4(1+x) + 4x/4(1+x)
>
>
>
> = [(1+x)² + 4x] / 4(1+x)
>
>
>
> = [(1+x)²/4 + x] / (1+x)
>
>
>
> = **[x + (1+x)²/4] / (1+x)
>
>
>
> Tương tự t2 = ...
>
>
>
> Để rồi khi chạy tới iteration thứ 5 thì cơ bản là nó đang dùng
> cái hàm số dài ngoằng trong hình là hàm đa thức bậc 16
> chia cho một đa thức bậc 15
>
>
>
> Và cái đồ thị vừa rồi cho thấy rằng cái hàm số dài ngoằng
> này có thể đóng vai trò approximate cho hàm f(x) = √x**

<br>

<a id="node-j0vywj4"></a>

###### Algorithmic differentiation — meaning: rational function derivative approximation
<sub>Vi phân thuật toán — Ý nghĩa: xấp xỉ đạo hàm bằng hàm hữu tỉ</sub>

<p align="center"><kbd><img src="assets/rwckrz2m8e.png" width="80%"></kbd></p>

> [!NOTE]
> tương tự, tại step 5 của Babylonian algorithm về cơ bản là nó
> đang tính cái hàm đa thức dài ngoài này để tính derivative
> để rồi có thể thấy nó có thể approx cho hàm 1/2√x

<br>

<a id="node-1heia2k"></a>

###### Algorithmic differentiation — method: explicit line-by-line code differentiation
<sub>Vi phân thuật toán — cách làm: đạo hàm hiện thức từng dòng mã nguồn</sub>

<p align="center"><kbd><img src="assets/oaw742tgxgm.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs nói ông muốn ta xem kiểu như hồi xưa người ta tính
> derivative như thế nào.
>
>
>
> Ta mới xem hàm dBabylonian (hiểu nôm na là nó tính đạo hàm của "
> hàm Babylonian" (again, mình hiểu hàm Babylonian là một iterative
> algorithm nhưng đương nhiên bản thân nó vẫn là một function (vì nó
> nhận vào input và trả ra output)
>
>
>
> Thế thì có thể thấy, đoạn code trong function về cơ bản là thuật toán
> Babilonian, nhưng có thêm t', mà t' = 1/2 chính là dt/dx = d/dx (1+x)/2,
> tức là  derivative của cái line trước đó, tức là dt/dx
>
>
>
> Tương tự cái dòng t' = (t' + (....) cũng vậy, ko khó để thấy nó là dt/dx với
> t = (t+x/t)/2
>
>
>
> Thế thì ý gs muốn ta hiểu rằng, bằng cách này (tính derivative của mỗi
> line) , mà sau khi chạy algoritm thì nó sẽ cho ta derivative của cái
> function define bởi algorithm này mà ta hoàn toàn ko dùng analytic
> (symbolic) hay finite difference

<br>

<a id="node-kw6cnc1"></a>

###### Algorithmic differentiation — verification: evaluating line-by-line derivative at π
<sub>Vi phân thuật toán — kiểm tra: đánh giá đạo hàm từng dòng tại π</sub>

<p align="center"><kbd><img src="assets/mj9ym5c4z8.png" width="80%"></kbd></p>

> [!NOTE]
> Kết quả có thể thấy là nó tính khá đúng khi dBabylonian(π) = ra xấp
> xỉ kết qủa của hàm 1/2√π  (again, nhắc lại rằng "hàm" Babylonian(x)
> đang xấp xỉ hàm f(x) = √x, và dBabylonian(x) đang xấp xỉ hàm f'(x) = 1/2√x)

<br>

<a id="node-p3jb9d5"></a>

###### Dual numbers — concept: operator overloading and local gradients
<sub>Số dual — khái niệm: nạp chồng toán tử và gradient cục bộ</sub>

<p align="center"><kbd><img src="assets/rq55gng741o.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói là về cơ bản ta kiểu như (overload) là cụm từ đã ta được
> học lần đầu trong Algorithm For Optimization Chapter 2 có nghĩa
> đại khái là ta yêu cầu máy tính cho ta định nghĩa lại các operation
> cơ bản để trong đó ta đặt ra các quy tắc tính đạo hàm của các
> operation đó
>
>
>
> Ví dụ như lúc nãy, khi ta define lại phép + cũng như / thì ta kiểu
> như dạy cho máy tính là "à, nếu chia hai Dual object thì mày cái số
> đầu thì mày kết quả là phép chia của số đầu của hai Dual và đó là
> giá trị của function mà ta chia hai Dual, còn số sau thì mày lấy
> theo rule này (quotient rule) đó sẽ là derivative của cái hàm (chính
> là cái mà mình gọi là local gradient)
>
>
>
> Ví dụ input là hai Dual u và v ⇨ và ta tính u/v thì nó sẽ cho ra  môt
> Dual có số thứ nhất, tức real part là số thứ nhất của u / số thứ
> nhất của v: u[1]/v[1], để rồi nó chính là giá trị của u/v
>
>
>
> Còn số thứ hai, sẽ theo rule, = [u[2]v[1] - u[1]v[2])/v[1]² thì chính
> là mang giá trị của (u/v)'
>
>
>
> ⇨ từ [u value, u' value] và [v value, v' value] → [u value / v value,
> (u/v)' value]
>
>
>
> hay nói vầy cho dễ nè:
>
>
>
> [u value, du(x)/dx value] và [v value, dv(x)/dx value] → [u value / v
> value, d(u(x)/v(x))/dx value]
>
>
>
> Để rồi, khi máy tính nó tính toán các basic operation thì nó đã 
> được hướng dẫn để tính luôn các derivative

<br>

<a id="node-s7kvchg"></a>

###### Dual numbers — definition: dual numbers a + bε and arithmetic
<sub>Số dual — định nghĩa: số dual a + bε và các phép toán</sub>

<p align="center"><kbd><img src="assets/wcjqhzphsk.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs nó rằng thay vì dùng D(a,b) (tức dưới dạng một cặp số
> dual numbers)  ta có thể thể hiện nó ở dạng a + bε (đây là điều đã
> học trong Alg4Opt) với quy ước ε²  = 0.
>
>
>
> Để rồi cái này trông hao hao như số phức a + bi với i² theo quy
> ước = -1
>
>
>
> Và từ đó ta ĐỊNH NGHĨA RA CÁC RULE ĐỂ CỘNG TRỪ NHÂN
> CHIA HAI SỐ DUAL NÀY
>
>
>
> Và trong sách Alg4Opt mình cũng đã biết rằng khi pass dual number
> này vào hàm smooth bất kì thì ta sẽ có thể có cả giá trị hàm số lẫn
> giá trị đạo hàm của hàm số, mà trong sách đó ta đã thấy nó xuất
> phát từ Taylor series
>
>
>
> Vậy ở đây, các rule này chính là tương ứng với việc ta define lại để
> máy tính nó biết các luật chơi khi gặp các operation đối với các dual
> number này.
>
>
>
> Cụ thể khi (a + bε) +/- (c + dε) = (a +/- b) + (b +/- d) ε thì b +/- d chính
> là Σ rule của tính đạo hàm
>
>
>
> tương tự (bc + ad) ε chính là product rule
>
>
>
> và (bc - ad)/c² chính là quotient rule.

<br>

<a id="node-evhcnoa"></a>

###### Dual numbers — example: symbolic dual number quotient
<sub>Số dual — ví dụ: phép chia số dual dạng biểu thức ký hiệu</sub>

<p align="center"><kbd><img src="assets/97qkrctkb5.png" width="80%"></kbd></p>

> [!NOTE]
> có thể thấy gs minh họa (à ông nói trong Julia ta có thể dùng
> symbolic  tức là thay vì dùng các giá trị hữu hình thì có thể dùng
> symbol, đại khái là vậy để thấy khi chia (a + bε) cho (c + d =ε) thì kết
> quả là a/c + (bc-ad)/c² ε)

<br>

<a id="node-dx1ck3l"></a>

###### Dual numbers — meaning: dual numbers as first-order Taylor expansions
<sub>Số dual — Ý nghĩa: số dual như khai triển Taylor bậc nhất</sub>

<p align="center"><kbd><img src="assets/538gmkw6uzo.png" width="80%"></kbd></p>

> [!NOTE]
> ở đây gs nói ta có thể dạy hoc Julia khi nhân lệnh in một Dual 
> thì in nó ra ở dạng a + bε
>
>
>
> 1 + 2 ε có thể được nhìn nhận là first order expansion của x²
> gần x = 1. Là sao?

<br>


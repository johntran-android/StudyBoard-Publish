# Lec 6: Exponential & Log

📊 **Progress:** `36` Notes | `37` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**37 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 37 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Exponential functions** · Hàm số mũ |
| 1 | [Exponential function — properties of exponents](#node-kbhjr3b)<br><sub>Hàm số mũ — các tính chất của số mũ</sub> |
| 2 | [Exponential function — definition for real exponents](#node-pf46txp)<br><sub>Hàm số mũ — định nghĩa cho số mũ thực</sub> |
| 3 | [Exponential function — graph of y = 2^x](#node-w0cx6ro)<br><sub>Hàm số mũ — đồ thị hàm số y = 2^x</sub> |
| | **Derivative of a^x and the constant M(a)** · Đạo hàm của a^x và hằng số M(a) |
| 4 | [Derivative of a^x — definition of difference quotient](#node-73ivwrx)<br><sub>Đạo hàm của a^x — thiết lập tỉ số sai phân theo định nghĩa</sub> |
| 5 | [Derivative of a^x — factoring the numerator](#node-vd74w5u)<br><sub>Đạo hàm của a^x — phân tích tử số</sub> |
| 6 | [Derivative of a^x — factoring out a^x from limit](#node-o0sdhj3)<br><sub>Đạo hàm của a^x — đưa thừa số a^x ra ngoài giới hạn</sub> |
| 7 | [Derivative of a^x — definition of M(a)](#node-2tazxr4)<br><sub>Đạo hàm của a^x — định nghĩa hàm hằng M(a)</sub> |
| 8 | [Derivative of a^x — slope at x = 0](#node-zzkytl4)<br><sub>Đạo hàm của a^x — hệ số góc tại x = 0</sub> |
| 9 | [Derivative of a^x — example of base a = 2](#node-ohqubjt)<br><sub>Đạo hàm của a^x — ví dụ với cơ số a = 2</sub> |
| 10 | [Derivative of a^x — comparison with trigonometric derivatives](#node-c5xhgb6)<br><sub>Đạo hàm của a^x — so sánh với đạo hàm hàm lượng giác</sub> |
| | **Definition of e and derivative of e^x** · Định nghĩa số e và đạo hàm của e^x |
| 11 | [Base e — definition such that M(e) = 1](#node-hgqiv48)<br><sub>Cơ số e — định nghĩa số e sao cho M(e) = 1</sub> |
| 12 | [Base e — derivative formula d/dx e^x = e^x](#node-7qa1r74)<br><sub>Cơ số e — công thức đạo hàm d/dx e^x = e^x</sub> |
| 13 | [Base e — existence proof (1/3): horizontal scaling](#node-5lyl0s4)<br><sub>Cơ số e — chứng minh tồn tại (1/3): co giãn hoành độ</sub> |
| 14 | [Base e — existence proof (2/3): geometric effect on slope](#node-25mhzqv)<br><sub>Cơ số e — chứng minh tồn tại (2/3): ảnh hưởng hình học lên độ dốc</sub> |
| 15 | [Base e — existence proof (3/3): choosing k for M(e) = 1](#node-6r1jfjm)<br><sub>Cơ số e — chứng minh tồn tại (3/3): chọn k để M(e) = 1</sub> |
| | **Natural logarithm and its derivative** · Logarit tự nhiên và đạo hàm của nó |
| 16 | [Natural logarithm — definition as inverse of e^x](#node-vij3xci)<br><sub>Logarit tự nhiên — định nghĩa là hàm ngược của e^x</sub> |
| 17 | [Natural logarithm — basic properties](#node-nd6jxr2)<br><sub>Logarit tự nhiên — các tính chất cơ bản</sub> |
| 18 | [Natural logarithm — symmetry of graphs across y = x](#node-cm2geyj)<br><sub>Logarit tự nhiên — tính đối xứng của đồ thị qua y = x</sub> |
| 19 | [Natural logarithm — derivative (1/2): implicit differentiation setup](#node-3ooa9qb)<br><sub>Logarit tự nhiên — đạo hàm (1/2): thiết lập đạo hàm ẩn</sub> |
| 20 | [Natural logarithm — derivative (2/2): obtaining d/dx ln(x) = 1/x](#node-rdsvdjj)<br><sub>Logarit tự nhiên — đạo hàm (2/2): thu được d/dx ln(x) = 1/x</sub> |
| | **Derivative of a^x via base e** · Đạo hàm của a^x qua cơ số e |
| 21 | [Derivative of a^x (base e) — returning to general base](#node-c65wxzw)<br><sub>Đạo hàm của a^x (cơ số e) — quay lại bài toán cơ số tổng quát</sub> |
| 22 | [Derivative of a^x (base e) — rewriting a^x in base e](#node-dnntmux)<br><sub>Đạo hàm của a^x (cơ số e) — viết lại a^x qua cơ số e</sub> |
| 23 | [Derivative of a^x (base e) — applying chain rule](#node-x5ul21g)<br><sub>Đạo hàm của a^x (cơ số e) — áp dụng quy tắc chuỗi</sub> |
| 24 | [Derivative of a^x (base e) — result and identifying M(a) = ln(a)](#node-qt9plpa)<br><sub>Đạo hàm của a^x (cơ số e) — kết quả và xác định M(a) = ln(a)</sub> |
| 25 | [Derivative of a^x (base e) — natural emergence of base e](#node-qylh9jo)<br><sub>Đạo hàm của a^x (cơ số e) — sự xuất hiện tự nhiên của cơ số e</sub> |
| | **Logarithmic differentiation** · Phương pháp đạo hàm logarit |
| 26 | [Logarithmic differentiation — derivation of (ln u)' = u'/u](#node-ube5up2)<br><sub>Đạo hàm logarit — chứng minh công thức (ln u)' = u'/u</sub> |
| 27 | [Logarithmic differentiation — alternative proof for d/dx a^x](#node-mg56n5m)<br><sub>Đạo hàm logarit — cách chứng minh thứ hai cho d/dx a^x</sub> |
| 28 | [Logarithmic differentiation — board overview](#node-7gjde7f)<br><sub>Đạo hàm logarit — tổng hợp trên bảng</sub> |
| | **Derivative of x^x** · Đạo hàm của x^x |
| 29 | [Derivative of x^x — differentiation of moving exponent](#node-05g9wjk)<br><sub>Đạo hàm của x^x — lấy đạo hàm với số mũ biến thiên</sub> |
| 30 | [Derivative of x^x — final formula](#node-rkusah0)<br><sub>Đạo hàm của x^x — công thức kết quả</sub> |
| | **Limit definition of e** · Định nghĩa số e qua giới hạn |
| 31 | [Limit definition of e — step 1: taking natural log](#node-ss85h2o)<br><sub>Định nghĩa số e qua giới hạn — bước 1: lấy logarit tự nhiên</sub> |
| 32 | [Limit definition of e — step 2: substitution with ∆x](#node-3cjklx7)<br><sub>Định nghĩa số e qua giới hạn — bước 2: đổi biến với ∆x</sub> |
| 33 | [Limit definition of e — step 3: forming difference quotient](#node-djbopqo)<br><sub>Định nghĩa số e qua giới hạn — bước 3: đưa về tỉ số sai phân</sub> |
| 34 | [Limit definition of e — step 4: recognizing derivative at x = 1](#node-drhcw2k)<br><sub>Định nghĩa số e qua giới hạn — bước 4: nhận diện đạo hàm tại x = 1</sub> |
| 35 | [Limit definition of e — step 5: evaluating limit of log](#node-hddfgy2)<br><sub>Định nghĩa số e qua giới hạn — bước 5: tính giới hạn của logarit</sub> |
| 36 | [Limit definition of e — step 6: exponentiating to obtain e](#node-km5iq4l)<br><sub>Định nghĩa số e qua giới hạn — bước 6: lấy hàm mũ thu được e</sub> |
| 37 | [Limit definition of e — numerical approximation of e](#node-kv5d2nd)<br><sub>Định nghĩa số e qua giới hạn — tính xấp xỉ giá trị số e</sub> |

</details>

---

<a id="node-pn80kq0"></a>

<br>

<a id="node-kbhjr3b"></a>

## Exponential function — properties of exponents
<sub>Hàm số mũ — các tính chất của số mũ</sub>

<p align="center"><kbd><img src="assets/ttr9dkwn0n.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên gs nói lại một số tính chất của **Exponential**
> function: Như **a^(x1+x2) = a^x1*a^x2** và (**a^x1)^x2 = a^x1x2**

<br>

<a id="node-pf46txp"></a>

### Exponential function — definition for real exponents
<sub>Hàm số mũ — định nghĩa cho số mũ thực</sub>

<p align="center"><kbd><img src="assets/p4bc18jkpr.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là theo định nghĩa **a^m/n** là **căn bậc n của a^m**. Và a^x sẽ
> được định nghĩa v**ới mọi x** (**vô tỉ** hoặc **hữu tỉ**) bằng cách **lấp
> đầy các khoảng trống** (giữa các a^ hữu tỉ) **nhờ tính chất liên tục**

<br>

<a id="node-w0cx6ro"></a>

#### Exponential function — graph of y = 2^x
<sub>Hàm số mũ — đồ thị hàm số y = 2^x</sub>

<p align="center"><kbd><img src="assets/2t9a1kidj5m.png" width="80%"></kbd></p>

> [!NOTE]
> Đồ thị của hàm y = 2^x

<br>

<a id="node-73ivwrx"></a>

##### Derivative of a^x — definition of difference quotient
<sub>Đạo hàm của a^x — thiết lập tỉ số sai phân theo định nghĩa</sub>

<p align="center"><kbd><img src="assets/fi0lziajaoi.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì cái ta quan tâm dĩ nhiên là **derivative của a^x** kí hiệu là
> **(d/dx) a^x.**
>
>
>
> Theo **định nghĩa của derivative**, dĩ nhiên đó là **limit** của **delta_f /
> delta_x**  khi **delta_x -> 0**.
>
>
>
> Và **delta_f = f(x+delta) - f(x)** = **a^(x+delta_x) - a^x**

<br>

<a id="node-vd74w5u"></a>

###### Derivative of a^x — factoring the numerator
<sub>Đạo hàm của a^x — phân tích tử số</sub>

<p align="center"><kbd><img src="assets/m2xji1jmwrt.png" width="80%"></kbd></p>

> [!NOTE]
> Tại đây ta sẽ **dùng tính chất a^(x+y) = a^x*a^y** và
> do đó **a^(x+delta_x) = a^x*a^delta_x**
>
>
>
> Để triển khai **tử số** thành **a^x*(a^delta_x - 1)**

<br>

<a id="node-o0sdhj3"></a>

###### Derivative of a^x — factoring out a^x from limit
<sub>Đạo hàm của a^x — đưa thừa số a^x ra ngoài giới hạn</sub>

<p align="center"><kbd><img src="assets/ol8xnlargfi.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, đại khái là **trong bối cảnh này**, tuy **x là variable**, nhưng ở
> đây, **x là đại lượng fixed**. Còn **delta_x mới moving -> 0**. Do đó, **a^x**
> là constant. Và vì vậy có thể **đưa ra ngoài limit**

<br>

<a id="node-2tazxr4"></a>

###### Derivative of a^x — definition of M(a)
<sub>Đạo hàm của a^x — định nghĩa hàm hằng M(a)</sub>

<p align="center"><kbd><img src="assets/tnt2ng29w5o.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy nếu đặt **M(a)** là limit delta_x->0 của **(a^delta_x - 1) / delta_x**
> thì **d/dx a^x = M(a) a^x** và cái ta **cần tìm chỉ là M(a)**

<br>

<a id="node-zzkytl4"></a>

###### Derivative of a^x — slope at x = 0
<sub>Đạo hàm của a^x — hệ số góc tại x = 0</sub>

<p align="center"><kbd><img src="assets/e86yxtnoqh5.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì **gắn x = 0** vào, ta **sẽ có derivative của a^x tại x = 0.** Sẽ
> bằng **M(a)*a^0** = M(a).1 = **M(a)**
>
>
>
> Mà **d/dx a^x tại 0** đương nhiên **mang ý nghĩa** **độ dốc** của hàm
> số **tại x = 0.**
>
>
>
> Vậy **độ dốc của hàm a^x tại x = 0 là M(a)**

<br>

<a id="node-ohqubjt"></a>

###### Derivative of a^x — example of base a = 2
<sub>Đạo hàm của a^x — ví dụ với cơ số a = 2</sub>

<p align="center"><kbd><img src="assets/dvk6cx5fd9s.png" width="80%"></kbd></p>

> [!NOTE]
> Và cụ thể **với a = 2**, thì độ dốc của hàm **y = 2^x** tại
> **0 là M(2)
>
>
>
> (again, ta sẽ tìm function M(a) sau)**

<br>

<a id="node-c5xhgb6"></a>

###### Derivative of a^x — comparison with trigonometric derivatives
<sub>Đạo hàm của a^x — so sánh với đạo hàm hàm lượng giác</sub>

<p align="center"><kbd><img src="assets/ktth7hve2yc.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, đại khái là gs nói rằng ở đây ta cũng **sẽ thấy nó tương tự** 
> với khi ta **tính đạo hàm** của **hàm sin(x) và cos(x)**. Nhưng với sin(x)
> và cos(x), ta **có thể dùng ý nghĩa hình học** để chứng minh công
> thức của sin(x) và cos(x). Còn **ở đây thì khó hơn**

<br>

<a id="node-hgqiv48"></a>

###### Base e — definition such that M(e) = 1
<sub>Cơ số e — định nghĩa số e sao cho M(e) = 1</sub>

<p align="center"><kbd><img src="assets/5vzy79ggg2w.png" width="80%"></kbd></p>

> [!NOTE]
> **Câu hỏi là M(a) là gì?**
>
>
>
> Thế thì tới đây ta sẽ dùng một cái **trick** đó là ta sẽ **DEFINE e
> LÀ MỘT UNIQUE NUMHER SAO CHO  M(e) = 1**

**🔗 See also:** [Derivative of a^x (base e) — result and identifying M(a) = ln(a)](#node-qt9plpa)

<br>

<a id="node-7qa1r74"></a>

###### Base e — derivative formula d/dx e^x = e^x
<sub>Cơ số e — công thức đạo hàm d/dx e^x = e^x</sub>

<p align="center"><kbd><img src="assets/4npojz0a9i.png" width="80%"></kbd></p>

> [!NOTE]
> Và một khi đã **define e như vậy (để M(e) = 1)** thì **d/dx e^x** chính là
> bằng **e^x * M(e) = e^x*1 = e^x**.
>
>
>
> Và gs cho rằng **d/dx e^x = e^x** là **một công thức cực kì quan trọng**
>
>
>
> Và với e như vậy thì **d/dx e^x tại x = 0** sẽ có giá trị **bằng e^0 = 1**,
> tức là **độ dốc của hàm e^x tại 0 bằng 1**

<br>

<a id="node-5lyl0s4"></a>

###### Base e — existence proof (1/3): horizontal scaling
<sub>Cơ số e — chứng minh tồn tại (1/3): co giãn hoành độ</sub>

<p align="center"><kbd><img src="assets/tvi27hg4trs.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, gs cho rằng **ta sẽ biết e là gì ở cuối bài**. Nhưng trước
> tiên ta sẽ **chứng minh e tồn tại**.
>
>
>
> Quay lại **hàm f(x) = 2^x**. Và ta đã biết **f'(0) = M(2)**. Thế thì, khi ta
> **stretch** (kéo giãn) **x** bằng **factor k**.
>
>
>
> Thì **f(kx)** = **2^(kx)**, và áp dụng a^(m*n) = (a^m)^n, ta có nó = **(2^k)^x** 
>
>
>
> Đặt **b = 2^k** thì **f(kx) = b^x**

<br>

<a id="node-25mhzqv"></a>

###### Base e — existence proof (2/3): geometric effect on slope
<sub>Cơ số e — chứng minh tồn tại (2/3): ảnh hưởng hình học lên độ dốc</sub>

<p align="center"><kbd><img src="assets/562m8ff3ah4.png" width="80%"></kbd></p>

> [!NOTE]
> Và **việc stretching** kx có ý nghĩa là ta **kéo function theo trục x**, để
> rồi khi **k lớn, function sẽ bị bóp** lại **theo phương x**, và **khiến độ
> dốc tại 0 sẽ tăng lên**, **tiếp tuyến tại x=0 sẽ dốc lên thêm**

<br>

<a id="node-6r1jfjm"></a>

###### Base e — existence proof (3/3): choosing k for M(e) = 1
<sub>Cơ số e — chứng minh tồn tại (3/3): chọn k để M(e) = 1</sub>

<p align="center"><kbd><img src="assets/90hh07z82h.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, **(d/dx) b^x = (d/dx) f(kx)**, và theo chain rule ta biết nó sẽ bằng:
>
>
>
> **d f(kx) / d(kx)** * **d(kx) / dx** = **f'(kx) * k**
>
>
>
> Nên **slope tại x = 0** sẽ là f**'(0)*k** = **k*M(2)**
>
>
>
> Điều này **biện minh cho nhận định vừa rồi** rằng khi **ta stretch function
> với factor k** thì **độ dốc của tiếp tuyến tại 0 sẽ scale với factor k: k*M(2)**
>
>
>
> Vậy thì từ đó, **để tìm e**, **tức giá trị khiến M(e) = 1**, ta **chỉ cần cho M(b)
> = k*M(2) = 1** => **k = 1/M(2)**. Khi đó ta sẽ có b = e
>
>
>
> Tức là, điều này **chứng minh e tồn tạ**i, vì chỉ cần k như vậy là ta sẽ có
> b=e là cái khiến M(e) = 1

<br>

<a id="node-vij3xci"></a>

###### Natural logarithm — definition as inverse of e^x
<sub>Logarit tự nhiên — định nghĩa là hàm ngược của e^x</sub>

<p align="center"><kbd><img src="assets/wk4hpo3izak.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì để **gắn kết mọi thứ** lại, ta sẽ cần biết đến **NATURAL
> LOG**. kí hiệu là **ln**
>
>
>
> Và **w = ln(x)** là **inverse function của e^x**. Có nghĩa là nếu
> **y = e^x <=>  ln(y) = x**

<br>

<a id="node-nd6jxr2"></a>

###### Natural logarithm — basic properties
<sub>Logarit tự nhiên — các tính chất cơ bản</sub>

<p align="center"><kbd><img src="assets/zqj32uaqrs.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta nhớ lại **một số tính chất** của **ln**: l**n(x1x2) = ln(x1) + ln(x2)** 
>
>
>
> cũng như l**n(1) = 0** và **ln(e) = 1** (tương ứng với **e^0 = 1**, và **e^1 = e**)

<br>

<a id="node-cm2geyj"></a>

###### Natural logarithm — symmetry of graphs across y = x
<sub>Logarit tự nhiên — tính đối xứng của đồ thị qua y = x</sub>

<p align="center"><kbd><img src="assets/qiry3uyxr1.png" width="80%"></kbd></p>

> [!NOTE]
> **Đồ thị cũa e^x và ln(x)** là như vầy, như đã biết **để vẽ inverse function**
> ta sẽ **đổi chỗ x thành y và y thành x**, nên chúng sẽ đ**ối xứng nhau qua
> diagonal axis y = x**
>
>
>
> Và gs lưu ý rằng, **độ dốc của e^x tại 0** (tức x=0, y=1) là **bằng 1** và **của
> ln(x) cũng bằng 1**. (vì **tangent** của chúng **tại 1** c**ũng đối xứng nhau**
> qua y=x nên **chúng phải cùng có slope bằng 1**, điều này là có thể
> hiểu được

<br>

<a id="node-3ooa9qb"></a>

###### Natural logarithm — derivative (1/2): implicit differentiation setup
<sub>Logarit tự nhiên — đạo hàm (1/2): thiết lập đạo hàm ẩn</sub>

<p align="center"><kbd><img src="assets/af4lbgwtrmi.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì **để tìm derivative của ln(x)**, là inverse function của e^x. ta
> sẽ dùng **Implicit differentiation** đã học ở bài trước.
>
>
>
> Nhớ lại cái này, đại khái là **khi ta có một implicit function** thể hiện
> **bởi một equation**, ví dụ x^2+y^3 = 1 (equation này **ẩn chứa
> function y = f(x)**) thì **để tìm derivative của y**, **thay vì** ta **solve
> y từ equation** rồi **lấy derivative**, vốn có thể **phức tạp**.
>
>
>
> Ta có thể **"lấy d/dx của equation**, tức **apply d/dx operation vào
> hai vế** của equation. Sau đó ta có thể **solve cho ra y' dễ hơn.** 
>
>
>
> Trước tiên từ **w = ln(x)** ta suy ra **e^w = x**

<br>

<a id="node-rdsvdjj"></a>

###### Natural logarithm — derivative (2/2): obtaining d/dx ln(x) = 1/x
<sub>Logarit tự nhiên — đạo hàm (2/2): thu được d/dx ln(x) = 1/x</sub>

<p align="center"><kbd><img src="assets/m4vh4f2ctjp.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, **apply d/dx vào equation**. Vế phải là **(d/dx) x** cũng chính là 
> **dx/dx và bằng 1**. Vế trái là (d/dx) e^w. Dùng **chain rule** ta sẽ có:
>
>
>
> (d e^w / dw) * (dw / dx) 
>
>
>
> Thì d e^w / dw chính là e^w như ta đã rút ra từ phần trước
>
>
>
> Vậy dw / dx = 1 / e^w = **1 / x
>
>
>
> Vậy ta đã chứng minh d/dx ln(x) = 1/x**
>
> d/dx ln(x) = 1/x

<br>

<a id="node-c65wxzw"></a>

###### Derivative of a^x (base e) — returning to general base
<sub>Đạo hàm của a^x (cơ số e) — quay lại bài toán cơ số tổng quát</sub>

<p align="center"><kbd><img src="assets/evpdkf239xr.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ quay lại
> vấn đề **tìm d/dx a^x**

<br>

<a id="node-dnntmux"></a>

###### Derivative of a^x (base e) — rewriting a^x in base e
<sub>Đạo hàm của a^x (cơ số e) — viết lại a^x qua cơ số e</sub>

<p align="center"><kbd><img src="assets/a8w3hxcnmti.png" width="80%"></kbd></p>

> [!NOTE]
> Có **hai** phương pháp mà **gs cho là như nhau** thôi. Cách **1** là ta sẽ
> **chuyển sang base e**:
>
>
>
> Bằng cách **dùng e^ln(a)** thay cho **a**. Vì **e^ln(a) quả thật chính là a**
> theo định nghĩa của logarit.
>
>
>
> Nên **a^x** = [e^ln(a)]^x và dùng (a^n)^m = a^(nm) ta có [e^ln(a)]^x 
> = **e^[xln(a)]**

<br>

<a id="node-x5ul21g"></a>

###### Derivative of a^x (base e) — applying chain rule
<sub>Đạo hàm của a^x (cơ số e) — áp dụng quy tắc chuỗi</sub>

<p align="center"><kbd><img src="assets/18y2tz7x5xe.png" width="80%"></kbd></p>

> [!NOTE]
> Apply **implicit differentiation** vào **a^x = e^[xln(a)]** ta có:
>
>
>
> (d/dx) a^x = (d/dx) e^(xln(a))
>
>
>
> Đến đây gs cho rằng, bài toán **hoàn toàn tương tự** như khi ta 
> tính **(d/dx) e^3x** bằng chain rule ta sẽ được 
>
>
>
> d e^3x / d (3x) * d (3x) / dx = e^3x * 3 = **3 * e^3x**
>
>
>
> Thì ở đây tương tự, **ln(a) cũng là constant**, nên:
>
>
>
> (d/dx) e^(xln(a)) = **ln(a) * e^(xln(a))**

<br>

<a id="node-qt9plpa"></a>

###### Derivative of a^x (base e) — result and identifying M(a) = ln(a)
<sub>Đạo hàm của a^x (cơ số e) — kết quả và xác định M(a) = ln(a)</sub>

<p align="center"><kbd><img src="assets/ieks81k2xk.png" width="80%"></kbd></p>

> [!NOTE]
> Và vì e^xln(a) chính là a^x nên công thức của **(d/dx) a^x**
>
>
>
> (d/dx) e^(xln(a)) = ln(a) * e^(xln(a)) trở thành: 
>
>
>
> **(d/dx) a^x = ln(a) * a^x**
>
>
>
> Và như vậy, nhớ lại **lúc đầu tiên** khi **tìm cách tính (d/dx) a^x** 
> ta **ra kết quả là M(a) a^x** và ta bị kẹt vì không biết M(a) là gì
>
>
>
> Thì bây giờ với kết quả này ta đã biết **M(a) chính là ln(a)**
>
> Chúng minh d/dx a^x = ln(a) a^x theo
> cách CHUYỂN SANG BASE e

**🔗 See also:** [Base e — definition such that M(e) = 1](#node-hgqiv48)

<br>

<a id="node-qylh9jo"></a>

###### Derivative of a^x (base e) — natural emergence of base e
<sub>Đạo hàm của a^x (cơ số e) — sự xuất hiện tự nhiên của cơ số e</sub>

<p align="center"><kbd><img src="assets/np1iijx7d8r.png" width="80%"></kbd></p>

> [!NOTE]
> Và kết quả này ta thấy
>
>
>
> d/dx 2^x = ln(2) 2^x, d/dx 10^x = ln(10) 10^x
>
>
>
> Có nghĩa là **CHO DÙ TA ĐANG MUỐN TÍNH VỚI BASE GÌ, 2 HAY
> 10**. THÌ **NATURAL LOGARIT (BASE E) SẼ VẪN XUẤT HIỆN MỘT
> CÁCH TỰ NHIÊN** (ĐÓ CHÍNH LÀ LÍ DO NÓ CÓ TÊN NATURAL
> LOGARITHM)

<br>

<a id="node-ube5up2"></a>

###### Logarithmic differentiation — derivation of (ln u)' = u'/u
<sub>Đạo hàm logarit — chứng minh công thức (ln u)' = u'/u</sub>

<p align="center"><kbd><img src="assets/7w8d63r4v08.png" width="80%"></kbd></p>

> [!NOTE]
> Method thứ 2, đó là dùng cái gọi là **LOGARITHMIC DIFFERENTIATION**
>
>
>
> Đại khái là **có khi ta khó tính (d/dx) u**, nhưng **tính (d/dx) ln(u)** thì sẽ 
> **dễ hơn**.
>
>
>
> Dựa vào **chain rule** d ln(u) / dx = **d ln(u) / du** * d**u / dx** 
>
>
>
> Và **dln(u)/du** thì hồi nãy dùng implicit differentiation ta đã biết là bằng **1/u**

<br>

<a id="node-mg56n5m"></a>

###### Logarithmic differentiation — alternative proof for d/dx a^x
<sub>Đạo hàm logarit — cách chứng minh thứ hai cho d/dx a^x</sub>

<p align="center"><kbd><img src="assets/sx72ebapca.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó (ln u)' tức **(d/dx) ln(u)** chính là **u' / u**
>
>
>
> Thế thì dựa vào đó ta sẽ tính **(d/dx) a^x**:
>
>
>
> Bằng cách **cho u = a^x** và lấy **ln hai vế** ta có **ln(u) = ln[a^x]** và cái
> này chính là **x ln(a)** vì tính chất của logarithm
>
>
>
> Và áp dụng **implicit differentiation** (**lấy d/dx hai vế**) ta sẽ có:
>
>
>
> **(d/dx) ln(u)** = (**d/dx) xln(a)**.
>
>
>
> Mà **vế trái chính là ln'(u)**, và nó bằng **u'/u** ở trên.
>
>
>
> **Vế phải** **không cần dùng chain rule** vì nó **chỉ là d/dx của c*x** với
> **c = ln(a)**. Nên đương nhiên sẽ là c*1 = **c**
>
>
>
> Vậy ta có u'/u = ln(a) => **u' = ln(a)*u**
>
>
>
> Vậy thay u bằng a^x, ta có lại **d/dx a^x = ln(a) a^x** kết quả
> giống như method 1
>
> Chúng minh d/dx a^x = ln(a) a^x theo
> LOGARITHMIC DIFFERENTIATION

<br>

<a id="node-7gjde7f"></a>

###### Logarithmic differentiation — board overview
<sub>Đạo hàm logarit — tổng hợp trên bảng</sub>

<p align="center"><kbd><img src="assets/gft4nqp6f4.png" width="80%"></kbd></p>

<br>

<a id="node-05g9wjk"></a>

###### Derivative of x^x — differentiation of moving exponent
<sub>Đạo hàm của x^x — lấy đạo hàm với số mũ biến thiên</sub>

<p align="center"><kbd><img src="assets/f490nqekhjv.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo gs sẽ **làm một ví dụ** gọi là "**moving exponents**" (ý là
> **cơ số không fixed** nữa mà **cũng là variable**: v = **x^x**)
>
>
>
> Gs cho biết **có thể giải bằng cả hai cách**, nhưng ta sẽ **dùng cách 2
> logarithmic differentiation**.
>
>
>
> Thế thì từ **v = x^x**, nó sẽ tương đương **ln(v) = xln(x)** (cái này không
> có gì khó hiểu, chỉ là apply ln() hai vế)
>
>
>
> Sau đó **dùng implicit differentiation** 
>
>
>
> **(d/dx) ln(v) = (d/dx) (x*ln(x))**
>
>
>
> Thì **vế phải** cần phải dùng **product rule:** **(uv)' = u'v  +uv**':
>
>
>
> vế phải = ln(x) + x (1/x) = **ln(x) + 1** (vì **d/dx ln(x) ta đã biết = 1/x**)
>
>
>
> Còn vế trái **(d/dx) ln(v)** ta đã chứng minh nó là **v'/v**
>
>
>
> Vậy **v'/v = 1 + ln(x) => v = v(1+ln(x)) =x^x*(1+ln(x))**

<br>

<a id="node-rkusah0"></a>

###### Derivative of x^x — final formula
<sub>Đạo hàm của x^x — công thức kết quả</sub>

<p align="center"><kbd><img src="assets/l20uewpolxb.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có kết quả:
>
>
>
> **d(x^x)/dx = x^x*(1 + ln(x))**

<br>

<a id="node-ss85h2o"></a>

###### Limit definition of e — step 1: taking natural log
<sub>Định nghĩa số e qua giới hạn — bước 1: lấy logarit tự nhiên</sub>

<p align="center"><kbd><img src="assets/ojryu7sezzs.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, tìm limit của (1+1/n)^n tại infinity
>
>
>
> Bài toán này, đại khái gs nói là vì **trong limit là một "cái" có
> moving exponent** (ý nói (..)^n) nên **sẽ hữu ích** nếu ta **dùng**
> **logarithm** để làm
>
>
>
> Do đó ta sẽ **lấy ln()** của nó (1+1/n)^n, để bằng **n*ln(1+1/n)**

<br>

<a id="node-3cjklx7"></a>

###### Limit definition of e — step 2: substitution with ∆x
<sub>Định nghĩa số e qua giới hạn — bước 2: đổi biến với ∆x</sub>

<p align="center"><kbd><img src="assets/ve30bb0f50a.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp đặt **∆x** = **1/n** => n = 1/∆x thì khi **n -> inf**, **∆x -> 0**
>
>
>
> Viết lại **n*ln(1+1/n)** thành **(1/∆x) ln(1+∆x)**

<br>

<a id="node-djbopqo"></a>

###### Limit definition of e — step 3: forming difference quotient
<sub>Định nghĩa số e qua giới hạn — bước 3: đưa về tỉ số sai phân</sub>

<p align="center"><kbd><img src="assets/nvu9cl6auce.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ thực hiện **một hành động nhỏ**, đó là **trừ đi 0 (= ln(1))**
> đương nhiên **không thay đổi gì bài toán**
>
>
>
> Nhưng quan trọng là khi đó ta sẽ **thấy bài toán trở thành một thứ
> mà ta sẽ nhận ra:**  **lim** ∆**x->0 của [ln(1+∆x) - ln(1)] / ∆x**
>
>
>
> Thì cái này chính là **định nghĩa của derivative** của function **ln()**
> tại **x = 1**

<br>

<a id="node-drhcw2k"></a>

###### Limit definition of e — step 4: recognizing derivative at x = 1
<sub>Định nghĩa số e qua giới hạn — bước 4: nhận diện đạo hàm tại x = 1</sub>

<p align="center"><kbd><img src="assets/w3lgru8x6i.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Chính xác là vậy. Nó chính là **(d/dx) ln(x) evaluated tại x=1**

<br>

<a id="node-hddfgy2"></a>

###### Limit definition of e — step 5: evaluating limit of log
<sub>Định nghĩa số e qua giới hạn — bước 5: tính giới hạn của logarit</sub>

<p align="center"><kbd><img src="assets/zkddl281s2.png" width="80%"></kbd></p>

> [!NOTE]
> Và **(ln(x))'** thì ta biết rồi, **bằng 1/x** vậy **kết quả là = 1/1 = 1**. 
>
>
>
> Như vậy **limit của ln [ (1+1/n)^n ] khi n -> infinity chính là bằng 1**

<br>

<a id="node-km5iq4l"></a>

###### Limit definition of e — step 6: exponentiating to obtain e
<sub>Định nghĩa số e qua giới hạn — bước 6: lấy hàm mũ thu được e</sub>

<p align="center"><kbd><img src="assets/o7x9ogrkxpi.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì phải chú ý rằng, cái kết quả 1 vừa rồi là **lim của ln [(1+1/n)^n]** 
> (limit của log)Và **limit của log** bằng **log của limit**:
>
>
>
> **ln lim ( ln [(1+1/n)^n] ) = lim ln [(1+1/n)^n]**
>
>
>
> Do đó: 
>
>
>
> **apply e^()** hai vế ta có:
>
>
>
> lim [(1+1/n)^n] = e^{lim ln [(1+1/n)^n]} và = e^1 = e
>
>
>
> Vậy kết qủa **lim [(1+1/n)^n] = e**

<br>

<a id="node-kv5d2nd"></a>

###### Limit definition of e — numerical approximation of e
<sub>Định nghĩa số e qua giới hạn — tính xấp xỉ giá trị số e</sub>

<p align="center"><kbd><img src="assets/vai9y6v81zr.png" width="80%"></kbd></p>

> [!NOTE]
> Và đại khái là kết quả này cho ta một cách để tính ra giá
> trị của e, ví dụ (1+1/100)^100 có thể coi như xấp xỉ e

<br>


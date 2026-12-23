# Lec 5: Implicit Differentiaion

📊 **Progress:** `29` Notes | `30` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**29 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 29 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Power rule for rational exponents** · Quy tắc lũy thừa cho số mũ hữu tỉ |
| 1 | [Rational power rule — motivation and setup](#node-i186me0)<br><sub>Đạo hàm lũy thừa hữu tỉ — động lực và thiết lập</sub> |
| 2 | [Rational power rule — proof (1/5): differentiating both sides](#node-gkqja76)<br><sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (1/5): lấy đạo hàm hai vế</sub> |
| 3 | [Rational power rule — proof (2/5): applying chain rule](#node-82ye1m1)<br><sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (2/5): áp dụng quy tắc chuỗi</sub> |
| 4 | [Rational power rule — proof (3/5): solving for dy/dx](#node-b1ieyli)<br><sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (3/5): giải tìm dy/dx</sub> |
| 5 | [Rational power rule — proof (4/5): simplifying exponents](#node-ky521qz)<br><sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (4/5): rút gọn số mũ</sub> |
| 6 | [Rational power rule — proof (5/5): conclusion for rational power](#node-8db677n)<br><sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (5/5): kết luận cho số mũ hữu tỉ</sub> |
| | **Example: Circle equation x² + y² = 1** · Ví dụ: Phương trình đường tròn x² + y² = 1 |
| 7 | [Circle x² + y² = 1 — method 1: explicit differentiation](#node-bm9wvc8)<br><sub>Đường tròn x² + y² = 1 — cách 1: đạo hàm tường minh</sub> |
| 8 | [Circle x² + y² = 1 — method 2: implicit differentiation setup](#node-q1ilgyi)<br><sub>Đường tròn x² + y² = 1 — cách 2: thiết lập đạo hàm ẩn</sub> |
| 9 | [Circle x² + y² = 1 — method 2: solving for y'](#node-gb1may5)<br><sub>Đường tròn x² + y² = 1 — cách 2: giải tìm y'</sub> |
| 10 | [Circle x² + y² = 1 — comparison of explicit and implicit methods](#node-mwkuvoe)<br><sub>Đường tròn x² + y² = 1 — so sánh cách làm tường minh và hàm ẩn</sub> |
| | **Example: Equation y⁴ + xy² - 2 = 0** · Ví dụ: Phương trình y⁴ + xy² - 2 = 0 |
| 11 | [y⁴ + xy² - 2 = 0 — motivation: difficulty of explicit differentiation](#node-8i9rvud)<br><sub>y⁴ + xy² - 2 = 0 — động lực: khó khăn khi đạo hàm tường minh</sub> |
| 12 | [y⁴ + xy² - 2 = 0 — applying implicit differentiation](#node-csjic6p)<br><sub>y⁴ + xy² - 2 = 0 — áp dụng đạo hàm ẩn</sub> |
| 13 | [y⁴ + xy² - 2 = 0 — formula for derivative y'](#node-ujx3mg7)<br><sub>y⁴ + xy² - 2 = 0 — công thức cho đạo hàm y'</sub> |
| 14 | [y⁴ + xy² - 2 = 0 — evaluating derivative at x = 1](#node-mpep5iw)<br><sub>y⁴ + xy² - 2 = 0 — tính giá trị đạo hàm tại x = 1</sub> |
| 15 | [y⁴ + xy² - 2 = 0 — caveat: dependence on knowing the point (x, y)](#node-deq55cy)<br><sub>y⁴ + xy² - 2 = 0 — lưu ý: cần xác định được điểm (x, y)</sub> |
| | **Inverse functions and their graphs** · Hàm số ngược và đồ thị hình học |
| 16 | [Inverse functions — motivation: application of implicit differentiation](#node-h8cznpz)<br><sub>Hàm số ngược — động lực: ứng dụng của đạo hàm ẩn</sub> |
| 17 | [Inverse functions — definition and relationship](#node-6i3kehm)<br><sub>Hàm số ngược — định nghĩa và mối quan hệ</sub> |
| 18 | [Inverse functions — geometric representation of inverse curve](#node-7rpl5tc)<br><sub>Hàm số ngược — biểu diễn hình học của đường cong hàm ngược</sub> |
| 19 | [Inverse functions — graph reflection across line y = x](#node-pqobgyu)<br><sub>Hàm số ngược — đồ thị đối xứng qua đường y = x</sub> |
| | **Derivative of the inverse tangent function** · Đạo hàm của hàm tan ngược (arctan) |
| 20 | [Derivative of arctan — overview of inverse differentiation](#node-czkwjb7)<br><sub>Đạo hàm của arctan — tổng quan đạo hàm của hàm ngược</sub> |
| 21 | [Derivative of arctan — problem formulation: y = arctan(x)](#node-xemlkkq)<br><sub>Đạo hàm của arctan — đặt bài toán: y = arctan(x)</sub> |
| 22 | [Derivative of arctan — visualizing graphs of tan(x) and arctan(x)](#node-nn0mqs3)<br><sub>Đạo hàm của arctan — trực quan hóa đồ thị tan(x) và arctan(x)</sub> |
| 23 | [Derivative of arctan — review: derivative of tan(y)](#node-wsbai0s)<br><sub>Đạo hàm của arctan — ôn tập: đạo hàm của hàm tan(y)</sub> |
| 24 | [Derivative of arctan — applying implicit differentiation](#node-scs80ld)<br><sub>Đạo hàm của arctan — áp dụng đạo hàm ẩn</sub> |
| 25 | [Derivative of arctan — expressing y' in terms of cos²(y)](#node-t6hxgf4)<br><sub>Đạo hàm của arctan — biểu diễn y' qua cos²(y)</sub> |
| 26 | [Derivative of arctan — reference right triangle setup](#node-9aqj5b5)<br><sub>Đạo hàm của arctan — thiết lập hình học với tam giác vuông</sub> |
| 27 | [Derivative of arctan — computing cos²(y) geometrically](#node-1s1ujnm)<br><sub>Đạo hàm của arctan — tính cos²(y) theo hình học tam giác</sub> |
| 28 | [Derivative of arctan — final simplified formula](#node-8pi6yn7)<br><sub>Đạo hàm của arctan — công thức rút gọn cuối cùng</sub> |
| | **Derivative of the inverse sine function** · Đạo hàm của hàm sin ngược (arcsin) |
| 29 | [Derivative of arcsin — derivation using implicit differentiation](#node-ksx8u3q)<br><sub>Đạo hàm của arcsin — thiết lập công thức bằng đạo hàm ẩn</sub> |

</details>

---

<a id="node-ymgd7fy"></a>

<br>

<a id="node-i186me0"></a>

## Rational power rule — motivation and setup
<sub>Đạo hàm lũy thừa hữu tỉ — động lực và thiết lập</sub>

<p align="center"><kbd><img src="assets/odbdvgwz26.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này ta sẽ thảo luận về **IMPLICIT DIFFERENTIATION**
>
>
>
> Gs nhắc lại các bài trước ta đã biết derivative của x^a với a = 0,
> +/-1,  +/-2.....
>
>
>
> Và bài này ta sẽ xem xét a = m/n với m là số nguyên.
>
>
>
> Trong 18.02, gs có nói về implicit differentiation, đó là:
>
>
>
> nếu ta có **y = f(x) thì dy = f'(x) dx**.
>
>
>
> Thì bài này ta sẽ chính thức được học về **implicit** **differentiation**.

<br>

<a id="node-gkqja76"></a>

### Rational power rule — proof (1/5): differentiating both sides
<sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (1/5): lấy đạo hàm hai vế</sub>

<p align="center"><kbd><img src="assets/0n3voiplurra.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, với y = x^(m/n) gọi là equation (1) thì nó tương đương
> (lũy thừa n hai vế):
>
>
>
> y^n = x^m (2)
>
>
>
> Để rồi bằng cách APPLY d/dx (mà bài trước ta đã biết, đó là
> một operation, cụ thể là 'take derivative' operation, để khi apply
> vào function sẽ cho ta một function) VÀO HAI VẾ thì ta sẽ có:
>
>
>
> (d/dx) y^n = (d/dx) x^m
>
>
>
> Gs nói sở dĩ ta apply d/dx vào (2) mà không phải vào (1) là vì nếu
> apply vào (1) thì ta có (d/dx) y (cũng chính là dy/dx) = (d/dx) x^m/n
> mà d x^m/n / dx thì ta không biết cách tính. Trong khi đó (d/dx) y^n, 
> (d/dx) x^m thì ta đều có thể tính bằng công thức đã biết

<br>

<a id="node-82ye1m1"></a>

#### Rational power rule — proof (2/5): applying chain rule
<sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (2/5): áp dụng quy tắc chuỗi</sub>

<p align="center"><kbd><img src="assets/8r06725id34.png" width="80%"></kbd></p>

> [!NOTE]
> Vế trái (d/dx) y^n, thì vì y là function theo x tức y(x) nên cái này ta
> phải dùng chain rule:
>
>
>
> d y^n / dx = (d y^n / dy) * (dy / dx)
>
>
>
> Và (d y^n / dy) dễ thấy sẽ chính là n*y^n-1
>
>
>
> Còn vế phải là (d / dx) x^m hay d x^m / dx chính là (x^m)' = m*x^m-1

<br>

<a id="node-b1ieyli"></a>

##### Rational power rule — proof (3/5): solving for dy/dx
<sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (3/5): giải tìm dy/dx</sub>

<p align="center"><kbd><img src="assets/63cruqx1m4v.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ solve for dy/dx bằng cách chia hai vế cho
> n^y^(n-1) và thay y = x^m/n vào

<br>

<a id="node-ky521qz"></a>

###### Rational power rule — proof (4/5): simplifying exponents
<sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (4/5): rút gọn số mũ</sub>

<p align="center"><kbd><img src="assets/n8olmrti4.png" width="80%"></kbd></p>

> [!NOTE]
> Triển khai ra ta có (m/n)
> x^[m-1-(n-1)m/n]

<br>

<a id="node-8db677n"></a>

###### Rational power rule — proof (5/5): conclusion for rational power
<sub>Đạo hàm lũy thừa hữu tỉ — chứng minh (5/5): kết luận cho số mũ hữu tỉ</sub>

<p align="center"><kbd><img src="assets/0rovbqnlfskg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/sciyfr1cws.png" width="80%"></kbd></p>

> [!NOTE]
> Và kết quả là a*x^a-1. Cho thấy công thức derivative của x^a =
> a*x^a-1 đúng với cả a = m/n

<br>

<a id="node-bm9wvc8"></a>

###### Circle x² + y² = 1 — method 1: explicit differentiation
<sub>Đường tròn x² + y² = 1 — cách 1: đạo hàm tường minh</sub>

<p align="center"><kbd><img src="assets/63hzwhox9qg.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ thứ 2, ta có equation x^2 + y^2 = 1, và ta muốn tính (d/dx)
> y (again, đương nhiên bây giờ ta biết nó là dy/dx hay y').
>
>
>
> Thế thì sở dĩ ở đây ta sẽ nhắc đến khái niệm implicit là bởi y là function
> theo x xuất phát từ equation trên. Và ta có thể tính dy/dx theo hai cách
> mà cách hay hơn chính là dùng IMPLICIT DIFFERENTIATION.
>
>
>
> Nhưng trước đó ta sẽ tính Explicit, bằng cách từ equation x^2+y^2=1
> ta giải ra tìm y = +/- sqrt(1-x^2)
>
>
>
> Đến đây gs cho rằng ta sẽ chỉ quan tấm phần positive của function thôi.
> thì y trở thành y = sqrt(1-x^2) và ta sẽ thể hiện thành (1-x^2)^(1/2)
>
>
>
> Để rồi muốn tính dy/dx ta sẽ áp dụng Chain Rule:
>
>
>
> = (d (1-x^2)^1/2 / d(1-x^2)) * d(1-x^2) / dx
>
>
>
> Áp dụng (x^a)' = a*x^a-1 với việc đã chứng minh công thức này work
> với cả a = m/n nên ta có (d (1-x^2)^1/2 / d(1-x^2))  = (1/2)*(1-x^2)^(1/2-1)
>
>
>
> = (1/2)*(1-x^2)^(-1/2)
>
>
>
> Và từ đó dy/dx = (1/2)*(1-x^2)^(-1/2) * -2x

<br>

<a id="node-q1ilgyi"></a>

###### Circle x² + y² = 1 — method 2: implicit differentiation setup
<sub>Đường tròn x² + y² = 1 — cách 2: thiết lập đạo hàm ẩn</sub>

<p align="center"><kbd><img src="assets/mwyny69dk5.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì với IMPLICIT DIFFERENTIATION, đơn giản là ta giữ nguyên
> function x^2 + y^2 = 1 và chỉ việc apply operator d/dx vào hai vế.
>
>
>
> (động cơ xuất phát cho việc này là vì ta quan sát thấy việc tính derivative
> của x^2 + y^2 (theo x) sẽ dễ hơn là solve y = f(x) và tính derivative của
> f(x) là function có dính sqrt ở trỏng)
>
>
>
> Vậy ta có (d/dx) d(x^2+y^2) = (d/dx) 1 (chú ý d/dx 1 mang ý nghĩa là
> apply 'take derivative operator d/dx vào function mà function này là
> constant  = 1, và đương nhiên là = 0)
>
>
>
> Vế trái d (x^2+y^2) / dx với y = y(x) (ý là y là function theo x), sẽ bằng:
>
>
>
> d (x^2+y^2) / dx = d x^2 / dx + d y^2 / dx = 2x + d y^2 / dy * dy / dx
>
>
>
> = 2x + 2y * dy/dx = **2x + 2yy'
>
>
>
> Vậy ta có 2x + 2yy' = 0**

<br>

<a id="node-gb1may5"></a>

###### Circle x² + y² = 1 — method 2: solving for y'
<sub>Đường tròn x² + y² = 1 — cách 2: giải tìm y'</sub>

<p align="center"><kbd><img src="assets/ggoa0sl5hnd.png" width="80%"></kbd></p>

> [!NOTE]
> Và solve for y' ta được y' = -x / y

<br>

<a id="node-mwkuvoe"></a>

###### Circle x² + y² = 1 — comparison of explicit and implicit methods
<sub>Đường tròn x² + y² = 1 — so sánh cách làm tường minh và hàm ẩn</sub>

<p align="center"><kbd><img src="assets/y0qcb41h2xr.png" width="80%"></kbd></p>

> [!NOTE]
> Và hai kết quả từ hai cách là như nhau.
>
>
>
> Có chú ý là nếu ta xét phần âm tức y = -sqrt(1-x^2) thì dy/dx =
> -x/-sqrt(1-x^2) thì nó vẫn the same với result của implicit method vì
> implicit method cho ra kết quả -x/y hàm chứa cả hai case y dương
> hoặc âm

<br>

<a id="node-8i9rvud"></a>

###### y⁴ + xy² - 2 = 0 — motivation: difficulty of explicit differentiation
<sub>y⁴ + xy² - 2 = 0 — động lực: khó khăn khi đạo hàm tường minh</sub>

<p align="center"><kbd><img src="assets/30pnic3mn9r.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ 3, cho equation y^4 + xy^2 - 2 = 0, again, để tính dy/dx ta có
> thể explicitly express y theo x và take derivative. Nhưng trong bài
> toán này nếu làm vậy thì function y rất phức tạp và làm sẽ rất khó

<br>

<a id="node-csjic6p"></a>

###### y⁴ + xy² - 2 = 0 — applying implicit differentiation
<sub>y⁴ + xy² - 2 = 0 — áp dụng đạo hàm ẩn</sub>

<p align="center"><kbd><img src="assets/soi80h1rlpi.png" width="80%"></kbd></p>

> [!NOTE]
> Và sẽ dễ hơn nếu ta làm theo implicit method. Đó là, giữ nguyên
> equation ẩn chứa function y = y(x) ở trong đó (chữ implicit có nghĩa là
> ẩn, ẩn chứa ý nói trong equation ẩn chứa function y(x))
>
>
>
> Áp dụng operator d/dx hai vế (cũng là lấy đạo hàm theo x hai vế) ta
> có:
>
>
>
> 4y^3*y' + y^2 + x(2yy') = 0
>
>
>
> d(y^4) / dx =  d y^4 / dy * dy / dx = 4y^3* dy/dx = 4y^3 * y'
>
>
>
> Còn d (xy^2) / dx thì áp dụng cả chain rule và (uv)':
>
>
>
> d (xy^2) / dx = dx / dx * y^2 + x * d y^2 / dx = y^2 + x * d y^2 / dy * dy / dx
>
>
>
> = y^2 + x * 2y * dy / dx = **y^2 + x * 2y * y'**

<br>

<a id="node-ujx3mg7"></a>

###### y⁴ + xy² - 2 = 0 — formula for derivative y'
<sub>y⁴ + xy² - 2 = 0 — công thức cho đạo hàm y'</sub>

<p align="center"><kbd><img src="assets/5sdre1fejm6.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta solve for y', đương nhiên là ta vẫn cần solve for y
> để có y theo x và gắn vào đây. Nhưng việc tính derivative
> đơn giản hơn

<br>

<a id="node-mpep5iw"></a>

###### y⁴ + xy² - 2 = 0 — evaluating derivative at x = 1
<sub>y⁴ + xy² - 2 = 0 — tính giá trị đạo hàm tại x = 1</sub>

<p align="center"><kbd><img src="assets/412bzlbdaix.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ như để tính derivative y' tại x = 1, ta sẽ cần tính y và nó
> sẽ ra 1. Và từ đó thế vào tính y'(1) theo công thức y' trên để ra 1/6
> chính là độ dốc hàm y(x) tại (1,1)

<br>

<a id="node-deq55cy"></a>

###### y⁴ + xy² - 2 = 0 — caveat: dependence on knowing the point (x, y)
<sub>y⁴ + xy² - 2 = 0 — lưu ý: cần xác định được điểm (x, y)</sub>

<p align="center"><kbd><img src="assets/i0tti2d8oqj.png" width="80%"></kbd></p>

> [!NOTE]
> Nhưng với x = 2 thì gs nói ta sẽ gặp trouble trong việc tìm ra y từ (*),
> và do đó cũng trouble trong việc tính ra y' luôn.
>
>
>
> Do đó, gs nói trong bài này ta bắt đầu với tuyên bố rằng Implicit
> differentiation sẽ giúp ta dễ dàng hơn trong việc tính derivative nếu
> như ta đã xác định được function.
>
>
>
> Nhưng nếu ta cũng không xác định được function, hay chưa có function
> thì đương nhiên không thể dễ dàng tìm ra derivative được. Ví dụ như
> ở đây, ta không tìm được y(x=2) nên cũng khó mà tìm được derivative 
> tại đó y'(x=2).
>
>
>
> Tuy vậy rõ ràng là implicit differentiation giúp ta tìm ra formula của
> y' dễ hơn so với explicit method

<br>

<a id="node-h8cznpz"></a>

###### Inverse functions — motivation: application of implicit differentiation
<sub>Hàm số ngược — động lực: ứng dụng của đạo hàm ẩn</sub>

<p align="center"><kbd><img src="assets/x8534djrye.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo gs nói một trong những ứng dụng quan trọng của implicit 
> differentiation là nó giúp ta tìm derivative của inverse function.
>
>
>
> Lấy ví dụ y = sqrt(x) với x>0. Tương đương y^2 = x. Vậy thì f(x) = √x
> thì x = g(y) = y^2 là inverse của f(x)

<br>

<a id="node-6i3kehm"></a>

###### Inverse functions — definition and relationship
<sub>Hàm số ngược — định nghĩa và mối quan hệ</sub>

<p align="center"><kbd><img src="assets/tfpwuv7jvhn.png" width="80%"></kbd></p>

> [!NOTE]
> Khái quát lên thì nếu ta có y = f(x) thì x = g(y) = g(f(x))
>
>
>
> và g và f là inverse của nhau: g = f^-1, f = g^-1

<br>

<a id="node-7rpl5tc"></a>

###### Inverse functions — geometric representation of inverse curve
<sub>Hàm số ngược — biểu diễn hình học của đường cong hàm ngược</sub>

<p align="center"><kbd><img src="assets/55nq6oilhop.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì giả sử ta muốn thể hiện f và g (tức f^-1) trên cùng một đồ thị.
> Thì đầu tiên ta có đồ thị function f(x) = sqrt(x) là đường màu trắng.
>
>
>
> Thế thì đương nhiên đồ thị của hàm y = sqrt(x) là tập hợp các điểm
> x,y sao cho y = sqrt(x). Thì vì y = sqrt(x) cũng tương đương y^2 = x
> tức y = f(x) tương đương g(y) = x. Nên đường cong trên cũng chính
> là đồ thị của g(y) = x.
>
>
>
> Tuy nhiên ta muốn thể hiện đồ thị của g(x), tức là tập hợp các điểm (x,y)
> sao cho y = g(x)

<br>

<a id="node-pqobgyu"></a>

###### Inverse functions — graph reflection across line y = x
<sub>Hàm số ngược — đồ thị đối xứng qua đường y = x</sub>

<p align="center"><kbd><img src="assets/c5nu9wlgtcf.png" width="80%"></kbd></p>

> [!NOTE]
> Thì khi đó ta sẽ thay thế y = x, và x = y. Để rồi đường màu trắng sẽ đối
> xứng qua trục chéo và trở thành đường màu đỏ. Thì đó chính là đồ thị
> của y = g(x) (hay f^-1(x)) và nó chính là đồ thị của parabol y = x^2

<br>

<a id="node-czkwjb7"></a>

###### Derivative of arctan — overview of inverse differentiation
<sub>Đạo hàm của arctan — tổng quan đạo hàm của hàm ngược</sub>

<p align="center"><kbd><img src="assets/4ioao87v1t8.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, ta sẽ học về việc implicit differentiation cho
> phép ta tính derivative của bất kì inverse function nếu ta
> biết derivative của function

<br>

<a id="node-xemlkkq"></a>

###### Derivative of arctan — problem formulation: y = arctan(x)
<sub>Đạo hàm của arctan — đặt bài toán: y = arctan(x)</sub>

<p align="center"><kbd><img src="assets/nrs5obdk8z.png" width="80%"></kbd></p>

> [!NOTE]
> Lấy ví dụ ta có y = arctan(x) <=> tan(y) = x và đương nhiên ta
> muốn tính dy/dx

<br>

<a id="node-nn0mqs3"></a>

###### Derivative of arctan — visualizing graphs of tan(x) and arctan(x)
<sub>Đạo hàm của arctan — trực quan hóa đồ thị tan(x) và arctan(x)</sub>

<p align="center"><kbd><img src="assets/x3jlp8djqx8.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự như đồ thị của f(x) = sqrt(x) và f(x) = x^2 đối xứng nhau
> qua đường chéo y = x,  ta có thể visualize đồ thị của tan(x) và
> arctan(x) sẽ như vầy

<br>

<a id="node-wsbai0s"></a>

###### Derivative of arctan — review: derivative of tan(y)
<sub>Đạo hàm của arctan — ôn tập: đạo hàm của hàm tan(y)</sub>

<p align="center"><kbd><img src="assets/1zsqfju4uso.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhắc lại cho ta nhớ d tan(y) / dy, thật ra có thể derive dễ dàng
> nhờ Quotient rule vì tan(y)  thực ra là sin(y) / cos(y)
>
>
>
> Và d/dy sin(y)/cos(y) áp dụng (u/v)' = (uv' + u'v) / v^2 ta sẽ thấy tử số
> là sin^2(y) + cos^2(y) = 1, mẫu số là cos^2(y)
>
>
>
> Kết quả là 1/cos^2(y) và nó gọi là secan^2(y)

<br>

<a id="node-scs80ld"></a>

###### Derivative of arctan — applying implicit differentiation
<sub>Đạo hàm của arctan — áp dụng đạo hàm ẩn</sub>

<p align="center"><kbd><img src="assets/lze69wcinle.png" width="80%"></kbd></p>

> [!NOTE]
> Theo cách làm implicit differentiation, tức apply d/dx vào equation ,
> cũng là 2 vế của equation ta có
>
>
>
> (d/dx) tan(y) = dx/dx
>
>
>
> Áp dụng chain rule cho vế trái:
>
>
>
> <=> d tan(y) / dy * dy / dx = 1
>
>
>
> áp dụng kết quả tan'(y) = 1/cos^2(y) vừa rồi
>
>
>
> <=> (1/cos^2(y)) * y' = 1

<br>

<a id="node-t6hxgf4"></a>

###### Derivative of arctan — expressing y' in terms of cos²(y)
<sub>Đạo hàm của arctan — biểu diễn y' qua cos²(y)</sub>

<p align="center"><kbd><img src="assets/8rbgn0y1p0j.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó solve for y' ta có y' = cos^2(y).
>
>
>
> Có điều ta cần thể hiện nó theo x, bằng cách gắn y = tan^-1(x)
>
>
>
> Hay nói cách khác, ta đang có kết quả: 
>
>
>
> d/dx tan^-1(x) = cos^2(tan^-1(x))
>
>
>
> Cái này tuy đúng nhưng có thể còn đơn giản hơn

<br>

<a id="node-9aqj5b5"></a>

###### Derivative of arctan — reference right triangle setup
<sub>Đạo hàm của arctan — thiết lập hình học với tam giác vuông</sub>

<p align="center"><kbd><img src="assets/9l0o8ei5e1s.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tới đây ta sẽ dùng equation:
>
>
>
> f^-1(y) = x tức tan(y) = x
>
>
>
> Và vì tan(y) đối / kề của hình tam giác vuông. Nên việc
> tan(y) = x  đồng nghĩa với ta có tam giác vuông cạnh x, và
> cạnh 1 với góc có độ lớn theo radian = y như vầy

<br>

<a id="node-1s1ujnm"></a>

###### Derivative of arctan — computing cos²(y) geometrically
<sub>Đạo hàm của arctan — tính cos²(y) theo hình học tam giác</sub>

<p align="center"><kbd><img src="assets/v6eh98bchfk.png" width="80%"></kbd></p>

> [!NOTE]
> Và do đó để tính cos y ta sẽ lấy kề / huyền = 1 / sqrt(1+x^2) 
>
>
>
> Nên cos^2(y) = 1 / (1+x^2)

<br>

<a id="node-8pi6yn7"></a>

###### Derivative of arctan — final simplified formula
<sub>Đạo hàm của arctan — công thức rút gọn cuối cùng</sub>

<p align="center"><kbd><img src="assets/gaurxpol6c9.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó d tan^-1(x) / dx  = 1 / (1 + x^2) là kết quả đơn giản hơn
> nhiều so với cos^2(tan^-1(x))

<br>

<a id="node-ksx8u3q"></a>

###### Derivative of arcsin — derivation using implicit differentiation
<sub>Đạo hàm của arcsin — thiết lập công thức bằng đạo hàm ẩn</sub>

<p align="center"><kbd><img src="assets/5ikvfs2v66a.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ nữa là y = sin^-1(x)
>
>
>
> nó sẽ tương đương sin(y) = x, apply implicit differentiation = take d/dx
> equation ta có
>
>
>
> d sin(y) / dx = dx/dx <=> d sin(y) / dy * dy / dx = 1 <=> cos(y) y' = 1
> <=> y' = 1 / cos(y)
>
>
>
> với cos(y) = sqrt(1 - sin^2(y)) = sqrt(1 - x^2)
>
>
>
> Vậy y' = 1 / sqrt(1 - x^2)

<br>


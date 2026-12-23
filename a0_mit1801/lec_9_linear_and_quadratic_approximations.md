# Lec 9: Linear And Quadratic Approximations

📊 **Progress:** `27` Notes | `28` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**28 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 28 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Linear approximation and tangent line** · Xấp xỉ tuyến tính và tiếp tuyến |
| 1 | [Linear approximation — formula statement](#node-roq6au6)<br><sub>Xấp xỉ tuyến tính — phát biểu công thức</sub> |
| 2 | [Linear approximation — geometric interpretation as tangent line](#node-nhu0wnn)<br><sub>Xấp xỉ tuyến tính — ý nghĩa hình học là tiếp tuyến</sub> |
| 3 | [Linear approximation — example: ln(x) at x₀ = 1](#node-65epbzs)<br><sub>Xấp xỉ tuyến tính — ví dụ: ln(x) tại x₀ = 1</sub> |
| 4 | [Linear approximation — graph of ln(x) and tangent line](#node-9pi7fl3)<br><sub>Xấp xỉ tuyến tính — đồ thị ln(x) và tiếp tuyến</sub> |
| 5 | [Linear approximation — local agreement of curve and tangent line](#node-ovsyxqz)<br><sub>Xấp xỉ tuyến tính — sự tương đồng cục bộ giữa đường cong và tiếp tuyến</sub> |
| | **Derivation of linear approximation from derivative** · Dẫn xuất công thức xấp xỉ tuyến tính từ đạo hàm |
| 6 | [Derivation of formula — recall of derivative definition](#node-2s75epi)<br><sub>Dẫn xuất công thức — nhắc lại định nghĩa đạo hàm</sub> |
| 7 | [Derivation of formula — approximating Δf/Δx for small Δx](#node-2kojwva)<br><sub>Dẫn xuất công thức — xấp xỉ Δf/Δx khi Δx rất nhỏ</sub> |
| 8 | [Derivation of formula — obtaining the linear approximation formula](#node-wusds9e)<br><sub>Dẫn xuất công thức — suy ra công thức xấp xỉ tuyến tính</sub> |
| 9 | [Derivation of formula — algebraic equivalence of forms](#node-9tto41u)<br><sub>Dẫn xuất công thức — sự tương đương đại số của hai dạng</sub> |
| 10 | [Derivation of formula — validity condition near x₀](#node-xdwqjzb)<br><sub>Dẫn xuất công thức — điều kiện áp dụng ở lân cận x₀</sub> |
| 11 | [Derivation of formula — requirement of small Δx](#node-8hx4h4t)<br><sub>Dẫn xuất công thức — yêu cầu sai số Δx rất nhỏ</sub> |
| | **Linear approximations near x = 0 for basic functions** · Xấp xỉ tuyến tính gần x = 0 cho các hàm cơ bản |
| 12 | [Approximations near 0 — formula at x₀ = 0](#node-26u56tc)<br><sub>Xấp xỉ gần 0 — công thức tại x₀ = 0</sub> |
| 13 | [Approximations near 0 — basic formulas: sin(x), cos(x), and eˣ](#node-c2c5dvm)<br><sub>Xấp xỉ gần 0 — các công thức cơ bản: sin(x), cos(x) và eˣ</sub> |
| 14 | [Approximations near 0 — geometric view for sin(x) and cos(x)](#node-t2ktwol)<br><sub>Xấp xỉ gần 0 — minh họa hình học cho sin(x) và cos(x)</sub> |
| 15 | [Approximations near 0 — geometric view for eˣ](#node-h731j6e)<br><sub>Xấp xỉ gần 0 — minh họa hình học cho eˣ</sub> |
| | **Linear approximations for ln(1+x) and (1+x)^r** · Xấp xỉ tuyến tính của ln(1+x) và (1+x)^r |
| 16 | [ln(1+x) and (1+x)^r — linear approximations shifted to 0](#node-k6pi9t0)<br><sub>ln(1+x) và (1+x)^r — xấp xỉ tuyến tính tịnh tiến về 0</sub> |
| 17 | [ln(1+x) and (1+x)^r — summary table of approximations](#node-6f8ugkv)<br><sub>ln(1+x) và (1+x)^r — bảng tổng hợp các xấp xỉ</sub> |
| 18 | [ln(1+x) and (1+x)^r — numerical example: ln(1.1)](#node-uagxmbq)<br><sub>ln(1+x) và (1+x)^r — ví dụ số: tính ln(1,1)</sub> |
| 19 | [ln(1+x) and (1+x)^r — advantage in simplifying computations](#node-z4olzi1)<br><sub>ln(1+x) và (1+x)^r — ưu điểm đơn giản hóa tính toán</sub> |
| | **Example: approximating e^(-3x)/√(1+x)** · Ví dụ: xấp xỉ e^(-3x)/√(1+x) |
| 20 | [Example e^(-3x)/√(1+x) — problem statement](#node-nejxorj)<br><sub>Ví dụ e^(-3x)/√(1+x) — bài toán đặt ra</sub> |
| 21 | [Example e^(-3x)/√(1+x) — calculation by combining known approximations](#node-uxib0fz)<br><sub>Ví dụ e^(-3x)/√(1+x) — tính toán bằng cách kết hợp các xấp xỉ đã biết</sub> |
| 22 | [Example e^(-3x)/√(1+x) — verification using direct derivative](#node-b9sle9n)<br><sub>Ví dụ e^(-3x)/√(1+x) — kiểm chứng bằng đạo hàm trực tiếp</sub> |
| | **Quadratic approximation** · Xấp xỉ bậc hai |
| 23 | [Quadratic approximation — definition and quadratic term](#node-s8yhrx2)<br><sub>Xấp xỉ bậc hai — định nghĩa và số hạng bậc hai</sub> |
| 24 | [Quadratic approximation — example: ln(1+x) and ln(1.1)](#node-2zmwtat)<br><sub>Xấp xỉ bậc hai — ví dụ: ln(1+x) và ln(1,1)</sub> |
| 25 | [Quadratic approximation — formula near x = 0](#node-guc3om0)<br><sub>Xấp xỉ bậc hai — công thức gần x = 0</sub> |
| 26 | [Quadratic approximation — updating sin(x), cos(x), and eˣ](#node-c49opcp)<br><sub>Xấp xỉ bậc hai — cập nhật cho sin(x), cos(x) và eˣ</sub> |
| 27 | [Quadratic approximation — geometric interpretation as tangent parabola](#node-09ofj4v)<br><sub>Xấp xỉ bậc hai — ý nghĩa hình học là parabol tiếp xúc</sub> |
| | **Application to relativistic time dilation** · Ứng dụng vào độ giãn thời gian tương đối tính |
| 28 | [Relativistic time dilation — approximation of satellite clock time](#node-t6kq18g)<br><sub>Độ giãn thời gian — xấp xỉ thời gian đồng hồ vệ tinh</sub> |

</details>

---

<a id="node-0bpd4vr"></a>

<br>

<a id="node-roq6au6"></a>

## Linear approximation — formula statement
<sub>Xấp xỉ tuyến tính — phát biểu công thức</sub>

<p align="center"><kbd><img src="assets/vjibud5clwd.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này gs nói ta sẽ nói về ứng dụng của differentiation. Đầu tiên 
> là LINEAR APPROXIMATIONS. Thể hiện qua công thức quan trọng
> mà ta sẽ đào sâu tiếp theo:
>
>
>
> f(x) ~= f(x0) + f'(x0)(x-x0)

<br>

<a id="node-nhu0wnn"></a>

### Linear approximation — geometric interpretation as tangent line
<sub>Xấp xỉ tuyến tính — ý nghĩa hình học là tiếp tuyến</sub>

<p align="center"><kbd><img src="assets/sujb29ccswe.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs nói, nó có nghĩa là, nếu ta có đường cong (curve) y =
> f(x), thì nó (tại x0, ý nói đường cong trong khu vực gần x0) sẽ
> xấp xỉ tangent line (tiếp tuýến) tại điểm x0

<br>

<a id="node-65epbzs"></a>

#### Linear approximation — example: ln(x) at x₀ = 1
<sub>Xấp xỉ tuyến tính — ví dụ: ln(x) tại x₀ = 1</sub>

<p align="center"><kbd><img src="assets/7fibg4y2kl9.png" width="80%"></kbd></p>

> [!NOTE]
> Lấy ví dụ f(x) = ln(x) natural logarithm đã biết ở bài trước. Và bài
> trước ta cũng đã chứng minh / derive f'(x) = 1/x
>
>
>
> Tại x0 = 1, f(x0) = f(1) = ln(1) = 0 và f'(1) = 1/1 = 1
>
>
>
> Áp dụng công thức linear approximation ta có ln(x) ~ 0 + 1*(x-1)

<br>

<a id="node-9pi7fl3"></a>

##### Linear approximation — graph of ln(x) and tangent line
<sub>Xấp xỉ tuyến tính — đồ thị ln(x) và tiếp tuyến</sub>

<p align="center"><kbd><img src="assets/pvs452aiqe.png" width="80%"></kbd></p>

> [!NOTE]
> Và hình ảnh sẽ là như vầy, ta
> có đường cong của y = ln(x)
> và tiếp tuyến tại x0=1

<br>

<a id="node-ovsyxqz"></a>

###### Linear approximation — local agreement of curve and tangent line
<sub>Xấp xỉ tuyến tính — sự tương đồng cục bộ giữa đường cong và tiếp tuyến</sub>

<p align="center"><kbd><img src="assets/6ggm96iusrp.png" width="80%"></kbd></p>

> [!NOTE]
> Thì Ý NGHĨA CỦA LINEAR APPROXIMATION CHÍNH LÀ 
> XÉT TRONG PHẠM VI GẦN x=1 thì HAI ĐƯỜNG (CONG
> CỦA Y = LN(X) VÀ TIẾP TUYẾN Y = X-1 LÀ COI NHƯ 
> GIỐNG NHAU, XẤP XỈ NHAU

<br>

<a id="node-2s75epi"></a>

###### Derivation of formula — recall of derivative definition
<sub>Dẫn xuất công thức — nhắc lại định nghĩa đạo hàm</sub>

<p align="center"><kbd><img src="assets/t0yxvgavf6k.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì theo gs ta cần ôn lại chút xíu về định nghĩa của derivative, 
> mà một cách định nghĩa đó là, derivative của f tại x0 sẽ là limit của
> delta_f / delta_x khi delta_x -> 0. 
>
>
>
> Và nhìn theo góc nhìn ngược lại, thì f'(x0) (derivative của function f)
> là cách / function để evaluate limit (của delta_f / delta_x khi delta_x -> 0)

<br>

<a id="node-2kojwva"></a>

###### Derivation of formula — approximating Δf/Δx for small Δx
<sub>Dẫn xuất công thức — xấp xỉ Δf/Δx khi Δx rất nhỏ</sub>

<p align="center"><kbd><img src="assets/9ltzwgndu2k.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì cái mới bây giờ sẽ là:
>
>
>
> Dựa trên định nghĩa này,
>
>
>
> rằng **limit của delta_f / delta_x khi delta_x -> 0** **LÀ** **f'(x0)**
>
>
>
> THÌ TỪ ĐÓ ta có thể nói rằng,
>
>
>
> khi **delta_x rất nhỏ**, thì **delta_f / delta_x** CÓ THỂ ĐƯỢC **XẤP XỈ**
> BỞI **f'(x0)**

<br>

<a id="node-wusds9e"></a>

###### Derivation of formula — obtaining the linear approximation formula
<sub>Dẫn xuất công thức — suy ra công thức xấp xỉ tuyến tính</sub>

<p align="center"><kbd><img src="assets/dsdcbimibg.png" width="80%"></kbd></p>

> [!NOTE]
> Và cái này chính là lập luận của công thức LINEAR APPROXIMATION 
> f(x) ~= f(x0) + f'(x0)(x-x0) ở trên

<br>

<a id="node-9tto41u"></a>

###### Derivation of formula — algebraic equivalence of forms
<sub>Dẫn xuất công thức — sự tương đương đại số của hai dạng</sub>

<p align="center"><kbd><img src="assets/lg2k7n3j6u.png" width="80%"></kbd></p>

> [!NOTE]
> Gs làm rõ tại sao hai công thức này là the same. Cũng dễ thấy, 
> dựa trên việc delta_f chính là f(x) - f(x0), delta_x là x-x0
> chuyển vế ta sẽ có công thức ở trên

<br>

<a id="node-xdwqjzb"></a>

###### Derivation of formula — validity condition near x₀
<sub>Dẫn xuất công thức — điều kiện áp dụng ở lân cận x₀</sub>

<p align="center"><kbd><img src="assets/68ffbq7zzry.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhấn mạnh rằng, công thức này CHỈ ĐÚNG TRONG PHẠM VI
> RẤT GẦN X0

<br>

<a id="node-8hx4h4t"></a>

###### Derivation of formula — requirement of small Δx
<sub>Dẫn xuất công thức — yêu cầu sai số Δx rất nhỏ</sub>

<p align="center"><kbd><img src="assets/xmv9fodvjb.png" width="80%"></kbd></p>

> [!NOTE]
> Hay công thức này cũng vậy chỉ đúng khi x~=x0, đồng
> nghĩa delta_x rất nhỏ

<br>

<a id="node-26u56tc"></a>

###### Approximations near 0 — formula at x₀ = 0
<sub>Xấp xỉ gần 0 — công thức tại x₀ = 0</sub>

<p align="center"><kbd><img src="assets/sbyq7gijww.png" width="80%"></kbd></p>

> [!NOTE]
> Khi x0 = 0 thì ta có công thức này, f(x) ~= f(0) + f'(0)x và
> again, ta nhấn mạnh nó chỉ đúng khi x~=0.

<br>

<a id="node-c2c5dvm"></a>

###### Approximations near 0 — basic formulas: sin(x), cos(x), and eˣ
<sub>Xấp xỉ gần 0 — các công thức cơ bản: sin(x), cos(x) và eˣ</sub>

<p align="center"><kbd><img src="assets/05j8f8bhat0x.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì dựa vào cái này ta sẽ có thể approximate một số function
> thông dụng như sin(x), cos(x) e^x khi x~=0
>
>
>
> sin(x) ~= sin(0) + sin'(0)x = x,
>
>
>
> cos(x) ~=cos(0) + cos'(0)x = 1
>
>
>
> e^x ~= e^0 + e^(0)*x = 1 + x
>
>
>
> Tới đây ta đã hiểu trong bài giảng của 1802 khi gs nói về việc khi
> theta~0 thì sin(theta) ~= theta, và cos(theta) ~=1 là dùng kiến thức
> Linear approximation này

<br>

<a id="node-t2ktwol"></a>

###### Approximations near 0 — geometric view for sin(x) and cos(x)
<sub>Xấp xỉ gần 0 — minh họa hình học cho sin(x) và cos(x)</sub>

<p align="center"><kbd><img src="assets/2fy98xfv0nz.png" width="80%"></kbd></p>

> [!NOTE]
> Hình ảnh sẽ là như vầy, có thể thấy tại x~=0 (các điểm rất gần x)
> thì " đoạn" của sin(x) có thể coi như trùng bới y = x và với cos(x)
> thì là y = 1

<br>

<a id="node-h731j6e"></a>

###### Approximations near 0 — geometric view for eˣ
<sub>Xấp xỉ gần 0 — minh họa hình học cho eˣ</sub>

<p align="center"><kbd><img src="assets/puj7btq5o9k.png" width="80%"></kbd></p>

> [!NOTE]
> Với y=e^x cũng vậy

<br>

<a id="node-k6pi9t0"></a>

###### ln(1+x) and (1+x)^r — linear approximations shifted to 0
<sub>ln(1+x) và (1+x)^r — xấp xỉ tuyến tính tịnh tiến về 0</sub>

<p align="center"><kbd><img src="assets/izz5cygysuj.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo đại khái là, gs áp dụng linear approximation
> cho ln(1+x) và (1+x)^r tại x~=0
>
>
>
> Kết quả ra là ln(1+x) ~= x.
>
>
>
> Thế thì ý chính muốn nói, với function ln(x) và x^r, thì ta không thể 
> approximate chúng tại x=0, vì các function này, độ dốc tại 0 là infinity
>
>
>
> Mà thay vào đó 1 mới là điểm thích hợp hơn để thực hiện linear approx
>
>
>
> Do đó để approx ta mới +1, để coi như approx ln() tại 1
>
>
>
> và liên hệ hai kết quả thực ra là như nhau. vì thật ra ta sẽ có ln(u) ~= u - 1
> và nếu đặt u = x+1 thì kết quả sẽ thành ln(1+x) ~= x là cái mà ta vừa 
> cho ra.

<br>

<a id="node-6f8ugkv"></a>

###### ln(1+x) and (1+x)^r — summary table of approximations
<sub>ln(1+x) và (1+x)^r — bảng tổng hợp các xấp xỉ</sub>

<p align="center"><kbd><img src="assets/naex5qplokj.png" width="80%"></kbd></p>

<br>

<a id="node-uagxmbq"></a>

###### ln(1+x) and (1+x)^r — numerical example: ln(1.1)
<sub>ln(1+x) và (1+x)^r — ví dụ số: tính ln(1,1)</sub>

<p align="center"><kbd><img src="assets/w8k120gwc5i.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ dùng linear approximation ln(1+x) ~= x, ta có thể
> xấp xỉ ln(1,1) tức là ln(1+0.1) ~= 0.1
>
>
>
> Vì ta có thể cho rằng x = 0.1 là đủ nhỏ để ~= 0, cho phép áp 
> dụng công thức linear approximation tại x=0: ln(1+x)~=x
>
>
>
> Gs dùng ví dụ này muốn nhấn mạnh rằng ln(1.1) là phần khó,
> còn 0,1 thì dễ. ý nói, nhiều vấn đề tính trực tiếp f(x) thì khó, nhưng
> tính f(x0) + f'(x0)(x-x0) thì dễ

<br>

<a id="node-z4olzi1"></a>

###### ln(1+x) and (1+x)^r — advantage in simplifying computations
<sub>ln(1+x) và (1+x)^r — ưu điểm đơn giản hóa tính toán</sub>

<p align="center"><kbd><img src="assets/knts90bvv4.png" width="80%"></kbd></p>

> [!NOTE]
> ví dụ như ở đây tính (1+x)^r thì khó, nhưng dùng linear
> approximation 1 + rx thì dễ.
>
>
>
> Và đó là cái ưu điểm của Linear approximation, cho phép đơn
> giản hóa nhiều bài toán phức tạp

<br>

<a id="node-nejxorj"></a>

###### Example e^(-3x)/√(1+x) — problem statement
<sub>Ví dụ e^(-3x)/√(1+x) — bài toán đặt ra</sub>

<p align="center"><kbd><img src="assets/d3patq9xak.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp ta sẽ tìm linear approximation tại x~=0 (near x=0) của e^-3x /
> sqrt(1+x) và gs cho rằng ta sẽ không cần tính đạo hàm gì, mà chỉ
> cần dùng các công thức linear approximation vừa rồi đã biết
> như cửa e^x và (1+x)^r

<br>

<a id="node-uxib0fz"></a>

###### Example e^(-3x)/√(1+x) — calculation by combining known approximations
<sub>Ví dụ e^(-3x)/√(1+x) — tính toán bằng cách kết hợp các xấp xỉ đã biết</sub>

<p align="center"><kbd><img src="assets/3ralr6lgw0j.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ta có thể dùng linear approximation formula:
>
>
>
> e^x ~= (1+x) để có e^-3x ~= 1-3x
>
>
>
> và (1+x)^r ~= 1+rx để có (1+x)^(-1/2) ~= 1-(1/2)x
>
>
>
> Dẫn tới e^x(1+x)^(-1/2)  ~= (1-3x)[1-(1/2)x]
>
>
>
> Triển khai ra, thì gs cho rằng ta sẽ bỏ luôn cái term bậc 2 (3/2x^2)
> Lí do là vì thật ra khi dùng linear approximation, thì ta cũng đã bỏ
> đi các higher derivative, chỉ còn giữ lại 1st derivative để chỉ còn 
> những term bậc 1 (linear)
>
>
>
> Từ đó kết quả e^x(1+x)^(-1/2) ~= 1 - (7/2)x

<br>

<a id="node-b9sle9n"></a>

###### Example e^(-3x)/√(1+x) — verification using direct derivative
<sub>Ví dụ e^(-3x)/√(1+x) — kiểm chứng bằng đạo hàm trực tiếp</sub>

<p align="center"><kbd><img src="assets/iseqtcplk1a.png" width="80%"></kbd></p>

> [!NOTE]
> Có câu hỏi là nếu ta coi e^x(1+x)^(-1/2) là f(x) và dùng công thức
> linear approximation gốc, tức là f(x) ~= f0) + f'(0)x thì sẽ như thế
> nào?
>
>
>
> Câu trả lời là, ta cũng sẽ có kết quả y như này. Đó là f(0) sẽ bằng 1
> Và nếu ta tính f'(x) bằng product rule, và evaluate tại x=0. Kết quả
> nhất định ra bằng -7/2

<br>

<a id="node-s8yhrx2"></a>

###### Quadratic approximation — definition and quadratic term
<sub>Xấp xỉ bậc hai — định nghĩa và số hạng bậc hai</sub>

<p align="center"><kbd><img src="assets/u1siul6fni.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ nói qua QUADRATIC APPROXIMATION. Bằng
> cách thêm một quadratic term f''(x0)/x * (x-x0)^2.

<br>

<a id="node-2zmwtat"></a>

###### Quadratic approximation — example: ln(1+x) and ln(1.1)
<sub>Xấp xỉ bậc hai — ví dụ: ln(1+x) và ln(1,1)</sub>

<p align="center"><kbd><img src="assets/udxh850puqj.png" width="80%"></kbd></p>

> [!NOTE]
> Nếu quadratic approximate thì ln(1+x) sẽ là  ln(1+x) ~= x-x^2/2
>
>
>
> Và ln(1,1) sẽ ~= 1/10 - 0.5*(1/10)^2 ~= .095

<br>

<a id="node-guc3om0"></a>

###### Quadratic approximation — formula near x = 0
<sub>Xấp xỉ bậc hai — công thức gần x = 0</sub>

<p align="center"><kbd><img src="assets/ckzyxn2mp.png" width="80%"></kbd></p>

> [!NOTE]
> Với quadratic approximation thì công thức approx tại x = 0
> này có thêm f''(0)x^2/2

<br>

<a id="node-c49opcp"></a>

###### Quadratic approximation — updating sin(x), cos(x), and eˣ
<sub>Xấp xỉ bậc hai — cập nhật cho sin(x), cos(x) và eˣ</sub>

<p align="center"><kbd><img src="assets/neobmls501.png" width="80%"></kbd></p>

> [!NOTE]
> Sau đó gs update các kết quả ước lượng của sin(x), cos(x), e^x
> với quadratic approximation
>
>
>
> Thì với sin(x) kết quả vẫn là x, cho thấy linear approximation 
> là một approximation rất tốt khi nó cũng chính là quadratic.

<br>

<a id="node-09ofj4v"></a>

###### Quadratic approximation — geometric interpretation as tangent parabola
<sub>Xấp xỉ bậc hai — ý nghĩa hình học là parabol tiếp xúc</sub>

<p align="center"><kbd><img src="assets/diu92ldq2bc.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng, gs nói về ý nghĩa hình học của Quadratic approximation.
> Ví dụ như vối y=cos(x),
>
>
>
> Linear approx tại x=0 có ý nghĩa là trong đoạn gần 0 x~=0, thì có thể
> coi hàm y = cos(x) trùng với đường y=1.
>
>
>
> Còn Quadratic approx tại x=9 có ý nghĩa là trong đoạn gần 0, ta có
> thể coi hàm y trùng với đường parabola y=1-x2/2.

<br>

<a id="node-t6kq18g"></a>

###### Relativistic time dilation — approximation of satellite clock time
<sub>Độ giãn thời gian — xấp xỉ thời gian đồng hồ vệ tinh</sub>

<p align="center"><kbd><img src="assets/igseddso37.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, có công thức trong vật lí thể hiện liên hệ giữa T' (thời gian
> của người ở dưới) và T (thời gian trên vệ tinh). với v là vận tốc vệ tinh
> và c là tốc độ ánh sáng.
>
>
>
> Thế thì dùng linear approximation ta có thể approx (1+u)^-1/2 bằng công
> thức linear approx lúc nãy để có ~= 1+u/2 = 1 + v^2/2c^2
>
>
>
> Từ đó, ta sẽ có thể approx T'~=T(1+v^2/2c^2) và con số này rất nhỏ cho
> thấy hầu như ko có vấn đề gì trong việc sai khác thời gian giữa T và T'

<br>


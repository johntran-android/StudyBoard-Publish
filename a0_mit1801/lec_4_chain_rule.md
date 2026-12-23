# Lec 4: Chain Rule

📊 **Progress:** `21` Notes | `22` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**22 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Review of derivative rules** · Ôn tập các quy tắc đạo hàm |
| 1 | [Review — lecture introduction](#node-e14hp3g)<br><sub>Ôn tập — giới thiệu bài giảng</sub> |
| 2 | [Review — constant multiple and sum rules](#node-d8gwbgr)<br><sub>Ôn tập — quy tắc nhân hằng số và cộng</sub> |
| | **Product rule** · Quy tắc tích |
| 3 | [Product rule — statement and motivation](#node-806fe16)<br><sub>Quy tắc tích — phát biểu và bài toán dẫn dắt</sub> |
| 4 | [Product rule — proof (1/2): difference of products](#node-95hp5np)<br><sub>Quy tắc tích — chứng minh (1/2): biến đổi sai phân</sub> |
| 5 | [Product rule — proof (2/2): limit evaluation and continuity](#node-jvfb8ys)<br><sub>Quy tắc tích — chứng minh (2/2): tính giới hạn và tính liên tục</sub> |
| | **Quotient rule** · Quy tắc thương |
| 6 | [Quotient rule — statement](#node-g2yv8j8)<br><sub>Quy tắc thương — phát biểu</sub> |
| 7 | [Quotient rule — proof (1/2): difference quotient setup](#node-izru60v)<br><sub>Quy tắc thương — chứng minh (1/2): thiết lập tỉ số sai phân</sub> |
| 8 | [Quotient rule — proof (2/2): limit evaluation](#node-ewo9qkd)<br><sub>Quy tắc thương — chứng minh (2/2): tính giới hạn</sub> |
| | **Power rule for negative integers** · Quy tắc luỹ thừa với số mũ âm |
| 9 | [Negative powers — reciprocal rule derivative](#node-6vpz0g3)<br><sub>Số mũ âm — đạo hàm của hàm nghịch đảo</sub> |
| 10 | [Negative powers — derivative of x^(-n)](#node-8q807o7)<br><sub>Số mũ âm — đạo hàm của x^(-n)</sub> |
| 11 | [Negative powers — extension to negative powers](#node-r3zq70n)<br><sub>Số mũ âm — mở rộng cho số mũ âm</sub> |
| | **Chain rule** · Quy tắc chuỗi |
| 12 | [Chain rule — motivation via composition](#node-oohi6sz)<br><sub>Quy tắc chuỗi — động lực từ hàm hợp</sub> |
| 13 | [Chain rule — proof via difference quotients](#node-hmjvnnw)<br><sub>Quy tắc chuỗi — chứng minh bằng tỉ số sai phân</sub> |
| 14 | [Chain rule — example 1: derivative of sin^10(t)](#node-m9bc55w)<br><sub>Quy tắc chuỗi — ví dụ 1: đạo hàm của sin^10(t)</sub> |
| 15 | [Chain rule — example 2: derivative of sin(10t)](#node-cq3p2nf)<br><sub>Quy tắc chuỗi — ví dụ 2: đạo hàm của sin(10t)</sub> |
| 16 | [Chain rule — example 2: shortcut without intermediate variable](#node-apra5s8)<br><sub>Quy tắc chuỗi — ví dụ 2: cách tính nhanh không đặt biến</sub> |
| | **Higher derivatives and operator notation** · Đạo hàm bậc cao và ký hiệu toán tử |
| 17 | [Higher derivatives — definition and cyclic example](#node-mo4wb13)<br><sub>Đạo hàm bậc cao — định nghĩa và ví dụ tuần hoàn</sub> |
| 18 | [Higher derivatives — differential operator notation d/dx and D](#node-jo2xxdp)<br><sub>Đạo hàm bậc cao — ký hiệu toán tử vi phân d/dx và D</sub> |
| 19 | [Higher derivatives — meaning of Leibniz notation d^2/dx^2](#node-lwhl7ui)<br><sub>Đạo hàm bậc cao — Ý nghĩa ký hiệu Leibniz d^2/dx^2</sub> |
| 20 | [Higher derivatives — operator notation D^n for higher orders](#node-vtahx42)<br><sub>Đạo hàm bậc cao — ký hiệu toán tử D^n cho bậc cao</sub> |
| | **Higher derivatives of x^n** · Đạo hàm bậc cao của x^n |
| 21 | [Derivatives of x^n — the n-th derivative](#node-hvuf4rw)<br><sub>Đạo hàm của x^n — đạo hàm cấp n</sub> |
| 22 | [Derivatives of x^n — the (n+1)-th derivative](#node-f04zz6v)<br><sub>Đạo hàm của x^n — đạo hàm cấp n+1</sub> |

---

<a id="node-qt3ot0x"></a>

<br>

<a id="node-e14hp3g"></a>

## Review — lecture introduction
<sub>Ôn tập — giới thiệu bài giảng</sub>

<p align="center"><kbd><img src="assets/3wt8onwhdrl.png" width="80%"></kbd></p>

<br>

<a id="node-d8gwbgr"></a>

### Review — constant multiple and sum rules
<sub>Ôn tập — quy tắc nhân hằng số và cộng</sub>

<p align="center"><kbd><img src="assets/cx5a7f73ptm.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho nói lại một số rule mà ta đã biết như d(cu)/dt = c du/dt hoặc
> có thể viết (cu)' = cu' (là hai cách viết theo Newton hoặc Leibniz)
>
>
>
> Và sum rule d(u+v)/dt = du/dt + dv/dt hay (u+v)' = u' + v'

<br>

<a id="node-806fe16"></a>

#### Product rule — statement and motivation
<sub>Quy tắc tích — phát biểu và bài toán dẫn dắt</sub>

<p align="center"><kbd><img src="assets/zpa990l37z.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên gs nhắc lại cho ta về product rule. Và lấy ví dụ, nó sẽ
> giúp ta tính đạo hàm của d(x^n sin(x))

<br>

<a id="node-95hp5np"></a>

##### Product rule — proof (1/2): difference of products
<sub>Quy tắc tích — chứng minh (1/2): biến đổi sai phân</sub>

<p align="center"><kbd><img src="assets/49bm7qr8wzo.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là để chứng minh, đầu tiên ta sẽ tính delta_uv.
>
> Đương nhiên nó sẽ bằng hàm uv evaluate tại x+delta_x trừ hàm uv
> evaluate tại x (chú ý là ở đây gs voi u, v là hàm theo x, tức u(x), v(x)
> đương nhiên nhân u với v thì cũng thành hàm uv là hàm theo x, [uv](x)
>
>
>
> Vậy delta_uv = [uv](x+delta_x) - [uv](x). Ghi như vậy ý là hàm uv gộp. 
> Thế thì [uv](x) = u(x)*v(x) nên cái trên sẽ bằng u(x+delta_x)*v(x+delta+x)
>
>
>
> Để rồi, bằng cách cộng thêm và trừ bớt cho u(x)v(x+delta_x), ta có thể
> đưa nó về như vầy: **delta_u*v(x+delta_x) + u(x)*delta_v**

<br>

<a id="node-jvfb8ys"></a>

###### Product rule — proof (2/2): limit evaluation and continuity
<sub>Quy tắc tích — chứng minh (2/2): tính giới hạn và tính liên tục</sub>

<p align="center"><kbd><img src="assets/0nyc9suje0v.png" width="80%"></kbd></p>

> [!NOTE]
> Và khi lấy limit của vế trái, limit delta_x -> 0 của delta(uv) / delta(x)
> chính là định nghĩa của derivative của uv đối với x
>
>
>
> Còn vế trái, khi lấy limit thì delta_u/delta_x * v(x+delta_x) sẽ bằng
> du/dx * v(x)
>
>
>
> Vì theo định nghĩa về tính liên tục (continuity) của hàm số đó là limit
> của f(x) khi x-> x0 = f(x0) điều này tương đương limit khi delta_x -> 0
> của f(x+delta_x) = f(x)
>
>
>
> còn limit của u delta_v/delta_x trở thành u dv/dx
>
>
>
> Như vậy là chứng minh xong

**🔗 See also:** [Continuity — definition at a point](./lec_2_limits.md#node-b4tdkfq)

<br>

<a id="node-g2yv8j8"></a>

###### Quotient rule — statement
<sub>Quy tắc thương — phát biểu</sub>

<p align="center"><kbd><img src="assets/15ghbx68rqm.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ chứng
> minh Quotient Rule

<br>

<a id="node-izru60v"></a>

###### Quotient rule — proof (1/2): difference quotient setup
<sub>Quy tắc thương — chứng minh (1/2): thiết lập tỉ số sai phân</sub>

<p align="center"><kbd><img src="assets/u0tlgui9hgm.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, cũng tính delta_f tức delta(u/v)
>
>
>
> Thì delta_f = f(x+delta_x) - f(x). Nên với f(x) = u(x)/v(x) thì 
> f(x+delta_x) - f(x) = u(x+delta_x) / v(x+delta_x) - u(x)/v(x)
>
>
>
> Triển khai ra (quy đồng mẫu số) ta có: 
>
>
>
> (uv + (delta_u)*v - uv - u*delta_v) / (v+delta_v)*v
>
>
>
> = ((delta_u)*v - u*delta_v) / (v+delta_v)*v

<br>

<a id="node-ewo9qkd"></a>

###### Quotient rule — proof (2/2): limit evaluation
<sub>Quy tắc thương — chứng minh (2/2): tính giới hạn</sub>

<p align="center"><kbd><img src="assets/lcpin33z3sq.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó ta tính delta(f) / delta(x) = delta(u/v) / delta(x) và lấy
> limit thì tử số trở thành u'v - uv'. Còn mẫu số, (v+delta_v).v trở
> thành v.v = v^2.

<br>

<a id="node-6vpz0g3"></a>

###### Negative powers — reciprocal rule derivative
<sub>Số mũ âm — đạo hàm của hàm nghịch đảo</sub>

<p align="center"><kbd><img src="assets/svluc2wbbag.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ của việc áp dụng quotient rule để tính d (1/v) / dx (chú ý v là
> hàm theo x v(x)), và cái này khác với d (1/x) / dx mà ta biết là bằng
> -1/x^2
>
>
>
> Vậy thì để tính cái này thì gs cho rằng nếu áp dụng d(u/v) với u = 1.
> thì theo công thức ta sẽ có:
>
>
>
> (u'v - uv') / v^2 với:
>
>
>
> u = 1 (tức u(x) = 1) thì du/dx, hay u' = 0. Do đó:
>
>
>
> d(u/v) = (0*v - 1*v') / v^2 = **-v'/v^2**
>
>
>
> Có thể thấy kết quả này tương tự như áp dụng chain rule:
>
>
>
> d(1/v) / dx. Đặt w = 1/v. Ta có dw / dx = dw / dv * dv / dx 
>
>
>
> Và với việc w = 1/v thì dw/dv = -1/v^2 
>
>
>
> Do đó kết quả trở thành **-1/v^2 * v'**

<br>

<a id="node-8q807o7"></a>

###### Negative powers — derivative of x^(-n)
<sub>Số mũ âm — đạo hàm của x^(-n)</sub>

<p align="center"><kbd><img src="assets/ge7arvdx4m.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ khác đó là tính derivative của x^-n hay 1/x^n.
>
>
>
> Áp dụng công thức mà ta vừa chứng minh d(1/v)/dx = -[v^(-2)]v'
>
>
>
> d(1/x^n) / dx = -{[x^n]^(-2)} * (x^n)' = -x^(-2n) * n * x^(n-1)
>
>
>
> = -x^(-2n + n - 1) * n = **-n * x^(-n-1)**

<br>

<a id="node-r3zq70n"></a>

###### Negative powers — extension to negative powers
<sub>Số mũ âm — mở rộng cho số mũ âm</sub>

<p align="center"><kbd><img src="assets/5zu08pznfdp.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì qua đó cho thấy rầng công thức d(x^n)/dx = n*x^(n-1)
> đúng với cả khi n âm

<br>

<a id="node-oohi6sz"></a>

###### Chain rule — motivation via composition
<sub>Quy tắc chuỗi — động lực từ hàm hợp</sub>

<p align="center"><kbd><img src="assets/5ke76qqpfq.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ học qua Composition Rule (hay Chain Rule):
>
>
>
> Ví dụ ta cần tính y = (sin(t)]^10 cũng có thể được viết là sin^10 (t)
> (gs nói khi ta thấy cách ghi như vậy thì phải hiểu nó là lũy thừa 10
> của sin(t))
>
>
>
> Thế thì ta sẽ đặt một biến trung gian. x = sin(t), khi đó y (từ việc
> đang là function theo t, trở thành function theo x): y = x^10

<br>

<a id="node-hmjvnnw"></a>

###### Chain rule — proof via difference quotients
<sub>Quy tắc chuỗi — chứng minh bằng tỉ số sai phân</sub>

<p align="center"><kbd><img src="assets/7wr3jsz3iwi.png" width="80%"></kbd></p>

> [!NOTE]
> Trước tiên gs chứng minh Chain Rule:
>
>
>
> Bắt đầu với delta_y / delta_t có thể được viết thành
> (delta_y / delta_x) * (delta_x / delta_t) 
>
>
>
> (vì ta có thể nhân và chia cho delta_x, là đại lượng khác 0).
>
>
>
> Thì khi lấy limit delta_t -> 0 thì vế trái theo định nghĩa chính
> là dy/dt. Còn vế phải sẽ trở thành dy/dx * dx/dt

<br>

<a id="node-m9bc55w"></a>

###### Chain rule — example 1: derivative of sin^10(t)
<sub>Quy tắc chuỗi — ví dụ 1: đạo hàm của sin^10(t)</sub>

<p align="center"><kbd><img src="assets/kvfemn9a2t.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ, áp dụng chain rule ta có thể tính bài toán trên như vầy.
> (ko có gì khó hiểu) chỉ là ta sẽ có dy/dx = 10x^9, dx/dt = cos(t)
> và thế x = sin(t) vào lại ta sẽ có 10*sin^9(t) cos(t)

<br>

<a id="node-cq3p2nf"></a>

###### Chain rule — example 2: derivative of sin(10t)
<sub>Quy tắc chuỗi — ví dụ 2: đạo hàm của sin(10t)</sub>

<p align="center"><kbd><img src="assets/c97o28hkf7n.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ 2, d sin(10t) / dt, thì tương tự ta cũng có thể đăt x = 10t, y =
> sin(x) và áp dụng Chain rule như vừa rồi để tính ra 10 cos(10t)

<br>

<a id="node-apra5s8"></a>

###### Chain rule — example 2: shortcut without intermediate variable
<sub>Quy tắc chuỗi — ví dụ 2: cách tính nhanh không đặt biến</sub>

<p align="center"><kbd><img src="assets/ymjpaig21dk.png" width="80%"></kbd></p>

> [!NOTE]
> Nhưng gs cho rằng ta có thể không cần đặt tên cho biến trung gian mà
> làm bước này trong đầu để có cách viết mà ta hay gặp trong các lớp 
> sau (không đặt tên cho biến trung gian sẽ nhanh hơn)
>
>
>
> d sin(10t) / dt = d sin(10t) / d (10t) * d(10t) / dt = cos(10t) * 10

<br>

<a id="node-mo4wb13"></a>

###### Higher derivatives — definition and cyclic example
<sub>Đạo hàm bậc cao — định nghĩa và ví dụ tuần hoàn</sub>

<p align="center"><kbd><img src="assets/vn2i1tb9cf.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói về higher derivative (đạo hàm bậc cao hơn (2)) thì đơn giản
> chỉ là tiếp tục tính derivative của derivative. 
>
>
>
> Ví dụ như hàm u = sin(x), thì u' = cos(x), và u'' = [cos(x)]' = -sin(x)
> để rồi u''' = (u'')' = (-sin(x))' = -cos(x). Và u'''', lúc này sẽ viết là u^(4)
> sẽ bằng (u''')' = -cos(x)]' = --sin(x) = sin(x)

<br>

<a id="node-jo2xxdp"></a>

###### Higher derivatives — differential operator notation d/dx and D
<sub>Đạo hàm bậc cao — ký hiệu toán tử vi phân d/dx và D</sub>

<p align="center"><kbd><img src="assets/li8llw5e0t.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs giới thiệu một số notation khác.
>
>
>
> Trong đó ta biết u' = du/dx và ta biết thêm ở đây là có thể còn
> một notation khác là (d/dx)u với ý nghĩa (d/dx) là một OPERATOR
> áp dụng vào function sẽ cho ra một function, và operator đó là
> "take derivative". 
>
>
>
> Và ta có thể dùng kí hiệu Du để represent d/dx. Nên ví dụ D(sin(x))
> chính là apply operator "take derivative" của hàm sin(x)

<br>

<a id="node-lwhl7ui"></a>

###### Higher derivatives — meaning of Leibniz notation d^2/dx^2
<sub>Đạo hàm bậc cao — Ý nghĩa ký hiệu Leibniz d^2/dx^2</sub>

<p align="center"><kbd><img src="assets/3htgfwdutd4.png" width="80%"></kbd></p>

> [!NOTE]
> Khi hiểu về notation (d/dx) là operator (take derivative) apply lên một
> function để cho ra một function mới. Thì ta sẽ hiểu u'' có thể được viết
> theo kiểu (d/dx)(du/dx) với ý nghĩa là apply "take derivative" (d/dx) lên
> function du/dx
>
>
>
> Và cũng bằng (d/dx) (d/dx) u với ý nghĩa là apply d/dx lên u, rồi apply
> d/dx lên kết quả đó.
>
>
>
> Để từ đó người ta có thể ghi thành (d/dx)^2 u và tiến xa hơn là
> d^2/(dx)^2 để rồi trở thành d^2 u / dx^2
>
>
>
> Và đây là khi ta cần nhớ những điều trên để hiểu d^2 u / dx^2 chính là
> (d/dx)(d/dx) u và đó là u'' chứ không phải hiểu dx^2 là d(x^2) là sai

<br>

<a id="node-vtahx42"></a>

###### Higher derivatives — operator notation D^n for higher orders
<sub>Đạo hàm bậc cao — ký hiệu toán tử D^n cho bậc cao</sub>

<p align="center"><kbd><img src="assets/s28o5vl0bvr.png" width="80%"></kbd></p>

> [!NOTE]
> Và với D là kí hiệu cho d/dx thì u'' cũng có thể thể hiện bằng D^2 u
>
>
>
> Tương tự u''' = d^3 u / dx^3 và cũng là D^3 u

<br>

<a id="node-hvuf4rw"></a>

###### Derivatives of x^n — the n-th derivative
<sub>Đạo hàm của x^n — đạo hàm cấp n</sub>

<p align="center"><kbd><img src="assets/b3167tlkg3.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ tính higher derivative của x^n.
>
>
>
> D x^n = (x^n)' = n*x^n-1
>
>
>
> D^2 x^n = (x^n)'' = (n*x^n-1)' = n(n-1)*x^n-2
>
>
>
> ...
>
>
>
> D^n x^n = (n(n-1).....2.1)*1 và đó chính là n! như vậy n'th derivative
> của x^n là constant có công thức n!

<br>

<a id="node-f04zz6v"></a>

###### Derivatives of x^n — the (n+1)-th derivative
<sub>Đạo hàm của x^n — đạo hàm cấp n+1</sub>

<p align="center"><kbd><img src="assets/prkbavmzwrm.png" width="80%"></kbd></p>

> [!NOTE]
> Và cũng vì vậy mà (n+1)'th derivative của x^n là derivative
> của constant và chính là bằng 0

<br>


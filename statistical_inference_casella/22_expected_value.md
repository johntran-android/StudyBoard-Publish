# 2.2 Expected Value

📊 **Progress:** `7` Notes | `10` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**7 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Definition 2.2.1 — Expected value and LOTUS** · Định nghĩa 2.2.1 — Giá trị kỳ vọng và LOTUS |
| 1 | [Definition 2.2.1 — definition and LOTUS formula](#node-p3585vu)<br><sub>Định nghĩa 2.2.1 — định nghĩa và công thức LOTUS</sub> |
| | **Example 2.2.2 — Expected value of exponential distribution** · Ví dụ 2.2.2 — Kỳ vọng của phân phối mũ |
| 2 | [Example 2.2.2 — calculation using integration by parts](#node-1098w9n)<br><sub>Ví dụ 2.2.2 — tính toán bằng tích phân từng phần</sub> |
| | **Example 2.2.3 — Expected value of binomial distribution** · Ví dụ 2.2.3 — Kỳ vọng của phân phối nhị thức |
| 3 | [Example 2.2.3 — derivations using indicator variables and PMF](#node-didrq3g)<br><sub>Ví dụ 2.2.3 — các cách tính dùng biến chỉ thị và PMF</sub> |
| | **Example 2.2.4 — Nonexistence of Cauchy mean** · Ví dụ 2.2.4 — Phân phối Cauchy không tồn tại kỳ vọng |
| 4 | [Example 2.2.4 — undefined mean and divergence of E\|X\|](#node-d6kf31i)<br><sub>Ví dụ 2.2.4 — kỳ vọng không tồn tại và E\|X\| phân kỳ</sub> |
| | **Theorem 2.2.5 — Properties of expected values** · Định lý 2.2.5 — Các tính chất của kỳ vọng |
| 5 | [Theorem 2.2.5 — linearity and origin from integral properties](#node-qcu1zka)<br><sub>Định lý 2.2.5 — tính tuyến tính và nguồn gốc từ tích phân</sub> |
| | **Best predictor — Minimizing mean squared error** · Giá trị dự đoán tốt nhất — Cực tiểu hóa sai số toàn phương trung bình |
| 6 | [Best predictor — minimizing E(X - b)² via calculus](#node-0loinmk)<br><sub>Giá trị dự đoán tốt nhất — cực tiểu hóa E(X - b)² bằng giải tích</sub> |
| | **LOTUS example — Expected value of -log(X)** · Ví dụ LOTUS — Kỳ vọng của -log(X) |
| 7 | [LOTUS example — calculating E-log(X) via integration by parts](#node-4yspyxx)<br><sub>Ví dụ LOTUS — tính E-log(X) bằng tích phân từng phần</sub> |

---

<a id="node-5atvgfg"></a>

<br>

<a id="node-p3585vu"></a>

## Definition 2.2.1 — definition and LOTUS formula
<sub>Định nghĩa 2.2.1 — định nghĩa và công thức LOTUS</sub>

<p align="center"><kbd><img src="assets/vfpho733uxj.png" width="80%"></kbd></p>

> [!NOTE]
> Từ stat110 mình đã nghe gs Blistein nói về bản chất của expected value
> chỉ là average / mean. Là cách ta có một con số summarize thông tin
> của distribution.
>
>
>
> Về cụ thể hơn nó là weighted average, các possible values của r.v
> với weight là xác suất tương ứng.
>
>
>
> Nên nếu X là discrete r.v có các possible values x1,x2..thì:
>
>
>
> EX = Σi xP(X=x). 
>
>
>
> Với continuous case thì công thức tương ứng là ∫-inf:inf xfX(x)dx
>
>
>
> Ở đây gs đưa công thức của Eg(X), trong stat110, ta sẽ có thể dùng
> LOTUS (law of unconcious statitician): để tính Eg(X) chỉ cần dùng
> pdf/pmf của X thay vì của g(X):
>
>
>
> Eg(X) = Σi g(x)P(X=x) hoặc ∫-inf:inf g(x)fX(x)dx

**🔗 See also:** [Asymptotics of M-estimators — efficiency tradeoff: ARE vs MLE](./102_robustness.md#node-wzfdc2h) · [Score test — definition and zero mean of score statistic](./103_hypothesis_testing.md#node-wzyceag)

<br>

<a id="node-1098w9n"></a>

### Example 2.2.2 — calculation using integration by parts
<sub>Ví dụ 2.2.2 — tính toán bằng tích phân từng phần</sub>

<p align="center"><kbd><img src="assets/kxtm25lbr5t.png" width="80%"></kbd></p>

> [!NOTE]
> Tính EX của Expo(λ)
>
>
>
> pdf fX(x) = (1/λ) e^-x/λ (trong stat110 đã biết về cách xây dựng  pdf của
> expo)
>
>
>
> x ≥ 0, λ > 0
>
>
>
> EX = ∫0:inf x (1/λ) e^-x/λ dx
>
>
>
> Tạm thời bỏ qua cái limit của tích phân trước cho gọn. Ta sẽ dùng
> integration by part để tính tích phân này: ∫ x (1/λ) e^-x/λ dx
>
>
>
> Lập luận của i.b.p thì biết rồi, xuất phát từ d(uv) = (du)v + udv
>
>
>
> ⇨ ∫d/dx u(x)v(x) = ∫v(x) d/dx u(x) + ∫u(x) d/dx v(x)
>
>
>
> u(x)v(x) = ∫v(x)u'(x)dx + ∫u(x) v'(x)dx
>
>
>
> ⇨ **∫u(x) v'(x)dx  = u(x)v(x) - ∫v(x)u'(x)dx** 
>
>
>
> ∫ x (1/λ) e^-x/λ dx:
>
>
>
> Đặt u(x) = x ⇨ u'(x) = 1
>
>
>
> v(x) = e^-x/λ  ⇨ v'(x) = d/dx v(x) = d/dx e^-x/λ
>
>
>
> = d/d(-x/λ) e^-x/λ . d/dx (-x/λ)
>
>
>
> = e^-x/λ . (-1/λ) = - (1/λ) e^-x/λ
>
>
>
> ⇨ - (1/λ) e^-x/λ = - v'(x)
>
>
>
> ∫ x (1/λ) e^-x/λ dx = ∫ u(x) [-v'(x)] = - ∫ u(x) v'(x)
>
>
>
> theo i.b.p = u(x)v(x) - ∫v(x)u'(x)dx
>
>
>
> = - [x e^-x/λ - ∫e^-x/λ dx ]
>
>
>
> = - x e^-x/λ + ∫e^-x/λ dx
>
>
>
> = - x e^-x/λ + (-λ) e^-x/λ dx
>
>
>
> (vì - λ e^- x/λ là nguyên hàm của e^-x/λ, do d/dx [- λ e^- x/λ]
>
>
>
> = - λ d/dx e^- x/λ = - λ d/d(-x/λ) e^-x/λ . d/dx (-x/λ)
>
>
>
> = - λ e^-x/λ . (-/λ) = e^-x/λ )
>
>
>
> Rồi vậy ta có - xe^-x/λ - λ e^-x/λ = - (x + λ) e^-x/λ
>
>
>
> Áp dụng cận tích phân vô:
>
>
>
> EX =  - (x + λ) e^-x/λ | 0: inf
>
>
>
> Khi x → inf thì -x → -inf ⇨ e^-x/λ → 0 ⇨ - (x + λ) e^-x/λ → 0
>
>
>
> Khi x → 0 thì - (x + λ) e^-x/λ → - λ
>
>
>
> Vậy EX = 0 - ( - λ) = λ
>
> Stat110 ta đã học về story của Expo: Nó sẽ có câu chuyện như sau:
>
>
>
> Thời gian gian chờ đến khi có email tới. Với bối cảnh là: Số email gửi tới trong
> khoảng thời gian [0, t] sẽ tuân theo Poisson(λt), điều này có nghĩa là với fixed value
> λ, thì t càng lớn thì số email nhận được trong khoảng thời gian đó có thể sẽ tăng lên,
> vì khi đó nó là Poisson r.v với rate lớn hơn.
>
>
>
> Và Poisson rv thì pmf của nó là P(X=k) = e^-λ λ^k / k! λ > 0 và k = 0,1..
>
>
>
> Thế thì để xây dựng distribution cụ thể là cdf của T = "thời gian chờ cho đến khi có
> email đầu tiên", như thường lệ ta sẽ bắt đầu với ý nghĩa của CDF: FT(t) = P(T ≤ t).
>
>
>
> THế thì xét event T ≤ t mang ý nghĩa là, thời gian chờ để nhận email đầu tiên nhỏ
> hơn hoặc bằng t, nói cách khác là trước mốc t đã có email tới thì complement của nó
> đương nhiên là T > t: Phải sau mốc t thì mới có email
>
>
>
> Ta sẽ tìm cách thể hiện nó, liên hệ nó với pmf của Poisson.
>
>
>
> Vậy thì nói số email nhận được trong khoảng thời gian (0,t) sẽ là một Poisson(λt), thì
> pmf X = x sẽ có ý nghĩa là trong khoảng thời gian (0,t) ta nhận được x email.
>
>
>
> Từ đó, dễ thấy rằng, event X = 0 sẽ có nghĩa là [trong khoảng thời gian 0,t ta chả
> nhận được email nào, và cái này chính là cùng ý nghĩa với event T > t
>
>
>
> Vậy (T > t) = (X = 0)
>
>
>
> Bàn thêm một chút về bản chất: Ta nhớ random variable chỉ là function map giữa
> possible outcome trong sample space gốc Ω với possible value trong sample space
> mới. Nên:
>
>
>
> (X = 0) = {s ∈ Ω: X(s) = 0} thì s ở trong tập này chính là mọi khả năng mà khiến trước
> mốc t chưa có email nào tới, đương nhiên nó sẽ có vô số outcome, ví dụ như email
> tới lúc t + 1 giây, hoặc tới túc t + 0.000001 giây. Tất cả bọn chúng đều được map với
> 0 bởi X.
>
>
>
> Và chú ý rằng X sẽ có distribution tùy thuộc vài t. Tức nếu xét t1, t2 khác nhau thì X1
> ~Poisson(λt1) sẽ có distribution khác X2 ~Pois(λt2).
>
>
>
> Thế thì quay lại đây, tất cả những possible outcome trong tập {s ∈ Ω: X(s) = 0} đều
> cũng sẽ được map bởi T cho ra số > t. Do đó chúng cũng nằm trong tập này: {s ∈ Ω:
> T(s) > 0}.  Và vì vậy {s ∈ Ω: X(s) = 0} = {s ∈ Ω: T(s) > 0}
>
>
>
> Do đó P(T > t) = P(X = 0) (vì bản chất đều là P({s ∈ Ω: X(s) = 0}), hay P({s ∈ Ω: T(s) >
> 0}), tức là đều quy ra là xác suất của cùng một tập possible outcome trong sample
> space gốc)
>
>
>
> Tới đây ta được phép dùng pmf của X ~ Pois(λt): P(X = 0) = e^-(λt) . (λt)^0 / 0! = **e^-λt**
>
>
>
> Vậy P(T < t) = 1 - P(T > t) = **1 - e^-λt** , chính là CDF của Expo λ
>
>
>
> Để có pdf chỉ việc lấy đạo hàm theo t: Xuất phát từ gốc rễ là đây: Theo định nghĩa
> CDF FT(t) là P(T < t) cũng là P(-inf < T < t). Với pdf, và  công cụ tích phân cho phép
> ta tính nó bằng ∫-inf:t fT(z)dz. Như vậy FT(t) = ∫-inf:t fT(z)dz. Thế rồi, FTC 2 nói rằng:
> Hễ khi nào ta có hàm G(x) định nghĩa bởi ∫a:x f(z)dz thì d/dx G(x) = f(x). Vậy theo
> FTC 2 ta có d/dt FT(t) = fT(t). Và như vậy ta có quyền đạo hàm theo t của FT để có
> pdf fT
>
>
>
> d/dt FT(t) = d/dt (1 - e^-λt) = d/dt -e^-λt = - d/dt e^-λt = - [d/d e^-λt  e^-λt] . [d/dt -λt]
>
>
>
> (chain rule)
>
>
>
> = - e^-λt (-λ) = **λ e^(-λt)
>
>
>
> Vậy fT(t) = λ e^(-λt)
>
>
>
> Ở ĐÂY CÓ CHÚ Ý DỄ GÂY LÚ: TRONG STAT110, GIÁO SƯ BLISTEINT DÙNG
> CÁCH NOTION LÀ Expo(λ) sẽ có pdf là λe^(-λt) như mình vừa làm.
>
>
>
> CÒN TRONG SÁCH CASELLA BERGER THÌ NOTATION KHÁC, là HỌ GỌI Expo(β)
> sẽ có pdf là (1/β) e^(-t/β)** 
>
>
>
> Khác biệt là: theo stat110, λ là rate: là xác suất xảy ra của event trong bối cảnh là có
> rất nhiều trial nhưng tỉ lệ xảy ra thấp. Giống như trong câu chuyện chờ email thì λ 
> là xác suất email gửi đến trong một đơn vị thời gian. Để rồi N(t) là số email nhận được
> trong khoảng thời gian (0, t) sẽ tỉ lệ thuận với thời gian: thời gian càng dài xác suất nhận
> được email càng lớn. N(t) là một Pois(λt)
>
>
>
> Còn khi ghi theo Casella Pois(β) có pdf = (1/β) e^-t/β thì β là scale factor,  = 1/rate = 1/λ
>
>
>
> Thành ra nếu theo Stat110 thì mean sẽ là 1/λ
>
>
>
> Còn theo Casella thì mean là β
>
>
>
> Và cdf khi đó là F(x) = 1 - e^-x/λ

**🔗 See also:** [Moments and variance — definition and interpretation of variance](./23_mgf.md#node-xx7gpce)

<br>

<a id="node-didrq3g"></a>

#### Example 2.2.3 — derivations using indicator variables and PMF
<sub>Ví dụ 2.2.3 — các cách tính dùng biến chỉ thị và PMF</sub>

<p align="center"><kbd><img src="assets/rxf81mxbmx9.png" width="80%"></kbd></p>

> [!NOTE]
> Trong Stat110 mình đã biết tới vài cách để tính mean của Bin(n, p)
> mà cách dễ nhất chính là:
>
>
>
> Dùng story của X~Bin(n,p) là Σ của n Bern(p) i.i.d indicator random
> variable I1, I2,....In
>
>
>
> Do đó EX = E(Σi Ii) dùng linearity = Σi EIi và với Bern(p) rv, EIi = p
> (dễ chứng minh: EIi = 1*p + 0*(1-p) = p)
>
>
>
> Vậy EX = Σi p = np
>
>
>
> Cách hai là dùng công thức của EX:
>
>
>
> fX(x) = P(X = x) = (n choose x) p^x q^(1-x)
>
>
>
> Lập luận cực nhanh pmf của Bin(n, p): (X=x) là event "trong n Bern
> trial có k success, n-x failure. Nên nó là intersection của của n event
> này. Mà chúng độc lập nên P = tích P. với k event success có xác suất
> xảy ra là p, còn n-x event failure có xác suất q. Nhưng có tới n choose x
> cách chọn một bộ vị trí của các success event.
>
>
>
> EX = Σx x(n choose x)p^xq^(n-x)
>
>
>
> Dùng identity x(n choose x) = (n)(n-1 choose x-1): Cái này story proof
> là: Để có n người, và ta muốn đếm số cách thực hiện việc chọn 
> group có k người với một leader mỗi group.
>
>
>
> Cách 1: Chọn một group có k người: Có (n choose k) cách chọn set 
> k người. Với mỗi cách chọn group đều có k cách chọn leader. 
> ⇨ có (n choose k)k cách
>
>
>
> Cách 2: Chọn leader trước: có n cách. Sau đó chọn k-1 người để tạo
> group: Có (n-1 choose k-1) cách chọn. ⇨ n(n-1 choose k-1) cách
>
>
>
> Và dĩ nhiên kết quả phải bằng nhau: (n choose k)k = n(n-1 choose k-1)
>
>
>
> ====
>
>
>
> Vậy Σx=0:n n(n-1 choose x-1)p^x(1-p)^(n-x)
>
>
>
> Tới đây đặt y = x - 1
>
>
>
> Σy=1:n-1 n(n-1 choose y)p^(y+1)(1-p)^(n-1-y)
>
>
>
> = np **Σy=1:n-1 (n-1 choose y)p^y(1-p)^(n-1-y)**
>
>
>
> Tới đây có hai cách: 
>
>
>
> C1: Áp dụng nhị thức newton: (a + b)^n = Σk=0:n (n choose k)a^n-kb^k
>
>
>
> ⇨ Σy=1:n-1 (n-1 choose y)p^y(1-p)^(n-1-y) chính là a = p, b = 1 - p
>
>
>
> và = (p + 1 - p)^n-1 = 1
>
>
>
> C2: Để ý (n-1 choose y)p^y(1-p)^(n-1-y) chính là pmf của Y~Bin(n-1, p)
> và Σy=1:n-1 (n-1 choose y)p^y(1-p)^(n-1-y) là tổng pmf của Y ở mọi
> possible values (các Y = X - 1 sẽ có possible values từ 1, 2...k
>
>
>
> Kết quả là = np

<br>

<a id="node-d6kf31i"></a>

##### Example 2.2.4 — undefined mean and divergence of E|X|
<sub>Ví dụ 2.2.4 — kỳ vọng không tồn tại và E|X| phân kỳ</sub>

<p align="center"><kbd><img src="assets/ycx04e6kda.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nbc7b8odq0i.png" width="80%"></kbd></p>

> [!NOTE]
> Một cái mà stat110 gs Blizstein đã từng đề cập là với Cauchy distribution
> nó là cái distribution quỷ quái với nhiều đặc điểm kì cục. Một trong số đó
> là ko tồn tại mean.
>
>
>
> pdf của nó là fX(x) = (1/π) 1/(1 + x²),  x ∈ (-inf: inf)
>
>
>
> (QUAY LẠI SAU ĐỂ CHỨNG MINH PDF CỦA CAUCHY VỐN TRONG
> STAT110 HƠI RẮC RỐI)
>
>
>
> Đoạn chứng minh E|X| = inf cũng dễ hiểu, nhưng CHƯA HIỂU TẠI
> SAO LẠI TÍNH E|X| MÀ KO TÍNH EX
>
> QUAY LẠI SAU

**🔗 See also:** [Moments of a ratio — mean and variance formulas](./55_convergence_concepts.md#node-oj905vr)

<br>

<a id="node-qcu1zka"></a>

###### Theorem 2.2.5 — linearity and origin from integral properties
<sub>Định lý 2.2.5 — tính tuyến tính và nguồn gốc từ tích phân</sub>

<p align="center"><kbd><img src="assets/kvwh17hdwyc.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/oh5kswu8rgl.png" width="80%"></kbd></p>

> [!NOTE]
> Trong stat110 đã biết tính linearity của expectation và còn các tính chất
> khác  mà phần lớn đều xuất phát từ tính chất của integral hoặc Σ
>
>
>
> Chứng minh rất đơn giản, chỉ dựa vào tính additivity của integral (với
> contiunous rv)  cũng như Σ (với discrete rv)

<br>

<a id="node-0loinmk"></a>

###### Best predictor — minimizing E[(X - b)²] via calculus
<sub>Giá trị dự đoán tốt nhất — cực tiểu hóa E[(X - b)²] bằng giải tích</sub>

<p align="center"><kbd><img src="assets/ek114duh5aw.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ở đây nói về MỘT CÁCH NHÌN NHẬN nữa về EX: Đó là CON SỐ
> DỰ ĐOÁN TỐT NHẤT CHO X.
>
>
>
> Vì sao vậy, đó là vì giả sử ta cho một con số b, và tính khoảng cách từ nó
> đến X bằng (X - b)² (ta sẽ bình phương vì không muốn ảnh hưởng vấn
> đề về dấu, ta có thể dùng trị tuyệt đối nhưng có quyền dùng bình phương)
> Vậy thì, nếu b CÀNG GẦN X, THÌ RÕ RÀNG DISTANCE NÀY SẼ CÀNG 
> NHỎ và khi đó b sẽ càng predict tốt cho x 
>
>
>
> Vậy nếu ta chứng minh EX là cái khiến minimize cái distance này, thì ta đã
> chứng minh là EX là cái predict tốt nhất cho X.
>
>
>
> Do đó bài toán sẽ là: minimize E[(X - b)²] / Chú ý E[(X - b)²] sẽ chỉ phụ thuộc
> b, chứ nếu minimize (X - b)² thì nó có phụ thuộc X nữa. (tạm hiểu vậy)
>
>
>
> Thử làm theo Calculus:
>
>
>
> Assume X là discrete rv.: 
>
>
>
> Vậy ta đối diện hàm f(b) = E[(X - b)²] = Σx (x - b)²fX(x) | fX là pmf
>
>
>
> d/db f(b) = d/db [Σx (x - b)²fX(x)] = Σx d/db (x - b)²fX(x)
>
>
>
> = Σx fX(x) d/db (x - b)² = Σx fX(x) d/d(x - b) (x - b)² . d/db (x - b)
>
>
>
> = Σx fX(x) 2(x - b) . (-1) = -2 Σx fX(x) (x - b) 
>
>
>
> First order optimality necessary condition: d/db f(b) = 0 ⇔ -2 Σx fX(x) (x - b)  = 0
>
>
>
> ⇔ Σx fX(x) (x - b) = 0 ⇔ Σx [fX(x)x - fX(x)b] = 0
>
>
>
> ⇔ Σx fX(x)x - Σx fX(x)b = 0
>
>
>
> ⇔ Σx fX(x)x = Σx fX(x)b 
>
>
>
> ⇔ Σx fX(x)x = b Σx fX(x) 
>
>
>
> ⇔ EX = b . 1 | Σx fX(x)  = 1 do tính valid của pmf, còn vế trái chính là EX
>
>
>
> Với continuous:
>
>
>
> f(b) = E[(X - b)²] = ∫-inf:inf (x - b)²fX(x)dx | fX là pdf
>
>
>
> d/db f(b) = d/db ∫-inf:inf (x - b)²fX(x)dx
>
>
>
> và stat110 đã biết ta có thể đưa đạo hàm vào trong tích phân khi có well-behave
> function (ở đây assum fX là như vậy)
>
>
>
> = ∫-inf:inf [d/db (x - b)²fX(x)] dx
>
>
>
> = ∫-inf:inf [fX(x) d/db (x - b)²] dx
>
>
>
> = ∫-inf:inf [fX(x) 2(x - b) (-1)] dx
>
>
>
> = -2 ∫-inf:inf [fX(x) (x - b)] dx
>
>
>
> = -2 ∫-inf:inf [fX(x)x - fX(x)b] dx
>
>
>
> d/db f(b) = 0 ⇔ -2 ∫-inf:inf [fX(x)x - fX(x)b] dx = 0
>
>
>
> ⇔  ∫-inf:inf [fX(x)x - fX(x)b] dx = 0
>
>
>
> ⇔  ∫-inf:inf fX(x)xdx - ∫-inf:inf fX(x)b dx = 0
>
>
>
> ⇔  ∫-inf:inf fX(x)xdx = ∫-inf:inf fX(x)b dx 
>
>
>
> ⇔  EX = b ∫-inf:inf fX(x) dx  = b Chứng minh xong.
>
>
>
> Còn ở trong sách thì cách làm rất đơn giản cũng cho thấy b khiến f(b) nhỏ
> nhất chính là EX
>
> QUAY LẠI SAU VỚI MEDIAN

**🔗 See also:** [Theorem 7.3.31 — statement & recipe: minimizing posterior expected loss](./73_methods_of_evaluating_estimators.md#node-xatzdyv)

<br>

<a id="node-4yspyxx"></a>

###### LOTUS example — calculating E[-log(X)] via integration by parts
<sub>Ví dụ LOTUS — tính E[-log(X)] bằng tích phân từng phần</sub>

<p align="center"><kbd><img src="assets/ldszi320ge7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rbctuhx36zl.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này nói điều quá dể hiểu sau khi học stat110, tính Eg(X) dĩ nhiên
> là ta có thể tìm pdf / pmf của Y = g(X) rồi tính EY. Nhưng lotus cho phép ta
> chỉ việc tính Eg(X) với pdf / pmf của X
>
>
>
> Ở đây có ví dụ đơn giản. tính Eg(X) = E -log(X) với X ~ unif(0,1)
> thì cách đầu tiên là dùng lotus: Eg(X) = ∫-inf:inf g(x)fX(x)dx
>
>
>
> = ∫0:1 -log(x).1.dx 
>
>
>
> Tới đây ta sẽ dùng integration by part để tính. Về i.b.p thì không có cách
> gì tốt hơn là lập luận nguồn gốc của nó:
>
>
>
> Đó là từ việc tính đạo hàm của tích: (uv)' = u'v + uv'
>
>
>
> Hay thể hiện rõ hơn nếu u,v là hàm theo x:
>
>
>
> d/dx [u(x)v(x)] = [d/dx u(x)] v(x) + u(x) [d/dx v(x)]
>
>
>
> hay (uv)'(x) = u'(x)v(x) + u(x)v'(x)
>
>
>
> Thể hiện dạng vi phân: d(uv) = du v + v du
>
>
>
> Thế thì tích phân hai vế của 1:
>
>
>
> ∫[d/dx u(x)v(x)]dx = ∫{[d/dx u(x)]v(x) + u(x)[d/dx v(x)]}dx
>
>
>
> ∫[d/dx u(x)v(x)]dx = ∫[d/dx u(x)]v(x)dx + ∫u(x)[d/dx v(x)]dx
>
>
>
> Vế trái đương nhiên sẽ là u(x)v(x). Vì sao? vì theo định nghĩa nguyên
> hàm: ∫f(x)dx sẽ là hàm G(x) sao cho d/dx G(x) = f(x). 
>
>
>
> Vậy ta có:
>
>
>
> u(x)v(x) = ∫u'(x)v(x)dx + ∫u(x)v'(x)dx
>
>
>
> ⇔ **∫u(x)v'(x)dx = u(x)v(x) - ∫u'(x)v(x)dx 
>
>
>
> ∫udv = uv - ∫vdu
>
>
>
> Đây chính là công thức của integration by part**
>
>
>
> Vậy áp dụng vào đây ta đang cần tính - ∫0:1 log(x) 1 dx 
>
>
>
> Đặt u(x) = log(x) ⇨ u'(x) = 1/x 
>
>
>
> và v(x) = x ⇨ v'(x) = 1 khi đó tích phân cần tìm
>
>
>
> chính là ∫log(x)dx (= ∫u(x)v'(x)dx) = log(x).x - ∫ (1/x) x dx
>
>
>
> = log(x).x - ∫dx
>
>
>
> Vậy ∫log(x)dx = xlog(x) - ∫dx 
>
>
>
> Thay cận vào ∫0:1 log(x)dx = xlog(x)|0:1 - ∫0:1dx = xlog(x)|0:1 - x|0:1
>
>
>
> = 1.log(1) - 1 = 0 - 1 = **-1
>
>
>
> Nhớ là còn số -1 ở trước nên kết quả là 1**
>
>
>
> Vậy E (-log(X)) = 1
>
>
>
> Kết quả này có thể diễn giải cách khác:
>
>
>
> đó là Y = -log(X) thì Y có cdf là F(Y(y) = 1 - e^-y
>
>
>
> nên pdf fY(y) = d/dy F(y) = d/dy (1 - e^-y) = - d/d(-y) e^-y . d/dy -y
>
>
>
> = - (e^-y) (-1) = e^-y
>
>
>
> Và kết quả này cho thấy Y ~ Expo(1) vì Expo(λ) có pdf fY(y) = **λ(e^-y)**.
>
>
>
> Và với Expo(λ) ta đã chứng minh expected value của nó chính là λ
>
>
>
> Để chứng minh thì cũng tính 
>
>
>
> Do đó ở đây EY = 1

<br>


# 4.6 Multi-variate Distribution

📊 **Progress:** `22` Notes | `28` Screenshots | `12` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**23 note · 1 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Multivariate random vectors** · Vector ngẫu nhiên đa biến | |
| 1 | [Multivariate vectors — motivation from bivariate to multivariate](#node-z3s9u2p)<br><sub>Vector đa biến — động lực từ hai biến sang đa biến</sub> |  |
| 2 | [Multivariate vectors — discrete random vectors and joint PMF](#node-kno8x44)<br><sub>Vector đa biến — vector ngẫu nhiên rời rạc và PMF đồng thời</sub> |  |
| 3 | [Multivariate vectors — scalar functions of vectors and LOTUS](#node-96puc6j)<br><sub>Vector đa biến — hàm vô hướng của vector và LOTUS</sub> |  |
| 4 | [Multivariate vectors — marginal and conditional distributions](#node-rh0qyqi)<br><sub>Vector đa biến — phân phối biên và có điều kiện</sub> |  |
| | **Continuous multivariate distribution example** · Ví dụ phân phối liên tục đa biến | |
| 5 | [Continuous example — joint PDF normalization and event probability](#node-nr41f74)<br><sub>Ví dụ liên tục — chuẩn hóa PDF đồng thời và xác suất biến cố</sub> |  |
| 6 | [Continuous example — marginal PDF and joint expectation](#node-o4skwck)<br><sub>Ví dụ liên tục — PDF biên và kỳ vọng tích</sub> |  |
| 7 | [Continuous example — conditional PDF](#node-6widx3r)<br><sub>Ví dụ liên tục — PDF có điều kiện</sub> |  |
| | **Multinomial distribution** · Phân phối đa thức | |
| 8 | [Multinomial distribution — definition and joint PMF](#node-ywhue8g)<br><sub>Phân phối đa thức — định nghĩa và PMF đồng thời</sub> |  |
| 9 | [Multinomial distribution — example of rolling a biased die](#node-gbjb2zx)<br><sub>Phân phối đa thức — ví dụ tung xí ngầu không đều</sub> |  |
| 10 | [Multinomial distribution — multinomial Theorem and total probability](#node-4mnv9w1)<br><sub>Phân phối đa thức — định lý Đa thức và tổng xác suất bằng một</sub> |  |
| 11 | [Multinomial distribution — marginal distribution is Binomial](#node-12z2ovs)<br><sub>Phân phối đa thức — phân phối biên là phân phối Nhị thức</sub> |  |
| 12 | [Multinomial distribution — conditional distribution of subvectors](#node-ffhuho6)<br><sub>Phân phối đa thức — phân phối có điều kiện của vector con</sub> |  |
| 13 | [Multinomial distribution — negative covariance between components](#node-00f7vz9)<br><sub>Phân phối đa thức — hiệp phương sai âm giữa các thành phần</sub> |  |
| | **Mutual independence of random vectors** · Độc lập tương hỗ của vector ngẫu nhiên | |
| 14 | [Mutual independence — definition for random vectors](#node-ag4s266)<br><sub>Độc lập tương hỗ — định nghĩa cho vector ngẫu nhiên</sub> |  |
| 15 | [Mutual independence — comparison with pairwise independence](#node-reqi8yp)<br><sub>Độc lập tương hỗ — so sánh với độc lập từng cặp</sub> |  |
| | **MGFs of sums of independent variables** · MGF của tổng các biến độc lập | |
| 16 | [MGFs of sums — expectations of products and MGF of sums](#node-151qbd1)<br><sub>MGF của tổng — kỳ vọng tích và MGF của tổng</sub> |  |
| 17 | [MGFs of sums — sum of independent Gamma variables](#node-08ciur5)<br><sub>MGF của tổng — tổng các biến Gamma độc lập</sub> |  |
| | **Corollary 4.6.9 — MGF of linear combinations** · Hệ quả 4.6.9 — MGF của tổ hợp tuyến tính | |
| 18 | [Corollary 4.6.9 — statement and proof](#node-wv5kgnt)<br><sub>Hệ quả 4.6.9 — phát biểu và chứng minh</sub> |  |
| 19 | [Corollary 4.6.9 — proof that linear combinations of normals are normal](#node-uaywczk)<br><sub>Hệ quả 4.6.9 — chứng minh tổ hợp tuyến tính biến chuẩn là chuẩn</sub> | [▶ Video 1](https://www.youtube.com/watch?v=Aq3dsND50OA)<br><sub>Tại sao tổ hợp tuyến tính biến Normal độc lập là Normal?</sub> |
| | **Generalizing independence criteria** · Khái quát tiêu chuẩn độc lập | |
| 20 | [Independence criteria — factorization theorem and transformations](#node-hvcrd7p)<br><sub>Tiêu chuẩn độc lập — định lý tách nhân tử và phép biến đổi</sub> |  |
| | **Multivariate transformations** · Phép biến đổi đa biến | |
| 21 | [Multivariate transformations — generalization of non one-to-one transformations](#node-mokq7p0)<br><sub>Phép biến đổi đa biến — khái quát biến đổi không đơn ánh</sub> |  |
| 22 | [Multivariate transformations — example](#node-cdhes1j)<br><sub>Phép biến đổi đa biến — ví dụ áp dụng</sub> |  |
| | **Order statistics** · Thống kê thứ tự | |
| 23 | [Order statistics — introduction](#node-7d519ii)<br><sub>Thống kê thứ tự — giới thiệu</sub> |  |

---

<a id="node-1ndxf47"></a>

<br>

<a id="node-z3s9u2p"></a>

## Multivariate vectors — motivation from bivariate to multivariate
<sub>Vector đa biến — động lực từ hai biến sang đa biến</sub>

<p align="center"><kbd><img src="assets/49m6x5y8wn4.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là đầu chương ta đã nói về việc khi lấy mẫu / chọn ngẫu nhiên 
> một người, thì ta có thể có 4 chỉ số chiều cao, cân năng, nhiệt độ và
> huyết áp. Nên ta sẽ mở rộng bivariate random vector sang multivariate
>
>
>
> 𝐗 = (X1, X2, X3, X4)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác ý tưởng mở đầu từ vector ngẫu nhiên hai chiều (bivariate) sang nhiều chiều (multivariate) thông qua ví dụ thực tế.
>
> **✓ Strengths**
> - Nắm bắt chính xác bản chất của việc tổng quát hóa từ vector hai chiều (X, Y) lên vector ngẫu nhiên n chiều (multivariate random vector) qua ví dụ 4 biến.
>
> **💡 Deeper notes**
> - Trong thống kê và đại số tuyến tính đa biến sau này, các vector ngẫu nhiên thường được quy ước ở dạng vector cột để thuận tiện cho các phép toán ma trận hiệp phương sai.

<br>

<a id="node-kno8x44"></a>

### Multivariate vectors — discrete random vectors and joint PMF
<sub>Vector đa biến — vector ngẫu nhiên rời rạc và PMF đồng thời</sub>

<p align="center"><kbd><img src="assets/8ojya0tt9wq.png" width="80%"></kbd></p>

> [!NOTE]
> Khái quát hơn, ta có multivariate random vector 𝐗 = (X1, ...Xn).
>
>
>
> với 𝐱 = (x1,...xn) là một sample, tức là một observed value của 𝐗, (giống như possible value x của X vậy)
>
>
>
> Tiếp gs nói 𝐗 có sample space là ⊂ của R^n, là sao nhỉ? → Thì đúng rồi, 𝐗 = (X1, X2...Xn), bản chất của nó là n function, mapping từ original sample space Ω → R, tức là với possible outcome s khác nhau, 𝐱 = 𝐗(s) sẽ mang các giá trị khác nhau (X1(s), X2(s), ...Xn(s)) khác nhau làm thành tập các R^n vector dĩ nhiên là subset của R^n.
>
>
>
> Nếu X1, X2,..Xn chỉ có các giá trị rời rạc, thì tức là với các s trong Ω, thông qua 𝐗, chỉ được map với các giá trị rời rạc trong R^n. Do đó tập các possible value 𝐱 của 𝐗, sẽ chỉ chứa các vector R^n xi rời rạc, tuy số lượng có thể infinite, nhưng vẫn có tính countable.
>
>
>
> Khi đó, ta có định nghĩa của hàm joint pmf của (X1, ...Xn):
>
>
>
> f(𝐱) = f(x1,x2...xn) = P(X1=x1,...Xn=xn) = P(𝐗=𝐱)
>
>
>
> nên từ đó ta có P(𝐗 ∈ A) = Σ𝐱 ∈A f(𝐱). Là sao?
>
>
>
> Nhớ lại với univariate case, tức discrete random variable X.
>
>
>
> Như đã biết, bản chất cuả nó là function mapping possible outcome s trong original sample space Ω và R, trong trường hợp này, sẽ chỉ là nhưng discrete value trong R.
>
>
>
> Do đó, tập những possible value của X, sẽ là tập các giá trị rời rạc x1,x2... {X(s) ∈ R: s ∈ Ω)
>
>
>
> Khi đó người ta sẽ định nghĩa pmf fX(x), như sau, giá trị hàm fX tại x sẽ = P(X=x).
>
>
>
> Vậy từ đó giả sử ta có A là tập ⊂ R, thì P(X ∈ A) sẽ được tính như thế nào? X ∈ A thực ra là đang mô tả tập sau đây: {s ∈ Ω: X(s) ∈ A}
>
>
>
> Nên P(X ∈ A) thực ra là P({s ∈ Ω: X(s) ∈ A})
>
>
>
> theo định nghĩa của hàm xác suất P, P({s ∈ Ω: X(s) ∈ A}) sẽ tính bằng:
>
>
>
> Σ {s ∈ Ω: X(s) ∈ A} P({s})
>
>
>
> Có nghĩa là, cái này có bản chất là một tổng, các P({s}) với s nằm trong tập {s ∈ Ω: X(s) ∈ A}
>
>
>
> Thế thì do đó, cơ bản là xem cái tập này có các possible outcome nào. Mà tập này có thể viết thế này không thay đổi bản chất:
>
>
>
> {s ∈ Ω: X(s) ∈ A} = {s ∈ Ω: X(s) = x, x ∈ A}
>
>
>
> ⇨ Σ {s ∈ Ω: X(s) ∈ A} P({s}) có thể viết khác đi chút
>
>
>
> = Σ {s ∈ Ω: X(s) = x, x ∈ A} P({s}) (1)
>
>
>
> Tiếp, có thể viết khác chút xíu nữa:
>
>
>
> = Σ{x ∈ A} Σ {s ∈ Ω: X(s) = x} P({s})
>
>
>
> Đến đây thì ta có Σ {s ∈ Ω: X(s) = x} P({s}) = P({s ∈ Ω: X(s) = x}), theo định nghĩa của induced probability function PX: Nói rằng PX(X=x) = P({s ∈ Ω: X(s) = x})
>
>
>
> Hay có thể ghi là P(X=x), và chính là pmf của X theo định nghĩa của hàm pmf
>
>
>
> Từ đó ta có = Σ{x ∈ A} P(X=x) = Σ{x ∈ A} fX(x)
>
>
>
> Thế thì tương tự, ta cũng có thể lập luận P(𝐗 ∈A) = Σ{𝐱 ∈A} f(𝐱)
>
>
>
> P(𝐗 ∈ A) = P({s ∈ Ω: 𝐗(s) ∈ A}) = Σ{s ∈ Ω: 𝐗(s) ∈ A} P({s})
>
>
>
> = Σ{s ∈ Ω: 𝐗(s) = 𝐱, 𝐱 ∈A} P({s})
>
>
>
> = Σ{𝐱 ∈A} Σ{s ∈ Ω: 𝐗(s) = 𝐱} P({s})
>
>
>
> = Σ{𝐱 ∈ A} P(𝐗=𝐱)
>
> Nếu X là continuous rv:
>
>
>
> Vì ta có định nghĩa của hàm pdf: fX(x) là hàm được định nghĩa như sau:
>
>
>
> FX(x) = ∫-inf:x fX(t)dt
>
>
>
> với FX(x) là cdf của X, mà bản thân hàm này lại được định nghĩa ( bởi/mang giá trị của) P(X ≤ x)
>
>
>
> Thế thì, với việc hàm pdf được định nghĩa như vậy, ta sẽ áp dụng FTC1, vốn dĩ nói rằng nếu có hàm f và F được định nghĩa bởi quan hệ sau:
>
>
>
> F(x) = ∫-inf:x f(t)dt thì F được gọi là nguyên hàm của f, và ta sẽ có:
>
>
>
> d/dx F(x) = f(x)
>
>
>
> Vậy việc định nghĩa của pdf fX và cdf FX phù hợp với điều này nên ta có:
>
>
>
> FX là nguyên hàm của fX: d/dx FX(x) = fX(x)
>
>
>
> Và từ đó ta được phép áp dụng FTC2, nói rằng nếu F là nguyên hàm của f thì ∫a:bf(x)dx = F(b) - F(a)
>
>
>
> Như vậy điều này cho phép ta xét xác suất của event X ∈ (a,b) như sau
>
>
>
> (-inf, a\] ∪ (a, b\] = (-inf, b\]
>
>
>
> ⇨ {s ∈ Ω: X(s) ∈ (-inf, b\]} = {s ∈ Ω: X(s) ∈ \[ (-inf, a\] ∪ (a, b\] \]}
>
>
>
> = {s ∈ Ω: X(s) ∈ (-inf, a\] OR X(s) ∈ (a, b\] }
>
>
>
> = {s ∈ Ω: X(s) ∈ (-inf, a\]} ∪ {s ∈ Ω: X(s) ∈ (a, b\] }
>
>
>
> ⇨ P({s ∈ Ω: X(s) ∈ (-inf, b\]}) = P\[{s ∈ Ω: X(s) ∈ (-inf, a\]} ∪ {s ∈ Ω: X(s) ∈ (a, b\] }\]
>
>
>
> ⇔ P({s ∈ Ω: X(s) ∈ (-inf, b\]}) = P({s ∈ Ω: X(s) ∈ (-inf, a\]}) + P({s ∈ Ω: X(s) ∈ (a, b\]}) | axiom 3
>
>
>
> P(X ∈ (-inf, b\]) = P(X ∈ (-inf, a\]) + P(X ∈ (a, b\])
>
>
>
> ⇔ P(X ≤ b) = P(X ≤ a) + P(X ∈ (a, b\])
>
>
>
> ⇨ P(X ∈ (a, b\]) = P(X ≤ b) - P(X ≤ a)
>
>
>
> P(X ∈ (a, b\]) = FX(b) - FX(a)
>
>
>
> ⇨ P(X ∈ (a, b\]) = ∫a:b fX(x)dx
>
>
>
> ⇨ P(X ∈ A) = ∫A fX(x)dxVà,với 𝐗 mang giá trị liên tục ta cũng sẽ có kết quả tương tự:
>
>
>
> P(𝐗 ∈ A) = ∫...∫A f𝐗(𝐱)d𝐱 = ∫...∫A f(x1,x2...xn)dx1dx2...dxn

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích cặn kẽ bản chất từ không gian mẫu $\Omega$ và trường hợp 1 chiều (univariate) trước khi tổng quát hóa lên vector ngẫu nhiên.
>
> **🟡 Minor issues**
>
> **1.** *"Σ {s ∈ Ω: X(s) ∈ A} P({s})"*
>
> Cách viết phân rã biến cố thành tổng các xác suất điểm đơn lẻ $P(\{s\})$ chỉ chặt chẽ khi không gian mẫu gốc $\Omega$ là rời rạc (đếm được). Nếu $\Omega$ liên tục nhưng $X$ rời rạc (ví dụ: biến Bernoulli sinh từ phép đo liên tục), ta chỉ có thể phân hoạch trực tiếp theo $P(X \in A) = \sum_{x \in A} P(X = x)$ chứ không thể tách về từng $P(\{s\})$ vì các điểm đơn lẻ có xác suất bằng 0.
>
> **2.** *"= Σ{x ∈ A} P(𝐗=𝐱)"*
>
> Lỗi gõ ký hiệu nhỏ: chỉ số dưới dấu tổng viết nhầm thành scalar $x \in A$ thay vì vector $\mathbf{x} \in A$.
>
>
> **✓ Strengths**
> - Hiểu đúng bản chất random vector là một hàm đo được ánh xạ từ không gian mẫu gốc $\Omega$ vào $\mathbb{R}^n$.
> - Diễn giải logic, dùng tiên đề xác suất (Axiom 3) và Định lý cơ bản của giải tích (FTC) để giải thích sự liên hệ giữa CDF và PDF trước khi mở rộng cho tích phân bội.
>
> **💡 Deeper notes**
> - Từ đoạn chứng minh xác suất trên khoảng nửa mở $(a, b]$ mở rộng ra tập con tổng quát $A \subset \mathbb{R}^n$, về mặt giải tích đo lường là nhờ tính chất các khoảng tạo thành hệ sinh của $\sigma$-đại số Borel (Borel $\sigma$-algebra).
> - FTC yêu cầu hàm mật độ xác suất $f(x)$ liên tục (hoặc liên tục hầu khắp nơi theo tích phân Lebesgue) thì đạo hàm của CDF mới bằng PDF.

<br>

<a id="node-96puc6j"></a>

#### Multivariate vectors — scalar functions of vectors and LOTUS
<sub>Vector đa biến — hàm vô hướng của vector và LOTUS</sub>

<p align="center"><kbd><img src="assets/up8w8nk6999.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp theo là nói về việc nếu ta apply scalar function g(.) lên random variable
> vector 𝐗, thì ta sẽ có UNIVARIATE random variable g(𝐗), điều này dễ
> hiểu, bởi lẽ với các possible vector value 𝐱, thì g(𝐱)sẽ là các possible
> scalar value khác nhau. Nên g(𝐗) sẽ cũng là random variable
>
>
>
> Và ta có công thức tính Eg(𝐗) = ∫-inf:inf...∫-inf:inf g(𝐱)f(𝐱)d𝐱 với
> continuous case
>
>
>
> và Σ{𝐱∈R^n} g(𝐱)f(𝐱) với discrete case.
>
>
>
> Nhận xét, không quá lạ lẫm, đây chỉ là khái quát của cái gọi là 2D lotus mà
> mình đã gặp trong STAT110 cũng như nói trong phần trước bivariate random
> variable vector

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc bản chất khái niệm: hiểu đúng hàm thực biến vector ngẫu nhiên thành biến ngẫu nhiên một chiều và liên hệ chính xác với định lý LOTUS mở rộng cho n chiều.
>
> **✓ Strengths**
> - Nhận diện chính xác rằng một hàm thực (real-valued function) tác động lên vector ngẫu nhiên sẽ tạo ra một biến ngẫu nhiên đơn biến (univariate random variable).
> - Ghi lại chuẩn xác công thức kỳ vọng cho cả hai trường hợp rời rạc và liên tục.
> - Liên hệ trực giác rất tốt với định lý LOTUS (Law of the Unconscious Statistician) từ trường hợp 2 chiều lên n chiều.
>
> **💡 Deeper notes**
> - Theo lý thuyết độ đo chặt chẽ, hàm g(x) cần là hàm đo được (Borel measurable) để g(X) chắc chắn là một biến ngẫu nhiên.
> - Kỳ vọng Eg(X) chỉ tồn tại xác định khi tích phân hoặc chuỗi hội tụ tuyệt đối, tức là E|g(X)| < ∞.
> - Ký hiệu vi phân dx trong công thức liên tục thực chất là dx₁dx₂...dx_n trên không gian R^n.

<br>

<a id="node-rh0qyqi"></a>

##### Multivariate vectors — marginal and conditional distributions
<sub>Vector đa biến — phân phối biên và có điều kiện</sub>

<p align="center"><kbd><img src="assets/fhdllr4d1sj.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái khái là tương tự như khi ta marginalizing fX,Y(x,y) over mọi possible 
> value của X thì ta có marginal pdf/pmf của Y. Thì ở đây khi ta marginalizing
> f(x1,x2...xn) over mọi possible value của xk+1, ..xn thì ta sẽ có marginal
> pdf/pmf của f(x1,x2....xk), tất nhiên đây vẫn là joint pdf/pmf của một group
> các random variable X1, X2...Xk
>
>
>
> Và tương tự như fY|X(y|x) = fX,Y(x,y)/fX(x) thì ở đây:
>
>
>
> f(xk+1, ...xn|x1,...xk) = f(x1,...xn) / f(x1,...xk)

<br>

<a id="node-nr41f74"></a>

###### Continuous example — joint PDF normalization and event probability
<sub>Ví dụ liên tục — chuẩn hóa PDF đồng thời và xác suất biến cố</sub>

<p align="center"><kbd><img src="assets/qch2y9qe2vk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5j5l6g9eex6.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, họ cho một joint pdf của 𝐗 = (X1, X2, X3, X4)
> f(x1,x2,x3,x4) = {(3/4)(x1² + x2² + x3² + x4²) khi xi ∈ (0,1)
> và 0 khi otherwise.
>
>
>
> Thế thì đầu tiên đây là joint pdf, nên nó sẽ thỏa: Không âm,
> và tích phân trên toàn R⁴ phải = 1.
>
>
>
> Tất nhiên khi tích phân trên toàn R⁴ thì cũng sẽ thu lại chỉ còn
> tích phân trên support set (0 < xi < 1) vì ngooài set này f(𝐱) = 0
> rồi.Thử xem taị sao ra 1:
>
>
>
> ∫∫∫∫3/4(x1² + x2² + x3² + x4²)dx1dx2dx3dx4
>
>
>
> = Σi=1:4 3/4∫∫∫∫xi²d𝐱 (tách thành tổng 4 cái tích phân)
>
>
>
> = (3/4) [∫∫∫∫x1²dx1dx2dx3dx4 + ...]
>
>
>
> = (3/4) [∫∫∫(x1³/3|0:1)dx2dx3dx4 + ...]
>
>
>
> = (3/4) [∫∫∫(1/3)dx2dx3dx4 + ...]
>
>
>
> = (3/4) [(1/3) ∫∫∫dx2dx3dx4 + ...]
>
>
>
> = (3/4) [1/3 + 1/3 + 1/3 + 1/3] = 1
>
>
>
> ====
>
>
>
> Và cái joint pdf này giúp ta tính P(X1 < 1/2, X2 < 3/4, X4 > 1/2)
> thử tính xem:
>
>
>
> Đây là event 𝐗 ∈ A, với A = {𝐱 ∈R⁴: x1 < 1/2, x2 < 3/4, x4 > 1/2}
>
>
>
> Thế thì: P(𝐗 ∈ A), như đã lúc nãy đã nói, sẽ = ∫∫∫∫A f(𝐱)d𝐱:
>
>
>
> = ∫-inf:1/2∫-inf:3/4∫-inf:inf∫1/2:inf f(𝐱)dx1dx2dx3dx4 
>
>
>
> = (3/4) ∫0:1/2∫0:3/4∫0:1∫1/2:1 (x1² + x2² + x3² + x4²)dx1dx2dx3dx4
>
>
>
> = tương tự, ta cũng tách ra, tính từng cái, ví dụ:
>
>
>
> (3/4) ∫0:1/2∫0:3/4∫0:1∫1/2:1 (x1²)dx1dx2dx3dx4
>
>
>
> = (3/4) ∫0:3/4∫0:1∫1/2:1 (x1³/3)|0:1/2 dx2dx3dx4
>
>
>
> = (3/4) ∫0:3/4∫0:1∫1/2:1 [(1/2)³]/3 dx2dx3dx4
>
>
>
> = (3/4)(1/24) ∫0:3/4∫0:1∫1/2:1dx2dx3dx4
>
>
>
> = (1/32) x2|0:3/4 ∫0:1∫1/2:1dx3dx4
>
>
>
> = (1/32) (3/4) (x3|0:1)∫1/2:1dx4
>
>
>
> = (1/32) (3/4) (1) x4|1/2:1
>
>
>
> = (1/32) (3/4) (1) (1/2) = **3/256
>
>
>
> Nói chung tính cái tích phân này ko khó, tương tự có thể tính 3 cái kia**
>
>
>
> Để rồi tổng lại ta có P(𝐗 ∈ A) = 151/1024

<br>

<a id="node-o4skwck"></a>

###### Continuous example — marginal PDF and joint expectation
<sub>Ví dụ liên tục — PDF biên và kỳ vọng tích</sub>

<p align="center"><kbd><img src="assets/4ile8f7hdja.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ta có thể marginalizing f(𝐱) over mọi possible value của X3, X4 để có 
> joint pdf của X1,X2:
>
>
>
> fX1,X2(x1,x2) = ∫-inf:inf∫-inf:inf Σxi² dx3dx4
>
>
>
> = ∫-inf:inf∫-inf:inf (3/4)[x1² + x2² + x3² + x4²) dx3dx4= (3/4)[∫0:1∫0:1 x1² + x2² dx3dx4 + ∫0:1∫0:1 x3² + x4² dx3dx4]
>
>
>
> = (3/4)[(x1² + x2²) ∫0:1∫0:1 dx3dx4 + ∫0:1∫0:1 (x3² + x4²) dx3dx4]
>
>
>
> = (3/4)[(x1² + x2²) + ∫0:1x3³/3|0:1 dx4 + ∫0:1 (x4³/3|0:1 dx4]
>
>
>
> = (3/4)[(x1² + x2²) + 1/3 ∫0:1dx4 + 1/3 ∫0:1dx4]
>
>
>
> = (3/4)(x1² + x2²) + (3/4)(2/3)
>
>
>
> = (3/4)(x1² + x2²) + 1/2, 0 < x1,x2 < 1. Đây chính là joint pdf của X1,X2
>
>
>
> Và với marginal pdf của X1, X2 đương nhiên ta có thể tính EX1X2
> (tức là Eg(X1,X2), với g(X1,X2) = X1X2, là vector→ scalar function)
>
>
>
> = ∫-inf:inf∫-inf:inf g(x1,x2)fX1,X2(x1,x2)dx1dx2
>
>
>
> = ∫0:1∫0:1 x1x2[(3/4)(x1² + x2²) + 1/2]dx1dx2
>
>
>
> = ∫0:1∫0:1 x1x2[(3/4)x1² + (3/4)x2² + 1/2]dx1dx2
>
>
>
> = ∫0:1∫0:1 [(3/4)x1x2x1² + (3/4)x1x2x2² + x1x2/2]dx1dx2
>
>
>
> = ∫0:1∫0:1 (3/4)x1³x2dx1dx2 + ∫0:1∫0:1 (3/4)x1x2³dx1dx2 + ∫0:1∫0:1 x1x2dx1dx2
>
>
>
> = (3/4)∫0:1 x1³dx1 ∫0:1x2dx2 + (3/4) ∫0:1x1dx1 ∫0:1x2³dx2 + 1/2 ∫0:1x1dx1 ∫0:1x2dx2
>
>
>
> = (3/4) x1⁴/4|0:1 x2²/2|0:1 + (3/4) x1²/2|0:1 x2⁴/4|0:1 + (1/2) x1²/2|0:1 x2²/2| 0:1
>
>
>
> = (3/4) (1/4) (1/2) + (3/4) (1/2) (1/4) + (1/2)(1/2)(1/2)
>
>
>
> = 3/32 + 3/32 + 1/8 = 5/16

<br>

<a id="node-6widx3r"></a>

###### Continuous example — conditional PDF
<sub>Ví dụ liên tục — PDF có điều kiện</sub>

<p align="center"><kbd><img src="assets/8ibflhw5n8o.png" width="80%"></kbd></p>

> [!NOTE]
> Ta cũng có thể tính f(x3,x4|x1,x2) =
> f(x1,x2,x3,x4) / f(x1,x2)

<br>

<a id="node-ywhue8g"></a>

###### Multinomial distribution — definition and joint PMF
<sub>Phân phối đa thức — định nghĩa và PMF đồng thời</sub>

<p align="center"><kbd><img src="assets/nar4usdq2a.png" width="80%"></kbd></p>

> [!NOTE]
> định nghĩa của Multinomial distribution. Như đã biết trong Stat110, story
> của cái này là: ta có n iid trials, nhưng mỗi trials sẽ có m possible outcome
> với xác suất tương ứng là p_i (gọi là CELL PROBABILITY_. Nên đương
> nhiên Σp_i = 1. Ta sẽ có random variable 𝐗 = (X1,...Xn) với Xi là số lần
> ra outcome thứ i trong m trials. Do đó dĩ nhiên là X1 + X2 + ....Xn = m
>
>
>
> Và joint pmf của X1,..Xn sẽ là f(𝐱) = **m! Πi=1:n p_i^xi / xi!**
>
>
>
> Khi m = 2, thì ta sẽ có câu chuyện là m iid trial mà mỗi trial chỉ có 2
> possible values, đó chính là Bern(p) trial với p là xác suất trial thành công.
>
>
>
> Nên lúc này X = (X1, X2) thì X1 là số tổng số trial thành công trong n trial
> sẽ là Binomial(m, p) rv

<br>

<a id="node-gbjb2zx"></a>

###### Multinomial distribution — example of rolling a biased die
<sub>Phân phối đa thức — ví dụ tung xí ngầu không đều</sub>

<p align="center"><kbd><img src="assets/wwkspx257v.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là lấy ví dụ tung xí ngầu 10 lần, nhưng xí ngầu này ko bình  thường,
> mà có xác suất ra 1 nút là 1/21, 2 nút là 2/21, ...6 nút là 6/21 (tổng p1 + ..p6 =
> (1 + 2 +...6)/21 = 1
>
>
>
> Khi đó, 𝐗 = (X1,X2...X6)  với X1 là số lần ra 1 nút trong 10 lần tung, X2 là
> số lần ra 2 nút trong 10 lần tung,... thì 𝐗 sẽ ~multinomial (10, [p1,p2..])
>
>
>
> Và áp dụng pmf của nó (dĩ nhiên là joint pmf của X1, X2...X6) ta có thể tính
> xác suất của event là trong 10 lần tung, thì ra 4 lần 6 nút, 3 lần 5 nút, 2 lần 4
> nút, 1 lần 3 nút ,tức x1=0, x2 = 0, x3 = 1, x4 = 2, x5 = 3, x6 = 4 , Σxi  = 10)
>
>
>
> P(𝐗 ∈ A) ở đây chính là P(𝐗 = (0,0,1,2,3,4))
>
>
>
> = f𝐗(0,0,1,2,3,4) 
>
>
>
> = 10! (1/21)^0/0! (2/21)^0/0! (3/21)^1/1! (4/21)²/2! (5/21)³/3! (6/21)⁴/4!
>
>
>
> Và  m!/(x1!...xn!) gọi là MULTINOMIAL COEFFICIENTS

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác ví dụ về hàm khối xác suất đồng thời của phân phối đa thức (Multinomial distribution), từ việc xác định vector ngẫu nhiên đến cách áp dụng công thức.
>
> **✓ Strengths**
> - Tóm tắt chuẩn xác các tham số của bài toán: số phép thử m = 10, vector xác suất p_i và điều kiện tổng xác suất bằng 1.
> - Hiểu rõ bản chất vector ngẫu nhiên đếm số lần xuất hiện của từng mặt và chuyển đổi sự kiện thành giá trị cụ thể x = (0, 0, 1, 2, 3, 4).
> - Ghi lại đúng công thức tính pmf đa thức và hiểu rõ vai trò của hệ số đa thức (multinomial coefficient).
>
> **💡 Deeper notes**
> - Một lưu ý nhỏ về mặt biểu diễn: khi viết 10! (1/21)^0/0! ... nên lưu ý thứ tự thực hiện phép tính nếu viết trên máy tính để tránh nhầm lẫn mẫu số chung, dù về mặt toán học cách ghép từng thừa số p_i^(x_i) / x_i! là hoàn toàn tương đương với m! / (x_1!...x_n!) * prod(p_i^(x_i)).

<br>

<a id="node-4mnv9w1"></a>

###### Multinomial distribution — multinomial Theorem and total probability
<sub>Phân phối đa thức — định lý Đa thức và tổng xác suất bằng một</sub>

<p align="center"><kbd><img src="assets/v7r2fmvn5dp.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là như mình đã biết về định lý nhị thức:
>
>
>
> Binomial Theorem: (p + q)^m = Σk (m choose k) p^k q^m-k
>
>
>
> Thì ở đây, ta sẽ có phiên bản khái quát của theorem này  gọi là
> multinomial theorem.
>
>
>
> Và tương tự như nhờ định lý này mà ta có thể chứng minh  Σk=0:n pmf
> của Binomial
>
>
>
> = Σk=0:m (m choose k)p^kq^(m-k) = (p + q)^m = 1^m
>
>
>
> Thì nhờ cái này ta cũng sẽ chứng minh Σ của multinomial pmf trên mọi
> point = 1

<br>

<a id="node-12z2ovs"></a>

###### Multinomial distribution — marginal distribution is Binomial
<sub>Phân phối đa thức — phân phối biên là phân phối Nhị thức</sub>

<p align="center"><kbd><img src="assets/rbsu210hd0f.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mtvhjvh5sm.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gặp lại một kiến thức đã học trong Stat110: Đó là, nếu như đang
> trong multinomial 𝐗 ~ multinomial(m, **p**) (**p** là vector cell probability
> = (p1,p2... pn) với p_i là xác suất trial cho ra kết quả thuộc loại thứ i).
>
>
>
> Thì bây giờ,kiểu như ta coi trial outcome thứ 1 là success, còn lại thì đều là
> failure. Khi đó, mỗi trial sẽ coi như chỉ có 2 outcome là success với xác suất
> p1 và failure với xác suất 1 - p1 = Σi=2:n p_i. Nên nó là một Bern(p1) trial
>
>
>
> X1 sẽ có story là số success trong n iid Bern(p1) trials, ta biết nó sẽ ~
> binomial (m, p1)
>
>
>
> Ở đây, gs Casella chứng minh marginal pmf của X1 sẽ là pmf của binomial
> (m, p1) bằng cách marginalizing joint pmf của X1,..Xn (hay pmf của
> multinomial rv vector **X)** over mọi possible value của X2,...Xn. Thử làm
> theo cho hiểu:
>
>
>
> QUAY LẠI LÀM SAU

<br>

<a id="node-ffhuho6"></a>

###### Multinomial distribution — conditional distribution of subvectors
<sub>Phân phối đa thức — phân phối có điều kiện của vector con</sub>

<p align="center"><kbd><img src="assets/yx5bg1bdyp8.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, đại khái là nếu biết Xn = xn, thì xét vector rv (X1,...Xn-1) sẽ có story
> là: ta có m - xn trials, mỗi trial có thể có n-1 outcome và X1 sẽ là số lần
> (trong m - xn lần) outcome ra loại 1, Xn-1 là số lần outcome thuộc loại
> n-1. Do đó (X1,X2...Xn-1) sẽ cũng là một multinomial rv, nhưng tham số
> sẽ là m-xn, và cell probability sẽ là (p'1,p'2...p'n-1), tính như sau:
>
>
>
> Ban đầu cell probabilities là (p1, p2,...pn) có tổng = 1 với p1 mang ý
> nghĩa là  xác suất trial ra kết quả thuộc loại 1.
>
>
>
> Bây giờ khi đã biết Xn = xn thì cell probability
>
>
>
> p'1 lúc này sẽ là XÁC SUẤT TRIAL RA LOẠI 1 VỚI VIỆC NÓ ĐÃ KHÔNG
> PHẢI LOẠI n RỒI, hay CHỈ XÉT NHƯNG KẾT QUẢ KO PHẢI LOẠI n THÌ
> XÁC SUÁT RA LOẠI 1 BẰNG MẤY
>
>
>
> Do đó p'1 = xác suất (ra loại 1 | không phải loại n)
>
>
>
> hay p'1 = P(outcome = loại 1 | outcome khác loại n)
>
>
>
> theo định nghĩa của conditional probability
>
>
>
> = P(outcome = loại 1, outcome khác loại n) / P(outcome khác loại n)
>
>
>
> Mà outcome = loại 1 là tập con của outcome khác loại n (vì nếu nó là loại
> 1 thì nó cũng thuộc tập "khác loại n", nên intersection của hai tập này là
> (outcome = loại 1)
>
>
>
> ⇨ ... = P(outcome = loại 1) / P(outcome khác loại n)
>
>
>
> = p1 / (p1 + p2 + ...pn-1) = p1 / (1 - pn)
>
>
>
> tương tự ta có p'2 = p2 / (1 - pn)
>
>
>
> Từ đó cell probability sẽ là (p1/(1 - pn), ...p_n-1/(1 - p_n-1))
>
>
>
> Đó là cách lập luận theo story, còn trong sách gs Casella tính ra 
> pmf của (X1,...Xn-1) cũng chứng minh nó là multinomial(n - xn, **p'**)

<br>

<a id="node-00f7vz9"></a>

###### Multinomial distribution — negative covariance between components
<sub>Phân phối đa thức — hiệp phương sai âm giữa các thành phần</sub>

<p align="center"><kbd><img src="assets/kqk5l0sdcmo.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU
>
>
>
> Nhưng đại khái là nói rằng Xi và Xj trong multinomial rv vector sẽ có
> covariance Âm và cũng dễ thấy, vì khi Xi mang giá trị lớn thì Xj sẽ
> có xu hướng mang giá trị bé

<br>

<a id="node-ag4s266"></a>

###### Mutual independence — definition for random vectors
<sub>Độc lập tương hỗ — định nghĩa cho vector ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/wftyh82jst9.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta sẽ có định nghĩa của independent nhưng mở rộng hơn, đó là
> GIỮA CÁC RANDOM VARIABLE VECTORS **X1, X2...Xn** *(chú ý đây là rv
> vectors).
>
>
>
> Thì tương tự như định nghĩa của independent random varibles X1,X2,,Xn đó
> là nếu joint pmf/pdf fX1,X2..Xn(x1,x2,..xn) = fX1(x1)fX2(x2)...fXn(xn)
>
>
>
> Thì đây, các random variable vectors trên cũng sẽ **MUTUALLY
> INDEPENDENT** nếu  f(**x1,x2...**) = f**X1**(**x1**)...f**Xn**(**xn**)
>
>
>
> tức là joint pmf/pdf của **X1,X2..Xn** bằng tích các marginal pmf của từng
> cái
>
>
>
> Nên phải hiểu f(**x1,x2,...xn**) ở trên là matrix input function (vì **x1,x2..xn**)
> đều là vector.
>
>
>
> Dĩ nhiên là khi các vector này trở về chỉ là 1D, thì chúng là random variable
> và ta có các random variable **mutual independent**
>
>
>
> CHÚ Ý, LÀ TRƯỚC GIỜ TA CHỈ NÓI VỀ 2 RANDOM VARIABLE X, Y ĐỘC
> LẬP. CÒN ĐÂY LÀ MỘT ĐÁM CÁC RANDOM VARIABLE X1,X2...Xn MULTUAL
> ĐỘC LẬP.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất mở rộng của tính độc lập tương hỗ (mutual independence) từ biến ngẫu nhiên đơn lẻ sang các vector ngẫu nhiên. Chỉ có một điểm diễn đạt chưa chuẩn về mặt toán học khi gọi hàm mật độ chung là 'matrix input function'.
>
> **🟡 Minor issues**
>
> **1.** *"Nên phải hiểu f(x1,x2,...xn) ở trên là matrix input function (vì x1,x2..xn) đều là vector."*
>
> Cách gọi 'matrix input function' chưa thực sự chuẩn xác về mặt giải tích/xác suất. Thực chất f nhận đầu vào là một tập hợp các vector (hoặc tương đương là một vector ghép nối nhiều chiều thuộc không gian R^(d1+...+dn)), chứ không phải hàm ma trận theo nghĩa đại số tuyến tính.
>
>
> **✓ Strengths**
> - Hiểu chính xác bản chất độc lập tương hỗ là mật độ đồng thời (joint pdf/pmf) bằng tích các mật độ biên duyên (marginal pdf/pmf).
> - Nhận biết rõ ràng sự chuyển đổi giữa trường hợp tổng quát (vector ngẫu nhiên) và trường hợp đặc biệt 1D (biến ngẫu nhiên thông thường).
>
> **💡 Deeper notes**
> - Đẳng thức tích marginals phải thỏa mãn với 'mọi' bộ giá trị (x1, ..., xn), chỉ cần vi phạm tại một điểm có độ đo dương thì tính độc lập tương hỗ sẽ không còn giữ được.
> - Cần phân biệt giữa 'pairwise independence' (độc lập từng đôi một) và 'mutual independence' (độc lập tương hỗ) khi có từ 3 biến/vector trở lên.

<br>

<a id="node-reqi8yp"></a>

###### Mutual independence — comparison with pairwise independence
<sub>Độc lập tương hỗ — so sánh với độc lập từng cặp</sub>

<p align="center"><kbd><img src="assets/30jpakpef8o.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tương tự như pair-wise independent, có nghĩa là giá trị của rv này
> không giúp gì cho việc biết giá trị của rv kia.
>
>
>
> thì mutual independent sẽ có nghĩa là biết giá trị của một nhóm bất kì các
> rvs này, không giúp gì cho việc biết gía trị của nhóm các rv còn lại
>
>
>
> Ví dụ như có X1, X2, X3, X4 thì conditional distribution của nhóm X1, X2
> given X3,X4 cũng bằng marginal distribution của X1, X2
>
>
>
> fX1,X2|X3,X4 = fX1,X2
>
>
>
> Và đại khái nói là mutual independent thì sẽ mạnh hơn và suy ra cũng pair
> wise nhưng pair wise independent thì chưa chắc đã multual independent
> mà trong ví dụ 1.3.11 đã từng nói

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và trực quan bản chất của độc lập tương hỗ (mutual independence), mối quan hệ với độc lập từng cặp (pairwise independence) và tính chất phân phối có điều kiện.
>
> **🟡 Minor issues**
>
> **1.** *"fX1,X2|X3,X4 = fX1,X2"*
>
> Ký hiệu này mang tính tốc ký, lược bỏ các đối số cụ thể (x1, x2 | x3, x4) cũng như điều kiện mật độ lề/xác suất tại điều kiện phải lớn hơn 0 để hàm điều kiện được xác định.
>
>
> **✓ Strengths**
> - Hiểu đúng bản chất trực giác: biết giá trị của một nhóm biến ngẫu nhiên không làm thay đổi phân phối (không cung cấp thông tin) về nhóm biến ngẫu nhiên còn lại.
> - Nắm vững mối quan hệ một chiều quan trọng: độc lập tương hỗ suy ra độc lập từng cặp, nhưng chiều ngược lại không nhất thiết đúng (đã nhớ đúng ví dụ 1.3.11 phản chứng).
>
> **💡 Deeper notes**
> - Đẳng thức phân phối có điều kiện bằng phân phối biên f(x_A | x_B) = f(x_A) chỉ được xét trên tập các giá trị x_B mà tại đó f_B(x_B) > 0.

<br>

<a id="node-151qbd1"></a>

###### MGFs of sums — expectations of products and MGF of sums
<sub>MGF của tổng — kỳ vọng tích và MGF của tổng</sub>

<p align="center"><kbd><img src="assets/um7b73f1mrl.png" width="80%"></kbd></p>

> [!NOTE]
> 2 định lý khái quát hơn những định lý đã gặp đối với 2 biến.
>
>
>
> 4.2.10 đại khái nói rằng nếu X, Y (pairwise) độc lập và g là hàm chỉ theo x, h là hàm chỉ theo y thì E\[g(X)h(Y)\] = Eg(X)Eh(Y)
>
>
>
> thì ở đây nếu có X1,...Xn mutually độc lập và có n hàm g1, g2,...gn sao cho g1 chỉ là hàm của x1, g2 chỉ là hàm của x2,..thì
>
>
>
> E\[g1(X1)g2(X2)...gn(Xn)\] = Eg1(X1) × Eg2(X2)... × Egn(Xn)
>
>
>
> ---
>
>
>
> Cũng tương tự, ở 4.2.12 ta đã biết nếu X, Y độc lập thì mgf của X + Y sẽ bằng tích của các mgf của từng cái.
>
>
>
> thì ở đây cũng vậy nếu X1,...Xn mutually độc lập thì với Z = X1 + X2...+ Xn thì mgf MZ(t) = MX1(t) × MX2(t) × ....× MXn(t)
>
>
>
> Và nếu như X1, X2....lại có chung distribution thì mgf cũng giống nhau gọi là MX(t)
>
>
>
> ⇨ MZ(t) = \[MX(t)\]^n

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và mạch lạc bản chất mở rộng từ 2 biến ngẫu nhiên lên n biến ngẫu nhiên độc lập tương hỗ (mutually independent) cho cả kỳ vọng tích và hàm sinh mô-men (mgf).
>
> **✓ Strengths**
> - Phân biệt đúng điều kiện độc lập tương hỗ (mutually independent) khi mở rộng lên n biến ngẫu nhiên thay vì chỉ độc lập từng cặp (pairwise).
> - Hiểu chính xác công thức kỳ vọng tích tách thành tích các kỳ vọng khi các hàm chỉ phụ thuộc vào biến tương ứng.
> - Nắm rõ tính chất cộng của hàm sinh mô-men (mgf) dẫn đến tích các mgf và trường hợp đặc biệt quan trọng khi các biến cùng phân phối (i.i.d.).
>
> **💡 Deeper notes**
> - Các định lý này ngầm giả định các kỳ vọng hữu hạn tồn tại và các hàm sinh mô-men $M_{X_i}(t)$ tồn tại trên một lân cận mở quanh $0$.

**🔗 See also:** [Theorem 5.5.14 — assumptions and significance](./55_convergence_concepts.md#node-efueime)

<br>

<a id="node-08ciur5"></a>

###### MGFs of sums — sum of independent Gamma variables
<sub>MGF của tổng — tổng các biến Gamma độc lập</sub>

<p align="center"><kbd><img src="assets/ts4hjx522kg.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì áp dụng vào một ví dụ mà ta có X1, X2,...Xn đều mutually độc
> lập và chúng là các Γ rv: Γ(α1, β), Γ(α2, β)....Tức khác α, chung β 
>
>
>
> Khi đó mgf của Z = Σ Xi theo trên sẽ là:
>
>
>
> MZ(t) = Πi MXi(t) = Πi (1 - βt)^-αi  = (1-βt)^-Σi αi
>
>
>
> Và qua đó cho thấy Z cũng là Gamma rv với parm cũng là β nhưng 
> α là tổng αi

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và súc tích tính chất tổng của các biến ngẫu nhiên Gamma độc lập có cùng tham số tỉ lệ beta thông qua hàm sinh mô-men (mgf).
>
> **✓ Strengths**
> - Hiểu đúng và biểu diễn chuẩn xác tính chất nhân mgf của các biến ngẫu nhiên độc lập.
> - Kết luận chính xác rằng tổng các biến ngẫu nhiên Gamma độc lập có cùng scale parameter beta sẽ tuân theo phân phối Gamma với shape parameter là tổng các alpha.
>
> **💡 Deeper notes**
> - Về mặt chặt chẽ giải tích, hàm mgf của phân phối Gamma chỉ hội tụ và xác định khi t < 1/β (hoặc t < β tùy quy ước đặt tham số scale hay rate).

**🔗 See also:** [Theorem 5.3.1 — lemma 5.3.2: properties of chi-squared distribution](./53_sampling_from_the_normal_distribution.md#node-udtt0nq) · [Example 9.2.3 — formulating the interval endpoints L and U](./92_methods_of_finding_interval_estimators.md#node-9p7bal4) · [Theorem 11.2.6 — pooled variance estimator and Student t distribution](./111_2_introduction_one_way_anova.md#node-680r0w1)

<br>

<a id="node-wv5kgnt"></a>

###### Corollary 4.6.9 — statement and proof
<sub>Hệ quả 4.6.9 — phát biểu và chứng minh</sub>

<p align="center"><kbd><img src="assets/u1bv2ivrh9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/8xvnbtnurz3.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta có thể khái quát hơn nữa: thay vì xét Z = Σi Xi ta sẽ xét Z = Σi (aiXi + bi) tức là Σi các linear function của các rv
>
>
>
> khi đó MZ(t) = \[e^t(Σibi)\] MX1(a1t) MX2(a2t) ...MXn(ant)
>
>
>
> mgf
>
>
>
> pdf, cdf, pmf, mgf: xác định phân phối xác suất
>
>
>
> X, MX(t) = E\[e^tX\]
>
>
>
> Y = g(X) = e^tX
>
>
>
> E\[Y\] = E\[e^tX\]
>
>
>
> MX(t)|t=3: E\[e^3X\]
>
>
>
> MX(at) = E\[e^atX\]
>
>
>
> ---
>
>
>
> Chứng minh dễ òm:
>
>
>
> theo định nghĩa mgf MZ(t) có bản chất là E\[e^tZ\]
>
>
>
> = E\[e^(tΣi(aiXi + bi))\]
>
>
>
> = E\[e^Σ(taiXi + tbi)\] | phân phối t vô
>
>
>
> = E\[e^\[Σi(taiXi) + Σi tbi\]
>
>
>
> = E\[e^(ΣitaiXi) e^(Σitbi)\]
>
>
>
> = (e^tΣibi) E\[e^Σ(taiXi)\] | linearity
>
>
>
> = (e^tΣibi) E\[Πi e^(taiXi)\]
>
>
>
> = (e^tΣibi) E\[e^(ta1X1) × e^(ta2X2) × ...e^(tanXn)\]
>
>
>
> Y1 = g1(X1) = e^(t × a1 × X1)
>
>
>
> Y2 = g2(X2) = e^(t × a2 × X2)
>
>
>
> Và đây chính là expected của tích các gi(Xi) riêng lẻ độc lập
>
>
>
> nên theo theorem 4.6.6 E\[g1(X1)g2(X2)...gn(Xn)\] = E\[g1(X1)\] E\[g2(X2)..\]
>
>
>
> X,Y độc lập, E(XY) = E(X)E(Y)
>
>
>
> 2D LOTUS:
>
>
>
> LOTUS: Y = g(X), X \~ fX(x), EX = ∫xfX(x)dx, EY = ∫g(x)fX(x)dx
>
>
>
> Z = g(X,Y) ,fX,Y(x,y); E\[Z\] = ∫∫g(x,y)fX,Y(x,y)dxdy
>
>
>
> E(XY) = E\[Z\], Z = g(X,Y) = XY
>
>
>
> = ∫∫xyfX,Y(x,y)dxdy
>
>
>
> = ∫∫xyfX(x)fY(y)dxdy | do X, Y độc lập
>
>
>
> = ∫∫xfX(x)dx fY(y)ydy = ∫ EX fY(y)ydy = EX ∫ fY(y)ydy = EX EY
>
>
>
> ---
>
>
>
> ⇨ ..= (e^tΣibi) E\[e^(ta1X1)\] × E\[e^(ta2X2)\] × ...E\[e^(tanXn)\]
>
>
>
> Đến đây thì E\[e^(ta1X1)\] chính là mgf của X1 evaluate tại a1t
>
>
>
> = (e^tΣibi) MX1(ta1)MX2(ta2).....

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu rõ và diễn giải chi tiết từng bước biến đổi đại số cũng như việc áp dụng tính chất độc lập để tách kỳ vọng của tích.
>
> **✓ Strengths**
> - Diễn giải chi tiết từng bước trung gian trong phép biến đổi đại số mũ và tính chất tuyến tính của kỳ vọng mà giáo trình đã lược bớt.
> - Hiểu chính xác bản chất vì sao các X_i độc lập thì kỳ vọng của tích hàm mũ phân rã thành tích các kỳ vọng.
> - Nhận diện đúng E[e^(t a_i X_i)] chính là hàm sinh mô-men M_X_i tính tại điểm a_i*t.
>
> **💡 Deeper notes**
> - Cần lưu ý thêm điều kiện tồn tại mgf: công thức mgf của Z chỉ xác định trên lân cận quanh 0 nơi mà tất cả các mgf thành phần M_X_i(a_i t) đều cùng tồn tại.

<br>

<a id="node-uaywczk"></a>

###### Corollary 4.6.9 — proof that linear combinations of normals are normal
<sub>Hệ quả 4.6.9 — chứng minh tổ hợp tuyến tính biến chuẩn là chuẩn</sub>

> ▶ **Video 1/1** bắt đầu ở note này (note 19/23) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/ji2n3zsiegk.png" width="80%"></kbd></p>

> [!NOTE]
> Ứng dụng cái hệ quả 4.6.9 ta sẽ chứng minh rằng tổng của các linear function của các normal (μi, σi²) rv độc lập sẽ cũng là normal rv \~ n(Σi ai μi + bi, Σ ai² σi²)
>
>
>
> Như đã biết mgf của normal (μ, σ²) là M(t) = e^\[μt + σ²t²/2\]
>
>
>
> Xét Z = Σ aiXi + bi
>
>
>
> MZ(t) = theo hệ quả 4.6.9
>
>
>
> X \~ n(μ, σ²): M(t) = e^\[μt + σ²t²/2\]
>
>
>
> X1 \~ n(μ1, σ1²): MX1(a1t) = e^\[μ1t + σ1²(a1t)²/2\]
>
>
>
> sẽ = \[e^(t Σi bi)\] MX1(a1t)....MXn(ant)
>
>
>
> = \[e^(t Σibi)\] e^\[μ1a1t + σ1²a1²t²/2\] ...e^\[μnant + σn²an²t²/2\]
>
>
>
> = \[e^(t Σibi)\] e^\[μ1a1t + σ1²a1²t²/2 + ... + μnant + σn²an²t²/2\]
>
>
>
> = \[e^(t Σibi)\] e^\[μ1a1t + μ2a2t + ...μnant + σ1²a1²t²/2 + ... σn²an²t²/2\]
>
>
>
> = \[e^(t Σibi)\] e^\[(Σiμiai) t + Σiσi²ai²t²/2\]
>
>
>
> = e^\[Σiμiai t + (t Σi bi) + Σiσi²ai²t²/2 \]
>
>
>
> MZ(t) = e^\[ (Σiμiai + Σi bi) t + (Σiσi²ai²) t²/2 \]
>
>
>
> X \~ n(μ, σ²): M(t) = e^\[μt + σ²t²/2\]
>
>
>
> tới đây thì nó có dạng mgf của n(Σiμiai + Σi bi, Σiai²σi²)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=Aq3dsND50OA)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã diễn giải chi tiết từng bước đại số trung gian của phép biến đổi hàm sinh mô-men (mgf) một cách chính xác và rõ ràng.
>
> **✓ Strengths**
> - Khai triển và gom các số hạng của hàm sinh mô-men từng bước rất chi tiết và chuẩn xác.
> - Nắm vững tính chất độc lập khi tính mgf của tổ hợp tuyến tính các biến ngẫu nhiên.
>
> **💡 Deeper notes**
> - Cơ sở lý thuyết để kết luận Z có phân phối chuẩn từ việc đồng nhất mgf chính là định lý duy nhất (uniqueness theorem) của hàm sinh mô-men.

**🔗 See also:** [Lemma 5.3.3 — proof (1/3): zero covariance condition for independence](./53_sampling_from_the_normal_distribution.md#node-91dxhtz) · [Theorem 11.2.6 — normality of cell means and linear combinations](./111_2_introduction_one_way_anova.md#node-tp60spi) · [Probit convolution — calculation via joint probabilities *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/452_predictive_distribution.md#node-dtpl38s)

<br>

<a id="node-hvcrd7p"></a>

###### Independence criteria — factorization theorem and transformations
<sub>Tiêu chuẩn độc lập — định lý tách nhân tử và phép biến đổi</sub>

<p align="center"><kbd><img src="assets/5yv1sikrvk4.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đây là 2 định lý mang tính cách là mở rộng (khái quát) của hai cái mà mình đã gặp đối với bivariate
>
>
>
> Đầu tiên có một cái rất hữu ích, đó là bổ đề 4.2., nói rằng, hai random variable X, Y sẽ là independent NẾU VÀ CHỈ NẾU tồn tại hai hàm g() là hàm của x, h là hàm của y. sao cho fX,Y(x,y) = g(x)h(y) với mọi x, y
>
>
>
> Và nhờ cái bổ đề này mà ta có thể chứng minh tính độc lập của hai rv dễ hơn nhiều.
>
>
>
> Ở đây, khái quát nó lên ta cũng có: **X1, X2,...Xn** sẽ là các rv vector multually độc lập nếu tồn tại các hàm gi(xi) mỗi hàm chỉ là hàm của random variable vector xi: sao cho joint pdf/pmf của **X1, ...Xn** = Πi gi(**xi**)
>
>
>
> ---
>
>
>
> Và theorem 4.3.5 đại khái nói là nếu X, Y độc lập, thì U = g(X), V = h(Y) cũng độc lập
>
>
>
> Khái quát lên **X1, ...Xn** mutually độc lập ⇨ Ui = gi(**Xi**) cũng mutually độc lập

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất của hai định lý mở rộng từ trường hợp hai biến (bivariate) sang nhiều vector ngẫu nhiên độc lập. Cần lưu ý tính hai chiều (nếu và chỉ nếu) ở Định lý 4.6.11 và điều kiện về miền hỗ trợ (support).
>
> **🟡 Minor issues**
>
> **1.** *"**X1, X2,...Xn** sẽ là các rv vector multually độc lập nếu tồn tại các hàm gi(xi)..."*
>
> Định lý 4.6.11 là điều kiện cần và đủ ('if and only if'). Cách diễn đạt 'nếu tồn tại' mới chỉ nhấn mạnh chiều đủ, cần làm rõ đây là quan hệ tương đương hai chiều (nếu và chỉ nếu) giống như bạn đã nêu ở phần bivariate.
>
>
> **✓ Strengths**
> - Nhận thức rõ tính kế thừa và khái quát hóa từ các kết quả biến ngẫu nhiên hai chiều lên họ các vector ngẫu nhiên.
> - Nắm chuẩn định lý biến đổi: hàm số chỉ phụ thuộc vào từng thành phần độc lập sẽ cho ra các biến mới độc lập với nhau.
>
> **💡 Deeper notes**
> - Để tích f(x1, ..., xn) = g1(x1)...gn(xn) thỏa mãn, miền hỗ trợ (support) của vector ghép cũng phải tách rời được thành tích Descartes của các miền hỗ trợ thành phần, không bị ràng buộc phụ thuộc chéo.
> - Các hàm gi(xi) trong định lý phân rã không nhất thiết phải là hàm mật độ xác suất biên (marginal pdf/pmf), chỉ cần là các hàm khả vi/đo được không âm sao cho tích của chúng bằng mật độ đồng thời.

**🔗 See also:** [Lemma 5.3.3 — proof (3/3): independence of random vectors via joint PDF](./53_sampling_from_the_normal_distribution.md#node-25t5b1y)

<br>

<a id="node-mokq7p0"></a>

###### Multivariate transformations — generalization of non one-to-one transformations
<sub>Phép biến đổi đa biến — khái quát biến đổi không đơn ánh</sub>

<p align="center"><kbd><img src="assets/awrsah50xz4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lnia15lqw48.png" width="80%"></kbd></p>

> [!NOTE]
> Cái này y như (khái quát) của 4.3.6 là nếu mapping từ 𝒜 → ℬ ko 1-1.
>
>
>
> Nhưng thỏa các điều kiện sau:
>
>
>
> 1) Có partition của 𝒜: P((X,Y) ∈ A0) = 0
>
>
>
> 2) Trên các A1, A2, thì qua g1, g2 đều map tới ℬ, và là mapping 1-1 (mà mapping 1-1 ở đây còn thêm ý là ta có thể tìm được hàm inverse để từ u,v tìm được x,y trên Ai nữa)
>
>
>
> Khi đó
>
>
>
> f𝐔(**u**) = Σ f𝐗(h1i(**u**), ...hni(**u**)) |Ji| (\*)
>
>
>
> Nhắc lại cái này y như ở trường hợp 2 biến:
>
>
>
> U = g1(X,Y) V = g2(X,Y) mà mapping x,y → u,v không 1-1.Khi đó nếu có thể chỉ ra có partition A0,A1,...Ak của 𝒜 Sao cho:
>
>
>
> 1) P((X,Y) ∈ A0) = 0
>
>
>
> 2) trên Ai thì với x,y ∈ Ai thì g1(x,y), g2(x,y) đều ∈ ℬ
>
>
>
> và với u,v = g1(x,y), g2(x,y) ∈ ℬ với x,y ∈ Ai ta có thể tìm x = h1i(u,v) và y = h2i(u,v)
>
>
>
> Khi đó, define Ji là ∂(x,y)/∂(u,v) với quan hệ x = h1i(u,v) và y = h2i(u,v)
>
>
>
> thì ta sẽ có fU,V(u,v) = Σi fX,Y(h1i(u,v), h2i(u,v)) |Ji|
>
>
>
> thì ở đây nếu mình coi (U,V) là 𝐔 và (X,Y) là 𝐗 thì nó chính là công thức trên (\*) thôi
>
>
>
> f𝐔(**u**) = Σi f𝐗(h1i(**u**),h2i(**u**)) | Ji |

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất của định lý đổi biến tổng quát cho vector ngẫu nhiên thông qua việc liên hệ trực quan với trường hợp 2 biến đã học.
>
> **🟡 Minor issues**
>
> **1.** *"1) Có partition của 𝒜: P((X,Y) ∈ A0) = 0"*
>
> Ở phần đầu đang nói về trường hợp tổng quát vector ngẫu nhiên n chiều nhưng bạn ghi nhầm ký hiệu (X,Y) thay vì vector X = (X1, ..., Xn).
>
> **2.** *"fU(u) = Σi f𝐗(h1i(u),h2i(u)) | Ji |"*
>
> Ở dòng cuối cùng khi kết luận cho vector X tổng quát, bạn chỉ ghi 2 thành phần (h1i, h2i) thay vì đầy đủ n thành phần (h1i, ..., hni) như bạn đã viết đúng ở công thức (*) phía trên.
>
>
> **✓ Strengths**
> - Hiểu chính xác cách phân hoạch không gian mẫu khi phép biến đổi không phải là 1-1 toàn phần.
> - Liên hệ mạch lạc, chuẩn xác giữa công thức mở rộng n chiều và công thức 2 biến của mục 4.3.6.
>
> **💡 Deeper notes**
> - Định lý còn yêu cầu thêm điều kiện kỹ thuật là định thức Jacobian Ji không được triệt tiêu hoàn toàn trên miền B (do not vanish identically on B) và các đạo hàm riêng phải liên tục.

<br>

<a id="node-cdhes1j"></a>

###### Multivariate transformations — example
<sub>Phép biến đổi đa biến — ví dụ áp dụng</sub>

<p align="center"><kbd><img src="assets/4lt0ke5ktul.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3v0ctp2y689.png" width="80%"></kbd></p>

> [!NOTE]
> Áp dụng vô ví dụ này
>
> QUAY LẠI SAU

<br>

<a id="node-7d519ii"></a>

###### Order statistics — introduction
<sub>Thống kê thứ tự — giới thiệu</sub>

<p align="center"><kbd><img src="assets/wur25a07knn.png" width="80%"></kbd></p>

<br>


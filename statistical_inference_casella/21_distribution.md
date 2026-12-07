# 2.1 Distribution

📊 **Progress:** `15` Notes | `21` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**15 note · 1 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Functions of a random variable** · Hàm của biến ngẫu nhiên | |
| 1 | [Functions of RVs — concept and sample space mapping](#node-v2c2n9j)<br><sub>Hàm của BNN — khái niệm và ánh xạ không gian mẫu</sub> |  |
| 2 | [Functions of RVs — induced probability and discrete PMF](#node-0tf8zjy)<br><sub>Hàm của BNN — xác suất cảm sinh và PMF rời rạc</sub> |  |
| | **Example — Binomial distribution PMF** · Ví dụ — PMF của phân phối nhị thức | |
| 3 | [Binomial PMF — derivation from Bernoulli trials](#node-0a96xaz)<br><sub>PMF nhị thức — dẫn xuất từ chuỗi phép thử Bernoulli</sub> |  |
| | **CDF technique and complications** · Phương pháp CDF và các trở ngại | |
| 4 | [CDF technique — general formulation and computational obstacles](#node-yfzgx1w)<br><sub>Phương pháp CDF — công thức tổng quát và trở ngại tính toán</sub> |  |
| 5 | [CDF technique — example with sin²(X)](#node-zdtg5p1)<br><sub>Phương pháp CDF — ví dụ với sin²(X)</sub> |  |
| | **Theorem 2.1.3 — CDF of monotone transformation** · Định lý 2.1.3 — CDF của hàm biến đổi đơn điệu | |
| 6 | [Theorem 2.1.3 — proof (1/2): increasing and decreasing cases](#node-sjshzi1)<br><sub>Định lý 2.1.3 — chứng minh (1/2): trường hợp đồng biến và nghịch biến</sub> |  |
| 7 | [Theorem 2.1.3 — proof (2/2): conclusion](#node-8ixo1nj)<br><sub>Định lý 2.1.3 — chứng minh (2/2): kết luận</sub> |  |
| | **Example — Distribution of -log(X)** · Ví dụ — Phân phối của -log(X) | |
| 8 | [Distribution of -log(X) — derivation using monotone CDF method](#node-ag2rjy2)<br><sub>Phân phối của -log(X) — dẫn xuất bằng phương pháp CDF đơn điệu</sub> |  |
| | **Theorem 2.1.5 — Transformation theorem for PDF** · Định lý 2.1.5 — Định lý biến đổi hàm mật độ | |
| 9 | [Theorem 2.1.5 — proof by differentiation of CDF](#node-m779doj)<br><sub>Định lý 2.1.5 — chứng minh qua đạo hàm của CDF</sub> |  |
| | **Example — Inverted gamma distribution** · Ví dụ — Phân phối gamma nghịch đảo | |
| 10 | [Inverted gamma — deriving PDF of 1/X](#node-rpp5mf7)<br><sub>Gamma nghịch đảo — tìm PDF của 1/X</sub> |  |
| | **Transformation Y = X²** · Biến đổi Y = X² | |
| 11 | [Transformation Y = X² — non-monotone analysis via CDF](#node-6yi0r3h)<br><sub>Biến đổi Y = X² — phân tích hàm không đơn điệu qua CDF</sub> | [▶ Video 1](https://www.youtube.com/watch?v=KRX39ibcBlE)<br><sub>PDF của Y=X² — Statistical Inference - Casella</sub> |
| | **Theorem 2.1.8 — Partition theorem for transformations** · Định lý 2.1.8 — Định lý phân hoạch cho phép biến đổi | |
| 12 | [Theorem 2.1.8 — statement and proof outline](#node-hbxp4xf)<br><sub>Định lý 2.1.8 — phát biểu và phác thảo chứng minh</sub> |  |
| 13 | [Theorem 2.1.8 — application to standard normal squared giving χ²₁](#node-f14tr9i)<br><sub>Định lý 2.1.8 — ứng dụng cho bình phương chuẩn tắc ra χ²₁</sub> |  |
| | **Theorem 2.1.10 — Probability integral transform** · Định lý 2.1.10 — Biến đổi tích phân xác suất | |
| 14 | [Theorem 2.1.10 — statement and quantile function intuition](#node-pxfeoev)<br><sub>Định lý 2.1.10 — phát biểu và trực giác về hàm phân vị</sub> |  |
| 15 | [Theorem 2.1.10 — proof of transformation to Uniform(0,1)](#node-gk21cay)<br><sub>Định lý 2.1.10 — chứng minh phép biến đổi sang Uniform(0,1)</sub> |  |

---

<a id="node-0qrdxlz"></a>

<br>

<a id="node-v2c2n9j"></a>

## Functions of RVs — concept and sample space mapping
<sub>Hàm của BNN — khái niệm và ánh xạ không gian mẫu</sub>

<p align="center"><kbd><img src="assets/l0hvyik43jj.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là thế này: giả sử ta có một **random variable X**, thì như đã biết từ Stat110, khi **apply một function g lên X**, ta sẽ có một **random variable** mới. Nói cách khác, gọi **Y = g(X)**, thì **Y là một rv**
>
>
>
> Thế thì đại ý là, dễ thấy rằng ta có thể **mô tả hành vi của Y** **dựa trên X**. Cụ thể là, ví dụ ta muốn **tính xác suất của event liên quan đến Y**, cụ thể là **event Y** ∈ **A, tức P(Y** ∈ **A)**.
>
>
>
> Dừng lại một chút để nói về event Y ∈ A. Như đã biết từ Stat110, random variable, bản chất nó **LÀ MỘT FUNCTION**. Và function này nhận input là một **POSSIBLE OUTCOME** trong **SAMPLE SPACE**, và output ra một **numerical** value, một con số. Hay nói nôm na là, function này gán label cho một possible outcome. Nên, **ví dụ** như nói r**v X có các discrete possible values là x1=1, x2=2, x3=3** thì tức là trong **(original) sample space có các possible outcomes** được map với x1, x2, x3, ví dụ **X(s1) = x1. X(s2) = x1, X(s3) = x2** (dĩ nhiên cũng có thể có nhiều possible outcomes được map với x1, ở đây là s1, s2)
>
>
>
> Thế thì, nói **X = x1**, tức là đang nói về possible outcome s1, s2, để rồi nếu s1 hoặc s2 xuất hiện thì chính là event X=1 xảy ra và random variable mang giá trị bằng 1 sau khi thực hiện experiment. Diễn đạt chuẩn theo toán học:
>
>
>
> **P_X(X = x) = P({s** ∈ **S: X(s) = x})**
>
>
>
> Vế phải **P là probability function** gắn với **original** **samplespace**. Còn **P_X là induced probability function** gắn với **"new" sample space là space các possible values của X**. Cho nên có thể ghi:
>
>
>
> **P_X(X=x1) = P({s1,s2})**
>
>
>
> Rồi, tiếp theo ta ôn lại khái niệm **event**, thì event chẳng qua là một **SUBSET** các possible outcome của SAMPLE SPACE. Ví dụ như **X = x1** là một event trong sample space của X (mình gọi là ΩX) nó sẽ chứa chứa possible value x1, và cũng có thể được định nghĩa bởi các p.o trong original sample space;
>
>
>
> X=x1 = {s ∈ Ω: X(s) = x1}
>
> Thế thì bây giờ quay lại Y. Cụ thể là event **(Y** ∈ **A)** thì như đã nói, nó mang ý nghĩa là **subset A** của sample space **ΩY**.
>
>
>
> Thế thì đại khái là **X = g(Y)** tạo ra một **mapping** giữa sample space của X: ΩX và sample space của Y: ΩY.
>
>
>
> Lưu ý là không có original sample space của Y, cả ΩX và ΩY đều là new sample space xuất hiện do random variable X và Y. Trong đó X map original sample space S với sample space ΩX và Y map sample space ΩX với ΩY. Lấy ví dụ như y1 = g(x1), y2 = g(x2) = g(x3)
>
>
>
> Và giả sử ta đặt A = {y1, y2}
>
>
>
> Ta nói qua P(Y ∈ A), dễ thấy nó sẽ chính là P(g(X) ∈ A), và do đó gs Casella nói rằng ta có thể mô ta hành vi của Y dựa vào X, cụ thể ở đây ta có thể dựa vào F_X(z) (ý nói distribution của X) và bản thân hàm g
>
>
>
> ====
>
>
>
> Thế thì sau đó gs Casella nói về việc, từ g(x): ΩX -&gt; ΩY, ta có thể define một mapping ngược lại g⁻¹ ΩY -&gt; ΩX
>
>
>
> Từ đó ta mới có cái gọi là INVERSE CỦA A, g⁻¹(A), thì g⁻¹(A) sẽ là mọi possible values của X trong ΩX mà thông qua g sẽ được map với các possible outcome trong subset A của ΩA:
>
>
>
> g⁻¹(A) = {x ∈ ΩX: g(x) ∈ A}
>
>
>
> với việc lấy ví dụ cụ thể như trên thì g⁻¹(A) = {x ∈ ΩX: g(x) ∈ {y1, y2}} = {x1, x2, x3}
>
>
>
> Thế thì tiếp theo, giả sử ta gọi set B ⊂ ΩY chỉ chứa y1 thôi: {y1}. Ta gọi đó là POINT-SET.
>
>
>
> Lúc bấy giờ, g⁻¹(B) có quyền ghi là g⁻¹({y1}) hoặc g⁻¹(y1) thôi, và đương nhiên nó sẽ là subset của ΩX chỉ chứa possible value sao cho g(x) = y1: g⁻¹(y1) = {x1}.
>
>
>
> Tương tự g⁻¹(y2) = {x2, x3}
>
>
>
> Thế thì với g⁻¹(y1) = {x1} thì nó cũng là point set, có thể ghi g⁻¹(y1) = x1

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu biết sâu sắc và trực quan về biến ngẫu nhiên, xác suất cảm sinh (induced probability) và ánh xạ ngược (preimage). Có một vài lỗi nhầm lẫn nhỏ về ký hiệu (gõ nhầm X = g(Y)) và việc đồng nhất hàm g với biến ngẫu nhiên Y.
>
> **🟡 Minor issues**
>
> **1.** *"Thế thì đại khái là X = g(Y) tạo ra một mapping giữa sample space của X: ΩX và sample space của Y: ΩY."*
>
> Đây là lỗi gõ nhầm (typo), đúng ra phải là Y = g(X) hoặc y = g(x), vì các câu trước và sau đều viết đúng chiều từ X sang Y.
>
> **2.** *"Trong đó X map original sample space S với sample space ΩX và Y map sample space ΩX với ΩY."*
>
> Về mặt định nghĩa chặt chẽ, biến ngẫu nhiên Y vẫn là một hàm đi từ không gian mẫu gốc S vào không gian giá trị (Y: S -> ΩY, với Y(s) = g(X(s))). Hàm ánh xạ từ ΩX sang ΩY là hàm số thực g (g: ΩX -> ΩY), không nên gọi bản thân biến ngẫu nhiên Y là hàm đi từ ΩX.
>
> **3.** *"Thế thì với g_inv(y1) = {x1} thì nó cũng là point set, có thể ghi g_inv(y1) = x1"*
>
> Ánh xạ ngược g^(-1) ở đây bản chất là nghịch ảnh (preimage) biến tập hợp thành tập hợp (takes sets into sets). Khi viết g^(-1)(y1) = x1, bạn đang chuyển từ một tập hợp {x1} thành một phần tử x1; chỉ nên viết như vậy khi g là hàm song ánh/khả nghịch từng điểm (point-to-point inverse).
>
>
> **✓ Strengths**
> - Hiểu rất rõ bản chất biến ngẫu nhiên là một hàm ánh xạ từ không gian mẫu ban đầu sang các giá trị số.
> - Phân biệt chuẩn xác giữa hàm xác suất gốc P trên S và hàm xác suất cảm sinh P_X trên không gian giá trị của X.
> - Minh họa khái niệm nghịch ảnh (inverse mapping of sets) rất trực quan và bám sát tinh thần của sách Casella & Berger.
>
> **💡 Deeper notes**
> - Trong lý thuyết đo, để hàm g(X) thực sự là một biến ngẫu nhiên hợp lệ thì hàm g phải là hàm đo được (measurable function, ví dụ hàm Borel), đảm bảo rằng với mọi tập con đo được A, g^(-1)(A) cũng là một biến cố đo được trong không gian của X.

<br>

<a id="node-0tf8zjy"></a>

### Functions of RVs — induced probability and discrete PMF
<sub>Hàm của BNN — xác suất cảm sinh và PMF rời rạc</sub>

<p align="center"><kbd><img src="assets/gnzyvimvaz8.png" width="80%"></kbd></p>

> [!NOTE]
> Để rồi từ đó một ta có quan hệ sau:
>
>
>
> (Y ∈ A) = (g(X) ∈ A) 
>
>
>
> = {x ∈ ΩX: g(x) ∈ A} 
>
>
>
> = {x ∈ ΩX: x ∈ g⁻¹(A)} 
>
>
>
> Cái này đồng nghĩa x ∈ ΩX ∩ g⁻¹(A) = g⁻¹(A) vì nó là tập con của ΩX
>
>
>
> = (X ∈ g⁻¹(A))
>
>
>
> Và như vậy:
>
>
>
> **P(Y** ∈ **A)** = P({x ∈ ΩX: g(x) ∈ A}) 
>
>
>
> = P({x ∈ ΩX: x ∈ g⁻¹(A)}) 
>
>
>
> = **P(X** ∈ **g⁻¹(A))**
>
>
>
> Và đến lượt P(X ∈ g⁻¹(A)) thì ta có thể dùng axiom 3 và pdf của X:
>
>
>
> = ∑x ∈ g⁻¹(A) P(X = x) 
>
>
>
> = **∑x** ∈ **g⁻¹(A) fX(x)**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú giải thích rất rõ ràng bản chất tập hợp của biến cố nghịch ảnh và cách áp dụng tiên đề Kolmogorov để tính xác suất cho biến ngẫu nhiên rời rạc. Chỉ có một chút nhầm lẫn nhỏ về thuật ngữ khi gọi pmf của biến ngẫu nhiên rời rạc là pdf.
>
> **🟡 Minor issues**
>
> **1.** *"Và đến lượt P(X ∈ g⁻¹(A)) thì ta có thể dùng axiom 3 và pdf của X"*
>
> Với biến ngẫu nhiên rời rạc thì hàm này chuẩn xác là hàm khối xác suất (pmf - probability mass function) chứ không phải hàm mật độ xác suất (pdf - probability density function).
>
> **2.** *"(Y ∈ A) = (g(X) ∈ A) = {x ∈ ΩX: g(x) ∈ A}"*
>
> Về mặt ký hiệu hình thức, (Y ∈ A) là một biến cố (tập con của không gian mẫu Ω gốc), trong khi {x ∈ ΩX: g(x) ∈ A} là tập con trong không gian giá trị (support) của X. Sự đồng nhất hóa này phổ biến và dễ hiểu khi làm việc trực tiếp trên không gian giá trị của X, nhưng về mặt đo lường học là hai tập trên hai không gian khác nhau.
>
>
> **✓ Strengths**
> - Diễn giải chi tiết từng bước logic từ biến cố (Y ∈ A) sang nghịch ảnh g⁻¹(A) rất trực quan và chính xác.
> - Nhận diện đúng việc sử dụng tiên đề cộng thứ 3 của Kolmogorov (tính cộng đếm được) để chuyển từ xác suất tập hợp sang tổng xác suất các điểm rời rạc.
>
> **💡 Deeper notes**
> - Trong sách giáo khoa, công thức cuối cùng được áp dụng cụ thể cho biến cố đơn vị A = {y} để suy ra hàm pmf f_Y(y) = ∑_{x ∈ g⁻¹(y)} f_X(x), việc bạn viết tổng quát cho tập A bất kỳ cũng hoàn toàn chính xác.

<br>

<a id="node-0a96xaz"></a>

#### Binomial PMF — derivation from Bernoulli trials
<sub>PMF nhị thức — dẫn xuất từ chuỗi phép thử Bernoulli</sub>

<p align="center"><kbd><img src="assets/kp930g3x3mk.png" width="80%"></kbd></p>

> [!NOTE]
> Gặp lại Binomial distribution. Stat110 mình đã biết story của nó (Bin(n, p))
> là số Bern(p) trial thành công trong chuỗi n trials iid
>
>
>
> Lập luận về pmf fX(x) = P(X = x): Xét event X = x, = {s ∈ Ω: X(s) = x}
> với s là chuỗi kết quả của n Bern(p) trial thì để X(s) = x đồng nghĩa trong
> chuỗi có x trial success và n - x trial fail.
>
>
>
> Thế thì để cho dễ lấy ví dụ n = 5, và x = 3, khi đó một s trong tập trên
> sẽ là SFFSS (với S = Success, F = Fail).
>
>
>
> Và possible outcome chính là intersection của các event: 
>
>
>
> s = Sxxxx ∩ xFxxx ∩ xxFxx ∩ xxxSx ∩ xxxxS
>
>
>
> Xét event Sxxxx, nó sẽ tương ứng 1-1 với event "lần trial thứ nhất ra success"
> Do đó P({s ∈ Ω: s ∈ Sxxxx}) cũng bằng P(lần trial thứ nhất ra success) và
> theo đó, nó bằng p. Tương tự P({s ∈ Ω: s ∈ xFxxx}) bằng q.
>
>
>
> Vậy P({s}) = P(Sxxxx ∩ xFxxx ∩ xxFxx ∩ xxxSx ∩ xxxxS)
>
>
>
> = P({s ∈ Ω: s ∈ Sxxxx} ∩ {s ∈ Ω: s ∈ xFxxx} ∩ ...∩ {s ∈ Ω: s ∈ xxxxS} )
>
>
>
> = P(lần thứ 1 ra S ∩ lần thứ 2 ra F ∩ ... ∩ lần thứ 5 ra S)
>
>
>
> Mà các event này độc lập nên
>
>
>
> = P(lần thứ 1 ra S)*P(lần thứ 2 ra F)*... *P(lần thứ 5 ra S) 
>
>
>
> = pqqpp = p³q²
>
>
>
> Vậy đó là P({s}) với s = SFFSS, = p³q²
>
>
>
> Tuy nhiên dĩ nhiên ta cần tính P(X=x) = P({s ∈ Ω: X(s) = x})
>
>
>
> theo định nghĩa hàm xác suất P nó sẽ bằng Σ {s ∈ Ω: X(s) = x} P({s})
>
>
>
> Thế thì có thể thấy các possible outcome trong set này sẽ đều có dạng 
> là chuỗi kết quả có 3 success và 2 fail. Nên xác suất của chúng có thể tính
> tương tự như trên và đều sẽ là p³q². Hay nói cách khác, các possible
> outcome trong event này đều equally likely
>
>
>
> Vấn đề chỉ còn là tính tổng số p.o có trong set.
>
>
>
> Vậy có thể thấy đây là số các sắp xếp thứ tự của chuỗi chứa 3 S và 2 F 
> nhưng không quan tâm thứ tự của các S với nhau hay F với nhau.
>
>
>
> Và dễ thấy rằng nó cũng chỉ đơn giản là số cách chọn bộ 3 vị trí cho Success 
> event trong n = 5 vị trí, vì tương ứng với mỗi cách chọn thì còn lại sẽ là Fail
>
>
>
> Do đó tổng cộng số lượng là 5 choose 3
>
>
>
> Vậy P(X=x) = (n choose x)p^x(1-p^(n-x)
>
> Rồi giờ đặt Y = n - X
>
>
>
> Bảo tính fY(y) (cũng là P(Y = y).
>
>
>
> Lập luận trong sách đại khái là
>
>
>
> Xét event Y = y ⇔ g(X) = y ⇔ n - X = y ⇔ X = n - y
>
>
>
> Nên xét event Y = y có bản chất là {s ∈ Ω: Y(s) = y}
> thì vì Y(s) = y ⇔ n - X(s) = y ⇔ X(s) = y - n nên set
> này cũng chính là set {s ∈ Ω: X(s) = n - y} và đây
> thì lại chính là event X = n-y. 
>
>
>
> ⇨ P(Y = y) = P(X = n - y)
>
>
>
> Với việc đã chứng minh fX. thì P(X = n - y)
>
>
>
> = fX(n - y) = (n choose n - y)p(n-y)q^(n-n+y)
>
>
>
> = (n choose n - y)p^(n-y)q^y
>
>
>
> Áp dụng (n choose y) = (n choose n-y) thì ta có kết quả 
>
>
>
> fY(y) = (n choose y)p^n-yq^y
>
>
>
> Cho thành Y ~ Bin(q, n)
>
>
>
> ====
>
>
>
> Hoặc nếu ko nói theo original sample space thì nói theo
> range của X cũng được:
>
>
>
> Y = y là ∪ của {X = x: x = n - y}
>
>
>
> ⇨ P(Y = y) = P(∪ của {X = x: x = n - y}). Mà đây là
> ∪ của các disjoint event nên theo Axiom 2 (áp dụng cho 
> sample space của X, tức rang X) thì nó bằng:
>
>
>
> = Σ {mọi x: x = n-y} P(X=x)
>
>
>
> Và dĩ nhiên là cái tổng này chỉ có một hạng tử, 
>
>
>
> = P(X = x) với x = n - y, = P(X = n - y) là tiếp như trên

<br>

<a id="node-yfzgx1w"></a>

##### CDF technique — general formulation and computational obstacles
<sub>Phương pháp CDF — công thức tổng quát và trở ngại tính toán</sub>

<p align="center"><kbd><img src="assets/qrwoberysun.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0ij02v4rg5mm.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là vầy, như ta đã biết ta có thể xây dựng CDF của Y = g(X), để tìm 
> distribution của nó từ CDF của X với lập luận chung là:
>
>
>
> FY(y) = P(Y ≤ y) = P(g(X) ≤ y)
>
>
>
> Cái này nếu mô tả theo sample space gốc Ω:
>
>
>
> = P({s ∈ Ω: g(X(s)) ≤ y}) = Σ {s ∈ Ω: g(X(s)) ≤ y} P({s})
>
>
>
> Nhưng cũng được quyền mô ta theo sample space của X, vốn đã chứng minh
> cũng tuân theo axiom
>
>
>
> = P({x ∈ ΩX: g(x) ≤ y})  
>
>
>
> Cái này nếu X là discrete thì ta tiếp = Σ {x ∈ ΩX: g(x) ≤ y} P(X=x)
>
>
>
> Còn với continuous case thì theo định nghĩa pdf, cho phép ta tính xác suất
> của X nằm trong vùng A: P(X ∈ A) = ∫A fX(x)dx
>
>
>
> = ∫{x ∈ ΩX: g(x) ≤ y} fX(x)dx
>
>
>
> Thế thì ở đây gs nói về việc thực tế sẽ có khi gặp hai trở ngại:
>
>
>
> 1) KHÓ XÁC ĐỊNH CÁI SET A = {x ∈ ΩX: g(x) ≤ y} dĩ nhiên làm sao tính tích phân
>
>
>
> 2) XÁC ĐỊNH ĐƯỢC A NHƯNG BẢN CHẤT TÍNH CÁI TÍCH PHÂN KHÔNG
> PHẢI LÚC NÀO CŨNG DỄ

<br>

<a id="node-zdtg5p1"></a>

###### CDF technique — example with sin²(X)
<sub>Phương pháp CDF — ví dụ với sin²(X)</sub>

<p align="center"><kbd><img src="assets/3hj49jpwh8d.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4tfmui6o5lf.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này, X ~ Unif(0, 2π) (stat110 đã học, điều này có nghĩa là trên đoạn 
> [0, 2π] fX(x) đều bằng nhau (= c). Dựa vào yêu cầu valid của pdf ta phải
> có ∫-inf:inf fX(x)dx = ∫0:2π c dx = 1 ⇔ c|0:2π = 1 ⇔ c = 1/2π    
>
> Do đó pdf fX(x) = 1/ 2π khi x ∈ [0, 2π] và = 0 otherwise.
>
>
>
> Thế thì xét Y = g(X) = sin²(X).
>
>
>
> Lặp lại lập luận về bản chất của event (Y ∈ A): 
>
>
>
> (Y ∈ A) = (g(X) ∈ A) = ({x ∈ ΩX: g(x) ∈ A}) = (X ∈ g⁻¹(A)) = {s ∈ Ω: X(s) ∈ g⁻¹(A)}
>
>
>
> Ở đây A là (-inf, y)
>
>
>
> (Y ≤ y) = (g(X) = sin²(X) ≤ y) = ({x ∈ ΩX: sin²(x) ≤ y}) ⇔ (X ∈ g⁻¹(A))
>
>
>
> với g⁻¹(A) là {x ∈ ΩX: sin²(x) ≤ y} ⇔ {x ∈ ΩX: x ≤ x1 | x ≥ x4 | x2 ≤ x ≤ π}
>
>
>
> Theo đồ thị 2.1.1 thì tập g⁻¹(A) = {x ∈ ΩX: g(x) ≤ y} chính
> là {x ∈ ΩX: x ≤ x1 | x ≥ x4 | x2 ≤ x ≤ π}
>
>
>
> Nên P(Y ≤ y) = P({x ∈ ΩX: g(x) ≤ y}) 
>
>
>
> = **∫{x** ∈ **ΩX: x ≤ x1 | x ≥ x4 | x2 ≤ x ≤ π} fX(x)dx
>
>
>
> ĐẠI Ý MUỐN MINH HỌA MỘT CASE DÙ BÀI TOÁN CÓ VẺ ĐƠN GIẢN
> NHƯNG KẾT QỦA CDF CỦA Y KHÔNG ĐƠN GIẢN CHÚT NÀO KHI PHẢI
> TÍNH CÁI TÍCH PHÂN NÀY**

<br>

<a id="node-sjshzi1"></a>

###### Theorem 2.1.3 — proof (1/2): increasing and decreasing cases
<sub>Định lý 2.1.3 — chứng minh (1/2): trường hợp đồng biến và nghịch biến</sub>

<p align="center"><kbd><img src="assets/a6yr4qz346i.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/tzbggr0i9jg.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là thế này, như vừa rồi ta thấy một ví dụ cho thấy thách thức 
> để tìm distribution của Y = g(X)
>
>
>
> Tuy nhiên nếu ta gặp g có tính chất đơn điệu (monotone) tức là nó
> là hàm đồng biến hoặc nghịch biến thì việc xác định g⁻¹(Y < y) sẽ dễ:
>
>
>
> như đã biết (Y < y) = (g(X) ≤ y) = {x ∈ ΩX: g(x) ≤ y} (1)
>
>
>
> vì g monotone nên g(x) ≤ y ⇔ x ≤ g⁻¹(y) nếu nó là monotone increasing
>
>
>
> hoặc monotone decresing.
>
>
>
> nhờ vậy khi nó là increasing: (1) = {x ∈ ΩX: x ≤ g⁻¹(y)}, nó chính là (X ≤ g⁻¹(y))
>
>
>
> Từ đó FY(y) P(Y ≤ y) = P(X ≤ g⁻¹(y)) = **FX(g⁻¹(y)**
>
>
>
> còn khi nó dereasing thì (1) = {x ∈ ΩX: x ≥ g⁻¹(y)} và đây chính là (X ≥ g⁻¹(y))
>
>
>
> Từ đó FY(y) P(Y ≤ y) = P(X ≥ g⁻¹(y)) = 1 - P(X ≤ g⁻¹(y)) = **1 - FX(g⁻¹(y)**
>
>
>
> ====
> Ở trên khi mình viết P(X ≤ g⁻¹(y)) = FX(g⁻¹(y) thì có thể hiểu là ta đang dùng
> định nghĩa của CDF FX(x) = P(X ≤ x)
>
>
>
> Hoặc cùng có thể hiểu P(X ≤ g⁻¹(y)) = P(X ∈ (-inf, g⁻¹(y)) để rồi dùng pdf:
>
>
>
> = ∫-inf: g⁻¹(y) fX(x)dx

<br>

<a id="node-8ixo1nj"></a>

###### Theorem 2.1.3 — proof (2/2): conclusion
<sub>Định lý 2.1.3 — chứng minh (2/2): kết luận</sub>

<p align="center"><kbd><img src="assets/08i7dc2ok1ov.png" width="80%"></kbd></p>

> [!NOTE]
> Và lập luận này cũng đã chứng
> minh cho Theorem 2.1.3

<br>

<a id="node-ag2rjy2"></a>

###### Distribution of -log(X) — derivation using monotone CDF method
<sub>Phân phối của -log(X) — dẫn xuất bằng phương pháp CDF đơn điệu</sub>

<p align="center"><kbd><img src="assets/a33cnbcn6el.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi ta gặp lại unif(0,1). Như đã biết với unif(a, b) thì pdf fX(x) = 1/(b-a) khi
> x ∈ [a, b]. Nên với unif(0,1) fX(x) = 1 khi x ∈ [0, 1] và 0 otherwise
>
>
>
> FX(x) theo định nghĩa = P(X ≤ x) = ∫-inf:x 1 dt (t là dummy variable)
>
>
>
> Dùng FTC part 2 nói rằng ∫a:x f(t)dt là hàm F(x) sao cho d/dx F(x) =f(x)
>
>
>
> Do đó ở đây ta có ∫-inf:x 1 dt thì f(t) = 1, ⇨ Kết quả trên bằng **F(x) = x**
> vì d/dx F(x) = 1.
>
>
>
> Giờ ta có Y = g(X) = - log X
>
>
>
> Để kiểm tra xem hàm g có monotone increasing hay decreasing hay không
> thì ta kiểm tra d/dx g(x) = -1/x với x trong khoảng (0,1) thì -1/x < 0. Theo 
> MIT 18.01, ta biết hàm số này sẽ luôn decreasing trong trong khoảng (0,1)
>
>
>
> Do đó FY(y) = P(Y ≤ y) = P(- logX ≤ y) = P(log X ≥ -y) = P(X ≥ e^-y)
> = 1 - P(X ≤ e^-y) = 1 - FX(e^-y) = 1 - e^-y

<br>

<a id="node-m779doj"></a>

###### Theorem 2.1.5 — proof by differentiation of CDF
<sub>Định lý 2.1.5 — chứng minh qua đạo hàm của CDF</sub>

<p align="center"><kbd><img src="assets/znmc5ok4r7.png" width="80%"></kbd></p>

> [!NOTE]
> Xuất phát từ FY(y) = FX(g⁻¹(y)) ta mới áp dụng tiếp tính chất  là fY(y) = d/dy
> FY(y) để có :
>
>
>
> a) Nếu g increasing:
>
>
>
> fY(y) = d/dy FY(y) = d/dy FX(g⁻¹(y))
>
>
>
> = d/d g⁻¹(y) FX(g⁻¹(y)) . d/dy g⁻¹(y)
>
>
>
> = d/dx FX(x) . d/dy g⁻¹(y)
>
>
>
> = fX(x) . d/dy x
>
>
>
> = fX(g⁻¹(y) dx/dy
>
>
>
> ⇨ fY(y) = fX(g⁻¹(y) dx/dy = fX(g⁻¹(y)) d/dy g⁻¹(y)
>
>
>
> b) Nếu g decreasing:
>
>
>
> fY(y) = d/dy FY(y) = d/dy [1 - FX(g⁻¹(y))]
>
>
>
> = - d/dy FX(g⁻¹(y))
>
>
>
> = - d/d g⁻¹(y) FX(g⁻¹(y)) . d/dy g⁻¹(y)
>
>
>
> = - d/dx FX(x) . d/dy g⁻¹(y)
>
>
>
> = - fX(x) . d/dy x
>
>
>
> = - fX(g⁻¹(y) dx/dy
>
>
>
> ⇨ fY(y) = - fX(g⁻¹(y) d/dy g⁻¹(y)
>
>
>
> Vậy **f(Y) = fX(g⁻¹(y)) |d/dy g⁻¹(y)|**
>
>
>
> Đây là transformation theorem đã học trong stat110
>
>
>
> (trong stat110 gs chỉ assume case increasing)

<br>

<a id="node-rpp5mf7"></a>

###### Inverted gamma — deriving PDF of 1/X
<sub>Gamma nghịch đảo — tìm PDF của 1/X</sub>

<p align="center"><kbd><img src="assets/2snoj045qar.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ineea3pmk0o.png" width="80%"></kbd></p>

> [!NOTE]
> Thử làm ví dụ này f(x) = x^(n-1) e^-x/β / (n - 1)! β^n x ∈ (0, inf)
>
>
>
> Đây là pdf của Gamma distribution
>
>
>
> Cần tìm distribution của Y = 1/X
>
>
>
> Áp dụng theorem:
>
>
>
> fY(y) = fX(g⁻¹(y)) |d/dy g⁻¹(y)|
>
>
>
> y = 1/x ⇨ x = 1/y
>
>
>
> = fX(1/y) |d/dy 1/y| 
>
>
>
> = (1/y)^(n-1) e^[-(1/y)/β] / (n - 1)! β^n
>
>
>
>  đây là pdf của inverted gamma (stat110 chưa thấy)

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **55/100** · ✗ Fix first
>
> Bạn đã nắm được hướng áp dụng công thức đổi biến, tuy nhiên bước tính toán cuối cùng đã bỏ quên số hạng đạo hàm Jacobian khiến hàm mật độ tìm được bị sai.
>
> **🔴 Critical issues**
>
> **1.** *"= (1/y)^(n-1) e^[-(1/y)/β] / (n - 1)! β^n"*
>
> Bạn đã bỏ quên việc nhân với số hạng Jacobian |d/dy (1/y)| = 1/y². Do thiếu 1/y², biểu thức thu được không phải là pdf đúng (số mũ chuẩn của 1/y phải là n + 1 chứ không phải n - 1).
>
>
> **🟡 Minor issues**
>
> **1.** *"đây là pdf của inverted gamma (stat110 chưa thấy)"*
>
> Chưa ghi rõ miền xác định (support) của biến ngẫu nhiên mới Y, cụ thể là y ∈ (0, ∞).
>
>
> **✓ Strengths**
> - Nhớ đúng công thức biến đổi biến ngẫu nhiên liên tục một chiều.
> - Tìm đúng hàm nghịch đảo x = g⁻¹(y) = 1/y.
>
> **💡 Deeper notes**
> - Số hạng Jacobian 1/y² rất quan trọng vì nó bù trừ cho sự co giãn của trục số khi đổi biến, đảm bảo tích phân toàn miền của pdf mới vẫn bằng 1.

<br>

<a id="node-6yi0r3h"></a>

###### Transformation Y = X² — non-monotone analysis via CDF
<sub>Biến đổi Y = X² — phân tích hàm không đơn điệu qua CDF</sub>

> ▶ **Video 1/1** bắt đầu ở note này (note 11/15) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/2mtuj27hhdp.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này Y = g(X) = X²
>
>
>
> Ôn lại lập luận gốc là, xét event Y = g(X) ∈ A
>
>
>
> Nếu viết đơn giản thì: g(X) ∈ A ⇔ X ∈ g⁻¹(A) ⇒ P(Y ∈ A) = P(X ∈ g⁻¹(A))
>
>
>
> Nhưng có thể lập luận từ bản chất để hiểu rõ hơn:
>
>
>
> g(X) ∈ A = {s ∈ S: g(X(s)) ∈ A}, 
>
>
>
> mà g(X(s)) ∈ A ⇔ X(s) ∈ g⁻¹(A) 
>
>
>
> nên tập này cũng bằng {s ∈ S: X(s) ∈ g⁻¹(A)} và đây cũng là event X ∈ g⁻¹(A).
>
>
>
> Do đó ta có tập {s ∈ S: g(X(s)) ∈ A} = {s ∈ S: X(s) ∈ g⁻¹(A)}, nên P({s ∈ S: g(X(s)) ∈ A}) = P({s ∈ S: X(s) ∈ g⁻¹(A)})
>
>
>
> ⇔ P(Y ∈ A) = P(X ∈ g⁻¹(A))
>
>
>
> ---
>
>
>
> Nhờ logic này ta có thể, từ X ta có thể xác định distribution của Y = g(X)
>
>
>
> ---
>
>
>
> Xét event Y ≤ y, có thể coi là Y ∈ A với A = {tập các số thực ≤ y},
>
>
>
> thì giống như trên, event này có bản chất là tập sau đây {s ∈ S: g(X(s)) = \[X(s)\]² ∈ A (tức \[X(s)\]² ≤ y)}
>
>
>
> mà theo đại số cơ bản, với x² ≤ y ⇔ -√y ≤ x ≤ √y nếu y ≥ 0, và x ∈ ∅ nếu y &lt; 0 nên: 
>
>
>
> nên \[X(s)\]² ≤ y ⇔ -√y ≤ X(s) ≤ √y khi y &gt; 0
>
>
>
> Do vậy tập {s ∈ S: g(X(s)) = \[X(s)\]² ∈ A (tức \[X(s)\]² ≤ y)} bằng với tập này: 
>
>
>
> {s ∈ S: -√y ≤ X(s) ≤ √y}, đây cũng là {s ∈ S: X(s) ∈ g⁻¹(A)}
>
>
>
> Do đó xác suất hai tập bằng nhau:
>
>
>
> P({s ∈ S: g(X(s)) = \[X(s)\]² ∈ A (tức \[X(s)\]² ≤ y)}) = P({s ∈ S: -√y ≤ X(s) ≤ √y}, đây cũng là {s ∈ S: X(s) ∈ g⁻¹(A)})
>
>
>
> ⇔ P(g(X) ≤ y) = P(-√y ≤ X ≤ √y)
>
>
>
> ⇔ P(Y ≤ y) = P(-√y ≤ X ≤ √y)
>
>
>
> ---
>
>
>
> Tới đây, dùng định nghĩa pdf:
>
>
>
> Ôn lại định nghĩa nếu X có pdf f(x): f(x): P(X ∈ A) = ∫\_A f(x)dx
>
>
>
> Cũng là khi A = (-∞, x),  P(X ≤ x) = ∫-∞:x f(t)dt
>
>
>
> Theo định nghĩa của CDF, FX(x) = P(X ≤ x), theo định nghĩa của pdf, nó lại = ∫-∞:x f(t)dt
>
>
>
> Do đó FX(x) = ∫-∞:x f(t)dt
>
>
>
> Dựa vào FTC1: G(.), f(.): G(x) = ∫-inf:x f(t)dt, G gọi là nguyên hàm của f, d/dx G(x) = f(x)
>
>
>
> FTC2: nếu G là nguyên hàm của f: ∫a:b f(x)dx = G(b) - G(a)
>
>
>
> Cho nên FX(x) chính là nguyên hàm của fX(x), d/dx F(x) = fX(x)
>
>
>
> P(-√y ≤ X ≤ √y) = ∫-√y:√y fX(x)dx.
>
>
>
> ---
>
>
>
> Dùng FTC1 cho biết: khi F là anti-derivative của f: tức d/dx F(x) = f(x) thì ∫a:b f(x)dx = F(b) - F(a).
>
>
>
> Ở đây với định nghĩa của CDF: FX(x) = P(X ≤ x), dùng pdf, = ∫-inf:x fX(t)dt. Theo FTC2, khi G(x) = ∫-inf:x f(t)dt thì d/dx G(x) = f(x). Vậy FTC2 cho ta: d/dx FX(x) = fX(x).
>
>
>
> Từ đó dùng FTC1, ta có ∫-√y:√y fX(x)dx = FX(√y) - FX(-√y)
>
>
>
> Vậy tới đây ta có FY(y) = FX(√y) - FX(-√y)
>
>
>
> Lấy đạo hàm theo y để có pdf:
>
>
>
> fY(y) = d/dy FY(y) = d/dy \[FX(√y) - FX(-√y)\]
>
>
>
> = d/dy FX(√y) - d/dy FX(-√y)
>
>
>
> = d/d√y FX(√y) . d/dy √y - d/d(-√y) FX(-√y) . d/dy (-√y)
>
>
>
> = fX(√y) . (1/2)y⁻½ - fX(-√y) . (-1/2)y⁻½
>
>
>
> = (1/2√y) fX(√y) + (1/2√y) fX(-√y)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=KRX39ibcBlE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích cặn kẽ từ bản chất không gian mẫu (sample space) và tiền ảnh (pre-image) đến định lý cơ bản của giải tích và quy tắc chuỗi.
>
> **✓ Strengths**
> - Diễn giải chính xác bản chất xác suất của biến ngẫu nhiên thông qua tập nghiệm tiền ảnh trên không gian mẫu {s in S: X(s) in g^-1(A)}.
> - Tự liên hệ chặt chẽ với Định lý cơ bản của Giải tích (FTC) để làm rõ mối quan hệ giữa CDF và PDF trước khi lấy đạo hàm.
> - Thực hiện đạo hàm hàm hợp (chain rule) cẩn thận từng bước, xử lý dấu trừ chính xác.
>
> **💡 Deeper notes**
> - Để biểu thức của hàm mật độ f_Y(y) hoàn chỉnh trên toàn bộ trục số thực R, nên viết kết quả dưới dạng hàm từng khúc (piecewise) kèm điều kiện f_Y(y) = 0 khi y <= 0.

**🔗 See also:** [Theorem 5.3.1 — lemma 5.3.2: properties of chi-squared distribution](./53_sampling_from_the_normal_distribution.md#node-udtt0nq)

<br>

<a id="node-hbxp4xf"></a>

###### Theorem 2.1.8 — statement and proof outline
<sub>Định lý 2.1.8 — phát biểu và phác thảo chứng minh</sub>

<p align="center"><kbd><img src="assets/rvd4h4583u.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu đại khái là , định lý này nói rằng nếu sample space của X, 𝒳 mà có thể chia thành các partition A0, A1,....Ak
>
>
>
> Sao cho hàm g(x) = g1(x) nếu x ∈ A1, g(x) = g2(x) nếu x ∈ A2
>
>
>
> Rồi, đặt 𝒴 là set ảnh của 𝒳: tức là 𝒴 là {g(x) với x ∈ 𝒳)
>
>
>
> và các hàm này đều đơn điệu, tức là mapping 1-1 từ Ai - Y
>
>
>
> Khi đó ta có fY(y) = Σ fX(gi⁻¹(y)) d/dy |gi⁻¹(y)| y ∈ 𝒴
>
>
>
> Thử chứng minh xem được ko:
>
>
>
> Theo kinh nghiệm từ stat110: Hãy bắt đầu từ cdf P(Y &lt; y)
>
>
>
> và xét event Y &lt; y, cũng là g(X) &lt; y
>
>
>
> P(Y &lt; y) = P(g(X) &lt; y) = P({x ∈ 𝒳: g(x) &lt; y})
>
>
>
> = Σ P({x ∈ Ai: g(x) &lt; y})
>
>
>
> = Σi=1,2...k P({x ∈ Ai: g(x) &lt; y}) vì P({x ∈ A0: g(x) &lt; y)} = P(∅) = 0
>
>
>
> = Σi=1,2...k P({x ∈ Ai: gi(x) &lt; y}) vì x ∈ Ai ⇨ g(x) = gi(x)
>
>
>
> = Σi=1,2...k P({x ∈ Ai: gi(x) &lt; y})
>
>
>
>
>
> Tới đây ta sẽ lấy đạo hàm theo y:
>
>
>
> d/dy P(Y &lt; y) = d/dy FY(y) = d/dy Σi=1,2...k P({x ∈ Ai: gi(x) &lt; y})
>
>
>
> = Σi=1,2...k d/dy P({x ∈ Ai: gi(x) &lt; y})
>
>
>
> ====
>
>
>
> Và ta xét những hạng tử P({x ∈ Ai: gi(x) &lt; y}) với gi monotone increasing
>
>
>
> ⇨ gi(x) &lt; y ⇔ x &lt; gi⁻¹(y)
>
>
>
> ⇨ P({x ∈ Ai: gi(x) &lt; y}) = P({x ∈ Ai: x &lt; gi⁻¹(y)})
>
>
>
> = ∫Ai ∩ (-inf, gi⁻¹(y)) fX(x)dx
>
>
>
> Đặt xi = gi⁻¹(y) cho gọn
>
>
>
> Lấy đạo hàm theo y:
>
>
>
> d/dy ∫Ai ∩ (-inf, xi) fX(t)dt
>
>
>
> = \[ d/xi ∫Ai ∩ (-inf, xi) fX(t)dt \] \[d/dy xi\] | chain rule
>
>
>
> Xét ∫Ai ∩ (-inf, xi) fX(t)dt , vì xi ∈ Ai nên Ai ∩ (-inf, xi) = (Ai_lower, xi)
>
>
>
> ⇨ ∫(Ai_lower, xi) fX(t)dt
>
>
>
> Theo FTC ∫-inf:x fX(t)dt = FX(x) ⇨ ∫-inf:a fX(t)dt = FX(a) = some constant c ⇨ ∫a:x fX(t)dt = FX(x) + some constant
>
>
>
> ⇨ ∫Ai ∩ (-inf, xi) fX(t)dt = ∫(Ai_lower, xi) fX(t)dt = FX(xi) + some constant c
>
>
>
> ⇨ d/dxi ∫Ai ∩ (-inf, xi) fX(t)dt = d/dxi \[ FX(xi) + some constant c\]
>
>
>
> = d/dxi FX(xi) + d/dxi \[some constant c\]
>
>
>
> = d/dxi FX(xi) + 0
>
>
>
> = fX(xi)
>
>
>
> Vậy tóm lại ta có:
>
>
>
> d/dy P({x ∈ Ai: gi(x) &lt; y}) với gi monotonic increasing
>
>
>
> = fX(xi) d/dy xi = **fX(gi⁻¹(y)) d/dy gi⁻¹(y)**
>
>
>
> ===
>
>
>
> Xét những hạng tử P({x ∈ Ai: gi(x) &lt; y}) với gi monotone decreasing
>
>
>
> ⇨ gi(x) &lt; y ⇔ x &gt; gi⁻¹(y)
>
>
>
> ⇨ P({x ∈ Ai: gi(x) &lt; y}) = P({x ∈ Ai: x &gt; xi})
>
>
>
> = ∫Ai ∩ (xi, inf) fX(x)dx
>
>
>
> = ∫xi:Ai_upper fX(x)dx
>
>
>
> Theo FTC, = FX(Ai_upper) - FX(xi)
>
>
>
> ⇨ d/dy P({x ∈ Ai: gi(x) &lt; y}) = d/dy \[FX(Ai_upper) - FX(xi)\]
>
>
>
> = d/dy FX(Ai_upper) - d/dy FX(xi)
>
>
>
> = 0 - d/dy FX(xi) | do FX(Ai_upper) = constant
>
>
>
> = - d/dy FX(xi)
>
>
>
> = - d/dxi FX(xi) d/dy xi | chain rule
>
>
>
> = - fX(xi) d/dy xi
>
>
>
> = - fX(gi⁻¹(y)) d/dy gi⁻¹(y)
>
>
>
>
>
> Vậy, tổng hợp lại, kết quả là
>
>
>
> Σ{i:gi đồng biến} fX(gi⁻¹(y)) d/dy gi⁻¹(y)
>
>
>
> Σ{j: gj nghịch biến} \[-fX(gi⁻¹(y)) d/dy gi⁻¹(y)\]= Σi fX(gi⁻¹(y)) | d/dy gi⁻¹(y) |
>
>
>
> ====
>
>
>
> Nếu y không thuộc 𝒴 thì sao?
>
>
>
> LÀM SAU

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã tự chứng minh lại Định lý 2.1.8 bằng phương pháp hàm phân phối tích lũy (CDF) cho cả hai trường hợp đơn điệu tăng và giảm một cách chính xác.
>
> **🟡 Minor issues**
>
> **1.** *"P({x ∈ A0: g(x) < y)} = P(∅) = 0"*
>
> Tập hợp A0 (exceptional set) không nhất thiết là tập rỗng ∅. Nó có thể chứa các điểm (chẳng hạn như các mút khoảng), nhưng có xác suất P(X ∈ A0) = 0 theo giả thiết của định lý.
>
> **2.** *"fY(y) = Σ fX(gi_inv(y)) d/dy |gi_inv(y)| y ∈ 𝒴"*
>
> Cách đặt dấu trị tuyệt đối ở tóm tắt ban đầu bị nhầm vị trí (phải là trị tuyệt đối của đạo hàm |d/dy gi^(-1)(y)|, chứ không phải đạo hàm của trị tuyệt đối). Tuy nhiên ở cuối bài chứng minh bạn đã sửa lại đúng.
>
>
> **✓ Strengths**
> - Tự triển khai thành công phép chứng minh định lý biến đổi đa nhánh thông qua CDF thay vì chỉ chép lại công thức.
> - Xử lý chuẩn xác sự đảo chiều bất đẳng thức và dấu âm sinh ra từ đạo hàm của hàm nghịch biến để đưa về dấu giá trị tuyệt đối.
>
> **💡 Deeper notes**
> - Đối với trường hợp y ∉ 𝒴 (mà bạn để 'LÀM SAU'): Do 𝒴 là ảnh chung của mọi Ai, nên nếu y ∉ 𝒴 thì sự kiện {Y = y} không thể xảy ra từ bất kỳ Ai nào (ngoại trừ tập A0 có độ đo 0), do đó FY(y) là hằng số lân cận hoặc P(Y ∈ dy) = 0, dẫn tới fY(y) = 0.
> - Giả thiết mỗi Ai là một khoảng liên tục (hoặc hợp hữu hạn các khoảng) để Ai ∩ (-inf, xi) có dạng (Ai_lower, xi) là một chi tiết kỹ thuật nền giúp áp dụng Định lý cơ bản của Giải tích (FTC) một cách chặt chẽ.

<br>

<a id="node-f14tr9i"></a>

###### Theorem 2.1.8 — application to standard normal squared giving χ²₁
<sub>Định lý 2.1.8 — ứng dụng cho bình phương chuẩn tắc ra χ²₁</sub>

<p align="center"><kbd><img src="assets/3fc22t50ro3.png" width="80%"></kbd></p>

> [!NOTE]
> Ứng dụng vô đây giúp ta tìm được pdf của Y = X² với X \~n (0,1)
>
>
>
> và như đã biết từ stat110, nó chính là χ²\_1

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt chính xác mục đích của ví dụ và liên hệ đúng với phân phối Chi bình phương (với 1 bậc tự do) từ kiến thức đã học.
>
> **✓ Strengths**
> - Nắm đúng bản chất: việc phân chia khoảng đơn điệu cho phép biến đổi và tìm hàm mật độ xác suất (pdf) của biến $Y = X^2$.
> - Nhận diện chính xác kết quả phân phối thu được là phân phối Chi bình phương (với 1 bậc tự do).
>
> **💡 Deeper notes**
> - Cần lưu ý thêm về số bậc tự do: $Y = X^2$ với $X \sim \mathcal{N}(0, 1)$ là phân phối Chi bình phương với đúng 1 bậc tự do ($\\chi^2_1$), dạng tổng quát $\\chi^2_k$ sẽ là tổng bình phương của $k$ biến chuẩn tắc độc lập.

**🔗 See also:** [Theorem 5.3.1 — lemma 5.3.2: properties of chi-squared distribution](./53_sampling_from_the_normal_distribution.md#node-udtt0nq)

<br>

<a id="node-pxfeoev"></a>

###### Theorem 2.1.10 — statement and quantile function intuition
<sub>Định lý 2.1.10 — phát biểu và trực giác về hàm phân vị</sub>

<p align="center"><kbd><img src="assets/k409q48d68h.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3btqee9efbv.png" width="80%"></kbd></p>

> [!NOTE]
> Gặp lại một cái đã học trong Stat110 - Tính universality của uniform(0,1)
>
>
>
> Đại khái nói là: Nếu ta có X là rv ~ FX(x) thì FX(X) sẽ ~ Unif(0,1).
>
>
>
> Ngược lại, nếu U ~Unif(0,1) thì X = F⁻¹(U) sẽ ~ F (tức có cdf là F)
>
>
>
> Thì ở đây chính là nói về phần 1 của universality.
>
>
>
> Đại khái ở đây nói là trước khi ta chứng minh theorem này thì có một ý thế
> này:
>
>
>
> Đầu tiên hãy nghĩ về bản chất , ý nghĩa của hàm CDF: F(t) = P(X ≤ t) cho
> thấy nó sẽ nhận vào một số tùy ý và spit out một con số xác suất. (nói con
> số xác suất ý là gía trị chỉ được nằm trong khoảng [0,1] Và số tùy ý nhận
> vào sẽ định ra một khoảng, và hàm F sẽ spit out bao nhiêu phần trăm xác
> suất mà giá trị của X sẽ nằm trong đó. Nên ví dụ nói F(30) = 0.25 thì có
> nghĩa là 25% thời gian giá trị của X sẽ nằm trong khoảng (-inf, 30)
>
>
>
> Bây giờ, ta sẽ hiểu về hàm F⁻¹: Nó sẽ làm ngược lại: nhận vào một con số
> xác suất, và spit out một con số để định ra một range từ -inf đến con số đó,
> nói cách khác, F⁻¹ sẽ nhận vào một con số xác suất và  spit out một range
> mà mà xác suất X nằm trong range bằng con số xác suất đưa vào. Ví dụ
> input là 25% thì output là 30, để có nghĩa là xác suất X nằm trong range
> (-inf, 30) = 25%
>
>
>
> Và đây F⁻¹, được gọi là quantile function.
>
>
>
> Điều này thể hiện qua, hay giúp ta hiểu cái này:
>
>
>
> F⁻¹(y) = x ⇔ F(x) = y, sẽ nghĩa là:
>
>
>
> Đưa con số xác suất (y) vào F⁻¹, nó trả ra cái range (-inf, x) mà xác suất  X
> nằm trong đó (-inf, x) là y (F(x) = P(X ≤ x) = y)
>
>
>
> Ngược lại
>
>
>
> Từ đây cũng giúp ta hiểu các khái niệm như 25% quantile. Đơn giản nó chỉ
> là con số spit out từ F⁻¹ khi input là 25%. Như đã nói, nó sẽ định ra một
> range mà 25% thời gian X sẽ nằm trong đó.
>
>
>
> Nhờ vậy ta có thể hiểu ngay 25% quantile của unif(0,1) chính là 0.25
>
>
>
> Quay lại đây, hiểu như vậy rồi thì sẽ hiểu thế này. CDF F như đã biết chỉ có
> thể increasing hoặc strictly increasing. Vì hình ảnh của CDF là ta vẽ một
> đường vertical và xét diện tích của distribution ở phần bên trái đường đó.
> Thì khi dời trục từ -inf đến inf thì diện tích chỉ có thêm chứ ko có bớt.
>
>
>
> Còn theo toán học thì FTC cho ta d/dx F(x) = f(x) mà f(x) tức pdf thì theo
> axiom là luôn không âm, nên với việc d/dx F(x) luôn ≥ 0 ∀ x, thì Mean Value
> Theorem (đã học ở MIT 1801) nói rằng F(x) sẽ non-decreasing
>
>
>
> Thế thì, có hai trường hợp, nếu nó strictly increasing, thì dễ thấy đưa vào
> hai range khác nhau (tức hai con số khác nhau) thì F sẽ spit out hai con số
> xác suất khác nhau. Hình dung hàm mà nó luôn tăng thì không thể có hai
> điểm khác nhau mà có cùng giá trị F được.
>
>
>
> Và khi đó, cũng đồng nghĩa là khi đưa vào F⁻¹ một con số xác suất khác
> nhau thì hai cái range mà nó trả ra cũng phải khác nhau. Vì nếu không, thì
> có nghĩa là tồn tại cùng range mà lại có hai xác suất khác nhau ⇨ vi phạm
> tính liên tục
>
>
>
> Ngược lại, nếu F chỉ increasing nhưng có flat (điều này xảy ra dễ thấy nhất
> là với discrete distribution, khi ta nhớ rằng ở giữa các possible value thì cdf
> đi ngang, và cdf có bước nhảy tại các discrete value). Lúc này nếu input vào
> 2 con số ở đoạn F đi ngang thì F trả ra cùng một con số xác suất. Đồng
> nghĩa có thể xảy ra trường hợp input vào F⁻¹ một con số xác suất, và F⁻¹
> KHÔNG BIẾT PHẢI TRẢ RA CÁI RANGE NÀO, vì có nhiều mốc / range có
> cùng xác suất.
>
>
>
> Do đó, ở đây gs nói, trong trường hợp này, ta có thể định nghĩa của F⁻¹
> khác đi chút xíu, và đại khái nó là vầy, đưa vào một con số xác suất, thì trả
> ra cái range nhỏ nhất mà tương ứng với xác suất đó
>
>
>
> Và kí hiệu toán học dùng là infimum:
>
>
>
> Theo định nghĩa này thì trong hình b F⁻¹(y) là x1 (là cái nhỏ nhất mà F(x) ≥
> y, vốn dĩ tất cả các x từ x1 tới x2 đều thỏa)  hay range sẽ là -inf, x1 thay vì
> mọi range -inf x với x từ x1 đến x2 đều có F là y.

**🔗 See also:** [Inverse CDF method — theorem 2.1.10 and probability integral transform](./56_generating_random_sample.md#node-ezy1q8o)

<br>

<a id="node-gk21cay"></a>

###### Theorem 2.1.10 — proof of transformation to Uniform(0,1)
<sub>Định lý 2.1.10 — chứng minh phép biến đổi sang Uniform(0,1)</sub>

<p align="center"><kbd><img src="assets/llgcdlkoo9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iix2sb71ozl.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ chứng minh F⁻¹ là gì rồi thì ta sẽ chứng minh Y = FX(X) sẽ ~ Unif(0,1)
>
>
>
> FY(y) = P(Y ≤ y) = P(FX(X) ≤ y) = P({x ∈ ΩX: FX(x) ≤ y})
>
>
>
> Mà với định nghĩa của FX⁻¹, và với  
>
>
>
> F là hàm increasing thì FX⁻¹ cũng là
> increasing function.
>
>
>
> FX(x) ≤ y ⇔ FX⁻¹(FX(x)) ≤ FX⁻¹(y) 
>
>
>
> Tuy nhiên để FX⁻¹(FX(x)) = x, ta cần định nghĩa FX⁻¹(t) = inf {x: FX(x) = t}: 
> Trong hai hình minh họa có thể thấy nếu F strictly increasing thì nếu đi ngược
> lại từ F(x), bằng cách áp dụng hàm F⁻¹, theo mũi tên đỏ thì ta có được x.
> Nhưng nếu F không strictly increasing, như hình b, thì từ F(x) đi ngược lại
> ta không biết ra x nào. Đồng nghĩa FX⁻¹(F(x)) CHƯA CHẮC BẰNG x. 
> Hình dung vầy, x1 = 3 ⇨ F(x) = 9 nhưng F⁻¹(F(x)) thì chưa chắc bằng 3, mà
> F(-3) nó cũng bằng 9.
>
>
>
> ⇔ x ≤ FX⁻¹(y)
>
>
>
> ⇨ ... = P({x ∈ ΩX: x ≤ FX⁻¹(y)}) và đây chính là P(X ≤ FX⁻¹(y)) 
>
>
>
> mà P(X ≤ FX⁻¹(y)) thì chính là cdf của X evaluate tại FX⁻¹(y)): FX(FX⁻¹(y))
>
>
>
> và nó bằng y.
>
>
>
> Vậy FY(y) = P(Y ≤ y) = y. 
>
>
>
> Tiếp tục, khi y = 1, FY(y) = P(Y ≤ 1) = P({x ∈ ΩX: FX(x) ≤ 1})
>
>
>
> = P({x ∈ ΩX: FX⁻¹(FX(x)) ≤ FX⁻¹(1)})
>
>
>
> Và tới đây nhờ định nghĩa của F⁻¹ mà ta có vế trái có thể thành x, như đã
> nói và đồng thời vế phải: FX⁻¹(1), theo định nghĩa đã hiểu về hàm F⁻¹,
> thì nó sẽ spit out một con số a để làm nên một range (-inf, a) mà xác suất
> x nằm trong đó là 100%. Hay nói cách khác, số a là số mà x luôn bé hơn
> a.  
>
>
>
> Thế thì, con số này chính là +inf vì chỉ có range (-inf, inf) thì xác suất X nằm 
> trong đó là 1.
>
>
>
> Từ đó {x ∈ ΩX: FX⁻¹(FX(x)) ≤ FX⁻¹(1)}
>
> = {x ∈ ΩX: x ≤ inf} = {x ∈ ΩX} ⇨ FY(1) = P({x ∈ ΩX}) = 1
>
>
>
> Còn với y = 0: FY(0) = P({x ∈ ΩX: FX⁻¹(FX(x)) ≤ FX⁻¹(0)})
>
>
>
> FX⁻¹(0) theo định nghĩa sẽ là con số α sao cho P(X ∈ (-inf, α)) = 0
> và nó sẽ bằng -inf 
>
>
>
> CHỖ NÀY CHƯA HIỂU LẮM
>
>
>
> Điều này đã chứng minh Y ~Unif(0,1)
>
> Ý cuối là nói về ứng dụng của cái này, cũng đã biết từ stat110: đó là, phần
> 2 của universality: Khi U ~ Unif(0,1) thì FX(U) ~ F. Từ đó để sampling sample
> từ một distribution lạ quy định bởi cdf F thì ta chỉ cần sampling từ Unif(0,1)
> và bỏ vào F để có giá trị của X
>
>
>
> Mình có thể tự chứng minh
>
>
>
> Chứng minh X = F⁻¹(U) ~ F:
>
>
>
> Xét cdf của X: P(X ≤ x) = P(F⁻¹(U) ≤ x)
>
>
>
> = P(F(F⁻¹(U)) ≤ F(x)) | dùng tính increasing của F
>
>
>
> = P(U ≤ F(x)) = FU(F(x)) 
>
>
>
> = F(x) | dùng fact: cdf của Unif(0,1) FU(α) = α
>
>
>
> ⇨  vậy P(X ≤ x) = F(x) suy ra cdf của X chính là F

<br>


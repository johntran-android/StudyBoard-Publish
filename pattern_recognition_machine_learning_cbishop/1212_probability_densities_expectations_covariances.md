# 1.2.1&2 Probability densities & Expectations Covariances

📊 **Progress:** `14` Notes | `18` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**14 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Section 1.2.1 — Probability density functions** · Mục 1.2.1 — Hàm mật độ xác suất |
| 1 | [Probability densities — definition and relation to CDF](#node-ainsl7e)<br><sub>Mật độ xác suất — định nghĩa và liên hệ với CDF</sub> |
| 2 | [Probability densities — fundamental properties](#node-ixxtyu8)<br><sub>Mật độ xác suất — các tính chất cơ bản</sub> |
| | **Section 1.2.1 — Transformation of densities** · Mục 1.2.1 — Biến đổi hàm mật độ xác suất |
| 3 | [Transformation of densities — change of variables formula](#node-rprfk66)<br><sub>Biến đổi hàm mật độ — công thức đổi biến</sub> |
| 4 | [Transformation of densities — mode dependence on choice of variable](#node-t04pitw)<br><sub>Biến đổi hàm mật độ — cực đại phụ thuộc vào cách chọn biến</sub> |
| | **Section 1.2.1 — Cumulative distribution and joint densities** · Mục 1.2.1 — Hàm phân phối tích lũy và mật độ đồng thời |
| 5 | [Joint densities — cumulative distribution function](#node-vgduzcj)<br><sub>Mật độ đồng thời — hàm phân phối tích lũy</sub> |
| 6 | [Joint densities — multivariate continuous random variables](#node-lzkvzf2)<br><sub>Mật độ đồng thời — biến ngẫu nhiên liên tục nhiều chiều</sub> |
| 7 | [Joint densities — sum and product rules](#node-1z352km)<br><sub>Mật độ đồng thời — quy tắc tổng và tích</sub> |
| | **Section 1.2.2 — Expectations and approximations** · Mục 1.2.2 — Kỳ vọng và xấp xỉ kỳ vọng |
| 8 | [Expectations — definition and LOTUS](#node-nto2go4)<br><sub>Kỳ vọng — định nghĩa và luật thống kê vô thức (LOTUS)</sub> |
| 9 | [Expectations — finite sample approximation and LLN](#node-z150bh8)<br><sub>Kỳ vọng — xấp xỉ mẫu hữu hạn và luật số lớn</sub> |
| | **Section 1.2.2 — Multivariable and conditional expectations** · Mục 1.2.2 — Kỳ vọng nhiều biến và có điều kiện |
| 10 | [Conditional expectations — expectation with respect to one variable](#node-tkufstj)<br><sub>Kỳ vọng có điều kiện — kỳ vọng theo một biến</sub> |
| 11 | [Conditional expectations — conditional expectation and Bayes estimation](#node-hcodu2l)<br><sub>Kỳ vọng có điều kiện — kỳ vọng có điều kiện và ước lượng Bayes</sub> |
| | **Section 1.2.2 — Variance and covariance** · Mục 1.2.2 — Phương sai và hiệp phương sai |
| 12 | [Variance and covariance — definition and expansion of variance](#node-n9nlkxk)<br><sub>Phương sai và hiệp phương sai — định nghĩa và khai triển phương sai</sub> |
| 13 | [Variance and covariance — covariance and independence](#node-umwxc6g)<br><sub>Phương sai và hiệp phương sai — hiệp phương sai và tính độc lập</sub> |
| 14 | [Variance and covariance — covariance matrix for random vectors](#node-jrsj465)<br><sub>Phương sai và hiệp phương sai — ma trận hiệp phương sai cho vector ngẫu nhiên</sub> |

---

<a id="node-i5fw9bl"></a>

<br>

<a id="node-ainsl7e"></a>

## Probability densities — definition and relation to CDF
<sub>Mật độ xác suất — định nghĩa và liên hệ với CDF</sub>

<p align="center"><kbd><img src="assets/xlxpe0csqbi.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói về pdf. (ông cũng nhấn mạnh ta sẽ thảo luận những cái này theo
> một cách tương đối không chính thức)
>
>
>
> Cách mà gs Bishop nói về pdf mình thấy giống cách nói của gs Blizstein
> trong Stat110:
>
>
>
> Nhớ lại vài ý trong cách dẫn dắt của Stat110 và Casella về cái này.
>
>
>
> Đại khái là, với biến liên tục, thì xác suất nó mang một giá trị cụ thể nào đó
> là bằng 0. (trong Casella mình đã chứng minh điều này)
>
>
>
> Nên ta sẽ không nói để pmf. Thay vào đó người ta define ra cái gọi là pdf.
> Và mình nhớ, trong Casella, pdf của biến liên tục X được định nghĩa như
> sau:
>
>
>
> là hàm f(x) sao cho: F(x) = ∫-inf:x f(t)dt
>
>
>
> Với định nghĩa này, dùng FTC2 ta sẽ có kết luận cdf F(x) là nguyên hàm
> của pdf f(x): Đó là nó nói rằng, nếu hàm G(x) được định nghĩa là ∫-inf:x f(t)dt
> thì G là nguyên hàm của f: d/dx G(x) = f(x).
>
>
>
> Do đó ở đây vì f được định nghĩa như vậy nên F là nguyên hàm của f. Mà
> khi đó theo FTC1, thì ta sẽ có: ∫a:b f(x)dx = F(b) - F(a) = P(X ≤ b) - P(X ≤ a)
> = P(a < X < b) = P(X ∈ (a,b))
>
>
>
> again, ở đây gs Bishop ko tuân theo convention của toán nên ghi x (viết
> thường là rv. p viết thường nốt, hic)

**🔗 See also:** [Joint densities — cumulative distribution function](#node-vgduzcj)

<br>

<a id="node-ixxtyu8"></a>

### Probability densities — fundamental properties
<sub>Mật độ xác suất — các tính chất cơ bản</sub>

<p align="center"><kbd><img src="assets/tmvvojgm1u.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, gs nói qua hai tính chất mà pdf phải tuân thủ: p(x) ≥ 0 và ∫-inf:inf p(x)dx = 1
>
>
>
> Mình còn nhớ trong sách Casella, đây là định lí 1.6.5 sách Casella

<br>

<a id="node-rprfk66"></a>

#### Transformation of densities — change of variables formula
<sub>Biến đổi hàm mật độ — công thức đổi biến</sub>

<p align="center"><kbd><img src="assets/6tq7o8ybimd.png" width="80%"></kbd></p>

> [!NOTE]
> Ở đây nói gs Bishop nói về Transformation Theorem
>
>
>
> Nhớ lại trong Stat110, Casella, nếu ta có X ~ fX(x) và Y = g(X) và
> mapping giữa x ∈ range X tới y ∈ range Y là 1-1. Tức là nếu y = g(x) thì
> tồn tại duy nhất x trong range X = g⁻¹(y) trong range X (vẫn cho phép có
> thể có x' khác cũng map với y nhưng x' phải không thuộc range X)
>
>
>
> Khi đó fY(y) = fX(x) |dx/dy| = fX(g⁻¹(y) |d/dy x| = fX(g⁻¹(y)) |d/dy g⁻¹(y)|
>
>
>
> Ở đây gs Bishop đặt hơi ngược lại, rằng x = g(y), nên kết quả ông cho 
> ra như vậy.

<br>

<a id="node-t04pitw"></a>

##### Transformation of densities — mode dependence on choice of variable
<sub>Biến đổi hàm mật độ — cực đại phụ thuộc vào cách chọn biến</sub>

<p align="center"><kbd><img src="assets/0bebb1bnqt4t.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói, một hệ quả của tính chất này là maximum của pdf có phụ thuộc
> cách chọn biến.
>
>
>
> Ý tác giả là, giá trị x* khiến maximize pdf fX(x) thì y = g(x*) CHƯA CHẮC
> ĐÃ là maximizer của fY(y).
>
>
>
> Thử chứng minh xem:
>
>
>
> Nếu x* là maximizer của f(x): thì theo calculus: f'X(x*) = 0 và f''X(x*) < 0
>
>
>
> Ta có fY(y) = fX(x) |d/dy g⁻¹(y)|
>
>
>
> Đặt g⁻¹ là h cho gọn: fY(y) =  fX(x) |h'(y)| = fX(h(y)) |h'(y)|
>
>
>
> Vậy cần chứng minh là fY'(g(x*)) khác 0.
>
>
>
> fY'(y) = d/dy fY(y) = d/dy fX(h(y)) |h'(y)|
>
>
>
> = [d/dy fX(h(y))] |h'(y)| + fX(h(y)) d/dy |h'(y)| (product rule)
>
>
>
> = [d/dh(y) fX(h(y)) . d/dy h(y)] |h'(y)| + fX(h(y)) d/dy |h'(y)|  (chain rule)
>
>
>
> = [fX'(h(y)) . d/dy h(y)] |h'(y)| + fX(h(y)) d/dy |h'(y)|
>
>
>
> = fX'(h(y)) . h'(y) |h'(y)| + fX(h(y)) d/dy |h'(y)|
>
>
>
> Thay g(x*) vào:
>
>
>
> fY'(g(x*)) = fX'(h(g(x*))) . h'(g(x*)) |h'(g(x*))| + fX(h(g(x*))) d/dy |h'(g(x*))|
>
>
>
> = fX'(x*)) . h'(g(x*)) |h'(g(x*))| + fX(x*)) d/dy |h'(g(x*))|
>
>
>
> = 0 + fX(x*) d/dy |h'(g(x*))| (Do f'X(x*) = 0)
>
>
>
> = fX(x*) d/dy |h'(g(x*))|
>
>
>
> Và fX(x*) thì là maximum value của fX(x),
>
>
>
> Còn d/dy |h'(g(x*))| là d/dy [d/dy g⁻¹(y)] | y = g(x*).
>
>
>
> tức là đạo hàm cấp hai của g⁻¹, evaluate tại y = g(x*)
>
>
>
> Nếu g là hàm phi tuyến thì g⁻¹ cũng vậy, nên đạo hàm cấp 1 của nó của
> nó ko phải hằng số (ví dụ hàm đa thức bậc 2 thì đạo hàm là bậc một),  và
> khi đó đạo hàm cấp 2 chắc chắn là khác 0
>
>
>
> (ví dụ nếu g⁻¹(x) = x², thì d/dx g⁻¹(x) = 2x, d/dx [d/dx g⁻¹(x)] = 2
>
>
>
> d/dx [d/dx g⁻¹(x)] chỉ bằng 0 khi d/dx g⁻¹(x) = constant, và khi đó g⁻¹(x)
> phải là hàm bậc 1, cũng là g phải là phép biến đổi tuýen tính)
>
>
>
> Như vậy chưa chắc fX(x*) d/dy |h'(g(x*))| đã bằng 0 ⇨ g(x*) chưa chắc đã
> là critical point ⇨ chưa chắc đã là maximizer của fY

<br>

<a id="node-vgduzcj"></a>

###### Joint densities — cumulative distribution function
<sub>Mật độ đồng thời — hàm phân phối tích lũy</sub>

<p align="center"><kbd><img src="assets/g6ijk00qxt5.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lướt qua cdf, như đã biết trong stat110, Casella, cdf của X được kí hiệu FX(x)
> và là hàm định nghĩa bởi FX(x) = P(X ≤ x). Và vì định nghĩa của pdf nên dùng
> FTC ta có F là nguyên hàm của f như lúc nãy đã nói

**🔗 See also:** [Probability densities — definition and relation to CDF](#node-ainsl7e)

<br>

<a id="node-lzkvzf2"></a>

###### Joint densities — multivariate continuous random variables
<sub>Mật độ đồng thời — biến ngẫu nhiên liên tục nhiều chiều</sub>

<p align="center"><kbd><img src="assets/nwm3zge5bs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/awm71a060x.png" width="80%"></kbd></p>

> [!NOTE]
> Gs tiếp tục lướt qua joint pdf của nhiều random variables X1,...Xn làm thành
> vector 𝐗 = [X1,...Xn] (ở đây là x = [x1,...xn], again, phải hiểu là đang nói
> đến random variable vì mr Bishop đã thoát li khỏi convention kí hiệu của
> toán như trong Casella, Stat110, vốn viết hoa để chỉ rv, viết thường để 
> chỉ possible value của rv)
>
>
>
> Hai tính chất này tương tự của pdf cho single variable, đã chứng minh trong
> sách Casella rồi.
>
>
>
> Ông cũng lướt nhẹ qua pmf
>
>
>
> Mình nghĩ (nếu ko có nền tảng xác suất thông kê từ Stat110, Casella, đọc 
> phần này về cơ bản là chả hiểu gì, vì thực tế thì mr Bishop chỉ lướt qua 
> vài khái niệm)

<br>

<a id="node-1z352km"></a>

###### Joint densities — sum and product rules
<sub>Mật độ đồng thời — quy tắc tổng và tích</sub>

<p align="center"><kbd><img src="assets/npehfafhlwb.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, cuối cùng, gặp lại cái vụ marginalizing joint pdf để có marginal pdf
> cũng như là conditional pdf. Ko có gì mới, đã biết ở Casella, Stat110 rồi

<br>

<a id="node-nto2go4"></a>

###### Expectations — definition and LOTUS
<sub>Kỳ vọng — định nghĩa và luật thống kê vô thức (LOTUS)</sub>

<p align="center"><kbd><img src="assets/xc8h96ijrff.png" width="80%"></kbd></p>

> [!NOTE]
> Gs Bishop nói đại ý là một tronng nhưng phép tính quan trọng nhất liên quan
> đến xác suất chính là tính weighted average của một function.
>
>
>
> Với hàm f(x) có xác suất p(x), thì weighted average value của f(x) dưới phân
> phối p(x) được gọi là kì vọng của f(x), kí hiệu E[f]. Tính bởi E[f] = Σx p(x)d(x)
>
>
>
> Nhờ được soi sáng bởi stat110, Casella, mình nhận ra đây chính là LOTUS.
> Nhớ lại kiến thức trong stat110, gs Joe đầu tiên khi nói về kì vọng, ông nói nó
> chỉ là tính trung bình, ví dụ ta có random variable X, giả sử là một discrete rv,
> có các possible value x1,x2,.... Thì E[X], chỉ là weighted average của X: Σi
> αixi với αi là xác suất X mang giá trị possible xi: P(X = xi), cũng là pmf của X
> tại xi.
>
>
>
> E[X] = Σxi xiP(X=xi)
>
>
>
> Với biến liên tục, thì ta có công thức E[X] = ∫-inf:inf xfX(x)dx với fX(x) là pdf
> của X
>
>
>
> Rồi, ông mới nói qua việc, giả sử ta có random variable khác, Y, tạo thành
> bằng cách áp hàm g(.) vào X. Y = g(X), thì khi muốn tính E[Y], tức E[g(X)],
> theo lẽ  thường, ta sẽ phải đi tìm distribution của Y, tức P(Y = y) với discrete
> case, hay fY(y), pdf của Y với continuous case.
>
>
>
> Nhưng nhờ có LOTUS (Law Of Unconscious Statistician) ta có thể chỉ việc áp
> cái hàm g vào trong x của công thức EX, còn lại, cứ dùng pmf/pdf của X:
>
>
>
> EY = E[g(X)] = Σxi g(xi)P(X=xi) (discrete)
>
>
>
> EY = E[g(X)] = ∫-inf:inf g(x)fX(x)dx (continuous)
>
>
>
> Và thể hiện với notation của gs Bishop thì nó chính công thức trong sách
>
>
>
> E[f(x)] = Σx f(x)p(x) hay ∫f(x)pxdx
>
>
>
> Again, phải nhớ trong sách này gs Bishop đã kí hiệu khác.
>
>
>
> x, viết thường, thật ra là random variable, tương ứng với X ở trên
>
>
>
> p(x) chính là pmf (tương ứng với P(X=x) của X) hoặc pdf fX(x) của X ở trên.
>
>
>
> và f() ở đây tương ứng với hàm g() ở trên. Nên phải hiểu thứ tự nếu ghi
> tương  ứng (cho dễ thấy) phải là E[f] = ∫f(x)p(x)dx
>
>
>
> Một điểm nữa, gs Joe trong Stat110 cũng đã nhắc đi nhắc lại, khi áp một
> function lên một rv thì ta được một rv. Nên ở đây nói tính kì vọng của function
> f(x) thì mình tự hiểu nó là tính kì vọng của random variable có được khi áp
> function f lên random variable x

<br>

<a id="node-z150bh8"></a>

###### Expectations — finite sample approximation and LLN
<sub>Kỳ vọng — xấp xỉ mẫu hữu hạn và luật số lớn</sub>

<p align="center"><kbd><img src="assets/fkzbmtkzhbu.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ciarjs42ewv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vk68623my1d.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/a7emvgrq9dg.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs nói nếu ta có N điểm lấy (sampling, giá trị quan sát được x1,...xN) từ
> distribution,  thì kì vọng E[f] có thể **tính xấp xỉ** bởi:
>
>
>
> E[f] ≈ (1/N) Σn=1:N f(xn)
>
>
>
> Và khi N → inf thì xấp xỉ này trở nên đúng với E[f].
>
>
>
> Thử nghĩ xem vì sao có vụ này:
>
>
>
> Thì cái này chính là dựa trên thứ đã học trong Casella: LLN: Law of Large
> Number theorem, đại khái nói là, nếu ta có random sample X1,...Xn có
> population distribution với mean μ, (dĩ nhiên tức là E[Xi] = μ), thì với vài điều kiện
> cần thiết, sample mean Xbar sẽ converge in probability về μ (Weak LLN) hay
> converges almost surely về μ (Strong LLN)
>
>
>
> lim n→inf P(|Xbar_n - μ| < ε) = 1 ∀ ε > 0 (Weak LLN)
>
>
>
> P(lim n → inf |Xbar_n - μ| < ε) = 1 ∀ ε > 0 (Strong LLN)
>
>
>
> Xbar → μ. tức là, ta đã học Theorem nói rằng:
>
>
>
> Và ý nghĩa là, khi **số lượng sample càng lớn** đến vô hạn thì **Xbar sẽ converge
> về true population mean** của distribution.
>
>
>
> Thì khi n → inf,  Xbar →  θ
>
>
>
> -----
>
>
>
> Quay lại đây, mình có thể hiểu bối cảnh là
>
>
>
> Ta có random sample X1,...XN (và dù gs Bishop ko nói, nhưng mình đoán là ngầm
> hiểu chúng iid), áp hàm f vào ta có các rvs f(X1),...f(XN)
>
>
>
> Cũng làm thành một random sample F1,...Fn, cũng iid: đều mutually independent, và 
> identity distribution: đều ~ theo phân phối của f(Xi), có mean E[Fi] = E[f(Xi)]
>
>
>
> Áp dụng LLN, ta có thể nói
>
>
>
> Khi N → inf, Fbar converge về E[f(X)] , nên Fbar ≈ E[f(X)]
>
>
>
> Viết theo notation gs Bishop: (1/N) Σi=1:N f(xi) ≈ E[f]

<br>

<a id="node-tkufstj"></a>

###### Conditional expectations — expectation with respect to one variable
<sub>Kỳ vọng có điều kiện — kỳ vọng theo một biến</sub>

<p align="center"><kbd><img src="assets/vnysqsirboq.png" width="80%"></kbd></p>

> [!NOTE]
> Khúc này gs nói sơ về tính kì vọng của function f(x,y) wrt distribution của x
>
>
>
> E_x[f(x, y)]
>
>
>
> Để cho tiện mình dùng z thay y.
>
>
>
> Thì thật ra cái này ko có gì lạ. Giả sử ta có random variables X và Z, áp cái hàm
> f(x, z) vào X, Z ta có một random variable mới f(X, Z).
>
>
>
> Thế thì, nếu xét trên mỗi giá trị possible value z của Z, thì f(X, z) sẽ cũng là một
> random variable, phụ thuộc X.
>
>
>
> Khi đó, muốn tính kì vọng của f(X, z) thì câu chuyện giống như ta có rv X. và muốn
> tính kì vọng của Y = g(X), LOTUS cho phép ta tính:
>
>
>
> EY = E[g(X)] = ∫g(x)fX(x)dx với fX(x) là pdf của X vậy.
>
>
>
> Thì ở đâu E[f(X,z)] = ∫f(x,z)fX(x)dx
>
>
>
> và khi đã tích phân trên toàn range của X rồi thì kết quả không còn phụ thuộc x
> nữa, chỉ còn phụ thuộc z, nên nó là hàm theo z.
>
>
>
> Và thật ra cái này mình đã gặp hoài trong chap 7 - Point estimator của  Casella:
> MSE của một point estimator của θ, δ(𝐗), được định nghĩa là
>
>
>
> MSE(δ, θ) = E_θ[L(δ(𝐗), θ)] với L(δ, θ) là squared error loss
>
>
>
> L(δ(𝐗), θ) = [δ(𝐗) - θ]²
>
>
>
> ⇨ MSE(δ, θ) = E_θ[[δ(𝐗) - θ]²]
>
>
>
> Và ta phân tích cái này như sau:
>
>
>
> [δ(𝐗) - θ]², dĩ nhiên là một hàm apply lên sample 𝐗 (và θ), nên nó là  một
> random variable.
>
>
>
> Lấy kì vọng của random variable này, thì theo lotus, ta sẽ tính bởi
>
>
>
> ∫..∫[δ(𝐱) - θ]² f(𝐱|θ)d𝐱  với f(𝐱|θ) là distribution của sample
>
>
>
> Nên kết quả sẽ là hàm phụ thuộc θ.
>
>
>
> Ở đây mình hiểu kí hiệu E_θ[[δ(𝐗) - θ]²], ý là, nó sẽ là hàm phụ thuộc θ
>
>
>
> Còn trong E_x[f(x,y)] thì mang ý nghĩa là, tính kì vọng wrt distribution của x. Nói
> chung là ý nghĩa nó khác, cần phải tự hiểu.
>
>
>
> Có thể cần nói thêm, khi theo trường phái cổ điển (Frequentist), θ là fixed, nhưng
> unknown thì ta có thể cho là ví dụ trên ko xác đáng lắm, vì mình đang ví dụ hàm
> f(X,Z) với cả X, Z đều là rv.
>
>
>
> Nhưng sự thật thì ta nhớ nếu theo Bayesian, θ làm rv.
>
>
>
> Nên lúc này tính MSE(δ(𝐗), θ)) với δ là Bayes estimator thì quả thật cả δ(X) và θ
> đều là rv thì khi đó MSE(δ(𝐗), θ)) là ví dụ điển hình của cái mà gs Bishop đang
> nói tới.
>
>
>
> Và MSE có ý nghĩa là: Nếu với L(δ(𝐗), θ) ta có loss của estimator trong dựa trên
> observed value 𝐗 = 𝐱. Thì bằng cách tính trung bình loss trên mọi possible value
> của 𝐗, ta sẽ không còn phụ thuộc 𝐗 nữa.

<br>

<a id="node-hcodu2l"></a>

###### Conditional expectations — conditional expectation and Bayes estimation
<sub>Kỳ vọng có điều kiện — kỳ vọng có điều kiện và ước lượng Bayes</sub>

<p align="center"><kbd><img src="assets/xw96xwotrd.png" width="80%"></kbd></p>

> [!NOTE]
> Qua cái này.
>
>
>
> E_x[f|y] tức là kì vọng của f(x) wrt distribution của x.
>
>
>
> Liên hệ với Casella, thì mình đã gặp nó ở cái này đây: Bayes estimator.
>
>
>
> Còn nhớ, trong chap 7 Casella, cái estiamator thứ 3 được học chính là
> Bayes estimator. δB(𝐗)
>
>
>
> Với lập luận như sau, với Bayesian approach, ta coi θ như quantity of
> randomness (tức là cũng là random variable luôn) và nó có distribution
> khi chưa biết gì hết (chưa quan sát được dữ liệu gì), chỉ dựa vào niềm
> tin ban đầu của experimemter Ta gọi là prior distribution, π(θ).
>
>
>
> Nhưng khi thấy 𝐗 = 𝐱, dùng Bayes theorem, ta có thể xây dựng
> distribution của θ dựa trên biết 𝐗 = 𝐱, π(θ|𝐱) = f(𝐱|θ) π(θ) /
> f(𝐱), gọi là posterior distribution.
>
>
>
> Và với distribution này, ta có thể dùng mean hoặc median để đóng vai trò
> là point estimator cho θ.
>
>
>
> Ví dụ khi tính dùng loss là squared error loss, Bayes estimator sẽ là
> E[θ|𝐱] với θ ~ π(θ|𝐱)
>
>
>
> Khi đó, E[θ|𝐱] = ∫θ π(θ|𝐱) dθ thì nếu coi θ = f(θ) (identity function)
>
>
>
> thì nó chính là E[f|𝐱] = ∫f(θ) π(θ|𝐱) dθ = ∫π(θ|𝐱) f(θ) dθ
>
>
>
> chính là có dạng của E[f|y] = ∫p(x|y)f(x) đó.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, liên hệ chính xác và sâu sắc khái niệm kỳ vọng có điều kiện với Bayes estimator (posterior mean) trong thống kê suy diễn.
>
> **🟡 Minor issues**
>
> **1.** *"E_x[f|y] tức là kì vọng của f(x) wrt distribution của x."*
>
> Cần nêu rõ là kỳ vọng theo phân phối có điều kiện p(x|y) thay vì chỉ nói 'distribution của x', nhằm tránh nhầm lẫn với phân phối biên p(x).
>
> **2.** *"E[f|y] = ∫p(x|y)f(x) đó"*
>
> Biểu thức tích phân ở trường hợp biến liên tục bị thiếu vi phân tích phân dx (∫p(x|y)f(x)dx).
>
>
> **✓ Strengths**
> - Liên hệ thực tế và rất chính xác định nghĩa kỳ vọng có điều kiện với ước lượng Bayes dưới hàm tổn thất bình phương (squared error loss).
> - Trình bày chuẩn xác mối quan hệ giữa tiên nghiệm (prior), hàm hợp lý (likelihood) và hậu nghiệm (posterior).
>
> **💡 Deeper notes**
> - Kỳ vọng có điều kiện E[f(X)|Y=y] là một hàm của giá trị y đã biết (deterministic value), nhưng nếu xét E[f(X)|Y] thì bản thân nó là một biến ngẫu nhiên phụ thuộc vào biến ngẫu nhiên Y.

<br>

<a id="node-n9nlkxk"></a>

###### Variance and covariance — definition and expansion of variance
<sub>Phương sai và hiệp phương sai — định nghĩa và khai triển phương sai</sub>

<p align="center"><kbd><img src="assets/wkzdbu1adsc.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lướt qua variance, ko có gì mới. Nhớ lại lời giảng của gs Joe Blizstein trong
> Stat110, câu chuyện là ban đầu ta muốn một đại lượng để đo tính phân tán
> (dispersion) của phân phối. Thì đầu tiên, ta có thể nghĩ đến việc tính sai khác
> của nó mean giá trị trung bình: X - EX. Và lấy trung bình của cái này, tức
> E[X - EX]. Tuy nhiên làm vậy, theo linearity, ta sẽ ra 0: E[X - EX] = EX - E[EX]
> = EX - EX = 0. Lí do là vì các gía trị đối xứng qua mean sẽ triệt nhau.
>
>
>
> Do đó, ta có thể lấy trị tuyệt đối nhưng có cách hay hơn là bình phương lên.
> Và đó chính là Variance: VarX = E[(X - EX)²].
>
>
>
> Khai triển ra ta sẽ có công thức thứ hai:
>
>
>
> VarX = E[(X - EX)²] = E[X² -2XEX + (EX)²] 
>
>
>
> = EX² -E[2XEX] + E[(EX)²]
>
>
>
> = EX² -2EXE[X] + (EX)² | EX là constant, dùng linearity E[cX] = cEX
>
>
>
> = EX² -2(EX)² + (EX)²
>
>
>
> = EX² - (EX)²
>
>
>
> Thì ở đây gs Bishop nói về Var[f(x)] thì cũng coi như ta đang tính variance
> của random variable F, F = f(X) thôi. Nói chung ko có gì

<br>

<a id="node-umwxc6g"></a>

###### Variance and covariance — covariance and independence
<sub>Phương sai và hiệp phương sai — hiệp phương sai và tính độc lập</sub>

<p align="center"><kbd><img src="assets/wiqfx5jzlsl.png" width="80%"></kbd></p>

> [!NOTE]
> Lướt qua khái niệm covariance, như còn nhớ, Cov(X,Y) = E[(X - EX)(Y - EY)]
>
>
>
> khai triển ra
>
>
>
> = E[XY - (EX)Y - XEY + EXEY]
>
>
>
> = E[XY] - E[(EX)Y] - E[XEY] + E[EXEY]
>
>
>
> = E[XY] - EXEY - EYE[X] + EXEY
>
>
>
> = E[XY] - EXEY
>
>
>
> Chính là công thức 1.41
>
>
>
> Khi X, Y độc lập thì E[XY] = EXEY, nên Cov(X,Y) = EXEY - EXEY = 0.
>
>
>
> (Chính là ý "covariance vanishes" theo gs Bishop)
>
>
>
> Thử chứng minh lại điều này:
>
>
>
> E[XY], là E[Z] với Z = g(X,Y) = XY
>
>
>
> Theo 2D LOTUS, E[Z] = ∫g(x,y)f(x,y)dxdy (f(x,y) là joint pdf của X,Y)
>
>
>
> Vì X, Y độc lập, nên joint pdf = tích marginal pdf: f(x,y) = fX(x) fY(y) (fX(x) và
> fY(y) là marginal pdf của X, Y)
>
>
>
> ⇨ E[Z] = ∫∫g(x,y)fX(x)fY(y)dxdy
>
>
>
> ∫∫xyfX(x)fY(y)dxdy
>
>
>
> Tính tích phân theo x trước, coi y, f(y) như constant, đưa ra ngoài tích phân
>
>
>
> = ∫yfY(y)[∫xfX(x)dx]dy
>
>
>
> Xét tích phân theo y, thì nguyên cái cục [∫xfX(x)dx] như constant, đưa ra ngoài
> tích phân
>
>
>
> = [∫xfX(x)dx] ∫yfY(y)dy
>
>
>
> = ∫xfX(x)dx ∫yfY(y)dy
>
>
>
> Và đây chính là EX*EY
>
>
>
> -----
>
>
>
> Nói một chút về kí hiệu của gs Bishop khi ghi là E_x,y[...] thì ý giáo sư là  tính
> kì vọng này theo joint pdf/pmf của X, Y (Nhưng thật ra theo kiến thức Stat110,
> mình đương nhiên phải hiểu là ta sẽ dùng joint distribution)

<br>

<a id="node-jrsj465"></a>

###### Variance and covariance — covariance matrix for random vectors
<sub>Phương sai và hiệp phương sai — ma trận hiệp phương sai cho vector ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/swdd6klfenh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, gs nhắc đến việc khi 𝐗, 𝐘 là random variables vector (chữ thường là biến,
> chữ đậm là vector)(Nếu có ai đọc note này ngoài mình thì sorry các bạn, ở đây, mình cứ dùng
> notation theo chuẩn toán học (như sách Casella, Stat110-Joe Blizstein) (viết hoa với
> biến, viết thường với giá trị của biến, cho đỡ rối, và so nó với công thức trong  sách,
> nơi mr Bishop dùng kí hiệu khác chuẩn như viết x, y thường nhưng vẫn đang ám
> chỉ random variable (trong khi đáng lẽ phải viết hoa)
>
>
>
> Khi đó Cov[𝐗, 𝐘] = E[(𝐗 - E𝐗)(𝐘ᵀ - E[𝐘ᵀ])] (T ý là cách ghi
> transpose của mình)
>
>
>
> Cái này thì quả thật trong Casella lẫn Stat110 thật sự chưa từng nói tới. Nhưng có
> thể nó cũng ko có gì khó, vì cơ bản là trong case này, Covariance giữa 𝐗, 𝐘
> sẽ là phản ánh covariance giữa từng random variable Xi (phần tử của 𝐗) và Yj
> (phần tử của 𝐘) thôi.
>
>
>
> Khi 𝐗 là vector, = [X1,...Xn]ᵀ, thì E𝐗 cũng là vector**:** [EX1, EX2, ... EXn]ᵀ
>
>
>
> → 𝐗 - E𝐗 sẽ là vector [X1 - EX1, X2 - EX2, ...Xn - EXn]
>
>
>
> Tương tự, 𝐘 - E𝐘 là vector [Y1 - EY1, ...Yn - EYn]
>
>
>
> → (𝐗 - E𝐗)(𝐘ᵀ - E(𝐘ᵀ) sẽ là gì?
>
>
>
> chính là [𝐗 - E𝐗)(𝐘 - E𝐘)ᵀ] và theo MIT 1806 đã biết, nhân vector u với
> vᵀ chính chính là outer product (tích ngoài), kết quả sẽ là một rank 1 matrix.
>
>
>
> Mà mỗi phần tử sẽ là (Xi - EXi)(Yj - EYj)
>
>
>
> Xong, lấy kì vọng của cái này, ta sẽ có Covariance giữa Xi, Yj
>
>
>
> Và matrix đó gọi là Covariance Matrix - Ma trận hiệp phương sai.
>
>
>
> -----
>
>
>
> Cũng dễ thấy nếu tính Covariance của 𝐗 với chính nó: Cov(𝐗, 𝐗) thì phần
> tử trên đường chéo, sẽ chính là E[(Xi - EXi)(Ei - EXi)] = E[(Xi - EXi)²] chính là
> Var(Xi)
>
>
>
> Và trong sách này, gs Bishop sẽ ghi là Cov(𝐗) cho gọn, tự hiểu là Cov(𝐗,
> 𝐗)
>
>
>
> -----
>
>
>
> Biến đổi tương tự, E{[𝐗 - E𝐗)(𝐘 - E𝐘)ᵀ]}
>
>
>
> = E{[𝐗 - E𝐗)(𝐘ᵀ - E(𝐘ᵀ)]}
>
>
>
> = E{**XY**ᵀ - (E𝐗)(𝐘ᵀ) - 𝐗E(𝐘ᵀ) + E𝐗E(𝐘ᵀ)} (nhân phân phối vô)
>
>
>
> = E[**XY**ᵀ] - E[(E𝐗)(𝐘ᵀ)] - E[𝐗E(𝐘ᵀ)] + E[E𝐗E(𝐘ᵀ)] (linearity)
>
>
>
> = E[**XY**ᵀ] - (E𝐗) E[(𝐘ᵀ)] - E(𝐘ᵀ) E[𝐗] + E𝐗E(𝐘ᵀ) (linearity)
>
>
>
> = E[**XY**ᵀ] - (E𝐗)E(𝐘ᵀ), chính là công thức 1.42

**🔗 See also:** [Sinusoidal example — covariance across inputs and function samples](./332_predictive_distribution.md#node-yslp52z)

<br>


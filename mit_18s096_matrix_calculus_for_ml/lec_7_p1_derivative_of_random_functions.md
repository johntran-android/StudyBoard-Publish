# Lec 7 P1: Derivative Of Random Functions

📊 **Progress:** `18` Notes | `19` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**19 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Linearization perspective on derivatives** · Góc nhìn tuyến tính hóa về đạo hàm |
| 1 | [Linearization — motivation: perturbation of matrix functions](#node-afb95wr)<br><sub>Tuyến tính hóa — động lực: nhiễu loạn trong hàm ma trận</sub> |
| 2 | [Linearization — definition: dropping higher-order terms for linear map](#node-hura3w9)<br><sub>Tuyến tính hóa — định nghĩa: bỏ số hạng bậc cao để lấy ánh xạ tuyến tính</sub> |
| | **Random functions as parametric distributions** · Hàm ngẫu nhiên như phân phối có tham số |
| 3 | [Random functions — definition: mapping parameter to random variable](#node-eol1jz7)<br><sub>Hàm ngẫu nhiên — định nghĩa: ánh xạ tham số thành biến ngẫu nhiên</sub> |
| 4 | [Random functions — example: bernoulli distribution sampling](#node-qvwhrag)<br><sub>Hàm ngẫu nhiên — ví dụ: lấy mẫu phân phối Bernoulli</sub> |
| 5 | [Random functions — example: exponential distribution and Poisson story](#node-suig61d)<br><sub>Hàm ngẫu nhiên — ví dụ: phân phối mũ và câu chuyện Poisson</sub> |
| | **Motivations for differentiating random functions** · Động lực tính đạo hàm hàm ngẫu nhiên |
| 6 | [Motivations — motivation: gradient-based optimization](#node-p0axq9j)<br><sub>Động lực — động lực: tối ưu hóa dựa trên gradient</sub> |
| 7 | [Motivations — example: backpropagation in deep learning](#node-8e63jem)<br><sub>Động lực — ví dụ: lan truyền ngược trong học sâu</sub> |
| 8 | [Motivations — example: robust estimation under stochastic matrix](#node-uqumg1n)<br><sub>Động lực — ví dụ: ước lượng bền vững với ma trận ngẫu nhiên</sub> |
| 9 | [Motivations — concept: expectation as a deterministic function](#node-dcgiqfu)<br><sub>Động lực — khái niệm: kỳ vọng là hàm tiền định</sub> |
| 10 | [Motivations — method: monte Carlo sampling vs analytical expectation](#node-lv6y283)<br><sub>Động lực — phương pháp: lấy mẫu Monte Carlo thay vì tính giải tích</sub> |
| 11 | [Motivations — example: differentiating variational autoencoder loss](#node-emmr40v)<br><sub>Động lực — ví dụ: tính đạo hàm hàm mất mát của VAE</sub> |
| 12 | [Motivations — example: molecular interactions and Poisson processes](#node-sobismg)<br><sub>Động lực — ví dụ: tương tác phân tử và quá trình Poisson</sub> |
| 13 | [Motivations — goal: differentiating expected output of random programs](#node-smzn1k1)<br><sub>Động lực — mục tiêu: tính đạo hàm kỳ vọng của chương trình ngẫu nhiên</sub> |
| | **Differential of a random function** · Vi phân của hàm ngẫu nhiên |
| 14 | [Differential dX — definition: perturbing the distribution parameter](#node-vrmp55o)<br><sub>Vi phân dX — định nghĩa: gây nhiễu tham số phân phối</sub> |
| 15 | [Differential dX — meaning: dX(ε) as a difference of random variables](#node-997qlo0)<br><sub>Vi phân dX — ý nghĩa: dX(ε) là hiệu của hai biến ngẫu nhiên</sub> |
| 16 | [Differential dX — detail: dependence between two random variables](#node-jm1orpz)<br><sub>Vi phân dX — chi tiết: sự phụ thuộc giữa hai biến ngẫu nhiên</sub> |
| | **Reparameterization and universality of the uniform** · Tái tham số hóa và tính phổ quát của phân phối đều |
| 17 | [Reparameterization — statement: universality of the uniform distribution](#node-muhul84)<br><sub>Tái tham số hóa — phát biểu: tính phổ quát của phân phối đều</sub> |
| 18 | [Reparameterization — example: inverse transform sampling for Exponential](#node-opmydj8)<br><sub>Tái tham số hóa — ví dụ: lấy mẫu biến đổi nghịch đảo cho phân phối mũ</sub> |
| 19 | [Reparameterization — method: reparameterization trick for random derivatives](#node-k33v1ua)<br><sub>Tái tham số hóa — phương pháp: reparameterization trick cho đạo hàm ngẫu nhiên</sub> |

---

<a id="node-hhveu7j"></a>

<br>

<a id="node-afb95wr"></a>

## Linearization — motivation: perturbation of matrix functions
<sub>Tuyến tính hóa — động lực: nhiễu loạn trong hàm ma trận</sub>

<p align="center"><kbd><img src="assets/n7hmpmthsag.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này họ sẽ dạy ta cách tính đạo hàm của hàm random.
>
>
>
> Đầu tiên, gs lấy ví dụ về hàm matrix -> matrix này, để muốn nói rằng
> khi gặp bài toán này, nếu làm theo kiểu single variate calculus (hiểu
> nôm na là làm theo kiểu lắt nhắt, riêng lẻ kiểu như dA² / Aij) thì sẽ
> rất khó. Từ đó thúc đẩy ta nghĩ về câu hỏi bản chất của đạo hàm.
>
>
>
> Bản chất của đạo hàm đó là :
>
>
>
> 1) khi perturb input chút xíu thì output thay đổi ra sao.
>
>
>
> Như ở đây ta thể hiệu điều đó bằng cách tính df (vi phân của f, =
> f(A+dA) - f(A)) = (A+dA)² - A².
>
>
>
> Khai triển ra ta sẽ có dAA + AdA + (dA)².
>
>
>
> Sau đó ta sẽ bỏ đi (dA)² để có 1st approximation (linearization) chính
> là (giúp ta rút ra) derivative của f(A) là gì.
>
>
>
> Nhưng gs nhấn mạnh bản thân dAA + AdA + (dA)² chính là trả lời
> câu hỏi 1) ở trên, đây là khoảng thay đổi của f khi input perturb

<br>

<a id="node-hura3w9"></a>

### Linearization — definition: dropping higher-order terms for linear map
<sub>Tuyến tính hóa — định nghĩa: bỏ số hạng bậc cao để lấy ánh xạ tuyến tính</sub>

<p align="center"><kbd><img src="assets/nclzy09zn4l.png" width="80%"></kbd></p>

> [!NOTE]
> Và câu hỏi thứ 2) Bỏ đi cái gì.
>
>
>
> Sở dĩ như vậy vì khi ta tìm derivative của f(x) wrt x ta đang muốn
> tìm một (tạm gọi là) "công thức" liên hệ dx (tức d input) với df một
> cách tuyến tính.Nói cách khác, ta muốn tìm một linear operation act
> on dx (kí hiệu là f'(x)[dx]) thì linear operation đó chính là derivative
>
>
>
> Từ đó ở đây ta sẽ bỏ đi (drop) (dA)² là term bậc 2 của dA
>
>
>
> Và ta có một linear mapping (linear operation): dA -> dA.A + A.dA

<br>

<a id="node-eol1jz7"></a>

#### Random functions — definition: mapping parameter to random variable
<sub>Hàm ngẫu nhiên — định nghĩa: ánh xạ tham số thành biến ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/4jzqwn79pwk.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì qua Random functions.
>
>
>
> Gọi X là một r**andom variable value function** map số thực **p** và
> **X(p) là một random variable. ? 
>
>
>
> (Chỗ này có vẻ hơi khó hiểu. Theo stat110 và Casella book mình 
> hiểu random variable là function map giữa một possible outcome
> của experiment với số thực.)**
>
>
>
> Ví dụ có thể **X(p) ~ Bern(p)** ý nghĩa là lúc này **X(p) sẽ là một Bern(p)
> random variable**. 
>
>
>
> Chỗ này lại gây khó hiểu, X(p) là random variable? 
>
>
>
> Để rồi nó sẽ mang hai possible value là 1 với xác suất
> xảy ra = p và 0 với xác suất xảy ra 1 - p
>
>
>
> Hoặc nếu X(p) ~ Exp(p) thì X(p) là Exponential (p) rv.
>
>
>
> Nói chung có thể hiểu X(p) là random variable với distribution có
> parameter p

<br>

<a id="node-qvwhrag"></a>

##### Random functions — example: bernoulli distribution sampling
<sub>Hàm ngẫu nhiên — ví dụ: lấy mẫu phân phối Bernoulli</sub>

<p align="center"><kbd><img src="assets/lsti7foegvc.png" width="80%"></kbd></p>

> [!NOTE]
> ảnh mới khai báo một function sampleX(p) dùng rand() pass vào
> một Bernoulli(p) tạm hiểu là function này sẽ nhận input là p làm
> parameter và trong ruột nó sẽ  khởi tạo một Bernoulli object với
> tham số p và pass vào rand(). Thì hàm rand() sẽ sampling một
> random number ~ Bern(p)
>
>
>
> ảnh mới tính mean của 1000 cái sample như vậy cho thấy nó ~= 0.6
> vì sampling theo Bern(p=0.6) nên 60% thời gian nó sẽ ra 1 (xác suất
> ra possible value 1 là 0,6) và 40% là ra 0.

<br>

<a id="node-suig61d"></a>

###### Random functions — example: exponential distribution and Poisson story
<sub>Hàm ngẫu nhiên — ví dụ: phân phối mũ và câu chuyện Poisson</sub>

<p align="center"><kbd><img src="assets/ru5jkzec6t.png" width="80%"></kbd></p>

> [!NOTE]
> Hoăc là sampling từ Expo(1000)
>
>
>
> Tại đây thử nhớ lại, Expo distribution đã học ở stat110. Điều đầu
> tiên mình nhớ nó là continuous distribution. Và cái quan trọng nhất
> khi nhớ về probability distribution là story của nó. 
>
>
>
> Khi X ~ Expo(λ) thì story của nó là khoảng thời gian đợi giữa những
> event. Lấy ví dụ như bối cảnh chờ email gửi đến trong một khoảng
> thời gian. Nếu gọi X là số email gửi đến trong khoảng thời gian t
> thì nó sẽ có thể được approx bởi Pois(λt) distribution và thời gian
> chờ đợi đến khi có email sẽ ~ Expo(λt)

<br>

<a id="node-p0axq9j"></a>

###### Motivations — motivation: gradient-based optimization
<sub>Động lực — động lực: tối ưu hóa dựa trên gradient</sub>

<p align="center"><kbd><img src="assets/cnu1in6ymsj.png" width="80%"></kbd></p>

> [!NOTE]
> xong ảnh nói về why và how (trong việc tính derivative)
>
>
>
> Thì với các function khác chữ why là rõ ràng việc tính derivative
> giúp ta trong bài toán tối ưu khi ta cần dựa vào gradient trong
> thuật toán tối ưu như gradient descent (mình sẽ học sâu hơn
> trong phần Algorithm của EE364A)

<br>

<a id="node-8e63jem"></a>

###### Motivations — example: backpropagation in deep learning
<sub>Động lực — ví dụ: lan truyền ngược trong học sâu</sub>

<p align="center"><kbd><img src="assets/pju2a0pzig.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi gs đề nghị thử trả lời tại sao ta cần tính đạo hàm của
> random function.
>
>
>
> Thử trả lời: Mình đã gặp nhiều chỗ mà ta dùng random function
> và cần backprop qua random function trong deep learning.
> Ví dụ như trong parameter initialization, hoặc trong dropout layer

<br>

<a id="node-uqumg1n"></a>

###### Motivations — example: robust estimation under stochastic matrix
<sub>Động lực — ví dụ: ước lượng bền vững với ma trận ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/7ywl8wf93fs.png" width="80%"></kbd></p>

> [!NOTE]
> Một cái nữa mà gs nói nhờ EE364A bài 10 mà mình có thể hiểu
> Đó là khi ta gặp bài toán ROBUST ESTIMATION: minimize ||Ax - b||
> nhưng A là matrix random variables.
>
>
>
> Để rồi cách tiếp cận STOCHASTIC, là ta minimize E||Ax - b||
>
>
>
> Ở đây ảnh nói về Statistical quantities based on expectation có lẽ
> cũng là ý này

<br>

<a id="node-dcgiqfu"></a>

###### Motivations — concept: expectation as a deterministic function
<sub>Động lực — khái niệm: kỳ vọng là hàm tiền định</sub>

<p align="center"><kbd><img src="assets/9npcemdnwmo.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là gs nói rằng dù gì thì ta cũng quan tâm đến
> average  vậy tại sao không viết function tính average luôn, Tức là ta
> sẽ tính E(X(p)) khi đó nó sẽ là DETERMINISTIC function theo p.
>
>
>
> Gs Alan: Quick  question nếu X(p) ~ Bern(p) thì E(X) là gì?
>
>
>
> E(X) = Σxi P(X=xi) xi (xi là possible values của X)
>
>
>
> = p*1 + (1-p)*0 = p

<br>

<a id="node-lv6y283"></a>

###### Motivations — method: monte Carlo sampling vs analytical expectation
<sub>Động lực — phương pháp: lấy mẫu Monte Carlo thay vì tính giải tích</sub>

<p align="center"><kbd><img src="assets/qjob27lrw2.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, ảnh nói rằng sẽ dễ hơn khi ta SAMPLE (từ một
> unbias estimate) hơn là tính chính xác một cách ANALYTICALLY.
>
>
>
> Chưa hiểu lắm nhưng ta có thể nhớ trong cs231n, bên trong mô
> hình VAE có cơ chế sampling (ít nhất là ta có thể biết ổng đang
> nói về cái gì)

<br>

<a id="node-emmr40v"></a>

###### Motivations — example: differentiating variational autoencoder loss
<sub>Động lực — ví dụ: tính đạo hàm hàm mất mát của VAE</sub>

<p align="center"><kbd><img src="assets/c5jcm2xu52.png" width="80%"></kbd></p>

> [!NOTE]
> Ảnh nói ví dụ trong Deep Learning, với mô hình VAE  (ta đã học
> trong cs231n), rằng bản chất nội tại trong  mô hình này đã có
> randomness.
>
>
>
> Cụ thể là loss function của VAE: L(p) = E[X(p)] (L(p) đơn giản
> hiểu là loss function, như đã quen thuộc, là function theo model
> parameters p.
>
>
>
> Thế thì, ảnh nói rằng, model VAE cho ta một "function", cơ chế
> để "stochastic estimate L(p)". Vậy làm sao ta tính dL(p)/dp
>
>
>
> (dừng lại một chút, lúc làm assignment của cs231n mình đã học
> vụ này rồi, ôn lại sẽ nhớ)

<br>

<a id="node-sobismg"></a>

###### Motivations — example: molecular interactions and Poisson processes
<sub>Động lực — ví dụ: tương tác phân tử và quá trình Poisson</sub>

<p align="center"><kbd><img src="assets/l88sdl9ub7.png" width="80%"></kbd></p>

> [!NOTE]
> một ví dụ nữa trong physical science, ko hiểu lắm nhưng đại ý là 
> ta có thể mô hình việc tương tác giữa các phân tử (molecule)
> vốn có xác suất xảy ra là r bởi một cái gọi Poisson process.
>
>
>
> Và thời gian chờ cho đến khi xảy ra tương tác sẽ ~ Expo(1/r)
>
>
>
> Cái này ý tương tự như trong Stat110 có ví dụ: N là số email nhận
> được trong một khoảng thời gian t là một Pois(λt) thì T là thời gian
> chờ để nhận email đầu tiên sẽ ~ EXpo(λ)

<br>

<a id="node-smzn1k1"></a>

###### Motivations — goal: differentiating expected output of random programs
<sub>Động lực — mục tiêu: tính đạo hàm kỳ vọng của chương trình ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/3wzsu3ogjg7.png" width="80%"></kbd></p>

> [!NOTE]
> Và vấn đề là nếu ta ko biết giá trị của r. Thì ta sẽ cần fit nó dựa
> trên data. Và bài toán lại trở về bài toán optimization hoặc
> statiscal inference
>
>
>
> Trong đó ta sẽ cần tính derivative của random function
>
>
>
> Ta sẽ tìm "random program nơi mà average sẽ là derivative 
> của average cuả original program":

<br>

<a id="node-vrmp55o"></a>

###### Differential dX — definition: perturbing the distribution parameter
<sub>Vi phân dX — định nghĩa: gây nhiễu tham số phân phối</sub>

<p align="center"><kbd><img src="assets/bc1n44rer2.png" width="80%"></kbd></p>

> [!NOTE]
> đầu tiên ta sẽ quan tâm đến việc trả lời câu hỏi, là khi p thay đổi chút
> xiú thì X thay đổi ra sao.
>
>
>
> Thì câu trả lời là: Khi p thay đổi ε (hay dp) thì X thay đổi từ X(p) thành
> X(p + ε) để có dX(ε) = X(p + ε) - X(p)
>
>
>
> Và dX(ε) mang ý nghĩa là hàm tính sự thay đổi của X khi p thay đổi
> ε.
>
>
>
> Về mối quan hệ giữa p và X(p). Như đã nói lúc đầu, X(.) mang ý
> nghĩa như một function nhận vào giá trị tham số p để cho ra random
> variable có distribution nào đó theo tham số đó.
>
>
>
> (Chú ý nó không phải là X({s}) mang ý nghĩa random variable là 
> function mapping giữa possible outcome → real number.) 
>
>
>
> Mà ta hiểu X() như một function, tạo ra / cho ra random variable dựa
> trên tham số đưa vào. Ví dụ như Bern(p) chẳng hạn, đưa vào giá trị
> của p thì ta mới có một random variable thuộc Bern distribution có 
> tham số xác định là p

<br>

<a id="node-997qlo0"></a>

###### Differential dX — meaning: dX(ε) as a difference of random variables
<sub>Vi phân dX — ý nghĩa: dX(ε) là hiệu của hai biến ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/s0hjyif3eo.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi gs đề nghị trả lời thử là dx(ε) là cái giống gì?
>
>
>
> Như đã nói X(p) là random variable với tham số cuả distribution có
> giá trị là p. Thì dX(ε), mình cho rằng cũng là một random variable.
> Bởi vì dX(ε) = X(p + ε) - X(p), tức là hiệu của hai random variable,
> cũng sẽ là random variable. Vì với các possible value khác nhau
> của X(p) và X(p+ε) thì dX(ε) sẽ có các possible value khác nhau
>
>
>
> Gs xác nhận đó là câu trả lời chính xác
>
>
>
> Nhưng trong bài giảng này có vẻ như ta cần hiểu khác một chút về
> X(p). Nó không chỉ là một random variable như cách hiểu của 
> stat110. Mà theo như những gì anh này nói, rằng nó rằng "it give
> you a procedure for sampling from a distribution" thì nó mang ý
> nghĩa của một sampling function (một comment cũng nói ý này)
>
>
>
> Có nghĩa là, X(p) trong bối cảnh bài giảng này, là một sampling
> function. Để rồi function này, ví dụ tạo Expo(p) rv đi. Thì nhận vào p
> nó sẽ sampling các giá trị possible value của một random variable
> ~ Expo(p).
>
>
>
> Thế thì mình sẽ hiểu dX(ε) là một sampling function để đưa vào p
> nó sẽ dùng X(p + ε) và X(p) để sampling ra hai giá trị của Expo(p + ε)
> và Exp(ε) rồi tính ra hiệu của chúng
>
>
>
> " You sample from X of P plus epsilon, you sample from X of P, and you 
> subtract so that is"

<br>

<a id="node-jm1orpz"></a>

###### Differential dX — detail: dependence between two random variables
<sub>Vi phân dX — chi tiết: sự phụ thuộc giữa hai biến ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/xxswqzl23a.png" width="80%"></kbd></p>

> [!NOTE]
> Nếu A và B cùng một distribution. Thì A - B bằng cái gì?
>
>
>
> Câu trả lời là tùy, nếu A, B độc lập thì chưa chắc nó đã bằng 0.
>
>
>
> Nếu còn nếu A, B không độc lập ví dụ như A = B luôn thì khi đó
> A - B = 0

<br>

<a id="node-muhul84"></a>

###### Reparameterization — statement: universality of the uniform distribution
<sub>Tái tham số hóa — phát biểu: tính phổ quát của phân phối đều</sub>

<p align="center"><kbd><img src="assets/17zrx4yiiaf.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ở đây anh này đang nói đến chính xác là universality của uniform
> distribution đã học trong stat110 và Casella book. Nó có hai phần, như vầy:
>
>
>
> Nếu X ~ F (tức X là random variable tuân theo distribution có CDF là F) thì F(X)
> sẽ ~ Unif(0, 1). Ta biết F là function, thì apply nó lên một random variable X hoàn
> toàn hợp lệ để có một function mới và nó sẽ là một Uniform (0, 1)
>
>
>
> Ngược lại. Nếu U ~ Unif(0,1) thì F⁻¹(U) sẽ ~ F.
>
>
>
> Thử chứng minh lại:
>
>
>
> Để chứng minh vế 1, ta sẽ xem xét cdf của F(X):
>
>
>
> Từ ý nghĩa của cdf là P(F(X) ≤ t).
>
>
>
> Xét event F(X) ≤ t, bản chất nó là {s ∈ Ω: F(X)({s}) ≤ t} nếu diễn tả nó theo
> sample space gốc, hoặc {x ∈ range X: F(x) ≤ t} nếu diễn tả nó theo sample space
> của X.
>
>
>
> ⇨ P(F(X) ≤ t) = P({x ∈ range X: F(x) ≤ t}) và theo định nghĩa hàm xác  suất
>
>
>
> = Σ {x ∈ range X: F(x) ≤ t} P(X = x)
>
>
>
> Thế thì vì F là cdf, nên nó sẽ thõa tính chất monotonic non-dereasing
>
>
>
> ⇨ F(x) ≤ t ⇔ F⁻¹(F(x)) ≤ F⁻¹(t) ⇔ x ≤ F⁻¹(t)
>
>
>
> ⇨ {x ∈ range X: F(x) ≤ t} = {x ∈ range X: x ≤ F⁻¹(t)}
>
>
>
> ⇨ P(F(X) ≤ t) = Σ {x ∈ range X: x ≤ F⁻¹(t)} P(X = x)
>
>
>
> và đây chính là cdf của X evaluate tại F⁻¹(t), tức P(X ≤ F⁻¹(t)) và dĩ nhiên nó là
> F(F⁻¹(t)) (vì F là cdf của X)
>
>
>
> và cái này nó bằng t.
>
>
>
> Vậy P(F(X) ≤ t) = t, tức cdf của Y = F(X) sẽ có công thức FY(t) = t
>
>
>
> Điều này đủ kết luận Y, hay F(X) chính là một Uniform(0,1)
>
>
>
> ====
>
>
>
> Chứng minh vế sau:
>
>
>
> Tương tự ta cũng xem cdf của F⁻¹(U) với U~Unif(0,1)
>
>
>
> Theo định nghĩa, cdf của Y = F⁻¹(U), hay FY(y) mang ý nghĩa là P(F⁻¹(U) ≤ y)
>
>
>
> Xét event F⁻¹(U) ≤ y , có bản chất trong sample space gốc là
>
>
>
> {s ∈ Ω: F⁻¹(U)({s}) ≤ y} hoặc {u ∈ range U: F⁻¹(u) ≤ y}
>
>
>
> = {u ∈ [0,1]: F⁻¹(u) ≤ y}
>
>
>
> Vì F monotonic non-decreasing nên: F⁻¹(u) ≤ y ⇔ F(F⁻¹(u)) ≤ F(y) ⇔ u ≤ F(y)
>
>
>
> ⇨ F⁻¹(U) ≤ y = {u ∈ [0,1]: F⁻¹(u) ≤ y} = {u ∈ [0,1]: u ≤ F(y)}
>
>
>
> và đây chính là event (U ≤ F(y))
>
>
>
> Vây P(F⁻¹(U) ≤ y) = P(U ≤ F(y)) = FU(F(y))
>
>
>
> Mà với U ~ Unif(0, 1) thì cdf của nó FU(u) = u
>
>
>
> Nên P(F⁻¹(U) ≤ y) = P(U ≤ F(y)) = FU(F(y)) = F(y)
>
>
>
> Vậy P(F⁻¹(U) ≤ y) = F(y).
>
>
>
> Mà vế trái, như đã nói, nếu gọi Y = F⁻¹(U), thì P(F⁻¹(U) ≤ y) chính là cdf của Y,
> và ta đang tìm cách xây dựng nó, để rồi ra kết quả là ..F(y) với F là cdf của X
>
>
>
> Vậy có nghĩa là cdf của Y (=F⁻¹(U) có công thức chính là cdf của X. Từ đó kết
> luận F⁻¹(U) chính là rv ~ distribution có cdf là F, hay F⁻¹(U) ~ F
>
> Vậy ta có thể áp dụng vào đây:
>
>
>
> X(p) ~ Exp(p), thì nếu lấy w ~ Unfi(0,1) thì F⁻¹_X(p)(w) sẽ ~ Exp(p)
>
>
>
> F⁻¹_X(p)(w) tức là inverse của cdf của X(p), mà cdf của nó, tức F_X(p)
> là cdf của Exp(p) có công thức là gì quên rồi nhưng ta có thể lập luận lại:
>
>
>
> Để lập luận ra cdf của Exp(λ) mình chỉ cần nhớ liên hệ giữa Pois và Expo:
>
>
>
> Bối cảnh là chờ email gửi tới. thì N = số email gửi tới trong khoảng thời
> gian t có thể mô hình bởi Pois(λt), và T = thời gian chờ đến khi có email
> gửi tới sẽ ~Expo(λ). Từ đó ta xây dựng cdf của Expo: P(T ≤ t)
>
>
>
> = 1 - P(T > t) = 1 - P(N = 0)  | vì event thời gian chờ > t cùng chính là (số
> email nhận được trong khoảng thời gian t là = 0)
>
>
>
> Từ đó dùng pmf của Pois(λ). Cái này thì phải ráng nhớ thôi:
>
>
>
> P(N=k) = e^-λ λ^k / k! ⇨ với N ~ Pois(λt) thì P(N=k) = e^-(λt) (λt)^k / k!
>
>
>
> ⇨ P(N = 0) = e^-(λt) (λt)^0 / 0! = **e^-(λt)**
>
>
>
> ⇨ P(T < t) = **1 - e^-(λt), t > 0**
>
>
>
> pdf: fT(t) = d/dt FT(t) = d/dt [1 - e^-(λt)]
>
>
>
> = d/dt [- e^-(λt)] = - d/dt e^-(λt) = -d/d(λt) e^(-λt) . d/dt (-λt)
>
>
>
> = - e^(-λt) . (-λ) = **λe^(-λt)   
>
>
>
> Có lưu ý một chút: Trong stat110, gs Blizstein khi nói về tham số của
> Pois thì ông ghi là Pois(λ) thì λ mang ý nghĩa là rate để pmf = e^-λ λ^k / k! 
> thì nếu ghi theo vậy thì cdf Exp(λ) sẽ có công thức là 1 - e^-(λt) 
>
>
>
> Để rồi mean sẽ là 1/λ 
>
>
>
> Nhưng có một cách ghi khác ví dụ như trong cuốn Statistical Inference
> của Casella & Berger thì ông ghi là Pois(β), để pmf = e^-(1/β) (1/β)^k / k! 
> thì Expo(β) có cdf = 1 - e^-(t/β) thì β mang ý nghĩa là scale, = 1 / rate
> Và mean sẽ là β 
>
>
>
> Nên ở trong lecture này, p chính là nói về scale của Expo, nên**
>
>
>
> Với X(p) ~ Exp(p) thì cdf của nó F_X(t) = **1 - e^-(t/p)**
>
>
>
> Xem thử inverse của nó là gì:
>
>
>
> nếu y = 1 - e^-x/p ⇔ e^-x/p = 1 - y ⇔ log(e^-x/p) = log(1 - y) 
>
>
>
> ⇔ -x/p = log(1 - y) ⇔ x = - p log(1 - y) 
>
>
>
> Vậy F⁻¹_X(w) = **- p log(1 - w)  
>
>
>
> ====
>
>
>
> Và như vậy, ta nhớ gs Blizstein trong stat10 đã nói ứng dụng quan trọng
> của universality chính là giúp ta SAMPLING TỪ MỘT DISTRIBUTION F.**
>
>
>
> Bằng cách sampling từ một Uniform(0,1), vốn rất đơn giản, (trong python,
> rand() chính là làm việc này), để có w 
>
>
>
> Sau đó pass nó vào F⁻¹_X(w) = - log(1 - w) / p ta sẽ có một sample sampling
> từ distribution F (tức Exp(p))

<br>

<a id="node-opmydj8"></a>

###### Reparameterization — example: inverse transform sampling for Exponential
<sub>Tái tham số hóa — ví dụ: lấy mẫu biến đổi nghịch đảo cho phân phối mũ</sub>

<p align="center"><kbd><img src="assets/fgrdrs4knjv.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể thấy anh define function sampleX2(p), nó sẽ dùng rand() (trong
> Julia, nó cũng sẽ cho một random sampling từ Uniform(0,1)) để có w.
> Sau đó apply -p log(1 - w) và return.
>
>
>
> Thì mỗi khi gọi function này (truyền vào giá trị param p = 100) thì ta sẽ 
> có sample của một Expo(p) distribution
>
>
>
> Có thể thấy khi gọi mean của 1000 sample như vậy ra ~100 (chính là p)

<br>

<a id="node-k33v1ua"></a>

###### Reparameterization — method: reparameterization trick for random derivatives
<sub>Tái tham số hóa — phương pháp: reparameterization trick cho đạo hàm ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/08xg94fyuubq.png" width="80%"></kbd></p>

<br>


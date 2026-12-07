# 4.3.6 Canonical link function

📊 **Progress:** `4` Notes | `4` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note · 3 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Section 4.3.6 — Canonical link functions** · Mục 4.3.6 — Hàm liên kết chính tắc | |
| 1 | [Section 4.3.6 — motivation and error gradient pattern](#node-tn8x82z)<br><sub>Mục 4.3.6 — động lực và quy luật đạo hàm sai số</sub> |  |
| | **Exponential family target distribution** · Phân phối của biến mục tiêu trong họ hàm mũ | |
| 2 | [Exponential family target — setup and conditional mean](#node-tp0pbj6)<br><sub>Biến mục tiêu họ hàm mũ — thiết lập và kỳ vọng có điều kiện</sub> | [▶ Video 1](https://www.youtube.com/watch?v=IGptJPe9ENw)<br><sub>Conditional Mean in Exponential Family — Pattern Recognition Machine Learning_C.Bishop</sub> |
| | **Gradient of the log-likelihood function** · Đạo hàm của hàm log-likelihood | |
| 3 | [Log-likelihood gradient — derivation (1/2): log-likelihood function](#node-94u51hz)<br><sub>Đạo hàm log-likelihood — biến đổi (1/2): hàm log-likelihood</sub> | [▶ Video 2](https://www.youtube.com/watch?v=4_PShg7dBDo)<br><sub>Generalized Linear Models Likelihood — Pattern Recognition Machine Learning_C.Bishop</sub> |
| 4 | [Log-likelihood gradient — derivation (2/2): chain rule and canonical link](#node-17q6goh)<br><sub>Đạo hàm log-likelihood — biến đổi (2/2): quy tắc dây chuyền và liên kết chính tắc</sub> | [▶ Video 3](https://www.youtube.com/watch?v=K9QxrW2g1z4)<br><sub>Canonical Link Function Gradient — Pattern Recognition Machine Learning_C.Bishop</sub> |

---

<a id="node-vnbkj4t"></a>

<br>

<a id="node-tn8x82z"></a>

## Section 4.3.6 — motivation and error gradient pattern
<sub>Mục 4.3.6 — động lực và quy luật đạo hàm sai số</sub>

<p align="center"><kbd><img src="assets/kudq7d2wnd.png" width="80%"></kbd></p>

> [!NOTE]
> Mở đầu, đại ý là, phần này tác giả sẽ chỉ cho ta thấy rằng cái pattern mà ta thấy xuất hiện nhiều lần trước đây:
>
>
>
> đạo hàm của hàm log likelihood (đối với 𝐰), đều có dạng là tổ hợp tuyến tính của của các feature vector
>
>
>
> Và lí do là, đây là kết qủa của việc ta giả định conditional distribution của target variable (tức T|𝐱, hay T|Φ) theo exponential family với activation function là hàm canonical link function

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn và súc tích thông điệp mở đầu của mục 4.3.6: giải thích nguồn gốc dạng gradient đặc trưng (sai số nhân vector đặc trưng) thông qua họ phân phối mũ và hàm liên kết chính tắc (canonical link function).
>
> **✓ Strengths**
> - Khái quát hóa chính xác cấu trúc gradient chung cho Linear Regression, Logistic Regression và Softmax khi dùng negative log-likelihood.
> - Nắm đúng hai điều kiện cốt lõi tạo nên tính chất này: phân phối điều kiện thuộc họ exponential family và hàm kích hoạt được chọn là canonical link function.
>
> **💡 Deeper notes**
> - Sách gốc sử dụng negative log-likelihood (hàm mất mát), do đó gradient đóng góp từ điểm dữ liệu $n$ có dạng $(y_n - t_n)oldsymbol{\phi}_n$. Nếu lấy đạo hàm trực tiếp của log-likelihood thì dấu sẽ ngược lại là $(t_n - y_n)oldsymbol{\phi}_n$.
> - Về mặt thuật ngữ thống kê tổng quát (GLM), hàm kích hoạt (activation function) thực chất là hàm liên kết nghịch đảo (inverse link function), ánh xạ từ tổ hợp tuyến tính $a = \mathbf{w}^T \boldsymbol{\phi}$ sang kỳ vọng của biến mục tiêu.

**🔗 See also:** [MLE for w — (2/2): gradient and stationary point](./311_maximum_likelihood_and_least_squares.md#node-ogc31vz) · [Error gradient — derivative with respect to weight vectors](./434_multiclass_logistic_regression.md#node-8j52rv4) · [Error function gradient — derivation (2/2)](./432_logistic_regression.md#node-to86xxj)

<br>

<a id="node-tp0pbj6"></a>

### Exponential family target — setup and conditional mean
<sub>Biến mục tiêu họ hàm mũ — thiết lập và kỳ vọng có điều kiện</sub>

> ▶ **Video 1/3** bắt đầu ở note này (note 2/4) · [Video 2 ↓](#node-94u51hz) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/eggki7qvnjc.png" width="80%"></kbd></p>

> [!NOTE]
> Nhắc lại chút về bối cảnh, ta thấy rằng, linear regression với Gaussian noise, và logistic regression cũng như softmax regression có kết quả sau:
>
>
>
> đạo hàm theo 𝐰 của hàm log likelihood đều cho ra dạng linear combination các feature vector với trọng số là sai số của datapoint đó,
>
>
>
> Thì gs Bishop đang muốn chỉ ra là do xuất phát từ việc ta đều đang giả định phân phối của T|𝐱 là exponential family có chung scale (ví dụ dễ thấy nhất là như trong linear regression Gaussian noise, ta đã giả định Ti|𝐱i \~ 𝒩(y(𝐰, 𝐱i), 1/β): tức là mọi Ti|𝐱i đều có chung scale param: 1/β)
>
>
>
> Nên ý tưởng chính ở phần này là ta sẽ làm một cách tổng quát: ta lôi công thức expo family pdf này ra và đi tìm đạo hàm đối với tham số để chứng minh rằng sẽ ra dạng trên.
>
>
>
> Thế thì nhắc đến exponential family, hồi 4.84 đã làm, cụ thể khi đó, là ta dùng nó giả định cho class conditional density, f(𝐱|𝒞k), và cũng giả định các class đều có chung scale, tức là f(𝐱|𝒞k) đều là exponential familty có chung scale, để rồi sau đó kết quả cho thấy class posterior f(𝒞k|𝐱) = f(𝐱|𝒞k)f(𝒞k)/f(𝐱) sẽ có dạng là sigmoid của một hàm tuyến tính theo cả 𝐰 và feature 𝐱 (hoặc transformed feature Φ), gọi là generalized linear model.
>
>
>
> Nay ta đang giả định cho phân phối của T, nên gs mới lưu ý "in contrast to Section 4.2.4 where we applied it to the input vector x"
>
>
>
> Vậy ta có T|𝐱 \~ f(t|𝐱) = (1/s) h(t/s) g(η) exp(ηt/s)
>
>
>
> Thử derive lại nhanh 4.119 để có E\[T|η\] = -s d/dη ln g(η):
>
>
>
> ---
>
>
>
> ∫ (1/s) h(t/s) g(η) exp(ηt/s) dt = 1 (tính valid của pdf)
>
>
>
> ⇔ g(η) ∫ (1/s) h(t/s) exp(ηt/s) dt = 1 (đưa g(η) không phụ thuộc t ra ngoài tích phân)
>
>
>
> ⇔ d/dη \[g(η) ∫ (1/s) h(t/s) exp(ηt/s) dt\] = 0 (lấy đạo hàm theo η)
>
>
>
> ⇔ d/dη \[g(η)\] ∫(1/s) h(t/s) exp(ηt/s) dt + g(η) d/dη \[∫(1/s) h(t/s) exp(ηt/s) dt\] = 0 (product rule: (uv)' = u' v + u v')
>
>
>
> ⇔ d/dη \[g(η)\] ∫(1/s) h(t/s) exp(ηt/s) dt + g(η) ∫ d/dη \[(1/s) h(t/s) exp(ηt/s)\] dt = 0
>
>
>
> ⇔ d/dη \[g(η)\] ∫(1/s) h(t/s) exp(ηt/s) dt + g(η) ∫ (1/s) h(t/s) d/dη \[exp(ηt/s)\] dt = 0
>
>
>
> ⇔ g'(η) ∫(1/s) h(t/s) exp(ηt/s) dt + g(η) ∫(1/s) h(t/s) (d/dη exp(ηt/s)) dt = 0
>
>
>
> ⇔ g'(η) ∫(1/s) h(t/s) exp(ηt/s) dt + g(η) ∫(1/s) h(t/s) (d/d(ηt/s) exp(ηt/s) . d/dη (ηt/s)) dt = 0 (chain rule)
>
>
>
> ⇔ g'(η) ∫(1/s) h(t/s) exp(ηt/s) dt + g(η) ∫(1/s) h(t/s) exp(ηt/s) (t/s) dt = 0
>
>
>
> ⇔ \[g'(η)/g(η)\] g(η)∫(1/s) h(t/s) exp(ηt/s) dt = - g(η) ∫(1/s) h(t/s) exp(ηt/s) (t/s) dt
>
>
>
> ⇔ \[g'(η)/g(η)\] ∫(1/s) h(t/s) g(η) exp(ηt/s) dt = - ∫(t/s) (1/s) h(t/s) g(η) exp(ηt/s) dt
>
>
>
> ---
>
>
>
> Xét - ∫(t/s) (1/s) h(t/s) g(η) exp(ηt/s) dt = - ∫(t/s) f(t|η) dt = -∫g(t) f(t|η) dt = - E\[g(T)\] = - E\[T/s\]
>
>
>
> Y = g(X), X \~ fX(x)
>
>
>
> EX = ∫xfX(x)dx
>
>
>
> Theo LOTUS: EY = ∫g(x)fX(x)dx
>
>
>
> ---
>
>
>
>
>
> ⇔ \[g'(η)/g(η)\] × 1 = - E\[T/s\] = (-1/s) E\[T\] (linearity E\[cX\] = cE\[X\])
>
>
>
> ⇔ d/dg(η) ln g(η) . d/dη g(η) = (-1/s) E\[T\]
>
>
>
> ⇔ d/dη ln g(η) = (-1/s) E\[T\]
>
>
>
> ⇔ - s d/dη ln g(η) = E\[T\]
>
>
>
> ⇔ E\[T\] = - s d/dη ln g(η)
>
>
>
> Dĩ nhiên T \~ f(t|η) nên ta ghi E\[T\] = E\_η\[T\] hoặc E\[T|η\] như trong sách để thể hiện đây là hàm phụ thuộc η

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=IGptJPe9ENw)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn nắm rất vững bức tranh tổng thể kết nối giữa các mô hình tuyến tính tổng quát (GLM) và tự tay biến đổi, chứng minh trọn vẹn công thức kỳ vọng (4.119) từ tính chất chuẩn hóa của phân phối xác suất.
>
> **✓ Strengths**
> - Liên hệ bối cảnh rất chuẩn xác giữa dạng đạo hàm hàm log-likelihood ở linear/logistic regression với việc mô hình hóa phân phối của biến mục tiêu t thuộc họ exponential family.
> - Chỉ ra đúng sự tương phản giữa Mục 4.2.4 (giả định trên x|C_k để sinh ra phân phối hậu nghiệm) và Mục 4.3.6 (giả định trực tiếp trên conditional distribution của t).
> - Tự thực hiện phép biến đổi đạo hàm dưới dấu tích phân (Leibniz rule) một cách tỉ mỉ, logic và đi đến đúng kết quả (4.119).
>
> **💡 Deeper notes**
> - Phép đổi thứ tự giữa đạo hàm và tích phân d/dη ∫... dt = ∫ ∂/∂η... dt đòi hỏi các điều kiện chính quy (regularity conditions), vốn luôn được thỏa mãn trong phần trong (interior) của không gian tham số tự nhiên của họ exponential family.
> - Một cách nhìn gọn hơn thường gặp trong GLM là viết lại phân phối dưới dạng hàm lũy thừa tự nhiên exp{ηt/s - A(η)}, khi đó A(η) = -ln g(η) chính là log-partition function (cumulant function), và kỳ vọng E[t|η] = s * A'(η) = -s * d/dη ln g(η).

**🔗 See also:** [2.4.1 Maximum likelihood & sufficient statistic](./241_maximum_likelihood_sufficient_statistic.md#node-niekuox) · [Section 4.2.4 Exponential Family](./424_exponential_family.md#node-75dk469)

<br>

<a id="node-94u51hz"></a>

#### Log-likelihood gradient — derivation (1/2): log-likelihood function
<sub>Đạo hàm log-likelihood — biến đổi (1/2): hàm log-likelihood</sub>

> ▶ **Video 2/3** bắt đầu ở note này (note 3/4) · [↑ Video 1](#node-tp0pbj6) · [Video 3 ↓](#node-17q6goh) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/pkass4l6iic.png" width="80%"></kbd></p>

> [!NOTE]
> T|𝐱 \~ f(t|η,s,𝐱) = (1/s) h(t/s) g(η) exp(ηt/s)
>
>
>
> Joint distribution của T1|𝐱1, ...TN|𝐱n: f(t1,...tn|𝐱1,..𝐱N, η1,..ηN, s),
>
>
>
> hay bỏ 𝐱1,...𝐱N cho gọn: f(t1,...tn|η1,..ηN, s) = f(𝐭|η1,..ηN, s) = f(𝐭|𝛈, s)
>
>
>
> Do tính độc lập của các Ti|𝐱i nên ta có:
>
>
>
> f(𝐭|η1,..ηN, s) = f(t1|η1, s)f(t2|η2, s)... = Πn=1:N f(tn|ηn, s)
>
>
>
> Theo định nghĩa hàm likelihood thì khi xem f(𝐭|𝛈, s) nó như hàm số của η, s thì chính là likelihood:
>
>
>
> L(𝛈,s|t1,..tN, 𝐱1,...𝐱N)
>
>
>
> (hay L(𝛈,s|𝐭) (bỏ 𝐱i cho gọn)
>
>
>
> ---
>
>
>
> Như thường lệ, để giải bài toán tối ưu maximize hàm likelihood, ta có thể giải bài toán tương đương maximize ln likelihood do tính monotone của hàm ln. Nên chuẩn bị ln likelihood:
>
>
>
> = ln \[Πn=1:N f(tn|ηn, s)\]
>
>
>
> = Σn=1:N \[ln f(tn|ηn, s)\]
>
>
>
>  Thay pdf của T|𝐱 vào: Tn|𝐱n \~ f(tn|𝐱n) = (1/s) h(tn/s) g(ηn) exp(ηn tn/s)
>
>
>
> = Σn=1:N \[ln ((1/s) h(tn/s) g(ηn) exp(ηn tn/s))\]
>
>
>
> = Σn=1:N \[ln (1/s)+ ln h(tn/s) + ln g(ηn) + ln exp(ηtn/s)\]
>
>
>
> = N ln (1/s)+ Σn=1:N ln h(tn/s) + Σn=1:N ln g(ηn) + Σn=1:N \[ln exp(ηn tn/s)\]
>
>
>
> = N ln (1/s)+ Σn=1:N ln h(tn/s) + Σn=1:N ln g(ηn) + (1/s)Σn=1:N (ηn tn)
>
>
>
> = const + Σn=1:N ln g(ηn) + (1/s)Σn=1:N (ηn tn)
>
>
>
> (mình coi N ln (1/s)+ Σn=1:N ln h(tn/s) là constant phải hiểu là constant đối với 𝛈, là cái đang muốn tìm MLE của 𝛈, chứ khi đi tìm MLE của s, thì dĩ nhiên nó không phải constant, khi đó lại xem cục nào không dính tới s là constant)
>
>
>
> = Σn=1:N \[ln g(ηn) + (ηn tn)/s\] + const

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=4_PShg7dBDo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự khai triển chi tiết từng bước đại số từ hàm mật độ của họ nghiệm mũ để đi đến công thức hàm log-likelihood (4.121) trong sách, kèm theo nhận xét chuẩn xác về hằng số quy ước.
>
> **✓ Strengths**
> - Khai triển đại số từ tích hàm mật độ sang tổng log một cách mạch lạc, chính xác và tường minh.
> - Hiểu rất rõ vì sao sách gộp cụm chứa h(t/s) và s vào hằng số 'const' (do đang xét hàm log-likelihood theo biến η).
>
> **💡 Deeper notes**
> - Khi chuyển sang bước lấy đạo hàm theo tham số mô hình w, cần nhớ rằng η_n phụ thuộc vào w thông qua hàm kích hoạt/hàm liên kết (η_n = ψ(y_n) với y_n = f(w^T φ_n)), nên đạo hàm sẽ cần áp dụng quy tắc chuỗi (chain rule).

<br>

<a id="node-17q6goh"></a>

##### Log-likelihood gradient — derivation (2/2): chain rule and canonical link
<sub>Đạo hàm log-likelihood — biến đổi (2/2): quy tắc dây chuyền và liên kết chính tắc</sub>

> ▶ **Video 3/3** bắt đầu ở note này (note 4/4) · [↑ Video 2](#node-94u51hz) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/7itw3kp0lwm.png" width="80%"></kbd></p>

> [!NOTE]
> Viết lại ln likelihood:
>
>
>
> L(𝛈,s|𝐭) = Σn=1:N \[ln g(ηn) + (ηn tn)/s\] + const | lưu ý const là constant đối với 𝛈 thôi, chứ nó phụ thuộc s
>
>
>
> Tới đây cần hiểu thế này:
>
>
>
> Lẽ thường ta sẽ đi tính đạo hàm ln likelihood: theo 𝛈, và cho nó bằng 0 (điều kiện cân tối ưu bậc nhất) để giải ra maximum likelihood estimator của 𝛈, kí hiệu 𝛈\_ml.
>
>
>
> T|𝐱 \~ 𝒩(y(𝐰,𝐱), 1/β)
>
>
>
> Nhưng bên cạnh đó, ta đang muốn xây dựng hàm y(𝐰,𝐱) để dự đoán cho E\[T\], hay E\[T|𝐱\], hoặc E\_η\[T|𝐱\] để thể hiện nó là hàm phụ thuộc η. Đây cũng là cái ý, trong bài toán học máy, ta quan tâm đến prediction hơn là inference: Inference là ta đi estimate 𝛈, s. Còn prediction, ta đi estimate 𝐰 để có được hàm dự đoán cho E\[T\]
>
>
>
> Thành ra ta có y(𝐰,𝐱) = E\_η\[T|𝐱\] và kết quả bữa trước ta có = - s d/dη ln g(η)
>
>
>
> η = ψ(y)
>
>
>
> y = f(a)
>
>
>
> a = 𝐰ᵀΦ
>
>
>
> d/d𝐰 η = (d/dy η)(d/da y)(d/d𝐰 a)
>
> ---
>
>
>
> Như vậy y là hàm của số của η và ngược lại, và vì y là hàm của 𝐰 (thông qua một activation function lên a, và a là hàm tuyến tính của 𝐰): y = f(𝐰ᵀΦ)
>
>
>
> Do đó, về cơ bản, η cũng là hàm số của 𝐰.
>
>
>
> nên ta có thể coi likelihood cũng là hàm likelihood của 𝐰, và từ đó có thể coi như 𝐰, s (thay vì 𝛈, s) là tham số của population distriution để đi và đi tìm MLE của 𝐰
>
>
>
> Chính vì vậy mà ta sẽ lấy đạo hàm của ln likelihood theo 𝐰 thay vì theo 𝛈.
>
>
>
> ---
>
>
>
>  L(𝛈,s|𝐭) = Σn=1:N \[ln g(ηn) + (ηn tn)/s\] + const
>
>
>
> Lấy đạo hàm theo 𝐰:
>
>
>
> d/d𝐰 L(𝛈,s|𝐭), (hay ∇\_𝐰 L(𝛈,s|𝐭))
>
>
>
> = d/d𝐰 \[Σn=1:N \[ln g(ηn) + (ηn tn)/s\] + const\]
>
>
>
> = Σn=1:N {d/d𝐰 \[ln g(ηn) + (ηn tn)/s\] + const\]}
>
>
>
> = Σn=1:N {d/d𝐰 \[ln g(ηn)\] + d/d𝐰 \[(ηn tn)/s\]}
>
>
>
> d/d𝐰 \[ln g(ηn)\] = d/dηn ln g . d/d𝐰 ηn
>
>
>
> = Σn=1:N {(d/dηn \[ln g(ηn)\]) . (d/d𝐰 ηn) + (tn/s) d/d𝐰 ηn}
>
>
>
> Dùng y(𝐰,𝐱) = E\_η\[T|𝐱\] = - s d/dη ln g(η) ⇔ d/dη ln g(η) = - y(𝐰,𝐱)/s
>
>
>
> = Σn=1:N {(-yn/s) (d/d𝐰 ηn) + (tn/s) (d/d𝐰 ηn)}
>
>
>
> = Σn=1:N {(-yn/s) + (tn/s)} (d/d𝐰 ηn)
>
>
>
> = Σn=1:N (1/s) {tn-yn)} (d/d𝐰 ηn)
>
>
>
> = Σn=1:N (1/s) {tn-yn)} (dηn/dyn) (dyn/dan) (dan/d𝐰)
>
>
>
> = Σn=1:N (1/s) {tn-yn)} (dηn/dyn) (dyn/dan) ∇an
>
>
>
> Vì ở trên khi ta có y = E\[T\] = - s d/dη ln g(η) là hàm của η, thì ngược lại η cũng là hàm của y, gọi η = ψ(y), nên dη/dy = ψ'(y)
>
>
>
> Và y = f(a) nên dy/da = f'(a)
>
>
>
> Và a = 𝐰ᵀΦ nên ∇a = Φ
>
>
>
> ... = Σn=1:N (1/s) {tn-yn)} ψ'(yn) f'(an) Φn → 4.122
>
>
>
> ---
>
>
>
> Cuối cùng, đại khái là nếu ta chọn f, activation function sao cho f là hàm nghịch của ψ
>
>
>
> f⁻¹(y) = ψ(y)
>
>
>
> nên f(ψ(y)) = f(f⁻¹(y)) = y
>
>
>
> ⇒ d/dy \[f(ψ(y))\] = 1
>
>
>
> ⇔ \[d/dψ f(ψ)\] . d/dy ψ(y) = 1
>
>
>
> ⇔ f'(ψ) ψ'(y) = 1
>
>
>
> Bên cạnh đó
>
>
>
> Và y = f(a) ⇒ a = f⁻¹(y) = ψ(y)
>
>
>
> ⇒ f'(ψ) = f'(a)
>
>
>
> Vậy ta có  f'(a) ψ'(y) = 1
>
>
>
> ---
>
>
>
> Thay vào 4.122:
>
>
>
> ∇ ln likelihood
>
>
>
> = Σn=1:N (1/s) {tn-yn)} ψ'(y) f'(an) Φ
>
>
>
> = Σn=1:N (1/s) {tn-yn)} × 1 × Φn 
>
>
>
> = (1/s) Σn=1:N (tn-yn) Φn 
>
>
>
> Nên với việc ta đặt error function E(𝐰) = - ln likelihood
>
>
>
> ta có ∇E(𝐰) = -(1/s) Σn=1:N (tn-yn) Φn 
>
>
>
> = (1/s) Σn=1:N (yn-tn) Φn 
>
>
>
> (trong sách ghi là ∇ ln E(𝐰), là có lẽ là lỗi nhỏ, vì đã đặt E(𝐰) là ln likelihood rồi)
>
>
>
> Như vậy đã chỉ ra rằng, đúng là với giả định Tn|𝐱n \~ exponential family f(tn|ηn, s) với n = 1,2... N và dùng activation function là hàm số có tính chất đặc biệt nói trên thì gradient quả thật có dạng tổng của các feature Φn với hệ số là sai số tn-yn
>
>
>
>
>
> ---
>
>
>
> Như vậy, có thể thấy với Gaussian (linear regression Gaussian noise, s chính là 1/β)
>
>
>
> với logistic model, s = 1

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=K9QxrW2g1z4)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã giải thích và tự thực hiện từng bước đạo hàm theo quy tắc chuỗi (chain rule), làm rõ bản chất việc tối ưu theo w thay vì η, và chứng minh trọn vẹn dạng rút gọn của gradient khi dùng canonical link function.
>
> **✓ Strengths**
> - Giải thích rất rõ động cơ mô hình hóa: tại sao trong Machine Learning ta tham số hóa η theo w (thông qua link/activation function) để phục vụ bài toán dự đoán (prediction) thay vì chỉ ước lượng điểm η.
> - Tự triển khai tường minh từng bước chain rule từ L(η, s) qua y, a tới w mà không chỉ chép lại công thức trong sách.
> - Chứng minh chặt chẽ điều kiện f'(a)ψ'(y) = 1 từ quan hệ hàm ngược f⁻¹(y) = ψ(y) (canonical link function).
> - Nhận diện chính xác dạng hàm lỗi E(w) = -ln p(t|w, s) để dẫn ra gradient có dạng chuẩn 'sai số × feature vector'.
>
> **💡 Deeper notes**
> - Trong sách PRML công thức (4.124) có một lỗi in ấn nhỏ (typo) ghi là '∇ ln E(w)', bạn đã nhận biết đúng bản chất cần tính là '∇ E(w)' với E(w) là negative log-likelihood.
> - Hàm liên kết thỏa mãn f⁻¹(y) = ψ(y) (tức a = η) được gọi là canonical link function (hàm liên kết chính tắc) trong lý thuyết GLM (Generalized Linear Models).

<br>


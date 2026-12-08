# 5.6. Mixture Density Networks

📊 **Progress:** `7` Notes | `23` Screenshots | `7` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**7 note · 4 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Inverse problems and multimodality** · Bài toán nghịch đảo và tính đa đỉnh | |
| 1 | [Inverse problems — motivation: failure of Gaussian assumption in kinematics](#node-tcyi0xm)<br><sub>Bài toán nghịch đảo — động lực: hạn chế của giả định Gauss trong động học robot</sub> | [▶ Video 1](https://www.youtube.com/watch?v=aq29nFWtdRM)<br><sub>Mixture Density Network</sub> |
| 2 | [Inverse problems — example: toy problem failure with sum-of-squares error](#node-10j4wrm)<br><sub>Bài toán nghịch đảo — ví dụ: bài toán đồ chơi thất bại khi dùng tổng bình phương sai số</sub> |  |
| | **Mixture density networks** · Mạng mật độ hỗn hợp | |
| 3 | [Mixture density networks — definition: conditional Gaussian mixture model](#node-nyelv0g)<br><sub>Mạng mật độ hỗn hợp — định nghĩa: mô hình hỗn hợp Gauss có điều kiện</sub> |  |
| 4 | [Mixture density networks — parameterisation: network output activation functions](#node-pcjdr1s)<br><sub>Mạng mật độ hỗn hợp — tham số hóa: các hàm kích hoạt đầu ra của mạng</sub> |  |
| 5 | [Mixture density networks — training: negative log-likelihood error function](#node-zbmbv9s)<br><sub>Mạng mật độ hỗn hợp — huấn luyện: hàm lỗi log-likelihood âm</sub> | [▶ Video 2](https://www.youtube.com/watch?v=XF-PenyJ0TA)<br><sub>Làm sao tính đạo hàm hàm lỗi trong MDN? (part 1)</sub> |
| | **Figure 5.21 — Mixture density network toy problem** · Hình 5.21 — Mạng mật độ hỗn hợp trên bài toán đồ chơi | |
| 6 | [Figure 5.21 — example: learned parameters and conditional distribution](#node-v8o17zn)<br><sub>Hình 5.21 — ví dụ: các tham số học được và phân phối điều kiện</sub> | [▶ Video 3](https://www.youtube.com/watch?v=r-wInH289Eg)<br><sub>How Do MDN Mixing Coefficients and Means Fit Multimodal Data?</sub> |
| | **Equation (5.158) — Conditional statistics of MDN** · Công thức (5.158) — Thống kê có điều kiện của MDN | |
| 7 | [Equation (5.158) — derivation: conditional mean of the mixture](#node-rxlmtq8)<br><sub>Công thức (5.158) — chứng minh: kỳ vọng có điều kiện của phân phối hỗn hợp</sub> | [▶ Video 4](https://www.youtube.com/watch?v=kpRtOrq1TBo)<br><sub>Làm sao tính phương sai có điều kiện s²(x) trong MDN?</sub> |

---

<a id="node-kbkpaxw"></a>

<br>

<a id="node-tcyi0xm"></a>

## Inverse problems — motivation: failure of Gaussian assumption in kinematics
<sub>Bài toán nghịch đảo — động lực: hạn chế của giả định Gauss trong động học robot</sub>

> ▶ **Video 1/4** bắt đầu ở note này (note 1/7) · [Video 2 ↓](#node-zbmbv9s) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/q5es2279cdp.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4bthy33n3uf.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là tác gỉa nói mục tiêu của supervised learning là mô hình hóa một phân phối điều kiện p(𝐭|𝐱), trong đó, với nhiều bài toán hồi quy đơn giản ta chọn phân phối này là Normal. Tuy nhiên nhiều bài toán học máy thực tế thì thương lại có phân phối hoàn toàn không phải là Gaussian.
>
>
>
> Lấy ví dụ trong bài toán gọi là inverse problem, nơi phân phối có thể là đa đỉnh multi modal, thì khi đó nếu dùng giả định normal thì kết quả sẽ tệ.
>
>
>
> Ví dụ cụ thể là bài toán inverse trong robot, bài toán thuận (forward) là tìm ra vị trí của effector dựa trên góc khớp, thì bài toán này có nghiệm duy nhất (ý nói, với một giá trị của góc khớp thì chỉ có thể có một vị trí của effector.
>
>
>
> Nhưng thường ta lại cần tìm giá trị của góc khớp để có được vị trí của effector kia, đây là inverse problem, và cái này thì lại thường có nhiều nghiệm. Lấy ví dụ hình 5.18, để có vị trí effector, thể hiện bởi tọa độ (x1,x2) như hình bên phải thì có thể có 2 solution.
>
>
>
> Hoặc là ví dụ khác, trong y khoa đi, bài toán thuận là: dựa trên bộ triệu chứng, dự đoán có bệnh hay không. Thì bài toán ngược là, dựa vào việc có bệnh hay không, dự đoán sự hiện diện của triệu chứng hay không. Vậy thì việc có bệnh có thể dẫn tới có nhiều combo triệu chứng khác nhau chứ không chỉ có một
>
>
>
> Nói chung, nếu bài toán thuận là many-to-one, thì bài toán ngược sẽ là one-to-many, khi đó, nó sẽ có nhiều solution chứ không phải một.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=aq29nFWtdRM)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác ý chính của đoạn trích về hạn chế của giả định Gaussian và nguồn gốc của phân phối đa đỉnh (multimodal) trong các bài toán nghịch đảo (inverse problems).
>
> **✓ Strengths**
> - Nắm rất vững mục tiêu của supervised learning là mô hình hóa phân phối điều kiện p(t|x) và lý do giả định Gaussian bị thất bại khi phân phối có tính chất đa đỉnh (multimodal).
> - Hiểu chính xác sự đối lập giữa forward kinematics (ánh xạ nhiều-một, nghiệm duy nhất) và inverse kinematics (bài toán nghịch đảo dẫn đến đa nghiệm, ví dụ 'elbow up' và 'elbow down').
>
> **💡 Deeper notes**
> - Nếu dùng mô hình hồi quy tiêu chuẩn với giả định Gaussian (tương đương tối thiểu hóa sai số bình phương), dự đoán sẽ là kỳ vọng có điều kiện E[t|x], tức là giá trị trung bình nằm giữa hai mode (nghiệm), dẫn đến một cấu hình góc khớp hoàn toàn không chạm tới được điểm đích mong muốn.

<br>

<a id="node-10j4wrm"></a>

### Inverse problems — example: toy problem failure with sum-of-squares error
<sub>Bài toán nghịch đảo — ví dụ: bài toán đồ chơi thất bại khi dùng tổng bình phương sai số</sub>

<p align="center"><kbd><img src="assets/sbydp3ehlq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3nmxpuebt3r.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bkmx3ee3c4o.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là tác giả nói rằng, thực tế, trong nhiều bài toán học máy, sự hiện diện của multimodality là ít rõ ràng. Ở đây, ta sẽ xét bài toán đồ chơi trong đó ta dễ dàng thấy yếu tô mutimodality.
>
>
>
> Cho dữ liệu được tạo ra như sau: sampling x từ uniform(0,1) để có bộ {x1,x2,...} sau đó, tính tn = xn + 0.3 sin(2πxn), và add thêm noise \~ unif(-0.1, 0.1).
>
>
>
> Sau đó, với data đó, ta thiết lập data cho inverse problem bằng cách đổi vai của x và t.
>
>
>
> Kết qủa hình 5.19 cho thấy train 2 layer neural net với 1 output linearity, dùng SSE, fit tốt với forward problem nhưng fit tệ với inverse problem.
>
>
>
> Mà như đã biết train với SSE loss tương đương tìm MLE với giả định Ti \~ conditional normal 𝒩(y(xi, 𝐰), 1/β).
>
>
>
> Như vậy cho thấy, việc không fit tốt với inverse model cho thấy khi giả định normal cho bài toán ngược, tức giả định Ti \~ conditional normal 𝒩(y(xi, 𝐰), 1/β), kết quả sẽ tệ.
>
>
>
> Khi ta tạo data kiểu đó (sampling x \~ unif(0,1), t = f(x) + ε với ε \~ unif(-0.1, 0.1)), có thể thấy, với mỗi x, ta sẽ có thể có nhiều t khác nhau, (do f(x) + ε với ε sampling từ ε \~ unif(-0.1, 0.1)), nhưng phân phối của t vẫn có thể thấy là đơn đỉnh (quanh tâm tại f(x)):
>
>
>
> Còn khi đổi vai, x cho t, tại một lát cắt x=x0 ví dụ 0.5, có thể thấy t tuân theo phân phối đa đỉnh.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác nội dung từ sách: cách thiết lập bài toán ngược, lý do SSE tương đương với giả định phân phối Gaussian đơn đỉnh, và nguyên nhân mô hình thất bại khi phân phối điều kiện $p(t|x)$ trở thành đa đỉnh (multimodal).
>
> **✓ Strengths**
> - Tóm tắt chính xác quy trình sinh dữ liệu cho cả bài toán thuận (forward) và bài toán ngược (inverse).
> - Hiểu rõ bản chất toán học: hàm mất mát SSE tương ứng với MLE dưới giả định phân phối chuẩn đơn đỉnh cho biến mục tiêu.
> - Giải thích trực quan và chính xác lý do tại sao lát cắt tại $x=0.5$ của bài toán ngược lại dẫn đến phân phối đa đỉnh, khiến mạng nơ-ron học theo SSE chỉ dự đoán được giá trị trung bình ở khoảng giữa các đỉnh.
>
> **💡 Deeper notes**
> - Dù nhiễu ban đầu sinh ra là Uniform $[-0.1, 0.1]$ chứ không phải Gaussian, mô hình giả định Gaussian vẫn fit tốt bài toán thuận vì phân phối điều kiện thực chất vẫn là đơn đỉnh (unimodal). Ở bài toán ngược, giá trị kỳ vọng có điều kiện $\mathbb{E}[t|x]$ rơi vào khoảng giữa các nhánh (vùng có rất ít hoặc không có dữ liệu), dẫn đến dự đoán cực kỳ kém.

<br>

<a id="node-nyelv0g"></a>

#### Mixture density networks — definition: conditional Gaussian mixture model
<sub>Mạng mật độ hỗn hợp — định nghĩa: mô hình hỗn hợp Gauss có điều kiện</sub>

<p align="center"><kbd><img src="assets/qyzqsgw20kh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đại khái là vầy, để khắc phục nhược điểm khi mà giả định Gaussian sẽ cho ra mô hình tệ khi distribution thật sự là đa đỉnh, người ta dùng framework sau:
>
>
>
> (Tức là thay vì giả định T \~ 𝒩ormal: tức p(𝐭|𝐱) = 𝒩(𝐭|𝛍(x), 𝚺(𝐱) )
>
>
>
> thì ta sẽ giả định:
>
>
>
> T \~ p(𝐭|𝐱) = Σk πk(𝐱) 𝒩(𝐭| 𝛍k(𝐱), σk²(𝐱) 𝐈)
>
>
>
> Trong đó 𝛍k(𝐱), σk²(𝐱), πk(𝐱) đều là hàm biểu diễn bởi neural network.
>
>
>
> Khi đó, nếu neural net đủ flexible, ta có thể mô hình tốt bất kì một conditional distribution nào (kể cả đa định hay đơn đỉnh), nếu T là biến binary ta thay Normal bằng Bernouly
>
>
>
> T \~ p(t|𝐱) = Σk πk(𝐱) Bern(t| μk(𝐱))
>
>
>
> Và có thể hiểu rằng: với neural network regression, ta đang giả định T\~ 𝒩(μ(𝐱), 1/β), với μ(𝐱) = y(𝐰, 𝐱) là function biểu diễn bởi network. thì dĩ nhiên ta cũng đang cho neural học ra mean (E\[T|𝐱\]) phân phối conditional normal T\~ 𝒩(μ(𝐱), 1/β).
>
>
>
> Tương tự, với bài toán phân loại, neural network logistic regression, ta đang giả định T \~ Bern(p(𝐱)), ta cũng đang cho neural net học ra mean của T (E\[T|𝐱\])
>
>
>
> Còn bây giờ, ta giả định T \~ Σk πk(𝐱) 𝒩(𝐭| 𝛍k(𝐱), σk²(𝐱) 𝐈)
>
>
>
> neural net sẽ học ra mean, covariance của mỗi normal (gọi là component densities coefficient) và tham số πk (mixing coefficients)
>
>
>
> ---
>
>
>
> Đoạn dưới đại khái là vầy: Trong framework (1), ta dùng σk²(𝐱) 𝐈, chính là đang "nói / giả định" rằng trong mỗi Gaussian thì phương sai của mỗi biến Ti trong vector 𝐓 đều như nhau, và Ti independent (normal variable mà uncorrelate thì independent)
>
>
>
> Nhưng nếu thích, có thể dùng 𝚺k(𝐱), có điều vì ràng buộc covariance matrix phải đối xứng và xác định dương nên ta có thể dùng tính chất: nếu 𝐀 positive definite, 𝐀 luôn có thể factor thành 𝐋k𝐋kᵀ, từ đó, có thể cho output của network là 𝐋k.
>
>
>
> Cuối cùng, ông nói dù rằng ta dùng σk²(𝐱) 𝐈, nhưng vì cái này nằm trong mixture model, nên thật ra ta không đang giả định Ti độc lập

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và sâu bản chất của Mixture Density Network (MDN), từ việc liên hệ với hồi quy thông thường đến ý nghĩa của ma trận hiệp phương sai đẳng hướng (isotropic) và phân tích Cholesky.
>
> **✓ Strengths**
> - Liên hệ rất tốt giữa MDN và mô hình hồi quy/phân loại nơ-ron tiêu chuẩn (vốn chỉ học kỳ vọng có điều kiện E[T|x]).
> - Giải thích chính xác lý do dùng phân tích Cholesky (LL^T) để đảm bảo ma trận hiệp phương sai luôn đối xứng và xác định dương khi tổng quát hóa.
> - Hiểu đúng điểm mấu chốt ở câu cuối: dù từng thành phần Gaussian là đẳng hướng (isotropic), tổng thể phân phối hỗn hợp p(t|x) vẫn mô hình hóa được sự phụ thuộc giữa các thành phần của t (không bị phân rã/độc lập).
>
> **💡 Deeper notes**
> - Mô hình này là mô hình 'heteroscedastic' (phương sai phụ thuộc vào x) vì sigma_k^2(x) là hàm của đầu vào x, khác với mô hình homoscedastic có phương sai cố định.
> - Để đảm bảo ma trận tích LL^T thực sự xác định dương (thay vì chỉ nửa xác định dương), các phần tử trên đường chéo chính của ma trận tam giác dưới L cần phải được ràng buộc nghiêm ngặt dương (thường áp dụng hàm exp cho đầu ra mạng nơ-ron tại các vị trí đường chéo).

<br>

<a id="node-pcjdr1s"></a>

##### Mixture density networks — parameterisation: network output activation functions
<sub>Mạng mật độ hỗn hợp — tham số hóa: các hàm kích hoạt đầu ra của mạng</sub>

<p align="center"><kbd><img src="assets/562lacjqsse.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/b2q8rhicofl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/t33h7bfy49.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0ju1hb3acbkh.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/dgkuktntoqf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/19tim0pvbd5.png" width="80%"></kbd></p>

> [!NOTE]
> Không có gì khó hiểu, với việc đã hiểu các tham số của mixture distribution sẽ được biểu diễn bởi neural network thì ví dụ với mixture model có K component, 𝐭 là vector L chiều, ta sẽ có output của neural net với số lượng và output function như sau:
>
>
>
> L × K output với identity activation function để biễu diễn các component của 𝛍1,...𝛍K: μkj(𝐱) = aμ\_kj
>
>
>
> K output cho K mixing coefficient π1,...πK. vì ràng buộc πk ≥ 0 và Σk πk = 1 nên ta sẽ dùng output activation function là softmax (để sau lớp softmax sẽ ra dạng phân phối xác suất: (π1,...πK) = sofmax(aπ\_1, ...aπ\_K))
>
>
>
> K output cho K variance σ1², ...σK². Và vì ràng buộc &gt; 0 nên output function là exp(aσ\_k)
>
>
>
> Vậy số output là K + K + KL = (L+2)K
>
>
>
> (Chú ý, sách in sai, xem bản errata)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác và rõ ràng về cấu trúc đầu ra cũng như các hàm kích hoạt tương ứng trong Mixture Density Network, đồng thời phát hiện chính xác lỗi in sai của sách giáo khoa.
>
> **✓ Strengths**
> - Hiểu chính xác vai trò và cách lựa chọn hàm kích hoạt phù hợp cho từng loại tham số dựa trên ràng buộc của chúng (softmax cho mixing coefficients, exponential cho độ rộng hạt nhân, identity cho kì vọng).
> - Tính đúng tổng số lượng output của mạng là $(L+2)K$ và nhận diện đúng lỗi typo trong sách gốc.
>
> **💡 Deeper notes**
> - Trong công thức (5.151) của sách, đầu ra qua hàm $\exp(a_k^\sigma)$ thực chất biểu diễn độ lệch chuẩn/độ rộng hạt nhân $\sigma_k(\mathbf{x})$ thay vì phương sai $\sigma_k^2(\mathbf{x})$, tuy nhiên về mặt bản chất phương sai vẫn luôn đảm bảo dương $(\sigma_k^2 > 0)$ và số lượng tham số cần dự đoán không đổi.

<br>

<a id="node-zbmbv9s"></a>

###### Mixture density networks — training: negative log-likelihood error function
<sub>Mạng mật độ hỗn hợp — huấn luyện: hàm lỗi log-likelihood âm</sub>

> ▶ **Video 2/4** bắt đầu ở note này (note 5/7) · [↑ Video 1](#node-tcyi0xm) · [Video 3 ↓](#node-v8o17zn) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/u2l9fiaxrk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4exk0anwtjl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rugm224otr.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xqklpeqq13.png" width="80%"></kbd></p>

> [!NOTE]
> Xây dựng loss (negative log likelihood):
>
>
>
> Nhắc lại giả định: 𝐱1,𝐱2,...là các vector đã biết,
>
>
>
> 𝐭1, 𝐭2 là observed values của 𝐓1, 𝐓2,.., độc lập có:
>
>
>
> 𝐓i \~ p(𝐭i|𝐱i) = Σk πk 𝒩(𝐭| 𝛍k, σk² 𝐈)
>
>
>
> Joint pdf của 𝐓1, 𝐓2,..., do tính độc lập:
>
>
>
> p(𝐭1, 𝐭2,...𝐭n|𝐱1, 𝐱2..) = Πi=1:N {Σk πk 𝒩(𝐭i| 𝛍k, σk² 𝐈)}
>
>
>
>  Likelihood:
>
>
>
> L(𝐰|𝐭1,𝐭2..,𝐱1,𝐱2,...) = joint pdf tại observed data
>
>
>
> = Πi=1:N {Σk πk 𝒩(𝐭i| 𝛍k, σk² 𝐈)}
>
>
>
> Log likelihood:
>
>
>
> ln Πi=1:N {Σk πk 𝒩(𝐭i| 𝛍k, σk² 𝐈)}
>
>
>
> = Σi ln {Σk πk 𝒩(𝐭i| 𝛍k, σk² 𝐈)}
>
>
>
> Loss = negative log likelihood
>
>
>
> E = -Σi ln {Σk πk 𝒩(𝐭i| 𝛍k, σk² 𝐈)}
>
>
>
> ghi rõ là hàm theo 𝐰.
>
>
>
> E(𝐰) = - Σn ln {Σk πk(𝐱n, 𝐰) 𝒩(𝐭n| 𝛍k(𝐱n, 𝐰), σk²(𝐱n, 𝐰) 𝐈)}
>
>
>
> En = - ln {Σk πk(𝐱n, 𝐰) 𝒩(𝐭n| 𝛍k(𝐱n, 𝐰), σk²(𝐱n, 𝐰) 𝐈)}
>
>
>
> ghi gọn = - ln {Σk πk 𝒩nk}
>
>
>
> ---
>
>
>
> Chuẩn bị nhanh đaọ hàm hàm softmax:
>
>
>
> fk = softmax(a1,a2,....) = exp(ak) / Σj exp(aj)
>
>
>
> ∂/∂ai fk, ∂fk/∂ai
>
>
>
> i khác k: ∂/∂ai fk = ∂/∂ai \[exp(ak) / Σj exp(aj)\] = exp(ak) ∂/∂ai \[1/ Σj exp(aj)\]
>
>
>
> = exp(ak) ∂/∂\[Σj exp(aj)\] \[1/ Σj exp(aj)\] . ∂/∂ai Σj exp(aj)
>
>
>
> = exp(ak) \[-1/ \[Σj exp(aj)\]² . ∂/∂ai exp(ai)
>
>
>
> = exp(ak) \[-1/ \[Σj exp(aj)\]² exp(ai)
>
>
>
> = -exp(ak)exp(ai) / \[Σj exp(aj)\]²
>
>
>
> = exp(ak) 0 / \[Σj exp(aj)\]² - exp(ak)exp(ai) / \[Σj exp(aj)\]²
>
>
>
> = \[exp(ak)\[0 - exp(ai)\] / \[Σj exp(aj)\]²
>
>
>
> i = k: ∂/∂ai fk = ∂/∂ak \[exp(ak) / Σj exp(aj)\]
>
>
>
> = {∂/∂ak \[exp(ak)\] Σj exp(aj) - exp(ak) ∂/∂ak Σj exp(aj)} / \[Σj exp(aj)\]²
>
>
>
> = {exp(ak) Σj exp(aj) - exp(ak) exp(ak)} / \[Σj exp(aj)\]²
>
>
>
> = exp(ak) \[Σj exp(aj) - exp(ak)\] / \[Σj exp(aj)\]²
>
>
>
> i ≠ k: = exp(ak) \[δki Σj exp(aj) - exp(ai)\] / \[Σj exp(aj)\]²
>
>
>
> i = k: = exp(ak) \[δki Σj exp(aj) - exp(ai)\] / \[Σj exp(aj)\]²
>
>
>
> Gom hai case lại: ∂fk/∂ai = exp(ak) \[δki Σj exp(aj) - exp(ai)\] / \[Σj exp(aj)\]²
>
>
>
> Vậy áp dụng cho πk = softmax(aπ1,aπ2,....)
>
>
>
> ∂πk/∂ai = exp(aπk) \[δki Σj exp(aπj) - exp(aπi)\] / \[Σj exp(aπj)\]²
>
>
>
> = \[exp(aπk)/Σj exp(aπj)\] × \[δki Σj exp(aπj) - exp(aπi)\] / Σj exp(aπj)
>
>
>
> = πk × \[δki Σj exp(aπj) - exp(aπi)\] / Σj exp(aπj)
>
>
>
> Viết lại: ∂πk/∂ai = πk × \[δki Σj exp(aπj) - exp(aπi)\] / Σj exp(aπj)
>
>
>
> ---
>
>
>
> Xét ∂En/∂πi = ∂/∂πi (- ln {Σk πk 𝒩nk})
>
>
>
> = - ∂/∂πi (ln {Σk πk 𝒩nk})
>
>
>
> = - \[∂/∂u ln(u)\] . ∂/∂πi (Σk πk 𝒩nk)
>
>
>
> = - (1/u) ∂/∂πi {Σk πk 𝒩nk}
>
>
>
> = - (1/u) ∂/∂πi (πi 𝒩ni)
>
>
>
> = - 𝒩ni / Σk πk 𝒩nk
>
>
>
> ---
>
>
>
> ∂En/∂aπk = Σi {∂En/∂πi . ∂πi/∂aπk}
>
>
>
> = Σi {(-𝒩ni / Σk πk 𝒩nk) . ∂πi/∂aπk}
>
>
>
> thay ∂πi/∂aπk = πi × \[δik Σj exp(aπj) - exp(aπk)\] / Σj exp(aπj)
>
>
>
> .. = Σi {(-𝒩ni / Σk πk 𝒩nk) × πi × \[δik Σj exp(aπj) - exp(aπk)\] / Σj exp(aπj)}
>
>
>
> = -Σi {(πi 𝒩ni / Σk πk 𝒩nk) × \[δik Σj exp(aπj) - exp(aπk)\] / Σj exp(aπj)}
>
>
>
> = -Σi {γi × \[δik Σj exp(aπj) - exp(aπk)\] / Σj exp(aπj)}
>
>
>
> = -Σi {γi × \[δik Σj exp(aπj) - exp(aπk)\]} / Σj exp(aπj)
>
>
>
> = - {γ1 \[δ1k Σj exp(aπj) - exp(aπk)\] + γ2 \[δ2k Σj exp(aπj) - exp(aπk)\] + ...
>
>
>
> \+ γk \[δkk Σj exp(aπj) - exp(aπk)\] + ...} / Σj exp(aπj)
>
>
>
> = - {γ1 \[0 Σj exp(aπj) - exp(aπk)\] + γ2 \[0 Σj exp(aπj) - exp(aπk)\] + ...+ γk \[1 Σj exp(aπj) - exp(aπk)\] + ...} / Σj exp(aπj)
>
>
>
> = - {γ1 \[- exp(aπk)\] + γ2 \[- exp(aπk)\] + ...+ γk \[Σj exp(aπj) - exp(aπk)\] + ...} / Σj exp(aπj)
>
>
>
> = - {γ1 \[- exp(aπk)\] + γ2 \[- exp(aπk)\] + ...+ γk Σj exp(aπj) + γk \[- exp(aπk)\] + ...} / Σj exp(aπj)
>
>
>
> = - {Σs γs \[- exp(aπk)\] + γk Σj exp(aπj) } / Σj exp(aπj)
>
>
>
> = - {- exp(aπk) Σs γs + γk Σj exp(aπj) } / Σj exp(aπj)
>
>
>
> Dùng Σs γs = 1: Tổng xác suất hậu nhiệm = 1
>
>
>
> = - {- exp(aπk) + γk Σj exp(aπj) } / Σj exp(aπj)
>
>
>
> = \[exp(aπk) - γk Σj exp(aπj)\] / Σj exp(aπj)
>
>
>
> = exp(aπk) / Σj exp(aπj) - γk Σj exp(aπj) / Σj exp(aπj)
>
>
>
> = πk - γk
>
>
>
> Vậy đạo hàm ∂En/∂aπk = πk - γk
>
>
>
> ---
>
>
>
> ---
>
>
>
> Tính đạo hàm riêng đối với aμ\_kl:
>
>
>
> Viết lại En: En = - ln {Σk πk(𝐱n, 𝐰) 𝒩(𝐭n| 𝛍k(𝐱n, 𝐰), σk²(𝐱n, 𝐰) 𝐈)}
>
>
>
> ghi gọn = - ln {Σk πk 𝒩nk}
>
>
>
> ∂/∂aμ\_kl En = ∂/∂aμ\_kl \[- ln {Σk' πk' 𝒩nk'}\]
>
>
>
> = - ∂/∂\[{Σk' πk' 𝒩nk'}\] \[ln {Σk' πk' 𝒩nk'}\] {∂/∂aμ\_kl Σk' πk' 𝒩nk'}
>
>
>
> = - (1/Σk' πk' 𝒩nk') {∂/∂aμ\_kl Σk' πk' 𝒩nk'} (1)
>
>
>
> Xét ∂/∂aμ\_kl Σk' πk' 𝒩nk':
>
>
>
> = Σk' πk' ∂/∂aμ\_kl 𝒩nk'
>
>
>
> = π1 ∂/∂aμ\_kl 𝒩n1 + π2 ∂/∂aμ\_kl 𝒩n2 + .... + πk ∂/∂aμ\_kl 𝒩nk + ....
>
>
>
> = πk ∂/∂aμ\_kl 𝒩nk
>
>
>
> = πk ∂/∂aμ\_kl 𝒩(𝐭n| 𝛍k(𝐱n, 𝐰), σk²(𝐱n, 𝐰) 𝐈)
>
>
>
> Công thức 𝒩(𝐭|𝛍, 𝚺): c |𝚺|^(-1/2) exp\[(-1/2)(𝐭 - 𝛍)ᵀ 𝚺⁻¹(𝐭-𝛍)\]
>
>
>
> = πk ∂/∂aμ\_kl {c exp\[-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)\]}
>
>
>
> = πk c ∂/∂aμ\_kl {exp\[-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)\]}
>
>
>
> = πk c exp\[-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)\] × ∂/∂aμ\_kl {-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)}
>
>
>
> = πk 𝒩nk ∂/∂aμ\_kl {-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)}
>
>
>
> = πk 𝒩nk ∂/∂aμ\_kl {-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)}
>
>
>
> = πk 𝒩nk (-1/2σk²) ∂/∂aμ\_kl \[(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]
>
>
>
> = πk 𝒩nk (-1/2σk²) ∂/∂aμ\_kl \[(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]
>
>
>
> = πk 𝒩nk (-1/2σk²) ∂/∂aμ\_kl \[Σj (𝐭nj-𝛍kj)²\]
>
>
>
> = πk 𝒩nk (-1/2σk²) ∂/∂aμ\_kl \[(𝐭n1-𝛍k1)² + (𝐭n2-𝛍k2)² + ...+ (𝐭nl-𝛍kl)² + ...\]
>
>
>
> = πk 𝒩nk (-1/2σk²) ∂/∂aμ\_kl (𝐭nl-𝛍kl)²
>
>
>
> = πk 𝒩nk (-1/2σk²) 2(𝐭nl-𝛍kl) ∂/∂aμ\_kl (𝐭nl-𝛍kl)
>
>
>
> = πk 𝒩nk (-1/2σk²) 2(𝐭nl-𝛍kl) (-1) ∂/∂aμ\_kl (𝛍kl)
>
>
>
> = πk 𝒩nk (-1/2σk²) 2(𝐭nl-𝛍kl) (-1) (Do μkj(𝐱) = aμ\_kj)
>
>
>
> = πk 𝒩nk (1/σk²) (𝐭nl-𝛍kl)
>
>
>
> Vậy lắp vào (1) ta có:
>
>
>
> ∂/∂aμ\_kl En = - (1/Σk' πk' 𝒩nk') {πk 𝒩nk (1/σk²) (𝐭nl-𝛍kl) }
>
>
>
> = - ((πk 𝒩nk) / Σk' πk' 𝒩nk') (𝐭nl-𝛍kl)/σk²
>
>
>
> = - γk (𝐭nl - 𝛍kl) / σk²
>
>
>
> = γk (𝛍kl - 𝐭nl) / σk² → 5.156
>
>
>
> ---
>
>
>
> ---
>
>
>
> Tính đạo hàm theo aσk:
>
>
>
> Viết lại En: En = - ln {Σk πk(𝐱n, 𝐰) 𝒩(𝐭n| 𝛍k(𝐱n, 𝐰), σk²(𝐱n, 𝐰) 𝐈)} ghi gọn = - ln {Σk πk 𝒩nk}
>
>
>
> ∂/∂aσ\_k En = ∂/∂aσ\_k \[- ln {Σk' πk' 𝒩nk'}\]
>
>
>
> = - ∂/∂\[{Σk' πk' 𝒩nk'}\] \[ln {Σk' πk' 𝒩nk'}\] {∂/∂aσ\_k Σk' πk' 𝒩nk'}
>
>
>
> = - (1/Σk' πk' 𝒩nk') {∂/∂aσ\_k Σk' πk' 𝒩nk'} (2)
>
>
>
> Xét ∂/∂aσ\_k Σk' πk' 𝒩nk':
>
>
>
> = Σk' πk' ∂/∂aσ\_k 𝒩nk'
>
>
>
> = πk ∂/∂aσ\_k 𝒩nk 
>
>
>
> = πk ∂/∂aσ\_k \[c/√(det \[σk² 𝐈\]) exp\[-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)\]
>
>
>
> = πk c ∂/∂aσ\_k {\[1/√(det \[σk² 𝐈\]) exp\[-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)\]}
>
>
>
> Xét det \[σk² 𝐈\]: det của diagonal matrix = tích đường chéo entries, nên cái này = \[σk²\]^L
>
>
>
> ⇒ 1/√(det \[σk² 𝐈\] = {\[σk²\]^L}^-(1/2) = \[σk²\]^(-L/2)
>
>
>
> .. = πk c ∂/∂aσ\_k {\[σk²\]^(-L/2) exp\[-(1/2)(𝐭n-𝛍k)ᵀ\[σk²𝐈\]⁻¹(𝐭n-𝛍k)\]}
>
>
>
> = πk c ∂/∂aσ\_k {\[σk²\]^(-D/2) exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]}
>
>
>
> ---
>
>
>
> Xét ∂/∂aσ\_k {\[σk²\]^(-D/2) exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]}:
>
>
>
> Dùng product rule:
>
>
>
> = ∂/∂aσ\_k {\[σk²\]^(-D/2)} × exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]}
>
>
>
> \+ \[σk²\]^(-D/2) × ∂/∂aσ\_k exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]}
>
>
>
> Xét ∂/∂aσ\_k {\[σk²\]^(-D/2)}
>
>
>
> = ∂/∂aσ\_k {σk^(-D)}
>
>
>
> = ∂/∂σk {σk^(-D)} . ∂/∂aσ\_k {σk}
>
>
>
> = (-D) σk^(-D-1) . ∂/∂aσ\_k {exp(aσ\_k)}
>
>
>
> = -D σk^(-D-1) exp(aσ\_k)
>
>
>
> ⇒ hạng tử 1: = -D σk^(-D-1) exp(aσ\_k) exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]}
>
>
>
> = -D σk^(-D-1) exp(aσ\_k) exp\[-(1/2σk²)||𝐭n-𝛍k||²}
>
>
>
> = -D σk^(-D-1) σk exp\[-(1/2σk²)||𝐭n-𝛍k||²}
>
>
>
> = -D σk^(-D) exp\[-(1/2σk²)||𝐭n-𝛍k||²}
>
>
>
> ---
>
>
>
> Xét ∂/∂aσ\_k exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]} của hạng tử thứ 2:
>
>
>
> = exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]} ∂/∂aσ\_k \[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]
>
>
>
> Xét ∂/∂aσ\_k \[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]
>
>
>
> = -(1/2)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k) ∂/∂aσ\_k (1/σk²)
>
>
>
> = -(1/2)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k) . ∂/∂σk (1/σk²) . ∂/∂aσ\_k (σk)
>
>
>
> = -(1/2)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k) (-2/σk³) ∂/∂aσ\_k (exp(aσ\_k))
>
>
>
> = -(1/2)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k) (-2/σk³) exp(aσ\_k) 
>
>
>
> = (𝐭n-𝛍k)ᵀ(𝐭n-𝛍k) (1/σk³) exp(aσ\_k) 
>
>
>
> = (𝐭n-𝛍k)ᵀ(𝐭n-𝛍k) (1/σk³) σk
>
>
>
> = (𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)/σk²) 
>
>
>
> ⇒ hạng tử 2 = \[σk²\]^(-L/2) × exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]} × (𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)/σk²)
>
>
>
> = \[σk²\]^(-L/2) × exp\[-(1/2σk²)(𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)\]} × (𝐭n-𝛍k)ᵀ(𝐭n-𝛍k)/σk²)
>
>
>
> = \[σk^(-L)\] × exp\[-(1/2σk²)||𝐭n-𝛍k||²\] × ||𝐭n-𝛍k||²/σk²
>
>
>
> = \[σk^(-L-2)\] × exp\[-(1/2σk²)||𝐭n-𝛍k||²\] × ||𝐭n-𝛍k||²
>
>
>
> Gộp hai hạng tử
>
>
>
> \-L σk^(-L) exp\[-(1/2σk²)||𝐭n-𝛍k||²} + \[σk^(-L-2)\] × exp\[-(1/2σk²)||𝐭n-𝛍k||²\] × ||𝐭n-𝛍k||²
>
>
>
> \-L σk^(-L) exp\[-(1/2σk²)||𝐭n-𝛍k||²} + σk^(-L) σk^(-2) × exp\[-(1/2σk²)||𝐭n-𝛍k||²\] × ||𝐭n-𝛍k||²
>
>
>
> = σk^(-L) exp\[-(1/2σk²)||𝐭n-𝛍k||²} \[-L + σk^(-2) ||𝐭n-𝛍k||²\]
>
>
>
> = 1/√(det \[σk² 𝐈\]) exp\[-(1/2σk²)||𝐭n-𝛍k||²} \[-L + ||𝐭n-𝛍k||²/σk²\]
>
>
>
> (1/√(det \[σk² 𝐈\] = \[σk²\]^(-L/2) = σk^(-LD))
>
>
>
> Bổ sung πk c:
>
>
>
> πk c 1/√(det \[σk² 𝐈\]) exp\[-(1/2σk²)||𝐭n-𝛍k||²} \[-L + ||𝐭n-𝛍k||²/σk²\]
>
>
>
> = πk 𝒩nk \[-L + ||𝐭n-𝛍k||²/σk²\]
>
>
>
> Bổ sung - (1/Σk' πk' 𝒩nk')
>
>
>
> \- (1/Σk' πk' 𝒩nk') πk 𝒩nk \[-L + ||𝐭n-𝛍k||²/σk²\]
>
>
>
> = - \[πk 𝒩nk / Σk' πk' 𝒩nk'\] \[-L + ||𝐭n-𝛍k||²/σk²\]
>
>
>
> = - γnk \[||𝐭n-𝛍k||²/σk² - L\]
>
>
>
> = γnk \[L - ||𝐭n-𝛍k||²/σk²\]
>
>
>
> Trong sách in sai, bản errata ghi rõ kết quả là γnk \[L - ||𝐭n-𝛍k||²/σk²\]
>
>
>
> (L hay D cũng được, là số chiều vector 𝐭)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=XF-PenyJ0TA)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã tự tay đạo hàm chi tiết, chặt chẽ từng bước cho cả ba nhóm đầu ra (mixing coefficients, means, variances) và nhận diện chính xác lỗi sai trong sách giáo trình cùng bản errata.
>
> **✓ Strengths**
> - Thiết lập bài toán và hàm loss từ nguyên lý Maximum Likelihood / NLL rất rõ ràng, chuẩn xác.
> - Đạo hàm Softmax và áp dụng quy tắc chuỗi cho hệ số trộn πk được biến đổi từng bước cực kỳ tỉ mỉ và chính xác.
> - Đạo hàm cho mean và variance được khai triển mạch lạc với giả định kích hoạt đúng (đặc biệt là liên kết σk = exp(a_k^σ)), chỉ ra đúng lỗi in sai của sách PRML ở công thức (5.157).
>
> **💡 Deeper notes**
> - Trong công thức errata, Bishop dùng ký hiệu L là số chiều của vector đích t (tương đương với D trong bài viết của bạn).
> - Đối với thành phần mean, bạn ngầm định hàm kích hoạt tuyến tính a_μ = μ (identity activation), đây là quy ước chuẩn trong MDN cho vector trung bình.

**🔗 See also:** [Multivariate Gaussian — derivation from standard normal vector](./124_the_gaussian_distribution.md#node-40ke7sj)

<br>

<a id="node-v8o17zn"></a>

###### Figure 5.21 — example: learned parameters and conditional distribution
<sub>Hình 5.21 — ví dụ: các tham số học được và phân phối điều kiện</sub>

> ▶ **Video 3/4** bắt đầu ở note này (note 6/7) · [↑ Video 2](#node-zbmbv9s) · [Video 4 ↓](#node-rxlmtq8) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/aoe75xjwyrf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/l6iogvlkyx.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/hq5t8poeez.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vmbdfdlpo2a.png" width="80%"></kbd></p>

> [!NOTE]
> Minh họa kết quả của việc neural net học cách biểu diễn các hàm tham số πk(x), μk(x), σk²(x).
>
>
>
> Hiểu đại ý như sau:
>
>
>
> Hình (a) cho thấy π1(x), π2(x), π3(x) và (b) là μ1(x), μ2(x), μ3(x).
>
>
>
> còn hình (c) là conditional probability. Hình dung thế này, cắt lát cắt tại x = 0.1. Ta vẽ p(t|x=0,1). Khi đó, đồ thị nếu vẽ thêm 1 trục cho p thì thành quả chuông còn không thì là 1 dải màu xanh hai đầu, chuyển cam thành đỏ khi vào trong. Ghép vô số lắt cắt lại ta sẽ có hình c (với x khác nhau, ví dụ như khi vô giữa, sẽ xuất hiện 3 quả chuông / dải màu)
>
>
>
> Thế thì hình a cho thấy khi x nhỏ, π1 cao ≈ 1 và π2, 3 ≈ 0 cho ý nghĩa p(t|x nhỏ) chỉ là unimodal - chỉ có 1 chuông, và tâm chuông là tại μ(x), lúc này cũng nhỏ cho thấy cái chuông nằm gần 0
>
>
>
> Khi x tăng dần, π1 giảm dần hai cái kia cao dần, trước hết là π2 (xanh lá). Điều này mang ý nghĩa là p(t|x) bắt đầu có thể là phân phối 2 đỉnh. Và cho đến x đạt mốc xanh lá π1, π2 xem xem, π3 vẫn nhỏ. Khi đó, tương ứng với p(t|x) là phân phối bimodal (2 quả chuông)
>
>
>
> Khi x đạt mốc đỏ, cả 3 π đều lớn, p(t|x) trimodal
>
>
>
> Tương tự, x tới mốc tím, π1 đã nhỏ, π2, π3 lớn, p(t|x) vẫn là bimodal.
>
>
>
> Đến khi x tới mốc cam, p(t|x) quay lại unimodal
>
>
>
> Còn 3 đường của hình (b) như đã nói, là chỉ vị trí của tâm đỉnh: Ví dụ tại x nhỏ (ứng với mốc xanh dương), đường màu xanh dương cho thấy tâm chuông của cái đỉnh này gần 0 và khi x tăng thì tâm này nhích xa ra khỏi 0. Đến mốc xanh lá, khi π2 đủ lớn và xuất hiện thêm quả chuông thứ 2, thì đường xanh lá của hình b cho thấy tâm chuông thứ 2 đâu đó khoảng 0.6
>
>
>
> Cuối cùng là hình d vẽ xấp xỉ vị trí của tâm đỉnh, cơ bản cũng chính là 3 đoạn xanh, xanh lá, đỏ của hình b (lấy đoạn mà tại đó π lớn nhất). Nên khi x từ 0 tăng dần lên, trong giai đoạn trước mốc xanh lá, lúc này π1 lớn nhất, nên dù trong đoạn này khi x gần mốc xanh lá, đã có 2 đỉnh, nhưng ta lấy tâm đỉnh 1 thôi. do đó đoạn đỏ đầu tiên của hình d trùng với đường màu xanh đậm của hình b. 
>
>
>
> Sau đó, khi x từ mốc xanh lá đến mốc tím, π2 lớn nhất, nên ta thấy đoạn đỏ thứ 2 của hình d trùng với đường xanh lá của hình b.
>
>
>
> Tương tự với đoạn cuối.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=r-wInH289Eg)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu bài xuất sắc và trực giác hình học rất sâu sắc về Mixture Density Network (MDN). Bạn đã giải thích cực kỳ chuẩn xác từ cơ chế lát cắt mật độ xác suất đến mối liên hệ giữa các trọng số pha trộn và mode điều kiện xấp xỉ.
>
> **✓ Strengths**
> - Trực quan hóa lát cắt 1D của p(t|x) để giải thích bản đồ đường mức (contour plot) ở hình (c) rất chính xác và dễ hiểu.
> - Liên kết chính xác sự thay đổi của các hệ số π_k(x) theo x với tính chất unimodal, bimodal và trimodal của hàm mật độ mục tiêu.
> - Hiểu đúng bản chất của hình (d): mode điều kiện xấp xỉ được lấy bằng cách chọn kỳ vọng μ_k(x) của thành phần Gaussian có hệ số pha trộn π_k(x) lớn nhất tại mỗi dải x, dẫn đến đồ thị nhảy theo từng đoạn.
>
> **💡 Deeper notes**
> - Về mặt lý thuyết, mode thực sự của tổng các Gaussian p(t|x) = ∑ π_k N(t|μ_k, σ_k²) sẽ bị dịch chuyển nhẹ so với tâm μ_k do ảnh hưởng cộng hưởng của các thành phần lân cận và phương sai σ_k²(x); việc gán trực tiếp mode bằng μ_k của thành phần có π_k lớn nhất chỉ là một phép xấp xỉ (approximation) như Bishop đề cập.

<br>

<a id="node-rxlmtq8"></a>

###### Equation (5.158) — derivation: conditional mean of the mixture
<sub>Công thức (5.158) — chứng minh: kỳ vọng có điều kiện của phân phối hỗn hợp</sub>

> ▶ **Video 4/4** bắt đầu ở note này (note 7/7) · [↑ Video 3](#node-v8o17zn) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/90qs7ey2oik.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/dbyatvfvz3u.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/n6v1acw9rhd.png" width="80%"></kbd></p>

> [!NOTE]
> E\[𝐓|𝐱\], 𝐓 \~ p(𝐭|𝐱) = Σk πk(𝐱) 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈)
>
>
>
> E\[𝐓|𝐱\] = ∫ 𝐭 p(𝐭|𝐱) d𝐭
>
>
>
> =∫ Σk 𝐭 πk(𝐱) 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈) d𝐭
>
>
>
> = Σk ∫ 𝐭 πk(𝐱) 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈) d𝐭
>
>
>
> = Σk πk(𝐱) ∫𝐭 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈) d𝐭
>
>
>
> ∫𝐭 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈) d𝐭 chính là mean của 𝒩(𝛍k(𝐱), σ²k 𝐈), và dĩ nhiên chính là 𝛍k(𝐱)
>
>
>
> Nên E\[𝐓|𝐱\] = Σk πk(𝐱) 𝛍k(𝐱) → 5.158
>
>
>
> ---
>
>
>
> Hoặc nếu muốn có thể giải thích vì sao ∫𝐭 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈) d𝐭 sẽ chính là E\[𝐓|𝐱\] với 𝐓 \~ 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈)
>
>
>
> Đã học nếu có X \~ f(x) thì E\[X\] = ∫xf(x)dx.
>
>
>
> Nếu có 𝐔 = (X, Y)ᵀ với 𝐔 \~ f(𝐮), cũng chính là f(x,y) thôi thì
>
>
>
> E\[𝐔\] = (EX, EY)ᵀ
>
>
>
> EX = ∫xf(x)dx = ∫x\[∫f(x,y)dy\]dx
>
>
>
> EY = ∫yf(y)dy = ∫y∫f(x,y)dx\]dy
>
>
>
> .. = (∫x\[∫f(x,y)dy\]dx, ∫y∫f(x,y)dx\]dy )ᵀ
>
>
>
> = (∫x∫f(𝐮)dydx, ∫y∫f(𝐮)dxdy )ᵀ
>
>
>
> = (∫∫xf(𝐮)dydx, ∫∫yf(𝐮)dxdy)ᵀ
>
>
>
> = (∫∫xf(𝐮) d𝐮, ∫∫yf(𝐮)d𝐮)ᵀ
>
>
>
> = ∫∫(x,y)ᵀ f(𝐮) d𝐮
>
>
>
> = ∫∫𝐮 f(𝐮) d𝐮
>
>
>
> ---
>
>
>
> s²(𝐱) = E\[||𝐓 - E\[𝐓|𝐱\]||²|𝐱\]
>
>
>
> 𝐓 random vector (T1, T2,....)ᵀ
>
>
>
> E\[𝐓|𝐱\] , 𝐓 \~ p(𝐭|𝐱)
>
>
>
> Y = ||𝐓 - E\[𝐓|𝐱\]||²: random variable
>
>
>
> g(𝐭): ||𝐭-E\[𝐓|𝐱\]||²
>
>
>
> g(𝐭) áp lên 𝐓, ta có g(𝐓)
>
>
>
> E\[||𝐓 - E\[𝐓|𝐱\]||²|𝐱\]
>
>
>
> ||𝐓 - E\[𝐓|𝐱\]||² = (𝐓 - E\[𝐓|𝐱\])ᵀ(𝐓 - E\[𝐓|𝐱\])
>
>
>
> = (𝐓ᵀ - E\[𝐓|𝐱\]ᵀ)(𝐓 - E\[𝐓|𝐱\])
>
>
>
> = 𝐓ᵀ𝐓 - E\[𝐓|𝐱\]ᵀ𝐓 - 𝐓ᵀE\[𝐓|𝐱\] + E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
> = 𝐓ᵀ𝐓 - 2E\[𝐓|𝐱\]ᵀ𝐓 + E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
> ⇒ E\[||𝐓 - E\[𝐓|𝐱\]||²|𝐱\]
>
>
>
> = E\[𝐓ᵀ𝐓 - 2E\[𝐓|𝐱\]ᵀ𝐓 + E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]|𝐱\]
>
>
>
> = E\[𝐓ᵀ𝐓|𝐱\] - E\[2E\[𝐓|𝐱\]ᵀ𝐓|𝐱\] + E\[E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]|𝐱\]
>
>
>
> = E\[𝐓ᵀ𝐓|𝐱\] - 2E\[E\[𝐓|𝐱\]ᵀ𝐓|𝐱\] + E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
>  (E\[𝐚ᵀ𝐓|𝐱\] =  𝐚ᵀE\[𝐓|𝐱\])
>
>
>
> = E\[𝐓ᵀ𝐓|𝐱\] - 2E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\] + E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
> = E\[𝐓ᵀ𝐓|𝐱\] - E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
> Viết lại: E\[||𝐓 - E\[𝐓|𝐱\]||²|𝐱\] = E\[𝐓ᵀ𝐓|𝐱\] - E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\], 𝐓 \~ p(𝐭|𝐱)
>
>
>
> ---
>
>
>
> E\[𝐓ᵀ𝐓|𝐱\], 𝐓 \~ p(𝐭|𝐱)
>
>
>
> LOTUS:
>
>
>
> V = 𝐓ᵀ𝐓 = g(𝐓) với g(𝐭) = 𝐭ᵀ𝐭
>
>
>
> E\[V|𝐱\] = ∫𝐭ᵀ𝐭 p(𝐭|𝐱)d𝐭
>
>
>
> = ∫𝐭ᵀ𝐭 Σk πk(𝐱) 𝒩(𝐭| 𝛍k(𝐱), σ²k 𝐈) d𝐭
>
>
>
> = ∫𝐭ᵀ𝐭 Σk πk 𝒩(𝐭| 𝛍k, σ²k 𝐈) d𝐭
>
>
>
> = ∫ Σk {𝐭ᵀ𝐭 πk 𝒩(𝐭| 𝛍k, σ²k 𝐈)} d𝐭
>
>
>
> = Σk ∫ {𝐭ᵀ𝐭 πk 𝒩(𝐭| 𝛍k, σ²k 𝐈)} d𝐭
>
>
>
> = Σk πk ∫ 𝐭ᵀ𝐭  𝒩(𝐭| 𝛍k, σ²k 𝐈) d𝐭
>
>
>
> Xét ∫ 𝐭ᵀ𝐭  𝒩(𝐭| 𝛍k, σ²k 𝐈) d𝐭, đổi sang biến 𝐥: ∫ 𝐥ᵀ𝐥  𝒩(𝐥| 𝛍k, σ²k 𝐈) d𝐥 chính E\[𝐋ᵀ𝐋|𝐱\] với 𝐋 \~ 𝒩(𝛍k, σ²k 𝐈)
>
>
>
> E\[𝐋ᵀ𝐋|𝐱\] với 𝐋 \~ 𝒩(𝛍k, σ²k 𝐈)
>
>
>
> Áp dụng kết quả: E\[||𝐓 - E\[𝐓|𝐱\]||²|𝐱\] = E\[𝐓ᵀ𝐓|𝐱\] - E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
> ⇔ E\[𝐓ᵀ𝐓|𝐱\] = E\[||𝐓 - E\[𝐓|𝐱\]||²|𝐱\] + E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
> ⇒ E\[𝐋ᵀ𝐋|𝐱\] = E\[||𝐋 - E\[𝐋|𝐱\]||²|𝐱\] + 𝛍kᵀ𝛍k, với 𝐋 \~ 𝒩(𝛍k, σ²k 𝐈)
>
>
>
> Xét E\[||𝐋 - 𝛍k||²|𝐱\] = E\[Σi (Li - μki)² |𝐱\], 𝐋 \~ 𝒩(𝛍k, σ²k 𝐈)
>
>
>
> = Σi E\[(Li - μki)²|𝐱\], 𝐋 \~ 𝒩(𝛍k, σ²k 𝐈) ⇒ Li \~ 𝒩(μki, σk²)
>
>
>
> Li, Var(Li|𝐱) = E\[(Li - μki)²|𝐱\]
>
>
>
> .. = Σi Var(Li|𝐱) = Σi σk² = D σk²
>
>
>
> Viết lại ∫ 𝐭ᵀ𝐭  𝒩(𝐭| 𝛍k, σ²k 𝐈) d𝐭 = E\[𝐋ᵀ𝐋|𝐱\] = D σk² + 𝛍kᵀ𝛍k
>
>
>
> Lắp vào lại ở trên:
>
>
>
> E\[𝐓ᵀ𝐓|𝐱\], 𝐓 \~ p(𝐭|𝐱) = Σk πk (D σk² + 𝛍kᵀ𝛍k)
>
>
>
>  Vậy s²(𝐱) = E\[||𝐓 - E\[𝐓|𝐱\]||²|𝐱\] = E\[𝐓ᵀ𝐓|𝐱\] - E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\]
>
>
>
> = Σk πk (D σk² + 𝛍kᵀ𝛍k) - E\[𝐓|𝐱\]ᵀE\[𝐓|𝐱\] 
>
>
>
> E\[𝐓|𝐱\] = Σk πk(𝐱) 𝛍k(𝐱),  đặt là 𝛍
>
>
>
> .. = Σk πk (D σk² + 𝛍kᵀ𝛍k) - 𝛍ᵀ𝛍
>
>
>
> = Σk πk D σk² + Σk πk 𝛍kᵀ𝛍k - 𝛍ᵀ𝛍
>
>
>
> Xét 5.160:
>
>
>
> Σk πk (D σk² + ||𝛍k - 𝛍||²) 
>
>
>
> = Σk πk D σk² + Σk πk ||𝛍k - 𝛍||² 
>
>
>
> Xét Σk πk ||𝛍k - 𝛍||²  = Σk πk (𝛍k - 𝛍)ᵀ(𝛍k - 𝛍)
>
>
>
> =  Σk πk (𝛍kᵀ𝛍k - 𝛍ᵀ𝛍k - 𝛍kᵀ𝛍 + 𝛍ᵀ𝛍)
>
>
>
> =  Σk πk (𝛍kᵀ𝛍k - 2𝛍kᵀ𝛍 + 𝛍ᵀ𝛍)
>
>
>
> =   Σk πk 𝛍kᵀ𝛍k - 2 Σk πk 𝛍kᵀ𝛍 + Σk πk 𝛍ᵀ𝛍
>
>
>
> =  Σk πk 𝛍kᵀ𝛍k - 2 Σk (πk 𝛍kᵀ𝛍) + 𝛍ᵀ𝛍
>
>
>
> =  Σk πk 𝛍kᵀ𝛍k - 2 𝛍ᵀ𝛍 + 𝛍ᵀ𝛍
>
>
>
> =  Σk πk 𝛍kᵀ𝛍k - 𝛍ᵀ𝛍
>
>
>
> Vây Σk πk (D σk² + ||𝛍k - 𝛍||²) = Σk πk D σk² + Σk πk 𝛍kᵀ𝛍k - 𝛍ᵀ𝛍 = Σk πk (D σk² + 𝛍kᵀ𝛍k) - 𝛍ᵀ𝛍

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=kpRtOrq1TBo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã tự chứng minh chi tiết và chính xác cả hai công thức kỳ vọng (5.158) và phương sai (5.160), đồng thời làm rõ nguồn gốc của hệ số chiều không gian $D$ mà sách in lần đầu từng bỏ sót.
>
> **✓ Strengths**
> - Tự triển khai đầy đủ các bước biến đổi tích phân và kỳ vọng có điều kiện mà sách giáo trình lược bớt.
> - Chứng minh chặt chẽ khai triển chuẩn bậc hai $\mathbb{E}[\|\mathbf{t} - \mathbb{E}[\mathbf{t}|\mathbf{x}]\|^2|\mathbf{x}]$ thành $\mathbb{E}[\mathbf{t}^T\mathbf{t}|\mathbf{x}] - \|\mathbb{E}[\mathbf{t}|\mathbf{x}]\|^2$.
> - Chỉ ra chính xác nguồn gốc xuất hiện của hệ số chiều $D$ trong $D\sigma_k^2$ thông qua vết của ma trận hiệp phương sai $\text{Tr}(\sigma_k^2\mathbf{I}) = D\sigma_k^2$.
>
> **💡 Deeper notes**
> - Trong công thức gốc của cuốn Bishop (PRML, ấn bản đầu), công thức (5.160) bị thiếu hệ số $D$ trước $\sigma_k^2(\mathbf{x})$ khi $\mathbf{t}$ là vector $D$ chiều; việc bạn nhận ra và chứng minh được $D\sigma_k^2$ là hoàn toàn chuẩn xác theo danh sách đính chính (errata) của tác giả.
> - Ký hiệu tích phân $\iint \mathbf{u} f(\mathbf{u}) d\mathbf{u}$ ở phần giải thích phụ có thể viết gọn thành một dấu tích phân bội trên $\mathbb{R}^D$ là $\int \mathbf{u} f(\mathbf{u}) d\mathbf{u}$ để tránh nhầm lẫn giữa tích phân từng biến $dxdy$ và vi phân thể tích vector $d\mathbf{u}$.

<br>


# 5.6. Mixture Density Networks

📊 **Progress:** `5` Notes | `11` Screenshots | `4` AI Reviews

---
<a id="node-kbkpaxw"></a>

<br>

<a id="node-tcyi0xm"></a>

## Section 5.6 Mixture Density Networks

<p align="center"><kbd><img src="assets/4bthy33n3uf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/q5es2279cdp.png" width="80%"></kbd></p>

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

### Multimodality Toy Problem Setup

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

#### Mixture Density Networks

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

##### Mixture Model Parameter Functions

<p align="center"><kbd><img src="assets/562lacjqsse.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/b2q8rhicofl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/t33h7bfy49.png" width="80%"></kbd></p>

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

###### Mixture Density Network Error Function

<p align="center"><kbd><img src="assets/u2l9fiaxrk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/eps9gnsng3q.png" width="80%"></kbd></p>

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
> 𝐓i \~ p(𝐭i|𝐱i) = Σk πk(𝐱i) 𝒩(𝐭| 𝛍k(𝐱i), σk²(𝐱i) 𝐈)
>
>
>
> Joint pdf của 𝐓1, 𝐓2,..., do tính độc lập:
>
>
>
> p(𝐭1, 𝐭2,...𝐭n|𝐱1, 𝐱2..) = Πi=1:N {Σk πk(𝐱i) 𝒩(𝐭| 𝛍k(𝐱i), σk²(𝐱i) 𝐈)}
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
> = Πi=1:N {Σk πk(𝐱i) 𝒩(𝐭| 𝛍k(𝐱i), σk²(𝐱i) 𝐈)}
>
>
>
> Log likelihood:
>
>
>
> ln Πi=1:N {Σk πk(𝐱i) 𝒩(𝐭| 𝛍k(𝐱i), σk²(𝐱i) 𝐈)}
>
>
>
> = Σi ln {Σk πk(𝐱i) 𝒩(𝐭| 𝛍k(𝐱i), σk²(𝐱i) 𝐈)}
>
>
>
> Loss = negative log likelihood
>
>
>
> E = -Σi ln {Σk πk(𝐱i) 𝒩(𝐭| 𝛍k(𝐱i), σk²(𝐱i) 𝐈)}
>
>
>
> ghi rõ là hàm theo 𝐰.
>
>
>
> E(𝐰) = - Σi ln {Σk πk(𝐱i, 𝐰) 𝒩(𝐭| 𝛍k(𝐱i, 𝐰), σk²(𝐱i, 𝐰) 𝐈)}
>
>
>
> ---
>
>
>
> ∂E/∂aπk:

<br>


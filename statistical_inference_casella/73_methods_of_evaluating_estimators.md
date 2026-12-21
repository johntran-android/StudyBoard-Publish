# 7.3 Methods Of Evaluating Estimators

📊 **Progress:** `63` Notes | `76` Screenshots | `17` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**63 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

<details><summary>Bảng 63 note (bấm để mở)</summary>

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Section 7.3 — Methods of evaluating estimators** · Mục 7.3 — Phương pháp đánh giá ước lượng | |
| 1 | [Section 7.3 — motivation: evaluating estimators and decision theory](#node-e9bf7u1)<br><sub>Mục 7.3 — động lực: đánh giá ước lượng và lý thuyết quyết định</sub> |  |
| | **Definitions 7.3.1 & 7.3.2 — Mean squared error and bias** · Định nghĩa 7.3.1 & 7.3.2 — Sai số bình phương trung bình và độ chệch | |
| 2 | [MSE & bias — definition: mean squared error of an estimator](#node-duqd3ml)<br><sub>MSE & độ chệch — định nghĩa: sai số bình phương trung bình của ước lượng</sub> |  |
| 3 | [MSE & bias — identity: decomposition of MSE into variance and bias](#node-55e9imf)<br><sub>MSE & độ chệch — đồng nhất thức: phân rã MSE thành phương sai và độ chệch</sub> |  |
| 4 | [MSE & bias — definition: bias and unbiased estimator](#node-851tuq2)<br><sub>MSE & độ chệch — định nghĩa: độ chệch và ước lượng không chệch</sub> |  |
| 5 | [MSE & bias — example: unbiasedness of X̄ and S² for normal sample](#node-dgdrvpi)<br><sub>MSE & độ chệch — ví dụ: tính không chệch của X̄ và S² cho mẫu chuẩn</sub> |  |
| 6 | [MSE & bias — example: biased MLE of σ² has smaller MSE](#node-iyvngjt)<br><sub>MSE & độ chệch — ví dụ: MLE chệch của σ² có MSE nhỏ hơn</sub> |  |
| 7 | [MSE & bias — limitation: asymmetric penalties for scale parameters](#node-3ym8o9h)<br><sub>MSE & độ chệch — hạn chế: phạt bất đối xứng đối với tham số tỉ lệ</sub> |  |
| | **Example 7.3.4 — MSE of Bernoulli MLE and Bayes estimators** · Ví dụ 7.3.4 — MSE của ước lượng MLE và Bayes cho phân phối Bernoulli | |
| 8 | [Example 7.3.4 — calculation: MSE of the MLE for Bernoulli parameter](#node-evr547s)<br><sub>Ví dụ 7.3.4 — tính toán: MSE của MLE cho tham số Bernoulli</sub> |  |
| 9 | [Example 7.3.4 — derivation: MSE of the Bayes estimator](#node-91iu9k3)<br><sub>Ví dụ 7.3.4 — dẫn giải: MSE của ước lượng Bayes</sub> |  |
| 10 | [Example 7.3.4 — derivation: choosing prior hyper-parameters for constant MSE](#node-7ow3v45)<br><sub>Ví dụ 7.3.4 — dẫn giải: chọn siêu tham số tiên nghiệm để có MSE hằng</sub> |  |
| 11 | [Example 7.3.4 — comparison: risk comparison between Bayes and MLE estimators](#node-cm8s96a)<br><sub>Ví dụ 7.3.4 — so sánh: so sánh rủi ro giữa ước lượng Bayes và MLE</sub> |  |
| | **Equivariant estimators and MSE** · Ước lượng tương biến và MSE | |
| 12 | [Equivariance — motivation: finding best estimator in equivariant class](#node-hp56gbv)<br><sub>Tính tương biến — động lực: tìm ước lượng tốt nhất trong lớp tương biến</sub> |  |
| 13 | [Equivariance — example: equivariant estimators in location families](#node-6tq0d74)<br><sub>Tính tương biến — ví dụ: ước lượng tương biến trong họ vị trí</sub> |  |
| | **Definition 7.3.7 — Best unbiased estimators and UMVUE** · Định nghĩa 7.3.7 — Ước lượng không chệch tốt nhất và UMVUE | |
| 14 | [Definition 7.3.7 — motivation: why no uniformly best estimator exists globally](#node-z12msux)<br><sub>Định nghĩa 7.3.7 — động lực: tại sao không tồn tại ước lượng tốt nhất toàn cục</sub> |  |
| 15 | [Definition 7.3.7 — idea: restricting search to unbiased estimators](#node-8ya7lh1)<br><sub>Định nghĩa 7.3.7 — Ý tưởng: giới hạn tìm kiếm trong các ước lượng không chệch</sub> |  |
| 16 | [Definition 7.3.7 — definition: uniformly minimum variance unbiased estimator](#node-oexdyyk)<br><sub>Định nghĩa 7.3.7 — định nghĩa: ước lượng không chệch có phương sai cực tiểu đều</sub> |  |
| | **Example 7.3.8 — Unbiased estimators for Poisson** · Ví dụ 7.3.8 — Ước lượng không chệch cho phân phối Poisson | |
| 17 | [Example 7.3.8 — statement: X̄ and S² as unbiased Poisson estimators](#node-0ecqsqo)<br><sub>Ví dụ 7.3.8 — phát biểu: X̄ và S² là ước lượng không chệch Poisson</sub> |  |
| 18 | [Example 7.3.8 — motivation: combining unbiased estimators and need for bounds](#node-m43gtj6)<br><sub>Ví dụ 7.3.8 — động lực: tổ hợp ước lượng không chệch và nhu cầu cận dưới</sub> |  |
| | **Theorem 7.3.9 — Cramér-Rao inequality** · Định lý 7.3.9 — Bất đẳng thức Cramér-Rao | |
| 19 | [Theorem 7.3.9 — statement: cramér-Rao lower bound inequality](#node-1qs416c)<br><sub>Định lý 7.3.9 — phát biểu: bất đẳng thức chặn dưới Cramér-Rao</sub> | [▶ Video 1](https://www.youtube.com/watch?v=-SLkW13UqYQ)<br><sub>Làm sao chứng minh bất đẳng thức Cramér-Rao bằng Cauchy-Schwarz?</sub> |
| 20 | [Theorem 7.3.9 — proof (1/2): cauchy-Schwarz inequality for random variables](#node-puo4qgq)<br><sub>Định lý 7.3.9 — chứng minh (1/2): bất đẳng thức Cauchy-Schwarz cho biến ngẫu nhiên</sub> |  |
| 21 | [Theorem 7.3.9 — proof (2/2): deriving Cramér-Rao bound using Cauchy-Schwarz](#node-bevjtm7)<br><sub>Định lý 7.3.9 — chứng minh (2/2): dẫn xuất chặn Cramér-Rao qua Cauchy-Schwarz</sub> |  |
| | **Lemmas 7.3.10 & 7.3.11 — Fisher information and Poisson CRLB** · Bổ đề 7.3.10 & 7.3.11 — Thông tin Fisher và CRLB cho Poisson | |
| 22 | [CRLB calculation — lemma 7.3.10: cramér-Rao bound under iid sampling](#node-6hjlvs1)<br><sub>Tính toán CRLB — bổ đề 7.3.10: chặn Cramér-Rao với mẫu iid</sub> | [▶ Video 2](https://www.youtube.com/watch?v=mmxIShXvbTU)<br><sub>Vì sao chặn dưới Cramér-Rao có hệ số n khi mẫu i.i.d.?</sub> |
| 23 | [CRLB calculation — meaning: fisher information and information inequality](#node-ihoar4m)<br><sub>Tính toán CRLB — Ý nghĩa: thông tin Fisher và bất đẳng thức thông tin</sub> |  |
| 24 | [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](#node-sttybm4)<br><sub>Tính toán CRLB — bổ đề 7.3.11: dạng đạo hàm bậc hai của thông tin Fisher</sub> |  |
| 25 | [CRLB calculation — example 7.3.12: applying CRLB to Poisson sample](#node-ter8ib4)<br><sub>Tính toán CRLB — ví dụ 7.3.12: áp dụng CRLB cho mẫu Poisson</sub> |  |
| | **Example 7.3.13 — Limitations and regularity of CRLB** · Ví dụ 7.3.13 — Hạn chế và tính trơn của CRLB | |
| 26 | [Example 7.3.13 — statement: uniform distribution violating Cramér-Rao conditions](#node-i0n08jh)<br><sub>Ví dụ 7.3.13 — phát biểu: phân phối đều vi phạm điều kiện Cramér-Rao</sub> |  |
| 27 | [Example 7.3.13 — meaning: failure of differentiation under parameter-dependent support](#node-6bzkk7p)<br><sub>Ví dụ 7.3.13 — Ý nghĩa: sự thất bại khi đạo hàm với miền phụ thuộc tham số</sub> |  |
| 28 | [Example 7.3.13 — discussion: unattainable bounds in non-exponential families](#node-xr3p7cn)<br><sub>Ví dụ 7.3.13 — thảo luận: các chặn không đạt được ngoài họ hàm mũ</sub> |  |
| | **Corollary 7.3.15 — Attainment of Cramér-Rao bound** · Hệ quả 7.3.15 — Điều kiện đạt chặn dưới Cramér-Rao | |
| 29 | [Corollary 7.3.15 — example 7.3.14: CRLB for normal variance](#node-87ia248)<br><sub>Hệ quả 7.3.15 — ví dụ 7.3.14: CRLB cho phương sai chuẩn</sub> |  |
| 30 | [Corollary 7.3.15 — statement: condition for equality in Cramér-Rao bound](#node-7lcj64c)<br><sub>Hệ quả 7.3.15 — phát biểu: điều kiện xảy ra dấu bằng của chặn Cramér-Rao</sub> |  |
| 31 | [Corollary 7.3.15 — example 7.3.14: best unbiased estimator when μ is known](#node-6cu0ju6)<br><sub>Hệ quả 7.3.15 — ví dụ 7.3.14: ước lượng không chệch tốt nhất khi biết μ</sub> |  |
| | **Theorem 7.3.17 — Rao-Blackwell theorem** · Định lý 7.3.17 — Định lý Rao-Blackwell | |
| 32 | [Theorem 7.3.17 — motivation: transitioning from CRLB to sufficiency](#node-msu36fl)<br><sub>Định lý 7.3.17 — động lực: chuyển hướng từ CRLB sang tiêu chí đủ</sub> |  |
| 33 | [Theorem 7.3.17 — tool: iterated expectation and conditional variance identities](#node-yc3l550)<br><sub>Định lý 7.3.17 — công cụ: các đồng nhất thức kỳ vọng lặp và phương sai điều kiện</sub> |  |
| 34 | [Theorem 7.3.17 — statement: conditioning on a sufficient statistic](#node-aixo4xg)<br><sub>Định lý 7.3.17 — phát biểu: điều kiện hóa trên thống kê đủ</sub> |  |
| 35 | [Theorem 7.3.17 — proof: unbiasedness and variance reduction](#node-batro2q)<br><sub>Định lý 7.3.17 — chứng minh: tính không chệch và giảm phương sai</sub> |  |
| 36 | [Theorem 7.3.17 — meaning: why sufficiency is crucial for estimator validity](#node-cst7ebf)<br><sub>Định lý 7.3.17 — Ý nghĩa: vì sao tính đủ là cốt lõi để làm ước lượng hợp lệ</sub> |  |
| 37 | [Theorem 7.3.17 — example: conditioning on a non-sufficient statistic](#node-bmys9rc)<br><sub>Định lý 7.3.17 — ví dụ: điều kiện hóa trên thống kê không đủ</sub> |  |
| | **Theorem 7.3.19 — Uniqueness of UMVUE** · Định lý 7.3.19 — Tính duy nhất của UMVUE | |
| 38 | [Theorem 7.3.19 — motivation: idempotence of conditioning on sufficient statistic](#node-093ai45)<br><sub>Định lý 7.3.19 — động lực: tính lũy đẳng khi điều kiện hóa trên thống kê đủ</sub> |  |
| 39 | [Theorem 7.3.19 — proof: uniqueness of UMVUE via Cauchy-Schwarz](#node-01on741)<br><sub>Định lý 7.3.19 — chứng minh: tính duy nhất của UMVUE qua Cauchy-Schwarz</sub> |  |
| | **Theorem 7.3.20 — UMVUE characterization via zero estimators** · Định lý 7.3.20 — Đặc trưng UMVUE qua ước lượng của 0 | |
| 40 | [Theorem 7.3.20 — motivation: perturbing estimators with unbiased estimators of 0](#node-3xk2w90)<br><sub>Định lý 7.3.20 — động lực: nhiễu loạn ước lượng bằng ước lượng không chệch của 0</sub> |  |
| 41 | [Theorem 7.3.20 — statement & proof: zero covariance characterization of UMVUE](#node-xsdsv1d)<br><sub>Định lý 7.3.20 — phát biểu & chứng minh: đặc trưng hiệp phương sai triệt tiêu của UMVUE</sub> |  |
| 42 | [Theorem 7.3.20 — meaning: unbiased estimators of zero as pure noise](#node-c2oqhq4)<br><sub>Định lý 7.3.20 — Ý nghĩa: ước lượng không chệch của không như nhiễu thuần túy</sub> |  |
| 43 | [Theorem 7.3.20 — example 7.3.22: unbiased estimator of zero in Uniform distribution](#node-dvlz38u)<br><sub>Định lý 7.3.20 — ví dụ 7.3.22: ước lượng không chệch của không ở phân phối đều</sub> |  |
| | **Theorem 7.3.23 — Lehmann-Scheffé theorem** · Định lý 7.3.23 — Định lý Lehmann-Scheffé | |
| 44 | [Theorem 7.3.23 — motivation: complete statistics eliminate non-zero estimators of 0](#node-8bbly0i)<br><sub>Định lý 7.3.23 — động lực: thống kê đầy đủ loại bỏ ước lượng khác 0 của 0</sub> |  |
| 45 | [Theorem 7.3.23 — idea: connecting sufficiency, completeness, and UMVUE](#node-7mgmpeq)<br><sub>Định lý 7.3.23 — Ý tưởng: kết nối tính đủ, tính đầy đủ và UMVUE</sub> |  |
| 46 | [Theorem 7.3.23 — statement & proof: functions of complete sufficient statistics](#node-0igldl9)<br><sub>Định lý 7.3.23 — phát biểu & chứng minh: hàm của thống kê đủ đầy đủ</sub> |  |
| 47 | [Theorem 7.3.23 — recipe: finding UMVUE using complete sufficient statistics](#node-kj1uy1d)<br><sub>Định lý 7.3.23 — quy trình: tìm UMVUE bằng thống kê đủ đầy đủ</sub> |  |
| | **Example 7.3.24 — UMVUE for Binomial parameter** · Ví dụ 7.3.24 — UMVUE cho tham số nhị thức | |
| 48 | [Example 7.3.24 — setup: estimating probability of exactly one success](#node-brmf2r9)<br><sub>Ví dụ 7.3.24 — thiết lập: ước lượng xác suất của đúng một thành công</sub> |  |
| 49 | [Example 7.3.24 — calculation: conditioning on complete sufficient statistic](#node-ap81sh3)<br><sub>Ví dụ 7.3.24 — tính toán: điều kiện hóa trên thống kê đủ đầy đủ</sub> |  |
| | **Section 7.3.4 — Loss function optimality and risk** · Mục 7.3.4 — Tối ưu hóa hàm tổn thất và hàm rủi ro | |
| 50 | [Risk & loss — motivation: decision theory, action space, and loss functions](#node-k2onxtg)<br><sub>Rủi ro & mất mát — động lực: lý thuyết quyết định, không gian hành động và hàm mất mát</sub> |  |
| 51 | [Risk & loss — definition: risk function as expected loss](#node-qschovu)<br><sub>Rủi ro & mất mát — định nghĩa: hàm rủi ro là kỳ vọng tổn thất</sub> |  |
| 52 | [Risk & loss — identity: squared error loss risk equals MSE](#node-m0ppuk5)<br><sub>Rủi ro & mất mát — đồng nhất thức: rủi ro tổn thất bình phương bằng MSE</sub> |  |
| 53 | [Risk & loss — meaning: evaluating bias-variance trade-off in decision theory](#node-behoipa)<br><sub>Rủi ro & mất mát — Ý nghĩa: đánh giá đánh đổi phương sai - độ chệch trong quyết định</sub> |  |
| 54 | [Risk & loss — example 7.3.27: comparing risk functions in Bernoulli model](#node-0afaavz)<br><sub>Rủi ro & mất mát — ví dụ 7.3.27: so sánh hàm rủi ro trong mô hình Bernoulli</sub> |  |
| | **Example 7.3.28 — Normal variance under squared error loss** · Ví dụ 7.3.28 — Phương sai chuẩn dưới mất mát bình phương | |
| 55 | [Example 7.3.28 — derivation: risk of scaled sample variance bS²](#node-49hnht1)<br><sub>Ví dụ 7.3.28 — dẫn giải: rủi ro của phương sai mẫu tỉ lệ bS²</sub> |  |
| 56 | [Example 7.3.28 — optimization: minimizing quadratic risk to find optimal scale b](#node-wfnyjqz)<br><sub>Ví dụ 7.3.28 — tối ưu hóa: cực tiểu rủi ro toàn phương tìm b tối ưu</sub> |  |
| | **Example 7.3.29 — Normal variance under Stein loss** · Ví dụ 7.3.29 — Phương sai chuẩn dưới mất mát Stein | |
| 57 | [Example 7.3.29 — statement: evaluating scaled variance estimator under Stein loss](#node-66qvgc7)<br><sub>Ví dụ 7.3.29 — phát biểu: đánh giá ước lượng phương sai dưới mất mát Stein</sub> |  |
| | **Theorem 7.3.31 — Bayes risk and Bayes estimators** · Định lý 7.3.31 — Rủi ro Bayes và quy tắc Bayes | |
| 58 | [Theorem 7.3.31 — motivation: bayes risk and Bayesian decision theory setup](#node-v9yu5x2)<br><sub>Định lý 7.3.31 — động lực: rủi ro Bayes và thiết lập lý thuyết quyết định Bayes</sub> |  |
| 59 | [Theorem 7.3.31 — derivation: reformulating Bayes risk using joint distribution](#node-h9jb5t8)<br><sub>Định lý 7.3.31 — dẫn giải: biến đổi rủi ro Bayes qua phân phối đồng thời</sub> |  |
| 60 | [Theorem 7.3.31 — statement & recipe: minimizing posterior expected loss](#node-xatzdyv)<br><sub>Định lý 7.3.31 — phát biểu & quy trình: cực tiểu hóa tổn thất kỳ vọng hậu nghiệm</sub> |  |
| 61 | [Theorem 7.3.31 — meaning: posterior mean as Bayes estimator under squared error](#node-ingp49m)<br><sub>Định lý 7.3.31 — Ý nghĩa: trung bình hậu nghiệm là ước lượng Bayes dưới sai số bình phương</sub> |  |
| | **Example 7.3.32 — Normal Bayes estimator** · Ví dụ 7.3.32 — Ước lượng Bayes cho phân phối chuẩn | |
| 62 | [Example 7.3.32 — calculation: normal posterior distribution and Bayes estimator](#node-vscj9eh)<br><sub>Ví dụ 7.3.32 — tính toán: phân phối hậu nghiệm chuẩn và ước lượng Bayes</sub> |  |
| | **Example 7.3.33 — Bayes estimator under absolute error loss** · Ví dụ 7.3.33 — Ước lượng Bayes dưới tổn thất tuyệt đối | |
| 63 | [Example 7.3.33 — statement: posterior median for Beta-Binomial under absolute loss](#node-w61d148)<br><sub>Ví dụ 7.3.33 — phát biểu: trung vị hậu nghiệm cho Beta-Binomial dưới tổn thất tuyệt đối</sub> |  |

</details>

---

<a id="node-l0tjfjp"></a>

<br>

<a id="node-e9bf7u1"></a>

## Section 7.3 — motivation: evaluating estimators and decision theory
<sub>Mục 7.3 — động lực: đánh giá ước lượng và lý thuyết quyết định</sub>

<p align="center"><kbd><img src="assets/huk6vjvm55d.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, thực tế ta sẽ phải đối mặt đến việc quyết định dùng estimator
> nào, do đó dĩ nhiên ta phải có cách đánh giá chúng. Thì phần này sẽ bàn
> về các đánh giá các estimator.
>
>
>
> Tác gỉa cũng nhắc đến việc đánh giá các quy trình thống kê (statistical
> procedure)  thuộc một nhánh của thống kê gọi là DECISION THEORY

<br>

<a id="node-duqd3ml"></a>

### MSE & bias — definition: mean squared error of an estimator
<sub>MSE & độ chệch — định nghĩa: sai số bình phương trung bình của ước lượng</sub>

<p align="center"><kbd><img src="assets/wlw4v8g12zi.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ta qua công cụ thứ nhất, đầu tiên là định nghĩa của mean squared error (MSE).
>
>
>
> Cùng phân tích cái định nghĩa của nó:
>
>
>
> Nếu W là estimator của parameter θ, thì MSE của nó được định nghĩa là một hàm số theo θ, định nghĩa bởi: E\_θ(W - θ)²
>
>
>
> Vài nhận xét: Nhớ lại định nghĩa của estimator của θ, nó là cho một random sample X1,...Xn \~ population distribution f(x|θ) thì estimator của θ được định nghĩa là bất kì function nào của random sample W(X1,...Xn). Mà ta đã biết từ bài học vỡ lòng của xác suất từ hồi học Stat110 Joe Bliztein, đó là khi apply một function lên random variable thì ta cũng được một random variable.
>
>
>
> Nên estimator, đơn giản làm một random variable (hoặc random variable vector) Và đặc biệt hơn, khi nhớ về định nghĩa của statistic, cũng là function của các random variable thì ta sẽ thấy về cơ bản estimator cũng là statistic.
>
>
>
> Thế thì, vì W, estimator, mà như vừa nhắc (đáng lẽ phải ghi là W(X1,..Xn) để thể hiện nó là function của các random variable trong random sample) là random variable. Nên dĩ nhiên (W - θ)² (θ là constant) cũng vậy, cũng là random variable ⇨ được quyền nói đến mean / expectation. Và MSE của W được định nghĩa là giá trị này.
>
>
>
> Thế thì, vì là tính mean. Nhớ lại, bản chất của tính mean của random variable W, là ta sẽ tính weighted average mọi possible values của W, với weight là xác suất tương ứng.
>
>
>
> Vậy giả sử xét W là discrete random variable. Thì possible values của nó là gì? À ta mới nhớ, W là estimator của θ, thì một giá trị cụ thể của nó, tức là W(X1,...Xn)|X1=x1,..Xn=xn, hay W(x1,...xn), chính là một estimate value của θ.
>
>
>
> Giả sử w1,...wk là các possible value của W thì E\_θ(W - θ)² sẽ là:
>
>
>
> (nhớ dùng LOTUS, cho phép ta tình Eg(X) = Σx g(x)P(X=x))
>
>
>
> = Σ{mọi possible value, hay estimate wi) (wi - θ)² fW(wi)
>
>
>
> Và dĩ nhiên có thể hiểu khi tác giả nói đây là average squared difference giữa estimator và θ. (mình hiểu average, ở đây là weighted average)
>
>
>
> Cuối cùng, thì nó là hàm theo θ đơn giản là vì tính cái kì vọng này ra sẽ chỉ còn phụ thuộc θ, ko phụ thuộc W nữa.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, đào sâu bản chất toán học từ góc nhìn xác suất (random variable, statistic, LOTUS) để giải thích cặn kẽ tại sao MSE là một hàm số theo θ.
>
> **🟡 Minor issues**
>
> **1.** *"= Σ{mọi possible value, hay estimate wi) (wi - θ)² fW(wi)"*
>
> Ký hiệu hàm khối xác suất fW(wi) nên viết rõ phụ thuộc vào θ là f_W(w_i | θ) hoặc f_W(w_i; θ) để thấy rõ θ xuất hiện ở cả hai nơi: trong sai số (wi - θ)² và trong chính phân phối xác suất của W (lý do ký hiệu kỳ vọng có chỉ số E_θ).
>
>
> **✓ Strengths**
> - Liên hệ rất chính xác bản chất của estimator là một thống kê (statistic) và là một biến ngẫu nhiên (function of random sample).
> - Áp dụng chuẩn xác định lý LOTUS để giải thích trực giác bản chất kỳ vọng là trung bình có trọng số (weighted average).
> - Hiểu rõ tại sao MSE là một hàm theo θ (biến ngẫu nhiên W được lấy tích phân/tổng triệt tiêu, chỉ còn lại tham số θ).
>
> **💡 Deeper notes**
> - Về mặt tính toán thực tế, người ta thường dùng LOTUS trực tiếp trên mẫu (X1, ..., Xn) với hàm mật độ đồng thời f(x1,...,xn | θ) thay vì phải tìm phân phối lấy mẫu f_W(w) của W trước, hoặc khai triển MSE thành Var_θ(W) + [Bias_θ(W)]².

<br>

<a id="node-55e9imf"></a>

#### MSE & bias — identity: decomposition of MSE into variance and bias
<sub>MSE & độ chệch — đồng nhất thức: phân rã MSE thành phương sai và độ chệch</sub>

<p align="center"><kbd><img src="assets/lztd9h3ao.png" width="80%"></kbd></p>

> [!NOTE]
> rồi, thế thì gs cho biết bất kì function nào là increasing function của absolute 
> value của |W - θ|, ví dụ như E_θ|W - θ| cũng có thể đóng vai đánh giá độ
> tốt của estimator.
>
>
>
> Nhưng tác giả nhấn mạnh MSE có ÍT NHẤT LÀ HAI LỢI THẾ:
>
>
>
> Một là nó khá đơn giản về mặt tính toán (tractable analytically) và cái thứ
> hai là bằng cách triển khai chút xíu ta sẽ có:
>
>
>
> E_θ(W - θ)²
>
>
>
> Nhớ công thức thứ hai của variance: VarX = EX² - (EX)²
>
>
>
> ⇨ Var_θ(W - θ) = E_θ(W - θ)² - [E_θ(W - θ)]²
>
>
>
> Vế trái, dùng tính chất Var(X + c) = Var(X)
>
>
>
> Và E_θ(W - θ) = E_θ(W) - E_θ(θ) = E_θ(W) - θ 
>
>
>
> (linearity và kì vọng của constant = constant)
>
>
>
> ⇔ Var_θ(W) = E_θ(W - θ)² - [E_θ(W) - θ]² 
>
>
>
> ⇔ Var_θ(W) = MSE(W) - [E_θ(W) - θ]² 
>
>
>
> ⇔ **MSE(W) = Var_θ(W) + [E_θ(W) - θ]²** 
>
>
>
> Và cái hạng tử thứ hai là bình phương của BIAS OF ESTIMATOR.
>
>
>
> ⇔ MSE(W) = Var_θ(W) + [BIAS_θ(W)]²

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, không chỉ nắm đúng ý chính từ giáo trình mà còn tự diễn giải và chứng minh chi tiết công thức phân rã Bias-Variance của MSE một cách mạch lạc, chính xác.
>
> **✓ Strengths**
> - Tự triển khai phép chứng minh công thức phân rã MSE thành tổng của Phương sai (Variance) và bình phương Độ chệch (Bias squared) rất chuẩn xác thông qua tính chất của phương sai.
> - Nắm trọn vẹn hai ưu điểm cốt lõi của MSE so với các hàm khoảng cách khác (dễ giải tích và có cách diễn giải phân rã Bias-Variance rõ ràng).
>
> **💡 Deeper notes**
> - Trong thống kê tần suất (frequentist), tham số θ được xem là một hằng số cố định (chưa biết), do đó Var(W - θ) = Var(W) và E(θ) = θ là hoàn toàn chính xác.

**🔗 See also:** [Nonexistence of UMP — limitations and restriction to subclasses](./83_methods_of_evaluating_test.md#node-2p2a5ur)

<br>

<a id="node-851tuq2"></a>

##### MSE & bias — definition: bias and unbiased estimator
<sub>MSE & độ chệch — định nghĩa: độ chệch và ước lượng không chệch</sub>

<p align="center"><kbd><img src="assets/hiye5pkcoao.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đây là lần đầu tiên chính thức được học về bias of estimator (vốn đã
> từng thấy khi đọc chapter 5 của Deep Learning Yoshua Bengio). Định
> nghĩa của nó, bias of estimator W, là E_θ(W) - θ, vậy thôi.
>
>
>
> Thế thì phải thấy bias của W, vẫn là hàm theo θ, ta sẽ ghi là Bias_θ(W)
>  Và nếu với mọi θ Bias_θ(W) đều bằng 0 thì W được gọi là UNBIASED
> ESTIMATOR CỦA θ .
>
>
>
> Thế thì quay lại công thức MSE: 
>
>
>
> MSE_θ(W) = Var_θ(W) + Bias_θ(W)
>
>
>
> Và nhờ vậy ta thấy cấu thành của MSE sẽ đến từ độ biến động của W 
> và độ bias của W.
>
>
>
> Nên muốn estimator có MSE nhỏ, thì hai cái yếu tố này phải nhỏ, tức là
> ta muốn bias thấp và biến động thấp.
>
>
>
> Và với unbiased estimator, thì MSE_θ(W) = Var_θ(W)
>
>
>
> Đây là những điểm / định nghĩa cực kì quan trọng trong machine learning

<br>

<a id="node-dgdrvpi"></a>

###### MSE & bias — example: unbiasedness of X̄ and S² for normal sample
<sub>MSE & độ chệch — ví dụ: tính không chệch của X̄ và S² cho mẫu chuẩn</sub>

<p align="center"><kbd><img src="assets/yhaa1q92nw.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, X1,...Xn là iid n(μ, σ²). Ở đây nói statistic X̄ và S² 
> tức sample mean và sample variance đều là unbiased estimators vì sao?
>
>
>
> Ôn lại một chút: Mình đang trong phần nói về những cách đánh giá chất
> lượng của estimator. Và phương pháp đầu tiên là MSE. Được định nghĩa
> là: MSE của estimator W (là estimator của θ) là một function theo θ và 
> function này được defined như sau: MSE_θ(W) = E_θ(W - θ)²
>
>
>
> Như đã lập luận hôm qua, nay nói lại không thừa: W, tức estimator, theo
> định nghĩa của estimator, nó là một function của random sample. Và theo
> định nghĩa này thì nó cơ bản là một statistic. Hay nói cách khác, statistic
> nào cũng là một estimator thôi. Nên nó là một random variable.Và (W - θ)²
> lại một lần nữa, là function áp lên random variable. Nên cũng là random 
> variable. Nên ta có quyền nói về kì vọng.
>
>
>
> Thế thì, dùng một identity đã biết của Variance: VarX = EX² - (EX)² ta sẽ
> có:
>
>
>
> Var_θ(W - θ) = E_θ(W - θ)² - [E_θ(W - θ)]²
>
>
>
> ⇔ Var_θ(W) = E_θ(W - θ)² - [E_θ(W - θ)]²
>
>
>
> ⇔ E_θ(W - θ)² = Var_θ(W) + [E_θ(W - θ)]²
>
>
>
> Và E_θ(W - θ) = E_θ(W) - θ chính là định nghĩa của Bias của W.
>
>
>
> Công thức trên cho thấy estimator muốn có MSE thấp thì nó phải có bias
> thấp và variance thấp. Và nếu bias = 0, tức E_θ(W) = θ, thì gọi là unbiased
> estimator.
>
>
>
> Quay lại đây, mình đã biết về statistic (again, mọi statistic đều là estimator)
> X̄ và S². Thì vì trong theorem 5.2.6 ta đã biết EX̄ = μ, và ES² = σ²
> nên có nghĩa như vừa nói ở trên thì chúng là các unbiased estimator của
> population mean μ và population variance σ².
>
>
>
> Một điểm cần nhấn mạnh ở đây là theorem 5.2.6 áp dụng không chỉ cho 
> normal distribution mà cho tất cả. Nên dù là normal hay không thì X̄
> và S² vẫn là unbiased estimator.
>
>
>
> Do đó MSE_μ(X̄) = Var(X̄), và MSE_σ² (S²) = Var(S²)
>
>
>
> Và những phần trước ta đã biết: 
>
>
>
> Var(X̄) = σ²/n và với distribution khác thì cũng vậy
>
>
>
> VarS² = 2σ⁴/(n-1) chỉ với normal, với distribution khác thì sẽ khác.

**🔗 See also:** [Theorem 5.2.6 — statement: mean and variance of X̄ and S²](./52_of_random_variables_from_a_random_sample.md#node-411jdqg) · [Example 10.1.22 — parametric bootstrap calculation from sample](./101_point_estimation.md#node-s9n2ly7) · [Degrees of freedom — interpretation of N - γ in variance formula *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/353_effective_number_of_parameters.md#node-tdezntx)

<br>

<a id="node-iyvngjt"></a>

###### MSE & bias — example: biased MLE of σ² has smaller MSE
<sub>MSE & độ chệch — ví dụ: MLE chệch của σ² có MSE nhỏ hơn</sub>

<p align="center"><kbd><img src="assets/0fimnrp1ku1d.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý đoạn này nói rằng tuy unbiased estimator có vẻ là lựa chọn hợp lí dưới
> góc nhìn của MSE, nhưng phải cẩn thận, vì đôi khi bằng cách hi sinh bias
> chút đỉnh (tức bias cao hơn) nhưng lại giúp giảm variance đáng kể từ đó lại
> giúp MSE nhỏ hơn.
>
>
>
> Cũng lấy ví dụ trên, đại ý là tuy ta vừa thấy S², tức sample variance là
> unbiased estimator, nhưng so với một estimator khác của variance:
>
>
>
> (σ²)^_mle (mà công thức mình đã hiểu, link tím), thì ở đây ý chính là người
> ta thấy rằng cái này là biased  estimator, vì kì vọng của nó không bằng σ²,
> nên cái phần đóng góp  vào MSE từ bias sẽ cao hơn so với S². Nhưng, tính
> variance của nó tức Var[(σ²)^_mle] thì lại nhỏ hơn, và tổng hợp lại, thì MSE
> của nó nhỏ hơn MSE của unbiased estimator.
>
>
>
> E[(σ²)^_mle] = E[(n-1)S²/n] = [(n-1)/n]E[S²]. ((n-1)/n là constant)
>
>
>
> = (n-1)/n σ² (vì đã biết mean của S² là σ²)
>
>
>
> Như vậy MLE của σ² là biased estimator vì E[(σ²)^_mle] không bằng σ²
>
>
>
> Var((σ²)^_mle) = Var[S²(n-1)/n] = [(n-1)/n]²Var(S²)
>
>
>
> = [(n-1)/n]² Var(S²)
>
>
>
> *Var(S²) = 2σ4/(n-1) Cái này thuộc bài tập trong chương 5
>
>
>
> .. = [(n-1)/n]² . 2σ4/(n-1) = [(n-1)/n]² . 2σ4 = [2(n-1)/n²] σ⁴
>
>
>
> ====
>
>
>
> MSE_σ²((σ²)^_mse) = Var(S²) + [Bias(S²)]²
>
>
>
> = [2(n-1)/n²] σ⁴ + [(n-1)/n σ² - σ²]²
>
>
>
> = [2(n-1)/n²] σ⁴ + [(n-1-n)/n σ²]²
>
>
>
> = [2(n-1)/n²] σ⁴ + [σ⁴/n²]
>
>
>
> = [2(n-1)σ⁴ + σ⁴]/n²
>
>
>
> = [2nσ⁴ - 2σ⁴ + σ⁴]/n²
>
>
>
> = [2nσ⁴ - σ⁴]/n²
>
>
>
> = [2n - 1]σ⁴/n²
>
>
>
> MSE của S²: Tính theo định nghĩa: E[S² - σ²]²
>
>
>
> = Var(S²) + Bias(S²)
>
>
>
> = Var(S²)
>
>
>
> = 2σ4/(n-1)
>
>
>
> So [2n-1]σ⁴/n² với 2σ4/(n-1)
>
>
>
> Giả sử dấu <:
>
>
>
>  [2n-1]/n² < 2/(n-1)
>
>
>
> ⇔ (2n-1)(n-1) < 2n²
>
>
>
> ⇔ 2n²-n-2n+1 < 2n²
>
>
>
> ⇔ -3n+1 < 0
>
>
>
> ⇔ 1/3 < n Và cái này luôn đúng vì kích thước của random sample ≥ 1.
>
>
>
> Vậy ta thấy MSE của BIAS ESTIMATOR (mle [σ²]^_mle) lại NHỎ HƠN MSE
> CỦA UNBISED ESTIMATOR S²
>
> Thử làm lại cái [σ²]^_mse (tức MSE của normal variance σ²) 
> của normal xem được không:
>
>
>
> Giải bài toán maximize_μ, σ² L(σ²|𝐱) 
>
>
>
> L(μ, σ²|𝐱)= Πi=1:n f(x|μ,σ²)
>
>
>
> = Πi=1:n 1/σ(√2π) exp[-(x-μ)²/2σ²]
>
>
>
> = Πi=1:n [σ(√2π)]^-1 exp[-(x-μ)²/2σ²]
>
>
>
> = [σ(√2π)]^(-n) Πi=1:n exp[-(x-μ)²/2σ²]
>
>
>
> Bài toán equivalent: maximize_μ, σ² log L(μ, σ²|𝐱) 
>
>
>
> log L = log [σ(√2π)]^(-n) Πi=1:n exp[-(x-μ)²/2σ²]
>
>
>
> = log [σ(√2π)]^(-n) + log Πi=1:n exp[-(x-μ)²/2σ²] 
>
>
>
> = -n log [σ(√2π)] + Σi=1:n log exp[-(x-μ)²/2σ²] 
>
>
>
> = -n log [σ(√2π)] + Σi=1:n [-(x-μ)²/2σ²] 
>
>
>
> = -n [log σ + log (√2π)] + (1/2σ²) Σi=1:n [-(x-μ)²] 
>
>
>
> = -n log σ -n log (√2π) + (1/2σ²) Σi=1:n [-(x-μ)²] 
>
>
>
> equivalent
>
>
>
> = - n log σ - (1/2σ²) Σi=1:n [(xi-μ)²] 
>
>
>
> ====
>
>
>
> Tới đây: Dùng điều kiện cần bậc nhất:
>
>
>
> ∇L(μ, σ²)|μ=μ_mle, σ²=σ²_mle  = 0
>
>
>
> ∂/∂μ L(μ, σ²) = 0 (1)  &  ∂/∂σ² L(μ, σ²) = 0  (2)
>
>
>
> Giải (1):
>
>
>
> ∂/∂μ {- n log σ - (1/2σ²) Σi=1:n [(xi-μ)²]} = 0
>
>
>
> ⇔ (1/2σ²) Σi=1:n ∂/∂μ [(xi-μ)²] = 0
>
>
>
> ⇔ Σi=1:n 2[(xi-μ)(-1)] = 0
>
>
>
> ⇔ - 2 Σi=1:n [(xi-μ)] = 0
>
>
>
> ⇔ Σi=1:n xi - nμ = 0
>
>
>
> ⇔ Σi=1:n xi = nμ
>
>
>
> ⇔ (Σi=1:n xi)/n = μ
>
>
>
> ⇔ μ = X̄
>
>
>
> ⇨ μ^_mle = X̄
>
>
>
> Giải 2: Để cho gọn đặt A = Σi=1:n [(xi-μ)²]
>
>
>
> L = -n log σ - A/2σ² = -n log[(σ²)^1/2] - A/2σ²
>
>
>
> ∂/∂σ² L = 0 
>
>
>
> ⇔ ∂/∂σ² [-n log[(σ²)^1/2] - A/(2σ²)] = 0
>
>
>
> ⇔ ∂/∂σ² [(-n/2) log(σ²) - A/(2σ²)] = 0
>
>
>
> ⇔ ∂/∂σ² [(-n/2) log(σ²)] - ∂/∂σ² [A/(2σ²)] = 0
>
>
>
> ⇔ ∂/∂σ² [(-n/2) log(σ²)] = ∂/∂σ² [A/(2σ²)] 
>
>
>
> ⇔ (-n/2) ∂/∂σ² log(σ²) = (A/2) ∂/∂σ² [1/σ²]
>
>
>
> ⇔ (-n/2) (1/σ²) = (A/2) ∂/∂σ² [σ²]^-1
>
>
>
> ⇔ (-n/2) (σ²)^-1 = - (A/2) [σ²]^-2 
>
>
>
> ⇔ n = A [σ²]^-1 
>
>
>
> ⇔ n = A [1/σ²]
>
>
>
> ⇔σ² = A/n = Σi=1:n [(xi-μ)²] / n 
>
>
>
> Thay μ = μ^_mle = X̄
>
>
>
> Ta có [σ²]^_mle = Σi=1:n [(xi-X̄)²] / n 
>
>
>
> ====
>
>
>
> Xét vế phải: Nhớ rằng đây không phải S².
>
>
>
> Vì S² có công thức là: S² = Σi=1:n [(xi-X̄)² / (n-1)
>
>
>
> ⇔ S²/n = Σi=1:n [(xi-X̄)² / n(n-1)
>
>
>
> ⇔ S²(n-1)/n = Σi=1:n [(xi-X̄)² / n
>
>
>
> Tức là vế phải chính là [(n-1)/n] S²
>
>
>
> Vậy σ² = [(n-1)/n] S²
>
>
>
> Kết luận MLE của σ² là  [(n-1)/n] S²

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc bản chất của trade-off giữa bias và variance qua ví dụ MLE của phương sai chuẩn, tính toán chi tiết và tự suy dẫn lại đầy đủ cả MLE.
>
> **🟡 Minor issues**
>
> **1.** *"MSE_σ²((σ²)^_mse) = Var(S^2) + [Bias(S^2)]^2"*
>
> Nhầm ký hiệu ở dòng công thức tổng quát: viết 'Var(S^2) + [Bias(S^2)]^2' và nhãn '(σ²)^_mse' thay vì MSE của (σ²)^_mle, dù các bước thế số ngay bên dưới đã dùng đúng phương sai và bias của (σ²)^_mle.
>
> **2.** *"MSE của S^2: Tính theo định nghĩa: E[S^2 - σ²]^2 = Var(S^2) + Bias(S^2)"*
>
> Công thức phân rã MSE phải là Var + [Bias]^2 chứ không phải Var + Bias (dù với S^2 thì Bias = 0 nên kết quả không đổi).
>
> **3.** *"Thử làm lại cái [σ²]^_mse (tức MSE của normal variance σ²) của normal xem được không"*
>
> Lẫn lộn viết tắt giữa MSE và MLE ở câu mở đầu phần đạo hàm (sau đó giải tìm MLE của tham số).
>
> **4.** *"1/3 < n Và cái này luôn đúng vì kích thước của random sample ≥ 1."*
>
> Để mẫu số ở Var(S^2) = 2σ^4/(n-1) có nghĩa thì mẫu số n phải thỏa mãn n > 1 (tức n ≥ 2), không chỉ là n ≥ 1.
>
>
> **✓ Strengths**
> - Hiểu rất rõ nguyên lý đánh đổi: chấp nhận một lượng bias nhỏ để đổi lấy sự sụt giảm lớn hơn về phương sai, giúp tổng MSE nhỏ hơn.
> - Tự thực hiện đầy đủ và chính xác quá trình đạo hàm tìm ước lượng hợp lý cực đại (MLE) cho cả μ và σ² của phân phối chuẩn.
> - Chứng minh chặt chẽ bất đẳng thức so sánh MSE giữa ước lượng MLE và mẫu phương sai hiệu chỉnh S^2.
>
> **💡 Deeper notes**
> - Công thức Var(S^2) = 2σ^4/(n-1) phụ thuộc chặt chẽ vào giả định phân phối chuẩn (sử dụng tính chất phân phối Chi-bình phương (n-1)S^2/σ^2 ~ χ^2(n-1)); đối với các phân phối không chuẩn, công thức phương sai của S^2 sẽ phụ thuộc thêm vào hệ số nhọn (kurtosis) của tổng thể.

**🔗 See also:** [Example 7.2.11 — checking Hessian for normal log-likelihood](./72_method_of_finding_estimators.md#node-19nyc96)

<br>

<a id="node-3ym8o9h"></a>

###### MSE & bias — limitation: asymmetric penalties for scale parameters
<sub>MSE & độ chệch — hạn chế: phạt bất đối xứng đối với tham số tỉ lệ</sub>

<p align="center"><kbd><img src="assets/s0u6dt3cmw.png" width="80%"></kbd></p>

> [!NOTE]
> đại ý là dù ở trên ta vừa nói rằng mle estimator của σ² có MSE nhỏ hơn
> nhưng không có nghĩa là ta sẽ vội vàng bỏ cái unbiased estimator - S² đi
> vì dù nó có MSE lớn hơn, nhưng nó unbiased
>
>
>
> Một lập luận khác phải cân nhắc đó là, MSE có thể là thước đo tốt đối
> với location param, chứ chưa chắc tốt cho scale param.
>
>
>
> Lí do là vì MSE sẽ đánh giá (mức độ nghiêm trọng) như nhau đối với một
> over estimate và under estimate, dễ hiểu là vì nó square error lên. Thì điều
> này là chấp nhận được với location param vì đoán sai vị trí param theo kiểu
> lố quá hoặc bị hụt thì cũng như nhau do location parameters thì có thể mang
> giá trị từ -inf:inf 
>
>
>
> Nhưng với scale param thì khác. Vì scale param nó có tính chất ≥ 0
> Nên ví dụ như giá trị đúng là 5, thì một underestimate = 1 đáng lẽ phải có
> mức nghiêm trọng không kém một overestimate 1000. Nhưng MSE thì kiểu
> như lại cho rằng nó ít nghiêm trọng hơn vì error² chỉ có 4² so với 995².
>
>
>
> Nên MSE có xu hướng tha thứ cho underestimating hơn là overestimate
> (hiểu nôm na là nó ưu ái nhẹ tay với lỗi đoán thấp hơn thực tế mà nặng tay
> hơn với lỗi đoán cao hơn thực tế)
>
>
>
> Và nói chung là nếu dùng MSE để đánh giá thì ko có cái nào là tốt nhất cả.

<br>

<a id="node-evr547s"></a>

###### Example 7.3.4 — calculation: MSE of the MLE for Bernoulli parameter
<sub>Ví dụ 7.3.4 — tính toán: MSE của MLE cho tham số Bernoulli</sub>

<p align="center"><kbd><img src="assets/0yt1eef423bc.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, X1,...Xn là iid Bern(p). MSE của p^_mle (MLE của p) là gì? 
>
>
>
> Theo định nghĩa MLE của estimator W của θ là hàm theo θ, define bởi
> MSE_θ(W) = E[W - θ]²
>
>
>
> ⇨ MLE_p(p^) = E_p(p^ - p)² 
>
>
>
> p^_mle là gì?
>
>
>
> Lẽ dĩ nhiên để derive công thức của cái này thì ta sẽ dựa theo định nghĩa 
> của mle: p^_mle = argmax_p L(p|𝐱)
>
>
>
> Likelihood: L(p|𝐱) = Πi=1:n f(xi|p) = Πi=1:n p^xi(1-p)^(1-xi)
>
>
>
> Dùng bài toán tương đương (equivalent): maximize log L(p|𝐱) 
>
>
>
> = log Πi=1:n p^xi(1-p)^(1-xi) = Σi=1:n [log p^xi + log (1-p)^(1-xi)]
>
>
>
> = Σi=1:n [xi log p + (1-xi) log (1-p)]
>
>
>
> = Σi=1:n [xi log p] + Σi=1:n[(1-xi) log (1-p)]
>
>
>
> = log p Σi=1:n xi + log (1-p) Σi=1:n(1-xi)
>
>
>
> = log(p) nX̄ + log(1-p) n (1-X̄)
>
>
>
> Rồi, lấy đạo hàm theo p và cho nó bằng 0 (first order necessary condition):
>
>
>
> d/dp log L(p|𝐱) = 0
>
>
>
> ⇔ d/dp [log(p) nX̄ + log(1-p) n (1-X̄)] = 0
>
>
>
> ⇔ d/dp [log(p) nX̄] + d/dp [log(1-p) n (1-X̄)] = 0
>
>
>
> ⇔ nX̄ d/dp log(p) + n (1-X̄) d/dp log(1-p) = 0
>
>
>
> ⇔ nX̄ (1/p) + n (1-X̄) [-1/(1-p)] = 0
>
>
>
> ⇔ nX̄/p + n (X̄-1)/(1-p) = 0
>
>
>
> ⇔ nX̄/p = n(1-X̄)/(1-p)
>
>
>
> ⇔ nX̄(1-p) = np(1-X̄) 
>
>
>
> ⇔ nX̄ - npX̄ = np - npX̄
>
>
>
> ⇔ nX̄ = np
>
>
>
> ⇔ X̄ = p
>
>
>
> Vậy p^_mle, tức MLE của Bern(p) là X̄.
>
>
>
> E[X̄] = E[(ΣiXi)/n] = (Σi EXi)/n = (Σi p)/n = np/n = p (mà ta cũng biết không
> chỉ riêng gì Bern(p), với mọi distribution thì E(X̄) luôn bằng population
> mean) Nên X̄, là một unbiased estimator của μ.
>
>
>
> Vậy ở đây p^_mle, = X̄, sẽ là unbias estimator của p, tức Bias_p(p^_mse) = 0 
>
>
>
> Do đó quay lại bài toán, ta đang tính MSE của p^_mse:
>
>
>
> E_p[p^_mse - p]² = Var_p[p^_mse] + [Bias_p(p^_mse)]²
>
>
>
> = Var_p[p^_mse] + 0
>
>
>
> = Var_p[p^_mse] 
>
>
>
> = Var_p[X̄]
>
>
>
> Mà variance của sample mean thì mình nhớ công thức là σ²/n, tức population
> variance / n.
>
>
>
> Với X ~ Bern(p) thì Var(X) gì quên thì triển khai lại:
>
>
>
> VarX = E(X - EX)² = Σ{possible value x} (x - EX)²P(X=x)
>
>
>
> = (1-p)²p + (0-p)²(1-p)
>
>
>
> = (1-2p + p²)p + p² - p³
>
>
>
> = p - 2p² + p³ + p² - p³
>
>
>
> = p - p² = p(1-p)
>
>
>
> Vậy Var_p[Xbar] = p(1-p) / n, y như sách

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã tự suy luận chi tiết toàn bộ các bước từ tìm MLE, chứng minh tính không chệch đến tính phương sai của Bernoulli thay vì chỉ chấp nhận công thức có sẵn. Chỉ có vài lỗi gõ nhầm ký hiệu nhỏ giữa MLE và MSE cần lưu ý.
>
> **🟡 Minor issues**
>
> **1.** *"Theo định nghĩa MLE của estimator W của θ là hàm theo θ, define bởi MSE_θ(W) = E[W - θ]^2 ⇨ MLE_p(p^) = E_p(p^ - p)^2"*
>
> Nhầm lẫn ký hiệu khi viết từ: câu này đang nêu định nghĩa của MSE (Mean Squared Error), nhưng bạn lại viết nhầm thành 'định nghĩa MLE' và ký hiệu 'MLE_p(p^)'.
>
> **2.** *"E_p[p^_mse - p]^2 = Var_p[p^_mse] + [Bias_p(p^_mse)]^2"*
>
> Nhầm ký hiệu chỉ số dưới: đối tượng đang xét là ước lượng hợp lý cực đại p̂_mle chứ không phải p̂_mse.
>
>
> **✓ Strengths**
> - Tự thực hiện đầy đủ và chính xác đạo hàm hàm log-likelihood để tìm MLE của phân phối Bernoulli.
> - Chứng minh được tính không chệch của trung bình mẫu X̄ đối với kỳ vọng p.
> - Tự triển khai lại công thức tính phương sai của biến ngẫu nhiên Bernoulli từ định nghĩa kỳ vọng rất mạch lạc.
>
> **💡 Deeper notes**
> - Khi giải phương trình đạo hàm bằng 0 (FOC), về mặt lý thuyết chặt chẽ nên kiểm tra đạo hàm bậc hai (SOC) âm để khẳng định nghiệm là cực đại toàn cục trên (0, 1), cũng như lưu ý biên p = 0 hoặc p = 1 khi toàn bộ xi = 0 hoặc xi = 1.

<br>

<a id="node-91iu9k3"></a>

###### Example 7.3.4 — derivation: MSE of the Bayes estimator
<sub>Ví dụ 7.3.4 — dẫn giải: MSE của ước lượng Bayes</sub>

<p align="center"><kbd><img src="assets/qcu2dg2wmdj.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp: Cho Y = Σi Xi, tác giả đề nghị ta nhớ lại Bayes estimator có được từ ví dụ 7.2.14: p^B = (Y + α) / (α + β + n)
>
>
>
> Mình sẽ không derive lại cái này, nhưng ôn lại tí về Bayes estimator.
>
>
>
> Đầu tiên, phải nói về trường phái Bayesian statistic, có cái nhìn khác đối với parameter θ. Khác với trường phái cổ điển (classical statistic), coi θ là fixed nhưng unknown value. Để rồi hiểu biết về nó, sẽ được phản ánh trong giá trị của random sample, để rồi phân tích random sample ta sẽ chắt lọc được thông tin của θ.
>
>
>
> Thì với Bayesian statistic, ta coi θ là quantity of randomness, tức nôm na cũng là random variable luôn. Nên nó sẽ có distribution.
>
>
>
> Thế thì đại khái là khi chưa quan sát được giá trị của random sample 𝐗, thì bằng kinh nghiệm, experimenter sẽ cho rằng θ tuân theo một distribution nào đó. gọi là prior distribution π(θ)
>
>
>
> Sau khi quan sát được giá trị của random sample 𝐗 = 𝐱, ta sẽ update distribution của θ dựa trên thông tin này: gọi là posterior distribution, tức là nó sẽ là conditional pdf: π(θ|𝐱)
>
>
>
> Và công cụ ta sẽ dùng là Bayes theorem:
>
>
>
> π(θ|𝐱)= f(𝐱, θ) / π(θ) = f(𝐱|θ)π(θ) / f(𝐱)
>
>
>
> Với f(𝐱) có được bằng cách marginalizing joint pdf f(𝐱, θ) over mọi possible value của θ : f(𝐱) = ∫f(𝐱, θ)dθ
>
>
>
> ⇨ π(θ|𝐱) = f(𝐱|θ)π(θ) / ∫f(𝐱, θ)dθ
>
>
>
> ⇔ π(θ|𝐱) = f(𝐱|θ)π(θ) / ∫f(𝐱|θ)π(θ)dθ
>
>
>
> Thế thì, khi đã có posterior distribution, thì theo giáo sư Casella, một cách tiếp cận tự nhiên, là ta sẽ dùng mean của distribution để làm point estimator, đó chính là Bayes estimator. Nói một cách chính xác, thì đây là Bayes estimator mà minimize Bayes risk với loss function dùng squared error loss (nếu loss là absolute error loss thì Bayes estimator minimize Bayes risk sẽ là median của posterior)
>
>
>
> θ^\_B, được định nghĩa như sau:
>
>
>
> E\[θ\] với θ được xem như random variable \~ π(θ|𝐱)
>
>
>
> Dĩ nhiên, kí hiệu đúng sẽ là E\[θ|𝐱\], vì nó sẽ vẫn là hàm phụ thuộc 𝐱:
>
>
>
> E\[θ|𝐱\] = ∫-inf:inf θπ(θ|𝐱)dθ
>
>
>
> (ta sẽ thấy nó vẫn sẽ là estimator, vẫn tuân theo định nghĩa của estimator, đó là "any function of random sample")
>
>
>
> ====
>
>
>
> Quay lại đây, ta tính thứ MSE của Bayes estimator p^\_B:
>
>
>
> Theo định nghĩa thôi, ghi lại nhiều lần cho nhớ, MSE được định nghĩa là hàm theo θ, define bởi kì vọng của (θ^ - θ)²:
>
>
>
> ⇨ MSE_p(p^\_B) = E_p\[p^\_B - p\]²
>
>
>
> dùng công thức khai triển = Var\[p^\_B\] + \[Bias_p(p^\_B)\]²
>
>
>
> Và ôn lại luôn định nghĩa của Bias của estimator θ^ là hàm theo θ tính bởi E\[θ^\] - θ ⇨ Bias_p(p^\_B) = E\[p^\_B\] - p
>
>
>
> ... = Var\[(Y + α) / (α + β + n)\] + \[E\[p^\_B\] - p\]²
>
>
>
> = \[1/(α + β + n)²\] Var(Y + α) + \[E\[(Y + α) / (α + β + n)\] - p\]²
>
>
>
> = \[1/(α + β + n)²\] Var(Y) + \[E\[(Y + α)\] / (α + β + n) - p\]²
>
>
>
> = \[1/(α + β + n)²\] Var(Y) + \[(EY + Eα) / (α + β + n) - p\]²
>
>
>
> Trên đây chỉ là các identity: Var(c + X) = Var(X), Var(cX) = c²VarX
>
>
>
> Và với Y = Σi Xi ⇨ EY = Σi EXi = Σi p = np, và VarY = np(1-p) (ko khó để derive)
>
>
>
> = np(1-p)/(α + β + n)² + \[np + α) / (α + β + n) - p\]²
>
>
>
> Đây là kết quả trong sách.

<br>

<a id="node-7ow3v45"></a>

###### Example 7.3.4 — derivation: choosing prior hyper-parameters for constant MSE
<sub>Ví dụ 7.3.4 — dẫn giải: chọn siêu tham số tiên nghiệm để có MSE hằng</sub>

<p align="center"><kbd><img src="assets/oavevdteqcc.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp, tác giả cho rằng, nếu như ta không có một prior information tốt, thì
> ta có thể chọn α và β sao cho cái MSE của p^_B này là constant. Và không
> khó để giải ra α = β = √n/4 
>
>
>
> Là sao? Tức là ta muốn MSE_p(p^_B) = constant, không còn phụ thuộc p
>
>
>
> Thì có nghĩa là đạo hàm của MSE_p(p^_B), (again, nhớ, đây là hàm theo p) 
> đối với p sẽ bằng 0:
>
>
>
> Tính đạo hàm của E_p[p^B-p]:
>
>
>
> d/dp E_p[p^B-p] = d/dp {np(1-p)/(α + β + n)²  + [np + α) / (α + β + n) - p]²}
>
>
>
> = d/dp [np(1-p)/(α + β + n)²] + d/dp {[(np + α) / (α + β + n) - p]²}
>
>
>
> = d/dp [np(1-p)/(α + β + n)²] + d/dp {[(np + α) / (α + β + n) - p]²}
>
>
>
> = d/dp [np -np²] / (α + β + n)² + [(np + α) / (α + β + n) - p] { d/dp [(np + α) / (α + β + n) - p] }
>
>
>
> = (n - n2p) / (α + β + n)² 
>
>
>
> + [(np + α) / (α + β + n) - p] { d/dp [(np + α) / (α + β + n) - d/dp p]}
>
>
>
> = (n - n2p) / (α + β + n)² + [(np + α) / (α + β + n) - p] { n / (α + β + n) - 1}
>
>
>
> = (n - n2p) / (α + β + n)² + [(np + α) / (α + β + n) - p (α + β + n)/ (α + β + n)] { n / (α + β + n) - (α + β + n)/(α + β + n)}
>
>
>
> = (n - n2p) / (α + β + n)² + [(np + α) - p (α + β + n) ] / (α + β + n) [n  - (α + β + n)] / (α + β + n)
>
>
>
> = (n - 2np) / (α + β + n)² + [np + α - p α - p β - pn] / (α + β + n) [n  - α - β - n] / (α + β + n)
>
>
>
> = (n - 2np) / (α + β + n)² + [np + α - p α - p β - pn] [n - α - β - n] / (α + β + n)²
>
>
>
> ....
>
>
>
> Giải sẽ ra kết quả trên thôi, khi đó thể vô ta sẽ có E_p[p^_B - p]² là constant

<br>

<a id="node-cm8s96a"></a>

###### Example 7.3.4 — comparison: risk comparison between Bayes and MLE estimators
<sub>Ví dụ 7.3.4 — so sánh: so sánh rủi ro giữa ước lượng Bayes và MLE</sub>

<p align="center"><kbd><img src="assets/cp9ulns2sqt.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, cũng dễ hiểu. Đại ý là dựa vào cái hình này, trong đó vẽ MSE của p^_B
> và p^_mle. Với α = β = √n/4, vừa trên ta đã nói MSE_p(p^_B) là constant. Nó
> chính là cái đường nằm ngang trong hai đồ thị, còn MSE của p^_mle thì nó là
> cái hình quả núi.
>
>
>
> Có thể thấy, nếu n nhỏ (ví dụ = 4) thì VỚI PHẦN LỚN GIÁ TRỊ CỦA p (TẤT
> NHIÊN LÀ TA KO BIẾT p) THÌ MSE CỦA BAYES ESTIMATOR SẼ NHỎ HƠN
> MSE CỦA MLE ESTIMATOR. Và nó chỉ lớn hơn nếu  p rất gần 0 hoặc 1.
>
>
>
> Do đó mới nói trừ khi là ta biết chắc p rất gần 0 và 1 thì khi đó hẵng chọn
> MLE estimator, còn không thì nên dùng Bayes estimator.
>
>
>
> Còn ngược lại, khi n lớn thì trừ khi là biết khá chắc p ≈ 0.5 thì hẵng chọn
> Bayes estimator vì chỉ có trong khoảng này là nó có MSe thấp hơn MSe của
> MLE thôi
>
>
>
> Ví dụ này minh họa ta ý hồi nãy, là dù MSE có thể không giúp quyết định
> được cái nào là tốt hơn hẳn (uniformly better than other) nhưng nó cũng giúp
> cung cấp những thông tin hữu ích

<br>

<a id="node-hp56gbv"></a>

###### Equivariance — motivation: finding best estimator in equivariant class
<sub>Tính tương biến — động lực: tìm ước lượng tốt nhất trong lớp tương biến</sub>

<p align="center"><kbd><img src="assets/ab1h3ti793m.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đoạn này đại ý là, TRONG MỘT SỐ TÌNH HUỐNG, ĐẶC BIỆT LÀ KHI ESTIMATE LOCATION PARAMETERS, thì MSe có thể là tiêu chí hữu ích để giúp tìm ra BEST estimator trong một lớp các EQUIVARIANT ESTIMATOR.
>
>
>
> Chỗ này ôn lại một chút về khái niệm equivariant:
>
>
>
> Trong 6.4, mình học về cái gọi là Equivariant principle. Đại khái là vầy:
>
>
>
> Ví dụ như giả sử ta có random sample size 1, X \~ binomial(n, p), và ta dùng T(x), là một function, áp lên X, để có T(X) làm estimator cho p, và với observed value x của X, ta có T(x) là một estimate của p
>
>
>
> (những dòng này, thật ra nếu không nắm chắc các định nghĩa thì sẽ rất dễ lú, cụ thể là khi nói T(x) là một function, thì focus vào T, vào bản chất function, thì x ở đây chỉ là trang trí, là dummy variable, ta dùng T(u), T(v), gì cũng được. Và khi áp function này vào random sample X, mà ở đây size 1, nên viết thường thay vì 𝐗 = (X1,..Xn), thì ta sẽ có một statistic T(X), cũng là một estimator (cho θ, mà ở đây, ví dụ mình đang quan tâm p) vì định nghĩa của chúng về cơ bản là như nhau. Và với cái statistic / estimator / random variable T(X) này thì một giá trị cụ thể của nó, có được khi nhấn giá trị observed value vào, T(x) sẽ chính là một "point estimate" value của θ, thì x lúc này đóng vai quan trọng, là observed value của X chứ ko phải thằng ất ơ nào)
>
>
>
> Thế thì: Trong ví dụ này được tác giả dùng là vì rất dễ để minh họa cho equivariant principle. Đó là ta biết nếu X \~ binomial(n, p), có story là số Bern(p) trial success trong n iid Bern(p) trials. Thì Y = n - X, sẽ có story là số Bern(p) trial fail trong n iid Bern(p) trials. Và nếu lật lại, gọi failure là success, để success rate bây giờ là 1 - p thì Y sẽ là số Bern(1 - p) trial success trong n trial → Y \~ binomial(n, 1 - p).
>
>
>
> Rồi với X, \~ binomial(n, p), như trên đã nói, ta dùng T(X) estimator cho p, hay T(X)|X=x, hay T(x), estimate cho (giá trị của cụ thể) p.
>
>
>
> Tương tự, gọi T\*(Y) là estimator cho 1 - p, T\*(y) estimate cho 1 - p
>
>
>
> Thế thì, ta có:
>
>
>
> T(x) estimate p (1)
>
>
>
> T\*(y) = T\*(n - x) estimate 1 - p (2)
>
>
>
> ⇔ 1 - T\*(n - x) estimate p (3)
>
>
>
> Từ (1) (3) suy ra T(x) = 1 - T\*(n - x)
>
>
>
> ⇔ T\*(n - x) = 1 - T(x) (3)
>
>
>
> Và từ (1),(2),(3) ta sẽ có kết luận:
>
>
>
> T(x) estimate p ⇨ 1 - T(x) estimate 1 - p
>
>
>
> **T(x) estimate p ⇨ gbar(T(x)) estimate gbar(p)**
>
>
>
> Đây chính là minh họa cụ thể của phát biểu khái quát của Measurement Principle:
>
>
>
> **W(x) estimate θ ⇨ gbar(W(x)) estimate gbar(θ) = θ' (I)**
>
>
>
> ====
>
>
>
> Rồi, tiếp, ở trong ví dụ này, ta thấy T(x) estimate p, T\*(y) = T\*(n-x) estimate 1-p
>
>
>
> Thì dễ thấy QUY TRÌNH SUY LUẬN PHẢI GIỐNG NHAU, là vì X \~ binomial thì Y cũng \~ binomial. X muốn infer p cũng tương đương Y muốn infer 1 - p. Nên quy trình phải giống nhau. Nên T phải giống T\*.
>
>
>
> Và đây cũng chính là vế thứ hai của Equivariance Principle: Formal priciple, nói nói rằng, nếu bài toán có chung cấu trúc toán học (formal structure), bao gồm: giống parameter space Θ, giống không gian các family các distribution, và vài ý nữa. Thì quy trình suy luận phải giống nhau. Tức là ở đây, T phải giống T\*
>
>
>
> Do đó, như đã nói ở trên: HÀM T, cũng phải chính là T\*
>
>
>
> Để từ đó T(z) = T\*(z) với mọi z.
>
>
>
> Và áp dụng vào đây ta sẽ có T\*(y) = T(y) ⇔ T\*(n - x) = T(n - x)
>
>
>
> Vậy thì, ta có: Từ (2) T\*(y) = T\*(n - x) estimate 1 - p
>
>
>
> ⇨ T(n - x) estimate 1 - p luôn
>
>
>
> Vậy T(x) estimate p ⇨ T(n - x) estimate 1 - p
>
>
>
> Với g(u) = n - u, gbar(v) = 1 - v
>
>
>
> Vậy **T(x) estimate p ⇨ T(g(x)) estimate gbar(p)**
>
>
>
> Và ta sẽ có phát biểu khái quát của Formal Principle mà trong case này áp dụng cụ thể với g(u) = n - u, gbar(v) = 1 - v:
>
>
>
> **W(x) estimate θ ⇨ W(g(x)) estimate gbar(θ) = θ' (II)**
>
>
>
> **Và kết hợp (I) và (II) ta sẽ dễ hiểu rằng:**
>
>
>
> **gbar(W(x)) = W(g(x))**

<br>

<a id="node-6tq0d74"></a>

###### Equivariance — example: equivariant estimators in location families
<sub>Tính tương biến — ví dụ: ước lượng tương biến trong họ vị trí</sub>

<p align="center"><kbd><img src="assets/pmkrg4ahb6d.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, qua ví dụ này, ta có X1,....Xn là iid f(x - θ). Là sao nhỉ?
>
>
>
> Đây là cái liên quan đến location family đã học ở chap 3. Đại khái là  f(x)
> là standard member của family với location zero. thì f(x - θ) sẽ tạo nên
> pdf của các thành viên khác trong family mà distribution có chung dạng
> nhưng khác location (location = θ). Và X1,...Xn là random sample có
> population là thành viên của family này.
>
>
>
> Rồi, tiếp thầy nói để estimator W(X1,...Xn) thỏa W(g_a(𝐱)) = gbar_a(W(x))
> thì .... Dừng lại tí, vì đã bỏ 1 bữa, ta có thể đã quên, hoặc ko còn nhớ chính
> xác cái này là sao. Mình sẽ ôn lại lần nữa.
>
>
>
> Trước tiên, đây là công thức khái quát của Equivariance Principle.
>
>
>
> Nó có hai phần (ý), nói rằng:
>
>
>
> Measurement principle và Formal principle
>
>
>
> Measurement principle nói đại ý là nếu ta có liên hệ Y = g(X), mang tính cách
> chỉ là biến đổi thước đo. Ví dụ X là đo (lấy giá trị quan sát được) theo cm, để
> g(.) chuyển gía trị quan sát đó ra inch để có Y (tức x, và y là hai bộ quan sát
> chỉ khác nhau thước đo) thì nguyên tắc measurement principle nói rằng việc
> suy luận về θ từ chúng phải có liên hệ với nhau.
>
>
>
> Lấy ví dụ X ~ binomial(n, p). Ta dùng T(x) để estimate p. (1)
>
>
>
> Thì nếu đặt Y = n - p, thì ta đã biết: 
>
>
>
> X có story là số Bern(p) trial success in n iid trials. 
>
>
>
> Thì dĩ nhiên Y = n - X là số Bern(p) failure in n iid trials. Bằng cách coi failure
> (có tỉ lệ xảy ra là 1 - p) là success, thì Y cũng là số trial success trong chuỗi
> n iid Bern(1 - p) trials → Y ~ binomial(1 - p)
>
>
>
> Rồi, gọi T*(Y) estimator cho (1-p), hay, T*(y) estimate 1 - p.
>
>
>
> ⇔ 1 - T*(y) estimate p (2)
>
>
>
> Từ (1)(2) ⇨ T(x) = 1 - T*(y) ⇔ T*(y) = 1 - T(x)
>
>
>
> Vậy (2) ⇔ 1 - T(x) estimate 1 - p
>
>
>
> Vậy ở đây T(x) estimate p ⇨ 1 - T(x) estimate 1 - p.
>
>
>
> hay T(x) estimate p ⇨ gbar(T(x)) estimate gbar(p)
>
>
>
> Khái quát lên W(𝐱) estimate θ ⇨ gbar(W(𝐱)) estimate gbar(θ)
>
>
>
> Đây chính là phát biểu khái quát của Measurement Principle.
>
>
>
> ====
>
>
>
> Tiếp, ta có X ~ binomial(n, p), T(X) estimator cho p.
>
>
>
> còn Y ~ binomial(n, 1 - p), T*(Y) estimator cho 1 - p.
>
>
>
> Thì theo formal principle, vì đây là hai bài toán có chung cấu trúc toán học,
> nên quy trình suy luận phải giống nhau. Tức là:
>
>
>
> T(z) = T*(z) với mọi z.
>
>
>
> Vậy T*(y) = T(y) ⇔ T*(n - x) = T(n - x)
>
>
>
> Vậy T*(y) estimate 1 - p ⇔ T(n - x) estimate 1 - p.
>
>
>
> Vậy T(x) estimate p ⇨ T(n - x) estimate 1 - p
>
>
>
> khái quát: W(𝐱) estimate θ ⇨ W(g(𝐱)) estimate gbar(θ)
>
>
>
> Đây là phát biểu khái quát của Formal Principle.
>
>
>
> Tổng hợp lại ta có:
>
>
>
> W(𝐱) estimate θ ⇨ gbar(W(𝐱)) estimate gbar(θ)
>
>
>
> W(𝐱) estimate θ ⇨ W(g(𝐱)) estimate gbar(θ)
>
>
>
> Kết luận W(g(𝐱)) = gbar(W(𝐱))
>
>
>
> =====
>
>
>
> Và suy ngẫm một chút ý nghĩa của cái này:
>
>
>
> Đó là khi ta transform (of measurement) observed data g(x), thì kết quả
> suy luận từ đó (W(g(x))) sẽ giống như ta thực hiện suy luận từ data gốc W(x)
> và thực hiện biến đổi: gbar(W(x)).
>
> Rồi, quay lại đây, đại khái là: tác giả nói, xét g_a(x1, ...xn) = (x1 + a, ...,xn + a)
> thì ta sẽ có một group of transformations: 
>
>
>
> G = {g_a(x): -inf < a < inf} 
>
>
>
> Thì nếu như W(𝐗) mà thỏa W(x1,..xn) + a = W(x1 + a, ...xn + a) thì nó sẽ thỏa
> W(g_a(𝐱)) = gbar_a(W(𝐱)) và từ đó nó được gọi là equivariant estimator with
> respect to G.
>
>
>
> Vậy thì trước tiên cần ôn lại, định nghĩa của group of transformation: Đại ý nó là 
> tập mà: 
>
>
>
> 1) Nếu một thành viên g ∈ G sao cho g map x với g(x) thì tồn tại g' ∈ G làm ngược
> lại chuyện đó: g' map g(x) thành x.
>
>
>
> 2) Nếu g map x với g(x) và g' map g(x) với g'(g(x)) thì cũng tồn tại g'' = map x với
> g'(g(x)).
>
>
>
> Kiểm tra xem G = {g_a(x): -inf < a < inf} với g_a(x1, ...xn) = (x1 + a, ..., xn + a) 
> có phải là thỏa group of transformation không:
>
>
>
> Giả sử g_a map x = (x1,... xn) với g_a(x) = x1 + a, ... xn + a) thì có tồn tại thành
> viên nào khác làm ngược lại không? Có:
>
>
>
> Đó là g_(-a)(x) = x1 - a,...xn - a). Rõ ràng:
>
>
>
> g_(-a) ∈ G, và g_(-a)(g_a(x)) = x1 + a - a,...xn + a - a = x1, ..xn. Vậy nó đã map
> g_a(x) về ngược lại thành x.
>
>
>
> nếu có g_a map x thành (x + a) và g_b map x thành x + b thì có tồn tại thành
> viên g_c map x thành x + a + b: Có đó chính là g_(a+b)
>
>
>
> Cuối cùng nó có chứ identity. Đơn giản là g_a với a = 0. g_a(x) = x.
>
>
>
> Vậy thì G trên gọi là group of transformation. và g_a thuộc G sẽ thỏa mãn cái
> gọi là transformation of measurement.
>
>
>
> Nhờ đó, với y = g(x) thì nếu mà W thỏa tính chất này W(g_a(x)) = gbar_a(W(x)). 
> thì W sẽ được gọi là equivariant estimator.
>
>
>
> Giống như T (cũng = T*) trong ví dụ của binomial vậy, vì nó thỏa hai điều kiện
> của equivariante measurement.
>
> Vậy có thể check lại vì sao phải thỏa 7.3.2 thì mới là equivariant estimator wrt G?
>
>
>
> Là vì: Yêu cầu là thoả cái này W(g_a(x)) = gbar_a(W(x)).
>
>
>
> Vậy gbar_a là cái gì?
>
>
>
> cho rằng X ~ f(x - θ), tức location θ. Và ta có Y = g_a(X) = X + a
>
>
>
> Transformation theorem:
>
>
>
> fY(y) = fX(x) |dx/dy| = fX(y - a) * |1| = fX(y - a) (cũng là fX(x)|x=y-a) = f(x - θ)|x=y-a 
>
>
>
> = f(y - a - θ)
>
>
>
> Mà f là pdf của thành viên chuẩn, có location = 0, nên f(y - a - θ) là pdf của thành
> viên có location a + θ.
>
>
>
> Như vậy, X có location θ, Y = g_a(X) có location θ + a
>
>
>
> Như vậy trong trường hợp này gbar_a(u) = u + a.
>
>
>
> Dẫn đến để mà estiamator W thỏa mãn là equivariant estimator thì:
>
>
>
> Điều kiện khái quát: W(g_a(x)) = gbar_a(W(x)) sẽ cụ thể trở thành:
>
>
>
> W(x + a) = W(x) + a
>
>
>
> hay W(x1 + a,...xn + a) = W(x1, ..xn) + a
>
>
>
> Đây chính là 7.3.2
>
> Rồi, thế thì với các estimator này (equivariant estimator wrt group of 
> transformation) thì MSE của chúng sẽ là:
>
>
>
> MSE của estimator W, như đã biết, là function of θ: MSE_θ(W)
>
>
>
> = E_θ[W(X) - θ]² 
>
>
>
>
> Áp dụng W(X1 + a,...,Xn + a) = W(X1, ..Xn) + a
>
>
>
> ⇔ W(X1,...,Xn) = W(X1 + a,...,Xn + a) - a
>
>
>
> ..= E_θ[W(X1 + a,...,xn + a) - a - θ]²
>
>
>
> Chọn a = - θ
>
>
>
> ..= E_θ[W(X1 - θ,...,Xn - θ) + θ - θ]²
>
>
>
> = E_θ[W(X1 - θ,...,Xn - θ)]²
>
>
>
> = ∫-inf:inf....∫-inf:inf [W(x1 - θ,...,xn - θ)]² fX1,..Xn(x1,..xn) d𝐱
>
>
>
> = ∫-inf:inf....∫-inf:inf [W(x1 - θ,...,xn - θ)]² Πi=1:n fXi(xi) dxi
>
>
>
> = ∫-inf:inf....∫-inf:inf [W(x1 - θ,...,xn - θ)]² Πi=1:n f(xi - θ) dxi
>
>
>
> Đặt ui = xi - θ 
>
>
>
> = ∫-inf:inf....∫-inf:inf [W(u1,...,un)]² Πi=1:n f(ui) dui
>
>
>
> Và kết quả này không phụ thuộc θ, mà là constant.
>
>
>
> Do đó có thể dùng MSE để sắp xếp các estimator và tìm ra cái có
> MSE nhỏ nhất.
>
>
>
> Có nghĩa là: trong các estimator thỏa tính chất là equivariant estimator
> w.r.t group of transformation G = {g_a(x): -inf < a < inf}. g_a(𝐱) = (𝐱 + a)
> thì bằng cách chọn a = θ, thì MSE của chúng không phụ thuộc θ.Và
> từ đó ta có thể tìm ra cái có MSE nhỏ nhất.
>
>
>
> Nên dĩ nhiên đây là solution của bài toán tối ưu có ràng buộc:
>
>
>
> minimize E_θ[(W(X1,...Xn) - θ)]² subject to  W(x1,..xn) + a = W(x1 + a,...
> xn + a)

<br>

<a id="node-z12msux"></a>

###### Definition 7.3.7 — motivation: why no uniformly best estimator exists globally
<sub>Định nghĩa 7.3.7 — động lực: tại sao không tồn tại ước lượng tốt nhất toàn cục</sub>

<p align="center"><kbd><img src="assets/w0fzsnz357t.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, tác giả nhắc lại một nhận định đã nói ở phần trước: Rằng với
> MSE (với tư cách là thước đo đánh giá estimator) thì không có cái nào 
> là tốt nhất cả. Mà lí do chính là bởi vì: Cái class of all estimator, (tạm dịch
> là tập hợp mọi estimator) là quá rộng, qúa lớn.
>
>
>
> Dừng một chút, nhớ lại định nghĩa của estimator: Là ANY function of random
> sample: W(X1,...Xn). Thì ta có thể hiểu ý trên, vì trong phần nói về định nghĩa
> của estimator, tác giả cũng đã nói, định nghĩa này rất vague (mơ hồ), và theo
> đó thì rất khó để xác định, nên xây dựng estimator như thế nào, từ đó mới
> dẫn đến các phương pháp xây dựng estimator mà điển hình là 3 cái đã học:
> method of moment, mle và Bayes.Vậy thì nay, với việc đánh giá estimator,
> thì nguyên nhân khiến MSE khó giúp tìm ra best estimator cũng vì tập các
> estimator quá lớn. Tác giả lấy ví dụ, nếu θ thật sự = 7, thì cái stupid (như 
> valid) estimator θ^ = 7 đương nhiên sẽ có mse = 0, tức là rất tốt. Và có có
> valid là định nghĩa của estimator không? ⇨ Có, đó vẫn là function of sample,
> và ở đây nó là W(X1,...Xn) = 7. Nhưng rõ ràng là θ^ = 7 không phải là good
> estimator nếu θ thật sự là 100.
>
>
>
> Do đó, mới nói đến một cách để làm cho bài toán tìm best estimator trở nên
> tractable (bớt cồng kềnh), đó là ta sẽ GIỚI HẠN PHẠM VI TÌM KIẾM LẠI,
> THU NHỎ CLASS OF ESTIMATOR LẠI.
>
>
>
> MÀ MỘT CÁCH PHỔ BIẾN ĐẦU TIÊN LÀ CHỈ TÌM TRONG CÁC UNBIASED
> ESTIMATOR

<br>

<a id="node-8ya7lh1"></a>

###### Definition 7.3.7 — idea: restricting search to unbiased estimators
<sub>Định nghĩa 7.3.7 — Ý tưởng: giới hạn tìm kiếm trong các ước lượng không chệch</sub>

<p align="center"><kbd><img src="assets/10qet338lg5r.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì nếu như ta tìm kiếm trong các unbiased estimator. mà như đã biết,
> điều này có nghĩa là với unbiased estimator W thì: E_θ(W) = θ, và MSE
> của nó chỉ còn là bằng variance của nó: MSE_θ(W) = Var(W) + [Bias_θ(W)]² 
>
>
>
> = Var(W)
>
>
>
> Nên giả sử ta có W1, W2 là unbiased estimator, thì việc so sánh giữa MSE của
> chúng trở thành việc so sánh Variance của chúng. Và việc tìm best unbiased
> estimator chỉ là tìm cái nào có variance nhỏ nhất.
>
>
>
> Nhưng đại ý là, cách này nó mang tính chất rộng hơn, không chỉ là tìm best
> unbiased estimator. Mà ví dụ như ta có một class các estimator sao cho 
> biased của chúng đều giống nhau:
>
>
>
> C_τ = {W: E_θW = τ(θ) (đồng nghĩa Bias_θ(W) = τ(θ) - θ)}
>
>
>
> thì khi đó chênh lệnh MSE của chúng cũng chỉ là chênh lệch của variance:
>
>
>
> E_θ(W1 - θ)² - E_θ(W2 - θ)² = Var_θ(W1) - Var_θ(W2)
>
>
>
> Và việc tìm kiếm trong C_τ sẽ cho ta cái có MSE nhỏ nhất trong số những cái
> có cùng độ bias (tức cũng là cùng mean E_θ(W))

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Giải thích rất rõ ràng và chính xác, kết nối khéo léo các khái niệm về MSE, độ lệch, và phương sai cho cả ước lượng không thiên vị và lớp ước lượng tổng quát hơn. Để hoàn thiện hơn nữa, việc đề cập rõ ràng thuật ngữ "Ước lượng không thiên vị có phương sai tối thiểu đồng nhất (UMVUE)" khi thảo luận về "ước lượng không thiên vị tốt nhất" sẽ bổ sung tính đầy đủ.

<br>

<a id="node-oexdyyk"></a>

###### Definition 7.3.7 — definition: uniformly minimum variance unbiased estimator
<sub>Định nghĩa 7.3.7 — định nghĩa: ước lượng không chệch có phương sai cực tiểu đều</sub>

<p align="center"><kbd><img src="assets/xbjqa7f428.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có định nghĩa của uniform minimum variance unbiased estimator of τ(θ)
>
>
>
> Đó là nếu W\* thỏa: E\_θ(W\*(X)) = τ(θ), với mọi θ. Và với mọi estimator W khác có E\_θ(W) = τ(θ) thì Var\_θ(W\*(X)) ≤ Var\_θ(W(X)) ∀θ. Thì khi đó W\* được gọi là uniform minimum variance unbiased estimator of τ(θ)
>
>
>
> Mình phải hiểu thế này, đây là định nghĩa khái quát và nó bao gồm cả với unbiased estimator of θ: Khi xét τ(θ) = θ, thì ta có định nghĩa của uniform minimum variance unbiased estimator of θ: Là xét W\* sao cho E\_θ(W\*(X)) = θ với mọi θ. Và trong số những estimator W có E\_θ(W(X)) = θ thì W\* là có variance nhỏ nhất.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Bạn đã giải thích định nghĩa về ước lượng không chệch có phương sai tối thiểu đồng nhất (UMVUE) rất chính xác và đầy đủ. Việc làm rõ cả trường hợp tổng quát τ(θ) và trường hợp đặc biệt τ(θ) = θ cho thấy sự hiểu biết sâu sắc về khái niệm này.

<br>

<a id="node-0ecqsqo"></a>

###### Example 7.3.8 — statement: X̄ and S² as unbiased Poisson estimators
<sub>Ví dụ 7.3.8 — phát biểu: X̄ và S² là ước lượng không chệch Poisson</sub>

<p align="center"><kbd><img src="assets/qsarlh6u28f.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tác giả cho biết việc tìm best unbiased estimator (giả sử có tồn tại) cũng ko phải là chuyện dễ, vì nhiều lí do mà ta sẽ minh họa bởi ví dụ sau
>
>
>
> Đầu tiên, X1,...Xn là iid Pois(λ) và X̄ và S² là sample mean và sample variance.
>
>
>
> Thì ta biết với X \~ Pois(λ) thì EX = λ và Var(X) = λ. Nên theo theorem 5.2.6 thì E\_λ(X̄) = λ, và E\_λ(S²) = λ. Chỗ này là sao nhỉ:
>
>
>
> Dễ hiểu thôi, theo theorem 5.2.6 (xem link) thì EX̄ = μ (population mean) và E(S²) = σ² (tức population variance).
>
>
>
> Nên ở đây mean và variance đều là λ thì E\_λ(X̄) = λ và E\_λ(S²) = λ
>
>
>
> Mà theo định nghĩa của unbiased estimator of θ, thì
>
>
>
> biased\_θ(W(𝐗)) = E\_θ(W(𝐗)) - θ,
>
>
>
> và khi biased\_θ(W(𝐗)) = 0 tức E\_θ(W(𝐗)) = θ thì W gọi là unbiased estimator
>
>
>
> nên với trường hợp này cả X̄ và S² đều là unbiased estimator của λ

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, giải thích rõ ràng và chính xác lý do tại sao cả trung bình mẫu và phương sai mẫu đều là ước lượng không chệch của tham số Poisson thông qua định lý tổng quát.
>
> **✓ Strengths**
> - Giải thích chính xác vì sao định lý 5.2.6 áp dụng được nhờ việc trung bình và phương sai của phân phối Poisson đều bằng λ.
> - Trình bày chuẩn xác định nghĩa độ chệch (bias) và điều kiện để một ước lượng là không chệch.
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ chuẩn, độ chệch thường được viết là Bias_θ(W) thay vì dạng tính từ 'biased_θ'.
> - Ví dụ này mở đầu cho thấy một tham số có thể có nhiều hơn một ước lượng không chệch (cả X̄ và S²), do đó bài toán tiếp theo là phải tìm ước lượng không chệch có phương sai nhỏ nhất (UMVUE).

**🔗 See also:** [Theorem 5.2.6 — statement: mean and variance of X̄ and S²](./52_of_random_variables_from_a_random_sample.md#node-411jdqg)

<br>

<a id="node-m43gtj6"></a>

###### Example 7.3.8 — motivation: combining unbiased estimators and need for bounds
<sub>Ví dụ 7.3.8 — động lực: tổ hợp ước lượng không chệch và nhu cầu cận dưới</sub>

<p align="center"><kbd><img src="assets/jj7irlu8v3h.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là như vậy với việc X̄ và S² đều là unbiased estimator của λ 
> để xem cái nào tốt hơn, ta sẽ so sánh variance.
>
>
>
> Nhưng tại đây ta sẽ thấy việc tìm variance của S² là khá dài dòng và
> rắc rối.
>
>
>
> Và rồi, ngay cả khi ta chứng minh được X̄ có variance thấp hơn S²
> thì ta sẽ thấy rằng bằng cách combine X̄ và S² với bộ hệ số tổng 
> bằng 1, thì ta cũng có vô số estimator khác cũng có bias = 0:
>
>
>
> W_a (X̄, S²) = aX̄ + (1-a)S²
>
>
>
> (nhớ rằng, X̄, S² thực chất là X̄(𝐗), S²(𝐗), và W_a trên là ta 
> apply function lên hai estimator / statistic thì cũng ra một estimator/statistic
> mới)
>
>
>
> Và E_λ(W_a) = E[aX̄ + (1-a)S²] = aEX̄ + (1-a) ES² = aλ + (1-a)λ
>
>
>
> = λ 
>
>
>
> Và như vậy lại đặt ra vấn đề là trong vô số những cái unbiased estimator
> của λ này thì cái nào là tốt nhất đây.
>
>
>
> Do đó, cần phải có một CÁCH TIẾP CẬN TOÀN DIỆN HƠN. Đại khái là
> cách làm đó là, 
>
>
>
> Giả sử đang tìm best unbiased estimator của τ(θ), thì nếu ta có thể tìm ra 
> một CẬN DƯỚI CỦA VARIANCE CỦA MỌI UNBIASED ESTIMATOR, kí
> hiệu là B(θ). Rồi sau đó, chỉ ra Var_θ (W*) = B(θ) thì khi đó đương nhiên
> dễ hiểu W* sẽ là best unbiased estimator

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác, mạch lạc và nắm bắt trọn vẹn tư tưởng dẫn dắt của giáo trình từ việc so sánh phương sai cục bộ sang sự cần thiết của một cận dưới toàn diện (Cramér–Rao Lower Bound).
>
> **✓ Strengths**
> - Nắm vững lý do tại sao việc chỉ so sánh từng cặp ước lượng không hiệu quả (sự tồn tại của vô số tổ hợp tuyến tính W_a không chệch).
> - Tự diễn giải và kiểm tra lại tính không chệch của tổ hợp tuyến tính W_a một cách chính xác.
> - Hiểu đúng bản chất của phương pháp chặn dưới phương sai: nếu một ước lượng không chệch đạt được cận dưới phương sai của mọi ước lượng không chệch thì nó chính là ước lượng tốt nhất.
>
> **💡 Deeper notes**
> - Phương pháp cận dưới này chính là Cramér–Rao Lower Bound (CRLB); ước lượng không chệch đạt được cận dưới này được gọi là UMVUE (Uniformly Minimum Variance Unbiased Estimator).
> - Cần lưu ý rằng việc áp dụng cận dưới Cramér–Rao đòi hỏi một số điều kiện chính quy (regularity conditions) của hàm mật độ/hàm xác suất f(x|θ), ví dụ như tập giá trị hỗ trợ (support) không phụ thuộc vào tham số θ.

<br>

<a id="node-1qs416c"></a>

###### Theorem 7.3.9 — statement: cramér-Rao lower bound inequality
<sub>Định lý 7.3.9 — phát biểu: bất đẳng thức chặn dưới Cramér-Rao</sub>

> ▶ **Video 1/2** bắt đầu ở note này (note 19/63) · [Video 2 ↓](#node-6hjlvs1) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/8o8pvitfgzi.png" width="80%"></kbd></p>

> [!NOTE]
> Cramer-Rao inequality, cho X1,...Xn là random sample với pdf f(𝐱|θ), và W(𝐗) = W(X1,...Xn) là ANY estimator THỎA:
>
>
>
> d/dθ E\_θ W(𝐗) = ∫\_𝒳 ∂/∂θ \[W(𝐱)f(𝐱|θ)\]d𝐱
>
>
>
> và Var\_θ(W(𝐗)) &lt; infinity
>
>
>
> Thì Var\_θ(W(𝐗)) ≥ \[d/dθ E\_θ\[W(𝐗)\]²\] / \[E\_θ\[(∂/∂θ log f(𝐗|θ))²\]\]
>
>
>
> ---

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=-SLkW13UqYQ)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú đã nắm đúng nội dung cốt lõi và các điều kiện của định lý Cramer-Rao. Cần chú ý cách đặt dấu bình phương ở tử số để tránh nhầm lẫn giữa đạo hàm của kỳ vọng bình phương và bình phương của đạo hàm kỳ vọng.
>
> **🟡 Minor issues**
>
> **1.** *"[d/dθ E_θ[W(𝐗)]²]"*
>
> Ký hiệu này dễ gây hiểu lầm thành đạo hàm theo θ của E[W(X)²]. Theo định lý, tử số phải là bình phương của toàn bộ biểu thức đạo hàm kỳ vọng: [d/dθ E_θ[W(𝐗)]]² hay (d/dθ E_θ W(𝐗))².
>
>
> **✓ Strengths**
> - Nêu đầy đủ và chính xác hai điều kiện chính quy: khả vi dưới dấu tích phân và phương sai hữu hạn.
> - Mẫu số biểu diễn đúng kỳ vọng của bình phương score function (thông tin Fisher).
>
> **💡 Deeper notes**
> - Nếu ước lượng W(X) là ước lượng không chệch cho θ (tức E_θ[W(X)] = θ), tử số sẽ bằng 1, khi đó bất đẳng thức trở thành Var_θ(W(X)) ≥ 1 / I(θ).
> - Điều kiện đổi thứ tự đạo hàm và tích phân thường phụ thuộc vào việc miền giá trị (support) của f(x|θ) không phụ thuộc vào tham số θ.

**🔗 See also:** [Definition 10.1.11 — attaining the Cramér-Rao lower bound](./101_point_estimation.md#node-bgijdqy) · [CRLB calculation — meaning: fisher information and information inequality](#node-ihoar4m) · [Variance of MLEs — overview of estimation via Fisher information](./101_point_estimation.md#node-iwgmm5t) · [Example 10.2.1 — criterion 1: efficiency under normality](./102_robustness.md#node-3pctii6) · [Section 10.3.2 — role of asymptotic normality of MLE](./103_hypothesis_testing.md#node-l86tt7u)

<br>

<a id="node-puo4qgq"></a>

###### Theorem 7.3.9 — proof (1/2): cauchy-Schwarz inequality for random variables
<sub>Định lý 7.3.9 — chứng minh (1/2): bất đẳng thức Cauchy-Schwarz cho biến ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/p2gue37clnp.png" width="80%"></kbd></p>

> [!NOTE]
> Để hiểu chứng minh, đầu tiên ta sẽ nhớ lại Cauchy-Schwarz Inequality
>
>
>
> \[Cov(X,Y)\]² ≤ Var(X)Var(Y)
>
>
>
> Cái này đã học trong Stat110 với giáo sư Joe Blizstein, nhưng lúc đó mình học dạng của nó là |E(XY)| ≤ √\[E(X²)E(Y²)\]
>
>
>
> Trong bài giảng đó gs cũng không chứng minh, chỉ nói về sự liên quan của nó với tính chất của correlation giữa X, Y sẽ luôn có giá trị từ -1 tới 1.
>
>
>
> Thế thì ta sẽ chứng minh như sau:
>
>
>
> Gọi U = X - EX ⇨ E\[U²\]  = E\[(X - EX)²\] = VarX
>
>
>
> Tương tự V = Y - EY, ⇨ E\[V²\] = VarY
>
>
>
> Cov(X,Y) = E\[(X-EX)(Y-EY)\] = chính là E\[UV\]
>
>
>
> ---
>
>
>
> Vậy cái cần chứng minh chính là: \[E(UV)\]² ≤ E\[U²\]E\[V²\]
>
>
>
> Tiếp, xét biểu thức (tU + V)², đương nhiên ≥ 0
>
>
>
> nên E\[(tU + V)²\] cũng ≥ 0
>
>
>
> ⇔ E\[t²U² + V² + 2tUV\] ≥ 0
>
>
>
> ⇔ E\[t²U²\] + E\[V²\] + E\[2tUV\] ≥ 0
>
>
>
> ⇔ t² E\[U²\] + E\[V²\] + 2t E\[UV\] ≥ 0
>
>
>
> Vế trái là hàm bậc hai, để nó luôn ≥ 0 thì phương trình 'vế trái' = 0 phải vô nghiệm hoặc có nghiệm duy nhất.
>
>
>
> ⇔ biệt thức (B² - 4AC) ≤ 0
>
>
>
> ⇔ (2E\[UV\])² - 4E\[U²\]E\[V²\] ≤ 0
>
>
>
> ⇔ 4E\[UV\]² ≤ 4E\[U²\]E\[V²\]
>
>
>
> ⇔ E\[UV\]² ≤ E\[U²\]E\[V²\]
>
>
>
> ⇔ \[Cov(X,Y)\]² ≤ VarX VarY
>
>
>
> Chứng minh xong.
>
>
>
> Nên cái mấu chốt là bắt đầu từ (tU + V)² ≥ 0 với U = X - EX, V = Y - EY.
>
>
>
> Nói thêm, để dấu bằng xảy ra thì cần B² = 4AC
>
>
>
> ⇔ E\[UV\]² = E\[U²\]E\[V²\]

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã tự hoàn thiện chứng minh bất đẳng thức Cauchy-Schwarz cho hiệp phương sai bằng phương pháp xét tam thức bậc hai không âm rất chuẩn xác và mạch lạc.
>
> **🟡 Minor issues**
>
> **1.** *"Vế trái là hàm bậc hai, để nó luôn ≥ 0 thì phương trình 'vế trái' = 0 phải vô nghiệm hoặc có nghiệm duy nhất."*
>
> Lập luận này ngầm giả định hệ số bậc hai $E[U^2] > 0$ (tức $\text{Var}(X) > 0$). Nếu $\text{Var}(X) = 0$ ($X$ là hằng số hầu chắc), tam thức bị suy biến, dù vậy khi đó bất đẳng thức hiển nhiên đúng ($0 \le 0$).
>
>
> **✓ Strengths**
> - Chứng minh bất đẳng thức Cauchy-Schwarz qua tam thức bậc hai $E[(tU + V)^2] \ge 0$ và biệt thức $\Delta \le 0$ rất chính xác.
> - Liên kết chuẩn xác giữa dạng tổng quát $|E(UV)| \le \sqrt{E(U^2)E(V^2)}$ với bất đẳng thức hiệp phương sai bằng phép biến đổi $U = X - EX, V = Y - EY$.
>
> **💡 Deeper notes**
> - Về dấu bằng: Khi $\Delta = 0$, tồn tại nghiệm $t_0$ làm $E[(t_0 U + V)^2] = 0$, nghĩa là $t_0 U + V = 0$ hầu chắc, tương ứng với việc $Y$ là một hàm tuyến tính affine của $X$ ($Y = aX + b$ hầu chắc), giải thích vì sao hệ số tương quan $|	ext{Corr}(X,Y)| = 1$.

<br>

<a id="node-bevjtm7"></a>

###### Theorem 7.3.9 — proof (2/2): deriving Cramér-Rao bound using Cauchy-Schwarz
<sub>Định lý 7.3.9 — chứng minh (2/2): dẫn xuất chặn Cramér-Rao qua Cauchy-Schwarz</sub>

<p align="center"><kbd><img src="assets/30zehffwxrx.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/06owshmujab5.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, khi đã hiểu cái nguồn gốc của Cauchy-Schwarz inequality, ta không lăn tăn về nó nữa, áp dụng thôi. Đây sẽ là cái gốc để chứng minh theorem Cramer-Rao này:
>
>
>
> Viết lại Cauchy-Schwarz inequality:
>
>
>
> \[Cov(A,B)\]² ≤ VarA VarB
>
>
>
> ⇔ VarA ≥ \[Cov(A,B)\]² / VarB
>
>
>
> Giờ ta sẽ chọn A là W(𝐗), và B là ∂/∂θ log f(𝐗|θ). Dừng lại chút: Là vì inequality trên là nói về / áp dụng cho hai random variable X, Y bất kì. Và W(𝐗), như đã biết, cũng là một random variable, có được bằng cách apply function W(.) lên random variable vector 𝐗.
>
>
>
> Còn ∂/∂θ log f(𝐗|θ)? Đầu tiên nên hiểu nó là ∂/∂θ \[log f(𝐱|θ)\], là đạo hàm log f(𝐱|θ) theo θ, nó sẽ vẫn là một hàm g(𝐱|θ) nào đó. Xong ta áp hàm này lên random variable vector 𝐗, dĩ nhiên được ∂/∂θ log f(𝐗|θ) sẽ vẫn là một random variable
>
>
>
> Vậy ta có: Var\[W(𝐗)\] ≥ \[Cov(W(𝐗),∂/∂θ log f(𝐗|θ))\]² / Var\_θ\[∂/∂θ log f(𝐗|θ)\]
>
>
>
> Thế thì vì cái mình cần chứng minh là:
>
>
>
> Var\_θ\[W(𝐗)\] ≥ {d/dθ E\_θ\[W(𝐗)\]}² / E\_θ\[(∂/∂θ log f(𝐗|θ)²\]
>
>
>
> nên ta sẽ xem:
>
>
>
> i) Cov {W(𝐗) , ∂/∂θ log f(𝐗|θ)} có phải là d/dθ E\_θ W(𝐗)
>
>
>
> ii) Var\_θ\[∂/∂θ log f(𝐗|θ)\] có phải là E\_θ\[(∂/∂θ log f(𝐗|θ)²\]
>
>
>
> ---
>
>
>
> Ta sẽ xét cái d/dθ E\_θ W(𝐗):
>
>
>
> Thế thì theo cái tính chất ta có estimator W(𝐗) thỏa:
>
>
>
> d/dθ E\_θ W(𝐗) = ∫\_𝒳 ∂/∂θ \[W(𝐱)f(𝐱|θ)\]d𝐱
>
>
>
> W(𝐱), đối với đạo hàm theo θ, là constant, đưa ra ngoài đạo hàm:
>
>
>
> ∂/∂θ \[W(𝐱)f(𝐱|θ)\] = W(𝐱) ∂/∂θ \[f(𝐱|θ)\]
>
>
>
> .. = ∫\_𝒳 W(𝐱) ∂/∂θ\[f(𝐱|θ)\] d𝐱
>
>
>
> nhân và chia đi cho f(𝐱|θ
>
>
>
> ..= ∫\_𝒳 \[W(𝐱) ∂/∂θ\[f(𝐱|θ)\] / f(𝐱|θ)\] f(𝐱|θ) d𝐱
>
>
>
> Ta thấy cái này thì cái ta có sẽ có dạng ∫\_𝒳 h\_θ(𝐱) f(𝐱|θ)d𝐱 , với h\_θ(𝐱) = W(𝐱) ∂/∂θ\[f(𝐱|θ)\] / f(𝐱|θ)
>
>
>
> Do đó cái ta có chính là E\_θ\[h\_θ(𝐗)\]
>
>
>
> vậy d/dθ E\_θ W(𝐗) = E\_θ \[W(𝐗) ∂/∂θ\[f(𝐗|θ)\] / f(𝐗|θ)\]
>
>
>
> Rồi, xét cái W(𝐗) ∂/∂θ \[f(𝐗|θ)\] / f(𝐗|θ) cũng không khó để thấy nó chính là:
>
>
>
> = W(𝐗) ∂/∂θ log f(𝐗|θ)
>
>
>
> (vì dùng chain rule, ∂/∂θ log f(𝐗|θ) = ∂/∂\[f(𝐗|θ)\] log f(𝐗|θ) . ∂/∂θ f(𝐗|θ) = \[1/f(𝐗|θ)\] ∂/∂θ\[f(𝐗|θ) = ∂/∂θ\[f(𝐗|θ)\] / f(𝐗|θ))
>
>
>
> Vậy, d/dθ E\_θ W(𝐗) = E\_θ \[W(𝐗) \[∂/∂θ log f(𝐗|θ)\]\],
>
>
>
> nhưng cái ta cần là Cov(W(𝐗), \[∂/∂θ log f(𝐗|θ)\]), mà công thức của cái này sẽ cần thêm
>
>
>
> E\[W(𝐗)\] E\[∂/∂θ log f(𝐗|θ)\]\].
>
>
>
> Vì sao, vì ta nhớ công thức Cov(X,Y) = EXY - EXEY:
>
>
>
> Ôn lại nhanh Cov(X,Y) = E\[(X - EX)(Y - EY)\] = E\[XY - (EX)Y - XEY + EXEY\]
>
>
>
> = E\[XY\] - E\[(EX)Y\] - EXEY + E\[EXEY\]
>
>
>
> = E(XY) - EXEY
>
>
>
> Vậy ta cần thêm E\[W(𝐗)\] E\[∂/∂θ log f(𝐗|θ)\]\] để từ đó có:
>
>
>
> E\_θ \[W(𝐗) \[∂/∂θ log f(𝐗|θ)\]\] - E\[W(𝐗)\] E\[∂/∂θ log f(𝐗|θ)\]\] = Cov(W(𝐗), \[∂/∂θ log f(𝐗|θ)\])
>
>
>
> Tuy nhiên ta sẽ chứng minh cái term thứ 2 cần thêm này bằng 0, để suy ra E\_θ \[W(𝐗) \[∂/∂θ log f(𝐗|θ)\]\] chính là Cov(W(𝐗), \[∂/∂θ log f(𝐗|θ)\])
>
>
>
> Chứng minh E\[W(𝐗)\] E\[∂/∂θ log f(𝐗|θ)\]\] bằng 0: Bằng cách dùng kết qủa đang có: d/dθ E\_θ W(𝐗) = E\_θ \[W(𝐗) \[∂/∂θ log f(𝐗|θ)\]\],
>
>
>
> Và áp dụng nó với W(𝐗) = 1, vì kết quả này luôn đúng với mọi W thỏa 7.3.4, và W(𝐗) = 1 là một cái thỏa (mà ta sẽ nói ở sau), nên phải đúng với W(𝐗) = 1:
>
>
>
> d/dθ E\_θ \[1\] = E\_θ \[\[∂/∂θ log f(𝐗|θ)\]\],
>
>
>
> ⇔ d/dθ \[1\] = E\_θ \[\[∂/∂θ log f(𝐗|θ)\]\],
>
>
>
> ⇔ 0 = E\_θ \[∂/∂θ log f(𝐗|θ)\]
>
>
>
> Vậy E\[W(𝐗)\] E\[∂/∂θ log f(𝐗|θ)\]\] cũng = 0
>
>
>
> Và như vậy d/dθ E\_θ W(𝐗) = E\_θ \[W(𝐗) \[∂/∂θ log f(𝐗|θ)\]\]
>
>
>
> = E\_θ \[W(𝐗) \[∂/∂θ log f(𝐗|θ)\]\] - E\[W(𝐗)\] E\[∂/∂θ log f(𝐗|θ)\]\]
>
>
>
> = Cov(W(𝐗), \[∂/∂θ log f(𝐗|θ)\])
>
>
>
> Vậy chứng minh xong ý thứ 1): Cov {W(𝐗) , ∂/∂θ log f(𝐗|θ)} đúng là d/dθ E\_θ W(𝐗)
>
>
>
> ---
>
>
>
>
>
> Tiếp, cái (ii): E\_θ\[(∂/∂θ log f(𝐗|θ)²\] có phải là Var\_θ\[∂/∂θ log f(𝐗|θ)\] :
>
>
>
> Thì rõ ràng, vì:
>
>
>
> Var\_θ\[∂/∂θ log f(𝐗|θ)\] = E\[(∂/∂θ log f(𝐗|θ)\]² - (E\[(∂/∂θ log f(𝐗|θ)\])² (dùng công thức Var(X) = E(X²) - (EX)²)
>
>
>
> = E\[(∂/∂θ log f(𝐗|θ)\]² - (0)² (ở trên đã chứng minh E\_θ \[∂/∂θ log f(𝐗|θ)\] = 0)
>
>
>
> = E\[(∂/∂θ log f(𝐗|θ)\]²
>
>
>
> Vậy là đã chứng minh xong.
>
>
>
> Tóm tắt:
>
>
>
> a) Bắt đầu với Cauchy-Schwarz inequality \[Cov(X,Y)\]² ≤ VarX VarY
>
>
>
> ⇔ VarX ≥ \[Cov(X,Y)\]² / VarY
>
>
>
> b) Áp dụng nó với W(𝐗) (trong vai X) và \[∂/∂θ log f(𝐗|θ)\] (trong vai Y)
>
>
>
> Để có Var\[W(𝐗)\] ≥ \[Cov(W(𝐗), ∂/∂θ log f(𝐗|θ))\]² / Var\_θ\[∂/∂θ log f(𝐗|θ)\]
>
>
>
> c) Và sau đó ta chứng minh:
>
>
>
> Cov {W(𝐗), ∂/∂θ log f(𝐗|θ)} chính là d/dθ E\_θ\[W(𝐗)\]
>
>
>
> Var\_θ\[∂/∂θ log f(𝐗|θ)\] chính là E\_θ\[(∂/∂θ log f(𝐗|θ)²\]
>
>
>
> ---
>
>
>
> Vì sao W(𝐗) = 1 thỏa 7.3.4:
>
>
>
> d/dθ E\_θ W(𝐗) = ∫\_𝒳 ∂/∂θ \[W(𝐱) f(𝐱|θ)\] d𝐱
>
>
>
> Vế trái = ∫\_𝒳 ∂/∂θ \[1 f(𝐱|θ)\] d𝐱 = ∫\_𝒳 ∂/∂θ f(𝐱|θ) d𝐱
>
>
>
> = ∂/∂θ ∫\_𝒳 f(𝐱|θ) d𝐱
>
>
>
> = ∂/∂θ \[1\] = 0
>
>
>
> Vế phải: d/dθ E\_θ \[1\] = d/dθ \[1\] = 0
>
>
>
> Vậy W(𝐗) = 1 thỏa 7.3.4

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự diễn giải mạch lạc và chính xác từng bước biến đổi của chứng minh Bất đẳng thức Cramér-Rao từ Bất đẳng thức Cauchy-Schwarz.
>
> **✓ Strengths**
> - Hiểu rõ bản chất ngẫu nhiên của score function ∂/∂θ log f(X|θ) khi áp dụng hàm này lên vector ngẫu nhiên X.
> - Chứng minh chặt chẽ việc kỳ vọng của score function bằng 0 bằng cách thế W(X) = 1 vào đẳng thức đạo hàm.
> - Tự tái hiện đầy đủ mối liên hệ giữa tích kỳ vọng, hiệp phương sai và phương sai mà không bỏ qua bước trung gian nào.
>
> **💡 Deeper notes**
> - Phép chia cho Var(Y) trong Cauchy-Schwarz đòi hỏi giả định ngầm là Var_θ[∂/∂θ log f(X|θ)] > 0 (Thông tin Fisher dương và hữu hạn).
> - Điều kiện hoán đổi dấu tích phân và đạo hàm (7.3.4) đòi hỏi miền giá trị (support) của f(x|θ) không được phụ thuộc vào tham số θ.

**🔗 See also:** [Approximate MLE intervals — asymptotic distribution of MLE and variance](./104_interval_estimation.md#node-tsuffya)

<br>

<a id="node-6hjlvs1"></a>

###### CRLB calculation — lemma 7.3.10: cramér-Rao bound under iid sampling
<sub>Tính toán CRLB — bổ đề 7.3.10: chặn Cramér-Rao với mẫu iid</sub>

> ▶ **Video 2/2** bắt đầu ở note này (note 22/63) · [↑ Video 1](#node-1qs416c) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/5wrp50izsy8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/46ix6b9edzd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/35nmglnw5fl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ri9v61m217d.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, nếu các samples độc lập (mình hiểu là random variable X1,...Xn trong random sample độc lập, thì cái kì vọng trong mẫu số sẽ trở thành chỉ dính tới các univariate:
>
>
>
> Dễ hiểu thôi: Bổ đề này nói rằng nếu ta có iid X1,...Xn và W(𝐗) thỏa các điều kiện của Theorem Cramer Rao thì ta sẽ có kết quả 7.3.10
>
>
>
> Thế thì ta chỉ cần bắt đầu với Cramer Rao:
>
>
>
> Var\_θ\[W(𝐗)\] ≥ {d/dθ E\_θ\[W(𝐗)\]}² / E\_θ\[(∂/∂θ log f(𝐗|θ)²\]
>
>
>
> Và xét cái mẫu số ở vế phải E\_θ\[(∂/∂θ log f(𝐗|θ))²\]:
>
>
>
>
>
> = E\_θ{\[ ∂/∂θ log fX1,..Xn(X1,...Xn|θ) \]²}
>
>
>
> = E\_θ{\[ ∂/∂θ log Πi fXi(Xi|θ) \]²} (do iid, tách joint pdf thành tích marginal pdf)
>
>
>
> = E\_θ{\[ ∂/∂θ Σi log fXi(Xi|θ) \]²} (log AB = log A + log B)
>
>
>
> = E\_θ{\[ Σi ∂/∂θ log fXi(Xi|θ)\]²} (đưa đạo hàm vào trong tổng)
>
>
>
> = E\_θ{Σi \[∂/∂θ log fXi(Xi|θ)\]² + Σi≠j (∂/∂θ log fXi(Xi|θ)) (∂/∂θ log fXj(Xj|θ)) } (khai triển cái bình phương
>
>
>
> = E\_θ{Σi \[∂/∂θ log fXi(Xi|θ)\]²} + E\_θ { Σi≠j \[∂/∂θ log fXi(Xi|θ)\] \[∂/∂θ log fXj(Xj|θ) } (tách kì vọng ra dùng linearity)
>
>
>
> = Σi { E\_θ\[\[∂/∂θ log fXi(Xi|θ)\]²\] } + Σi≠j { E\_θ\[∂/∂θ log fXi(Xi|θ) ∂/∂θ log fXj(Xj|θ) } (đưa kì vọng vô tổng dùng linearity)
>
>
>
>  Và vì tính độc lập, tức Xi, Xj i khác j, độc lập, thì hai cái rv ∂/∂θ log f(Xi|θ) và ∂/∂θ log f(Xj|θ) cũng độc lập
>
>
>
> ⇨ E\_θ\[∂/∂θ log fXi(Xi|θ) ∂/∂θ log fXj(Xj|θ)\] = E\_θ\[∂/∂θ log fXi(Xi|θ)\] E\_θ\[∂/∂θ log fXj(Xj|θ)\]
>
>
>
> (fXi(.|θ) cũng bằng fXj(.|θ) = f(.|θ) do tính identically distributed)
>
>
>
> = Σi E\_θ\[(\[∂/∂θ log fXi(Xi|θ)\]²\] + Σi≠j E\_θ\[∂/∂θ log f(Xi|θ)\] E\_θ\[∂/∂θ log f(Xj|θ) \]
>
>
>
> và theo 7.3.8 E\_θ\[∂/∂θ log f(Xj|θ)\] = 0, E\_θ\[∂/∂θ log f(Xi|θ)\] = 0
>
>
>
> ---
>
>
>
> Vậy chỉ còn Σi E\_θ\[\[∂/∂θ log fXi(Xi|θ)\]²\]
>
>
>
> = Σi E\_θ\[(∂/∂θ log f(Xi|θ)²\]
>
>
>
> Và E\_θ\[(∂/∂θ log f(Xi|θ)²\], với i bằng bao nhiêu thì cũng ra constant, và nó đều giống nhau, vì đều là đang tính:
>
>
>
> Eg(Xi) với g(Xi) = (∂/∂θ log f(Xi|θ)², thì theo lotus nó sẽ
>
>
>
> = ∫-inf:inf (∂/∂θ log f(xi|θ)² f(xi|θ) dxi
>
>
>
> Và kết quả sẽ giống nhau với mọi i, vì hàm trong tích phân giống nhau, và range tích phân giống nhau.
>
>
>
> nên kết quả là
>
>
>
> n E\_θ\[(∂/∂θ log f(X|θ)²\]. Chứng minh xong.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=mmxIShXvbTU)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, bạn đã tự suy luận và giải thích từng bước biến đổi toán học của hệ quả Cramér-Rao cho mẫu i.i.d một cách mạch lạc, chính xác và đầy đủ trực giác.
>
> **✓ Strengths**
> - Hiểu rất rõ và diễn giải chi tiết từng bước: từ tính chất logarit, khai triển bình phương tổng, đến việc sử dụng tính độc lập để triệt tiêu các số hạng chéo covariance.
> - Chứng minh bổ trợ bằng viết tay cho kết quả E[score] = 0 (7.3.8) thông qua quy tắc chuỗi và hoán đổi đạo hàm - tích phân rất chuẩn xác.
> - Lập luận chặt chẽ về lý do tại sao các số hạng trong tổng bình phương bằng nhau thông qua định lý LOTUS và tính identically distributed (phân phối đồng nhất).
>
> **💡 Deeper notes**
> - Việc hoán đổi dấu đạo hàm ∂/∂θ và dấu tích phân để suy ra E[∂/∂θ log f(X|θ)] = 0 đòi hỏi điều kiện chính quy (regularity condition), cụ thể là tập giá trị (support) của f(x|θ) không được phụ thuộc vào θ (điều này đã được giả định trong Theorem 7.3.9).
> - Trong biểu thức tích phân của LOTUS, biến x_i là biến giả (dummy variable of integration), do đó kết quả tích phân không đổi theo chỉ số i khi hàm mật độ f(x|θ) đồng nhất.

<br>

<a id="node-ihoar4m"></a>

###### CRLB calculation — meaning: fisher information and information inequality
<sub>Tính toán CRLB — Ý nghĩa: thông tin Fisher và bất đẳng thức thông tin</sub>

<p align="center"><kbd><img src="assets/1cun9hlm3bo.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là tác giả nói dù Cramer - Rao Lower Bound được state với biến liên tục nhưng dĩ nhiên có thể apply với biến rời rạc, thì yêu cầu sẽ là có thể đổi chỗ sum và đạo hàm.
>
>
>
> Một cái nữa là, nói về cái đại lượng E\_θ\[(∂/∂θ log f(𝐗|θ))²\] được gọi là **information number** hoặc **Fisher information**. Và nó phản ánh **giá trị chặn dưới của variance của best unbiased estimator of θ**. Ta sẽ có chặn của variance càng nhỏ nếu như thông tin càng lớn.
>
>
>
> Thử nghĩ về điều này: CRLB là chặn dưới cho phương sai của một estimator. Mà với estimator, ta muốn phương sai của nó nhỏ, vì sẽ phản ánh độ biến động của ước lượng nhỏ. Vậy ta sẽ muốn cái chặn dưới này càng nhỏ càng tốt, vì như vậy có nghĩa là phương sai của estimator có thể đạt mức nhỏ, chứ ngược lại, nếu ta có cái chặn dưới mang giá trị lớn thì đồng nghĩa là phương sai của estimator ko thể nhỏ hơn mức đó được, tức là phương sai lớn. Và nếu phương sai của ước lượng nhỏ, thì thông tin ta có về θ sẽ lớn (ko chắc = phương sai lớn = thông tin ít). Do đó chặn dưới nhỏ thì thông tin lớn. Nên E\_θ\[(∂/∂θ log f(𝐗|θ))²\] được gọi là thông tin Fisher vì nó càng lớn thì CRLB sẽ càng nhỏ.
>
>
>
> ---
>
>
>
> Một ý nữa, khi học sang chương 10 (xem link - Score test...) thì tác giả Casella định nghĩa cái ∂/∂θ log f(𝐗|θ) là score statistic. Và có thể hiểu hàm số ∂/∂θ log f(𝐱|θ) được gọi là score function.
>
>
>
> ---
>
>
>
> Một ý nữa, đó là, một phiên bản mở rộng hơn của Cramer-Rao inequality gọi là **Information Inequality**, trong đó, ta sẽ dỡ bỏ mọi assumption đới với candidate estimator, và thay bằng giả định đối với density bên dưới. Và cái này tỏ ra rất hữu ích trong việc so sánh các estimator.
>
>
>
> Rồi, tóm lại đến đây ta có:
>
>
>
> Với mọi hàm khả vi τ(θ), thì ta đã có chặn dưới cho variance của bất kì estimator W thỏa 7.3.4 và E\_θ(W) = τ(θ). Và cái bound chỉ phụ thuộc τ(θ) và f(x|θ). Mọi candidate estimator thỏa E\_θ(W) = τ(θ) (tức là unbiased estimator của τ(θ)) và có variance đạt mức này đều sẽ là BEST UNBIASED ESTIMATOR CỦA τ(θ)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác nội dung tài liệu và thể hiện trực giác sâu sắc về mối quan hệ giữa thông tin Fisher và chặn dưới Cramér-Rao.
>
> **✓ Strengths**
> - Nắm rõ điều kiện mở rộng từ biến liên tục sang biến rời rạc là đổi chỗ tích phân/vi phân thành chuỗi tổng/vi phân.
> - Lập luận trực giác rất chuẩn xác về lý do thông tin Fisher càng lớn thì chặn dưới phương sai (CRLB) càng nhỏ.
> - Tóm tắt đầy đủ khái niệm Bất đẳng thức Thông tin tổng quát và điều kiện để một ước lượng không chệch trở thành Best Unbiased Estimator (UMVUE).
>
> **💡 Deeper notes**
> - Đối với trường hợp biến rời rạc, tài liệu có lưu ý thêm điều kiện ngầm định là hàm pmf f(x|θ) tuy không khả vi theo x nhưng bắt buộc phải khả vi theo tham số θ.

**🔗 See also:** [Theorem 7.3.9 — statement: cramér-Rao lower bound inequality](#node-1qs416c) · [Theorem 10.1.12 — statement and asymptotic normality](./101_point_estimation.md#node-n1mqtrr) · [Theorem 10.1.12 — proof via Taylor expansion of score](./101_point_estimation.md#node-ucl78tu) · [Variance of MLEs — delta method variance approximation](./101_point_estimation.md#node-2mwxabg) · [Variance of MLEs — application to binomial sample proportion](./101_point_estimation.md#node-ct81g3i) · [Example 10.2.1 — criterion 1: efficiency under normality](./102_robustness.md#node-3pctii6) · [Score intervals — definition and asymptotic normality](./104_interval_estimation.md#node-k8b5j5h) · [Score test — definition and zero mean of score statistic](./103_hypothesis_testing.md#node-wzyceag)

<br>

<a id="node-sttybm4"></a>

###### CRLB calculation — lemma 7.3.11: second derivative form of Fisher information
<sub>Tính toán CRLB — bổ đề 7.3.11: dạng đạo hàm bậc hai của thông tin Fisher</sub>

<p align="center"><kbd><img src="assets/l9etumf177j.png" width="80%"></kbd></p>

> [!NOTE]
> Thêm một bổ đề nữa, giúp tính toán ví dụ sau.
>
>
>
> Đại khái nói là nếu pdf/pmf f(x|θ) thỏa:
>
>
>
> d/dθ Eθ(∂/∂θ log f(X|θ) = ∫∂/∂θ\[(∂/∂θ log f(x|θ)) f(x|θ)\] dx
>
>
>
> (và với exponential family thì điều kiện này luôn đúng) ta có thể có kết quả:
>
>
>
> E\_θ\[(∂/∂θ log f(X|θ))²\] = - E\_θ\[∂²/∂θ² log f(X|θ)\]
>
>
>
> ---
>
>
>
> Chứng minh (cũng là bài tập 7.39):
>
>
>
> Bắt đầu với score statistic: 
>
>
>
> ∂/∂θ log f(X|θ) = (∂/∂f log f) ∂/∂θ f(X|θ) = (1/f(X|θ)) ∂/∂θ f(X|θ)
>
>
>
> ⇒ E\[∂/∂θ log f(X|θ)\] = E\[(1/f(X|θ)) ∂/∂θ f(X|θ)\],
>
>
>
> = ∫(1/f(x|θ)) ∂/∂θ f(x|θ) f(x|θ)dx (theo LOTUS)
>
>
>
> = ∫∂/∂θ f(x|θ)dx
>
>
>
> = ∂/∂θ ∫f(x|θ)dx (đổi chỗ đạo hàm tích phân)
>
>
>
> = ∂/∂θ {1} = 0
>
>
>
> Vậy E\[∂/∂θ log f(X|θ)\] = 0
>
>
>
> ⇒ ∂/∂θ E\[∂/∂θ log f(X|θ)\] = 0
>
>
>
> ⇔ ∫∂/∂θ\[(∂/∂θ log f(x|θ)) f(x|θ)\] dx = 0 (dùng điều kiện của 7.3.11)
>
>
>
> ⇔ ∫{∂/∂θ\[∂/∂θ log f(x|θ)\] f(x|θ) + (∂/∂θ log f(x|θ)) ∂/∂θ f(x|θ)\] dx = 0 
>
>
>
> ⇔ ∫∂/∂θ\[∂/∂θ log f(x|θ)\] f(x|θ) dx + ∫(∂/∂θ log f(x|θ)) ∂/∂θ f(x|θ) dx = 0 
>
>
>
> ⇔ ∫∂/∂θ\[∂/∂θ log f(x|θ)\] f(x|θ) dx = - ∫(∂/∂θ log f(x|θ)) ∂/∂θ f(x|θ) dx  
>
>
>
> ⇔ ∫\[∂²/∂θ² log f(x|θ)\] f(x|θ) dx = - ∫(∂/∂θ log f(x|θ)) (1/f) ∂/∂θ f(x|θ) f dx  
>
>
>
> ⇔ ∫\[∂²/∂θ² log f(x|θ)\] f(x|θ) dx = - ∫(∂/∂θ log f(x|θ)) (∂/∂θ log f(x|θ)) f dx  
>
>
>
> ⇔ E\[∂²/∂θ² log f(X|θ)\] = - ∫(∂/∂θ log f(x|θ))² f(x|θ) dx  
>
>
>
> ⇔ E\[∂²/∂θ² log f(X|θ)\] = - E\[(∂/∂θ log f(X|θ))²\]
>
>
>
> ⇔ E\[(∂/∂θ log f(X|θ))²\] = - E\[∂²/∂θ² log f(X|θ)\]

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, bạn không chỉ tóm tắt đúng bổ đề mà còn tự thực hiện chứng minh chi tiết và chính xác cho Bài tập 7.39.
>
> **✓ Strengths**
> - Trình bày và chứng minh trọn vẹn kết quả của Bổ đề 7.3.11 (đẳng thức thông tin Fisher).
> - Áp dụng chính xác quy tắc đạo hàm tích và biến đổi hàm log để suy ra kỳ vọng bằng 0 trước khi vi phân.
>
> **💡 Deeper notes**
> - Bước hoán đổi dấu tích phân và đạo hàm ∫ ∂/∂θ f(x|θ) dx = ∂/∂θ ∫ f(x|θ) dx đòi hỏi điều kiện chính quy (regularity condition), chẳng hạn như miền xác định (support) của f(x|θ) không phụ thuộc vào θ.

**🔗 See also:** [Variance of MLEs — delta method variance approximation](./101_point_estimation.md#node-2mwxabg) · [Theorem 10.1.12 — proof via Taylor expansion of score](./101_point_estimation.md#node-ucl78tu) · [Asymptotics of M-estimators — efficiency tradeoff: ARE vs MLE](./102_robustness.md#node-wzfdc2h) · [Theorem 10.3.1 — statement and Taylor expansion proof](./103_hypothesis_testing.md#node-d1so0li) · [Score test — definition and zero mean of score statistic](./103_hypothesis_testing.md#node-wzyceag) · [Score test — variance and asymptotic normality of score statistic](./103_hypothesis_testing.md#node-xudioev) · [Approximate MLE intervals — asymptotic distribution of MLE and variance](./104_interval_estimation.md#node-tsuffya) · [Score intervals — definition and asymptotic normality](./104_interval_estimation.md#node-k8b5j5h)

<br>

<a id="node-ter8ib4"></a>

###### CRLB calculation — example 7.3.12: applying CRLB to Poisson sample
<sub>Tính toán CRLB — ví dụ 7.3.12: áp dụng CRLB cho mẫu Poisson</sub>

<p align="center"><kbd><img src="assets/7x0n396z6ed.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, áp dụng Cramer-Rao inequality, ta quay lại ví dụ 7.3.8:
>
>
>
> Ở đây, ta đang estimator của λ, tức coi như τ(λ) = λ.
>
>
>
> Nói lại một chút bối cảnh của ví dụ này, ta có sample X \~ Pois(λ) và có hai unbiased estimator của λ là X̄(𝐗) và S²(𝐗) (đều có E\_λ\[X̄(𝐗)\] = λ và E\_λ\[S²(𝐗)\] = λ
>
>
>
> ---
>
>
>
> Vậy thì **việc tính variance của S² rất cồng kềnh**, dù tính vẫn được, và so sánh variance của X̄ thì sẽ cho phép ta chốt được cái nào là best unbiased estimator của λ.
>
>
>
> Nhưng nay với Cramer-Rao inequality, ta có công cụ tổng quát và tốt hơn: Đại ý là nói ngắn gọn. nó cho ta tính ra một cái chặn dưới của variance của các unbiased estimator W của τ(θ) (tức là E\_θ\[W(𝐗)\] = τ(θ))
>
>
>
> Để rồi, **nếu variance của W\* bằng chặn dưới này thì W\* chính là the best unbiased estimator của τ(θ)**.
>
>
>
> ---
>
>
>
> Dẫn lại Cramer - Rao inequality với iid case :
>
>
>
> Var\_θ (W(𝐗)) ≥ \[d/dθ E\_θ\[W(𝐗)\] \]² / nE\_θ \[(∂/∂θ log f(X|θ))²\]
>
>
>
> viết bằng lời cho dễ: bình phương đạo hàm theo θ của E\_θ\[W(𝐗)\] chia Fisher information (kì vọng của bình phương score ∂/∂θ log f(𝐗|θ)).
>
>
>
> Tử số: Xét d/dθ E\_θ\[W(𝐗)\]
>
>
>
> thì ở đây phải hiểu cái này là: ta có E\_θ\[W(𝐗)\] sẽ là một function theo θ, gọi là h(θ), rồi ta sẽ lấy đaọ hàm theo θ, tất nhiên vẫn ra một hàm theo θ. Vậy ở đây nếu xét W(𝐗), là unbiased estimator của τ(θ), thì đương nhiên E\_θ\[W(𝐗)\] = τ(θ).
>
>
>
> Và trong ví dụ này, ta đang xét unbiases estimator của λ, tức τ(λ) = λ. Lấy đạo hàm theo λ, ta có τ'(λ) = 1 (vẫn là hàm theo λ, có điều là constant function)
>
>
>
> Vậy ở tử số là 1² = 1.
>
>
>
> ---
>
>
>
> Mẫu số: Ta cần tính nE\_θ \[(∂/∂θ log f(X|θ))²\]
>
>
>
> Thì để bớt cồng kềnh, ta dùng bổ đề trên, có thể áp dụng ở đây vì Pois là thuộc exponential familiy
>
>
>
> ⇨ E\_θ \[(∂/∂θ log f(X|θ))²\] = - E\_θ\[∂²/∂θ² log f(X|θ)\]
>
>
>
> Nên áp dụng với poison:
>
>
>
> E\_λ \[(∂/∂λ log f(X|λ))²\] = - E\_λ \[∂²/∂λ² log f(X|λ)\]
>
>
>
> ⇨ (1) = - nE\_λ \[∂²/∂λ² log (e^-λ λ^X / X!)\]
>
>
>
> = - nE\_λ \[∂²/∂λ² \[log e^-λ + log λ^X - log X!\]\]
>
>
>
> = - nE\_λ \[∂²/∂λ² (log e^-λ) + ∂²/∂λ² (log λ^X) - ∂²/∂λ² (log X!)\]
>
>
>
> = - nE\_λ \[∂²/∂λ² (-λ) + ∂²/∂λ² (X log λ) - 0\]
>
>
>
> = - nE\_λ \[0 + X ∂²/∂λ² \[log λ\]
>
>
>
> = - nE\_λ \[X ∂/∂λ (1/λ)\]
>
>
>
> = - nE\_λ \[X(-1/λ²)\]
>
>
>
> = nE\_λ (X/λ²)
>
>
>
> = nE\_λ \[X/λ²\] 
>
>
>
> = n (λ / λ²)
>
>
>
> = n / λ
>
>
>
> Vậy Var\_λ W ≥ λ / n: với bất kì estimator nào của λ thì phương sai của nó đều không dưới n/λ 
>
>
>
> Và do đó Var\_λ X̄ = λ / n nên ta kết luận ngay X̄ là best unbiased estimator mà khỏi phải tính Var\_λ của S² làm gì.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, trình bày mạch lạc và giải thích chi tiết từng bước tính toán của bất đẳng thức Cramér-Rao. Hiểu rất rõ ý nghĩa thực tiễn của công cụ này khi so sánh với việc tính trực tiếp phương sai của S².
>
> **✓ Strengths**
> - Hiểu rõ động lực của việc dùng Cramér-Rao: chặn dưới tổng quát giúp chứng minh ngay một ước lượng là UMVUE nếu đạt dấu bằng mà không cần tính phương sai phức tạp của các ước lượng khác như S².
> - Khai triển đạo hàm cấp hai của log-likelihood phân phối Poisson rất chi tiết, chuẩn xác từng bước đại số.
> - Tách biệt rõ ràng việc xử lý tử số và mẫu số của bất đẳng thức CRLB.
>
> **💡 Deeper notes**
> - Cần lưu ý thêm chiều ngược lại: Nếu một ước lượng không chệch đạt dấu bằng của CRLB thì chắc chắn là best unbiased estimator (UMVUE), nhưng không phải mọi UMVUE đều đạt được CRLB (chặn dưới có thể không chặt).
> - Điều kiện hoán đổi đạo hàm và tích phân/tổng (regularity conditions) luôn được đảm bảo tự động vì Poisson thuộc họ hàm mũ (exponential family).

<br>

<a id="node-i0n08jh"></a>

###### Example 7.3.13 — statement: uniform distribution violating Cramér-Rao conditions
<sub>Ví dụ 7.3.13 — phát biểu: phân phối đều vi phạm điều kiện Cramér-Rao</sub>

<p align="center"><kbd><img src="assets/9vh800ga5u4.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, tác giả nhắc ta nhớ rằng lưu ý quan trọng của Cramer Rao
> theorem là khả năng đạo hàm bên dưới tích phân. Và có thể thấy
> với exponential class thì thỏa cái assumtion này nhưng nói chung là
> ta phải kiểm tra, nếu không sẽ có vấn đề, minh họa bởi ví dụ này.
>
>
>
> Cho X1,...Xn iid ~ f(x|θ) = 1 / θ, 0 < x < θ
>
>
>
> Ôn lại Cramer Rao inequality, nó nói rằng với W(𝐗) là estimator
> bất kì sao cho
>
>
>
> d/dθ E_θ(W(𝐗)) = ∫/X /∂/∂θ [W(𝐱)f(𝐱|θ)] d𝐱 và
>
>
>
> Var_θ[W(𝐗)] < infinity thì:
>
>
>
> Var_θ[W(𝐗)] ≥ [d/dθ E_θ[W(𝐗)]]² / E_θ[(∂/∂θ log f(𝐗|θ)²]
>
>
>
> Nhưng với iid case ta sẽ dùng 7.3.10:
>
>
>
> Var_θ[W(X)] ≥ [d/dθ E_θ[W(𝐗)]]² / nE_θ[(∂/∂θ log f(X|θ)²]
>
>
>
> Vậy thì ở đây, thử xem cái tử số: [d/dθ E_θ[W(𝐗)]]²
>
>
>
> Nói lại không thừa, bản chất của cái này, đó là ta tính E_θ[W(𝐗)], sẽ
> là một function theo θ, rồi mới lấy đạo hàm theo θ, đem bình phương,
> , dĩ nhiên cũng ra hàm theo θ.
>
>
>
> Thế thì ở đây, ta sẽ giả sử W(𝐗) là unbiased estimator của θ. Nên 
> E_θ[W(𝐗)] = θ, d/dθ [E_θ[W(𝐗)]]  = d/dθ θ = 1
>
>
>
> Còn mẫu số: nE_θ[(∂/∂θ log f(X|θ)²]
>
>
>
> Xét ∂/∂θ log f(X|θ) = 
>
>
>
> = ∂/∂θ log(1/θ)
>
>
>
> = ∂/∂(1/θ) log(1/θ) . ∂/∂θ (1/θ)
>
>
>
> = 1/(1/θ) . (-1/θ²)  
>
>
>
> = θ . (-1/θ²)  
>
>
>
> = (-1/θ)  
>
>
>
> = -1/θ
>
>
>
> ⇨ nE_θ[(∂/∂θ log f(X|θ)²]
>
>
>
> = nE_θ[[-/θ]²]
>
>
>
> = n/θ²
>
>
>
> Rồi, thế thì nếu theo Cramer - Rao inequality ta sẽ có cái lower bound
> cho variance bất kì estimator W(𝐗) nào:
>
>
>
> Var_θ[W(𝐗)] ≥ 1 / (n/θ²) = θ² / n
>
>
>
> (Để ý, đây, lower bound on variance, vẫn là hàm theo θ)
>
>
>
> ====
>
>
>
> Rồi, Đại ý là tiếp theo, ta chỉ cần tìm ra cái Unbiased estimator
> có variance bằng θ² / n thì có thể kết luận nó là best unbiased 
> estimator.
>
>
>
> Và ta mới xét một suy đoán đầu tiên: sufficient statistic Y = 
> max(X1,...Xn), cũng là X^(n) tức largest order statistic. Thì trong
> những bài trước đã biết pdf của nó, fY(y|θ) = ny^(n-1) / θ^n, 0 < y < θ
>
>
>
> Từ đó ta có thể tính vì vọng E_θY = ∫0:θyfY(y|θ)dy
>
>
>
> = ∫0:θ y ny^(n-1) / θ^n dy 
>
>
>
> = ∫0:θ ny^n / θ^n dy 
>
>
>
> = (n / θ^n) [y^n+1 / (n+1)] |0:θ
>
>
>
> = (n / (n+1)θ^n) θ^(n+1) 
>
>
>
> = [n / (n+1)] θ
>
>
>
> Như vậy dễ hiểu là [(n+1)/n] Y sẽ là một unbiased estimator của θ
>
>
>
> Rồi, tiếp tác giả tính VarY, thì ra θ² / [n(n+2)] 
>
>
>
> Và ý chính muốn nói, cái này, NÓ LẠI NHỎ HƠN CÁI LOWER
> BOUND MÀ CRAMER RAO INEQUALITY NÓI.
>
>
>
> θ² / [n(n+2)] < θ² / n
>
> NHƯ VẬY LÀ. TRONG CASE NÀY, CRAMER RAO INEQUALTY
> KHÔNG ÁP DỤNG ĐƯỢC

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu bài sâu sắc về bản chất điều kiện của định lý Cramér–Rao và cách nghịch lý nảy sinh khi miền xác định phụ thuộc vào tham số.
>
> **🟡 Minor issues**
>
> **1.** *"Rồi, tiếp tác giả tính VarY, thì ra θ² / [n(n+2)]"*
>
> Về mặt ký hiệu, đây là phương sai của ước lượng không chệch Var(((n+1)/n)Y) chứ không phải Var(Y). Bản thân Var(Y) bằng [n / ((n+1)²(n+2))] θ².
>
> **2.** *"nE_θ[[-/θ]²]"*
>
> Lỗi đánh máy nhỏ, thiếu số 1 trong biểu thức (viết nhầm thành [-/θ] thay vì [-1/θ]).
>
>
> **✓ Strengths**
> - Nắm rất vững lý do định lý Cramér–Rao không áp dụng được trong trường hợp này: không thỏa mãn điều kiện đạo hàm dưới dấu tích phân do miền giá trị phụ thuộc vào tham số θ.
> - Tự tính toán chi tiết từng bước vi phân hàm log-likelihood và kỳ vọng của thống kê thứ tự cực đại Y rất rõ ràng và chuẩn xác.
> - Hiểu chính xác mấu chốt của ví dụ phản chứng: phương sai của ước lượng thực tế nhỏ hơn cả chặn dưới Cramér–Rao.
>
> **💡 Deeper notes**
> - Nguyên nhân sâu xa khiến việc đạo hàm dưới dấu tích phân bị vi phạm đối với phân phối đều Uniform(0, θ) là do miền giá trị (support) (0, θ) phụ thuộc vào θ; định lý Leibniz cho tích phân với cận phụ thuộc vào θ sẽ xuất hiện thêm số hạng ở cận thay vì chỉ đạo hàm bên trong.

**🔗 See also:** [Theorem 7.3.23 — idea: connecting sufficiency, completeness, and UMVUE](#node-7mgmpeq)

<br>

<a id="node-6bzkk7p"></a>

###### Example 7.3.13 — meaning: failure of differentiation under parameter-dependent support
<sub>Ví dụ 7.3.13 — Ý nghĩa: sự thất bại khi đạo hàm với miền phụ thuộc tham số</sub>

<p align="center"><kbd><img src="assets/kpkbvszrwjh.png" width="80%"></kbd></p>

> [!NOTE]
> Và thật sự thì nếu dùng Libnitz Rule để tính thì ta sẽ thấy pdf này không
> thỏa assumption của Cramer Rao
>
>
>
> Nói chung hiểu ý tưởng chính là cần phải đảm bảo cái assumption là:
> d/dθ E_θ(W(X)) = ∫X ∂/∂θ [W(x)f(x|θ)] dx
>
>
>
> tức là phải được phép đưa đạo hàm vào trong tích phân
>
>
>
> Và nói chung, nếu range của pdf phụ thuộc vào parameter thì theorem
> này không áp dụng được (trong ví dỵ này chính là như vậy vì f(x|θ) = 1/θ
> và 0 < x < θ → Đây chính là "range phụ thuộc parameter"

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất tốt, nắm bắt chính xác bản chất điều kiện chính quy (regularity condition) của định lý Cramér–Rao là việc hoán đổi đạo hàm và tích phân.
>
> **✓ Strengths**
> - Hiểu chính xác điều kiện mấu chốt của định lý Cramér–Rao là khả năng đưa đạo hàm vào trong dấu tích phân.
> - Nhận diện đúng lý do vi phạm: quy tắc Leibniz tạo ra số hạng biên h(θ)/θ khi miền giá trị (support) phụ thuộc vào tham số θ.
>
> **💡 Deeper notes**
> - Trong thống kê hiện đại, thuật ngữ chuẩn xác hơn cho tập các điểm mà f(x|θ) > 0 là 'support' (miền giá trị hỗ trợ) thay vì 'range', dù giáo trình Casella & Berger dùng từ 'range'.
> - Trường hợp ngoại lệ duy nhất theo công thức Leibniz là khi h(θ) = 0 với mọi θ, nhưng điều này không thỏa mãn với mọi ước lượng không chệch tổng quát.

<br>

<a id="node-xr3p7cn"></a>

###### Example 7.3.13 — discussion: unattainable bounds in non-exponential families
<sub>Ví dụ 7.3.13 — thảo luận: các chặn không đạt được ngoài họ hàm mũ</sub>

<p align="center"><kbd><img src="assets/6vfe2ws3wt.png" width="80%"></kbd></p>

> [!NOTE]
> Một vài nhận định: Đại ý là cái cách làm này (nhờ Cramer Rao, tính ra lower
> bound của variance, rồi tìm / chỉ ra candidate estimator có variance bằng cái
> lower bound thì kết luận nó là best unbiased estimator) nó có hạn chế.
>
>
>
> Cụ thể là, cái Cramer - Rao Lower Bound có thể qúa nhỏ, hình dung, nó chặn
> dưới, nhưng chặn dưới qúa xa, khiến chẳng có cái estimator nào có variance
> bằng được hết.
>
>
>
> Thực tế là với một case yêu thích của ta đó là f(x|θ) thuộc loại one-parameter
> exponential famity thì tất cả những gì ta có thể nói đó là tồn tại một cái
> parameter τ(θ) với unbiased estimator mà có thể đạt Cramer Rao lower
> bound.
>
>
>
> Còn thông thường, thì cái bound này thường là unattainable.
>
>
>
> Và khi đó ta buộc phải quyết định là không có estimator nào có thể đạt được
> hoặc ta phải tìm thêm nhiều estimator

<br>

<a id="node-87ia248"></a>

###### Corollary 7.3.15 — example 7.3.14: CRLB for normal variance
<sub>Hệ quả 7.3.15 — ví dụ 7.3.14: CRLB cho phương sai chuẩn</sub>

<p align="center"><kbd><img src="assets/mt93nlzh2kc.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/h4r22favwtg.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ví dụ này sẽ minh họa cho tình huống mà ta thấy cái candidate estimator
> có variance không đạt Cramer Rao Lower Bound dẫn đến ta phải tự hỏi liệu
> là sự thật là CHẢ CÓ CÁI ESTIMATOR NÀO ĐẠT VARIANCE CỦA CRAMER
> RAO LOWER BOUND, HAY LÀ TỒN TẠI CÁI ĐÓ MÀ TA CHƯA BIẾT.
>
>
>
> Cho X1,...Xn là iid n(μ, σ²) và ta xem xét estimator của σ², với μ chưa biết
>
>
>
> Thế thì tác giả nói rằng, với normal thì nó thỏa assumption của Cramer
> Rao Theorem (tức là d/dθ E_θ(W(𝐗)) = ∫/X/ ∂/∂θ [W(𝐱)f(𝐱|θ)] d𝐱), 
>
>
>
> nên ta có thể áp dụng Cramer Rao Lower Bound theorem:
>
>
>
> Var_θ[W(𝐗)] ≥ [d/dθ E_θ[W(𝐗)]]² / E_θ[(∂/∂θ log f(𝐗|θ)²]
>
>
>
> với iid ta sẽ dùng cái này:
>
>
>
> Var_θ[W(𝐗)] ≥ [d/dθ E_θ[W(𝐗)]]² / nE_θ[(∂/∂θ log f(X|θ)²]
>
>
>
> Và vì cũng là thỏa bổ đề 7.3.11 nên ta có thể dùng identity:
>
>
>
> E_θ [[∂/∂θ log f(X|θ)]²] = - E_θ[∂²/∂θ² log f(X|θ)] để tính cái mẫu dễ hơn.
>
>
>
> Áp dụng vào đây đầu tiên ta tính ∂²/∂θ² log f(X|θ), 
>
>
>
> tức ∂²/∂(σ²)² log f(X|θ)
>
>
>
> = ∂²/∂(σ²)² log [1/√(2πσ²) . exp[-(1/2)(x-μ)²/σ²]
>
>
>
> = khai triển tính tóan sẽ ra 1/2σ⁴ - (x - μ)² / σ^6
>
>
>
> ⇨ - E[∂²/∂(σ²)² log f(X|θ)] = -E[1/2σ⁴ - (x - μ)² / σ^6]
>
>
>
> = 1/2σ⁴
>
>
>
> Như vậy dùng bổ đề 7.3.11, ta có E_θ [[∂/∂θ log f(X|θ)]²] = 1/2σ⁴
>
>
>
> từ đó cái mẫu trong Cramer Rao Lower Bound với case iid sẽ là:
>
>
>
> n(1/2σ⁴) = n/2σ⁴
>
>
>
> Còn tử số thì dĩ nhiên là 1, vì ta sẽ xét lower bound của các unbiased
> estimator W(𝐗): E_θ(W(𝐗)) = θ nên [d/dθ E_θ[W(𝐗)]]² = 1² = 1
>
>
>
> Vậy nên với các unbiased estimator W(𝐗) thì variance của chúng sẽ 
> có lower bound: là 1 / (n/2σ⁴) = 2σ⁴/n 
>
>
>
> (Nhớ nhé, Cramer Rao nói về lower bound của estimator bất kì, nhưng khi
> mình áp dụng cho các unbiased estimator của θ thì cái tử số sẽ là 
> [d/dθ E_θ[W(X)]]² = [d/dθ [θ]]² = 1² = 1)
>
>
>
> thế thì ta mới tính variance của sample variance là S², ra được 2σ⁴/(n-1) 
> và kết quả này rõ ràng là > 2σ⁴/n 
>
>
>
> CÓ NGHĨA LÀ VARIANCE CỦA S² (CANDIDATE ESTIMATOR CHO σ²)
> KHÔNG ĐẠT CRAMER RAO LOWER BOUND.
>
>
>
> Dẫn đến ta phải tự hỏi là
>
>
>
> 1) Cái lower bound này, với case này (normal) thì UNATTAINABLE. Như 
> vậy có thể cái S² là đủ tốt / tốt nhất có thể rồi.
>
>
>
> 2) Cái lower bound này, attainable, như vậy ta phải đi tìm cái best estimator
> có variance đạt mức này, chứ cái S² này không phải.

<br>

<a id="node-7lcj64c"></a>

###### Corollary 7.3.15 — statement: condition for equality in Cramér-Rao bound
<sub>Hệ quả 7.3.15 — phát biểu: điều kiện xảy ra dấu bằng của chặn Cramér-Rao</sub>

<p align="center"><kbd><img src="assets/e7zguu8x5al.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, đại khái là, việc xem xét để biết cái Cramer-Rao Lower Bound có thực
> sự có thể đạt được hay không cũng đơn giản thôi. Lí do là vì ta đã thấy cái
> theorem này xuất phát từ Cauchy-Schwarz inequality, nên đại ý là dấu bằng
> xảy ra khi dấu bằng của Cauchy-Schwarz inequality xảy ra.
>
>
>
> Từ đó ta sẽ có Hệ quả 7.3.15 nói về điều kiện xảy ra dấu bằng / tức điều kiện
> để Cramer Rao Lower Bound attainable. Và nhờ đó có thể gián tiếp giúp
> ta xác định best unbiased estimator.
>
>
>
> Vậy thì theorem này nói là: xét X1,..Xn iid ~f(x|θ) với fx(x|θ) thỏa giả định của
> Cramer Rao theorem, L(θ|𝐱) là likelihood function như đã biết, được định nghĩa
> là hàm theo θ tính bởi joint pdf evaluate tại observed value 𝐱: f(𝐱|θ), và với iid 
> ta dĩ nhiên là có Πi=1:n f(xi|θ). thế thì gọi W(𝐗) là estimator bất kì của τ(θ). thì
> theorem này nói rằng W(𝐗) SẼ ĐẠT VARIANCE CỦA CRAMER RAO LOWER
> BOUND KHI VÀ CHỈ KHI:
>
>
>
> a(θ)[W(𝐗) - τ(θ)] = ∂/∂θ log L(θ|𝐱) for some function a(θ)
>
>
>
> là sao, tức là tồn tại function a(θ) nào đó khiến equality trên xảy ra.
>
>
>
> PHẦN CHỨNG MINH QUAY LẠI SAU

<br>

<a id="node-6cu0ju6"></a>

###### Corollary 7.3.15 — example 7.3.14: best unbiased estimator when μ is known
<sub>Hệ quả 7.3.15 — ví dụ 7.3.14: ước lượng không chệch tốt nhất khi biết μ</sub>

<p align="center"><kbd><img src="assets/b6w5w2soocv.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì quay lại ví dụ 7.3.14, xây dựng hàm likelihood như vầy (cái này dễ 
> rồi, ko có gì phải nói) nên vế phải (của hệ quả trên) ∂/∂θ log L(θ|𝐱), mà ở
> đây θ là σ², sẽ là:
>
>
>
> ∂/∂σ² log L(σ²|𝐱) =...giải bài toán tính đạo hàm
>
>
>
> ... = (n / 2σ⁴) [[Σi (xi - μ)² / n] - σ²]
>
>
>
> Và ta sẽ cần chỉ ra tồn tại a(.) sao cho vế phải:
>
>
>
> a(θ)[W(𝐗) - τ(θ)] bằng vế trái.
>
>
>
> vế phải = a(σ²)[W(𝐗) - σ²] 
>
>
>
> cho nó bằng vế trái: a(σ²)[W(X) - σ²] = (n / 2σ⁴) [[Σi (xi - μ)² / n] - σ²]
>
>
>
> thì ta sẽ thấy: Cho a(σ²) = (n / 2σ⁴) thì W(𝐗) = [Σi (xi - μ)² / n] thì hai vế
> bằng nhau.
>
>
>
> Kết luận là với a =  (n / 2σ⁴), W(𝐗) = [Σi (xi - μ)² / n] sẽ là best unbiased
> estimator (vì nó đạt variance của Cramer Rao Lower Bound)
>
>
>
> Và một ý quan trọng là, cái này, W(X) = [Σi (xi - μ)² / n] CÓ DÍNH ĐẾN
> μ, nên chỉ tính được nếu đã biết μ. Còn nếu μ ko biết, thì Cramer Rao
> Bound UNATTAINABLE.

<br>

<a id="node-msu36fl"></a>

###### Theorem 7.3.17 — motivation: transitioning from CRLB to sufficiency
<sub>Định lý 7.3.17 — động lực: chuyển hướng từ CRLB sang tiêu chí đủ</sub>

<p align="center"><kbd><img src="assets/l3fh01yl2x.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì đại khái là trong phần này, những công cụ vẫn chưa giải quyết
> triệt để vấn đề, và nó để lại vài câu hỏi còn bỏ ngỏ. 
>
>
>
> Ví dụ như nếu f không thỏa Cramer Rao theorem thì sẽ ko áp dụng được
> dẫn đến hồi nãy ta tính cái (n+1)/n]Y (trong ví dụ mà pdf ko thỏa assumtion
> nên ta có variance của cái này thấp hơn cả CRLB, nhưng rồi ta cũng ko 
> thể biết được nó có phải là best estimator ko 
>
>
>
> hoặc ví dụ như trường hợp S² hồi nãy, nó là một allowable estimator (đại
> ý tác giả là ta có thể có được estimator này), nhưng vì nó không attain
> Cramer Rao Lower Bound nên ta cũng ko biết là liệu nó có phải là best 
> estimator không 
>
>
>
> Và có nhiều nghiên cứu theo hướng tìm ra cái lower bound tốt hơn.
>
>
>
> NHƯNG TA SẼ DỪNG Ở ĐÂY, MÀ **CHUYỂN HƯỚNG SANG ĐÁNH GIÁ
> ESTIMATOR THEO MỘT HƯỚNG KHÁC - TIÊU CHÍ SUFFICIENCY**

<br>

<a id="node-yc3l550"></a>

###### Theorem 7.3.17 — tool: iterated expectation and conditional variance identities
<sub>Định lý 7.3.17 — công cụ: các đồng nhất thức kỳ vọng lặp và phương sai điều kiện</sub>

<p align="center"><kbd><img src="assets/cf8agvdlhp.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là trong những phần trước, ta không hề dùng khái niệm
> SUFFICIENCY trong quá trình đánh giá các estimator, và phần này ta sẽ thấy
> rằng thật sự nó là một công cụ rất mạnh.
>
>
>
> Và theorem chính sẽ nói đến ở section này sẽ LIÊN HỆ SUFFICIENT
> STATISTIC VỚI UNBIASED ESTIMATOR.
>
>
>
> Thế thì tác giả nói hồi chap 4 mình đã học hai cái identity sau đây, và nó sẽ
> làm nền tảng cho việc chứng minh theorem chính của section này.
>
>
>
> EX = E[E(X|Y)] và VarX = Var[E(X|Y) + E[Var(X|Y)]]
>
>
>
> Thử suy nghĩ về cái này: EX = E[E(X|Y)]
>
>
>
> Cái ruột của vế phải E(X|Y), nó là gì?
>
>
>
> nó chính là một random variable có được bằng cách apply function sau đây
> lên random variable Y: g(u) = E[X|u] = Σ{mọi x} xf_u(x)
>
>
>
> trong đó f_u(x) là kí hiệu của pmf của X, evaluate tại x, và nó là hàm phụ
> thuộc u.
>
>
>
> cũng có thể ghi là f(x|u). Ví dụ như f(x|u) = 2x + u. thì với giá trị cụ thể của x
> thế vô ta còn hàm phụ thuộc u vậy.
>
>
>
> Do đó, E[X|Y] = g(Y), và nó chỉ là một random variable. và vế phải là lấy kì
> vọng của cái random variable này, dĩ nhiên sẽ ra fixed number.
>
>
>
> Rồi theo lotus Eg(Y) = Σ{mọi y ∈ range Y} g(y)fY(y) = Σ{mọi y ∈ range Y}
> g(y)P(Y=y)
>
>
>
> quay lại, vế trái E(X), theo định nghĩa, và giả sử xét X là discrete variable, ta
> có:
>
>
>
> EX = Σ_{mọi x} xfX(x) = Σ_{mọi x} xP(X=x)
>
>
>
> Xét fX(x), nó là marginal pdf của X, như đã biết, nó = sum over mọi possible
> value y của Y của joint pmf:
>
>
>
> fX(x) = Σ{mọi y} fX,Y(x,y) = Σ{mọi y} P(X=x,Y=y)
>
>
>
> = Σ{mọi y} P(X=x|Y=y)P(Y=y) hay cũng là Σ{mọi y} fX|Y(x|y)fY(y)
>
>
>
> Dừng lại chút để làm rõ các kí hiệu:
>
>
>
> fX|Y(x|y), hay P(X=x|Y=y) là gì, nó là hàm pdf của X, là **function của cả x, và
> y**. Nếu đã biết y, ta có hàm theo x, mà thế giá trị x vào thì ta có pmf của X tại
> x
>
>
>
> Còn nếu ko biết y, và có giá trị x thì ta có giá trị pmf tại x nhưng giá trị này là
> một function theo y.
>
>
>
> Vậy thì fX|Y(x|y) hay fY|X(y|x) hay fX,Y(x,y) ĐỀU LÀ HÀM HAI BIẾN x, y.
> NHƯNG Ý NGHĨA NÓ KHÁC NHAU.
>
>
>
> Ví dụ biết x, không biết y:
>
>
>
> fX|Y(x|y), hay P(X=x|Y=y) là pmf của X, evaluate tại X=x, và giá trị này là hàm
> phụ thuộc y.
>
>
>
> fY|X(y|x), hay P(Y=y|X=x) thì lại là pmf của Y, và với x đã biết, thì ta có hàm
> số đã sẵn sàng cho phép tính pmf của Y tại các giá trị mong muốn y khác
> nhau, thế y vào là ra pdf/pmf tại đó (nó khác với case trên, biết giá trị mong
> muốn để evaluate rồi. nhưng kết quả vẫn phụ thuộc y)
>
>
>
> fX,Y(x,y) hay P(X=x,Y=y): thì lại là joint pdf, nó cho biết xác suất xảy ra joint
> event X=x, Y=y, nhưng vì chưa biết y nên giá trị này phụ thuộc y.
>
>
>
> Quay lại đây
>
>
>
> với fX(x) = Σ{mọi y} fX|Y(x|y)fY(y)
>
>
>
> ⇨ EX = Σ{x ∈ range X} x [Σ{y ∈ range Y} P(X=x|Y=y)P(Y=y)]
>
>
>
> Ta có quyền đổi chỗ hai cái sum:
>
>
>
> = Σ{x ∈ range X}  [Σ{y ∈ range Y} xP(X=x|Y=y)P(Y=y)]
>
>
>
> Đặt thừa số chung P(Y=y)
>
>
>
> = Σ{y ∈ range Y}  P(Y=y) [Σ{x ∈ range X}xP(X=x|Y=y)]
>
>
>
> Đến đây Σ{x ∈ range X}xP(X=x|Y=y), hay Σ{x ∈ range X}xfX|Y(x|y) chính là
> E(X|y)
>
>
>
> = Σ{y ∈ range Y}  P(Y=y) [E(X|y)]
>
>
>
> = Σ{y ∈ range Y}  E(X|y) P(Y=y)
>
>
>
> = Σ{y ∈ range Y}  g(y) P(Y=y)
>
>
>
> = E[g(Y)] tức E[E(X|Y)]
>
>
>
> Còn cái Identity thứ hai quay lại sau

<br>

<a id="node-aixo4xg"></a>

###### Theorem 7.3.17 — statement: conditioning on a sufficient statistic
<sub>Định lý 7.3.17 — phát biểu: điều kiện hóa trên thống kê đủ</sub>

<p align="center"><kbd><img src="assets/yukkq8ruam.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, qua theorem này:
>
>
>
> Cho W là unbiased estimator bất kì của τ(θ), Khoan, dừng lại một giây. Nhớ
> lại, điều này có nghĩa là: Bias của W, là hàm theo θ, define bởi
> Bias_θ[W(𝐗)] = E_θ[W(𝐗) - τ(θ)] sẽ = 0, và dĩ nhiên cái này ⇔
> E_θ[W(𝐗)] = E[τ(θ)] = τ(θ)
>
>
>
> Tiếp, T là một SUFFICIENT STATISTIC CỦA θ. Dừng lại giây nữa: Nhớ lại,
> định nghĩa của estimator for θ: Là any function of random sample W(𝐗), và
> định nghĩa này cho thấy mọi statistic đều là estimator, vì định nghĩa của
> statitistic cũng là  function of random sample. Tính chất của sufficient statitstic,
> thì mình còn nhớ, đại ý là, nếu T là sufficient statistic, thì mọi suy luận về θ từ
> T là đủ, đồng nghĩa, có thể vứt bỏ 𝐗 đi, và chỉ cần T là đủ thông tin giúp suy
> luận θ.
>
>
>
> Tiếp, đặt Φ(T) = E(W|T). Dừng lại tiếp: Như vừa ôn lại ý nghĩa của E(W|T). nó
> chẳng qua có bản chất là, ta apply function Φ(t) có cơ chế như sau lên
> random variable T, để có một random variable mới Φ(T). Hàm Φ(t) như sau:
>
>
>
> Φ(t) = ∫{mọi possible value w của W} wfW|T(w|t)dw nếu W là biến liên tục
>
>
>
> hoặc Σ{mọi possible value w của W} wfW|T(w|t) vói discrete case
>
>
>
> và kết quả là một gía trị phụ thuộc t, ý nghĩa là biết, cho t thì ta có kì vọng của
> W.
>
>
>
> Vậy, quay lại đây, nói lại lần nữa Φ(T) chỉ là một random variable có được,
> bằng cách áp một function lên T. Mà T là statistic, tức là function nào đó của
> random sample 𝐗, nên Φ(T) cũng vậy, cũng là statistic như vì hàm Φ này
> đặc biệt, chứ không chỉ là ví dụ như 2T, nên ta phải nói kĩ hơn tí:
>
>
>
> Theo định nghĩa statistic, thì nó là hàm của random sample, và chỉ là của
> random sample. chứ ko được phụ thuộc tham số θ. Nhìn vào hàm Φ(t), nó có
> dính tới fW|T(w|t), và cái này có thể CÒN DÍNH θ. Khi đó Φ(T) không phải
> statistic.
>
>
>
> Nhưng, VÌ T LÀ SUFFICIENT STATISTIC, nên đại khái là fW|T(w|t) sẽ không
> còn phụ thuộc θ nữa. → Φ(T) là statistic.
>
>
>
> Và again, cũng là một estimator ủa θ, hay τ(θ) cũng được.
>
>
>
> Thế thì theorem này nói rằng. Φ(T) chính là một UNBIASED ESTIMATOR
> CỦA τ(θ), và như đã ôn lại định nghĩa của unbiased estimator, thì điều này
> chính là:
>
>
>
> E_θ[Φ(T)] = τ(θ)
>
>
>
> Và hơn nữa, theorem này cũng nói rằng: Var_θ [Φ(T)] ≤ Var_θ W với mọi θ, và
> do đó, như đã biết MSE của một estimator define bởi:
>
>
>
> MSE_θ[W(𝐗)] = Var_θ[W(𝐗)] + [Bias_θ[W(𝐗)]]²
>
>
>
> ⇨ với W(X) là unbiased estimator của τ(θ) thì MSE_θ[W(𝐗)] =
> Var_θ[W(𝐗)]
>
>
>
> và nếu Var_θ [Φ(T)] ≤ Var_θ W với mọi θ thì rõ ràng Φ(T) chính là cái có MSE
> nhỏ  nhất SO VỚI ĐÁM W.

**🔗 See also:** [Theorem 4.4.7 — statement and proof](./44_hierarchical_model_mixture_distribution.md#node-ivmktz5)

<br>

<a id="node-batro2q"></a>

###### Theorem 7.3.17 — proof: unbiasedness and variance reduction
<sub>Định lý 7.3.17 — chứng minh: tính không chệch và giảm phương sai</sub>

<p align="center"><kbd><img src="assets/3g0ud20nhdg.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, việc chứng minh cũng đơn giản:
>
>
>
> ta có áp dụng identity: EX = E[E(X|Y)] cho W,T:
>
>
>
> EW = E[E[W|T]]
>
>
>
> vế trái, với việc đã nói W là unbiases estimator của τ(θ) ⇨ EW = τ(θ)
>
>
>
> vế phải: với E[W|T] = Φ(T) , ta có E[Φ(T)]
>
>
>
> Vậy E[Φ(T)] = τ(θ) ⇨ Φ(T) là unbiased estimator của τ(θ).
>
>
>
> ====
>
>
>
> Áp dụng identity 2: Var_θ[W] = Var_θ[E(W|T)] + E_θ[Var(W|T)]
>
>
>
> ⇔ Var_θ[W] = Var_θ[Φ(T)] + E_θ[Var(W|T)]
>
>
>
> Vì Var(W|T) không âm theo tính chất của variance nên E_θ[Var(W|T)]
> cũng không âm
>
>
>
> ⇨ Var_θ[W] ≥ Var_θ[Φ(T)] 
>
>
>
> chứng minh xong.
>
>
>
> Tuy nhiên một điều cần phải chỉ ra mình vô tình cũng đã nói đến
> trong lập luận ở note trước: Φ(T) có phải là estimator không?
>
>
>
> Thì như note trước đã nói, vì T là sufficient statistic, nên distribution
> of W|T không phụ thuộc θ, nên Φ(T) quả thật là statistic/estimator

<br>

<a id="node-cst7ebf"></a>

###### Theorem 7.3.17 — meaning: why sufficiency is crucial for estimator validity
<sub>Định lý 7.3.17 — Ý nghĩa: vì sao tính đủ là cốt lõi để làm ước lượng hợp lệ</sub>

<p align="center"><kbd><img src="assets/bx9ujiemy4.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy thì đại khái là,
>
>
>
> Ôn lại chút về theorem này: Nó nói rằng với bất kì unbiased estimator W
> của τ(θ) nào, và một cái sufficient statistic T. Thì Φ(T) = E(W|T) sẽ là một
> unbiased estimator mới mà có tính chất là chỉ có thể là từ tốt hơn hoặc
> bằng W trở lên (variance của Φ(T) nhỏ hơn hoặc bằng variance của W)
>
>
>
> Do đó chỉ cần lấy bất kì một unbiased estimator W nào,  và chuẩn bị một
> cái sufficient statistic T, ném vào E[W|T] là ngay lập tức ta có một estimator
> mới cải thiện hơn W.
>
>
>
> Do đó ta sẽ chỉ cần quan tâm là chuẩn bị một sufficient statistic.
>
>
>
> Và một điểm cũng dễ hiểu đó là, hai cái identity làm điểm tựa cho theorem
> này (E[X] = E[E{X|Y}] và VarX >...) không đá động gì tới sufficient. Ý là,
> ngay cả khi ta áp dụng chúng với W, T và T không sufficient thì vẫn có kết
> quả là E_θ[Φ(T)] = τ(θ) cũng như Var_θ[W] ≥ Var_θ[Φ(T)].
>
>
>
> Tuy nhiên như đã nói ở note trước, nếu T không sufficient thì Φ(T) KHÔNG
> PHẢI LÀ ESTIMATOR, VÌ KHI ĐÓ NÓ KHÔNG PHẢI LÀ FUNCTION CỦA
> CHỈ RANDOM SAMPLE MÀ CÓ CẢ θ NÊN KHÔNG GIÚP KẾT LUẬN GÌ
> ĐƯỢC (ý là ta đang tìm estimator tốt nhất cơ mà)

<br>

<a id="node-bmys9rc"></a>

###### Theorem 7.3.17 — example: conditioning on a non-sufficient statistic
<sub>Định lý 7.3.17 — ví dụ: điều kiện hóa trên thống kê không đủ</sub>

<p align="center"><kbd><img src="assets/76b6b7dbhcr.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này minh họa: Cho X1, X2 là iid n(θ,1). Và xét statistic X̄ (sample
> mean): X̄(𝐗) = (1/2)(X1 + X2).
>
>
>
> E_θ[X̄(𝐗)] = E_θ[(1/2)(X1 + X2)] = (1/2)(EX1 + EX2) = (1/2)(θ + θ) = θ 
> (cái này làm nhiều rồi, và nó đúng bất kể population distribution có phải là
> normal hay không, nói cách khác, sample mean LUÔN là unbiased estimator
> của population mean θ)
>
>
>
> Var_θ[X̄] thì theo theorem đã từng chứng minh ta nhớ nó = σ²/n. Nên ở
> đây nó bằng 1/2
>
>
>
> Còn tự tính thì VarX̄ = Var[(X1 + X2)/2] = (1/4) Var[X1 + X2]
>
>
>
> = (1/4) VarX1 + VarX2 (do X1, X2 độc lập, ta có cái theorem nói nếu X,Y độc
> lập thì Var(X + Y) = VarX + VarY)
>
>
>
> = (1/4)(1 +1) = 1/2
>
>
>
> Tiếp, xét X1, bản thân nó không phải là sufficient statistic. Lí do dễ hiểu là vì
> nó không lấy hết thông tin của random sample.
>
>
>
> Và đặt ra statistic Φ(X1) = E_θ[X̄|X1] 
>
>
>
> thì như đã biết E_θ[Φ(X1)] = θ nên Φ(X1) vẫn là unbiased estimator của θ 
> và theo theorem vừa rồi thì Var_θ[Φ(X1)] ≤ Var_θ[X̄] nên về cơ bản nó
> tốt hơn X̄.
>
>
>
> NHƯNG VẤN ĐỀ LÀ Φ(X1) KHÔNG PHẢI LÀ ESTIMATOR CỦA θ.
>
>
>
> Vì ta sẽ thấy nó không phải là FUNCTION CỦA CHỈ RANDOM SAMPLE 𝐗:
>
>
>
> Thật vậy Φ(X1) = E_θ[X̄|X1]
>
>
>
> Dừng lại chút để nhắc lại, E_θ[X̄|X1] là sao?
>
>
>
> nó là một function của cả θ, X. Và nó tính kì vọng của X̄:
>
>
>
> = Σ{mọi possible value k của X̄} k fX̄(k|X1)
>
>
>
> và kết quả của sẽ là một function phụ thuộc X1
>
>
>
> Nhưng điểm lưu ý quan trọng, CÓ THỂ fX̄(k|X1) là MỘT FUNCTION 
> CÒN PHỤ THUỘC θ, thì kết quả phụ thuộc cả X1 và θ 
>
>
>
> Nếu biết X1, ta sẽ chỉ có một function phụ thuộc θ. Rồi biết θ thì biết một
> giá trị cụ thể.
>
>
>
> vậy thì mới nói Φ(X1) (= E_θ[X̄|X1]) là nhìn qua có vẻ chỉ một function 
> của X1, nhưng phải hiểu là nó có thể là function của cả X1 và θ.
>
> Triển khai ở ví dụ cụ thể này để thấy quả thật Φ(X1) là hàm của cả 𝐗 và θ:
>
>
>
> E_θ[X̄|X1] = E_θ[(X1+X2)/2|X1] = (1/2)(E_θ[X1|X1] + E_θ[X2|X1])
>
>
>
> Vì X1, X2 độc lập nên E_θ[X2|X1] = E_θ[X2]
>
>
>
> Còn E_θ[X1|X1]?
>
>
>
> Để hiểu chỉ việc lôi bản chất của kì vọng ra:
>
>
>
> E_θ[X1|X1] = Σ{mọi possible value x1 của X1} x1fX1(x1|X1).
>
>
>
> thì với việc quan sát thấy X1 = X1 rồi, thì P(X1=X1) = 1 nên kì vọng trên
> chỉ còn bằng X1 * 1 = X1. Nên E_θ[X1|X1] = X1. 
>
>
>
> Nếu còn chưa hiểu hãy coi việt biết giá trị X1 là u. Và X1 có 2 p.value u, v.
> thì E[X1|X1] = vP(X1=v) + uP(X1=u) = v*0 + u*1 = u. Nên khi quan sát thấy
> giá trị của X1 (nói đén rv X1) là bằng X1 rồi (nói đến giá trị quan sát thấy)
> thì kì vọng E(X1|X1) chính là X1.
>
>
>
> = (1/2)(E_θ[X1|X1] + E_θ[X2])
>
>
>
> = (1/2)(X1 + θ)
>
>
>
> Như vậy Φ(X1) là hàm phụ thuộc cả θ nên nó không phải estimator.

<br>

<a id="node-093ai45"></a>

###### Theorem 7.3.19 — motivation: idempotence of conditioning on sufficient statistic
<sub>Định lý 7.3.19 — động lực: tính lũy đẳng khi điều kiện hóa trên thống kê đủ</sub>

<p align="center"><kbd><img src="assets/8bjeffmf00c.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi chỗ này đại ý của tác giả là thế này: Cái theorem hồi nãy cho ta một
> cái máy lọc: E[.|T], ném vào một unbiased estimator bất kì thì nó nhả ra
> cho ta E[W|T] = Φ(T) là một unbiased estimator chỉ có tốt hơn miễn là ta
> dùng một sufficient statistic T.
>
>
>
> Thế thì, trước khi lọc, ta có một unbiased estimator W, chất lượng hay dở
> ko biết, nhưng sau khi lọc, ta có một unbiased estimator Φ(T) chỉ có tốt
> hơn.
>
>
>
> Vậy thì giáo sư mới nói vầy: "Ờ, vậy thì nếu như mình dùng một thằng W'
> nào đó vốn đã là một hàm theo T, kí hiệu f(T) và ném nó vào máy lọc thì sẽ
> thế nào.
>
>
>
> Ta tính thử: E[f(T)|T], và cái này y như vừa rồi đã hiểu: Biết / dựa trên X1
> thì EX1|X1 = X1, thì dựa trên quan sát thấy T (nói về random variable) = T
> (nói đến giá trị) thì E[f(T)|T] = f(T).
>
>
>
> À!, như vậy có nghĩa là, nếu ném một thằng unbiased estimator W' vốn đã
> là một hàm phụ thuộc T (f(T), hay Φ(T)) vào máy lọc thì nó chả tạo gì hơn
> cả, nó lấy ra y change f(T), hay Φ(T).
>
>
>
> Do đó mới hiểu ý giáo sư là, E[Φ|T] = Φ (thì chính là ông nói E[f(T)|T] =
> f(T))
>
>
>
> Và cái ý giáo sư đặt câu hỏi là: NẾU ĐÃ XÀI MỘT THẰNG UNBIASED
> ESTIMATOR NHƯ VẬY RỒI (TỨC LÀ MỘT ESTIMATOR CÓ ĐƯỢC BỞI
> ÁP MỘT FUNCTION LÊN MỘT SUFFICIENT STATISTIC RỒI, THÌ SAO
> MÀ BIẾT NÓ CÓ PHẢI LÀ CÁI TỐT NHẤT HAY KHÔNG)
>
>
>
> Hỉểu câu hỏi này ý là vầy: "À nãy mày nói với các unbiased estimator
> thượng vàng hạ cám W bất kì ném vào máy lọc E[.|T] thì ta có thể "cải
> thiện" nó thêm, tức có được  unbiased estimator tốt hơn Φ(T).Thế thì nếu
> tao xét một đám chỉ toàn những cái đã được lọc xong, Φ(T), ω(T), hay tác
> giả dùng  Φ*(T),...thì sao biết cái nào là tốt nhất.
>
>
>
> Và ta cũng hiểu ý sau của tác giả nói rằng. Nếu Φ(T), đạt variance của
> Cramer Rao Lower Bound on variance thì dĩ nhiên nó sẽ là best unbiased
> estimator (bởi vì ta nhớ theorem Cramer Rao Lower Bound nói đến một cái
> lower bound về variance CỦA BẤT KÌ  ESTIMATOR NÀO, NÊN NẾU ĐẠT
> VAR ĐÓ THÌ ĐƯƠNG NHIÊN NÓ LÀ TỐT NHẤT)
>
>
>
> Nhưng nếu Var của đám Φ(T), ω(T),..đèu không đạt CRLB thì làm sao  so
> sánh chúng đây?
>
>
>
> Và theorem tiếp theo thực hiện một bước lót đường để tìm ra nhà vua:
> TÍNH ĐỘC NHẤT: nó nói rằng: NẾU W LÀ THE **BEST UNBIASED
> ESTIMATOR THÌ NÓ LÀ DUY NHẤT**

<br>

<a id="node-01on741"></a>

###### Theorem 7.3.19 — proof: uniqueness of UMVUE via Cauchy-Schwarz
<sub>Định lý 7.3.19 — chứng minh: tính duy nhất của UMVUE qua Cauchy-Schwarz</sub>

<p align="center"><kbd><img src="assets/2bba248ke8s.png" width="80%"></kbd></p>

> [!NOTE]
> Để chứng minh thì ta lại nhớ lại bất đẳng thức Cauchy Schwarz
>
>
>
> [Cov(X,Y)]² ≤ Var(X)Var(Y) (1), và thử chứng minh lại không thừa:
>
>
>
> ⇔ (E[(X-EX)(Y-EY)])² ≤ E[(X-EX)²]E[(Y-EY)²]
>
>
>
> ⇔ Đặt X-EX = U, Y-EY = V ta cần chứng minh:
>
>
>
> Vậy cái cần chứng minh chính là: [E(UV)]² ≤ E[U²]E[V²] (2)
>
>
>
> **Tiếp, xét biểu thức (tU + V)², đương nhiên cái này luôn ≥ 0
>
>
>
> nên E[(tU + V)²] cũng ≥ 0 (*)**
>
>
>
> ⇔ E[t²U² + V² + 2tUV] ≥ 0
>
>
>
> ⇔ E[t²U²] + E[V²] + E[2tUV] ≥ 0
>
>
>
> ⇔ t² E[U²] + E[V²] + 2t E[UV] ≥ 0
>
>
>
> Để bất đẳng thức này xảy ra, dĩ nhiên phương trình 
>
>
>
> f(t) = t² E[U²] + E[V²] + 2t E[UV] = 0 
>
>
>
> phải vô nghiệm hoặc có nghiệm kép, điều này xảy ra khi:
>
>
>
> B² - 4AC ≤ 0 
>
>
>
> ⇔ [2E(UV)]² - 4E[U²]E[V²] ≤ 0
>
>
>
> ⇔ [E(UV)]² ≤ E[U²]E[V²] là điều cần (2) chứng minh.
>
>
>
> Và ta cũng thấy, để dấu bằng ở (1) cũng là ở (*) xảy ra thì dấu 
> bằng ở đây phải xảy ra tức là B² - 4AC = 0 và nghiệm kép đó là:
>
>
>
> t* = -B / (2A) 
>
>
>
> = -2E[UV] / (2E[U²]) = 
>
>
>
> = -E[UV] / E[U²], 
>
>
>
> Thế U, V bởi X-EX, Y-EY ta có t* sẽ là function của X,Y:
>
>
>
> ⇨ t* = -E[(X-EX)(Y-EY)] / E[(X-EX)²] 
>
>
>
> Và với t* này thì dấu bằng ở (*) xảy ra. Ta có: E[(t*U + V)²] = 0
>
>
>
> ⇔ (t*U + V)² = 0 
>
>
>
> ⇔ t*U + V = 0 
>
>
>
> ⇔ V = -t*U
>
>
>
> ⇔ -t*(X - EX) = Y - EY
>
>
>
> ⇔ -t*X + t*EX = Y - EY
>
>
>
> ⇔ Y = t*X - t*EX + EY
>
>
>
> Với a = t* = -E[(X-EX)(Y-EY)] / E[(X-EX)²], là constant 
>
>
>
> Và constant b = -tEX + EY
>
>
>
> Ta có Y = aX + b
>
> Quay lại đây chứng minh theorem này: Đầu tiên là ta giả sử W là
> best  unbiased estimator (của τ(θ)) nhưng W không unique, tức là
> có tồn tại một W' khác, cũng là best unbiased estimator.
>
>
>
> Thế thì mới xét một estimator khác W* = (W + W')/2.
>
>
>
> Dễ thấy nó cũng là unbiased estimator của τ(θ): 
>
>
>
> E_θ[W*] = (E_θ[W] + E_θ[W'])/2 = (τ(θ) + τ(θ))/2 = τ(θ)
>
>
>
> Thế thì Var_θ[W*] = Var_θ[W/2 + W'/2]
>
>
>
> Dùng công thức Var(X+Y) = VarX + VarY + 2Cov(X,Y)
>
>
>
> .. = Var_θ[W/2] + Var_θ[W'/2] + 2Cov(W/2, W'/2)
>
>
>
> Dùng identity Var(cX) = c²VarX
>
>
>
> .. = (1/4)Var_θ[W] + (1/4)Var_θ[W'] + 2Cov(W/2, W'/2) 
>
>
>
> Dùng tính chất của covariance: tuyến tính nếu chỉ xét từng variable:
>
>
>
> Var(cX, dY) = cVar(X,dY) = cdVar(X,Y)
>
>
>
> .. = (1/4)Var_θ[W] + (1/4)Var_θ[W'] + 2(1/2)(1/2)Cov(W, W') 
>
>
>
> = (1/4)Var_θ[W] + (1/4)Var_θ[W'] + (1/2)Cov(W, W')
>
>
>
> Áp dụng bất đẳng thức Cauchy-Schwarz vừa ôn lại:
>
>
>
> [Cov(W,W')]² ≤ VarWVarW'
>
>
>
> ⇨ ... ≤ (1/4)Var_θ[W] + (1/4)Var_θ[W'] + (1/2)√Var(W)Var(W')
>
>
>
> Tới đây, nhớ rằng ta đang giả sử W' cũng là best unbiased estimator nên 
> đương nhiên variance của nó Var_θ[W'] cũng = Var_θ[W]
>
>
>
> ⇨ vế phải là (1/4)Var_θ[W] + (1/4)Var_θ[W] + (1/2)Var_θ[W]
>
>
>
> = Var_θ[W]
>
>
>
> Viết lại ta có: Var_θ[W*] ≤ Var_θ[W]
>
>
>
> Và dễ thấy ở đây dấu bằng phải xảy ra vì như vừa nói ta đang giả định W*
> cũng là best unbiased estimator mà, vậy 
>
>
>
> Var_θ[W*] = Var_θ[W] (*)
>
>
>
> ====
>
>
>
> Thì như vừa ôn lại bất đẳng thức C.S: Dấu bằng xảy ra khi ta có: Y = aX + c
> tức là Y quan hệ với X một cách tuyến tính. Nên ở đây W' = aW + b
> và giống như t hồi nãy đã thấy:
>
>
>
> a = và b đều là constant vì: 
>
>
>
> a = t* = -E[(X-EX)(Y-EY)] / E[(X-EX)²], 
>
>
>
> b = -t*EX + EY
>
>
>
> Nhưng với W, W'. các kì vọng trên sẽ phụ thuộc θ nên ở đây a và b là hàm
> theo θ Do đó:
>
>
>
> W' = a(θ)W + b(θ).
>
>
>
> ===
>
>
>
> Tiếp, xét Cov_θ(W, W'):
>
>
>
> = Cov_θ(W, a(θ)W + b(θ))
>
>
>
> dùng tính chất tuyến tính theo từng biến:
>
>
>
> = Cov_θ(W, a(θ)W)
>
>
>
> = a(θ) Cov_θ(W, W)
>
>
>
> = a(θ) E_θ[(W-EW),(W-EW)]
>
>
>
> = a(θ) E_θ[(W-EW)²]
>
>
>
> = a(θ) Var_θ(W)
>
>
>
> Viết lại Cov_θ(W, W') = a(θ) Var_θ(W)
>
>
>
> Mà từ (*) ta đã có Var_θ[W*] = Var_θ[W]
>
>
>
> Và [Cov_θ(W, W')]² = VarWVarW'
>
>
>
> ⇨ Cov_θ(W, W') = √VarWVarW' = √(VarW)² = VarW
>
>
>
> Vậy VarW = a(θ) Var_θ(W) ⇨ a(θ) = 1.
>
>
>
> Cuối cùng là vì E_θ[W'] = τ(θ) ⇔ E_θ[ a(θ)W + b(θ).] = τ(θ)
>
>
>
> ⇔ E_θ[a(θ)W] + E_θ[b(θ)] = τ(θ)
>
>
>
> ⇔ a(θ)E_θ[W] + E_θ[b(θ)] = τ(θ)
>
>
>
> ⇔ a(θ)τ(θ) + E_θ[b(θ)] = τ(θ)
>
>
>
> ⇔ τ(θ) + E_θ[b(θ)] = τ(θ) | a(θ) = 1
>
>
>
> ⇔  E_θ[b(θ)] = 0
>
>
>
> ⇔  b(θ) = 0 (vì b(θ) vẫn là hằng số)
>
>
>
> Vậy chứng minh xong a(θ), b(θ) = 1, 0 → W là unique

<br>

<a id="node-3xk2w90"></a>

###### Theorem 7.3.20 — motivation: perturbing estimators with unbiased estimators of 0
<sub>Định lý 7.3.20 — động lực: nhiễu loạn ước lượng bằng ước lượng không chệch của 0</sub>

<p align="center"><kbd><img src="assets/2cxavmbpzh5.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là vầy: Đoạn này nói rằng, giả sử ta đã có một W là the 
> best unbiased estimator rồi: Tức là E_θ(W) = τ(θ) (unbiased). 
>
>
>
> Thế thì giả sử ta xét một estimator khác: U, thỏa E_θ(U) = 0 ∀ θ. Tức là
> U là unbiased estimator của 0. Khi đó bằng cách xem xét một estimator 
> mới tạo bởi W và U: Φa = W + aU. Thì ta có thể chỉ ra rằng có thể Φa có
> variance thấp hơn cả W, và Φa cũng là best unbiased estimator của τ(θ).
>
>
>
> Cụ thể là: E_θ[Φa] = E_θ[W + aU] = E_θ[W] + E_θ[aU]
>
>
>
> = τ(θ) + a E_θ(U) = τ(θ) + a * 0 = τ(θ) → Φa cũng là unbiased estimator của
> τ(θ)
>
>
>
> Var_θ(Φa) = Var_θ(W + aU) 
>
>
>
> = Var_θ(W) + Var_θ(aU) + 2Cov(W, aU)
>
>
>
> = Var_θ(W) + a²Var_θ(U) + 2aCov(W, U)
>
>
>
> Thế thì, dừng lại chút ôn lại về việc ta đang so sánh estimator là dựa theo
> MSE, theo định nghiã MSE của estimator W là function theo θ:
>
>
>
> MSE_θ(W(𝐗)) = Var_θ(W(𝐗)) + {Bias_θ[W(𝐗)]}²
>
>
>
> Vậy thì xem xét các estimator có E_θ[W(𝐗)] = τ(θ), tức là bias term = 0, 
> unbiased, cái nào có variance theo θ nhỏ nhất với mọi θ  thì sẽ là the best
>
>
>
> Quay lại đây, ý chính là ta đang có: 
>
>
>
> Var_θ(Φa) = Var_θ(W) + a²Var_θ(U) + 2aCov(W, U)
>
>
>
> Với Var_θ(U) đã không âm, thì nếu Cov(W,U) không âm luôn thì rõ ràng 
> Var_θ(Φa) ≥ Var_θ(W) → lúc này W vẫn "tốt hơn" U
>
>
>
> Còn nếu Cov(W,U) âm khiến a²Var_θ(U) + 2aCov(W, U) có thể < 0, thì
> ta có thể chọn U để khiến U tốt hơn cả W:
>
>
>
> a²Var_θ(U) + 2aCov(W, U) < 0
>
>
>
> ⇔ a[aVar_θ(U) + 2Cov(W, U)] < 0
>
>
>
> *a > 0 và aVar_θ(U) + 2Cov(W, U) < 0
>
>
>
> ⇔ a > 0 và a < -2Cov(W, U) / Var_θ(U)
>
>
>
> ⇨ a ∈ (0, -2Cov(W, U) / Var_θ(U))
>
>
>
> *a < 0 và aVar_θ(U) + 2Cov(W, U) > 0
>
>
>
> ⇔ a < 0 và a > -2Cov(W, U)/Var_θ(U) → ko thể xảy ra do Cov(W,U) < 0
>
>
>
> Vậy chỉ cần a ∈ (0, -2Cov(W, U) / Var_θ(U)) là Var_θ(Φa) < Var_θ(W)
> và qua đó soán ngôi của W.
>
>
>
> Do đó mới nói, VIỆC ĐÁNH GIÁ XEM W CÓ PHẢI THẬT SỰ LÀ THE BEST
> hay không thì phải XEM XÉT Cov(W, U) - tức là QUAN HỆ CỦA NÓ VỚI U - 
> TỨC LÀ UNBIASED ESTIMATOR CỦA 0

<br>

<a id="node-xsdsv1d"></a>

###### Theorem 7.3.20 — statement & proof: zero covariance characterization of UMVUE
<sub>Định lý 7.3.20 — phát biểu & chứng minh: đặc trưng hiệp phương sai triệt tiêu của UMVUE</sub>

<p align="center"><kbd><img src="assets/ssrhebsij3.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì dẫn đến theorem này: Đại ý nói rằng ĐIỀU KIỆN CẦN VÀ ĐỦ ĐỂ W
> LÀ THE BEST UNBIASSED ESTIMATOR CỦA τ(θ) đó là: Nó uncorrelated
> với mọi unbiased estimator của 0:
>
>
>
> Chứng minh cũng dễ hiểu:
>
>
>
> Chứng minh điều kiện cần: W the best → Cov(W,U) = 0 ∀ U
>
>
>
> Giả sử W là the best mà Cov(W,U) khác 0 với vài U nào đó, thì ngay lập
> tức ta có thể tạo Φa = W + aU với a ∈ (0, -2Cov(W, U) / Var_θ(U)) thì có thể
> chỉ ra Φa là estimator tốt hơn W, mâu thuẫn với giả thiết W là the best.
> Vậy phản chứng đã giúp chứng minh chiều thuận: W the best → Cov(W,U) = 
> 0 ∀ U
>
>
>
> Chứng minh điều kiện đủ: Cov(W,U) = 0 ∀ U → W the best
>
>
>
> Giờ giả sử W là unbiased estimator của τ(θ) có Cov(W,U) = 0 với mọi unbiased 
> estimator của 0, ta sẽ chứng minh nó là the best.
>
>
>
> Xét W' là một unbiased estimator của τ(θ) BẤT KÌ: E_θ(W') = τ(θ)
>
>
>
> W' có thể viết bởi:
>
>
>
> W' = W + (W' - W)
>
>
>
> ⇨ Var_θ W' = Var_θ [W + (W' - W)]
>
>
>
> ⇔ Var_θ W' = Var_θ[W] + Var_θ(W' - W) + 2Cov_θ[W, (W' - W)] 
>
>
>
> Với term thứ 3: thì xét W' - W, E_θ[W' - W]  = E_θ(W') - E_θ(W) = τ(θ) - τ(θ)
> = 0 ⇨ là unbiased estimator của 0, và như giả thiết, nó uncorrelated với W
>
>
>
> ⇨ Cov_θ[W, (W' - W)]  = 0
>
>
>
> Dẫn đến ta có Var_θ W' = Var_θ[W] + Var_θ(W' - W)
>
>
>
> Và với việc variance ≥ 0 thì Var_θ W' ≥ Var_θ[W] với mọi W', như giả thiết,
> là unbiased estimator BẤT KÌ.
>
>
>
> DO VẬY, CHỨNG MINH ĐƯỢC W là THE BEST

<br>

<a id="node-c2oqhq4"></a>

###### Theorem 7.3.20 — meaning: unbiased estimators of zero as pure noise
<sub>Định lý 7.3.20 — Ý nghĩa: ước lượng không chệch của không như nhiễu thuần túy</sub>

<p align="center"><kbd><img src="assets/0jwj3arvmof9.png" width="80%"></kbd></p>

> [!NOTE]
> tác giả chú ý ta rằng cái được gọi là unbiased estimator của 0, thật ra chỉ là
> RANDOM NOISE (nhiễu ngẫu nhiên).
>
>
>
> Và thông qua đó nói lên ý nghĩa của theorem vừa rồi để mình thấy nó rất
> hợp lí về trực giác: nếu ông W thực sự là estimator tốt nhất, thì không thể
> nào cộng thêm một nhiễu thuần túy ngẫu nhiên vào nó mà lại khiến nó tốt
> hơn được. Bởi vì, nhiễu thuần túy kHÔNG CHỨA THÔNG TIN,  và nếu nó
> không chứa thông tin thì nó không thể gíup cải thiện cái gì  được. Trừ khi
> ông W vốn bản chất chứa những sai sót, để rồi vô tình  những sai sót này
> được bù trừ bởi nhiễu ngẫu nhiên thì nó mới tốt lên được.
>
>
>
> Do đó giúp ta thấy sự hợp lí của việc: Nếu W đã là the best thì không thể có
> chuyện W + aU (= Φa) tốt hơn W. Và điều này chỉ theorem vừa rồi đã nói,
> phải đồng nghĩa W, U không tương quan gì với nhau. Chứ có tương quan gì
> thì chắc chắn W ko phải tốt nhất.
>
>
>
> ====
>
>
>
> Rồi. Cuối cùng, tác giả cho rằng tuy là hiện giờ ta đã có một ĐẶC ĐIỂM
> QUAN TRỌNG CỦA THE BEST UNBIASED ESTIMATOR:
>
>
>
> UNCORRELATED VỚI MỌI RANDOM NOISE - UNBIASED ESTIMATOR
> CỦA 0.
>
>
>
> Nhưng vấn đề là cái này không hữu ích lắm trong thực tế: Vì KHÓ MÀ XÁC
> NHẬN RẰNG MỘT ESTIMATOR W CÓ UNCORRELATED VỚI MỌI
> UNBIASED ESTIMATOR CỦA 0
>
>
>
> TUY NHIÊN, đôi khi sẽ hữu ích theo kiểu khác: Giúp ta xác nhận một estimator
> KHÔNG PHẢI LÀ THE BEST.
>
>
>
> (tức là xác nhận một thằng làm vua thì khó, nhưng việc chỉ ra một thằng không
> phải vua thì có thể dễ)

<br>

<a id="node-dvlz38u"></a>

###### Theorem 7.3.20 — example 7.3.22: unbiased estimator of zero in Uniform distribution
<sub>Định lý 7.3.20 — ví dụ 7.3.22: ước lượng không chệch của không ở phân phối đều</sub>

<p align="center"><kbd><img src="assets/o6e0am8p83.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/o3apo1mjqr9.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU
>
>
>
> Nhưng đại ý là ví dụ này, bằng cách chứng minh Covariance
> của một candidate estimator và một unbiased estimator của 0 có giá trị khác
> 0 (tức là chúng correlated nhau) thì theorem vừa rồi giúp ta kết luận candidate
> đó ko phải là the best
>
>
>
> Nhưng phải dừng một chút để nói về cái gọi là **UNBIASED ESTIMATOR CỦA
> 0**. Như cái U hồi nãy.
>
>
>
> Thế thì phải hiểu là U là U(𝐗), là estimator của θ. Nhưng nó có E_θ[U(𝐗)] = 0
> nên ta nói nó là unbiased estimator của τ(θ) = 0. Vì nếu xét hàm biased của nó
> với tư cách là estimator của τ(θ) = 0 thì giá trị bias là 0.
>
>
>
> thế thì xét E_θ[U(X)] = 0 thì **dĩ nhiên phải dính đến pdf của X**
>
>
>
> vì E_θ[U(X)] = ∫∫...∫range𝐗 U(𝐱)f𝐗(𝐱)d𝐱
>
>
>
> Trong ví dụ này, với X ~ uniform(θ, θ+) ⇨ pdf fX(x) = 1, θ ≤ x ≤ θ+1
>
>
>
> gọi h(X) là unbiased estimator của 0 ta có:
>
>
>
> E_θ[h(X)] = 0 
>
>
>
> ⇔ ∫θ:θ+1 h(x)f(x)dx = 0
>
>
>
> ⇔ ∫θ:θ+1 h(x)dx = 0
>
>
>
> Theo FTC1:
>
>
>
> ⇔ G(θ+1) - G(θ) = 0 với G là nguyên hàm của h.
>
>
>
> Lấy đạo hàm hai vế:
>
>
>
> d/dθ [G(θ+1) - G(θ)] = 0
>
>
>
> ⇔ G'(θ+1) - G'(θ) = 0
>
>
>
> ⇔ h(θ+1) - h(θ) = 0

<br>

<a id="node-8bbly0i"></a>

###### Theorem 7.3.23 — motivation: complete statistics eliminate non-zero estimators of 0
<sub>Định lý 7.3.23 — động lực: thống kê đầy đủ loại bỏ ước lượng khác 0 của 0</sub>

<p align="center"><kbd><img src="assets/tu9lv2mtvs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/hyj5ggeafa.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại ý là: như đã nói ở trên, rất khó để check xem một candidate
> estimator có uncorrelated với mọi unbiased estimator cuả 0 hay không.
>
>
>
> Vì muốn làm vậy, ta phải nghĩ đến việc tìm đặc điểm chung của mọi unbiased
> estimator của 0. Nếu làm được, ta có thể dùng nó để trả lời câu hỏi trên.
>
>
>
> Nhưng việc này không phải dễ. Vì như mình vừa thấy, việc xem xét một
> unbiased estimator của 0 sẽ phụ thuộc vào pdf mà ta đang làm việc cùng.
>
>
>
> Nhớ lại: Xem xét E_θ[U(𝐗)] = 0 thì vốn dĩ đã dính đến / phụ thuộc vào pdf
> của 𝐗 rồi.
>
>
>
> Nên đại ý là khó mà làm cái việc này mà không phụ thuộc pdf.
>
>
>
> Thế thì có một cách tiếp cận khác, đó là nếu mà ta xét một họ pdf / pmf sao
> cho có tính chất là không tồn tại unbiased estimator của 0, để rồi chỉ có 0 là
> unbiased estimator duy nhất của 0. thì khi đó ta sẽ thấy với mọi W thì Cov(W,
> 0) đều bằng 0.
>
>
>
> (Vì sao:Vì Cov(W,0) = E[(W-EW)(0-E0)] = E[(W-EW)*0] = E(0) = 0) và điều này
> có nghĩa là mọi unbiased estimator W đều là the best. Và với theorem tính duy
> nhất thì dĩ nhiên ta biết chỉ có 1 thôi.
>
>
>
> Nên tóm lại là, với các họ pdf này CHỈ CẦN TÌM RA UNBIASED ESTIMATOR
> THÌ NÓ LÀ THE BEST.
>
>
>
> Và theo tác giả thì DỰA VÀO TÍNH CHẤT **COMPLETENESS**, ta sẽ có được
> tình huống này

**🔗 See also:** [Definition 6.2.21 — formal definition of completeness](./62_the_sufficient_principle.md#node-jcf9e90)

<br>

<a id="node-7mgmpeq"></a>

###### Theorem 7.3.23 — idea: connecting sufficiency, completeness, and UMVUE
<sub>Định lý 7.3.23 — Ý tưởng: kết nối tính đủ, tính đầy đủ và UMVUE</sub>

<p align="center"><kbd><img src="assets/s52phfdwckl.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại một chút bối cảnh ta đang đứng: Đại ý là, mình đã có một theorem
> nói rằng nếu W là the best unbiased estimator của τ(θ) thì nó là độc nhất.
>
>
>
> Rồi, thế thì khi đó tác giả mới dẫn dắt là bằng cách dùng một U là một
> unbiased  estimator của 0, và tạo estimator Φa = W + aU, thì ta cũng có
> một unbiased estimator của τ(θ), và bằng cách chọn a ta có thể có
> estimator của τ(θ) còn tốt hơn của W, điều này sẽ gây mâu thuẫn với giả
> định W là the best.
>
>
>
> Từ đó ta mới qua một theorem nói rằng, W là the best khi và chỉ khi nó
> không có tương quan gì với bất kì một unbiased estimator của 0 nào.
>
>
>
> Rồi, thế thì, tác giả mới giúp ta nhận định rằng tuy đến được đây, nhưng
> cái này không có lợi ích thực tiễn lắm, vì sẽ rất khó để xét mọi tương
> quan của W với  unbiased estimator của 0 bất kì.
>
>
>
> Nhưng ít nhất, công cụ này có thể dùng để chứng minh một estimator
> không phải the best, bằng cách chỉ ra nó có tương quan với một unbiased
> estimator của 0
>
>
>
> Xét U một unbiased estimator của 0. Tức là E_θ[U(𝐗)] = 0 (nên nhớ,
> estimator luôn là function của random sample, nên ghi tắt là U, chứ ghi
> đầy đủ phải là W(𝐗), U(𝐗))
>
>
>
> ⇔ ∫{range 𝐗} U(𝐱)f𝐗(𝐱|θ)d𝐱 = 0Nên nhìn vào đây ta hiểu rằng việc có tồn tại unbiased estimator hay
> không sẽ phụ thuộc vào bản thân hàm pdf, giúp ta hiểu khi tác giả nói qua
> case đặc biệt là một số pdf family không có unbiased estimator của 0.
>
>
>
> Và cuối cùng là xét đến một trường hợp đặc biệt: **LÀ KHI HỌ PDF/PMF
> LÀ MỘT HỌ COMPLETE**: Khi đó nó sẽ có tính chất là: estimator của 0
> duy nhất chỉ là 0 (zero function): Cụ thể định nghĩa nói rằng với f(x|θ) là
> họ pdf của T(𝐗) sẽ được gọi là complete nếu E_θ[g(T)]  = 0 vói mọi θ
> sẽ chỉ xảy ra khi g(T) = 0 (hay P_θ(g(T) = 0) = 1)
>
>
>
> Và sau ví dụ này ta **sẽ có một theorem nói rằng**, nếu **T là một
> complete statistic** thì **bất kì một estimator nào tạo từ T**, kí hiệu Φ(T)
> sẽ **đều là best estimator của kì vọng của nó**.
>
>
>
> Tức là, nếu ta có complete statistic T, thì khi đó, xét W là W(T) = Φ(T), tức
> là estimator tạo bởi việc áp một function Φ(.) lên T, và E_θ[W(T)] = τ(θ),
> thì nó sẽ :
>
>
>
> ..thì nó sẽ **uncorrelated với mọi** U(𝐗), là **unbiased estimator của 0 bất kì**.
>
>
>
> Và **áp dụng lại định lý 7.3.20**, ta **kết luận ngay lập tức W(T) là the best
> unbiased estimator** đánh bại MỌI estimator trên đời, chứ không chỉ riêng
> trong đám W(T). Sở dĩ ta nhắm thẳng vào đám W(T) để tìm kiếm vì **định lý
> Rao-Blackwell đã "bảo kê"** trước rằng:
>
>
>
> **Bất kỳ estimator W thô kệch nào ngoài kia**, khi đưa qua phép chiếu Φ(T)
> = E[W|T], **đều sinh ra một phiên bản tinh hoa hơn hoặc bằng nó**.  
>
>
>
> Kết hợp với tính complete (đảm bảo tính duy nhất), ta chỉ cần mò ra 1 thằng
> unbiased trong đám tinh hoa này là trò chơi kết thúc! 
>
>
>
> ====
>
>
>
> Thế thì quay lại đây, ví dụ này tiếp nối 7.3.13, X1,...Xn là iid uniform(0, θ),
> và ta đã thấy trong ví dụ đó [(n+1)/n]Y là unbiased estimator của θ, với Y
> = max{X1, ...Xn}. Còn nhớ trong ví dụ đó ta đã chỉ ra pdf này không thỏa
> điều kiện của  Cramer-Rao Lower Bound theorem, để rồi ta tính ra
> Variance Var_θ[Y] còn nhỏ hơn cả CRLB. Và để lại câu hỏi còn bỏ ngỏ là
> liệu Y có phải là the best không.
>
>
>
> Và tới đây, ta đã có công cụ để kết luận cho nó: Từ 6.2.23, ta đã kết luận
> họ pdf của Y là một COMPLETE FAMILY, và Y LÀ COMPLETE
> STATISTIC.
>
>
>
> Và như trên đã nói, với việc Y là complete statistic, và như vừa nói ở trên
> g(Y) = [(n+1)/n]Y sẽ là best estimator của E_θ[g(Y)], tức là θ.

**🔗 See also:** [Example 7.3.13 — statement: uniform distribution violating Cramér-Rao conditions](#node-i0n08jh)

<br>

<a id="node-0igldl9"></a>

###### Theorem 7.3.23 — statement & proof: functions of complete sufficient statistics
<sub>Định lý 7.3.23 — phát biểu & chứng minh: hàm của thống kê đủ đầy đủ</sub>

<p align="center"><kbd><img src="assets/ug5po53fen.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0x878d7gqp8a.png" width="80%"></kbd></p>

> [!NOTE]
> Ở đây tác giả nhắc lại là với việc ta có Rao-Blackwell theorem nói rằng
> với một unbiased estimator W của τ(θ), thì ném nó vào máy lọc E[.|T],
> hay cũng là áp hàm Φ(u) = E[u|T] vàp W để có estimator mới E[W|T] thì
> chắc chắn Φ(W) chỉ có thể là unbiased estimator của τ(θ) tốt hơn W mà
> thôi. Nên từ đó ta có thể xét đám estimator của τ(θ) có dạng Φ(T), thay vì
> toàn bộ W bất kì.
>
>
>
> Và theorem 7.3.23 sẽ nói rằng: Nếu T là complete statistic thì Φ(T), sẽ
> tự động là best estimator của bất cứ thứ gì mà nó expect.
>
>
>
> Nói rõ cho dễ hiểu: Chính là nói, nếu W* có dạng Φ(T), và E_θ[W*] = τ(θ)
> thì  tự động kết luận W là the best unbiased estimator của τ(θ). Và dĩ nhiên
> theo theorem uniqueness của the best, thì W* cũng là duy nhất.
>
>
>
> Để chứng minh cái này, ta chỉ cần dựa vào theorem nói rằng: W là best 
> estimator của τ(θ) khi và chỉ khi Cov(W, U) = 0 với U là unbiased estimator
> của 0 bất kì.
>
>
>
> Vậy thì xét W = Φ(T), như trên vừa nói, là một thằng trong đám tinh hoa (
> so với W bất kì)
>
>
>
> Ta cần chứng minh Cov(Φ(T), U(𝐗)) = 0 
>
>
>
> Cách thể hiện U(𝐗) ko có gì là khó hiẻu, thậm chí có thể ghi Φ(T(𝐗)) vì
> các estimator về bản chất đều là hàm của random sample 𝐗
>
>
>
> Thế thì triển khai ra dùng công thức Cov(X,Y) = E[(X-EX)(Y-EY)]
>
>
>
> = E[XY-(EX)Y-XEY+EXEY] = E(XY)-E[(EX)Y]-E(XEY)+E[EXEY]
>
>
>
> = E(XY)-EXEY-EXEY+EXEY
>
>
>
> = E[XY]-EXEY
>
>
>
> ⇨ Cov(Φ(T), U(𝐗)) = E[Φ(T)U(𝐗)] - EΦ(T)EU(𝐗)
>
>
>
> = E[Φ(T)U(𝐗)] - EΦ(T)*0 (do U(𝐗) là unbiased estimator của 0: E[U(𝐗)] = 0)
>
>
>
> = E[Φ(T)U(𝐗)]
>
>
>
> Viết lại Cov(Φ(T), U(𝐗)) = E[Φ(T)U(𝐗)]
>
>
>
> E[Φ(T)U(𝐗)], áp dụng Adam's Law: EX = E[E(X|Y)]
>
>
>
> ⇨ E[Φ(T)U(𝐗)] = E[ E[Φ(T)U(𝐗)|T] ]
>
>
>
> Xét E[Φ(T)U(𝐗)|T], vì với T cho trước thì Φ(T) là constant, ta đưa ra khỏi
> kì vọng theo tính linearity
>
>
>
> ... = E[ Φ(T) E[U(𝐗)|T] ] 
>
>
>
> Và E[U(𝐗)|T], hay E[U|T] thì lại là một random variable tạo bởi T: g(T) 
>
>
>
> ..= E[Φ(T) g(T)] (1)
>
>
>
> Và điểm quan trọng là xem thử E_θ[g(T)] là gì:
>
>
>
> E[g(T)] = E[E[U|T]] và theo Adam's Law lần nữa thì nó = EU, và = 0 
>
>
>
> Vậy Eg(T) = 0. Lúc này mới dùng định nghĩa của T là complete statistic,
> nói rằng nếu Eg(T) = 0 thì g(T) chỉ có thể là zero function.
>
>
>
> ⇨ g(T) = 0 (mà trong toán học gọi là P(g(T) = 0) = 1)
>
>
>
> Vậy (1) = E[Φ(T) 0] = 0
>
>
>
> Viết lại ta đã chứng minh xong Cov(Φ(T), U(𝐗)) = 0
>
>
>
> và cũng chứng minh xong định lí này

<br>

<a id="node-kj1uy1d"></a>

###### Theorem 7.3.23 — recipe: finding UMVUE using complete sufficient statistics
<sub>Định lý 7.3.23 — quy trình: tìm UMVUE bằng thống kê đủ đầy đủ</sub>

<p align="center"><kbd><img src="assets/sctdd7ctgm.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là trong nhiều trường hợp, không có ứng cử viên rõ ràng cho
> unbiased estimator của function τ(θ), chứ đừng nói đến candidate cho best
> estimator. Nhưng với theorem này, miễn là ta có T là một COMPLETE +
> SUFFICIENT statistic. Thì khi đó theorem trên nói là bất cứ estimator nào "
> tạo ra từ T, Φ(T)" sẽ đều là the best unbiased estimator của kì vọng của nó
> (E_θ[Φ(T)]).
>
>
>
> Như vậy, nếu mình có estimator h(𝐗) có kì vọng là τ(θ), tức là unbiased
> estimator của τ(θ) thì bằng cách tạo estimator mới Φ(T) = E[h(𝐗)|T], thì
> ta đã biết, sẽ tạo  estimator tốt hơn h(𝐗), cũng có kì vọng τ(θ). Và
> theorem này nói rằng, vì có dạng a function của complete sufficient statistic
> T, nên nó chính là the best unbiased estimator của kì vọng của nó, → của
> τ(θ)
>
>
>
> Vậy nói ngắn gọn là. Có T là complete + sufficient statistic, thì chỉ cần kiếm
> h(𝐗) là unbiased estimator của τ(θ) thì ta sẽ có ngay the best: E[h(𝐗)|T]

<br>

<a id="node-brmf2r9"></a>

###### Example 7.3.24 — setup: estimating probability of exactly one success
<sub>Ví dụ 7.3.24 — thiết lập: ước lượng xác suất của đúng một thành công</sub>

<p align="center"><kbd><img src="assets/jsr25w49a9.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ cuối 7.3.24: X1,...Xn của iid binomial (k, θ). Ta cần estimator xác
> suất của chính xác một success.
>
>
>
> Dừng lại chút, ý trên là sao?:
>
>
>
> Chú ý là "xác suất của chính xác có một success", nó khác với xác suất  một
> success thành công"
>
>
>
> Cái đầu tiên là P(X=1) với X ~ binomial(k, θ). Còn cái sau là θ.
>
>
>
> P(X=1) = (k choose 1)θ^1(1-θ)^(k-1) = kθ(1-θ)^(k-1)
>
>
>
> Và đây chính là cái τ(θ) ta cần estimate: τ(θ) = kθ(1-θ)^(k-1), chứ ko phải θ
>
>
>
> ====
>
>
>
> Tiếp, tác giả nói, (Σi Xi) ~ binomial(kn, θ) vì sao (Σi Xi) ~ binomial(kn, θ)?
>
>
>
> Lật lại story của binomial (n, p): Nó là số trial success trong n iid Bern(p) nên
> nếu X ~ binomial(n, p) ⇨ X là số trial success trong n iid Bern(p) và Y  ~
> binomial(m, p), ⇨ Y là số trial success trong m iid Bern(p) thì lẽ dễ hiểu X + Y
> sẽ là số trial success trong (m+n) iid Bern(p). Từ đó ta (chứng minh bằng story
> proof rằng X + Y là binomial(m + n, p)
>
>
>
> Từ đó ta hiểu vì sao (Σi Xi) ~ binomial(kn, θ).
>
>
>
> Thế thì theo link bài trước ta đã biết  (Σi Xi) là complete sufficient statistic.
>
>
>
> Do đó ở đạy mới nói (Σi Xi) ~ binomial(kn, θ) complete sufficient statistic
>
>
>
> Thế thì dừng lại nhìn lại chút xíu: ta đang muốn tìm the best unbiased
> estimator của τ(θ) = k θ(1-θ)^(k-1). Và ta biết từ theorem vừa rồi rằng, bởi vì
> đã có Σi Xi là một sufficient complete statistic, thì chỉ cần tạo một estimator
> bằng cách ném một unbiased estimator của τ(θ) vào máy lọc: E[.|Σi Xi], là
> ngay lập tức ta có một estimator Φ(Σi Xi) là the best unbiased estimator của
> τ(θ).
>
>
>
> Vấn đề là, với cái τ(θ) như trên thì khó mà biết được ngay cái estimator nào
> có kí vọng là k θ(1-θ)^(k-1).
>
>
>
> Do đó, tác gỉa nói, trong những tình huống thế này, cứ thử cái đơn giản nhất
> có thể:
>
>
>
> Đó là dùng h(𝐗) có dạng thế này: h(𝐗) = 1 khi X1 = 1 và h(𝐗) = 0 nếu
> ngược lại.
>
>
>
> Thế thì với estimator này: E_θ[h(𝐗)] có bằng τ(θ) không?
>
>
>
> Dùng lotus:
>
>
>
> E_θ[h(𝐗)] = Σ{mọi possible value 𝐱 của 𝐗} h(𝐱) f𝐗(𝐱)
>
>
>
> = Σ{mọi possible value x1,...xn của X1,...Xn} h(x1,..xn) fX1(x1)fX2(x2)....
> fXn(xn)
>
>
>
> = Σx1=0:k ...Σxn=1:k h(x1) fX1(x1)fX2(x2)....fXn(xn)
>
>
>
> (Chỗ này sẽ giống như Σx1=0:k Σx2=1:k h(x1)fX1(x1)fX2(x2)
>
>
>
> = Σx1=0:k h(x1)fX1(x1) Σx2=0:k fX2(x2) (đưa h(x1)fX1(x1) ra ngoài sum của
> x2)
>
>
>
> = Σx1=0:k h(x1)fX1(x1) * 1 (vì Σx2=0:k fX2(x2) = 1, do tính valid của pdf/pmf))
>
>
>
> Nên kết quả sẽ là = Σx1=1:k h(x1)fX1(x1)
>
>
>
> = Σx1=0:k h(x1)(k choose x1)θ^x1(1-θ)^(k-x1)
>
>
>
> = 1 * (k choose 1)θ^x1(1-θ)^(k-1) + 0 * (...) + 0 * (...)
>
>
>
> = k θ^1(1-θ)^(k-1)
>
>
>
> Và như vậy h(𝐗) ở trên chính là unbiased estimator của τ(θ) = k θ^x1(1-θ)^(k-1)
>
>
>
> Và như vậy, E[h(𝐗) | Σi Xi], là một estimator có dạng là function của Σi Xi,
> Φ(Σi Xi) CHÍNH LÀ THE BEST UNBIASED ESTIMATOR CỦA τ(θ)
>
>
>
> Thế thì, ở đây giáo sư có nói, ta THẬT RA CHẢ CẦN PHẢI CHECK XEM
> E_Θ[Φ(Σi Xi)] có bằng τ(θ) hay không. Vì chắc chắn là bằng, do Adam's Law:
>
>
>
> E_θ[E[h(𝐗) | Σi Xi]] = E[h(𝐗)] = τ(θ)

**🔗 See also:** [Example 6.2.3 — sufficiency of Bernoulli sample sum](./62_the_sufficient_principle.md#node-ubmvdfc)

<br>

<a id="node-ap81sh3"></a>

###### Example 7.3.24 — calculation: conditioning on complete sufficient statistic
<sub>Ví dụ 7.3.24 — tính toán: điều kiện hóa trên thống kê đủ đầy đủ</sub>

<p align="center"><kbd><img src="assets/vum5t5furzh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đặt T là Σi Xi, và t là giá trị quan sát của nó.
>
>
>
> thì Φ(T) = E[h(𝐗)|T], như vừa nói sẽ là the best unbiased estimator của τ(θ)
>
>
>
> và ta vừa nói là tuy ko cần chứng minh E_θ[Φ(T)] = τ(θ), vì chắc chắn là phải
> bằng nhưng ta cần biết cụ thể cái Φ(T) là thế nào. tức là, ta cần biết hàm Φ(t)
> là gì:
>
>
>
> Vậy thì cần xem cái này thôi: E[h(𝐗)|T=t]
>
>
>
> = E[h(X1)|T=t] (tương tự như lúc nãy)
>
>
>
> Theo lotus:
>
>
>
> E[h(X1)|T=t] = Σx1=1:k h(x1)P(X1=x1|T=t)
>
>
>
> = P(X1=1|T=t) (vì với x1 khác 1, h(x1) = 0 hết rồi)
>
>
>
> Viết lại T = Σi Xi
>
>
>
> ..= P(X1 = 1 | Σi Xi = t)
>
>
>
> = P(X1 = 1, Σi Xi = t) / P(Σi Xi = t) | conditional probability definition
>
>
>
> vì X1 = 1, Σi Xi = t là joint event. nên X1 = 1 ⇨ Σi=2:k Xi = t-1
>
>
>
> .. = P(X1 = 1, Σi=2:k Xi = t-1) / P(Σi Xi = t)
>
>
>
> = P(X1 = 1)P(Σi=2:k Xi = t-1) / P(Σi Xi = t)  Do iid, nên X1 độc lập X2,...Xn
>
>
>
> ⇨ X1 = 1 là event độc lập với Σi=2:k Xi = t-1
>
>
>
> Tới đây, X1 là binomial(k, θ), Σi=2:k Xi, dễ thấy là binomial(k(n-1), θ), và Σi Xi
> thì như đã nói là binomial (kn, θ)
>
>
>
> Nên ráp pmf của chúng vô ta có
>
>
>
> Φ(t) = k [k(n-1) choose t-1] / (kn choose t) và quả thật KHÔNG CÒN PHỤ
> THUỘC θ
>
>
>
> Và tác giả cho rằng VỐN DĨ ĐIỀU NÀY BẮT BUỘC PHẢI ĐÚNG VÌ T = Σi Xi là
> SUFFICIENT STASTITIC.
>
>
>
> Mình hiểu: theo link quay lại định nghĩa của sufficient statistic thì nếu T(𝐗)
> là sufficient statistic, thì việc quan sát được giá trị của nó (T = t) sẽ khiến
> conditional distribution của sample **X KHÔNG CÒN PHỤ THUỘC θ NỮA.**
> Thì đây, rõ ràng cái mà ta vừa tính chính là P(X1=1|T=t), chính là conditional
> distribution của sample đấy, Nên nó phải không còn phụ thuộc θ vì ý vừa nói.

**🔗 See also:** [Definition 6.2.1 — formal statement](./62_the_sufficient_principle.md#node-aog81op)

<br>

<a id="node-k2onxtg"></a>

###### Risk & loss — motivation: decision theory, action space, and loss functions
<sub>Rủi ro & mất mát — động lực: lý thuyết quyết định, không gian hành động và hàm mất mát</sub>

<p align="center"><kbd><img src="assets/h98hpdu2hkw.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/uvbjkwitin.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, bữa giờ tiêu chí ta đánh giá một estimator là dựa trên MSE. (nhớ
> lại, định nghĩa MSE của một estimator là: MSE_θ[W(𝐗)] = E_θ[W(𝐗) - θ]²
> = Var_θ[W(𝐗)] + Bias_θ[W(𝐗)]²
>
>
>
> Và MSE là một trường hợp đặc biệt của một function gọi là **LOSS FUNCTION**
> mà cái bộ môn nghiên cứu performance, tính tối ưu của estimator thông qua
> loss function chính là một nhánh của **DECISION THEORY**
>
>
>
> Thế thì, khi quan sát được giá trị 𝐗 = 𝐱 của random sample trong đó 𝐗 ~ f(𝐱|θ)
> và θ ∈ Θ, thì một decision (quyết định) sẽ được đưa ra. Và không gian / tập
> các quyết định có thể cho phép xảy ra sẽ gọi là **ACTION SPACE A.**
>
>
>
> Và với bài toán point estimation, thì thường là A = Θ, tức là đưa ra action, chính
> là **đưa ra một giá trị dự đoán từ Θ**. 
>
>
>
> Loss function trong bài toán point estimator sẽ PHẢN ÁNH SỰ THẬT LÀ LIỆU
> MỘT HÀNH ĐỘNG a (giá trị dự đoán / estimate) CÓ GẦN VỚI θ THẬT không
> Từ đó một action tốt (reasonable) là khi nó gần với θ, từ đó tạo ra ít loss (mất
> mát)
>
>
>
> Dễ thấy loss function thì không âm và nó sẽ nói chung là tăng khi distance giữa
> θ và a tăng.
>
>
>
> Có hai loại hàm loss hay dùng là: 
>
>
>
> SQUARED ERROR LOSS L(θ, a) = (a - θ)²  và 
>
>
>
> ABSOLUTE ERROR LOSS L(θ, a) = |a - θ|
>
>
>
> Thì hai cái này nó sẽ phạt nặng hơn với sai khác lớn (squared error loss) hoặc
> sai khác nhỏ (absolute error loss)
>
>
>
> Và cũng có vài biến thể, giúp có thể phạt năng hơn với overestimation so với
> underestimation
>
>
>
> Mà nói chung là, experimenter PHẢI CHỈ ĐỊNH / THIẾT KẾ RA MỘT LOSS
> FUNCTION PHÙ HỢP GIÚP PHẢN ÁNH ĐƯỢC HẬU QUẢ CỦA CÁC DẠNG
> ERROR KHÁC NHAU.

<br>

<a id="node-qschovu"></a>

###### Risk & loss — definition: risk function as expected loss
<sub>Rủi ro & mất mát — định nghĩa: hàm rủi ro là kỳ vọng tổn thất</sub>

<p align="center"><kbd><img src="assets/3rinkwrpxuh.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là, trong một loss function hoặc còn gọi là một phân tích lí thuyết
> quyết định, thì CHẤT LƯỢNG CỦA MỘT ESTIMATOR ĐƯỢC ĐÁNH GIÁ
> BỞI RISK FUNCTION CỦA NÓ.
>
>
>
> Risk function của một estimator δ được định nghĩa là:
>
>
>
> R(θ, δ) = E_θ[L(θ, δ(𝐗))]
>
>
>
> Dừng lại chút phân tích cái này cũng như ôn lại tí xíu: estimator, như đã biết
> có định nghĩa là 'any function of random sample W(𝐗)', bản chất của nó, là
> một random variable, có được bởi áp hàm W, hay δ lên random sample 𝐗
> Rồi, khi ném θ và δ(𝐗) vào L(.), ta có gì? Ta sẽ có một function phụ thuộc
> 𝐗, và θ, mà nếu coi như θ fix thì ta có một random variable, ví dụ như
> squared error loss L(θ, δ(𝐗)) = [δ(𝐗) - θ]²
>
>
>
> Và khi lấy kì vọng, ta sẽ chỉ còn kết quả phụ thuộc θ. Vậy thì tóm lại R(θ, δ) sẽ là một function theo θ. Và ta sẽ muốn một estimator
> có R(θ, δ) đều nhỏ với mọi θ. 
>
>
>
> Từ đó giả sử muốn so sánh hai estimator δ1 và δ2. Thì **nếu R(δ1, θ) < R(δ2, θ)
> với mọi θ thì δ1 sẽ là tốt hơn δ2**
>
>
>
> Nhưng gs nói thêm, cũng có khi có tình trạng cross, tức là trong một số θ thì 
> risk của δ1 nhỏ hơn nhưng ở một số θ khác thì risk δ2 nhỏ hơn

**🔗 See also:** [Loss function optimality — risk function derivation](./93_methods_of_evaluating_interval_estimators.md#node-9qgprpf)

<br>

<a id="node-m0ppuk5"></a>

###### Risk & loss — identity: squared error loss risk equals MSE
<sub>Rủi ro & mất mát — đồng nhất thức: rủi ro tổn thất bình phương bằng MSE</sub>

<p align="center"><kbd><img src="assets/mjw61dp2uyi.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại lần nữa để khỏi rối: Ta đã học về một tiêu chí đánh giá estimator,
> là MSE, định nghĩa bởi: MSE_θ(δ(𝐗)) = E_θ[(δ(𝐗) - θ)²]
>
>
>
> Rồi, mà vừa rồi ta đã nghe giáo sư nói, MSE chỉ là một trường hợp đặc
> biệt của một dạng function gọi là loss function.
>
>
>
> Và sau đó lại nói, về risk function của estimator, được định nghĩa là:
>
>
>
> R(θ, δ(𝐗)) = E_θ[L(θ, δ(𝐗)]  để rồi khi L(θ, δ(𝐗)) = [δ(𝐗) - θ]² thì:
>
>
>
> R(θ, δ(𝐗)) = E_θ[(δ(𝐗) - θ)²]
>
>
>
> Như vậy là sao: Có thể thấy khi loss function là squared error loss thì
> risk function của estimator δ(X), chính là MSE cuả nó:
>
>
>
> R(θ, δ(𝐗)) = MSE_θ(δ(𝐗)), và do đó = Var_θ(δ(𝐗)) + [Bias_θ δ(𝐗)]²

<br>

<a id="node-behoipa"></a>

###### Risk & loss — meaning: evaluating bias-variance trade-off in decision theory
<sub>Rủi ro & mất mát — Ý nghĩa: đánh giá đánh đổi phương sai - độ chệch trong quyết định</sub>

<p align="center"><kbd><img src="assets/dxxk1w7sehw.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì từ đó ta thấy risk function của squared error loss (như đã nói, chính
> là mse) sẽ thể hiện cho ta thấy một good estimator nên có small variance và
> small bias.
>
>
>
> Và rồi một decision theoretic analysis sẽ đánh giá liệu một estimator có
> thành công trong việc giảm thiểu cả variance và bias.
>
>
>
> Tiếp, tác giả nói thêm rằng, một decision theoretic analysis điển hình trong
> đó tập D các allowable estimator sẽ bị giới hạn trong những UNBIASED
> ESTIMATOR, để rồi khi đó về cơ bản là ta đi tìm cái nào có variance nhỏ
> nhất.
>
>
>
> Nhưng, một decision theoretic analysis sẽ toàn diện hơn nếu như cả
> variance và bias đều được đính vào trong risk và đánh giá cùng lúc.
>
>
>
> Khi đó một estimator sẽ được coi là tốt nếu như nó có bias nhỏ (dù ko bằng
> 0) và đồng thời có variance nhỏ.
>
>
>
> THế thì ở trên là lược dịch. Mình có thể hiểu đại ý là. Việc so sánh trong
> những unbiased estimator và tìm xem cái nào có variance nhỏ nhất có thể
> không toàn diện bằng việc đánh giá cùng lúc cả bias và variance để tìm cái
> có bias nhỏ và variance nhỏ.

<br>

<a id="node-0afaavz"></a>

###### Risk & loss — example 7.3.27: comparing risk functions in Bernoulli model
<sub>Rủi ro & mất mát — ví dụ 7.3.27: so sánh hàm rủi ro trong mô hình Bernoulli</sub>

<p align="center"><kbd><img src="assets/nsfhp73i4c.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mkloqqobxq.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, cho X1,...Xn là random sample từ Bern(p) distribution. Và xem
> xét hai estimator (của p): p^_B (chính là Bayes estimator) và X̄ (chính là
> maximum likelihood estimator)
>
>
>
> hình 7.3.1 vẽ risk function (cũng là mse, như đã nói, khi dùng loss function
> là squared error loss function) của hai estimator này trong hai trường hợp 
> n = 4 và 400.
>
>
>
> Theo biểu đồ này có thể thấy kh n nhỏ, thì mse (risk function) của x̄ lớn
> hơn của p^_B trong phần lớn các trường hợp (giá trị của p), nên dùng p^_B
> là tốt hơn
>
>
>
> Ngược lại khi n lớn thì mse (risk function) của x̄ là nhỏ hơn của p^_B trong
> phần lớn trường hợp.

<br>

<a id="node-49hnht1"></a>

###### Example 7.3.28 — derivation: risk of scaled sample variance bS²
<sub>Ví dụ 7.3.28 — dẫn giải: rủi ro của phương sai mẫu tỉ lệ bS²</sub>

<p align="center"><kbd><img src="assets/7snpx7aet1x.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, qua ví dụ này, với random sample size n từ n(μ, σ²) population. 
> Và ta muốn estimator variance σ², dùng tiêu chí, loss function là squared
> error loss. Và ta sẽ tìm trong / dùng trong các estimator có dạng là b S²
> (tức là một scaled version của sample variance) δ_b(𝐗) = bS².
>
>
>
> Thế thì còn nhớ sample variance S² (còn gọi là unbiased sample variance)
> thì ..vì unbiased nên E[S²] = σ² và VarS² = 2 σ⁴ / (n-1).
>
>
>
> Từ đó ta tính risk của δb(𝐗), và như đã nói, khi dùng squared error loss thì
> chính là risk function chính là mse
>
>
>
> R((μ, σ²), δb) = MSE(δb) = Var(bS²) + Bias(bS²)
>
>
>
> = b²Var(S²) + [E(bS²)-σ²]²
>
>
>
> Nhớ định nghĩa của Bias_θ(W(𝐗)): = E_θ[W(𝐗)] - θ
>
>
>
> ..= b²Var(S²) + [E(bS²) - σ²]²
>
>
>
> = b²Var(S²) + [bE(S²) - σ²]² 
>
>
>
> = b²Var(S²) + [bσ² - σ²]² 
>
>
>
> = b²Var(S²) + [(b-1)σ²]² 
>
>
>
> = b²Var(S²) + (b-1)²σ⁴ 
>
>
>
> = b² 2σ⁴/(n-1) + (b-1)²σ⁴ 
>
>
>
> = [b² 2/(n-1) + (b-1)²]σ⁴

<br>

<a id="node-wfnyjqz"></a>

###### Example 7.3.28 — optimization: minimizing quadratic risk to find optimal scale b
<sub>Ví dụ 7.3.28 — tối ưu hóa: cực tiểu rủi ro toàn phương tìm b tối ưu</sub>

<p align="center"><kbd><img src="assets/9odl4yoy5a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5gjyle4w4re.png" width="80%"></kbd></p>

> [!NOTE]
> rồi, thế thì đại khái , cái kết quả vừa rồi R((μ, σ²), δb(𝐗)) = = [2b²/(n-1) +
> (b-1)²]σ⁴ cho thấy nó có dạng của c_b (σ²)², tức là, một quadratic function của
> population variance.
>
>
>
> Và ta sẽ lập luận đơn giản thế này: giả sử xét một estimator khác cũng có dạng này
> δ_b'(𝐗) = b'S². Thì risk function của nó là c_b' (σ²)².
>
>
>
> Để rồi khi so sánh hai estimator δ_b(𝐗) và δ_b'(𝐗) thì dễ hiểu là nếu c_b' ≤
> c_b thì c_b' (σ²)² ≤ c_b (σ²)² VỚI MỌI σ. Và từ đó giúp kết luận δ_b'(𝐗) tốt
> hơn δ_b(𝐗)
>
>
>
> Và như vậy bài toán ta đang làm là tìm estimator tốt nhất trong các estimator có
> dạng bS² và với squared error loss sẽ trở thành bài toán tìm b sao cho c_b là nhỏ
> nhất trong mọi b là số không âm.
>
>
>
> Tức là ta cần giải bài toán tối ưu đơn giản: minimize f(b) = [2b²/(n-1) + (b-1)²] s.t
> b ≥ 0
>
>
>
> Dùng điều kiện cần bậc 1 tìm critical point:
>
>
>
> f'(b) = 0
>
>
>
> ⇔ 4b/(n-1) + 2(b-1) = 0
>
>
>
> ⇔ 4b/(n-1) + 2b - 2 = 0
>
>
>
> ⇔ [4/(n-1) + 2]b = 2
>
>
>
> ⇔ [2/(n-1) + 1]b = 1
>
>
>
> ⇔ [(2+n-1)/(n-1)]b = 1
>
>
>
> ⇔ (n+1)b = (n-1)
>
>
>
> ⇔ b = (n-1)/(n+1)
>
>
>
> Kiểm tra đạo hàm cấp 2: f''(b) = 4/n-1 + 2, luôn dương → thỏa điều kiện đủ bậc 2 →
> hàm đạt min tại b = (n-1)/(n+1)
>
>
>
> Vậy S_tilde²(𝐗) = [(n-1)/(n+1)] S² CHÍNH LÀ CÁI CÓ RISK NHỎ NHẤT
> TRONG SỐ NHỮNG ESTIMATOR CÓ DẠNG bS².
>
>
>
> Và hình 7.3.2 cho thấy đồ thị hàm risk của S_tilde²(𝐗), S² (như đã biết, là
> unbiased estimator của σ²) và của MLE của σ². Nhận xét thấy nó thấp hơn hai
> thằng này ở mọi giá trị của σ²

<br>

<a id="node-66qvgc7"></a>

###### Example 7.3.29 — statement: evaluating scaled variance estimator under Stein loss
<sub>Ví dụ 7.3.29 — phát biểu: đánh giá ước lượng phương sai dưới mất mát Stein</sub>

<p align="center"><kbd><img src="assets/zxakw87cgkp.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5xu2t33bn5q.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, ta tiếp tục xem xét việc estimate population variance σ², và
> cũng dùng estimator có dạng bS². Nói thêm, ta có thể khái quát hơn, với
> việc chỉ dùng assumption là X1,...Xn là random sample từ population nào đó
> có variance dương, finite.
>
>
>
> Thế thì ta sẽ dùng loss function này: L(σ², a) = a / σ² - 1 - log (a / σ²)
>
>
>
> Nói về loss này, tác giả nói rằng, nó khá phức tạp so với các loss khác đã
> biết, nhưng có lí do cho điều này.
>
>
>
> Đó là vì ta sẽ dễ thấy nếu a (estimator) bằng đúng σ² thì loss sẽ bằng 0
> (1 - 1 - log 1 = 0). Nhưng ưu điểm đáng chú ý là, khi a → 0 hay a → inf thì
> loss đều sẽ tăng lên inf. Điều này mang ý nghĩa là loss function sẽ đều lớn
> khi ta over estimate hay under estimate như nhau. Trong khi đó, nếu dùng
> square error loss, ta sẽ thấy nó trừng phạt over-estimate nhiều hơn là under
> estimate.
>
>
>
> Thế thì với estimator δb = bS² thì risk function là:
>
> R(σ², δb) = E[bS²/ σ² - 1 - log bS²/σ²]
>
>
>
> = E[bS²/σ²] - 1 - E[log bS²/σ²]
>
>
>
> = (b/σ²) E[S²] - 1 - E[log b] - E(log [S²/σ²])
>
>
>
> = (b/σ²) σ² - 1 - log b - E(log [S²/σ²])
>
>
>
> = b - 1 - log b - E(log [S²/σ²])
>
>
>
> = b - log b - 1 - E(log [S²/σ²])
>
>
>
> Dừng lại chút để ôn lại vài kiến thức vừa học:
>
>
>
> Bữa giờ ta đang trong quá trình thảo luận về cách evaluate estimator. Và 
> phần lớn đều đang nói về việc dùng MSE để đánh giá. Thế thì, qua phần này,
> tác giả cho ta biết MSE chỉ là một trường hợp đặc biệt của cái gọi là loss
> function (mình cho là chính xác hơn là risk function). 
>
>
>
> Cụ thể: Có nhiều loại loss function, thông dụng là square error loss
> và absolute error loss.
>
>
>
> Từ đó, có thêm khái niệm: risk function, của estimator δ(𝐗), risk function 
> được định nghĩa là:
>
>
>
> R(θ, δ) = E_θ[L(θ, δ)]
>
>
>
> Để rồi khi dùng squared error loss, thì ta có R(θ, δ) = E_θ[(δ(X) - θ)²]
> thì đây chính là mean square error MSE.
>
>
>
> Nên MSE chính là trường hợp đặc biệt của risk function khi dùng loss là
> square error loss.
>
>
>
> Và MSE cũng như risk function của một estimator, sẽ là function phụ thuộc θ
> và ta sẽ muốn tìm estimator tốt nhất, sẽ là cái có risk function nhỏ nhất với
> mọi θ.
>
>
>
> Thế thì quay lại đây, risk function, với Stein loss của các estimator cho σ²
> có dạng bS²: R(σ², δb) = b - log b - 1 + E(log [S²/σ²]). Và ta muốn tìm 
> cái nhỏ nhất với mọi θ.
>
>
>
> Thế thì lập luận là, cái hàm trên sẽ còn phụ thuộc θ (tức là σ²) bởi cái term
> cuối cùng. Nhưng để minimize nó over b, thì ta sẽ dễ thấy chỉ cần minimize
> b - log b.
>
>
>
> Để rồi cái b sẽ khiến R(σ², δb) nhỏ nhất với mọi σ² chính là cái b khiến
> b - log b nhỏ nhất.
>
>
>
> Bài toán trở thành minimize b - log b.
>
>
>
> quá dễ để thấy solution là b = 1
>
>
>
> Như vậy b khiến R(σ², bS²) nhỏ nhất với mọi σ² chính là b = 1. Nói
> cách khác, S² chính là estimator có risk nhỏ nhất khi dùng Stein loss

<br>

<a id="node-v9yu5x2"></a>

###### Theorem 7.3.31 — motivation: bayes risk and Bayesian decision theory setup
<sub>Định lý 7.3.31 — động lực: rủi ro Bayes và thiết lập lý thuyết quyết định Bayes</sub>

<p align="center"><kbd><img src="assets/tni2dij6o18.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo tác giả đề cập đến việc có thể dùng Bayesian approach vào bài toán
> loss function optimality.
>
>
>
> Dừng lại ôn tập chút xíu: Ta đã biết về Bayesian approach trong việc xây
> dựng estimator (để có cái gọi là Bayes estimator)
>
>
>
> Đại ý, ý tưởng là theo trường phái Bayesian, người ta cho rằng parameter của
> population distribution, cũng là một quantity of randomness, hay, cũng là
> random variable. Điều này đối nghịch với trường phái cổ điển, luôn cho rằng θ
> là fixed nhưng unknown value.
>
>
>
> Thế thì, với cách tiếp cận Bayesian, vì đã nói θ là đại lượng mang tính ngẫu
> nhiên nên nó sẽ có distribution. Và khi chưa biết được thông tin gì, chưa có
> giá trị quan sát được của random sample 𝐗, thì người ta (experimenter) sẽ
> dựa vào kinh nghiệm để chọn một distribution của θ, gọi là prior distribution, kí
> hiệu π(θ)
>
>
>
> Sau khi có được thêm thông tin, quan sát được giá trị của sample 𝐗, ta sẽ
> cập nhật lại distribution của θ, để có posterior distribution: f(θ|𝐱)
>
>
>
> Và khi đó, người ta sẽ dùng mean của distribution, tức E[θ] với θ ~ f(θ|𝐗),
> để làm point estimator cho θ. Và đó chính là Bayes estimator: p^B(𝐗) =
> E[θ] = ∫θf(θ|𝐗)dθ.
>
>
>
> Thế thì quay lại đây, tác gỉa cho biết trong Bayesian analysis (tức loss function
> optimality analysis theo cách tiếp cận Bayesian) thì ta sẽ dùng prior
> distribution để tính average risk:
>
>
>
> ∫R(θ, δ)π(θ)dθ
>
>
>
> Dừng lại chút để suy nghĩ về cái này:
>
>
>
> Cho đến nay, đại khái là ta chỉ dùng R(θ, δ), tức risk function của estimator δ,
> và nó là function theo θ
>
>
>
> Còn bây giờ, với Bayesian, với việc xem θ như random variable có distribution
> π(θ). Thì R(θ, δ) cũng thành random variable. Do đó, ta có thể dùng kì vọng
> để có mean / average của nó: E[R(θ, δ)] = ∫{Θ} R(θ, δ)π(θ)dθ
>
>
>
> Chú ý, công thức này chỉ là LOTUS: Giống như Eg(X) = ∫g(x)fX(x)dx thôi.
>
>
>
> Kết quả ta có một giá trị cố định (không còn là random variable nữa. Và nhờ
> đó có thể dùng để mà so sánh các estimator δ với nhau.
>
>
>
> Và cái trên ∫{Θ} R(θ, δ)π(θ)dθ , được gọi là BAYES RISK.
>
>
>
> Dừng lại lần nữa để nói thêm: mình hiểu, risk function, R(θ, δ), nó là hàm theo
> θ. Nhưng với Bayes risk, bằng việc average over mọi giá trị của θ rồi thì nó lại
> là number, không còn là hàm theo θ nữa.
>
>
>
> Rồi, từ đó ta sẽ tìm **estimator δ nào có Bayes risk nhỏ nhất**, thì tác giả cho
> biết nó sẽ được gọi là **Bayes rule wrt a prior π**, kí hiệu δ^π

<br>

<a id="node-h9jb5t8"></a>

###### Theorem 7.3.31 — derivation: reformulating Bayes risk using joint distribution
<sub>Định lý 7.3.31 — dẫn giải: biến đổi rủi ro Bayes qua phân phối đồng thời</sub>

<p align="center"><kbd><img src="assets/65ar2we9bep.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại ý là, ta có thể nghĩ việc tìm Bayes rule for a given prior (tên dài
> dòng của cái estimator có Bayes risk nhỏ nhất) là khó. Nhưng thật ra ta sẽ
> thấy nó dễ thôi:
>
>
>
> Cho random sample 𝐗 ~ f(𝐱|θ) và θ ~ π(θ): ta có:
>
>
>
> ∫Θ R(θ, δ) π(θ) dθ
>
>
>
> R(θ, δ), hay R(θ, δ(𝐗)) (vì nhắc lại, δ, estimator, là function của random
> sample) có định nghĩa là function theo θ, define bởi E_θ [L(θ, δ(𝐗))].
>
>
>
> Và cái này là gì? Bản chất chính là ta lấy kì vọng của một random variable L(θ,
> δ(𝐗)), là rv có được khi apply hàm g(u) = L(θ, δ(u)) lên random sample **X.**
>
>
>
> Nên dùng lotus ta có R(θ, δ(𝐗)) = ∫{range 𝐗} L(θ, δ(𝐱)) f𝐗(x|θ)d𝐱
>
>
>
> ⇨ ∫Θ R(θ, δ) π(θ) dθ = ∫Θ ∫{range 𝐗} L(θ, δ(𝐱)) f𝐗(𝐱|θ)d𝐱 π(θ)
> dθ
>
>
>
> Tới đây, đưa π(θ) vô trong tích phân theo 𝐱:
>
>
>
> ∫Θ ∫{range 𝐗} L(θ, δ(𝐱)) f𝐗(𝐱|θ)π(θ) d𝐱 dθ
>
>
>
> Xét fX(𝐱|θ)π(θ), hay f(𝐱|θ)π(θ)
>
>
>
> Theo Bayes theorem ta có f(𝐱|θ)π(θ) = π(θ|𝐱)m(𝐱)
>
>
>
> trong đó π(θ|𝐱) và m(𝐱) như đã biết chính là posterior distribution của θ
> và marginal distribution của random sample 𝐗
>
>
>
> Tích phân trở thành:∫Θ ∫{range 𝐗} L(θ, δ(𝐱)) π(θ|𝐱) m(𝐱) d𝐱 dθ
>
>
>
> = ∫{range 𝐗} ∫Θ L(θ, δ(𝐱)) π(θ|𝐱) dθ m(𝐱) d𝐱
>
>
>
> Và cái ∫Θ L(θ, δ(𝐱)) π(θ|𝐱) dθ đựợc gọi là **POSTERIOR EXPECTED
> LOSS** vì tích phân theo θ nên không còn phụ thuộc θ nữa, chỉ phụ thuộc 𝐱
>
>
>
> Dẫn đến tích phân tổng chỉ là có dạng ∫{range 𝐗} g(δ(𝐱)m(𝐱)d𝐱
>
>
>
> Do đó với mỗi giá trị observed value 𝐱 của 𝐗, **bằng cách chọn δ sao cho
> minimize cái này, thì ta sẽ có estimator minimize Bayes risk**

<br>

<a id="node-xatzdyv"></a>

###### Theorem 7.3.31 — statement & recipe: minimizing posterior expected loss
<sub>Định lý 7.3.31 — phát biểu & quy trình: cực tiểu hóa tổn thất kỳ vọng hậu nghiệm</sub>

<p align="center"><kbd><img src="assets/9gfxwoa902p.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì đến đây tác giả nói ta đã có một công thức để xây dựng Bayes rule (ý
> là estimator có Bayes risk nhỏ nhất): Với giá trị quan sát được 𝐗 = 𝐱,
> ta sẽ chỉ việc tìm δ giúp minimize posterior expected loss.
>
>
>
> Là sao?
>
>
>
> Là vì ta đã đi đến kết qủa tính toán của Bayes risk của estimator δ:
>
>
>
> = ∫{range 𝐗} ∫Θ L(θ, δ(𝐱)) π(θ|𝐱) dθ m(𝐱) d𝐱
>
>
>
> với∫Θ L(θ, δ(𝐱)) π(θ|𝐱) dθ, là posterior expected loss, thì nó chỉ là
> hàm  g(δ(𝐱))(ý là ko phụ thuộc θ nữa)Thì đại ý là vì m(𝐱), là marginal distribution của 𝐗, nên luôn không âm
> nên việc tìm δ để minimize cái này chỉ còn là tìm δ để minimize g(δ(𝐱))
> mà thôi.
>
>
>
> Tác giả mới so sánh với các phương pháp trước, nói rằng để tìm the best
> unbiased estimator. Ta nhớ ta sẽ cần tìm một complete sufficient statistic T,
> rồi từ đó mới đi xây dựng một unbiased estimator của parameter (τ(θ)):
>
>
>
> Φ(T), bằng cách ném vào = E[.|T] một unbiased estimator W(𝐗) của
> param τ(θ) thì ta sẽ có Φ(T) = E(W(𝐗)|T) và theo Rao-Blackwell, ta sẽ kết
> luận nó là the best unbiased estimator.
>
>
>
> Thì ý tác giả là, cái này chỉ có ích nếu ta có unbiased estimator của param
> rồi. Chứ nếu chưa có thì cách làm trên không giúp ích gì trong việc hướng
> dẫn ta đi tìm ra một cái cả.
>
>
>
> Trong khi đó, cách làm của Bayes risk nói trên, chỉ là giải bài toán tối ưu.
>
>
>
> Và ngay cả khi bài toán này không có closed form solution, thì vẫn có thể
> giải nó theo lối numerically (ám chỉ các thuật toán tối ưu như đã học)

**🔗 See also:** [Best predictor — minimizing E[(X - b)²] via calculus](./22_expected_value.md#node-0loinmk)

<br>

<a id="node-ingp49m"></a>

###### Theorem 7.3.31 — meaning: posterior mean as Bayes estimator under squared error
<sub>Định lý 7.3.31 — Ý nghĩa: trung bình hậu nghiệm là ước lượng Bayes dưới sai số bình phương</sub>

<p align="center"><kbd><img src="assets/76kxaz34rea.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại những gì đã học hôm qua: Ta đang quan tâm một cái gọi là estimator có
> Bayes risk nhỏ nhất.  Đi xa hơn chút, trong những note trước, bối cảnh là ta
> chuyển sang môt công cụ khác để đánh giá estimator: risk function.
>
>
>
> Thế thì risk function là gì? Nó được định nghĩa là hàm theo θ bởi: E_θ[L(θ,
> W(𝐗)] mang ý nghĩa là, tính trung bình loss của estimator W trên mọi possible 
> value của random sample 𝐗 sẽ là gì. Và dựa trên đó, nếu estimator W2 có risk 
> function nhỏ hơn risk function của W1 với mọi θ thì ta có thể coi estimator W2 
> tốt hơn.
>
>
>
> Thế còn loss function là gì? Loss function là function xuất phát trong decision
> theory, nó định nghĩa bởi difference giữa action và target. Mà nếu áp dụng vào
> bài toán point estimation thì action space ở đây chính là Θ - không gian các
> giá trị khả dĩ của parameter θ. Và loss function trong bài toán point estimation
> sẽ phản ánh sự sai khác giữa estimate W(𝐱) và θ.Nhưng có nhiều cách
> define loss function, thông dụng là squared error loss và absolute error loss.
>
>
>
> Và khi dùng squared error loss thì risk function hóa ra chính là mse.
>
>
>
> Rồi, quay lại risk function ở trên, dễ thấy việc dùng nó có nhược điểm là, có
> thể một estimator này có risk nhỏ hơn ở θ này nhưng lớn hơn ở θ kia, nên khó
> so sánh cái nào tốt hơn.
>
>
>
> Vậy thì từ đó mới nói đến việc áp dụng cách tiếp cận Bayesian, mà ta còn
> nhớ, trong đó, người ta xem θ như biến ngẫu nhiên, với prior distribution π(θ).
> Để rồi, đối diện với risk function R(θ, δ(𝐱) (chuyển qua dùng δ thay cho W
> cho giống trong sách), lúc bấy giờ coi như random variable (g(θ), θ là random
> variable) thì ta sẽ lấy kì vọng / average của nó:
>
>
>
> E[R(θ, δ(𝐱)], dùng lotus, = ∫R(θ, δ(𝐱))π(θ)dθ, và nó sẽ ra một number
>
>
>
> Nhờ vậy có thể so sánh các estimator với nhau. Và đây chính là Bayes risk
>
>
>
> Và bài toán trở thành tìm estimator δ sao cho con số này nhỏ nhất
>
>
>
> Thế thì thay R(θ, δ(𝐱)), (viết gọn R(θ, δ) vì biết 𝐱, thì biết δ(𝐱) rồi) vào:
>
>
>
> Bayes risk = ∫E_θ[L(θ, δ(𝐗)]π(θ)dθ
>
>
>
> =  ∫/Θ / { ∫/X/ L(θ,δ(𝐱) f(𝐱|θ)d𝐱 } π(θ)dθ
>
>
>
> =  ∫Θ { ∫/X/ L(θ,δ(𝐱) f(𝐱|θ) π(θ) d𝐱 } dθ
>
>
>
> =  ∫Θ { ∫/X /L(θ,δ(𝐱) π(θ|𝐱) m(𝐱) d𝐱 } dθ
>
>
>
> = ∫/X/ { ∫Θ L(θ,δ(𝐱) π(θ|𝐱) m(𝐱) dθ } d𝐱
>
>
>
> = ∫X { ∫Θ L(θ,δ(𝐱) π(θ|𝐱) dθ } m(𝐱) d𝐱
>
>
>
> Và **∫**ΘL(θ,δ(𝐱) π(θ|𝐱)dθ chính là cái gọi là posterior expected loss
>
>
>
> Nó không phụ thuộc θ, và với một giá trị cụ thể 𝐱, thì nó có một giá trị cụ
> thể, thành ra bài toán chỉ là, tìm δ để minimize cái này.
>
>
>
> Quay lại đây, khi dùng square error loss cho L ta sẽ có:
>
>
>
> ∫Θ [θ - δ(𝐱)]² π(θ|𝐱) dθ 
>
>
>
> Dễ thấy nó chính là E[(θ - δ(𝐱))²|𝐗=𝐱]
>
>
>
> và trong chương 2 mình đã biết, a khiến minimize E[(X - a)²] chính là EX,
> nên ở đây δ(𝐱) khiến minimize cái này chính là E[θ|𝐱], và nó bằng ∫θ f(θ|𝐱)dθ
>
>
>
> Kí hiệu là θ^π(𝐱) = E[θ|𝐱]
>
>
>
> Và như vậy khi dùng squared error loss, estimator có Bayes risk nhỏ nhất,
> chính là δ(𝐗) = E[θ|𝐱] = ∫θ f(θ|𝐗)dθ. Đây chính là **BAYES ESTIMATOR**
>
>
>
> Từ đây, giúp ta nhìn sâu hơn để thấy Bayes estimator đã học thực chất chính
> là estimator giảm thiểu Bayes risk KHI dùng **SQUARED ERROR LOSS**
>
>
>
> Nhưng nếu dùng absolute error loss. thì bayes risk trở thành:
>
>
>
> ∫Θ |θ - δ(𝐱)| π(θ|𝐱) dθ
>
>
>
> Để rồi giải bài tập 2.18 ta sẽ thấy minimize cái này ta sẽ có δ(𝐱) = median của 
> π(θ|𝐱) 
>
>
>
> Từ đó phải hiểu Bayes estimator khi dùng loss khác, sẽ chưa chắc là mean
> của θ ~ π(θ|𝐱)

<br>

<a id="node-vscj9eh"></a>

###### Example 7.3.32 — calculation: normal posterior distribution and Bayes estimator
<sub>Ví dụ 7.3.32 — tính toán: phân phối hậu nghiệm chuẩn và ước lượng Bayes</sub>

<p align="center"><kbd><img src="assets/1r40a3x8e7t.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, qua ví dụ này, tuy nhỏ nhưng chắc chắn là rất quan trọng và hữu ích khi
> chuyển qua Bishop:
>
>
>
> Cho X1,....Xn là random sample  ~ n(θ, σ²), π(θ) là n(μ, τ²) tức là ta đang dùng
> Bayesian approach, cho rằng population mean θ là random variable tuân theo
> prior distribution n(μ, τ²). Các giá trị population variance σ², mean và variance
> của prior distribution μ và τ² cũng đã biết.
>
>
>
> Tác giả nói từ ví dụ 7.2.16 và bài tập 7.22 ta đã tìm thấy posterior distribution của
> θ given X̄ = x̄ sẽ là normal distribution với mean và variance như  vậy. Ta
> sẽ thử làm lại xem tại sao:
>
>
>
> posterior distribution của θ: π(θ|𝐱) = f(𝐱|θ)π(θ)/f(𝐱)
>
>
>
> Joint pdf của X1,..Xn:
>
>
>
> f(𝐱|θ) = Πi=1:n f(xi|θ)
>
>
>
> Thay pdf của Xi ~ normal(θ, σ²)
>
>
>
> = Πi=1:n [1/(√2π)σ] exp[-(xi-θ)²/2σ²]
>
>
>
> Prior pdf của θ ~normal(μ, τ²):
>
>
>
> π(θ) = [1/(√2π)τ] exp[-(θ-μ)²/2τ²]
>
>
>
> Thay vào và dùng lập luận tỉ lệ thuận:
>
>
>
> π(θ|𝐱) tỉ lệ thuận f(𝐱|θ)π(θ)
>
>
>
> = { Πi=1:n 1/(√2π)σ exp[-(xi-θ)²/2σ²] } {1/(√2π)τ exp[-(θ-μ)²/2τ²] }
>
>
>
> = [1/(√2π)σ]^n {exp [Σi=1:n -(xi-θ)²/2σ²]} {1/(√2π)τ exp[-(θ-μ)²/2τ²] }
>
>
>
> = [1/(√2π)σ]^n [1/(√2π)τ] {exp [Σi=1:n -(xi-θ)²/2σ²]} { exp[-(θ-μ)²/2τ²] }
>
>
>
> Xét cái exponential:
>
>
>
> exp [Σi=1:n -(xi-θ)²/2σ²]  exp[-(θ-μ)²/2τ²]
>
>
>
> = exp [(1/2σ²) Σi=1:n -(xi-θ)²]  exp[-(θ-μ)²/2τ²]
>
>
>
> = exp [(1/2σ²) Σi=1:n -(xi²-2xiθ+θ²)]  exp[-(θ-μ)²/2τ²]
>
>
>
> = exp [(1/2σ²) Σi=1:n (-xi²+2xiθ-θ²)]  exp[-(θ-μ)²/2τ²]
>
>
>
> = exp [(1/2σ²) (-Σixi²+2θnx̄-nθ²)]  exp[-(θ-μ)²/2τ²]
>
>
>
> = exp [(1/2σ²) (-Σixi²+2θnx̄-nθ²) -(θ-μ)²/2τ²]
>
>
>
> Xét phần trong exp(..):
>
>
>
> (1/2σ²) (-Σixi²+2θnx̄-nθ²) -(θ-μ)²/2τ²
>
>
>
> = (1/2σ²) (-Σixi²+2θnx̄-nθ²) -(θ²-2θμ+μ²)/2τ²
>
>
>
> = -Σixi²/2σ²+2nθx̄/2σ²-nθ²/2σ² -θ²/2τ²+2θμ/2τ²-μ²/2τ²
>
>
>
> = -Σixi²/2σ²+nθx̄/σ²-nθ²/2σ² -θ²/2τ²+θμ/τ²-μ²/2τ²
>
>
>
> = -nθ²/2σ²-θ²/2τ²+nθx̄/σ²+θμ/τ²-μ²/2τ²-Σixi²/2σ²
>
>
>
> = -(n/2σ²+1/2τ²)θ² + (nx̄/σ²+μ/τ²)θ -μ²/2τ²-Σixi²/2σ²
>
>
>
> Quay lại xét pdf cuả n(μ, σ²) = [1/(√2π)σ] exp[-(x-μ)²/2σ²]
>
>
>
> xét cái phần bên trong exponential:
>
>
>
> -(x-μ)²/2σ² = -(x²-2xμ+μ²)/2σ²
>
>
>
> = (-x²+2xμ-μ²)/2σ²
>
>
>
> = -x²/2σ²+2xμ/2σ²-μ²/2σ²
>
>
>
> = -x²/2σ²+xμ/σ²-μ²/2σ²
>
>
>
> ⇨ nó có dạng -x² / 2Variance + x Mean/Variance - Mean² / 2Variance
>
>
>
> Khớp với (1) để tìm Mean và Variance của posterior distribution:
>
>
>
> 1/2Variance = (n/2σ²+1/2τ²) (A)
>
>
>
> Mean/Variance = (nx̄/σ²+μ/τ²) (B)
>
>
>
> (A) ⇔ 1/2Variance = nτ²/2σ²τ²+σ²/2σ²τ²
>
>
>
> ⇔ 1/2Variance = (nτ²+σ²)/2σ²τ²
>
>
>
> ⇔ 2Variance = 2σ²τ²/(nτ²+σ²)
>
>
>
> ⇔ Variance = σ²τ²/(nτ²+σ²)
>
>
>
> (B) ⇔ Mean = (nx̄/σ²+μ/τ²) Variance
>
>
>
> ⇔ Mean = (nx̄/σ²+μ/τ²) [σ²τ²/(nτ²+σ²)]
>
>
>
> ⇔ Mean = (nx̄τ²/τ²σ²+μσ²/σ²τ²) [σ²τ²/(nτ²+σ²)]
>
>
>
> ⇔ Mean = [(nx̄τ²+μσ²)/σ²τ²] [σ²τ²/(nτ²+σ²)]
>
>
>
> ⇔ Mean = (nx̄τ²+μσ²)/(nτ²+σ²)
>
>
>
> Như vậy. Nếu viết lại π(θ|x) ta sẽ có:
>
>
>
> = C1 exp [-θ²/2Variance + Meanθ/Variance - C2]
>
>
>
> = C1 exp [-θ²/2Variance + Meanθ/Variance] / exp [C2]
>
>
>
> = C exp [-θ²/2Variance + 2Meanθ/2Variance]
>
>
>
> = C exp [(-θ² + 2Meanθ)/2Variance]
>
>
>
> = C exp [-(θ² - 2Meanθ + Mean² - Mean²)/2Variance]
>
>
>
> = C exp [-(θ² - 2Meanθ + Mean²)/2Variance - Mean²)/2Variance]
>
>
>
> = C exp [-(θ - Mean)²/2Variance + (Mean²)/2Variance]
>
>
>
> = C exp [-(θ - Mean)²/2Variance] * exp [(Mean²)/2Variance]
>
>
>
> = C exp [-(θ - Mean)²/2Variance]    | nhập / exp [(Mean²)/2Variance]  vào C
> luôn
>
>
>
> ⇨ Kernel cuả θ có dạng của normal(Mean, Variance) với Mean và Variance theo
> kết quả ở trên.
>
>
>
> Viết lại: Mean, tức E(θ|𝐱) (hay E(θ|x̄) cũng được)
>
>
>
> = (nx̄τ²+μσ²)/(nτ²+σ²)
>
>
>
> Biến đối thêm tí là ra công thức trong sách
>
>
>
> = nx̄τ²/(nτ²+σ²) + μσ²/(nτ²+σ²)
>
>
>
> = x̄τ²/(τ²+σ²/n) + μ(σ²/n)/(τ²+σ²/n)
>
>
>
> = [τ²/(τ²+σ²/n)] x̄ + [(σ²/n)/(τ²+σ²/n)] μ
>
>
>
> Đây là công thức trong sách E(θ|x̄)
>
>
>
> Variance, Var(θ|x) = σ²τ²/(nτ²+σ²)
>
>
>
> = τ²(σ²/n)/(τ²+σ²/n)
>
>
>
> Đây là công thức trong sách Var(θ|x̄)
>
>
>
> ====
>
>
>
> Thế thì như đã nói ở note trước, khi dùng squared error loss, thì cái Bayes rule
> given prior π (tên dài dòng để chỉ estimator có Bayes risk nhỏ nhất) chính là
> Bayes estimator: δ^π(𝐱) = E(θ|x̄), tức mean của posterior distribution
> π(θ|𝐱)
>
>
>
> Và khi dùng absolute error loss, thì nó sẽ là medium của posterior distribution.
> Nhưng mà vấn đề là vì posterior distribution là normal, nên nó có tính đối xứng,
> khiến **MEAN VÀ MEDIAN LÀ MỘT**.
>
>
>
> Do đó, **khi dùng absolute error loss**, thì **Bayes rule given prior π**, **CŨNG
> LÀ BAYES ESTIMATOR LUÔN.**

**🔗 See also:** [Example 7.2.16 — normal model with Normal prior setup](./72_method_of_finding_estimators.md#node-5ldrh78) · [Example 8.2.7 — derivation of decision rule](./82_method_of_finding_tests.md#node-zk8yeue)

<br>

<a id="node-w61d148"></a>

###### Example 7.3.33 — statement: posterior median for Beta-Binomial under absolute loss
<sub>Ví dụ 7.3.33 — phát biểu: trung vị hậu nghiệm cho Beta-Binomial dưới tổn thất tuyệt đối</sub>

<p align="center"><kbd><img src="assets/qmv9ux1j6w9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/jcstdxtl9gn.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ví dụ cuối. Đại ý là ta có X1...Xn là random sample iid ~ Bern(p) và xét
> Y = Σi Xi. Cho rằng prior của p là β (α, β). Trong ví dụ 7.2.14 (theo link) ta
> đã tìm ra posterior distribution của θ: π(p|y) và nó là pdf của β(y + α, n - y
> + β)
>
>
>
> Ôn lại một chút: Trong những phần trước, khi học về Bayes estimator,
> mình đã biết một cái gọi là prior conjugate, mà đại ý là, có những family of
> distribution mà nó conjugate. Ví dụ như β là binomial conjugate. Nên khi
> chọn prior distribution cho p, và quá trình xây dựng posterior của p, dựa 
> trên likelihood của Y là một binomial, thì khi đó nó cũng sẽ ra β distribution, 
> chỉ khác parameter.
>
>
>
> Rồi, quay lại đây, thế thì như đã biết, Bayes estimator, có được bằng cách
> lấy mean của posterior distribution π(p|y), thực ra chính là Bayes rule for
> given prior π, hay nói gọn hơn là estimator giúp Bayes risk nhỏ nhất với
> risk function dùng squared error loss.
>
>
>
> Còn khi risk function dùng absolute error loss, thì lúc này, cái estimator
> giúp giảm thiểu Bayes risk hay Bayes estimator, không còn là mean của
> posterior nữa. Mà có thể là median.
>
>
>
> Thế thì để tìm median, của posterior là β(y + α, n - y + β), ta không có công
> thức nào trực tiếp, bắt buộc phải tìm con số m sao cho xác suất p < m hay
> p ≥ m đúng bằng 1/2.
>
>
>
> P(p ≤ m) thì như đã biết chính là CDF của p evaluate tại m. Ôn lại chút
> cho vui:
>
>
>
> Hàm CDF của X được định nghĩa là FX(x) = P(X ≤ x)
>
>
>
> còn pdf của X (biến liên tục) fX(x) được định nghĩa là hàm sao cho:
>
>
>
> P(X ∈ A) = ∫A fX(x)dx
>
>
>
> Từ đó P(X ≤ x) = ∫-inf:x f(t)dt 
>
>
>
> Như vậy, quan hệ của pdf và cdf là: FX(x) = ∫-inf:x f(t)dt giúp ta có thể dùng
> FTC2 để nói F chính là nguyên hàm của f: d/dx F(x) = f(x)
>
>
>
> Quay lại đây: P(p ≤ m) = ∫-inf:m π(p|y)dp
>
>
>
> Thế pdf của β vô, và giải phương trình ∫-inf:m π(p|y)dp = 1/2 thì ta
> sẽ có median.
>
>
>
> Rồi. cuối cùng, tác tính giùm mình kết quả m này với các sample size
> khác nhau. cũng như là MLE p^ = n / y
>
>
>
> thì nhận xét là, Bayes estimator nó không bao giờ cho ra những extreme
> estimate. Ví dụ khi y, observed value là 0, thì mle ra 0 nhưng Bayes estimator
> chỉ ≈ 0 chứ nhất định không = 0, dù n có lớn cỡ nào. Ý nói, prior belief luôn
> ảnh hưởng nhất định

**🔗 See also:** [Example 7.2.13 — binomial model with Beta prior derivation](./72_method_of_finding_estimators.md#node-c7vhpqt)

<br>


# 10.1 Point Estimation

📊 **Progress:** `42` Notes | `51` Screenshots | `38` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**42 note · 5 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

<details><summary>Bảng 42 note (bấm để mở)</summary>

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Introduction to asymptotic evaluations** · Mở đầu về đánh giá tiệm cận | |
| 1 | [Introduction — motivation and scope of asymptotic evaluations](#node-wapn3q2)<br><sub>Mở đầu — động lực và phạm vi của đánh giá tiệm cận</sub> |  |
| 2 | [Introduction — value and simplification in large-sample inference](#node-ozps89j)<br><sub>Mở đầu — giá trị và sự đơn giản hóa trong suy luận mẫu lớn</sub> |  |
| | **Definition 10.1.1 — Consistent sequence of estimators** · Định nghĩa 10.1.1 — Dãy ước lượng nhất quán | |
| 3 | [Definition 10.1.1 — concept of a sequence of estimators](#node-eqqhqsv)<br><sub>Định nghĩa 10.1.1 — khái niệm dãy các ước lượng</sub> | [▶ Video 1](https://www.youtube.com/watch?v=0VsNJwvCuyc)<br><sub>Vì sao trung bình mẫu là ước lượng nhất quán của theta?</sub> |
| 4 | [Definition 10.1.1 — mathematical definition of consistency](#node-tpmiims)<br><sub>Định nghĩa 10.1.1 — định nghĩa toán học của tính nhất quán</sub> |  |
| 5 | [Definition 10.1.1 — meaning of convergence in probability across parameters](#node-4pzd0to)<br><sub>Định nghĩa 10.1.1 — Ý nghĩa hội tụ xác suất trên không gian tham số</sub> |  |
| | **Example 10.1.2 — Consistency of the sample mean** · Ví dụ 10.1.2 — Tính nhất quán của trung bình mẫu | |
| 6 | [Example 10.1.2 — direct proof for normal sample mean](#node-yx0vqu9)<br><sub>Ví dụ 10.1.2 — chứng minh trực tiếp cho trung bình mẫu chuẩn</sub> |  |
| | **Theorem 10.1.3 — Consistency via mean squared error** · Định lý 10.1.3 — Tính nhất quán qua sai số bình phương trung bình | |
| 7 | [Theorem 10.1.3 — statement and Chebyshev inequality proof](#node-u07qsmw)<br><sub>Định lý 10.1.3 — phát biểu và chứng minh bằng bất đẳng thức Chebyshev</sub> | [▶ Video 2](https://www.youtube.com/watch?v=poSnFMbZrPE)<br><sub>Làm sao chứng minh ước lượng nhất quán thông qua phương sai và bias?</sub> |
| 8 | [Theorem 10.1.3 — application to sample mean with finite variance](#node-47kutgs)<br><sub>Định lý 10.1.3 — ứng dụng cho trung bình mẫu có phương sai hữu hạn</sub> |  |
| | **Theorem 10.1.5 — Linear combinations of consistent estimators** · Định lý 10.1.5 — Tổ hợp tuyến tính của các ước lượng nhất quán | |
| 9 | [Theorem 10.1.5 — preserving consistency under linear transformations](#node-itwfbr1)<br><sub>Định lý 10.1.5 — bảo toàn tính nhất quán qua phép biến đổi tuyến tính</sub> |  |
| | **Theorem 10.1.6 — Consistency of maximum likelihood estimators** · Định lý 10.1.6 — Tính nhất quán của ước lượng hợp lý cực đại | |
| 10 | [Theorem 10.1.6 — statement and properties of consistent MLEs](#node-d19dn75)<br><sub>Định lý 10.1.6 — phát biểu và tính chất nhất quán của MLE</sub> |  |
| | **Limiting variance and Example 10.1.10** · Giới hạn phương sai và Ví dụ 10.1.10 | |
| 11 | [Limiting variance — motivation from consistency to efficiency](#node-e2xtw8s)<br><sub>Giới hạn phương sai — động lực từ tính nhất quán sang hiệu quả</sub> |  |
| 12 | [Limiting variance — definition and comparison with variance](#node-62aug4x)<br><sub>Giới hạn phương sai — định nghĩa và so sánh với phương sai</sub> | [▶ Video 3](https://www.youtube.com/watch?v=6VEx9tZ_djo)<br><sub>Phương sai giới hạn vs tiệm cận: vì sao Var(1/X̄) = ∞ mà phương pháp delta lại hữu hạn?</sub> |
| 13 | [Example 10.1.10 — large-sample mixture variances](#node-slkl4m8)<br><sub>Ví dụ 10.1.10 — phương sai trong mô hình hỗn hợp mẫu lớn</sub> | [▶ Video 4](https://www.youtube.com/watch?v=lrqdnM_G9_Q)<br><sub>Ví dụ 10.1.10: vì sao phương sai của Yn ra vô cùng mà phương sai tiệm cận vẫn bằng 1?</sub> |
| | **Definition 10.1.11 — Asymptotic efficiency** · Định nghĩa 10.1.11 — Tính hiệu quả tiệm cận | |
| 14 | [Definition 10.1.11 — attaining the Cramér-Rao lower bound](#node-bgijdqy)<br><sub>Định nghĩa 10.1.11 — đạt được chặn dưới Cramér-Rao</sub> | [▶ Video 5](https://www.youtube.com/watch?v=rHKq8KZxzcw)<br><sub>Vì sao phương sai tiệm cận đạt chặn dưới Cramér-Rao?</sub> |
| | **Theorem 10.1.12 — Asymptotic efficiency of MLEs** · Định lý 10.1.12 — Tính hiệu quả tiệm cận của MLE | |
| 15 | [Theorem 10.1.12 — statement and asymptotic normality](#node-n1mqtrr)<br><sub>Định lý 10.1.12 — phát biểu và tính chuẩn tiệm cận</sub> |  |
| 16 | [Theorem 10.1.12 — proof via Taylor expansion of score](#node-ucl78tu)<br><sub>Định lý 10.1.12 — chứng minh bằng khai triển Taylor hàm điểm</sub> |  |
| 17 | [Theorem 10.1.12 — summary of asymptotic normality and efficiency](#node-v1s5jks)<br><sub>Định lý 10.1.12 — tổng kết về chuẩn tiệm cận và tính hiệu quả</sub> |  |
| | **Approximating the variance of MLEs** · Xấp xỉ phương sai của MLE | |
| 18 | [Variance of MLEs — overview of estimation via Fisher information](#node-iwgmm5t)<br><sub>Phương sai của MLE — tổng quan ước lượng qua thông tin Fisher</sub> |  |
| 19 | [Variance of MLEs — delta method variance approximation](#node-2mwxabg)<br><sub>Phương sai của MLE — xấp xỉ phương sai qua Delta method</sub> |  |
| 20 | [Variance of MLEs — consistency of observed Fisher information](#node-cpdjv2x)<br><sub>Phương sai của MLE — tính nhất quán của thông tin Fisher quan sát</sub> |  |
| 21 | [Variance of MLEs — review of CRLB and Delta method formulation](#node-ytulpwg)<br><sub>Phương sai của MLE — ôn lại công thức CRLB và Delta method</sub> |  |
| 22 | [Variance of MLEs — application to binomial sample proportion](#node-ct81g3i)<br><sub>Phương sai của MLE — áp dụng cho tỷ lệ mẫu nhị thức</sub> |  |
| 23 | [Variance of MLEs — asymptotic normality of p̂ using Slutsky](#node-suvnj6h)<br><sub>Phương sai của MLE — chuẩn tiệm cận của p̂ dùng bổ đề Slutsky</sub> |  |
| 24 | [Variance of MLEs — synthesis of asymptotic variance framework](#node-13p5sy2)<br><sub>Phương sai của MLE — tổng hợp khung lý thuyết phương sai tiệm cận</sub> |  |
| | **Example 10.1.15 — Limitations of variance approximations** · Ví dụ 10.1.15 — Hạn chế của xấp xỉ phương sai | |
| 25 | [Example 10.1.15 — failure of approximation under non-monotone transformations](#node-0d20ljz)<br><sub>Ví dụ 10.1.15 — sự sai lệch của xấp xỉ khi biến đổi không đơn điệu</sub> |  |
| 26 | [Example 10.1.15 — underestimation in Bernoulli variance](#node-irc30cd)<br><sub>Ví dụ 10.1.15 — đánh giá thấp phương sai trong phân phối Bernoulli</sub> |  |
| | **Definition 10.1.16 — Asymptotic relative efficiency** · Định nghĩa 10.1.16 — Hiệu quả tiệm cận tương đối | |
| 27 | [Definition 10.1.16 — definition and role in comparing estimators](#node-2y7vyqf)<br><sub>Định nghĩa 10.1.16 — định nghĩa và vai trò so sánh các ước lượng</sub> |  |
| | **Example 10.1.17 — Poisson zero-probability estimation** · Ví dụ 10.1.17 — Ước lượng xác suất nhận giá trị 0 của Poisson | |
| 28 | [Example 10.1.17 — problem setup and naive frequency estimator](#node-eej3duv)<br><sub>Ví dụ 10.1.17 — đặt bài toán và ước lượng tần suất đơn giản</sub> |  |
| 29 | [Example 10.1.17 — MLE of e^(-λ) and Delta method variance](#node-jiyzyog)<br><sub>Ví dụ 10.1.17 — MLE của e^(-λ) và phương sai qua Delta method</sub> |  |
| 30 | [Example 10.1.17 — ARE comparison between naive estimator and MLE](#node-wgjpxiz)<br><sub>Ví dụ 10.1.17 — so sánh ARE giữa ước lượng đơn giản và MLE</sub> |  |
| | **Example 10.1.19 — Estimating a gamma mean** · Ví dụ 10.1.19 — Ước lượng kỳ vọng của phân phối Gamma | |
| 31 | [Example 10.1.19 — comparing method of moments and MLE via ARE](#node-dv9sls8)<br><sub>Ví dụ 10.1.19 — so sánh phương pháp mômen và MLE qua ARE</sub> |  |
| | **Nonparametric bootstrap and Example 10.1.20** · Bootstrap phi tham số và Ví dụ 10.1.20 | |
| 32 | [Bootstrap — core idea of resampling with replacement](#node-gumecun)<br><sub>Bootstrap — Ý tưởng cốt lõi của việc lấy lại mẫu có hoàn lại</sub> |  |
| 33 | [Example 10.1.20 — counting resample outcomes for {2, 4, 9, 12}](#node-f5aaasl)<br><sub>Ví dụ 10.1.20 — đếm số mẫu tái chọn cho tập {2, 4, 9, 12}</sub> |  |
| 34 | [Example 10.1.20 — defining bootstrap sample variance](#node-3dm7cfv)<br><sub>Ví dụ 10.1.20 — định nghĩa phương sai mẫu bootstrap</sub> |  |
| 35 | [Example 10.1.20 — comparing sample variance S² and bootstrap variance](#node-6duo97a)<br><sub>Ví dụ 10.1.20 — so sánh phương sai mẫu S² và phương sai bootstrap</sub> |  |
| 36 | [Example 10.1.20 — clarifying the goal of bootstrap variance](#node-uvh5j60)<br><sub>Ví dụ 10.1.20 — làm rõ mục tiêu của phương sai bootstrap</sub> |  |
| 37 | [Example 10.1.20 — active recall of the bootstrap framework](#node-1gfsb6x)<br><sub>Ví dụ 10.1.20 — ôn tập chủ động khung phương pháp bootstrap</sub> |  |
| 38 | [Bootstrap variance — monte Carlo approximation with B resamples](#node-z5s820i)<br><sub>Phương sai bootstrap — xấp xỉ Monte Carlo với B lần tái lấy mẫu</sub> |  |
| | **Example 10.1.21 — Bootstrap vs Delta method for binomial variance** · Ví dụ 10.1.21 — So sánh Bootstrap và Delta method cho phương sai nhị thức | |
| 39 | [Example 10.1.21 — comparing performance on binomial variance p̂(1 - p̂)](#node-fu6c70x)<br><sub>Ví dụ 10.1.21 — so sánh hiệu quả ước lượng phương sai nhị thức p̂(1 - p̂)</sub> |  |
| | **Parametric bootstrap** · Bootstrap có tham số | |
| 40 | [Parametric bootstrap — methodology using plug-in distribution f(x\|θ̂)](#node-gy8w62g)<br><sub>Bootstrap có tham số — phương pháp dùng phân phối thay thế f(x\|θ̂)</sub> |  |
| 41 | [Example 10.1.22 — parametric bootstrap calculation from sample](#node-s9n2ly7)<br><sub>Ví dụ 10.1.22 — tính toán bootstrap có tham số từ mẫu quan sát</sub> |  |
| | **Consistency of the bootstrap** · Tính nhất quán của bootstrap | |
| 42 | [Bootstrap consistency — limits as B → ∞ and n → ∞](#node-lrc4e54)<br><sub>Tính nhất quán bootstrap — giới hạn khi B → ∞ và n → ∞</sub> |  |

</details>

---

<a id="node-2ixm3r0"></a>

<br>

<a id="node-wapn3q2"></a>

## Introduction — motivation and scope of asymptotic evaluations
<sub>Mở đầu — động lực và phạm vi của đánh giá tiệm cận</sub>

<p align="center"><kbd><img src="assets/xsbujc3lv3.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là bữa giờ ta xét các hành vi của các quy trình suy luận trong bối cảnh là **finite-sample**, tức là mẫu có số lượng hữu hạn. Chapter này sẽ xem xét tính asymptotic - tính chất mô tả hành vi của quy trình khi kích thước mẫu tăng lên infinite.
>
>
>
> Ta sẽ đánh giá tính chất này của cả 3 quy trình suy luận chính: point estimation, hypothesis testing và interval estimation. Đặc biệt tập trung vào các phương pháp liên quan đến maximum likelihood

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác và đầy đủ nội dung mở đầu của chương: chuyển dịch từ tiêu chuẩn mẫu hữu hạn sang tính chất tiệm cận (khi n tiến tới vô cùng), áp dụng cho ước lượng điểm, kiểm định giả thuyết, ước lượng khoảng và trọng tâm là hợp lý cực đại (maximum likelihood).
>
> **✓ Strengths**
> - Nắm rõ sự phân biệt cốt lõi giữa finite-sample criteria và asymptotic properties.
> - Bao quát đầy đủ lộ trình nội dung: 3 bài toán suy luận thống kê chính và trọng tâm maximum likelihood.
>
> **💡 Deeper notes**
> - Kích thước mẫu 'tiến tới vô cùng' (n → ∞) trong phân tích tiệm cận thực chất là một công cụ giải tích/xấp xỉ toán học nhằm tìm các phân phối giới hạn (như áp dụng CLT), giúp giải quyết các bài toán khi việc tìm phân phối chính xác với cỡ mẫu hữu hạn là quá phức tạp.

<br>

<a id="node-ozps89j"></a>

### Introduction — value and simplification in large-sample inference
<sub>Mở đầu — giá trị và sự đơn giản hóa trong suy luận mẫu lớn</sub>

<p align="center"><kbd><img src="assets/pgt1cb77ef.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, gs nói sơ về giá trị của cái này là nó khiến việc tính toán trở nên đơn giản hóa khi ta cho phép số lượng mẫu tăng lên indefinite.
>
>
>
> Có những cách đánh giá trở nên bất khả thi khi xét trong bối cảnh finite-sample nhưng trở nên khả thi khi xét trong bối cảnh infinte bao gồm các technique nổi tiếng như bootstrap và M-estimation.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú đã nắm rất tốt ý chính của đoạn văn về sức mạnh của lý thuyết tiệm cận và lý do áp dụng nó cho bootstrap hay M-estimation. Một điểm nhỏ cần lưu ý là dùng từ 'infinite' (vô hạn) thay vì 'indefinite' (không xác định).
>
> **🟡 Minor issues**
>
> **1.** *"tăng lên indefinite"*
>
> Từ chính xác trong ngữ cảnh này là 'infinite' (vô hạn) hoặc 'increase without bound' (tăng không giới hạn), trong khi 'indefinite' mang nghĩa là không rõ ràng hoặc không xác định trước.
>
>
> **✓ Strengths**
> - Nắm bắt chính xác vai trò cốt lõi của đánh giá tiệm cận là đơn giản hóa tính toán khi cỡ mẫu tiến tới vô hạn.
> - Hiểu đúng việc lý thuyết tiệm cận giúp phân tích các phương pháp phức tạp như bootstrap và M-estimation vốn khó/bất khả thi khi phân tích trên mẫu hữu hạn.
>
> **💡 Deeper notes**
> - Văn bản gốc nhấn mạnh việc cho mẫu tiến ra vô hạn không chỉ đơn thuần là bài tập mang tính lý tưởng hóa ('fanciful exercise') mà giúp làm lộ rõ các đặc tính nền tảng nhất (fundamental properties) của một thủ tục thống kê.

<br>

<a id="node-eqqhqsv"></a>

#### Definition 10.1.1 — concept of a sequence of estimators
<sub>Định nghĩa 10.1.1 — khái niệm dãy các ước lượng</sub>

> ▶ **Video 1/5** bắt đầu ở note này (note 3/42) · [Video 2 ↓](#node-u07qsmw) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/1djij1bol1i.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/kl22bosdbqq.png" width="80%"></kbd></p>

> [!NOTE]
> Xét vấn đề đánh giá tiệm cận với phương pháp suy luận thuộc loại point estimation. Đầu tiên nói về tính chất nhất quán (consistency)
>
>
>
> Thì đại ý là, cái này nó nền tảng đến nỗi nếu một estimator mà inconstent thì có thể phải đặt câu hỏi là có đáng để dùng không.
>
>
>
> Thế thì đầu tiên, gs nói trong bối cảnh đánh giá tiệm cận, thật ta ta nên hiểu là ta sẽ **XÉT MỘT DÃY CÁC ESTIMATOR**, **CHỨ KHÔNG PHẢI LÀ MỘT CÁI ĐƠN LẺ DÙ CHO KHI NÓI THÌ TA NÓI "CONSISTENT ESTIMATOR**" trông có vẻ như là tính chất của một estimator đơn lẻ.
>
>
>
> Tức là hình dung, với sample X1,X2,...Xn thì kiểu như ta dùng cùng một quy trình inference để xây dựng một chuỗi các point estimator với kích thước mẫu tăng dần. W1(X1), W2(X1,X2),....Wn(X1,...Xn)
>
>
>
> ví dụ, lấy X̄ đi (nó là point estimator cho population mean như đã biết)
>
>
>
> thì ta có:
>
> X̄\_1(X1) = X1,
>
> X̄\_2(X1,X2) = (X1+X2)/2, ...
>
> X̄\_n(X1,..Xn) = (Σi=1:n Xi) / n
>
>
>
> Mình ghi X̄1(X1) là hoàn toàn hợp lệ, vì gs Casella trong mấy chương trước đã nói, X̄, hay S² thật ra chỉ là ghi cho gọn, ghi rõ phải là X̄(𝐗) hay S²(𝐗) để thể hiện nó là function của sample 𝐗

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=0VsNJwvCuyc)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và sâu sắc bản chất của tính vững (consistency) là tính chất tiệm cận thuộc về một dãy các ước lượng thay vì một ước lượng tĩnh đơn lẻ.
>
> **✓ Strengths**
> - Nắm rất vững bản chất: tính vững (consistency) thực chất là tính chất của một dãy ước lượng (sequence of estimators) khi cỡ mẫu n tiến ra vô cùng.
> - Hiểu đúng cơ chế xây dựng dãy ước lượng bằng việc lặp lại cùng một quy trình ước lượng trên cỡ mẫu tăng dần.
> - Lấy ví dụ trung bình mẫu X̄_n rất trực quan, kèm lời giải thích chính xác về bản chất ước lượng là một hàm của mẫu dữ liệu.
>
> **💡 Deeper notes**
> - Sự hội tụ về 'giá trị đúng' (tham số θ) trong định nghĩa tính vững thường được hiểu chuẩn hóa là hội tụ theo xác suất (convergence in probability, gọi là weak consistency), phân biệt với hội tụ hầu chắc chắn (almost sure convergence, gọi là strong consistency).
> - Để dãy ước lượng này xác định chặt chẽ, ta thường giả định mẫu ngẫu nhiên X1, X2, ... là độc lập cùng phân phối (i.i.d) từ họ phân phối f(x|θ).

<br>

<a id="node-tpmiims"></a>

##### Definition 10.1.1 — mathematical definition of consistency
<sub>Định nghĩa 10.1.1 — định nghĩa toán học của tính nhất quán</sub>

<p align="center"><kbd><img src="assets/0jrw9jv6li8l.png" width="80%"></kbd></p>

> [!NOTE]
> Ta được học định nghĩa của cái gọi là một chuỗi các estimator có tính nhất quán (consistent) đó là nếu như Wn thỏa:
>
>
>
> lim n → inf P\_θ(|Wn - θ| &lt; ε) = 1 ∀ε &gt; 0
>
>
>
> Hiểu đại khái là khi kích thước mẫu tăng lên vô hạn thì xác suất mà estimator lệch với θ một khoảng đáng kể (&gt; ε) sẽ tiến về 0 vì cái trên cũng tương đương lim n → inf P\_θ(|Wn - θ| ≥ ε) = 0
>
>
>
> ---
>
>
>
> Dừng lại chút xíu, vì sao P\_θ(|Wn - θ| &lt; ε) lại là hàm theo θ?
>
>
>
> À, đơn giản là vì Wn ở đây là estimator của θ, theo định nghĩa, là một function của sample 𝐗 = (X1,...Xn), cũng còn gọi là một statistic. Và vì vậy, nó là một random variable, có distribution sẽ phụ thuộc θ luôn. Nên xác suất của |Wn - θ| &lt; ε dĩ nhiên là xác suất của một event liên quan đến rv Wn có distribution phụ thuộc θ nên đương nhiên nó phải phụ thuộc θ. Đó mới là lí do có chữ θ ở dưới, chứ ko phải là vì θ xuất hiện trong |Wn - θ|

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu biết rất tốt và sâu sắc về khái niệm tính nhất quán (consistency), đặc biệt là phân tích chính xác ý nghĩa của ký hiệu chỉ số dưới θ trong P_θ.
>
> **✓ Strengths**
> - Nắm vững định nghĩa toán học và ý nghĩa trực quan tương đương của tính nhất quán.
> - Giải thích rất chính xác bản chất của ký hiệu P_θ: chỉ số θ biểu thị không gian xác suất/phân phối của mẫu được tham số hóa bởi θ, chứ không chỉ đơn thuần là hằng số xuất hiện trong biểu thức biến cố.
>
> **💡 Deeper notes**
> - Về thuật ngữ tiếng Việt chuẩn trong toán học: 'sequence' nên dịch là 'dãy' (dãy các ước lượng), còn 'chuỗi' thường dùng để chỉ 'series' (tổng của một dãy).
> - Thực tế xác suất của biến cố phụ thuộc vào θ từ cả hai nguồn: hàm phân phối tích lũy của W_n (qua P_θ) và tâm đối xứng của khoảng sai số (giá trị θ thực sự cần ước lượng trong |W_n - θ|).

<br>

<a id="node-4pzd0to"></a>

###### Definition 10.1.1 — meaning of convergence in probability across parameters
<sub>Định nghĩa 10.1.1 — Ý nghĩa hội tụ xác suất trên không gian tham số</sub>

<p align="center"><kbd><img src="assets/2e24ssorah.png" width="80%"></kbd></p>

> [!NOTE]
> Nhờ hiểu bản chất chữ θ ở dưới chân chữ P (P\_θ(..)) nên ta hiểu đoạn này như vầy:
>
>
>
> Đại ý là trong định nghĩa 5.5.1, có nói về khái niệm gọi là CONVERGENCE IN PROBABILITY: như vầy: Dãy các random variable X1,...Xn được gọi là converge in probability to X nếu như lim n → inf P(|Xn - X| &lt; ε) = 1, lim n → inf P(|Xn - X| ≥ ε) = 0.
>
>
>
> Nhưng ở đây, mình hiểu đoạn này nói vầy:
>
>
>
> Khi mình nói dãy X1,...Xn hội tụ xác suất về X, thì thực ra chúng ta đang xét trong một distribution f(x|θ) với θ mang giá trị nào đó.
>
>
>
> Còn khi nói chuỗi W1, ...Wn hội tụ xác suất về θ, thì ta đang nói trong bất kì một θ nào.
>
>
>
> Có nghĩa là, dù giá trị thực sự của θ là bao nhiêu, thì chuỗi các estimator W1,..Wn (nhắc lại, là các point estimator được xây dựng từ cùng một "công thức", chỉ là với mẫu X có số lượng tăng dần đến infinite) cũng phải hội tụ về đó
>
>
>
> Thành ra trong bối cảnh của chương 10 này, kiểu như với mỗi θ ta sẽ có một thành viên cụ thể trong một họ các distribution index bởi θ. Và trong thành viên nào, thì cũng xảy ra hiện tượng W1,...Wn converge về θ hết.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu bài rất xuất sắc và chính xác về sự khác biệt cốt lõi giữa hội tụ trong xác suất thuần túy (một cấu trúc xác suất đơn lẻ) và tính vững trong thống kê (một họ các cấu trúc xác suất được đánh chỉ số bởi tham số theta).
>
> **✓ Strengths**
> - Nắm bắt rất chính xác bản chất ký hiệu P_θ đại diện cho một họ các độ đo xác suất thay vì chỉ một độ đo duy nhất.
> - Giải thích trực quan và đúng đắn rằng tính vững (consistency) đòi hỏi ước lượng phải hội tụ về đúng giá trị thực θ bất kể giá trị thực đó là gì trong không gian tham số.
>
> **💡 Deeper notes**
> - Trong lý thuyết xác suất thuần túy (như Định nghĩa 5.5.1), một cấu trúc xác suất thường chỉ là một không gian xác suất (Ω, F, P) cố định mà không nhất thiết phải gắn với một họ tham số f(x|θ).

**🔗 See also:** [Definition 5.5.1 — definition](./55_convergence_concepts.md#node-ybskg1i)

<br>

<a id="node-yx0vqu9"></a>

###### Example 10.1.2 — direct proof for normal sample mean
<sub>Ví dụ 10.1.2 — chứng minh trực tiếp cho trung bình mẫu chuẩn</sub>

<p align="center"><kbd><img src="assets/3cll4olsoft.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5tm8as7ielp.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, cho X1,X2,...iid \~ n(θ, 1) và xét dãy các sample mean của random sample size n: X̄\_n = (Σi Xi) / n.
>
>
>
> Còn nhớ, ta đã chứng minh, sample mean X̄ của random sample X1,... Xn \~ normal(μ, σ²) sẽ có distribution normal(μ, σ²/n). Nên ở đây X̄\_n sẽ là random variable \~ normal(θ, 1/n)
>
>
>
> Ôn lại mấy bài trước chút xíu: Ta đang bàn về tính consistency của một point estimator. Theo định nghĩa là khi khi kích thước mẫu tăng lên đến vô hạn thì ta có một dãy các estimator (mỗi cái dựa trên mẫu size tương ứng) sẽ converge in probability về θ thể hiện bởi lim n → inf P(|Wn - θ| &lt; ε) = 1
>
>
>
> Vậy ở đây ta xét xác suất P\_θ(|X̄\_n - θ| &lt; ε) ∀ε
>
>
>
> ⇨ P\_θ(|X̄\_n - θ| &lt; ε) = P\_θ(-ε &lt; X̄\_n - θ &lt; ε)
>
>
>
> = P\_θ(-ε√n &lt; (X̄\_n - θ)/(1/√n) &lt; ε√n)
>
>
>
> X̄\_n \~ n(θ, 1/n)
>
>
>
> Ở trên ta đã nói X̄\_n \~ normal(θ, 1/n) thì theo location scale theorem, (X̄\_n - θ)/(1/√n) sẽ là rv \~ normal(0, 1)
>
>
>
> location scale family: X \~ f(x|θ, σ) thì Z = (X - θ)/σ , Z \~ f(z|0, 1)
>
>
>
> n(μ, σ²): mean = location, std = scale
>
>
>
> X̄\_n \~ normal(θ, 1/n): location θ, scale = 1/√n
>
>
>
> (X̄\_n - θ)/ (1/√n) có phân phối với location 0, scale = 1 ⇒ n(0,1)
>
>
>
> ⇨ P\_θ(-ε√n &lt; Z &lt; ε√n), với Z = X̄\_n - θ/(1/√n), là normal(0,1)
>
>
>
> Vậy thì tới đây dễ thấy khi n → inf, thì P\_θ(-ε√n &lt; Z &lt; ε√n) → P\_θ(-inf &lt; Z &lt; inf) = 1
>
>
>
> Vậy theo định nghĩa X̄ là consistent estimator của θ

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất tốt, giải thích rõ ràng và trực quan bản chất phép chuẩn hóa để chứng minh tính nhất quán thay vì chỉ biến đổi tích phân cơ học.
>
> **✓ Strengths**
> - Nắm vững định nghĩa hội tụ theo xác suất và tính nhất quán (consistency) của ước lượng điểm.
> - Sử dụng phép chuẩn hóa trực tiếp (standardization) về biến ngẫu nhiên Z ~ N(0, 1) giúp các bước biến đổi gọn gàng và dễ hiểu hơn tích phân đổi biến trong sách.
> - Lập luận chặt chẽ khi chỉ ra giới hạn của khoảng đối xứng khi n tiến ra vô cùng.
>
> **💡 Deeper notes**
> - Cần lưu ý điều kiện tiên quyết ε > 0 trong định nghĩa để đảm bảo ε√n → +∞ khi n → ∞.
> - Ở câu 'với Z = X̄_n - θ/(1/√n)' bị thiếu dấu ngoặc ở tử số, dù ở dòng ngay phía trước bạn đã viết đúng dạng (X̄_n - θ)/(1/√n).

**🔗 See also:** [Theorem 5.3.1 — statement and properties of sample mean and variance](./53_sampling_from_the_normal_distribution.md#node-aytwme7)

<br>

<a id="node-u07qsmw"></a>

###### Theorem 10.1.3 — statement and Chebyshev inequality proof
<sub>Định lý 10.1.3 — phát biểu và chứng minh bằng bất đẳng thức Chebyshev</sub>

> ▶ **Video 2/5** bắt đầu ở note này (note 7/42) · [↑ Video 1](#node-eqqhqsv) · [Video 3 ↓](#node-62aug4x) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/rpgc3s7hqf.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại ý là gs nói rằng thường thì ta cũng chẳng cần phải chứng minh một estimator là consistency theo kiểu chứng minh cái nó hội tụ xác suất về θ như trong định nghĩa. Mà có cách khác dễ làm hơn như sau.
>
>
>
> Thứ nhất, cần ôn lại cái bất đẳng thức Chebyshev: P(g(X) ≥ r) ≤ Eg(X) / r với g(x) ≥ 0, r &gt; 0
>
>
>
> Chứng minh rất dễ, làm lại luôn cho vui:
>
>
>
> Xét vế trái, Eg(X), dĩ nhiên LOTUS cho ta tính nó bằng:
>
>
>
> Eg(X) = ∫g(x)f(x)dx với f(x) là pdf của X và tích phân là trên toàn miền -inf:inf.
>
>
>
> mà tích phân vốn có ý nghĩa là phần diện tích dưới đồ thị hàm số trong khoảng đang xét.
>
>
>
> nên nếu g(x) không âm ∫g(x)f(x)dx ≥ ∫\_{x: g(x) ≥ r} g(x)f(x)dx
>
>
>
> Và vì đang xét trên miền {x: g(x) ≥ r} nên
>
>
>
> ∫{x: g(x) ≥ r} g(x)f(x)dx ≥ ∫{x: g(x) ≥ r} rf(x)dx
>
>
>
> = r ∫\_{x: g(x) ≥ r} f(x)dx
>
>
>
> và cái này chính là r P(g(X) ≥ r).
>
>
>
> Vậy Eg(X) ≥ r P(g(X) ≥ r) ⇨ P(g(X) ≥ r) ≤ Eg(X) / r.
>
>
>
> Quay lại đây, áp dụng vào random variable (Wn - θ)², ta cũng có
>
>
>
> P\_θ((Wn - θ)² ≥ ε²) ≤ E\_θ\[(Wn - θ)²\] / ε².
>
>
>
> ⇔ P\_θ(|Wn - θ| ≥ ε) ≤ E\_θ\[(Wn - θ)²\] / ε².
>
>
>
> ---
>
>
>
> Thế thì, tới đây nếu ta chứng minh được Wn thỏa E\_θ\[(|Wn - θ|)²\] / ε² → 0 khi n → inf thì dĩ nhiên vế trái cũng → 0.
>
>
>
> Từ đó ta chỉ cần quan tâm E\_θ\[(Wn - θ)²\]
>
>
>
> Còn nhớ, theo công thức VarX = EX² - (EX)² ⇨ EX² = Var X + (EX)²
>
>
>
> ⇨ E\_θ\[(Wn - θ)²\] = Var(Wn - θ) + \[E\_θ(Wn - θ)\]²
>
>
>
> = Var(Wn) + \[E\_θ(Wn - θ)\]² | Var(X + c) = Var(X)
>
>
>
> Và cái E\_θ(Wn - θ) = E\_θ\[Wn\] - θ, chính là định nghĩa của Bias(Wn).
>
>
>
> ⇨ E\_θ\[(Wn - θ)²\] = Var(Wn - θ) + \[Bias(Wn)\]²
>
>
>
> = Var(Wn) + \[Bias(Wn)\]²
>
>
>
> Và như vậy dĩ nhiên chỉ cần chứng minh Var(Wn) → 0 và Bias(Wn) → 0 khi n → inf, thì E\_θ\[(Wn - θ)²\] sẽ → 0 → P\_θ(|Wn - θ| ≥ ε) → 0, và ta có consistent sequence of estimator Wn của θ

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=poSnFMbZrPE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, diễn giải và chứng minh lại toàn bộ định lý rất mạch lạc, trực quan từ bất đẳng thức Chebyshev (dạng tổng quát/Markov) đến phân rã Mean Squared Error (MSE).
>
> **✓ Strengths**
> - Tự chứng minh lại bất đẳng thức Chebyshev dạng tổng quát thông qua phân tách miền tích phân một cách chính xác và trực quan.
> - Phân tích đúng liên hệ giữa sai số bình phương trung bình (MSE), phương sai và độ chệch (Bias) để dẫn đến điều kiện đủ của tính vững.
>
> **💡 Deeper notes**
> - Chứng minh bất đẳng thức bằng tích phân với hàm mật độ f(x) là áp dụng cho biến ngẫu nhiên liên tục; với biến ngẫu nhiên rời rạc ta dùng tổng sigma (hoặc tổng quát dùng tích phân Lebesgue), nhưng bản chất ý tưởng chứng minh là hoàn toàn tương đương.
> - Cần lưu ý điều kiện của Định lý 10.1.3 là điều kiện đủ chứ không phải điều kiện cần: một ước lượng vẫn có thể vững ngay cả khi phương sai hoặc kỳ vọng của nó không hội tụ về 0 (thậm chí không tồn tại hữu hạn).

**🔗 See also:** [Theorem 3.6.1 — statement and proof](./36_inequalities.md#node-u9zgfoi)

<br>

<a id="node-47kutgs"></a>

###### Theorem 10.1.3 — application to sample mean with finite variance
<sub>Định lý 10.1.3 — ứng dụng cho trung bình mẫu có phương sai hữu hạn</sub>

<p align="center"><kbd><img src="assets/zrgxsperwp.png" width="80%"></kbd></p>

> [!NOTE]
> Áp dụng theorem này, quay lại ví dụ hồi nãy thì chỉ cần lập luận như sau:
>
>
>
> Vì X̄\_n \~ normal(θ, 1/n) ⇨ dĩ nhiên E\_θ\[X̄\_n\] = θ → Bias(X̄\_n) = 0
>
>
>
> Và Var(X̄\_n) = 1/n ⇨ khi n → inf dĩ nhiên Var(X̄\_n) → 0
>
>
>
> Vậy theo theorem vừa rồi X̄\_n là consistent.
>
>
>
> Hơn nữa trong ví dụ đó, là cho X1,...Xn \~ normal(θ, 1) thì ta biết X̄\_n \~ normal(θ, 1/n)
>
>
>
> Nhưng theorem 5.2.6 ta đã học, nói rằng X1,...Xn ko nhất thiết là normal mà chỉ cần có mean μ và variance hữu hạn σ² thì E\[X̄ \] = μ, Var(X̄) cũng bằng σ²/n, nên Bias(X̄\_n) = 0 và Var(X̄\_n) → 0
>
> ⇒ X̄ cũng là consistent estimator của μ
>
>
>
> Như vậy, mọi X̄\_n của một sample iid có population với variance hữu hạn sẽ đều là consistent estimator của μ

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, giải thích rõ ràng và mạch lạc cách áp dụng định lý để kiểm tra tính nhất quán (consistent) của trung bình mẫu cho cả trường hợp phân phối chuẩn lẫn tổng quát với phương sai hữu hạn.
>
> **✓ Strengths**
> - Giải thích chính xác cơ chế của định lý: ước lượng không chệch (Bias = 0) và phương sai triệt tiêu khi n tiến ra vô cùng suy ra tính nhất quán.
> - Khái quát hóa đúng từ trường hợp phân phối chuẩn sang mẫu ngẫu nhiên i.i.d bất kỳ có phương sai hữu hạn.
>
> **💡 Deeper notes**
> - Theo Luật số lớn dạng yếu (Khinchin's WLLN), trung bình mẫu thực chất vẫn nhất quán chỉ cần kỳ vọng hữu hạn (không nhất thiết cần phương sai hữu hạn); tuy nhiên điều kiện phương sai hữu hạn trong giáo trình giúp chứng minh nhanh chóng qua bất đẳng thức Chebyshev.

**🔗 See also:** [Theorem 5.2.6 — statement: mean and variance of X̄ and S²](./52_of_random_variables_from_a_random_sample.md#node-411jdqg)

<br>

<a id="node-itwfbr1"></a>

###### Theorem 10.1.5 — preserving consistency under linear transformations
<sub>Định lý 10.1.5 — bảo toàn tính nhất quán qua phép biến đổi tuyến tính</sub>

<p align="center"><kbd><img src="assets/jv63p5nsi2p.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, gs nói rằng, hồi đầu ta đã đề cập đến việc, có đáng để phải để tâm đến một inconsistent estimator không. Thì ở đây ông nói đại ý là, sở dĩ nói vậy là vì theorem sau đây ta sẽ thấy là, nếu Wn là một consistent estimator thì với dãy a1, a2,...và b1, b2,...thỏa điều kiện dãy a hội tụ về 1, dãy b hội tụ về 0 thì Un = anWn + bn sẽ cũng là một consistent estimator. Ý nói, có rất nhiều consistent estimator, nên ko việc gì phải xem xét một inconsistent

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác trực giác và nội dung cốt lõi của định lý 10.1.5 từ tài liệu.
>
> **✓ Strengths**
> - Nắm bắt chính xác thông điệp chính: sự phong phú của các ước lượng vững là lý do khiến ta ít quan tâm đến các ước lượng không vững.
> - Hiểu đúng điều kiện biến đổi tuyến tính $U_n = a_n W_n + b_n$ với $a_n \to 1$ và $b_n \to 0$ để bảo toàn tính vững.
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ chuẩn xác, 'tính vững' (consistency) là thuộc tính tiệm cận của một dãy các ước lượng $(W_n)$ khi $n \to \infty$, chứ không áp dụng cho một ước lượng đơn lẻ ở cỡ mẫu cố định.
> - Kết quả của Định lý 10.1.5 là hệ quả trực tiếp từ định lý Slutsky áp dụng cho sự hội tụ theo xác suất.

<br>

<a id="node-d19dn75"></a>

###### Theorem 10.1.6 — statement and properties of consistent MLEs
<sub>Định lý 10.1.6 — phát biểu và tính chất nhất quán của MLE</sub>

<p align="center"><kbd><img src="assets/5qh7s62fw0s.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/jjkpmvkmzz.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, cuối cùng, gs nói về một theorem nói rằng, bất kì một ML estimator θ^ml(𝐗) của một parameter θ nào cũng là consistent sequence of estimator của θ, và ông nói đây là lần đầu tiên ta gặp một trường hợp trong đó một cách tiếp cận cụ thể lại đảm bảo ta sẽ có được một estimator có được một tiêu chí tối ưu nào đó. (ông nói vậy là vì, cho đến nay, các phương pháp mà ta học để đi xây dựng một estimator chưa đảm bảo là nó sẽ là cái tốt nhất theo các tiêu chí nào đó, thì ở đây, với tiêu chí consistent, thì MLE approach lại đảm bảo là ta sẽ có được một consistent estimator)
>
>
>
> Theorem 10.1.6 nói rằng, nếu hàm likelihood thỏa tính chất gọi là "regularity conditions" và τ là hàm liên tục theo θ thì: 
>
>
>
> τ(θ^) → (p) τ(θ) 
>
>
>
> (lim n → inf P\_θ(|τ(θ^) - τ(θ)| ≥ ε) = 0)
>
>
>
> Và theo định nghĩa của consistent sequence of estimator rằng: Nếu chuỗi Wn, là estimator của θ hội tụ xác suất về θ thì Wn là consistent sequence of estimator của θ.
>
>
>
> Thì dĩ nhiên ở đây, với θ̂ là estiamtor cho θ thì τ(θ̂ ) cũng sẽ là estimator cho τ(θ), và với việc dãy τ(θ̂ ) hội tụ xác suất về τ(θ) thì dãy τ(θ^) sẽ là consistent sequence of estimator của τ(θ).
>
>
>
> Quay lại xem kĩ hơn phần chứng minh và regularity condition sau.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và đầy đủ nội dung của Định lý 10.1.6 cũng như ý nghĩa quan trọng của phương pháp MLE trong việc đảm bảo tính vững (consistency).
>
> **✓ Strengths**
> - Hiểu chính xác phát biểu của Định lý 10.1.6 về tính vững của ước lượng MLE và tính bất biến qua hàm liên tục tau(theta).
> - Nắm bắt tốt ý nghĩa lý thuyết: đây là phương pháp đầu tiên đưa ra quy trình cụ thể đảm bảo một tính chất tối ưu (tính vững) cho ước lượng.
>
> **💡 Deeper notes**
> - Cần lưu ý ở câu mở đầu 'bất kì một ML estimator... cũng là consistent' chỉ đúng khi các điều kiện chính quy (regularity conditions) được thỏa mãn; nếu vi phạm các điều kiện này (ví dụ như miền giá trị của mẫu phụ thuộc vào tham số theta), MLE có thể không vững hoặc có tốc độ hội tụ khác chuẩn.

**🔗 See also:** [Theorem 10.1.12 — statement and asymptotic normality](#node-n1mqtrr) · [Variance of MLEs — overview of estimation via Fisher information](#node-iwgmm5t) · [Variance of MLEs — consistency of observed Fisher information](#node-cpdjv2x) · [Variance of MLEs — application to binomial sample proportion](#node-ct81g3i)

<br>

<a id="node-e2xtw8s"></a>

###### Limiting variance — motivation from consistency to efficiency
<sub>Giới hạn phương sai — động lực từ tính nhất quán sang hiệu quả</sub>

<p align="center"><kbd><img src="assets/f5biezgmq1f.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là đánh giá chuỗi estimator theo tiêu chí consistency (nhất quán) là nói đến tính chất liên quan đến việc estimator đó có hội tụ về tham số thực hay không
>
>
>
> Để rồi, ta sẽ xét một tiêu chí khác, đánh giá estimator ở khía cạnh: asymptotic variance của nó.
>
>
>
> Có nghĩa là, hiểu đại khái là consistency nói đến việc: à, chuỗi estimator (với sample size tăng dần) sẽ có thể ngày càng estimate chính xác giá trị của param không. Thì efficiency sẽ đánh giá rằng khi sample size tăng dần thì mức biến động của estimator sẽ thế nào.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn và trực quan sự khác biệt cốt lõi giữa consistency (hội tụ về giá trị thực) và efficiency (xem xét phương sai tiệm cận).
>
> **✓ Strengths**
> - Hiểu chính xác bản chất của consistency là sự hội tụ của chuỗi ước lượng về tham số thực khi cỡ mẫu tăng dần.
> - Nắm bắt đúng trọng tâm của efficiency là xem xét phương sai tiệm cận (mức độ biến động) của ước lượng.
>
> **💡 Deeper notes**
> - Trong thống kê suy diễn, efficiency thường mang tính so sánh: giữa các ước lượng nhất quán (consistent) và chuẩn tiệm cận với nhau, ước lượng nào có phương sai tiệm cận nhỏ hơn (hoặc đạt cận dưới Cramér-Rao) thì được coi là hiệu quả hơn.

<br>

<a id="node-62aug4x"></a>

###### Limiting variance — definition and comparison with variance
<sub>Giới hạn phương sai — định nghĩa và so sánh với phương sai</sub>

> ▶ **Video 3/5** bắt đầu ở note này (note 12/42) · [↑ Video 2](#node-u07qsmw) · [Video 4 ↓](#node-slkl4m8) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/u9uk00unw4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/uatx3rz9lok.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/72ycte4wacu.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì gs nói đại khái là khi tính **phương sai tiệm cận (asymptotic variance)**, ta có thể sẽ **bị cám dỗ bởi (tempting) cách làm như sau**: Gọi Tn là estimator (dựa trên sample size n), thì Var(Tn) là variance của Tn, khi đó ta xem xét variance của Tn tại limit:
>
>
>
> lim n → ∞ {kn Var(Tn)}
>
>
>
> Với kn là chuỗi các constant đóng vai trò normalizing constant (chưa hiểu lắm)
>
>
>
> Thế thì ta định nghĩa ra một khái niệm khác: giới hạn phương sai (limiting variance) được định nghĩa bởi: Nếu một (sequence of estimator) có lim n→∞ kn Var(Tn) = τ² &lt; ∞, thì τ² được gọi là **limiting variance**.
>
>
>
> Lấy ví dụ, X̄\_n, là sample mean của iid normal(μ, σ²) sample size n, như đã biết, nó sẽ một normal(μ, σ²/n). Như vậy:
>
>
>
> Var(X̄\_n) = σ²/n ⇨ n Var(X̄\_n) = σ² ⇒ lim n → ∞ n Var(X̄\_n) = σ²
>
>
>
> Và σ² là con số hữu hạn (finite), &lt; ∞.
>
>
>
> Do đó theo định nghĩa trên, σ² là limiting variance của X̄\_n (trong trường hợp này, chuỗi {kn} chính là dãy k1=1, k2=2,....kn=n
>
>
>
> ---
>
>
>
> Thế thì đại ý là, việc đánh giá asymptotic variance bằng cách lấy giới hạn của variance của Tn sẽ không vấn đề gì khi Tn là sample mean, vì lim n → inf Var(Tn) = lim n → inf σ²/n = 0. Và với một số Tn khác cũng vậy.
>
>
>
> Nhưng nếu ta quan tâm đến asymtotic variance của Tn = 1/X̄\_n, thì ta sẽ gặp vấn đề vì Var(Tn) sẽ = inf, vì sao nhỉ?
>
>
>
> Chỉ cần hiểu đại khái, theo định nghĩa Var(Tn) = E\[Tn²\] - (ETn)² = E\[(1/X̄\_n)²\] - \[E(1/X̄\_n)\]²
>
>
>
> Với E\[(1/X̄\_n)²\], theo LOTUS, = ∫(1/x̄\_n)² f(x̄\_n) d(x̄\_n) với f là pdf của X̄\_n. Ta đã biết, X̄\_n có distribution là normal(μ, σ²/n), nên f(x̄\_n) &gt; 0 trong vùng lân cận 0.
>
>
>
> Mà ∫(1/x²) f(x) dx với f(x) &gt; 0 thì là gì, có phải là tổng diện tích của hàm số f(x)/x² từ -∞ tới ∞ hay sao. Ta có thể tách thành phần quanh 0: \[-ε, +ε\] và phần còn lại. Xét phần quanh 0: thì với việc f(x) &gt; 0 nên khi x tiến tới 0 thì 1 / x² sẽ vọt nhanh lên +∞, khiến diện tích phần này nổ ra inf. Kéo theo ∫(1/x²) f(x) dx vọt lên +∞
>
>
>
> ---
>
>
>
> Vấn đề là, trong ví dụ 5.5.23, mình đã học về Delta method giúp ta có công thức tính xấp xỉ mean và variance của 1/X̄\_n, có thể ôn lại chút xíu như sau:
>
>
>
> Delta method rất đơn giản thôi: Giả sử ta đang muốn xem xét random variable g(T) (T là random variable nào đó \~ f(t|μ). Thì lập luận như vầy: Theo giải tích, nếu xét phạm vi t \~ μ, thì ta có xấp xỉ bậc một: g(t) ≈ g(μ) + g'(μ)(t-μ)
>
>
>
> **Áp dụng hai cái hàm số xấp xỉ nhau này lên random variable T, ta sẽ có hai random variable xấp xỉ**:\
> \
> g(T) ≈ g(μ) + g'(μ)(T-μ)
>
>
>
> Thế thì xét E\_μ\[g(T)\], vì xấp xỉ trên nên ta có:
>
>
>
> E\_μ\[g(T)\] ≈ E\_μ\[g(μ) + g'(μ)(T-μ)\] = E\_μ\[g(μ)\] + E\_μ\[g'(μ)(T-μ)\]
>
>
>
> = g(μ) + g'(μ) E\_μ(T-μ)
>
>
>
> = g(μ) + g'(μ) (E\_μ\[T\]-μ)
>
>
>
> = g(μ) + g'(μ) (μ-μ)
>
>
>
> = g(μ)
>
>
>
> Vậy E\_μ\[g(T)\] ≈ g(μ)
>
>
>
> Còn Var\_μ\[g(T)\] = E\_μ{g(T) - E\_μ\[g(T)\]}²
>
>
>
> ≈ E\_μ{g(T) - g(μ)}² (thay E\_μ\[g(T)\] ≈ g(μ))
>
>
>
> ≈ E\_μ{g(μ) + g'(μ)(T-μ) - g(μ)}² (thay g(T) ≈ g(μ) + g'(μ)(T-μ))
>
>
>
> = E\_μ\[g'(μ)(T-μ)\]²
>
>
>
> = (g'(μ))² E\_μ\[(T-μ)\]²
>
>
>
> = (g'(μ))² Var\_μ\[T\]
>
>
>
> Viết lại: Var\_μ\[g(T)\] ≈ (g'(μ))² Var\_μ\[T\]. nói bằng lời:
>
>
>
> "phương sai của g(T) có thể xấp xỉ bởi bình phương hàm số g'(t) tính tại μ, nhân với phương sai của T"
>
>
>
> Áp dụng với T = X̄\_n, g(t) = 1/t ⇨ g'(t) = -1/t² ⇒ g'(μ) = -1/μ²
>
>
>
> Var\[1/X̄\_n\] = (-1/μ²)² Var\_μ\[X̄\] ≈ (1/μ⁴) Var\_μ\[X̄\]
>
>
>
> = (1/μ⁴) (σ²/n) (VarX̄ như đã biết = σ²/n, xem link tới theorem 5.2.6)
>
>
>
> Và như vậy, ý chính muốn nói, với Tn = 1/X̄\_n, thì khi ta tính chính xác variance của nó, được ∞. Nhưng tính xấp xỉ, thì lại là (1/μ⁴) Var\_μ\[X̄\]
>
>
>
> ---
>
>
>
> Như vậy, tóm lại, việc tính asymptotic variance của Tn theo kiểu lấy Variance của Tn tại limit (lim n → inf Var(Tn), gọi là limiting variance không ổn, trong khi đó, dùng cách làm xấp xỉ thì lại thực tế hơn và hữu ích hơn. Thành ra ta sẽ có **định nghĩa chính thức của asymptotic variance** như sau:
>
>
>
> đó là, cho chuỗi estimator (dựa trên sample size n) Tn: sao cho kn (Tn - τ(θ)) hội tụ phân phối về n(0, σ²), khi đó σ² gọi là asymptotic variance của Tn. Có nghĩa là, thì **thay vì dùng Var(Tn) tại limit, ta dùng variance của cái phân phối normal là limit distribution của** kn (Tn - τ(θ)) **làm asymptotic variance**. Như vậy, với Tn = 1/X̄, thay vì dùng Var(1/X̄) tại limit (=inf), ta đi tìm limit distribution của kn(1/X̄ - 1/θ) và lấy phương sai của nó (chú ý, cái này ko phải là (1/μ⁴) Var\_μ\[X̄\] nhé, vì (1/μ⁴) Var\_μ\[X̄\] chỉ là xấp xỉ của phương sai chính xác Var\_μ\[X̄\], khác với khái niệm phương sai tiệm cận - là phương sai của limiting distribution)
>
>
>
> Và một điểm thú vị nữa, đó là asymptotic variance thì luôn ≤ hơn limiting variance.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=6VEx9tZ_djo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm bắt trọn vẹn bản chất sự khác biệt giữa limiting variance và asymptotic variance, đồng thời tự chứng minh lại trực giác phân kỳ của phương sai và công thức Delta method một cách rõ ràng.
>
> **✓ Strengths**
> - Phân biệt chính xác giữa limiting variance (giới hạn của phương sai mẫu hữu hạn) và asymptotic variance (phương sai của phân phối tiệm cận/chuẩn hóa).
> - Tự giải thích rất trực quan và toán học lý do vì sao Var(1/X̄_n) = ∞ bằng cách phân tích tích phân LOTUS tại lân cận điểm 0.
> - Tự tái lập dẫn xuất phương pháp Delta bậc 1 để tìm xấp xỉ mean và variance của g(T) rất mạch lạc và đúng đắn.
> - Nhận diện chuẩn xác hằng số chuẩn hóa k_n = n cho trường hợp sample mean khi tính limiting variance (tránh được lỗi in ấn trong một số bản sách ghi √n).
>
> **💡 Deeper notes**
> - Lưu ý ký hiệu k_n trong sách giáo khoa được dùng ở 2 định nghĩa với quy ước khác nhau: Ở Định nghĩa 10.1.7 (Limiting variance), k_n thường là bậc n vì nhân trực tiếp với Var(T_n) ~ O(1/n). Ở Định nghĩa 10.1.9 (Asymptotic variance), k_n thường là bậc √n vì nhân trực tiếp với biến ngẫu nhiên [T_n - τ(θ)], do đó khi tính phương sai của biến chuẩn hóa này thì hệ số phương sai thực chất được nhân bởi k_n^2 = n.
> - Phát biểu 'asymptotic variance luôn nhỏ hơn hoặc bằng limiting variance' xuất phát từ Bất đẳng thức Fatou áp dụng cho dãy kỳ vọng bình phương của biến tiệm cận.

**🔗 See also:** [Taylor approximations — variance of the odds estimator](./55_convergence_concepts.md#node-44z7xj9) · [Definition 10.1.11 — attaining the Cramér-Rao lower bound](#node-bgijdqy) · [ARE of median to mean — asymptotic normality of the median](./102_robustness.md#node-zvthtrd) · [Theorem 5.2.6 — statement: mean and variance of X̄ and S²](./52_of_random_variables_from_a_random_sample.md#node-411jdqg) · [Definition 7.1.1 — estimator vs. estimate](./71_introduction.md#node-x5zhf0j)

<br>

<a id="node-slkl4m8"></a>

###### Example 10.1.10 — large-sample mixture variances
<sub>Ví dụ 10.1.10 — phương sai trong mô hình hỗn hợp mẫu lớn</sub>

> ▶ **Video 4/5** bắt đầu ở note này (note 13/42) · [↑ Video 3](#node-62aug4x) · [Video 5 ↓](#node-bgijdqy) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/h6lw6s2q3q.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này ta có một hierarchical modal:
>
>
>
> Yn|Wn=wn \~ n(0, wn + (1-wn)σn²)
>
>
>
> (đọc là, dựa trên Wn mang giá trị cụ thể wn, thì Yn \~ n(0, wn + (1-wn)σn²))
>
>
>
> Wn \~ Bern(pn)
>
>
>
> Đã gặp cái này ở mấy chương trước có nghĩa là nếu biết giá trị của Wn (= wn) thì Yn là normal mean 0 có variance wn + (1-wn) σn². Và bản thân Wn thì là một rv \~ Bern(pn).
>
>
>
> Vậy thì ở đây, gs nói cái này cũng chính là mixture model khi ta thấy Yn \~ n(0,1) với xác suất pn và Yn \~ n(0, σn²) với xác suất 1 - pn. Là sao ta:
>
>
>
> Khái niệm mixture model, trong sách này (Casella) cho đến giờ chưa được nghe. Nhưng, qua chapter 2 của PRML của C.Bishop đã biết khái niệm mixture model, cũng đơn giản, đại khái như sau: f(x) = convex combination của các fi(x): ∑i αi fi(x). với fi(x) là các pdf của distribution. Ví dụ f(x|μ, σ²) = Σi αi fi(x|μi, σi²) với fi là pdf của Normal(μi, σi²), và αi ≥ 0 ∀i, và ∑i αi = 1, thì ta sẽ có một Gaussian (normal) mixture.
>
>
>
> Vậy thì ở đây, ta có f1(x|0,1) là pdf của Normal(0,1) và f2(x|0, σn²) là pdf của Normal(0, σn²) và convex combination coefficient là α1 = pn và α2 = 1-pn.
>
>
>
> Chú ý là Yn|(Wn=wn) \~ n(0, wn + (1 - wn) σn²) & Wn \~ Bern(pn), cũng là cái Gaussian mixture nói trên, KHÔNG PHẢI LÀ MỘT NORMAL DISTRIBUTION có variance là wn + (1 - wn) σn². Mà cách viết n(0, wn + (1 - wn) σn²) chỉ có nghĩa là, nếu Wn = 1 (vốn là sự kiện có xác suất xảy ra là pn) thì Yn|Wn=1 sẽ là rv \~ normal(0,1), và nếu Wn = 0, là sự kiện có xác suất xảy ra là 1-pn, thì Yn|Wn=0 sẽ là rv \~ normal(0, σn²). Nên gs mới nói câu "ta quan sát thấy Yn \~n(0,1) với xác suất pn và Yn\~n(0, σn²) với xác suất 1-pn.
>
>
>
> ---
>
>
>
> Dùng công thức 4.4.7 (xem link) ta có thể có công thức của Var(Yn) = pn + (1 - pn)σn², để rồi ta sẽ nhận định rằng cái này tại limit (tức limiting variance) chỉ hữu hạn nếu giá trị tại limit của (1 - pn)σn² cũng hữu hạn.
>
>
>
> Var(Yn) = E\[Var(Yn|Wn)\] + Var\[E(Yn|Wn)\]
>
>
>
> Với Yn|Wn=wn \~ n(0, wn + (1-wn)σn²) thì:
>
>
>
> Var(Yn|Wn=wn) = wn + (1-wn)σn²
>
>
>
> ⇒ Var(Yn|Wn) = Wn + (1-Wn)σn²
>
>
>
> ⇒ E\[Var(Yn|Wn)\] = E\[Wn + (1-Wn)σn²\] = E\[Wn\] + E\[(1-Wn)\]σn² = pn + (1-pn)σn²
>
>
>
> Còn E(Yn|Wn) = 0, nên Var\[E(Yn|Wn)\] = 0
>
>
>
> Vậy Var(Yn) = pn + (1-pn)σn²
>
>
>
> limiting variance: cho n → ∞ thì Var(Yn) → ?
>
>
>
> asymptotic variance: cho n → ∞, Yn → (d) n(μ, σ²))
>
>
>
>
>
> ---
>
>
>
> Nhưng với asymptotic variance thì ta sẽ tính được = 1. Thử xem họ tính vậy là sao?
>
>
>
> P(Yn &lt; a) = pnP(Z &lt; a) + (1-pn) P(Z &lt; a/σn), dòng này là sao?
>
>
>
> P(Yn &lt; a) tức là F_Yn(a) (cdf của Yn tại a)
>
>
>
> gọi fYn là pdf của Yn, ta biết theo định nghĩa của cdf và pdf, ta có:
>
>
>
> FYn(a) = ∫-inf:a fYn(t)dt
>
>
>
> Vì Yn \~ Gaussian mixture → fYn(t) = pn N(t|0,1) + (1-pn) N(t|0, σn²)
>
>
>
> ⇨ FYn(a) = ∫-inf:a fYn(t)dt = ∫-inf:a\[pn N(t|0,1) + (1-pn) N(t|0, σn²)\] dt
>
>
>
> = ∫-inf:a \[pn N(t|0,1)\] dt + ∫-inf:a \[(1-pn) N(t|0, σn²)\] dt
>
>
>
> = pn ∫-inf:a N(t|0,1) dt + (1-pn) ∫-inf:a N(t|0, σn²) dt
>
>
>
> = pn ∫-inf:a N(t|0,1) dt + (1-pn) ∫-inf:a N(t|0, σn²) dt
>
>
>
> ∫-inf:a N(t|0,1) dt chính là cdf tại a của Z \~ normal(0,1), tức FZ(a), cũng là P(Z &lt; a)
>
>
>
> còn ∫-inf:a N(t|0, σn²) dt chính là cdf tại a của W \~ normal(0, σn²), tức FW(a), và cũng là P(W &lt; a)
>
>
>
> Mà theo location scale theorem ta cũng biết W chính là Z σn, nên P(W ≤ a) = P(Zσn ≤ a) = P(Z ≤ a/σn)
>
>
>
> Vậy ta có P(Yn &lt; a) = pn P(Z &lt; a) + (1-pn) P(Z &lt; a/σn).
>
>
>
> ---
>
>
>
> Thế thì, hồi nãy, với limiting variance ta nói, chỉ khi (1-pn)σn² → giá trị hữu hạn khi n → inf thì limiting variance mới finite.
>
>
>
> Vậy thì ở đây, ta thử cho (1-pn)σn² → inf luôn (bằng cách cho pn → 1 và σn → ∞ sao cho (1-pn)σn² → inf), thì ta sẽ thấy khi đó:
>
>
>
> pn → 1
>
>
>
> P(Z &lt; a) → P(Z &lt; a)
>
>
>
> ⇒ pn P(Z &lt; a) → 1 × P(Z &lt; a) = P(Z &lt; a)
>
>
>
> P(Z &lt; a/σn) → P(Z &lt; 0) = 1/2
>
>
>
> (1-pn) → 1 - 1 = 0
>
>
>
> ⇒ (1-pn) P(Z &lt; a/σn) → 0 × 1/2 = 0
>
>
>
> Vậy P(Yn &lt; a) → 1 × P(Z &lt; a) + 0 × (1/2) = P(Z &lt; a)
>
>
>
> Mà P(Yn &lt; a) → P(Z &lt; a) tức là FYn(a) → FZ(a), theo định nghĩa cuả hội tụ phân phối (converge in distribution), đây chính là nói Yn → (d) Z. Và theo định nghĩa của asysmtotic variance, là variance của limiting distribution, thì ta có asymtotic variance của Yn = Var(Z) = 1.
>
>
>
> Như vậy, khi ta cho pn → 1, σn → ∞ thì:
>
>
>
> limiting variance = inf (vì pn + (1-pn)σn² → inf)
>
>
>
> nhưng
>
>
>
> asymptotic variance = 1
>
>
>
> Và điều này chỉ rõ một điều nói ở trên: là dùng limiting variance (tức giá trị của Var(Tn) tại limit) là không hữu ích và cũng không thực tế bằng việc dùng asymptotic variance (variance của limiting distribution). Mà việc khi ta cho pn → 1 và σn → ∞ với hai kết quả trái ngược nhau ở trên có ý nghĩa rất hay như sau:
>
>
>
> Cho pn → 1, tức là cho xác suất chọn được n(0,1) là rất rất lớn, đồng nghĩa rất rất hiếm xảy ra việc chọn được n(0, σn²). Nhưng đồng thời cho σn → ∞ tức là cho nó rất rất lớn. Thì cái limiting variance dở ở chỗ, nó vẫn cho rằng có xác suất dương nào đó (dù vô cùng nhỏ) xảy ra việc chọn cái normal có variance khổng lồ, nên nó cho rằng variance tổng (ý là limiting variance) là khổng lồ. Trong khi đó, thực tế thì, thật ra với xác suất cực lớn của việc chọn được n(0,1) thì variance = 1 sẽ hợp lí hơn, cũng là nói asymptotic variance sẽ thực tế hơn.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=lrqdnM_G9_Q)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu cặn kẽ từ bản chất phân phối hỗn hợp (mixture model) đến việc tự diễn giải chi tiết hai công thức tính Var(Yn) và hàm phân phối tích lũy P(Yn < a). Phần trực giác so sánh giữa limiting variance và asymptotic variance được giải thích rất gãy gọn và chính xác.
>
> **✓ Strengths**
> - Hiểu đúng và làm rõ được biểu diễn phân cấp (hierarchical) tương đương với Gaussian mixture.
> - Tự chứng minh chi tiết công thức định lý luật kỳ vọng toàn phần/phương sai toàn phần (Theorem 4.4.7) để ra Var(Yn).
> - Diễn giải toán học rất mạch lạc về việc chuyển đổi CDF của Yn qua chuẩn hóa Normal standard và quy tắc tích phân phân phối hỗn hợp.
> - Chứng minh chặt chẽ sự hội tụ theo phân phối Yn ->d N(0, 1) khi cho pn -> 1 và sigma_n -> inf, từ đó suy ra asymptotic variance = 1.
> - Nêu bật được trực giác sâu sắc về sự khác biệt giữa limiting variance (giới hạn của phương sai) và asymptotic variance (phương sai của phân phối giới hạn).
>
> **💡 Deeper notes**
> - Về mặt bản chất thống kê, không hẳn là limiting variance 'dở' hơn asymptotic variance trong mọi trường hợp; việc variance thực tế phân kỳ phản ánh độ nhạy cực lớn với các giá trị ngoại lai (outliers / heavy tails), trong khi asymptotic distribution mô tả hành vi của phần lớn dữ liệu (bulk of the distribution). Cả hai đại lượng bổ trợ góc nhìn cho nhau.

**🔗 See also:** [Theorem 4.4.7 — statement and proof](./44_hierarchical_model_mixture_distribution.md#node-ivmktz5)

<br>

<a id="node-bgijdqy"></a>

###### Definition 10.1.11 — attaining the Cramér-Rao lower bound
<sub>Định nghĩa 10.1.11 — đạt được chặn dưới Cramér-Rao</sub>

> ▶ **Video 5/5** bắt đầu ở note này (note 14/42) · [↑ Video 4](#node-slkl4m8) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/5d0rs02tpvy.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/8o8pvitfgzi.png" width="80%"></kbd></p>

> [!NOTE]
> Nói ngắn gọn, ở đây người ta **định nghĩa** ra cái gọi là khi nào thì **chuỗi estimator Wn** được gọi là **ASYMPTOTICALLY EFFICIENT** của một parameter τ(θ), đó là nếu như **asymptotic variance của nó có thể đạt được giá trị variance nhỏ nhất được thể hiện bởi giá trị chặn dưới Cramer-Rao (lower bound)**.
>
>
>
> ---
>
>
>
> Để hiểu cái này, ta sẽ cần liên hệ lại (nhớ lại) kiến thức về Cramer-Rao Lower Bound là cái gì), đã học ở chap 7, trong phần đánh giá chất lượng của các point estimator. Nói ngắn gọn, khi cần phải đánh giá các estimator (evaluating estimator quality), thì một tiêu chí quan trọng là MSE, được định nghĩa là một hàm của estimator: MSE(W(𝐗)) = E\_θ\[(W(𝐗) - θ)²\], và ta muốn cái này càng nhỏ càng tốt. Sau đó, bằng cách biến đổi chút, ta sẽ cho thấy nó = Var\_θ \[W(𝐗)\] + \[Bias(W(𝐗)\]² với Bias(W(𝐗)) = E\_θ\[W(𝐗)\] - θ. Để rồi, câu chuyện tiếp theo là, giả sử ta **xét một đám các estimator có cùng bias** (đồng nghĩa có cùng kì vọng E\_θ\[W(𝐗)\]), thì thằng nào có Var\_θ\[W(𝐗)\] nhỏ nhất sẽ là tốt nhất.
>
>
>
> ---
>
>
>
> Thế thì, việc tính variance có thể phức tạp, và quan trọng hơn, trong nhiều trường hợp, ta cũng không thể biết được rằng, một estimator có variance nào đó có phải là nhỏ nhất hay không. Từ đó, mới nói đến một công cụ cho vấn đề này: **Cramer Rao Lower Bound**. Đây chỉ đơn giản là một theorem, nói rằng, giả sử ta có bối cảnh thỏa mãn yêu cầu đề ra nào đó (xem cụ thể trong theorem) thì khi đó, ta có thể **xác định được cái lower bound của** Var\_θ(W(𝐗)), từ đó, **nếu ta có một estimator có variance bằng với chặn dưới này, thì có thể kết luận nó chính là cái tốt nhất** (cái tốt nhất trong đám các estimator có chung bias, và nếu đang xét đám các unbiased estiamtor thì ta gọi nó là uniformly minimum variance unbiased estimator)
>
>
>
> ---
>
>
>
> Cramer Rao Inequality:
>
>
>
> Var\_θ(W(𝐗)) ≥ \[d/dθ E\_θ\[W(𝐗)\]\]² / E\_θ\[(∂/∂θ log f(𝐗|θ))²\]
>
>
>
> = \[d/dθ E\_θ\[W(𝐗)\]\]² / 𝐈n(θ)
>
>
>
> với 𝐈n(θ) = E\_θ\[(∂/∂θ log f(𝐗|θ))²\], do iid = n E\_θ\[(∂/∂θ log f(Xi|θ))²\] = n 𝐈1(θ)
>
> \
> Vậy Var\_θ(W(𝐗)) ≥ \[d/dθ E\_θ(W(𝐗))\]² / n 𝐈1(θ)
>
>
>
> Và CRLB của Var\_θ(W(𝐗)) là \[d/dθ E\_θ(W(𝐗))\]² / n 𝐈1(θ)
>
>
>
> ---
>
>
>
> Quay lại đây, định nghĩa Wn của chuỗi estimator cho τ(θ) có tính tiệm cận hiệu quả đó là khi √n(Wn - τ(θ)) → (d) n(0, \[τ'(θ)\]² / 𝐈1(θ))
>
>
>
> Mà theo định nghĩa của khái niệm phương sai tiệm cận: nếu kn(Wn - τ(θ)) → (d) n(0, σ²) thì Wn có phương sai tiệm cận (Avar) là σ². Và điều này cũng đồng nghĩa khi n lớn Var\[kn(Wn - τ(θ))\] ≈ σ²
>
>
>
> Avar(Wn) = σ² ⇔ kn(Wn - τ(θ)) →(d) n(0, σ²) và (có thể du di mà nói rằng) khi n lớn Var(kn(Wn - τ(θ)) ≈ σ² ⇒ kn² Var(Wn) ≈ σ² ⇔ Var(Wn) ≈ σ²/kn²
>
>
>
> (sở dĩ nói du di là vì, việc phân phối của kn(Wn - τ(θ)) hội tụ về n(0, σ²) không chắc dẫn đến Var(kn(Wn - τ(θ)) sẽ hội tụ về σ²)
>
>
>
> Chú ý sẽ sai nếu nói: Avar(Wn) = σ² không có nghĩa là Wn → n(0, σ²) để rồi khi n lớn Var(Wn) ≈ σ². Đó là sai.
>
>
>
>
>
> ---
>
>
>
>
>
> Nên ở đây việc ta có √n(Wn - τ(θ)) → (d) n(0, \[τ'(θ)\]² / 𝐈1(θ)) chính là nói:
>
>
>
> Avar(Wn) = \[τ'(θ)\]² / 𝐈1(θ),
>
>
>
> ⇔ khi n lớn Var\[√n(Wn - τ(θ))\] ≈ \[τ'(θ)\]² / 𝐈1(θ)
>
>
>
> ⇔ nVar\[(Wn\] ≈ \[τ'(θ)\]² / 𝐈1(θ) (dùng tính chất Var(αX + β) = α² Var(X))
>
>
>
> ⇔ Var(Wn) ≈ \[τ'(θ)\]² / n 𝐈1(θ)
>
>
>
> Nếu Wn là unbiased estimator cho τ(θ): E\[Wn\] = τ(θ) ⇨ τ'(θ) = d/dθ E\[Wn\], và từ đó cái ở trên tương đương:
>
>
>
> ⇔ Var(Wn) ≈ \[d/dθ E\[Wn\]\]² / n 𝐈1(θ) 
>
>
>
> và đây chính là CRLB của estimator Wn ta vừa ôn lại ở trên kia.
>
>
>
> ---
>
>
>
> Như vậy có thể hiểu rằng, đúng là nếu theo định nghĩa thế nào là một estimator tiệm cận hiệu quả thì estimator Wn sẽ có phương sai tiệm cận bằng đúng CRLB.
>
>
>
> Tuy nhiên phải chú ý.
>
>
>
> Nhìn lại thì \[τ'(θ)\]²/ 𝐈n((θ) chỉ là CRLB của estimator có E\[Wn\] = τ(θ) hoặc là một unbiases estimator khi khi n lớn vô cùng thì E\[Wn\] = τ(θ), trong khi đó định nghĩa 10.1.11 không đề cập vụ này.
>
>
>
> Nên ta hiểu định nghĩa 10.1.11 không trực tiếp áp dụng Theorem 7.3.9, mà chỉ lấy tinh thần của CRLB: Dùng tử số là \[τ'(θ)\]² thay vì (∂/∂θ E\_θ\[W\])²), và CRLB = \[\[τ'(θ)\]²/n𝐈1(θ)\] được dùng như mốc chuẩn của các unbiased estimator

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=rHKq8KZxzcw)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu bản chất khái niệm và phân biệt rõ ràng giữa phương sai mẫu hữu hạn, phân phối tiệm cận và tinh thần của chặn dưới Cramér–Rao.
>
> **🟡 Minor issues**
>
> **1.** *"Avar(Wn) = σ² ⇔ kn(Wn - τ(θ)) →(d) n(0, σ²)"*
>
> Về mặt thuật ngữ chuẩn trong một số giáo trình (như Casella & Berger), σ² là phương sai tiệm cận của dãy chuẩn hóa kn(Wn - τ(θ)), còn phương sai tiệm cận của bản thân Wn thường được quy ước là σ²/kn². Bạn đã hiểu bản chất này ở các dòng sau nhưng dòng định nghĩa ban đầu viết hơi gộp.
>
>
> **✓ Strengths**
> - Nhận diện chính xác sự khác biệt giữa hội tụ theo phân phối và hội tụ của phương sai (phương sai tiệm cận vs phương sai mẫu hữu hạn).
> - Hiểu rõ tại sao sách dùng cụm từ 'in the spirit of CRLB': định nghĩa tiệm cận dùng [τ'(θ)]² thay vì đạo hàm kỳ vọng mẫu hữu hạn d/dθ E[Wn], đóng vai trò như chuẩn đối sánh của ước lượng không chệch.
> - Kết nối mạch lạc giữa lý thuyết đánh giá ước lượng (MSE, bias-variance tradeoff) ở chương 7 với tính hiệu quả tiệm cận ở chương 10.
>
> **💡 Deeper notes**
> - Lý do sách nói 'in the spirit of CRLB' thay vì khẳng định đây là chặn dưới tuyệt đối cho mọi estimator trong trường hợp tiệm cận là vì tồn tại các ước lượng 'siêu hiệu quả' (superefficient estimators, ví dụ Hodges' estimator) có phương sai tiệm cận nhỏ hơn CRLB tại một số điểm tham số có độ đo 0; do đó tính tối ưu tiệm cận thực sự cần thêm điều kiện chính quy (regular estimators / LAN framework).

**🔗 See also:** [Theorem 7.3.9 — statement: cramér-Rao lower bound inequality](./73_methods_of_evaluating_estimators.md#node-1qs416c) · [Variance of MLEs — overview of estimation via Fisher information](#node-iwgmm5t) · [Limiting variance — definition and comparison with variance](#node-62aug4x) · [Section 10.3.2 — role of asymptotic normality of MLE](./103_hypothesis_testing.md#node-l86tt7u) · [Wald test — definition of the Wald test statistic](./103_hypothesis_testing.md#node-2zkyopq) · [Approximate MLE intervals — asymptotic distribution of MLE and variance](./104_interval_estimation.md#node-tsuffya)

<br>

<a id="node-n1mqtrr"></a>

###### Theorem 10.1.12 — statement and asymptotic normality
<sub>Định lý 10.1.12 — phát biểu và tính chuẩn tiệm cận</sub>

<p align="center"><kbd><img src="assets/yel24x532d9.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, tiếp theo là một theorem nói rằng, dưới một số điều kiện nhất định (xem thêm trong phần Miscellanea) của hàm f(x|θ) và gọi θ̂ là ML estimator của θ, τ là hàm liên tục nào đó. Theorem này nói rằng:
>
>
>
> √n (τ(θ̂) - τ(θ)) sẽ hội tụ phân phối về n(0, ν(θ)) với ν(θ) là Cramer Rao Lower Bound (1)
>
>
>
> Điều này có nghĩa là dưới những điều kiện nhất định nói trên, thì τ(θ̂) sẽ là một consistent và asymptotically efficient estimator của τ(θ).
>
>
>
> Nên hiểu, (1) hàm ý hai thứ:
>
>
>
> i) τ(θ̂) → (p) τ(θ), và theo định nghĩa, đây cho thấy τ(θ̂) là consistent sequence of estimator của τ(θ). Chứng minh nhanh:
>
>
>
> Ta có √n (τ(θ̂) - τ(θ)) → (d) n(0, ν(θ)) thì phải hiểu là √n (τ(θ̂) - τ(θ)) → (d) Z \~ n(0, ν(θ))
>
>
>
> (√n (τ(θ̂) - τ(θ)) sẽ trở thành một random variable có phân phối n(0, ν(θ)).
>
>
>
> Và 1/√n → 0 (đơn giản là vì lim n→inf 1/√n = 0
>
>
>
> Theo Slusky theorem: nếu Xn → (d) X, Yn → constant a thì XnYn → (d) aX, vậy áp dụng vào đây √n (τ(θ̂) - τ(θ)) × 1/√n → (d) 0 × Z = 0.
>
>
>
> Mà theo một theorem 5.5.13, nói rằng, nếu Xn → (d) constant μ ⇔ Xn → (p) constant μ. Nên áp dụng theorem này, ta có √n (τ(θ̂) - τ(θ)) × 1/√n = τ(θ̂) - τ(θ) cũng → (p) contant 0. Và theo định nghĩa của consistent sequence of estimator, nếu lim (n → ∞) P\_θ(|Wn - θ| &lt; ε) = 1 ∀ε, cũng chính là nói Wn → (p) θ, thì Wn là consistent sequence of estimator. Vậy, theo đó, τ(θ̂) là consistent sequence of estimator của τ(θ)
>
>
>
> (nói là chuỗi là bởi vì phải tự hiểu θ̂ là MLE, có bản chất cũng là một statistic, một hàm của sample size n).
>
>
>
> ii) phân phối đích có variance là ν(θ), tức là cái này chính là asymptotically variance của τ(θ̂), mà cái này là CRLB, thì theo định nghĩa của asymtoptically efficient, thì τ(θ̂) chính là một asymtoptically efficient sequence of estimator của τ(θ)
>
>
>
> Và nhờ phân tích trên mình cũng sẽ thấy rằng, thật ra efficient chính là sẽ consistent. Là sao? Là vì theo định nghĩa của efficient: √n (τ(θ̂) - τ(θ)) sẽ hội tụ phân phối về n(0, ν(θ)) với ν(θ) là Cramer Rao Lower Bound, thì dựa vào cái định nghĩa này, ta chứng minh như ở trên để cho thấy tính consistent. Vậy thì một sequence estimator thỏa định nghĩa này, sẽ là efficient và cũng tự nhiên là consistent, nên nói cách khác, efficient bao hàm consistent, thành ra nói vừa efficient vừa consistent là thừa (redundant), mà trong phần sau gs nói chính là này.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc định lý và tự chứng minh lại được tính nhất quán (consistency) từ tính chuẩn tiệm cận thông qua định lý Slutsky. Chỉ có vài điểm diễn đạt chưa hoàn toàn chuẩn xác về mặt giới hạn và hội tụ phân phối.
>
> **🟡 Minor issues**
>
> **1.** *"P_θ(|Wn - θ| < ε) = 1 ∀ε"*
>
> Định nghĩa hội tụ theo xác suất / tính nhất quán thiếu dấu giới hạn: phải là lim_{n → ∞} P_θ(|W_n - θ| < ε) = 1 với mọi ε > 0, thay vì viết xác suất bằng 1 với mọi n.
>
> **2.** *"(√n (τ(θ^) - τ(θ)) sẽ trở thành một random variable có phân phối n(0, ν(θ))"*
>
> Về mặt khái niệm, hội tụ phân phối (convergence in distribution) có nghĩa là hàm phân phối tích lũy (CDF) của dãy hội tụ điểm về CDF của N(0, ν(θ)), chứ biến ngẫu nhiên không thực sự 'biến thành' biến chuẩn ở vô cùng.
>
>
> **✓ Strengths**
> - Vận dụng định lý Slutsky và tính chất tương đương giữa hội tụ phân phối về hằng số và hội tụ theo xác suất rất chuẩn xác và khúc chiết.
> - Rút ra nhận xét sâu sắc và chính xác rằng định nghĩa hiệu quả tiệm cận (chuẩn tiệm cận với phương sai CRLB) đã bao hàm sẵn tính nhất quán.
>
> **💡 Deeper notes**
> - Dù định lý trong sách ghi τ(θ) là 'continuous function', trên thực tế để tính toán CRLB cho τ(θ) (thông qua Delta method [τ'(θ)]² / I(θ)), hàm τ(θ) thường đòi hỏi phải khả vi và có đạo hàm liên tục khác 0.
> - Thuật ngữ 'asymptotic variance' trong ngữ cảnh chuẩn tiệm cận là phương sai của phân phối giới hạn ν(θ), không nhất thiết bằng lim Var(√n τ(θ^)) nếu các đuôi phân phối không khả tích đồng đều.

**🔗 See also:** [Theorem 10.1.6 — statement and properties of consistent MLEs](#node-d19dn75) · [Theorem 5.5.17 — statement](./55_convergence_concepts.md#node-uwbmbt7) · [Theorem 5.5.12 — equivalence for constant limit](./55_convergence_concepts.md#node-wqcasc6) · [CRLB calculation — meaning: fisher information and information inequality](./73_methods_of_evaluating_estimators.md#node-ihoar4m) · [Theorem 5.5.14 — statement](./55_convergence_concepts.md#node-32vkewg) · [Theorem 10.1.12 — summary of asymptotic normality and efficiency](#node-v1s5jks) · [Asymptotics of M-estimators — derivation via Taylor expansion](./102_robustness.md#node-qm1tb5s) · [Theorem 10.3.1 — statement and Taylor expansion proof](./103_hypothesis_testing.md#node-d1so0li) · [Section 10.3.2 — role of asymptotic normality of MLE](./103_hypothesis_testing.md#node-l86tt7u) · [Wald test — definition of the Wald test statistic](./103_hypothesis_testing.md#node-2zkyopq) · [Score test — variance and asymptotic normality of score statistic](./103_hypothesis_testing.md#node-xudioev) · [Approximate MLE intervals — asymptotic distribution of MLE and variance](./104_interval_estimation.md#node-tsuffya)

<br>

<a id="node-ucl78tu"></a>

###### Theorem 10.1.12 — proof via Taylor expansion of score
<sub>Định lý 10.1.12 — chứng minh bằng khai triển Taylor hàm điểm</sub>

<p align="center"><kbd><img src="assets/tb0uu0e48t9.png" width="80%"></kbd></p>

> [!NOTE]
> Ở đây ta sẽ chứng minh τ(θ^) = θ^ là efficient sequence of estimator cho θ:
>
>
>
> Đầu tiên, ta kí hiệu l(θ|𝐱) là hàm log likelihood, thì đạo hàm của nó là l'(θ|𝐱).
>
>
>
> Gọi true value của θ là θ0, với θ ≈ θ0 thì hàm l'(θ|x) có thể được xấp xỉ bởi hàm tuyến tính sau:
>
>
>
> l'(θ|𝐱) ≈ l'(θ0|𝐱) + l''(θ0|𝐱)(θ - θ0)
>
>
>
> Tiếp, thay θ^ (MLE của θ) vô hai vế. Nhưng phải đặt câu hỏi: Vì sao có thể thay vào?
>
>
>
> Phải hỏi vậy là vì, sở dĩ cái phương trình xấp xỉ trên, chỉ valid khi θ ≈ θ0, thì liệu θ^ có ≈ θ0 không? Sẽ quay lại câu hỏi này sau, tạm thời chấp nhận, ta có:
>
>
>
> l'(θ^|𝐱) ≈ l'(θ0|𝐱) + l''(θ0|𝐱)(θ^ - θ0) 
>
>
>
> Vế trái lúc này, có thể hiểu, chính là d/dθ \[log L(θ|𝐱)\]|θ=θ^, mà vì định nghĩa của MLE, là solution của bài toán maximize\_θ L(θ|𝐱) ( nên theo điều kiện cần bậc nhất, d/dθ \[L(θ|𝐱)\]|θ=θ^ phải bằng 0, cũng là d/dθ \[log L(θ|𝐱)\]|θ=θ^ → l'(θ|𝐱)|θ=θ^ = 0. Vậy vế trái = 0, ta có:
>
>
>
> 0 ≈ l'(θ0|𝐱) + l''(θ0|𝐱)(θ^ - θ0) 
>
>
>
> ⇔ l''(θ0|𝐱)(θ^ - θ0)  ≈ -l'(θ0|𝐱)
>
>
>
> ⇔ (θ^ - θ0)  ≈ -l'(θ0|𝐱)/l''(θ0|𝐱)
>
>
>
> ⇔ √n(θ^ - θ0)  ≈ √n\[-l'(θ0|𝐱)/l''(θ0|𝐱)\] (nhân hai vế cho √n)
>
>
>
> ⇔ √n(θ^ - θ0)  ≈ √n\[-(1/√n)l'(θ0|𝐱)\] / \[(1/√n)l''(θ0|𝐱)\] (nhân tử và mẫu cho 1/√n)
>
>
>
> ⇔ √n(θ^ - θ0)  ≈ \[-(1/√n)l'(θ0|𝐱)\] / \[(1/n)l''(θ0|𝐱)\] 
>
>
>
> (đưa cái √n ở tử thành 1/√n ở mẫu, nhập với 1/√n có sẵn thành ra 1/n luôn)
>
>
>
> → Đây là 10.1.5
>
>
>
> Tới đây đặt I(θ0) = E\[l'(θ0|X)\]² = 1/ν(θ) và nói rằng nó là information number của một observation. Là sao ta?
>
>
>
> → Đó là vì định nghĩa, trong bài trước (xem link), người ta gọi đại lượng E\_θ\[(∂/∂θ log f(X|θ))²\] là information number hay Fisher information
>
>
>
> Vậy thì quay lại đây, E\[l'(θ0|X)\]², là cái gì, với việc ta đã đặt l(θ|x) là log likelihood: log L(θ|x), và hàm likelihood, theo định nghĩa, thì cũng chính là f(x|θ) khi xem nó là hàm theo θ. và l'(θ0|X) thì chính là ∂/∂θ l(θ0|X) chứ gì nữa. Vậy E\[l'(θ0|X)\]² (nên ghi là E\[(l'(θ0|X))²\] cho rõ, là kì vọng của cái bình phương, quả thật chính là E\_θ\[(∂/∂θ log f(X|θ))²\], nên nó chính là information number.
>
>
>
> Và nói thêm tí về bản chất của E\_θ\[(∂/∂θ log f(X|θ))²\]. Bên trong kì vọng là (∂/∂θ log f(X|θ))², là bình phương của ∂/∂θ log f(X|θ), và cái này là đạo hàm của log f(X|θ) theo θ, và khi đạo hàm theo θ thì ta coi X cố định, và vì hàm số này phụ thuộc X và θ, nên khi chỉ đạo hàm theo θ thì ta đang lấy đạo hàm riêng (partial derivative), đó chính là lí do có cái ∂/∂. Đạo hàm riêng theo θ cũng là một hàm số theo θ. Như vậy, (∂/∂θ log f(X|θ))² nếu xem như X fix, thì nó cũng là một hàm số theo θ. Còn nếu xem như X không fix, thì nó vẫn là hàm theo các X và θ. Và X là random variable, vậy (∂/∂θ log f(X|θ))² là một random variable. Từ đó ta có quyền nói về kì vọng: E\[(∂/∂θ log f(X|θ))²\], và vì cái random variable (∂/∂θ log f(X|θ))² phụ thuộc X, mà X có phân phối phụ thuộc θ, thành ra khi tính kì vọng, thì kết quả sẽ ra là hàm phụ thuộc θ. Có nghĩa là, ở đây có tới hai lí do để người ta viết chữ θ ở dưới chữ E trong E\_θ\[(∂/∂θ log f(X|θ))²\]: Là vì cái cục trong kì vọng vốn đã là hàm theo θ, dù cho nó không phụ thuộc θ đi nữa và sau khi tính kì vọng, do phân phối của X phụ thuộc θ nên nó nhất định cũng phải dính đến θ. Và chữ θ ở dưới chữ E nhằm thể hiện, đây là hàm theo θ chỉ vậy thôi.
>
>
>
> Như vậy information number, không phải là fixed number, mà là một hàm theo θ: I(θ) Và ta thay θ0 vào. Giúp giải đáp thắc mắc là vì sao trong định nghĩa bữa trước nói information number là E\_θ\[(∂/∂θ log f(X|θ))²\] mà nay lại là E\[l'(θ0|X)\]²
>
>
>
> Rồi, thế thì, một điểm lưu ý, Information number chỉ là một khái niệm tổng quát, nó có thể là information number của sample size 1, kí hiệu I1(θ) = E\_θ\[(∂/∂θ log f(X1|θ))²\] hoặc information number của một sample size n, 𝐈n(θ) = E\_θ\[(∂/∂θ log f(𝐗|θ))²\].
>
>
>
> ---
>
>
>
> Tiếp, xét cái random variable sau: l'(θ0|X), tức ∂/∂θ l(θ0|X), như đã nói ở trên, đây là hàm theo X, θ, nhưng evaluate tại θ = θ0. Thế thì như vậy ứng với bộ sample các random variable X1,...Xn iid thì ta cũng có sample l'(θ0|X1),...l'(θ0|Xn) iid. Đặt chúng là Y1,...Yn.
>
>
>
> Và mean của chúng đều bằng nhau E\[Y1\] = E\[Y2\].. (do chúng có cùng phân phối) và E\[Y1\] = E\_θ\[∂/∂θ log f(X1|θ)\], như vừa nói ở trên, = I1(θ0).
>
>
>
> Và cái này bằng 0. Ta sẽ chứng minh nhanh:
>
>
>
> E\_θ\[∂/∂θ log f(X|θ0)\] = ∫(∂/∂θ log f(x|θ)) f(x|θ) dx
>
>
>
> = ∫((1/f(x|θ)) ∂/∂θ f(x|θ)) f(x|θ) dx (dùng chain rule)
>
>
>
> = ∫∂/∂θ f(x|θ)) dx
>
>
>
> đổi chỗ đạo hàm và tích phân
>
>
>
> = ∂/∂θ ∫ f(x|θ)) dx
>
>
>
> = ∂/∂θ \[1\]
>
>
>
> = 0
>
>
>
> ---
>
>
>
> Còn variance của chúng: Var(Y1), theo công thức thứ hai của variance
>
>
>
> = E\[Y1²\] - \[E(Y1)\]²
>
>
>
> = E\[Y1²\] - 0 (ở trên vừa chứng minh mean của Y1,...Yn = 0)
>
>
>
> = E\[Y1²\] = E\_θ\[(∂/∂θ log f(X1|θ0))²\] đây chính là I1(θ0)
>
>
>
> ---
>
>
>
>
>
> Vậy, sample Y1,...Yn có mean là 0, variance I1(θ0)
>
>
>
> Và sample mean của nó là:
>
>
>
> (1/n) Σi=1:n l'(θ|Xi) | θ=θ0
>
>
>
> = (1/n) Σi=1:n \[∂/∂θ log L(θ|Xi)\] | θ=θ0
>
>
>
> đưa đạo hàm ra ngoài (sum rule)
>
>
>
> = (1/n) ∂/∂θ Σi=1:n \[ log L(θ|Xi)\] | θ=θ0 \]
>
>
>
> dùng công thức hàm log: tổng log = log tích
>
>
>
> = (1/n) ∂/∂θ log Πi=1:n \[L(θ|Xi)\] | θ=θ0\]
>
>
>
> dùng định nghĩa hàm Likekihood: L(θ|Xi) = f(Xi|θ), và dùng tính iid của X1,...Xn, nên tích các marginal pdf là joint pdf
>
>
>
> = (1/n) ∂/∂θ log Πi=1:n \[f(Xi|θ)\] | θ=θ0\]
>
>
>
> = (1/n) ∂/∂θ log \[f(𝐗|θ)\] | θ=θ0\]
>
>
>
> dùng định nghĩa hàm likelihood lần nữa, chuyển lại f(𝐗|θ) = L(θ|𝐗)
>
>
>
> = (1/n) ∂/∂θ log \[L(θ|𝐗)\] | θ=θ0\]
>
>
>
> và cái này chính là (1/n) l'(θ|𝐗)
>
>
>
> Như vậy sample mean Ybar = (1/n) l'(θ|𝐗)
>
>
>
> ---
>
>
>
> Đến đây ta đã có thể dùng CLT và WLLN.
>
>
>
> CLT nói rằng, với X1,...Xn, có EX = μ, Var(X) = σ². Thì √n(X̄ - μ)/σ → (d) n(0, 1)
>
>
>
> Vậy √n(Ybar - E\[Y1\]) / √Var(Y1) → (d) n(0,1)
>
>
>
> ⇔ √n((1/n) l'(θ|𝐗) - 0) / √I1(θ0) → (d) n(0,1)
>
>
>
> ⇔ (1/√n) l'(θ|𝐗) / √I1(θ0) → (d) n(0,1)
>
>
>
> mà √I1(θ0) → (p) √I1(θ0)
>
>
>
> nên theo Slusky theorem:
>
>
>
> \[(1/√n) l'(θ|𝐗) / √I1(θ0)\] × √I1(θ0) → (d) √I1(θ0) n(0,1)
>
>
>
> và vế phải chính là một normal(0, 1(θ0))
>
>
>
> Do đó ta có: \[(1/√n) l'(θ|𝐗) / √I1(θ0)\] × √I1(θ0) → (d) n(0, I1(θ0)) đây chính là 10.1.6.
>
>
>
> ---
>
>
>
>  Tiếp, xét l''(θ|𝐗) = ∂/∂θ \[∂/∂θ l'(θ|𝐗)\]
>
>
>
> = ∂/∂θ \[∂/∂θ l'(θ|𝐗)\]
>
>
>
> = ∂/∂θ \[∂/∂θ log f(𝐗|θ)\]
>
>
>
> = ∂/∂θ \[∂/∂θ log Πi f(Xi|θ)\]
>
>
>
> = ∂/∂θ \[∂/∂θ Σi log f(Xi|θ)\]
>
>
>
> = ∂/∂θ \[Σi ∂/∂θ log f(Xi|θ)\]
>
>
>
> = Σi \[∂/∂θ ∂/∂θ log f(Xi|θ)\]
>
>
>
> = Σi \[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> Vậy: l''(θ|𝐗) = Σi \[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> ⇔ (1/n) l''(θ|𝐗) = (1/n) Σi \[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> Và (1/n) Σi \[∂²/∂θ² log f(Xi|θ)\] chính là một sample mean, nên theo LLN ta có:
>
>
>
> (1/n) Σi \[∂²/∂θ² log f(Xi|θ)\] → (p) E\[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> Cũng là (1/n) l''(θ|𝐗) → (p)E\[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> và ∂²/∂θ² log f(Xi|θ), với tư cách là random variable bởi là hàm của Xi có phân phối f(x|θ), nên E\[∂²/∂θ² log f(Xi|θ)\] sẽ là hàm của θ, nên ta sẽ ghi thêm chữ θ dưới chữ E để thể hiện điều này:
>
>
>
> (1/n) l''(θ|𝐗) → (p)E\_θ\[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> Và do đó (1/n) l''(θ|𝐗)|θ=θ0 → (p) E\_θ\[∂²/∂θ² log f(Xi|θ)\]|θ=θ0
>
>
>
> hay (1/n) l''(θ0|𝐗)→ (p) E\_θ0\[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> và theo lemma 7.3.11, xem link "Bổ đề Tính toán Hàm mũ", ta có: 
>
>
>
> E\_θ0\[∂²/∂θ² log f(Xi|θ)\] = -E\_θ0\[(∂/∂θ log f(Xi|θ))²\]
>
>
>
> Do đó: (1/n) l''(θ0|𝐗)→ (p) -E\_θ0\[(∂/∂θ log f(Xi|θ))²\], và đây chính là -I1(θ0)
>
>
>
> Vậy (1/n) l''(θ0|𝐗)→ (p) - I1(θ0)
>
>
>
> ---
>
>
>
> Kết hợp các kết quả ta có:
>
>
>
> \[(1/√n) l'(θ|𝐗) / √I1(θ0)\] × √I1(θ0) → (d) n(0, I1(θ0))
>
>
>
> (1/n) l''(θ0|𝐗)→ (p) - I1(θ0)
>
>
>
> nên theo Slusky theorem:
>
>
>
> \[(1/√n) l'(θ|𝐗) / √I1(θ0)\] × √I1(θ0) / (1/n) l''(θ0|𝐗) → (d) n(0, I1(θ0)) / \[-I1(θ0)\]
>
>
>
> ⇔ (√n) l'(θ|𝐗) /  l''(θ0|𝐗) → (d) n(0, I1(θ0)) / \[-I1(θ0)\], 
>
>
>
> và vế phải, theo localtion scale theorem, chính là n(0, I1(θ0)/\[I1(θ0)\]²) = n(0, 1/\[I1(θ0)\])
>
>
>
> Vậy (√n) l'(θ|𝐗) /  l''(θ0|𝐗) → (d) n(0, 1/\[I1(θ0)\])
>
>
>
> Quay lại kết qủa ở trên: √n(θ^ - θ0) ≈ \[-(1/√n)l'(θ0|𝐱)\] / \[(1/n)l''(θ0|𝐱)\] = - (√n) l'(θ|𝐗) /  l''(θ0|𝐗)
>
>
>
> Nên √n(θ^ - θ0) → (d) (-1) × n(0, 1/\[I1(θ0)\]), cũng là n(0, (-1)² × 1/\[I1(θ0)\]), cũng là n(0, 1/\[I1(θ0)\])
>
>
>
> Do đó ta đã chứng minh xong:
>
>
>
> √n(θ^ - θ0) → n(0, 1/\[I1(θ0)\]), giúp kết luận: phương sai tiệm cận của θ^ là CRLB.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, bạn đã tự mình hoàn thành trọn vẹn các bước chứng minh chi tiết mà sách để lại trong Bài tập 10.8 (tính kỳ vọng và phương sai của hàm score, dùng CLT, WLLN và bổ đề thông tin). Chỉ có một vài lỗi đánh máy/viết nhầm nhỏ không ảnh hưởng đến bản chất suy luận.
>
> **🟡 Minor issues**
>
> **1.** *"E[Y1] = E_θ[∂/∂θ log f(X1|θ)], như vừa nói ở trên, = I1(θ0). Và cái này bằng 0."*
>
> Lỗi viết nhầm: kỳ vọng của score bằng 0 chứ không bằng I1(θ0). Ngay phía dưới bạn đã tính đúng Var(Y1) mới chính là I1(θ0), nên đây rõ ràng là nhầm lẫn khi ghi chép.
>
> **2.** *"l''(θ|𝐗) = ∂/∂θ [∂/∂θ l'(θ|𝐗)]"*
>
> Lỗi gõ thừa một dấu đạo hàm bên trong ngoặc (dư ký hiệu l'), dù ở dòng tiếp theo bạn đã viết lại đúng là 2 lần đạo hàm của log f.
>
> **3.** *"vế phải chính là một normal(0, 1(θ0))"*
>
> Lỗi gõ thiếu ký tự I, đúng ra phải là N(0, I1(θ0)).
>
>
> **✓ Strengths**
> - Tự triển khai rất chi tiết và chính xác hai kết quả cốt lõi của Bài tập 10.8: kỳ vọng của hàm score bằng 0 và phương sai bằng Fisher information.
> - Hiểu rất rõ việc áp dụng CLT cho đạo hàm bậc nhất (score function) và WLLN kết hợp định lý đồng nhất thức thông tin (Information Identity) cho đạo hàm bậc hai.
> - Vận dụng thành thạo định lý Slutsky và các tính chất biến đổi tuyến tính của biến ngẫu nhiên chuẩn để thu được phân phối tiệm cận của MLE.
>
> **💡 Deeper notes**
> - Về câu hỏi tự đặt ra 'liệu θ^ có ≈ θ0 không': Điều này được đảm bảo bởi tính vững (consistency) của MLE, tức θ^ hội tụ theo xác suất về θ0 khi n → ∞, cho phép khai triển Taylor quanh θ0 và bỏ qua phần dư bậc cao.
> - Trong sách Casella & Berger, dòng (10.1.6) có một lỗi in ấn cố hữu khi viết (1/n) l''(θ0|X) → I(θ0) thay vì -I(θ0); bạn đã xử lý rất chuẩn xác dấu âm này nhờ bổ đề E[l''] = -E[(l')²] = -I(θ0).

**🔗 See also:** [CRLB calculation — meaning: fisher information and information inequality](./73_methods_of_evaluating_estimators.md#node-ihoar4m) · [Theorem 5.5.15 — statement and comparison](./55_convergence_concepts.md#node-yngnkwh) · [Theorem 5.5.2 — statement and Chebyshev proof](./55_convergence_concepts.md#node-j5m3pa1) · [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](./73_methods_of_evaluating_estimators.md#node-sttybm4)

<br>

<a id="node-v1s5jks"></a>

###### Theorem 10.1.12 — summary of asymptotic normality and efficiency
<sub>Định lý 10.1.12 — tổng kết về chuẩn tiệm cận và tính hiệu quả</sub>

<p align="center"><kbd><img src="assets/hplvktj6ciw.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này như trong note trước đã hiểu rồi

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **75/100** · ✓ Move on
>
> Ghi chú thể hiện bạn đã nắm được kiến thức từ các phần trước. Điểm mấu chốt ở đây là mối liên hệ giữa tính chuẩn tắc tiệm cận và tính vững được chứng minh thông qua định lý Slutsky.
>
> **✓ Strengths**
> - Người học chủ động liên hệ với kiến thức đã học ở phần trước.
>
> **💡 Deeper notes**
> - Hai mắt xích quan trọng trong chứng minh: áp dụng định lý Slutsky để chỉ ra hiệu số hội tụ theo phân phối về 0, và tính chất hội tụ theo phân phối về một hằng số tương đương với hội tụ theo xác suất.

**🔗 See also:** [Theorem 10.1.12 — statement and asymptotic normality](#node-n1mqtrr)

<br>

<a id="node-iwgmm5t"></a>

###### Variance of MLEs — overview of estimation via Fisher information
<sub>Phương sai của MLE — tổng quan ước lượng qua thông tin Fisher</sub>

<p align="center"><kbd><img src="assets/9pfq0mb66la.png" width="80%"></kbd></p>

> [!NOTE]
> Cùng giải nghĩa đoạn này:
>
>
>
> Đại ý là, từ các mảnh ghép: i) CRLB của Wn, ii) định nghĩa của một estimator hiệu quả tiệm cận và iii)
>
> MLE là estimator hiệu quả tiệm cận thì ta có thể dùng chúng để giải quyết vấn đề sau đây: Estimate,
>
> ước lượng xấp xỉ giá trị của variance của một MLE, θ^, hoặc nói chung hơn, là h(θ^).
>
>
>
> Lập luận như sau:
>
>
>
> Đầu tiên, cùng ôn lại CRLB, nói đơn giản, theorem này cho biết, nếu ta có một statistic Wn là estimator
>
> của θ thỏa vài điều kiện nhất định thì Var(Wn) ≥ \[d/dθ E\[Wn\]\]² / 𝐈n(θ) với 𝐈n(θ) là information number
>
> của n observation. Công thức của nó có thể nhìn trong sách, nhưng viết 𝐈n(θ) cho gọn, và không khó
>
> để thấy nhờ tính iid, 𝐈n(θ) = n I1(θ).
>
>
>
> Gút lại, kết quả này chỉ là: nếu ta có Wn là estimator của θ thì CRLB của Var(Wn) là \[d/dθ E\[Wn\]\]² / n
>
> I1(θ), và nếu xét Wn có E\[Wn\] = h(θ) thì cái CRLB là **\[h'(θ)\]² / n I1(θ)**.
>
>
>
> Kết quả này chỉ là để đây tí nữa xài.
>
>
>
> Tiếp theo ta xét định nghĩa của một Wn estimator **hiệu quả tiệm cận** của g(θ), thì theo định nghĩa:
>
>
>
> √n(Wn - θ) → (d) n(0, ν(θ)) với ν(θ) = \[g'(θ)\]² / I1(θ).
>
>
>
> Và ta lại đã chứng minh mle θ^ của θ, cũng coi như của g(θ) với g là identity function, là một estimator
>
> hiệu quả tiệm cận (cũng là nhất quán (consistent) luôn), nên theo định nghĩa trên ta có:
>
>
>
> √n(θ^ - θ) → (d) n(0, 1/I1(θ)), và với định nghĩa của phương sai tiệm cậnv thì đây cũng chính là nói
>
> Avar(θ^) = 1/I1(θ))
>
>
>
> Rồi, tiếp, ta xét delta method theorem, nó nói rằng:
>
>
>
> nếu √n(Yn - θ) → (d) n(0, σ²) thì √n(g(Yn) - g(θ)) → (d) n(0, \[g'(θ)\]² σ²))
>
>
>
> Và cái trên cũng tương đương với việc nói Avar(Yn) = σ² thì Avar(g(Yn)) = \[g'(θ)\]² σ² = \[g'(θ)\]²
>
> Avar(Yn)
>
>
>
> Và việc nói Avar(g(Yn)) = \[g'(θ)\]² Avar(Yn) thì cũng có nghĩa là
>
>
>
> khi n lớn thì Var(g(Yn)) ≈ \[g'(θ)\]² Avar(Yn) / n
>
>
>
> vì sao, vì √n(g(Yn) - g(θ)) → (d) n(0, \[g'(θ)\]² σ²)) = n(0, \[g'(θ)\]² Avar(Yn))) có bản chất ý nghĩa là: khi
>
> n vô cùng thì random variable √n(g(Yn) - g(θ)) sẽ có distribution là n(0, \[g'(θ)\]² Avar(Yn))).
>
>
>
> Nên dĩ nhiên khi n lớn thì ta có xấp xỉ:
>
>
>
> Var\[√n(g(Yn) - g(θ))\] ≈ \[g'(θ)\]² Avar(Yn)
>
>
>
> (ủa ko phải sao, vì nói distribution khi n vô cùng của X là n(μ, ε²), tức cũng là nói khi n lớn X có
>
> distribution là normal, mean là μ, variance là ε², vậy thì khi n lớn ta sẽ có Var(X) ≈ ε² chứ, hoàn toàn
>
> logic)
>
>
>
> ⇔ n Var(g(Yn)) - n Var(g(θ)) ≈ \[g'(θ)\]² Avar(Yn)
>
>
>
> ⇔ n Var(g(Yn)) - 0 ≈ \[g'(θ)\]² Avar(Yn)
>
>
>
> ⇔ Var(g(Yn)) ≈ \[g'(θ)\]² Avar(Yn) / n
>
>
>
> Như vậy, nếu ta áp dụng delta method cho Yn = θ^ và g = h thì sao:
>
>
>
> Var(h(θ^)) ≈ \[h'(θ)\]² Avar(θ^) / n.
>
>
>
> Và với việc ta đã chỉ ra với θ^ là mle của θ, nên là estimator hiệu quả tiệm cận, nên Avar(θ^) = 1/I1(θ)
>
>
>
> ⇨ Var(h(θ^)) ≈ \[h'(θ)\]² (1/I1(θ)) / n
>
>
>
> ⇔ Var(h(θ^)) ≈ **\[h'(θ)\]² /nI1(θ))**, đây chính là 10.1.7
>
>
>
> Và vế phải như trên đã nói, chính là CRLB của một estimator Wn nào đó có E\[Wn\] = h(θ)
>
>
>
> **Từ đó ta có thể tính CRLB của một estimator Wn nào đó có E\[Wn\] = h(θ), và dùng nó để estimate cho**
>
> **Var(h(θ^))**
>
>
>
> Tóm lại, nếu nói cực ngắn gọn thì chỉ là 3 bước lập luận:
>
>
>
> i) Delta method cho Avar(h(θ^)) = \[h'(θ)\]² Avar(θ^).
>
>
>
> Và cái này cũng là cho ta: khi n lớn, Var(h(θ^)) ≈ \[h'(θ)\]² Avar(θ^) / n
>
>
>
> ii) θ^ là mle của θ, nên hiệu quả tiệm cận, theo định nghĩa của hiệu quả tiệm cận cho ta: Avar(θ^) =
>
> 1/I1(θ))
>
>
>
> i) và ii) ⇨ khi n lớn, Var(h(θ^)) ≈ \[h'(θ)\]² \[1/I1(θ))\] / n = \[h'(θ)\]²/ nI1(θ))
>
>
>
> ⇔ Var(h(θ^)) ≈ \[h'(θ)\]²/ nI1(θ)) (1)
>
>
>
> Cuối cùng:
>
>
>
> iii) CRLB theorem nói rằng với Wn thỏa vì điều kiện Var(Wn) ≥ \[d/dθ E\_θ\[Wn\]\]² / nI1(θ).
>
>
>
> nên nếu chọn Wn có E\_θ\[Wn\] = h(θ) thì:
>
>
>
> CRLB của Var(Wn) = \[h'(θ)\]² / nI1(θ) (2)
>
>
>
> Từ (1) và (2), ta suy ra Var(h(θ^)) ≈ CRLB của Var(Wn) với Wn có E\_θ\[Wn\] = h(θ).
>
>
>
> Phần tiếp theo chỉ là dùng công thức để thế vào 𝐈n(θ), nhưng ý tưởng chính thì mình đã thông.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải trực quan logic liên kết giữa Delta Method, tính hiệu quả tiệm cận của MLE và CRLB để suy ra công thức xấp xỉ phương sai. Một số bước biến đổi đại số và định nghĩa tiệm cận còn mang tính trực giác và có lỗi ký hiệu nhỏ nhưng không làm sai lệch bản chất.
>
> **🟡 Minor issues**
>
> **1.** *"√n(Wn - θ) → (d) n(0, ν(θ)) với ν(θ) = [g'(θ)]^2 / I1(θ)"*
>
> Lỗi ký hiệu tâm chuẩn hóa: Nếu $W_n$ là ước lượng cho $g(\theta)$ thì biểu thức chính xác phải là $\sqrt{n}(W_n - g(\theta))$, không phải $W_n - \theta$.
>
> **2.** *"n Var(g(Yn)) - n Var(g(θ)) ≈ [g'(θ)]^2 Avar(Yn)"*
>
> Biến đổi toán học chưa chuẩn: Khi $c = g(\theta)$ là một hằng số, $\text{Var}(X - c) = \text{Var}(X)$ trực tiếp theo tính chất của phương sai, chứ không phải phân tách thành $\text{Var}(X) - \text{Var}(c)$ (dù $\text{Var}(c) = 0$ đưa về cùng kết quả số học).
>
> **3.** *"vậy thì khi n lớn ta sẽ có Var(X) ≈ ε^2 chứ, hoàn toàn logic"*
>
> Hội tụ theo phân phối không mặc nhiên kéo theo hội tụ về moment (phương sai của phân phối tiệm cận không nhất thiết luôn bằng giới hạn phương sai thực tế của mẫu nếu thiếu điều kiện khả tích đều - uniform integrability). Tuy nhiên, dùng phương sai tiệm cận để xấp xỉ phương sai mẫu lớn là quy ước heuristics tiêu chuẩn.
>
>
> **✓ Strengths**
> - Xâu chuỗi rất tốt 3 mắt xích then chốt: Delta method, tính hiệu quả tiệm cận của MLE, và công thức cận dưới Cramér–Rao.
> - Hiểu chính xác bản chất vì sao công thức phương sai xấp xỉ của MLE hàm $h(\hat{\theta})$ lại có dạng trùng khớp hoàn toàn với CRLB.
>
> **💡 Deeper notes**
> - Điều kiện chính quy về miền giá trị (support): Đoạn trích nhấn mạnh miền xác định của hàm mật độ không được phụ thuộc vào tham số $\theta$ (như phân phối Uniform(0, $\theta$)), nếu không MLE sẽ không đạt được các tính chất tiệm cận này.
> - Thông tin quan sát (Observed Information) vs Thông tin kỳ vọng (Expected Information): Sách lưu ý thêm kết quả của Efron & Hinkley (1978) cho thấy việc thay thế mẫu số bằng đạo hàm bậc 2 thực tế tại $\hat{\theta}$ (observed information $\hat{I}_n(\hat{\theta})$) mang lại xấp xỉ tốt hơn và dễ tính hơn việc lấy kỳ vọng giải tích.

**🔗 See also:** [Theorem 5.5.24 — statement and proof](./55_convergence_concepts.md#node-lo99k23) · [Theorem 10.1.6 — statement and properties of consistent MLEs](#node-d19dn75) · [Definition 10.1.11 — attaining the Cramér-Rao lower bound](#node-bgijdqy) · [Theorem 7.3.9 — statement: cramér-Rao lower bound inequality](./73_methods_of_evaluating_estimators.md#node-1qs416c) · [Wald test — definition of the Wald test statistic](./103_hypothesis_testing.md#node-2zkyopq) · [Approximate MLE intervals — asymptotic distribution of MLE and variance](./104_interval_estimation.md#node-tsuffya)

<br>

<a id="node-2mwxabg"></a>

###### Variance of MLEs — delta method variance approximation
<sub>Phương sai của MLE — xấp xỉ phương sai qua Delta method</sub>

<p align="center"><kbd><img src="assets/01kuzyikwazi.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ôn lại nhanh cái lập luận bữa trước để cho phép ta dùng CRLB để estimate cho variance:
>
>
>
> rất đơn giản thôi, dựa trên các điểm sau đây:
>
>
>
> i) Với một Wn, là estimator của g(θ) thì CRLB của variance của nó: Var(Wn) ≥ \[d/dθ E\_θ\[Wn\]\]² / nI1(θ) (với I1(θ) là information number của 1 observation)
>
>
>
> nên nếu ta chọn Wn có E\[Wn\] = h(θ), thì CRLB của nó là \[h'(θ)\]² / nI1(θ)
>
>
>
> ii) Theo theorem của Delta method nói rằng nếu Avar(Yn) = σ² thì Avar(g(Yn)) = \[g'(θ)\]² σ² = \[g'(θ)\]² Avar(Yn). Và biểu thị toán học của của Avar(g(Yn)) = \[g'(θ)\]² Avar(Yn) đó là √n(g(Yn) - g(θ)) → (d) n(0, \[g'(θ)\]² Avar(Yn)), và cái này có nghĩa là nếu n lớn ta có Var\[√n(g(Yn) - g(θ))\] ≈ \[g'(θ)\]² Avar(Yn)) ⇔ Var\[g(Yn)\] ≈ \[g'(θ)\]² Avar(Yn)) / n.
>
>
>
> iii) Và giả sử ta có θ^ là mle của θ, thì nó sẽ có tính hiệu quả tiệm cận, theo định nghĩa, có nghĩa là:
>
>
>
> Avar(θ^) = 1/I1(θ). Nên nếu áp dụng điều ii) với Yn = θ^ và hàm h, thì ta sẽ có Var\[h(θ^)\] ≈ \[h'(θ)\]² / nI1(θ), và cái này theo (i) thì chính là CRLB của Wn có E\[Wn\] = h(θ)
>
>
>
> Vậy có nghĩa là, nếu ta muốn estimate variance của h(θ^), ta có thể dùng CRLB của một estimator Wn nào đó có E\[Wn\] = h(θ): Var\[h(θ^)\] ≈ CRLB của Var(Wn) = \[h'(θ)\]² / nI1(θ).
>
>
>
> Và tới đây, cách làm sẽ như sau:
>
>
>
> i) Dùng công thức xấp xỉ trên, sẽ cho phép ta dùng CLRB của Var(Wn) (với E\[Wn\] = h(θ)) = \[h'(θ)\]² / nI1(θ) để làm xấp xỉ cho Var(h(θ^).
>
>
>
> Nhưng bản thân cái xấp xỉ này ta cũng không biết vì nó dính θ, thành ra ta sẽ có bước 2:
>
>
>
> ii) Dùng estimator của θ, tức θ^ trong công thức xấp xỉ, như vậy:
>
>
>
> Estimator Var(h(θ^)) ≈ \[h'(θ^)\]² / nI1(θ^)
>
>
>
> Tóm lạ.
>
>
>
> Var(h(θ^)) ≈ \[h'(θ)\]² / 𝐈n(θ), đây là công thức có được nhờ Delta method, và định nghĩa của efficient estimator.
>
>
>
> Với 𝐈n(θ), thì dùng bổ đề 7.3.11 ta có công thức tính.
>
>
>
> Sau đó, ta dùng θ^ thay cho θ, và chuyển thành dấu xấp xỉ lần nữa.
>
>
>
> Var(h(θ^)) ≈ \[h'(θ^)\]² / 𝐈n(θ^), hay Var(h(θ^)) ≈ \[h'(θ)\]² / 𝐈n(θ) | θ = θ^
>
>
>
> nên kí hiệu là Var\_ θ^\[h(θ^)\] ý là hàm Var(h(θ^)) ≈ \[h'(θ)\]² / 𝐈n(θ) evaluate tại θ^
>
>
>
> hoặc Var^(h(θ^)).
>
>
>
> Đây cũng là ý gs nói khúc cuối.
>
>
>
> ---
>
>
>
> Quay lại nói về cái vụ dùng Lemma 7.3.11:
>
>
>
> Như đã biết, trong phần CRLB, thhì E\_θ{\[∂/∂θ log f(𝐗|θ)\]²}, được kí hiệu là 𝐈n(θ), information number của n observation (xem link).
>
>
>
> thì theo Lemma 7.3.11 nói rằng nếu f(x|θ) thỏa d/dθ E\_θ\[∂/∂θ log f(𝐗|θ)\]
>
>
>
> = ∫ ∂/∂θ\[(∂/∂θ log f(x|θ)d(x|θ)\] dx thì E\_θ{\[∂/∂θ log f(𝐗|θ)\]²} = - E\_θ\[∂²/∂θ² log f(𝐗|θ)\]
>
>
>
>  Nên 𝐈n(θ) ở đây = E\_θ{\[∂/∂θ log f(𝐗|θ)\]²}
>
>
>
> = - E\_θ\[∂²/∂θ² log f(𝐗|θ)\]
>
>
>
> = - E\_θ\[∂²/∂θ² log L(θ|𝐗)\] (do L(θ|𝐗) = f(𝐗|θ))
>
>
>
> Tới đây, một lần nữa người ta **bỏ kì vọng** chuyển sang dùng -∂²/∂θ² log L(θ^|𝐗) và gọi nó là **observed information number**, là cái mà ông nói thật ra ngon hơn (superior) so với expected information number (In(θ))
>
>
>
> = - E\_θ\[∂²/∂θ² log L(θ|𝐗)\] (do L(θ|𝐗) = f(𝐗|θ))
>
>
>
> ≈ -∂²/∂θ² log L(θ^|𝐗)
>
>
>
> Nói tóm lại lần nữa.
>
>
>
> Nhờ Delta method, định nghĩa của hiệu quả tiệm cận nên ta có công thức xấp xỉ:
>
>
>
> Var(h(θ^)) ≈ CRLB của Wn, với E\[Wn\] = h(θ), = h'(θ) / 𝐈n(θ), 𝐈n(θ) là expected information number.
>
>
>
> Tiếp, ta sẽ estimate cái xấp xỉ này, bằng cách evaluate công thức trên tại θ^ (vì ko biết θ). Đồng thời thay cái expected information number bằng observed information number luôn.
>
>
>
> Var(h(θ^)) ≈ \[h'(θ) / -∂²/∂θ² log L(θ|𝐗)\] | θ=θ^. Và đây là cách ta estimate variance của một hàm của một mle.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài giải thích rất chi tiết và sâu sắc các lập luận để ước lượng phương sai của h(θ̂) bằng CRLB, liên kết chặt chẽ các khái niệm về định lý Delta Method, hiệu quả tiệm cận của MLE và CRLB, hoàn toàn khớp với nội dung trong ảnh. Em đã nắm vững cách áp dụng các công thức và ý nghĩa của chúng.

**🔗 See also:** [CRLB calculation — meaning: fisher information and information inequality](./73_methods_of_evaluating_estimators.md#node-ihoar4m) · [CRLB calculation — lemma 7.3.11: second derivative form of Fisher information](./73_methods_of_evaluating_estimators.md#node-sttybm4) · [Theorem 10.3.1 — statement and Taylor expansion proof](./103_hypothesis_testing.md#node-d1so0li) · [Wald test — definition of the Wald test statistic](./103_hypothesis_testing.md#node-2zkyopq)

<br>

<a id="node-cpdjv2x"></a>

###### Variance of MLEs — consistency of observed Fisher information
<sub>Phương sai của MLE — tính nhất quán của thông tin Fisher quan sát</sub>

<p align="center"><kbd><img src="assets/p70gp9yp7qr.png" width="80%"></kbd></p>

> [!NOTE]
> Còn một ý, nói -(1/n) ∂²/∂θ² log L(θ|𝐗)|θ=θ^ là consistent estimator của I(θ), Là sao ta?
>
>
>
> Vì ∂²/∂θ² log L(θ|𝐗) = ∂²/∂θ² log f(𝐗|θ)
>
>
>
> = ∂²/∂θ² log Πi f(Xi|θ)
>
>
>
> = ∂²/∂θ² Σi \[log f(Xi|θ)\]
>
>
>
> = Σi \[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> Dĩ nhiên ∂²/∂θ² log f(Xi|θ) là một random variable. Và với iid random sample X1,...Xn thì ta cũng có một random sample Y1, ...Yn với Yi = ∂²/∂θ² log f(Xi|θ)
>
>
>
> Do đó Ybar = (Σi Yi)/n = (1/n) Σi \[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> và theo LLN, Ybar → (p) E\_θ\[Yi\] = E\_θ\[∂²/∂θ² log f(Xi|θ)\]
>
>
>
> và cái này thì chính là -Ii(θ), tức information number của observation i'th.
>
>
>
> Do đó, -Ybar = (1/n) Σi \[∂²/∂θ² log f(Xi|θ)\] → (p) Ii(θ)
>
>
>
> Kết quả này thì có nghĩa là gì?
>
>
>
> Có nghĩa là cái xấp xỉ lúc nãy:
>
>
>
>  Var(h(θ^)) ≈ \[h'(θ^)² / -∂²/∂θ² log L(θθ^|𝐗)\] có đặc địểm:
>
>
>
> mẫu số -∂²/∂θ² log L(θθ^|𝐗)  = -n Ybar là consistent estimator của n Ii(θ), tức là 𝐈n(θ)
>
>
>
> Vậy Var(h(θ^)) = nominator / denominator. Mà denominator là consistent estimator của 𝐈n(θ).
>
>
>
> Còn nominator \[h'(θ^)\]² cũng sẽ hội tụ về \[h'(θ)\]² vì n → inf, θ^ → θ (do mle là consistant estimator của θ)
>
>
>
> Vậy suy ra Var(h(θ^)) cũng → (p) \[h'(θ)\]² / 𝐈n(θ), tức là công thức xấp xỉ ban đầu mà ta lập luận từ Delta method và định nghĩa hiệu quả tiệm cận.
>
>
>
> Tóm lại, ý nói, cái việc ta dùng θ^ thay cho θ, và dùng observed information number thay cho expected information number 𝐈n(θ). thì ta vẫn đang có một consistent estimator: Var^(h(θ^)), hay Var\_θ^(h(θ^)) là consistent estimator của Var\_θ(h(θ^))

**🔗 See also:** [Theorem 10.1.6 — statement and properties of consistent MLEs](#node-d19dn75) · [Wald test — definition of the Wald test statistic](./103_hypothesis_testing.md#node-2zkyopq)

<br>

<a id="node-ytulpwg"></a>

###### Variance of MLEs — review of CRLB and Delta method formulation
<sub>Phương sai của MLE — ôn lại công thức CRLB và Delta method</sub>

<p align="center"><kbd><img src="assets/vbhae5v8tcq.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì, hôm qua đã học về đại khái là cách để estimate variance của một mle θ^ - maximum likelihood estimator của θ, chính xác hơn là variance của h(θ^).
>
>
>
> Recall nhanh lần nữa cho nhớ:
>
>
>
> Đại khái là theo định nghĩa của (cái gọi là một estimator hiệu quả tiệm cận) đó là: nếu Yn là estimator hiệu quả tiệm cận của θ, thì Avar(Yn) = 1/I1(θ) với I1(θ) là infomation number of 1 observation. Và biểu thị toán học là √n(Yn - θ) → (d) (1, 1/I1(θ))
>
>
>
> Rồi, theo Delta method, nếu Avar(Yn) = σ² thì Avar(g(Yn)) = \[g'(θ)\]² σ² = \[g'(θ)\]² Avar(Yn). Như vậy, giả sử ta có Yn là estimator hiệu quả tiệm cận ở trên thì Avar(g(Yn)) = \[g'(θ)\] (1/I1(θ)). Và cái này thì có nghĩa là √n(g(Yn) - g(θ)) → (d) n(0, \[g'(θ)\] (1/I1(θ))), nên nếu n lớn, ta có Var\[√n(g(Yn) - g(θ)\] ≈ \[g'(θ)\] (1/I1(θ)) ⇔ Var(g(Yn)) ≈ \[g'(θ)\] / nI1(θ)
>
>
>
> Và vế phải, \[g'(θ)\] / nI1(θ), theo CRLB theorem, nói rằng, nếu ta có Wn là estimator của g(θ), thì Var(Wn) ≥ \[d/dθ E\_θ(Wn)\]² / 𝐈n(θ). Nên nếu Wn có Eθ\[Wn\] = g(θ), thì Var(Wn) ≥ \[g'(θ)\]² / 𝐈n(θ) = \[g'(θ)\]² / nI1(θ)
>
>
>
> Như vậy có thể thấy, với việc Var(g(Yn)) ≈ \[g'(θ)\] / nI1(θ) và Var(Wn) ≥ \[g'(θ)\]² / 𝐈n(θ) = \[g'(θ)\]² / nI1(θ) thì như vậy ta có thể dùng CRLB của Wn có kì vọng = g(θ) để xấp xỉ cho Var(g(Yn))
>
>
>
> Áp dụng với θ^ là mle của θ, theo bữa trước đã chứng minh, thì mle là một estimator hiệu quả tiệm cận cũng như consistent. Nên theo trên, ta có: Var\[h(θ^)\] có thể tính xấp xỉ bởi CRLB của Var(Wn) có E\[Wn\] = h(θ) = \[h'(θ)\]² / nI1(θ),
>
>
>
> Và ta gọi cái này là Var\_θ(h(θ^))
>
>
>
> Tuy nhiên, công thức xấp xỉ này cũng vô dụng vì ta không biết θ. Nên tới đây, ta mới đi thêm một bước nữa: Dùng chính θ^ để estimate cho θ trong công thức \[h'(θ)\]² / nI1(θ)
>
>
>
> Và sau đó, khi xét 𝐈n(θ) có công thức là E\_θ{\[∂/∂θ log f(𝐗|θ)\]²}, thì dùng một Lemma, ta thấy nó bằng - E\_θ\[∂²/∂θ² log f(𝐗|θ)\] = - E\_θ\[∂²/∂θ² log L(θ|𝐗)\].
>
>
>
> Thế thì, E\_θ{\[∂/∂θ log f(𝐗|θ)\]²} là expected information number, còn -∂²/∂θ² log L(θ|𝐗) là observed information number và ta sẽ dùng observed information number.
>
>
>
> Như vậy Var\_θ(h(θ^)) với việc dùng observed information number cũng như là dùng θ^ thay cho θ, ta sẽ có:
>
>
>
> Var\_θ(h(θ^)) ≈ Var\_θ^(h(θ^)), hay Var^\_θ(h(θ^)) = \[h'(θ)\]²|θ=θ^ / \[-∂²/∂θ² log L(θ|𝐗)\]|θ=θ^, chính là cách mà ta sẽ estimate công thức xấp xỉ cho Var(h(θ^))
>
>
>
> ---
>
>
>
> Trên cơ sở vừa ôn lại lí thuyết này xong, ta sẽ áp dụng vào ví dụ 10.1.14:
>
>
>
>  Ở đây ta có p^ = (Σi Xi)/n là MLE của p với bối cảnh bài toán là ta có random sample X1, X2,...Xn iid \~ Bern(p).
>
>
>
> Và tính Var(p^) một cách trực tiếp thì ta tính ra được = p(1-p)/n 
>
>
>
> (Cái này chỉ đơn giản là với sample mean, ta đã chứng minh Var(X̄) = Var(X) / n, nên ở đây Var(X̄), tức Var(p^) = Var(Xi) / n. Variance của Bern(p) có thể chứng minh nhanh: = EX² - (EX)² = 1² × p + 0² × (1-p) - p² = p(1-p). Nên Var(p^) = p(1-p)/n)
>
>
>
> và dùng p^ thay cho p trong công thức Var_p(p^), ta sẽ có Var^(p^) (hay Var_p^(p^) công thức xấp xỉ của Var_p(p^)):
>
>
>
>  Var^(p^) = p^(1-p^)/n

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú rất tốt, kết nối mạch lạc giữa lý thuyết tổng quát (CRLB, Delta method, MLE asymptotic efficiency, Fisher information) với ví dụ cụ thể 10.1.14. Chỉ có một vài lỗi gõ phím nhỏ trong phần viết công thức hội tụ và bình phương đạo hàm.
>
> **🟡 Minor issues**
>
> **1.** *"√n(Yn - θ) → (d) (1, 1/I1(θ))"*
>
> Lỗi ký hiệu tiệm cận: Phải hội tụ về phân phối chuẩn có kỳ vọng bằng 0, tức N(0, 1/I₁(θ)), chứ không phải phân phối có kỳ vọng là 1 hoặc thiếu ký hiệu N.
>
> **2.** *"Avar(g(Yn)) = [g'(θ)] (1/I1(θ))"*
>
> Gõ thiếu số mũ bình phương của đạo hàm [g'(θ)]² ở một số dòng biểu diễn tiệm cận (dù ở các phần sau bạn đã viết lại đúng thành [g'(θ)]²).
>
>
> **✓ Strengths**
> - Hiểu rõ và giải thích cặn kẽ từ lý thuyết tổng quát (CRLB, thông tin Fisher quan sát và kỳ vọng) đến ước lượng cắm (plug-in estimation).
> - Tự tính toán và chứng minh trực tiếp phương sai của mẫu Bernoulli và trung bình mẫu rất chính xác.
>
> **💡 Deeper notes**
> - Ước lượng Var̂(p̂) = p̂(1 - p̂)/n là một ước lượng chệch (biased) đối với Var(p̂) vì E[p̂(1 - p̂)] = (n - 1)p(1 - p)/n, tuy nhiên nó vững (consistent) và tiệm cận không chệch khi n tiến ra vô cùng.
> - Phương pháp Delta thông thường yêu cầu đạo hàm g'(θ) ≠ 0; nếu đạo hàm triệt tiêu tại θ thì phải sử dụng khai triển bậc hai (second-order Delta method).

<br>

<a id="node-ct81g3i"></a>

###### Variance of MLEs — application to binomial sample proportion
<sub>Phương sai của MLE — áp dụng cho tỷ lệ mẫu nhị thức</sub>

<p align="center"><kbd><img src="assets/i4lgaqfthyn.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, bây giờ ta áp dụng công thức Var^(h(θ^)) ≈ \[h'(θ)\]²|θ=θ^ / \[-∂²/∂θ² log L(θ|𝐱)\]|θ=θ^
>
>
>
> Với h(θ) = θ thì:
>
>
>
> Tử số: \[h'(θ)\]²|θ=θ^ = 1
>
>
>
> Mẫu số: \[-∂²/∂θ² log L(θ|𝐱)\]|θ=θ^
>
>
>
> Để tính mẫu số ta xét cái này trước:
>
>
>
> log L(θ|𝐱) = log f(𝐱|θ) = log Πi f(xi|θ) = Σi \[log(p^xi (1-p)^(1-xi))\]
>
>
>
> = Σi {log(p^xi) + log\[(1-p)^(1-xi)\]}
>
>
>
> = Σi {xi log(p) + (1-xi) log(1-p)}
>
>
>
> = Σi {xi log(p) + (1-xi) log(1-p)}
>
>
>
> = Σi {xi log(p)} + Σi{(1-xi) log(1-p)}
>
>
>
> = log(p) Σi xi + log(1-p) Σi (1-xi)
>
>
>
> = log(p) np^ + log(1-p) (n-Σixi)
>
>
>
> = log(p) np^ + log(1-p) (n-np^)
>
>
>
> = log(p) np^ + log(1-p) n(1-p^)
>
>
>
> ⇨ ∂/∂p \[log(p) np^ + log(1-p) n(1-p^)\]
>
>
>
> = ∂/∂p \[log(p) np^\] + ∂/∂p\[log(1-p) n(1-p^)\]
>
>
>
> = np^ ∂/∂p \[log(p)\] + n(1-p^) ∂/∂p\[log(1-p)\]
>
>
>
> = np^ (1/p) + n(1-p^) \[-/(1-p)\]
>
>
>
> Và ∂²/∂p² \[log(p) np^ + log(1-p) n(1-p^)\]
>
>
>
> = ∂/∂p \[np^ (1/p) + n(1-p^) \[-1/(1-p)\]\]
>
>
>
> = ∂/∂p \[np^ (1/p)\] + ∂/∂p \[n(1-p^) \[-1/(1-p)\]\]
>
>
>
> = np^ × (-1/p²) + ∂/∂p \[n(1-p^) \[1/(1-p)²\]\]
>
>
>
> = -np^/p² + n(1-p^)/(1-p)²
>
>
>
> Vậy -∂²/∂θ² log L(θ|𝐱) = -\[-np^/p² + n(1-p^)/(1-p)²\]
>
>
>
> = np^/p² + n(1-p^)/(1-p)²
>
>
>
> (chú ý, np^/p² là n p_hat chia p bình phương, coi chừng nhìn nhầm và rút gọn thành n/p^ là sai)
>
>
>
> Evaluate tại p = p^:
>
>
>
> \[-∂²/∂p² log L(p|𝐱)\]|p=p^
>
>
>
> = np^/(p^)² + n(1-p^)/(1-p^)²
>
>
>
> = n/p^ + n/(1-p^)
>
>
>
> = \[n(1-p^)/p^(1-p^) + np^/p^(1-p^)
>
>
>
> = n/p^(1-p^)
>
>
>
> Và như vậy Var^(h(p^)) ≈ \[h'(p)\]²|p=p^ / \[-∂²/∂p² log L(p|𝐱)\]|p=p^
>
>
>
> ⇔ Var^(p^) ≈ 1 / \[n/p^(1-p^)\]
>
>
>
> ⇔ Var^(p^) ≈ p^(1-p^)/n
>
>
>
> Và công thức này thì giống công thức Var^(p^) = p^(1-p^)/n mà ta đã tính hồi nãy (thế p^ thay cho p, trong công thức Var(p) = p(1-p)/n
>
>
>
> Ý quan trọng muốn nhấn mạnh đó là: Trong bài toán này, ta biết mle thật sự sẽ có công thức là Var(p^) (hay Var_p(p^), để thể hiện nó là hàm theo p) = p(1-p)/n. Để rồi từ đó, bằng cách dùng p^ thay p, ta có ước lượng của variance Var^(p^) = p^(1-p^)/n.
>
>
>
> Sau đó, bằng cách tiếp cận dựa trên lí thuyết nói rằng Var^(h(θ^)) ≈ \[h'(θ)\]²|θ=θ^ / \[-∂²/∂θ² log L(θ|𝐱)\]|θ=θ^, ta cũng tính ra được cùng kết quả Var^(p^) ≈ p^(1-p^)/n.
>
>
>
> Như vậy có nghĩa là: **Giả sử ta không có công thức** **Var(θ^) theo θ, kí hiệu Var\_θ(θ^), để từ đó thế θ^ vào để có Var^(θ^), là xấp xỉ của Var\_θ(θ^). Thì ta có thể dùng cách tiếp cận thứ hai nói trên**: Chỉ việc tính:
>
>
>
> i) \[h'(θ)\]²|θ=θ^, mà ở đây khi đang tính Var(θ^) thì tức là h(.) = identity function, \[h'(θ)\]²|θ=θ^ = 1.
>
>
>
> ii) Tính -∂²/∂θ² log L(θ|𝐱)\]|θ=θ^, tức là derive công thức đạo hàm bậc hai của log likelihood L(θ|𝐱), sẽ ra một hàm theo θ, lấy dấu âm, và thế θ^ vào.
>
>
>
> iii) Khi đó 1/\[kết quả mẫu số\], chính là cũng sẽ cho ra Var^(θ^), mà trong ví dụ cụ thể này, đó là Var^(p^) ≈ p^(1-p^)/n

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Bạn nắm rất vững bản chất thống kê của việc dùng đạo hàm bậc hai log-likelihood (Observed Fisher Information) để xấp xỉ phương sai cho MLE khi không có dạng đóng. Tuy nhiên, trong quá trình tính đạo hàm bậc hai có hai lỗi dấu triệt tiêu nhau tình cờ cho ra kết quả đúng.
>
> **🟡 Minor issues**
>
> **1.** *"= np^ (1/p) + n(1-p^) [-/(1-p)]"*
>
> Lỗi gõ thiếu số 1 ở tử số: viết nhầm thành [-/(1-p)] thay vì [-1/(1-p)].
>
> **2.** *"= -np^/p^2 + n(1-p^)/(1-p)^2"*
>
> Đạo hàm của [-1/(1-p)] theo p theo quy tắc đạo hàm hàm hợp là -(1-p)^(-2) * (-1) * (-1) = -1/(1-p)^2, do đó số hạng thứ hai phải mang dấu âm chứ không phải dấu dương.
>
> **3.** *"Vậy -∂^2/∂θ^2 log L(θ|x) = -[-np^/p^2 + n(1-p^)/(1-p)^2] = np^/p^2 + n(1-p^)/(1-p)^2"*
>
> Có lỗi phá ngoặc dấu âm: -[-A + B] phải bằng A - B chứ không phải A + B. Nhờ lỗi dấu này triệt tiêu với lỗi tính đạo hàm ở trên nên kết quả cuối cùng tình cờ trùng khớp với tài liệu tham khảo.
>
>
> **✓ Strengths**
> - Hiểu sâu sắc ý nghĩa bản chất: khi không có công thức giải tích trực tiếp cho Var_θ(θ^), ta dùng đạo hàm bậc hai của log-likelihood (thông tin Fisher quan sát) để xấp xỉ.
> - Phân biệt rất rõ ràng giữa biến p (tham số đang lấy vi phân) và p^ (hằng số thống kê được tính từ mẫu quan sát).
> - Khai triển chi tiết, mạch lạc từ hàm hợp lý ban đầu của mẫu Bernoulli về dạng tổng rút gọn chứa n*p^.
>
> **💡 Deeper notes**
> - Đại lượng -∂^2/∂p^2 log L(p|x) evaluated tại p^ được gọi là Thông tin Fisher quan sát (Observed Fisher Information, ký hiệu I_obs(p^)), và nghịch đảo của nó xấp xỉ phương sai tiệm cận của MLE.
> - Công thức tổng quát Var^(h(θ^)) chính là sự kết hợp giữa phân phối tiệm cận chuẩn của MLE và phương pháp Delta (Delta method) bậc nhất.

**🔗 See also:** [Theorem 10.1.6 — statement and properties of consistent MLEs](#node-d19dn75) · [CRLB calculation — meaning: fisher information and information inequality](./73_methods_of_evaluating_estimators.md#node-ihoar4m)

<br>

<a id="node-suvnj6h"></a>

###### Variance of MLEs — asymptotic normality of p̂ using Slutsky
<sub>Phương sai của MLE — chuẩn tiệm cận của p̂ dùng bổ đề Slutsky</sub>

<p align="center"><kbd><img src="assets/rp734ayvn4.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, đoạn này nói rằng vì p^, hay θ^ là mle, được theo theorem nào đó, là một estimator có tính hiệu quả tiệm cận và consistent.
>
>
>
> √n(p^ - p) → (d) n(0, 1/I1(p))
>
>
>
> với I1(p) = E_p\[(∂/∂p log f(X|p))²\]
>
>
>
> log f(X|p) = log\[p^X (1-p)^(1-X)\]
>
>
>
> = X log(p) + (1-X)l og(1-p)
>
>
>
> ⇨ d/dp \[X log(p) + (1-X) log(1-p)\]
>
>
>
> = X/p + (1-X) \[-1/(1-p)\]
>
>
>
> = X/p - (1-X)/(1-p)
>
>
>
> = X(1-p)/p(1-p) - p(1-X)/p(1-p)
>
>
>
> = \[X(1-p) - p(1-X)\]/p(1-p)
>
>
>
> = \[X - Xp - p + pX)\]/p(1-p)
>
>
>
> = (X-p)/p(1-p)
>
>
>
> E_p\[(∂/∂p log f(X|p))²\] = E_p\[((X-p)/p(1-p))²\]
>
>
>
> = E_p\[((X-p))²\] / \[p(1-p)\]²
>
>
>
> = Var_p(X) / \[p(1-p)\]²
>
>
>
> = p(1-p) / \[p(1-p)\]²
>
>
>
> = 1 / p(1-p)
>
>
>
>  Như vậy **√n(p^-p) → (d) n(0, 1/I1(p)) = n(0, p(1-p))**
>
>
>
> Lại cộng với Slusky theorem: Xn → (d) X, Yn → (p) a ⇨ XnYn → (d) aX
>
>
>
> Ta có ở trên √n(p^-p) → (d) n(0, p(1-p)),
>
>
>
> và 1/√\[p^(1-p^)\] → (p) 1/√\[p(1-p)\] do p^ → (p) p
>
>
>
> nên √n(p^-p) × \[1/√\[p^(1-p^)\]\] → (d) n(0, p(1-p)) × 1/√\[p(1-p)\])
>
>
>
> Mà với Z \~ n(0, σ²), tức là một thành viên của location scale family ứng với scale = σ, thì theo location scale family, Z/σ sẽ \~ n(0,1). Vậy n(0, p(1-p)) /√\[p(1-p)\] sẽ \~ n(0,1)
>
>
>
> Vậy √n(p^-p)/√\[p(1-p)\] → (d) n(0, 1).

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú rất tốt, tự diễn giải và tính toán chi tiết thông tin Fisher của phân phối Bernoulli để tìm phương sai tiệm cận cũng như áp dụng định lý Slutsky rất chính xác.
>
> **🟡 Minor issues**
>
> **1.** *"Vậy √n(p^-p)/√[p(1-p)] → (d) n(0, 1)."*
>
> Lỗi gõ phím ở kết luận cuối cùng: mẫu số bị thiếu dấu mũ (phải là √[p^(1-p^)] thay vì √[p(1-p)]). Mục đích của định lý Slutsky là để thay thế tham số chưa biết p ở mẫu số bằng ước lượng nhất quán p^.
>
> **2.** *"√n(p^-p) × [1/√[p^(1-p^)]] → (d) n(0, p(1-p)) × 1/√[p(1-p)])"*
>
> Cách viết nhân trực tiếp ký hiệu phân phối n(0, p(1-p)) với hằng số có phần hơi phi hình thức về mặt ký hiệu giới hạn phân phối, dù phần giải thích bổ sung về location-scale family ngay sau đó đã làm rõ đúng bản chất biến ngẫu nhiên.
>
>
> **✓ Strengths**
> - Tự triển khai đạo hàm log-likelihood và tính kỳ vọng bình phương để ra Fisher Information I_1(p) = 1/[p(1-p)] một cách cực kỳ chi tiết và chính xác.
> - Hiểu đúng vai trò và cách thiết lập định lý Slutsky khi kết hợp hội tụ phân phối với hội tụ theo xác suất.
>
> **💡 Deeper notes**
> - Bước suy luận 1/√[p^(1-p^)] →(p) 1/√[p(1-p)] từ p^ →(p) p về mặt toán học dựa trên Định lý Ánh xạ Liên tục (Continuous Mapping Theorem), với điều kiện p ∈ (0, 1) để hàm số xác định và liên tục.

<br>

<a id="node-13p5sy2"></a>

###### Variance of MLEs — synthesis of asymptotic variance framework
<sub>Phương sai của MLE — tổng hợp khung lý thuyết phương sai tiệm cận</sub>

<p align="center"><kbd><img src="assets/f2f54o58ynm.png" width="80%"></kbd></p>

> [!NOTE]
> Mình thấy cần thiết phải ôn lại cái lập luận dẫn đến cách tiếp cận để giải quyết được bài toán estiamte variance của một mle vì thật sự đây là kiến thức rất khó và quan trọng.
>
>
>
> Đầu tiên cần nhấn mạnh, yêu cầu đặt ra là estiamte được variance của một mle θ^, của θ. Ta sẽ dựa trên các công cụ sau đây:
>
>
>
> Đầu tiên là khái niệm phương sai tiệm cận (asymptotically variance), kí hiệu Avar, được định nghĩa là phương sai của phân phối chuẩn mà √n(Wn - θ) hội tụ (distribution) về. Tức là, nếu ta có √n(Wn - θ) → (d) n(0, σ²), thì Avar(Wn) = σ².
>
>
>
> Rồi, tiếp theo, là Delta method theorem, nói rằng nếu √n(Wn - θ) → (d) n(0, σ²), thì √n(g(Wn) - g(θ)) → (d) n(0, g'(θ)² σ²). Điều này cũng đồng nghĩa nói đơn giản hơn là nếu Wn có phương sai tiệm cận là Avar(Wn) thì Avar\[g(Wn)\] = \[g'(θ)\]² Avar(Wn).
>
>
>
> Kế đến, là công cụ nữa: Khái niệm thế nào là một estimator có tính hiệu qủa tiệm cận: Định nghĩa nói rằng, nếu estimator Wn của θ có Avar(Wn) = 1/I1(θ), thì nó là estiamator hiệu quả tiệm cận, đồng thời cũng imply consistent.
>
>
>
> Và công cụ tiếp theo là theorem nói rằng ML estimator của θ hay h(θ) thì sẽ là estimator hiệu quả tiệm cận.
>
>
>
> Với tất cả các công cụ trên ta sẽ lập luận như sau:
>
>
>
> Xét θ^, là MLE của θ và ta như ban đầu đã nói, ta muốn estimate variance của h(θ^).
>
>
>
> Thế thì, vì θ^ là MLE của θ, nên nó là estimator hiệu quả tiệm cận: Do đó Avar(θ^) = 1/I1(θ), I1(θ) là information number của 1 observation. Và theo định nghĩa của phương sai tiệm cận thì ta có √n(θ^ - θ) → (d) n(0, 1/I1(θ)).
>
>
>
> Rồi, theo Delta method theorem, khi θ^ có phương sai tiệm cận là Avar(θ^) thì Avar\[h(θ^)\] = \[h'(θ)\]² Avar(θ^), thay kết quả trên vào ta có:
>
>
>
> Avar\[h(θ^)\] = \[h'(θ)\]² \[1/I1(θ)\]
>
>
>
> Và theo định nghĩa của phương sai tiệm cận thì ta có:
>
>
>
> √n\[h(θ^) - h(θ)\] → (d) n(0, \[h'(θ)\]² \[1/I1(θ)\])
>
>
>
> Và điều này, ý nghĩa của nó là, khi n lớn đến vô hạn thì random variable √n\[h(θ^) - h(θ)\] sẽ có distribution là n(0, \[h'(θ)\]² \[1/I1(θ)\]).
>
>
>
> Vậy nếu xét n đủ lớn, thì ta có thể nói Var\[ √n\[h(θ^) - h(θ)\]\] ≈ \[h'(θ)\]² \[1/I1(θ)\]
>
>
>
> ⇔ n \[Var\[h(θ^)\] + 0\] ≈ \[h'(θ)\]² \[1/I1(θ)\] (khai triến vế trái theo tính chất của phương sai Var(c1X + c2) = c1²Var(X).
>
>
>
> ⇔ Var\[h(θ^)\] ≈ \[h'(θ)\]² \[1/I1(θ)\] / n
>
>
>
> ⇔ Var\[h(θ^)\] ≈ \[h'(θ)\]² / nI1(θ)
>
>
>
> Tới đây là ta đã có công thức để tính xấp xỉ variance của h(θ^) rồi.
>
>
>
> Và với việc biết về theorem Cramer Rao Lower Bound, nói rằng, nếu ta có Wn là chuỗi estimator của θ, thì phương sai của nó không thể nhỏ hơn CRLB: Var\_θ(Wn) ≥ \[d/dθ E\_θ\[Wn\]²/ 𝐈n(θ). Và nếu ta có Wn là estiamtor có E\[Wn\] = h(θ) thì Var\_θ(Wn) ≥ \[h'(θ)\]²/ 𝐈n(θ) = \[h'(θ)\]²/ nI1(θ) chính là cái trên. Do đó ta mới nói:
>
>
>
> Var\[h(θ^)\] ≈ \[h'(θ)\]² / nI1(θ) là CRLB của một estimator Wn có E\[Wn\] = h(θ)
>
>
>
> Rồi, thế thì tuy là ta có công thức để mà estimate Var(h(θ^)) ≈ \[h'(θ)\]² / nI1(θ) nhưng công thức này vô dụng vì dù sao ta cũng không thể biết θ là gì. Do đó, ta sẽ làm hai động tác để lại mang ý nghĩa là ta sẽ ước lượng (estimate) cái công thức xấp xỉ (approximate) trên:
>
>
>
> i) Động tác đầu tiên là chỗ nào có θ thì ta dùng θ^.
>
>
>
> ii) Động tác thứ hai, là nói về cái 𝐈n(θ), vốn có công thức cần phải tính kì vọng: E\_θ{\[∂/∂θ log f(𝐗|θ)\]²}, nên nó gọi là expected information number.
>
>
>
> Phân tích cái này: Đầu tiên hãy hiểu rằng f(𝐗|θ) là random variable có được bởi việc áp joint pdf của 𝐗: f(𝐱|θ) lên random variable vector 𝐗, và sau đó là áp hàm log, rồi lấy đạo hàm theo θ, rồi bình phương, nên cuối cùng ta vẫn là có một random variable. Hay nói cách khác, ta có thể coi như đây là random variable có được bằng cách áp hàm g(𝐱) = {d/dθ \[log f(𝐱|θ)\]}², lên 𝐗. Và vì là random variable, nên ta có quyền lấy kì vọng. Và thêm nữa vì đây là random variabel có được từ việc áp dụng hàm g lên 𝐗, mà ông 𝐗 có distribution phụ thuộc θ: 𝐗 \~ f(𝐱|θ) nên dĩ nhiên g(𝐗) cũng vậy, và do đó expected value của nó phải là hàm phụ thuộc θ, nên nó mới có cái chữ θ ở dưới chân: E\_θ{\[∂/∂θ log f(𝐗|θ)\]²}. Nói chung hiểu bản chất của hắn ta sẽ dễ hiểu mấy khúc sau.
>
>
>
> Rồi, Theo Lemma 7.3.11 nói rằng nếu f(x|θ) thỏa d/dθ E\_θ\[∂/∂θ log f(𝐗|θ)\] = ∫ ∂/∂θ\[(∂/∂θ log f(x|θ)d(x|θ)\] dx thì:
>
>
>
> E\_θ{\[∂/∂θ log f(𝐗|θ)\]²} = - E\_θ\[∂²/∂θ² log f(𝐗|θ)\]
>
>
>
> Và để tính kì vọng cuả cái này, thì vì ko biết θ, nên cũng không thể tính được. Do đó, ta sẽ không dùng kì vọng, mà thay bằng cái gọi là **observed information number**.
>
>
>
> Tức là thay - E\_θ\[∂²/∂θ² log f(𝐗|θ)\]
>
>
>
> bằng: - ∂²/∂θ² log f(𝐱|θ) 
>
>
>
> (chú ý, ở trên, là 𝐗, vì đây là random variable, và ta tính kì vọng của cái ∂²/∂θ² log f(𝐗|θ), cũng là random variable. Còn ở dưới, là ta thế observed value vào, bỏ kì vọng)
>
>
>
> Và với hai động tác đó, ta có công thức estimate cái công thức approximate:
>
>
>
> Var\[h(θ^)\] ≈ \[h'(θ)\]² / nI1(θ)
>
>
>
> ≈ \[h'(θ)\]²|θ=θ^ / \[-∂²/∂θ² log f(𝐱|θ)\]|θ=θ^
>
>
>
> Và dĩ nhiên f(𝐱|θ) = L(θ|𝐱)
>
>
>
> ≈ \[h'(θ)\]²|θ=θ^ / \[-∂²/∂θ² logL(θ|𝐱)\]|θ=θ^
>
>
>
> ---
>
>
>
> Rồi. thế thì ở đây nhắc đến trong bài tập 5.5.22 mình đã dùng Delta Method để approximate var(p^/(1-p^)). Thì như vừa ôn lại Delta method ở trên, theorem này nói rằng nếu Wn có Avar(Wn) thì g(Wn) có Avar(g(Wn)) = \[g'(θ)\]² Avar(Wn). Nên áp dụng cái này, ta sẽ coi như g(p^) = p^/(1-p^) để rồi:
>
>
>
> Avar\[p^/(1-p^)\] = \[g'(p)\]² Avar(p^)
>
>
>
> và với cái này thì ta có thể có Var\[p^/(1-p^)\] ≈ \[g'(p)\]² Avar(p^)/n
>
>
>
> Thế thì mình biết với random sample X1, X2,... Xn có mean μ và variance σ² thì CLT (central limit theorem) cho ta biết rằng √n(X̄ - μ)/σ → (d) n(0, 1), cũng chính là √n(X̄ - μ) → n(0, σ²).
>
>
>
> Vậy áp dụng CLT ta sẽ có √n(p^ - p) → n(0, true variance) với true variance trong bài toán này là p(1-p). Vậy nên Avar(p^) = p(1-p).
>
>
>
> Còn \[g'(p)\]²: g(p) = p/(1-p)
>
>
>
> ⇨ g'(p) = { \[d/dp p\](1-p) - p \[d/dp (1-p)\] } / (1-p)²
>
>
>
> = \[(1-p) + p\] / (1-p)²
>
>
>
> = 1 / (1-p)²
>
>
>
> Vậy thay vô ta có: Var\[p^/(1-p^)\] ≈ \[g'(p)\]² Avar(p^)/n
>
>
>
> = \[1 / (1-p)²\]² × p(1-p) / n
>
>
>
> = \[1 / (1-p)⁴\] × p(1-p) / n
>
>
>
> = p / n(1-p)³\]
>
>
>
> Vậy Var\[p^/(1-p^)\] ≈ p / n(1-p)³\] và đây chính là ta đã giải lại bài tập 5.5.22 tính Var\[p^/(1-p^)\] theo Delta method. Và dĩ nhiên ta lại không có p, nên dùng cách thay p^ vào p, để có estimate của cái xấp xỉ này:
>
>
>
> Var^\[p^/(1-p^)\] ≈ Var_p\[p^/(1-p^)\]|p=p^ = p/n(1-p)³|p=p^
>
>
>
> = **p^/n(1-p^)³**
>
>
>
> ---
>
>
>
> Giờ, ta sẽ dùng cái kiến thức hồi nãy vừa ôn lại để tính cái này theo cách đó.
>
>
>
> Đó là Var(g(p^)) ≈ \[g'(p)\]²|p=p^ / \[-∂²/∂θ² log L(p|𝐱)\]|p=p^
>
>
>
> Tử số: \[g'(p)\]² như trên đã tính = 1/(1-p)⁴ 
>
>
>
> ⇨ 1/(1-p)⁴|p=p^ = 1/(1-p^)⁴
>
>
>
> Mẫu số: -∂²/∂θ² log L(p|𝐱) note trước mình đã tính = np^/p² + n(1-p^)/(1-p)²
>
>
>
> Evaluate tại p^: np^/p² + n(1-p^)/(1-p)²|p=p^
>
>
>
> = np^/p² + n(1-p^)/(1-p^)²
>
>
>
> = n/p^ + n/(1-p^)
>
>
>
> = n/p^(1-p^)
>
>
>
> Vậy Var(g(p^)) = \[1/(1-p^)⁴\] / \[n/p^(1-p^)\]
>
>
>
> = \[1/(1-p^)⁴\] × \[p^(1-p^)/n\]
>
>
>
> = **p^/n(1-p^)³**
>
>
>
> Kết quả y chang cách 1 dùng Delta method.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu bản chất từ tiệm cận, Delta method đến việc thay thế Expected Information bằng Observed Information. Chỉ có một lỗi gõ nhỏ ở dấu ngoặc của công thức CRLB.
>
> **🟡 Minor issues**
>
> **1.** *"Var_θ(Wn) ≥ [d/dθ E_θ[Wn]^2/ In(θ)"*
>
> Lỗi gõ thiếu dấu ngoặc ở tử số: công thức đúng của Cramer-Rao Lower Bound là [d/dθ E_θ(Wn)]^2 / I_n(θ) (bình phương của đạo hàm kỳ vọng, không phải đạo hàm của bình phương kỳ vọng).
>
> **2.** *"n(0, σ^2)"*
>
> Ký hiệu phân phối chuẩn thường được viết hoa là N(0, σ^2) để tránh nhầm lẫn với cỡ mẫu n.
>
>
> **✓ Strengths**
> - Hiểu rất rõ và giải thích cặn kẽ tại sao lại chuyển từ Expected Fisher Information sang Observed Fisher Information khi ước lượng phương sai trong thực tế.
> - Tự tái lập và so sánh hai cách tiếp cận (Delta method truyền thống và công thức thông tin quan sát của MLE) dẫn đến cùng một kết quả chính xác như sách giáo trình.
>
> **💡 Deeper notes**
> - Trong một số tài liệu (như Casella & Berger), 'asymptotic variance' đôi khi được định nghĩa trực tiếp là σ^2/n hoặc v(n) thay vì chỉ là hằng số σ^2 của phân phối giới hạn; tuy nhiên cách bạn đặt Avar và chia cho n là hoàn toàn nhất quán về mặt tính toán xấp xỉ phương sai hữu hạn.

**🔗 See also:** [Example 10.4.1 — approximate confidence interval for the odds ratio](./104_interval_estimation.md#node-0r0xeb1)

<br>

<a id="node-0d20ljz"></a>

###### Example 10.1.15 — failure of approximation under non-monotone transformations
<sub>Ví dụ 10.1.15 — sự sai lệch của xấp xỉ khi biến đổi không đơn điệu</sub>

<p align="center"><kbd><img src="assets/depno1k7k9o.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại ý là tuy phương pháp ước lượng xấp xỉ variance của MLE hoạt động khá tốt trong nhiều trường hợp, nhưng nó không phải là không thể fail. Đặc biệt là khi hàm h(θ^) không monotone. Trong những trường hợp như vậy, đạo hàm h'sẽ đổi dấu, và điều này sẽ dẫn đến việc underestimate - đánh giá giá trị của variance thấp hơn thực tế.
>
>
>
> Ông nói thêm, vốn dĩ, việc dùng CRLB để ước lượng xấp xỉ cho variance của h(θ^) vốn dĩ đã có thể dễ dẫn dến under estimate rồi. Nhưng với hàm không monotone thì vấn đề có thể tệ hơn.

<br>

<a id="node-irc30cd"></a>

###### Example 10.1.15 — underestimation in Bernoulli variance
<sub>Ví dụ 10.1.15 — đánh giá thấp phương sai trong phân phối Bernoulli</sub>

<p align="center"><kbd><img src="assets/q9l4csikf6.png" width="80%"></kbd></p>

> [!NOTE]
> Quay lại sau, nhưng đại ý đoạn này là minh họa rằng khi h(θ^) ko monotone thì giá trị xấp xỉ của variance Var(h(θ^)) có thể bị thấp hơn giá trị thật.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú nắm đúng ý chính từ ví dụ: khi hàm biến đổi không đơn điệu (đạo hàm bậc nhất bị triệt tiêu tại cực trị như p = 1/2), xấp xỉ Delta method bậc nhất sẽ cho phương sai bằng 0, dẫn đến việc đánh giá thấp phương sai thực tế.
>
> **🟡 Minor issues**
>
> **1.** *"khi h(θ^) ko monotone"*
>
> Tính đơn điệu là tính chất của hàm số h trên không gian tham số θ (ở đây là h(p) = p(1-p)), không phải của riêng h(θ^). Cụ thể hơn, vấn đề xảy ra tại các điểm dừng nơi h'(p) = 0 (tại p = 1/2), khiến đạo hàm bậc nhất bằng 0 nên xấp xỉ Delta method bậc 1 bị suy biến.
>
>
> **✓ Strengths**
> - Nắm bắt chính xác thông điệp cốt lõi của ví dụ về việc ước lượng phương sai xấp xỉ có thể bị underestimate.
> - Nhận diện đúng nguyên nhân gốc rễ được sách đề cập là do hàm h không đơn điệu.
>
> **💡 Deeper notes**
> - Khi h'(p) = 0 tại p = 1/2, xấp xỉ tuyến tính (bậc nhất / Delta method) cho ra phương sai bằng 0, do đó để tìm phân phối tiệm cận và phương sai thực sự tại điểm này cần phải sử dụng xấp xỉ bậc hai (second-order Delta method).

<br>

<a id="node-2y7vyqf"></a>

###### Definition 10.1.16 — definition and role in comparing estimators
<sub>Định nghĩa 10.1.16 — định nghĩa và vai trò so sánh các ước lượng</sub>

<p align="center"><kbd><img src="assets/qf9p6fgkwop.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái đoạn này nói rằng, tính chất hiệu quả tiệm cận rõ ràng cho ta một thước đo tiêu chuẩn mà một estimator hướng tới: Ý là, xét trên diện phương sai tiệm cận, thì tốt nhất chính là đặt được cái Cramer Rao Lower Bound (1/I1(θ)), để được gọi là estimator hiệu quả tiệm cận.
>
>
>
> Thì bên cạnh vai trò trên, ta sẽ bàn qua một tác dụng nữa của tính hiệu quả tiệm cận: Đó là dùng để so sánh các estimator.
>
>
>
> Để làm việc này, ta sẽ có định nghĩa của hiệu quả tiệm cận tương đối - asymptotic relative efficiency.
>
>
>
> Định nghĩa như sau:
>
>
>
> nếu ta có hai estimator Wn và Vn thỏa:
>
>
>
> √n(Wn - τ(θ)) → (d) n(0, σW²) và
>
>
>
> √n(Vn - τ(θ)) → (d) n(0, σV²)
>
>
>
> thì ARE của Vn wrt Wn được định nghĩa là ARE(Vn, Wn) = σW² / σV²
>
>
>
> Suy nghĩ chút về cái định nghĩa này:
>
>
>
> Ta đã biết định nghĩa của phương sai tiệm cận: Đó là nếu √n(Wn - τ(θ)) → (d) n(0, σ²) thì phương sai tiệm cận của Wn chính là σ²: Avar(Wn) = σ².
>
>
>
> Vậy thì ở đây có thể hiểu định nghĩa của hiệu quả tiệm cận tương đối của Vn đối với Wn chính là tỉ lệ của Avar(Wn) và Avar(Vn) thôi chứ có gì đâu: 
>
>
>
> ARE(Vn, Wn) = Avar(Wn) / Avar(Vn)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài giải thích rất rõ ràng, bám sát nội dung gốc và còn mở rộng thêm chiều sâu bằng cách liên hệ với Cramer-Rao Lower Bound và định nghĩa phương sai tiệm cận (Avar), giúp người đọc dễ hiểu hơn về bản chất của Hiệu quả tiệm cận tương đối (ARE). Không có điểm yếu đáng kể, đây là một ghi chú xuất sắc.

**🔗 See also:** [Example 10.1.19 — comparing method of moments and MLE via ARE](#node-dv9sls8) · [ARE of median to mean — motivation: trading optimality for robustness](./102_robustness.md#node-kysvqun) · [ARE of median to mean — ARE across different distributions](./102_robustness.md#node-8ww4qv1)

<br>

<a id="node-eej3duv"></a>

###### Example 10.1.17 — problem setup and naive frequency estimator
<sub>Ví dụ 10.1.17 — đặt bài toán và ước lượng tần suất đơn giản</sub>

<p align="center"><kbd><img src="assets/ontzebnie1s.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này sẽ giúp ta thấy công dụng của ARE (hiệu quả tiệm cận tương đối). Đầu tiên, bài toán là cho X1, X2,... iid Poisson(λ). Và ta muốn estimate xác suất 0.
>
>
>
> Hiểu đại khái Xác suất 0, tức là xác suất X \~ pois(λ), bằng 0. Tức P(X = 0), và với pdf của Pois, thì P(X = 0) là e^-λ. Và ta hiểu thế này: ta ko biết λ thật bằng bao nhiêu, và ta muốn estimate cái hàm h(λ) = e^-λ này.
>
>
>
> Và đây cũng chỉ là bài toán point estimation thôi, thay vì estimate λ, ta estimate h(λ).
>
>
>
> Thế thì, mình nghĩ, ủa, thì nói mẹ nó là estimate λ đi, khi mày estimate được λ, ví dụ có λ^ (mle của λ) thì e^-λ^ sẽ là estimate cho "xác suất 0" không đúng sao.
>
>
>
> Nhưng cứ đọc tiếp: Thì tiếp theo, đại khái là gs nói rằng một cách đơn giản để estimate h(λ) đó là đặt Yi = I(Xi = 0), và dùng τ^ = (ΣYi)/n để estimate cho h(λ).
>
>
>
> Chỗ này mình hiểu: Có nghĩa là, cách làm naive và đơn giản là xem thử trung bình thì có bao nhiêu observed data = 0. Vì cái ta muốn estiamte là xác suất X = 0 mà. Nên ta sẽ đếm xem số event Xi = 0, hay số observed data có giá trị 0, và lấy trung bình.
>
>
>
> Và tức là mình hiểu Y1, ..Yn là các statistic: Y1 = I(X1 = 0), ..Yn = I(Xn = 0) và vì X1,..Xn iid \~ pois(λ) nên Y1,...Yn cũng tạo thành random sample iid \~ Bern(P(X = 0)), tức Bern(e^-λ) và τ^ chính là sample mean của random sample này.
>
>
>
> Nên ta có thể ghi là τ^(𝐘), mà thậm chí cũng có thể ghi là τ^(𝐗), vì anyway, 𝐘 vẫn là hàm theo 𝐗: 𝐘 = \[I(X1 = 0, ...I(Xn = 0)\]
>
>
>
> Trong các chap trước mình đã biết với X \~ Bern(p) thì EX = p, Var(X) = p(1-p).
>
>
>
> Và ta cũng đã biết E\[X̄\] = EX, Var(X̄) = Var(X)/n
>
>
>
> Nên áp dụng vào đây, E\[τ^\] = EYi = e^-λ và Var(τ^) = (e^-λ)(1-e^-λ)/n
>
>
>
>  Nói thêm một ý, τ^, tức τ^(𝐘), là sample mean của sample Y1,...Yn như đã nói ở trên, nên theo CLT: √n(τ^ - E(Yi)) → (d) n(0, Var(Yi))
>
>
>
> ⇔ √n(τ^ - e^-λ) → (d) n(0, (e^-λ)(1-e^-λ), tí nữa ta sẽ dùng cái này.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Phân tích của bạn rất sâu sắc và chính xác, thể hiện sự hiểu rõ các khái niệm và khả năng đặt câu hỏi phản biện. Bạn đã giải thích rất rõ ràng nguồn gốc và ý nghĩa của các công thức, làm nền tảng vững chắc cho việc tìm hiểu về AREs.

<br>

<a id="node-jiyzyog"></a>

###### Example 10.1.17 — MLE of e^(-λ) and Delta method variance
<sub>Ví dụ 10.1.17 — MLE của e^(-λ) và phương sai qua Delta method</sub>

<p align="center"><kbd><img src="assets/5w17dcipotv.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, gs nhắc đến mle của λ, là sample mean λ^ = (Σi Xi) / n cũng như nói e^-λ^ sẽ là mle của e^λ. Cùng tìm hiểu ý này.
>
>
>
> Đầu tiên là công thức mle. Có thể đi chứng minh lại nhanh:
>
>
>
> ML estimator, λ^(𝐱) = argmax L(λ|𝐱) = argmax f(𝐱|λ)
>
>
>
> tức là ta cần giải bài toán tối ưu: maximize\_λ L(λ|𝐱)
>
>
>
> f(𝐱|λ) = L(λ|𝐱) = Πi f(xi|λ) = Πi \[e^-λ λ^xi / xi!\]
>
>
>
> = (e^-λ)^n λ^(Σi xi) / (Πi xi!)
>
>
>
> Chuyển sang bài toán tương đương dùng hàm log
>
>
>
> ⇨ log L(λ|𝐱) = log {(e^-λ)^n λ^(Σi xi) / (Πi xi!)}
>
>
>
> = log(e^-nλ) + log\[λ^(Σi xi)\] - log\[Πi xi!\]
>
>
>
> = -nλ +(Σi xi) log(λ) - log(Πi xi!)
>
>
>
> Again, chuyển sang bài toán tương đương tiếp tiếp theo, bằng cách bỏ đi constant:
>
>
>
> maximize\_λ {g(λ) = -nλ +(Σi xi) log(λ)}
>
>
>
> d/d g(λ) = 0 ⇔ -n + (Σi xi) 1/λ = 0 ⇔ λ = (Σi xi)/n, đây là stationary point. Và hàm (Σi xi) log(λ) là hàm concave, -nλ là hàm affine, vừa concave vừa convex ⇨ tổng hai hàm là concave function. Vậy stationary point chính là maximum ⇨ λ^ = (Σi xi)/n
>
>
>
> Còn ý thứ hai khi nói e^-λ^ cũng là mle của e^-λ là vì ta có theorem trong chap 7 nói về tính invariance của MLE (xem link)
>
>
>
> Như vậy là đã làm rõ câu đầu.
>
>
>
> ---
>
>
>
>  Tiếp, ông dùng Delta method để có E\[e^-λ^\] ≈ e^-λ và Var(e^-λ^) ≈ λ e^-2λ/n. Thử làm lại:
>
>
>
> i) Chứng minh: Var(e^-λ^) ≈ λ e^-2λ/n. Dùng Delta method theorem:
>
>
>
> Delta method theorem nói ngắn gọn là: nếu Wn có Avar(Wn) thì Avar(g(Wn)) = \[g'(θ)\]² Avar(Wn)
>
>
>
> Với g(λ) = e^-λ, thì g'(λ) = -e^-λ
>
>
>
> ⇔ Avar(e^(-λ^)\] = \[-e^-λ\]² Avar(λ^)
>
>
>
> Tiếp, CLT nói rằng với random sample X1,...Xn có EXi = μ và Var(Xi) = σ² &lt; inf thì √n(X̄ - μ)/σ → (d) n(0,1). Cũng chính là √n(X̄ - μ) → (d) n(0, σ²).
>
>
>
> Nên ta sẽ có √n(λ^ - λ) → (d) n(0, Var(Xi)). Và Var(Xi) với Xi \~ Pois(λ), cũng là λ.
>
>
>
> Vậy ta có Avar(λ^) = λ
>
>
>
> ⇨ Avar(e^(-λ^)\] = \[-e^-λ\]² λ = λe^(-2λ)
>
>
>
> Tức √n(e^(-λ^) - e^(λ)) → n(0, λe^(-2λ))
>
>
>
> Và cái này có nghĩa là khi n lớn thì Var\[√n(e^(-λ^) - e^(-λ))\] ≈ λe^(-2λ)
>
>
>
> ⇔ n Var\[(e^(-λ^)\] ≈ λe^(-2λ)
>
>
>
> ⇔ Var\[e^(-λ^)\] ≈ λe^(-2λ) / n
>
>
>
> ---
>
>
>
> ii) Chứng minh E\[e^-λ^\] ≈ e^-λ:
>
>
>
> Cũng là delta method: dùng xấp xỉ tuyến tính của hàm g(λ) tại λ^, vì tính consistent (LLN nói rằng sample mean sẽ → (p) về true mean λ, và theo định nghĩa của consistent thì λ^ chính là consistent estimator của λ) chính là khi nên khi n → ∞ thì λ^ sẽ → λ, cho phép ta xấp xỉ tuyến tính g(λ) tại λ':
>
>
>
> g(λ^) ≈ g(λ) + g'(λ)(λ^ - λ)
>
>
>
> Tới đây nên nhớ λ^, có thể viết là λ^(𝐗), cũng chỉ là một statistic, là một random variable, có được bởi áp một hàm số lên random sample 𝐗.
>
>
>
> Nên với việc ta xấp xỉ g(λ^) ≈ g(λ) + g'(λ)(λ^ - λ) thì do đó:
>
>
>
> g(λ^(𝐗)) ≈ g(λ) + g'(λ)(λ^(𝐗) - λ)
>
>
>
> Và vế trái là một random variable, vế phải cũng vậy (do đều là hàm áp lên 𝐗) và do đó mới có chuyện xét kì vọng của g(λ^(𝐗)), cũng như là vì ta đang có hai hàm số xấp xỉ nhau, nên lấy trung bình cũng sẽ giữ dấu xỉ, và kết quả vẫn là hàm phụ thuộc λ do gốc rễ Xi \~ Pois(λ)
>
>
>
> E\_λ\[g(λ^(𝐗))\] ≈ E\_λ\[g(λ) + g'(λ)(λ^(𝐗) - λ)\].
>
>
>
> Hiểu bản chất rồi thì bỏ 𝐗 đi cho gọn
>
>
>
> ⇔ E\_λ\[e^-(λ^)\] ≈ E\_λ\[g(λ)\] + E\_λ\[g'(λ)(λ^ - λ)\].
>
>
>
> ⇔ E\_λ\[e^-(λ^)\] ≈ g(λ) + g'(λ) E\_λ(λ^ - λ)
>
>
>
> ⇔ E\_λ\[e^-(λ^)\] ≈ g(λ) + g'(λ) \[E\_λ(λ^) - E\_λ(λ)\]
>
>
>
> ⇔ E\_λ\[e^-(λ^)\] ≈ e^-λ -e^-λ \[λ - λ\] (do E(λ^) = λ)
>
>
>
> ⇔ E\_λ\[e^-(λ^)\] ≈ e^-λ → Xong.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Bài giải này cực kỳ chính xác và chi tiết, không chỉ nhắc lại các công thức mà còn chứng minh từng bước một. Độ sâu phân tích vượt xa thông tin được cung cấp trong hình ảnh, thể hiện sự hiểu biết vững chắc về các khái niệm.

**🔗 See also:** [Invariance property — one-to-one reparameterization](./72_method_of_finding_estimators.md#node-6d46egj) · [Theorem 5.5.15 — statement and comparison](./55_convergence_concepts.md#node-yngnkwh) · [3.1.0 Linear Regression and Basis Functions *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/310_linear_regression_and_basis_functions.md#node-djmqx0o)

<br>

<a id="node-wgjpxiz"></a>

###### Example 10.1.17 — ARE comparison between naive estimator and MLE
<sub>Ví dụ 10.1.17 — so sánh ARE giữa ước lượng đơn giản và MLE</sub>

<p align="center"><kbd><img src="assets/2q7cynwhz6u.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/k334xlkgwiq.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, như vậy, phần đầu ta đã có:
>
>
>
> √n(τ^ - e^-λ) → (d) n(0, (e^-λ)(1-e^-λ)/n), tức Avar(τ^) = (e^-λ)(1-e^-λ)
>
>
>
> Phần sau, ta đã tự chứng minh lại để thấy E\[e^-λ^\] ≈ e^-λ và Var(e^-λ^) ≈ λ e^-2λ/n, cũng là Avar(e^(-λ^)\] = λe^(-2λ)
>
>
>
> Nên ráp vào định nghĩa của ARE(τ^,  e^(-λ^)) = Avar(e^(-λ^)\] / Avar(τ^)
>
>
>
> = λe^(-2λ) / \[(e^-λ)(1-e^-λ)\]
>
>
>
> = λe^(-2λ) / \[(e^-λ)(1-e^-λ)\]
>
>
>
> = λe^(-λ) / (1-e^-λ)
>
>
>
> = λ / (1/e^(-λ)-1)
>
>
>
> = λ / \[e^(λ) - 1\]
>
>
>
> Và ông nói nếu ta phác thảo cái hàm này sẽ thấy nó giảm liên tục đến gía trị lớn nhất = 1, khi λ = 0, sau đó giảm nhanh chóng.
>
>
>
>
>
> Rồi như vậy thì cái kết quả về cái sự biến động của cái hàm ARE đó gọi là đồ thị hiệu quả tiệm cận tương đối của hai cái estimator một cái τ^ và một cái là MLE. Thì kết quả này cho thấy rõ là với một cái estimator nào đó khác không phải MLE thì variance của nó, tức là cái variance tiệm cận của nó, asymptotically variance sẽ luôn luôn không thể nào vượt quá, tức là không thể nào nhỏ hơn cái phương sai tiệm cận của MLE được. 
>
>
>
> Và điều này về cơ bản là nó là điều mình đã đoán trước. Bởi vì MLE là một estimator có tính chất hiệu quả tiệm cận, asymptotically efficient. Mà theo định nghĩa của một cái estimator hiệu quả tiệm cận đó thì phương sai tiệm cận của nó sẽ đạt cái mức Cramer-Rao, mức chặn dưới. Tức là nó sẽ đạt cái mức nhỏ nhất có thể của một cái một cái estimator. Thành thử ra là cái kết quả trên nó là minh chứng hoặc là minh họa cho cái nhận định này. Để thấy rằng rõ ràng là thông qua cái chỉ số ARE đó thì mình sẽ thấy rằng là nó sẽ không thể nào mà vượt quá số một được. 
>
>
>
> (Phương sai tiệm cận của MLE ≤ phương sai tiệm cận của τ^ nên tỉ lệ không thể nào quá một)
>
>
>
> Thì cái đoạn cuối giáo sư nói rằng là cái MLE đó, cái tính chất hiệu quả tiệm cận nó cho mình một cái tiêu chí để mà so sánh các estimator.
>
>
>
> Tuy nhiên, là trong một số tình huống khác thì những estimator khác tuy có phương sai tiệm cận lớn hơn phương sai tiệm cận của MLE nhưng có thể nó sẽ tốt hơn MLE ở những tiêu chí khác ví dụ như robustness mà ở phần tiếp theo là mình sẽ nói. thử ra trong những cái tình huống như vậy giáo sư kết luận rằng cái tính hiệu quả của MLE nó trở thành một một yếu tố có thể khiến mình phải đắn đo trong cái việc là sử dụng những estimator khác: kiểu như nếu dùng cái khác thì phải hi sinh bao nhiêu mức efficient

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Bài làm đã thể hiện sự hiểu biết sâu sắc về cách tính toán và rút gọn biểu thức ARE, các bước đạo hàm và rút gọn đại số đều chính xác. Tuy nhiên, mô tả về hành vi của hàm số chưa hoàn toàn đúng; hàm ARE này thực tế là giảm nghiêm ngặt thay vì tăng liên tục đến giá trị lớn nhất.

<br>

<a id="node-dv9sls8"></a>

###### Example 10.1.19 — comparing method of moments and MLE via ARE
<sub>Ví dụ 10.1.19 — so sánh phương pháp mômen và MLE qua ARE</sub>

<p align="center"><kbd><img src="assets/qv079363zf8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/917jged40as.png" width="80%"></kbd></p>

> [!NOTE]
> Quay lại ví dụ này sau, nhưng đại ý là minh họa rằng, đôi khi việc chịu khó tính mle là đáng, vì các estimator khác dễ tính toán hơn như method of moment ở đây ko tốt bằng.
>
>
>
>  Nhớ lại ARE(Vn, Wn) = Avar(Wn) / Avar(Vn) là tỉ số của Avar của estimator này với estimator kia. Với MLE, là cái có tính chất hiểu quả tiệm cận, có Avar đạt CRLB, thì tỉ số AVar của estimatorkhac1 so với Avar của MLE estimator  luôn ≥ 1. Và đồ thị cho thấy điều này.

**🔗 See also:** [Definition 10.1.16 — definition and role in comparing estimators](#node-2y7vyqf)

<br>

<a id="node-gumecun"></a>

###### Bootstrap — core idea of resampling with replacement
<sub>Bootstrap — Ý tưởng cốt lõi của việc lấy lại mẫu có hoàn lại</sub>

<p align="center"><kbd><img src="assets/pjzm3ffj69.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này sẽ giới thiệu về **Bootstrap Standard Error**:
>
>
>
> Đại ý là vầy: Bootstrap dựa trên một ý tưởng là: Trong statistic, ta tìm cách hiểu về một population distribution dựa trên việc lấy mẫu (sample).
>
>
>
> Thế thì, vì sample sẽ đại diện cho population, nên nếu ta có thể tìm thấy các đặc điểm tương tự giữa nhiều sample, thì nó sẽ giúp ta inference về đặc điểm của population.
>
>
>
> Và để có nhiều sample phục vụ cho việc tìm ra những đặc điểm tương tự, người ta sẽ làm động tác là take các **resample** (tạm hiểu là **lấy mẫu từ mẫu ban đầu**) theo lối **sampling with replacement**.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú đã nắm bắt rất tốt ý tưởng cốt lõi của Bootstrap, từ việc sử dụng mẫu để hiểu quần thể cho đến quá trình resample với việc bổ sung chi tiết 'sampling with replacement' rất giá trị. Tuy nhiên, ghi chú có thể hoàn thiện hơn nếu đề cập rõ ràng hơn về mục đích chính của Bootstrap là một phương pháp thay thế để tính toán sai số chuẩn.

**🔗 See also:** [Example 1.2.20 — problem setup and possible sample averages](./124_enumerating_outcome.md#node-pl75v3r)

<br>

<a id="node-f5aaasl"></a>

###### Example 10.1.20 — counting resample outcomes for {2, 4, 9, 12}
<sub>Ví dụ 10.1.20 — đếm số mẫu tái chọn cho tập {2, 4, 9, 12}</sub>

<p align="center"><kbd><img src="assets/0tths2o6fcvl.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, sau khi đã ôn lại 1.2.20, mình có thể tóm tắt lại bối cảnh của phần này như sau:
>
>
>
> Bài toán là, ta có tập 4 con số {2,4,9,12} và thực hiện việc lấy mẫu 4 số theo lối có hoàn lại (with replacement) từ 4 con số này, và tính trung bình, gán cho X. Câu hỏi đặt ra là X có bao nhiêu possible value, và pmf tương ứng là bao nhiêu.
>
>
>
> Thế thì việc trả lời câu hỏi thứ nhất, trở thành bài toán đếm số possible outcome khi sampling with replacement 4 lần từ 4 con số trên, và ta không care thứ tự, ví dụ coi (2,4,4,9) cũng giống (2,9,4,4). Và bài toán này khớp với frame của bài toán khái quát là: Có n item khác nhau 1,2,...n, bốc r lần theo lối sampling có hoàn lại, thì có bao nhiêu possible outcome khác nhau trong đó ta không care thứ tự. Và công thức cho kết quả sẽ là (n + r - 1 choose r)
>
>
>
> Còn để trả lời cho câu hỏi sau: pmf là bao nhiêu, tức là tính xác suất của event, ta phải tính theo order sample. mà trong note của phần đó, mình đã thấy rằng, nếu tính theo unordered sample space, kết quả sẽ là xác suất các possible outcome (cũng là giá trị các pmf P(X = xi)) đều là 1/ (n + r - 1 choose r) (và ở đây, với r = n, sẽ là 1 / (n + n - 1 choose r) = 1/(7!/4!3!) = 1/35).
>
>
>
> Kết quả đúng phải là tính theo ordered sample space thì (4,2,4,4) cũng phải khác so với (2,4,4,4), và số possible outcome chính là (4 × 4 × 4 × 4) = 4⁴. Do đó, xác suất của mọi outcome sẽ là 1/4⁴.
>
>
>
> Thế thì: ở đây, ông nói cái ví dụ trên chính là dạng đơn giản của kĩ thuật **bootstrap** - gọi là **non-parametric bootstrap** một kĩ thuật quan trọng trong statistic.
>
>
>
> Và cụ thể là cái mà ta làm (sampling with replacement) 4 item từ set {2,4,9,12} **và tính trung bình** chính là ta đã **resample các possible values của sample mean**.
>
>
>
> Ta thấy như ở trên đã nhắc lại, rằng X sẽ có 35 possible values (cũng là số possible outcome khi xét unorder sample space của thử nghiệm), nhưng mỗi value có xác suất khác nhau (không equally likely, hay nói ở trong sách là không equiprobable, cũng là nghĩa đó).
>
>
>
> Còn 4⁴, số possible outcome khi xét order sample space, thì chúng equally likely và ở đây nói "**có thể đối xử với 4⁴ = 256 possible outcome này như random sample"** ("**can be treat as random sample"**) là sao?
>
>
>
> Có nên hiểu ý của gs Casella là: **TREAT NÓ NHƯ TOÀN BỘ SAMPLE SPACE**, và vì vậy, nó **CŨNG CHÍNH LÀ MỘT RANDOM SAMPLE**.
>
>
>
> Hiểu như vầy: Vì 256 outcomes này là **mọi khả năng có thể có** khi (sampling 4 lần từ 4 numbers {2,4,9,12}), để rồi tạo nên mọi possible value của con số X (trung bình 4 con số kết qủa cuả mỗi outcome). Do đó, cái tập 256 outcome này, chính là một **ORIGINAL SAMPLE SPACE S** (hay Ω) của một experiment.
>
>
>
> Thế thì với **random sample**, hãy nhớ lại định nghĩa của nó: Đó là, ta quan sát một đại lượng ngẫu nhiên nào đó n lần, giá trị mỗi lần sẽ được đại diện bởi một random variable Xi, và việc quan sát sẽ được thực hiện sao cho các random variable X1,...Xn này độc lập (mutually independent) và có cùng distribution (identically distributed).
>
>
>
> Vậy thì, giả sử ta lấy mẫu từ cái original sample space S, với n = 256, thì nếu quan sát thấy X1 = g(s1), X2 = g(s2),...với s1,..s256 là các outcome nói trên, và g(.) là hàm tính trung bình. Thì rõ ràng đây vẫn là một random sample hợp lệ.
>
>
>
> Và do đó, bản thân cái sample space - nói đúng hơn, là tập {g(s1), g(s2),....g(s256)}, hay {g(s): s ∈ S} cũng là một valid observed value của một random sample size n = 256.
>
>
>
> Như vậy ta có thể hiểu đại khái ý của gs khi ông nói có thể coi "4⁴, số possible outcomes" như một random sample là vậy.
>
>
>
> Thế thì vì sao tập 35 unordered outcomes lại không phải là random sample.
>
>
>
> → Có thể trả lời là bởi vì tập này không phải là original sample space, chúng chứa các outcome (gọi là các event cũng được, vì ta nhớ định nghĩa của event chỉ là một tập các outcome trong original sample space) chứa các original (ordered) outcome: Ví dụ ta đã thấy trong (phần 1.2.4 - xem link) {2,4,4,9} sẽ "chứa" / "tương ứng" với 12 ordered original outcome.
>
>
>
> Và như vậy, không thể coi nó là original sample space, thì ko thể coi nó là random sample được, vì với định nghĩa của random sample như nói trên, thì original sample space có thể coi như một version đặc biệt của random sample, khi **có size bằng đúng original sample space size**, và các observed value của các random variable **chứa đủ mọi possible value của original sample space** - đây chẳng phải là một **random sample lí tưởng** sao - khi chắc chắn nó chính là cái có kích thước nhỏ nhất nhưng chứa đủ mọi thông tin của population.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **88/100** · ✓ Move on
>
> Bạn đã tóm tắt và phân tích rất tốt bối cảnh bài toán, sự khác biệt giữa 35 giá trị trung bình phân biệt và 256 mẫu con có thứ tự, cũng như vai trò của tính đồng xác suất. Tuy nhiên, phần diễn giải về "có thể coi như một random sample" cho 256 mẫu con có thể đơn giản hơn, tập trung vào việc mỗi mẫu con có thứ tự đều có xác suất xuất hiện như nhau (1/256), tạo nên một không gian mẫu đồng xác suất.

**🔗 See also:** [Example 1.2.20 — probability calculation via ordered outcomes](./124_enumerating_outcome.md#node-q02rbqh)

<br>

<a id="node-3dm7cfv"></a>

###### Example 10.1.20 — defining bootstrap sample variance
<sub>Ví dụ 10.1.20 — định nghĩa phương sai mẫu bootstrap</sub>

<p align="center"><kbd><img src="assets/rozddooqopg.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì khi đã coi như 256 possible values có được bằng cách xét 256 possible outcomes của thử nghiệm (sampling with replacement 4 số từ tập {2,4,9,12}) là một random sample (dĩ nhiên size 256). Và ta kí hiệu với resample thứ i là x̄\*\_i.
>
>
>
> Như vậy, có thể viết lại tương tự như cách viết thông thường của random sample như sau:
>
>
>
> (kiểu như "ta có random sample size n: X1,..Xn iid có observed value x1,...xn")
>
>
>
> Ta có random sample size n = 256: X̄\*\_1, X̄\*\_2,....,X̄\*\_n, có observed value x̄\*\_1,...x̄\*\_n.
>
>
>
> Và với random sample X1,...Xn, mình đã quen thuộc với việc, ta có thể tính **sample variance**: S² = \[1/(n-1)\] Σi {(Xi - X̄)²})
>
>
>
> Thì ở đây cũng vậy, với random sample X̄\*\_1, X̄\*\_2,...X̄\*\_256, ta có thể tính sample variance
>
>
>
> = \[1/(256 - 1)\] Σi=1:256 {(X̄\*\_i - (X̄\*)bar)²}
>
>
>
> Làm rõ: (Xi - X̄)² với X̄ = Σi Xi, thì sẽ ứng với X̄\*\_i - (X̄\*)bar với (X̄\*)bar = Σi X̄\*\_i
>
>
>
> Và con số 256 ở đây là chính là n^n (vì cái bài toán gốc là sampling with replacement 4 số từ tập có 4 số {2,4,9,12} để rồi order sample space có size 4⁴, thì khái quát là sampling with replacement n số từ tập có n số, thì order sample space có size n^n)
>
>
>
> Như vậy ta hiểu cái công thức Var\*(X̄) = \[1/(n^n - 1)\] Σi=1:n^n {(X̄\*\_i - (X̄\*)bar)²} có bản chất là:
>
>
>
> Sample variance của một random sample size n^n, mà bản thân random sample này, chính là original sample space của thử nghiệm: sampling with replacement n item từ set có n item.
>
>
>
> Như vậy ta có thể tóm tắt lại, như cách để giải thích ngắn gọn lại cái công thức trên là cái quái gì:
>
>
>
> Bài toán lớn đặt ra là: Ta có một sample size n, và muốn estimate Variance của sample mean X̄: Var(X̄), mà trong các phần trước của chương này, ta đã có một số cách tiếp cận.
>
>
>
> Thế thì ở đây Bootstrap cho ta một cách làm như sau:
>
>
>
> Ví dụ, sample size n ban đầu có n giá trị quan sát được x1,...xn. Thì từ đó ta đặt ra một experiment như sau: Sampling with replacement n (items, hay sample) từ sample size n ban đầu.
>
>
>
> Và mỗi một "sample từ sample" như vậy, (mà ta gọi là resample) có n con số, và đem tính trung bình.
>
>
>
> Thế thì, xét cái original sample space của thử nghiệm này, tức là, tập chứa mọi possible outcome, trong đó ta có phân biệt thứ tự các item, sẽ có kích thước là n^n. Và mỗi outcome đều equally likely.
>
>
>
> Như vậy, nếu gọi s_1,...s_n^n là các possible outcome trong original sample space này, thì tập g(s_1), ...g(s_n^n) với hàm g là hàm tính trung bình của n con số của mỗi outcome, ta sẽ có thể coi nó là một random sample size N = n^n - là một random sample X̄\*1, X̄\*2,....X̄\*\_N
>
>
>
> vì sao: Vì nếu ta lấy random sample size m từ original sample space này, thì cơ bản theo định nghĩa, chỉ là ta sẽ sampling từ original sample space này m lần, mỗi lần đại diện bởi một random variable X1,...Xm. Thế thì, nếu ta cho m = N, và X1 = g(s_1), X2 = g(s_2),...XN = g(s_N) thì nó vẫn hoàn toàn hợp lệ là một random sample:
>
>
>
> X1,...XN đều có cùng distribution, do P(X1 = g(s_i)) đều bằng 1/n^n với mọi i. P(X2 = g(s_i)) = 1/n^n với mọi i. Nên X1,...XN đều có cùng distributionn là discrete uniform P(X = g(s_i)) = 1/n^n với mọi i từ 1,2....n^n.
>
>
>
> Và ta kí hiệu random sample này là X̄\*\_1, X̄\*\_2,....X̄\*\_N. Từ đó có thể dùng công thức để tính sample variance. Mà sample variance là một estimator cho variance của population, mà với population này, lại là population / sample space của các sample mean (X̄\*\_1, X̄\*\_2,....). Như vậy, ta sẽ có thể dùng nó để có estimate cho variance của sample mean, thông qua phương pháp bootstrap: Var\*(X̄)
>
>
>
> Nếu ta xét unordered sample space, ví dụ {w_1, w_2,...w_K} nơi các outcome không equally likely thì bản thân nó không thể được coi là random sample theo nghĩa sau đây: 
>
> Ví dụ nếu ta coi như X1,...XK có các observed value là g(w_1),....g(w_K) thì 
>
>
>
> P(X1 = g(w_i)) = P(w_i)  với i = 1,2,...K
>
>
>
> P(X2 = g(w_i)) = P(w_i) với i = 1,2,...K. 
>
>
>
> ...
>
>
>
> Như vậy thì X1,X2,...XK cũng có chung distribution (distribution này không phải là uniform discrete thôi)
>
>
>
> Có điều khi mình cho rằng X1,X2,....XK mang observed value là g(w_1), g(w_2),..., g(w_K) thì sẽ xảy ra vấn đề:
>
>
>
> Nó không phản ánh đúng phân phối xác suất thực tế của sample space. Nói rõ hơn, ta sẽ liên hệ lại order sample space.
>
>
>
> Vì 256 outcome của order sample space có xác suất như nhau, nên bộ observed value X1 = g(s_1), X2 = g(s_2),....X256 = g(s_256) hoàn toàn có thể xảy ra. (Dĩ nhiên, X1, X2,...X256 là các random variable, nên mỗi thằng có thể có 256 possible values, nhưng vì 256 possible values này các xác suất như nhau, nên việc một bộ observed value là (g(s_1), g(s_2),....g(s_N)) là hoàn toàn bình thường. Và bộ giá trị quan sát này, trong đó mỗi possible value g(s_i) đều xuất hiện 1 lần, phản ánh được đặc điểm của phân phối gốc của order sample space - là discrete uniform.
>
>
>
> Trong khi đó, với unorder sample space, 35 possible outcome w_1,...w_35 này lại có xác suất RẤT KHÁC NHAU. Thành ra, tuy rằng khi xét một bộ random variable X1,X2,...X35, trong đó X1, X2,...độc lập, và P(X1 = g(w_i)) cũng bằng P(X2 = g(w_i)) = ...P(XK = g(w_i)) và đều bằng xác suất xảy ra của outcome w_i, tức là X1,...XK cũng cùng distribution, do đó X1,...XK vẫn là một random sample. Tuy nhiên, nếu mình xét một bộ observed value là X1 = g(w_1), X2 = g(w_2), ...XK = g(w_K) thì ta lại đang tạo ra một bộ observed value KHÔNG PHẢN ÁNH ĐÚNG PHÂN PHỐI XÁC SUẤT CỦA CÁC OUTCOME TRONG UNORDER SAMPLE SPACE. Vì với bộ observed value này, mỗi possible value lại xuất hiện một lần, đều nhau, trong khi xác suất của chúng trong sample space gốc là khác nhau.
>
>
>
> Tóm lại, phải hiểu ý nghĩa của việc nói "có thể treat bộ observed value (g(s_1), g(s_2), ...g(s_N)) là một random sample thì ý là, vì bộ giá trị quan sát được này, nó phản ánh được phân phối xác suất của sample space. Còn nếu dùng unordered value thì không.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài giải thích rất sâu sắc và chi tiết về bản chất của công thức ước lượng phương sai bootstrap, đặc biệt là việc làm rõ vì sao tập hợp các giá trị trung bình từ không gian mẫu có thứ tự (n^n resamples) có thể được coi là một mẫu ngẫu nhiên để tính phương sai. Bạn đã đi sâu vào lý thuyết và giải thích rõ ràng các khái niệm phức tạp.

**🔗 See also:** [Theorem 5.2.6 — statement: mean and variance of X̄ and S²](./52_of_random_variables_from_a_random_sample.md#node-411jdqg) · [Definition 5.2.3 — sample mean, variance, and standard deviation](./52_of_random_variables_from_a_random_sample.md#node-8bhfv8j)

<br>

<a id="node-6duo97a"></a>

###### Example 10.1.20 — comparing sample variance S² and bootstrap variance
<sub>Ví dụ 10.1.20 — so sánh phương sai mẫu S² và phương sai bootstrap</sub>

<p align="center"><kbd><img src="assets/h8pcm17myto.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại nhanh, về bootstrap:
>
>
>
> Câu chuyện là, ta có 4 con số {2,4,9,12}. Và muốn tính variance của sample mean Var(X̄).
>
>
>
> Có hai góc nhìn về 4 con số này:
>
>
>
> i) Góc nhìn 1: Có thể hiểu 4 con số này là một observed value của một random sample X1, X2, X3, X4, được sampling từ population distribution. Và như vậy X̄ = Σi Xi có observed value là = (2 + 4 + 9 + 12) / 4 = 27/4 = **6.75**
>
>
>
> Và ta muốn ước lượng variance của X̄: Var(X̄)
>
>
>
> Mà Var(X̄), theo công thức, ta có σ²/n với σ² là phương sai của population, là Var(X1)
>
>
>
> Do không có σ², ta có thể dùng S², sample variance = \[1/(n-1)\] Σi (Xi - X̄)². Nên ở đây với observed value 𝐱 = (2,4,9,12) ta có S²(𝐱) = (1/3) \[(2-6.75)² + (4-6.75)² + (9-6.75)² + (12-6.75)²\] = 20.9167 ⇒ Var(X̄) ≈ S²/n = 20.9167/4 = **5.23**
>
>
>
> Và cái **Var(X̄) nhưng dùng S² để estimate cho σ²** này ta kí hiệu là Var^(X̄): **Var^(X̄)** = 5.23
>
>
>
> ---
>
>
>
> ii) Góc nhìn thứ hai: Coi {2,4,9,12} là một population, gọi là **empirical population**. Có nghĩa là nó là một **sample space** **chứa mọi possible outcome**.
>
>
>
> Và đối với cái empirical population này, người ta mới thực hiện động tác: Sampling with replacement 4 con số - tức là, đây chính là drawing một sample từ population, nhưng vì đây bản thân là một sample trong population gốc, nên ta gọi kết quả drawing này là resample (vẫn có ý nghĩa là một random sample từ empirical distribution).
>
>
>
> Vậy thì, xét cái empirical population này, ta có thể hiểu nó như distribution của một discrete random variable X, có 4 possible value 2, 4, 9, 12, với xác suất pmf bằng nhau, = 1/4.
>
>
>
> Và dựa trên công thức mean và variance ta có thể tính mean và variance của population này:
>
>
>
> Mean của empirical population: EX = Σ{2,4,9,12} xi × P(X=xi) = (1/4) (2 + 4 + 9 + 12) = 27/4 = **6.75**
>
>
>
> Variance của empirical population: VarX = E\[(X-EX)²\] = Σ\_{mọi possible value của X} P(X=x)(x - x̄)²
>
>
>
> = (1/4) \[(2-6.75)² + (4-6.75)² + (9-6.75)² +(12-6.75)²\] = **15.6875**
>
>
>
> Và với cái empirical population này, như đã nói, ta sẽ drawing các resample: sampling with replacement 4 số từ đó. Với mỗi kết quả, ta tính mean (tức là sample mean). Và ý tưởng lớn sẽ là:
>
>
>
> **BOOTSTRAP SẼ CHO PHÉP TA DÙNG VARIANCE CỦA SAMPLE MEAN NÀY** (**VARIANCE CỦA RESAMPLE MEAN**, **HAY CÒN GỌI LÀ** **BOOTSTRAP SAMPLE MEAN** **Var\*(X̄)** để mà **ESTIMATE CHO VARIANCE CỦA CÁI SAMPLE MEAN** của population gốc Var(X̄) (mà trong đó {2,4,9,12} chỉ là một sample).
>
>
>
> Thế thì, áp dụng công thức Variance của bootstrap sample mean Var\*(X̄) = \[bootstrap population variance, chính là **15.6875**\] / \[resample size, = 4, (vì sampling 4 số từ {2,4,9,12}\] (đây chính là công thức σ²/n, theorem chương 5, về mean và variance của X̄ thôi) = **15.6875** / 4 = **3.921875**.
>
>
>
> ---
>
>
>
> Thế thì tiếp theo ta sẽ làm như sau, để cũng ra con số **3.921875**: Và đây mới là phương pháp bootstrap (con số trên chỉ là vì ta đã biết empirical population variance = **15.6875** mà **NGUYÊN NHÂN SÂU XA CŨNG LÀ VÌ TA ĐÃ BIẾT CÔNG THỨC VARIANCE VarX = E(X-EX)²**. Mục đích là ta sẽ thấy cách tính boostrap cũng ra được con số này, để hiểu rằng nó có thể dùng để tính Variance của các đại lượng khác (không phải sample mean, mà là những cái khác). Cách làm ngắn gọn như sau:
>
>
>
> Ta xét tập chứa mọi order outcome của việc bốc có hoàn lại 4 con số từ {2,4,9,12}. Và vì random sampling with replacement, và ta có phân biệt thứ tự tên tập các possible outcome sẽ có cả (2,2,2,2), hoặc (2,4,9,12) hoặc (4,2,12,9). Và số lượng (cũng là kích thước order sample space) sẽ là: 4⁴ (kết quả này ko khó để đếm theo step rule: bước 1 chọn số thứ nhất, có 4 khả năng, bước 2 chọn số thứ hai, cũng có 4 khả năng, ... → có 4⁴ khả năng, và xác suất của mỗi khả năng đều là (1/4)⁴.
>
>
>
> Như vậy, order sample space có 4⁴ = 256 possible outcome với xác suất bằng nhau. gọi chúng là {s1,...sN} với N = 4⁴ (Mà khi khái quát lên, trong random sample có size n (mà trong ví dụ này, là 4 ({2,4,9,12}), thì order sample space sẽ có size N = n^n)
>
>
>
> Và với mỗi outcome (là một bộ 4 số), ta bỏ vào hàm g(s) để tính trung bình 4 số này.
>
>
>
> Như vậy, lập luận mấu chốt là: Vì order sample space, lúc bấy giờ, ta có thể coi như là một population nữa (hồi nãy đã coi {2,4,9,12} là một empirical population, giờ lại coi {g(s1),...g(sN)} là một population, có xác suất bằng nhau.
>
>
>
> Thế thì, tiếp theo, nếu ta tiến hành sampling từ cái population này, ví dụ tạo một random sample size N: X1,...XN. Và thay vì dùng kí hiệu X, ta dùng X̄\*, vì g(s) mang ý nghĩa là trung bình 4 số, trung bình của resample, resample mean. Như vậy ta có random sample size N: X̄\*1, ....X̄\*N, iid, có chung distribution, và dễ thấy đây là discrete uniform, có 256 possible value, pmf bằng nhau và bằng 1/256.
>
>
>
> Và vì population này có distribution discrete uniform, nên khi ta dùng bộ observed value: {X̄\*1 = g(s1), X̄\*2 = g(s2), ..., X̄\*N = g(sN)}, thì nó có thể phản ánh distribution của order sample space.
>
>
>
> Và vì vậy, người ta mới nói, có thể đối xử với bộ observed value này {g(s1), g(s2),...g(sN)} như một random sample.
>
>
>
> Và ta sẽ dùng công thức của sample variance của random sample này:
>
>
>
> Trước tiên tính mean của sample này: (1/N) (X̄\*1 + X̄\*2 + ..X̄\*N), và ta kí hiệu là (X̄\*)bar (là cái x\* có 2 gạch trên đầu trong sách)
>
>
>
> 1/(N-1) Σi=1:N \[X̄\*i - (X̄\*)bar\]²
>
>
>
> Và đây, đây chính là công thức tính VARIANCE CỦA SAMPLE MEAN THEO BOOTSTRAP, GỌI LÀ BOOTSTRAP VARIANCE CỦA SAMPLE MEAN. Và theo gs, nếu ta thế kết quả vào: Cho i lần lượt bằng 1, 2, ...256. \]
>
>
>
> Sau tính x̄\*i = g(si). Rồi tính (x̄\*)bar, và thế vào công thức trên ta sẽ ra kết quả là:
>
>
>
> (x̄\*)bar = **6.75**
>
>
>
> Var\*(X̄) = **3.94**
>
>
>
> VÀ Ý QUAN TRỌNG TÁC GIẢ MUỐN NÓI
>
>
>
> Bootstrap sample mean (X̄\*)bar (**6.75)**
>
>
>
> BẰNG Y CHANG
>
>
>
> Mean của empirical population (**6.75)**
>
>
>
> Và:
>
>
>
> Bootstrap variance của sample mean Var\*(X̄) = **3.94**
>
>
>
> GẦN NHƯ BẰNG
>
>
>
> Variance của bootstrap sample mean Var\*(X̄) **3.921875**.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài viết này rất chi tiết và chính xác trong việc giải thích phương pháp bootstrap, đặc biệt là cách tính toán mean và variance của bootstrap sample. Các giá trị số liệu trong bài khớp hoàn toàn với ví dụ được cung cấp, thể hiện sự hiểu biết sâu sắc. Để hoàn hảo hơn, có thể cân nhắc cô đọng một số đoạn giải thích để bài viết mạch lạc và dễ tiếp thu hơn.

<br>

<a id="node-uvh5j60"></a>

###### Example 10.1.20 — clarifying the goal of bootstrap variance
<sub>Ví dụ 10.1.20 — làm rõ mục tiêu của phương sai bootstrap</sub>

<p align="center"><kbd><img src="assets/84vigtv9ler.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì, trong note vừa rồi ta đã hiểu bootstrap giúp mang đến một phương pháp để estimate variance của sample mean.
>
>
>
> Cần phải nhắc lại lần nữa để làm rõ mục đích của bootstrap:
>
>
>
>  Giả sử ta có một observed value của một random sample draw từ một population P nào đó, mang giá trị {2,4,9,12}. Dĩ nhiên, nếu gọi X̄ là sample mean của sample size 4, thì (2+4+9+12)/4 chính là một observed value của cái statistic X̄ này. Thế thì mong muốn cuối cùng là, ta muốn estimate Var(X̄).
>
>
>
> Rồi, thế thì ta mới nhớ đến việc đã học một điểm kiến thức ở chap 5 (theorem 5.2.4 xem link), đã chứng minh rằng Var(X̄) = σ²/n, tức population variance / n. Nhưng dĩ nhiên là ta làm gì biết population variance để mà tính theo công thức này.
>
>
>
> Rồi, nếu có σ² thì ta sẽ có Var(X̄) chính xác. Thì nay không có, ta có thể dùng sample variance S², thì ta sẽ có estimate cho Var(X̄): Var^(X̄) = S² / n. Với S² = (1/(n-1)) Σi (Xi - X̄)².
>
>
>
> Tiếp, ta sẽ tiếp cận theo một hướng khác: Đó là, ta coi {2,4,9,12} là một empirical population. Có nghĩa là, nó là một sample space, chứ các possible outcome là 2,4,9,12. Giống như, ta có một thử nghiệm nào đó, ví dụ đó lường giá trị của X, và kết quả là X có 4 possible value là 2,4,9,12 với xác suất bằng nhau = 1/4. Khi đó, population này có mean là EX, đương nhiên theo định nghĩa của mean, = Σ{xi = 2,4,9,12} P(X=xi) × xi, và tương tự, có thể tính variance của X, tức variance của empirical population này.
>
>
>
> Thế thì, khi đó, câu chuyện là: Người ta sampling từ cái empirical population này, gọi là resample, có size 4. Ví dụ gọi là X'1, X'2, X'3, X'4. Và tính sample mean: (Σi X'i)/4, kí hiệu là X̄\*. Và ta mới xét cái Variance của cái "sample mean từ empirical distribution này": Var(X̄\*). Thì bởi vì với cái empirical population này, ta biết variance của nó, nên có thể tính chính xác Var(X̄\*) = \[variance của empirical population\] / n = Var(X'1) / 4.
>
>
>
> Và câu chuyện là, người ta sẽ lấy cái Var(X\*bar) = Var(X'1) / 4 ĐỂ MÀ ESTIMATE CHO Var(X̄) (**1**) ở trên. Nói cách khác: Người ta dùng phương sai của sample mean (trong đó sample được sampling từ empirical population {2,4,9,12}) để mà estiamte cho phương sai của sample mean (trong đó, {2,4,9,12} là một observed value của cái sample sampling từ distribution gốc P nào đó)
>
>
>
>  Và như vậy, đến đây ta có 2 cách để estimate Var(X̄) (phương sai của sample mean của sample sampling từ population P):
>
>
>
> i) Dùng S²/n =S²/4, và ta tính ra là **5.23**
>
>
>
> ii) Dùng Var(X̄\*) = **3.921875**.
>
>
>
>  Thế thì, vấn đề là, để ra con số 3.92, trong đó ta coi {2,4,9,12} là một empirical population, rồi xét sample mean của sample drawing từ population này, và từ đó dùng công thức chính xác Var(X̄) = σ²/n trong đó ta có σ² rồi (chỉ việc tính cái variance của cái empirical distribution này), thì mấu chốt là: TA ĐÃ CÓ CÔNG THỨC CỦA Var(X̄) = σ² / n.
>
>
>
> Chứ **nếu như, ta muốn estimate không phải là variance của sample mean, mà là variance của một estimator nào đó khác**, thì **LÀM GÌ CÓ CÔNG THỨC** tính như Var(X̄) = σ² / n. Ví dụ, estimator là sample median, thì làm gì có công thức của Var(sample median) = một hàm gì gì đó của population variance / hay population mean, để mà tính.
>
>
>
> Từ đó, ta mới thấy vai trò của bootstrap: Đó là, bằng cách xét một population khác: chứa mọi possible outcome khi sampling with replacement 4 số từ cái empirical distribution (gọi là order sample space), và theo cách tính đã biết, ta có thể tính ra con số **3.94** rất gần với 3.92187 (và con số này, bản chất chính là sample variance của random sample (X̄\*1 = g(s1), X̄\*2 = g(s2), ...X̄\*N = g(sN)) với g(s) là hàm tính trung bình của cái kết quả sampling with replacement 4 số từ {2,4,9,12})
>
>
>
> Và như vậy, gs muốn nói rằng: **À, CÓ THỂ THẤY, BOOTSTRAP CÓ THỂ GIÚP TÍNH RA CON SỐ 3.92187, LÀ ESTIMATE VARIANCE CỦA SAMPLE MEAN** (nói ở ý (**1**) ở trên). VÀ NÓ CŨNG **CÓ THỂ DÙNG ĐỂ ESTIMATE VARIANCE CỦA CÁC LỌAI ESTIMATOR KHÁC NỮA**
>
>
>
>  (Ở đây mình biết thêm rằng variance của sample mean, khi lấy căn bậc hai, chính là **standard deviation của sample mean**, và cái này gọi là **STANDARD ERROR**: √Var(X̄). Mà trong trường hợp này gs nói là ta dùng bootstrap để tính nhưng thật ra đây là cái ta không cần (vì vốn dĩ chỉ cần dùng hai công thức i) và ii)) ở trên là đủ rồi. Nhưng mục đích, như đã nói, là để giới thiệu khả năng của Bootstrap.
>
>
>
> Như vậy, với một estimator θ^ nào đó, và ta muốn estiamte Variance của nó, ta cũng sẽ làm như vậy:
>
>
>
> Đầu tiên, nhớ lại rằng, X̄, sample mean cũng chỉ là một cái function áp lên các random variable của sample. Với X̄ thì thật ra ta có thể viết là X̄(𝐗) = X̄(X1,...Xn) = (X1+...Xn)/n.
>
>
>
> Vậy thì một estimator θ^ nào đó thì bản chất cũng chỉ là cái hàm nào đó θ^(𝐗).
>
>
>
> Thế thì ta sẽ đi lại phương pháp bootstrap và tính Var(θ^) như sau:
>
>
>
> i) Như đã nói, điểm khởi đầu là ta xét order sample space chứa mọi outcome khi sampling with replacement 4 số từ {2,4,9,12}. Nó sẽ chứa 4⁴ = 256 possible outcome s1,...s256. Và map mỗi outcome với một giá trị nào đó bởi hàm θ^, ta sẽ có 256 possible value {θ^(s1),...θ^(s256)}
>
> Và, như đã hiểu, các outcome s1,..s256 đều equally likely, giúp cho {θ^(s1),...θ^(s256)} có thể được treat như một bộ observed value của random sample size 256, sampling từ cái order sample space này
>
>
>
> Và ta mới dùng công thức sample variance áp lên observed value của random sample:
>
>
>
> Var(θ^) = θ^(s1), θ^(s2), ...θ^(s256):
>
>
>
> Thay kí hiệu: θ^\*i = θ^(si)
>
>
>
> Var\*(θ^) = (1/256-1) Σi (θ^\*i - θ^\*\_bar)²,
>
>
>
> với 256 chính là n^n.
>
>
>
> θ^\*\_bar = Σi (θ^\*i) / 256.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bạn đã giải thích rất chi tiết và dễ hiểu về phương pháp bootstrap, đặc biệt là việc làm rõ ưu điểm thực sự của nó khi áp dụng cho các ước lượng tổng quát. Việc sử dụng ví dụ số học cụ thể giúp minh họa các khái niệm một cách xuất sắc, và công thức bootstrap variance được trình bày rất chính xác.

**🔗 See also:** [Theorem 5.2.4 — proof: sample mean minimizes squared deviations](./52_of_random_variables_from_a_random_sample.md#node-jhe69j5)

<br>

<a id="node-1gfsb6x"></a>

###### Example 10.1.20 — active recall of the bootstrap framework
<sub>Ví dụ 10.1.20 — ôn tập chủ động khung phương pháp bootstrap</sub>

<p align="center"><kbd><img src="assets/jlmeoqita8.png" width="80%"></kbd></p>

> [!NOTE]
> Active recall về Bootstrap method:
>
>
>
>  Bài toán đặt ra là: Ta có một bộ 4 con số: {2,4,9,12}. Có thể coi như là một observed value của một random sample size n = 4, sampling từ một distribution P gốc nào đó có. Nói cách khác, ta có một random sample 𝐗 = (X1,X2,X3,X4) với observed value là x1 = 2, x2 = 4, x3 = 9, x4 = 12.
>
> Và bài toán đặt ra là estimate Var(X̄).
>
>
>
> Dĩ nhiên, X̄, là một hàm của sample: X̄(𝐗) = Σi=1:n Xi. Nó cũng là một statistic, một random variable. Và x̄ = (2 + 4 + 9 + 12)/4 = 6.75 chính là một observed value của nó.
>
>
>
> Thế thì, với X̄, đây là một statistic đặc biệt quan trọng, nên nó có công thức để tính ra phương sai chính xác rồi:
>
>
>
> Var(X̄) = Var(Xi) / n. Tức là, population variance σ² chia sample size (ở đây chính là n, = 4).
>
>
>
> Dĩ nhiên, nếu ta đã biết distribution của X1,X2,X3,X4, ví dụ như biết chúng là \~ n(0, 10) thì ta cũng có ngay variance của X̄ = 10/4 = 2.5
>
>
>
> Vấn đề là, giả sử ta không biết population variance thì sao?
>
>
>
> Câu trả lời là, ta có thể dùng (observed value của) sample variance để thay chỗ của population variance, từ đó, thay vì ta có công thức chính xác Var(X̄) = σ² / n, ta có công thức ước lượng: Var(X̄) ≈ s²/n. Và với observed value của sample, thì ta có observed value của S²: s² = \[1/(n-1)\] Σi=1:n (xi - x̄)². Thế giá trị vào ta tính ra con số **5.23**, là ước lượng của X̄ variance.
>
>
>
> Var(X̄) = σ²/n ≈ Var^(X̄) = s²/n = **5.23** (chú ý kí hiệu Var^, var có mũ, thể hiện đây là giá trị estimate cho Var(X̄) chính xác)
>
>
>
> Đó là cách thứ nhất: Dùng sample mean thế chỗ cho population mean trong công thức chính xác của Var(X̄).
>
>
>
> ---
>
>
>
> Cách thứ hai: Ta sẽ coi như population gốc là một uniform discrete và {2, 4, 9, 12} chính là 4 possible value. Tức là distribution gốc có dạng discrete với P(X=2) = P(X=4) = P(X=9) = P(X=12) = 1/4. Thế thì vì 4 possible value đều có xác suất xảy ra bằng nhau, nên ta nói rằng: Có thể coi bộ 4 số {2,4,9,12} là một observed value của một random sample size 4. Lí do nói vậy là vì phân phối gốc cho phép các possible value xuất hiện với xác suất bằng nhau nên hoàn toàn hợp lệ nếu như ta có một bộ quan sát chứa cả 4 số này. (để thấy rõ hơn, ta có thể giả sử phân phối gốc của discrete variable Y có 3 possible value {1,3,4} là f(1) = f(3) = 0.5, f(4) = 0. Thì sẽ không thể cho rằng {1,3,4} là một observed value của random sample size 3 sampling từ distribution fY được, vì không thể xảy ra observed value như vậy)
>
>
>
> Rồi, thế thì với cơ sở là ta cho rằng population gốc là discrete có 4 possible value equally likely và một observed value của sample size 4: x1, x2, x3, x4) = (2, 4, 9, 12). Thì observed value của sample mean cũng là x̄ = (2 + 4 + 9 + 12)/4 = 6.75
>
>
>
> (y như lúc nãy, chỉ khác là ở đây ta đang giả định distribution gốc là discrete uniform với 4 possible value)
>
>
>
> Để tính variance của X̄., thì tới đây sẽ khác với lúc nãy:
>
>
>
> Nhắc lại lúc nãy: Khi vẫn chỉ dùng đúng bản chất, là coi {2,4,9,12} là một observed value của random sample size 4 sampling từ distribution gốc, và ta không biết population gốc là gì cả.
>
>
>
> Khi đó ta thay sample variance s² vào thế chỗ của population variance σ² để có ước lượng cho Var(X̄) = σ²/n ≈ Var^(X̄) = s²/n = **5.23**
>
>
>
> Còn bây giờ, khi ta đã giả định population gốc là X \~ discrete uniform với 4 possible value equally likely {2, 4, 9, 12} rồi thì ta sẽ có population mean và population variance chính xác:
>
>
>
> EX = Σ{x=2,4,9,12} xP(X=x) = Σ{x=2,4,9,12} x (1/4) = 6.75
>
>
>
> σ² = E\[(X - EX)²\] = (LOTUS) = Σ{x=2,4,9,12} (x - 6.75)² P(X = x)
>
>
>
> = Σ{x=2,4,9,12} (x - 6.75)² (1/4)
>
>
>
> = 15.6875
>
>
>
> Và với việc có population variance (dù là population variance pha ke - vì ta đã giả định nó là discrete uniform), ta sẽ tính Var(X̄) theo công thức "chính xác" = 15.6875/n = 15.6875/4 = 3.921875
>
>
>
> (dù nói là công thức "chính xác" nhưng dĩ nhiên đây cũng chỉ là estimate cho giá trị thật variance của X̄, vì ta đã giáng cấp population gốc thành discrete uniform)
>
>
>
> Như vậy, ta có cách estimate thứ hai của Var(X̄): Cũng kí hiệu Var^
>
>
>
> Var^(X̄) = **3.92**
>
>
>
> (Var^(X̄) của cách 1 là **5.23)**
>
>
>
> ---
>
>
>
> Thế thì, bootstrap cho ta một cách tính khác: Ý tưởng chính là vầy: Với 4 số {2, 4, 9, 12}. Sampling with replacement 4 số. Số possible outcome (có phân biệt thứ tự) dễ thấy có thể tính theo step rule: Chọn số thứ 1 có 4 khả năng, chọn số thứ 2 có 4 khả năng,.. → 4 × 4 × 4 × 4 = 4⁴. Gọi ordered sample space là {s1,....sN}, N = 4⁴. Và si đều có xác suất bằng nhau. Gọi x̄\*(s) là hàm phụt ra con số trung bình. Thì x̄\*1 = x̄\*(s1), x̄\*2 = x̄\*(2), ...,x̄\*256 = x̄\*(s256) sẽ chính là 256 possible value của random variable X̄\*, có distribution uniform discrete.
>
>
>
> Và vì distribution của X̄ là discrete uniform nên ta có thể được phép coi 𝐱 = x̄\*1,....x̄\*N là một observed value của random sample sampling từ distribution của X̄\*. Điều này giống như, X có 3 possible value 1,2,3 có xác suất bằng nhau, nên 𝐱 = (x1 = 1, x2 = 2, x3 = 3) có thể valid là một random sample bởi trong đó mỗi giá trị khả dĩ đều xuất hiện một lần. Mặt khác, nếu X có 3 possible value 1,2,3 với xác suất là P(X=1) = P(X=2) = 0.5, và P(X=3) = 0 thì bộ 3 giá trị cụ thể (1,2,3) không thể được xem là obsrevation của một random sample được, vì lí do là nó không phản ánh đúng phân phối thực khi xuất hiện con số 3 trong khi phân phối thực P(X = 3) = 0.
>
>
>
> Và vì coi như ta có một observed value của random sample 𝐗: 𝐱 = (x̄\*1, ....x̄\*N). Nên ta có thể dùng công thức sample variance S²: = 1/(256 - 1) Σi=1:N \[x̄\*i - (x̄\*)bar\]². Và ta sẽ lấy giá trị này để estimate cho variance của sample mean Var(X̄), kí hiệu là Var(X̄)\*
>
>
>
> Và theo công thức này, kết quả ra được là: Var(X̄)\* = **3.94**
>
>
>
> Kết quả này rất sát với approach #2.
>
>
>
> Khiến cho ta có thể áp dụng nó để tính Variance của các statistic (estimator khác):
>
>
>
> Sở dĩ ta có thể theo approach #2 là vì ta đang tính variance của X̄ (estimator của true mean), và cái statistic này thì có công thức chính xác: \[population variance\] / n.
>
>
>
> Nhưng nếu ta muốn estimate variance của một statistic khác, W(𝐗), là estimator của population parameter khác (ví dụ như population odd ratio, median) ...thì nhưng cái này chúng không có công thức tính từ population paramter như cách mà Var(X̄) = population variance / n có. Khi đó, ta không thể có approach 2 được, và dễ thấy, cũng không có approach 1 luôn (vì bản chất approach 1 vẫn chỉ là dùng sample mean variance thay cho population variance để thành công thức ước lượng)
>
>
>
> Còn bootstrap, thì lại luôn cho phép làm được. Thành ra ta có thể dùng bootstrap để estimate variance của các estimator bất kì.
>
>
>
> ---
>
>
>
> Và với chừng đó recall, ta quay lại screenshot này, ví dụ như ở đây, ta cần estimate variance của statistic sau đây: W(𝐗) = p^(1-p^) với p^ là cũng là X̄ (vì p^ ở đây là MLE estimator của Binomial(n, p), mà ta đã chứng minh, chính là X̄). Nên estimator W(𝐗) này, có thể nhìn nhận, là một hàm của X̄, dĩ nhiên, X̄, hay hàm của X̄ thì cũng đều là statistic hết.
>
>
>
> Thế thì, giá mà có công thức chính xác nào của Var(p^(1-p^)), ví dụ như = hàm g(p) nào đó chẳng hạn. Khi đó, ta có thể theo approach 1, 2: 
>
>
>
> Ví dụ approach 1: Không có p, ta dùng p^ thay vào, để từ công thức chính xác = g(p), ta có công thức ước lượng: = g(p^).
>
>
>
> Hoặc approach 2: Ta cũng coi distribution là uniform discrete, có các observed value chính là các possible value, với equally likely. Từ đó tính ra population mean p  và thế vào g(p).
>
>
>
> Nhưng thực tế thì không có hàm g(p) nào cả. Và bootstrap sẽ giải cứu:
>
>
>
> ---
>
>
>
> Cũng làm y như với x̄:
>
>
>
> Giả sử n observed value (như {2,4,9,12}) là x1,x2....xn.
>
>
>
> Theo quy trình: sampling n item with replacement, ta sẽ có n^n ordered possible value: s1,....sN, mỗi cái đều có xác suất bằng nhau = 1/N
>
>
>
> Gọi hàm x̄\*(s) = lấy trung bình mấy số của một outcome s. Thì ta sẽ có {x̄\*(s1),...x̄\*(sN)} là n^n possible value của một uniform discrete random variable X̄\*. 
>
>
>
> Và do xác suất các possible value đều bằng nhau, nên ta có thể coi bộ số {x̄\*1 = x̄\*(s1),..., x̄\*N = x̄\*(sN)} là một observed value của một random sample sampling từ empirical distribution của X̄\* này.
>
>
>
> Có nghĩa là coi như ta có một X̄ \~ empirical distribution uniform discrete có n^n possible value equally likely. Và random sample có observed value là x̄\*1, ...x̄\*N. 
>
>
>
> Nên sample variance = \[1/(n^n - 1)\] Σi=1:n^n \[x̄\*j - (x̄\*)bar\]²
>
>
>
> ---
>
>
>
> Vậy thì ở đây tương tự:
>
>
>
> Giả sử n observed value (như {2,4,9,12}) là x1,x2....xn.
>
>
>
> Theo quy trình: sampling n item with replacement, ta sẽ có n^n ordered possible value: s1,....sN, mỗi cái đều có xác suất bằng nhau = 1/N
>
>
>
> Đặt hàm w\*(.) = \[p^(1-p^)\]\*(.) là hàm nhận cái bộ số của một outcome, và đi tính trung bình, rồi tính 1 - trung bình, rồi nhân lại với nhau.
>
>
>
> (đây là chỗ cực dễ lú: Nhờ học qua Stat110 mình để hiểu bản chất nên mới không lú chỗ này: ở đây ta treat \[p^(1-p^)\]\*() như tên hàm, y như x̄\*(.) ở trên vậy. 
>
>
>
> x̄\*(s): nhận vào s, là một dãy số, phụt ra số trung bình
>
>
>
> \[p^(1-p^)\]\*(s) : nhận vào s, là một dãy số: đi tính trung bình nhân với (1 - trung bình)
>
>
>
> Như vậy với n^n equally likely possible outcome s1,...sN ta có n^n possible values của một uniform discrete random variable W = \[p^(1-p^)\].
>
>
>
> Tương tự, vì equally likely, nên ta coi {w1 = \[p^(1-p^)\](s1), ...wN = \[p^(1-p^)\](sN)} là một observed value của một random sample sampling từ empirical distribution của W.
>
>
>
> Nên theo công thức sample variance:
>
>
>
> sample variance của W = \[1/(n^n-1)\] Σi=1:n^n (w\*j - w\*bar)²
>
>
>
> Và nếu ta dùng \[p^(1-p^)\] làm cái tên của statitisc W luôn thì nó sẽ đẻ ra cái công thức kinh dị trong sách:
>
>
>
> sample variance của \[p^(1-p^)\], và ta định nghĩa cái này là bootstrap variance: 
>
>
>
> Var\*(\[p^(1-p^)\]:
>
>
>
> = \[1/(n^n-1)\] Σi=1: n^n (\[p^(1-p^)\]\*j - \[p^(1-p^)\]\*bar)²

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu biết rất sâu sắc và trực quan về bản chất của Bootstrap cũng như nguồn gốc công thức Var* trong ảnh. Có một vài chỗ nhầm thuật ngữ/công thức nhỏ nhưng không ảnh hưởng đến mô hình tư duy cốt lõi.
>
> **🟡 Minor issues**
>
> **1.** *"X̄(𝐗) = Σi=1:n Xi"*
>
> Lỗi gõ thiếu chia cho n: công thức đúng của sample mean là X̄ = (1/n) Σ Xi.
>
> **2.** *"Đó là cách thứ nhất: Dùng sample mean thế chỗ cho population mean trong công thức chính xác của Var(X̄)."*
>
> Nói nhầm thuật ngữ: ở Cách 1 bạn đang dùng sample variance (s^2) thế chỗ cho population variance (σ^2), chứ không phải mean.
>
> **3.** *"x̄*1 = x̄*(s1), x̄*2 = x̄*(2), ...,x̄*256 = x̄*(s256) sẽ chính là 256 possible value của random variable X̄*, có distribution uniform discrete."*
>
> Không chính xác về mặt phân phối: 256 cấu hình mẫu s_i là đồng khả dĩ (xác suất 1/256), nhưng giá trị của thống kê X̄*(s_i) không có phân phối rời rạc đều vì nhiều cấu hình mẫu khác nhau có thể cho ra cùng một giá trị trung bình (phân phối của X̄* thực chất có xu hướng hội tụ về chuẩn theo CLT).
>
> **4.** *"Nhưng thực tế thì không có hàm g(p) nào cả."*
>
> Với riêng thống kê p_hat(1 - p_hat) của Binomial, hàm chính xác g(p) thực ra tồn tại vì ta có thể tính chính xác qua các moment bậc 1 đến bậc 4 của phân phối nhị thức, chỉ là biểu thức đại số rất cồng kềnh. Tuy nhiên, nhận xét này hoàn toàn đúng với các thống kê phức tạp nói chung (như median, trimmed mean).
>
>
> **✓ Strengths**
> - Giải mã xuất sắc ý nghĩa của ký hiệu [p^(1-p^)]* như một hàm tính toán trên từng bootstrap sample.
> - Liên hệ và giải thích được sự tương đồng toán học giữa phân phối thực nghiệm (empirical distribution) và toàn bộ n^n mẫu bootstrap có hoàn lại.
> - Nhận diện chính xác tại sao công thức trong sách lại chia cho (n^n - 1) thay vì n^n (áp dụng công thức sample variance trên n^n giá trị bootstrap).
>
> **💡 Deeper notes**
> - Công thức trong sách liệt kê toàn bộ n^n khả năng được gọi là 'Ideal/Exact Bootstrap'. Trên thực tế khi n lớn, n^n bùng nổ tổ hợp nên người ta thường xấp xỉ tổng này bằng Monte Carlo simulation (rút ngẫu nhiên B mẫu, ví dụ B = 1000, và chia cho B - 1).

<br>

<a id="node-z5s820i"></a>

###### Bootstrap variance — monte Carlo approximation with B resamples
<sub>Phương sai bootstrap — xấp xỉ Monte Carlo với B lần tái lấy mẫu</sub>

<p align="center"><kbd><img src="assets/2qw9scvza7a.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, có một vấn đề trong công thức vừa rồi, đó là N = n^n, tức số possible outcome trong ordered sample space, thật ra sẽ là con số rất lớn nếu n lớn. Do đó, không nhất thiết cứ phải theo quy trình (ôn lại nhanh như sau):
>
>
>
> có một sample size n (tức observed value của random sample size n): 𝐱 = x1,...xn. 
>
>
>
> rồi xét s1,...sN với N = n^n là mọi possible outcome khi sampling with distribution n con số từ {x1,...xn}. 
>
>
>
> rồi đặt hàm θ^(s) để có θ^\*1 = θ^(s1), ..θ^\*2 = θ^(s2),....θ^\*N = θ^(sN)
>
>
>
> và vì s1,...sN equally likely nên ta coi θ^\*1,...θ^\*N là N possible value của θ^ có distribution là uniform discrete. Và từ đó có thể coi {θ^\*1,..θ^\*N} là một sample từ distribution này. Và nhờ vậy ta có thể dùng công thức sample variance S² để tính sample variance của cái estimator θ^ có distribution uniform discrete nói trên. Và đây là cái ta gọi là bootstrap variance:
>
>
>
> Var\*(θ^) = (1/N-1) Σj=1:N  \[θ^\*j - (θ^\*)bar\]².
>
>
>
> ---
>
>
>
> Vậy thì, không cần xét N, mà chỉ xét B. Có nghĩa là không cần xét bộ số {θ\*1,...θ\*N} và xem nó như một (observed value của một) sample từ phân phối discrete uniform của θ^. Làm vậy là ta đang xét random sample size N. Thay vào đó, ta có thể xét random sample size B = {θ\*1,...θ\*B} (tức là thay vì lấy hết {θ\*1,...θ\*N}, ta chỉ lấy B cái thôi.
>
>
>
> Như vậy cách làm sẽ khác chút xíu: 
>
>
>
> Trước: Liệt kê đủ N = n^n các possible outcome khi sampling with replacement n số từ {x1,...xn}, để có {s1,...sN}. Và tính ra θ^\*1, ...θ^\*N và dùng N con số này để làm một sample.
>
>
>
> Sau: Không cần liệt kê đủ (mà cũng ko làm nổi). Thay vào đó, ta thực hiện việc sampling with replacement n số từ {x1, ...xn} B LẦN. để có s1,...sB. Và từ đó tính θ^\*1,...θ^\*B, và dùng B con số này để làm một sample.
>
>
>
> Như vậy cũng có thể thấy cách sau, chính là, hay y như là việc ta có {s1,...sN} và sampling có hoàn lại B lần từ đó vậy.
>
>
>
> Và tính sample variance trên sample size B này. và dùng nó làm bootstrap variance:
>
>
>
> Var\*(θ^) = (1/B-1) Σj=1:B  \[θ^\*j - (θ^\*)bar\]².

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú của bạn rất chính xác và chi tiết, giải thích rõ ràng sự chuyển đổi từ tính toán bootstrap chính xác (với $N = n^n$) sang phương pháp xấp xỉ thực tế bằng cách chọn $B$ mẫu tái chọn. Để hoàn thiện hơn, bạn có thể nhấn mạnh thêm rằng việc lấy $B$ lần độc lập này chính là phương pháp Monte Carlo để xấp xỉ phân phối bootstrap thực nghiệm.

<br>

<a id="node-fu6c70x"></a>

###### Example 10.1.21 — comparing performance on binomial variance p̂(1 - p̂)
<sub>Ví dụ 10.1.21 — so sánh hiệu quả ước lượng phương sai nhị thức p̂(1 - p̂)</sub>

<p align="center"><kbd><img src="assets/32zq1q91v81.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/84cg34hqnew.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, ở đây tác giả so sánh kết quả giữa các phương pháp khi ta estimate variance của p^(1-p^) theo Delta method và theo bootstrap.
>
>
>
> Nói chung có thể xem kĩ hơn sau. Nhưng đại ý là kết qủa cho thấy Bootstrap cho ra estimate sát với true variance của p^(1-p^) hơn là Delta method, và cụ thể Delta method có xu hướng under-estimate true variance, mà điều này gs cho rằng đừng nên ngạc nhiên vì ta biết Delta method vốn dĩ là dựa trên

<br>

<a id="node-gy8w62g"></a>

###### Parametric bootstrap — methodology using plug-in distribution f(x|θ̂)
<sub>Bootstrap có tham số — phương pháp dùng phân phối thay thế f(x|θ̂)</sub>

<p align="center"><kbd><img src="assets/x0f4ebkkrms.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, một dạng khác, gọi là parameter bootstrap, đại ý như sau:
>
>
>
> Giả sử ta có một sample 𝐗 = X1,...Xn \~ f(x|θ)
>
>
>
> Giả sử tiếp ta có MLE của θ: θ^. 
>
>
>
> Thế thì, để estimate Var(θ^) theo non-parameter bootstrap ta sẽ làm như sau:
>
>
>
> Với obsered value của sample 𝐗: 𝐱 = (x1,..xn). Ta thực hiện sampling with replacement n number, làm vậy B lần, để có s1,..sB. Và tính ra θ^\*1 = θ^(s1), ...θ^\*B = θ^(sB). và dùng nó như một random sample size B của một θ^ \~ discrete uniform. Và dùng công thức sample variance để tính, Var\*(θ^) = (1/B-1) Σj=1:B \[θ^\*j - (θ^\*)bar\]².
>
>
>
> Bây giờ qua parametric bootstrap, ta làm như sau:
>
>
>
> Lắp θ^ vào f(x|θ), để có f(x|θ^).
>
>
>
> Sau đó sampling từ distribution này: để có sample X\*1, X\*2,....X\*n \~ f(x|θ^).
>
>
>
> Và làm vậy B lần, để có B sample như vậy. Rồi làm tiếp như các bước của non-parameter bootstrap.
>
>
>
> Như vậy, B bộ sample ở đây, KHÔNG ĐƯỢC GỌI LÀ RESAMPLE, dễ hiểu lí do là vì, ta drawing  f(x|θ^) chứ ko phải f(x|θ), và f(x|θ^) người ta gọi là PLUG-IN distribution.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú của bạn rất chi tiết, thể hiện sự hiểu bài sâu sắc khi phân biệt rõ ràng giữa hai phương pháp bootstrap. Điểm cần lưu ý nhỏ là ta rút mẫu ngẫu nhiên trực tiếp từ phân phối plug-in f(x|θ̂) để tạo ra các X*i, chứ không phải là rút mẫu 'từ' các x*i.

<br>

<a id="node-s9n2ly7"></a>

###### Example 10.1.22 — parametric bootstrap calculation from sample
<sub>Ví dụ 10.1.22 — tính toán bootstrap có tham số từ mẫu quan sát</sub>

<p align="center"><kbd><img src="assets/eatzp1p4q1.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, qua ví dụ này. Cho bộ giá trị quan sát được (sample): -1.81,....,5.09 (tức là, đây là observed value của một sample size n=9: X1,....X9, sampling từ một distribution f(x|θ) nào đó)
>
>
>
> Thế thì với observed value của sample như vậy, thì observed value của sample mean x̄ là 2.71, và observed value của sample variance s² là 4.82.
>
>
>
> Theo định nghĩa của parameter bootstrap ta vừa học, trong đó ta gắn (plug in) θ^ vào f(x|θ) để có plug-in distribution f(x|θ^), rồi từ đó sampling B sample từ distribution này và dùng nó để tính tiếp.
>
>
>
> Như vậy ở đây, mình có observed value của sample mean, và sample variance. Câu hỏi là, nếu như θ^ gắn vào thay cho θ trong f(x|θ). thì ở đây ta gắn x̄ và s^ vào đâu?
>
>
>
> Có thể hiểu như sau:
>
>
>
> Vì MLE của θ, tức θ^ là estimator của θ, thì ta mới gắn θ^ vào thay cho θ trong f(x|θ) để có plug-in distirbution.
>
>
>
> Vậy ở đây muốn gắn, ta phải giả định population distribution là distribution có hai parameter là mean và variance. Ví dụ, giả định distribution gốc là n(μ, σ²). thì khi đó, ta mới gắn x̄ vào thay chỗ của μ, và s² vào thay chỗ của σ². Đó là lí do trong sách ta thấy gs giả định population distribution là normal là vậy.
>
>
>
> Vậy khi đó, ta có plug in distribution là normal(2.71, 4.82).
>
>
>
> Để rồi sampling ra B sample (size n) từ plug in distribution này), và dùng nó để tính Var\*(estimator nào đó), ở đây là Var\*(S²).
>
>
>
> Vậy thì làm như sau: như đã nói, ta sẽ có B sample sampling từ plug in distribution này, tức B bộ số {x\*1,..x\*n}. Ứng với mỗi bộ, ví dụ sample j ta sẽ tính ra x̄(sample j), và s²(sample j).
>
>
>
> Từ đó, ta sẽ có s²\*\_1, ...s²\*\_B.
>
>
>
> Và coi như đây là một sample của S² \~ uniform discrete có B possible value equally likely, s²\*\_1, ...s²\*\_B, ta mới tính sample variance:
>
>
>
> (1/B-1) Σj=1:B \[s²\*j - (s²\*)bar\], đây chính là parameter bootstrap variance của S²: Var\*\_B(S²).
>
>
>
> Gs cho biết, khi làm thật theo quy trình này, ông thu được Var\*\_B(S²) = 4.33. 
>
>
>
> (Phải hiểu là mình không chắc sẽ replicate ra giá trị này, mà chỉ hiểu đây là kết quả mà gs đã làm, chứ nếu mình tự tính, thì quá trình sampling từ plug in distribution có thể ra B bộ giá trị khác, ráp vào công thức trên, có thể sẽ ra khác 4.33
>
>
>
>
>
> ---
>
>
>
> Thế thì, với việc ta muốn estimate variance của estimator là S². Thì tương tự như khi ta đang deal với các estimator đặc biệt, là sample mean X̄, để rồi Var(X̄) có công thức chính xác là \[population variance\] / n, từ đó cho phép ta thay population variance bởi sample variance, để được công thức ướng lượng của Var(X̄).
>
>
>
> Thì nay cũng vậy, vì ta đang deal với estimator là sample variance S². Mà cái này, nếu như đang trong giả định rằng population distribution là normal, thì ta sẽ có công thức (xem crosslink) Var(S²) = 2 × (population variance)²/(n-1).
>
>
>
> Từ đó, bằng cách nhét sample variance vào thay cho population variance, thay vì công thức chính xác của Var(S²), ta có công thức estimate của Var(S²):
>
>
>
> Var(S²) = 2 × (population variance)²/(n-1) ≈ Var^(S²) = 2 × (sample variance)²/(n-1)
>
>
>
> và thế giá trị sample variance mà ta có = 4.82, và n = 9 - 1 = 8
>
>
>
> kết quả là 5.81.
>
>
>
> (Chỗ này lại chú ý rằng, khác với con số 4.33 ở trên, nơi mà ta đã nói nó chỉ là giá trị cụ thể khi gs làm, nếu ta tính, thì vì kết quả sampling từ plug in distribution có thể sẽ ra B sample khác với gs,nên chưa chắc sẽ ra con số 4.33 này. Tuy nhiên, ở đây, con số 5.81 thì khác, nó dựa trên cái sample mà ta có ban đầu: -1.81, 0.63,....5.09, nên gs làm hay ta làm (ý nói tính ước lượng của Var(S²) dựa trên giả định population gốc là normal) đều phải ra con số 5.81. Nhưng, dù sao đi nữa ý chính là so sánh kết quả này với 4.33 thu được từ bootstrap)
>
>
>
> Một điểm nữa, gs lại nói rằng, cái population distribution thật sự là normal có variance σ² = 4. Thành ra, theo công thức chính xác của Var(S²), ta có Var(S²) = 2 × population variance σ⁴/(n-1) = 2 × 4² / (9-1) = 4.
>
>
>
> ---
>
>
>
> Như vậy tóm lại gs muốn chỉ ra rằng:
>
>
>
> trong ví dụ này: variance thật của S² là 4: Var(S²) = 4
>
>
>
> Variance của S² được estimate dựa trên giả định population distribution là normal (cái giả định cho phép ta có công thức chính xác của Var(S²) là hàm theo population variance, để rồi từ đó ta có công thức ước lượng cho Var(S²) bằng cách gắn sample variance vào thế chỗ của population variance) là 5.81: Var^(S²) =  5.81
>
>
>
> Variance của S² được estimate dựa theo parametric bootstrap: 4.33.
>
>
>
> Như vậy 4.33 gần với 4 hơn là 5.81, giúp kết luận trong ví dụ này parameter bootstrap estimate tốt Var(S²) hơn là công thức Var^(S²)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú cực kỳ chi tiết, chính xác và thể hiện sự hiểu biết sâu sắc về bản chất của parametric bootstrap, đặc biệt là việc phân biệt tính ngẫu nhiên của mô phỏng bootstrap so với công thức lý thuyết định tính. Không có điểm gì cần cải thiện thêm vì bài viết đã giải thích xuất sắc mọi khía cạnh của ví dụ.

**🔗 See also:** [MSE & bias — example: unbiasedness of X̄ and S² for normal sample](./73_methods_of_evaluating_estimators.md#node-dgdrvpi)

<br>

<a id="node-lrc4e54"></a>

###### Bootstrap consistency — limits as B → ∞ and n → ∞
<sub>Tính nhất quán bootstrap — giới hạn khi B → ∞ và n → ∞</sub>

<p align="center"><kbd><img src="assets/viy5ghhxg8.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng có thể hiểu sơ lược là, gs nói rằng nói chung là Bootstrap cho ta một cách estimate variance của estimator tương đối tốt.
>
>
>
> Thể hiện bởi
>
>
>
> Var\*\_B(θ^) → Var\*(θ^)
>
>
>
> Có nghĩa là: khi cho B lớn dần đến ∞ thì bootstrap variance của θ^ sẽ tiến đến giá trị bootstrap varinace lí tưởng (khi mà ta xét sample size N = n^n thay vì chỉ là sample size B) Var\*(θ^)
>
>
>
> Và
>
> Var\*(θ^) → Var(θ^)
>
>
>
> Có nghĩa là khi n → inf thì bootstrap variance lí tưởng sẽ tiến về variance thật của θ^. Như vậy, có nghĩa là Var\*(θ^) chính là một consistent estimator của Var(θ^).
>
>
>
> (ta thường nói θ^ là estimator của θ. Còn ở đây Var\*(θ^) cũng là estimator của Var(θ^))

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú của bạn rất chính xác và thể hiện sự hiểu biết sâu sắc khi giải thích rõ ý nghĩa của hai giới hạn (B -> vô cùng và n -> vô cùng) cũng như bản chất của Var*(theta^). Để hoàn thiện hơn, bạn có thể bổ sung thêm lưu ý rằng tính nhất quán (consistency) ở phần b thường đòi hỏi điều kiện lấy mẫu i.i.d như giáo trình đề cập.

<br>


# 2.0 Intro

📊 **Progress:** `4` Notes | `5` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Density estimation in pattern recognition** · Ước lượng mật độ trong nhận dạng mẫu |
| 1 | [Density estimation — motivation and problem formulation](#node-ao0b0j2)<br><sub>Ước lượng mật độ — động lực và phát biểu bài toán</sub> |
| | **Parametric distributions and parameter estimation** · Phân phối tham số và ước lượng tham số |
| 2 | [Parametric estimation — frequentist vs Bayesian paradigms](#node-4jxhsgg)<br><sub>Ước lượng tham số — trường phái Frequentist và Bayesian</sub> |
| | **Conjugate priors and exponential family** · Tiền nghiệm liên hợp và họ hàm mũ |
| 3 | [Conjugate priors — role in Bayesian inference](#node-0k5q6g3)<br><sub>Tiền nghiệm liên hợp — vai trò trong suy diễn Bayes</sub> |
| | **Nonparametric density estimation** · Ước lượng mật độ phi tham số |
| 4 | [Nonparametric estimation — limitations of parametric models](#node-geflbbp)<br><sub>Ước lượng phi tham số — hạn chế của mô hình tham số</sub> |

---

<a id="node-9hoqrts"></a>

<br>

<a id="node-ao0b0j2"></a>

## Density estimation — motivation and problem formulation
<sub>Ước lượng mật độ — động lực và phát biểu bài toán</sub>

<p align="center"><kbd><img src="assets/99wzfhh65jr.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iy748qqxubn.png" width="80%"></kbd></p>

> [!NOTE]
> Mở đầu ông nhắc lại vai trò trung tâm trong lĩnh vực pattern recognition
> là lí thuyết xác suất. Nên chương này, ta sẽ khám phá các phân phối
> xác suất quan trọng và tính chất của chúng. Để sau này, ta sẽ dùng
> chúng như những viên gạch giúp xây dựng các mô hình phức tạp.
>
>
>
> Bên cạnh đó, thông qua việc này, ta cũng sẽ thảo luận các khái niệm 
> quan trọng trong thống kê.
>
>
>
> Thế thì ông nói, một vai trò của các distribution sẽ thảo luận là dùng để
> mô hình hóa một phân phối p(x) của các random variable 𝐗, cho biết
> **x1**, ..., **xN** là các giá trị quan sát của chúng. Bài toán này gọi là DENSITY
> ESTIMATION. Và ta sẽ giả định tính iid.
>
>
>
> Dừng lại chút, sau khi đã học Casella, thì mình thấy đây chính là bài 
> toán statistical inference. Vì mục đích cũng là, dựa trên giá trị quan sát
> được cuả một random sample X1,X2,...,Xn iid (mutually independent
> và identically distributed) ~ f(𝐱|θ), ta sẽ muốn estimate ra θ
>
>
>
> gs nói thêm, bài toán này thực chất là ill-posed, hiểu đại khái là có nhiều
> nghiệm. Tức là, với observed data trên, thì thật ra có nhiều hàm phân
> phối p(x) chứ không phải chỉ có một, và nhiệm vụ là ta đi tìm cái nào tốt
> nhất

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất tốt các ý chính của đoạn giới thiệu từ PRML và có sự liên hệ kiến thức thực tế với Thống kê suy luận (Casella & Berger). Cần lưu ý rằng ước lượng mật độ tổng quát hơn bài toán ước lượng tham số thuần túy vì còn bao gồm cả các phương pháp phi tham số.
>
> **🟡 Minor issues**
>
> **1.** *"Vì mục đích cũng là, dựa trên giá trị quan sát được cuả một random sample X1,X2,...,Xn iid (mutually independent và identically distributed) ~ f(𝐱|θ), ta sẽ muốn estimate ra θ"*
>
> Đồng nhất hoàn toàn density estimation với việc ước lượng tham số θ là chưa bao quát. Cách hiểu f(x|θ) thuộc trường phái tham số (parametric density estimation); trong khi bài toán density estimation nói chung còn bao gồm các phương pháp phi tham số (non-parametric như KDE, histogram, k-NN) không cần giả định một phân phối tham số cụ thể f(x|θ).
>
>
> **✓ Strengths**
> - Hiểu chính xác vai trò của các phân phối xác suất như những khối xây dựng (building blocks) cho các mô hình phức tạp hơn sau này.
> - Nắm chuẩn định nghĩa bài toán ước lượng mật độ xác suất (density estimation) cùng giả định độc lập cùng phân phối (i.i.d.).
> - Hiểu đúng bản chất tại sao density estimation là một bài toán ill-posed (vô số nghiệm thỏa mãn) và liên hệ chuẩn xác tới bài toán lựa chọn mô hình (model selection).
>
> **💡 Deeper notes**
> - Khái niệm 'ill-posed' (Hadamard): Một bài toán được gọi là ill-posed nếu nghiệm không tồn tại, không duy nhất, hoặc không liên tục phụ thuộc vào dữ liệu. Ở đây nghiệm không duy nhất (bất kỳ p(x) > 0 tại các điểm dữ liệu đều hợp lệ), do đó đòi hỏi các giả định tiên nghiệm (inductive bias/prior) hoặc ràng buộc độ trơn để chọn ra nghiệm phù hợp.

<br>

<a id="node-4jxhsgg"></a>

### Parametric estimation — frequentist vs Bayesian paradigms
<sub>Ước lượng tham số — trường phái Frequentist và Bayesian</sub>

<p align="center"><kbd><img src="assets/k0dq9sd17f.png" width="80%"></kbd></p>

> [!NOTE]
> Nói sơ, ta sẽ khởi đầu với binomial / multinomial và Normal, đại diện quan
> trọng cho discrete và continous random variable. Ông gọi đây là
> PARAMETRIC  distribution là vì nó sẽ phụ thuộc các tham số ví dụ như với
> normal thì là  mean và variance.
>
>
>
> Và để giải bài toán density estimation này (inference theo Casella)  ông nói
> ta sẽ cần một quy trình. Với trường phái Frequentist / Classical thì có thể là
> ta đi tối ưu hóa một tiêu chí nào đó ví dụ maximize likelihood. (này tương
> đương với việc trong Casella ta tìm ML estimator của θ đây mà)
>
>
>
> hoặc với Bayesian thì ta chọn prior, rồi dùng Bayes rule để xây dựng
> posterior distribution (cái này cũng tương đương với xây dựng Bayes
> estimator  trong Casella)

<br>

<a id="node-0k5q6g3"></a>

#### Conjugate priors — role in Bayesian inference
<sub>Tiền nghiệm liên hợp — vai trò trong suy diễn Bayes</sub>

<p align="center"><kbd><img src="assets/aq1de6r9t3s.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ông nói sơ về conjugate priors. Như trong casella mình đã học, rằng
> có những distribution nếu được chọn làm priori thì posterior hóa ra cũng
> sẽ cùng loại. Ví dụ còn nhớ bài toán mà random sample X ~ binomial(n, θ)
> bằng cách chọn prior của θ  là phân phối β, thì posterior hóa ra cũng là
> phân phối β, chỉ thay đổi giá trị tham số.
>
>
>
> Ở đây gs lấy ví dụ với multinomial thì như nếu chọn Dirichlet thì posterior
> thì posterior cũng là Dirichlet. 
>
>
>
> Hay conjugate prior cho mean của Normal cũng là Normal
>
>
>
> Rồi ta cũng sẽ gặp lại exponential family đã học ở casella, phân tích các
> tính chất quan trọng của nó

<br>

<a id="node-geflbbp"></a>

##### Nonparametric estimation — limitations of parametric models
<sub>Ước lượng phi tham số — hạn chế của mô hình tham số</sub>

<p align="center"><kbd><img src="assets/3xxpqykfe2.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng ông nói sơ về hạn chế của cách tiếp cận parametric, đó là
> nó dựa trên giả định là ta sẽ cho là population distribution thuuộc một
> dạng cụ thể nào đó, chỉ là ko biết parameter thôi.
>
>
>
> Cách tiếp cận này đôi khi sẽ không phù hợp khi hóa ra distribution mà
> ta giả định hóa ra là sai.
>
>
>
> Chương này ta cũng sẽ xem xét vài phương pháp của cách tiếp cận
> non-params

<br>


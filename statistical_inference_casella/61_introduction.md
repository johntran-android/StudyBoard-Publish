# 6.1 Introduction

📊 **Progress:** `3` Notes | `4` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Section 6.1 — Data reduction via statistics** · Mục 6.1 — Giảm lược dữ liệu thông qua thống kê |
| 1 | [Data reduction — motivation and statistic as data summary](#node-y0ojemq)<br><sub>Giảm lược dữ liệu — động lực và thống kê như tóm lược dữ liệu</sub> |
| 2 | [Data reduction — statistic as a partition of the sample space](#node-hi3q1rq)<br><sub>Giảm lược dữ liệu — thống kê như một phân hoạch không gian mẫu</sub> |
| | **Section 6.1 — Three principles of data reduction** · Mục 6.1 — Ba nguyên lý giảm lược dữ liệu |
| 3 | [Reduction principles — overview of sufficiency, likelihood, and equivariance](#node-hlkebgm)<br><sub>Nguyên lý giảm lược — tổng quan về nguyên lý đủ, hợp lý và đồng biến</sub> |

---

<a id="node-ex3u4vb"></a>

<br>

<a id="node-y0ojemq"></a>

## Data reduction — motivation and statistic as data summary
<sub>Giảm lược dữ liệu — động lực và thống kê như tóm lược dữ liệu</sub>

<p align="center"><kbd><img src="assets/pappdumxuyq.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đại khái là mình sẽ ôn lại chút về random sample. Theo định nghĩa
> nói X1,...Xn là random sample size n từ population fX thì có nghĩa là ta
> quan sát giá trị của một yếu tố ngẫu nhiên nào đó, n lần. Mỗi lần được
> đại diện bởi một random variable Xi, và các lần quan sát được thực hiện 
> sao cho X1,..Xn mutually independent và cùng chung một distribution là
> fX.
>
>
>
> Thế thì, ở đây gs nói rằng, **nếu mà n nhiều**, thì ta sẽ có **một chuỗi rất dài**
> các giá trị quan sát. Và nhà thống kê có thể cần / muốn dùng một công 
> cụ nào đó để **tạo ra một loại thông tin giúp tóm lược thông tin** chứa trong
> chuỗi observation này.
>
>
>
> Và công cụ đó là ta dùng các **function**, để tính toán từ các observation
> này, tức là **apply function g(x1,...xn) nào đó lên random sample** X1,...Xn
> Nó cho ta cũng là random variable, nhưng ta gọi là statistic. Điển hình
> như sample mean X̄, sample variance S², X(1) (cái nhỏ nhất) hoặc
> X(n) cái lớn nhất. Và mình hiểu đây là các rv có được khi apply các hàm
> g khác nhau lên X1,..Xn. 
>
>
>
> Gs cũng nhắc lại convention ta sẽ ghi 𝐗 là chỉ vector các random variable
> với giá trị cụ thể của nó là 𝐱

<br>

<a id="node-hi3q1rq"></a>

### Data reduction — statistic as a partition of the sample space
<sub>Giảm lược dữ liệu — thống kê như một phân hoạch không gian mẫu</sub>

<p align="center"><kbd><img src="assets/l7bm6pi0xgo.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là vừa rồi đã ôn lại để hiểu rằng T(𝐗), kiểu như apply một
> function T(.) lên các random variable của random sample X1,..Xn,  (mà
> bỏ vào thành vector 𝐗) sẽ là một random variable mới, và đặt  tên cho
> những random variable dạng này là statistic.
>
>
>
> Thế thì gs nói, T(𝐗) sẽ định nghĩa ra một dạng nào đó của data
> reduction, hay data summary.
>
>
>
> Và những experimenter mà chỉ dùng / chỉ quan tâm đến T(𝐱) hơn là
> các giá trị quan sát được 𝐱 của 𝐗 (tức x1,x2,...xn của X1,X2,...Xn)
> sẽ coi hai bộ giá trị 𝐱, 𝐲 là giống nhau nếu như T(𝐱) = T(𝐲)
>
>
>
> Chỗ này phải hiểu. random sample là một bộ các random variable iid X1,.
> ..Xn nhưng dĩ nhiên giá trị cụ thể của nó, giá trị mà ta quan sát thấy sẽ là
> giá trị cụ thể x1,x2,....xn nào đó.
>
>
>
> Thế thì, đại khái tiếp theo gs nói là:  ta có thể nghĩ về / hiểu về statistic
> theo cách hiểu của một partition của sample space.
>
>
>
> Sample space ở đây là range của 𝐗. tức là tập chứa mọi possible
> value 𝐱 của 𝐗.
>
>
>
> Vậy thì, nếu ta apply T(.) lên 𝐗 ta có T(𝐗) có các possible value t1,
> t2... thì ta có thể xem {t1,..t2} tức {t = T(𝐱) for some 𝐱 ∈ range 𝐗}
> là ảnh (image) của range 𝐗
>
>
>
> Và với t cụ thể nào đó ví dụ t1, thì preimage của nó: {𝐱 ∈ range 𝐗:
> T(𝐱) = t1}, đặt là A1 sẽ disjoint với preimage của {t = t2}, tức là {x ∈ range X:
> T(x) = t2}, đặt là A2. Vì sao?
>
>
>
> nếu 𝐱 = **x1** nào đó mà đã thuộc preimage của t1 thì T(**x1**) phải =
> t1
>
>
>
> thì **x1** ko thể nằm trong preimage của t2 để mà T(**x1**) cũng bằng t2
> được.
>
>
>
> Và với mọi ti thuộc ảnh của range 𝐗, thì ∪ của các pre_image của {T(𝐱)
> = ti} phải tạo thành range 𝐗 bởi lẽ, định nghĩa của ảnh của range 𝐗
>
>
>
> Do đó các preimage của {x ∈ range 𝐗: T(𝐱) = ti} với ti ∈ 𝒯 = image
> của range 𝐗 sẽ tạo nên một partition: Ta nhớ định nghĩa của partition: A1,
> A2...Ak là partition của Ω  khi chúng disjoint và ∪ của chúng tạo thành Ω
>
>
>
> Thế thì, hiểu đại khái ý tác giả là, với cách hiểu như vừa rồi thì mình sẽ
> thấy T(𝐱) nó chỉ summary thông tin trong các partition At mà thôi, chứ
> không phải summary thông tin của toàn bộ sample space range X
>
>
>
> Vì ví dụ như nói T(𝐱) = t với T là sample mean, thì đó chỉ là cho biết rằng, 
> trong sample space, có một partition, có giá trị trung bình là t.
>
>
>
> Và chương này đại khái là mình sẽ bàn về các hệ quả và ưu điểm của
> cái loại / cái cách làm data reduction dạng này

<br>

<a id="node-hlkebgm"></a>

#### Reduction principles — overview of sufficiency, likelihood, and equivariance
<sub>Nguyên lý giảm lược — tổng quan về nguyên lý đủ, hợp lý và đồng biến</sub>

<p align="center"><kbd><img src="assets/vk6udzy6vnk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rxos3sv02z.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì mình sẽ học 3 nguyên lý của data reduction. Mà trong đó ta
> sẽ quan tâm các method reduction nào mà:
>
>
>
> 1) Không bỏ đi những thông tin quan trọng về về tham số θ chưa biết đằng
> sau.
>
>
>
> 2) Method mà bỏ đi những thông tin ko cần thiết (irrelevancy) 
>
>
>
> Thì Sufficient Principle sẽ nói về các method of data reduction không mất
> thông tin về θ và có được một hình thức summarization nào đó của data.
>
>
>
> Còn Likelihood Principle thì sẽ mô tả một function của param θ được định
> nghĩa bởi observed value của sample, chứa mọi thông tin cần thiết về θ 
>
>
>
> Và Equivariance Principle thì nói về các method khác, giúp data reduction 
> nhưng vẫn preserve các feature quan trọng

<br>


# 3.5 Location And Scale Families

📊 **Progress:** `12` Notes | `17` Screenshots | `5` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**12 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Introduction to location and scale families** · Mở đầu về họ vị trí và tỉ lệ |
| 1 | [Introduction — motivation and construction of families](#node-1pgjrf5)<br><sub>Mở đầu — động lực và cách xây dựng các họ phân phối</sub> |
| | **Theorem 3.5.1 — validity of location-scale transformation** · Định lý 3.5.1 — tính hợp lệ của biến đổi vị trí - tỉ lệ |
| 2 | [Theorem 3.5.1 — statement and proof that g(x\|μ, σ) is a pdf](#node-6l6anqi)<br><sub>Định lý 3.5.1 — phát biểu và chứng minh g(x\|μ, σ) là một pdf</sub> |
| | **Definition 3.5.2 — location family** · Định nghĩa 3.5.2 — họ vị trí |
| 3 | [Definition 3.5.2 — definition and geometric interpretation](#node-xnzmjhc)<br><sub>Định nghĩa 3.5.2 — định nghĩa và ý nghĩa hình học</sub> |
| 4 | [Definition 3.5.2 — example: normal distribution as a location family](#node-qsbwe2h)<br><sub>Định nghĩa 3.5.2 — ví dụ: phân phối chuẩn là một họ vị trí</sub> |
| 5 | [Definition 3.5.2 — interpretation: measurement error model](#node-pusr70d)<br><sub>Định nghĩa 3.5.2 — ý nghĩa: mô hình sai số đo lường</sub> |
| | **Example 3.5.3 — exponential location family** · Ví dụ 3.5.3 — họ vị trí mũ |
| 6 | [Example 3.5.3 — location family of the exponential distribution](#node-mrz72cz)<br><sub>Ví dụ 3.5.3 — họ vị trí của phân phối mũ</sub> |
| | **Definition 3.5.4 — scale family** · Định nghĩa 3.5.4 — họ tỉ lệ |
| 7 | [Definition 3.5.4 — definition and scaling effect](#node-5y6bm6a)<br><sub>Định nghĩa 3.5.4 — định nghĩa và hiệu ứng tỉ lệ</sub> |
| | **Definition 3.5.5 — location-scale family** · Định nghĩa 3.5.5 — họ vị trí - tỉ lệ |
| 8 | [Definition 3.5.5 — definition and combined geometric effect](#node-zmiosz0)<br><sub>Định nghĩa 3.5.5 — định nghĩa và hiệu ứng hình học kết hợp</sub> |
| | **Theorem 3.5.6 — random variable transformation** · Định lý 3.5.6 — biến đổi biến ngẫu nhiên |
| 9 | [Theorem 3.5.6 — statement and proof via variable transformation](#node-cs2rm3i)<br><sub>Định lý 3.5.6 — phát biểu và chứng minh qua phép đổi biến</sub> |
| 10 | [Theorem 3.5.6 — corollary: standardizing a random variable](#node-1oibkxl)<br><sub>Định lý 3.5.6 — hệ quả: chuẩn hóa một biến ngẫu nhiên</sub> |
| | **Theorem 3.5.7 — moments of location-scale families** · Định lý 3.5.7 — mômen của họ vị trí - tỉ lệ |
| 11 | [Theorem 3.5.7 — statement and proof for mean and variance](#node-9cmwr9d)<br><sub>Định lý 3.5.7 — phát biểu và chứng minh cho kỳ vọng và phương sai</sub> |
| 12 | [Theorem 3.5.7 — meaning when standard pdf has EZ = 0, Var Z = 1](#node-t86ulc6)<br><sub>Định lý 3.5.7 — ý nghĩa khi pdf chuẩn có EZ = 0, Var Z = 1</sub> |

---

<a id="node-zqu9nqh"></a>

<br>

<a id="node-1pgjrf5"></a>

## Introduction — motivation and construction of families
<sub>Mở đầu — động lực và cách xây dựng các họ phân phối</sub>

<p align="center"><kbd><img src="assets/jkounlpp3pl.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là phần này mình sẽ học cách **xây dựng distribution family**.
> Bao gồm 3 loại: location / scale / location & scale.
>
>
>
> Khi xây dựng ta **sẽ xây dựng một pdf chuẩn**, thì **các member khác
> sẽ chỉ là transform từ pdf chuẩn**. Đại ý là vậy

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác và súc tích ý tưởng cốt lõi của phần mở đầu về họ phân phối vị trí - tỷ lệ (Location and Scale Families).
>
> **✓ Strengths**
> - Nắm bắt chính xác 3 loại họ phân phối chính: location, scale, và location-scale.
> - Hiểu đúng bản chất phương pháp xây dựng: bắt đầu từ một hàm mật độ chuẩn (standard pdf) và tạo ra các thành viên khác bằng phép biến đổi.
>
> **💡 Deeper notes**
> - Các phép biến đổi cụ thể tương ứng với biến ngẫu nhiên là phép biến đổi tuyến tính: tịnh tiến $X + \mu$ (vị trí), nhân vô hướng $\sigma X$ (tỷ lệ), hoặc kết hợp cả hai $\sigma X + \mu$, dẫn đến hàm pdf tổng quát có dạng $\frac{1}{\sigma} f\left(\frac{x-\mu}{\sigma}\right)$.

<br>

<a id="node-6l6anqi"></a>

### Theorem 3.5.1 — statement and proof that g(x|μ, σ) is a pdf
<sub>Định lý 3.5.1 — phát biểu và chứng minh g(x|μ, σ) là một pdf</sub>

<p align="center"><kbd><img src="assets/gcihtq5rx16.png" width="80%"></kbd></p>

> [!NOTE]
> đầu tiên đại khái là ta sẽ học một **Theorem** nói rằng, nếu **f(x) là pdf**
> thì  **f[(x - μ) / σ] / σ** **CŨNG LÀ MỘT PDF** với mọi μ, σ bất kì
>
>
>
> Để chứng minh thì như đã biết từ stat110, ta phải chứng minh nó **không
> âm** và tích phân ∫-inf:inf pdf = 1
>
>
>
> Chứng minh ko âm thì dễ rồi, vì **f là pdf** nên **dĩ nhiên f[(x - μ) / σ]  phải
> không âm** **với mọi μ σ, và vì σ ko âm** ⇨ (1/ σ) f[(x - μ) / σ] **cũng
> không âm**
>
>
>
> Chứng minh **∫-inf:inf (1/ σ) f[(x - μ) / σ] = 1**
>
>
>
> tích phân trên = (1/ σ) ∫-inf:inf f[(x - μ) / σ] dx
>
>
>
> Đặt y = (x - μ) / σ ⇔ dy = dx / σ ⇔ dx = σ dy
>
>
>
> Và tích phân trở thành σ ∫-inf:inf f(y)dy 
>
>
>
> thì tích phân bây giờ là trên mọi possible value của y nên 
> và đây phải bằng 1 ⇨ σ ∫-inf:inf f(y)dy = σ 
>
>
>
> kết quả là ∫-inf:inf (1/ σ) f[(x - μ) / σ] = 1

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú nắm đúng bản chất định lý và ý tưởng chứng minh bằng phép đổi biến số, tuy nhiên còn bỏ sót điều kiện quan trọng của tham số tỉ lệ σ.
>
> **🟡 Minor issues**
>
> **1.** *"với mọi μ, σ bất kì"*
>
> Định lý bắt buộc điều kiện σ > 0. Nếu σ = 0 thì biểu thức không xác định (mẫu số bằng 0), còn nếu σ < 0 thì 1/σ < 0 khiến hàm mật độ bị âm và thứ tự cận tích phân bị đảo chiều.
>
> **2.** *"và vì σ ko âm ⇨ (1/ σ) f[(x - μ) / σ] cũng không âm"*
>
> Cần điều kiện ngặt σ > 0 (dương) thay vì 'không âm', vì mẫu số không được phép bằng 0.
>
> **3.** *"Và tích phân trở thành σ ∫-inf:inf f(y)dy"*
>
> Cách viết hơi tắt: bạn đang tính riêng phần tích phân ∫ f((x-μ)/σ)dx = σ rồi mới nhân lại với 1/σ ở ngoài, nên viết rõ (1/σ) * σ = 1 để tránh nhầm lẫn rằng tích phân ban đầu bị mất hệ số 1/σ.
>
>
> **✓ Strengths**
> - Nắm vững 2 điều kiện tiên quyết để một hàm là pdf: tính không âm và tích phân toàn miền bằng 1.
> - Thực hiện chính xác phép đổi biến y = (x - μ)/σ để tính tích phân.
>
> **💡 Deeper notes**
> - Khi đổi biến y = (x - μ)/σ trong tích phân, điều kiện σ > 0 đảm bảo rằng khi x → -∞ thì y → -∞ và x → +∞ thì y → +∞ (cận tích phân giữ nguyên chiều).

<br>

<a id="node-xnzmjhc"></a>

#### Definition 3.5.2 — definition and geometric interpretation
<sub>Định nghĩa 3.5.2 — định nghĩa và ý nghĩa hình học</sub>

<p align="center"><kbd><img src="assets/j98jah6lkw.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xeuzvzr6jfc.png" width="80%"></kbd></p>

> [!NOTE]
> Ta có một định nghĩa: Nói rằng cho f(x) là một **pdf**, thì **f(x - μ) với μ** ∈ **(-inf, inf)**
> được gọi là **LOCATION FAMILY VỚI PDF STANDARD f(x)**. Và μ được gọi là
> l**ocation parameter** của family
>
>
>
> Dừng lại một chút, hãy hiểu là đây LÀ ĐỊNH NGHĨA CỦA LOCATION FAMILY
> VÀ NÓ **CHO TA MỘT CÔNG CỤ ĐỂ TẠO RA, XÂY DỰNG NÊN MỘT
> FAMILY CÁC DISTRIBUTION** mà trong đó bắt đầu với một valid pdf f(x) thì
> f(x - μ) với μ khác nhau cũng là pdf của các distribution, mà cùng nhau tụi nó
> tạo thành một gia đình các distribution mà cái gia đình này thuộc loại "
> **location** **family**"
>
>
>
> Và nhờ việc ta **đã chứng minh** nếu **f là pdf thì f(x - μ) / σ cũng là pdf** nên 
> **f(x - μ) hoàn toàn hợp lệ là pdf** khỏi thắc mắc
>
>
>
> Việc giới thiệu **location param** sẽ tạo **hiệu qủa** là **các distribution được shift
> bởi location param μ** và **hình dạng của distribution không đổi**. Cái dòng
> highlight màu xanh dương đơn giản ý là những điểm trên đồ thị mà ở bên
> phải trục x = 0 trong đồ thị cũ f(x) sẽ trở thành những ở bên phải trục x = μ
> điểm trên đồ thị mới f(x - μ)
>
>
>
> Và cũng dễ hiểu **diện tích trong vùng [-1, 2]** của đồ thị f(x) sẽ **bằng diện tích
> trong vùng [1, 4]** của đồ thị f(x - μ)
>
>
>
> thể hiện bằng P(-1 ≤ X ≤ 2|0) = P(1 ≤ X ≤ 4|μ) với X bên trái ~ f(x) và X bên
> phải ~ f(x - μ)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất của location family là phép tịnh tiến đồ thị mà không đổi hình dạng xác suất. Cần lưu ý chỉnh lại cách hiểu từ 'above x = 0' và tổng quát hóa khoảng xác suất thay vì cố định giá trị μ = 2.
>
> **🟡 Minor issues**
>
> **1.** *"những điểm trên đồ thị mà ở bên phải trục x = 0 trong đồ thị cũ f(x) sẽ trở thành những ở bên phải trục x = μ điểm trên đồ thị mới f(x - μ)"*
>
> Hiểu sai nghĩa của cụm 'above x = 0'. 'Above x = 0' trong tài liệu có nghĩa là 'nằm ngay phía trên vị trí hoành độ x = 0' (tức điểm (0, f(0))), chứ không phải 'ở bên phải trục x = 0'.
>
> **2.** *"P(-1 ≤ X ≤ 2|0) = P(1 ≤ X ≤ 4|μ)"*
>
> Khoảng [1, 4] chỉ đúng cho trường hợp cụ thể μ = 2 trong Figure 3.5.1 ([2 - 1, 2 + 2]). Khi viết tổng quát với điều kiện μ, cận tích phân phải là P(μ - 1 ≤ X ≤ μ + 2 | μ).
>
>
> **✓ Strengths**
> - Hiểu chính xác bản chất định nghĩa: cho phép sinh ra một họ phân phối mới từ một hàm mật độ chuẩn f(x) thông qua tham số định vị μ.
> - Nắm vững ý nghĩa trực quan: tham số μ tịnh tiến toàn bộ phân phối mà không làm thay đổi hình dạng hình học cũng như độ lớn diện tích dưới đường cong.
>
> **💡 Deeper notes**
> - Ký hiệu P(...|μ) là cách viết điều kiện theo tham số (parameter conditioning) để chỉ rõ ta đang tính xác suất theo phân phối có tham số μ cụ thể trong họ.

<br>

<a id="node-qsbwe2h"></a>

##### Definition 3.5.2 — example: normal distribution as a location family
<sub>Định nghĩa 3.5.2 — ví dụ: phân phối chuẩn là một họ vị trí</sub>

<p align="center"><kbd><img src="assets/t02vrdzy84.png" width="80%"></kbd></p>

> [!NOTE]
> Ở đây gs nói là có nhiều cái distribution mà ta đã biết thật ra chính là
> location family
>
>
>
> Ví dụ như nếu **cho trước giá trị đã biết σ** thì 
>
>
>
> **f(x) = (1/σ√2π) e^-x²/2σ^**2 sẽ là standard pdf CỦA MỘT LOCATION 
> FAMILY. 
>
>
>
> Bởi vì xét f(x - μ) = (1/σ√2π) e^-(x-μ)²/2σ², thì nó sẽ có dạng là pdf của
> Normal(μ, σ²) ở trang 3.3.13, và công thức f(x) chính là Standard Normal. 
>
>
>
> Và **với normal, thì μ cũng là mean**. Nên trong location family này, **các 
> member sẽ khác nhau ở location thì cũng là khác nhau ở mean.**
>
>
>
> Tuong tự với Cauchy hay double exponential cũng vậy
>
>
>
> NHƯNG CÁI CHÍNH PHẢI HIỂU, NHƯ ĐÃ NHẤN MẠNH TRONG NOTE
> TRƯỚC, ĐÓ LÀ TA CÓ MỘT ĐỊNH NGHĨA **MANG ĐẾN MỘT CÔNG CỤ**
> ĐÓ LÀ: 
>
>
>
> **CHỈ CẦN CÓ MỘT PDF f(x) THÌ f(x - μ) VỚI μ KHÁC NHAU SẼ
> TẠO CHO TA MỘT FAMILY CÁC DISTRIBUTION CÓ CHUNG DẠNG
> NHƯNG KHÁC LOCATION**,
>
>
>
> MÀ TRONG TRƯỜNG HỢP CỦA NORMAL THÌ NÓ **ĐẶC BIỆT HƠN  LÀ
> LOCATION CÙNG CHÍNH LÀ MEAN** MÀ ĐIỀU NÀY CÓ ĐƯỢC LÀ **DO
> CÁCH CHỌN / XÂY DỰNG PDF** CỦA NÓ
>
>
>
> ĐỂ RỒI NẾU NÓI VỀ NORMAL VỚI σ ĐÃ BIẾT THÌ TA CÓ FAMILY CÁC
> NORMAL CÙNG VARIANCE NHƯNG KHÁC NHAU VỀ MEAN

<br>

<a id="node-pusr70d"></a>

###### Definition 3.5.2 — interpretation: measurement error model
<sub>Định nghĩa 3.5.2 — ý nghĩa: mô hình sai số đo lường</sub>

<p align="center"><kbd><img src="assets/3nkhn53o3v.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iukec2q0xhd.png" width="80%"></kbd></p>

> [!NOTE]
> Ở đây có một điểm kiến thức rất quan trọng mà mình sẽ được hưởng lợi về sau. Đó là ta có **hệ quả của một định lí** mà lát nữa sẽ gặp, và hệ quả đó là
>
>
>
> nếu **Z có pdf là f(z)** thì nếu X có **pdf của X là f(x - μ) thì X sẽ có thể thể hiện bởi Z: X = Z + μ**
>
>
>
> Để rồi điểm kiến thức quan trọng là VIỆC XEM XÉT CÁCH THỂ HIỆN TRÊN SẼ CHO THẤY KHI NÀO MỘT LOCATION FAMILY CÓ THỂ LÀ LỰA CHỌN PHÙ HỢP CHO MÔ HÌNH XÁC SUẤT CỦA MỘT BIẾN NGẪU NHIÊN X NÀO ĐÓ
>
>
>
> Lấy ví dụ trong đó ta muốn thiết lập một experiment để **đo lường một hằng số μ nào đó**. Nhưng **sự đo có sai số** t**hể hiện** bởi **random variable Z**. Dẫn tới **giá trị quan sát thấy** của yếu tố cần đo sẽ **bị ảnh hưởng bởi sai số**, nên **với các giá trị sai số khác nhau (Z)** thì **giá trị quan sát thấy của yếu tố cần đo cũng khác nhau luôn**, tức là **nó cũng là random variable**, đặt là X. Và quan hệ giữa X, Z, μ thể hiện bởi: X = Z + μ
>
>
>
> Để rồi nếu sai số dương, tức rv Z mang giá trị &gt; 0 thì giá trị đo được (tức là gía trị của X) sẽ là lớn hơn μ, ngược lại nếu sai số âm thì giá trị đo được sẽ nhỏ hơn μ.
>
>
>
> Đây chính là **hoàn cảnh phù hợp để áp dụng location family**. Với theorem trên nói rằng khi **X = Z + μ** thì nếu ta đ**ã biết pdf của Z là fZ(z)**. ta sẽ suy ra **pdf của X là fX(x) = fZ(x - μ)**
>
>
>
> CASE THỨ HAI CHƯA HIỂU

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải trực quan, chính xác bản chất của họ tham số vị trí (location family) thông qua mô hình sai số đo lường. Việc thành thật ghi nhận phần chưa hiểu giúp quá trình tự học hiệu quả hơn.
>
> **✓ Strengths**
> - Nắm đúng mối liên hệ toán học và biểu diễn $X = Z + \mu$ cùng sự chuyển đổi hàm mật độ xác suất tương ứng $f_X(x) = f_Z(x - \mu)$.
> - Diễn giải trực quan và hoàn toàn chính xác bản chất thực tế của mô hình sai số đo lường đối với hằng số vật lý $\mu$.
>
> **💡 Deeper notes**
> - Giải thích thêm về trường hợp thứ hai (chưa hiểu): Ở ví dụ 2, biến ngẫu nhiên $Z$ là thời gian phản xạ ban đầu của tài xế (đã biết phân phối qua thử nghiệm trước). Khi uống 3 cốc bia, ta giả định thời gian phản xạ của mọi người đều thay đổi thêm một lượng cố định $\mu$. Do đó thời gian phản xạ sau khi can thiệp cũng tuân theo mô hình cộng dịch chuyển $X = Z + \mu$.

<br>

<a id="node-mrz72cz"></a>

###### Example 3.5.3 — location family of the exponential distribution
<sub>Ví dụ 3.5.3 — họ vị trí của phân phối mũ</sub>

<p align="center"><kbd><img src="assets/ctzqvtk6fzv.png" width="80%"></kbd></p>

> [!NOTE]
> một ví dụ, đại khái là lấy ví dụ **f(x) = e^-x** nếu **x ≥ 0** và **f(x) = 0 nếu
> x < 0** Thì **bằng cách thay x bằng x - μ**, tức là giới thiệu, đưa vào
> location parameter μ thì ta sẽ có một **location family f(x|μ) = f(x - μ) =
> e^(x - μ)** nếu **x ≥ μ** và f(x|μ) = **f(x - μ) = 0** nếu **x < μ.** 
>
>
>
> Cần nhấn mạnh: f(x) = e^-x là standard pdf của location family, mà
> các thành viên sẽ có pdf là f(x|μ) = e^-(x-μ) (= f(x - μ)). Ví dụ gọi X là
> thằng có pdf chuẩn, ta có fX(x) = f(x) = e^-x. Và Y là thằng trong family 
> với μ=μY thì pdf của Y sẽ là fY(y) = f(x|μ) = fX(x - μY) 
>
>
>
> Rồi, vẽ đồ thị ra với μ  khác nhau, thì đại ý là ta cũng thấy chúng chỉ là
> được tịnh tiến. Để rồi phần dương của đồ thị (ý là phần đồ thị mà mang
> giá trị dương, nằm trên trục x) sẽ bắt đầu tại x ≥ μ thay vì x ≥ 0.
>
>
>
> Một điểm nữa đó là gs giả sử ta đang dùng distribution family này để mô
> hình hóa một biến số thể hiện thời gian. thì vì thời gian thì ko âm nên μ
> sẽ ko được âm.
>
>
>
> Nói sơ về việc cái này gọi là **threshold parameter, tạm biết vậy**

<br>

<a id="node-5y6bm6a"></a>

###### Definition 3.5.4 — definition and scaling effect
<sub>Định nghĩa 3.5.4 — định nghĩa và hiệu ứng tỉ lệ</sub>

<p align="center"><kbd><img src="assets/cuakerqscfs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xzlct6ofwq.png" width="80%"></kbd></p>

> [!NOTE]
> Dạng thứ hai, là scale families, định nghĩa là, với pdf f(x), thì với **σ dương**
> bất kì, **(1/σ)f(x/σ)** sẽ tạo thành một family thuộc loại **scale family** với standard
> pdf f(x) với σ được gọi là **scale** **parameter**
>
>
>
> Rồi, cái hiệu quả của việc khác nhau scale param là nó **kéo dãn hoặc bóp
> cái distribution lại** nhưng vẫn **giữ nguyên hình dạng cơ bản.**
>
>
>
> **Thường** **thường** scale param sẽ được dùng khi f(x) có dạng đối xứng quanh
> 0 (như normal (0, σ) hoặc có dạng "chỉ dương khi x > 0".
>
>
>
> Vài ví dụ là Normal (0, σ²) hay Γ(α fixed, β)

<br>

<a id="node-zmiosz0"></a>

###### Definition 3.5.5 — definition and combined geometric effect
<sub>Định nghĩa 3.5.5 — định nghĩa và hiệu ứng hình học kết hợp</sub>

<p align="center"><kbd><img src="assets/rs4sekizglt.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/k8ggjb5581q.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, nếu f(x) là pdf thì **(1/σ)f[(x-μ)/σ]** sẽ là family thuộc loại
> **location-scale** với standard pdf là **f(x)**, **μ** gọi là **shift** parameter,
> σ gọi là **scale** parameter
>
>
>
> **Hiệu ứng** của việc đưa thêm / giới thiệu thêm cả scale và shift param là
> để **stretch** / **contract** (σ > 1 / < 1) đồ thị của distribution, sau đó thì
> **shift nó để dời location** hay nói như trong sách là để nhưng điểm trên
> đồ thị vốn nằm bên phải trục x = 0 nay sẽ thành nằm bên phải trục x = μ

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm đúng bản chất của họ phân phối vị trí - tỉ lệ (location-scale family) và trực giác hình học về co/dãn và tịnh tiến. Có một vài điểm chưa hoàn toàn chuẩn xác về thuật ngữ và dịch thuật ngữ cảnh cuốn sách.
>
> **🟡 Minor issues**
>
> **1.** *"μ gọi là shift parameter"*
>
> Dù mang ý nghĩa trực giác là dịch chuyển (shift), thuật ngữ chuẩn xác trong thống kê và trong định nghĩa là 'location parameter' (tham số vị trí).
>
> **2.** *"nhưng điểm trên đồ thị vốn nằm bên phải trục x = 0 nay sẽ thành nằm bên phải trục x = μ"*
>
> Câu gốc trong sách là 'the point that was above 0 is now above μ' (điểm nằm ngay phía trên x = 0 nay sẽ nằm phía trên x = μ, tức là điểm neo tại x = 0 dời sang μ), không phải là 'nằm bên phải'.
>
>
> **✓ Strengths**
> - Hiểu chính xác công thức dạng tổng quát của họ phân phối (1/σ)f((x-μ)/σ).
> - Nắm đúng trực giác hình học: tham số σ làm co dãn (stretch khi σ > 1, contract khi σ < 1) và μ làm tịnh tiến đồ thị.
>
> **💡 Deeper notes**
> - Nên ghi rõ điều kiện tham số: σ > 0 và -∞ < μ < ∞ để đảm bảo tính hợp lệ của hàm mật độ xác suất (pdf).

**🔗 See also:** [Example 8.3.3 — deriving the power function using standard normal](./83_methods_of_evaluating_test.md#node-55xkcix)

<br>

<a id="node-cs2rm3i"></a>

###### Theorem 3.5.6 — statement and proof via variable transformation
<sub>Định lý 3.5.6 — phát biểu và chứng minh qua phép đổi biến</sub>

<p align="center"><kbd><img src="assets/lgadd81lqho.png" width="80%"></kbd></p>

> [!NOTE]
> Nói về cái theorem 3.5.6: Ý nghĩa của nó là NÓ LIÊN KẾT VIỆC
> TRANSFORMATION CỦA PDF TRONG MỘT LOCATION-SCALE
> FAMILY VỚI VIỆC TRANSFORMATION CỦA VARIABLE
>
>
>
> đại khái là cho f(.) là pdf bất kì, μ là số thực bất kì, σ là số dương bất kì.
> Thì: 
>
>
>
> Z là rv ~ f(z) ⇔ X = σZ + μ sẽ ~ fX(x) = f[(x - μ)/σ] / σ
>
>
>
> Nói bằng lời là: nếu như ta có Z có pdf là f(z) thì khi đặt ra random variable
> X = σZ + μ thì pdf của X sẽ là fX(x) = f[(x - μ)/σ] / σ. Và ngược lại, nếu
> ta có X có pdf fX(x) = f[(x - μ)/σ] / σ thì thằng Z quan hệ với X bởi X = σZ + μ
> sẽ có pdf là f(z)
>
>
>
> Chứng minh đại khái là vầy:
>
>
>
> Chứng minh chiều đi:
>
>
>
> Ta có Z ~ f(z), ta sẽ chứng minh fX với X = σZ + μ  sẽ = f[(x - μ)/σ]
>
>
>
> Chỉ cần áp dụng transformation theorem nói rằng:
>
>
>
> nếu Y = g(X) thì fY(y) = fX(x) |dx/dy|
>
>
>
> Ở đây X = g(Z) = σZ + μ, Tức hàm x = g(u) = σu + μ ⇔ u = g⁻¹(x)
>
>
>
> = (x - μ) / σ
>
>
>
> fX(x) = fZ(z) |dz/dx|
>
>
>
> fZ(z) dĩ nhiên là f(z)
>
>
>
> Còn  |dz/dx| = |d g⁻¹(x) / dx| vì g là hàm monotone increasing nên  =
> d/dx (x - μ) / σ  = 1/σ
>
>
>
> Vậy fX(x) = f(z) / σ = f[(x - μ)/σ] / σ . Đây là chứng minh xong chiều đi.
>
>
>
> ====
>
>
>
> Ngược lại, nếu ta có X = σZ + μ với pdf fX(x) = f[(x - μ)/σ] / σ
>
>
>
> Thử tìm fZ:
>
>
>
> Áp dụng theorem: Z = g(X) = (X - μ) / σ  ⇔ X = g⁻¹(Z) = Z σ + μ
>
>
>
> ⇨ g⁻¹(u) = σ u + μ
>
>
>
> fZ(z) = fX(x) | dx / dz |
>
>
>
> = fX(x) | d g⁻¹(z) / dz |
>
>
>
> = f[(x - μ)/σ] / σ . ( d g⁻¹(z) / dz ) do g⁻¹ monoton increasing
>
>
>
> = f[(x - μ)/σ] / σ . d/dz (σ z + μ)
>
>
>
> = f[(z σ + μ  - μ)/σ] / σ . σ
>
>
>
> = f[(z σ)/σ]
>
>
>
> = f(z). Chứng minh xong

**🔗 See also:** [Example 5.2.10 — sampling distribution of Cauchy sample mean](./52_of_random_variables_from_a_random_sample.md#node-29xhnzg) · [Theorem 5.5.14 — proof (1/3): standardization setup](./55_convergence_concepts.md#node-yzn3dv1) · [Example 6.2.18 — cdf proof for location families](./62_the_sufficient_principle.md#node-x76aniu) · [Example 8.3.3 — deriving the power function using standard normal](./83_methods_of_evaluating_test.md#node-55xkcix) · [Example 8.3.15 — finding the UMP test for normal means](./83_methods_of_evaluating_test.md#node-kd3nfb2) · [Pivotal intervals — minimizing expected length with t pivot](./93_methods_of_evaluating_interval_estimators.md#node-cu30bvl)

<br>

<a id="node-1oibkxl"></a>

###### Theorem 3.5.6 — corollary: standardizing a random variable
<sub>Định lý 3.5.6 — hệ quả: chuẩn hóa một biến ngẫu nhiên</sub>

<p align="center"><kbd><img src="assets/muc9krfpw9.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là một cái hệ quả từ theorem vừa rồi, nói rằng nếu ta có X~ fX(x) 
> = f[(x - μ) / σ] / σ  thì Z (quan hệ với X bởi X = σZ + μ, hay Z = (X - μ) / σ)
> sẽ chính là thành viên của family với μ = 0, σ = 1
>
>
>
> Vì sao, vì theorem vừa rồi đã nói theo chiều ngược rằng nếu có X có
> fX(x) = f[(x - μ) / σ] / σ thì với Z sao cho X = σZ + μ thì pdf của Z sẽ là f(x)
> mà như vậy, pdf của Z chính là standard pdf của location scale family
> có pdf là  f[(x - μ) / σ] / σ mà standard pdf f(x) là cái ứng với μ = 0, σ = 1
>
>
>
> Nói chung cái này là cái mà gs Blizstein bên stat110 đã nói: Thường ta sẽ
> bắt đầu với **pdf của standard rv Z** trước rồi từ đó ta sẽ d**erive pdf của 
> X nhờ theorem này dễ dàng.**

<br>

<a id="node-9cmwr9d"></a>

###### Theorem 3.5.7 — statement and proof for mean and variance
<sub>Định lý 3.5.7 — phát biểu và chứng minh cho kỳ vọng và phương sai</sub>

<p align="center"><kbd><img src="assets/loiuov1xs2b.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem: cho Z là rv có pdf là f(z) Giả sử EZ, VarZ tồn tại. Thì nếu X có pdf 
> (1 / σ) f[(x - μ) / σ] thì EX = σ EZ + μ và  VarX= σ² Var(Z)
>
>
>
> Chứng minh đơn giản là bằng cách áp dụng theorem vừa rồi nói rằng nếu pdf
> của X có dạng như vậy thì suy ra phải có một rv Z sao cho X = σZ + μ  mà pdf
> của Z là f. Áp dụng expectation hai vế: EX = E(σZ + μ) = σEZ + μ. Chứng minh
> xong cái thứ nhất.
>
>
>
> Cái thứ hai: Áp dụng var hai vế:
>
>
>
> Var(X) = Var(σZ + μ) = σ² Var(Z). (Dùng tính chất của variance) 
>
>
>
> Chứng minh xong

<br>

<a id="node-t86ulc6"></a>

###### Theorem 3.5.7 — meaning when standard pdf has EZ = 0, Var Z = 1
<sub>Định lý 3.5.7 — ý nghĩa khi pdf chuẩn có EZ = 0, Var Z = 1</sub>

<p align="center"><kbd><img src="assets/esbzkdzsz2j.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/q0sa0k78sol.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái họ nói là, với location - scale family với mean  và variance finite
> thì ta có thể CHỌN PDF f(z) SAO CHO EZ = 0 VÀ VAR(Z) = 1.
>
>
>
> ĐỂ CHỨNG MINH CÁI NÀY THÌ NÓ LÀ BÀI TẬP.
>
>
>
> CÁI NÀY CHÍNH LÀ ĐÚNG VỚI TRƯỜNG HỢP CỦA NORMAL
> DISTRIBUTION KHI TA CÓ pdf của N(0, 1) là là (1/√2π) e^-z²/2, nó có
> mean EZ = 0, VarZ = 1
>
>
>
> Điều này dẫn tới việc khi ta áp dụng theorem 3.5.7, với X thuộc
> distribution có shift param μ, scale param variance thì
>
>
>
> EX sẽ bằng như theorem vừa rồi = σ EZ + μ = μ , VarX = σ²VarZ = σ²*1
> = σ²
>
>
>
> CÓ NGHĨA LÀ, μ CHÍNH LÀ MEAN VÀ σ² CHÍNH LÀ VARIANCE  của X
>
>
>
> CHỖ NÀY HƠI DỄ NGÁO:
>
>
>
> Ý CỦA TÁC GIẢ LÀ, **VÌ TA CHỌN PDF CỦA MỘT FAMILY SAO CHO
> ỨNG VỚI SCALE PARAM ΜU = 0, SCALE PARAM VARIANCE  = 1 THÌ
> EZ CŨNG BẰNG 0, VARIANCE CŨNG BÀNG 1 MÀ NHỜ ĐÓ đối với
> member khác có scale / shift param là σ và μ thì chúng cũng chính là
> mang ý nghĩa là mean và variance của X RẤT TIỆN LỢI**
>
>
>
> Nhớ rằng trong location scale family thì μ và σ chỉ là shift và scale
> param, không mặc định là mean và variance. Chẳng qua là với normal
> distribution, bằng cách xây dựng pdf standard f(z) - vốn là cái có 
> shift param là 0 và scale param là 1 - sao cho nó có mean cũng là 0,
> và variance cũng là 1 thì tự nhiên cái families này sẽ có mean cũng 
> trùng với shift param μ và standard deviation trùng với scale param σ

<br>


# Lecture 20: Cramer's Rule, Inverse Matrix And Volume

📊 **Progress:** `29` Notes | `30` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**30 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 30 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction** · Mở đầu |
| 1 | [Introduction — lecture overview](#node-p4s9ti9)<br><sub>Mở đầu — tổng quan bài giảng</sub> |
| | **Formula for the matrix inverse** · Công thức ma trận nghịch đảo |
| 2 | [Matrix inverse formula — 2x2 case and determinant relation](#node-tb42dnd)<br><sub>Công thức ma trận nghịch đảo — trường hợp 2x2 và liên hệ định thức</sub> |
| 3 | [Matrix inverse formula — 2x2 inverse entries as cofactors](#node-wnhap87)<br><sub>Công thức ma trận nghịch đảo — các phần tử nghịch đảo 2x2 là phần phụ đại số</sub> |
| 4 | [Matrix inverse formula — general formula statement](#node-wzs7u8f)<br><sub>Công thức ma trận nghịch đảo — phát biểu công thức tổng quát</sub> |
| 5 | [Matrix inverse formula — complexity comparison with cofactor expansion](#node-lf765zq)<br><sub>Công thức ma trận nghịch đảo — so sánh độ phức tạp với khai triển cofactor</sub> |
| 6 | [Matrix inverse formula — algebraic formula versus Gauss-Jordan algorithm](#node-2mry94x)<br><sub>Công thức ma trận nghịch đảo — công thức đại số so với thuật toán Gauss-Jordan</sub> |
| 7 | [Matrix inverse formula — proof (1/5): diagonal entries of ACᵀ](#node-w72jcrf)<br><sub>Công thức ma trận nghịch đảo — chứng minh (1/5): các phần tử chéo của ACᵀ</sub> |
| 8 | [Matrix inverse formula — proof (2/5): row dot cofactor vector](#node-ioonbl1)<br><sub>Công thức ma trận nghịch đảo — chứng minh (2/5): tích vô hướng hàng và vector cofactor</sub> |
| 9 | [Matrix inverse formula — proof (3/5): diagonal is det(A) times identity](#node-rd6esfk)<br><sub>Công thức ma trận nghịch đảo — chứng minh (3/5): đường chéo bằng det(A) nhân đơn vị</sub> |
| 10 | [Matrix inverse formula — proof (4/5): vanishing of off-diagonal entries](#node-en0msau)<br><sub>Công thức ma trận nghịch đảo — chứng minh (4/5): triệt tiêu các phần tử ngoài đường chéo</sub> |
| 11 | [Matrix inverse formula — proof (5/5): duplicate rows explain zero off-diagonals](#node-quj6kqn)<br><sub>Công thức ma trận nghịch đảo — chứng minh (5/5): hai hàng trùng nhau giải thích giá trị 0</sub> |
| 12 | [Matrix inverse formula — proof conclusion: ACᵀ = (det A)I](#node-be2fehm)<br><sub>Công thức ma trận nghịch đảo — kết luận chứng minh: ACᵀ = (det A)I</sub> |
| | **Cramer's rule** · Quy tắc Cramer |
| 13 | [Cramer's rule — motivation from x = A⁻¹b](#node-abqi3zf)<br><sub>Quy tắc Cramer — động lực từ x = A⁻¹b</sub> |
| 14 | [Cramer's rule — definition of matrix B₁](#node-gbs22b6)<br><sub>Quy tắc Cramer — định nghĩa ma trận B₁</sub> |
| 15 | [Cramer's rule — expanding det(B₁) along column 1](#node-7cnkn96)<br><sub>Quy tắc Cramer — khai triển det(B₁) theo cột 1</sub> |
| 16 | [Cramer's rule — connecting det(B₁) to component x₁](#node-blwu4v2)<br><sub>Quy tắc Cramer — kết nối det(B₁) với thành phần x₁</sub> |
| 17 | [Cramer's rule — general formula statement](#node-coo2s1i)<br><sub>Quy tắc Cramer — phát biểu công thức tổng quát</sub> |
| 18 | [Cramer's rule — computational efficiency limitation](#node-l3b6lyp)<br><sub>Quy tắc Cramer — hạn chế về hiệu năng tính toán</sub> |
| | **Determinant as volume of a box** · Định thức dưới dạng thể tích hình hộp |
| 19 | [Determinant as volume — parallelepiped definition](#node-jafa667)<br><sub>Định thức là thể tích — định nghĩa khối hộp hình bình hành</sub> |
| 20 | [Determinant as volume — absolute value for volume](#node-fcnfx5u)<br><sub>Định thức là thể tích — giá trị tuyệt đối cho thể tích</sub> |
| 21 | [Determinant as volume — identity matrix gives unit cube](#node-mq5qt88)<br><sub>Định thức là thể tích — ma trận đơn vị tạo khối lập phương đơn vị</sub> |
| 22 | [Determinant as volume — orthogonal matrix forms rotated unit cube](#node-kk49xji)<br><sub>Định thức là thể tích — ma trận trực giao tạo khối lập phương xoay</sub> |
| 23 | [Determinant as volume — question on determinant of orthogonal matrix](#node-l4fg6tr)<br><sub>Định thức là thể tích — câu hỏi về định thức của ma trận trực giao</sub> |
| 24 | [Determinant as volume — setup from property QᵀQ = I](#node-y4ipjpz)<br><sub>Định thức là thể tích — thiết lập từ tính chất QᵀQ = I</sub> |
| 25 | [Determinant as volume — proof that \|det Q\| = 1](#node-ntyj2ga)<br><sub>Định thức là thể tích — chứng minh \|det Q\| = 1</sub> |
| 26 | [Determinant as volume — verification of scaling property 3a](#node-zeuwz97)<br><sub>Định thức là thể tích — kiểm tra tính chất co giãn 3a</sub> |
| 27 | [Determinant as volume — summary of verified determinant properties](#node-dqa2p3g)<br><sub>Định thức là thể tích — tổng kết các tính chất định thức đã kiểm tra</sub> |
| 28 | [Determinant as volume — additivity property 3b reference](#node-o36b0qb)<br><sub>Định thức là thể tích — tham khảo tính chất cộng tính 3b</sub> |
| | **Determinant for area of triangles and polygons** · Định thức tính diện tích tam giác và đa giác |
| 29 | [Area formulas — area of parallelogram and triangle from origin](#node-dim445n)<br><sub>Công thức diện tích — diện tích hình bình hành và tam giác từ gốc tọa độ</sub> |
| 30 | [Area formulas — area of arbitrary triangle not at origin](#node-9tkvivp)<br><sub>Công thức diện tích — diện tích tam giác bất kỳ không tại gốc tọa độ</sub> |

</details>

---

<a id="node-b0bcyt0"></a>

<br>

<a id="node-p4s9ti9"></a>

## Introduction — lecture overview
<sub>Mở đầu — tổng quan bài giảng</sub>

<p align="center"><kbd><img src="assets/0ur86xq5nh7r.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này ta sẽ tiếp tục vể determinant. Công thức của
> det của inverse matrix. Học về Crammer Rule, và  cuối
> cùng là ý nghĩa của determinant

<br>

<a id="node-tb42dnd"></a>

### Matrix inverse formula — 2x2 case and determinant relation
<sub>Công thức ma trận nghịch đảo — trường hợp 2x2 và liên hệ định thức</sub>

<p align="center"><kbd><img src="assets/8kpgd6q152x.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên gs nói về **công thức inverse của một 2x2**
> matrix. Thì ta thấy **1/(ad-bc)** chính là **1/det A** từ đó
> nhận thấy sự hợp lí, vì **nếu A⁻¹ tồn tại thì det A mới
> khác 0**
>
>
>
> Có thể hiểu gs nói khơi khơi công thức det của inverse
> matrix 2x2 là bởi học sinh có thể đã được dạy từ high
> school.
>
>
>
> Còn lí do det(A⁻¹) = 1 / det(A). Là bởi vì, ta đã chứng
> minh nếu A invertible: AA⁻¹ = I, thì dựa vào tính chất #9
> det(AB) = det(A)*det(B) nên det(AA⁻¹) = det(A)*det(A⁻¹)
> ⇔ det(A)*det(A⁻¹) = 1 ⇒ det(A⁻¹) = 1/det(A)

<br>

<a id="node-wnhap87"></a>

#### Matrix inverse formula — 2x2 inverse entries as cofactors
<sub>Công thức ma trận nghịch đảo — các phần tử nghịch đảo 2x2 là phần phụ đại số</sub>

<p align="center"><kbd><img src="assets/9zvvn9gff8l.png" width="80%"></kbd></p>

> [!NOTE]
> gs chỉ ra rằng, **matrix [d, -b; -c a]** **chính là các cofactor**.
>
>
>
> Cụ thể d chính là cofactor của A11, (-c) chính là cofactor
> của A21, và ta nhớ nó có dấu (-) là vì i+j = 2+1 = 3 là số
> lẻ

<br>

<a id="node-wzs7u8f"></a>

##### Matrix inverse formula — general formula statement
<sub>Công thức ma trận nghịch đảo — phát biểu công thức tổng quát</sub>

<p align="center"><kbd><img src="assets/3hjafy8fdaq.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có công thức của **A⁻¹ = (1 / det A) Cᵀ**
>
>
>
> với **C cofactor matrix**

<br>

<a id="node-lf765zq"></a>

###### Matrix inverse formula — complexity comparison with cofactor expansion
<sub>Công thức ma trận nghịch đảo — so sánh độ phức tạp với khai triển cofactor</sub>

<p align="center"><kbd><img src="assets/y9xe97h1se.png" width="80%"></kbd></p>

> [!NOTE]
> Như đã biết ở bài trước, việc **tính det A với công thức
> tổng quát** liên quan đến việc **tính các phép nhân giữa n
> components**. Còn việc tính các cofactor thì ta nhớ cofactor
> chính là (+/-) det của matrix nhỏ hơn nên sẽ liên quan đến
> việc tính các phép tính **nhân giữa (n-1) component**

<br>

<a id="node-2mry94x"></a>

###### Matrix inverse formula — algebraic formula versus Gauss-Jordan algorithm
<sub>Công thức ma trận nghịch đảo — công thức đại số so với thuật toán Gauss-Jordan</sub>

<p align="center"><kbd><img src="assets/76uexz2i499.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhắc lại hồi trước ta **tìm inverse matrix** bằng cách
> **ghép matrix I vào bên phải matrix A** (gọi là augmented
> matrix) và **thực hiện elimination để biến A thành I** thì
> **khi đó I sẽ trở thành E** và **nó chính là A⁻¹ (đương
> nhien với điều kiện matrix A invertible)**
>
>
>
> Thì bây giờ ta thấy công thức của inverse **dưới dạng
> công thức** thay vì **algorithm** mô tả ở trên

<br>

<a id="node-w72jcrf"></a>

###### Matrix inverse formula — proof (1/5): diagonal entries of ACᵀ
<sub>Công thức ma trận nghịch đảo — chứng minh (1/5): các phần tử chéo của ACᵀ</sub>

<p align="center"><kbd><img src="assets/i7cpe56neu.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói tuy vậy ta sẽ **cần chứng minh** lại nó, bằng cách
> **chứng minh AA⁻¹ = I**  thế thì khi ghi ra ta có thể thấy,
> kết qủa A(Cᵀ) đương nhiên là matrix nxn. Và hãy nói về
> phần tử [1,1] của kết qủa. Nó sẽ là **dot product của hàng 1
> matrix A** [a11, ....a1n] và **cột 1 matrix Cᵀ** [c11 c12..c1n]
>
>
>
> Và nó là **các cofactor của các phần tử a11, a12...a1n**. 
>
>
>
> Thế thì theo công thức det của matrix theo cofactor formula, 
> thì nếu tính det A theo cofactor formula bằng cách sử dụng
> hàng 1, thì ta sẽ nhân từng phần tử của hàng 1 (a11, a12..)
> với các cofactor (c11, c12,...) (cofactor là gì thì biết rồi, chính
> là det của matrix nhỏ hơn khi bỏ đi cột và hàng tương ứng
> từ matrix gốc)
>
>
>
> Và khi làm vậy thì chính là lấy hàng 1 của A dot product cột 1 
> của Cᵀ. Vậy phần tử [1,1] của matrix kết quả **chính là det A**.
>
>
>
> Và **tương tự như vậy** các **phần tử khác trên đường
> chéo của matrix kết quả** cũng là dot product giữa một row
> của matrix A với vector cofactor cuả nó. Nên **cũng có giá
> trị là các det A**

<br>

<a id="node-ioonbl1"></a>

###### Matrix inverse formula — proof (2/5): row dot cofactor vector
<sub>Công thức ma trận nghịch đảo — chứng minh (2/5): tích vô hướng hàng và vector cofactor</sub>

<p align="center"><kbd><img src="assets/9spxhind01.png" width="80%"></kbd></p>

> [!NOTE]
> đúng vậy, ta xem lại cofactor formula, thì
> nó chính là dot product của một row và
> vector cofactors của nó

<br>

<a id="node-rd6esfk"></a>

###### Matrix inverse formula — proof (3/5): diagonal is det(A) times identity
<sub>Công thức ma trận nghịch đảo — chứng minh (3/5): đường chéo bằng det(A) nhân đơn vị</sub>

<p align="center"><kbd><img src="assets/qlrqp118e3a.png" width="80%"></kbd></p>

> [!NOTE]
> do đó ta có **đường chéo của
> matrix kết quả đều là det A**

<br>

<a id="node-en0msau"></a>

###### Matrix inverse formula — proof (4/5): vanishing of off-diagonal entries
<sub>Công thức ma trận nghịch đảo — chứng minh (4/5): triệt tiêu các phần tử ngoài đường chéo</sub>

<p align="center"><kbd><img src="assets/qmlr2mtsbn.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta **còn phải chứng minh tại sao** khi dùng **một row
> dot product với một vector cofactor của row khác** không
> phải của row đó thì ta lại có **zero**?

<br>

<a id="node-quj6kqn"></a>

###### Matrix inverse formula — proof (5/5): duplicate rows explain zero off-diagonals
<sub>Công thức ma trận nghịch đảo — chứng minh (5/5): hai hàng trùng nhau giải thích giá trị 0</sub>

<p align="center"><kbd><img src="assets/n9pc8ynk1hl.png" width="80%"></kbd></p>

> [!NOTE]
> Gs quay lại xem xét 2x2 matrix này, thì ta có thể thấy **nếu
> nhân row 1 với vector cofactor của row 2** (tức là cột 2 của
> Cᵀ) thì ta sẽ thấy mình **đang tính det (theo cofactor
> formula) của matrix mà hai row đều là [a b]**. Đương nhiên
> đó là singular matrix và do đó **det = 0**
>
>
>
> Mấu chốt để hiểu là: cofactor của row 1 (= [a, b]), là ta
> đang tính det của matrix nhỏ "**làm từ các row khác**". Thế
> thì **nếu** **cofactor của row 1 cũng "là a, b" (tức có các giá
> trị a, b, không nói đến dấu)** thì điều này đương nhiên
> c**hứng tỏ các row khác cũng có gía trị bằng với row 1. 
>
>
>
> → ta đang tính det của matrix có ít nhất 2 row giống nhau**

<br>

<a id="node-be2fehm"></a>

###### Matrix inverse formula — proof conclusion: ACᵀ = (det A)I
<sub>Công thức ma trận nghịch đảo — kết luận chứng minh: ACᵀ = (det A)I</sub>

<p align="center"><kbd><img src="assets/urb402ayptf.png" width="80%"></kbd></p>

> [!NOTE]
> do đó, ta hiểu rằng matrix
> kết quả sẽ là **det A * I**
>
>
>
> Và do đó A(Cᵀ) = (detA)I
>
>
>
> Nhân hai vế cho A⁻¹ ta có:
>
>
>
> A⁻¹A(Cᵀ) = (detA)IA⁻¹ = (detA)A⁻¹
>
>
>
> ⇔ Cᵀ = detA A⁻¹
>
>
>
> ⇔ **A⁻¹ = Cᵀ / det A
>
>
>
> Và đây chính là công thức giúp tính A⁻¹**

<br>

<a id="node-abqi3zf"></a>

###### Cramer's rule — motivation from x = A⁻¹b
<sub>Quy tắc Cramer — động lực từ x = A⁻¹b</sub>

<p align="center"><kbd><img src="assets/0b5zghss49e4.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp theo **ứng dụng thứ hai** khi ta đã có công thức
> của A⁻¹ đó là ta **dùng nó trong solution của Ax = b** ⇔
> **x = A⁻¹ b = (1/det A) Cᵀb**
>
>
>
> Thế thì gs đề nghị ta **xét hai component x1, x2 trước**.
>
>
>
> Gs cho rằng ta đang **tính một phép nhân giữa các
> cofactor (từ Cᵀ)** và **các number (từ b)** thì **ta luôn đang
> tính determinant của một matrix nào đó.**
>
>
>
> Ta gọi nó là **B1, B2**
>
>
>
> Và đó cũng là **Cramer's Rule.**

<br>

<a id="node-gbs22b6"></a>

###### Cramer's rule — definition of matrix B₁
<sub>Quy tắc Cramer — định nghĩa ma trận B₁</sub>

<p align="center"><kbd><img src="assets/ok1dt9oaej.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì **matrix B1** chính là
> **matrix A thay cột 1 bởi b**

<br>

<a id="node-7cnkn96"></a>

###### Cramer's rule — expanding det(B₁) along column 1
<sub>Quy tắc Cramer — khai triển det(B₁) theo cột 1</sub>

<p align="center"><kbd><img src="assets/3ztosr79xa5.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đó det B1 ta sẽ tính theo cofactor formula theo **col1** sẽ
> là **b1 × det(X)** + **b2*[-detY]** + ....và det X chính là cofactor
> của a11, kí hiệu **C11**. và det Y chính là cofactor của a21,
> kí hiệu **C21**.
>
>
>
> Vậy thì det B1 là dot product của vector **b = [b1 b2....]** và
> **vector cofactor [C11 C21....]** thì nó **chính là row1 của C**

<br>

<a id="node-blwu4v2"></a>

###### Cramer's rule — connecting det(B₁) to component x₁
<sub>Quy tắc Cramer — kết nối det(B₁) với thành phần x₁</sub>

<p align="center"><kbd><img src="assets/7ga8z9z7m93.png" width="80%"></kbd></p>

<br>

<a id="node-coo2s1i"></a>

###### Cramer's rule — general formula statement
<sub>Quy tắc Cramer — phát biểu công thức tổng quát</sub>

<p align="center"><kbd><img src="assets/l11rbrq60l9.png" width="80%"></kbd></p>

> [!NOTE]
> Và khái quát **B_j** là **matrix replace cột j của A bởi b**. Và
> **det B_j chia cho det A chính là x_j
>
>
>
> (nhắc lại x là solution của Ax = b)**

<br>

<a id="node-l3b6lyp"></a>

###### Cramer's rule — computational efficiency limitation
<sub>Quy tắc Cramer — hạn chế về hiệu năng tính toán</sub>

<p align="center"><kbd><img src="assets/arn57583w4e.png" width="80%"></kbd></p>

> [!NOTE]
> khúc này gs nói về **tác dụng của Cramer's rule trong thực
> tế khá hạn chế**, khi nó yêu cầu ta **phải tính rất nhiều
> determinant**

<br>

<a id="node-jafa667"></a>

###### Determinant as volume — parallelepiped definition
<sub>Định thức là thể tích — định nghĩa khối hộp hình bình hành</sub>

<p align="center"><kbd><img src="assets/t35u2zuna0f.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs sẽ nói về **ý nghĩa của determinant**, thực chất
> chính là **volume của một box**. Lấy ví dụ là matrix A có 3
> row sẽ tạo nên một box (**hình hộp** - **parallelepiped**).
> Thì **det của A chính là thể tích của cái box** này. Mỗi nắp
> của nó là một hình bình hành

<br>

<a id="node-fcnfx5u"></a>

###### Determinant as volume — absolute value for volume
<sub>Định thức là thể tích — giá trị tuyệt đối cho thể tích</sub>

<p align="center"><kbd><img src="assets/iqoonunexdk.png" width="80%"></kbd></p>

> [!NOTE]
> và đương nhiên **thể tích thì không âm** nên
> đúng hơn là **trị tuyệt đối của det A**

<br>

<a id="node-mq5qt88"></a>

###### Determinant as volume — identity matrix gives unit cube
<sub>Định thức là thể tích — ma trận đơn vị tạo khối lập phương đơn vị</sub>

<p align="center"><kbd><img src="assets/k2yfng2ckzh.png" width="80%"></kbd></p>

> [!NOTE]
> khi **A là I** thì dễ thấy cái box nó chính là một **Cube** -
> hình **lập phương cạnh = 1**. Vì **3 row vector của A lúc
> này chính là 3 unit vector**

<br>

<a id="node-kk49xji"></a>

###### Determinant as volume — orthogonal matrix forms rotated unit cube
<sub>Định thức là thể tích — ma trận trực giao tạo khối lập phương xoay</sub>

<p align="center"><kbd><img src="assets/viqay0437r.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho rằng **để chứng minh determinant thực ra là thể
> tích** thì ta **chỉ cần xét lại các properties** xem nó có
> đúng hay không thôi. Thì với **Identity det = 1 cho thấy
> đúng là nó chính là thể tích của hình lập phương đơn vị**
>
>
>
> Vậy thì với **orthogonal matrix Q**. Chú ý rằng, đã nói
> orthogonal matrix tức là **các columns của nó
> orthonormal** và matrix **Square**, vì nếu chỉ các cols
> của matrix orthonormal nhưng matrix không square thì
> không gọi là orthogonal matrix
>
>
>
> (mà dù sao trong đây ta đang luôn xét matrix Square rồi,
> trong phạm vi determinant, và eigenvector thì chỉ áp dụng
> với square matrix)
>
>
>
> Thế thì gs hỏi box của nó là gì: Dễ thấy nó **cũng là 1
> cube** luôn, và c**ũng có các cạnh = 1** (vì các row hay
> cols là các vector có unit norm) Có điều, **nó không "nằm
> ngay góc" như box của Identity matrix**, mà nó xoay một
> góc nào đó

<br>

<a id="node-l4fg6tr"></a>

###### Determinant as volume — question on determinant of orthogonal matrix
<sub>Định thức là thể tích — câu hỏi về định thức của ma trận trực giao</sub>

<p align="center"><kbd><img src="assets/d1b5xf1rkx.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì gs hỏi: **determinant của Q bằng mấy**?, hay, nó **có
> bằng 1 không** vì rõ ràng box của Q cũng là cube có
> volume = 1

<br>

<a id="node-y4ipjpz"></a>

###### Determinant as volume — setup from property QᵀQ = I
<sub>Định thức là thể tích — thiết lập từ tính chất QᵀQ = I</sub>

<p align="center"><kbd><img src="assets/pbqapqzb5n.png" width="80%"></kbd></p>

> [!NOTE]
> O**rthogonal matrix sẽ có tính chất là QᵀQ = I**, gs hỏi rằng
> **tại sao det của nó bằng 1**

<br>

<a id="node-ntyj2ga"></a>

###### Determinant as volume — proof that |det Q| = 1
<sub>Định thức là thể tích — chứng minh |det Q| = 1</sub>

<p align="center"><kbd><img src="assets/ewrt94nuoni.png" width="80%"></kbd></p>

> [!NOTE]
> đó là vì ta sẽ **lấy det ở hai vế:** **det QᵀQ = det I** (điều
> này có gì đâu khó hiểu, A = B thì det A = det B**)**
>
>
>
> ⇔ det Qᵀ * det Q = 1 (áp dụng product rule: det AB = det
> A * det B, để có det (Qᵀ)Q = det Qᵀ * det Q)
>
>
>
> ⇔ [det Q ]² = 1 (mà det A = det Aᵀ nên det Qᵀ = det Q)
>
>
>
> ⇔ **det Q = +- 1** ⇒ thỏa mãn **volume của Q là |det Q| = 1
>
>
>
> Đồng thời qua đây mình cũng biết det Q = +/- 1**

<br>

<a id="node-zeuwz97"></a>

###### Determinant as volume — verification of scaling property 3a
<sub>Định thức là thể tích — kiểm tra tính chất co giãn 3a</sub>

<p align="center"><kbd><img src="assets/iann4ku5ogf.png" width="80%"></kbd></p>

> [!NOTE]
> Và khi **ta nhân 2 một cạnh**, **giữ nguyên các cạnh kia** thì
> volume sẽ nhân 2. Thế thì cái này tương ứng với property
> 3a khi ta **scale một row với α thì det cũng scale theo
> factor α**

<br>

<a id="node-dqa2p3g"></a>

###### Determinant as volume — summary of verified determinant properties
<sub>Định thức là thể tích — tổng kết các tính chất định thức đã kiểm tra</sub>

<p align="center"><kbd><img src="assets/ss45tphyjvr.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: vậy là ta đã thấy điều này thỏa mãn properties 1,2,
> 3a. Giờ ta cần 3b nữa là xong

<br>

<a id="node-o36b0qb"></a>

###### Determinant as volume — additivity property 3b reference
<sub>Định thức là thể tích — tham khảo tính chất cộng tính 3b</sub>

<p align="center"><kbd><img src="assets/6d7zcfugmlc.png" width="80%"></kbd></p>

> [!NOTE]
> và gs vì hết giờ nên đề
> nghị ta đọc trong sách

<br>

<a id="node-dim445n"></a>

###### Area formulas — area of parallelogram and triangle from origin
<sub>Công thức diện tích — diện tích hình bình hành và tam giác từ gốc tọa độ</sub>

<p align="center"><kbd><img src="assets/oayqjfp7fzi.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, với det, **ta có công cụ để tính volume, area rất
> tiện,** **bất kì khi nào ta có tọa độ của các đỉnh hình bình
> hành hoặc tam giác**, ta **có thể tính volumne hoăc area
> bằng cách tính det của matrix tương ứng.**  (với tam giác
> thì tính det của hình bình hành và chia 2)
>
>
>
> Thật ra với 2D vector thì trong 18.02 có nói về det của hai
> vector, và ý nghĩa của nó là diện tích hình bình hành tạo
> bởi hai vector đó

<br>

<a id="node-9tkvivp"></a>

###### Area formulas — area of arbitrary triangle not at origin
<sub>Công thức diện tích — diện tích tam giác bất kỳ không tại gốc tọa độ</sub>

<p align="center"><kbd><img src="assets/egniklvswzr.png" width="80%"></kbd></p>

> [!NOTE]
> Và **nếu đỉnh tam giác không nằm tại 0** thì ta sẽ tính det
> của matrix này. Xem sách để hiểu thêm.

<br>


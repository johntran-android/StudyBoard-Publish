# Lecture 16: Projection Matrices And Least Squares

📊 **Progress:** `38` Notes | `43` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**40 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 40 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Extreme cases of projection matrices** · Các trường hợp đặc biệt của ma trận chiếu |
| 1 | [Extreme cases — recap of projection matrix formula](#node-cseeud1)<br><sub>Trường hợp đặc biệt — nhắc lại công thức ma trận chiếu</sub> |
| 2 | [Extreme cases — projection formula recap continued](#node-k5ojfq0)<br><sub>Trường hợp đặc biệt — tiếp tục nhắc lại công thức chiếu</sub> |
| 3 | [Extreme cases — geometric intuition for b in C(A) and b ⟂ C(A)](#node-6a96qa7)<br><sub>Trường hợp đặc biệt — trực giác hình học khi b in C(A) và b ⟂ C(A)</sub> |
| 4 | [Extreme cases — algebraic verification of Pb = b and Pb = 0](#node-yg6paoj)<br><sub>Trường hợp đặc biệt — kiểm chứng đại số Pb = b và Pb = 0</sub> |
| 5 | [Extreme cases — verification summary](#node-he5ncdf)<br><sub>Trường hợp đặc biệt — tổng kết kiểm chứng</sub> |
| | **Projection onto the left nullspace and matrix I - P** · Phép chiếu lên left nullspace và ma trận I - P |
| 6 | [Matrix I - P — orthogonal decomposition b = p + e into C(A) and N(Aᵀ)](#node-kov66sh)<br><sub>Ma trận I - P — phân tích trực giao b = p + e vào C(A) và N(Aᵀ)</sub> |
| 7 | [Matrix I - P — projecting onto the left nullspace with I - P](#node-3b7wnzq)<br><sub>Ma trận I - P — chiếu lên left nullspace bằng ma trận I - P</sub> |
| 8 | [Matrix I - P — symmetry and idempotence properties of I - P](#node-j2e9bro)<br><sub>Ma trận I - P — tính chất đối xứng và lũy đẳng của I - P</sub> |
| | **Least squares fitting and the two geometric pictures** · Khớp bình phương cực tiểu và hai hình ảnh hình học |
| 9 | [Least squares problem — motivation: finding the best-fit line](#node-w9nkjfp)<br><sub>Bài toán bình phương cực tiểu — động lực: tìm đường thẳng khớp nhất</sub> |
| 10 | [Least squares problem — best approximate solution when Ax = b has no solution](#node-4kbw1yf)<br><sub>Bài toán bình phương cực tiểu — nghiệm xấp xỉ tốt nhất khi Ax = b vô nghiệm</sub> |
| 11 | [Least squares problem — defining the sum of squared errors](#node-f0131ga)<br><sub>Bài toán bình phương cực tiểu — định nghĩa tổng bình phương sai số</sub> |
| 12 | [Least squares problem — connection to linear regression in statistics](#node-qybrvyy)<br><sub>Bài toán bình phương cực tiểu — liên hệ với hồi quy tuyến tính trong thống kê</sub> |
| 13 | [Least squares problem — squared errors and sensitivity to outliers](#node-eth529a)<br><sub>Bài toán bình phương cực tiểu — sai số bình phương và độ nhạy với ngoại lai</sub> |
| 14 | [Least squares problem — assumption of data without outliers](#node-01672jn)<br><sub>Bài toán bình phương cực tiểu — giả định dữ liệu không có điểm ngoại lai</sub> |
| 15 | [Least squares problem — vertical errors e_i in the data space](#node-7674oyq)<br><sub>Bài toán bình phương cực tiểu — sai số thẳng đứng e_i trong không gian dữ liệu</sub> |
| 16 | [Least squares problem — replacing b with solvable projection vector p](#node-zgpgk6i)<br><sub>Bài toán bình phương cực tiểu — thay b bằng vector hình chiếu p để giải được</sub> |
| 17 | [Least squares problem — first picture: fitting line in 2D data space](#node-onzn0v0)<br><sub>Bài toán bình phương cực tiểu — hình ảnh thứ nhất: đường thẳng trong không gian 2D</sub> |
| 18 | [Least squares problem — second picture: projection onto C(A) in R^m](#node-9n4dt3v)<br><sub>Bài toán bình phương cực tiểu — hình ảnh thứ hai: phép chiếu lên C(A) trong R^m</sub> |
| | **Normal equations and fitting a line to data** · Hệ phương trình chuẩn và khớp đường thẳng dữ liệu |
| 19 | [Normal equations — derivation of AᵀAx̂ = Aᵀb from orthogonality](#node-gpz01cc)<br><sub>Hệ phương trình chuẩn — suy dẫn AᵀAx̂ = Aᵀb từ tính trực giao</sub> |
| 20 | [Normal equations — symmetry and invertibility of matrix AᵀA](#node-nir3uvv)<br><sub>Hệ phương trình chuẩn — tính đối xứng và khả nghịch của ma trận AᵀA</sub> |
| 21 | [Normal equations — example: setting up 2x2 system for 3 data points](#node-rigclww)<br><sub>Hệ phương trình chuẩn — ví dụ: lập hệ 2x2 cho 3 điểm dữ liệu</sub> |
| 22 | [Normal equations — alternative derivation via calculus partial derivatives](#node-rpxfd96)<br><sub>Hệ phương trình chuẩn — cách suy dẫn khác bằng đạo hàm riêng trong giải tích</sub> |
| 23 | [Normal equations — equivalence between calculus and linear projection](#node-jmdgmei)<br><sub>Hệ phương trình chuẩn — sự tương đương giữa giải tích và phép chiếu tuyến tính</sub> |
| 24 | [Normal equations — example: solving the 2x2 system for coefficients C and D](#node-078cpvr)<br><sub>Hệ phương trình chuẩn — ví dụ: giải hệ 2x2 tìm hệ số C và D</sub> |
| 25 | [Normal equations — example: resulting best-fit line equation](#node-81mcedt)<br><sub>Hệ phương trình chuẩn — ví dụ: phương trình đường thẳng khớp nhất thu được</sub> |
| 26 | [Normal equations — example: computing projection p and error vector e](#node-f4eju4e)<br><sub>Hệ phương trình chuẩn — ví dụ: tính vector hình chiếu p và vector sai số e</sub> |
| 27 | [Normal equations — example: verifying orthogonality p ⟂ e and e ⟂ C(A)](#node-6eofzkb)<br><sub>Hệ phương trình chuẩn — ví dụ: kiểm tra trực giao p ⟂ e và e ⟂ C(A)</sub> |
| 28 | [Normal equations — contrasting line coefficients with vector components](#node-qaulzr2)<br><sub>Hệ phương trình chuẩn — phân biệt hệ số đường thẳng và thành phần vector</sub> |
| 29 | [Normal equations — summary of least squares solution method](#node-ld4nqy7)<br><sub>Hệ phương trình chuẩn — tổng kết phương pháp giải bình phương cực tiểu</sub> |
| | **Invertibility of AᵀA for independent columns** · Tính khả nghịch của AᵀA khi các cột độc lập |
| 30 | [Invertibility of AᵀA — motivation: checking when AᵀA is invertible](#node-taomu1c)<br><sub>Tính khả nghịch của AᵀA — động lực: khảo sát điều kiện AᵀA khả nghịch</sub> |
| 31 | [Invertibility of AᵀA — statement: independent columns of A imply AᵀA invertible](#node-lsrpf0x)<br><sub>Tính khả nghịch của AᵀA — phát biểu: các cột của A độc lập thì AᵀA khả nghịch</sub> |
| 32 | [Invertibility of AᵀA — proof (1/4): strategy showing AᵀAx = 0 implies x = 0](#node-erki4wx)<br><sub>Tính khả nghịch của AᵀA — chứng minh (1/4): chiến lược chỉ ra AᵀAx = 0 suy ra x = 0</sub> |
| 33 | [Invertibility of AᵀA — proof (2/4): multiplying by xᵀ to obtain xᵀAᵀAx = 0](#node-m61e6dh)<br><sub>Tính khả nghịch của AᵀA — chứng minh (2/4): nhân xᵀ để có xᵀAᵀAx = 0</sub> |
| 34 | [Invertibility of AᵀA — proof (3/4): equating \|\|Ax\|\|² = 0 to conclude Ax = 0](#node-54qkul5)<br><sub>Tính khả nghịch của AᵀA — chứng minh (3/4): biến đổi \|\|Ax\|\|² = 0 để suy ra Ax = 0</sub> |
| 35 | [Invertibility of AᵀA — proof (4/4): independent columns guarantee x = 0](#node-ho17455)<br><sub>Tính khả nghịch của AᵀA — chứng minh (4/4): các cột độc lập tuyến tính dẫn tới x = 0</sub> |
| 36 | [Invertibility of AᵀA — summary: N(AᵀA) = N(A) = {0} implies invertibility](#node-jpltfxn)<br><sub>Tính khả nghịch của AᵀA — tổng kết: N(AᵀA) = N(A) = {0} dẫn tới tính khả nghịch</sub> |
| 37 | [Invertibility of AᵀA — application: confirming AᵀA is invertible in the example](#node-4cpzh0f)<br><sub>Tính khả nghịch của AᵀA — ứng dụng: xác nhận AᵀA khả nghịch trong ví dụ</sub> |
| | **Introduction to orthonormal vectors and bases** · Giới thiệu về các vector và cơ sở trực chuẩn |
| 38 | [Orthonormal vectors — preview: orthogonal columns guarantee linear independence](#node-qq18y6p)<br><sub>Vector trực chuẩn — giới thiệu: các cột trực giao luôn độc lập tuyến tính</sub> |
| 39 | [Orthonormal vectors — example: orthogonal unit vectors](#node-5k1xpy3)<br><sub>Vector trực chuẩn — ví dụ: các vector đơn vị trực giao</sub> |
| 40 | [Orthonormal vectors — outlook: advantages of choosing an orthonormal basis](#node-ohso8c3)<br><sub>Vector trực chuẩn — hướng tiếp cận: ưu điểm khi chọn cơ sở trực chuẩn</sub> |

</details>

---

<a id="node-cp1tmdc"></a>

<br>

<a id="node-cseeud1"></a>

## Extreme cases — recap of projection matrix formula
<sub>Trường hợp đặc biệt — nhắc lại công thức ma trận chiếu</sub>

<p align="center"><kbd><img src="assets/hzu4ajakxtj.png" width="80%"></kbd></p>

<br>

<a id="node-k5ojfq0"></a>

### Extreme cases — projection formula recap continued
<sub>Trường hợp đặc biệt — tiếp tục nhắc lại công thức chiếu</sub>

<p align="center"><kbd><img src="assets/rocifusoc9.png" width="80%"></kbd></p>

<br>

<a id="node-6a96qa7"></a>

#### Extreme cases — geometric intuition for b in C(A) and b ⟂ C(A)
<sub>Trường hợp đặc biệt — trực giác hình học khi b in C(A) và b ⟂ C(A)</sub>

<p align="center"><kbd><img src="assets/aqub9celwln.png" width="80%"></kbd></p>

> [!NOTE]
> gs đề nghị ta nghĩ về **2 extreme case**:
>
>
> − Nếuvector **b ĐÃ NẰM trong column space** thì khi
> project b lên column space của A (bằng projection matrix
> P) đương nhiên sẽ c**hẳng thay đổi g**ì: **Pb = b**
>
>
> − Nếu vector **b VUÔNG GÓC VỚI cols space của A**,  thì
> dễ thấy sau khi project, ta sẽ **chỉ còn zero vector**. (hình
> dung vector b, và đường thẳng đi qua gốc (vì phải như vậy
> mới là subspace, nhớ không) thì nếu vector b vuông góc
> với đường thẳng, đương nhiên khi project sẽ ngay tại zero,
> tức kết quả projection chỉ là vector zero)

<br>

<a id="node-yg6paoj"></a>

##### Extreme cases — algebraic verification of Pb = b and Pb = 0
<sub>Trường hợp đặc biệt — kiểm chứng đại số Pb = b và Pb = 0</sub>

<p align="center"><kbd><img src="assets/6yu8ojkop13.png" width="80%"></kbd></p>

> [!NOTE]
> Và nhìn vào **Projection** matrix để giải thích hai case này:
>
>
>
> Thử trả lời:
>
>
>
> Khi b thuộc column space của A, đương nhiên có thể ghi là b = Ax (x là vector chứa các coefficient của linear combination các A's columns)
>
>
>
> nên **p** = Pb = A (AᵀA)⁻¹ (AᵀA)x = Ax = **b** 
>
>
>
> (cái (AᵀA)⁻¹ và AᵀA nhân nhau thành I)
>
>
>
> Thành ra kết quả vẫn là b
>
>
>
> Khi b vuông góc với C(A) thì như đã biết nó sẽ thuộc nullspace của Aᵀ (solution của Aᵀy=0). Vậy **Aᵀb = 0**
>
>
>
> Thành ra Pb = A(AᵀA)⁻¹Aᵀb = A(AᵀA)⁻¹ 0 = 0 -&gt; kết quả projection của b lên C(A) ra 0

<br>

<a id="node-he5ncdf"></a>

###### Extreme cases — verification summary
<sub>Trường hợp đặc biệt — tổng kết kiểm chứng</sub>

<p align="center"><kbd><img src="assets/du8at1fllz.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wbb5b0u41t.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct

<br>

<a id="node-kov66sh"></a>

###### Matrix I - P — orthogonal decomposition b = p + e into C(A) and N(Aᵀ)
<sub>Ma trận I - P — phân tích trực giao b = p + e vào C(A) và N(Aᵀ)</sub>

<p align="center"><kbd><img src="assets/rpk5v1zr04l.png" width="80%"></kbd></p>

> [!NOTE]
> Một hình ảnh **rất hay** và cũng có thể hiểu. Khi b nằm trong
> Rm (không gian lớn, chứa cols space của A). Và cols space
> của A, cùng với nullspace của Aᵀ sẽ có tổng dimension là m,
> tức là chúng **hợp lại** sẽ là toàn bộ Rm
>
>
>
> (gọi là C(A) và N(Aᵀ) **ORTHOGONAL** **COMPLEMENT**)
>
>
>
> Vậy thì nếu ta project b lên C(A), để có p NẰM TRÊN C(A), thì
> vì b = p + e **nên phần còn lại - e, CHÍNH LÀ NẰM TRÊN
> NULLSPACE CỦA Aᵀ**
>
>
>
> Mà việc Aᵀe = 0 thể hiện **e vuông góc** **với các row của Aᵀ
> cũng là vuông góc các cột của A**, vì theo hình học, chiếu b
> xuống C(A) để có p thì e = b - p phải vuông góc với C(A), cũng
> đồng nghĩa với việc nó vuông góc với mọi column của A) thì ý
> chính là Aᵀe = 0 cũng thể hiện e là solution của Aᵀy = 0, mà
> theo định nghĩa, đó chính là LEFT NULLSPACE.
>
>
>
> Vậy ý nói, ngay từ định nghĩa đã cho thấy e thuộc left nullspace
> để rồi khi project b lên C(A), để có p thuộc C(A) = Ax̂, và e là b− p thì ta đã tách b thành 2 vector: một thuộc C(A) và một thuộc
> N(Aᵀ)

<br>

<a id="node-3b7wnzq"></a>

###### Matrix I - P — projecting onto the left nullspace with I - P
<sub>Ma trận I - P — chiếu lên left nullspace bằng ma trận I - P</sub>

<p align="center"><kbd><img src="assets/51a8bjtoeg.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs chỉ ra rằng, ta **cũng có một projection matrix
> khác** làm cái việc **project b lên nullspace của Aᵀ N(Aᵀ)**, 
> để có e
>
>
>
> Và projection matrix đó là gì? Đó chính là **I - P**.
>
>
>
> Bởi vì b = p + e suy ra e = b - p = Ib - Pb = **(I - P)b .**

<br>

<a id="node-j2e9bro"></a>

###### Matrix I - P — symmetry and idempotence properties of I - P
<sub>Ma trận I - P — tính chất đối xứng và lũy đẳng của I - P</sub>

<p align="center"><kbd><img src="assets/dwr30lj8o7.png" width="80%"></kbd></p>

> [!NOTE]
> Và khái quát là nếu ta **project b lên một subspace bằng
> matrix P** thì **I - P sẽ là matrix giúp project b lên cái
> subspace vuông góc với cái subspace đầu tiên**
>
>
>
> Và I - P cũng thỏa các tính chất của projection matrix:
> **(I-P)ᵀ = I-P** , (**I-P)**2 = I-P**

<br>

<a id="node-w9nkjfp"></a>

###### Least squares problem — motivation: finding the best-fit line
<sub>Bài toán bình phương cực tiểu — động lực: tìm đường thẳng khớp nhất</sub>

<p align="center"><kbd><img src="assets/yntqh9bbw7e.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ta sẽ tiếp tục dùng **projection matrix** để **giải bài
> toán least square** này: **Tìm đường thẳng** sao cho **giảm
> thiểu error** khi tìm cách đi qua 3 điểm này
>
>
>
> Nhắc lại rằng ta đang ở **trong tình huống** mà **không thể
> tìm được C,D sao cho đường thẳng đi qua hẳn 3 điểm**.
>
>
>
> Mà biểu hiện là ta có **Ax=b với A có nhiều row hơn cols
> (khiến C(A) không bao trùm Rm)** và **b lại không nằm
> trong cols space**, dẫn đến không thể solve được.
>
>
>
> Nhưng ta sẽ **cố gắng làm tốt nhất có thể**, bằng cách
> **project b lên colums space của A**, mang ý nghĩa là **tìm
> điểm p nằm trong C(A) sao cho nó gần nhất với b**.
>
>
>
> Để rồi ta **tìm solution của bài toán Ax̂ = p** (vốn lúc này đã
> có thể **solvable do p đã nằm trong C(A)**) thì solution đó là
> một **solution của bài toán gần nhất** với bài toán đầu
> không thể giải.
>
>
>
> Trong trường hợp này C, D không thể tìm được, thì thông
> qua việc giải bài toán gần nhất, ta **tìm đường thẳng đi sát
> nhất** với các điểm, tối thiểu được error

<br>

<a id="node-4kbw1yf"></a>

###### Least squares problem — best approximate solution when Ax = b has no solution
<sub>Bài toán bình phương cực tiểu — nghiệm xấp xỉ tốt nhất khi Ax = b vô nghiệm</sub>

<p align="center"><kbd><img src="assets/undl59rhyxp.png" width="80%"></kbd></p>

> [!NOTE]
> Chỗ này để ý gs ghi sai, b phải là [1,2,2].
>
>
>
> Nhưng như bài trước kết thúc khi đang nói rằng ta có
> matrix A cao ốm thế này, b không nằm trong C(A) nên Ax=b
> không có solution.
>
>
>
> Vậy thì như gs nói, ta **không có solution**, nhưng ta **có
> thể có "best solution"** - là **c^, d^ sao cho minimize error**

<br>

<a id="node-f0131ga"></a>

###### Least squares problem — defining the sum of squared errors
<sub>Bài toán bình phương cực tiểu — định nghĩa tổng bình phương sai số</sub>

<p align="center"><kbd><img src="assets/mgxiqjbn6l.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/owcej2rvnxl.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng có 2 hình ảnh để ta **nghĩ về error**.
>
>
>
> Một là, error là **các sai sót khi ta dùng best solution** -
> least square lin, tức **là phần "sai khác" giữa nó (Ax)** và
> **giá trị b** thực tế. Ta sẽ định nghĩa error là **tổng bình
> phương các error**

<br>

<a id="node-qybrvyy"></a>

###### Least squares problem — connection to linear regression in statistics
<sub>Bài toán bình phương cực tiểu — liên hệ với hồi quy tuyến tính trong thống kê</sub>

<p align="center"><kbd><img src="assets/0dzov6qi2g67.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói thêm trong **statistic**, đây là
> bài toán **linear regression.**

<br>

<a id="node-eth529a"></a>

###### Least squares problem — squared errors and sensitivity to outliers
<sub>Bài toán bình phương cực tiểu — sai số bình phương và độ nhạy với ngoại lai</sub>

<p align="center"><kbd><img src="assets/896w0mldn1v.png" width="80%"></kbd></p>

> [!NOTE]
> Và trong statistic người ta **quan tâm đến outlier**, vì **chỉ
> cần 1 outlier** nó sẽ **khiến kết quả bị lệch rất đáng kể**.
>
>
>
> Do đó người ta dùng **squared error để detect outlier**.

<br>

<a id="node-01672jn"></a>

###### Least squares problem — assumption of data without outliers
<sub>Bài toán bình phương cực tiểu — giả định dữ liệu không có điểm ngoại lai</sub>

<p align="center"><kbd><img src="assets/rgoez2labh.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ giả sử là
> không có outlier

<br>

<a id="node-7674oyq"></a>

###### Least squares problem — vertical errors e_i in the data space
<sub>Bài toán bình phương cực tiểu — sai số thẳng đứng e_i trong không gian dữ liệu</sub>

<p align="center"><kbd><img src="assets/ecnx0tlrqy.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng trong picture thứ nhất này, ta có thể
> **gọi p1, p2, p3 là các điểm trên line**.
>
>
>
> Và **khoảng cách từ p1 đến b1** là **error 1 (e1)**, tương
> tự ta có e2, e3

<br>

<a id="node-zgpgk6i"></a>

###### Least squares problem — replacing b with solvable projection vector p
<sub>Bài toán bình phương cực tiểu — thay b bằng vector hình chiếu p để giải được</sub>

<p align="center"><kbd><img src="assets/utn8v62sfw8.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs hỏi là: **3 điểm p1, p2, p3 là gì**?
>
>
>
> Gs: Nó là **3 điểm nằm trên line**, phải không.
>
>
>
> Và hãy nhìn **matrix này**, **bên phải** của 3 equation, ta có
> **b1, b2, b3**
>
>
>
> Và chính **vì b có giá trị như vậy**, nên nó tạo ra **3 ĐIỂM
> KHÔNG NẰM TRÊN ĐƯỜNG THẲNG**. NÊN TA KHÔNG
> THỂ TÌM  ĐƯỢC C, D GIÚP VẼ RA ĐƯỜNG THẰNG ĐI
> QUA CẢ 3 ĐIỂM ĐƯỢC.
>
>
>
> Gs nói tiếp, thế thì SẼ NHƯ THẾ NÀO NẾU TÔI ĐỂ P1, P2,
> P3 VÀO ĐÂY, THÌ KHI ĐÓ, CÓ THỂ TÌM RA C, D ĐƯỢC
> HAY, CÓ THỂ VẼ MỘT ĐƯỜNG THẲNG QUA P1, P2, P3
> được. Hay nói cách khác, CÓ THỂ SOLVE ĐƯỢC
> EQUATION SYSTEM
>
>
>
> (chú ý gs đang dùng b1, b2, b3 chỉ giá trị của bên phải của
> equation, cũng là tên của mấy cái điểm trong đồ thị)

<br>

<a id="node-onzn0v0"></a>

###### Least squares problem — first picture: fitting line in 2D data space
<sub>Bài toán bình phương cực tiểu — hình ảnh thứ nhất: đường thẳng trong không gian 2D</sub>

<p align="center"><kbd><img src="assets/2sf5fbt02wy.png" width="80%"></kbd></p>

> [!NOTE]
> Và bởi vì p1, p2, p3 đã nằm trong đường thẳng y = C + Dt
> và vector P = (p1, p2, p3) khi đó **ĐÃ NẰM TRONG COLUMN
> SPACE CỦA  MATRIX A**. Và nó **chính là vector trong column
> space mà gần nhất với vector b** 
>
>
>
> CHÚ Ý: ĐỪNG LÚ LẪN NHÉ, **ĐƯỜNG THẰNG Y = C + Dt
> KHÔNG LIÊN QUAN GÌ ĐẾN COLS SPACE CỦA A**, NÓ LÀ
> MỘT 2D PLANE TRONG R³)

<br>

<a id="node-9n4dt3v"></a>

###### Least squares problem — second picture: projection onto C(A) in R^m
<sub>Bài toán bình phương cực tiểu — hình ảnh thứ hai: phép chiếu lên C(A) trong R^m</sub>

<p align="center"><kbd><img src="assets/f8bhrzisfx.png" width="80%"></kbd></p>

> [!NOTE]
> Theo gs, phải **NHỚ LÀ TA CÓ HAI PICTURE**, và picture **này** là
> cái mà cho ta **hiểu rằng vector b, p nằm ở đâu**.
>
>
>
> Thế thì **b là vector đang nằm ngòai column space của A**, là
> subspace **span bởi hai cols vector** của A là (1,1,1) và (1,2,3)
>
>
>
> Ta **CHỌN P LÀ VECTOR NẰM TRONG C(A)** để **khiến hệ
> phương trình solvable**. Và ta sẽ **CHỌN P SAO CHO NÓ
> CHÍNH LÀ VECTOR NẰM TRONG C(A) MÀ GẦN NHẤT
> VỚI B**
>
>
>
> THÌ KHI ĐÓ **SOLVE RA C, D (tức component của x̂ khiến 
> Ax̂ = p)** THÌ ĐÓ CHÍNH LÀ HAI HỆ SỐ LÀM NÊN LINE CÓ 
> ERROR NHỎ NHẤT

<br>

<a id="node-gpz01cc"></a>

###### Normal equations — derivation of AᵀAx̂ = Aᵀb from orthogonality
<sub>Hệ phương trình chuẩn — suy dẫn AᵀAx̂ = Aᵀb từ tính trực giao</sub>

<p align="center"><kbd><img src="assets/dodhg9rciw.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, như đã biết từ bài trước, ta **đã có công thức của x̂**− đương nhiên là **coeffs** của **linear combination các cols
> của A** để **cho ra p** với **p là projection của b lên cols space
> của A**
>
>
>
> Và gs cho biết ĐÂY CÓ LẼ CHÍNH LÀ **NORMAL
> EQUATION** CÓ LẼ LÀ **EQUATION QUAN TRỌNG NHẤT
> CỦA STATISTIC**
>
>
>
> Lập luận nhanh để ôn lại sao có công thức này:
>
>
>
> Đó là ta bắt đầu với việc vì **p là projection của b lên C(A)**
> nên **p nằm trong cols space** của A nên **p là linear
> combination của A's cols** (gọi x̂ là vector coeff): **Ax̂ = p**
>
>
>
> và **e=b-p** sẽ v**uông góc với C(A)** ⇒ **e thuộc N(Aᵀ)** nên
> ta có **Aᵀe = 0**
>
>
>
> ⇔ Aᵀ(b-Ax̂) = 0 ⇔ **Aᵀb = AᵀAx̂**

<br>

<a id="node-nir3uvv"></a>

###### Normal equations — symmetry and invertibility of matrix AᵀA
<sub>Hệ phương trình chuẩn — tính đối xứng và khả nghịch của ma trận AᵀA</sub>

<p align="center"><kbd><img src="assets/4qffqw00u0x.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhắc lại bài trước ta đã nhận định **AᵀA** có tính chất
> **symmetric**, và ông **kì vọng nó invertible** cũng như là
> **positive definite** (cái này sẽ học trong tương lai)
>
>
>
> Gs chưa nói vì sao AᵀA invertible (có lẽ ông thấy hai cols
> của nó independent, vì bài trước ta đã chứng minh nếu
> A full column rank tức mọi columns đều độc lập thì AᵀA
> sẽ full rank)

**🔗 See also:** [Invertibility of AᵀA — motivation: checking when AᵀA is invertible](#node-taomu1c)

<br>

<a id="node-rigclww"></a>

###### Normal equations — example: setting up 2x2 system for 3 data points
<sub>Hệ phương trình chuẩn — ví dụ: lập hệ 2x2 cho 3 điểm dữ liệu</sub>

<p align="center"><kbd><img src="assets/shwgv6ksqhh.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, gs triển khai Aᵀb (bằng cách stack vector b
> = (1 2 2) vào bên phải A, để nhân.
>
>
>
> Nói chung là AᵀAx̂ = Aᵀb triển khai ra chính là hệ
> phương trình
>
>
>
> 3C^ + 6D^ = 5
>
>
>
> 6C^ + 14D^ = 11

<br>

<a id="node-rpxfd96"></a>

###### Normal equations — alternative derivation via calculus partial derivatives
<sub>Hệ phương trình chuẩn — cách suy dẫn khác bằng đạo hàm riêng trong giải tích</sub>

<p align="center"><kbd><img src="assets/um8lpii1qm.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs cho rằng tôi có thể dùng **Calculus** để **giải tìm C,
> D bằng cách tính derivative của error function w.r.t C** và
> **cho nó bằng 0**, và tính derivative của error function w.r.t
> D và cho nó bằng 0
>
>
>
> Để rồi ta sẽ có hai phương trình giúp giải C, D
>
>
>
> Dễ thấy df/dC = 2(C+D-1) + 2(C+2D-2) + 2(C+3D-2)
> =2C+2D-2+2C+4D-4+2C+6D-4=6C+12D-10 nên df/dC = 0
> ⇔ 6C+12D-10=0⇔**3C+6D=5**
>
>
>
> và tương tự df/dD = 0 cũng cho ta phương trình thứ 2 **6C + 14D = 11**

<br>

<a id="node-jmdgmei"></a>

###### Normal equations — equivalence between calculus and linear projection
<sub>Hệ phương trình chuẩn — sự tương đương giữa giải tích và phép chiếu tuyến tính</sub>

<p align="center"><kbd><img src="assets/f5ovmrbezti.png" width="80%"></kbd></p>

> [!NOTE]
> VÀ HAI PHƯƠNG TRÌNH ĐÓ, CŨNG SẼ CHÍNH LÀ HAI
> PHƯƠNG TRÌNH TA CÓ Ở ĐÂY. CÓ NGHĨA LÀ GS LIÊN
> KẾT HAI THỨ:
>
>
>
> **C, D KHIẾN MEAN SQUARE ERROR NHỎ NHẤT** CŨNG
> **CHÍNH LÀ** C, D **GIÚP COMBINE COLS CỦA A ĐỂ CHO
> RA P** - VỐN LÀ **HÌNH CHIẾU CỦA b LÊN COLS SPACE
> C(A)**
>
>
>
> Hay BẰNG VIỆC **PROJECT B LÊN C(A) ĐỂ CÓ p** VÀ
> **GIẢI HỆ PHƯƠNG TRÌNH THAY THẾ Ax̂ = p** thì solution
> chính là **best solution** - là hệ số của đường thẳng đi qua
> **gần nhất** với các điểm b (giúp giảm tối thiểu square error)

<br>

<a id="node-078cpvr"></a>

###### Normal equations — example: solving the 2x2 system for coefficients C and D
<sub>Hệ phương trình chuẩn — ví dụ: giải hệ 2x2 tìm hệ số C và D</sub>

<p align="center"><kbd><img src="assets/7uvp6it8v2b.png" width="80%"></kbd></p>

> [!NOTE]
> Xong, gs giải ra C, D

<br>

<a id="node-81mcedt"></a>

###### Normal equations — example: resulting best-fit line equation
<sub>Hệ phương trình chuẩn — ví dụ: phương trình đường thẳng khớp nhất thu được</sub>

<p align="center"><kbd><img src="assets/97t41kvqej.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có hai **coefficient** cho **best line**

<br>

<a id="node-f4eju4e"></a>

###### Normal equations — example: computing projection p and error vector e
<sub>Hệ phương trình chuẩn — ví dụ: tính vector hình chiếu p và vector sai số e</sub>

<p align="center"><kbd><img src="assets/lue7hhdngwn.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs dựa vào đó tính ra các p1,
> p2, p3: Cũng như e1, 2, 3

<br>

<a id="node-6eofzkb"></a>

###### Normal equations — example: verifying orthogonality p ⟂ e and e ⟂ C(A)
<sub>Hệ phương trình chuẩn — ví dụ: kiểm tra trực giao p ⟂ e và e ⟂ C(A)</sub>

<p align="center"><kbd><img src="assets/goj8exaj7c.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì **nhìn vào kết quả**, gs đề nghị hãy **nhận xét về p và
> e**:
>
>
> − Chúng **cộng lại bằng b**, cái này rõ rồi.
>
>
> − Chúng **orthogonal**: thử tính pᵀe = -7/36 + 20/36 -13/36 = 0
>
>
> − Và **e cũng orthogonal với C(A)**. Ví dụ như thử tính dot
> product của e với hai cols của A: (1, 1, 1) và (1, 2, 3)
>
>
> −1/6 × 1+2/6 × 1-1/6 × 1 = 0
>
>
> −1/6 × 1+2/6 × 2-1/6 × 3 = 0
>
>
>
> và đ**iều này là đương nhiên** vì **p nằm trong C(A)** nên như
> đã thấy e cũng perpendicular với p

<br>

<a id="node-qaulzr2"></a>

###### Normal equations — contrasting line coefficients with vector components
<sub>Hệ phương trình chuẩn — phân biệt hệ số đường thẳng và thành phần vector</sub>

<p align="center"><kbd><img src="assets/aavdmygm1z.png" width="80%"></kbd></p>

> [!NOTE]
> gs: có 2 picture bạn đã thấy, một cái **cho ta thấy các
> vector** một cái **cho ta thấy best line**.
>
>
>
> **C, D không show up trong vector picture**, mà nó là
> **coefficient giúp combine hai cols của A để cho ra
> vector p**.

<br>

<a id="node-ld4nqy7"></a>

###### Normal equations — summary of least squares solution method
<sub>Hệ phương trình chuẩn — tổng kết phương pháp giải bình phương cực tiểu</sub>

<p align="center"><kbd><img src="assets/rp80790d7pm.png" width="80%"></kbd></p>

> [!NOTE]
> đó là xong bài toán least square, ta chỉ
> việc giải equation này để có x̂

<br>

<a id="node-taomu1c"></a>

###### Invertibility of AᵀA — motivation: checking when AᵀA is invertible
<sub>Tính khả nghịch của AᵀA — động lực: khảo sát điều kiện AᵀA khả nghịch</sub>

<p align="center"><kbd><img src="assets/ybdmhzcvyng.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mu8ul7a0efb.png" width="80%"></kbd></p>

> [!NOTE]
> Bây giờ gs muốn quay lại **xem xét matrix AᵀA** mà hồi
> nãy ông nhận định rằng ta sẽ kì vọng nó **invertible**,
> và xa hơn là **positive definite**

**🔗 See also:** [Normal equations — symmetry and invertibility of matrix AᵀA](#node-nir3uvv)

<br>

<a id="node-lsrpf0x"></a>

###### Invertibility of AᵀA — statement: independent columns of A imply AᵀA invertible
<sub>Tính khả nghịch của AᵀA — phát biểu: các cột của A độc lập thì AᵀA khả nghịch</sub>

<p align="center"><kbd><img src="assets/x49mgkfl1u.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhắc lại tuyên bố hồi nãy của ông rằng **nếu A có các
> cột độc lập**, tức không có free cols **thì AᵀA sẽ invertible.**
>
>
>
> Và ta sẽ thảo luận về điều này

<br>

<a id="node-erki4wx"></a>

###### Invertibility of AᵀA — proof (1/4): strategy showing AᵀAx = 0 implies x = 0
<sub>Tính khả nghịch của AᵀA — chứng minh (1/4): chiến lược chỉ ra AᵀAx = 0 suy ra x = 0</sub>

<p align="center"><kbd><img src="assets/p1jb96c6kk.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ đi chứng minh điều này. Gs bắt đầu rằng, **giả sử ta
> cho rằng AᵀAx=0**, thì ta **phải chứng minh điều gì để cho
> thấy rằng AᵀA invertible**
>
>
>
> Đó là ta **phải chứng minh nếu AᵀAx = 0 thì x phải bằng 0**
> tức là **zero vector là solution duy nhất của AᵀAx=0**.
>
>
>
> Điều này cũng đồng nghĩa **nullspace của (AᵀA) chỉ có duy
> nhất là zero vector**. Và đồng nghĩa các **cols của AᵀA linear
> independent** (có thể giải thích bởi ta đã biết tính chất  là
> nếu một set các independent vector thì **linear combination
> duy nhất khiến chúng bằng 0 đó là các coeff bằng zero**,
> hoặc cũng có thể lập luận rằng nếu nullspace chỉ có zero,
> tức là  không có vector nào trong basis của nullspace, tức
> là không có free cols nào, và đồng nghĩa là mọi cols đều
> là pivot, nên chúng sẽ independent)
>
>
>
> Và vì AᵀA là symmetric, mà lại có mọi cols đều là pivot
> nữa tức là nó full rank → invertible
>
>
>
> hint search: AᵀA full rank

<br>

<a id="node-m61e6dh"></a>

###### Invertibility of AᵀA — proof (2/4): multiplying by xᵀ to obtain xᵀAᵀAx = 0
<sub>Tính khả nghịch của AᵀA — chứng minh (2/4): nhân xᵀ để có xᵀAᵀAx = 0</sub>

<p align="center"><kbd><img src="assets/3dxtkq6og1w.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì cách chứng minh là ta sẽ nhân xᵀ vào hai vế.
> Thì AᵀAx = 0 sẽ tương đương xᵀAᵀAx = 0
>
>
>
> (tương đương dĩ nhiên có nghĩa là hai phương trình này
> có chung nghiệm)

<br>

<a id="node-54qkul5"></a>

###### Invertibility of AᵀA — proof (3/4): equating ||Ax||² = 0 to conclude Ax = 0
<sub>Tính khả nghịch của AᵀA — chứng minh (3/4): biến đổi ||Ax||² = 0 để suy ra Ax = 0</sub>

<p align="center"><kbd><img src="assets/rltgdhfqfrp.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: ta có thể dễ thấy đây **chính là (Ax)ᵀ(Ax)**. Và viêc nó
> bằng 0 suy ra điều gì?
>
>
>
> Thử trả lời: Sau khi gpt nhắc cho ta nhớ **uᵀu chính là bình phương
> norm của vector**. Tức tổng bình phương các component của
> nó. Và nó là số **không âm**. Nên việc nó bằng 0 chứng tỏ u là
> zero vector.
>
>
>
> Vậy (Ax)ᵀ(Ax) luôn >= 0 nên dấu bằng chỉ xảy ra khi Ax=0

<br>

<a id="node-ho17455"></a>

###### Invertibility of AᵀA — proof (4/4): independent columns guarantee x = 0
<sub>Tính khả nghịch của AᵀA — chứng minh (4/4): các cột độc lập tuyến tính dẫn tới x = 0</sub>

<p align="center"><kbd><img src="assets/4zh60wgu69s.png" width="80%"></kbd></p>

> [!NOTE]
> gs : Correct,
>
>
>
> Thử trả lời: À vậy có thể thấy, ta đang muốn chứng minh rằng,
> với việc A's columns independent thì AᵀA invertible.
>
>
>
> Và ta muốn chứng minh bằng cách giả sử với AᵀAx=0 thì
> với việc A cols independent thì điều này chỉ có thể xảy ra
> khi x = 0. Nếu chứng minh được điều này thì có thể kết
> luận rằng nếu A's cols độc lập thì AtA invertible.
>
>
>
> Thế thì từ việc **AᵀAx = 0, ta tương đương ra với Ax=0**.
> Thế thì với **điều kiện các cols của A độc lập tuyến tính
> thì việc Ax=0 chỉ có thể x = 0**.
>
>
>
> Vậy ta đã cho thấy rằng, **nếu cols của A độc lập tuyến
> tính thì nếu AᵀAx=0 thì x chỉ có thể là 0**.
>
>
>
> Và điều này như nãy đã nói, **sẽ suy ra các cols của AᵀA
> độc lập**, và nó lại là **square matrix** nên suy ra nó
> **full rank → invertible**

**🔗 See also:** [AᵀA invertibility — equivalence: AᵀA is invertible iff A has independent columns](./lecture_14_orthogonal_vectors_and_subspaces.md#node-3l4hkq3)

<br>

<a id="node-jpltfxn"></a>

###### Invertibility of AᵀA — summary: N(AᵀA) = N(A) = {0} implies invertibility
<sub>Tính khả nghịch của AᵀA — tổng kết: N(AᵀA) = N(A) = {0} dẫn tới tính khả nghịch</sub>

<p align="center"><kbd><img src="assets/koq6qkwi71n.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy là ta đã chứng minh được: nếu A có các cột độc
> lập, tức không có free cols thì AᵀA sẽ invertible.
>
>
>
> Có thể làm ngắn gọn lại phần chứng minh như sau:
>
>
>
> AᵀAx = 0 sẽ tương đương xᵀAᵀAx = 0 và tương đương
> tiếp (Ax)ᵀ(Ax) = 0. Mà vế trái là bình phương của length của
> Ax nên luôn >= 0. Và dấu bằng chỉ xẩy ra khi Ax = 0. Vậy
> AᵀAx = 0 ⇔ Ax = 0.
>
>
>
> Thế thì điều này suy ra N(AᵀA) = N(A).
>
>
>
> Mà xét N(A) thì vì ta đã cho trước A's column độc lập nên
> dĩ nhiên N(A) = {0} (vì nhiều cách giải thích, ngắn nhất chính
> là vector 0 sẽ là bộ hệ số duy nhất combine A's column thành
> 0 theo định nghĩa của independent vectors)
>
>
>
> Vậy N(AᵀA) cũng = {0} và với square matrix có Nullspace
> chỉ chứa zero thì nó là matrix fullrank ⇒ invertible

<br>

<a id="node-4cpzh0f"></a>

###### Invertibility of AᵀA — application: confirming AᵀA is invertible in the example
<sub>Tính khả nghịch của AᵀA — ứng dụng: xác nhận AᵀA khả nghịch trong ví dụ</sub>

<p align="center"><kbd><img src="assets/mdkm1r9km8.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta khẳng định là **AtA ở đây là invertible**
> vì matrix **A có hai cols độc lập rõ ràng**

<br>

<a id="node-qq18y6p"></a>

###### Orthonormal vectors — preview: orthogonal columns guarantee linear independence
<sub>Vector trực chuẩn — giới thiệu: các cột trực giao luôn độc lập tuyến tính</sub>

<p align="center"><kbd><img src="assets/ke1bvpxnxw.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs mào đầu cho bài sau, đó là ta đang nói đến việc
> **nếu matrix A có các cols độc lập** thì **AᵀA chắc chắn
> invertible**. Thế thì không gì **ĐẢM BẢO CÁC COLS ĐỘC
> LẬP NHAU** tốt hơn bằng việc **CHÚNG**
> P**ERPENDICULAR NHAU**
>
>
>
> Và nếu các cols **LÀ UNIT VECTOR** nữa. Khi đó ta có
> các **ORTHO-NORMAL VECTOR**
>
>
>
> Vì sao, các **columns perpendicular thì chắc chắn độc
> lập?**
>
>
>
> Tự chứng minh như vầy (gs không nói)
>
>
>
> Gỉa sử có bộ vector vuông góc nhau u1, u2...un thì tức là
> ui × uj = 0 với mọi i khác j. Để chứng minh chúng độc lập,
> theo định nghĩa của độc lập tuyến tính thì set các coefficient
> duy nhất khiến linearly combine các vector thành 0 chỉ có
> thể là mọi coeffcient đều bằng 0, tức là ta phải chứng minh 
> rằng:
>
>
>
> nếu c1u1 + c2u2 + ...cnun = 0 (1) ⇔ c1 = c2 = ...cn = 0 (2)
>
>
>
> Nhân hai vế của (1) cho uk bất kì ta có:
>
>
>
> c1u1ᵀuk + c2u2ᵀuk + ...cnunᵀuk = 0 
>
>
>
> Và cái này tương đương ckukᵀuk = 0 vì với mọi uj với j khác
> k thì chúng đều vuông góc với uk nên ujᵀuk = 0
>
>
>
> Thế thì ckukuk = 0 rõ ràng khi và chỉ khi ck = 0 vì ukᵀuk là
> (bình phương chiều dài vector k nên luôn >= 0 và chỉ bằng
> 0 khi uk = 0, nhưng ta đang assume set các vector đều
> khác 0)
>
>
>
> Vậy ck = 0, mà k là bất kì. Do đó mọi ck đều bằng 0 ⇒ (2)

<br>

<a id="node-5k1xpy3"></a>

###### Orthonormal vectors — example: orthogonal unit vectors
<sub>Vector trực chuẩn — ví dụ: các vector đơn vị trực giao</sub>

<p align="center"><kbd><img src="assets/1yb317e2dmo.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ khác khi 2
> **vector unit và vuông góc**

<br>

<a id="node-ohso8c3"></a>

###### Orthonormal vectors — outlook: advantages of choosing an orthonormal basis
<sub>Vector trực chuẩn — hướng tiếp cận: ưu điểm khi chọn cơ sở trực chuẩn</sub>

<p align="center"><kbd><img src="assets/c0o8ze9bgsp.png" width="80%"></kbd></p>

> [!NOTE]
> Bài sau ta xem xét tại sao **ortho-normal vector rất tuyệt**,
> và ta sẽ xem xét cách để có một bộ vector như vậy bằng
> cách **CHỌN BASIS PHÙ HỢP**

<br>


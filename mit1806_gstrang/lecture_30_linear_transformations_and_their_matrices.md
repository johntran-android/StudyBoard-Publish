# Lecture 30: Linear Transformations And Their Matrices

📊 **Progress:** `42` Notes | `46` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**43 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 43 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Definition of linear transformations** · Định nghĩa phép biến đổi tuyến tính |
| 1 | [Linear transformation — motivation: linear transformations as the core concept](#node-2ifu2ab)<br><sub>Biến đổi tuyến tính — động lực: biến đổi tuyến tính là khái niệm cốt lõi</sub> |
| 2 | [Linear transformation — example: projection as a mapping without matrices](#node-17j28cf)<br><sub>Biến đổi tuyến tính — ví dụ: phép chiếu là ánh xạ không cần ma trận</sub> |
| 3 | [Linear transformation — definition: addition and scalar multiplication rules](#node-n59g2fq)<br><sub>Biến đổi tuyến tính — định nghĩa: quy tắc cộng và nhân vô hướng</sub> |
| 4 | [Linear transformation — verification: projection preserves scaling and addition](#node-2ewq5i7)<br><sub>Biến đổi tuyến tính — kiểm tra: phép chiếu bảo toàn phép nhân và cộng</sub> |
| 5 | [Linear transformation — meaning: preserving linear combinations T(cv+dw)](#node-5ktt0ak)<br><sub>Biến đổi tuyến tính — ý nghĩa: bảo toàn tổ hợp tuyến tính T(cv+dw)</sub> |
| | **Non-examples and the zero condition** · Các phi ví dụ và điều kiện vector không |
| 6 | [Non-examples — example 1: translation by a vector fails linearity](#node-w1s2trw)<br><sub>Phi ví dụ — ví dụ 1: phép tịnh tiến không có tính tuyến tính</sub> |
| 7 | [Non-examples — condition: T(0) must equal 0](#node-8mv83on)<br><sub>Phi ví dụ — điều kiện: T(0) bắt buộc phải bằng 0</sub> |
| 8 | [Non-examples — example 2: vector length fails linearity](#node-zkwc39d)<br><sub>Phi ví dụ — ví dụ 2: độ dài vector không có tính tuyến tính</sub> |
| | **Geometric and matrix examples of transformations** · Các ví dụ hình học và ma trận của phép biến đổi |
| 9 | [Transformation examples — example 1: rotation is a linear transformation](#node-qb4rg1x)<br><sub>Ví dụ biến đổi — ví dụ 1: phép quay là một biến đổi tuyến tính</sub> |
| 10 | [Transformation examples — visualization: rotating every point of a house](#node-ddjs2et)<br><sub>Ví dụ biến đổi — hình dung: xoay toàn bộ các điểm của ngôi nhà</sub> |
| 11 | [Transformation examples — example 2: matrix multiplication T(v) = Av](#node-4edxf5b)<br><sub>Ví dụ biến đổi — ví dụ 2: phép nhân ma trận T(v) = Av</sub> |
| 12 | [Transformation examples — verification: av is linear, Av + b is affine](#node-yyj98pn)<br><sub>Ví dụ biến đổi — kiểm tra: av là tuyến tính, Av + b là afin</sub> |
| 13 | [Transformation examples — meaning: transforming the entire space by A](#node-qni03lt)<br><sub>Ví dụ biến đổi — ý nghĩa: biến đổi toàn bộ không gian qua ma trận A</sub> |
| 14 | [Transformation examples — example 3: reflection across the x1 axis](#node-x1h1ipi)<br><sub>Ví dụ biến đổi — ví dụ 3: phép đối xứng qua trục x1</sub> |
| | **Determining a linear transformation on a basis** · Xác định phép biến đổi tuyến tính từ cơ sở |
| 15 | [Action on a basis — goal: finding the matrix behind a transformation](#node-mmmf0ry)<br><sub>Tác động lên cơ sở — mục tiêu: tìm ma trận đứng sau phép biến đổi</sub> |
| 16 | [Action on a basis — example: 2 by 3 matrix mapping R³ to R²](#node-hq77v9o)<br><sub>Tác động lên cơ sở — ví dụ: ma trận 2x3 ánh xạ R³ sang R²</sub> |
| 17 | [Action on a basis — question: required information to determine T(v)](#node-9m549zv)<br><sub>Tác động lên cơ sở — câu hỏi: thông tin cần thiết để xác định T(v)</sub> |
| 18 | [Action on a basis — derivation in R²: knowing T on basis determines T(v)](#node-k383lp9)<br><sub>Tác động lên cơ sở — dẫn xuất trong R²: biết T trên cơ sở xác định T(v)</sub> |
| 19 | [Action on a basis — generalization: knowing T(v_i) on a basis of Rⁿ](#node-ejwe87r)<br><sub>Tác động lên cơ sở — tổng quát hóa: biết T(v_i) trên cơ sở của Rⁿ</sub> |
| | **Coordinates and choice of basis** · Hệ tọa độ và sự lựa chọn cơ sở |
| 20 | [Coordinates — definition: coordinates as coefficients in a basis expansion](#node-jwydmmm)<br><sub>Tọa độ — định nghĩa: tọa độ là các hệ số khai triển theo cơ sở</sub> |
| 21 | [Coordinates — meaning: changing basis changes the coordinate vector](#node-1xr0jg6)<br><sub>Tọa độ — ý nghĩa: thay đổi cơ sở sẽ thay đổi vector tọa độ</sub> |
| 22 | [Coordinates — default: standard basis i, j, k as default coordinates](#node-gutqt87)<br><sub>Tọa độ — mặc định: cơ sở chuẩn tắc là hệ tọa độ mặc định</sub> |
| 23 | [Coordinates — alternative: eigenvector basis yields new coordinates](#node-ha6l1ts)<br><sub>Tọa độ — phương án khác: cơ sở vector riêng cho tọa độ mới</sub> |
| | **Matrix of a projection transformation** · Ma trận của phép biến đổi chiếu |
| 24 | [Projection matrix — setup: three steps to construct matrix A](#node-202axmm)<br><sub>Ma trận phép chiếu — thiết lập: ba bước để dựng ma trận A</sub> |
| 25 | [Projection matrix — diagram: input basis to output basis mapping](#node-qq4gawx)<br><sub>Ma trận phép chiếu — sơ đồ: ánh xạ từ cơ sở đầu vào sang đầu ra</sub> |
| 26 | [Projection matrix — example: projection onto a line in R²](#node-tmk2dxd)<br><sub>Ma trận phép chiếu — ví dụ: phép chiếu lên đường thẳng trong R²</sub> |
| 27 | [Projection matrix — computation: transforming coordinates in eigenvector basis](#node-7cjvh7f)<br><sub>Ma trận phép chiếu — tính toán: biến đổi tọa độ theo cơ sở vector riêng</sub> |
| 28 | [Projection matrix — result: diagonal matrix with eigenvalues 1 and 0](#node-obcha20)<br><sub>Ma trận phép chiếu — kết quả: ma trận đường chéo với trị riêng 1 và 0</sub> |
| 29 | [Projection matrix — insight: eigenvector basis produces diagonal matrix Λ](#node-bq2tfnb)<br><sub>Ma trận phép chiếu — nhận xét: cơ sở vector riêng tạo ra ma trận chéo Λ</sub> |
| 30 | [Projection matrix — summary: matrix representation in eigenvector basis](#node-edkybc4)<br><sub>Ma trận phép chiếu — tóm tắt: biểu diễn ma trận theo cơ sở vector riêng</sub> |
| 31 | [Projection matrix — analysis: why only eigenvectors yield a diagonal matrix](#node-gpobtjy)<br><sub>Ma trận phép chiếu — phân tích: vì sao chỉ vector riêng mới cho ma trận chéo</sub> |
| 32 | [Projection matrix — comparison: projection matrix in standard basis](#node-qeuh56q)<br><sub>Ma trận phép chiếu — so sánh: ma trận chiếu theo cơ sở chuẩn tắc</sub> |
| 33 | [Projection matrix — formula: projection matrix P = aaᵀ / aᵀa](#node-y66rkbv)<br><sub>Ma trận phép chiếu — công thức: ma trận chiếu P = aaᵀ / aᵀa</sub> |
| 34 | [Projection matrix — trade-off: standard basis vs eigenvector basis](#node-vfxfgb7)<br><sub>Ma trận phép chiếu — đánh đổi: cơ sở chuẩn tắc và cơ sở vector riêng</sub> |
| | **General recipe for the matrix of a transformation** · Quy tắc tổng quát tìm ma trận của phép biến đổi |
| 35 | [Construction recipe — column 1: expressing T(v1) in output basis](#node-pcg8p5q)<br><sub>Quy tắc dựng ma trận — cột 1: biểu diễn T(v1) theo cơ sở đầu ra</sub> |
| 36 | [Construction recipe — column 2: expressing T(v2) in output basis](#node-91jmcck)<br><sub>Quy tắc dựng ma trận — cột 2: biểu diễn T(v2) theo cơ sở đầu ra</sub> |
| 37 | [Construction recipe — meaning: matrix maps input coordinates to output coordinates](#node-x290g51)<br><sub>Quy tắc dựng ma trận — ý nghĩa: ma trận biến đổi tọa độ vào thành tọa độ ra</sub> |
| 38 | [Construction recipe — justification: why column recipe transforms every vector](#node-b8webyn)<br><sub>Quy tắc dựng ma trận — giải thích: vì sao quy tắc cột biến đổi mọi vector</sub> |
| 39 | [Construction recipe — example: standard input basis with eigenvector output basis](#node-yqgkqso)<br><sub>Quy tắc dựng ma trận — ví dụ: cơ sở chuẩn đầu vào với cơ sở riêng đầu ra</sub> |
| | **Differentiation as a linear transformation** · Phép đạo hàm dưới dạng biến đổi tuyến tính |
| 40 | [Derivative transformation — setup: polynomial spaces and basis choice](#node-k8fprb0)<br><sub>Biến đổi đạo hàm — thiết lập: không gian đa thức và lựa chọn cơ sở</sub> |
| 41 | [Derivative transformation — property: linearity of the derivative operator](#node-op1ny9h)<br><sub>Biến đổi đạo hàm — tính chất: tính tuyến tính của toán tử đạo hàm</sub> |
| 42 | [Derivative transformation — computation: constructing the 2 by 3 differentiation matrix](#node-4l7ui60)<br><sub>Biến đổi đạo hàm — tính toán: dựng ma trận đạo hàm kích thước 2x3</sub> |
| 43 | [Derivative transformation — conclusion: verification of the derivative matrix](#node-pqb9b9a)<br><sub>Biến đổi đạo hàm — kết luận: kiểm chứng ma trận đạo hàm</sub> |

</details>

---

<a id="node-4lvk0vf"></a>

<br>

<a id="node-2ifu2ab"></a>

## Linear transformation — motivation: linear transformations as the core concept
<sub>Biến đổi tuyến tính — động lực: biến đổi tuyến tính là khái niệm cốt lõi</sub>

<p align="center"><kbd><img src="assets/mjfuj5aueef.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái mở đầu gs nói rằng mọi thứ ta học bữa giờ
> **đều liên quan đến LINEAR TRANSFORMATION**

<br>

<a id="node-17j28cf"></a>

### Linear transformation — example: projection as a mapping without matrices
<sub>Biến đổi tuyến tính — ví dụ: phép chiếu là ánh xạ không cần ma trận</sub>

<p align="center"><kbd><img src="assets/fuwzo5ed4e.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ như **PROJECTION** thực ra là một **LINEAR
> TRANSFORMATION**  hay ta hay dùng từ **mapping**
> (ánh xạ) chính là chỉ **một linear transformation giữa
> input và output.**
>
>
>
> Và **việc này không cần phải có matrix gì hết**

<br>

<a id="node-n59g2fq"></a>

#### Linear transformation — definition: addition and scalar multiplication rules
<sub>Biến đổi tuyến tính — định nghĩa: quy tắc cộng và nhân vô hướng</sub>

<p align="center"><kbd><img src="assets/v72h6gqkuu9.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho rằng **có nhiều "loại" TRANSFORMATION**
>
>
>
> nhưng ta sẽ **chỉ quan tâm LINEAR TRANSFORMATION**,
> là cái thỏa hai tính chất sau: **CỘNG và NHÂN:
>
>
>
> Có thể viết gom lại thành T(cv+dw) = cT(v) + dT(w)**

<br>

<a id="node-2ewq5i7"></a>

##### Linear transformation — verification: projection preserves scaling and addition
<sub>Biến đổi tuyến tính — kiểm tra: phép chiếu bảo toàn phép nhân và cộng</sub>

<p align="center"><kbd><img src="assets/slal7csf6j.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó có thể **kiểm tra để thấy Projection thực chất là
> linear transformation** khi mỗi khi ta scale vector lên thì
> projection của nó cũng scale lên với cùng scalar.

<br>

<a id="node-5ktt0ak"></a>

###### Linear transformation — meaning: preserving linear combinations T(cv+dw)
<sub>Biến đổi tuyến tính — ý nghĩa: bảo toàn tổ hợp tuyến tính T(cv+dw)</sub>

<p align="center"><kbd><img src="assets/krgme07db78.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể **combine hai cái lại để có điều kiện tổng
> quát của linear transformation
>
>
>
> T(cv+dw) = cT(v) + dT(w)**
>
>
>
> Ta nên hiểu sâu hơn ý nghĩa của nó chính là:
>
>
>
> Khi transform (một linear combination của v và w với bộ
> hệ số c, d)
>
>
>
> thì cũng y như
>
>
>
> linearly combine với cùng bộ hệ số (c, d) đó với các
> vector đã được transform
>
>
>
> Hay, n**ếu biết u là linear combination của v, w bởi coeffs
> c, d thì T(u) cũng chính là linear combination của T(v),
> T(w) với cùng coeffs c, d đó**
>
> LINEAR TRANSFORMATION:
>
>
>
> T(cv+dw) = cT(v) + dT(w)

<br>

<a id="node-w1s2trw"></a>

###### Non-examples — example 1: translation by a vector fails linearity
<sub>Phi ví dụ — ví dụ 1: phép tịnh tiến không có tính tuyến tính</sub>

<p align="center"><kbd><img src="assets/3py7yheu4jp.png" width="80%"></kbd></p>

> [!NOTE]
> Lấy ví dụ của transformation này: **shift toàn bộ space** bởi
> **v_0**, câu hỏi là đây **có phải là linear transformation**
> không?
>
>
>
> Thử trả lời: thử lập luận như sau: (u+v)+v0 không bằng (u+v0) + (v+v0) thành ra ko thỏa yêu cầu T(cu+dv) = cT(u) +
> dT(v) → **Không** phải linear transformation

<br>

<a id="node-8mv83on"></a>

###### Non-examples — condition: T(0) must equal 0
<sub>Phi ví dụ — điều kiện: T(0) bắt buộc phải bằng 0</sub>

<p align="center"><kbd><img src="assets/ko6x3qhiusp.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs **bổ sung T(0) phải bằng 0**. Vì sao?
>
>
>
> Vì **khi đó mới thỏa T(c × v) = cT(c)** VỚI MỌI c. Bởi vì khi v
> = 0, vế trái là T(c × 0) = T(0), vế phải = c × T(0).
>
>
>
> Để **T(0) = c × T(0) với mọi c thì bắt buộc T(0) = 0**.
>
>
>
> Hoặc xét điều kiện T(v+w) = T(v) + T(w) thì khi v = 0  thì
> T(v+w) = T(0+w) = T(w), vế phải bằng T(0) + T(w) Để T(w) =
> T(0) + T(w) thì T(0) phải bằng 0
>
> MỘT ĐIỀU KIỆN CHO LINEAR TRANSFORMATION
> THÌ ÍT NHẤT T(0) PHẢI BẰNG 0

<br>

<a id="node-zkwc39d"></a>

###### Non-examples — example 2: vector length fails linearity
<sub>Phi ví dụ — ví dụ 2: độ dài vector không có tính tuyến tính</sub>

<p align="center"><kbd><img src="assets/qujkrh3jt6k.png" width="80%"></kbd></p>

> [!NOTE]
> Một (non) example nữa là một transformation map **R³
> với R^1:
>
>
>
> T(v) = length of v**.
>
>
>
> Dễ thấy transformation này **thỏa T(0) = 0** vì length của
> zero vector = 0.
>
>
>
> Nhưng **không thỏa T(c × u) = c × T(u)**. Vì giả sử **nhân
> vector u cho -2** thì length của nó sẽ là 2 × length u
> (tức là 2 × T(u)) chứ **không phải là -2 × T(u).**
>
>
>
> Hoạc T(u+v) không chắc là bằng T(u) + T(v) (length của
> u+v đâu phải lúc nào cũng bằng length u + length v đâu.
>
>
>
> Nên đây **không phải là linear transformation**

<br>

<a id="node-qb4rg1x"></a>

###### Transformation examples — example 1: rotation is a linear transformation
<sub>Ví dụ biến đổi — ví dụ 1: phép quay là một biến đổi tuyến tính</sub>

<p align="center"><kbd><img src="assets/l1natn53jnd.png" width="80%"></kbd></p>

> [!NOTE]
> một ví dụ của Linear Transformation là **ROTATION**.
>
>
>
> T(cv) = cT(v): nói bằng lời là: scale vector rồi xoay  thì
> cũng là xoay vector rồi scale.
>
>
>
> T(v+w) = T(v) + T(w): cộng hai vector rồi xoay vector kết
> quả thì cũng y như xoay hai vector rồi cộng chúng lại
>
> ROTATION LÀ MỘT LINEAR
> TRANSFORMATION

<br>

<a id="node-ddjs2et"></a>

###### Transformation examples — visualization: rotating every point of a house
<sub>Ví dụ biến đổi — hình dung: xoay toàn bộ các điểm của ngôi nhà</sub>

<p align="center"><kbd><img src="assets/5g5yw9z175.png" width="80%"></kbd></p>

> [!NOTE]
> ví dụ làm bìa cho version cũ của cuốn sách của gs chính
> là phép linear transformation (rotation) trong đó **mọi
> điểm của cái nhà đều được transform**

<br>

<a id="node-4edxf5b"></a>

###### Transformation examples — example 2: matrix multiplication T(v) = Av
<sub>Ví dụ biến đổi — ví dụ 2: phép nhân ma trận T(v) = Av</sub>

<p align="center"><kbd><img src="assets/9iveoieqtl.png" width="80%"></kbd></p>

> [!NOTE]
> Và một ví dụ thứ 3 của **linear transformation** mà ta gặp
> hòai từ đầu đến giờ chính là **phép nhân với matrix A.**
>
>
>
> Hay: **T(v) = Av là một linear transformation**
>
> T(v) = Av LÀ MỘT LINEAR
> TRANSFORMATION

<br>

<a id="node-yyj98pn"></a>

###### Transformation examples — verification: av is linear, Av + b is affine
<sub>Ví dụ biến đổi — kiểm tra: av là tuyến tính, Av + b là afin</sub>

<p align="center"><kbd><img src="assets/plrwimz3lpl.png" width="80%"></kbd></p>

> [!NOTE]
> Và **check hai điều kiện** T(c × u) = cT(u), và T(c × u + d × v) = c × T(u) + d × T(v) thì thấy nó thỏa:
>
>
>
> T(cv+du) = A(c × v+d × u) = A × c × v + A × d × u = c × Av + d × Au
> và cái này chính là c × T(v) + d × T(u)
>
>
>
> Do đó, nhất định **T(v) = Av là một Linear
> transformation**
>
>
>
> để rồi đến bài này ta hiểu được **tại sao trong deep
> learning** **Wx là linear transformation.**
>
>
>
> Nhưng bài này cũng giúp mình hiểu rằng **T(v) = Av + b** **KHÔNG PHẢI LÀ LINEAR TRANSFORMATION**.
>
>
>
> Vì:
>
>
>
> T(u+v) = A(u+v) + b = Au + Av + **b 
>
>
>
> KHÁC VỚI** 
>
>
>
> T(u) + T(v) = (Au + b) + (Av + b) = Au + Av + **2b**
>
>
>
> Và ta biết nó có tên là **AFFINE transformation.**
>
> Av + b KHÔNG PHẢI LÀ
> LINEAR TRANSFORMATION

<br>

<a id="node-qni03lt"></a>

###### Transformation examples — meaning: transforming the entire space by A
<sub>Ví dụ biến đổi — ý nghĩa: biến đổi toàn bộ không gian qua ma trận A</sub>

<p align="center"><kbd><img src="assets/ez1aki24bf.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ xem xét việc **TRANSFORM
> TOÀN BỘ SPACE bởi matrix A**

<br>

<a id="node-x1h1ipi"></a>

###### Transformation examples — example 3: reflection across the x1 axis
<sub>Ví dụ biến đổi — ví dụ 3: phép đối xứng qua trục x1</sub>

<p align="center"><kbd><img src="assets/6dzp0r6zd46.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/qofeyglz82.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho matrix này, là **diagonal matrix**: [1 0; 0 -1]
>
>
>
> hàng 1 = **[1 0]** giúp **giữ nguyên component 1 của x:**
> Hãy nhìn phép nhân Ax theo row viewpoint, row 1 của A
> khi nhân với x, coi như là một row vector nhân một matrix x
> (có  một cột), thì sẽ là linear combination của các row của x
> với coefficients là các component của row 1 của A. Vậy, vì
> row 1 của A là [1 0], nên về cơ bản, nó chỉ lấy hàng 1 của x
> (tức là component 1 của x), đương nhiên kết quả này sẽ là
> component 1 của vector kết quả Ax. Do đó mới nói khi A
> nhân x, nó giữ nguyên component 1 của x.
>
>
>
> Và **hàng 2 = [0 -1]** giúp **đổi dấu component 2 của x**.
> Lập  luận tương tự, dễ thấy row 2 chỉ lấy hàng 2 của x,
> nhưng đổi dấu lại
>
>
>
> Vậy Ax làm cái việc: x1 thì giữ nguyên, x2 thì đổi dấu nên
> từ đó khi **linear transform** các điểm của ngôi nhà kết
> quả **là phép đối xứng qua trục x1**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, giải thích chính xác ý nghĩa hình học của ma trận phản chiếu qua trục hoành thông qua các thành phần tọa độ.
>
> **🟡 Minor issues**
>
> **1.** *"coi như là một row vector nhân một matrix x (có một cột), thì sẽ là linear combination của các row của x với coefficients là các component của row 1 của A"*
>
> Cách diễn đạt 'tổ hợp tuyến tính của các hàng của x' hơi khiên cưỡng vì x là vector cột; chính xác và tự nhiên hơn nên gọi đây là tích vô hướng (dot product) giữa hàng của A với cột x, hoặc tích của hàng với cột tạo ra 1*x1 + 0*x2.
>
>
> **✓ Strengths**
> - Nhận diện chính xác tác động đại số của ma trận: giữ nguyên tọa độ x1 và đổi dấu tọa độ x2.
> - Liên hệ chuẩn xác giữa kết quả đại số và ý nghĩa hình học là phép đối xứng qua trục x1.
>
> **💡 Deeper notes**
> - Phép đối xứng qua trục (reflection) luôn có định thức bằng -1 (det(A) = -1), thể hiện việc làm đảo ngược hướng (orientation) của hình vẽ.
> - Ma trận đối xứng này thỏa mãn A^2 = I (phép đối hợp / involution), nghĩa là thực hiện đối xứng hai lần sẽ trở về hình dạng ban đầu.

<br>

<a id="node-mmmf0ry"></a>

###### Action on a basis — goal: finding the matrix behind a transformation
<sub>Tác động lên cơ sở — mục tiêu: tìm ma trận đứng sau phép biến đổi</sub>

<p align="center"><kbd><img src="assets/8yrxy1b2ayi.png" width="80%"></kbd></p>

> [!NOTE]
> Và mục tiêu ở đây là **HIỂU VỀ LINEAR
> TRANSFORMATION** và cụ thể là **TÌM MATRIX A
> ĐỨNG ĐẰNG SAU NÓ**

<br>

<a id="node-hq77v9o"></a>

###### Action on a basis — example: 2 by 3 matrix mapping R³ to R²
<sub>Tác động lên cơ sở — ví dụ: ma trận 2x3 ánh xạ R³ sang R²</sub>

<p align="center"><kbd><img src="assets/7pcmtzgub0o.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ một linear transformation map **R³
> input thành R²** **output**. Thì **mọi matrix A có shape
> 2x3 đều làm được điều này.**
>
>
>
> Nói thêm vì việc biến R³ vector thành R² vector: Sẽ dễ
> hình dung nếu ta nhìn theo column-viewpoint khi nhân A
> cho x để có Ax. 
>
>
>
> Khi đó, Ax là LINEAR COMBINATION của các A's columns
> với coefficients là components của x. Vậy, kết quả đương
> nhiên là vector trong column space của A. 
>
>
>
> Điều này cũng thể hiện bởi quan hệ giữa các fundamental
> subspace: A sẽ map một vector trong rowspace với một
> vector trong column space. 
>
>
>
> Vậy, để output là R² vector dĩ nhiên cột của A phải là
> R² vector, hay, A phải có 2 hàng. 
>
>
>
> Tiếp tục, vì Ax là linear combination của các columns của A
> với hệ số là các components của x, mà x có 3 components
> vậy A cần có 3 columns thì mới khớp được.
>
>
>
> Vậy A là matrix 2x3: Cách hiểu này giúp nhìn sâu vào bản
> chất phép nhân Ax, hơn là chỉ dựa trên việc tương thích
> kích thước [2x3][3x1] = [2x1]

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích sâu sắc bản chất chiều của ma trận biểu diễn phép biến đổi tuyến tính qua góc nhìn tổ hợp tuyến tính các cột (column picture).
>
> **✓ Strengths**
> - Hiểu rất rõ và giải thích trực quan kích thước ma trận 2x3 thông qua góc nhìn cột (Ax là tổ hợp tuyến tính các cột của A).
> - Kết nối chính xác không gian đích với không gian cột (Column Space) của ma trận.
>
> **💡 Deeper notes**
> - Về ý 'A map một vector trong row space với một vector trong column space': Tổng quát hơn, input vector x nằm trong R³ (có thể gồm cả thành phần thuộc nullspace, thành phần này bị map về 0). Ánh xạ giữa row space và column space là một đẳng cấu 1-1 (bijective mapping).

<br>

<a id="node-9m549zv"></a>

###### Action on a basis — question: required information to determine T(v)
<sub>Tác động lên cơ sở — câu hỏi: thông tin cần thiết để xác định T(v)</sub>

<p align="center"><kbd><img src="assets/5eooeubsl9m.png" width="80%"></kbd></p>

> [!NOTE]
> Gs đặt vấn đề đại khái là, **giả sử ta KHÔNG BIẾT T là
> gì**, (có nghĩa là **KHÔNG BIẾT MATRIX A đứng đằng
> sau T(v) = Av là gì**) thì
>
>
>
> **TA CẦN BAO NHIÊU THÔNG TIN ĐỂ CÓ THỂ TÍNH
> T(v) VỚI MỌI v?**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác câu hỏi đặt vấn đề của bài giảng về lượng thông tin cần thiết để xác định hoàn toàn một phép biến đổi tuyến tính.
>
> **✓ Strengths**
> - Nắm bắt chính xác câu hỏi mở đầu cốt lõi trên bảng: cần biết bao nhiêu thông tin để xác định được T(v) cho mọi đầu vào v.
> - Liên hệ tốt giữa khái niệm trừu tượng của phép biến đổi tuyến tính T với ma trận biểu diễn A tương ứng.
>
> **💡 Deeper notes**
> - Để có ma trận A cụ thể cho T, ta cần phải chọn trước một cơ sở (basis) cho không gian đầu vào và không gian đầu ra.
> - Lời giải cho câu hỏi này trong bài giảng là: chỉ cần biết kết quả của T tác động lên một tập cơ sở (n vector độc lập tuyến tính) là đủ để tính được T(v) cho mọi v thông qua tính chất tuyến tính.

<br>

<a id="node-k383lp9"></a>

###### Action on a basis — derivation in R²: knowing T on basis determines T(v)
<sub>Tác động lên cơ sở — dẫn xuất trong R²: biết T trên cơ sở xác định T(v)</sub>

<p align="center"><kbd><img src="assets/lppxvd00vdo.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái lập luận thế này, giả sử ta có **2 INDEPENDENT**
> **VECTOR v1, v2 span toàn bộ một plane R²**.
>
>
>
> Thì **nếu như biết kết quả của phép linear transformation**
> trên **v1, v2** tức là **biết T(v1) và T(v2)** thì gs cho rằng ta
> **ĐÃ ĐỦ ĐỂ CÓ THỂ TÍNH T(v) VỚI MỌI v** trong plane đó.
>
>
>
> Bởi vì **v1, v2 là một basis** nên có thể express v bất kì dưới
> dạng linear combination của v1, v2: **v = c × v1 + d × v2**
>
>
>
> Và từ đó dựa theo tính chất của Linear Transformation ta sẽ
> có **T(v) = T(c × v1+d × v2) = c × T(v1) + d × T(v2) ⇒ chỉ cần biết
> T(v1) và T(v2) là có thể biết T(v) với v bất kì**
>
> NẾU BIẾT LINEAR TRANSFORMATION CỦA BASIS
> v1, v2: T(v1), T(v2)
>
>
>
> THÌ CÓ THỂ CÓ T(v) với v = cv1 + dv2 BẤT KÌ: T(v) =
> T(cv1+dv2) = cT(v1) + dT(v2)

<br>

<a id="node-ejwe87r"></a>

###### Action on a basis — generalization: knowing T(v_i) on a basis of Rⁿ
<sub>Tác động lên cơ sở — tổng quát hóa: biết T(v_i) trên cơ sở của Rⁿ</sub>

<p align="center"><kbd><img src="assets/mt1s3k96iqb.png" width="80%"></kbd></p>

> [!NOTE]
> Và khái quát lên input ở trong Rn thì **ta cần biết T(v_i) của
> MỌI BASIS VECTOR v_i CỦA Rn**. Khi đó **có thể tính T(v)
> cho v bất kì**
>
>
>
> Vì lập luận tương tự: Vì mọi Rn vector v đều có thể express
> bởi linear combination của các vector trong basis {v1,v2...vn}
>
>
>
> v = c1v1 + c2v2 + ...cnvn
>
>
>
> Theo tính chất của linear transformation thì:
>
>
>
> T(v) = T(c1v1 + c2v2 + ...cnvn) = c1 × T(v1) + c2 × T(v2) + ...
> cn × T(vn)
>
>
>
> Nên c**hỉ cần biết T(v1), T(v2), ...T(vn) là có thể biết T(v)**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và giải thích rõ ràng nguyên lý: một phép biến đổi tuyến tính được xác định hoàn toàn bởi tác động của nó lên một hệ cơ sở.
>
> **✓ Strengths**
> - Nắm vững tính chất tuyến tính để suy ra ảnh của một vector bất kỳ thông qua tổ hợp tuyến tính.
> - Trình bày logic, mạch lạc và bám sát chính xác nội dung bài giảng của GS. Gilbert Strang trên bảng.
>
> **💡 Deeper notes**
> - Cần lưu ý cách diễn đạt 'mọi basis vector': điều này có nghĩa là mọi vector thuộc về MỘT cơ sở cụ thể đã chọn, chứ không phải mọi cơ sở có thể có của không gian.

<br>

<a id="node-jwydmmm"></a>

###### Coordinates — definition: coordinates as coefficients in a basis expansion
<sub>Tọa độ — định nghĩa: tọa độ là các hệ số khai triển theo cơ sở</sub>

<p align="center"><kbd><img src="assets/u9jajhi9we8.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, đại khái là gs nói về **COORDINATES**,
>
>
>
> Và ông cho biết coordinates (của một vector, hay một điểm)
> **thực ra chính là các COEFFICIENTS trong LINEAR
> COMBINATION**  CỦA CÁC BASIS VECTORS để tạo ra
> vector đó
>
>
>
> Ví dụ ta có một basis của R2: v1, v2 và một vector v =
> cv1+dv2, thì (c,d) là coordinates của v với basis v1, v2
>
>
>
> Hay nói cách khác, **KHI TA XÁC ĐỊNH MỘT BASIS**, thì
> **CÁC COFFICIENTS CỦA CÁC BASIS TẠO RA V CHÍNH
> LÀ COORDINATES CỦA V**
>
> **COORDINATES** (của một vector, hay một điểm) thực ra
> chính là các **COEFFICIENTS** trong **LINEAR** **COMBINATION** 
> CỦA CÁC **BASIS VECTORS** để tạo ra vector đó

<br>

<a id="node-1xr0jg6"></a>

###### Coordinates — meaning: changing basis changes the coordinate vector
<sub>Tọa độ — ý nghĩa: thay đổi cơ sở sẽ thay đổi vector tọa độ</sub>

<p align="center"><kbd><img src="assets/56sxvp81dyr.png" width="80%"></kbd></p>

> [!NOTE]
> Coordinate cho ta biết **ĐÓNG GÓP CỦA CÁC BASIS
> VECTOR** tạo nên **v**. Và khi ta **THAY ĐỔI BASIS, TA
> THAY ĐỔI COORDINATE**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm bắt rất chính xác bản chất của tọa độ trong đại số tuyến tính: tọa độ là hệ số biểu diễn vector qua một cơ sở, và khi đổi cơ sở thì tọa độ cũng thay đổi.
>
> **✓ Strengths**
> - Hiểu đúng bản chất tọa độ là trọng số/đóng góp (hệ số kết hợp tuyến tính c_1, ..., c_n) của các vector cơ sở để tạo thành vector v.
> - Nắm bắt chính xác mối quan hệ phụ thuộc chặt chẽ giữa hệ tọa độ và cơ sở được chọn.
>
> **💡 Deeper notes**
> - Bản thân vector v trong không gian là một đối tượng hình học không đổi, chỉ có biểu diễn tọa độ [v]_B của nó thay đổi khi ta chuyển sang cơ sở khác B'.
> - Cơ sở ở đây phải là một cơ sở có thứ tự (ordered basis) để thứ tự các thành phần tọa độ (c_1, ..., c_n) được xác định duy nhất.

<br>

<a id="node-gutqt87"></a>

###### Coordinates — default: standard basis i, j, k as default coordinates
<sub>Tọa độ — mặc định: cơ sở chuẩn tắc là hệ tọa độ mặc định</sub>

<p align="center"><kbd><img src="assets/uqxg5iti8b.png" width="80%"></kbd></p>

> [!NOTE]
> Và đại khái là ta **thật ra đã luôn** **đang dùng**
> **STANDARD BASIS**.
>
>
>
> Ví dụ như vector v = (3 2 4) như vầy thì dễ thấy ta THẬT RA
> ĐANG THỂ HIỆN NÓ VỚI BỘ **STANDARD BASIS**:
>
>
>
> v = **3***(1 0 0) + **2***(0 1 0) + **4***(0 0 1) ⇒ (**3, 2, 4**) là
> các **COEFFICIENTS**
>
>
>
> Nên: **NÓI COORDINATE CỦA V LÀ (3, 2, 4) THÌ NGẦM
> HIỂU ĐANG  DÙNG STANDARD BASIS.**
>
> thật ra đã luôn đang dùng **STANDARD BASIS.**
>
>
>
> VÍ DỤ NÓI COORDINATE CỦA V LÀ (3, 2, 4) THÌ
> NGẦM HIỂU ĐANG  DÙNG STANDARD BASIS:
>
>
>
> V = 3 × i^ + 2 × j^ + 4 × u^

<br>

<a id="node-ha6l1ts"></a>

###### Coordinates — alternative: eigenvector basis yields new coordinates
<sub>Tọa độ — phương án khác: cơ sở vector riêng cho tọa độ mới</sub>

<p align="center"><kbd><img src="assets/hogcqf5nz99.png" width="80%"></kbd></p>

> [!NOTE]
> hoặc là **ta có thể CHỌN MỘT BASIS KHÁC,** VÍ DỤ NHƯ
> DÙNG **EIGENVECTORS** chẳng hạn, khi đó **COEFFICIENTS
> KHÁC SẼ TẠO NÊN COORDINATE KHÁC**
>
> **CHỌN MỘT BASIS** KHÁC, VÍ DỤ NHƯ DÙNG
> EIGENVECTORS chẳng hạn, khi đó **COEFFICIENTS**
> **KHÁC SẼ TẠO NÊN COORDINATE KHÁC**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn xác bản chất: tọa độ của một vector luôn phụ thuộc vào hệ cơ sở được chọn, và đổi sang cơ sở mới (như cơ sở vector riêng) sẽ làm thay đổi các hệ số tọa độ tương ứng.
>
> **✓ Strengths**
> - Hiểu đúng bản chất tọa độ của một vector là các hệ số trong tổ hợp tuyến tính đối với một cơ sở cụ thể.
> - Liên hệ tốt với trường hợp đổi sang cơ sở các vector riêng (eigenvector basis).
>
> **💡 Deeper notes**
> - Để các vector riêng có thể tạo thành một cơ sở cho không gian, ma trận cần có đủ n vector riêng độc lập tuyến tính (tức ma trận chéo hóa được).

<br>

<a id="node-202axmm"></a>

###### Projection matrix — setup: three steps to construct matrix A
<sub>Ma trận phép chiếu — thiết lập: ba bước để dựng ma trận A</sub>

<p align="center"><kbd><img src="assets/90fbw3w7086.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì **bài toán đặt ra** là: **XÂY DỰNG MỘT MATRIX A**
> ĐẠI DIỆN CHO MỘT **LINEAR TRASFORMATION** T(v):
> Rⁿ → Rᵐ
>
>
>
> Thì ta sẽ **cần:
>
>
>
> 1) CHỌN MỘT BASIS v1, v2....vn** **CHO** **INPUT** in Rⁿ
> và **CHỌN MỘT  BASIS w1, w2...wm CHO OUTPUT** in
> Rᵐ
>
>
>
> **2)** CHUẨN BỊ PHÉP **LINEAR TRANSFORMATION** CHO
> CÁC **INPUT BASIS VECTOR ĐÓ T(v1), T(v2)**...
>
>
>
> 3) **BIỂU DIỄN** **KẾT QUẢ T(v1), T(v2) THEO CÁC BASIS
> CỦA OUTPUT SPACE w1, w2... này**

<br>

<a id="node-qq4gawx"></a>

###### Projection matrix — diagram: input basis to output basis mapping
<sub>Ma trận phép chiếu — sơ đồ: ánh xạ từ cơ sở đầu vào sang đầu ra</sub>

<p align="center"><kbd><img src="assets/s5h4on6up5.png" width="80%"></kbd></p>

<br>

<a id="node-tmk2dxd"></a>

###### Projection matrix — example: projection onto a line in R²
<sub>Ma trận phép chiếu — ví dụ: phép chiếu lên đường thẳng trong R²</sub>

<p align="center"><kbd><img src="assets/kfexmm893jb.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ bài toán projection này: **Project lên một line trong
> R2** này
>
>
>
> Đầu tiên gs **chọn basis vector của input và output đều
> là** là hai vector v 1,v2 này:
>
>
>
> **MỘT CÁI THEO LINE (v1)**,
>
>
>
> **MỘT CÁI VUÔNG GÓC VỚI LINE (v2)**.
>
>
>
> Câu hỏi là **matrix A là gì?**

<br>

<a id="node-7cjvh7f"></a>

###### Projection matrix — computation: transforming coordinates in eigenvector basis
<sub>Ma trận phép chiếu — tính toán: biến đổi tọa độ theo cơ sở vector riêng</sub>

<p align="center"><kbd><img src="assets/l6y49kysspr.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ **làm theo mô tả** bằng lời ở trên:Đầu tiên **thể hiện vector input v dưới basis của input
> (v1, v2)**, để ta có các **coefficients là (c1, c2).** Chính
> là **coordinate**.
>
>
>
> v = c1v1 + c2v2, thì coordinate của v là **(c1, c2)**
>
>
>
> Bây giờ, gs hỏi rằng **nếu project c1v1 lên line này** thì
> ta có gì? → vẫn là **c1v1**, vì **v1 đã nằm trong line như
> đã nói**
>
>
>
> Còn **c2v2? → sẽ trở thành 0, vì v2 vuông góc với line**
>
>
>
> Từ nhận định đó **T(v) = c1v1.** Thể hiện nó (tức T(v) /
> =c1v1) bằng linear combination của output basis (cũng
> đang dùng v1,v2), ta sẽ có:
>
>
>
> T(v) = c1v1 = **c1***v1 + **0***v2
>
>
>
> Như vậy, coordinate của T(v) là (c1, 0)
>
>
>
> Coordinates từ **(c1, c2) trở thành (c1, 0)**
>
>
>
> Vậy thì ta sẽ **tìm A sao cho: 
>
>
>
> A(c1v1) = c1v1 và A(c2v2) = 0**
>
>
>
> hay **A*[c1 c2]ᵀ = [c1 0]ᵀ
>
>
>
> Suy nghĩ: việc A(c1v1) = c1v1 gợi dấu hiệu cho thấy v1
> chính là eigenvector của matrix A cần xây dựng, và eigen
> value tương ứng dễ thấy là 1.
>
>
>
> Và tương tự A(c2v2) = 0 gợi ý v2 chính là vector trong
> nullspace của A, cũng là eigenvector ứng với eigenvalue
> = 0**

<br>

<a id="node-obcha20"></a>

###### Projection matrix — result: diagonal matrix with eigenvalues 1 and 0
<sub>Ma trận phép chiếu — kết quả: ma trận đường chéo với trị riêng 1 và 0</sub>

<p align="center"><kbd><img src="assets/cxvcf2tlwyf.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì dễ thấy **matrix A giúp biến (c1, c2) thành (c1, 0)
> là matrix này, lát nữa ta sẽ HỌC cách xây dựng matrix A 
>
>
>
> Nhận xét nó là diagonal matrix**

**🔗 See also:** [Construction recipe — meaning: matrix maps input coordinates to output coordinates](#node-x290g51)

<br>

<a id="node-bq2tfnb"></a>

###### Projection matrix — insight: eigenvector basis produces diagonal matrix Λ
<sub>Ma trận phép chiếu — nhận xét: cơ sở vector riêng tạo ra ma trận chéo Λ</sub>

<p align="center"><kbd><img src="assets/q9khpjgt0z.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho biết rằng trong ví dụ này **vì ta đã chọn basis là
> hai vector này**, một cái trên đường thẳng cần project
> xuống, một cái trên đường vuông góc với nó.
>
>
>
> Thì **KHI CHỌN HAI BASIS VECTOR NÀY KHIẾN CHO
> MATRIX A CẦN XÂY DỰNG SẼ CÓ EIGENVECTOR LÀ 2
> BASIS VECTORS NÀY**
>
>
>
> Hay nói cách khác ta đã **CHỌN BASIS SAO CHO
> MATRIX A CÓ MỘT EIGENVECTOR TRÙNG VỚI LINE**
> **(basis thứ 1)**, ỨNG VỚI **EIGENVALUE BẰNG 1.**
>
>
>
> Cho nên Av1 = 1 × v1
>
>
>
> Và **EIGENVECTOR THỨ HAI VUÔNG GÓC VỚI LINE**
> (basis thứ 2) với **VỚI EIGENVALUE** **là 0**.
>
>
>
> Nên Av2 = 0 × v2Để rồi:
>
>
>
> **T(c1v1) = A(c1v1)** = c1Av1 = **c1 × 1 × v1 = c1v1**  
>
>
>
> và
>
>
>
> **T(c2v2) = A(c2v2)** = c2Av2 = **c2 × 0 × v2** = **0** Và đây là good basis, vì **giúp cho matrix A cần xây
> dựng có dạng** là một **DIAGONAL matrix** với **eigenvalue
> nằm trên diagonal.** Và diagonal matrix với các eigenvalue
> nằm trên đường chéo chính là matrix ΛVà như đã nói, vì ta đã xây dựng A giúp transform hai
> basis vector v1, v2 nên ta có thể transform mọi vector v
> bất kì, hay nói cách khác, ta có thể **yên tâm dùng A để
> project mọi điểm bất kì lên line vì A đã project đúng hai
> basis vector rồi.**
>
> Và gs cho biết rằng trong ví dụ này **vì ta đã chọn basis là
> hai vector này**, một cái trên đường thẳng cần project
> xuống, một cái trên đường vuông góc với nó.
>
>
>
> Thì **KHI CHỌN HAI BASIS VECTOR NÀY KHIẾN CHO
> MATRIX A CẦN XÂY DỰNG SẼ CÓ EIGENVECTOR LÀ 2
> BASIS VECTORS NÀY**
>
>
>
> Hay nói cách khác ta đã **CHỌN BASIS SAO CHO
> MATRIX A CÓ MỘT EIGENVECTOR TRÙNG VỚI LINE**
> **(basis thứ 1)**, ỨNG VỚI **EIGENVALUE BẰNG 1.**
>
>
>
> Cho nên Av1 = 1 × v1
>
>
>
> Và **EIGENVECTOR THỨ HAI VUÔNG GÓC VỚI LINE**
> (basis thứ 2) với **VỚI EIGENVALUE** **là 0**.
>
>
>
> Nên Av2 = 0 × v2Để rồi:
>
>
>
> **T(c1v1) = A(c1v1)** = c1Av1 = **c1 × 1 × v1 = c1v1**  
>
>
>
> và
>
>
>
> **T(c2v2) = A(c2v2)** = c2Av2 = **c2 × 0 × v2** = **0** Và đây là good basis, vì **giúp cho matrix A cần xây
> dựng có dạng** là một **DIAGONAL matrix** với **eigenvalue
> nằm trên diagonal.** Và diagonal matrix với các eigenvalue
> nằm trên đường chéo chính là matrix ΛVà như đã nói, vì ta đã xây dựng A giúp transform hai
> basis vector v1, v2 nên ta có thể transform mọi vector v
> bất kì, hay nói cách khác, ta có thể **yên tâm dùng A để
> project mọi điểm bất kì lên line vì A đã project đúng hai
> basis vector rồi.**

**🔗 See also:** [Eigenvector basis — diagonal representation in eigenvector basis](./lecture_31_change_of_basis_image_compression.md#node-3y08di6)

<br>

<a id="node-edkybc4"></a>

###### Projection matrix — summary: matrix representation in eigenvector basis
<sub>Ma trận phép chiếu — tóm tắt: biểu diễn ma trận theo cơ sở vector riêng</sub>

<p align="center"><kbd><img src="assets/zxoh9nrvbei.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta có thể **thử làm với projection** vừa rồi:
>
>
>
> Chọn v1, v2 là **eigenvectors** 
>
>
>
> Và w1, w2 là **eigenvectors**
>
>
>
> Thì A là matrix này

<br>

<a id="node-gpobtjy"></a>

###### Projection matrix — analysis: why only eigenvectors yield a diagonal matrix
<sub>Ma trận phép chiếu — phân tích: vì sao chỉ vector riêng mới cho ma trận chéo</sub>

<p align="center"><kbd><img src="assets/28zb5c536a5.png" width="80%"></kbd></p>

> [!NOTE]
> Thử suy nghĩ tại sao muốn A có dạng diagonal thì v1 phải
> trên line, và v2 phải vuông góc line để thấy rằng chỉ có
> cách đó A mới DIAGONAL:
>
>
>
> Theo quy trình xây dựng A mà gs mô tả, cột 1 của A sẽ là
> hệ số trong linear combination thể hiện T(v1) bởi v1, và v2
> (tức là output basis nhưng ta đang chọn w1,w2 the same
> với v1, v2), gọi nó là a, b: T(v1) = av1 + bv2
>
>
>
> Theo đó dễ thấy muốn A diagonal thì b phải bằng 0, tức
> T(v1) = av1. Như vậy v1 phải chọn làm sao mà khi project
> nó lên line, tức T(v1) thì nó vẫn phải trùng hướng với v1.
> Thế thì dễ hiểu, chỉ có 2 khả năng khiến việc này khả thi:
>
>
>
> 1) v1 nằm sẵn trên line. Khi đó T(v1) là chính nó, T(v1) = v1
>
>
>
> 2) v1 vuông góc với line. Khi đó T(v1) = 0 thì 0 cũng vẫn
> nằm trên line đi qua v1.
>
>
>
> Và tình huống tương tự cho cột 2 của A, tức là T(v2) =
> cv1+dv2 thì ta muốn c = 0 thì chỉ có thể T(v2) = v2.
>
>
>
> Vậy một cái phải nằm trên line, một cái phải vuông góc với
> line (không thể cùng nằm trên line, vì v1, v2 là basis, nên
> phải độc lập nhau)

<br>

<a id="node-qeuh56q"></a>

###### Projection matrix — comparison: projection matrix in standard basis
<sub>Ma trận phép chiếu — so sánh: ma trận chiếu theo cơ sở chuẩn tắc</sub>

<p align="center"><kbd><img src="assets/c8qandw5ksj.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, gs cho rằng **nếu tôi không chọn good basis** là hai
> eigenvector nữa mà dùng **standard basis v1 = [1 0]** = w1
> (cũng chọn basis của output) và **v2 = [0 1] = w2**
>
>
>
> Khi đó T(v1) = (1/2)v1 + (1/2)v2 
>
>
>
> Thì ta sẽ có matrix chính là Projection matrix P mà ta tìm ra
> theo bài toán Projection bữa trước: **[0.5 0.5; 0.5 0.5]** (gs đang 
> giả sử cụ thể line là 45 độ, tức vector a = (1,1) 
>
>
>
> Kiểm tra ta có thể thấy đúng là nếu chọn basis là standard
> basis thì quả thật matrix A lúc này chính là P.
>
>
>
> Ví dụ T(v1) = Pv1 = (0.5 0.5) và T(v2) = Pv2 = (0.5 0.5) là
> đúng
>
>
>
> Có điều **P không còn là diagonal matrix giống như khi ta 
> chọn basis là hai eigenvectors.**

<br>

<a id="node-y66rkbv"></a>

###### Projection matrix — formula: projection matrix P = aaᵀ / aᵀa
<sub>Ma trận phép chiếu — công thức: ma trận chiếu P = aaᵀ / aᵀa</sub>

<p align="center"><kbd><img src="assets/eaa8hwiru9s.png" width="80%"></kbd></p>

> [!NOTE]
> Chọn v1, v2 là **standard basis**
>
>
>
> Và w1, w2 là **standard basis**
>
>
>
> Thì A là matrix này, chính là matrix P tính theo
> cách aaᵀ/aᵀa (a = (1,1))

<br>

<a id="node-vfxfgb7"></a>

###### Projection matrix — trade-off: standard basis vs eigenvector basis
<sub>Ma trận phép chiếu — đánh đổi: cơ sở chuẩn tắc và cơ sở vector riêng</sub>

<p align="center"><kbd><img src="assets/4yzbw3xe02n.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/b8z94n2qwxk.png" width="80%"></kbd></p>

> [!NOTE]
> vậy thì đại khái là gs nói **bữa giờ** **thực ra là ta đã đang
> luôn chọn một basis tiện nhất**, hay, **có sẵn** (handiest
> basis) và k**ết quả cho ra** matrix P **cũng không tệ** khi
> nó là **symmetric matrix**, c**ũng thỏa các tính chất như
> P² = P**
>
>
>
> **Nhưng với good basis** là hai vector trên line và vuông
> góc với line, **ta được (projection) matrix CŨNG
> SYMMETRIC, NHƯNG CÒN DIAGONAL**. Ngoài ra thì
> việc A² = A rất dễ thấy

<br>

<a id="node-pcg8p5q"></a>

###### Construction recipe — column 1: expressing T(v1) in output basis
<sub>Quy tắc dựng ma trận — cột 1: biểu diễn T(v1) theo cơ sở đầu ra</sub>

<p align="center"><kbd><img src="assets/q82khyyne0h.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta sẽ có **rule** **để tìm A** một cách chính thức
> như sau: (Đương nhiên **đã có / chọn hai bộ basi**s của
> input và output)
>
>
>
> Thế thì diễn đạt bằng lời đó là:
>
>
>
> **Lấy basis vector thứ nhất** của input : **v1**.
>
>
>
> **Apply linear transformation lên nó T(v1)**.
>
>
>
> **Diễn đạt nó** dưới dạng **linear combination các basis
> của output** (u1, u2....): 
>
>
>
> T(v1) = a11u1 + a21u2 + ...
>
>
>
> Thì **coefficient đó chính là cột thứ nhất của A: [a11, a21..]**

**🔗 See also:** [Matrix of transformation — columns of A from coordinates of T(vᵢ)](./lecture_31_change_of_basis_image_compression.md#node-576moj7)

<br>

<a id="node-91jmcck"></a>

###### Construction recipe — column 2: expressing T(v2) in output basis
<sub>Quy tắc dựng ma trận — cột 2: biểu diễn T(v2) theo cơ sở đầu ra</sub>

<p align="center"><kbd><img src="assets/qq8bny5fp79.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp tục, lấy **input basis vector v2**, apply linear
> transformation **T(v2)** và **thể hiện nó dưới dạng linear
> combination của các output basis u1, u2....**
>
>
>
> T(v2) = a12u1 + a22u2 + ...
>
>
>
> Thì **coefficient chính là component của cột 2 của A**

<br>

<a id="node-x290g51"></a>

###### Construction recipe — meaning: matrix maps input coordinates to output coordinates
<sub>Quy tắc dựng ma trận — ý nghĩa: ma trận biến đổi tọa độ vào thành tọa độ ra</sub>

<p align="center"><kbd><img src="assets/p3q8bdfhmz8.png" width="80%"></kbd></p>

> [!NOTE]
> Thì một **matrix A construct theo cách này** sẽ **đảm bảo
> rằng** nếu **dùng nó để transform (vector of) input
> coordinates** thì nó **sẽ cho ra (vector of) output
> coordinates.**
>
>
>
> Và ta sẽ dùng phương pháp này để thử xây dựng lại
> matrix A trong ví dụ projection lên line hồi nãy mà khi đó là
> ta chỉ đoán giá trị của A vì đây là trường hợp đơn giản

**🔗 See also:** [Projection matrix — result: diagonal matrix with eigenvalues 1 and 0](#node-obcha20)

<br>

<a id="node-b8webyn"></a>

###### Construction recipe — justification: why column recipe transforms every vector
<sub>Quy tắc dựng ma trận — giải thích: vì sao quy tắc cột biến đổi mọi vector</sub>

<p align="center"><kbd><img src="assets/mqxmov0pph.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/65i4g09eeih.png" width="80%"></kbd></p>

> [!NOTE]
> Giải thích tại sao LẠI XÂY DỰNG MATRIX A NHƯ VẬY:
>
>
>
> Đầu tiên cần nhấn mạnh rằng ta đã hiểu tại sao nếu matrix A
> có thể transform được basis v1,v2, theo cách mong muốn thì
> A sẽ transform mọi vector trong input space.
>
>
>
> Nhắc lại ta đang xét phép linear transform R² vector → R⁴
> vector.
>
>
>
> Để đơn giản hóa vấn đề, ta hoàn toàn có thể **CHỌN** **input** **basis**
> là **STANDARD BASIS**: v1 = (1 0) v2 = (0 1)
>
>
>
> Vậy giả sử ta đã biết kết quả khi transform v1: T(v1) và kết
> qủa này, đương nhiên thể hiện bởi coordinate của nó trong
> output space R4. Ví dụ T(v1) = (1, 3, 5, 7) với các con số này
> là COORDINATE của T(v1) mà như đã biết, coordinates sẽ tùy
> theo một basis cụ thể. Nên cứ gọi basis hiện tại của output
> đang chọn để thể hiện T(v1) là {u1, u2, u3, u4}. Vậy ta đang có
> T(v1) = 1 × u1 + 3 × u2 + 5 × u3 + 7 × u4
>
>
>
> Tương tự giả sử kết quả apply linear transformation lên v2 là
> T(v2) là vector có coordinate là (7, 8, 9, 10), đồng nghĩa: T(v2)
> = 7 × u1 + 8 × u2 + 9 × u3 + 10 × u4
>
>
>
> Thế thì, câu hỏi sẽ là, **A sẽ là gì** **để Av1 có kết quả bằng
> T(v1)**? và **Av2 = T(v2)**
>
>
>
> Khi đó Av1 = T(v1) ⇔ [col1]*1+[col2]*0 = T(v1) ⇔ col1 =
> T(v1) Mà điều này mang ý nghĩa là, column vector 1 của A thể
> hiện trong basis của output cũng có cùng coordinate với T(v1),
> vậy col1 sẽ có coordinate (cũng là các component của nó) là
> (1, 3, 5, 7)
>
>
>
> Tương tự Av2 = T(v2) ⇒ [col1]*0 + [col2]*1 = T(v2) ⇔ col2 =
> T(v2) Và, again, điều này đương nhiên có nghĩa là vector col2
> (column vector thứ 2 của A) có cùng coordinate với T(v2), vậy
> nó là (7, 8, 9, 10)
>
>
>
> Điều này giải thích vì sao có thể xây dựng A như vậy

<br>

<a id="node-yqgkqso"></a>

###### Construction recipe — example: standard input basis with eigenvector output basis
<sub>Quy tắc dựng ma trận — ví dụ: cơ sở chuẩn đầu vào với cơ sở riêng đầu ra</sub>

<p align="center"><kbd><img src="assets/gvfnmw36fhr.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta có thể **thử làm với projection** vừa rồi:
>
>
>
> Chọn v1, v2 là **standard basis**
>
>
>
> Và w1, w2 là **eigenvectors**
>
>
>
> Thì A là matrix này

<br>

<a id="node-k8fprb0"></a>

###### Derivative transformation — setup: polynomial spaces and basis choice
<sub>Biến đổi đạo hàm — thiết lập: không gian đa thức và lựa chọn cơ sở</sub>

<p align="center"><kbd><img src="assets/5fledrrsvpa.png" width="80%"></kbd></p>

> [!NOTE]
> gs lấy ví dụ khác. cũng là một linear transformation: đó là
> phép **tính derivative w.r.t x**
>
>
>
> **input basis** là 3 vector (again, ta đã biết **function có thể
> đóng vai trò là vector**, hay khái niệm vector hay vector space
> không chỉ giới hạn trong vector thông thường mà còn mở
> rộng với function): {1, x, x²} và **output basis là {1, x}**
>
>
>
> Để input có thể express là linear combination các input basis 
> c1 + c2x + c3x², tương tự như hồi nãy, ta có c1, c2, c3 là
> coordinates.
>
>
>
> Và output ta cũng thể hiện là linear combination của output
> basis c2 + 2c3x → coordinate là [c2, 2c3]
>
>
>
> Nên đây giống như là linear transformation R³→R2

<br>

<a id="node-op1ny9h"></a>

###### Derivative transformation — property: linearity of the derivative operator
<sub>Biến đổi đạo hàm — tính chất: tính tuyến tính của toán tử đạo hàm</sub>

<p align="center"><kbd><img src="assets/y0n1d53ke5e.png" width="80%"></kbd></p>

> [!NOTE]
> Một ý rất hay đó là gs cho rằng ta sẽ hiểu rằng **lấy
> derivative là một linear transformation**. Vì vậy cho nên
> khi ta có thể tính T(v) với mọi basis "function" T(v1),
> T(v2). (tức là ta có cách tính đạo hàm w.r.t x của các
> basis function) ... thì ta **sẽ có thể tính derivative của mọi
> function v** là linear combination của các basis "function"
> v1,v2...v = c1v1 + c2v2... khác

<br>

<a id="node-4l7ui60"></a>

###### Derivative transformation — computation: constructing the 2 by 3 differentiation matrix
<sub>Biến đổi đạo hàm — tính toán: dựng ma trận đạo hàm kích thước 2x3</sub>

<p align="center"><kbd><img src="assets/wobak4q23x9.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì matrix A là gì?
>
>
>
> Thử trả lời trước, ta có thể tuân theo cái rule ở trên để 
> construct matrix A: tính T(v_i), tức là apply linear tranformation
> đối với input basis vector và thể hiện nó ở linear combination
> của các output basis vectors
>
>
>
> T(v1) =  d(1)/dx = 0 = **0***1 + **0***x → cột 1 của A là **[0 0]**
> T(v2) = d(x)/dx = 1 = **1***1 + **0***x → cột 2 của A là **[1 0]**
> T(v3) = d(x²)/dx = 2x = **0***1 + **2***x → cột 3 của A là **[0 2]**
>
>
>
> Từ đó A là matrix (2,3): **[0 1 0; 0 0 2]**
>
>
>
> Thử lại A [c1 c2 c3]ᵀ = c1*[0 0] + c2*[1 0] + c3*[0 2] = 
>
>
>
> [c1 × 0 + c2 × 1 + c3 × 0; c1 × 0 + c2 × 0 + c3 × 2] = [c2; 2c3]
>
>
>
> → Đúng

<br>

<a id="node-pqb9b9a"></a>

###### Derivative transformation — conclusion: verification of the derivative matrix
<sub>Biến đổi đạo hàm — kết luận: kiểm chứng ma trận đạo hàm</sub>

<p align="center"><kbd><img src="assets/ji7j2ff4oh.png" width="80%"></kbd></p>

> [!NOTE]
> Correct

<br>


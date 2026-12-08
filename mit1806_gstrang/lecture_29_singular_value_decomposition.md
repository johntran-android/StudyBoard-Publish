# Lecture 29: Singular Value Decomposition

📊 **Progress:** `33` Notes | `37` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**34 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 34 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Singular value decomposition — geometric motivation** · Phân tích giá trị suy biến — động lực hình học |
| 1 | [SVD motivation — overview and comparison with diagonalization](#node-y8vroyk)<br><sub>Động lực SVD — tổng quan và so sánh với chéo hóa</sub> |
| 2 | [SVD motivation — symmetric case reduces to QΛQᵀ](#node-y6nwa67)<br><sub>Động lực SVD — trường hợp đối xứng quy về QΛQᵀ</sub> |
| 3 | [SVD motivation — mapping Rn to column space via fundamental subspaces](#node-foabcgr)<br><sub>Động lực SVD — ánh xạ Rn vào column space qua các không gian con</sub> |
| 4 | [SVD motivation — core goal of mapping orthogonal basis to orthogonal basis](#node-obzj38h)<br><sub>Động lực SVD — mục tiêu chính: ánh xạ cơ sở trực giao sang trực giao</sub> |
| | **Formulation of SVD — AV = UΣ and A = UΣVᵀ** · Thiết lập SVD — AV = UΣ và A = UΣVᵀ |
| 5 | [SVD formulation — gram-Schmidt review for orthonormal bases](#node-hiqtbrn)<br><sub>Thiết lập SVD — ôn lại Gram-Schmidt tìm cơ sở trực chuẩn</sub> |
| 6 | [SVD formulation — role of nullspace and left nullspace](#node-bmad4iw)<br><sub>Thiết lập SVD — vai trò của nullspace và left nullspace</sub> |
| 7 | [SVD formulation — orthonormal basis {v1, ..., vr} for row space](#node-63dk15z)<br><sub>Thiết lập SVD — cơ sở trực chuẩn {v1, ..., vr} của row space</sub> |
| 8 | [SVD formulation — mapping to orthogonal basis {σ1 u1, ..., σr ur}](#node-7wjrnpy)<br><sub>Thiết lập SVD — ánh xạ sang cơ sở trực giao {σ1 u1, ..., σr ur}</sub> |
| 9 | [SVD formulation — expressing Av_i = σ_i u_i in matrix form](#node-7avp47m)<br><sub>Thiết lập SVD — biểu diễn Av_i = σ_i u_i dưới dạng ma trận</sub> |
| 10 | [SVD formulation — matrix equation AV = UΣ](#node-10qqhqe)<br><sub>Thiết lập SVD — phương trình ma trận AV = UΣ</sub> |
| 11 | [SVD formulation — 2×2 full-rank case concept](#node-0xu6epi)<br><sub>Thiết lập SVD — ý niệm trường hợp ma trận 2×2 đầy đủ hạng</sub> |
| 12 | [SVD formulation — extending U and V to complete orthonormal bases](#node-lt5c77u)<br><sub>Thiết lập SVD — mở rộng U và V thành các cơ sở trực chuẩn đầy đủ</sub> |
| 13 | [SVD formulation — comparing reduced SVD and full SVD](#node-psnu2uj)<br><sub>Thiết lập SVD — so sánh SVD rút gọn và SVD đầy đủ</sub> |
| 14 | [SVD formulation — matrix dimensions in full SVD](#node-udx3v6s)<br><sub>Thiết lập SVD — kích thước ma trận trong SVD đầy đủ</sub> |
| 15 | [SVD formulation — multiplying by Vᵀ to obtain A = UΣVᵀ](#node-4ekjl6i)<br><sub>Thiết lập SVD — nhân Vᵀ để thu được A = UΣVᵀ</sub> |
| | **Computing SVD via AᵀA and AAᵀ** · Tính SVD thông qua AᵀA và AAᵀ |
| 16 | [Computing SVD — eliminating U via AᵀA = VΣᵀΣVᵀ](#node-jick389)<br><sub>Tính SVD — triệt tiêu U qua AᵀA = VΣᵀΣVᵀ</sub> |
| 17 | [Computing SVD — V as eigenvectors and σ_i² as eigenvalues of AᵀA](#node-45y7iwh)<br><sub>Tính SVD — V là eigenvector và σ_i² là eigenvalue của AᵀA</sub> |
| 18 | [Computing SVD — U as eigenvectors of AAᵀ](#node-t52tipz)<br><sub>Tính SVD — U là các eigenvector của AAᵀ</sub> |
| | **Example 1 — full-rank 2×2 matrix** · Ví dụ 1 — ma trận 2×2 đầy đủ hạng |
| 19 | [Example 1 — setting up A and computing AᵀA](#node-u2e419j)<br><sub>Ví dụ 1 — thiết lập ma trận A và tính AᵀA</sub> |
| 20 | [Example 1 — finding eigenvalues and eigenvectors of AᵀA](#node-c97s007)<br><sub>Ví dụ 1 — tìm eigenvalue và eigenvector của AᵀA</sub> |
| 21 | [Example 1 — normalizing eigenvectors to form V](#node-c7ig7p8)<br><sub>Ví dụ 1 — chuẩn hóa eigenvector để tạo ma trận V</sub> |
| 22 | [Example 1 — constructing Σ and V from AᵀA](#node-s28c87a)<br><sub>Ví dụ 1 — lập ma trận Σ và V từ AᵀA</sub> |
| 23 | [Example 1 — setting up AAᵀ to find U](#node-hsluklx)<br><sub>Ví dụ 1 — thiết lập AAᵀ để tìm ma trận U</sub> |
| 24 | [Example 1 — finding eigenvectors of diagonal AAᵀ](#node-xa6uzon)<br><sub>Ví dụ 1 — tìm eigenvector của ma trận đường chéo AAᵀ</sub> |
| 25 | [Example 1 — why AᵀA and AAᵀ share non-zero eigenvalues](#node-tdjb0cb)<br><sub>Ví dụ 1 — vì sao AᵀA và AAᵀ có chung eigenvalue khác không</sub> |
| 26 | [Example 1 — assembling tentative U, Σ, Vᵀ](#node-otndu6g)<br><sub>Ví dụ 1 — ghép thử U, Σ, Vᵀ vào công thức</sub> |
| 27 | [Example 1 — sign discrepancy and eigenvector direction constraint](#node-ojog5s8)<br><sub>Ví dụ 1 — lỗi lệch dấu và ràng buộc chiều của eigenvector</sub> |
| 28 | [Example 1 — resolving signs to verify A = UΣVᵀ](#node-zxzonui)<br><sub>Ví dụ 1 — chuẩn hóa dấu để nghiệm đúng A = UΣVᵀ</sub> |
| | **Example 2 — rank-1 2×2 matrix** · Ví dụ 2 — ma trận 2×2 hạng 1 |
| 29 | [Example 2 — subspace geometry for a rank-1 matrix](#node-55sn7u1)<br><sub>Ví dụ 2 — hình học bốn không gian con của ma trận hạng 1</sub> |
| 30 | [Example 2 — finding row and column bases directly](#node-snr0nn9)<br><sub>Ví dụ 2 — xác định trực tiếp cơ sở hàng và cột</sub> |
| 31 | [Example 2 — why non-full column rank implies singular AᵀA](#node-10yljuq)<br><sub>Ví dụ 2 — vì sao cột phụ thuộc tuyến tính làm AᵀA suy biến</sub> |
| 32 | [Example 2 — nullspace and row space from AᵀA eigenvectors](#node-vfayqck)<br><sub>Ví dụ 2 — nullspace và row space từ eigenvector của AᵀA</sub> |
| | **SVD and the four fundamental subspaces** · SVD và bốn không gian con cơ bản |
| 33 | [Four subspaces — SVD as orthonormal bases for all four subspaces](#node-545tc2p)<br><sub>Bốn không gian con — SVD là hệ cơ sở trực chuẩn cho cả bốn không gian</sub> |
| 34 | [Four subspaces — diagonalizing the transformation between subspaces](#node-hbhhz4j)<br><sub>Bốn không gian con — chéo hóa ánh xạ giữa các không gian con</sub> |

</details>

---

<a id="node-1jjuteo"></a>

<br>

<a id="node-y8vroyk"></a>

## SVD motivation — overview and comparison with diagonalization
<sub>Động lực SVD — tổng quan và so sánh với chéo hóa</sub>

<p align="center"><kbd><img src="assets/ab2je32zimm.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho rằng đây là bài về dạng matrix factorization hay
> nhất: **SINGULAR VALUE DECOMPOSITION**
>
>
>
> Và trong phép factorization này, sẽ cần dùng đến **hai
> orthogonal matrix** khác nhau **U, V** và một **diagonal
> matrix Σ**.
>
>
>
> Nhưng nó có thể **apply với MỌI MATRIX A**, thay vì chỉ áp
> dụng được với một square matrix A có đủ bộ
> eigenvectors độc lập như trong diagonalization A = SΛS⁻¹
>
> SVD: MỌI MATRIX A  ĐỀU CÓ THỂ PHÂN TÁCH THÀNH
> U∑Vᵀ
>
>
>
> Với U, V là ORTHOGONAL MATRIX, VÀ ∑ LÀ DIAGONAL
>
>
>
> (Mọi có nghĩa là không cần square hay không)

<br>

<a id="node-y6nwa67"></a>

### SVD motivation — symmetric case reduces to QΛQᵀ
<sub>Động lực SVD — trường hợp đối xứng quy về QΛQᵀ</sub>

<p align="center"><kbd><img src="assets/32o9ub5h5o7.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đầu tiên là ta đã học về diagonalization:
>
>
>
> Nếu **A SQUARE và có ĐỦ n INDEPENDENT
> eigenvectors**,  thì **A = SAS⁻¹**
>
>
>
> Và nếu A lại là **SYMMETRIC** matrix, thì như đã biết, khi đó
> các **eigenvectors sẽ ORTHOGONAL**, để rồi S sẽ trở thành
> **Q** - ORTHOGONAL MATRIX (thêm việc normalize vector
> về unit length). Và với orthogonal matrix Q, thì **Q⁻¹ = Qᵀ**
> nên **diagonalization với A sẽ là QΛQᵀ**
>
>
>
> Thêm nữa nếu A cũng **POSITIVE DEFINITE** thì **Λ** sẽ là
> **POSITIVE Λ** (mọi eigenvalues, pivots, left determinant đều
> dương, quadratic function dương, chỉ bằng 0 khi x = 0)
>
>
>
> Thí ý quan trọng:
>
>
>
> Nếu A là SYMMETRIC matrix, thì: 
>
>
>
> **SINGULAR VALUE DECOMPOSITION** CŨNG CHÍNH LÀ
> **DIAGONALIZATION** **QΛQᵀ** 
>
>
>
> mà trong đó **Q đóng vai trò của cả U và V**, **còn Λ là Σ**.
>
>
>
> Tuy nhiên chỉ khi A **SYMMETRIC** thì mới có **dạng đặc
> biệt** của singular value decomposition. Vì trong phép SVD
> này thì ta **CHỈ** tìm cách **tách matrix** thành một
> composition giữa các **ORTHOGONAL** và **DIAGONAL**
> matrices. 
>
>
>
> Điều đó có nghĩa là nếu A không symmetric, mà chỉ
> là A = SΛS⁻¹ thì ta sẽ không care, vì S không phải là
> **ORTHOGONAL** matrix
>
> Nếu A là SYMMETRIC matrix, thì:
>
>
>
> SVD CŨNG CHÍNH LÀ DIAGONALIZATION QΛQᵀ 
>
>
>
> mà trong đó Q đóng vai trò của cả U và V, còn Λ là Σ.

<br>

<a id="node-foabcgr"></a>

#### SVD motivation — mapping Rn to column space via fundamental subspaces
<sub>Động lực SVD — ánh xạ Rn vào column space qua các không gian con</sub>

<p align="center"><kbd><img src="assets/ygjk33yhtz.png" width="80%"></kbd></p>

> [!NOTE]
> Ta xét hình ảnh của row space và column space: **v1 thuộc
> row space**, và u1 = **Av1 thuộc column space**.
>
>
>
> Ở đây mình ôn lại chút xíu về **4 fundamental subspaces**,
> ta đã gặp cái vụ một vector **x thuộc Rn** sẽ phân tách thành
> hai vector: một cái nằm **x_null trong nullspace** của A, một cái
> **x_r nằm trong rowspace** của A. Để rồi **Ax = Ax_r + Ax_null**
>
>
>
> Và **Ax_null = 0** → **Ax = Ax_r = b** mang ý nghĩa là, A sẽ
> map **vector trong nullspace x_null thành zero**. Và **map
> vector trong rowspace x_r** thành **vector trong columns 
> space** **Ax_r**
>
>
>
> Thành ra cũng có thể coi là **mọi vector trong Rn đều được
> map thành vector trong column space** (nếu nó nằm trong
> **nullspace thì đối xử đặc biệt, map nó với zero,** đương 
> nhiên **zero cũng thuộc column space**)

<br>

<a id="node-obzj38h"></a>

##### SVD motivation — core goal of mapping orthogonal basis to orthogonal basis
<sub>Động lực SVD — mục tiêu chính: ánh xạ cơ sở trực giao sang trực giao</sub>

<p align="center"><kbd><img src="assets/cp7m8x48us5.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì gs cho rằng **mong muốn của ta** sẽ là: từ một
> **ORTHOGONAL BASIS** TRONG **ROWS-PACE**, map nó
> đến một **ORTHOGONAL BASIS** TRONG **COLUMNS
> SPACE**
>
> Ý CHÍNH LÀ TA MUỐN TÌM MỘT BỘ ORTHOGONAL
> BASIS CỦA ROWSPACE MÀ ĐƯỢC MAP VỚI MỘT
> BỘ ORTHOGONAL BASIS CỦA COLUMN SPACE

<br>

<a id="node-hiqtbrn"></a>

###### SVD formulation — gram-Schmidt review for orthonormal bases
<sub>Thiết lập SVD — ôn lại Gram-Schmidt tìm cơ sở trực chuẩn</sub>

<p align="center"><kbd><img src="assets/oq1iuopnfhn.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là để có **orthogonal basis** của **row-space** thì ta
> đã biết rằng, **GRAM-SMIDTH** sẽ giúp ta làm được cái này:
> **bắt đầu với một bộ INDEPENDENT vector** - tức là một
> **basis bình thường**, **Gram Smidth sẽ giúp ta tạo ra một bộ
> ORTHONORMAL basis vector** 
>
>
>
> *Ôn lại tí xíu về Gram-Smith: Giả sử có a, b, c basis vectors
> của R³ (đương nhiên, đã nói basis thì nó independent, và đủ
> số lượng để span R³) có điều chưa phải là orthogonal Ta sẽ
> dùng quy trình G.S để tạo orthogonal basis A,B,C:
>
>
>
> A = a. B = phần dư khi project B xuống C(A): B = b - p = b -
> (aaᵀ/aᵀa)b
>
>
>
> (Ôn nhanh project xuống vector a: p = ax = xa. e = b - p. aᵀe =
> 0 ⇔ aᵀ(b-p) = 0 ⇔ aᵀb = aᵀp ⇔ aᵀb = aᵀax ⇔ x =
> aᵀb/aᵀa ⇒ p = ax = a(aᵀb/aᵀa) ⇒ e = b - p = b - a(aᵀb)/aᵀa)
>
>
>
> C = phần dư khi project C xuống span{A,B}, gọi A là matrix có
> columns space span bởi A, B (hoặc a, b cũng được vì chúng
> đều là basis) C = c - A(AᵀA)⁻¹Aᵀc
>
>
>
> Ôn nhanh project xuống C(A): p = Ax, Aᵀe = 0 ⇔ Aᵀ(b-p) = 0
> ⇔ Aᵀb = Aᵀp ⇔ Aᵀb = AᵀAx ⇔ x = (AᵀA)⁻¹Aᵀb  ⇒ p =
> Ax = A(AᵀA)⁻¹Aᵀb ⇒ e = b - p = b - A(AᵀA)⁻¹Aᵀb
>
>
>
> Khi đó {A, B, C} sẽ là orthogonal basis. Normalize để có ortho
> normal
>
>
>
> ==== Quay lại đây
>
>
>
> Nhưng khi **nhân với A** cho **orthonormal  basis của rowspace** 
> đó **THÌ CHƯA CHẮC vẫn tạo một orthogonal basis của columns 
> space**.
>
>
>
> Do đó ta sẽ **đi tìm một special set up (ý là một bộ orthonormal  
> basis của rowspace sao cho)** để làm được việc này.
>
> để có orthogonal basis của row-space thì ta đã biết rằng,
> GRAM-SMIDTH sẽ giúp ta làm được cái này: bắt đầu với một
> bộ INDEPENDENT vector - tức là một basis bình thường,
> Gram Smidth sẽ giúp ta tạo ra một bộ ORTHONORMAL basis
> vector

<br>

<a id="node-bmad4iw"></a>

###### SVD formulation — role of nullspace and left nullspace
<sub>Thiết lập SVD — vai trò của nullspace và left nullspace</sub>

<p align="center"><kbd><img src="assets/qlsncf046gq.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ thể hiện luôn **nullspace** và **left
> nullspace** (nullspace of Aᵀ) trong đây

<br>

<a id="node-63dk15z"></a>

###### SVD formulation — orthonormal basis {v1, ..., vr} for row space
<sub>Thiết lập SVD — cơ sở trực chuẩn {v1, ..., vr} của row space</sub>

<p align="center"><kbd><img src="assets/urcmjnwywoc.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, coi như ta có các **orthonormal basis vector
> của row-space** {v1, v2, ....vr} (set có **r independent
> vector** vì **r là rank**), như đã nói ở đầu ở đây **A**
> **không nhất thiết phải full-rank** (rank = m = n)

<br>

<a id="node-7wjrnpy"></a>

###### SVD formulation — mapping to orthogonal basis {σ1 u1, ..., σr ur}
<sub>Thiết lập SVD — ánh xạ sang cơ sở trực giao {σ1 u1, ..., σr ur}</sub>

<p align="center"><kbd><img src="assets/z2keaftcdtc.png" width="80%"></kbd></p>

> [!NOTE]
> như vậy ta sẽ muốn **tìm orthonormal basis của rowspace
> {v1, v2..}** sao cho khi nhân với A (tức Av1, Av2...) sẽ **tạo
> các orthogonal basis** trong **columns space** **{σ1u1,
> σ2u2...σmum}**
>
>
>
> Nên hiểu u1, u2...um là **orthonormal basis của column
> space**, và σ1, σ2 ...gọi là các **stretching factor.**

<br>

<a id="node-7avp47m"></a>

###### SVD formulation — expressing Av_i = σ_i u_i in matrix form
<sub>Thiết lập SVD — biểu diễn Av_i = σ_i u_i dưới dạng ma trận</sub>

<p align="center"><kbd><img src="assets/4m7jpboa7n4.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta sẽ **thể hiện mong muốn nói ở trên thành dạng
> matrix** như sau:
>
>
>
> Vế trái là **matrix A nhân với (matrix các) orthonormal basis
> vector của row-space {v1, v2..}**
>
>
>
> Vế phải là **matrix các column-space orthonormal basis
> vectors** **{u1, u2,...}** nhân với **diagonal matrix các
> stretching factors**.
>
>
>
> Thì khi đó ta sẽ có cái ta muốn là:
>
>
>
> **Av1 = σ1u1**, **Av2 = σ2u2**,....
>
>
>
> Matrix A sẽ **map** một **basis vector của rowspace** với
> **một basis  vector của columns space** và **cả hai basis đều
> orthogonal**

<br>

<a id="node-10qqhqe"></a>

###### SVD formulation — matrix equation AV = UΣ
<sub>Thiết lập SVD — phương trình ma trận AV = UΣ</sub>

<p align="center"><kbd><img src="assets/tdz212ch8al.png" width="80%"></kbd></p>

> [!NOTE]
> Thể hiện goal: tìm được **orthonormal basis của
> rows-space V** và **orthonormal basis của columns
> space U** để **AV  = UΣ**
>
>
>
> Và khi nhớ về diagonalization **AS = SΛ** thì ta thấy rất
> giống: matrix Λ được convert thành **diagonal** matrix Σ
>
> Ý TƯỞNG GỐC CỦA SVD:
>
>
>
> TÌM ORTHOGONAL BASIS CỦA ROWS-SPACE V,
> VÀ ORTHOGONAL BASIS CỦA COLUMNS SPACE
> U ĐỂ
>
>
>
> THÔNG QUA A, MỘT BASIS V1 ĐƯỢC MAP VỚI
> MỘT BASIS U1:
>
>
>
> Av1 = u1σ1, Av2 = u2σ2....
>
>
>
> AV = U∑

<br>

<a id="node-0xu6epi"></a>

###### SVD formulation — 2×2 full-rank case concept
<sub>Thiết lập SVD — ý niệm trường hợp ma trận 2×2 đầy đủ hạng</sub>

<p align="center"><kbd><img src="assets/pzabiekzgp.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ như với matrix A (2, 2) này. Ta sẽ **tìm v1, v2 là
> orthonormal basis của row space** (và trong case này
> rowspace thật ra là **toàn bộ R2** vì **A full-rank** nên 2
> rows và 2 cols của nó đều independent, **span toàn bộ
> R2**) và **u1, u2 là orthonormal basis khác của R2**, cũng như
> hai **stretching factors σ1, σ2**

<br>

<a id="node-lt5c77u"></a>

###### SVD formulation — extending U and V to complete orthonormal bases
<sub>Thiết lập SVD — mở rộng U và V thành các cơ sở trực chuẩn đầy đủ</sub>

<p align="center"><kbd><img src="assets/4pk4hrkvto6.png" width="80%"></kbd></p>

> [!NOTE]
> Trong SVD **MỞ RỘNG AV = UΣ, đúng hơn thì U và V
> không chỉ chứa basis của column space và row space
> đâu**, mà là **cả left null-space và null-space nữa**
>
>
>
> Để rồi đúng hơn U chính là **CHỨA m ORTHONORMAL
> BASIS CỦA Rᵐ**: r col đầu là basis của **column
> space**, m-r columns sau là basis của **left** **null-space**
>
>
>
> Và V CHÍNH LÀ CHỨA **n ORTHONORMAL BASIS**
> CỦA **Rⁿ**: r col đầu là basis của **rows-space**, và n - r
> column sau là basis của **nullspace**.

<br>

<a id="node-psnu2uj"></a>

###### SVD formulation — comparing reduced SVD and full SVD
<sub>Thiết lập SVD — so sánh SVD rút gọn và SVD đầy đủ</sub>

<p align="center"><kbd><img src="assets/4p4oz2clup7.png" width="80%"></kbd></p>

> [!NOTE]
> Cái điểm quan trọng cần để ý là **COLUMN** **SPACE** và
> **ROW** **SPACE** CÓ **CÙNG** **DIMENSION** = r
>
>
>
> Nên **một** vector trong **basis của rows space** được **map**
> với **một** vector trong **basis của columns space**.
>
>
>
> SVD RÚT GỌN
>
>
>
> Nên nếu V c**hỉ chứ các basis của rows-space**:
>
>
>
> V có shape là **[n, r]** và U chỉ **chứa r basis của columns
> space** U có shape là **[m, r]**
>
>
>
> thì AV = UΣ chỉ phản ánh việc map giữa rows space basis và
> columns space basis và **∑ chỉ chứa các stretching factor** (r
> cái) có shape [r, r]:
>
>
>
> Shape của các matrix: [m,n][n,r] = [m,r][r,r]
>
>
>
> SVD FULL
>
>
>
> Nhưng nếu đưa **thêm (n-r) basis của nullspace vào V** để
> thành basis của Rn: V có shape **[n,n]** và đưa thêm **m-r
> basis của left-nullspace vào U** để thành basis của Rm: U  có
> shape **[m,m]**, lúc này ∑ có thêm stretching factor = 0  nữa.
>
>
>
> Shape của các matrix: [m,n][n,n] = [m,m][m,n]
>
>
>
> Lúc này, Av_r+1, Av_r+2 .. (có n-r cái như vậy) đều bằng 0  vì
> chúng là basis của nullspace.
>
>
>
> Còn ở vế phải, **∑ cũng có thêm n-r cột = 0**, để U∑ có thêm
> n-r cột zero **map với n-r cột zero của AV
>
>
>
> (Đã check với GPT & Grok)**

<br>

<a id="node-udx3v6s"></a>

###### SVD formulation — matrix dimensions in full SVD
<sub>Thiết lập SVD — kích thước ma trận trong SVD đầy đủ</sub>

<p align="center"><kbd><img src="assets/1ebs3ic5v9v.png" width="80%"></kbd></p>

<br>

<a id="node-4ekjl6i"></a>

###### SVD formulation — multiplying by Vᵀ to obtain A = UΣVᵀ
<sub>Thiết lập SVD — nhân Vᵀ để thu được A = UΣVᵀ</sub>

<p align="center"><kbd><img src="assets/kkdh77hbix.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể **nhân (vào bên phải) hai vế cho Vᵀ**
>
>
>
> để ta có **AVVᵀ = UΣVᵀ**
>
>
>
> Và vế phải VVᵀ chính là matrix chiếu lên rowspace của A.
>
>
>
> Nên A (VVᵀ) sẽ là matrix có hàng i hình chiếu của hàng i của A lên C(Aᵀ), dĩ nhiên là chính nó. Do đó A (VVᵀ) = A.

<br>

<a id="node-jick389"></a>

###### Computing SVD — eliminating U via AᵀA = VΣᵀΣVᵀ
<sub>Tính SVD — triệt tiêu U qua AᵀA = VΣᵀΣVᵀ</sub>

<p align="center"><kbd><img src="assets/rkx3wxmx3pr.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là ta có **2 orthogonal matrix U và V**, và
> ta sẽ **KHÔNG MUỐN TÌM CẢ HAI CÙNG LÚC**.
>
>
>
> Thành ra, ta sẽ tìm cách **khử đi một cái (là U) để tìm V
> trước**.
>
>
>
> Và ta sẽ mượn đến **AᵀA**:
>
>
>
> AᵀA = [UΣ(Vᵀ)]ᵀ UΣ(Vᵀ) = VΣT(**Uᵀ)U**Σ(Vᵀ)
>
>
>
> Và có thể thấy (Uᵀ)U = I, vì U là orthogonal matrix, ta đã
> biết các columns của chúng orthogonal, nên (Uᵀ)U = I
>
>
>
> Vậy **AᵀA = V(Σᵀ)Σ(Vᵀ)**

<br>

<a id="node-45y7iwh"></a>

###### Computing SVD — V as eigenvectors and σ_i² as eigenvalues of AᵀA
<sub>Tính SVD — V là eigenvector và σ_i² là eigenvalue của AᵀA</sub>

<p align="center"><kbd><img src="assets/lu3rdef8wh.png" width="80%"></kbd></p>

> [!NOTE]
> Và **Σ là diagonal matrix** nên (Σᵀ)Σ **cũng là diagonal matrix**
> chứa **bình phương của các stretching factor {σ1², σ2²...}** 
>
>
>
> Và đây chính là eigen-decomposition **(diagonalization) đối với
> matrix AᵀA** (giống như A = SΛS⁻¹) vậy. Hơn nữa việc
> factorization **có dạng của A = QΛQᵀ** thay vì chỉ là SΛS⁻¹ càng
> cho thấy sự phù hợp với sự thật rằng **AᵀA là SYMMETRIC**
> matrix (thì mới có orthonormal eigenvectors để S trở thành Q (*)
> và S⁻¹ trở thành Q⁻¹ = Qᵀ (**)
>
>
>
> ôn lại nhanh:
>
>
>
> (**): Vì là orthogonal matrix nên QᵀQ = I ⇨ Qᵀ=Q⁻¹
>
>
>
> (*): Symmetric ⇨  A = Aᵀ: Giả sử x, y là eigenvector với e.values là
> µ1, µ2 với µ1 ≠ µ2 ⇨ Ax = µ1x, Ay = µ2y
>
>
>
> Ta có: 
>
>
>
> (Ax)ᵀy = xᵀAy ⇔ (µ1x)ᵀy = xᵀµ2y ⇔ µ1xᵀy = µ2xᵀy ⇔ (μ1 - μ2)xᵀy 
> ⇨ xᵀy = 0 (do μ1 khác μ2) ⇨ x vuông góc y
>
>
>
> Có nghĩa là thông qua việc có thể thể hiện AᵀA dưới dạng như
> vậy cho thấy (các cột của) **V CHÍNH LÀ EIGENVECTORS CỦA
> AᵀA**, các stretching factors bình phương **σ1², σ2²**..chính
> là **EIGENVALUES** của AᵀA
>
> **KHÔNG THỂ TÌM CẢ U VÀ V CÙNG LÚC**, TÌM V TRƯỚC:
> MƯỢN AᵀA
>
>
>
> AᵀA = (U∑Vᵀ)ᵀ(U∑Vᵀ) = V(∑ᵀ)(Uᵀ)U∑(Vᵀ) = V(∑ᵀ)∑Vᵀ
>
>
>
> = V∑^2(Vᵀ) ⇒ ĐÂY CHÍNH LÀ **DIAGONALIZATION** CỦA **AᵀA**
>
>
>
> ⇒ **V CHÍNH LÀ CÁC EIGENVECTOR CỦA  AᵀA**, VÀ **∑^2**
> CHÍNH LÀ **EIGENVALUES MATRIX CỦA AᵀA** (đồng nghĩa
> stretching factor chính là sqrt eigenvalues của AᵀA)

<br>

<a id="node-t52tipz"></a>

###### Computing SVD — U as eigenvectors of AAᵀ
<sub>Tính SVD — U là các eigenvector của AAᵀ</sub>

<p align="center"><kbd><img src="assets/0zi4n3ccq8t.png" width="80%"></kbd></p>

> [!NOTE]
> Làm tương tự: AAᵀ = (U∑Vᵀ)(U∑Vᵀ)ᵀ = (U∑Vᵀ)(V(∑ᵀ)Uᵀ = U∑∑TUᵀ = U(∑^2)Uᵀ =&gt; Đây chính là diagonalization của AAᵀ
>
>
>
> Do đó U CHÍNH LÀ MATRIX CÁC EIGENVECTOR CỦA AAᵀVà EIGENVALUE CỦA AAᵀ CŨNG LÀ BÌNH PHƯƠNG CỦA STRETCHING FACTORNHỚ RẰNG, MỤC TIÊU CỦA BÀI TOÁN LÀ **TÌM BỘ BASIS ORTHONORMAL BASIS CỦA ROW SPACE OF A (V)** VÀ **ORTHONORMAL BASIS CỦA COLUMN SPACE OF A (U)**. **SAO CHO AV = UΣ**
>
>
>
> (Có thể có rất nhiều bộ orthonormal basis của rowspace và columns space nhưng không thỏa)
>
>
>
> Tóm tắt lại:
>
>
>
> AV = UΣ, **DẪN TỚI AᵀA = V(Σᵀ)Σ(Vᵀ)**, VÀ ĐIỀU NÀY **CHO THẤY V CẦN TÌM ĐỂ THỎA AV = UΣ** THÌ NÓ \*\*CHÍNH LÀ EIGENVECTORS CỦA AᵀA
>
>
>
> AV = UΣ dẫn tới AAᵀ = UΣ(Σᵀ)(Uᵀ) CHO THẤY U CẦN TÌM CHÍNH LÀ EIGENVECTORS CỦA AAᵀ\*\*
>
> MƯỢN AAᵀ
>
>
>
> AAᵀ = (U∑Vᵀ)(U∑Vᵀ)ᵀ = (U∑Vᵀ)(V(∑ᵀ)Uᵀ = U∑∑TUᵀ
>
>
>
> = U(∑^2)Uᵀ
>
>
>
> =&gt; ĐÂY CHÍNH LÀ **DIAGONALIZATION** CỦA **AAᵀ**
>
>
>
> =&gt; **U CHÍNH LÀ CÁC EIGENVECTOR CỦA AAT**, VÀ **∑^2**CHÍNH LÀ **EIGENVALUES MATRIX CỦA AAT** (đồng nghĩa stretching factor chính là sqrt eigenvalues của AᵀA)
>
> Vậy chẳng lẽ eigenvalues của AAᵀ cũng là eigenvalues của AᵀA vì như trên ta thấy AAᵀ=U(Σ^2)Uᵀ và AᵀA = V(Σ^2)Vᵀ cho thấy chúng đều là bình phương của stretching factor trong phép SVD: A = UΣVᵀ
>
>
>
> Thử chứng minh:
>
>
>
> Giả sử µ khác 0 là eigenvalue khác 0 của AᵀA, AᵀAx = µx, x là eigenvector đương nhiên là nonzero vector
>
>
>
> Xét y = Ax thì vì x khác 0 và là eigenvector của AᵀA nên nó ko thể là nullspace của A, vì khi đó AᵀAx cũng bằng 0.
>
>
>
> Vậy y khác 0.
>
>
>
> Tính thử AAᵀy = AAᵀAx = Aµx = µAx = µy
>
>
>
> Vậy y là nonzero vector thỏa AAᵀy = µy =&gt; y là eigenvector của AAT với eigenvalue là µ ⇨ µ đều là eigenvalue của AᵀA và AAT

<br>

<a id="node-u2e419j"></a>

###### Example 1 — setting up A and computing AᵀA
<sub>Ví dụ 1 — thiết lập ma trận A và tính AᵀA</sub>

<p align="center"><kbd><img src="assets/cafyqfl1vdl.png" width="80%"></kbd></p>

> [!NOTE]
> gs lấy ví dụ matrix A này, và ta có matrix AᵀA.
>
>
>
> Ta sẽ **tìm eigenvectors AᵀA sẽ chính là V cần tìm**, và
> **eigenvalues của AᵀA sẽ là Σ^2, hay Σ chính là square
> root của (matrix of) eigenvalues của AᵀA**

<br>

<a id="node-c97s007"></a>

###### Example 1 — finding eigenvalues and eigenvectors of AᵀA
<sub>Ví dụ 1 — tìm eigenvalue và eigenvector của AᵀA</sub>

<p align="center"><kbd><img src="assets/3ne9o2lo6l2.png" width="80%"></kbd></p>

> [!NOTE]
> Theo cách tìm eigenvalue và eigenvectors đã biết (solve
> characteristic equation để tìm eigenvalues) ta sẽ tìm được
> hai vectors này, ứng với eigenvalues = 32, 18

<br>

<a id="node-c7ig7p8"></a>

###### Example 1 — normalizing eigenvectors to form V
<sub>Ví dụ 1 — chuẩn hóa eigenvector để tạo ma trận V</sub>

<p align="center"><kbd><img src="assets/l6xxc4hegm.png" width="80%"></kbd></p>

> [!NOTE]
> Ta có thể **normalize length** để có hai
> eigenvector có **unit norm**

<br>

<a id="node-s28c87a"></a>

###### Example 1 — constructing Σ and V from AᵀA
<sub>Ví dụ 1 — lập ma trận Σ và V từ AᵀA</sub>

<p align="center"><kbd><img src="assets/x6uu7zjatnp.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta có **Σ** là square root của **AᵀA's eigenvalues**
> và **V** là **eigenvector của AᵀA**

<br>

<a id="node-hsluklx"></a>

###### Example 1 — setting up AAᵀ to find U
<sub>Ví dụ 1 — thiết lập AAᵀ để tìm ma trận U</sub>

<p align="center"><kbd><img src="assets/pv0u3wvkx7q.png" width="80%"></kbd></p>

> [!NOTE]
> còn U như đã nói là eigenvectors của AAᵀVà như gs cho
> thấy ở đây AAᵀ sẽ trở thành UΣ(Σᵀ)(Uᵀ)
>
>
>
> Đây chính là diagonalization của AAᵀ.
>
>
>
> Từ đó cho thấy AAᵀ cũng là một **symmetric** matrix, và
> khi factored như vậy nên **U chính là eigenvectors của
> AAᵀ**, và **Σ(Σᵀ) là diagonal matrix chứa eigenvalues
> của AAᵀ
>
>
>
> NHỚ RẰNG, TA ĐANG NÓI ĐẾN U LÀ ORTHONORMAL 
> BASIS CỦA COLUMN SPACE CỦA A.
>
>
>
> NHƯNG QUA VIỆC DIAGONALIZATION VỚI AAᵀ, CHO
> THẤY U CŨNG SẼ LÀ EIGENVECTORS CỦA AAᵀ**

<br>

<a id="node-xa6uzon"></a>

###### Example 1 — finding eigenvectors of diagonal AAᵀ
<sub>Ví dụ 1 — tìm eigenvector của ma trận đường chéo AAᵀ</sub>

<p align="center"><kbd><img src="assets/mc1wrptpv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/gmt7m0oqvb7.png" width="80%"></kbd></p>

> [!NOTE]
> rồi, xét matrix AAᵀ **với ví dụ này** thì thấy nó **hóa ra là
> diagonal matrix**. Và như vậy **trên đường chéo của nó
> chính là eigenvalues**.
>
>
>
> Và eigenvectors là [1 0] và [0 1] (cái này thì có vẻ như là
> mẹo - đối với diagonal matrix nhưng cũng **có thể dễ
> dàng tìm ra với việc tìm nullspace của A-λI = 0**
> thôi.)

<br>

<a id="node-tdjb0cb"></a>

###### Example 1 — why AᵀA and AAᵀ share non-zero eigenvalues
<sub>Ví dụ 1 — vì sao AᵀA và AAᵀ có chung eigenvalue khác không</sub>

<p align="center"><kbd><img src="assets/u4x8o70wfi.png" width="80%"></kbd></p>

> [!NOTE]
> và ta thấy hai con số 32 và 18 không phải ngẫu nhiên cũng
> là eigenvalue của AᵀA. Là **bởi hai matrix AB và BA có cùng
> eigenvalues**
>
>
>
> Trong bài giảng 4 của 18.065 gs có nói đại khái là chỉ cần
> cho BA = BA(BB⁻¹) = **B(AB)B⁻¹** Thì việc BA = B(AB)B⁻¹ 
> đã đủ để cho thấy BA và AB là **SIMILAR** **MATRICES**, do đó 
> chúng sẽ có cùng eigen values. 
>
>
>
> Tạm hiểu là vậy, tuy rằng việc lập luận như gs rõ ràng là đang
> assume B invertible.
>
>
>
> Và do đó AᵀA và AAᵀ cũng có cùng non-zero eigenvalues

<br>

<a id="node-otndu6g"></a>

###### Example 1 — assembling tentative U, Σ, Vᵀ
<sub>Ví dụ 1 — ghép thử U, Σ, Vᵀ vào công thức</sub>

<p align="center"><kbd><img src="assets/nofqsgjif4.png" width="80%"></kbd></p>

> [!NOTE]
> Và với eigenvectors của AAᵀ, ta có U. Tới đây khi lắp vào
> thì gs **kì vọng rằng ta sẽ có phương trình đúng**

<br>

<a id="node-ojog5s8"></a>

###### Example 1 — sign discrepancy and eigenvector direction constraint
<sub>Ví dụ 1 — lỗi lệch dấu và ràng buộc chiều của eigenvector</sub>

<p align="center"><kbd><img src="assets/icdi45celwm.png" width="80%"></kbd></p>

> [!NOTE]
> Có điều nó lại **ra như vầy, sai dấu**. Vậy thì ở đây gs mắc một sai sót mà bên dưới **comment** có phản ánh cũng như qua bài review (bài 32) gs có nói lại.
>
>
>
> Đó là bởi vì, với **eigenvectors,** thì khi **ta nhân nó với -1**, để đổi ngược hướng của nó lại, thì **nó vẫn là eigenvectors**. Liên hệ với việc ta tìm eigenvector thông qua xác định special solution của A-λI = 0, hay basis của nullspace của A-λI thì trong đó ta xác định free columns / variables từ đó **có thể chọn giá trị TÙY Ý CHO CHÚNG**, dù thông thường ta chọn 1 cho free variable và 0 cho các free variable khác để back-substitute tìm ra pivot variable.
>
>
>
> Vậy giả sử như lúc tìm eigenvector của AAᵀ, ta chọn -1 cho free variable thì cũng được, hay **nói cách khác, U không nhất thiết phải là \[1 0; 0 1\] mà hoàn toàn có thể là \[1 0; 0 -1\] hoặc \[-1 0, 0 −1\]**.
>
>
>
> Tuy nhiên **khi muốn thỏa mãn AV = UΣ** thì **CÓ SỰ RÀNG BUỘC về dấu giữa V và U**.
>
>
>
> Thành ra, **khi ta tìm U một cách độc lập với V** thông qua AAᵀ thì theo gs T**A CÓ 50% CHỌN ĐƯỢC DẤU ĐÚNG**.
>
>
>
> Và trong trường hợp này **GS ĐÃ RƠI VÀO 50% CÒN LẠI, TỨC\
> LÀ CHỌN U SAI DẤU.**
>
>
>
> Do đó để tìm U chính xác khớp được với AV = UΣ thì **phải tìm nó trong quan hệ với V**, đương nhiên cách dễ nhất chính xác nhất là thông qua AV = UΣ ⇔ **AVΣinv = U**

<br>

<a id="node-zxzonui"></a>

###### Example 1 — resolving signs to verify A = UΣVᵀ
<sub>Ví dụ 1 — chuẩn hóa dấu để nghiệm đúng A = UΣVᵀ</sub>

<p align="center"><kbd><img src="assets/wrgpoay7qt.png" width="80%"></kbd></p>

> [!NOTE]
> Gs có giải thích lỗi này trong bài sau. Nhưng đại khái là
> ví dụ này cho thấy nếu ta tìm V và ∑ bằng cách tìm
> **eigenvectors và eigenvalues của AᵀA**, sau đó tìm U
> thông qua e**igenvectors của AAᵀ**, và **ĐẢM BẢO**
> dấu của chúng phù hợp nhau thì ta sẽ thấy **qủa thật là
> A có thể được phân tách thành U∑Vᵀ**.
>
>
>
> Bởi lẽ **SVD quy định rằng mọi matrix A đều có thể làm
> được như vậy.**

**🔗 See also:** [SVD — determining signs of U via AV = UΣ](./lecture_32_quiz_3_review.md#node-umse8ys)

<br>

<a id="node-55sn7u1"></a>

###### Example 2 — subspace geometry for a rank-1 matrix
<sub>Ví dụ 2 — hình học bốn không gian con của ma trận hạng 1</sub>

<p align="center"><kbd><img src="assets/ri55yqbg8z.png" width="80%"></kbd></p>

> [!NOTE]
> Lấy ví dụ thứ 2, cho matrix A này, nó **rank 1** (dễ thấy chỉ
> có **1 independent col/row**) Và gs vẽ **row-space**  là một
> **line đi qua basis vector** và **nullspace là line vuông góc
> với rows-space**.
>
>
>
> tương tự với **columns space và left nullspace**
>
>
>
> Và ta cũng **chọn unit vector basis** của **row-space** và
> **column-space** (dùng basis của rows space - một trong
> hai row vector, cái nào cũng được, normalize để có unit
> norm, tương tự với columns)
>
>
>
> Và có thể dễ dàng nhẩm tính một vector vuông góc với
> một row, để có ngay basis của nullspace (vì đã biết
> dim N(A) = 1 nên chỉ cần 1 vector, và N(A) và C(Aᵀ) ortho
> gonal complement). Và nó sẽ tham gia vào làm các cột
> thứ r+1 đến n của V, trong trường hợp này, V sẽ chỉ có 2 
> cột, một cột là basis của rowspace, cái kia là basis của
> nullspace
>
>
>
> Tương tự, nhẩm tính một vector vuông góc với columns,
> để có ngay một basis của left-nullspace N(Aᵀ), và nó sẽ
> là cột thứ 2 của U (cột đầu của U là basis của C(A))

<br>

<a id="node-snr0nn9"></a>

###### Example 2 — finding row and column bases directly
<sub>Ví dụ 2 — xác định trực tiếp cơ sở hàng và cột</sub>

<p align="center"><kbd><img src="assets/ikkbsc0pw2l.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/83gdbzc247y.png" width="80%"></kbd></p>

> [!NOTE]
> Tới đây **gs điền u1 = unit basis của column space** vào
> đây (U). Vì ta nhớ rằng U là bộ orthonormal basis của
> columns space. Hồi nãy khi **A full rank**, **column space
> của nó span toàn bộ R²**, thì khi đó **có vô số bộ
> basis** như vậy.
>
>
>
> Và tương tự với row-space V.
>
>
>
> Và ta **cần tìm bộ U, V sao cho thỏa  AV = UΣ.** Thì với
> vô số basis của C(A) và C(Aᵀ) thì biết tìm U, V như thế
> nào?
>
>
>
> Cho nên **phải dựa vào việc V chính là eigenvectors của
> AᵀA** cũng như U chính là eigenvectors của AAᵀ và **Σ
> là square root  của AᵀA eigenvalues matrix.**
>
>
>
> Còn ở đây **vì A chỉ có rank = 1**, nên **column space và
> rowspace của A chỉ là một 1D line, và chọn một row /
> column bất kì là có ngay basis của row-space và
> column-space**
>
>
>
> (Vì chọn cái nào thì cũng là trên line đó thôi, khác với
> việc column-space  là **một plane** thì **các cặp basis
> vector có thể khác nhau hoàn toàn  về hướng để rồi phải
> tìm cặp basis của C(Aᵀ) và basis của C(A)  giúp thỏa AV
> = U∑**)
>
>
>
> ====
>
>
>
> Tóm lại ý là vầy, nếu A (2x2) full rank, thì đương nhiên
> có **vô số bộ orthonormal basis của column space C(A)
> và row space C(Aᵀ)**. Thành ra muốn có U, V sao cho
> AV = UΣ, ta **không thể chỉ lấy columns của nó làm U và
> row của nó làm V** được. Mà ta **phải tìm thông qua
> diagonalization đối với matrix AᵀA** và AAᵀ
>
>
>
> Còn khi A rank 1 thì chỉ việc lấy một column bất kì, của
> nó ra làm U (sau khi normalize để có unit norm), tương
> tự với V
>
>
>
> Nhắc lại nếu các cột của U, V chỉ là basis của C(A) và
> C(Aᵀ) thì đó là phiên bản SVD thu gọn.
>
>
>
> Nếu đưa theo vào V các basis của nullspace, vào U các
> basis của left nullspace nữa thì ta có Full SVD
>
> Có thể thấy ở đây nếu ta tìm U thông qua **tìm eigenvector của
> AAᵀ,** thì kết quả cũng sẽ chứa **HAI** vector, trong đó:
>
>
>
> i)  **EIGENVECTOR của AAᵀ ỨNG VỚI EIGENVALUE KHÁC 0**
> và đó **chính là basis của COLUMN SPACE của A** (1, 2), có
> thể thấy nó là scaled của các column (4, 8) (3, 6)
>
>
>
> ii) Còn **cái kia ứng với EIGENVALUE = 0**, **chính là basis của
> LEFT NULLSPACE** (-2 1). Có thể thấy nó vuông góc với [1 2]
> hoàn toàn đúng với sự thật rằng column space và left nullspace
> orthogonal
>
>
>
> Tóm lại, **eigenvectors của AAᵀ** chính là U, trong đó một cái là
> **basis của C(A)** (1, 2), cái kia là **basis của left nullspace
> N(Aᵀ)** (-2, 1).
>
>
>
> Chẳng qua như đã nói trong case này A chỉ có mỗi hai cột, và
> **có một cột độc lập** dĩ nhiên là **lấy cột nào cũng là basis của
> C(A)**, và **nhẩm tính vector vuông góc với nó thì có basis của
> N(Aᵀ)**

<br>

<a id="node-10yljuq"></a>

###### Example 2 — why non-full column rank implies singular AᵀA
<sub>Ví dụ 2 — vì sao cột phụ thuộc tuyến tính làm AᵀA suy biến</sub>

<p align="center"><kbd><img src="assets/0tyuen401zr.png" width="80%"></kbd></p>

> [!NOTE]
> để **tìm Σ**, như đã biết ta sẽ mượn đến sự thật rằng Σ
> chính là square root của eigenvalues của AᵀA. Gs tính AᵀA,
> và bữa trước, ta biết rằng chỉ khi nào A full column rank, tức
> là nó có n columns độc lập thì AᵀA mới full rank.
>
>
>
> (Lập luận lại để ôn như sau: Nếu AᵀA full rank tức là null
> space của nó chỉ chứa zero, hay, AᵀAx=0 chỉ có thể suy ra x
> = 0. Vậy thì ta sẽ lập luận rằng, **nếu A không full column
> rank**, tức **tồn tại free columns**. Thì **nullspace của A có
> chứa vector khác 0**. Khi đó đương nhiên **NÓ CŨNG LÀ
> SOLUTION KHÁC 0 CỦA CỦA AᵀAx = 0**.  Từ đó dẫn đến
> nullspace AᵀA không phải bằng zero  → AᵀA không full-rank.
> Thành ra để AᵀA full rank thì bắt  buộc x = 0 là solution duy
> nhất của Ax = 0, tức là A phải  full column rank)
>
>
>
> Vậy vì A có 2 cột mà chỉ có rank 1 tức là **A KHÔNG FULL
> COLUMN RANK**, nên **AᵀA CHẮC CHẮN KHÔNG FULL
> RANK**, hay, **AᵀA LÀ NONINVERTIBLE / SINGULAR
> MATRIX**.
>
>
>
> Từ đó **NHẤT ĐỊNH CÓ ÍT NHẤT MỘT EIGENVALUE = 0**,
> cũng chính là có ít nhất một stretching factor = 0.
>
>
>
> Và eigenvector (của AᵀA) đó **CHÍNH LÀ BASIS CỦA
> NULLSPACE** của A (và sẽ l**àm thành các cột từ r+1 đến n
> của V**)
>
>
>
> Và từ trace (tổng đường chéo của AᵀA = 125, và cũng là tổng
> các eigenvalue)  ta suy ra eigenvalue còn lại là **125**. Vậy
> là ta đã xác định được **Σ = sqrt của AᵀA's eigenvalues là 0
> và 25**

<br>

<a id="node-vfayqck"></a>

###### Example 2 — nullspace and row space from AᵀA eigenvectors
<sub>Ví dụ 2 — nullspace và row space từ eigenvector của AᵀA</sub>

<p align="center"><kbd><img src="assets/rzwuqq4hu.png" width="80%"></kbd></p>

> [!NOTE]
> Tóm tắt lại, với A = [4 3; 8 6]
>
>
>
> Việc AᵀA singular, không full-rank có nguyên
> do là các cols / rows của A không independent. Dẫn tới
> AᵀA có (ít nhất) một eigenvalue bằng 0. Và dẫn tới:
>
>
>
> Các eigenvector ứng với eigenvalue bằng 0 sẽ chính là
> basis của nullspace của A. (Mà điều hay ho là nó cũng là
> basis của nullspace của AᵀA luôn, phải không, vì ta biết
> eigen vector ứng với eigenvalue bằng 0 của matrix chính
> là vector nằm trong nullspace của matrix đó)
>
>
>
> Các eigenvector ứng với eigenvalue khác 0, sẽ chính là
> basis của rowspace của A.
>
>
>
> Thành ra trong ví dụ này ta có thể lắp ngay v1 (là basis
> vector của rowspace) và một vector trong đường vuông
> góc với nó (là nullspace) để có v2, tạo thành V. Nhưng
> nếu giải tìm eigevector của AᵀA thì cũng ra hai vector
> này (nên hiểu là ra hai cái vector nằm trên hai cái line
> này - hay, hai cái phương này còn giá trị cụ thể, hướng 
> thế nào thì do tùy chọn free variable)
>
>
>
> ====
>
>
>
> Tiếp tương tự như đã nói, ta có thể tìm eigenvectors của
> AAᵀ để có U, và trong ví dụ matrix A 2x2 này, vì A không
> có trạng thái mọi column/row đều independent, thì sẽ dẫn
> tới AᵀA và AAᵀ đều không fullrank, nên chúng đều có 
> ít nhất một eigenvalue = 0
>
>
>
> Nên khi tìm eigenvalue/eigenvector của AAᵀ: Ta sẽ có:
>
>
>
> Một eigenvector ứng với eigenvalue = 0, đây chính là 
> basis vector của left nullspace của A, và tương tự như 
> trên, nó cũng là basis của nullspace của AAᵀ
>
>
>
> Một eigenvector ứng với eigenvector khác 0, đây chính là
> một basis vector của columnspace của A.
>
>
>
> Và nhân vào thực sự sẽ ra A. (nếu có khác về dấu thì
> nhớ rằng chẳng qua là ta chọn vector cụ thể của basis
> là gì, ý là vector theo hướng nào, chứ nó cũng một line)

<br>

<a id="node-545tc2p"></a>

###### Four subspaces — SVD as orthonormal bases for all four subspaces
<sub>Bốn không gian con — SVD là hệ cơ sở trực chuẩn cho cả bốn không gian</sub>

<p align="center"><kbd><img src="assets/rek32aq1648.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bva6beztky.png" width="80%"></kbd></p>

> [!NOTE]
> Đây, chính là thầy nhắc lại rằng SVD thật ra **chính là việc
> CHỌN BỘ BASIS CỦA 4 FUNDAMENTAL SUBSPACE**
>
> Phải nhắc lại rằng **trong AV = UΣ, đúng hơn thì U và V
> không chỉ chứa basis của column space và row space
> đâu**, mà là **cả left null-space và null-space nữa**
>
>
>
> Để rồi đúng hơn U chính là CHỨA M ORTHONORMAL
> BASIS CỦA **R^M**: **r cột đầu là basis của COLUMN
> SPACE**, **m-r col sau là basis của LEFT NULLSPACE**
>
>
>
> và V CHÍNH LÀ CHỨA N ORTHONORMAL  BASIS CỦA
> **R^N**: **r col đầu là basis của ROW-SPACE**, và **n - r
> column sau là basis của NULLSPACE.
>
>
>
> Và thông qua tìm eigenvector của AᵀA và AAᵀ thì nó
> sẽ cho ra đầy đủ V [các basis của rowspace, các basis
> của nullspace] và U = [các basis của column space,
> các basis của left nullspace]**
>
> BẢN CHẤT CỦA SVD THẬT RA LÀ **CHỌN BỘ
> BASIS CỦA 4 FUNDAMENTAL SUBSPACE**

<br>

<a id="node-hbhhz4j"></a>

###### Four subspaces — diagonalizing the transformation between subspaces
<sub>Bốn không gian con — chéo hóa ánh xạ giữa các không gian con</sub>

<p align="center"><kbd><img src="assets/hzf288lyhll.png" width="80%"></kbd></p>

> [!NOTE]
> chính là thầy nhắc lại rằng SVD thật ra chính là việc
> chọn bộ basis của 4 fundamental subspace... **sao cho
> thỏa equation này**

<br>


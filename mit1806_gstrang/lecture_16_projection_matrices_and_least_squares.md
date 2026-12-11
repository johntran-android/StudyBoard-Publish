# Lecture 16: Projection Matrices And Least Squares

📊 **Progress:** `38` Notes | `50` Screenshots | `30` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**40 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

<details><summary>Bảng 40 note (bấm để mở)</summary>

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Extreme cases of projection matrices** · Các trường hợp đặc biệt của ma trận chiếu | |
| 1 | [Extreme cases — recap of projection matrix formula](#node-cseeud1)<br><sub>Trường hợp đặc biệt — nhắc lại công thức ma trận chiếu</sub> |  |
| 2 | [Extreme cases — projection formula recap continued](#node-k5ojfq0)<br><sub>Trường hợp đặc biệt — tiếp tục nhắc lại công thức chiếu</sub> |  |
| 3 | [Extreme cases — geometric intuition for b in C(A) and b ⟂ C(A)](#node-6a96qa7)<br><sub>Trường hợp đặc biệt — trực giác hình học khi b in C(A) và b ⟂ C(A)</sub> | [▶ Video 1](https://www.youtube.com/watch?v=ZmxPWbZiJHs)<br><sub>Vì sao b ∈ C(A) thì Pb = b, b ⟂ C(A) thì Pb = 0, và I − P chiếu lên N(Aᵀ)?</sub> |
| 4 | [Extreme cases — algebraic verification of Pb = b and Pb = 0](#node-yg6paoj)<br><sub>Trường hợp đặc biệt — kiểm chứng đại số Pb = b và Pb = 0</sub> |  |
| 5 | [Extreme cases — verification summary](#node-he5ncdf)<br><sub>Trường hợp đặc biệt — tổng kết kiểm chứng</sub> |  |
| | **Projection onto the left nullspace and matrix I - P** · Phép chiếu lên left nullspace và ma trận I - P | |
| 6 | [Matrix I - P — orthogonal decomposition b = p + e into C(A) and N(Aᵀ)](#node-kov66sh)<br><sub>Ma trận I - P — phân tích trực giao b = p + e vào C(A) và N(Aᵀ)</sub> |  |
| 7 | [Matrix I - P — projecting onto the left nullspace with I - P](#node-3b7wnzq)<br><sub>Ma trận I - P — chiếu lên left nullspace bằng ma trận I - P</sub> |  |
| 8 | [Matrix I - P — symmetry and idempotence properties of I - P](#node-j2e9bro)<br><sub>Ma trận I - P — tính chất đối xứng và lũy đẳng của I - P</sub> |  |
| | **Least squares fitting and the two geometric pictures** · Khớp bình phương cực tiểu và hai hình ảnh hình học | |
| 9 | [Least squares problem — motivation: finding the best-fit line](#node-w9nkjfp)<br><sub>Bài toán bình phương cực tiểu — động lực: tìm đường thẳng khớp nhất</sub> | [▶ Video 2](https://www.youtube.com/watch?v=c83yY6-ViMo)<br><sub>Vì sao hình chiếu và giải tích cho cùng nghiệm least squares?</sub> |
| 10 | [Least squares problem — best approximate solution when Ax = b has no solution](#node-4kbw1yf)<br><sub>Bài toán bình phương cực tiểu — nghiệm xấp xỉ tốt nhất khi Ax = b vô nghiệm</sub> |  |
| 11 | [Least squares problem — defining the sum of squared errors](#node-f0131ga)<br><sub>Bài toán bình phương cực tiểu — định nghĩa tổng bình phương sai số</sub> |  |
| 12 | [Least squares problem — connection to linear regression in statistics](#node-qybrvyy)<br><sub>Bài toán bình phương cực tiểu — liên hệ với hồi quy tuyến tính trong thống kê</sub> |  |
| 13 | [Least squares problem — squared errors and sensitivity to outliers](#node-eth529a)<br><sub>Bài toán bình phương cực tiểu — sai số bình phương và độ nhạy với ngoại lai</sub> |  |
| 14 | [Least squares problem — assumption of data without outliers](#node-01672jn)<br><sub>Bài toán bình phương cực tiểu — giả định dữ liệu không có điểm ngoại lai</sub> |  |
| 15 | [Least squares problem — vertical errors e_i in the data space](#node-7674oyq)<br><sub>Bài toán bình phương cực tiểu — sai số thẳng đứng e_i trong không gian dữ liệu</sub> |  |
| 16 | [Least squares problem — replacing b with solvable projection vector p](#node-zgpgk6i)<br><sub>Bài toán bình phương cực tiểu — thay b bằng vector hình chiếu p để giải được</sub> |  |
| 17 | [Least squares problem — first picture: fitting line in 2D data space](#node-onzn0v0)<br><sub>Bài toán bình phương cực tiểu — hình ảnh thứ nhất: đường thẳng trong không gian 2D</sub> |  |
| 18 | [Least squares problem — second picture: projection onto C(A) in R^m](#node-9n4dt3v)<br><sub>Bài toán bình phương cực tiểu — hình ảnh thứ hai: phép chiếu lên C(A) trong R^m</sub> |  |
| | **Normal equations and fitting a line to data** · Hệ phương trình chuẩn và khớp đường thẳng dữ liệu | |
| 19 | [Normal equations — derivation of AᵀAx̂ = Aᵀb from orthogonality](#node-gpz01cc)<br><sub>Hệ phương trình chuẩn — suy dẫn AᵀAx̂ = Aᵀb từ tính trực giao</sub> |  |
| 20 | [Normal equations — symmetry and invertibility of matrix AᵀA](#node-nir3uvv)<br><sub>Hệ phương trình chuẩn — tính đối xứng và khả nghịch của ma trận AᵀA</sub> |  |
| 21 | [Normal equations — example: setting up 2x2 system for 3 data points](#node-rigclww)<br><sub>Hệ phương trình chuẩn — ví dụ: lập hệ 2x2 cho 3 điểm dữ liệu</sub> |  |
| 22 | [Normal equations — alternative derivation via calculus partial derivatives](#node-rpxfd96)<br><sub>Hệ phương trình chuẩn — cách suy dẫn khác bằng đạo hàm riêng trong giải tích</sub> |  |
| 23 | [Normal equations — equivalence between calculus and linear projection](#node-jmdgmei)<br><sub>Hệ phương trình chuẩn — sự tương đương giữa giải tích và phép chiếu tuyến tính</sub> |  |
| 24 | [Normal equations — example: solving the 2x2 system for coefficients C and D](#node-078cpvr)<br><sub>Hệ phương trình chuẩn — ví dụ: giải hệ 2x2 tìm hệ số C và D</sub> |  |
| 25 | [Normal equations — example: resulting best-fit line equation](#node-81mcedt)<br><sub>Hệ phương trình chuẩn — ví dụ: phương trình đường thẳng khớp nhất thu được</sub> |  |
| 26 | [Normal equations — example: computing projection p and error vector e](#node-f4eju4e)<br><sub>Hệ phương trình chuẩn — ví dụ: tính vector hình chiếu p và vector sai số e</sub> |  |
| 27 | [Normal equations — example: verifying orthogonality p ⟂ e and e ⟂ C(A)](#node-6eofzkb)<br><sub>Hệ phương trình chuẩn — ví dụ: kiểm tra trực giao p ⟂ e và e ⟂ C(A)</sub> |  |
| 28 | [Normal equations — contrasting line coefficients with vector components](#node-qaulzr2)<br><sub>Hệ phương trình chuẩn — phân biệt hệ số đường thẳng và thành phần vector</sub> |  |
| 29 | [Normal equations — summary of least squares solution method](#node-ld4nqy7)<br><sub>Hệ phương trình chuẩn — tổng kết phương pháp giải bình phương cực tiểu</sub> |  |
| | **Invertibility of AᵀA for independent columns** · Tính khả nghịch của AᵀA khi các cột độc lập | |
| 30 | [Invertibility of AᵀA — motivation: checking when AᵀA is invertible](#node-taomu1c)<br><sub>Tính khả nghịch của AᵀA — động lực: khảo sát điều kiện AᵀA khả nghịch</sub> |  |
| 31 | [Invertibility of AᵀA — statement: independent columns of A imply AᵀA invertible](#node-lsrpf0x)<br><sub>Tính khả nghịch của AᵀA — phát biểu: các cột của A độc lập thì AᵀA khả nghịch</sub> |  |
| 32 | [Invertibility of AᵀA — proof (1/4): strategy showing AᵀAx = 0 implies x = 0](#node-erki4wx)<br><sub>Tính khả nghịch của AᵀA — chứng minh (1/4): chiến lược chỉ ra AᵀAx = 0 suy ra x = 0</sub> |  |
| 33 | [Invertibility of AᵀA — proof (2/4): multiplying by xᵀ to obtain xᵀAᵀAx = 0](#node-m61e6dh)<br><sub>Tính khả nghịch của AᵀA — chứng minh (2/4): nhân xᵀ để có xᵀAᵀAx = 0</sub> |  |
| 34 | [Invertibility of AᵀA — proof (3/4): equating \|\|Ax\|\|² = 0 to conclude Ax = 0](#node-54qkul5)<br><sub>Tính khả nghịch của AᵀA — chứng minh (3/4): biến đổi \|\|Ax\|\|² = 0 để suy ra Ax = 0</sub> |  |
| 35 | [Invertibility of AᵀA — proof (4/4): independent columns guarantee x = 0](#node-ho17455)<br><sub>Tính khả nghịch của AᵀA — chứng minh (4/4): các cột độc lập tuyến tính dẫn tới x = 0</sub> |  |
| 36 | [Invertibility of AᵀA — summary: N(AᵀA) = N(A) = {0} implies invertibility](#node-jpltfxn)<br><sub>Tính khả nghịch của AᵀA — tổng kết: N(AᵀA) = N(A) = {0} dẫn tới tính khả nghịch</sub> |  |
| 37 | [Invertibility of AᵀA — application: confirming AᵀA is invertible in the example](#node-4cpzh0f)<br><sub>Tính khả nghịch của AᵀA — ứng dụng: xác nhận AᵀA khả nghịch trong ví dụ</sub> |  |
| | **Introduction to orthonormal vectors and bases** · Giới thiệu về các vector và cơ sở trực chuẩn | |
| 38 | [Orthonormal vectors — preview: orthogonal columns guarantee linear independence](#node-qq18y6p)<br><sub>Vector trực chuẩn — giới thiệu: các cột trực giao luôn độc lập tuyến tính</sub> |  |
| 39 | [Orthonormal vectors — example: orthogonal unit vectors](#node-5k1xpy3)<br><sub>Vector trực chuẩn — ví dụ: các vector đơn vị trực giao</sub> |  |
| 40 | [Orthonormal vectors — outlook: advantages of choosing an orthonormal basis](#node-ohso8c3)<br><sub>Vector trực chuẩn — hướng tiếp cận: ưu điểm khi chọn cơ sở trực chuẩn</sub> |  |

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

> ▶ **Video 1/2** bắt đầu ở note này (note 3/40) · [Video 2 ↓](#node-w9nkjfp) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/aqub9celwln.png" width="80%"></kbd></p>

> [!NOTE]
> gs đề nghị ta nghĩ về **2 extreme case**:
>
>
>
>   − Nếuvector **b ĐÃ NẰM trong column space** thì khi project b lên column space của A (bằng projection matrix P) đương nhiên sẽ c**hẳng thay đổi g**ì: **Pb = b**
>
>
>
>   − Nếu vector **b VUÔNG GÓC VỚI cols space của A**, thì dễ thấy sau khi project, ta sẽ **chỉ còn zero vector**. (hình dung vector b, và đường thẳng đi qua gốc (vì phải như vậy mới là subspace, nhớ không) thì nếu vector b vuông góc với đường thẳng, đương nhiên khi project sẽ ngay tại zero, tức kết quả projection chỉ là vector zero)
>
>
>
> b
>
>
>
> tìm p là hình chiếu của b lên C(A)
>
>
>
> p ∈ C(A), do đó p là một tổ hợp tuyến tính nào của các vector cột của A: p = Ax̂
>
>
>
> e = b - p: e vuông góc với C(A)
>
>
>
> a1ᵀe = 0, a2ᵀe = 0,...
>
>
>
> Aᵀe = 0
>
>
>
> C(A) với N(Aᵀ): orthogonal complement
>
>
>
> e ∈ N(Aᵀ) do Aᵀe = 0
>
>
>
> nullspace của Aᵀ: {x: Aᵀx = 0}
>
>
>
> Aᵀ(b - Ax̂ ) = 0 ⇔ Aᵀb = AᵀAx̂ normal equation
>
>
>
> nếu AᵀA invertible, nhân hai vế cho (AᵀA)⁻¹:
>
>
>
> x̂ = (AᵀA)⁻¹Aᵀb
>
>
>
> p = Ax̂ = A(AᵀA)⁻¹Aᵀb
>
>
>
> P = A(AᵀA)⁻¹Aᵀ
>
>
>
> ---
>
>
>
> i) b ∈ C(A): b cũng phải là một tổ hợp tuyến tính của các vector ai:
>
>
>
> b = Ax
>
>
>
> p = Pb = A(AᵀA)⁻¹AᵀAx = Ax = b
>
>
>
> ii) b ⊥ C(A):
>
>
>
> ⇒ b ∈ N(Aᵀ) ⇔ Aᵀb = 0 
>
>
>
> p = Pb = A(AᵀA)⁻¹Aᵀb = 0

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=ZmxPWbZiJHs)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn xác bản chất hình học và đại số của hai trường hợp cực trị khi chiếu một vector lên không gian cột.
>
> **✓ Strengths**
> - Hiểu rõ trực giác hình học: vector đã nằm trong không gian con thì hình chiếu chính là nó, còn vector vuông góc thì hình chiếu triệt tiêu về vector 0.
> - Liên hệ chính xác tính chất của không gian con (subspace) là luôn phải đi qua gốc tọa độ.
>
> **💡 Deeper notes**
> - Về mặt đại số tuyến tính, việc b vuông góc với column space của A (C(A)) đồng nghĩa với việc b thuộc left nullspace của A (N(A^T)), khi đó A^T b = 0 nên Pb = A(A^T A)^(-1) A^T b = 0.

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú giải thích rất xuất sắc, chặt chẽ và chính xác về mặt đại số cho cả hai trường hợp từ công thức ma trận chiếu.
>
> **✓ Strengths**
> - Biểu diễn chính xác điều kiện b thuộc C(A) thành b = Ax và chứng minh Pb = b qua việc triệt tiêu giữa nghịch đảo và tích AᵀA.
> - Liên hệ chuẩn xác giữa việc b vuông góc với C(A) với không gian hạch N(Aᵀ), từ đó suy ra Aᵀb = 0 để chứng minh Pb = 0.
>
> **💡 Deeper notes**
> - Công thức P = A(AᵀA)⁻¹Aᵀ ngầm giả định các cột của A độc lập tuyến tính để ma trận AᵀA khả nghịch.

<br>

<a id="node-he5ncdf"></a>

###### Extreme cases — verification summary
<sub>Trường hợp đặc biệt — tổng kết kiểm chứng</sub>

<p align="center"><kbd><img src="assets/wbb5b0u41t.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/du8at1fllz.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/b7jy05egvl8.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **10/100** · ✗ Fix first
>
> Ghi chú quá sơ sài và chưa thể hiện bất kỳ nội dung hay kiến thức nào từ bài giảng về ma trận chiếu. Bạn cần ghi chép lại công thức và các tính chất cốt lõi của phép chiếu để phục vụ việc học tập.
>
> **🔴 Critical issues**
>
> **1.** *"Gs: correct"*
>
> Ghi chú hoàn toàn không ghi lại bất kỳ định nghĩa, công thức ma trận chiếu P = A(A^T A)^{-1}A^T hay tính chất nào được giảng trên bảng, khiến người học không lưu giữ được mô hình kiến thức bài học.
>
>
> **💡 Deeper notes**
> - Ma trận chiếu vuông P = A(A^T A)^{-1}A^T có hai tính chất đặc trưng cơ bản: đối xứng (P^T = P) và lũy thoái (P^2 = P).
> - Nếu vector b nằm hoàn toàn trong không gian cột C(A) thì Pb = b; nếu b vuông góc với C(A) (tức nằm trong không gian hạch trái N(A^T)) thì hình chiếu Pb = 0.

<br>

<a id="node-kov66sh"></a>

###### Matrix I - P — orthogonal decomposition b = p + e into C(A) and N(Aᵀ)
<sub>Ma trận I - P — phân tích trực giao b = p + e vào C(A) và N(Aᵀ)</sub>

<p align="center"><kbd><img src="assets/rpk5v1zr04l.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/b7jy05egvl8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iyxsnfe9ca.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/75ecp9k6065.png" width="80%"></kbd></p>

> [!NOTE]
> Một hình ảnh rất hay và cũng có thể hiểu. Khi b nằm trong R^m (không gian lớn, chứa cols space của A). Và cols space của A, cùng với nullspace của Aᵀ sẽ có tổng dimension là m, tức là basis của chúng sẽ tạo basis R^m chúng tổng lại sẽ là toàn bộ Rm
>
>
>
> (gọi là C(A) và N(Aᵀ) ORTHOGONAL COMPLEMENT)
>
>
>
> Vậy thì nếu ta project b lên C(A), để có p NẰM TRÊN C(A), thì vì b = p + e nên phần còn lại - e, CHÍNH LÀ NẰM TRÊN NULLSPACE CỦA Aᵀ
>
>
>
> Mà việc Aᵀe = 0 thể hiện e vuông góc với các row của Aᵀ cũng là vuông góc các cột của A, vì theo hình học, chiếu b xuống C(A) để có p thì e = b - p phải vuông góc với C(A), cũng đồng nghĩa với việc nó vuông góc với mọi column của A) thì ý chính là Aᵀe = 0 cũng thể hiện e là solution của Aᵀy = 0, mà theo định nghĩa, đó chính là LEFT NULLSPACE.
>
>
>
> Vậy ý nói, ngay từ định nghĩa đã cho thấy e thuộc left nullspace để rồi khi project b lên C(A), để có p thuộc C(A) = Ax̂, và e là b− p thì ta đã tách b thành 2 vector: một thuộc C(A) và một thuộc N(Aᵀ)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú nắm bắt xuất sắc và chính xác bản chất hình học lẫn đại số của phép chiếu trực giao và phân rã vector trong định lý cơ bản của đại số tuyến tính.
>
> **✓ Strengths**
> - Hiểu rõ bản chất $C(A)$ và $N(A^T)$ là hai không gian bù trực giao (orthogonal complements) của nhau trong $\mathbb{R}^m$, với tổng số chiều bằng $m$.
> - Kết nối nhuần nhuyễn giữa trực giác hình học ($e \perp C(A)$) và đại số ($A^T e = 0$ nghĩa là $e$ trực giao với mọi cột của $A$).
> - Nhận diện chính xác việc chiếu vector $b$ thực chất là phân rã $b$ thành tổng trực tiếp của hai thành phần: $p \in C(A)$ và $e \in N(A^T)$.
>
> **💡 Deeper notes**
> - Hai không gian bù trực giao này tạo thành tổng trực tiếp (direct sum): $\mathbb{R}^m = C(A) \oplus N(A^T)$, bảo đảm rằng sự phân rã $b = p + e$ là duy nhất cho mọi vector $b$.
> - Thành phần $p \in C(A)$ luôn viết được dưới dạng $p = A\hat{x}$, trong đó $\hat{x}$ chính là nghiệm bình phương tối thiểu (least squares solution) của hệ $Ax = b$ khi hệ vô nghiệm.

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú hoàn toàn chính xác và nắm bắt trọn vẹn bản chất hình học lẫn đại số của ma trận bù (I - P) chiếu lên không gian hạch trái N(Aᵀ).
>
> **✓ Strengths**
> - Hiểu chính xác mối quan hệ trực giao giữa không gian cột C(A) và không gian hạch trái N(Aᵀ).
> - Biến đổi đại số e = b - p = (I - P)b rất mạch lạc và đúng với bài giảng của giáo sư Strang.
>
> **💡 Deeper notes**
> - Ma trận (I - P) cũng thừa hưởng đầy đủ 2 tính chất cơ bản của một projection matrix: đối xứng ((I - P)ᵀ = I - P) và lũy đẳng ((I - P)² = I - P).

<br>

<a id="node-j2e9bro"></a>

###### Matrix I - P — symmetry and idempotence properties of I - P
<sub>Ma trận I - P — tính chất đối xứng và lũy đẳng của I - P</sub>

<p align="center"><kbd><img src="assets/dwr30lj8o7.png" width="80%"></kbd></p>

> [!NOTE]
> Và khái quát là nếu ta project b lên một subspace bằng matrix P thì I - P sẽ là matrix giúp project b lên cái subspace vuông góc với cái subspace đầu tiên
>
>
>
> Và I - P cũng thỏa các tính chất của projection matrix: 
>
>
>
> (I-P)ᵀ =  I-P , (I-P)² = I-P

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và cô đọng nội dung bài giảng về ma trận chiếu I - P lên không gian trực giao cùng hai tính chất cốt lõi của nó.
>
> **✓ Strengths**
> - Hiểu chính xác vai trò hình học của ma trận I - P là chiếu lên không gian trực giao với không gian chiếu ban đầu.
> - Nắm vững hai tính chất đại số quan trọng của ma trận chiếu trực giao: tính đối xứng ((I - P)ᵀ = I - P) và tính lũy đẳng ((I - P)² = I - P).
>
> **💡 Deeper notes**
> - Về thuật ngữ chuẩn trong đại số tuyến tính, 'cái subspace vuông góc' được gọi là không gian bù trực giao (orthogonal complement, ký hiệu là Sᗮ).
> - Tính chất đối xứng (I - P)ᵀ = I - P dựa trên tiền đề P là ma trận chiếu trực giao (orthogonal projection, Pᵀ = P); nếu là phép chiếu xiên (oblique projection) thì chỉ có tính lũy đẳng P² = P chứ không nhất thiết đối xứng.

<br>

<a id="node-w9nkjfp"></a>

###### Least squares problem — motivation: finding the best-fit line
<sub>Bài toán bình phương cực tiểu — động lực: tìm đường thẳng khớp nhất</sub>

> ▶ **Video 2/2** bắt đầu ở note này (note 9/40) · [↑ Video 1](#node-6a96qa7) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/yntqh9bbw7e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/qgclcwop5f.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/kv4n05mvqbj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/fqn3m8qmcv5.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ta sẽ tiếp tục dùng **projection matrix** để **giải bài toán least square** này: **Tìm đường thẳng** sao cho **giảm thiểu error** khi tìm cách đi qua 3 điểm này
>
>
>
> Nhắc lại rằng ta đang ở **trong tình huống** mà **không thể tìm được C,D sao cho đường thẳng đi qua hẳn 3 điểm**.
>
>
>
> Mà biểu hiện là ta có **Ax=b với A có nhiều row hơn cols (khiến C(A) không bao trùm Rm)** và **b lại không nằm trong cols space**, dẫn đến không thể solve được.
>
>
>
> Nhưng ta sẽ **cố gắng làm tốt nhất có thể**, bằng cách **project b lên colums space của A**, mang ý nghĩa là **tìm điểm p nằm trong C(A) sao cho nó gần nhất với b**.
>
>
>
> Để rồi ta **tìm solution của bài toán Ax̂ = p** (vốn lúc này đã có thể **solvable do p đã nằm trong C(A)**) thì solution đó là một **solution của bài toán gần nhất** với bài toán đầu không thể giải.
>
>
>
> Trong trường hợp này C, D không thể tìm được, thì thông qua việc giải bài toán gần nhất, ta **tìm đường thẳng đi sát nhất** với các điểm, tối thiểu được error
>
>
>
>
>
> minimize theo 𝐮 ∈ C(A): 𝐮ᵀ𝐮 - 2𝐛ᵀ𝐮 + 𝐛ᵀ𝐛
>
>
>
> minimize 𝐱 : f(𝐱) = (1/2)(𝐀𝐱)ᵀ𝐀𝐱 - 𝐛ᵀ(𝐀𝐱) + (1/2)𝐛ᵀ𝐛
>
>
>
> = (1/2)𝐱ᵀ𝐀ᵀ𝐀𝐱 - 𝐛ᵀ𝐀𝐱 + (1/2)𝐛ᵀ𝐛
>
>
>
> = (1/2)𝐱ᵀ𝐀ᵀ𝐀𝐱 + (-𝐀ᵀ𝐛)ᵀ𝐱 + (1/2)𝐛ᵀ𝐛
>
>
>
> Với hàm f(𝐱) = (1/2) 𝐱ᵀ𝐏𝐱 + 𝐪ᵀ𝐱 + r, 𝐏 đối xứng
>
>
>
> ∇f(𝐱) = 𝐏𝐱 + 𝐪
>
>
>
> Áp dụng ở đây, ∇f(𝐱) = 𝐀ᵀ𝐀𝐱 - 𝐀ᵀ𝐛
>
>
>
> Theo điều kiện cần tối ưu bậc nhất:
>
>
>
> 𝐀ᵀ𝐀𝐱 - 𝐀ᵀ𝐛 = 0
>
>
>
> ⇔ 𝐀ᵀ𝐀𝐱 = 𝐀ᵀ𝐛
>
>
>
> Nếu 𝐀 full column rank, giúp 𝐀ᵀ𝐀 invertible, nhân hai vế cho (𝐀ᵀ𝐀)⁻¹
>
>
>
> (𝐀ᵀ𝐀)⁻¹𝐀ᵀ𝐀𝐱 = (𝐀ᵀ𝐀)⁻¹𝐀ᵀ𝐛
>
>
>
> ⇔ 𝐈𝐱 = (𝐀ᵀ𝐀)⁻¹𝐀ᵀ𝐛
>
>
>
> ⇔ 𝐱 = (𝐀ᵀ𝐀)⁻¹𝐀ᵀ𝐛
>
>
>
> Đó là 𝐱 giúp cho 𝐮 = 𝐀𝐱: là vector trong C(𝐀) mà gần với 𝐛 nhất ⇒ 𝐮 = 𝐩 = 𝐀(𝐀ᵀ𝐀)⁻¹𝐀ᵀ𝐛 chính là hình chiếu vuông góc của 𝐛 lên C(𝐀)
>
>
>
> ⇒ matrix chiếu 𝐏 = 𝐀(𝐀ᵀ𝐀)⁻¹𝐀ᵀ

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=c83yY6-ViMo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú giải thích rất chính xác và trực quan bản chất hình học của phương pháp bình phương tối tiểu thông qua phép chiếu trực giao.
>
> **✓ Strengths**
> - Nắm vững nguyên nhân đại số tuyến tính khiến hệ phương trình không có nghiệm: ma trận có nhiều hàng hơn cột nên C(A) là không gian con thực sự của R^m và vector b không thuộc C(A).
> - Hiểu chuẩn xác bản chất của nghiệm least squares x̂: chuyển từ bài toán vô nghiệm Ax = b sang bài toán luôn giải được A x̂ = p với p là hình chiếu trực giao của b lên C(A).
>
> **💡 Deeper notes**
> - Cần lưu ý thêm rằng việc cực tiểu hóa sai số error ở đây cụ thể là cực tiểu hóa chuẩn bình phương khoảng cách theo phương thẳng đứng ||e||^2 = ||b - Ax||^2, tương ứng với việc vector sai số e vuông góc với C(A).

<br>

<a id="node-4kbw1yf"></a>

###### Least squares problem — best approximate solution when Ax = b has no solution
<sub>Bài toán bình phương cực tiểu — nghiệm xấp xỉ tốt nhất khi Ax = b vô nghiệm</sub>

<p align="center"><kbd><img src="assets/undl59rhyxp.png" width="80%"></kbd></p>

> [!NOTE]
> chỗ này để ý gs ghi sai, b phải là \[1,2,2\].
>
>
>
> nhưng như bài trước kết thúc khi đang nói rằng ta có matrix a cao ốm thế này, b không nằm trong c(a) nên ax=b không có solution.
>
>
>
> vậy thì như gs nói, ta không có solution, nhưng ta có thể có "best solution" - là ĉ, d̂ sao cho minimize error

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác và sắc bén khi nhận ra lỗi ghi chép của giảng viên trên bảng, đồng thời nắm bắt trọn vẹn bản chất bài toán bình phương tối thiểu (least squares).
>
> **✓ Strengths**
> - Quan sát rất tinh tế khi phát hiện vector b trên bảng cần phải là [1, 2, 2] dựa trên hệ phương trình và các điểm dữ liệu.
> - Nắm vững bản chất hình học không gian con: ma trận A 'cao ốm' (overdetermined system) và b không thuộc C(A) nên Ax = b vô nghiệm.
> - Hiểu chính xác mục tiêu của phương pháp bình phương tối thiểu là tìm nghiệm tối ưu (best solution) x̂ = [Ĉ, D̂]^T để cực tiểu hóa chuẩn sai số ||e||^2.
>
> **💡 Deeper notes**
> - Về mặt hình học, nghiệm tối ưu x̂ đạt được khi ta chiếu trực giao vector b lên không gian cột C(A) để thu được hình chiếu p = Ax̂, khi đó vector sai số e = b - Ax̂ sẽ vuông góc với C(A).
> - Nghiệm x̂ là duy nhất nếu các cột của A độc lập tuyến tính, điều này bảo đảm ma trận A^T A khả nghịch và x̂ = (A^T A)^(-1) A^T b.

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
> Một là, error là **các sai sót khi ta dùng best solution** - least square, tức **là phần "sai khác" giữa nó (Ax)** và **giá trị b** thực tế. Ta sẽ định nghĩa error là **tổng bình phương các error**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất sai số tổng thể trong bài toán bình phương tối thiểu (least squares) theo góc nhìn sai khác giữa mô hình Ax và dữ liệu thực tế b.
>
> **✓ Strengths**
> - Nắm chính xác khái niệm vector sai số e là độ lệch giữa vector dự đoán Ax và vector thực tế b.
> - Hiểu đúng mục tiêu tối ưu hóa (overall error) là cực tiểu hóa tổng bình phương các sai số thành phần (squared norm ||e||^2 = e_1^2 + e_2^2 + e_3^2).
>
> **💡 Deeper notes**
> - Bạn mới đề cập đến hình ảnh thứ nhất (góc nhìn đại số/dữ liệu điểm: khoảng cách thẳng đứng từ điểm đến đường thẳng). Hình ảnh thứ hai mà giáo sư Strang thường nhấn mạnh là hình học vector trong R^m: vector b được chiếu trực giao vuông góc lên không gian cột C(A) để tìm nghiệm p = Ax̂ gần nhất.

<br>

<a id="node-qybrvyy"></a>

###### Least squares problem — connection to linear regression in statistics
<sub>Bài toán bình phương cực tiểu — liên hệ với hồi quy tuyến tính trong thống kê</sub>

<p align="center"><kbd><img src="assets/0dzov6qi2g67.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói thêm trong **statistic**, đây là
> bài toán **linear regression.**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú hoàn toàn chính xác khi liên hệ bài toán xấp xỉ đường thẳng theo phương pháp bình phương tối thiểu trong đại số tuyến tính với bài toán hồi quy tuyến tính (linear regression) trong thống kê.
>
> **✓ Strengths**
> - Nắm bắt chính xác bản chất và tên gọi của bài toán trong lĩnh vực xác suất thống kê là hồi quy tuyến tính (linear regression).
>
> **💡 Deeper notes**
> - Trong hồi quy tuyến tính cổ điển (OLS), bài toán tối thiểu hóa tổng bình phương các sai số theo phương thẳng đứng (e1, e2, e3) tương đương về mặt hình học đại số tuyến tính với việc tìm hình chiếu trực giao của vector b lên không gian cột C(A).

<br>

<a id="node-eth529a"></a>

###### Least squares problem — squared errors and sensitivity to outliers
<sub>Bài toán bình phương cực tiểu — sai số bình phương và độ nhạy với ngoại lai</sub>

<p align="center"><kbd><img src="assets/896w0mldn1v.png" width="80%"></kbd></p>

> [!NOTE]
> Và trong statistic người ta **quan tâm đến outlier**, vì **chỉ cần 1 outlier** nó sẽ **khiến kết quả bị lệch rất đáng kể**.
>
>
>
>  Và least square thì rất nhạy cảm với outlier

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và nắm đúng trọng tâm bài giảng về tính nhạy cảm của phương pháp bình phương tối thiểu trước các điểm ngoại lai (outliers).
>
> **✓ Strengths**
> - Nắm bắt chính xác đặc tính nhạy cảm của Least Squares đối với outlier: chỉ cần một điểm ngoại lai cũng có thể làm sai lệch đáng kể đường hồi quy.
>
> **💡 Deeper notes**
> - Về mặt bản chất toán học, Least Squares nhạy cảm với outlier do hàm mục tiêu cực tiểu hóa tổng bình phương sai số, khiến các sai số lớn bị phóng đại và kéo đường thẳng về phía điểm đó; các phương pháp Robust Regression (như chuẩn L1 hoặc Huber loss) thường được dùng để khắc phục nhược điểm này.

<br>

<a id="node-01672jn"></a>

###### Least squares problem — assumption of data without outliers
<sub>Bài toán bình phương cực tiểu — giả định dữ liệu không có điểm ngoại lai</sub>

<p align="center"><kbd><img src="assets/rgoez2labh.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ giả sử là
> không có outlier

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm bắt chính xác ý của giáo sư khi tạm thời bỏ qua điểm ngoại lai (outlier) để xét mô hình hồi quy tiêu chuẩn.
>
> **✓ Strengths**
> - Ghi chép chính xác bước giả định trong bài giảng khi loại bỏ điểm ngoại lai để tiến hành khớp đường thẳng.
>
> **💡 Deeper notes**
> - Phương pháp bình phương tối thiểu (Least Squares) rất nhạy cảm với outlier; việc tạm thời bỏ qua giúp quan sát mô hình ban đầu trước khi đánh giá mức độ ảnh hưởng của sai số lớn.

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

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác các khái niệm trên hình vẽ của giáo sư: p là các điểm nằm trên đường thẳng (hình chiếu) và e là sai số (độ lệch) giữa điểm dữ liệu b thực tế và p.
>
> **🟡 Minor issues**
>
> **1.** *"khoảng cách từ p1 đến b1 là error 1 (e1)"*
>
> Về mặt toán học trong đại số tuyến tính, sai số vector e = b - p là độ lệch có dấu (signed error/residual theo phương thẳng đứng) chứ không đơn thuần chỉ là khoảng cách hình học luôn dương.
>
>
> **✓ Strengths**
> - Nhận diện chính xác p1, p2, p3 là các điểm dự đoán (nằm trên đường thẳng fit).
> - Hiểu đúng bản chất của e1, e2, e3 là các sai số (errors/residuals) nối giữa điểm dữ liệu thực tế b và điểm tương ứng trên đường thẳng p.
>
> **💡 Deeper notes**
> - Trong bài toán bình phương tối thiểu (least squares), các sai số e_i được đo theo phương thẳng đứng (vertical distance/residual), không phải khoảng cách vuông góc với đường thẳng.

<br>

<a id="node-zgpgk6i"></a>

###### Least squares problem — replacing b with solvable projection vector p
<sub>Bài toán bình phương cực tiểu — thay b bằng vector hình chiếu p để giải được</sub>

<p align="center"><kbd><img src="assets/utn8v62sfw8.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì gs hỏi là: **3 điểm p1, p2, p3 là gì**?
>
>
>
> gs: nó là **3 điểm nằm trên line**, phải không.
>
>
>
> và hãy nhìn **matrix này**, **bên phải** của 3 equation, ta có **b1, b2, b3**
>
>
>
> và chính **vì b có giá trị như vậy**, nên nó tạo ra **3 điểm không nằm trên đường thẳng**. nên ta không thể tìm được c, d giúp vẽ ra đường thằng đi qua cả 3 điểm được.
>
>
>
> gs nói tiếp, thế thì sẽ như thế nào nếu tôi để p1, p2, p3 vào đây, thì khi đó, có thể tìm ra c, d được hay, có thể vẽ một đường thẳng qua p1, p2, p3 được. hay nói cách khác, có thể solve được equation system
>
>
>
> (chú ý gs đang dùng b1, b2, b3 chỉ giá trị của bên phải của equation, cũng là tên của mấy cái điểm trong đồ thị)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác bản chất hình học và đại số của bài toán bình phương tối thiểu (least squares): hệ $Ax = b$ vô nghiệm do 3 điểm không thẳng hàng, nhưng nếu thay bằng hình chiếu $p$ thì hệ $A\hat{x} = p$ sẽ có nghiệm.
>
> **✓ Strengths**
> - Hiểu chính xác lý do hệ phương trình vô nghiệm: 3 điểm thực tế không cùng nằm trên một đường thẳng nên không tồn tại cặp $(C, D)$ thoả mãn cả 3 phương trình.
> - Nắm bắt đúng ý tưởng thay thế vector $b$ bằng vector hình chiếu $p$ để đưa về một hệ phương trình có nghiệm chính xác.
>
> **💡 Deeper notes**
> - Cần lưu ý có 2 không gian hình học song song: không gian dữ liệu 2D $(t, y)$ nơi ta tìm đường thẳng khớp nhất qua các điểm, và không gian vector $\mathbb{R}^3$ nơi vector $b = (b_1, b_2, b_3)^T$ được chiếu vuông góc xuống không gian cột $C(A)$ để tạo thành $p$.

<br>

<a id="node-onzn0v0"></a>

###### Least squares problem — first picture: fitting line in 2D data space
<sub>Bài toán bình phương cực tiểu — hình ảnh thứ nhất: đường thẳng trong không gian 2D</sub>

<p align="center"><kbd><img src="assets/2sf5fbt02wy.png" width="80%"></kbd></p>

> [!NOTE]
> và bởi vì p1, p2, p3 đã nằm trong đường thẳng y = c + dt và vector p = (p1, p2, p3) khi đó **đã nằm trong column space của matrix a**. và nó **chính là vector trong column space mà gần nhất với vector b**
>
>
>
> chú ý: đừng lú lẫn nhé, **đường thằng y = C + Dt không hề là một đường thẳng trong cols space của A**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác bản chất hình học của bài toán bình phương tối thiểu (least squares): phân biệt rõ ràng giữa hình vẽ dữ liệu 2D (đường thẳng t-y) và không gian vector 3D (phép chiếu vector p lên Column Space của A).
>
> **✓ Strengths**
> - Hiểu chính xác vector hình chiếu p = (p1, p2, p3) nằm trong không gian cột C(A) và là vector gần nhất với vector quan sát b.
> - Nắm bắt xuất sắc điểm nhấn cốt lõi của GS. Gilbert Strang: phân biệt rạch ròi đường thẳng hồi quy trong mặt phẳng 2D với không gian cột trong R^3 để tránh nhầm lẫn trực quan.
>
> **💡 Deeper notes**
> - Cụ thể hơn về mặt số chiều: không gian dữ liệu vẽ trên bảng là 2D (trục t và y), trong khi không gian vector là R^3, trong đó Column Space của A là một mặt phẳng 2 chiều đi qua gốc tọa độ trong R^3 chứa vector p.

<br>

<a id="node-9n4dt3v"></a>

###### Least squares problem — second picture: projection onto C(A) in R^m
<sub>Bài toán bình phương cực tiểu — hình ảnh thứ hai: phép chiếu lên C(A) trong R^m</sub>

<p align="center"><kbd><img src="assets/f8bhrzisfx.png" width="80%"></kbd></p>

> [!NOTE]
> Theo gs, phải **NHỚ LÀ TA CÓ HAI PICTURE**, và picture **này** là cái mà cho ta **hiểu rằng vector b, p nằm ở đâu**.
>
>
>
> Thế thì **b là vector đang nằm ngòai column space của A**, là subspace **span bởi hai cols vector** của A là (1,1,1) và (1,2,3)
>
>
>
> Ta **CHỌN P LÀ VECTOR NẰM TRONG C(A)** để **khiến hệ phương trình solvable**. Và ta sẽ **CHỌN p SAO CHO NÓ CHÍNH LÀ VECTOR NẰM TRONG C(A) MÀ GẦN NHẤT VỚI b**
>
>
>
> THÌ KHI ĐÓ **SOLVE RA C, D (tức component của x̂ khiến Ax̂ = p)** THÌ ĐÓ CHÍNH LÀ HAI HỆ SỐ LÀM NÊN LINE CÓ ERROR NHỎ NHẤT

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác bức tranh hình học của phương pháp bình phương tối thiểu (least squares) trong R^m và vai trò của hình chiếu p lên C(A).
>
> **✓ Strengths**
> - Hiểu rõ sự khác biệt giữa hai bức tranh hình học (không gian dữ liệu 2D vs không gian vector R^3).
> - Nắm chuẩn bản chất của vector hình chiếu p là vector gần b nhất nằm trong không gian cột C(A) để hệ Ax̂ = p khả giải.
> - Liên hệ chính xác giữa nghiệm x̂ của hệ Ax̂ = p với các hệ số C, D của đường thẳng hồi quy có sai số tối thiểu.
>
> **💡 Deeper notes**
> - Để vector p gần b nhất trong C(A), vector sai số e = b - p phải trực giao với C(A), tức là e nằm trong không gian hạch trái N(A^T), từ đó dẫn đến hệ phương trình chuẩn A^T A x̂ = A^T b.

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác và súc tích, tóm tắt đúng bản chất hình học của bài toán xấp xỉ bình phương tối thiểu và dẫn dắt ra Normal Equation từ quan hệ trực giao giữa error vector và column space.
>
> **✓ Strengths**
> - Nắm rất vững ý nghĩa hình học: vector hình chiếu p nằm trong không gian cột C(A) nên biểu diễn được dưới dạng p = Ax̂.
> - Lập luận chặt chẽ khi sử dụng tính chất trực giao e = b - p ⟂ C(A) để suy ra e ∈ N(Aᵀ) và dẫn tới phương trình chuẩn AᵀAx̂ = Aᵀb.
>
> **💡 Deeper notes**
> - Để tìm được nghiệm duy nhất x̂ = (AᵀA)⁻¹Aᵀb, ma trận A phải có các cột độc lập tuyến tính (full column rank), khi đó ma trận AᵀA mới khả nghịch.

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, nắm bắt đúng bản chất vấn đề và liên kết bài học cũ rất tốt về tính chất của ma trận AᵀA.
>
> **✓ Strengths**
> - Nhận diện đúng tính chất đối xứng (symmetric) và khả nghịch (invertible) của ma trận AᵀA trong bài toán bình phương tối thiểu.
> - Liên hệ chuẩn xác định lý từ bài trước: AᵀA khả nghịch khi và chỉ khi A có các cột độc lập tuyến tính (full column rank).
>
> **💡 Deeper notes**
> - Cụ thể với ma trận A = [1 1; 1 2; 1 3], hai cột [1 1 1]ᵀ và [1 2 3]ᵀ rõ ràng độc lập tuyến tính, nên AᵀA = [3 6; 6 14] có det = 3·14 - 6² = 6 ≠ 0, suy ra khả nghịch và xác định dương (positive definite).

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, nắm bắt đúng thủ thuật nhân ma trận khối $A^T[A \mid b] = [A^T A \mid A^T b]$ để tính đồng thời hai vế của phương trình chuẩn (normal equations).
>
> **✓ Strengths**
> - Hiểu đúng mẹo ghép vector $b$ vào bên phải ma trận $A$ để tính nhanh cả $A^T A$ và $A^T b$ trong một phép nhân.
> - Liên hệ chính xác kết quả phép nhân khối với hệ phương trình chuẩn $A^T A \hat{x} = A^T b$ tương ứng.
>
> **💡 Deeper notes**
> - Về mặt ký hiệu chặt chẽ, vector $b$ ở đây là vector cột kích thước $3 \times 1$ ($b = [1, 2, 2]^T$) để ghép thành ma trận khối kích thước $3 \times 3$.

<br>

<a id="node-rpxfd96"></a>

###### Normal equations — alternative derivation via calculus partial derivatives
<sub>Hệ phương trình chuẩn — cách suy dẫn khác bằng đạo hàm riêng trong giải tích</sub>

<p align="center"><kbd><img src="assets/um8lpii1qm.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs cho rằng tôi có thể dùng **Calculus** để **giải tìm C, D bằng cách tính derivative của error function w.r.t C** và **cho nó bằng 0**, và tính derivative của error function w.r.t D và cho nó bằng 0
>
>
>
> Để rồi ta sẽ có hai phương trình giúp giải C, D
>
>
>
> Dễ thấy df/dC = 2(C+D-1) + 2(C+2D-2) + 2(C+3D-2) = 2C+2D-2+2C+4D-4+2C+6D-4=6C+12D-10 nên df/dC = 0 ⇔ 6C+12D-10=0 ⇔ **3C+6D=5**
>
>
>
> và tương tự df/dD = 0 cũng cho ta phương trình thứ 2 **6C + 14D = 11**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và đầy đủ. Bạn đã tự thực hiện phép tính đạo hàm riêng theo Calculus và rút ra đúng hệ phương trình chuẩn (normal equations).
>
> **✓ Strengths**
> - Tính toán đạo hàm riêng chính xác tuyệt đối cho cả hai biến C và D.
> - Liên kết tốt giữa ý tưởng tối thiểu hoá sai số bình phương bằng giải tích (calculus) và việc thiết lập hệ phương trình tuyến tính.
>
> **💡 Deeper notes**
> - Hệ hai phương trình thu được từ giải tích (3C + 6D = 5 và 6C + 14D = 11) chính là hệ phương trình chuẩn A^T * A * x_hat = A^T * b trong đại số tuyến tính.

<br>

<a id="node-jmdgmei"></a>

###### Normal equations — equivalence between calculus and linear projection
<sub>Hệ phương trình chuẩn — sự tương đương giữa giải tích và phép chiếu tuyến tính</sub>

<p align="center"><kbd><img src="assets/f5ovmrbezti.png" width="80%"></kbd></p>

> [!NOTE]
> vVà hai phương trình đó, cũng sẽ chính là hai phương trình ta có ở đây. có nghĩa là gs liên kết hai thứ:
>
>
>
> C, D khiến mean square error nhỏ nhất cũng chính là C, D giúp combine cols của A để cho ra p - vốn là hình chiếu của b lên cols space C(A)
>
>
>
> Hay bằng việc project b lên C(A) để có p và giải hệ phương trình thay thế Ax̂ = p thì solution chính là best solution - là hệ số của đường thẳng đi qua gần nhất với các điểm b (giúp giảm tối thiểu square error)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và sâu sắc mối liên hệ cốt lõi giữa hai góc nhìn: giải tích (đạo hàm riêng cực tiểu hóa tổng bình phương sai số) và đại số tuyến tính (phép chiếu trực giao lên không gian cột C(A)).
>
> **🟡 Minor issues**
>
> **1.** *"mean square error nhỏ nhất"*
>
> Về mặt thuật ngữ chính xác ở bài giảng này, hàm mục tiêu đang xét là tổng bình phương sai số (sum of squared errors: ||Ax - b||^2 = ||e||^2) chứ chưa chia cho số mẫu N để thành sai số toàn phương trung bình (MSE). Dù nghiệm tối ưu (C, D) không đổi giữa hai trường hợp, việc phân biệt rõ hai khái niệm này sẽ chặt chẽ hơn.
>
>
> **✓ Strengths**
> - Hiểu chính xác bản chất: nghiệm giải từ hệ phương trình đạo hàm riêng triệt tiêu trùng khớp hoàn toàn với nghiệm của hệ phương trình pháp tuyến (normal equations A^T A x̂ = A^T b).
> - Kết nối trực giác hình học rất tốt: vector p = Ax̂ chính là hình chiếu trực giao của b lên không gian cột C(A), biến bài toán không có nghiệm thành bài toán tìm nghiệm xấp xỉ tốt nhất.
>
> **💡 Deeper notes**
> - Hệ phương trình Ax̂ = p luôn có nghiệm duy nhất khi và chỉ khi các cột của ma trận A độc lập tuyến tính (tức A^T A khả nghịch). Khi đó nghiệm giải ra x̂ = (A^T A)^(-1) A^T b là nghiệm duy nhất.

<br>

<a id="node-078cpvr"></a>

###### Normal equations — example: solving the 2x2 system for coefficients C and D
<sub>Hệ phương trình chuẩn — ví dụ: giải hệ 2x2 tìm hệ số C và D</sub>

<p align="center"><kbd><img src="assets/7uvp6it8v2b.png" width="80%"></kbd></p>

> [!NOTE]
> Xong, gs giải ra C, D

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **70/100** · ✓ Move on
>
> Ghi chú đúng về mặt diễn biến bài giảng nhưng quá ngắn gọn, chưa ghi lại kết quả số cụ thể và hệ phương trình chuẩn mà giáo sư đã giải.
>
> **🟡 Minor issues**
>
> **1.** *"Xong, gs giải ra C, D"*
>
> Ghi chú lược bỏ các giá trị nghiệm cụ thể ($D = 1/2, C = 2/3$) và hệ phương trình chuẩn ($3C + 6D = 5$ và $6C + 14D = 11$) từ bài toán bình phương tối thiểu $A^T A \hat{x} = A^T b$.
>
>
> **✓ Strengths**
> - Theo dõi đúng tiến trình giải bài toán tìm hệ số đường thẳng tối ưu của bài giảng.
>
> **💡 Deeper notes**
> - Hệ phương trình này xuất phát từ phương trình chuẩn (normal equations) $A^T A \hat{x} = A^T b$, dùng để tìm nghiệm bình phương tối thiểu (least squares solution) tối thiểu hóa tổng bình phương phần dư $\|Ax - b\|^2$.

<br>

<a id="node-81mcedt"></a>

###### Normal equations — example: resulting best-fit line equation
<sub>Hệ phương trình chuẩn — ví dụ: phương trình đường thẳng khớp nhất thu được</sub>

<p align="center"><kbd><img src="assets/97t41kvqej.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có hai **coefficient** cho **best line**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **75/100** · ✓ Move on
>
> Ghi chú nhận định chính xác rằng đường thẳng tối ưu có hai hệ số cần tìm, tuy nhiên bạn nên bổ sung giá trị cụ thể của hai hệ số này để ghi chép đầy đủ hơn.
>
> **🟡 Minor issues**
>
> **1.** *"Và ta có hai **coefficient** cho **best line**"*
>
> Ghi chú chưa nêu rõ giá trị cụ thể của 2 hệ số (hệ số chặn C = 2/3 và hệ số góc D = 1/2) cũng như phương trình đường thẳng tìm được là 2/3 + 1/2t như trên bảng.
>
>
> **✓ Strengths**
> - Xác định đúng mô hình đường thẳng tối ưu (best line) quy về việc tìm 2 hệ số tham số (C và D).
>
> **💡 Deeper notes**
> - Hai hệ số C và D được tìm ra bằng cách giải hệ phương trình chuẩn tắc (normal equations) A^T * A * x_hat = A^T * b thu được từ phương pháp bình phương tối thiểu (least squares).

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

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, kiểm tra chính xác các phép tính số học về tính trực giao của p và e cũng như e với không gian cột C(A). Cần lưu ý làm rõ hơn chiều suy luận nhân quả về mặt hình học ở câu kết luận.
>
> **🟡 Minor issues**
>
> **1.** *"và điều này là đương nhiên vì p nằm trong C(A) nên như đã thấy e cũng perpendicular với p"*
>
> Cách diễn đạt dễ gây hiểu nhầm về chiều nhân quả: Trong phép chiếu trực giao, tính chất nền tảng là sai số e vuông góc với toàn bộ không gian cột C(A) (e thuộc N(Aᵀ)); từ đó, do p là hình chiếu nằm trong C(A), việc e vuông góc với p mới là hệ quả tất yếu (chứ không phải việc trực giao với p kéo theo trực giao với cả C(A)).
>
>
> **✓ Strengths**
> - Thực hiện chính xác phép kiểm tra tính trực giao giữa p và e thông qua tích vô hướng.
> - Chủ động kiểm tra trực giao giữa e và từng cột cơ sở của ma trận A để xác nhận e vuông góc với C(A).
> - Ghi nhận đúng mối liên hệ cơ bản b = p + e từ bài giảng.
>
> **💡 Deeper notes**
> - Về mặt bản chất đại số tuyến tính, e nằm trong không gian hạch trái N(Aᵀ) - phần bù trực giao của C(A). Vì p = A x_hat là một tổ hợp tuyến tính của các cột của A (thuộc C(A)), pᵀe = (x_hat)ᵀ(Aᵀe) = (x_hat)ᵀ(0) = 0.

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm bắt rất chính xác và sâu sắc sự khác biệt cốt lõi giữa hai góc nhìn (bức tranh vector trong không gian R^m và bức tranh đường hồi quy trong R^2) mà Giáo sư Gilbert Strang giảng dạy.
>
> **✓ Strengths**
> - Phân biệt chính xác giữa bức tranh dữ liệu (best line) và bức tranh không gian vector (projection).
> - Hiểu đúng bản chất của các hệ số C và D là trọng số tổ hợp tuyến tính các cột của ma trận A để tạo ra vector hình chiếu p (p = C*col1 + D*col2).
>
> **💡 Deeper notes**
> - Trong bức tranh vector thuộc R^m (ở đây là R^3), vector quan sát b được chiếu vuông góc lên không gian cột Col(A) để thu được p, còn vector sai số e = b - p nằm trong không gian hạch trái (left nullspace) N(A^T).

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm bắt chính xác mạch bài giảng và định hướng tiếp theo của giáo sư về các tính chất quan trọng của ma trận AᵀA (khả nghịch và xác định dương).
>
> **✓ Strengths**
> - Xác định đúng trọng tâm chuyển tiếp của bài học hướng về tính chất khả nghịch và xác định dương của AᵀA.
>
> **💡 Deeper notes**
> - Ma trận AᵀA luôn luôn đối xứng và nửa xác định dương (positive semi-definite); điều kiện cần và đủ để AᵀA khả nghịch và trở thành xác định dương (positive definite) là ma trận A phải có các cột độc lập tuyến tính (full column rank).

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác định lý cốt lõi trên bảng và liên hệ đúng khái niệm cột độc lập với việc không có cột tự do.
>
> **✓ Strengths**
> - Nắm bắt chính xác phát biểu của định lý: nếu ma trận A có các cột độc lập tuyến tính thì AᵀA khả nghịch.
> - Liên hệ chính xác giữa các cột độc lập tuyến tính với việc không có cột tự do (no free columns/full column rank).
>
> **💡 Deeper notes**
> - Về mặt bản chất, đây là mệnh đề hai chiều: AᵀA khả nghịch khi và chỉ khi các cột của A độc lập tuyến tính (vì N(AᵀA) = N(A)).
> - Điều kiện A có các cột độc lập tuyến tính ngầm định rằng số hàng phải lớn hơn hoặc bằng số cột (m ≥ n).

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

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú giải thích rất tốt tư duy logic đằng sau việc tại sao chỉ cần chứng minh x = 0 là đủ để kết luận AᵀA khả nghịch. Chỉ có một điểm nhỏ về mặt lập luận là tính chất 'vuông' (square) mới là điều kiện then chốt kết hợp với full rank để suy ra khả nghịch, chứ không nhất thiết là đối xứng.
>
> **🟡 Minor issues**
>
> **1.** *"Và vì AᵀA là symmetric, mà lại có mọi cols đều là pivot nữa tức là nó full rank → invertible"*
>
> Để một ma trận có mọi cột là pivot (full column rank) trở thành khả nghịch (invertible), điều kiện cốt lõi là ma trận đó phải là ma trận vuông (n × n). Dù AᵀA luôn đối xứng (và ma trận đối xứng thì vuông), nhưng nguyên nhân trực tiếp dẫn tới tính khả nghịch ở đây là do AᵀA vuông và có n pivot.
>
>
> **✓ Strengths**
> - Hiểu rất rõ mối liên hệ giữa phương trình thuần nhất có nghiệm duy nhất x = 0, nullspace chỉ chứa zero vector, và các cột độc lập tuyến tính.
> - Lập luận chuẩn xác về việc không có vector tự do / mọi cột đều là cột pivot thì các cột độc lập tuyến tính.
>
> **💡 Deeper notes**
> - Nếu A có kích thước m × n thì AᵀA luôn là ma trận vuông n × n; do đó khi rank(AᵀA) = n (full column rank) thì nó tự động đạt full rank và khả nghịch.
> - Bước tiếp theo của bài toán (chưa đề cập trong hình) sẽ là nhân xᵀ vào bên trái: xᵀAᵀAx = 0 ⇔ (Ax)ᵀ(Ax) = 0 ⇔ ‖Ax‖² = 0 ⇔ Ax = 0, rồi dùng tính độc lập tuyến tính của các cột của A để suy ra x = 0.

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú giải thích rất chính xác bản chất hình học và đại số của biểu thức (Ax)ᵀ(Ax) = ||Ax||² = 0 dẫn đến Ax = 0.
>
> **✓ Strengths**
> - Hiểu đúng bản chất uᵀu là bình phương chuẩn L2 (tổng bình phương các phần tử) và luôn không âm.
> - Rút ra kết luận chính xác rằng (Ax)ᵀ(Ax) = 0 tương đương với vector Ax = 0.
>
> **💡 Deeper notes**
> - Để hoàn thành trọn vẹn chứng minh trên bảng (AᵀA khả nghịch khi A có các cột độc lập tuyến tính), bước tiếp theo từ Ax = 0 suy ra x = 0 dựa vào giả thiết A có các cột độc lập tuyến tính (tức không gian hạt nhân nullspace N(A) = {0}).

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

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm bắt trọn vẹn và giải thích logic chặt chẽ chứng minh của Thầy Strang từ việc $||Ax||^2 = 0 \Rightarrow Ax = 0$ đến kết luận về không gian hạt nhân và tính khả nghịch của $A^TA$.
>
> **✓ Strengths**
> - Hiểu rất rõ và diễn giải rành mạch chuỗi suy luận: nhân vô hướng $x^T$ để đưa về độ dài bình phương của $Ax$, từ đó suy ra $Ax = 0$.
> - Kết nối chính xác tính độc lập tuyến tính của các cột của $A$ với $N(A) = \{0\}$, từ đó suy ra $N(A^TA) = \{0\}$.
> - Nhận diện đúng điều kiện $A^TA$ là ma trận vuông nên có nullspace chỉ chứa vector 0 tương đương với khả nghịch (full rank).
>
> **💡 Deeper notes**
> - Về mặt trình bày logic: câu 'AᵀAx = 0 tương đương xᵀAᵀAx = 0' thực chất chiều thuận có được ngay do nhân $x^T$ vào bên trái, còn chiều ngược lại được bảo đảm nhờ chuỗi $x^T A^T A x = ||Ax||^2 = 0 \Rightarrow Ax = 0 \Rightarrow A^TAx = 0$.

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


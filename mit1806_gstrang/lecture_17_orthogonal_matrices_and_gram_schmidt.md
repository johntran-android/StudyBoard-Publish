# Lecture 17: Orthogonal Matrices And Gram-schmidt

📊 **Progress:** `38` Notes | `39` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Projection Matrix with Orthonormal Columns](#node-5qlg0pc) |
| 2 | [Projection Matrix with Orthonormal Columns](#node-iuyrs14) |
| 3 | [Least Squares with Orthonormal Columns](#node-kdggv4x) |
| 4 | [Least Squares with Orthonormal Columns](#node-5z6qpxb) |

---

<a id="node-s1s4vin"></a>

<br>

<a id="node-42iukw3"></a>

<p align="center"><kbd><img src="assets/kjvn6ir8t5l.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này sẽ là bài cuối về **orthogonal**. Trong đó ta thảo
> luận về **orthogonal basis**: các basis vector **vuông góc
> nhau**.
>
>
>
> Và **orthogonal matrix**: là matrix có các columns là
> ortho-normal

<br>

<a id="node-a5hw9n3"></a>

<p align="center"><kbd><img src="assets/2rn3ezoqnch.png" width="80%"></kbd></p>

> [!NOTE]
> Như đã nói ở cuối bài trước, **orthonormal** vector sẽ
> **vuông góc nhau** và có **norm (length) = 1**

<br>

<a id="node-61l6ush"></a>

<p align="center"><kbd><img src="assets/we7uq6dqy38.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho biết **orthonormal basis** sẽ khiến **mọi thứ dễ
> dàng** hơn rất nhiều. Do đó ta sẽ tìm hiểu xem giả sử ta
> có **matrix A các các basis vector chưa ortho-normal**, làm
> sao để **chuyển nó thành orthogonal matrix Q**

<br>

<a id="node-mydda54"></a>

<p align="center"><kbd><img src="assets/bybdxu21ce.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên gs cho ta **Q**, là matrix mà **các cols là các
> orthonormal vector q_i**, gs hỏi **QᵀQ sẽ là gì?**
>
>
>
> Thử trả lời: vì như đã nói, các cols của Q orthonormal,
> nên dễ thấy **QᵀQ CHÍNH LÀ IDENTITY MATRIX**

<br>

<a id="node-6ny63i9"></a>

<p align="center"><kbd><img src="assets/hlq5gsgeo39.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct, và **Q cũng ko cần phải square**, **QᵀQ luôn
> là Identity matrix** 
>
>
>
> Điều này l**iên hệ với AᵀA** bữa trước. Ta đã cùng nhau
> chứng minh rằng **nếu A full column rank**, thì AᵀA sẽ
> fullrank / invertible. 
>
>
>
> Thì với Q, **QᵀQ** đặc biệt hơn là nó **chính là I**

<br>

<a id="node-7wr80wv"></a>

<p align="center"><kbd><img src="assets/e7g242frnqu.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho rằng từ đầu đến giờ ta đã gặp **nhiều loại matrix**, 
> và trong chương này ta biết thêm **Projection matrix**, Thì 
> nay ta có **Orthogonal matrix.**
>
>
>
> Tuy nhiên, gs nhấn mạnh, TA **CHỈ CÓ THỂ GỌI NÓ
> LÀ ORTHOGONAL MATRIX NẾU NÓ SQUARE** (đương
> nhiên có các cols là orthonormal vector.
>
>
>
> Hay như ở đây, **dù q1, ..qn là bộ vector orthonormal,**
> nhưng Q chỉ được gọi là orthogonal matrix **nếu nó square**

<br>

<a id="node-9bg3l8w"></a>

<p align="center"><kbd><img src="assets/zwre6qhw1m.png" width="80%"></kbd></p>

> [!NOTE]
> Và tính chất quan trọng của nó đó là, **nếu Q square**, thì **Q**
> **invertible** (vì đã nói các cols orthonormal - tức dependent
> rồi, mà còn square nữa thì nó full rank → invertible)
>
>
>
> Thế thì **QᵀQ = I**, và **Q invertible** sẽ cho ta kết luận: **Qᵀ
> chính là Q⁻¹: Qᵀ = Q⁻¹**
>
>
>
> Cái này không cần chứng minh gì cả vì nếu Q vuông mà
> QᵀQ = I thì ngay lập tức có thể kết luận Qᵀ = Q⁻¹

**🔗 See also:** [linked note](./lecture_33_left_and_right_inverse_pseudoinverse.md#node-1e8cob4)

<br>

<a id="node-otgfo5x"></a>

<p align="center"><kbd><img src="assets/67xqaq4a0is.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy một **ví dụ** về một **orthogonal** matrix, đó là **permutation**
> matrix **3x3**. Nhớ lại những bài trước ta đã biết, matrix này sẽ giúp
> **hoán đổi các row** với các hàng của nó chỉ có dạng như đổi chỗ các
> hàng của Identity matrix.
>
>
>
> Ví dụ matrix [0 1; 1 0] sẽ đổi chỗ hai hàng của matrix A 2x2; matrix P =
> [1 0 0; 0 0 1; 0 1 0] sẽ **giữ nguyên hàng 1**, **thay hàng 2 bằng hàng 3**, và
> **thay hàng 3 bằng hàng 2,** tức là đổi chỗ hàng 2 và 3 của matrix A (khi
> nhân PA). Ta cần nhớ khi **nhân P cho A** thì matrix PA sẽ có: **row_i
> của PA** chính là l**inear combination các row** **của A** với
> **coefficients là row_i của P** (rows viewpoint)
>
>
>
> Ôn lại tí, gỉa sử nhân permQ này với A, thì sẽ hoán đổi các hàng của A
> như thế nào, đương nhiên vì Q có 3 cột nên A cũng phải có 3 hàng.
>
>
>
> Và góc nhìn row sẽ cho ta thấy permQ.A sẽ là mỗi row của permQ sẽ là
> coeff của một linear combination giữa các row của A. Nên với row1 của
> permQ = [0 0 1], nó sẽ tạo kết quả  là 0 × row A_1 + 0 × row A_2 + 1 × row
> A_3 = row A_3 và đây chính là hàng 1 của kết quả. Vậy nó đã chuyển
> row 3 của A lên đầu tiên. Hay dễ hiểu hơn khi nói "hàng 1 của QA chính
> là hàng 3 của A"
>
>
>
> Tương tự, row 2 của permQ khi nhân với A sẽ "lấy" hàng 1 của A, đưa
> xuống hàng 2 trong matrix kết quả. Hay "hàng 2 của QA chính là hàng 1
> của A"
>
>
>
> Và row 3 của permQ sẽ chuyển row 2 của A xuống row 3 của matrix kết
> qủa. Hay "hàng 3 của QA là hàng 2 của A"
>
>
>
> ====
>
>
>
> Đó là ôn lại tí về permutation matrix. Còn gs cho thấy nhân permQ với
> permQᵀ cho ra I

<br>

<a id="node-3y8eqqt"></a>

<p align="center"><kbd><img src="assets/e8ll8corrp.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho một số **ví dụ khác**
> về **orthogonal matrix**

<br>

<a id="node-8e10cfj"></a>

<p align="center"><kbd><img src="assets/qursr5nzfqs.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, gs cho một matrix thế này, có **2 cols perpendicular**.
> Và bằng việc **chia cho 3 ta có unit norm**.
>
>
>
> Thế thì gs đại khái nói là ta **có 2 cols**, independent (dĩ
> nhiên, vì orthonormal), nó sẽ **span một 2D subspace
> trong R³.**

<br>

<a id="node-87qoii9"></a>

<p align="center"><kbd><img src="assets/sepbflvh79.png" width="80%"></kbd></p>

> [!NOTE]
> Xong đại khái là gs **tạo thêm một cột nữa cũng othorgonal
> với hai cols kia**. Rồi ông nói tí nữa ta sẽ thấy **Gram Smith
> giúp ta tìm ra orthonormal basis**

<br>

<a id="node-5qlg0pc"></a>

###### Projection Matrix with Orthonormal Columns

<p align="center"><kbd><img src="assets/7wj6jz1th7c.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs sẽ nói về **tại sao Q lại tốt**. Đầu tiên, câu hỏi là
> nếu ta **muốn project một vector xuống cols space của Q**
> thì **projection matrix P là gì.**
>
>
>
> Thử trả lời: Trước khi thầy ghi ra lại công thức, thử lẩm nhẩm lại
> cách làm, với matrix A
>
>
>
> i) Vì vector p, là **projection của b lên C(A)**, nên **p thuộc
> C(A)**: gọi x̂ là coeff giúp linear combination các A's cols
> cho ra p: **Ax̂ = p**. Và **e = b - p sẽ vuông góc với C(A)** nên
> nó **nằm trong C(A)** perp (tức subspace orthogonal
> complement với C(A)) và đó **chính là nullspace of Aᵀ**
> (N(Aᵀ))
>
>
>
> vậy **Aᵀe = 0** ⇔ **Aᵀ(b-p)** = **Aᵀ(b - Ax̂) = 0**
>
>
>
> ⇔ **Aᵀb - AᵀAx̂ = 0**
>
>
>
> ⇔ Aᵀb = AᵀAx̂ (tới đây ta có cái gọi là **Normal equation**)
>
>
>
> ⇔ x̂ = (AᵀA)⁻¹Aᵀb
>
>
>
> Từ đó **p = Ax̂ = A × (AᵀA)⁻¹.Aᵀb**
>
>
>
> Và từ đó P (projection matrix) là **A × (AᵀA)⁻¹.Aᵀ**

<br>

<a id="node-monzuxw"></a>

<p align="center"><kbd><img src="assets/6u55uu03xir.png" width="80%"></kbd></p>

> [!NOTE]
> Nên O giúp project  lên C(Q)
> sẽ là: Q(QᵀQ)⁻¹Qᵀ

<br>

<a id="node-9gx932h"></a>

<p align="center"><kbd><img src="assets/delvy8esb76.png" width="80%"></kbd></p>

> [!NOTE]
> Và vì **QᵀQ = I** nên **P chỉ còn là QQᵀ**
>
>
>
> Tại đây ta nhận thấy, như bữa trước thầy có nói về cái vụ ta
> sẽ mắc sai lầm nếu thay (AᵀA)⁻¹ = A⁻¹.Aᵀ⁻¹ vào P =
> A(AᵀA)⁻¹Aᵀ để có P = I.
>
>
>
> Bởi vì điều này **CHỈ ĐÚNG NẾU A INVERTIBLE**. Và khi
> đó, **A invertible (A⁻¹ tồn tại) / full-rank**, tức là **cols của nó
> sẽ span toàn bộ Rn**, dẫn tới **b nằm ở đâu trong Rn thì việc
> project b lên C(A) cũng chỉ là chính nó**. Nên **P = I.**
>
>
>
> Thì ở đây, Q, vì tính chất có **orthonormal columns** (Q chưa
> square nhá, nên không thể gọi là orthogonal matrix), dẫn tới
> (QᵀQ)⁻¹ đã bị hủy (thành I). **Chỉ còn QQᵀ**.
>
>
>
> Thì **điều tương tự cũng xẩy ra**, đó là **nếu Q square**, thì
> nó **invertible** và khi đó **Qᵀ=Q⁻¹** nên **QQᵀ ngay lập
> tức trở thành QQ⁻¹** và **trở thành I**.
>
>
>
> Để rồi cùng ý nghĩa là Q full-rank nên cols của nó đã là toàn
> bộ Rn rồi, nên projection lên C(Q) cũng chỉ là đứng yên một
> chỗ.

<br>

<a id="node-87ga99h"></a>

<p align="center"><kbd><img src="assets/rso8bgrogx.png" width="80%"></kbd></p>

> [!NOTE]
> gs: đúng vậy, **nếu Q square**, **cols của nó sẽ span
> toàn bộ Rn**, khi đó **P chính là I**

<br>

<a id="node-iuyrs14"></a>

###### Projection Matrix with Orthonormal Columns

<p align="center"><kbd><img src="assets/uwhujoj669d.png" width="80%"></kbd></p>

> [!NOTE]
> đương nhiên **nếu Q không square** thì **P vẫn là QQᵀ**.
> Nhưng gs đề nghị ta **check lại hai tính chất của
> Projection matrix**:
>
>
>
> i) **Symmetric**: Cái này dễ thấy **(QQᵀ)ᵀ** = QᵀᵀQᵀ = **QQᵀ**
> → **symmetric**.
>
>
>
> ii) P × P = P: **(QQᵀ)(QQᵀ)** = Q(QᵀQ)Qᵀ = QIQᵀ = **QQᵀ** →
> đúng là như vậy

<br>

<a id="node-kdggv4x"></a>

###### Least Squares with Orthonormal Columns

<p align="center"><kbd><img src="assets/r4c6mvriaep.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs nói các **equation mà ta biết sẽ đều trở nên đơn giản với Q**. Ví dụ như **normal equation** (Hồi nãy ta đã ôn lại cái này) Aᵀb = AᵀAx̂
>
>
>
> Thì ý chính là nếu muốn tìm x̂ ta phải tìm và nhân hai vế cho (AᵀA)⁻¹ để có **x̂ = (AᵀA)⁻¹ Aᵀb**

<br>

<a id="node-5z6qpxb"></a>

###### Least Squares with Orthonormal Columns

<p align="center"><kbd><img src="assets/wturhxqhoi.png" width="80%"></kbd></p>

> [!NOTE]
> Còn với Q thì QᵀQ = I bên phải tự huỷ nên ta k**hông cần
> thực hiện bước tính AᵀA inverse** (để nhân hai vế, cho ra
> x̂) nào mà có ngay luôn x̂ = Qᵀb
>
>
>
> Và việc **x̂ = Qᵀb** **CÓ NGHĨA** LÀ **PHẨN TỬ THỨ i
> CỦA x̂** CHỈ LÀ **BASIS VECTOR THỨ i DOT PRODUCT
> VỚI b**
>
>
>
> (Ta đừng nhìn theo Qᵀb theo linear combination các
> columns của Qᵀ, mà hãy nhìn Qᵀb theo góc nhìn là row của
> Q dot product với b)

<br>

<a id="node-9ex957h"></a>

<p align="center"><kbd><img src="assets/iarb8ope4dj.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs sẽ nói về **Gram-Schmidt** giúp **biến đổi một
> bộ independent vector** về **một bộ orthonormal vectors**

<br>

<a id="node-monpmju"></a>

<p align="center"><kbd><img src="assets/vxucu661gu.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại ý là giả sử ta có **hai vector a, b independent**
> Thì ta **muốn tìm / tạo ra hai orthogonal vector từ a, b**
>
>
>
> Ta gọi A, B là hai **orthogonal** vector, thì gs đùa rằng
> mr **Gram sẽ giúp ta tìm A, B** khi đó **chỉ việc chia cho
> norm** thì ta sẽ có **unit vector** để có set hai vector
> **orthonormal** (Có lẽ đây là đóng góp của Schmidt, Brilliant
> Schmidt! :D)

<br>

<a id="node-lr2d6jv"></a>

<p align="center"><kbd><img src="assets/p575z8umltn.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng **vector a cứ giữ nguyên**, tức **A = a**.
>
>
>
> Ta chỉ cần **bắt đầu với vector b** để làm sao đó **tìm ra
> vector B vuông góc với a** là được.
>
>
>
> Thì bài trước ta đã biết, **nếu project b lên a** (để được p,
> nằm trên line của a), thì **phần dư của nó tức e = b - p sẽ
> vuông góc vói a**

<br>

<a id="node-uipwaxi"></a>

<p align="center"><kbd><img src="assets/wmzb908248d.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho biết **nhất định e sẽ không bằng 0**, vì **b, a độc
> lập**, tức chúng không trùng phương nhau, dẫn đến **e sẽ
> luôn khác 0**, tức luôn còn phần dư. Ngược lại **nếu a, b
> không độc lập** tức **b đã nằm trên line đi qua a** thì project
> b lên a chỉ vẫn giữ nguyên một chỗ, hay **p = b**, thì khi đó e
> = 0. 
>
>
>
> Vậy gs hỏi formula là gì?
>
>
>
> Thử trả lời: Ta dùng công thức đã biết bữa trước, triển khai lại cho
> nhớ:
>
>
>
> p = ax, e = b - p vuông góc với a ⇒ aᵀe = 0 ⇔ aᵀ(b-ax) = 0
> ⇔ aᵀb = aᵀax ⇔ x = aᵀb/aᵀa ⇒ p = aaᵀb/aᵀa
>
>
>
> Nhưng mà ta cần e chứ không phải p, nên e = b - aaᵀb/aᵀa
>
>
>
> Với A = a, ta có **e = b - (Aᵀb/AᵀA)A**

<br>

<a id="node-22sogwm"></a>

<p align="center"><kbd><img src="assets/qy1tcr5p4t.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct. Đây c**hính là công thức Gram-Schmidt**. Đúng
> hơn là c**òn bước chia cho norm nữa**

<br>

<a id="node-ahz9gkc"></a>

<p align="center"><kbd><img src="assets/j0h4vt0215c.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể **kiểm tra lạ**i xem **có đúng là A, B
> orthogonal** không bằng cách  **xem dot product của
> chúng có = 0 ko**.
>
>
>
> Quả thật là bằng 0 khi nhân vào ta có:
>
>
>
> = Aᵀb  - Aᵀ.Aᵀb × A / AᵀA 
>
>
>
> Vậy vì sao cái này = 0. Chú ý là Aᵀb là scalar, do A,b
> đều là vector. 
>
>
>
> Nên Aᵀ.scalar × A có thể  trở thành scalar. Aᵀ.A để từ đó 
> vế [b - (Aᵀb/AᵀA)A] trở thành Aᵀb × AᵀA/AᵀA = Aᵀb. 
>
>
>
> Dẫn tới AᵀB = Aᵀb - Aᵀb = 0

<br>

<a id="node-wkh5p8n"></a>

<p align="center"><kbd><img src="assets/fvtco784r1c.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs giả sử **ta có 3 vector a,b,c**. Tức thêm 1 vector
> nữa, và a,b,c independent.
>
>
>
> gs đề nghị ta hãy dùng cách tiếp cận này để tìm A,B,C
> orthonormal
>
>
>
> Thử trả lời: Thử lập luận:
>
>
>
> Thì ta **cũng cho A = a**. Tức giữ nguyên a. Rồi **tìm B bằng
> cách tìm phần dư sau khi project b lên a**.
>
>
>
> Thế thì tiếp theo ta sẽ **tìm C bằng cách tìm phần dư khi
> project c lên subspace span bởi a, b (**cũng là của A, B vì
> A=a, còn B=e=b-p=b-ax nên B hay e là linear combination
> của a,b nên nó cũng vẫn nằm trong subspace span bởi a,
> b**)**.
>
>
>
> Khi đó **phần dư đó sẽ vuông góc với subspace này**, dẫn
> đến  C sẽ vuông góc với cả A và B.

<br>

<a id="node-bwgwfa0"></a>

<p align="center"><kbd><img src="assets/0do871by49v.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể hiểu lập luận đó **cũng không sai**, nhưng với điều
> kiện ta phải **xây dựng matrix mà mỗi cols của nó  là A, B**
>
>
>
> Gs: Nếu tôi **trừ c cho AᵀcA/AᵀA thì tôi đã làm gì**:
>
>
>
> Thử trả lời: Ta đã có **phần dư của c** sau khi **trừ đi projection của
> nó lên a (cũng là A)**. Như vậy, **vector này ĐÃ VUÔNG
> GÓC VỚI A**

<br>

<a id="node-eg5hiq6"></a>

<p align="center"><kbd><img src="assets/34t1xec0djr.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Correct. Và **trừ tiếp cho Bᵀc × B/BᵀB** ta đã **bỏ đi
> projection của c nằm trên b**. Để phần dư còn lại chính là
> **vuông góc với b**, và tất nhiên đã vuông góc với cả a
>
>
>
> Vậy sau khi trừ cho AᵀcA/AᵀA và Bᵀc × B/BᵀB thì phần còn lại
> **đã vuông góc với cả A và B**.
>
>
>
> Và c**hia cho norm ta có C.**

<br>

<a id="node-0ysq4zb"></a>

<p align="center"><kbd><img src="assets/bdze13ip8zr.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs sẽ nói về việc **dùng Gram Schmidt để biến hai
> independent vector thành hai orthonormal basis** nhưng ta
> sẽ **thể hiện ở dạng matrix**

<br>

<a id="node-7sei60p"></a>

<p align="center"><kbd><img src="assets/qg8dzka094.png" width="80%"></kbd></p>

> [!NOTE]
> Cho hai vector **a, b trong R³**. Như thường lệ ta **chỉ giữ
> nguyên a (A=a)**. Câu hỏi: B là gì?
>
>
>
> Thử trả lời: ta sẽ **trừ b cho phần project của b lên a**:
>
>
>
> B = b - p = b - ax̂ = b - a (aᵀb)/aᵀa = [1 0 2] - 3/3* [1 1 1]
>
>
>
> Ôn lại: Bắt đầu từ aᵀe aᵀ(b-p) = 0 ⇔ aᵀ(b - ax̂) = 0 
>
>
>
> ⇔ aᵀb = aᵀax̂ ⇔ x̂ = aᵀb/aᵀa

<br>

<a id="node-ggv7ygf"></a>

<p align="center"><kbd><img src="assets/dmlaiof5u6n.png" width="80%"></kbd></p>

> [!NOTE]
> gs: làm sao tôi biết nó đúng?
>
>
>
> Thử trả lời: ta sẽ **xem AᵀB có bằng 0 không**

<br>

<a id="node-9rxi0qk"></a>

<p align="center"><kbd><img src="assets/q6x9ccjp71b.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng ta sẽ **chia cho vector length** ta có
> orthonormal vector q1, q2

<br>

<a id="node-h4hs0lh"></a>

<p align="center"><kbd><img src="assets/h8mdzcvxjcm.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy là **từ independent cols matrix A,** Gram
> Schmidt đã **giúp ta có matrix Q với các orthonormal
> columns (chú ý lần nữa là Q chưa phải orthogonal
> matrix vì nó không vuông)**

<br>

<a id="node-6ctua19"></a>

<p align="center"><kbd><img src="assets/5ie0dflavsa.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: **cols space của A** là gì? Và nó **liên quan gì đến cols
> của Q**
>
>
>
> Thử trả lời: Vì 2 cols của A **independent**, nên chúng **span một
> 2D plane trong R³**
>
>
>
> Thế thì vì B = b - (aᵀb/aᵀa) × a, tức là nó là linear combination
> của a,b. Thành ra B cũng nằm trong column space của A.
> Còn A thì là a rồi.
>
>
>
> Và q1, q2 là A, B sau khi scale để có unit norm.
>
>
>
> Thành ra **q1, q2 cũng nằm trong cols space của A**. Mà
> không chỉ nằm trong, chúng là 2 vector độc lập. Thì đương
> nhiên chúng **cũng là một basis của subspace** đó.
>
>
>
> Vậy c**olumns space của Q CHÍNH LÀ column space của A:
>
>
>
> C(Q) = C(A)**

<br>

<a id="node-igr2hzy"></a>

<p align="center"><kbd><img src="assets/plj8xzz866.png" width="80%"></kbd></p>

> [!NOTE]
> Đúng vậy, mọi chuyện nãy giờ ta **chỉ đang linear
> combination hai vector a, b**, tức là ta **vẫn chỉ đang ở
> trong cols space của A**

<br>

<a id="node-t28vmfw"></a>

<p align="center"><kbd><img src="assets/h07ljupzb54.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái gs nói rằng, ta **đã biết elimination**, giúp **đưa A về
> upper triangular matrix U**. Và ta đã biết cách làm
> elimination.
>
>
>
> Nhưng trong **NGÔN NGỮ MATRIX**, ta sẽ chỉ cần thể hiện
> là gọi là **A = LU**

<br>

<a id="node-3rhmt7i"></a>

<p align="center"><kbd><img src="assets/v3ssiuizs9.png" width="80%"></kbd></p>

> [!NOTE]
> và tương tự quá trình **Gram Schmidt** giúp **biến A
> thành Q** được thể hiện qua **A = QR**

**🔗 See also:** [linked note](./lecture_22_diagonalization_and_powers_of_a.md#node-tvotgic)

<br>

<a id="node-7fm1k4n"></a>

<p align="center"><kbd><img src="assets/xup1vpy4jo.png" width="80%"></kbd></p>

<br>

<a id="node-8v7pa78"></a>

<p align="center"><kbd><img src="assets/vlm1fhqkyhn.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs c**ho biết matrix R sẽ là như vầy**, và nó sẽ là
> một U matrix (upper triangular). Gs hỏi tại sao?
>
>
>
> a1Tq2 = 0 là vì q2 là phần dư của a2 sau khi project
> lên a1, và scale với norm

<br>

<a id="node-twmm3fp"></a>

<p align="center"><kbd><img src="assets/4ld0gw8p7ko.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct. Và tóm lại bắt đầu với matrix A với **independent**
> cols, Gram Smith sẽ chuyển nó thành **orthonormal cols**
> matrix Q và liên hệ giữa chúng thể hiện bởi matrix R: A = QR

<br>


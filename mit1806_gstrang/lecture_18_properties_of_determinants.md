# Lecture 18: Properties Of Determinants

📊 **Progress:** `34` Notes | `39` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**37 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 37 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction to determinants** · Mở đầu về định thức |
| 1 | [Introduction — determinants and square matrices](#node-1m88fve)<br><sub>Mở đầu — định thức và ma trận vuông</sub> |
| 2 | [Definition — determinant as a scalar for square matrices](#node-0nbqs0t)<br><sub>Định nghĩa — định thức là một số gán với ma trận vuông</sub> |
| 3 | [Meaning — testing invertibility via determinants](#node-lhpdmcp)<br><sub>Ý nghĩa — kiểm tra tính khả nghịch qua định thức</sub> |
| | **Properties 1 and 2 — identity and row exchange** · Tính chất 1 và 2 — ma trận đơn vị và đổi hàng |
| 4 | [Property 1 — statement: det I = 1](#node-d28ytzl)<br><sub>Tính chất 1 — phát biểu: det I = 1</sub> |
| 5 | [Property 2 — statement: row exchange reverses sign](#node-f0l6o93)<br><sub>Tính chất 2 — phát biểu: đổi hàng làm đổi dấu</sub> |
| 6 | [Permutation matrix — motivation for computing determinant](#node-cp4bufb)<br><sub>Ma trận hoán vị — động lực tính định thức</sub> |
| 7 | [Permutation matrix — determinant is ±1 by parity](#node-hbq3mk2)<br><sub>Ma trận hoán vị — định thức là ±1 theo tính chẵn lẻ</sub> |
| 8 | [Notation — examples and symbols det A and \|A\|](#node-rsth05w)<br><sub>Ký hiệu — ví dụ và ký hiệu det A cùng \|A\|</sub> |
| | **Property 3 — linearity in each row** · Tính chất 3 — tính tuyến tính theo từng hàng |
| 9 | [Motivation — from 2×2 formula to n×n determinants](#node-t0fnkp9)<br><sub>Động lực — từ công thức 2×2 đến định thức n×n</sub> |
| 10 | [Property 3a — statement: factoring out a scalar from one row](#node-0f0k4hm)<br><sub>Tính chất 3a — phát biểu: đưa thừa số vô hướng từ một hàng ra ngoài</sub> |
| 11 | [Property 3b — statement: additivity in one row](#node-4g1c87r)<br><sub>Tính chất 3b — phát biểu: tính cộng trên từng hàng riêng biệt</sub> |
| 12 | [Property 3 — illustration of linearity in one row](#node-cmh87r1)<br><sub>Tính chất 3 — minh họa tính tuyến tính trên một hàng</sub> |
| 13 | [Meaning — determinant is linear in each row separately](#node-w5lf0s8)<br><sub>Ý nghĩa — định thức tuyến tính với từng hàng riêng biệt</sub> |
| | **Property 4 — equal rows imply zero determinant** · Tính chất 4 — hai hàng bằng nhau thì định thức bằng 0 |
| 14 | [Property 4 — statement and proof via row exchange](#node-qxhx09n)<br><sub>Tính chất 4 — phát biểu và chứng minh bằng đổi hàng</sub> |
| 15 | [Meaning — linear dependence and lack of full rank](#node-irqatfp)<br><sub>Ý nghĩa — sự phụ thuộc tuyến tính và không đủ hạng</sub> |
| | **Property 5 — invariance under row elimination** · Tính chất 5 — tính bất biến khi khử hàng |
| 16 | [Property 5 — statement: elimination steps preserve determinant](#node-avyugai)<br><sub>Tính chất 5 — phát biểu: phép khử Gauss không đổi định thức</sub> |
| 17 | [Proof — using properties 3b and 4](#node-x997qnz)<br><sub>Chứng minh — sử dụng tính chất 3b và 4</sub> |
| 18 | [Example — elimination row step leaving det unchanged](#node-ys2645t)<br><sub>Ví dụ — bước khử hàng giữ nguyên định thức</sub> |
| | **Property 6 — zero row implies zero determinant** · Tính chất 6 — hàng bằng không thì định thức bằng 0 |
| 19 | [Property 6 — statement and proof via linearity](#node-enxuz0g)<br><sub>Tính chất 6 — phát biểu và chứng minh qua tính tuyến tính</sub> |
| | **Property 7 — triangular matrices and pivots** · Tính chất 7 — ma trận tam giác và các phần tử chốt |
| 20 | [Property 7 — determinant of triangular matrices](#node-31383cl)<br><sub>Tính chất 7 — định thức của ma trận tam giác</sub> |
| 21 | [Proof — reducing triangular matrix to identity](#node-o9kzca1)<br><sub>Chứng minh — đưa ma trận tam giác về ma trận đơn vị</sub> |
| 22 | [Method — computing determinant via pivots in MATLAB](#node-7h9lkfh)<br><sub>Phương pháp — tính định thức qua các pivot trong MATLAB</sub> |
| 23 | [Conclusion — determinant as product of diagonal entries](#node-g23p8r7)<br><sub>Kết luận — định thức là tích các phần tử trên đường chéo</sub> |
| | **Property 8 — singular matrices and zero determinant** · Tính chất 8 — ma trận suy biến và định thức bằng 0 |
| 24 | [Property 8 — statement and proof: det A = 0 iff singular](#node-o0hhyd5)<br><sub>Tính chất 8 — phát biểu và chứng minh: det A = 0 khi và chỉ khi suy biến</sub> |
| 25 | [2×2 case — applying elimination to find formula](#node-xswhc48)<br><sub>Trường hợp 2×2 — dùng phép khử tìm công thức định thức</sub> |
| 26 | [2×2 case — elimination step reducing A to U](#node-d43yoe8)<br><sub>Trường hợp 2×2 — bước khử đưa A về ma trận tam giác trên U</sub> |
| 27 | [2×2 case — resulting formula ad - bc](#node-cgxp14x)<br><sub>Trường hợp 2×2 — công thức nhận được ad - bc</sub> |
| | **Property 9 — product rule and matrix inverses** · Tính chất 9 — quy tắc nhân và ma trận nghịch đảo |
| 28 | [Property 9 — statement: det(AB) = (det A)(det B)](#node-8psz5et)<br><sub>Tính chất 9 — phát biểu: det(AB) = (det A)(det B)</sub> |
| 29 | [Corollary — det(A⁻¹) = 1 / det A](#node-gea3in1)<br><sub>Hệ quả — det(A⁻¹) = 1 / det A</sub> |
| 30 | [Example — determinant of triangular matrix inverse](#node-t3q70fv)<br><sub>Ví dụ — định thức của nghịch đảo ma trận tam giác</sub> |
| 31 | [Corollary — det(A²) = (det A)²](#node-k45tta5)<br><sub>Hệ quả — det(A²) = (det A)²</sub> |
| 32 | [Corollary — det(2A) = 2ⁿ det A](#node-k4zmedt)<br><sub>Hệ quả — det(2A) = 2ⁿ det A</sub> |
| 33 | [Proof — scaling all n rows via property 3a](#node-7kwd37j)<br><sub>Chứng minh — nhân vô hướng trên cả n hàng theo tính chất 3a</sub> |
| 34 | [Meaning — det A⁻¹ is defined iff A is invertible](#node-w0i36yh)<br><sub>Ý nghĩa — det A⁻¹ xác định khi và chỉ khi A khả nghịch</sub> |
| | **Property 10 — transpose determinant and column properties** · Tính chất 10 — định thức của chuyển vị và tính chất cột |
| 35 | [Property 10 — statement: det(Aᵀ) = det A and column duality](#node-sgtr8vf)<br><sub>Tính chất 10 — phát biểu: det(Aᵀ) = det A và tính đối ngẫu hàng cột</sub> |
| 36 | [Proof — using LU factorization A = LU](#node-tvgpm3z)<br><sub>Chứng minh — sử dụng phép phân tích A = LU</sub> |
| 37 | [Conclusion — summary of det(Aᵀ) = det A](#node-9sqro3m)<br><sub>Kết luận — tóm tắt kết quả det(Aᵀ) = det A</sub> |

</details>

---

<a id="node-hqraa6p"></a>

<br>

<a id="node-1m88fve"></a>

## Introduction — determinants and square matrices
<sub>Mở đầu — định thức và ma trận vuông</sub>

<p align="center"><kbd><img src="assets/xj6mba4e0gi.png" width="80%"></kbd></p>

> [!NOTE]
> mở đầu gs nói rằng ta sẽ thảo luận một phần quan trọng
> tiếp theo, trong đó ta sẽ làm việc với **square** matrix, để bàn
> tới **determinant** và **eigenvalues.
>
>
>
> Có nghĩa là, determinant và eigenvectors và eigenvalues
> chỉ apply với square matrix**

<br>

<a id="node-0nbqs0t"></a>

### Definition — determinant as a scalar for square matrices
<sub>Định nghĩa — định thức là một số gán với ma trận vuông</sub>

<p align="center"><kbd><img src="assets/333cluvwiht.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì MỌI **SQUARE** MATRIX SẼ ĐỀU CÓ MỘT
> CON SỐ GẮN VỚI NÓ - **DETERMINANTS**

<br>

<a id="node-lhpdmcp"></a>

#### Meaning — testing invertibility via determinants
<sub>Ý nghĩa — kiểm tra tính khả nghịch qua định thức</sub>

<p align="center"><kbd><img src="assets/fwx3odf1u1d.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: con số này tuy **không thể chứa mọi thông tin** của matrix
> nhưng nó CÓ KHẢ NĂNG **CHO BIẾT TÍNH INVERTIBILITY**
> CỦA MATRIX
>
>
>
> **DETERMINANT KHÁC 0, MATRIX NONSINGULAR 
> / INVERTIBLE**
>
>
>
> **DETERMINANT BẰNG 0, MATRIX SINGULAR**
> (NON-INVERTIBLE)

<br>

<a id="node-d28ytzl"></a>

##### Property 1 — statement: det I = 1
<sub>Tính chất 1 — phát biểu: det I = 1</sub>

<p align="center"><kbd><img src="assets/zmoshkfy4go.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói rằng ta sẽ không học ngay công thức của
> determinant.
>
>
>
> Mà sẽ làm quen với nó qua **3 tính chất đầu tiên** của nó.
> Trong đó **det I = 1** là tính chất thứ nhất. Và qua tính chất
> thứ 2 và 3, ta sẽ biết về determinant
>
> Property #1: Det I = 1

<br>

<a id="node-f0l6o93"></a>

###### Property 2 — statement: row exchange reverses sign
<sub>Tính chất 2 — phát biểu: đổi hàng làm đổi dấu</sub>

<p align="center"><kbd><img src="assets/eqfgtno290v.png" width="80%"></kbd></p>

> [!NOTE]
> Và tính chất thứ 2 đó là, nếu ta **đổi chỗ hai row,
> determinant sẽ bị chuyển dấu**
>
> Property #2: đổi chỗ hai row,
> determinant sẽ bị chuyển dấu

<br>

<a id="node-cp4bufb"></a>

###### Permutation matrix — motivation for computing determinant
<sub>Ma trận hoán vị — động lực tính định thức</sub>

<p align="center"><kbd><img src="assets/y9spr2wl7pc.png" width="80%"></kbd></p>

> [!NOTE]
> Gs hỏi rằng, với hai tính chất này, thì ta có thể tính được
> determinant của matrix nào?
>
>
>
> Thử trả lời: Đó là **permutation** matrix, bởi nó chỉ là matrix có
> được khi ta **exchange row từ identity matrix**, và ta đã
> biết **det I = 1**

<br>

<a id="node-hbq3mk2"></a>

###### Permutation matrix — determinant is ±1 by parity
<sub>Ma trận hoán vị — định thức là ±1 theo tính chẵn lẻ</sub>

<p align="center"><kbd><img src="assets/k69szfpiw8.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct. Từ hai tính chất này ta biết được det của
> permutation matrix, **sẽ là 1 hoặc -1 tùy theo số lần
> exchange là chẵn hay lẻ.**
>
>
>
> Cái này cũng dễ hiểu thôi, **khi đổi chỗ một cặp row thì
> det sẽ đổi dấu**. Vậy nếu exchange 2 lần thì det sẽ về lại
> giá trị cũ
>
>
>
> Vậy nếu exchange số chẵn lần thì det bằng 1, còn số lẻ
> thì det = -1

<br>

<a id="node-rsth05w"></a>

###### Notation — examples and symbols det A and |A|
<sub>Ký hiệu — ví dụ và ký hiệu det A cùng |A|</sub>

<p align="center"><kbd><img src="assets/u8xmu0qpweo.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ như này, nhờ hai property ta biết det của
> chúng. Chú ý cách ghi det là **det A** hoặc **|A|**

<br>

<a id="node-t0fnkp9"></a>

###### Motivation — from 2×2 formula to n×n determinants
<sub>Động lực — từ công thức 2×2 đến định thức n×n</sub>

<p align="center"><kbd><img src="assets/9qt22w6ndhw.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói về công thức **tính det của matrix (2, 2)** và ông
> cho rằng ta sẽ dùng nó làm **cơ sở để tính det của
> matrix (n, n)**

<br>

<a id="node-0f0k4hm"></a>

###### Property 3a — statement: factoring out a scalar from one row
<sub>Tính chất 3a — phát biểu: đưa thừa số vô hướng từ một hàng ra ngoài</sub>

<p align="center"><kbd><img src="assets/1ptx27pv2te.png" width="80%"></kbd></p>

> [!NOTE]
> Và **property thứ #3** là property mấu chốt. Ta sẽ có hai phần.
>
>
>
> 3a: Khi **nhân một row** (row bất kì, nhưng ví dụ là row đầu)
> của A cho t, và **các row còn lại giữ nguyên** thì determinant
> sẽ là gì?
>
>
>
> Thì nó sẽ bằng **t * det(A)**
>
> Property #3a: Khi nhân một row (row bất kì, nhưng ví dụ là
> row đầu) của A cho t, và các row còn lại giữ nguyên thì
> determinant = t × det(A)

**🔗 See also:** [Model evidence — likelihood formulation and notation *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/441_model_comparison_and_bic.md#node-vwb8lk4)

<br>

<a id="node-4g1c87r"></a>

###### Property 3b — statement: additivity in one row
<sub>Tính chất 3b — phát biểu: tính cộng trên từng hàng riêng biệt</sub>

<p align="center"><kbd><img src="assets/i1gdwl308e.png" width="80%"></kbd></p>

> [!NOTE]
> Và 3b là khi ta **xét một row**, **các row còn lại giữ nguyên**
> thì det của matrix = **tổng det của hai matrix** trong đó
> với row 1 matrix A1 + row 1 của matrix A2 = row 1 của
> matrix A, các row khác giữ nguyên.

<br>

<a id="node-cmh87r1"></a>

###### Property 3 — illustration of linearity in one row
<sub>Tính chất 3 — minh họa tính tuyến tính trên một hàng</sub>

<p align="center"><kbd><img src="assets/vkruvqq6no.png" width="80%"></kbd></p>

<br>

<a id="node-w5lf0s8"></a>

###### Meaning — determinant is linear in each row separately
<sub>Ý nghĩa — định thức tuyến tính với từng hàng riêng biệt</sub>

<p align="center"><kbd><img src="assets/4ehxnnh1kgb.png" width="80%"></kbd></p>

> [!NOTE]
> Tức là, gs nhấn mạnh rằng determinant có tính chất
> **tuyến tính trong mỗi row**.
>
>
>
> Không phải là det(A+B) = det A + det B mà là det A + det
> B nhưng **chỉ cộng hai hàng nào đó thôi**, ví dụ hàng số 2
> đi, để có matrix C (hàng 2 của C = tổng hàng 2 của A, B)
> thì khi đó det A + det B = det C

<br>

<a id="node-qxhx09n"></a>

###### Property 4 — statement and proof via row exchange
<sub>Tính chất 4 — phát biểu và chứng minh bằng đổi hàng</sub>

<p align="center"><kbd><img src="assets/pobjcr1e0md.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi của thầy là, dựa vào properties 1,2,3 giải thích tại
> sao lại có tính chất 4: khi **hai hàng giống nhau thì det = 0**
>
>
>
> Thử trả lời: Từ property 2 ta biết khi **switch row thì det đổi dấu**.
> Thế thì nếu hai hàng giống nhau, đổi chỗ thì cơ bản là  ta
> theo đó ta có hai matrix có det khác dấu. det A = - det B
> Tuy nhiên vì hai hàng giống nhau nên B vẫn là A, ta có
> det A = - det A Và điều này cho ta **det A = 0.**

<br>

<a id="node-irqatfp"></a>

###### Meaning — linear dependence and lack of full rank
<sub>Ý nghĩa — sự phụ thuộc tuyến tính và không đủ hạng</sub>

<p align="center"><kbd><img src="assets/owcel1jenx.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Correct
>
>
>
> Và ta cũng có thể nghĩ theo cách nghĩ rằng, **matrix có hai
> row giống nhau thì đương nhiên sẽ sẽ có dependent row**,
> khiến nó **không thể full row rank** (và đang nói về square
> matrix nên nó **không thể full rank → không invertible**. Và
> như lúc nãy nói, **non-invertible matrix sẽ có det = 0**

<br>

<a id="node-avyugai"></a>

###### Property 5 — statement: elimination steps preserve determinant
<sub>Tính chất 5 — phát biểu: phép khử Gauss không đổi định thức</sub>

<p align="center"><kbd><img src="assets/prx2z8n35ba.png" width="80%"></kbd></p>

> [!NOTE]
> tính chất thứ 5 là khi ta **trừ một hàng cho [scalar * một
> hàng khác]** thì **det không đổi**
>
>
>
> Gs nhắc ta nhớ rằng đây là "hành động" quen thuộc ta hay
> làm khi thực hiện elimination đưa A về U.
>
>
>
> Chính vì vậy mà **det A = det U:** hay quá trình **elimination**
> **không làm thay đổi determinant**. Tuy nhiên trong quá trình
> có thể cần **dùng đến row exchange, thành ra det có thể
> đổi dấu.**

<br>

<a id="node-x997qnz"></a>

###### Proof — using properties 3b and 4
<sub>Chứng minh — sử dụng tính chất 3b và 4</sub>

<p align="center"><kbd><img src="assets/i1jytnloks.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/djoqjdztkp4.png" width="80%"></kbd></p>

> [!NOTE]
> gs lấy ví dụ, cho matrix A, và ta sẽ trừ row 2 cho 2 * row 1
> thì det vẫn bằng nhau
>
>
>
> Giải thích vì sao lại vậy:
>
>
>
> Dùng property 3b để có det của matrix này bằng tổng det của 
> A và det của matrix A2 (có hàng 2 là [-t × a -t × a])
>
>
>
> Tiếp dựa vào property 3b để tách t ra. Tức det A2 = -t × det B2
>
>
>
> Và B2 có hai hàng bằng nhau nên theo properties 4, det nó
> bằng 0.
>
>
>
> Vậy **det của matrix không đổi** khi **trừ một row cho t × row 
> khác**

<br>

<a id="node-ys2645t"></a>

###### Example — elimination row step leaving det unchanged
<sub>Ví dụ — bước khử hàng giữ nguyên định thức</sub>

<p align="center"><kbd><img src="assets/xmpfbrz8j4q.png" width="80%"></kbd></p>

<br>

<a id="node-enxuz0g"></a>

###### Property 6 — statement and proof via linearity
<sub>Tính chất 6 — phát biểu và chứng minh qua tính tuyến tính</sub>

<p align="center"><kbd><img src="assets/3y50vfwxhdj.png" width="80%"></kbd></p>

> [!NOTE]
> Property thứ 6 là **nếu matrix có row = 0 thì det = 0**.
>
>
>
> Thế thì gs cho rằng ta có thể dễ hiểu ngay properties này vì **row
> = 0 tức là nó chính là một row dependent** (vì nó = một row khác
> * 0). Thành ra matrix **không thể full rank**, do đó cũng non-invertible 
> → **det = 0**
>
>
>
> Thế nhưng để giải thích nó từ các properties trước đó ta sẽ giải
> thích thế nào?
>
>
>
> Thử trả lời: Ta có thể giải thích như sau:
>
>
>
> giả sử matrix 3x2 với row 3 = [0 0]. Thì ta có thể cho  row 3 =
> tổng của hai row vector nào đó. ví dụ [0 0 ] = [-1 -1] + [1 1]
>
>
>
> Khi đó dựa vào 3b ta sẽ có det A = det B + det C (với B là matrix
> A nhưng row 3 là [-1, -1], C là matrix A nhưng row 3 là [1 1]
>
>
>
> Thế thì dựa vào 3b, det C chính là det B * -1 (vì hàng 2 của B là
> bằng hàng 2 của C nhân -1)
>
>
>
> Vậy thì det A = det B - det B = 0

**🔗 See also:** [Row linearity — splitting 2×2 matrix into four simpler matrices](./lecture_19_determinant_formulas_and_cofactors.md#node-3i3pc9l)

<br>

<a id="node-31383cl"></a>

###### Property 7 — determinant of triangular matrices
<sub>Tính chất 7 — định thức của ma trận tam giác</sub>

<p align="center"><kbd><img src="assets/8mo58bx1xlp.png" width="80%"></kbd></p>

> [!NOTE]
> gs: property 7 cho là về det của một UPPER TRIANGULAR 
> matrix.
>
>
>
> VÀ LOWER **TRIANGULAR** CŨNG VẬY. 
>
>
>
> Nói chung là triangular matrix
>
>
>
> Dựa vào các properties trước hãy tính thử nó là gì

<br>

<a id="node-o9kzca1"></a>

###### Proof — reducing triangular matrix to identity
<sub>Chứng minh — đưa ma trận tam giác về ma trận đơn vị</sub>

<p align="center"><kbd><img src="assets/p4264dmpc3o.png" width="80%"></kbd></p>

> [!NOTE]
> Thử trả lời: lấy ví dụ matrix này, đầu tiên dễ thấy nó là d3 × det
> U1 (đây là tính chất 3a)
>
>
>
> Tiếp, từ U1, ta trừ hàng 2 cho hàng 3 nhân k ta có U2.
> Và theo property 5, det không đổi.
>
>
>
> Tương tự vậy, cuối cùng ta sẽ có det(U) = d1d2...dn × det(I)
>
>
>
> và det(I) = 1 
>
>
>
> Vậy det U = **d1d2.....dn
>
>
>
> (Và bài sau sẽ biết chúng (d1,d2...) cũng là eigenvalues)**

**🔗 See also:** [Gaussian elimination — property: pivots and determinant](./lecture_2_elimination_with_matrices.md#node-5jfuigm)

<br>

<a id="node-7h9lkfh"></a>

###### Method — computing determinant via pivots in MATLAB
<sub>Phương pháp — tính định thức qua các pivot trong MATLAB</sub>

<p align="center"><kbd><img src="assets/2g5l7m7zevz.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho biết trước khi chứng minh, đó là nó sẽ là **tích các
> d1...dn**. Và vì đây là U, nên đây **chính là các pivot**.
>
>
>
> Thế thì gs cho biết rằng trong **matlab để tính det của matrix**,
> nó sẽ:
>
>
>
> i) **đưa A về U** (Qúa trình này, theo tính chất 5 hồi nãy đã
> nói, sẽ không làm thay đổi det) nếu có row exchange, det
> sẽ cũng chỉ đổi dấu
>
>
>
> ii) **nhân các pivots**.
>
>
>
> Vậy cần lưu ý det U có thể bằng hoặc ngược dấu với det A
> bởi lẽ từ A đến U CÓ THỂ TA PHẢI ROW EXCHANGE

<br>

<a id="node-g23p8r7"></a>

###### Conclusion — determinant as product of diagonal entries
<sub>Kết luận — định thức là tích các phần tử trên đường chéo</sub>

<p align="center"><kbd><img src="assets/d8hlnbnsbj7.png" width="80%"></kbd></p>

> [!NOTE]
> và chứng minh nó thì
> đúng như mình nghĩ.

<br>

<a id="node-o0hhyd5"></a>

###### Property 8 — statement and proof: det A = 0 iff singular
<sub>Tính chất 8 — phát biểu và chứng minh: det A = 0 khi và chỉ khi suy biến</sub>

<p align="center"><kbd><img src="assets/1zha4400wd.png" width="80%"></kbd></p>

> [!NOTE]
> Và property 8 chính thức nói về nhận định hồi đầu lúc nãy
> thầy nói: matrix non-invertible, hay **singular thì det = 0**
>
>
>
> Thử trả lời: Thử xem tính chất thứ 8 này có thể chứng minh từ các
> properties khác: Đó là nếu A non-invertible thì nó sẽ không
> full-rank, đồng nghĩa **elimination sẽ cho U có ít nhất 1 row
> bằng 0**. Thì khi đó:
>
>
>
> det A = +- det U (do property 5)
>
>
>
> U có một row = 0 → det U = 0 (property 6)
>
>
>
> Do đó det A = 0
>
>
>
> Gs: Chính xác là như vậy. Nếu **A singular, elimination sẽ
> cho ra ít nhất một row = 0 → det = 0**
>
>
>
> Và nếu A **invertible**, ta biết nó full rank, tức mọi row đều là
> pivot, thì **elimination sẽ đưa nó thành U, và ta có det là
> d1 × d2....dn và do đó sẽ khác 0**

<br>

<a id="node-xswhc48"></a>

###### 2×2 case — applying elimination to find formula
<sub>Trường hợp 2×2 — dùng phép khử tìm công thức định thức</sub>

<p align="center"><kbd><img src="assets/g1w7vsxexwf.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Thế thì ta đã có một công thức, **quy trình để tìm
> det của matrix A (n,n)**
>
>
>
> Vậy thử xem tại sao với **2x2 matrix A** thì det A = **ad-bc**

<br>

<a id="node-d43yoe8"></a>

###### 2×2 case — elimination step reducing A to U
<sub>Trường hợp 2×2 — bước khử đưa A về ma trận tam giác trên U</sub>

<p align="center"><kbd><img src="assets/zy9bshtiisl.png" width="80%"></kbd></p>

> [!NOTE]
> chuyển A về U, bằng cách khử c, =
> trừ hàng 2 cho c/a * hàng 1.

**🔗 See also:** [Row linearity — evaluating surviving 2×2 matrices to obtain ad - bc](./lecture_19_determinant_formulas_and_cofactors.md#node-p3l7q8d)

<br>

<a id="node-cgxp14x"></a>

###### 2×2 case — resulting formula ad - bc
<sub>Trường hợp 2×2 — công thức nhận được ad - bc</sub>

<p align="center"><kbd><img src="assets/e6qp4jp5gv8.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Correct

<br>

<a id="node-8psz5et"></a>

###### Property 9 — statement: det(AB) = (det A)(det B)
<sub>Tính chất 9 — phát biểu: det(AB) = (det A)(det B)</sub>

<p align="center"><kbd><img src="assets/pxto9lyga6f.png" width="80%"></kbd></p>

> [!NOTE]
> Property 9: **det AB = (det A)*(det B)**. Gs cho biết đây là tính
> chất rất tiện lợi, ta không có tính linearity, như nãy đã nói
> **det A + B không bằng det A + det B**
>
>
>
> Nhưng **det AB thì bằng tích hai det.**
>
>
>
> Vậy gs hỏi từ 9, tính thử **det A⁻¹**
>
>
>
> Thử trả lời: A × A⁻¹ = I, nên det I = det A * det A⁻¹ 
>
>
>
> ⇒ det A⁻¹ = det I / det A = **1 / det A**

<br>

<a id="node-gea3in1"></a>

###### Corollary — det(A⁻¹) = 1 / det A
<sub>Hệ quả — det(A⁻¹) = 1 / det A</sub>

<p align="center"><kbd><img src="assets/xz6l3yhmazh.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Correct

<br>

<a id="node-t3q70fv"></a>

###### Example — determinant of triangular matrix inverse
<sub>Ví dụ — định thức của nghịch đảo ma trận tam giác</sub>

<p align="center"><kbd><img src="assets/owxru5bx5z.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5ddtk905s9f.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể thấy lấy ví dụ A là matrix **upper triangular** như
> vậy,  thì ta biết det A = 2 × 3 = 6
>
>
>
> Và A⁻¹A = I, nên ta cũng biết A⁻¹ sẽ có giá trị 1/2,1/3 trên
> đường chéo. (nhân A⁻¹A là nhìn vậy chứ không phải là
> element wise đâu, mà nhân matrix bình thường cả AA⁻¹ hay
> A⁻¹A đều cho ra I)

<br>

<a id="node-k45tta5"></a>

###### Corollary — det(A²) = (det A)²
<sub>Hệ quả — det(A²) = (det A)²</sub>

<p align="center"><kbd><img src="assets/hybamfzgq0f.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs: det (A²)?
>
>
>
> det A × A = detA detA = (detA)²

<br>

<a id="node-k4zmedt"></a>

###### Corollary — det(2A) = 2ⁿ det A
<sub>Hệ quả — det(2A) = 2ⁿ det A</sub>

<p align="center"><kbd><img src="assets/jknrx6erzio.png" width="80%"></kbd></p>

> [!NOTE]
> còn det (2 × A) = 2ⁿ det A

<br>

<a id="node-7kwd37j"></a>

###### Proof — scaling all n rows via property 3a
<sub>Chứng minh — nhân vô hướng trên cả n hàng theo tính chất 3a</sub>

<p align="center"><kbd><img src="assets/lkp4silcry8.png" width="80%"></kbd></p>

> [!NOTE]
> dễ thấy cái này là hệ
> quả của property 3a

<br>

<a id="node-w0i36yh"></a>

###### Meaning — det A⁻¹ is defined iff A is invertible
<sub>Ý nghĩa — det A⁻¹ xác định khi và chỉ khi A khả nghịch</sub>

<p align="center"><kbd><img src="assets/85rt0u1bbzn.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy property 9 giúp ta có **det A⁻¹ = 1/det A** hoàn toàn
> giúp ta liên hệ tới việc **nếu A invertible** (hay non singular)
> t**hì det A khác 0**, do đó **det A⁻¹ = 1/det A** là công thức 
> có hiệu lực. Ngược lại, **nếu A singular, thì A⁻¹ không
> tồn tại thì công thức det A⁻¹ cũng không hiệu lực** vì 
> lúc này det A = 0

<br>

<a id="node-sgtr8vf"></a>

###### Property 10 — statement: det(Aᵀ) = det A and column duality
<sub>Tính chất 10 — phát biểu: det(Aᵀ) = det A và tính đối ngẫu hàng cột</sub>

<p align="center"><kbd><img src="assets/x69ntey4dxg.png" width="80%"></kbd></p>

> [!NOTE]
> property 10 cho biết **det của Aᵀ = det A**. Kiểm tra bằng
> 2x2 matrix ta thấy đúng là đều bằng ad-bc
>
>
>
> Thế thì hệ quả quan trọng của 10 đó là, **mọi thứ liên quan
> đến row đều đúng với cols**.
>
>
>
> Ví dụ như **switch column sẽ đổi dấu det**, hay **matrix có
> cols = 0** **thì det = 0**

<br>

<a id="node-tvgpm3z"></a>

###### Proof — using LU factorization A = LU
<sub>Chứng minh — sử dụng phép phân tích A = LU</sub>

<p align="center"><kbd><img src="assets/8jk96e6unj.png" width="80%"></kbd></p>

> [!NOTE]
> Để chứng minh, ta có **elimination chuyển A → U**, và
> được thể hiện qua phương trình **A = LU** tương tự **Aᵀ
> = Uᵀ.Lᵀ**
>
>
>
> Gs: **det L là gì → 1**. Bởi gs nhắc ta nhớ **L là Lower
> Triangular matrix có diagonal là 1** nên theo property 7,
> det nó là **tích các  pivot trên đường chéo →  = 1**. Còn
> Lᵀ đương nhiên là Upper triangular nên det cũng = 1.
>
>
>
> Vậy vì A = LU ⇒ det A = det L * det U = det U vì det L = 1
> và từ A = LU ⇔ Aᵀ = (LU)ᵀ = UᵀLᵀ nên ta có:
>
>
>
> det (Aᵀ) = det Uᵀ * det Lᵀ = det Uᵀ (vì det Lᵀ cũng = 1)
>
>
>
> và cuối cùng matrix U là triangular matrix, det của nó bằng
> tích các giá trị trên đường chéo, mà khi Uᵀ cũng có cùng
> đường chéo  với U, thành ra det Uᵀ cũng bằng det U.
>
>
>
> Vậy từ đó đủ cơ sở để kết luận **det A = det Aᵀ**

<br>

<a id="node-9sqro3m"></a>

###### Conclusion — summary of det(Aᵀ) = det A
<sub>Kết luận — tóm tắt kết quả det(Aᵀ) = det A</sub>

<p align="center"><kbd><img src="assets/je2t4w2elao.png" width="80%"></kbd></p>

<br>


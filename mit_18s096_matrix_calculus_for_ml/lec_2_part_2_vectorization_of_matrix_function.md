# Lec 2 Part 2: Vectorization Of Matrix Function

📊 **Progress:** `3` Notes | `3` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Introduction to matrix functions and their derivatives** · Giới thiệu về hàm ma trận và đạo hàm của chúng |
| 1 | [Matrix functions — introduction and motivation](#node-7r0x4t1)<br><sub>Hàm ma trận — giới thiệu và động lực</sub> |
| | **Differential of matrix cube f(A) = A³** · Vi phân của lũy thừa ma trận f(A) = A³ |
| 2 | [Differential of A³ — derivation via first-order perturbation](#node-7wwf5cv)<br><sub>Vi phân của A³ — dẫn xuất qua nhiễu loạn bậc nhất</sub> |
| | **Differential of matrix inverse f(A) = A⁻¹** · Vi phân của ma trận nghịch đảo f(A) = A⁻¹ |
| 3 | [Differential of A⁻¹ — derivation via product rule on identity](#node-ms9bk9i)<br><sub>Vi phân của A⁻¹ — dẫn xuất dùng quy tắc nhân trên ma trận đơn vị</sub> |

---

<a id="node-ighv0k4"></a>

<br>

<a id="node-7r0x4t1"></a>

## Matrix functions — introduction and motivation
<sub>Hàm ma trận — giới thiệu và động lực</sub>

<p align="center"><kbd><img src="assets/p115vlyh7w.png" width="80%"></kbd></p>

> [!NOTE]
> đầu tiên gs Steve gợi nhớ lại trong 18.06 thầy Strang có nói vector trong vector space **không chỉ nói về column vector**, mà còn **có thể là matrix, function.**..miễn sao nó thỏa điều kiện là **i) add hai vector**trong space vẫn tạo vector nằm trong space và ii) **scale vector với scalar** thì vẫn nằm trong space
>
>
>
> Thì ở đây gs sẽ nói về **function nhận input là matrix và output matrix**. ví dụ như function **nhận vào matrix A**, trả ra **A⁻¹**, **A³** hoặc trả ra kết quả sau khi **elimination A đưa nó về dạng U** - upper triangular hoặc reduce echelon form.
>
>
>
> Hoặc có thể **output ra scalar** ví dụ như function **tính determinant**hoặc **trace của matrix**
>
>
>
> Đương nhiên là ta sẽ nói về **cách tính derivative của các function này**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, nắm bắt chính xác ý tưởng mở rộng đạo hàm sang các không gian vector tổng quát (đặc biệt là ma trận) và liên hệ chuẩn xác với kiến thức từ khóa học 18.06.
>
> **✓ Strengths**
> - Hiểu đúng bản chất không gian vector tổng quát không chỉ giới hạn ở vector cột mà bao gồm cả ma trận và hàm số.
> - Phân loại rõ ràng hai nhóm hàm số: hàm nhận ma trận trả về ma trận và hàm nhận ma trận trả về scalar.
> - Nắm đúng mục tiêu trọng tâm của bài giảng là tính đạo hàm cho các hàm ma trận này.
>
> **💡 Deeper notes**
> - Trên bài giảng còn có ví dụ scalar output là giá trị suy biến lớn nhất $\sigma_1(A)$ (largest singular value).
> - Đối với hàm $f(A) = A^{-1}$, ngầm định điều kiện ma trận $A$ khả nghịch (khác 0 về định thức), và đạo hàm của các hàm như phép khử Gauss hay giá trị suy biến có thể gặp điểm không khả vi.

<br>

<a id="node-7wwf5cv"></a>

### Differential of A³ — derivation via first-order perturbation
<sub>Vi phân của A³ — dẫn xuất qua nhiễu loạn bậc nhất</sub>

<p align="center"><kbd><img src="assets/j9br9ye4kjm.png" width="80%"></kbd></p>

> [!NOTE]
> Ta tính df với f(A) = A³
>
>
>
> Kết qủa là df = dAA² + AdAA + A²dA
>
>
>
> Ở đây chú ý phải hiểu f'(A) \[dA\] là operator f'(A) act on dA và cụ thể là dAA² + AdAA + A²dA
>
>
>
> Tại sao ra công thức này thì dễ thôi ta cứ làm theo cách làm bữa giờ:
>
>
>
> df= f(A+dA) - f(A) = (A+dA)³ - A³
>
>
>
> Thế thì (A+dA)³ phải triển khai là (A+dA)(A+dA)(A+dA)
>
>
>
> = (AA + dAA + AdA + dAdA)(A + dA)
>
>
>
> = AAA + dAAA + AdAA + dAdAA + AAdA + dAAdA + AdAdA + dA dAdA
>
>
>
> = A³ + dAA² + AdAA + dA²A + A²dA + dAAdA + AdA² + dA³
>
>
>
> Từ đó df = A³ + dAA² + AdAA + dA²A + A²dA + dAAdA + AdA² + dA³ - A³
>
>
>
> = dAA² + AdAA + dA²A + A²dA + dAAdA + AdA² + dA³
>
>
>
> Và ta sẽ bỏ đi các higher order term
>
>
>
> = dAA² + AdAA + A²dA
>
>
>
> Và gs chú ý phép nhân matrix không commutative - tức không thể thay đổi thứ tự phép nhân được do đó không thể chuyển AdAA thành AAdA = A²dA và daA² = A²dA để rồi cộng ba cái thành 3A²dA
>
>
>
> Trừ khi việc nhân A,dA có tính chất commutative hoặc khi ta chuyển chúng thành vector
>
> df với f(A) = A³

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự khai triển chi tiết từng bước lũy thừa bậc ba của ma trận, nắm vững việc loại bỏ các số hạng bậc cao và hiểu đúng bản chất không giao hoán của đạo hàm ma trận.
>
> **✓ Strengths**
> - Tự tay khai triển tường minh biểu thức (A + dA)³ mà vẫn giữ đúng thứ tự phép nhân ma trận.
> - Hiểu rõ bản chất vi phân df là phần tuyến tính (bỏ qua các số hạng bậc cao từ bậc 2 trở lên).
> - Nắm vững lý do không được gom thành 3A²dA do tính chất không giao hoán của phép nhân ma trận.
> - Hiểu đúng f'(A)[dA] là một toán tử tuyến tính tác động lên vi phân biến số dA.
>
> **💡 Deeper notes**
> - Về mặt ký hiệu chặt chẽ, Δf = f(A+dA) - f(A) mới là số gia đầy đủ, còn df là phần xấp xỉ tuyến tính cấp một (vi phân toàn phần). Bạn đã bù đắp điều này khi nêu rõ bước 'bỏ đi các higher order term'.
> - Ý 'chuyển chúng thành vector': cụ thể là dùng phép vector hóa ma trận vec(dA) kết hợp với tích Kronecker để đưa về dạng ma trận Jacobian nhân với vector d vec(A), chứ bản thân các ma trận gốc vẫn không giao hoán.

<br>

<a id="node-ms9bk9i"></a>

#### Differential of A⁻¹ — derivation via product rule on identity
<sub>Vi phân của A⁻¹ — dẫn xuất dùng quy tắc nhân trên ma trận đơn vị</sub>

<p align="center"><kbd><img src="assets/f1unq3dbck.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói một ví dụ khác:
>
>
>
> tìm df của f(A) = A⁻¹
>
>
>
> Thế thì để làm vậy ta sẽ để ý là d(A⁻¹A) = d(I) = 0. Lí do là bởi dù có perturb A như thế nào thì f(A) = A⁻¹A luôn bằng I.
>
>
>
> Tức df (ý là của f(A) = A⁻¹A) luôn bằng 0
>
>
>
> Thứ hai là dựa vào product rule: d(AB) = (dA)B + AdB ta có d(A⁻¹A) = d(A⁻¹)A + A⁻¹dA
>
>
>
> Và kết hợp hai cái ta có d(A⁻¹)A + A⁻¹dA = 0
>
>
>
> ⇔ d(A⁻¹)A = - A⁻¹dA
>
>
>
> Nhân A⁻¹ vào bên phải hai vế
>
>
>
> ⇔ d(A⁻¹)AA⁻¹ = -A⁻¹dAA⁻¹
>
>
>
> ⇔ dA⁻¹ = -A⁻¹dAA⁻¹
>
>
>
> f(g,h) = gh
>
>
>
> df(g,h) = f(g+dg, h+dh) - f(g,h)
>
>
>
> = (g+dg)(h+dh) - gh
>
>
>
> ≈ gh + g(dh) + (dg)h + dg dh - gh
>
>
>
> = g(dh) + (dg)h
>
>
>
> df, với f(A) = A⁻¹:
>
>
>
> dA⁻¹ = -A⁻¹dAA⁻¹ đây chính là f'(A)\[dA\] (linear operator act on dA)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu rõ và trình bày lại trọn vẹn từng bước biến đổi vi phân ma trận nghịch đảo cùng bản chất ánh xạ tuyến tính tác động lên dA.
>
> **✓ Strengths**
> - Nắm rất vững cách lấy vi phân hai vế từ đẳng thức A⁻¹A = I và giải thích chuẩn xác lý do vi phân của hằng số bằng 0.
> - Giữ đúng thứ tự nhân ma trận khi áp dụng quy tắc tích d(AB) = (dA)B + A(dB) và khi nhân A⁻¹ vào bên phải hai vế.
> - Hiểu chính xác bản chất f'(A)[dA] là một toán tử tuyến tính nhận biến đầu vào là vi phân dA.
>
> **💡 Deeper notes**
> - Phép đạo hàm này yêu cầu ma trận A phải khả nghịch (thuộc tập GL(n, R)), là một tập mở nên vi phân được xác định hoàn toàn hợp lệ.
> - Lưu ý tránh nhầm lẫn ký hiệu khi tái sử dụng chữ cái f cho hàm f(A) = A⁻¹A sau khi đã đặt f(A) = A⁻¹ ở đề bài.

**🔗 See also:** [Adjoint methods — derivation of the differential via matrix chain rule](./lec_4_part_2_nonlinear_rooting_finding_optimization_and_adjoint_gradient_methods.md#node-ne1rah0)

<br>


# Appendix C. Matrices

📊 **Progress:** `19` Notes | `23` Screenshots | `17` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**19 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Matrix operations and identities** · Các phép toán và đồng nhất thức ma trận |
| 1 | [Matrix identities — introduction and basic conventions](#node-627u9c0)<br><sub>Đồng nhất thức ma trận — mở đầu và quy ước cơ bản</sub> |
| 2 | [Matrix identities — transpose and inverse of products](#node-pwfrlu1)<br><sub>Đồng nhất thức ma trận — chuyển vị và nghịch đảo của tích</sub> |
| 3 | [Matrix identities — inversion identity for efficient computation](#node-yb6aowo)<br><sub>Đồng nhất thức ma trận — đồng nhất thức nghịch đảo tối ưu tính toán</sub> |
| 4 | [Matrix identities — woodbury identity and linear independence](#node-nfwf4s5)<br><sub>Đồng nhất thức ma trận — đồng nhất thức Woodbury và độc lập tuyến tính</sub> |
| | **Traces and determinants** · Vết và định thức |
| 5 | [Trace & determinant — trace definition and cyclic property](#node-lb95zgn)<br><sub>Vết & định thức — định nghĩa vết và tính chất xoay vòng</sub> |
| 6 | [Trace & determinant — determinant identities and eigenvalue relation](#node-gy7eo5n)<br><sub>Vết & định thức — các tính chất định thức và liên hệ trị riêng</sub> |
| | **Matrix derivatives** · Đạo hàm ma trận |
| 7 | [Matrix derivatives — definitions of gradient and Jacobian](#node-wjfa1zt)<br><sub>Đạo hàm ma trận — định nghĩa gradient và ma trận Jacobian</sub> |
| 8 | [Matrix derivatives — derivative of linear forms and product rule](#node-jvke7s6)<br><sub>Đạo hàm ma trận — đạo hàm dạng tuyến tính và quy tắc nhân</sub> |
| 9 | [Matrix derivatives — derivative of matrix inverse](#node-448zh7o)<br><sub>Đạo hàm ma trận — đạo hàm của ma trận nghịch đảo</sub> |
| 10 | [Matrix derivatives — derivative of the log determinant](#node-hinethk)<br><sub>Đạo hàm ma trận — đạo hàm của log định thức</sub> |
| 11 | [Matrix derivatives — derivative of trace of matrix product](#node-0oculhd)<br><sub>Đạo hàm ma trận — đạo hàm của vết tích ma trận</sub> |
| 12 | [Matrix derivatives — derivative of quadratic trace expressions](#node-f8fc5lg)<br><sub>Đạo hàm ma trận — đạo hàm của vết biểu thức dạng toàn phương</sub> |
| | **Eigenvectors and symmetric matrices** · Vector riêng và ma trận đối xứng |
| 13 | [Eigenvectors — characteristic equation and eigenvalues](#node-kmq2pa7)<br><sub>Vector riêng — phương trình đặc trưng và trị riêng</sub> |
| 14 | [Eigenvectors — real eigenvalues of symmetric matrices](#node-v3m7nu4)<br><sub>Vector riêng — trị riêng thực của ma trận đối xứng</sub> |
| 15 | [Eigenvectors — orthogonality of eigenvectors for symmetric matrices](#node-yjtwsh3)<br><sub>Vector riêng — tính trực giao của vector riêng ma trận đối xứng</sub> |
| | **Spectral decomposition and orthogonal matrices** · Phân rã phổ và ma trận trực giao |
| 16 | [Spectral decomposition — definition and properties of orthogonal matrices](#node-net3ui9)<br><sub>Phân rã phổ — định nghĩa và điều kiện ma trận trực giao</sub> |
| 17 | [Spectral decomposition — eigenvector factorization and geometric meaning](#node-vq30f8p)<br><sub>Phân rã phổ — phân tích vector riêng và ý nghĩa hình học</sub> |
| 18 | [Spectral decomposition — matrix diagonalization and spectral expansion](#node-pr02nbl)<br><sub>Phân rã phổ — chéo hóa ma trận và khai triển phổ</sub> |
| | **Positive definite matrices** · Ma trận xác định dương |
| 19 | [Positive definite — definitions and eigenvalue characterization](#node-32sy6bh)<br><sub>Xác định dương — định nghĩa và đặc trưng qua trị riêng</sub> |

---

<a id="node-zscgdad"></a>

<br>

<a id="node-627u9c0"></a>

## Matrix identities — introduction and basic conventions
<sub>Đồng nhất thức ma trận — mở đầu và quy ước cơ bản</sub>

<p align="center"><kbd><img src="assets/tazxmzc91t.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/qvks99j4aoh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi phần này thì đại khái là mình sẽ ôn lại một số cái tính chất của ma trận. Thì đại khái là giáo sư nói rằng mình không có nói chi tiết, không phải là một cái giáo trình về toán ma trận. Cho nên nó ông sẽ giả sử rằng người đọc đã có những cái kiến thức nền tảng về đại số tuyến tính. Một số kết quả thì ông sẽ chứng minh, nhưng một số trường hợp mà phức tạp thì ông sẽ không chứng minh. Và luôn luôn mình sẽ giả định rằng là nghịch đảo của ma trận tồn tại, cũng như là cái kích thước ma trận được thiết kế một cách phù hợp.

<br>

<a id="node-pwfrlu1"></a>

### Matrix identities — transpose and inverse of products
<sub>Đồng nhất thức ma trận — chuyển vị và nghịch đảo của tích</sub>

<p align="center"><kbd><img src="assets/93n6rvsh2ht.png" width="80%"></kbd></p>

> [!NOTE]
> Bắt đầu với vài công thức quen thuộc trong MIT 1806 đã học, ko có gì khó
>
>
>
> (AB)ᵀ = Bᵀ Aᵀ
>
>
>
> AA⁻¹ = A⁻¹ A = I
>
>
>
> AA⁻¹ = I ⇔ ABB⁻¹B = I ⇨ (AB)⁻¹ = B⁻¹A⁻¹
>
>
>
> Vì I = Iᵀ ⇨ I = (AA⁻¹)ᵀ = A⁻¹ᵀAᵀ ⇨ (Aᵀ)⁻¹ = (A⁻¹)ᵀ

<br>

<a id="node-yb6aowo"></a>

#### Matrix identities — inversion identity for efficient computation
<sub>Đồng nhất thức ma trận — đồng nhất thức nghịch đảo tối ưu tính toán</sub>

<p align="center"><kbd><img src="assets/ht7ohqbbl7l.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là một identity mà mình lần đầu được học:
>
>
>
> (P⁻¹ + Bᵀ R⁻¹ B)⁻¹BᵀR⁻¹ = PBᵀ(BPBᵀ + R)⁻¹
>
>
>
> Ông nói chứng minh rất dễ vì chỉ cần nhân hai vế cho BPBᵀ + R, cứ tạm tin vậy. Cái ý quan trọng là gs nói giả sử P có shape NxN, R có shape MxM, thì B sẽ là MxN. Khi đó, nếu M &lt;&lt; N thì tính bên phải sẽ rẻ hơn tính bằng cái vế bên trái. Là sao nhỉ?
>
>
>
> Thử lập luận:
>
>
>
> Nếu P shape NxN thì P⁻¹ cũng vậy, và xét cục (P⁻¹ Bᵀ R⁻¹B), là cái cục cần inverse (để nhân tiếp với BᵀR⁻¹), thì nó sẽ cũng có shape NxN.
>
>
>
> Trong khi đó, cái cục cần inverse ở vế phải là BPBᵀ + R, chỉ có shape MxM.
>
>
>
> Mà như đã nói thì M &lt;&lt; N. Đồng thời, ta biết chi phí của inverse matrix A có shape DxD sẽ là O(D³). Như vậy, rõ ràng là tính bằng vế phải sẽ ít tốn kém hơn.
>
>
>
> Khúc dưới có nói về một dạng đặc biệt của identity này.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Bài phân tích rất chính xác, bạn đã nắm vững cả công thức và lý do sâu xa đằng sau lợi ích tính toán của vế phải. Việc giải thích chi tiết về kích thước ma trận và độ phức tạp O(D^3) đã thể hiện sự hiểu biết sâu sắc.

<br>

<a id="node-nfwf4s5"></a>

##### Matrix identities — woodbury identity and linear independence
<sub>Đồng nhất thức ma trận — đồng nhất thức Woodbury và độc lập tuyến tính</sub>

<p align="center"><kbd><img src="assets/aec6vewmttk.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là một identity gọi là Woodbury identity. Nói chung là biết vậy thôi, còn chứng minh thì cũng dễ. Chỉ là biết các công thức này để khi nào cần tính một phép toán các matrix thì ta có thể lôi nó ra và thay vì tính cái bên trái thì ta sẽ tính cái bên phải giúp tiết kiệm chi phí tính toán hơn, vậy thôi. Chứ bản thân các identity này cũng ko cần phải mổ xẻ phân tích làm gì.
>
>
>
> Ví dụ như ở đây, khi nào A là matrix diagonal lớn, và B có nhiều hàng, ít cột, thì khi đó tính cái bên phải sẽ rẻ hơn.
>
>
>
> Cuối cùng gs nhắc đến khái niệm độc lập tuyến tính cũng như rank matrix, cái này thì nhờ MIT18.06 mình đã quá biết rồi.
>
>
>
> Độc lập tuyến tính thì dễ. Theo cái định nghĩa hiểu nôm na là cứ một cái vector, ví dụ như một cái bộ vector mà không có vector nào có thể được tạo ra bởi mấy thằng khác thì nó là một bộ vector độc lập tuyến tính. Còn định nghĩa chính thức thì một cái bộ vector mà cái tổ hợp tuyến tính duy nhất của chúng để tạo ra vector zero thì chỉ có thể là một cái tổ hợp tuyến tính với bộ hệ số là tất cả đều bằng 0. Tổ hợp tuyến tính thì có nghĩa là gì? Tổ hợp tuyến tính là một cái tổng thôi. Tổng tất cả các vector và mỗi vector được nhân với một cái hệ số, một cái trọng số, một cái hệ số. Như vậy thì với những cái bộ hệ số khác nhau thì mình sẽ có những cái tổ hợp tuyến tính khác nhau. Vậy thì nếu như mà một cái bộ vector mà mình muốn tạo ra vector zero chỉ có một cách là dùng các cái hệ số bằng 0 để tổ hợp tụi nó thì đó là một cái bộ độc lập tuyến tính. Thì đó là định nghĩa chính thức của độc lập tuyến tính nhưng mà hiểu một cách nôm na thì độc lập tuyến tính thì có nghĩa là một cái bộ vector mà không có cái vector nào trong đó được tạo ra bởi cách kết hợp những cái vector còn lại.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất chắc ý nghĩa của công thức Woodbury và bản chất của tính độc lập tuyến tính. Bạn có thể bổ sung thêm kích thước của ma trận D để làm rõ lý do tại sao vế phải lại tính toán rẻ hơn.
>
> **🟡 Minor issues**
>
> **1.** *"khi nào A là matrix diagonal lớn, và B có nhiều hàng, ít cột, thì khi đó tính cái bên phải sẽ rẻ hơn."*
>
> Để vế phải thực sự rẻ hơn, cần thêm điều kiện kích thước của D nhỏ (tương ứng với số cột của B và số hàng của C nhỏ), nhờ đó phép nghịch đảo (D + CA⁻¹B) chỉ thực hiện trên ma trận cỡ nhỏ thay vì ma trận lớn ban đầu.
>
>
> **✓ Strengths**
> - Hiểu đúng mục đích ứng dụng thực tế của đẳng thức Woodbury trong việc tối ưu hóa chi phí tính toán ma trận nghịch đảo.
> - Giải thích khái niệm độc lập tuyến tính và tổ hợp tuyến tính rất trực quan, chính xác cả về mặt định nghĩa toán học lẫn trực giác.
>
> **💡 Deeper notes**
> - Nếu A có kích thước N x N (với N rất lớn) và B có kích thước N x k (với k << N), thì ma trận bên trong cần nghịch đảo ở vế phải (D + CA⁻¹B) chỉ có kích thước k x k, giúp giảm độ phức tạp từ O(N³) xuống O(k³).

<br>

<a id="node-lb95zgn"></a>

###### Trace & determinant — trace definition and cyclic property
<sub>Vết & định thức — định nghĩa vết và tính chất xoay vòng</sub>

<p align="center"><kbd><img src="assets/b4o0e4ndhj8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9zzlyak0dsq.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi phần này nói về trace và determinant. Hai cái này thì trong 1806 MIT cũng đã học rất kỹ. Trace thì về cơ bản là nói về tổng tất cả các cái phần tử trên đường chéo của một cái ma trận. Đương nhiên trace và determinant chỉ nói về một cái ma trận vuông thôi.
>
>
>
> Thế thì vì nó là tổng tất cả các đường chéo, cho nên giả sử mình xét một cái ma trận A nhân B thì tổng tất cả đường chéo nó cũng là bằng với tổng tất cả các đường chéo của ma trận B nhân A. Do đó trace AB bằng trace BA. Tiếp, vì dùng cái tính chất này, nếu mình xét một cái tích của ba ma trận ABC thì mình sẽ dễ dàng thấy rằng mình sẽ có cái dạng là trace ABC bằng trace của CAB bằng trace của BCA. Và cái này nó gọi là cái tính chất cyclic. Tính chất gọi là xoay vòng vị trí.\
> \
> Còn tiếp theo là nói về định thức. Thì giáo sư nhắc sơ về một cái công thức tính định thức là mình liên tưởng tới một cái bài trong MIT 1806 đã học. Đó là cái cofactor formula, công thức cofactor. Mà theo cái công thức đó, giả sử mình gặp một cái ma trận A mình muốn tính định thức thì mình sẽ làm như sau, mình sẽ chọn ra một hàng hoặc là một cột bất kỳ. Giả sử mình chọn cái hàng đầu tiên. Vậy thì mình sẽ làm như sau, mình sẽ lấy một cái phần tử. Lần lượt mình lấy một cái phần tử của cái hàng đó và mình mới nhân nó với định thức của cái ma trận nhỏ hơn. Mà cái ma trận đó được hình thành bằng cách là loại bỏ cái hàng và cái cột của mà chứa cái phần tử mình đang xét, giả sử mình đang xét cái phần tử A11. Vậy thì mình bỏ cái cột 1 và hàng 1 thì mình sẽ có một cái ma trận nhỏ hơn, mình sẽ tính định thức của ma trận đó. Rồi mình lấy cái định thức của ma trận đó mình nhân với A11. Đồng thời nhân 1 hoặc là -1 tùy vào việc là tổng của hai index của cái phần tử A11 là chẵn hay lẻ. Trong trường hợp này nó là số chẵn cho nên mình sẽ nhân với 1. Còn nếu là số lẻ thì mình sẽ nhân với -1. Như vậy có nghĩa là mình sẽ lấy A11, mình nhân với định thức của cái ma trận nhỏ hơn được tạo thành bằng cách loại bỏ hàng 1 cột 1. Xong, mình mới cộng tiếp cho cái phần tử A12 nhân với cái định thức của một cái ma trận nhỏ hơn bằng cách bỏ đi hàng 1 cột 2 và nhân với -1. Vì lần này ta có cái tổng hệ số của cái A12 là bằng 3 là số lẻ. Cứ thế cho đến hết các phần tử của cái hàng 1 của ma trận A. Thì đó mình sẽ có được là cái cách tính định thức của ma trận A theo cái cofactor formula. Thì nếu mình tiếp tục tính định thức của mấy cái ma trận nhỏ hơn theo cái kiểu đó thì mình sẽ ra được cái công thức C10 nói ở trong sách Bishop.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ❌ **65/100** · ✓ Move on
>
> Phần giải thích về "Trace" rất rõ ràng và chính xác. Tuy nhiên, bạn đã nhầm lẫn công thức C.10 được định nghĩa trong văn bản (dựa trên hoán vị) với công thức khai triển cofactor; chúng là hai khái niệm khác nhau, mặc dù cả hai đều dùng để tính định thức.

<br>

<a id="node-gy7eo5n"></a>

###### Trace & determinant — determinant identities and eigenvalue relation
<sub>Vết & định thức — các tính chất định thức và liên hệ trị riêng</sub>

<p align="center"><kbd><img src="assets/09x6zib36avm.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là một số cái tính chất của định thức.
>
>
>
> Đầu tiên là **định thức của một cái tích của hai ma trận sẽ bằng tích của định thức của từng ma trận**. Đây là một kiến thức đã học ở trong cái bài về tính chất của định thức ở trong MIT 1806.
>
>
>
> Công thức C.13 là định thức của ma trận nghịch đảo thì nó sẽ là bằng nghịch đảo của định thức của ma trận. Mình có thể dễ nhớ cái công thức này bằng cách là mình liên hệ rằng với ma trận A và ma trận A nghịch đảo thì **eigenvalue, giá trị riêng của chúng cũng nghịch đảo với nhau**.
>
>
>
> Và mình có thể dễ dàng chứng minh chuyện này. Là vì **định thức là tích các trị riêng eigenvalue**. Do đó nếu như mình có λ1, λ2, λN là các cái eigenvalue của ma trận A thì 1/λ1, 1/λ2,...1/λN là các cái trị riêng của A nghịch đảo. Do đó định thức của A nghịch đảo sẽ là tích của mấy thằng đó và sẽ là 1/λ1 *1/λ2* ... 1/λN = 1/λ1*λ2*λN Như vậy nó chính là 1 chia cho định thức của ma trận A. Từ đó mình hiểu được cái công thức C.13.
>
>
>
>
>
> Còn cái công thức C.14 và C.15 thì về cơ bản đây là cái mà mình chưa thấy, chưa được học ở trong MIT 1806 nhưng mà về cơ bản nó chỉ là một cái **identity sẽ tỏ ra hữu ích trong cái trường hợp mà mình muốn tính toán một cái phép tính giữa các cái ma trận với chi phí rẻ hơn**. 
>
>
>
> Về cơ bản cũng giống như mấy cái identity ở trên là **thay vì mình phải tính phía bên trái tốn nhiều chi phí thì mình có thể dùng cái phép tính ở bên phải để mình tính ra cùng một thứ**. Trong trường hợp này trong cái công thức C.14 mình có thể thấy là phía bên trái nó là một cái ma trận **N nhân N**. Bên phải thì chỉ là ma trận **M nhân M**. Do đó **nếu như M nhỏ hơn N rất nhiều** thì thay vì hoặc là gặp hoặc là đối mặt với một cái phép tính mình cần phải tính cái bên trái **mình có thể lôi cái phép tính tương đương ở bên phải ra và tính với chi phí rẻ hơn rất nhiều**. Và trong cái trường hợp mà cực đoan extreme khi mà cái ma trận có kích thước N nhân M với M nó trở thành bằng 1 thì lúc bấy giờ cái ma trận A nó trở thành ra là chỉ là một vector cột thôi. B nó chỉ thành ra là một cái row matrix thôi, tức là một cái vector hàng thôi. Và khi đó AB transpose chỉ là một cái ma trận rank 1. Vậy thì ở phía bên trái nó vẫn là một cái ma trận N nhân N nhưng mà **bên phải nó chỉ là một cái phép tính là số 1 cộng với một cái phép tích vô hướng thôi, rất là rẻ**. 
>
>
>
> Vậy thì cái việc mà mình nhớ cái identity này là chỉ để dùng khi mà mình gặp những cái phép tính mà mình có thể dùng những cái identity này để tính một cách rẻ hơn.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Phân tích của bạn rất sâu sắc và chính xác. Đặc biệt, cách bạn giải thích công thức C.13 dựa trên trị riêng và làm rõ lợi ích tính toán của C.14 và C.15 dựa trên kích thước ma trận là rất ấn tượng, vượt xa nội dung trực tiếp có trong hình ảnh.

<br>

<a id="node-wjfa1zt"></a>

###### Matrix derivatives — definitions of gradient and Jacobian
<sub>Đạo hàm ma trận — định nghĩa gradient và ma trận Jacobian</sub>

<p align="center"><kbd><img src="assets/2dqlxdxws2c.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này nói về vài kiến thức cũng không có gì mới
>
>
>
> Ví dụ đạo hàm của vector 𝐚 đối với scalar x, sẽ là vector có các phần tử là đạo
>
> hàm của các phần tử của a đối với x:
>
>
>
> (∂𝐚/∂x)i = ∂ai/∂x
>
>
>
> Rồi đạo hàm của x đối vector 𝐚, hay ta thường gặp hơn là đạo hàm của vector → scalar function 𝐚 → f(𝐚) sẽ là vector các partial derivative (∂f/∂a1, ∂f/∂a2,... ), hay (∂f/∂a)i = ∂f/∂ai gọi là gradient vector.
>
>
>
> Với matrix thì cũng vậy, giả sử có hàm matrix → scalar 𝐀 → f(𝐀) thì đạo hàm
>
> của f đối với 𝐀 sẽ là matrix các partial derivative mà phần tử ij của nó (∂f/∂A)ij , chính là đạo hàm của f đối với phần tử ij của A: ∂f/∂Aij
>
>
>
> Còn trường hợp ta có vector → vector function 𝐛 → 𝐚. Thì đạo hàm của 𝐚 đối với 𝐛, sẽ là matrix mà hàng i sẽ là gradienet vector của ai đối với vector 𝐛: (∂a/∂b)ij = ∂ai/∂bj và matrix này gọi là Jacobian

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác và rõ ràng. Bạn không chỉ nắm vững các công thức trong tài liệu mà còn liên hệ chính xác đến các khái niệm quen thuộc trong Machine Learning như Gradient vector và ma trận Jacobian.
>
> **✓ Strengths**
> - Diễn giải chính xác định nghĩa đạo hàm của vector theo scalar và ngược lại theo từng thành phần chỉ số.
> - Mở rộng và liên hệ chuẩn xác đạo hàm của hàm scalar theo vector/ma trận với Gradient vector/Gradient matrix.
> - Nhận diện đúng ma trận đạo hàm giữa hai vector chính là ma trận Jacobian theo quy ước bố cục tử số (numerator layout).
>
> **💡 Deeper notes**
> - Cần lưu ý về quy ước bố cục (layout convention): tài liệu đang dùng quy ước tử số (numerator layout), trong đó đạo hàm của vector cột a (m phần tử) theo vector cột b (n phần tử) cho ma trận m x n với hàng i là (∂a_i/∂b)^T. Trong một số tài liệu khác theo quy ước mẫu số (denominator layout), ma trận này sẽ bị chuyển vị thành n x m.

<br>

<a id="node-jvke7s6"></a>

###### Matrix derivatives — derivative of linear forms and product rule
<sub>Đạo hàm ma trận — đạo hàm dạng tuyến tính và quy tắc nhân</sub>

<p align="center"><kbd><img src="assets/zzwzyarm57e.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ∂/∂x (xᵀa) = ∂/∂x (aᵀx) = a. Thử giải thích vì sao?
>
>
>
> Đây là derivative của hàm vector → scalar f(𝐱) = 𝐱ᵀ𝐚. Nhờ kiến thức ở
>
> lớp MIᵀ 18s096 mình dễ dàng chứng minh cái này:
>
>
>
> df = f(𝐱+**dx**) - f(x) = (𝐱+**dx**)ᵀ𝐚 - 𝐱ᵀ𝐚 = 𝐱ᵀ𝐚 + d𝐱ᵀ𝐚 - 𝐱ᵀ𝐚 = d𝐱ᵀ𝐚
>
>
>
> = 𝐚ᵀ**dx** (vì dxᵀa là scalar, nên transpose tùy ý)
>
>
>
> Lúc này ta đã có dạng df = f'(x)\[dx\], tức 𝐚ᵀ**dx** một linear operator act on
>
> **dx**. Vì f là scalar, nên df cũng là scalar, còn 𝐱 là vector nên **dx** cũng là vector. Vậy thì linear operator act on vector **dx** để cho ra scalar df chỉ có thể là một phép dot product của vector nào đó với vector **dx**. Và vector đó chính là gradient. ⇨ ∇f = 𝐚
>
>
>
> Còn công thức C.20: ∂/∂x (AB) = ∂A/∂x B + A ∂B/∂x → chỉ là product rule thôi.
>
> Chứng minh: xét hàm f(uv):
>
>
>
> df = f(u,v) - f(u+du,v+dv) = (u+du)(v+dv) -uv = uv + du v + u dv + dudv - uv
>
>
>
> = du v + u dv +dudv = du v + u dv (bỏ đi term bậc cao dudv) 
>
>
>
> → đây chính là product rule

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ❌ **65/100** · ✓ Move on
>
> Bạn đã giải thích rất chi tiết và chính xác công thức (C.19) bằng phương pháp vi phân, thể hiện sự hiểu biết sâu sắc về đạo hàm của hàm vô hướng theo vector và khái niệm gradient. Tuy nhiên, công thức (C.20) và cách chứng minh bằng quy tắc tích cho hàm vô hướng f(uv) chưa chính xác cho đạo hàm của tích ma trận theo vector; bạn cần xem xét kỹ hơn định nghĩa của đạo hàm tensor khi các ma trận phụ thuộc vào vector x.

<br>

<a id="node-448zh7o"></a>

###### Matrix derivatives — derivative of matrix inverse
<sub>Đạo hàm ma trận — đạo hàm của ma trận nghịch đảo</sub>

<p align="center"><kbd><img src="assets/8svxszuh5le.png" width="80%"></kbd></p>

> [!NOTE]
> Thử giải thích công thức C.21:
>
>
>
> Cái này hồi học MIT 18s096 đã làm rồi, để tìm derivative của f(x) = A⁻¹ đối với x, ta sẽ tìm cách đưa df trở thành dạng một linear operator act on dx: f'(x)\[dx\].
>
>
>
> Ở đây mình hiểu A⁻¹, là hàm của x, để rồi khi x thay đổi một khoảng dx, thì f(x) = A⁻¹ sẽ thay đổi một khoảng dA⁻¹.
>
>
>
> Nhưng để cho dễ, ta coi A⁻¹ là hàm của A trước: là function nhận vào matrix A, và trả ra inverse của nó. Và ta sẽ tìm dA⁻¹ = cái gì đó của dA, sau đó, dA = cái gì đó của dx, dùng chain rule, ta sẽ có dA⁻¹ = cái gì đó của dx.
>
>
>
> Thế thì AA⁻¹ = I, điều này có nghĩa là, function f(A) =AA⁻¹ là một constant function. nên dù cho A có perturb một khoảng dA, khiến A⁻¹ perturb một khoảng dA⁻¹, thì f vẫn bằng I. Do đó df = 0:
>
>
>
> df = d(AA⁻¹) = 0.
>
>
>
> Áp dụng product rule với d(AA⁻¹): d(AA⁻¹) = dA A⁻¹ + A d(A⁻¹)
>
>
>
> ⇨ dA A⁻¹ + A d(A⁻¹) = 0
>
>
>
> ⇔ - dA A⁻¹ = A d(A⁻¹)
>
>
>
> ⇔ - A⁻¹ dA A⁻¹ = d(A⁻¹)
>
>
>
> Đến đây ta đã có dA⁻¹ = some thing dA, tức là một lienar operator act on dA, nên đây cũng là cách viết vi phân của đạo hàm hàm f(A) = A⁻¹ đối với A.
>
>
>
>  Tiếp, thay dA = linear operator của dx: ∂A/∂x dx, ∂A/∂x là matrix các partial derivative: \[∂A/∂x\]ij = ∂Aij/∂x
>
>
>
> ⇨ d(A⁻¹) = - A⁻¹ \[(∂A/∂x) dx\] A⁻¹, thì ta sẽ có d(A⁻¹) = linear operator act on dx, từ đây giúp rút ra đạo hàm của A⁻¹ đối với x:
>
>
>
> Vì x là scalar, nên trong phép nhân \[matrix A⁻¹\] \[matrix ∂A/∂x\] \[scalar dx\] \[matrix A⁻¹\], ta có thể di chuyển dx tùy ý.:
>
>
>
> ⇨ d(A⁻¹) = -A⁻¹ (∂A/∂x) A⁻¹ dx
>
>
>
> Từ đó có thể kết luận, matrix partial derivative của A⁻¹ đối với x chính là -A⁻¹ (∂A/∂x) A⁻¹

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Bài giải thích rất rõ ràng, logic và chính xác từng bước một trong việc suy ra công thức C.21. Cách tiếp cận bằng vi phân và chuỗi quy tắc được trình bày rất sâu sắc và dễ hiểu.

<br>

<a id="node-hinethk"></a>

###### Matrix derivatives — derivative of the log determinant
<sub>Đạo hàm ma trận — đạo hàm của log định thức</sub>

<p align="center"><kbd><img src="assets/jze4rhy95e9.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, thử làm lại công thức đạo hàm hàm log det A (hồi MIT 18s096 cũng đã xem qua):
>
>
>
> Để đơn giản bớt, ta xét đạo hàm của hàm f(A) = det(A) trước, rồi tí nữa dùng chain rule sẽ giúp
>
> tính đạo hàm hàm log det(A).
>
>
>
> Đầu tiên, mình nhớ, gs sẽ xét biểu thức det (λI + M):
>
>
>
> Còn nhớ trong MIT 1806, det matrix A = tích các eigenvalues. Vậy ở đây det (λI + M) = tích các
>
> eigenvalue của λI + M.
>
>
>
> Mà ta lại xét tính chất sau đây của eigenvalue: gọi α, u là eigenvalue và eigenvector của M, ta
>
> có: Mu = αu. Cộng hai vế cho λu:
>
>
>
> Mu + λu = αu + λu ⇔ (M + λI)u = (α + λ)u ⇨ Từ đó suy ra u cũng là eigenvector của M + λI với
>
> eigenvalue là α + λ.
>
>
>
> Như vậy eigenvalue của M + λI = \[eigenvalue của M\] + λ: eigen(M + λI) = eigen(M) + λ
>
>
>
> ⇨ det (λI + M) = tích các eigenvalue của λI + M = tích các \[eigen(M) + λ\]. Ta viết thế này:
>
>
>
> det (λI + M) = Πi=1:n (λi(M) + λ) với λi(M) là eigenvalue thứ i của M.
>
>
>
> Nếu nhân phân phối cái tích của n thừa số này ra, ta sẽ có:
>
>
>
> Để dễ hình dung, ví dụ (λ1 + λ)(λ2 + λ)(λ3 + λ)
>
>
>
> = λ1(λ2 + λ)(λ3 + λ) + λ(λ2 + λ)(λ3 + λ)
>
>
>
> = (λ1λ2 + λ1λ)(λ3 + λ) + (λλ2 + λ²)(λ3 + λ)
>
>
>
> = λ1λ2(λ3 + λ) + λ1λ(λ3 + λ) + λλ2(λ3 + λ) + λ²(λ3 + λ)
>
>
>
> = λ1λ2λ3 + λ1λ2λ + λ1λλ3 + λ1λ² + λλ2λ3 + λ²λ2λ + λ²λ3 +λ³
>
>
>
> = λ³ + λ²(λ1 + λ2 + λ3) + λ(λ1λ2 + λ1λ3 + λ2λ3 + λ1λ2λ3
>
>
>
> λⁿ
>
>
>
> \+ \[λ^(n-1)\](Σi λi(M))
>
>
>
> \+ \[λ^(n-2)\](Σ của các tích của các cặp λi(M)) ) → cái này là \[λ^(n-2)\] tr(M)
>
>
>
> \+ \[λ^(n-3)\](Σ của các tích của các bộ ba λi(M))
>
>
>
> ....
>
>
>
> \+ \[λ^1\](Σ của các tích của bộ n-1 cái λi(M))
>
>
>
> \+ \[λ^0\](một term có dạng tích của n cái λi(M)) → cái này chính là det M
>
>
>
> Thế thì, giả sử trị riêng của M rất nhỏ, thì ta có thể xấp xỉ bằng cách bỏ đi các hạng tử còn lại
>
> (những cái có dạng tổng của tích các trị riêng của M). Để chỉ còn: det (λI + M) = λⁿ + λ^(n-1)
>
> trace(M)
>
>
>
> Rồi. Thế thì, xét f(A) = det A
>
>
>
> ⇨ df = det (A + dA) - det A = det(A + AA⁻¹ dA) - det A
>
>
>
> = det\[A(I + A⁻¹ dA)\] - det A
>
>
>
> = det A det(I + A⁻¹ dA) - det A (dùng tính chất det AB = det A det B)
>
>
>
> Tới đây, áp dụng kết quả trên với λ = 1, M = A⁻¹ dA, với dA là matrix vi phân, A⁻¹ dA cũng có
>
> giá trị nhỏ → trị riêng nhỏ, từ đó ta sẽ dùng công thức xấp xỉ det(I + A⁻¹ dA) ≈ 1ⁿ + 1^(n-1)
>
> trace(A⁻¹ dA) = 1 + tr(A⁻¹ dA)
>
>
>
> ⇨ det A det(I + A⁻¹ dA) - det A = det A \[1 + tr(A⁻¹ dA)\] - det A
>
>
>
> = det A + det A tr(A⁻¹ dA) - det A
>
>
>
> = det A tr(A⁻¹ dA)
>
>
>
> Giờ nói đến trace, như đã biết, trace(A) = tổng phần tử đường chéo matrix A. Nếu xét inner
>
> product của A và B: A . B =Σij AijBij, thì nó cũng chính là Σi \[cột i của A dot product cột i của B\] =
>
> tổng các phần tử đường chéo của matrix AᵀB = tr(AᵀB). Vậy A.B = tr(AᵀB) (A.B là inner
>
> product)
>
>
>
> ⇨ tr(A⁻¹dA) = A⁻¹ᵀ . dA
>
>
>
> ⇨ df = det(A) (A⁻¹ᵀ . dA)
>
>
>
> Vì inner product là một linear operator, nên đến đây ta đã có dạng df = linear operator act on
>
> dA: linear oerator đó chính là: lấy dA, inner product với A⁻¹ᵀ, và nhân cho scalar det A (hoặc là
>
> scalar A⁻¹ bởi scalar det A, rồi lấy matrix đó, đem inner product với dA).
>
>
>
> Vậy, theo MIT 18s096, ta có thể kết luận đạo hàm của f(A) = det A đối với matrix A chính là
>
> det(A) A⁻¹ᵀ
>
>
>
> Thế thì, giờ ta xét hàm g(A) = log f(A) = log det A. Dùng chain rule:
>
>
>
> dg = g'(f) df = \[1/f(A)\] df
>
>
>
> (thay df ở trên vô)
>
>
>
> = \[1/det(A)\] det(A) (A⁻¹ᵀ . dA)
>
>
>
> = A⁻¹ᵀ . dA
>
>
>
> Vậy ta có dg(A) = d(log\[det(A)\]) = A⁻¹ᵀ . dA
>
>
>
> ⇨ đạo hàm của log det A đối với A là A⁻¹ᵀ (A inverse transpose)
>
>
>
> Tiếp, ta lại xét A là hàm theo x: A(x) ⇨ dA = ∂A/∂x dx
>
>
>
> ⇨ d(log\[det(A)\]) = A⁻¹ᵀ . ∂A/∂x dx
>
>
>
> Với kết quả này, nếu ta gọi f(x) = log\[det(A(x))\] (A là hàm matrix, nhận vào x, trả ra matrix A, rồi
>
> lấy det của A, và cuối cùng lấy log), thì cái ta đang có chính là df được thể hiện bởi linear
>
> operator act on dx, và linear operator đó chính là: Lấy inner product của matrix A⁻¹ᵀ và matrix
>
> ∂A/∂x, sẽ ra một scalar, rồi nhân với dx. Do đó, đạo hàm của f(x) đối x chính là bằng scalar này:
>
> A⁻¹ᵀ . ∂A/∂x,
>
>
>
> Và again, lại chuyển cách thể hiện nó về lại trace: tr(A⁻¹ (∂A/∂x)).
>
>
>
> thì như phát biểu lần cuối: đạo hàm của hàm log\[det(A(x))\] đối với x (kí hiệu là ∂/∂x \[log det A\],
>
> hay ∂/∂x ln |A|) chính là tr(A⁻¹ (∂A/∂x)). Đây chính là công thức C.22

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự chứng minh trọn vẹn và chuẩn xác công thức Jacobi/đạo hàm của log det A thông qua vi phân và tích vô hướng ma trận.
>
> **🟡 Minor issues**
>
> **1.** *"+ [λ^(n-2)](Σ của các tích của các cặp λi(M)) ) → cái này là [λ^(n-2)] tr(M)"*
>
> Nhầm lẫn vị trí ghi chú: Hệ số của λ^(n-1) mới chính là tổng các trị riêng ∑λ_i = tr(M), còn hệ số của λ^(n-2) là tổng các tích từng đôi một (chính là tr(adj_2(M))). Dù vậy ở dòng xấp xỉ bên dưới bạn vẫn dùng đúng λ^(n-1) tr(M).
>
> **2.** *"= λ³ + λ²(λ1 + λ2 + λ3) + λ(λ1λ2 + λ1λ3 + λ2λ3 + λ1λ2λ3"*
>
> Lỗi gõ thiếu dấu ngoặc đóng sau bộ đôi và dấu cộng trước λ1λ2λ3: đúng ra là λ³ + λ²(λ1 + λ2 + λ3) + λ(λ1λ2 + λ1λ3 + λ2λ3) + λ1λ2λ3.
>
>
> **✓ Strengths**
> - Tiến hành tự chứng minh chi tiết công thức (C.22) thay vì chỉ thừa nhận như trong tài liệu tham khảo.
> - Nắm rất vững mối liên hệ giữa đa thức đặc trưng, trị riêng, trace và định thức để suy ra công thức xấp xỉ cấp một det(I + M) ≈ 1 + tr(M).
> - Sử dụng chuẩn xác khái niệm vi phân toàn phần (Fréchet derivative) thông qua dạng toán tử tuyến tính/Frobenius inner product.
>
> **💡 Deeper notes**
> - Công thức ln|A| và vi phân này ngầm định ma trận A khả nghịch (để A⁻¹ tồn tại) và det(A) ≠ 0.
> - Xấp xỉ trị riêng thực chất tương đương với khai triển tuyến tính bậc một của hàm det quanh I (công thức Jacobi).

<br>

<a id="node-0oculhd"></a>

###### Matrix derivatives — derivative of trace of matrix product
<sub>Đạo hàm ma trận — đạo hàm của vết tích ma trận</sub>

<p align="center"><kbd><img src="assets/ehjq2oj8m6.png" width="80%"></kbd></p>

> [!NOTE]
> Thử xem công thức C.23:
>
>
>
> Xét hàm f(A) = tr(AB)
>
>
>
> df = f(A + dA) - f(A) = tr((A+dA)B) - tr(AB)
>
>
>
> = tr(AB + (dA)B) - tr(AB)
>
>
>
> = tr(AB) + tr\[(dA)B\] - tr(AB) (trace có tính linearity)
>
>
>
> = tr\[(dA)B\]
>
>
>
> = tr(BdA) (tính chất cyclic của trace)
>
>
>
> Và như note trước đã làm, ta chuyển nó thành inner product của Bᵀ và dA: &lt;B . dA&gt;, hay ghi là Bᵀ . dA cũng được
>
>
>
> Như vậy tới đây ta đã có df(A) = linear operator act on dA: lấy dA inner product với matrix Bᵀ (B tranpose). Vậy đạo hàm của f(A) = tr(AB) đối với matrix A chính là Bᵀ, viết theo toán học:
>
>
>
>  ∂/∂A tr(AB) = Bᵀ (→ đây chính là công thức C.24)
>
>
>
> đương nhiên function f(A) = tr(AB) là matrix → scalar function, nên ∂f/∂A là matrix. Và Bᵀ cũng là matrix
>
>
>
> Nên ta có: \[∂/∂A tr(AB)\]ij = \[Bᵀ\]ij
>
>
>
> Mà phần tử ij của ∂/∂A tr(AB) như đã nói lúc đầu, chính là ∂/∂Aij \[tr(AB)\]. Nên ta có:
>
>
>
> ∂/∂Aij \[tr(AB)\] = \[Bᵀ\]ij
>
>
>
> Tới đây, ta mới bỏ tranpose của B đi: \[Bᵀ\]ij = Bji (đổi index ij thành ji)
>
>
>
> Và ta có công thức ∂/∂Aij \[tr(AB)\] = Bji → chính là công thức C.23

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã tự chứng minh công thức thông qua vi phân ma trận (matrix differential) và tích vô hướng Frobenius thay vì chỉ chép lại sách.
>
> **🟡 Minor issues**
>
> **1.** *"ta chuyển nó thành inner product của Bᵀ và dA: <B . dA>, hay ghi là Bᵀ . dA cũng được"*
>
> Ký hiệu `<B . dA>` là một sơ suất nhỏ về cách viết nháp, vì tích vô hướng Frobenius đúng ở đây là giữa Bᵀ và dA: ⟨Bᵀ, dA⟩ = tr((Bᵀ)ᵀ dA) = tr(B dA). Tuy nhiên, bạn đã giải thích chuẩn xác ở ngay câu liền sau.
>
>
> **✓ Strengths**
> - Sử dụng thành thạo vi phân cấp 1 và tính chất cyclic của trace để tìm gradient ma trận.
> - Hiểu rõ mối liên hệ giữa vi phân dTr(AB), tích vô hướng Frobenius và đạo hàm ma trận.
> - Quy đổi chính xác từ dạng đạo hàm ma trận thu gọn sang từng phần tử chỉ số (ij).
>
> **💡 Deeper notes**
> - Quy ước đạo hàm ma trận ở đây theo chuẩn giải tích ma trận (matrix calculus) thông dụng trong Machine Learning (numerator layout / chuẩn gradient tương thích với vi phân df = Tr((∂f/∂A)ᵀ dA)).

**🔗 See also:** [Closed-form solution — minimisation via matrix differentiation](./413_least_squares_for_classification.md#node-uez5xzu) · [Regression error — maximum likelihood estimate of noise precision](./52_training.md#node-8uvuv10)

<br>

<a id="node-f8fc5lg"></a>

###### Matrix derivatives — derivative of quadratic trace expressions
<sub>Đạo hàm ma trận — đạo hàm của vết biểu thức dạng toàn phương</sub>

<p align="center"><kbd><img src="assets/l64igtprkfo.png" width="80%"></kbd></p>

> [!NOTE]
> Với cách chứng minh tương tự ta có thể chứng minh nhanh C.25:
>
>
>
> d\[tr(AᵀB)\] = tr(AᵀB + (dA)ᵀB) - tr(AᵀB) = tr\[(dA)ᵀB\] 
>
>
>
> = tr(BᵀdA) (vì tr(M) = tr(Mᵀ))
>
>
>
> = B . dA (chuyển sang inner product)
>
>
>
> ⇨ và tại đây có thể kết luận ∂/∂A \[tr(AᵀB)\] = B
>
>
>
> ---
>
>
>
> Còn C.26 thì đơn giản, coi B = I thôi.
>
>
>
> Cuối cùng, C.27: Hoàn toàn tương tự:
>
>
>
> d\[tr(ABAᵀ)\] = tr\[(A+dA)B(A+dA)ᵀ\] - tr(ABAᵀ)
>
>
>
> = tr\[(AB+dAB)(Aᵀ+(dA)ᵀ)\] - tr(ABAᵀ)
>
>
>
> = tr\[(ABAᵀ+(dA)BAᵀ+AB(dA)ᵀ+(dA)B(dA)ᵀ\] - tr(ABAᵀ)
>
>
>
> = tr\[(dA)BAᵀ+AB(dA)ᵀ+(dA)B(dA)ᵀ\] 
>
>
>
> = tr\[(dA)BAᵀ+AB(dA)ᵀ\]  (bỏ term bậc cao (dA)B(dA)ᵀ)
>
>
>
> = tr\[(dA)BAᵀ\] + tr\[AB(dA)ᵀ\]
>
>
>
> = tr\[(dA)BAᵀ\] + tr\[(dA)(AB)ᵀ\]
>
>
>
> = tr\[(dA)BAᵀ\] + tr\[(dA)(BᵀAᵀ)\]
>
>
>
> = (dA)ᵀ. (BAᵀ) + (dA)ᵀ.(BᵀAᵀ)
>
>
>
> = (dA)ᵀ . \[BAᵀ + BᵀAᵀ\]
>
>
>
> = (dA)ᵀ . (B + Bᵀ)Aᵀ
>
>
>
> inner product A.B cũng bằng Aᵀ . Bᵀ
>
>
>
> = dA . ((B + Bᵀ)Aᵀ)ᵀ 
>
>
>
> = dA . A\[(B+Bᵀ)ᵀ\]
>
>
>
> = dA . A(Bᵀ+B)
>
>
>
> ⇨ đạo hàm của tr(ABAᵀ) wrt A là A(Bᵀ+B)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã chứng minh chính xác các công thức đạo hàm ma trận C.25, C.26 và C.27 bằng phương pháp vi phân (differential) và tích vô hướng Frobenius.
>
> **✓ Strengths**
> - Áp dụng phương pháp vi phân kết hợp tích vô hướng Frobenius rất mạch lạc, chuẩn xác và thanh lịch.
> - Nhận xét tinh tế khi suy ra C.26 từ C.25 bằng cách đặt B = I.
> - Biến đổi đại số ở C.27 chặt chẽ, triệt tiêu đúng các số hạng bậc cao và tận dụng tính chất đối xứng của tích vô hướng ma trận.
>
> **💡 Deeper notes**
> - Ký hiệu tích vô hướng Frobenius thường được viết là ⟨A, B⟩ hoặc A : B thay vì dấu chấm thông thường để tránh nhầm lẫn với phép nhân ma trận.
> - Thay vì khai triển d[tr(X)] = tr(X + dX) - tr(X), bạn có thể dùng trực tiếp quy tắc tuyến tính của vi phân d[tr(X)] = tr(dX) và quy tắc tích d(UV) = (dU)V + U(dV) để chứng minh ngắn gọn hơn.

**🔗 See also:** [Closed-form solution — minimisation via matrix differentiation](./413_least_squares_for_classification.md#node-uez5xzu) · [Regression error — maximum likelihood estimate of noise precision](./52_training.md#node-8uvuv10)

<br>

<a id="node-kmq2pa7"></a>

###### Eigenvectors — characteristic equation and eigenvalues
<sub>Vector riêng — phương trình đặc trưng và trị riêng</sub>

<p align="center"><kbd><img src="assets/dqe9nq3oyl6.png" width="80%"></kbd></p>

> [!NOTE]
> Đây là cơ hội để ôn lại chút xíu những kiến thức trong MIT 18.06:
>
>
>
> Như đã biết, nếu λ và u thỏa Au = λu thì λ và u sẽ là trị riêng, vector riêng của A. Và ta nhớ việc tìm trị riêng của A sẽ bắt đầu bằng cách giải characteristic equation: det (A - λI) = 0.
>
>
>
> Và về bản chất, ta lập luận như sau: Nếu λ, và u là trị riêng vector riêng của A thì Au = λu ⇔ Au - λu = 0 ⇔ (A - λI)u = 0. Và dĩ nhiên ta chỉ xét u là vector khác 0. Như vậy, (A - λI)u = 0 thể hiện rằng u chính là nullspace vector của A - λI. Và điều này đồng nghĩa là matrix này không full-rank / singular và cũng chính là sẽ tồn tại eigenvalue = 0 ⇨ det (A - λI) = 0. Do đó đây là điều kiện để giải tìm λ.
>
>
>
> Còn vì sao lại gọi det (A - λI) là đa thức bậc M của λi?
>
>
>
> → À thì là vì det, như đã biết, là tích các eigenvalue, nên det(A - λI) = tích các eigenvalue của (A - λI).
>
>
>
> Mà trong các note lúc nãy, mình cũng đã chứng minh lại là:
>
>
>
> λi(A - λI) = λi(A) - λ
>
>
>
> (λi(.) là hàm lấy ra eigenvalue thứ i của matrix).
>
>
>
> Nên det (A - λI) = Πi=1:M \[λi(A) - λ\]
>
>
>
> và triển khai cái tích này ra, ta sẽ có một hàm đa thức bậc M của các eigenvalue của A.
>
>
>
> Cuối cùng, mình cũng đã biết rank matrix chính là số eigenvalue khác 0. Vì sao? Vì một eigenvalue bằng 0 sẽ ứng với một eigenvector (khác 0) bị biến thành 0 bởi matrix A: Au = 0, cũng chính là một nullspace vector. Nên nếu có k eigenvalue = 0, thì ta sẽ có k vector khác 0, tạo thành k basis của nullspace thì rank = n - k cũng chính là số eigenvector khác 0 còn lại.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú đã thể hiện sự hiểu biết sâu sắc về các khái niệm, đặc biệt là khi giải thích nguồn gốc của phương trình đặc trưng và mối liên hệ giữa hạng của ma trận với trị riêng. Để hoàn thiện hơn, bạn có thể làm rõ hơn lập luận dẫn đến điều kiện det(A - λI) = 0 để tránh nhầm lẫn giữa trị riêng của A và trị riêng của (A - λI).

<br>

<a id="node-v3m7nu4"></a>

###### Eigenvectors — real eigenvalues of symmetric matrices
<sub>Vector riêng — trị riêng thực của ma trận đối xứng</sub>

<p align="center"><kbd><img src="assets/nuonn28kuvk.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, tác giả nói về việc ta sẽ quan tâm chủ yếu tới matrix đối xứng vì rất nhiều matrix xuất hiện trong machine learning là matrix đối xứng.
>
>
>
>  Thế thì đầu tiên nếu A đối xứng thì A⁻¹ cũng đối xứng. Cái này dễ chứng minh:
>
>
>
> AA⁻¹ = I ⇔ (AA⁻¹)ᵀ = Iᵀ ⇔ A⁻¹ᵀAᵀ = I ⇔ A⁻¹ᵀ A = A⁻¹A (thì Iᵀ = I, Aᵀ=A, và A⁻¹A = I) → A⁻¹ᵀ = A⁻¹ ⇨ A⁻¹ đối xứng.
>
>
>
> Sau đó, gs chứng minh nhanh lại một tính chất đó là, với matrix đối xứng thì eigenvalue sẽ là số thực. Cũng không khó hiểu nhờ đã học qua MIT 18.06
>
>
>
> Gọi λ, u là eigenvalue và eigenvector của A: Au = λu
>
>
>
> Có lẽ nên recall lại chút kiến thức conjugate: Đại khái là một số phức sẽ có dạng a + ib với a là phần thực, b là phần ảo (imaginary). Thì khi đó số phức liên hợp của nó sẽ là a - ib. Để rồi nhân chúng với nhau ta sẽ có (a +ib)(a - ib) = a² -aib + aib - i² b² = a² + b², và kết quả là số thực, không còn là số phức nữa.
>
>
>
> Như vậy nếu u là vector phức, và gọi u\* là vector complex conjugate của nó, tức là mọi phần tử của u\* đều là complex conjugate của u. Khi tích vô hướng của chúng, ta sẽ có uᵀu\* = Σi ui\*u\*i và đây sẽ là một tổng các số thực, nên là số thực.
>
>
>
> Thế thì Au = λu, nhân bên trái hai vế với u\*ᵀ: u\*ᵀAu = u\*ᵀλu ⇔ u\*ᵀAu = λ u\*ᵀu (1)
>
>
>
> Tiếp, với Au = λu thì (Au)\* = (λu)\* (vì Au là vector, λu cũng là vector, mà hai thằng này bằng nhau thì complex conjugate của chúng đương nhiên bằng nhau.
>
>
>
> Tiếp, với complex number thì nó có tính chất: (x+y)\* = x\* + y\*, và (xy)\* = x\* y\*
>
>
>
> Nên (Au)\* = (λu)\* ⇔ A\*u\* = λ\*u\*.
>
>
>
> Nhân hai vế với uᵀ: A\*u\* = λ\*u\* ⇔ uᵀA\*u\* = uᵀ λ\*u\*
>
>
>
> ⇔ uᵀA\*u\* = λ\* uᵀ u\*
>
>
>
> ⇔ uᵀAu\* = λ\* uᵀ u\* (2) (Vì với matrix A, ta sẽ luôn dùng matrix số thực, nên A\* = A)
>
>
>
> Tới đây (1) ta có u\*ᵀAu = λ u\*ᵀu và (2) ta có uᵀAu\* = λ\* uᵀ u\*
>
>
>
> Vế trái u\*ᵀAu và uᵀAu\* là giống nhau, vì là scalar nên bằng tranpose của chính nó.
>
>
>
> Suy ra vế phải bằng nhau λ u\*ᵀu = λ\* uᵀ u\* ⇨ λ = λ\*. Và khi một số bằng số phức liên hợp của nó thì thì nó chính là số thực.
>
>
>
> ---
>
>
>
> Ngoài ra thì như mình còn nhớ trong MIT 1806 đã học với matrix đối xứng thì ta luôn có đủ n eigenvector độc lập, để có thể tách thành Q Λ Qᵀ, với Q là các orthogonal eigenvector, Λ là diagonal matrix các eigenvalue.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Bạn đã nắm bắt rất tốt các ý chính từ tài liệu tham khảo và cung cấp một phân tích chi tiết, thể hiện sự hiểu biết sâu sắc về các ma trận đối xứng và tính chất của chúng. Tuy nhiên, có một lỗi nhỏ trong phần nhắc lại về số phức liên hợp cần được điều chỉnh.
> ## Phân tích chi tiết
>
> ### Điểm mạnh
> *   **Hiểu biết tổng quát:** Bạn đã nắm được trọng tâm của đoạn văn bản, đó là sự quan tâm đặc biệt đến ma trận đối xứng trong Machine Learning và các tính chất của chúng.
> *   **Chứng minh Ainv đối xứng:** Bạn đã hiểu đúng lý do tại sao ma trận nghịch đảo của một ma trận đối xứng cũng là đối xứng, và logic chứng minh của bạn khá sát với ý tưởng trong tài liệu gốc.
> *   **Chứng minh eigenvalue là số thực:** Các bước chứng minh eigenvalue của ma trận đối xứng là số thực được bạn triển khai rất chi tiết và bám sát các phương trình (C.31), (C.32) trong tài liệu. Việc bạn sử dụng tích vô hướng complex conjugate (u*)^T u một cách nhất quán là chính xác.
> *   **Lý luận chặt chẽ:** Các bước suy luận từ Au = λu đến λ = λ* và kết luận λ là số thực đều được trình bày rõ ràng.
> *   **Kiến thức bổ sung liên quan:** Việc bạn kết nối với kiến thức từ khóa học MIT 18.06 về định lý phổ cho ma trận đối xứng (QΛQ^T với các eigenvector trực giao) cho thấy bạn có cái nhìn tổng quan và sâu rộng hơn về chủ đề này.
>
> ### Các điểm cần cải thiện
> *   **Phần chứng minh Ainv đối xứng:** Bước "AinvT A = AinvA" trong chuỗi suy luận có thể gây hiểu lầm. Nên tách thành hai nhận định: "(Ainv)^T A = I" (từ vế trái) và "Ainv A = I" (theo định nghĩa), sau đó suy ra "(Ainv)^T = Ainv" bằng cách nhân Ainv từ bên phải. Điều này sẽ làm cho chứng minh mạch lạc và chính xác hơn.
> *   **Nhắc lại kiến thức số phức liên hợp:** Có một lỗi nhỏ nhưng quan trọng trong phần nhắc lại về số phức liên hợp: $(a+ib)(a-ib)$ phải bằng $a^2 + b^2$, không phải $a^2 - b^2$. Đây là một kiến thức cơ bản về số phức cần được làm rõ để tránh nhầm lẫn trong các tính toán sau này.
> *   **Ký hiệu tích vô hướng vector phức:** Cách bạn viết "uTu* = Σi ui*u*i" có vẻ hơi khó hiểu. Trong đại số tuyến tính, tích vô hướng của một vector phức với liên hợp phức của nó thường được viết là u^H u (Hermitian transpose) hoặc (u*)^T u = Σi ui u_i* để rõ ràng hơn, và kết quả này đúng là một số thực dương (chuẩn bình phương của vector).
> *   **Giải thích sự bằng nhau của vế trái:** Khi giải thích "Vế trái u*TAu và uTAu* là giống nhau, vì là scalar nên bằng transpose của chính nó," bạn đã nắm được ý chính nhưng giải thích có thể chi tiết hơn. Cụ thể, bạn có thể nói rằng (u^T A u*)^T = (u*)^T A^T (u^T)^T = (u*)^T A u (vì A^T = A và (u^T)^T = u), do đó chúng bằng nhau.
>
> ### Gợi ý để làm sâu sắc hơn sự hiểu biết
> *   **Xem lại kiến thức cơ bản về số phức:** Đảm bảo bạn nắm vững các phép toán cơ bản với số phức, đặc biệt là phép nhân với số phức liên hợp, vì đây là nền tảng cho việc làm việc với các vector và ma trận phức.
> *   **Thực hành các chứng minh:** Cố gắng tự viết lại các chứng minh mà không nhìn vào tài liệu tham khảo để củng cố sự hiểu biết và tìm ra những điểm còn mơ hồ. Đặc biệt chú ý đến tính chính xác của từng bước biến đổi.
> *   **Đọc thêm về Định lý Phổ:** Khám phá sâu hơn về Định lý Phổ cho ma trận đối xứng (hoặc Hermitian nói chung), bao gồm ý nghĩa hình học của nó và ứng dụng trong các lĩnh vực khác nhau (ví dụ: Phân tích Thành phần Chính - PCA trong Machine Learning).
>
> **⭐ Bonus points**
> - Đề cập đến khóa học MIT 18.06 như một nguồn kiến thức trước đó về các tính chất của ma trận đối xứng.
> - Nhắc lại Định lý Phổ cho ma trận đối xứng, cụ thể là việc có đủ n eigenvector độc lập và có thể phân tích thành QΛQ^T với Q là các eigenvector trực giao và Λ là ma trận đường chéo chứa các eigenvalue.

<br>

<a id="node-yjtwsh3"></a>

###### Eigenvectors — orthogonality of eigenvectors for symmetric matrices
<sub>Vector riêng — tính trực giao của vector riêng ma trận đối xứng</sub>

<p align="center"><kbd><img src="assets/7ie0q9xnne6.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo chính là gs nhắc lại cái điều mình vừa nói ở note trước: Luôn
>
> có thể chọn / tồn tại một bộ eigenvector orthogonal. Chứng minh nhanh:
>
>
>
> Gọi λi, λj (λi khác λj) và ui, uj là eigenvalue / eigenvector của A: A ui = λi
>
> ui, A uj = λj uj
>
>
>
> A ui = λi ui ⇔ ujᵀ A ui = ujᵀ λi ui (nhân hai vế cho ujᵀ (uj tranpose)
>
>
>
> ⇔ ujᵀ A ui = λi ujᵀ ui
>
>
>
> ⇔ (ujᵀ A ui)ᵀ = λi ujᵀ ui (do vế trái là scalar, với scalar a thì a = aᵀ)
>
>
>
> ⇔ uiᵀ Aᵀ uj = λi ujᵀ ui
>
>
>
> ⇔ uiᵀ A uj = λi ujᵀ ui (do A đối xứng nên A = Aᵀ)
>
>
>
> Tiếp từ A uj = λj uj ⇔ uiᵀ A uj = uiᵀ λj uj
>
>
>
> ⇔ uiᵀ A uj = λj uiᵀ uj
>
>
>
> Trừ vế theo vế (1) và (2): 0 = λi ujᵀ ui - λj uiᵀ uj ⇔ 0 = λi ujᵀ ui - λj ujᵀ ui
>
> (do uiᵀuj = ujᵀui, cũng là do chúng là scalar)
>
>
>
> ⇔ 0 = (λi - λj) uiᵀuj.
>
>
>
> Tới đây vì λi khác λj nên suy ra uiᵀuj = 0 ⇨ chúng orthogonal (vuông
>
> góc). Và vì ui uj tùy ý, nên mọi có thể kết luận là tồn tại bộ eigenvector
>
> vuông góc nhau.
>
>
>
> Cuối cùng, một tính chất cũng dễ hiểu là nếu ui uj là eigenvector tương
>
> ứng với cùng một eigenvalue thì mọi linear combination của chúng cũng
>
> là eigenvector: dễ thấy thôi:
>
>
>
> Scalar hai vế của A ui = λ ui, A uj = λ uj với α, và β bất kì rồi cộng vế
>
> theo vế ta có:
>
>
>
> A α ui + A β uj = α λ ui + β λ uj
>
>
>
> ⇔ A (α ui + β uj) = λ (α ui + β uj)
>
>
>
> kết quả này suy ra α ui + β uj cũng là eigenvector với cùng eigenvalue λ

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài giải thích chi tiết và chính xác từng bước chứng minh tính trực giao của eigenvector. Bạn có thể làm rõ hơn cách "chọn" các eigenvector trực giao trong trường hợp giá trị riêng trùng lặp để hoàn thiện hơn.

<br>

<a id="node-net3ui9"></a>

###### Spectral decomposition — definition and properties of orthogonal matrices
<sub>Phân rã phổ — định nghĩa và điều kiện ma trận trực giao</sub>

<p align="center"><kbd><img src="assets/jy4w56uqwk.png" width="80%"></kbd></p>

> [!NOTE]
> Như đã biết từ Mục 18.06, khi có một tập hợp vector trực giao (tức là các vector vuông góc với nhau) và chúng được chuẩn hóa sao cho mỗi vector có chiều dài bằng 1, ta sẽ có một tập hợp vector trực chuẩn (orthonormal). Tuy nhiên, cần lưu ý một điểm quan trọng đã được nhắc đến trong lớp học. Giáo sư Gilbert Strang luôn nhấn mạnh rằng nếu các vector đó được sắp xếp thành các cột của một ma trận, ma trận đó không thể được gọi là ma trận trực giao (orthogonal matrix) trừ khi ta có đủ một bộ N vector trực giao. Điều này có nghĩa là ma trận đó phải là ma trận vuông. Nếu ma trận chỉ có một tập hợp các cột trực chuẩn hoặc trực giao nhưng không đủ số lượng để tạo thành ma trận vuông (tức là số cột ít hơn số hàng), thì nó vẫn chưa được gọi là một ma trận trực giao.
>
>
>
> Một tập hợp các vector vuông góc với nhau được gọi là tập hợp vector trực giao (orthogonal set of vector). Nếu được chuẩn hóa, nó được gọi là tập hợp vector trực chuẩn (orthonormal set of vector). Tuy nhiên, khi các vector này được đưa vào làm cột của một ma trận, để ma trận đó được gọi là ma trận trực giao, số cột phải đủ, nghĩa là ma trận phải có kích thước vuông. Một điểm khác là nếu có M giá trị riêng (eigenvalue) và các vector riêng tương ứng với chúng trực giao, trong bối cảnh xét một ma trận M x M, điều này ngụ ý rằng ta đã có đủ một cơ sở (basis) cho không gian R^M. Nghĩa là, tập hợp các vector đó tạo thành một bộ cơ sở. Do đó, tập hợp này sẽ trải rộng toàn bộ không gian R^M. Mọi vector trong không gian R^M, hay nói cách khác, mọi vector M chiều, đều có thể được biểu diễn dưới dạng tổ hợp tuyến tính của cơ sở này.
>
>
>
> Ngoài ra một ý nữa đó là, với matrix orthogonal matrix U thì các rows của chúng cũng orthogonal, chứng minh cũng dễ: 
>
>
>
> UᵀU = I ⇨ Uᵀ = U⁻¹. ⇨ UUᵀ = UU⁻¹ = I. Vậy U Uᵀ = I ⇨ các row orthogonal nhau.
>
>
>
> Cuối cùng, vì UᵀU = UUᵀ = I ⇨ det (Uᵀ U) = det(I) = 1 ⇔ det(Uᵀ) det(U) = 1 ⇔ \[det(U)\]² = 1 (vì det(U) = det(Uᵀ)) ⇨ det(U) = +/- 1.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú này rất chính xác và sâu sắc, không chỉ nắm bắt được các ý chính từ văn bản mà còn mở rộng và làm rõ thêm các khái niệm quan trọng, như yêu cầu ma trận vuông cho định nghĩa "ma trận trực giao" và việc dẫn ra det(U) = ±1. Điều này cho thấy sự hiểu biết vững chắc về chủ đề.

<br>

<a id="node-vq30f8p"></a>

###### Spectral decomposition — eigenvector factorization and geometric meaning
<sub>Phân rã phổ — phân tích vector riêng và ý nghĩa hình học</sub>

<p align="center"><kbd><img src="assets/2x23obxx46a.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp, C.38 là sao?
>
>
>
> Gọi u1,..un là các eigenvector của A ứng với eigenvalue λ1, λ2,...thì ta
>
> có: Aui = λi ui, i=1,2...n
>
>
>
> Thế thì bằng cách nhớ lại góc nhìn nhân matrix với matrix thứ 3 trong
>
> MIT 1806, ta nhớ AB sẽ có bản chất là: cột i của AB là linear
>
> combination các cột của A bởi bộ hệ số là cột i của B. Như vậy bằng
>
> cách đặt U là matrix có các cột u1,...un, thì và B là matrix có các cột là
>
> λ1u1,...λnun. Ta sẽ thấy AU = B chính là cách thể hiện compact của n
>
> equation trên. Và B thì có thể tách thành Λ U với Λ là diagonal matrix
>
> diag(λ1, λ2,...). Khi đó ta sẽ có AU = UΛ. Và vì U này là orthogonal
>
> matrix (dĩ nhiên là full rank) nên A = UΛ U⁻¹ = U Λ Uᵀ, hay trong MIT
>
> 1806 gs Strang dùng Q: A = Q Λ Qᵀ.
>
>
>
> \-----
>
>
>
> Ý tiếp theo là nói về vụ transform bởi orthogonal matrix thì giữ nguyên
>
> length và angle. nói cách khác nó là phép xoay.
>
>
>
> Chứng minh dễ ẹt: Ta xét bình phương của norm Ux, ||Ux||² = = (Ux)ᵀ(Ux) = xᵀUᵀUx = xᵀIx = xᵀx = ||x||². Vậy suy ra ||Ux|| = ||x||.
>
>
>
> Xét cosine góc của Ux và Uy kí hiệu cos(Ux, Uy).
>
>
>
> Ta biết công thức uᵀv = ||u|| ||v|| cos(u,v) ⇨ cos(u,v) = uᵀv / (||u|| ||v||)
>
>
>
> ⇨ cos(Ux, Uy) = (Ux)ᵀ(Uy) / ||Ux|| ||Uy|| 
>
>
>
> = xᵀUᵀUy / ||x|| ||y|| (dùng kết quả trên: ||Ux|| = ||x||, ||Uy|| = y)
>
>
>
> = xᵀy / ||x|| ||y|| = cos(x, y) 
>
>
>
> Vậy qua phép biến đổi U, giữ nguyên góc (x,y)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Phần giải thích về phương trình C.38 rất sâu sắc, thể hiện sự hiểu biết vững chắc về bản chất của ma trận chéo hóa và phân tích phổ. Các chứng minh về bảo toàn độ dài và góc khi biến đổi qua ma trận trực giao cũng rất rõ ràng và chính xác, vượt xa những gì tài liệu gốc cung cấp.

<br>

<a id="node-pr02nbl"></a>

###### Spectral decomposition — matrix diagonalization and spectral expansion
<sub>Phân rã phổ — chéo hóa ma trận và khai triển phổ</sub>

<p align="center"><kbd><img src="assets/ukolm5wkhth.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/cdwm2sysl5w.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/8i84hi6rdyv.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, như note trước ta đã biết A = U Λ Uᵀ, và cũng là U Λ U⁻¹. Nhân hai vế cho Uᵀ và U: Uᵀ A U = Λ. thì cái biểu thức này được gọi là matrix A bị chéo hóa (diagonalized) bởi matrix U.
>
>
>
> Rồi từ A = U Λ Uᵀ, inverse hai vế ta có A⁻¹ = U Λ⁻¹ Uᵀ (cái này dùng các identity như (AB)⁻¹ = B⁻¹ A⁻¹ là ra, ko có gì khó)
>
>
>
> Còn cái C.45 / 46?
>
>
>
> Để hiểu thì chỉ cần góc nhìn nhân matrix với matrix trong MIT 1806 đã học:
>
>
>
> A = U Λ Uᵀ 
>
>
>
> U Λ là gì? Theo góc nhìn thứ hai nhân hai matrix, thì cột j của U Λ chính là linear combination các cột của U với hệ số là cột j của Λ. Vì Λ là diagonal, nên cột j chỉ có phần tử thứ j là khác 0, chính là λj. Nên cột j của U Λ = λj x cột j của U = λj uj
>
>
>
> Sau đó nhân U Λ với Uᵀ: Ta sẽ nhìn theo góc nhìn thứ 4: Tổng j=1:n các rank 1 matrix tạo bởi outer product của một cột j của (U Λ) (chính là λj uj) và hàng j của Uᵀ (chính là ujᵀ). Do đó U Λ Uᵀ = Σj=1:n λj ujujᵀ.
>
>
>
> Tương tự vậy với C.46. Chỉ chú ý là Λ⁻¹, sẽ có các component đường chéo  = nghịch đảo của component đường chéo của Λ. Vì sao?
>
>
>
> Là vì Λ Λ⁻¹ = Λ⁻¹ Λ = I. Gọi α1, α2,.. là diagonal entries của Λ⁻¹ thì
>
>
>
> Λ Λ⁻¹ = Λ⁻¹ Λ = I ⇔ λi αi = 1, i =1,2... ⇨ αi = 1 / λi

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **97/100** · ✓ Move on
>
> Phân tích của bạn rất chính xác và sâu sắc, đặc biệt là phần giải thích chi tiết cho công thức C.45 và C.46 bằng cách sử dụng các góc nhìn khác nhau về phép nhân ma trận. Để hoàn thiện hơn nữa, bạn có thể xem xét bổ sung giải thích cho các công thức về định thức (C.47) và vết (C.48).

<br>

<a id="node-32sy6bh"></a>

###### Positive definite — definitions and eigenvalue characterization
<sub>Xác định dương — định nghĩa và đặc trưng qua trị riêng</sub>

<p align="center"><kbd><img src="assets/ypytjkbufr.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng, một ma trận đối xứng được gọi là ma trận xác định dương (positive definite) nếu **dạng toàn phương của nó luôn dương với mọi vector khác không và chỉ bằng không khi vector W bằng không**. Trong lớp MIT 18.06, chúng ta đã biết rằng **một tính chất của ma trận xác định dương là tất cả các giá trị riêng của nó đều dương**. 
>
>
>
> Ngược lại, nếu dạng toàn phương chỉ lớn hơn hoặc bằng không với mọi vector W (nghĩa là vẫn tồn tại vector W khác không làm cho dạng toàn phương bằng không), thì ma trận đó được gọi là ma trận **xác định bán dương (positive semi-definite)**. Trong trường hợp này, các **giá trị riêng có thể bằng không.**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Bài phân tích của bạn rất chính xác và sâu sắc, mô tả đúng cả định nghĩa dạng toàn phương và tính chất giá trị riêng của ma trận xác định dương và bán dương. Bạn cũng đã làm rõ sự khác biệt giữa hai loại ma trận này. Tuy nhiên, bài viết sẽ hoàn thiện hơn nếu bạn bổ sung lưu ý rằng ma trận xác định dương không có nghĩa là tất cả các phần tử của nó đều dương, và có thể thêm ký hiệu A > 0, A ≥ 0.

<br>


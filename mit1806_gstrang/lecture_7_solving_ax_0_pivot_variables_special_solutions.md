# Lecture 7: Solving Ax = 0: Pivot Variables, Special Solutions

📊 **Progress:** `32` Notes | `37` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**33 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 33 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction** · Mở đầu |
| 1 | [Introduction — goals: computing nullspace and column space](#node-ufz540f)<br><sub>Mở đầu — mục tiêu: tìm không gian null và không gian cột</sub> |
| | **Example 1 — Elimination to echelon form U** · Ví dụ 1 — Phép khử đưa về dạng bậc thang U |
| 2 | [Example 1: echelon form — rectangular matrix setup](#node-smtg46k)<br><sub>Ví dụ 1: dạng bậc thang — thiết lập ma trận chữ nhật</sub> |
| 3 | [Example 1: echelon form — effect of elimination on nullspace and column space](#node-gwwrkaj)<br><sub>Ví dụ 1: dạng bậc thang — ảnh hưởng của phép khử lên không gian null và cột</sub> |
| 4 | [Example 1: echelon form — elimination in column 1](#node-1ukxnco)<br><sub>Ví dụ 1: dạng bậc thang — khử ở cột 1</sub> |
| 5 | [Example 1: echelon form — column 2 dependency and missing pivot](#node-ww804pl)<br><sub>Ví dụ 1: dạng bậc thang — sự phụ thuộc của cột 2 và thiếu pivot</sub> |
| 6 | [Example 1: echelon form — pivot in column 3 and final echelon matrix U](#node-pvqdlyf)<br><sub>Ví dụ 1: dạng bậc thang — pivot ở cột 3 và ma trận bậc thang U</sub> |
| 7 | [Example 1: echelon form — definition: rank equals number of pivots](#node-wp737iz)<br><sub>Ví dụ 1: dạng bậc thang — định nghĩa: hạng bằng số pivot</sub> |
| | **Example 1 — Pivot variables and special solutions** · Ví dụ 1 — Biến pivot và nghiệm đặc biệt |
| 8 | [Example 1: special solutions — equivalence of Ux = 0 and pivot vs free columns](#node-dtict6d)<br><sub>Ví dụ 1: nghiệm đặc biệt — sự tương đương của Ux = 0 cùng cột pivot và cột tự do</sub> |
| 9 | [Example 1: special solutions — computing first special solution](#node-iw4p78u)<br><sub>Ví dụ 1: nghiệm đặc biệt — tính nghiệm đặc biệt đầu tiên</sub> |
| 10 | [Example 1: special solutions — computing second special solution and full nullspace](#node-ftx8eg7)<br><sub>Ví dụ 1: nghiệm đặc biệt — tính nghiệm đặc biệt thứ hai và toàn bộ không gian null</sub> |
| 11 | [Example 1: special solutions — theorem: number of free variables is n - r](#node-xpxaf8g)<br><sub>Ví dụ 1: nghiệm đặc biệt — định lý: số biến tự do bằng n - r</sub> |
| | **Reduced row echelon form R and nullspace matrix** · Dạng bậc thang rút gọn R và ma trận nullspace |
| 12 | [RREF and nullspace matrix — origin of zero rows from row dependence](#node-isp5jls)<br><sub>RREF và ma trận nullspace — nguồn gốc hàng số không từ sự phụ thuộc hàng</sub> |
| 13 | [RREF and nullspace matrix — gauss-Jordan reduction to RREF](#node-pzchlka)<br><sub>RREF và ma trận nullspace — phép khử Gauss-Jordan đưa về RREF</sub> |
| 14 | [RREF and nullspace matrix — MATLAB command rref](#node-qcxzsyz)<br><sub>RREF và ma trận nullspace — lệnh rref trong MATLAB</sub> |
| 15 | [RREF and nullspace matrix — identity block and linear independence of pivots](#node-262tj7b)<br><sub>RREF và ma trận nullspace — khối đơn vị và tính độc lập tuyến tính của pivot</sub> |
| 16 | [RREF and nullspace matrix — equivalence of Ax = 0 and Rx = 0](#node-vvgb5gf)<br><sub>RREF và ma trận nullspace — sự tương đương của Ax = 0 và Rx = 0</sub> |
| 17 | [RREF and nullspace matrix — submatrices I and F inside special solutions](#node-e30sm7e)<br><sub>RREF và ma trận nullspace — các khối ma trận I và F trong nghiệm đặc biệt</sub> |
| 18 | [RREF and nullspace matrix — typical block form R = I F](#node-wuiyewh)<br><sub>RREF và ma trận nullspace — dạng khối điển hình R = I F</sub> |
| 19 | [RREF and nullspace matrix — theorem: nullspace matrix N = -F; I](#node-1hhdal7)<br><sub>RREF và ma trận nullspace — định lý: ma trận nullspace N = -F; I</sub> |
| 20 | [RREF and nullspace matrix — derivation of N from Rx = 0](#node-naw056r)<br><sub>RREF và ma trận nullspace — chứng minh công thức N từ phương trình Rx = 0</sub> |
| | **Example 2 — Elimination and nullspace** · Ví dụ 2 — Phép khử và không gian null |
| 21 | [Example 2: nullspace — inspecting column dependencies to predict rank](#node-6lrv2rd)<br><sub>Ví dụ 2: không gian null — quan sát phụ thuộc cột để dự đoán hạng</sub> |
| 22 | [Example 2: nullspace — elimination step 1: clearing column 1](#node-g1o0dxb)<br><sub>Ví dụ 2: không gian null — bước khử 1: triệt tiêu cột 1</sub> |
| 23 | [Example 2: nullspace — elimination step 2: row exchange for zero pivot](#node-pi0ldnh)<br><sub>Ví dụ 2: không gian null — bước khử 2: đổi hàng khi gặp pivot bằng không</sub> |
| 24 | [Example 2: nullspace — elimination step 3: clearing column 2](#node-f68mo86)<br><sub>Ví dụ 2: không gian null — bước khử 3: triệt tiêu cột 2</sub> |
| 25 | [Example 2: nullspace — obtaining upper echelon matrix U](#node-xhtpxlk)<br><sub>Ví dụ 2: không gian null — thu được ma trận bậc thang trên U</sub> |
| 26 | [Example 2: nullspace — counting pivots and free variables](#node-o9zdw8l)<br><sub>Ví dụ 2: không gian null — đếm số pivot và biến tự do</sub> |
| 27 | [Example 2: nullspace — setting free variable x3](#node-krqt7qd)<br><sub>Ví dụ 2: không gian null — thiết lập biến tự do x3</sub> |
| 28 | [Example 2: nullspace — back-substitution and column interpretation of solution](#node-2hcturd)<br><sub>Ví dụ 2: không gian null — phép thế ngược và ý nghĩa nghiệm qua cột</sub> |
| 29 | [Example 2: nullspace — geometric meaning: nullspace as a line in R³](#node-uipe2bj)<br><sub>Ví dụ 2: không gian null — Ý nghĩa hình học: không gian null là đường thẳng trong R³</sub> |
| 30 | [Example 2: nullspace — summary: general algorithm for finding the nullspace](#node-vpxmij3)<br><sub>Ví dụ 2: không gian null — tóm tắt: thuật toán tổng quát để tìm không gian null</sub> |
| | **Example 2 — RREF and nullspace formula** · Ví dụ 2 — RREF và công thức ma trận nullspace |
| 31 | [Example 2: RREF — reducing U to RREF matrix R](#node-r7qd5ov)<br><sub>Ví dụ 2: RREF — biến đổi U về ma trận RREF R</sub> |
| 32 | [Example 2: RREF — identifying block matrices I and F](#node-nkx5u2k)<br><sub>Ví dụ 2: RREF — xác định các khối ma trận I và F</sub> |
| 33 | [Example 2: RREF — verifying special solution via N = -F; I](#node-cdcpg1u)<br><sub>Ví dụ 2: RREF — kiểm chứng nghiệm đặc biệt qua công thức N = -F; I</sub> |

</details>

---

<a id="node-7xjaxan"></a>

<br>

<a id="node-ufz540f"></a>

## Introduction — goals: computing nullspace and column space
<sub>Mở đầu — mục tiêu: tìm không gian null và không gian cột</sub>

<p align="center"><kbd><img src="assets/k53q5wl0vn.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này ta sẽ chuyển từ việc đã biết về ý tưởng / định
> nghĩa của **null-space** và **column space** tiến tới việc tìm nó,
> describe nó, hay tạo một thuật toán / quy trình để tìm ra
> nó.

<br>

<a id="node-smtg46k"></a>

### Example 1: echelon form — rectangular matrix setup
<sub>Ví dụ 1: dạng bậc thang — thiết lập ma trận chữ nhật</sub>

<p align="center"><kbd><img src="assets/jxrwkex847s.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ một rectangular matrix A, có col 2 = 2 × col 1, tức
> là chúng **dependent** (không linear independent). Và **row 1 +
> row 2 = row 3**. Tức là **row 3 cũng ko independent với 2 row
> kia**
>
>
>
> Đại khái là, với lần này, ta sẽ làm **elimination** nhưng với một
> **rectangular matrix** (nhớ bài trước ta làm với square matrix).
> Và gs cho rằng ta sẽ **continue ngay cả khi gặp pivot bằng 0.**

<br>

<a id="node-gwwrkaj"></a>

#### Example 1: echelon form — effect of elimination on nullspace and column space
<sub>Ví dụ 1: dạng bậc thang — ảnh hưởng của phép khử lên không gian null và cột</sub>

<p align="center"><kbd><img src="assets/7ajnnq188g2.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái gs nói **khi ta làm elimination**, **ta không thay đổi
> nullspace** (tiếng việt gọi là **không gian vô hiệu** của ma
> trận) vì **quá trình elimination là quá trình legitimate để tìm
> solution**.
>
>
>
> Nhưng ta sẽ thấy elimination **làm thay đổi column space**
> của matrix A

<br>

<a id="node-1ukxnco"></a>

##### Example 1: echelon form — elimination in column 1
<sub>Ví dụ 1: dạng bậc thang — khử ở cột 1</sub>

<p align="center"><kbd><img src="assets/3xgyf0ztme5.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên trừ hàng 2 cho 2 × hàng 1, trừ hàng 3
> cho 3 × hàng 1. Ta eliminate được a21 và a31

<br>

<a id="node-ww804pl"></a>

###### Example 1: echelon form — column 2 dependency and missing pivot
<sub>Ví dụ 1: dạng bậc thang — sự phụ thuộc của cột 2 và thiếu pivot</sub>

<p align="center"><kbd><img src="assets/suvvmbyauq.png" width="80%"></kbd></p>

> [!NOTE]
> Sau bước này col 1 đã ok, ta move qua col 2. Thì gs nói tôi
> thấy a22 = 0, nhìn xuống dưới a32 tôi hi vọng có thể thấy
> khác 0 để tôi có thể row exchange, nhưng nó cũng bằng 0
> nốt. **Tại đây tôi biết col 2 dependent on col 1** (là linear
> combination của col 1) (vì <2, 0, 0> = 2*<1, 0, 0>, ý chính
> là nếu vị trí a22 và a23 có một cái khác 0 thì ta sẽ không 
> thể thể hiện columns 2 bởi một scalar nào đó * column 1
> được, nhưng nếu chúng đều bằng 0 thì được)

<br>

<a id="node-pvqdlyf"></a>

###### Example 1: echelon form — pivot in column 3 and final echelon matrix U
<sub>Ví dụ 1: dạng bậc thang — pivot ở cột 3 và ma trận bậc thang U</sub>

<p align="center"><kbd><img src="assets/7jci7ow07u2.png" width="80%"></kbd></p>

> [!NOTE]
> Nói chung với col 2 như vậy, ta sẽ ko làm gì cả, nhìn
> qua col 3, thì a23 là một pivot thứ 2. Ta sẽ **khử đi a33**
> bằng cách **trừ row 3 cho row 2** thành ra  [0 0 0 0]
>
>
>
> Xong. Ta có được matrix U, ở dạng row **echelon**.
>
>
>
> Có nghĩa là "**bậc thang**"

<br>

<a id="node-wp737iz"></a>

###### Example 1: echelon form — definition: rank equals number of pivots
<sub>Ví dụ 1: dạng bậc thang — định nghĩa: hạng bằng số pivot</sub>

<p align="center"><kbd><img src="assets/7uyaeggff2c.png" width="80%"></kbd></p>

> [!NOTE]
> Với **2 pivot**, gs nói tôi có **rank của A là
> bằng 2.**

<br>

<a id="node-dtict6d"></a>

###### Example 1: special solutions — equivalence of Ux = 0 and pivot vs free columns
<sub>Ví dụ 1: nghiệm đặc biệt — sự tương đương của Ux = 0 cùng cột pivot và cột tự do</sub>

<p align="center"><kbd><img src="assets/o6o22klb4n.png" width="80%"></kbd></p>

> [!NOTE]
> Chú ý **vì bên phải luôn là 0** nên khi ta elimination thì chỉ
> ghi bên trái thôi. Rồi, **vậy nullspace của A cũng là
> nullspace của U** vì **solution của Ax=0 cũng chính là
> solution của Ux=0** (cái này ko có gì phải confuse cả, vì
> quá trình elimination **ko thay đổi nghiệm của hệ phương
> trình**)
>
>
>
> Mình có thể hiểu thêm rằng, quá trình elimination cho ta
> EA = U Thế thì nếu x là solution của Ax=0 thì đương nhiên
> điều này suy ra EAx = 0 và suy ra luôn Ux=0 ⇒ x cũng là
> solution của Ux=0. Vậy nullspace của A cũng là nullspace
> của U
>
>
>
> Ta sẽ gọi col có pivot là **pivot column**, còn lại là **free
> column**

<br>

<a id="node-iw4p78u"></a>

###### Example 1: special solutions — computing first special solution
<sub>Ví dụ 1: nghiệm đặc biệt — tính nghiệm đặc biệt đầu tiên</sub>

<p align="center"><kbd><img src="assets/9ni28xdpi9g.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho biết **với free column, tôi có thể assign giá trị bất
> kì cho x tương ứng**, ở đây gs cho x2, x4 bằng 1, 0. Viết
> lại Ax = 0 ra (ở dạng hệ phương trình) dễ dàng tính ra x1, x3. 
>
>
>
> để có một solution đầu tiên x = [-2, 1, 0, 0]ᵀ
>
>
>
> **Để rồi ta có một vector khác 0 trong null-space.**
>
>
>
> Và đương nhiên scale nó với mọi scalar bất kì cũng được
> một solution, cũng được một vector thuộc nullspace.
>
>
>
>  → x = c * [-2, 1, 0, 0].T

**🔗 See also:** [Example 2: nullspace — counting pivots and free variables](#node-o9zdw8l)

<br>

<a id="node-ftx8eg7"></a>

###### Example 1: special solutions — computing second special solution and full nullspace
<sub>Ví dụ 1: nghiệm đặc biệt — tính nghiệm đặc biệt thứ hai và toàn bộ không gian null</sub>

<p align="center"><kbd><img src="assets/ppr6y1w7fz.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp theo để tìm một solution khác, gs **assign x2 = 0, x4
> = 1** (như đã nói **với các free col là col 2, col 4, có thể gán
> bất kì giá trị nào cho x** tương ứng, tức x2 và x4).
>
>
>
> Thế vào giải ra x1 = 2, x3 = 1. Và đương nhiên mọi multiple của
> solution này cũng là solution.
>
>
>
> **x = d * [2, 0, 1, 1]**
>
>
>
> Để rồi ta có **null-space của A** là mọi linear combination
> của  hai vector solution này:
>
>
>
> **x = c * [-2, 1, 0, 0]ᵀ + d * [2, 0, 1, 1**]
>
>
>
> Ở đây gs nói rằng đây là algorithm của gs, assign các x gắn
> với free column lần lượt là 0, 1 và solve các x kia.
>
>
>
> Gs gọi các **solution tìm được theo cách thức này là
> SPECIAL SOLUTION.**  Nhưng thật ra assign bao nhiêu đều
> được

<br>

<a id="node-xpxaf8g"></a>

###### Example 1: special solutions — theorem: number of free variables is n - r
<sub>Ví dụ 1: nghiệm đặc biệt — định lý: số biến tự do bằng n - r</sub>

<p align="center"><kbd><img src="assets/hmsgpxwtdb6.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, gs cho biết luật chơi sẽ là:  **SỐ SPECIAL SOLUTION
> LÀ SỐ FREE COLUMN**
>
>
>
> Nếu matrix (m, n) có **rank r**, thì **số pivot column là r**, thì
> **số free column sẽ là n-r**.
>
>
>
> Và như đã nói **MỌI LINEAR COMBINATION CỦA SPECIAL
> SOLUTION LÀM THÀNH NULL-SPACE**

**🔗 See also:** [Full column rank — trivial nullspace N(A) = {0}](./lecture_8_solving_ax_b_row_reduced_form_r.md#node-37ysmvr) · [Linear independence — relation to matrix rank and free columns](./lecture_9_independece_basis_and_dimension.md#node-suvoza3)

<br>

<a id="node-isp5jls"></a>

###### RREF and nullspace matrix — origin of zero rows from row dependence
<sub>RREF và ma trận nullspace — nguồn gốc hàng số không từ sự phụ thuộc hàng</sub>

<p align="center"><kbd><img src="assets/itif13hkbyd.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, gs cho rằng **tôi muốn clean nó hơn nữa**. Để nói
> qua **Reduced Row Echelon form**.
>
>
>
> Trước đó gs bảo ta nên **để ý cái zero row**. **Nó từ đâu
> ra?**
>
>
>
> → Nó là vì **row 3 = linear combination của row 1, 2** của
> matrix A và **quá trình elimination đã phát hiện ra và
> eliminate nó đi**

<br>

<a id="node-pzchlka"></a>

###### RREF and nullspace matrix — gauss-Jordan reduction to RREF
<sub>RREF và ma trận nullspace — phép khử Gauss-Jordan đưa về RREF</sub>

<p align="center"><kbd><img src="assets/2a5ctniim9e.png" width="80%"></kbd></p>

> [!NOTE]
> Để có dạng **REDUCE ROW ECHELON FORM**, ta
> **MUỐN CÁC VỊ TRÍ Ở TRÊN VÀ DƯỚI PIVOT ĐỀU
> BẰNG 0**. Vậy ta sẽ trừ row 1 cho row 2 để có điều này.
>
>
>
> Có thể tiếp tục clean hơn nữa: **CHO PIVOT BẰNG 1
> HẾT**. → Chia row 2 cho pivot

**🔗 See also:** [Example 2: RREF — reducing U to RREF matrix R](#node-r7qd5ov)

<br>

<a id="node-qcxzsyz"></a>

###### RREF and nullspace matrix — MATLAB command rref
<sub>RREF và ma trận nullspace — lệnh rref trong MATLAB</sub>

<p align="center"><kbd><img src="assets/haek0hfhloi.png" width="80%"></kbd></p>

> [!NOTE]
> Trong matlab, rref(A) sẽ cho
> ta matrix này của A

<br>

<a id="node-262tj7b"></a>

###### RREF and nullspace matrix — identity block and linear independence of pivots
<sub>RREF và ma trận nullspace — khối đơn vị và tính độc lập tuyến tính của pivot</sub>

<p align="center"><kbd><img src="assets/64xjyh5kc9u.png" width="80%"></kbd></p>

> [!NOTE]
> Gs yêu cầu ta chú ý là **có một Identity matrix trong các
> pivot row và column** (điều này sẽ cho ta thấy các row /
> column này độc lập nhau, vì không thể nhân row này  hay
> column này với số gì mà cho ra row kia / column kia được.
> Ví dụ số 1 của pivot column 1 ứng với số 0 của pivot
> column 2 thì **không có cách gì nhân column 2 với số nào
> để từ 0 cho ra 1 được**. Ngược lại số 0 ở vị trí thứ 2 của
> column 1 cũng không thể nhân với cái gì để ra số 1 ở vị trí
> thứ 2 của column 2 được. Do đó hai column này độc lập.
> Với row cũng tương tự.
>
>
>
> Còn **row cuối cùng bằng 0** cho ta biết **trong matrix A
> ban đầu**, r**ow 3 là linear combination của hai row kia**,
> nên nó đã **bị eliminate trong quá trình elimination**

<br>

<a id="node-vvgb5gf"></a>

###### RREF and nullspace matrix — equivalence of Ax = 0 and Rx = 0
<sub>RREF và ma trận nullspace — sự tương đương của Ax = 0 và Rx = 0</sub>

<p align="center"><kbd><img src="assets/dypxm3ce9br.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi quay lại lắp x vô dạng reduced row echelon form.
> Để có Rx=0. Gs nhấn mạnh phải hiểu rằng **solution
> của Ax=0,Ux=0 hay Rx=0 là như nhau**

<br>

<a id="node-e30sm7e"></a>

###### RREF and nullspace matrix — submatrices I and F inside special solutions
<sub>RREF và ma trận nullspace — các khối ma trận I và F trong nghiệm đặc biệt</sub>

<p align="center"><kbd><img src="assets/nseihmbcx7e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/thgv4xb1xv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bf5eafgreec.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là gs chỉ ra rằng các pivot row và col (đương nhiên
> ko kể cái row 3 = 0 coi như bỏ) tạo một identity matrix I.
> Các free row và col tạo matrex gs đặt là F
>
>
>
> Thế thì, nhìn vào **special solution** hồi nãy, ta thấy rõ mồn
> một rằng, **nó được tạo bởi các giá trị của I và F** (F
> ngược dấu, khúc này gs nói gì đó ko rõ)

<br>

<a id="node-wuiyewh"></a>

###### RREF and nullspace matrix — typical block form R = [I F]
<sub>RREF và ma trận nullspace — dạng khối điển hình R = [I F]</sub>

<p align="center"><kbd><img src="assets/2rg8qyqmt43.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là gs sẽ cho thấy **điều mới nói (rằng special
> solution đương nhiên phải chứa I và F, ko phải magic)**
> mà dĩ nhiên nó phải thế và ta sẽ chứng minh
>
>
>
> Gs cho biết một dạng typical của RREF có thể khái quát
> như vầy. Các **pivot row và col "xuất hiện" trước**,
> **sau đó là các free row và col**

<br>

<a id="node-1hhdal7"></a>

###### RREF and nullspace matrix — theorem: nullspace matrix N = [-F; I]
<sub>RREF và ma trận nullspace — định lý: ma trận nullspace N = [-F; I]</sub>

<p align="center"><kbd><img src="assets/4stquqnxiwc.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/d8vmj88tj3s.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói rằng với dạng typical này, tôi sẽ tìm mọi solution của Rx=0 "cùng một lúc" - tức là một dạng khái quát của solution luôn. Gs mới nói để làm vậy tôi sẽ tìm nullspace matrix của R là matrix N khiến RN = 0 trong đó column của N sẽ là special solution.
>
>
>
> Vậy thì để RN=0 thì N sẽ có dạng như vầy \[-F I \]ᵀ
>
>
>
> vì khi nhân vào ta sẽ có (cứ làm theo block):
>
>
>
> RN = -F \* \[I O\]ᵀ + I \* \[F O\]ᵀ (nhân matrix A với col b = linear combination của matrix A's col với coeff là các phần tử của b)
>
>
>
> = \[-FI -FO\]ᵀ + \[IF + IO\] = \[(-FI + IF) (O + O)\] = \[O O\]
>
>
>
> Và như vậy đã có thể c**hứng minh rằng special solution đương nhiên phải có dạng như hồi nãy** nói đó là bao gồm cột của I và cột của F. Ví dụ solution thứ 1 là \[1 0 -2 0\]ᵀ solution thứ 2 là \[0 1 2 -2\]ᵀ
>
>
>
> (Chú ý là đang xét **dạng điển hình**, thì **pivot cols/rows đứng trước free cols/rows**

<br>

<a id="node-naw056r"></a>

###### RREF and nullspace matrix — derivation of N from Rx = 0
<sub>RREF và ma trận nullspace — chứng minh công thức N từ phương trình Rx = 0</sub>

<p align="center"><kbd><img src="assets/91auzn85bjk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/fi60uyy4n6.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là vì sao lại có thể có matrix nullspace N là như
> vậy thì đơn giản thôi, ta triển khai Rx = 0. Với R là [I F] (cột
> và hàng của I rồi tới F).
>
>
>
> x = [xpivot, xfree] (xpivot kiểu như xpivot là variable ứng
> với các col của pivot matrix)
>
>
>
> Thì từ công thức này, bằng cách chọn xfree đặc biệt = I,
> thì ta có xpivot = -F. Để rồi ta có N.
>
>
>
> Nói chung là sự **giải thích** cho việc ta **có thể có một quy
> trình để tìm Special Solution** cũng như nullspace

<br>

<a id="node-6lrv2rd"></a>

###### Example 2: nullspace — inspecting column dependencies to predict rank
<sub>Ví dụ 2: không gian null — quan sát phụ thuộc cột để dự đoán hạng</sub>

<p align="center"><kbd><img src="assets/o2rfgaf5s8c.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy một ví dụ khác và đặt câu hỏi là ta có thể nhận xét gì
> về matrix A này. Cụ thể là **có bao nhiêu pivot variable**?
>
>
>
> Ta thấy col 3 = col 1 + col 2 nên ta **chỉ có 2 col
> independence**. Do đó **rank r=2**, đồng nghĩa ta sẽ **chỉ có 2
> pivot variable** ứng với hai independence column. Và
> **n-r=3-2=1 free columns** hay free variable
>
>
>
> Và quá trình **elimination sẽ làm rõ cho ta thấy** điều đó, cũng
> như là nó cũng sẽ **vạch trần các dependence rows**, **bằng
> cách biến chúng thành 0.**

<br>

<a id="node-g1o0dxb"></a>

###### Example 2: nullspace — elimination step 1: clearing column 1
<sub>Ví dụ 2: không gian null — bước khử 1: triệt tiêu cột 1</sub>

<p align="center"><kbd><img src="assets/dzyzygwfwqq.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ khác
>
>
>
> Bắt đầu elimination: 
>
>
>
> Trừ hàng 2 cho 2 × hàng 1. 
>
>
>
> Trừ hàng 3 cho 2* hàng 1. 
>
>
>
> Trừ hàng 4 cho 2 × hàng 1

<br>

<a id="node-pi0ldnh"></a>

###### Example 2: nullspace — elimination step 2: row exchange for zero pivot
<sub>Ví dụ 2: không gian null — bước khử 2: đổi hàng khi gặp pivot bằng không</sub>

<p align="center"><kbd><img src="assets/dmwafu23hz5.png" width="80%"></kbd></p>

> [!NOTE]
> Lúc này ta có vị trí pivot thứ 2 bằng 0, nhìn xuống dưới thấy 
> số 2 (khác 0) nên ta sẽ thực hiện **row exchange**. Đổi hàng 2
> cho hàng 3.

<br>

<a id="node-f68mo86"></a>

###### Example 2: nullspace — elimination step 3: clearing column 2
<sub>Ví dụ 2: không gian null — bước khử 3: triệt tiêu cột 2</sub>

<p align="center"><kbd><img src="assets/jaa4fipbdmf.png" width="80%"></kbd></p>

> [!NOTE]
> Thế là ta có 2 pivot hợp lệ. Tiếp ta sẽ trừ hàng 4
> cho 2 × hàng 2 để khử vị trí số 4.

<br>

<a id="node-xhtpxlk"></a>

###### Example 2: nullspace — obtaining upper echelon matrix U
<sub>Ví dụ 2: không gian null — thu được ma trận bậc thang trên U</sub>

<p align="center"><kbd><img src="assets/c4sntx52jm8.png" width="80%"></kbd></p>

> [!NOTE]
> Thế là ta đã có matrix U - mà mình nhớ là viết tắt của
> **Upper triangular matrix** (số khác 0 ở trên đường chéo)

**🔗 See also:** [2×2 LU factorization — definitions of L and U](./lecture_4_factorization_into_a_lu.md#node-lgkwott)

<br>

<a id="node-o9zdw8l"></a>

###### Example 2: nullspace — counting pivots and free variables
<sub>Ví dụ 2: không gian null — đếm số pivot và biến tự do</sub>

<p align="center"><kbd><img src="assets/58pi8cbw1h.png" width="80%"></kbd></p>

> [!NOTE]
> với col 3 thì vị trí pivot = 0, nhìn xuống dưới cũng 0, nên
> không làm gì được nữa. Vậy ta **có 2 pivot**. Đồng nghĩa
> **rank = 2**.
>
>
>
> Gs hỏi: Vậy nullspace thì sao, **có bao nhiêu special
> solution**?
>
>
>
> Thử trả lời: Vì có 3 col, mà 2 pivot cols tương đương với 2
> pivot variable x1 x2 và 1 free col tương  đương 1 free
> variable x3.
>
>
>
> Theo như hồi nãy thì ta sẽ set một giá trị tùy ý cho free
> variable rồi "thế vào lại" (back subtitution) tính ra pivot
> variable x1, x2.
>
>
>
> Có nghĩa là có 1 special solution ứng với 1 free columns

**🔗 See also:** [Example 1: special solutions — computing first special solution](#node-iw4p78u)

<br>

<a id="node-krqt7qd"></a>

###### Example 2: nullspace — setting free variable x3
<sub>Ví dụ 2: không gian null — thiết lập biến tự do x3</sub>

<p align="center"><kbd><img src="assets/h7omjqpotgs.png" width="80%"></kbd></p>

<br>

<a id="node-2hcturd"></a>

###### Example 2: nullspace — back-substitution and column interpretation of solution
<sub>Ví dụ 2: không gian null — phép thế ngược và ý nghĩa nghiệm qua cột</sub>

<p align="center"><kbd><img src="assets/ugaybljwnm.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs chọn x3 (free variable) = 1, thế vô hệ phương
> trình tính ra x2 = -1, x1 = -1. Vậy một solution tìm được
> là [-1 -1 1]ᵀ
>
>
>
> Và có thể nhận thấy solution tìm thấy sẽ **biểu thị sự
> phụ thuộc của col 3 với col 1 và col 2** khi  n**hìn nhận
> Ax theo column view là linear combination của các col
> của A với các coeff là giá trị của x**
>
>
>
> **-1** * col 1 **-1** * col 2 + **1** * col 3 = 0
>
>
>
> <→ **col 3 = col 1 + col 2**

**🔗 See also:** [Matrix multiplication — row view: vector times matrix](./lecture_2_elimination_with_matrices.md#node-596cn5u)

<br>

<a id="node-uipe2bj"></a>

###### Example 2: nullspace — geometric meaning: nullspace as a line in R³
<sub>Ví dụ 2: không gian null — Ý nghĩa hình học: không gian null là đường thẳng trong R³</sub>

<p align="center"><kbd><img src="assets/p61bo1z1qd.png" width="80%"></kbd></p>

> [!NOTE]
> Gs hỏi **vậy null space của A là g**ì.
>
>
>
> → Thử trả lời: Đó là **mọi linear combination của
> special solution** mà chỉ có 1 special solution nên
> (mọi linear combination của nó) là một line trong 3D
> space.

<br>

<a id="node-vpxmij3"></a>

###### Example 2: nullspace — summary: general algorithm for finding the nullspace
<sub>Ví dụ 2: không gian null — tóm tắt: thuật toán tổng quát để tìm không gian null</sub>

<p align="center"><kbd><img src="assets/y3g40wgpw1.png" width="80%"></kbd></p>

> [!NOTE]
> Chính xác: multiple với với C, bất kì (cũng chính là linear combination của vector x) ta sẽ có nullspace, là một line.
>
>
>
> Và gs cho biết khi gặp **câu hỏi tìm null space của matrix**, mình sẽ làm tương tự đó là
>
>
>
> i) elimination, để **xác định được pivot cols** và **free cols**.
>
>
>
> ii) sau đó **chọn giá trị tùy ý cho free variable** và **back substitution để tính ra pivot variable** → **Special solutions**
>
>
>
> iii) có được special solution rồi thì **mọi linear combination của chúng chính là nullspace.**
>
>
>
> ===
>
>
>
> ---
>
>
>
> Ngoài ra nói thêm, nếu hỏi **basis của null space** thì nó chính là **vector special solution**

<br>

<a id="node-r7qd5ov"></a>

###### Example 2: RREF — reducing U to RREF matrix R
<sub>Ví dụ 2: RREF — biến đổi U về ma trận RREF R</sub>

<p align="center"><kbd><img src="assets/iga6tb27eh.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp theo gs nói chúng ta sẽ làm tiếp, để đi đến dạng 
> REDUCED row echelone tức là tìm matrix R. 
>
>
>
> Như đã biết ở dạng Reduced Row Echelon thì mọi vị trí
> không phải pivot đều là 0 và pivot là 1. Nên ta sẽ:
>
>
>
> Trừ hàng 1 cho hàng 2, (để trong mỗi cột chỉ có pivot 
> là khác 0) và chia hàng 2 cho 1 để đưa các pivot thành 1

**🔗 See also:** [RREF and nullspace matrix — gauss-Jordan reduction to RREF](#node-pzchlka)

<br>

<a id="node-nkx5u2k"></a>

###### Example 2: RREF — identifying block matrices I and F
<sub>Ví dụ 2: RREF — xác định các khối ma trận I và F</sub>

<p align="center"><kbd><img src="assets/96wgz1b6lh5.png" width="80%"></kbd></p>

> [!NOTE]
> và một lần nữa ta thấy:
>
>
>
> Hai pivot cols tạo nên một Identity matrix I
>
>
>
> Còn free cols tạo nên một Free matrix F (chỉ có một
> free cols nên F chỉ có 1 cols)

<br>

<a id="node-cdcpg1u"></a>

###### Example 2: RREF — verifying special solution via N = [-F; I]
<sub>Ví dụ 2: RREF — kiểm chứng nghiệm đặc biệt qua công thức N = [-F; I]</sub>

<p align="center"><kbd><img src="assets/69d2659yp5d.png" width="80%"></kbd></p>

> [!NOTE]
> Và khi soi chiếu với công thức của null space mà ta đã
> cùng nhau chứng minh hồi nãy: N = [-F I]ᵀ
>
>
>
> Chứng minh lại: Rx=0, R = [I F], x =[xpivot xfree]
>
>
>
> Rx=I × xpivot + F × xfree = 0 ⇔ xpivot = -F × xfree
>
>
>
> Chọn xfree = I thì xpivot = -F. Nên special solution là [-F I]ᵀ
>
>
>
> Thì nhìn vào special solution x = [-1 -1 1] mới tìm được thì
> đúng là **special solution chính là khi ta cho free variable
> bằng dạng đặc biệt, = I (tức là 1)** thì các pivot variable sẽ
> chính là = -F = [-1, -1]
>
> **Nullspace matrix** là matrix mà **col chính là
> special solution**

<br>


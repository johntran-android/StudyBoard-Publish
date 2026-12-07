# Lecture 1: The Geometry Of Linear Equations

📊 **Progress:** `18` Notes | `20` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**18 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Hệ phương trình dạng ma trận](#node-7rolujn) |
| 2 | [Vẽ đường thẳng qua hai điểm](#node-ohwc2do) |
| 3 | [Giao điểm hai đường thẳng](#node-v9gsslu) |
| 4 | [Quan điểm hình ảnh cột](#node-2a7ry6h) |
| 5 | [Bài toán tổ hợp tuyến tính](#node-y5vhoqu) |
| 6 | [Tổ hợp tuyến tính vector](#node-158ugd2) |
| 7 | [Tổ hợp tuyến tính vector](#node-a52nsrr) |
| 8 | [Tổ hợp tạo thành mặt phẳng](#node-qvkntxf) |
| 9 | [Hệ 3 phương trình](#node-zhc8f3r) |
| 10 | [Mặt phẳng giải phương trình thứ hai](#node-oh2x0hz) |
| 11 | [Giao điểm ba mặt phẳng](#node-fall77a) |
| 12 | [Tổ hợp tuyến tính theo hình cột](#node-rapcmit) |
| 13 | [Vector b trùng vector cột](#node-2yb0qo0) |
| 14 | [Tính bao trùm của vector](#node-ysn3p6t) |
| 15 | [Ma trận A phủ không gian](#node-82d5i46) |
| 16 | [Ba vector đồng phẳng](#node-sli3re4) |
| 17 | [Hệ phương trình và độc lập tuyến tính](#node-waclvp3) |
| 18 | [Nhân ma trận-vector: 2 cách nhìn](#node-dzza0yp) |

---

<a id="node-ogsrfvl"></a>

<br>

<a id="node-73z7w08"></a>

<p align="center"><kbd><img src="assets/xa7v8wh8jg.png" width="80%"></kbd></p>

<br>

<a id="node-7rolujn"></a>

### Hệ phương trình dạng ma trận

<p align="center"><kbd><img src="assets/mavt4qf8wy.png" width="80%"></kbd></p>

> [!NOTE]
> gs đặt ra **equation system** như này, và **dạng matrix**
> của nó với **coefficient** matrix A, **variable vector x**

<br>

<a id="node-ohwc2do"></a>

#### Vẽ đường thẳng qua hai điểm

<p align="center"><kbd><img src="assets/oauyx47law.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp, gs **tìm tất cả các điểm giúp solve equation thứ 1**,
> tạo nên **đường thẳng 2x - y = 0**
>
>
>
> Đương nhiên ta **có thể tìm hai điểm đặc biệt** là **giao
> điểm của nó với hai trục** rồi **vẽ đường thẳng qua hai
> điểm đó**

<br>

<a id="node-v9gsslu"></a>

##### Giao điểm hai đường thẳng

<p align="center"><kbd><img src="assets/wpailtv1n2.png" width="80%"></kbd></p>

> [!NOTE]
> tương tự, gs **vẽ tập hợp các điểm thỏa 2nd equation**,
> chính là **đường thằng -x + 2y = 0**. Cho thấy nó giao
> với 1st line ở x = 1; y = 2
>
>
>
> Nãy giờ ở đây gs nói về **Row picture** kiểu như **góc
> nhìn về matrix theo các row.**  Dưới góc nhìn này, việc
> **solve equation system này là việc tìm ra bộ x,y giúp
> solve cả hai equation**, hay nói cách khác chính là:
>
>
>
> **Tìm ra điểm giao của hai linear line**

<br>

<a id="node-2a7ry6h"></a>

###### Quan điểm hình ảnh cột

<p align="center"><kbd><img src="assets/i4j2mlqpq2h.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói qua **Column picture**

<br>

<a id="node-y5vhoqu"></a>

###### Bài toán tổ hợp tuyến tính

<p align="center"><kbd><img src="assets/8vwpgwy4s0x.png" width="80%"></kbd></p>

> [!NOTE]
> và với bức tranh này, câu hỏi sẽ là **tìm ra một linear
> combination của hai vector cột để ra vector b**
>
>
>
> và **linear combination** là một trong những **fundamental
> concept của linear algebra**

<br>

<a id="node-158ugd2"></a>

###### Tổ hợp tuyến tính vector

<p align="center"><kbd><img src="assets/023ci5carlw8.png" width="80%"></kbd></p>

> [!NOTE]
> Gs vẽ hai **vector columns** ra, câu hỏi là combination
> của chúng như thế nào để ra b. Thế thì như ta đã biết
> x = 1, y = 2 ở trên.

<br>

<a id="node-a52nsrr"></a>

###### Tổ hợp tuyến tính vector

<p align="center"><kbd><img src="assets/a4lwosojoue.png" width="80%"></kbd></p>

> [!NOTE]
> Thành ra ta sẽ cộng **1 × col1 với 2 × col2**
>
>
>
> Hình ảnh sẽ là ta **đi theo hướng col1 một đoạn = 1 × col1** và
> **đi theo hướng col2 một đoạn = 2 × col2** sẽ **dẫn tới chính là
> vector b (0,3)**

<br>

<a id="node-qvkntxf"></a>

###### Tổ hợp tạo thành mặt phẳng

<p align="center"><kbd><img src="assets/vxvgdp78am.png" width="80%"></kbd></p>

> [!NOTE]
> Gs mở rộng ý tưởng ra, vậy thì **mọi possible
> combination** sẽ cho ta kết quả là gì → **Toàn bộ mặt
> phẳng**

<br>

<a id="node-zhc8f3r"></a>

###### Hệ 3 phương trình

<p align="center"><kbd><img src="assets/dj3kxmbn26m.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ khác equation
> system có 3 equation

<br>

<a id="node-oh2x0hz"></a>

###### Mặt phẳng giải phương trình thứ hai

<p align="center"><kbd><img src="assets/obsrjo4yu1s.png" width="80%"></kbd></p>

> [!NOTE]
> gs vẽ **tập hợp các điểm giúp solve equation thứ 2**, nó
> sẽ là **1 plane**

<br>

<a id="node-s4tqrc2"></a>

<p align="center"><kbd><img src="assets/bq6yyb847t.png" width="80%"></kbd></p>

<br>

<a id="node-fall77a"></a>

###### Giao điểm ba mặt phẳng

<p align="center"><kbd><img src="assets/h51zeznpih.png" width="80%"></kbd></p>

> [!NOTE]
> và **mỗi equation là một plane**, thế thì **giao
> của 3 plane** đó là **solution của equation system**

<br>

<a id="node-rapcmit"></a>

###### Tổ hợp tuyến tính theo hình cột

<p align="center"><kbd><img src="assets/pjcxczupf5d.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, ta sẽ giải theo "column picture", bài toán sẽ
> trở thành tìm linear combination của ba column vector để
> được vector b

<br>

<a id="node-2yb0qo0"></a>

###### Vector b trùng vector cột

<p align="center"><kbd><img src="assets/5nsnqudz8jv.png" width="80%"></kbd></p>

> [!NOTE]
> (với việc cố tình chọn equation system) thì dễ thấy 
> linear combination sẽ là
>
>
>
> 0 × col1 + 0 × col2 + 1 × col3
>
>
>
> Để rồi **vector b chính là trùng vector col3**

<br>

<a id="node-ysn3p6t"></a>

###### Tính bao trùm của vector

<p align="center"><kbd><img src="assets/t38x8jx7kec.png" width="80%"></kbd></p>

> [!NOTE]
> câu hỏi gs đặt ra là liệu ta **có thể solve equation system
> này với MỌI vector b ko**?
>
>
>
> Hay điều này **tương tự** như hỏi rằng:
>
>
>
> **Liệu với 3 vector col1,2,3,** **ta có thể cover mọi điểm
> trong không gian 3D** ko?

<br>

<a id="node-82d5i46"></a>

###### Ma trận A phủ không gian

<p align="center"><kbd><img src="assets/tm8rgfreibd.png" width="80%"></kbd></p>

> [!NOTE]
> Thì câu trả lời là **đối với matrix A** thì là "có".
>
>
>
> Và lí do là **bởi vì với A**, **3 col vector không cùng một
> plane**, nên luôn tìm ra được một linear combination
> giúp đi đến mọi điểm trong 3D space
>
>
>
> Trong trường hợp này ta có một **NON-SINGULAR /
> INVERTIBLE MATRIX**

<br>

<a id="node-sli3re4"></a>

###### Ba vector đồng phẳng

<p align="center"><kbd><img src="assets/e805txofrz.png" width="80%"></kbd></p>

> [!NOTE]
> Còn ở một trường hợp khác, giả sử ta có matrix A với
> **3 col vector nằm trong một plane**, mà điều này xảy
> ra **khi một col vector là combination của hai col kia**
> (vì như đã biết, **hai col kia sẽ cover một plane**, nên
> **nếu col thứ 3 nằm trong plane đó thì nó sẽ là một
> linear combination của hai col 1 và col 2**.
>
>
>
> **Khi đó 3 col vector chỉ cover được 1 plane** nên
> **mọi điểm b nằm ngoài plane này sẽ đều không
> reachable bằng 3 col vector** → không thể solve
> equasys với 3 vector này được

<br>

<a id="node-waclvp3"></a>

###### Hệ phương trình và độc lập tuyến tính

<p align="center"><kbd><img src="assets/kts45th1idf.png" width="80%"></kbd></p>

> [!NOTE]
> và hình dung dù thật ra cũng khó mà hình dung được là ta **có
> một equation system trong 9-dimensional space**. Tức **col
> vector có 9 component (unit)**. Thế thì với câu hỏi này, ta cũng
> sẽ có thể **lập luận tương tự**
>
>
>
> Đó là, **nếu ta có 9 col vector linear independent**, thì **mọi
> chuyện ok**: ta **có thể reach tới mọi điểm trong không gian 9D
> này bằng (một linear combination của) 9 col vector.**
>
>
>
> Nhưng **nếu rủi thay mà col #9 là y như col #8 (hay là một
> linear combination của 8 col kia)** thì kiểu như ta lại **gặp một
> 8D plane** trong **một 9D space**.
>
>
>
> Và **mọi điểm b ở ngoài cái 8D plane đó đều không thể
> reachable.**
>
>
>
> Ở đây gs bắt đầu nhắc tới việc **col #9 không add thêm
> information gì vào system**.

<br>

<a id="node-dzza0yp"></a>

###### Nhân ma trận-vector: 2 cách nhìn

<p align="center"><kbd><img src="assets/6bz2u9mqe7t.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói về cách **tính nhân matrix A và vector b**, thì thật ra
> có **2 cách**, và gs như nãy giờ cũng thấy **thích cách làm
> theo column**.
>
>
>
> **Với góc nhìn column** thì **Ax là một linear combination
> của các col vector của A**, mà **các coefficient quy định
> bởi x**
>
>
>
> Cách thứ 2 là **làm theo row**, và cơ bản là ta sẽ tính hai
> phép tính **dot product của x** **với hai row của A**
>
> Bài sau gs sẽ dùng phương pháp
> **Elimination** để **tìm solution của equasys**

<br>


# Lecture 8: Solving Ax = B: Row Reduced Form R

📊 **Progress:** `35` Notes | `37` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**35 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 35 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Solvability condition for Ax = b** · Điều kiện có nghiệm của hệ Ax = b |
| 1 | [Solvability of Ax = b — motivation](#node-8unweix)<br><sub>Tính giải được của Ax = b — động lực</sub> |
| 2 | [Solvability of Ax = b — solvability condition on b](#node-sd3c1e2)<br><sub>Tính giải được của Ax = b — điều kiện có nghiệm của b</sub> |
| 3 | [Solvability of Ax = b — augmented matrix A b](#node-66x1yvg)<br><sub>Tính giải được của Ax = b — ma trận mở rộng A b</sub> |
| 4 | [Solvability of Ax = b — elimination step 1](#node-ysv9ink)<br><sub>Tính giải được của Ax = b — phép khử bước 1</sub> |
| 5 | [Solvability of Ax = b — pivot columns and row of zeros](#node-raeeebj)<br><sub>Tính giải được của Ax = b — cột pivot và hàng số không</sub> |
| 6 | [Solvability of Ax = b — consistency condition verified](#node-094qe4a)<br><sub>Tính giải được của Ax = b — kiểm chứng điều kiện tương thích</sub> |
| 7 | [Solvability of Ax = b — numerical example for b](#node-949m5av)<br><sub>Tính giải được của Ax = b — ví dụ số cho b</sub> |
| 8 | [Solvability of Ax = b — general solvability rule](#node-52p1yud)<br><sub>Tính giải được của Ax = b — quy tắc tổng quát về tính giải được</sub> |
| | **Complete solution to Ax = b** · Nghiệm hoàn chỉnh của hệ Ax = b |
| 9 | [Complete solution — finding a particular solution x_p](#node-mqrqyr9)<br><sub>Nghiệm hoàn chỉnh — tìm một nghiệm riêng x_p</sub> |
| 10 | [Complete solution — computing x_p via back-substitution](#node-vh926d0)<br><sub>Nghiệm hoàn chỉnh — tính x_p bằng thế ngược</sub> |
| 11 | [Complete solution — definition of complete solution x_p + x_n](#node-9vdh965)<br><sub>Nghiệm hoàn chỉnh — định nghĩa nghiệm hoàn chỉnh x_p + x_n</sub> |
| 12 | [Complete solution — linearity proof for x_p + x_n](#node-f3zb5ut)<br><sub>Nghiệm hoàn chỉnh — chứng minh tính tuyến tính của x_p + x_n</sub> |
| 13 | [Complete solution — finding special solutions of nullspace](#node-2zircqy)<br><sub>Nghiệm hoàn chỉnh — tìm các nghiệm đặc biệt của nullspace</sub> |
| 14 | [Complete solution — complete solution formula](#node-scvtmo7)<br><sub>Nghiệm hoàn chỉnh — công thức nghiệm hoàn chỉnh</sub> |
| 15 | [Complete solution — non-scalability of particular solution](#node-xmqvmub)<br><sub>Nghiệm hoàn chỉnh — nghiệm riêng không thể nhân vô hướng</sub> |
| 16 | [Complete solution — scalability of nullspace solution](#node-786nqdg)<br><sub>Nghiệm hoàn chỉnh — nghiệm nullspace có thể nhân vô hướng</sub> |
| 17 | [Complete solution — geometry in R⁴](#node-998obru)<br><sub>Nghiệm hoàn chỉnh — hình học nghiệm trong R⁴</sub> |
| 18 | [Complete solution — shifted flat plane not a subspace](#node-zekg2z1)<br><sub>Nghiệm hoàn chỉnh — mặt phẳng tịnh tiến không là không gian con</sub> |
| | **Bounds on matrix rank r** · Giới hạn hạng ma trận r |
| 19 | [Rank bounds — relation between m, n, and rank r](#node-pmidnne)<br><sub>Giới hạn hạng — quan hệ giữa m, n và hạng r</sub> |
| 20 | [Rank bounds — inequality r ≤ m and r ≤ n](#node-3ytq3kz)<br><sub>Giới hạn hạng — bất đẳng thức r ≤ m và r ≤ n</sub> |
| | **Full column rank (r = n)** · Hạng cột đầy đủ (r = n) |
| 21 | [Full column rank — definition and absence of free variables](#node-tijjtka)<br><sub>Hạng cột đầy đủ — định nghĩa và không có biến tự do</sub> |
| 22 | [Full column rank — trivial nullspace N(A) = {0}](#node-37ysmvr)<br><sub>Hạng cột đầy đủ — nullspace tầm thường N(A) = {0}</sub> |
| 23 | [Full column rank — zero or one solution](#node-v6cs9bu)<br><sub>Hạng cột đầy đủ — không hoặc một nghiệm duy nhất</sub> |
| 24 | [Full column rank — reduced row echelon form I; 0](#node-e4hajzm)<br><sub>Hạng cột đầy đủ — dạng bậc thang rút gọn I; 0</sub> |
| 25 | [Full column rank — example and solvability condition](#node-w7e4lkq)<br><sub>Hạng cột đầy đủ — ví dụ và điều kiện có nghiệm</sub> |
| | **Full row rank (r = m)** · Hạng hàng đầy đủ (r = m) |
| 26 | [Full row rank — existence of solution for every b](#node-sl7h47a)<br><sub>Hạng hàng đầy đủ — luôn tồn tại nghiệm với mọi b</sub> |
| 27 | [Full row rank — number of free variables n - m](#node-dz08r51)<br><sub>Hạng hàng đầy đủ — số biến tự do n - m</sub> |
| 28 | [Full row rank — infinitely many solutions](#node-0gyei7q)<br><sub>Hạng hàng đầy đủ — vô số nghiệm</sub> |
| 29 | [Full row rank — example and pivot identification](#node-8xblyk9)<br><sub>Hạng hàng đầy đủ — ví dụ và xác định pivot</sub> |
| 30 | [Full row rank — reduced row echelon form I F](#node-3ekzie8)<br><sub>Hạng hàng đầy đủ — dạng bậc thang rút gọn I F</sub> |
| | **Full rank square matrix (r = m = n)** · Ma trận vuông đầy đủ hạng (r = m = n) |
| 31 | [Full rank square — invertibility and R = I](#node-i0hzrgh)<br><sub>Ma trận vuông đầy đủ hạng — tính khả nghịch và R = I</sub> |
| 32 | [Full rank square — nullspace contains only zero vector](#node-hft4gxj)<br><sub>Ma trận vuông đầy đủ hạng — nullspace chỉ chứa vector không</sub> |
| 33 | [Full rank square — unique solution for any b](#node-ckb838t)<br><sub>Ma trận vuông đầy đủ hạng — nghiệm duy nhất với mọi b</sub> |
| | **Summary of the four rank cases** · Tổng kết bốn trường hợp hạng ma trận |
| 34 | [Four rank cases — summary table of all four possibilities](#node-t0v2ovx)<br><sub>Bốn trường hợp hạng — bảng tóm tắt cả bốn khả năng</sub> |
| 35 | [Four rank cases — rank determines solution structure](#node-mk79kq7)<br><sub>Bốn trường hợp hạng — hạng quyết định cấu trúc nghiệm</sub> |

</details>

---

<a id="node-lqdrk5u"></a>

<br>

<a id="node-8unweix"></a>

## Solvability of Ax = b — motivation
<sub>Tính giải được của Ax = b — động lực</sub>

<p align="center"><kbd><img src="assets/rquicxstfad.png" width="80%"></kbd></p>

> [!NOTE]
> đây là lecture cuối mà ta sẽ finish việc giải một
> **linear equation system Ax = b**
>
>
>
> Để trả lời câu hỏi (như trong Ax=0 đã làm) là, nó **có
> solution không?** nếu có thì **nó là gì?**

<br>

<a id="node-sd3c1e2"></a>

### Solvability of Ax = b — solvability condition on b
<sub>Tính giải được của Ax = b — điều kiện có nghiệm của b</sub>

<p align="center"><kbd><img src="assets/wre1scoylj.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái gs nói, nhìn bên trái có thể thấy row 1 + row 2 =
> row 3
>
>
>
> Thế thì, ta có thể **đoán** được là, **muốn hệ phương
> trình có nghiệm** thì các giá trị của b **phải sao cho b1 +
> b2 phải bằng b3**. Tí nữa mình **sẽ** **xem elimination
> cho thấy điều đó**.
>
>
>
> Còn bây giờ, có thể hiểu được điều này là vì, **vì hàng 3
> không độc lập** nên như đã thấy ở những bài trước, **quá
> trình elimination sẽ biến nó thành [0 0 0].** 
>
>
>
> Và với Ax=b thì ở **vế bên phải cũng áp dụng các bước
> của quá trình elimination** như bên trái, nên **nếu b3
> không bằng b1 + b2** thì sau khi elimination ở equation
> thứ 3, **bên trái bằng 0 nhưng bên phải khác 0** →
> phương trình vô nghiệm

<br>

<a id="node-66x1yvg"></a>

#### Solvability of Ax = b — augmented matrix [A b]
<sub>Tính giải được của Ax = b — ma trận mở rộng [A b]</sub>

<p align="center"><kbd><img src="assets/ihef0542i5n.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ thực hiện quá trình elimination, và các bước này sẽ
> apply cho cả bên phải và trái. Do đó, ta sẽ **ghép cột b
> thành một cột của A** để có cái gọi là **Augmented matrix**
> [A b] và ta sẽ làm (elimination) trên nó.

<br>

<a id="node-ysv9ink"></a>

##### Solvability of Ax = b — elimination step 1
<sub>Tính giải được của Ax = b — phép khử bước 1</sub>

<p align="center"><kbd><img src="assets/g06tywc708h.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, bắt đầu quá trình elimination: Đầu tiên ta đã có pivot
> đầu tiên ok rồi, nên ta sẽ khử A21, A31 - những vị trí dưới
> pivot (quá trình elimination là tạo ra dạng Row Echelon=
> dạng bậc thang, trong đó bên dưới pivot = 0)
>
>
> −Khử A22: Trừ hàng 2 cho 2 × hàng 1 → [0 0 2 4 b2-2b1]−Khử A32: Trừ hàng 3 cho 3 × hàng 1 →[0 0 2 4 b3-3b1]

<br>

<a id="node-raeeebj"></a>

###### Solvability of Ax = b — pivot columns and row of zeros
<sub>Tính giải được của Ax = b — cột pivot và hàng số không</sub>

<p align="center"><kbd><img src="assets/74f39bwt8s.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nbw1jwd4arp.png" width="80%"></kbd></p>

> [!NOTE]
> vậy ta có **col 2 không có pivot**, nó là **free col**, col 3 có
> pivot là 2, nên nó là pivot column. Nếu có quên thì **pivot**
> là tuân theo rule sau:
>
>
> − Pivot (đương nhiên phải khác 0) của hàng dưới **luôn
> nằm  bên phải hàng trên.**
>
>
> − **Bên dưới pivot = 0**.
>
>
> − Ở dạng **Reduce** Row Echelon thì có thêm yêu cầu
> **chuyển  pivot = 1**, và **khử luôn các giá trị bên trên
> pivot** để trong pivot col **chỉ có pivot là khác 0**.
>
>
>
> Rồi, ta tiếp tục bước nữa, hủy A33 để finished col 3.
>
>
>
> Có thể thấy sau bước này, **row 4 đã bị set thành 0 hết.**

<br>

<a id="node-094qe4a"></a>

###### Solvability of Ax = b — consistency condition verified
<sub>Tính giải được của Ax = b — kiểm chứng điều kiện tương thích</sub>

<p align="center"><kbd><img src="assets/6jrie8568eh.png" width="80%"></kbd></p>

> [!NOTE]
> đến đây ta **xác nhận lại được nhận định ban đầu** về điều
> kiện của b n**ếu muốn equation system có solution:** đó là
> **b3 phải bằng b1 + b2**

<br>

<a id="node-949m5av"></a>

###### Solvability of Ax = b — numerical example for b
<sub>Tính giải được của Ax = b — ví dụ số cho b</sub>

<p align="center"><kbd><img src="assets/bx7h5l1m678.png" width="80%"></kbd></p>

> [!NOTE]
> Với nhận định này, **gs giả sử b là [1, 5, 6]**, (thế vào)
> để thấy **quá trình elimination** sẽ **biến phần bên phải
> thành [1 3 0]**

<br>

<a id="node-52p1yud"></a>

###### Solvability of Ax = b — general solvability rule
<sub>Tính giải được của Ax = b — quy tắc tổng quát về tính giải được</sub>

<p align="center"><kbd><img src="assets/8d0qqgi68k2.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta **có thể kết luận rằng**: **nếu có một linear
> combination giữa các row của A tạo ra kết qủa bằng
> 0-row** ... thì system equation chỉ khi có solution khi **cùng
> một linear combination đó của các component của b
> phải cho ra 0**
>
>
>
> Theo đó ta đã trả lời được câu hỏi đầu tiên - EquaSys
> có solution không?

<br>

<a id="node-mqrqyr9"></a>

###### Complete solution — finding a particular solution x_p
<sub>Nghiệm hoàn chỉnh — tìm một nghiệm riêng x_p</sub>

<p align="center"><kbd><img src="assets/q2rh6t90gol.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tiếp theo ta sẽ **tìm một quy trình để giải ra
> solution.** Đầu tiên gs nói trước rằng, ta có **4 variable**
> với **chỉ có 2 pivot** như vậy đồng nghĩa là **sẽ có vô số
> solution**.
>
>
>
> Vậy đầu tiên ta sẽ **tìm cách tìm một "particular"
> solution** bằng cách **cho các free variable bằng giá trị
> nào đó**, rồi **từ đó tìm pivot variable**. Vậy thì đơn giản
> nhất là **cho free variable = 0**. Hệ phương trình trở
> thành như vầy

<br>

<a id="node-vh926d0"></a>

###### Complete solution — computing x_p via back-substitution
<sub>Nghiệm hoàn chỉnh — tính x_p bằng thế ngược</sub>

<p align="center"><kbd><img src="assets/d46tuq8fjla.png" width="80%"></kbd></p>

> [!NOTE]
> **backsubstitution các free variable x2, x4 vào** giải ra x1,
> x3 và ta có **x_particular** (particular solution)
>
>
>
> Tuy nhiên, cái ta cần là **tìm ra mọi solution.**

<br>

<a id="node-9vdh965"></a>

###### Complete solution — definition of complete solution x_p + x_n
<sub>Nghiệm hoàn chỉnh — định nghĩa nghiệm hoàn chỉnh x_p + x_n</sub>

<p align="center"><kbd><img src="assets/i7x6znnodvq.png" width="80%"></kbd></p>

> [!NOTE]
> Để có toàn bộ solution (complete solution), gs đề nghị ta tìm
> **nullspace - như đã biết ở bài trước là tập hợp các vector x thỏa
> Ax = 0.**
>
>
>
> Khi đó, bằng cách **kết hợp x_particular với bất kì vector x_null
> nào thuộc nullspace**, ta **đều có thêm một solution**.
>
>
>
> Hay nói cách khác **x_particular + nullspace** sẽ là **tập hợp
> toàn bộ solution của Ax=b**

**🔗 See also:** [Quiz problem 3 — determining dimensions of matrix A](./lecture_13_quiz_review.md#node-k2tf2ug)

<br>

<a id="node-f3zb5ut"></a>

###### Complete solution — linearity proof for x_p + x_n
<sub>Nghiệm hoàn chỉnh — chứng minh tính tuyến tính của x_p + x_n</sub>

<p align="center"><kbd><img src="assets/wwplkx9cot.png" width="80%"></kbd></p>

> [!NOTE]
> Tại sao lại như vậy, tại sao một x trong nullspace cộng với
> x_particular cũng sẽ là một solution của Ax=b Để rồi dẫn
> đến nếu ta lấy mọi vector trong nullspace cộng với một
> x_particular thì ta sẽ được toàn bộ  solution của Ax = b?
>
>
>
> Thế thì gọi x_p là x_particular, ta có Ax_p = b
>
>
>
> và gọi x_null là vector trong nullspace của A, tức là ta có 
> Ax_null = 0
>
>
>
> Vậy cộng hai vế của hai equation lại ta có:
>
>
>
> Ax_p + Ax_null = b + 0 ⇔
>
>
>
> A(x_p + x_null) = b 
>
>
>
> Và điều này có nghĩa là (x_p + x_null) cũng là solution của
> Ax = b

<br>

<a id="node-2zircqy"></a>

###### Complete solution — finding special solutions of nullspace
<sub>Nghiệm hoàn chỉnh — tìm các nghiệm đặc biệt của nullspace</sub>

<p align="center"><kbd><img src="assets/o4x5k7op1z.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/7e03gfrybjw.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì để tìm nullspace thì ta đã biết ở bài trước, nó **chính
> là mọi linear combination của các special solutions.**
>
>
>
> Special solutions là cái mà ta có khi cho free variable các 
> giá trị 1,0, và 0,1. Nên **đầu tiên ta sẽ tìm special solution**

<br>

<a id="node-scvtmo7"></a>

###### Complete solution — complete solution formula
<sub>Nghiệm hoàn chỉnh — công thức nghiệm hoàn chỉnh</sub>

<p align="center"><kbd><img src="assets/cqt5rstwdbn.png" width="80%"></kbd></p>

> [!NOTE]
> và như vậy ta có **complete solution**

<br>

<a id="node-xmqvmub"></a>

###### Complete solution — non-scalability of particular solution
<sub>Nghiệm hoàn chỉnh — nghiệm riêng không thể nhân vô hướng</sub>

<p align="center"><kbd><img src="assets/35g24us1vnk.png" width="80%"></kbd></p>

> [!NOTE]
> Thầy hỏi là có thể nhân một constant vào x_particular
> không (tương tự như c với d của các special solution)?
>
>
>
> Thử trả lời: Không, vì **tuy Ax=b thì A × constant *x chưa chắc
> bằng b**, nên **scale của x không phải là solution mới của
> Ax=b**

<br>

<a id="node-786nqdg"></a>

###### Complete solution — scalability of nullspace solution
<sub>Nghiệm hoàn chỉnh — nghiệm nullspace có thể nhân vô hướng</sub>

<p align="center"><kbd><img src="assets/ghioflqpbu.png" width="80%"></kbd></p>

> [!NOTE]
> Đúng rồi, vì x_particular là solution của Ax = b, scale
> xp thì nó không còn là solution. **Nhưng scale x_null
> thì nó vẫn là solution của Ax = 0**, tức nó vẫn là thuộc
> nullspace

<br>

<a id="node-998obru"></a>

###### Complete solution — geometry in R⁴
<sub>Nghiệm hoàn chỉnh — hình học nghiệm trong R⁴</sub>

<p align="center"><kbd><img src="assets/wpngvujfvfa.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp gs nói chúng ta hãy **plot mọi solution** ra xem nó là cái
> gì, **nó có phải là một subspace không?**
>
>
>
> Thì đầu tiên là ta đang trong R4 (vì có 4 variable x1,x2,x3,
> x4)

<br>

<a id="node-zekg2z1"></a>

###### Complete solution — shifted flat plane not a subspace
<sub>Nghiệm hoàn chỉnh — mặt phẳng tịnh tiến không là không gian con</sub>

<p align="center"><kbd><img src="assets/nu5hjt7vn1d.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, thế thì như đã thấy tập hợp solution (**complete
> solution**) bao gồm **mọi vector trong nullspace** cộng với
> vector **x_particular.**
>
>
>
> Mà **mọi vector trong null-space** là mọi linear combination
> của hai vector special solution - thì nó **tạo thành một 2D
> plane trong không gian 4D**.
>
>
>
> Thành ra tập hợp mọi nghiệm sẽ là: vector (tức điểm) x_p + một vector bất kì của cái 2D plane của nullspace, thì sẽ
> thành ra là một **CÁI 2D PLANE CÓ ĐI QUA X_P:** Nói rõ
> hơn là, nullspace (mọi linear combination của special solution)
> là một 2D plane (đương nhiên có đi qua O) và x_p là một điểm
> nằm đâu đó (ngoài nullspace). Thế thì khi lấy mọi vector trong 
> nullspace plane + x_p ta sẽ được một plane khác, có đi qua 
> x_p nhưng không đi qua 0.
>
>
>
> V**à cái 2D plane này không phải là subspace**, vì nó
> **không đi qua gốc O**, mà như đã biết subspace thì phải đi
> qua gốc O

<br>

<a id="node-pmidnne"></a>

###### Rank bounds — relation between m, n, and rank r
<sub>Giới hạn hạng — quan hệ giữa m, n và hạng r</sub>

<p align="center"><kbd><img src="assets/5bd7mjm7n28.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế là ta đã có algorithm để **tìm mọi solution của
> Ax=b:** **Tìm particular solution**, rồi **tìm nullspace** bằng
> cách tìm **special solution** của để rồi tạo nên **complete** 
> solution:
>
> **x = x_particular + nullspace** (=linear combination của
> special solution)
>
>
>
> Tiếp gs đề nghị ta nghĩ rộng hơn, với matrix m,n có rank
> r, với định nghĩa hiện tại của rank là số pivot. thì gs đặt câu
> hỏi là **m, n quan hệ với rank r như thế nào?**

<br>

<a id="node-3ytq3kz"></a>

###### Rank bounds — inequality r ≤ m and r ≤ n
<sub>Giới hạn hạng — bất đẳng thức r ≤ m và r ≤ n</sub>

<p align="center"><kbd><img src="assets/ncgwh4md4pg.png" width="80%"></kbd></p>

> [!NOTE]
> nhớ lại rằng **nếu mọi chuyện đều tốt** thì ta sẽ có **mỗi hàng
> một pivot**, vậy **số pivot không thể lớn hơn số hàng**.
>
>
>
> Tương tự, **mỗi cột cùng lắm có một pivot** nên **số pivot cũng
> không thể lớn hơn số cột**.
>
>
>
> Vậy **r <= m**, và **r <= n**
>
>
>
> Vậy ở đây có thể thấy với một matrix m,n thì rank của nó
> có g**iá trị tối đa là cái nhỏ hơn trong hai cái m, n**
>
>
>
> Ví dụ matrix cao ốm 3x2 thì rank chỉ có thể bằng 2 trở xuống
> vì với 2 cột thì tối đa chỉ có 2 pivot

<br>

<a id="node-tijjtka"></a>

###### Full column rank — definition and absence of free variables
<sub>Hạng cột đầy đủ — định nghĩa và không có biến tự do</sub>

<p align="center"><kbd><img src="assets/7y95dww2ujq.png" width="80%"></kbd></p>

> [!NOTE]
> Thầy nói giờ ta sẽ quan tâm đến **FULL RANK**, thế thì
> rõ ràng, **rank có maximum là thằng nhỏ nhất trong  m và
> n**. Ví dụ nếu 3 hàng 2 cột thì rank sẽ maximum là bằng
> 2.
>
>
>
> Vậy thầy đặt câu hỏi là **giả sử r = n** (tức rank = số cột)
> thì ta **có thể kết luận gì với Nullspace?**
>
>
>
> ⇒ Thử trả lời: r = n tức bằng số cột, có nghĩa là ta có
> trạng thái **mọi column đều là pivot column**, hay, ta có
> **n pivot** và **ko có free variable nào.**

<br>

<a id="node-37ysmvr"></a>

###### Full column rank — trivial nullspace N(A) = {0}
<sub>Hạng cột đầy đủ — nullspace tầm thường N(A) = {0}</sub>

<p align="center"><kbd><img src="assets/4irp0sazdju.png" width="80%"></kbd></p>

> [!NOTE]
> và vì **không có free variable nào**, mà ta đã được biết khi 
> tìm nullspace, ta sẽ xác định free column và pivot column
> để rồi với free variable, ta mới chọn giá trị tùy ý cho nó
> và thế vào lại (back-substitution) tính ra pivot variable, để
> thành ra special solution. 
>
>
>
> Và **SỐ SPECIAL SOLUTION CHÍNH LÀ SỐ FREE COLUMN** 
> (Theo đường dẫn), vậy suy ra trong trường hợp này ta **ko
> có special solution nào**, đương nhiên cũng không có linear
> combination nào của special solution. Dẫn đến **nullspace chỉ
> tồn tại vector 0** 
>
>
>
> (Nó **ít nhất cũng có vector 0** vì **nullspace là subspace**, là một
> vector space, nên nó **phải ít nhất cũng chứa origin = vector 0**)

**🔗 See also:** [Example 1: special solutions — theorem: number of free variables is n - r](./lecture_7_solving_ax_0_pivot_variables_special_solutions.md#node-xpxaf8g)

<br>

<a id="node-v6cs9bu"></a>

###### Full column rank — zero or one solution
<sub>Hạng cột đầy đủ — không hoặc một nghiệm duy nhất</sub>

<p align="center"><kbd><img src="assets/6dx9kzx87qr.png" width="80%"></kbd></p>

> [!NOTE]
> Và hệ quả là đối với Ax = b, như đã biết, complete solution
> là bao gồm x_particular solution + nullspace, mà nullspace
> = 0 rồi, thành ra **complete solution của Ax=b chỉ còn là
> x_particular nếu có**. Còn nếu x_particular không có luôn thì
> Ax=b vô nghiệm
>
>
>
> Vậy Ax=b có thể VÔ NGHIỆM nếu x_particular không tồn tại
> hoặc CÓ MỘT NGHIỆM là x_particular nếu nó tồn tại.

<br>

<a id="node-e4hajzm"></a>

###### Full column rank — reduced row echelon form [I; 0]
<sub>Hạng cột đầy đủ — dạng bậc thang rút gọn [I; 0]</sub>

<p align="center"><kbd><img src="assets/sxojcyh0uzn.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ của một **full column rank.** matrix A này có
> 2 independent columns, (hai vector này sẽ chỉa ra hai
> hướng khác nhau), rank của nó sẽ = số Independence
> columns = 2.
>
>
>
> Và thầy nói khi ta dùng elimination đưa nó về Reduced
> RowEchelon Form thì nó sẽ có dạng như vầy: hai hàng
> đầu tạo một Identity matrix, hai hàng dưới sẽ tạo Free
> matrix chỉ toàn số 0

<br>

<a id="node-w7e4lkq"></a>

###### Full column rank — example and solvability condition
<sub>Hạng cột đầy đủ — ví dụ và điều kiện có nghiệm</sub>

<p align="center"><kbd><img src="assets/jn0d6plouh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi như vậy đây là ví dụ của một full column rank ta sẽ có
> nullspace = 0:
>
>
>
> Thật vậy, ta có hai linear independent columns, nên không có
> cách nào ngoại trừ hai coefficient đều bằng 0 để tạo linear
> combination của hai vector column thành 0.
>
>
>
> Còn nếu xét Ax=b, thì có phải là nó sẽ luôn có solution
> không?
>
>
>
> Không, như đã nói nó sẽ nhiều nhất là chỉ có một solution,
> nếu x_particular tồn tại, đó là khi b là một linear combination
> của columns. Ví dụ b là 1*[col 1] + 1*[col 2] thì Ax=b sẽ chỉ
> có một solution là [1 1].
>
> Full Column Rank: Ax=b chỉ có 1 solution nếu b là linear
> combination của A's columns

<br>

<a id="node-sl7h47a"></a>

###### Full row rank — existence of solution for every b
<sub>Hạng hàng đầy đủ — luôn tồn tại nghiệm với mọi b</sub>

<p align="center"><kbd><img src="assets/zc3ts98ps5.png" width="80%"></kbd></p>

> [!NOTE]
> Qua trường hợp **Full Row Rank** tức **r = m**. Có nghĩa **mỗi row
> đều có một pivot**. Thầy hỏi là xét điều kiện có nghiệm của
> Ax = b sẽ như thế nào?
>
>
>
> → Mỗi hàng đều có một pivot, nên quá trình elimination sẽ
> **không biến hàng nào thành 0 hết**. Nhớ lại câu chuyện hồi
> nãy, nếu elimination biến một hàng thành 0, thì muốn  Ax=b
> có solution thì phải yêu cầu là cũng các bước elimination đó
> biến phần tử tương ứng của vector b thành 0. (Nếu không
> thỏa điều kiện này đương nhiên ta sẽ có một equation của
> Ux=0 có dạng {0 ..0} = {khác 0} → không thể solve được →
> equation system vô nghiệm)
>
>
>
> Mà **nguyên nhân gốc rễ** **một hàng bị eliminate thành 0** là do
> **nó bị phụ thuộc tuyến tính** với các hàng khác, thành ra
> muốn thỏa điều kiện trên thì phần tử tương ứng với hàng bị
> set thành 0 cũng phải phụ thuộc tuyến tính với các phần tử
> khác.
>
>
>
> Vậy quay lại đây, nếu elimination không tạo ra hàng 0 nào
> thì đồng nghĩa cũng k**hông có yêu cầu nào với b** ⇒ Luôn
> có solution với mọi b
>
> Full Row Rank: Ax=b luôn có solutions với mọi b

<br>

<a id="node-dz08r51"></a>

###### Full row rank — number of free variables n - m
<sub>Hạng hàng đầy đủ — số biến tự do n - m</sub>

<p align="center"><kbd><img src="assets/2o15jso650w.png" width="80%"></kbd></p>

> [!NOTE]
> Thầy: Có bao nhiêu free variable?
>
>
>
> → Mọi hàng đều có pivot, mà ở đây đương nhiên m <= n,
> nên số pivot = m, số free variable sẽ là n - r = n - m

<br>

<a id="node-0gyei7q"></a>

###### Full row rank — infinitely many solutions
<sub>Hạng hàng đầy đủ — vô số nghiệm</sub>

<p align="center"><kbd><img src="assets/5udvh6q8ckm.png" width="80%"></kbd></p>

> [!NOTE]
> Đúng vậy, ta có n-r = n-m free variable (vì đang xét Full
> Row Rank r = m)
>
>
>
> Và ta hiểu rằng như vậy thì sẽ tồn tại special solution (tìm
> bằng cách cho free variable các giá trị 1, 0 và gắn vào tìm
> pivot variable). Thì chúng cũng tạo nên basis của nullspace
> hay có thể kết luận nullspace có dim lớn hơn 0, hay, tồn tại
> non zero vector trong nullspace.
>
>
>
> Vậy khi xét complete solution của Ax=b thì như ta biết sẽ là
> x_complete = x_particular (vốn đã kết luận luôn tồn tại với
> mọi b khi A full row rank) + x_null. Và x_null thì có vô số
> (mọi linear combination của special solution / cũng là basis
> tạo nên một line). Do đó nếu A Full Row Rank thì Ax=b có
> vô số solution
>
> Do đó nếu A Full Row Rank thì
> Ax=b có vô số solution

<br>

<a id="node-8xblyk9"></a>

###### Full row rank — example and pivot identification
<sub>Hạng hàng đầy đủ — ví dụ và xác định pivot</sub>

<p align="center"><kbd><img src="assets/iaerxaod9zh.png" width="80%"></kbd></p>

> [!NOTE]
> Thầy lấy ví dụ của một full row rank, dùng luôn
> transpose của matrix full column rank hồi nãy. Gs hỏi:
> rank bằng mấy? Và col nào là pivot?
>
>
>
> → Thử trả lời: Rank bằng 2, vì thầy đang ví dụ của
> full row rank, mà matrix này chỉ có 2 row, nên nhiều
> nhất là rank chỉ có thể bằng 2 thôi (again, vì sao - vì
> mỗi row chỉ có thể có một pivot, nên 2 row chỉ có thể
> có 2 pivot là maximum rồi)
>
>
>
> Cột 1 và 2 là pivot: Có thể nhẩm: cột một có A11 khác
> không thì đương nhiên là một pivot rồi.
> Nếu làm elimination, thì trừ hàng 2 cho 3 × hàng 1 để
> khử A21, khi đó A22 sẽ thành (1-3 × 2) = -5, là giá trị
> khác không nên đây sẽ là pivot thứ 2. Vậy cột 1 và 2
> là hai pivot.

<br>

<a id="node-3ekzie8"></a>

###### Full row rank — reduced row echelon form [I F]
<sub>Hạng hàng đầy đủ — dạng bậc thang rút gọn [I F]</sub>

<p align="center"><kbd><img src="assets/3uakp5ysrui.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Đúng vâỵ, nếu ta elimination và đưa nó về RREF thì 
> Ta sẽ thấy nó có dạng mà như thầy nói lúc trước - dạng 
> điển hình [I F]. Phần đầu (pivot cols) tạo thành một Identity
> matrix và phần sau các (free cols) tạo thành Free matrix

<br>

<a id="node-i0hzrgh"></a>

###### Full rank square — invertibility and R = I
<sub>Ma trận vuông đầy đủ hạng — tính khả nghịch và R = I</sub>

<p align="center"><kbd><img src="assets/iwwqi7v51cc.png" width="80%"></kbd></p>

> [!NOTE]
> Và case cuối cùng là r=m=n. Gs gọi nó là **FULL RANK.**
>
>
>
> Nó sẽ là square matrix (dĩ nhiên) và gs nói nó sẽ **INVERTIBLE**.
>
>
>
> R sẽ là gì?
>
>
>
> Thử trả lời: Identity matrix, vậy A sau khi elimination sẽ thành I. Và vì 
> mình biết elimination apply với A chính là nhân A với matrix E
> thể hiện các bước elimination. Vậy EA = I. Điều này chứng tỏ
> E chính là A⁻¹, đồng nghĩa A là **INVERTIBLE** MATRIX

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và xuất sắc; bạn đã tự suy luận đúng dạng của ma trận $R$ là $I$ và liên hệ chuẩn xác phép khử Gauss-Jordan với ma trận nghịch đảo $EA = I$.
>
> **✓ Strengths**
> - Xác định chính xác dạng rút gọn bậc thang $R$ của ma trận vuông có hạng đầy đủ ($r=m=n$) là ma trận đơn vị $I$.
> - Kết nối rất tốt giữa các phép biến đổi hàng sơ cấp (biểu diễn qua ma trận $E$) với định nghĩa ma trận nghịch đảo $EA = I \implies E = A^{-1}$.
>
> **💡 Deeper notes**
> - Ma trận $E$ ở đây thực chất là tích của một chuỗi các ma trận sơ cấp $E_k \dots E_2 E_1$ biểu diễn toàn bộ các bước khử (phương pháp Gauss-Jordan).
> - Đối với ma trận vuông hữu hạn chiều, sự tồn tại của nghịch đảo trái ($EA = I$) tự động đảm bảo nó cũng là nghịch đảo phải ($AE = I$).

**🔗 See also:** [Basis — invertible square matrix criterion](./lecture_9_independece_basis_and_dimension.md#node-ojpu0lh)

<br>

<a id="node-hft4gxj"></a>

###### Full rank square — nullspace contains only zero vector
<sub>Ma trận vuông đầy đủ hạng — nullspace chỉ chứa vector không</sub>

<p align="center"><kbd><img src="assets/2durvakc2pm.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: NullSpace của A là gì?
>
>
>
> Thử trả lời: Cũng giống như trường hợp Full Cols Rank, **các cols
> đều linear independent**, nên **linear combination duy
> nhất của các cols vector trở thành 0** **chỉ có thể khi các
> coeff = 0**.
>
>
>
> Vậy Ax=0 chỉ có một solution duy nhất đó là [0 0]ᵀ, cho
> nên **nullspace của A chỉ chứa zero vector**
>
>
>
> GS: Correct.

<br>

<a id="node-ckb838t"></a>

###### Full rank square — unique solution for any b
<sub>Ma trận vuông đầy đủ hạng — nghiệm duy nhất với mọi b</sub>

<p align="center"><kbd><img src="assets/fb2cif5bn6p.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Điều kiện nào để solve Ax=b?
>
>
>
> Thử trả lời: Tương tự, vì A là matrix Full Rank, mọi row của nó đều
> linear independent, nên q**uá trình elimination không tạo 
> thành zero row nào**. 
>
>
>
> Do đó, **b cũng không cần phải có điều kiện gì**, hệ phương
> trình luôn có nghiệm với mọi b. Và nó **luôn chỉ có 1 solution
> duy nhất với mọi b.**
>
>
>
> Hoặc lập luận kiểu khác là vì mọi columns đều independent,
> và chúnng là các vector trong Rm (m=n=r). Nên ta có đủ n (=m)
> vector độc lập trong Rᵐ. Do đó **CHÚNG SPAN TOÀN BỘ
> Rm** (cũng là Rn). Nên b (là vector trong Rm) dù có ở đâu (có giá
> trị bao nhiêu) thì **CŨNG LUÔN NẰM TRONG COLUMN SPACE 
> NÊN Ax=b LUÔN CÓ SOLUTION**. 
>
>
>
> Còn vì Nullspace chỉ chứa zero, nên không có trường hợp vô số
> nghiệm.

<br>

<a id="node-t0v2ovx"></a>

###### Four rank cases — summary table of all four possibilities
<sub>Bốn trường hợp hạng — bảng tóm tắt cả bốn khả năng</sub>

<p align="center"><kbd><img src="assets/wt0ev3m21in.png" width="80%"></kbd></p>

> [!NOTE]
> Tóm lại:
>
>
>
> r=m=n: **FULL RANK**, R = I, và ta sẽ có **chính xác 1 solution với mọi b**.
>
>
>
> r=n<m: **FULL COLUMNS RANK**, matrix gầy, cao. R = [I O]ᵀ (thông cảm, note
> không ghi được thành cột nên đành ghi là [I O]ᵀ nhé)
>
>
>
> Vì elimination tạo các zero row ở dưới (cái chữ O ở trong R =[I O]ᵀ đó)
> nên **b phải có điều kiện nào đó** đã nói hồi nãy **thì hệ mới có nghiệm**. Vậy
> case này có **0 solution hoặc 1 solution** (nếu tồn tại x_particular). Không có
> dependent columns nên **không có free columns** / special solution / non-zero 
> vector  trong nullspace nên nếu có x_particular thì nó cũng là nghiệm duy nhất 
> chứ không có vụ kết hợp với x_null để ra vô số nghiệm.
>
>
>
> r=m<n: **FULL ROWS RANK**, matrix mập lùn, R =[I F] (khúc này gs nói thật
> ra không phải lúc nào các pivot cols cũng xếp ở trước các free cols, nên
> ghi R =[I F] không hẳn là đúng, mà I và F có thể đan xen nhau.
>
>
>
> Và vì r=m<n, nên **luôn có các free variable** (số pivot = r, số free variable
> sẽ là n-r, mà r < n nên r-n lớn hơn 0). Dẫn đến có thể chọn tùy ý
> free variable để thế vào tính ra pivot var. Nên có non-zero vector trong 
> nullspace cũng đồng nghĩa có vô số x_null (nên nhớ dù chỉ có một vector
> trong basis của nullspace thì có có vô số combination của nó để có các
> x_null, tạo thành nullspace là một line) 
>
>
>
> Còn xét Ax=b thì vì mọi row đều độc lập nên eliminate không cho ra row nào
> bằng 0 dẫn đến b có như thế nào thì vẫn luôn solve được. Nên luôn có solution.
> Hay giải thích cách khác là vì full row rank nên các column độc lập (có m=r cái)
> sẽ span toàn bộ Rm (m hàng, nên column là vector trong Rm). Dẫn đến b (cũng
> là Rm vector) ở đâu thì cũng luôn nằm trong C(A)
>
>
>
> Cho nên ở trường hợp này có **VÔ SỐ SOLUTION**
>
>
>
> Cuối cùng là r<m, r<n: Không full rank, R sẽ có dạng trong hình [[I F], [0 0]]
> nên có thể VÔ NGHIỆM (nếu b không tạo thành các hàng bằng 0 tương
> ứng với với các hàng bằng 0 của R khi apply elimination) còn nếu b thỏa
> điều kiện này thì ta có VÔ SỐ NGHIỆM do có thể chọn tùy ý các free var
> để thế vào tính pivot var.

<br>

<a id="node-mk79kq7"></a>

###### Four rank cases — rank determines solution structure
<sub>Bốn trường hợp hạng — hạng quyết định cấu trúc nghiệm</sub>

<p align="center"><kbd><img src="assets/6oq37ss895h.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Cái bảng này summarize bài học, và câu này
> summarize: Rank của matrix sẽ cho ta biết mọi thứ về
> solution

<br>


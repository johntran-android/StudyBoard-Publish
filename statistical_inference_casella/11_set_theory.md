# 1.1 Set Theory

📊 **Progress:** `6` Notes | `9` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**6 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Definition 1.1.1 — Sample space** · Định nghĩa 1.1.1 — Không gian mẫu |
| 1 | [Definition 1.1.1 — definition and examples](#node-sa4wls9)<br><sub>Định nghĩa 1.1.1 — định nghĩa và ví dụ</sub> |
| | **Definition 1.1.2 — Event** · Định nghĩa 1.1.2 — Biến cố |
| 2 | [Definition 1.1.2 — definition and subset properties](#node-2pf0neq)<br><sub>Định nghĩa 1.1.2 — định nghĩa và tính chất tập con</sub> |
| | **Example 1.1.3 — Operations on events** · Ví dụ 1.1.3 — Phép toán trên biến cố |
| 3 | [Example 1.1.3 — card suit experiment](#node-x8iv2mk)<br><sub>Ví dụ 1.1.3 — phép thử rút lá bài theo chất</sub> |
| | **Theorem 1.1.4 — Properties of set operations** · Định lý 1.1.4 — Tính chất của phép toán tập hợp |
| 4 | [Theorem 1.1.4 — proof of distributive law](#node-hoxwyxs)<br><sub>Định lý 1.1.4 — chứng minh luật phân phối</sub> |
| | **Infinite set operations** · Phép toán trên họ tập hợp vô hạn |
| 5 | [Infinite operations — extension to infinite collections](#node-wa0salz)<br><sub>Phép toán vô hạn — mở rộng cho họ tập hợp vô hạn</sub> |
| | **Definition 1.1.5 — Disjoint sets and partition** · Định nghĩa 1.1.5 — Tập rời nhau và phân hoạch |
| 6 | [Definition 1.1.5 — disjoint events and partition](#node-c55r2gt)<br><sub>Định nghĩa 1.1.5 — biến cố rời nhau và phân hoạch</sub> |

---

<a id="node-z8607xs"></a>

<br>

<a id="node-sa4wls9"></a>

## Definition 1.1.1 — definition and examples
<sub>Định nghĩa 1.1.1 — định nghĩa và ví dụ</sub>

<p align="center"><kbd><img src="assets/hnbu0m39xm.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ldcksffo5f.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là review về khái niệm **sample space**: Chứa **mọi possible outcome
> của một experiment**.
>
>
>
> Có thể là **{Head, Tail}** khi ném đồng xu. Hoặc tập **mọi số nguyên từ 200
> đến 800 khi random sampling điểm SAT** của sinh viên. Hoặc **mọi giá trị
> thực dương** đối với thử nghiệm là đo thời gian phản ứng của stimulus.
>
>
>
> Có thể chia làm **Countable** nếu sample space finite và measurable
>
>
>
> Hoặc **Uncountable**

<br>

<a id="node-2pf0neq"></a>

### Definition 1.1.2 — definition and subset properties
<sub>Định nghĩa 1.1.2 — định nghĩa và tính chất tập con</sub>

<p align="center"><kbd><img src="assets/nkd8zf56fbd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6jgo3bjqvie.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là định nghĩa về **EVENT**, rất quan trọng. Một cách ngắn gọn,
> EVENT là **SUBSET chứa các POSSIBLE OUTCOMES** trong **SAMPLE**
> **SPACE**.
>
>
>
> Và bản thân **SAMPLE SPACE CŨNG LÀ MỘT EVENT,** vì nó cũng là
> subset của chính nó. Vì chữ subset đã thể hiện: nếu x ∈ A, và A là tập con
> của B thì x cũng thuộc B. Vậy thì với S, possible outcome s nào nằm trong S
> thì cũng .. nằm trong S. Nên S "này" là subset của S "kia". Tức là S là subset
> của chính nó.
>
>
>
> Thế thì từ đó, ta nói **EVENT A "XUẤT HIỆN"** thì thực chất ám chỉ **MỘT
> OUTCOME NÀO ĐÓ MÀ CHỨA TRONG A XUẤT HIỆN**.
>
>
>
> Với định nghĩa như vậy, có thể thấy **event S lúc nào cũng xuất hiện**, bởi
> **possible outcome nào cũng nằm trong S**. Và **event Rỗng chẳng bao giờ
> xuất hiện**, vì chẳng có possible outcome nào chứa trong tập Rỗng  (nếu có
> thì nó đã chẳng Rỗng).
>
>
>
> Thế thì từ đó người ta định nghĩa ra khái niệm **A là tập con của B**:
>
>
>
> **Nếu x thuộc A thì x cũng thuộc B** (đây chính là khái niệm subset).
>
>
>
> Và nếu **A là tập con của B**, và **B cũng là tập con của A**: Tức là x thuộc
> A thì suy ra x thuộc B và ngược lại. Thì đó chính là **A = B**.
>
>
>
> Và từ hai khái niệm "A sub B" và "A = B" này ta sẽ có 3 operation nền tảng
> của Set theory: **Union**, **Intersection**, **Complement**

<br>

<a id="node-x8iv2mk"></a>

#### Example 1.1.3 — card suit experiment
<sub>Ví dụ 1.1.3 — phép thử rút lá bài theo chất</sub>

<p align="center"><kbd><img src="assets/4ww1ttkr7eg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/di93suezs17.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ về Sample Space chứa 4 possible outcomes là các outcome khi
> experiment là **rút lá bài từ bộ bài** và xem **chất của nó là gì (cơ rô chuồn
> bích)**
>
>
>
> Gọi event A chứa 2 possible outcomes (chuồn C, rô D) và B chứa 3 possible
> outcomes B = (rô D, cơ H, bích S)
>
>
>
> Thì theo định nghĩa (A,B) sẽ là một subset chứa các outcome nằm trong cả A và
> B, dễ thấy là có một cái: rô D.
>
>
>
> (A U B) là subset chứa cả những cái trong A hoặc trong B: Hai thằng này gộp lại
> thì chứa đủ mặt cả 4 p.outcomes. Nên (A U B) = S = "cơ rô chuồn bích"
>
>
>
> Cuối cùng (A U B)^c tức là subset chứa **những cái mà (A U B) không có.** Mà
> (A U B) = S nên (A U B)^c = tập rỗng ∅
>
>
>
> ====
>
>
>
> Sau đó là theorem cho biết các luật làm việc với set như distributive,
> commutative, ...
>
>
>
> Và sau đó là một chứng minh mình họa, đại ý rằng ta sẽ cần dùng định nghĩa
> của **hai event bằng nhau: A = B** ⇔ **A** ⊂ **B và B** ⊂ **A** chưa dùng Venn diagram chỉ
> mang tính chất cho dễ hình dung thôi

<br>

<a id="node-hoxwyxs"></a>

##### Theorem 1.1.4 — proof of distributive law
<sub>Định lý 1.1.4 — chứng minh luật phân phối</sub>

<p align="center"><kbd><img src="assets/05t1etgw4rkg.png" width="80%"></kbd></p>

> [!NOTE]
> Thử chứng minh một số công thức khác:
>
>
>
> **A** ∪ **(B ∩ C) = (A** ∪ **B) ∩ (A** ∪ **C)**:
>
>
>
> Chứng minh về trái ⊂ vế phải:
>
>
>
> Giả sử x ∈ vế trái, tức x ∈ A hoặc x ∈ B ∪ C. Nếu nó thuộc A, thì thì nó
> thuộc A ∪ B và cũng thuộc A ∪ C, nên x ∈ (A ∪ B) ∩ (A ∪ C). Ngược lại
> nếu nó thuộc (B ∩ C), dĩ nhiên nó ∈ B => ∈ (A ∪ B) và ∈ C => ∈ (A ∪ C)
> nên nó sẽ ∈ vế trái
>
>
>
> Chứng minh vế phải ⊂ vế trái:
>
>
>
> Nếu x ∈ vế phải, suy ra nó ∈ (A ∪ B) và ∈ (A ∪ C), vậy thì nó có thể ∈ A
> hoặc ∈ (B ∩ C)

<br>

<a id="node-wa0salz"></a>

###### Infinite operations — extension to infinite collections
<sub>Phép toán vô hạn — mở rộng cho họ tập hợp vô hạn</sub>

<p align="center"><kbd><img src="assets/odzjw27vrss.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta có thể **mở rộng các set operation** (union và
> intersection) này với **tập có vô số subset**

<br>

<a id="node-c55r2gt"></a>

###### Definition 1.1.5 — disjoint events and partition
<sub>Định nghĩa 1.1.5 — biến cố rời nhau và phân hoạch</sub>

<p align="center"><kbd><img src="assets/f0ljxhd0hnc.png" width="80%"></kbd></p>

> [!NOTE]
> định nghĩa **DISJOINT EVENTS** (là khi **intersection** của chúng bằng ∅) và
> **PARTITION** (là khi chúng **disjoint** và **union của chúng bằng S**)

**🔗 See also:** [Definition 1.3.1 — motivation: four aces example (unconditional)](./13_conditional_probability_independence.md#node-z4ilf15)

<br>


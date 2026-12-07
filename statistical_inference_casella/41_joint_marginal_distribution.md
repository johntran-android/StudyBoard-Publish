# 4.1 Joint & Marginal Distribution

📊 **Progress:** `13` Notes | `19` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**13 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Definition 4.1.1 — Random vector** · Định nghĩa 4.1.1 — Vector ngẫu nhiên |
| 1 | [Definition 4.1.1 — definition](#node-ilwp7i2)<br><sub>Định nghĩa 4.1.1 — định nghĩa</sub> |
| 2 | [Definition 4.1.1 — example and induced events](#node-yujk9o3)<br><sub>Định nghĩa 4.1.1 — ví dụ và biến cố tạo bởi vector</sub> |
| | **Definition 4.1.3 — Joint PMF** · Định nghĩa 4.1.3 — PMF đồng thời |
| 3 | [Definition 4.1.3 — definition](#node-zl7sw97)<br><sub>Định nghĩa 4.1.3 — định nghĩa</sub> |
| 4 | [Definition 4.1.3 — event probabilities and support](#node-73eppl7)<br><sub>Định nghĩa 4.1.3 — xác suất biến cố và tập xác định</sub> |
| | **Definition 4.1.5 — Marginal PMF** · Định nghĩa 4.1.5 — PMF biên |
| 5 | [Definition 4.1.5 — motivation via expectation](#node-gi1wsle)<br><sub>Định nghĩa 4.1.5 — động lực từ kỳ vọng vector</sub> |
| 6 | [Definition 4.1.5 — derivation from sample space](#node-k9qwll6)<br><sub>Định nghĩa 4.1.5 — chứng minh từ không gian mẫu</sub> |
| 7 | [Definition 4.1.5 — example with two dice](#node-2cndbfd)<br><sub>Định nghĩa 4.1.5 — ví dụ tính toán với hai xí ngầu</sub> |
| 8 | [Definition 4.1.5 — non-uniqueness of joint distribution](#node-zjhts02)<br><sub>Định nghĩa 4.1.5 — tính không duy nhất của phân phối đồng thời</sub> |
| | **Definition 4.1.10 — Joint PDF** · Định nghĩa 4.1.10 — PDF đồng thời |
| 9 | [Definition 4.1.10 — definition and intuition](#node-jprf5jo)<br><sub>Định nghĩa 4.1.10 — định nghĩa và trực giác</sub> |
| | **Expectation of a function of random variables** · Kỳ vọng của hàm các biến ngẫu nhiên |
| 10 | [Expectation of g(X,Y) — discrete and continuous definitions](#node-fhuau7v)<br><sub>Kỳ vọng của g(X,Y) — định nghĩa cho rời rạc và liên tục</sub> |
| | **Example — Calculating joint probabilities** · Ví dụ — Tính xác suất đồng thời |
| 11 | [Joint probability examples — example 1](#node-0x265ae)<br><sub>Ví dụ xác suất đồng thời — ví dụ 1</sub> |
| 12 | [Joint probability examples — example 2](#node-oseaes6)<br><sub>Ví dụ xác suất đồng thời — ví dụ 2</sub> |
| | **Joint cumulative distribution function** · Hàm phân phối tích lũy đồng thời |
| 13 | [Joint CDF — definition and properties](#node-f4kayb1)<br><sub>CDF đồng thời — định nghĩa và tính chất</sub> |

---

<a id="node-7lw1fvu"></a>

<br>

<a id="node-ilwp7i2"></a>

## Definition 4.1.1 — definition
<sub>Định nghĩa 4.1.1 — định nghĩa</sub>

<p align="center"><kbd><img src="assets/4y69a0rv2fh.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ookusvagkzp.png" width="80%"></kbd></p>

> [!NOTE]
> đại ý là trong thực tế rất hiếm khi ta chỉ dùng univariate model (chỉ có  một
> random variable)
>
>
>
> Thế thì tương tự như khi ta định nghĩa (univariate) random variable là một
> FUNCTION map giữa possible outcome trong sample space với trục số
> thực. Thì với n-dimensional random variable vector, cũng có thể hiểu nó là
> FUNCTION, map giữa sample space và không gian R^n

<br>

<a id="node-yujk9o3"></a>

### Definition 4.1.1 — example and induced events
<sub>Định nghĩa 4.1.1 — ví dụ và biến cố tạo bởi vector</sub>

<p align="center"><kbd><img src="assets/oxtdzu0vbu.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ztl7r5xu07.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là một ví dụ về việc ta định nghĩa ra một bivariate random vector (X, Y)
> dựa vào sample space là không gian các possible outcome khi ta tung 2 xí
> ngầu. Thì với mỗi possible outcome, ta tính tổng (X) và trị tuyệt đối của hiệu (Y)
> hai nút khi đó mỗi một possible outcome sẽ được MAP với một 2D vector (X, Y)
>
>
>
> Tất nhiên phép mapping không unique, vì có thể có hai possible outcome cùng
> map với một vector (X, Y).
>
>
>
> Thế thì, điểm quan trọng là, giống như trong univariate case, ta định nghĩa của
> event  thể hiện bởi random variable, thì ở đây cũng vậy, event thể hiển bởi
> random variable vector  (X, Y) VỀ BẢN CHẤT, LÀ EVENT/SUBSET CỦA
> SAMPLE SPACE GỐC.
>
>
>
> ĐIỀU NÀY RẤT QUAN TRỌNG, VIỆC HIỂU BẢN CHẤT SẼ GIÚP ÍCH RẤT
> NHIỀU.
>
>
>
> Ví dụ Khi tính xác suất của việc (X, Y) = (5, 3), mô tả event X = 5 và Y = 3,
> và đây là event thể hiện trong sample space của random variable vector (X,Y)
> hay range của (X, Y). Nhưng bản chất của nó chính là {s ∈ Ω: (X, Y)({s}) = (5, 3)} 
> trong đó ta hiểu (X, Y) mang bản chất là một vector function.
>
>
>
> Khi đó dễ thấy set này sẽ có các possible outcome là {1, 4} {4, 1}
>
>
>
> theo định nghĩa hàm xác suất, thì P((X, Y) = (5, 3)) = P({s ∈ Ω: (X, Y)({s}) = (5, 3)} )
>
>
>
> = Σ{s ∈ {s ∈ Ω: (X, Y)({s}) = (5, 3)}} P({s})
>
>
>
> = Σ }s ∈ {{1, 4} {4, 1}}} P({s})
>
>
>
> Và các possible outcome của việc tung hai xí ngầu là hoàn toàn equally likely
> nên dễ thấy (dựa vào axiom 1,2) P({s}) sẽ là 1/36
>
>
>
> ⇨ P((X,Y) = (5,3)) = 2 * 1/36 =0 = 1/18

<br>

<a id="node-zl7sw97"></a>

#### Definition 4.1.3 — definition
<sub>Định nghĩa 4.1.3 — định nghĩa</sub>

<p align="center"><kbd><img src="assets/7rrnsh8v28p.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là với X, Y define như vậy thì nó chỉ có các giá trị khả dĩ rời rạc 
> (discrete) nên (X, Y) gọi là discrete bivariate random variable vector.
>
>
>
> Và từ đó ta có khái niệm JOINT PMF, nó sẽ là một R^n → R function, 
> giúp cho biết JOINT PROBABILITY của một EVENT THỂ HIỆN BỞI 
> (X, Y)
>
>
>
> (có thể thấy / hiểu phải nói rõ event thể hiện bởi X, Y là bởi event này
> có bản chất là event trong sample space gốc, để luôn nhắc nhở ta 
> về bản chất của một event)
>
>
>
> Và để ghi cho rõ thì giống như khi ta ghi fX(x) là pmf / pdf của X thì 
> ta sẽ ghi fX,Y(x, y) là joint pmf/pdf của X, Y

<br>

<a id="node-73eppl7"></a>

##### Definition 4.1.3 — event probabilities and support
<sub>Định nghĩa 4.1.3 — xác suất biến cố và tập xác định</sub>

<p align="center"><kbd><img src="assets/upt7n5vcxh7.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đại khái là như pmf của univariate random variable cũng giúp
> define toàn bộ distribution của univariate rv thì joint pmf cũng vậy.
>
>
>
> Và giống như pmf của X GIÚP TA TÍNH XÁC SUẤT CỦA MỘT
> EVENT DEFINED THEO X, P(X ∈ A) = Σ {x ∈ A} fX(x) thì joint pmf
> của (X, Y) cũng giúp ta tính xác suất của joint event của X, Y:
>
>
>
> P((X, Y) ∈ A) = Σ{(x, y) ∈ A} fX,Y(x, y)
>
>
>
> Dĩ nhiên là vì bản chất vẫn chỉ là xác suát của tập {s ∈ Ω: (X, Y)({s})
> ∈ A}
>
>
>
> MỘT ĐIỂM NỮA MÀ STAT110 CÓ THỂ CHƯA NÓI:
>
>
>
> Rằng (X, Y) có bản chất là function map giữa sample space (đang ví
> dụ thí nghiệm tung 2 xí ngầu) chỉ có 21 giá trị khả dĩ, dẫn đến hàm
> fX,Y sẽ mang  giá trị dương tại 21 điểm (x, y) này, nhưng phải hiểu
> là tập xác định của nó vẫn là toàn không gian, với (x, y) không thuộc
> 21 cặp giá trị này (nhắc lại đây là tổng và trị tuyệt đối của hiệu hai xí
> ngầu) thì đơn giản là fX,Y = 0, phản ảnh ý nghĩa là các event này ko
> bao giờ xảy ra (ví dụ ko thể nào có tổng = 100, hiệu = 1 được
>
>
>
> VÀ MỘT ĐIỂM QUAN TRỌNG NỮA, LÀ DÙ NHƯ VỪA NÓI TẬP A,
> CÓ THỂ LÀ TẬP VÔ SÓ ĐIỂM, NHƯNG VÌ PMF CHỈ KHÁC 0 Ở
> HỮU HẠN ĐIỂM NÊN CÁI TỔNG Σ TRONG CÔNG THỨC (1) CHỈ
> LÀ TỔNG HỮU HẠN
>
>
>
> Ví dụ tính P(X = 7, Y ≤ 4) , dĩ nhiên tập A ở đây là gì: {x, y: x = 7, y ≤ 4}
> và đây là một nửa đường thẳng, có vô số điểm.
>
>
>
> Theo định nghĩa trên P((X,Y) ∈ A) = Σ {(x, y) ∈ A} fX,Y(x,y)
>
>
>
> như đã nói, dù tập A vô số điểm nhưng chỉ có hai điểm là fX,Y(x,y) dương
> còn lại bằng 0 hết, đó là tại (7,1) (7,3) 
>
>
>
> ⇨ P(X = 7, Y ≤ 4) = f(7,1) + f(7,3) = 1/18 + 1/18 = 1/9
>
>
>
> Cái này là nhìn vào pmf của mọi
> possible values của (X, Y), nhưng cũng dễ dàng giải thích theo sample gốc)
>
>
>
> P(X = 7, Y ≤ 4) = P({s ∈ Ω: (X, Y){s} ∈ A})
>
>
>
> = Σ {s ∈ Ω: (X, Y){s} ∈ A} P({s})
>
>
>
> = Σ {s ∈ {4,3}, {5,2}} P({s})  | vì chỉ có hai outcome này mới thỏa X = 7, Y < 4
>
>
>
> = 2 * (1/18) | do possible outcome equally likely

<br>

<a id="node-gi1wsle"></a>

###### Definition 4.1.5 — motivation via expectation
<sub>Định nghĩa 4.1.5 — động lực từ kỳ vọng vector</sub>

<p align="center"><kbd><img src="assets/jch9ktz6vv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lg4v1q7fdfr.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là expected value của bivariate random variable cũng được define
> tương tự: Như đã biết với ý nghĩa là mean, nó sẽ là weighted average của
> các possible values của (X, Y) với weight là joint pmf tương ứng.
>
>
>
> E(X, Y) = Σ {(x,y) ∈ R²} (x, y) fX,Y(x, y)
>
>
>
> = Σ{(x, y) ∈ R²} (fX,Y(x, y) x, fX,Y(x, y) y) | ta nhân scalar fX,Y(x, y) cho
> từng  component của (x, y)
>
>
>
> = (Σ{(x, y) ∈ R²} fX,Y(x, y) x, Σ{(x, y) ∈ R²} fX,Y(x, y) y)
>
>
>
> (bứớc này chỉ là tổng của các vector là vector các tổng của các phần tử
> tương ứng   <x1, y1> + <x2, y2> = <x1 + x2, y1 + y2>)
>
>
>
> Xét phần tử thứ nhất: Σ{(x, y) ∈ R²} fX,Y(x, y) x
>
>
>
> Ta có thể tách nó thành 2 tổng: Σ {x ∈ R} Σ {y ∈ R} fX,Y(x, y) x
>
>
>
> = Σ {x ∈ R} x Σ {y ∈ R} fX,Y(x, y)  | Đưa x ra ngoài cái tổng của y
>
>
>
> = Σ {x ∈ R} x fX(x) | Ở đây, khi marginalized joint pmf trên mọi possible value
> của y thì ta có marginal pmf của X
>
>
>
> Và còn lại chính là EX
>
>
>
> Tượng tự component thứ hai chính là EY
>
>
>
> Vậy E(X, Y) (tức là expected value của bivariate random variable (X, Y)  là
> (EX, EY)
>
>
>
> ====
>
>
>
> Và tương ứng với LOTUS, thì ở đây ta cũng có 2D LOTUS, giúp ta tính
> expected value của một g(x,y). Giả sử g là vector → R function, 
>
>
>
> Eg(X,Y) = Σ {(x, y) ∈ R²} g(x,y) fX,Y(x,y)
>
>
>
> Một ví dụ cũng dễ hiểu ko có gì
>
>
>
> Sau đó là TÍNH CHẤT LINEARITY
>
>
>
> Cuối cùng là, tương tự, tính pmf của fX là Σ mọi possible value của x phải
> bằng 1, thì Σ mọi possible value của (x,y) tức R² của joint pmf cũng bằng 1
>
>
>
> Từ đó cho phép định nghĩa joint pmf bất kì

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu sâu bản chất khi tự chứng minh E(X, Y) = (EX, EY) thông qua phân rã thành phần và marginalization, đồng thời nắm vững 2D LOTUS và tính tuyến tính.
>
> **🟡 Minor issues**
>
> **1.** *"Từ đó cho phép định nghĩa joint pmf bất kì"*
>
> Để một hàm hai biến là một joint pmf hợp lệ, cần đồng thời hai điều kiện: không âm (f(x,y) >= 0) và tổng trên toàn không gian bằng 1. Diễn đạt ở đây hơi vắn tắt và dễ gây hiểu nhầm rằng chỉ cần tổng bằng 1 là đủ điều kiện.
>
>
> **✓ Strengths**
> - Tự diễn giải và chứng minh mạch lạc tính chất kỳ vọng của vector ngẫu nhiên E(X, Y) = (EX, EY) bằng cách nhân vô hướng và marginalize joint pmf về marginal pmf.
> - Nắm chắc bản chất của 2D LOTUS khi tính kỳ vọng của hàm g(X, Y) mà không cần tìm phân phối của g(X, Y).
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ, (X, Y) thường được gọi chuẩn xác là 'random vector' (vector ngẫu nhiên) hoặc 'bivariate random vector' thay vì 'bivariate random variable'.
> - Đối với các biến rời rạc vô hạn đếm được, kỳ vọng chỉ tồn tại khi chuỗi hội tụ tuyệt đối (sum |g(x,y)| f(x,y) < vô cùng).

<br>

<a id="node-k9qwll6"></a>

###### Definition 4.1.5 — derivation from sample space
<sub>Định nghĩa 4.1.5 — chứng minh từ không gian mẫu</sub>

<p align="center"><kbd><img src="assets/6cqwqqgzmbw.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là khi tổng joint pmf với mọi possible value của X thì ta sẽ có 
> marginal pmf của Y và ngược lại.
>
>
>
> Ở đây cũng nhấn mạnh rằng marginal pmf của X thì chính là pmf của
> X (trong vai trò là unvariate pmf), chỉ là thêm chữ marginal để nhấn mạnh rằng
> ta có được nó là từ việc marginalizing joint pmf
>
>
>
> Phần chứng minh cũng đơn giản, mình có thể tự chứng minh như sau bằng
> cách thể hiện ở sample space
>
>
>
> fX(x) = P(X = x)
>
>
>
> = P({s ∈ Ω: X(s) = x})
>
>
>
> Mà {s ∈ Ω: X(s) = x} dĩ nhiên là tập con của Ω
>
>
>
> ⇨ {s ∈ Ω: X(s) = x} = {s ∈ Ω: X(s) = x} ∩ Ω 
>
>
>
> Ω lại có thể thể hiện ở dạng:
>
>
>
> Ω = {s ∈ Ω: Y(s) ∈ R} , vì đây là cách thể hiện sample space ban đầu bởi range
> của Y
>
>
>
> Và đến lượt nó, nó sẽ là ∪nion của mọi event ứng với các possible value của y:
>
>
>
> {s ∈ Ω: Y(s) ∈ R} = ∪ {mọi possible value y cuả Y} {s ∈ Ω: Y(s) = y}
>
>
>
> ⇨ {s ∈ Ω: X(s) = x} = {s ∈ Ω: X(s) = x} ∩ {∪ {mọi possible value y cuả Y} {s ∈ Ω: Y(s) = y}
>
>
>
> Vế phải ta sẽ phân phối vô:
>
>
>
> = ∪ {mọi possible value y cuả Y} [ {s ∈ Ω: X(s) = x} ∩ {s ∈ Ω: Y(s) = y} ]
>
>
>
> = ∪ {mọi possible value y cuả Y} [ {s ∈ Ω: X(s) = x, Y(s) = y} ]
>
>
>
> và đây chính là:
>
>
>
> = ∪ {mọi possible value y cuả Y} (X = x, Y = y)
>
>
>
> Vậy P(X = x) = P({s ∈ Ω: X(s) = x}) = P(∪ {mọi possible value y cuả Y} (X = x, Y = y))
>
>
>
> Tiếp ta mới dùng axiom 3: Xác suất của các disjoint event (rõ ràng cách event 
> (X = x, Y = y) disjoint) = tổng xác suất của từng event
>
>
>
> ... = Σ {mọi possible value y cuả Y} P(X = x, Y = y)
>
>
>
> và đây chính là Σ {mọi possible value của Y} fX,Y(x, y)

<br>

<a id="node-2cndbfd"></a>

###### Definition 4.1.5 — example with two dice
<sub>Định nghĩa 4.1.5 — ví dụ tính toán với hai xí ngầu</sub>

<p align="center"><kbd><img src="assets/av5u3r00fyd.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là quay lại ví dụ dice rolling để tính marginal pmf fY tại Y = 0
> dĩ nhiên là ta sẽ tổng mọi fX,Y(x, 0).
>
>
>
> Làm tương tự với các possible value khác của Y là 1,2,3,4,5. Thì tất
> nhiên Σy fY(y) phải bằng 1 rồi.
>
>
>
> Lí do là vì đã nói marginal pmf cảu Y cũng chính là pmf của Y

<br>

<a id="node-zjhts02"></a>

###### Definition 4.1.5 — non-uniqueness of joint distribution
<sub>Định nghĩa 4.1.5 — tính không duy nhất của phân phối đồng thời</sub>

<p align="center"><kbd><img src="assets/bfgotkc43.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là gs nhấn mạnh rằng chỉ dựa vào marginal pmf thì không đủ để
> mô tả / hiểu hết về joint distribution.
>
>
>
> Lấy ví dụ cho một joint pmf hoàn toàn khác với joint pmf của ví dụ hồi
> nãy nhưng tính ra marginal pmf thì Y CHANG.
>
>
>
> CÓ NGHĨA LÀ CÓ RẤT NHIỀU JOINT PMF KHÁC NHAU VẪN CÓ THỂ
> CHO RA CÙNG MARGINAL PMF.

<br>

<a id="node-jprf5jo"></a>

###### Definition 4.1.10 — definition and intuition
<sub>Định nghĩa 4.1.10 — định nghĩa và trực giác</sub>

<p align="center"><kbd><img src="assets/6r0rll1nabq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/21z7a0f3ik1.png" width="80%"></kbd></p>

> [!NOTE]
> đối với continuous random variable vector (X, Y) thì ta sẽ có joint pdf
>
>
>
> Từ đó giúp tính xác suất của event thể hiện theo X, Y, ví dụ (X, Y) ∈ A
> sẽ bằng ∫∫A fX,Y(x,y)dxdy
>
>
>
> Tại sao lại là như vậy?
>
>
>
> Vì fX,Y(x, y) là hàm mật độ xác suất,  nên để tính xác suất trên một set
> A ta sẽ tích phân kép trên vùng A. Điều này tương tự như với univariate
> case fX(x), để tính xác suất trên vùng A P(X ∈ A) ta sẽ tích phân trên
> vùng A của pdf của X: ∫A fX(x)dx ĐÂY DỰA TRÊN ĐỊNH NGHĨA CỦA PDF:
>
>
>
> Mình nên lập luận từ từ như sau:
>
>
>
> Đầu tiên hết là ta có định nghĩa của cdf: FX(k) = P(X ≤ k), đây là định nghĩa
> của hàm cdf. Rồi với discrete random variable, ta có định nghĩa của
> pmf fX(k) = P(X = k). Từ đó ta có liên hệ giữa cdf và pmf:
>
>
>
>  P(X ≤ k) = P({s ∈ Ω: X(s) ≤ k}) = P({s ∈ Ω, x ≤ k: X(s) = x})
>
>
>
> = P(∪_{x ≤ k} {s ∈ Ω: X(s) = x})
>
>
>
> = Σ_{x ≤ k} P({s ∈ Ω: X(s) = x}) | Dùng axiom 3
>
>
>
> = Σ{x ≤ k} P(X = x)
>
>
>
> = Σ_(x ≤ k} fX(x)
>
>
>
> Thế thì, chuyển qua continuous random variable thì pmf fX(k) = 0
>
>
>
> Lí do: Lấy một ε rất nhỏ, ta có (X = k) ⊂ (k - ε < X ≤ k) ⇨ P(X = k) ≤ P(k - ε < X ≤ k)
>
>
>
> Xét set X ≤ k, không khó để thấy nó bằng 
>
>
>
> (X ≤ k - ε) U (k - ε ≤ X ≤ k)  
>
>
>
> X ≤ k về bản chất là {s ∈ Ω: X(s) ≤ k},
>
>
>
> Mà X(s) ≤ k ⇔ X(s) ≤ k - ε or k - ε< X(x) ≤ k 
>
>
>
> ⇨ {s ∈ Ω: X(s) ≤ k} = {s ∈ Ω: X(s) ≤ k - ε or k - ε < X(x) ≤ k}
>
>
>
> = {s ∈ Ω: X(s) ≤ k - ε} U {s ∈ Ω: k - ε < X(x) ≤ k}
>
>
>
> ⇨ X ≤ k + ε = X ≤ k - ε U k - ε ≤ X ≤ k 
>
>
>
> ⇨ P(X ≤ k + ε) = P(X ≤ k - ε U k - ε ≤ X ≤ k )
>
>
>
> = P(X ≤ k - ε) +  P(k - ε ≤ X ≤ k) | vì hai set này disjoint
>
>
>
> ⇨ **P(k - ε ≤ X ≤ k + ε) = P(X ≤ k + ε) - P(X ≤ k - ε)
>
>
>
> và cũng là FX(k + ε) - FX(k - ε)**
>
>
>
> Vậy tới đây ta có P(X = k) ≤ FX(k + ε) - FX(k - ε)⇨ lim ε → 0 P(X = k) ≤ lim ε → 0 P(k - ε ≤ X ≤ k) =  lim ε → 0 [ FX(k) - FX(k - ε) ]
>
>
>
> vì khi ε → 0 thì P(k - ε ≤ X ≤ k + ε) → P(k ≤ X ≤ k) và dĩ nhiên đây là P(X = k)
>
>
>
> ⇨ P(X = k) = lim ε → 0 FX(k + ε) - FX(k - ε)
>
>
>
> = lim ε → 0 FX(k + ε) - FX(k - ε). 
>
>
>
> = lim ε → 0 FX(k + ε) - lim ε → 0 FX(k - ε)
>
>
>
> = FX(k) - FX(k) = 0
>
>
>
> Lí do là vì tính right continuous của cdf khiến lim ε → 0 FX(k + ε) = FX(k)
>
>
>
> và tính left continuous của cdf khiến lim ε → 0 FX(k - ε) = FX(k)
>
>
>
> Vậy với continuous random variable P(X = k) ≤ 0 → P(X = k) = 0 do tính ko âm
>
>
>
> DO ĐÓ, NGƯỜI TA MỚI ĐỊNH NGHĨA PDF: Đó là hàm fX(x) sao cho tương
>
>
>
> ứng với discrete case P(X ∈ (-inf, k)) = FX(k) = Σ{x ≤ k} P(X = x) 
>
>
>
> thì với continuous: P(X ∈ (-inf, k)) = FX(k) = ∫-inf:k fX(x)dx
>
>
>
> NHẮC LẠI, ĐÂY LÀ CÁCH TA ĐỊNH NGHĨA RA PDF CỦA X.
>
>
>
> Thế thì vì định nghĩa như vậy nên FX(x) = ∫-inf:x fX(t)dt
>
>
>
> và FCT2 nói rằng: khi hàm G(x) được định nghĩa là ∫-inf:x f(t)dt thì G là nguyên
> hàm của f và do đó d/dx G(x) = f(x)
>
>
>
> Áp dụng vào đây ta có FX(x) = ∫-inf:x fX(t)dt nên FX là nguyên hàm của fX
> ⇨ d/dx FX(x) = fX(x)
>
>
>
> Và nhờ FTC1: nói rằng khi ta có G(x) là nguyên hàm của f(x) thì 
> ∫a:b f(x)dx  = G(b) - G(a)
>
>
>
> Nhờ vậy áp dụng vào xác suất ta có thể tính P(X ∈ [a, b])
>
>
>
> vì (dễ thấy) nó bằng P(x ∈ (-inf, b)) - P(x ∈ (-inf, a))
>
>
>
> = FX(b) - FX(a) mà FX là nguyên hàm của fX nên áp dụng điều vừa nói 
> ta có thể có P(a ≤ X ≤ b) = ∫a:b fX(x)dx
>
>
>
> KHÁI QUÁT LÊN THÌ P(X ∈ A) = ∫A fX(x)dx
>
>
>
> Và áp dụng tương tự cho joint pdf thì ta P((X,Y) ∈ A) = ∫∫A fX,Y(x,y)dxdy

**🔗 See also:** [Accept/Reject algorithm — motivation via bounding box for Beta distribution](./56_generating_random_sample.md#node-aebauln)

<br>

<a id="node-fhuau7v"></a>

###### Expectation of g(X,Y) — discrete and continuous definitions
<sub>Kỳ vọng của g(X,Y) — định nghĩa cho rời rạc và liên tục</sub>

<p align="center"><kbd><img src="assets/b9x4uje9vkn.png" width="80%"></kbd></p>

> [!NOTE]
> Công thức expected value cũng tương tự:
>
>
>
> Với discrete Eg(X, Y) = Σ {mọi possible value (x, y) của (X,Y)} g(x, y) fX,Y(x, y)
>
>
>
> dĩ nhiên có thể tách thành
>
>
>
> Σ {mọi possible value x của X} Σ {mọi possible value y của Y} g(x, y) fX,Y(x, y)
>
>
>
> (vì sao, vì bản chất chỉ là đổi chỗ dấu ngoặc, ví dụ  f(x1,y1)  + f(x2,y1) + f(x1, y2) +
> f(x2, y2)
>
>
>
> nếu viết thế này thì nó là **Σ(mọi possible value của (x,y) f(x,y)**
>
>
>
> nếu thêm dấu ngoặc:  [f(x1,y1) + f(x1, y2)] + [f(x2,y1) +  + f(x2, y2)]
>
>
>
> thì nó chính là Σx=x1, x2 f(x, y1) + f(x, y2), và tiếp tục dùng kí hiệu tổng với cái tổng
> ở trong sẽ cho ta **Σx=x1, x2 Σy=y1,y2 f(x, y)
>
>
>
> Vậy thì qua continuous case thì nó là:
>
>
>
> ∫-inf:inf ∫-inf:inf g(x, y)fX,Y(x,y)dxdy**
>
>
>
> ====
>
>
>
> **Và tương tự discrete ta cũng có:
>
>
>
> ∫-inf:inf ∫-inf:inf fX,Y(x,y)dxdy = 1
>
>
>
> Có thể thắc mắc vì sao ∫-inf:inf fX(x)dx = 1?
>
>
>
> Đó là vì áp dụng lí luận trên ta có F(inf) - F(-inf)
>
>
>
> = P(X < inf)  - P(X < -inf)
>
>
>
> = P({s** ∈ **Ω: X(s) < inf}) - P({s** ∈ **Ω: X(s) < -inf}
>
>
>
> = P({Ω}) - P({**∅}**)
>
>
>
> = 1 - 0 = 1**

<br>

<a id="node-0x265ae"></a>

###### Joint probability examples — example 1
<sub>Ví dụ xác suất đồng thời — ví dụ 1</sub>

<p align="center"><kbd><img src="assets/wu8zmmy7md8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/pcrsnodlsk8.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU, nhưng đại khái là hai ví dụ về việc dùng joint pdf để tính
> xác suất của event (X, Y) ∈ A
>
> QUAY LẠI SAU

<br>

<a id="node-oseaes6"></a>

###### Joint probability examples — example 2
<sub>Ví dụ xác suất đồng thời — ví dụ 2</sub>

<p align="center"><kbd><img src="assets/4l6i0x9ccst.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/amssfjgt5e.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-f4kayb1"></a>

###### Joint CDF — definition and properties
<sub>CDF đồng thời — định nghĩa và tính chất</sub>

<p align="center"><kbd><img src="assets/2ejqpwkfj3b.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>


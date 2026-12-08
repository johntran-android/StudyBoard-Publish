# 4.4 Hierarchical Model & Mixture Distribution

📊 **Progress:** `11` Notes | `19` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**11 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Example 4.4.1 — Binomial-Poisson hierarchy** · Ví dụ 4.4.1 — Mô hình phân tầng nhị thức-Poisson | |
| 1 | [Example 4.4.1 — model setup and motivation](#node-lytbbql)<br><sub>Ví dụ 4.4.1 — thiết lập mô hình và động lực</sub> |  |
| 2 | [Example 4.4.1 — deriving marginal distribution of X](#node-xtkaa4b)<br><sub>Ví dụ 4.4.1 — tìm phân phối biên duyên của X</sub> |  |
| | **Theorem 4.4.3 — Law of total expectation** · Định lý 4.4.3 — Luật kỳ vọng toàn phần | |
| 3 | [Theorem 4.4.3 — statement and discrete proof](#node-3aseb34)<br><sub>Định lý 4.4.3 — phát biểu và chứng minh rời rạc</sub> |  |
| | **Mixture distributions** · Phân phối hỗn hợp | |
| 4 | [Mixture distributions — definition and multistage concept](#node-ux7w713)<br><sub>Phân phối hỗn hợp — định nghĩa và khái niệm nhiều tầng</sub> |  |
| | **Example 4.4.2 — Three-stage Poisson hierarchy** · Ví dụ 4.4.2 — Mô hình phân tầng ba cấp Poisson | |
| 5 | [Example 4.4.2 — three-stage hierarchy setup and mean](#node-d9y0usw)<br><sub>Ví dụ 4.4.2 — thiết lập mô hình ba tầng và kỳ vọng</sub> |  |
| 6 | [Example 4.4.2 — collapsing three stages to two stages](#node-coenx9x)<br><sub>Ví dụ 4.4.2 — thu gọn mô hình ba tầng về hai tầng</sub> |  |
| 7 | [Example 4.4.2 — generalization to Poisson-Gamma mixture](#node-f2k0dv8)<br><sub>Ví dụ 4.4.2 — tổng quát hóa thành hỗn hợp Poisson-Gamma</sub> |  |
| | **Noncentral chi-squared distribution** · Phân phối khi bình phương phi tâm | |
| 8 | [Noncentral chi-squared — hierarchical representation and mean](#node-jaoa4am)<br><sub>Khi bình phương phi tâm — biểu diễn phân tầng và kỳ vọng</sub> |  |
| | **Example 4.4.4 — Beta-binomial hierarchy** · Ví dụ 4.4.4 — Mô hình phân tầng Beta-nhị thức | |
| 9 | [Example 4.4.4 — model setup and mean calculation](#node-5d9xmzc)<br><sub>Ví dụ 4.4.4 — thiết lập mô hình và tính kỳ vọng</sub> |  |
| | **Theorem 4.4.7 — Law of total variance** · Định lý 4.4.7 — Định lý phương sai toàn phần | |
| 10 | [Theorem 4.4.7 — statement and proof](#node-ivmktz5)<br><sub>Định lý 4.4.7 — phát biểu và chứng minh</sub> | [▶ Video 1](https://youtu.be/OV40HUr1rCE) · [▶ Video 2](https://www.youtube.com/watch?v=3NWxyJ2ZEG8)<br><sub>Làm sao chứng minh luật Adam EX = EEX\|Y? (phần 1)</sub><br><sub>Làm sao chứng minh luật Eve Var(X) = EVar(X\|Y) + Var(EX\|Y)?</sub> |
| | **Example 4.4.8 — Beta-binomial variance** · Ví dụ 4.4.8 — Phương sai của phân phối Beta-nhị thức | |
| 11 | [Example 4.4.8 — variance calculation via total variance](#node-tvfka2r)<br><sub>Ví dụ 4.4.8 — tính phương sai bằng luật phương sai toàn phần</sub> |  |

---

<a id="node-s5hrhdz"></a>

<br>

<a id="node-lytbbql"></a>

## Example 4.4.1 — model setup and motivation
<sub>Ví dụ 4.4.1 — thiết lập mô hình và động lực</sub>

<p align="center"><kbd><img src="assets/50cssb1aoan.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/hdgvgc50t5l.png" width="80%"></kbd></p>

> [!NOTE]
> ở đây ta sẽ được biết khái niệm mới, đại khái là ví dụ như ta có bối cảnh là
> con gà (hay đàn gà) đẻ trứng, số trứng đẻ ra bao nhiêu thì ko biết (tức là nó
> là một random variable), đặt random variable cho cái này là Y. Thì thông
> thường ta sẽ assume nó là một Pois(λ) rv.
>
>
>
> Thế thì, giả sử các trứng đều có tỉ lệ nở là p và độc lập nhau, khi đó dễ thấy
> việc trứng có nở hay ko là một Bern(p) rv và ta có một chuỗi các Bern(p) iid
> và khi ta quan tâm tổng số trứng nở (dĩ nhiên cũng là rv) thì nó chính là bối
> cảnh của Binomial(Y, p) Để rồi ta sẽ "ghi như vầy":
>
>
>
> X|Y ~ binomial(Y, p) và Y ~ Pois(λ)
>
>
>
> Đây chính là một HIERARCHICAL MODEL, mang ý nghĩa là Y là một
> Pois(λ) rv, và nếu biết giá trị của Y thì X|Y là một binomial(Y, p) rvs
>
>
>
> Thế thì ƯU ĐIỂM CỦA CÁI NÀY LÀ NÓ GIÚP THỂ HIỆN MỘT QUÁ TRÌNH
> PHỨC TẠP BỞI MỘT CHUỖI CÁC MODEL ĐƠN GIẢN.

<br>

<a id="node-xtkaa4b"></a>

### Example 4.4.1 — deriving marginal distribution of X
<sub>Ví dụ 4.4.1 — tìm phân phối biên duyên của X</sub>

<p align="center"><kbd><img src="assets/k4x6xpo8ag.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vxqvby5hvv.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi k0 có gì khó hiểu, P(X = x) ta sẽ marginalizing over mọi possible value
> của X, Y:
>
>
>
> P(X = x) = Σ {mọi possible value y của Y} P(X = x, Y = y) mà Y như đã nói,
> là một Pois(λ), pmf = e^-λ λ^y / y!, với các y = 0,1,2...inf (again, đây là
> support set)
>
>
>
> ⇨ P(X = x) = Σy=0,1..inf  P(X = x, Y = y)
>
>
>
> Dùng theorem conditional event probability P(X = x, Y = y)
>
>
>
> = P(X = x | Y = y)P(Y = y)
>
>
>
> P(Y = y) chính là pmf của Y evaluate tại y: e^-λ λ^y / y!
>
>
>
> P(X = x | Y = y) thì như đã nói, X|Y ~ binomial(Y, p), hay X|Y=y ~ Binomial(y, p)
> ⇨ P(X = x | Y = y) = pmf của bin(y, p) evaluate tại x:
>
>
>
> (pmf của bin(n, p) f(k) = (n choose k)p^k(1-p)^(n-k))
>
>
>
> = (y choose x)p^x(1-p)^(y-x) [e^-λ λ^y / y!]
>
>
>
> ⇨ P(X = x) = **Σy=0,1..inf (y choose x)p^x(1-p)^(y-x) e^-λ λ^y / y!**
>
>
>
> Thu gọn cái này: (Làm sau) 
>
> ta sẽ có P(X=x) = **(λp)^x e^-(λp) / x! CHO THẤY X CHÍNH LÀ Pois(λp)
>
>
>
> Nhờ vậy ta biết ngay EX = λp (EX của Pois(λ) = λ)**
>
>
>
> và câu trả lời cho câu hỏi là trung bình có bao nhiêu trứng nở sẽ là λp

<br>

<a id="node-3aseb34"></a>

#### Theorem 4.4.3 — statement and discrete proof
<sub>Định lý 4.4.3 — phát biểu và chứng minh rời rạc</sub>

<p align="center"><kbd><img src="assets/k1exmnxr3e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/po71v6g3yp.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là bài trước ta đã biết E(X|Y) là random variable trong khi đó
> E(X|y) là function của y
>
>
>
> Vì sao, vì E(X|y) mang ý nghĩa là với Y =y, thì EX là bao nhiêu. cách tính
> vẫn là weight Σ mọi possible value của X với Y = y
>
>
>
> = ∫{mọi possible value xcủa X với Y=y} xfX|Y(x|y)
>
>
>
> Đây là hàm số theo y.
>
>
>
> Vậy với các giá trị khác nhau của Y thì hàm số này ra các giá trị khác
> nhau, nên nó cũng là một random variable. Hoặc nói cách khác, E(X|Y)
> là ta apply hàm số này cho random variable Y, nên dĩ nhiên được một rv
> mới
>
>
>
> Thế thì có theorem EX = E[E(X|Y)] chứng minh rất đơn giản:
>
>
>
> Trong sách làm với continuous, mình thử làm discrete
>
>
>
> EX = Σ{mọi x} xP(X=x)
>
>
>
> = Σ{mọi x} xΣ{mọi y} P(X=x, Y=y)    | P(X=x) = Σ{mọi y} P(X=x, Y=y)
>
>
>
> = Σ{mọi x} xΣ{mọi y} P(X=x|Y=y)P(Y=y) | conditional prob thoerem
>
>
>
> = Σ{mọi x} Σ{mọi y} xP(X=x|Y=y)P(Y=y) | có quyền đổi chỗ hai tổng
>
>
>
> = Σ{mọi y} P(Y=y) Σ{mọi x} xP(X=x|Y=y) | P(Y=y) không phụ thuộc x, đưa ra
>
>
>
> = Σ{mọi y} P(Y=y)E(X|y)
>
>
>
> = Σ{mọi y} E(X|y)P(Y=y) và như đã nói E(X|y) là function theo y, gọi là g(y)
>
>
>
> thì cái đang có ở đây chính là = Σ{mọi y} g(y)P(Y=y) và nó chính là E(g(Y))
>
>
>
> = E[E(X|Y)]
>
>
>
> Đã hiểu chứng minh này thì ta hiểu mấy chữ E này khác nhau chỗ nào.
>
>
>
> Vậy thì áp dụng theorem này EX cần tính sẽ = E[E(X|Y)] mà E(X|Y) là
> expected value của X|Y - là một bin(Y,p) ⇨ E(X|Y) = Yp
>
>
>
> ⇨ E[E(X|Y)] = E[Yp] 
>
>
>
> = pEY (linearity) 
>
>
>
> = pλ (do Y ~ Pois(λ) KẾT QUẢ CŨNG RA NHƯ HỒI NÃY KHI TA KIỂU NHƯ
> CHỨNG MINH X ~ POIS(λp)

<br>

<a id="node-ux7w713"></a>

##### Mixture distributions — definition and multistage concept
<sub>Phân phối hỗn hợp — định nghĩa và khái niệm nhiều tầng</sub>

<p align="center"><kbd><img src="assets/yj9qtkrzuho.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là cái TERM MIXTURE DISTRIBUTION trong tựa đề phần này ám chỉ
> một DISTRIBUTION HIỆN LÊN TỪ CẤU TRÚC PHÂN TẦNG, (ví dụ như khi ta
> tìm ra rằng X sẽ là Pois(λp) nếu như X|Y ~ Bin(Y, p) (đọc là khi biết giá trị của
> Y thì X là một binomial (y,p), và Y là một Pois(λ))
>
>
>
> và tác giả nói rằng dù ko có định nghĩa chính thức về cái này nhưng ta sẽ chấp
> nhận định nghĩa rằngTA SẼ NÓI RẰNG X CÓ MIXTURE DISTRIBUTION NẾU
> NHƯ DISTRIBUTION CỦA NÓ PHỤ THUỘC VÀO MỘT ĐẠI LƯỢNG KHÁC
> MÀ BẢN THÂN ĐẠI LƯỢNG ĐÓ CŨNG CÓ DISTRIBUTION
>
>
>
> (Ví dụ như X có distribution Bin(Y,p), tức phụ thuộc vào đại lương Y, mà bản
> thân Y cũng có distribution (Pois(λ))
>
>
>
> Thế thì gs nói rằng ko lí do gì mà CHỈ CÓ 2 TẦNG, nhưng sẽ dễ hơn nếu ta
> xem xét một hệ nhiều tầng theo từng chuỗi 2 tầng

<br>

<a id="node-d9y0usw"></a>

###### Example 4.4.2 — three-stage hierarchy setup and mean
<sub>Ví dụ 4.4.2 — thiết lập mô hình ba tầng và kỳ vọng</sub>

<p align="center"><kbd><img src="assets/z4kvhhjt1k.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/gbyebewkpss.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/lzgxnyqh26r.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi ví dụ này đại khái giả sử bối cảnh đẻ trứng (nãy mình dùng gà đẻ, thật ra
> ở đây đang nói về côn trùng) để cho rằng số trứng đẻ ra (cũng là random
> variable) sẽ ~ Pois(λ), thì bây giờ cho rằng ta sẽ bắt đầu với việc CHỌN MỘT
> CON GÀ MÁI TỪ NHIỀU GIỐNG GÀ KHÁC NHAU. Để rồi số trứng đẻ ra còn
> phụ thuôc  vào giống gà nữa.
>
>
>
> Có nghĩa là số trứng đẻ ra Y  ko phải là pois(λ) với λ cố định đã biết, mà nó
> cũng là random variable, phụ thuộc vào việc con gà mái thuộc giống nào
> được chọn (giả định là mỗi giống gà có tỉ lệ đẻ khác nhau)
>
>
>
> Lúc này cấu trúc phân tầng sẽ như sau:
>
>
>
> X|Y ~ binomial(Y, p) | biết Y thì số trứng nở sẽ ~ bin(Y,p)
>
>
>
> Y ~ Pois(Λ) | biết Λ thì tổng số trứng đẻ ra sẽ là một Pois(Λ)
>
>
>
> Λ ~ expo(β) và bản thân Λ sẽ ~ expo(β), mà giá trị của nó đến từ việc chọn
> một gà mái ngẫu nhiên
>
>
>
> Thế thì khi đó EX = E(EX|Y) = E(pY) = pEY như kết quả trên
>
>
>
> thì đến đây EY = E(EY|Λ) (vì distribution của Y sẽ phụ thuộc Λ
>
>
>
> = E(Λ) | vì E(Y|Λ) là expected value của một Pois(Λ), nên expected của nó là
> Λ
>
>
>
> ⇨ EX = pE(EY|Λ) =  pE(Λ)
>
>
>
> = pβ   | Do expected value của một  rv Λ ~ expo(β) = β
>
>
>
> ====
>
>
>
> Gs nói thêm trong ví dụ vừa rồi, mình có một mô hình (hierarchy model) mà
> trong đó vừa có cả discrete rv (X ~ binomial(Y, p), Y ~ Pois(Λ)) vừa có cả
> continuous rv (Λ ~ Expo(β)) nhưng ko vấn đề gì. Chỉ cần nhớ khi tính
> expected value hay marginalizing  thì với discrete rv ta sẽ Σ , còn continuous
> rv ta sẽ ∫

<br>

<a id="node-coenx9x"></a>

###### Example 4.4.2 — collapsing three stages to two stages
<sub>Ví dụ 4.4.2 — thu gọn mô hình ba tầng về hai tầng</sub>

<p align="center"><kbd><img src="assets/i06wzuozc0e.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, đại khái là một mô hình 3 cấp có thể được chuyển thành mô
> hình 2 cấp bằng cách kết hợp hai cấp dưới.
>
>
>
> Ví dụ như ở đây Y ~ Pois(Λ), Λ ~ Expo(β), ta có thể kết hợp hai cấp
> này lại (cơ bản là với việc nếu biết giá trị Λ vốn là một Expo(β) rv, thì
> Y sẽ là một Pois(Λ) rv, thì bản thân nó (marginal) là một rv gì)
>
>
>
> Tức là ta tìm marginal pmf của Y:
>
>
>
> fY(y) = P(Y = y) bằng cách marginalizing joint distribution của Y, Λ over 
> mọi possible value của Λ: 
>
>
>
> Mà Λ ~ Expo(β) ⇨ support set của Λ là (0:inf) (nhắc lại ko thừa, thường
> thì ta có convention là nói về possible value của rv là nói về tập mà trong
> đó pdf/pmf dương (tức support set), nhưng cũng có sách nói khác, rằng
> possible value cũng có thể là giá trị mà pdf/pmf = 0. Nhưng dù thế nào,
> thì khi marginalizing over mọi possible value, thì dễ thấy rằng ta cũng sẽ
> chỉ tính những cái mà pdf/pmf dương. Nói cách khác, cũng chỉ là marginalizing
> trên support set.
>
>
>
> Vậy P(Y = y) = ∫0:inf fY,Λ(y,λ)dλ.
>
>
>
> Tất nhiên ta ko biết fY,Λ(y,λ) là cái gì nhưng có thể dùng conditional theorem:
>
>
>
> = ∫0:inf fY|Λ(y|λ)fΛ(λ) dλ.  
>
>
>
> fY|Λ(y|λ) là gì, như đã nói, NẾU BIẾT GIÁ TRỊ CỤ THỂ λ CỦA Λ, thì Y|Λ  ~ Pois(Λ)
> nên fY|Λ(y|λ) là pmf của Pois(λ) = e^-λ λ^y / y!
>
>
>
> Còn fΛ(λ) là marginal pdf của Λ, là một Expo(β), pdf fΛ(λ) = (1/β) e^-λ/β 
>
>
>
> ⇨ P(Y=y) = ∫0:inf [e^-λ λ^y / y!] (1/β) e^-λ/β dλ
>
>
>
> = (1/βy!) ∫0:inf e^-λ λ^y e^-λ/β dλ | đưa /βy! ko dính tới y ra ngoài
>
>
>
> = (1/βy!) ∫0:inf e^(-λ-λ/β) λ^y dλ 
>
>
>
> = (1/βy!) ∫0:inf e^-λ(1+1/β) λ^y dλ 
>
>
>
> = (1/βy!) ∫0:inf λ^y e^-λ(1+β^-1) dλ 
>
>
>
> Tới đây xem lại pdf của X ~ Γ(α, β) fX(x) = [1/Γ(α)β^α] x^(α-1)e^-x/β 
>
>
>
> nên λ^y có dạng của x^(α-1)
>
>
>
> e^-λ(1+β^-1) có dạng của e^-x/β 
>
>
>
> ⇨ ở đây ta có  e^-λ(1+β^-1) là kernel của Γ(y+1, 1/(1+β^-1)) 
>
>
>
> = Γ(y+1, 1/(1+1/β)) = Γ(y+1, β/(β+1))
>
>
>
> nên bằng cách nhân thêm và chia bớt cho normalizing constant:
>
>
>
> Γ(y+1) [β/(β+1)]^(y+1)  / Γ(y+1) [β/(β+1)]^(y+1) 
>
>
>
> ⇨ Γ(y+1) [β/(β+1)]^(y+1) ∫0:inf [1/ Γ(y+1) [β/(β+1)]^(y+1) ] λ^y e^-λ(1+β^-1) dλ 
>
>
>
> = Γ(y+1) [β/(β+1)]^(y+1)
>
>
>
> Và cộng với 1/βy! ở trước nữa ta có kết quả là
>
>
>
> P(Y=y) = (1/βy!) Γ(y+1) [β/(β+1)]^(y+1)    đây là như trong sách rồi, 
>
>
>
> chỉ là β/(β+1) = 1/(1+β^-1) thôi
>
>
>
> Thu gọn: (1/βy!) Γ(y+1) [β/(β+1)]^(y+1)
>
>
>
> Dùng identity: Γ(n) = (n-1)! 
>
>
>
> = (1/β**y!**) **y!** [β/(β+1)]^y [β/(β+1)]
>
>
>
> = (1/**β**) [1/(1+β^-1)]^y [**β**/(β+1)]
>
>
>
> = (1/1) [1/(1+β^-1)]^y [1/(β+1)]
>
>
>
> =  [1/(1+β^-1)]^y [1/(β+1)]
>
>
>
> = **[1/(β+1)] [1/(1+β^-1)]^y 
>
>
>
> Và đây chính là pmf của NEGATIVE BINOMIAL p = 1/(1+β) r = 1
>
>
>
> Do đó Y ~ negative binomial p = 1/(1+β) r = 1
>
>
>
> Và mô hình 3 tầng này cũng chính là mô hình 2 tầng: X ~ binomial(Y, p) 
>
>
>
> Y ~ negative bino(p = 1/(1+β) r = 1)
>
>
>
> NHƯNG DÙNG MÔ HÌNH 3 TẦNG THÌ DỄ HIỂU HƠN**

<br>

<a id="node-f2k0dv8"></a>

###### Example 4.4.2 — generalization to Poisson-Gamma mixture
<sub>Ví dụ 4.4.2 — tổng quát hóa thành hỗn hợp Poisson-Gamma</sub>

<p align="center"><kbd><img src="assets/pcd4od1maq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/uir7x1bb3h.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là khái quát hơn ví dụ vừa rồi Y ~ Pois(Λ), Λ ~ Expo(β) thì ta có
> Y ~ Pois(Λ), Λ ~ gamma(α, β)
>
>
>
> (Expo(β) chính là Γ(α, β) với α = 1)

<br>

<a id="node-jaoa4am"></a>

###### Noncentral chi-squared — hierarchical representation and mean
<sub>Khi bình phương phi tâm — biểu diễn phân tầng và kỳ vọng</sub>

<p align="center"><kbd><img src="assets/fcam6jaascw.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/7knlk2dgqs5.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU,
>
>
>
> Nhưng đại ý là, một ví dụ minh họa cho việc mô hình phân tầng có ngoài tác
> dụng giúp ta hiểu hơn (kiểu như hiểu ví dụ như biết giá trị của Λ thì Y là rv
> có distrib gì, rồi biết giá trị của Y thì X là rv distrib gì) thì nó còn giúp đơn giản
> hóa tính toán.
>
>
>
> Ở đây đại khái là nói về một phân phối xác suất cũng hay gặp trong statistic
> là NONCENTRAL CHI SQUARED.
>
>
>
> pdf của nó nhìn rất phức tạp, nhưng nhìn kĩ vào sẽ thấy bản chất nó là một
> mô hình 2 tầng:
>
>
>
> X|K ~ Chi-Square tham số p + 2K
>
>
>
> và K ~ Pois(λ)
>
>
>
> Để từ đó nếu giả sử muốn tính EX ta chỉ việc áp dụng Adam's Law:
>
>
>
> EX = E[E(X|K)] 
>
>
>
> X|K là Chi-Square p + 2K, với Chi-Square(p) thì expected value = p 
>
>
>
> ⇨ E[X|K] = p + 2K
>
>
>
> Và ⇨ EX = E(p + 2K) = p + 2EK = p + 2λ  (expected value của Pois(λ) = λ)
>
>
>
> Nếu mà tính bằng cách dùng pmf thì rất khó

<br>

<a id="node-5d9xmzc"></a>

###### Example 4.4.4 — model setup and mean calculation
<sub>Ví dụ 4.4.4 — thiết lập mô hình và tính kỳ vọng</sub>

<p align="center"><kbd><img src="assets/x4ay51rth6.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng họ nói về một mô hình phân tầng nữa gọi là Βeta-binomial: Đại
> khái đó là khi ta cho success rate trong binomial(n, p) tức là p thay vì fixed
> thì nay cũng là một random variable ~ β(α,β) 
>
>
>
> Trong sách ghi X|P ~ binomial(P), i = 1,2...n (cứ hiểu là X|P ~ bin(n, P))
> và P ~ β(α, β)
>
>
>
> Nhớ lại pdf của β(α, β) f(x|α, β) = 1/Beta(α, β) x^(α-1) (1-x)^(β-1) với 
> 0 ≤ x ≤ 1, α > 0, β > 0
>
>
>
> thì again, ghi x ∈ [0,1] chính là nói về support set, đồng nghĩa chỉ có trên
> đoạn này thì pdf mới dương và cũng chính là nói giá trị của một β(α, β) chỉ
> có thể nằm trong đoạn 0,1 mà thôi.
>
>
>
> Từ đó mình hiểu rằng tại so P có thể được mô hình bởi một beta distribution
> vì dĩ nhiên vai trò của P là success rate của Bern trial nên nó phải ∈ [0,1]
>
>
>
> Thế thì với mô hình này thì EX là gì:
>
>
>
> Áp dụng EX = E[E(X|P)] với X|P là một binomial(n, P) ta biết story của nó
> là Σ của n Bern(P) trials
>
>
>
> ⇨ E(X|P) = Σi E(I_i|P) với I_i ~ Bern(P), có expected value là P (expected
> value của bern(p) là p)
>
>
>
> = nP
>
>
>
> ⇨ EX = E[nP] 
>
>
>
> = nEP | linearity
>
>
>
> = n α/(α + β) | mean của β(α, β) là α/(α + β)

<br>

<a id="node-ivmktz5"></a>

###### Theorem 4.4.7 — statement and proof
<sub>Định lý 4.4.7 — phát biểu và chứng minh</sub>

> ▶ **Video 1–2/2** bắt đầu ở note này (note 10/11) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/6dqcu1altv7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3w7zgji9hni.png" width="80%"></kbd></p>

> [!NOTE]
> Qua một identity cũng đã từng gặp trong stat110:
>
>
>
> Var(X) = E(Var(X|Y)) + Var(E(X|Y))
>
>
>
> E(X|Y) = g(Y)
>
>
>
> Chứng minh như vầy:
>
>
>
> Đầu tiên dùng công thức thứ 1 của Var(X):
>
>
>
> Var(X) = E(\[X - EX\]²), (công thức thứ 2 E\[X²\] - (EX)²)
>
>
>
> cộng thêm trừ bớt E(X|Y)
>
>
>
> Var(X) = E(\[X - E(X|Y) + E(X|Y) - EX\]²)
>
>
>
> = E\[(X - E(X|Y)) + (E(X|Y) - EX)\]²
>
>
>
> = E{ (X - E(X|Y))² + (E(X|Y) - EX)² + 2\[X - E(X|Y)\] \[E(X|Y) - EX\] } | khai triển (a + b)²
>
>
>
> = E(X - E(X|Y))² + E(E(X|Y) - EX)² + 2E{\[X - E(X|Y)\] × \[E(X|Y) - EX\]} | linearity
>
>
>
> Xét E{\[X - E(X|Y)\]\[E(X|Y) - EX\]}
>
>
>
> = E{\[X - g(Y)\]\[g(Y) - c\]}
>
>
>
> Dùng Adam's law: EX = E\[E(X|Y)\], hay dùng U, V cho phân biệt:
>
>
>
> EU = E\[E(U|V)\] (chứng minh lại ở dưới cùng)
>
>
>
> U = \[X - g(Y)\]\[g(Y) - c\]
>
>
>
> V = Y
>
>
>
> EU = E\[E\[U|Y\]\]
>
>
>
> E{\[X - g(Y)\]\[g(Y) - c\]} = E\[U\] = E\[E\[U|Y\]\]
>
>
>
> Thế thì nhìn cái này E\[U|Y\], ta lập luận như vầy:
>
>
>
> E\[U|Y\] = E\[(X - g(Y))(g(Y) - c)|Y\] = h(Y)
>
>
>
> (tương tự như E\[X|Y\] có bản chất chỉ là g(Y))
>
>
>
> với h(y) = E\[(X - g(Y))(g(Y) - c)|y\] chỉ là kì vọng của random variable (X - g(Y)(g(Y) - c) với Y=y, khi đó dĩ nhiên g(Y) = g(y), nên nó cũng là E\[(X - g(y))(g(y) - c)|y\], và từ đó g(y) - c chỉ là hằng số (yếu tố ngẫu nhiên chỉ còn đến từ X), theo tính linearity, đưa ra ngoài:
>
>
>
> .. = (g(y) - c) E\[(X - g(y)|y\] ⇒ h(y) = (g(y) - c) E\[(X - g(y)|y\]
>
>
>
> và như vậy h(Y) = (g(Y) - c) E\[(X - g(Y)|Y\]
>
>
>
> cũng là E\[(X - g(Y))(g(Y) - c)|Y\] = (E(X|Y) - EX) E\[(X - E(X|Y)|Y\]
>
>
>
> ---
>
>
>
> Rồi, xét E\[(X - E(X|Y))|Y\]: E\[(X - g(Y))|Y\] = k(Y) với hàm k(y) bằng:
>
>
>
> k(y) = E\[(X - g(Y))|y\], mà cái này với Y = y thì g(Y) = g(y), nên cũng = E\[(X - g(y))|y\], theo tính tuyến tính của kì vọng, trở thành: E\[X|y\] - g(y).
>
>
>
> Vậy k(y) = E\[X|y\] - g(y), nên k(Y) = E\[X|Y\] - g(Y) = E\[X|Y\] - E\[X|Y\], và thành ra = 0
>
>
>
> ---
>
>
>
> Từ đó:
>
>
>
> Vậy (E(X|Y) - EX) E\[(X - E(X|Y)|Y\] = 0
>
>
>
> Và Var(X) = E(X - E(X|Y))² + E(E(X|Y) - EX)²
>
>
>
> Xét term đầu tiên:
>
>
>
> E\[(X - g(Y))²\] , cũng áp dụng EU = E\[E(U|V)\] với U = (X - g(Y))², V = Y
>
>
>
> E\[U\] = E\[E\[U|Y\]\]
>
>
>
> = E{E\[(X - E(X|Y))²|Y\]}
>
>
>
> Thì E\[(X - E(X|Y))²|Y\] chính là Var(X|Y)
>
>
>
> Var(X) = E\[(X - EX)²\]
>
>
>
> Var(X|Y) = E\[(X - E(X|Y))²|Y\]
>
>
>
>
>
> Vậy E\[(X - E(X|Y))²\] = E{E\[(X - E(X|Y))²|Y\]} = **E\[Var(X|Y)\]**
>
>
>
> Đây là công thức đã được nói sơ qua ở Stat110, lecture 27. Nói chung là không có gì phức tạp, chỉ là ta mở rộng từ định nghĩa của variance Var(X) = EX² - (EX)² sang Var(X|Y) = E\[X²|Y\] - E(X|Y)²
>
>
>
> Hoặc Var(X) = E(\[X - EX\]²) sang Var(X|Y) = E\[(X - E\[X|Y\])²|Y\]
>
>
>
> ---
>
>
>
> Xét term thứ hai: E(E(X|Y) - EX)² = E(g(Y) - EX)²
>
>
>
> E\[g(Y)\] = E\[E(X|Y)\] = EX
>
>
>
> E\[(g(Y) - mean của g(Y)\]²
>
>
>
> = Var\[g(Y)\] = Var\[E(X|Y)\]
>
>
>
>
>
> Như đã nói nhiều lần E(X|Y) là một random variable, thì mean của nó là gì, là E\[E(X|Y)\] mà theo Adam's Law chính là EX:
>
>
>
> Vậy E(E(X|Y) - EX)² chính là E(E(X|Y) - mean của E(X|Y)\])²
>
>
>
> khi đó ta thấy đây là công thức của variance của E(X|Y): Var(E(X|Y))
>
>
>
> ---
>
>
>
> Vậy Var(X) = E(X - E(X|Y))² + E(E(X|Y) - EX)²
>
>
>
> ⇔ Var(X) = E\[Var(X|Y)\] + Var(E(X|Y))
>
>
>
> Chứng minh xong Eve's Law
>
>
>
> ---
>
>
>
> Chứng minh Adam's Law EX = E\[E(X|Y)\]
>
>
>
> X \~ f(x), ví dụ n(0,1) f(x) = (1/√2π) exp(-x²/2).
>
>
>
> EX = ∫xf(x)dx = ∫x(1/√2π) exp(-x²/2)dx
>
>
>
> Xét E(X|Y) = kì vọng của X nhưng tính với phân phối X \~ f(x|Y)
>
>
>
> X \~ n(Y, 1), f(x|Y) = (1/√2π) exp(-(x-Y)²/2).
>
>
>
> E(X|Y) = ∫xf(x|Y)dx = ∫x (1/√2π) exp(-(x-Y)²/2)dx = g(Y)
>
>
>
> g(t) = ∫x (1/√2π) exp(-(x-t)²/2)dx = ∫x f(x|t) dx
>
>
>
> g(Y) = ∫x (1/√2π) exp(-(x-Y)²/2)dx = ∫x f(x|Y) dx
>
>
>
> E(X|Y) = g(Y) = Z
>
>
>
> E\[E(X|Y)\] = E\[Z\] = E\[g(Y)\]
>
>
>
> LOTUS: U, fU(u). EU = ∫ufU(u)du. V = h(U). LOTUS EV = ∫h(u)fU(u)du
>
>
>
> ..= E\[g(Y)\] = ∫g(y)f(y)dy
>
>
>
> = ∫\[∫x f(x|y) dx\] f(y)dy
>
>
>
> = ∫∫x f(x|y) f(y)dy dx
>
>
>
> f(x|y) f(y) = f(x, y): conditional probability theorem
>
>
>
> .. = ∫ x \[∫ f(x,y) dy\] dx
>
>
>
> ∫ f(x, y) dy = f(x)
>
>
>
> = ∫ x f(x) dx = EX
>
>
>
> EX = E\[E(X|Y)\]

📹 Video 1: [Làm sao chứng minh luật Adam EX = EEX|Y? (phần 1)](https://youtu.be/OV40HUr1rCE)

📹 Video 2: [Làm sao chứng minh luật Eve Var(X) = EVar(X|Y) + Var(EX|Y)?](https://www.youtube.com/watch?v=3NWxyJ2ZEG8)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự diễn giải và chứng minh chi tiết từng bước của Eve's Law lẫn Adam's Law với lập luận toán học rõ ràng và chính xác.
>
> **✓ Strengths**
> - Diễn giải cực kỳ chi tiết bản chất của biến ngẫu nhiên E(X|Y) = g(Y) và cách lấy kỳ vọng có điều kiện lồng nhau qua hàm h(y), k(y).
> - Chứng minh số hạng chéo triệt tiêu (bằng 0) rất chặt chẽ thông qua tính chất đưa biến đã biết ra ngoài dấu kỳ vọng có điều kiện.
> - Chứng minh bổ sung Adam's Law (Law of Total Expectation) bằng tích phân liên tục và định lý Fubini rất chính xác và trực quan.
>
> **💡 Deeper notes**
> - Định lý đòi hỏi điều kiện kỳ vọng và phương sai tồn tại hữu hạn (cụ thể là E[X²] < ∞) để các phép tách kỳ vọng và đổi thứ tự tích phân (Fubini) luôn hợp lệ.
> - Ở phần chứng minh Adam's Law, việc đưa ví dụ phân phối chuẩn n(0,1) xen lẫn vào ký hiệu tích phân tổng quát f(x), f(x|y) chỉ đóng vai trò minh họa trực giác, bản chất phép chứng minh của bạn đã là chứng minh tổng quát cho trường hợp liên tục.

**🔗 See also:** [Theorem 7.3.17 — statement: conditioning on a sufficient statistic](./73_methods_of_evaluating_estimators.md#node-aixo4xg) · [Example 10.1.10 — large-sample mixture variances](./101_point_estimation.md#node-slkl4m8) · [Example 10.2.1 — criterion 2: δ-contamination model](./102_robustness.md#node-bazw9hn)

<br>

<a id="node-tvfka2r"></a>

###### Example 4.4.8 — variance calculation via total variance
<sub>Ví dụ 4.4.8 — tính phương sai bằng luật phương sai toàn phần</sub>

<p align="center"><kbd><img src="assets/qirp5x7a0wi.png" width="80%"></kbd></p>

> [!NOTE]
> Áp dụng identity này giúp ta tính VarX của mô hình phân cấp lúc nãy X ~ binomial(n, P)
> P ~ β(α, β)
>
>
>
> Var(X) = Var[E(X|P)] + E[Var(X|P)]
>
>
>
> X|P ~ binomial(n, P) mà binomial n,p thì ta biết có variance là npq
>
>
>
> và mean là np
>
>
>
> ⇨ Var[E(X|P)] = Var(nP) 
>
>
>
> = n²Var(P) | Var(cX) = c² Var(X)
>
>
>
> Với P ~ β(α, β) ⇨ Var(P) = αβ/[(α+β)²(α+β+1)]
>
>
>
> ⇨ n²Var(P) = n² αβ/[(α+β)²(α+β+1)]
>
>
>
> E[Var(X|P)] = E[nP(1-P)]  
>
>
>
> = nE[P(1-P)] 
>
>
>
> Để tính cái này thì dùng lotus thôi (đây là Eg(P) với g(P) = P(1-P)
>
>
>
> E[P(1-P)] = ∫0:1 p(1-p)fP(p)dp
>
>
>
> = ∫0:1 p(1-p) Γ(α+β)/Γ(α)Γ(β) p(1-p) p^(α-1)(1-p)^(β-1)dp
>
>
>
> ....QUAY LẠI SAU

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **50/100** · ✗ Fix first
>
> Ghi chú đã hiểu đúng việc áp dụng công thức Law of Total Variance và tính đúng thành phần Var(E[X|P]), nhưng phần tích phân E[Var(X|P)] bị viết thừa biểu thức p(1-p) và bài toán vẫn đang bị bỏ dở chưa tính ra kết quả cuối cùng.
>
> **🔴 Critical issues**
>
> **1.** *"= ∫0:1 p(1-p) Γ(α+β)/Γ(α)Γ(β) p(1-p) p^(α-1)(1-p)^(β-1)dp"*
>
> Biểu thức tích phân bị nhân lặp lại hai lần cụm p(1-p), khiến bậc của p và (1-p) tăng thêm 1 bậc sai lệch so với hàm mật độ Beta cần quy đổi. Đồng thời, bước giải bị dừng lại ở 'QUAY LẠI SAU' nên chưa hoàn thành tính toán E[Var(X|P)] và Var(X).
>
>
> **🟡 Minor issues**
>
> **1.** *"X ~ binomial(n, P)"*
>
> Ở dòng mở đầu viết X ~ binomial(n, P) là chưa chặt chẽ về mặt ký hiệu, đây là phân phối có điều kiện X|P ~ Binomial(n, P) (mặc dù các dòng dưới bạn đã viết lại đúng điều kiện này).
>
>
> **✓ Strengths**
> - Áp dụng chính xác công thức Eve (Law of Total Variance) để phân rã Var(X).
> - Tính toán thành phần thứ nhất Var(E(X|P)) hoàn toàn chính xác dựa trên tính chất kỳ vọng và phương sai của Beta distribution.
>
> **💡 Deeper notes**
> - Hàm dưới dấu tích phân sau khi gộp p(1-p) với p^(α-1)(1-p)^(β-1) sẽ trở thành p^((α+1)-1)(1-p)^((β+1)-1), chính là kernel của Beta(α+1, β+1), cho phép tích phân thành tỷ số hàm Gamma mà không cần tính tích phân từng phần.

<br>


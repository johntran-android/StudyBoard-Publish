# 2.3.0 Gaussian Distribution

📊 **Progress:** `16` Notes | `35` Screenshots | `16` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**16 note · 5 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Section 2.3 — Motivation for the Gaussian distribution** · Mục 2.3 — Động lực của phân phối Gaussian | |
| 1 | [Gaussian motivation — maximum entropy property](#node-arii2cl)<br><sub>Động lực Gaussian — tính chất entropy cực đại</sub> |  |
| 2 | [Gaussian motivation — central limit theorem](#node-cp5ac1u)<br><sub>Động lực Gaussian — định lý giới hạn trung tâm</sub> |  |
| | **Section 2.3 — Geometry of the Gaussian distribution** · Mục 2.3 — Dạng hình học của phân phối Gaussian | |
| 3 | [Gaussian geometry — quadratic form of the density](#node-ee1i4nk)<br><sub>Hình học Gaussian — dạng toàn phương của hàm mật độ</sub> |  |
| 4 | [Gaussian geometry — symmetry of the covariance matrix](#node-ubkik90)<br><sub>Hình học Gaussian — tính đối xứng của ma trận hiệp phương sai</sub> | [▶ Video 1](https://www.youtube.com/watch?v=B_vTvxb-xfg)<br><sub>Vì sao ma trận hiệp phương sai Gaussian luôn đối xứng?</sub> |
| 5 | [Gaussian geometry — eigendecomposition of covariance matrix](#node-ulmctg7)<br><sub>Hình học Gaussian — phân rã riêng của ma trận hiệp phương sai</sub> | [▶ Video 2](https://www.youtube.com/watch?v=3E3zto9T59Y)<br><sub>Làm sao phân rã trị riêng ma trận hiệp phương sai Gaussian?</sub> |
| 6 | [Gaussian geometry — coordinate transformation into eigenvector basis](#node-c9cpfzj)<br><sub>Hình học Gaussian — đổi tọa độ sang cơ sở vector riêng</sub> | [▶ Video 3](https://www.youtube.com/watch?v=EJiJJy2Vz2k)<br><sub>Vì sao đường đồng mức Gaussian là hình elip theo eigenvector?</sub> |
| 7 | [Gaussian geometry — elliptical contours of constant density](#node-ucnx12w)<br><sub>Hình học Gaussian — đường đồng mức elip của hàm mật độ</sub> |  |
| 8 | [Gaussian geometry — positivity of eigenvalues and positive definiteness](#node-1mvawof)<br><sub>Hình học Gaussian — tính dương của giá trị riêng và tính xác định dương</sub> | [▶ Video 4](https://www.youtube.com/watch?v=JFnEmNLS8qo)<br><sub>Vì sao trị riêng chính là phương sai theo phương vectơ riêng?</sub> |
| | **Section 2.3 — Normalization via coordinate transformation** · Mục 2.3 — Chuẩn hóa qua phép đổi biến tọa độ | |
| 9 | [Gaussian normalization — jacobian of the orthogonal transformation](#node-1j3i0ue)<br><sub>Chuẩn hóa Gaussian — định thức Jacobian của phép đổi biến trực giao</sub> | [▶ Video 5](https://youtu.be/hyT-_Ix70go)<br><sub>Vì sao đổi biến theo vectơ riêng làm các biến độc lập?</sub> |
| 10 | [Gaussian normalization — factorization into independent 1D Gaussians](#node-1vavixz)<br><sub>Chuẩn hóa Gaussian — phân tích thành tích các Gaussian 1 chiều độc lập</sub> |  |
| | **Section 2.3 — Moments of the Gaussian distribution** · Mục 2.3 — Các moment của phân phối Gaussian | |
| 11 | [Gaussian moments — first moment: expectation Ex = μ](#node-tx5105q)<br><sub>Moment Gaussian — moment bậc một: kỳ vọng Ex = μ</sub> |  |
| 12 | [Gaussian moments — second moments: outer product matrix Exxᵀ](#node-b5enpfj)<br><sub>Moment Gaussian — moment bậc hai: ma trận tích ngoài Exxᵀ</sub> |  |
| 13 | [Gaussian moments — evaluating Ezzᵀ via symmetry and eigendecomposition](#node-4n8u0a8)<br><sub>Moment Gaussian — tính Ezzᵀ bằng tính đối xứng và phân rã riêng</sub> |  |
| 14 | [Gaussian moments — covariance matrix covx = Σ](#node-gig7x9a)<br><sub>Moment Gaussian — ma trận hiệp phương sai covx = Σ</sub> |  |
| | **Section 2.3 — Limitations of the Gaussian distribution** · Mục 2.3 — Các hạn chế của phân phối Gaussian | |
| 15 | [Gaussian limitations — quadratic parameter growth and restricted covariances](#node-35ylf7v)<br><sub>Hạn chế Gaussian — số tham số tăng bậc hai và ma trận hiệp phương sai thu gọn</sub> |  |
| 16 | [Gaussian limitations — unimodality restriction and need for latent variables](#node-56jy7fs)<br><sub>Hạn chế Gaussian — giới hạn đơn mốt và nhu cầu sử dụng biến ẩn</sub> |  |

---

<a id="node-dp9al6u"></a>

<br>

<a id="node-arii2cl"></a>

## Gaussian motivation — maximum entropy property
<sub>Động lực Gaussian — tính chất entropy cực đại</sub>

<p align="center"><kbd><img src="assets/ska6rlgua1s.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này ta sẽ nói về Gaussian (hay Normal distribution), là distribution khá quan quen thuộc sau khi học xong Stat110 và Casella. Công thức của case đơn biến hay đa biến thì mình cũng đã đều bíết rồi. Đặc biệt trong chap 1 mình đã derive lại công thức Normal đa biến để hiểu công thức 2.43 rồi.
>
>
>
> Thế thì gs nói đây là distribution hay dùng, và nó xuất hiện trong nhiều bối cảnh. Ví dụ như trong chap 1 mình đã thấy nó chính là **distribution có entropy lớn nhất**.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm đúng tinh thần giới thiệu về phân phối Gaussian và liên hệ tốt với kiến thức đã học ở Chương 1. Bạn chỉ cần chú ý thêm điều kiện ràng buộc khi phát biểu về tính chất cực đại hoá entropy.
>
> **✓ Strengths**
> - Liên hệ chính xác tính chất cực đại hóa entropy (maximum entropy) đã được nhắc đến ở Chương 1.
> - Nắm rõ ngữ cảnh giới thiệu và nhận diện tốt cả hai dạng đơn biến và đa biến của phân phối chuẩn.
>
> **💡 Deeper notes**
> - Phân phối Gaussian chỉ tối đa hóa vi phân entropy (differential entropy) khi có ràng buộc cố định kỳ vọng và phương sai (hoặc ma trận hiệp phương sai trong trường hợp đa biến); nếu không có ràng buộc về phương sai, entropy có thể lớn vô hạn.

**🔗 See also:** [Maximum entropy — derivation: lagrange multipliers for uniform distribution](./16_information_theory.md#node-hhyh07u) · [Differential entropy — problem: maximizing differential entropy under constraints](./16_information_theory.md#node-71bnwai) · [Gaussian normalization — factorization into independent 1D Gaussians](#node-1vavixz) · [3.1.5 Multiple outputs](./315_multiple_outputs.md#node-5d9hd8j)

<br>

<a id="node-cp5ac1u"></a>

### Gaussian motivation — central limit theorem
<sub>Động lực Gaussian — định lý giới hạn trung tâm</sub>

<p align="center"><kbd><img src="assets/rs45bp77mq8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/hogi7vb33l.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nudldnc307.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs Bishop nói một trường hợp nữa mà ta thấy sự xuất hiện của Normal đó là, Central Limit Theorem, còn nhớ trong Stat110 và Casella,
>
> theorem này nói rằng, xét một random sample size n 𝐗1,𝐗2,...𝐗n \~ distribution có mean μ và variance σ² thì sample mean 𝐗̄  sẽ converge in distribution về một normal(μ, σ²/n).
>
>
>
> Và hình ảnh minh họa cho thấy, 𝐗1, ..𝐗n là uniform, và người ta plot giá trị của sample mean 𝐗̄.
>
>
>
> Hiểu như sau. Ban đầu ta sẽ chỉ in 𝐗̄ của sample size N=1: tức là lấy random sample size N = 1 nhiều lần, mỗi lần tính ra 𝐗̄, và plot ra, khi đó có thể thấy distribution của 𝐗̄ cũng chỉ là uniform.
>
>
>
> Nhưng ta làm vậy với N lớn dần thì sẽ thấy distribution của 𝐗̄ dần dần có dạng của normal.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải trực quan chính xác nội dung của Định lý Giới hạn Trung tâm (CLT) cùng minh họa mô phỏng trong sách. Chỉ có một điểm không hoàn toàn chặt chẽ về mặt toán học giải tích xác suất khi viết hội tụ phân phối phụ thuộc vào n.
>
> **🟡 Minor issues**
>
> **1.** *"sample mean  Xbar sẽ converge in distribution về một normal(μ, σ²/n)"*
>
> Về mặt giải tích xác suất chuẩn mực, phân phối giới hạn không thể phụ thuộc vào n (nếu n tiến ra vô cùng thì phương sai σ²/n tiến về 0, tức Xbar hội tụ xác suất về hằng số μ). Phát biểu CLT chuẩn xác định cho biến chuẩn hóa: √n(Xbar - μ)/σ converge in distribution về N(0, 1). Cách viết Xbar ~ N(μ, σ²/n) là cách diễn giải xấp xỉ ứng dụng thường dùng trong thực hành.
>
>
> **✓ Strengths**
> - Liên hệ rất tốt kiến thức nền tảng (Stat110, Casella) với phần trình bày của GS Bishop.
> - Hiểu chính xác cơ chế tạo ra đồ thị mô phỏng phân phối của sample mean bằng cách lấy mẫu lặp lại nhiều lần cho mỗi giá trị N.
>
> **💡 Deeper notes**
> - Sách đề cập cả 'sum' và 'mean' (vì mean chỉ là sum nhân tỉ lệ 1/N nên hình dạng phân phối tương đương).
> - Với phân phối gốc là Uniform[0, 1], tính chất đối xứng qua 0.5 giúp tốc độ hội tụ về Gaussian cực kỳ nhanh: ngay ở N=2 đã tạo thành phân phối tam giác đối xứng, và tới N=10 đã gần như trùng khớp với hàm Gaussian.

**🔗 See also:** [Section 2.5.1 — definition and normalisation of histogram estimator](./25_non_parametric_model.md#node-qmfgqko)

<br>

<a id="node-ee1i4nk"></a>

#### Gaussian geometry — quadratic form of the density
<sub>Hình học Gaussian — dạng toàn phương của hàm mật độ</sub>

<p align="center"><kbd><img src="assets/2m5fz68d47f.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zeqvppzqy8j.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là gs nói rằng phần này ta sẽ cần nhiều kiến thức về matrixmà ông có nói đến trong Appendix C. Tuy nhiên ông khuyến khích người học nên trở nên thành thạo trong việc biến đổi liên quan đến phân phối Normal với các kĩ thuật sẽ nói đến ở đây. Vì như vậy sẽ giúp cho ta có thể hiểu được các mô hình phức tạp hơn giới thiệu trong các chương sau.
>
>
>
> Đầu tiên ta sẽ xem xét khía cạnh hình học của phân phối Gaussian.
>
>
>
> Thế thì, ông nói, đại khái là, phân phối Gaussian sẽ phụ thuộc vào 𝐱 thông qua quadratic form (𝐱 - 𝛍)ᵀ 𝚺⁻¹ (𝐱 - **𝛍**), đặt là Δ². Ý ông nói vậy có nghĩa là, ta thấy trong pdf của multivariate Normal, thì có thể thấy nó phụ thuộc với 𝐱 thông qua cái cụm này, chỉ vậy thôi. Và cụm này, có dạng của zᵀAz, như đã biết trong MIT 1806, gọi là quadratic form (cũng chính là cái mà nếu ta có thể chỉ ra zᵀAz &gt; 0 với mọi z khác 0 thì ta sẽ kết luận A là positive definite matrix đó).
>
>
>
> Rồi, ở đây mình được biết một ý mới, rằng Δ được gọi là Mahalanobis distance của 𝛍 và 𝐱. Và khi 𝚺 là identity matrix 𝐈, thì Δ² trở thành (𝐱 - 𝛍)ᵀ(𝐱 - 𝛍) = ||𝐱 - 𝛍||².
>
>
>
> Cuối cùng, đương nhiên ta cũng hiểu ý cuối, là nếu cái cụm này mà là constant, thì dĩ nhiên hàm pdf Gaussian cũng là constant theo 𝐱.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác, nắm bắt trọn vẹn cả nội dung đoạn văn lẫn trực giác toán học và liên hệ tốt với kiến thức đại số tuyến tính.
>
> **✓ Strengths**
> - Hiểu chính xác vai trò của dạng toàn phương (quadratic form) trong số mũ của hàm mật độ phân phối chuẩn nhiều chiều.
> - Liên hệ rất tốt định nghĩa Mahalanobis distance và trường hợp suy biến về khoảng cách Euclid khi ma trận hiệp phương sai là ma trận đơn vị.
> - Nắm bắt đúng tính chất hình học: các mặt mà dạng toàn phương không đổi thì hàm mật độ xác suất cũng có giá trị không đổi.
>
> **💡 Deeper notes**
> - Để khoảng cách Mahalanobis $\Delta$ thực sự là một metric hợp lệ và các mặt đẳng mật độ tạo thành hình elip (hoặc ellipsoid) đóng, ma trận hiệp phương sai $\mathbf{\Sigma}$ bắt buộc phải đối xứng và xác định dương (positive definite), đảm bảo $\mathbf{\Sigma}^{-1}$ cũng xác định dương.

<br>

<a id="node-ubkik90"></a>

##### Gaussian geometry — symmetry of the covariance matrix
<sub>Hình học Gaussian — tính đối xứng của ma trận hiệp phương sai</sub>

> ▶ **Video 1/5** bắt đầu ở note này (note 4/16) · [Video 2 ↓](#node-ulmctg7) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/cdbd2fg9wmk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mm6rh9dzptk.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì chỗ này gs nói matrix 𝚺 có thể coi như là symmetric (đối xứng), mà không mất tính tổng quát vì **mọi thành phần bất đối xứng đều bị biến mất bởi exponent**. Là sao ta?
>
>
>
> Hiểu thế này: Một matrix 𝐀 được gọi là đối xứng khi 𝐀ᵀ = 𝐀 (𝐀 tranpose, chuyển vị, bằng chính nó). Còn nếu 𝐀ᵀ = -𝐀 thì nó gọi là anti-symmetric matrix.
>
>
>
> Thế thì giả sử ta xét một matrix 𝐀 bình thường (bất kì, bằng cách biến đổi chút ta sẽ có:
>
>
>
> 𝐀 = (1/2)𝐀 + (1/2)𝐀
>
>
>
> = (1/2)𝐀 + (1/2)𝐀ᵀ + (1/2)𝐀 - (1/2)𝐀ᵀ
>
>
>
> = (1/2)(𝐀 + 𝐀ᵀ) + (1/2)(𝐀 - 𝐀ᵀ)
>
>
>
> Khi đó ta có (1/2)(𝐀 + 𝐀ᵀ) là matrix đối xứng, vì (1/2)(𝐀 + 𝐀ᵀ)ᵀ = (1/2)(𝐀ᵀ + 𝐀) = (1/2)(𝐀 + 𝐀ᵀ)
>
>
>
> Còn (1/2)(𝐀 - 𝐀ᵀ) là matrix anti-symmetric vì (1/2)(𝐀 - 𝐀ᵀ)ᵀ = (1/2)(𝐀ᵀ - 𝐀) = -(1/2)(𝐀 - 𝐀ᵀ)
>
>
>
> Như vậy có thể hiểu mọi matrix 𝚺 bất kì đều có thể thể hiện bởi tổng của một matrix symmetric và một matrix anti-symmetric.
>
>
>
> Thế thì như vậy, nếu ta xét 𝚺 trong Gaussian là matrix bất kì, thì cái cụm quadratic form sẽ trở thành (𝐱 - 𝛍)ᵀ 𝚺⁻¹ (𝐱 - 𝛍)
>
>
>
> = (𝐱 - 𝛍)ᵀ \[𝚺⁻¹\_sym + 𝚺⁻¹\_asym\] (𝐱 - 𝛍)
>
>
>
> = (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_sym (𝐱 - 𝛍) + (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍)
>
>
>
> ---
>
>
>
> 𝐗ét hạng tử thứ hai:
>
>
>
> (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍)
>
>
>
> như đã biết, quadratic form thì là một scalar, nên:
>
>
>
> (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍) = \[(𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍)\]ᵀ
>
>
>
> ⇔ (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍) = (𝐱 - 𝛍)ᵀ (𝚺⁻¹\_asym)ᵀ (𝐱 - 𝛍)
>
>
>
> ⇔ (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍) = (𝐱 - 𝛍)ᵀ (-𝚺⁻¹\_asym) (𝐱 - 𝛍)
>
>
>
> ⇔ (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍) = -(𝐱 - 𝛍)ᵀ (𝚺⁻¹\_asym) (𝐱 - 𝛍)
>
>
>
> Như vậy, nếu coi vế trái là c thì ta có c = -c, suy ra c = 0.
>
>
>
> Vậy (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍) = 0
>
>
>
> ⇨ (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_sym (𝐱 - 𝛍) + (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_asym (𝐱 - 𝛍)
>
>
>
> = (𝐱 - 𝛍)ᵀ 𝚺⁻¹\_sym (𝐱 - 𝛍)
>
>
>
> ---
>
>
>
> Chứng minh nghịch đảo của matrix đối xứng cũng đối xứng (cũng là Ex 2.22):
>
>
>
> Rất dễ: 𝐀𝐀⁻¹ = 𝐈, và 𝐀ᵀ = 𝐀
>
>
>
> Cần chứng minh (𝐀⁻¹)ᵀ = 𝐀⁻¹:
>
>
>
> 𝐀𝐀⁻¹ = 𝐈 ⇔ (𝐀𝐀⁻¹)ᵀ = 𝐈ᵀ
>
>
>
> ⇔ (𝐀⁻¹)ᵀ𝐀ᵀ = 𝐈 (do 𝐈ᵀ = 𝐈)
>
>
>
> ⇔ (𝐀⁻¹)ᵀ𝐀 = 𝐈 (do 𝐀ᵀ = 𝐀)
>
>
>
> Lặp lại tương tự với 𝐀⁻¹𝐀 = 𝐈, ta cũng sẽ có 𝐀(𝐀⁻¹)ᵀ = 𝐈
>
>
>
> Từ đó suy ra 𝐀⁻¹ = (𝐀⁻¹)ᵀ và suy ra 𝐀⁻¹ đối xứng
>
>
>
> ---
>
>
>
> Do đó, dù có xét 𝚺 có không đối xứng thì quadratic form (𝐱 - 𝛍)ᵀ 𝚺⁻¹ (𝐱 - 𝛍) cũng chỉ còn lại phần đối xứng của nó. Thành ra gs mới nói là ta coi 𝚺 là matrix đối xứng mà không sợ mất tính tổng quát (loss of generality). Và cũng coi như đã làm bài tập 2.17

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=B_vTvxb-xfg)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải quyết trọn vẹn và chính xác từng bước của Bài tập 2.17 cũng như chứng minh bổ trợ trong Bài tập 2.22.
>
> **✓ Strengths**
> - Phân tích chuẩn xác việc phân rã ma trận vuông bất kỳ thành tổng của phần đối xứng và phản đối xứng (anti-symmetric).
> - Chứng minh rõ ràng dạng toàn phương (quadratic form) của ma trận phản đối xứng bằng 0 dựa trên tính chất vô hướng (scalar) và phép chuyển vị.
> - Tự chứng minh hoàn chỉnh bài tập 2.22 (nghịch đảo của ma trận đối xứng cũng là ma trận đối xứng) với lập luận chặt chẽ.
>
> **💡 Deeper notes**
> - Để phân rã $A = \frac{1}{2}(A + A^T) + \frac{1}{2}(A - A^T)$, điều kiện ngầm định là ma trận $A$ phải là ma trận vuông (điều này luôn thỏa mãn với ma trận hiệp phương sai $\mathbf{\Sigma}$ kích thước $D \times D$).
> - Từ đẳng thức $(A^{-1})^T A = I$, bạn có thể nhân cả hai vế bên phải với $A^{-1}$ để lập tức suy ra $(A^{-1})^T = A^{-1}$ dựa trên tính duy nhất của ma trận nghịch đảo, mà không nhất thiết phải xét thêm chiều $A (A^{-1})^T = I$.

**🔗 See also:** [Ex 2.17 + 2.22 Symmetry of Gaussian Precision Matrix](./26_excercises.md#node-30i8g3x)

<br>

<a id="node-ulmctg7"></a>

###### Gaussian geometry — eigendecomposition of covariance matrix
<sub>Hình học Gaussian — phân rã riêng của ma trận hiệp phương sai</sub>

> ▶ **Video 2/5** bắt đầu ở note này (note 5/16) · [↑ Video 1](#node-ubkik90) · [Video 3 ↓](#node-c9cpfzj) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/efqvqjj52w5.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/z8rhl3g1q7k.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ryfo2t3dg9a.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, nhờ MIT 1806 cũng như kiến thức về đại số tuyến tính mà gs Bishop cung cấp ở appendix C, ko có gì khó hiểu ở đoạn này. Là như vầy:
>
>
>
> Như đã biết, nếu gọi 𝐮i và λi, i = 1,....D là các eigenvector và eigenvalue tương ứng của 𝚺, thì vì định nghĩa của eigenvector/value, ta có Σ𝐮i = λi𝐮i.
>
>
>
> Nhưng với Σ, là matrix số thực, và đối xứng thì ta cũng biết rằng nó có tính chất đặc biệt hơn đó là mọi eigenvalue sẽ đều là số thực, và tồn tại, có thể chọn một bộ eigenvector orthogonal, và bộ vector này đương nhiên là độc lập nhau, nhưng hơn thế nữa, nó còn đủ số lượng (theo cách nói của gs Strang trong MIT 1806: matrix đối xứng 𝐀 shape nxn, luôn có đủ n eigenvector độc lập, và điều này có nghĩa là chúng sẽ đủ sức tạo một basis của Rⁿ) để tạo một basis của R^D, hay, nói cách khác: span được toàn bộ R^D.
>
> Và cũng nên tự hiểu là chúng được normalize để có unit norm (length = 1), để vừa orthogonal + unit norm = orthonormal. Tóm lại, với Σ, các eigenvector 𝐮i của chúng có tính chất:
>
>
>
> Unit norm ⇨ ||𝐮i|| = 1, cũng là ||𝐮i||² = 1 ⇔ 𝐮iᵀ𝐮i = 1.
>
>
>
> Orthogonal: 𝐮iᵀ𝐮j = 0, i ≠ j → đây chính là 2.46
>
>
>
> Và như trong MIT18.06 đã học, ta gom 𝐮i thành các cột của matrix 𝐔 thì 𝐔 là một orthogonal matrix: 𝐔ᵀ𝐔 = 𝐔𝐔ᵀ = I ⇨ 𝐔ᵀ = 𝐔⁻¹.
>
>
>
> Thế thì công thức 2.48 là sao?
>
>
>
> Là vầy: Bản chất là từ các equation 𝚺𝐮1 = λ1𝐮1, 𝚺𝐮2 = λ2𝐮2, ...𝚺𝐮D = λD𝐮D.
>
>
>
> Thì nếu ta gom các 𝐮1,...𝐮D thành các cột của matrix 𝐔 nói trên, và λ1𝐮1, λ2𝐮2,...là các cột của matrix 𝐕 khi đó, dựa vào góc nhìn thứ 3 khi nhân hai matrix 𝐀𝐁: cột j của 𝐀𝐁 = linear combination các cột của 𝐀 bởi bộ hệ số là cột j của 𝐁, thì ta sẽ thấy ngay rằng hệ các phương trình trên có thể được thể hiện compact bởi: 𝚺𝐔 = 𝐕.
>
>
>
> Và tương tự, cũng dựa vào góc nhìn đó, ta sẽ thấy cột j của 𝐕, tức λj 𝐮j chính là linear combination các cột 𝐮1,..uD với bộ hệ số là 0,0...1,..0 với số 1 nằm ở vị trí thứ j, Để từ đó có thể thấy 𝐕 = 𝐔 diag(λ1,..λD), đặt diag(λ1,..λD) = 𝚲, ta có:
>
>
>
> Vậy 𝚺𝐔 = 𝐔𝚲, đây chính là identity của phân rã eigenvalue (eigenvalue decomposition).
>
>
>
> Rồi, vì 𝐔ᵀ = 𝐔⁻¹, nên nhân bên phải hai vế cho 𝐔ᵀ, ta có 𝚺 = 𝐔 𝚲 𝐔ᵀ.
>
>
>
> Tiếp, với phân tích cái vế phải, theo góc nhìn là nhân hai matrix: (𝐔 𝚲) với 𝐔ᵀ theo góc nhìn thứ 4: tổng các rank 1 matrix. Theo góc nhìn đó, giả sử ta có 𝐀𝐁, thì có thể xem nó là tổng các rank 1 matrix tạo bởi \[cột j của 𝐀\] outer product \[hàng j của 𝐁\], j = 1,2,...
>
>
>
> Nên 𝚺 = Σj=1:D \[cột j của 𝐔𝚲\] outer product \[hàng j của 𝐔ᵀ\]
>
>
>
> Mà cột j của 𝐔𝚲 chính là λj𝐮j. và hàng j của 𝐔ᵀ thì cũng là \[cột j của 𝐔 lật ngang lại\], tức \[cột j của 𝐔\]ᵀ, hay 𝐮jᵀ. Vậy 𝚺 = Σj=1:D λj𝐮j𝐮jᵀ, → 2.48.
>
>
>
> (giải thích dài dòng để hiểu bản chất)
>
>
>
> Hoàn toàn tương tự với 𝚺⁻¹: Ta dùng kiến thức, nếu 𝐮,λ là eigenvector/value của 𝐀 thì 𝐮, 1/λ chính là eigenvector/value của 𝐀⁻¹ (đương nhiên để 𝐀⁻¹ tồn tại thì λ phải khác 0). Nên eigenvalue và vector của 𝚺⁻¹ chính là 𝐮1, 1/λi, i=1,2...D.
>
>
>
> Nên áp dụng lập luận tương tự, ta sẽ thấy 𝚺⁻¹ = Σj=1:D 𝐮j𝐮jᵀ/λj

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=3E3zto9T59Y)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích cặn kẽ và chính xác bản chất đại số tuyến tính của phân rã phổ (spectral decomposition) từ các góc nhìn nhân ma trận của Strang (MIT 18.06).
>
> **✓ Strengths**
> - Diễn giải trực quan và chặt chẽ cách gom phương trình trị riêng thành dạng ma trận ΣU = UΛ.
> - Sử dụng chính xác góc nhìn tích ngoài (outer product) để chứng minh dạng khai triển ma trận hạng 1 của Σ và Σ⁻¹.
> - Nắm vững định lý phổ (Spectral Theorem) cho ma trận thực đối xứng và điều kiện trực chuẩn của hệ vector riêng.
>
> **💡 Deeper notes**
> - Đối với ma trận hiệp phương sai Σ của một phân phối chuẩn đa biến không suy biến (non-degenerate Gaussian), ma trận không chỉ khả nghịch (λ ≠ 0) mà còn là xác định dương (positive definite), tức mọi λ_i > 0.

<br>

<a id="node-c9cpfzj"></a>

###### Gaussian geometry — coordinate transformation into eigenvector basis
<sub>Hình học Gaussian — đổi tọa độ sang cơ sở vector riêng</sub>

> ▶ **Video 3/5** bắt đầu ở note này (note 6/16) · [↑ Video 2](#node-ulmctg7) · [Video 4 ↓](#node-1mvawof) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/tpqdysnql6.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bjy16glpx1.png" width="80%"></kbd></p>

> [!NOTE]
> Thay 𝚺⁻¹ = Σj=1:D 𝐮j𝐮jᵀ/λj vào (𝐱 - 𝛍)ᵀ 𝚺⁻¹ (𝐱 - 𝛍) ta có:
>
>
>
> = (𝐱 - 𝛍)ᵀ \[Σj 𝐮j𝐮jᵀ/λj\] (𝐱 - 𝛍)
>
>
>
> = Σj \[(𝐱 - 𝛍)ᵀ𝐮j𝐮jᵀ(𝐱 - 𝛍)/λj\] | đưa (𝐱 - 𝛍)ᵀ và (𝐱 - 𝛍) vào trong tổng.
>
>
>
> Đặt yj = (𝐱 - 𝛍)ᵀ𝐮j (cũng là 𝐮jᵀ(𝐱 - 𝛍) vì cái này là scalar), ta có:
>
>
>
> = Σj (yjᵀyj/λj) = Σj (yj²/λj) → 2.51
>
>
>
> Thế thì với y1 = (𝐱 - 𝛍)ᵀ𝐮1, y2 = (𝐱 - 𝛍)ᵀ𝐮2,...mình có thể thấy: y1 = dot product của 𝐱 - 𝛍 với 𝐮1, y2 là dot product của 𝐱 - 𝛍 với 𝐮2,...thì với việc gs Bishop đặt 𝐔 là matrix có các hàng là 𝐮1, 𝐮2,...để rồi 𝐔ᵀ là matrix có các cột là 𝐮1, 𝐮2... Thì ta sẽ thấy 𝐲 = (y1, y2...)ᵀ chính là 𝐔(𝐱-𝛍).  
>
>
>
> ⇨ 𝐲 = 𝐔(𝐱 - 𝛍)
>
>
>
> ---
>
>
>
> Rồi, chỗ này dùng kiến thức về **change of basis** đã học trong MIT 1806: Ôn lại nhanh:
>
>
>
> Trong MIT 1806, bài linear transformation, đại khái là mình đã học rằng, một phép biến đổi T(.) được gọi là linear transformation là khi nó thỏa mãn: T(c𝐮 + d𝐯) = cT(𝐮) + dT(𝐯) (c, d là scalar, u, v là vector) Và vì A(c𝐮 + d𝐯) = cA𝐮 + dA𝐯, nên quả thật việc nhân A với vector 𝐱, chính là một phép biến đổi tuyến tính. T(𝐱) = A𝐱.
>
>
>
> Thế thì sau đó gs mới nói về việc, giả sử có một linear transformation T(.), thì làm sao xác định matrix A đại diện cho nó? Tức là, giả sử ta có vector 𝐱 trong input basis v's, và kết quả T(𝐱) trong output basis u's, thì làm sao tìm A khiến T(𝐱) = A𝐱. Câu trả lời là lập luận như sau:
>
>
>
> Gọi **v1**,...**vn** là các basis của input space. Thì tọa độ của 𝐱 đang được thể hiện theo (linear combination của) basis này, có nghĩa là, 𝐱 = x1**v1** + x2**v2** + ...xn**vn** = Σi xi**vi** (x1,x2...là các tọa độ của 𝐱)
>
>
>
> Thế thì, T(𝐱), có tọa độ trong output basis T(𝐱)1, T(𝐱)2,...T(𝐱)m:
>
>
>
> T(𝐱) = Σj=1:m T(𝐱)j \* 𝐮j
>
>
>
> Và T(𝐱) = A𝐱 = Σi=1:n xi 𝐚i
>
>
>
> ⇨ Σi=1:n xi 𝐚i = Σj=1:m T(𝐱)j \* 𝐮j
>
>
>
> vì T(.) là linear transformation, nên T(𝐱) = T(Σi=1:n xi𝐯i) = Σi=1:n xi T(𝐯i).
>
>
>
> ⇔ Σi=1:n xi 𝐚i = Σj=1:m { \[Σi=1:n xi T(𝐯i)\]j 𝐮j }
>
>
>
> 𝐗ét \[Σi=1:n xi T(𝐯i)\]j có nghĩa là linear combine các T(𝐯1), T(𝐯2).. với hệ số x1,x2.., được một vector, rồi lấy phần tử thứ j của nó. Thì cái này cũng y như lấy phần tử thứ j của T(𝐯1), T(𝐯2),...rồi linearly combine với hệ số x1,x2...
>
>
>
> ⇨ \[Σi=1:n xi T(𝐯i)\]j = Σi=1:n xi T(𝐯i)j
>
>
>
> ...⇔ Σi=1:n xi 𝐚i = Σj=1:m { \[Σi=1:n xi T(𝐯i)j\] 𝐮j }
>
>
>
> Tiếp, xét cụm \[Σi=1:n xi T(𝐯i)j\] 𝐮j ở bên trong tổng j. ta có thể đưa 𝐮j vào trong tổng i, vì nó chỉ là thừa số chung:
>
>
>
> ⇨ \[Σi=1:n xi T(𝐯i)j\] 𝐮j = Σi=1:n \[xi T(𝐯i)j 𝐮j\]
>
>
>
> ...⇔ Σi=1:n xi 𝐚i = Σj=1:m { \[Σi=1:n xi T(𝐯i)j 𝐮j\] }
>
>
>
> Tiếp, ta đang có dạng Tổng j của tổng i, có quyền swap hai dấu tổng:
>
>
>
> ...⇔ Σi=1:n xi 𝐚i = Σi=1:n { Σj=1:m \[xi T(𝐯i)j 𝐮j\] }
>
>
>
> Đến đây xét cái tổng Σj=1:m \[xi T(𝐯i)j 𝐮j\], có quyền đưa xi ra ngoài:
>
>
>
> ⇔ Σi=1:n xi 𝐚i = Σi=1:n xi { Σj=1:m \[ T(𝐯i)j 𝐮j\] }
>
>
>
> Như vậy tới đây có thể suy ra:
>
>
>
> ⇨ 𝐚i = Σj=1:m T(𝐯i)j 𝐮j
>
>
>
> Và từ đó ta có quy tắc xây dựng matrix A đại diện cho phép biến đổi tuyến tính T(𝐱) từ 𝐱 trong input space basis 𝐯's sang T(𝐱) trong output space basis 𝐮's:
>
>
>
> Biến đổi các basis 𝐯i's và thể hiện chúng trong tọa độ basis 𝐮's. Khi đó tọa độ của T(𝐯1),..T(𝐯n) chính là là hệ số các cột của A.
>
>
>
> ---
>
>
>
> Từ đó ta xét phép biến đổi identity: Tức T(𝐱) = 𝐱:
>
>
>
> Vì đã nói cột i của A là tọa độ của T(𝐯i) trong basis u's, nên: \
> \
> T(𝐯i) = linear combination các 𝐮1,...𝐮m bởi các hệ số là cột i của A, đặt 𝐔 là matrix các cột 𝐮1,..𝐮m thì ta có T(𝐯i) = 𝐔 \[cột i của A\]
>
>
>
> 𝐗ét phép biến đổi identity: T(𝐯i) = 𝐯i. Ta có:
>
>
>
> 𝐯i = 𝐔\[cột i của A\], i = 1,..n 
>
>
>
> Gom 𝐯1, 𝐯2...𝐯n thành các cột của V, thì 𝐯i = 𝐔\[cột i của A\], i = 1,..n chính là V = 𝐔A
>
>
>
> Và nhân hai vế cho 𝐔⁻¹: 𝐔⁻¹V = A, đây chính là công thức của "change of basis" / matrix chuyển cơ sở từ cơ sở v's sang cơ sở u's: A = 𝐔⁻¹V.
>
>
>
> 𝐗ét một case đặc biệt, khi input basis là standard basis: 𝐯1, 𝐯2,... = 𝐞1, 𝐞2,...Hay cũng là V = I. Ta sẽ có:
>
>
>
> A = 𝐔⁻¹ I = 𝐔⁻¹. Từ đây giúp kết luận, khi có **x là vector có tọa độ trong standard basis**, thì A𝐱 = 𝐔⁻¹ 𝐱, chính là động tác tính ra tọa độ của nó trong basis 𝐮's.
>
>
>
> ---
>
>
>
> Rồi, quay lại công thức y = 𝐔(𝐱-𝛍):
>
>
>
> Đầu tiên chú ý là trong phần ôn lại ở trên, mình nói 𝐔 là matrix tạo bởi các **cột** là các basis u's.
>
>
>
> Còn trong bài này, 𝐔 ở đây được gs Bishop định nghĩa là là matrix có các các hàng là các orthogonal eigenvector 𝐮i. Như vậy 𝐔ᵀ là orthogonal matrix, có các cột là orthogonal eigenvector ui. Và với orthogonal matrix 𝐐 thì 𝐐ᵀ = 𝐐⁻¹, nên (𝐔ᵀ)ᵀ = (𝐔ᵀ)⁻¹ ⇔ 𝐔 = (𝐔ᵀ)⁻¹
>
>
>
> ⇨ 𝐲 = 𝐔(𝐱-𝛍) = (𝐔ᵀ)⁻¹(𝐱-𝛍)
>
>
>
> Và phần ôn lại ở trên giúp ta hiểu rõ bản chất của cái này chính là:
>
>
>
> Chuyển tọa độ của 𝐱 (sau khi shift bởi μ𝐱) từ cơ sở chuẩn (basis e's) sang hệ tọa độ cơ sở là các cột của 𝐔ᵀ, chính là 𝐮i = các eigenvector của 𝚺!
>
>
>
> Hơn nữa, với 𝐔ᵀ là orthogonal matrix,  (để rồi 𝐔 = (𝐔ᵀ)⁻¹) thì 𝐔ᵀ𝐔 = 𝐔ᵀ (𝐔ᵀ)⁻¹ = 𝐈, điều này cho thấy 𝐔 cũng là orthogonal matrix. Và ta biết với orthogonal matrix, thì phép biến đổi bởi nó thực chất là phép xoay trục
>
>
>
> Như vậy có 2 ý quan trọng cần hiểu rút ra từ phân tích trên:
>
>
>
> i) y = 𝐔(𝐱-𝛍) = (𝐔ᵀ)⁻¹(𝐱-𝛍) có bản chất là: chuyển tọa độ của (𝐱-𝛍) từ basis e's sang basis tạo bởi các cột của 𝐔ᵀ, chính là các vector 𝐮i, là eigenvector của 𝚺.
>
>
>
> ii) Và 𝐔ᵀ là orthogonal matrix thì 𝐔 cũng vậy, nên đây cũng là **phép xoay hệ trục tọa độ**.
>
>
>
> Gom lại hai ý này, ta sẽ hình dung bản chất chỉ là tính lại tọa độ của 𝐱-𝛍 bằng cách xoay trục tọa độ song song với các eigenvector của 𝚺.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=EJiJJy2Vz2k)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn không chỉ biến đổi tường minh công thức mà còn kết nối rất sâu sắc với bản chất đổi cơ sở (change of basis) trong đại số tuyến tính.
>
> **✓ Strengths**
> - Khai triển đại số từ dạng toàn phương ra tổng bình phương chuẩn hóa rất chính xác và rõ ràng.
> - Tự chứng minh lại công thức ma trận chuyển cơ sở từ định nghĩa biến đổi tuyến tính một cách chặt chẽ theo góc nhìn MIT 18.06.
> - Hiểu rõ sự khác biệt giữa ma trận xếp vector theo cột và cách Bishop định nghĩa ma trận U xếp theo hàng, từ đó suy luận chính xác U = (U^T)^(-1).
>
> **💡 Deeper notes**
> - Về mặt hình học, ma trận trực giao (orthogonal matrix) đại diện cho phép quay (rotation) khi det(U) = 1, hoặc kết hợp giữa phép quay và phép phản xạ (reflection) qua một siêu phẳng khi det(U) = -1. Ta thường có thể chọn chiều các vector riêng để đảm bảo đây là phép quay thuần túy (thuộc nhóm SO(D)).

**🔗 See also:** [Effective parameters γ — likelihood contours in eigenvector coordinates](./353_effective_number_of_parameters.md#node-2wanjgv)

<br>

<a id="node-ucnx12w"></a>

###### Gaussian geometry — elliptical contours of constant density
<sub>Hình học Gaussian — đường đồng mức elip của hàm mật độ</sub>

<p align="center"><kbd><img src="assets/74bjy2kdpz.png" width="80%"></kbd></p>

> [!NOTE]
> Nhờ việc phân tích ở note trước, ta có thể hiểu đoạn sau: Đại ý là như trước đây đã nói, pdf của multivariate Gaussian sẽ phụ thuộc 𝐱 chỉ thông qua cái cụm quadratic form (𝐱-𝛍)ᵀ 𝚺⁻¹ (𝐱-𝛍), nên dĩ nhiên tập hợp các điểm 𝐱 trong input space sao cho cụm này bằng constant, thì tương ứng sẽ chính là những điểm có cùng mật độ xác suất pdf.
>
>
>
> Thế thì xét một tập hợp như vậy: (𝐱-𝛍)ᵀ 𝚺⁻¹ (𝐱-𝛍) = constant c, thì như vừa nói sẽ tương ứng với một level set (tập các điểm của f(𝐱|𝛍, **Σ**), hay N(𝐱|𝛍, **Σ**)), câu hỏi đặt ra là nó có hình dạng thế nào.
>
>
>
> Thế thì như note trước, (𝐱-𝛍)ᵀ 𝚺⁻¹ (𝐱-𝛍) = constant c
>
>
>
> ⇔ Σj (yj²/λj) = c
>
>
>
> Ta sẽ xét trong case 2 chiều, tức D=2, 𝐱 là vector (x1,x2)ᵀ, nó sẽ là:
>
>
>
> y1² / λ1 + y2² / λ2 = c
>
>
>
> Còn nhớ cấp hai đã học, phương trình của đường ellips trong mặt phải xOy là x²/a² + y²/b² = 1. (a, b gọi là độ dài bán trục lớn và nhỏ). Thì chia hai vế cho c, (1) ⇔ y1² / cλ1 + y2² / cλ2 = 1. Cho thấy **level set này chính là một hình elipse**.
>
>
>
> y là tọa độ của 𝐱-𝛍 trong hệ trục tọa độ eigenvector 𝐮1, 𝐮2.
>
>
>
> Vậy tọa độ của tâm ellipse, là 0,0 trong hệ trục này, chính là ứng với điểm nào trong hệ tọa độ gốc (basis e's)?
>
>
>
> Dùng công thức chuỷển ngược lại thôi: Nãy ta dùng (𝐔ᵀ)⁻¹ để chuyển từ basis e's về basis eigenvector u's thì ((𝐔ᵀ)⁻¹)⁻¹ = 𝐔ᵀ sẽ chuyển ngược lại: đương nhiên 𝐔ᵀ𝟎 (ý là 𝐔 tranpose nhân vector zero 𝟎) cũng bằng 𝟎, Nhưng sau đó ta sẽ phải shift lại: + 𝛍: 𝟎 + 𝛍 = 𝛍 Vậy, tâm của ellipse chính là tại 𝐱 = 𝛍 trong hệ tọa độ ban đầu.
>
>
>
> Còn trục của ellipse? Như đã nói, chính là hai vector 𝐮1, 𝐮2.
>
>
>
> Tóm lại, đường đồng mức của Gaussian (level set, nơi có giá trị hàm pdf bằng nhau) trong case 2D, sẽ chính là một đường elipse có trục trùng với phương của các eigenvector của Σ, và tâm thì nằm tại 𝛍
>
>
>
> Khái quát lên n-D, nó là ellipsoid trong không gian n chiều, cũng có tâm tại 𝛍 và trục trùng với eigenvector.
>
>
>
> ---
>
>
>
> Trong hình 2.7, gs vẽ level set với của pdf với level ứng với exp(-1/2) (chú ý, tự hiểu là giá trị pdf là \[hằng số gì đó (normalizing constant)\] exp(-1/2), chứ ko phải pdf = exp(-1/2) nhé)
>
>
>
> Ta có exp {(-1/2)\[y1² / λ1 + y2² / λ2\]} = exp(-1/2)
>
>
>
> (chú ý, đầu giờ chỉ nói đến cái cụm quadratic form nhưng khi bỏ vào exp() của hàm pdf của Normal thì trước cái cụm quadratic form phải có dấu trừ)
>
>
>
> ⇔ y1² / λ1 + y2² / λ2 = 1
>
>
>
> và ông vẽ cái đường màu đỏ chính là hình ellipse với a = √λ1, b = √λ2

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu cặn kẽ bản chất hình học của hàm mật độ Gaussian nhiều chiều từ dạng toàn phương đến hệ tọa độ riêng và giải thích chính xác đường ellipse trong Hình 2.7.
>
> **✓ Strengths**
> - Giải thích rất trực quan và chính xác cách chuyển dạng toàn phương về phương trình chính tắc của ellipse thông qua hệ tọa độ trục riêng (eigenbasis).
> - Hiểu đúng ý nghĩa giá trị exp(-1/2) trong Hình 2.7 tương ứng với giá trị dạng toàn phương bằng 1, dẫn đến bán trục có độ dài là căn bậc hai của các trị riêng (sqrt(lambda_i)).
> - Lập luận chặt chẽ về việc tịnh tiến tâm ellipse về mu trong hệ tọa độ gốc.
>
> **💡 Deeper notes**
> - Để mặt đồng mức thực sự là một hình ellipse (hoặc ellipsoid trong n chiều), ma trận hiệp phương sai Sigma phải là ma trận xác định dương (tất cả các trị riêng lambda_i > 0), như được nhắc đến trong đoạn text của tài liệu gốc: 'If all of the eigenvalues lambda_i are positive'.

<br>

<a id="node-1mvawof"></a>

###### Gaussian geometry — positivity of eigenvalues and positive definiteness
<sub>Hình học Gaussian — tính dương của giá trị riêng và tính xác định dương</sub>

> ▶ **Video 4/5** bắt đầu ở note này (note 8/16) · [↑ Video 3](#node-c9cpfzj) · [Video 5 ↓](#node-1j3i0ue) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/ubfq8ck4isc.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/cy3sybz4j2u.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/53g0mdlgf1m.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/j37un8cjv8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ptkc8bwpz5l.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, đại ý là, covariance matrix của phân phối multivarate Normal, tức 𝚺 có một đặc điểm nhằm đảm bảo rằng phân phối này được define đúng (**well defined**). Đó là **mọi eigenvalues của** 𝚺 **đều dương.**
>
>
>
> Vì sao? Ở đây có một ý rất hay mà gs Bishop không nói kĩ: Như trong note trước, ta đã hiểu cái level set (đường đồng mức của hàm 2D Gaussian là một đường ellipse) ứng với exp(-1/2) có tâm tại 𝛍 và có trục ellipse theo phương của các eigenvector với độ dài bán trục là √λ1 và √λ2.
>
>
>
> Thì như vậy ta sẽ nhận thấy một sự thật rằng: λi chính là phản ánh **mức độ phân tán** (**spreading**) **của pdf theo phương eigenvector** 𝐮i, và đó chính là gì: và như vậy, nó phản ánh **variance theo phương u**i.
>
>
>
> ---
>
>
>
> HIểu nôm na về mặt hình học là vậy, còn ta sẽ **lập luận lại từ định nghĩa của Covariance matrix**:
>
>
>
> Ở đây tạm quay lại kí hiệu chuẩn toán với việc dùng 𝐗 viết hoa để chỉ random variable vector 𝐗. (𝛍, hay 𝐮 thì cũng là vector như là vector fixed value, không phải random variable)
>
>
>
> Theo định nghĩa, 𝚺 = Cov(𝐗, 𝐗) = E\[(𝐗 - 𝛍)(𝐗 - 𝛍)ᵀ\]
>
>
>
> (covariance của hai random variable 𝐗, Y: Cov(𝐗,Y) = E\[(𝐗-E𝐗)(Y-EY)\])
>
>
>
> Thế thì ta gọi λ và 𝐮 là eigenvalue và eigenvector của 𝚺, ta có 𝚺𝐮 = λ𝐮.
>
>
>
> ⇔ 𝐮ᵀ𝚺𝐮 = 𝐮ᵀλ𝐮 (nhân trái hai vế cho 𝐮ᵀ (𝐮 transpose))
>
>
>
> ⇔ 𝐮ᵀ𝚺𝐮 = λ𝐮ᵀ𝐮 (λ là scalar, move tự do)
>
> \
> ⇔ 𝐮ᵀ𝚺𝐮 = λ (vì ta đang luôn làm việc với bộ eigenvector orthogonal và unit norm → 𝐮ᵀ𝐮 = ||𝐮||² = 1)
>
>
>
> ⇔ 𝐮ᵀ E\[(𝐗-𝛍)(𝐗-𝛍)ᵀ\] 𝐮 = λ
>
>
>
> Thế thì E\[...\] là kì vọng là liên quan đến random variable vector 𝐗, nên 𝐮 chỉ là vector fixed value, hay constant, đưa vào kì vọng nhờ tính linearity: E\[c𝐗\] = cE\[𝐗\]
>
>
>
> ⇔ E\[𝐮ᵀ(𝐗-𝛍)(𝐗-𝛍)ᵀ𝐮\] = λ
>
>
>
> Tới đây, ta đặt Z = (𝐗 - 𝛍)ᵀ𝐮 **⇨** E\[ZᵀZ\] = E\[Z²\] = λ
>
>
>
> ---
>
>
>
> Vậy λ = E\[Z²\] Và từ đây suy ra hai thứ:
>
>
>
> Nhưng trước tiên cần hiểu Z **cũng là một random variable** (scalar, ko phải random vector).
>
>
>
> Z = (𝐗- 𝛍)ᵀ𝐮, chính là áp hàm g(𝐱) = (𝐱-𝛍)ᵀ𝐮 lên random variable vector 𝐗, đương nhiên, theo Stat110, thầy Joe đã luôn nhắc ta khi áp một hàm số lên một random variable (vector) ta luôn được một random variable (vector) mới), do đó ta có được random variable scalar Z. Sở dĩ phải nói vậy là vì nhờ đó mới bàn tới kì vọng / trung bình của Z: E\[Z²\], chứ nếu Z ko phải random variable, thì điều này vô nghĩa. Và dĩ nhiên Z² cũng lại là một random variable, có giá trị không âm
>
>
>
> i) Như vậy λ là **trung bình / kì vọng của một biến ngẫu nhiên không âm** nên sẽ luôn **không âm**.
>
>
>
> ii) Ý thứ hai quan trọng hơn nhiều: λ = E\[Z²\], mà Z = (𝐗 - 𝛍)ᵀ𝐮 = 𝐮ᵀ(𝐗 - 𝛍) có bản chất hình học là gì?
>
>
>
>  → Ta biết trong đại số tuyến tính phép tích vô hướng 𝐚ᵀ𝐛 chính là ||𝐚|| ||𝐛|| cos(𝐚,𝐛), và nếu 𝐛 là unit vector 𝐪, thì 𝐚ᵀ𝐪 chính là hình chiếu của 𝐚 lên 𝐪, có giá trị là tọa độ của a theo trục 𝐪. Như vậy ở đây 𝐮 là unit vector. Hoặc dùng matrix chiếu lên subspace: chiếu 𝐛 lên vectpor 𝐚 (span(𝐚)): 𝐩 = 𝐏𝐛 = 𝐚(𝐚ᵀ𝐚)⁻¹𝐚ᵀ𝐛 = 𝐚x̂ ⇒ x̂ = (𝐚ᵀ𝐚)⁻¹𝐚ᵀ𝐛 = 𝐚ᵀ𝐛/||𝐚||². Nếu ||𝐚|| = 1, ta có x̂ = 𝐚ᵀ𝐛.
>
>
>
> ⇒ Z chính là **hình chiếu (hiểu nó là x̂, chứ không phải vector p)** của (𝐗-𝛍) lên trục tọa độ là **eigenvector** 𝐮.
>
>
>
> Và thật ra ta đã có cùng kết luận này từ trong note trước, khi ta làm phân tích cái quadratic form (𝐱-𝛍)ᵀ 𝚺⁻¹ (𝐱-𝛍) = Σi (yiᵀyi/λi) = Σi yi²/λi với yi = uiᵀ(𝐱-𝛍), cũng là vector 𝐲 = 𝐔(𝐱-𝛍). Thì ta đã hiểu ý nghĩa của cái này chính là chuyển tọa độ 𝐱 bằng cách dời hệ trục về gốc tại 𝛍, sau đó xoay hệ trục để trùng với các eigenvector ui. Nên y1, y2,...chính là tọa độ của 𝐱 trong hệ trục mới: tâm tại 𝛍, trục trùng với eigenvector 𝐮1, 𝐮2,..Mà điều này dĩ nhiên có nghĩa là y1 chính là hình chiếu của vector 𝐗 - 𝛍 lên trục 𝐮1, y2 là hình chiếu của vector 𝐗 - 𝛍 lên trục 𝐮2,...Cùng chính là cùng kết luận ở trên.
>
>
>
> 𝐗ét tiếp EZ = E\[(𝐗-𝛍)ᵀ𝐮\] = E\[𝐗-𝛍\]ᵀ𝐮 = (E𝐗-E𝛍)ᵀ𝐮 = (𝛍-𝛍)ᵀ𝐮 = **0**ᵀ𝐮 = 0.
>
>
>
> Như vậy E\[Z²\] thật ra chính là E\[Z² - (EZ)²\] và đây chính là **VARIANCE** của Z:
>
>
>
> λ = Var(Z), Z = (𝐗-𝛍)ᵀ𝐮
>
>
>
> Và với ý nghĩa của Z là hình chiếu của (𝐗 - 𝛍) lên trục eigenvector 𝐮, thì như vậy ta có thể hiểu vì sao E\[Z²\], (cũng là eigenvalue λ), **chính là phương sai của distribution theo phương eigenvector** 𝐮, và dĩ nhiên, again, phương sai thì không âm cũng giúp khẳng định lại λ phải không âm.
>
>
>
> ---
>
>
>
> Vậy eigenvalue λ của 𝚺 chính là phương sai của distribution theo phương 𝐮
>
>
>
> ---
>
>
>
> Rồi, ở trên ta đã hiểu λi của 𝚺 chính là phương sai của distribution theo phương eigenvector 𝐮i, và do đó nó phải không âm. Nhưng thậm chí nó phải dương luôn. Lí do có thể tạm hiểu nhanh là vì trong công thức pdf của Normal, 𝚺 xuất hiện ở dạng inverse 𝚺⁻¹. Mà để invertible, thì 𝚺 phải non-singular / full-rank. Do đó mọi eigenvalue phải khác 0.
>
>
>
> Và như vậy, từ MIT 1806 (cũng như phần Appendix C đã nhắc lại), mọi eigenvalues dương là một trong những cách để check điều kiện matrix là một positive definite matrix (bên cạnh các cách khác như check quadratic form,..)
>
>
>
> Gs cũng nói trong chap 12 ta sẽ làm việc với một phân phối Normal có covariance không đảm bảo mọi eigenvalue đều dương, mà chỉ không âm thôi, khi đó chỉ là positive semi definite. Và, nếu có eigenvalue = 0, thì matrix 𝚺 sẽ singular. Vì sao singular, singular là sao?
>
>
>
> Ôn lại kiến thức trong MIT 18.06: singular là khi matrix tồn tại nonzero vector trong nullspace hoặc left nullspace. Khi đó vector khác 0 đó sẽ bị biến thành 0 bởi matrix. Thế thì, nếu tồn tại eigenvalue bằng 0, thì như đã biết, nếu λ và 𝐮 là eigenvalue và eigenvector tương ứng, thì ta có A𝐮 = λ𝐮, vậy nếu λ = 0, thì 𝐮 chính là vector bị biến thành 0 bởi A: A𝐮 = 0𝐮 = 0. Nên nó chính là non-zero vector trong nullspace, như vậy nullspace có dimension khác 0, cũng đồng nghĩa các cột của A không độc lập, cũng đồng nghĩa luôn là rank của A nhỏ hơn số hàng số cột, và matrix A không full-rank, không invertible, hay và gọi là matrix suy biến (singular).

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=JFnEmNLS8qo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự chứng minh và liên kết trực quan giữa đại số tuyến tính (eigenvalues, nullspace) và xác suất thống kê (variance theo phương chiếu eigenvector) một cách mạch lạc và chính xác.
>
> **✓ Strengths**
> - Chứng minh chặt chẽ việc eigenvalue là kỳ vọng của bình phương biến ngẫu nhiên Z (hình chiếu lên eigenvector), từ đó suy ra λ chính là phương sai theo phương eigenvector và luôn không âm.
> - Giải thích sâu sắc và chính xác về mặt đại số tuyến tính vì sao khi có eigenvalue bằng 0 thì ma trận hiệp phương sai trở nên suy biến (singular/không khả nghịch).
>
> **💡 Deeper notes**
> - Sách giáo khoa nhấn mạnh điều kiện các eigenvalue phải 'strictly positive' để phân phối có thể 'properly normalized' (chuẩn hóa được): ngoài việc cần $\mathbf{\Sigma}^{-1}$ ở số mũ, hằng số chuẩn hóa chứa tích phân Gauss phụ thuộc vào $|\mathbf{\Sigma}|^{1/2} = \prod \sqrt{\lambda_i}$, nếu có $\lambda_i \le 0$ thì tích phân trên toàn không gian $\mathbb{R}^D$ sẽ phân kỳ hoặc không xác định dưới dạng mật độ xác suất thông thường.

<br>

<a id="node-1j3i0ue"></a>

###### Gaussian normalization — jacobian of the orthogonal transformation
<sub>Chuẩn hóa Gaussian — định thức Jacobian của phép đổi biến trực giao</sub>

> ▶ **Video 5/5** bắt đầu ở note này (note 9/16) · [↑ Video 4](#node-1mvawof) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/mjoueeexi2o.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/brcb013iryt.png" width="80%"></kbd></p>

> [!NOTE]
> Vì sao 𝐘 = 𝐔(𝐗 - 𝛍) thì các Yi là Normal độc lập?
>
>
>
> Bài toán: 𝐗 \~ 𝒩(𝛍, 𝚺), D chiều. Đặt 𝐘 = 𝐔(𝐗 - 𝛍) = g(𝐗), với g(𝐱) = 𝐔(𝐱 - 𝛍), trong đó 𝐔 là matrix có các hàng là eigenvector 𝐮1, 𝐮2, ..., 𝐮D (đã chuẩn hoá, trực giao với nhau) của 𝚺. Câu hỏi: pdf của 𝐘 là gì, và vì sao Y1, ..., YD độc lập?
>
>
>
> ---
>
> Ôn lại định lý đổi biến (change of variables)
>
>
>
> Một chiều: 𝐗 có pdf f𝐗(x), Y = g(𝐗).
>
> Điều kiện: g là 1-1 (tồn tại g⁻¹ sao cho y = g(x) ⇔ x = g⁻¹(y)), và g⁻¹ khả vi.
>
> Khi đó: fY(y) = f𝐗(g⁻¹(y)) |d/dy g⁻¹(y)|
>
> Nhiều chiều: 𝐗 = (𝐗1, 𝐗2, ..., 𝐗D) có joint pdf f𝐗(𝐱) = f(x1, x2, ..., xD), và 𝐘 = g(𝐗).
>
> Điều kiện: g là mapping 1-1 từ 𝒜 lên ℬ, với
>
> \- 𝒜 = {𝐱: f𝐗(𝐱) &gt; 0} là support của 𝐗
>
> \- ℬ = {𝐲: 𝐲 = g(𝐱) với 𝐱 nào đó trong 𝒜}, tức ảnh của 𝒜 qua g
>
> Nói đơn giản: với mỗi 𝐲 trong ℬ, có đúng một 𝐱 = h(𝐲) = g⁻¹(𝐲) trong 𝒜. Thêm nữa h phải khả vi.
>
> Khi đó: f𝐘(𝐲) = f𝐗(h(𝐲)) |det 𝐉|, với 𝐉 = dh/d𝐲 là Jacobian matrix, 𝐉ij = ∂xi/∂yj. (Ngoài ℬ thì f𝐘(𝐲) = 0.)
>
> So với bản một chiều: trị tuyệt đối của đạo hàm |dx/dy| trở thành trị tuyệt đối của định thức Jacobian |det 𝐉|.
>
> Ở bài này: Gaussian dương ở mọi điểm nên 𝒜 = ℝᴰ. 𝐔 khả nghịch nên g là 1-1 và ℬ = ℝᴰ. Điều kiện thoả hết.
>
>
>
> ---
>
> Tìm h(𝐲) = g⁻¹(𝐲)
>
>
>
> 𝐲 = 𝐔(𝐱 - 𝛍) = 𝐔𝐱 - 𝐔𝛍 ⇔ 𝐔𝐱 = 𝐲 + 𝐔𝛍 ⇔ 𝐱 = 𝐔⁻¹(𝐲 + 𝐔𝛍)
>
> Các hàng của 𝐔 là eigenvector đã chuẩn hoá và trực giao nhau: 𝐮iᵀ𝐮j = 1 nếu i = j, = 0 nếu i ≠ j. Nên 𝐔𝐔ᵀ = 𝐈, tức 𝐔 là orthogonal matrix và 𝐔⁻¹ = 𝐔ᵀ.
>
> ⇒ h(𝐲) = 𝐔ᵀ(𝐲 + 𝐔𝛍) = 𝐔ᵀ𝐲 + 𝐔ᵀ𝐔𝛍 = 𝐔ᵀ𝐲 + 𝛍
>
> Hiểu theo hình học: 𝐲 = 𝐔(𝐱 - 𝛍) = (𝐔ᵀ)⁻¹(𝐱 - 𝛍) là toạ độ của điểm 𝐱 trong hệ trục mới, gốc đặt tại 𝛍, các trục là các eigenvector 𝐮i (change of basis, MIT 18.06).
>
>
>
> ---
>
> Tìm Jacobian 𝐉 = dh/d𝐲
>
>
>
> Nhắc lại (MIT 18.S096): đạo hàm là cái linear operator biến thay đổi nhỏ của đầu vào thành thay đổi nhỏ của đầu ra.
>
> \- f(𝐱) ra scalar: df = \[vector\]ᵀ d𝐱, vector đó là gradient ∇f(𝐱)
>
> \- f(𝐱) ra vector: df = \[matrix\] d𝐱, matrix đó là Jacobian 𝐉
>
> Áp dụng cho h:
>
> dh = h(𝐲 + d𝐲) - h(𝐲) = 𝐔ᵀ(𝐲 + d𝐲) + 𝛍 - 𝐔ᵀ𝐲 - 𝛍 = 𝐔ᵀ d𝐲
>
> dh = \[𝐔ᵀ\] d𝐲, nên 𝐉 = 𝐔ᵀ. Đây là công thức 2.53: 𝐉ij = 𝐔ji = (𝐔ᵀ)ij.
>
>
>
> ---
>
> Tính |det 𝐉|
>
>
>
> Dùng ba tính chất:
>
> \- det 𝐔ᵀ = det 𝐔
>
> \- det(AB) = (det A)(det B)
>
> \- det 𝐈 = 1
>
> 𝐔ᵀ𝐔 = 𝐈 ⇒ det(𝐔ᵀ𝐔) = det 𝐈 = 1
>
> ⇔ det(𝐔ᵀ) det(𝐔) = 1
>
> ⇔ (det 𝐔ᵀ)² = 1
>
> ⇔ det 𝐉 = det 𝐔ᵀ = ±1 (công thức 2.54)
>
> ⇒ |det 𝐉| = 1
>
> Ý nghĩa hình học: orthogonal matrix giữ nguyên độ dài, nên giữ nguyên thể tích. Nó chỉ xoay (det = 1) hoặc xoay kèm lật (det = -1). Thể tích không đổi nên |det| = 1.
>
>
>
> ---
>
> Thế vào công thức đổi biến
>
>
>
> f𝐘(𝐲) = f𝐗(h(𝐲)) |det 𝐉| = f𝐗(h(𝐲))
>
> = \[1/(2π)^(D/2)\] \[1/√|𝚺|\] exp\[-(1/2)(𝐱 - 𝛍)ᵀ𝚺⁻¹(𝐱 - 𝛍)\], với 𝐱 = h(𝐲)
>
> Còn hai cụm cần viết theo 𝐲: cụm trong exp và cụm √|𝚺|.
>
> ---
>
>
>
> Cụm trong exp: (𝐱 - 𝛍)ᵀ𝚺⁻¹(𝐱 - 𝛍)
>
>
>
> 𝐱 - 𝛍 = h(𝐲) - 𝛍 = 𝐔ᵀ𝐲
>
> ⇒ (𝐱 - 𝛍)ᵀ𝚺⁻¹(𝐱 - 𝛍) = (𝐔ᵀ𝐲)ᵀ𝚺⁻¹(𝐔ᵀ𝐲) = 𝐲ᵀ𝐔𝚺⁻¹𝐔ᵀ𝐲
>
> Cần viết 𝚺⁻¹ theo eigenvector và eigenvalue:
>
> 𝚺 và 𝚺⁻¹ có chung eigenvector, eigenvalue thì nghịch đảo:
>
> 𝚺𝐮 = λ𝐮 ⇔ 𝚺⁻¹𝚺𝐮 = 𝚺⁻¹λ𝐮 ⇔ 𝐮 = λ𝚺⁻¹𝐮 ⇔ 𝚺⁻¹𝐮 = (1/λ)𝐮
>
> Vậy:
>
> \- 𝐔ᵀ: matrix có các cột 𝐮1, 𝐮2, ..., 𝐮D, là eigenvector của cả 𝚺 và 𝚺⁻¹
>
> \- Eigenvalue của 𝚺: λ1, λ2, ..., λD
>
> \- Eigenvalue của 𝚺⁻¹: 1/λ1, 1/λ2, ..., 1/λD
>
> 𝚺⁻¹ đối xứng, nên phân rã trị riêng (eigendecomposition):
>
> 𝚺⁻¹ = 𝐔ᵀ diag(1/λ1, ..., 1/λD) (𝐔ᵀ)⁻¹ = 𝐔ᵀ diag(1/λ1, ..., 1/λD) 𝐔
>
> Thế vào:
>
> 𝐲ᵀ𝐔𝚺⁻¹𝐔ᵀ𝐲 = 𝐲ᵀ (𝐔𝐔ᵀ) diag(1/λ1, ..., 1/λD) (𝐔𝐔ᵀ) 𝐲 = 𝐲ᵀ diag(1/λ1, ..., 1/λD) 𝐲 (vì 𝐔𝐔ᵀ = 𝐈)
>
> = y1²/λ1 + y2²/λ2 + ... + yD²/λD = Σi yi²/λi
>
> Vậy (𝐱 - 𝛍)ᵀ𝚺⁻¹(𝐱 - 𝛍) = Σi yi²/λi. Matrix 𝚺⁻¹ đầy đủ đã thành một matrix chéo: các toạ độ yi không còn bị trộn với nhau.
>
>
>
> ---
>
> Cụm √|𝚺|
>
>
>
> |𝚺| là det 𝚺 (không phải trị tuyệt đối), và det của một matrix bằng tích các eigenvalue của nó:
>
> |𝚺| = λ1 λ2 ... λD = Πi λi (công thức 2.55)
>
> ⇒ √|𝚺| = √(Πi λi) = Πi √λi ⇒ 1/√|𝚺| = 1/(Πi √λi)
>
> Ở đây cần λi &gt; 0 (note trước) thì √λi mới có nghĩa.
>
>
>
> ---
>
> Ráp lại
>
>
>
> f𝐘(𝐲) = \[1/(2π)^(D/2)\] \[1/(Πi √λi)\] exp\[-(1/2) Σi yi²/λi\]
>
> Mỗi cụm đều tách thành tích của D thừa số:
>
> \- 1/(2π)^(D/2) = Πi 1/√(2π)
>
> \- 1/(Πi √λi) = Πi 1/√λi
>
> \- exp của một tổng = tích các exp (e^(a+b) = e^a e^b): exp\[Σi (-(1/2) yi²/λi)\] = Πi exp\[-(1/2) yi²/λi\]
>
> ⇒ f𝐘(𝐲) = Πi {(1/√(2π)) (1/√λi) exp\[-(1/2) yi²/λi\]}
>
> = Πi {1/√(2πλi) exp\[-yi²/(2λi)\]} (công thức 2.56)
>
>
>
> ---
>
>
>
> Kết luận: Yi độc lập, Yi \~ 𝒩(0, λi)
>
> 𝐗ét từng thừa số: 1/√(2πλi) exp\[-yi²/(2λi)\]
>
> So với pdf Normal: \[1/√(2πσ²)\] exp\[-(x - μ)²/(2σ²)\], với μ = 0 và σ² = λi.
>
> ⇒ thừa số thứ i chính là pdf của 𝒩(0, λi).
>
> 𝐘 = (Y1, Y2, ..., YD), nên f𝐘(𝐲) = f(y1, y2, ..., yD) là joint pdf của Y1, ..., YD:
>
> f(y1, ..., yD) = {1/√(2πλ1) exp\[-y1²/(2λ1)\]} {1/√(2πλ2) exp\[-y2²/(2λ2)\]} ... = fY1(y1) fY2(y2) ... fYD(yD)
>
> Nhớ lại (Stat110): nếu joint pdf tách được thành tích các marginal pdf, f(x, y) = f(x) f(y), thì 𝐗, Y độc lập.
>
> ⇒ Y1, Y2, ..., YD độc lập, và Yi \~ 𝒩(0, λi). Nói gọn: 𝐘 \~ 𝒩(𝟎, diag(λ1, ..., λD)).
>
>
>
> Ý nghĩa: dời gốc về 𝛍 rồi xoay trục cho trùng các eigenvector của 𝚺 thì các toạ độ mới hoàn toàn độc lập với nhau. Đúng như gs Bishop viết: "eigenvectors therefore define a new set of shifted and rotated coordinates with respect to which the joint probability distribution factorizes into a product of independent distributions".
>
>
>
> Kiểm tra chéo bằng một đường khác: 𝐘 = 𝐔(𝐗 - 𝛍) là biến đổi tuyến tính của Gaussian nên vẫn là Gaussian, với Cov(𝐘) = 𝐔𝚺𝐔ᵀ = diag(λ1, ..., λD). Gaussian có covariance chéo thì các thành phần độc lập. Ra cùng kết quả.
>
>
>
> ---
>
>
>
> f𝐘 là pdf hợp lệ (công thức 2.57)
>
> ∫...∫ f𝐘(y1, ..., yD) dy1 ... dyD = ∫...∫ fY1(y1) ... fYD(yD) dy1 ... dyD
>
> Mỗi thừa số chỉ phụ thuộc một biến, nên đưa ra ngoài các tích phân kia được:
>
> = \[∫ fY1(y1) dy1\] \[∫ fY2(y2) dy2\] ... \[∫ fYD(yD) dyD\]
>
> Mỗi tích phân là tích phân của một pdf Normal trên cả trục số, nên bằng 1.
>
> ⇒ = 1 × 1 × ... × 1 = 1
>
>
>
> ---
>
> Giải thích chi tiết bằng lời: xem phần dưới, và note kế tiếp "Gaussian normalization — factorization into independent 1D Gaussians".
>
>
>
> Kết thúc phần ghi chú trong video bài giảng
>
>
>
> ---
>
>
>
> Ghi chú cũ (do mình ghi khi trước khi giảng lại trên video)
>
>
>
> Ta sẽ xem xét dạng của Gaussian trong hệ trục tọa độ mới. Là sao?
>
>
>
> Có nghĩa là, như đã hiểu khi ta ôn lại kiến thức change of basis matrix trong MIT 1806 ở note trước, việc ta đặt 𝐲 = 𝐔(𝐱-𝛍) chính là = (𝐔ᵀ)⁻¹(𝐱-𝛍), có bản chất là ta đã chuyển hệ trục tọa độ về gốc tọa độ mới là 𝛍 và trục tọa độ bây giờ là các eigenvector, và một điểm có tọa độ 𝐱 trong hệ trục gốc (tức basis 𝐞's) bây giờ sẽ có tọa độ 𝐲 trong basis 𝐮's.
>
>
>
> Và trong bối cảnh ở đây là hàm pdf, thì ta lại liên hệ với kiến thức đã học trong Stat110: Change of variable: Ôn lại nhanh: Khi ta có random variable 𝐗 \~ f𝐗(x), và áp dụng hàm g(x) lên nó để có một random variable mới: Y = g(𝐗) sao cho ta có mapping 1-1 giữa x ∈ 𝒳 và y ∈ 𝒴, đồng nghĩa nếu y = g(x) ⇔ x = g⁻¹(y), thì ta sẽ có theoerem cho phép xây dựng pdf của Y:
>
>
>
> fY(y) = f𝐗(x) |dx/dy| = f𝐗(g⁻¹(y) |d/dy g⁻¹(y)|.
>
>
>
> Sau đó, tương tự, khái quát lên cho random variable vector: 𝐗, và 𝐘 = g(𝐗) thì f𝐘(𝐲) = f𝐗(𝐱) |d𝐱/d𝐲| = f𝐗(𝐱) |d/d𝐲 g⁻¹(𝐲)|
>
>
>
> Lúc này với việc 𝐲 = g(𝐱) và g⁻¹(𝐲) là vector → vector function, nên đạo hàm của g⁻¹(y) đối với y sẽ là gì: Theo kiến thức đã học trong MIT 18s096, đó sẽ là một matrix, có mỗi hàng là một gradient vector: hàng i sẽ là vector các partial derivative của xi = g⁻¹(y)\_i (phần tử thứ i của vector 𝐱) đối với vector 𝐲: (∂xi/∂y1, ∂xi/∂y2,....).
>
>
>
> Và matrix này gọi là Jacobian matrix, nên với case này thì change of variable theorem, ta có: f𝐘(𝐲) = f𝐗(𝐱) |𝐉| (thật ra là | |𝐉| |, hay |det(𝐉)| với ý nghĩa: giá trị tuyệt đối của determinant của matrix Jacobian).
>
>
>
> ---
>
>
>
> Thế thì quay lại đây (sách Bishop), chính là ta đang đối mặt với bài toán đổi biến (change of variables), khi ta có 𝐗 (hay gs Bishop viết thường 𝐱, như nói nhiều lần, gs Bishop viết thường đối với tên biến có thể gây lú lẫn), có pdf là hàm Gaussian pdf f𝐗(𝐱|𝛍,Σ) = (công thức 2.43). Và nay ta có random variable vector 𝐘 có được bằng cách áp hàm g(𝐱) lên 𝐗, với g(𝐱) = 𝐔(𝐱-𝛍), tức là 𝐘 = 𝐔(𝐗 - 𝛍). Vậy thì áp dụng điều trên ta sẽ có pdf của 𝐘:
>
>
>
> f𝐘(𝐲) = f𝐗(𝐱|𝛍,𝚺) |𝐉|
>
>
>
> ---
>
>
>
> Vậy 𝐉, trong trường hợp này, cụ thể nó sẽ là thế nào: Ta có thể theo định nghĩa đã nói trên, đi tìm 𝐉ij, là ∂xi/∂yj. Nhưng MIT 18s096 cho ta một cách làm dễ hơn nhiều - tìm đạo hàm theo lối hoslistically:
>
>
>
> Ta có hàm 𝐲 = 𝐔(𝐱 - 𝛍) ⇨ 𝐱 = 𝐔⁻¹𝐲 + 𝛍, = h(𝐲) nếu có thể chỉ ra dh(𝐲) = một linear operator của d𝐲, thì ta sẽ thấy ngay công thức đạo hàm. Làm như sau:
>
>
>
> dh = h(𝐲+d𝐲) - h(𝐲) = 𝐔⁻¹(𝐲 + d𝐲) + 𝛍 - 𝐔⁻¹𝐲 - 𝛍 = 𝐔⁻¹d𝐲. Và đây chính là linear operator act on d𝐲, nên đơn giản ta kết luận ngay d/dy h(𝐲), chính là Jacobian = 𝐔⁻¹.
>
>
>
> Vậy 𝐉 = 𝐔⁻¹
>
>
>
> ---
>
>
>
> Nên det 𝐉 = det 𝐔⁻¹, mà 𝐔 là matrix gì, còn nhớ, gs Bishop, đã define 𝐔 là matrix mà các hàng là các eigenvector ui của 𝚺, nên 𝐔ᵀ là matrix tạo bởi các cột là các eigenvector 𝐮i, và đám này lại orthogonal, và unit norm. Đồng thời mình trong note trước cũng cũng đã nói, với orthogonal matrix thì transpose của nó cũng vậy. Như vậy 𝐔ᵀ là orthogonal matrix, thì 𝐔 cũng vậy. Và như vậy 𝐔⁻¹ = 𝐔ᵀ
>
>
>
> Như vậy Jacobian 𝐉 chính là 𝐔ᵀ, đây chính là giải thích cho công thức 2.53: 𝐉ij = 𝐔ji (chú ý thứ tự ij ngược nhau, vì 𝐔ji thực chất chính là (𝐔ᵀ)ij, nên chính là ông đang nói 𝐉 = 𝐔ᵀ)
>
>
>
> Rồi, thế thì tới đây nếu ta còn nhớ kiến thức trong MIT 1806 sau đây thì có thể kết luận luôn |det 𝐉| = |det 𝐔ᵀ| = 1: determinant, hay tiếng việt là định thức, có ý nghĩa là gì? là tỉ lệ của thể tích của một khối lập phương cạnh bằng 1 sau khi bị linear transform bởi matrix 𝐉 so với thể tích ban đầu của nó (= 1). Hay trong 2D, thì nó là tỉ lệ của diện tích của hình vuông cạnh = 1 sau khi bị tranform bởi 𝐉. Thế thì, ta vừa nói 𝐉 (chính là 𝐔ᵀ) là orthogonal matrix, nên phép biến đổi tuyến tính bởi 𝐉 với det dương chỉ là **phép xoay**, nó bảo tồn diện tích. Thành ra tỉ lệ này dĩ nhiên là 1. ⇨ det 𝐉 = det 𝐔ᵀ = 1.
>
>
>
> Còn trong sách, gs tính det 𝐉² trước, (det 𝐉)² = (det 𝐔ᵀ)²
>
>
>
> = (det 𝐔ᵀ)(det 𝐔ᵀ)
>
>
>
> = (det 𝐔ᵀ)(det 𝐔) (do det A = det Aᵀ)
>
>
>
> = det(𝐔ᵀ 𝐔) (det (AB) = det A) (det B))
>
>
>
> = det (𝐈) (do 𝐔 orthogonal → 𝐔ᵀ𝐔 = I)
>
>
>
> = 1.
>
>
>
> Vậy (det 𝐉)² = 1 ⇨ det 𝐉 = +/-1. Nhưng trong công thức change of variable nói trên, như đã nói, thật ra ta lấy trị tuyệt đối của det, nên kết quả là 1.
>
>
>
> ---
>
>
>
> Như vậy ta hiểu rõ hai công thức 2.53, và 2.54 cũng như đoạn này nói gì.

📹 [Xem video trên YouTube](https://youtu.be/hyT-_Ix70go)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc, hiểu bản chất sâu sắc từ góc nhìn giải tích ma trận và hình học (đổi hệ cơ sở, bảo toàn thể tích), giải trình chi tiết từng bước biến đổi từ công thức (2.53) đến (2.56) của Bishop.
>
> **✓ Strengths**
> - Trình bày trọn vẹn và chuẩn xác định lý đổi biến nhiều chiều với ma trận Jacobian.
> - Chứng minh chặt chẽ việc ma trận hiệp phương sai được chéo hóa thông qua phân rã trị riêng (eigendecomposition) dẫn đến dạng toàn phương phân rã thành tổng độc lập.
> - Kết nối trực giác hình học xuất sắc giữa ma trận trực giao và tính chất bảo toàn thể tích (|det J| = 1).
>
> **💡 Deeper notes**
> - Ma trận trực giao U (với det = ±1) thuộc nhóm O(D); nếu det = 1 nó là phép quay thuần túy (nhóm SO(D)), còn nếu det = -1 nó là phép quay kèm phản xạ qua một siêu phẳng. Dù trong trường hợp nào, độ co giãn thể tích tuyệt đối |det J| vẫn bằng đúng 1.

<br>

<a id="node-1vavixz"></a>

###### Gaussian normalization — factorization into independent 1D Gaussians
<sub>Chuẩn hóa Gaussian — phân tích thành tích các Gaussian 1 chiều độc lập</sub>

<p align="center"><kbd><img src="assets/bpuuihrupy7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/l5v9sgibww8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mjoueeexi2o.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, thử xem vì sao gs nói |𝚺| có thể thể hiện bởi tích các eigenvalues?
>
>
>
>  Là vì đơn giản đây là công thức của det thôi: det A = tích các eigenvalue của nó. Ta có |𝚺| = det 𝚺 = Πi λi.
>
>
>
> ⇨ √\[det 𝚺\] (hay |𝚺|^(1/2) = √\[Πi λi\] = (Πi λi)^1/2 = Πi λi^1/2
>
>
>
> Rồi, như vậy ta đã có đủ nguyên liệu để ráp vào công thức đổi biến để có pdf của 𝐘 = 𝐔(𝐗 - 𝛍):
>
>
>
>  f𝐘(𝐲) = f𝐗(𝐱|𝛍,𝚺) |J| với:
>
>
>
> |J| = 1
>
>
>
> f𝐗(𝐱|𝛍,𝚺) = công thức 2.43 = \[1/(2π)^(D/2)\] \[1/|𝚺|^1/2\] exp\[-1/2(𝐱-𝛍)ᵀ 𝚺⁻¹(𝐱-𝛍)\]
>
>
>
> = \[1/(2π)^(D/2)\] \[1/|𝚺|^1/2\] exp\[-1/2(𝐔⁻¹𝐲+𝛍-𝛍)ᵀ 𝚺⁻¹(𝐔⁻¹𝐲+𝛍-𝛍)\]
>
>
>
> = \[1/(2π)^(D/2)\] 1/\[Πi λi^1/2\] exp\[-1/2(𝐔ᵀ𝐲)ᵀ 𝚺⁻¹(𝐔ᵀ𝐲)\]
>
>
>
> = \[1/(2π)^(D/2)\] 1/\[Πi λi^1/2\] exp\[-(1/2)𝐲ᵀ𝐔 𝚺⁻¹ 𝐔ᵀ𝐲\]
>
>
>
>  𝐗ét cụm này: (1/2)𝐲ᵀ𝐔 𝚺⁻¹ 𝐔ᵀ𝐲 (bữa trước ta đã phân tích, gọi nó là Δ², và thu gọn nó là thành Σj (yj²/λj)
>
>
>
> ---
>
>
>
> Ghi lại đoạn đó: "Thay 𝚺⁻¹ = Σj=1:D 𝐮j𝐮jᵀ/λj vào (𝐱 - 𝛍)ᵀ 𝚺⁻¹ (𝐱 - 𝛍) ta có:
>
>
>
> = (𝐱 - 𝛍)ᵀ \[Σj 𝐮j𝐮jᵀ/λj\] (𝐱 - 𝛍)
>
>
>
> = Σj \[(𝐱 - 𝛍)ᵀ𝐮j𝐮jᵀ(𝐱 - 𝛍)/λj\] | đưa (𝐱 - 𝛍)ᵀ và (𝐱 - 𝛍) vào trong tổng.
>
>
>
> Đặt yj = (𝐱 - 𝛍)ᵀ𝐮j (cũng là 𝐮jᵀ(𝐱 - 𝛍) vì cái này là scalar), ta có:
>
>
>
> = Σj (yjᵀyj/λj) = Σj (yj²/λj) → 2.51
>
>
>
> ---
>
>
>
> Nhưng ở đây mình có thể làm theo cách khác cũng ra: 𝐗ét 𝐲ᵀ𝐔 𝚺⁻¹ 𝐔ᵀ𝐲, ta phân tách trị riêng (eigenvalue decomposition) đối với 𝚺⁻¹ = Q H Qᵀ với Q là orthogonal matrix có các cột là eigenvector của 𝚺⁻¹, và như đã biết, 𝚺 và 𝚺⁻¹ có chung bộ eigenvector : tức là nếu λ, u là eigenvalue, eigenvector của 𝚺 thì 1/λ, 𝐮 cũng là eigenvalue, eigenvector của 𝚺⁻¹. Nên Q chính là 𝐔ᵀ. Còn H là diagonal matrix có đường chéo là các eigenvalue của 𝚺⁻¹. Vậy thì vì ta đang gọi λ1, λ2,... là các eigenvalue của 𝚺 nên eigenvalue của 𝚺⁻¹ là 1/λ1, 1/λ2,.... ⇨ H chính là diag(1/λ1, 1/λ2,...,1/λD). Vậy ta có 𝚺⁻¹ = Q H Qᵀ = 𝐔ᵀ diag(1/λ1, 1/λ2,...,1/λD) 𝐔.
>
>
>
> Thay vào 𝐲ᵀ𝐔 𝚺⁻¹ 𝐔ᵀ𝐲 = 𝐲ᵀ𝐔 𝐔ᵀ diag(1/λ1, 1/λ2,...,1/λD) 𝐔 𝐔ᵀ 𝐲
>
>
>
> với 𝐔 thì ta đã biết 𝐔ᵀ = 𝐔⁻¹ nên biểu thức trên = 𝐲ᵀ diag(1/λ1, 1/λ2,...,1/λD) 𝐲,
>
>
>
> và cái này chính là Σi=1:D yi²/λi.
>
>
>
> ---
>
>
>
> Vậy tóm lại, f𝐘(𝐲) (trong sách gs Bishop ghi là p(𝐲)) là:
>
>
>
> \[1/(2π)^(D/2)\] 1/\[Πi=1:D λi^1/2\] exp\[-(1/2)Σi=1:D yi²/λi\]
>
>
>
> = \[Πi=1:D\[1/(2π)^(1/2)\] 1/\[Πi=1:D λi^1/2\] exp\[-(1/2)Σi=1:D yi²/λi\]
>
>
>
> = Πi=1:D \[1/(2πλi)^(1/2)\] exp\[-Σi=1:D yi²/2λi\]
>
>
>
> = Πi=1:D { \[1/(2πλi)^(1/2)\] exp\[-yi²/2λi\] } (cái tổng trong exp(), tách ra thành tích các exp luôn: e^(a+b) = e^a e^b)
>
>
>
> → **Và** **đây chính là 2.56**
>
>
>
> ---
>
>
>
> Và nhận xét quan trọng đó là: xét một thừa số trong tích:
>
>
>
> 1/(2πλi)^(1/2)\] exp\[-yi²/2λi\]
>
>
>
> Có thể thấy, nó chính là công thức pdf của Normal(0, λi), (pdf là \[1/√(2πσ²)\] exp\[-(x-μ)²/2σ²\])
>
>
>
> Đến đây ta lập luận như sau: Dùng kiến thức của Stat110 đã học: 𝐗ét joint pdf của các random variable 𝐗1,𝐗2,...𝐗n. f𝐗(x1,x2,..), nếu có thể factor nó thành tích các marginal pdf: f𝐗1(x1)f𝐗2(x2)...f𝐗n(xn). Thì có thể suy ra các random variable 𝐗1,𝐗2,...𝐗n **ĐỘC LẬP**. (independent)
>
>
>
> Vậy ở đây, f𝐘(𝐲), thật ra chính là joint pdf của D random variable Y1, Y2,...YD (các phần tử của vector 𝐘). Và cái công thức 2.56, là joint pdf của chúng, như đã thấy, lại chính là tích các marginal pdf của các random variable Y1,Y2....YD đơn lẻ.
>
>
>
> NHƯ VẬY KẾT LUẬN: Y1, Y2,....YD LÀ CÁC RANDOM VARIABLE ĐỘC LẬP.
>
>
>
> Và ý nghĩa của điểu này chính là: Việc đổi biến, từ 𝐗 sang Y, bằng cách shift bởi μ và xoay trục sao cho trùng với các eigenvector của 𝚺 đã giúp cho trong hệ trục tọa độ mới, các tọa độ trở nên hoàn toàn độc lập nhau. Đây chính là ý mà gs Bishop nói ở đây "*eigen- vectors therefore define a new set of shifted and rotated coordinates with respect to which the joint probability distribution factorizes into a product of independent distributions"*
>
>
>
> ---
>
>
>
> Ý cuối chỉ là gs nói về việc khi ta tích phân pdf của 𝐘 over toàn bộ range 𝐘, thì bằng cách đưa tích phân của tích thành tích các tích phân, và các tích phân này đều bằng 1 do tính valid của pdf nên kết quả là tích của các số 1, nên bằng 1. Cho thấy pdf của Y là một valid pdf. Ví dụ, để dễ hiểu thì ta có thể xét case hai biến Y1,Y2:
>
>
>
> ta có f𝐘(𝐲) = f𝐘(y1,y2) = Πi=1:2 { \[1/(2πλi)^(1/2)\] exp\[-yi²/2λi\] }
>
>
>
> = \[1/(2πλ1)^(1/2)\] exp\[-y1²/2λ1\] \[1/(2πλ2)^(1/2)\] exp\[-y2²/2λ2\]
>
>
>
> = f(y1) f(y2).
>
>
>
> Và xét tích phân trên toàn bộ range 𝐘, trong trường hợp này là toàn mặt phẳng 2D:
>
>
>
> ∫-inf:inf∫-inf:inf f𝐘(𝐲) d𝐲 = ∫-inf:inf∫-inf:inf f𝐘(y1,y2) dy1dy2
>
>
>
> = ∫-inf:inf∫-inf:inf f(y1) f(y2) dy1dy2
>
> \
> Tính tích phân theo y1 trước, thì vì f(y2) ko dính gì tới y1 nên đưa ra ngoài:
>
>
>
> = ∫-inf:inf \[∫-inf:inf f(y1) dy1\] f(y2) dy2
>
>
>
> Tíếp, xét tích phân theo y2, thì vì \[∫-inf:inf f(y1) dy1\], ko dính gì đến y2, nên đưa ra ngoài
>
>
>
> = \[∫-inf:inf f(y1) dy1\] \[∫-inf:inf f(y2) dy2\]
>
>
>
> Và mỗi cách tích phân này, theo tính valid của một pdf, nên bắt buộc phải bằng 1.
>
>
>
> kết quả là 1 x 1 = 1.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, các bước biến đổi đại số tuyến tính và bản chất xác suất (đổi biến, tính độc lập, tích phân chuẩn hóa) được giải thích rất rõ ràng, chuẩn xác và mạch lạc.
>
> **✓ Strengths**
> - Biến đổi đại số ma trận rất chặt chẽ, đặc biệt là cách dùng phân tích trị riêng để chứng minh trực tiếp U Σ⁻¹ Uᵀ = diag(1/λ₁,...,1/λ_D).
> - Nắm rất vững và giải thích chuẩn xác bản chất thống kê: joint pdf phân rã thành tích các marginal pdf tương đương với việc các biến tọa độ xoay Y_j hoàn toàn độc lập.
> - Trình bày chi tiết bản chất của tích phân đa biến tách thành tích các tích phân đơn biến để chứng minh phân phối được chuẩn hóa bằng 1.
>
> **💡 Deeper notes**
> - Cần ngầm hiểu (hoặc ghi nhớ) điều kiện ma trận hiệp phương sai Σ là đối xứng xác định dương (positive definite), đảm bảo mọi trị riêng λ_j > 0 để các căn bậc hai λ_j^(1/2) và phép nghịch đảo phân phối chuẩn đơn biến luôn xác định.

**🔗 See also:** [Gaussian motivation — maximum entropy property](#node-arii2cl)

<br>

<a id="node-tx5105q"></a>

###### Gaussian moments — first moment: expectation E[x] = μ
<sub>Moment Gaussian — moment bậc một: kỳ vọng E[x] = μ</sub>

<p align="center"><kbd><img src="assets/nfec6grlboc.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, có thể hiểu đoạn này là gs nói rằng ta sẽ xem xét các moment của nó. Từ Stat110 mình đã biết, nói về moment, khái niệm moment của distribution, được define như sau: moment bậc n là E\[𝐗ⁿ\]. Và như vậy **moment bậc 1, chính là mean** của distribution, E𝐗. Còn **moment bậc 2**, E𝐗², sẽ giúp ta tính **variance** với công thức Var𝐗 = E𝐗² - (E𝐗)².
>
>
>
> Thế thì dù mình vẫn hay mặc định là nói với 𝐗 \~ normal(μ, σ²) thì μ chính là mean E𝐗. Nhưng thực ra phải chứng minh. Như trong Stat110 đã làm, ta sẽ dựa vào định nghĩa của kì vọng, để chứng minh mean của Z\~ Normal(0, 1) là 0 trước, làm như sau: (đây cũng là ôn lại, nhưng sẽ cho ta thấy cái mà gs Bishop làm ở đoạn này thật ra là y chang)
>
>
>
> EZ = ∫-inf:inf zfZ(z) dz = ∫-inf:inf z \[1/√(2π)\] exp(-z²/2) dz
>
>
>
> = \[1/√(2π)\] ∫-inf:inf z exp(-z²/2) dz (đưa constant ra ngoài tích phân)
>
>
>
> Thế thì biểu xét biểu thức trong tích phân, coi nó như hàm g(z) = z exp(-z²/2) thì nó là một hàm có tính chất:
>
>
>
> g(-z) = -z exp(-(-z)²/2) = -z exp(-z²/2) = -g(z)
>
>
>
> Vậy nó là một hàm lẻ (odd function). Mà với hàm lẻ, khi ta tích phân từ -inf tới inf, thì các giá trị sẽ cancel out nhau (hủy nhau). Nên kết quả là 0.
>
>
>
> ⇨ EZ = 0.
>
>
>
> ---
>
>
>
> Và từ đó, dùng location scale theorem, nói rằng nếu ta có Z \~ standard member của một location scale family, thì σZ + μ sẽ là thành viên ứng với location μ và scale σ. Với normal, nó là một location scalar family, thành ra theo đó, 𝐗 = σZ + μ chính là một normal có location μ và scale σ: 𝐗 \~ normal(μ, σ²)
>
>
>
> ---
>
>
>
> Chứng minh cũng dễ: 𝐗 = σZ + μ = g(Z) ⇨ Z = (𝐗-μ)/σ = g⁻¹(𝐗). Dùng change of variable theorem, tính pdf của 𝐗:
>
>
>
> f𝐗(x) = fZ(z) |dz/dx| = fZ(g⁻¹(x)) |d/dx g⁻¹(x)|
>
>
>
> = fZ((x-μ)/σ) |d/dx \[(x-μ)/σ\]|
>
>
>
> = (1/√2π) exp\[-((x-μ)/σ)²/2\] |1/σ|
>
>
>
> = (1/√2π) exp\[-(x-μ)²/2σ²\] (1/σ)
>
>
>
> = (1/√2πσ²) exp\[-(x-μ)²/2σ²\] → đây chính là pdf của normal(μ, σ²).
>
>
>
> ---
>
>
>
> Đến đây ta sẽ dùng linearity để tính E𝐗: E𝐗 = E(σZ + μ) = σE(Z) + E(μ) = σ0 + μ = μ. Giúp kết luận với normal(μ, σ²) thì location μ chính là mean của distribution.
>
>
>
> ---
>
>
>
> Chú ý, thường thì ta cứ nghe người ta nói rằng nói normal(μ, σ²) thì mean là μ, variance là σ². Tuy nhiên, đó là kết luận, ta phải chứng minh. Và việc chứng minh chính là như trên vừa làm: Chứng minh nếu 𝐗 có pdf là 1/√(2πσ²) exp\[-(x-μ)²/2σ²\] thì E𝐗 = μ.
>
>
>
> ---
>
>
>
> Rồi, quay lại đây, cái gs Bishop làm cũng là tương tự, ta có 𝐗 có pdf:
>
>
>
> f(𝐱) = \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] exp\[-1/2(𝐱-𝛍)ᵀ 𝚺⁻¹(𝐱-𝛍)\],
>
>
>
> ta sẽ phải chứng minh E\[𝐗\] = 𝛍.
>
>
>
> Theo định nghĩa của kì vọng:
>
>
>
> E\[𝐗\] = ∫𝐱f(𝐱)d𝐱 = ∫𝐱 \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] exp\[-1/2(𝐱-𝛍)ᵀ 𝚺⁻¹(𝐱-𝛍)\] d𝐱
>
>
>
> = \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] ∫𝐱 exp\[-1/2(𝐱-𝛍)ᵀ 𝚺⁻¹(𝐱-𝛍)\] d𝐱
>
>
>
> Tới đây, ông Bishop đổi biến tích phân bằng cách đặt 𝐳 = 𝐱 - 𝛍 thì thực ra cái ổng làm cũng chính là lặp lại những gì ta làm ở trên, chẳng qua là nó hơi khó để thấy, như sau:
>
>
>
> Đặt 𝐳 = 𝐱 - 𝛍 **⇨** d𝐳 = d𝐱, và cận của tích phân thì vẫn vậy (vẫn là toàn miền R^D)
>
>
>
>  Khi đó, E𝐗 = \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] ∫ (𝐳+𝛍) exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳
>
>
>
> = \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] ∫ 𝐳 exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳 +  \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] ∫ 𝛍 exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳
>
>
>
> 𝐗ét term thứ nhất, và xét cái cụm ∫ 𝐳 exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳, ta sẽ thấy mr Bishop dùng lập luận y chang: vì hàm exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] là hàm chẵn, do exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] = exp\[-(1/2) (-𝐳)ᵀ 𝚺⁻¹ (-𝐳)\], nên 𝐳 exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] là hàm lẻ. Và vì vậy khi tích phân trên toàn miền sẽ ra 0.
>
>
>
> (Chú ý nhé, ông nói "exponent is an even function of the components of z" là đang nói cái cục -(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳 làm hàm chẵn ⇒ exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] cũng vậy nhưng ở ngoài còn thằng 𝐳 nữa, nên 𝐳 exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] là hàm lẻ, và khi đó thì tích phân trên toàn miền nó mới bị triệt tiêu (vanish) do tính đối xứng (symmetry))
>
>
>
> Nên ông mới nói "*the term in z in the factor (z + μ) will vanish by symmetry*" là vậy.
>
>
>
> Và hãy nhìn kĩ cái term thứ nhất, \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] ∫ 𝐳 exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳, ta sẽ thấy nó chính là E𝐙.
>
>
>
> Vậy chỉ còn cái term thứ 2: \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] ∫ 𝛍 exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳
>
>
>
> Để làm tiếp, đưa μ ra ngoài tích phân, thật ra là đưa hẳn ra ngoài luôn
>
>
>
> 𝛍 { \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] ∫ exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳 }
>
>
>
> đưa cái cụm constant vào trong tích phân lại:
>
>
>
> 𝛍 { ∫ \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳 }
>
>
>
> thì lúc này, cái cụm { ∫ \[1/(2π)^(D/2)\] \[1/|Σ|^1/2\] exp\[-(1/2) 𝐳ᵀ 𝚺⁻¹ 𝐳\] d𝐳 } chính là tích phân pdf của Z over R^D. nên theo tính valid của pdf, nó phải bằng 1.
>
>
>
> Kết quả term 2 bằng 𝛍. giúp ta có E𝐗 = 𝛍, giúp chứng minh μ chính là mean của Normal(𝛍, Σ).

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc bản chất toán học từ trường hợp 1D (Stat 110) đến nhiều chiều (Multivariate Gaussian trong Bishop). Lập luận về tính chẵn lẻ để triệt tiêu tích phân và tính chuẩn hóa của pdf đều hoàn toàn chính xác.
>
> **✓ Strengths**
> - Liên hệ trực quan và chính xác giữa trường hợp 1 chiều (Stat 110) và trường hợp nhiều chiều trong sách của Bishop.
> - Giải thích cặn kẽ vì sao số hạng chứa z bị triệt tiêu bằng lập luận hàm lẻ (odd function) trên miền đối xứng.
> - Tách rõ ràng tích phân thành hai thành phần và dùng tính chất chuẩn hóa (tổng xác suất trên toàn miền bằng 1) để kết luận số hạng thứ hai bằng μ.
>
> **💡 Deeper notes**
> - Ở phép đổi biến nhiều chiều z = x - μ, vi phân d𝐱 trở thành d𝐳 vì định thức ma trận Jacobian của phép tịnh tiến bằng 1 (|det(I)| = 1).
> - Với tích phân vector ∫ z exp(...) dz = 0, bản chất chặt chẽ là từng thành phần z_i trong vector z khi nhân với hàm mật độ chẵn đối xứng tâm qua gốc tọa độ z -> -z đều là hàm lẻ nhiều biến, nên tích phân trên R^D của từng thành phần đều bằng 0.

<br>

<a id="node-b5enpfj"></a>

###### Gaussian moments — second moments: outer product matrix E[xxᵀ]
<sub>Moment Gaussian — moment bậc hai: ma trận tích ngoài E[xxᵀ]</sub>

<p align="center"><kbd><img src="assets/wfu7ulrdn68.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo xét qua second orther moment. Như nãy đã nói, n'th order moment của 𝐗 là E\[𝐗ⁿ\], nên 2nd order moment là E\[𝐗²\]. Tuy nhiên với D-dimensional random variable vector 𝐗 (có D variables 𝐗1, 𝐗2,...𝐗D) thì ta sẽ biết thêm một kiến thức đó là, sẽ có D² cái 2nd order moment, mỗi cái là E\[𝐗i𝐗j\] với i,j=1,2...D. Và có thể gom lại để thể hiện cả đám ở dạng matrix E\[**𝐗𝐗**ᵀ\].
>
>
>
> > Dừng lại chút để nói rõ thêm về cái này: Vì sao E\[**𝐗𝐗**ᵀ\] là matrix? → à đơn giản là vì **𝐗𝐗**ᵀ (𝐗 nhân với 𝐗 transpose), thì đây chính là outer product của vector 𝐗 và chính nó, kết quả, như đã biết trong MIT 1806, sẽ là một rank 1 matrix. (sẵn nói luôn cho vui, vì sao rank 1? Là vì ta sẽ coi đây là phép nhân hai matrix có shape D-1 nhân với matrix 1-D, theo góc nhìn thứ hai khi nhân matrix A với B, thì cột j của AB là linear combination các cột của A bởi hệ số là cột j của B. Vậy thì A=𝐗 là matrix có mỗi 1 cột, nên cột j của AB=**𝐗𝐗**ᵀ sẽ là chỉ là phần tử thứ j của vector 𝐗 nhân với cột của A, tức là vector 𝐗, như vậy có thể thấy mọi cột của **𝐗𝐗**ᵀ đều chỉ là vector 𝐗 nhân với một số nào đó, là phần tử của vector 𝐗, vậy nên chắc chắn nó chỉ có duy nhất một cột độc lập ⇨ rank = 1.)
>
>
>
> Tiếp, thế thì **𝐗𝐗**ᵀ là matrix, và vì 𝐗 là random variable vector, nên **𝐗𝐗**ᵀ là một random variable matrix. Và kì vọng của nó, sẽ là matrix có các component là kì vọng của từng phần tử của matrix, nên dĩ nhiên E\[**𝐗𝐗**ᵀ\] là matrix.
>
>
>
> (Lại phải nhắc lại phòng khi có người đọc bản note của mình đó là ở sách này gs Bishop ko dùng cách quy ước kí hiệu thông thường của toán học thống kê xác suất như trong sách Casella, Stat110 - Havard đó là viết hoa với tên biến, viết thường với giá trị biến, tuy vậy ông vẫn viết đậm ở vector, viết nét mảnh ở biến scalar. Cách làm này có thể có chút tiện lợi nhưng với mình là người học Stat110 và Casella, việc này khiến nó thấy sao sao á, nên mình sẽ vẫn theo kí hiệu của Stat110 và Casella, trong đó ngoài chuyện viết hoa, thường, mình sẽ thường dùng chữ f để chỉ phân phối xác suất thay vì p. Có thể qua bối cảnh khác ở những chương sau, ta sẽ có lúc phải theo cách ghi của gs Bishop.)
>
>
>
> Rồi, thế thì vì sao có công thức E\[**𝐗𝐗**ᵀ\] dài thòng lòng như trong đoạn này?
>
>
>
> Thật ra chỉ là theo định nghĩa của kì vọng và LOTUS, E𝐗 là weighted average của các possible value của 𝐗, với weight là xác suất tương ứng: P(𝐗=x) (giả sử xét discrete random variable 𝐗) ⇨ E𝐗 = Σ{mọi possible value x của 𝐗} xP(𝐗=x), và với continous variable thì E𝐗 = ∫xf𝐗(x)dx với f𝐗(x) là pdf của 𝐗.
>
>
>
> Thế thì, giả sử ta có Y = g(𝐗), thì đáng lẽ để tính EY ta phải tìm pdf/pmf của Y. Nhưng LOTUS cho phép tính EY mà chỉ việc xài luôn pdf/pmf của 𝐗: EY = Eg(𝐗) = ∫g(x)f𝐗(x)dx.
>
>
>
> Tiếp, giả sử ta có hai biến 𝐗,Y. và muốn tính kì vọng của Z với Z = g(𝐗,Y). Thì ta cũng có cái gọi là 2D LOTUS, cho phép tính EZ mà chỉ cần dùng joint pdf của 𝐗, Y kí hiệu f𝐗,Y(x,y) chứ khỏi phải dùng pdf/pmf của Z: EZ = ∫∫g(x,y)f𝐗,Y(x,y)dxdy.
>
>
>
> Vậy thì quay lại đây cũng y chang vậy, như đã nói, E\[𝐗𝐗ᵀ\] là matrix mà mỗi phần tử ij là E\[𝐗i𝐗j\]. Vậy thì E\[𝐗i𝐗j\] có thể thấy nó chính là E\[g(𝐗i,𝐗j)\] với g(xi,xj) = xixj. Nên theo 2D LOTUS, ta có E\[𝐗i𝐗j\] = ∫∫xixj f𝐗i𝐗j(xi,xj)dxidxj.
>
>
>
> Tuy nhiên, ta có thể coi 𝐗i𝐗j là một hàm của 𝐗1,𝐗2,...𝐗D luôn: ví dụ g(x1,x2,...xD) = x1x2, vẫn được, để rồi khi đó thay vì 2D LOTUS, ta có D-D LOTUS luôn: E\[𝐗i𝐗j\] = E\[g(𝐗1,𝐗2,...𝐗D)\]
>
>
>
> = ∫..∫ g(x1,x2,..xD) f(x1,x2...xD) dx1dx2...dxD
>
>
>
> (f(x1,..xD) là joint pdf của 𝐗1,..𝐗D), nói cách khác chính là f𝐗(𝐱), mà đang xét ở đây là pdf của N(𝛍, **Σ**) đó
>
>
>
> viết gọn lại thành:
>
>
>
> ∫ xixj f(𝐱)d𝐱.
>
>
>
> Như vậy phần tử ij của E\[**𝐗𝐗**ᵀ\] sẽ có dạng ∫xixj f(𝐱)d𝐱
>
>
>
> > Và, như vậy ta sẽ thể hiện E\[**𝐗𝐗**ᵀ\] = ∫ **xx**ᵀ f(𝐱)d𝐱. Vì sao, hiểu thế này: **xx**ᵀ là matrix DxD có phần tử ij là xixj. Còn f(𝐱) thì là scalar, là giá trị pdf tại 𝐱, nên **xx**ᵀ f(𝐱) là matrix nhân scalar = matrix, có phần tử ij là \[xixj f(𝐱)\]. Còn việc lấy tích phân, thì ∫ **xx**ᵀ f(𝐱)d𝐱 sẽ chỉ là tổng của vô số matrix, để kết qủa là matrix có phần tử ij là tổng của vô số phần tử ij của các matrix đó, chính là ∫ xixj f(𝐱)d𝐱.
>
>
>
> Như vậy khi đã hiểu E\[**𝐗𝐗**ᵀ\] = ∫ **xx**ᵀ f(𝐱)d𝐱, chỉ việc thay f(𝐱) pdf của Normal(𝛍, Σ) vào:
>
>
>
> E\[**𝐗𝐗**ᵀ\] = ∫ **xx**ᵀ \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] exp {-(1/2)(𝐱-𝛍)ᵀ 𝚺⁻¹ (𝐱-𝛍)} d𝐱
>
>
>
> và đưa các constant ra ngoài tích phân ta sẽ có:
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **xx**ᵀ exp {-(1/2)(𝐱-𝛍)ᵀ 𝚺⁻¹ (𝐱-𝛍)} d𝐱, đây chính là hàng trên của cái công thức trong đoạn này.
>
>
>
> Và làm tương tự như khi tính E\[𝐗\], đặt 𝐳 = 𝐱 - 𝛍, và đổi biến tích phân sang 𝐳, ta có:
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ (𝐳+𝛍)(𝐳+𝛍)ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳
>
>
>
>  → Là ta đã hiểu hết được đoạn này.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, giải thích cặn kẽ và chính xác bản chất tích phân ma trận thông qua định lý LOTUS và phép biến đổi biến.
>
> **🟡 Minor issues**
>
> **1.** *"vậy nên chắc chắn nó chỉ có duy nhất một cột độc lập ⇨ rank = 1"*
>
> Chính xác hơn thì rank bằng 1 nếu vector 𝐗 khác vector không (𝐗 ≠ 𝟎); trường hợp 𝐗 = 𝟎 thì rank bằng 0.
>
>
> **✓ Strengths**
> - Hiểu rất rõ và diễn giải trực quan khái niệm tích phân của hàm ma trận theo từng thành phần (component-wise integration) kết hợp định lý LOTUS đa biến.
> - Kết nối kiến thức đại số tuyến tính tốt khi giải thích vì sao outer product xxᵀ là ma trận rank 1 thông qua biểu diễn tổ hợp tuyến tính các cột.
> - Từng bước tái hiện chính xác việc đổi biến tích phân z = x - μ để đưa về biểu thức thứ hai trong sách.
>
> **💡 Deeper notes**
> - Dù rank(xxᵀ) ≤ 1 đối với từng giá trị thực tế của x, ma trận kỳ vọng E[XXᵀ] = Σ + μμᵀ thường có rank đầy đủ (full rank = D) khi ma trận hiệp phương sai Σ khả nghịch.

<br>

<a id="node-4n8u0a8"></a>

###### Gaussian moments — evaluating E[zzᵀ] via symmetry and eigendecomposition
<sub>Moment Gaussian — tính E[zzᵀ] bằng tính đối xứng và phân rã riêng</sub>

<p align="center"><kbd><img src="assets/ovdcek71dg9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/csomiytvs3v.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/opmpzodewzd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/emiod0tpr1g.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ta đang có E\[**𝐗𝐗**ᵀ\] = \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ (𝐳+𝛍)(𝐳+𝛍)ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳
>
>
>
>  Tiếp theo ta sẽ mở cái tích (𝐳+𝛍)(𝐳+𝛍)ᵀ ra: = (𝐳+𝛍)(𝐳ᵀ+𝛍ᵀ) = **zz**ᵀ+**μz**ᵀ+ **zμ**ᵀ+**μμ**ᵀ, vậy thì chú ý ở đây ko phải mr Bishop nói hai cục **μz**ᵀ và **zμ**ᵀ cancel nhau đâu nhé, mà phải hiểu là, ta tách cái tích phân này thành tổng của 4 cái tích phân:
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **zz**ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳 +
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **μz**ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳 +
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **zμ**ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳 +
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **μμ**ᵀ, exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳 +
>
>
>
> Và xét cái thứ 2, và 3, ta sẽ thấy hàm trong tích phân là hàm lẻ, nên tích phân trên toàn miền sẽ bằng 0, đây mới là ý của gs khi nói "the cross-term involving **μz**ᵀ và **zμ**ᵀ will again vanish by symmetry"
>
>
>
> Còn cái thứ 4, vì **μμ**ᵀ ko dính tới 𝐳, nên đưa ra ngoài, đồng thời đưa hai cụm constant vào trong lại, để có:
>
>
>
> **μμ**ᵀ ∫ \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳
>
>
>
> và cái tích phân này, chính là hành động marginalizing một hàm pdf của Z \~ Normal(0, **Σ**) trên toàn miền, nên theo tính valid của pdf, thì nó phải bằng 1 (đây chính là khúc ổng nói "**which itself is unity, because Gaussian distribution is normalized**". Vậy term 4 chỉ còn **μμ**ᵀ, để nó ở đó.
>
>
>
> Giờ quay lại term 1 trong 4 cái ở trên: \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **zz**ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳
>
>
>
> Gs mới nói tiếp, ta sẽ dùng kết quả của việc phân tách eigendecomposition (cái chữ decomposition vốn có nghĩa là phân tách, phân rã) đối với matrix covariance Σ. Là sao?
>
>
>
> Là vầy, làm lại cho nhớ ko thừa, ta đã biết Σ là symmetric, và 𝚺⁻¹ cũng vậy. Theo MIT 1806 đã học, một khi ta có matrix đối xứng thì eigenvalue của nó chắc chắn có giá trị thực và luôn có thể chọn một bộ eigenvector orthognormal với đủ số lượng để span toàn bộ R^D (D là kích thước matrix). Và ở đây ta đã gọi 𝐮1,...𝐮D là bộ eigenvector như vậy của Σ (và cũng là của 𝚺⁻¹), đặt nó thành các hàng của U, cũng là các cột của Uᵀ, thì ta sẽ có phép eigendecomposition của Σ sẽ là: 𝚺⁻¹ = (Uᵀ)ᵀ Λ⁻¹ Uᵀ = U Λ⁻¹ Uᵀ với Λ là diag(1/λ1,..1/λD), diagonal matrix có các eigenvalues của 𝚺⁻¹ (cũng là nghịch đảo các eigenvalue của Σ) trên đường chéo.
>
>
>
> (Chỗ này có chút dễ confuse do cách mr Bishop gọi U là matrix có các hàng là các eigenvector 𝐮1,..𝐮D thay vì đặt chúng làm cột của U, cách làm này khiến Uᵀ mới là matrix có các cột là eigenvector. Và theo lí thuyết MIT 1806, thì khi Q là matrix có các cột là eigenvector của A, Λ là matrix các eigenvalues, thì ta có A = Qᵀ Λ Q. Vậy áp dụng vào Σ thì Σ = (Uᵀ)ᵀ Λ⁻¹ Uᵀ, và tiếp tục = U Λ⁻¹ Uᵀ)
>
>
>
> Tiếp, xét bản chất của Uᵀ Λ⁻¹ U, có thể hiểu theo góc nhìn nhân hai matrix Uᵀ, và Λ⁻¹U, với Uᵀ có các cột như đã nói, là eigenvectors 𝐮1,...𝐮D. Và Λ⁻¹U là matrix có các hàng là 𝐮1/λ1, 𝐮2/λ2,.... (chú ý, phải hiểu 𝐮1/λ1 là lấy scalar 1//λ1 nhân vector = vector). Theo 4 góc nhìn nhân hai matrix thầy Strang đã dạy thì góc nhìn thứ 4 sẽ thấy nó là tổng các rank 1 matrix tạo bởi các outer product của một cột của Uᵀ và một hàng của Λ⁻¹ U. Từ đó ta có:
>
>
>
> 𝚺⁻¹ = Uᵀ Λ⁻¹ U = Σi=1:D 𝐮i (λ𝐮i)ᵀ = Σi=1:D 𝐮i𝐮iᵀ/λi, viết gọn là Σi 𝐮i𝐮iᵀ/λi
>
>
>
> Vậy thế vào \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **zz**ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳, ta có:
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **zz**ᵀ exp {-(1/2)𝐳ᵀ (Σi 𝐮i𝐮iᵀ/λi) 𝐳} d𝐳
>
>
>
> 𝐗ét cái cục này 𝐳ᵀ (Σi 𝐮i𝐮iᵀ/λi) 𝐳, đưa 𝐳 vào trong tổng, = Σi \[𝐳ᵀ(𝐮i𝐮iᵀ/λi)𝐳\] = Σi \[(𝐳ᵀ𝐮i)(𝐮iᵀ𝐳)/λi\]
>
>
>
> Đặt yi = 𝐳ᵀ𝐮i, chú ý, nó là scalar, kết quả của dot product của hai vector 𝐳 và 𝐮i, và vì là scalar nên yi = yiᵀ,
>
>
>
> .. = Σi \[(yi yiᵀ)/λi\] = Σi \[(yi yi)/λi\] = Σi (yi²/λi), hay chuyển index variable thành k (tất nhiên vẫn hiểu k=1:D) để chuẩn bị cho lát nữa, ta có
>
>
>
> 𝐳ᵀ (Σi 𝐮i𝐮iᵀ/λi) 𝐳 = Σk (yk²/λk)
>
>
>
> Rồi, nãy giờ, ta chỉ mới dùng cái ý mà gs Bishop nói "make use of eigenvector expansion of covariance matrix" để mà giải thích vì sao 𝐳ᵀ (Σi 𝐮i𝐮iᵀ/λi) 𝐳 = Σk (yk²/λk), giúp ta hiểu ở đâu ra có cái cục Σk (yk²/2λk) trong công thức 2.61 trong sách.
>
>
>
> Thế thì sau ý đó ông nói "together with the completeness of the eigenvectors set". Là sao? Thật ra ko có gì khó, nó chính là nói cái ý mà ta nói ở trên, rằng, theo thầy Strang đã dạy trong MIT 1806, matrix A size nxn đối xứng thì luôn có thể có một bộ eigenvector orthogonal và hơn nữa chúng còn đủ số lượng n vector độc lập. Có nghĩa là, không chỉ chúng có một bộ eigenvector orthogonal, mà chúng còn có đủ n vector. Phải nhấn mạnh ý này là vì, không phải cứ là matrix vuông size nxn thì sẽ luôn có đủ n eigenvector độc lập, vì nếu như nó bị defective, là khi có eigenvalue trùng nhau, thì khi đó trong n eigenvector, thì sẽ có những cái phụ thuộc nhau (trùng phương nhau), dẫn đến ta ko có một bộ n vector độc lập, và dẫn đến chúng không thể span được toàn bộ Rⁿ, cũng là cách nói của việc, chúng không làm thành basis của Rⁿ, và cũng đồng nghĩa luôn với việc nếu chỉ lấy các vector độc lập, và orthogonal đó ra, đặt các vector đó vào các cột của Q, thì Q không phải là orthogonal matrix, là cho dù bộ vector đó vẫn được gọi là orthogonal, nhưng vì không đủ n vector, nên Q không vuông, nên dù vẫn có các cột orthogonal, hoặc chuẩn hóa thành unit norm, để thành orthonormal thì nó vẫn không được gọi là orthogonal matrix, mà chỉ đơn giản gọi là matrix có các cột orthonormal mà thôi.
>
>
>
> Vậy thì quay lại đây, việc Σ đối xứng giúp không những eigenvector orthogonal mà còn có đủ D cái. Thành ra chúng sẽ tạo một basis để span toàn bộ R^D Đây chính là ý "completeness of the eigenvectors set" của ngày Bishop. Và như vậy, bất kì vector 𝐳 nào cũng đều có thể được thể hiện bởi linear combination của các basis vector 𝐮i này.
>
>
>
> Thế thì, quay lại nói về vector 𝐳, vừa rồi mình đã có đặt yi = 𝐳ᵀ𝐮i. Thì chỗ này ta sẽ dùng một kiến thức nữa của MIT 1806: Là khi ta có một unit vector **q**, thì 𝐚ᵀ**q**, chính là độ dài của a trên q, và vì q có độ dài đơn vị, nên đây cũng chính là tọa độ của a trên trục q. Và nếu ta có một orthogonal basis **q**1, **q**2,...**q**n, thì 𝐚ᵀ**q**1, 𝐚ᵀ**q**2,....𝐚ᵀ**q**n chính là tọa độ của a trong hệ tọa độ basis **q**1, **q**2,.., đồng nghĩa: 𝐚 = (𝐚ᵀ**q**1) **q**1 + (𝐚ᵀ**q**2) **q**2 + ...+ (𝐚ᵀ**q**n) **q**n
>
>
>
> (Nếu muốn nói rõ hơn thì có thể sẵn tiện ôn lại cái gốc của nó: Phép chiếu Gram-Smidth mình sẽ ghi ở cuối)
>
> Như vậy, y1,...yD chính là tọa độ của 𝐳 trong basis 𝐮1,...𝐮D.  Và do đó: 𝐳 = y1 𝐮1 + y2 𝐮2 + .. = Σj=1:D yj𝐮j, viết gọn Σj yj𝐮j → đây chính là 2.60.
>
>
>
> Vậy thì tới đây đã đủ nguyên liệu, ráp vào, và bây giờ tích phân cũng trở thành theo 𝐲 thay vì **z.** Ta có
>
>
>
> \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **zz**ᵀ exp {-(1/2)𝐳ᵀ (Σi 𝐮i𝐮iᵀ/λi) 𝐳} d𝐳
>
>
>
> = \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ (Σj yj𝐮j) (Σj yj𝐮j)ᵀ exp {-(1/2) \[Σk (yk²/λk)\] } d𝐲
>
>
>
> 𝐗ét ∫ (Σj yj𝐮j) (Σj yj𝐮j)ᵀ exp {-(1/2) \[Σk (yk²/λk)\] } d𝐲:
>
>
>
> để dễ thấy ta xem D = 2 thì cái này là:
>
>
>
> ∫ (y1𝐮1 + y2𝐮2)(y1𝐮1 + y2𝐮2)ᵀ \[scalar h(𝐲)\] d𝐳, với (h(𝐲) = exp{...})
>
>
>
> Ta sẽ thấy, bằng cách tách cái tích (y1𝐮1 + y2𝐮2)(y1𝐮1 + y2𝐮2)ᵀ, ta sẽ tách cái tích phân này thành tổng của 4 tích phân mà mỗi cái gắn với một trong 4 term:
>
> (y1²)𝐮1(𝐮1T), y1y2𝐮1(𝐮2T), y2y1𝐮2(𝐮1T), (y2²)𝐮2(𝐮2T).
>
>
>
> Có nghĩa là ta sẽ có Σi=1:2 Σj=1:2 ∫ yi yj 𝐮i 𝐮jᵀ h(𝐲) d𝐲
>
>
>
> Vậy nên \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\]∫ (Σj yj𝐮j) (Σj yj𝐮j)ᵀ exp {-(1/2) \[Σk (yk²/λk)\] } d𝐲
>
>
>
> = \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] Σi=1:D Σj=1:D ∫ yi yj 𝐮i 𝐮jᵀ exp {-\[Σk (yk²/λk)\] } d𝐲
>
>
>
> Đưa yiyj ra cuối, và đưa uiuj ra ngoài tích phân
>
>
>
> = \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] Σi=1:D Σj=1:D 𝐮i 𝐮jᵀ ∫ exp {-\[Σk (yk²/λk)\] } yi yj d𝐲
>
>
>
> → đây chính là kết quả trong sách (cái dấu = thứ 2)
>
>
>
> ---
>
>
>
> Để làm tiếp, ông nói ta sẽ xài kết quả 1.50, 2.55 và 2.48. Là như sau:
>
>
>
> Ta đưa cái cụm hằng số vào lại trong tổn và vào luôn trong tích phân:
>
>
>
> = Σi=1:D Σj=1:D 𝐮i 𝐮jᵀ ∫ \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] exp {-\[Σk (yk²/λk)\] } yi yj d𝐲
>
>
>
>  𝐗ét cụm này: ∫ \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] exp {-\[Σk (yk²/λk)\] } yi yj d𝐲
>
>
>
> Dùng 2.55 |Σ|^(1/2) = Πj=1:D λj^(1/2)
>
>
>
> = ∫ \[1/(2π)^(D/2)\] \[1/(Πj=1:D λj^(1/2))\] exp {-\[Σk (yk²/λk)\] } yi yj d𝐲
>
>
>
> = ∫ Πj=1:D \[1/(√(2πλj)\] exp {-\[Σk (yk²/λk)\] } yi yj d𝐲
>
>
>
> nếu i khác j:
>
>
>
> = ∫ Πj=1:D \[1/(√(2πλj)\] exp {-\[Σk (yk²/λk)\] } yi yj dy1dy2...dyD
>
>
>
> = ∫ Πj=1:D \[1/(√(2πλj)\] exp {-y1²/λ1}...exp {-yD²/λD} yi yj dy1dy2...dyD
>
>
>
> = ∫ Πj=1:D \[1/(√(2πλj)\] exp {-y1²/λ1} y1 ...exp {-yD²/λD} yi yj dy1dy2...dyD
>
>
>
> khi đó ta sẽ tách thành tích các tích phân: 
>
>
>
> \[ ∫ 1/(√(2πλ1) exp {-y1²/λ1} y dy1 \] \[∫1/(√(2πλ2) exp {-yD²/λD} dy2\] ...\[∫ 1/(√(2πλi)exp {-yi²/λi} yi dyi\]... \[ ∫ 1/(√(2πλj) exp {-yj²/λj} yj dyj \]...
>
>
>
> Và trong cái tích này, hai cái tích phân ∫ 1/(√(2πλi) exp {-yi²/λi} yi dyi, và ∫ 1/(√(2πλj) exp {-yj²/λj} yj dyj đều là tích phân của hàm lẽ trên toàn miền, nên đều = 0, hoặc có thể nhìn ra nó đều là mean E(Yi) của Yi \~ normal(0, λi) và E(Yj) của normal(0, λj). Còn những cụm khác đều có dạng của tích phân hàm normal(0, λi) trên toàn miền, nên đều bằng 1. Nhưng dù sao, thì vì có thừa số - 0, nên cả cái tích này bằng: 1\*1\*...\*0\*0\*1\*1 = 0.
>
>
>
> Còn nếu i = j, thì nó sẽ trở thành 1\*1\*...\*\[∫ 1/(√(2πλi) exp {-yi²/λi} (yi²)dyi\]\*1\*...\*1
>
>
>
> = ∫ 1/(√(2πλi) exp {-yi²/λi} yi² dyi
>
>
>
> và đây chính là có dạng của việc tính ∫yi² f(yi)dx với f(yi) là pdf của normal(0, λi). Nên kết quả chính là second moement, E\[Yi²\] với Yi\~ Normal(0, λj). Mà ta biết Var𝐗 (=λi) = EYi² - (EYi)² ⇨ EYi² = VarYi + (EYi)² = λi + 0 = λi. Nên kết quả tích phân này là bằng λi.
>
>
>
>  Như vậy, quay lại đây, ta thấy khi xét cụm Σi=1:D Σj=1:D 𝐮i 𝐮jᵀ ∫ \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] exp {-\[Σk (yk²/λk)\] } yi yj d𝐲, thì bản chất của nó là một cái tổng lớn, mà khi i khác j thì cái tích phân = 0, nên hạng tử cũng bằng 0. Còn i = j thì tích phân bằng λi.
>
>
>
> Do đó, cái tổng này chỉ còn lại:
>
>
>
> Σi=1:D 𝐮i 𝐮iᵀ λi
>
>
>
> Và, má ơi, đây chính là gì, chính là Σ, mà ta đã phân tích ở 2.48 hoặc cũng phân tích lại ở đầu cái note này.
>
>
>
> Như vậy cái term 1, \[1/(2π)^(D/2)\] \[1/|Σ|^(1/2)\] ∫ **zz**ᵀ exp {-(1/2)𝐳ᵀ 𝚺⁻¹ 𝐳} d𝐳 = Σ.
>
>
>
> Và như vậy ta đã hiểu hết toàn bộ bước chứng minh E\[**𝐗𝐗**ᵀ\] với 𝐗 \~ Normal(𝛍, Σ) chính là = Σ + **μμ**ᵀ
>
>
>
> ---
>
>
>
> (Ôn lại phần chiếu Gramd Smith với orthogonal basis giúp giải thích vì sao 𝐚 = Σi=1:n (𝐚iᵀ**q**i) **q**i:
>
>
>
> Ta có vector 𝐚 và muốn thể hiện nó trong orthogonal basis **q**'s: 𝐚 = a1 **q**1 + a2 **q**2 + .. an **q**n.
>
>
>
> Đầu tiên, chiếu 𝐚 lên **q**1. gọi 𝐩1 là hình chiếu của a lên **q**1, cũng chính là nói 𝐩1 ∈ span {**q**1}: p1 = α**q**1. Và phần dư 𝐫1 = 𝐚 - 𝐩1 = 𝐚 - α**q**1 sẽ vuông góc với span {**q**1}, và do đó, nó nằm trong orthogonal complement của span {**q**1}
>
>
>
> ⇨ 𝐫1T**q**1 = 0 ⇔ (𝐚 - α**q**1)ᵀ**q**1 = 0 ⇔ 𝐚ᵀ**q**1 = α**q**1T**q**1 ⇔ 𝐚ᵀ**q**1/**q**1T**q**1 = α ⇔ 𝐚ᵀ**q**1/1 (do q1 là unit vector → q1Tq1 = ||q1||² = 1) = 𝐚ᵀ**q**1. Vậy α = 𝐚ᵀ**q**1. Nên a = 𝐩1 + 𝐫1 = α**q**1 + 𝐫1 = (𝐚ᵀ**q**1) **q**1 + 𝐫1.
>
>
>
> Tiếp theo, xét 𝐫1, nó nằm trong orthogonal complent của span {**q**1}, cũng chính là span {**q**2,..**q**n}, ta sẽ chiếu tách nó thành 𝐩2 là hình chiếu của 𝐫1 lên span {**q**2} và phần dư 𝐫2 = 𝐫1 - 𝐩2.
>
>
>
> Tương tự, 𝐩2 ∈ span {**q**2} nên 𝐩2 = β **q**2 phần dư 𝐫2 sẽ orthogonal với **q**2: (𝐫1 - 𝐩2)ᵀ**q**2 = 0 ⇔ 𝐫1T**q**2 = 𝐩2T**q**2 ⇔ 𝐫1T**q**2 = β **q**2T**q**2 ⇔ 𝐫1T**q**2 = β (do q2 unit vector. ||**q**2|| = 1) Vậy β = 𝐫1T**q**2 = (𝐚 - 𝐩1)ᵀ**q**2 = (𝐚 - α**q**1)ᵀ**q**2 = 𝐚ᵀ**q**2 - α**q**1T**q**2, và cái này thì bằng 𝐚ᵀ**q**2 do q1,q2 vuông góc (bởi đã nói q1,..qn là bộ orthogonal basis). Vậy β = 𝐚ᵀ**q**2.
>
>
>
> Nên đến đây ta đã có 𝐚 = α**q**1 + 𝐫1 = α**q**1 + β**q**2 + 𝐫2 = (𝐚ᵀ**q**1) **q**1 + (aᵀ**q**2) **q**2 + 𝐫2 với cái đầu là hình chiếu của 𝐚 lên **q**1, cái sau là hình chiếu của phần dư 𝐫1 lên **q**2, nhưng vì bộ orthogonal basis, nên nó cũng đồng thời chính là hình chiếu của 𝐚 lên **q**2.
>
>
>
> Và tiếp tục như vậy ta sẽ thấy kết quả là: a sẽ tách thành Σi=1:n (𝐚iᵀ**q**i) **q**i
>
>
>
> Và đây là điều chỉ có được nếu ta dùng một orthogonal basis.)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc bản chất toán học từ đại số tuyến tính đến giải tích xác suất và tự triển khai chi tiết từng bước mà sách làm tắt. Chỉ có vài lỗi nhỏ về ký hiệu hệ số và một điểm chưa chuẩn xác về định nghĩa defective matrix.
>
> **🟡 Minor issues**
>
> **1.** *"exp {-[Σk (yk²/λk)] }"*
>
> Bị thiếu hệ số 1/2 ở số mũ. Biểu thức đúng phải là exp{-(1/2) Σ_k (y_k^2 / λ_k)} hay exp{-y_i^2 / (2λ_i)}. Dù ở các bước sau bạn vẫn nhận diện chính xác đây là phân phối chuẩn N(0, λ_i) và tính đúng phương sai λ_i, việc thiếu số 2 ở mẫu là một lỗi ký hiệu cần chỉnh sửa.
>
> **2.** *"vì nếu như nó bị defective, là khi có eigenvalue trùng nhau, thì khi đó trong n eigenvector, thì sẽ có những cái phụ thuộc nhau (trùng phương nhau)"*
>
> Có eigenvalue trùng nhau (bội đại số > 1) chưa chắc đã khiến ma trận bị defective. Ví dụ ma trận đơn vị I có toàn bộ eigenvalue = 1 nhưng không hề defective vì vẫn có đủ n eigenvector độc lập tuyến tính. Ma trận chỉ defective khi bội hình học nhỏ hơn bội đại số. Đối với ma trận đối xứng thực, Định lý Phổ (Spectral Theorem) đảm bảo nó luôn có đủ n eigenvector trực chuẩn (không bao giờ defective).
>
> **3.** *"quay lại đây, ta có... d𝐳 = ... d𝐲"*
>
> Khi thực hiện phép đổi biến tích phân nhiều biến từ z sang y, vi phân dz chuyển thành |det(J)| dy. Cần nêu rõ vì ma trận chuyển cơ sở là ma trận trực giao (orthogonal matrix) nên |det(U)| = 1, dẫn đến dz = dy.
>
>
> **✓ Strengths**
> - Diễn giải cực kỳ chi tiết, tường minh từng bước chứng minh từ (2.60) đến (2.62) mà tác giả Bishop làm tắt.
> - Hiểu rất rõ vì sao các số hạng chéo triệt tiêu (tính đối xứng của hàm lẻ trên toàn miền) và vì sao số hạng cuối bằng 1 (chuẩn hóa của PDF Gaussian).
> - Áp dụng thành thạo và liên hệ trực quan các góc nhìn nhân ma trận (tổng các ma trận rank-1 từ outer product) từ khóa học Linear Algebra.
>
> **💡 Deeper notes**
> - Phần ôn tập cuối note mô tả phép chiếu vector lên một cơ sở trực chuẩn có sẵn (orthonormal basis expansion / Fourier expansion), khác với thuật toán Gram-Schmidt vốn dùng để biến đổi một tập vector độc lập tuyến tính bất kỳ thành một hệ trực chuẩn.

<br>

<a id="node-gig7x9a"></a>

###### Gaussian moments — covariance matrix cov[x] = Σ
<sub>Moment Gaussian — ma trận hiệp phương sai cov[x] = Σ</sub>

<p align="center"><kbd><img src="assets/h92028te82g.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, tới đây ta đã có E\[**𝐗𝐗**ᵀ\] = **μμ**ᵀ + Σ
>
>
>
> Thế thì dừng lại chút, để nhớ rằng thứ ta đang cố gắng tính, E\[**𝐗𝐗**ᵀ\], là matrix các second moment của 𝐗, là random vector \~ Normal (𝛍, Σ).
>
>
>
> Vậy thì ta còn nhớ, với single random variable 𝐗, khi học về variance Var(𝐗), thì công thức đầu tiên được học là Var𝐗 = E\[(𝐗 - E𝐗)²\], thì nếu nhìn kĩ vào đây, ta sẽ thấy nó chính là việc đặt một biến Z = 𝐗 - E𝐗, và lấy second moment của nó: E\[Z²\], cho nên đây là ý của gs Bishop khi nói "subtracted the mean before taking second mo-ments in order to define a variance".
>
>
>
> Thế thì với với random variable vector 𝐗, ta cũng làm tương tự: trừ đi mean: E\[𝐗\], và lấy second moment, mà second moment đối với random variable vector thì như đã nói, sẽ là một matrix, (ví dụ second moment của 𝐗 là matrix E\[**𝐗𝐗**ᵀ\]), nên second moment của 𝐗 - E𝐗 là E\[(𝐗 - E𝐗)(𝐗 - E𝐗)ᵀ\], và cái này **được gọi là covariance** của 𝐗.
>
>
>
> Dừng lại chút xíu để suy ngẫm rằng: Có thể thấy đây là một cách dẫn dắt khiến mình thấy hơi lạ. Trong Stat110 hay Casella, mình chưa từng được nghe về second moment của một random variable vector, nhưng đã được học về khái niệm covariance giữa hai random variable: Cov(𝐗,Y) được define bởi E\[(𝐗-E𝐗)(Y-EY)\]. Tuy nhiên, mình nhớ là gs Joe trong Stat110 hay trong sách Casella cũng không nói đến covariance matrix, để rồi mình chỉ hiểu một cách đại khái là, với random variable vector 𝐗, là vector tạo bởi các random variable 𝐗1,...𝐗n, thì covariance matrix là matrix mà các phần tử sẽ là covariance của các cặp random variable 𝐗i, 𝐗j mà thôi. Hiểu vậy thì vẫn đúng. Nhưng ý muốn nói ở đây là, với đoạn này của sách Bishop, mình nhận ra ông đang cho ta biết về định nghĩa của **covariance của một random vector**, đó là: Covariance của vector 𝐗 được define là second moment của vector 𝐗 - E𝐗, và với second moment của vector 𝐔, được define bởi E\[**UU**ᵀ\] thì covariance của vector 𝐗 sẽ là E\[(𝐗-E𝐗)(𝐗-E𝐗)ᵀ\]. Như vậy từ nay khi nói về covariance matrix, mình sẽ hiểu thêm một tầng, đó là nó chính là **second moment của** (𝐗 - E𝐗).
>
>
>
> Tiếp, gs nói tiếp, vì đang xét 𝐗 \~ Normal(𝛍, Σ), mà ở trên ta đã chứng minh E𝐗 = **μ.** Nên covariance của 𝐗:
>
>
>
> cov(𝐗) = E\[(𝐗 - 𝛍)(𝐗 - 𝛍)ᵀ\]
>
>
>
> Triển khai ra: E\[(𝐗 - 𝛍)(𝐗 - 𝛍)ᵀ\] = E\[(𝐗 - 𝛍)(𝐗ᵀ - 𝛍ᵀ)\] = E\[**𝐗𝐗**ᵀ - **μ𝐗**ᵀ - **𝐗μ**ᵀ + **μμ**ᵀ\]
>
>
>
> = E\[**𝐗𝐗**ᵀ\] - E\[**μ𝐗**ᵀ\] - E\[**𝐗μ**ᵀ\] + E\[**μμ**ᵀ\]
>
>
>
> = E\[**𝐗𝐗**ᵀ\] - E\[**μ𝐗**ᵀ\] - E\[**𝐗μ**ᵀ\] + E\[**μμ**ᵀ\]
>
>
>
> = E\[**𝐗𝐗**ᵀ\] - 𝛍E\[𝐗ᵀ\] - E\[𝐗\]𝛍ᵀ + E\[**μμ**ᵀ\]  (dùng tính linearity E\[**μ𝐗**ᵀ\] = 𝛍E\[𝐗ᵀ\], E\[**𝐗μ**ᵀ\] = E\[𝐗\]𝛍ᵀ)
>
>
>
> = E\[**𝐗𝐗**ᵀ\] - 𝛍(E\[𝐗\]ᵀ) - **μμ**ᵀ + **μμ**ᵀ  (**μμ**ᵀ là constant ⇨ E\[**μμ**ᵀ\] = **μμ**ᵀ)
>
>
>
> = E\[**𝐗𝐗**ᵀ\] - 𝛍(𝛍ᵀ) - **μμ**ᵀ + **μμ**ᵀ
>
>
>
> = E\[**𝐗𝐗**ᵀ\] - **μμ**ᵀ
>
>
>
> Vậy Cov(𝐗) = E\[**𝐗𝐗**ᵀ\] - **μμ**ᵀ, mà kết quả 2.62 cho ta E\[**𝐗𝐗**ᵀ\] = **μμ**ᵀ + Σ
>
>
>
> ⇨ Cov(𝐗) = **μμ**ᵀ + Σ - **μμ**ᵀ = Σ
>
>
>
> Như vậy là ta đã chứng minh rằng: **COVARIANCE** CỦA RANDOM VECTOR 𝐗, có định nghĩa là second moment của (𝐗 - E𝐗), và với việc 𝐗 \~ Normal(𝛍, Σ), THÌ NÓ CHÍNH LÀ Σ. 
>
>
>
> Và từ đây ta mới hiểu sâu hơn là vì sao khi nói về pdf của Normal(μ, Σ) thì Σ lại được gọi là **COVARIANCE MATRI𝐗.**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc bản chất 'central second moment' của ma trận hiệp phương sai và tự diễn giải đầy đủ các bước khai triển mà sách lược bớt.
>
> **🟡 Minor issues**
>
> **1.** *"= E[XXᵀ] - E[μXᵀ] - E[Xμᵀ] + E[μμᵀ]

= E[XXᵀ] - E[μXᵀ] - E[Xμᵀ] + E[μμᵀ]"*
>
> Có một dòng bị lặp lại hai lần do lỗi gõ phím/sao chép, không ảnh hưởng đến tính đúng đắn của phép toán.
>
>
> **✓ Strengths**
> - Tự lực khai triển chi tiết biểu thức E[(x - μ)(x - μ)ᵀ] bằng tính chất tuyến tính của kỳ vọng thay vì chỉ chép lại kết luận từ sách.
> - Kết nối chính xác khái niệm phương sai ở biến ngẫu nhiên vô hướng (moment bậc 2 của biến sau khi trừ kỳ vọng) với covariance matrix của random vector.
> - Hiểu rõ vai trò của kết quả (2.62) khi kết hợp với định nghĩa để rút ra cov[x] = Σ cho phân phối Gaussian.
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ chính xác, E[uuᵀ] được gọi là 'raw second moment' (moment bậc hai chưa quy tâm / tương quan), còn E[(u - Eu)(u - Eu)ᵀ] là 'central second moment' (moment trung tâm bậc hai, tức covariance matrix).
> - Để Σ là ma trận hiệp phương sai hợp lệ của phân phối chuẩn nhiều chiều đa biến không suy biến (non-degenerate Gaussian), Σ luôn phải là ma trận đối xứng và xác định dương (strictly positive definite).

<br>

<a id="node-35ylf7v"></a>

###### Gaussian limitations — quadratic parameter growth and restricted covariances
<sub>Hạn chế Gaussian — số tham số tăng bậc hai và ma trận hiệp phương sai thu gọn</sub>

<p align="center"><kbd><img src="assets/di2wfqqwwxg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5nu5ybt8d8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bvl3can0ar.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, gs nói về nhược điểm của phân phối (multivariate) Normal: Nói ngắn gọn là tốn quá nhiều parameter, cụ thể là với D-dimension, thì ta có D parameters của 𝛍 và D(D+1)/2 là số parameter của Σ (ko phải DxD là vì Σ là matrix đối xứng). Như vậy tổng cộng là D(D+3)/2, tức là với D lớn, số params cũng như chi phí tính toán sẽ tăng theo O(D²).
>
>
>
> Để khắc phục, người ta có thể đưa vào vài ràng buộc với Σ, đánh đổi việc sẽ làm hạn chế bớt khả năng biểu diễn các pattern trong data để đổi lấy việc giảm chi phí tính toán (tính toán nhanh hơn). Trong đó một cách là dùng Σ chỉ có dạng diagonal, dĩ nhiên khi đó số param chỉ là D, khiến tổng cộng chỉ là 2D.
>
>
>
> Hoặc là dùng Σ có dạng αI, có nghĩa là chỉ tốn một param cho Σ, để tổng cộng là D+1 params, và case này gọi là isotropic covariance.
>
>
>
> Thế thì thử giải thích vì sao có 3 hình dạng khác nhau trong hình a, b, c.
>
>
>
> Với hình a, là Σ bình thường. Thì note trước mình đã hiểu, với một level set của hàm pdf, sẽ tương ứng với level set của hàm exponent: exp\[-(1/2)(𝐱-𝛍)ᵀ 𝚺⁻¹(𝐱-𝛍)\] = c thì nó sẽ có dạng là một đường ellipse có tâm tại 𝛍, và các trục trùng với eigenvector 𝐮i của Σ, và độ dài bán trục là cλ1/2, cλ2/2
>
>
>
> Thế thì nếu Σ trở thành diagonal matrix diag(σ1, σ2...) thì sao? Hay vì sao các hình ellipse trở nên thẳng góc với các trục xi?
>
>
>
> Rất đơn giản nếu như ta đã hiểu trục của ellipse là các eigenvector của Σ, thì **khi Σ là diag(σ1, σ2,...) thì eigenvector của nó là gì**? → Nó **chính là các basis vector** 𝐞1,𝐞2,....Vì sao:
>
>
>
> Là vì **với diagonal matrix, eigenvector của nó chính là nằm trên đường chéo**: Nên λ1, λ2,...cũng chính là σ1, σ2,....
>
>
>
> Nếu gọi **u1** là eigenvector của Σ ứng với eigenvector λ1, ta có:
>
>
>
> Σ **u1** = λ1 **u1** ⇔ diag(σ1, σ2,...) **u1** = λ1 **u1**
>
>
>
> 𝐗ét vế trái, dễ thấy nó sẽ là vector (λ1 **u1**1, λ2 **u1**2,...). còn vế phải là vector (λ1 **u1**1, λ1 **u1**2,...). Nên ta có hệ phương trình: λ1 **u1**1 = λ1 u**1**1, λ2 **u1**2 = λ1 **u1**2, ...,λD **u1**D = λ1 **u1**D,.... và cái này suy ra **u1**1 = 1, u12 = u13 = ...= 0, nói cách khác **u1** chính là **e1** = \[1,0,0,..0\] 
>
>
>
> Tương tự, **u2** chính là **e2**
>
>
>
> Như vậy cái eigenvector của diagoal(σ1,...σD) chính là các trục ban đầu (basis 𝐞's) thành ra các ellipse thẳng trục như hình b.
>
>
>
> Còn hình c), là khi Σ = αI, khi đó đơn giản là **mọi eigenvalue đều bằng nhau** và bằng α, nên các ellipse có **độ dài bán trục bằng nhau, nên thành hình tròn** hết (với D &gt; 2 thì các level set là các mặt cầu, spherical surface)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc bản chất hình học và đại số tuyến tính đằng sau các dạng ma trận hiệp phương sai. Việc tự diễn giải và chứng minh hệ vector riêng là cơ sở chuẩn tắc để giải thích các trục ellipse rất tốt.
>
> **🟡 Minor issues**
>
> **1.** *"với diagonal matrix, eigenvector của nó chính là nằm trên đường chéo: Nên λ1, λ2,...cũng chính là σ1, σ2,...."*
>
> Nhầm thuật ngữ: các phần tử trên đường chéo của ma trận đường chéo là các giá trị riêng (eigenvalues), không phải vector riêng (eigenvectors).
>
> **2.** *"và cái này suy ra u11 = 1, u12 = u13 = ...= 0"*
>
> Lập luận này ngầm giả định các giá trị riêng λ_i là phân biệt (distinct) để suy ra u12 = u13 = ... = 0 (vì khi λ2 ≠ λ1 thì (λ2 - λ1)u12 = 0). Nếu có giá trị riêng trùng nhau thì không gian con riêng tương ứng sẽ có chiều lớn hơn 1.
>
>
> **✓ Strengths**
> - Đếm chính xác số lượng tham số cho cả ba trường hợp và giải thích rõ ràng chi phí tính toán O(D^2).
> - Kết nối xuất sắc giữa đại số tuyến tính (vector riêng, giá trị riêng) và ý nghĩa hình học của các đường mức (contour ellipses).
>
> **💡 Deeper notes**
> - Các phần tử trên đường chéo của ma trận hiệp phương sai là phương sai (σ_i^2) chứ không phải độ lệch chuẩn (σ_i). Do đó bán trục của ellipse tỉ lệ với căn bậc hai của eigenvalue (tương đương với σ_i).

<br>

<a id="node-56jy7fs"></a>

###### Gaussian limitations — unimodality restriction and need for latent variables
<sub>Hạn chế Gaussian — giới hạn đơn mốt và nhu cầu sử dụng biến ẩn</sub>

<p align="center"><kbd><img src="assets/nuj3d99mpwt.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi đại khái là phần cuối cùng này nói về một cái nhược điểm, một cái hạn chế nữa của cái phân phối Gaussian, phân phối normal đó. Đó là về cơ bản nó **về mặt nội tại của nó là một cái phân phối gọi là unimodal**. Có nghĩa là nó chỉ có một cái đỉnh thôi. Chính vì vậy nó không thể mô hình hóa được, không thể xấp xỉ hóa được những cái distribution trong tự nhiên mà vốn nó có nhiều đỉnh, nó gọi là multi-modal distribution. Do đó về mặt mình có thể hiểu nôm na là cái normal distribution nó **vừa quá flexible, nếu như mình xét ở khía cạnh nó quá nhiều parameters**, quá nhiều tham số. Nhưng nó cũng lại quá có **cái tính chất là không đủ flexible** khi mà xét ở khía cạnh nó chỉ là một cái **unimodal** **distribution**. 
>
>
>
> Thành thử ra là nó có cái hạn chế ở chỗ đó. 
>
>
>
> Đồng thời, những cái chương sau mình sẽ học rằng là bằng cách giới thiệu những cái đưa vào những cái **biến ẩn** gọi là **latent variable** hoặc gọi là **hidden variable** thì người ta **có thể khắc phục được chuyện này**. Và nó sẽ dẫn đến một số những cái mô hình, ví dụ như gọi là **Markov random field**, là một cái mô hình mà trong đó người ta đưa vào thêm một cái biến ẩn thuộc dạng rời rạc discrete. Cũng như là **linear dynamical system**. 
>
>
>
> Nói chung là đây là những cái mà trong những cái chương sau mình sẽ học và trong chương 8 mình sẽ học một cái rất là mạnh, một cái cách kết hợp của những cái dạng này, nó gọi là probabilistic graphical model.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú nắm rất tốt các ý chính về nhược điểm của phân phối Gaussian (tính đơn đỉnh unimodal và nghịch lý vừa quá nhiều tham số vừa quá cứng nhắc). Tuy nhiên, bạn có sự nhầm lẫn nhỏ khi gán biến ẩn rời rạc cho Markov random field thay vì Mixture of Gaussians.
>
> **🟡 Minor issues**
>
> **1.** *"Markov random field, là một cái mô hình mà trong đó người ta đưa vào thêm một cái biến ẩn thuộc dạng rời rạc discrete"*
>
> Trong đoạn văn gốc, việc đưa vào biến ẩn rời rạc (discrete latent variables) là để tạo ra mô hình hỗn hợp Gauss (mixtures of Gaussians). Đối với Markov random field dạng Gauss, tính khả thi tính toán (tractable) đạt được là nhờ cấu trúc không gian (spatial organization) áp đặt lên các pixel, chứ không phải do đưa vào biến ẩn rời rạc.
>
>
> **✓ Strengths**
> - Hiểu chính xác nhược điểm bản chất (unimodal / đơn đỉnh) của phân phối Gaussian khiến nó không thể mô hình hóa tốt các phân phối đa đỉnh trong thực tế.
> - Nắm bắt rất tốt nghịch lý của phân phối Gaussian: vừa quá linh hoạt (bùng nổ số lượng tham số O(D^2)) nhưng lại vừa quá hạn chế về dạng phân phối.
> - Nắm được vai trò bao quát của biến ẩn (latent/hidden variables) và các mô hình đồ thị xác suất (probabilistic graphical models) trong việc khắc phục các hạn chế này.
>
> **💡 Deeper notes**
> - Đoạn văn phân biệt hai hướng dùng biến ẩn: biến ẩn rời rạc dẫn đến Gaussian Mixture Models (giải quyết tính đa đỉnh), còn biến ẩn liên tục (như PCA, Factor Analysis ở Chương 12) giúp kiểm soát số lượng tham số tự do độc lập với số chiều D của dữ liệu.

<br>


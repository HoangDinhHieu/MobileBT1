# 📱 Báo Cáo Bài Tập Về Nhà: Tìm Hiểu & Xây Dựng Ứng Dụng Android Với MIT App Inventor

| Thông tin | Chi tiết |
| :--- | :--- |
| **Họ và tên sinh viên** | **Hoàng Đình Hiếu** |
| **Mã số sinh viên (MSSV)** | `K235480106025` |
| **Lớp hành chính** | `K59.KTP.K01` |
| **Học phần** | Phát triển ứng dụng trên thiết bị di động |
| **Đề tài thực hành** | Ứng dụng 3 màn hình giải phương trình bậc nhất `ax + b = 0` |
| **Công cụ sử dụng** | MIT App Inventor 2, Máy ảo Android (LDPlayer) & Điện thoại Android thật |

---

## 📋 ĐỀ BÀI & YÊU CẦU GỐC CỦA GIẢNG VIÊN

> **Bài tập về nhà:**
> 1. **Trình bày hiểu biết của em về MIT App Inventor.**
> 2. **Sử dụng MIT App Inventor để tạo 1 app:**
>    - Có **3 màn hình**:
>      - **1/** Có màn hình **thông báo bài toán**, **2 nút bấm**: nút *vào giải toán* và nút *xem info tác giả*.
>      - **2/** Có màn hình **thông báo về thông tin tác giả**.
>      - **3/** Màn hình nhập được **input** của bài toán, **nút giải**, phần **output** của bài toán.
>
> **Yêu cầu trọng tâm & Thực nghiệm triển khai:**
> - Chọn **bài toán siêu dễ**; cốt lõi là **hiểu công cụ** và **trình bày theo kiểu hướng dẫn để người khác đọc vào thấy công cụ này dễ sử dụng (easy)**.
> - Khi xuất kết quả được **file `.APK`** $\Rightarrow$ làm gì với nó? Được **mã `QR`** $\Rightarrow$ làm gì với nó?
> - **Cài đặt phần mềm chạy mô phỏng được `.APK`**: cài file `.APK` vào máy ảo này để kiểm thử.
> - **Cài đặt trên điện thoại thật Android**.
> - **Sử dụng thành quả vừa cài đặt**: trực tiếp tương tác với giao diện $\Rightarrow$ nhận về kết quả $\Rightarrow$ **đánh giá kết quả**.

### Bảng đối chiếu mức độ hoàn thành yêu cầu đề bài

| STT | Hạng mục yêu cầu trong đề bài | Trạng thái | Mục trình bày & Minh chứng trong báo cáo |
| :-: | :--- | :-: | :--- |
| 1 | Trình bày hiểu biết về MIT App Inventor theo phong cách hướng dẫn dễ hiểu | ✅ Hoàn thành | [Phần 1](#phần-1-tìm-hiểu-về-mit-app-inventor-cẩm-nang-dễ-hiểu-cho-người-mới-bắt-đầu) |
| 2 | Lựa chọn bài toán & Thiết kế kiến trúc điều hướng 3 màn hình | ✅ Hoàn thành | [Mục 2.1](#21-lựa-chọn-bài-toán-siêu-dễ-và-kiến-trúc-điều-hướng-3-màn-hình) |
| 3 | Màn hình 1 (`Screen1`): Thông báo bài toán + 2 nút bấm điều hướng | ✅ Hoàn thành | [Mục 2.2](#22-xây-dựng-màn-hình-1-screen1--thông-báo-bài-toán--điều-hướng) *(Hình 1, Hình 2)* |
| 4 | Màn hình 2 (`Screen2`): Hiển thị đầy đủ thông tin tác giả | ✅ Hoàn thành | [Mục 2.3](#23-xây-dựng-màn-hình-2-screen2--thông-tin-tác-giả) *(Hình 3, Hình 4)* |
| 5 | Màn hình 3 (`Screen3`): Ô nhập `Input`, nút `Giải`, vùng hiển thị `Output` | ✅ Hoàn thành | [Mục 2.4](#24-xây-dựng-màn-hình-3-screen3--nhập-input-nút-giải--xuất-output) *(Hình 5, Hình 6)* |
| 6 | Giải thích bản chất và cách sử dụng **file `.APK`** & **mã `QR`** sau khi Build | ✅ Hoàn thành | [Phần 3](#phần-3-đóng-gói-ứng-dụng--file-apk-làm-gì-với-nó-mã-qr-làm-gì-với-nó) *(Hình 7)* |
| 7 | Cài đặt mô phỏng `.APK` trên máy ảo Android, cài trên điện thoại thật & đánh giá kết quả | ✅ Hoàn thành | [Phần 4](#phần-4-cài-đặt-ứng-dụng-trên-máy-ảo-android-và-điện-thoại-android-thật) & [Phần 5](#phần-5-sử-dụng-thành-quả-tương-tác-thực-tế-và-đánh-giá-kết-quả) *(Hình 8 – Hình 12)* |

---

## PHẦN 1. TÌM HIỂU VỀ MIT APP INVENTOR (Cẩm nang dễ hiểu cho người mới bắt đầu)

### 1.1. MIT App Inventor là gì?
**MIT App Inventor** (truy cập miễn phí tại [https://appinventor.mit.edu](https://appinventor.mit.edu)) là nền tảng phát triển ứng dụng di động trực quan trên nền tảng đám mây (*Cloud-based Visual Programming Environment*). Dự án ban đầu do **Google** khởi xướng vào năm 2010 và hiện được quản lý, phát triển bởi **Viện Công nghệ Massachusetts (MIT)**.

Điểm đột phá lớn nhất của MIT App Inventor là giúp **bất kỳ ai — kể cả người chưa từng viết một dòng code nào** — cũng có thể tự tay xây dựng và đóng gói một ứng dụng Android/iOS hoàn chỉnh chỉ trong **15 – 20 phút** ngay trên trình duyệt web.

### 1.2. Tại sao MIT App Inventor lại cực kỳ dễ dùng ("Ai cũng làm được App")?
Nếu lập trình di động truyền thống đòi hỏi phải cài đặt bộ công cụ nặng hàng chục GB và ghi nhớ hàng trăm cú pháp lệnh phức tạp (chỉ cần quên một dấu chấm phẩy `;` là chương trình báo lỗi không chạy được), thì MIT App Inventor đơn giản hóa toàn bộ quá trình thành **trò chơi lắp ghép trực quan**:

1. **Không cần cài đặt phần mềm:** Mở trình duyệt web (Chrome, Edge, Cốc Cốc...), đăng nhập tài khoản Gmail là bắt đầu làm việc ngay; toàn bộ dự án được tự động lưu trữ trên đám mây.
2. **Thiết kế giao diện bằng Kéo – Thả (WYSIWYG – *What You See Is What You Get*):** Muốn có nút bấm hay ô nhập liệu ở đâu, chỉ cần dùng chuột kéo thả trực tiếp vào hình chiếc điện thoại trên màn hình.
3. **Lập trình bằng mảnh ghép Lego (*Block-based Programming*):** Mọi câu lệnh được biến thành các khối hình màu sắc có khớp nối (dựa trên thư viện *Google Blockly*). **Hai mảnh ghép chỉ khớp vào nhau khi chúng hợp lệ về mặt logic**, giúp loại bỏ hoàn toàn lỗi cú pháp (*Syntax Error*).

```mermaid
flowchart LR
    A["1. Mở Web & Đăng nhập Gmail\nai2.appinventor.mit.edu"] --> B["2. Chế độ DESIGNER\nKéo - thả nút bấm, ô chữ\nđể vẽ giao diện màn hình"]
    B --> C["3. Chế độ BLOCKS\nGhép các mảnh lệnh màu sắc\nnhư xếp hình Lego"]
    C --> D["4. Nhấn menu BUILD\nXuất File .APK & Mã QR\ncài lên Máy ảo / Điện thoại"]
```

### 1.3. Làm chủ giao diện MIT App Inventor trong 2 phút: Chỉ cần nhớ 2 chế độ!
Khi mở dự án trên MIT App Inventor, người dùng chỉ cần chú ý **2 nút chuyển đổi nằm ở góc trên cùng bên phải màn hình**: **`Designer`** và **`Blocks`**.

> 💡 **Hình dung cực dễ:** Chế độ **`Designer`** giống như việc *bày biện đồ đạc, treo công tắc vào căn phòng*; còn chế độ **`Blocks`** giống như *nối dây điện phía sau* để quy định bấm công tắc nào thì bóng đèn nào sáng!

#### A. Chế độ `Designer` (Thiết kế phần nhìn của ứng dụng)
Màn hình `Designer` chia làm 4 cột từ trái sang phải rất trực quan:
- **`Palette` (Khay linh kiện – cột ngoài cùng bên trái):** Chứa sẵn mọi thành phần giao diện như `Button` (Nút bấm), `Label` (Nhãn chữ), `TextBox` (Ô nhập liệu) trong ngăn *User Interface*, hoặc các khung sắp xếp bố cục như `VerticalArrangement` trong ngăn *Layout*.
- **`Viewer` (Màn hình điện thoại mô phỏng – ở chính giữa):** Nơi bạn kéo các thành phần từ `Palette` thả vào để sắp xếp bố cục trực quan.
- **`Components` (Cây phân cấp – bên phải `Viewer`):** Quản lý danh sách các thành phần đã thả vào màn hình và cho phép đổi tên (`Rename`) dễ nhớ (ví dụ: `btnGiai`, `txtHeSoA`, `lblKetQua`) để không bị nhầm lẫn khi lập trình.
- **`Properties` (Bảng thuộc tính – cột ngoài cùng bên phải):** Dùng để chỉnh màu nền (`BackgroundColor`), cỡ chữ (`FontSize`), in đậm (`FontBold`), độ rộng (`Width: Fill parent`), nội dung chữ (`Text`)... chỉ bằng vài cú click chuột.

#### B. Chế độ `Blocks` (Lắp ghép tư duy hoạt động cho ứng dụng)
Khi chuyển sang `Blocks`, các câu lệnh được phân màu rõ ràng theo đúng chức năng để người mới nhìn màu là tìm thấy ngay:
- 🟨 **Màu vàng nâu (`Events` của từng nút/màn hình):** Bắt sự kiện tương tác của người dùng (ví dụ: `when btnGiai.Click do` — *khi nút Giải được bấm thì làm gì*).
- 🟧 **Màu cam (`Control`):** Điều khiển luồng rẽ nhánh (`if / then / else`) và đóng/mở màn hình (`open another screen`, `close screen`).
- 🟩 **Màu xanh lá tươi (`Logic`):** Các phép toán logic `and` (và), `or` (hoặc), `not` (phủ định).
- 🟦 **Màu xanh dương (`Math`):** Con số `0`, so sánh số `=`, cộng `+`, trừ `-`, nhân `*`, chia `/`, kiểm tra kiểu số `is number?`.
- 🟪 **Màu hồng đậm (`Text`):** Chuỗi văn bản `"..."`, ghép nối nhiều đoạn chữ và kết quả số lại với nhau (`join`).
- 🌲 **Màu xanh lá đậm (`set ... to` / đọc giá trị `.Text`):** Đọc dữ liệu người dùng gõ từ ô `TextBox` hoặc gán kết quả mới hiển thị lên nhãn `Label`.

---

## PHẦN 2. THỰC HÀNH XÂY DỰNG ỨNG DỤNG 3 MÀN HÌNH TRÊN MIT APP INVENTOR

### 2.1. Lựa chọn "bài toán siêu dễ" và Kiến trúc điều hướng 3 màn hình

#### A. Bài toán lựa chọn: Giải phương trình bậc nhất một ẩn $ax + b = 0$
- **Input:** Hai hệ số thực $a$ và $b$ do người dùng nhập từ bàn phím.
- **Thuật toán biện luận & Output:**
  - Nếu bỏ trống hoặc nhập ký tự không phải số $\rightarrow$ Nhắc người dùng nhập số hợp lệ.
  - Nếu $a = 0$ và $b = 0 \rightarrow$ Phương trình có **vô số nghiệm**.
  - Nếu $a = 0$ và $b \neq 0 \rightarrow$ Phương trình **vô nghiệm**.
  - Nếu $a \neq 0 \rightarrow$ Phương trình có **nghiệm duy nhất** $x = \dfrac{-b}{a} = \dfrac{0 - b}{a}$.
- **Lý do lựa chọn:** Đây là bài toán toán học cơ bản ai cũng nắm rõ công thức, giúp người đọc tập trung hoàn toàn vào việc học cách dùng MIT App Inventor, nhưng đồng thời có đủ các trường hợp biên để kiểm thử và đánh giá chất lượng phần mềm.

#### B. Sơ đồ luồng điều hướng 3 màn hình của ứng dụng
Ứng dụng được tổ chức thành 3 màn hình độc lập, kết nối mượt mà từ màn hình gốc `Screen1` sang hai màn hình chức năng `Screen2`, `Screen3`:

```mermaid
flowchart TD
    S1["Screen1: Trang chủ\n- Thông báo đề bài ax + b = 0\n- Nút 'Vào giải toán'\n- Nút 'Xem thông tin tác giả'"]
    S2["Screen2: Thông tin tác giả\n- Họ tên: Hoàng Đình Hiếu\n- MSSV: K235480106025 | Lớp: K59.KTP.K01\n- Nút 'Quay lại màn hình chính'"]
    S3["Screen3: Giải phương trình\n- Input: txtHeSoA, txtHeSoB\n- Nút 'Giải phương trình' & 'Nhập lại'\n- Output: lblKetQua\n- Nút 'Quay lại màn hình chính'"]

    S1 -- "open another screen ('Screen2')" --> S2
    S1 -- "open another screen ('Screen3')" --> S3
    S2 -- "close screen" --> S1
    S3 -- "close screen" --> S1
```

---

### 2.2. Xây dựng Màn hình 1 (`Screen1` – Thông báo bài toán & Điều hướng)

#### Bước 1: Thiết kế giao diện (`Designer`) trên `Screen1`
Khởi tạo dự án mới với tên `GiaiPTBacNhat`. Trên `Screen1`, chỉnh `AlignHorizontal = Center : 3`, `BackgroundColor = Light Gray`, `Title = "Ứng dụng giải toán"`, sau đó bố trí các thành phần sau:

| Thành phần (`Palette`) | Tên đặt lại (`Components`) | Cấu hình thuộc tính chính (`Properties`) | Chức năng |
| :--- | :--- | :--- | :--- |
| `VerticalArrangement` | `VerticalArrangement1` | `BackgroundColor`: `White`, `Width`: `Fill parent`, `AlignHorizontal`: `Center` | Khung thẻ trắng làm nổi bật thông báo bài toán |
| `Label` *(trong khung trắng)* | `lblTieuDe` | `Text`: `"Giải phương trình bậc nhất"`, `FontBold`: ✓, `FontSize`: `20` | Tiêu đề chính của bài toán |
| `Label` *(trong khung trắng)* | `lblMoTa` | `Text`: `"Đề bài: Cho phương trình ax + b = 0. Hãy nhập hai hệ số a và b để tìm nghiệm x"`, `Width`: `Fill parent`, `TextAlignment`: `center` | Nội dung thông báo đề bài toán |
| `Button` *(dưới khung trắng)* | `btnVaoGiaiToan` | `Text`: `"Vào giải toán"`, `BackgroundColor`: `Blue`, `TextColor`: `White`, `Shape`: `rounded`, `Width`: `Fill parent` | Nút điều hướng vào màn hình giải toán (`Screen3`) |
| `Button` *(dưới cùng)* | `btnXemTacGia` | `Text`: `"Xem thông tin tác giả"`, `BackgroundColor`: `White`, `Shape`: `rounded`, `Width`: `Fill parent` | Nút điều hướng sang màn hình tác giả (`Screen2`) |

<p align="center">
  <img src="./Image/02_M%C3%A0n%20h%C3%ACnh%201%20giao%20di%E1%BB%87n%20trang%20ch%E1%BB%A7.png" alt="Hình 1: Thiết kế giao diện Designer của Screen1 trên MIT App Inventor" width="880" />
  <br />
  <em>Hình 1: Giao diện chế độ Designer của Màn hình 1 (Screen1 – Trang chủ thông báo bài toán).</em>
</p>

#### Bước 2: Lắp ghép khối lệnh (`Blocks`) cho `Screen1`
Chuyển sang chế độ **`Blocks`**, lắp 2 khối sự kiện khi người dùng chạm vào 2 nút bấm:
- `when btnVaoGiaiToan.Click do` $\rightarrow$ `open another screen screenName ("Screen3")`
- `when btnXemTacGia.Click do` $\rightarrow$ `open another screen screenName ("Screen2")`

<p align="center">
  <img src="./Image/03_M%C3%A0n%20h%C3%ACnh%201%20kh%E1%BB%91i%20l%E1%BB%87nh%20trang%20ch%E1%BB%A7.png" alt="Hình 2: Khối lệnh Blocks điều hướng trên Screen1" width="880" />
  <br />
  <em>Hình 2: Khối lệnh Blocks điều hướng từ Screen1 sang Screen2 và Screen3 (0 lỗi, 0 cảnh báo).</em>
</p>

---

### 2.3. Xây dựng Màn hình 2 (`Screen2` – Thông tin tác giả)

#### Bước 1: Thiết kế giao diện (`Designer`) trên `Screen2`
Nhấn nút **`+`** cạnh mục `Screens` để tạo `Screen2` (`Title = "Thông tin tác giả"`, `BackgroundColor = Light Gray`). Sử dụng một `VerticalArrangement` nền trắng (`Width = Fill parent`) chứa 5 `Label` riêng biệt cho từng dòng thông tin để chữ căn dòng thẳng hàng tuyệt đối trên mọi kích thước màn hình Android, bên dưới đặt nút `btnQuayLai` (`"Quay lại màn hình chính"`):

- **Họ và tên:** Hoàng Đình Hiếu
- **MSSV:** K235480106025
- **Lớp:** K59.KTP.K01
- **Học phần:** Phát triển ứng dụng trên thiết bị di động

<p align="center">
  <img src="./Image/04-M%C3%A0n%20h%C3%ACnh%202%20giao%20di%E1%BB%87n%20t%C3%A1c%20gi%E1%BA%A3.png" alt="Hình 3: Thiết kế giao diện Designer của Screen2 Thông tin tác giả" width="880" />
  <br />
  <em>Hình 3: Giao diện chế độ Designer của Màn hình 2 (Screen2 – Thông tin tác giả).</em>
</p>

#### Bước 2: Lắp ghép khối lệnh (`Blocks`) cho `Screen2` & Lưu ý quản lý bộ nhớ
Trên `Screen2`, lắp khối lệnh cho nút quay lại:
- `when btnQuayLai.Click do` $\rightarrow$ **`close screen`**

> 📌 **Điểm nhấn kỹ thuật ("Hiểu sâu công cụ"):**
> Khi quay từ màn hình phụ (`Screen2` hoặc `Screen3`) trở về `Screen1`, ta sử dụng khối lệnh **`close screen`** thay vì gọi lại `open another screen ("Screen1")`. Trong kiến trúc Android, mỗi lệnh `open another screen` sẽ tạo mới một *Activity* đè lên đỉnh ngăn xếp (*Back Stack*). Nếu gọi `open another screen ("Screen1")` lặp đi lặp lại, hàng chục bản sao `Screen1` sẽ tích tụ gây tốn RAM và có thể làm tràn bộ nhớ. Dùng `close screen` giúp giải phóng màn hình hiện tại và trở về đúng `Screen1` gốc một cách tối ưu nhất.

<p align="center">
  <img src="./Image/05_M%C3%A0n%20h%C3%ACnh%202%20kh%E1%BB%91i%20l%E1%BB%87nh%20t%C3%A1c%20gi%E1%BA%A3.png" alt="Hình 4: Khối lệnh Blocks đóng màn hình trên Screen2" width="880" />
  <br />
  <em>Hình 4: Khối lệnh close screen trên Màn hình 2 giúp giải phóng màn hình phụ và quay về Screen1 an toàn.</em>
</p>

---

### 2.4. Xây dựng Màn hình 3 (`Screen3` – Nhập Input, Nút Giải & Xuất Output)

#### Bước 1: Thiết kế giao diện (`Designer`) trên `Screen3`
Nhấn nút **`+`** tạo `Screen3` (`Title = "Giải phương trình ax + b = 0"`). Các thành phần được chia thành khu vực nhập `Input`, nút hành động `Giải` và khung hiển thị `Output` rõ ràng:

| Thành phần (`Palette`) | Tên đặt lại (`Components`) | Cấu hình thuộc tính chính (`Properties`) | Vai trò |
| :--- | :--- | :--- | :--- |
| `Label` | `Label1` | `Text`: `"Phương trình: ax + b = 0"`, `FontBold`: ✓, `FontSize`: `18` | Nhắc công thức tổng quát |
| `TextBox` | `txtHeSoA` | `Hint`: `"Nhập hệ số a (ví dụ: 2)"`, `Width`: `Fill parent`, `FontSize`: `16` | **Input** hệ số $a$ |
| `TextBox` | `txtHeSoB` | `Hint`: `"Nhập hệ số b (ví dụ: -4)"`, `Width`: `Fill parent`, `FontSize`: `16` | **Input** hệ số $b$ |
| `Button` | `btnGiai` | `Text`: `"Giải phương trình"`, `BackgroundColor`: `Blue`, `TextColor`: `White`, `Shape`: `rounded` | **Nút Giải** bài toán |
| `Label` *(trong khung Output)* | `lblKetQua` | `Text`: `"Kết quả sẽ hiển thị tại đây"`, `FontBold`: ✓, `Width`: `Fill parent` | **Output** hiển thị kết quả |
| `Button` | `btnXoa` | `Text`: `"Nhập lại"`, `BackgroundColor`: `White`, `Shape`: `rounded` | Xóa nhanh dữ liệu cũ |
| `Button` | `btnQuayLai` | `Text`: `"Quay lại màn hình chính"`, `BackgroundColor`: `White`, `Shape`: `rounded` | Đóng màn hình về `Screen1` |

> 💡 **Kinh nghiệm thực tế với bàn phím Android:** Ta chủ động không khóa cứng thuộc tính `NumbersOnly` trên `TextBox` vì trên bàn phím mặc định của một số hãng điện thoại Android, chế độ `NumbersOnly` ẩn mất phím dấu trừ (`-`) khiến người dùng không gõ được hệ số âm (như `-4`). Thay vào đó, ta cho phép gõ tự do và kiểm tra tính hợp lệ bằng khối lệnh `is number?` ở phần `Blocks` — vừa gõ được số âm, số thập phân trên 100% thiết bị, vừa chặn triệt để lỗi nhập chữ cái hoặc bỏ trống!

<p align="center">
  <img src="./Image/06_M%C3%A0n%20h%C3%ACnh%203%20giao%20di%E1%BB%87n%20gi%E1%BA%A3i%20to%C3%A1n.png" alt="Hình 5: Thiết kế giao diện Designer của Screen3 Giải phương trình" width="880" />
  <br />
  <em>Hình 5: Giao diện chế độ Designer của Màn hình 3 (Screen3 – Nhập Input, Nút Giải và vùng Output).</em>
</p>

#### Bước 2: Lắp ghép khối lệnh (`Blocks`) thuật toán giải toán trên `Screen3`
Trên `Screen3`, chúng ta xây dựng 3 khối sự kiện mạch lạc (sử dụng một cấu trúc `if / else if / else if / else` phẳng duy nhất, không lồng nhau phức tạp, giúp người mới nhìn vào hiểu ngay thuật toán):

1. **Sự kiện `when btnGiai.Click do` (Kiểm tra dữ liệu & Biện luận phương trình):**
   - **Nhánh `if` (Bắt lỗi bỏ trống hoặc nhập sai kiểu dữ liệu):** Kiểm tra `not (is number? txtHeSoA.Text) or not (is number? txtHeSoB.Text)`. Nếu vi phạm $\rightarrow$ Gán `lblKetQua.Text = "Vui lòng nhập đầy đủ số hợp lệ cho a và b!"`.
   - **Nhánh `else if` 1 ($a = 0$ và $b = 0$):** Kiểm tra `(txtHeSoA.Text = 0) and (txtHeSoB.Text = 0)` $\rightarrow$ Gán `lblKetQua.Text = "Kết quả: Phương trình có vô số nghiệm."`.
   - **Nhánh `else if` 2 ($a = 0, b \neq 0$):** Kiểm tra `txtHeSoA.Text = 0` *(vì nhánh trên đã loại trừ trường hợp $b = 0$)* $\rightarrow$ Gán `lblKetQua.Text = "Kết quả: Phương trình vô nghiệm."`.
   - **Nhánh `else` ($a \neq 0$):** Dùng khối `join` ghép chuỗi `"Kết quả: Nghiệm duy nhất x = "` với giá trị phép tính `(0 - txtHeSoB.Text) / txtHeSoA.Text` và xuất ra `lblKetQua.Text`.
2. **Sự kiện `when btnXoa.Click do`:** Đặt lại `txtHeSoA.Text = ""`, `txtHeSoB.Text = ""` và khôi phục dòng thông báo mặc định cho `lblKetQua.Text`.
3. **Sự kiện `when btnQuayLai.Click do`:** Thực thi `close screen` để trở về `Screen1`.

<p align="center">
  <img src="./Image/07_M%C3%A0n%20h%C3%ACnh%203%20kh%E1%BB%91i%20l%E1%BB%87nh%20gi%E1%BA%A3i%20to%C3%A1n%20.png" alt="Hình 6: Toàn bộ khối lệnh Blocks giải phương trình bậc nhất trên Screen3" width="880" />
  <br />
  <em>Hình 6: Toàn bộ khối lệnh Blocks xử lý thuật toán giải phương trình bậc nhất trên Screen3 (0 lỗi, 0 cảnh báo).</em>
</p>

---

## PHẦN 3. ĐÓNG GÓI ỨNG DỤNG – FILE `.APK` LÀM GÌ VỚI NÓ? MÃ `QR` LÀM GÌ VỚI NÓ?

Sau khi hoàn thiện cả 3 màn hình, trên thanh công cụ trên cùng của MIT App Inventor, nhấn chọn **`Build` $\rightarrow$ `Android App (.apk)`**. Máy chủ đám mây của MIT tiến hành biên dịch toàn bộ giao diện và các khối lệnh thành gói ứng dụng Android gốc và hiển thị hộp thoại kết quả gồm **nút `Download .apk now`** cùng **một mã `QR`**:

<p align="center">
  <img src="./Image/08_Xu%E1%BA%A5t%20file%20apk%20v%C3%A0%20m%C3%A3%20qr.png" alt="Hình 7: Kết quả Build ứng dụng xuất ra nút tải file APK và Mã QR" width="880" />
  <br />
  <em>Hình 7: Hộp thoại kết quả sau khi nhấn Build → Android App (.apk) với nút tải file .APK và mã QR cài đặt.</em>
</p>

### 3.1. Kết quả được File `.APK` $\Rightarrow$ Bản chất là gì và làm gì với nó?
- **Bản chất:** File `.apk` (*Android Package Kit*, ở đây là `GiaiPTBacNhat.apk`) là **tệp tin bộ cài đặt ứng dụng độc lập** của hệ điều hành Android — đóng vai trò tương tự như tệp `.exe` hoặc `.msi` dùng để cài phần mềm trên Windows. Bên trong tệp `.apk` đã được nén đầy đủ mã thực thi Dalvik/ART, tài nguyên giao diện và chữ ký số của ứng dụng.
- **Chúng ta làm gì với file `.APK`?**
  1. **Cài đặt vào phần mềm giả lập Android (Máy ảo) trên máy tính:** Nhấn `Download .apk now` để tải `GiaiPTBacNhat.apk` về máy tính, sau đó nạp trực tiếp vào máy ảo (như **LDPlayer**, BlueStacks, NoxPlayer...) để chạy mô phỏng ngay trên PC.
  2. **Lưu trữ lâu dài và phân phối tự do:** Có thể đính kèm file `.apk` lên kho mã nguồn GitHub, lưu vào USB, Google Drive hoặc gửi trực tiếp qua Zalo, Email cho giảng viên và bạn bè. Người nhận chỉ cần tải file `.apk` về điện thoại Android là cài đặt và sử dụng offline vĩnh viễn mà không cần truy cập lại MIT App Inventor.
  3. **Chép sang điện thoại thật để cài đặt thủ công:** Chuyển file từ máy tính sang điện thoại qua cáp USB hoặc ứng dụng nhắn tin khi điện thoại không tiện quét camera.

### 3.2. Kết quả được Mã `QR` $\Rightarrow$ Bản chất là gì và làm gì với nó?
- **Bản chất:** Mã `QR` (*Quick Response Code*) xuất hiện trong hộp thoại `Build` là mã vạch hai chiều được mã hóa từ một **đường dẫn tải trực tiếp (Direct Download URL)** trỏ tới file `GiaiPTBacNhat.apk` vừa được biên dịch tạm thời trên máy chủ MIT.
- **Chúng ta làm gì với Mã `QR`?**
  1. **Cài đặt không dây siêu tốc lên điện thoại Android thật:** Không cần dây cáp USB hay gửi file qua trung gian, người dùng chỉ cần cầm điện thoại Android mở trình quét mã (Camera mặc định, Google Lens, Zalo hoặc ứng dụng *MIT AI2 Companion*), hướng camera vào mã QR trên màn hình laptop $\rightarrow$ trình duyệt điện thoại sẽ tự động tải ngay gói `GiaiPTBacNhat.apk` về máy để cài đặt trong vài giây.
  2. **Lưu ý quan trọng về thời hạn hiệu lực (2 giờ):** Như dòng ghi chú của MIT ngay dưới hộp thoại (*"This link and barcode are only valid for 2 hours"*), mã QR ở bước `Build` **chỉ có hiệu lực trong vòng 2 tiếng** kể từ lúc tạo để tối ưu tài nguyên máy chủ MIT. Sau 2 tiếng, đường link trong mã QR sẽ hết hạn (muốn quét lại phải bấm `Build` lại, trong khi file `.apk` đã tải về ổ cứng thì sử dụng được mãi mãi).

### 3.3. Bảng phân biệt 2 loại Mã QR trong MIT App Inventor (Tránh nhầm lẫn phổ biến)

| Tiêu chí so sánh | Mã QR ở menu `Connect → AI Companion` | Mã QR ở menu `Build → Android App (.apk)` |
| :--- | :--- | :--- |
| **Mục đích sử dụng** | Chạy xem thử trực tiếp (*Live Testing*) trong lúc đang thiết kế | Tải bộ cài đặt `.apk` hoàn chỉnh để cài hẳn vào điện thoại |
| **Yêu cầu kết nối mạng** | Bắt buộc máy tính và điện thoại dùng chung mạng / phiên kết nối; đóng trình duyệt web là app tắt | Chỉ cần mạng lúc quét tải file; cài xong **chạy độc lập 100% offline** |
| **Tạo biểu tượng (Icon) trên máy** | Không cài ứng dụng vào màn hình chính điện thoại | Cài đặt thành một ứng dụng thật sự có icon riêng trên điện thoại |

---

## PHẦN 4. CÀI ĐẶT ỨNG DỤNG TRÊN MÁY ẢO ANDROID VÀ ĐIỆN THOẠI ANDROID THẬT

### 4.1. Cài đặt và chạy mô phỏng `.APK` trên Máy ảo Android (`LDPlayer`)
Để kiểm thử gói `.apk` ngay trên môi trường máy tính Windows trước khi phân phối lên thiết bị phần cứng, quy trình cài đặt vào máy ảo **LDPlayer** được thực hiện như sau:

1. **Bước 1 – Khởi động máy ảo:** Cài đặt và mở trình giả lập Android **LDPlayer** trên máy tính Windows, đợi hệ điều hành Android ảo khởi động vào màn hình chính (*Home Screen*).
2. **Bước 2 – Nạp gói `GiaiPTBacNhat.apk` vào máy ảo (thực hiện theo 1 trong 2 cách):**
   - *Cách 1 (Kéo – Thả trực tiếp):* Mở File Explorer tới thư mục chứa `GiaiPTBacNhat.apk`, giữ chuột trái kéo file `.apk` thả thẳng vào vùng màn hình của cửa sổ LDPlayer.
   - *Cách 2 (Dùng công cụ APK của máy ảo):* Nhấn biểu tượng **`APK`** (phím tắt `Ctrl + 3`) trên thanh công cụ dọc bên mép phải cửa sổ LDPlayer $\rightarrow$ chọn file `GiaiPTBacNhat.apk` $\rightarrow$ nhấn **`Open`**.
3. **Bước 3 – Khởi chạy mô phỏng:** Hệ thống máy ảo tự động giải nén và cài đặt trong khoảng 3 – 5 giây. Biểu tượng ứng dụng **`GiaiPTBacNhat`** xuất hiện trên màn hình chính của LDPlayer; nhấp chuột vào biểu tượng để mở và tương tác bằng chuột/bàn phím máy tính.

### 4.2. Cài đặt thực tế trên Điện thoại Android thật
Quy trình triển khai ứng dụng lên điện thoại Android vật lý được thực hiện trực tiếp qua mã QR từ bước `Build`:

1. **Bước 1 – Quét mã QR & Tải gói cài đặt:** Mở trình quét QR trên điện thoại Android, quét mã QR trên hộp thoại `Build` của MIT App Inventor $\rightarrow$ Xác nhận **`Tải xuống` (*Download anyway*)** tệp `GiaiPTBacNhat.apk`.
2. **Bước 2 – Cấp quyền cài đặt nguồn ngoài & Xử lý Google Play Protect:**
   - Nhấn mở tệp `GiaiPTBacNhat.apk` vừa tải về. Nếu cài ứng dụng ngoài CH Play lần đầu, vào **`Cài đặt` (*Settings*)** $\rightarrow$ bật công tắc **`Cho phép từ nguồn này` (*Allow from this source*)**.
   - Khi hộp thoại bảo mật **Google Play Protect** cảnh báo *"Ứng dụng không xác định"* (do ứng dụng cá nhân tự biên dịch bằng chữ ký mặc định của MIT App Inventor, chưa đăng ký tài khoản nhà phát triển trên Google Play Store) $\rightarrow$ nhấn **`Chi tiết thêm` (*More details*)** $\rightarrow$ chọn **`Vẫn cài đặt` (*Install anyway*)**.
3. **Bước 3 – Hoàn tất & Khởi chạy:** Khi hệ thống thông báo *"Đã cài đặt ứng dụng"*, nhấn **`Mở` (*Open*)** để trải nghiệm thực tế trên điện thoại.

---

## PHẦN 5. SỬ DỤNG THÀNH QUẢ, TƯƠNG TÁC THỰC TẾ VÀ ĐÁNH GIÁ KẾT QUẢ

### 5.1. Minh chứng hình ảnh tương tác thực tế trên thiết bị Android
Dưới đây là chuỗi hình ảnh ghi lại trực tiếp quá trình mở ứng dụng vừa cài đặt trên điện thoại Android thật, tương tác chuyển đổi qua lại giữa cả **3 màn hình**, kiểm thử bắt lỗi bỏ trống dữ liệu và giải phương trình thực tế:

| Màn hình 1: Trang chủ thông báo bài toán | Màn hình 2: Thông tin tác giả | Màn hình 3: Giao diện nhập Input |
| :-: | :-: | :-: |
| <img src="./Image/09_Trang%20ch%E1%BB%A7%20m%C3%A0n%20h%C3%ACnh%20%C4%91i%E1%BB%87n%20tho%E1%BA%A1i.jpeg" alt="Hình 8: Giao diện Trang chủ Screen1 chạy thực tế trên điện thoại Android" width="260" /> | <img src="./Image/10_Giao%20di%E1%BB%87n%20t%C3%A1c%20gi%E1%BA%A3%20tr%C3%AAn%20m%C3%A0n%20h%C3%ACnh%20%C4%91i%E1%BB%87n%20tho%E1%BA%A1i.jpeg" alt="Hình 9: Giao diện Thông tin tác giả Screen2 chạy thực tế trên điện thoại Android" width="260" /> | <img src="./Image/11_Giao%20di%E1%BB%87n%20%C4%91i%E1%BB%87n%20tho%E1%BA%A1i%20nh%E1%BA%ADp%20d%E1%BB%AF%20li%E1%BB%87u%20.jpeg" alt="Hình 10: Giao diện Giải phương trình Screen3 khi mới mở trên điện thoại Android" width="260" /> |
| *Hình 8: Mở ứng dụng tại `Screen1`, hiển thị rõ đề bài `ax + b = 0` và 2 nút điều hướng.* | *Hình 9: Bấm "Xem thông tin tác giả" chuyển mượt sang `Screen2`, hiển thị đúng thông tin SV Hoàng Đình Hiếu (`K235480106025`).* | *Hình 10: Bấm "Vào giải toán" mở `Screen3` với 2 ô gợi ý nhập hệ số `a`, `b`, nút Giải và vùng Output.* |

| Kiểm thử bắt lỗi ngoại lệ (Bỏ trống ô nhập) | Kiểm thử giải toán thực tế (`a = 6, b = 12`) |
| :-: | :-: |
| <img src="./Image/12_Giao%20di%E1%BB%87n%20%C4%91i%E1%BB%87n%20tho%E1%BA%A3i%20tr%E1%BA%A3%20l%E1%BB%9Di%20b%E1%BB%8F%20tr%E1%BB%91ng.jpeg" alt="Hình 11: Kiểm thử bấm Giải khi bỏ trống dữ liệu trên điện thoại Android" width="260" /> | <img src="./Image/13_Giao%20di%E1%BB%87n%20%C4%91i%E1%BB%87n%20tho%E1%BA%A1i%20k%E1%BA%BFt%20qu%E1%BA%A3%20ph%C6%B0%C6%A1ng%20tr%C3%ACnh%20.jpeg" alt="Hình 12: Kết quả giải phương trình 6x + 12 = 0 ra nghiệm x = -2 trên điện thoại Android" width="260" /> |
| *Hình 11: Không nhập số mà bấm ngay "Giải phương trình" $\rightarrow$ App không bị văng lỗi, xuất thông báo nhắc nhở rõ ràng.* | *Hình 12: Nhập `a = 6`, `b = 12` ($6x + 12 = 0$) và bấm Giải $\rightarrow$ Nhận về kết quả chính xác `x = -2`.* |

---

### 5.2. Bảng tổng hợp kết quả kiểm thử tương tác (Test Cases)

| Mã TC | Thao tác tương tác trên giao diện | Dữ liệu Input | Kết quả kỳ vọng | Kết quả thực tế nhận về (Output) | Kết luận |
| :-: | :--- | :--- | :--- | :--- | :-: |
| **TC01** | Từ `Screen1` chạm nút **"Xem thông tin tác giả"** | *(Không có)* | Mở `Screen2`, hiển thị đầy đủ Họ tên, MSSV, Lớp, Môn học | Mở tức thì `Screen2`, hiển thị chính xác thông tin tác giả *(Hình 9)* | **Đạt** |
| **TC02** | Tại `Screen2` chạm nút **"Quay lại màn hình chính"** | *(Không có)* | Đóng `Screen2` (`close screen`), trở về `Screen1` | Trở về `Screen1` mượt mà, không tạo bản sao màn hình thừa | **Đạt** |
| **TC03** | Từ `Screen1` chạm nút **"Vào giải toán"** | *(Không có)* | Mở `Screen3` với 2 ô nhập hệ số trống và dòng gợi ý `Hint` | Mở đúng `Screen3`, bố cục cân đối, rõ ràng *(Hình 10)* | **Đạt** |
| **TC04** | Để trống `a`, `b` (hoặc nhập chữ cái) rồi bấm **"Giải phương trình"** | `a = ""`<br>`b = ""` | Không bị lỗi *Runtime Error*, hiện thông báo nhắc nhập số hợp lệ | Hiển thị: `"Vui lòng nhập đầy đủ số hợp lệ cho a và b!"` *(Hình 11)* | **Đạt** |
| **TC05** | Nhập hệ số nguyên có nghiệm âm rồi bấm **"Giải phương trình"** | `a = 6`<br>`b = 12` | Phương trình $6x + 12 = 0$ có nghiệm duy nhất $x = -2$ | Hiển thị: `"Kết quả: Nghiệm duy nhất x =-2"` *(Hình 12)* | **Đạt** |
| **TC06** | Bấm **"Nhập lại"**, thử trường hợp nghiệm dương / thập phân | `a = 2, b = -4`<br>và `a = 4, b = 2` | Xóa sạch số cũ; lần lượt cho nghiệm $x = 2$ và $x = -0.5$ | Nút *Nhập lại* xóa sạch 2 ô; tính đúng $x = 2$ và $x = -0.5$ | **Đạt** |
| **TC07** | Kiểm thử trường hợp suy biến vô nghiệm ($a = 0, b \neq 0$) | `a = 0`<br>`b = 5` | Không xảy ra lỗi chia cho `0` (*Division by zero*), báo vô nghiệm | Hiển thị: `"Kết quả: Phương trình vô nghiệm."` | **Đạt** |
| **TC08** | Kiểm thử trường hợp vô số nghiệm ($a = 0, b = 0$) | `a = 0`<br>`b = 0` | Báo phương trình có vô số nghiệm | Hiển thị: `"Kết quả: Phương trình có vô số nghiệm."` | **Đạt** |

---

### 5.3. Đánh giá kết quả thực nghiệm & Hướng phát triển

1. **Đánh giá về tính chính xác và độ ổn định kỹ thuật:**
   - **Thuật toán chính xác 100%:** Ứng dụng giải quyết trọn vẹn mọi trường hợp của phương trình bậc nhất $ax + b = 0$ (nghiệm nguyên dương, nguyên âm, số thập phân, vô nghiệm, vô số nghiệm), đặc biệt **chặn trước phép chia cho `0`** ở hai nhánh `else if` nên tuyệt đối không xảy ra lỗi sập ứng dụng (*Divide by zero crash*).
   - **Xử lý ngoại lệ an toàn:** Khối kiểm tra `not (is number?)` hoạt động hiệu quả khi người dùng bấm Giải lúc chưa nhập dữ liệu (như minh chứng ở *Hình 11*), bảo vệ ứng dụng khỏi lỗi ép kiểu chuỗi rỗng sang số.
   - **Điều hướng 3 màn hình tối ưu:** Cơ chế kết hợp `open another screen` ở màn hình gốc và `close screen` ở 2 màn hình con giúp tốc độ chuyển trang phản hồi tức thì, không gặp hiện tượng trễ hay chồng lắp màn hình khi bấm qua lại nhiều lần.

2. **Đánh giá về giao diện và trải nghiệm người dùng (UI/UX):**
   - Giao diện thực tế trên điện thoại Android (*Hình 8 – Hình 12*) hiển thị chữ tiếng Việt sắc nét, phân tách rõ vùng thẻ trắng thông tin trên nền xám nhạt, nút hành động chính (*Vào giải toán*, *Giải phương trình*) được tô màu xanh nổi bật giúp người dùng định vị thao tác ngay lập tức.
   - Các dòng chữ gợi ý (`Hint`) trong ô nhập liệu biến mất tự động ngay khi người dùng chạm gõ số và xuất hiện trở lại khi nhấn nút *"Nhập lại"*, mang lại trải nghiệm rất tự nhiên.

3. **Nhận diện hạn chế nhỏ từ kết quả thực tế & Hướng cải tiến:**
   - *Quan sát thực tế:* Ở *Hình 12* (`Kết quả: Nghiệm duy nhất x =-2`), dấu trừ `-` của số âm nằm hơi sát dấu `=` (nếu thêm một khoảng trắng cuối chuỗi `"Kết quả: Nghiệm duy nhất x = "` hoặc định dạng chuỗi sẽ thoáng mắt hơn). Ngoài ra, với các phép chia không hết như `a = 3, b = 1`, kết quả thập phân tuần hoàn `-0.33333` sẽ hiển thị khá dài.
   - *Hướng nâng cấp:*
     - Sử dụng thêm khối **`format as decimal number`** (trong nhóm `Math`, đặt `places = 2` hoặc `4`) để làm tròn đẹp các nghiệm thập phân vô hạn tuần hoàn.
     - Bổ sung ảnh biểu tượng riêng (*App Icon*) tại thuộc tính `Icon` của `Screen1` và mở rộng thêm màn hình giải phương trình bậc hai $ax^2 + bx + c = 0$.

4. **Tổng kết về công cụ MIT App Inventor:**
   - Qua thực nghiệm từ khâu thiết kế, lắp khối lệnh, xuất `.apk` / mã `QR` cho đến khi cầm điện thoại thật thao tác nhận kết quả, có thể khẳng định **MIT App Inventor là công cụ nhập môn lập trình di động vô cùng trực quan và hiệu quả**: giúp người học hiểu trọn vẹn vòng đời phát triển một ứng dụng Android thực thụ (UI $\rightarrow$ Logic $\rightarrow$ Build `.APK`/`QR` $\rightarrow$ Kiểm thử giả lập & thiết bị thật) một cách nhẹ nhàng, logic và đầy hứng thú.

---

## 📂 CẤU TRÚC THƯ MỤC KHO MÃ NGUỒN (REPOSITORY)

```text
MobileBT1/
├── README.md                 # Báo cáo chi tiết toàn bộ bài tập & hình ảnh minh chứng
├── Image/                    # Thư mục chứa 12 hình ảnh giao diện, khối lệnh MIT App Inventor & Điện thoại thật
└── file app/
    └── GiaiPTBacNhat.aia     # Tệp mã nguồn gốc dự án MIT App Inventor (dùng để Import trực tiếp)
```

### Hướng dẫn mở lại dự án nguồn `.aia` trên MIT App Inventor:
1. Tải tệp `GiaiPTBacNhat.aia` trong thư mục `file app/` về máy tính.
2. Truy cập [https://ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu) $\rightarrow$ chọn menu **`Projects`** $\rightarrow$ **`Import project (.aia) from my computer...`**.
3. Chọn tệp `GiaiPTBacNhat.aia` vừa tải để xem toàn bộ thiết kế `Designer`, khối lệnh `Blocks` hoặc nhấn `Build` xuất lại file `.apk` mới bất kỳ lúc nào.

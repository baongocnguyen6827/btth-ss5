# BÁO CÁO PHƯƠNG PHÁP LUẬN CHẨN ĐOÁN BIẾN ĐỘNG BIÊN LỢI NHUẬN GỘP QUÝ 3/2024
## Công ty Cổ phần Sữa Việt Nam (Vinamilk) — Phân rã KPI Driver Tree, Mô hình PVM & Quản trị Rủi ro Phân tích

- **Đơn vị thực hiện:** Bộ phận Phân tích Dữ liệu Kinh doanh (Senior Business Analyst — Vinamilk)
- **Đối tượng tiếp nhận:** Ban Điều hành (Executive Board) & Khối Tài chính – Kinh doanh – Chuỗi cung ứng
- **Nguồn dữ liệu kiểm định:** `vinamilk_sales_pvm_q3.csv` (300 bản ghi), `DATA_DICTIONARY.md`
- **Tệp dữ liệu đầu ra đã làm sạch:** `vinamilk_sales_pvm_q3_cleaned.csv` (300 bản ghi sạch / 0 bản ghi cách ly)
- **Nguyên tắc tính toán:** 100% phép kiểm định, đối soát và thống kê được thực thi độc lập trong Python Sandbox (sai số số học = 0.000000 tỷ VNĐ).

---

## 1. EXECUTIVE SUMMARY (TÓM TẮT ĐIỀU HÀNH — THEO NGUYÊN TẮC MINTO PYRAMID)

### Kết luận trọng tâm (Governing Thought)
> **Biên lợi nhuận gộp Quý 3/2024 giảm 1.8 điểm phần trăm (đpt) KHÔNG xuất phát từ sự dịch chuyển cơ cấu sản phẩm sang nhóm biên thấp như Sữa đặc, mà là hệ quả cộng hưởng của hai nhóm nguyên nhân chính: (1) Sụt giảm sản lượng trên diện rộng (-3.50%) đi kèm chiết khấu giá bán kém hiệu quả (-0.84% giá gia quyền, không tạo kích cầu sản lượng) gây hụt thu thuần -13.23 tỷ VNĐ — tập trung 54.83% tại ngành hàng chủ lực Sữa bột ở kênh Showroom Giấc Mơ Sữa Việt và Tạp hóa GT; và (2) Áp lực chi phí giá vốn (COGS) & đòn bẩy hoạt động âm ước tính giải thích khoảng 1.27–1.33 đpt còn lại, hiện đang thiếu dữ liệu Tầng 4 để định lượng trực tiếp và cần truy xuất gấp từ Phòng Kế toán – Cung ứng.**

### 4 Phát hiện định lượng cốt lõi từ Python Sandbox
1. **Hụt thu thuần -13.23 tỷ VNĐ (-3.87% so với kế hoạch), trong đó Sản lượng là động lực kéo giảm số 1:** Doanh thu thực tế đạt **328.85 tỷ VNĐ** so với kế hoạch **342.08 tỷ VNĐ**. Theo chuẩn `DATA_DICTIONARY.md`, **Biến động Sản lượng (Volume Variance)** chiếm **-10.45 tỷ VNĐ (78.96%)** và **Biến động Giá bán (Price Variance)** chiếm **-2.78 tỷ VNĐ (21.04%)**.
2. **Bác bỏ giả định "Mix Shift tiêu cực sang Sữa đặc":** Phân rã PVM 3 nhân tố cấp danh mục chứng minh **Hiệu ứng Cơ cấu (Portfolio Mix Effect) mang dấu DƯƠNG (+1.53 tỷ VNĐ trên toàn bộ 6 ngành hàng; +2.05 tỷ VNĐ trên 4 ngành sữa cốt lõi)**. Tỷ trọng sản lượng Sữa đặc thực tế **giảm -0.19 đpt** (do giảm sản lượng sâu nhất -4.61%), trong khi tỷ trọng Sữa bột **tăng nhẹ +0.12 đpt**. Tuy vậy, do Sữa bột chiếm **61.53%** tổng doanh thu kế hoạch, mức hụt thu tuyệt đối **-7.26 tỷ VNĐ** tại Sữa bột vẫn gây thất thoát khối lợi nhuận gộp lớn nhất.
3. **Chính sách chiết khấu giá bán thất bại trong việc kích cầu nhưng bào mòn trực tiếp biên gộp:** Có tới **148/300 bản ghi (49.33%)** bán dưới giá kế hoạch (-2% đến -4%), kéo chỉ số giá bình quân gia quyền giảm **-0.84%** ($t = -7.93, p = 2.12 \times 10^{-15}$). Kiểm định tương quan giữa `% thay đổi giá` và `% thay đổi sản lượng` cho thấy **không có mối liên hệ có ý nghĩa thống kê** (Pearson $r = -0.0363, p = 0.5306$). Phân tích độ nhạy cho thấy giảm giá thuần -0.84% trực tiếp bào mòn biên lợi nhuận gộp khoảng **-0.47 đến -0.53 đpt** (tại nền biên gộp tham chiếu 38%–45%).
4. **Khoảng trống dữ liệu trọng yếu (Critical Data Gap) ở Tầng 4 (COGS):** Vì giảm giá thuần chỉ giải thích tối đa ~0.53 đpt trong mức suy giảm -1.80 đpt và Mix Effect mang dấu dương, phần suy giảm **~1.27–1.33 đpt còn lại** nhiều khả năng đến từ biến động Giá vốn hàng bán (nguyên liệu sữa thô, bao bì, nhân công trực tiếp, định phí phân bổ khi sản lượng giảm -3.50%). Tệp `vinamilk_sales_pvm_q3.csv` hiện **không chứa trường COGS/Gross Profit** và **thiếu tháng 07/2024**, đòi hỏi hành động liên phòng ban ngay lập tức.

---

## 2. KẾT QUẢ DATA PROFILING & DATA SANITY CHECK (BƯỚC 0)

Toàn bộ quá trình tiền kiểm định được thực thi tự động trong Python Sandbox trên tệp `vinamilk_sales_pvm_q3.csv` và đối chiếu chéo với `DATA_DICTIONARY.md`.

### 2.1. Hồ sơ cấu trúc & Độ toàn vẹn dữ liệu (Data Sanity Check)

| Hạng mục kiểm định | Kết quả đo đạc (Python Sandbox) | Đánh giá đạt chuẩn |
| :--- | :--- | :---: |
| **Kích thước tập dữ liệu** | **300 dòng × 16 cột** (2 tháng × 5 vùng × 5 kênh × 6 ngành hàng — thiết kế cân bằng đầy đủ) | Đạt |
| **Giá trị bị thiếu (Null / NaN)** | **0 / 4,800 ô dữ liệu** (0.00% trên toàn bộ 16 cột) | Đạt |
| **Dữ liệu trùng lặp (Duplicates)** | **0 dòng trùng toàn phần**, **0 `record_id` trùng**, **0 khóa nghiệp vụ trùng** | Đạt |
| **Kiểm tra giá trị bất hợp lý ($\le 0$)** | **0 giá trị âm hoặc bằng 0** tại các cột sản lượng, đơn giá, doanh thu | Đạt |
| **Phân rã Dữ liệu gốc = Sạch + Cách ly** | **300 dòng gốc = 300 dòng sạch + 0 dòng cách ly** (Lưu tại `vinamilk_sales_pvm_q3_cleaned.csv`) | Đạt |
| **Phát hiện ngoại lệ (IQR theo ngành hàng)** | **1 bản ghi** vượt nhẹ ngưỡng IQR trên: `PVM_0186` (Sữa đặc, Miền Tây, MT, 2024-09; `actual_volume = 21,194` vs ngưỡng trên `20,943.4`). Tuy nhiên, sản lượng chỉ tăng `+2.00%` so với kế hoạch (`20,779`) → **Dữ liệu kinh doanh hợp lệ, giữ lại.** | Hợp lệ |
| **Độ khớp số học từng dòng (Row-level Math)** | Sai lệch tối đa giữa giá trị tính chính xác từ `(Q, P)` và cột làm tròn 4 chữ số trong CSV: $\le 0.00005$ tỷ VNĐ (doanh thu, volume/price var) và $\le 0.000097$ tỷ VNĐ (total var). | Đạt |

### 2.2. Đối soát Control Totals với `DATA_DICTIONARY.md`

| Chỉ tiêu đối soát | Chuẩn `DATA_DICTIONARY.md` | Tổng cột CSV (làm tròn 4 số) | Tính chính xác từ `Q × P` (Sandbox) | Sai lệch đối soát |
| :--- | :---: | :---: | :---: | :---: |
| **Tổng Doanh thu kế hoạch (Budget)** | 342.08 tỷ VNĐ | 342.0816 tỷ VNĐ | 342.081429 tỷ VNĐ | 0.00 tỷ (Khớp 100%) |
| **Tổng Doanh thu thực tế (Actual)** | 328.85 tỷ VNĐ | 328.8468 tỷ VNĐ | 328.846882 tỷ VNĐ | 0.00 tỷ (Khớp 100%) |
| **Tổng chênh lệch (Total Variance)** | -13.23 tỷ VNĐ | -13.2348 tỷ VNĐ | -13.234547 tỷ VNĐ | 0.00 tỷ (Khớp 100%) |
| **Biến động Sản lượng (Volume Variance)** | -10.45 tỷ VNĐ | -10.4502 tỷ VNĐ | -10.450212 tỷ VNĐ | 0.00 tỷ (Khớp 100%) |
| **Biến động Giá bán (Price Variance)** | -2.78 tỷ VNĐ | -2.7838 tỷ VNĐ | -2.784335 tỷ VNĐ | 0.00 tỷ (Khớp 100%) |
| **Biến động Mix cấp dòng SKU** | -0.00 tỷ VNĐ | -0.0008 tỷ VNĐ* | 0.000000 tỷ VNĐ | 0.00 tỷ (Khớp 100%) |

*\*Ghi chú kỹ thuật: Giá trị `-0.0008` tỷ VNĐ ở tổng cột `mix_variance_bil` trong tệp CSV gốc phát sinh hoàn toàn từ nhiễu làm tròn 4 chữ số thập phân ($\pm 0.0001$ tỷ/dòng). Khi tính bằng số thực chính xác từ `(Q, P)`, phần dư cấp dòng bằng đúng `0.000000000000000` tỷ VNĐ.*

### 2.3. Cảnh báo phạm vi & độ đầy đủ dữ liệu (Data Scope & Completeness Flags)
- **Phạm vi thời gian:** Tệp dữ liệu chỉ chứa **Tháng 08/2024 (150 dòng)** và **Tháng 09/2024 (150 dòng)**, **chưa có dữ liệu Tháng 07/2024** của Quý 3.
- **Phạm vi danh mục & kênh:** Dữ liệu gồm **6 ngành hàng** (4 ngành hàng sữa cốt lõi: Sữa bột, Sữa nước/Sữa tươi, Sữa chua, Sữa đặc — chiếm 80.02% doanh thu kế hoạch; cộng thêm 2 ngành hàng mở rộng: Nước giải khát và Kem — chiếm 19.98%) và **5 kênh phân phối** (3 kênh trọng yếu: GT, MT, Showroom Giấc Mơ Sữa Việt — chiếm 60.30% doanh thu kế hoạch; cộng thêm E-Commerce và Trường học — chiếm 39.70%).
- **Thiếu dữ liệu Chi phí (Tầng 1 – COGS & Tầng 4):** Tệp `vinamilk_sales_pvm_q3.csv` **không có** các trường `COGS`, `Gross Profit`, `Gross Margin %`, chi phí sữa thô, bao bì và nhân công trực tiếp. Báo cáo **tuyệt đối không suy diễn số liệu COGS** mà chỉ định lượng chính xác các tầng có dữ liệu và ghi rõ yêu cầu bổ sung.

---

## 3. CÂY PHÂN RÃ CHỈ SỐ KPI (KPI DRIVER TREE — NHIỆM VỤ 1)

### 3.1. Sơ đồ Cây Phân rã KPI 4 Tầng (Mermaid)

```mermaid
graph TD
    GM["Tầng 1: Biên lợi nhuận gộp (Gross Margin %) = Lợi nhuận gộp / Doanh thu thuần (Giảm 1.8 đpt YoY)"]
    GP["Tầng 1: Lợi nhuận gộp (Gross Profit) = Doanh thu thuần (-) Giá vốn hàng bán"]
    NR["Tầng 1: Doanh thu thuần (Net Revenue) | Thực tế: 328.85 tỷ vs KH: 342.08 tỷ (-13.23 tỷ)"]
    COGS["Tầng 1: Giá vốn hàng bán (COGS) | Thiếu dữ liệu CSV - Cần bổ sung từ Kế toán"]

    GM -->|"(/) Mẫu số"| NR
    GM -->|"(/) Tử số"| GP
    GP -->|"(+) Thành phần dương"| NR
    GP -->|"(-) Trừ đi"| COGS

    %% Tầng 2: 4 ngành hàng sữa cốt lõi (+ nhóm mở rộng đối khớp)
    C1["Tầng 2: Sữa tươi / Sữa nước | Q1 x P1 = 22.57 tỷ (-1.29 tỷ)"]
    C2["Tầng 2: Sữa chua | Q1 x P1 = 20.30 tỷ (-1.05 tỷ)"]
    C3["Tầng 2: Sữa bột | Q1 x P1 = 203.22 tỷ (-7.26 tỷ)"]
    C4["Tầng 2: Sữa đặc | Q1 x P1 = 17.15 tỷ (-0.92 tỷ)"]
    C5["Tầng 2 (Mở rộng CSV): NGK & Kem | Q1 x P1 = 65.62 tỷ (-2.72 tỷ)"]

    NR -->|"(+) Tổng hợp"| C1
    NR -->|"(+) Tổng hợp"| C2
    NR -->|"(+) Tổng hợp"| C3
    NR -->|"(+) Tổng hợp"| C4
    NR -->|"(+) Đối khớp 300 dòng"| C5

    %% Phân rã Sản lượng x Đơn giá
    VOL["Tổng Sản lượng tiêu thụ (Q) | Thực tế: 4,416,881 vs KH: 4,577,203 (-3.50%)"]
    ASP["Giá bán bình quân đơn vị (ASP) | Thực tế: 74,452 đ vs KH: 74,736 đ (Chỉ số giá -0.84%)"]

    C1 -.->|"(×) Sản lượng × Đơn giá"| VOL
    C2 -.->|"(×) Sản lượng × Đơn giá"| VOL
    C3 -.->|"(×) Sản lượng × Đơn giá"| VOL
    C4 -.->|"(×) Sản lượng × Đơn giá"| VOL
    C3 -.->|"(×) Tác động Giá lớn nhất (-1.33 tỷ)"| ASP

    %% Tầng 3: 3 kênh phân phối trọng yếu (+ 2 kênh mở rộng)
    CH_GT["Tầng 3: Kênh Đại lý truyền thống (GT) | Q1: 914,128 đv (-3.49%) | DT: 68.56 tỷ (-3.69 tỷ)"]
    CH_MT["Tầng 3: Kênh Siêu thị hiện đại (MT) | Q1: 853,704 đv (-3.53%) | DT: 65.38 tỷ (-1.21 tỷ)"]
    CH_SR["Tầng 3: Showroom Giấc Mơ Sữa Việt | Q1: 886,487 đv (-4.05%) | DT: 63.62 tỷ (-3.84 tỷ)"]
    CH_OT["Tầng 3 (Mở rộng CSV): E-Commerce & Trường học | Q1: 1,762,562 đv (-3.22%) | DT: 131.29 tỷ (-4.50 tỷ)"]

    VOL -->|"(+) Kênh phân phối"| CH_GT
    VOL -->|"(+) Kênh phân phối"| CH_MT
    VOL -->|"(+) Kênh phân phối"| CH_SR
    VOL -->|"(+) Đối khớp 300 dòng"| CH_OT

    %% Tầng 4: Cấu trúc COGS
    RM["Tầng 4: Chi phí nguyên liệu sữa thô (Sữa tươi thu mua, bột sữa NK) | Thiếu dữ liệu"]
    PK["Tầng 4: Chi phí bao bì đóng gói (Hộp Tetra Pak, lon thiếc, màng co) | Thiếu dữ liệu"]
    DL["Tầng 4: Chi phí nhân công trực tiếp & Định phí SX chung | Thiếu dữ liệu"]

    COGS -->|"(+) Cấu phần COGS"| RM
    COGS -->|"(+) Cấu phần COGS"| PK
    COGS -->|"(+) Cấu phần COGS"| DL
```

### 3.2. Bảng số liệu Tầng 1 & Tầng 2 (Thực tế vs Kế hoạch — Tính từ Python Sandbox)

#### A. Chỉ số Tầng 1 (Tổng hợp toàn danh mục — 300 bản ghi)

| Chỉ số Tầng 1 | Kế hoạch (Budget) | Thực tế (Actual) | Chênh lệch (Variance) | % Biến động | Trạng thái dữ liệu |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Doanh thu thuần (Net Revenue)** | **342.0814 tỷ VNĐ** | **328.8469 tỷ VNĐ** | **-13.2345 tỷ VNĐ** | **-3.87%** | Đã kiểm chứng Sandbox |
| **Tổng Sản lượng (Total Volume)** | 4,577,203 đơn vị | 4,416,881 đơn vị | -160,322 đơn vị | -3.50% | Đã kiểm chứng Sandbox |
| **Giá bán bình quân hỗn hợp (Blended ASP)** | 74,736 VNĐ | 74,452 VNĐ | -284 VNĐ | -0.38%* | Đã kiểm chứng Sandbox |
| **Giá vốn hàng bán (COGS)** | *Chưa có dữ liệu* | *Chưa có dữ liệu* | *N/A* | *N/A* | Thiếu trường trong CSV |
| **Lợi nhuận gộp (Gross Profit)** | *Chưa có dữ liệu* | *Chưa có dữ liệu* | *N/A* | *N/A* | Thiếu trường trong CSV |
| **Biên lợi nhuận gộp (Gross Margin %)** | *Tham chiếu YoY* | *Giảm 1.80 đpt YoY* | **-1.80 đpt** | *N/A* | Theo đề bài (thiếu COGS CSV) |

*\*Lưu ý: Blended ASP toàn danh mục chỉ giảm -0.38% (ít hơn mức giảm chỉ số giá thuần -0.84%) vì tỷ trọng Sữa bột đơn giá cao tăng nhẹ (+0.12 đpt), tạo hiệu ứng cơ cấu dương bù trừ một phần cho việc giảm giá bán.*

#### B. Chỉ số Tầng 2 theo Ngành hàng (4 ngành hàng sữa cốt lõi & Đối khớp 6 ngành hàng)

| Ngành hàng (Tầng 2) | Sản lượng KH ($Q_0$) | Sản lượng TT ($Q_1$) | % Biến động SL | Đơn giá KH ($P_0$, VNĐ) | Đơn giá TT ($P_1$, VNĐ) | % Biến động Giá | Doanh thu KH (tỷ VNĐ) | Doanh thu TT (tỷ VNĐ) | Chênh lệch DT (tỷ VNĐ) | % Đóng góp hụt thu |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Sữa bột (`Sua Bot`)** | 794,239 | 771,881 | -2.82% | 265,000 | 263,275 | -0.65% | 210.4733 | 203.2171 | **-7.2563** | **54.83%** |
| **2. Sữa tươi / Sữa nước (`Sua Nuoc`)** | 745,598 | 716,337 | -3.92% | 32,000 | 31,503 | **-1.55%** | 23.8591 | 22.5670 | -1.2921 | 9.76% |
| **3. Sữa chua (`Sua Chua`)** | 762,307 | 729,682 | -4.28% | 28,000 | 27,814 | -0.66% | 21.3446 | 20.2955 | -1.0491 | 7.93% |
| **4. Sữa đặc (`Sua Dac`)** | 752,815 | 718,126 | **-4.61%** | 24,000 | 23,884 | -0.48% | 18.0676 | 17.1519 | -0.9156 | 6.92% |
| **Tổng phụ 4 ngành sữa cốt lõi** | **3,054,959** | **2,936,026** | **-3.89%** | **89,607** | **89,656** | **-0.72%*** | **273.7446** | **263.2315** | **-10.5132** | **79.44%** |
| 5. Nước giải khát (`Nuoc Giai Khat`) | 788,485 | 764,532 | -3.04% | 42,000 | 41,427 | -1.36% | 33.1164 | 31.6723 | -1.4440 | 10.91% |
| 6. Kem (`Kem`) | 733,759 | 716,323 | -2.38% | 48,000 | 47,385 | -1.28% | 35.2204 | 33.9431 | -1.2774 | 9.65% |
| **Tổng cộng toàn danh mục (6 ngành)** | **4,577,203** | **4,416,881** | **-3.50%** | **74,736** | **74,452** | **-0.84%*** | **342.0814** | **328.8469** | **-13.2345** | **100.00%** |

*\*Chỉ số biến động giá gia quyền theo sản lượng thực tế ($\frac{\sum Q_{1,i}(P_{1,i}-P_{0,i})}{\sum Q_{1,i}P_{0,i}}$): nhóm 4 ngành sữa cốt lõi giảm `-0.72%`, toàn danh mục 6 ngành giảm `-0.84%`.*

#### C. Bảng số liệu bổ sung Tầng 3 theo Kênh phân phối (Sandbox Verification)

| Kênh phân phối (Tầng 3) | Sản lượng KH | Sản lượng TT | % Biến động SL | Doanh thu KH (tỷ) | Doanh thu TT (tỷ) | Volume Var (tỷ) | Price Var (tỷ) | Tổng chênh lệch (tỷ) | % Đóng góp hụt thu |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Showroom Giấc Mơ Sữa Việt** | 923,868 | 886,487 | **-4.05%** | 67.4598 | 63.6202 | -2.9821 | **-0.8576** | **-3.8396** | **29.01%** |
| **Tạp hóa truyền thống (GT)** | 947,203 | 914,128 | -3.49% | 72.2453 | 68.5590 | **-3.1115** | -0.5748 | **-3.6863** | **27.85%** |
| **Siêu thị hiện đại (MT)** | 884,953 | 853,704 | -3.53% | 66.5837 | 65.3780 | -1.2301 | **+0.0244** | -1.2057 | 9.11% |
| *Tổng phụ 3 kênh cây KPI* | *2,756,024* | *2,654,319* | *-3.69%* | *206.2888* | *197.5572* | *-7.3236* | *-1.4080* | *-8.7316* | *65.98%* |
| Trường học (`School`) | 931,623 | 896,692 | -3.75% | 71.3209 | 68.2908 | -2.3059 | -0.7241 | -3.0301 | 22.90% |
| Thương mại điện tử (`E-Commerce`) | 889,556 | 865,870 | -2.66% | 64.4717 | 62.9988 | -0.8207 | -0.6522 | -1.4729 | 11.13% |
| **Tổng cộng 5 kênh** | **4,577,203** | **4,416,881** | **-3.50%** | **342.0814** | **328.8469** | **-10.4502** | **-2.7843** | **-13.2345** | **100.00%** |

---

## 4. PHƯƠNG PHÁP LUẬN PHÂN RÃ PVM (PRICE – VOLUME – MIX — NHIỆM VỤ 2)

### 4.1. Định nghĩa ký hiệu toán học chuẩn mực
Xét danh mục gồm $N$ ngành hàng (hoặc SKU) $i \in \{1, 2, \dots, N\}$ so sánh giữa kỳ Kế hoạch/Cơ sở ($0$) và kỳ Thực tế ($1$):
- $Q_{0,i}, Q_{1,i}$: Sản lượng kế hoạch và thực tế của ngành hàng $i$; Tổng sản lượng toàn danh mục $Q_0 = \sum_{i=1}^N Q_{0,i}$ và $Q_1 = \sum_{i=1}^N Q_{1,i}$.
- $P_{0,i}, P_{1,i}$: Đơn giá bình quân kế hoạch và thực tế của ngành hàng $i$ ($P_{t,i} = R_{t,i} / Q_{t,i}$).
- $\bar{P}_0 = \frac{\sum_{i=1}^N Q_{0,i} P_{0,i}}{Q_0} = \sum_{i=1}^N \text{Mix}_{0,i} \cdot P_{0,i}$: Đơn giá bình quân gia quyền toàn danh mục kỳ kế hoạch.
- $\text{Mix}_{0,i} = \frac{Q_{0,i}}{Q_0}$ và $\text{Mix}_{1,i} = \frac{Q_{1,i}}{Q_1}$: Tỷ trọng sản lượng của ngành hàng $i$ kỳ kế hoạch và kỳ thực tế (với $\sum_i \text{Mix}_{0,i} = \sum_i \text{Mix}_{1,i} = 1$).
- Tổng biến động Doanh thu thuần:
$$\Delta R = R_1 - R_0 = \sum_{i=1}^N Q_{1,i} P_{1,i} - \sum_{i=1}^N Q_{0,i} P_{0,i}$$

### 4.2. Đặc tả hệ phương trình PVM 3 nhân tố & Cầu nối với `DATA_DICTIONARY.md`

#### (A) Phương pháp PVM 3 nhân tố cấp Danh mục (Portfolio PVM — Tách tường minh `Mix0`, `Mix1`)
Để tách bạch tác động của **quy mô sản lượng chung** với **sự thay đổi cơ cấu ngành hàng**, tổng biến động doanh thu $\Delta R$ được phân rã tuyệt đối không sai số thành 3 thành phần:

1. **Hiệu ứng Giá (Price Effect):** Đo lường tác động từ việc thay đổi đơn giá bán trên khối lượng thực tế tiêu thụ:
$$\Delta_{\text{Price}, i} = Q_{1,i} \times (P_{1,i} - P_{0,i}), \qquad \Delta_{\text{Price}} = \sum_{i=1}^N Q_{1,i}(P_{1,i} - P_{0,i})$$

2. **Hiệu ứng Sản lượng thuần (Pure Volume Effect):** Đo lường tác động thay đổi tổng quy mô sản lượng với giả định cơ cấu danh mục giữ nguyên như kế hoạch ($\text{Mix}_{0,i}$) và đơn giá giữ nguyên ở $P_{0,i}$:
$$\Delta_{\text{Pure Volume}, i} = (Q_1 - Q_0) \times \text{Mix}_{0,i} \times P_{0,i}, \qquad \Delta_{\text{Pure Volume}} = (Q_1 - Q_0) \times \bar{P}_0$$

3. **Hiệu ứng Cơ cấu sản phẩm (Mix Effect):** Đo lường tác động do tỷ trọng sản lượng dịch chuyển từ $\text{Mix}_{0,i}$ sang $\text{Mix}_{1,i}$ tại mức sản lượng thực tế $Q_1$ và đơn giá kế hoạch $P_{0,i}$:
$$\Delta_{\text{Mix}, i} = Q_1 \times (\text{Mix}_{1,i} - \text{Mix}_{0,i}) \times P_{0,i}$$
Do $\sum_{i=1}^N (\text{Mix}_{1,i} - \text{Mix}_{0,i}) = 1 - 1 = 0$, tổng hiệu ứng Mix toàn danh mục có thể viết tương đương dưới dạng chuẩn hóa quanh giá bình quân $\bar{P}_0$ (giúp nhận diện trực quan ngành hàng có giá trị cao/thấp hơn trung bình):
$$\Delta_{\text{Mix}} = \sum_{i=1}^N Q_1 (\text{Mix}_{1,i} - \text{Mix}_{0,i}) P_{0,i} \equiv \sum_{i=1}^N Q_1 (\text{Mix}_{1,i} - \text{Mix}_{0,i})(P_{0,i} - \bar{P}_0)$$

#### (B) Chứng minh tính khép kín toán học (Sai số = 0) & Liên kết với `DATA_DICTIONARY.md`
Cộng hai thành phần $\Delta_{\text{Pure Volume}, i}$ và $\Delta_{\text{Mix}, i}$ cho từng ngành hàng $i$:
$$\Delta_{\text{Pure Volume}, i} + \Delta_{\text{Mix}, i} = (Q_1 - Q_0)\frac{Q_{0,i}}{Q_0}P_{0,i} + Q_1\left(\frac{Q_{1,i}}{Q_1} - \frac{Q_{0,i}}{Q_0}\right)P_{0,i} = (Q_{1,i} - Q_{0,i})P_{0,i} \equiv \Delta_{\text{Volume (Data Dict)}, i}$$
Suy ra đẳng thức đối soát tuyệt đối cho cả 2 chuẩn:
$$\Delta_{\text{Price}} + \underbrace{\Delta_{\text{Pure Volume}} + \Delta_{\text{Mix}}}_{\Delta_{\text{Volume (Data Dict)}}} = \sum_{i=1}^N Q_{1,i}(P_{1,i} - P_{0,i}) + \sum_{i=1}^N (Q_{1,i} - Q_{0,i})P_{0,i} = \sum_{i=1}^N (Q_{1,i}P_{1,i} - Q_{0,i}P_{0,i}) = \Delta R$$

*Giải thích quan trọng cho Ban điều hành:* Ở công thức cấp dòng SKU trong `DATA_DICTIONARY.md`, vì mỗi dòng chỉ chứa 1 SKU duy nhất nên $(Q_{1,i}-Q_{0,i})P_{0,i}$ đã bao hàm cả hiệu ứng sản lượng lẫn hiệu ứng cơ cấu danh mục, dẫn tới phần dư $\Delta_{\text{Mix (SKU)}} = 0.00$ tỷ VNĐ. Khi nâng lên cấp danh mục đa ngành hàng (Portfolio PVM), ta tách được chính xác `-10.4502 tỷ` thành **Pure Volume Effect = `-11.9818 tỷ`** và **Portfolio Mix Effect = `+1.5316 tỷ`** với sai số bằng đúng `0`.

### 4.3. Kết quả kiểm chứng PVM từ Python Sandbox (Sai số = 0)

#### Bảng 4.3A: Phân rã PVM cho 4 ngành hàng sữa cốt lõi (200 bản ghi — Doanh thu KH: 273.74 tỷ, TT: 263.23 tỷ)

| Ngành hàng sữa cốt lõi | $\text{Mix}_0$ (%) | $\text{Mix}_1$ (%) | $\Delta\text{Mix}$ (đpt) | Price Effect (tỷ VNĐ) | Pure Volume Effect (tỷ VNĐ) | Mix Effect (tỷ VNĐ) | Mix chuẩn hóa $(P_0-\bar{P}_0)$ (tỷ) | Volume Var chuẩn DD* (tỷ VNĐ) | Tổng $\Delta R$ (tỷ VNĐ) | Sai số đối soát |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sữa bột (`Sua Bot`)** | 26.00% | 26.29% | **+0.29** | **-1.3314** | -8.1940 | +2.2691 | +1.5018 | -5.9249 | **-7.2563** | 0.000000 |
| **Sữa tươi / Sữa nước** | 24.41% | 24.40% | -0.01 | -0.3558 | -0.9289 | -0.0075 | +0.0135 | -0.9364 | -1.2921 | 0.000000 |
| **Sữa chua (`Sua Chua`)** | 24.95% | 24.85% | -0.10 | -0.1356 | -0.8310 | -0.0825 | +0.1816 | -0.9135 | -1.0491 | 0.000000 |
| **Sữa đặc (`Sua Dac`)** | 24.64% | 24.46% | **-0.18** | -0.0831 | -0.7034 | -0.1291 | +0.3530 | -0.8325 | -0.9156 | 0.000000 |
| **Tổng 4 ngành sữa cốt lõi** | **100.00%** | **100.00%** | **0.00** | **-1.9059 (18.13%)** | **-10.6572 (101.37%)** | **+2.0499 (-19.50%)** | **+2.0499** | **-8.6073 (81.87%)** | **-10.5132 (100%)** | **0.000000** |

#### Bảng 4.3B: Phân rã PVM toàn danh mục 6 ngành hàng (300 bản ghi — Đối khớp 100% Control Totals `DATA_DICTIONARY.md`)

| Ngành hàng (Toàn danh mục) | $\text{Mix}_0$ (%) | $\text{Mix}_1$ (%) | $\Delta\text{Mix}$ (đpt) | Price Effect (tỷ VNĐ) | Pure Volume Effect (tỷ VNĐ) | Mix Effect (tỷ VNĐ) | Mix chuẩn hóa $(P_0-\bar{P}_0)$ (tỷ) | Volume Var chuẩn DD* (tỷ VNĐ) | Tổng $\Delta R$ (tỷ VNĐ) | Sai số đối soát |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sữa bột (`Sua Bot`)** | 17.35% | 17.48% | +0.12 | **-1.3314** | -7.3721 | +1.4472 | +1.0391 | -5.9249 | **-7.2563** | 0.000000 |
| **Sữa tươi / Sữa nước** | 16.29% | 16.22% | -0.07 | -0.3558 | -0.8357 | -0.1007 | +0.1344 | -0.9364 | -1.2921 | 0.000000 |
| **Sữa chua (`Sua Chua`)** | 16.65% | 16.52% | -0.13 | -0.1356 | -0.7476 | -0.1659 | +0.2769 | -0.9135 | -1.0491 | 0.000000 |
| **Sữa đặc (`Sua Dac`)** | 16.45% | 16.26% | -0.19 | -0.0831 | -0.6328 | -0.1997 | +0.4222 | -0.8325 | -0.9156 | 0.000000 |
| Nước giải khát (`NGK`) | 17.23% | 17.31% | +0.08 | -0.4380 | -1.1599 | +0.1539 | -0.1200 | -1.0060 | -1.4440 | 0.000000 |
| Kem (`Kem`) | 16.03% | 16.22% | +0.19 | -0.4404 | -1.2336 | +0.3967 | -0.2210 | -0.8369 | -1.2774 | 0.000000 |
| **Tổng toàn danh mục (6 ngành)** | **100.00%** | **100.00%** | **0.00** | **-2.7843 (21.04%)** | **-11.9818 (90.53%)** | **+1.5316 (-11.57%)** | **+1.5316** | **-10.4502 (78.96%)** | **-13.2345 (100%)** | **0.000000** |

*\*Ghi chú: `Volume Var chuẩn DD = Pure Volume Effect + Mix Effect`. Sai số tuyệt đối của máy tính ở mức $5.7 \times 10^{-14}$ tỷ VNĐ (giới hạn làm tròn IEEE-754 float64, tương đương 0.000000 tỷ VNĐ).*

### 4.4. Chỉ rõ yếu tố chính kéo giảm Biên lợi nhuận gộp từ kết quả PVM
1. **Trên phương diện Doanh thu & Giá bán (đã đo đạc trực tiếp):**
   - **Yếu tố bào mòn trực tiếp biên gộp % (Direct Margin Compressor):** **Hiệu ứng Giá (`Price Effect = -2.7843 tỷ VNĐ`, chỉ số giá gia quyền `-0.84%`)**, dẫn đầu là **Sữa bột (`-1.3314 tỷ`, chiếm 47.82% tổng Price Effect)**, tiếp theo là Kem (`-0.4404 tỷ`), Nước giải khát (`-0.4380 tỷ`) và Sữa nước (`-0.3558 tỷ`, giảm giá sâu nhất `-1.55%`). Vì giảm giá không làm giảm giá vốn đơn vị, toàn bộ `-2.78 tỷ` này bị trừ thẳng vào Lợi nhuận gộp.
   - **Yếu tố gây sụt giảm quy mô & đòn bẩy hoạt động âm (Volume & Operating Leverage Drag):** **Hiệu ứng Sản lượng thuần (`Pure Volume Effect = -11.9818 tỷ VNĐ`; chuẩn DD `Volume Variance = -10.4502 tỷ VNĐ`, sản lượng chung giảm `-3.50%`)**, tập trung mạnh nhất ở **Sữa bột (`-5.9249 tỷ` Volume Var, `-7.2563 tỷ` Total Var = 54.83% toàn công ty)**. Sản lượng giảm làm chi phí cố định nhà máy (khấu hao, vận hành dây chuyền) phân bổ trên mỗi đơn vị sản phẩm tăng lên, gián tiếp kéo giảm biên gộp.
   - **Hiệu ứng Cơ cấu (Mix Effect = `+1.5316 tỷ VNĐ`):** **KHÔNG PHẢI nguyên nhân kéo giảm biên gộp** — trái lại, cơ cấu sản lượng nghiêng nhẹ về Sữa bột (+0.12 đpt) giúp **giảm nhẹ thiệt hại** so với kịch bản sản lượng giảm đều.
2. **Định lượng khoảng trống sang phía COGS (Tầng 4):**
   - Áp dụng công thức độ nhạy biên gộp thuần theo biến động giá $\Delta GM_{\text{price}} = (1 - GM_0)\frac{\Delta P/P_0}{1 + \Delta P/P_0}$ với $\Delta P/P_0 = -0.8396\%$ trong Python Sandbox:
     - Nếu biên gộp cơ sở $GM_0 = 38\% \rightarrow \Delta GM_{\text{price}} = -0.525\text{ đpt}$ (còn lại **-1.275 đpt** chưa giải thích).
     - Nếu biên gộp cơ sở $GM_0 = 40\% \rightarrow \Delta GM_{\text{price}} = -0.508\text{ đpt}$ (còn lại **-1.292 đpt** chưa giải thích).
     - Nếu biên gộp cơ sở $GM_0 = 42\% \rightarrow \Delta GM_{\text{price}} = -0.491\text{ đpt}$ (còn lại **-1.309 đpt** chưa giải thích).
     - Nếu biên gộp cơ sở $GM_0 = 45\% \rightarrow \Delta GM_{\text{price}} = -0.466\text{ đpt}$ (còn lại **-1.334 đpt** chưa giải thích).
   - **Kết luận chẩn đoán:** Riêng phía Doanh thu/Giá bán chỉ giải thích khoảng **26%–29%** (tức ~0.47–0.53 đpt) của mức sụt giảm biên lợi nhuận gộp `-1.80 đpt`. Phần lớn còn lại (**~71%–74%**, tương đương ~1.27–1.33 đpt) **bắt buộc phải được truy vết tại Tầng 4 (COGS: nguyên liệu sữa thô, bao bì, nhân công trực tiếp & định phí sản xuất)** ngay khi nhận được dữ liệu Kế toán quản trị.

---

## 5. QUY TRÌNH & MA TRẬN KIỂM ĐỊNH GIẢ THUYẾT CHẨN ĐOÁN (NHIỆM VỤ 3)

### 5.1. Quy trình chuẩn hóa 4 bước Kiểm định Giả thuyết cho Chuyên viên DA

```mermaid
flowchart LR
    S1["Bước 1: Hình thành Giả thuyết (Gắn nhánh Cây KPI, nêu rõ chiều tác động)"]
    S2["Bước 2: Xác định Dữ liệu truy vấn (Kiểm tra trường dữ liệu & khai báo Data Gap)"]
    S3["Bước 3: Kiểm chứng Số học trong Sandbox (Mã Python cô lập, sai số = 0, t-test/ANOVA/r)"]
    S4["Bước 4: Đánh giá Độ tin cậy & Nhân quả (Phân định Tương quan vs Nhân quả & HITL)"]

    S1 --> S2 --> S3 --> S4
```

1. **Bước 1 — Hình thành giả thuyết (Hypothesis Formulation):** Neo từng giả thuyết vào đúng một nhánh của Cây KPI (Tầng 2 – Ngành hàng, Tầng 3 – Kênh bán, Tầng 4 – Cấu phần COGS), phát biểu rõ ràng điều kiện chấp nhận/bác bỏ theo nguyên tắc MECE (không trùng lặp, không bỏ sót).
2. **Bước 2 — Xác định dữ liệu truy vấn (Data Scoping & Completeness Audit):** Lập bản đồ ánh xạ giữa giả thuyết và các trường dữ liệu thực tế trong kho dữ liệu. Nếu thiếu trường (như COGS Tầng 4), **dừng suy luận và gắn nhãn "Thiếu dữ liệu"** kèm đơn vị sở hữu nguồn dữ liệu cần bổ sung.
3. **Bước 3 — Kiểm chứng số học độc lập trong Python Sandbox (Deterministic Sandbox Verification):** Mọi phép cộng dồn, tỷ trọng, PVM, kiểm định trung bình (one-sample t-test), so sánh nhóm (ANOVA) và tương quan (Pearson/Spearman) phải chạy hoàn toàn bằng mã lệnh tái lập được (reproducible code), đối soát Control Totals bằng 0 sai số.
4. **Bước 4 — Đánh giá độ tin cậy & Phân định Tương quan vs Nhân quả (Confidence & Causality Gate):** Xác định mức độ bằng chứng (đủ chứng cứ kế toán/thống kê hay mới chỉ là tương quan đồng biến), loại trừ biến nhiễu (confounders như tính mùa vụ, chương trình khuyến mãi đối thủ) và trình duyệt qua cổng kiểm duyệt con người (Human-in-the-loop) cùng chuyên gia nghiệp vụ trước khi ban hành khuyến nghị.

### 5.2. Ma trận Kiểm định Giả thuyết Chẩn đoán (5 Giả thuyết kinh doanh thực tế)

| Tên giả thuyết | Dữ liệu cần có | Công thức kiểm tra | Kết quả đo đạc (Sandbox) | Kết luận |
| :--- | :--- | :--- | :--- | :--- |
| **H1: Tăng chi phí đầu vào Tầng 4 (nguyên liệu sữa thô, bao bì đóng gói, nhân công trực tiếp) đẩy COGS tăng, kéo giảm biên gộp** | `cogs_bil`, `raw_milk_cost`, `packaging_cost`, `direct_labor_cost`, `gross_profit_bil` theo SKU/tháng từ ERP Kế toán – Cung ứng. | $\Delta \text{COGS/Unit} = \frac{\text{COGS}_1}{Q_1} - \frac{\text{COGS}_0}{Q_0}$; $\Delta GM_{\text{COGS}} = -\Delta\left(\frac{\text{COGS}}{R}\right)$ | **Không tìm thấy trường COGS/Gross Profit trong `vinamilk_sales_pvm_q3.csv` (0/16 cột).** Tuy nhiên, phân tích độ nhạy gián tiếp cho thấy giảm giá thuần (`-0.84%`) chỉ giải thích ~`0.47–0.53 đpt` trong mức giảm `-1.80 đpt` → hàm ý còn khoảng **`1.27–1.33 đpt`** đến từ COGS & định phí phân bổ. | **Thiếu dữ liệu - cần bổ sung từ phòng Kế toán/Cung ứng** (Ưu tiên số 1 cần truy xuất gấp để khép kín bài toán -1.8 đpt). |
| **H2: Dịch chuyển cơ cấu sản phẩm (Mix Shift) sang nhóm hàng giá trị/biên thấp như Sữa đặc kéo giảm biên lợi nhuận** | `product_category`, `budget_volume_units`, `actual_volume_units`, `budget_price_vnd` (Có đủ trong CSV). | $\Delta \text{Mix}_i = \frac{Q_{1,i}}{Q_1} - \frac{Q_{0,i}}{Q_0}$; $\Delta_{\text{Mix}} = \sum Q_1(\text{Mix}_{1,i}-\text{Mix}_{0,i})P_{0,i}$ | Tỷ trọng sản lượng **Sữa đặc GIẢM `-0.19 đpt`** (16.45% → 16.26%, SL giảm sâu nhất `-4.61%`). Tỷ trọng **Sữa bột TĂNG `+0.12 đpt`** (17.35% → 17.48%; tăng `+0.29 đpt` trong 4 ngành sữa). **Portfolio Mix Effect DƯƠNG `+1.5316 tỷ`** (6 ngành) và **`+2.0499 tỷ`** (4 ngành sữa). | **BÁC BỎ** (Chứng cứ số học bác bỏ hoàn toàn: Mix dịch chuyển theo hướng thuận lợi nhẹ, KHÔNG phải nguyên nhân kéo giảm biên gộp). |
| **H3: Giảm giá bán bình quân / Chiết khấu thương mại diện rộng kéo giảm doanh thu thuần và bào mòn trực tiếp biên gộp** | `budget_price_vnd`, `actual_price_vnd`, `actual_volume_units`, `budget_volume_units` (Có đủ trong CSV). | $\Delta_{\text{Price}} = \sum Q_{1,i}(P_{1,i}-P_{0,i})$; t-test $\%\Delta P$ vs 0; Pearson $r(\%\Delta P, \%\Delta Q)$ | **Price Effect = `-2.7843 tỷ`** (21.04% tổng hụt thu; Sữa bột `-1.3314 tỷ`). **148/300 bản ghi (49.33%)** giảm giá (-2% đến -4%). Chỉ số giá gia quyền **`-0.84%`** ($t=-7.93, p=2.12\times 10^{-15}$); mạnh nhất tại Sữa nước (`-1.55%`). **Tương quan Giá vs Sản lượng: $r=-0.0363$ ($p=0.5306$)** → giảm giá không kích cầu sản lượng. | **XÁC NHẬN (Chứng cứ mạnh)** — Chiết khấu kém hiệu quả trực tiếp bào mòn ~0.47–0.53 đpt biên gộp mà không bù đắp được sản lượng. |
| **H4: Sụt giảm sản lượng nhóm giá trị/biên cao (Sữa bột) tại các kênh trọng yếu (GT, Showroom) gây xói mòn khối lợi nhuận gộp** | `product_category`, `channel`, `budget_volume_units`, `actual_volume_units`, `budget_price_vnd` (Có đủ trong CSV). | $\%\Delta Q = \frac{Q_1-Q_0}{Q_0}$; $\Delta_{\text{Vol}} = \sum (Q_{1,i}-Q_{0,i})P_{0,i}$; Phân tích chéo Ngành × Kênh | Tổng SL giảm **`-3.50%`** (`-160,322` đv, $t=-9.57, p=1.02\times 10^{-21}$), cả 6/6 ngành đều giảm ($p<0.01$). **Sữa bột** mất `-22,358` lon (`-2.82%`), gây **54.83% tổng hụt thu toàn công ty (`-7.2563 tỷ`)**. Riêng **Sữa bột tại GT (`-5.23%`, `-2.65 tỷ`) + Showroom (`-4.88%`, `-2.56 tỷ`)** chiếm **`-5.2041 tỷ` (39.32% tổng hụt thu toàn công ty)**. | **XÁC NHẬN (Động lực hụt thu số 1)** — Sụt giảm sản lượng Sữa bột tại GT & Showroom làm thu hẹp khối lợi nhuận gộp chủ lực và kích hoạt đòn bẩy hoạt động âm. |
| **H5: Sụt giảm tập trung cục bộ ở một vùng miền đơn lẻ hoặc trầm trọng hơn vào cuối quý (Tháng 9 vs Tháng 8)** | `region`, `month_period`, `budget_volume_units`, `actual_volume_units`, `total_variance_bil` (Có đủ trong CSV). | ANOVA $F$-test cho $\%\Delta Q$ theo 5 vùng & 5 kênh; so sánh hụt thu Tháng 08 vs Tháng 09. | Cả 5 vùng đều hụt thu: **Miền Bắc nặng nhất (`-3.53 tỷ`, `-5.16%`, 26.71% tổng hụt thu)**, Tây Nguyên (`-2.85 tỷ`), Miền Nam (`-2.58 tỷ`), Miền Trung (`-2.41 tỷ`), Miền Tây (`-1.86 tỷ`). ANOVA $\%\Delta Q$ theo vùng: **$F(4,295)=0.8554$** (không khác biệt thống kê). Tháng 09 (`-6.30 tỷ`, `-3.68%`) cải thiện nhẹ so với Tháng 08 (`-6.94 tỷ`, `-4.05%`). | **BÁC BỎ MỘT PHẦN** — Sụt giảm sản lượng mang tính hệ thống toàn quốc (không cục bộ), không xấu thêm trong tháng 9, nhưng Miền Bắc cần ưu tiên cứu vãn vì thiệt hại tuyệt đối lớn nhất. |

---

## 6. NGUYÊN TẮC QUẢN TRỊ RỦI RO AI TRONG PHÂN TÍCH CHẨN ĐOÁN (AI RISK GOVERNANCE)

Để đảm bảo các báo cáo có sự hỗ trợ của AI Agent tại Vinamilk đạt chuẩn kiểm toán nội bộ và loại bỏ rủi ro "ảo giác số liệu" (hallucination) trong ra quyết định điều hành, áp dụng bắt buộc **3 trụ cột Quản trị Rủi ro AI**:

### 6.1. Nguyên tắc "Không định lượng – Không kết luận" (Zero-Hallucination & Sandbox-Only Computation)
- **Cấm tuyệt đối tính nhẩm bằng mô hình ngôn ngữ (LLM Mental Math):** Mọi con số, tỷ lệ %, tổng đối soát và kiểm định thống kê bắt buộc phải xuất phát từ mã lệnh thực thi trong Python Sandbox cô lập và lưu vết kiểm toán (audit log).
- **Cấm suy diễn trên trường dữ liệu bị thiếu:** Khi tập dữ liệu thiếu biến cốt lõi (như COGS, chi phí sữa thô, bao bì hoặc Tháng 07/2024 trong bài toán này), AI **bắt buộc tuyên bố "Thiếu dữ liệu"** và chỉ rõ nguồn cần bổ sung thay vì tự ước đoán con số để lấp đầy biểu mẫu.
- **Đối soát Control Totals 3 lớp:** Mọi bảng phân rã (theo ngành hàng, kênh bán, vùng miền, PVM) phải thỏa mãn sai số đối soát $= 0.000000$ với `DATA_DICTIONARY.md` trước khi được phép diễn giải thành insight.

### 6.2. Kỷ luật phân định Tương quan vs Nhân quả (Correlation vs Causation Guardrail)
- **Không đồng nhất đồng biến với nhân quả:** Ví dụ trong dữ liệu Q3, Showroom Giấc Mơ Sữa Việt đồng thời có mức giảm giá sâu nhất (`-1.33%`) và sản lượng giảm mạnh nhất (`-4.05%`). AI **không được kết luận ngược rằng "giảm giá gây ra giảm sản lượng"**; trái lại, có thể tồn tại quan hệ nhân quả ngược (reverse causality: vì nhu cầu yếu nên cửa hàng phải chạy chiết khấu cứu doanh số nhưng không hiệu quả) hoặc biến nhiễu bên ngoài (sức mua người tiêu dùng suy giảm, cạnh tranh khuyến mãi từ đối thủ).
- **Bắt buộc kiểm định đối chứng (Counterfactual / Experimental Check):** Để xác lập nhân quả thực sự cho chính sách giá và khuyến mãi, cần thiết kế thử nghiệm A/B theo cụm cửa hàng/kênh (Geo-lift hoặc Store-cluster A/B test) thay vì chỉ dựa vào dữ liệu quan sát lịch sử.

### 6.3. Thiết lập điểm kiểm duyệt Con người trong vòng lặp (Human-in-the-Loop — HITL Checkpoints)
Mọi báo cáo chẩn đoán do AI hỗ trợ phải đi qua **3 cổng kiểm duyệt bắt buộc (Approval Gates)** trước khi trình Ban Điều hành:

| Cổng kiểm duyệt (HITL Gate) | Người phê duyệt chịu trách nhiệm | Nội dung kiểm tra bắt buộc | Điều kiện thông qua (Pass Criteria) |
| :--- | :--- | :--- | :--- |
| **Gate 1: Data & Math Audit** | Lead Data Analyst / Data Engineer | Kiểm tra mã Python Sandbox, đối soát Control Totals, xác nhận bản ghi cách ly & danh mục Data Gap. | 0% sai số số học; 100% số liệu khớp nguồn gốc ERP/CSV; tách bạch dữ liệu sạch/cách ly. |
| **Gate 2: Domain & Causality Review** | Finance Controller (FP&A) & Trade Marketing Manager | Thẩm định tính hợp lý nghiệp vụ của giả thuyết, phân định tương quan vs nhân quả, đối chiếu chương trình khuyến mãi thực tế Q3. | Bác bỏ các diễn giải phi thực tế; xác nhận bối cảnh thị trường & lịch khuyến mãi tại GT/Showroom/MT. |
| **Gate 3: Executive Decision Sign-off** | Giám đốc Tài chính (CFO) & Giám đốc Kinh doanh (CCO) | Phê duyệt gói khuyến nghị hành động, phân bổ ngân sách chiết khấu & yêu cầu liên phòng ban bổ sung dữ liệu COGS. | Có KPI đo lường rõ ràng, người chịu trách nhiệm (Owner) và mốc thời gian đánh giá lại. |

---

## 7. KHUYẾN NGHỊ HÀNH ĐỘNG ƯU TIÊN CHO BAN ĐIỀU HÀNH VINAMILK

Dựa trên bằng chứng định lượng từ Python Sandbox, đề xuất **4 nhóm hành động ưu tiên** theo lộ trình từ khẩn cấp đến trung hạn:

### Ưu tiên 1 (Ngay lập tức — Trong 7 ngày): Đóng khoảng trống dữ liệu COGS Tầng 4 & Tháng 07/2024
- **Hành động:** Ban Điều hành giao Phòng Kế toán Quản trị & Khối Chuỗi cung ứng cung cấp ngay bộ dữ liệu **Giá vốn hàng bán (COGS) chi tiết Tầng 4** (chi phí sữa tươi nguyên liệu, bột sữa nhập khẩu, bao bì Tetra Pak/lon thiếc, nhân công trực tiếp & định phí khấu hao nhà máy) cùng dữ liệu bán hàng **Tháng 07/2024** và bảng `vinamilk_monthly_kpi_summary.csv`.
- **Cơ sở định lượng:** Hiệu ứng giảm giá thuần (`-0.84%`) chỉ giải thích ~`0.47–0.53 đpt` trong tổng mức giảm `-1.80 đpt` biên lợi nhuận gộp; khoảng **`1.27–1.33 đpt`** còn lại bắt buộc phải được truy vết tại Tầng 4 để ra quyết định cắt giảm chi phí trúng đích.
- **Đơn vị chủ trì:** CFO / Phòng Kế toán Quản trị & Giám đốc Chuỗi cung ứng.

### Ưu tiên 2 (Ngắn hạn — Trong 30 ngày): Siết chặt kỷ luật giá & Ngừng chiết khấu tràn lan kém hiệu quả
- **Hành động:** Rà soát và dừng ngay các chương trình giảm giá trực tiếp (-2% đến -4%) không có điều kiện đi kèm tại nhóm **Sữa nước** (giảm giá sâu nhất `-1.55%`), **Showroom Giấc Mơ Sữa Việt** (`Price Var = -0.86 tỷ`, chỉ số giá `-1.33%`) và **Sữa bột trên E-Commerce / Trường học / Showroom**. Chuyển từ giảm giá đơn vị sang cơ chế khuyến mãi bảo vệ giá niêm yết (tặng kèm sản phẩm dùng thử, combo tăng kích cỡ giỏ hàng).
- **Cơ sở định lượng:** Kiểm định Sandbox chứng minh chiết khấu Q3 làm mất **`-2.78 tỷ VNĐ`** doanh thu thuần và ăn thẳng vào biên gộp mà **không kích thích được sản lượng** ($r = -0.0363, p = 0.5306$). Đối chiếu kênh **Siêu thị (MT)** cho thấy dù giữ được giá dương (`Price Var = +0.024 tỷ`, riêng Sữa bột tăng giá `+0.80%`), MT vẫn là kênh có mức hụt thu thấp nhất (`-1.81%`).
- **Tác động kỳ vọng:** Chặn đà thất thoát ~`1.5–2.0 tỷ VNĐ/quý` từ chiết khấu không sinh lời, phục hồi trực tiếp **`+0.3 đến +0.5 đpt`** biên lợi nhuận gộp.

### Ưu tiên 3 (Trọng tâm thương mại — Q4/2024): Chiến dịch giải cứu sản lượng Sữa bột tại 2 điểm nóng GT & Showroom (đặc biệt Miền Bắc)
- **Hành động:** Thiết lập "Phòng tác chiến phục hồi Sữa bột" tập trung vào **Kênh Tạp hóa truyền thống (GT)** và **Showroom Giấc Mơ Sữa Việt**, ưu tiên địa bàn **Miền Bắc** (nơi chiếm 26.71% tổng hụt thu toàn quốc, `-3.53 tỷ`) và **Tây Nguyên** (`21.50%`, `-2.85 tỷ`). Triển khai cơ chế thưởng trưng bày & tư vấn dinh dưỡng theo sản lượng thực bán (sell-out incentives) thay vì chiết khấu hóa đơn (off-invoice discount).
- **Cơ sở định lượng:** Riêng **Sữa bột tại 2 kênh GT (`-5.23%` SL, `-2.65 tỷ`) và Showroom (`-4.88%` SL, `-2.56 tỷ`)** đã chiếm tới **`39.32%` (`-5.20 tỷ`) tổng mức hụt thu toàn công ty**. Phục hồi sản lượng Sữa bột vừa tạo đòn bẩy khối lợi nhuận gộp lớn nhất, vừa giảm áp lực phân bổ định phí sản xuất.
- **Đơn vị chủ trì:** CCO / Giám đốc Kênh GT, Giám đốc Chuỗi Showroom Giấc Mơ Sữa Việt & Giám đốc Vùng Miền Bắc.

### Ưu tiên 4 (Trung hạn — Hệ thống quản trị): Chuẩn hóa Dashboard PVM tự động & Khung kiểm soát HITL
- **Hành động:** Tích hợp hệ phương trình **Portfolio PVM 3 nhân tố** (tách tường minh Price – Pure Volume – Mix) kết nối trực tiếp dữ liệu Doanh thu (ERP Sales) với Giá vốn chuẩn Tầng 4 (ERP Costing) để theo dõi **Biến động Biên lợi nhuận gộp theo tuần/tháng** thay vì chờ tổng kết cuối quý; đồng thời áp dụng bắt buộc 3 cổng kiểm duyệt HITL cho mọi báo cáo chẩn đoán có AI tham gia.
- **Đơn vị chủ trì:** Khối Công nghệ Thông tin (BI/Data Platform) phối hợp Phòng FP&A.

**Đúng rồi!** Viết `README.md` và cập nhật `requirements.txt` trên nhánh `main` ngay bây giờ là bước chốt hạ hoàn hảo trước khi 2 bạn kia clone code về làm. Điều này giúp cả nhóm thống nhất kiến trúc, quy tắc chia nhánh và lệnh cài đặt môi trường ngay từ giây phút đầu tiên.

Dưới đây là nội dung chuẩn chỉnh cho 2 file này, bạn chỉ cần copy và dán vào là xong.

### 1. Nội dung file `README.md`

```markdown
# 📍 Smart DOOH & Location-Based Ad Telemetry Pipeline

Hệ thống kiểm toán và tối ưu hóa chi phí truyền thông ngoài trời kỹ thuật số (Digital Out-of-Home - DOOH) theo thời gian thực dựa trên dữ liệu di chuyển đô thị, điều kiện thời tiết và mô hình định giá động (**Dynamic CPM**).

---

## 🏗️ Kiến trúc Hệ thống (4 Tầng Kỹ thuật)

1. **Data Ingestion & Spatial Indexing (`src/ingestion/`):** Thu thập dữ liệu giao thông đô thị (*NYC TLC Trip Data*) và dữ liệu thời tiết (*Open-Meteo API*), ánh xạ tọa độ không gian sang lưới lục giác **Uber H3 (Resolution 9)** bằng **PySpark**.
2. **Spatio-Temporal Forecasting & Anomaly Engine (`src/features/`, `src/models/`):** Trích xuất đặc trưng không-thời gian, dự báo lưu lượng di chuyển bằng **LightGBM** và phát hiện bất thường sụt giảm lưu lượng (do thời tiết xấu, kẹt xe cục bộ).
3. **Dynamic CPM & Financial Audit Engine (`src/pricing/`):** Tính toán chỉ số *Effective Attention Index* (dựa trên mật độ và vận tốc di chuyển) để đề xuất mức giá thầu hợp lý (`Dynamic CPM`) và phát hiện khung giờ "đội giá ảo".
4. **Backend API & Interactive Web Portal (`src/api/`):** Cung cấp RESTful API qua **FastAPI** kết nối với giao diện bản đồ nhiệt tương tác và bộ giả lập ngân sách quảng cáo.

---

## 📂 Cấu trúc Thư mục

```text
smart-dooh-telemetry-pipeline/
├── data/
│   ├── raw/                 # Dữ liệu thô (Parquet NYC TLC, JSON thời tiết - gitignored)
│   └── processed/           # Dữ liệu sạch đã gắn nhãn H3 Index
├── notebooks/               # Jupyter Notebooks khám phá dữ liệu (EDA) & thử nghiệm mô hình
├── src/
│   ├── ingestion/           # Pipeline thu thập & chuẩn hóa không gian (DE)
│   ├── features/            # Trích xuất đặc trưng không-thời gian (DS)
│   ├── models/              # Huấn luyện dự báo & phát hiện bất thường (DS)
│   ├── pricing/             # Công thức Dynamic CPM & giả lập ngân sách (TMĐT)
│   └── api/                 # Backend FastAPI & dịch vụ suy luận (DE + DS)
├── .gitignore
├── requirements.txt
└── README.md

```

---

## 👥 Phân công Nhiệm vụ & Quy tắc Git Workflow

### Phân chia Nhánh (Branches)

* `main`: Nhánh gốc chỉ chứa mã nguồn đã chạy ổn định. **Không commit trực tiếp lên `main`.**
* `feat/de-ingestion`: **Data Engineer** — Xây dựng Data Pipeline, Uber H3, Database & FastAPI Backend.
* `feat/ds-modeling`: **Data Scientist** — EDA, Feature Engineering, mô hình dự báo LightGBM & Anomaly Detection.
* `feat/biz-pricing`: **Thương mại Điện tử** — Mô hình toán học Dynamic CPM, kịch bản giả lập ngân sách & phân tích ROI.

### Quy trình Làm việc Nhóm

1. Chuyển sang nhánh cá nhân trước khi code:
```bash
git checkout <ten-nhanh-cua-ban>

```


2. Lưu và đẩy code lên nhánh cá nhân:
```bash
git add .
git commit -m "feat(<role>): mô tả ngắn gọn thay đổi"
git push origin <ten-nhanh-cua-ban>

```


3. Tạo **Pull Request (PR)** trên GitHub để merge vào `main` sau khi hoàn thành module.
4. Đồng bộ code mới nhất từ `main` về nhánh cá nhân sau mỗi lần nhóm merge:
```bash
git pull origin main

```



---

## ⚙️ Cài đặt Môi trường (Local Setup)

1. **Clone repository:**
```bash
git clone [https://github.com/PHAMQUOCDUY11052006/smart-dooh-telemetry-pipeline.git](https://github.com/PHAMQUOCDUY11052006/smart-dooh-telemetry-pipeline.git)
cd smart-dooh-telemetry-pipeline

```


2. **Tạo và kích hoạt môi trường ảo Python:**
```bash
python -m venv venv
# Trên Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Trên macOS/Linux:
source venv/bin/activate

```


3. **Cài đặt thư viện phụ thuộc:**
```bash
pip install -r requirements.txt

```



```

---

### 2. Nội dung file `requirements.txt`

Điền sẵn các thư viện cốt lõi để cả 3 thành viên cài một lần là đủ dùng cho giai đoạn đầu:

```text
pyspark>=3.5.0
h3>=4.0.0
pandas>=2.2.0
pyarrow>=15.0.0
duckdb>=1.0.0
requests>=2.31.0
scikit-learn>=1.4.0
lightgbm>=4.3.0
fastapi>=0.110.0
uvicorn>=0.29.0
plotly>=5.20.0
jupyter>=1.0.0

```

---

### 3. Lệnh đẩy nhanh 2 file này lên `main`

Sau khi lưu nội dung vào `README.md` và `requirements.txt` tại thư mục `E:\CÁC CUỘC THI\NGHIEN_CUU\smart-dooh-telemetry-pipeline`, bạn chạy đoạn lệnh sau trong PowerShell để cập nhật lên `main` và đồng bộ sang 3 nhánh kia:

```powershell
git checkout main
git add README.md requirements.txt
git commit -m "docs: add project README and initial requirements"
git push origin main

# Đồng bộ nội dung README mới nhất sang cả 3 nhánh làm việc
foreach ($branch in @("feat/de-ingestion", "feat/ds-modeling", "feat/biz-pricing")) {
    git checkout $branch
    git merge main
    git push origin $branch
}

# Quay lại nhánh DE của bạn để sẵn sàng code Tuần 1
git checkout feat/de-ingestion

```

Xong bước này là bạn có thể gửi link repo cho 2 thành viên còn lại clone về và bạn bắt tay ngay vào viết `fetch_tlc.py` trên nhánh `feat/de-ingestion`.

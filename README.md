# Bài đánh giá đầu vào — Phân tích Dữ liệu MRI Mô phỏng & Dự đoán Nhãn Chẩn đoán (`DX`)

Repository chứa báo cáo và mã nguồn tái lập cho bài đánh giá đầu vào nhóm nghiên cứu trên 7 bảng dữ liệu mô phỏng định dạng ADNI.

## Cấu trúc thư mục

```text
DSKTLAB/
├── baocao.md                 # Báo cáo phân tích đầy đủ (Markdown)
├── baocao.pdf                # Báo cáo định dạng PDF (nếu đính kèm)
├── analysis.ipynb            # Jupyter Notebook tái lập toàn bộ bảng biểu, mô hình & thí nghiệm
├── my_splits.csv             # Danh sách SYNTH_ID cố định theo phần chia train / val / test
├── entrance_test/            # 7 tệp CSV dữ liệu gốc (01_mri_summary_dx.csv .. 06_external_hospital.csv)
└── outputs/
    └── figures/              # 6 biểu đồ PNG nhúng trong baocao.md
```

## Môi trường & Phiên bản thư viện chính

- **Python:** `3.11.18`
- **pandas:** `3.1.0`
- **numpy:** `2.4.6`
- **scikit-learn:** `1.9.1`
- **scipy:** `1.17.1`
- **matplotlib:** `3.11.2`
- **seaborn:** `0.13.2`

## Hướng dẫn chạy lại (Reproducibility)

1. Mở `analysis.ipynb` từ thư mục gốc của repository (nơi chứa `entrance_test/` và `my_splits.csv`).
2. Chọn môi trường Python đã cài các thư viện trên (ví dụ `conda activate mri_project`).
3. Chọn **Restart & Run All** để chạy tuần tự toàn bộ các cell từ đầu đến cuối.

### Quy ước tái lập
- **Đường dẫn dữ liệu:** `entrance_test/` (đặt cùng cấp với `analysis.ipynb`).
- **Hạt giống & chia tập:** `SEED = 42`, chia phân tầng theo `DX` (`train = 1.305` / `val = 435` / `test = 435`) và khóa theo `SYNTH_ID` trong `my_splits.csv`.
- **Chống rò rỉ dữ liệu:** Mọi bước chuẩn hóa (`StandardScaler`), mã hóa (`OneHotEncoder`) và điền thiếu (`IterativeImputer`) chỉ `fit` trên tập `train`; tệp `06_external_hospital.csv` chỉ dùng cho kiểm tra ngoài viện.

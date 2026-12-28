# Báo cáo đánh giá nghiên cứu



## 1. Hiểu dữ liệu và phân tích khám phá (EDA)

### 1.1 Bảng tổng quan 7 tệp

*Bảng 1 tổng hợp số dòng, số cột, số `SYNTH_ID` duy nhất, các cột có thể làm đích dự đoán, tổng các ô bị khuyết nội dung.*


| Mã  | Tên tệp                             | Số dòng | Số cột | `SYNTH_ID` duy nhất | Cột đích                 |
| --- | ----------------------------------- | ------- | ------ | ------------------- | ------------------------ |
| 01  | `01_mri_summary_dx.csv`             | 2.175   | 19     | 2.175               | `DX`, `DX_AD_CN`         |
| 02  | `02_mri_summary_mmse.csv`           | 2.175   | 18     | 2.175               | `MMSE`                   |
| 03  | `03_cortical_thickness_reduced.csv` | 2.175   | 37     | 2.175               | `DX`, `DX_AD_CN`, `MMSE` |
| 03b | `03b_cortical_thickness_full.csv`   | 2.175   | 254    | 2.175               | `DX`, `DX_AD_CN`, `MMSE` |
| 04  | `04_multimodal_complete.csv`        | 2.175   | 32     | 2.175               | `DX`, `DX_AD_CN`, `MMSE` |
| 05  | `05_multimodal_missing.csv`         | 2.175   | 32     | 2.175               | `DX`, `DX_AD_CN`, `MMSE` |
| 06  | `06_external_hospital.csv`          | 2.175   | 32     | 2.175               | `DX`, `DX_AD_CN`, `MMSE` |


**Sau khi chạy lệnh kiểm tra dữ liệu trong jupyter notebook**
- Không có dòng trùng hay `SYNTH_ID` trùng trong bất kỳ tệp nào (`dup_ID = 0`, `dup_rows = 0`).

**Các giá trị ở các cột chung giữa các tệp trùng ID giống hệt nhau (01 đến 05), do đó, khi chia dữ liệu**
- Vì `01-05` là cùng một tập bệnh nhân, phải chia theo `SYNTH_ID` đúng 1 lần, rồi áp dụng cho mọi bảng `01-05`

**Nếu ghép dữ liệu**
- Ghép các bảnh `01-05` theo `SYNTH_ID` là phép ghép 1-1 cùng 2175 bệnh nhân, thêm các cột đặc trưng chứ không làm tăng số mẫu độc lập
- Và không thể ghép `06` với `01-05`




### 1.2 Tóm tắt dữ liệu

*Bảng 2 tóm tắt các cột chính (Dựa trên sự tra cứu bằng LLM và kiểm chứng trên dữ liệu, tài liệu của ADNI/`ADNIMERGE`, Schaefer et al. (2018)):*



| Nhóm                            | Cột đại diện                                                                                                                   | Ý nghĩa giả định & vai trò                                                                                                                        | Đơn vị                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Định danh & đoàn hệ             | `SYNTH_ID`, `SYNTH_COHORT`                                                                                                     | Mã bệnh nhân mô phỏng; nguồn đoàn hệ (`ADNI_based_synthetic`, `ExternalHospital`). **Loại khỏi đầu vào**.                                         | Không đơn vị                                       |
| Nhân khẩu học                   | `AGE`, `PTGENDER`, `PTEDUCAT`                                                                                                  | Tuổi (61,3–84,0), giới tính (`Male/Female`), số năm học (11–19). Biến nền / đồng biến.                                                            | Năm; phân loại; năm                                |
| MRI tổng hợp                    | `Ventricles`, `Hippocampus`, `WholeBrain`, `Entorhinal`, `Fusiform`, `MidTemp`, `ICV`                                          | Thể tích các vùng não (não thất, hồi hải mã, toàn não, vỏ khứu trong, hồi thoi, thái dương giữa) và thể tích nội sọ.                              | **mm³**                                            |
| Tỉ lệ chuẩn hóa                 | `*_ICV_ratio` (6 cột)                                                                                                          | Thể tích vùng chia cho `ICV` để khử sai khác kích thước đầu.                                                                                      | Không đơn vị (tỉ lệ)                               |
| Độ dày vỏ não (`03`, `03b`)     | `LH_Limbic_OFC_1`, `RH_Cont_Par_1`, `LH_Default_pCunPCC_1` (đại diện 200 ROI); `*_mean`; `*_asymmetry`; `Global_cortical_mean` | Độ dày vỏ não theo bộ chia **Schaefer 2018 (200 vùng, 7 mạng lưới Yeo)**; trung bình từng mạng (`Bilateral_*_mean`) và độ bất đối xứng trái–phải. | **mm**                                             |
| Biến sinh học & PET (`04`–`06`) | `APOE4`, `ABETA`, `TAU`, `PTAU`, `AMYLOID_PET`, `FDG`                                                                          | Số alen ε4 gen APOE (0/1/2); nồng độ Aβ₁₋₄₂, Total Tau, p-Tau₁₈₁ dịch não tủy; gánh nặng amyloid và chuyển hóa glucose PET.                       | Số alen; pg/mL (giả định CSF); SUVR (giả định PET) |
| Cột đích                        | `DX`, `DX_AD_CN`, `MMSE`                                                                                                       | Nhãn chẩn đoán 3 lớp (`CN`/`MCI`/`AD`); nhãn nhị phân phụ (`AD`/`CN`, trống ở `MCI`); điểm nhận thức Mini-Mental State Examination.               | Phân loại; điểm (0–30)                             |




### 1.3 Phân tích sâu bảng `01_mri_summary_dx.csv`

Mọi thống kê có dùng nhãn `DX` ở phần này được thực hiện trên tập phát triển (`train` + `val`, với N = 1740), để không rò rỉ thông tin từ tập `test`

#### Phát hiện 1: Mất cân bằng lớp và `MCI` là vùng chiếm chồng lấn
- **Bằng chứng**: 
Tỷ lệ lớp trên dev: MCI = 775 (44,54%), CN = 686 (39,43%), AD = 279 (16,03%). 
Các đặc trưng vùng thái dương trong tách rất mạnh AD khỏi CN: Hippocampus (d = -1,29, F = 176,6), Entorhinal (d = -1,15, F = 137,3), MidTemp_ICV_ratio (d
= -0,93), Ventricles_ICV_ratio (d = +0,90).
Trong khi đó, khoảng cách AD–MCI và MCI–CN chỉ bằng một nửa (|d| ≈ 0,42–0,64; Hình 1C).
- **Quyết định phân tích**:
Dùng macro-F1, balanced accuracy và recall từng lớp thay cho Accuracy

![Hình 1: Phân bố lớp DX, độ tách lớp thể tích gốc vs tỉ lệ ICV và phân bố Hippocampus](outputs/figures/fig1_eda_01_distributions_and_effects.png)

#### Phát hiện 2: `AGE` là biến nhiễu tuổi tác rõ rệt, trong khi `PTEDUCAT` gần như không có tác động gì
- Với câu hỏi là các biến nhân khẩu học có ảnh hưởng đến DX không
- **Bằng chứng:** `AGE` tăng nhẹ theo bệnh (`CN = 72,9`, `MCI = 73,6`, `AD = 74,4`, `d_AD_CN = +0,46`) và tương quan đáng kể với teo não (`WholeBrain_ICV_ratio` `r = -0,356`, `Ventricles_ICV_ratio` `r = +0,318`, `Hippocampus` `r = -0,307`, tất cả `p < 10⁻³⁰`). Trong khi đó `PTEDUCAT` (`F = 0,044`, `d = -0,017`) và `PTGENDER` (`χ² = 1,30`, `p = 0,523`) không có mối liên hệ đáng kể với `DX`.
- **Quyết định phân tích:** Tiếp tục giữ `AGE`, `PTGENDER`, `PTEDUCAT` trong bộ đặc trưng chuẩn của Phần 3 để đảm bảo so sánh công bằng và kiểm soát biến nền

![Hình 2: Ma trận tương quan đặc trưng bảng 01 và ảnh hưởng của PTGENDER](outputs/figures/fig2_eda_01_confounding_and_corr.png)




## 2 Đánh giá dữ liệu thiếu và nhiễu
### 2.1 Đối chiếu dữ liệu với `04` và `05`

#### 2.1.1 Ghép theo `SYNTH_ID`
- Cả 2 tệp có đúng 2175 bệnh nhân, trùng khớp 100%
- Trên toàn bộ các ô không bị thiếu, giá trị ở `05` khớp hoàn toàn với `04`, do đó `05` là phiên bản bị làm khuyết dữ liệu ở `04`

#### 2.1.2 Giải thích các ô trống ở DX_AD_CN

- CN (858/858) và AD (348/348): đầy đủ 100%, không thiếu ô nào.
- MCI (969/969): trống 100% (chiếm đúng 969 / 2.175 = 44,55%).

→ Kết luận: DX_AD_CN là cột nhãn nhị phân phụ (AD vs CN), nên khi bệnh nhân thuộc nhóm trung gian MCI, cột này bị bỏ trống có chủ đích (thiếu cấu trúc / structural missingness), không phải lỗi dữ liệu. Cột này bị loại khỏi đầu vào mô hình.

#### 2.1.3 Số lượng, tỉ lệ thiếu theo cột đầu vào và tỉ lệ mẫu thiếu
| Biến sinh học / PET | Số ô thiếu (`N = 2.175`) | Tỷ lệ thiếu (%) |
| --- | ---: | ---: |
| `ABETA` | 299 | 13,75% |
| `TAU` | 314 | 14,44% |
| `PTAU` | 316 | 14,53% |
| `AMYLOID_PET` | 336 | 15,45% |
| `FDG` | 341 | 15,68% |
| Mẫu thiếu ≥ 1 đặc trưng đầu vào | 1.174 | 53,98% |

#### 2.1.4 Mức thiếu theo nhóm `DX` trên tập phát triển
| Biến | `CN` (`n = 686`) | `MCI` (`n = 775`) | `AD` (`n = 279`) | `χ²` | `p-value` |
| --- | --- | --- | --- | ---: | ---: |
| `ABETA` | 83 / 686 (12,1%) | 107 / 775 (13,8%) | 46 / 279 (16,5%) | 3,33 | 0,189 |
| `TAU` | 86 / 686 (12,5%) | 126 / 775 (16,3%) | 42 / 279 (15,1%) | 4,10 | 0,129 |
| `PTAU` | 96 / 686 (14,0%) | 105 / 775 (13,5%) | 54 / 279 (19,4%) | 5,93 | 0,052 |
| `AMYLOID_PET` | 95 / 686 (13,8%) | 126 / 775 (16,3%) | 48 / 279 (17,2%) | 2,39 | 0,303 |
| `FDG` | 97 / 686 (14,1%) | 127 / 775 (16,4%) | 49 / 279 (17,6%) | 2,27 | 0,321 |
| Thiếu ≥ 1 biến | 342 / 686 (49,9%) | 425 / 775 (54,8%) | 167 / 279 (59,9%) | 8,74 | 0,0127 |

Nhận xét: Ở từng biến đơn lẻ trên tập dev, chênh lệch chưa thật rõ rệt (mạnh nhất là PTAU với p = 0,052),
- Nhưng khi gộp chỉ báo "thiếu ≥ 1 biến sinh học", tỷ lệ thiếu tăng đều theo mức độ nặng của bệnh: CN (49,9%) → MCI (54,8%) → AD (59,9%), có ý nghĩa thống kê (p = 0,0127). Điều này bác bỏ giả định MCAR (thiếu hoàn toàn ngẫu nhiên).

#### 2.1.5 Giả thuyết và giới hạn của bằng chứng 
Khi dùng chính giá trị thật ở 04 để so sánh nhóm bị thiếu vs quan sát ở 05 bên trong từng lớp DX:
Trong nhóm AD, các ca bị thiếu TAU có giá trị thật TAU cao hơn rõ rệt (320,3 [n=49] vs 295,9 pg/mL [n=299], d = +0,45, p = 0,0014, vượt ngưỡng Bonferroni 0,0033 cho 15 phép test).
Tương tự trong nhóm AD, các ca bị thiếu FDG có giá trị thật FDG thấp hơn (1,19 [n=61] vs 1,21 [n=287], d = -0,38, p = 0,0091).
Giả thuyết giải thích: Bệnh nhân suy giảm nặng hơn (tau tăng cao, chuyển hóa glucose giảm mạnh) thường khó hợp tác hoặc dễ bỏ dở các xét nghiệm xâm lấn/đắt tiền (chọc dò tủy sống, chụp PET), tạo nên cơ chế MAR (phụ thuộc vào tình trạng bệnh/tuổi/MMSE) kết hợp dấu hiệu MNAR cục bộ trong nhóm AD.
Giới hạn của bằng chứng: Số ca bị thiếu trong từng ô AD còn khá nhỏ (n = 49–61), dữ liệu là mô phỏng (chưa biết quy luật sinh thiếu gốc), do đó không thể khẳng định chắc chắn tuyệt đối cơ chế MNAR ngoài thực tế.

![Hình 3: Phân tích dữ liệu thiếu trên bảng 05 và 06, kiểm định MNAR trên TAU](outputs/figures/fig3_missingness_04_05_06.png)

### 2.2 Kiểm tra dấu hiệu nhiễu và tính bất nhất
Phép kiểm tra 1: Trùng lặp ID/dòng và tính nhất quán giữa cột gốc – cột dẫn xuất
Lý do & tiêu chí: Đảm bảo không có bệnh nhân bị nhân bản gây sai lệch phân bố và các cột tỉ lệ/tổng hợp không bị lỗi tính toán. Tiêu chí: dup_ID = 0, dup_rows = 0, sai số tuyệt đối giữa công thức tính lại và cột dẫn xuất ≤ 10⁻⁶.
Kết quả:
0 dòng trùng và 0 SYNTH_ID trùng trên toàn bộ 7 tệp; 0 sai lệch giá trị trên các cột chung giữa 01–05.
Toàn bộ 6 cột *_ICV_ratio (Vol / ICV trên 01, 02, 03b, 04, 05, 06) và các cột tổng hợp của 03b (Bilateral_*_mean, *_asymmetry, Global_cortical_mean) đều khớp với sai số tối đa ≤ 7,5 × 10⁻⁸ (chỉ là sai số làm tròn dấu phẩy động).
Xử lý: Không cần xử lý; giữ nguyên toàn bộ cột dẫn xuất.


Phép kiểm tra 2: Ràng buộc giải phẫu và miền giá trị vật lý 
Lý do & tiêu chí: Thể tích nhu mô não cộng não thất không thể vượt quá dung tích nội sọ (WholeBrain + Ventricles ≤ ICV); không có giá trị âm; độ dày vỏ não (03b) thông thường nằm trong khoảng [1,0; 5,0] mm.
Kết quả:
0 / 2.175 ca vi phạm WholeBrain + Ventricles ≤ ICV và 0 giá trị âm trên toàn bộ các biến số.
Trên bảng 03b (435.000 ô ROI), chỉ có 1 ô nằm dưới 1,0 mm: SYN_INT_001733 (MCI, 78,1 tuổi) tại RH_Cont_Cing_2 = 0,8924 mm (0,0002% số ô).
Quyết định:
Bảng 01 (và 04): bình thường hoàn toàn → giữ nguyên.
Bảng 03b: giữ nguyên ô 0,8924 mm vì tỷ lệ cực nhỏ (1/435.000), vẫn dương và hợp lý với vùng vỏ đai bị mỏng ở người lớn tuổi (78,1 tuổi); không cần xóa dòng.
Thông tin cần thêm để kết luận lỗi: Cần ảnh MRI T1 gốc và báo cáo kiểm tra chất lượng (QC) phân đoạn FreeSurfer của ca SYN_INT_001733 để xem vùng RH_Cont_Cing_2 mỏng thật hay do phần mềm cắt nhầm ranh giới chất xám.

| Phép kiểm tra | Số lượng ảnh hưởng | Quyết định | Thông tin cần thêm để kết luận lỗi |
| --- | --- | --- | --- |
| 1. Trùng lặp & công thức dẫn xuất | 0 trùng; sai số ≤ 7,5×10⁻⁸ | Giữ nguyên | — |
| 2. Ràng buộc giải phẫu & miền `03b` | 0 vi phạm `WB+V ≤ ICV`; 1/435.000 ô `< 1,0 mm` (`0,8924 mm`) | Giữ nguyên cả `01` và `03b` | Ảnh MRI T1 gốc & báo cáo QC FreeSurfer (`SYN_INT_001733`) |

### 2.3 Lựa chọn phương pháp xử lý dữ liệu thiếu cho bảng `05`
#### 2.3.1. Phương pháp được chọn và lý do

Nếu dùng bảng 05_multimodal_missing.csv để dự đoán DX, phương pháp được chọn là IterativeImputer (bộ ước lượng BayesianRidge, tối đa 15 vòng lặp, random_state = 42), áp dụng trên các cột đặc trưng số đầu vào.

Tại sao không loại bỏ dòng thiếu (dropna)? Vì 53,98% mẫu (1.174 / 2.175) thiếu ít nhất một biến sinh học; xóa bỏ sẽ làm mất hơn nửa dữ liệu và gây thiên lệch chọn lọc (loại mất nhiều ca AD hơn CN).
Tại sao ưu tiên IterativeImputer thay vì điền trung vị (Median)? Các biến sinh học/PET có tương quan chặt với nhau và với MRI (TAU–PTAU: r = +0,74, ABETA–AMYLOID_PET: r = -0,63, ABETA–FDG: r = +0,41). IterativeImputer khai thác các biến đã quan sát được của chính bệnh nhân đó để ước lượng lại biến bị thiếu sát thực tế hơn so với việc gán cùng một giá trị trung vị cố định cho tất cả mọi người.
Thận trọng với missingness indicator: Không mặc định bật add_indicator=True khi triển khai sang nguồn ngoài, vì tỷ lệ thiếu có thể thay đổi mạnh giữa các bệnh viện (54,0% ở 05 vs 74,4% ở 06).
#### 2.3.2. Cách áp dụng lên dữ liệu mới (đảm bảo không rò rỉ dữ liệu)
Đóng gói IterativeImputer vào trong Pipeline của scikit-learn (trước bước StandardScaler và mô hình phân loại).
Giai đoạn huấn luyện (fit): Chỉ gọi fit duy nhất trên tập train (n = 1.305), chỉ sử dụng các đặc trưng đầu vào — tuyệt đối không đưa nhãn DX, DX_AD_CN, MMSE hay SYNTH_ID vào bước điền thiếu.
Giai đoạn dự đoán dữ liệu mới (transform): Khi có tập val, test hoặc một bệnh nhân mới (kể cả chỉ 1 dòng duy nhất), chỉ gọi pipeline.transform(X_mới) bằng bộ tham số đã khóa từ train — tuyệt đối không fit lại trên dữ liệu mới.
#### 2.3.3. Rủi ro của lựa chọn
Rủi ro 1 — Vi phạm giả định MAR & tuyến tính: IterativeImputer(BayesianRidge) giả định dữ liệu thiếu theo cơ chế MAR và liên hệ giữa các biến là tuyến tính. Nếu tồn tại MNAR (như dấu hiệu TAU cao hơn ở nhóm AD bị thiếu ở Bước 2.1), giá trị điền vẫn có thể chệch nhẹ về mức trung bình có điều kiện.
Rủi ro 2 — Suy giảm độ chính xác khi thiếu nhiều biến cùng lúc: Với bệnh nhân thiếu đồng thời 3–4/5 biến sinh học (có 67 ca như vậy ở 05), phép điền chỉ dựa vào MRI và nhân khẩu học nên độ bất định tăng lên.
Rủi ro 3 — Dịch chuyển phân bố ở nguồn ngoài: Nếu áp dụng sang bệnh viện khác có cấu trúc tương quan hoặc nhiễu đo khác biệt (như bảng 06), bộ tham số điền thiếu học từ dữ liệu nội bộ có thể kém chính xác hơn.


## 3. Dự đoán nhãn `DX` và đánh giá
### 3.1 Thiết lập bài toán
**Nguồn dữ liệu và mục tiêu**: Sử dụng bảng `01` cho bài toán phân loại 3 lớp nhãn chẩn đoán `DX`: 
- CN (bình thường)
- MCI (Suy giảm nhận thức nhẹ)
- AD (Alzheimer)

**Các cột bị loại khỏi đầu vào (`X`):**
- `SYNTH_ID`: Cột định danh bệnh nhân
- `DX`: Biến đích cần dự đoán
- `DX_AD_CN`: Nhãn nhị phân cần suy ra trực tiếp từ DX (bị trống ở MCI)
- `MMSE`: Không có trong bảng 01, cũng không ghép thêm từ 02 hay 04, nhằm giữ đúng hướng dự đoán thông tin nhân khẩu học và MRI cấu trúc

**Nhóm đặc trưng đầu vào được sử dụng** (sử dụng 16 biến đặc trưng đầu vào)
Nhân khẩu học (3 biến): AGE (số thực), PTGENDER (phân loại Female/Male), PTEDUCAT (số năm học).
Thể tích MRI gốc & nội sọ (7 biến): Ventricles, Hippocampus, WholeBrain, Entorhinal, Fusiform, MidTemp, ICV.
Tỉ lệ chuẩn hóa theo ICV (6 biến): Ventricles_ICV_ratio, Hippocampus_ICV_ratio, WholeBrain_ICV_ratio, Entorhinal_ICV_ratio, Fusiform_ICV_ratio, MidTemp_ICV_ratio.

### 3.2 Chia dữ liệu và quy trình tiền xử lý chống rò rỉ thông tin
**Cách chia:** Chia dữ liệu thành 3 tập train (60%) / validation (20%) / test (20%) bằng phương pháp lấy mẫu phân tầng theo DX (stratify=DX) với hạt giống ngẫu nhiên cố định seed = 42.
**Khóa theo SYNTH_ID:** Mỗi SYNTH_ID chỉ thuộc đúng một phần train, val hoặc test và dùng thống nhất khi mở rộng sang các tệp 02–05 ở Phần 4, đảm bảo không xảy ra rò rỉ cùng một bệnh nhân giữa các tập.
Phân bố số mẫu mỗi lớp trong từng phần chia:
| Phần chia | `CN` | `MCI` | `AD` | Tổng cộng |
| --- | ---: | ---: | ---: | ---: |
| `train` (60%) | 515 (39,46%) | 581 (44,52%) | 209 (16,02%) | 1.305 |
| `val` (20%) | 171 (39,31%) | 194 (44,60%) | 70 (16,09%) | 435 |
| `test` (20%) | 172 (39,54%) | 194 (44,60%) | 69 (15,86%) | 435 |
| Tổng (`N`) | 858 (39,45%) | 969 (44,55%) | 348 (16,00%) | 2.175 |

**Quy trình tiền xử lý**:
- *Quy trình tiền xử lý & kiểm soát rò rỉ dữ liệu:*
- Toàn bộ tham số tiền xử lý — chuẩn hóa StandardScaler cho 15 biến số và mã hóa OneHotEncoder(drop="if_binary") cho PTGENDER — được đóng gói trong ColumnTransformer + Pipeline và chỉ fit trên tập train (n = 1.305).
- Mọi việc tinh chỉnh siêu tham số (C, max_depth, min_samples_leaf, class_weight) đều được chọn dựa trên macro-F1 trên tập val (n = 435).
- Sau khi chốt cấu hình tốt nhất cho từng họ mô hình, toàn bộ các mô hình được đánh giá đúng 1 lần duy nhất trên cùng tập test (n = 435).

### 3.3 Xây dựng và so sánh các mô hình dự đoán DX

**Baseline**: - DummyClassifier(Strategy="most_frequent"):
- Lý do và cơ chế: Luôn dự đoán lớp phổ biến nhất trong train là MCI, không sử dụng đặc trưng đầu vào

**Mô hình 1**: - LogisticRegression
- Lý do: Mô hình tuyến tính, dễ diễn giải có điều chuẩn L2 giúp ổn định trọng số
**Mô hình 2**: - RandomForestClassifier (Mô hình cây)
- Lý do: Bắt được các quan hệ phi tuyến và tương tác mà mô hình tuyến tính bỏ qua, đồng thời bền vững với đa cộng tuyến
 +  Khác với LogisticRegression chỉ cộng tuyến tính từng biến, mô hình cây tự động học được các luật kết hợp điều kiện
- Ý nghĩa khoa học khi đặt cạnh LogisticRegression: RandomForest đóng vai trò phép kiểm tra xem tín hiệu phi tuyến có giúp tách MCI tốt hơn không. Thực tế kết quả cho thấy RandomForest (macro-F1 = 0,517, AUC = 0,738) chỉ nhỉnh nhẹ hơn LogisticRegression (0,494, AUC = 0,737) — điều này chứng minh giới hạn thông tin của bảng MRI tổng hợp `01`

### 3.4 Phân tích kết quả
| Mô hình | Đặc trưng & Tiền xử lý (`fit` trên `train`) | Cấu hình chốt trên `val` | Test Macro-F1 | Balanced Acc | Rec. CN / MCI / AD |
| --- | --- | --- | ---: | ---: | --- |
| `Dummy` | Không dùng đặc trưng | `strategy="most_frequent"` | 0,206 | 0,333 | 0,0% / 100,0% / 0,0% |
| `LogisticRegression` | 16 biến; `StandardScaler` (15 số) + `OneHotEncoder` (`PTGENDER`) | `C=0,01`, `class_weight="balanced"`, `max_iter=2000` | 0,494 | 0,561 | 68,0% / 27,8% / 72,5% |
| `RandomForest` | 16 biến; `StandardScaler` (15 số) + `OneHotEncoder` (`PTGENDER`) | `n_estimators=300`, `max_depth=4`, `min_samples_leaf=2`, `class_weight="balanced"` | 0,517 | 0,572 | 65,7% / 33,5% / 72,5% |


Ma trận nhầm lẫn:
| Mô hình | Thật \\ Dự đoán | `CN` | `MCI` | `AD` | `Recall` theo hàng |
| --- | --- | ---: | ---: | ---: | ---: |
| `RandomForest (balanced)` | `CN` (`n=172`) | 113 | 40 | 19 | 65,7% |
|  | `MCI` (`n=194`) | 70 | 65 | 59 | 33,5% |
|  | `AD` (`n=69`) | 6 | 13 | 50 | 72,5% |
| `LogisticRegression (balanced)` | `CN` (`n=172`) | 117 | 32 | 23 | 68,0% |
|  | `MCI` (`n=194`) | 71 | 54 | 69 | 27,8% |
|  | `AD` (`n=69`) | 5 | 14 | 50 | 72,5% |

![Hình 4: So sánh hiệu năng các mô hình trên tập test và ma trận nhầm lẫn](outputs/figures/fig4_section3_models_and_cm.png)

### 3.4.1 Phân tích các dạng lỗi nổi bật và kiểm định giả thuyết

Lỗi 1: Lớp MCI bị phân tán sang cả hai phía.

Lượng hóa: Ở LogisticRegression (balanced), có 140 / 194 (72,2%) ca MCI bị đoán nhầm — chia đều sang MCI→CN: 71 (36,6%) và MCI→AD: 69 (35,6%). Ở RandomForest (balanced), tỷ lệ nhầm là 129 / 194 (66,5%) (MCI→CN: 70, MCI→AD: 59).
Kiểm chứng trên dữ liệu: Phân tích 3 nhóm con trong MCI (LR) cho thấy thể tích Hippocampus giảm đơn điệu rất rõ: MCI→CN (n=71): 7.087,4 mm³ → MCI→MCI (n=54): 6.723,5 mm³ → MCI→AD (n=69): 6.323,2 mm³ (Kruskal–Wallis p = 7,5×10⁻²⁶). Tức là mô hình không đoán loạn xạ mà bám sát phổ nặng nhẹ của teo não, nhưng chính sự chồng lấn ở (mục) khiến các ca MCI hai đầu bị kéo sang CN và AD.

Lỗi 2: Nhóm AD bị đoán nhầm thành MCI (AD→MCI).

Lượng hóa: Có 14 / 69 (20,3%) ca AD bị hạ bậc thành MCI ở LR (và 5 / 69 = 7,2% thành CN). Hiện tượng lặp lại gần như y hệt trên RandomForest: 13 / 69 (18,8%) thành MCI.
Giả thuyết kiểm tra: Nhóm AD→MCI bị đoán nhầm vì chúng có cấu trúc MRI bảo tồn hơn hẳn nhóm AD→AD, nằm lẫn vào đám mây đặc trưng của MCI. Kiểm định Mann–Whitney U (`AD→AD n = 50` vs `AD→MCI n = 14` trên `LR`) xác nhận nhóm `AD→MCI` có `Hippocampus` bảo tồn hơn rõ rệt (`6.707,0` vs `6.111,3 mm³`, `p = 7,1×10⁻⁶`), `Ventricles_ICV_ratio` nhỏ hơn (`0,02510` vs `0,03218`, `p = 2,8×10⁻⁶`) và `Entorhinal_ICV_ratio` cao hơn (`0,00224` vs `0,00203`, `p = 1,6×10⁻⁵`).

Kiểm tra lại bằng MMSE (bảng 02, không dùng huấn luyện): Điểm nhận thức giữa AD→AD (n = 50) và AD→MCI (n = 14) là 18,93 vs 19,27 (p = 0,727) — không khác biệt.

### 3.4.2 Phân biệt điều quan sát được với giả thuyết giải thích
**Điều quan sát được**: 14 bệnh nhân AD→MCI có mức suy giảm nhận thức (MMSE ≈ 19) nặng ngang với AD điển hình (n = 50), nhưng trên 6 vùng MRI tổng hợp lại có hồi hải mã lớn hơn và não thất nhỏ hơn rõ rệt — nằm trọn trong vùng chồng lấn của MCI.
**Giả thuyết giải thích & giới hạn**: Đây có thể là biểu hiện của sự bất đồng giữa tổn thương sinh học/nhận thức và mức teo cấu trúc MRI (ví dụ bệnh lý amyloid/tau đi trước teo hồi hải mã, hoặc nhiễu sinh dữ liệu ở tầng MRI). Tuy nhiên, cỡ mẫu nhóm lỗi này còn nhỏ (n = 14 ở LR, n = 13 ở RF) và thuộc dữ liệu mô phỏng, nên không thể suy rộng tỷ lệ 20,3% sang lâm sàng thực tế.

![Hình 5: Phân tích lỗi nhóm AD->MCI trên đặc trưng MRI và đối chứng MMSE hậu kiểm](outputs/figures/fig5_error_analysis_01.png)

## 4. Thí nghiệm đề xuất và hướng nghiên cứu

### 4.1 Thí nghiệm có đối chứng: Ảnh hưởng của dữ liệu thiếu (`04` vs `05`) và đánh giá phương pháp điền thiếu

- **Câu hỏi nghiên cứu:** Từ kết quả Phần 3 cho thấy MRI tổng hợp (`01`) chạm trần `AUC ≈ 0,738` và nhóm `AD→MCI` (`n = 14`) có hồi hải mã bảo tồn nhưng `MMSE` suy giảm như `AD`. Vậy khi bổ sung các biến đa phương thức (`APOE4`, độ dày vỏ não DMN và 5 biến sinh học/PET trong `04`/`05`), hiệu năng dự đoán `DX` tăng bao nhiêu — và tình trạng thiếu dữ liệu ở `05` (`53,98%` mẫu thiếu ≥ 1 biến sinh học) làm suy giảm bao nhiêu so với bản đầy đủ `04`? Phương pháp xử lý thiếu nào giữ lại tín hiệu tốt nhất?
- **Giả thuyết:**
  - *(H1)* Loại bỏ các ca thiếu (`dropna`) sẽ làm mất hơn nửa dữ liệu và khiến `macro-F1` sụt giảm mạnh.
  - *(H2)* `IterativeImputer` (chốt ở mục 2.3) sẽ khôi phục giá trị thiếu chính xác hơn `SimpleImputer(median)` nhờ khai thác tương quan giữa các biến sinh học (`TAU–PTAU: r = +0,74`, `ABETA–AMYLOID_PET: r = -0,63`), giúp hiệu năng tiệm cận bản đầy đủ `04`.
- **Thiết kế đối chứng (Cố định vs Thay đổi):**
  - **Yếu tố giữ cố định:** Dùng chung một phép chia `train = 1.305 / val = 435 / test = 435` (`seed = 42`, khóa theo `SYNTH_ID`), chung tập **27 đặc trưng đa phương thức** (loại `SYNTH_ID`, `SYNTH_COHORT`, `DX`, `DX_AD_CN` và `MMSE` để giữ cùng điều kiện so sánh), và chung một cấu hình **`LogisticRegression(C = 0,5, class_weight = "balanced", max_iter = 2.000)`** được chốt duy nhất trên `val` của `04`.
  - **Yếu tố thay đổi:** Phiên bản dữ liệu (`04` đầy đủ làm chuẩn đối chứng vs `05` có thiếu) và phương pháp xử lý thiếu (`Median`, `Median + Missing Indicator`, `IterativeImputer`, `IterativeImputer + Indicator`, `Complete-Case dropna`, và mô hình bỏ hẳn 5 biến sinh học). Mọi bộ imputer chỉ `fit` trên `train` của `05`; khi đánh giá trên `05`, toàn bộ đầu vào chỉ lấy từ chính bản `05` sau khi điền thiếu.

| Cấu hình thí nghiệm | `n_train` | `n_test` | Test Macro-F1 (95% CI) | Balanced Acc | ROC-AUC | Rec. CN / MCI / AD |
| :--- | ---: | ---: | :--- | ---: | ---: | :--- |
| `04` Oracle Complete (đủ 100%) | 1.305 | 435 | 0,615 `[0,568; 0,661]` | 0,661 | 0,817 | 79,1% / 43,8% / 75,4% |
| `05` `IterativeImputer` + Indicator | 1.305 | 435 | **0,619** `[0,572; 0,665]` | **0,669** | **0,816** | 79,1% / 43,3% / 78,3% |
| `05` `IterativeImputer` (BayesianRidge) | 1.305 | 435 | 0,617 `[0,570; 0,663]` | 0,663 | 0,812 | 79,7% / 43,8% / 75,4% |
| `05` `Median` + Indicator | 1.305 | 435 | 0,609 `[0,562; 0,655]` | 0,658 | 0,810 | 79,7% / 42,3% / 75,4% |
| `05` `Median` Impute | 1.305 | 435 | 0,604 `[0,557; 0,650]` | 0,651 | 0,808 | 79,7% / 41,8% / 73,9% |
| `05` Complete-Case (`dropna`) | 601 | 195 | 0,556 (—) | 0,601 | 0,800 | 74,2% / 32,0% / 74,2% |
| `05` Bỏ 5 biến sinh học (không thiếu) | 1.305 | 435 | 0,519 `[0,471; 0,566]` | 0,572 | 0,760 | 72,7% / 30,9% / 68,1% |

- **Độ chính xác khôi phục đặc trưng (so với giá trị thật ở `04` trên các ô thiếu của tập `test`):** `IterativeImputer` đạt `R²` vượt trội hoàn toàn so với `Median` (`PTAU`: `0,620` vs `-0,010`; `AMYLOID_PET`: `0,604` vs `-0,007`; `ABETA`: `0,388` vs `-0,003`; `FDG`: `0,316` vs `-0,003`; `TAU`: `0,287` vs `0,000`).
- **Giải thích kết quả & các yếu tố ảnh hưởng đến kết luận:**
  1. Bổ sung thông tin đa phương thức nâng `macro-F1` của `LogisticRegression` từ `0,494` (bảng `01`) lên **`0,615`** (`04`) và `ROC-AUC` từ `0,737 → 0,817`. Riêng 5 biến sinh học dù thiếu ~15%/biến vẫn đóng góp **`+0,085 đến +0,100` `macro-F1`** (`0,519 → 0,604–0,619`).
  2. `dropna` làm mất 54% mẫu huấn luyện và khiến `macro-F1` tụt xuống `0,556` (`Recall MCI = 32,0%`), xác nhận **H1**.
  3. `IterativeImputer` khôi phục gần như nguyên vẹn hiệu năng của `04` (`0,617` vs `0,615`), phù hợp với **H2** về mặt khôi phục đặc trưng. **Tuy nhiên**, trên phép kiểm định bootstrap ghép cặp (`n = 435`, `B = 5.000`), chênh lệch hạ nguồn `macro-F1` giữa `IterativeImputer` và `Median` (`+0,0136`, `95% CI [-0,0065; +0,0344]`, `p = 0,189`) chưa đạt ngưỡng ý nghĩa thống kê 5% — cho thấy ở cỡ mẫu `test` hiện tại, lợi ích phân loại bị giới hạn bởi phương sai lấy mẫu và sự chồng lấn vốn có của lớp `MCI`.

### 4.2 Phép kiểm tra độ nhạy bổ sung: Đánh giá trên bệnh viện ngoài (`06_external_hospital.csv`, `N = 2.175`)

- **Thiết kế:** Đóng băng toàn bộ tiền xử lý và mô hình `05` đã huấn luyện ở mục 4.1 (không huấn luyện lại trên `06`), rồi đánh giá trực tiếp trên `2.175` bệnh nhân của `06`.
- **Kết quả:** Hiệu năng giảm đồng loạt trên mọi chiến lược điền thiếu: `macro-F1` rơi từ `0,604–0,619` xuống **`0,524–0,535`** (`Δ = -0,069` đến `-0,086`) và `ROC-AUC` rơi từ `0,808–0,816` xuống **`0,742–0,745`** (`Δ ≈ -0,067`). Đáng chú ý, thêm `missing indicator` hơi bất lợi hơn khi sang `06` (`Median+Ind` = `0,524` vs `Median` = `0,535`) vì tỷ lệ mẫu thiếu ≥ 1 biến nhảy từ `54,0%` (`05`) lên `74,4%` (`06`).
- **Kiểm tra nguyên nhân sụt giảm:**
  1. **Không phải do dịch chuyển `AGE` (`+1,89` năm ở `06`):** Thử loại bỏ `AGE` khỏi mô hình cho kết quả gần như y hệt (`AUC = 0,7457` vs `0,7456`, `macro-F1 = 0,537` vs `0,534`).
  2. **Không phải chỉ do tăng tỷ lệ thiếu:** Khi đánh giá riêng trên **`557` dòng đầy đủ 100%** của `06`, `AUC` vẫn chỉ đạt **`0,7402`** (`macro-F1 = 0,510`), không cao hơn nhóm `1.618` dòng có thiếu (`AUC = 0,7467`).
  3. **Nguyên nhân cốt lõi:** Độ tách lớp `|Cohen's d (AD − CN)|` của gần như mọi biến MRI và sinh học trong `06` bị suy giảm **15%–32%** so với `04` (`Fusiform_ICV_ratio: -31,6%`, `ABETA: -30,6%`, `Default_combined_mean: -30,5%`, `Entorhinal: -22,2%`, `Hippocampus: -17,2%`, `AMYLOID_PET: -16,6%` kèm độ lệch chuẩn nội lớp tăng `1,13×–1,28×`), trong khi mối liên hệ `DX–MMSE` gần như không đổi (`-0,4%`).

![Hình 6: Thí nghiệm đối chứng 04 vs 05, R² khôi phục và suy giảm độ tách lớp ở bệnh viện 06](outputs/figures/fig6_section4_missingness_and_06_shift.png)

### 4.3 Hướng nghiên cứu ưu tiên

- **Phát hiện dẫn dắt:** Ở Phần 3, nhóm `AD→MCI` có MRI bảo tồn nhưng `MMSE` suy giảm giống `AD`; ở mục 4.2, việc khôi phục dữ liệu thiếu (`IterativeImputer`) hay loại bỏ `AGE` không khắc phục được mức tụt `AUC ≈ -0,067` trên `06` vì chính độ tách lớp `P(X | DX)` của các đặc trưng sinh học/MRI đã bị suy yếu đồng loạt trong khi `MMSE` bất biến.
- **Câu hỏi nghiên cứu ưu tiên:** Liệu các phương pháp hiệu chuẩn liên viện (như chuẩn hóa theo nhóm đối chứng khỏe mạnh `CN`-anchored / `ComBat` harmonization hoặc hiệu chỉnh ngưỡng xác suất trên một tập hiệu chuẩn nhỏ) kết hợp thêm các vùng vỏ não mạng mặc định (`03b`) có khôi phục được hiệu năng phân loại sang bệnh viện ngoài `06` hay không?
- **Giả thuyết:** Sụt giảm hiệu năng trên `06` chủ yếu đến từ sự pha trộn nhiễu đo lường không đồng nhất (như ở `AMYLOID_PET`) và sai lệch chuẩn/ngưỡng chẩn đoán giữa hai bệnh viện, nên một bước hiệu chuẩn phân phối tối giản theo trung tâm sẽ thu hẹp phần lớn khoảng cách `AUC`.
- **Dữ liệu & thí nghiệm bổ sung cần có:** (1) Siêu dữ liệu về máy quét MRI/PET, bộ kit xét nghiệm CSF và quy trình chẩn đoán lâm sàng (`CDR`, điểm thành phần nhận thức) giữa hai nguồn; (2) thí nghiệm dùng tập hiệu chuẩn nhỏ có nhãn ở `06` (`k ∈ {0, 100, 300}` ca) để so sánh trước/sau `ComBat` hoặc tinh chỉnh ngưỡng xác suất, đánh giá trên phần còn lại của `06`.
- **Tiêu chí giữ hoặc đổi hướng:**
  - **Giữ hướng** hiệu chuẩn liên viện nếu với `≤ 10%` dữ liệu hiệu chuẩn ở `06`, `ROC-AUC` tăng thêm `≥ +0,03` và giảm được độ lệch tỷ lệ dự đoán `AD`.
  - **Đổi hướng** sang mở rộng phương thức lâm sàng mới hoặc dữ liệu theo dõi dọc (longitudinal) nếu ngay cả khi tái huấn luyện trực tiếp trên `06`, mô hình vẫn kẹt quanh `AUC ≈ 0,745` do giới hạn nhiễu nội tại của đặc trưng đơn thời điểm.
- **Giới hạn phạm vi:** Toàn bộ các kết luận trên chỉ có giá trị trong phạm vi **bộ dữ liệu mô phỏng này**; mọi giả thuyết về cơ chế thiếu MNAR hay suy giảm tách lớp ngoài viện cần được kiểm chứng lại trên dữ liệu đoàn hệ thực tế (ví dụ ADNI/AIBL đa trung tâm) trước khi rút ra khuyến nghị lâm sàng.




## Phụ lục

**Công cụ sử dụng:** Gemini

**Prompt:**

- **Prompt 1:** "Đây là danh sách cột từ một bộ dữ liệu nghiên cứu Alzheimer mô phỏng giống ADNI: AGE, PTGENDER, PTEDUCAT, APOE4, Ventricles, Hippocampus, WholeBrain, Entorhinal, Fusiform, MidTemp, ICV, *_ICV_ratio, ABETA, TAU, PTAU, AMYLOID_PET, FDG, MMSE, DX, DX_AD_CN. Hãy lập bảng giải thích: ý nghĩa sinh học/lâm sàng, đơn vị phổ biến trong ADNIMERGE, vai trò phân tích (đầu vào/đích/ID), và lưu ý điểm nào chưa chắc chắn nếu không có metadata."
- **Prompt 2:** "Trong bộ độ dày vỏ não có các cột dạng LH_Limbic_OFC_1, LH_Cont_Par_1, RH_Default_pCunPCC_1, LH_Default_mean, Bilateral_Default_mean, Default_asymmetry, Default_combined_mean, Global_cortical_mean. Chúng thuộc bộ chia vùng não (atlas) nào? Ý nghĩa từng thành phần trong tên cột là gì?"

**Kiểm chứng:**
- *Sai lệch phát hiện #1 (Đơn vị thể tích MRI):* Kết quả tóm tắt từ công cụ tìm kiếm/LLM khẳng định `Ventricles`, `Hippocampus`, `Entorhinal` và `ICV` trong `ADNIMERGE` có đơn vị **cm³ (mL)**. Tuy nhiên, kiểm tra trực tiếp phân bố bảng `01` cho thấy trung bình `ICV ≈ 1.529.812`, `WholeBrain ≈ 1.019.340`, `Ventricles ≈ 39.308`, `Hippocampus ≈ 6.793`. Về giải phẫu người lớn, dung tích nội sọ là ~1.500 cm³ (= 1.500.000 mm³) và hồi hải mã là ~6,8 cm³ (= 6.800 mm³). Do đó, đơn vị thực tế trong bảng dữ liệu là **mm³** (chênh đúng hệ số 1.000× so với câu trả lời của LLM) — đã chỉnh lại trong từ điển dữ liệu và mọi biểu đồ!


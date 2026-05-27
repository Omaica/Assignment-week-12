# BÁO CÁO PHÂN TÍCH DỮ LIỆU: DỰ ĐOÁN VÀ ĐÁNH GIÁ CHI PHÍ BẢO HIỂM Y TẾ

---

### I. Mục tiêu chính của phân tích
Mục tiêu chính của phân tích này là sự kết hợp giữa **dự đoán** và **diễn giải**. 
Chúng ta muốn xây dựng một mô hình hồi quy để ước tính chính xác chi phí bảo hiểm y tế cho các khách hàng mới dựa trên hồ sơ cá nhân của họ (dự đoán). Đồng thời, thông qua mô hình này, chúng ta cần xác định và định lượng mức độ ảnh hưởng của các yếu tố rủi ro chính (như hút thuốc, tuổi tác, chỉ số khối cơ thể) làm tăng chi phí y tế (diễn giải), từ đó giúp công ty có chiến lược định giá gói bảo hiểm hợp lý hơn.

### II. Mô tả và Khám phá Dữ liệu (Data Description & EDA)
Tập dữ liệu được sử dụng là `insurance.csv`, bao gồm **1338 hồ sơ khách hàng** với **7 thuộc tính** (4 biến số học, 3 biến phân loại) và không có bất kỳ dữ liệu nào bị khuyết thiếu (missing values).

**1. Thống kê tổng quan:**
* **Tuổi tác (`age`):** Khách hàng có độ tuổi trung bình là 39 tuổi (từ 18 đến 64 tuổi).
* **Chỉ số khối cơ thể (`bmi`):** Trung bình là 30.66 (nằm trong ngưỡng béo phì theo chuẩn WHO).
* **Chi phí y tế (`charges` - Biến mục tiêu):** Chi phí trung bình là $13,270. Tuy nhiên, mức độ phân tán rất cao (từ $1,121 đến hơn $63,770), cho thấy có nhiều giá trị ngoại lai ở mức chi phí lớn.

**2. Tiền xử lý và Đặc trưng dữ liệu:**
* Các biến phân loại (`sex`, `smoker`, `region`) đã được mã hóa thành các biến số bằng phương pháp One-Hot Encoding.
* **Xác định Phân phối chuẩn (Normality):** Kiểm tra biến mục tiêu `charges` cho thấy phân phối ban đầu bị lệch phải khá nặng (Độ lệch Skewness = 1.52). Bằng cách áp dụng **phép biến đổi Logarit Log Transformation**, độ lệch đã giảm xuống mức tối ưu là **-0.09**, giúp biến mục tiêu tiến sát đến phân phối chuẩn. Việc này đóng vai trò quan trọng trong việc cải thiện độ chính xác của các mô hình Hồi quy Tuyến tính.

### III. Huấn luyện và Lựa chọn Mô hình (Model Variations)
Quá trình huấn luyện đã kết hợp `Pipeline`, kiểm chứng chéo `KFold` (5-folds) và `GridSearchCV` để tối ưu hóa siêu tham số (hyperparameters). Chúng ta đã thử nghiệm dự đoán giá trị Log của chi phí thông qua 4 biến thể hồi quy:

1. **Hồi quy tuyến tính cơ bản (Vanilla Linear Regression):** $R^2 = 0.7631$
2. **Hồi quy Lasso (L1 Penalty - Alpha=0.001):** $R^2 = 0.7631$
3. **Hồi quy Ridge (L2 Penalty - Alpha=1.0):** $R^2 = 0.7631$
4. **Hồi quy Đa thức Bậc 2 kết hợp Ridge (Polynomial Degree 2 + Ridge, Alpha=1.0):** $R^2 = 0.8341$


### IV. Các Phát hiện Chính và Thông tin Chi tiết (Key Findings)
Dựa trên phân tích tương quan và kết quả từ mô hình hồi quy, chúng ta rút ra được các thông tin chi tiết (insights) cực kỳ quan trọng cho doanh nghiệp:

1. **Hút thuốc lá là động lực chi phí lớn nhất:** Biến `smoker_yes` có hệ số tương quan mạnh nhất ($r xấp xỉ 0.79$). Khách hàng hút thuốc có chi phí y tế cao vượt trội và là nhóm rủi ro lớn nhất đối với quỹ bảo hiểm.
2. **Hiệu ứng tương tác cực đoan (Tuổi tác & Béo phì):** Tuổi tác (`age`) làm tăng chi phí một cách đều đặn, tuyến tính qua các năm. Tuy nhiên, bệnh béo phì (`bmi`) tự thân nó không gây tăng chi phí đột biến trừ khi kết hợp với yếu tố hút thuốc. Người vừa có BMI cao vừa hút thuốc sẽ đối mặt với chi phí y tế tăng theo cấp số nhân, đây chính là lý do mô hình đa thức hoạt động hiệu quả hơn hẳn mô hình cơ bản.

### V. Hạn chế của Mô hình và Kế hoạch Tiếp theo (Flaws & Next Steps)
**1. Hạn chế của mô hình hiện tại:**
* **Sai số khi giải mã Log:** Việc sử dụng biến đổi Logarit giúp mô hình tuyến tính hoạt động tốt hơn, nhưng khi chúng ta khôi phục dự đoán về đơn vị USD thực tế (bằng hàm mũ `exp`), các sai số ở nhóm khách hàng có chi phí y tế cực cao sẽ bị khuếch đại (hiện tượng phương sai sai số thay đổi - Heteroscedasticity).
* **Thiếu hụt dữ liệu (Omitted Variable Bias):** Mô hình hiện tại chỉ giải thích được 83% bức tranh. 17% còn lại phụ thuộc vào các biến không có trong dữ liệu như: thói quen tập thể dục, bệnh lý nền (tiểu đường, huyết áp), và tiền sử di truyền của gia đình.

**2. Kế hoạch hành động (Next Steps):**
* **Về phía Dữ liệu:** Đề xuất bộ phận Thu thập dữ liệu bổ sung thêm các trường thông tin về "Tiền sử bệnh lý" và "Tần suất tập thể dục" vào hồ sơ khách hàng để tăng khả năng giải thích.
* **Về phía Mô hình hóa:** Trong pha phân tích tiếp theo, tôi dự định sẽ thử nghiệm các mô hình phi tuyến tính mạnh mẽ hơn dựa trên cấu trúc cây (Tree-based models) như **Random Forest** hoặc **XGBoost**. Các mô hình này có khả năng tự động học được các tương tác phức tạp (như Hút thuốc x BMI) một cách tự nhiên mà không cần phải thực hiện biến đổi Logarit hay tạo đặc trưng đa thức thủ công.

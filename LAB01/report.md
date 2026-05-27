# BÁO CÁO TỔNG KẾT LAB 01: PHÂN TÍCH CHẤT LƯỢNG NƯỚC SẠCH (WATER POTABILITY) 

---

## 1. Kế hoạch phân tích tiếp theo (Next Step in analyzing the data)

Sau khi hoàn tất giai đoạn Phân tích Dữ liệu Khám phá (EDA), xử lý dữ liệu khuyết thiếu (Mean Imputation) và chuẩn hóa đặc trưng (Standard Scaler), bộ dữ liệu `water_potability_cleaned.csv` đã sẵn sàng cho pha Mô hình hóa Dự đoán (Predictive Modeling). Kế hoạch cho các bước tiếp theo bao gồm:

* **Lựa chọn Thuật toán Học máy:** Biến mục tiêu `Potability` là dữ liệu phân loại nhị phân. Do dữ liệu chứa nhiều giá trị ngoại lai tự nhiên (đặc biệt ở biến `Solids`), em sẽ ưu tiên các mô hình dựa trên cấu trúc cây (Tree-based models) như **Random Forest** hoặc **XGBoost** vì chúng có khả năng chống chịu nhiễu tốt và không yêu cầu dữ liệu phải phân phối chuẩn tuyệt đối. Mô hình **Logistic Regression** sẽ được sử dụng làm baseline (mô hình cơ sở) để so sánh hiệu suất.
* **Chiến lược Đánh giá (Evaluation Strategy):** Vì dữ liệu có sự mất cân bằng giữa hai lớp (61% Không an toàn : 39% An toàn), việc chỉ sử dụng thang đo Độ chính xác (Accuracy) sẽ gây hiểu lầm. Em sẽ chia dữ liệu theo tỷ lệ 80:20 (Train/Test) và sử dụng Ma trận nhầm lẫn (Confusion Matrix) cùng các chỉ số **Precision, Recall, và F1-Score** để tối ưu hóa khả năng nhận diện chính xác các nguồn nước an toàn.
* **Xử lý Mất cân bằng (Class Imbalance Handling):** Cân nhắc áp dụng kỹ thuật SMOTE (Synthetic Minority Over-sampling Technique) trên tập huấn luyện để cân bằng lại số lượng mẫu giữa hai lớp trước khi đưa vào mô hình.

## 2. Đánh giá chi tiết chất lượng dữ liệu (Quality of data)

Chất lượng của tập dữ liệu này được đánh giá ở mức **Khá**, với những ưu và nhược điểm rõ rệt:

* **Điểm mạnh (Strengths):**
    * **Kích thước và Đa dạng:** Với 3276 quan sát và 10 thuộc tính, dữ liệu cung cấp một bức tranh toàn diện về các chỉ số hóa lý của nước.
    * **Phân phối dữ liệu (Normality):** Đây là điểm sáng lớn nhất. Hệ số lệch (Skewness) của tất cả các biến số học đều nằm sát ngưỡng 0 (dao động từ -0.08 đến 0.62). Dữ liệu không bị lệch nặng, tuân theo phân phối chuẩn, giúp thỏa mãn các giả định thống kê của nhiều mô hình Machine Learning tuyến tính.
* **Điểm yếu và Rủi ro (Weaknesses & Risks):**
    * **Dữ liệu khuyết thiếu (Missing Data):** Tỷ lệ khuyết thiếu khá cao và tập trung ở các biến quan trọng. Cụ thể, `Sulfate` thiếu 781 mẫu (~23.8%), `ph` thiếu 491 mẫu (~15%), và `Trihalomethanes` thiếu 162 mẫu (~5%). 
    * **Tác động của phương pháp điền khuyết:** Việc sử dụng phương pháp điền khuyết bằng giá trị trung bình (Mean Imputation) theo yêu cầu của bài Lab có ưu điểm là đơn giản và giữ nguyên kích thước mẫu. Tuy nhiên, nó làm giảm phương sai tự nhiên của dữ liệu và tạo ra một đỉnh ảo (artificial peak) tại vị trí trung bình trên biểu đồ phân phối. Trong các dự án thực tế, các phương pháp như *KNN Imputer* hoặc *Iterative Imputer* sẽ được khuyến nghị để duy trì phương sai tốt hơn.

## 3. Các phát hiện chính (Key findings)

Dựa trên quá trình Trực quan hóa và Kiểm định thống kê, dưới đây là những insights sâu sắc rút ra được từ bộ dữ liệu, đối chiếu với tiêu chuẩn của Tổ chức Y tế Thế giới (WHO):

1. **Phân phối Biến mục tiêu (Target Imbalance):**
    * Tập dữ liệu phản ánh tình trạng thực tế về sự khan hiếm nước sạch: Có 1998 mẫu (chiếm ~61%) là nước không an toàn (`Potability = 0`) và chỉ có 1278 mẫu (chiếm ~39%) là nước uống được (`Potability = 1`). 
2. **Đánh giá Hóa lý so với Tiêu chuẩn WHO:**
    * **pH:** Giá trị pH trung bình của toàn bộ tập dữ liệu là ~7.08, hoàn toàn nằm trong giới hạn cho phép của WHO (6.5 đến 8.5).
    * **Chất rắn hòa tan (Solids - TDS):** Tiêu chuẩn giới hạn mong muốn cho TDS là 500 mg/L và tối đa là 1000 mg/L. Tuy nhiên, dữ liệu cho thấy `Solids` trung bình lên tới 22,014 mg/L, và giá trị cao nhất (Max) chạm ngưỡng 61,227 mg/L. Sự xuất hiện của hàng loạt ngoại lai (outliers) trên Boxplot của biến này cho thấy phần lớn các nguồn nước trong tập dữ liệu bị khoáng hóa cực kỳ nặng và không đạt chuẩn.
3. **Tương quan các đặc trưng (Feature Correlation):**
    * Biểu đồ Heatmap cho thấy **không có hiện tượng đa cộng tuyến (multicollinearity)**. Các hệ số tương quan giữa các biến độc lập (như Độ cứng, pH, Độ đục, Sulfate) đều rất gần 0. Điều này chứng tỏ mỗi biến mang một lượng thông tin độc lập riêng biệt, không bị trùng lặp khi đưa vào mô hình.
4. **Kiểm định giả thuyết (Hypothesis Testing):**
    * **Giả thuyết (H0):** Không có mối liên quan / Sự khác biệt về phân phối giữa biến `ph` và `Solids`.
    * **Kết quả:** Phân tích T-test độc lập trả về *Statistic = -143.65* và *P-value = 0.0*.
    * **Kết luận thống kê:** Vì P-value < 0.05, chúng ta có đủ bằng chứng thống kê để **bác bỏ giả thuyết Null (H0)** ở mức ý nghĩa 5%. 
    * *Lưu ý chuyên môn:* Kết quả p-value = 0.0 phát sinh do sự chênh lệch quá lớn về mặt thang đo giữa trung bình của pH (~7.08) và trung bình của Solids (~22014). Mặc dù T-test chứng minh phân phối của hai biến này là hoàn toàn khác biệt, nhưng để tìm hiểu sâu về "mức độ tương quan" (sự tăng giảm cùng nhau) theo đúng nghĩa đen, phân tích Hệ số tương quan Pearson sẽ là phương pháp tiếp cận phù hợp hơn trong các nghiên cứu tương lai.

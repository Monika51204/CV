Đây là nơi tổng hợp các project, bài thực hành và thực nghiệm trong quá trình học tập và phát triển kỹ năng **Data Science**.

Các project tập trung vào việc giải quyết những bài toán thực tế thông qua phân tích dữ liệu, xây dựng pipeline xử lý dữ liệu, phát triển mô hình học máy và đánh giá kết quả thực nghiệm.

# Featured Projects
## Phát hiện người đuối nước trong môi trường hồ bơi

**Deep Learning | Computer Vision | Video-based Detection**

Project hướng đến việc phát hiện các tình huống đuối nước trong môi trường hồ bơi thông qua dữ liệu hình ảnh và video.

**Key Contributions**
- Kiểm tra chất lượng và cấu trúc dataset.
- Xây dựng công cụ kiểm kê ảnh và kiểm tra annotation.
- Phân tích metadata và mapping giữa image, frame và video.
- Xây dựng quy trình chia dataset theo video nhằm hạn chế data leakage.
- Thực hiện Exploratory Data Analysis (EDA) trên dữ liệu ảnh, class và bounding box.
- Hỗ trợ chuẩn hóa dữ liệu cho quá trình training và evaluation.

**Technologies:** Python, Pandas, NumPy, OpenCV, COCO, YOLO

**Focus:** Data quality, video-level data splitting và dataset preparation.

## Trực quan hóa xu hướng mua sắm của khách hàng

**Phân tích dữ liệu | Khám phá dữ liệu | Trực quan hóa dữ liệu**

Phân tích hành vi mua sắm của khách hàng nhằm khám phá các xu hướng tiêu dùng, sở thích sản phẩm và đặc điểm mua hàng. Thông qua việc khai thác dữ liệu giao dịch và thông tin khách hàng, dự án hướng đến việc tìm hiểu các yếu tố liên quan đến hành vi mua sắm và hỗ trợ doanh nghiệp hiểu rõ hơn về nhu cầu của người tiêu dùng.

**Key Contributions**
- Phân tích đặc điểm khách hàng theo độ tuổi và giới tính.
- Khám phá xu hướng mua sắm theo mùa và mức độ phổ biến của từng danh mục sản phẩm.
- Phân tích hành vi mua hàng theo loại sản phẩm, kích thước và màu sắc.
- Khảo sát mức chi tiêu, phương thức thanh toán và hình thức giao hàng.
- Phân tích đánh giá sản phẩm, tình trạng đăng ký thành viên, chương trình giảm giá và mã khuyến mãi.
- Xây dựng các biểu đồ trực quan nhằm thể hiện đặc điểm và xu hướng mua sắm của khách hàng.

**Technologies:** Python, Pandas, Matplotlib, Seaborn, Google Colab.


## Dự đoán kết quả chiến dịch tiếp thị ngân hàng

**Học máy | Phân loại nhị phân | Đánh giá mô hình**

Xây dựng quy trình học máy nhằm dự đoán khả năng khách hàng đăng ký sản phẩm tiền gửi có kỳ hạn sau khi được tiếp cận thông qua chiến dịch tiếp thị trực tiếp của ngân hàng.

Dự án tập trung phân tích đặc điểm khách hàng và thông tin chiến dịch tiếp thị, từ đó đánh giá khả năng ứng dụng các mô hình học máy trong việc hỗ trợ xác định nhóm khách hàng tiềm năng.

**Key Contributions**
- Khám phá đặc điểm nhân khẩu học và tình hình tài chính của khách hàng.
- Thực hiện làm sạch và tiền xử lý dữ liệu.
- Xử lý dữ liệu thiếu, dữ liệu trùng lặp và giá trị ngoại lệ.
- Mã hóa các thuộc tính phân loại và chuẩn hóa dữ liệu khi cần thiết.
- Xây dựng và so sánh nhiều mô hình phân loại.
- Tối ưu siêu tham số bằng các phương pháp tìm kiếm kết hợp kiểm định chéo.
- Đánh giá hiệu suất mô hình thông qua các chỉ số phân loại.

**Models**
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors
- XGBoost

**Experimental Results**
- Random Forest: Độ chính xác khoảng 83,76%.
- XGBoost: Độ chính xác khoảng 85,10%.

**Technologies:** Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn.




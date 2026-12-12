# Kế hoạch đánh giá OMR

Đây là kế hoạch đo lường, không phải báo cáo kết quả đã thực hiện. Repository hiện chưa có bộ dữ liệu đánh giá được ghi nhận là đã cấp phép, khử định danh, có ground truth và có lần chạy benchmark tái lập. Không công bố số liệu độ chính xác hoặc hiệu năng cho đến khi hoàn thành kế hoạch và owner dữ liệu chấp thuận việc sử dụng.

## Dữ liệu và ground truth

- Xin cấp phép bằng văn bản cho mọi nguồn dữ liệu; không lưu hồ sơ học sinh có thể định danh trong tập đánh giá. Ưu tiên tạo phiếu tổng hợp; nếu dùng bản quét, phải khử định danh trước khi đưa vào môi trường kiểm thử.
- Bao phủ mẫu phiếu được hỗ trợ và điều kiện scan thực tế: ô trống, ô tô, nét tô yếu, tẩy xóa, tô nhiều ô, nghiêng, xoay, cắt mép, nhòe, thay đổi tương phản và PDF nhiều trang. Ghi phiên bản mẫu cùng điều kiện tạo bản quét/máy scan.
- Ghi một dòng cho mỗi trang gồm mã mẫu không định danh, loại đầu vào, phiên bản mẫu, số trang đã biết, mã thí sinh và mã đề kỳ vọng, trạng thái tô kỳ vọng ở từng vị trí đáp án. Có nhãn riêng cho ô trống, tô nhiều và mơ hồ.
- Hai người đánh giá độc lập gán nhãn; phân xử bất đồng trước khi chấm. Tách nhãn và dữ liệu đánh giá khỏi ví dụ phát triển; cố định tập held-out trước khi tinh chỉnh ngưỡng hoặc mẫu.
- Lưu tập dữ liệu trong kho hạn chế truy cập, có ngày hết hạn lưu và owner chịu trách nhiệm xóa. Không commit bản scan gốc, nhãn chứa dữ liệu cá nhân hoặc ảnh debug từ phiếu thật.

## Chỉ số

1. **Độ chính xác khớp toàn bộ mã thí sinh:** số mã khớp chính xác / số trang có mã ground truth hợp lệ. Báo riêng đầu ra không hợp lệ hoặc để trống.
2. **Độ chính xác khớp toàn bộ mã đề:** số mã khớp chính xác / số trang có mã đề ground truth hợp lệ. Báo riêng mã thiếu hoặc không hợp lệ.
3. **Nhận dạng đáp án:** báo riêng độ khớp toàn trang và độ chính xác theo câu/ký tự cho MCQ, TFQ, SAQ. Với MCQ, đo thêm độ chính xác của toàn bộ tập lựa chọn khi tô nhiều ô. Đếm trường hợp trống, nhiều ô và mơ hồ thành kết quả riêng; không âm thầm loại khỏi mẫu số.
4. **Tỷ lệ trang lỗi:** số trang trả lỗi theo trang / tổng trang gửi. Phân biệt lỗi job/kết nối với lỗi nhận dạng theo trang và lỗi phân giải danh tính/nhập dữ liệu ở bước sau.
5. **Độ trễ:** đo thời gian thực từ lúc gửi yêu cầu đến kết quả mỗi trang và đến khi stream kết thúc. Báo phân vị theo trang (trung vị và p95), tổng thời gian và số trang/giây với PDF nhiều trang. Tính decode, raster hóa và ghi ảnh trong khoảng đo đầu cuối; có thể báo thời gian từng giai đoạn riêng nếu đã thêm đo lường.

Chỉ số nhận dạng dừng ở mã thô và dấu do Scoring Service trả về. Độ đúng của điểm cuối cùng thuộc Exam Service và cần đánh giá đầu cuối riêng với đáp án đề và ánh xạ danh tính đã biết.

## Thông tin để tái lập

Với mỗi lần chạy, ghi lại:

- Git commit và phiên bản mẫu tọa độ.
- Phiên bản dữ liệu, tình trạng cấp phép/khử định danh, số lượng mẫu và cách chia tập held-out.
- Hệ điều hành, CPU, RAM, phiên bản Python, OpenCV, NumPy, PyMuPDF và gRPC; digest image nếu chạy container.
- Kích thước/độ phân giải ảnh, số trang PDF và cùng topology lưu trữ/mạng dự kiến ở môi trường triển khai.
- Lệnh hoặc yêu cầu API/gRPC chính xác, chính sách warm-up, số lần lặp, timeout và mọi trường hợp loại khỏi đo kèm lý do.
- Ma trận nhầm lẫn hoặc số lượng từng lớp trống, được chọn, tô yếu, tô nhiều, mơ hồ; chỉ số tổng hợp và khoảng tin cậy.

Không mô tả phép đo thời gian trên một máy là cam kết hiệu năng chung. Chạy lại sau khi thay mẫu, tiền xử lý, dependency hoặc phần cứng. Chỉ công bố số liệu tổng hợp không làm lộ thông tin trong dữ liệu gốc.

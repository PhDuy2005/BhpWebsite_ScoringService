# BHP Website — Scoring Service (OMR)

[English](README.md) · **Tiếng Việt**

Scoring Service là dịch vụ thị giác máy tính Python, nhận dạng dấu trên các mẫu phiếu trả lời đã quét được hỗ trợ. Dịch vụ trả mã thí sinh, mã đề và đáp án thô MCQ, TFQ, SAQ cho Exam Service. Exam Service ánh xạ đáp án vào đề thi, phân giải thí sinh và chấm điểm cuối cùng; ảnh đánh dấu nhận dạng không thể hiện đáp án đúng hay điểm số.

[Kiến trúc hệ thống và tài liệu tích hợp](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Mục lục

- [Quy trình nhận dạng](#quy-trình-nhận-dạng)
- [Ví dụ kết quả](#ví-dụ-kết-quả)
- [Công nghệ và điều kiện cần](#công-nghệ-và-điều-kiện-cần)
- [Chạy cùng repository tích hợp](#chạy-cùng-repository-tích-hợp)
- [Phát triển độc lập](#phát-triển-độc-lập)
- [Cấu hình và lưu trữ](#cấu-hình-và-lưu-trữ)
- [Giao diện và cấu trúc mã nguồn](#giao-diện-và-cấu-trúc-mã-nguồn)
- [Giới hạn và đánh giá](#giới-hạn-và-đánh-giá)
- [Build và CI](#build-và-ci)

## Quy trình nhận dạng

1. Đọc trang ảnh hoặc PDF. Trang PDF được PyMuPDF raster hóa ở mức zoom được cấu hình trong mã nguồn.
2. Chuyển sang ảnh xám, làm mờ Gaussian, phân ngưỡng Otsu đảo và tìm contour ngoài. Chọn bốn ứng viên dấu góc vuông, đặc và hiệu chỉnh phối cảnh để căn phẳng phiếu.
3. Nạp mẫu tọa độ cho mã thí sinh, mã đề, MCQ, TFQ và SAQ. Ở mỗi tọa độ ô, đo giá trị xám trung bình trong vùng nhỏ; ngưỡng kiểu k-means hai cụm phân loại thành bỏ trống, đã tô, tô yếu, tô nhiều ô hoặc mơ hồ.
4. Lưu ảnh phẳng gốc và ảnh debug có đánh dấu. Trả mã nhận dạng cùng đáp án thô theo từng phần.

Các mẫu tọa độ tương ứng với bố cục phiếu được hỗ trợ; đây không phải công cụ nhận diện biểu mẫu tổng quát. MCQ có thể trả nhiều lựa chọn được tô, TFQ trả dấu thô cho từng nhận định, còn SAQ trả dấu chữ số/ký tự theo cột. Exam Service chịu trách nhiệm ánh xạ đáp án thô vào snapshot câu hỏi và chấm điểm.

Với yêu cầu PDF qua gRPC, Scoring Service xử lý các trang theo thứ tự và gửi một `ReadOmrResponse` cho mỗi trang, kể cả phản hồi lỗi theo trang khi xử lý thất bại. Stream có thể kết thúc bình thường dù một số trang bị lỗi. Xem hợp đồng dùng chung [`scoring_normal.proto`](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/proto/scoring/v1/scoring_normal.proto).

## Ví dụ kết quả

| Trước nhận dạng — phiếu trả lời đã quét | Sau nhận dạng — dấu được phát hiện |
| --- | --- |
| ![Phiếu trả lời gốc đã che thông tin định danh](docs/images/omr/answer-sheet-before.png) | ![Kết quả OMR với các ô được phát hiện tô nổi bật](docs/images/omr/answer-sheet-after.png) |

Ảnh mẫu được công bố thể hiện dấu nhận dạng ở mã đề và ba phần đáp án. Lớp phủ chỉ hiển thị kết quả nhận dạng, không biểu thị tính đúng sai hay điểm chấm cuối cùng. Họ tên và mã định danh thí sinh đã được che trên cả hai ảnh. Đây là ảnh minh họa, không phải benchmark độ chính xác.

## Công nghệ và điều kiện cần

Python 3.12 · OpenCV · NumPy · PyMuPDF · FastAPI · Uvicorn · grpcio · Protocol Buffers. Các dependency Python nằm trong `requirements.txt`. Trên Linux, thư viện runtime OpenCV `libgl1` và `libglib2.0-0` được cài bởi Dockerfile và workflow CI. Dùng Python 3.12 để tương thích với CI.

## Chạy cùng repository tích hợp

Docker Compose tích hợp khởi động dịch vụ gRPC và mount kho lưu trữ dùng chung cho Scoring và Exam Service. Cấu hình này không khởi chạy ứng dụng FastAPI tùy chọn.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Điền giá trị phát triển local vào .env trước khi khởi chạy dịch vụ.
docker compose up --build -d
```

Xem [hướng dẫn Docker](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/DOCKER.md) để khởi tạo và kiểm tra trạng thái sẵn sàng.

## Phát triển độc lập

Trong `ScoringService/`, tạo môi trường ảo, cài dependency và cấu hình thư mục lưu trữ có quyền ghi, được chia sẻ với Exam Service:

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python run_grpc.py
```

Mặc định gRPC lắng nghe tại `127.0.0.1:50051`. Muốn chạy giao diện REST tùy chọn ở tiến trình riêng, chạy `python run.py`; Swagger UI có tại `http://localhost:8082/docs` và health endpoint là `/health`.

## Cấu hình và lưu trữ

Đặt giá trị trong biến môi trường tiến trình hoặc cấu hình chạy của IDE. Docker Compose đọc `.env` tại root của repository tích hợp; tiến trình Python độc lập không tự nạp tệp này.

| Biến | Mặc định hoặc hướng dẫn |
| --- | --- |
| `SCORINGSERVICE_STORAGE_ROOT_PATH` | Thư mục lưu trữ dùng chung có quyền ghi; fallback: `EXAMSERVICE_STORAGE_ROOT_PATH`, sau đó là đường dẫn phát triển. |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | Thư mục lưu trữ dự phòng; cấu hình cùng một vị trí mount ở cả hai dịch vụ. |
| `SCORINGSERVICE_GRPC_HOST` hoặc `GRPC_HOST` | Mặc định `127.0.0.1` local; container bind vào `0.0.0.0`. |
| `SCORINGSERVICE_GRPC_PORT` hoặc `GRPC_PORT` | `50051`. |
| `APP_HOST`, `APP_PORT` | REST tùy chọn; mặc định `127.0.0.1`, `8082`. |

Ảnh phẳng gốc và ảnh debug có chú giải được lưu trong `scoring-service/raw_images/` và `scoring-service/debug_images/` dưới thư mục lưu trữ. Ảnh có thể chứa thông tin thí sinh hoặc đề thi; cần hạn chế quyền truy cập và áp dụng chính sách lưu giữ đã được owner phê duyệt. Không công bố phiếu thật hoặc log có mã định danh.

## Giao diện và cấu trúc mã nguồn

- gRPC: server-streaming `ScoringNormalService.ReadOmr`, triển khai trong `app/grpc/`.
- FastAPI tùy chọn: `POST /api/v1/scoring/read`, `POST /api/v1/scoring/test`, `GET /health`, triển khai trong `app/api/` và `app/main.py`.
- Nhận dạng: `app/services/answer_detection.py`.
- Mẫu tọa độ: `app/services/coordinate_templates/`.
- Python protobuf stub sinh tại `generated/scoring/`; mã proto gốc dùng chung nằm trong repository tích hợp. Stub hiện tại đặt tên field 3 là `student_uuid`, còn proto chuẩn đặt tên `student_code`; xem [PROTO_SOURCE.md](PROTO_SOURCE.md) trước khi sinh lại vì cần cập nhật constructor trong service đồng thời với stub.

## Giới hạn và đánh giá

Nhận dạng phụ thuộc mẫu tọa độ được hỗ trợ, dấu góc nhìn rõ, căn chỉnh, độ phân giải, độ tương phản và chất lượng nét tô. Cách chọn bốn dấu góc và tọa độ mẫu cố định có thể thất bại với phiếu bị cắt, xoay, tương phản thấp hoặc bố cục khác. Ngưỡng hiện tại được suy ra từ giá trị đo tại các ô trên từng trang; cần đánh giá rõ các nhóm bỏ trống, tô yếu, tô nhiều và mơ hồ bằng dữ liệu có nhãn. Chưa có tuyên bố benchmark về độ chính xác, thông lượng hay độ trễ.

Repository hiện chưa ghi nhận bộ dữ liệu đánh giá đã khử định danh, có ground truth và kết quả benchmark tái lập được. Hãy dùng [kế hoạch đánh giá OMR](docs/OMR_EVALUATION.vi.md) để chuẩn bị trước khi công bố số liệu. Không sử dụng hồ sơ học sinh nếu chưa được phép và khử định danh.

## Build và CI

```bash
python -m compileall app generated run.py run_grpc.py
```

CI chạy lệnh compile, import ứng dụng và mẫu, khởi tạo gRPC server, sau đó build Docker image. Các bước này chưa được chạy trong lượt cập nhật tài liệu.

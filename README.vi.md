# BHP Website — Dịch vụ nhận dạng phiếu trả lời (OMR)

[English](README.md) · **Tiếng Việt**



Dịch vụ thị giác máy tính Python nhận dạng ô tô và mã định danh từ phiếu trả lời đã quét. Dữ liệu OMR từng trang được stream đến Exam Service để ánh xạ câu hỏi và chấm điểm cuối cùng.

[Kiến trúc hệ thống và tài liệu tích hợp](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/README.vi.md)

## Chức năng

- Đọc phiếu trả lời dạng ảnh hoặc PDF và tạo kết quả có cấu trúc.
- Sử dụng mẫu tọa độ cho mã học sinh, mã đề và ba phần đáp án.
- Trả đáp án thô MCQ, TFQ, SAQ với số thứ tự câu theo từng phần.
- Stream kết quả hoặc lỗi từng trang qua `ScoringNormalService.ReadOmr`.
- Lưu ảnh thô và ảnh đánh dấu/debug; cung cấp FastAPI tùy chọn cho nhận dạng và xem trước mẫu.

## Ví dụ nhận dạng OMR

| Trước nhận dạng — phiếu trả lời đã quét | Sau nhận dạng — các ô tô được phát hiện |
| --- | --- |
| ![Phiếu trả lời gốc đã che thông tin định danh](docs/images/omr/answer-sheet-before.png) | ![Ảnh kết quả OMR với các ô tô được đánh dấu](docs/images/omr/answer-sheet-after.png) |

Ảnh kết quả nhận dạng thực tế đánh dấu các ô tô được phát hiện trong vùng mã đề và ba phần trả lời: trắc nghiệm nhiều lựa chọn (MCQ), đúng/sai (TFQ) và trả lời ngắn (SAQ). Các dấu màu thể hiện ô tô được nhận dạng, không biểu thị đáp án đúng/sai hay điểm cuối cùng. Họ tên và số báo danh đã được che trên cả hai ảnh để công bố. Đây là một ví dụ minh họa, không phải benchmark độ chính xác.

## Công nghệ

Python 3.12 (CI) · OpenCV · NumPy · PyMuPDF · FastAPI · Uvicorn · grpcio · Protocol Buffers

## Triển khai tích hợp

Sử dụng [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) để chạy toàn bộ hệ thống cùng cấu hình Docker Compose dùng chung.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Chỉnh cấu hình phát triển trước khi chạy.
docker compose up --build -d
```

## Phát triển local

Dùng Python 3.12 để tương thích CI. Trong `ScoringService/`, tạo môi trường ảo, cài dependencies và thiết lập đường dẫn lưu trữ tuyệt đối có quyền ghi, dùng chung với Exam Service. Docker Compose khởi động tiến trình gRPC, không phải REST server tùy chọn.

## Cấu hình

| Biến môi trường | Mặc định local / hướng dẫn |
| --- | --- |
| `SCORINGSERVICE_STORAGE_ROOT_PATH` | đường dẫn dùng chung, có quyền ghi |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | đường dẫn dự phòng |
| `SCORINGSERVICE_GRPC_HOST / GRPC_HOST` | 127.0.0.1 local |
| `SCORINGSERVICE_GRPC_PORT / GRPC_PORT` | 50051 |
| `APP_HOST / APP_PORT` | 127.0.0.1 / 8082 (REST tùy chọn) |

Thiết lập biến trong môi trường tiến trình hoặc cấu hình chạy của IDE. Docker Compose đọc `.env` ở root; khi chạy độc lập, runtime có thể không tự đọc file này.

## Lệnh chạy local

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python run_grpc.py
```

Nếu cần REST tùy chọn, chạy `python run.py` ở terminal riêng; Swagger UI tại `http://localhost:8082/docs`. Các endpoint gồm `POST /api/v1/scoring/read`, `POST /api/v1/scoring/test` và `GET /health`.

## Hợp đồng giao tiếp và cấu trúc nguồn

[OMR proto](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/proto/scoring/v1/scoring_normal.proto) nằm trong repository tích hợp. Python stub được sinh tại `generated/scoring/`; xem [PROTO_SOURCE.md](PROTO_SOURCE.md) và `scripts/generate_grpc_stubs.ps1` để sinh lại. `app/services/answer_detection.py` xử lý nhận dạng; `app/services/coordinate_templates/` chứa tọa độ mẫu; `app/grpc/` triển khai streaming server và `app/api/` chứa REST endpoint. Độ chính xác phụ thuộc mẫu phiếu hỗ trợ và chất lượng scan. Chưa công bố benchmark độ chính xác hay thông lượng.

## Build và kiểm tra

```bash
python -m compileall app generated run.py run_grpc.py
```

Các lệnh dựa trên cấu hình build/CI của dự án; chưa được thực thi trong lượt soạn tài liệu này.

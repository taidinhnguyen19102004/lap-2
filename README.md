# Lab 2: AIoT Public Dataset, Baseline Model & Deploy Demo

Project này là bài thực hành Lab 2 cho môn AIoT. Nội dung chính gồm chuẩn bị dữ liệu từ public dataset, làm sạch dữ liệu IoT, tạo feature, huấn luyện baseline model và deploy API dự đoán bằng FastAPI.

## Mục tiêu

- Sử dụng public dataset UCI Occupancy Detection.
- Kiểm tra schema và làm sạch dữ liệu telemetry.
- Tạo feature dataset phục vụ huấn luyện mô hình.
- Chia train/test theo thứ tự thời gian.
- Huấn luyện Logistic Regression baseline.
- Tính `occupancy_probability` và `anomaly_score`.
- Sinh `decision_log.csv` với decision và command hint.
- Lưu model `.joblib`.
- Deploy API local với FastAPI.

## Dataset

Dataset chính: UCI Occupancy Detection.

Project có thể tải dữ liệu public khi có Internet. Nếu không tải được, project dùng file fallback có cùng schema để vẫn chạy end-to-end.

Các file dữ liệu chính:

- `data/public_occupancy_detection/datatraining.txt`
- `data/public_occupancy_detection/datatest.txt`
- `data/public_occupancy_detection/datatest2.txt`
- `data/occupancy_fallback_same_schema.csv`
- `data/telemetry_clean.csv`
- `data/feature_dataset.csv`

## Cấu trúc thư mục

```text
lab2_aiot_public_dataset_deploy 2/
├── data/
│   ├── DATA_SOURCES.md
│   ├── occupancy_fallback_same_schema.csv
│   ├── telemetry_clean.csv
│   ├── feature_dataset.csv
│   └── public_occupancy_detection/
│       ├── README.md
│       ├── datatraining.txt
│       ├── datatest.txt
│       └── datatest2.txt
├── docs/
│   ├── sample_payload_predict.json
│   ├── teacher_checklist.md
│   └── tested_outputs.md
├── models/
│   └── occupancy_baseline.joblib
├── notebooks/
│   ├── 01_data_prep_baseline_deploy_ready.ipynb
│   └── models/
│       └── occupancy_baseline.joblib
├── outputs/
│   ├── dataset_status.json
│   ├── decision_log.csv
│   ├── metrics.json
│   └── figures/
│       ├── 01_co2_time_series.png
│       ├── 02_confusion_matrix.png
│       └── 03_occupancy_probability.png
├── src/
│   ├── app.py
│   ├── check_outputs.py
│   ├── data_utils.py
│   ├── download_data.py
│   ├── run_training_pipeline.py
│   └── test_api.py
├── README.md
└── requirements.txt
```

## Cài đặt

Tạo môi trường ảo:

```bash
python -m venv .venv
```

Kích hoạt trên Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Kích hoạt trên macOS/Linux:

```bash
source .venv/bin/activate
```

Cài thư viện:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Chạy pipeline

Tải hoặc chuẩn bị dữ liệu:

```bash
python src/download_data.py
```

Chạy pipeline huấn luyện:

```bash
python src/run_training_pipeline.py
```

Kiểm tra output:

```bash
python src/check_outputs.py
```

## Chạy notebook

```bash
jupyter lab
```

Mở notebook:

```text
notebooks/01_data_prep_baseline_deploy_ready.ipynb
```

Chạy toàn bộ cell từ trên xuống để xem quy trình chuẩn bị dữ liệu, train model, đánh giá và sinh output.

## Deploy FastAPI

Khởi động server:

```bash
uvicorn src.app:app --reload --host 127.0.0.1 --port 8000
```

Mở tài liệu API:

```text
http://127.0.0.1:8000/docs
```

Test API:

```bash
python src/test_api.py
```

## API chính

- `GET /`: kiểm tra API đang chạy.
- `GET /health`: kiểm tra trạng thái model.
- `GET /model-info`: xem thông tin model, feature và metric.
- `POST /predict`: dự đoán cho một payload telemetry.
- `POST /batch-predict`: dự đoán nhiều payload telemetry.

Payload mẫu có trong:

```text
docs/sample_payload_predict.json
```

## Output mong đợi

Sau khi chạy đầy đủ pipeline, project có các output:

- `data/telemetry_clean.csv`
- `data/feature_dataset.csv`
- `models/occupancy_baseline.joblib`
- `outputs/metrics.json`
- `outputs/decision_log.csv`
- `outputs/dataset_status.json`
- `outputs/figures/01_co2_time_series.png`
- `outputs/figures/02_confusion_matrix.png`
- `outputs/figures/03_occupancy_probability.png`

## Ghi chú

Lab 2 tập trung vào luồng cơ bản: public dataset -> data preparation -> baseline model -> decision log -> local API deployment. Project này chưa cần ESP, MQTT hay cloud deployment; mục tiêu là hiểu rõ cách đưa dữ liệu IoT vào mô hình và expose mô hình qua API.

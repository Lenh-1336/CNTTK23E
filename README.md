# Bài 8 – Vận hành hệ thống phân tán

- **MSSV:** `dtc245200363`
- **4 số cuối MSSV:** `0363` → mã job / mã bài nộp bắt đầu từ `36301` (`36300 + 1`)
- **RabbitMQ hostname:** `rmq-dtc245200363` (`rabbit@rmq-dtc245200363`)
- **Tên project Docker Compose:** `opsdemo-dtc245200363`, `edusubmit-dtc245200363`

## 1. Cấu trúc thư mục

```text
Bai 8/
├── OpsDemo/
│   ├── OpsDemo.slnx, compose.yaml, .env, .dockerignore, .gitignore, requests.http
│   └── src/
│       ├── Shared/StudentInfo.cs
│       ├── WebApi/         (Program.cs, WebApi.csproj, appsettings.json, Dockerfile, Properties/launchSettings.json)
│       └── BackendWorker/  (Program.cs, BackendWorker.csproj, appsettings.json, Dockerfile, Properties/launchSettings.json)
├── EduSubmitCompose/
│   ├── EventDrivenNotificationSystem.slnx, compose.yaml, .env, .dockerignore, .gitignore, requests.http
│   ├── docker/             (Submission.Api.Dockerfile, Notification.Api.Dockerfile, Grading.Worker.Dockerfile, Submission.RealtimeClient.Dockerfile)
│   └── src/                (EduSubmit.Contracts, Submission.Api, Notification.Api, Grading.Worker, Submission.RealtimeClient)
├── anh/                    (B1.png … B6.png, PT1a.png, PT1b.png, PT2a.png, PT2b.png, PT3a.png, PT3b.png, PT4.png)
└── README.md
```

## 2. Checklist ảnh chụp cần nộp

| Ảnh | Phần / Bước | Nội dung cần thấy trong ảnh | Trạng thái |
|---|---|---|---|
| `B1.png` | OpsDemo – O3 | 2 terminal `dotnet run` (`BackendWorker`, `WebApi`) + phản hồi ca 4 (`200`, `"student":"dtc245200363"`) | [ ] |
| `B2.png` | OpsDemo – O8 | `docker compose ps` thấy 2 container `(healthy)` tên `opsdemo-dtc245200363-...` + phản hồi ca 3 có `"runMode":"docker-compose"` | [ ] |
| `B3.png` | OpsDemo – O9 | Phản hồi ca 6 (`200`, `elapsedMs > 1000`) + terminal `docker compose logs -f webapi` có `Thu lai lan 1`, `Thu lai lan 2` mang `[dtc245200363]` | [ ] |
| `B4.png` | EduSubmit – E5 | `docker compose ps` thấy 4 container `edusubmit-dtc245200363-...`, 3 `(healthy)`, cột `PORTS` | [ ] |
| `B5.png` | EduSubmit – E6 | Terminal `docker compose run --rm realtime-client` nhận điểm + trình duyệt tab `Connections` có tên kết nối mang `dtc245200363`, góc phải `rabbit@rmq-dtc245200363` | [ ] |
| `B6.png` | EduSubmit – E7 | VS Code: `requests.http` bên trái, phản hồi ca 5 (`200`, `"status":"Graded"`, `"studentId":"dtc245200363"`) bên phải | [ ] |
| `PT1a.png` | Phá thử PT1 | Phản hồi ca 13 (không có `Idempotency-Key`) + danh sách task ở ca 16 | [ ] |
| `PT1b.png` | Phá thử PT1 | Phản hồi ca 15 (có `Idempotency-Key: dtc245200363-bai-01`) + danh sách task ở ca 16 | [ ] |
| `PT2a.png` | Phá thử PT2 | Terminal máy khách (`--no-deps`) + tab `Queues`, hàng `edusubmit.grading.jobs` (cột `Ready`, `Consumers`) | [ ] |
| `PT2b.png` | Phá thử PT2 | Log `grading-worker` sau khi `start` lại (mã bài nộp, giờ) | [ ] |
| `PT3a.png` | Phá thử PT3 | Phản hồi ca 9, ca 1 + bảng `docker compose ps` khi dừng `rabbitmq` | [ ] |
| `PT3b.png` | Phá thử PT3 | Bài nộp mới sau khi bật lại `rabbitmq` | [ ] |
| `PT4.png` | Phá thử PT4 | Dòng `RabbitMq__HostName: localhost` trong `compose.yaml` + `docker compose ps -a` + log `grading-worker` (**nhớ sửa lại `rabbitmq` sau khi chụp!**) | [ ] |

## 3. Ghi chép phá thử PT1–PT4

> **Hướng dẫn:** Với mỗi ca, hãy ghi **Dự đoán** trước khi chạy thao tác, chụp ảnh tương ứng vào `anh/`, sau đó tự điền **Kết quả thật** và **Giải thích** bằng số liệu/mã job/tên container quan sát được trên máy.

| Mã | Ảnh | Dự đoán (ghi trước khi chạy) | Kết quả thật | Giải thích (khái niệm cần nhắc tới) |
|---|---|---|---|---|
| **PT1** | `PT1a.png`, `PT1b.png` | _Tự điền trước khi chạy ca 12–16_ | _Tự điền sau khi chạy_ | Nhắc tới: dạng lỗi trong 5 dạng; hành vi của `WebApi` khi nhận lỗi 500; số task của mỗi job ở ca 13 vs ca 15; vai trò của `Idempotency-Key`; lũy đẳng. |
| **PT2** | `PT2a.png`, `PT2b.png` | _Tự điền trước khi dừng `grading-worker`_ | _Tự điền sau khi chạy_ | Nhắc tới: thành phần nào còn chạy, người dùng thấy gì; bài nộp có mất không và vì sao (hàng đợi bền); thứ tự chấm; "lỗi một phần". |
| **PT3** | `PT3a.png`, `PT3b.png` | _Tự điền trước khi dừng `rabbitmq`_ | _Tự điền sau khi chạy_ | Nhắc tới: phụ thuộc chung; `/health` hỏi gì và không hỏi gì; các dịch vụ có tự kết nối lại không; bài nộp lúc RabbitMQ tắt ra sao. |
| **PT4** | `PT4.png` | _Tự điền trước khi sửa tạm `localhost`_ | _Tự điền sau khi chạy_ | Nhắc tới: `localhost` trong container là gì; vì sao Bài 7 dùng `localhost` vẫn chạy; tên service. (**Xong nhớ đổi lại `rabbitmq`!**) |

## 4. Lệnh chạy nhanh

### Kiểm tra Docker & image cần thiết (Phần 1)
```powershell
dotnet --version
docker version
docker pull mcr.microsoft.com/dotnet/sdk:10.0
docker pull mcr.microsoft.com/dotnet/aspnet:10.0
docker pull mcr.microsoft.com/dotnet/runtime:10.0
docker pull rabbitmq:3-management
```

### OpsDemo (Phần 2)
```powershell
cd "E:\Bai 8\OpsDemo"
docker compose up -d --build
docker compose ps
docker compose logs -f webapi
# Khi cần dừng:
docker compose down
```

### EduSubmitCompose (Phần 3)
```powershell
cd "E:\Bai 8\EduSubmitCompose"
docker compose --profile client build
docker compose up -d
docker compose ps
docker compose run --rm realtime-client
# PT2: nhớ thêm --no-deps
docker compose run --rm --no-deps realtime-client
# Khi cần dừng:
docker compose down
```

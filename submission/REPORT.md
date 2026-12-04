# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên dữ liệu tích hợp, Q01 có 32/4.054 đơn vị lỗi và Q02 có 8/2.000, cả hai yêu cầu `HOLD`. Q03 có 9/4.252 lỗi và Q04 có 27/4.252, cả hai yêu cầu `QUARANTINE`. Q05 có 162/4.090 khóa lặp và trả `WARN`, còn Q06 đạt ngưỡng với 60/4.252 lần nhận vi phạm và có cảnh báo trễ riêng. Nâng Q05 lên `HOLD` sẽ biến bản nhận lại có thể khử trùng thành điều kiện chặn công bố. Gold đối soát theo nhóm để một khoản thừa và một khoản thiếu ở hai nhóm không triệt tiêu nhau. Ca hold cho thấy O-1042 có 240.000 VND ở Silver và 480.000 VND ở ứng viên, nên con trỏ giữ `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Dòng `orders:0:816` bị Q01 cách ly và trỏ đến `order_events.jsonl#L817`. Bản ghi O-00141, seq 2 có số tiền nguyên không âm 261.500 VND và trạng thái hợp lệ `paid`, nên qua Q04, nhưng ledger ghi 261.000 VND cho cùng khóa. Q04 xác nhận kiểu và miền giá trị, còn Q01 cần sổ thanh toán độc lập có khóa khớp để xác nhận số tiền thực tế.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit ghi `BREAKING_REQUIRES_MAJOR` cho ca minor đổi tên cột, `MISSING_CONSUMER_APPROVAL` cho ca major thiếu duyệt và `MIGRATION_VERIFIED` cho ca major có đủ duyệt và fixture đạt. Đề xuất công bố hợp đồng 2.0.0, duy trì cả hai tên cột trong lớp tương thích 14 ngày để các consumer chuyển truy vấn và đối chiếu đầu ra. Chỉ gỡ tên cũ sau khi `revenue_dashboard`, `cancel_training_set` và `orders_agent` duyệt đúng phiên bản và SHA-256 của bản đề xuất. Theo `ownership.yaml`, RACI của thay đổi gồm `orders_owner` (A), `orders_steward` và `platform_custodian` (R), cùng `privacy_officer` và ba consumer (C).

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Job `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường phụ thuộc đi từ `source.orders/status` qua `bronze.order_events/after.status` và `silver.orders/status` đến `serving.orders_agent/order_status`. Độ phủ 2/3 trong ca deck cho phép đánh dấu `POSSIBLE_IMPACT` từ nguồn vì cạnh nguồn đến Bronze mới có trong khai báo. Ca full có cặp `START` và `COMPLETE` của `ingest_orders`, trong đó `COMPLETE` ghi ánh xạ cột còn thiếu, nâng độ phủ lên 3/3 và xác nhận tác động.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` được `ALLOW_REGION` và trả một dòng NORTH, còn `req-03` bị `REGION_DENIED` vì cùng agent yêu cầu SOUTH và không chạy SQL. Detector có 78 span đúng, 0 báo nhầm và 0 bỏ sót trên fixture công khai. Nhãn hợp đồng vẫn hạn chế các cột định danh trực tiếp như họ tên, email, số điện thoại và số định danh ngay cả khi detector bỏ sót, còn mã khách nội bộ vẫn có thể nối về một người. Điều 2 khoản 1 và 11 của Luật 91/2025/QH15 và Điều 3 khoản 1, 7, 11 của Nghị định 356/2025/NĐ-CP là căn cứ xem xét khả năng nhận diện, kể cả qua liên kết dữ liệu. View giới hạn cột, che email và kết hợp với cổng lọc vùng, nhưng mã đơn và email đã che vẫn có khả năng liên kết. Theo mục đích đối soát và phát lại, đề xuất giữ quarantine tối đa 30 ngày, xóa sớm khi hoàn thành mục đích theo Điều 3 khoản 2–4 và Điều 14 của Luật, và ghi căn cứ cùng người duyệt nếu có ngoại lệ lưu giữ bắt buộc.

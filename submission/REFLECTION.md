# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Sau khi đối chiếu baseline O-1042 với ca `test_replay_keeps_one_row`, cổng Silver giữ một đại diện cho mỗi khóa nguồn có payload giống nhau. Tổng của O-1042 giảm từ 480.000 VND trong baseline xuống 240.000 VND trong ca replay. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Regex nhận dạng theo mẫu trong fixture. Tên người hoặc số điện thoại viết bằng chữ trong ghi chú có thể lọt qua. Các nhãn cột và projection bảo vệ trường có cấu trúc, trong khi ghi chú tự do vẫn cần kiểm riêng. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Người học điền SQL CP1. Codex hỗ trợ sinh mã Python CP1–CP5, workflow CI, view, nhãn hợp đồng và bản nháp báo cáo. Codex chạy bộ test, `run.py all` và đối chiếu các số liệu trong báo cáo với JSON, JUnit, audit, RunEvent và ledger. |

# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603353
Link fork GitHub: https://github.com/hung-1503/K5-L2L3-Lab-Day18-LeTranPhiHung-2A202603353-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): …

## 1. Dữ liệu và rà nhãn

Lệnh `labels` ghi nhận 110 box `car` và 29 box `person` trên 24 ảnh test. So với nhãn gán sẵn, có 136 box giữ nguyên, 2 box chỉnh, 1 box thêm và 5 box xóa. Tập 30 ảnh train có 147 box `car` và 14 box `person`, với 146 box giữ nguyên, 2 box chỉnh, 13 box thêm và 29 box xóa.

Các ảnh thay đổi so với nhãn gán sẵn gồm `r019.jpg`, `r030.jpg` ở tập test và `r045.jpg`, `r047.jpg` ở tập train. Hai ảnh tổng hợp `results/test_labels.jpg` và `results/train_labels.jpg` ghi lại vị trí box đã xuất. Nhận xét về lỗi cụ thể và trường hợp khó cần được bổ sung từ quan sát của học viên khi rà ảnh.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): …

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | … | … | … | … |
| synth_only | … | … | … | … |

…

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

…

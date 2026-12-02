# Báo cáo Day 18


Mã số: 2A202603353
Link fork GitHub: https://github.com/hung-1503/K5-L2-Day18-LeTranPhiHung-2A202603353-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU CUDA (thiết bị 0).

## 1. Dữ liệu và rà nhãn

Lệnh `labels` ghi nhận 110 box `car` và 29 box `person` trên 24 ảnh test. So với nhãn gán sẵn, có 136 box giữ nguyên, 2 box chỉnh, 1 box thêm và 5 box xóa. Tập 30 ảnh train có 147 box `car` và 14 box `person`, với 146 box giữ nguyên, 2 box chỉnh, 13 box thêm và 29 box xóa.

Các ảnh thay đổi so với nhãn gán sẵn gồm `r019.jpg`, `r030.jpg` ở tập test và `r045.jpg`, `r047.jpg` ở tập train. Hai ảnh tổng hợp `results/test_labels.jpg` và `results/train_labels.jpg` ghi lại vị trí box đã xuất. Nhận xét về lỗi cụ thể và trường hợp khó cần được bổ sung từ quan sát của học viên khi rà ảnh.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 63.9

| Baseline | AP50 thật | AP50 car | AP50 person | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 50.5 | 62.2 | 38.7 | 82.6 |
| synth_only | 31.6 | 37.7 | 25.5 | 95.5 |

Trong `results/synth_only_misses.jpg`, chiếc xe bạc sát mép phải của `r028.jpg` bị bỏ sót. Nhiều xe trong cảnh thật che khuất nhau, còn một số người và xe trong `results/thu1_batch.jpg` đứng tách biệt trên đường mô phỏng. Đây là khác biệt quan sát được giữa các ảnh minh họa.

## 3. Quá trình thử nghiệm

Các lượt dùng seed 0, 400 bước theo cấu hình, cỡ ảnh 480 và freeze 10. Ảnh mô phỏng được chọn theo seed từ dữ liệu có sẵn. Các lượt này không dùng bộ lọc synth hoặc bản sao offline.

- `thu1` thêm 200 ảnh synth vào 30 ảnh thật để đo lợi ích của dữ liệu trộn. AP50 thật đạt 56,7, tăng 6,2 điểm so với baseline. `results/thu1_batch.jpg` có các cảnh mô phỏng trời tối và mưa. Lượt sau thử giảm lượng synth.
- `thu2` giảm xuống 100 ảnh synth để thử tăng tỷ lệ ảnh thật. AP50 thật đạt 54,6, giảm 2,1 điểm so với `thu1`. Lượt sau giữ lượng ảnh để thử riêng lật ngang.
- `thu3` bật `fliplr=0.5` để thử khả năng nhận diện khi đổi hướng. AP50 thật đạt 52,6. Trong `results/thu3_batch.jpg`, cảnh và box của `r046.jpg` được lật so với batch `thu2`. Lượt sau thêm mosaic.
- `thu4` thêm `mosaic=0.5` để thử ghép cảnh. AP50 thật tăng 9,2 điểm so với `thu3`, đạt 61,8. `results/thu4_batch.jpg` cho thấy các cảnh thật và mô phỏng trong cùng ô ghép, có vật thể bị cắt ở mép. Kết quả này dẫn đến chọn `thu4`.

## 4. Kết quả và kết luận


| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 50.5 | 62.2 | 38.7 | 51.1 | 73.2 | 82.6 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 31.6 | 37.7 | 25.5 | 24.5 | 81.0 | 95.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 61.8 | 71.2 | 52.4 | 55.4 | 80.2 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 56.7 | 66.0 | 47.4 | 47.5 | 81.5 | 99.6 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 54.6 | 65.7 | 43.5 | 51.1 | 78.0 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 52.6 | 65.9 | 39.3 | 53.2 | 77.9 | 98.0 |

Chọn `thu4` vì đạt AP50 thật cao nhất trong sáu lượt. Điểm 61,8 cao hơn `real_only` 11,3 điểm và cả hai lớp đều cải thiện. Cùng 24 ảnh thật được dùng nhiều lần để so và chọn cấu hình, nên mức tăng có thể lạc quan do quá khớp trong quá trình chọn cấu hình. Cần đo trên một tập độc lập để đánh giá khả năng tổng quát hóa.

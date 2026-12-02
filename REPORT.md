# Báo cáo Day 18

Mã số: 2A202603103
Link fork GitHub: https://github.com/bachdungbiu3010-art/K5-L2-DAY18-LeNgocDung-2A202603103-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU T4 (kết quả ghi thiết bị 0).

## 1. Dữ liệu và rà nhãn

Tôi rà 24 ảnh test_real để so cấu hình và 30 ảnh real_train để huấn luyện. Lệnh labels báo tập test giữ nguyên 138 box, chỉnh 4, thêm 5, xóa 1; tập train giữ nguyên 177, chỉnh 0, thêm 17, xóa 0. Ở r011.jpg, nhãn đã rà thêm một người nhỏ ở xa; ở r049.jpg, nhãn train thêm hai xe nhỏ. Trường hợp khó là r031.jpg, nơi một box car ở mép phải đã bị xóa vì vùng bên đường dễ bị nhận nhầm thành xe. Các vật thể nhỏ và bị che cần đối chiếu quy tắc nhãn và phần nhìn thấy. Tôi đã tạo ảnh tổng hợp results/test_labels.jpg và results/train_labels.jpg để soát lại các box.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 64.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 54.5 | 60.3 | 48.6 | 83.8 |
| synth_only | 31.4 | 37.3 | 25.6 | 95.5 |

Với synth_only, AP50 trên ảnh mô phỏng trừ AP50 trên ảnh thật bằng 95.5 − 31.4 = 64.1 điểm. Trong results/synth_only_misses.jpg, ảnh r028.jpg có nhiều khung đỏ ở xe và người phía xa nhưng chỉ một số vật thể được tìm thấy. Ảnh thật có bóng cây, vật thể nhỏ và vùng tối, còn ảnh mô phỏng có cảnh dựng và điều kiện hình ảnh khác. Trường hợp này cho thấy mô hình train hoàn toàn bằng synthetic chuyển sang ảnh thật chưa tốt.

## 3. Quá trình thử nghiệm

Các lượt dùng bộ chọn ảnh synthetic mặc định với seed 0, không đặt điều kiện lọc đêm, mưa, sương và không dùng danh sách loại ảnh. Tất cả giữ 400 bước, imgsz 480 và freeze 10. Kết quả dưới đây được train lại bằng quy trình phiên bản 2 của lab, với warmup mục tiêu 3% số bước và tập val một batch. thu1 trộn 30 ảnh thật với 200 synthetic, đạt 55.9 AP50 thật, tăng 1.4 so với real_only. thu2 giảm xuống 100 synthetic để kiểm tra lượng ảnh, đạt 57.8, cao hơn thu1 1.9 điểm. Từ thu2, tôi thử biến đổi ảnh để cải thiện kết quả.

thu3 giữ 100 synthetic và thêm lật ngang fliplr 0.5, đạt 58.2, tăng 0.4 so với thu2. thu4 thêm mosaic 0.5 trên cấu hình thu3, đạt 66.2, tăng 8.0. thu5 giữ biến đổi của thu4 nhưng tăng synthetic lên 200, đạt 60.2, thấp hơn thu4 6.0. thu6 trở lại 100 synthetic và lặp 30 ảnh thật hai lần, đạt 63.8, thấp hơn thu4 2.4. Vì vậy tôi chọn thu4 theo AP50 trên ảnh thật. Việc tăng ảnh synthetic hoặc lặp thêm ảnh thật trong các lượt này không vượt được thu4.

Trong results/thu4_batch.jpg, ảnh train thật và synthetic xuất hiện trong các mảnh ghép mosaic. Nhiều vật thể vẫn nhận ra được, nhưng một số box và vật thể nằm sát mép mảnh ghép nên cần soát trực quan. results/thu4_misses.jpg vẫn có khung đỏ trên xe và người nhỏ ở xa. Các ảnh batch và misses của từng lượt được lưu để đối chiếu với số liệu.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 54.5 | 60.3 | 48.6 | 53.7 | 66.9 | 83.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 31.4 | 37.3 | 25.6 | 23.8 | 83.3 | 95.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 66.2 | 66.4 | 66.0 | 52.4 | 78.6 | 99.8 |
| thu6 | 60+100+0 | 400 | 480 | 10 | 63.8 | 67.5 | 60.1 | 57.8 | 72.6 | 100.0 |
| thu5 | 30+200+0 | 400 | 480 | 10 | 60.2 | 63.4 | 57.0 | 49.7 | 77.7 | 99.6 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 58.2 | 63.8 | 52.7 | 53.1 | 70.3 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 57.8 | 62.4 | 53.3 | 53.1 | 71.6 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 55.9 | 67.5 | 44.3 | 52.4 | 72.6 | 99.8 |

Tôi chọn cấu hình thu4 gồm 30 ảnh thật, 100 synthetic, fliplr 0.5 và mosaic 0.5. AP50 thật đạt 66.2, cao hơn real_only 11.7 điểm; car tăng 6.1 và person tăng 17.4. Cột Aug ghi +0 vì không tạo bản sao offline; hai phép biến đổi online nằm trong experiments/thu4.json. Cùng 24 ảnh thật đã được dùng để chọn nhiều cấu hình, nên kết quả có thể chịu ảnh hưởng của tập nhỏ và quá trình thử nhiều lượt. Cần tập chấm riêng của Coach để đánh giá khả năng khái quát.
